<p align="center">
  <img src="site/assets/logo/logo-tile.svg" alt="Tavilyd" width="96" height="96">
</p>

<h1 align="center">tavilyd</h1>

<p align="center"><strong>Self-hosted, Tavily-compatible search, extract, crawl and research for AI agents.</strong><br>
Google-class discovery through your own SearXNG, a GPU reranker you control, and an API that drops straight into
the Tavily SDK.</p>

<p align="center">
  <a href="https://github.com/codewith-aditya/tavilyd/actions/workflows/ci.yml"><img alt="CI" src="https://github.com/codewith-aditya/tavilyd/actions/workflows/ci.yml/badge.svg?branch=release/v1"></a>
  <a href="https://github.com/codewith-aditya/tavilyd/releases"><img alt="release" src="https://img.shields.io/github/v/release/codewith-aditya/tavilyd?sort=semver&color=22c55e"></a>
  <a href="go.mod"><img alt="go" src="https://img.shields.io/github/go-mod/go-version/codewith-aditya/tavilyd?color=00ADD8"></a>
  <a href="LICENSE"><img alt="license" src="https://img.shields.io/github/license/codewith-aditya/tavilyd?color=22c55e"></a>
  <a href="https://github.com/codewith-aditya/tavilyd/pkgs/container/tavilyd"><img alt="ghcr" src="https://img.shields.io/badge/ghcr.io-tavilyd%20%C2%B7%20proxyrelay%20%C2%B7%20mcp-2496ED?logo=docker&logoColor=white"></a>
</p>

<p align="center">
  <img alt="go files" src="https://img.shields.io/badge/go_files-86-informational">
  <img alt="tests" src="https://img.shields.io/badge/test_functions-454-informational">
  <img alt="endpoints" src="https://img.shields.io/badge/routes-19-informational">
  <img alt="env" src="https://img.shields.io/badge/env_vars-150-informational">
  <img alt="tavily" src="https://img.shields.io/badge/API-Tavily_compatible-22c55e">
  <img alt="mcp" src="https://img.shields.io/badge/MCP-stdio_%2B_HTTP-6E56CF">
  <a href="https://codewith-aditya.github.io/tavilyd/"><img alt="site" src="https://img.shields.io/badge/site-live-22c55e"></a>
</p>

<p align="center">
  <a href="#quick-start">Quick start</a> ·
  <a href="#what-you-get">Features</a> ·
  <a href="#endpoints">Endpoints</a> ·
  <a href="#performance">Performance</a> ·
  <a href="#architecture">Architecture</a> ·
  <a href="#documentation">Docs</a> ·
  <a href="#author">Author</a>
</p>

---

## Why this exists

Agent frameworks in 2026 assume a search API that is metered, third-party, and priced per call. That is fine for a
demo and a problem for anything that has to keep working: the vendor rate-limits you, the index changes under you,
and every retrieval is a line item. `tavilyd` is the same contract, run by you:

- **Same wire format.** `POST /search`, `/extract`, `/map`, `/crawl`, `/research` plus an Exa-compatible facade — the
  official Tavily SDKs and `tavily-python`/`tavily-js` work by changing the base URL.
- **Your index, your engines.** Discovery goes through self-hosted SearXNG; extraction is your Chromium and your
  fetch pool; ranking is a reranker on your GPU.
- **No per-call meter.** `CREDIT_LIMIT` is a number you choose, not an invoice you receive.

---

## What you get

