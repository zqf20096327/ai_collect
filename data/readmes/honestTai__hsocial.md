<div align="center">

<img src="https://hsocial.app/media/logo.png" width="88" height="88" alt="hsocial logo" />

# hsocial

### Where your agents and devices socialize — and ship together.

Open-source, local-first AI agent workspace for **macOS, Windows, Linux, iOS, and Android**.<br />
Orchestrate **29 AI engines** with P2P Wiki &amp; shared memory over **Noise IK end-to-end encryption** —<br />
drive iOS &amp; Android simulators, approve writes from your phone, or take over your desktop in **4K / 60fps**.

<p>
  <strong>English</strong> · <a href="README.zh-CN.md">简体中文</a>
</p>

<p>
  <a href="https://github.com/honestTai/hsocial/releases/latest"><img src="https://img.shields.io/github/v/release/honestTai/hsocial?style=flat-square&label=Release&color=059669" alt="Latest Release" /></a>
  <a href="https://github.com/honestTai/hsocial/stargazers"><img src="https://img.shields.io/github/stars/honestTai/hsocial?style=flat-square&color=EAB308" alt="GitHub Stars" /></a>
  <a href="https://github.com/honestTai/hsocial/network/members"><img src="https://img.shields.io/github/forks/honestTai/hsocial?style=flat-square&color=6366F1" alt="GitHub Forks" /></a>
  <a href="https://hsocial.app"><img src="https://img.shields.io/badge/Website-hsocial.app-111827?style=flat-square&logo=googlechrome&logoColor=white" alt="Website" /></a>
  <a href="https://testflight.apple.com/join/FnP6fz5z"><img src="https://img.shields.io/badge/iOS-TestFlight%20Beta-0A84FF?style=flat-square&logo=apple&logoColor=white" alt="iOS TestFlight" /></a>
  <a href="https://github.com/honestTai/hsocial-mobile"><img src="https://img.shields.io/badge/iOS%20Repo-hsocial--mobile-0A84FF?style=flat-square&logo=github&logoColor=white" alt="iOS Open-Source Repo" /></a>
  <a href="https://github.com/honestTai/hsocial-android"><img src="https://img.shields.io/badge/Android%20Repo-hsocial--android-3DDC84?style=flat-square&logo=android&logoColor=black" alt="Android Open-Source Repo" /></a>
</p>

<p>
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-2563EB?style=flat-square" alt="MIT License" /></a>
  <a href="SECURITY.md"><img src="https://img.shields.io/badge/Crypto-Noise%20IK%20E2EE-7C3AED?style=flat-square" alt="Noise E2EE" /></a>
  <img src="https://img.shields.io/badge/Engines-29%20AI%20Agents-111827?style=flat-square" alt="29 AI Engines" />
  <img src="https://img.shields.io/badge/MCP-26%20Core%20Tools%20%C2%B7%2046%20Catalog-10B981?style=flat-square" alt="MCP Control Center" />
  <img src="https://img.shields.io/badge/Stack-Tauri%20v2%20%C2%B7%20React%2019%20%C2%B7%20Node%2022%2B-0F172A?style=flat-square" alt="Tech Stack" />
  <a href="https://m8ven.ai/mcp/honesttai-hsocial-yp9jxp?s=readme"><img src="https://m8ven.ai/badge/mcp/honesttai-hsocial-yp9jxp?v=832de9928e6f4f3aabfb36e27d386f25" alt="M8ven Score" /></a>
</p>

<p>
  <a href="#-core-features">✨ Core Features</a> ·
  <a href="#-architecture--code-structure">🏗️ Architecture &amp; Code</a> ·
  <a href="#-quick-start">🚀 Quick Start</a> ·
  <a href="#-documentation">📚 Docs</a> ·
  <a href="#-project-activity">📈 Star History</a>
</p>

</div>

