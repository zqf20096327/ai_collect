<p align="center">
  <img src="assets/banner.svg" alt="Omarchy AI Sentinel — Local AI supervisor & VRAM telemetry" width="100%" />
</p>

<p align="center">
  <a href="https://omarchy.org"><img src="https://img.shields.io/badge/Omarchy-Plugin%20v1-8b5cf6?style=flat-square&logo=archlinux&logoColor=white" alt="Omarchy Plugin v1" /></a>
  <a href="CHANGELOG.md"><img src="https://img.shields.io/badge/Version-1.5.1-38bdf8?style=flat-square" alt="Version 1.5.1" /></a>
  <a href="https://github.com/777Business/Omarchy-AI-Sentinel/actions/workflows/tests.yml"><img src="https://img.shields.io/github/actions/workflow/status/777Business/Omarchy-AI-Sentinel/tests.yml?branch=main&style=flat-square&label=Tests" alt="Tests" /></a>
  <img src="https://img.shields.io/badge/GPU-NVIDIA%20CUDA%20%26%20AMD%20ROCm-10b981?style=flat-square&logo=nvidia&logoColor=white" alt="NVIDIA & AMD ROCm" />
  <img src="https://img.shields.io/badge/Platform-Linux%20%2F%20Wayland-475569?style=flat-square&logo=linux&logoColor=white" alt="Linux / Wayland" />
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-0ea5e9?style=flat-square" alt="MIT License" /></a>
</p>

<p align="center">
  <a href="#preview">Preview</a> ·
  <a href="#features">Features</a> ·
  <a href="#supported-backends">Backends</a> ·
  <a href="#installation">Install</a> ·
  <a href="#ipc--keybindings">IPC &amp; Keys</a> ·
  <a href="#configuration">Config</a> ·
  <a href="#architecture">Architecture</a> ·
  <a href="#safety--security">Safety</a> ·
  <a href="#testing">Testing</a>
</p>

---

**AI Sentinel** lives inside your **Omarchy Linux** status bar so local LLM servers never silently hog your GPU memory.

Running **llama.cpp**, **Ollama**, **vLLM**, **Strata**, or **DeepSeek Harness** in the background often leaves 6–16+ GB of VRAM pinned—causing power draw, lag, or instant **CUDA OOM** crashes when you launch a game, video editor, or another model. AI Sentinel lets you **see every loaded model**, check **real-time VRAM & RAM pressure**, and **liberate your GPU in one click**.

---

## Preview

<table>
  <tr>
    <td width="46%" align="center" valign="top">
      <img src="assets/preview.png" alt="Omarchy AI Sentinel panel preview" width="380" />
      <br />
      <sub><em>AI Sentinel v1.4+ panel screenshot (native Omarchy theme)</em></sub>
    </td>
    <td width="54%" valign="top">
      <h3>What you see at a glance</h3>
      <ul>
        <li><strong>Live status banner</strong> — separates server readiness from GPU/RAM pressure (<code>READY</code>, <code>STARTING</code>, <code>DEGRADED</code>, or <code>HIGH MEMORY PRESSURE</code>).</li>
        <li><strong>3-tier GPU VRAM bar</strong> — breaks down <em>AI models</em> vs <em>desktop/system</em> vs <em>free headroom</em>, with compute %, temperature (°C), and power draw (W).</li>
        <li><strong>3-tier System RAM bar</strong> — tracks anonymous resident memory (<code>RssAnon</code>) so mmapped model weights don't inflate reported pressure.</li>
        <li><strong>Model Fit Advisor</strong> — instantly tells you what quantization fits into free VRAM (e.g. <code>~14B (Q4) / ~8B (Q8)</code>).</li>
        <li><strong>Active server cards</strong> — model name, PID, uptime, port, VRAM, RAM, CPU %, systemd scope, health badge, 1-click API URL copy, and <code>STOP</code> / <code>UNLOAD</code>.</li>
        <li><strong>Quick Start grid</strong> — launch built-in or custom presets with live active indicators, VRAM budget warnings, and inline editing.</li>
      </ul>
      <blockquote>
        <strong>Tip:</strong> All colors, corner radii, and spacing adapt live to your active Omarchy theme and language (<code>en</code>, <code>pt-BR</code>).
      </blockquote>
    </td>
  </tr>
