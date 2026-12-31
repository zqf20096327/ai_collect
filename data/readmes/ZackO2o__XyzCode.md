<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./docs/assets/logo-dark.png" />
  <source media="(prefers-color-scheme: light)" srcset="./docs/assets/logo-light.png" />
  <img src="./docs/assets/logo-light.png" alt="XyzCode Logo" width="88" />
</picture>

# XyzCode

### One **9.5 MB** Pure-Rust Native AI Focus Workbench — Zero Electron, Zero Node, Zero Bloat.

**Always-On Background Steward · Focus Approval Cockpit (L2) · 6-Level Thinking Effort · Direct Workspace / Full-Access Permissions · 27 Professions · Desktop Digital Egg Companion**

<p>
  <strong>English</strong> ·
  <a href="./docs/i18n/README.zh-CN.md">简体中文</a> ·
  <a href="./docs/i18n/README.zh-TW.md">繁體中文</a> ·
  <a href="./docs/i18n/README.ja.md">日本語</a> ·
  <a href="./docs/i18n/README.ko.md">한국어</a>
</p>

<p>
  <a href="https://github.com/ZackO2o/XyzCode/releases/latest"><img src="https://img.shields.io/badge/Release-v1.0.0-0D9488?style=flat-square" alt="Release v1.0.0" /></a>
  <img src="https://img.shields.io/badge/Binary-9.58%20MB%20Native-10B981?style=flat-square" alt="Binary 9.58 MB" />
  <img src="https://img.shields.io/badge/100%25-Pure%20Rust-DEA584?style=flat-square&logo=rust" alt="100% Pure Rust" />
  <img src="https://img.shields.io/badge/OS-Windows%20%7C%20macOS%20%7C%20Linux-3B82F6?style=flat-square" alt="Multi-OS" />
  <img src="https://img.shields.io/badge/Tests-94%2F94%20Pass%20(0%20Warnings)-16A34A?style=flat-square" alt="Tests 94/94" />
  <a href="./LICENSE"><img src="https://img.shields.io/badge/License-MIT-64748B?style=flat-square" alt="MIT License" /></a>
</p>

<p>
  <a href="https://github.com/ZackO2o/XyzCode/releases/latest"><strong>⬇ Download Prebuilt Binaries</strong></a> ·
  <a href="#-at-a-glance-benchmarks">Benchmarks</a> ·
  <a href="#-visual-tour">Visual Tour</a> ·
  <a href="#-architecture">Architecture</a> ·
  <a href="./BUILDING.md">Build From Source</a>
</p>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./docs/assets/hero-main-dark.png" />
  <source media="(prefers-color-scheme: light)" srcset="./docs/assets/hero-main-light.png" />
  <img src="./docs/assets/hero-main-light.png" alt="XyzCode Native GPU Workbench" width="100%" />
</picture>

<sub>Automatic Light (Clear Porcelain) & Dark (Glacier Night) themes with adaptive hatching-egg brand mark.</sub>

</div>

---

## Why XyzCode?

Modern AI coding and productivity apps ship **400–600 MB Electron bundles** that burn gigabytes of RAM just to render a chat box — while still forcing you to babysit every single terminal step or blindly approve giant diffs.

**XyzCode** is built from scratch in **100% Pure Rust (`egui` GPU + `tokio` + embedded SQLite WAL/FTS5 + pure-Rust Git Worktree engine)** with zero Electron, zero Node.js, and zero Python runtime dependencies:

- **Ultra-lightweight & snappy**: **9.58 MB** GUI binary (`5.88 MB` CLI, **7.73 MB** full portable zip), **0 idle repaint loops**, and a lock-free revision-keyed frame cache (`0 SQLite queries/frame` when idle or typing).
- **Focus Approval Cockpit (L2)**: Background Steward agents work silently inside isolated Git Worktrees and surface only concise pyramid decision cards (`<= 450 chars`) with **inline colored Worktree Diff drawers**, **keyboard approval flow (`J/K/D/Y/R`)**, and a **15-second Undo Merge safety net**.
- **Precision controls right in the dialog bar**: Pick your **Model**, **6-level custom Thinking Intensity** (`Off / Auto / Low / Medium / High / Max`), and **Execution Permission Scope** (`Workspace Default / Full Access / Read-Only`) in one click — with live **TPS, Context %, Cache Hit %, and step budget** visible at the bottom.
- **Beyond coding — 27 Professions**: Automatically adapts workspaces, domain vocabulary builders, and deliverable linters for Software Engineering, **AI Video Production (Anchor Bible + Kling/Runway/Sora/Jimeng dialects + `.srt`/`.csv` export)**, Legal Redline Review, Finance, Product, Design, and more.