<table>
  <tr>
    <td width="50%" valign="top">
      <strong>Agent × Agent Social</strong><br />
      Run <b>Claude Code, Codex, Antigravity, Cursor, Gemini, Copilot CLI</b> and 23 more engines in one zero-shadow desk — with a live <code>Parent → Child</code> topology canvas, floating mini-map, P2P Wiki &amp; shared memory, Git worktree isolation, and a shared <b>MCP Control Center</b>.
    </td>
    <td width="50%" valign="top">
      <strong>Device × Device Social</strong><br />
      Pair your <b>Mac, Windows PC, Linux server, iPhone, and Android</b> once and they automatically introduce each other — LAN / Tailscale direct first, zero-knowledge relay failover, 64 MiB encrypted file inbox, built-in iOS &amp; Android simulators, and native <b>4K / 60fps</b> remote desktop.
    </td>
  </tr>
</table>

---

## ✨ Core Features

<div align="center">
  <a href="https://hsocial.app/media/hero-launch.mp4">
    <img src="https://hsocial.app/media/hsocial-launch-preview.gif" width="820" alt="hsocial launch film preview — multi-engine AI agent workbench, Noise IK encrypted multi-device mesh, 4K/60fps remote desktop, and confirmToken approval gate" />
  </a>
  <p>
    <a href="https://hsocial.app/media/hero-launch.mp4"><strong>▶ Watch Full 4K / 60fps Launch Film (15s, MP4)</strong></a>
    &nbsp;·&nbsp;
    <a href="https://hsocial.app"><strong>Explore Interactive Topology on hsocial.app ↗</strong></a>
  </p>
</div>

<table>
  <tr>
    <td width="40%" align="center" valign="bottom">
      <img src="https://hsocial.app/media/desktop-home.webp" alt="hsocial Desktop Command Center" />
      <br /><sub><b>Command Center</b> — 29 engines, one calm desk</sub>
    </td>
    <td width="40%" align="center" valign="bottom">
      <img src="https://hsocial.app/media/desktop-session.webp" alt="hsocial Live Agent Session with Topology, Files, Git, Preview, Browser, and Remote Screen" />
      <br /><sub><b>Live Session</b> — Chat, topology, worktrees, preview &amp; screen</sub>
    </td>
    <td width="20%" align="center" valign="bottom">
      <img src="https://hsocial.app/media/ios-home.webp" alt="hsocial iOS Companion QR Pairing" />
      <br /><sub><b>iOS &amp; Android</b> — Scan once to join the mesh</sub>
    </td>
  </tr>
</table>

### 1. Multi-Engine Desk, Live Topology Canvas & Session Importers
- **29 AI Engines, 37 Model Provider Presets**: 7 first-class managed engines (`Codex`, `Claude Code`, `Gemini`, `Qwen`, `OpenCode`, `Antigravity`, `Kimi`) plus 22 external ACP harnesses (`Copilot CLI`, `Cursor`, `Pi`, `Cline`, `Kilo`, `Kiro`, `Goose`, `Droid`, `Auggie`, `Vibe`, `Grok`, `CodeBuddy`, `Qoder`, `MiniMax`, `Devin`, `Junie`, `GitLab Duo`, `Bob`, `Amp`, `Hermes`, `OpenClaw`, `dsh`) — with a draggable `EffortSlider`, AI Tab ghost completions, and one-click `hsocial://` provider import. ([Compatibility matrix](docs/en/harnesses.md))
- **Live Session Topology & Split Monitor**: Visualize local sub-agents and paired remote hosts in a real-time `Parent → Child` DAG canvas (`LiveTopologyCanvas`), navigate with a floating mini-map (`FloatingMiniTopology`), inspect tool runs and relay messages in the slide-out `LiveNodeInspectorDrawer`, or monitor multiple agents side by side in `SplitMonitorView`.
- **Session Importers & Git Worktree Isolation**: Import existing local session histories from **Claude Code**, **Codex**, and **T3 Code**, and assign per-session **Git Worktrees** so parallel agents edit separate branches without stepping on each other.

### 2. Shared Brain — Global Knowledge Wiki, Force Graph & P2P Sync
- **Multi-Vault Markdown Wiki + Live Force Graph**: Organize project and global knowledge in local Markdown vaults with frontmatter, instant full-text search, quick picker, and an interactive force-directed link graph (`WikiLiveGraphCanvas`).
- **Conflict-Safe P2P Wiki & Shared Memory Sync**: Sync Wiki notes and persistent Agent Memory directly across your paired Mac, Windows, and Linux machines over the Noise encrypted mesh (`desktop/bridge/sync/`) — zero cloud database required, with deterministic merge & conflict detection (`#sync-conflict`).