</table>

---

## Features

<table>
  <tr>
    <td width="50%" valign="top">
      <h4>🔍 Zero-Config Auto-Discovery</h4>
      <ul>
        <li>Parallelized <strong>8-worker async sampler</strong> combining GPU queries, <code>/proc</code>, <code>ss -tlpn</code>, systemd unit checks, and HTTP health probes.</li>
        <li>Extracts friendly model names from Ollama <code>/api/ps</code>, llama-router <code>/health</code>, OpenAI <code>/v1/models</code>, and CLI flags (<code>-m</code>, <code>--model</code>, <code>--hf-repo</code>, <code>vllm serve</code>, <code>.strata</code>).</li>
        <li>Detects <strong>systemd-wrapped servers</strong> (e.g. <code>llama-server.service</code> launching a Python router) and collapses deeply nested child worker trees into one clean card.</li>
        <li>Universal GPU compute fallback catches custom PyTorch/JAX/CUDA/ROCm processes while filtering out desktop apps and inspection tools.</li>
      </ul>
    </td>
    <td width="50%" valign="top">
      <h4>📊 Real-Time VRAM, RAM &amp; Compute</h4>
      <ul>
        <li><strong>NVIDIA CUDA</strong> (multi-GPU aggregation via <code>nvidia-smi</code>) and automatic <strong>AMD ROCm</strong> fallback via Linux DRM/KFD sysfs.</li>
        <li>Segmented <strong>GPU VRAM</strong> &amp; <strong>System RAM</strong> bars with smooth <code>OutCubic</code> animations respecting Omarchy's motion toggle.</li>
        <li>Proactive pressure alerts (<strong>85% VRAM</strong> / <strong>90% RAM</strong>) illuminate the bar status dot and panel banner before OOM kills hit.</li>
        <li>Compact JSON stdout with lazy <code>RssAnon</code> reads keeps background polling fast and lightweight (~110 ms/poll).</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h4>🛑 Safe Lifecycle &amp; Panic Release</h4>
      <ul>
        <li><strong>Zero-root Ollama</strong> integration unloads specific models cleanly via <code>keep_alive: 0</code> without requiring <code>sudo</code>.</li>
        <li><strong>Systemd-aware stops</strong> target the matching user or system unit so services don't auto-respawn behind your back.</li>
        <li>Graceful <code>SIGTERM</code> before <code>SIGKILL</code> fallback, with permission errors surfaced clearly instead of silently swallowed.</li>
        <li>One-click <strong>Release All VRAM &amp; Stop AI Servers</strong> clears active engines and restores desktop baseline headroom.</li>
      </ul>
    </td>
    <td width="50%" valign="top">
      <h4>📌 Presets, Diagnostics &amp; Shell UX</h4>
      <ul>
        <li>Built-in Quick Start grid for <strong>Llama Server</strong>, <strong>Qwen4 Server</strong>, <strong>DeepSeek</strong>, <strong>Ollama</strong>, <strong>Strata</strong>, <strong>VoiceStudio</strong>, and <strong>vLLM</strong>.</li>
        <li>Inline <strong>+ Add Preset</strong> builder with optional <strong>GPU budget (MiB)</strong> and <strong>context size</strong>; warns before launching over free VRAM.</li>
        <li>One-click <strong>Copy endpoint URL</strong> (with <code>✓ Copied</code> feedback) and <strong>Copy sanitized diagnostics</strong> (no command lines or model paths).</li>
        <li>Full keyboard navigation (<code>R</code> refresh, <code>Esc</code> close, <code>Tab</code> between form fields &amp; neighboring panels) and bounded activity log.</li>
      </ul>
    </td>
  </tr>
</table>

---

## Supported Backends

