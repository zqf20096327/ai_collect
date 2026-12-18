# TasteKit

**A self-hosted personalization engine you plug into any backend over HTTP.**
It answers four questions every time a user opens your app:

1. **What does this user like?** — long-term + short-term interest model that drifts with time
2. **What can we show?** — multi-source candidate generation (vector search, co-visits, popularity, context, exploration)
3. **What are they likely to engage with — *right now*?** — context-aware, learned ranking (LightGBM LambdaRank)
4. **How do we order it without repetition or boredom?** — DPP diversification, category caps, anti-repeat memory, exploration slots

Born from an engine running behind a real online store; generalised so the *domain* is a YAML file (`ecommerce`, `content`, `education` included). Arabic and English are first-class.

[العربية](README.ar.md) · [Architecture](docs/en/architecture.md) · [Integration](docs/en/integration.md) · [Customization](docs/en/customization.md) · [ML design](docs/en/ml-design.md)

```mermaid
flowchart LR
  App[Your backend<br/>any language] -- POST /v1/events --> API
  App -- POST /v1/recommend --> API
  subgraph TasteKit
    API[FastAPI] --> CTX[1 Context Collector<br/>+ 2 Context Intelligence]
    API --> UM[3 User State / Interest Model]
    CTX & UM --> CG[Candidate generation<br/>ANN · co-visit · popular · context · explore]
    CG --> RK[4 Ranking Model<br/>LightGBM / heuristic]
    RK --> RR[Re-rank: DPP · caps · anti-repeat · explore]
    RR --> LOG[(impressions + features)]
    FB[5 Feedback loop<br/>trainer worker] -- gated shadow → promote --> RK
    LOG --> FB
  end
  API --- PG[(Postgres + pgvector)]
  API --- RD[(Redis)]
  EMB[Embedding worker] --- PG
```

![TasteKit learning loop: products, interactions, interests, then new recommendations](docs/images/learning-loop.gif)

## Run it (2 minutes)

```bash
cp .env.example .env
sed -i "s/^POSTGRES_PASSWORD=.*/POSTGRES_PASSWORD=$(openssl rand -hex 24)/; s/^ADMIN_API_KEY=.*/ADMIN_API_KEY=$(openssl rand -hex 32)/" .env
set -a; . ./.env; set +a
make demo-lite          # hash embeddings; no model-weight download (the ML image still builds)
./scripts/quickstart.sh # create a tenant, add items, recommend, send feedback
make demo               # 10 blocks × 3 seeds; HTML dashboard + CSV summaries in reports/
```
The admin key must be a unique random value of at least 32 characters. `make up` uses the real multilingual model (Qwen3-Embedding-0.6B, ~1.2 GB first model-weight download). Swagger UI: `http://localhost:8001/docs` (the development override exposes the raw API on loopback; Nginx is at `http://localhost:8000`). See [Security](SECURITY.md) before deploying beyond a local machine; the bundled Nginx is HTTP-only.

`make demo` runs isolated synthetic tenants with seeds `7,17,27` (250 sessions per block and seed). It writes `demo_report.html`, per-seed CSVs, aggregate mean/sample-SD/95% Student-t intervals, and served-ranker comparisons under `reports/`. To add seeds, run `docker compose --profile demo run --rm simulator python -m demo.simulator --url http://nginx --out /reports --seeds 7,17,27,37,47`. Each run leaves its isolated demo tenants in the local database until that database is reset. **These are synthetic pipeline checks, not production performance evidence.** See the [architecture diagram](docs/en/architecture.md#diagram) and the methodology section in the generated report.

## Integrate (any language)

```bash
# 1) tell it what you sell (idempotent; embeddings are computed asynchronously)
curl -X POST $URL/v1/items -H "X-API-Key: $KEY" -H 'Content-Type: application/json' \
  -d '{"items":[{"item_id":"p1","title":"قهوة عربية بالهيل","category":"coffee","price":18}]}'

# 2) ask what to show — returns ranked items, reasons, and a request_id
curl -X POST $URL/v1/recommend -H "X-API-Key: $KEY" -H 'Content-Type: application/json' \
  -d '{"user_id":"u42","k":10,"context":{"timezone":"Asia/Riyadh","country":"SA"}}'

# 3) report what happened (this is the learning signal) — echo the request_id back
curl -X POST $URL/v1/events -H "X-API-Key: $KEY" -H 'Content-Type: application/json' \
  -d '{"events":[{"user_id":"u42","item_id":"p1","type":"click","request_id":"<from step 2>"}]}'
```
Already have a search? Pass `candidate_ids` and use TasteKit purely as a personalised re-ranker. Tiny SDKs: [`sdk/python`](sdk/python/tastekit_client.py), [`sdk/js`](sdk/js/tastekit.mjs).

## What makes it different

| | |
|---|---|
| **Context that means something** | `morning`, `weekend` (Fri–Sat in SA/YE/EG…), public holidays, **Ramadan/Eid**, traffic spikes, and *your own rules* (`exam_period`, `payday_window`) in YAML. The engine learns which categories over-perform in each context. |
| **Honest learning loop** | Every impression stores the exact features served. Models train with position-bias correction, must beat the live ranker offline, then run in **shadow**, and are promoted only when a bootstrap lower bound says they are reliably better. One call rolls back. |
| **Explainable** | Every item returns `reasons` (`matches_recent_activity`, `popular_in_current_context`, `discovery`…). `GET /v1/users/{id}/profile` shows what the engine believes. |
| **Operationally boring** | Postgres + Redis only. Job queue on Postgres. Redis is optional at runtime (degrades, never fails). Multi-tenant, API keys, idempotent events, GDPR erase, Prometheus metrics. |
| **Domain-agnostic** | Swap the adapter pack; no code changes. Bring your own vectors if you prefer. |

## Layout

```
app/domain/    pure logic, no I/O: context, interest model, features, ranking, rerank, evaluation, training
app/modules/   Postgres/Redis-bound services: catalog, events, profile, candidates, recommend, feedback
app/api/       thin FastAPI routers          workers/   embedding + trainer processes
adapters/      domain packs (YAML)           demo/      synthetic learning-loop evaluation
migrations/    plain SQL                     labs/      offline experiment bench
```

## Status

v0.1. The pure core (`app/domain`) is covered by unit tests that need no database (`make test`). The service layer is written for Postgres 17 + pgvector ≥ 0.7 (iterative scans need ≥ 0.8; it degrades gracefully without). `make demo` exercises the learning loop in a synthetic environment; its seed-level intervals describe only variation within that simulator and must not be presented as production lift. Run it locally if you want to publish your own measured results; this repository deliberately ships no claimed performance numbers.

Limitations, stated plainly: impressions are *served* slates (send `view` events if your UI scrolls past items); the offline gate and shadow replay only re-order items that were actually exposed, so consider canarying (`ranking.canary_ratio`) before trusting a promotion on high-stakes surfaces; events update profiles synchronously (move to a queue past a few thousand events/s).

License: MIT.
