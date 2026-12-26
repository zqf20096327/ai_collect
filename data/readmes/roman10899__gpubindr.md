<div align="center">

# gpubindr

**Turn free Kaggle (`2× T4`) & Google Colab (`1× T4`) quotas into one fast, persistent OpenAI-compatible LLM endpoint for OpenCode.**

[![Release](https://img.shields.io/github/v/release/roman10899/gpubindr)](https://github.com/roman10899/gpubindr/releases)
[![Python 3.11+](https://img.shields.io/badge/python-3.11%2B-blue.svg)](https://www.python.org/downloads/)
[![Platform](https://img.shields.io/badge/platform-Linux%20%7C%20macOS%20%7C%20Windows-lightgrey.svg)](#installation)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

*Up to **81.2 tok/s** decode on Kaggle `2× T4` · **50.06 tok/s** decode / **0.70s** TTFT on Colab Free `1× T4` (verified live)*

</div>

> *Formerly `gpu-router` — the `gpu-router` CLI alias and existing config directory remain fully supported.*
>
> **60-Second Quickstart:**
> ```bash
> uv tool install git+https://github.com/roman10899/gpubindr.git
> gpubindr setup   # installs kaggle/colab CLIs, connects account, links OpenCode
> gpubindr         # launch TUI and press Enter on Start
> ```

<div align="center">

![gpubindr TUI demo](assets/demo.gif)

</div>

---

## Architecture

```text
OpenCode / any OpenAI client
        │  http://127.0.0.1:18100/v1   (fixed URL, fixed model: gpu-router/uncensored)
        ▼
┌────────────────────────────────────┐
│       gpubindr Local Proxy         │  • keep-alive HTTP/SSE pooling
│  (auto URL sync + quota watcher)   │  • flock-safe state & optional Bearer auth
└──────────────┬─────────────────────┘
               │
               ├── [1] Kaggle 2×T4 Pool   (isolated KAGGLE_CONFIG_DIR per account)
               │         └─ llama-server CUDA 12.8 + Cloudflare Quick Tunnel
               │         └─ /__control/shutdown + 2h idle auto-stop
               │
               ├── [2] Colab Free 1×T4    (OS keyring encrypted slots per account)
               │         └─ auto-reconnecting Python SSH tunnel + idle auto-stop
               │
               └── [3] OpenRouter :free   (instant fallback while GPU is off/warming)
```

---

## Features

- **Cross-platform out of the box** — works on **Linux, macOS, and Windows** (uses `fcntl`/`msvcrt` locks, OS keyring via `keyring`, pure-Python SSH reconnect loop, `CREATE_NO_WINDOW` silent daemons on Windows, UTF-8 console reconfiguration, and LF-enforced remote scripts).
- **Persistent background startup** — starting a GPU runs inside the local proxy (`state.json` `pending` tracking) and resumes automatically on restart, so closing the TUI while `QUEUED`/`RUNNING` never loses state.
- **One-click CLI installer in TUI** — if `kaggle` or `google-colab-cli` is missing, the TUI offers an in-app install button instead of crashing.
- **Cancel queued Kaggle runs** — cancelling a `QUEUED` or pre-ready Kaggle startup tears down the managed kernel (`kaggle kernels delete -y`, guarded by `managed_slug`) so you don't burn quota waiting.
- **Minimal, zero-lag OpenCode-style TUI** — launches in **~35–45 ms** with zero blocking calls on the UI thread.
- **Multi-account Kaggle pooling** — connect 2, 3, or N Kaggle accounts (30 GPU hrs/week each!), check combined quotas in parallel, and auto-rotate mid-session using `most_remaining`, `soonest_refresh`, or `priority`.
- **Cancellable auto-rotation** — `gpubindr down` (or Stop in the TUI) sends `POST /__router/cancel-rotate` to abort any in-progress quota rotation before another kernel launches.
- **Multi-account Google Colab Free pooling** — isolated session files and encrypted per-account OAuth slots in your OS keyring (SecretService/KWallet on Linux, Keychain on macOS, Credential Locker on Windows).
- **One-click OpenCode patching** — sets or restores `gpu-router/uncensored` directly from the TUI (or `gpubindr opencode init`) while preserving your existing providers (e.g. OpenRouter).
- **Instant remote shutdown from CLI** — `gpubindr down` calls a Bearer-protected `POST /__control/shutdown` endpoint so Kaggle kernels stop cleanly in ~1s without opening a browser.
- **Idle auto-shutdown** — both Kaggle and Colab remote wrappers self-terminate after `idle_minutes` (default `120m` / `2h`, configurable in TUI **Settings** or `gpubindr config set idle_minutes N`; set `0` to disable).
- **Live `cloudflared` URL rotation** — keeps a detached `kaggle kernels logs -f` stream alive and hot-swaps the tunnel URL automatically if it drops.
- **Private Kaggle Dataset caching** — mount GGUF weights from `/kaggle/input/` with `0s` download time using `gpubindr cache link <model> <owner/slug> --account <name>` (scoped per account so private datasets never leak across accounts).
- **Startup quality checks** — non-fatal text speed (`predicted_per_second`) and OpenAI JSON tool-call smoke tests.

---

## Live Benchmark (Free Kaggle `2× Tesla T4`)

Measured end-to-end through `http://127.0.0.1:18100/v1` → Cloudflare Quick Tunnel → Kaggle `2× T4` (`ctx=32768`, `q8_0` KV cache, `llama-server b13710`):

| Test | Model | Measured Result |
|---|---|---|
| **Python coding** (`TTLLRUCache` + `RLock` + TTL) | `qwen3-coder-30b` | **78.3 tok/s** decode · **468.6 tok/s** prefill · **ALL tests PASS** |
| **SSE streaming** | `qwen3-coder-30b` | **0.32s TTFT** |
| **JSON tool calling** (`edit_file`) | `qwen3-coder-30b` | **1.12s** · valid JSON args · **PASS** |
| **Reasoning (multilingual)** | `qwen3-coder-30b` | **80.8 tok/s** · correct solution |
| **Security (ReDoS example + fix)** | `qwen3-coder-30b` | **81.2 tok/s** · zero refusals |
| **OpenCode CLI** (`opencode run -m gpu-router/uncensored`) | `qwen3-coder-30b` | **`OPENCODE_OK`** |
| **VRAM usage** (`ctx=32768`) | `qwen3-coder-30b` | GPU0: `10.2 / 15.4 GiB` · GPU1: `9.7 / 15.4 GiB` |
| **Remote shutdown (`gpubindr down`)** | `qwen3-coder-30b` | **`~1s`** → `KernelWorkerStatus.COMPLETE` |

### Live Benchmark (Free Google Colab `1× Tesla T4`, Windows 11)

Measured end-to-end through `http://127.0.0.1:18100/v1` → OpenSSH tunnel → Colab Free `1× T4` (`ctx=24576`, `q8_0` KV cache, `llama-server b13710`):

| Test | Model | Measured Result |
|---|---|---|
| **Decode / Prefill** | `qwen3-coder-30b-iq3` | **`50.06 tok/s`** decode · **`44.31 tok/s`** prefill |
| **SSE streaming (Russian UTF-8)** | `qwen3-coder-30b-iq3` | **`0.70s` TTFT** · **`0.77s` total** |
| **JSON tool calling** (`get_weather`) | `qwen3-coder-30b-iq3` | **`1.61s`** · valid JSON args · **PASS** |
| **Cold launch** (download + start) | `qwen3-coder-30b-iq3` | **`5m 37s`** (`11.0 GiB` GGUF) |

---

## Verified Uncensored Model Catalog

| Key | Tier | Architecture | VRAM (+ RAM tbl) | Default Ctx | Est. tok/s | Notes |
|---|---|---|---:|---:|---:|---|
| **`qwen4-35b` ★** | `kaggle` | MoE 35B / 3B active | `19.1G` + `10.7G` | `65536` | `38–47*` | **Live-verified** Heretic v3 (thinking enabled, tools OK, n-gram table in RAM) |
| `swift-qwen4-35b-iq3` | `kaggle` | MoE 35B / 3B active (`IQ3_S`) | `16.0G` + `10.7G` | `65536` | `40–55` | Heretic v3 + Multilingual-Fix LoRA, lighter shard 1 |
| `qwen4-35b-hq` | `kaggle` | MoE 35B / 3B active | `23.0G` + `10.7G` | `32768` | `40–65` | Max quality Qwen4-35B-A3B Heretic v3 (tighter ctx headroom) |
| **`qwen3-coder-30b` ★** | `kaggle` | MoE 30B / 3B active | `17.3G` | `98304` | `68–81*` | **Live-verified** single file, fast coder, tools OK |
| `qwen38-27b` | `kaggle` | Dense 27B | `15.4G` | `65536` | `12–16` | Verified multilingual + tool-calling gate (`KL≈0.0085`) |
| `gemma4-26b` | `kaggle` | MoE 26B / 4B active | `15.7G` | `65536` | `35–55` | Fast MoE with strong prose & scripting |
| **`qwen3-coder-30b-iq3` ★** | `colab` | MoE 30B / 3B (`IQ3_XXS`) | `11.0G` | `24576` | `40–60` | Fastest MoE coder for Colab `1× T4` |
| **`qwen38-27b-iq3` ★** | `colab` | Dense 27B (`IQ3_XXS`) | `10.4G` | `16384` | `18–23` | Smartest fit for Colab Free `1× T4` |
| `qwen3-14b` | `colab` | Dense 14B (`Q4_K_M`) | `8.4G` | `32768` | `22–30` | Most reliable Q4 for JSON tool calls |
| `deepseek-9b` | `colab` | Dense 9B (`Q6_K`) | `7.0G` | `32768` | `32–48` | Very fast multilingual reasoning + tools |
| `qwen36-35b-iq2` | `colab` | MoE 35B / 3B (`IQ2_M`) | `10.9G` | `16384` | `45–65` | Fastest MoE on `1× T4` |

*\* Measured live on Kaggle `2× T4`. Other speeds are bandwidth-based T4 estimates.*

---

## Installation

### Prerequisites
- Python **3.11+** and [`uv`](https://docs.astral.sh/uv/) (recommended) or `pipx`
- At least one provider CLI:
  - **Kaggle:** `uv tool install kaggle` (requires phone-verified Kaggle account for free GPU)
  - **Colab (optional):** `uv tool install google-colab-cli`
- **SSH client** (only needed for Colab backend — built into Linux, macOS, and Windows 10/11 OpenSSH)

### Install (Linux / macOS / Windows)

```bash
# Install from GitHub with uv (recommended)
uv tool install git+https://github.com/roman10899/gpubindr.git

# Install provider CLIs if you don't have them yet
uv tool install kaggle
uv tool install google-colab-cli   # optional
```

Or install from source:

```bash
git clone https://github.com/roman10899/gpubindr.git
cd gpubindr
uv tool install --editable .
```

> **Linux headless / tiling WM note (niri, Sway, i3, Hyprland):** `google-colab-cli` stores OAuth tokens in the OS keyring (`org.freedesktop.secrets`). If you see `No recommended backend was available`, make sure either `gnome-keyring` or `ksecretd` (KWallet 6) is registered as `org.freedesktop.secrets` on user D-Bus.

---

## Quick Start

```bash
# 1. Authenticate at least one Kaggle account
kaggle auth login

# 2. Launch the interactive TUI (or use CLI commands directly)
gpubindr
```

In the TUI:
- **OpenCode** → press `enter` on `Set as default model` (patches OpenCode config safely with a backup!)
- **Start** → launches the best available backend automatically
- **Accounts** → view quotas, add multiple Kaggle or Colab accounts, toggle/delete (`x`), switch strategy
- **?** → built-in keybindings & command reference

---

## CLI Reference

```bash
# Interface
gpubindr                                   # Open minimal TUI menu
gpubindr help                              # Styled command reference

# GPU Lifecycle
gpubindr up [model] [--provider auto|kaggle|colab|openrouter] [--ctx N]
gpubindr down [--stop-proxy]               # Instant remote stop via /__control/shutdown
gpubindr switch <kaggle|colab|openrouter>
gpubindr status                            # Live status, tok/s, VRAM, idle countdown
gpubindr quota                             # Parallel quota check across all accounts
gpubindr models                            # List verified uncensored GGUF models
gpubindr logs [--proxy] [-n 80]

# Multi-Account Pools (Kaggle + Colab)
gpubindr account list
gpubindr account add kaggle work           # Isolated KAGGLE_CONFIG_DIR
gpubindr account add colab acc2            # Encrypted OS keyring slot
gpubindr account toggle <name> --on|--off
gpubindr account remove <name> [-p kaggle|colab]
gpubindr account strategy <most_remaining|soonest_refresh|priority>

# Private Kaggle Dataset Cache (0s model download, scoped per account)
gpubindr cache prepare qwen3-coder-30b -o ./kaggle-cache --account default
kaggle datasets create -p ./kaggle-cache
gpubindr cache link qwen3-coder-30b <username>/gguf-qwen3-coder-30b --account default
gpubindr cache list
gpubindr cache remove qwen3-coder-30b --account default

# OpenCode & Config
gpubindr opencode init [--set-default]
gpubindr config show
gpubindr config set idle_minutes 45
gpubindr config set default_kaggle_model qwen3-coder-30b
gpubindr config set require_proxy_auth true
```

---

## Security Notes

- All Kaggle kernels are pushed with **`is_private: true`**.
- Every remote server generates a fresh random Bearer token (`sk-kr-...` / `sk-clb-...`) protecting both inference routes and `/__control/shutdown`.
- Colab multi-account OAuth tokens are stored exclusively in your **OS keyring** (never plaintext files).
- For extra local hardening, run `gpubindr config set require_proxy_auth true` so even local clients on `127.0.0.1` must present `proxy_api_key` (OpenCode is already configured with it automatically).

---

## Troubleshooting

- **Run diagnostics first:** `gpubindr doctor` checks proxy health, Kaggle/Colab CLIs, auth tokens, OpenSSH, OS keyring, Cloudflare DoH, OpenRouter key, `uv`/`pipx`, and OpenCode integration.
- **Kaggle stuck in `QUEUED`:** Press `Cancel startup` in the TUI (or run `gpubindr down`). `gpubindr` deletes the managed queued kernel (`kaggle kernels delete -y`) and prints the result or a browser link fallback.
- **Windows `python` opens Microsoft Store:** Use `uv run --no-project --with-editable . python tests/test_router.py` or install `gpubindr` with `uv tool install`.
- **Linux headless / tiling WM keyring errors:** Ensure `gnome-keyring` or `ksecretd` (KWallet 6) provides `org.freedesktop.secrets` on user D-Bus.

---

## Testing

```bash
uv run --no-project --with-editable . --with pytest pytest -v
```

Covers cross-platform `file_lock` concurrency, multi-account Kaggle/Colab selection, `cloudflared` URL rotation parsing, proxy Bearer auth + CSRF + malformed HTTP `400` + dead Colab session detection, persistent startup/resume, TUI latency & `InstallScreen`, dataset caching staging + subdir keys + per-account scoping, real LF-ending checks on `remote/*`, and real Windows `PYTHONUTF8=0` CLI smoke checks.

## License

[MIT](LICENSE) © 2026 [roman10899](https://github.com/roman10899)
