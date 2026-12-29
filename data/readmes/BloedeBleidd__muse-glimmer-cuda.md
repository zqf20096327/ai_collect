# muse-glimmer-cuda

A bare-metal C++20/CUDA (`sm_120a`) inference server built specifically for **Meta Muse Glimmer 1.5 30B** on a single **16 GB consumer Blackwell GPU (`RTX 5070 Ti`)** — running alongside an active desktop compositor with **`~4.2 GiB` of required host RAM** (`~5.6 GiB` with vision enabled).

The server delivers full **`4.00 bpw` EXL3** model fidelity (`HQ-4.00bpw`, 6-bit `lm_head`), **`295–517 tok/s`** lossless speculative generation via **DFlash-2** (`2.8 bpw` EXL3 + `1b_r24` block-screened draft head), a **`512K` (`524 288`-token)** hybrid context window (`128K` resident in GDDR7 + overlapped PCIe Gen 5 ×16 streaming up to `512K`), **Zero-VRAM 6-bpw GPU vision** (`0.74 s` per `1080p` screenshot, `0 B` persistent VRAM), and **optional persistent multi-session hot context** (`VRAM → DDR5 → NVMe/SSD`) with zero-config startup.

Rather than wrapping PyTorch, `cuBLAS`/`cuBLASLt`, or `ggml`, every memory pool and hot CUDA kernel is written directly in C++20/CUDA strictly for `sm_120a`, linking dynamically only against **`libcudart.so.13`** and **`libpcre2-8.so.0`**.

## Why This Stack (Maximum Quality & Throughput on a Single 16 GB GPU)

Running a dense 30B multimodal model on a 16 GB GPU typically forces painful compromises — dropping weights to ~3 bpw, offloading `lm_head` to host RAM, capping context to 32K–64K, or giving up speculative decoding. This engine avoids those trade-offs through five deliberate architectural choices:

- **Full `4.00 bpw` decoder + `6-bit lm_head` in GDDR7 (`12.68 GiB`):** Placing the lossless `BF16` input embedding table (`embed_tokens`, `2.51 GiB`) in mapped pinned host RAM and stripping heavyweight frameworks keeps all 52 decoder layers of **`Honkware/Muse-Glimmer-1.5-30B-exl3-HQ-4.00bpw`** plus the 6-bit output head permanently in VRAM. Meta's `Official NVFP4` checkpoint (`16.2 GiB` of weights alone) cannot fit on a 16 GB card.
- **Lossless DFlash-2 tree speculation + `1b_r24` draft head (`1.07 GiB`):** Pairing **`Honkware/Muse-Glimmer-1.5-30B-assistant-exl3-2.8bpw`** (`931.7 MiB` VRAM, 5-layer block-diffusion drafter with `197.3 MiB` mapped host codebooks) with a `161.1 MiB` 1-bit sign-projection draft `lm_head` that rescores the top `24` candidate 128-column blocks with exact 6-bit EXL3 weights yields **`5.5–11.4` accepted tokens/step** (`~6–9×` faster code generation) with **100% greedy bit-parity** against single-token decoding and mathematically lossless rejection sampling for `temperature > 0`.
- **Hybrid `512K` `Q4_0` KV cache over PCIe Gen 5 ×16 (`0.65 GiB` VRAM + `1.37 GiB` mapped host RAM):** Muse Glimmer 1.5 uses `39` local Sliding Window Attention (`SWA`, window `2048`) layers and only `13` global NoPE layers (`GQA 16:1`, 2 KV heads). All `39` SWA layers stay in lossless `FP16` rings (`87.8 MiB`), the first `131 072` (`128K`) global positions reside permanently in GDDR7 `Q4_0` (`468.0 MiB`), and positions `128K..512K` stream layer-by-layer from mapped host RAM into a single `108.0 MiB` VRAM staging buffer overlapped behind SWA compute — sustaining **`222.4 tok/s` at `240K`** and **`188.0 tok/s` at `503K`** (`100%` 3-key NIAH).
- **Zero-VRAM 6-bpw GPU Vision (`0 B` persistent VRAM):** Image encoding runs on GPU Tensor Cores using a lazily mapped `6-bpw` EXL3 `ViT-G/14` shard (`1.351 GiB` in host RAM) whose activations and weight tiles execute entirely inside already-allocated idle engine scratch, overlay, and `108 MiB` staging pools. All four `1080p` ViT activation tensors fit directly in GDDR7, encoding a `1920×1080` screenshot (`1 008` image tokens) in **`0.74 s`** with **`0 MiB`** NVML VRAM delta.
- **Multi-session `VRAM → DDR5 → NVMe/SSD` PrefixCache:** Interleaved coding and research sessions persist `512`-token `Q4_0` global blocks, `1:1` SWA rings, and DFlash-2 KV rings across host RAM and SSD, switching back to a `69K` session from DDR5 in **`24.5 ms`** and resuming a `503K` session after a cold server restart in **`0.81 s`**.