<table>
<tr><td width="34%"><strong>Search that ranks</strong></td><td>Basic/advanced/fast/ultra-fast depths, chunk budget per
result, cross-encoder reranking with a BM25 fallback when the GPU is unhappy, floor + lazy backfill so results are
never padded with junk. Every response says which engine ranked it (<code>X-Rerank-Engine</code>,
<code>X-Rerank-Degraded</code>, <code>X-Rerank-Reason</code>), and an admin-only <code>debug_ranking</code> returns the
GPU and BM25 top-3 for the same candidates so the fallback is measurable, not just logged.</td></tr>
<tr><td><strong>Extraction that survives</strong></td><td>Two-tier fetch (HTTP → headless Chromium), readability
cleanup, markdown/text output, <code>format=json</code> with a caller-supplied JSON Schema, 24 h page cache, SSRF guard
with a pinned-IP dialer and per-redirect re-validation.</td></tr>
<tr><td><strong>PDF extraction</strong></td><td><code>/extract</code> and <code>/crawl</code> read PDFs instead of
running readability on the binary: per-page text with <code>## Page N</code> separators, the title from
<code>/Info</code> or the first line, <code>PDF_MAX_PAGES</code>/<code>PDF_MAX_BYTES</code> caps, and a scanned PDF
reported as "no extractable text" rather than an empty success.</td></tr>
<tr><td><strong>Snapshots you can cite</strong></td><td>Every captured search gets a stable
<code>snapshot_uid</code> (<code>X-Snapshot-UID</code>), so an external audit trail can name the exact bytes it
replayed. <code>GET /snapshots/{uid}</code> returns the metadata (query, capture time, expiry, params hash) scoped
to the key that captured it; date-only replay stays backward compatible.</td></tr>
<tr><td><strong>Egress you control</strong></td><td>Optional proxy engine: a rotating gateway or a proxy list file, three routing policies
(<code>direct_first</code>, <code>proxy_first</code>, <code>always</code>), per-host rules, per-host failure memory, and a
CONNECT relay (<code>cmd/proxyrelay</code>) for the Chromium tier. An unhealthy pool degrades to direct instead of failing a request.</td></tr>
<tr><td><strong>Map &amp; crawl</strong></td><td>Concurrent BFS, conservative robots.txt merge, sitemap + sitemap-index
seeding, LLM URL scoring with a keyword fallback, per-caller concurrency cap.</td></tr>
<tr><td><strong>Research agent</strong></td><td>Plan → search → read → reflect → write with SSE streaming, Redis-backed
results, a durable per-replica job queue and crash recovery (a sibling replica adopts a dead one's work).</td></tr>
<tr><td><strong>Billing surface</strong></td><td>Per-key usage counters, `?period=month|YYYY-MM`, CSV invoice export with
a range and a total row, monthly quota, `402` before work is done.</td></tr>
<tr><td><strong>Keys as data</strong></td><td>`POST/GET/DELETE /keys`, plaintext once, fingerprint ids, per-key
`rate_limit_rps`/`rate_limit_burst`, revocation that propagates in `KEY_CACHE_TTL`, and a choice of Redis or
<strong>Postgres</strong> as the system of record.</td></tr>
<tr><td><strong>Guardrails</strong></td><td>Outbound PII blocking (email, phone, card, SSN, IBAN) before a query reaches an engine, and
prompt-injection scanning of fetched pages with an <code>injection</code> report on results or a block, under <code>PII_BLOCK</code>,
<code>INJECTION_SCAN</code> and <code>INJECTION_BLOCK</code>.</td></tr>
<tr><td><strong>Operations</strong></td><td>`/health` with core vs optional dependencies, Prometheus metrics, OTLP
tracing, pprof on an internal port, graceful SIGTERM drain, multi-replica behind nginx (`--scale api=3`).</td></tr>
<tr><td><strong>MCP server</strong></td><td>`cmd/mcp`: stdio and `-http :8090`, exposing search/extract/map/crawl/research
as MCP tools for Claude Desktop, Cursor and friends.</td></tr>
<tr><td><strong>Chat gateway</strong></td><td><code>cmd/chatproxy</code>: an OpenAI-compatible
<code>/v1/chat/completions</code> for any model server, injecting <code>search</code>, <code>news</code> and
<code>crawl</code> tools answered by tavilyd. Streams text while the tool loop keeps going, preserves the
client's own tools, and ships as its own binary, image and compose profile so the API stays lean.</td></tr>
</table>

---

## Quick start

```bash
git clone https://github.com/codewith-aditya/tavilyd
cd tavilyd
cp .env.example .env
# two required secrets
sed -i "s|^SEARXNG_SECRET=.*|SEARXNG_SECRET=$(openssl rand -hex 32)|" .env
sed -i "s|^API_KEY=.*|API_KEY=$(openssl rand -hex 24)|" .env

docker compose up -d --build        # api + searxng + reranker + browser + redis
curl -s localhost:8080/health | jq
```

```bash
KEY=$(grep '^API_KEY=' .env | cut -d= -f2)
curl -s localhost:8080/search \
  -H 'Content-Type: application/json' -H "Authorization: Bearer $KEY" \
  -d '{"query":"go context cancellation","max_results":3}' | jq '.results[].url'
```

Scale it, add a second replica, and put a load balancer in front — the shares are already in Redis:

```bash
docker compose up -d --scale api=3          # three replicas behind the `edge` nginx
```

The official SDKs work unchanged — only the base URL moves:

```python
from tavily import TavilyClient
client = TavilyClient(api_key="tvly-...", api_base_url="http://localhost:8080")
client.search("kubernetes readiness probe", max_results=5)
```

---

## Minimal setup (BM25 only)

Two containers, no GPU and no Redis: `api` + `searxng`. This is the smallest stack
that serves `POST /search`, ranked lexically with BM25. Use it to try the API on a
laptop or a small VM; the [Quick start](#quick-start) above is the full stack with
cross-encoder reranking, Redis, key management, the browser tier and research.

```bash
docker compose -f docker-compose.minimal.yml up -d
curl -s localhost:8080/livez
curl -s localhost:8080/search \
  -H 'Content-Type: application/json' \
  -d '{"query":"go context cancellation","max_results":3}' | jq '.results[].url'
```

Both stacks publish `8080`, so stop the full stack before starting this one (or
set `PUBLISH_PORT`). Compose reads only `API_KEY`, `SEARXNG_SECRET`,
`PUBLISH_PORT` and `TAVILYD_VERSION` from the shell or a local `.env`; every other
setting is fixed by the file, so a full-stack `.env` cannot pull the stripped
services back in.

The API is unauthenticated until you set `API_KEY`. Set it in the environment to
require a bearer token (compose interpolates it; a local `.env` works too):

```bash
API_KEY=$(openssl rand -hex 24) docker compose -f docker-compose.minimal.yml up -d
curl -s localhost:8080/search \
  -H 'Content-Type: application/json' -H "Authorization: Bearer $API_KEY" \
  -d '{"query":"go context cancellation","max_results":3}' | jq '.results[].url'
```

What this profile deliberately does not do:

- **BM25 only, no reranker** — `RERANK_PROVIDER=none` builds no TEI client, so ranking
  is lexical (no `bge-reranker-v2-m3` cross-encoder). Expect lower precision on
  semantically worded queries. `/health` reports `reranker` as degraded because the
  component is absent, not because a request failed.
- **No key management or revocation** — `ADMIN_KEY` is empty, so `/keys` is not
  mounted. `API_KEY` is a static shared secret; rotating it means restarting the
  container. Without `API_KEY` the published port is open to anyone who can reach it.
- **No cache or usage store** — no Redis, so caching is the per-process LRU only and
  nothing is shared between restarts. `GET /usage`, credit counters, `/feedback`
  storage and the durable research queue have no backing store and answer `503`.
  `REDIS_URL` stays syntactically valid because the server still parses it, but
  nothing answers; `/health` therefore reports `redis` as `down`. `/livez` is the
  liveness probe (and the compose healthcheck) and stays `200`.
- **No research or answers** — `RESEARCH_ENABLED=false` and no LLM, so `/research`
  answers `503` and `include_answer` returns `X-Answer-Status: unavailable`.
- **No browser, screenshots or semantic layer** — `BROWSER_URL=off` disables the
  extraction browser tier, `BROWSE_ENABLED=off` disables research browsing and
  `SCREENSHOT_ENABLED=off` disables `/screenshot`; pages that need JavaScript are
  fetched as plain HTTP. `SEMANTIC_ENABLED=off` makes `/exa/findSimilar` answer
  `503` and leaves Exa `neural` search lexical. `/health` marks `browser` degraded
  because no Chromium is part of this profile.
- **No proxy layer** — `PROXY_MODE=off`: direct egress only, and no second, proxied
  SearXNG instance.
- **Single replica** — the rate limiter is per process (`RATE_LIMIT_BACKEND=local`)
  and the cache is in memory, so do not `--scale api` on this file. Those features
  are why the full stack has Redis; see [docs/SCALING.md](docs/SCALING.md).

For anything beyond a local evaluation, use `docker compose up -d` with the full
stack. `docker-compose.minimal.yml` is a supported profile, not a second product:
the same image, the same API, the same `searxng/` configuration. The full guide,
including auth, limits, health semantics and the 502/JSON troubleshooting step, is
[docs/minimal.md](docs/minimal.md).

---

## Upgrading

A clone is a snapshot; it does not update itself. From the repository root:

```bash
scripts/upgrade.sh --check     # preflight only
scripts/upgrade.sh --yes       # backup, pull, build, up, health check
```

The script backs up `.env`, Compose files, Redis and the local index/vector
files, refuses a dirty worktree unless `--allow-dirty`, and prints the previous
commit for rollback. The manual steps, binary installs, Windows notes and
compatibility details are in [docs/UPGRADING.md](docs/UPGRADING.md).

## Endpoints

| Route | What it does |
|---|---|
| `POST /search` | Tavily schema: depth, chunks, answer, raw content, images, dates, domains, exact match; `stream: true` streams progress, `search_depth: snapshot` replays a captured date, `index_only: true` answers from the local corpus, `debug_ranking: true` (admin credential) adds a GPU-vs-BM25 top-3 comparison |
| `POST /news` | `POST /search` with the news intent forced: the provider query carries `categories=news`, `include_published_date` is always on, `days` becomes a `time_range`; same body, cache, accounting and `SearchResponse` as `/search` |
| `GET /snapshots/{uid}` | provenance of one captured search (`snapshot_id`, `query`, `captured_at`, `expires_at`, `cache_key`, `params_hash`); metadata only, scoped to the key that captured it |
| `POST /extract` | URLs → markdown/text, per-URL status, optional query reranking; `format=json` returns a schema-shaped object per URL; `extract_depth: snapshot` reads only cached pages |
| `POST /screenshot` | One URL → PNG, viewport or full page, 320–1920 wide, cached per `url`+`full_page`+`width`; needs `BROWSER_URL` ([docs/screenshot.md](docs/screenshot.md)) |
| `POST /map` | URL discovery: robots, sitemaps, BFS, optional LLM instructions |
| `POST /crawl` | Bounded BFS with extraction |
| `POST /research` + `GET /research/{id}` | Agent loop, SSE stream or polling; `browse: true` adds up to three bounded browser sessions (see the `BROWSE_*` caps) |
| `POST /index`, `GET /index/stats`, `DELETE /index` | Opt-in local mini-index (`INDEX_ENABLED`, `ADMIN_KEY` to write): seed pages, read the corpus counters, forget one; see [docs/index.md](docs/index.md) |
| `POST /exa/search`, `/exa/contents`, `/exa/findSimilar` | Exa-compatible facade: `type: neural/auto/deep` blends a real embedding score, `findSimilar` searches the local semantic index (memory or a persisted file) |
| `GET /usage` | Per-key counters, `?period=`, `?format=csv&from=&to=` |
| `POST /keys`, `GET /keys`, `DELETE /keys/{id}` | Managed keys (`ADMIN_KEY`, opt-in) |
| `POST /feedback` | Retrieval feedback, stored for later ranking work |
| `GET /health`, `/livez`, `/readyz` | Dependency model, liveness, readiness |
| `GET /metrics` | Prometheus, internal listener only |

Unknown request fields are ignored, never rejected: a client upgrading its SDK should not start getting `400`s from a
server that predates the field.

---

## Performance

Measured on the reference box (4×-core Xeon, P4000 for reranking, proxied SearXNG), cold cache:

| depth | p50 | notes |
|---|---|---|
| `ultra-fast` | **1.17–1.28 s** warm, 3.77 s cold | snippets only, no tier-2 fetch |
| `fast` | **~2.1 s** | skips the browser tier |
| `basic` | **~2.8 s** | discovery is the floor |
| `advanced` | ~4–6 s | more candidates, more reranking |
| cache hit | **&lt;1 ms** | in-process LRU + Redis |

Full numbers, judged evals and engine/proxy breakdowns: [BENCHMARKS.md](BENCHMARKS.md). The engine, proxy and reranker
choices behind them: [ARCHITECTURE.md](ARCHITECTURE.md).

---

## Architecture

<p align="center">
  <img src="docs/assets/architecture.svg" alt="tavilyd architecture: client → nginx edge → N api replicas → SearXNG, reranker, Chromium, Redis, Postgres" width="100%">
</p>

The request path is deliberately short: the edge terminates TLS and shares nothing, a replica does the search or the
crawl and keeps no durable state, and everything that has to be agreed on between replicas lives in Redis (or in
Postgres for identity).

- **Shared in Redis**: rate-limit buckets, search cache, usage counters, idempotency records, research jobs and the
  research queue. `KEY_STORE=postgres` moves key records to Postgres so a `FLUSHALL` cannot delete identity.
- **Per replica on purpose**: the search LRU, the per-caller crawl counter, the research backlog it owns. Each is a
  documented trade-off, not an oversight — [docs/SCALING.md](docs/SCALING.md) explains why and what failover looks
  like.
- **Two lifetimes, one process**: `SIGTERM` stops background components but not in-flight requests; those get the
  drain window, and a second signal aborts them.

Open the diagram on its own: [docs/assets/architecture.svg](docs/assets/architecture.svg).

---

## Repository layout

```
cmd/            server (API) · mcp (stdio + HTTP adapter) · proxyrelay (egress relay) · chatproxy (chat gateway)
internal/       api · search · extract · rerank · research · cache · security · usage · proxy · llm
deploy/nginx/   the edge load balancer config used by compose
site/           static landing, docs, status and MCP pages (GitHub Pages)
docs/           architecture deep dives, STATE (every env var), SCALING, mcp
bench/          latency + judged-eval harnesses used for BENCHMARKS.md
scripts/        release and end-to-end verification scripts
```

---

## Compatibility notes (Tavily parity + Exa facade)

Fields are classified as fully supported, approximated, or accepted-and-ignored. Unknown fields are always ignored,
never rejected.

| Field / endpoint | Status | Notes |
|---|---|---|
| `search_depth` basic/advanced/fast/ultra-fast | supported | ultra-fast uses snippets only; fast skips tier 2 |
| `max_results` 1–20 (default 10) | supported | `0` is a `400` (it used to return an empty list and poison the cache entry) |
| `chunks_per_source` 1–3 | supported | 500/800-char chunk budgets, ` [...] ` joiner |
| `include_answer` | supported | LLM answer grounded in the returned sources, generated once per cached query so a cache hit does not re-bill; `answer:null` + `X-Answer-Status` on timeout |
| `include_raw_content` markdown/text | supported | text uses extracted plain text |
| `include_images` / `include_image_descriptions` | supported / approximated | per-result `<img>` URLs; descriptions from image title or alt text |
| `include_favicon`, `include_published_date` | approximated / supported | favicon derived from host; published date from metadata + JSON-LD |
| `topic` finance, `country`, `language` | approximated | mapped to SearXNG engines/language; no page-level detection |
| `time_range`, `start_date`, `end_date`, `filter_by_published_date` | supported / accepted | filtering applied where the date is parseable |
| `include_domains`, `exclude_domains`, `include_domains_mode` | supported | `prefer` boosts score by 0.05 |
| `exact_match`, `safe_search`, `auto_parameters` | supported / approximated | auto parameters echoed in the response |
| `include_usage` / `GET /usage` | approximated | Tavily credit emulation (search 1/2, extract per 5 URLs, map/crawl per 10 pages) |
| `/extract` `format=json`, `json_schema`, `extract_prompt` | extension | every schema property present (`null` when unknown), `X-Extract-Mode: llm\|deterministic`; 32 properties / 8 KB / one nesting level max |
| `Idempotency-Key` header | extension | replays the stored response for `IDEMPOTENCY_TTL`: no duplicate job, no double charge |
| `session_id` / `X-Session-Id` header | extension | client-chosen opaque id echoed as `session_id` + `X-Session-Id` on `/search`, `/news`, `/crawl`, `/map`, `/research` and stored on the research job; groups a caller's own traffic. Not in the cache key, never sent to SearXNG, no effect on order or credits. `X-Session-Id` is the header Tavily documents for `/feedback`, so the same value can attach feedback to a whole session |
| `POST /news` | extension | the `/search` pipeline with `topic: news` forced; it is mounted beside `/search`, not beside a copy of it |
| `/map`, `/crawl` | supported / approximated | robots merge, sitemap seeding, LLM URL scoring with keyword fallback |
| `/research` create + GET, `files`, `output_length` | approximated | create defaults to **200** because the official SDK only accepts 200 (`RESEARCH_CREATE_STATUS=201` opts into the spec value) |
| MCP server, contract tests | supported | `cmd/mcp` tools; kin-openapi validates the documented endpoints |

---

## Documentation

| | |
|---|---|
| [Architecture](ARCHITECTURE.md) | services, request lifecycle, concurrency, security, trade-offs |
| [Benchmarks](BENCHMARKS.md) | measured latency, judged evals, engine/proxy/GPU numbers |
| [Docs index](DOCS.md) | API quick reference, auth, SDK base-URL examples, Exa facade, health model |
| [Deployment state](docs/STATE.md) | every env var and default, production config, known traps |
| [Scaling](docs/SCALING.md) | more than one replica: what is shared, what is not, load balancer, failover |
| [MCP server](docs/mcp.md) · [MCP architecture](docs/mcp-architecture.md) | stdio + HTTP tools, client setup, JSON-RPC lifecycle; large crawls require a signed human-approval token |
| [Chat proxy](docs/chat-proxy.md) | OpenAI-compatible chat endpoint with `search`/`news`/`crawl` tools, streaming, gateway auth, limits, compose profile |
| [Minimal setup](docs/minimal.md) | two-container BM25-only profile: quick start, auth, limits, 502 troubleshooting |
| [Upgrading](docs/UPGRADING.md) | safe upgrade for git/Compose installs, backups, tags, rollback and binary installs |
| [Search architecture](docs/search-architecture.md) | discovery, extraction, reranking, floors, budgets |
| [Semantic layer](docs/semantic-layer.md) | Exa embeddings, hybrid ranking, `findSimilar`, and where the index lives (memory or a file that survives restarts) |
| [Local index](docs/index.md) | opt-in BM25 corpus behind `index_only`, seeding, caps, persistence |
| [Screenshots](docs/screenshot.md) | `POST /screenshot`: render modes, caching, error mapping, SSRF rules |
| [GPU architecture](docs/tavilyd-gpu-architecture.md) · [CPU](docs/tavilyd-cpu-architecture.md) | reranker sidecar, CDI, FP16, VRAM; CPU-only override |
| [Roadmap](ROADMAP.md) | from "runs in production" to "operable by a team" |
| [Security](SECURITY.md) · [Contributing](CONTRIBUTING.md) · [Releasing](RELEASING.md) | disclosure, dev setup, release pipeline |
| [Website](site/) | static site source, published at <https://codewith-aditya.github.io/tavilyd/> |

**Status:** contract tests and the Tavily SDK walkthrough are green; cold `basic` p50 is ~2.8 s, warm cache hits are
under a millisecond. The gap to the original latency targets is discovery, and it is tracked in
[BENCHMARKS.md](BENCHMARKS.md) rather than glossed over.

---

## Author

<table>
<tr>
<td width="72" valign="top"><img src="site/assets/logo/logo-tile.svg" width="56" height="56" alt="Tantra AI Labs"></td>
<td>
<strong>Aditya Wakharkar</strong> — built and runs this in production.<br><br>
<a href="https://www.linkedin.com/in/aditya-wakharkar-29ab10321/"><img alt="LinkedIn" src="https://img.shields.io/badge/LinkedIn-Aditya%20Wakharkar-0A66C2?logo=linkedin&logoColor=white"></a>
<a href="https://github.com/codewith-aditya"><img alt="GitHub" src="https://img.shields.io/badge/GitHub-codewith--aditya-181717?logo=github&logoColor=white"></a>
</td>
</tr>
</table>

<p align="center"><sub><strong>crafted by Tantra AI Labs</strong></sub></p>

---

## License

MIT — see [LICENSE](LICENSE). The logo mark is Lucide's `orbit` icon, redistributed under
[ISC](site/assets/logo/LICENSE-lucide.txt); the Tavily and Exa names belong to their owners, and this project is not
affiliated with either.
