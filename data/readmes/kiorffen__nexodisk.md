<p align="center">
  <img src="./public/logo.png" width="110" height="110" alt="NexoDisk Logo" />
</p>

<h1 align="center">NexoDisk</h1>

<p align="center">
  <strong>A featherweight, transparent macOS disk space analyzer &amp; AI-assisted safe cleaner.</strong>
</p>

<p align="center">
  Built with <strong>Tauri v2 (Rust)</strong> · <strong>React 19</strong> · <strong>TypeScript</strong> · <strong>Tailwind CSS v4</strong>
</p>

<p align="center">
  <strong>English</strong> | <a href="./README.zh-CN.md">简体中文</a>
</p>

<p align="center">
  <a href="https://github.com/kiorffen/nexodisk/releases"><img src="https://img.shields.io/github/v/release/kiorffen/nexodisk?style=flat-square&color=38bdf8" alt="Release" /></a>
  <img src="https://img.shields.io/badge/macOS%20DMG-2.53%20MiB-34d399?style=flat-square" alt="Bundle Size" />
  <img src="https://img.shields.io/badge/APFS%20Scan-~1.3s-2dd4bf?style=flat-square" alt="APFS Scan Speed" />
  <img src="https://img.shields.io/badge/AI%20Analysis-BYOK%20Optional-a78bfa?style=flat-square" alt="AI BYOK" />
  <img src="https://img.shields.io/badge/Tauri%20v2-Rust-f97316?style=flat-square" alt="Tauri v2" />
  <a href="./LICENSE"><img src="https://img.shields.io/badge/License-MIT-60a5fa?style=flat-square" alt="MIT License" /></a>
</p>

---

## Why NexoDisk?

Existing macOS disk tools tend to split into two extremes:
- **Pure disk visualizers** (DaisyDisk, OmniDiskSweeper, GrandPerspective) show *where* space went, but leave you guessing whether deleting a folder inside `~/Library/Application Support`, `~/Library/Developer`, or `~/.cache` will break your apps or lose data.
- **Black-box commercial cleaners** (CleanMyMac, etc.) are heavy, expensive, and opaque—especially around developer & AI heavyweights like Xcode DerivedData, stale `node_modules` / Rust `target/`, Docker sparse disks, Ollama / HuggingFace weights, and WeChat/Lark caches.

**NexoDisk combines both worlds in a 2.53 MiB native macOS bundle**: a blazing-fast Rust APFS scanner paired with an **explainable 3-tier safety rules engine** and **optional BYOK AI deep analysis**—so you always know *what* a folder is, *what happens if you delete it*, and *whether it rebuilds automatically* before moving anything to Trash.

| Metric | **NexoDisk (Tauri v2 + Rust)** | Traditional Visualizers | Black-box Commercial Cleaners |
| :--- | :--- | :--- | :--- |
| **macOS DMG Size** | **~2.53 MiB** (`.app` ~4.45 MiB) | ~15 – 40 MiB | ~120 – 250+ MiB |
| **APFS Physical Block Accuracy** | `st_blocks * 512` + iCloud dataless skip | Varies | Opaque |
| **Explainable Safety Ratings** | **3-Tier (Safe / Review / Protected)** + Impact Guide | Size only | Black-box checkboxes |
| **AI Deep Inspection (BYOK)** | OpenAI / DeepSeek / Gemini / Claude / Qwen / Ollama | None | None |
| **Safety Floor** | **macOS Trash by default** + hardcoded system allowlist | Manual | Permanent delete risk |
| **Price & License** | **100% Free & Open Source (MIT)** | Paid | Paid subscription |

---

## Quick Install (macOS Apple Silicon)

### Option 1: One-Line Installer (Recommended — No Gatekeeper Warning)
Automatically downloads the latest DMG from GitHub Releases, installs `NexoDisk.app` to `/Applications`, and clears the macOS browser quarantine flag:

```bash
curl -fsSL https://raw.githubusercontent.com/kiorffen/nexodisk/main/install.sh | bash
```

