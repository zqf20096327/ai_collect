<p align="center">
  <img src="https://raw.githubusercontent.com/Perfee123/BlackBoxRecorder/main/docs/images/icon.png" alt="BlackBox Recorder icon" width="100" height="100">
</p>

<h1 align="center">BlackBox Recorder</h1>

<p align="center">
  <strong>The open-source flight recorder for AI-assisted development.</strong><br>
  Local-first timeline, verified checkpoints, Guardian safety center, Git tracking, MCP routing, and selective file recovery for Windows.
</p>

<p align="center">
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-ff4500?style=flat-square" alt="MIT License"></a>
  <a href="https://www.npmjs.com/package/blackboxrecorder-cli"><img src="https://img.shields.io/npm/v/blackboxrecorder-cli?style=flat-square&logo=npm&logoColor=f5f5f5&color=ff4500" alt="npm version"></a>
  <a href="https://www.npmjs.com/package/blackboxrecorder-cli"><img src="https://img.shields.io/npm/dm/blackboxrecorder-cli?style=flat-square&color=1a1a1a" alt="Monthly npm downloads"></a>
  <a href="https://www.rust-lang.org/"><img src="https://img.shields.io/badge/Core-Rust-1a1a1a?style=flat-square&logo=rust&logoColor=f5f5f5" alt="Rust"></a>
  <a href="#installation"><img src="https://img.shields.io/badge/Windows-10%20%7C%2011-1a1a1a?style=flat-square&logo=windows&logoColor=f5f5f5" alt="Windows 10/11"></a>
  <a href="https://v2.tauri.app/"><img src="https://img.shields.io/badge/Desktop-Tauri%20v2-1a1a1a?style=flat-square&logo=tauri&logoColor=f5f5f5" alt="Tauri v2"></a>
  <a href="https://github.com/Perfee123/BlackBoxRecorder/stargazers"><img src="https://img.shields.io/github/stars/Perfee123/BlackBoxRecorder?style=flat-square&color=ff4500" alt="GitHub stars"></a>
  <a href="https://github.com/Perfee123/BlackBoxRecorder/issues"><img src="https://img.shields.io/github/issues/Perfee123/BlackBoxRecorder?style=flat-square&color=262626" alt="GitHub issues"></a>
</p>

<p align="center">
  <strong><a href="https://github.com/Perfee123/BlackBoxRecorder/releases/download/v0.1.0-beta/BlackBoxRecorder_0.1.0_x64-setup.exe">Download Windows Desktop (x64 beta)</a></strong> ·
  <a href="#screenshots">Screenshots</a> ·
  <a href="#features">Features</a> ·
  <a href="#installation">Installation</a> ·
  <a href="#quick-start">Quick Start</a> ·
  <a href="#cli-usage">CLI</a> ·
  <a href="#architecture">Architecture</a> ·
  <a href="#security--privacy">Security</a> ·
  <a href="#documentation">Docs</a>
</p>

---

When a test starts failing after an AI-assisted coding session, find the exact check that broke, trace it back to the files that changed, inspect stored snapshots with unified diffs, and recover selectively without guessing.

BlackBox Recorder is built primarily in **Rust** (`blackbox-core`, `blackbox-cli`, and the Tauri v2 host) with a local **SQLite** database shared by the **Windows desktop app** and the **`bbr` CLI**. Everything stays on your machine — no cloud account, no telemetry, and Windows DPAPI + AES-256-GCM protection for sensitive captured content.

<p align="center">
  <img src="https://raw.githubusercontent.com/Perfee123/BlackBoxRecorder/main/docs/images/banner.webp" alt="BlackBox Recorder — The open-source flight recorder for AI-assisted development" width="100%">
</p>

## Screenshots

### Overview

