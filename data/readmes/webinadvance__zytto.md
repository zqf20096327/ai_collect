<div align="center">

<h1>
<picture>
<source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/webinadvance/zytto/main/assets/logo-dark.svg">
<img src="https://raw.githubusercontent.com/webinadvance/zytto/main/assets/logo.svg" width="300" alt="Zytto">
</picture>
</h1>

### Your AI doesn't need to know who John Smith is

Zytto masks private data on your computer before Claude Code, Antigravity CLI and Codex CLI send it.<br>
The AI works with placeholders. You see the real values.

[![PyPI](https://img.shields.io/pypi/v/zytto?style=flat-square&labelColor=1b2240&color=22a5c4&label=pypi)](https://pypi.org/project/zytto/)
[![Tests](https://img.shields.io/github/actions/workflow/status/webinadvance/zytto/test.yml?branch=main&style=flat-square&labelColor=1b2240&label=tests)](https://github.com/webinadvance/zytto/actions/workflows/test.yml)
[![Linux, macOS, Windows](https://img.shields.io/badge/runs_on-Linux_%7C_macOS_%7C_Windows-7b3fa8?style=flat-square&labelColor=1b2240)](https://github.com/webinadvance/zytto#install)
[![License: MIT](https://img.shields.io/badge/license-MIT-7b3fa8?style=flat-square&labelColor=1b2240)](https://github.com/webinadvance/zytto/blob/main/LICENSE)

<img src="https://raw.githubusercontent.com/webinadvance/zytto/main/assets/code-mode.png" width="820" alt="The same log twice. Left, your log: IP addresses, email, name, phone, address, card, key, password and IBAN are readable. Right, what the AI sees: placeholders in their place, while times, the error, the file and the line stay.">

<sub>Real output of the Code mode. The values in the log are invented.</sub>

</div>

You ask "Why can't John Smith log in?" Your AI tool opens `users.csv`, and his name, phone and password are on a server you don't control. With Zytto it gets `PERSON_7e4ee2b2`, and that is all it needs.

## Install

You need [Claude Code](https://code.claude.com/docs), [Antigravity CLI](https://antigravity.google/docs/cli/overview) or [Codex CLI](https://github.com/openai/codex), signed in, and about 1.3 GB of disk. That is enough for the Code mode. The other two need AI models: 1.9 GB more, downloaded when you first choose one of them, and about 3 GB of memory.

**Linux and macOS** (Apple silicon)

```sh
curl -LsSf https://raw.githubusercontent.com/webinadvance/zytto/main/install.sh | sh
```

**Windows**

```powershell
powershell -ExecutionPolicy Bypass -c "irm https://raw.githubusercontent.com/webinadvance/zytto/main/install.ps1 | iex"
```

## Use

Put `zytto` in front of the command you already use:

```sh
zytto claude   # or: zytto agy, zytto codex
```

A menu asks how to hide your data. Choose with the arrow keys and press Enter:

| Mode | Best for | How it works |
|---|---|---|
| **Documents (AI)** | Mails, contracts, customer data | AI models on your computer find names, companies and addresses. A window asks you about doubtful ones |
| **Code** (alpha) | Source code and logs | No AI, almost no wait. Hides every word it doesn't know |
| **Max** (alpha) | When privacy matters more than speed | Both together, with all dates and places. The AI understands a little less |

Then work as usual. Zytto remembers your choice for each folder.

> [!WARNING]
> This is a beta. **No mode finds everything.** Try it with invented examples first, and don't rely on it as your only protection.

## How much each mode hides

<!-- code results -->
| Hidden by itself | Code | Documents (AI) | Max |
|---|---|---|---|
| Private data in project files: SQL, .env, JSON, CSV, YAML, logs, diffs | 99.7% | 99.8% | 100.0% |
| Names of clients in source code | 94.4% | 33.3% | 96.2% |
| The same if the name is an ordinary word, such as Bluebird | 25.4% | 28.7% | 57.2% |
| Private data in documents | 86.0% | 97.6% | 99.3% |
| Dates in documents. Code: only if ticked in `zytto config` | 88.5% | 0.7% | 89.9% |
| Harmless words of code hidden by mistake | 1.8% | 4.1% | 5.6% |
| Time for a new file of 10,000 characters | 0.04 s | 4.69 s | 4.91 s |
<!-- /code results -->

Tested on invented data. **A client whose name is an ordinary word? Add it with `zytto hide`, and every mode hides it from then on.**

## Flags

You don't need any. Add them after the command, together with those of the client itself: `zytto claude --zytto-code --continue`.

| Flag | What it does |
|---|---|
| `--zytto-ai`, `--zytto-code`, `--zytto-max` | Starts in this mode, without the menu |
| `--zytto-log` | Keeps a copy of what is sent. Look at it with `zytto watch`, or let `zytto check` search it for leaks |
| `--no-review` | Documents: never asks, only hides |
| `--zytto-strict` | Documents: also hides all dates, all places and partial names |

<details>
<summary>More flags</summary>

| Flag | What it does |
|---|---|
| `--zytto-preview` | Shows you each request and waits for your OK |
| `--zytto-scan=FOLDER` | Checks a folder first and lets you pick what to hide, then starts. Not with Code |
| `--zytto-images` | Documents: sends images and PDFs as they are, **unchecked**. Claude only |
| `--zytto-type` | Lets the AI type real values into windows, but no passwords. Hyprland on Linux only |

Scripts and calls such as `claude -p` never see the menu. Without a flag they use Documents.

</details>

## Commands

| Command | What it does |
|---|---|
| `zytto hide` | Words that are always hidden, in every mode, such as a client called Bluebird. `--list` shows and removes them |
| `zytto mail` | Lets the AI search and read your mail, anonymized. It cannot send or delete |
| `zytto mcp` | Shows your MCP servers. Tick those you trust, the others are off |
| `zytto config` | Code: chooses what is hidden, such as dates, and which word lists are used |
| `zytto update` | Installs the newest version |

<details>
<summary>More commands</summary>

| Command | What it does |
|---|---|
| `zytto scan FOLDER` | Checks a folder and lets you pick what to hide |
| `zytto check` | Looks for private data that got through in your last session with `--zytto-log`. Claude and Codex |
| `zytto watch` | Shows what really leaves your computer, for sessions started with `--zytto-log` |
| `zytto forget` | Removes one saved choice, `--all` removes all |
| `zytto clear` | Deletes everything Zytto saved: key, choices, mail password, cache and logs |
| `zytto setup` | Repairs the installation. `--documents` adds PDFs and images, `--models` the AI models |

</details>

## Good to know

- **Everything is checked on your computer.** The AI gets stand-ins such as `PERSON_7e4ee2b2`, and you see the real values.
- **Images and PDFs** are read on your computer, and only their anonymized text is sent. If you left this out at the installation: `zytto setup --documents`.
- **Connected tools (MCP servers)** get the real names and contacts **you type**, so that they can search for them. Every session starts with a list where you tick those to use, and it remembers your last choice. The AI gets their answers anonymized. Connectors added on claude.ai are off.
- **Shell commands** can receive real values, but not the passwords that Zytto recognizes. Read them before you approve.
- **Still visible**: what a text is about, also in the memory and CLAUDE.md that Claude Code sends every time, and names of repositories. In Documents also recent dates, and towns that stand alone.

<a name="experimental---zytto-code"></a>
## Code and Max

They are new and can change. Code keeps what is known to be harmless and hides the rest:

| Your code | What the AI gets |
|---|---|
| `class FerrettoInvoice(Invoice):` | `class NAME_e0a4d14eInvoice(Invoice):` |
| `# ask Marco Ferretto, 059 1234567` | `# ask NAME_fa8a70cc NAME_e0a4d14e, ID_2c66cf2a` |
| `DB_PASSWORD=Tulip!77river` | `DB_PASSWORD=SECRET_dbcab6af` |
| `if (order.status === "paid") return total * 0.9;` | the same |

- **The AI can still work.** It got 73 of 75 invented tasks exactly right, from bug fixes to reading logs. [Repeat it](https://github.com/webinadvance/zytto/blob/main/bench/code_lab/README.md)
- **Typos are corrected.** A mistyped word is in no dictionary and would be hidden. In what you type, in English and Italian, most are corrected first: `puhs teh brnach` reaches the AI as `push the branch`. Files and logs are never changed.
- **A client called like normal words**, such as Bluebird, can stay readable in every mode. [Add it to a text file](https://github.com/webinadvance/zytto/blob/main/zytto/code/patterns/README.md), and Code and Max hide it everywhere.
- **Numbers of up to 6 digits** stay readable.

## Test results

Everything is measured with invented people and can be repeated.

<details>
<summary>Documents mode: by kind of data, and speed</summary>

<!-- results -->
Version 0.3.0b28, 2026-12-27, invented people only.

| Tested on | Private values | Hidden by itself | Hidden, or it asks you |
|---|---|---|---|
| 400 public documents written by others | 1,659 | **97.1%** | 97.7% |
| 336 requests of our own test sessions | 2,015 | **99.8%** | 99.8% |

**By kind of data**, in the public documents:

| Kind | Values | Hidden by itself | |
|---|---|---|---|
| Names | 485 | `███████████████████░` | 95.2% |
| Companies | 372 | `███████████████████░` | 95.6% |
| Addresses | 188 | `███████████████████░` | 98.4% |
| Phones and emails | 251 | `████████████████████` | 100% |
| Birth dates | 39 | `████████████████████` | 100% |
| Bank data | 59 | `████████████████████` | 100% |
| User names | 161 | `███████████████████░` | 98.1% |
| Documents | 25 | `███████████████████░` | 96.0% |
| Passwords and keys | 79 | `███████████████████░` | 98.7% |

**Speed**, Linux x86_64, 24 threads, no GPU:

| What | Extra time |
|---|---|
| A usual turn | 0.2 s |
| A slow turn (1 in 20 takes longer) | 0.5 s |
| A new file of 10,000 characters | 3.7 s |
| Something it has seen before | 0.001 s |

**False alarms**: 44 in 152 KB of source code.

[All results, and how to repeat them](https://github.com/webinadvance/zytto/blob/main/GUIDE.md#how-much-it-catches)
<!-- /results -->

</details>

**Help us test it:** start with `zytto claude --zytto-log`, work as usual, then run `zytto check`. It shows what got through and writes a report with invented values that you can [post here](https://github.com/webinadvance/zytto/issues/1). See also the [roadmap](https://github.com/webinadvance/zytto/issues/17).

[Guide](https://github.com/webinadvance/zytto/blob/main/GUIDE.md) · [How it works](https://github.com/webinadvance/zytto/blob/main/GUIDE.md#how-it-works) · [Contributing](https://github.com/webinadvance/zytto/blob/main/CONTRIBUTING.md) · [Report a security problem](https://github.com/webinadvance/zytto/blob/main/SECURITY.md) · [MIT license](https://github.com/webinadvance/zytto/blob/main/LICENSE) · Made by [Matteo Maggiolini](https://matteomaggiolini.com)
