<p align="center">
  <img src="Sources/HercaiApp/Resources/hercai-wordmark.png" alt="Hercai" height="48" />
</p>

<h3 align="center">Open-source, native macOS voice &amp; desktop AI assistant</h3>

<p align="center">
  <a href="https://github.com/Bes-js/Hercai/releases"><img src="https://img.shields.io/github/v/release/Bes-js/Hercai?include_prereleases&amp;label=Release&amp;color=e62e2d" alt="GitHub Release" /></a>
  <a href="https://github.com/Bes-js/Hercai/stargazers"><img src="https://img.shields.io/github/stars/Bes-js/Hercai?style=flat&amp;color=gold" alt="GitHub Stars" /></a>
  <a href="https://github.com/Bes-js/Hercai/issues"><img src="https://img.shields.io/github/issues/Bes-js/Hercai?color=blue" alt="Open Issues" /></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-GPL--3.0-red.svg" alt="License: GPL-3.0" /></a>
  <br />
  <img src="https://img.shields.io/badge/macOS-15%2B-black?logo=apple" alt="macOS 15+" />
  <img src="https://img.shields.io/badge/Swift-6.0-orange?logo=swift&amp;logoColor=white" alt="Swift 6.0" />
  <img src="https://img.shields.io/badge/Apple%20Silicon-arm64-blueviolet" alt="Apple Silicon" />
  <img src="https://img.shields.io/badge/Languages-22%20Supported-brightgreen" alt="22 Languages" />
  <a href="CONTRIBUTING.md"><img src="https://img.shields.io/badge/PRs-welcome-brightgreen.svg" alt="PRs Welcome" /></a>
</p>

<p align="center">
  Built in pure <strong>Swift 6 + SwiftUI + AppKit</strong> for macOS — featuring a fused AMOLED Dynamic Island, sculpted desktop companion with real-time 1:1 voice lip-sync, independent multi-monitor AI cursor, hybrid zero-image desktop perception, 12 isolated AI providers, and 22-language UI/STT/TTS support.
</p>

<p align="center">
  <img src="docs/screenshots/hero-desktop.png" alt="Hercai — Fused AMOLED Dynamic Island, Tray Menu, Set-of-Mark AI Cursor, and 1:1 Lip-Sync Mascot" width="900" />
</p>

---

## Screenshots

<table>
  <tr>
    <td width="50%" align="center">
      <img src="docs/screenshots/settings-general.png" alt="Storytelling Settings — General & Appearance" />
      <br />
      <sub><strong>General &amp; Appearance</strong> — Dynamic Island, live Mascot toggle, 22-language picker &amp; permission modes</sub>
    </td>
    <td width="50%" align="center">
      <img src="docs/screenshots/settings-voice.png" alt="Storytelling Settings — Voice & Speech" />
      <br />
      <sub><strong>Voice &amp; Speech</strong> — Live acoustic pipeline, on-device STT (macOS / Qwen3 / Whisper) &amp; multi-engine TTS</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" align="center">
      <img src="docs/screenshots/onboarding-wizard.png" alt="Interactive 8-Step Onboarding Wizard" />
      <br />
      <sub><strong>Interactive Onboarding</strong> — 8-chapter storytelling setup for permissions, voice, AI engine &amp; safety</sub>
    </td>
    <td width="50%" align="center">
      <img src="docs/screenshots/mascot-lipsync.png" alt="Hercai Companion Expressions & 1:1 Voice Lip-Sync" />
      <br />
      <sub><strong>Desktop Companion &amp; 1:1 Lip-Sync</strong> — Sculpted flame-H emblem with OLED visor synced to live TTS audio</sub>
    </td>
  </tr>
</table>

---

## How It Works

Hercai runs a native **Observe → Reason → Act → Verify** loop directly on macOS — combining zero-image Accessibility/DOM/OCR perception with on-demand visual Set-of-Mark grounding, isolated AI providers, and real-time voice lip-sync:

<p align="center">
  <img src="docs/screenshots/architecture-flow.png" alt="How Hercai Works — Native macOS Observe, Reason, Act, Verify Architecture" width="900" />
</p>

---

## Features

- **Tray Menu & Fused AMOLED Dynamic Island**
  - Run as a minimal Menu Bar popover or switch to **Dynamic Island** mode to dock Hercai's wings seamlessly around your MacBook's physical notch.
  - Wake-word standby stays collapsed until you say **"Hercai"** (or hold Push-to-Talk), then smoothly expands with live voice waveforms.
  - Automatic click-through ghosting ensures the Dynamic Island never blocks browser address bars or window headers underneath.
- **Sculpted Desktop Companion with 1:1 Real-Time Lip-Sync**
  - Click-through companion modeled from Hercai's flame-`H` emblem with an OLED visor, smooth gaze tracking toward the active cursor, and smart corner dodging.
  - Synchronizes mouth articulation 1:1 with live TTS output (60Hz `AVAudioPlayer` decibel metering for neural/cloud voices + word-synchronized viseme synthesis for macOS System Voices).
