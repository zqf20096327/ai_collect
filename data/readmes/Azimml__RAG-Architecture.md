# RAG Architecture

A universal Retrieval-Augmented Generation (RAG) architecture that combines
**multiple data routes** into one grounded, multilingual chat API. The
reference implementation powers a bilingual (Uzbek / Russian) support
assistant for a careers portal, served over a web widget and a Telegram bot,
but the retrieval core is domain-agnostic.

The design goal is simple: **never answer from the model's memory alone.**
Every answer is grounded in retrieved context, and when the system is not
confident it hands the conversation to a human operator instead of guessing.

---

## What "multiple data routes" means

Most RAG demos have a single source of truth and a single retrieval strategy.
Real assistants do not. This architecture fuses several independent *routes*,
each contributing evidence to the final answer:

| Route | Source | Retrieval strategy |
|-------|--------|--------------------|
| **Semantic** | Embedded site pages + FAQ | Dense cosine similarity over an embedding matrix |
| **Lexical** | Same corpus, tokenized | Okapi BM25 with language-aware normalization |
| **Structured facts** | Parsed entities (team, contacts, agencies, tariffs) | Deterministic lookup, no model call |
| **Live fallback** | The origin website | On-demand fetch when a fact is missing from the index |
| **Human** | Operators | Handoff queue when confidence is low or requested |

The routes are **complementary**: dense retrieval captures paraphrase and
intent; BM25 anchors rare tokens, numbers, and named entities; structured
facts guarantee correct answers for high-value questions (contacts, prices,
lists); the live route and human handoff cover the long tail. A single scoring
layer blends and reconciles them so the caller sees one coherent answer.

---

## Architecture

```
                                 ┌──────────────────────────┐
   Web widget  ─┐                │        ChatService        │
   Telegram    ─┼──▶  /api/chat  │  (routing + orchestration)│
   Admin UI    ─┘                └────────────┬─────────────┘
                                              │
            ┌─────────────────────────────────┼─────────────────────────────────┐
            ▼                                 ▼                                 ▼
   ┌─────────────────┐              ┌───────────────────┐             ┌──────────────────┐
   │  Scope / intent │              │  Structured facts │             │   Hybrid Retriever│
   │  classification │              │  (prebaked answer)│             │  semantic + BM25  │
   └────────┬────────┘              └─────────┬─────────┘             └─────────┬────────┘
            │ in-scope?                        │ direct hit?                     │ top-k chunks
            ▼                                  ▼                                 ▼
       reject / handoff                 return fact               ┌────────────────────────┐
                                                                  │  Prompt build + LLM     │
                                                                  │  grounded generation    │
                                                                  └───────────┬────────────┘
                                                                              │
                                                          ┌───────────────────┴──────────────┐
                                                          ▼                                   ▼
                                                 source-link selection            needs-human? → handoff
                                                          │
                                                          ▼
                                                    final answer

   Offline (build time):   crawler ──▶ chunker ──▶ batch embeddings ──▶  embeddings.npy + chunks.json
```

### Components

| Module | Responsibility |
|--------|----------------|
| `app/services/crawler.py` | Crawl the site, extract clean text, dedupe boilerplate, pull structured entities |
| `app/services/indexer.py` | Chunk documents + FAQ, embed in batches, persist / incrementally update the index |
| `app/services/retrieval.py` | Hybrid semantic + BM25 retrieval with domain ranking rules |
| `app/services/chat.py` | Scope gating, structured-fact answers, prompt building, generation, source linking, handoff |
| `app/services/language.py` | Deterministic Uzbek/Russian resolution |
| `app/services/memory.py` | Bounded per-session conversation memory |
| `app/services/handoff.py` / `operator_bridge.py` | Human handoff queue and operator replies |
| `app/services/analytics.py` / `monitoring.py` | Event logging, intent clustering, runtime counters |
| `app/api/routes.py` | FastAPI chat, streaming, and admin endpoints |
| `app/telegram_bot.py` | aiogram Telegram channel |

---

## Routing logic

For every inbound message `ChatService.ask()` runs a short, ordered pipeline
and stops at the first route that can answer:

1. **Language resolution** — forced value → explicit request phrase →
   `langdetect` → Cyrillic/Latin ratio fallback.
2. **Operator handoff** — if the user explicitly asks for a human *and* the
   conversation is in-scope, acknowledge and queue a handoff.
3. **Scope gate** — off-topic or other-country questions are declined; ambiguous
   cases are decided by retrieval evidence rather than keyword blocklists.
4. **Structured facts** — high-value intents (contacts, team, partners, agency
   lists, salary-by-visa, tariffs) are answered deterministically from parsed
   entities, with no model call.
5. **Grounded generation** — otherwise, retrieve context, build a constrained
   prompt, generate, post-process the wording, and attach the single most
   relevant source link.
