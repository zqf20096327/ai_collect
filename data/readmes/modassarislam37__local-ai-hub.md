<div align="center">

# Local AI Hub

**Your models. Your subscriptions. One private API — and a local model that learns from your feedback.**

Connect your local models and your Claude Code / Codex subscription tools, give every agent its own private API and memory, and let a local model train itself from your 👍/👎 overnight. Everything runs on your own computer.

![Local AI Hub — your models, your subscriptions, one private API](docs/assets/hero.svg)

[![CI](https://github.com/modassarislam37/local-ai-hub/actions/workflows/ci.yml/badge.svg)](https://github.com/modassarislam37/local-ai-hub/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
![Python 3.11–3.13](https://img.shields.io/badge/python-3.11–3.13-3776AB.svg)
![macOS | Linux](https://img.shields.io/badge/platform-macOS%20%7C%20Linux-lightgrey.svg)
![Local-first](https://img.shields.io/badge/data-stays%20on%20your%20device-2ea44f.svg)
[![Paper](https://img.shields.io/badge/paper-PDF-orange.svg)](paper/main.pdf)

[Highlights](#highlights) · [Quick start](#quick-start) · [What it does](#what-it-does) ·
[Research & results](#research--reproducible-results) · [Docs](#documentation) · [Contributing](#contributing)

</div>

Local AI Hub is a local-first, open-source AI environment. It discovers the model runtimes on your machine
(Ollama first; LM Studio, llama.cpp and other OpenAI-compatible servers too), optionally connects cloud AI
(Claude, GPT, Qwen, Gemini, DeepSeek, Groq, OpenRouter, Mistral, xAI), and orchestrates all of them behind one
device-wide API. It turns them into persistent, tool-using agents that work under your permissions, grounds
their answers in your own documents, and improves your local models from your feedback, with every action
recorded in a tamper-evident ledger.

Everything runs on `127.0.0.1`. Local-only by default: cloud providers are opt-in, and their keys live in the
macOS Keychain.

## Quick start (60 seconds to first run)

Requires **macOS or Linux**, **Python 3.11–3.13** and **Node.js 20+** (no Windows build or Docker image yet — see [honest limits](#honest-limits) below).

```bash
git clone https://github.com/modassarislam37/local-ai-hub.git
cd local-ai-hub
./scripts/setup.sh     # venv + backend deps, frontend deps + production build
./scripts/start.sh     # → http://127.0.0.1:8765
```

Then connect a local runtime (e.g. Ollama) from the Dashboard. Full walkthrough, first task and API examples: [Quick start](#quick-start) below.

> ⭐ **If you want your AI subscriptions and local models behind one private API you own, star this repo** — it helps other local-AI users find it. Issues and pull requests welcome.

## Honest limits

- **Early software (v0.2).** macOS/Linux only, developer install (Python 3.11–3.13 + Node 20+); no Windows build or Docker image yet.
- **Local-first, not magic.** Cloud providers and subscription tools are opt-in and run under your accounts; subscription tools are for your own work, not for serving other people.
- See [DEVELOPMENT_STATUS.md](DEVELOPMENT_STATUS.md) for exactly what is done, what was validated and how, and what is not.


## Highlights

- 🔒 **Private by default.** Your files, chats and ratings never leave the device unless you opt in.
- 📚 **Knowledge base with citations.** Answers grounded in your folders and documents. In our tests this raised
  answer quality (SQuAD F1) from **11.5 to 65.7** for a 7B local model.
- 🎓 **Training Center.** Local teacher models write lessons, a local judge checks them, and your model is
  LoRA fine-tuned and re-imported, all on a 24 GB laptop. A new version is kept only if it passes the exam.
- 🔁 **Autopilot.** 👍/👎 ratings find your model's weakest task type, train for it overnight, trial the result
  and promote or roll it back.
- 🧭 **Smart router.** `model: "auto"` picks the best model per request from measured success, speed and your
  feedback; private requests stay local.
- 🧾 **Auditable.** Every model call, routing decision and training step is a hash-chained receipt.

**Status: v0.2.** See [DEVELOPMENT_STATUS.md](DEVELOPMENT_STATUS.md) for exactly what is done,
what was validated and how, and what is not.

## What it does

| Area | What you get |
|---|---|
| **Discovery** | Finds Ollama (`$OLLAMA_HOST` or `:11434`), LM Studio (`:1234`), llama.cpp server (`:8080`). Health-checks every 30 s. Manual endpoints are supported. |
| **Models** | Lists models with family, parameters, quantisation, context length and size. Real "test connection" can do a one-word generation round-trip. Default model, per-agent models, per-task overrides. |
| **Chat** | Streaming chat with any local model, optionally as an agent. Conversations persist in SQLite and are full-text searchable. |
| **Agents** | Named specialists with instructions, a model, temperature, tools, pre-approved tools, directory boundaries, an autonomy mode, memory settings and a step budget. Every config change is versioned. |
| **Memory** | Six kinds (conversation, task, agent, preference, execution, knowledge), stored in SQLite with an FTS5 index. Retrieval ranks by BM25, importance and recency, scoped per agent. Inspect, search and delete it in the UI. |
| **Tools** | List, read (text and PDF), write, search names, search contents, create folders, a restricted command runner, and memory search/save. Arguments are validated, sandboxed, time-limited, verified and audited. |
| **Governance** | Supervised (the default), controlled, and restricted autonomy. Directory allowlist, command allowlist, approvals, cancellation, timeouts and an append-only audit log. |
| **Orchestrator** | Routes: virtual model names (e.g. `smart`, `private`) backed by an ordered chain of local and/or cloud models, with **fallback** (the next model answers if one fails) or **round-robin** strategies. Usable everywhere a model is: the API, agents, chat and tasks. |
| **Cloud AI** | One-click connections to Anthropic (native Messages API), OpenAI, Gemini, Qwen/DashScope, DeepSeek, OpenRouter, Groq, Mistral and xAI. Keys are stored in the OS keychain only. Cloud models are excluded from file-reading tasks and from API keys unless you opt in. |
| **Command center** | The Dashboard is the control room. One command box takes `/slash` shortcuts (`/connect <agent>`, `/apis`, `/new-agent <name>`, `/disable <api>`, `/revoke <api>`, `/merge all`, `/task <agent>: <goal>`, `/approve <id>`, `/connect-cloud anthropic`, `/help` …) or plain English, which a **local** model turns into proposed actions. Read-only commands run at once; changes wait for your click, and destructive ones ask for confirmation. Below it are agent and API panels with one-click *Create API*, enable/disable, Mind access, merge and revoke. Every command runs through the normal routes as you, so it gets the same permissions and audit log. |
| **Accounts** | Login with local accounts (scrypt-hashed passwords, HttpOnly session cookies). The first visit creates the owner account; after that every page and `/api` route needs a login. Admins can add more accounts. |
| **My APIs** | **Connect an agent → get an API** in one click. One account can own many APIs. Each API has its own key, and its own conversations (per `session_id`) and memory, which no other API, and not the hub's own chats, can read. OpenAI `/v1/chat/completions`, Anthropic `/v1/messages`, and a simple `POST /v1/respond {"input": …}` endpoint, plus `/v1/memory` and `/v1/sessions` for the API's own data. |
| **Local Mind** | A shared brain you build on purpose: merge chosen APIs/chats into it (copies, so APIs stay isolated), **distill** them into knowledge with a local model, **export** a JSONL training set, or **LoRA fine-tune** with `mlx-lm` (Apple Silicon) and import the result into Ollama. APIs can opt in to read the Mind. |
| **Skills** | The 43-skill library from [Hermes Agent](https://github.com/NousResearch/hermes-agent) (MIT) plus your own, in the same `SKILL.md` format. Agents see an index, load a skill with `skill_view`, and write new skills with `skill_manage` as they learn. |
| **Hermes-style tools** | `skills_list`, `skill_view`, `skill_manage`, `memory` (curated notes + user profile), `session_search`, `todo`, `web_search`, `web_extract`, `patch_file`, `execute_code`, rebuilt on the hub's governed tool framework (approvals, sandbox, audit). See `third_party/hermes-agent/NOTICE.md`. |
| **Claude Code & Codex** | `claude_code` and `codex` tools hand coding/analysis tasks to the official CLIs, which run on **your Claude Pro/Max or ChatGPT subscription** (API-key variables are stripped so subscription billing is used). High risk (approval each time), approved folders only, read-only unless `allow_edits`; permission bypass is never used. Install Codex with `npm i -g @openai/codex && codex login`. Use for your own work, not behind APIs other people call. |
| **API gateway** | OpenAI-compatible `/v1/models`, `/v1/chat/completions` and Anthropic-compatible `/v1/messages` (streaming supported), protected by API keys you create in **My APIs**. Any OpenAI SDK or tool can use your local models, or an agent via `model="agent:<name>"`. |
| **Tasks** | Plan → governed execution loop → independent verification → report. Live progress over WebSocket. Stop, and resume after a restart when that is safe. |

## Data layer and `doctor`

The database (SQLite, WAL) lives in `~/.local-ai-hub/hub.db`. Schema changes are Alembic migrations that
run on start, and an automatic backup is taken first (`~/.local-ai-hub/backups`, newest 10 kept).

- **Receipt ledger** (from [VNX orchestration](https://github.com/Vinix24/vnx-orchestration)): every model
  call and job transition writes an append-only, SHA-256 hash-chained receipt with a deterministic
  accept / investigate / reject verdict. No prompt or reply text is stored. `GET /api/ledger`, `/api/ledger/verify`, `/api/ledger/stats`.
- **Dispatches**: lab missions run as dispatches with a lease and heartbeat; work that stops beating is marked
  `stalled` by a reconciler instead of looking busy forever. `GET /api/dispatches[/{id}]`.
- **Conversation usage and forks** (from Hermes Agent's session store): token totals per conversation and model,
  fork a chat at any message, lineage, pin/archive. `/api/conversations/{id}/usage|lineage|fork|flags`.
- **Doctor**: `./scripts/doctor.sh` checks schema, integrity, foreign keys, search indexes, the ledger chain,
  stuck work, providers, storage and backups. `--fix` repairs safely, `--backup`, `--migrate`, `--full`, `--json`.

### Knowledge base

Sidebar → **Knowledge**. Create a knowledge base and add **folders** (watched and rescanned every 15 minutes;
only changed files are re-read), **uploads** or **pasted text**. Supported: Markdown, text and code files, HTML,
PDF and Word (.docx). Hidden folders, `node_modules`, build output and anything that looks like a secret
(`.env`, keys, credentials) are never read. Documents are split into passages and searched two ways at once:
keywords (SQLite FTS5) and meaning (local embeddings, once you `ollama pull nomic-embed-text`), merged with
reciprocal-rank fusion.

- **Chats** get the most relevant passages with numbered citations, shown under the reply. Passages are
  withheld from cloud models unless *Settings → Knowledge base → Allow cloud models* is on.
- **Agents** have a `knowledge_search` tool.
- **Training Center** programs can *learn from documents*: the curriculum, exams and lessons are written
  from the knowledge base.

### Autopilot

Sidebar → **Autopilot** (off until you switch it on). Rate chat replies with 👍 / 👎. Once a day Autopilot
finds the task type (coding, analysis, creative, quick, general) with the most 👎, and trains your local
model for it in the Training Center: your 👎 questions steer the lessons and your 👍 answers become lessons
as they are. Teachers and judge are local models only, and private questions are never used. A trained model
that beats its predecessor on the exam goes on **trial** for a share of `auto` requests of that type; with
enough ratings it is **promoted** (the smart router prefers it) or **rolled back**. You can override either.
Ratings also steer the smart router directly. Every step is a ledger receipt (`autopilot.*`).

### AI Training Center

Sidebar → **Training Center**. Pick a **trainee** model, give it a goal (and skills, or let the lead teacher write
the curriculum), choose **teachers** (any connected model or agent) and a **judge**. Each round:
curriculum → held-out **exam** (never trained on) → baseline exam → teachers write **lessons** (twice as many for
weak skills) → the judge reviews every lesson: it answers the lesson's question itself first, then grades the
lesson against its own answer (you can overrule it) → train/valid JSONL → **LoRA fine-tune** with `mlx-lm` on the
4-bit base, fused at 4 bits and imported into Ollama as `<name>:r<round>` (about 4.6 GB for an 8B model) → the new
version sits the same exam. Rounds repeat
until the trainee reaches the target score or the round limit. One round runs at a time; each is a dispatch with
receipts in the ledger. Method *dataset* stops after writing the data, to train elsewhere.

Fine-tuning needs `mlx-lm` (Apple Silicon): `backend/.venv/bin/python -m pip install mlx-lm`, or set `mind_python`.
A trained version replaces the trainee only if it scores at least as well on the exam. Ollama can import fine-tunes of
Qwen3, Llama 3 and Gemma 3/4 models, but not Qwen2.5, Mistral or Gemma 2; the hub checks this before a round starts.
Fine-tuning a 7-8B model needs its MLX weights from Hugging Face (about 4-5 GB, downloaded once). Models loaded
in Ollama are unloaded before training, so an 8B fine-tune fits in 24 GB of memory.

### Advanced features (v0.3)

| Feature | What it does | Where |
|---|---|---|
| **Smart router** | Model name `auto`: classifies each request (coding, analysis, creative, quick, private) and picks the model with the best measured success rate and speed from the receipt ledger. Local first; *private* requests never leave the device. Every choice is a `route.decision` receipt. | Any model picker, `/v1` (`model: "auto"`), `GET /api/router/explain?text=` |
| **Review gate for lab missions** | A different model checks the final report and answers `VERDICT: PASS/FAIL`. Advisory by default; *blocking* fails the mission on FAIL. | Settings → Smart features |
| **Semantic memory search** | Local embeddings (`ollama pull nomic-embed-text`) blended with keyword search, indexed in the background. Memory text never goes to the cloud. | Settings, Data & Ledger |
| **Context compression** | Summarises the older part of a long chat into a linked continuation (and a memory). Manual or after N messages. | `POST /api/conversations/{id}/compress`, Settings |
| **API spending limits** | Daily token budget per API (HTTP 429 when reached, resets 00:00 UTC), daily usage history, and a warning when a day runs 3x above its 7-day average. | My APIs, `GET /api/api-keys/{id}/usage` |
| **Ledger seals** | Hourly (and on shutdown) the chain head is written to `~/.local-ai-hub/ledger-seals.ndjson`, outside the database, so even a fully re-hashed history is detected. Copy that file elsewhere for real assurance. | Data & Ledger, doctor |
| **Backups and restore** | Scheduled backups (every 24 h by default, newest 10 kept) and a one-click restore that first backs up the current state. | Data & Ledger, Settings |
| **Data & Ledger page** | Health checks, model performance, smart-router tester, dispatches, receipts, backups. | Sidebar → Data & Ledger |

## Quick start

Requirements: **Python 3.11–3.13**, **Node.js 20+**, and macOS or Linux.

```bash
./scripts/setup.sh     # venv + backend deps, frontend deps + production build
./scripts/start.sh     # → http://127.0.0.1:8765
```

Then install a local model runtime if you don't have one:

```bash
# macOS: download the app from https://ollama.com/download, or:  brew install ollama
ollama serve           # (the desktop app does this for you)
ollama pull llama3.2   # ~2 GB; a 3B model handles chat and simple tasks
```

Click **Discover runtimes** on the Dashboard. Your models appear on the **Models** page.

### First task in 60 seconds
1. **Tools** → add an approved directory (e.g. `~/Documents/research`, read-only).
2. **Tasks** → "List the files in my research folder and summarise the newest one".
3. Approve each tool call as it appears (you are in *supervised* mode).
4. Read the step-by-step execution, the independent verification and the final report.
   Restart the app: everything is still there.

### Use your local models from other apps
The easiest way: **Agents → Create API** (or **My APIs → Connect an agent**). You get a key that always
answers as that agent, with its own private history and memory:

```bash
curl http://127.0.0.1:8765/v1/respond -H "Authorization: Bearer lah_..." \
  -H "Content-Type: application/json" -d '{"input": "Hello!", "session_id": "customer-42"}'
# → {"output": "...", "session_id": "customer-42", ...}
```

Or create a custom key in **My APIs** and point any OpenAI-compatible client at the hub:

```python
from openai import OpenAI
client = OpenAI(base_url="http://127.0.0.1:8765/v1", api_key="lah_...")
r = client.chat.completions.create(model="qwen3:8b",          # or "agent:General Assistant"
                                   messages=[{"role": "user", "content": "Hello"}])
print(r.choices[0].message.content)
```

Keys can be limited to specific models, set with a rate limit, disabled, or revoked.
Only a SHA-256 hash of each key is stored. Revoking an API deletes its private data (merge it
into the Local Mind first to keep it). The gateway is chat-only: tools run only inside
governed Tasks.

### Recruitment room (custom personalities)
Sidebar → **Recruitment room**. Start from a candidate profile (support rep, tutor, engineer, copywriter, analyst,
sales, companion, or blank) and design the agent:
- **Identity:** avatar, name, job title, tagline, backstory.
- **Personality:** 8 sliders: warmth, humour, formality, detail, creativity, directness, empathy, confidence.
- **Tone and voice:** tone words, speaking style, language, greeting, catchphrases.
- **Expertise and goals.**
- **Rules:** "always" and "never" lists.
- **Example conversations.**
- **Brain and tools:** any model, route or personal agent, such as your Claude subscription, plus tools and memory.

**Interview** the candidate in a live chat (nothing is saved), then **Hire**, optionally with its own API. Click a team
member to retrain them; their existing APIs pick up the new personality immediately. The profile is stored on the
agent (`agents.persona`) and compiled into its system prompt, so it applies in chat, tasks and APIs.

### Connect every kind of AI agent (Connections page)
- **Your own AI agents.** Each one gets a personal API, signed in with your own account:
  - Claude Code (Claude Pro/Max)
  - Codex (ChatGPT)
  - Gemini CLI (Google account, free tier)
  - Qwen Code
  - GitHub Copilot CLI
  - **any other agent CLI** you add as a custom agent: a program, its arguments with `{prompt}` / `{model}`, and text or JSON output.
- **Cloud AI with an API key:** OpenAI, Anthropic, Gemini, Groq, OpenRouter and more. The key goes to the Keychain.
- **Any OpenAI-compatible endpoint:** LM Studio, vLLM, llama.cpp, another hub and so on.
- **Local runtimes:** detected automatically.
- **Turn any model into an agent API** in one click.

**No Terminal needed:** each agent card has **Install** (runs `npm install -g` for the official package) and
**Sign in**. Sign in runs the app's own login (`claude auth login`, `codex login`, `copilot login`; for Gemini,
"Sign in with Google" is selected in its settings and a sign-in run is started). The vendor's page opens in your
browser, and a fallback link and any device code are shown on the card. The app stores its own login; the hub never
touches it. Qwen Code still has to be signed in once from its own window.

Command box: `/connect-claude`, `/connect-gemini`, `/connect-qwen`, `/connect-copilot`, `/connect-chatgpt`,
`/connect-agent <custom id>`, `/connections`.

### Your Claude / ChatGPT / Gemini plan as a personal API
Connections → **Your AI agents** → **Connect**. The hub checks that the official app on this Mac is installed and signed in,
sends a real test message, and then creates an agent and a personal API key for it. Calls to that API run Claude Code in
chat-only mode (no tools, no file access, empty sandbox folder), and the answer comes back through the API,
in OpenAI or Anthropic format, with per-session memory.

- The hub never sees your password or login tokens; the official app does the sign-in.
- **Personal use only:** only APIs owned by the account that connected it can use it, it is never picked as an
  automatic fallback, it handles one request at a time, and it is capped at `subscription_max_per_hour` (60).
  Don't share the key or put it behind a public service; that would break Anthropic's / OpenAI's terms.
- Optional fallback: choose a local model to answer when your plan is busy or at its usage limit.

### Use your APIs from your other devices (Tailscale)
The hub only listens on this computer. To reach it from your phone, laptop or tablet, use
[Tailscale](https://tailscale.com), a free private network made of your own devices only:
1. Install Tailscale on this Mac (`brew install --cask tailscale` or the Mac App Store) and on
   each device, and sign in with the same account everywhere.
2. Run `./scripts/remote-access.sh on`, then restart the hub.
3. From any of your devices: UI at `https://<mac-name>.<tailnet>.ts.net`, API at
   `https://<mac-name>.<tailnet>.ts.net/v1` (e.g. `POST …/v1/respond`) with your hub API keys.

This uses `tailscale serve` (tailnet only), never Funnel (the public internet). Login and API keys still
apply. Turn it off with `./scripts/remote-access.sh off`. The Mac must be awake for devices to reach it.

### Local Mind fine-tuning (optional)
Distill and export work out of the box. LoRA fine-tuning needs Apple's `mlx-lm` on an
Apple Silicon Mac:
```bash
backend/.venv/bin/python -m pip install mlx-lm
```
Then go to **Local Mind → Fine-tune** and pick a base model (e.g. `mlx-community/Qwen2.5-1.5B-Instruct-4bit`).

### Make the API available to every app, all the time
```bash
./scripts/install-service.sh     # login service: starts at login, restarts on crash
./scripts/uninstall-service.sh   # remove it (your data is kept)
```
Then point tools at the hub, e.g. in `~/.zshrc`:
```bash
export OPENAI_BASE_URL=http://127.0.0.1:8765/v1   OPENAI_API_KEY=lah_...
export ANTHROPIC_BASE_URL=http://127.0.0.1:8765   ANTHROPIC_API_KEY=lah_...
```

### Development
```bash
./scripts/dev.sh       # backend :8765 with reload + Next.js dev server :3000
./scripts/test.sh      # backend pytest + frontend vitest + typecheck + build
```

## Choosing a model for tasks
Tasks rely on the model producing one JSON action at a time. Small models (1–3B) chat
well but are less reliable at multi-step tool use. Prefer 7B+ instruction-tuned models
(e.g. `qwen3:8b`, which has been validated end-to-end, or `qwen2.5:7b` / `llama3.1:8b`) for tasks.
Reasoning models such as qwen3 run tasks with thinking switched off, for speed and reliable
JSON. You can enable thinking for chat and the API in Settings. If a model emits invalid JSON three
times in a row, the task fails cleanly rather than guessing.

## Repository layout
```
backend/            FastAPI app (Python package `hub`)
  hub/providers/    provider interface, Ollama + OpenAI-compatible adapters, discovery, router
  hub/agents/       agent config, lifecycle, selection
  hub/auth/         accounts, password hashing, login sessions
  hub/gateway/      API keys and rate limiting for /v1
  hub/mind/         Local Mind: merge, distill, export, fine-tune jobs
  hub/skills/       SKILL.md loader/manager; bundled/ = Hermes Agent skills (MIT)
  hub/memory/       memory store + FTS5 retrieval + context assembly
  hub/tools/        tool framework, filesystem/command/memory tools, executor
  hub/governance/   path sandbox, policy engine, approvals
  hub/orchestration/ task engine (plan / execute / verify / recover)
  hub/api/          REST + SSE + WebSocket routes
  hub/database/     SQLAlchemy models, session; migrations/ holds Alembic revisions
  tests/            acceptance, security, provider and memory tests
apps/frontend/      Next.js + TypeScript + Tailwind (shadcn/ui-style components)
docs/               ARCHITECTURE.md, SECURITY.md
third_party/        licences and notices for code taken from other projects (Hermes Agent)
scripts/            setup / start / dev / test
```

## Research & reproducible results

The [`paper/`](paper/) folder holds a draft paper describing the system, and [`experiments/`](experiments/) holds
the evaluation harness behind it. Four experiments use public benchmarks with objective scoring and run the
shipped code in an isolated data folder:

| | Question | Pilot result (24 GB Apple M5, 10–20 items each) |
|---|---|---|
| **E1** | Can a small local judge be trusted? | Near-perfect with a reference answer (AUC 0.98–1.00). Reviewing lessons without one, judges passed every wrong answer; *solve-then-grade* review now catches most of them. |
| **E2** | Does the knowledge base help? | Yes: F1 11.5 → 65.7 (Qwen2.5-7B, p = 0.002) and 14.0 → 56.7 (Qwen3-8B). |
| **E3** | Does training improve the model? | A full round, including 8B LoRA, runs end to end in memory and does no harm; the pilot test set was too easy to show a gain. |
| **E4** | Does 👍/👎 feedback improve routing? | The router already picked the best model; feedback needs models with different strengths to show an effect. |

Every number comes from the per-item records in [`experiments/results/`](experiments/results/) (summary in
[`REPORT.md`](experiments/results/REPORT.md)). Reproduce with
`backend/.venv/bin/python -m experiments.run e1` (then `e2`, `e3`, `e4`, `report`); see
[experiments/README.md](experiments/README.md).

## Documentation
- [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md): how the pieces fit together, and how to add a provider or a tool
- [docs/SECURITY.md](docs/SECURITY.md): the threat model and the controls in place
- [docs/README.md](docs/README.md): index of all documentation
- [DEVELOPMENT_STATUS.md](DEVELOPMENT_STATUS.md): what is complete, what isn't, known limitations and next milestones

## Contributing

Bug reports, ideas and pull requests are welcome: see [CONTRIBUTING.md](CONTRIBUTING.md) and the
[Code of Conduct](CODE_OF_CONDUCT.md). Changes are listed in [CHANGELOG.md](CHANGELOG.md).

## Citation

If you use Local AI Hub or its evaluation harness in research, please cite it using
[CITATION.cff](CITATION.cff) (GitHub's *Cite this repository* button).

## License

[MIT](LICENSE). Parts adapt designs from [Hermes Agent](https://github.com/NousResearch/hermes-agent) (Nous Research)
and [VNX Orchestration](https://github.com/Vinix24/vnx-orchestration), both MIT; see `third_party/`.