---

## 📊 At-a-Glance Benchmarks

| Dimension | **XyzCode v1.0 (Pure Rust)** | Typical Electron AI IDE | Pure CLI Agent |
| :--- | :--- | :--- | :--- |
| **Desktop App Binary** | **9.58 MB** (`7.73 MB` zipped w/ CLI) | 350 – 600 MB | 20 – 80 MB (no GUI) |
| **Runtime Dependencies** | **Zero** (single native binary) | Chromium + Node.js | Node / Python runtime |
| **Idle Render & DB Overhead** | **0 FPS idle · 0 SQLite queries/frame** | Continuous renderer IPC | Terminal polling |
| **Source Codebase** | **103 `.rs` files · 70,516 LOC** (100% Rust) | Mixed TS/JS/C++ | Mixed TS/Python |
| **Quality Gate** | **94 / 94 Tests · 0 Compiler Warnings** | Varies | Varies |
| **Parallel Isolation** | **Native Git Worktree + Port Deconfliction** | Manual branches | Single working dir |
| **Approval Safety Net** | **Inline Worktree Diff + 15s Undo Merge** | Blind apply / manual git | Manual `git reset` |
| **Thinking & Permissions** | **6-Level Thinking + Workspace / Full / RO** | Buried in settings | CLI flags only |
| **Local Privacy & Secrets** | **PBKDF2 + Encrypt-then-MAC `secrets.vault`** | Plain `.env` / cloud sync | Plain env vars |
| **Supported Platforms** | **Win x64 · macOS ARM64/x64 · Linux x64/ARM64** | Win / macOS / Linux | Win / macOS / Linux |

---

## 🎨 Visual Tour

### 1. Calm Main Workbench — Model, 6-Level Thinking & Permission Picker in One Bar

Directly below the input box: switch **Model / Local CLI**, tune **Thinking Intensity (`Off / Auto / Low / Medium / High / Max`)**, and toggle **Permissions (`Workspace Default / Full Access / Read-Only`)** — while live `tok/s`, context occupancy, and execution parameters stay visible at a glance.

<table>
  <tr>
    <td width="50%"><img src="./docs/assets/hero-main-light.png" alt="Clear Porcelain Light Theme" /></td>
    <td width="50%"><img src="./docs/assets/hero-main-dark.png" alt="Glacier Night Dark Theme" /></td>
  </tr>
  <tr>
    <td align="center"><strong>Clear Porcelain (Light)</strong></td>
    <td align="center"><strong>Glacier Night (Dark)</strong></td>
  </tr>
</table>

---

### 2. Focus Approval Cockpit (L2) — Never Blind-Approve Again

Background Steward workers run in isolated Git Worktrees and deliver verified L2 cards straight to the top of the Cockpit. Expand **inline real Worktree Diffs** (`D`), approve (`Y`) with a **15-second Undo Merge safety net**, send back for escalated rework (`R`), or handle high-stakes blocks & budget fuse grants without touching the mouse.

<table>
  <tr>
    <td width="50%"><img src="./docs/assets/cockpit-l2-diff-light.png" alt="Focus Cockpit L2 Inline Diff Light" /></td>
    <td width="50%"><img src="./docs/assets/cockpit-l2-diff-dark.png" alt="Focus Cockpit L2 Inline Diff Dark" /></td>
  </tr>
  <tr>
    <td align="center"><strong>Inline Worktree Diff & Keyboard Approval (Light)</strong></td>
    <td align="center"><strong>Inline Worktree Diff & Keyboard Approval (Dark)</strong></td>
  </tr>
</table>

---

### 3. Structured Agent Output, Split Syntax Diff & Zero-Pollution `/side`

Full streaming reasoning drawer, live `update_steps` progress checklists, independent `create_artifact` document cards, copyable code blocks, clickable `file:line` source jumps, **per-turn exact regenerate & inline edit-resend**, **1-click clean Markdown/HTML executive report export**, and a draggable line-numbered Diff split pane with hunk staging & line annotations.

<p align="center">
  <img src="./docs/assets/chat-split-diff.png" alt="Structured Output and Split Diff Pane" width="100%" />
</p>

---

### 4. 27 Professions & Flagship AI Video Production Workbench

