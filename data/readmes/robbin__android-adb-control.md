# Android ADB Control

[![CI](https://github.com/robbin/android-adb-control/actions/workflows/ci.yml/badge.svg)](https://github.com/robbin/android-adb-control/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Agent Skill](https://img.shields.io/badge/Format-Agent%20Skill-6f42c1.svg)](SKILL.md)

English | [简体中文](README.zh-CN.md)

An instruction-only Agent Skill for Android phone control via ADB: observe the UI, perform one action, verify the result, and decide the next step.

Authors: Fan Kai and Agent (Friday) · [MIT License](LICENSE)

## What It Does

- Launch apps, navigate screens, tap, swipe, long-press, and enter text.
- Inspect authorized UI content, traverse bounded lists, and reproduce manual test steps.
- Draft messages and execute explicit send actions only after clear user approval.

This is a skill loaded by an existing coding agent—not a standalone binary, MCP server, or background daemon. Basic control only needs ADB and an authorized device; custom-drawn UIs require screenshot capture plus a vision-capable model, and CJK text input optionally uses ADBKeyboard.

Not intended to bypass lock screens, CAPTCHAs, payment verification, or enterprise policies, nor for unattended monitoring, automated trading, or unbounded retries.

## Supported Agents

| Agent | User-level directory | Invocation |
| --- | --- | --- |
| Pi Agent | `~/.agents/skills/android-adb-control/` | `/skill:android-adb-control` |
| Codex CLI / IDE | `~/.agents/skills/android-adb-control/` | `$android-adb-control` or `/skills` |
| Claude Code | `~/.claude/skills/android-adb-control/` | `/android-adb-control` |
| OpenCode | `~/.agents/skills/android-adb-control/` | Ask to load `android-adb-control` via the native `skill` tool |

This table reflects skill format compatibility, not end-to-end physical device certification on all four hosts. The agent must be able to run local `adb` commands (and send screenshots to the model when vision is needed). Cloud sessions and remote containers do not automatically have local USB access.

## Installation

Examples below use Bash on macOS / Linux; on Windows, use official Android Platform-Tools and adapt paths and quoting.

### 1. Prepare ADB

Check first to avoid duplicate installations:

```bash
command -v adb
adb version
```

If missing, install [Android SDK Platform-Tools](https://developer.android.com/tools/releases/platform-tools). On macOS:

```bash
brew install --cask android-platform-tools
```

### 2. Install the Skill

Review the repository first. Pi, Codex, and OpenCode can share one copy:

```bash
mkdir -p "$HOME/.agents/skills"
git clone https://github.com/robbin/android-adb-control.git \
  "$HOME/.agents/skills/android-adb-control"
```

For Claude Code only, clone into `~/.claude/skills/android-adb-control`, or symlink the shared copy if already installed:

```bash
mkdir -p "$HOME/.claude/skills"
ln -s "$HOME/.agents/skills/android-adb-control" \
  "$HOME/.claude/skills/android-adb-control"
```

Check existing paths before overwriting. OpenCode also scans `.claude/skills`, so a symlink may trigger duplicate-name warnings; verify the resolved load path rather than keeping two copies.

### 3. Connect Your Device

Enable Developer Options and USB Debugging on your own phone, connect via USB, unlock manually, accept the RSA prompt, and verify:

```bash
adb devices -l
```

The device should show `device`. Target a specific serial whenever multiple devices are attached. Wireless debugging is optional—see [Troubleshooting](references/troubleshooting.md). Never expose an ADB port to the public internet.

## Usage

Start with a low-risk read-only task, for example in Pi:

```text
/skill:android-adb-control Open the system Settings home screen, confirm what is shown, and do not change any setting.
```

Or instruct the agent in natural language with explicit bounds:

```text
Use android-adb-control to type "I will reply shortly" in the specified test contact chat
and stop before sending. Do not tap Send or press Enter.
```

By default, the skill caps execution at 30 device-state-mutating actions and 5 minutes, reserving budget for cleanup/recovery. If a send outcome is uncertain, the agent stops instead of automatically resending.

## Safety and Limitations

- Operate only on authorized devices, Android users, and apps. Sending, purchasing, deleting, installing, exporting personal data, or changing security/network settings require explicit approval.
- Screenshots and UI XML dumps may contain private content; confirm your model provider's data/logging policy before sending them to cloud models, and never commit them to Git or public issues.
- Some ADBKeyboard builds accept broadcasts from other local apps. Use on trusted test devices only, never for credential entry, and restore the original input method afterward.
- Do not change screen sleep timers, toggle VPNs, or install helper APKs by default. Stop and report whenever state cannot be verified or restored.
- Skill instructions are not a technical sandbox; host permission controls and human oversight remain required. See [SECURITY.md](SECURITY.md) for security reporting.

## Documentation and Checks

- [SKILL.md](SKILL.md): Agent execution rules and workflow.
- [ADB Command Reference](references/adb-commands.md): Device/user scoping, input, capture, and recovery.
- [Troubleshooting](references/troubleshooting.md): USB, OEM quirks, wireless debugging, and VPN notes.
- [DroidClaw Notes](docs/droidclaw-notes.md): Sanitized design background and lessons learned.
- [Testing Checklist](docs/testing.md): Static verification and real-device acceptance checklist.

Run the offline static check (requires Bash, Git, and Python 3 or `uv`; touches no devices):

```bash
uv run --no-project python scripts/check_docs.py
```

## Credits and License

Inspired by [DroidClaw](https://github.com/unitedbyai/droidclaw); this repository is not an official DroidClaw runtime and does not distribute third-party APKs.

References: [ADB](https://developer.android.com/tools/adb) · [ADBKeyboard](https://github.com/senzhk/ADBKeyBoard) · [Agent Skills](https://agentskills.io/specification) · [Pi](https://github.com/earendil-works/pi/blob/main/packages/coding-agent/docs/skills.md) · [Codex](https://learn.chatgpt.com/docs/build-skills) · [Claude Code](https://code.claude.com/docs/en/skills) · [OpenCode](https://opencode.ai/docs/skills/)

Licensed under the [MIT License](LICENSE) by Fan Kai and Agent (Friday).
