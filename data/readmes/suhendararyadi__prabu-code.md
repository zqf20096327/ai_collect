# Prabu Code

[![CI](https://github.com/suhendararyadi/prabu-code/actions/workflows/ci.yml/badge.svg)](https://github.com/suhendararyadi/prabu-code/actions/workflows/ci.yml)
[![Latest Release](https://img.shields.io/github/v/release/suhendararyadi/prabu-code)](https://github.com/suhendararyadi/prabu-code/releases/latest)
[![Platform](https://img.shields.io/badge/platform-Android%20ARM64-2ea44f)](https://github.com/suhendararyadi/prabu-code/releases/latest)
[![License](https://img.shields.io/badge/license-MIT%20OR%20Apache--2.0-blue)](LICENSE-MIT)

**Prabu Code** is a native Android ARM64 Multi-Agent Development Environment (ADE) that runs official coding agent CLIs directly on your phone or tablet — **zero PRoot, zero container emulation, zero Termux dependency**.

Orchestrate **12 native Android ARM64 coding agent CLIs** — **Claude Code**, **OpenCode**, **AGY CLI**, **Codex CLI**, **Kilo Code**, **Qwen Code**, **Kimi Code**, **MiniMax Code**, **DeepSeek Harness**, **OpenClaw**, **Hermes Agent**, and **ZCode** — plus Direct API models and remote SSH hosts inside a calm, mobile-first workspace with connected sessions, Git worktree isolation, an integrated terminal, and automatic Hybrid 2-Tier OTA updates.

---

## Highlights

- **100% Native Android ARM64 Runtime** — Runs Rust binaries directly on Android Bionic (compiled with 16 KB page alignment for Android 15/16), static ARM64 musl binaries, native Bionic Node.js 24 LTS & Python 3.14 + `uv`, plus a native `glibc` loader for unmodified Linux ARM64 CLIs. No PRoot overhead.
- **12 Unified Native Engines** — Install, update, and launch all 12 CLI engines alongside BYOK **Direct API** providers and **Remote SSH Hosts** from a single `Engines` tab.
- **API Keys That Explain Themselves** — **Settings → API keys** shows which engines can use each key and whether they are installed, and starts a chat with one of them in a tap.
- **Connected Multi-Agent Sessions** — Hand off context, decisions, and git diffs between any of the 12 agents, spawn parallel child workers in isolated Git worktrees, inspect a shared Markdown Context Board (`.prabu/context/{PLAN,DECISIONS,BOARD}.md`), and coordinate agents via the built-in `prabu-ctl` MCP server (9 tools).
- **Mobile-First Agent UI & Power Composer** — Calm monochrome design with `Dark`, `Light`, and `System` themes, edge-swipe navigation drawer, single-row header, grouped/humanized tool activity timeline, `@file` mentions, `/` slash commands, image attachments, native voice dictation, lightweight syntax highlighting, Android native Back-button integration, global `Ctrl/Cmd+K` Command Palette, and a 1-tap toggle (or side-by-side Split View on tablets) to an interactive `@xterm/xterm` terminal with soft modifier keys (`Esc`, `Tab`, `S-Tab`, `Ctrl`, `Alt`, arrows, `^C`, `^D`).
- **Git, PR, Issues & Live Preview** — Full worktree Git inspector (stage/unstage, discard, branch switch/create, pull/push/merge, offline Conventional Commit draft, inline PR creation, batch diff review, GitHub Issues tab with **Work on Issue**), plus an embedded Live Preview, isolated on its own loopback port, with auto-discovered dev servers and **Design Mode** visual element picking.
- **Automatic Hybrid 2-Tier OTA Updates** — Out of the box, installs check [`suhendararyadi/prabu-code`](https://github.com/suhendararyadi/prabu-code/releases/latest) automatically:
  - **Web Hot-OTA** (~215 KB `.tar.gz`): SHA-256 verified, atomically swapped with automatic rollback backup, zero Android install prompt.
  - **In-App APK Updater**: SHA-256 verified download served via a pure-platform `ApkFileProvider` to trigger Android's 1-tap in-place update without losing sessions or installed engines.

---

## Supported Native Engines (12)

| Engine | Kind | Runtime | Chat Protocol | TUI Command |
| --- | --- | --- | --- | --- |
| **Claude Code** | `claude_bridge` | Native `glibc` | `stream-json` | `claude` |
| **OpenCode** | `open_code_acp` | Bionic pkg | ACP v1 | `opencode` |
| **AGY CLI** | `agy_cli` | Standalone Bionic | ACP v1 | `agy` |
| **Codex CLI** | `codex_cli` | Static musl | `exec --json` | `codex` |
| **Kilo Code** | `kilo_cli` | Static musl | ACP v1 | `kilo` |
| **Qwen Code** | `qwen_cli` | Node 24 LTS (Bionic) | ACP v1 | `qwen` |
| **Kimi Code** | `kimi_cli` | Node 24 LTS (Bionic) | ACP v1 | `kimi` |
| **MiniMax Code** | `minimax_cli` | Node 24 LTS (Bionic) | ACP v1 | `mcode` |
| **DeepSeek Harness** | `deepseek_cli` | Node 24 LTS (Bionic) | ACP v1 | `dsh --profile tui` |
| **OpenClaw** | `openclaw_cli` | Node 24 LTS (Bionic) | ACP v1 | `openclaw tui` |
| **Hermes Agent** | `hermes_cli` | Python 3.14 + `uv` | ACP v1 | `hermes` |
| **ZCode** | `zcode_cli` | Node 24 LTS + `pnpm` | `stream-json` | `zcode` |

---

## Download & Install

1. Grab the latest signed ARM64 APK from [**GitHub Releases**](https://github.com/suhendararyadi/prabu-code/releases/latest) (`PrabuCode-vX.Y.Z-arm64.apk`).
2. Requires **Android 9.0+ (API 28+)** on an **ARM64 (`arm64-v8a`)** device.
3. Open **Settings → Engines** to install whichever native CLI engines you use (all official binaries are downloaded directly from upstream with checksum verification — never bundled or patched). Add your own keys in **Settings → API keys**, which shows the engines each key works with.
4. **Auto-updates** are enabled by default and point to `suhendararyadi/prabu-code`. You can override the feed URL (e.g., to your own fork or self-hosted `manifest.json`) or disable auto-check in **Settings → System → Updates**.

> **Note:** For reliable background sessions while switching apps, set Android's battery setting for Prabu Code to **Unrestricted**.

---

## Architecture

| Component | Path | Purpose |
| --- | --- | --- |
| Core DB, Git & Board | [`crates/prabu-core`](crates/prabu-core) | SQLite WAL store, Git worktree lifecycle (`diff`, `commit`, `merge`), shared Context Board |
| Bionic-Safe PTY | [`crates/prabu-pty`](crates/prabu-pty) | Pure POSIX PTY manager (`posix_openpt`), 2 MiB scrollback buffer, OSC 7501 status detection |
| Agent Drivers | [`crates/prabu-agents`](crates/prabu-agents) | ACP v1 stdio client, Claude stream-json driver, Codex JSONL driver, Direct LLM tool loop, SSH/TUI launcher |
| Package & Binary Manager | [`crates/prabu-box`](crates/prabu-box) | 10-byte prefix rewriter (`com.termux` → `com.prb.cc`), dual-repo `.deb` installer, verified CLI downloaders |
| MCP Orchestrator | [`crates/prabu-mcp`](crates/prabu-mcp) | `prabu-ctl` MCP JSON-RPC 2.0 server & CLI exposing 11 inter-agent orchestration tools |
| Local Daemon & OTA | [`crates/prabu-daemon`](crates/prabu-daemon) | Loopback Axum REST/WS daemon (`127.0.0.1:45207`), auth/CSRF guards, Hybrid 2-Tier OTA engine |
| Mobile-First Web UI | [`web/`](web) | React 18, TypeScript, Vite, Vanilla CSS, `@xterm/xterm`, `react-markdown` |
| Thin Android Shell | [`android/`](android) | Pure platform Java (zero AndroidX), ForegroundService, `AndroidKeyStore` vault, DNS sync, `ApkFileProvider` |

See [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md) for the full design deep dive.

---

## Building from Source

### Prerequisites

- **Rust** (stable) + `aarch64-linux-android` target (`rustup target add aarch64-linux-android`)
- **Node.js 22+** and `npm`
- **JDK 17** (compiles targeting Java 11 bytecode)
- **Android SDK** (`platforms;android-35`, `build-tools;35.0.0`) and **Android NDK** (set `ANDROID_HOME` and optionally `ANDROID_NDK_HOME`)

### Commands

```bash
# Run all Rust workspace tests
cargo test --workspace

# Typecheck and build the Web UI
bash scripts/build-web.sh

# Build signed ARM64 APK (package: com.prb.cc)
bash scripts/build-apk.sh

# Build side-by-side dev APK (package: com.prb.dv)
bash scripts/build-apk.sh --dev

# Build full OTA release bundle (APK + web tar.gz + manifest.json)
# Signing needs PRABU_KEY_ALIAS, PRABU_KEYSTORE_PASS and PRABU_KEY_PASS in the environment
bash scripts/build-ota.sh --repo <owner/repo>

# Build Web Hot-OTA bundle only (no APK rebuild)
bash scripts/build-ota.sh --repo <owner/repo> --skip-apk
```

Build outputs are written to `dist/` (git-ignored).

---

## Releasing & Self-Hosting OTA

Every push of a `v*` tag triggers [`.github/workflows/release.yml`](.github/workflows/release.yml), which builds `PrabuCode-vX.Y.Z-arm64.apk`, `prabu-web-vX.Y.Z.tar.gz`, and `manifest.json` and publishes them to **GitHub Releases**.

To keep in-place upgrades working seamlessly for all users, configure these **4 repository secrets** under **Settings → Secrets and variables → Actions** before pushing release tags:

- `PRABU_KEYSTORE_BASE64` — base64-encoded RSA signing keystore (`.jks`)
- `PRABU_KEY_ALIAS` — key alias inside the keystore
- `PRABU_KEYSTORE_PASS` — keystore password
- `PRABU_KEY_PASS` — key password

> The release workflow refuses to build releases if `PRABU_KEYSTORE_BASE64` is missing. Web UI updates are signed with the same key, and installed apps refuse any other signature.

To host OTA updates from a fork or custom server, enter `owner/repo` or any full `https://.../manifest.json` URL in **Settings → System → Updates**.

---

## Contributing

Contributions, bug reports, and pull requests are welcome! Please read:

- [`CONTRIBUTING.md`](CONTRIBUTING.md) — workflow, coding conventions, and PR checklist
- [`CODE_OF_CONDUCT.md`](CODE_OF_CONDUCT.md) — community guidelines
- [`CHANGELOG.md`](CHANGELOG.md) — release history

## Security

Please review [`SECURITY.md`](SECURITY.md) for responsible disclosure instructions and an overview of Prabu Code's security model.

## License

Dual-licensed under either of:

- **MIT License** ([`LICENSE-MIT`](LICENSE-MIT))
- **Apache License, Version 2.0** ([`LICENSE-APACHE`](LICENSE-APACHE))

at your option.
