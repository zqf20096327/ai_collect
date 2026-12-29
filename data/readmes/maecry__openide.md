# <img src="crates/openide/assets/icon/icon.png" width="36" alt=""> OpenIDE

**A native code editor laid out like VS Code, with an AI agent built in.** It is written in Rust, drawn on the GPU by [Rune](https://github.com/anomalyco/rune), Anomaly's UI library, and wears the opencode theme. There is no browser engine inside.

![OpenIDE with a Rust project: the file tree, the editor, the terminal and the agent](docs/screenshots/hero.png)

> **Early days.** OpenIDE is pre-alpha and made for Windows first; macOS and Linux are untested. It is an independent project, not affiliated with Microsoft, Anomaly, opencode or RSCode.

[Features](#features) · [Plug in a model](#plug-in-a-model) · [Build and run](#build-and-run) · [Keys](#keyboard-shortcuts) · [Status](#status-and-roadmap) · [Security](#security) · [Manual](docs/manual.md)

## Features

### The editor

Everything is where VS Code has it: menu bar, activity bar, side bar, tabs, panel and status bar. Pull the bottom edge of the editor up to open the panel, and down to close it.

- Tabs, preview tabs, and two editor groups side by side
- Find and replace in a file, and search and replace across the folder, with regular expressions
- Go to file, a command palette, and VS Code's default keys on Windows; your own go into `keybindings.json`
- The coloured file icons of Material Icon Theme
- Word wrap, line and block comments, moving and copying lines, untitled files
- Auto save, after a delay or on leaving the editor; it is off until you turn it on

![Two editor groups side by side](docs/screenshots/split.png)

![Search results across the folder, one of them open in the editor](docs/screenshots/search.png)

![The command palette with its keys](docs/screenshots/palette.png)

### An AI agent that asks first

The agent reads and searches the open folder, and **asks before every edit and every command**. An edit comes as a diff that you allow or deny. "Allow for session" stops the questions if you want that.

- Chat in the panel at the right (Ctrl+Alt+I)
- **Inline edit**: select code, press Ctrl+I, say what to change, then accept or reject the diff
- Works with any provider that has an OpenAI-compatible API, hosted or on your own computer
- API keys go into the Windows Credential Manager, never into a file

![The agent proposes an edit as a diff and waits for an answer](docs/screenshots/agent.png)

### Follow mode

Watch an agent work. Each file it changes comes up in the editor as a diff, then settles with marks beside the changed lines. This works for the built-in agent and for agents that run in the terminal: Claude Code, opencode, Codex, aider, Gemini CLI, Amp and Goose.

Your keyboard stays where it is, and a file you are typing in is not covered. `N files changed` in the status bar lists the changes and can revert them one by one.

![Follow mode shows what the agent just changed](docs/screenshots/follow.png)

### Terminal

A real terminal in the panel (Ctrl+`), with as many shells as you like. A Ctrl+click opens a file that is named in the output.

### Source Control

See what changed in a git repository, stage, unstage, discard and commit, and switch branches. Bars beside the line numbers show what differs from the last commit. Push, pull and merge are for the terminal.

![Source Control with a change open as a diff](docs/screenshots/scm.png)

### Language servers

Install `rust-analyzer`, `typescript-language-server`, `pyright`, `gopls` or `clangd` yourself, and OpenIDE uses it: problems, suggestions, parameter hints, hover, go to definition, references, rename and format. Other servers go into `config.json`. OpenIDE asks once for each folder before it starts any.

### Light and dark

It follows the system, or your choice in Settings.

![The same window in the light theme](docs/screenshots/light.png)

## Plug in a model

1. Open Settings (Ctrl+,) and press **Add Provider**.
2. Pick a preset (OpenAI, OpenRouter, Anthropic, Google Gemini, Groq, DeepSeek, Ollama, LM Studio), or **Custom** for any other address.
3. Paste the API key. A local server needs none.
4. Press **Fetch Models**, or type a model's name.
5. Click a model to use it.

![Settings with a provider and two models](docs/screenshots/settings.png)

The same in `%APPDATA%\openide\config.json`, where a key never goes. `key_env` can name an environment variable that holds it:

```json
{
  "providers": [
    {
      "name": "My provider",
      "base_url": "https://llm.example.com/v1",
      "key_env": "MY_PROVIDER_KEY",
      "models": ["my-model"]
    }
  ],
  "active": { "provider": "My provider", "model": "my-model" }
}
```

## Build and run

Download the zip from [the latest release](https://github.com/maecry/openide/releases/latest), unpack it and start `openide.exe`. There is no installer yet, and the download comes without the runtime for VS Code extensions.

To build it yourself you need Windows, and Rust 1.100 or newer with the MSVC tools. In the folder of this repository:

```sh
cargo run --release -p openide
```

To open a folder at once: `cargo run --release -p openide -- <folder>`. The first build takes a few minutes; the program is then `target/release/openide.exe`.

For work on the support of VS Code extensions, `python -I tools/exthost.py` (Python 3.12 or newer) makes the folder that their host runs from, `target/exthost`. It downloads about 180 MB, once. That folder is for developers and must not be passed on; see [releasing](docs/manual.md#releasing).

Source Control needs Git on the `PATH`. If a debug build prints `D3D12CreateDevice: The parameter is incorrect`, set the environment variable `WGPU_VALIDATION=0`.

## Keyboard shortcuts

| Keys | Action |
| --- | --- |
| Ctrl+Shift+P, F1 | Show all commands |
| Ctrl+P | Go to file |
| Ctrl+, | Settings |
| Ctrl+F, Ctrl+H | Find, replace in the file |
| Ctrl+Shift+F | Search in all files |
| Ctrl+I | Edit the selection with the agent |
| Ctrl+Alt+I | Go to the agent |
| Ctrl+\ | Split the editor |
| Ctrl+` | Show or hide the terminal |
| Ctrl+B, Ctrl+J | Side bar, bottom panel |
| Ctrl+Shift+G | Source Control |
| F12, Shift+F12 | Definition, references |
| F2, Shift+Alt+F | Rename the symbol, format the file |
| F8 | Next problem |

All of them, and how to set your own: [the manual](docs/manual.md#keyboard-shortcuts).

## Status and roadmap

**Works today:** all that is described above. It is checked by automated tests and by runs without a window. Not all of it was tried by hand in a real window; copying files between the file tree and the Windows Explorer, for one, was not.

**Not there yet:**

- a debugger, a minimap, and an editor for all settings (Settings has the models and the main editor options; the rest is `config.json`)
- several carets beyond Alt+click
- git push, pull and merge, making or deleting branches, and staging parts of a file
- more than two editor groups
- in language servers: code actions, peek, the symbols of a file, snippets
- an installer, and tested builds for macOS and Linux

**VS Code extensions: in progress.** You can install one from a `.vsix` file and use its commands, messages, output and items in the status bar; themes, languages, trees and web pages are still missing. See [Extensions](docs/manual.md#extensions) in the manual.

The limits of what does work are listed in [the manual](docs/manual.md#known-limits).

## Security

- **Keys** are kept in the Windows Credential Manager, each together with the server it was saved for, and are sent to no other.
- **Approvals:** the agent asks before each change and each command. Its file tools cannot leave the open folder; a command you allow runs with your rights.
- **What it reads is sent** to the provider you chose. It can read any text file in the open folder without asking, so also a `.env`.
- **Folders you do not trust:** opening one starts no program from it. OpenIDE looks for git changes only once you open Source Control there, as that can run programs which the repository names.
- **Language servers** can run code from a folder, so OpenIDE asks once for each folder. Nothing in the folder can name a server.

More in the manual: [the agent](docs/manual.md#what-the-agent-may-do), [saved keys](docs/manual.md#saved-keys), [language servers](docs/manual.md#language-servers).

## Credits and licence

OpenIDE is under the [MIT License](LICENSE). It builds on:

- [Rune](https://github.com/anomalyco/rune) and its opencode theme, by Anomaly (MIT)
- Material Icon Theme, for the file icons (MIT)
- [RSCode](https://github.com/rokartur/rscode), the model for the support of extensions

All notices: [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).