- **Independent Multi-Monitor AI Cursor & Visual Guidance**
  - Compact SkyDive-style AI pointer with state-reactive micro-pills (listening, thinking, acting, shortcut keycaps, typing preview, approval prompts, success/error feedback).
  - Supports multi-monitor setups, Stage Manager, in-tab video scrubbing, measured overshoot-free scrolling, and **Show / Guidance Mode** (highlighting elements without clicking).
- **Hybrid Desktop Perception + Set-of-Mark Grounding**
  - **Layer 1:** macOS Accessibility Tree (`AXUIElement`) + exact `AXWebArea` bounds.
  - **Layer 2:** Browser URL, viewport scroll telemetry & semantic DOM (`Safari`, `Google Chrome`, `Arc`, `Brave`, `Edge`), including YouTube organic video prioritization and Sponsored/Shorts filtering.
  - **Layer 3:** Local Apple Silicon Vision OCR (`VNRecognizeTextRequest`).
  - **Layer 4:** On-demand Set-of-Mark (`[id]` badge) and `0..1000` coordinate-grid screenshots when visual grounding is needed.
- **12 Isolated AI Providers + Warm Subscriptions + Dual-Model Router**
  - **Subscriptions (CLI):** Codex CLI (`codex`), Claude Code CLI (`claude`), Antigravity CLI (`agy`) — with optional **Warm Sessions** to keep CLI processes persistent between turns.
  - **Cloud APIs:** Cerebras, Groq, OpenRouter, NVIDIA NIM, Google Gemini, Anthropic Claude, OpenAI (with per-provider input/output token limits and searchable model lists).
  - **Local / Offline:** Ollama and `llama-server` (`LFM3-Omni-2B`, local `Qwen3-ASR` / `Whisper` MLX models).
  - **Dual-Model Router:** Optionally route fast UI clicks to a low-latency model and complex visual reasoning to a frontier model.
- **22-Language UI, Speech Recognition (STT) & Voice Replies (TTS)**
  - Full multilingual interface (`tr-TR`, `en-US`, `en-GB`, `de-DE`, `fr-FR`, `es-ES`, `it-IT`, `pt-BR`, `nl-NL`, `pl-PL`, `ru-RU`, `uk-UA`, `ar-SA`, `hi-IN`, `zh-CN`, `ja-JP`, `ko-KR`, `sv-SE`, `da-DK`, `no-NO`, `vi-VN`, `id-ID`, plus `Auto`).
  - **STT:** Native macOS On-Device Speech, local `Qwen3-ASR`, `Whisper Large v3 Turbo`, and lightweight background wake-word gating.
  - **TTS:** macOS System Voices (Premium/Enhanced), OpenAI TTS, ElevenLabs, Edge Neural, and local offline AI voices (`Supertonic 3`, `Kokoro-82M MLX`, `Piper`).
  - Hardware Speaker Echo Cancellation (`VoiceProcessingIO`) + automatic mic pause while Hercai speaks.
- **Privacy, Safety & Automation**
  - **Permission Modes:** *Request Review* (clickable approval card beside the cursor), *Auto* (asks only on high-risk actions), or *Turbo*.
  - **Instant Physical Mouse Takeover:** Move your mouse anytime to pause Hercai immediately.
  - **Privacy Shield Blacklist:** Password managers (1Password, Bitwarden, Passwords, Keychain) and user-selected apps are never captured or sent to any AI model.
  - **Native macOS Tools & Extensibility:** Apple Shortcuts, Notes, Reminders, Mail drafts, Calendar events, Spotlight file search, local **MCP** (Model Context Protocol stdio JSON-RPC 2.0), custom **Voice Routines**, and shareable **`.hercai` Skill Packs**.

---

## Requirements

- **macOS 15.0 (Sequoia)** or later
- **Apple Silicon** (`arm64`) recommended (Swift 6.0+)
- **Xcode 16+** or Swift 6 Command Line Tools
- macOS permissions (guided interactively during first launch):
  - **Accessibility** (cursor movement, clicks, typing, shortcuts)
  - **Screen Recording** (local Vision OCR & Set-of-Mark visual grounding)
  - **Microphone & Speech Recognition** (live voice commands & Push-to-Talk)

---

## Installation

### Option 1: Homebrew (Recommended)

