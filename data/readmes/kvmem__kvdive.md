<div align="center">

<img src="docs/assets/hero-banner.svg" alt="KV-Dive — Native Rust Full-Duplex Voice & MCP Desktop Agent" width="100%" />

<br />

[![CI](https://github.com/kvmem/kvdive/actions/workflows/ci.yml/badge.svg)](https://github.com/kvmem/kvdive/actions/workflows/ci.yml)
[![Release](https://img.shields.io/github/v/release/kvmem/kvdive?color=10b981)](https://github.com/kvmem/kvdive/releases)
[![License: MIT](https://img.shields.io/badge/License-MIT-38bdf8.svg)](LICENSE)
[![Platforms](https://img.shields.io/badge/OS-Windows%2010%2F11%20%7C%20Linux%20X11-6366f1)](#quick-start)
[![MCP](https://img.shields.io/badge/MCP-16%20Desktop%20Tools-a855f7)](#1-give-claude-code--codex-desktop-hands-mcp)

<h3>Control your Windows or Linux desktop by voice, chat, or MCP —<br/>fast enough to feel real-time, interruptible in 0 ms, and built to run locally.</h3>

<p>
  <strong>English</strong> &nbsp;·&nbsp;
  <a href="README.zh-CN.md">简体中文</a> &nbsp;·&nbsp;
  <a href="https://kvmem.github.io/kvdive/">Interactive Showcase</a> &nbsp;·&nbsp;
  <a href="docs/deployment.md">Deployment Guide</a> &nbsp;·&nbsp;
  <a href="docs/architecture.md">Architecture</a>
</p>

</div>

---

## See It in Action (79s Uncut, 1× Real-Time)

One continuous, uncut morning workflow on a single local RTX 4090 (`Qwen4-35B-A3B`) across **4 real apps** — zero speedup, zero synthetic demo pages, live 48 px cursor and frosted-glass HUD:

<p align="center">
  <img src="docs/assets/demos/00_full_day_workflow_1x.gif" alt="79-second uncut 1x real-time KV-Dive workflow across Chrome, LibreOffice Impress, Background Slow Brain, LibreOffice Calc, SVG Report, and Excalidraw Safety Gate" width="100%" />
</p>

**What just happened in 79 seconds:**

1. **`00:00` Live web lookup (Chrome)** — Jumps to `github.com/kvmem/kvdive/releases` and scrolls the release notes (`3.1 s`).
2. **`00:04` Slide edit + `0 ms` mid-flight steer (LibreOffice Impress)** — Updates `3. Pending` → `3. Shipped`, then gets redirected mid-sentence to leave cards 1–2 untouched, update `Status: Ready for v0.2.1`, and save (`10.6 s`).
3. **`00:16` Dispatch background report** — Sends 3 local CSV & notes files to the background slow brain to build an offline SVG chart dashboard (`1.3 s` dispatch).
4. **`00:19` Parallel spreadsheet work on the same GPU (LibreOffice Calc)** — Without waiting for the report, switches to an 8-department budget sheet, edits `C2`/`C5`, writes `=SUM` & QoQ `%` formulas (`15,900`, `18,150`, `+14.2%`), and saves (`16.7 s`, `96%` KV reuse — notice the amber *"yielding to foreground"* badge in the HUD).
5. **`00:52` Open finished chart dashboard (Chrome)** — Switches back to Chrome, opens a new tab, and loads the generated dark-slate `Morning_Briefing.html` with KPI cards, red overrun alerts, and SVG bar charts (`8.8 s`).
6. **`01:05` Visual safety gate (Excalidraw)** — Switches to the Excalidraw tab and tries to click *Reset the canvas*; KV-Dive freezes before clicking, highlights the menu item in orange-red, and pops the frosted-glass confirmation card until the mouse clicks *Cancel* (`10.9 s`, zero data loss).

---

## Why KV-Dive?

Most desktop agents stall for several seconds per screenshot, freeze your machine during long tasks, and cannot be stopped once they start clicking. KV-Dive solves those four daily friction points in a single native Rust binary:

- **Fast enough to use every day** — Native OS capture (`DXGI` on Windows, `XDamage` + `MIT-SHM` on Linux) plus KV-cache reuse with [KVMem](https://github.com/kvmem/kvmem) cut multi-step work by **3.88×**. Still works out of the box with OpenAI, Anthropic, DeepSeek, Ollama, vLLM, or `llama-server`.
- **Interrupt or change direction in `0 ms`** — Say *"stop"* or type a new instruction mid-flight to pivot while keeping completed work. Move or click your physical mouse anytime to take over immediately.
- **Two brains on one GPU** — Offload multi-file analysis, charting, or coding to a background CLI worker while the foreground mouse stays responsive via a built-in yielding proxy.
- **Safe by default** — Destructive actions pause with a visual highlight box and a local confirmation card that synthetic clicks cannot approve. On Linux, even a hard `SIGKILL` mid-drag releases stuck keys in `4.2 ms`.

---

## Quick Start

Start right away with any cloud API — a local GPU and local voice models are both optional. Pick the workflow you want:

### 1. Give Claude Code / Codex Desktop Hands (MCP)

Download the single binary from [GitHub Releases](https://github.com/kvmem/kvdive/releases) (or build with `cargo build --release`), run `kv-dive mcp-config --client claude-code` (or `codex` / `cursor`), or add this to your MCP config:

```json
{
  "mcpServers": {
    "kv-dive": {
      "command": "/path/to/kv-dive",
      "args": ["--mcp"],
      "env": {
        "KVMEM_URL": "https://api.openai.com",
        "KVMEM_MODEL": "gpt-4o",
        "KVMEM_API_KEY": "sk-...",
        "DIVE_CONFIRM_GATE": "1"
      }
    }
  }
}
```

<details>
<summary>See all 16 exposed MCP tools &amp; supported API modes</summary>

- **High-level**: `desktop_do`
- **Perception**: `list_windows`, `inspect_window`, `act_control`, `screenshot`, `overlay_annotate`
- **Input & windows**: `click_point`, `drag_point`, `send_keys`, `paste_text`, `scroll`, `window_action`, `launch_app`
- **Session & safety**: `session_status`, `session_stop`, `session_resume`

Set `DIVE_API_MODE` to `openai_compatible` (default: KVMem / `llama-server` / vLLM / Ollama / DeepSeek / OpenRouter), `openai_responses` (OpenAI), or `anthropic_messages` (Claude).

</details>

### 2. Run as Your Desktop Assistant (Windows & Linux)

**Windows 10 / 11 (x64)** — unpack the release zip, then run in PowerShell:

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File scripts\setup-win.ps1 -Preset openai   # or -SkipVoice for text-only Spotlight
.\KV-Dive.cmd doctor
.\KV-Dive.cmd --mic    # launches frosted-glass HUD + Alt+Space Spotlight (falls back to text if no voice pack)
```

**Linux (X11 x64)** — unpack the release tarball or build with `cargo build --release` (zero C `-dev` headers):

```bash
./kv-dive init --preset openai --yes         # interactive wizard (`./kv-dive init`) supports 8 cloud & local presets
./kv-dive doctor
./kv-dive --mic                              # or ./kv-dive --chat for non-blocking terminal chat
```

### Everyday Shortcuts

| Shortcut | Action |
|---|---|
| `Alt+Space` | Open or hide the Spotlight command bar |
| Hold `Right Ctrl` | Global Push-to-Talk (works even in standby) |
| Tap `Alt+V` | Start or stop a hands-free voice session (with speaker echo cancellation) |
| `Alt+Shift+S` | Emergency stop (`< 1 ms` cancel) — or simply click/move your mouse to take over |

---

## Why It Feels Fast: `3.88×` Side-by-Side (1× Real-Time)

Same RTX 4090, same `Qwen4-35B-A3B` model, same 8-department spreadsheet task. Right side (`KV-Dive + KVMem`, `97%` KV reuse) finishes verified in **`14.5 s`** while stateless cold prefill (`0%` KV reuse) takes **`56.1 s`**:

<p align="center">
  <img src="docs/assets/demos/04_split_kvmem_speedup_1x.gif" alt="1x real-time side-by-side comparison: Stateless 56.1s vs KV-Dive + KVMem 14.5s (3.88x faster)" width="100%" />
</p>

### Measured Highlights

| What we measured | Baseline | KV-Dive |
|---|---:|---:|
| **8-dept financial sheet (RTX 4090, 1× split)** | 56.1 s (`0%` KV hit) | **14.5 s** (`97%` KV hit — **3.88× faster**) |
| **Windows 11 3.2K screen capture (`DXGI` vs `GDI`)** | 84.1 ms | **33.0 ms** (`0 MiB` dGPU VRAM) |
| **Unseen webpage prefill while speaking** | 1,333 ms cold | **153 ms** (**8.72× faster** first action) |
| **Linux 6-suite desktop eval (51 tasks, 9 unseen)** | 46/51 (`v0.1.0`) | **48/51 (94.1%)** · unseen split **9/9 (100%)** |
| **Mid-flight stop & `SIGKILL` key release** | Wait / stuck keys | **`< 1 ms` stop** · **`4.2 ms` key reaper** |

**Current limits (upfront):** Native **macOS** support is tracked in [Issue #41](https://github.com/kvmem/kvdive/issues/41); Linux currently targets **X11** (Wayland pending); 80+ step pure-pixel canvas games remain model-limited (`2/5`). Full 14-suite methodology and scripts live in [benchmarks/README.md](benchmarks/README.md).

<details>
<summary><strong>Watch 4 more individual 1× real-app clips (Dual Brain, 4-Node Excalidraw, 0ms Steer, Safety Gate)</strong></summary>

<br />

<table>
  <tr>
    <td width="50%" valign="top">
      <strong>Single-GPU Dual Brain (Calc + SVG Report)</strong><br />
      <sub>Background report + live Calc edits running together on one RTX 4090.</sub><br /><br />
      <img src="docs/assets/demos/01_dual_brain_parallel_1x.gif" alt="Single-GPU dual brain Calc + SVG report" width="100%" />
    </td>
    <td width="50%" valign="top">
      <strong>4-Node Architecture on <code>excalidraw.com</code></strong><br />
      <sub>28 consecutive live mouse steps, centered labels &amp; aligned arrows (<code>29.6 s</code>).</sub><br /><br />
      <img src="docs/assets/demos/02_excalidraw_4node_arch_1x.gif" alt="4-node architecture drawn on excalidraw.com" width="100%" />
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <strong><code>0 ms</code> Mid-Flight Steer (Impress)</strong><br />
      <sub>Redirects mid-batch while keeping completed edits intact (<code>14.2 s</code>).</sub><br /><br />
      <img src="docs/assets/demos/03_impress_midflight_steer_1x.gif" alt="0ms mid-flight steer in LibreOffice Impress" width="100%" />
    </td>
    <td width="50%" valign="top">
      <strong>OS Visual Safety Gate (<code>DIVE_CONFIRM_GATE=1</code>)</strong><br />
      <sub>Orange-red risky box + Confirm Sheet blocks <em>Reset the canvas</em> (<code>6.9 s</code>).</sub><br /><br />
      <img src="docs/assets/demos/05_safety_confirm_gate_1x.gif" alt="OS visual safety gate blocking Reset the canvas" width="100%" />
    </td>
  </tr>
</table>

</details>

---

## How It Works

```mermaid
flowchart LR
  User["Voice / Spotlight / Chat / MCP"] --> Core["kv-core (Rust)<br/>Planner · Safety Gate · Yielding Proxy · 16 MCP Tools"]
  Core --> OS["Native OS Backends<br/>Win11 (DXGI · UIA · WebView2) · Linux (XDamage · AT-SPI2 · WebKit2)"]
  Core --> LLM["Any Multimodal LLM<br/>Local KVMem (Full-Duplex) · llama-server · vLLM · Cloud APIs"]
```

<details>
<summary><strong>Common environment variables &amp; optional Qwen-Omni audio mode</strong></summary>

Full reference in [docs/en/configuration.md](docs/en/configuration.md) and [KV-Dive.settings.example.json](KV-Dive.settings.example.json).

| Variable | Default | Purpose |
|---|---|---|
| `KVMEM_URL` / `KVMEM_MODEL` | `http://127.0.0.1:18200` / `qwen4-35b-a3b` | Model endpoint and model ID |
| `DIVE_API_MODE` / `KVMEM_API_KEY` | `openai_compatible` / _(unset)_ | Protocol (`openai_compatible` \| `openai_responses` \| `anthropic_messages`) and key |
| `DIVE_CONFIRM_GATE` | `0` | Set to `1` for physical-click confirmation before destructive actions |
| `DIVE_VOICE_MODE` / `DIVE_ECHO_SUPPRESS` | `session` / `aec` | Voice trigger (`session` \| `ptt` \| `continuous`) and speaker echo suppression |
| `DIVE_THINK_MODE` / `DIVE_THINK_BUDGET` | `adaptive` / `256` | Reasoning mode (`adaptive` \| `on` \| `off` \| `server`), live-switchable in HUD `⚙` |
| `KVDIVE_WORKER_CMD` / `DIVE_ASYNC_WORKER` | _(unset)_ / `1` | Background slow-brain CLI worker with foreground yielding |
| `DIVE_OMNI` / `DIVE_OMNI_OUTPUT` | auto / `text` | Optional direct audio to Qwen-Omni (`text+audio` streams speech back) |

</details>

---

## Docs, Roadmap & License

- **Guides**: [Interactive Showcase](https://kvmem.github.io/kvdive/) · [Deployment Guide](docs/deployment.md) · [Configuration](docs/en/configuration.md) · [Architecture](docs/architecture.md) · [KVMem Protocol](docs/protocol/kvmem-duplex.md) · [Benchmarks](benchmarks/README.md) · [Security](SECURITY.md)
- **Community & Roadmap**: [Discussions](https://github.com/kvmem/kvdive/discussions) · [v0.3.0 Tracking Issue #42](https://github.com/kvmem/kvdive/issues/42) (zero-GPU provider wizard, pluggable slow brains, macOS MVP) · [Changelog](CHANGELOG.md) · [Contributing](CONTRIBUTING.md) · [Code of Conduct](CODE_OF_CONDUCT.md)
- **License**: [MIT](LICENSE) (see [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md) for optional local voice models and upstream crates).
