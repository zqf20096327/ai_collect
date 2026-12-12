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

**NV oOS** is an AI assistant and **MCP server** framework with two runtimes: a **WordPress** plugin (GPL-3.0-or-later) and a **Laravel 12 / Octane** runtime (proprietary), both built on the shared MIT-licensed `lib/core` engine. It connects 18 model providers — OpenAI, Gemini, Anthropic, DeepSeek, Hugging Face, Cloudflare, OpenRouter, local Ollama and more — and exposes sites and apps as a Model Context Protocol JSON-RPC 2.0 endpoint (streamable HTTP + SSE).

**Version:** 1.2.32
**Release Date:** 2026-12-10

**See [§ Release History](#-release-history) for the 12 most recent releases; every older release is in the [Previous Releases table](#-previous-releases). Full detail: [CHANGELOG.md](CHANGELOG.md).**

**🆕 v1.2.32 Highlights:** **Canvas Studio** lands in `addons/media-studio` **0.8.0** — a layer-based, mask-first editing surface with a Konva stage, an edit graph (masters/compare/branch), Brand Lock contrast, async operations and signed composite export. **Nano Banana 3** adds five base image tools (`decompose_image_layers`, `vectorize_image_layers`, `upscale_image_nano_banana`, `segment_image_objects`, `generate_depth_map`) and hard-mask validation; two OKF tools join the base registry; the POD pipeline gains `print_master_preflight` and `print_product_match`; and the licence boundary gate now reads SPDX tags and rejects two licences on one file. Tool count: ~413 base + ~1,415 Pro (~1,828 — +7 base, +2 Pro); addons 34; skills 98.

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
> - [Addon Inventory](docs/project/ADDON_INVENTORY.md) — what each of 33 addons does and its status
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
| `includes/` | Core plugin classes — admin, assistants, tools, services, REST, security (12 infrastructure classes), providers (18 chat providers), harness, data, markup, measurement, skills, professions, teams, slash-commands, A2A/ACP protocols, federation, elementor, blocks, crawler, integrations |
| `lib/core/` | Framework-agnostic AI orchestration engine (nvoos/core): 32 domain contracts, 21 WordPress adapters, ChatOrchestrator, ProviderRouter, ToolRegistry, SkillRegistry — PHP 8.1+ |
| `addons/` | 34 installable addons (Pro, Chat SPA, Docs Hub, SaaS Controller, Cloud Worker, Cloudways Dashboard, Toolkit Shell, Canvas, Canvas Toolkit, Document Editor, Media Studio, Media Worker, Graphify, Comic Reader, NV oOS Astro Bridge, NV oOS WiFi, NV oOS MCP Tool Pack, Fleet Operator, Algorave, Cornerstone3D, Design System, Embedded, Fantasy Football, LibreChat, Schedule Anything Platform, Schedule Anything SPA, Tenant Router, Page Agent, Checkout API, mcp-wordpress-gateway, ChatGPT Plugin, ChatGPT Gateway Plugin, MCP Gateway, Claude Gateway Plugin) |
| `assets/` | Frontend JS/CSS, images, CSV templates, examples |
| `.agents/skills/` | 98 coding-time agent skills for Zed editor (20 wp-* WordPress plugin development patterns + 36 design-* skills incl. design-figma-to-elementor + 10 astro-* skills (astro-best-practices, astro-create-component, astro-content-collection, astro-add-integration, astro-docs-lookup, astro-migrate, astro-developer, astro-code-review, astro-triage, astro-writing-comments) + mcp-ai-wpoos-plugin operational guide + mcp-ai-wpoos-test-suite repair guide + mcp-ai-wpoos-updates maintenance guide + mcp-ai-wpoos-wporg-submission wp.org readiness guide + mcp-ai-wpoos-ecosystem-port port-loop guide + mcp-ai-wpoos-assistant-portability export/import guide + mcp-ai-wpoos-playground-demos Playground demo blueprint guide + mcp-ai-wpoos-dependabot-loop alert-triage guide + mcp-ai-wpoos-toolkit-audit per-toolkit hardening audit guide + mcp-ai-wpoos-toolkit-creation new-Pro-toolkit creation guide + mcp-ai-wpoos-toolkit-universalisation single-tenant→universal rework guide + mcp-ai-wpoos-toolkit-ingestion open-format data-ingestion playbook + mcp-ai-wpoos-spa-ui SPA UI stack & testing guide + mcp-ai-wpoos-spa-rest-contract console REST contract audit guide + mcp-ai-wpoos-checkout-integration purchase-flow client guide + mcp-ai-wpoos-content-graph-spa Content Graph explorer ↔ SPA port & auth guide + mcp-ai-wpoos-model-foundry corpus-foundry fine-tuning guide + mcp-ai-wpoos-dictation-app companion-app build/engines/verification guide + mcp-ai-wpoos-qb-desktop QuickBooks Desktop MCP ops guide + mcp-ai-schedule-anything-ops Schedule Anything SaaS ops guide + mcp-ai-artcraft-ops ArtCraft MCP operational guide + mcp-ai-wpoos-astro-storefront Astro storefront & bridge ops guide + mcp-ai-wpoos-astro-forge Astro Forge WP→Astro generator guide + mcp-ai-sdk-v2-server-ops MCP SDK v2 dual-era server ops guide + mcp-ai-wpoos-gateway-ops MCP Gateway (mcp.nvoos.pro) ops & registry-submission guide + mcp-ai-wpoos-service-exchange expert-deployment guide + mcp-ai-wpoos-git-ops repo git/PR workflow guide + nvoos-forge-deploy Velocity deploy & mirror-branch ops guide + mcp-ai-frappe-flow-provider Frappe Flow/LiteLLM provider integration guide + frappe-bench-validation Frappe bench validation & hardening guide + mcp-ai-wpoos-polyglot-boundary polyglot boundary doctrine guide) |
| `.bmad/` | 6 BMAD workflow agent YAML definitions + team composition config |
| `.context/` | Subsystem context files (10 topics + 5 templates) for agent session loading |
| `plugins/` | Standalone plugins: NVOOS Content Graph, NVOOS Content Graph AI, NVOOS Content Graph AI Platform, NVOOS Forge Bridge (0.3.4) |
| `packages/` | 23 NPM packages under `@nvdigitalsolutions` scope |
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

Real-time AI Orchestration Toolkit / Harness for **WordPress and Laravel** — **NV oOS** is a modular AI framework (Object-Oriented System) that connects your site's or app's data with 18 language-model providers: OpenAI, Gemini, Anthropic, DeepSeek, OpenRouter, Baseten, Kimi (Moonshot), Z.AI (GLM), DigitalOcean, NVIDIA NIM, Cloudflare Worker AI, Azure, Ollama, LM Studio, Hugging Face, and TypeSafe Jev (decision-only), plus local WebLLM and embedded engines. The same `lib/core` engine powers the **GPL-3.0-or-later WordPress plugin** and the **proprietary Laravel 12 / Octane runtime** (`lib/laravel-adapter`, `docker/laravel`), and both expose the same MCP surface. It allows you to create and manage AI Assistants that can interact with users, access site or application data, and perform custom tool functions.

### ✨ What's New at a Glance (v1.2.31)

- 🔒 **Seeding is one-shot, locked and idempotent.** The team and task-plan seeders queue a single unique Action Scheduler job instead of writing on `admin_init`; the new `WP_MCP_AI_Seed_Guard` takes an atomic lock, re-reads through the `notoptions` cache, caps inserts at `expected_count + 10%`, and marks a versioned gate only on success. Existing slugs are never duplicated or republished, and expected counts live in a new seed registry.
- 🤝 **CRM business profile and import gate (Proposal 191, +2 Pro).** One validated profile record with lineage, a suppression list, deliverability and pre-send gates, a profile-aware CSV import gate, and the `get_business_profile` / `update_business_profile` tools.
- 🛒 **WooCommerce 11 cart and checkout.** The Astro Bridge maps the renamed Store API cart and checkout payloads and emits on-site commerce events (bridge 1.3.2).
- 🎨 **Forge caching and a media manifest.** The managed/gate runtime hardens cache boundaries and prewarms pages, and the forge gains a shared media-manifest stage with `EditorialBand` plus cart, checkout and thank-you templates.
- 🩹 **Logging and packaging hygiene.** Dead `error_log()` calls route through the plugin logger, the page-agent header and Schedule Anything dist are re-synced, `minimatch` moves to 11.0.10, the root phpcs ruleset stops linting `plugins/*` with base conventions, and 56 accidentally committed temporary bridge-package files are removed.
- 📈 **Versioning** — **1.2.31**; tool count **~406 base + ~1,413 Pro (~1,819 total — +2 Pro)**; addons **34** (Astro Bridge 1.3.0 → 1.3.2); skills **98** (unchanged); model catalog **2026.12.07** (262 models / 18 providers).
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

- **18 language-model providers** — OpenAI, Gemini, Anthropic, DeepSeek, OpenRouter, Baseten, Kimi (Moonshot), Z.AI (GLM), DigitalOcean, NVIDIA NIM, Cloudflare Worker AI, Azure, Ollama, LM Studio, Hugging Face, TypeSafe Jev (decision-only), plus local WebLLM + embedded engines
- **~1,819 tool classes** (~406 base + ~1,413 Pro; live count via `WP_MCP_AI_Tool_Registry::get_tools()` is authoritative) registered through a singleton Tool Registry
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

### v1.2.26 — November 30, 2026

#### Bridges Share One Gate Ladder, Forge Composition System & the ECA Launch

- 🔗 **`lib/forms-core` becomes the one form-ingress contract (Proposal 171).** A WordPress-free, MIT package (`Nvoos\FormsCore`) with the ingress config, request snapshot, `Verdict`, field normaliser, fingerprint and four ports, over a gate ladder — origin, proxy trust, rate limit, honeypot, timestamp, body cap, captcha, idempotency, redirect. **Both bridges consume it through thin adapters** and **verdict equality is the CI oracle** (`bin/render-verdict-matrix.php`), so the two products can diverge on storage and licence but never on protection. It is enforced pure by `bin/check-domain-purity.php`, declared an MIT root in `bin/check-license-boundary.sh`, and tested in the `lib-suites` matrix.
- 🧭 **Proposal 171 records the product split.** The **Forge Bridge stays free, GPLv3 and standalone** on WordPress.org — no licence check, no gate, ever — while the **Astro Bridge is a separate product**, not a paid tier (a licence branch in the free artifact is wp.org **G5** trialware and **G6** "moving code out to justify a fee"). The new `.github/scripts/check-wporg-compliance.php` fails the build on licence machinery anywhere in the artifact, or rendered upsell copy on a page that actually registers admin UI; `composer run quality:wporg-compliance` runs it locally.
- 🛡 **Astro Bridge 1.3.0 — public form submissions land in the CMS.** The route runs the full ladder and stores one **private `nvoos_submission`** entry (list columns + read-only meta box under **Astro CMS → Form Submissions**, `show_in_rest => false`), with idempotent retries, a no-JS 302 back to the allowlisted `_redirect`, an open-redirect guard, and server-side sanitization that strips reserved routing/spam keys. **Forwarding headers are honoured only from the new Trusted proxies list** (IP/CIDR per line + filter), with `X-Forwarded-For` parsed as an ordered chain — the per-IP rate limit was previously bypassable by rotating a header. `Sec-Fetch-Site: cross-site` is rejected, 429s carry `Retry-After` + the IETF `RateLimit` fields, and `nvoos_bridge_form_submission` is the unified audit hook while the original hook still fires. **Proxied sites must add their proxy or all visitors share one 5/10-minute bucket.**
- 🧱 **Forge Bridge 0.4.0 — idempotency and a bounded read.** An `Idempotency-Key` header (quoted per the structured-field spec, or bare as Stripe/Adyen send it) or an `idempotency_key` field replays the first outcome within ten minutes; the same key with a **different** fingerprint is a **422**, never the original result. Request bodies are capped at **256 KB** — the field caps bounded the sanitized payload, not the read — and the origin/field checks now delegate to `forms-core`.
- 🎨 **Proposal 172 — Forge Brand & Composition System (Phase 0).** A shared composition vocabulary (gutter, balance, rhythm, lane split), a composition tier kept separate from measured facts, and a **brand-contract gate**: a DTCG semantic layer with a hole now fails instead of silently rendering the template default. `packages/nvoos-design-import`'s contrast audit grows a **`missing`** bucket (a role with no value is a **failure**, not "not checked") — the accent role had fallen through to the template's green `#0f6b4f`. The composition gate runs on every forged deploy, with an ink-fix loop and a weekly content review.
- 🏫 **A real managed site ships: the ECA Directory.** `examples/nvoos-astro-forge/sites/eca.json` builds **The British School in Colombo** activities directory (`eca.directory`, CMS at `cms.eca.directory`, managed tier behind the BFF proxy) — canonical activity URLs under `/activities`, the home/about/contact design pass, a scannable calendar whose month-grid count stacks under its date, collapsible mobile filters that hide the badge when no filter is active, an opt-in hero `h1`, repaired band composition and brand tokens, the measured 50px copy-panel inset, working kicker leading/tracking, the school's photos, and an opt-in Turnstile profile.
- 🖥 **Server-build rendering and deploy guards.** Data routes prerender on the server build and **every ECA page route is prerendered**; band text baselines are refreshed from materialised pages and skipped for a hand-designed front page; a structure gate scopes dead routes, serves redirects and blocks on page structure while resolving site assets; and `manage` sign-in accepts account passwords and a same-origin opaque origin. `@fileoverview` headers land across the forge and its gate modules.
- ⚖️ **The Laravel adapter is relicensed proprietary.** `nvoos/laravel-adapter` moves MIT → **Proprietary**: 125 PHP files carry `@license Proprietary` / `LicenseRef-Proprietary`, a new `LICENSE.txt` scopes the adapter, the README states licensed-customer distribution (never Packagist), and `bin/check-license-boundary.sh` now refuses **any** MIT or GPL declaration under the tree. The mirror sync moves to a **depth-1 snapshot commit** because the full-monorepo clone stalled on the ~68 GiB pack.
- 🐘 **Two PHP floors, documented and enforced.** `lib/*` requires **PHP 8.2** (`nvoos/core`, `nvoos/wordpress-adapter`, `nvoos/craft-adapter` — `readonly` classes) while the WordPress plugin keeps **8.1**; `nvoos-content-graph-ai` gates on 8.2 in its header, Composer `platform.php` and a runtime guard that returns before any autoloader or hook, and `nvoos/craft-adapter` resolves `nvoos/core` from `dev-main` because no 1.x tag exists on Packagist.
- 🔁 **Mirrors and commit identity.** Every `sync-nvoos-*` workflow replaces `git subtree split` + full clone with a depth-1 snapshot commit; a new **`tag-nvoos-release.yml`** cuts semver tags with tree-parity and tag-immutability checks; the content-graph-ai mirror is rewritten path-free and re-sourced from Packagist; and a **Commit Identity** workflow (`bin/check-commit-identity.sh`, `composer run quality:commit-identity`) rejects placeholder authors, committers and `Co-authored-by` trailers, stripping them from the nvoos-core mirror. The rule is written into `CLAUDE.md` and `docs/developer/git-identity-hygiene.md`.
- 📚 **Docs and CI.** Every `lib/*` package ships folder READMEs enforced by `bin/check-folder-readmes.php` (the `nvoos/core` layer counts refresh to **123** ports, **677** tools and 16 providers); `docs/developer/file-header-convention.md`, `folder-readme-convention.md` and `docs/project/BRIDGE-SELECTION.md` land; the **WPCS budget stops counting unfixable warnings**; the forge-bridge PHPCS ratchet is fixed; and new `forge-sites.yml` / `forge-content-review.yml` workflows gate forged deploys and copy.
- 📌 **Sub-projects and proposals.** Forge Bridge **0.4.0** and Astro Bridge **1.3.0** are the version-bearing moves; content-graph 1.0.12, -ai 1.0.4, -ai-platform 2.0.0, astro-forge 0.3.0 and astro-velocity 0.4.2 are unchanged. Proposals **171** (bridge product architecture — 14 decisions, 10 ratified owner calls, the `lib/forms-core` extraction and its licensing matrix) and **172** (forge brand & composition system) land as decision documents.
- 📦 **Versioning** — bumped to **1.2.26** across all version-bearing files (plugin header, `WP_MCP_AI_VERSION`, `WP_MCP_AI_PRO_VERSION`, `package.json`, readme.txt Stable tag). Pro addon: 1.2.26. Model catalog: **v2026.11.03** (251 models, 18 providers — zero diff). Tool count: **~360 base + ~1,402 Pro (~1,762 total — unchanged)** — `includes/`, the tool registry and the Pro registration file have a **zero diff**; the window is `lib/*`, the two bridges, `examples/` and docs. Addon count: **33** (no new addon; Astro Bridge 1.1.3 → 1.3.0). Coding-time skills: **95** (three updated in place — astro-forge, astro-storefront, git-ops; payload 45,658 B / 46,000 B). Security classes: **12**. The window's 37 `@since 0.1.0` tags are the new package's own line, so **no correction was owed**. Stale build ZIPs removed: the 1.2.24 set (**30 files** — 9 root + 2 optional-components + 19 toolkit-addons) plus the superseded `nvoos-astro-bridge-v1.1.3.zip`; the 1.2.25 set stays as the fallback.

### v1.2.25 — November 29, 2026

#### Scoped Database Access, Mailjet Connections, Laravel Parity Wave & Design System 1.0.1

- 🗄 **Scoped database access toolkit (Proposal 167).** Assistants query external **PostgreSQL, MySQL, MariaDB and SQLite** without being handed SQL. The portable kernel ships in the Pro add-on (`addons/pro/lib/database`, 60 files) with the shared gate and adapters in `includes/database/`. **Eleven read tools** — `db_list_connections`, `db_describe`, `db_profile_table`, `db_explain`, `db_select`, `db_aggregate`, `db_search`, `db_query`, `db_export`, `db_test_connection`, `db_audit_tail` — plus `db_propose_write` → `db_apply_write`. **No raw SQL by default:** `db_query` requires the `raw_sql` grant, is admitted **lexically** (`SELECT` / `WITH … SELECT` only, no `SET ROLE`, no file functions), executes on a prepared statement inside `BEGIN READ ONLY`, and runs as a role that cannot write. `db_export` is an asynchronous job. **Scopes come from the principal, never the payload** (`TenantResolverInterface`, so there is no `tenant_id` argument to widen); credentials at rest go through `WP_MCP_AI_Encryption`; connections reuse the **Remote Sites** store via `WP_MCP_AI_Connection_Resolver`; there are no persistent connections. Writes are **two-phase and off by default** behind `enable_database_writes`, the second gate being the scope's tiers — a site that never opted in has no write tool at all. The toolkit needs **PHP 8.2** while the plugin floor stays 8.1 (Proposal 170); `WP_MCP_AI_Db_Runtime` is the single availability gate, so an 8.1 site simply never loads it. Surfaces: the `enable_database_toolkit` toggle, an admin page, and a REST console controller that names which availability condition is unmet.
- ✉️ **Mailjet joins Remote Sites as `mailjet_mcp`.** One connection type, two shapes: a **credential source** (blank bridge URL) supplies the per-account key pair for `send_mailjet_email`, `get_mailjet_statistics` and `manage_mailjet_contacts`; an **MCP** connection adds the official server's read-only tool surface, referenceable from assistant MCP Apps. There is deliberately **no default endpoint** — `mailgun/mailjet-mcp-server` is stdio-only and registers GET verbs alone, so `examples/mailjet-mcp-http-bridge` ships the Streamable HTTP wrapper that makes the MCP shape possible, and sending stays on `send_mailjet_email`. The resolver **refuses to guess** between two assigned connections (a Mailjet key is effectively a subaccount, so a wrong auto-pick reports the wrong analytics or fails a send) and the new `list_mailjet_connections` tool names both.
- 📄 **Laravel production-toolkit parity (Proposal 164) — the largest wave yet: 317 new `lib/core` tool classes in ten families.** **Cloudways closes 60/60** (read-only inspectors, app-settings reads and writes, CNAME/CORS writers, server and app lifecycle, Git, integrations, analytics, six remainder). **Regulatory registration lands 50** (product master and writes, registration core and lifecycle, documents, validation, INCI and HS codes, compliance checks, expiry readers, forecast and expiry alerts, compliance and cost reports, analytics and the submission pack, workflow rules, notifications, requirements, timeline). **Chat channels 59** (Discord, Slack, Telegram, WhatsApp, Messenger, Google Chat, the eight Microsoft Graph tools, Twitter/X DM + webhook, Apple/iCloud gateways, the unified broadcaster), **orchestration 39**, **calendar/booking 37** (appointment core and triage, availability rules, event tools, notifications, booking links, schedule analysis, service catalogue), **ecommerce 28** (WooCommerce orders, products, price/stock, bulk product updater, bulk order status, order analytics, sales dashboard, top products, customers, segments, lifetime value, customer directory, subject-access export; Shopify Admin + catalog; Printful; shipping box packer and rate estimator; product/vehicle image validators; image composition and product actualization), **GTmetrix 27**, **math 9**, **database 13**. The Laravel runtime gains `OrderStore` (+ `NvoosOrder`/`NvoosOrderLine`), `ProductCatalog` (+ `NvoosProduct`/`NvoosProductVariant`) behind a new commerce contract, `CustomerDirectory`, and a QuickBooks report reader with a scoped paper-store export.
- 🧮 **The math family closes — in the sidecar.** `calculate_integral`, `calculate_derivative`, `simplify_expression`, `matrix_operations`, `generate_truth_table`, `evaluate_logic_gate`, `graph_function`, `solve_equation` and `render_math_equation` (over a real LaTeX renderer) run through new media-worker routes (`math.js` over `polynomial.js`, `integrate.js`, `graph-sample.js`, `chart-render.js`), taking the worker **3.4.0 → 3.7.0** across three PRs. Video generation becomes **submit-only** with a reference-frame animation route and per-site keys, and the **vision seam** is bound to a real inference contract instead of an unimplemented interface. The **memory scope gate is unconditional** — a scoped recall can no longer be bypassed by omitting the scope — and scope test ids are distinct so the gate is actually exercised.
- 🧭 **Measurement before porting.** Ecommerce slice 2 closes with **one register entry** after seven undecided tools are measured; the seven GTmetrix, three math and two image-worker routes are measured before they are ported; the F&B audit log lands while the **F&B import is deferred with evidence**; the vision seam is defined before it is bound. Every **declined** (never intended, subtracted from remaining) and **deferred** (blocked on a named prerequisite, stays in remaining) slug is recorded in `lib/core/resources/toolkit-parity-decisions.json` (**228** lines added in-window).
- 🎨 **Design System ships to WordPress.org at 1.0.1.** A standalone plugin with **zero hard dependencies**: one token source for `--nds-*` CSS, the block editor's Global Styles and branded email; a DTCG 2025.10 codec with aliases, cycle detection, `$root`, group `$extends`, `$deprecated`, `$extensions` and transactional import; a brand kit with JSON + printable HTML guide; a WCAG 2.2 contrast engine; focus-ring and target-size tokens; an email wrapper **off by default** with four delivery modes; five accessible templates; eight `nds_*` tools. AI generation goes through the **WordPress AI Client** — the direct OpenAI/Gemini HTTP path, the stored provider credential and the `AIProvider` Plugin Check row are gone. **1.0.1 exists because 1.0.0 was a development label that never published**, so the release is version literals only and the wp.org submission is distinguishable from the pre-submission mirror snapshot. In-window QA tooling adds `bin/audit-plugin-bug-classes.py` plus an advisory-only workflow for the runtime defect classes Plugin Check, PHPCS and a green unit suite cannot see.
- 🤖 **Ten Astro agent skills join the catalog (85 → 95)** — six build-side skills, `astro-developer`, and the contribution-workflow set (`astro-code-review`, `astro-triage`, `astro-writing-comments`). The description payload is **45,658 B** against the 46,000 B gate: **342 B of headroom**, so the next addition must trim first.
- 🩹 **CI, harness and mirrors.** PHPUnit data providers use **attributes** instead of the deprecated annotation; toolkit CI gates and **database suite discovery** are repaired; the docs contract **tolerates a deleted base ref** (a force-pushed mirror no longer fails the scope audit); the **WPCS warning budget** and the **post-merge Mailjet PHPUnit failures** are corrected; the site-health no-action test is **scoped to its page**; and the NDS per-email rebrand test names the filter it asserts. Mirror snapshots are now **named by plugin version** (rule recorded in `mcp-ai-wpoos-git-ops`), and the sync no longer hangs on a full clone.
- 📌 **Sub-projects and proposals.** Design System **1.0.1** (wp.org) and Media Worker **3.7.0** are the only version-bearing moves; content-graph 1.0.12, -ai 1.0.4, -ai-platform 2.0.0, Cognition 0.4.0 and astro-forge 0.3.0 are unchanged. Proposals **168** (multi-agent team scale + A2A conformance, with P0 plan and run-board schema), **169** (Design System wp.org brand ops) and **170** (PHP floor **stays 8.1**; the declared-vs-tested gap is closed by adding 8.1 to CI, with all nine servers measured across both Cloudways accounts) land as decision documents.
- 📦 **Versioning** — bumped to **1.2.25** across all version-bearing files (plugin header, `WP_MCP_AI_VERSION`, `WP_MCP_AI_PRO_VERSION`, `package.json`, readme.txt Stable tag). Pro addon: 1.2.25. Model catalog: **v2026.11.03** (251 models, 18 providers — zero diff). Tool count: **~360 base + ~1,402 Pro (~1,762 total — +14 Pro registrations)** — base unchanged (zero `includes/class-wp-mcp-ai-tool-registry.php` diff); the 14 are 11 read `db_*`, the two write-gated `db_propose_write`/`db_apply_write`, and `list_mailjet_connections`, while the window's **317** `lib/core` classes are dual-layer, described not counted. Addon count: **33** (no new addon; Design System 1.0.1 and Media Worker 3.7.0 verified across `package.json`, both health payloads and `WORKER_VERSION`). Coding-time skills: **95** (10 new). Security classes: **12**. The **31** in-window `@since 1.2.25` tags are correct and **no correction was owed** (every other new tag is a recorded `lib/core` / `lib/laravel-adapter` / addon / Pro-module convention). Stale build ZIPs removed: the 1.2.23 set (**27 files** — 6 root + 2 optional-components + 19 toolkit-addons) plus four superseded addon artefacts (design-system **0.3.0**/**1.0.0** and the orphans of the renamed `crocoblock-ds` and `funiq-bridge` folders).

### v1.2.24 — November 26, 2026

#### Cross-Language Docs Contract, Laravel Toolkit Parity, Forge Measured Bands & Media Composition

- 📜 **Cross-language documentation and licence contract (Proposal 166, P8–P12).** Every first-party TS/JS/Astro/Rust file now carries one **`SPDX-License-Identifier`** line equal to its nearest manifest (`.github/docs-scopes.json`, 13 scopes; `UNLICENSED` → `LicenseRef-Proprietary`) plus a **purpose header** — `@fileoverview` for TS/JS/Astro, `//!` for Rust — sized by file class: 1–5 lines for a module (responsibility, invariant, non-goal), 1–3 for a test or config, none for generated code. Never `@package` or `@since` in TS/Rust headers: ownership lives in the folder README, stability uses TSDoc release tags. **2,237 verified insertions across 2,247 in-scope files** (0 missing, 0 wrong), excluded from generated bundles. The contract is a **ratchet**, not a cliff: `.github/docs-budget.json` baselines the **2,078** files still missing a purpose statement so the gate fails on regression; `bin/check-file-docs.php` (+ `bin/lib/header-contract.php`) enforces the shape and `bin/check-license-boundary.sh` the licence split. The new **`Docs Contract`** workflow runs a self-test, a scope audit, the licence boundary, folder READMEs and **`--new-files-only` on PRs**. Rust keeps item docs best-effort (`missing_docs` **739** against a 300 threshold) while crate/module docs are enforced **153/153**, with three folder READMEs. Both bundlers (esbuild included) now emit the banner the artefacts already carried, and `REUSE.toml` records the mapping. Docs: [`file-header-convention.md`](docs/developer/file-header-convention.md) + `.context/templates/file-header-examples.md`, a row in `AGENTS.md`, a section in `CLAUDE.md` and the summary in `.context/conventions.md`.
- 📄 **Laravel production-toolkit parity (Proposal 164).** The **document family closes**: `generate_pdf` actually renders through a tiered `PdfDocumentComposer` with a **declared fidelity class** (a portable renderer never silently substitutes for a browser renderer), plus `ProPdfDocumentTool`, a shared `HtmlFormatter` and the invoice path; the spreadsheet pair gains its **write** half and the Excel route can freeze and compute; **archive is a state**, not a delete; `ProWordDocumentTool` ships; three portable document-generation tools close the tail; `pro_batch_ocr` becomes a loop over the worker's existing **extract → render → recognise** ladder; the ignored page window is fixed and vision OCR gets real page images. The **controlled-document register** is a lifecycle, not a schema — `DocumentLifecycle` writes `draft → review → approved → released → superseded → obsolete` **once** (ISO 9001 §7.5.2/§7.5.3, 21 CFR Part 11) and ten `qms_*` tools read from it. **Docs corpus** lands as `DocsCorpusInterface` + five `docs_hub_*` tools; **OKF closes 2/2** (a `FilesystemBundleLocator` supplies the missing bundle-name → root seam, `okf_enrich_site_content` writes one concept per record, and a hybrid router decides which store answers a knowledge question first). Media: `extract_audio` **copies** the stream instead of re-encoding (`reencoded: false` in the envelope), `transcribe_video` + `generate_video_captions`, video asset gaps read from the registry, and `resize_image_smart` closes image-production. Substrate: a **package-only install gets the file-identity columns** it writes (they had landed only in the app skeleton, so the adapter's Testbench suite threw on the first `store()`), `ext-fileinfo` is required, resumable uploads run over **tus core** (`nvoos_upload_sessions`), a file-derivative store and produced-file → source link land, retention is reported from a **trigger**, and agent memory gains **one nullable JSON provenance column** (ten capture fields had been vanishing under `success: true`) with `search()` finally returning the `metadata` key its contract documented.
- 🧭 **The toolkit register replaces guesswork.** `lib/core/resources/toolkit-parity-decisions.json` records every **declined** slug (not ported and not intended — subtracted from remaining) and every **deferred** one (blocked on a named prerequisite — stays in remaining) with its reason; `ToolkitParityDecisions` reads it in the runtime and `bin/toolkit-parity.php --write` regenerates the baseline while failing only when a served slug disappears. **CRM closes 13/13**, **ECA-management 22/22**, **F&B reaches 21/23** (two deferred with evidence), **paper-store 2/2**, **OKF 2/2**, `toolkit_cpt` lands as `list_types` + discovery (the five other actions already existed under other slugs), `capture_webpage_screenshot` moves to inline bytes, and four toolkits close outright.
- 🎬 **The media worker composes.** `xfade` + `acrossfade` join merge and slideshow — each transition's offset is **cumulative** (`offset_i = Σ(duration_j − transition_j)`), the pair is normalised before the cross-fade, names are looked up rather than relayed, and a latent **WebM bug** fell out of the work. **Ken Burns** motion adds the one `zoom` value that is not a boundary, **upscales before it pans** (a 1:1 pan shimmers) and measures both traps. Audio and video are accepted by the media library, stored audio resolves by `attachment_id`, and resumable uploads run over tus core.
- 🧱 **Astro Forge measures the band row.** A band is gated on its **content box**, not its container: the analyzer records its real surface, comparison matrix and **row** (direction, gap, lane measures), with **per-device lane tracks** so a structure a source hides at one width is honoured, plus a **measured-structure channel** and the vision verdict that feeds it. Elementor's container model is named once and its lanes recorded; the rebuild places a component band beside its measured media lane; and the band-box gate holds every band's box against the source. Two authorship rules fall out: a card that is really the band title is **folded** rather than duplicated, and a listing page is claimed by its **title**, not its slug (`Monday- Junior School` finally renders the Monday record set). `parseDays()` expands a day **range** (`Monday to Friday`, `Mon–Fri`, `through`/`thru`/`until`/`till`, wrapping the weekend) only when both words are day names, so a clock range and a hyphenated title are untouched.
- 🌐 **Managed sites and the publication gate (Proposal 165).** A forged managed site now honours the CMS **maintenance / coming-soon** state: the public sees a holding page, a signed-in manager sees the real site, and `/manage` **embeds** the CMS bundle rather than linking out. ECA is the first run and switches to the **managed** tier, its content source moves to the new CMS host, and the deploy runtime is enforced alongside an ECA course-schema fix. The managed **BFF is hardened end to end**: an allowlist is forwarded from the proxy, a relayed cache lifetime is capped, proxied media URLs are **stamped with the build** that produced them, and the managed media path is fixed end to end. `/manage` sign-in works end to end behind the proxy (www visitors and the slashed `/manage/` included), prerendered documents stay on a **server build**, un-slashed page URLs redirect to the canonical form, and the deploy skill warns against deploying from a stale base.
- 🩹 **Reliability and providers.** **DeepSeek V4.1 Flash** accepts the token budget under `max_completion_tokens` (`deepseek-flash`, `deepseek-v4-flash*`, `deepseek-v4.1*`; `deepseek-v4-pro` and legacy ids keep `max_tokens`) with a one-shot 400 self-heal, across the buffered path, real-time streaming, the **Pro research completion ladder** (which also learns OpenAI o-series / gpt-5), the `lib/core` clients and the Diagnostics probe. **Remote WP connections** resolve products and variations by **SKU** (`resolved_by: "sku"`, parent product in the reply, an explicit error for a variation-only SKU), and `include_variations` actually works now that payload items are normalised to objects. The console's **React #185** render loop and SSE stream loss are fixed, transcript storage bytes are cached so the poll cannot stall, and **ability registration** stops enumerating the tool registry on unrelated REST routes — `wp_abilities_api_init` fires on every REST request, and a bridge had loaded **999 PHP files / ~56 MB** to answer a `401` on a core route.
- 📌 **Sub-projects and CI.** forge-bridge **0.3.4** is live on WordPress.org (PCP 0/0 at full severity, 83/83 tests, 239 assertions, clean install with an empty `debug.log`, directory ZIP 16/16 identical); content-graph 1.0.12, -ai 1.0.4, -ai-platform 2.0.0, Cognition 0.4.0 and astro-forge 0.3.0 are unchanged by this release. The window adds the `Docs Contract` workflow and clears two Classroom PHPCS violations.
- 📚 **Skills.** Thirteen skills updated in place with no new directory: astro-forge gains five reference files (builder-4 parity gotchas, `/manage` sign-in, measured band typography/sticky, the 165 publication gate, shared-mirror deploy), `laravel-runtime` gains the Proposal 164 parity loop, `ecosystem-port` the Pro→Laravel vs Pro→CG boundary, and `git-ops`/`nvoos-forge-deploy`/`wp-abilities-api`/`wp-plugin-bootstrap`/`design-product-research`/`spa-ui`/`spa-rest-contract`/`checkout-integration`/`wporg-submission`/`astro-storefront` absorb the session lessons; three bundled mirrors are re-synced byte-identical.
- 📦 **Versioning** — bumped to **1.2.24** across all version-bearing files (plugin header, `WP_MCP_AI_VERSION`, `WP_MCP_AI_PRO_VERSION`, `package.json`, readme.txt Stable tag). Pro addon: 1.2.24. Model catalog: **v2026.11.03** (251 models, 18 providers — zero diff). Tool count: **~360 base + ~1,388 Pro (~1,747 total — unchanged; zero plugin-registry registrations)** — every new tool this window is a `lib/core` class served by the package registry (dual-layer rule: described, not counted). Addon count: **33** (unchanged — no `addons/**` header moved, Media Worker **3.4.0** in `package.json`, `src/index.js` health payloads and `WORKER_VERSION`). Coding-time skills: **85** (unchanged — 13 updated in place, three bundled mirrors re-synced). Security classes: **12**. Twenty in-window `@since` tags corrected from 1.2.23 to the shipping 1.2.24. Stale build ZIPs removed: the 1.2.22 set (**27 files** — 6 root + 2 optional-components + 19 toolkit-addons, no `.sha256` pairs this cycle); the 1.2.23 set stays as the fallback.

