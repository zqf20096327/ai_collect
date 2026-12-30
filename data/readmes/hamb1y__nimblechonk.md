![NimbleChonk](assets/logos/nimblechonk-logo.png)

> **## Upcoming Hardware Support
>
> Support for the following hardware is coming soon:
>
> - **CPU:** All Intel and AMD CPUs with AVX2 support.

> - **NVIDIA:** Ampere, Ada Lovelace, Hopper and Blackwell (including RTX 30, 40 and 50 series).

> - **AMD:** RDNA 3 and RDNA 4 (RX 7000 and 9000 series).

> - **Intel:** Core Ultra integrated GPUs, Intel Arc integrated graphics and Arc B-series discrete GPUs (Battlemage).

> 

> Native support for AMD and Intel GPUs is planned, with AMD GPU support already in active development.**

### One-Line Install (Linux)

```bash
curl -fsSL https://raw.githubusercontent.com/hamb1y/nimblechonk/main/install.sh | bash
```

*(Clones/updates `~/nimblechonk`, builds with Ninja `-j6`, links `~/.local/bin/nimblechonk`, interactively downloads your choice of Base / Heretic / 3bpw models, and writes `~/.config/nimblechonk/config.yaml`.)*

---

## What & Why NimbleChonk

**NimbleChonk** (`v1.2.3`) is a native Linux **C++20 / CUDA / AVX-512 / `io_uring`** inference engine and OpenAI-compatible server (with AVX-VNNI and AVX2 kernels for CPUs without AVX-512) built to run full native **MXFP4 Mistral 5 Nano (95B-A7B)** at workstation speeds on a **single 16 GB consumer GPU + 30–32 GB RAM**.

Standard `mmap` CPU/GPU offload engines thrash the Linux page cache, requantize MoE experts down to 2–3 bits (hurting squared-ReLU quality), stall for 30–60+ seconds re-prefilling agentic coding contexts, and drop GPU experts whenever you attach an image. NimbleChonk solves all four:

- **Full native MXFP4 speed on 16 GB VRAM:** **Up to 213.4 tok/s** warm decode (**177.6 tok/s** C++20 code, **161.4 tok/s** non-speculative B=1), **3,184 tok/s** BF16 Tensor Core prefill, and **512K (`2^19`) context** with all 14,336 routed experts in full native MXFP4.
- **Radix + NVMe caching built for coding agents:** **Improves cache hit rate performance from 94% to 99.98% using radix cache** — combining `msg-continue`, 1-turn `radix-turn-rewind` (survives unknown-tool rewrites & semantic JSON arg changes), multi-branch RAM checkpoints, and `0.6s` `O_DIRECT` NVMe session restores for 150K+ token chats.
  - *NVMe wear note:* Model weights (`experts2.ncx`) are **100% read-only** (`O_DIRECT` reads, zero flash wear). Default KV cache lives in VRAM (progressive FP8); optional `kv_host_kv` maps FP8 KV into **pinned host RAM** over PCIe (still zero NVMe writes). The only disk writes are optional Radix session checkpoints (`--disk-spillover off` to disable).
- **Zero-VRAM native CPU vision:** Runs the full 1.67B Pixtral ViT on CPU via hardware **AVX-512 BF16** (with AVX2 fallback) — **0 MiB GPU VRAM**, zero expert slab eviction.
- **Desktop-safe by default:** Hard + Soft CPU, RAM, and NVML VRAM guardrails keep your workstation smooth under load.

👉 **Deep dive into every kernel, quantization, I/O, vision, and caching technique:** **[OPTIMIZATIONS.md](OPTIMIZATIONS.md)**

---

## Live Console & JSON Telemetry API

![NimbleChonk SvelteKit Console](assets/nimblechonk-console.jpg)

