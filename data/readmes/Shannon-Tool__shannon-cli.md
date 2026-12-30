<div align="center">
  <img src="https://raw.githubusercontent.com/Shannon-Tool/shannon-cli/main/assets/logo.gif" alt="SHANNON" width="270">

  <h1>SHANNON CLI</h1>

  <p><strong>The coding agent for your terminal.</strong><br>
  It reads your project, edits files, runs commands and tests, and shows you every change.</p>

  <p>
    <a href="https://www.npmjs.com/package/shannon-ai"><img alt="npm" src="https://img.shields.io/npm/v/shannon-ai?color=ff1744&label=npm"></a>
    <a href="https://github.com/Shannon-Tool/shannon-cli/releases/latest"><img alt="Release" src="https://img.shields.io/github/v/release/Shannon-Tool/shannon-cli?color=22c55e"></a>
    <a href="https://github.com/Shannon-Tool/shannon-cli/actions/workflows/ci.yml"><img alt="CI" src="https://github.com/Shannon-Tool/shannon-cli/actions/workflows/ci.yml/badge.svg"></a>
    <img alt="Linux, macOS, Windows" src="https://img.shields.io/badge/runs_on-Linux_%C2%B7_macOS_%C2%B7_Windows-5b5fef">
    <a href="https://github.com/Shannon-Tool/shannon-cli/blob/main/LICENSE"><img alt="MIT license" src="https://img.shields.io/badge/license-MIT-22c55e"></a>
  </p>

  <p>
    <a href="https://shannon-ai.com">Website</a> ·
    <a href="https://shannon-ai.com/docs/cli">Guide</a> ·
    <a href="https://shannon-ai.com/docs">API docs</a> ·
    <a href="https://shannon-ai.com/support">Support</a>
  </p>
</div>

<img src="https://raw.githubusercontent.com/Shannon-Tool/shannon-cli/main/assets/shannon.gif" alt="SHANNON starts in a small project, is asked to fix a failing test, finds the bug, corrects it, and shows the change" width="100%">

<p align="center"><sub>A real session with Shannon Coder 1. The wait for the model is shown faster.</sub></p>

## Install

```bash
npm install -g shannon-ai
```

`pnpm add -g shannon-ai` and `bun add -g shannon-ai` work too. The package runs no install script and downloads only the program for your system.

<details>
<summary><b>Without Node.js</b></summary>

Linux, macOS and Git Bash:

```bash
curl -fsSL https://github.com/Shannon-Tool/shannon-cli/releases/latest/download/install | bash
```

Windows PowerShell:

```powershell
irm https://github.com/Shannon-Tool/shannon-cli/releases/latest/download/install.ps1 | iex
```

Both check the download against its SHA-256 checksum and install to `~/.shannon/bin`. You can also take an archive from the [releases](https://github.com/Shannon-Tool/shannon-cli/releases).

</details>

| System                 | Processors           |
| ---------------------- | -------------------- |
| Linux (glibc and musl) | x64, arm64           |
| macOS                  | Apple silicon, Intel |
| Windows                | x64, arm64           |

On Alpine Linux, run `apk add libstdc++ libgcc` first.

## Start

```bash
cd my-project
shannon
```

You need a [SHANNON account](https://shannon-ai.com). There are two ways to connect it:

- **Browser:** `shannon auth login` shows a short code and opens a page where you approve this computer.
- **API key:** create one in [Keys & usage](https://shannon-ai.com/docs/console), then run `shannon auth login --method key`, or set `SHANNON_API_KEY`. If SHANNON was already running when you set it, run `shannon service restart` once.

Then say what you want:

```text
The discount test fails. Find out why and fix it.
Explain how requests are authenticated in @src/server.ts
Add pagination to the orders endpoint, with tests.
```

## What it does

- **Works in your project.** Reads, searches and edits files, runs your commands and tests, and keeps going until the job is done.
- **Shows its work.** `/diff` opens every change side by side, `/undo` takes the last step back, `/redo` returns it.
- **All SHANNON models in one list.** Shannon Coder 1 is the default. The list comes from the platform, so a new model appears without an update.
- **You see the cost.** The model list shows prices, and the prompt shows about how many tasks and hours your credit or plan has left.
- **Plan first.** `Shift+Tab` switches between the Build agent, which changes files, and the Plan agent, which only reads and proposes.
- **Many sessions.** Work in tabs, continue yesterday's session, or fork one to try another way.
- **Fits your setup.** MCP servers, skills, custom commands and agents, themes, key bindings, and plugins, including those written for OpenCode.
- **Runs without a screen.** `shannon run` answers in scripts and CI, as text or JSON.

## Everyday use

| Command                                  | What it does                           |
| ---------------------------------------- | -------------------------------------- |
| `shannon`                                | Start in the current folder            |
| `shannon -c`                             | Continue the last session              |
| `shannon run "…"`                        | Do one task and print the answer       |
| `shannon models`                         | List the models                        |
| `shannon mcp add <name> --url <address>` | Connect an MCP server                  |
| `shannon stats`                          | Show what you used                     |
| `shannon upgrade`                        | Install the newest version             |
| `shannon uninstall`                      | Remove the program, keep your sessions |

| Inside SHANNON   | What it does                  |
| ---------------- | ----------------------------- |
| `@`              | Add a file to the message     |
| `/models`        | Choose a model, with prices   |
| `/usage`         | Credit, plan and what is left |
| `/diff`          | See the changes               |
| `/undo`, `/redo` | Step back and forward         |
| `/sessions`      | Open an earlier session       |
| `Shift+Tab`      | Switch between Build and Plan |
| `Ctrl+P`         | All commands                  |
| `Esc`            | Stop the current work         |

## Settings

Settings are read from `~/.config/shannon/shannon.json`, then from `shannon.json` or `.shannon/shannon.json` in your project. Changes apply at once.

```jsonc
{
  "model": "shannon/shannon-coder-1",
  // Ask before every command, allow everything else.
  "permissions": [
    { "action": "*", "resource": "*", "effect": "allow" },
    { "action": "shell", "resource": "*", "effect": "ask" },
  ],
  "mcp": {
    "servers": {
      "docs": { "type": "remote", "url": "https://example.com/mcp" },
    },
  },
}
```

Put lasting instructions for a project in `AGENTS.md`; `/init` writes a first version for you.

In CI, set the key and run:

```bash
export SHANNON_API_KEY="sk-..."
shannon run "Review the last commit and list real problems only"
```

## Privacy

Your messages, and the files and command output the agent reads for them, go to the SHANNON API to be answered. Sessions are stored on your computer in `~/.local/share/shannon`. The program sends no usage statistics to anyone else.

## Build from source

You need [Bun](https://bun.sh) 1.4.

```bash
git clone https://github.com/Shannon-Tool/shannon-cli.git
cd shannon-cli
bun install
bun run dev                                      # run from source
SHANNON_VERSION=1.0.0 bun run build --single     # build for this computer
```

See [CONTRIBUTING.md](https://github.com/Shannon-Tool/shannon-cli/blob/main/CONTRIBUTING.md) for the layout of the code and the tests. Report security problems as described in [SECURITY.md](https://github.com/Shannon-Tool/shannon-cli/blob/main/SECURITY.md).

## License

[MIT](https://github.com/Shannon-Tool/shannon-cli/blob/main/LICENSE). SHANNON CLI is made by SHANNON LAB LLC and builds on the open source project OpenCode; see [NOTICE](https://github.com/Shannon-Tool/shannon-cli/blob/main/NOTICE).
