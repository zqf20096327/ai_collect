<img src="assets/logo/openctrl.svg" width="112" alt="openctrl logo: a pointer that moves in quick steps">

# openctrl

[![Downloads](https://img.shields.io/endpoint?url=https%3A%2F%2Fraw.githubusercontent.com%2Fmarketcalls%2Fopenctrl%2Fstats%2Fbadges%2Fdownloads.json)](https://github.com/marketcalls/openctrl/tree/stats)
[![Downloads in the last 30 days](https://img.shields.io/endpoint?url=https%3A%2F%2Fraw.githubusercontent.com%2Fmarketcalls%2Fopenctrl%2Fstats%2Fbadges%2Fdownloads-month.json)](https://github.com/marketcalls/openctrl/tree/stats)

Tell your computer what you want done, and openctrl does it in the apps you already use.

An open-source desktop app for **macOS and Windows**, with Linux to come, written entirely in Rust with a native interface.

> **Status: early.** 0.2.0 works, but it came out before the full benchmark, so nobody knows yet how often it does the right thing
> on a real computer. Watch it at first, and start with things that you can undo.

## Install

Load the file for your system from the [release page](https://github.com/marketcalls/openctrl/releases/latest):

| System | File | Then |
|---|---|---|
| Mac with Apple Silicon, macOS 14 or later | `openctrl-…-macos-arm64.dmg` | Open it, and pull openctrl into Applications |
| Windows 10 or 11, 64 bit | `openctrl-…-windows-x64-setup.exe` | Open it. If Windows says that it protected your PC, choose "More info", then "Run anyway": it does not know openctrl yet |

The first start shows which permissions openctrl needs and why, and lets you choose the AI. After that, Option + Space opens it on
a Mac, and Alt + Space on Windows.

The [documentation](docs/README.md) goes through everything: [start here](docs/guide/start-here.md),
[everything you can say](docs/guide/everything-you-can-say.md), [when something does not work](docs/guide/troubleshooting.md).
Coding agents begin with [AGENTS.md](AGENTS.md). What is new in each version: [changelog](docs/CHANGELOG.md).

## What it does

- **Work your apps for you:** open, click, type, fill in forms, move files, arrange windows
- **Write small programs and games for you,** in a folder of their own, and open them in your code editor and your browser
- **Chat with somebody until something is agreed,** if you ask for exactly that
- **Answer questions** about what is on your screen, and draw on it to show you what it means
- **Listen to a clip for you** if you ask what is said in it, and never to a call
- **Do simple things instantly,** without AI and without cost: "open Calculator", "click Save", "go back", "type hello", "replace
  five with six"
- **Remember tasks that worked,** so repeating them needs no AI either
- **Listen,** with speech recognized on your own computer unless you choose a cloud service. English, Spanish, Italian and
  Portuguese are built in, so they need no download. openctrl begins while you still speak: the app that you name first opens, and
  the AI already thinks. Nothing is pressed or sent before you have finished
- **Work without questions.** Your words are the yes, and what you did not ask for is left out. Whoever wants to be asked before
  something is paid, deleted or sent switches that on. Whoever comes from 0.1.0 keeps it on
- **Stop at once** when you press Esc twice, and pause when you move the mouse

## Use the AI you already have

- **Your own Claude Code, Codex, Antigravity or OpenCode.** openctrl uses it with the sign-in that it has. You enter no key and
  set nothing up. Its own tools stay off, and every click and key goes through the safety rules of openctrl. To change it, say
  for example "use Claude Code". The settings say who pays, and who keeps what it is sent.
- **The other way round, through MCP:** ask in your coding agent, and it works the apps on your screen through openctrl. Switch the
  MCP server on in the settings, under MCP, and copy the command for Claude Code or Codex, or the setup for any other app with MCP.
- **Any model from any provider** with your own API key, or a model that runs on your own computer. openctrl knows about 90
  services by name, with their newest models and prices, and any other works by its address.

openctrl costs nothing and reports nothing about you or how you use it. We only see how often each file was downloaded, because
the download page counts that.

## What we aim for

These are goals, not results. Real numbers will be published with a [benchmark](docs/benchmarks/README.md) that anyone can run.
[What was measured so far](docs/benchmarks/0.2.0.md) is little.

| | Goal |
|---|---|
| Memory while idle, before voice | 60 MB |
| Ready to type after the shortcut | 50 ms |
| Simple commands, from Return to action | 35 ms |
| Repeating a learned task | 10x faster than its first run |

A task done for the first time depends mostly on the speed of the AI model you choose.

## Plan

1. Core on macOS, with typed commands, coding agents, API keys and speech to text: done
2. The same on Windows: done, and both came out with 0.1.0. Next comes the full benchmark, and repairs of what it shows
3. Core on Linux
4. The rest of voice: a name that wakes it (done, in 0.2.0), spoken replies, more languages for commands without AI
5. Full desktop features: skills, files, calendar
6. More connections: browser extension, more help for local models
7. More ways to install and to update

Details: [documentation](docs/README.md) · [design of the first version](docs/design/core.md) · [all features and their
stages](docs/design/feature-coverage.md) · [changelog](docs/CHANGELOG.md)

## Openflare Technologies Ecosystem

This project is part of the **Openflare Technologies Ecosystem**, created by **Rajandran R** and developed and maintained by
**Openflare Technologies**.

Website: [openflare.in](https://openflare.in)

## License

[Apache License 2.0](LICENSE)