Install Hercai directly via [Homebrew](https://brew.sh) using this repository as a tap:

```bash
brew tap Bes-js/hercai https://github.com/Bes-js/Hercai
brew install --cask hercai
```

To upgrade or uninstall later:

```bash
# Upgrade to the latest release
brew upgrade --cask hercai

# Uninstall (add --zap to also remove preferences & local models)
brew uninstall --cask hercai
```

> **Unsigned local builds:** If a release DMG isn't Apple-notarized yet, macOS Gatekeeper can be cleared once with `xattr -dr com.apple.quarantine /Applications/Hercai.app`.

### Option 2: Download DMG

Download the latest `Hercai-<version>-macOS-arm64.dmg` from [GitHub Releases](https://github.com/Bes-js/Hercai/releases), open it, and drag **Hercai.app** into **Applications**.

### Option 3: Build from Source

```bash
git clone https://github.com/Bes-js/Hercai.git
cd Hercai

# Run the unit test suite
swift test

# Build & locally code-sign Hercai.app (preserves macOS TCC permissions across rebuilds)
./scripts/build-app.sh debug

# Launch Hercai
open dist/Hercai.app
```

### Publishing a Release (Auto-Updates Homebrew Cask)

Tagging and pushing a version (`git tag v1.0.0 && git push origin v1.0.0`) triggers [`.github/workflows/release.yml`](.github/workflows/release.yml), which builds `Hercai-<version>-macOS-arm64.dmg`, creates the GitHub Release with SHA-256 checksums, and automatically updates [`Casks/hercai.rb`](Casks/hercai.rb).

You can also package a `.dmg` locally:

```bash
./scripts/build-dmg.sh release
# Produces dist/Hercai-<version>-macOS-arm64.dmg + SHA-256 checksum
```

For signed & notarized public releases:

```bash
export HERCAI_VERSION="1.0.0"
export HERCAI_CODESIGN_IDENTITY="Developer ID Application: Your Name (TEAMID)"
export HERCAI_NOTARY_PROFILE="hercai-notary"
./scripts/build-dmg.sh release
```

---

## Default Keyboard Shortcuts

All shortcuts can be customized in **Settings → Shortcuts**:

| Shortcut | Action |
|---|---|
| `⌃ Space` | Open **Ask Hercai** (or steer an active task mid-flight) |
| `⌥ ⇧ Space` | Toggle live voice listening |
| `Hold ⌥` | **Push-to-Talk** voice command (or Smart Text Dictation) |
| `⌘ ,` | Open **Settings** window |
| `ESC` | Emergency stop active task / hide overlay |
| `⌘ Q` | Quit Hercai |

---

## Architecture

Hercai is organized as a modular Swift Package (`Package.swift`):

| Module | Responsibility |
|---|---|
| `HercaiCore` | Shared domain types, actions, routines, TTS/shortcut models, lip-sync viseme analyzer, and 22-language `HercaiL10n` engine |
| `HercaiModels` | 12 isolated AI providers, OpenAI/Anthropic/CLI engines, warm subscription session manager, Dual-Model router, and local model hub |
| `HercaiCapture` | ScreenCaptureKit + Set-of-Mark/grid annotator, Apple Vision OCR, live streaming speech engine (AEC), and multi-engine TTS + 60Hz lip-sync |
| `HercaiActions` | Accessibility tree reader, browser DOM bridge, pixel-accurate input/scroll executor, macOS system tools, and local MCP client |
| `HercaiOverlay` | Multi-monitor click-through panels, AMOLED Dynamic Island HUD, SkyDive-style AI cursor, approval bubble, and animated Hercai mascot |
| `HercaiApp` | App lifecycle, `AppController` Observe → Act → Verify loop, Onboarding wizard, Tray popover, and storytelling Settings window |

---

## Creating a `.hercai` Skill Pack

Drop a `.hercai` JSON file into `~/Library/Application Support/Hercai/Skills/` or import it from **Settings → Automation → Skills (.hercai) → Import**:

```json
{
  "id": "morning-focus",
  "name": "Morning Focus",
  "author": "Bes-js",
  "version": "1.0",
  "description": "Custom instructions and one-word morning routine",
  "triggers": ["morning", "focus"],
  "instructions": "When preparing daily plans, prefer creating a clean Apple Note with bullet points.",
  "routines": [
    {
      "id": "11111111-1111-1111-1111-111111111111",
      "name": "Morning Setup",
      "triggerPhrase": "morning mode",
      "steps": ["system:volume_set:35", "openApp:Calendar", "openApp:Notes"],
      "isEnabled": true
    }
  ],
  "isEnabled": true
}
```

---

## Contributing

Contributions, bug reports, new language translations, provider adapters, and `.hercai` skill packs are very welcome! Please read [CONTRIBUTING.md](CONTRIBUTING.md) and our [Code of Conduct](CODE_OF_CONDUCT.md) before opening a pull request.

For security vulnerabilities, please see [SECURITY.md](SECURITY.md).

---

## License

Created by [@Bes-js](https://github.com/Bes-js). Hercai is free software licensed under the **GNU General Public License v3.0 (GPL-3.0)** — see the [LICENSE](LICENSE) file for the full license text.
