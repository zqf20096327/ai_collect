<h1 align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/brand/SquadDive-Logo-on-Dark.svg">
    <img src="docs/brand/SquadDive-Logo-on-Light.svg" alt="SquadDive" width="300">
  </picture>
</h1>

<p align="center">
  <a href="https://github.com/kirandas-me/squaddive/actions/workflows/ci.yml"><img src="https://github.com/kirandas-me/squaddive/actions/workflows/ci.yml/badge.svg" alt="CI"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-black" alt="License: MIT"></a>
  <img src="https://img.shields.io/badge/macOS-14%2B-black?logo=apple" alt="macOS 14 or later">
  <img src="https://img.shields.io/badge/Swift-6-black?logo=swift&logoColor=white" alt="Swift 6">
  <img src="https://img.shields.io/badge/models-Claude%20%C2%B7%20OpenAI%20%C2%B7%20Gemini%20%C2%B7%20local-black" alt="Works with Claude, OpenAI, Gemini and local models">
</p>

<p align="center"><b>You talk. Your agents work in parallel.</b><br>
Open-source AI agents for macOS.</p>

<p align="center">
  <a href="https://squaddive.com/">squaddive.com</a> ·
  <a href="#install">Install</a> ·
  <a href="#see-the-squad-work">See it work</a> ·
  <a href="#how-it-works">How it works</a> ·
  <a href="#features">Features</a> ·
  <a href="#use-any-model">Models</a> ·
  <a href="#why-dive-solo">Compared</a> ·
  <a href="#safety">Safety</a> ·
  <a href="#faq">FAQ</a> ·
  <a href="docs/">Docs</a>
</p>

<p align="center">
  <img src="docs/media/in-parallel.webp" alt="An illustration made from pictures of real apps, with sample content: four agents working in four windows at the same time" width="960">
</p>

Tell your Mac what you need. Create a team of AI agents that work in parallel across your apps, each with its own labeled
cursor, so you can see who is working where. Hold Right Option to talk, or turn on Live mode and they act as you speak.

It's a native Swift app, free and open source, and it runs on **the model you choose**: Claude, OpenAI, Gemini or OpenRouter with
your own key, your ChatGPT plan, or a local model in Ollama or LM Studio. One is enough, and every agent can have its own.

