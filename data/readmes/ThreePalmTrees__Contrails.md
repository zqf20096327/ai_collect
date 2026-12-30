# Contrails ✈️

### Preserve your coding agent trails

[![License](https://img.shields.io/github/license/ThreePalmTrees/Contrails)](LICENSE)
[![Latest Release](https://img.shields.io/github/v/release/ThreePalmTrees/Contrails)](https://github.com/ThreePalmTrees/Contrails/releases/latest)

<p align="center">
  <img width="150" src="logo_readme.png" alt="Contrails logo">
</p>

Contrails is an open source desktop app for macOS, Windows and Linux. It watches your coding agent sessions and saves each one as readable Markdown inside your project.

<i>Contrails, short for "condensation trails", are the trails left behind by aircraft at high altitudes.</i>

![Contrails Screenshot](screenshot.png)

## Why Contrails

Coding agents forget everything between sessions: the reasoning behind a fix, the approaches that failed, the corrections along the way.

- Keeps that reasoning in your repository, next to the code
- Gives an agent the background of earlier work: attach a contrail to a new session
- Works in the background while you use your agents as usual

## Supported agents

| Agent | Reads sessions from |
|---|---|
| <img src="logos/claude.svg" width="14" alt="">&nbsp;Claude&nbsp;Code | `~/.claude/projects/` |
| <img src="logos/openai.svg" width="14" alt="">&nbsp;Codex | `~/.codex/` or `$CODEX_HOME` |
| <img src="logos/copilot.svg" width="14" alt="">&nbsp;GitHub&nbsp;Copilot&nbsp;CLI | `~/.copilot/` or `$COPILOT_HOME` |
| <img src="logos/copilot.svg" width="14" alt="">&nbsp;GitHub&nbsp;Copilot&nbsp;in&nbsp;VS&nbsp;Code | VS Code's workspace storage |
| <img src="logos/opencode.svg" width="14" alt="">&nbsp;OpenCode | `~/.local/share/opencode/` or `$OPENCODE_DB` |

One project can use several agents at the same time.

## Install Contrails

Download the zip for your system from the [latest release](https://github.com/ThreePalmTrees/Contrails/releases/latest) and unzip it.

### macOS

Requires macOS 12 (Monterey) or later.

1. Drag `contrails.app` to your Applications folder.
2. Run this once, because the app is not notarized by Apple:

```bash
xattr -cr /Applications/contrails.app
```

3. Open Contrails.

### Windows

Run `contrails.exe`.

If no window appears, install the [Microsoft Edge WebView2 runtime](https://developer.microsoft.com/microsoft-edge/webview2/). Windows 10 and 11 normally include it.

### Linux

```bash
chmod +x contrails
./contrails
```

Contrails needs GTK 3 and WebKit2GTK 4.1. If they are missing:

- Ubuntu/Debian: `sudo apt install libgtk-3-0 libwebkit2gtk-4.1-0`
- Fedora: `sudo dnf install gtk3 webkit2gtk4.1`

## Use Contrails

1. Click **Add project** and pick one of the projects Contrails found.
2. Keep Contrails open. New and changed sessions are saved to `contrails/` in your project.
3. Click **Process All Now** to also save the sessions you had before.

In **Settings** you can leave out thinking, tool calls or sub-agent content.

We suggest committing `contrails/`. Read a contrail before you publish it: it can contain anything the agent saw, including secrets.

### Good to know

- **Claude Code:** Contrails adds a Stop hook to `.claude/settings.local.json` in your project, and turns on `showThinkingSummaries` there while saving thinking is on. The hook is removed when you remove the project from Contrails.
- **Codex:** thinking is only saved if `model_reasoning_summary = "detailed"` is set in `~/.codex/config.toml`. Compressed (`.jsonl.zst`) sessions and sessions in the older format are not supported.
- **Deleted sessions:** the contrail stays. For Codex, Copilot CLI and VS Code, a note at the top says the session was deleted.

## Your data

Contrails has no accounts, and your sessions stay on your computer. Projects and settings are stored in:

| System | Folder |
|---|---|
| macOS | `~/Library/Application Support/contrails/` |
| Windows | `%APPDATA%\contrails\` |
| Linux | `~/.config/contrails/` |

### Telemetry

Release builds send anonymous usage data through [PostHog](https://posthog.com/), such as the number of projects and the agents used. It never includes file contents or conversation text.

You can turn it off in **Settings**. Contrails then only sends a signal at launch with the app version, system and processor type, without a device ID.

## Report a problem

[Open an issue](https://github.com/ThreePalmTrees/Contrails/issues/new) with the agent you use, your Contrails version (shown in **Settings**), the steps to reproduce, and what you expected to happen.

## License

Contrails is released under the [MIT License](LICENSE).

Want to contribute? See [CONTRIBUTING.md](CONTRIBUTING.md).