## Real-World Performance

Measured on a single **RTX 5070 Ti 16 GB** (`300 W` TDP) + **Ryzen 5 7600** workstation running an active Linux desktop (`14.70–14.71 GiB` NVML VRAM across the entire `1K → 512K` window). The active `HQ-4.00bpw` text-decoder payload (`13.597 GB`) has a raw GDDR7 read floor of **`15.93 ms/step`** at `853.8 GB/s`: a full `M = 16` DFlash-2 draft + verify round executes in **`21.8–22.5 ms/step`** at short context, **`27.0 ms/step`** at `124K` VRAM, **`32.6 ms/step`** at `256K`, and **`48.4 ms/step`** at `496K` over PCIe 5.0 ×16.

![Prefill Throughput vs. Context Length (0 → 512K, shifted-log scale)](assets/perf_prefill.svg)

![Speculative Decode Throughput vs. Context Length (0 → 512K, shifted-log scale)](assets/perf_decode.svg)

### Real-World Highlights (Agents, Caching & Vision)

| Real-World Scenario | Input (Cached) → Out | Prefill / Restore / ViT | First Token (TTFT) | Decode Speed | Accuracy & VRAM |
| --- | ---: | ---: | ---: | ---: | --- |
| Write a Python module / refactor C++ *(greedy)* | `168–387 → 368–512 tok` | `2 120–3 450 tok/s` | `0.11–0.18 s` | **`400–517 tok/s`** (`21.8 ms`) | 4-prompt avg `341.8 tok/s` |
| Strict JSON API *(deferred RFC-8259 PDA, greedy / `temp=0.7`)* | `243 → 85–90 tok` | `~2 100 tok/s` | `0.11 s` | **`509.9` / `475.0 tok/s`** | Valid JSON in `0.27 s` total |
| Agentic parallel tool call *(streaming SSE)* | `660 → 135 tok` | `~3 100 tok/s` | `0.34 s` | **`484.6 tok/s`** (`21.4 ms`) | Tool call ready in `0.59 s` |
| Switch back to `69K` repo session *(L2 DDR5 hit)* | `69 366` (`69 322` hit) | **`24.5 ms`** DMA restore | **`0.26 s`** | **`251.3 tok/s`** (`24.9 ms`) | 3/3 NIAH · `14.70 GiB` |
| Full monorepo / book archive (`503K` cold, `128K` VRAM + `375K` RAM) | `503 466 → 145 tok` | **`1 291 tok/s`** cold prefill | `390.0 s` | **`188.0 tok/s`** (`47.5 ms`) | 3/3 NIAH · `14.71 GiB` |
| Resume `503K` session after full server restart *(L3 SSD hit)* | `503 540` (`503 466` hit) | **`809.8 ms`** SSD restore | **`1.26 s`** | **`127.1 tok/s`** (`47.5 ms`) | 3/3 NIAH · `14.71 GiB` |
| `1920×1080` screenshot (`1 008` img tok) + Turn 2 *(L2 DDR5 hit)* | `1 161` / `1 186` (`1 161` hit) | **`0.74 s`** ViT / **`0 ms`** T2 | **`1.19 s`** / **`0.15 s`** | **`404.6`** / **`267.5 tok/s`** | Exact OCR · **`0 B` VRAM Δ** |
| Ultra-high-res `1792×1792` diagram (`4 096` img tok) | `4 253` | `20.56 s` GPU ViT | `21.92 s` | **`478.5 tok/s`** | Exact OCR · **`0 B` VRAM Δ** |

*Notes:* `TTFT` measures full wall time from request arrival to the first visible `content`, `reasoning_content`, or `tool_calls` delta (including tokenization, cache restore, vision/prefill, and internal ATEM routing). Short-context prefill saturates the card's `300 W` TDP (`~2 650 MHz` sustained boost). One-time lazy mmap of the `1.351 GiB` vision shard adds `+1.16 s` on the very first image request.