> [!WARNING]
> **SquadDive is early, experimental software with real autonomy.** It can click, type, run shell commands and send messages
> for you. Read [Safety](#safety) first and keep backups. With an API key, **using it costs money** at your model provider.
> Spend and budgets are in Settings › Advanced › Usage.

## Quickstart

1. **Install it.** [Download the DMG](#install) or run the one-line installer.
2. **Meet your first agent.** You choose the name. Then pick a model, and turn on the two Mac permissions SquadDive asks for.
3. **Ask for something.** Press **⌥Space** and type, or hold **Right ⌥** and say it. Press **+** whenever you want another agent.

## Install

macOS 14 or later on Apple silicon.

<p>
  <a href="https://github.com/kirandas-me/squaddive/releases/latest/download/SquadDive.dmg"><img src="https://img.shields.io/badge/Download-SquadDive%20for%20macOS-black?style=for-the-badge&logo=apple" alt="Download SquadDive for macOS (DMG)"></a>
</p>

Or one line in Terminal. It checks the download's SHA-256 before it installs anything, and needs no sudo:

```bash
curl -fsSL https://raw.githubusercontent.com/kirandas-me/squaddive/main/install.sh | sh
```

**First open of the DMG.** SquadDive isn't signed with an Apple Developer ID yet, so macOS blocks the first open:

1. Drag SquadDive to Applications and open it once. macOS says it can't check it.
2. Open **System Settings › Privacy & Security** and click **Open Anyway**.

Once is enough, and the one-line installer skips it. After an update, macOS may ask for SquadDive's permissions again, until
the app is signed with a Developer ID.

**Official downloads.** SquadDive is published only on this repository's
[Releases page](https://github.com/kirandas-me/squaddive/releases) and through `install.sh`. There is no other download site
and no Homebrew package yet.

<details>
<summary><b>Check a download</b></summary>

With `SquadDive.dmg` and `SHA256SUMS` from the release in the same folder:

```bash
shasum -a 256 --ignore-missing -c SHA256SUMS
```

With the [GitHub CLI](https://cli.github.com), check that GitHub built it from this repository:

```bash
gh attestation verify SquadDive.dmg --repo kirandas-me/squaddive
```

`SquadDive.spdx.json` lists what is inside.

</details>

**Setup takes a minute or two.** You say what to call you, name your first agent and choose how you'll call them. Then you pick a
model: paste an [Anthropic](https://console.anthropic.com/settings/keys) or [OpenAI](https://platform.openai.com/api-keys) key
(saved in your Keychain), or connect another provider or a local model. Last come the two Mac permissions: Accessibility, which
macOS 27.3 calls System & App Protection Override, and Screen Recording. The first time you use your voice, SquadDive downloads its
speech model, about 0.5 GB, once.

<details>
<summary><b>Install it with an AI agent</b></summary>

A coding agent can install SquadDive for you, but only you can grant the Mac permissions, and they go to **SquadDive**, not to the
agent's terminal. The agent runs:

```bash
curl -fsSL https://raw.githubusercontent.com/kirandas-me/squaddive/main/install.sh | sh
```

You go through setup in the window that opens. After that the agent can check what's missing, with a next step for each problem:

```bash
/Applications/SquadDive.app/Contents/MacOS/SquadDive --doctor --json
```

</details>

<details>
<summary><b>Build it from source</b></summary>

You need the Command Line Tools (`xcode-select --install`), not Xcode.

```bash
git clone https://github.com/kirandas-me/squaddive.git squaddive && cd squaddive
make app                      # builds app/build/SquadDive.app, about 3 minutes the first time
make run                      # opens it
```

A stable signing identity (so macOS remembers permissions across rebuilds), keys in a `.env` file, optional integrations and
troubleshooting are in **[docs/SETUP.md](docs/SETUP.md)**.

</details>

## See the squad work

### You keep working while they do

Each agent has a pointer and a keyboard of its own for the window it works in. Yours stay yours.

<p align="center">
  <img src="docs/media/keep-working.webp" alt="An illustration made from pictures of real apps, with sample content: two agents working in their own windows while you write code in yours" width="960">
</p>

### Drop an agent on anything

Grab an agent from the dock and let go over a file, a folder, any window or any app: a document, a spreadsheet, a page in your
browser. That's its job now: no path to type, nothing to upload, no explaining which one you mean.

<p align="center">
  <img src="docs/media/drop-on-anything.webp" alt="An agent dropped on a file, then on a web page" width="880">
</p>

### Or drop a whole group

Hold **⇧** while you drag and agents gather in a small tray. Drop the tray on a file, a folder, any window or any app, say what
you need, and each one takes a part. They check each other and come back with one answer.

<p align="center">
  <img src="docs/media/group-on-a-folder.webp" alt="A group of agents dropped on a folder" width="880">
</p>

You can do the same out loud.

### Ask for a widget, and an agent makes it

The Board shows what you care about. Say what you want to keep an eye on: an agent finds the source, wires it up and picks the
right form, or writes a widget of its own when none fits. Ready-made widgets are one click away, beside the greeting. Widgets keep
themselves fresh, and if one needs an account or a key, the button for that is on the widget.

<p align="center">
  <img src="docs/media/board.webp" alt="The Board" width="880">
</p>

### Show it once

Press **Watch and learn** on the dock, or **⌃⌥W**, and do the task the way you always do. Name it when you're done. From then on
any agent can do it for you, as many times as it takes.

<p align="center">
  <img src="docs/media/watch-and-learn.webp" alt="A task done once by hand, then done by an agent" width="880">
</p>

### Add an agent

Press **+**, give them a name, and tell them what to look after. That's all it takes. Personality, model, voice and permissions are
there when you want them.

<p align="center">
  <img src="docs/media/new-agent.webp" alt="Adding an agent" width="880">
</p>

### Or just say "this"

Agents know what you're looking at: the app and window in front, the document or page that's open, and the text you've selected.
So you can talk the way you would to someone sitting next to you.

<p align="center">
  <img src="docs/media/say-this.webp" alt="An illustration made from pictures of real apps, with sample content: pointing at a file, a web page and a spreadsheet, and asking about each or for something done with it as this" width="960">
</p>

## How it works

```mermaid
flowchart LR
    I[You<br/>voice · command bar · chat<br/>drag and drop · phone · webhook] --> R
    R[Router<br/>one agent, several,<br/>or a group] --> A
    A[Agent loop<br/>streams the model,<br/>starts each tool as soon<br/>as its input is complete] --> G
    G{Policy gate<br/>allow · ask · deny} --> H
    H[Hands<br/>shell · AppleScript · AX tree<br/>browser · files · MCP<br/>mouse and keys last] --> M[Your Mac]
    M -->|results| A
    H --> L[Undo journal · audit log<br/>spend · run ledger]
    U[You move the mouse<br/>or type] -.->|pauses an agent<br/>that uses your screen| H
```

Everything runs in one native app: no server, no daemon. A request goes like this:

1. **You ask.** By voice, in the command bar, in a chat, by dropping an agent somewhere, or from your phone. Your words travel with
   what's on your screen at that moment, so "this" means something.
2. **It finds its agent.** A name at the start of a sentence sends that sentence to that agent, and several names start several
   agents. A group splits the work first. This part is code, not a model, so it takes no time.
3. **The agent works.** Each tool starts the moment the model has finished writing its input, so work begins before the reply ends.
4. **Every step passes the gate.** Rules in code decide whether a step runs, needs your OK or is refused. The model has no say in it.
5. **It's written down.** Changed files go to the undo journal, actions to the audit log and costs to the spend ledger. A run that is
   cut off by a crash or a restart can be picked up again.

### Four agents, one Mac

Your Mac has one pointer and one keyboard. SquadDive gives agents their own by sending clicks and keys to a window instead of to
the screen.

```mermaid
flowchart LR
    Y[You] -->|your pointer and keyboard| W0[The window you're in]
    A1[Agent 1] -->|own cursor and keys| W1[Chrome]
    A2[Agent 2] -->|own cursor and keys| W2[Numbers]
    A3[Agent 3] -->|own cursor and keys| W3[Keynote]
    A4[Agent 4] -->|own cursor and keys| W4[TextEdit]
```

- **One window per agent.** Each agent holds on to its window and browser tab, by the ID the system gives it. Cover it, move it or
  bring another one to the front, and the agent stays on the right one. If the window changed since the agent last saw it, it looks again
  before it clicks.
- **Two agents in one app** work in different windows of it. Where the app has only one keyboard, they take turns, and it goes back to
  the window you were in.
- **They talk.** Agents that work at the same time see what the others are doing and pass on what they find.
- **You see who is where.** Every agent has a labeled cursor in its own color. It fades when a window covers it, and never shows
  what's being typed.

### The cheapest hand first

Clicking on a picture of the screen is slow and easy to get wrong, so agents do it last:

| Order | Hand | Takes |
|---|---|---|
| 1 | Shell and files | milliseconds |
| 2 | AppleScript, without starting another program | milliseconds |
| 3 | The accessibility tree: read an app's window as text, act on an element by its number | tens of ms |
| 4 | Menus and keyboard shortcuts | tens of ms |
| 5 | Browser: tabs, pages and forms through the browser's own interfaces | tens of ms |
| 6 | A picture of the window, with mouse and keyboard | seconds |

The safety model, the voice pipeline and a map of the code are in [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md).

## Features

### The squad

- **As many agents as you like.** You name each one. Each has its own instructions, memory, model, voice and permissions.
- **Group chats.** Give a group one task and follow their conversation. They split it, check each other, and one gives you the answer.
- **Parts for each, in one sentence.** Name an agent before each part. One can wait for another's result.
- **They know what you told the others,** so you can refer to it without repeating it.
- **Helpers.** An agent can start temporary helpers for parts of a job and put the results together.

### Work on your Mac

- **In your own apps,** in the background, without moving your pointer or taking the front window.
- **In your browser,** or in a separate Chrome of their own for research and long jobs.
- **Files and documents.** Agents read and write spreadsheets, Word documents and PDFs. A canvas next to the chat shows the result.
- **Code.** A shell, scripts they write themselves, and the Claude Code and Codex CLIs as workers for big jobs.
- **Watch and learn.** SquadDive watches a repetitive task once and saves it as a routine that any agent can run. It replays in seconds, with no model calls.
- **Show me how.** Ask an agent to point instead of doing: its cursor circles the right place and waits for your click.

### On their own

- **Heartbeat.** Ask an agent to keep an eye on something. Every 30 minutes a cheap model looks over the list. When something needs
  doing, the agent does it and tells you. When nothing does, you hear nothing. There's a daily limit, $1 unless you change it.
- **Schedules.** "Every weekday at 9", or a loop that ends by itself once something is true.
- **Goals.** `/goal` keeps an agent working until an independent check agrees it's done.
- **Briefings and reminders.** A morning and an evening briefing, meeting prep, and reminders that can start an agent.
- **On your phone.** Telegram, iMessage and SMS. Agents can reach you there when you're away from your Mac.

SquadDive opens when you log in, so this works all day. It needs your Mac to be on. Both are switches in Settings.

### The Board

- **Ready-made widgets:** weather, meetings, email that needs a reply, flights, fares, to-dos, reminders, notes, water, feeds and more.
- **Your own:** charts, numbers, lists, countdowns, progress, counters, pictures, or a page an agent writes for you.
- **Fresh by themselves.** Widgets fed by a script, a web address or a connected service update without a model call.
- **Open to other tools,** through the local API and [MCP](#use-it-from-other-agents).

### Memory

- **Every agent remembers,** in plain files you can read and edit. The squad shares a map of people, places, projects and preferences.
- **Corrections stick.** "Always…" and "never…" become lasting rules.
- **Dreaming.** Once a night the squad sorts what it learned.

### Connections

- **77 services** with their own page: sign in, add a second account, and choose what agents may do with each one.
- **Any MCP server,** by its address or from the public registry. You can import the ones you use in Claude Desktop and Claude Code.
- **Skills and plugins.** Install a popular skill in one click, or add one from GitHub. They're checked for risky code first.

<table>
  <tr>
    <td width="50%"><img src="docs/media/tasks.png" alt="The Tasks page"></td>
    <td width="50%"><img src="docs/media/memory.png" alt="The Memory page"></td>
  </tr>
  <tr>
    <td align="center">Tasks</td>
    <td align="center">Memory</td>
  </tr>
  <tr>
    <td><img src="docs/media/connectors.png" alt="The Connectors page"></td>
    <td><img src="docs/media/group-chat.png" alt="A group chat"></td>
  </tr>
  <tr>
    <td align="center">Connectors</td>
    <td align="center">Group chat</td>
  </tr>
</table>

Every feature: [docs/FEATURES.md](docs/FEATURES.md).

## Voice that stays on your Mac

Hold **Right ⌥** and talk, say "Hey" and an agent's name, or turn on **Live mode** (⌃⌥L) and keep talking: each thing you say starts
while you go on with the next.

- **On your Mac.** Speech recognition (Parakeet) and the agents' voices (Phonon) run on the device. Your audio stays there and costs nothing.
- **A voice for each agent.** They sound different from the start. Agents that answer at the same moment take turns.
- **Instant commands.** "Scroll down", "next tab", "open Calculator" and "type hello" run without a model.
- **Change your mind.** "Open Safari, actually open Notes" opens only Notes.
- **Your language.** 25 European languages, or 30 with Qwen3, including Chinese, Japanese, Korean, Arabic and Hindi.
- **Other engines.** Apple's recognizer, Qwen3, Kokoro and macOS voices also run on your Mac. Google's cloud speech is there if you
  want it, and it's the only one that sends sound away.

## Use any model

| You have | What it runs on |
|---|---|
| An API key | Claude, OpenAI, Gemini, or anything on OpenRouter |
| A ChatGPT plan | Your plan, through the Codex CLI. No API key; usage counts toward your plan's Codex limit |
| Neither | A local model in Ollama or LM Studio, or any OpenAI-compatible server |

Give each agent its own model, and switch in the middle of a chat. Agents need a model that can use tools and has a context of 32k or
more.

### How fast, and what it costs

Nine jobs on a real Mac, each done twice: files, Word documents, code, and forms in an app. Code checks the results, not a model.

| Model | Right | Median time | Average cost |
|---|---|---|---|
| Claude Haiku 5.5 | 18 of 18 | 5.0 s | $0.0032 |
| Claude Sonnet 5.6 | 18 of 18 | 7.3 s | $0.0340 |
| GPT-6 Luna | 18 of 18 | 6.6 s | $0.0018 |

Three agents entering two orders each took 15.0 s at the same time and 32.6 s one after another, on Claude Haiku 5.5. The method, every
job and its limits are in [BENCHMARKS.md](BENCHMARKS.md). Run it yourself with `make bench`.

## The app

SquadDive lives in the Mac's Dock, the menu bar and the agent dock at the edge of your screen.

| | |
|---|---|
| **⌥Space** | Command bar: ask anything from any app |
| **Hold Right ⌥** | Talk |
| **⌃⌥L** | Live mode |
| **⌃⌥F** | The window: Board, chats, connectors, tasks |
| **⌘N** | New agent |
| **⌃⌥W** | Watch and learn |
| **⌃⌥Z** | Undo the last agent run |
| **⌥↩** · **⌥Esc** | Approve · deny |
| **Esc Esc** | Stop everything |

At rest, agents are black and silver. One that works lights up in its own color, and its letter breaks up into a moving orb. If you
see color, somebody is working or needs you.

## Use it from other agents

`SquadDive --mcp` is an MCP server for the SquadDive you have open. With it, Claude Code, Codex or any other MCP client can hand your
squad tasks and follow them, look at a window, act in apps, and fill the Board. To add it to Claude Code:

```bash
claude mcp add squaddive -- /Applications/SquadDive.app/Contents/MacOS/SquadDive --mcp
```

| Tools | What they do |
|---|---|
| `agents_list` | Who is in the squad, and what they're working on |
| `task_start` · `task_status` · `tasks_list` · `task_stop` | Hand over work, follow it and stop it |
| `look` · `act` | See a window, even a covered one, and click and type in it |
| `dashboard_add` · `dashboard_update` · `dashboard_set_data` and four more | Make widgets and keep them fresh |
| `reminder_add` · `reminders_list` · `notify` | Reminders and notifications |

The same trust mode, private apps and stop button apply to them. There's also a local API (`POST /api/ask`), `squaddive://` links and
webhooks, each webhook with a token of its own. See [docs/SETUP.md](docs/SETUP.md#optional-integrations).

## Why dive solo?

Freefall and Skydive let you control your Mac by voice. SquadDive lets you direct several agents at once, each with its own
cursor, tools and memory. Here's where each one stood in December 2026, from its own public pages. "Not stated" means we
couldn't find it there.

| | **SquadDive** | [OpenAI Skydive](https://help.openai.com/en/articles/20001745-using-skydive-on-your-mac) | [Grok Bot](https://grok.com/product/bot) | [Freefall](https://github.com/walidboulanouar/freefall) |
|---|---|---|---|---|
| Open source | Yes, MIT | No | No | Yes, MIT |
| Works on | Your Mac, in your own apps | Your Mac or Windows PC | Its own cloud computer | Your Mac |
| Models | Claude, OpenAI, Gemini, OpenRouter, and local ones | OpenAI | Not stated | Any, including local ones |
| What you pay | Your own API use, your ChatGPT plan, or nothing with a local model | ChatGPT Pro or Business Premium | A paid plan | Your own API use |
| Several agents at once | Yes, each with its own cursor and window | Not stated | Yes, each on its own cloud computer | [One acts at a time](https://github.com/walidboulanouar/freefall/blob/main/docs/release-notes/v0.3.0.md) |
| Agent group chat | Give a group one task and follow their conversation | Not stated | Not stated | Not stated |
| Drop agents and groups on a file, folder, window or app | Yes | Not stated | Not stated | Not stated |
| Speech recognition | On your Mac, cloud optional | Not stated | Not stated | Cloud by default, on-device optional |
| Undo file changes | Yes, a whole run at a time | Not stated | Not stated | Not stated |
| Runs on | macOS 14+, Apple silicon | macOS 26+, Windows | macOS, iOS, Slack, Teams | macOS 14+, Apple silicon; Windows and Linux in preview |

Want Linux or Windows? Freefall is a good pick. Want agents that run while your Mac is off? That's Grok Bot. Want several
agents working in your own apps next to you, in the open? That's SquadDive. If you came from HeyClicky or Clicky: same idea of an AI by
your cursor, but SquadDive is open source and there are several of them.

SquadDive isn't affiliated with any of these. Spotted something out of date? Open an issue or a pull request.

## Safety

SquadDive is built for autonomy, with a few guard rails that hold in every mode:

- **Trust modes.** Each agent is *autonomous*, *ask first* or in *dry run*. In ask-first mode anything that sends, deletes, pays,
  submits or writes outside safe places waits for your OK (⌥↩ approves, ⌥Esc stops). In dry run nothing is changed at all.
- **A deterministic policy gate** ([Policy.swift](app/Sources/SquadDive/Agent/Policy.swift)) decides what needs approval; the
  model never judges its own actions. A short hard-deny list (reading credential stores, `sudo`, turning off system
  security, answering macOS permission prompts) applies even to autonomous agents.
- **A sandbox on every command and script.** Shell commands, AppleScript and JavaScript for Automation run under a Seatbelt profile,
  with everything they start. It blocks reading and writing the Keychain, browser cookies, Messages and `~/.ssh`, and writing
  LaunchAgents. The strict level also confines writes to the working folder, blocks the network and stops scripts from controlling
  other apps. Approving an action never turns it off, and without a working sandbox nothing runs.
- **A vault for secrets.** Passwords and keys live in the Keychain. Agents can fill them into fields or pass them to commands
  as `$VAULT_NAME`, but never see the values. Typing anything else into a password field is refused.
- **Private apps.** Password managers, Keychain Access and macOS password and permission windows are left out of every picture and
  recording, and agents can't read them or work in them. Add any other app in Settings › Mac permissions.
- **Nothing sent twice, nothing typed in the wrong place.** If a run is cut off after something went out, the agent is held back from
  sending it again. If another window comes to the front, typing on your screen stops.
- **An audit log** of every action, approval and result, with undo and replay.

Undo covers files: the ones an agent edits, moves, deletes or names in a command, and the folder when it runs a known bulk
command. A script that changes files without naming them can slip past it, and nothing can unsend a message. Private apps have
limits too: a script that hides which app it means, or another program with its own screen access, can get around them.

The sandbox holds what an agent runs, not the apps it works in: an app that an agent operates on screen, or asks through a
script, has your access to files. Claude Code and Codex, when an agent hands them work, use their own protections, and connectors
run as you installed them. With `~/.ssh` closed, `ssh` and git over SSH have no key in Guarded and Strict; use HTTPS, or turn the
sandbox off for that agent. Keep the sandbox on, and keep backups.

More in [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md#safety). To report a vulnerability, see [SECURITY.md](SECURITY.md).

## What leaves your Mac

SquadDive stores agents, memory, chats, tasks and logs locally. Fresh installs use `~/.squaddive`. [Upgrades reuse your existing workspace.](docs/SETUP.md#where-things-live)

| Goes to the model provider you chose | Stays on your Mac |
|---|---|
| What you ask, the conversation and tool results | Your voice, unless you pick Google's speech engine: recognition and the agents' voices run here |
| With each request: the app and window in front, the open page or document, its selected and visible text, and the start of your clipboard | The audit log and the index of your files |
| Pictures of a window, only when an agent looks at it | Vault values (agents never see them) |
| What an agent looks up in its memory or the people you've added | Everything else in `~/.squaddive` |

Selections and clipboard contents that look like passwords or keys are left out, and so are private apps and password fields. A
password shown in plain text can still appear in a picture. With a local model, requests stay on the computer it runs on.

SquadDive has no server, no account and no telemetry. Besides your model provider, it contacts GitHub once a day to look for a new
version (you can turn that off) and Hugging Face once for the voice models (other speech engines are
downloaded only when you ask for them), plus whatever you connect or ask for, such as web pages, Google,
Telegram or MCP servers.

## FAQ

**Do I create the agents?** Yes. You name your first one during setup and add as many as you like. A name is enough;
you can also choose personalities, models, voices and permissions. Each agent has its own memory.

**Do I need an API key?** Not always. One key from Anthropic, OpenAI, Google (Gemini) or OpenRouter is enough. You can also use your
ChatGPT plan through the Codex CLI, or run without any key on a local model.

**Can I use my ChatGPT plan?** Yes. Install the Codex CLI, run `codex login` in Terminal and choose ChatGPT. SquadDive runs Codex in
the background and never reads its sign-in files. Usage counts toward your plan's Codex limit. Agents on the plan can't search the web
through the model.

**How good are local models?** It depends on the model. Agents need one that can use tools and has a large context (32k or more);
small ones handle simple requests but lose their way in long tasks.

**Does it work while I'm using my Mac?** Yes. Agents act in background windows through app APIs and macOS accessibility, so
clicks and keys go to the app's window, not your pointer. When an agent does need the screen, it pauses while you move the
mouse or type. Some actions in the same app take turns. Press Esc twice to stop every agent.

**What does it cost?** SquadDive is free and open source under the MIT license. You pay your model provider for what the agents use, and Settings › Advanced › Usage shows the
spend and lets you set a budget. For a sense of it, a small job costs about a third of a cent on Claude Haiku 5.5 and 3 cents on
Claude Sonnet 5.6 in our [benchmarks](BENCHMARKS.md), and three agents comparing a folder on Sonnet 5.5 cost 34 cents. Bigger models cost more.

**Which models?** Claude Opus 5.6, Sonnet 5.6 and Haiku 5.5, OpenAI's GPT-6.3 Astra, GPT-6.2 Sol, GPT-6.1 Terra and GPT-6 Luna,
and any other model from Gemini, OpenRouter, Ollama, LM Studio or your own server that can use tools.

**Can it undo what it did?** File changes, yes, one agent run at a time. A sent message stays sent, which is why *ask first*
mode exists.

**How do I update?** SquadDive tells you when there is a new version and installs it when you say so. It checks the download first and
waits until your agents are done. The one-line installer works too. Your agents, memory and settings stay.

**Something isn't working.** Settings › Mac permissions › Copy diagnostics gives you a report without keys or personal content to paste into an issue.

**Windows, Linux or Intel Macs?** Not supported. SquadDive is built on macOS accessibility, AppleScript and on-device speech.

## How we test

- **Unit tests** need no permissions, network or keys: the policy gate, undo, windows, cursors, speech, connectors, widgets and more.
- **On-device checks** run the real app: agents in covered windows, several cursors at once, drags onto Finder, and whether the sandbox
  blocks what it should. They make no model calls.
- **End-to-end probes** give real models real work and check what they made.

```bash
make test          # unit tests
make app           # build the app
make selftest      # on-device checks of the hands and the sandbox
make bench         # the benchmark, with your own key
```

More in [docs/TESTING.md](docs/TESTING.md).

## Documentation

| | |
|---|---|
| [SETUP](docs/SETUP.md) | Install, keys, permissions, signing, integrations, troubleshooting, uninstall |
| [FEATURES](docs/FEATURES.md) | What SquadDive does, with shortcuts and slash commands |
| [ARCHITECTURE](docs/ARCHITECTURE.md) | How it works, the safety model, a map of the code |
| [BENCHMARKS](BENCHMARKS.md) | Real jobs on three models: how many came out right, how long they took, what they cost |
| [TESTING](docs/TESTING.md) | Unit tests, on-device probes and screenshot runs |
| [SECURITY](SECURITY.md) | How to report a vulnerability |

## Contributing

Bug reports, ideas and pull requests are welcome. [CONTRIBUTING.md](CONTRIBUTING.md) has the setup, the conventions and how to send a
change. It's one SwiftPM package in `app/`, with no Xcode project, and every source file starts with a comment that says what it is for.

## License

[MIT](LICENSE). Third-party code and models are credited in [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).