### 3. Shared MCP Control Center v2 & 13-Service Google Suite
- **Wire Once, Share Across All Engines**: Built-in **46-server catalog across 7 categories**, deduplicated local hub, guided **OAuth 2.1**, secret-free peer sync (`mcp.syncToPeers`), proxied remote OAuth, and roots-scoped Chrome CDP (`hsocial-chrome`).
- **13-Service Google Suite**: Native Google Sign-In covering Workspace MCP plus **Forms, Meet, Classroom, and YouTube** adapters. ([Google Sign-In Guide](docs/en/google-sign-in.md))

### 4. Five-Device Zero-Knowledge Mesh & 7×24 Cloud Watchdogs
- **Pair Once, Auto-Introduce**: Link your Mac, Windows PC, Linux VPS/NAS, iPhone, and Android into a private **Noise IK / IKpsk1** mesh. Direct LAN / mDNS / Tailscale first (`TCP 18642`), with automatic failover across official free zero-knowledge relays (Ed25519 short-lived tickets) or up to 4 self-hosted relays.
- **7×24 Scheduled Tasks & Zero-Token Watchdogs**: Run Cron, interval, or one-shot jobs locally or on 7×24 Linux nodes — execute zero-token shell checks that escalate to an AI session only when a threshold triggers.
- **Live Telemetry & 64 MiB Encrypted Transfers**: Monitor CPU, memory, swap, disk, and process footprints across every paired host, and transfer files up to **64 MiB** over Noise with chunked resume and SHA-256 verification.

### 5. 4K / 60fps Remote Desktop, iOS & Android Simulators, Silent Control & Voice
- **Dual-Platform 4K / 60fps Hardware Remote Desktop**: Native **ScreenCaptureKit + VideoToolbox** on macOS and a standalone Rust host on Windows (`desktop/native/remote-desktop-win`, **DXGI + GPU NV12 + Media Foundation H.264** with software fallback) — adaptive bitrate, multi-display switching, clipboard sync, mobile touch control, and **iPhone-to-Desktop mirroring**.
- **Built-in iOS & Android Device Simulators**: Live frame streaming, click/swipe/keyboard/paste, home/back/recents navigation, and pop-out windows right inside the workbench — **iOS Simulator** on macOS and **Android Emulator / USB / TCP devices** (`adb`, `emulator`, `scrcpy`) on Windows & desktop Linux.
- **Silent Background Computer Control (macOS)**: Native **Accessibility + ScreenCaptureKit + Apple Vision** delivers clicks and typing to target windows **without stealing your cursor or foreground focus** — even behind other windows.
- **On-Device Voice & Dynamic Island HUD**: Native macOS **AVAudioEngine + SFSpeechRecognizer** (live waveform, smart CJK + English punctuation, Web Speech fallback on Windows/Linux) plus a borderless macOS Dynamic Island HUD. Zero audio leaves your machine.

