<p align="center">
  <img src="docs/logo.png" alt="Onyx Logo" width="112" />
</p>

<h1 align="center">Onyx</h1>

<p align="center">
  <strong>A fast, zero-Docker local AI studio for Windows and Ollama.</strong><br/>
  Quantization picker, per-model context, cloud APIs, document OCR, image generation, Tailscale iOS PWA, and an optional 29-tool PC Agent.
</p>

<p align="center">
  <a href="https://github.com/DaniSaFernandes/onyx/releases/latest"><img alt="Latest Release" src="https://img.shields.io/github/v/release/DaniSaFernandes/onyx?color=10b981&label=release" /></a>
  <a href="LICENSE"><img alt="License: AGPL-3.0" src="https://img.shields.io/badge/license-AGPL--3.0-blue.svg" /></a>
  <img alt="Platform" src="https://img.shields.io/badge/platform-Windows%2010%2F11-60a5fa.svg" />
  <img alt="Runtime" src="https://img.shields.io/badge/runtime-PowerShell%205.1%20%2B%20Ollama-22d3ee.svg" />
  <img alt="Docker" src="https://img.shields.io/badge/docker-none-a78bfa.svg" />
</p>

<p align="center">
  <img src="docs/demo.gif" alt="Onyx v1.7.0 demo: chat, per-model context, model library, quantization picker, cloud APIs, image gen, and iPhone PWA" width="92%" />
</p>

---

## Why Onyx?

Most local LLM web apps drag in Docker Desktop, Python virtual environments, Node build steps, or a database just to chat with Ollama on your own PC. **Onyx** skips all of that. It runs straight on Windows 10/11 with **PowerShell 5.1**, **.NET 4.8**, and **Ollama**. Zero containers, zero npm, and zero telemetry.

When it launches, Onyx checks your **GPU (NVIDIA, AMD, or Intel) or CPU-only setup**, **VRAM, RAM, CPU, and free disk space**. It tunes context limits to match your hardware and suggests official Ollama models that actually fit, with 1-click install and live progress. Nothing gets downloaded until you click Install.

### Onyx vs. Alternatives

| Feature | **Onyx** | Open WebUI | LM Studio | Ollama CLI |
| :--- | :---: | :---: | :---: | :---: |
| **Setup on Windows** | Double-click `.bat` | Docker / Python | Large installer | CLI only |
| **External Dependencies** | **None (PS 5.1 + Ollama)** | Docker, Python, DB | Bundled Electron | Ollama only |
| **Quant Picker & Fit Math** | Built-in (Ollama + HF GGUF) | Manual | Built-in | Manual |
| **Per-Model Saved Context** | Built-in dropdown | Manual per chat | Built-in | Modelfile |
| **Tailscale / iOS PWA** | Built-in HTTPS + SAN cert | Extra reverse proxy | LAN only | No UI |
| **Chat-Only Guest PIN** | Built-in (`403` RBAC) | Multi-user DB | No | No |
| **PC Agent (Undo + AST Plan)** | **29 tools + MCP, optional** | Plugins/tools | MCP clients | No |

## What You Get

- **Redesigned Model Library & Quantization Picker**
  - Clean single-row filters (`All`, `Coding`, `General`, `Vision`, `Uncensored`), a `Fits my PC` toggle, `Fit @ 4K to 32K`, and both **Ollama** and **Hugging Face GGUF** sources.
  - Click any model card (or **Versions** on a recommended model) to pick the exact quantization before downloading. You get plain-language quality notes, slim VRAM fit bars, sorting (`Best fit`, `Smallest`, `Highest quality`), and a `Best for your PC` highlight only when a version genuinely fits your GPU.
  - Automatically skips `MTP` draft files, `mmproj` projectors, `LoRA` adapters, and `imatrix` sidecars on Hugging Face so you only see runnable models.
  - **Installed Models** sit at the top of **Settings > Models**, each with its own saved **Context Length** (`Auto`, `4K` to `128K`) stored in `settings.json` (`modelContexts`) and applied automatically in chats.

- **Hardware Auto-Detection, Remote Ollama & GPU Controls**
  - Point Onyx at **local Ollama** or a **remote Ollama server** on another PC or Tailscale box (e.g. `http://100.x.y.z:11434`) right inside **Settings > System & GPU**, via `$env:ONYX_OLLAMA_URL`, or via `start-onyx.ps1 -OllamaUrl http://...`. When configured for a remote host, Onyx skips auto-starting local Ollama automatically.
  - Reads NVIDIA VRAM, temperature, power, and load via `nvidia-smi` (accounting for Windows desktop VRAM reserve), plus AMD/Intel VRAM via WMI and 64-bit registry fallback.
  - Checks real Ollama `/api/show` capabilities (`vision`, `tools`, `thinking`) and tracks load outcomes (`loaded` or `failed`).
  - Live **GPU layers**, **CPU threads**, **Keep-Alive**, **KV Cache precision** (`f16`, `q8_0`, `q4_0`), **Flash Attention**, and exact GQA KV-cache fit math.
  - Automatically routes attached images to an installed vision model when your current model is text-only.