Start the server (`nimblechonk serve`) and open `http://127.0.0.1:4001/` for the built-in SvelteKit 5 console (Telemetry via live SSE `GET /api/events`, Multimodal Chat with drag/drop/paste images, Radix/NVMe Cache Inspector + `POST /v1/tokenize`, and Live Logs). Every stat shown in the panel is also available as JSON at **`GET /api/stats`** (aliases: `/api/stats.json`, `/api/metrics`, `/api/metrics.json`).

---

## Benchmarks

Hardware: **RTX 5070 Ti 16 GB** (`sm_120`, CUDA 13.5), **Ryzen 9 9900X** (12C/24T Zen 5 AVX-512), **30 GiB DDR5**, NVMe SSD, Arch Linux — **Mistral 5 Nano 95B-A7B Heretic** (full native MXFP4, 51.4 GiB weights).

| Configuration / Workload | Precision | Decode | Prefill / Context | Residency |
|---|---|---:|---:|---|
| **Default — Peak / Math** (`gdp_nvfp4` + `MTP 192` + `head2`) | Native MXFP4 + NVFP4 GDP + exact BF16 head | **213.4 tok/s** | **3,184 tok/s** @ 33K / **512K ctx** | 3,090 VRAM + 7,468 RAM |
| **Default — Code (C++20)** | Native MXFP4 + NVFP4 GDP + exact BF16 head | **177.6 tok/s** | `224 ms` TTFT / **512K ctx** | 75% VRAM / 25% RAM / 0.1% SSD |
| **Plain B=1 (no speculation)** (`dense_fp8` + `head2`) | Native MXFP4 + MXFP8 GDP + exact BF16 head | **161.4 tok/s** | `0.00` SSD misses/tok | 79.0% VRAM hit rate |
| **12 GB GPU Preset (`+ head_q6`)** | Native MXFP4 + NVFP4 GDP + RHT-64 6-bit head | **142.5 tok/s** | **512K ctx** | **+505 VRAM expert slots** |
| **Opt-in DFlash2 B=4** (`--dflash`) | Native MXFP4 + Q4 drafter (`0.91 ms/round`) | **145.3 tok/s** | `2.11×` vs v0 drafter | `cos=0.999997` parity |
| *Standard `mmap` CPU/GPU Offload* (16 GB VRAM) | 2–3 bit requantized GGUF | *~5–35 tok/s* | Page-cache thrash | Squared-ReLU quality loss |

**CPU without AVX-512:** RTX 5070 Ti 16 GB (about 4 GiB in use by the desktop), **Core i7-14700** (8P+12E, AVX-VNNI), 64 GB DDR5 — Mistral 5 Nano 95B-A7B Base, full native MXFP4, default configuration, `nimblechonk bench --tokens 256 --repeat 11`: **183 tok/s** warm decode (median of passes 5–11; first pass 139 tok/s), no SSD misses. Prefill: **3,183 tok/s** @ 30K and **3,406 tok/s** @ 109K. Plain AVX2 (`NC_CPU_KERNEL=avx2`) decodes within about 2% of AVX-VNNI: both are limited by memory bandwidth. More workloads, context lengths and how to reproduce them: **[BENCHMARKS.md](BENCHMARKS.md)**.

> **Quantization note:** Default config quantizes only GDP `wqkvg` with RHT-128 Blackwell NVFP4 (`wo` kept MXFP8), achieving **100.00% (`256/256`) Top-1 match** and **`0.00034` median KLD** vs BF16 while freeing ~850 MiB VRAM. All 14,336 routed MoE experts remain full native MXFP4 and `lm_head` remains certified exact BF16 (`head2`).

---

## Onboarding & Usage

### 1. Install & Pick Models
```bash
# Interactive one-liner (installs binary, lets you pick Base / Heretic / 3bpw, sets active config):
curl -fsSL https://raw.githubusercontent.com/hamb1y/nimblechonk/main/install.sh | bash

# Or non-interactive with Pi coding agent setup:
curl -fsSL https://raw.githubusercontent.com/hamb1y/nimblechonk/main/install.sh | bash -s -- --models heretic --active heretic --setup-pi
```

