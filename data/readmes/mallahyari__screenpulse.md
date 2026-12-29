# ScreenPulse

[![Tests](https://github.com/mallahyari/screenpulse/actions/workflows/tests.yml/badge.svg)](https://github.com/mallahyari/screenpulse/actions/workflows/tests.yml)
[![License: Apache 2.0](https://img.shields.io/badge/license-Apache%202.0-blue.svg)](LICENSE)
[![Buy Me a Coffee](https://img.shields.io/badge/Buy%20Me%20a%20Coffee-support-FFDD00?logo=buymeacoffee&logoColor=black)](https://buymeacoffee.com/mehdiyari)

Keep an eye on long-running work from your phone. ScreenPulse captures your Mac's screen, a window or a
cropped log region and sends it to **Telegram**, on demand or on a schedule. It also connects you to your
coding agents: they can report progress and ask you questions, and you can message the agent that's
already working in your terminal.

You control it from a **local web dashboard**, a **two-way Telegram bot**, and an **agent-friendly CLI**
(Claude Code, Codex, pi, shell scripts).

[![Watch the 30-second ScreenPulse demo: an agent reports progress, asks a question, and you answer from your phone](docs/images/demo-poster.jpg)](docs/demo.mp4)

**[▶ Watch the 30-second demo](docs/demo.mp4)**

## Contents

- [Features](#features)
- [How it works](#how-it-works)
- [Compared with Claude Code Channels](#compared-with-claude-code-channels)
- [Requirements](#requirements)
- [Install](#install)
- [Quick start](#quick-start)
- [Web dashboard](#web-dashboard)
- [Telegram bot](#telegram-bot)
- [CLI reference](#cli-reference)
- [Working with AI agents](#working-with-ai-agents)
- [Configuration](#configuration)
- [Security and privacy](#security-and-privacy)
- [Troubleshooting](#troubleshooting)
- [Development](#development)
- [Support](#support)
- [License](#license)

## Features

**Capture and monitor**
- **Display, window and cropped-region capture** with native macOS `screencapture` and Quartz.
- **HD PNG mode (`--hd`)** sends a lossless document, so small terminal text and metric tables stay sharp
  on your phone. The default is a fast JPEG photo.
- **Scheduling:** intervals (`--every 15m`), cron (`--cron "*/15 * * * *"`), auto-stop (`--until 4h`),
  skip-if-unchanged (`--only-if-changed`), and **stall alerts** when a log stops moving (`--stall-after 3`).
- **Keep-awake** (`caffeinate`) so the display doesn't sleep during a long run.

**Talk to your agents**
- **Agent updates:** agents send you text (`notify`) and screenshots (`snap`), tagged with the agent's name.
- **Ask-human:** an agent asks a question with buttons, you tap or type an answer, and it goes back to
  *that same agent*.
- **Message a running agent:** your Telegram message reaches the Claude Code session that's already
  working, mid-task, through a hook. No new process, no lost context.
- **Answer from an idle session:** if the agent is sitting at its prompt, a forked copy of the session
  answers right away.
- **Agent bridge:** chat with a headless Claude Code or pi agent in any project from Telegram or the
  dashboard.

**Local first**
- Everything runs on your Mac. The dashboard listens on `127.0.0.1` only, and the bot only answers your
  own chat.

## How it works

![ScreenPulse system design](docs/images/architecture.png)

One local daemon (`screenpulse serve`) owns the Telegram connection, the scheduler and the HTTP API, and
keeps shared state in SQLite (`~/.screenpulse/screenpulse.db`).

- **You → agent:** you send a Telegram message, the daemon stores it in that agent's inbox, and the
  ScreenPulse hook hands it to the running Claude Code session after its next tool call.
- **Agent → you:** the agent runs `screenpulse notify`, `snap` or `ask-human`. Notifications go straight
  to Telegram, and questions wait on the daemon for your answer.
- **Headless agents:** for one-off requests the daemon can start `claude -p` (or pi) in a project, or fork
  an idle session with `--resume --fork-session`.

The source of the diagram is [`docs/architecture.html`](docs/architecture.html); open it in a browser.

## Compared with Claude Code Channels

Anthropic's [Channels](https://code.claude.com/docs/en/channels) (a research preview) is the closest
official tool: a Telegram plugin that pushes your messages into a running Claude Code session. It's
the simpler choice if you only want to chat with one Claude Code session. ScreenPulse covers more:

| | Claude Code Channels | ScreenPulse |
|---|---|---|
| Which sessions you can reach | Only sessions launched with `claude --channels …`, while they run | Every interactive Claude Code session, once `screenpulse hook install` has run |
| Several agents at once | Not covered in the docs | Pick one with `/to`, by replying to its message, or from the picker |
| Agent asks you a question | Tool-permission prompts are relayed; you reply `yes <id>` | `ask-human` with answer buttons, an expiry and a default answer |
| Agents other than Claude Code | No | Any agent or script through the CLI (Codex, pi, shell) |
| Screenshots | Not covered in the docs | Screen, window or log region, on demand or on a schedule |
| Web dashboard | No | Yes, on 127.0.0.1 |
| Requirements | Claude login; Team and Enterprise owners must turn it on | macOS and a Telegram bot token |

Where Channels is ahead: it delivers into a session even when it's idle at its prompt. ScreenPulse
gives a working session your message after its next tool call, and answers for an idle one from a
forked copy of it. Comparison as of December 2026.

## Requirements

- macOS (capture uses `screencapture` and Quartz)
- Python 3.11 or newer, and [uv](https://docs.astral.sh/uv/)
- A Telegram account and a bot token from [@BotFather](https://t.me/BotFather)
- Optional: [Claude Code](https://claude.com/claude-code) or pi, for the agent features

## Install

Install straight from GitHub:

```bash
uv tool install git+https://github.com/mallahyari/screenpulse
screenpulse --help
```

Update later with `uv tool upgrade screenpulse`.

Or clone it, if you want to change the code or link the agent skill from your checkout:

```bash
git clone https://github.com/mallahyari/screenpulse.git
cd screenpulse
uv tool install -e .
```

## Quick start

1. **Create a bot.** In Telegram, message `@BotFather`, send `/newbot`, and copy the token.
2. **Connect it.** Run the setup wizard. It asks for the token, then detects your chat id (send your bot
   any message when it asks):
   ```bash
   screenpulse init
   ```
   You can also do this in the dashboard under **Settings & Doctor**.
3. **Allow screen capture.** Open **System Settings → Privacy & Security → Screen Recording** and turn it
   on for your terminal app. Restart the terminal if macOS asks.
4. **Start the daemon.** This runs the dashboard, scheduler and Telegram bot:
   ```bash
   screenpulse serve
   ```
   Open **http://127.0.0.1:7842**.
5. **Check everything.**
   ```bash
   screenpulse doctor
   ```
6. *(Optional)* **Run at login** as a macOS LaunchAgent:
   ```bash
   screenpulse service install
   screenpulse service status
   screenpulse service logs
   ```

## Web dashboard

![ScreenPulse dashboard: capture controls, recent captures, and active schedules](docs/images/dashboard.png)

The dashboard at **http://127.0.0.1:7842** has these pages:

| Page | What it's for |
|---|---|
| **Monitor Desk** | Capture and send now, recent captures, active schedules, quick text note, activity log |
| **Targets & Loupe** | Live preview of displays and windows, and a Retina-aware drag-to-crop region picker |
| **Schedules** | Create, pause, resume, run and delete schedules, with presets and stall alerts |
| **Contact Sheet** | Gallery of past captures with a lightbox, resend, and HD resend |
| **Agent Bridge** | Chat with a headless Claude Code or pi agent in a project, and switch provider or permission mode |
| **Settings & Doctor** | Telegram setup wizard, permission checks, and config |

The header has the keep-awake toggle and a button to pause all schedules.

![Schedules page: create form and configured schedules](docs/images/schedules.png)

## Telegram bot

The bot long-polls Telegram, so there's no webhook or public URL. It only responds to the `chat_id` in
your config. Send `/help` at any time for the full list.

![Telegram control panel opened with /menu, with buttons for snaps, windows, projects, status and keep-awake](docs/images/telegram-control-panel.png)

### Commands

| Command | What it does |
|---|---|
| `/menu` (or `/start`) | Control panel with quick buttons |
| `/help` | List every command |
| `/status` | Live status card with pause and keep-awake toggles |
| `/snap [display\|window\|id] [hd]` | Capture now, e.g. `/snap`, `/snap hd`, `/snap Ghostty hd` |
| `/windows` | Tap-to-capture picker for displays and windows |
| `/watch <interval> [target] [hd]` | Quick schedule, e.g. `/watch 15m Ghostty hd`; `/watch off` stops it |
| `/pause`, `/resume` | Pause or resume all schedules |
| `/to`, `/agents` | Pick which running agent your next messages go to |
| `/pending` | Questions your agents are waiting on |
| `/answer [id] <text>` | Answer a question without using Reply |
| `/ask <prompt>` | Send a prompt to the headless agent in the active project |
| `/projects [recent\|search]` | Tap-to-pick project for the agent bridge |
| `/project <name\|#\|path>` | Switch project directly |
| `/agent` | Switch agent provider (Claude Code or pi) and permission mode |
| `/new` | Start a fresh agent conversation |
| `/cancel` | Stop a running agent turn |

### Messages without a command

You don't need commands to talk to agents. When you type a plain message, the bot routes it:

1. **An agent is waiting on a question:** the bot asks whether your message answers it.
2. **You picked an agent recently:** the message goes to that agent. Your pick lasts 30 minutes.
3. **Agents were active in the last 2 hours:** the bot shows a picker with those agents, plus a new
   headless agent.
4. **Otherwise:** it goes to the headless agent bridge, if that's turned on.

**Reply** (swipe left) to anything an agent sent you, and the message goes straight to that agent.

<table>
  <tr>
    <td width="50%"><img src="docs/images/telegram-agent-picker.png" alt="A plain message, and the bot asking which agent it is for"></td>
    <td width="50%"><img src="docs/images/telegram-message-agent.png" alt="The message delivered to the running Claude Code session, and the agent's answer"></td>
  </tr>
  <tr>
    <td>You type a plain message; the bot asks which agent it's for.</td>
    <td>The running Claude Code session gets it after its current step and answers.</td>
  </tr>
</table>

## CLI reference

Most commands accept `--json` for clean, parseable output.

| Command | What it does |
|---|---|
| `screenpulse init` | Setup wizard for Telegram and macOS permissions |
| `screenpulse doctor` | Check permissions, Telegram, displays, and the daemon |
| `screenpulse displays` / `windows` | List capture targets |
| `screenpulse snap` | Capture now and send (`--display`, `--window`, `--region x,y,w,h`, `--hd`, `--caption`, `--save-only`) |
| `screenpulse notify "<text>"` | Send a text message (`--reply-to <id>` to answer an inbox message) |
| `screenpulse ask-human "<question>"` | Ask on Telegram and wait for the answer |
| `screenpulse human wait\|list\|answer\|cancel` | Manage questions agents asked you |
| `screenpulse inbox` | Pick up Telegram messages sent to you, for agents without the hook (`--peek`) |
| `screenpulse agents` | Agents seen in the last 24 hours and their queued messages |
| `screenpulse hook install\|uninstall\|status` | Manage the Claude Code hook |
| `screenpulse ask "<prompt>"` | Run a headless Claude Code or pi turn in a project (`--project`, `--new`) |
| `screenpulse schedule add\|list\|pause\|resume\|delete\|run` | Manage scheduled captures |
| `screenpulse awake on\|off\|status` | Keep the display awake (`--for 4h`) |
| `screenpulse service install\|uninstall\|status\|logs` | Run the daemon at login |
| `screenpulse serve` | Start the daemon (`--port`, `--host`, `--no-bot`) |
| `screenpulse version` | Print the version |

### Examples

```bash
# Capture a window as a lossless PNG and send it
screenpulse snap --window "Ghostty" --hd --caption "Step 5000 loss curve"

# Capture just a region of the screen (points, from the top-left)
screenpulse snap --region 0,400,900,500 --hd

# Send a text alert from a script
screenpulse notify "Training finished. Eval WER 5.8%"

# Watch a log window every 15 minutes for 4 hours, alert if it stops changing
screenpulse schedule add --name cloud-run --every 15m --window "Ghostty" \
  --hd --until 4h --stall-after 3

# Daily capture with cron, skipped when nothing changed
screenpulse schedule add --name wandb --cron "0 9 * * *" --display 1 --only-if-changed

# Keep the Mac awake while you're away
screenpulse awake on --for 4h
```

## Working with AI agents

### Install the agent skill

[`SKILL.md`](SKILL.md) teaches an agent when and how to use ScreenPulse. Link it into your agent's
skills folder (run from the repo folder):

```bash
mkdir -p ~/.claude/skills/screenpulse
ln -sf "$PWD/SKILL.md" ~/.claude/skills/screenpulse/SKILL.md
```

Messages from agents are tagged with the agent's name (`[Claude Code]`, `[Pi]`, `[Codex]`, …), detected
from the environment or set with `--agent`.

### Ask-human: an agent asks you a question

```bash
screenpulse ask-human "Loss diverged at step 4k. Roll back?" \
  --choice "Roll back" --choice "Keep going" --expires 2h --default "Keep going" --json
```

You get the question on Telegram with buttons. Tap one, or reply with text, and the answer is printed to
the agent's stdout.

<table>
  <tr>
    <td width="50%"><img src="docs/images/telegram-question.png" alt="An agent's progress update, a screenshot of its training log, and a question with three answer buttons"></td>
    <td width="50%"><img src="docs/images/telegram-answered.png" alt="The same question marked Answered, followed by the agent's confirmation"></td>
  </tr>
  <tr>
    <td>The agent reports progress, sends a screenshot, and asks a question.</td>
    <td>You tap an answer; the agent gets it and carries on.</td>
  </tr>
</table>

If the agent stops waiting before you answer, it picks the answer up later with
`screenpulse human wait <id>`. You can also answer from a terminal with `screenpulse human answer`.

| Exit code | Meaning |
|---|---|
| `0` | Answered, or expired and `--default` was used |
| `1` | Runtime or Telegram error |
| `2` | Config error, or the daemon isn't running |
| `3` | Still waiting after `--timeout`; call `human wait <id>` |
| `4` | Expired with no default, or cancelled |

Details: [`docs/ask-human.md`](docs/ask-human.md).

### Message an agent that's already running

```bash
screenpulse hook install     # adds the hook to ~/.claude/settings.json, keeping your other hooks
screenpulse hook status
screenpulse agents           # who you can message right now
```

With the hook installed, every interactive Claude Code session registers itself with ScreenPulse. On
Telegram, reply to that agent's message, pick it with `/to`, or just type and choose it from the picker.

- **While it's working:** the hook gives the session your message after its next tool call. If it was
  about to finish, the hook keeps it going so it can respond.
- **When it's idle at its prompt:** tap **⚡ Answer now from a copy of this session**. A forked copy with
  the same history answers right away, and the live session is told what it said.
- **Agents replying:** `screenpulse notify --reply-to <id> "..."` threads the reply under your message.

Agents without the hook (pi, Codex, scripts) can poll with `screenpulse inbox`. Details:
[`docs/inbox.md`](docs/inbox.md).

## Configuration

Settings live in `~/.screenpulse/config.toml`, written by `screenpulse init` and the dashboard with
`0600` permissions. Set `SCREENPULSE_HOME` to use a different folder. The values below are the defaults.

```toml
[telegram]
bot_token = "123456:ABC..."
chat_id = "123456789"
bot_enabled = true
default_hd = false

[capture]
default_target_type = "display"   # display | window | region
default_target_value = "1"
jpeg_quality = 88
photo_max_width = 1920
skip_when_locked = true           # don't capture a locked screen
notify_on_lock = false

[server]
host = "127.0.0.1"
port = 7842

[retention]
max_captures = 200
max_days = 7

[scheduler]
paused = false

[agent]
enabled = true                    # headless agent bridge
provider = "claude"               # claude | pi
permission_mode = "auto"          # plan | acceptEdits | auto | bypassPermissions
projects_root = "~/projects"
default_cwd = "~/projects"
model = ""
timeout_seconds = 300
plain_text_to_agent = true        # plain Telegram text may go to the bridge
continue_latest = false           # resume the latest CLI session in the project
```

## Security and privacy

- **Local only.** The dashboard binds to `127.0.0.1`. It rejects requests with an unexpected `Host` header
  and cross-site writes, which blocks DNS-rebinding and CSRF attacks from web pages.
- **One chat.** The bot ignores every chat except your configured `chat_id`.
- **Your data stays on your Mac.** Captures, the database and config are in `~/.screenpulse`. Old
  captures are pruned by the retention settings. Images leave your Mac only when they're sent to Telegram.
- **The agent bridge runs real agents.** Messages to the bridge can edit files in your projects with the
  configured permission mode. Set `[agent] enabled = false` if you only want capture and notifications.
- **Agent answers are data.** `SKILL.md` tells agents to treat your answer as the decision for that one
  question, not as new general instructions.

## Troubleshooting

| Problem | Fix |
|---|---|
| Captures fail with "could not create image" | Give your terminal (or the LaunchAgent's Python) **Screen Recording** permission, then restart it |
| `ask-human` exits with code 2 | The daemon isn't running; start `screenpulse serve` or `screenpulse service install` |
| The bot doesn't respond | Run `screenpulse doctor`; check the token and `chat_id`, and that only one daemon is polling |
| A running agent doesn't see your message | Run `screenpulse hook status` and `screenpulse agents`; the session needs the hook and a recent tool call |
| Window not found | Run `screenpulse windows` and pass the window id or part of the app name or title |

## Development

```bash
uv sync --extra dev
uv run pytest
```

Design notes: [`docs/ask-human.md`](docs/ask-human.md), [`docs/inbox.md`](docs/inbox.md),
[`DESIGN.md`](DESIGN.md) (dashboard visual system).

The full command reference, with every flag, is in [`COMMANDS.md`](COMMANDS.md).

## Support

If ScreenPulse saves you trips back to your desk, you can [buy me a coffee](https://buymeacoffee.com/mehdiyari). ☕

## License

ScreenPulse is licensed under the [Apache License 2.0](LICENSE). You can use, modify and redistribute it,
including commercially. If you redistribute it or a work based on it, you must keep the copyright notice
and include the [`NOTICE`](NOTICE) file, which credits the original project.

Copyright 2026 Mehdi Allahyari.
