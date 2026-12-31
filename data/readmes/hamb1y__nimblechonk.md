![NimbleChonk](assets/logos/nimblechonk-logo.png)

### v1.4 hardware support

Linux with NVIDIA CUDA remains the default build. Status below reflects maintainer verification for v1.4.0 — anything not marked verified has **not** had live inference checked by the maintainers.

| Target | Build path | Status |
|---|---|---|
| NVIDIA Blackwell RTX (`sm_120`) | CUDA with runtime NVRTC target selection; set `NC_NVRTC` to override compiler discovery | **Verified** — live inference and benchmarks on RTX 5070 Ti |
| NVIDIA Ampere, Ada, Hopper, Blackwell DC | Same CUDA/NVRTC path | **Compile-checked only** — two representative kernels compiled for nine targets via NVRTC; no maintainer live inference on those SKUs |
| AMD RX 6800 (`gfx1030`), RDNA 3/4 (`gfx11`/`gfx12`) | [Experimental Linux HIP build](docs/hip.md) with ROCm, HIPRTC and wave32 | **Experimental** — builds for the targets; not hardware-validated by the maintainers (no ROCm SDK on dev machines). Based on contributor RX 6800 testing (#8) |
| Windows x64 with NVIDIA | [Preliminary Windows build](docs/WINDOWS.md) with Visual Studio 2022, clang-cl, Ninja and vcpkg | **Experimental** — not built or run on Windows by the maintainers. Based on contributor RTX 5080 testing (#5) |

See the [GPU backend layout](docs/GPU_BACKENDS.md) and [v1.4 release notes](CHANGELOG.md) for configuration migration and verification.

### One-Line Install (Linux)

```bash
curl -fsSL https://raw.githubusercontent.com/hamb1y/nimblechonk/main/install.sh | bash
```

*(Downloads the prebuilt Linux x86_64 release binary from GitHub Releases — no compiler required — links `~/.local/bin/nimblechonk`, interactively downloads your model bundle, and writes `~/.config/nimblechonk/config.yaml`. Use `--from-source` to build from a checkout instead. Windows x64 users can grab the release `.zip` from the [Releases page](https://github.com/hamb1y/nimblechonk/releases).)*

---

## What & Why NimbleChonk

**NimbleChonk** is a native **C++20 / CUDA / AVX-512 / AVX-VNNI / AVX2 / `io_uring`** inference engine and OpenAI-compatible server built to run **Mistral 5 Nano (95B-A7B)** at workstation speeds on a **single 16 GB consumer GPU + 30–32 GB RAM**.

Standard `mmap` offload engines thrash the Linux page cache, stall for 30–60+ seconds re-prefilling agentic coding sessions, and evict GPU experts whenever you attach an image. NimbleChonk fixes all of those:

- **Native MXFP4 speed on 16 GB VRAM:** Up to **213.4 tok/s** warm decode (**177.6 tok/s** C++20 code, **161.4 tok/s** non-speculative B=1), warm large-prompt prefill ingest up to **3,406 tok/s @ 109K tokens** (cold first-touch prefill is SSD-bound — ~580 tok/s at 5K tokens; see Benchmarks), and **512K context** (up to 1M via zero-VRAM host KV) with all 14,336 routed experts in full native MXFP4.
- **Radix + NVMe caching built for coding agents:** Prefix reuse via the radix cache (`msg-continue`, 1-turn rewind, multi-branch RAM checkpoints, and ~0.6 s `O_DIRECT` NVMe restores for 150K+ token sessions) so multi-turn agent sessions don't re-prefill unchanged history.
  - *NVMe wear note:* Expert weights (`experts2.ncx`) are **read-only** (`O_DIRECT` reads, zero flash wear). Default KV cache lives in VRAM (progressive FP8); optional `kv_host_kv` maps FP8 KV into **pinned host RAM** over PCIe (zero NVMe writes). Only optional Radix session checkpoints write to disk (`--disk-spillover off` disables them).
- **Zero-VRAM CPU vision:** Runs the 1.67B Pixtral ViT completely on CPU via **AVX-512 BF16** (with AVX2 fallback) — **0 MiB GPU VRAM**, zero expert eviction.
- **Desktop-safe guardrails:** Hard + Soft CPU, RAM, and NVML VRAM limits keep your desktop responsive under load.
- **Custom ultra-low-bit quant format:** See **[CXR2](https://github.com/hamb1y/cxr2)** for our lookup-free `ALU-TCQ` MoE quantization format (`CR37`, 2.49 bpw).

👉 **Full kernel, caching, vision, and quantization breakdown:** **[OPTIMIZATIONS.md](OPTIMIZATIONS.md)**

---

## Live Console & JSON Telemetry API

![NimbleChonk SvelteKit Console](assets/nimblechonk-console.jpg)

Run `nimblechonk serve` and open `http://127.0.0.1:4001/` for the built-in SvelteKit 5 console (live SSE telemetry, multimodal chat with image paste/drop, Radix/NVMe cache inspector, and live logs). Every metric in the panel is exposed as JSON at **`GET /api/stats`** (`/api/stats.json`, `/api/metrics`).

---

## Benchmarks

Hardware: **RTX 5070 Ti 16 GB** (`sm_120`), **Ryzen 9 9900X** (Zen 5 AVX-512), **30 GiB DDR5**, NVMe SSD, Arch Linux — **Mistral 5 Nano 95B-A7B Heretic** (native MXFP4 `CR53`).

**Measured on v1.4.0** (greedy/temp=0 unless noted, draft head + MTP on, serving config, automatic RAM/VRAM):

| Workload | Decode | Prefill |
|---|---|---|
| `bench`, Svelte prompt (45 tok) × 512 gen, 3 passes | 78.0 tok/s cold → **164.8 / 168.1 tok/s warm** (bit-identical greedy output all passes) | n/a — prompt below ingest threshold |
| pi coding-agent run, medium effort (Svelte app built end-to-end, 8 requests, 11,467 gen tokens) | median **169.9**, mean **168.8**, 1% low **81.8**, 0.1% low **72.6 tok/s** (50-token windows); per-request engine decode 62–198 tok/s | Cold 4,850-token prompt: **581 tok/s** TTFT-bound (SSD-distinct experts); later requests ~85–99% radix-cached |

Reference numbers from earlier releases (same hardware class, pre-v1.4 kernel parity fix) for context:

| Configuration / Workload | Precision | Decode | Prefill / Context | Residency |
|---|---|---:|---:|---|
| **Default — Peak / Math** | Native MXFP4 + RHT4 GDP + exact BF16 head | **213.4 tok/s** | **3,184 tok/s** @ 33K / **512K ctx** | 3,090 VRAM + 7,468 RAM |
| **Default — Code (C++20)** | Native MXFP4 + RHT4 GDP + exact BF16 head | **177.6 tok/s** | `224 ms` TTFT / **512K ctx** | 75% VRAM / 25% RAM / 0.1% SSD |
| **Plain B=1 (no spec)** | Native MXFP4 + MXFP8 GDP + exact BF16 head | **161.4 tok/s** | `0.00` SSD misses/tok | 79.0% VRAM hit rate |
| **12 GB GPU Preset (`+ head_q6`)** | Native MXFP4 + RHT4 GDP + 6-bit head | **142.5 tok/s** | **512K ctx** | **+505 VRAM expert slots** |

**Non-AVX-512 CPU:** RTX 5070 Ti 16 GB + **Core i7-14700** (AVX-VNNI) + 64 GB DDR5 — **183 tok/s** warm decode, **3,406 tok/s** warm prefill @ 109K tokens (prefill scales with prompt length: 265 tok/s @ 717 tokens → 3,406 tok/s @ 109K; plain AVX2 within ~2%). Full numbers & reproduction commands: **[BENCHMARKS.md](BENCHMARKS.md)**.

> **Quantization note:** On a short 256-position check, the default config achieved **100.00% (`256/256`) Top-1 match** and **`0.00034` median KLD** vs BF16 while freeing ~850 MiB VRAM. All 14,336 routed experts stay full native MXFP4 and `lm_head` stays certified exact BF16 (`head2`). A [community full-vocabulary comparison](https://github.com/hamb1y/nimblechonk/issues/10) over 4,088 positions reported 95.377% Top-1 agreement and 0.012339 mean KLD with NVFP4 GDP, versus 96.526% and 0.007746 with MXFP8 GDP. The reference model and sample differ from the short check.

---

## Install & Usage

### Prerequisites
x86-64-v3 CPU (AVX2; AVX-VNNI & AVX-512 auto-detected, override via `NC_CPU_KERNEL=auto|avx512|avxvnni|avx2`), `python3`, the runtime libraries `liburing`, `libpng`, `libjpeg`, `libwebp`, and the NVIDIA driver (`libcuda.so.1`):
- **Arch:** `sudo pacman -S liburing libpng libjpeg-turbo libwebp`
- **Ubuntu/Debian:** `sudo apt install liburing2 libpng16-16 libjpeg-turbo8 libwebp7`
- **Fedora:** `sudo dnf install liburing libpng libjpeg-turbo libwebp`

Building from source (`install.sh --from-source`) additionally needs `g++` 11+, `cmake`, `ninja`, `git`, and the development headers (`base-devel cmake ninja git liburing-dev libpng-dev libjpeg-dev libwebp-dev` or your distro's equivalents).

### Commands
```bash
nimblechonk serve                                 # OpenAI API on :4001 + SvelteKit console + /api/stats
nimblechonk run --image screenshot.png            # CLI chat with native 0-VRAM CPU vision (/image PATH)
nimblechonk bench                                 # Benchmark prefill + decode throughput
nimblechonk doctor                                # Check GPU, RAM, CPU SIMD, io_uring, and model health
nimblechonk update [--check] [--yes]              # Check for or apply updates from GitHub
nimblechonk telemetry [show|reset-id|extended on|off]  # Inspect or manage telemetry
nimblechonk config                                # Print effective ~/.config/nimblechonk/config.yaml
```

### Updates & Telemetry
- **Auto-update:** `install.sh` asks `"Auto update (this is recommended)? [Y/n]"` (`updates.auto_update` in `config.yaml`). Skip with `--no-auto-update`.
- **Basic adoption stats:** Uses a locally generated random 24-byte (48-hex) ID (`~/.config/nimblechonk/installation_id`) to spool daily UTC activity (DAU/WAU/MAU) and cumulative generated tokens for idempotent 00:00 UTC reporting. IP addresses are not retained; reset anytime with `nimblechonk telemetry reset-id` or inspect with `nimblechonk telemetry show`.
- **Opt-in extended telemetry:** Prompted during `install.sh` (or `nimblechonk telemetry extended on|off`). Adds engine version, commit SHA/dirty state, public-only GitHub fork status, hardware specs, active model, speeds, and sanitized error categories (never prompts, raw paths, or private remotes).
- **Offline mode:** Pass `--offline` (or set `telemetry.offline: true` / `NIMBLECHONK_OFFLINE=1`) to disable all outbound update and telemetry network calls.

### `.ncxmodel` Bundles & Vision Weights
- **Colab CPU packers:** [Base MXFP4](https://colab.research.google.com/github/hamb1y/nimblechonk/blob/main/colab/pack_base_mxfp4_ncxmodel.ipynb) · [Heretic MXFP4](https://colab.research.google.com/github/hamb1y/nimblechonk/blob/main/colab/pack_heretic_mxfp4_ncxmodel.ipynb)
- **Add CPU vision (`vision.safetensors`, ~3.3 GB):**
  ```bash
  python3 tools/ncx_fetch_vision.py --repo synthetic0x/NemoChonk-Nano-95B-A7B-Heretic --out-dir ~/models/heretic-mxfp4.ncxmodel
  ```
- **Optional reversible Linux tuning:** `sudo ./scripts/tune-linux.sh` (`--reset` to revert).

---

## Contributing & License

See **[AGENTS.md](AGENTS.md)** for repository architecture, build/test commands, and engineering standards.

**Hamb License 1.0** (BSD 3-Clause + Attribution + No Major Commercial + Hard-Fork Notice) — see [LICENSE](LICENSE), [NOTICE](NOTICE), and the [hamb-license repository](https://github.com/hamb1y/hamb-license). Adapted from [ChonkStream](https://github.com/Straull/ChonkStream) (MIT License) for core kernels, tiering foundations, and ideas; ChonkStream-derived portions remain under the MIT License.
