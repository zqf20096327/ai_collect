<div align="center">

<p>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/assets/logo-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="docs/assets/logo-light.svg" />
    <img src="docs/assets/logo-dark.svg" alt="pi desktop" width="178" height="52" />
  </picture>
</p>

**Pure, lightweight, native desktop client for Pi CLI**

[![CI](https://github.com/TseringYuu/pi-desktop/actions/workflows/ci.yml/badge.svg)](https://github.com/TseringYuu/pi-desktop/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Supports Pi CLI](https://img.shields.io/badge/Supports%20Pi%20CLI-v1.12.0-3b82f6.svg)](https://pi.dev)
[![Platform](https://img.shields.io/badge/Platform-macOS%20%7C%20Windows%20%7C%20Linux-1f2937.svg)](#download--install)

**English** · [简体中文](README.zh-CN.md) · [Website](https://pi-desktop.aiware.store)

</div>

`pi desktop` maps and reuses 100% of your local [Pi CLI](https://pi.dev) capabilities — configuration, sessions, models, MCP, Skills, prompt templates, and keybindings stay seamlessly shared with zero pollution to terminal `pi`, delivering a native desktop experience.

<p align="center">
  <img src="docs/assets/preview-en.png" alt="pi desktop dark full-window interface" width="100%" />
</p>

---

## Download & Install

- **macOS (Apple Silicon / Intel)**: Download the Developer ID signed & Apple-notarized `.dmg` installer (`.app.tar.gz` also provided) from [GitHub Releases](https://github.com/TseringYuu/pi-desktop/releases).
- **Windows (x64)**: Download the NSIS (`-setup.exe`) or MSI (`.msi`) installer from [GitHub Releases](https://github.com/TseringYuu/pi-desktop/releases) (unsigned build — if SmartScreen prompts, choose **More info → Run anyway**; verify with `SHA256SUMS.txt`).
- **Linux (x64)**: Download `.deb`, `.rpm`, or `.AppImage` from [GitHub Releases](https://github.com/TseringYuu/pi-desktop/releases) (verify with `SHA256SUMS.txt`).
- **Out of the box**: Automatically detects local [**Pi CLI**](https://pi.dev) on first launch; if not installed yet, automatically installs the official Pi CLI and required runtime with zero manual setup.

<details>
<summary>Build from source (macOS / Windows / Linux)</summary>

**macOS / Linux:**

```bash
pnpm install
./scripts/dev.sh              # Local hot-reload dev mode
./scripts/build-app.sh --dmg  # Build macOS .app and .dmg
./scripts/build-linux.sh      # Build Linux .deb, .rpm, and .AppImage
```

**Windows (PowerShell):**

```powershell
pnpm install
.\scripts\dev.ps1             # Local hot-reload dev mode
.\scripts\build-windows.ps1   # Build NSIS (.exe) and MSI (.msi) installers
```

For architecture details, automated tests, and security boundaries, see [docs/architecture.md](docs/architecture.md) and [SECURITY.md](SECURITY.md).

</details>

---

## Open Desktop SDK

`pi desktop` embraces a minimalist design while unlocking enormous extensibility — tailor your own domain workbench, visual theme, or interaction details around the way you work. Without touching app source code, simply tell `pi desktop`: **"Add [feature] to my local pi desktop"**, and it will generate and hot-reload the extension via the open Desktop SDK (toggle extensions or enter Safe Mode anytime with `⌘⇧E` / `Ctrl+Shift+E`).

#### Custom 3D Modeling Workbench ([`studio-3d-workbench`](examples/desktop-extensions/studio-3d-workbench))

Mounts an interactive parametric 3D viewport in the center panel (orbit, zoom, Shaded / Wireframe / X-Ray, and live parameter sliders) while keeping Pi docked on the right as a real-time modeling co-pilot.

<p align="center">
  <img src="docs/assets/sdk-demo-3d-workbench-en.png" alt="pi desktop SDK demo — center 3D modeling workbench" width="100%" />
</p>

#### Bespoke Skin · Atelier Paper Hardware ([`skin-atelier-paper`](examples/desktop-extensions/skin-atelier-paper))

Reimagines the entire interface with warm archival cotton paper, a subtle drafting dot-grid, vermilion hardware accents, and a live header telemetry strip — restoring the native UI with zero residue whenever disabled.

<p align="center">
  <img src="docs/assets/sdk-demo-atelier-paper-en.png" alt="pi desktop SDK demo — atelier paper hardware skin" width="100%" />
</p>

See [docs/desktop-sdk.md](docs/desktop-sdk.md) for the full API reference, or copy any example from [`examples/desktop-extensions/`](examples/desktop-extensions) into `~/.pi/agent/desktop-extensions/` to try it live.

---

## Tribute to Pi

`pi desktop` is an independent, unofficial community open-source project and is not affiliated with Mario Zechner or Earendil Works. Heartfelt tribute to [**Pi**](https://github.com/earendil-works/pi) ([pi.dev](https://pi.dev)) for its restrained, transparent, and deeply extensible coding agent experience.

---

## Community

- [LINUX DO](https://linux.do) — A community for discussion, sharing, and collaboration

---

[Contributing](CONTRIBUTING.md) · [Security](SECURITY.md) · [Third-Party Notices](THIRD_PARTY_NOTICES.md) · [MIT License](LICENSE) © 2026 Tsering Yuu
