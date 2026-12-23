# Army of Qwen 4: a Local AI Coding Team on an RTX 3060

![Tested on](https://img.shields.io/badge/TESTED%20ON-RTX%203060%2012GB-76b900?style=for-the-badge&logo=nvidia&logoColor=white)
![Model](https://img.shields.io/badge/MODEL-Qwen4%2035B--A3B-6f42c1?style=for-the-badge)
![Engine](https://img.shields.io/badge/ENGINE-Strata-2ea44f?style=for-the-badge)
![Workers](https://img.shields.io/badge/WORKERS-OpenCode-1f6feb?style=for-the-badge)
![Orchestrator](https://img.shields.io/badge/ORCHESTRATOR-Antigravity-orange?style=for-the-badge)
[![Subscribe](https://img.shields.io/badge/SUBSCRIBE-NETWORK%20CODER-ff0000?style=for-the-badge&logo=youtube&logoColor=white)](https://www.youtube.com/@networkcoder)

A cloud model plans the work. A local Qwen 4 on a 12 GB card writes the code. A judge checks every step.

**Result: a working bank-statement-to-Excel app, 939 lines of code written by the local model, 0 lines by the cloud orchestrator.**

This repo has the project kit from the video: the rules, the contract, the judge, the sample statements and the setup steps. The video shows how it all runs together, including where it broke and how the team fixed itself, so watch it first.

[![Video](https://img.shields.io/badge/WATCH%20THE%20VIDEO-NetworkCoder-FF0000?style=for-the-badge&logo=youtube&logoColor=white)](https://www.youtube.com/watch?v=bSEEQ57srwk)

---

## How it works

```
Antigravity (cloud orchestrator)        plans, writes task files, runs the judge, never writes code
        │  delegate.ps1 + tasks/*.md
        ▼
OpenCode workers (opencode run)         Parser · Exporter · App · QA roles
        │  OpenAI-compatible API, localhost:8080
        ▼
Strata engine                           serves Qwen4 35B-A3B (Compact build)
        │
        ▼
RTX 3060 12 GB + system RAM             experts that don't fit in VRAM run from RAM
```

Four pieces make it a team instead of a chat:

| Piece | File | Job |
|---|---|---|
| Orchestrator rules | `ORCHESTRATOR_RULES.md` | Never write code. Delegate one small task at a time. Check every result. |
| Worker rules | `AGENTS.md` | Only touch the files your role owns. Run your check, then stop. |
| Contract | `CONTRACT.md` | Exact function names, keys and types, plus who owns which file. |
| Judge | `judge/score.py` | Compares the output with an answer key. A worker can't just say "done". |

▶  The judge is the part that keeps it honest: see it in action in the [video](https://www.youtube.com/watch?v=bSEEQ57srwk).

---

## The project: StatementSnap

Turn a bank statement (text PDF, scanned PDF or phone photo) into a clean Excel file.

- 3 bank layouts, including European number and date format
- OCR for a scanned PDF and a phone photo
- One standard transaction list: `date, description, debit, credit, balance`
- Auto-categories, and an Excel file with Transactions, Summary and Chart sheets
- A CLI and a small Streamlit app

**Done means:** `python judge/score.py` reports at least 95% of rows correct on samples 01-03 and at least 80% on 04-05, the CLI writes a valid Excel file, and the Streamlit app works for all 5 samples.

All sample statements are fictional.

---

## Repo layout

```
statementsnap/
├── PROJECT_BRIEF.md        what to build and what "done" means
├── CONTRACT.md             functions, data format, file owners
├── AGENTS.md               rules every worker reads
├── ORCHESTRATOR_RULES.md   rules for the cloud orchestrator
├── opencode.json           points OpenCode at the local engine
├── delegate.ps1            starts one worker in the background
├── requirements.txt
├── samples/                5 fictional statements (3 text PDFs, 1 scanned PDF, 1 photo)
├── judge/
│   ├── score.py            the judge
│   └── ground_truth/       answer key, one CSV per sample
├── tasks/                  task files written by the orchestrator
├── logs/                   worker logs + usage_log.csv
├── src/                    empty: the workers write everything here
└── tests/                  empty: the QA worker writes these
```

`src/` and `tests/` start empty on purpose. Everything in them is written by the local workers.

---

## Setup

### 1. Strata (the local engine)

Install from the [Strata releases page](https://github.com/Niko1221/Strata/releases) (follow the install steps there for your OS).

Strata only runs its own model builds, not regular GGUF files. Use the Qwen 4 family `qwen4-35b-a3b` with the Compact build for a 12 GB card. Preview the plan first; it changes nothing:

```bash
strata launch --family qwen4-35b-a3b --context 64k --vision off --plan
```

Then launch it on port `8080`, the same way as in the video. Two settings matter for agents:
- **Context 64K.** OpenCode's own instructions are about 11K tokens before your task even starts.
- **Drafting on (MTP).** It gives a free speed-up on code.

### 2. OpenCode (the workers)

Install [OpenCode](https://opencode.ai), then put this `opencode.json` in the project folder:

```json
{
  "$schema": "https://opencode.ai/config.json",
  "provider": {
    "local": {
      "npm": "@ai-sdk/openai-compatible",
      "name": "Local Qwen4",
      "options": { "baseURL": "http://localhost:8080/v1" },
      "models": { "qwen4": { "name": "Qwen4 35B-A3B" } }
    }
  },
  "model": "local/qwen4"
}
```

Smoke test:

```bash
opencode run -m local/qwen4 "reply with: worker online"
```

### 3. Python dependencies

```bash
pip install -r requirements.txt
# pdfplumber, pymupdf, rapidocr-onnxruntime, openpyxl, streamlit, pytest
```

### 4. The delegate wrapper (Windows)

Running `opencode run` straight from Antigravity can hang, because there is no console to answer it. The fix is a small wrapper that hands the worker its task in a file, closes its input and writes its output to a log, then returns straight away.

A minimal version of `delegate.ps1`:

```powershell
param([string]$Worker, [string]$TaskFile)
New-Item -ItemType Directory -Force logs | Out-Null
$msg = "Read $TaskFile and do exactly that task. Follow AGENTS.md and CONTRACT.md."
Start-Process cmd -ArgumentList "/c opencode run -m local/qwen4 `"$msg`" < NUL > logs\$Worker.log 2>&1" -WindowStyle Hidden
```

Usage: `.\delegate.ps1 parser tasks\01-text-parser.md`

### 5. The orchestrator (Antigravity)

Open the project folder in Antigravity and give it `ORCHESTRATOR_RULES.md` as its rules or first message. The key rules:

1. Never write or edit code. Every change to `src/` or `tests/` is done by a worker.
2. One small task at a time, as a task file in `tasks/`: the role, the files to create or edit, the contract functions involved, and one check command.
3. After each task: run the check, look at `git diff --stat`, then decide whether to go next, fix or stop.
4. The orchestrator may only edit `NOTES.md` and `logs/usage_log.csv`.
5. Stop when everything in "Done means" passes.

Suggested order: text PDF parser, European format, categories and Excel, CLI, OCR, Streamlit app, then QA tests and the final score.

### 6. Check the result yourself

```bash
python judge/score.py
python -m src.cli samples/01_maplestone_nov.pdf -o out.xlsx
streamlit run src/app.py
pytest
```

---

## Results from the video

### Engine check: same card, each engine's own build of Qwen4 35B

▶ Shown in the [video](https://www.youtube.com/watch?v=bSEEQ57srwk).

| Agents at once | llama.cpp (UD-IQ3_XXS) | Strata (Compact) | Basalt-Ampere (NVFP4) |
|---|---|---|---|
| 1 | 28 tok/s | 76 tok/s | 127 tok/s* |
| 2 | 37 total | 73 total | 107 total |
| 4 | 44 total | 94 total | - |

\* Basalt-Ampere was fastest on a short speed test, but crashed on the RTX 3060 as soon as it got a real agent-sized prompt (its long-prompt path needs an RTX 40 or 50 card). **A speed benchmark is not an agent workload: test with a long prompt before you trust an engine.** The build used Strata.

### The build

| | |
|---|---|
| Code written by local Qwen 4 | **939 lines** (parsers, OCR, Excel export, CLI, app, tests) |
| Code written by the cloud orchestrator | **0 lines** (only plain-English task files and notes) |
| Judge | 100% of rows on all 5 sample statements, balances 100% consistent |
| Tests | 26 passed |
| Worker runs | 15 in total (the OCR step took 4 attempts) |
| Strata while working | about 58-62 tok/s writing, VRAM 11.6 of 12 GB |

**Honest note:** the 100% is on our own 5 test statements, and the workers saw these samples while building. It shows the team can hit a clear target. It does not mean the parser is 100% accurate on any bank.

Highlights you'll see in the video:
- The QA worker caught a real contract break (an `int` where the contract says `float`), and the orchestrator sent the fix back to the Parser worker.
- When a worker got stuck, the orchestrator noticed, diagnosed it and rewrote the task.
- The cloud orchestrator used very little of its quota, because the local model did all the typing.

---

## Gotchas

- **Context.** OpenCode starts every run with about 11K tokens of its own instructions. Default 8K contexts fail; use 64K.
- **One full-speed worker beats four slow ones on 12 GB.** Total speed barely rises with more agents, each one just gets slower. Hand out one task at a time.
- **Strata runs its own builds only.** A regular GGUF is refused.
- **Stop the old engine first.** A leftover server holding VRAM causes "out of memory" on the next one.
- **Disk space.** Each engine's build of the model is 30-40 GB. Leave room if you compare engines.
- **Red "NativeCommandError" in worker logs** on Windows PowerShell is just OpenCode's normal output printed in red. It's harmless.

---

## Notes

- Results are from one machine. Your CPU, RAM and PCIe link will change the numbers.
- Engines and tools in this space update often; check each project's latest release notes.
- Tried it on your own card? Open an issue with your GPU, engine and judge score.

**If this saved you time, a ⭐ on the repo and a sub on [Network Coder](https://www.youtube.com/@networkcoder) help a lot.**
