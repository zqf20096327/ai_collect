# NV Digital Open Operator System (NVoOS)

[![PHPUnit](https://github.com/nvdigitalsolutions/mcp-ai-wpoos/actions/workflows/phpunit.yml/badge.svg?branch=alpha-working)](https://github.com/nvdigitalsolutions/mcp-ai-wpoos/actions/workflows/phpunit.yml?query=branch%3Aalpha-working)
[![codecov](https://codecov.io/gh/nvdigitalsolutions/mcp-ai-wpoos/branch/alpha-working/graph/badge.svg)](https://codecov.io/gh/nvdigitalsolutions/mcp-ai-wpoos/branch/alpha-working)
[![JavaScript Tests](https://github.com/nvdigitalsolutions/mcp-ai-wpoos/actions/workflows/javascript-tests.yml/badge.svg?branch=alpha-working)](https://github.com/nvdigitalsolutions/mcp-ai-wpoos/actions/workflows/javascript-tests.yml?query=branch%3Aalpha-working)
[![PHP Linting](https://github.com/nvdigitalsolutions/mcp-ai-wpoos/actions/workflows/php-linting.yml/badge.svg?branch=alpha-working)](https://github.com/nvdigitalsolutions/mcp-ai-wpoos/actions/workflows/php-linting.yml?query=branch%3Aalpha-working)
[![Security Checks](https://github.com/nvdigitalsolutions/mcp-ai-wpoos/actions/workflows/security.yml/badge.svg?branch=alpha-working)](https://github.com/nvdigitalsolutions/mcp-ai-wpoos/actions/workflows/security.yml?query=branch%3Aalpha-working)
[![License: GPL v3 (base plugin)](https://img.shields.io/badge/License-GPLv3-blue.svg)](LICENSING.md)
[![WordPress](https://img.shields.io/badge/WordPress-6.0%2B-blue)](https://wordpress.org/)
[![PHP](https://img.shields.io/badge/PHP-8.1%2B-purple)](https://www.php.net/)
[![Laravel runtime](https://img.shields.io/badge/Laravel-12%20%2F%20Octane%20(proprietary)-red)](lib/laravel-adapter/README.md)
[![License: MIT (lib/core)](https://img.shields.io/badge/License-MIT%20(lib%2Fcore)-yellow.svg)](LICENSING.md)
[![Patent Pending](https://img.shields.io/badge/Patent-Pending-orange.svg)](https://github.com/nvdigitalsolutions/mcp-ai-wpoos#patent-pending)
[![Documentation](https://img.shields.io/badge/Docs-Grade%20A%20(95/100)-green)](docs/history/2026/implementations/DOCUMENTATION_REVIEW_SUMMARY.md)

[![Demo NV oOS Complete](https://img.shields.io/badge/Demo_NV_oOS_Complete-Playground-blueviolet?style=for-the-badge&logo=wordpress&logoColor=white)](https://playground.wordpress.net/?blueprint-url=https://raw.githubusercontent.com/nvdigitalsolutions/mcp-ai-wpoos/alpha-working/blueprints/ollama-demo.json)

**NV oOS** is an AI assistant and **MCP server** framework with two runtimes: a **WordPress** plugin (GPL-3.0-or-later) and a **Laravel 12 / Octane** runtime (proprietary), both built on the shared MIT-licensed `lib/core` engine. It connects 19 model providers — OpenAI, Gemini, Anthropic, DeepSeek, Hugging Face, Cloudflare, OpenRouter, local Ollama, Unsloth and more — and exposes sites and apps as a Model Context Protocol JSON-RPC 2.0 endpoint (streamable HTTP + SSE).

**Version:** 1.2.38
**Release Date:** 2026-12-19

**See [§ Release History](#-release-history) for the 12 most recent releases; every older release is in the [Previous Releases table](#-previous-releases). Full detail: [CHANGELOG.md](CHANGELOG.md).**

**🆕 v1.2.38 Highlights:** **Unsloth joins as the 19th chat provider (Proposal 213)** — a local, runtime-discovered OpenAI-compatible server (API key required and never echoed, `enable_tools: false` by default, streaming, thinking mode, vision) wired through the router, model config, admin settings/AJAX, the embedded addon backend registry, Pro's inference-backend selector, `lib/core` and the Laravel/Craft/WordPress `SettingsStore` maps. **Docs Hub 0.13.0** lands knowledge-base parity (Proposal 212: app-shell routing and SEO, `llms.txt` + Docs MCP + Markdown export, privacy-first analytics/feedback, opt-in Ask AI assistant, wp-admin docs editor, opt-in GitHub PR authoring). **Graphic Editor Plus `add_logo`** gains a content-aware 25-box placement grid, busyness-driven size ladder, brand-hierarchy roles, anchor policy + whitelist, and solid-patch rescue + co-brand separation. **Media Studio 1.0.2** clears the wp.org review findings; **Vite and semver** advisories are patched (three `glob` alerts stay open in #8866). Tool count unchanged ~413 base + ~1,453 Pro (~1,866); addons 34 (Docs Hub 0.13.0, Media Studio 1.0.2); packages 28; skills 100; security classes 13; catalog 2026.12.07 (262 models, 18 catalog providers) + Unsloth as the 19th chat provider.

**MCP Specification:** 2026-07-28 (Stateless Core, Full Compliance)  
**Maintained by [NV Digital](https://nvdigitalsolutions.com/wpoos)**  
**License:** GPL-3.0-or-later for the base plugin; MIT for `lib/core`; proprietary for the Laravel runtime (`lib/laravel-adapter`, `docker/laravel`) — this is a multi-licence monorepo, see [Licensing](#-licensing)  
**Requires:** WordPress 6.0+ and PHP 8.1+ (base plugin), or Laravel 12 / Octane and PHP 8.2+ (proprietary runtime)  
**Patent Status:** Patent Pending (Application #19/410,504)  
**Documentation:** [Grade A (95/100)](docs/history/2026/implementations/DOCUMENTATION_REVIEW_SUMMARY.md) — 1,617 files across 12 directories, 108 admin screenshots, 100% feature coverage

## ⚖️ Licensing

This is a **multi-licence monorepo**, not a single GPL project. The GitHub licence
badge reflects only the root [`LICENSE`](LICENSE) — GitHub reads one file at the
repository root and cannot see per-directory licensing. **Per-file
`SPDX-License-Identifier` headers are authoritative.**

| Path | Licence | Ships to WordPress.org |
| --- | --- | --- |
| `includes/`, `assets/`, `mcp-ai-wpoos.php` | GPL-3.0-or-later | Yes |
| `addons/pro/` | Proprietary (`LicenseRef-Proprietary`) | No |
| `lib/core/`, `lib/forms-core/` | MIT (shared kernels) | No |
| `lib/laravel-adapter/`, `docker/laravel/` | Proprietary | No |
| other `addons/*` | per manifest and file headers | No |

See [`LICENSING.md`](LICENSING.md) for the full map, the authority order, and the
four boundary rules. `bash bin/check-license-boundary.sh` enforces them in CI.

## 🧱 Runtimes & Licences

| Runtime | Entry points | Licence | Distribution |
| --- | --- | --- | --- |
| **WordPress** | `mcp-ai-wpoos.php`, `includes/` | GPL-3.0-or-later | WordPress.org and GitHub Releases |
| **Laravel 12 / Octane** | `lib/laravel-adapter/`, `docker/laravel/` | Proprietary (`nvoos/laravel-adapter`) | Licensed customers via the commercial Composer repository |
| **Shared kernel** | `lib/core/` | MIT | Consumed by both runtimes through the framework-agnostic contracts |

Both runtimes expose the same MCP tools and JSON-RPC endpoint, and the
[NV oOS Gateway](https://mcp.nvoos.pro/) aggregates WordPress and Laravel
sites behind one API key.

## 🔍 For Reviewers & Auditors

> **New to this repo? Start here → [`docs/project/FOR_REVIEWERS.md`](docs/project/FOR_REVIEWERS.md)**
>
> That document answers every common question in one place: what the project is, current security posture, what's production vs experimental, PHP version requirements, AI development methodology, compliance status, and scoping advice for a limited-budget review.
>
> **Quick links for reviewers:**
> - [Addon Inventory](docs/project/ADDON_INVENTORY.md) — what each of 34 addons does and its status
> - [Security Posture](docs/operations/security/SECURITY_POSTURE.md) — current state of all 50 audit findings
> - [Compliance Traceability](docs/operations/compliance/TRACEABILITY.md) — every .org rejection reason → commit → verification command
> - [AI-Assisted Development](docs/developer/AI_ASSISTED_DEVELOPMENT.md) — methodology, transparency, and what to scrutinize
> - [Architecture Overview](docs/developer/architecture/ARCHITECTURE.md) — component diagram and data flow

## 📑 Table of Contents

### Getting Started
- [🧩 Overview](#-overview)
- [🎯 Our Mission](#-mission-modernizing-small-to-medium-business-websites)
- [🛡️ Active Security Monitoring](#-active-security-monitoring)
- [⚠️ Warranty & Safe Use](#-warranty--safe-use)
- [🏗 System Architecture](#-system-architecture)
- [🚀 Features](#-features)
- [📦 Installation](#-installation)
  - [🌱 Try It on Your PC](#-try-it-on-your-pc)
- [🔌 What You Lose Without Third-Party Plugins](#-what-you-lose-without-third-party-plugins)
- [⚙️ Configuration Checklist](#-configuration-checklist-action-items)
- [📚 Documentation](#-documentation)

### Core Functionality
- [🧠 Memory & Tool Stack Overview](#-memory--tool-stack-overview)
- [🛠 Built-in tools & automations](#-built-in-tools--automations)
- [🗨️ Front-end chat surfaces](#-front-end-chat-surfaces)
- [💬 Frontend Shortcode](#-frontend-shortcode)

### Addons & Extensions

- [🏗 System Architecture (covers addon ecosystem)](#-system-architecture)

### Orchestration & AI Features

- [🏗 System Architecture (covers orchestration, harnessing, MCP servers, memory bridge)](#-system-architecture)

### AI Providers & Integration
- [🧠 Language Model Providers](#-language-model-providers-openai-gemini-anthropic-baseten-deepseek-openrouter-kimi-digitalocean-nvidia-nim-ollama-lm-studio-hugging-face-cloudflare)
- [🧱 ChatKit Integration](#-chatkit-integration)
- [🌐 Crawl4AI Integration](#-crawl4ai-integration)
- [📡 Job Notification System](#-job-notification-system)
- [🧊 Elementor Widgets](#-elementor-widgets)

### Performance & Optimization
- [⚡ Message Bundling](#-message-bundling)
- [🎯 Agentic Loop Token Management](#-agentic-loop-token-management)
- [🔄 Chat Performance Optimizations](#-chat-performance-optimizations)
- [🌐 Mesh Compute Routing](#-mesh-compute-routing)
- [🔗 Federation & Discovery System](#-federation--discovery-system)

### Remote MCP Setup
- [🔒 MCP Server Authentication](#-mcp-server-authentication)
- [🌐 Connecting Remote MCP Clients](#-connecting-remote-mcp-clients)
- [🛰 REST API Endpoints](#-rest-api-endpoints)
- [🌊 SSE Streaming Support](#-sse-streaming-support)
- [📝 MCP JSON-RPC 2.0 Endpoint](#-mcp-json-rpc-20-endpoint)
- [🔑 Assistant API Credentials](#-assistant-api-credentials)
- [🎫 Token Management UI](#-token-management-ui)

### Assistant Management
- [🛠 Assistant Editor Overview](#-assistant-editor-overview)
- [📊 Assistant Storage: CPT vs CCT](#-assistant-storage-cpt-vs-cct)
- [⚡ Assistant Tool Shortcuts](#-assistant-tool-shortcuts)
- [🧠 Agent Skills](#-agent-skills)
- [👔 Professional & Team Layers](#-professional--team-layers)
- [🧵 REST Chat Payloads & Attachments](#-rest-chat-payloads--attachments)

### Development
- [🐳 Local Development with Docker](#-local-development-with-docker)
- [🧑‍💻 Development Tooling](#-development-tooling)
- [📦 NPM Packages](#-npm-packages)
- [🧪 Testing & QA](#-testing--qa)
- [🧩 Hooks & Filters](#-hooks--filters)
- [🧰 WP-CLI Commands](#-wp-cli-commands)

### Reference
- [🔐 JetEngine Capability Reference](#-jetengine-capability-reference)
- [🛰 JetEngine REST API Reference](#-jetengine-rest-api-reference)
- [🧮 Usage Tracking](#-usage-tracking)
- [🧷 Attachment MIME Controls](#-attachment-mime-controls)
- [🧾 Logging](#-logging)
- [🧾 JetEngine REST Endpoint Report Helper](#-jetengine-rest-endpoint-report-helper)
- [🔌 Optional Tools & Dependencies](#-optional-tools--dependencies)
- [✅ Manual QA Scenarios](#-manual-qa-scenarios)

### Changelog
- [📜 Release History](#-release-history)
- [📋 Previous Releases](#-previous-releases)

### Sponsor & Support
- [❤️ Sponsor & Support](#-sponsor--support)

---

## 🗺 Repository Map

| Directory | Purpose |
|-----------|---------|
| `includes/` | Core plugin classes — admin, assistants, tools, services, REST, security (13 infrastructure classes), providers (19 chat providers), harness, data, markup, measurement, skills, professions, teams, slash-commands, A2A/ACP protocols, federation, elementor, blocks, crawler, integrations |
| `lib/core/` | Framework-agnostic AI orchestration engine (nvoos/core): 32 domain contracts, 21 WordPress adapters, ChatOrchestrator, ProviderRouter, ToolRegistry, SkillRegistry — PHP 8.1+ |
| `addons/` | 34 installable addons (Pro, Chat SPA, Docs Hub, SaaS Controller, Cloud Worker, Cloudways Dashboard, Toolkit Shell, Canvas, Canvas Toolkit, Document Editor, Media Studio, Media Worker, Graphify, Comic Reader, NV oOS Astro Bridge, NV oOS WiFi, NV oOS MCP Tool Pack, Fleet Operator, Algorave, Cornerstone3D, Design System, Embedded, Fantasy Football, LibreChat, Schedule Anything Platform, Schedule Anything SPA, Tenant Router, Page Agent, Checkout API, mcp-wordpress-gateway, ChatGPT Plugin, ChatGPT Gateway Plugin, MCP Gateway, Claude Gateway Plugin) |
| `assets/` | Frontend JS/CSS, images, CSV templates, examples |
| `.agents/skills/` | 100 coding-time agent skills for Zed editor (20 wp-* WordPress plugin development patterns + 36 design-* skills incl. design-figma-to-elementor + 10 astro-* skills (astro-best-practices, astro-create-component, astro-content-collection, astro-add-integration, astro-docs-lookup, astro-migrate, astro-developer, astro-code-review, astro-triage, astro-writing-comments) + mcp-ai-wpoos-plugin operational guide + mcp-ai-wpoos-public-chat-bubble public-bubble hardening guide + mcp-ai-wpoos-test-suite repair guide + mcp-ai-wpoos-updates maintenance guide + mcp-ai-wpoos-wporg-submission wp.org readiness guide + mcp-ai-wpoos-ecosystem-port port-loop guide + mcp-ai-wpoos-assistant-portability export/import guide + mcp-ai-wpoos-playground-demos Playground demo blueprint guide + mcp-ai-wpoos-dependabot-loop alert-triage guide + mcp-ai-wpoos-toolkit-audit per-toolkit hardening audit guide + mcp-ai-wpoos-toolkit-creation new-Pro-toolkit creation guide + mcp-ai-wpoos-toolkit-universalisation single-tenant→universal rework guide + mcp-ai-wpoos-toolkit-ingestion open-format data-ingestion playbook + mcp-ai-wpoos-spa-ui SPA UI stack & testing guide + mcp-ai-wpoos-spa-rest-contract console REST contract audit guide + mcp-ai-wpoos-checkout-integration purchase-flow client guide + mcp-ai-wpoos-content-graph-spa Content Graph explorer ↔ SPA port & auth guide + mcp-ai-wpoos-model-foundry corpus-foundry fine-tuning guide + mcp-ai-wpoos-dictation-app companion-app build/engines/verification guide + mcp-ai-wpoos-qb-desktop QuickBooks Desktop MCP ops guide + mcp-ai-schedule-anything-ops Schedule Anything SaaS ops guide + mcp-ai-artcraft-ops ArtCraft MCP operational guide + mcp-ai-wpoos-astro-storefront Astro storefront & bridge ops guide + mcp-ai-wpoos-astro-forge Astro Forge WP→Astro generator guide + mcp-ai-sdk-v2-server-ops MCP SDK v2 dual-era server ops guide + mcp-ai-wpoos-gateway-ops MCP Gateway (mcp.nvoos.pro) ops & registry-submission guide + mcp-ai-wpoos-service-exchange expert-deployment guide + mcp-ai-wpoos-git-ops repo git/PR workflow guide + nvoos-forge-deploy Velocity deploy & mirror-branch ops guide + mcp-ai-frappe-flow-provider Frappe Flow/LiteLLM provider integration guide + frappe-bench-validation Frappe bench validation & hardening guide + mcp-ai-wpoos-polyglot-boundary polyglot boundary doctrine guide + flowhub-order-ahead Flowhub Order Ahead API guide) |
| `.bmad/` | 6 BMAD workflow agent YAML definitions + team composition config |
| `.context/` | Subsystem context files (10 topics + 5 templates) for agent session loading |
| `plugins/` | Standalone plugins: NVOOS Content Graph, NVOOS Content Graph AI, NVOOS Content Graph AI Platform, NVOOS Forge Bridge (0.8.0) |
| `packages/` | 28 NPM packages under `@nvdigitalsolutions` scope (includes the `nvoos-mcp-bridge` MCP relay and the `nvoos-acp` ACP stdio adapter) |
| `src/` | TMA (Telegram Mini App) builders + workflow builder source |
| `shared/` | Shared source code across builds |
| `core/` | Standalone "core" distribution (`mcp-ai-wpoos-core.php`) |
| `config/` | Site blueprints |
| `examples/` | Agent and workflow example code |
| `extensions/` | Hermes WebUI dashboard extensions (fleet monitoring/control plane, backup-download, external-app-tab, mcp-tool-shortcuts) |
| `tests/` | PHPUnit test suite |
| `docs/` | Comprehensive documentation (~1,600 files across 12 directories) |
| `bin/` | Development and deployment scripts |
| `docker/` | Docker Compose configuration |
| `languages/` | Translation files (.pot/.po/.mo) |
| `patches/` | Dependency patches |
| `.github/` | CI/CD workflows (~30 pipelines), custom agents, Copilot instructions |

---

## 🧩 Overview

Real-time AI Orchestration Toolkit / Harness for **WordPress and Laravel** — **NV oOS** is a modular AI framework (Object-Oriented System) that connects your site's or app's data with 19 language-model providers: OpenAI, Gemini, Anthropic, DeepSeek, OpenRouter, Baseten, Kimi (Moonshot), Z.AI (GLM), DigitalOcean, NVIDIA NIM, Cloudflare Worker AI, Azure, Ollama, LM Studio, Unsloth, Hugging Face, and TypeSafe Jev (decision-only), plus local WebLLM and embedded engines. The same `lib/core` engine powers the **GPL-3.0-or-later WordPress plugin** and the **proprietary Laravel 12 / Octane runtime** (`lib/laravel-adapter`, `docker/laravel`), and both expose the same MCP surface. It allows you to create and manage AI Assistants that can interact with users, access site or application data, and perform custom tool functions.

### ✨ What's New at a Glance (v1.2.38)

- 🦥 **Unsloth local AI provider (Proposal 213, #9037).** A local, runtime-discovered OpenAI-compatible server joins as the **19th chat provider**: required API key stored encrypted and never echoed (`has_key` only), `/v1` endpoint normalisation, SSE streaming, thinking mode (`auto`/`on`/`off`), vision and model listing with `loaded` metadata; the client always sends `enable_tools: false`. Registered across the router, model config provider slugs, cost calculator, logprob extractor, rate limits, diagnostics/onboarding probes, CLI, REST, admin settings + AJAX, the embedded addon backend registry (Unsloth → server-side llama.cpp → WebLLM), the Pro inference-backend selector, `lib/core` (`UnslothClient`) and the Laravel/Craft/WordPress `SettingsStore` maps, `docs/features/ai-providers/unsloth/` and `providers__unsloth` catalogue keys.
- 📚 **Docs Hub 0.13.0 — knowledge-base parity (Proposal 212, #9039).** `addons/docs-hub` moves 0.5.3 → 0.13.0: app-shell routing with server-rendered HTML, sitemap/SEO/JSON-LD and Markdown alternates, `llms.txt` + Markdown export + Docs MCP server + skill bundle, search 2.0, privacy-first analytics and feedback with a WP-admin Insights screen, an opt-in "Ask AI" assistant with citations, a wp-admin docs editor (frontmatter, lint, preview, revisions, media, audit log, privacy export; `nvoos_docs_edit`), and opt-in GitHub PR authoring (never auto-merges, separate write token).
- 🎨 **Graphic Editor Plus `add_logo` placement engine (#9029/#9031/#9032/#9033/#9035).** A content-aware 25-box candidate grid with vision priors and custom anchors, a busyness-driven size ladder (collision ≤ 10%, busyness ≤ 4.5/10, WCAG 4.5:1 preferred / 3:1 floor), brand-hierarchy `logo_role` (`primary`/`secondary`), an anchor policy plus `logo_allowed_anchors` whitelist, and solid-patch rescue with `logo_avoid_boxes` co-brand separation.
- 🛠 **Media Studio 1.0.2 wp.org review fixes (#9036).** `convert_format()` uniquifies destinations with `wp_unique_filename()`, `gd_resize()` uses `get_temp_dir()` + `wp_unique_filename()`, canvas export authorizes referenced attachments and the provenance manifest is user-scoped; the rebuilt 32-file ZIP ships with the pass recorded in the wp.org-submission skill references.
- 🛡 **Vite and semver advisories cleared (#9038).** Vite to 8.2.6 / 8.3.8 / 7.3.8 / 6.4.6 across the affected trees and per-major semver override floors in 21 npm trees plus the vendored sharp copy; the three `glob@7.2.3` alerts stay open deliberately (#8866).
- 🧪 **Flowhub test isolation, CLI stub and Velocity sync preflight (#9030/#9034).** The Velocity sync gate output now guards every step with a token preflight that names the failing token and expiry (owner must re-mint both Funiq PATs), Flowhub order suites clear their tables/options in `tearDown()` with `self::commit_transaction()`, and the Pro CLI test shares `tests/fixtures/flowhub/wp-cli-stub.php`.
- 📈 **Versioning** — **1.2.38**; tool count unchanged **~413 base + ~1,453 Pro (~1,866 total)**; addons **34** (Docs Hub 0.13.0, Media Studio 1.0.2); packages **28**; skills **100**; security classes **13**; base REST controllers **37**; model catalog **2026.12.07** (262 models / 18 catalog providers) plus **Unsloth** as the 19th chat provider.

### 🎯 Mission: Modernizing Small to Medium Business Websites

**NV oOS** is specifically designed to help **small to medium-sized businesses** fast-track their outdated, stale, or insecure company websites to modern technology standards—**without the need to add yet another wrapper around API calls**. Instead, we're trying to **peel back decades of API wrappers with the help of AI**, providing:

- **Direct AI Integration** - No middleware required. Connect directly to OpenAI, Gemini, Anthropic, Hugging Face, Cloudflare Worker AI, Ollama, LM Studio, OpenRouter, and DeepSeek without custom development
- **Security-First Architecture** - Built-in protection against nefarious usage with active monitoring and prevention systems
- **Enterprise-Grade Features** - Access to capabilities typically requiring expensive custom development
- **Compliance & Audit Tools** - Comprehensive logging, rate limiting, and usage tracking built-in
- **Zero Technical Debt** - Modern codebase following WordPress standards, ready for current technology stacks

### 🛡 Active Security Monitoring

**NV oOS actively prevents and monitors against nefarious behavior**. The plugin includes:

- **Nefarious Usage Monitor** - Real-time detection of suspicious patterns and automatic emergency shutdown capabilities【F:includes/class-wp-mcp-ai-nefarious-usage-monitor.php†L1-L676】
- **Root Security Key** - Optional emergency authentication layer to prevent unauthorized reactivation after security incidents【F:docs/features/security/root-security-key.md†L1-L511】
- **Granular Capability Controls** - Every tool and API endpoint enforces WordPress capabilities to prevent unauthorized access
- **Rate Limiting** - Built-in protection against abuse with configurable limits per user, model, and time period
- **Comprehensive Audit Logging** - Track all API calls, tool executions, and security events for compliance and forensic analysis
- **Input Sanitization & Output Escaping** - All user input sanitized, all output escaped following WordPress security best practices

**This is not a tool for circumventing security or promoting bad practices.** Every feature is designed with security, transparency, and responsible AI usage as core principles. The plugin actively works to stop and prevent misuse before it happens.

**Latest audit:** See [`docs/operations/compliance/SECURITY_AUDIT_2026_04.md`](docs/operations/compliance/SECURITY_AUDIT_2026_04.md) — the published summary of the April 2026 security & compliance code review (no Critical findings; 5 High items, 3 Fixed and 2 Partially Fixed). Full deliverables under [`docs/project/audits/2026-04/`](docs/project/audits/2026-04/).

**WordPress.org compliance hardening (May 9, 2026):** [`docs/operations/compliance/WORDPRESS_ORG_COMPLIANCE_2026_05_09.md`](docs/operations/compliance/WORDPRESS_ORG_COMPLIANCE_2026_05_09.md) — findings B3, B8, B10, B13, and production vendor remap all resolved.

### ⚠ Warranty & Safe Use

> **We make every effort to keep NV oOS safe and secure — but by design, it can be destructive and resource-intensive when not properly configured.**

NV oOS grants AI assistants access to powerful WordPress operations. The same capability that automates real work can cause irreversible harm if misconfigured:

- **Destructive tools** — bulk content deletion, user management, file writes, mass email, WP-CLI, direct database operations
- **API billing exposure** — uncapped AI provider calls can exhaust quotas and trigger unexpected charges
- **Server resource exhaustion** — concurrent agentic loops and SSE streams can saturate CPU/memory on shared hosting

**Before going live:** test on staging, take verified backups, apply least-privilege tool permissions, enable rate limiting, and review the system prompt of every public-facing assistant.

📄 **Full details:** [`WARRANTY.md`](WARRANTY.md) — security commitment, "AS IS" disclaimer, destructive-operations table, resource-consumption guide, and mitigation checklist aligned with OWASP, NIST SP 800-53, ISO/IEC 27001, and the WordPress Plugin Developer Handbook.

## Patent Pending

**NV oOS is the subject of a pending patent application** for its novel **System and Method for Dynamic AI Orchestration Layer with Real-Time Capability Gating and Resource Budgeting**.

**Application Number:** 19/410,504

The patent covers NV oOS's innovative approach to implementing sophisticated AI orchestration in WordPress's request-based PHP architecture—a platform not designed for real-time streaming, asynchronous operations, or persistent state management. This technical achievement enables enterprise-grade AI capabilities on WordPress by recreating event-driven behavior within PHP's synchronous execution model.

**Key Innovations Covered:**
- Dynamic resource budget allocation during streaming operations
- Capability-based access control for AI tool execution
- Registry-state-based scheduling in stateless environments
- Metrics-driven budget adjustment for real-time optimization
- Persistent-behavior illusion in request-based architectures

The orchestration layer makes NV oOS unique in the WordPress ecosystem by solving fundamental architectural limitations that prevent traditional WordPress plugins from supporting advanced AI features. See the [System Architecture](#-system-architecture) section below for technical details on how these innovations work together.

## 🏗 System Architecture

NV oOS implements a comprehensive orchestration layer for managing AI operations during real-time streaming events. The system architecture comprises:

- **19 language-model providers** — OpenAI, Gemini, Anthropic, DeepSeek, OpenRouter, Baseten, Kimi (Moonshot), Z.AI (GLM), DigitalOcean, NVIDIA NIM, Cloudflare Worker AI, Azure, Ollama, LM Studio, Unsloth, Hugging Face, TypeSafe Jev (decision-only), plus local WebLLM + embedded engines
- **~1,866 tool classes** (~413 base + ~1,453 Pro; live count via `WP_MCP_AI_Tool_Registry::get_tools()` is authoritative) registered through a singleton Tool Registry
- **37 REST controllers** (17 base + 20 pro) under the `mcp-ai/v1` namespace
- **64 service classes** powering orchestration, budgets, and workflows
- **5 authentication methods** — WordPress nonce, assistant credentials, mesh keys, Auth0 JWT, guest tokens
- **Toolkit MCP servers** — per-toolkit JSON-RPC 2.0 servers exposed under `/wp-json/mcp-ai-pro/v1/mcp/{slug}`; discoverable at `/.well-known/mcp`
- **8 inline-async-tick consumers** — cooperative tick-lock pattern eliminates WP-Cron startup latency for background jobs (transcript mining, async tool executor, SaaS Apply, Crawl4AI, Docs Hub rebuild, Graphify reindex, Harness eval, Gemini Veo polling)
- **7 LLM Harness layers (+ 1 Pro)** — opt-in epistemic layers A–H activated per-assistant via the **LLM Harness** metabox
- **Orchestration Phases 1–7** — HITL approval queue, prompt-injection detector, structured output, OTel exporter, DAG builder, durable runs, triggers/webhooks, sub-agents

> **📖 For a detailed explanation of how NV oOS extends standard SSE and MCP protocols with novel orchestration features, see [ORCHESTRATION-LAYER-ARCHITECTURE.md](docs/developer/architecture/orchestration/ORCHESTRATION-LAYER-ARCHITECTURE.md)**

### Core Orchestration Layer: Overcoming PHP's Limitations

**Critical Context:** Most real-time AI streaming systems are built with Node.js, Python FastAPI, or Go — platforms designed for asynchronous, event-driven operations. These platforms natively support:
- Long-lived connections and persistent state
- Non-blocking I/O and parallel execution
- Event loops and asynchronous callbacks
- WebSocket protocols and SSE streaming

**NV oOS achieves the same capabilities in PHP/WordPress** — an environment fundamentally not designed for these patterns — through a sophisticated **orchestration layer** that creates a "persistent-behavior illusion":

1. **Real-Time Budget Enforcement** - Monitors token/memory usage during streaming, prevents exhaustion through predictive allocation
2. **Capability-Based Tool Gating** - WordPress role-based access control for AI tool execution  
3. **Predictive Optimization** - Analyzes usage patterns to prevent resource overruns before they occur
4. **Distributed Orchestration** - Multi-provider support with policy-aware routing
5. **Auditability & Compliance** - Complete governance layer with logging and rate limiting
6. **Cron-Based Task Orchestration** - Extends orchestration to async operations with budget inheritance

### Multi-Agent Orchestration Enhancement (DeepSeek V4-Inspired)

**Added:** January 2026 (v1.1.0)

Building upon the core orchestration layer, NV oOS now includes a **sophisticated multi-agent coordination framework** inspired by DeepSeek V4's orchestration patterns:

**Key Components:**
- **Agent Role System** - Four specialized roles (Planner, Executor, Critic, Specialist) with role-specific capabilities
- **Team Composition** - Automated team assembly based on task requirements and profession expertise
- **Coordinated Workflows** - Multi-step workflows with agent delegation, result aggregation, and validation
- **Team CPT Integration** - Persistent team configurations with orchestration modes (single/sequential/parallel/swarm)
- **Profession-Based Discovery** - 296 professions auto-assigned agent roles via intelligent seeding across 17 knowledge bases

**Example Multi-Agent Workflow:**
```php
// 1. Compose research team (planner + executors + critic)
$orchestrator = new WP_MCP_AI_Agent_Team_Orchestrator();
$team = $orchestrator->compose_team( array( 'task_type' => 'research' ) );

// 2. Execute coordinated workflow
// Planner decomposes task → Executors research subtasks → 
// Communication service aggregates → Critic validates quality
$result = $orchestrator->execute_team_workflow( $team, $task, $context );
```

**Documentation:**
- See [Multi-Agent Orchestration](docs/developer/architecture/orchestration/ORCHESTRATION-LAYER-ARCHITECTURE.md#-6-multi-agent-orchestration-deepseek-v4-inspired-enhancement) for complete technical details
- See [DEEPSEEK-V4-README.md](docs/reference/models/DEEPSEEK-V4-README.md) for documentation suite overview  
- See [DEEPSEEK-V4-USAGE-GUIDE.md](docs/reference/models/DEEPSEEK-V4-USAGE-GUIDE.md) for practical examples

### Why This Architecture Is Novel: Overcoming PHP's Limitations
- Event loops and background workers

**PHP/WordPress, by contrast, is fundamentally request-based:**
- Every HTTP request spawns a new process that dies after responding
- I/O operations block execution
- No persistent memory between requests
- No native event loop or async coordination

**NV oOS solves this** by implementing an orchestration layer that creates a "persistent-behavior illusion" — effectively **recreating Node.js's event loop behavior within WordPress's synchronous, request-based architecture**. This architectural compensation is the system's core technical innovation:

| PHP Limitation | NV oOS Solution |
|----------------|-----------------|
| No persistent state | Registry & policy engine maintain state via database/cache |
| No event loop | Cron Manager extends orchestration across time-shifted operations |
| Blocking I/O | Predictive budget allocator prevents blocking operations |
| Request-based lifecycle | SSE controller implements streaming within request boundaries |
| No background workers | WordPress cron system simulates async job processing |

This makes NV oOS patent-worthy as a **technical workaround** — it achieves sophisticated AI orchestration in an environment specifically not designed for such patterns. See [ORCHESTRATION-LAYER-ARCHITECTURE.md](docs/developer/architecture/orchestration/ORCHESTRATION-LAYER-ARCHITECTURE.md) for the complete technical analysis.

### Computer-Implemented Resource Management

The system operates as a computer-implemented method executing on a processor with memory, performing:

1. **Dynamic Resource Budget Allocation**: The orchestration layer dynamically allocates token and memory budgets to tool execution requests based on real-time system capacity and operation requirements. The `WP_MCP_AI_Resource_Manager` continuously monitors server resources (PHP memory limits, execution time constraints) and automatically adjusts operational parameters.

2. **Capability-Based Access Control**: Tool execution endpoints enforce granular capability-based access controls. Each tool in the registry declares required WordPress capabilities, and the REST API controller validates user permissions before allowing execution. This ensures secure, policy-driven access to all operations.

3. **Registry-State-Based Scheduling**: The `WP_MCP_AI_Tool_Registry` maintains tool availability state and schedules execution based on policy constraints. Tools are loaded conditionally based on dependency availability, and execution is scheduled according to assistant configuration and user permissions.

4. **Metrics-Driven Budget Adjustment**: The system continuously monitors execution metrics (memory usage, API response times, token consumption) and adjusts resource budgets in response to prevent resource exhaustion and reduce latency. The `WP_MCP_AI_Token_Budget_Manager` implements safety margins and dynamic chunking to prevent API limit overruns.

### System Components

The system comprises a processor and memory storing instructions that:
- Monitor real-time resource availability through PHP runtime introspection
- Enforce capability checks at REST endpoint boundaries
- Schedule tool execution through a centralized registry
- Adjust token and memory budgets based on detected system metrics
- Maintain operation logs for audit and optimization

This architecture is embodied in non-transitory computer-readable media (PHP source files) that, when executed by a web server processor, cause the system to perform the complete resource management workflow. The implementation prioritizes stability, security, and efficient resource utilization across diverse hosting environments.

### Symfony Process Integration (December 2025)

NV oOS Pro addon integrates the Symfony Process component for secure external command execution. This modern framework replaces direct `exec()` calls in 6 Pro tools and 2 supporting services, providing:

- **Enhanced Security**: Proper argument escaping and command validation
- **Timeout Management**: Configurable timeouts with graceful handling
- **Better Error Handling**: Comprehensive exception catching and WordPress-friendly error reporting
- **Process Control**: Real-time output streaming and cancellation support

**Migrated Tools & Services:**
- FFmpeg operations (video frame extraction, metadata reading)
- Python rembg (background removal)
- WP-CLI execution
- Meta AI Jukebox (music generation)
- Supporting services for video and audio processing

The Process Service (`WP_MCP_AI_Process_Service`) provides WordPress-friendly wrappers with WP_Error integration, making external process execution consistent with WordPress coding standards.【F:includes/services/class-wp-mcp-ai-process-service.php†L1-L220】【F:docs/history/2025/implementations/symfony-phases/SYMFONY_PHASE2B_PROCESS_INTEGRATION.md†L1-L100】

---

## 📜 Release History

<!-- Maintenance rule: this section keeps the 12 most recent releases in full. When a new release lands, add it here, demote the oldest entry into a one-line row of the Previous Releases table, and let CHANGELOG.md remain the complete per-release record. -->

> The 12 most recent releases are documented in full below. Every older release has a one-line summary in the [Previous Releases](#-previous-releases) table, and complete per-release detail lives in **[CHANGELOG.md](CHANGELOG.md)**.

### v1.2.38 — December 19, 2026

#### Unsloth Local AI Provider, Docs Hub 0.13.0 & Graphic Editor Placement Engine

- 🦥 **Unsloth joins as the 19th chat provider (Proposal 213, #9037).** A local, runtime-discovered OpenAI-compatible server (Unsloth Desktop / Studio / `unsloth run`) with a **required API key** (`sk-unsloth-…`, stored encrypted and never echoed — AJAX exposes `has_key` only), `/v1` endpoint normalisation (default `http://localhost:8888/v1`), SSE streaming, thinking mode (`auto`/`on`/`off`), vision and `GET /v1/models` listing with `loaded` metadata. The client always sends `enable_tools: false` and never emits `enabled_tools`/`session_id`. Registered across the language model router, model config provider slugs, cost calculator, logprob extractor, integrity verifier, rate limits, diagnostics and onboarding probes, CLI, REST, assistant/provider dropdowns, admin settings + AJAX, the embedded addon backend registry (order Unsloth → server-side llama.cpp → WebLLM), the Pro inference-backend selector and status card, `lib/core` (`UnslothClient`, `applyProviderPayloadOptions()` hook, router alias) and the Laravel/Craft/WordPress `SettingsStore` maps; `providers__unsloth` joins the Laravel settings catalogue and `coverage.json`.
- 📚 **Docs Hub 0.13.0 — knowledge-base parity (Proposal 212, #9039).** `addons/docs-hub` moves 0.5.3 → 0.13.0 across Phases 0–6.5: locked viewport app shell with pane-only scroll and the NDS token bridge, route mode with server-rendered HTML, sitemap/SEO/JSON-LD and Markdown alternates; `llms.txt`, Markdown export, a Docs MCP server and skill bundle, search 2.0 query expansion; privacy-first analytics and feedback with a WP-admin Insights screen; an opt-in "Ask AI" assistant with citations (nvoos / BYOK providers); a wp-admin docs editor with frontmatter, lint, preview, revisions, media, edit audit log and privacy export (`nvoos_docs_edit`); and opt-in GitHub PR authoring (branch → commit → pull request, never auto-merges, separate write token, off by default). Header now `Requires PHP: 7.4`.
- 🎨 **Graphic Editor Plus `add_logo` placement engine (#9029/#9031/#9032/#9033/#9035).** A content-aware 25-box candidate grid with vision priors and custom anchors (`logo_anchor`), a busyness-driven size ladder (collision ≤ 10%, busyness ≤ 4.5/10, WCAG 4.5:1 preferred / 3:1 floor; `logo_size_ladder`), brand-hierarchy `logo_role` (`primary`/`secondary`), an anchor policy plus `logo_allowed_anchors` whitelist, and solid-patch rescue with `logo_avoid_boxes` co-brand separation; result fields report `scale_reason`, `scale_ladder`, `anchor_policy`, `background` and `separation`.
- 🛠 **Media Studio 1.0.2 wp.org review fixes (#9036).** `convert_format()` uniquifies its destination with `wp_unique_filename()`, `gd_resize()` replaces the admin-only `wp_tempnam()` path, canvas export authorizes `references[]` alongside `layers[]` and the provenance manifest is user-scoped; `build/nvoos-media-studio-v1.0.2.zip` rebuilt (32 files) and the pass recorded in the wp.org-submission skill references.
- 🛡 **Vite and semver advisories cleared (#9038).** Vite to 8.2.6 (10 trees), 8.3.8 (2 examples), 7.3.8 (astro-bridge override) and 6.4.6 (3 proactive); per-major semver override floors in 21 npm trees and the vendored sharp copy to 7.8.6. The three `glob@7.2.3` alerts stay open deliberately (#8866).
- 🧪 **Flowhub test isolation, CLI stub and Velocity sync preflight (#9030/#9034).** The Velocity sync gate's `ready` output guards every downstream step, a token preflight names the failing token/status/expiry (owner must re-mint `NVOOS_FUNIQ_PWA_READ_TOKEN` and `NVOOS_FUNIQ_VELOCITY_REPO_TOKEN`), Flowhub order suites clean up with `self::commit_transaction()`, and the Pro CLI test shares `tests/fixtures/flowhub/wp-cli-stub.php`.
- 📦 **Versioning** — bumped to 1.2.38. Tool count unchanged: ~413 base + ~1,453 Pro (~1,866). Chat providers **18 → 19** (Unsloth); model catalog 2026.12.07 unchanged (262 models, 18 catalog providers). Addons **34** (Docs Hub 0.13.0, Media Studio 1.0.2); packages **28**; coding-time skills **100**; security classes **13**; base REST controllers **37**. Three in-window `@since 1.0.0` tags in the new Unsloth base files corrected to 1.2.38. Stale 1.2.36 build ZIPs (30 files) and the superseded `nvoos-docs-hub-v0.5.3.zip` removed; 1.2.37 stays as the fallback.

### v1.2.37 — December 17, 2026

#### Robotics Training, Flowhub Order Ahead, Durable ACP Sessions & Gateway 0.5.1

- 🤖 **Robotics Training Pro Toolkit (Proposal 210, #9022/#9023).** **24 `robotics_*` tools** gated by `enable_robotics_training_toolkit`: **Team Academy** (programmes, tracks, lessons, consent-gated trainees with minimal PII, sessions, checkoffs, code reviews, deterministic progress/next-task logic, reports, quiz delegation, certificates and an 11-lesson controls curriculum seed) and **Robot Companion** (`enable_robot_companion`; strictly off-robot, read-only pit assistant over exported AdvantageScope/Driver Station/SysId data via `mcp_ai_rt_run` + import/list/summarize/compare/pit-report, never on the roboRIO, no NetworkTables writes, not in-match). Docs add the 2026 FRC Game Manual (REBUILT, TU22) citations and the gated Phase B4a/B4b sketch.
- 🛒 **Flowhub Order Ahead toolkit (Proposal 211, #9024/#9025).** OAuth2/Auth0 client credentials, US-egress-aware transport, payload builder, order store/service/settings/scheduler and a signed replay-safe postback REST controller; **five tools** (`flowhub_orders`, `flowhub_order_status`, `flowhub_order_create`, `flowhub_customer_lookup`, `flowhub_customer_sync`), WP-CLI `flowhub auth test` + `order create|status|list|sync|reconcile|retry`, admin settings, and logger redaction of `key` headers and `access_token` previews. #9025 fixes empty-credential migration/shadowing and test isolation.
- 🔐 **Durable ACP sessions and transcript projection (Proposal 209, #9015/#9016).** WordPress stores ACP sessions in `{prefix}mcp_ai_acp_sessions` (30-day TTL, lazy expiry, transient migration, stable `iss`/`sub` bearer principals) and projects allowlisted rows into the JetEngine `ai_chat_transcripts` CCT with an hourly reconcile cron, `wp mcp-ai acp reconcile` and privacy export/erase; Laravel adds `nvoos_acp_sessions`, `DatabaseAcpSessionStore`, `TranscriptAcpSessionProjector` and the `nvoos:reconcile-acp-projections` / `nvoos:prune-acp-sessions` commands. `@nvdigitalsolutions/nvoos-acp` ships 0.1.3 (OIDC trusted publishing, registry icon, bare client commands, parallel connect with a 15 s timeout, non-stdio servers skipped).
- 🛡 **MCP Gateway 0.5.1 and Claude Gateway Plugin 0.1.4 (#9012, #9017–#9020).** Gateway 0.5.0 adds `GATEWAY_OAUTH_USER_SITES` / `GATEWAY_OAUTH_USER_SITE_CLAIM` per-user site binding, the `GATEWAY_OAUTH_PUBLIC_SITES` advertised-reach allowlist and a `title` on every `tools/list` entry; 0.5.1 rewrites the `GET /` landing page OAuth-first and isolates the sandbox key. Claude Gateway Plugin 0.1.4 scrubs the directory text-scan triggers, now enforced by `bin/validate-claude-plugin.mjs`.
- 🎨 **Vision-aware logo placement in Graphic Editor Plus (#9027).** `add_logo` defaults to `logo_position: auto` with vision-backed corner selection (GD/Imagick heuristic fallback), 10%/12% safe-zone insets, a duplicate-logo guard (`logo_duplicate_check`), `logo_scale: 0.10`, richer result fields and two new filters.
- 📜 **Source-available licensing and third-party notices (#9021).** Proprietary licence files align on a source-available statement; the Complete Console ships a self-contained `LICENSE.txt` and generated `THIRD_PARTY_NOTICES.md`; the Pro SPA Vite licence claim is corrected to `LicenseRef-Proprietary`.
- 📦 **Versioning** — bumped to 1.2.37. Tool count **+29 Pro**: ~413 base + ~1,453 Pro (~1,866); addons **34** (MCP Gateway 0.5.1, Claude Gateway Plugin 0.1.4; Media Studio 1.0.1 clean wp.org ZIP rebuilt); packages **28** (`nvoos-acp` 0.1.3); coding-time skills **100** (new `flowhub-order-ahead`); security classes **13**; base REST controllers **37**; model catalog **2026.12.07** unchanged (262 models, 18 providers). Sub-projects: Content Graph 1.0.12 → 1.0.13 (Related Content fix). Stale 1.2.35 build ZIPs removed (30 files) plus the superseded `nvoos-content-graph-v1.0.12.zip`; 1.2.36 stays as the fallback. Also: Media Studio PCP matrix + `.distignore`-honouring ZIP build, release-403 workflow fix, Velocity persistent-storage docs.

### v1.2.36 — December 14, 2026

#### ACP Registry Agent, Lazy Bootstrap Autoload & Gateway 0.4.0

- 🤖 **ACP v1 registry agent and dual-host bridge (#8990).** New MIT, zero-dependency stdio adapter `@nvdigitalsolutions/nvoos-acp` 0.1.0 (registry id `nv-oos`) lets Zed, JetBrains and any Agent Client Protocol client drive an NV oOS assistant on WordPress or Laravel; `--setup`/`--check` configure and verify a profile, and only local **stdio** client `mcpServers` are accepted. The ACP protocol, session lifecycle, chat bridge, content/tool-call mapping and approval broker move into `lib/core` (`Application/Acp/`, `AcpPrincipal`, four contracts) behind host-owned session/permission stores and emitters. WordPress mounts `/wp-json/mcp-ai/v1/acp` (unary JSON-RPC), `/acp/prompt` (SSE `update`/`permission`/`done`/`error`), `/acp/permission`, reserved `/acp/tool-result` (404) and deprecated `/acp/sse` (410) behind `enable_acp_server` (404 when off; PHP 8.2+ and `lib/core` required; guest tokens rejected). `acp_require_approval` prompts for policy-`ask` calls and fails closed on 120 s timeout, cancellation or disconnect. Laravel mirrors `/api/v1/acp*` with `throttle:acp`, `scope:estate,assistant` and `EnsureAcpEnabled`; `/.well-known/ai-peer` advertises `bridge_version`, endpoints and truthful capabilities. Evaluated against ACP TCK v0.5.0 as conformant and validated against the `nv-oos` registry entry.
- ⚡ **Bootstrap autoload optimization and lazy Pro vendor (#8991).** `includes/bootstrap/loader.php` skips loader-guarded class-only requires when Composer's classmap resolves the class, while side-effect files stay eager in a blocklist enforced by `tests/test-loader-autoload-classmap.php` (274 of 369 guarded files skipped, 95 still eager). `addons/pro/mcp-ai-wpoos-pro.php` registers a prefix-scoped `spl_autoload_register` shim and loads `vendor/autoload.php` on demand (also forced before `wp_mcp_ai_pro_register_tools()`), avoiding ~172–177 Pro vendor includes on non-admin requests; shared root-vendor prefixes stay excluded.
- 🛡 **MCP Gateway 0.3.5 → 0.4.0 (#8972–#8976).** Accepts MCP `2025-11-25` (mirrored in the plugin's supported lists), answers `GET /mcp` with `405` to `text/event-stream` requests, rejects invalid/unsupported `MCP-Protocol-Version` with `400`, adds the `check:tool-names` preflight CLI, replaces raw-key logging with `GATEWAY_KEY_LABELS` labels or `k_<digest>` fingerprints (`rule.key` still matches raw/label/fingerprint, with a boot warning for raw-key rules), and adds Cloudflare Access identity (`Cf-Access-Jwt-Assertion`, RS256-only JWKS, `iss`/`aud`/`exp`/`nbf`/`type`, `access:<sub>` and `access:svc:<client-id>`, fail-closed, `GATEWAY_ACCESS_REQUIRED_HOSTS` origin-bypass guard). `sync-mcp-gateway.yml` verifies the deployed `/health` version after a push; `examples/cloudflare-access-worker` 0.1.0 ships as the private-plane front door.
- 🏗 **Forge Bridge 0.8.0 (#8963/#8971).** Cannabis licence verification, team invitations and owner appeals, and the brand link queue/matcher ship; read-only `listing-*` meta registers for every post type the claims contract covers (`auth_callback` false — the claims writer stays the only write path); published listings default to claimable unless the source opts out; `safeNext()` escapes CR/LF in the generated claims BFF; the featured image is the last gallery fallback; owner-facing copy names the state-issued cannabis licence.
- 🧱 **Astro Forge and managed deploy (#8962/#8968/#8969/#8977/#8983/#8989).** The managed proxy defaults to the record origin when `NVOOS_TARGET_SITE` is unset (https profiles only); prerender coverage walks `src/pages` and injects every route unless it declares `prerender = false` (including `.ts` route modules); a pre-bind port probe reports EADDRINUSE with the cause and fix; HTML-fallback media returns a transparent SVG placeholder with short cache; place pages emit Pagefind facets/metadata while the payload stays out of excerpts; numeric spacing tokens are defined; `places.metaKeys`/`places.taxonomyFields` map remapped sources and record an address-derived city in `inferred[]`; `forge gate-install` / `forge gate-link` retrofit the publication gate.
- 🧑‍✈️ **Fleet Operator 1.1.0, Claude Gateway Plugin 0.1.3 (#8980/#8981/#8987).** Fleet Operator adds Claude Code (`.mcp.json`, native HTTP) and Codex (`config.toml`) config generation (`--format` in admin and CLI). Claude Gateway Plugin 0.1.2 → 0.1.3 removes the demo credential literal from manifests and the refused `network` field, moves the icon to `.claude-plugin/icon.png`, and documents the egress host.
- 🩹 **Runtime fixes (#8986/#8988).** The legacy five-minute cron migration no longer removes its own `plugins_loaded` callback (which emptied a priority bucket and made `WP_Hook::resort_active_iterations()` skip later priorities such as transcript retention init); transcript retention loads with the transcript chain and initialises immediately if autoloaded after `plugins_loaded`, scheduling the daily retention sweep again.
- 📚 **Skills & docs.** `mcp-ai-wpoos-plugin` gains `reference/bootstrap-autoload-performance.md` and `RELEASE-NOTES.md` v1.2.36; `mcp-ai-wpoos-gateway-ops`, `mcp-ai-wpoos-laravel-runtime`, `mcp-ai-wpoos-astro-forge`, `nvoos-forge-deploy`, `astro-best-practices`, `mcp-ai-wpoos-test-suite`, `mcp-ai-wpoos-git-ops` and `mcp-ai-wpoos-updates` absorb the window's lessons; twelve stale Zed→bundled mirrors (four in-window, eight pre-existing) are re-synced byte-identical. New Proposals 206–208, ACP docs, gateway pilot/owner runbooks and the coding-agent MCP runbook.
- 📦 **Versioning** — bumped to 1.2.36. Tool count unchanged: ~413 base + ~1,424 Pro (~1,837). Model catalog 2026.12.07 unchanged (262 models, 18 providers). Addons 34 (Fleet Operator 1.1.0, MCP Gateway 0.4.0, Claude Gateway Plugin 0.1.3; forge-bridge distribution 0.8.0). Packages 28 (new `nvoos-acp` 0.1.0). Coding-time skills 99; security classes 13; base REST controllers 37. Stale 1.2.34 build ZIPs removed (30 files) plus the superseded `nvoos-fleet-operator-v1.0.0.zip`.

### v1.2.35 — December 14, 2026

#### AI-Safety Enforcement, Real Client IP & Chat Client Fixes

- 🗂 **Forge Bridge 0.7.0 — claimable listings and owner accounts (#8947–#8957).** Owners claim a listing and manage it without a JWT or an Application Password: `/auth/request-code` → `/auth/exchange` issues an opaque, revocable portal token (sha256 at rest, 7-day TTL, throttled per IP and per address), and `/claims/*` covers create, verify (email/phone/DNS), dispute, transfer and accept. `/listings/{key}` patches allowlisted fields only — sensitive ones queue as field-level diffs with approve/reject moderation — and `/listings/{key}/managers` adds team members. The write guard sits at `wp_insert_post_data` and the post-meta filters, so no form, AJAX handler or integration can edit a claimed listing's title, status, slug or claim-managed fields behind the claim checks.
- 🛡 **AI-safety settings are enforced (#8959).** `WP_MCP_AI_AI_Safety_Guard` reads `enable_prompt_injection_detector`, `prompt_injection_sensitivity`, `prompt_injection_mode`, `enable_pii_filter`, `pii_filter_patterns`, `pii_filter_side` and `pii_filter_mode` on the WordPress chat path. They were declared, validated and scored by `WP_MCP_AI_Security_Posture` and cited as OWASP A03 / SOC 2 CC6.6 evidence, yet only the Laravel adapter consumed them. The three seams differ by capability: a **veto** at `wp_mcp_ai_pre_chat_message` (injection screening, request-side `block`), a **transform** at `wp_mcp_ai_chat_messages` (request redaction — a veto hook cannot rewrite its value), and **transform-or-veto** at `wp_mcp_ai_pre_response_render`. The system prompt is never scrubbed, PII category selection rides the scoped `wp_mcp_ai_pii_filter_patterns` hook, and unknown third-party patterns survive.
- 🧯 **`pii_filter_side` defaults to `request`.** Response-side scrubbing is DLP, not the OWASP LLM02 ingest control, so it is opt-in. A site that had `both` saved starts scrubbing its assistant's own replies on this release; `request` (or `off`) is the right setting for a public-facing business assistant.
- 🌐 **Guest rate limiting resolves the real visitor (#8959).** `check_rate_limit()` and `check_tool_rate_limit()` key guests on raw `REMOTE_ADDR`, which behind Cloudflare is the edge — a "per-client" limit was one shared bucket. Both now resolve through `wp_mcp_ai_get_client_ip()` (`CF-Connecting-IP` / `X-Forwarded-For`, honoured only from a configured trusted proxy) and `rate_limit_by` (`user_id` / `ip` / `both`; guests fall back to IP) is honoured, having previously been read by no enforcement code. A CDN origin needs `wp_mcp_ai_trusted_proxies` set to benefit.
- 🔗 **`{session_id}` survives `esc_url_raw()` (#8958).** The async stream endpoint was escaped with the placeholder still in it, so the braces were stripped and every reply retried `.../chat-sessions/session_id/stream` against a 401. The base URL is now escaped first and the constant template appended; no client change was needed.
- 🎨 **`chat_theme` reaches the browser (#8958).** The setting was declared, validated and rendered, then never passed into the instance config, leaving `initDarkMode()` with only `localStorage` and `prefers-color-scheme`. It is now resolved server-side (clamped to `light|dark|auto`) and honoured with precedence *visitor choice → site setting → OS*; the default moves from `light` to `auto` so an un-configured site is not pinned on upgrade.
- 🔔 **One `wp_mcp_ai_prompt_injection_detected` contract.** `($detection_result, $text, $assistant_id)`, matching its only production listener; the Security Centre self-test builds a real detection from the probe instead of firing a parallel shape.
- ✂️ **Excerpts are normalised to plain text (#8944/#8945)**, and the codebase records that the excerpt is a **text sink** — anything writing to it must assume the value is rendered later.
- 🔁 **Forms bridge, token spans and forge builds (#8935–#8943).** A JetFormBuilder submission from a forged front end on another origin no longer fails (the referrer goes through `wp_validate_redirect()` and the operator's forms-origin allowlist is added for the dispatch only); CTA tokens survive the token-span rewrite; incremental forge builds are opt-in; mirror syncs snapshot correctly from a shallow checkout; Media Studio 1.0.1 clears the wp.org pre-review findings.
- 📚 **Skills.** New `mcp-ai-wpoos-public-chat-bubble` skill (99 coding-time skills) with the public-bubble CSS/PHP references and a verification pass; `wp-security-deep` gains **#11 Decorative controls** (declared, scored, never enforced — found by reference count over the setting key) and `wp-plugin-hooks` gains "A veto filter cannot transform". Six stale bundled mirrors are re-synced byte-identical: `wp-i18n-audit`, `wp-plugin-hooks`, `wp-rest-api`, `wp-security-audit`, `wp-security-deep` and `mcp-ai-wpoos-plugin` (+ `RELEASE-NOTES.md`).
- 📦 **Versioning** — bumped to 1.2.35. Tool count unchanged: ~413 base + ~1,424 Pro (~1,837). Model catalog 2026.12.07 unchanged (262 models, 18 providers). Addons 34 (Media Studio 1.0.1; forge-bridge distribution 0.7.0). Coding-time skills 99; security classes 13; base REST controllers 37. Stale 1.2.33 build ZIPs removed (30 files) plus the superseded Media Studio 1.0.0 addon ZIP.

### v1.2.34 — December 12, 2026

#### v2 Onboarding Default, CRM Communications Intelligence & Forge Hardening

- 🧭 **v2 onboarding is the default first run (Proposal 197, #8923).** Site Brief → recommendation → connection (NV oOS Cloud Pro/Complete or BYOK) → review and consent → eight-pillar verification → first win; five presets configure assistants, tools, models, memory, the OKF knowledge pack and monthly cost caps. The legacy wizard remains a kill switch (`WP_MCP_AI_ONBOARDING_V1`); `WP_MCP_AI_ONBOARDING_V2=false` disables v2.
- 🛠 **First-run fixes (#8929/#8932).** `setStatus()` writes to the inner status element instead of erasing the form, rollback snapshots redact credentials and preserve live keys, "Start over" restores the first-run state, and the `Nvoos\Core` autoloader loads before the Pro addon so the CRM toolkit cannot fatal on `CampaignStoreInterface`.
- 🗂 **CRM communications intelligence (Proposal 194, P1/P2, #8896–#8916).** DND v2 (`clear|blocked|unknown`, global/channel, inbound/outbound/both) replaces the boolean DNC check and treats an absent row as clear; typed associations (`works_for`, `employs`, `belongs_to`, `associated_with`, `opened`) enforce cardinality; tag registry, sending-identity/reputation, workflow wait/re-entry, lost-reason/speed-to-lead and bot-persona/NPS primitives land in `lib/core` with WordPress and Laravel stores.
- 🧰 **Four Pro CRM tools.** `manage_crm_dnd`, `manage_crm_association`, `export_workspace_snapshot` and `import_workspace_snapshot` join the registry (+4 Pro). The workspace snapshot is a schema-1, secret-redacted bundle with a dry-run planner (`skip`/`merge`/`overwrite`), a WordPress store and a Pro console Workspace tab.
- 🧱 **Astro Forge legacy content + media hardening (#8911/#8917/#8919–#8922/#8924–#8926).** TagDiv/WPBakery shortcodes normalize to semantic HTML (base64 attributes decoded, SEO descriptions clamped), Photon upload URLs re-point at the CMS, `media.maxTotalMb` becomes a typed profile field, `product_actualization` gains `scale_reference`, deploy CI gates on a public CMS, and Forge Bridge 0.6.1 exempts BlogVault/MalCare management probes from the front-end redirect. Media Studio 1.0.0 gains a public mirror and standalone-first listing.
- 🛡 **Runtime trust & evaluation hardening (Proposal 198, #8933).** Response-confidence extractors and isotonic calibration (`off`/`shadow`/`validator`), dataset contracts and eval evidence, PSI/KSWIN/Page-Hinkley drift plus the degradation suite, trust quarantine (`ContentTrust`, `TurnTrustTracker`, `SharedStateAccessGuard`), router weights/regret and semantic rulers. All new behaviour is off by default; `ml_train` gains `metric_baseline`/`degradation`; Epic 8 is parked at its data gate. No tool count change.
- 📚 **Skills.** The Astro Forge skill adds legacy-shortcode, editorial-index, editorial-sync/import and directory-hardening references; product-photography records small-item scale anchors; the Astro Forge `SKILL.md` is split below Zed's 100 KB load limit.
- 📦 **Versioning** — bumped to 1.2.34. Tool count: ~413 base + ~1,424 Pro (~1,837 — +4 Pro). Model catalog 2026.12.07 unchanged (262 models, 18 providers). Addons 34 (Media Studio 1.0.0; Forge Bridge 0.6.1). Coding-time skills 98; security classes 12; base REST controllers 37. Stale 1.2.32 build ZIPs removed (30 files).

### v1.2.33 — December 11, 2026

#### CRM Workspace Across Both Runtimes, Toolkit Parity & Gateway 0.3.4

- 🗂 **CRM workspace on both runtimes (Proposal 195 loops 1–10, Proposal 196).**
  The Pro SPA's `#/crm` becomes a tabbed workspace — Contacts, Companies,
  Deals (board and detail), Inbox, Segments, Campaigns, Insights and Records —
  with Contact 360, a six-metric home cockpit, a drag/keyboard pipeline board
  and a campaign wizard. The Laravel runtime serves `/api/v1/crm/*` with the
  stage ledger, timeline, attribution, pipeline summary, inbox read model and
  per-estate tenant scoping; replies delegate to the gated
  `send_lead_email`/`send_lead_sms`/`send_lead_whatsapp` tools, so consent,
  DNC, the pre-send gate, the WhatsApp window and deliverability caps all
  apply.
- 🧰 **Five Pro CRM tools.** `get_contact_timeline`, `get_crm_attribution`,
  `manage_crm_segment`, `manage_crm_campaign` and
  `get_crm_campaign_performance` join the registry (+5 Pro) and the CRM
  support layer loads before `init`, so a `class_exists()` guard can no longer
  silently disable the gate, message log or timeline sources on production.
- 🔁 **Laravel toolkit parity (Proposal 164).** `email-marketing` closes 7/7,
  `project-management` 19/19 and `places` 11/13 — reads, Places API (New)
  enrichment/search with field masks, import/research, proximity/price/
  amenity/open-now filters, and aggregate/write with hierarchy, provenance and
  review distribution. `import_places_from_html` and `find_bookable_places`
  are deferred with named prerequisites, as are the two calendar-booking
  reservation tools.
- 🎨 **Media Studio is WordPress.org-packageable (1.0.0).** `readme.txt`,
  `LICENSE`, `.distignore`, icon/banner/screenshot assets and a Plugin Check
  runner ship with the addon; the free artifact needs no base plugin and no AI
  provider, externalises React to WordPress's 18.3.1 runtime and passes Plugin
  Check at full severity with 0 errors.
- 🌐 **Gateway 0.3.4 and public metadata.** The read-only `demo` key is
  published in the registry and `/connect` docs; WordPress, Laravel and
  licence metadata plus JSON-LD land across the README, manifests, registry
  and listings; the multi-licence scope preface is restored in `LICENSE`.
- 🩹 **Fixes and gates.** The inverted image-mask base-opacity check is
  corrected; CRM empty-touch attribution and stale campaign-id caching are
  fixed; CRM pipeline double counting and the three stage-meta families are
  healed. PHPStan iterable-type findings are annotated (not baselined),
  PSR-12/WPCS are clean, inherited PHPUnit drift is repaired and `npm ci`
  works on npm 10.8.2 again.
- 📦 **Versioning** — bumped to **1.2.33**. Tool count: **~413 base + ~1,420 Pro
  (~1,833 total — +5 Pro)**. Model catalog **2026.12.07** unchanged (262 models,
  18 providers). Addons **34** (MCP Gateway **0.3.2 → 0.3.4**). Coding-time
  skills **98** (unchanged). Stale build ZIPs removed: the **1.2.31** set
  (**30 files**) plus the superseded `nvoos-astro-bridge-v1.3.0.zip` and
  `nvoos-astro-bridge-v1.3.0.zip`, `nvoos-media-studio-v0.6.1.zip` and
  `nvoos-media-studio-v0.8.0.zip`; the 1.2.32 set stays as the fallback.

### v1.2.32 — December 10, 2026

#### Canvas Studio, Nano Banana 3 Layer Tools & a Hardened Licence Boundary

- 🎨 **Canvas Studio (Proposal 193, media-studio 0.8.0).** A layer-based,
  mask-first editing surface with document CRUD, a Konva stage (zoom/pan,
  undo/redo), a layer inspector, rectangle/brush/lasso masks, 9 foundational +
  14 capability recipes, an edit graph with masters/compare/branch, Brand Lock
  tokens and WCAG contrast, reference-image slots, async operations with
  polling, a proof view and composite export. The private `nvoos_canvas` CPT
  stores `nvoos-canvas-doc/v1` JSON; REST routes live under
  `/nvoos-media-studio/v1/canvas/*`.
- 🧪 **Nano Banana 3 transport and five new base tools.** `interaction_create()`
  sends `Api-Revision: 2026-05-20` and normalises ordered `steps[]` image
  blocks; `decompose_image_layers`, `vectorize_image_layers`,
  `upscale_image_nano_banana`, `segment_image_objects` and
  `generate_depth_map` join the registry, `edit_gemini_image` gains
  `image_size`, `background`, `thinking_level` and mask/reference attachments,
  and `WP_MCP_AI_Image_Mask_Validator` enforces lossless PNG, orientation,
  opaque base and an 8:1 aspect ceiling before dispatch.
- 🛒 **Storefront and POD correctness.** Cart sync reconciles instead of
  appending, the cart cookie is isolated in forged proxies, remote product
  publishing is guarded, variation images and swatch colour hexes are derived,
  and the POD resolution gate adds `print_master_preflight` and
  `print_product_match` with print-master and Printful mockup queues.
- 📚 **OKF.** A rule set reads in one step, nested frontmatter survives escaping,
  and `okf_patch_concept` ships with a drop-manifest shrink guard.
- ⚖️ **Licence boundary.** The 19 files that declared both
  `LicenseRef-Proprietary` and `GPL-3.0-or-later` are corrected, the database
  kernel is normalised to proprietary, and the boundary gate now reads
  `SPDX-License-Identifier` and fails any file with more than one tag. New
  `LICENSING.md`, `addons/pro/LICENSE` and the GPL/MIT licence texts document
  the scope.
- 📦 **Versioning** — bumped to **1.2.32**. Tool count: **~413 base + ~1,415 Pro
  (~1,828 total — +7 base, +2 Pro)**. Model catalog **2026.12.07** unchanged
  (262 models, 18 providers); `media-model-catalog.json` **1.2.0**. Addons
  **34** (media-studio **0.8.0**). Coding-time skills **98** (unchanged).
  Stale build ZIPs removed: the **1.2.30** set (**30 files**); the 1.2.31 set
  stays as the fallback.

### v1.2.31 — December 08, 2026

#### One-Shot Locked Seeding, CRM Business Profile & Forge Media Manifest

- 🔒 **Default-data seeding is one-shot, locked, and idempotent.** The team and task-plan seeders queue one unique Action Scheduler job (WP-Cron fallback) when the gate is unset instead of inserting on `admin_init`. The new `WP_MCP_AI_Seed_Guard` takes an atomic `add_option()` lock with an owner token and TTL, re-reads through the `notoptions` negative cache so a finished seed cannot look unfinished, caps inserts at `expected_count + 10%`, and marks a versioned gate only on success. Seeding is create-if-absent: an existing slug in any non-trash status is skipped (a draft is never published by a seed), and `WP_MCP_AI_Team_Repository::save()` resolves an existing team by slug when no ID is supplied, so a retry or a double-clicked reseed cannot duplicate rows. Expected counts, gates, and versions live in `includes/knowledge-base/seed-registry.json`; the Content Graph AI Platform ships a mirror with the same gate names, so a monolith install never seeds twice. The team reseed AJAX handler takes the lock, refuses a bulk replace above the ceiling, and marks the dataset seeded only when every save succeeded.
- 🤝 **CRM business profile and import gate (Proposal 191, +2 Pro).** `WP_MCP_AI_CRM_Business_Profile` (schema version 1) stores positioning, ICP, offers, proof points, and tone as one validated record; `WP_MCP_AI_CRM_Lineage` records where every imported field came from. A suppression list, a deliverability check, and a pre-send gate block an address that is suppressed, malformed, or missing the profile facts a message depends on, and the CSV importer gains a profile-aware import gate so a bulk import cannot silently overwrite a confirmed field. `get_business_profile` and `update_business_profile` are the two new Pro tools, and the CRM settings page plus the lead CPT additions give operators a place to edit the profile.
- 🛒 **WooCommerce 11 cart and checkout (#8791).** `StoreApiClient`, `CartController`, and `CheckoutController` in `addons/nvoos-astro-bridge` map the renamed cart and checkout payload fields, emit on-site commerce events, and keep the storefront skin and variant PDP paths consistent. The bridge moves to **1.3.2**.
- 🎨 **Forge caching and a media manifest (#8797, #8799).** `gate-runtime.ts` and `managed-runtime.ts` harden the gate/managed cache boundaries and add a prewarm step, with the cutover traps documented in the astro-forge and forge-deploy skills. The forge also gains a shared `media-manifest` loader plus `EditorialBand`, and the commerce template ships cart, checkout, and thank-you pages against the same manifest.
- 🩹 **Logging, packaging, and build hygiene (#8794, #8795, #8796, #8808, #8809).** Dead `error_log()` calls across the DietPi client, architect file tools, regulatory-registration tools, and site-builder tools now emit through the plugin logger. WP-CLI 3.0 no longer triggers implicit profession seeding, and `--user` is renamed to `--user-id` on eight commands. `minimatch` moves to 11.0.10, the root phpcs ruleset stops applying base-plugin conventions to `plugins/*`, and the 56 accidentally committed temporary bridge-package files are removed with `.tmp-*/` now gitignored.
- 📦 **Versioning** — bumped to **1.2.31** across the plugin header, `WP_MCP_AI_VERSION`, `WP_MCP_AI_PRO_VERSION`, `package.json`, and the readme.txt Stable tag. Tool count: **~406 base + ~1,413 Pro (~1,819 total — +2 Pro)**; live registry authoritative. Addon count: **34** (Astro Bridge **1.3.0 → 1.3.2**; no new addon). Model catalog: **2026.12.07** unchanged (262 models, 18 providers). Coding-time skills: **98** (unchanged). Knowledge-base facts refreshed to 1.2.31 with the new tool counts.
### v1.2.30 — December 07, 2026

#### Frappe Product Suite, OpenAI-Compatible Facade, Frappe Bridge & December Model Catalog

- 🇫🇷 **The Frappe product suite ships (Proposal 189).** A shared MIT `lib/core` client speaks Frappe 16's built-in MCP server (`POST /api/v2/mcp`, legacy `initialize` + `server/discover` fallback) and falls back to the REST resource API for v15 and non-MCP roles; both transports share one `frappe_*` vocabulary, unwrap `structuredContent` → `content[0].text` → SSE frames, re-read config per call and strip secret-like keys recursively. **46 new base tools** — discovery, document reads/counts, draft-only creates (`docstatus: 0`, typed allowlists, `dry_run`, write/state-changing flags), comments, aggregates, reports, ERP ageing/stock/project/finance, reorder suggestions, quotation/PO drafts, Wiki, Gameplan, Raven, Suite, Insights, LMS, Builder and Education — register through `wp_mcp_ai_default_tools` only when `lib/core` exists, so a wp.org base build without `lib/` never advertises them. Business results redact salary/bank/tax-id/national-id/SSN shapes; `lib/core` Frappe suites are **119 tests / 711 assertions**; Books is declined and Builder writes/Education fees are explicitly deferred.
- 🧠 **The estate is an OpenAI provider (Proposal 190).** `lib/core/src/Application/OpenAi/` maps a request to `chat.completion` / `chat.completion.chunk` (raw mode primary, assistant mode deferred to F3, three-state catalogue lookup, usage never invented). WordPress serves `/wp-json/mcp-ai/v1/openai/v1/models|chat/completions` behind `WP_MCP_AI_REST_Authenticator` with **guest tokens rejected** and the OpenAI error envelope on every failure; Laravel serves `/api/v1/openai/v1/*` inside `auth:sanctum,auth0` + tenant with `throttle:openai` and a pre-dispatch budget check. `stream=true` is a **live** stream on both hosts, and `docs/contracts/openai-chat-completions.md` v1.0.1 + 21 shared vectors + a PHPUnit runner + `bin/openai-contract-smoke.mjs` make the contract executable. `examples/nvoos-frappe-flow/` ships the LiteLLM provider (selector normalisation, base-URL tolerance, typed errors) and the new `mcp-ai-frappe-flow-provider` skill.
- 🌉 **A native Frappe bridge and a bench gate (Proposal 187).** `examples/nvoos-frappe-bridge/` (`nvoos_bridge`) puts a chat + admin surface on a bench: same-origin whitelisted methods only, a server-side Python client holding the credential, Settings/Health/Audit DocTypes, CSRF on every POST, and a React 19 + frappe-ui SPA. The bench is now a gate — deterministic reset/seed, a 13-check acceptance matrix, harness + bench Playwright lanes, multi-site/ERPNext coexistence and V6 drills; the read-only ERPNext MCP facade is hardened (1 MiB pre-auth cap, deny-by-default child environment, 30 s upstream kill, pre-spawn allowlist, header-only logging). The new `frappe-bench-validation` skill records the recipe.
- 🛍 **Print-on-demand and richer storefront reporting.** Printful fulfilment (webhook with `hash_equals`, idempotent queueing, `package_shipped` tracking, `download_mockups`, webhook/size-guide actions, `sync_source` fix, `bin/printful-verify.php`), `ProductGroup` JSON-LD with nested variant `Offer`s, server-rendered variant PDPs with self-canonical URLs and 404 for unknown variants, Printful size tables → `sizeGuide`, ten more static SVG chart types, publication-gated PDF spec sheets and Word export.
- 📅 **F&B reservations and managed-site commerce (+2 Pro).** The reservation MVP adds an atomic slot-hold ledger (transaction-scoped locks, idempotent 10-minute holds, cancellations freeing covers), serving-window availability with lead time, and the public `nvoos-booking/v1` contract (`availability`, `holds`, `reservations`, HMAC-signed cancellations) plus JetFormBuilder `nvoos_sync`/`nvoos_reservation` actions. `get_table_availability` and `create_reservation` are the two Pro registrations. Forged managed sites gain an opt-in `/mcp` with four credential modes, aggregate-only `nvoos-forge/v1/availability`, key-gated PDF/DOCX invoices and a server-rendered booking form; Places gains full directory parity (facets, Open-now, reviews, static map, Booking.com handoff).
- 🧩 **Complete Console parity and hardening (Proposal 188).** `/org-teams` gains its route, `RequireGate` enforces the endpoint axis through one provider, a route-parity test reads the shell source, unknown hashes render `NotFoundPage`, `scripts/check-budgets.mjs` gates the build, and a 43-route nav sweep + five-route axe scans found and fixed real contrast, `aria-hidden-focus` and accessible-name defects. The Frappe bridge SPA reaches the same bar with chat/Health/Audit tabs.
- 🔐 **Dependencies, attribution and packaging.** dompurify 3.5.1 across seven npm trees closes 14 Dependabot alerts; `CREDITS.md` is rebuilt to **505 packages / 46 sections / 39 products** behind `credits.yml` and four gates; `dist` leaves the Design System archive (the nested ZIP tripped Plugin Check), and the wp.org listing notes record the stable-tag readme and the ~20-minute asset cache.
- 📦 **Versioning** — bumped to **1.2.30** across the plugin header, `WP_MCP_AI_VERSION`, `WP_MCP_AI_PRO_VERSION`, `package.json` and readme.txt Stable tag. Pro addon: 1.2.30. Model catalog: **2026.12.07** (262 models, 18 providers). Tool count: **~406 base + ~1,411 Pro (~1,817 total — +46 base / +2 Pro)**; capability flags **1,486 → 1,488**. Addon count: **34** (unchanged; no `addons/*` header moved). Sub-projects: Astro Velocity **0.4.2 → 0.5.0**; new `nvoos-frappe-bridge`, `nvoos-frappe-flow`, `nvoos-complete-velocity` and `nvoos-helpdesk-velocity` at **0.1.0**; content-graph 1.0.12, -ai 1.0.4, -ai-platform 2.0.0, docs-hub 0.5.3, Astro Bridge 1.3.0, Cognition 0.5.0 unchanged. Coding-time skills: **96 → 98** (payload re-validated under 46,000 B). Security classes: **12**; base REST controllers **36 → 37**. The 15 in-window `@since 1.2.29` tags on the new OpenAI controller are corrected to 1.2.30; every other new tag is a recorded package/module convention. Stale build ZIPs removed: the 1.2.28 set (**30 files** — 9 root + 2 optional-components + 19 toolkit-addons); the 1.2.29 set stays as the fallback.

### v1.2.29 — December 03, 2026

#### Places Directory Toolkit, Pilot Readiness Phase 0, Kitesurf Render Backend & Design System 1.0.2

- 📍 **The Places directory toolkit lands end to end (Pro + `lib/core`).** A framework-agnostic domain in `lib/core` (MIT) — `Place`, `PlaceQuery`, `PlaceCollection`, `PlaceFacets`, the address/geo/hours/rating/socials/term/link value objects, `PlacesService`, `PlacesPaths`, `PlacesLandingPolicy` and three contracts — is hosted by a Pro WordPress adapter and a Proprietary Laravel adapter (`nvoos_places`, `nvoos_place_terms`, the term pivot and `PlaceStore`; the `oos.places` config reads the WordPress option names verbatim and binds non-singleton so a changed partner key applies on the next request). `place_providers` joins the toolkit (**+1 Pro**), `mcp_ai_place_location` joins the place taxonomies, and the whole `_place_*` record is REST-readable with a JSON Schema. The **13-slug contract is frozen** by `PlaceToolCatalog` and a both-direction parity test.
- 📊 **Ordering cannot drop a place, and facets count the filtered selection.** A `meta_key` + `meta_value_num` sort INNER JOINs and removes every record without the key — fatal for a mostly unrated directory — so each sort joins a grouped subquery and orders on `COALESCE(value, 0)` (unrated sorts last, never disappears), facets tally the filtered id set (count-desc then label), search widens to the address meta, and the mapper absorbs three legacy hours shapes, 12-hour clocks and `24:00` instead of guessing.
- 🤝 **Tripadvisor, Booking.com and Uber Eats with fail-closed partner terms.** A shared provider base (settings, URL normalisation, query merging, a 10-second JSON GET that caches only successes) plus one class per partner; the 24-hour Tripadvisor cache is the Caching Policy limit, identifiers and canonical URLs are the only persisted facts, and `lookup` is an **admin-only** preview carrying `display_rules` (`indexable: false`, `cache_hours: 24`). Booking is `sponsored` **only** with an affiliate id; Uber Eats only with a network tracking URL; a malformed tracking URL is ignored, never used. `sync` runs through `PlacesService::syncProvider()` (deterministic, offline, dry-run preview) and `tests/test-places-tos-invariants.php` fails on any outbound request or licensed-content key.
- 🌴 **jamaicas.best migrates and forges.** `scripts/migrate-places.mjs` emits 123/123 places with coordinates, 112 phones, 77 websites, view counts and term slugs, a 301 map for `/attraction/<slug>/` and a manifest that keeps `spamassage` behind “Spa/Massage”, while discarding all 82,239 characters of legacy prose and every scraped image. The live build produces **166 pages**, **10 indexable landings**, **123 redirects** with every target present, and zero partner links until venue URLs exist.
- 🔬 **Pilot readiness Phase 0 (Proposal 177).** A strict `PolicyProfileLoader`, a deterministic first-match `PolicyEvaluator` with `dec_…` ids, and a deny-only `ClaimPolicyGuard` (fail-closed on an unauthenticated subject, a missing tenant claim, undeclared flags, or approval without a ticket store); a content-addressed `EvalDatasetCompiler` (canonical dedupe, conflict reporting, seeded splits, **sealed holdout**) with self-verifying dataset versions and run pins; and an HMAC audit chain (`nvoos.audit.v1`, canonical JSON with floats rejected, first-invalid-sequence verification) whose export bundle **refuses to ship a broken chain**. Three versioned `dbDelta` tables back datasets, versions and content-addressed items; the Week-0 pack, 30-slice tracker, scorecard and twelve-case negative matrix land with the proposal and ten ADR stubs. **The post-window ships the rest of the enforcement stack:** `WP_MCP_AI_REST_Policy_Gate` (401/403/428 before the handler, tenant only from `wp_mcp_ai_auth_claims`, every outcome on the `wp_mcp_ai_policy_decision` seam), the `db_*` resource plane + a write compiler that refuses a tenant-column `SET`, the twelve-case matrix (ten REST + two DB) asserting exactly one audit decision per case, `{prefix}mcp_ai_audit_chain` + the HTTPS external writer + 6-year/180-day retention + `wp mcp-ai audit verify|export|retain|tail`, LangSmith/JSONL import with PII scrubbing, the review queue + rubric v1 (κ/α floor 0.667), the provider matrix with Wilson intervals, local-mode manifests + smoke repeats, the host-free `ClaimNormalizer`, the Python `TokenProvider` (PKCE/RFC 8707) and W3C trace propagation. The gateway can now match policy on namespaced claims/scopes and a signature-valid token with no `aud` is a hard 401.
- 🧑‍💻 **Cognition Builder Profile (Proposals 179/180).** The `builder`-feature binary reads Zed `threads.db`, Codex CLI and Claude Code stores into one capability-gated 34-metric model, with four narrative providers behind a `json_schema` → `json_object` → `prompt_only` ladder and `report.md`/`stats.json`/`profile.html`/`run.json` artifacts (read-only sources, aggregate-only, no telemetry, remote providers gated by `--allow-remote`). The in-app **Builder** tab consumes only `nvoos.builder.stats/1` — seven `main_window_only` IPC commands, no new Tauri capability, no `include_quotes` anywhere, cooperative cancel before `write_artifacts`; `builder_sources` drops from **43.2 s to 448 ms** and the binary grows **1.28 MiB** against a 2 MiB budget.
- 🕸 **Kitesurf becomes an opt-in render backend (Proposal 178).** Canonical `/api/browser/screenshot|pdf` plus an action dispatcher that translates the two Pro-tool payloads without PHP changes, `RENDER_BACKEND=chromium|kitesurf|auto` (default Chromium), engine-native settle (`hasPendingCriticalResources` + `getPageState` + a 500 ms quiet window), a **fail-closed** egress allowlist applied before navigation, a raw-CDP PDF bridge (the engine returns base64 `data`, not a stream handle), a circuit breaker with optional Chromium fallback, and a health endpoint that reports state without secrets. Docker **G0 is GO** (warm p50 ≈ 300 ms, 637.5 MiB after 100+ renders, 8/8 concurrent); the storefront gains remote capture via `NVOOS_RENDER_CDP_ENDPOINT`, and fidelity/geometry/tracker/axe/pixel gates explicitly stay on Chromium.
- 🏗 **Forge operations stop aborting on a single site.** The forge-sites loop body runs in a subshell with its own errexit; the parent records each failure, keeps forging the rest and exits 1 at the end. Design-less profiles (the Places preset) run the browser-free `verify --minimal` SEO-head and tracking gates instead of exiting 2, and a new actionlint gate lints the workflow files a PR changes.
- 🧩 **Design System 1.0.2 clears the WordPress.org review**, behind a new full-severity Plugin Check workflow: contributor fixed, the WooCommerce email rebrand no longer removes the core header/footer on veto, imports are normalised and validated after entity decoding, and every request value reaching a sanitizer has an `is_scalar()` guard. The gate's first Linux run caught a real ZIP-builder bug (`os.sep` vs `/`) that is now fixed.
- 🛡 **All 58 Dependabot alerts close.** react-router/react-router-dom 6.30.6 → **7.18.7** (six SPAs, tracked dists rebuilt), `tar` removed by moving `canvas` 2.x → **3.2.3**, terser 5.51.4, ws 8.23.1, websocket-driver 0.8.3, webpack-dev-middleware 8.1.1, Laravel framework 12.75.0; npm 10 `npm ci` validates again after the `glob@14` floor, and Cornerstone3D vendoring is deterministic (`--legacy-peer-deps` + pinned `d3-array`/`d3-interpolate`).
- 🐞 **Smaller fixes.** `CancellationToken::withDeadline(0.0)` now deterministically reports `deadline_exceeded` (`>=` at the deadline instant), and both dictate workflows cache/warm the `ort-sys` ONNX bundle with a bounded retry.
- 📦 **Versioning** — bumped to **1.2.29** across all version-bearing files (plugin header, `WP_MCP_AI_VERSION`, `WP_MCP_AI_PRO_VERSION`, `package.json`, readme.txt Stable tag). Pro addon: 1.2.29. Model catalog: **v2026.11.03** (251 models, 18 providers — zero diff). Tool count: **~360 base + ~1,409 Pro (~1,769 total — +1 Pro)** — base unchanged (zero registry diff); Pro gains `place_providers`; the window's Places/policy/eval/audit `lib/core` classes are dual-layer and described, not counted; the capability-flag catalogue moves 1,485 → 1,486. Addon count: **34** (unchanged; **Design System 1.0.1 → 1.0.2**). Sub-projects: Media Worker stays **3.7.0** across `package.json`, both health payloads and `WORKER_VERSION`; content-graph 1.0.12, -ai 1.0.4, -ai-platform 2.0.0, docs-hub 0.5.3, Astro Bridge 1.3.0 and Cognition 0.5.0 unchanged. npm: five packages stay at **0.1.0-alpha.5** (no version moved). Coding-time skills: **96** (no new skill; 14 updated in place; payload 45,456 B / 46,000). Security classes: **12**. The original window owed no `@since` correction — the two `@since 1.2.29` tags match the shipping version, and the other new tags are the `lib/core` 3.0.0/3.1.0, `lib/laravel-adapter` 1.7.0 and Places-toolkit 1.5.0 module/package lines. Stale build ZIPs removed: the 1.2.27 set (**30 files** — 9 root + 2 optional-components + 19 toolkit-addons) plus the superseded `nvoos-design-system-v1.0.1.zip`; the 1.2.28 set stays as the fallback. **Post-window (#8644–#8675):** the tool count is unchanged — the registry diff is a pre-execution `WP_MCP_AI_Db_Policy_Guard` hook, not a registration; addons stay 34, the catalog stays v2026.11.03 (251/18), security classes 12 and base REST controllers 36. **36 in-window `@since` tags reading 1.2.30/1.2.31/1.2.32** are corrected to **1.2.29** across 23 files; the `lib/core` 3.0.0/3.1.0 package tags are unchanged. **No stale build ZIPs** — every `nvoos-*.zip` matches its addon header, and 1.2.29 (current) + 1.2.28 (fallback) are retained.

### v1.2.28 — December 02, 2026

#### Classical ML Engine (Proposal 176), Capture Studio 0.5.0, Forge Bridge Playground Preview & Cloud Hardening

- 🧠 **A classical ML engine ships inside Pro (Proposal 176).** Eight estimators (linear/logistic regression, decision tree, random forest, k-nearest neighbours, SVM, k-means, naive Bayes) train and score in `lib/core`, with versioned, hash-verified artifacts in WordPress and Laravel. **Five tools** — `ml_train`, `ml_predict`, `ml_evaluate`, `ml_list_models`, `ml_job_status` — read from WooCommerce orders/products, inventory, metric events and CRM deals, queue async training on a dedicated `ml.training` RabbitMQ queue, calibrate (Platt/isotonic), explain (native/permutation), and report evaluation v2 with confidence intervals. Promotion is gated (structural/PII/marginal gain + eval history) with **gate-safe rollback**, model cards are PII-redacted, and PSI drift is recorded with alert hooks.
- 🗄 **The ML pipeline is honest about size.** Artifacts ≤256 KB stay in `post_content`; 256 KB–8 MB spill to `wp_mcp_ai_ml_payloads` with a SHA-256 checksum; >8 MB is refused (`ml_model_too_large`). A tenant-scoped Laravel store refuses to delete a champion, `TrainMlModelJob` runs on the worker, and `ml:models`/`ml:train`/`ml:evaluate`/`ml:promote` close the operator loop. Gated by the Advanced Analytics toolkit, `wp_mcp_ai_ml_enabled` and **PHP 8.2+**; deterministic analytics paths keep working with the engine off.
- 🎙 **Cognition 0.5.0 adds Capture Studio (Proposal 175).** A `capture` module composes the existing mic capture and freeze-frame snippet path around a **session-folder contract** (`session.json` in `nvoos.capture.session/1`, `audio.wav`, `frames/`, optional `frames.jsonl`). **The app records; the workstation encodes** (`bin/assemble-capture-session.mjs`, constant and timeline modes) — no FFmpeg in the app — and **on-change frames are the default**, 5–10× smaller for tutorial material.
- 🎬 **A five-video getting-started series, and the release build that can ship it.** Three new capture scripts plus SRT/VTT caption generation land with the video docs; four pipeline bugs were fixed (segment naming before merge, the providers-tab selector, `ffprobe` narration timing, pad-to-narration instead of `-shortest`). `scripts/feature-union.txt` is now the **single feature list** read by CI and `publish-nvoos-dictate.yml` — the previous publish passed **no** `--features`, so 0.4.0 shipped default-feature installers. ONNX Runtime is **statically linked** (the Windows resource map that broke `cargo clippy` is reverted), and the publish job probes the artifact before releasing.
- 🧪 **The Forge Bridge gets a real WordPress Playground preview.** The wp.org Live Preview blueprint installs and activates the published plugin; an idempotent seed creates posts, `/bridge-console/`, redirects and a configured settings state, and a demo-only mu-plugin intercepts the outbound demo URLs so the rebuild webhook and token flow are exercised visibly. **Install ordering is the rule:** the directory's importer appends a missing self-install step *after* every other step, so the preview must install first.
- ☁️ **NV oOS Cloud hardening.** The Stripe webhook is reachable again (the authenticated app now mounts on `/v1/*`, not `/`), `automatic_tax` is opt-in via `STRIPE_AUTOMATIC_TAX` because fresh customers have no address, and **SaaS Controller 0.4.0** resolves real D1/KV bindings, unwraps the multipart worker script before hashing, uses POST for D1, and fails closed (`worker_binding_unresolved`) instead of sending names.
- 🐞 **The PHP 8 REST fatal is fixed.** WordPress calls `sanitize_callback` with three arguments, so a bare `floatval` raised `ArgumentCountError` before the route ran — every affected REST argument and `show_in_rest` meta registration now uses a one-argument closure, with a `rest_do_request` regression test.
- 🛡 **16 of 19 Dependabot alerts closed.** `glob` 14.0.6, `minimatch` ≥11.0.8 and `http-proxy-middleware` ≥4.2.1 <5 across six npm trees; `composer audit` is clean (Symfony http-client/filesystem/validator), Rust `cookie` 0.18.3, and the Pro `tar` override is bounded below 8 because tar 8 breaks `canvas` 2.x.
- 📦 **npm catches up.** Five packages publish `0.1.0-alpha.5` — the three bumped to `alpha.4` but never republished (consumers still got the broken `alpha.3` dists) and the two client/type packages listed but never published. The workflow now handles source-only packages and a lockfile-less TypeScript build; the `latest` dist-tag move needs a 2FA `dist-tag add` (OI-11).
- 🏷 **Release and test fixes.** The Docs Contract base fetch uses a forced refspec (a read-only fetch was failing non-fast-forward before the delta check), the Cognition matrix pre-creates the `ort-sys` layouts on a cold cache and declares `shell: bash`, the publish workflow's pre-create runs in the app directory, and the Astro Bridge's date-expiring scheduling test now derives its date from `time() + WEEK_IN_SECONDS`.
- 📚 **Docs and skills.** New ML operator guide + RabbitMQ consumer runbook; proposals 175/176; `design-crm` and the plugin skill are genericized, `laravel-runtime`/`test-suite`/`git-ops`/`dictation-app`/`playground-demos`/`wporg-submission` absorb the window's lessons, and the three bundled mirrors are re-synced.
- 📦 **Versioning** — bumped to **1.2.28** across all version-bearing files (plugin header, `WP_MCP_AI_VERSION`, `WP_MCP_AI_PRO_VERSION`, `package.json`, readme.txt Stable tag). Pro addon: 1.2.28. Model catalog: **v2026.11.03** (251 models, 18 providers — zero diff). Tool count: **~360 base + ~1,408 Pro (~1,768 total — +5 Pro)** — base unchanged (zero registry diff); Pro gains `ml_train`, `ml_predict`, `ml_evaluate`, `ml_list_models`, `ml_job_status`; the engine's `lib/core` classes are dual-layer and described, not counted. Addon count: **34** (unchanged; **SaaS Controller 0.3.0 → 0.4.0**). Sub-projects: **Cognition 0.5.0**; `nvoos-forge-bridge` stays 0.4.0; content-graph 1.0.12, -ai 1.0.4, -ai-platform 2.0.0, docs-hub 0.5.3, Astro Bridge 1.3.0 unchanged. npm: `nvoos-audio`, `nvoos-dom-batcher`, `nvoos-slash-commands`, `nvoos-mcp-client`, `nvoos-tool-types` at **0.1.0-alpha.5**. Coding-time skills: **96** (no new skill; eight updated in place; payload 45,906 B / 46,000). Security classes: **12**. No in-window `@since` correction was owed. Stale build ZIPs removed: the 1.2.26 set (**30 files** — 9 root + 2 optional-components + 19 toolkit-addons) plus the superseded `nvoos-saas-controller-v0.3.0.zip`; the 1.2.27 set stays as the fallback.

### v1.2.27 — December 01, 2026

#### Polyglot Boundary, Cross-Language MCP Clients, Gmail Noise Suppression & Scheduler Leases

- 🌐 **The polyglot boundary is doctrine (Proposal 174, Phases 0–5).** PHP `lib/core` stays the shared kernel; other languages join only as **clients, gateways, tool packs and sidecars over the MCP wire**, never as a translation of the core. New `.context/polyglot-boundary.md` and the **96th skill** (`mcp-ai-wpoos-polyglot-boundary`) carry the four roles, the three licence tiers (MIT shared kernel / GPL distribution channel / Proprietary sold product) and findings F-2…F-6.
- 📦 **`nvoos-mcp-client` ships in TypeScript and Python.** The Astro Bridge's private client is extracted as `@nvdigitalsolutions/nvoos-mcp-client` **0.1.0-alpha.1** and `nvoos-mcp-client` **0.1.0a1** — cursor-paginated `tools/list`, MRTR `input_required`, a typed error taxonomy and an optional `outputSchema` hook. **The oracle proves it:** the bridge's conformance test is the TS package's test with only the import path and SPDX header changed, and both clients run **shared JSON vectors** (21 TS / 30 Python) with `sync-vectors.py --check` gating drift.
- 🧰 **A type generator and a first-party tool pack.** `nvoos-tool-types` **0.1.0-alpha.1** emits TypeScript types (and optional Zod schemas) from a `tools/list` payload as committed source — Zod 4's `fromJSONSchema()` is still experimental — and `addons/nvoos-mcp-tool-pack` **0.1.0-alpha.1** is an MCP server that **authors** its own tools with zero runtime dependencies (addon count **33 → 34**).
- 🧭 **Phase 0 turns metadata drift into gates.** `bin/check-npm-parity.php` cross-checks every `package.json` ↔ `server.json` ↔ the docs-scopes licence fallback (**26 packages consistent**); `packages/` joins `bin/check-license-boundary.sh` with a JS/TS/.py header scan; `npm-publish.yml` gains `id-token: write` and `--provenance`; the registry lag (`alpha.4` → `alpha.5`) is corrected in `server.json`; and `packages/README.md` states the three licence tiers with the bridge's GPL derivation asserted **positively**.
- ✉️ **Gmail gets quieter and batch-capable.** `search_gmail` excludes Promotions/Social/Forums by default (`noise_filter` standard/strict/off), adds inclusive date bounds, `exclude_domains` and `has_attachment`, and restores its dropped pagination fields; the new Pro **`get_gmail_threads`** reads 1–25 threads per call in metadata-first mode (40 Gmail quota units/thread vs 120), with per-thread errors and a character budget. **`query` becomes optional**, a new `inbox_and_sent` scope answers "who owes me a reply", three empty-query bugs are fixed, and a Gmail 404 returns `wp_mcp_ai_gmail_not_found` naming the entity, ID and mailbox.
- ⏱ **The agentic loop gets a wall clock.** `wp_mcp_ai_max_agentic_loop_seconds` stops between tool rounds, strips unexecuted calls (no orphaned assistant turn), appends a truncation notice and reports `partial` / `loop_time_exhausted`; scheduled runs derive the budget from their dispatch timeout minus 150 s. `lib/core` gains deadline parity — `CancellationToken::withDeadline()` has callers, `deadline_exceeded` is distinct from an operator `aborted`, and a streaming `status` event fires.
- 🔒 **Schedules survive dead workers.** `wp_mcp_ai_pro_schedule_allow_async_runner` registers **site-wide** at `init()` (Action Scheduler dispatches its runner on the shutdown of any request with due actions, so an enqueue-scoped filter never applied), `raise_time_limit_for_loop()` lifts the ceiling only upward, and a **240 s lease + 30 s heartbeat** cuts a ~15-minute `schedule_already_running` block to ~4 minutes; queued runs keep the legacy clock deliberately.
- 🏷 **Release builds tag what they built.** Nine release steps across eight build workflows pass `target_commitish: ${{ github.sha }}` — the v1.2.26 tag had landed at `main` HEAD (still `Version: 1.2.25`, 2,399 commits behind) while the assets came from alpha-working; the tag is re-pointed and the release republished.
- 🛡 **Two advisories cleared.** react-router **8.3.0 → 8.5.3** (docs-hub, in-major, bundle rebuilt) and i18next **23.16.8 → 26.7.2** (Pro, cross-major because the advisory has no 23.x backport; the vendored copy is refreshed so 23.16.8's vulnerable `deepExtend` no longer ships).
- 📚 **Docs and proposals.** Proposal 173's scoped-database use cases (rev 4.0 — §5.6 analysis and reporting, a client-onboarding runbook, all 27 refusal codes, and three corrections against shipped 1.2.26) plus proposals **054/055 → SHIPPED** with the registry lag named.
- 📦 **Versioning** — bumped to **1.2.27** across all version-bearing files (plugin header, `WP_MCP_AI_VERSION`, `WP_MCP_AI_PRO_VERSION`, `package.json`, readme.txt Stable tag). Pro addon: 1.2.27. Model catalog: **v2026.11.03** (251 models, 18 providers — zero diff). Tool count: **~360 base + ~1,403 Pro (~1,763 total — +1 Pro)** — base unchanged (`search_gmail` only gains parameters); Pro gains `get_gmail_threads`; the three new `packages/*` and the MCP Tool Pack register nothing in the plugin registry. Addon count: **34** (the **NV oOS MCP Tool Pack 0.1.0-alpha.1** joins; docs-hub stays 0.5.3). Coding-time skills: **96** (the new polyglot skill; three updated in place — schedule-manager, git-ops, sdk-v2; payload 45,897 B / 46,000). Security classes: **12**. Ten in-window `@since 1.2.28` tags corrected to 1.2.27. Stale build ZIPs removed: the 1.2.25 set (**30 files** — 9 root + 2 optional-components + 19 toolkit-addons); the 1.2.26 set stays as the fallback.

### 📋 Previous Releases

| Version | Date | Highlights |
|---------|------|------------|
| **v1.2.26** | Nov 2026 | Bridges share one `lib/forms-core` ingress ladder (verdict-equality CI oracle), Forge Bridge 0.4.0 idempotency + Astro Bridge 1.3.0 public submissions, Proposal 172 brand/composition gate, ECA directory launch, Laravel adapter relicensed proprietary, `lib/*` PHP 8.2 floor, depth-1 mirror snapshots + `tag-nvoos-release.yml` + Commit Identity guard; coding-time skills 95 |
| **v1.2.25** | Nov 2026 | Scoped database access toolkit (Proposal 167 — 11 read `db_*` tools + write gate), Mailjet `mailjet_mcp` remote-site connection, Laravel production-toolkit parity (317 `lib/core` tool classes), math family in the media worker (3.7.0), Design System 1.0.1 on wp.org, ten Astro skills (85 → 95); +14 Pro tool registrations |
| **v1.2.24** | Nov 2026 | Cross-language docs/licence contract (SPDX + purpose headers, 2,078-file ratchet, Docs Contract workflow); Laravel toolkit parity (document family, QMS lifecycle, docs corpus, OKF 2/2, tus uploads, agent-memory provenance); CRM 13/13, ECA 22/22 and the toolkit register; media worker xfade/Ken Burns; Astro Forge measured bands and publication gate; DeepSeek V4.1 Flash max_completion_tokens and remote-WP SKU resolution; coding-time skills 85 |
| **v1.2.23** | Nov 2026 | Machine principals and scoped PATs (default-deny route guard, approvals, manifest vetoes, 90-day expiry); estate-scoped budgets (`nvoos_budgets` + `BudgetGuard`, 429/503 before the provider call), turn ceilings and a file registry with private `GET /api/v1/files/{id}`; root security key as a real second credential (423) gating destructive ops, the machine allowlist and a skill manager; production-toolkit video parity (+6 video tools) with five worker defects fixed (one RCE reachable by uploading a video) and `publish_to_social` dry-run; tool governance and readiness evidence across 22+22+21 rows; the WPCS gate becomes a ratchet (errors and warnings, no stale slack); ten dashboards merge into seven; the checkout addon serves `/license/check` and `/license/activate`; Cognition 0.4.0 and forge-bridge 0.3.4; coding-time skills 85 |
| **v1.2.22** | Nov 2026 | Laravel admin parity (two-layer settings, one writer), routing telemetry + retention-bounded token rollups, `/ops/models` 251-model catalogue driving fallback and pre-flight limits, WordPress org teams + connected-app discovery, NV oOS WiFi 0.1.0 (addons 32 → 33), QuickBooks Client-ID connect, the AJAX guard that exposed 260 dead dispatches; coding-time skills 85 |
| **v1.2.21** | Nov 2026 | AI-safety harness port (Proposal 090-K — 27 classes/tools, four live defects fixed), readiness-manifest tool registration (223 classes), server-side safety defaults + posture catalogue, Laravel workflow/remote-site/QBO-MCP surfaces, classroom/ECA ports, `lib/core` PSR-12 (533 files), Astro Forge materialize/outage nets; coding-time skills 85 |
| **v1.2.20** | Nov 2026 | Generative-media capability registry (`media-model-catalog` v1.1.0, `media_model_capabilities`, `enhance_media_prompt`); Pro toolkit manifest engine (Proposal 090-B 4.1–4.7); commercial entitlement + read-only profile; Laravel parity stack incl. eight `nvoos_*` migrations; OKF engine hardening; CCT sync + ICS fixes; Service Exchange addon; Cognition 0.4.0; coding-time skills 85 |
| **v1.2.19** | Nov 2026 | Client-IP trust (one canonical resolver, proxy allowlist, right-to-left XFF) + public write-route target authorization; SPDX licence headers and the licence-boundary gate; Astro Forge managed tier, band extraction and the bootable deploy-tree gate; EZuite inventory columns; AJAX coverage audit; new `nvoos-forge-deploy` skill; coding-time skills 83 |
| **v1.2.18** | Nov 2026 | PHP 8.1 baseline + typed engine (PHPStan 8); packaging parity (`lib/core` in the combined ZIP, Download-ZIP matches); Proposal 129 CRM admissibility (+10 Pro); Astro Forge design rebuild + forge-bridge 0.3.0; QuickBooks Desktop MCP; Cognition memory layer; nvoos-design-import 0.1.0; gateway 0.3.2; KB-facts CI gate; coding-time skills 82 |
| **v1.2.17** | Nov 2026 | Astro storefront content & checkout wave (Proposals 104–108 — theme re-apply on swap, SSR PDPs, CSP, theme/shop globals, variant islands, `content_*` MCP slice, Pages/Posts workbench, Zag.js a11y components, checkout hardening) + embedded Store API checkout with Stripe Payment Elements (110) + native→Woo catalog migration (112); document OCR pipeline + DeepSeek-OCR tier (109/111); November model catalog **v2026.11.03** (251 models, 18 providers); MCP Gateway 0.3.1 + the new Claude Code gateway plugin (addons **31 → 32**); Pro Schedule Manager runs/reports + fleet card; coding-time skills 81 |
| **v1.2.16** | Nov 2026 | Deep-research reliability (validation gate, `research_status`/`research_result`/`research_cancel`, thinking-model ladder); Abilities MCP-adapter interop (raw `WP_Error`, pessimistic annotations); ChatGPT plugin directory + gateway OAuth go-live (MCP Gateway 0.3.0; new chatgpt-gateway-plugin 0.1.0); **Cognition 0.3.0** (rebrand, first-party console window, on-device screen OCR); Forge Bridge wp.org-ready + forge npm 0.1.1; glob 14.0.2 overrides; the Zed skill-catalog description budget fixed (51,016 → 46,304 B); addons **30 → 31**; coding-time skills 81 |
| **v1.2.15** | Nov 2026 | Astro Forge end-to-end (Proposal 096, Phases 0–4, MIT) + design-language import (098: `design_analyze`/`compare`/`plan`/`theme`) + Proposal 095 completion (nvoos-astro-mcp 0.2.0 CMS and ops slices, state-file durability, per-IP rate limits); console branding from the site title + opt-in Records browsing; `npx` bridge manager sessions (npm 0.1.0-alpha.5, `MCP_AI_LOGIN_URL`); MCP Gateway live on the official MCP Registry (0.2.0); Proposal 099 + PKCE harness; dictation release pipeline fixed (`nvoos-dictate-v0.2.0`); 44-alert dependency sweep incl. the astro-bridge zod 3→4 `.refin