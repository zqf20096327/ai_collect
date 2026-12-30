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

<img src="https://raw.githubusercontent.com/webinadvance/zytto/main/assets/code-mode.png" width="900" alt="The same log twice. Left, your file: IP addresses, email, name, date of birth, phone, passport, address, company, card, key, password, user name and IBAN are readable. Right, what the AI gets: placeholders in their place, while times, the error, the file and the line stay.">

<sub>Real output of Code mode. The person and all values are invented.</sub>

</div>

You ask "Why can't John Smith log in?" Your AI tool opens `users.csv`, and his name, phone and password are on a server you don't control. With Zytto it gets `PERSON_7e4ee2b2`, and that is all it needs.

## Install

You need [Claude Code](https://code.claude.com/docs), [Antigravity CLI](https://antigravity.google/docs/cli/overview) or [Codex CLI](https://github.com/openai/codex), signed in, and about 1.3 GB of disk. Two of the three [modes](#which-mode) use AI models on your computer: 1.9 GB more, downloaded when you first choose one, and about 3 GB of memory.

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

Then work as usual. A menu asks which mode you want, and Zytto remembers it for each folder.

## Which mode?

A mode is **how** Zytto hides your data, not a kind of file. You can use any mode in any project, but they are not equally good at everything:

<!-- code results -->
<table>
<tr><th></th><th colspan="3">Choose one mode</th></tr>
<tr><th></th><th width="24%">Documents mode</th><th width="24%">Code mode <sub>alpha</sub></th><th width="24%">Max mode <sub>alpha</sub></th></tr>
<tr><td><b>Best for</b></td><td align="center">Mails, contracts, customer data</td><td align="center">Source code and logs</td><td align="center">When privacy matters more than speed</td></tr>
<tr><td><b>How it works</b></td><td align="center">AI models on your computer find names, companies and addresses. Asks you when in doubt</td><td align="center">No AI, almost no wait. Hides every word it doesn't know</td><td align="center">Both together, with all dates and places. The AI understands a little less</td></tr>
<tr><th colspan="4" align="left"><b>How much this mode hides</b></th></tr>
<tr><td><b>Documents and mails</b></td><td align="center">🟢 97.5%</td><td align="center">🟡 86.0%</td><td align="center">🟢 99.1%</td></tr>
<tr><td><b>Project files: SQL, .env, JSON, logs</b></td><td align="center">🟢 100%</td><td align="center">🟢 99.4%</td><td align="center">🟢 100%</td></tr>
<tr><td><b>Client names in source code</b></td><td align="center">🔴 32.1%</td><td align="center">🟡 94.3%</td><td align="center">🟢 96.1%</td></tr>
<tr><td><b>Client names like normal words: Bluebird</b></td><td align="center">🔴 29.2%</td><td align="center">🔴 25.3%</td><td align="center">🔴 56.6%</td></tr>
<tr><td><b>Dates in documents</b></td><td align="center">🔴 0.7%</td><td align="center">🟡 88.4%</td><td align="center">🟡 89.9%</td></tr>
<tr><th colspan="4" align="left"><b>What this mode costs</b></th></tr>
<tr><td><b>Harmless code words hidden by mistake</b></td><td align="center">4.0%</td><td align="center">1.7%</td><td align="center">5.4%</td></tr>
<tr><td><b>Wait for 10,000 new characters</b></td><td align="center">7 s</td><td align="center">0.1 s</td><td align="center">7 s</td></tr>
</table>

🟢 95% or more · 🟡 80 to 95% · 🔴 less than 80%: choose another mode, or add the name with `zytto hide`

<sub>Code hides dates only if you tick them in `zytto config`.</sub><br>
<sub>Version 0.3.0b52, 2026-12-30, [measured by GitHub](https://github.com/webinadvance/zytto/actions/runs/52822831000). Times on Linux x86_64, 4 threads, no GPU.</sub>
<!-- /code results -->

> [!WARNING]
> This is a beta. **No mode finds everything.** Try it with invented examples first, and don't rely on it as your only protection.

## Real tests, run by GitHub

Nobody types the numbers above. After every release, [GitHub](https://github.com/webinadvance/zytto/actions/workflows/numbers.yml) runs Zytto with its real AI models on invented private data and fills them in, good or bad.

<details>
<summary><b>Documents mode in detail</b>: by kind of data, speed and false alarms</summary>

<!-- results -->
Version 0.3.0b52, 2026-12-30, [measured by GitHub](https://github.com/webinadvance/zytto/actions/runs/52822831000), on invented people only.

| Tested on | Private values | Hidden by itself | Hidden, or it asks you |
|---|---|---|---|
| 400 public documents written by others | 1,659 | **97.2%** | 97.8% |
| 336 requests of our own test sessions | 2,006 | **99.9%** | 99.9% |

**By kind of data**, in the public documents:

| Kind | Values | Hidden by itself | |
|---|---|---|---|
| Names | 485 | `███████████████████░` | 95.2% |
| Companies | 372 | `███████████████████░` | 95.6% |
| Addresses | 188 | `███████████████████░` | 98.4% |
| Phones and emails | 251 | `████████████████████` | 100% |
| Birth dates | 39 | `████████████████████` | 100% |
| Bank data | 59 | `████████████████████` | 100% |
| User names | 161 | `███████████████████░` | 99.3% |
| Documents | 25 | `███████████████████░` | 96.0% |
| Passwords and keys | 79 | `███████████████████░` | 98.7% |

**Speed**, Linux x86_64, 4 threads, no GPU:

| What | Extra time |
|---|---|
| A usual turn | 0.4 s |
| A slow turn (1 in 20 takes longer) | 0.8 s |
| A new file of 10,000 characters | 6.5 s |
| Something it has seen before | 0.001 s |

**False alarms**: 47 in 152 KB of source code.

[All results, and how to repeat them](https://github.com/webinadvance/zytto/blob/main/GUIDE.md#how-much-it-catches)
<!-- /results -->

</details>

<details>
<summary><b>What GitHub tests, and when</b></summary>

| What GitHub tests | When | See it |
|---|---|---|
| Every part of the program, on Linux and Windows | Every change | [Tests](https://github.com/webinadvance/zytto/actions/workflows/test.yml) |
| Whole sessions of the real Claude Code, Antigravity CLI and Codex CLI with an invented AI provider, which records what reaches it | Before every release on Linux, after it also on macOS and Windows | [Sessions](https://github.com/webinadvance/zytto/actions/workflows/models.yml) |
| Is it slower, or does it hide less, than the last release? Then there is no new release | Every change | [Tests](https://github.com/webinadvance/zytto/actions/workflows/test.yml) |
| How much is hidden: the table above | After every release | [Measurements](https://github.com/webinadvance/zytto/actions/workflows/numbers.yml) |
| What still got through, value by value | After every release | [The list](https://github.com/webinadvance/zytto/blob/main/bench/published/leaks.md) |

</details>

You can [repeat all of it](https://github.com/webinadvance/zytto/blob/main/GUIDE.md#how-much-it-catches) on your computer.

## Flags

You don't need any. Add them after the command, together with those of the client itself: `zytto claude --zytto-code --continue`.

| Flag | What it does |
|---|---|
| `--zytto-ai`, `--zytto-code`, `--zytto-max` | Starts in Documents, Code or Max mode, without the menu |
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

- **Images and PDFs** are read on your computer, and only their anonymized text is sent. If you left this out at the installation: `zytto setup --documents`.
- **Connected tools (MCP servers)** get the real names and contacts **you type**, so that they can search for them. You tick which ones to use at the start. The AI gets their answers anonymized. Connectors added on claude.ai are off.
- **Shell commands** can receive real values, but not the passwords that Zytto recognizes. Read them before you approve.
- **Not hidden**: what a text is about, also in Claude Code's memory and `CLAUDE.md`, and the names of repositories. In Documents mode also recent dates, and towns that stand alone.

<a name="experimental---zytto-code"></a>
## Code mode and Max mode

They are new and can change. Code mode keeps what is known to be harmless and hides the rest:

| Your code | What the AI gets |
|---|---|
| `class FerrettoInvoice(Invoice):` | `class NAME_e0a4d14eInvoice(Invoice):` |
| `# ask Marco Ferretto, 059 1234567` | `# ask NAME_fa8a70cc NAME_e0a4d14e, ID_2c66cf2a` |
| `DB_PASSWORD=Tulip!77river` | `DB_PASSWORD=SECRET_dbcab6af` |
| `if (order.status === "paid") return total * 0.9;` | the same |

- **The AI can still work.** It got 73 of 75 invented tasks exactly right, from bug fixes to reading logs. [Repeat it](https://github.com/webinadvance/zytto/blob/main/bench/code_lab/README.md)
- **Typos are corrected.** A mistyped word is in no dictionary and would be hidden. In what you type, in English and Italian, most are corrected first: `puhs teh brnach` reaches the AI as `push the branch`. Files and logs are never changed.
- **A client called like normal words**, such as Bluebird, can stay readable in every mode. Add it with `zytto hide`, or [in a text file](https://github.com/webinadvance/zytto/blob/main/zytto/code/patterns/README.md) for Code and Max only.
- **Numbers of up to 6 digits** stay readable.

## Help us

Start with `zytto claude --zytto-log`, work as usual, then run `zytto check`. It shows what got through and writes a report with invented values that you can [post here](https://github.com/webinadvance/zytto/issues/1). See also the [roadmap](https://github.com/webinadvance/zytto/issues/17).

[Guide](https://github.com/webinadvance/zytto/blob/main/GUIDE.md) · [How it works](https://github.com/webinadvance/zytto/blob/main/GUIDE.md#how-it-works) · [Contributing](https://github.com/webinadvance/zytto/blob/main/CONTRIBUTING.md) · [Report a security problem](https://github.com/webinadvance/zytto/blob/main/SECURITY.md) · [MIT license](https://github.com/webinadvance/zytto/blob/main/LICENSE) · Made by [Matteo Maggiolini](https://matteomaggiolini.com)
