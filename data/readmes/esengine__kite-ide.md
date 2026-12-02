<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/esengine/kite-ide/main/docs/assets/logo-dark.svg">
    <img src="https://raw.githubusercontent.com/esengine/kite-ide/main/docs/assets/logo-light.svg" width="96" height="96" alt="Kite">
  </picture>
</p>

<h1 align="center">Kite</h1>

<p align="center">A desktop AI agent workspace for code and everyday work.<br>
Bring your own model keys. No account. Runs on your machine.</p>

<p align="center"><a href="docs/">Docs</a> · <a href="#in-your-terminal">Terminal app</a> · <a href="README.zh-CN.md">简体中文</a></p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/esengine/kite-ide/main/docs/assets/hero-dark.png">
    <img src="https://raw.githubusercontent.com/esengine/kite-ide/main/docs/assets/hero-light.png" width="880" alt="Kite with a file tree, the editor showing the agent's change, and the agent panel">
  </picture>
</p>

## Why Kite

<table>
<tr>
<td width="33%" valign="top">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/esengine/kite-ide/main/docs/assets/icon-native-dark.svg">
  <img src="https://raw.githubusercontent.com/esengine/kite-ide/main/docs/assets/icon-native-light.svg" width="22" height="22" alt="">
</picture>
<h3>One app on every desktop</h3>
The same Kite on macOS, Windows and Linux: a web interface in a Tauri 2 shell, one Rust core underneath.
</td>
<td width="33%" valign="top">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/esengine/kite-ide/main/docs/assets/icon-models-dark.svg">
  <img src="https://raw.githubusercontent.com/esengine/kite-ide/main/docs/assets/icon-models-light.svg" width="22" height="22" alt="">
</picture>
<h3>Bring your own models</h3>
Anthropic, OpenAI, Gemini, DeepSeek, Kimi, Ollama, or any compatible relay. Keys stay in your system keychain.
</td>
<td width="33%" valign="top">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/esengine/kite-ide/main/docs/assets/icon-private-dark.svg">
  <img src="https://raw.githubusercontent.com/esengine/kite-ide/main/docs/assets/icon-private-light.svg" width="22" height="22" alt="">
</picture>
<h3>Your machine, your data</h3>
No account and no Kite servers. Requests go straight from your computer to the provider you chose.
</td>
</tr>
</table>

## Two ways to work

<table>
<tr>
<td width="50%" valign="top">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/esengine/kite-ide/main/docs/assets/code-mode-dark.png">
  <img src="https://raw.githubusercontent.com/esengine/kite-ide/main/docs/assets/code-mode-light.png" width="100%" alt="Code mode: the editor beside the agent">
</picture>
<h3>Code mode</h3>
An editor, terminal and agent side by side. Review every change and roll back to any checkpoint.
</td>
<td width="50%" valign="top">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/esengine/kite-ide/main/docs/assets/simple-mode-dark.png">
  <img src="https://raw.githubusercontent.com/esengine/kite-ide/main/docs/assets/simple-mode-light.png" width="100%" alt="Simple mode: a live preview of the page beside the agent">
</picture>
<h3>Simple mode</h3>
For people who don't read code: describe what you want and watch the preview, browser or canvas update.
</td>
</tr>
</table>

## In your terminal

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/esengine/kite-ide/main/docs/assets/terminal-dark.png">
    <img src="https://raw.githubusercontent.com/esengine/kite-ide/main/docs/assets/terminal-light.png" width="760" alt="The terminal app fixing a failing test: it reads the files, edits one, runs the tests, and lists what changed for review">
  </picture>
</p>

The same agent runs in a terminal, for servers, SSH sessions and scripts. It is the same Rust core as the desktop app, and it shares its tasks and settings.

- **Full screen app.** Run `kite` in a project folder: the conversation, changes to review, checkpoints, subtasks and settings, all from the keyboard.
- **For scripts and CI.** `kite run "fix the failing test" --json` gives the agent one job without a screen and prints how it went. It never waits for an answer: what would need a person ends the run with exit status 3. `kite accept` keeps what it changed.
- **Where there is no keychain.** Keys can live in a file next to the settings, or be read from an environment variable such as `ANTHROPIC_API_KEY`.
- **Subtasks.** The agent can hand parts of a job to subtasks, each an explorer, a worker or a verifier with a model of its own and an optional spending limit.

Install it [below](#terminal-app).

## Getting started

1. Open Kite and add a model provider: paste an API key, or point it at Ollama on your machine.
2. Say what you want done, or open a folder to work on its files.
3. The agent shows a plan and saves a checkpoint before changing anything. You review the changes and keep or undo them.

## Download

<p>
  <a href="https://github.com/esengine/kite-ide/releases/latest/download/Kite-macos.dmg"><img src="https://img.shields.io/badge/macOS-Download-238636?style=for-the-badge&logo=apple&logoColor=white" alt="Download macOS"></a>
  <a href="https://github.com/esengine/kite-ide/releases/latest/download/Kite-windows-x64-setup.exe"><img src="https://img.shields.io/badge/Windows-Download-238636?style=for-the-badge&logo=windows&logoColor=white" alt="Download Windows"></a>
  <img src="https://img.shields.io/badge/Linux-build%20from%20source-lightgrey?style=for-the-badge&logo=linux&logoColor=white" alt="Linux: build from source">
</p>

The latest release, with its [notes](https://github.com/esengine/kite-ide/releases/latest) and [all files](https://github.com/esengine/kite-ide/releases). Kite is early software.

- **macOS** 13 or later, Apple silicon and Intel. Signed and notarized.
- **Windows** 11. Not code signed yet, so Windows warns before installing.
- **Linux** has no desktop packages yet; build from source (below). The terminal app runs on Linux.

### Terminal app

For servers and SSH; needs no desktop app.

```sh
# macOS and Linux
curl -fsSL https://github.com/esengine/kite-ide/releases/latest/download/install.sh | sh
```

```powershell
# Windows
irm https://github.com/esengine/kite-ide/releases/latest/download/install.ps1 | iex
```

With Homebrew (macOS and Linux), `brew install esengine/kite/kite`, and `brew upgrade kite` updates it.

The script installs to `~/.local/bin` (Windows: `%LOCALAPPDATA%\Programs\Kite\bin`) after checking the download's checksum. `kite update` keeps it current. To download the program yourself: [macOS Apple silicon](https://github.com/esengine/kite-ide/releases/latest/download/kite-darwin-aarch64), [macOS Intel](https://github.com/esengine/kite-ide/releases/latest/download/kite-darwin-x86_64), [Linux x86-64](https://github.com/esengine/kite-ide/releases/latest/download/kite-linux-x86_64), [Windows x86-64](https://github.com/esengine/kite-ide/releases/latest/download/kite-windows-x86_64.exe). Each has a `.sha256` file beside it.

### Build from source

```sh
git clone https://github.com/esengine/kite-ide
cd kite-ide/apps/desktop
pnpm install
pnpm tauri build
```

## Contributing

Read [CONTRIBUTING.md](CONTRIBUTING.md) and the [design guidelines](docs/) before opening a pull request.

## License

Dual-licensed under [MIT](LICENSE-MIT) or [Apache-2.0](LICENSE-APACHE), at your option.

[![CI](https://github.com/esengine/kite-ide/actions/workflows/ci.yml/badge.svg)](https://github.com/esengine/kite-ide/actions/workflows/ci.yml)
[![License: MIT OR Apache-2.0](https://img.shields.io/badge/license-MIT%20OR%20Apache--2.0-blue)](#license)
