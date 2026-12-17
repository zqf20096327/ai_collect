<div align="center">

<img src="docs/kaumodaki.svg" width="110" alt="Kaumodaki logo" />

# Kaumodaki.ai

### An open-source AI coding agent that lives in your IDE.
**Free-model friendly · Your keys, your machine · Review before anything touches your repo**

![Status](https://img.shields.io/badge/status-launching%2015%20Jan%202027-f4b73f?style=for-the-badge)
[![License: BSD 3-Clause](https://img.shields.io/badge/license-BSD%203--Clause-8b5cf6?style=for-the-badge)](LICENSE)
[![Stars](https://img.shields.io/github/stars/tarun922/Kaumodaki.ai?style=for-the-badge&logo=github&color=fbbf24)](https://github.com/tarun922/Kaumodaki.ai/stargazers)
![Platforms](https://img.shields.io/badge/Windows%20·%20macOS%20·%20Linux-lightgrey?style=for-the-badge)

**[Website](https://tarun922.github.io/Kaumodaki.ai/) · [Docs](https://tarun922.github.io/Kaumodaki.ai/docs/getting-started/) · [Features](#-features) · [Free models](#-bring-your-own-model-free-ones-welcome) · [Safety](#-safety-first) · [Roadmap](#-roadmap) · [FAQ](#-faq)**

</div>

---

## 🚀 Coming soon: launching 15 January 2027

> **Kaumodaki is not out yet.** The first public release lands on **15 January 2027**. Until then this page is a preview of what is coming.
>
> 👁️ **Watch → Custom → Releases** to get a notification the moment it ships.
> ⭐ **Star the repo** so you can find it again.
> 🌐 See the preview at **[tarun922.github.io/Kaumodaki.ai](https://tarun922.github.io/Kaumodaki.ai/)** (it has a live countdown).

> **A note on the delay 🙏**
> Sorry for pushing the launch from 15 December 2026 to **15 January 2027**. I would rather ship Kaumodaki properly than ship it rushed, so I'm using the extra time to polish things, fix bugs and test it on every platform. Thank you for waiting and for the stars, it genuinely means a lot. See you on launch day! 💜

*Kaumodaki was previously called Buddy. A few internal names still use the old name (the `buddy` branch, the `.buddy/` folder, the "Ok Buddy" wake phrase) and will change over time.*

---

## 👋 What is Kaumodaki?

Kaumodaki is an AI coding agent and editor in one. Point it at a project folder and **chat, ask questions about your code, or let it do the work**: plan, edit, run tests, commit. It uses **your own API keys** (free tiers included), or a model running on your own computer, and a personality you design yourself.

The big idea: **Kaumodaki never edits your project directly.** It works in a private copy on its own branch. You look at what it did, pick the files you like, and bring them into your repo with one click. Don't like it? Nothing of yours was touched.

> **Built for people who can't or don't want to pay for AI.** Its routing, memory and small helper agents are designed to get good results out of free models, and it still works great with Claude, GPT and Gemini if you have them.

---

## 🖼️ Screenshots

<div align="center">

<img src="docs/screenshots/studio.webp" width="860" alt="Kaumodaki Studio: editor, isolated terminal and the agent chat in one window" />

<sub>**Studio**: editor, isolated terminal and the agent in one window, working on a safe copy.</sub>

<br/><br/>

<img src="docs/screenshots/microagents.webp" width="400" alt="Scout and Pathfinder micro agents with their activity log" /> &nbsp; <img src="docs/screenshots/study.webp" width="300" alt="Study mode asking a multiple-choice question" />

<sub>**Micro agents** prepare the task before the main model starts · **Study mode** asks you instead of guessing.</sub>

</div>

---

## ✨ Features

### 🧠 Works the way you think
| | |
|---|---|
| **Five modes** | **Chat**, **Ask** (read-only), **Agent** (full tools), **Architect** (plan first, then build), **Study** (a tutor that plans, teaches and quizzes). One shared memory across all of them. |
| **Small talk stays small** | A bare "hi" gets a one-line reply, never a plan and never code. |
| **Understands "yes"** | Say *yes / haan / kar do* in plain words and it switches to Agent mode and does the offered job. Say *no* and it stops asking. |
| **Asks when it matters** | It can ask you a multiple-choice question mid-task instead of guessing. |

### 🛡️ Your repo stays yours
- **Isolated workspace**: it works in a clone on its own branch.
- **Review & Apply**: see every changed file, pick what you want, merge. Files *you* edited meanwhile are never overwritten.
- **Timeline / Undo**: go back to any save point, one click.
- **Crash-safe**: atomic writes plus a run journal. Power cut mid-task? Resume or discard with one click, project intact.

### 🤖 Micro agents
Small helpers around the main model. Each can run on its **own model and key**, so a tiny fast model can do the scouting while the big one does the real work.

| Agent | Job |
|---|---|
| 🔭 **Scout** | Picks the right skills and tools for *this* task before the main model starts. |
| 🧭 **Pathfinder** | Finds the exact files, functions and line ranges in a large or unfamiliar codebase. |
| 🧠 **Memory keeper** | Folds long chats into summaries and learns durable facts about you and the project. |
| ✍️ **Committer** | Writes clean commit messages. |
| 🔎 **Reviewer** | Reads the diff after a run and reports only real problems. |
| ⚖️ **Decider** | Settles grey-zone choices the keyword rules can only guess at. It never overrides a safety rule. |

### 🔌 Models: free first, premium welcome
OpenRouter · NVIDIA NIM · Mistral · Gemini · Cerebras · Groq · Ollama (local) · Claude · OpenAI · Kaggle / Colab cloud model · plugin providers.
Key rotation and automatic fallback when a free tier runs out.

### 🎙️ Voice & computer control *(opt-in)*
- **Mic button** and a hands-free **offline wake word**: nothing is sent anywhere until you say it.
- Speech-to-text through Groq's free tier or OpenAI.
- Computer control (search, open a URL, open an app) is **off by default** and gated by your own password, which the AI never sees.

### 🖥️ A terminal that behaves
Live, visible and **isolated**: installs go into the app's own folder, never your system. `pnpm`-first with automatic npm/yarn translation. Dangerous commands need a click, catastrophic ones are blocked. Stop any command any time.

### 🧩 And more
- **Memory that learns**: recall per message, durable facts, `/memory`, `/unlearn`.
- **Outline-first editing**: the agent reads a symbol, not a whole file, so edits on big files hit real code.
- **Skills library**: thousands of `SKILL.md` playbooks matched automatically.
- **157 built-in tools** for text, data, git (read-only), web, docs, images and more.
- **Past chats & notes**: restore any conversation, `/remember` things once.
- **Personality Builder**: name, tone, language, sliders. Export and share it.
- **9 themes**: Midnight, OLED, Daylight, Paper, Auto and more.
- **Plugins**: add tools, providers, panels, themes and custom screens. See [Plugins](#-plugins).

---

## 🖥️ Kaumodaki Studio

Open **Studio** (`Ctrl/Cmd+Shift+B`, the tray menu, or the *Studio* button) and the bubble docks into a **power slot** at the top-left. Flip it to switch the whole app on or off. Inside: a code editor with file tree, quick open and find-in-files, a live agent dashboard, chat, terminal and activity, plus Prettier formatting, Open VSX themes and snippets, and real language servers for completion, hover docs and errors.

---

## ⬇️ Download

**Builds unlock on launch day, 15 January 2027.** Then you will find them on the [latest release](https://github.com/tarun922/Kaumodaki.ai/releases/latest):

| System | File | Notes |
|:--|:--|:--|
| 🪟 **Windows** | installer `.exe` · portable `.exe` | Unsigned for now: if SmartScreen warns, click **More info → Run anyway** |
| 🍎 **macOS** (Apple Silicon & Intel) | `.dmg` | Unsigned: on first launch, **right-click → Open** |
| 🐧 **Linux, any distro** | `.AppImage` | `chmod +x ./<file>.AppImage && ./<file>.AppImage` |
| 🐧 **Debian · Ubuntu · Mint** | `.deb` | `sudo apt install ./<file>.deb` |
| 🐧 **Fedora · RHEL · openSUSE** | `.rpm` | `sudo dnf install ./<file>.rpm` |
| 🐧 **Arch · Manjaro** | `.pacman` | `sudo pacman -U <file>.pacman` |
| 📦 **Any Linux** | `.tar.gz` | Extract and run `./buddy` |

Each release also ships `SHA256SUMS.txt`:
```bash
sha256sum -c SHA256SUMS.txt --ignore-missing
```

---

## 🚀 Quick start

**Requirements:** Node.js 20+ (22 recommended) and Git. Works on Windows, macOS and Linux.

```bash
git clone https://github.com/tarun922/Kaumodaki.ai.git
cd Kaumodaki.ai
npm install            # or: pnpm install
npm run setup:skills   # optional: clones the skills library
npm run dev            # run with hot reload
# or
npm start              # build the UI, then run
```

1. Click the bubble (or press **`Ctrl/Cmd + Shift + Space`**). **Drag** it anywhere you like.
2. **Choose folder**: the project it should work on.
3. **Settings → Models**: paste one API key. A free one is enough to start.
4. Type what you want. Press **`Esc`** to tuck it away.

> **No key yet?** Get a free one from [OpenRouter](https://openrouter.ai), [Mistral](https://console.mistral.ai), [Gemini](https://aistudio.google.com) or [Cerebras](https://cloud.cerebras.ai), or run [Ollama](https://ollama.com) locally with no key at all. Step-by-step for every provider: [Provider setup guide](https://tarun922.github.io/Kaumodaki.ai/docs/providers/).

<details>
<summary><b>Useful commands</b></summary>

| Command | What it does |
|---|---|
| `/agent <task>` · `/chat` · `/ask` · `/architect` · `/study` | Switch mode (or run a task directly) |
| `/apply` | Review and bring the agent's work into your repo |
| `/undo` · `/diff` · `/commit` | Save points and changes |
| `/remember <text>` · `/notes` · `/forget` | Things it keeps in mind |
| `/memory` · `/unlearn` | What it learned on its own |
| `/index` · `/find` · `/tree` · `/map` | Explore the project |
| `/help` | Everything else |

</details>

---

## 🆓 Bring your own model (free ones welcome)

| Option | Cost | Best for |
|---|---|---|
| OpenRouter / Mistral / Gemini / Cerebras / Groq / NIM free tiers | Free | Getting started fast |
| **Ollama** | Free, runs on your PC | Total privacy, offline |
| **Kaggle notebook** *(recommended cloud option)* | Free GPU | A big open model without your own GPU. Private by default, wiped when the session ends |
| Colab notebook | Free GPU | Works too, but tied to your Google account |
| Claude · OpenAI | Paid | The hardest tasks |

Free tiers and their limits change often, so check each provider's site for today's numbers.

---

## 🔒 Safety first

Kaumodaki is designed so that **nothing surprising can happen to your computer or your code**.

- **Your project is never edited directly**: a private clone plus an explicit Apply.
- **The terminal is isolated**: global installs stay in the app's folder, `sudo` and system installs are refused.
- **Dangerous commands ask first**, catastrophic ones are blocked.
- **Keys are encrypted at rest** (OS keychain when available) and never shown back in the UI.
- **Computer control is off by default** and sits behind your own password: typed only in a private dialog, stored as a salted `scrypt` hash, three actions only (search, open URL, open app), no shell, every action logged, at most 10 a minute.
- **Voice is opt-in**: the wake word runs offline on your machine and audio is never stored.
- **Plugins start disabled** and must be approved permission by permission.

> The command classifier is a tripwire, not a sandbox. Treat Agent mode like giving a junior developer shell access to that project, and review the diff before you apply it.

Found a vulnerability? Please read [SECURITY.md](SECURITY.md) and report it privately.

---

## 🧩 Plugins

Drop a plugin folder into `buddysap/plugins/` and it appears in the 🧩 tab. Plugins can add **tools, AI providers, panels, themes and custom screens** through a real SDK, and every one is **off until you approve what it may do**. See [`buddysap/README.md`](buddysap/README.md).

---

## 📚 Documentation

| Guide | What's inside |
|---|---|
| [Website docs](https://tarun922.github.io/Kaumodaki.ai/docs/getting-started/) | Getting started, modes, safe copy, models, commands, Studio, voice, troubleshooting |
| [Full guide](docs/GUIDE.md) | Every feature in depth |
| [CONFIGURATION.md](CONFIGURATION.md) | All config options, including the `agent` block and `.buddy/policy.json` |
| [IMPROVEMENTS.md](IMPROVEMENTS.md) | What changed for big projects, with tests and honest limits |
| [buddysap/README.md](buddysap/README.md) | Writing plugins |
| [SECURITY.md](SECURITY.md) | Threat model and reporting |
| [CONTRIBUTING.md](CONTRIBUTING.md) | Dev setup, tests, PR checklist |

---

## 🗺️ Roadmap

- [ ] 🚀 **Public launch: 15 January 2027**
- [ ] Signed installers for Windows / macOS / Linux
- [ ] More wake-word languages (Hindi / Hinglish)
- [ ] Plugin marketplace
- [ ] Inline diff review inside the chat
- [ ] Per-project model profiles
- [ ] More micro agents (tests, docs)

Vote with 👍 on issues or open a [discussion](https://github.com/tarun922/Kaumodaki.ai/discussions). The roadmap follows the community.

---

## 🤝 Contributing

Contributions of every size are welcome: bug reports, docs, plugins, themes, translations, code.

1. ⭐ **Star** the repo (it genuinely helps).
2. **Fork**, create a branch, make your change, run `npm test`.
3. Open a **pull request** describing what and why.

Please read [CONTRIBUTING.md](CONTRIBUTING.md) and the [Code of Conduct](CODE_OF_CONDUCT.md).

<details>
<summary><b>Project layout</b></summary>

```
electron/    main process, preload (strict channel allow-list), IPC api
src/         the app UI (bubble, chat, work card, terminal, settings…)
core/        the agent: session, tools, memory, micro agents, workspace, vault, voice
providers/   model adapters + router (rotation, fallback, error mapping)
toolhub/     skills & tools library with search (157 tools)
buddysap/    plugin host + SDK
buddy/       Kaggle / Colab notebook for the cloud model
test/        test suites  →  npm test
```

</details>

---

## ❓ FAQ

<details><summary><b>When does it launch?</b></summary>
On <b>15 January 2027</b>. Watch the repo (Releases) to be notified.
</details>

<details><summary><b>Does it send my code anywhere?</b></summary>
Only to the model provider <i>you</i> choose, with <i>your</i> key. Use Ollama or the Kaggle cloud model if you want it to stay off third-party providers.
</details>

<details><summary><b>Can it break my project?</b></summary>
It works in a private clone on its own branch. Nothing reaches your repo until you review and apply it, and you can undo from the Timeline.
</details>

<details><summary><b>Do I need a paid model?</b></summary>
No. It is built to work well with free tiers, local Ollama and a free Kaggle GPU.
</details>

<details><summary><b>Is the wake word always listening to the cloud?</b></summary>
No. It is off by default. When on, a small offline model on your computer listens for the phrase, and only the command you say <i>after</i> it is sent for transcription.
</details>

<details><summary><b>Why does it ask for a password to open an app?</b></summary>
Anything that touches your real computer is gated by your own password, so a web page, a file or a misheard word can never trigger it.
</details>

---

## 📄 License

[BSD 3-Clause](LICENSE) © 2026 tarun.

<div align="center">

**Made with 💜 for developers who want an AI helper that respects their code, their machine and their budget.**

⭐ **Star** · 👁️ **Watch** · 🍴 **Fork** · 🐛 **Report a bug** · 💡 **Request a feature**

</div>
