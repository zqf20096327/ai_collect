# ⚡ VeloceRS

Zero-Python, Hardware-Aware Local LLM Engine & NVMe Virtual-RAM Orchestrator in Pure Rust.

![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)
![Rust: Edition 2024](https://img.shields.io/badge/Rust-Edition%202024-orange.svg)
![CUDA / CPU](https://img.shields.io/badge/Backend-CUDA%20%7C%20CPU-green.svg)
[![Crates.io](https://img.shields.io/crates/v/velocers.svg)](https://crates.io/crates/velocers)
[![GitHub Release](https://img.shields.io/github/v/release/surmeliugur/VeloceRS)](https://github.com/surmeliugur/VeloceRS/releases)

Run 12B–30B+ parameter models on consumer hardware (e.g., 4 GB VRAM + 32 GB RAM + Gen4 NVMe) by profiling real disk bandwidth, optimizing block sizes, guarding low VRAM with self-healing OOM recovery, and exposing a dual-protocol local API bridge for Claude Code, Hermes, OpenCode, and JCode.

## ✨ Why VeloceRS?

Most local AI tools crash with `CUDA_ERROR_OUT_OF_MEMORY` when a model plus a 30+ KB coding-agent prompt exceeds physical GPU VRAM, or require fragile Python environments. VeloceRS is written in pure Rust and automates the entire pipeline from hardware X-ray to live agent serving:

- **🔍 Deep Hardware & `O_DIRECT` Disk Profiling (`velocers scan`):** Detects CPU cores & AVX2/AVX-512/NEON support (`sysinfo`), GPU VRAM (`nvml-wrapper` with automatic CPU+RAM fallback), and benchmarks true sequential & random NVMe bandwidth (`MB/s`) bypassing the OS page cache via Linux `O_DIRECT`.
- **📊 Variable Chunk-Size & Physical I/O Verification (`velocers bench`):** Benchmarks `4K`–`16M` block sizes across both `O_DIRECT` and `POSIX_FADV_DONTNEED + mmap` modes, verifies real physical storage reads via `/proc/self/io` (`read_bytes`), and saves the optimal chunk size per mount point into `~/.cache/velocers/hardware_profile.json`.
- **💾 NVMe Virtual RAM Pool (`memmap2` + `madvise` + LFU+Aging + Bounded Census):** Zero-copy maps `.gguf`, `.safetensors`, and `.uqff` weight shards by parsing real tensor headers into layers and MoE experts (including per-expert slicing of packed 3D GGUF MoE tensors), uses an aging-LFU eviction tracker (`lfu_aging`, LRU tie-breaker) backed by a **bounded, decaying popularity census** (`DEFAULT_MAX_CENSUS_ENTRIES = 16,384`) that restores aged frequency when evicted hot experts are reloaded while preventing unbounded memory growth, tracks an application-level `mmap` working-set budget with advisory `madvise` hints (not a hard physical RAM/disk cap), separates logical tensor access from process-wide Linux `/proc/self/io` `read_bytes` reads, and reports `nvme_spillover_bytes`.
- **🧠 Embedded Single-Binary Candle Engine (`--backend candle`):** Pure-Rust GGUF (`Q4_K`/`Q8_0`) & safetensors inference binding `ShardedNvmePool` directly into `candle-core`/`candle-nn` with `Rayon` multi-core parallel MoE experts (`QTensor::gemv_fused_shared_lhs`), `HybridDevicePlan` (Attention + KV-Cache on GPU, Sparse MoE on CPU/NVMe), and zero cold-expert disk reads.
- **🚀 Tensor-Offload MoE Engine (`--backend llamacpp`):** Managed `llama-server` orchestration that keeps Attention, Router, and 32K `q8_0` KV-Cache + FlashAttention on a 4 GB GPU (`-ngl 99 -fa on -ctk q8_0 -ctv q8_0`) while offloading all MoE experts (`-ot "\.ffn_.*_exps\.=CPU"`) onto multi-core AVX-512 RAM + NVMe `mmap`. Automatically probes `llama-server --help` to calibrate dynamic `--moe-cache-mib`, `--moe-cache-host-mib` (for models exceeding **available** RAM), and `--moe-cache-cpu-share` when supported, with live `reasoning_content` SSE streaming and cache-aware self-healing OOM recovery.
  - **Explicit MoE Cache Contract:** `--moe-cache-mib 0` disables VRAM MoE caching (and automatic host/CPU-share); `--moe-cache-host-mib 0` disables only the host RAM tier; `--moe-cache-cpu-share 0.0` disables only CPU miss scheduling. Both `--moe-cache-host-mib > 0` and `--moe-cache-cpu-share > 0.0` require an active VRAM cache (`--moe-cache-mib > 0`). Out-of-range/unsafe values (`cpu-share` outside `0.0..=1.0`, non-finite floats, `mib >= total VRAM`, `host-mib >= available RAM`) and unsupported flags (or failed `--help` probes when flags are explicitly requested) fail with explicit errors instead of being silently dropped or clamped. When connecting to an external server via `--llama-url`, VeloceRS logs which local launch/cache options are not applied.
- **🛡️ Managed `mistral.rs` UQFF Bridge (`--backend mistralrs`):** Low-VRAM guard (`-n 0:3`, `--dtype f32`, `MISTRALRS_CPU_KV_F32=1`, `--prefix-cache-n 2`) for pre-quantized `.uqff` repos with race-safe self-healing OOM retry (`0:3 -> 0:1 -> --cpu`).
- **🖥️ VeloceRS Control Center (Dark Tech WebUI):** Built-in React + TypeScript + Tailwind dashboard served at `http://127.0.0.1:8080` featuring live GPU/RAM/NVMe gauges, an interactive 3-tier **Memory Architecture** (`L0..LN` layer residency map), Model Manager, live SSE Inference Console (Chat + copy-pasteable agent configs), Performance Monitor, and Benchmark Lab.
- **🤖 Dual-Protocol Coding Agent Bridge (`velocers serve` & `velocers code`):** Concurrent OpenAI (`/v1/models`, `/v1/chat/completions`) and Anthropic (`/v1/messages`) gateway with live token-by-token SSE streaming, `reasoning_content`/`thinking_delta` passthrough, and `tool_calling` for JCode (recommended), Claude Code, OpenCode, and Hermes — plus installed-agent auto-detection, opt-in official JCode setup during `init`, and one-command `velocers code` launching.
- **🔎 HuggingFace Discovery, HTTP-Range GGUF Inspector & Resumable Downloader (`velocers search` / `inspect` / `pull`):** Pure-Rust HTTPS (`rustls` + `ring`, zero `cmake`) client that searches GGUF repos on HuggingFace, progressively fetches only the binary GGUF v2/v3 header (`256 KiB` → `16 MiB`, supporting all GGML dtypes `0..=39+` including `MXFP4`) to compute exact VRAM/RAM/NVMe placement before downloading gigabytes, exposes a `fetch_tensor_slice` HTTP-Range primitive, and downloads models safely via `.part` resume and atomic rename.
- **🔒 4-Layer Local Security Guard (`src/bridge/security.rs`):** Blocks malicious websites from invoking your local model or reading responses via strict `Origin` / `Sec-Fetch-Site` / loopback-only CORS (`403`), `Host` DNS-rebinding protection (`403`), frictionless `HttpOnly; SameSite=Strict` session cookies for the WebUI + persistent `0600` API keys (`~/.config/velocers/api_key`) for agents (`401`), and `/api/bench` path traversal validation (`400`).

## ⚡ Live Hardware Benchmarks (4 GB VRAM + 32 GB RAM + Gen4 NVMe)

> **Verification Status:** The numbers below are **historical / preliminary** live measurements recorded during development (commits `216cf33`, `0c8198f`, `057b36a`) *before* the standardized multi-trial raw-artifact protocol was introduced. None of the rows below have yet been re-verified with archived raw bundles. See [BENCHMARKS.md](BENCHMARKS.md) for machine specs, external binary versions (`llama-server b13793`, `mistralrs 0.9.5`, `jcode v0.98.1-dev`), exact commands, measurement methodology, artifact layout, and the reproducible report template. Hardware benchmarks are manual and never run in CI.

- **Test Machine:** Intel Core i7-11800H (8C/16T, `AVX-512_VNNI`), 32 GB DDR4 RAM (`30.6 GiB`), NVIDIA GeForce RTX 3050 Laptop GPU (`4.0 GiB VRAM`, CUDA 13.2), SK hynix BC901 Gen4 NVMe (`4.65 GB/s O_DIRECT`, `4.84 GB/s mmap`, 256 KiB optimal chunk).
- **VeloceRS Configuration:** `--backend llamacpp --nvme-gb 50 --ctx-size 32768 --max-seqs 1` (automatically applies `-ngl 99 -ot "\.ffn_.*_exps\.=CPU" -fa on -ctk q8_0 -ctv q8_0 -t 8 --jinja`).

| Metric | `gpt-oss-20B` (`--backend llamacpp`, MXFP4) | `Qwen3-Coder-30B-A3B` (`--backend llamacpp`, Q4_K_M) | `Qwen3-Coder-30B-A3B` (`--backend candle`, pure-Rust CPU) | Baseline: `mistralrs 0.9.5` Hybrid CPU MoE (30B-A3B UQFF) |
| :--- | :---: | :---: | :---: | :---: |
| **Protocol Status** | Historical *(commit `216cf33`; unarchived)* | Historical *(commit `216cf33`; unarchived)* | Historical *(commit `0c8198f`; unarchived)* | Historical *(commit `057b36a`; unarchived)* |
| **Weight Size (Disk / mmap)** | ~12.1 GB | 18.56 GB | 18.56 GB | 17.65 GB |
| **Raw Code Decode Speed** | **20.38 T/s** *(49.1 ms/tok)* | **~18.7–19.5 T/s** *(186 tok in 9.97 s)* | **0.79–0.84 T/s** *(valid Rust, zero external bin)* | 0.20 T/s *(single-thread CPU fallback)* |
| **JCode Turn 1 — Cold Prefill** | **231.45 T/s** (`4,844 tok` / 20.9 s) | **169.07 T/s** (`12,495 tok` / 73.9 s) | — *(48 tok / 60.5 s cold)* | — |
| **JCode Turn 1 — Decode + Tool Call** | **19.92 T/s** → `read(Cargo.toml)` ✅ | **16.79 T/s** → `read(Cargo.toml)` ✅ | — | — |
| **JCode Turn 2 — Warm Prefix Cache** | **186.25 T/s** (`+622 tok` / 3.3 s) | **113.45 T/s** (`+590 tok` / 5.2 s) | — *(48 tok / 57.1 s warm)* | — |
| **JCode Turn 2 — Decode + Final Answer** | **19.82 T/s** *(6.7 s total)* ✅ | **16.43 T/s** *(6.9 s total)* ✅ | — | — |
| **Active GPU VRAM (RTX 3050 4 GiB)** | **2.08 / 4.00 GiB** *(1.92 GiB free)* | **3.13 / 4.00 GiB** *(0.87 GiB free, 32K ctx)* | 0.00 GiB *(CPU-only; no `nvcc`)* | 2.71 / 4.00 GiB |
| **Active System RAM** | **7.42 / 30.59 GiB** *(23.2 GiB free)* | **8.70 / 30.59 GiB** *(21.9 GiB free)* | 22.23 GiB RSS *(25.06 / 30.59 GiB sys)* | 23.9 / 30.6 GiB |

> **Key Takeaway:** Keeping Attention + Router + quantized 32K KV-Cache on the 4 GB GPU while offloading sparse MoE experts to 8-core `AVX-512_VNNI` RAM + NVMe `mmap` unlocks **~16.5–20.4 T/s** (an **80–100× speedup** over single-threaded CPU MoE fallback) on hardware previously limited to ~4B models. The pure-Rust single-binary `--backend candle` engine (zero external process) also runs the real 18.56 GB `Qwen3-Coder-30B-A3B` GGUF cleanly on CPU (**4.2× faster** than `mistralrs 0.9.5`, reading only `13.16 GB` physical NVMe via `/proc/self/io` and skipping `~21%` of cold experts). Use `jcode --tool-profile minimal` to reduce cold Turn-1 prompt size when working with large Jinja tool schemas.

## 🚀 Quick Start

### Option A: One-Line Prebuilt Install (Linux `x86_64`, includes WebUI)

```bash
curl -fsSL https://raw.githubusercontent.com/surmeliugur/VeloceRS/main/install.sh | sh
```

The installer verifies the archive against `SHA256SUMS`, atomically installs `velocers` to `~/.local/bin/velocers` and the compiled Control Center WebUI to `~/.local/share/velocers/ui/dist`, and prints a `PATH` hint if needed. Supported flags (via `sh -s -- ...`): `--version <tag>`, `--bin-dir <dir>`, `--data-dir <dir>`, `--no-ui`.

### Option B: Install from `crates.io`

```bash
cargo install velocers
```

*(Compiles the `velocers` CLI/server binary from source; build the WebUI separately via `cd ui && pnpm install && pnpm build` if you want the Control Center dashboard.)*

### 1. Build VeloceRS from Source (and Optional `PATH` Install)

```bash
git clone https://github.com/surmeliugur/VeloceRS.git
cd VeloceRS

# Default release build (embedded --backend candle runs CPU-only with AVX2/AVX-512 + Rayon)
cargo build --release

# Optional: enable native CUDA inside --backend candle (requires nvcc / NVIDIA CUDA Toolkit)
cargo build --release --features cuda
```

> **Binary location & `PATH`:** `cargo build --release` writes the binary to `./target/release/velocers` (or `/tmp/velocers-target/release/velocers` if you pass `--target-dir /tmp/velocers-target` on a `noexec` NTFS/FUSE partition). It does **not** automatically add `velocers` to your `PATH`.
>
> To install `velocers` onto `PATH` (optional — ensure `~/.cargo/bin` is in `PATH`, or copy the built binary to `~/.local/bin/velocers`):
>
> ```bash
> cargo install --path .
> ```
>
> The examples below use `./target/release/velocers`; if you ran `cargo install --path .`, you can substitute `velocers`.

### 2. Optional: Build the Control Center WebUI (`ui/dist/`)

`cargo build` does **not** compile the React WebUI, and `ui/dist/` is gitignored (not present in a clean clone). Without building the UI, `GET /` (`http://127.0.0.1:8080`) serves a minimal HTML info page listing active API endpoints and the build command, while all REST, OpenAI, and Anthropic APIs continue to work normally.

```bash
cd ui && pnpm install && pnpm build && cd ..
```

*(Note: `pnpm build` runs `node scripts/build.mjs`, which copies `esbuild` safely on `noexec` NTFS/FUSE partitions. If you start `velocers serve` from outside the repository root, pass `--ui-dir /path/to/VeloceRS/ui/dist` since the default lookup is relative `ui/dist/index.html`.)*

### 3. Choose a Backend & External Binary Prerequisites (CPU vs. CUDA)

| Mode | External Binary Required? | CPU vs. CUDA Requirement |
| :--- | :--- | :--- |
| **`--backend candle`** *(embedded single-binary)* | **No** — runs inside `velocers` (requires local `--weights` `.gguf` file or safetensors dir) | Default `cargo build --release` runs **CPU-only** (AVX2/AVX-512 + Rayon). Native GPU hybrid attention (`HybridDevicePlan`) requires compiling `velocers` with `--features cuda` (`nvcc` / CUDA Toolkit). |
| **`--backend llamacpp`** *(managed `llama-server`)* | **Yes** — install `llama-server` from `llama.cpp` on `PATH`, at `~/.local/bin/llama-server` (auto-discovered), via `--llama-server-bin <PATH>`, or point to a running server with `--llama-url <URL>` | Does **not** require `--features cuda` on `velocers`. GPU offload (`-ngl 99`, FlashAttention, `q8_0` KV-Cache) requires a **CUDA-enabled `llama-server` binary**; CPU-only builds run on CPU (`--gpu-layers 0`). |
| **`--backend mistralrs`** *(managed `mistralrs`)* | **Yes** — install `mistralrs` from `mistral.rs` on `PATH`, via `--mistralrs-bin <PATH>`, or point to a running server with `--mistralrs-url <URL>` | Does **not** require `--features cuda` on `velocers`. GPU layer mapping (`-n 0:3` / `--gpu-layers`) requires a **CUDA-enabled `mistralrs` binary**; CPU-only builds run on CPU (`--gpu-layers 0`). |
| **`--mock`** *(protocol / UI testing)* | **No** — no external binary, GPU, or model weights needed | Runs anywhere. |

### 4. Profile Your Hardware, Search & Inspect Remote Models

```bash
./target/release/velocers scan --path .
./target/release/velocers bench --path . --size-mb 512 --chunk-sizes 4K,64K,256K,1M,4M,16M

# Discover GGUF models on HuggingFace (pass --all to include non-GGUF repos)
./target/release/velocers search qwen3-coder --limit 5

# Inspect a remote GGUF header over HTTP-Range without downloading the full model
./target/release/velocers inspect ggml-org/gpt-oss-20b-GGUF --nvme-gb 30 --path /path/to/models

# Download with automatic .part HTTP-Range resume & atomic rename
./target/release/velocers pull ggml-org/gpt-oss-20b-GGUF --dir /path/to/models --nvme-gb 30
```

### 5. Run the Interactive Hardware Wizard

```bash
./target/release/velocers init
# Or non-interactive with automatic JCode API-key sync:
./target/release/velocers init --modality text --nvme-gb 50 --agent jcode --sync-agent-config
```

`init` profiles your machine, asks for modality (`Text & Code` / `Multimodal`), planner / application-level LRU `mmap` working-set budget (GB), and coding agent target, prints the 4-tier memory allocation table plus ready-to-use agent configuration (pre-filled with your persistent `~/.config/velocers/api_key`), and saves your active plan — including the optimal `preferred_backend` (`llamacpp` / `mistralrs` / `candle`) and verified GGUF repo mapping — to `~/.config/velocers/active_plan.json`.

### 6. Start Coding in One Command (`velocers code`) — or Run the Bridge Manually

```bash
# Detects your configured agent (or installed agent), starts the local bridge if needed,
# syncs API key & model config, launches the agent, and cleans up on exit:
./target/release/velocers code

# Override agent / model / weights, or pass extra agent arguments after --:
./target/release/velocers code --agent jcode --weights /path/to/model.gguf -- --tool-profile minimal
```

During `velocers init`, VeloceRS automatically detects installed coding agents (`jcode`, `claude`, `opencode`, `hermes`) and `llama-server`. If **JCode** (recommended default) is not installed, `init` and `velocers code` ask permission before running the official installer (`curl -fsSL https://jcode.sh/install | bash`, or opt in non-interactively with `--install-jcode`). If you prefer another agent, VeloceRS highlights the ones already installed and configures them safely (JCode `config.toml`/`env`, OpenCode `opencode.json` merge, Hermes initial `config.yaml`, Claude Code env vars).

### 7. Start the Control Center & Dual-Protocol Agent Bridge Manually

```bash
# Automatically loads ~/.config/velocers/active_plan.json (model, preferred backend, NVMe budget, agent)
./target/release/velocers serve

# Managed llama-server (requires llama-server binary or --llama-url) with auto-synced JCode API key
./target/release/velocers serve --backend llamacpp -m unsloth/Qwen3-Coder-30B-A3B-Instruct-GGUF:Q4_K_M --nvme-gb 50 --agent jcode --sync-agent-config
./target/release/velocers serve --backend llamacpp -m ggml-org/gpt-oss-20b-GGUF --nvme-gb 50 --agent jcode --sync-agent-config

# Single-binary embedded Candle + GGUF Q4_K / safetensors + Rayon + mmap working-set pool (no external binary)
./target/release/velocers serve --backend candle --weights /path/to/model.gguf --nvme-gb 50 --port 8080

# Managed mistralrs (requires mistralrs binary or --mistralrs-url; auto-adds --from-uqff q4k-0.uqff for -UQFF repos)
./target/release/velocers serve --backend mistralrs --model mistralrs-community/gemma-4-12B-it-UQFF --port 8080 --agent jcode

# Protocol / Control Center UI test mode without a GPU, external binary, or model weights
./target/release/velocers serve --mock --port 8080
```

Open **http://127.0.0.1:8080** in your browser (shows the full **VeloceRS Control Center** if `ui/dist/` was built in Step 2, or the minimal API info page otherwise).

For direct terminal chat:

```bash
./target/release/velocers run
```

## 📏 NVMe Working-Set Budget & Telemetry Semantics

- **Application-level LRU working-set budget (not a hard physical cap):** `--nvme-gb` / `quota_bytes` (`working_set_budget_bytes`) bounds the byte sum tracked by VeloceRS's in-process LRU set and planner spillover estimate. It is **not** a hard kernel physical RAM cap (like cgroups or `mlock`) or a hard disk quota.
- **Advisory `madvise` hints:** On Linux, `MADV_WILLNEED` and `MADV_DONTNEED` are advisory kernel hints (readahead / dropping process page-table mappings). They do not guarantee immediate global OS page-cache eviction (and are no-ops on non-Linux platforms).
- **Three distinct telemetry counters** (existing JSON field names are preserved for backwards compatibility, paired with explicit `semantics` metadata):
  - `logical_bytes_accessed`: logical tensor/chunk span bytes touched on pool cache misses.
  - `physical_nvme_read_bytes` / `process_physical_read_bytes`: **process-wide** Linux `/proc/self/io` `read_bytes` delta observed during miss windows (includes kernel readahead and any concurrent I/O in the same process; not isolated to a single tensor).
  - `active_resident_bytes` / `tracked_working_set_bytes`: **application-tracked** byte sum currently inside the pool's LRU set (not OS RSS or kernel page-cache residency).

## 🔒 Local Security & Authentication

When `velocers serve` runs, VeloceRS protects your local GPU, model outputs, telemetry, and disk benchmarks against cross-origin browser attacks and DNS rebinding without adding friction to the WebUI:

1. **Loopback-Only Bind & Strict Origin/CORS Lock:** Non-loopback bind addresses (`0.0.0.0`, `::`, LAN IPs) and non-loopback `--no-auth` are rejected at startup. CORS `Origin` checks allow only the exact bound loopback port and fixed Tauri origins (`tauri://localhost`, `http(s)://tauri.localhost`) — set `VELOCERS_DEV_ORIGINS=1` explicitly for Vite dev (`127.0.0.1:5173` / `localhost:5173`). External `Origin`, `Sec-Fetch-Site: cross-site`, and untrusted `same-site` requests are rejected with `403 Forbidden` (no `Access-Control-Allow-Origin`).
2. **Peer IP & DNS Rebinding Protection:** Verifies the real client peer IP (`ConnectInfo<SocketAddr>`) is loopback and requires a matching, exact-port loopback `Host` header (`403 Forbidden` if missing, non-loopback, or wrong port), plus `X-Frame-Options: DENY`, `Content-Security-Policy: frame-ancestors 'none'`, `X-Content-Type-Options: nosniff`, and `Referrer-Policy: no-referrer`.
3. **Frictionless Dual Auth:**
   - **Control Center WebUI (`http://127.0.0.1:8080`):** `GET /` issues a random 256-bit `velocers_session` (`HttpOnly; SameSite=Strict; Path=/`) cookie only to valid loopback requests. That cookie is scoped exclusively to WebUI routes (`/api/*` and `/v1/chat/completions`) and requires `X-VeloceRS-UI: 1` (plus valid `Sec-Fetch-Site` / `Origin`); agent-only endpoints (`/v1/messages`, `/v1/models`) require an API key.
   - **Coding Agents & API Clients:** On first start, VeloceRS generates a persistent local key (`vrs_...`) at `~/.config/velocers/api_key` (`0600` permissions). Override via `--api-key <KEY>` / `VELOCERS_API_KEY`, or disable key auth on loopback only with `--no-auth` (peer IP/Host/Origin guards stay active).
4. **Benchmark Path Validation:** `POST /api/bench` rejects `..` path traversal and system paths (`/etc`, `/proc`) with `400 Bad Request`.

## 🤖 Connecting Your Coding Agents

When `velocers init` or `velocers serve` runs, VeloceRS prints copy-pasteable configs for your chosen agent with your active `~/.config/velocers/api_key` key pre-filled (the same live snippets are also available in the Control Center **Inference Console**):

### Claude Code (Anthropic `/v1/messages`)

```bash
export ANTHROPIC_BASE_URL="http://127.0.0.1:8080"
export ANTHROPIC_API_KEY="$(cat ~/.config/velocers/api_key)"
export ANTHROPIC_MODEL="Qwen/Qwen3-30B-A3B"
claude
```

### OpenCode (`opencode.json` — OpenAI `/v1/chat/completions`)

```json
{
  "provider": {
    "velocers": {
      "npm": "@ai-sdk/openai-compatible",
      "options": {
        "baseURL": "http://127.0.0.1:8080/v1",
        "apiKey": "<your-key-from-~/.config/velocers/api_key>"
      },
      "models": {
        "Qwen/Qwen3-30B-A3B": { "name": "Qwen/Qwen3-30B-A3B (VeloceRS)" }
      }
    }
  },
  "model": "velocers/Qwen/Qwen3-30B-A3B"
}
```

### JCode (`~/.config/jcode/openai-compatible.env`)

```bash
OPENAI_COMPAT_BASE_URL="http://127.0.0.1:8080/v1"
OPENAI_COMPAT_API_KEY="<your-key-from-~/.config/velocers/api_key>"
OPENAI_COMPAT_MODEL="unsloth/Qwen3-Coder-30B-A3B-Instruct-GGUF:Q4_K_M"
```

```bash
jcode --provider openai-compatible --model unsloth/Qwen3-Coder-30B-A3B-Instruct-GGUF:Q4_K_M
```

### Hermes (`~/.hermes/config.yaml`)

```yaml
model:
  provider: openai
  base_url: "http://127.0.0.1:8080/v1"
  api_key: "<your-key-from-~/.config/velocers/api_key>"
  name: "Qwen/Qwen3-30B-A3B"
```

## 🗺️ Roadmap & Current Implementation Status

- [x] **Phase 1 — Hardware & `O_DIRECT` NVMe Profiler (`velocers scan`):** CPU SIMD (AVX2/AVX-512/NEON), RAM, NVIDIA NVML VRAM (with CPU fallback), and 4 KiB-aligned `O_DIRECT` sequential/random read benchmark.
- [x] **Phase 2 — Interactive Wizard & Runtime-Aware Allocator (`velocers init`):** Modality, NVMe quota, and coding-agent wizard with explicit CUDA/engine runtime, activation scratchpad, and KV-cache fragmentation modeling.
- [x] **Phase 3 — Dual-Protocol Agent Bridge (`velocers serve`):** Concurrent OpenAI (`/v1/models`, `/v1/chat/completions`) and Anthropic (`/v1/messages`) gateway with live token-by-token SSE streaming, `tool_calling`, and agent config generators (Claude Code, Hermes, OpenCode, JCode).
- [x] **Phase 4 — Embedded Single-Binary Candle Engine & NVMe Pool (`src/engine/`):** `ShardedNvmePool` (`memmap2` + `madvise` + LRU + real `.safetensors`/`.uqff` layer/MoE tensor indexing) bound directly to embedded `candle-core`/`candle-nn` (`--backend candle`) for Dense layer-streaming & sparse MoE inference, alongside the managed `mistralrs` UQFF bridge (`--backend mistralrs`).
- [x] **Phase 5 — Kernel Physical I/O Verification & Chunk Benchmark (`velocers bench`):** Variable `4K`–`16M` block-size benchmark (`O_DIRECT` vs. `mmap+fadvise`) separating logical reads from real Linux `/proc/self/io` `read_bytes` physical NVMe reads.
- [x] **Phase 6 — Closed-Loop Optimization & Self-Healing OOM:** Persistent `ProfileCache` (`hardware_profile.json`), `active_plan.json` (`init` -> `serve`), NVMe spillover telemetry, low-VRAM guard (`-n 0:3`, `--prefix-cache-n 2`), and race-safe self-healing OOM retry (`--cpu` fallback).
- [x] **Phase 7 — VeloceRS Control Center, Native GGUF `Q4_K` + Rayon Hybrid MoE & `llamacpp` Tensor-Offload:** Dark Tech WebUI (`http://127.0.0.1:8080`) with live 3-tier Memory Architecture inspector, single-binary GGUF `Q4_K`/`Q8_0` per-expert `mmap` slicing + Rayon multi-core parallel MoE (`--backend candle`), and managed `llama-server` tensor-offload MoE (`--backend llamacpp`, `-ot "\.ffn_.*_exps\.=CPU"`, 32K `q8_0` KV-Cache, `reasoning_content` SSE).
- [x] **Phase 8 — 4-Layer Local Security Guard (`src/bridge/security.rs`):** Strict `Origin` / `Sec-Fetch-Site` / loopback-only CORS (`403`), `Host` DNS-rebinding guard (`403`), frictionless `HttpOnly; SameSite=Strict` WebUI session cookie + persistent `0600` local API key (`~/.config/velocers/api_key`, `--api-key`, `--no-auth`), and `/api/bench` path validation.
- [x] **Tier 0 Foundations — HuggingFace Discovery, HTTP-Range GGUF Header Inspector & Resumable Pull (`src/hub/`):** Pure-Rust `rustls`+`ring` client (`velocers search`, `inspect`, `pull`), GGUF v2/v3 prefix parser (`MXFP4` dtype `39` included), hardware-fit analyzer, `fetch_tensor_slice` Range primitive, and `.part` atomic downloader.
- [ ] **Planned — Tier 0 Live Remote Inference Streaming:** Wire `fetch_tensor_slice` asynchronously into the embedded Candle runtime loop for on-demand tensor streaming without full local download.
- [ ] **Planned — Offloaded QLoRA Engine (`src/engine/qlora.rs`):** Zero-Python low-VRAM LoRA fine-tuning with RAM/NVMe base weight offloading.
- [ ] **Final Milestone — Tauri 2 Desktop Wrapper (`src-tauri/`):** Package the mature `src/lib.rs` core + `ui/` Control Center into a lightweight native desktop application once core engines and UI stabilize.

## 🤝 Contributing
Contributions, benchmarks on low-VRAM setups, and PRs are warmly welcome! Check out [ARCHITECTURE.md](ARCHITECTURE.md) to dive into the 4-tier memory design.

## 📄 License

Licensed under the [MIT License](LICENSE).
