<p align="center">
  <img src="assets/kiko-icon.svg" width="76" height="76" alt="Kiko icon" />
</p>

<h1 align="center">Kiko</h1>

<p align="center">
  A local-first native AI coding agent workspace for macOS.
</p>

<p align="center">
  <a href="https://kiko.ainyue.com">Website</a> ·
  <a href="https://kiko.ainyue.com/docs">Documentation</a> ·
  <a href="https://github.com/inyue946983/kiko/releases">Download</a> ·
  <a href="CHANGELOG.md">Changelog</a> ·
  <a href="https://kiko.ainyue.com/feedback">Feedback</a> ·
  <a href="README.zh-CN.md">简体中文</a>
</p>

<p align="center">
  <img src="assets/workbench-preview.png" alt="Kiko Desktop Workbench preview" width="100%" />
</p>

---

## Why Kiko

### Let each agent do what it does best — keep collaboration and context in your hands

Agents built by different vendors each have their own strengths, and whoever leads today may be overtaken tomorrow. CLI is just their most common shape right now—the form will keep changing, but one thing won't: for a long time, you won't rely on just one agent.

The problem is that every agent locks its history inside its own silo. Switching tools means explaining the whole background all over again, while running two at once risks clobbering the same working directory.

Kiko doesn't try to reinvent those agents. It gives them a shared workbench—each native agent runs at full strength, while **your context, isolated directories, diff reviews, and annotations** stay under your control:

- **Parallel work without collisions**: Isolated Git Worktrees let different agents explore approaches side by side without overwriting each other.
- **Mid-task handoffs without starting over**: Hit a wall or a usage limit? Switch to another agent in place with your curated context intact.
- **One place to review the whole picture**: No matter which agent wrote the code, diff review, inline annotations, and multi-agent coordination happen in one workspace.

### Less is more: lighten the load on models, keep the core lean

As models get stronger and produce faster, subtraction matters more than ever. Piling on redundant tools, endlessly growing chat histories, and cluttered controls only distracts models and exhausts people.

Kiko goes the opposite way—do less of what doesn't matter, and polish the core until it feels right:

- **Keep models focused**: Avoid injecting duplicate tools or dumping full long histories; enforce clear directory boundaries so agents stay lightweight and on track.
- **Trim model output**: Edit AI replies in place, exclude noisy turns from context, and compress verbose tool traces into summaries so only clean signal carries into the next turn.
- **Keep the core restrained**: Reserve the built-in core for high-frequency daily work; move secondary tools into installable, uninstallable plugins; keep the interface quiet with zero layout-jumping banners or popups.

---

## Supported Agents

Kiko drives the native coding agents installed on your machine directly through their own protocols (JSON streams, RPC, or ACP), reusing your existing local setup and subscriptions without proxying or hijacking third-party API keys:

- **Claude Code** (`claude`)
- **Codex** (`codex`)
- **Antigravity** (`agy`)
- **Cursor Agent** (`cursor-agent`)
- **GitHub Copilot** (`copilot`)
- **OpenCode** (`opencode`)
- **Pi** (`pi`) & **Oh My Pi** (`omp`)
- **Generic ACP** agents and custom providers

---

## Core Highlights

- **Pure-native performance**: Native Rust desktop client (GPUI) paired with a pure-Rust background daemon and CLI—zero background Node processes, bounded memory budgets, and automatic idle reclamation for plugin panels.
- **User-controlled context**: Edit assistant replies in place (with one-step undo), exclude any turn from future model input, control tool-process inclusion (`summary` / `full` / `excluded`), and branch cleanly with native hot forks or automatic handoff summaries.
- **Built for reading and review**: Lightweight code navigation powered by local LSPs and Tree-sitter, paired with unified `#N` annotations across source code, Git diffs, Markdown, PDFs, web pages, and design canvases that agents can read, fix, and resolve directly.
- **Local-first with optional collaboration**: Local AES-256-GCM credential vault with per-project agent authorization, SSH / Linux remote daemon management, optional E2EE mobile remote control (`KikoBot` for iOS), and a self-hostable single-binary thread sync & review server.
- **Extensible v1 plugin ecosystem**: Install or uninstall official workbenches (Sketch, Knowledge Base, Office, Design, SVN, SQLite Inspector) or build your own with the [Plugin SDK](plugins-sdk/README.md).

---

## Download & Install

| Platform                                  | Download                                                                                                                                                          | Notes                                                                                                                |
| ----------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------- |
| **macOS (Apple Silicon)**                 | [GitHub Releases](https://github.com/inyue946983/kiko/releases) · [Official Portal](https://kiko.ainyue.com/download)                                             | Notarized & Ed25519-signed `.dmg` / `.zip`; built-in dual-track auto-updater (China OSS + GitHub Releases)           |
| **Linux Remote Daemon (`x64` / `arm64`)** | [`daemon-stable`](https://github.com/inyue946983/kiko/releases/tag/daemon-stable) · [`daemon-beta`](https://github.com/inyue946983/kiko/releases/tag/daemon-beta) | Single-binary Rust `kiko-daemon` + `kiko` CLI; can also be deployed and upgraded directly from Kiko Desktop over SSH |

**Requirements**: macOS on Apple Silicon (`arm64`) and at least one supported native coding agent installed locally.

For package verification (`SHA256SUMS`, Ed25519 signatures, and macOS notarization), see [docs/verification.md](docs/verification.md).

---

## About This Repository

This repository (`inyue946983/kiko`) is Kiko's official **public distribution, issue tracking, and plugin ecosystem repository** (the desktop application source code is maintained privately). Complete user guides and walkthroughs live at [kiko.ainyue.com/docs](https://kiko.ainyue.com/docs).

### Release Tags Reference

Kiko uses predictable tags on GitHub Releases for both direct downloads and signed auto-updates:

| Tag                               | Contents                                                              |
| --------------------------------- | --------------------------------------------------------------------- |
| `v<version>`                      | macOS installers (`Kiko.dmg`, `Kiko.zip`) and `SHA256SUMS`            |
| `updates-stable` / `updates-beta` | Ed25519-signed desktop update manifests (`stable.json` / `beta.json`) |
| `daemon-stable` / `daemon-beta`   | Linux `x64` & `arm64` remote daemon archives and signed manifests     |
| `plugins-registry`                | Official plugin `.tar.gz` archives and signed `registry.json`         |

### Build a Plugin

Want to extend Kiko with a custom panel, MCP tools, `@` context providers, `/` slash commands, or session hooks? Start with the [Plugin SDK & Examples](plugins-sdk/README.md).

---

## Feedback, Security & Notices

- **Bug reports & feature requests**: Open an issue in [GitHub Issues](https://github.com/inyue946983/kiko/issues) or submit via the [web feedback portal](https://kiko.ainyue.com/feedback). For bug reports, you can export a sanitized diagnostics bundle from **Settings → About & Updates → Export Diagnostics**.
- **Security & trust boundaries**: See [SECURITY.md](SECURITY.md).
- **Third-party open-source attributions**: See [NOTICE](NOTICE).
