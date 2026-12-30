<div align="center">
  <img src="src/app/icon.svg" width="64" height="64" alt="Watchify logo">
  <h1>Watchify</h1>
  <p><strong>Cinema, tuned to you.</strong></p>
  <p>Your movies, shows, and taste — on your own server.</p>
  <p>
    <a href="https://github.com/mshojaei77/watchify/actions/workflows/ci.yml"><img src="https://img.shields.io/github/actions/workflow/status/mshojaei77/watchify/ci.yml?branch=main&label=CI" alt="CI status"></a>
    <a href="https://github.com/mshojaei77/watchify/blob/main/LICENSE"><img src="https://img.shields.io/github/license/mshojaei77/watchify" alt="Apache-2.0 license"></a>
    <a href="https://github.com/mshojaei77/watchify/stargazers"><img src="https://img.shields.io/github/stars/mshojaei77/watchify?style=social" alt="GitHub stars"></a>
  </p>
</div>

<p align="center">
  <img src="docs/assets/brand/watchify-social-preview.jpg" width="100%" alt="Watchify's charcoal and emerald cinema identity with a projector and film strip">
</p>

Watchify is a self-hosted movie, TV, and anime companion for tracking your personal cinema and discovering what to watch next. It combines your ratings and viewing decisions with local metadata and semantic retrieval to build an editable picture of your taste.

It is a discovery and tracking app, not a streaming service or video player. Watchify is independent and is not affiliated with Spotify, Netflix, IMDb, TMDB, or the other provider brands it can integrate with. Screenshots below use fictional demo titles and synthetic ratings, not a real user's library.

## See Watchify

<p align="center">
  <img src="docs/assets/screenshots/home.webp" width="32%" alt="Watchify home showing synthetic rating activity, creator affinity, and contextual mix controls">
  <img src="docs/assets/screenshots/library.webp" width="32%" alt="Watchify Library showing three fictional rated titles, generated artwork, filtering, and IMDb Sync">
  <img src="docs/assets/screenshots/statistics.webp" width="32%" alt="Watchify Statistics showing an overview and rating charts from synthetic demo ratings">
</p>

## What you can do

- **Your Cinema** — a personalized home pick, recommendation shelves, and Cinema Mixes.
- **Discover** — browse local titles, search by keywords or semantic similarity, and explore weekly discoveries, premieres, creators, and related-title radio.
- **Cinema DNA** — inspect and edit interests inferred from your ratings and explicit preferences.
- **Quick Add** — review candidates and rate, save, or dismiss titles.
- **Library and Watchlist** — keep rated and saved titles organized, create Smart Watchlists, and manage favorites.
- **IMDb import and sync** — preview partial or complete ratings exports before applying them. Complete imports are explicit and revision-checked; Watchify never edits your IMDb account.
- **Rewatch, Diary, Statistics, and Replay** — revisit eligible titles and review your own recorded activity.
- **Optional availability** — show streaming availability when an operator configures a Watchmode key and attribution.
- **Local MCP tools** — expose read-only catalog and recommendation context to an MCP client on the same host; no network listener or mutation tools. See [docs/MCP.md](docs/MCP.md).

TV tracking is series-level. Watchify does not offer active episode-by-episode progress tracking. Watched and Finished statuses require a personal rating; pausing is neutral and does not add negative taste evidence.

## How recommendations work

Watchify keeps the recommendation path local. It combines structured catalog retrieval, a locally provisioned MiniLM embedding model for semantic similarity, distinct personal rating and viewing signals, and explicit preferences. The model service is FastAPI; the app stores profiles, catalog data, interaction history, and pgvector embeddings in PostgreSQL.

Watchify does not train a large language model, use a hosted AI API, or claim that an offline benchmark proves production recommendation accuracy. The public evaluation report separates MovieLens experiments from the private, single-profile production path and explains its limitations.

```mermaid
flowchart LR
  P[Optional metadata providers] --> N[Server-side normalization]
  N --> D[(Local PostgreSQL catalog)]
  U[Ratings, views, and explicit preferences] --> E[(Append-only interaction ledger)]
  E --> T[Cinema DNA and eligible candidates]
  D --> T
  D --> V[(pgvector semantic index)]
  M[Local MiniLM model] --> V
  V --> R[Personalized discovery and recommendation snapshots]
  T --> R
  R --> W[Watchify Next.js app]
```