- **Knowledge Workspaces, URL Import & Native Windows OCR**
  - Shared or private workspaces with drag-and-drop uploads for **PDF**, **DOCX**, **XLSX**, **PPTX**, Markdown, text, and code, plus **+ URL** web page import (SSRF-guarded) and SHA-256 duplicate detection.
  - Pure PowerShell PDF extraction with `ToUnicode` CMap decoding and clickable **citation pills** that open the exact source snippet.
  - Built-in **Native Windows OCR** (`Windows.Media.Ocr` + `Windows.Data.Pdf`) adds a 1-click **OCR** button on attached images and automatically extracts text from scanned PDFs with zero extra installs.

- **Multi-Provider Cloud & Remote APIs** *(optional, Admin/local only)*
  - Connect **OpenAI**, **Anthropic (Claude)**, **OpenRouter**, **Groq**, **DeepSeek**, **Google Gemini**, or any **Custom OpenAI-Compatible** server (LM Studio, llama-server, vLLM) in **Settings > Providers**.
  - Includes **Test & Load** discovery, searchable model chips, custom headers and timeouts, clear HTTP error hints, automatic `temperature` handling for reasoning models (`o1`, `o3`, `o4`, `deepseek-reasoner`), and NTFS-ACL key storage (always masked as `••••••` in the browser).

- **Image Generation (`/imagine`) & 1-Click Backup / Restore**
  - Generate images right inside chat with `/imagine` via **OpenAI**, a saved OpenAI-compatible provider, **Automatic1111**, or **ComfyUI** (auto checkpoint discovery). Keys stay NTFS-ACL protected in `data/image_gen.json`.
  - Export and restore full `.zip` backups in **Settings > General**. Unchecking **Include secrets** strips API keys, headers, PINs, and user credentials. Sessions and TLS certs are never exported or overwritten, zip-slip and `.ps1` files are blocked, and a pre-restore backup is saved automatically.

- **Voice Mode, Search, Live Preview, Prompts & Compare**
  - Browser voice input (with proper `microphone=(self)` permissions policy and clear error messages), plus text-to-speech playback (`0.8x` to `1.5x`).
  - Full-text chat search with `<mark>` highlights, `Ctrl+K` Command Palette, pinned and grouped conversations, and jump-to-message highlights.
  - **Live HTML/SVG Preview** inside an isolated `sandbox="allow-scripts"` iframe with Mobile/Desktop toggle, Light/Dark background switch, and live JS error bar.
  - **Prompt Library (`/`)** with editable starters and `{{clipboard}}` / `{{cursor}}` placeholders, plus **Side-by-Side Model Compare** with live `t/s` and collapsible reasoning.

- **10 Languages & Calm Obsidian UI / iOS PWA**
  - Auto-detects your Windows or browser locale across **10 languages**: English (always listed first), Português (Portugal), Português (Brasil), Español, Français, Deutsch, Italiano, Nederlands, 简体中文, and 日本語.
  - Ready for **iOS Safari > Share > Add to Home Screen** with opaque `180x180` icon, `manifest.webmanifest`, `viewport-fit=cover`, and full safe-area insets.
  - Offline-bundled `marked`, `DOMPurify`, and `highlight.js` in `webui/vendor/`.

- **Multi-User Team Accounts & Guest Isolation**
  - **Admin** and **Member** accounts with salted PBKDF2-SHA256 passwords, private chat histories, self-service password change, and per-user permissions (Web Search, Uncensored, Cloud APIs, PC Agent, Allowed Workspaces).
  - Random 6-digit **Admin PIN** generated on first launch (shown locally in **Settings > Remote & Guest**).
  - Optional **Guest PIN** mode strictly limited to chat (`403` enforced server-side on PC Agent, chats, audit log, blobs, model installs/deletes, VRAM unload, and shutdown).
  - Loopback-only passwordless local access (DNS rebinding guard), fail-closed CSRF `Origin` checks, `Content-Security-Policy`, `DOMPurify` sanitization, constant-time PIN checks, SHA-256 hashed persistent sessions (`data/sessions.json`), rate limits (`429`), lockout, `HttpOnly; SameSite=Lax` cookies, and a secret-redacted audit log.

