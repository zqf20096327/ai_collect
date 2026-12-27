# ferrum-llm

[![CI](https://github.com/Harsh22-06/ferrum-llm/actions/workflows/ci.yml/badge.svg)](https://github.com/Harsh22-06/ferrum-llm/actions/workflows/ci.yml)
[![Release](https://img.shields.io/github/v/release/Harsh22-06/ferrum-llm?label=Apple%20Silicon)](https://github.com/Harsh22-06/ferrum-llm/releases/latest)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

A scratch quantized Transformer & multimodal vision inference engine in **Rust** for **Apple Silicon**, built with **zero ML frameworks** and only 5 runtime crates (`memmap2`, `rayon`, `half`, `rustc-hash`, `clap`).  
Runs **Qwen2/2.5/3**, **Llama-3**, and **Gemma 1/2/3** (including **native Gemma-3 SigLIP vision**) on **Apple Metal GPU (v5)** and **ARMv8.2 `SDOT` CPU**, paired with a **Suffix Automaton speculative decoder** and a native **SwiftUI macOS app**.

### At a Glance
- **Metal GPU v5 (`90–94%` vanilla decode, `95–103%` prefill, up to `2.05×` `llama.cpp` with SAM):** Zero-SMEM `NR=2` batched verify kernels, fused `B=1`/`B=2..17` QKV + SwiGLU/GeGLU + Gemma-3 post-norm, Metal 4 `mpp::tensor_ops::matmul2d` GEMMs + `fa_tensor` FlashAttention (with automatic Metal 3 fallback on M1–M4), and `MTLResidencySet` pinning. Beats `llama.cpp` prefill on **Llama-3.2-1B**, **Gemma-3-1B**, and **Gemma-3-4B**, and reaches **`1.48–1.66×` average / `1.94–2.05×` peak** vs `llama.cpp` vanilla with lossless SAM decoding.
- **Native Multimodal Vision + Apple Vision OCR:** From-scratch 27-layer **Gemma-3 SigLIP (`mmproj`)** encoder on Metal 4 tensor cores (`fa_vit_tensor_d72_h` + direct-tensor FP16 GEMMs) encodes `896×896` images into 256 bidirectional soft tokens in **~0.92s** on Apple M5. Text-only models automatically fall back to on-device Apple Vision OCR (`VNRecognizeTextRequest`) in `Ferrum.app`.
- **Model-free speculative decoding:** Blumer's online Suffix Automaton (`O(1)` amortized) + `O(1)` KV rollback + **0-ULP batch invariance** across all 9 GGML dtypes — 100% bit-for-bit identical to vanilla greedy decoding.
- **Native macOS app (`Ferrum.app`):** Zero-package SwiftUI client with 40 Hz coalesced streaming, pure-Swift syntax-highlighted code blocks, clickable image lightbox, codebase folder picker, Qwen3 `<think>` disclosure cards + Fast/Think toggle, parallel HTTP Range Hugging Face downloader (`⌘D`), model capability icons (`eye`/`brain`/`</>`), and collapsible Analytics sidebar (`⌘⌥I`).

---

## Install (Apple Silicon)

### Prebuilt Release (`macOS 14+`, `arm64`)
Download from [**Releases**](https://github.com/Harsh22-06/ferrum-llm/releases/latest):
- **`Ferrum-v0.3.0-arm64.zip`** — native macOS app (`Ferrum.app`) with bundled engine.
- **`ferrum-llm-v0.3.0-aarch64-apple-darwin.tar.gz`** — standalone CLI + OpenAI Vision HTTP/SSE server binary.

```bash
# First launch for ad-hoc signed Ferrum.app (clears quarantine flag)
unzip Ferrum-v0.3.0-arm64.zip && xattr -cr Ferrum.app && open Ferrum.app
```

### Build from Source
```bash
cargo build --release
chmod +x macos/build_app.sh && ./macos/build_app.sh
open Ferrum.app
```

---

## Benchmarks (Apple M5, 16 GB Unified Memory)

Measured head-to-head against **`llama-bench`** (`-ngl 99 -fa 1`, Metal backend) on the exact same `.gguf` files (Apple M5: 4 P-cores + 6 E-cores, 8 GPU cores, Metal 4). All `ferrum-llm` speculative runs verified **100% Lossless `PASS`** (`--benchmark -n 256 --max-draft-len 7`).

### Metal v5 vs. `llama.cpp` — Decode (`tg256`), Speculative SAM, & Prefill (`pp512`)

| Model | `ferrum` Vanilla | `llama.cpp` Vanilla | Vanilla % | `ferrum` **Spec Avg** | `ferrum` **Spec Peak** | **Spec Avg vs `llama`** | **Spec Peak vs `llama`** | `ferrum` `pp512` | `llama.cpp` `pp512` | `pp512` % |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| `Qwen2.5-0.5B Q4_0` | 223.28 tok/s | 261.68 tok/s | 85.3% | **435.02 tok/s** | **513.59 tok/s** | **1.66×** | **1.96×** | 6,439 tok/s | 8,724 tok/s | 73.8% |
| `Qwen3-0.6B Q8_0` | 144.24 tok/s | 166.98 tok/s | 86.4% | **160.19 tok/s** | **167.81 tok/s** | **0.96×** | **1.00×** | 6,039 tok/s | 6,591 tok/s | 91.6% |
| `Llama-3.2-1B Q4_K_M` | 120.29 tok/s | 127.82 tok/s | **94.1%** | **204.26 tok/s** | **247.59 tok/s** | **1.60×** | **1.94×** | **3,603 tok/s** | 3,515 tok/s | **102.5%** |
| `Gemma-3-1B Q4_K_M` | 87.04 tok/s | 116.97 tok/s | 74.4% | **188.73 tok/s** | **239.35 tok/s** | **1.61×** | **2.05×** | **4,486 tok/s** | 4,358 tok/s | **102.9%** |
| `Qwen2.5-Coder-3B Q4_K_M` | 51.67 tok/s | 56.20 tok/s | **91.9%** | **83.17 tok/s** | **111.63 tok/s** | **1.48×** | **1.99×** | 1,190 tok/s | 1,240 tok/s | **96.0%** |
| `Qwen3-4B Q4_K_M` | 40.20 tok/s | 44.48 tok/s | **90.4%** | **41.02 tok/s** | **42.65 tok/s** | **0.92×** | **0.96×** | 883 tok/s | 931 tok/s | **94.9%** |
| `Gemma-3-4B Q4_K_M` | 40.93 tok/s | 44.79 tok/s | **91.4%** | **73.66 tok/s** | **89.08 tok/s** | **1.64×** | **1.99×** | **1,100 tok/s** | 1,070 tok/s | **102.8%** |

*Notes: `Qwen3` models run with `<think>` reasoning enabled by default (lower verbatim repetition, zero slowdown thanks to adaptive SAM cooldown); toggling `/no_think` boosts Qwen3-4B speculative decode to `1.56×+`. Set `FERRUM_METAL_TENSOR_DISABLE=1` to force the Metal 3 `simdgroup_matrix` fallback path used on M1–M4 Macs.*

### Native Gemma-3-4B SigLIP Vision (`mmproj-F16.gguf`, `896×896` → 256 soft tokens)

| Stage | Metal v4 (Initial) | Metal v5 (Final) | Speedup |
| :--- | ---: | ---: | ---: |
| SigLIP 27-layer Vision Encode (`896×896`) | 2,691.2 ms | **921.8 ms** | **2.92× faster** |
| Multimodal Prefill (~290 tok, bidirectional image span) | 545.8 tok/s | **709.0 tok/s** | **+29.9%** |
| Multimodal Decode (`gemma-3-4b-it-q4_k_m`) | 35.9 tok/s | **40.8–42.7 tok/s** | **+13.4–25.7%** |

<details>
<summary><strong>More benchmarks:</strong> CPU vs. <code>llama.cpp</code> & Criterion NEON <code>SDOT</code> microbenchmarks</summary>

#### CPU Vanilla (`tg256` & `pp~227` vs `llama.cpp` `-ngl 0`)

| Model | `ferrum` CPU `tg` | `llama.cpp` CPU `tg` | % | `ferrum` CPU `pp` | `llama.cpp` CPU `pp` | % |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: |
| `Qwen2.5-0.5B Q4_0` | 118.66 tok/s | 195.02 tok/s | 60.8% | 497.66 tok/s | 1,004.70 tok/s | 49.5% |
| `Qwen3-0.6B Q8_0` | 77.14 tok/s | 104.08 tok/s | 74.1% | 357.18 tok/s | 558.74 tok/s | 63.9% |
| `Llama-3.2-1B Q4_K_M` | **72.22 tok/s** | 60.92 tok/s | **118.5%** | **156.46 tok/s** | 143.36 tok/s | **109.1%** |
| `Qwen2.5-Coder-3B Q4_K_M` | **30.66 tok/s** | 23.78 tok/s | **128.9%** | **58.97 tok/s** | 50.10 tok/s | **117.7%** |

#### Criterion CPU Kernel Microbenchmarks (`benches/inference_bench.rs`)

| Format (Shape) | Batch `B` | Scalar | `neon_f32` | **`neon_sdot`** | `SDOT` vs Scalar |
| :--- | ---: | ---: | ---: | ---: | ---: |
| `Q4_0` (`4864 × 896`) | 1 / 8 / 16 | 572 µs / 2.43 ms / 4.69 ms | 116 µs / 266 µs / 1.04 ms | **59.1 / 125.7 / 233.2 µs** | **9.7× / 19.3× / 20.1×** |
| `Q8_0` (`4864 × 896`) | 1 / 8 / 16 | 963 µs / 4.31 ms / 7.08 ms | 122 µs / 311 µs / 866 µs | **67.6 / 128.1 / 246.1 µs** | **14.2× / 33.7× / 28.8×** |
| `Q4_K` (`4864 × 1024`) | 1 / 8 / 16 | 1.67 ms / 5.43 ms / — | 839 µs / 789 µs / — | **54.2 / 155.9 / 294.3 µs** | **30.9× / 34.9× / —** |
| `Q6_K` (`4864 × 1024`) | 1 / 8 / 16 | 1.88 ms / 5.00 ms / 8.98 ms | 1.09 ms / 640 µs / 1.25 ms | **63.4 / 166.1 / 330.4 µs** | **29.7× / 30.1× / 27.2×** |

- `sam_extend_1024`: **30.27 µs** (~30 ns/token) · `sam_propose_draft`: **11.27 ns** · `sam_propose_adaptive_draft`: **11.79 ns**

</details>

---

## Architecture

```mermaid
flowchart LR
    GGUF["GGUF v2/v3 (mmap2)"] --> Parser["gguf.rs + tokenizer.rs"]
    Img["Image / mmproj"] --> Vision["vision.rs\n(SigLIP Metal 4 Tensor ViT)"]
    Parser --> GPU["metal.rs + kernels.metal + kernels_m4.metal\n(Metal v5 Tensor GEMM/FA + 0-ULP Verify)"]
    Parser --> CPU["model.rs + quant.rs\n(ARMv8.2 SDOT + f16 KV)"]
    Vision --> Engine
    SAM["sam.rs\n(O(1) recency draft)"] --> Engine["engine.rs\n(Verify + Bonus + O(1) Rollback)"]
    GPU --> Engine
    CPU --> Engine
    Engine --> CLI["main.rs\n(CLI / --image / --verify / --benchmark)"]
    Engine --> Server["server.rs + web_ui.html\n(OpenAI Vision HTTP/SSE + Web Studio)"]
    Server --> App["Ferrum.app\n(Native SwiftUI + Apple Vision OCR)"]
```

- **9 GGML dtypes in MSL & CPU:** `F32`, `F16`, `BF16`, `Q4_0`, `Q5_0`, `Q8_0`, `Q4_K`, `Q5_K`, `Q6_K`.
- **Dual-library Metal 3 + Metal 4 compilation:** `MTLMathModeFast` for prefill GEMMs, FlashAttention, RoPE, norms, and vision; `MTLMathModeSafe` + `MTLMathFloatingPointFunctionsPrecise` for exact 0-ULP decode and speculative verification. On Apple M5+ (`MTLGPUFamilyMetal4` / `Apple10`), `kernels_m4.metal` compiles at runtime with `MTLLanguageVersion4_0` to run direct-tensor `mpp::tensor_ops::matmul2d` GEMMs, `fa_tensor_d{64,128,256}` LLM FlashAttention, and `fa_vit_tensor_d72_h` SigLIP Vision FlashAttention — automatically falling back to Metal 3 on M1–M4 Macs.
- **Zero-copy weights & residency pinning:** Page-aligned `newBufferWithBytesNoCopy` over `memmap2`, `MTLResidencySet` (macOS 15+), plain-C command buffer encoding with `commandBufferWithUnretainedReferences`, and `MTLDispatchTypeConcurrent` encoders.
- **No external runtime stack:** Zero `tokio`, `serde`, `regex`, or Swift packages — the HTTP/1.1 + SSE server, JSON parser, base64 decoder, syntax highlighter, and embedded Web Studio UI are written from scratch.

---

## Supported Models

Support is **per architecture, not per parameter count** (hyperparameters come dynamically from `{arch}.*` GGUF metadata):

| Architecture | Tokenizers | Vision | Status |
| :--- | :--- | :--- | :--- |
| **Gemma 1 / 2 / 3** (`gemma`, `gemma2`, `gemma3`) | SentencePiece (`▁`) | **Native SigLIP (`mmproj`)** on Gemma-3 4B+ | **Verified** (`1B`, `4B` + `mmproj-F16`, CPU + Metal) |
| **Qwen2 / Qwen2.5** (`qwen2`) | GPT-2 byte-level BPE | Apple Vision OCR fallback | **Verified** (`0.5B Q4_0`, `3B Q4_K_M`, `7B Q4_K_M`, CPU + Metal) |
| **Qwen3 dense** (`qwen3`) | GPT-2 byte-level BPE | Apple Vision OCR fallback | **Verified** (`0.6B Q8_0`, `4B Q4_K_M`, CPU + Metal) |
| **Llama 3 / 3.1 / 3.2** (`llama`) | GPT-2 byte-level BPE | Apple Vision OCR fallback | **Verified** (`1B Q4_K_M`, CPU + Metal) |
| **Llama 2 / Mistral v0.x** (`llama`) | SentencePiece (`▁` + `<0xXX>`) | Apple Vision OCR fallback | **Unit-tested** (tokenizer round-trip) |

---

## CLI & Server Usage

```bash
# Inspect any GGUF file
ferrum-llm --inspect models/gemma-3-4b-it-q4_k_m.gguf

# Generate (--device auto|metal|cpu, --mode spec|vanilla, --max-draft-len 7)
ferrum-llm -m models/qwen2.5-coder-3b-instruct-q4_k_m.gguf -n 256 \
  -p "Write an iterative Rust binary search function."

# Native Gemma-3 Vision (auto-discovers compatible *mmproj*.gguf in the same folder)
ferrum-llm -m models/gemma-3-4b-it-q4_k_m.gguf --image photo.png \
  -p "Describe what is in this image."

# Pipe stdin or attach files (ideal for SAM speculative refactoring)
git diff | ferrum-llm -m models/qwen2.5-coder-3b-instruct-q4_k_m.gguf -p "Summarize these changes."
ferrum-llm -m models/qwen2.5-coder-3b-instruct-q4_k_m.gguf --file src/kv_cache.rs \
  -p "Add a doc comment to every public method."

# OpenAI-compatible HTTP/SSE + Vision server & embedded Web Studio UI
ferrum-llm -m models/gemma-3-4b-it-q4_k_m.gguf --serve --open --port 8080

# Bit-for-bit greedy parity check & built-in 3-prompt benchmark
ferrum-llm -m models/gemma-3-1b-it-q4_k_m.gguf --device metal --verify -n 128 -p "Write is_prime in Rust."
ferrum-llm -m models/qwen2.5-coder-3b-instruct-q4_k_m.gguf --device metal --benchmark -n 256
```

Pass `"ferrum_trace": true` in `POST /v1/chat/completions` SSE requests for per-token speculative provenance events (`draft_accepted`, `bonus`, `target_correction`, `standard`, `prefill`), or pass OpenAI `image_url` data URIs (`data:image/...;base64,...`) for multimodal vision requests.

---

## License

MIT — see [LICENSE](LICENSE).