For the production paths, evaluation protocol, and known gaps, see [AI architecture](docs/AI_ARCHITECTURE.md) and [recommender evaluation](docs/RECOMMENDER_EVALUATION.md).

## Quick start

Requirements: Docker Engine with Docker Compose. The Compose stack builds locally; no registry image, cloud database, or paid service is required.

```sh
git clone https://github.com/mshojaei77/watchify.git
cd watchify
cp .env.example .env
```

PowerShell users can use `Copy-Item .env.example .env` for the last command.

In `.env`, set distinct random values for `POSTGRES_PASSWORD` and `RECOMMENDER_API_TOKEN`. Leave `REPRISE_OFFLINE_MODE=true` until you intentionally configure providers. The `REPRISE_*` names, the Compose project used by existing installations, and the `reprise-db` volume name are retained for data compatibility.

```sh
docker compose up -d --build --wait
docker compose ps
docker compose run --rm --no-deps migrate node deploy/create-profile.mjs alex
```

The profile command prints a generated password once; store it in a password manager. Then open [http://127.0.0.1:3000](http://127.0.0.1:3000) and sign in with the username and password it displayed.

The first install has an empty local catalog. Add titles through the Library IMDb ratings import, or import a local JSON catalog:

```sh
docker compose run --rm --no-deps -T migrate node deploy/import-catalog.mjs json - < titles.json
```

Optional TMDB enrichment requires an operator-provided `TMDB_API_KEY` and setting `REPRISE_OFFLINE_MODE=false`. The app and data remain local; external requests are made only when enabled.

### Optional semantic model

Basic tracking and local catalog use do not require downloaded model weights. To enable local semantic embeddings, install `uv` and Python 3.11–3.13, then from the repository root:

```sh
uv sync --project recommender --locked --group ml
HF_HUB_DISABLE_XET=1 HF_HUB_DISABLE_TELEMETRY=1 uv run --project recommender --locked --group ml python -m recommender.models.registry provision
docker compose run --rm --no-deps migrate node deploy/index-catalog.mjs
```

The pinned MiniLM weights are about 92 MB. The default inference device is CPU. The model license and revision are recorded in the [model card](docs/MODEL_CARD.md).

## Providers and attribution

TMDB is the primary metadata and artwork source when enabled. Its API is free for non-commercial use with the required attribution; commercial use needs a separate license. Watchify is not endorsed or certified by TMDB. Optional OMDb, Fanart.tv, TVmaze, Trakt, and Watchmode features follow provider-specific credentials, caching, attribution, and quota policies. The app's Settings → Integrations page shows their configured status and policies. MyAnimeList metadata is not persisted while its usage and retention terms remain unverified.

Read [self-hosting and costs](docs/SELF_HOSTING_AND_COST.md) before enabling a provider. Provider data, artwork, and user-uploaded images retain their own rights and terms; the software license below does not relicense them.

## Privacy and data ownership

Your profile, ratings, viewing history, preferences, watchlists, and collections are stored in the local PostgreSQL volume. Watchify does not send personal ratings or viewing history to metadata providers and does not include third-party analytics. If you enable a provider, its server receives the title lookups needed for that feature. Database dumps include sensitive account and session data; keep backups private. See the [backup and restore runbook](deploy/README.md#backup-and-restore).

## Technology

| Area | Technology |
|---|---|
| Web app | Next.js App Router, React, TypeScript |
| Data and vectors | PostgreSQL, pgvector, Drizzle ORM |
| Local recommendation service | FastAPI, Sentence Transformers, MiniLM |
| Development and deployment | Docker Compose, Vitest, pytest, uv |

## Contributing

Small, focused fixes and careful recommendation or provider improvements are welcome. Read [CONTRIBUTING.md](CONTRIBUTING.md), run the tests and lint checks, and use the issue templates for bugs or feature requests. Do not post personal rating exports, private screenshots, API credentials, database dumps, or session data in issues.

The [public roadmap](docs/ROADMAP.md) distinguishes available capabilities from work still in progress. For security reports, use [SECURITY.md](SECURITY.md).

## License and acknowledgments

Watchify software is licensed under [Apache-2.0](LICENSE). Third-party dependencies and media content have their own licenses. TMDB is a source of metadata and imagery when enabled; Watchify is not endorsed or certified by TMDB. See [data, artwork, and model attribution](docs/ATTRIBUTION.md) for provider and asset notes.

If Watchify helps you find something worth watching, consider starring the repository or contributing a focused improvement.