| Engine / Framework | Detection | Model Introspection | Lifecycle Control |
| :--- | :--- | :--- | :--- |
| **llama-server / llama.cpp** | Binary, process, or systemd unit | CLI flags &amp; `/v1/models` | Systemd / PID |
| **llama-router** | Port `11435` &amp; `/health` API | Active / dynamic loaded state | `/unload` + systemd |
| **Ollama** | `/api/ps` &amp; daemon detection | Tag, parameter size &amp; quant | `keep_alive: 0` / systemd |
| **vLLM** | Module / `vllm serve` CLI | Hugging Face repo ID / path | Process tree |
| **Strata Engine** | Native &amp; nested launcher rollup | `.strata` weight name | Process tree |
| **DeepSeek Harness (dsh)** | Boundary-matched binary + `/` auth | Readiness on token-protected `/` | Process / local wrapper |
| **KoboldCPP / TabbyAPI / LocalAI** | Binary pattern | Weight filename / API | Process tree |
| **TGI / Aphrodite / LM Studio** | Process signature | Repository ID / session | Process tree |
| **Generic PyTorch / CUDA / ROCm** | GPU compute memory heuristic | Command-line / API probe | Safe PID stop |

---

## Installation

### Recommended: Omarchy Plugin CLI

```bash
omarchy plugin add https://github.com/777Business/Omarchy-AI-Sentinel.git --enable --section right
```

### Manual Clone

```bash
cd ~/.config/omarchy/plugins
git clone https://github.com/777Business/Omarchy-AI-Sentinel.git
omarchy plugin enable omarchy-ai-sentinel --section right
omarchy restart shell
```

### Updating & Removal

```bash
# Update
cd ~/.config/omarchy/plugins/Omarchy-AI-Sentinel && git pull
omarchy-shell shell reloadPlugins

# Disable temporarily
omarchy plugin disable omarchy-ai-sentinel

# Remove permanently
omarchy plugin remove omarchy-ai-sentinel --yes
```

---

## IPC & Keybindings

AI Sentinel registers native `ShellIpc` targets (`toggle`, `open`, `close`, `show`, `hide`, `refresh`).

Add a shortcut to `~/.config/hypr/hyprland.conf`:

```ini
# Toggle AI Sentinel panel
bind = $mainMod, A, exec, quickshell ipc -p ~/.local/share/omarchy-quattro/shell/shell.qml call omarchy-ai-sentinel toggle
```

Or invoke directly from a terminal/script:

```bash
quickshell ipc -p ~/.local/share/omarchy-quattro/shell/shell.qml call omarchy-ai-sentinel toggle
quickshell ipc -p ~/.local/share/omarchy-quattro/shell/shell.qml call omarchy-ai-sentinel open
quickshell ipc -p ~/.local/share/omarchy-quattro/shell/shell.qml call omarchy-ai-sentinel close
quickshell ipc -p ~/.local/share/omarchy-quattro/shell/shell.qml call omarchy-ai-sentinel refresh
```

---

## Configuration

### Bar Widget Setting

In `~/.config/omarchy/shell.json` under your `bar` entry for `omarchy-ai-sentinel`:

- `"showVramInBar": true` — displays live AI VRAM usage (or GPU used VRAM when idle) beside the bar icon.

### Custom Launch Presets

Managed from the in-panel **+ Add Preset** form or stored at `~/.config/omarchy-ai-sentinel/custom_presets.json`:

```json
{
  "presets": [
    {
      "id": "qwen-local",
      "name": "Qwen 9B",
      "pattern": "llama-server",
      "cmd": "~/.local/bin/llama-server.sh",
      "gpu_budget_mib": 8192,
      "context_size": 8192
    }
  ]
}
```

### Environment Variables

| Variable | Purpose | Default |
| :--- | :--- | :--- |
| `OLLAMA_HOST` | Ollama API base URL | `http://127.0.0.1:11434` |
| `LLAMA_ROUTER_PORT` | Dynamic llama-router health/unload port (1–65535) | `11435` |
| `STRATA_PRESET_PATH` | Optional Strata preset used by `scripts/dsh-local-strata` | `~/.config/strata/launch-presets/<preset>.json` |
| `STRATA_API_KEY_ENV` | Optional env var name exported by `scripts/dsh-local-strata` | Default Strata local key env var |