## Target Hardware & Memory Footprint

| Component | Specification |
| --- | --- |
| **GPU** | NVIDIA GeForce RTX 5070 Ti 16 GB GDDR7 (`GB203`, `sm_120`, 70 SMs, `48 MiB` L2, `300 W` TDP, `896 GB/s` nominal / `853.8 GB/s` read-only / `764.7 GB/s` D2D, active desktop) |
| **Interconnect** | PCIe Gen 5 ×16 |
| **CPU** | AMD Ryzen 5 7600 (Zen 4, 6C/12T, up to `5.21 GHz`, full AVX-512) |
| **Host RAM** | **`~4.2 GiB` required** (`~5.6 GiB` with lazy vision); optional L2 session cache scales automatically to available system RAM (runs comfortably on 16 GB RAM hosts) |
| **OS / Toolchain** | Ubuntu 26.04.1 LTS (Linux `7.0.0`), Driver `595.112.07`, CUDA `13.1`, GCC `15.2.0`, CMake `4.2.3`, `libpcre2-8` `10.46` |

- **GPU VRAM (`14.70–14.71 GiB` NVML / `15 054–15 064 MiB`):** `Weights 12.68 + DFlash-2 & 1b_r24 1.07 + Hybrid 512K KV (128K VRAM + 108 MiB d_stage + 88 MiB SWA) 0.65 + Scratch/Overlay 0.05 + CUDA ctx & graphs 0.26 GiB`.
- **Required Host RAM (`~4.2 GiB` text-only / `~5.6 GiB` with vision):** `2.51 GiB` mapped pinned `embed_tokens` + `1.37 GiB` mapped cold global KV (`128K..512K`, `0 B` at `--max-seq 131072`) + `0.19 GiB` mapped DFlash-2 codebooks + `~0.15 GiB` tokenizer/runtime + `1.35 GiB` lazy-mapped vision shard *(loaded only on first image request)*.
- **Optional Multi-Session Cache (L2 RAM + L3 SSD):** `64 MiB` DMA ring + auto-sized pageable LRU RAM cache (`--prefix-cache-gb 0` disables) + optional persistent SSD cache (`--prefix-cache-dir none` disables).

## Quantization Quality (Upstream `HonkQuant` Benchmarks)

On a 16 GB GPU, **`HQ-4.00bpw`** delivers higher fidelity than Meta's larger `Official NVFP4` checkpoint — **`2.1×` lower mean KL divergence**, smaller perplexity drift, higher long-context `Top-1` agreement, and **`77.5%` greedy `HumanEval`** (`1.3 pp` from the `50.5 GiB` `BF16` reference):

| Variant | Weights | Mean KLD ↓ | Med KLD ↓ | p90 / p99 KLD ↓ | PPL (Δ) ↓ | 2K / 16K Top-1 ↑ | 16K Mean KL ↓ | KV Q4_4 KL ↓ | HumanEval ↑ |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| `BF16` *(ref)* | `50.5 GiB` | — | — | — | `6.56` | `100.0% / 100.0%` | — | — | `78.8%` |
| **`HQ-4.00bpw`** *(used)* | **`12.7 GiB`** | **`0.0152`** | **`0.0045`** | **`0.0295 / 0.2040`** | **`6.61 (+0.73%)`** | **`97.9% / 95.4%`** | **`0.0139`** | **`0.0062`** | **`77.5%`** |
| `Official NVFP4` | `16.2 GiB` | `0.0321` | `0.0126` | `0.0681 / 0.3578` | `6.69 (+1.86%)` | `96.6% / 93.3%` | `0.0303` | `0.0148` | `76.3%` |

