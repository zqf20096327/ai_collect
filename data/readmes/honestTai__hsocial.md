<div align="center">

<img src="https://hsocial.app/media/logo.png" width="88" height="88" alt="hsocial logo" />

# hsocial

### Where your agents and devices socialize — and ship together.

Open-source, local-first AI agent workspace for **macOS, Windows, Linux, iOS, and Android**.<br />
Orchestrate **29 AI engines** across your machines over **Noise IK end-to-end encryption** —<br />
approve writes from your phone, or take over your desktop in **4K / 60fps** when needed.

<p>
  <strong>English</strong> · <a href="README.zh-CN.md">简体中文</a>
</p>

<p>
  <a href="https://github.com/honestTai/hsocial/releases/latest"><img src="https://img.shields.io/github/v/release/honestTai/hsocial?style=for-the-badge&label=Download&color=059669" alt="Latest Release" /></a>
  <a href="https://hsocial.app"><img src="https://img.shields.io/badge/Website-hsocial.app-111827?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Website" /></a>
  <a href="https://testflight.apple.com/join/FnP6fz5z"><img src="https://img.shields.io/badge/iOS-TestFlight%20Beta-0A84FF?style=for-the-badge&logo=apple&logoColor=white" alt="iOS TestFlight" /></a>
  <a href="https://github.com/honestTai/hsocial-mobile"><img src="https://img.shields.io/badge/iOS%20Repo-hsocial--mobile-0A84FF?style=for-the-badge&logo=github&logoColor=white" alt="iOS Open-Source Repo" /></a>
  <a href="https://github.com/honestTai/hsocial-android"><img src="https://img.shields.io/badge/Android%20Repo-hsocial--android-3DDC84?style=for-the-badge&logo=android&logoColor=black" alt="Android Open-Source Repo" /></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-2563EB?style=for-the-badge" alt="MIT License" /></a>
  <a href="SECURITY.md"><img src="https://img.shields.io/badge/Crypto-Noise%20IK%20E2EE-7C3AED?style=for-the-badge" alt="Noise E2EE" /></a>
</p>