- **Optional PC Agent Mode** *(off by default, Admin/local only)*
  - Four modes: `Chat`, `Plan` (read-only with PowerShell AST safety guard), `Confirm` (read-only runs automatically, edits ask Run / Allow in session / Cancel), and `Turbo`.
  - **29 built-in tools** plus **HTTP/SSE and local `stdio` MCP**: `list_dir`, `glob_files`, `grep_search` (uses `rg` when available), `read_file`, `write_file`, `patch_file` (6-pass fuzzy matching preserving BOM/CRLF), `multi_edit`, `append_to_file`, `move_file`, `delete_file`, `undo_last_edit`, `run_powershell` (persistent session, live streaming, Win32 Job Objects, mid-run cancel), `start_background`, `list_jobs`, `read_job_log`, `stop_job`, `git_status`, `git_diff`, `git_checkpoint`, `index_docs`, `search_docs`, `update_plan`, `update_notes`, `load_skill`, `export_pdf`, `web_search`, `fetch_webpage` (SSRF-guarded), `open_path`, and `screenshot`.
  - Per-chat Working Folder lock, auto-injected `ONYX.md` / `AGENTS.md` + compact repo map, parallel read-only tool batches, automatic Undo snapshots, post-edit syntax validation (`.ps1`, `.json`, `.js`, `.py`, `.html`), background server-side execution (`POST /api/agent/run`), doom-loop breakers, and context compaction.

- **Built-In Auto-Updater & OpenAI-Compatible API**
  - Checks GitHub Releases with dismissible update banners, release notes preview, **Skip**, and optional auto-update (off by default). Verifies SHA-256 checksums, preserves `webui/data/`, and rolls back automatically if the health check fails.
  - HTTP/1.1 Keep-Alive, Gzip, weak `ETag` / `304`, `ConnectionLimit = 64`, idle-chunk watchdogs, automatic HTTP 500/502/503 retry with safe `num_ctx` step-down, and Admin/local `GET /v1/models` + `POST /v1/chat/completions` SSE endpoints.

## Screenshots

<p align="center">
  <img src="docs/preview-desktop.png" alt="Onyx v1.7.0 Desktop UI" width="76%" />
  &nbsp;&nbsp;
  <img src="docs/preview-mobile.png" alt="Onyx v1.7.0 Mobile iOS PWA" width="19%" />
</p>

## Hardware Auto-Tuning Tiers

| Tier | Detected Memory | Recommended Ollama Models | Default Context |
| :--- | :--- | :--- | :---: |
| **Ultra** | `24 GB+` VRAM | `qwen3:32b`, `gemma3:27b`, `deepseek-r1:32b`, `gpt-oss:20b` | `32K` |
| **High** | `14 to 22 GB` VRAM | `gpt-oss:20b`, `gemma3:12b`, `qwen3:14b`, `qwen2.5-coder:14b` | `24K` |
| **Mid-Range** | `8 to 12 GB` VRAM | `qwen3:8b`, `gemma3:4b`, `qwen2.5-coder:7b`, `deepseek-r1:8b` | `12K` |
| **Entry** | `4 to 7 GB` VRAM or `14 GB+` RAM | `qwen3:4b`, `gemma3:4b`, `llama3.2:3b`, `qwen2.5-coder:3b` | `8K` |
| **Compact** | CPU / Low RAM | `qwen3:1.7b`, `llama3.2:1b`, `gemma3:1b` | `4K` |

## Quick Start

