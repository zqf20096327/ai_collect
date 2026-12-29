# local-llm

[![Platform](https://img.shields.io/badge/Platform-Windows%20%7C%20macOS%20%7C%20Linux-0078D4?logo=linux&logoColor=white)](#installation--usage-by-operating-system)
[![Release](https://img.shields.io/badge/Download-v1.1.0%20ZIP%20Bundles-2ea44f?logo=github&logoColor=white)](https://github.com/marceloasl99/local-llm/releases/latest)
[![Backend](https://img.shields.io/badge/Backend-llama.cpp%20%7C%20Metal%20%7C%20Vulkan%20%7C%20CUDA%20%7C%20CPU-orange)](#gpu-acceleration-vulkan--cuda)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

A lightweight cross-platform (**Windows, Linux & macOS**) terminal launcher for running local `.gguf` language models powered by [`llama.cpp`](https://github.com/ggml-org/llama.cpp) (`llama-server`). Features a **responsive fixed-frame TUI (`tui.py` v1.1.0)** inspired by Claude Code, OpenCode, and Antigravity CLI (strictly **2-line fixed header** with dropdown menus, **8 color themes**, live **`/` command autocomplete**, flexible middle viewport, **2-line fixed input + telemetry footer**), **automatic CPU/GPU hardware tuning** (**CPU, Vulkan, CUDA, and Apple Silicon Metal**), a **power-aware hardware benchmark**, **5-prompt multi-model benchmarking**, a **built-in Web Browser UI**, an **OpenAI-compatible Local API**, and zero-dependency `--classic` fallbacks on every OS.

![local-llm Responsive Fixed-Frame TUI](docs/screenshots/tui-chat.png)

<p align="center">
  <a href="#ready-to-run-zip-packages">ZIP Packages</a> •
  <a href="#key-features">Features</a> •
  <a href="#screenshots">Screenshots</a> •
  <a href="#web-browser-ui--local-api">Browser &amp; Local API</a> •
  <a href="#installation--usage-by-operating-system">Install (Win / Ubuntu / macOS)</a> •
  <a href="#hardware-benchmark-cpu-vs-hybrid-vs-integrated-gpu">Benchmark</a> •
  <a href="#model-catalog">Models</a> •
  <a href="#configuration">Configuration</a> •
  <a href="#architecture">Architecture</a>
</p>

---

## Ready-to-Run `.zip` Packages

Each `.zip` package contains **everything needed to run** (launcher scripts, `tui.py`, `model_benchmark.py`, `models_catalog.json`, `requirements.txt`, `memoria.md`, `LICENSE`, and prebuilt `llama.cpp` runtimes). Only the `.gguf` model weights are downloaded on demand based on your hardware tier (`4GB / 8GB / 16GB`).

| Operating System | Direct Download ([Releases](https://github.com/marceloasl99/local-llm/releases/latest)) | Included Runtime(s) |
| --- | --- | --- |
| **Windows 10 / 11 (`x64`)** | [`local-llm-windows-x64.zip`](https://github.com/marceloasl99/local-llm/releases/latest/download/local-llm-windows-x64.zip) *(57.1 MB)* | `runtime-cpu/` + `runtime-vulkan/` (`llama-server.exe`) |
| **Linux — Ubuntu 24.04 LTS (`x86_64`, CLI)** | [`local-llm-linux-ubuntu2404-x64.zip`](https://github.com/marceloasl99/local-llm/releases/latest/download/local-llm-linux-ubuntu2404-x64.zip) *(51.9 MB)* | `runtime-cpu/` + `runtime-vulkan/` (`llama-server`, POSIX `+x` + symlinks preserved) |
| **macOS — Apple Silicon (`arm64`, M1–M4)** | [`local-llm-macos-arm64.zip`](https://github.com/marceloasl99/local-llm/releases/latest/download/local-llm-macos-arm64.zip) *(17.1 MB)* | `runtime-metal/` (`llama-server` with Metal GPU `MTL0`) |
| **Checksums** | [`SHA256SUMS.txt`](https://github.com/marceloasl99/local-llm/releases/latest/download/SHA256SUMS.txt) | SHA-256 verification hashes for all 3 bundles |

### Build the 3 `.zip` packages yourself
```bash
python build-releases.py
# Output: dist/local-llm-windows-x64.zip
#         dist/local-llm-linux-ubuntu2404-x64.zip
#         dist/local-llm-macos-arm64.zip
#         dist/SHA256SUMS.txt
```

### Publish them to GitHub Releases *(optional)*
```bash
gh auth login
gh release create v1.1.0 \
  dist/local-llm-windows-x64.zip \
  dist/local-llm-linux-ubuntu2404-x64.zip \
  dist/local-llm-macos-arm64.zip \
  dist/SHA256SUMS.txt \
  --title "v1.1.0 — Themes, Slash Autocomplete & CLI Upgrades" \
  --notes "Self-contained packages with prebuilt llama.cpp runtimes."
```

> [!NOTE]
> Large `.zip` bundles stay inside `dist/` (ignored by git) to keep repository clones fast. Intel Macs (`x86_64`) should use the `git clone` instructions + Homebrew (`./download-runtime.sh --brew`).

---

## Key Features

- **Built for Everyday Laptops & Integrated GPUs**: Automatically detects CPU cores/threads, RAM, GPU type (`integrated` vs `discrete`), and installed runtimes (`CPU`, `Vulkan`, `CUDA`, `GPU`).
- **100% Automatic CPU Core Detection**: No manual thread prompts — automatically configures `physical cores` for generation and `logical threads` for prompt batching (measurably faster than oversubscribing Hyper-Threading).
- **Power-Aware Hardware Benchmark (`benchmark-hardware.ps1` / `run.bat --bench`)**: Compares **CPU** vs **Hybrid (50% GPU)** vs **Full GPU** (or `phys/log` vs `all` threads on CPU-only PCs) with automatic power budgets (`30s` on **Battery**, `60s` on **AC**), warns about shared-RAM iGPU trade-offs, and saves the winner + speed badge to `hardware_profile.json` so `run.bat` always launches in the optimal mode automatically.
- **One-Click Runtime & Model Installers**:
  - `download-runtime.ps1` fetches the latest Windows `llama.cpp` **Vulkan GPU** and/or **CPU** builds directly from GitHub Releases.
  - `download-models.ps1` downloads curated `Q4_K_M` models from Hugging Face with resumable `curl.exe` transfers.
- **Interactive Top-Bar Configuration Dropdowns (`tui.py` v1.1.0, default when `textual` is installed)**: Full mouse & keyboard dropdown menus right in the fixed 2-line top header (**`▾ Model [F2]`**, **`▾ Compute [F3]`**, **`▾ Context [F4]`**, **`▾ Config [F5]`**, **`▾ Theme [F9]`**, **`▾ Bench [F6]`**, **`▾ API [F7]`**). Change model (with **↑/↓ + Enter** keyboard navigation!), CPU/Hybrid/GPU mode, context window (`1024–16384`), **8 live color themes**, temperature, interface mode, Web UI toggle, and auto-compact threshold without leaving the terminal.
- **8 Switchable Color Themes (`▾ Theme [F9]` / `/theme`)**: Inspired by modern AI CLIs — **`github-dark`**, **`claude`** *(Terracotta)*, **`antigravity`** *(Deep Space)*, **`opencode`** *(Zinc Emerald)*, **`dracula`**, **`tokyo-night`**, **`catppuccin`**, and **`matrix`** — persisted in `tui_settings.json` and overridable with `--theme` or `LLM_THEME`.
- **Live Slash-Command Autocomplete Popup (`/` + `↑`/`↓` + `Tab` + `Enter`)**: Typing `/` in the prompt opens a floating autocomplete popup listing every command and matching sub-argument (`/theme`, `/mode`, `/ctx`, `/temp`, `/preset`, `/copy`, `/system`, `/mem`, `/file`).
- **Power-User CLI Commands (Claude Code / OpenCode / Antigravity style)**: `/preset` *(coder, writer, concise, analyst, tutor)*, `/system` *(live override/reset)*, `/file` *(attach local code/text files to context)*, `/compact` *(manual context compaction)*, `/copy [all|code]` *(OS clipboard + OSC-52 SSH fallback)*, `/undo`, `/retry`, `/stop` *(or `Esc`)*, `/find`, `/status`, `/doctor`, and `/version`.
- **Hardware-Tiered Hugging Face Catalog (`models_catalog.json` — `4GB / 8GB / 16GB`)**: Automatically detects your PC's RAM and GPU VRAM and **disables incompatible models** (e.g., `7B–14B` models appear disabled on an 8 GB laptop, and automatically unlock on a 12–24 GB+ PC or 8–16 GB GPU). Search trending GGUF models live from Hugging Face via `/hf [query]`.
- **5-Prompt Multi-Model Benchmark Suite (`model_benchmark.py` / `▾ Bench [F6]`)**: Pick any number of compatible models, auto-download missing ones, run **5 specialized evaluation prompts** (**Programação**, **Redação em texto corrido**, **Raciocínio & Matemática**, **Extração Estruturada/JSON**, **Explicação Técnica**), and export ONE organized **ChatGPT-ready `.txt` report** (`benchmark_report_*.txt`) with speed, TTFT, tokens, verbatim responses, and a ready-to-paste grading prompt!
- **Built-in Web Browser UI & OpenAI-Compatible Local API**: Always prints clickable URLs (`http://127.0.0.1:18080` for Llama Chat in your browser and `/v1/chat/completions` for local apps/scripts). Open the browser anytime with `/web` (or `[O]` in server mode) and test the API live with `[T]`.
- **Organized Model Catalog + Auto-Discovery**: Groups models into **Standard (`censored`)** and **Uncensored (`uncensored`)** sections. Any extra `.gguf` file dropped into the folder is detected automatically.
- **Live SSE Streaming with `<think>` Suppression**: Streams tokens live, tracks **TTFT** (*Time to First Token*), and strips leading `<think>...</think>` blocks cleanly.
- **KV-Cache-Friendly Session Memory & Multi-Instance Safety**: Pins facts via `/mem`, compacts older turns only at 80% context, keeps the system prompt immutable to preserve KV cache hits, and uses **per-port temp files** (`server_out_<port>.tmp`, `server_err_<port>.tmp`, `memoria_sessao_<port>.tmp`) so multiple instances never collide.

---

## Screenshots

### Top-Bar Configuration Dropdown Menu (`tui.py`)
Floating overlay dropdown menus right beneath the fixed 2-line header (`▾ Model [F2]`, `▾ Compute [F3]`, `▾ Context [F4]`, `▾ Config [F5]`, `▾ Bench [F6]`, `▾ API [F7]`) showing `4GB / 8GB / 16GB` tiers with automatic hardware gating (`incompat` disabled on this 7.7 GB laptop).

![Top Configuration Dropdown Menu](docs/screenshots/tui-dropdown.png)

### 5-Prompt Multi-Model Benchmark Suite (`tui.py` → `▾ Bench [F6]`)
Select compatible models (missing ones auto-download; `8GB`/`16GB` models are disabled on incompatible laptops), run all 5 evaluation prompts, and export a single ChatGPT-ready `.txt` report.

![5-Prompt Multi-Model Benchmark Suite](docs/screenshots/tui-bench-models.png)

### Responsive TUI — Live Chat & Fixed Telemetry Footer (`tui.py`)
Real capture from `.\run.bat` running `Qwen2.5-1.5B-Instruct-Q4_K_M.gguf`: strictly 2-line fixed header with dropdown menu bar, scrollable streaming chat with `/mem` recall and live API test, and 2-line fixed input + telemetry footer (`Ctx`, `Tok`, `cache`, `t/s`, `TTFT`, `Temp`, `Mem`).

![Responsive TUI Chat](docs/screenshots/tui-chat.png)

### Responsive TUI — Model Picker (`tui.py`)
Fixed 2-line header + scrollable model table with sizes, tags (`censored` / `uncensored`), status, and fixed 2-line footer.

![Responsive TUI Model Picker](docs/screenshots/tui-models.png)

### Classic Mode Launcher Menu (`.\run.bat --classic`)
Zero-dependency PowerShell fallback with auto-detected CPU topology, free RAM, GPU classification (`integrated` / `discrete`), installed runtimes (`CPU + Vulkan`), direct top-bar selectors (`[A/C/H/G]`, `[B] Benchmark`, `[T/W] Interface`), and all 11 models.

![Model Launcher Menu](docs/screenshots/menu.png)

### Web Browser UI & Local OpenAI-Compatible API Server
Dedicated **`[W]` Server Mode** (`.\run.bat --server`) displaying clickable browser and API links, live endpoint health check (`[T] Test API` testing `/`, `/v1/models`, and `/v1/chat/completions`), and ready-to-copy client examples.

![Web Browser UI & Local API Server](docs/screenshots/server-api.png)

### Hardware Benchmark (CPU vs Hybrid vs Vulkan Integrated GPU)
Real output from `.\benchmark-hardware.ps1` on an **Intel Core i5-1135G7 + Intel Iris Xe Graphics** plugged into **AC power**.

![Hardware Benchmark](docs/screenshots/benchmark.png)

### Live Streaming Chat & Session Metrics
Shows real streaming output from `Qwen2.5-1.5B-Instruct-Q4_K_M.gguf`, pinned `/mem` recall, KV cache hits (`161/179`), TTFT, generation speed (`t/s`), `/stats`, and Session Summary.

![Streaming Chat Session](docs/screenshots/chat.png)

### GGUF Model Downloader
Interactive and scriptable Hugging Face downloader (`.\download-models.ps1`) with installed status, real file sizes, and batch options (`[C]`, `[U]`, `[A]`).

![GGUF Model Downloader](docs/screenshots/downloader.png)

---

## Web Browser UI & Local API

Every session launched by `run.bat` starts `llama-server.exe` with its built-in **Llama Chat Web UI** enabled (`--ui`) and an **OpenAI-compatible Local API** on `http://127.0.0.1:18080` (or the next free port).

- **Terminal + Web/API (`[T]`, default)**: Chat in the terminal while keeping the browser UI and API live. Type **`/web`** to open your browser or **`/api`** to display URLs and code examples.
- **Dedicated Server Mode (`[W]` or `.\run.bat --server`)**: Clean control console with `[O]` Open Browser, `[T]` Test API live, `[C]` Code Examples, `[S]` Switch Model, and `[Q]` Quit.

### Endpoints

| Method | Endpoint | Purpose |
| :---: | --- | --- |
| `GET` | `http://127.0.0.1:18080/` | Built-in **Web Browser Chat UI** |
| `GET` | `http://127.0.0.1:18080/health` | Server readiness / health check |
| `GET` | `http://127.0.0.1:18080/v1/models` | List loaded model ID(s) |
| `POST` | `http://127.0.0.1:18080/v1/chat/completions` | OpenAI-compatible chat completions (streaming & non-streaming) |

### Calling the Local API

**curl**
```bash
curl http://127.0.0.1:18080/v1/chat/completions \
  -H "Content-Type: application/json" \
  -d '{"model":"local","messages":[{"role":"user","content":"Hello!"}]}'
```

**PowerShell**
```powershell
$body = @{
    model    = "local"
    messages = @(@{ role = "user"; content = "Explain KV cache in one sentence." })
} | ConvertTo-Json -Depth 5

(Invoke-RestMethod "http://127.0.0.1:18080/v1/chat/completions" `
    -Method POST -ContentType "application/json" -Body $body).choices[0].message.content
```

**Python (`openai` SDK)**
```python
from openai import OpenAI

client = OpenAI(base_url="http://127.0.0.1:18080/v1", api_key="not-needed")
resp = client.chat.completions.create(
    model="local",
    messages=[{"role": "user", "content": "Hello from Python!"}],
)
print(resp.choices[0].message.content)
```

**Node.js / JavaScript (`fetch`)**
```javascript
const res = await fetch("http://127.0.0.1:18080/v1/chat/completions", {
  method: "POST",
  headers: { "Content-Type": "application/json" },
  body: JSON.stringify({
    model: "local",
    messages: [{ role: "user", content: "Hello from Node.js!" }],
  }),
});
const data = await res.json();
console.log(data.choices[0].message.content);
```

> [!TIP]
> To secure your local API (or allow LAN access with `$env:LLM_HOST = "0.0.0.0"`), set `$env:LLM_API_KEY = "your-secret"` before running `.\run.bat`. Pass `Authorization: Bearer your-secret` in your HTTP requests.

---

## Installation & Usage by Operating System

Choose your OS below — each section covers **both** the standalone `.zip` package and `git clone`, followed by daily CLI usage.

### 1. Windows 10 / 11 (`x64`)

**Requirements:** Windows 10/11, PowerShell 5.1+, built-in `curl.exe`, and Python 3.10+ *(optional, enables the fixed-frame TUI)*.

#### Option A — Standalone `.zip` (`local-llm-windows-x64.zip`)
1. Extract `local-llm-windows-x64.zip` (e.g., to `C:\local-llm\`).
2. Open PowerShell inside the extracted folder:
   ```powershell
   cd C:\local-llm\local-llm-windows-x64
   pip install -r requirements.txt      # Optional: enables responsive TUI
   .\download-models.ps1                # Pick a model (or -Censored / -Uncensored)
   .\benchmark-hardware.ps1             # Auto-detects best mode (CPU/Hybrid/Vulkan)
   .\run.bat                            # Launch!
   ```

#### Option B — Via `git clone`
```powershell
git clone https://github.com/marceloasl99/local-llm.git
cd local-llm
pip install -r requirements.txt        # Optional: enables responsive TUI
.\download-runtime.ps1 -Both           # Installs runtime-cpu\ + runtime-vulkan\
.\download-models.ps1                  # Interactive GGUF model downloader
.\run.bat --bench                      # Benchmarks hardware and opens launcher
```

#### Daily usage on Windows
```powershell
.\run.bat                # Responsive TUI (F2–F7 dropdown menus)
.\run.bat --classic      # Zero-dependency PowerShell fallback
.\run.bat --server       # Dedicated Web Browser UI + Local API (http://127.0.0.1:18080)
python model_benchmark.py --models qwen.gguf,Llama-3.2-1B-Instruct-Q4_K_M.gguf
```

---

### 2. Linux — Ubuntu 24.04 LTS (`x86_64`, CLI)

All commands below were written specifically for a clean **Ubuntu 24.04 LTS** terminal (desktop or headless SSH/VPS), including PEP 668 isolation via `.venv`.

#### Step 0 — Install Ubuntu 24.04 prerequisites
```bash
sudo apt-get update && sudo apt-get install -y \
  git curl tar unzip python3 python3-venv python3-pip
```

*(Optional — enable Vulkan GPU acceleration for AMD / Intel / NVIDIA GPUs:)*
```bash
sudo apt-get install -y libvulkan1 mesa-vulkan-drivers vulkan-tools
```

#### Option A — Standalone `.zip` (`local-llm-linux-ubuntu2404-x64.zip`)
```bash
unzip local-llm-linux-ubuntu2404-x64.zip
cd local-llm-linux-ubuntu2404-x64
chmod +x *.sh                          # Safety check (permissions are already preserved)
./install.sh                           # Creates .venv + TUI, keeps bundled runtimes, downloads starter model, benchmarks & creates ~/.local/bin/local-llm
```
*(Or fully unattended without prompts:)*
```bash
./install.sh --yes
```

> [!TIP]
> Because `runtime-cpu/` and `runtime-vulkan/` are already bundled inside the `.zip`, `./install.sh` skips downloading runtimes from GitHub automatically.

#### Option B — One-command `.git` auto-install
```bash
git clone https://github.com/marceloasl99/local-llm.git && cd local-llm/linux && ./install.sh
```
*(Unattended mode:)*
```bash
git clone https://github.com/marceloasl99/local-llm.git && cd local-llm/linux && ./install.sh --yes
```
*(NVIDIA GPU with CUDA:)*
```bash
git clone https://github.com/marceloasl99/local-llm.git && cd local-llm/linux && ./install.sh --cuda --yes
```

#### Daily usage on Ubuntu 24.04 (CLI)
```bash
# If ~/.local/bin is not yet in PATH:
export PATH="$HOME/.local/bin:$PATH"

local-llm                              # Launch Textual TUI (uses linux/.venv automatically)
local-llm --classic                    # Classic interactive terminal menu
local-llm --bench                      # Re-run CPU vs Hybrid vs GPU benchmark
./download-models.sh                   # Download more models (4GB / 8GB / 16GB tiers)
./run.sh --server                      # Dedicated Web UI + OpenAI API server
```

#### Headless VPS / SSH remote access on Ubuntu 24.04
```bash
# Bind to localhost and forward via SSH from your laptop (most secure):
local-llm --server
# On your laptop:
ssh -L 18080:127.0.0.1:18080 user@your-ubuntu-server
# Then open http://127.0.0.1:18080 in your local browser!

# Or expose on LAN with an API key:
LLM_HOST=0.0.0.0 LLM_PORT=18080 LLM_API_KEY="my-secret" local-llm --server

# Quick API sanity check:
curl http://127.0.0.1:18080/v1/chat/completions \
  -H "Content-Type: application/json" \
  -d '{"model":"local","messages":[{"role":"user","content":"Hello from Ubuntu 24.04!"}]}'
```

#### 5-prompt model benchmark on Ubuntu 24.04
```bash
LOCAL_LLM_DIR="$(pwd)" .venv/bin/python model_benchmark.py \
  --models "Qwen2.5-1.5B-Instruct-Q4_K_M.gguf,Llama-3.2-1B-Instruct-Q4_K_M.gguf"
```

*(If running from a git clone instead of the `.zip`, use `../model_benchmark.py`.)*

---

### 3. macOS (Apple Silicon M1–M4 & Intel)

**Requirements:** macOS 13+ with built-in `curl` and `python3` (Xcode Command Line Tools or Homebrew Python).

#### Option A — Standalone `.zip` (Apple Silicon M1–M4: `local-llm-macos-arm64.zip`)
```bash
unzip local-llm-macos-arm64.zip
cd local-llm-macos-arm64
chmod +x *.sh
xattr -dr com.apple.quarantine runtime-metal 2>/dev/null || true   # Clears Gatekeeper block
python3 -m pip install -r requirements.txt                         # Optional: enables TUI
./download-models.sh                                               # Filtered by Unified Memory
./benchmark-hardware.sh                                            # Metal GPU vs CPU vs Hybrid
./run.sh                                                           # Launch!
```

#### Option B — Via `git clone` (Apple Silicon & Intel Mac)
```bash
git clone https://github.com/marceloasl99/local-llm.git
cd local-llm/macos
chmod +x *.sh
./download-runtime.sh                  # Apple Silicon: Metal tarball | Intel Mac: use --brew
python3 -m pip install -r ../requirements.txt                      # Optional: enables TUI
./download-models.sh
./benchmark-hardware.sh
./run.sh
```

> [!NOTE]
> On **Intel Macs (`x86_64`)**, official `llama.cpp` GitHub releases do not ship prebuilt binaries — run `./download-runtime.sh --brew` (requires [Homebrew](https://brew.sh)).

#### Daily usage on macOS
```bash
./run.sh                 # Responsive TUI (or automatic classic fallback)
./run.sh --classic       # Classic interactive menu
./run.sh --server        # Dedicated Web UI + Local API (press [O] to open in Safari/Chrome)
./run.sh --bench         # Re-run Metal vs CPU vs Hybrid benchmark
./runtime-metal/llama-server --list-devices   # Confirm MTL0: Apple M... appears
```

---

## Hardware Benchmark (CPU vs Hybrid vs Integrated GPU)

Measured on **11th Gen Intel Core i5-1135G7 (4C/8T)**, **7.7 GB RAM**, **Intel Iris Xe Graphics (integrated, Vulkan0)**, with **`Qwen2.5-1.5B-Instruct-Q4_K_M.gguf`** (`ctx = 2048`, auto threads `4 gen / 8 batch`):

### AC Power (Plugged In — `MaxTokens: 64`, `Budget: 60s`)

| Mode | Backend | `-ngl` | Load Time | Prompt Speed | Gen Speed | Turn Total | Process RAM |
| --- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **CPU *(recommended)*** | CPU | `0` | **`1.83 s`** | `122.9 t/s` | `13.5 t/s` | `5.28 s` | `1689 MB` |
| Hybrid (`14/28`) | Vulkan | `14` | `3.85 s` | `92.4 t/s` | **`14.5 t/s`** | **`5.17 s`** | `1433 MB` |
| GPU (Full) | Vulkan | `99` | `3.87 s` | **`123.7 t/s`** | `13.6 t/s` | `5.25 s` | **`1423 MB`** |

### Battery Power (`MaxTokens: 96`)

| Mode | Backend | `-ngl` | Load Time | Prompt Speed | Gen Speed | Turn Total | Process RAM |
| --- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **CPU *(recommended)*** | CPU | `0` | **`2.67 s`** | **`119.6 t/s`** | `14.1 t/s` | `7.38 s` | `1689 MB` |
| Hybrid (`14/28`) | Vulkan | `14` | `5.44 s` | `94.8 t/s` | **`14.5 t/s`** | **`7.35 s`** | `1443 MB` |
| GPU (Full) | Vulkan | `99` | `12.43 s` | `43.1 t/s` | `13.2 t/s` | `8.94 s` | `1441 MB` |

> [!NOTE]
> **AC vs Battery takeaway on integrated GPUs:** On **AC power**, Vulkan `GPU (Full)` jumps nearly **3× faster** in prompt processing (`43.1` → `123.7 t/s`) and **3.2× faster** to load (`12.43 s` → `3.87 s`) while using **~266 MB less process RAM** than CPU. However, because `Hybrid (14/28)` only beats CPU by **2.1%** on AC (**0.4%** on battery) while taking **2.1× longer to load**, `benchmark-hardware.ps1` uses a smart iGPU threshold (`5%` on AC / `10%` on battery) and recommends **CPU** for the snappiest startup. On **discrete GPUs** (NVIDIA/AMD/Arc) or stronger APUs where GPU wins decisively, it automatically selects **Hybrid** or **Full GPU** — and you can press `[A]`, `[C]`, `[H]`, or `[G]` in the top menu bar anytime to switch modes directly.

### CPU Model Comparison (Measured on Auto Threads `-t 4 -tb 8`)

| Model | Size | Load Time | Prompt Speed | Generation Speed |
| --- | :---: | :---: | :---: | :---: |
| `qwen.gguf` | 378 MB | `1.43 s` | `240.3 t/s` | `33.3 t/s` |
| `Llama-3.2-1B-Instruct-Q4_K_M.gguf` | 770 MB | `3.31 s` | `159.0 t/s` | `16.0 t/s` |
| `gemma-3-1b-it-Q4_K_M.gguf` | 769 MB | `2.26 s` | `48.3 t/s` | `10.5 t/s` |
| `Qwen2.5-1.5B-Instruct-Q4_K_M.gguf` | 940 MB | `3.41 s` | `59.5 t/s` | `10.4 t/s` |
| `lfm3.gguf` | 1.05 GB | `3.08 s` | `64.6 t/s` | `9.7 t/s` |
| `SmolLM2-1.7B-Instruct-Q4_K_M.gguf` | 1007 MB | `2.89 s` | `106.4 t/s` | `9.2 t/s` |

> [!TIP]
> **Why Auto uses `physical / logical` threads (`-t 4 -tb 8`):** On `Qwen2.5-1.5B-Instruct-Q4_K_M.gguf`, `4` generation / `8` batch threads reached **`10.4 t/s`** (`3.41 s` load) vs **`3.6 t/s`** (`7.39 s` load) when oversubscribing `8 / 8` — a **2.9× speedup** during generation.

---

## Model Catalog (`4GB / 8GB / 16GB` Hardware Tiers)

All catalog entries live in [`models_catalog.json`](models_catalog.json) with verified Hugging Face `Q4_K_M` download URLs and minimum hardware requirements (`min_vram_gb` / `min_ram_gb`). Incompatible tiers are **automatically disabled** in the TUI dropdown, benchmark selector, and downloader on low-RAM laptops — and **automatically unlocked** on PCs with sufficient VRAM/RAM. Extra `.gguf` files dropped in the project root are discovered automatically.

### `4GB` Tier *(Laptops with 6–8 GB RAM or 4 GB GPUs)*

| File | Approx. Size | Tag | Source / Notes |
| --- | :---: | :---: | --- |
| `lfm3.gguf` | 1.05 GB | censored | Local model (Liquid AI LFM3) |
| `qwen.gguf` | 378 MB | censored | Local ultra-light Qwen model |
| `Llama-3.2-1B-Instruct-Q4_K_M.gguf` | 770 MB | censored | [`bartowski/Llama-3.2-1B-Instruct-GGUF`](https://huggingface.co/bartowski/Llama-3.2-1B-Instruct-GGUF) |
| `Qwen2.5-1.5B-Instruct-Q4_K_M.gguf` | 940 MB | censored | [`bartowski/Qwen2.5-1.5B-Instruct-GGUF`](https://huggingface.co/bartowski/Qwen2.5-1.5B-Instruct-GGUF) |
| `SmolLM2-1.7B-Instruct-Q4_K_M.gguf` | 1007 MB | censored | [`bartowski/SmolLM2-1.7B-Instruct-GGUF`](https://huggingface.co/bartowski/SmolLM2-1.7B-Instruct-GGUF) |
| `gemma-3-1b-it-Q4_K_M.gguf` | 769 MB | censored | [`unsloth/gemma-3-1b-it-GGUF`](https://huggingface.co/unsloth/gemma-3-1b-it-GGUF) |
| `gemma-3-1b-it-abliterated.q4_k_m.gguf` | 769 MB | uncensored | Local Gemma 3 1B abliterated |
| `Dolphin3.0-Llama3.2-1B-Q4_K_M.gguf` | 770 MB | uncensored | [`bartowski/Dolphin3.0-Llama3.2-1B-GGUF`](https://huggingface.co/bartowski/Dolphin3.0-Llama3.2-1B-GGUF) |
| `Llama-3.2-1B-Instruct-abliterated.Q4_K_M.gguf` | 911 MB | uncensored | [`mradermacher/Llama-3.2-1B-Instruct-abliterated-GGUF`](https://huggingface.co/mradermacher/Llama-3.2-1B-Instruct-abliterated-GGUF) |
| `Qwen2.5-1.5B-Instruct-abliterated.Q4_K_M.gguf` | 940 MB | uncensored | [`mradermacher/Qwen2.5-1.5B-Instruct-abliterated-GGUF`](https://huggingface.co/mradermacher/Qwen2.5-1.5B-Instruct-abliterated-GGUF) |
| `SmolLM2-1.7B-Instruct-abliterated.Q4_K_M.gguf` | 1007 MB | uncensored | [`mradermacher/SmolLM2-1.7B-Instruct-abliterated-GGUF`](https://huggingface.co/mradermacher/SmolLM2-1.7B-Instruct-abliterated-GGUF) |
| `Qwen2.5-3B-Instruct-Q4_K_M.gguf` | 1.93 GB | censored | [`bartowski/Qwen2.5-3B-Instruct-GGUF`](https://huggingface.co/bartowski/Qwen2.5-3B-Instruct-GGUF) |
| `Llama-3.2-3B-Instruct-Q4_K_M.gguf` | 2.02 GB | censored | [`bartowski/Llama-3.2-3B-Instruct-GGUF`](https://huggingface.co/bartowski/Llama-3.2-3B-Instruct-GGUF) |

### `8GB` Tier *(PCs with ≥8 GB VRAM or ≥12 GB RAM — `gemma-3-4b`: ≥6 GB VRAM / ≥10 GB RAM)*

| File | Approx. Size | Category | Source |
| --- | :---: | :---: | --- |
| `gemma-3-4b-it-Q4_K_M.gguf` | 2.49 GB | general | [`unsloth/gemma-3-4b-it-GGUF`](https://huggingface.co/unsloth/gemma-3-4b-it-GGUF) |
| `Mistral-7B-Instruct-v0.3-Q4_K_M.gguf` | 4.37 GB | general | [`bartowski/Mistral-7B-Instruct-v0.3-GGUF`](https://huggingface.co/bartowski/Mistral-7B-Instruct-v0.3-GGUF) |
| `Qwen2.5-7B-Instruct-Q4_K_M.gguf` | 4.68 GB | general | [`bartowski/Qwen2.5-7B-Instruct-GGUF`](https://huggingface.co/bartowski/Qwen2.5-7B-Instruct-GGUF) |
| `Qwen2.5-Coder-7B-Instruct-Q4_K_M.gguf` | 4.68 GB | coding | [`bartowski/Qwen2.5-Coder-7B-Instruct-GGUF`](https://huggingface.co/bartowski/Qwen2.5-Coder-7B-Instruct-GGUF) |
| `Meta-Llama-3.1-8B-Instruct-Q4_K_M.gguf` | 4.92 GB | general | [`bartowski/Meta-Llama-3.1-8B-Instruct-GGUF`](https://huggingface.co/bartowski/Meta-Llama-3.1-8B-Instruct-GGUF) |

### `16GB` Tier *(Workstations with ≥16 GB VRAM or ≥24 GB RAM)*

| File | Approx. Size | Category | Source |
| --- | :---: | :---: | --- |
| `gemma-3-12b-it-Q4_K_M.gguf` | 7.30 GB | general | [`unsloth/gemma-3-12b-it-GGUF`](https://huggingface.co/unsloth/gemma-3-12b-it-GGUF) |
| `Mistral-Nemo-Instruct-2407-Q4_K_M.gguf` | 7.48 GB | general | [`bartowski/Mistral-Nemo-Instruct-2407-GGUF`](https://huggingface.co/bartowski/Mistral-Nemo-Instruct-2407-GGUF) |
| `Qwen2.5-14B-Instruct-Q4_K_M.gguf` | 8.99 GB | general | [`bartowski/Qwen2.5-14B-Instruct-GGUF`](https://huggingface.co/bartowski/Qwen2.5-14B-Instruct-GGUF) |
| `Qwen2.5-Coder-14B-Instruct-Q4_K_M.gguf` | 8.99 GB | coding | [`bartowski/Qwen2.5-Coder-14B-Instruct-GGUF`](https://huggingface.co/bartowski/Qwen2.5-Coder-14B-Instruct-GGUF) |

## 5-Prompt Multi-Model Benchmark Suite (`model_benchmark.py`)

Compare multiple models side-by-side on **5 standardized evaluation prompts** and generate a single organized `.txt` report (`benchmark_report_YYYY-MM-DD_HHmmss.txt`, ignored by git) with a **ready-to-paste ChatGPT grading prompt** at the top:

1. **Programação (Python)** — log parser function, error handling, sorting & test case
2. **Redação (Somente Texto)** — 3 paragraphs of clean continuous Portuguese prose (strictly no lists/Markdown/code)
3. **Raciocínio Lógico e Matemática** — step-by-step electrical math + 3-box logic puzzle
4. **Extração Estruturada & JSON** — 3-bullet summary + strictly valid JSON array
5. **Explicação Técnica Didática** — CPU vs iGPU vs dGPU + KV cache

Run via the TUI (**`▾ Bench [F6]` → `5-Prompt Model Benchmark`** or **`/bench-models`**) or directly from CLI:

```powershell
python model_benchmark.py --models qwen.gguf,Llama-3.2-1B-Instruct-Q4_K_M.gguf,Qwen2.5-1.5B-Instruct-Q4_K_M.gguf
```

Missing compatible models are downloaded automatically unless `--no-download` is passed.

---

## Menu Shortcuts & In-Chat Commands

### Responsive TUI Keybindings & Dropdown Menus (`tui.py` v1.1.0)
| Key | Action |
| :---: | --- |
| `↑` / `↓` + `Enter` | Move through the model table (or slash-command popup) and launch/run |
| `/` | Open live **slash-command autocomplete popup** (with sub-argument completion) |
| `Tab` | Auto-fill highlighted slash command (or cycle widget focus) |
| `F2` | Open **Model** dropdown (`4GB / 8GB / 16GB` tiers, hardware gating, HF trending search) |
| `F3` | Open **Compute** dropdown (`Auto`, `CPU`, `Hybrid`, `GPU Full`, Benchmark) |
| `F4` | Open **Context** dropdown (`1024`, `2048`, `4096`, `8192`, `16384` tokens — live restart) |
| `F5` | Open **Config** dropdown (Temperature, Theme, Preset, Interface, Web UI, Compact, Doctor, Mem, Clear, Save) |
| `F6` | Open **Bench** dropdown (**5-Prompt Model Benchmark → `.txt`** & Hardware Benchmark) |
| `F7` | Open **API** dropdown (Open Browser, Test API, Examples, Stats) |
| `F8` | Show **Temporary Session Memory** (`/mem`) |
| `F9` | Open **Theme** dropdown (`github-dark`, `claude`, `antigravity`, `opencode`, `dracula`, `tokyo-night`, `catppuccin`, `matrix`) |
| `←` / `→` | Switch between top dropdown menus while open |
| `Esc` | Close active dropdown/popup, or stop active streaming generation |
| `Ctrl+L` | Clear chat history & temporary memory |
| `Ctrl+Q` | Stop `llama-server` and quit |

### Classic Launcher Menu Shortcuts (`.\run.bat --classic`)
| Key | Action |
| :---: | --- |
| `1–N` | Launch the selected model immediately with auto cores and active mode |
| `A` | Select **Auto** mode (uses `hardware_profile.json` or smart detection) |
| `C` | Select **CPU** mode (`-ngl 0`) |
| `H` | Select **Hybrid** mode (CPU + ~50% GPU offload) |
| `G` | Select **GPU (Full)** mode (`-ngl 99`) |
| `T` | Select **Terminal + Web/API** interface mode *(default)* |
| `W` | Select **Web Browser + Local API Server** interface mode |
| `B` | Run `benchmark-hardware.ps1` and auto-detect the best mode/cores for this PC |
| `D` | Launch `download-models.ps1` and refresh the model list |
| `R` | Launch `download-runtime.ps1` to install/update CPU or Vulkan GPU runtimes |
| `0` | Exit |

### In-Chat Commands *(type `/` in the TUI for live autocomplete)*
| Command | Action |
| --- | --- |
| `/help` *(alias: `/?`)* | Show categorized command guide & shortcuts |
| `/theme [name]` *(alias: `/themes`)* | Open **Theme** dropdown or switch among 8 persistent UI themes *(TUI)* |
| `/models` *(aliases: `/switch`, `/model`)* | Stop/switch and show the model & hardware-tier selector (`4GB/8GB/16GB`) |
| `/hf [query]` | Search trending GGUF models live from Hugging Face *(TUI)* |
| `/mode [auto\|cpu\|hybrid\|gpu]` | Switch compute backend (`CPU / Hybrid / GPU`) |
| `/ctx [size]` *(alias: `/context`)* | Open **Context** dropdown or set context window (`512–131072`) with live restart *(TUI)* |
| `/temp [0.0-2.0]` | Show or update sampling temperature live |
| `/preset [name]` *(alias: `/persona`)* | Switch persona & temperature (`default`, `coder`, `writer`, `concise`, `analyst`, `tutor`) *(TUI)* |
| `/system [text\|reset]` *(alias: `/sys`)* | View, override, or reset the active system prompt *(TUI)* |
| `/file [path] [question]` *(alias: `/attach`)* | Attach a local text/code file to context (max 16 KB) or list workspace files *(TUI)* |
| `/compact` | Manually compact older turns into temporary memory to free context tokens *(TUI)* |
| `/mem [fact\|del N\|clear]` *(alias: `/memory`)* | Show, pin, delete, or clear temporary session memory notes |
| `/copy [all\|code]` | Copy last AI reply or last fenced code block to clipboard *(+ OSC-52 SSH fallback)* *(TUI)* |
| `/undo` | Remove the last user + AI turn from conversation *(TUI)* |
| `/retry` *(alias: `/regen`)* | Regenerate the last AI response *(TUI)* |
| `/stop` | Cancel in-flight streaming generation *(also `Esc`)* *(TUI)* |
| `/find <text>` *(alias: `/search`)* | Search current conversation transcript *(TUI)* |
| `/save [filename]` *(alias: `/export`)* | Export conversation to Markdown (default: `chat_YYYY-MM-DD_HHmmss.md`) |
| `/clear` *(alias: `/new`)* | Clear chat history, staged files, pinned notes, and compacted summary |
| `/status` | Live status card (model, backend, URL, theme, preset, context, memory) *(TUI)* |
| `/doctor` | Full environment, CPU/RAM/GPU, runtime, profile & catalog diagnostics *(TUI)* |
| `/stats` | Show model, mode, context %, token totals, and average speed |
| `/bench-models` | Open the 5-prompt multi-model benchmark suite *(TUI)* |
| `/bench` | Run hardware benchmark and reload `hardware_profile.json` |
| `/web` *(aliases: `/browser`, `/open`)* | Open the Web Browser UI (`http://127.0.0.1:<port>`) |
| `/api` | Display Local OpenAI-compatible API URLs and code examples |
| `/test-api` | Run live `GET /`, `/v1/models`, and `POST /v1/chat/completions` check |
| `/config` | Open the **Config** dropdown menu *(TUI)* |
| `/version` *(alias: `/ver`)* | Display `local-llm v1.1.0` & runtime details |
| `/exit` *(aliases: `/quit`, `/sair`)* | Stop `llama-server`, remove temp files, and exit |

---

## Configuration

### System Prompt Resolution Order
1. **`system_prompt.md`** *(optional personal override — ignored by git; copy from [`system_prompt.example.md`](system_prompt.example.md))*
2. **`memoria.md`** *(default repository prompt)*
3. **Built-in English fallback**

### Environment Variables

| Variable | Default | Description |
| --- | :---: | --- |
| `LLM_MODE` | `auto` | Compute mode override: `auto`, `cpu`, `hybrid`, or `gpu` |
| `LLM_INTERFACE` | `terminal` | Interface mode: `terminal` or `server` *(same as `--server` / `--api` / `--web`)* |
| `LLM_HOST` | `127.0.0.1` | Bind address (set `0.0.0.0` for LAN access; pair with `LLM_API_KEY`) |
| `LLM_API_KEY` | *(none)* | Optional bearer API key for securing Local API & Web UI |
| `LLM_SLOTS` | `1` | Parallel server slots (`-np 1..8`) for concurrent API requests |
| `LLM_NO_UI` | `0` | Set to `1` to disable the built-in browser Web UI (`--no-ui`) |
| `LLM_THREADS` | Auto (`physical`) | Override CPU generation threads (`1` to max logical) |
| `LLM_THREADS_BATCH` | Auto (`logical`) | Override CPU batch threads (`1` to max logical) |
| `LLM_GPU_LAYERS` | Auto / profile | Force GPU offload layers (`0` = CPU, `99` = full GPU) |
| `LLM_CTX` | `2048` | Context window size in tokens (`512–131072`) |
| `LLM_PORT` | `18080` | Preferred local port (`1024–65535`; auto-increments if busy unless explicitly set) |
| `LLM_TEMP` | `0.6` | Initial sampling temperature (`0.0–2.0`) |
| `LLM_THEME` | `github-dark` | Default TUI theme (`github-dark`, `claude`, `antigravity`, `opencode`, `dracula`, `tokyo-night`, `catppuccin`, `matrix`) |
| `LLM_VERBOSE` | `0` | Set to `1` to stream raw `llama-server.exe` startup logs |

---

## GPU Acceleration (Vulkan / CUDA)

- **Integrated GPUs (Intel Iris/UHD, AMD Radeon) & AMD/NVIDIA GPUs**: Run `.\download-runtime.ps1 -Vulkan` (or `-Both` to also keep `runtime-cpu\`).
- **NVIDIA CUDA (dedicated GPUs)**: Extract a CUDA release from [ggml-org/llama.cpp Releases](https://github.com/ggml-org/llama.cpp/releases) into `runtime-cuda\` — `run.bat` automatically prioritizes `runtime-cuda\` > `runtime-vulkan\` > `runtime-gpu\` > `runtime-cpu\`.
- Run `.\benchmark-hardware.ps1` (takes ≤30s) to check whether `CPU`, `Hybrid`, or `GPU` is genuinely faster on your machine.

---

## Architecture

```mermaid
flowchart TD
    A["run.bat (UTF-8, smart pause)"] --> B["Auto-detect CPU cores/threads, RAM, GPU type & runtimes"]
    B --> C["Load hardware_profile.json (if benchmarked)"]
    C --> D["Catalog + auto-discover *.gguf"]
    D --> E["Top-Bar Menu (1-N, A/C/H/G Mode, T/W Interface, B/D/R)"]
    E -->|"[B]"| F["benchmark-hardware.ps1 (AC/Battery aware)"]
    F --> C
    E -->|"1-N"| G["Pick free port & per-port *.tmp logs"]
    G --> H["Launch llama-server.exe (--ui, CPU / Hybrid / Vulkan / CUDA)"]
    H --> W["Browser UI (http://127.0.0.1:port) & Local API (/v1/chat/completions)"]
    H -->|"Mode [T]"| I["SSE Streaming Terminal Chat (/web, /api, /mem, /save, /switch)"]
    H -->|"Mode [W]"| S["Server Control Console ([O] Browser, [T] Test API, [C] Code, [S] Switch)"]
    I -->|Ctx >= 80%| J["Compact older turns to memoria_sessao_<port>.tmp"]
    J --> I
    I -->|"/exit"| K["Stop server, clean *_<port>.tmp & print summary"]
    S -->|"[Q]"| K
```

---

## macOS Support (`/macos/`)

A dedicated macOS port lives in [`macos/`](macos/) with native **Apple Silicon Metal GPU (`MTL0`) + Unified Memory** support (`M1–M4`) and **Homebrew** support for Intel Macs (`x86_64`). It reuses the exact same `models_catalog.json`, responsive Textual TUI (`tui.py`), and 5-prompt model benchmark (`model_benchmark.py`):

```bash
cd macos
chmod +x *.sh
./download-runtime.sh      # Metal binary on arm64, Homebrew on Intel
./download-models.sh       # Auto-filtered by Mac RAM / Unified Memory
./benchmark-hardware.sh    # Metal GPU vs CPU vs Hybrid (AC/Battery aware)
./run.sh                   # Launches TUI (or classic fallback with --classic)
```

See [`macos/README.md`](macos/README.md) for Unified Memory tier tables, optional TUI setup, and troubleshooting.

---

## Linux Support (`/linux/`)

A complete Linux port lives in [`linux/`](linux/) (`x86_64` and `arm64`, **CPU / Vulkan / NVIDIA CUDA**, PEP 668-safe `.venv`, and headless SSH/VPS support) with a **single-command `.git` auto-installer**:

```bash
git clone https://github.com/marceloasl99/local-llm.git && cd local-llm/linux && ./install.sh
```

Or fully unattended (auto-installs TUI venv, best runtime, starter model, benchmark, and `~/.local/bin/local-llm`):

```bash
git clone https://github.com/marceloasl99/local-llm.git && cd local-llm/linux && ./install.sh --yes
```

See [`linux/README.md`](linux/README.md) for `curl | bash` bootstrap, CUDA/Vulkan flags, headless API server setup, and distro troubleshooting.

---

## Troubleshooting

- **`llama-server.exe not found`**: Run `.\download-runtime.ps1 -Both` (or `-Cpu` / `-Vulkan`).
- **Hybrid / GPU slower than CPU**: Normal on integrated GPUs sharing DDR4 RAM — run `.\benchmark-hardware.ps1` so `hardware_profile.json` picks the fastest mode for your laptop.
- **Benchmark stops early**: `benchmark-hardware.ps1` auto-scales its budget to **30s on Battery** and **60s on AC**. Override anytime with `.\benchmark-hardware.ps1 -MaxSeconds 90 -MaxTokens 96`.
- **Verbose startup diagnostics**: Run `$env:LLM_VERBOSE = "1"; .\run.bat`.
- **Two instances at once**: Supported — each session uses its own free port (`18080–18099`) and per-port temp files (`server_out_<port>.tmp`, `server_err_<port>.tmp`, `memoria_sessao_<port>.tmp`).

---

## License

This project is licensed under the [MIT License](LICENSE).
