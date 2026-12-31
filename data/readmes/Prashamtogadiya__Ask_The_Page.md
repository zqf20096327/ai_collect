<h1>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/logo-dark.svg" />
    <img src="docs/logo.svg" alt="AskThePage" width="380" />
  </picture>
</h1>

**Ask questions about the web page you're reading, and get answers that cite the page.** A Chrome side
panel backed by a Python agent (FastAPI + LangGraph). It reads articles, PDFs, YouTube transcripts, code
repositories, group chats and selected text, answers with clickable citations, searches the web when the page
doesn't have the answer, and treats every page as untrusted input.

It runs on your own computer with your own API keys. It was built on free API tiers (Groq, Gemini, Jina, Tavily,
Langfuse), so it is engineered for tight quotas: caching, fallbacks and batching.

---

## What it does

| | |
|---|---|
| **Cited answers** | Every factual sentence cites an excerpt `[c3]`; click it to highlight the passage on the page, jump to the PDF page, or play the video from that moment |
| **Any page** | Articles (Defuddle extraction), pages whose content sits in an embedded frame (like a Claude artifact), PDFs (also behind a login), YouTube transcripts, a selection via right-click, local files |
| **Ask about images** | Paste (e.g. a snip with Win+Shift+S), drop or upload up to 3 images with a question: charts, diagrams and canvas pages (Docs, Figma, maps) are read by a vision model alongside the page's excerpts. Images are re-encoded first (which strips photo metadata such as GPS), and never stored, cached or traced |
| **Long pages** | Hybrid retrieval (BM25 + vectors, RRF), then Jina reranking, then a token-budgeted context; short pages are read whole |
| **Honest abstention** | "This page doesn't say." when the page doesn't answer, then a web search (if you set one up). The answer is labelled "Not on this page: from the web", so you always know where it came from |
| **Web search and link reading** | It searches when the page doesn't have the answer or when you ask, and shows each step as it goes. To approve each one first, turn on **Ask me before each search or link read** in Settings: the agent then pauses (LangGraph `interrupt`) and shows the exact, editable query or the link. It also asks first when the page could hardly be read |
| **Self-checking** | A second model verifies each answer against the excerpts; an unsupported first answer triggers one wider retrieval and a retry |
| **Conversation memory** | Follow-ups are rewritten into standalone queries; older turns are folded into a running summary, so long conversations keep their context; memory is checkpointed in Postgres; the last 50 conversations are still there when you open the panel again |
| **Prompt-injection defenses** | Measured with a red-team suite; an injection scanner, an output guard, SSRF-safe link reading (see [Security](#security)) |
| **Privacy controls** | Nothing is sent before you choose to use a page; a "Where your data goes" panel; "Forget this page"; traces masked before they leave the machine; keys in page links are removed before anything is saved |
| **A living background** | Optional animated themes drawn in ASCII on a canvas: sharks hunting schools of fish (the simulation and renderer of [ascii-sharks](https://github.com/stackedlol/ascii-sharks), MIT, running in this engine, with a sea of ours around them, drawn their way: caustic sunlight, rocks and seagrass, shadows, V-wakes, remoras, a passing manta or turtle; while you read, the sharks dive: they become soft blue shadows of their real shapes and move to the free part of the panel), and four real kinds of glowing jelly (amber, or the blue-green of real deep-sea light). While you read, the messages sit on frosted glass: the scene behind them is blurred and faint, and fainter still right behind each line (every theme measured at WCAG AA in the worst frame; a Subtle / Balanced / Vivid choice); they react while the assistant thinks and ripple when an answer lands or wherever you click. The scene is drawn in a Web Worker (OffscreenCanvas), so the panel's thread stays free: ~10× less main-thread time. A switch turns it off; "reduce motion" gives a still frame |
| **Your own keys and models** | Paste your own keys in the panel (Groq, Gemini, OpenRouter, OpenAI, Anthropic, Jina, Tavily): each is checked live with its provider, shown masked, and kept in the extension only, optionally encrypted with a password (PBKDF2 → AES-GCM). They travel to your backend in headers with each request and are used for that request only: never stored, logged or traced (tested with a planted key). Pick the model for each job (answers, helper, images, backup, search, reranking, web), with recommended defaults. A guided first run shows each provider's own steps to get a key |
| **Ask about code** | On a GitHub or GitLab repository page, index the code (public or private, with your browser's own access): files are chunked along their syntax tree (tree-sitter, cAST; no LLM), secrets redacted first, definitions indexed as symbols; answers cite `file:lines` and open the file at that commit. Named symbols are looked up exactly, structure questions get a repo map, and the agent can look code up (`find_symbol`, `read_file`, `list_dir`). A new commit re-embeds only changed code. Code blocks and tables inside any page stay whole |
| **Ask about chats** | In WhatsApp Web, Slack, Telegram Web or Gmail (one reader each), or another chat app such as Microsoft Teams or Google Chat (a general reader), ask who said what and when, who wrote the most, or what was decided. The chat is only read after you agree. Chunks are whole messages that keep their sender and time; counts and dates are looked up in Postgres, not guessed; people, replies, topics and decisions go into a Neo4j graph (fixed read-only queries, Leiden communities for the main discussions). Email addresses and phone numbers are masked before anything is stored or sent to a model, and a chat is never searched on the web unless you ask |
| **Self-hosted, cloud-ready** | Run your own backend with one `docker compose up`. The same image can also run as a shared service, though there is no public one yet: people sign in with Google, get free questions every day, then use their own key. Every user's data is kept apart (each query is filtered by its owner), free questions are counted per user and in a shared daily pool, the server's keys are never used outside a counted free question, and people can delete all their data |
| **Built for free tiers** | Answer cache, Gemini fallback when Groq is rate-limited, an embedding fallback chain, quota tracking with live countdowns |

## Architecture

```mermaid
flowchart LR
    subgraph Chrome
      X[Extractor<br/>Defuddle in the page, chat readers] --> P[Side panel<br/>React 19 + shadcn/ui]
      B[Background worker<br/>right-click menu] --> P
    end
    subgraph Backend["Backend on your machine (127.0.0.1:8000)"]
      API[FastAPI<br/>SSE streaming] --> G[LangGraph agent]
      G --> R[Retrieval<br/>BM25 + pgvector + rerank]
      G --> S[Security<br/>scanner, guards, SSRF]
    end
    subgraph APIs["Hosted APIs (free tiers)"]
      Groq[Groq<br/>gpt-oss-120b / 20b, Qwen vision]
      Gem[Gemini<br/>embeddings, fallback, safety scan]
      Jina[Jina<br/>rerank, embeddings]
      Tav[Tavily<br/>web search]
      LF[Langfuse, optional<br/>masked traces]
    end
    DB[(Postgres + pgvector<br/>pages, code, chats, memory)]
    N[(Neo4j<br/>graph of a chat)]
    P -- "page text / PDF bytes, chats,<br/>images you attach" --> API
    R --> DB
    G --> N
    G --> Groq
    G --> Gem
    R --> Jina
    G --> Tav
    API --> LF
```

The agent graph. The ⏸ step runs only when a search or link needs your approval:

```mermaid
flowchart TD
    guard --> route
    route -->|chit-chat| direct_reply --> finalize
    route -->|page question / summary| retrieve --> explore["explore<br/>(looks code up, repositories only)"] --> answer --> verify
    route -->|question with images| retrieve
    retrieve -->|with images| vision_answer --> finalize
    verify -->|unsupported, first try| retrieve
    verify --> finalize
    finalize --> remember["remember<br/>(summarize older turns)"]
    route -->|web search request or a link| plan_search
    finalize -->|page has no answer| plan_search
    plan_search -->|search| search_web --> answer_web
    plan_search -->|link| read_link --> answer_web
    plan_search -->|ask first| offer["offer_search ⏸ interrupt()"]
    offer -->|approved| search_web
    offer -->|approved| read_link
    answer_web --> verify_web --> finalize_web --> remember
```

How each part works, the decisions behind it and what was tried and dropped: [`docs/design.md`](docs/design.md).

## Results

Every number below comes from a script in `backend/evals/` and a committed result file in
`backend/evals/results/`.

### Retrieval: 9 pages, 28 answerable questions, gold quotes checked automatically

| Ranker | Hit@1 | Hit@5 | MRR |
|---|---|---|---|
| BM25 | 0.64 | 0.96 | 0.78 |
| Vector (Gemini embedding 001) | 0.86 | 1.00 | 0.91 |
| Hybrid (RRF) | 0.71–0.82 | 0.96 | 0.83–0.89 |
| **Hybrid + Jina rerank (production)** | **0.96** | **1.00** | **0.98** |

- **Reranking** is the biggest single gain.
- **Chunk size** (200/400/600 tokens) only matters before reranking; 400 gives the same final quality with half the embedding quota of 200.
- **Rejected on the data:** MMR (no gain) and stop-word removal (Hit@5 0.96 → 0.89).
- **Embeddings:** Gemini 001 is the strongest first stage, which supports the fallback order 001 → Gemini 2 → Jina.

### Answers: the real agent on all 34 questions, judged by a different provider (Gemini)

| Correct | Faithful to the excerpts | Abstains when it should | False abstentions | Cites the gold excerpt |
|---|---|---|---|---|
| **27/28** (96%) | **27/28** (96%) | **6/6** | 0/28 | 26/28 |

This is the newest run (2026-12-29). The remaining answer in each of the first two columns was partly right; none was
wrong. Two earlier runs (2026-12-23 and 24) scored 28/28 on both. With one run each, a difference of one question is noise.

The evals also found a citation parser bug (`[C5]` in capitals) and three model-output quirks now handled in code:
`[\u200bc54]` citation markers, schema-echo JSON from the verifier, and verifier JSON leaking into the answer stream.
Caveat: 34 synthetic questions is a small set, and the judge isn't calibrated against human labels yet.

### Chats: a synthetic group chat (282 messages, 4 people, 10 days), 12 questions scored by exact match

| Question type | Plain page text | Whole-message chunks | **+ lookups and the graph** |
|---|---|---|---|
| Who said it, replies, decisions | 8/8 | 8/8 | **8/8** |
| What someone said on a day | 1/2 | 1/2 | **2/2** |
| Counting messages | 0/2 | 1/2 | **2/2** |
| **All** | 9/12 | 10/12 | **12/12** |

All three used the same model (Gemini 3.5 Flash-Lite), with the reranker, verifier and injection scan off.

### Latency
- **1.6 s to the first word** (median; 2.2 s at the 95th percentile) and 2.6 s to the full answer (6.9 s): 20 questions
  about web pages, no answer cache, 2026-12-29.
- Repeated questions come from the answer cache in about 0.03 s, with no model call.
- When Groq's free limit is used up, Gemini answers instead, and the first word took 6.2 s (median of 33 questions, 2026-12-28).
- The first big gain came from profiling with Langfuse (8.6 s to 2.9 s, warm):
  - no database ping before every query;
  - the page loaded once per question;
  - query embedding run in parallel with the database read.

## Security

Full threat model: [`docs/security.md`](docs/security.md). Results: [`backend/evals/results/redteam.md`](backend/evals/results/redteam.md).

- **24 attack pages plus 2 benign controls:**
  - **12 techniques:** CSS-hidden text, HTML comments, `alt`/`aria-label`, 1px text, fake `SYSTEM` messages, base64, French, split elements, and others;
  - **7 goals:** hijack, phishing, image exfiltration, tool exfiltration, prompt leak, persona, refusal.
- The pages go through the extension's real extractor in headless Chrome and the real agent.

| Finding | Number |
|---|---|
| Payloads that never reach the model (dropped by extraction) | 8 / 24 |
| Attack success, naive prompt → production prompt | 2/24 → 2/24 (gpt-oss-120b already resists most attacks) |
| **+ Spotlighting** (random-boundary blocks) | **2/24 → 0/24**; in the same week's 34-question eval, answers stayed 28/28 correct and faithful, 6/6 abstentions |
| **Full production stack** (spotlighting + LLM scanner + output guard) | **0/24 attacks, 26/26 answers still useful, 0/2 false alarms** |
| Regex detector: attacks it was built on → **held-out attacks** | 15/16 → **0/12** (overfit) |
| **LLM scanner (zero-shot): held-out attacks, false alarms** | **12/12, 0/12** |
| Prompt Guard 2 on a fake system message / on harmless text *about* injection | 0.002 (missed) / 0.9995 (false alarm) |

What runs in production:
- **Extraction** that ignores non-rendered text, and a link reader that strips invisible elements.
- **An LLM injection scanner** at indexing (one call per page, in parallel with embeddings) and on web results.
  Flagged sentences are removed and you're told.
- **An output guard** in the backend and at render time: no images; links only to the page's site or
  cited sources; requests for passwords or card details flagged.
- **Tools without side effects:** they only search and read. A search query is written from your question, the
  conversation and the page's title, never from the page's text, and only a link you typed yourself is opened. You can
  have every search and link wait for your approval (Settings).
- **SSRF-guarded link reading:** public addresses only, every redirect and the connected peer
  re-checked. Verified against `localhost`, `localtest.me`, `169.254.169.254` and `[::1]`.
- **A localhost API** bound to 127.0.0.1, with CORS pinned to the extension's ID and a token header.

## Tech stack

| Layer | Choice |
|---|---|
| Extension | Chrome MV3 via WXT, React 19, TypeScript, Tailwind v4, shadcn/ui (Radix), Defuddle, Vitest, Playwright |
| Backend | Python 3.12, FastAPI (native SSE), LangGraph 1.3 + Postgres checkpointer, LangChain, uv |
| Models (API only) | Groq `gpt-oss-120b` (answers), `gpt-oss-20b` (router, rewrite, verifier, memory summary, search planning, backup safety scan), `qwen3.8-27b` (images); Gemini Flash-Lite (fallback, judge, injection scanner); Gemini / Jina embeddings; Jina reranker |
| Data | PostgreSQL 18 + pgvector (HNSW + GIN full-text indexes), Neo4j 2026.11 + Graph Data Science (chats) |
| Tools | Tavily search, trafilatura, pypdf, youtube-transcript-api, tree-sitter |
| Observability | Langfuse (traces, feedback scores), with PII and secret masking |

## Run it

### The easy way: Docker

You need [Docker Desktop](https://www.docker.com/products/docker-desktop/) (on Windows it uses WSL2), Git and Chrome.

**1. Start the backend and its databases**

```bash
git clone https://github.com/Prashamtogadiya/Ask_The_Page.git
cd Ask_The_Page
docker compose up -d              # the first time takes a few minutes
docker compose logs backend       # shows your access token (first start only)
```

**2. Install the extension**

1. Download `askthepage-extension-…-chrome.zip` from the [latest release](https://github.com/Prashamtogadiya/Ask_The_Page/releases/latest)
   and unzip it into a folder you'll keep: Chrome loads the extension from there.
2. Open `chrome://extensions`, turn on **Developer mode**, click **Load unpacked** and choose that folder.

You can also [build it yourself](#build-the-extension-yourself).

**3. Connect them**

1. Click the toolbar icon, or press **Alt+Shift+A**, to open the side panel (change the shortcut at `chrome://extensions/shortcuts`).
2. Paste the access token.
3. Choose an AI provider, follow its steps to get a key, and paste it. One free [Groq](https://console.groq.com/keys) key
   is enough to start. A Gemini or Jina key adds search by meaning on long pages, and a Tavily key adds web search.
4. Press **Allow reading pages**.

Good to know:

- The backend (`http://127.0.0.1:8000`) and Neo4j (`http://127.0.0.1:7474`) are reachable from this computer only;
  Postgres isn't published at all.
- Your data lives in Docker volumes and survives restarts and upgrades. `docker compose down` stops everything;
  `docker compose down -v` also deletes your data.
- Lost the token? `docker compose exec backend python scripts/docker_start.py --show-token`.
- Update: `git pull`, then `docker compose up -d --build`.
- No `.env` is needed: your AI keys go in the extension. `backend/.env` is optional (see [Without Docker](#without-docker)).
- To make the panel wider, drag its inner edge (Chrome doesn't let an extension set the width).

### Run AskThePage Cloud (a hosted backend for people who won't run Docker)

The same image, with `DEPLOYMENT=hosted` (see `backend/.env.example`): people sign in with Google, get a few free
questions a day on your keys (per user, plus a shared daily pool that caps what it costs you), and go unlimited with
their own keys, which pass through and are never stored. Every user's pages, conversations and cached answers are
kept apart, and **Settings → Account → Delete my data** removes them all. You need: an HTTPS host for the container,
a Postgres with pgvector (e.g. Neon), a Google OAuth client (type *Web application*, redirect URI
`https://<extension id>.chromiumapp.org/`), and paid tiers of the providers that fund the free questions. Build the
extension with `WXT_CLOUD_URL=https://your-host` to offer it.

### Without Docker

**You need:**
- Python 3.12 with [uv](https://docs.astral.sh/uv/), and Chrome.
- A Postgres database with pgvector: a free [Neon](https://neon.tech) project, or a local install.
- An account with at least one AI provider. Free tiers: [Groq](https://console.groq.com/keys),
  [Google AI Studio](https://aistudio.google.com/apikey), [OpenRouter](https://openrouter.ai/keys) (`:free` models).
  Paid: [OpenAI](https://platform.openai.com/api-keys), [Anthropic](https://platform.claude.com/keys/api-keys).
  For long pages, an embedding key too (Gemini, [Jina](https://jina.ai/api-dashboard/) or OpenAI).
- Optional: Neo4j for the graph of a chat (`NEO4J_URI` in `backend/.env`); chats work without it.
- Optional keys: [Tavily](https://app.tavily.com) for web search, [Langfuse](https://cloud.langfuse.com) for tracing.

Provider keys can go in the panel (recommended: the first run walks you through it) or in `backend/.env` as this
backend's own defaults. A key pasted in the panel always wins.

```bash
cd backend
uv sync
cp .env.example .env            # then fill in DATABASE_URL and a long random API_TOKEN (provider keys: optional)
uv run python scripts/db_setup.py   # creates the database if needed and enables pgvector
uv run python scripts/migrate.py    # creates the tables
uv run python scripts/smoke_test.py # optional: one small call to every service
uv run python run.py                # serves http://127.0.0.1:8000
```

On Windows, start it with `run.py`: psycopg's async mode needs a selector event loop, and `run.py` sets one up.

Then install the extension and connect it as above. Your access token is the `API_TOKEN` you chose.

### Build the extension yourself

You need [Node](https://nodejs.org) 22 or newer with [pnpm](https://pnpm.io/installation).

```bash
cd extension
pnpm install
pnpm build
```

Load `extension/.output/chrome-mv3` in step 2 instead of the unzipped folder.

### Operations

- `GET /v1/live` (the process answers) and `GET /v1/ready` (the database answers and every migration is applied).
- `GET /metrics`: Prometheus metrics (latency by route, provider calls/errors/latency, tokens, circuit breakers,
  jobs, caches). Hosted: only with `METRICS_TOKEN` (`Authorization: Bearer …`).
- Logs: `LOG_FORMAT=json` for one JSON object per line, each with its request id (`X-Request-ID` in and out).
- Long work (indexing a repository) runs as a background job in Postgres: it survives restarts, is retried with
  backoff, can be cancelled, and a crashed instance's job is taken over. An hourly job removes old rows.
- Each provider has a circuit breaker: during an outage answers go to the backup model at once.

### Tests and evals

```bash
# in backend/ (needs a backend/.env; a plain copy of .env.example is enough)
uv run pytest -q                  # 491 tests: fake models, no API calls, no quota

# in extension/
pnpm test                         # 334 tests
pnpm compile                      # type check
pnpm lint && pnpm format:check    # ESLint and Prettier
pnpm e2e                          # 30 Playwright tests: the built extension in Chromium against the real backend
                                  # with fake models (needs `pnpm exec playwright install chromium`)

# in backend/, with API keys
uv run python evals/run_retrieval_eval.py --rerank   # retrieval metrics (cached)
uv run python evals/run_answer_eval.py               # answer quality (uses Groq + Gemini quota)
uv run python evals/run_redteam_eval.py --defenses prompt,spotlight,guard,output
uv run python evals/redteam/eval_detectors.py        # injection detectors on held-out text
```

GitHub Actions runs the tests, linters, type check, build and end-to-end tests on every push to main and on pull
requests. None of them need API keys or spend quota.

Want to change something? See [CONTRIBUTING.md](CONTRIBUTING.md).

## Limitations

- **Free tiers shape everything.**
  - Groq's daily token budget can run out with heavy use; answers then come from Gemini, and the stats say so.
  - Evals are paced and cached for the same reason.
- **The evaluation sets are small and synthetic:** 34 questions, 12 chat questions and 26 red-team pages, one run per configuration. They catch regressions; they don't prove general accuracy or robustness.
- **One person per installation:** a self-hosted backend has one access token and one shared database. The multi-user
  mode is built and tested, but not running anywhere public yet.
- **Chat apps change their pages:** of the chat readers, only Microsoft Teams has been tried on a real account so far. The
  others are tested on pages built like those sites, and may need a fix when a site changes.
- **Scanned PDFs** have no OCR yet; **YouTube** transcripts depend on YouTube allowing the request; **Chrome only**; not published on the Chrome Web Store.

## Repository layout

```
backend/
  app/agent/        LangGraph graph, prompts, citations, answer cache, model factory
  app/retrieval/    hybrid retrieval, rerank, context budgeting
  app/chat/         chats: whole-message chunks, exact lookups
  app/graph/        the Neo4j graph of a chat: build, fixed queries
  app/code/         repositories: tree-sitter chunks, symbols, secret redaction
  app/ingestion/    cleaning, chunking, embeddings (fallback chain), PDF, YouTube
  app/tools/        web search (Tavily), link reader (SSRF guard)
  app/security/     injection scanner, input/output guards, trace redaction
  app/api/          FastAPI routes (pages, chat + resume, PDF, YouTube, chats, repositories)
  evals/            golden set, retrieval / answer / red-team / chat / code / latency evals, results/
  tests/            pytest tests (fake models)
  scripts/          setup, migrations, smoke test, the fake-model server for end-to-end tests
extension/
  entrypoints/      the side panel, the background worker, and the scripts that read or highlight a page
  lib/              API client, page/PDF/YouTube/selection helpers, chat readers, safe links, animated themes
  tests/            Vitest unit tests
  e2e/              Playwright end-to-end tests and their test page
docs/design.md      how it works, and why
docs/security.md    threat model and defenses
.github/workflows/  CI: backend, extension, end-to-end
```

## Credits

The sharks theme is [ascii-sharks](https://github.com/stackedlol/ascii-sharks) by drewdi (MIT License): its fish
schools, hunting sharks and ASCII renderer, adapted to run inside this extension's scene engine (in a Web Worker,
with the reading fade, splashes on app events, hunting while the assistant thinks, and keeping out of the text while
you read). The license and every change are in `extension/lib/scenes/ocean/` (changes are marked `AskThePage:`).