---

## Architecture

<p align="center">
  <img src="assets/architecture.svg" alt="AI Sentinel Architecture and Dataflow" width="100%" />
</p>

### Repository Layout

```text
Omarchy-AI-Sentinel/
├── BarWidget.qml                # Bar icon, pressure dot, tooltip sanitizer, poll timer & IPC
├── Panel.qml                    # Flyout panel with SegmentedMeter, server cards & preset builder
├── manifest.json                # Omarchy Plugin Schema v1 manifest
├── assets/
│   ├── logo.svg / logo.png      # Brand emblem (256px vector & 512px PNG)
│   ├── banner.svg               # README hero banner
│   ├── architecture.svg         # System architecture diagram
│   ├── social-preview.svg/.png  # 1280×640 GitHub OpenGraph preview
│   └── preview.png              # Application UI screenshot
├── i18n/
│   ├── en.json                  # English localization catalog
│   └── pt-BR.json               # Brazilian Portuguese localization catalog
├── scripts/
│   ├── sentinel_state.py        # Shared config, systemd allowlist, formatters & atomic event store
│   ├── ai-sampler.py            # Async 8-worker telemetry & process scanner (--pretty optional)
│   ├── ai-ctl.py                # Safe action dispatcher & in-process diagnostics builder
│   └── dsh-local-strata         # Optional Strata API key wrapper for DeepSeek Harness
├── tests/
│   └── test_ai_sentinel.py      # 45 stdlib unit & QML safety regression tests
├── .github/workflows/tests.yml  # GitHub Actions CI matrix (Python 3.12–3.14 + gitleaks)
├── .gitleaksignore              # Narrow allowlist for historical test-fixture false positive
├── CHANGELOG.md                 # Release history
├── CONTRIBUTING.md              # Contributor & backend integration guide
├── SECURITY.md                  # Security policy & threat boundaries
└── LICENSE                      # MIT License
```

---

## Safety & Security

Because AI Sentinel can start and stop background processes, it enforces strict guardrails by default:

- **No `shell=True` / no `os.killpg()`** — commands are tokenized with `shlex.split` and signals target only verified PIDs and their direct children.
- **Protected system process list** — refuses to signal compositors, shells, browsers, editors, portals, audio daemons, init, itself, or processes owned by another UID.
- **Allowlisted systemd units** — only stops recognized AI unit prefixes and blocks desktop/session unit keywords.
- **Plain-text QML rendering** — every plugin-owned `Text` element explicitly sets `textFormat: Text.PlainText`, and dynamic bar tooltips pass through `neutralizeMarkup()`.
- **Secret redaction** — API keys, bearer tokens, HF tokens, and URL credentials are masked before display, in stored event logs, and in diagnostics exports (which also omit command lines and redact local home paths).
- **Private atomic state** — history (`events.json`, capped at 100 entries), health transitions, and custom presets are serialized with `fcntl.flock` and written atomically with `0600` permissions.

See [SECURITY.md](SECURITY.md) for the full threat model and vulnerability reporting instructions.

---

## Testing

Run the full suite (standard library only, completely isolated from `~/.config/omarchy-ai-sentinel`):

```bash
python3 -m unittest discover -s tests -v
```

Validate the Omarchy plugin manifest and inspect a pretty-printed telemetry snapshot:

```bash
omarchy plugin validate .
python3 scripts/ai-sampler.py --pretty
```

---

## Contributing & License

Contributions, bug reports, and new backend detectors are welcome — see [CONTRIBUTING.md](CONTRIBUTING.md) and [CHANGELOG.md](CHANGELOG.md).

Distributed under the **MIT License**. See [LICENSE](LICENSE) for details.  
<p align="center"><sub>Built with ❤️ for the <strong>Omarchy Linux</strong> ecosystem</sub></p>
