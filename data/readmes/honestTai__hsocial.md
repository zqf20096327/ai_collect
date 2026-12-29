<div align="center">

<img src="https://hsocial.app/media/logo.png" width="88" height="88" alt="hsocial logo" />

# hsocial

### Turn all your computers into one AI team.

Let Codex write code on your Mac while Claude Code checks logs on your Linux server.<br />
Check progress, approve actions, or take over the desktop from your iPhone or Android phone.

**hsocial is an open-source AI agent workspace for macOS, Windows, Linux, iOS, and Android with end-to-end encryption between devices.**

<p>
  <strong>English</strong> · <a href="README.zh-CN.md">简体中文</a>
</p>

<p>
  <a href="https://github.com/honestTai/hsocial/releases/latest"><img src="https://img.shields.io/github/v/release/honestTai/hsocial?style=for-the-badge&label=Download&color=059669" alt="Latest Release" /></a>
  <a href="https://hsocial.app"><img src="https://img.shields.io/badge/Website-hsocial.app-111827?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Website" /></a>
  <a href="https://testflight.apple.com/join/FnP6fz5z"><img src="https://img.shields.io/badge/iOS-TestFlight%20Beta-0A84FF?style=for-the-badge&logo=apple&logoColor=white" alt="iOS TestFlight" /></a>
  <a href="https://github.com/honestTai/hsocial-mobile"><img src="https://img.shields.io/badge/iOS%20Repo-hsocial--mobile-0A84FF?style=for-the-badge&logo=github&logoColor=white" alt="iOS Open-Source Repo" /></a>
  <a href="https://github.com/honestTai/hsocial-android"><img src="https://img.shields.io/badge/Android%20Repo-hsocial--android-3DDC84?style=for-the-badge&logo=android&logoColor=black" alt="Android Open-Source Repo" /></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-AGPL--3.0-2563EB?style=for-the-badge" alt="AGPL-3.0 License" /></a>
  <a href="SECURITY.md"><img src="https://img.shields.io/badge/Crypto-Noise%20IK%20E2EE-7C3AED?style=for-the-badge" alt="Noise E2EE" /></a>
</p>