Switch seamlessly across **27 specialized professions** (Engineering, AI Video Director, Legal, Finance, Product, Design, Academic, Consulting, etc.). Each profession unlocks tailored **Pro Vocabulary Building Blocks**, **Anchor Bible consistency locks**, target model dialects (Kling / Jimeng / Runway / Sora), **0-Token deliverable linters**, and 1-click `.srt` / `.csv` / batch prompt exports.

<p align="center">
  <img src="./docs/assets/ai-video-studio.png" alt="AI Video Production Workbench and Pro Vocabulary" width="100%" />
</p>

---

### 5. Desktop Floating Digital Egg — Companion Meets Zero-Interruption Steward Radar

A collectible 10-family, 240-species handcrafted digital egg that floats in your desktop corner (or inside the window, or turned off anytime). Beyond evolution paths, pasture play, and focus timers, it doubles as your **live L2 Steward Radar**: when a background task passes verification or hits a high-stakes guardrail, the egg surfaces a 1-click approval / jump-to-Diff popover right over other apps.

<p align="center">
  <img src="./docs/assets/floating-egg-radar.png" alt="Floating Digital Egg Steward Radar" width="100%" />
</p>

---

## 🏗 Architecture

```mermaid
flowchart LR
  UI["Native GPU UI (egui 60fps)<br/>Lock-Free UiFrameCache · 0 Idle SQLite"] --> ORCH["FocusOrchestrator (Pure Rust)"]
  ORCH --> CHAT["Steward / Direct Stream<br/>6-Level Thinking · /side · Steer"]
  ORCH --> WORK["Isolated Git Worktree Pool<br/>Port Deconflict · 4-Stage Verify"]
  WORK --> L2["Focus Cockpit (L2)<br/>Inline Diff · 15s Undo Merge"]
  ORCH --> BRAIN["Epistemic Memory & Context Bank<br/>SQLite WAL + FTS5 + 4-Way RRF"]
  ORCH --> SEC["Security & Protocol Layer<br/>PBKDF2 secrets.vault · Dual MCP"]
  ORCH --> PET["Floating Egg Radar & 14-Channel Notify<br/>GitHub 7D Triage · Wellness Guard"]
```

---

## ✨ Full Feature Matrix

<details>
<summary><strong>Click to expand all 6 capability pillars (27 Professions · 9 Cognitive Lenses · GitHub Radar · Dual MCP · Plugin Marketplace)</strong></summary>

1. **Zero-Friction Startup & Multi-Provider Engine**
   - Auto-detects local environment API keys (`DEEPSEEK_API_KEY`, `OPENAI_API_KEY`, `MINIMAX_API_KEY`, `GEMINI_API_KEY`, etc.) and installed local CLI drivers (`claude`, `codex`, `gemini`, `dsh`, `opencode`, `ollama`).
   - Preserves your draft prompt if you hit Enter before adding a key, auto-sending once connected.
   - Automatic HTTP 400 / 422 compatibility downgrade when upstream gateways reject optional `reasoning_effort` / `stream_options` fields.
2. **Context Bank & Epistemic Long-Term Memory Brain**
   - `#shortcut` instant recall, `{{variable}}` template slots, L0 lossless distillation, 5-version history rollback, and 0-token habit phrase discovery.
   - 4-Way RRF hybrid retrieval (semantic + FTS5 BM25 + entity graph + temporal decay), 45 anti-poisoning rules, Living Pages auto-sync, and lossless retraction/restore.
3. **Task Oracle, Arena & Boomerang Pipelines**
   - 0-Token pre-flight ETA, token cost, pass-rate, and risk prediction before dispatching workers.
   - Speculative `Step +1 / +2` conditional combo queue (`OnSuccess` / `OnFailFallback`).
   - Multi-Model parallel **Arena** (2 isolated Worktrees side-by-side) and **Boomerang** role-locked handoff pipelines (`Arch → Code → Review`).
4. **9 Timeless Cognitive Lenses & Personal Compound Handbook**
   - Selectable directly in the chat bar: First Principles, Feynman Technique, Occam's Razor, Pyramid Principle, 80/20, MVP, Blind Cross-Review, Rule Ablation, and Compound Principles.
5. **GitHub 7-Dimension Overlooked Radar & 14-Channel Notifications**
   - Triages overlooked Issues & PRs across 7 risk dimensions with noise folding, snooze, and `user:@me` account-wide scanning.
   - Quiet-hours policy + high-stakes override across in-app inbox, OS native notifications (Windows / macOS / Linux), and 14 webhook/bot channels.