### Option 2: Manual DMG Download
1. Download the latest `NexoDisk_*_aarch64.dmg` from [GitHub Releases](https://github.com/kiorffen/nexodisk/releases/latest) and drag **NexoDisk** into **Applications**.
2. Because this open-source build is not notarized with a paid Apple Developer certificate, macOS may show **"NexoDisk is damaged and can't be opened"** when downloaded via a browser. Run once in Terminal to clear the quarantine flag permanently:
   ```bash
   xattr -cr /Applications/NexoDisk.app
   ```

---

## Core Highlights

### 1. High-Speed Rust APFS Physical Scanner
- **True Physical Size (`st_blocks * 512`)**: Avoids inflated logical sizes from APFS sparse files (such as `Docker.raw`).
- **iCloud Dataless Protection**: Detects macOS `SF_DATALESS` flags so cloud-only placeholders are counted as `0 B` locally and never accidentally triggered to download.
- **Hard-Link Deduplication & Snapshot Awareness**: Deduplicates `(st_dev, st_ino)` hard links and runs read-only `tmutil listlocalsnapshots /` detection so you know why free space might stay unchanged after deletions.
- **Single-Pass Parallel Engine**: Scans 175,000+ files in ~1.3s with live progress modal and instant **Cancel Scan** support. Works seamlessly on both your boot volume (`Macintosh HD`) and external APFS drives (`/Volumes/*`) or any custom folder.

### 2. Explainable 3-Tier Safety Rules (25+ macOS Hotspots) + Home Fallback Scan
Every scanned item is classified with plain-language explanations (**What it is / Delete impact / Auto-rebuildable / Suggested CLI command**):
- **Safe to Clean (Green)**: App & browser caches (`~/Library/Caches`), **SwiftPM download cache** (`org.swift.swiftpm`, counted separately with zero double-counting), Xcode `DerivedData` & `iOS DeviceSupport`, `pnpm` / `npm` / `bun` / `Cargo` / `Gradle` (`caches` & `wrapper`) / `Maven` / `Go` caches, leftover `.dmg`/`.pkg`/`.xip` installers in `~/Downloads`, system/app logs, and dormant project `node_modules` / `target` directories untouched for 30+ days.
- **Review Carefully (Amber)**: Local AI model weights (`~/.ollama/models`, `~/.cache/huggingface`, `~/.lmstudio/models`), AI CLI homes (`~/.codex`, `~/.claude`, `~/.gemini`), `~/.swiftpm`, Docker virtual disk data (with one-click copy `docker system prune -a`), iOS Simulators, WeChat/Lark/Telegram media caches, large unrecognized `~/Library/Application Support` directories, and **home directory fallback scan** catching any oversized folder or dotfile directly under `~/` (default ≥ 150 MB, symlinks skipped).
- **Hardcoded System Protection (Red)**: `/System`, `/usr`, `/Applications`, `~/.ssh`, `~/.gnupg`, `~/Library/Keychains`, `Photos Library`, and home root folders are strictly locked in the Rust backend and can never be deleted—even if an external AI verdict says otherwise.

### 3. Installed Apps Manager & Last-Opened Insights
- **True Total Footprint**: Scans `/Applications` & `~/Applications`, showing a dual-color breakdown of **App Bundle** vs **Related Data** (`Caches` / `HTTPStorages` / `Application Support` / `Containers`).
- **Accurate Last-Opened Timestamps**: Batch-queries macOS Spotlight (`mdls -plist kMDItemLastUsedDate`) in milliseconds to surface dormant (**>90 days unused**) and **never-opened** apps.
- **Cache-Only or Full Uninstall**: Pick individual components to clear only caches or move the app bundle together with its leftovers safely to Trash (with confirmation).

### 4. Optional AI Deep Scan (Bring Your Own API Key)
Local scanning works 100% offline with zero configuration. When you encounter unfamiliar directories in `Application Support` or external drives, optionally plug in your own API key (`⌘,`) to unlock **Batch AI Scan** and **Single-Item AI Inspect**:
- **Multi-Provider Presets**: One-click presets for **OpenAI**, **DeepSeek**, **Google Gemini**, **Anthropic Claude**, **Qwen (DashScope)**, **OpenRouter**, **Local Ollama (100% offline)**, and custom compatible endpoints, with built-in **Test Connection** latency check.
- **Strict Zero-Content Privacy**: Only sends sanitized metadata (masked paths with `~/` replacing your username, folder names, physical sizes, file counts, last-modified days, and top child names). **File contents are never read or uploaded.**
- **Upgrade-Safe Persistence**: Settings and API keys are stored independently at `~/Library/Application Support/nexodisk/settings.json` with automatic schema fallback—upgrading `NexoDisk.app` never wipes your configuration.

### 5. Crafted Matte UI & Seamless macOS Workflow
- **3-Pane Explainable Workbench**: Minimal sidebar views + fixed-height jitter-free list with drill-down + always-on Safety Inspector.
- **Zero-Jitter Progress & Permission Guide**: Frosted centered scan progress modal with instant cancel, plus a 2-step drag-and-drop **Full Disk Access** guide that locates `NexoDisk.app` in Finder for effortless setup.
- **Safe Trash & Tool Handoff**: Every deletion routes through native macOS Trash (`trash` crate) with a two-step confirmation dialog; jump directly to **Finder** or **NexoTerm / Terminal** from any entry.
- **6 Curated Matte Themes**: Shares the same glare-free visual DNA as [NexoTerm](https://github.com/kiorffen/nexoterm) (*Midnight Aurora*, *Obsidian Emerald*, *Solarized Dark*, *Tokyo Night*, *Catppuccin Mocha*, *Daylight Paper*).

---

## Screenshots

### 3-Pane Smart Workbench & Explainable Safety Inspector (Midnight Aurora)
<p align="center">
  <img src="./docs/screenshots/workspace-overview.png" alt="NexoDisk Smart Workbench & Safety Inspector" width="92%" />
</p>

### AI Deep Inspection for Unknown Directories (BYOK · Metadata-Only)
<p align="center">
  <img src="./docs/screenshots/ai-inspection.png" alt="NexoDisk AI Deep Inspection" width="92%" />
</p>

### Multi-Provider AI & API Key Configuration (`⌘,`)
<p align="center">
  <img src="./docs/screenshots/settings-ai.png" alt="NexoDisk AI Settings & API Key Presets" width="92%" />
</p>

### 6 Curated Matte Themes Shared with NexoTerm (Solarized Dark)
<p align="center">
  <img src="./docs/screenshots/settings-themes.png" alt="NexoDisk Matte Themes & Solarized Dark" width="92%" />
</p>

---

## Project Architecture

```text
nexodisk/
├── assets/                   # Glare-free vector logo source (Sector Slice) & 1024px transparent PNG
├── docs/                     # Architecture & design decision records (ARCHITECTURE_NOTES.md)
├── src/                      # React 19 + TypeScript + Tailwind CSS v4 frontend
│   ├── components/           # TitleBar / SidebarNav / EntryList / InspectorPanel / AppsList / AppInspectorPanel / BottomBar / SettingsModal / AuthGuideModal
│   ├── store/                # Zustand state management (scan, drill-down, AI verdicts, trash queue)
│   ├── themes/               # 6 matte themes synchronized with NexoTerm
│   ├── types/                # Strongly-typed IPC & AI provider preset definitions
│   └── utils/                # Byte formatters & risk styling helpers
└── src-tauri/                # Rust (Tauri v2) native backend
    └── src/
        ├── scanner.rs        # Single-pass APFS physical block scanner, home fallback scan, iCloud skip, cancel token
        ├── apps.rs           # Installed apps scanner with Spotlight kMDItemLastUsedDate & related data matcher
        ├── rules.rs          # 25+ macOS rules & hardcoded system protection allowlist
        ├── cleaner.rs        # Safe macOS Trash deletion, Finder/NexoTerm handoff, runtime env detection
        ├── ai.rs             # OpenAI & Anthropic protocol client with zero-content metadata sanitization
        ├── settings.rs       # Atomic settings persistence with legacy path auto-migration
        └── models.rs         # Shared serde data models
```

---

## Local Development & Build

### Prerequisites
- macOS 13+ (Apple Silicon recommended)
- Node.js 20+ & npm
- Rust toolchain (`rustup` / `cargo`)

### Commands

```bash
git clone https://github.com/kiorffen/nexodisk.git
cd nexodisk
npm install

# Run desktop app in development mode
npm run tauri:dev

# Run Rust scanner unit tests
cd src-tauri && cargo test -- --nocapture

# Build production macOS .app & .dmg
npm run tauri:build
```

---

## Sister Project

Looking for a matching featherweight terminal with a built-in 20-in-1 developer toolbox and Sublime-style Hot-Exit editor? Check out **[NexoTerm](https://github.com/kiorffen/nexoterm)** — NexoDisk integrates natively with it via the "Open in Terminal" action.

---

## License

Released under the [MIT License](./LICENSE).