[![M8ven Score](https://m8ven.ai/badge/mcp/honesttai-hsocial-yp9jxp?v=832de9928e6f4f3aabfb36e27d386f25)](https://m8ven.ai/mcp/honesttai-hsocial-yp9jxp?s=readme)

<p>
  <a href="#-15-second-demo">🎬 Demo</a> ·
  <a href="#-why-hsocial">⚡ Why hsocial</a> ·
  <a href="#-install-in-30-seconds">📦 Install</a> ·
  <a href="#-what-makes-hsocial-different">✨ Capabilities</a> ·
  <a href="#-close-collaboration-clear-trust-boundaries">🔒 Security</a> ·
  <a href="#-architecture">🏗️ Architecture</a> ·
  <a href="#-documentation">📚 Docs</a>
</p>

</div>

<table>
  <tr>
    <td width="50%" valign="top">
      <strong>Agent × Agent Social</strong><br />
      Run <b>Claude Code, Codex, Antigravity, Cursor, Gemini, Copilot CLI</b> and 23 more engines in one calm desk — with parallel <code>Parent → Child</code> DAG topology, shared local memory, and a standalone <b>MCP Control Center</b> wired once and shared everywhere.
    </td>
    <td width="50%" valign="top">
      <strong>Device × Device Social</strong><br />
      Pair your <b>Mac, Windows PC, Linux server, iPhone, and Android</b> once and they automatically introduce each other — LAN / Tailscale direct first, zero-knowledge relay failover, 64 MiB encrypted file inbox, and native <b>4K / 60fps</b> remote desktop.
    </td>
  </tr>
</table>

---

## 🎬 15-Second Demo

<div align="center">
  <a href="https://hsocial.app/media/hero-launch.mp4">
    <img src="https://hsocial.app/media/hsocial-launch-preview.gif" width="820" alt="hsocial launch film preview — multi-engine AI agent workbench, Noise IK encrypted multi-device mesh, 4K/60fps remote desktop, and confirmToken approval gate" />
  </a>
  <p>
    <a href="https://hsocial.app/media/hero-launch.mp4"><strong>▶ Watch Full 4K / 60fps Launch Film (15s, MP4)</strong></a>
    &nbsp;·&nbsp;
    <a href="https://hsocial.app"><strong>Try the Interactive Topology on hsocial.app ↗</strong></a>
  </p>
</div>

<table>
  <tr>
    <td width="40%" align="center" valign="bottom">
      <img src="https://hsocial.app/media/desktop-home.webp" alt="hsocial Desktop Command Center" />
      <br /><sub><b>Command Center</b> — 29 engines, one desk</sub>
    </td>
    <td width="40%" align="center" valign="bottom">
      <img src="https://hsocial.app/media/desktop-session.webp" alt="hsocial Live Agent Session with Topology, Files, Git, Preview, Browser, and Remote Screen" />
      <br /><sub><b>Live Session</b> — Chat, DAG topology, files, Git, preview &amp; screen</sub>
    </td>
    <td width="20%" align="center" valign="bottom">
      <img src="https://hsocial.app/media/ios-home.webp" alt="hsocial iOS Companion QR Pairing" />
      <br /><sub><b>iOS &amp; Android</b> — Scan once to join the mesh</sub>
    </td>
  </tr>
</table>

---

## ⚡ Why hsocial?

Most AI agent tools stop at wrapping coding CLIs inside tabs on a single computer. **hsocial** connects *all* your machines into one private encrypted network and reaches beyond code — into your desktop apps, browser, office deliverables, and 24/7 cloud nodes.

| Capability | **hsocial** | Single-Machine Agent GUIs | Terminal CLIs | Cloud AI SaaS |
| --- | :---: | :---: | :---: | :---: |
| **Multi-Engine + Cross-Device Sub-Agent DAG** | ✅ 29 engines across Mac, Win &amp; Linux | ⚠️ Single host only | ❌ Separate terminals | ❌ Vendor-locked |
| **True 5-Device Encrypted Mesh (Zero Cloud Account)** | ✅ Noise IK · Pair once, auto-introduce | ⚠️ Single host + phone | ❌ Local only | ❌ Cloud-hosted |
| **Built-In 4K / 60fps Hardware Remote Desktop** | ✅ macOS &amp; Windows native H.264 + Phone Mirror | ❌ Not available | ❌ 3rd-party tool | ❌ Not available |
| **Silent Background Desktop App Control** | ✅ Non-intrusive window lease (macOS) | ❌ Not available | ❌ No GUI control | ❌ Cloud sandbox |
| **Shared MCP Control Center + Cross-Device Sync** | ✅ OAuth 2.1 · Secret-free peer sync · 13 Google APIs | ⚠️ Local JSON per agent | ⚠️ Manual JSON | ❌ Walled garden |
| **Beyond Code (Office Artifacts, Voice, Watchdogs)** | ✅ Live HTML/Office/Media · Local ASR · 24/7 Cron | ⚠️ Code-only focus | ❌ Text only | ⚠️ Cloud-bound |
| **Zero-Setup Desktop Installers &amp; Open Plugins** | ✅ Bundled Node.js v24 · Hot-loaded Plugin Host | ⚠️ Manual runtime setup | ⚠️ Manual setup | ❌ Closed |

---

## 📦 Install in 30 Seconds

Desktop installers bundle a standalone **Node.js v24** runtime — zero environment setup required. No cloud account, no subscription wall, bring your own official sign-ins, API keys, or local Ollama.

| Platform | Quickest Way to Start | Links |
| --- | --- | --- |
| **macOS (Apple Silicon)** | `brew install --cask honestTai/tap/hsocial` *(Signed &amp; Apple Notarized)* | [Download `.dmg`](https://github.com/honestTai/hsocial/releases/latest) · [Homebrew Tap](https://github.com/honestTai/homebrew-tap) · [Website](https://hsocial.app/#download) |
| **Windows (x64)** | Run `hsocial_0.8.1_windows_x64-setup.exe` *(Bundled Node.js v24 + Rust 4K Host)* | [Download `.exe`](https://github.com/honestTai/hsocial/releases/latest) · [Website](https://hsocial.app/#download) |
| **iOS Companion** | Join TestFlight Beta or build the open-source SwiftUI app | [TestFlight Beta](https://testflight.apple.com/join/FnP6fz5z) · [`hsocial-mobile`](https://github.com/honestTai/hsocial-mobile) |
| **Android Companion** | Build/install the open-source Kotlin + Compose app *(Zero GMS)* | [`hsocial-android`](https://github.com/honestTai/hsocial-android) |
| **24/7 Linux Server / NAS** | `cd deploy/linux-node && docker compose up -d --build` | [Headless Node Guide](deploy/linux-node/README.md) |

> **Verification & Windows note**: Verify release checksums against `SHA256SUMS.txt` and see our [Code signing policy](CODE_SIGNING_POLICY.md). macOS releases are Developer ID signed & Apple Notarized; Windows Microsoft Store MSIX packaging is being onboarded, so direct GitHub `.exe` builds may show SmartScreen (**More info → Run anyway**).

<details>
<summary><strong>🛠️ Build from Source, Core CLI &amp; 26-Tool stdio MCP Setup</strong></summary>

### Prerequisites
- **Node.js**: `^22.22.2 || ^24.15.0 || >=26.0.0`
- **Rust**: `>= 1.85` *(only needed to compile the native Tauri v2 desktop app or macOS Intel builds)*

### 1. Run the Desktop Workbench from Source
```bash
git clone https://github.com/honestTai/hsocial.git
cd hsocial

# Build the open-source core runtime
npm ci && npm run build

# Launch the workbench
cd desktop && npm ci
npm run workbench:web      # Browser workbench at http://127.0.0.1:18620
# or
npm run dev                # Native Tauri v2 desktop window
# or
npx tauri build            # Native macOS (.app/.dmg) or Windows (.exe/.msi) installer
```

### 2. Core CLI & 26-Tool stdio MCP
```bash
npm link
hsocial doctor

# Connect the 26-tool stdio MCP server to your favorite AI client in one command
hsocial mcp install --agent claude   # Claude Code
hsocial mcp install --agent codex    # Codex CLI
hsocial mcp install --agent cursor   # Cursor
hsocial mcp install --agent kimi     # Kimi Code
hsocial mcp install --agent json     # Print standard JSON snippet
```

### 3. Pair a 24/7 Headless Linux Node & Self-Hosted Relay
```bash
cd deploy/linux-node
docker compose up -d --build
docker exec -it hsocial-node node /app/dist-linux/daemon.js pair
```

</details>

---

## ✨ What Makes hsocial Different

### 1. Multi-Engine Topology & Shared MCP Control Center
- **29 AI Engines, One Calm Desk**: Run Claude Code, Codex, Antigravity, Gemini, Cursor, GitHub Copilot CLI, Pi, OpenCode, Kimi, Qwen, and more — 17 installable inside the workbench with 30+ provider presets, draggable reasoning `EffortSlider`, AI Tab ghost completions, and shared local memory. ([Compatibility matrix](docs/en/harnesses.md))
- **Live Multi-Device DAG Topology**: Fan out local sub-agents and paired remote hosts in a split workflow graph, inspect every node in real time, and merge results back into one thread.
- **MCP Control Center v2**: Wire an MCP server once and share a single deduplicated instance across every engine on the machine. Includes guided **OAuth 2.1**, secret-free cross-device sync (`mcp.syncToPeers`), proxied remote OAuth, roots-scoped Chrome CDP (`hsocial-chrome`), and a **13-service Google Suite** (Workspace MCP + Forms, Meet, Classroom, YouTube).

### 2. 4K / 60fps Hardware Remote Desktop, Silent Control & Local Voice
- **Dual-Platform Hardware Remote Desktop**: Native **ScreenCaptureKit + VideoToolbox** on macOS and a standalone Rust host on Windows (**DXGI + GPU NV12 + Media Foundation H.264** with software fallback) — adaptive bitrate, multi-display switching, clipboard sync, iPhone touch control, and **iPhone-to-Desktop mirroring**, all inside Noise E2EE.
- **Silent Background Computer Control (macOS)**: Native **Accessibility + ScreenCaptureKit + Apple Vision** delivers clicks and typing straight to target windows **without stealing your cursor or foreground focus** — even behind other windows.
- **On-Device Voice & Dynamic Island HUD**: Native macOS **AVAudioEngine + SFSpeechRecognizer** (live waveform, smart CJK + English punctuation, Web Speech fallback on Windows/Linux) plus a borderless macOS Dynamic Island status pill. Zero audio leaves your machine.

### 3. Five-Device Zero-Knowledge Mesh & 24/7 Cloud Watchdogs
- **Pair Once, Auto-Introduce**: Link your Mac, Windows PC, Linux VPS/NAS, iPhone, and Android into a private **Noise IK / IKpsk1** mesh. Direct LAN / Tailscale first, with automatic failover across official free zero-knowledge relays (Ed25519 short-lived tickets) or up to 4 self-hosted relays.
- **24/7 Scheduled Tasks & Zero-Token Watchdogs**: Run Cron, interval, or one-shot jobs across local machines and headless Linux nodes in an isolated sidebar tab — execute zero-token shell checks that escalate to an AI session only when a threshold triggers.
- **Live System Telemetry & Encrypted Transfers**: Inspect CPU, RAM, swap, disk, and per-process footprints across every paired host, and transfer files up to **64 MiB** over Noise with chunked resume and SHA-256 verification.

### 4. Live Artifacts, Clean Open Core & Hot-Loadable Plugin Host
- **Side-by-Side Deliverables**: Preview interactive **HTML dashboards, PDF, DOCX, XLSX, PPTX, CSV, SVG, Markdown**, and local Byte-Range **MP4/MOV/WebM/MP3** media right beside the chat, paired with an inline PTY terminal (``Ctrl+` ``), Git branch/diff inspector, and isolated or desktop Chrome stage.
- **Zero Proprietary Platform Code in Core**: The repository stays 100% platform-agnostic and auditable. Install official or community **Workspace Apps** and platform adapters on demand from **Desktop → Marketplace** into `~/.hsocial/plugins/` with SHA-256 checks, background auto-updates, and automatic rollback. ([Plugin SDK Guide](docs/en/plugins.md))

---

## 🔒 Close Collaboration. Clear Trust Boundaries.

High-privilege agent tools must prove their boundaries in code, not promises:

- **Zero Cloud Accounts & Noise IK E2EE**: Every peer verifies a 6-digit Noise IK fingerprint on first pair. Relays only blind-forward ciphertext and store no accounts or keys.
- **One-Way Server Trust**: Your laptops and phones can orchestrate 24/7 Linux nodes, but a cloud server can **never** reverse-control your personal computer.
- **Explicit Approval Gates & Three-Tier Device Grants**: Every paired device is scoped (`Read-Only`, `Write-Confirm`, or `Full Access`). Read-only actions follow a strict allowlist; mutating MCP/agent actions pause for single-use `confirmToken` approval; remote desktop is off by default with a per-device kill switch.
- **Hard-Blocked Sensitive Surfaces**: Background computer control permanently refuses password managers (1Password, Bitwarden, Keychain), OS auth dialogs, and hsocial's own approval UI.
- **Local Vault & Signed Releases**: Credentials live under `~/.hsocial/` (`0700` dirs / `0600` files) written with `writeFileAtomic` + `O_NOFOLLOW` (symlinks blocked). Auto-update manifests are **Ed25519 signed** and SHA-256 verified. See [SECURITY.md](SECURITY.md) and [CODE_SIGNING_POLICY.md](CODE_SIGNING_POLICY.md).

---

## 🏗️ Architecture

```mermaid
flowchart TB
    subgraph Clients["Your Devices (Noise IK / IKpsk1 End-to-End Encrypted)"]
        Desktop["🖥️ Desktop Workbench<br/>Tauri v2 + React 19<br/>DAG Topology · Voice · 4K Remote · Artifacts · Git"]
        Mobile["📱 Open-Source Mobile Companions<br/>iOS (hsocial-mobile) &amp; Android (hsocial-android)<br/>Approvals · 4K Touch Control · 64 MiB Inbox"]
    end

    Transport["🔐 LAN / Tailscale Direct (TCP 18642)<br/>Official Free Zero-Knowledge Relay or Self-Hosted Relays (WSS)"]

    Desktop <--> Transport
    Mobile <--> Transport

    subgraph Hosts["Execution Hosts (Zero Cloud Accounts)"]
        MacHost["🍎 macOS / 🪟 Windows Node<br/>Bridge · PTY · Chrome CDP · Silent Control · 4K H.264"]
        LinuxHost["🐧 Headless Linux VPS / NAS<br/>24×7 Daemon · Watchdogs · Scoped MCP · Optional Relay"]
    end

    Transport <--> MacHost
    Transport <--> LinuxHost

    subgraph Core["hsocial Open-Source Core Runtime"]
        Runtime["⚙️ CLI + 26-Tool Annotated stdio MCP + Workspace-App Host"]
        Plugins["🧩 Hot-Loaded Plugins &amp; MCP Control Center v2<br/>(~/.hsocial/plugins/ · OAuth 2.1 · Peer Sync)"]
        Engines["🧠 29 AI Engines &amp; 30+ Model Providers<br/>Claude Code · Codex · Antigravity · Gemini · Cursor · OpenCode · Ollama"]
    end

    MacHost --> Runtime
    LinuxHost --> Runtime
    Runtime --> Plugins
    Runtime --> Engines
```

---

## 🆕 What's New in [`v0.8.1`](CHANGELOG.md#081---2026-12-29)

- **MCP Control Center OAuth 2.1, Peer Sync & 13-Service Google Suite**: 46-entry categorized catalog, secret-free `mcp.syncToPeers`, proxied remote OAuth, and Google Workspace + Forms/Meet/Classroom/YouTube adapters.
- **Multi-Model Provider Switcher & `EffortSlider`**: Redesigned per-provider model routing with a draggable reasoning-effort slider across sessions.
- **Unified Sub-Agent Topology Isolation**: Tighter cross-device sub-agent tracking, real-time status sync, and inline node inspection.
- **Antigravity Cold-Start Self-Healing & Security Hardening**: Automatic model-catalog recovery on cold start plus SSRF, path-boundary, and cross-host race guards.

---

## 📚 Documentation

| Topic | English | 简体中文 |
| --- | --- | --- |
| **Docs Hub** | [docs/README.md](docs/README.md) | [docs/zh-CN/README.md](docs/zh-CN/README.md) |
| **Desktop Workbench & Nodes** | [desktop/README.md](desktop/README.md) | [desktop/README.zh-CN.md](desktop/README.zh-CN.md) |
| **iOS Companion & Self-Hosted Relay** | [honestTai/hsocial-mobile](https://github.com/honestTai/hsocial-mobile) | [README.zh-CN.md](https://github.com/honestTai/hsocial-mobile/blob/main/README.zh-CN.md) |
| **Android Companion (Zero GMS)** | [honestTai/hsocial-android](https://github.com/honestTai/hsocial-android) | [README.zh-CN.md](https://github.com/honestTai/hsocial-android/blob/main/README.zh-CN.md) |
| **Coding Agent Compatibility** | [docs/en/harnesses.md](docs/en/harnesses.md) | [docs/zh-CN/harnesses.md](docs/zh-CN/harnesses.md) |
| **Linux Node & Private Relay** | [deploy/linux-node/README.md](deploy/linux-node/README.md) | [deploy/linux-node/README.zh-CN.md](deploy/linux-node/README.zh-CN.md) |
| **Google Sign-In (13 Services)** | [docs/en/google-sign-in.md](docs/en/google-sign-in.md) | [docs/zh-CN/google-sign-in.md](docs/zh-CN/google-sign-in.md) |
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

Contributions of all kinds — bug reports, desktop features, docs improvements, and community plugins — are warmly welcome!

- Read **[CONTRIBUTING.md](CONTRIBUTING.md)** for dev setup, verification commands, and plugin guidelines.
- Read **[SECURITY.md](SECURITY.md)** for our cryptographic trust model and private vulnerability reporting.
- ⭐ If **hsocial** turns your devices into a calmer AI team, consider giving the repo a **Star**!

---

## 📄 License & Acknowledgments

Copyright © 2026 **honestTai-studio**.

Licensed under the **[MIT License](LICENSE)**. Commercial use, modification, and distribution are permitted under the terms of the MIT License.

Third-party attributions (including model provider presets and card design inspired by [CC Switch](https://github.com/farion1231/cc-switch) under MIT) are listed in [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md). See [Code signing policy](CODE_SIGNING_POLICY.md) for release signing & verification details.