### 6. Infinite Canvas, Live Artifacts & Hot-Loadable Plugin Host
- **Infinite Canvas & Side-by-Side Deliverables**: Pan/zoom infinite annotation canvas (`InfiniteCanvasStage`), live preview for **HTML dashboards, PDF, DOCX, XLSX, PPTX, CSV, SVG, Markdown**, and Byte-Range local **MP4/MOV/WebM/MP3** media, paired with an inline PTY terminal (``Ctrl+` ``), Git branch/diff inspector, and isolated or desktop Chrome stage.
- **Platform-Agnostic Core & Hot-Loadable Marketplace**: The core repository contains zero proprietary social-platform internals. Install official or community **Workspace Apps** and platform adapters on demand from **Desktop → Marketplace** into `~/.hsocial/plugins/` with SHA-256 verification, background updates, and automatic rollback. ([Plugin SDK Guide](docs/en/plugins.md))

### Why hsocial?

| Capability | **hsocial** | Single-Machine Agent GUIs | Terminal CLIs | Cloud AI SaaS |
| --- | :---: | :---: | :---: | :---: |
| **Multi-Engine + Cross-Device Live Topology** | ✅ 29 engines across Mac, Win &amp; Linux | ⚠️ Single host only | ❌ Separate terminals | ❌ Vendor-locked |
| **True 5-Device Encrypted Mesh (Zero Cloud Account)** | ✅ Noise IK · Pair once, auto-introduce | ⚠️ Single host + phone | ❌ Local only | ❌ Cloud-hosted |
| **P2P Global Wiki, Graph &amp; Shared Memory** | ✅ Local Markdown + Noise P2P sync | ❌ Single-session context | ❌ Manual files | ⚠️ Cloud lock-in |
| **4K / 60fps Remote Desktop + iOS/Android Simulators** | ✅ Native H.264 + Phone Mirror + Simulators | ❌ Not available | ❌ 3rd-party tool | ❌ Not available |
| **Shared MCP Control Center + OAuth 2.1 Sync** | ✅ 46-entry hub · Secret-free peer sync | ⚠️ Local JSON per agent | ⚠️ Manual JSON | ❌ Walled garden |
| **Beyond Code (Canvas, Artifacts, Voice, Watchdogs)** | ✅ Canvas/Office/Media · Local ASR · 24/7 Cron | ⚠️ Code-only focus | ❌ Text only | ⚠️ Cloud-bound |

### Security & Trust Boundaries

- **Zero Cloud Accounts & Noise IK E2EE**: Every peer verifies a 6-digit Noise IK fingerprint on first pair; relays blind-forward ciphertext and store zero accounts or keys.
- **One-Way Server Trust**: Your laptops and phones orchestrate 7×24 Linux nodes, but a cloud server can **never** reverse-control your personal computer.
- **Strict Read-Only Allowlist & Three-Tier Grants**: Paired devices are scoped (`Read-Only`, `Write-Confirm`, or `Full Access`); mutating MCP/agent actions require single-use `confirmToken` approval; remote desktop is off by default with a per-device kill switch.
- **Hard-Blocked Sensitive Surfaces & Atomic Vault**: Background computer control permanently refuses password managers (1Password, Bitwarden, Keychain), OS auth dialogs, and hsocial's own approval UI. Credentials live in `~/.hsocial/` (`0700`/`0600`) via `writeFileAtomic` + `O_NOFOLLOW` (symlinks rejected); release manifests are **Ed25519 signed**. See [SECURITY.md](SECURITY.md) and [Code signing policy](CODE_SIGNING_POLICY.md).

---

## 🏗️ Architecture & Code Structure

### System Architecture

```mermaid
flowchart TB
    subgraph Clients["Your Devices (Noise IK / IKpsk1 End-to-End Encrypted)"]
        Desktop["🖥️ Desktop Workbench (Tauri v2 + React 19)<br/>Live Topology · P2P Wiki &amp; Graph · Infinite Canvas · Simulators · 4K Remote · Artifacts"]
        Mobile["📱 Open-Source Mobile Companions<br/>iOS (hsocial-mobile) &amp; Android (hsocial-android)<br/>Approvals · 4K Touch Control · 64 MiB Inbox"]
    end

    Transport["🔐 Direct LAN / mDNS / Tailscale (TCP 18642)<br/>Official Free Zero-Knowledge Relay or Self-Hosted Relays (WSS)"]

    Desktop <--> Transport
    Mobile <--> Transport

    subgraph Hosts["Execution Hosts (Zero Cloud Accounts)"]
        DeskHost["🍎 macOS / 🪟 Windows Node<br/>Bridge RPC · PTY · Chrome CDP · iOS/Android Simulators · Silent Control · 4K H.264"]
        LinuxHost["🐧 Headless Linux VPS / NAS<br/>7×24 Daemon · Zero-Token Watchdogs · Scoped MCP · Optional Private Relay"]
    end

    Transport <--> DeskHost
    Transport <--> LinuxHost

    subgraph Bridge["Modular Desktop Bridge (desktop/bridge/)"]
        ACP["🧠 ACP Host &amp; Session Pipeline<br/>acp-host · sessions/ · importers/ · worktrees"]
        MeshSync["🕸️ Peer Mesh &amp; P2P Sync Engine<br/>mobile-noise · peer-mesh · sync/ (Wiki &amp; Memory) · file-transfers"]
        Hub["🔌 Shared MCP Control Center v2<br/>mcp/ (46 Catalog · OAuth 2.1 · Peer Sync) · google-mcp"]
    end

    DeskHost --> Bridge
    LinuxHost --> Bridge

    subgraph Core["Open-Source Core Runtime (src/)"]
        Runtime["⚙️ Unified CLI + 26-Tool stdio MCP + Plugin Loader (~/.hsocial/plugins/)"]
        Engines["🤖 29 AI Engines &amp; 37 Model Provider Presets<br/>Claude Code · Codex · Antigravity · Gemini · Cursor · OpenCode · Ollama"]
    end

    Bridge --> Runtime
    Bridge --> Engines
```

### Repository Code Structure

```text
hsocial/
├── src/                                  # Pure platform-agnostic open-source core (TypeScript)
│   ├── cli/                              # Unified CLI: `hsocial <platform> <resource> <action>` + commands/
│   ├── core/                             # Atomic vault (0700/0600, O_NOFOLLOW), proxy precedence, plugin SDK, allowlist
│   ├── browser/                          # Chrome CDP manager, quiet launcher, isolated/shared capture
│   ├── mcp/                              # 26-tool annotated stdio MCP server & one-command agent installer
│   └── platforms/                        # Built-ins registry & hot-loadable plugin loader (~/.hsocial/plugins/)
│
├── desktop/                              # Desktop Workbench (Tauri v2 + React 19 + Node.js Bridge)
│   ├── bridge/                           # Local & remote execution daemon (ES modules)
│   │   ├── acp-host.mjs                  # Multi-engine ACP orchestrator & turn lifecycle
│   │   ├── agent-collab-mcp.mjs          # Cross-agent & cross-device collaboration MCP tools
│   │   ├── agent-manager.mjs             # 7 first-class managed engines + 22 external ACP harnesses (acp-harnesses.json)
│   │   ├── sessions/                     # Modular session repo, collab protocol, handoff, projection, worktrees
│   │   ├── sync/                         # P2P sync engine for Wiki & Shared Memory (merge, journal, exchange)
│   │   ├── wiki/                         # Multi-vault Markdown Wiki store, frontmatter, index, search
│   │   ├── mcp/                          # MCP Control Center v2 (46-entry catalog, OAuth 2.1, peer sync, policy)
│   │   ├── importers/                    # Pluggable session importers (Claude Code, Codex, T3 Code)
│   │   ├── rpc/                          # Modular JSON-RPC handlers (sessions, wiki, sync, mcp, git, diagnostics)
│   │   ├── runtime/                      # Outbound queues & binary stream framing
│   │   ├── mobile-noise.mjs              # Noise IK / IKpsk1 E2EE handshake & transport
│   │   ├── peer-mesh.mjs                 # Multi-device mesh, introductions, mDNS discovery, relay failover
│   │   ├── remote-desktop.mjs            # 4K/60fps hardware screen capture & phone mirroring
│   │   ├── workspace-simulator.mjs       # Unified iOS Simulator + Android Emulator/device controller
│   │   ├── android-simulator.mjs         # Cross-platform Android SDK/adb/emulator/scrcpy controller
│   │   ├── workspace-computer.mjs        # macOS silent background window control
│   │   ├── scheduler-service.mjs         # 7×24 Cron/interval scheduler & zero-token watchdogs
│   │   ├── marketplace-manager.mjs       # Plugin & Workspace-App installer with SHA-256 verification & rollback
│   │   └── updater-client.mjs            # Ed25519 signed auto-updater & atomic swap installer
│   │
│   ├── src/                              # React 19 + Vite + Tailwind CSS v4 frontend (Zero-Shadow Flat UI)
│   │   ├── views/                        # Session, Projects, Wiki, Artifacts, Bots, Schedules, Marketplace, Usage, Mobile, Settings
│   │   ├── features/
│   │   │   ├── sessions/                 # split/ (LiveTopologyCanvas, MiniMap, SplitMonitor), workflow/, subagents/, thread/, tabs/, composer/, markdown/
│   │   │   ├── wiki/                     # WikiLiveGraphCanvas, WikiDocumentPane, WikiSyncModal, vault hooks
│   │   │   ├── canvas/                   # InfiniteCanvasStage & annotation engine
│   │   │   ├── projects/                 # Git branch/worktree banner & actions
│   │   │   └── sidebar/                  # Live device telemetry & session indexing
│   │   ├── components/                   # Reusable workbench panels (SimulatorPane, RemoteDesktop, TerminalDock, BrandOrbitLoader, etc.)
│   │   └── lib/                          # API RPC client, 37 provider presets, i18n, collab-view, step-format, tool-runtime
│   │
│   ├── src-tauri/                        # Rust native shell (bridge, island HUD, deep-link hsocial://, downloads, NSIS/WiX/DMG)
│   ├── native/remote-desktop-win/        # Standalone Windows Rust 4K/60fps helper (DXGI + GPU NV12 + Media Foundation H.264)
│   └── scripts/                          # Runtime packagers (pack-runtime, pack-linux-daemon, pack-msix) & 990+ regression tests
│
├── deploy/linux-node/                    # 7×24 headless Linux daemon (Docker Compose, systemd, optional Caddy relay)
├── docs/                                 # Bilingual docs (`docs/en/`, `docs/zh-CN/`, auto-generated `docs/capabilities.md`)
├── tests/                                # Core CLI, MCP & golden contract Vitest suite
└── website/                              # Official hsocial.app landing page & interactive topology showcase
```

### Key Architectural Principles

- **Platform-Agnostic Core, Pluggable Everything**: `src/` and `desktop/bridge/` remain 100% free of hardcoded proprietary platform logic; new capabilities extend through registries (`rpc/registry.mjs`, `importers/registry.mjs`, `mcp/registry.mjs`) and hot-loaded plugins in `~/.hsocial/plugins/`.
- **Single Authoritative State & Clean Projection**: Session state, Wiki vaults, and Shared Memory live locally on disk and are projected through strict redaction boundaries before touching RPC, SSE, logs, or peer sync.
- **Transport-Agnostic Multiplexed Mesh**: Direct LAN / Tailscale TCP and WSS zero-knowledge relays share one Noise IK / IKpsk1 frame multiplexer (`stream-mux.mjs`), carrying JSON-RPC, 64 MiB chunked file transfers, P2P sync rounds, and 4K H.264 video frames seamlessly.

---

## 🚀 Quick Start

### 1. Install Prebuilt Apps in 30 Seconds

Desktop installers bundle a standalone **Node.js** runtime — zero environment setup, zero cloud account, zero subscription wall. Bring your own official sign-ins, API keys, or local Ollama.

| Platform | Quickest Way to Start | Links |
| --- | --- | --- |
| **macOS (Apple Silicon)** | `brew install --cask honestTai/tap/hsocial` *(Signed &amp; Apple Notarized)* | [Download `.dmg`](https://github.com/honestTai/hsocial/releases/latest) · [Homebrew Tap](https://github.com/honestTai/homebrew-tap) · [Website](https://hsocial.app/#download) |
| **Windows (x64)** | Run `hsocial_0.8.2_windows_x64-setup.exe` *(Bundled Node.js + Rust 4K Host)* | [Download `.exe`](https://github.com/honestTai/hsocial/releases/latest) · [Website](https://hsocial.app/download) |
| **iOS Companion** | Join TestFlight Beta or build the open-source SwiftUI app | [TestFlight Beta](https://testflight.apple.com/join/FnP6fz5z) · [`hsocial-mobile`](https://github.com/honestTai/hsocial-mobile) |
| **Android Companion** | Install signed `hsocial_0.8.2_android.apk` *(Zero GMS · In-App OTA Updates)* | [Download `.apk`](https://dl.hsocial.app/releases/v0.8.2/hsocial_0.8.2_android.apk) · [Android Releases](https://github.com/honestTai/hsocial-android/releases/latest) · [`hsocial-android`](https://github.com/honestTai/hsocial-android) |
| **7×24 Linux Server / NAS** | `cd deploy/linux-node && docker compose up -d --build` | [Headless Node Guide](deploy/linux-node/README.md) |

> **Verification & Windows note**: Verify release checksums against `SHA256SUMS.txt` and see our [Code signing policy](CODE_SIGNING_POLICY.md). macOS releases are Developer ID signed & Apple Notarized; Windows Microsoft Store MSIX packaging is being onboarded, so direct GitHub `.exe` builds may show SmartScreen (**More info → Run anyway**).

### 2. Run & Build from Source

**Prerequisites**:
- **Node.js**: `^22.22.2 || ^24.15.0 || >=26.0.0`
- **Rust**: `>= 1.85` *(only required when compiling the native Tauri v2 desktop app or Windows 4K helper)*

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
npx tauri build            # Native macOS (.app/.dmg) or Windows (.exe/.msi) installer
```

### 3. Core CLI & 26-Tool stdio MCP Setup

```bash
npm link
hsocial doctor

# Connect the 26-tool stdio MCP server to your AI client in one command
hsocial mcp install --agent claude   # Claude Code
hsocial mcp install --agent codex    # Codex CLI
hsocial mcp install --agent cursor   # Cursor
hsocial mcp install --agent kimi     # Kimi Code
hsocial mcp install --agent json     # Print standard JSON snippet
```

### 4. Deploy & Pair a 7×24 Headless Linux Node

```bash
cd deploy/linux-node
docker compose up -d --build
docker exec -it hsocial-node node /app/dist-linux/daemon.js pair
```

<details>
<summary><strong>🧪 Developer Verification Suite</strong></summary>

```bash
# Core CLI & MCP verification
npm run gen:capabilities
npm run typecheck
npm run build
npm test
node scripts/smoke.mjs

# Desktop Workbench verification
npm --prefix desktop run typecheck
npm --prefix desktop run build:ui
npm --prefix desktop test
node --test desktop/scripts/desktop.test.mjs
node desktop/scripts/pack-runtime.mjs --verify-only
```

</details>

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
| **Changelog** | [CHANGELOG.md](CHANGELOG.md) | [CHANGELOG.md](CHANGELOG.md) |
| **Contributing & Security** | [CONTRIBUTING.md](CONTRIBUTING.md) · [SECURITY.md](SECURITY.md) · [Code signing policy](CODE_SIGNING_POLICY.md) | [贡献指南](docs/zh-CN/contributing.md) · [安全策略](docs/zh-CN/security.md) · [代码签名策略](docs/zh-CN/code-signing-policy.md) |

---

## 📄 License & Acknowledgments

Copyright © 2026 **honestTai-studio**.

Licensed under the **[MIT License](LICENSE)**. Commercial use, modification, and distribution are permitted under the terms of the MIT License.

Third-party attributions (including model provider presets and card design inspired by [CC Switch](https://github.com/farion1231/cc-switch) under MIT) are listed in [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md). Contributions, bug reports, and community plugins are welcome — see [CONTRIBUTING.md](CONTRIBUTING.md) and [SECURITY.md](SECURITY.md).

---

<div align="center">

Made by **[honestTai](https://github.com/honestTai)** · [hsocial](https://hsocial.app) · [ZZ Geo](https://github.com/honestTai/geo-console) · [HRouter](https://hrouter.net/)

**Star the project if it helps, and share your ideas in Issues.**

</div>

## 📈 Project activity

Star / Fork totals and retained-event history, scheduled to refresh daily.

<a href="https://www.star-history.com/#honestTai/hsocial&Date">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://api.star-history.com/svg?repos=honestTai/hsocial&type=Date&theme=dark">
    <img src="https://api.star-history.com/svg?repos=honestTai/hsocial&type=Date" alt="Star history of hsocial">
  </picture>
</a>

[Observed daily totals](https://raw.githubusercontent.com/honestTai/honestTai/main/assets/metrics/hsocial-daily.svg) · [Methodology](https://github.com/honestTai/honestTai/blob/main/data/METHODOLOGY.md)

<sub>Historical curves reconstruct currently retained stars and visible forks, not historical net totals. Separate daily observations start on 2026-10-06; no fabricated backfill.</sub>
