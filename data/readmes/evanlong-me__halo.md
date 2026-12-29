<div align="center">

<h1><img src="./assets/icon.png" width="40" height="40" alt="Halo" align="absmiddle" />&nbsp;&nbsp;Halo</h1>

<p>
  <strong>Local-first macOS AI assistant.</strong><br />
  Sees your screen, talks offline, and acts directly on your Mac with your own models.
</p>

<p>
  <a href="https://github.com/evanlong-me/halo/releases/latest"><img src="https://img.shields.io/github/v/release/evanlong-me/halo?style=flat-square&color=236c4e" alt="Latest Release" /></a>
  <a href="https://halo.evanlong.me"><img src="https://img.shields.io/badge/Website-halo.evanlong.me-1b2a23?style=flat-square" alt="Website" /></a>
  <a href="./LICENSE"><img src="https://img.shields.io/badge/License-MIT-236c4e?style=flat-square" alt="MIT License" /></a>
  <img src="https://img.shields.io/badge/macOS-14%2B-111827?style=flat-square" alt="macOS 14+" />
  <img src="https://img.shields.io/badge/Arch-Apple%20Silicon-111827?style=flat-square" alt="Apple Silicon" />
</p>

<p>
  <strong>English</strong> · <a href="./README.zh-CN.md">简体中文</a>
</p>

<br />

<img src="./web/public/og-halo.jpg" width="840" alt="Halo" />

</div>

## Features

- **Screen control & visual guidance** — Click, type, and work across apps, web, and displays, or simply draw circles on screen to point the way.
- **Push-to-talk & live voice** — Hold a hotkey to speak or start a live voice call with echo cancellation and offline speech support.
- **Local memory & read-only notes** — Keeps plain-text memory on your Mac and mounts existing Obsidian or notes folders read-only.
- **Skills, MCP & 1-click replay** — Discovers `.agents` skills, connects MCP tools, and replays repeated workflows in one click.
- **Bring your own model** — Connects directly to OpenAI, Claude, Gemini, DeepSeek, Qwen, GLM, Kimi, Copilot, OpenRouter, or local models like Ollama. Keys stay on your Mac.

## Quick Start

### Download

Grab the latest Apple Silicon installer from [GitHub Releases](https://github.com/evanlong-me/halo/releases/latest), open the `.dmg`, and drag `Halo.app` into `/Applications`.

Because release builds are ad-hoc signed, if macOS blocks the first launch, run:

```sh
xattr -cr /Applications/Halo.app
```

### Build from Source

Requires **macOS 14+ (Apple Silicon)**, **Rust** (`rustup`), and **[nsh](https://nsh.dev)**.

```sh
git clone https://github.com/evanlong-me/halo.git
cd halo
nsh run
```

To build a standalone macOS bundle at `.nsh/out/Halo.app`, run `nsh package --target macos --arch arm64`.

## Shortcuts & Permissions

| Action | Default |
| :--- | :--- |
| Show / hide Halo | `Ctrl + Space` |
| Push to talk | Hold `Right Option` |
| Live voice call | `Option + Space` |
| Stop / go back | `Esc` |

Halo uses 4 macOS permissions: **Accessibility**, **Screen Recording**, **Microphone**, and **Automation**.

## Development

```sh
./web/node_modules/.bin/tsc -p tsconfig.json --noEmit
nsh check
nsh test App.test.tsx   # runs all modular desktop suites under tests/
# Or target a single suite:
# nsh test tests/agent/visual-sync.test.ts
cargo test --manifest-path ext/halo-native/Cargo.toml
```

Diagnostic logs stay local on your Mac. Bug reports and feature requests are welcome via [GitHub Issues](https://github.com/evanlong-me/halo/issues).

## License

[MIT](./LICENSE)
