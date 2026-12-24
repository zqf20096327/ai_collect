# Local-Ornith-35B-Apple-M4-Engine

[![CI](https://github.com/Zar-Manah/Local-Ornith-35B-Apple-M4-Engine/actions/workflows/ci.yml/badge.svg)](https://github.com/Zar-Manah/Local-Ornith-35B-Apple-M4-Engine/actions/workflows/ci.yml)
[![Release](https://img.shields.io/badge/Release-v1.1.0-brightgreen.svg)](https://github.com/Zar-Manah/Local-Ornith-35B-Apple-M4-Engine/releases/tag/v1.1.0)
[![Downloads](https://img.shields.io/github/downloads/Zar-Manah/Local-Ornith-35B-Apple-M4-Engine/total?color=informational)](https://github.com/Zar-Manah/Local-Ornith-35B-Apple-M4-Engine/releases)
[![Stars](https://img.shields.io/github/stars/Zar-Manah/Local-Ornith-35B-Apple-M4-Engine?style=flat)](https://github.com/Zar-Manah/Local-Ornith-35B-Apple-M4-Engine/stargazers)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Architecture](https://img.shields.io/badge/Model-Ornith--1.5--35B--A3B%20(qwen35moe)-purple.svg)](https://huggingface.co/ornith-ai/Ornith-1.5-35B-A3B)
[![Apple Silicon](https://img.shields.io/badge/Apple%20Silicon-M4%20%26%20M5%20(M1--M3%20ready)-black.svg)](#apple-silicon-compatibility-m1-to-m5)
[![Made with Passion in Spain](https://img.shields.io/badge/Made%20with%20Passion%20in-Spain%20%F0%9F%87%AA%F0%9F%87%B8-red.svg)](https://github.com/Zar-Manah)

**[Quick Start](#quick-start) · [Clean Chat UI](#clean-terminal-chat-ui-v110) · [Benchmarks](#verified-benchmarks) · [Architecture](#under-the-hood-architecture) · [CLI & Commands](#cli-reference) · [FAQ](#faq) · [Security](#security--privacy)**

**Run `Ornith-1.5-35B-A3B` (`~16.5 GB` `qwen35moe` 35B MoE) locally on a 16 GB unified-memory Apple Silicon M4 or M5 Mac — measured at `11.12 t/s` decode (`+39.5%` vs `ik_llama.cpp` at `1,519` context) with zero swap, zero Python, zero `ggml`, and a clean color-coded terminal chat UI.**

A `~16.5 GB` 35B Mixture-of-Experts model (`1.62 GB` hot backbone + `14.91 GB` sparse experts across 256 experts, top-8 routing) cannot fit inside Metal VRAM alongside macOS on a 16 GB Mac (`MLX` and standard GPU `llama.cpp` hit out-of-memory limits or swap thrashing), while stock CPU runners require custom mmap/streaming adaptation to avoid repacking gigabytes into swap. `Local-Ornith-35B-Apple-M4-Engine` solves that directly in standalone C++20: it keeps only the active backbone warm in RAM and streams sparse experts directly from the NVMe SSD on demand — delivering fast, stable 35B inference up to `131,072` context on a 16 GB machine.

---

## What's New in v1.1.0

* **Distraction-Free Terminal Chat (`--chat`):** Automatically clears the terminal and scrollback (`\x1b[2J\x1b[3J\x1b[H`) and suppresses startup banners in interactive TTYs — opening straight on `You > `.
* **Zero-Clutter Role Labels:** Replaces raw `<think>` / `</think>` tags on screen with clean `Thinking > ` and `Answer > ` prefixes (skipping `Thinking > ` automatically with `--no-think` or `/nothink`), with blank-line separation before `[prefill=... | decode=...]`.
* **Zero-Cost ANSI Color Palette:** Emits color codes once per section switch (never per token), with zero extra RAM, threads, or decode latency — bold default `You > `, muted gray `Thinking > `, calm slate blue `Answer > `, and muted red status/timing/tool lines. Respects `NO_COLOR`, `TERM=dumb`, and piped stdout/stderr.
* **Built-In Slash Commands & `MCPU` Override:** Adds `/help`, `/reset`, `/clear`, `/think`, `/nothink`, `/tools on`, `/tools off`, `/exit`, and `/quit` inside `--chat`; build for Apple M1–M3 with `make MCPU=native -j8` without editing `Makefile`.
* **Verified CI & Community Docs:** Added macOS ARM64 GitHub Actions CI, `CONTRIBUTING.md`, `SECURITY.md`, `CHANGELOG.md`, issue/PR templates, and standardized `[BENCH]` output. See [CHANGELOG.md](CHANGELOG.md) for full details.

---

## Verified Benchmarks

Measured head-to-head on **16 GB Apple Silicon M4** (8 threads, `Ornith-1.5-35B-A3B-APEX-I-Compact.gguf`, identical real multi-turn prompt of `1,519` tokens with XML tool calls, HTML code, and tool responses, `--temp 0`):

| Metric | `ik_llama.cpp` (`q6_0` KV, `-fa on`) | `Local-Ornith-35B-Apple-M4-Engine` | Improvement |
|---|---:|---:|---|
| **Cold Model Load** | `9.41s` | **`0.23s`** | **~40x faster** |
| **Long-Context Prefill (1,519 tok)** | `36.05 t/s` | **`37.27 t/s`** | **Faster prefill** |
| **Token Decode @ 1,519 Context** | `7.97 t/s` | **`11.12 t/s`** | **+39.5% faster** |
| **Greedy Output Parity vs `f16` KV** | Diverged at char 40 in `q6_0` | **100% exact (96/96 tok)** | **Lossless match** |

Additional `v1.1.0` measurements on 16 GB Apple Silicon M4:
* **Interactive `--chat` (`--temp 0.6`):** `prefill=399 (cached=0) 26.52 t/s | decode=70 14.00 t/s`
* **Synthetic micro-benchmark (`--bench --pp 256 --tg 32 --prefetch-threads 2`, hot page-cached subset):** `pp256: 45.14 t/s | tg32: 30.89 t/s`

*(Standard GPU runners such as `MLX` or stock Metal `llama.cpp` cannot fit a ~16.5 GB 35B MoE model inside 16 GB unified GPU memory alongside macOS without OOM failures or severe swap thrashing; `ik_llama.cpp` with `q6_0` KV is used above as the practical CPU/NVMe baseline.)*

---

## Clean Terminal Chat UI (v1.1.0)

Running `--chat` in a terminal opens a clean, distraction-free session with visually distinct roles (zero overhead — colors are switched once per role boundary, never per token):

```text
You > Hey, how are you?

[prefilling 399 tokens (cached=0)...]

Thinking > The user is greeting me. Let me respond warmly.

Answer > Hi! I'm doing well, thanks for asking! 😊

I'm ready to help you with whatever you need—whether that's writing code, analyzing data, answering questions, brainstorming ideas, or just working through a problem.

What's on your mind today?

[prefill=399 (cached=0) 26.52 t/s | decode=70 14.00 t/s]

You >
```

| Role / Element | Color (ANSI TTY) | Notes |
|---|---|---|
| `You > ` + user input | Default terminal foreground (bold label) | Clean, native readability |
| `Thinking > ` + reasoning | Muted gray (`90`) | Omitted when `--no-think` / `/nothink` |
| `Answer > ` + final reply | Calm slate blue (`38;5;110`) | Separates response clearly from thought |
| `[prefill=...]`, `[tool ...]`, warnings | Muted red (`38;5;131`) | Blank line separated from the reply |

Set `NO_COLOR=1` (or pipe stdout) to disable ANSI escape codes and automatically keep standard plain-text output.

### Interactive Slash Commands

| Command | Action |
|---|---|
| `/help` | List all built-in slash commands |
| `/reset`, `/clear` | Clear conversation history and `KV + DeltaNet` prefix cache |
| `/think` | Enable reasoning blocks (`<think>`, default) |
| `/nothink` | Disable reasoning blocks |
| `/tools on`, `/tools off` | Toggle local `write_file`, `read_file`, and `bash` tools |
| `/exit`, `/quit` *(or `exit`, `quit`)* | Exit cleanly and restore terminal colors |

---

## Apple Silicon Compatibility (M1 to M5)

| Chip Family | Support Status | Notes |
|---|---|---|
| **Apple M4** (Base / Pro / Max / Ultra) | **Native Prebuilt Ready** | Release binary target; `-mcpu=apple-m4`, ARM NEON `sdot`, Apple `Accelerate` AMX, and P/E asymmetric work-stealing. |
| **Apple M5** (and newer M-series) | **Works Out of the Box (Even Faster)** | Runs the prebuilt ARM64 binary directly with equal efficiency and higher speed from faster CPU, memory, and NVMe throughput. |
| **Apple M1 / M2 / M3** | **Full Architectural Compatibility** | Build from source with `make MCPU=native -j8` (verified automatically by macOS ARM64 CI). |

---

## Quick Start

### Option 1 — Download Prebuilt Binary (`Apple M4 & M5`)

Download [`Local-Ornith-35B-Apple-M4-Engine-v1.1.0-macos-arm64.tar.gz`](https://github.com/Zar-Manah/Local-Ornith-35B-Apple-M4-Engine/releases/tag/v1.1.0) (`~167 KiB` archive with the standalone `~412 KiB` binary, `README.md`, `LICENSE`, and `CHANGELOG.md`), extract it, and verify:

```bash
tar -xzf Local-Ornith-35B-Apple-M4-Engine-v1.1.0-macos-arm64.tar.gz
./Local-Ornith-35B-Apple-M4-Engine --verify-quant
```

*(Optional checksum verification: `shasum -a 256 -c SHA256SUMS.txt`. If downloaded in a browser and Gatekeeper flags it, run `xattr -d com.apple.quarantine ./Local-Ornith-35B-Apple-M4-Engine` once.)*

### Option 2 — Build from Source (`M4 / M5`, or `M1–M3` via `MCPU=native`)

Requires macOS ARM64 with Apple Clang (`xcode-select --install`) and Apple `Accelerate`:

```bash
git clone https://github.com/Zar-Manah/Local-Ornith-35B-Apple-M4-Engine.git
cd Local-Ornith-35B-Apple-M4-Engine

# Apple M4 / M5:
make -j8

# Apple M1 / M2 / M3:
# make MCPU=native -j8

./Local-Ornith-35B-Apple-M4-Engine --verify-quant
```

Expected self-test output:
```text
verify_quant_kernels: PASS
```

### Download & Run a Compatible `qwen35moe` GGUF Model

Download `Ornith-1.5-35B-A3B-APEX-I-Compact.gguf` ([`mudler/Ornith-1.5-35B-A3B-APEX-GGUF`](https://huggingface.co/mudler/Ornith-1.5-35B-A3B-APEX-GGUF)) or standard quantizations of upstream [`ornith-ai/Ornith-1.5-35B-A3B`](https://huggingface.co/ornith-ai/Ornith-1.5-35B-A3B) ([`ornith-ai/Ornith-1.5-35B-A3B-GGUF`](https://huggingface.co/ornith-ai/Ornith-1.5-35B-A3B-GGUF)):

```bash
# Download into ./models/ with Hugging Face CLI
hf download mudler/Ornith-1.5-35B-A3B-APEX-GGUF Ornith-1.5-35B-A3B-APEX-I-Compact.gguf --local-dir ./models

# Clean interactive agentic terminal chat (tools: write_file / read_file / bash + prefix cache)
./Local-Ornith-35B-Apple-M4-Engine -m ./models/Ornith-1.5-35B-A3B-APEX-I-Compact.gguf --chat

# Chat-only mode (no local file/shell tools)
./Local-Ornith-35B-Apple-M4-Engine -m ./models/Ornith-1.5-35B-A3B-APEX-I-Compact.gguf --chat --no-tools

# OpenAI-compatible HTTP/SSE server on 127.0.0.1:8099
./Local-Ornith-35B-Apple-M4-Engine -m ./models/Ornith-1.5-35B-A3B-APEX-I-Compact.gguf --server --port 8099 --prefetch-threads 2

# Raw prefill & decode micro-benchmark
./Local-Ornith-35B-Apple-M4-Engine -m ./models/Ornith-1.5-35B-A3B-APEX-I-Compact.gguf --bench --pp 256 --tg 32 --prefetch-threads 2
```

*(If `-m` is omitted, the binary auto-discovers `Ornith-1.5-35B-A3B-APEX-I-Compact.gguf` in `./`, `./models/`, and `$HOME/Models/`.)*

---

## Under the Hood: Architecture

Zero-dependency C++20 engine (`~412 KiB`, `ggml`-free, Python-free) built specifically for 16 GB Apple Silicon hybrid CPU + NVMe execution:

* **Hybrid Compute Kernels:** Dense layers and shared experts run on **Apple `Accelerate` AMX (`cblas_sgemm`)**; sparse `Q3_K` / `Q4_K` / `Q6_K` experts run on **block-outer multi-token ARM NEON `sdot` kernels** with multi-accumulator ILP.
* **NEON Flash-GQA:** Groups all 8 GQA query heads per `Q6_0` KV load, switching automatically to 4-way split Flash-Decoding at longer contexts (100% greedy parity vs `f16` KV).
* **Asymmetric Work-Stealing Pool (`M4ThreadPool`):** Dynamic tile scheduling prevents E-core tail stalls across P-core / E-core layouts (`4 P-cores + 6 E-cores` and larger Apple Silicon topologies).
* **Cooler Sustained Thermals on Fanless Apple Silicon:** Keeping the GPU idle while streaming sparse MoE slices with zero swap avoids sustained GPU power draw and swap-thrashing heat during long sessions *(formal `powermetrics` thermal comparison planned)*.

```mermaid
flowchart LR
    A[GGUF Model mmap] -->|Hot 1.62 GB Backbone| B[NEON + Accelerate AMX]
    A -->|Sparse 14.91 GB Experts| C[Async NVMe Prefetcher + MADV_RANDOM]
    B --> D[Gated DeltaNet Linear Layers]
    B --> E[Flash-GQA Q6_0 KV Attention]
    D --> F[256-Expert MoE Router Top-8]
    E --> F
    C --> F
    F -->|Block-Outer SDOT + ILP| G[M4ThreadPool P/E Work-Stealing]
    G --> H[Clean Color-Coded Terminal Chat / OpenAI HTTP-SSE Server]
```

---

## CLI Reference

| Flag | Default | Description |
|---|---|---|
| `-m, --model <path>` | auto-search | Path to `qwen35moe` GGUF (`./`, `./models/`, `$HOME/Models/`) |
| `--chat` | off | Clean interactive terminal chat with prefix cache and local tools |
| `--no-tools` | tools on | Disable local `write_file` / `read_file` / `bash` tools in `--chat` |
| `--no-think` | think on | Disable `<think>` reasoning block in `--chat` |
| `--server` | off | OpenAI-compatible `/v1/chat/completions` & `/v1/completions` HTTP/SSE server |
| `--host IP` / `--port N` | `127.0.0.1:8099` | Server bind address and port (`--separate-reasoning`, `--verbose`) |
| `-p, --prompt TEXT` | none | Single prompt completion (combine with `--chat` for single-turn ChatML) |
| `-t, --threads <N>` | `8` | Asymmetric P/E work-stealing compute worker threads |
| `--prefetch-threads <N>` | `2` | Async NVMe expert prefetch threads (`0` disables) |
| `--pin-hot` / `--no-warm` | warm on | Optionally `mlock` `~1.6 GB` hot backbone or skip startup warm-touch |
| `-c, --ctx <N>` | `131072` | Maximum context length |
| `-n, --max-tokens <N>` | `-1` (unlimited) | Maximum generated tokens per turn |
| `--temp <float>` | `0.6` chat / `0` raw | Sampling temperature (`0` for greedy) |
| `--bench` | off | Synthetic micro-benchmark (`--pp 128`, `--tg 32`) |
| `--verify-quant` | off | Built-in NEON SDOT quantized kernel & Flash-GQA parity self-test |

---

## FAQ

**Can a ~16.5 GB 35B MoE model really run fast on a 16 GB Apple Silicon Mac?**  
Yes. Only `1.62 GB` of hot backbone weights stay warm in RAM. The `14.91 GB` of sparse MoE experts stay on NVMe behind `MADV_RANDOM` `mmap` with async prefetching — avoiding Metal VRAM exhaustion and macOS swap thrashing.

**Does the new v1.1.0 colored terminal chat slow down generation?**  
No. ANSI escape codes are emitted once per role change (`You >`, `Thinking >`, `Answer >`, status line) — never per token — and rendered natively by the terminal emulator with zero extra RAM, threads, or compute.

**How does `Local-Ornith-35B-Apple-M4-Engine` compare with `ik_llama.cpp` on 16 GB M4?**  
At `1,519` tokens context with identical greedy prompts, cold load drops from `9.41s` to `0.23s`, decode rises from `7.97 t/s` to `11.12 t/s` (+39.5%), and compact `Q6_0` KV maintains 100% greedy token parity (96/96) against `f16` KV.

**Does it work on Apple M1, M2, M3, and M5?**  
Yes. M4 and M5 run the prebuilt release binary directly; M1–M3 build cleanly from source via `make MCPU=native -j8`.

**Is it compatible with OpenAI-API clients and GUIs?**  
Yes. Start `--server --port 8099 --prefetch-threads 2` to expose `/v1/chat/completions` and `/v1/completions` over HTTP/SSE (add `--separate-reasoning` if your client expects `reasoning_content` separately from `content`).

---

## Security & Privacy

* **100% Local Execution:** Inference, tokenization, KV/DeltaNet caching, and terminal rendering run strictly on-device with zero cloud calls and zero telemetry. `--server` binds to `127.0.0.1` by default.
* **Optional Local Tools:** Local `--chat` tools (`write_file`, `read_file`, `bash`) can be disabled anytime with `--no-tools` or `/tools off`.
* **Clean Repository:** Zero hardcoded user paths, credentials, or device fingerprints. See [SECURITY.md](SECURITY.md).

---

## Contributing & Acknowledgements

* Contributions, benchmarks on M1–M5 hardware, and bug reports are welcome — see [CONTRIBUTING.md](CONTRIBUTING.md).
* **GGUF & Block Quantization Specification:** Built cleanly from scratch (`ggml`-free) implementing the open [GGUF](https://github.com/ggerganov/ggml) container specification and `Q3_K` / `Q4_K` / `Q6_K` / `Q6_0` block layouts designed by Georgi Gerganov and contributors.
* **Model Weights:** [`Ornith-1.5-35B-A3B`](https://huggingface.co/ornith-ai/Ornith-1.5-35B-A3B) and community APEX-I quantizations [`mudler/Ornith-1.5-35B-A3B-APEX-GGUF`](https://huggingface.co/mudler/Ornith-1.5-35B-A3B-APEX-GGUF).

---

## License

The `Local-Ornith-35B-Apple-M4-Engine` source code and release binaries are distributed under the [MIT License](LICENSE). Model weights (`Ornith-1.5-35B-A3B` and compatible GGUFs) are separate third-party artifacts governed by their respective upstream licenses.  
**Crafted with passion in Spain 🇪🇸 by [Zar-Manah](https://github.com/Zar-Manah).**
