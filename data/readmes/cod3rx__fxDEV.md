<p align="center">
  <img src="docs/banner.png" alt="fxDEV — your local AI programmer" width="100%">
</p>

<p align="center">
  <img src="https://img.shields.io/badge/platform-Windows%2010%2F11-0078D6?logo=windows&logoColor=white" alt="Windows">
  <img src="https://img.shields.io/badge/python-3.10%2B-3776AB?logo=python&logoColor=white" alt="Python 3.10+">
  <img src="https://img.shields.io/badge/backend-Ollama-000000" alt="Ollama">
  <img src="https://img.shields.io/badge/backend-llama.cpp-8A2BE2" alt="llama.cpp">
  <img src="https://img.shields.io/badge/runs-100%25%20local-2EA44F" alt="100% local">
  <img src="https://img.shields.io/badge/license-MIT-yellow" alt="MIT">
</p>

<p align="center">
  <b>fxDEV</b> is a desktop app that turns a local language model into a programmer who works <b>directly in your project</b>:<br>
  it reads your files, writes the changes, runs the program, tests web pages in a real browser and fixes its own mistakes —<br>
  with <b>Ollama</b> or <b>llama.cpp</b> on your own GPU. Your code never leaves your computer.
</p>

---

## Why fxDEV?

Most local-AI tools stop at a chat window: you copy code out, paste it into your editor, run it yourself and paste the error back. fxDEV closes that loop.

| | Chat UIs for local models | fxDEV |
|---|---|---|
| Changes the files in your project | ❌ you copy & paste | ✅ exact edits written to disk, with backup and ↩ Undo |
| Runs and tests what it wrote | ❌ | ✅ runs the program, the tests and a headless browser |
| Fixes its own errors | ❌ you paste the error back | ✅ reads the traceback / console and fixes, round after round |
| Knows when it is really done | ❌ | ✅ requirement check + a critic grades the result |
| Built for *small local* models | — | ✅ repairs cut-off tool calls, fits big files into small contexts, stops loops |
| Manages the model backends | ❌ | ✅ Ollama + llama.cpp: one model list, auto-load, GPU placement, installers |
| Needs internet / an account | — | ❌ nothing — cloud models are optional |

fxDEV was built and is used every day by one developer for his own Python and web projects with Qwen-class models on a single RTX 3090 — so it is shaped by real work with real local models, including all their quirks.

---

## Screenshots

<table>
<tr>
<td width="50%"><img src="docs/chat-agent.png" alt="Chat and agent"><br><b>💬 Chat + 🤖 Agent</b> — the agent reads, runs <code>node test.js</code>, audits and fixes; every step is visible. All settings in one panel.</td>
<td width="50%"><img src="docs/backends.png" alt="Backends"><br><b>🧠 Backends</b> — Ollama (14 models) and llama.cpp side by side, the GPU and its free memory, GGUF models with a GPU choice.</td>
</tr>
<tr>
<td width="50%"><img src="docs/function.png" alt="Function"><br><b>✂ Function</b> — edit ONE function of a huge file: OLD on the left, the AI's NEW on the right, the diff below, apply with a git snapshot.</td>
<td width="50%"><img src="docs/find.png" alt="Find"><br><b>🔍 Find</b> — find a button, a text or a function anywhere in the project, open it in your editor or send it to the AI.</td>
</tr>
<tr>
<td colspan="2"><img src="docs/project.png" alt="Project" width="60%"><br><b>📁 Project</b> — the project, its type and main file, the model (Ollama and llama.cpp in one list), 🔒 Local only, auto-restart and live-reload.</td>
</tr>
</table>

---

## What fxDEV can do

### 🤖 The agent — give it a task, it does the whole job
Tell it what you want in plain language (any language). The agent:
1. **Understands the task** — writes a short brief: goal, every requirement, steps, how it will check the result.
2. **Works in your folder** with real tools — `list_files`, `read_file`, `search`, `edit_file`, `write_file`, `append_file`, `run`, `check`, `browser`, `look`.
3. **Checks after every change** — syntax and imports, names that do not exist, class fields, SQL against the real schema, the program's run, the tests, and for web pages a **headless Chrome/Edge**: console errors, files that do not load, a black screen, a click test of buttons and forms.
4. **Looks at the page** — a screenshot judged by a vision model (or the page text when you have none).
5. **Goes through your requirements** one by one before it finishes, and a **critic** grades the result "with the user's eyes"; what it finds gets fixed.
6. **Reports honestly** — what was done, what was not, and which files changed. **↩ Undo plan** restores everything.