**Prerequisites:** an x86-64-v3 CPU (AVX2; AVX-VNNI and AVX-512 are used when present, `NC_CPU_KERNEL=auto|avx512|avxvnni|avx2` overrides), `g++` 11+, `cmake`, `ninja`, `python3`, `git`, `liburing`, `libpng`, `libjpeg`, `libwebp`, and the NVIDIA driver (`libcuda.so.1`):
- **Arch:** `sudo pacman -S base-devel cmake ninja git liburing libpng libjpeg-turbo libwebp`
- **Ubuntu/Debian:** `sudo apt install build-essential cmake ninja-build git liburing-dev libpng-dev libjpeg-dev libwebp-dev`
- **Fedora:** `sudo dnf install gcc-c++ cmake ninja-build git liburing-devel libpng-devel libjpeg-turbo-devel libwebp-devel`

### 2. Run & Manage
```bash
nimblechonk serve                                 # OpenAI API on :4001 + SvelteKit console + /api/stats
nimblechonk run --image screenshot.png            # CLI chat with native 0-VRAM CPU vision (/image PATH)
nimblechonk bench                                 # Benchmark prefill + decode throughput
nimblechonk update [--check] [--yes]              # Check for or apply updates from GitHub
nimblechonk telemetry [show|reset-id|extended on|off]  # Inspect or manage telemetry
nimblechonk config                                # Print effective YAML config (~/.config/nimblechonk/config.yaml)
```

### 3. Updates & Telemetry
- **Auto-update:** `install.sh` asks `"Auto update (this is recommended)? [Y/n]"` and stores `updates.auto_update` in `~/.config/nimblechonk/config.yaml`. You can also update manually anytime with `nimblechonk update` or skip startup updates with `--no-auto-update`.
- **Basic adoption stats:** Uses a locally generated random 24-byte (48-hex) installation ID (`~/.config/nimblechonk/installation_id`) to spool daily UTC activity (DAU/WAU/MAU) and cumulative generated tokens for idempotent 00:00 UTC reporting (with missed-day catch-up). IP addresses are not retained; reset your ID anytime with `nimblechonk telemetry reset-id` and inspect the exact payload with `nimblechonk telemetry show`.
- **Opt-in extended telemetry:** Prompted during `install.sh` (or toggled via `nimblechonk telemetry extended on|off`). When enabled, additionally includes engine version, commit SHA/dirty state, public-only GitHub fork status, hardware specs & utilized hardware, active model, decode/prefill speeds, and sanitized error category counts (never raw paths, prompts, or private git remotes).
- **Offline mode:** Run with `--offline` (or set `telemetry.offline: true` / `NIMBLECHONK_OFFLINE=1`) to disable all outbound update checks and telemetry network calls.

### 4. Pre-Packed `.ncxmodel` Bundles & Vision Weights
Self-contained `.ncxmodel` bundles ship pre-compacted `experts2.ncx` (~54 GiB total, zero local build space):
- **Colab CPU packers (publish straight to HF):** [Base MXFP4](https://colab.research.google.com/github/hamb1y/nimblechonk/blob/main/colab/pack_base_mxfp4_ncxmodel.ipynb) · [Heretic MXFP4](https://colab.research.google.com/github/hamb1y/nimblechonk/blob/main/colab/pack_heretic_mxfp4_ncxmodel.ipynb)
- **Add CPU vision (`vision.safetensors`, ~3.3 GB) to an existing `.ncxmodel`:**
  ```bash
  python3 tools/ncx_fetch_vision.py --repo synthetic0x/NemoChonk-Nano-95B-A7B-Heretic --out-dir ~/models/heretic-mxfp4.ncxmodel
  ```
- **Optional low-latency Linux tuning (reversible):** `sudo ./scripts/tune-linux.sh` (`--reset` to revert).

---

## License & Attribution

MIT License — see [LICENSE](LICENSE) and [NOTICE](NOTICE). Built on kernels and tiering foundations from [ChonkStream](https://github.com/Straull/ChonkStream) (MIT License).
