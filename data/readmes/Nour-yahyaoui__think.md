<div dir="rtl">

**منصة تعلّم الخوارزميات بالعربية — دروس تفاعلية، شرح خطوة بخطوة، ومحاكاة حيّة لكل خوارزمية.**

</div>

# Algo Basics

An Arabic-first algorithm learning platform built in Rust: interactive
lessons with step-through visualizations, RTL-correct mixed Arabic/Latin
text, and a self-contained admin console for authoring course content.

[![CI](https://github.com/Nour-yahyaoui/think/actions/workflows/rust-check.yml/badge.svg)](https://github.com/Nour-yahyaoui/think/actions/workflows/rust-check.yml)
[![Release](https://github.com/Nour-yahyaoui/think/actions/workflows/release.yml/badge.svg)](https://github.com/Nour-yahyaoui/think/actions/workflows/release.yml)
[![License: PolyForm Noncommercial 1.0.0](https://img.shields.io/badge/License-PolyForm_NC_1.0.0-informational.svg)](LICENSE)

## Features

- **Interactive lessons** — every sorting lesson ships an animated square-grid
  visualization: color encodes the value, squares slide between slots with
  FLIP-style motion, state rings mark the exact compare/min/placed moments,
  with keyboard control, speed control, live counters, and skeleton loaders.
- **RTL done right** — Arabic prose with embedded Latin terms and code stays
  directionally correct using native `<bdi>` isolation plus
  [bidi-kit](https://www.npmjs.com/package/bidi-kit) (ui-storm) and
  [actix-icons](https://crates.io/crates/actix-icons).
- **Admin content console** (`/admin`) — gated by a high-entropy `ADMIN_KEY`:
  a 3-column editor (course & lesson metadata · unlimited HTML+CSS+JS code ·
  live Arabic preview), backed by a JSON CRUD API.
- **Real authentication** — demo login plus Google/GitHub OAuth; sessions are
  stored server-side in Postgres with SHA-256-hashed tokens.
- **Health probe** — public `GET /health` (`{"status":"ok","db":…}`) for
  UptimeRobot; a scheduled GitHub Actions workflow pings it every 10 minutes.
- **Self-seeding** — the *Sorting Algorithms* course (introduction, insertion,
  bubble, selection, shell) seeds itself on first boot into an empty database.
- **Zero frontend build step** — one Rust binary, hand-written CSS/JS with
  cache-busted asset URLs.

## The course

*خوارزميات الترتيب* — a free, five-lesson Arabic course covering
**Insertion Sort**, **Bubble Sort**, **Selection Sort**, and **Shell Sort**:
what each algorithm guarantees, its complexity in best/average/worst cases,
stability, and the code itself — each with an interactive visualization.

## Quick start

### Docker

```bash
# memory-only demo mode (sessions reset on restart)
docker compose up --build          # → http://localhost:3000

# with a local Postgres
docker compose --profile with-db up
# then in .env: DATABASE_URL=postgresql://algo:algo@postgres:5432/algo_basics

# or run the published image directly
docker run -p 3000:3000 ghcr.io/nour-yahyaoui/algo-basics:latest
```

Prebuilt images are attached to every [release](../../releases) as a
`docker save` archive and pushed to GHCR on tag builds.

### From source

```bash
git clone https://github.com/Nour-yahyaoui/think.git
cd think/algo-basics
cargo run --release                # → http://localhost:3000
```

No toolchain beyond a stable Rust; no `DATABASE_URL` required to try it.

### First boot

1. SQL migrations apply automatically (Postgres mode only).
2. If the `courses` table is empty, the sorting course seeds itself.
3. Open `/login` and use the demo button — or configure OAuth below.
4. Set `ADMIN_KEY` to unlock `/admin` (the content console).

## Configuration

| Variable | Required | Purpose |
|---|---|---|
| `DATABASE_URL` | for persistence | Postgres connection string (Neon recommended). Without it: memory-only demo mode. |
| `ADMIN_KEY` | for `/admin` | High-entropy secret (`openssl rand -hex 32`). Console fully disabled when unset. |
| `PUBLIC_BASE_URL` | recommended | Stable base for OAuth redirect URIs. |
| `GOOGLE_CLIENT_ID` / `GOOGLE_CLIENT_SECRET` | optional | Enable Google sign-in (both halves required). |
| `GITHUB_CLIENT_ID` / `GITHUB_CLIENT_SECRET` | optional | Enable GitHub sign-in (both halves required). |
| `SESSION_TTL_DAYS` | optional | Session lifetime in days (default `7`). |
| `HOST` / `PORT` | optional | Bind address (default `0.0.0.0:3000`). |
| `STATIC_DIR` / `MIGRATIONS_DIR` | containers | Override the baked-in asset paths (already set in the Dockerfile). |

See [`docs/DEPLOY.md`](algo-basics/docs/DEPLOY.md) for the full deployment
walkthrough (Render + NeonDB), and [`.env.example`](.env.example) for a
copyable template.

## Project layout

```
.
├── algo-basics/
│   ├── src/            axum app: auth, admin console, /learn views, seeding
│   ├── migrations/     SQL migrations (auto-applied at boot)
│   ├── seed/           seed lesson content (include_str!'d at compile time)
│   ├── static/         css/js assets — no build step
│   └── docs/           DEPLOY.md and architecture notes
├── Dockerfile          multi-stage: rust:1-slim build → bookworm-slim runtime
├── docker-compose.yml  app (+ optional local Postgres profile)
└── .github/workflows/  rust-check (PRs) · release (tags → GHCR + asset)
```

## Authoring lessons

Lessons are single content documents (HTML + CSS + JS in one field) rendered
into `/learn/{course}/{lesson}`. The contract:

- Build on the classes in `static/css/content.css`: `.lesson-body`, `.term`
  (isolated Latin chips), `.callout`, and the `.viz`/`.bars`/`.bar` widget
  family for visualizations.
- Wrap every Latin term or code fragment in RTL prose with
  `<bdi class="term">…</bdi>`.
- The admin preview renders with the exact same stylesheet and bidi-kit as
  production — what you see while editing is what ships.
- Scripts embedded in lessons run in the page; keep them dependency-free.

## Security notes

- This is a **pre-release**: all course content and editing are admin-gated;
  `/admin` returns 404 unless `ADMIN_KEY` is configured.
- Lesson HTML is treated as trusted authoring — only `ADMIN_KEY` holders can
  write it. Admin logins are throttled (10 failures / 5 min per IP) and key
  rotation invalidates all admin sessions instantly.
- Session cookies are `HttpOnly`; tokens are stored hashed.

## Contributing

Contributions welcome — see [`CONTRIBUTING.md`](CONTRIBUTING.md) for the
development setup, the lesson-content bidi rules, and the release process.
Please note that contributions fall under the same noncommercial license.

## License

Licensed under the [PolyForm Noncommercial License 1.0.0](LICENSE)
© Nour Yahyaoui.

**Free** for personal study, education, research, and any noncommercial use —
including schools, universities, and charities. **Commercial use requires
the author's written permission.** If you want to use it commercially, open a
discussion or reach out.
