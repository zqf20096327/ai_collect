<p align="center">
  <a href="https://chathermes.com">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="assets/chathermes-hero-dark.svg" />
      <source media="(prefers-color-scheme: light)" srcset="assets/chathermes-hero-light.svg" />
      <img src="assets/chathermes-hero-light.svg" alt="ChatHermes: Open-source multi-tenant Hermes Agent SaaS" width="100%" />
    </picture>
  </a>
</p>

<p align="center">
  <a href="LICENSE.md"><img src="https://img.shields.io/badge/license-AGPL_3.0_+_Attribution-amber.svg?style=flat-square" alt="License" /></a>
  <a href="https://github.com/kwkuh/chathermes/actions/workflows/ci.yml"><img src="https://img.shields.io/github/actions/workflow/status/kwkuh/chathermes/ci.yml?style=flat-square&label=CI" alt="CI" /></a>
  <a href="https://github.com/NousResearch/hermes-agent/releases/tag/v1.1.2"><img src="https://img.shields.io/badge/Hermes_Agent-v1.1.2+-9333ea?style=flat-square" alt="Hermes Agent v1.1.2+" /></a>
  <img src="https://img.shields.io/badge/Bun-1.3+-fbf0df?style=flat-square&logo=bun&logoColor=14151a" alt="Bun" />
  <img src="https://img.shields.io/badge/Next.js-16-000000?style=flat-square&logo=nextdotjs&logoColor=white" alt="Next.js 16" />
  <img src="https://img.shields.io/badge/SQLite-Single_File-003B57?style=flat-square&logo=sqlite&logoColor=white" alt="SQLite" />
</p>

<p align="center">
  <a href="#features">Features</a> ·
  <a href="#hermes-agent-v112-compatibility">Hermes v1.1.2</a> ·
  <a href="#architecture">Architecture</a> ·
  <a href="#tech-stack--providers">Tech Stack</a> ·
  <a href="#quick-start">Quick Start</a> ·
  <a href="#docker-compose">Docker</a> ·
  <a href="#environment-variables">Environment</a> ·
  <a href="#license">License</a>
</p>

---

