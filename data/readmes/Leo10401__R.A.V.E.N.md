<p align="center">
  <img src="assets/raven_animated_logo.svg" alt="R.A.V.E.N Logo" width="160" />
</p>

<h1 align="center">R.A.V.E.N</h1>

<p align="center">
  <strong>Rust Agent for Voice Execution &amp; Navigation</strong><br />
  A local-first, BYOK Windows voice co-pilot &amp; desktop agent with a GPU-accelerated floating Chat HUD, auto-launched Live SVG schematics, and contextual action safety.
</p>

<p align="center">
  <a href="https://github.com/Leo10401/R.A.V.E.N/actions/workflows/ci.yml"><img src="https://github.com/Leo10401/R.A.V.E.N/actions/workflows/ci.yml/badge.svg" alt="CI" /></a>
  <img src="https://img.shields.io/badge/Rust-2021-orange?logo=rust" alt="Rust" />
  <img src="https://img.shields.io/badge/Platform-Windows%2010%2F11-0078D6?logo=windows" alt="Windows" />
  <img src="https://img.shields.io/badge/GPU-0--GPU%20Free%20%7C%20Pro%20GPU-34D399" alt="0-GPU Free or Pro GPU" />
  <img src="https://img.shields.io/badge/License-MIT-E0A82E" alt="MIT License" />
</p>

---

## Highlights

- **Floating Dynamic-Island Chat & Voice HUD** — A sleek, draggable, capture-hidden (`WDA_EXCLUDEFROMCAPTURE`) floating pill that smoothly expands on hover into an interactive chat console with live mic controls, scrollable conversation history, and compact CPU/RAM telemetry.
- **Auto-Launched Live SVG Canvas** — Whenever you ask R.A.V.E.N to explain an architecture, workflow, sequence, timeline, layer stack, or comparison, it automatically opens (or hot-swaps over Server-Sent Events) a chromeless `diagram-design` Live SVG window with orthogonal connectors and animated step-by-step reveals.
- **Zero-GPU Free & Pro GPU BYOK Routing** — Bring your own keys (stored locally with Windows DPAPI encryption) or use zero-key local/CLI models:
  - **Live Voice:** Gemini Live, Groq Whisper, local CPU Whisper AVX2, optional local Neural English (`sherpa-onnx` Zipformer + GTCRN + CAMPPlus), or PersonaPlex (`wss://`).
  - **Normal LLMs & Vision:** Google Gemini, Groq, OpenAI, Anthropic Claude, OpenRouter, local Ollama, Antigravity CLI (`agy`), and OpenCode CLI — all sharing one persistent local SQLite conversation memory across model switches.
- **Echo-Aware Voice Barge-In** — Adaptive speaker-echo tracking with voiced zero-crossing and impulse-click rejection lets you speak over local TTS playback to interrupt (~200 ms onset), with a one-click **Voice barge-in** toggle and `Esc` mute fallback.
- **Multi-Signal Contextual Action Safety** — Replaces fragile English-only label checks with intent + `AutomationId`/`ClassName` + English & localized destructive/financial/send/permission detection + full control bounding boxes (`w × h` + `18 px` halo) + 30-second target-bound approvals (`approve action` / `deny action`) that re-snapshot before clicking and never replay after interruption.
- **Sub-15 ms Persistent Warm UIA Worker & Multi-Monitor Support** — Warm Windows UI Automation inspection (`11.0 ms` p50 vs. `1,073.8 ms` cold per-call PowerShell), virtual-desktop coordinate bounds (supporting secondary & negative-origin displays), fresh pre-click target revalidation, and `<15 ms` physical mouse takeover kill-switch.

---

## Desktop Installation (Windows 10 / 11)

### Prerequisites

