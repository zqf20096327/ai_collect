<div align="center">

<img src="./frontend/public/brand-logo.svg" width="84" height="84" alt="Creator Studio Logo" />

# Creator Studio

**Self-Hosted AI E-Commerce Visual Studio & Multi-SKU Batch Production Platform**

[![Release](https://img.shields.io/badge/release-v1.0.0-0A84FF?style=flat-square)](https://github.com/muchen0240123/creator-studio/releases)
[![License: MIT](https://img.shields.io/badge/license-MIT-22C55E?style=flat-square)](./LICENSE)
[![FastAPI](https://img.shields.io/badge/FastAPI-Python%203.12+-009688?style=flat-square&logo=fastapi&logoColor=white)](./backend)
[![Next.js](https://img.shields.io/badge/Next.js-15%20%7C%20React%2019-111111?style=flat-square&logo=next.js&logoColor=white)](./frontend)
[![Docker Compose](https://img.shields.io/badge/Docker-Compose%20Ready-2496ED?style=flat-square&logo=docker&logoColor=white)](./docker-compose.yml)

**English** · [简体中文](./README_ZH.md) · [Architecture](./docs/ARCHITECTURE.md) · [Changelog](./CHANGELOG.md)

<br />

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./docs/screenshots/studio-dark.png" />
  <source media="(prefers-color-scheme: light)" srcset="./docs/screenshots/studio-light.png" />
  <img src="./docs/screenshots/studio-light.png" alt="Creator Studio Conversational Workspace" width="100%" />
</picture>

<sub>Creator Studio <code>v1.0.0</code> — Single-SKU Conversational Studio (automatically adapts to GitHub Light / Dark theme)</sub>

</div>

---

## Why Creator Studio?

**Creator Studio** (`v1.0.0`) is a production-ready, self-hosted AI product imagery workstation built for cross-border e-commerce teams and solo sellers. Instead of juggling raw prompts and spreadsheets, it brings single-product iterative retouching, Excel-driven multi-SKU batch rendering, automated VLM quality inspection, credit accounting, and multi-provider API routing into one clean interface.

- **Multi-Language Localization (`RU` / `EN` / `ES` / `ZH`)**: Generates localized commercial typography or clean text-free assets (`clean` / `localized` dual tracks) across `3:4`, `1:1`, `4:3`, and `9:16` aspect ratios.
- **Automated AI Director Pipeline**: Runs `Pre-VLM` visual analysis → `Planner` shot compilation → `Image Gen` rendering → `Post-VLM` quality inspection with automatic retry and atomic credit refund on failure.
- **Multi-Provider AI Gateway**: Unified adapter pool supporting **Google Gemini**, **OpenAI-compatible / Qwen (DashScope)**, **Volcengine Ark (Doubao Seedream)**, and **MiniMax**, complete with Fernet-encrypted API keys, weighted routing, health probes, and circuit breaking.
- **Complete Self-Hosted Platform**: Includes multi-user authentication, credit ledger & card-key redemption, personal asset gallery with HMAC-signed media URLs, Light/Dark themes, and a 6-tab Admin Console.

---

## Interface Showcase

<table>
  <tr>
    <td width="50%">
      <img src="./docs/screenshots/studio-light.png" alt="Single-SKU Conversational Studio (Light)" />
      <p align="center"><b>Single-SKU Studio (Light)</b> — Multi-turn visual refinement, reference uploads, style presets, and side-by-side review gallery.</p>
    </td>
    <td width="50%">
      <img src="./docs/screenshots/studio-dark.png" alt="Single-SKU Conversational Studio (Dark)" />
      <p align="center"><b>Single-SKU Studio (Dark)</b> — Built-in Light / Dark theme toggle across every workspace and admin view.</p>
    </td>
  </tr>
  <tr>
    <td width="50%">
      <img src="./docs/screenshots/batch-new.png" alt="Multi-SKU Batch Production Factory" />
      <p align="center"><b>Batch Production Factory</b> — Excel (<code>.xlsx</code> / WPS embedded images) & archive import, flexible shot matrix, sample preview, and live credit estimation.</p>
    </td>
    <td width="50%">
      <img src="./docs/screenshots/admin-dashboard.png" alt="Admin Console Dashboard" />
      <p align="center"><b>Admin Dashboard</b> — Platform KPIs, model call telemetry, login audit health, provider quota overview, and circuit-breaker status.</p>
    </td>
  </tr>
  <tr>
    <td width="50%">
      <img src="./docs/screenshots/admin-channels.png" alt="Model & Quota Center" />
      <p align="center"><b>Model & Quota Center</b> — Encrypted multi-key provider pools, live quota refresh, VLM pre/post orchestration, and channel health probes.</p>
    </td>
    <td width="50%">
      <img src="./docs/screenshots/wallet.png" alt="Credits & Redeem Wallet" />
      <p align="center"><b>Credits & Wallet</b> — Available/frozen credit accounting, card-key redemption, and full ledger transaction history.</p>
    </td>
  </tr>
  <tr>
    <td colspan="2" align="center">
      <img src="./docs/screenshots/login.png" alt="Self-Hosted Login Workspace" width="76%" />
      <p align="center"><b>Workspace Authentication</b> — Password login, email verification code login, self-service registration (with graphic captcha & optional domain allowlist), and password reset.</p>
    </td>
  </tr>
</table>

---

## Architecture & Pipeline

Creator Studio deploys cleanly as a 3-service Docker Compose stack (or standalone FastAPI + Next.js with SQLite WAL in local development):

```mermaid
flowchart LR
    U[Browser / Client] --> FE[Frontend<br/>Next.js 15 :3000]
    FE -->|/api/* & /media/*| BE[Backend<br/>FastAPI + Uvicorn :8000]
    BE --> DB[(PostgreSQL 16<br/>or SQLite WAL)]
    BE --> ST[(Media Storage<br/>HMAC-Signed Assets)]
    BE --> GW[AI Gateway<br/>Weighted Keys & Circuit Breaker]
    GW --> P1[Google Gemini]
    GW --> P2[Qwen / OpenAI-Compat]
    GW --> P3[Volcengine Ark]
    GW --> P4[MiniMax]
```

```mermaid
flowchart LR
    A[Raw Product Image / Excel] --> B[Pre-VLM Analysis]
    B --> C[Localized Shot Planner<br/>RU / EN / ES / ZH]
    C --> D[Credit Reserve &<br/>Image Generation]
    D --> E[Post-VLM QA &<br/>Auto-Retry]
    E -->|Pass| F[Credit Settle &<br/>Signed Asset / ZIP Export]
    E -->|Fail after retries| G[Automatic Credit Refund]
```

See [`docs/ARCHITECTURE.md`](./docs/ARCHITECTURE.md) ([中文架构说明](./docs/ARCHITECTURE_ZH.md)) for module boundaries, database entities, and security design.

---

## Core Modules

| Module | Routes | Highlights |
| --- | --- | --- |
| **Batch Production Factory** | `/batch`, `/batch/new`, `/batch/[id]` | Multi-SKU Excel (`.xlsx` including WPS `DISPIMG`) & archive import, main/scene/detail shot matrix, sample confirmation before full run, ZIP export |
| **Single-SKU Studio** | `/studio` | Multi-turn conversational image generation, reference/supplement uploads, side-by-side comparison viewer, one-click batch promotion |
| **Asset Library** | `/assets` | Searchable personal workspace gallery, HMAC-signed media previews, lightbox inspection, and downloads |
| **Credits & Wallet** | `/wallet` | Atomic credit reserve / settle / refund ledger, frozen-balance tracking, redeem-code top-up |
| **Auth & Profile** | `/login`, `/profile` | Password & verification-code login, graphic captcha, configurable email domain allowlist, avatar upload, password strength policy |
| **Admin Console** | `/admin`, `/admin/users/[id]/assets` | 6 tabs: Dashboard, Model & Quota Center, Model Call Logs, Redeem Codes (CSV/Excel export), Users & Dev Outbox, Announcements |

---

## Quick Start: Docker Compose (Recommended)

Docker Compose is the primary deployment method for Creator Studio `v1.0.0`.

### 1. Prepare Environment Configuration

Copy `.env.example` to `.env` in the repository root:

```bash
cp .env.example .env
```

On Windows PowerShell:

```powershell
Copy-Item .env.example .env
```

Edit `.env` and configure at minimum:

- `SECRET_KEY`: Replace the placeholder with a random string of **32+ characters** (used for JWT signing, Fernet API-key/password encryption, and media URL HMAC signatures).
- `POSTGRES_PASSWORD`: Change from `postgres_change_me` to a strong database password.
- `BOOTSTRAP_ADMIN_EMAIL` & `BOOTSTRAP_ADMIN_PASSWORD`: Set both to automatically create your initial administrator account on first boot (password must be 8–128 chars with at least two categories of uppercase, lowercase, digits, or symbols).
- `APP_ENV="production"` (recommended for live deployments).

### 2. Build & Start Services

```bash
docker compose up -d --build
```

Inspect container status and logs:

```bash
docker compose ps
docker compose logs -f backend frontend
```

### 3. Verify Health & Access

- **Web UI**: `http://localhost:3000`
- **Backend Health Check** (bound to `127.0.0.1:8000` by default):

```bash
curl http://127.0.0.1:8000/api/health
# {"status":"ok","app":"Creator Studio","version":"1.0.0"}
```

> For public internet access, place a TLS reverse proxy (Nginx / Caddy / Traefik) in front of port `3000`, which already proxies `/api/*` and `/media/*` internally to `http://backend:8000`.

---

## Local Development Startup

Local development works without Docker using SQLite WAL (`sqlite+aiosqlite:///./data/platform.db`) and local disk storage (`./data/storage`).

### Prerequisites

- **Python** `3.12+`
- **Node.js** `22+` and `npm`

Copy `.env.example` to `.env` first and set `BOOTSTRAP_ADMIN_EMAIL` / `BOOTSTRAP_ADMIN_PASSWORD` (or set `SEED_DEMO_DATA="true"` and `ALLOW_DEV_CODE_IN_RESPONSE="true"` **only** for local offline testing).

### Option A: Windows PowerShell 5.1

> Note: Windows PowerShell 5.1 does not support `&&` or `||`; use `;` to chain commands. If `npm.ps1` is blocked by execution policy, invoke `npm.cmd` explicitly.

**1. Install dependencies & build frontend (required before `scripts/start_all.ps1`):**

```powershell
# Backend dependencies
Set-Location backend
python -m pip install -r requirements.txt
Set-Location ..

# Frontend dependencies & production build (start_all.ps1 launches `next start`)
Set-Location frontend
npm.cmd install; if ($LASTEXITCODE -ne 0) { exit $LASTEXITCODE }
npm.cmd run build; if ($LASTEXITCODE -ne 0) { exit $LASTEXITCODE }
Set-Location ..
```

**2. Launch both services via helper script:**

```powershell
.\scripts\start_all.ps1
```

**3. Or run hot-reload dev servers in two separate PowerShell terminals:**

```powershell
# Terminal 1 (Backend)
Set-Location backend
python -m uvicorn app.main:app --host 127.0.0.1 --port 8000 --reload
```

```powershell
# Terminal 2 (Frontend)
Set-Location frontend
npm.cmd run dev
```

### Option B: macOS / Linux (POSIX)

```bash
# Install backend & frontend dependencies
cd backend
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
cd ../frontend
npm install
cd ..
```

Run hot-reload servers in two terminals:

```bash
# Terminal 1 (Backend)
cd backend && source .venv/bin/activate
uvicorn app.main:app --host 127.0.0.1 --port 8000 --reload
```

```bash
# Terminal 2 (Frontend)
cd frontend && npm run dev
```

Or build and start the production frontend locally:

```bash
cd frontend && npm run build && npm run start -- -p 3000
```

---

## Environment Variables & AI Providers

All settings are loaded from the root `.env` file (or container environment variables in Docker Compose). See [`.env.example`](./.env.example) for the complete template.

<details>
<summary><b>Core Application, Database, Storage & Email Variables</b> (click to expand)</summary>

<br />

### Core Application & Auth

| Variable | Default | Description |
| --- | --- | --- |
| `APP_NAME` | `Creator Studio` | Application display name and OpenAPI title |
| `APP_ENV` | `development` | `development` or `production` (enables runtime security warnings) |
| `SECRET_KEY` | placeholder | **Must change**: 32+ char secret for JWT, Fernet encryption, and media HMAC |
| `ACCESS_TOKEN_EXPIRE_MINUTES` | `1440` | JWT access token lifetime in minutes |
| `BOOTSTRAP_ADMIN_EMAIL` | `""` | Initial admin email created automatically at startup |
| `BOOTSTRAP_ADMIN_PASSWORD` | `""` | Initial admin password created automatically at startup |
| `ALLOWED_REGISTER_EMAIL_DOMAINS` | `""` | Empty allows any valid email; set comma-separated domains (e.g. `qq.com,gmail.com`) to restrict self-registration |
| `SEED_DEMO_DATA` | `false` | Set `"true"` **only** for local demo/testing fixtures |
| `ALLOW_DEV_CODE_IN_RESPONSE` | `false` | Set `"true"` **only** for local offline dev without SMTP/Resend |
| `ALLOW_ADMIN_OUTBOX_FALLBACK` | `true` | Records verification codes in the admin outbox when SMTP/Resend is not configured |

### Database & Storage

| Variable | Default (Local) | Description |
| --- | --- | --- |
| `POSTGRES_PASSWORD` | `postgres_change_me` | PostgreSQL password used by Docker Compose `postgres` and `backend` |
| `DATABASE_URL` | `sqlite+aiosqlite:///./data/platform.db` | SQLite WAL locally, or `postgresql+asyncpg://...` in Docker Compose |
| `LOCAL_STORAGE_DIR` | `./data/storage` | Local asset root (`/data/storage` inside Docker container) |
| `MEDIA_URL_PREFIX` | `/media` | Media route prefix |
| `BACKEND_INTERNAL_URL` | `http://127.0.0.1:8000` | Next.js rewrite destination (`http://backend:8000` in Compose) |

### Email Delivery

| Variable | Default | Description |
| --- | --- | --- |
| `EMAIL_PROVIDER` | `dev_outbox` | `dev_outbox`, `smtp`, or `resend` (Compose defaults to `smtp`) |
| `SMTP_HOST` / `SMTP_PORT` | `""` / `465` | SMTP server host and port |
| `SMTP_USERNAME` / `SMTP_PASSWORD` | `""` | SMTP credentials |
| `SMTP_FROM_EMAIL` | `noreply@ecomstudio.ai` | Sender email address |
| `SMTP_USE_SSL` | `true` | Enable SSL/TLS for SMTP |
| `RESEND_API_KEY` | `""` | Resend API key when `EMAIL_PROVIDER=resend` |

</details>

### AI Providers

You can pre-seed provider API keys via `.env` or configure and rotate them directly inside `/admin?tab=channels` (encrypted at rest via Fernet using `SECRET_KEY`):

- **Google Gemini**: `GEMINI_API_KEY` and `GEMINI_BASE_URL` (official endpoint `https://generativelanguage.googleapis.com/v1beta` or any compatible Gemini gateway)
- **OpenAI-Compatible / Qwen (DashScope)**: `QIANWEN_BASE_URL`, `QIANWEN_API_KEY`, `DASHSCOPE_API_KEY` (alias fallback)
- **Volcengine Ark (Doubao Seedream)**: `ARK_BASE_URL`, `ARK_API_KEY`
- **MiniMax**: `MINIMAX_BASE_URL`, `MINIMAX_API_KEY`

---

## Security Checklist Before Public Deployment

1. Replace `SECRET_KEY` with a strong random 32+ character value (never commit `.env`).
2. Change `POSTGRES_PASSWORD` from the example default.
3. Set `APP_ENV="production"`, `SEED_DEMO_DATA="false"`, and `ALLOW_DEV_CODE_IN_RESPONSE="false"`.
4. Configure `BOOTSTRAP_ADMIN_EMAIL` and `BOOTSTRAP_ADMIN_PASSWORD` before first boot.
5. Configure a real `EMAIL_PROVIDER` (`smtp` or `resend`) if public user registration or password reset emails are enabled.
6. Optionally restrict registration domains with `ALLOWED_REGISTER_EMAIL_DOMAINS` (empty by default for open self-hosting).
7. Serve behind HTTPS with a reverse proxy and back up PostgreSQL (`pgdata`) and media storage (`storagedata`) volumes regularly.

---

## Verification Commands

```bash
# Backend test suite
cd backend && python -m pytest tests -v

# Frontend lint & production build
cd frontend && npm ci && npm run lint && npm run build

# Docker Compose configuration validation
docker compose config -q
```

---

## License

This project is licensed under the [MIT License](./LICENSE).