Big new programs are split into **phases** — each phase has to run before the next one starts. A message you send while it works is taken into the same job (or queued as the next task).

**Made for local models.** Small models make small mistakes, and fxDEV catches them:
- a big file is written in parts; a tool call that arrives **cut off or as broken JSON** is repaired — the path and the complete lines are saved and the model is told to continue;
- when the path itself got lost, the file is recognized by its content;
- a conversation that no longer fits the context is shortened and retried;
- files bigger than the context are sent as **excerpts** around the relevant lines;
- loops (the same read, the same test, rejected attempts) are detected and stopped with a concrete hint;
- it never claims "done" when it changed nothing, and keeps the tests you asked for.

**Safe by design:** it works only inside the project folder (commands that touch other drives or folders are refused), does not write files through shell tricks, puts its scratch tests into `.fxdev_test/` and deletes them afterwards, backs up every file it changes.

### 💬 Chat with your code
- Check files (or just name them) and ask, explain, or request a change.
- Changes come as exact `OLD/NEW` blocks — **👁 Preview** shows them red/green, **✔ Apply** writes them. No blind rewrite of the whole file.
- **📎 Attach** images, CSV/JSON, SQLite databases (fxDEV sends the tables and columns), ZIPs, PDFs; drag and drop works.
- **🌐 Web** — search the internet before answering.
- The token bar shows how full the model's context is; fxDEV makes everything fit before sending.

### 🏗 Builder — a new project from one message
A plan and a **contract** (which names every file exposes, so the files fit together), then file by file with checks and automatic fix rounds. Works for Python, web (HTML/CSS/JS, React/Vite) and PHP.

### 🧠 Backends — Ollama + llama.cpp, managed for you
- **One model list** everywhere: all Ollama models + every `.gguf` file on your drives (shown as `gguf/<name>`).
- **Choose a model and it loads.** An Ollama model goes to Ollama; a GGUF model gets its own `llama-server` with your context size, the right GPU (or a split over several), and `mmproj` for vision when it lies next to the model.
- **One model on the card:** choosing an Ollama model stops the llama-server, choosing a GGUF model evicts Ollama's models — automatically.
- Finds Ollama's real models folder (also a custom `OLLAMA_MODELS` on another drive) and starts Ollama when it is not running.
- Shows the **real VRAM** use, logs, extra `llama-server` arguments per model, and installs **Ollama** (winget) or the **newest llama.cpp** (CUDA build on NVIDIA) in one click.

### ✂ Function and 🔍 Find
For huge files: find the spot (a button text, a function name), load just that function, describe the change, review OLD vs NEW and the diff, apply with a git snapshot.

### 🛡 Check menu
**▶ Run and catch the error** (runs the program, fixes automatically) · **What is missing** (broken links and imports, functions that do not exist, libraries) · **Test web pages** (PHP errors, warnings, 404) · **Project map** · **Git protection** (snapshot, "did the AI touch too much", restore).

### More
- **⚔ Best of N** — several attempts, the first that passes the checks wins.
- **📋 Task queue and 🌙 night shift** — tasks run one after another; overnight each on its own git branch, with a morning report (✔ accept / ✖ discard).
- **📊 Model trial and benchmark** — does a model follow fxDEV's rules, and which model is best on *your* tasks.
- **🚀 Deploy** — SFTP/FTP/FTPS upload of only the changed files, with a backup and one-click rollback; never sends `.env`, `.git` or logs.
- **📌 Project rules** (`FXDEV.md`) — your stack, names and "do not touch" rules go with every message.
- **Auto-restart / live-reload** while you edit by hand.
- **☁ Cloud models (optional)** — Claude, GPT, Gemini, OpenRouter or any OpenAI-compatible API.

---

## Requirements