1. **Rust toolchain (`stable-x86_64-pc-windows-gnu` or `msvc`)** — Install via [rustup.rs](https://rustup.rs/).
   - If using the default `stable-x86_64-pc-windows-gnu` toolchain specified in `rust-toolchain.toml`, also ensure MinGW-w64 (`gcc` / `windres`) is installed (e.g. `winget install BrechtSanders.WinLibs.POSIX.UCRT`).
2. **Git** — Required by Cargo to fetch the GPU UI crate (`rune`).
3. **Node.js 18+ (Optional)** — Only needed if you enable **Neural English** streaming local speech recognition or run the `browser-bridge` / `neural` tests.

### Option 1: One-Command Desktop Install (Recommended)

Clone the repository and run the desktop installer script in Windows PowerShell. It compiles the optimized release binary (with the embedded multi-resolution R.A.V.E.N icon) and copies `R.A.V.E.N.exe` straight to your Windows Desktop:

```powershell
git clone https://github.com/Leo10401/R.A.V.E.N.git
cd R.A.V.E.N
powershell -ExecutionPolicy Bypass -File .\scripts\install-desktop.ps1
```

Double-click **`R.A.V.E.N.exe`** on your Desktop to launch!

### Option 2: Manual Build from Source

```powershell
git clone https://github.com/Leo10401/R.A.V.E.N.git
cd R.A.V.E.N
cargo build --release -p voice-os-app
Copy-Item .\target\release\voice-os-app.exe "$env:USERPROFILE\Desktop\R.A.V.E.N.exe"
```

### Option 3: Enable Local Neural English Voice (Optional, 0-GPU)

To use offline streaming Zipformer ASR + GTCRN noise suppression + CAMPPlus speaker filtering:

```powershell
powershell -ExecutionPolicy Bypass -File .\scripts\setup-neural.ps1
```

This installs `sherpa-onnx-node` inside `neural/` and downloads the three open-source ONNX models (~140 MB total).

### Option 4: Browser VO-Badge Extension (Optional)

For deterministic button/link clicking in Chromium or Brave:
1. Open `chrome://extensions` (or `brave://extensions`) and enable **Developer mode**.
2. Click **Load unpacked** and select the `browser-bridge/` folder.
3. Click the R.A.V.E.N extension icon on any page to overlay temporary `VO1..VOn` accessible names, then say or type `click VO1`.

---

## First-Run Configuration

1. Launch **`R.A.V.E.N.exe`**.
2. Open **Normal LLM APIs** in the left sidebar and enter at least one BYOK API key (e.g., **Google Gemini** or **Groq** free tier), or use signed-in **Antigravity CLI (`agy`)**, **OpenCode CLI**, or local **Ollama**. Click **Save & verify API keys** — R.A.V.E.N verifies each key live and populates the role dropdowns (`Visualizer`, `Planner`, `Executor`, `Assessor`, `Screen`).
3. *(Optional)* Open **Live voice keys** to configure Gemini Live, Groq Whisper, or a PersonaPlex `wss://` endpoint.
4. Return to **Overview** and choose your Autonomy mode:
   - **Explain only** — Voice/chat answers + Live SVG Canvas explanations; zero desktop clicks.
   - **Guide me** — Screen-aware guidance without autonomous input.
   - **Do & explain** — Safety-gated desktop execution with pre-click fresh UIA checks and 30-second approvals for risky actions.

All user configuration, DPAPI-encrypted API keys, and shared SQLite memory are stored locally in `%APPDATA%\voice-os\` and are never committed to the repository.

---

## Workspace Architecture

| Crate / Folder | Purpose |
| :--- | :--- |
| `crates/app` | Native GPU Rune desktop control deck, animated floating Chat HUD, persistent warm UIA worker (`uia_worker.ps1`), contextual safety evaluator, Live SVG SSE server, and NOCA orchestrator |
| `crates/core` | `AppConfig`, role routing, execution modes, SQLite cross-model memory + macro cache, and file undo backups |
| `crates/controllers` | Win32 multi-monitor `ScreenRect`, `MonitorTransform`, mouse/keyboard input, `WDA_EXCLUDEFROMCAPTURE` overlay shield, and RAM pixel redaction |
| `crates/diagram` | `cathrynlavery/diagram-design` editorial HTML + orthogonal SVG renderer with animated step-by-step playback |
| `crates/firewall` | `SafetyFirewall` enforcing autonomy gates, screen-hash freshness, and untrusted-screen prompt-injection blocks |
| `crates/providers` | DPAPI `KeyVault` + multi-provider adapters (Gemini, Groq, OpenAI, Anthropic, OpenRouter, Ollama, Antigravity, OpenCode) |
| `crates/voice` | `cpal` live mic capture, adaptive `SilenceGateVad`, echo-aware `BargeInDetector`, local Whisper AVX2, Gemini Live, PersonaPlex, and interruptible TTS |
| `crates/optimizer` | Real-time CPU/RAM telemetry and process diagnostics |
| `neural/` | Optional Node.js + `sherpa-onnx` local streaming ASR, GTCRN denoiser, and CAMPPlus speaker verification worker |
| `browser-bridge/` | Optional Chromium/Brave extension for temporary `VO` accessible control badges |

---

## Verification & Benchmarks

Run the automated test suites from the repository root:

```powershell
cargo test --workspace
node --test browser-bridge/mark.test.cjs
Push-Location neural; node protocol.test.cjs; Pop-Location
```

Run the opt-in isolated desktop evaluation benchmark (keeps your saved `config.toml` untouched and fails on any wrong action):

```powershell
cargo test -p voice-os-app desktop_benchmark -- --ignored --nocapture
```

Measured on Windows 11 x64 (`1920×1080`, AMD Ryzen 7 4800H):

| Metric | Baseline (per-call PowerShell) | Warm UIA Worker | Result |
| :--- | ---: | ---: | :--- |
| Warm UIA `p50` latency | `1,073.8 ms` | **`11.0 ms`** | **97.6× faster** |
| Warm UIA `p95` latency | `1,131.7 ms` | **`28.3 ms`** | **40.0× faster** |
| End-to-end verified action step `p50` / `p95` | `> 2,100 ms` | **`84.5 ms` / `147.8 ms`** | Sub-150 ms verified loop |
| `desktop_benchmark` (10 scenarios) | `3/3` nav only | **`10/10` pass, `0` wrong, `4` blocked** | Full safety + recovery |

See [ENGINE.md](ENGINE.md) for detailed architecture notes, voice mode setup, and manual hardware verification guidelines.

---

## Security & Privacy

- **Capture-hidden HUD:** Applies Win32 `WDA_EXCLUDEFROMCAPTURE` to the floating overlay so screenshots sent to vision models never see R.A.V.E.N's own UI.
- **In-RAM Redaction:** Automatically blacks out configured sensitive windows (e.g. password managers) in BGRA RAM before JPEG encoding.
- **Local Key Encryption:** API keys are encrypted per-user with Windows DPAPI (`vault.dpapi`) in `%APPDATA%\voice-os`.
- **Instant Takeover & Kill-Switch:** Press `Esc` or physically move your mouse (`> 36 px`) to halt autonomous loops immediately.

See [SECURITY.md](SECURITY.md) for security reporting guidelines.

---

## Roadmap & Help Wanted

R.A.V.E.N is actively looking for Rust, Windows Win32/UIA, audio DSP, and AI agent contributors!

- Browse **[Good First Issues](https://github.com/Leo10401/R.A.V.E.N/issues?q=is%3Aissue+is%3Aopen+label%3A%22good+first+issue%22)** for quick, self-contained PRs.
- Browse **[Help Wanted](https://github.com/Leo10401/R.A.V.E.N/issues?q=is%3Aissue+is%3Aopen+label%3A%22help+wanted%22)** for deeper engineering projects (native Win32 `IUIAutomation` COM bindings, WebRTC/SpeexDSP Acoustic Echo Cancellation, mixed-DPI multi-monitor capture).

## Contributing & License

Contributions are welcome! Please read [CONTRIBUTING.md](CONTRIBUTING.md) and our [Code of Conduct](CODE_OF_CONDUCT.md) before opening a pull request.

Licensed under the [MIT License](LICENSE).
