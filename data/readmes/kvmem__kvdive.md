<div align="center">

<img src="docs/assets/hero-banner.svg" alt="KV-Dive — Native Rust Full-Duplex Voice & MCP Desktop Agent" width="100%" />

<br />

[![CI](https://github.com/kvmem/kvdive/actions/workflows/ci.yml/badge.svg)](https://github.com/kvmem/kvdive/actions/workflows/ci.yml)
[![Release](https://img.shields.io/github/v/release/kvmem/kvdive?color=10b981)](https://github.com/kvmem/kvdive/releases)
[![License: MIT](https://img.shields.io/badge/License-MIT-38bdf8.svg)](LICENSE)
[![Platforms](https://img.shields.io/badge/OS-Windows%2010%2F11%20%7C%20Linux%20X11-6366f1)](#quick-start)
[![MCP](https://img.shields.io/badge/MCP-16%20Desktop%20Tools-a855f7)](#1-3-line-claude-code--codex-mcp-setup)

<h3>Control your Windows or Linux desktop by voice, chat, routines, or MCP —<br/>3.88× faster with KVMem, interruptible in 0 ms, and built to run locally or zero-GPU.</h3>

<p>
  <strong>English</strong> &nbsp;·&nbsp;
  <a href="README.zh-CN.md">简体中文</a> &nbsp;·&nbsp;
  <a href="https://kvmem.github.io/kvdive/">Interactive Showcase</a> &nbsp;·&nbsp;
  <a href="docs/performance-tuning.md">Performance Tuning</a> &nbsp;·&nbsp;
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

1. **`00:00` Live web lookup (Chrome)** — Jumps to `github.com/kvmem/kvdive/releases` and scrolls release notes (`3.1 s`).
2. **`00:04` Slide edit + `0 ms` mid-flight steer (LibreOffice Impress)** — Updates `3. Pending` → `3. Shipped`, pivots mid-sentence to keep cards 1–2 untouched, updates `Status: Ready for v0.2.1`, and saves (`10.6 s`).
3. **`00:16` Dispatch background report** — Sends 3 local CSV & notes files to the background slow brain to generate an offline SVG chart dashboard (`1.3 s` dispatch).
4. **`00:19` Parallel spreadsheet work on the same GPU (LibreOffice Calc)** — Edits an 8-department budget sheet (`=SUM` & QoQ `%`: `15,900`, `18,150`, `+14.2%`) while the slow brain yields in the background (`16.7 s`, `96%` KV reuse).
5. **`00:52` Open finished chart dashboard (Chrome)** — Opens the generated `Morning_Briefing.html` with KPI cards, overrun alerts, and SVG bar charts (`8.8 s`).
6. **`01:05` Visual safety gate (Excalidraw)** — Freezes before *Reset the canvas*, highlights the menu item in orange-red, and waits for a physical click on *Cancel* (`10.9 s`, zero data loss).

---

## Complex Computer Use + HUD 2.0 (20.1s, 1× Real-Time)

Three hard desktop interaction tasks back-to-back in **20.1 seconds at 1× real speed** — zero DOM crutches, live HUD 2.0 click-passthrough, mic meter, and KV-reuse badge:

<p align="center">
  <img src="docs/assets/demos/06_phase3_complex_hud2_1x.gif" alt="20.1-second 1x real-time Phase 3 complex Computer Use and HUD 2.0 showcase: HUD click-through S05, pure-canvas node wiring V05, and Kanban drag plus right-click context menu V06" width="100%" />
</p>

- **HUD 2.0 Click-Through (`S05`)** — Clicks pass straight through the top-right frosted-glass HUD (live mic level meter + live KV badge) to controls underneath without stealing focus.
- **Pure-Canvas Node Wiring (`V05`)** — Grounds coordinates, drags, and connects nodes cleanly on a pure pixel canvas.
- **Kanban Drag & Right-Click Context Menu (`V06`)** — Drags cards across columns and drives native right-click context menus in one continuous run.

---

## Why KV-Dive?

- **Fast enough for daily work** — Native OS capture (`DXGI` on Windows, `XDamage + MIT-SHM` on Linux) + [KVMem](https://github.com/kvmem/kvmem) prefix reuse cuts multi-step runs by **3.88×** (`96–99%` KV hit). Also runs zero-GPU with Anthropic (automatic `<=3` prompt cache breakpoints), OpenAI, DeepSeek, DashScope, OpenRouter, Ollama, vLLM, or `llama-server`.
- **Interrupt or steer in `0 ms`** — Redirect mid-flight while keeping completed work, or touch your physical mouse to take over instantly. Hard `SIGKILL` mid-drag still releases keys in `4.2 ms`.
- **HUD 2.0 & resilient voice pipeline** — Click-passthrough HUD with live mic meter & KV badge, adaptive pause VAD, context-grounded ASR repair, chatter guard, and pluggable ASR backends (`sensevoice`, `openai-audio`, `omni-chat`).
- **Declarative routines, undo & audit trail** — Run repeatable parameterized workflows (`kv-dive routine`), roll back pre-edit workspace snapshots (`kv-dive undo`), and inspect sanitized JSONL logs (`kv-dive audit`).
- **Two brains on one GPU + hard safety boundaries** — Offload multi-file analysis to a pluggable background CLI worker (Claude Code, Codex, OpenCode, generic) via a foreground-yielding proxy; destructive clicks require physical confirmation (`DIVE_CONFIRM_GATE=1`).

---

## Quick Start

No local GPU or voice pack required to start — pick a cloud API or local server and run on **Windows 10/11 (x64)** or **Linux X11 (x64)**.

### 1. 3-Line Claude Code / Codex MCP Setup

```bash
kv-dive init --preset anthropic --yes                  # 9 presets: anthropic, openai, dashscope, deepseek, openrouter, ollama, llama-server, minicpm-o, kvmem
kv-dive mcp-config --client claude-code --install      # also: codex | cursor | windsurf (saves .bak backup; preview via --dry-run)
kv-dive doctor
```

<details>
<summary>Manual MCP JSON snippet, all 16 exposed desktop tools &amp; wire protocols</summary>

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

- **High-level**: `desktop_do` · **Perception**: `list_windows`, `inspect_window`, `act_control`, `screenshot`, `overlay_annotate`
- **Input & windows**: `click_point`, `drag_point`, `send_keys`, `paste_text`, `scroll`, `window_action`, `launch_app`
- **Session & safety**: `session_status`, `session_stop`, `session_resume`
- **API modes (`DIVE_API_MODE`)**: `openai_compatible` (KVMem / `llama-server` / vLLM / Ollama / DeepSeek / DashScope / OpenRouter), `openai_responses` (OpenAI), `anthropic_messages` (Claude with auto `<=3` cache breakpoints).

</details>

### 2. Install & Run on Windows or Linux

**Windows 10 / 11 (x64)** — install via WinGet, Scoop, or the release zip from [GitHub Releases](https://github.com/kvmem/kvdive/releases):

```powershell
winget install --id KVMem.KVDive -e                                                             # or: scoop install https://raw.githubusercontent.com/kvmem/kvdive/main/packaging/scoop/kv-dive.json
# Or unpack the release zip: powershell -NoProfile -ExecutionPolicy Bypass -File scripts\setup-win.ps1 -Preset openai
kv-dive init --preset openai --yes && kv-dive doctor && kv-dive --mic
```

**Linux (X11 x64)** — install `.deb`, portable `AppImage`, release tarball, or `cargo build --release` (zero C `-dev` headers):

```bash
sudo apt install ./kv-dive_<ver>_amd64.deb              # or: chmod +x KV-Dive-<ver>-x86_64.AppImage
kv-dive init --preset openai --yes && kv-dive doctor
kv-dive --mic                                           # or: kv-dive --chat for non-blocking terminal chat
```

### 3. Declarative Routines, File Rollback & Audit

```bash
kv-dive routine list && kv-dive routine run morning-briefing   # built-in & custom parameterized workflows
kv-dive undo --list && kv-dive undo --dry-run                  # safe pre-edit workspace snapshot rollback
kv-dive audit --tail 20                                        # sanitized JSONL action audit trail
```

| Shortcut | Action |
|---|---|
| `Alt+Space` | Open or hide the Spotlight command bar |
| Hold `Right Ctrl` / Tap `Alt+V` | Global Push-to-Talk / toggle hands-free voice session (with AEC) |
| `Alt+Shift+S` | Emergency stop (`< 1 ms` cancel) — or move/click your mouse to take over |

---

## Why It Feels Fast: `3.88×` Side-by-Side & Cross-Platform Benchmarks

Same RTX 4090, same `Qwen4-35B-A3B`, same 8-department spreadsheet. Right (`KV-Dive + KVMem`, `97%` KV hit) finishes verified in **`14.5 s`** vs **`56.1 s`** stateless (`0%` hit):

<p align="center">
  <img src="docs/assets/demos/04_split_kvmem_speedup_1x.gif" alt="1x real-time side-by-side comparison: Stateless 56.1s vs KV-Dive + KVMem 14.5s (3.88x faster)" width="100%" />
</p>

### Cross-Platform Benchmark Snapshot (`kverr=0`, `orphans=0`)

| Platform & Tier | Model / Setup | Verified Result |
|---|---|---|
| **Linux · RTX 4070 Ti SUPER 16 GB** | `Qwen4-35B-A3B` · KVMem | Clean **`28/28` (`100%`)** · Dirty colloquial **`38/39` (`97.4%`)** |
| **Linux · RTX 4090 24 GB (Phase 3 Complex)** | `Qwen4-35B-A3B` · KVMem | **`15/18`** (`web 4/4` in `50.4 s` / `1.05 s/step`, `complex 5/6`, `visual 3/4`, `safety 3/4`) |
| **Windows 11 · RTX 5060 8 GB** | `Qwen4-35B-A3B` · `--concurrency 1` | **`25/29` (`86.2%`)** (`safety+windows 8/8`, `research 9/9`, `94–96%` KV reuse) |
| **1× Split Financial Sheet (RTX 4090)** | KVMem vs stateless cold prefill | **`14.5 s`** (`97%` KV hit) vs `56.1 s` (`0%` hit) — **`3.88×` faster** |
| **Native OS Capture & Fault Safety** | Win11 3.2K `DXGI` · Linux `SIGKILL` | **`33.0 ms`** capture (`0 MiB` dGPU vs `84.1 ms` GDI) · **`< 1 ms`** stop · **`4.2 ms`** key reaper |

See **[docs/performance-tuning.md](docs/performance-tuning.md)** for full 0 GB / 8 GB / 16 GB / 24 GB recipes, Issue #17 tiered routing A/B data (`LOW=0/HIGH=384` `-14.7%` faster), and upstream `kvmem/kvmem` synergy flags (`#595`–`#601`).

**Current limits (upfront):** Native **macOS** support is explicitly deferred and tracked in [Issue #41](https://github.com/kvmem/kvdive/issues/41); Linux currently targets **X11** (Wayland pending); 80+ step pure-pixel games remain model-limited (`2/5`). Reproducible suites live in [benchmarks/README.md](benchmarks/README.md).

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
  User["Voice / Spotlight / Routines / MCP"] --> Core["kv-core (Rust)<br/>Planner · Tiered Routing · Safety Gate · Rollback Audit · 16 MCP Tools"]
  Core --> OS["Native OS Backends<br/>Win11 (DXGI · UIA · WebView2) · Linux (XDamage · AT-SPI2 · WebKit2)"]
  Core --> LLM["Any Multimodal LLM<br/>Local KVMem (Full-Duplex) · llama-server · vLLM · Cloud APIs"]
```

<details>
<summary><strong>Common environment variables &amp; voice / tiered-routing knobs</strong></summary>

Full reference in [docs/en/configuration.md](docs/en/configuration.md), [docs/performance-tuning.md](docs/performance-tuning.md), and [KV-Dive.settings.example.json](KV-Dive.settings.example.json).

| Variable | Default | Purpose |
|---|---|---|
| `KVMEM_URL` / `KVMEM_MODEL` | `http://127.0.0.1:18200` / `qwen4-35b-a3b` | Model endpoint and model ID |
| `DIVE_API_MODE` / `KVMEM_API_KEY` | `openai_compatible` / _(unset)_ | Protocol (`openai_compatible` \| `openai_responses` \| `anthropic_messages`) and key |
| `DIVE_CONFIRM_GATE` | `0` | Set to `1` for physical-click confirmation before destructive actions |
| `DIVE_TIERED_THINKING` / `DIVE_FAST_MODEL` | `0` / _(unset)_ | Opt-in adaptive thinking budgets (`LOW`/`HIGH`) or dual-endpoint fast routing (#17) |
| `DIVE_VAD_SILENCE_MS` / `DIVE_ASR_REPAIR` | `750` / `1` | Adaptive VAD silence threshold and context-grounded ASR repair |
| `DIVE_ASR_BACKEND` | `sensevoice` | Pluggable ASR (`sensevoice` local, `openai-audio` Whisper/Groq, `omni-chat`) |
| `KVDIVE_WORKER_CMD` / `DIVE_ASYNC_WORKER` | _(unset)_ / `1` | Background slow-brain CLI worker with foreground yielding |

</details>

---

## Docs, Roadmap & License

- **Guides**: [Interactive Showcase](https://kvmem.github.io/kvdive/) · [Performance Tuning](docs/performance-tuning.md) · [Deployment Guide](docs/deployment.md) · [Configuration](docs/en/configuration.md) · [Architecture](docs/architecture.md) · [KVMem Protocol](docs/protocol/kvmem-duplex.md) · [Benchmarks](benchmarks/README.md) · [Security](SECURITY.md)
- **Community & Roadmap**: [Discussions](https://github.com/kvmem/kvdive/discussions) · [v0.3.0 Tracking Issue #42](https://github.com/kvmem/kvdive/issues/42) · [macOS Deferred Tracker #41](https://github.com/kvmem/kvdive/issues/41) · [Changelog](CHANGELOG.md) · [Contributing](CONTRIBUTING.md) · [Code of Conduct](CODE_OF_CONDUCT.md)
- **License**: [MIT](LICENSE) (see [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md) for optional local voice models and upstream crates).