1. **Install [Ollama](https://ollama.com/download)** on Windows 10/11.
2. **Download the latest `.zip`** from [GitHub Releases](https://github.com/DaniSaFernandes/onyx/releases/latest) (each release ships with a `.sha256` checksum), or clone:
   ```powershell
   git clone https://github.com/DaniSaFernandes/onyx.git
   cd onyx
   ```
3. **Double-click `Start-Onyx.bat`** (or run `.\start-onyx.ps1`).
4. Open `http://127.0.0.1:8080`. If you do not have any models yet, head to **Settings > Models** and pick one recommended for your PC (or browse all of Ollama and Hugging Face GGUF).

### Optional: Start Silently with Windows
```powershell
powershell -ExecutionPolicy Bypass -File .\install-autostart.ps1
# Remove anytime:
powershell -ExecutionPolicy Bypass -File .\install-autostart.ps1 -Uninstall
```

### Optional: Access from Your Phone via Tailscale
1. Install [Tailscale](https://tailscale.com/) on your PC and phone (same tailnet).
2. Open **Settings > Remote & Guest** locally in Onyx to copy your **Tailscale HTTPS URL** and **Admin PIN** (or set up a restricted **Guest PIN**).
3. In **iOS Safari**, open the URL and tap **Share > Add to Home Screen** to install Onyx as a fullscreen app.

## What These Scripts Touch (and How to Audit)

Running unsigned `.bat` / `.ps1` scripts on Windows deserves a quick look under the hood. Every line of Onyx is plain, readable PowerShell and vanilla JS with no compiled binaries or obfuscation:

- **`Start-Onyx.bat` / `start-onyx.ps1`**: Sets scoped `OLLAMA_ORIGINS`, makes sure Ollama is running on `127.0.0.1:11434`, and starts `webui/serve-ui.ps1` (HTTP `8080` / HTTPS `8443`). It does not touch the registry, install drivers, download models automatically, or add startup entries (autostart is opt-in via `install-autostart.ps1`).
- **Disk state**: Stored strictly inside `webui/data/` (gitignored): `admin_pin.txt`, `guest_config.json`, `sessions.json` (SHA-256 hashed), `onyx-ssl.pfx`, `audit.log`, `update_config.json`, `settings.json`, `providers.json`, `users.json`, `image_gen.json`, `workspaces/`, `chats/*.json`, `blobs/`, `agent_snapshots/`, `bg_jobs/`, and `rag_index/`. Short-lived `%TEMP%\onyx_*` files are cleaned on startup.
- **SmartScreen warning**: Releases are not signed with a paid EV certificate. You can verify the downloaded archive matches the SHA-256 checksum published on the release page:
  ```powershell
  Get-FileHash .\Onyx-v1.7.3-Windows.zip -Algorithm SHA256
  ```
- **Agent safety**: PC Agent mode is **OFF by default**, blocked (`403`) for Guests, includes AST-checked read-only `Plan` mode, and takes Undo snapshots before every edit. Only switch to `Turbo` for prompts and models you trust.
- **Remote security**: Localhost (`127.0.0.1`) skips PIN login. Every LAN, Tailscale, or proxied request requires authentication. Change your Admin PIN before exposing Onyx publicly (for example, through `tailscale funnel`).

## Project Structure

```text
onyx/
├── Start-Onyx.bat           # Double-click portable launcher
├── start-onyx.ps1           # Auto-tunes and starts Ollama + Onyx server
├── install-autostart.ps1    # Optional Windows Startup VBS installer
├── webui/
│   ├── serve-ui.ps1         # Multi-threaded HTTP/HTTPS coordinator + TLS SAN cert + system tray
│   ├── server-lib.ps1       # Hardware detection, GPU fit math, RBAC, updater, model proxy, chat storage
│   ├── agent-engine.ps1     # Agent Engine (29 tools, fuzzy patch, undo, RAG, Job Objects, MCP)
│   ├── providers.ps1        # Multi-provider cloud API proxy (OpenAI-compatible & Anthropic SSE)
│   ├── docs-rag.ps1         # Pure-PS PDF/DOCX/XLSX/PPTX extraction, ToUnicode CMap, and Workspaces
│   ├── users.ps1            # Multi-user team accounts (PBKDF2-SHA256) and workspace RBAC
│   ├── extras.ps1           # Native Windows OCR, URL import, Backup/Restore (.zip), and /imagine
│   ├── updater.ps1          # Detached SHA-256-verified self-updater with backup and auto-rollback
│   ├── skills/              # On-demand Markdown workflow skills loaded via load_skill
│   ├── index.html           # Single-file obsidian Web UI / iOS PWA
│   ├── i18n.js              # Multi-language dictionary and PC locale resolver (10 languages)
│   ├── manifest.webmanifest # PWA manifest
│   ├── icons/               # Full-bleed PNG and SVG app icons
│   ├── vendor/              # Offline marked, DOMPurify, highlight.js
│   └── data/                # Local gitignored state (PIN, chats, hashed sessions, TLS cert, audit log)
└── docs/                    # Logo, demo GIF, and screenshots
```

## Feedback, Bugs & Contributing

Found a bug, hit a quirk with your GPU or Ollama version, or have an idea?
- Open an issue in **[GitHub Issues](https://github.com/DaniSaFernandes/onyx/issues)**. Bug reports and ideas are always welcome.
- Watch **[Releases](https://github.com/DaniSaFernandes/onyx/releases)** or turn on update checks inside Onyx.
- If Onyx saves you from wrestling with Docker on Windows, a **Star** helps others find it.

## License

Copyright © 2026 DaniSaFernandes.

Licensed under the **GNU Affero General Public License v3.0 (AGPLv3)**. See [LICENSE](LICENSE) for the full text.

Any derivative work or modified version (including versions offered as a service over a network) must also be licensed under AGPLv3 with source code made available.
