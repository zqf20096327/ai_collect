# Antigravity Desk

[![CI & Release](https://github.com/shilinhwa-max/antigravity-desk/actions/workflows/release.yml/badge.svg)](https://github.com/shilinhwa-max/antigravity-desk/actions/workflows/release.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
![Platforms](https://img.shields.io/badge/Platforms-Windows%20%7C%20macOS%20%7C%20Linux-4f6ef7)

English | [简体中文](README.zh-CN.md)

**Antigravity Desk** is an open-source, cross-platform Electron desktop client for the Antigravity CLI (`agy`) and local `magpie` gateway, letting you run local coding agents using your own Gemini Web subscription quota with full multi-tasking, workspace tooling, and a clean adaptive UI.

---

## Features

- **In-App Gemini Web Sign-In**
  - Auto-opens on first launch when `gemini-web` is not connected.
  - Built-in isolated Electron login window that automatically captures required session cookies, plus incognito browser & manual Cookie paste fallbacks and one-click `magpie-gemini-web` plugin installation.
- **Parallel Multi-Task Execution**
  - Matches Gemini Web's concurrency capacity (`2 × N` concurrent sessions across `N` signed-in Google accounts) with independent per-session state, live task counters (`running/max`), and per-task stop controls.
  - Activity-based inactivity watchdog (resets on every stdout/stderr chunk so active long turns never spuriously time out).
- **Full Antigravity Workflow Parity**
  - `/` slash commands & installed Skills autocomplete, `@` file/folder/conversation mentions, image & file attachments (picker, drag-drop, clipboard image paste).
  - Rich Markdown rendering with one-click code block copy, expandable thinking blocks, tool call cards with diff previews, and full text selection + native right-click Copy/Select All across the entire conversation feed.
  - Collapsible right-hand Overview Panel (closed by default): Git Diff review, expandable File Tree, Built-in Terminal, and Plugins / MCP / Skills manager.
  - Inline conversation renaming (from sidebar `✎` or double-clicking the titlebar breadcrumb), full-text transcript search (`Ctrl/⌘ + K`), and Desk / CLI conversation history scopes.
- **Multi-Language & Adaptive Themes**
  - Defaults to **English (`en`)**, with live switching to **Simplified Chinese (`zh-CN`)** and **Japanese (`ja`)** in **Settings → General**.
  - **Light Studio** (default), **Dark Night**, and **Liquid Glass** themes, 6 accent colors, 6 preset wallpapers, and custom local wallpaper uploads.
- **Cross-Platform**
  - Supports **Windows**, **macOS** (Intel & Apple Silicon), and **Linux** (`AppImage`, `.deb`, `.tar.gz`).

---

## Downloads

Pre-built binaries are published on the [Releases](https://github.com/shilinhwa-max/antigravity-desk/releases) page:
- **Windows Out-of-the-Box (`*-Bundled-Portable.exe` / `*-Bundled-Setup.exe`)**: Includes bundled `agy.exe` and `magpie.exe` — double-click and sign in with Gemini Web to start immediately.
- **macOS (`.dmg` / `.zip`) & Linux (`.AppImage` / `.deb` / `.tar.gz`)**: Automated builds; install `agy` and `magpie` locally or bundle them in `vendor/`.

---

## Architecture

- [`src/main/`](src/main/) — Electron main process: `agy` parallel `Engine`, sidecar `magpie` gateway manager, `gemini-auth` isolated cookie capture, `workspace-tools` (Git/FS/MCP/Skills/CLI conversations), `terminal`, `store`, and main-process `i18n`.
- [`src/preload/preload.js`](src/preload/preload.js) — Context-isolated IPC bridge.
- [`src/renderer/`](src/renderer/) — Zero-framework vanilla JS/CSS frontend (`i18n.js`, `markdown.js`, `settings-modal.js`, `auth-modal.js`, `features.js`, `app.js`).

---

## Development Quick Start

### Prerequisites

- **Node.js 20+** and **npm**
- **`agy` CLI** installed on your machine (or placed in [`vendor/agy/`](vendor/agy/README.md))
- **`magpie`** installed on your machine (or placed in `vendor/magpie/`)

```bash
git clone https://github.com/shilinhwa-max/antigravity-desk.git
cd antigravity-desk
npm install
npm start
```

### Run Tests

```bash
# Unit tests (no Electron window or live quota required)
npm test

# Full Electron + Playwright E2E suite (requires local agy + magpie + signed-in account)
npm run test:e2e
```

---

## Packaging Multi-Platform Builds

Binaries in `vendor/agy/` and `vendor/magpie/` are gitignored; place the target platform's executables inside them before packaging if you want self-contained installers:

```bash
# Windows (NSIS Setup + Portable single-file .exe)
npm run dist:win

# macOS (DMG + ZIP for x64 & arm64 — run on macOS)
npm run dist:mac

# Linux (AppImage, .deb, .tar.gz — run on Linux)
npm run dist:linux

# Unpacked directory build for local smoke testing
npm run dist:dir
```

---

## Contributing

Contributions, bug reports, and new translations are welcome! See [CONTRIBUTING.md](CONTRIBUTING.md).

## License

[MIT](LICENSE)