### v1.2.23 — November 25, 2026

#### Machine Principals, Estate Budgets, a File Registry, Video Parity & a WPCS Ratchet

- 🔑 **Machine principals and scoped credentials (Proposal 159, #8033–#8060).** `nvoos:machine-token` mints a personal access token with an explicit scope; `*` and `any` are refused because that is the owner's own authority, an assistant scope must resolve in the issuing estate, the owner must hold `manage_options`, expiry defaults to **90 days** on the 60–90 day PAT baseline, and every mint writes an audit row (a console run records `minted_by: console` rather than inventing an actor). The route guard is **default-deny**; rotation, revocation and execution ship with approvals in `nvoos_approvals`; the tool manifest's annotations **veto unattended use**; the expiry report gains a channel and a dedupe, is narrowed to machine credentials, can be acknowledged by an operator, and critical expiries escalate. The `/ops` allowlist has a picker and the credentials a panel.
- 💰 **Estate scope, budgets and turn ceilings (Proposals 152/154, #7947–#7971, #8124).** Tenant columns land on `nvoos_token_usage`, `nvoos_token_usage_daily`, `nvoos_harness_trace_records`, `nvoos_activity_events` and `nvoos_files`; the token view and harness traces are readable per estate; an assistant's model is scoped to the current estate and the chat assistant resolves **server-side**, so a client cannot name another estate's assistant. `nvoos_budgets` plus `BudgetGuard` run before the provider call at both chat routes, the assistant test probe and `AgentNodeRunner`: spend is `SUM(cost)` over the window, never a stored counter, so a budget and the cost pages cannot disagree; at or over the limit is **429 `budget_exceeded`** with window/spend/limit, an unreadable store is **503 `budget_unverifiable`** (under-reporting is over-spending), and zero means unlimited. Turn ceilings and queued schedule-run tracking land alongside.
- 🛡 **Security hardening (Proposal 189, #8142–#8154).** The **root security key** becomes a real second credential: stored as a hash with `Hash::check` (a legacy plaintext value verifies once and is re-hashed), proved by `X-Root-Key` or a 15-minute session grant, refused with **423** rather than 403 because the caller is authorised and is being asked for a second credential; every attempt is audited, `nvoos:root-key` is break-glass and deliberately ungated, and the first-key exemption is narrowed to the credential and its flag. It gates destructive operator actions, the machine allowlist and the **new skill manager** (#8154) — install/replace/delete with slugified folder names, targets re-resolved inside the root before every write, capped size/name/description, temp-write + rename, symlinks refused, and delete only when `SKILL.md` is the folder's only entry. CORS and request limits apply from settings, failed auth is locked out, SSE streams are capped, and security events and headers are recorded.
- 🗂 **File registry and media library (Proposal 162, #8155–#8162).** `FileStore` used to write bytes and return `crc32(path)` without inserting a row, so the id it returned could not be resolved and `upload_file` → `get_file_info`/`delete_file` never worked. It now inserts the row and returns its id; **visibility is a column, not a disk name**, so repointing a disk cannot reclassify existing files; the extension comes from the sniffed type and the basename is a ULID, so a caller's filename is never a path; delete removes both halves. A private file has no URL — `GET /api/v1/files/{id}` resolves the row inside the current estate (a foreign id is **absent rather than forbidden**) and serves it with `nosniff`, a sandboxing CSP and private caching, Range deliberately out of scope. Uploads, every image generator's bytes and content/media links all write through the registry; transforms persist, and the media library gains an estate and is writeable.
- 🧰 **Core tool surface and OKF (#8165–#8182).** `list_mcp_tools` reads the **live registry** rather than the manifest — the manifest says what may be served, the registry says what this host built — excludes itself, sorts by slug and reports the pre-page total so a paging client does not stop early; `mcp_server_info`, `get_system_logs` and `get_site_health` follow. Assistant portability becomes a tool surface (`create_assistant`, `duplicate_assistant`, `export_assistant`, `import_assistant` with the credential denylist stripped and `replaced_by` validated against the WordPress corpus), `analyze_image` analyses through the vision path, five tools share one completion seam, and core ships an OKF bundle writer exposed through operator routes.
- 🎬 **Production toolkit parity, video and gated social (Proposal 164, #8063–#8119, #8210–#8233).** Six video tools ride the worker's two-step contract — metadata, trim, compress, convert, resize presets, thumbnails — plus `transcode_video`, `add_watermark_to_video`, `merge_videos`, `create_video_from_images`, `optimize_for_platform` and `adjust_video_speed`. Reading that route exposed **five worker defects, all fixed**: `eval?.()` on ffprobe output (**remote code execution reachable by uploading a video**), shell strings interpolating caller values, a format interpolated into the output filename, no `+faststart`, and trim using input-side `-ss` so cuts landed on keyframes. The sixth defect was the host's — a filename checked by charset let `../../etc/passwd` through, so every segment is validated by name as well, with eight hostile names pinned. `publish_to_social` defaults `dry_run` to true, refuses `schedule` outright because a scheduled post fires with no human present, and spends its approval ticket exactly once. The image pipeline and document families, `html_to_pdf`, the capability-matrix probe, `send_group_email`, the dispatcher waterfall, agent orchestration (`create_agent_team` accepting the WordPress `task_type`), per-tool daily quotas, the estate-overlay profession catalogue, assistant-form parity and diagnostics for unbuildable servable tools port too.
- 🧭 **Tool governance (Proposals 160/161, #7961–#8120).** Readiness is triaged in four batches with provider fakes, and evidence is attached to 22 rows that already had tests, the 22 ContentStore-backed tools and the last 21 admin/queue tools; the vector-store batch polling fixture lands and the Silero-VAD leg is isolated. The HuggingFace dataset tools are **served on evidence** — per-tool tests plus a docum