- **Windows 10/11** (most of it also runs on Linux; the launcher is for Windows)
- **Python 3.10+** — [python.org](https://www.python.org/)
- **Ollama** and/or **llama.cpp** with at least one model — fxDEV installs both from the 🧠 Backends tab
- A GPU is strongly recommended (developed on an RTX 3090, 24 GB). A model that does not fit is split between GPU and RAM.
- Optional: Git (protection, night shift), Node.js (JS checks and tests), PHP/XAMPP (PHP pages), Edge or Chrome (browser check)

The Python packages (`PyQt5`, `paramiko`, `keyring`, `watchfiles`) are **installed automatically** on the first start.

## Quick start

1. Download this repository (**Code → Download ZIP**) or `git clone` it.
2. Double-click **`START_fxdev.bat`** (or run `python fxdev.py`).
3. **🧠 Backends** — check that Ollama / llama.cpp and your GPU are found. Models in another place: **+ Add models folder** or **🔍 Search all drives**.
4. **📁 Project** → **+ Add project** → your project folder → choose a model.
5. **💬 Chat** → write what you want. Press **🤖 Agent** to let the model do the whole job.

### Recommended models
Models with good tool calling work best — Qwen3 / Qwen3-Coder / Qwen3.5+ class, 9B–35B (MoE models like `*-A3B` are fast even when partly in RAM). For `look` and the visual critic add a vision model (e.g. `ollama pull qwen2.5vl:7b`) or put an `mmproj` file next to your GGUF model. A context of 24K–32K is a good start.

---

## Tips & troubleshooting

| What you see | Why / what to do |
|---|---|
| "partly on CPU (64% on GPU)" | The model is bigger than the free VRAM; the rest is in RAM. A smaller quantization fits fully and is faster. |
| The PC slows down while a model loads | A 20–30 GB model is being read into GPU + RAM. Close heavy apps (Docker, many browser tabs) — RAM near 90 % makes Windows swap. |
| Only a few Ollama models in the list | Ollama runs with another models folder → 🧠 Backends → **↻ Restart with my models**. |
| "no installed model can see images" | Install a vision model or add an `mmproj` file next to the GGUF model. |
| Changing the context takes a minute | The model is reloaded with the new context size. |
| The model only reads a big file and changes nothing | The file is too big for its memory — ask for one part at a time, or use a bigger context. |

Logs: `%USERPROFILE%\.fxdev\agent_logs\` (agent work logs — attach one to a bug report) and `%USERPROFILE%\.fxdev\llama-logs\`.

## Privacy

- With local models your code **never leaves your computer**. No telemetry, no account.
- Settings and logs live in `%USERPROFILE%\.fxdev\`; cloud API keys are stored in the Windows Credential Manager, not in files.
- With cloud models, files that look like secrets (`.env`, keys, certificates) are never sent, and **🔒 Local only** blocks cloud models for a project completely.

## Self-test

```
python -m fxdev_app.tests
```
About 900 automated tests (agent, edits, checks, browser, backends, real logs of past problems). Also available as **🧪 Run self-test** in the Help tab.

## Project layout

```
fxdev.py              entry point (installs missing packages, starts the app)
START_fxdev.bat       Windows launcher
fxdev_app/
  app.py              main window
  agent.py            the agent: tools, loop, checks, repairs of broken tool calls
  backends.py         Ollama + llama.cpp: discovery, llama-server manager, router, installers
  llm.py              model calls (Ollama API, cloud APIs), streaming
  builder.py, brief.py, stages.py               new projects, briefs, phases
  edits.py, pyfix.py, webfix.py, jsapi.py, checks.py, runner.py   edits and checks
  browsercheck.py     headless browser check (Chrome/Edge via DevTools)
  ui_*.py             tabs and dialogs
  tests/              the self-test
```

---

## 🔧 More from the author

| | |
|---|---|
| **[fxservis.pro](https://fxservis.pro)** | iPhone & iPad diagnostics for repair technicians — live USB diagnostics on Windows (fxServis Ultimate), a panic-log analyzer and a searchable database of repair solutions. |
| **[fxnadzor.com](https://fxnadzor.com)** | AI detection for security cameras — person detection and people counting on ordinary IP cameras, running on your own Windows PC. |

## ❤ Support fxDEV

fxDEV is free and open source. If it saves you time and you want to support its development, you can donate **USDT on the TRON network (TRC20)**:

<p>
<img src="docs/donate-usdt-trc20.png" width="180" alt="USDT TRC20 donation QR code"><br>
<code>TRKdQJgGHf1DoZZ7JSnixsofGmARXq7aE7</code>
</p>

> ⚠ Send **only USDT** and **only over TRC20 (TRON)**. Other coins or other networks (ERC20, BEP20…) sent to this address are lost.

A ⭐ on the repository helps too — thank you!

## Contributing

Issues and pull requests are welcome. Please run `python -m fxdev_app.tests` before a pull request and describe how you tested (Windows version, GPU, backend, model).

## License

MIT — see [LICENSE](LICENSE).