![BlackBox Recorder Overview](https://raw.githubusercontent.com/Perfee123/BlackBoxRecorder/main/docs/images/overview.png)

### Flight Recorder

![BlackBox Recorder Flight Recorder](https://raw.githubusercontent.com/Perfee123/BlackBoxRecorder/main/docs/images/flight-recorder.png)

### More Workspaces

|                                 MCP Manager & Gateway Topology                                  |                                       Analytics & Activity                                       |
| :---------------------------------------------------------------------------------------------: | :----------------------------------------------------------------------------------------------: |
| [![MCP Manager with registered servers and topology](https://raw.githubusercontent.com/Perfee123/BlackBoxRecorder/main/docs/images/mcp.png)](https://raw.githubusercontent.com/Perfee123/BlackBoxRecorder/main/docs/images/mcp.png) | [![Analytics chart, metrics, and heatmap](https://raw.githubusercontent.com/Perfee123/BlackBoxRecorder/main/docs/images/analytics.png)](https://raw.githubusercontent.com/Perfee123/BlackBoxRecorder/main/docs/images/analytics.png) |

|                                   Selective Recovery & File Browser                                   |                                         AI Agents Setup                                          |
| :---------------------------------------------------------------------------------------------------: | :----------------------------------------------------------------------------------------------: |
| [![Recovery workspace with file tree and viewer](https://raw.githubusercontent.com/Perfee123/BlackBoxRecorder/main/docs/images/recovery.png)](https://raw.githubusercontent.com/Perfee123/BlackBoxRecorder/main/docs/images/recovery.png) | [![AI Agents diagnostics and integration setup](https://raw.githubusercontent.com/Perfee123/BlackBoxRecorder/main/docs/images/agents.png)](https://raw.githubusercontent.com/Perfee123/BlackBoxRecorder/main/docs/images/agents.png) |

|                                        Project Memory                                        |                                              Settings                                              |
| :------------------------------------------------------------------------------------------: | :------------------------------------------------------------------------------------------------: |
| [![Project Memory lessons and restrictions](https://raw.githubusercontent.com/Perfee123/BlackBoxRecorder/main/docs/images/memory.png)](https://raw.githubusercontent.com/Perfee123/BlackBoxRecorder/main/docs/images/memory.png) | [![Settings category navigation and controls](https://raw.githubusercontent.com/Perfee123/BlackBoxRecorder/main/docs/images/settings.png)](https://raw.githubusercontent.com/Perfee123/BlackBoxRecorder/main/docs/images/settings.png) |

## Features

| Workspace           | Capabilities                                                                                                                                                                                                                                      |
| :------------------ | :------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **Overview**        | Session duration timer, interactive activity timeline with segment drilldown, 6 balanced metrics, file activity breakdown with legend, recording coverage, checkpoints, and recent sessions.                                                      |
| **Flight Recorder** | Virtualized event stream with live following, advanced multi-filter popover (categories, source, status, severity, path, failures, snapshots), active filter chips, sort & column/density controls, numbered pagination, and unified-diff event dialogs. |
| **Guardian**        | Development safety center with contract status, severity/type/resolution filters, human-readable finding explanations backed by real verification output, acknowledgement without erasing evidence, and collapsible **Proof of Work** reports.      |
| **Recovery**        | `Checkpoints`, `Compare changes` (with swap), and `Journal` views; directory tree with indeterminate folder checkboxes; batch limits; unified-diff previews with wrap, expand, and copy; safety copies and conflict detection.                     |
| **Git**             | Read-only local Git overview: current branch, HEAD commit, detached HEAD status, working tree changes, local branches linked to sessions, recent commits, remotes, and GitHub link opening.                                                        |
| **MCP Manager**     | Registered and Discovered server views with client/transport filters, organized detail tabs (`Overview`, `Tools`, `Permissions`, `Traffic`, `Configuration`), routing limits, per-tool permissions, and expandable interactive topology graph.     |
| **Analytics**       | Time-series charts, hourly activity heatmap, semantic change breakdown, top file types, top modified files, agent report counts with brand icons, session comparisons, and searchable MCP traffic metrics.                                         |
| **Projects**        | Dedicated grid/list workspace with search, sorting, pinned projects, storage usage, missing-directory detection, and clear separation between removing a project registration and deleting its recordings.                                         |
| **Project Memory**  | Scoped local notes (`Lesson`, `Approach`, `Restriction`, `Fix`, `Error`) with search, category filter, sorting, pinning, copy, and optional selective `stdio` MCP exposure.                                                                        |
| **Capsules**        | Capsule library with focused Create and Import/Inspect modals for packaging metadata indexes or selected snapshots with optional local Windows protection or a portable 256-bit key.                                                               |
| **AI Agents**       | Launcher detection, version/capability info, MCP config discovery, and integration setup with official brand icons for Codex, Claude Code, Cursor, Google Antigravity, Windsurf, GitHub Copilot, and generic JSONL bridges.                       |

## Installation

**Beta support** is limited to Windows 10 and 11 on x64. There are no native ARM64, macOS, or Linux builds. Features may change during the beta. Keep independent backups of important files.

### Windows desktop

[Download the x64 installer](https://github.com/Perfee123/BlackBoxRecorder/releases/download/v0.1.0-beta/BlackBoxRecorder_0.1.0_x64-setup.exe) and run it to install the desktop app. See the [beta release](https://github.com/Perfee123/BlackBoxRecorder/releases/tag/v0.1.0-beta) for release notes and the standalone CLI executable.

### Command line via npm

Use x64 Node.js with npm. The package includes the Rust CLI and verifies its SHA-256 before each run. You can use it without the desktop app or a Rust toolchain.

```powershell
npm install -g blackboxrecorder-cli
bbr --help
bbr init
bbr doctor
```

`bbr init` creates or migrates the local recording store. `bbr doctor` checks SQLite integrity and Git availability. The `0.1.0-beta` package reports Rust binary version `0.1.0` with `bbr --version`.

To remove the npm CLI, run `npm uninstall --global blackboxrecorder-cli`.
Uninstalling leaves your recordings in place.

The default Windows store is `%LOCALAPPDATA%\BlackBoxRecorder`. Set `BLACKBOX_DATA_DIR` to use a separate private directory outside your project.

<details>
<summary>Build from source on Windows</summary>

### Prerequisites

- Windows 10 or 11 (x64)
- Git, stable Rust (MSVC toolchain), Visual Studio C++ Build Tools, Windows SDK
- For the desktop app: Node.js 24+, npm, and Microsoft Edge WebView2 Runtime

### Desktop build

```powershell
npm --prefix desktop ci
npm --prefix desktop run build
cargo build --locked --release -p blackbox-desktop
.\target\release\blackbox-desktop.exe
```

To build a per-user NSIS installer under `target\release\bundle\nsis`:

```powershell
npm --prefix desktop run release
```

### Standalone CLI from source (`bbr`)

```powershell
cargo install --locked --path crates/blackbox-cli
bbr --version
bbr doctor
```

</details>

## Quick Start

1. Press **Ctrl+O** (or click **Add project**) and choose a local project folder outside the recording store.
2. Click **Start recording** (or press **Ctrl+Shift+S**) to create a session and begin watching file changes and Git state.
3. Capture content-enabled checkpoints (**Ctrl+Shift+P** → **Include file contents**) before and after important edits.
4. Run trusted verification commands (`bbr verify SESSION -- <command>`) to record independent pass/fail outcomes.
5. Inspect events in **Flight Recorder**, review findings and generate **Proof of Work** in **Guardian**, or preview selective restores in **Recovery**.

### Default Keyboard Shortcuts

| Shortcut | Action                   | Shortcut       | Action                 |
| :------- | :----------------------- | :------------- | :--------------------- |
| `Ctrl+K` | Global search & commands | `Ctrl+1`–`9`   | Switch workspaces      |
| `Ctrl+P` | Switch project           | `Ctrl+0`       | Settings               |
| `Ctrl+J` | Switch session           | `Ctrl+B`       | Toggle sidebar         |
| `Ctrl+H` | Session history          | `Ctrl+Shift+S` | Start / stop recording |
| `Ctrl+O` | Add project              | `Ctrl+Shift+P` | Create checkpoint      |
| `Ctrl+R` | Refresh workspace        | `F1`           | Help                   |

All shortcuts can be customized in **Settings → Keyboard Shortcuts**.

## CLI Usage

Start a foreground recorder in terminal 1:

```powershell
bbr session start --project C:\path\to\project --exclude .venv --exclude node_modules
```

Record checkpoints, verification checks, Guardian evaluation, and a Proof of Work report in terminal 2:

```powershell
$sid = Read-Host 'Session ID'
$before = (bbr checkpoint create $sid --snapshot --json | ConvertFrom-Json).id
bbr verify $sid --capture-output -- python -m unittest -v

# Make edits, then compare and report
$after = (bbr checkpoint create $sid --snapshot --json | ConvertFrom-Json).id
bbr checkpoint diff $before $after
bbr contract evaluate $sid policy.json
bbr session stop $sid
bbr report $sid
```

Use `--json` for structured output, `bbr events watch SESSION --jsonl` for live streaming, and `bbr --help` for full command documentation.

## Supported Integrations

| Integration                                              | Evidence Input                                                                     |
| :------------------------------------------------------- | :--------------------------------------------------------------------------------- |
| **Codex**                                                | Noninteractive JSONL (`codex-import`) and compatible hooks                         |
| **Claude Code**                                          | Stream JSON and compatible lifecycle/tool hooks                                    |
| **Google Antigravity, Cursor, Windsurf, GitHub Copilot** | Supported lifecycle and tool hook formats                                          |
| **Generic clients**                                      | Explicit BlackBox JSONL bridge                                                     |
| **MCP clients**                                          | Tools routed through the configured `stdio` or authenticated loopback HTTP gateway |

Run `bbr client capabilities` to inspect exact adapter support. BlackBox Recorder is an independent open-source project and is not affiliated with any AI provider. Selecting a client label does **not** establish a live connection or attribute filesystem writes automatically.

## Architecture

BlackBox Recorder is a Rust workspace with a thin desktop presentation layer:

```text
BlackBoxRecorder/
├── crates/
│   ├── blackbox-core/    # Rust engine: recorder, SQLite store, Git, checkpoints, Guardian, recovery, MCP gateway
│   └── blackbox-cli/     # Rust `bbr` CLI binary and integration tests
├── desktop/
│   ├── src/              # Tauri WebView2 UI (React 19, TypeScript, Tailwind CSS, bundled variable fonts)
│   └── src-tauri/        # Rust Tauri v2 host, typed IPC commands, native dialogs, and tray
├── docs/                 # Desktop guide, CLI guide, and screenshots
└── examples/             # Disposable PowerShell walkthrough scripts
```

All recording, policy evaluation, encryption, recovery safety checks, Git inspection, and SQL queries live in **Rust** (`blackbox-core` and `desktop/src-tauri`).

## Security & Privacy

- **Local-first by design:** No cloud sync, no accounts, and no telemetry.
- **Protected storage:** New Windows stores encrypt sensitive captured content (snapshot bytes, memory notes, captured verification args/output, MCP payloads, and server configs) using **AES-256-GCM** with **Windows DPAPI**-wrapped keys.
- **Opt-in capture:** Content snapshots, verification output, MCP payload capture, and note sharing are explicit opt-in actions.
- **Safe selective recovery:** Previews verify paths, exclude unsafe links, check BLAKE3 hashes, require explicit confirmation, and save a safety copy before replacing any file.
- **Read-only Git:** Local Git tracking never commits, pushes, switches, or modifies branches.
- **Honest attribution:** Filesystem observations show `Filesystem` (unknown writer) unless independently supported by a routed gateway call or client report.

See [SECURITY.md](SECURITY.md) for details on protection scope, migration, and reporting.

## Documentation

- [Windows Desktop Guide](docs/desktop.md)
- [CLI & Workflows Guide](docs/guide.md)
- [GitHub Packages installation and publishing](docs/github-packages.md)
- [Security & Recovery](SECURITY.md)
- [Contributing Guide](CONTRIBUTING.md)
- [Code of Conduct](CODE_OF_CONDUCT.md)

## Contributing

Contributions are welcome! Please read [CONTRIBUTING.md](CONTRIBUTING.md) before opening a pull request, and use [SECURITY.md](SECURITY.md) for private vulnerability reporting.

## Contributors

Thanks to [everyone who has contributed to BlackBox Recorder](https://github.com/Perfee123/BlackBoxRecorder/graphs/contributors).

## Star History

[![BlackBox Recorder star history](https://api.star-history.com/svg?repos=Perfee123/BlackBoxRecorder&type=Date)](https://www.star-history.com/#Perfee123/BlackBoxRecorder&Date)

## License

Licensed under the [MIT License](LICENSE) © 2026 Perfee.

---

<p align="center">
  <img src="https://raw.githubusercontent.com/Perfee123/BlackBoxRecorder/main/docs/images/icon.png" alt="BlackBox Recorder" width="28" height="28"><br>
  <sub>Built for transparent, recoverable AI-assisted engineering.</sub>
</p>
