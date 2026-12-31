<div align="center">

<img src="web/site/mark.svg" width="84" height="84" alt="Lunaris logo" />

# Lunaris

### The Complete Open-Source AI Workspace & Commercial SaaS Platform
**Web · Windows · macOS · Android · CLI — One Self-Hosted Stack.**

*Not another single-user chat wrapper — and 100% free & open-source under **Apache-2.0** (free for commercial use, modification, and white-label self-hosting).* Bring any LLM via native protocols or OpenAI-compatible gateways, and ship a full white-label AI product with **multi-tenant teams, local & cloud coding agents, subscriptions, payments, unit-economics profitability analytics, AI + human customer support, and autonomous operations**.

[Live Demo](https://www.lunariscloud.com/en/) · [Open Web App](https://www.lunariscloud.com/app/) · [Admin Portal Guide](docs/ADMIN_PORTAL.md) · [Download Clients](https://www.lunariscloud.com/en/download/) · [简体中文](README.zh-CN.md) · [Quick Deploy](#quick-start) · [Providers](docs/PROVIDERS.md) · [API](api/openapi.yaml)

[![Live Demo](https://img.shields.io/badge/Live%20Demo-www.lunariscloud.com-C95E38?style=flat-square)](https://www.lunariscloud.com/en/)
[![License](https://img.shields.io/badge/License-Apache--2.0-2563EB?style=flat-square)](LICENSE)
[![Backend](https://img.shields.io/badge/Backend-Go%20%2B%20PostgreSQL-00ADD8?style=flat-square)](server/)
[![Web](https://img.shields.io/badge/Web-React%20%2B%20TypeScript-61DAFB?style=flat-square)](packages/ui/)
[![Desktop](https://img.shields.io/badge/Desktop-Windows%20%26%20macOS-1C1917?style=flat-square)](windows/desktop/)
[![Android](https://img.shields.io/badge/Android-Kotlin%20%2B%20Compose-3DDC84?style=flat-square)](android/)
[![CLI](https://img.shields.io/badge/CLI-Lunaris%20Code-6366F1?style=flat-square)](cli/)
[![i18n](https://img.shields.io/badge/i18n-English%20%7C%20%E4%B8%AD%E6%96%87-8A63D2?style=flat-square)](README.zh-CN.md)

<br />

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="web/site/img/make-en-dark.webp" />
  <source media="(prefers-color-scheme: light)" srcset="web/site/img/make-en-light.webp" />
  <img src="web/site/img/make-en-dark.webp" width="920" alt="Lunaris AI Workspace — Chat alongside live interactive Artifact preview" />
</picture>

</div>

---

## Live Demo

Try the full deployed platform right now — including the built-in official website, pricing storefront, client download portal (Windows `.exe`, macOS `arm64`/`x64`, Android `.apk`), and the workspace app:

| Entry | URL | Notes |
| --- | --- | --- |
| **Official Site & Pricing** | [www.lunariscloud.com/en/](https://www.lunariscloud.com/en/) | Built-in marketing site, plans, help center & legal pages |
| **Web Workspace (Users)** | [www.lunariscloud.com/app/](https://www.lunariscloud.com/app/) | Consumer AI workspace — chat, artifacts, projects, code, teams & settings (zero admin clutter) |
| **Enterprise Internal Portal** | `https://<your-domain>/app/admin` (`/app/support-desk`) | **Standalone internal system** for Admins, Ops & Support Agents (unified staff login; see [Admin Portal Guide](docs/ADMIN_PORTAL.md)) |
| **Native Clients** | [www.lunariscloud.com/en/download/](https://www.lunariscloud.com/en/download/) | Windows, macOS (Apple Silicon & Intel) & Android downloads with SHA-256 |
| **Test Account** | `test@884864.xyz` / `Hbl888808` | Shared public demo account — please avoid storing private data |

> **Dual-System Architecture & First-Install Setup**:
> - **User-Facing AI Service (`/app/`)** and **Enterprise Internal Portal (`/app/admin`, `/app/support-desk`)** are completely separated: the user UI exposes no admin or support-desk entry points, while Admins, Ops, and Support Agents share one unified internal login portal where Admins can switch between **Admin Console** and **Support Desk** in a single click.
> - On **first installation**, opening the site lands directly on the **First-Install Setup Wizard** (Database → Admin Account → Branding → Billing → Model Channel) and prints/displays your standalone `/app/admin` portal URL upon completion. See [docs/ADMIN_PORTAL.md](docs/ADMIN_PORTAL.md) for details.

---

## Why Lunaris? One-of-a-Kind Full-Stack Commercial AI System

Most open-source AI projects give you **either** a single-user chat UI **or** a bare API proxy — leaving you to stitch together auth, teams, payments, billing quotas, profitability tracking, marketing pages, customer support, risk control, and native desktop/mobile apps yourself.

**Lunaris ships the entire commercial stack out of the box** — and lets you turn billing completely off with a single toggle when deploying for internal teams or personal use.

| Capability | Typical Open-Source Chat UI | Typical API Gateway | **Lunaris** |
| --- | :---: | :---: | :---: |
| **Native Multi-Platform Clients** (Web + Win + macOS + Android + CLI) | Web only | None | **All 5 platforms** |
| **Built-in Official Website, Plans & Download Portal** | — | — | **Built-in (`web/site/`)** |
| **Native Multi-Provider Protocols** (OpenAI/Responses, Gemini, Anthropic, Vertex, Azure, Bedrock) | Partial | Partial | **Full native adapters + `modelcaps.json`** |
| **Zero-Token Hybrid Routing (`auto`) & Failover** | — | Basic | **5-slot intent routing + plan-aware failover** |
| **Local Desktop Coding Agent, Local MCP & Cross-Device Remote Control** | — | — | **Pi engine + stdio MCP + `/ws` remote control** |
| **Isolated Cloud Docker Sandboxes + Egress Firewall** | — | — | **Dedicated `sandbox-agent` nodes** |
| **Teams, Seat Billing, Pooled/Per-Member Quotas & Shared KB (PDF/Docs)** | Basic / None | — | **Complete multi-tenant orgs** |
| **Payments & E-Commerce** (Stripe Auto-Renewal, Epay, Card Shop Webhooks) | — | Basic | **Full billing, refunds & SKU fulfillment** |
| **Real Subscription Profitability & Loss-User Detection** | — | — | **Amortized revenue vs. upstream cost** |
| **AI + Human Customer Support Desk & AI Autonomous Operator** | — | — | **Built-in Support Desk + Ops Agent + IM Bots** |

---

## Visual Tour

<table>
  <tr>
    <td width="50%">
      <strong>Research with Live Citations</strong><br />
      <picture>
        <source media="(prefers-color-scheme: dark)" srcset="web/site/img/search-en-dark.webp" />
        <source media="(prefers-color-scheme: light)" srcset="web/site/img/search-en-light.webp" />
        <img src="web/site/img/search-en-dark.webp" alt="Live web search and citations" />
      </picture>
    </td>
    <td width="50%">
      <strong>Projects, Files & Sub-Threads</strong><br />
      <picture>
        <source media="(prefers-color-scheme: dark)" srcset="web/site/img/project-en-dark.webp" />
        <source media="(prefers-color-scheme: light)" srcset="web/site/img/project-en-light.webp" />
        <img src="web/site/img/project-en-dark.webp" alt="Project workspace with shared files" />
      </picture>
    </td>
  </tr>
  <tr>
    <td width="50%">
      <strong>Code Mode & Local/Cloud Agent</strong><br />
      <picture>
        <source media="(prefers-color-scheme: dark)" srcset="web/site/img/code-en-dark.webp" />
        <source media="(prefers-color-scheme: light)" srcset="web/site/img/code-en-light.webp" />
        <img src="web/site/img/code-en-dark.webp" alt="Code mode with fixes and tests" />
      </picture>
    </td>
    <td width="50%">
      <strong>Team Quotas, Spend Caps & Seat Billing</strong><br />
      <picture>
        <source media="(prefers-color-scheme: dark)" srcset="web/site/img/team-usage-en-dark.webp" />
        <source media="(prefers-color-scheme: light)" srcset="web/site/img/team-usage-en-light.webp" />
        <img src="web/site/img/team-usage-en-dark.webp" alt="Team usage limits, rolling 5h and 7d quotas, and team credit" />
      </picture>
    </td>
  </tr>
</table>

> **Native Clients & Live Commercial Admin:** Real captures from the deployed macOS Desktop app, Commercial Admin Console, and Android (Kotlin + Jetpack Compose) app — try them live at [www.lunariscloud.com/en/download/](https://www.lunariscloud.com/en/download/).

<table>
  <tr>
    <td width="50%">
      <strong>macOS Desktop — Code Mode & Local Agent</strong><br />
      <img src="docs/assets/macos-desktop.png" alt="Lunaris macOS Desktop app with Local Tools On, Local Agent active, and Code mode" />
    </td>
    <td width="50%">
      <strong>Commercial Admin — Revenue, Upstream Cost & Profit</strong><br />
      <img src="docs/assets/admin-revenue.jpg" alt="Lunaris Commercial Admin Console showing live revenue, upstream cost coverage, profit margin, and credit liabilities" />
    </td>
  </tr>
</table>

<div align="center">
  <strong>Android Native Client (Kotlin + Jetpack Compose) — Chat/Code Switcher, Voice Mode, MCP Connectors, Skills & Memory</strong><br /><br />
  <img src="docs/assets/android-home.png" width="260" alt="Lunaris Android home screen with Chat and Code switcher and voice composer" />
  &nbsp;&nbsp;&nbsp;
  <img src="docs/assets/android-tools.png" width="260" alt="Lunaris Android Add-to-chat tools sheet with Camera, Files, Permissions, Web Search, Research, MCP Connectors, Skills, and Memory" />
</div>

---

## Complete Feature Overview

### 1. Turnkey Commercial SaaS & Monetization Engine
Built to take you from `git clone` to a revenue-generating, white-label AI SaaS business — or disable billing completely for free private/team deployments.

- **Built-in Official Website & Storefront (`web/site/`)**: Responsive light/dark bilingual landing page, dynamic pricing matrix, Team showcase, client download portal with SHA-256 verification, searchable Help Center, and customizable Terms & Privacy pages (with legal entity, jurisdiction, data retention, third-party processors, and ICP/PSB filing placeholders). Toggle it off anytime to serve `/app/` at root.
- **Flexible Subscriptions, Quotas & Promotions**:
  - Multi-tier individual plans + **seat-based Team plans** (per-member or team-pooled quotas, monthly per-member spend caps, team credit fallback).
  - Rolling **5-hour and 7-day quota windows**, admin temporary quota boosts (`0–500%` with expiration), pay-as-you-go balance, and per-plan model/feature entitlements.
  - **Redeem codes, gift/welcome cards, quota reset cards**, first-order discounts, time-limited promotions, and friend referral invites.
- **Payments, Auto-Renewal & E-Commerce Integrations**:
  - **Stripe**: Hosted Checkout subscriptions, auto-renewal, Customer Portal, and idempotent webhook provisioning.
  - **Epay / Rainbow Epay**: Alipay & WeChat Pay one-time payments, verify-by-query order reconciliation, and refund API.
  - **External Card Shops & Aggregators**: Webhook-ready HMAC-signed adapters with SKU mapping & idempotent fulfillment for **Dujiaoka**, **ACG-Faka**, generic card stores, **CodePay**, **Lemon Squeezy**, **Paddle**, and custom webhooks.
  - Multi-currency FX rates, order velocity limits, and admin refund review workflow.
- **Unit-Economics Profitability & Financial Analytics**:
  - Real-time revenue reports, per-user revenue/usage rankings, and upstream cost coverage tracking.
  - **Subscription Profitability Dashboard**: Amortizes actual paid subscriptions + top-ups over active overlap days against real upstream token/media costs to compute **net profit, profit margin, cost ratio, and automatically flag loss-making users**.
  - Official pricing index & automated daily catalog sync from **LiteLLM**, **models.dev**, and **OpenRouter**.
- **AI Autonomous Operator (`Admin → Operator`)**:
  - Daily automated model preset & reference-price sync (never auto-exposes unverified models).
  - Optional AI-assisted daily operations with **dry-run preview**, strict 24h write caps, isolated non-privileged candidate selection, registration approvals, risk-triggered throttling, new-user welcome cards, and guardrailed model/plan pricing adjustments.
- **AI + Human Customer Support Desk**:
  - Embedded support widget (`/app/?support=1`) backed by AI-first resolution, configurable turn threshold before human handoff, automatic escalation on high-risk actions / model outages / limits, and a dedicated `/app/support-desk` workbench with granular `ops` and `support` RBAC roles.
- **Enterprise Auth, Risk Control & Ops Bots**:
  - **4 OAuth / Social Logins**: Google, GitHub, WeChat, QQ (shared across Web, Desktop & Android via system browser PKCE/code exchange), plus email OTP & password reset.
  - **4 CAPTCHA Providers**: Cloudflare Turnstile, Google reCAPTCHA v2, hCaptcha, SmartCaptcha.
  - **Risk Engine**: Shadow "log-only" mode, IP/CIDR rules, sliding-window rate limits, scheduled pause windows, keyword filters, and full audit log with export.
  - **SMTP & IM Operations**: Transactional emails, 72h expiry reminders, **DingTalk / Feishu / Telegram / Custom Webhook** ops alerts, plus a **DingTalk Enterprise Direct-Chat Bot** for mobile quota queries, approval commands, and daily revenue summaries.
  - **White-Label Branding & Updates**: Dynamic brand name, logo, accent color, built-in client release distribution (`Admin → Releases`), and host-side signed server update agent.

### 2. Multi-Protocol AI Gateway & Smart Routing
- **Native Protocol Adapters** (encrypted keys, SSRF protection via `netguard`, unified billing & error mapping — see [docs/PROVIDERS.md](docs/PROVIDERS.md)):
  - **OpenAI** (`/chat/completions` + native `/responses` API with encrypted reasoning pass-through)
  - **Google Gemini** (native SSE + persistent `thoughtSignature` across restarts)
  - **Anthropic** (native `/v1/messages`, adaptive thinking + thinking-block binding protection)
  - **Google Vertex AI** (Express Key, Service Account RS256 JWT, Gemini & Claude `rawPredict`)
  - **Azure OpenAI / Foundry** (v1 route & legacy `api-version` deployment mapping)
  - **AWS Bedrock** (`Converse` / `ConverseStream` binary eventstream with Bearer or SigV4 auth)
  - **OpenRouter** (provider routing preferences, fallback models, `reasoning_details`, upstream `usage.cost` accounting) & **New API / One API** (price & balance sync)
- **Data-Driven Capability Table (`modelcaps.json`)**: Encodes per-model thinking modes (`budget` / `level` / `adaptive`), sampling parameter constraints, and per-channel JSON overrides without hardcoding. Automatically drops unsupported params and reports them in channel tests.
- **Hybrid Mode (`auto`)**: Zero-token-overhead rule-based routing across `fast`, `standard`, `strong`, `code`, and `vision` slots — respecting each user's plan and org access — with automatic failover before output and visible `model.routed` attribution.
- **Route Groups, Lines, Auto-Split, Diagnostics & OpenAI-Compatible API** (`/v1/chat/completions`, API Keys, and session-scoped Agent Tokens).

### 3. Full-Featured AI Workspace & Multimodal Studio
- **Advanced Chat**: Streaming SSE, message tree branching (`‹ 2/3 ›` versions), Markdown + LaTeX + tables, collapsible thinking/reasoning with effort selector, live Web Search & Deep Research with source citations, URL fetching, Chat Summary, and redacted Chat Sharing.
- **Voice, Images & Video**:
  - Voice dictation (STT), TTS read-aloud, and full-duplex waveform Voice Mode.
  - **Image Generation & Gallery** + **Video Generation** with upstream polling & downloads.
  - **Video Understanding**: Upload videos or paste platform links (`yt-dlp` → `ffprobe`, audio track extraction, scene-detection keyframes, ASR transcription & optional summary), running locally or offloaded to dedicated `media-worker` nodes.
- **Artifacts & Projects**: Interactive live HTML/SVG/code/document preview side-by-side with version switching; Projects with persistent instructions, file libraries, and sub-threads.
- **Universal Importer & Personalization**:
  - **Universal Migration Engine**: Import chats & projects from **ChatGPT, Claude Web/Desktop, Claude Code, Codex CLI, Grok, Antigravity, Markdown & JSON**.
  - Cross-chat searchable/editable **Memory**, Usage **Reflect** insights, **Scheduled Tasks** (cron/interval AI automations), Custom **Personas**, **Assistants**, **Skills**, **Plugins**, and **MCP Marketplace** with automated security scanning.

### 4. Multi-Platform Clients & Agentic Coding
- **Web App (`web/`, `packages/ui/`)**: Shared React + TypeScript UI, responsive desktop & mobile layouts, light/dark themes, bilingual EN/ZH (5,980+ verified strings).
- **Windows & macOS Desktop (`windows/desktop/`)**: Electron shell sharing `@lunaris/ui` with OS credential vault encryption (DPAPI / Keychain), **Local Coding Agent (Pi engine)** behind an isolated localhost token proxy, **local stdio MCP connectors**, authorized folders with symlink escape protection, command-safety policies & diff approval modals, **Cross-Device Remote Control** over `/api/v1/ws` (read-only authorized folders from Web/Android with live orange status banner & instant kill switch), automatic skills sync, and auto-updater (`arm64` / `x64` / NSIS).
- **Android (`android/`)**: Native Kotlin + Jetpack Compose app with streaming chat, branching, thinking effort, voice dictation/TTS, camera & file uploads, WebView Artifacts, Code mode, Teams, Store/Billing, Scheduled Tasks, and OTA updates.
- **Lunaris Code CLI (`cli/`)**: Terminal coding agent powered by the same Pi engine, plan/ask safety modes, `--thinking`, `--skill`, and device-code authorization.
- **Optional Cloud Sandbox Nodes (`server/cmd/sandbox-agent`, `infra/sandbox/`)**: Run code, build files, and host cloud Pi coding sessions in isolated Docker containers on separate nodes with an egress firewall (blocking LAN, cloud metadata & SMTP) and optional WireGuard mesh.

<details>
<summary><strong>Explore Full System Architecture & Module Map</strong></summary>

```mermaid
flowchart LR
  Web["Web & Official Site"] & Desk["Windows / macOS Desktop"] & And["Android App"] & CLI["Lunaris Code CLI"] -->|HTTPS / SSE| API["Go Backend"]
  Desk -.->|WebSocket /ws| API
  API --> PG[("PostgreSQL")]
  API --> GW["Native Provider Gateway\nOpenAI · Gemini · Anthropic\nVertex · Azure · Bedrock · OpenRouter"]
  API --> PAY["Commercial Engine\nStripe · Epay · Card Webhooks\nProfitability · Support · Ops Bots"]
  API -.-> SBX["Optional Sandbox Nodes\nDocker + Egress Firewall + Pi"]
  API -.-> MED["Optional Media Worker\nFFmpeg · yt-dlp · Keyframes"]
```

| Path | Description |
| --- | --- |
| `server/` | Go backend, `sandbox-agent`, `media-worker`, background worker, 70 PostgreSQL migrations |
| `packages/ui/` | Shared React + TypeScript UI package powering Web & Desktop |
| `web/` | Web entry point & built-in official marketing website (`web/site/`) |
| `windows/desktop/` | Windows & macOS Electron desktop app (local Pi agent, local MCP, remote control, auto-updater) |
| `android/` | Native Android client (Kotlin + Jetpack Compose) |
| `cli/` | `Lunaris Code` terminal coding agent |
| `api/` | OpenAPI specification (`openapi.yaml`), WebSocket protocol (`ws.md`), change log |
| `design-tokens/` | Single source of truth for light/dark themes & typography across all clients |
| `deploy/`, `infra/` | One-command Docker & native systemd installers, sandbox & media node installers |
| `docs/` | Setup, deployment, provider matrix, sandbox guide & operations manual |

</details>

---

## Quick Start

### Option 1: One-Command Docker Deployment (Recommended)

On a Debian 13 server inside the repository:

```bash
git clone https://github.com/ddfhfgx888/lunaris.git
cd lunaris

sudo ./deploy/docker/install.sh                    # Local only: http://127.0.0.1:8080
sudo ./deploy/docker/install.sh chat.example.com   # Your domain with automatic HTTPS
```

The installer sets up Docker Compose, generates database secrets, starts the stack, and prints a one-time **Setup Wizard** URL. Open it in your browser to configure your admin account, branding, billing mode, and first model channel — zero hand-edited config files required.

### Option 2: Native systemd Deployment (Debian / Ubuntu)

```bash
sudo ./deploy/native/install.sh
```

See [docs/SETUP.md](docs/SETUP.md), [docs/DEPLOY.md](docs/DEPLOY.md), and [docs/SANDBOX.md](docs/SANDBOX.md) for reverse proxies, custom domains, cloud sandboxes, and upgrades.

### Local Development

Requirements: **Go** (version in `server/go.mod`), **Node 22+**, **PostgreSQL 17** (or 14+), optionally [go-task](https://taskfile.dev).

```bash
docker compose -f infra/dev/docker-compose.yml up -d   # PostgreSQL on port 5433
cp .env.example .env                                   # Fill in secrets
set -a; . ./.env; set +a                               # Load env into shell
cd server && go run ./cmd/backend                      # Backend: http://127.0.0.1:8080
npm ci && npm run web                                  # Web UI:  http://localhost:5173
```

Run `node scripts/fake-upstream.mjs` for a local mock model server at `http://127.0.0.1:9100/v1` (with `LUNARIS_ALLOW_PRIVATE_NET=1`).  
Quality checks: `task check`, `npm run typecheck`, `npm run i18n:check`.

---

## Verification & Security Notes

Lunaris is actively deployed and tested in production-like setups (including the live demo at [www.lunariscloud.com](https://www.lunariscloud.com)), while continuing to harden platform coverage as a pre-release open-source project:

- **Automated & Integration Verification**: Go backend unit/HTTP suites against PostgreSQL, database schema migrations (sequential upgrade verified through migration `00106`), `@lunaris/ui` tests, Electron desktop agent & Pi engine tests, Android unit tests, and full bilingual i18n validation.
- **Provider & Payment Testing**: Native protocol adapters and payment/OAuth integrations are documented transparently in [docs/PROVIDERS.md](docs/PROVIDERS.md) and [docs/PLATFORM-OPERATIONS.zh-CN.md](docs/PLATFORM-OPERATIONS.zh-CN.md). Always verify your own upstream channels and merchant webhooks with test accounts before going live.
- **Security Hardening**: Review [SECURITY.md](SECURITY.md) before exposing an instance to the internet — especially backing up your encryption master key (`data/config.json` / `LUNARIS_SECRET_KEY`), configuring `LUNARIS_TRUSTED_PROXIES`, and keeping `LUNARIS_ALLOW_PRIVATE_NET` disabled unless connecting to trusted LAN models (Ollama / vLLM).

---

## Contributing & License

Issues, discussions, and pull requests are welcome! Please read [CONTRIBUTING.md](CONTRIBUTING.md) first, and report security issues privately per [SECURITY.md](SECURITY.md).

Lunaris is **100% open-source** under the **[Apache License 2.0](LICENSE)** — free for personal use, commercial deployment, modification, and white-label self-hosting, with no commercial license fees or CLA required. Please retain attribution per [NOTICE](NOTICE). Third-party notices: [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md). Brand name & logo: [TRADEMARKS.md](TRADEMARKS.md).

<div align="center">
  <br />
  If Lunaris helps you build or launch your AI platform, consider giving the repo a ⭐!
</div>