[![M8ven Score](https://m8ven.ai/badge/mcp/honesttai-hsocial-yp9jxp?v=832de9928e6f4f3aabfb36e27d386f25)](https://m8ven.ai/mcp/honesttai-hsocial-yp9jxp?s=readme)

<p>
  <a href="#-watch-the-launch-film">🎬 Demo</a> ·
  <a href="#-screenshots">📸 Screenshots</a> ·
  <a href="#-core-capabilities">✨ Features</a> ·
  <a href="#-security--trust-boundaries">🔒 Security</a> ·
  <a href="#-latest-release--downloads">📦 Downloads</a> ·
  <a href="#-quick-start">🚀 Quick Start</a> ·
  <a href="#-documentation">📚 Docs</a>
</p>

</div>

---

## 🎬 Watch the Launch Film

<div align="center">
  <a href="https://hsocial.app/media/hero-launch.mp4">
    <img src="https://hsocial.app/media/hsocial-launch-preview.gif" width="820" alt="hsocial launch film preview — multi-engine AI agent workbench, encrypted multi-device handoff, 4K 60fps remote desktop, and approval gate" />
  </a>
  <p>
    <a href="https://hsocial.app/media/hero-launch.mp4"><strong>▶ Watch Full 4K / 60fps Launch Film (15s, MP4)</strong></a>
    &nbsp;·&nbsp;
    <a href="https://hsocial.app"><strong>Experience Interactive Site with Sound ↗</strong></a>
  </p>
</div>

---

## 📸 Screenshots

<table>
  <tr>
    <td width="40%" align="center" valign="bottom">
      <img src="https://hsocial.app/media/desktop-home.webp" alt="hsocial Desktop Command Center" />
      <br /><sub><b>Command Center</b> — Unified multi-engine launcher</sub>
    </td>
    <td width="40%" align="center" valign="bottom">
      <img src="https://hsocial.app/media/desktop-session.webp" alt="hsocial Live Agent Session with Files, Git, Preview, Browser, and Remote Screen" />
      <br /><sub><b>Live Session</b> — Agent chat, files, Git, preview &amp; remote control</sub>
    </td>
    <td width="20%" align="center" valign="bottom">
      <img src="https://hsocial.app/media/ios-home.webp" alt="hsocial iOS Companion QR Pairing" />
      <br /><sub><b>iOS Companion</b> — Scan QR to link</sub>
    </td>
  </tr>
</table>

---

## ✨ Core Capabilities

<table>
  <tr>
    <td width="50%" valign="top">
      <h3>🧠 29 agent integrations · Per-device model selection</h3>
      Select <b>Claude Code, Codex, GitHub Copilot CLI, Cursor, Pi, OpenCode</b> and more in one menu. Install 17 agents in the workbench or use existing CLIs and adapters. Share local memory across sessions and choose from 30+ provider presets on supported agents. Sign-in, shared MCP and live steering vary by agent. <a href="docs/en/harnesses.md">Check setup and permissions</a>.
    </td>
    <td width="50%" valign="top">
      <h3>🖥️ 4K / 60fps Hardware Remote Desktop &amp; Phone Mirroring</h3>
      Native <b>ScreenCaptureKit + VideoToolbox</b> on macOS and a standalone Rust host on Windows (<b>DXGI + GPU NV12 + Media Foundation H.264</b> with software fallback). Adaptive RTT bitrate, multi-display switching, clipboard sync, cross-desktop &amp; iPhone touch control, plus <b>iPhone-to-Desktop screen mirroring</b> — all end-to-end encrypted over Noise.
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3>🤖 Silent Background Computer Control</h3>
      On macOS, Agents open and operate desktop apps via native <b>Accessibility + ScreenCaptureKit + Apple Vision</b> — clicks and typing go straight to the target window <b>without hijacking your mouse or foreground focus</b>. Password managers (1Password, Bitwarden, Keychain), OS auth prompts, and hsocial's own approval UI are hardcoded off-limits.
    </td>
    <td width="50%" valign="top">
      <h3>🎙️ Local Privacy-First Voice Input</h3>
      Speak prompts hands-free right into the composer. Powered natively on macOS by <b>AVAudioEngine + SFSpeechRecognizer</b> (live waveform, pause/resume, smart CJK + English spacing &amp; punctuation) with Web Speech fallback on Windows &amp; Linux. Zero voice data leaves your device.
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3>📱 Multi-Device Mesh · 24/7 Cloud Assistants &amp; Telemetry</h3>
      Pair once and link your devices into a private <b>Noise IK / IKpsk1</b> mesh — LAN/Tailscale first, automatic fastest-relay failover across up to 4 self-hosted relays. Deploy a Linux VPS with HTTPS &amp; relay in one step, run 24/7 <b>server personal assistants</b> with Google official Workspace MCP sign-in (bring your own <a href="docs/en/google-sign-in.md">Google OAuth client</a>), routines &amp; mail cards, and watch live <b>CPU / memory / disk</b> right in the sidebar.
    </td>
    <td width="50%" valign="top">
      <h3>🎨 Live Artifacts, Git, Terminal &amp; Encrypted Transfers</h3>
      Render interactive <b>HTML dashboards, PDF, DOCX, XLSX, PPTX, CSV, SVG &amp; Markdown</b> side-by-side from <code>exports/</code>. Toggle a project PTY terminal (<code>Ctrl+`</code>) with one-click <code>Run</code>, review Git diffs &amp; branches inline, drive isolated or desktop Chrome with per-site approvals, and transfer files up to 64 MiB over Noise with chunked resume &amp; SHA-256 checks.
    </td>
  </tr>
</table>

<p align="center">
  <sub>Plus a pure JSON/JSONL CLI, <b>26-tool stdio MCP</b> server, Chrome CDP automation, and hot-loadable plugins under <code>~/.hsocial/plugins/</code>.</sub>
</p>

---

## ⚡ Why hsocial?

| Capability | **hsocial** | Single-Machine Terminal CLI | Cloud AI Coding SaaS |
| --- | :---: | :---: | :---: |
| **Multi-Engine (Claude Code + Codex + Gemini + 26 more)** | ✅ Unified UI + Handoff | ⚠️ Separate terminals | ❌ Locked to 1 vendor |
| **Zero Cloud Account / Zero Data Upload** | ✅ 100% Local + Noise E2EE | ✅ Local only | ❌ Cloud hosted |
| **Control Home/Office PC & Linux VPS from iPhone** | ✅ LAN / Tailscale / Self-Relay | ❌ No mobile / remote | ⚠️ Cloud-dependent |
| **4K/60fps Hardware Remote Desktop Built-In** | ✅ macOS &amp; Windows H.264 + Mirroring | ❌ Requires 3rd-party tools | ❌ Not available |
| **Local Native Voice Dictation** | ✅ macOS Native + Web | ❌ Typing only | ⚠️ Cloud ASR |
| **Silent Background Desktop App Control** | ✅ Non-intrusive Window Lease | ❌ No GUI control | ❌ Browser/VM only |
| **One-Click Model Provider & Relay Switcher** | ✅ 30+ Presets + Remote Sync | ⚠️ Manual env / config edits | ❌ Locked |
| **Extensible 26-Tool MCP + Hot-Loadable Plugins** | ✅ Open Plugin SDK | ⚠️ Manual JSON wiring | ❌ Walled garden |

---

## 🔒 Security & Trust Boundaries

High-privilege tools deserve verifiable guardrails:

- **End-to-End Encrypted Transport**: All device-to-device traffic uses **Noise IK / IKpsk1**. Self-hosted zero-knowledge relays only forward ciphertext and hold no user accounts or plaintext keys.
- **Explicit Approval Gates**: Mutating/dangerous MCP actions require explicit `confirm: true` (read-only actions stay strictly allowlisted). Remote desktop includes a **per-device kill switch** and top stop bar.
- **Hard-Blocked Sensitive Surfaces**: Background computer control refuses password managers (1Password, Bitwarden, Keychain), OS permission/auth prompts, and hsocial's own approval dialogs.
- **Signed Auto-Updates**: Release manifests are **Ed25519 cryptographically signed** and SHA-256 verified before installation.
- **Auditable Core & Code Signing**: Licensed under **AGPL-3.0** with **zero hardcoded proprietary social platform code** in the core repository. Details in [SECURITY.md](SECURITY.md) and our [Code signing policy](CODE_SIGNING_POLICY.md).

---

## 🏗️ Architecture

```mermaid
flowchart TB
    subgraph Clients["Your Devices (End-to-End Encrypted via Noise IK / IKpsk1)"]
        Desktop["🖥️ Desktop Workbench<br/>Tauri v2 + React 19<br/>Voice · Remote Desktop · Artifacts · Git"]
        Mobile["📱 Mobile Companions (Open Source)<br/>iOS (hsocial-mobile) &amp; Android (hsocial-android)<br/>Remote Control · Approvals · Resumable Transfers"]
    end

    Transport["🔐 LAN / Tailscale Direct (TCP 18642)<br/>or Self-Hosted Zero-Knowledge Relay (WSS)"]

    Desktop <--> Transport
    Mobile <--> Transport

    subgraph Hosts["Execution Hosts (Zero Cloud Accounts)"]
        MacHost["🍎 macOS / 🪟 Windows Node<br/>Bridge · PTY · Browser · Window Control · 4K H.264"]
        LinuxHost["🐧 Headless Linux VPS / NAS<br/>24×7 Daemon · Git · Scoped MCP · Optional Relay"]
    end

    Transport <--> MacHost
    Transport <--> LinuxHost

    subgraph Core["hsocial Open-Source Core Runtime"]
        Runtime["⚙️ CLI + 26-Tool stdio MCP + Chrome CDP + Plugin SDK"]
        Plugins["🧩 Hot-Loaded Plugins & Scoped MCP<br/>(~/.hsocial/plugins/ · Official Marketplace)"]
        Engines["🧠 AI Engines & Model Providers<br/>Claude Code · Codex · Antigravity · Gemini · Kimi · Qwen · OpenCode<br/>Official Sign-In / 30+ Provider Presets / Custom Relays / Local Ollama"]
    end

    MacHost --> Runtime
    LinuxHost --> Runtime
    Runtime --> Plugins
    Runtime --> Engines
```

---

## 📦 Latest Release & Downloads

**Current Release: [`v0.8.1`](CHANGELOG.md#081---2026-12-29)** — Introduces **MCP Control Center OAuth 2.1 UX, Cross-Device MCP Sync & 13-Service Google Suite** (46-entry categorized catalog, secret-free `mcp.syncToPeers`, proxied remote OAuth, Google Workspace MCP + Forms/Meet/Classroom/YouTube REST adapters), **Multi-Model Provider Switcher & Draggable Effort Slider**, **Unified Sub-Agent Topology Isolation**, **Google Antigravity Cold-Start Self-Healing**, and the redesigned **Agent & Device Social Website** — alongside **Split Workflow Topology & Delegation Composer**, **official free zero-knowledge managed relays**, **AI Tab prompt suggestions**, **Workspace-App Plugin Host v1**, **29-agent ACP directory**, **scheduled task session isolation**, **bundled Node.js v24**, **4K/60fps hardware Remote Desktop**, and **multi-device Noise IK Mesh**.

| Platform | Artifact | Download |
| --- | --- | --- |
| **macOS (Apple Silicon)** | `hsocial_0.8.1_macos_aarch64.dmg` (Signed & Apple Notarized) · `brew install --cask honestTai/tap/hsocial` | [GitHub Releases](https://github.com/honestTai/hsocial/releases/latest) · [Homebrew Tap](https://github.com/honestTai/homebrew-tap) · [Website](https://hsocial.app/#download) |
| **macOS (Intel x64)** | Build from source (`npx tauri build`) | [Quick Start](#-quick-start) · [Desktop Guide](desktop/README.md) |
| **Windows (x64)** | `hsocial_0.8.1_windows_x64-setup.exe` (Branded EN/ZH Setup) | [GitHub Releases](https://github.com/honestTai/hsocial/releases/latest) · [Website](https://hsocial.app/#download) |
| **iOS Companion (iPhone)** | Open Source (SwiftUI) · TestFlight Public Beta | [Open-Source Repo](https://github.com/honestTai/hsocial-mobile) · [Join TestFlight Beta](https://testflight.apple.com/join/FnP6fz5z) · [Website](https://hsocial.app/#download) |
| **Android Companion** | Open Source (Kotlin + Compose, Zero GMS) | [Open-Source Repo](https://github.com/honestTai/hsocial-android) · [Build &amp; APK Guide](https://github.com/honestTai/hsocial-android#-build--test-from-source) |
| **Linux Server / NAS** | Docker Compose / bare-metal `systemd` | [Headless Node Guide](deploy/linux-node/README.md) |
| **Core CLI & MCP** | Node.js `22 / 24 / 26` | Build from source (`npm ci && npm run build && npm link`) |

> **First-launch note**: Verify checksums against `SHA256SUMS.txt` on GitHub Releases and review our **[Code signing policy](CODE_SIGNING_POLICY.md)** (Microsoft Store MSIX packaging with Microsoft Store signing is being onboarded; direct GitHub `.exe` installers are currently unsigned open-source builds — click **More info → Run anyway** if SmartScreen prompts). See [FAQ](docs/en/faq.md) for macOS/Windows install tips and [CHANGELOG.md](CHANGELOG.md) for full release history.

---

## 🚀 Quick Start

### Prerequisites

- **Node.js**: `^22.22.2 || ^24.15.0 || >=26.0.0`
- **Rust**: `>= 1.85` *(only required when compiling the native Tauri desktop app)*

### 1. Desktop Workbench (Fastest Way to Experience Everything)

```bash
git clone https://github.com/honestTai/hsocial.git
cd hsocial

# 1. Build the open-source core runtime
npm ci && npm run build

# 2. Launch the Desktop Workbench
cd desktop && npm ci
npm run workbench:web      # Browser workbench at http://127.0.0.1:18620
# or
npm run dev                # Native Tauri v2 desktop window
# or
npx tauri build            # Build native macOS (.app/.dmg) or Windows (.exe/.msi) installer
```

> 📖 Full desktop guide (4K Remote Desktop, Voice Input, macOS Computer Control, Shortcuts & Multi-Device Pairing): **[desktop/README.md](desktop/README.md)**

### 2. Core CLI & 26-Tool stdio MCP

```bash
# Link the CLI globally after `npm run build`
npm link
hsocial doctor

# Connect the 26-tool stdio MCP server to your AI client in one command
hsocial mcp install --agent claude   # Claude Code
hsocial mcp install --agent codex    # Codex CLI
hsocial mcp install --agent cursor   # Cursor
hsocial mcp install --agent kimi     # Kimi Code
hsocial mcp install --agent json     # Print standard JSON snippet
```

### 3. 24×7 Headless Linux Node & Self-Hosted Zero-Knowledge Relay

Turn any Linux VPS, home mini-PC, or NAS into a private remote execution host & optional zero-knowledge relay:

```bash
cd deploy/linux-node
docker compose up -d --build

# Generate QR code & 8-char pairing code
docker exec -it hsocial-node node /app/dist-linux/daemon.js pair
```

> 📖 Full Docker Compose & bare-metal `systemd` guide: **[deploy/linux-node/README.md](deploy/linux-node/README.md)**

---

## 🧩 Plugin SDK & Official Marketplace

The open-source core ships with **zero hardcoded proprietary social platform source code** — keeping the repository clean, auditable, and universally extensible:

- **One-Click Marketplace**: Browse and install official or community MCP servers and platform adapters from **hsocial Desktop → Marketplace**, scoped per Agent and per project.
- **Hot-Loadable Plugin Runtime**: Drop any compatible package into `~/.hsocial/plugins/<id>/` and both CLI and MCP pick up its commands, capture specs, and health hooks immediately — no core rebuild required.

```bash
hsocial platforms          # Inspect currently mounted plugins and capabilities
hsocial auth health        # Offline audit: expiry, session isolation & rate-limit cooldowns
hsocial doctor --auth      # Combined runtime + session health check
```

👉 Want to build your own adapter? Read **[docs/en/plugins.md](docs/en/plugins.md)** & **[CONTRIBUTING.md](CONTRIBUTING.md)**.

---

## 📚 Documentation

| Topic | English | 简体中文 |
| --- | --- | --- |
| **Docs Hub** | [docs/README.md](docs/README.md) | [docs/zh-CN/README.md](docs/zh-CN/README.md) |
| **Desktop Workbench & Nodes** | [desktop/README.md](desktop/README.md) | [desktop/README.zh-CN.md](desktop/README.zh-CN.md) |
| **iOS Companion & Self-Hosted Relay** | [honestTai/hsocial-mobile](https://github.com/honestTai/hsocial-mobile) | [README.zh-CN.md](https://github.com/honestTai/hsocial-mobile/blob/main/README.zh-CN.md) |
| **Android Companion (Zero GMS)** | [honestTai/hsocial-android](https://github.com/honestTai/hsocial-android) | [README.zh-CN.md](https://github.com/honestTai/hsocial-android/blob/main/README.zh-CN.md) |
| **Coding agent compatibility** | [docs/en/harnesses.md](docs/en/harnesses.md) | [docs/zh-CN/harnesses.md](docs/zh-CN/harnesses.md) |
| **Linux Node & Private Relay** | [deploy/linux-node/README.md](deploy/linux-node/README.md) | [deploy/linux-node/README.zh-CN.md](deploy/linux-node/README.zh-CN.md) |
| **Google sign-in (Gmail, Calendar and more)** | [docs/en/google-sign-in.md](docs/en/google-sign-in.md) | [docs/zh-CN/google-sign-in.md](docs/zh-CN/google-sign-in.md) |
| **CLI Quick Start** | [docs/en/quick-start.md](docs/en/quick-start.md) | [docs/zh-CN/quick-start.md](docs/zh-CN/quick-start.md) |
| **MCP & Chrome CDP** | [docs/en/mcp.md](docs/en/mcp.md) | [docs/zh-CN/mcp.md](docs/zh-CN/mcp.md) |
| **Plugin SDK & Marketplace** | [docs/en/plugins.md](docs/en/plugins.md) | [docs/zh-CN/plugins.md](docs/zh-CN/plugins.md) |
| **Login, Isolation & Health** | [docs/en/login.md](docs/en/login.md) | [docs/zh-CN/login.md](docs/zh-CN/login.md) |
| **Configuration & Proxies** | [docs/en/configuration.md](docs/en/configuration.md) | [docs/zh-CN/configuration.md](docs/zh-CN/configuration.md) |
| **Output Formats & Exit Codes** | [docs/en/output.md](docs/en/output.md) | [docs/zh-CN/output.md](docs/zh-CN/output.md) |
| **Docker** | [docs/en/docker.md](docs/en/docker.md) | [docs/zh-CN/docker.md](docs/zh-CN/docker.md) |
| **FAQ** | [docs/en/faq.md](docs/en/faq.md) | [docs/zh-CN/faq.md](docs/zh-CN/faq.md) |
| **Capability Matrix (Auto)** | [docs/capabilities.md](docs/capabilities.md) | [docs/capabilities.md](docs/capabilities.md) |
| **Contributing & Security** | [CONTRIBUTING.md](CONTRIBUTING.md) · [SECURITY.md](SECURITY.md) · [Code signing policy](CODE_SIGNING_POLICY.md) | [贡献指南](docs/zh-CN/contributing.md) · [安全策略](docs/zh-CN/security.md) · [代码签名策略](docs/zh-CN/code-signing-policy.md) |

---

## 🤝 Contributing & Community

Contributions of all kinds — bug reports, desktop features, docs improvements, and community platform plugins — are warmly welcome!

- Read **[CONTRIBUTING.md](CONTRIBUTING.md)** for dev setup, verification commands, and plugin guidelines.
- Read **[SECURITY.md](SECURITY.md)** for our cryptographic trust model and private vulnerability reporting.
- ⭐ If **hsocial** saves you time across devices, please consider giving the repository a **Star**!

---

## 📄 License & Acknowledgments

Copyright © 2026 **honestTai-studio**.

Licensed under the **[GNU Affero General Public License v3.0 (AGPL-3.0)](LICENSE)**. Commercial use is permitted under AGPL-3.0 terms: if you distribute modified versions or offer a modified version over a network, you must provide the complete corresponding source code under the same license.

Third-party attributions (including model provider presets and card design inspired by [CC Switch](https://github.com/farion1231/cc-switch) under MIT) are listed in [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md). See [Code signing policy](CODE_SIGNING_POLICY.md) for release signing & verification details.