*Source:* [`Honkware/Muse-Glimmer-1.5-30B-exl3-HQ-4.00bpw`](https://huggingface.co/Honkware/Muse-Glimmer-1.5-30B-exl3-HQ-4.00bpw) (`exllamav3/eval/qbench.py` on `wikitext-2-raw-v1`, `eval2k`, `eval16k`, and greedy `HumanEval`). Greedy decoding with DFlash-2 matches plain autoregressive decoding bit-for-bit (`100%` exact token parity).

*Active text-decoder EXL3 payload (`13.597 GB`):* `52 × 3.5 bpw` MLP gate/up (`6.047 GB`), `44 × 5 bpw + 8 × 4 bpw` MLP down (`4.187 GB`), `39 × 4 bpw + 13 × 5 bpw` attention QKVG + O (`2.354 GB`), `1 × 6 bpw` padded `lm_head` (`1.009 GB`), plus lossless `BF16` `embed_tokens` in mapped host RAM (`2.505 GiB`).

## System Architecture

![System Architecture: Hardware Memory Map and Data Flow](assets/architecture.svg)

## Multi-Session Hot Context (`VRAM → DDR5 → NVMe/SSD`)

Agentic workflows routinely interleave several independent sessions (multiple coding terminals, background research, interactive chats). Switching between sessions never triggers a cold prefill from token zero — KV state flows automatically across three tiers:

1. **L1 — VRAM:** The active session stays live on GPU (`0 ms` restore on consecutive turns; compared against L2/L3 so a longer cached branch always wins).
2. **L2 — Host RAM (optional, auto-sized LRU; `--prefix-cache-gb 0` disables):** Completed `512`-token `Q4_0` global KV blocks (`1.98 MiB` each) plus a `1:1` SWA + DFlash-2 KV snapshot (`96.2 MiB`) indexed at exact `committed_len()` transfer through a `64 MiB` double-buffered pinned DMA ring overlapped with a 3-thread CPU `CopyPool` (`24.5 ms` restore at `69K`).
3. **L3 — Persistent NVMe/SSD (optional, auto-capped to free disk; `--prefix-cache-dir none` disables):** Blocks and snapshots persist atomically (`0700`/`0600`) keyed by a model and KV-layout fingerprint. Mid-request saves perform zero synchronous disk I/O; end-of-turn SSD writes execute outside the GPU lock after the HTTP response flushes. Cold server restarts resume `503K` context across both VRAM and mapped cold host KV regions in **`809.8 ms`** (`1.26 s` TTFT).

**Cache invariants:** Single-pass `O(N)` 128-bit chained block hashing mixes `SHA-256` digests of raw image bytes so distinct images of identical resolution never collide. A unified monotonic-timestamp LRU orders each session's snapshot ahead of its descending blocks across RAM and SSD (persisted atomically in `lru.idx`), retiring inactive sessions cleanly without stranding orphaned `.blk` files or evicting shared prefix roots (`block 0`). Both prompt-end and end-of-turn boundaries are captured, truncated turns skip unmatchable mid-thought snapshots, and `--current-date` defaults to `none` so crossing midnight never invalidates prefixes.

## Quick Start & API

### Build & Prebuilt Binaries

```bash
sudo apt install cmake g++ git libpcre2-dev
cmake -B build && cmake --build build -j
ldd build/muse_glimmer_server          # CUDA dependency: libcudart.so.13 only
```

For a standalone portable binary with statically linked CUDA runtime (requires only the NVIDIA GPU driver and `libpcre2-8`, no CUDA Toolkit at runtime):

```bash
cmake -B build -DMGE_CPU_ARCH=x86-64-v3 -DMGE_STATIC_CUDART=ON && cmake --build build -j
```

GitHub Actions ([.github/workflows/build.yml](.github/workflows/build.yml)) builds and verifies both `x86_64-v3` and `znver4` standalone `sm_120a` binaries on every push and publishes `.tar.gz` archives + `SHA256SUMS.txt` automatically on version tags. *(CMake automatically fetches header-only `stb_image.h` into `third_party/stb/` on first configure.)*

### Model Artifacts

Place the three upstream artifacts inside `$MGE_MODEL_ROOT` (default `./models`, or pass paths explicitly):

| Path | Upstream Artifact | Size |
| --- | --- | --- |
| `exl3-hq-4.00bpw/` | `Honkware/Muse-Glimmer-1.5-30B-exl3-HQ-4.00bpw` | `~17 GB` |
| `dflash2-exl3-2.8bpw/` | `Honkware/Muse-Glimmer-1.5-30B-assistant-exl3-2.8bpw` | `~1.1 GB` |
| `vision-exl3/model-vision-exl3.safetensors` | 6-bpw EXL3 vision shard (`Kryzern/Ember-Glimmer-1.5-30B`) | `~1.35 GB` |

### Zero-Config Run

```bash
MGE_MODEL_ROOT=/path/to/models ./build/muse_glimmer_server
```

No extra flags are required: the server auto-sizes the GDDR7 vs. mapped host global KV split (`128K` VRAM + `384K` RAM = `512K` total), builds the 1-bit `1b_r24` draft `lm_head`, scales the host prefix cache to available RAM, selects a writable L3 SSD cache directory capped to free disk space, enables lazy GPU vision automatically when present, and defaults `--current-date` to `none`.

### CLI Options

| Flag | Default | Purpose |
| --- | --- | --- |
| `--model DIR` | `$MGE_MODEL_ROOT/exl3-hq-4.00bpw` | Base EXL3 model directory |
| `--dflash2 DIR` | `$MGE_MODEL_ROOT/dflash2-exl3-2.8bpw` | DFlash-2 EXL3 drafter directory |
| `--vision-exl3 FILE` | `$MGE_MODEL_ROOT/vision-exl3/model-vision-exl3.safetensors` | Zero-VRAM 6-bpw EXL3 vision shard |
| `--no-vision` | off | Disable GPU vision encoder |
| `--df-lm-rescore N` | `24` (`1..32`) | Exact 6-bit EXL3 128-col blocks rescored per draft slot |
| `--df-beta F` / `--df-q-beta F` | `4.0` / `9.0` | Selector score temperature and stochastic proposal sharpness |
| `--kv-dev-ctx N` | auto (`131072`) | Override VRAM-resident global KV token capacity |
| `--host ADDR` / `--port PORT` | `127.0.0.1` / `8080` | HTTP bind address and port |
| `--model-id ID` | `muse-glimmer-1.5-30b` | Model ID exposed on `/v1/models` |
| `--max-seq N` | `524288` (`512K`) | Maximum context window in tokens (aligned to 16) |
| `--prefix-cache-gb GB` | auto from RAM (`0` disables) | Optional host RAM pageable LRU prefix cache cap |
| `--prefix-cache-dir DIR\|none` | auto (`$MGE_PREFIX_CACHE_DIR` / XDG / model root / `$HOME/.cache`) | Persistent L3 SSD cache directory (`none` disables) |
| `--prefix-cache-disk-gb GB` | auto from free disk (up to `32.0`) | L3 SSD cache cap |
| `--image-max-tokens N` | `1024` (max `4096`) | Max vision tokens per image |
| `--current-date YYYY-MM-DD\|today\|none` | `none` | Optional date injected into the chat template |

### HTTP / OpenAI-Compatible API

| Method | Path | Behavior |
| --- | --- | --- |
| `GET` | `/health` | Lock-free status with `dflash2`, `vision`, `max_seq`, `kv_dev_ctx`, and atomic `prefix_cache_*` counters |
| `GET` | `/v1/models` | OpenAI-format model list |
| `OPTIONS` | `*` | CORS preflight (`204`, `Access-Control-Allow-Origin: *`) |
| `POST` | `/v1/chat/completions` | Chat completion (`stream: true/false`, multimodal, tools, JSON) |

- **Request fields:** `messages` (text or `image_url` base64 data URIs), `stream` (`false`), `max_tokens` / `max_completion_tokens` (`4096`), `temperature` (`1.0`), `top_p` (`0.95`), `top_k` (`0` = full-vocabulary exact sampling), `seed`, `stop` (string or array of stop strings; matched on `content` with streaming prefix holdback), `repetition_penalty` (`1.0`), `presence_penalty` (`0.0`), `frequency_penalty` (`0.0`), `reasoning_effort` (`low`/`medium`/`high`/`xhigh`, default `xhigh`), `tools` (including `namespace` schemas), and `response_format` (`json_object` / `json_schema` — a deferred RFC-8259/3629 PDA activates on `to=user<|message|>` so reasoning in `to=self` stays unconstrained; enforces valid JSON syntax and root container type).
- **Response fields:** Separates `reasoning_content` (`to=self`), `content` (`to=user` + non-JSON `to=commentary`), and parallel `tool_calls` (zero special-token leakage). Includes `usage.prompt_tokens_details.cached_tokens` and `timings` (`ttft_ms`, `prefill_ms`, `prefill_tok_per_s`, `restore_ms`, `cache_source` in `vram`/`ddr5`/`ssd`/`miss`, `decode_tok_per_s`, `ms_per_step`, `mean_accept`) in both non-streaming JSON responses and the final streaming SSE chunk.

```bash
# Streaming SSE
curl -N http://127.0.0.1:8080/v1/chat/completions -H "Content-Type: application/json" \
  -d '{"messages":[{"role":"user","content":"Compute 17*23."}],"reasoning_effort":"low","temperature":0,"stream":true}'

# Deferred JSON constraint (free reasoning in to=self, strict JSON in to=user)
curl -s http://127.0.0.1:8080/v1/chat/completions -H "Content-Type: application/json" \
  -d '{"messages":[{"role":"user","content":"Return JSON with city and sum (12+30)."}],"reasoning_effort":"low","response_format":{"type":"json_object"},"temperature":0}'
```

## Technical Deep Dive (`sm_120` Hardware–Software Co-Design)

### Consumer Blackwell (`sm_120`, GB203) Silicon Constraints
- **MMA throughput asymmetry:** Consumer Blackwell delivers **`175.8 TFLOPS`** with `FP16` accumulation (`mma.m16n8k16.f16`) and **`351.6 TOPS`** nominal with `INT8` (`mma.m16n8k32.s8`), while `FP32` accumulation runs at **`87.9 TFLOPS`**.
- **FP64 execution limit:** Only 2 FP64 units per SM (`1/64` of FP32 rate) make per-head, per-layer RoPE trigonometry a bottleneck unless hoisted.
- **GDDR7 & L2 hierarchy:** `70` SMs backed by `48 MiB` L2 sustain `853.8 GB/s` read-only streaming bandwidth (`ld.global.nc.L1::evict_first`) and `764.7 GB/s` D2D copy bandwidth, with `MaxBlocksPerSM = 24` and `99 KiB` opt-in SMEM per SM.
- **Selective precision compilation:** Compiled strictly for `120a-real` (`--use_fast_math` only on EXL3/draft-lmq kernels, `--ftz=true` on attention/dflash2/vision, strict IEEE on norms/RoPE/KV-quant/sampling), linking dynamically only against `libcudart.so.13` and `libpcre2-8.so.0` (or statically against `CUDA::cudart_static` with `-DMGE_STATIC_CUDART=ON` for standalone CI releases).

### Universal EXL3 Trellis GEMM & 1-Pass INT8 Wide Prefill
- **Single universal `TrellisWindow<K_BITS, HALF>` decoder (`2.0..8.0 bpw`):** Performs compile-time bit-window extraction (`__funnelshift_r` / `bfe.u32`) and MCG `mul1` dequantization in warp registers for every bitrate (`2.0..8.0 bpw`), outputting `FP16` pairs (`decode_f16`) or signed `INT8` quads (`decode_s8`).
- **Balanced lock-free split-K decode (`kBatchWarps = 4`, `kSplitOcc = 4`, `occ = 6`):** Batched `exl3_batch_kernel` packs 4 independent warps (`128` columns/CTA, `4 KiB` SMEM, `0` `__syncthreads()`, `STACK: 0`) so `mlp_gate+up` (`312` CTAs at `split = 1`), `o_proj`/`mlp_down` (`260` CTAs at `split = 5`), and `qkvg` (`272` CTAs at `split = 4`) fit cleanly across 70 SMs with strong L1 activation reuse, minimal partial-buffer traffic, and strict `FP32`-accumulated MMA (`21.4–22.5 ms/step` end-to-end).
- **Fused residual & Hadamard pipeline:** `residual_step_kernel` (`416` threads = 13 warps) fuses split-K reduction, output `had_128` + `svh`, post-RMSNorm residual add, DFlash-2 tap capture, pre-RMSNorm, and input `suh` + `had_128` rotation into one kernel. `lm_head` runs in `exl3_mma_fused_kernel` with fused output `had_128`, `svh`, and `tanh` softcap.
- **1-pass direct-to-INT8 Tensor-Core wide prefill (`kWideM = 256`, `kWideTok = 128`):** `exl3_wide_batch_kernel` uses a 3-stage `cp.async` pipeline (`48 KiB` SMEM, `2 CTAs/SM`, `0 B` spill) feeding `mma.m16n8k32.s8` directly from dequantized trellis states with per-`512`-column (`kQSeg = 512`) segment rescaling — no intermediate `FP16` weight reconstruction and no external GEMM library (`3 442 tok/s @ 2K`, `3 306 tok/s @ 16K`, `2 849 tok/s @ 64K`, `1 863 tok/s @ 256K`, `1 292 tok/s @ 496K`).

### Hybrid `512K` `Q4_0` KV Cache & Tensor-Core Attention
- **Hoisted FP64 RoPE:** `precompute_rope_cs_kernel<<<m, 64>>>` computes `m × 64` `(sin, cos)` pairs once per forward pass in FP64; all 39 SWA `qkv_prep_kernel` invocations read directly from L1/L2 (`0 ULP` drift).
- **Tensor-Core GQA 16:1 attention with base-2 softmax:** `attn_tc_kernel` processes `8` query positions × all `16` Q heads per KV head (`INT8` `m16n8k32` QK for global `Q4_0` layers, `FP16` `m16n8k16` for SWA rings and `P@V`), pre-scales queries by `kScale * log2(e)` to replace software `expf` with single-cycle `ex2.approx.ftz.f32`, overwrites scores in-place (`STACK: 0` on SWA wide), and splits `kSwaTcSplits = 8` / `kTcSplits = 32` (`kWideSplits = 2` for wide prefill) for single-pass warp-shuffle merging.
- **Overlapped PCIe Gen 5 ×16 cold KV streaming:** When `pos + rows > kv_dev_ctx` (`131 072`), `MuseGlimmerEngine` switches transparently from `kHot` to `kCold` CUDA Graphs. `kv_stage_layer_kernel<<<16, 256>>>` on `cold_stream_` streams each global layer's `[131072, pos)` `Q4_0` slice from mapped host RAM into the shared `108.0 MiB` `d_stage` buffer behind the 3 preceding SWA layers, synchronized via lightweight `cudaEventRecord`/`cudaStreamWaitEvent` graph nodes.

### DFlash-2 Tree Speculation, Exact Stochastic Sampling & Zero-VRAM GPU Vision
- **DFlash-2 + `1b_r24` draft head:** Captures 5 target hidden taps (`layers 2, 14, 26, 38, 50`), projects them into 5 sliding-window `Q8_0` KV rings (`window = 2048`), runs 5 depthwise-gated `INT8`-input EXL3 block-diffusion layers (`M = 16`), screens all `1 579` `lm_head` blocks in `1`-bit `mma.m16n8k32.s8`, rescores the top `24` blocks with exact 6-bit EXL3 weights (`draft_lmq.cu`), and builds an adaptive 16-node speculative tree on GPU using mapped host predecessor/successor codebooks.
- **8-gram verbatim burst & exact lossless sampling:** A host 8-gram `PromptLookupIndex` (`0 B` VRAM) bursts exact prompt/code repeats straight into linear `M = 16` verification (`400.2 tok/s` refactoring). Stochastic verification runs full-vocabulary penalties on GPU (`d_last_` occurrence count table), extracts exact candidate sets + exact residual tail mass (`SamplingCand`) via a 2-pass histogram kernel, applies exact candidate-filtered `JSON PDA` masking without downloading 200K logits (`475.0 tok/s` at `temp = 0.7`), and verifies with mathematically lossless Leviathan rejection sampling.
- **Zero-VRAM 6-bpw GPU Vision:** Lazily mmaps and registers `model-vision-exl3.safetensors` (`1.351 GiB`) in mapped host RAM on first image request. `VisionEncoder` sub-allocates idle engine VRAM pools (`d_overlay_`, `108 MiB` `kv_.d_stage`, `d_h_m_`, `d_xq_wide_`, `0 B` `cudaMalloc`), executes 6-bpw EXL3 ViT GEMMs with `FP16`-accumulated `mma.m16n8k16` (`KSLICE = 32`, `175.8 TFLOPS`) and fused epilogues (`WriteF32`, `BiasToF16`, `BiasResidualAddF32`, `BiasGeluF32`), fused 2D RoPE Q+K, and shared-memory tiled Tensor-Core FlashAttention-2 (`head_dim = 96`, `STACK: 0`). Warm multi-turn chats peek prefix-cache coverage and skip ViT completely (`0.15 s` TTFT).

## License

Licensed via the **MIT License** ([LICENSE](LICENSE)) — the most permissive standard OSI license compatible with adapted and linked dependencies documented in [THIRD_PARTY_LICENSES.md](THIRD_PARTY_LICENSES.md). External model artifacts are governed by their upstream licenses.