6. **Universal Plugin Marketplace, Encrypted Vault & Bidirectional MCP**
   - Compatible with MCP (`mcpServers` JSON), `plugin.json`, `SKILL.md`, and VSIX with mandatory pre-install security risk audits for unverified community plugins.
   - Encrypted `secrets.vault` (PBKDF2-HMAC-SHA256 + Encrypt-then-MAC), static least-privilege `$XYZ_SECRET_*` shell injection, and a local Unified API & MCP Gateway (OFF by default, CSRF Origin guard, scoped SHA-256 tokens).

</details>

---

## 🚀 Quick Start & Multi-OS Downloads

### Download Prebuilt Release (`v1.0.0`)

Grab the native package for your OS from [**GitHub Releases**](https://github.com/ZackO2o/XyzCode/releases/latest):

| OS | Architecture | Package | Includes |
| :--- | :--- | :--- | :--- |
| **Windows** | x64 (`x86_64`) | `XyzCode-v1.0.0-windows-x64.zip` (**7.73 MB**) | `xyzcode-studio.exe` + `xyzcode.exe` |
| **macOS** | Apple Silicon (`arm64`) | `XyzCode-v1.0.0-macos-arm64.dmg` | `XyzCode.app` + `xyzcode` CLI |
| **macOS** | Intel (`x64`) | `XyzCode-v1.0.0-macos-x64.dmg` | `XyzCode.app` + `xyzcode` CLI |
| **Linux** | x64 (`x86_64`) | `XyzCode-v1.0.0-linux-x64.tar.gz` | `xyzcode-studio` + `xyzcode` + `.desktop` + `install.sh` |
| **Linux** | ARM64 (`aarch64`) | `XyzCode-v1.0.0-linux-arm64.tar.gz` | `xyzcode-studio` + `xyzcode` + `.desktop` + `install.sh` |

### Build From Source (Pure Rust)

```bash
git clone https://github.com/ZackO2o/XyzCode.git
cd XyzCode

# Run all 96 workspace unit & live E2E tests (zero warnings)
RUSTFLAGS="-D warnings" cargo test --workspace

# Build optimized LTO native binaries (~9.5 MB GUI + ~5.8 MB CLI)
cargo build --release --bin xyzcode-studio --bin xyzcode
```

See [BUILDING.md](./BUILDING.md) for per-OS native packaging (`package-windows.ps1`, `package-macos.sh`, `package-linux.sh`).

### Power Keyboard Shortcuts

| Shortcut | Action |
| :--- | :--- |
| `Ctrl/Cmd + P` | Global Command Palette (supports Chinese, English & Pinyin initials like `pb` / `key` / `hb`) |
| `Ctrl/Cmd + K` | Dispatch Isolated Background Worker / Dual-Model Arena |
| `Ctrl/Cmd + \` | Toggle Split Syntax-Highlighted Diff & Hybrid Review Pane |
| `Ctrl/Cmd + J` | Switch Left Pane: Chat ↔ Native Block Terminal |
| `J / K / D / Y / R` | Focus Cockpit Keyboard Approval: Navigate · Expand Diff · Approve · Rework |
| `Esc` | Layered dismiss (Modal → Popover → Safely stop live generation) |

---

## 🤝 Collaborators & Contributors

XyzCode is built in the open — PRs, issues, and ideas are always welcome!

<table>
  <tr>
    <td align="center">
      <a href="https://github.com/ZackO2o">
        <img src="https://github.com/ZackO2o.png?size=72" width="72" height="72" alt="ZackO2o" /><br />
        <sub><b>ZackO2o</b></sub>
      </a><br />
      <sub>Creator &amp; Maintainer</sub>
    </td>
    <td align="center">
      <a href="https://github.com/5JXZY">
        <img src="https://github.com/5JXZY.png?size=72" width="72" height="72" alt="5JXZY" /><br />
        <sub><b>5JXZY</b></sub>
      </a><br />
      <sub>Collaborator · <code>agy</code> CLI Driver</sub>
    </td>
  </tr>
</table>

<a href="https://github.com/ZackO2o/XyzCode/graphs/contributors">
  <img src="https://contrib.rocks/image?repo=ZackO2o/XyzCode" alt="XyzCode Contributors" />
</a>

Want to build together? Open an [Issue](https://github.com/ZackO2o/XyzCode/issues) or submit a [Pull Request](https://github.com/ZackO2o/XyzCode/pulls) — every clean PR is reviewed quickly!

---

## 📄 License & Originality

Copyright (c) 2026 **XyzCode**. Released under the [MIT License](./LICENSE).
100% original pure-Rust implementation with zero third-party script runtimes.