6. **Confidence check** — a low blended score or a fallback phrase in the answer
   marks the turn `needs_human` and opens a handoff.

## Retrieval flow

```
query ─▶ history augmentation (for elliptical follow-ups)
      ─▶ embed query (cached)                    ── semantic route ──┐
      ─▶ tokenize + normalize + BM25              ── lexical route ──┤
                                                                     ▼
                        combined = 0.55·semantic + 0.45·BM25  + rule boosts
                                                                     │
                              domain ranking rules  ─────────────────┤
                              (authoritative page boosts, biography  │
                               demotion, explicit post-id pinning)   │
                                                                     ▼
                        dedupe by URL + filter by language ─▶ top-k chunks
```

Uzbek text is normalized for apostrophe variants (`ʻ ʼ ' ` → `'`) and light
suffix stripping so morphological variants match. BM25 uses standard
`k1 = 1.5`, `b = 0.75`. The blend weights and ranking boosts live in
`retrieval.py` and are easy to tune.

---

## Setup

Requires **Python 3.11+** and an OpenAI API key.

```bash
make install          # create .venv and install pinned dependencies
cp .env.example .env  # then fill in OPENAI_API_KEY (and Telegram vars if used)
```

### Build the index

The crawler + embedder produce `data/index/embeddings.npy` and
`data/index/chunks.json`:

```bash
make index
```

### Run

```bash
make run        # API + Telegram bot together
make run-api    # FastAPI only (uvicorn, port from APP_PORT)
make run-bot    # Telegram bot only
```

### Endpoints

| Path | Purpose |
|------|---------|
| `GET  /api/health` | Liveness + runtime counters |
| `GET  /api/health/ready` | Readiness (API key configured) |
| `POST /api/chat` | Grounded chat (JSON) |
| `POST /api/chat/stream` | Streaming chat (NDJSON tokens) |
| `POST /api/chat/reset` | Clear a session's memory |
| `/widget`, `/admin` | Static web widget and admin UI |
| `/api/admin/*` | FAQ CRUD, reindex, analytics, handoffs (token-guarded) |

### Develop

```bash
make test   # run the offline test suite (mocked LLM/embeddings, no network)
make lint   # run ruff
```

---

## Configuration

All settings are read from the environment / `.env` via `pydantic-settings`
(`app/core/config.py`). See `.env.example` for the full list. Key knobs:

| Variable | Default | Meaning |
|----------|---------|---------|
| `OPENAI_API_KEY` | — | Required for embeddings + generation |
| `OPENAI_CHAT_MODEL` | `gpt-4.1-mini` | Chat completion model |
| `OPENAI_EMBEDDING_MODEL` | `text-embedding-3-large` | Embedding model |
| `SITE_ROOT` | — | Site to crawl |
| `CRAWL_PATHS` | `/uz,/ru` | Seed paths |
| `RETRIEVAL_TOP_K` | `12` | Chunks retrieved per query |
| `RETRIEVAL_MAX_CONTEXT_CHARS` | `7000` | Context budget sent to the model |
| `MEMORY_MAX_TURNS` | `8` | Conversation turns kept per session |
| `ADMIN_TOKEN` | `change-me` | Shared secret for admin endpoints |
| `TELEGRAM_BOT_TOKEN` | — | Enables the Telegram channel |

---

## Extension points

- **New data route** — add a source that produces `ChunkRecord`s in
  `indexer.py`; the retriever treats all chunks uniformly.
- **New structured fact** — parse it in `crawler.py`, load it in
  `ChatService._load_structured_facts()`, and return it from
  `_prebaked_answer()` for its intent.
- **New language** — extend `Language` in `models/schemas.py` and the rules in
  `language.py`; the retriever already filters by language code.
- **Different models** — swap `OPENAI_CHAT_MODEL` / `OPENAI_EMBEDDING_MODEL`; the
  OpenAI client is the only integration point.
- **Tuning relevance** — adjust the semantic/BM25 blend weights and ranking
  boosts in `retrieval.py`.

---

## Limitations

- Retrieval and generation depend on the OpenAI API; there is no bundled
  local-model path.
- The embedding index is a single in-memory NumPy matrix loaded per process —
  excellent up to tens of thousands of chunks, but not a substitute for a
  dedicated vector database at very large scale.
- Session memory, analytics, and handoffs are file-backed and in-process, which
  suits a single-node deployment rather than a horizontally scaled cluster.
- Several ranking boosts and structured-fact parsers are tuned to the reference
  corpus and should be revisited for a different domain.

## Project layout

```
app/
  api/        FastAPI routes
  core/       config + JSON io
  models/     pydantic schemas
  services/   crawler, indexer, retrieval, chat, memory, handoff, analytics…
  static/     web widget + admin UI
scripts/      index build + QA harnesses
tests/        offline unit tests (no network)
data/         raw corpus + built index (generated)
```

## License

MIT.