**ChatHermes** is an open-source, self-hosted, multi-tenant SaaS boilerplate built on [Nous Research's Hermes Agent](https://github.com/NousResearch/hermes-agent). Everything the hosted product at [chathermes.com](https://chathermes.com) runs on is in this repository: magic-link auth, Stripe subscriptions and credit packs, 14 real chat-time tools, persistent memory, vibe coding with public preview URLs (`/p/<slug>`), Telegram connectors, a REST API with OpenAPI, outbound HMAC webhooks, and an admin dashboard.

> No PostgreSQL, no Redis, no Kafka. One SQLite file, three Bun processes. Runs on a $5 VPS or deploys one-click to Hetzner Cloud.

---

## Hermes Agent v1.1.2+ Compatibility

ChatHermes automatically tracks upstream [NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent/releases) via `GET /api/system/hermes-version` (supporting semver tags such as **`v1.1.2`**). Key upstream capabilities you get out of the box when pulling `nousresearch/hermes-agent:stable`:

- **Official Stable Docker Image**: Pull `nousresearch/hermes-agent:stable` for per-user tenant containers.
- **Faster Gateway & Long Chats**: Concurrent-read WebSocket lane for `session.info`, faster chat switching, and improved context compression.
- **Safer Agent Execution**: Guarded file-write approval diffs, pending memory change review dialogs, and repeatable scheduled task offers.
- **Cross-Machine & Desktop Ecosystem**: Native desktop apps (macOS, Windows, Linux), cross-machine group chats, and an expanded plugin catalog.

---

## Features

- **Multi-Tenant Agent Runtime**: Dedicated Hermes Agent container per paying user (Docker / Hetzner Cloud) with automatic idle hibernation and instant wake-on-chat, plus a shared multi-model proxy for free users.
- **Multi-Model Routing**: Hermes 4 (405B/70B), Hermes Agent, Claude, GPT, and Gemini with per-model credit rates configurable from the admin panel.
- **14 Built-In Chat Tools**: Web search, page browsing, GitHub, persistent memory, Telegram, JS execution, image generation (Replicate), and more.
- **Vibe Coding + Instant Publish**: Generate interactive web apps in chat and publish them directly to `/p/<slug>`.
- **Zero-Friction Auth & Billing**: Passwordless magic-link login (Resend), Stripe subscription tiers + credit packs, and browser-based first-run setup wizard (`/setup`).
- **Developer Platform**: Public REST API (`/api/v1/*`) with OpenAPI spec, HMAC-signed outbound webhooks, and full admin console (`/admin`).

---

## Architecture

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/chathermes-arch-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="assets/chathermes-arch-light.svg" />
    <img src="assets/chathermes-arch-light.svg" alt="ChatHermes System Architecture" width="100%" />
  </picture>
</p>

---

## Tech Stack & Providers

### Core Stack

<table>
  <tr>
    <td align="center" width="100"><a href="https://github.com/NousResearch/hermes-agent"><img src="assets/stack/nous.png" width="44" height="44" alt="Hermes Agent" /></a><br/><strong>Hermes Agent</strong><br/><sub>v1.1.2+ Runtime</sub></td>
    <td align="center" width="100"><a href="https://nextjs.org"><img src="assets/stack/nextjs.png" width="44" height="44" alt="Next.js 16" /></a><br/><strong>Next.js 16</strong><br/><sub>Web &amp; SSR</sub></td>
    <td align="center" width="100"><a href="https://react.dev"><img src="assets/stack/react.png" width="44" height="44" alt="React 19" /></a><br/><strong>React 19</strong><br/><sub>UI</sub></td>
    <td align="center" width="100"><a href="https://www.typescriptlang.org"><img src="assets/stack/typescript.png" width="44" height="44" alt="TypeScript" /></a><br/><strong>TypeScript</strong><br/><sub>Type Safety</sub></td>
    <td align="center" width="100"><a href="https://tailwindcss.com"><img src="assets/stack/tailwindcss.png" width="44" height="44" alt="Tailwind CSS" /></a><br/><strong>Tailwind 4</strong><br/><sub>Styling</sub></td>
    <td align="center" width="100"><a href="https://bun.sh"><img src="assets/stack/bun.png" width="44" height="44" alt="Bun" /></a><br/><strong>Bun</strong><br/><sub>Runtime</sub></td>
    <td align="center" width="100"><a href="https://hono.dev"><img src="assets/stack/hono.png" width="44" height="44" alt="Hono" /></a><br/><strong>Hono</strong><br/><sub>API Server</sub></td>
    <td align="center" width="100"><a href="https://www.sqlite.org"><img src="assets/stack/sqlite.png" width="44" height="44" alt="SQLite" /></a><br/><strong>SQLite</strong><br/><sub>bun:sqlite</sub></td>
    <td align="center" width="100"><a href="https://www.docker.com"><img src="assets/stack/docker.png" width="44" height="44" alt="Docker" /></a><br/><strong>Docker</strong><br/><sub>Tenants</sub></td>
  </tr>
</table>

### AI Models, Channels & Ecosystem Providers

<table>
  <tr>
    <td align="center" width="112"><a href="https://openai.com"><img src="assets/stack/openai.png" width="44" height="44" alt="OpenAI" /></a><br/><strong>OpenAI</strong><br/><sub>GPT Models</sub></td>
    <td align="center" width="112"><a href="https://www.anthropic.com"><img src="assets/stack/claude.png" width="44" height="44" alt="Claude" /></a><br/><strong>Claude</strong><br/><sub>Anthropic</sub></td>
    <td align="center" width="112"><a href="https://deepmind.google/technologies/gemini/"><img src="assets/stack/gemini.png" width="44" height="44" alt="Gemini" /></a><br/><strong>Gemini</strong><br/><sub>Google AI</sub></td>
    <td align="center" width="112"><a href="https://core.telegram.org/bots"><img src="assets/stack/telegram.png" width="44" height="44" alt="Telegram" /></a><br/><strong>Telegram</strong><br/><sub>Bot Channel</sub></td>
    <td align="center" width="112"><a href="https://stripe.com"><img src="assets/stack/stripe.png" width="44" height="44" alt="Stripe" /></a><br/><strong>Stripe</strong><br/><sub>Billing</sub></td>
    <td align="center" width="112"><a href="https://resend.com"><img src="assets/stack/resend.png" width="44" height="44" alt="Resend" /></a><br/><strong>Resend</strong><br/><sub>Magic Links</sub></td>
    <td align="center" width="112"><a href="https://replicate.com"><img src="assets/stack/replicate.png" width="44" height="44" alt="Replicate" /></a><br/><strong>Replicate</strong><br/><sub>Image Gen</sub></td>
    <td align="center" width="112"><a href="https://www.hetzner.com/cloud"><img src="assets/stack/hetzner.png" width="44" height="44" alt="Hetzner Cloud" /></a><br/><strong>Hetzner</strong><br/><sub>1-Click Cloud</sub></td>
  </tr>
</table>

---

## Quick Start

### Option 1: One-Command Install (Recommended, ~3 min)

Requires **Bun >= 1.3** and **Node >= 22** (for Next.js build):

```bash
git clone https://github.com/kwkuh/chathermes.git
cd chathermes
./bin/install.sh
./bin/start.sh
```

Open `http://localhost:7000`. If you skipped Resend during setup, magic login links print directly to the orchestrator console.

Useful scripts:

```bash
./bin/health.sh   # Check web, orchestrator, proxy, and SQLite health
./bin/stop.sh     # Stop all three services cleanly
```

### Option 2: Docker Compose (Single Container, Single Volume)

Works out of the box on Coolify, Dokploy, Portainer, CapRover, or any VPS:

```bash
git clone https://github.com/kwkuh/chathermes.git
cd chathermes
cp orchestrator/.env.example .env
# Fill in SESSION_SECRET (openssl rand -hex 32) and at least one LLM API key
docker compose up -d
```

Open `http://localhost:7000` and complete the browser setup wizard at `/setup`.

### Option 3: One-Click Deploy to Hetzner Cloud

Open `/deploy/hetzner` in your running instance or see [`INSTALL.md`](INSTALL.md) for the API call, manual step-by-step instructions, Nginx + Certbot HTTPS config, and systemd units.

---

## Environment Variables

Templates live in [`orchestrator/.env.example`](orchestrator/.env.example) and [`web/.env.example`](web/.env.example).

| Variable | Required | Description |
| :--- | :---: | :--- |
| `PUBLIC_BASE_URL` | Yes | Canonical public URL of your instance |
| `SESSION_SECRET` | Yes | Cookie signing secret (`openssl rand -hex 32`) |
| `DATA_ROOT` | Yes | Directory for SQLite DB and tenant workspaces |
| `NOUS_API_KEY` / `OPENAI_API_KEY` / `GEMINI_API_KEY` | Yes (any 1) | Upstream LLM provider key |
| `ADMIN_EMAILS` | No | Comma-separated emails granted `/admin` access (fail-closed if empty) |
| `RESEND_API_KEY`, `RESEND_FROM` | No | Sends magic-link login emails (prints to logs if omitted) |
| `STRIPE_SECRET_KEY`, `STRIPE_WEBHOOK_SECRET` | No | Enables Stripe subscriptions and credit packs |
| `ENGINE_IMAGE` | No | Tenant image (default `nousresearch/hermes-agent:stable` or custom engine) |
| `HETZNER_API_TOKEN` | No | Enables one-click private agent server provisioning on Hetzner |
| `REPLICATE_API_TOKEN` | No | Enables the built-in image generation chat tool |

---

## Project Structure

```text
chathermes/
├── assets/                   # Dual-theme hero, architecture SVGs & 17 official PNG stack logos
├── bin/                      # One-command install.sh, setup.sh, start.sh, stop.sh, health.sh
├── deploy/                   # Systemd units & cloud-init deployment manifests
├── docs/                     # Architecture & design documentation
├── orchestrator/             # Bun + Hono backend, SQLite DB, auth, Stripe, tools & Hermes proxy
├── web/                      # Next.js 16 + React 19 + Tailwind 4 frontend & /p/<slug> previews
├── ui/                       # Per-tenant project workspace UI
├── docker-compose.yml        # Single-container, single-volume Docker deployment
├── INSTALL.md                # Full installation guide (Local, Hetzner, Manual, Nginx/HTTPS)
└── LICENSE.md                # ChatHermes Open Source License v1.0 (AGPL-3.0 + Attribution)
```

---

## Contributing

Contributions and pull requests are welcome. See [`CONTRIBUTING.md`](CONTRIBUTING.md) for guidelines.

## License

Released under the **ChatHermes Open Source License v1.0** (AGPL-3.0 + Required Attribution). See [`LICENSE.md`](LICENSE.md) and [`NOTICE.md`](NOTICE.md) for full terms.
