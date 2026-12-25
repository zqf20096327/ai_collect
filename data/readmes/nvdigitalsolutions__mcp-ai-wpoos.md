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

**Version:** 1.2.42
**Release Date:** 2026-12-25

**See [§ Release History](#-release-history) for the 12 most recent releases; every older release is in the [Previous Releases table](#-previous-releases). Full detail: [CHANGELOG.md](CHANGELOG.md).**

**🆕 v1.2.42 Highlights:** **Proposal 233 ships two Pro toolkit tracks** — Architectural Design 3D/BIM (8 `arch_*` tools with a pure-PHP glTF fallback, `blender_3d` MCP tool group, optional Blender worker sidecar) and Video Production AI-generation depth (7 `video_*` tools, shot-list/storyboard/timeline CPTs, media-worker assemble + caption routes). **Astro Forge** gains a systematic **visual-parity loop** (Proposal 230 — profile visual contract + dependency-free SSIM score, per-page parity contracts, advisory design↔build class-set diff) plus the NUGL parity close-out. The **Laravel estate** adds **multi-channel messaging** (WhatsApp/Brevo/notify.lk connection types, a channel-agnostic send layer, and a signed WhatsApp inbound webhook). A **BOLA fix** enforces object-level access on the `embedded-client-config` / `vector-store-preload` endpoints, and **five wp.org plugins** gain commerce + MCP parity (Content Graph 1.1.0, Design System 1.0.3, Forge Bridge 0.9.0, Media Studio 1.0.3). Tool count **+15 Pro** ~413 base + ~1,486 Pro (~1,899); catalog 2026.12.20 (266 models, 18 catalog providers); addons **37** (new `blender-worker` 0.1.0); skills 103; security classes 13.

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
> - [Addon Inventory](docs/project/ADDON_INVENTORY.md) — what each of 36 addons does and its status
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
| `addons/` | 37 installable addons (Pro, Chat SPA, Docs Hub, SaaS Controller, Cloud Worker, Cloudways Dashboard, Toolkit Shell, Canvas, Canvas Toolkit, Document Editor, Media Studio, Media Worker, Media Worker Py, Blender Worker, Graphify, Comic Reader, NV oOS Astro Bridge, NV oOS WiFi, NV oOS MCP Tool Pack, Fleet Operator, Algorave, Cornerstone3D, Design System, Embedded, Fantasy Football, LibreChat, Schedule Anything Platform, Schedule Anything SPA, Tenant Router, Page Agent, Checkout API, mcp-wordpress-gateway, ChatGPT Plugin, ChatGPT Gateway Plugin, MCP Gateway, Claude Gateway Plugin, Shed Client) |
| `assets/` | Frontend JS/CSS, images, CSV templates, examples |
| `.agents/skills/` | 103 coding-time agent skills for Zed editor (20 wp-* WordPress plugin development patterns + 37 design-* skills incl. design-figma-to-elementor, design-stitch-design-framework + 10 astro-* skills (astro-best-practices, astro-create-component, astro-content-collection, astro-add-integration, astro-docs-lookup, astro-migrate, astro-developer, astro-code-review, astro-triage, astro-writing-comments) + mcp-ai-wpoos-plugin operational guide + hermes-mcp-orchestration + hermes-bmad-context + mcp-ai-wpoos-public-chat-bubble public-bubble hardening guide + mcp-ai-wpoos-test-suite repair guide + mcp-ai-wpoos-updates maintenance guide + mcp-ai-wpoos-wporg-submission wp.org readiness guide + mcp-ai-wpoos-ecosystem-port port-loop guide + mcp-ai-wpoos-assistant-portability export/import guide + mcp-ai-wpoos-playground-demos Playground demo blueprint guide + mcp-ai-wpoos-dependabot-loop alert-triage guide + mcp-ai-wpoos-toolkit-audit per-toolkit hardening audit guide + mcp-ai-wpoos-toolkit-creation new-Pro-toolkit creation guide + mcp-ai-wpoos-toolkit-universalisation single-tenant→universal rework guide + mcp-ai-wpoos-toolkit-ingestion open-format data-ingestion playbook + mcp-ai-wpoos-spa-ui SPA UI stack & testing guide + mcp-ai-wpoos-spa-rest-contract console REST contract audit guide + mcp-ai-wpoos-checkout-integration purchase-flow client guide + mcp-ai-wpoos-content-graph-spa Content Graph explorer ↔ SPA port & auth guide + mcp-ai-wpoos-model-foundry corpus-foundry fine-tuning guide + mcp-ai-wpoos-dictation-app companion-app build/engines/verification guide + mcp-ai-wpoos-qb-desktop QuickBooks Desktop MCP ops guide + mcp-ai-schedule-anything-ops Schedule Anything SaaS ops guide + mcp-ai-artcraft-ops ArtCraft MCP operational guide + mcp-ai-wpoos-astro-storefront Astro storefront & bridge ops guide + mcp-ai-wpoos-astro-forge Astro Forge WP→Astro generator guide + mcp-ai-sdk-v2-server-ops MCP SDK v2 dual-era server ops guide + mcp-ai-wpoos-gateway-ops MCP Gateway (mcp.nvoos.pro) ops & registry-submission guide + mcp-ai-wpoos-service-exchange expert-deployment guide + mcp-ai-wpoos-git-ops repo git/PR workflow guide + nvoos-forge-deploy Velocity deploy & mirror-branch ops guide + mcp-ai-frappe-flow-provider Frappe Flow/LiteLLM provider integration guide + frappe-bench-validation Frappe bench validation & hardening guide + mcp-ai-wpoos-polyglot-boundary polyglot boundary doctrine guide + flowhub-order-ahead Flowhub Order Ahead API guide) |
| `.bmad/` | 6 BMAD workflow agent YAML definitions + team composition config |
| `.context/` | Subsystem context files (10 topics + 5 templates) for agent session loading |
| `plugins/` | Standalone plugins: NVOOS Content Graph, NVOOS Content Graph AI, NVOOS Content Graph AI Platform, NVOOS Forge Bridge (0.8.0) |
| `packages/` | 30 NPM packages under `@nvdigitalsolutions` scope (includes the `nvoos-mcp-bridge` MCP relay and the `nvoos-acp` ACP stdio adapter) |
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

### ✨ What's New at a Glance (v1.2.42)

- 🏗 **Architectural Design 3D/BIM + Blender bridge (Proposal 233, Track A, #9138).** 8 Pro `arch_*` tools (`arch_create_scene_from_floor_plan`, `arch_export_gltf`, `arch_render_architectural_still`, `arch_render_panorama`, `arch_render_walkthrough_frames`, `arch_extract_scene_quantities`, `arch_check_render_job`, `arch_cancel_render_job`) with a pure-PHP glTF fallback, `mcp_ai_arch_scene`/`arch_job` CPTs, an optional `addons/blender-worker` sidecar and a default-OFF `blender_3d` MCP tool group.
- 🎬 **Video Production AI-generation depth (Proposal 233, Track B, #9138).** 7 Pro `video_*` tools (`video_manage_shot_list`, `video_generate_storyboard`, `video_assemble_timeline`, `video_burn_captions`, `video_select_thumbnail`, `video_generate_clips_from_shot_list`, `video_check_generation_job`) with `mcp_ai_vp_shotlist`/`timeline`/`job` CPTs and media-worker `/api/video/assemble` + `/api/video/burn-captions` routes.
- 🔁 **Astro Forge visual-parity loop (Proposal 230, #9134/#9142/#9146).** Profile-declared visual contract + dependency-free SSIM score, recursive MEASURE→DIFF→TRIAGE→NARROW→SCORE pass, per-page parity contracts, an advisory design↔build class-set diff, and the NUGL parity close-out.
- 📨 **Laravel estate multi-channel messaging (#9149–#9153).** `whatsapp` / `brevo` / `notify_lk` remote-site connection types, a channel-agnostic send layer, and a WhatsApp inbound webhook (GET `hub.challenge` verification + constant-time `X-Hub-Signature-256` HMAC).
- 🔒 **BOLA fix (#9127).** `embedded-client-config` and `vector-store-preload` enforce object-level assistant/profession visibility; the remaining `get_assistant_configuration()` call sites stay tracked in #9128.
- 🧩 **wp.org plugin commerce + MCP parity (Proposal 232, #9135).** Content Graph **1.1.0**, Design System **1.0.3**, Forge Bridge **0.9.0**, Media Studio **1.0.3** gain the vendor-checkout purchase flow + a standalone `/mcp` endpoint; `nvoos/wifi` is re-licenced proprietary.
- 📈 **Versioning** — **1.2.42**; tool count **+15 Pro — ~413 base + ~1,486 Pro (~1,899 total)**; addons **37** (new `blender-worker` 0.1.0); skills **103**; security classes **13**; base REST controllers **37**; model catalog **2026.12.20** (266 models / 18 catalog providers) plus **Unsloth** as the 19th chat provider.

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
- **~1,899 tool classes** (~413 base + ~1,486 Pro; live count via `WP_MCP_AI_Tool_Registry::get_tools()` is authoritative) registered through a singleton Tool Registry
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

### v1.2.42 — December 25, 2026

#### Architectural 3D/BIM & Video Toolkits, Forge Parity Loop, Estate Messaging & wp.org Plugin Parity

- 🏗 **Architectural Design 3D/BIM + Blender bridge (Proposal 233, Track A, #9138).** 8 Pro `arch_*` tools (`arch_create_scene_from_floor_plan`, `arch_export_gltf`, `arch_render_architectural_still`, `arch_render_panorama`, `arch_render_walkthrough_frames`, `arch_extract_scene_quantities`, `arch_check_render_job`, `arch_cancel_render_job`) — pure-PHP glTF fallback, `mcp_ai_arch_scene`/`arch_job` CPTs, optional `addons/blender-worker` 0.1.0 sidecar (JSON-lines bridge, path confinement), default-OFF `blender_3d` MCP tool group.
- 🎬 **Video Production AI-generation depth (Proposal 233, Track B, #9138).** 7 Pro `video_*` tools (`video_manage_shot_list`, `video_generate_storyboard`, `video_assemble_timeline`, `video_burn_captions`, `video_select_thumbnail`, `video_generate_clips_from_shot_list`, `video_check_generation_job`), `mcp_ai_vp_shotlist`/`timeline`/`job` CPTs, media-worker `/api/video/assemble` + `/api/video/burn-captions` routes.
- 🔁 **Astro Forge visual-parity loop (Proposal 230, #9134/#9142/#9146).** Profile-declared visual contract + dependency-free SSIM score, recursive MEASURE→DIFF→TRIAGE→NARROW→SCORE pass, per-page parity contracts, advisory design↔build class-set diff, and the NUGL parity close-out (designed article, dosage calculator, front-pages world viewer, shop pagination, category aliases, footer addresses).
- 📨 **Laravel estate multi-channel messaging (#9149–#9153).** `whatsapp` / `brevo` / `notify_lk` remote-site connection types, a channel-agnostic `ChannelSender` layer, and a WhatsApp inbound webhook (GET `hub.challenge` verification + constant-time `X-Hub-Signature-256` HMAC).
- 🔒 **BOLA fix (#9127).** `embedded-client-config` and `vector-store-preload` enforce object-level assistant/profession visibility; remaining `get_assistant_configuration()` call sites tracked in #9128.
- 🧩 **wp.org plugin commerce + MCP parity (Proposal 232, #9135).** Content Graph **1.1.0**, Design System **1.0.3**, Forge Bridge **0.9.0**, Media Studio **1.0.3**; `nvoos/wifi` re-licenced proprietary (#9136).
- 📈 **Versioning** — **1.2.42**; tool count **+15 Pro — ~413 base + ~1,486 Pro (~1,899 total)**; addons **37** (new `blender-worker` 0.1.0); skills **103**; security classes **13**; base REST controllers **37**; model catalog **2026.12.20** (266 models / 18 catalog providers) plus **Unsloth** as the 19th chat provider.

### v1.2.41 — December 25, 2026

#### Content Graph Continuous Lens, ShedCloud Client Tier, gpt-6 Research Fix & Skill Placement Guard

- 🕸 **Content Graph 1.0.14 continuous lens exploration (Proposal 231, #9108/#9111).** Six additive, opt-in capabilities: lens/present mode (`visual_lens_enabled`), depth-field focus (`visual_depth_focus`), view presets (`views` / `nvoos_content_graph/views`), basis chips (`visual_color_by`), cluster level-of-detail (`visual_cluster_mode`) and an auto-pilot tour (`visual_tour_enabled`, reduced-motion gated, off by default); new shortcode atts `lens`, `depth_focus` and new `visual_config()` keys. Two Proposal 065 npm packages (`nvoos-graph-theme`, `nvoos-content-graph-client` 1.1.0) and an optional `graph-showcase` forge template land alongside. The release was briefly named 1.1.0 then corrected to 1.0.14 per the wp.org live-version rule.
- ☁️ **ShedCloud client-app tier (Proposal 200) + gateway tool-prefix validation (Proposal 225, #9104).** New `addons/shed-client` 0.1.0-alpha.1 (MIT MCP client — stdio→streamable-HTTP shim, tool-policy mirror with drift gate, write gate requiring `confirmed: true`) and `examples/nvoos-shed-pilot`; the MCP Gateway rejects a tool name prefixed for a site the caller's key is not bound to instead of forwarding it (3 new tests). `astro-forge` and `astro-storefront` skills split over-size SKILL bodies into `reference/`.
- 🛠 **`research_product` gpt-6 `max_completion_tokens` 400 fix (#9102).** The shared research-completion trait now matches `/^gpt-[5-9](?:\.|$)/` plus o-series (gpt-4.1 unchanged), and the OpenAI client gains a one-shot 400 `Unsupported parameter` self-heal mirroring the DeepSeek client.
- 🔐 **npm security advisories (#9107/#9112/#9113).** Twelve advisories patched (`parse5` 8.1.1, `es-toolkit` 1.53.1, `sanitize-html` 2.18.2, `hono` 4.13.26, `domutils` 4.1.2, `postcss-selector-parser` 7.2.1); override floors raised (`axios` 1.23.0, `http-cache-semantics` 4.3.0) in five trees; `saas-controller` npm 10 `ci` fixed (range-keyed overrides → plain key form). `domutils` 2.x/3.x → 4.1.0 stays deferred (cross-major, cheerio-incompatible).
- 🖼 **Media Studio Live Preview + NV Digital palette + WooCommerce docs (#9109/#9110/#9103).** wp.org Playground blueprint (`addons/media-studio/.wordpress-org/blueprints/blueprint.json` + seed), regenerated listing art on the NV Digital palette, readme trimmed under the 2,500-char cap; the WooCommerce `set_id()` attribute trap is documented in `.context/conventions.md` (tool noted-only).
- 🎓 **Skills (#9100/#9105/#9106).** `design-stitch-design-framework` (Google Stitch MCP → 6-stage DESIGN.md pipeline), `hermes-mcp-orchestration` + `hermes-bmad-context` (Proposal 222 — Composio removed from the host), and `validate-skill-placement.mjs` guarding shared repo skills against client identifiers.
- 📦 **Versioning** — bumped to **1.2.41**. Tool count **unchanged**: ~413 base + ~1,471 Pro (~1,884). Model catalog 2026.12.20 unchanged (266 models, 18 catalog providers); addons **35 → 36** (new shed-client 0.1.0-alpha.1; content-graph 1.0.13 → 1.0.14); packages **28 → 30**; coding-time skills **100 → 103**; security classes **13**; base REST controllers **37**. Stale 1.2.39 build ZIPs (30 files) removed; 1.2.40 stays as the fallback.

### v1.2.40 — December 22, 2026

#### Robotics Mathematics Pro Toolkit, Python Media-Worker Sidecar, Docs Hub 0.17.2 & Dictation Unsloth Provider

- 🤖 **Robotics Mathematics Pro Toolkit (Proposal 220, #9090/#9091).** **18 `robo_math_*` Pro tools** gated by `enable_robotics_math_toolkit` — rotations, transforms, forward/inverse kinematics, Jacobian, workspace, triangulation, LiDAR-to-points, sensor fusion, Kalman filter, path/obstacle/trajectory planning, PID step, simulate-step-response, RL policy evaluation, reward aggregation and a deterministic SVG plot. Pure-PHP, advisory and off-robot, REP 103 conventions, 20-fixture oracle catalog; wired into the Pro module registry, settings, schedule/workflow presets, coverage manifest and capability-flag catalogue.
- 🐍 **Python media-worker sidecar (Proposal 221, #9092).** New `addons/media-worker-py` 0.1.0 (Python 3.13, uv-locked, `LicenseRef-Proprietary`) — 2D geometry, CRS, barcode decode, audio analysis and audio metadata over token-authed routes; the Node media worker proxies it (`src/routes/python.js`) and CI runs 35 pytest cases.
- 🛰 **Fleet Operator + Hermes orchestration (Proposals 219 & 222, #9087–#9089).** Operator MCP loop unblocked (`wp_mcp_ai_default_assistant_for_request` filter, `wp_mcp_ai_tool_call_full_registry_when_unscoped`), Hermes on Cloudways documented, NV oOS WebUI bundle (`extensions/nv-oos-webui-ops`), Proposal 222 MCP-first orchestration plan.
- 📚 **Docs Hub 0.17.2 (#9080).** Directory links resolve to their landing page (`<dir>/readme` → `<dir>/index` → `<dir>`).
- 🎙 **Dictation app Unsloth provider (#9082–#9084).** Unsloth joins the Stage-2 polish chain; the app releases 0.6.0 with a full-feature-union Tauri default.
- 📦 **Versioning** — bumped to 1.2.40. Tool count **+18 Pro**: ~413 base + ~1,471 Pro (~1,884). Catalog 2026.12.20 unchanged (266 models, 18 catalog providers). Addons **35** (Docs Hub 0.17.2, new media-worker-py 0.1.0); packages **28**; coding-time skills **100**; security classes **13**; base REST controllers **37**. One in-window `@since 1.2.37` in `includes/class-wp-mcp-ai-rest.php` corrected to 1.2.40. Stale 1.2.38 build ZIPs (30 files) and the superseded docs-hub 0.17.1 ZIP removed; 1.2.39 stays as the fallback.

### v1.2.39 — December 21, 2026

#### Model Catalog 2026.12.20, MCP Gateway 0.6.0, Docs Hub 0.17.1 & Astro Forge Operator Controls

- 🗓 **Model catalog 2026.12.20 (#9054).** 266 models across 18 catalog providers — new `gpt-6.3-astra`, `gemini-helium`, `gemini-live-1`/`-duplex-1`, `gemini-transcribe-1`/`-live-1`, `gemini-decision-1`/`-2`, `gemini-nano-banana-3`; `gpt-5` family + `gemini-4-argon` retired with migration entries; new optional `modality` field (19 non-chat entries) with chat-only `get_models_by_provider()` default; Laravel mirror, pricing tables and model docs refreshed.
- 🛡 **MCP Gateway 0.6.0 (Proposal 215, #9056).** Route-ladder failover (`GATEWAY_ROUTE_LADDER`), breaker (`GATEWAY_BREAKER_THRESHOLD`/`GATEWAY_BREAKER_COOLDOWN_MS`), `GET /admin/route`, `GATEWAY_ADMIN_TOKEN_PREVIOUS`, `operator_token_stale` classification + `auth_expired` audit event, resilience env + runbook.
- 📚 **Docs Hub 0.17.1 (#9042, #9043, #9047, #9049, #9051, #9077).** Sidebar folder tree, design-system branding, lint accuracy pass, broken-link out-of-scope filter; 0.17.1 fixes react-markdown v10 callout and inline-code rendering.
- 🏗 **Astro Forge operator controls (#9062–#9072).** Proposal 216 site MCP tool allowlist / kill switch / Connect AI menu, publication-gate Coming-soon triage, shared-mirror deploy notes, ECA media-proxy error-page hardening and theme e2e menu drive.
- 🎨 **Learning-repo patterns (Proposal 216, #9073).** Storefront cart math, ECA detail accessibility, cart UI states, `misk-example` NDS preset.
- 🎙 **Dictation app Stage-2 provider chain (#9060, #9061).** `cleanup.provider_chain`, per-slot `ProviderEntry.model`, `LadderProvider`, startup warm-up.
- 🧰 **Tooling (#9074, #9076).** `bin/check-content-html.php`, wp.org runner scripts, refreshed release artifacts.
- 📦 **Versioning** — bumped to 1.2.39. Tool count unchanged: ~413 base + ~1,453 Pro (~1,866). Model catalog **2026.12.20** (266 models, 18 catalog providers); addons **34** (Docs Hub 0.17.1, MCP Gateway 0.6.0); packages **28**; coding-time skills **100**; security classes **13**; base REST controllers **37**. One in-window `@since 1.2.38` in `includes/class-wp-mcp-ai-model-config.php` corrected to 1.2.39. Stale 1.2.37 build ZIPs (30 files) and the superseded docs-hub 0.13.0–0.17.0 ZIPs removed; 1.2.38 stays as the fallback.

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
### 📋 Previous Releases

| Version | Date | Highlights |
|---------|------|------------|
| **v1.2.30** | Dec 2026 | Frappe Product Suite, OpenAI-compatible estate facade, native Frappe bridge + bench gate, print-on-demand/storefront reporting, F&B reservations (+2 Pro), Complete Console parity, dompurify 3.5.1; +46 base tools |
| **v1.2.29** | Dec 2026 | Places Directory Toolkit (Pro + lib/core — `place_providers`, Tripadvisor/Booking/Uber Eats partner terms), Pilot readiness Phase 0 (policy/eval/audit chain, `db_*` resource plane), Kitesurf render backend (Proposal 178), Design System 1.0.2 clears wp.org; +1 Pro → ~1,769 tools, 34 addons, 96 skills |
| **v1.2.28** | Dec 2026 | Classical ML engine (Proposal 176 — `ml_train`/`ml_predict`/`ml_evaluate`/`ml_list_models`/`ml_job_status`, +5 Pro), Cognition 0.5.0 Capture Studio, Forge Bridge Playground preview, NV oOS Cloud hardening, PHP 8 REST fatal fix |
| **v1.2.27** | Dec 2026 | Polyglot boundary doctrine (Proposal 174), cross-language MCP clients, Gmail noise suppression and scheduler leases |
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
| **v1.2.15** | Nov 2026 | Astro Forge end-to-end (Proposal 096, Phases 0–4, MIT) + design-language import (098: `design_analyze`/`compare`/`plan`/`theme`) + Proposal 095 completion (nvoos-astro-mcp 0.2.0 CMS and ops slices, state-file durability, per-IP rate limits); console branding from the site title + opt-in Records browsing; `npx` bridge manager sessions (npm 0.1.0-alpha.5, `MCP_AI_LOGIN_URL`); MCP Gateway live on the official MCP Registry (0.2.0); Proposal 099 + PKCE harness; dictation release pipeline fixed (`nvoos-dictate-v0.2.0`); 44-alert dependency sweep incl. the astro-bridge zod 3→4 `.refine()` fix; two new skills (**79 → 81**); content-graph 1.0.12 mirror |
| **v1.2.14** | Oct 2026 | Astro storefront lands (Proposals 092 + 095) — bridge rename + `/manage` cookie-auth restored, DTCG token pipeline + `nvoos-astro-mcp`; F&B multi-connection Drive routing (093); Google Workspace fallback + restricted-assistant settings grant; MCP gateway policy layer (094); commerce tabs regrouped; asset-leak and OKF ordering fixes; three new coding-time skills (76 → 79) |
| **v1.2.13** | Oct 2026 | Dify parity gap-fill (workflow DSL export/import, prompt versioning, ordered fallback chains, OTel GenAI spans + opt-in OTLP exporter, annotation store + `export_annotation_dataset`); console pagination/loading states/role gating; magic-link session identity + Breeze cache exclusions; OAuth `redirect_uri` encoding + Remote Sites assistant scoping; Proposals 091/092; +1 Pro; coding-time skills 76 |
| **v1.2.12** | Oct 2026 | Magic-link sign-in (CSPRNG tokens, 15-min single-use, anti-enumeration, rate limits); native addon islands replace iframes (docs-hub, media studio, document editor); registry-backed assistant tool picker; console Connections page over `mcp-ai-pro/v1/remote-sites`; commerce console surfaces; tool-schema bounds sweep (763 integer fields, 8 object maps, 7 root combinators); console fixes (records 404, settings contract, dark mode, Paper Store); coding-time skills 76 |
| **v1.2.11** | Oct 2026 | Velocity caching layers + backend shared-cache opt-in; SSE long-run offload (Proposal Phase 4b); Complete Console login, sign-out and session-expiry gate; console REST bridges fixed on front-end requests; profession ballooning fixed; dependency advisory sweep (67 of 74 alerts closed); Proposal 086 chat transport; content-graph 1.0.12; coding-time skills 76 |
| **v1.2.10** | Oct 2026 | Console migration Phase 5b–5d (cost/analytics/blueprints/command-centre bridges) plus the React hook-order and blueprints-500 crash fixes; server transcript storage meter; dependency advisory sweep (14 of 16 alerts closed); full tracked-bundle rebuild after 13 days of lockfile-only staleness; standalone SPA endpoint sync; spa-ui rebuild discipline, dependabot Step 7 and the Schedule Anything WebShield failure class; coding-time skills 76 |
| **v1.2.9** | Oct 2026 | Complete Console Velocity app (Proposal 083) + the admin-console migration Phases 0–4d (Proposal 084 — feature flags, schema-driven settings, ops/diagnostics/token-manager, P9 Schedule Manager + Workflow Builder) and nine SPA/REST contract fixes; Schedule Anything full visibility (platform 0.1.2 — live `sa-tools` palette, tier/entitlement facets, flowhub + shopify-sync rows); magic-login routes, opt-in debug logging, memory-graph bridge seams; vite 8.2.4 + hono ≥4.13.11; coding-time skills 76 |
| **v1.2.8** | Oct 2026 | Schedule Anything presets/toolkits REST API + Platform single-site self-provisioning (0.1.1); F&B ingest × media-worker offload + Excel serial-date fix; MCP OAuth authorize hardening (exact redirect URIs, nonce-bound consent); WP-CLI integration gaps closed (40-toolkit settings map); chat composer vertical expansion; Gmail body/attachment text; dictation macOS universal builds + boot smoke; Schedule Anything Velocity app; `handlebars` advisory |
| **v1.2.7** | Oct 2026 | F&B universalisation + open-format ingestion (Proposal 078 — tenant profile, token renderer, CSV/PDF report exporter, `fnb_export_report`); Sinhala-native TTS (`generate_sinhala_speech`); Pro SPA multi-page expansion (docs/media/documents framings); dictation-app skill bundling (base bundled 77); tool-schema `required`/`properties` hardening for DeepSeek; Google Workspace unification + native Sheets reading; framed SPA credential auth + keep-alive hub tabs; `@modelcontextprotocol/sdk` 1.31.0; +1 base +1 Pro |
| **v1.2.6** | Oct 2026 | Drive OAuth restored (`drive.readonly` alongside `drive.file`); F&B Sheets-worksheet reader + 18-table CSV dataset + workbook fallback; Drive 400 body logging + `folder_id` clear; self-hosted OCR vLLM contract rewrite; dictation browser agent (CDP ReAct + HITL) + FastConformer engine; NV oOS multi-SPA hub + Pro SPA v2 fixes; shell-quote advisory |
| **v1.2.5** | Oct 2026 | GTmetrix × WPCode performance toolkit (Proposal 068 — 24 Pro tools incl. `list_wpcode_snippets`); F&B Phase 9 (10 Pro tools — CPT backends + purchase requests); dictation-app hardening wave (0.2.0, Credential Manager backend, whisper speed fix); local LLM polish + video input; vision object detection + VLM label polish; two new skills (71 → 72); +34 Pro |
| **v1.2.4** | Oct 2026 | MCP client-quirk hardening (Proposal 066 — the `WP_MCP_AI_Tool_Schema_Auditor`, skip-with-reason, `listChanged`); nvoos-chart recipe rendering (29 chart types, +1 base `create_chart_fence`); Model Foundry Phase 1 (Proposal 067 — the consent fail-closed Corpus Foundry, +3 Pro exporters); Content Graph explorer page in the Pro SPA; standalone SPA deploy/auth hardening + static-server headers; F&B toggle fix; user-directed partial `@since` reconciliation; three new skills (66 → 69); +1 base +3 Pro |
| **v1.2.3** | Oct 2026 | CORS same-origin enforcement (`WP_MCP_AI_CORS_Guard`, the 12th security class); standalone SPA WordPress login via Application Passwords (Proposal 064); OOS streaming CORS + credential-scoped REST auth fixes; schedule-manager multi-recipient `notify_email`; standalone SPA cookie mode + production proxy + `.env` loading; npm ESM dist fixes (three packages alpha.4, publish deferred); build/deploy fixes |
| **v1.2.2** | Oct 2026 | Chat profiles with server-enforced read-only mode (Proposal 015, the 11th security class); F&B assistant packs A1–A4; Google OAuth production readiness (`drive.file`, Minimal Calendar, revocation); Pro SPA v2 fixes; workflow-builder TS parity + full JS rebuild; docs-hub 0.5.3 + content-graph 1.0.10 sub-project ships |
| **v1.2.1** | Oct 2026 | Version jump 1.1.99 → 1.2.1; Food & Beverage Pro Toolkit (Proposal 062 — 21 gated `fnb_*` tools, 20/20 Check-totals oracle); Docs Hub content tools (5 `docs_hub_*` Pro tools); `mcp_server_info` (+1 base); Docs Hub checkout upsell (0.5.1 → 0.5.2); skill-catalogue gap fixes; Elementor partial-deploy warnings; content-graph 1.0.9; three new coding-time skills (63 → 66); +1 base +26 Pro |
| **v1.1.99** | Oct 2026 | SPA UI stack enhancement (Proposal 060: toolkit-shell 0.3.0, schedule-anything-spa 0.2.0, shipped vitest suites); MCP Gateway OAuth 2.1 resource server (RFC 9728, Phase 1, zero-dep JWT); Docs Hub Playground demo + wp.org Live Preview; gateway listing prep + icon + Claude Code plugin; Figma skills in the default catalogues + catalogue-gap fixes; Gmail body extraction; Complete-ZIP blueprint stripping fixed; Fleet Operator token masking |
| **v1.1.98** | Oct 2026 | Figma-to-Elementor design-to-build pipeline (Proposals 057–059, coding-time skills 62 → 63); Unified Blueprints release-build + gating fixes; gateway sync dispatch + changelog; dependabot sweep (138/166 alerts, 28 deferred in #6930); memory-leak & unbounded-growth hardening (29 findings, PR #6937) |
| **v1.1.97** | Oct 2026 | ECC-inspired agent-harness enhancements (Proposal 056: cascade routing on both engines, `run_assistant_eval` + `scan_assistant_security` +1 base each, hook profiles, session distiller, `suggest_workflows_from_history` +1 Pro); OOS parity gaps closed (35 → 38 features, parity-check CI); MCP Gateway protocol negotiation; 23-package public npm publish wave |
| **v1.1.96** | Oct 2026 | nvoos-mcp-bridge npx package (Proposals 054/055) + Fleet Operator config generators; MCP Gateway addon 0.1.0 (public fleet MCP endpoint, inventory #31); per-request memory cut + bootstrap hardening (lazy tool registry, catalog-migration short-circuit, Pro option autoload fixes, 42 vs 74 MB A/B); media-worker runtime version strings fixed |
| **v1.1.95** | Oct 2026 | Real image processing for the four placeholder tools (worker 3.3.0 → 3.4.0, Sharp + provider edit traits); nine-toolkit hardening wave (unguarded shell calls, nonexistent Gemini method, directory traversal closed); toolkit labels for `list_mcp_tools`; inter-step SSE keepalives; new `mcp-ai-wpoos-toolkit-audit` skill |
| **v1.1.94** | Oct 2026 | ChatGPT Plugin addon + OAuth 2.1 resource-server (Proposal 053, `nvoos_get_profile` +1 base, addon #30); Decision-Scope Guard (Proposal 052 + `ScopeDeclared` sniff); toolkit MCP grant runtime enforcement + OOS chat parity; FlowHub MCP OAuth login proxy; safe-mode REST error masking (correlation `ref`); Site Health fatal/false-positive fixes + Docker hardening; markdown-it bounded-floor bump |
| **v1.1.93** | Oct 2026 | Media worker fleet status monitoring (worker 3.2.0 → 3.3.0, +2 base `get_fleet_status`/`get_site_uptime`); WP-CLI parity & hardening (Proposal 050); FlowHub MCP Apps surfacing; Financial Planner OpenStock parity (Proposal 051, +3 Pro); October 2026 model catalog (v2026.10.03, 18 providers — Z.AI joins); schedule/Media Studio 0.6.1/validators fixes; undici advisory |
| **v1.1.92** | Oct 2026 | Media Studio AI fashion production suite (addon 0.1.0 → 0.6.0, 8 Pro `fashion_*` tools); inline vision data URLs (base64 via the WP server, 2048px cap); provider content + credential edge-case fixes (`WP_MCP_AI_Tool_Research_Content_Normalization`); Pro coverage-manifest regeneration |
| **v1.1.91** | Oct 2026 | FlowHub Connection MCP mode (#6836); MCP App OAuth discovery chain (RFC 8414 → RFC 9728 → 401 probe → OIDC → REST, #6835); OAuth redirect allowlists for LinkedIn/QuickBooks/Mailjet/Yahoo (#6831/#6832); JSON envelope DB-error protection (`WP_MCP_AI_Db_Output_Guard`, #6827); security-events display + orchestration double-render fixes (#6829/#6830); RF-DETR presets + coverage manifest (#6828); nodemailer/fast-uri advisories (#6833/#6834); RF-DETR CG Pro port (#6825) |
| **v1.1.90** | Sep 2026 | RF-DETR vision cognition (Proposal 049, 2 Pro tools + the `roboflow` provider inside `analyze_image_objects`); Upwork MCP-mode MCP Apps references; memory identity resolution + cross-agent access closure (`manage_options` gate — the IDOR closed); strict MCP assistant-scope toggle; letterhead personalization; js-yaml/webpack-dev-middleware advisories |
| **v1.1.89** | Sep 2026 | Google Classroom ECA integration (Proposal 046 — shared `includes/google/` Classroom foundation, 12 flag-gated Pro tools, `google-classroom/webhook` route); Design System rename 0.1.0 → 0.3.0 + token-driven email templates (Proposals 047/048, 8 addon-provided `nds_*` tools); Upwork MCP connection mode; vision/remote/EZuite reliability fixes + per-provider migration-map rewrite; MCP legacy-dialect handshake cache; CodeQL closure (0 open alerts) + ip-address/undici/multer advisories |
| **v1.1.88** | Sep 2026 | Decision-model orchestration Phase A (TypeSafe Jev → router, Proposal 045); MCP Apps OAuth + credential hardening (Upwork loopback fallback, AES-256 at-rest encryption of inline MCP App/Remote Sites secrets); toolkit MCP servers deny-by-default on assistant grants; strict-gateway 400/SSE transport fallbacks; Upwork job-link canonical round-trip; PayHere/Flowhub guarded requires; SaaS Controller 0.1.0 → 0.3.0 (worker secrets + D1 schema in Plan/Apply) + gateway express bump |
| **v1.1.87** | Sep 2026 | mcp-wordpress parity suite (30 native base tools); non-LLM image identification ladder (Proposal 043, 5 base + 2 Pro tools); outbound appointment booking toolkit (Proposal 044, 3 Pro tools); mcp-wordpress gateway addon (addon count 27 → 28); per-session budget warnings + restriction-notice fix; Upwork search + in-place workflow editing |
| **v1.1.86** | Sep 2026 | MCP Apps Remote Sites connection type (encrypted central credentials, JSON-RPC Test/Discover, `connection_ref` reference mode); Higgsfield video/image provider quartet (+4 base tools, Proposal 042); `get_system_logs` filters (`since`/`levels`/`search`); action-items delivery template + smart excerpts; tool-cost labels in final responses; environment-status warning fix; new `design-elementor-mcp-connection` skill |
| **v1.1.85** | Sep 2026 | MCP Apps connection + exposure wave (per-row diagnostics, token masking, negotiated protocol header, bridge tools on every chat surface, in-process same-site bridge); Docs Hub 0.5.1; README consolidation (single 12-entry Release History + Previous Releases table, anchor-validator CI) |
| **v1.1.84** | Sep 2026 | TypeSafe Jev enhancement wave (Phase 0 API fidelity — noul criteria, structured EntryType fields, bounded retries honouring `retry-after`, advisory decision cache, `jev-preview` alias; Phase 1 base `typesafe_guardrail`; Phase 2 Pro Jev integrations + `typesafe_rerank`/`typesafe_eval`/`typesafe_skill_select`; `typesafe_decide` capability alignment; Proposal 040) |
| **v1.1.83** | Sep 2026 | Tool guidance everywhere (~1,487 tools, the severity-5 guidance sniff); TypeSafe Jev decision provider + Pro classifier (`typesafe_decide`, +1 base); the Assistant Builder meta-assistant; P3 ID-handoff data contracts; usage-monitor save fix; webchat SQL + guidance close-out; Pro bootstrap guard + Telegram chunking; Upwork & workflow delivery polish; canonical-envelope migrations |
| **v1.1.82** | Sep 2026 | WordPress Playground demos (Project Asteria + NV oOS Complete × Ollama blueprints); Pro SPA cron_monitor flag + model-store seeding; token-tracking table hardening (CG AI port); result-delivery dedupe + metadata redaction; `[ollama_status]` banner fix; portability coverage guards; `mcp-ai-wpoos-playground-demos` skill (#59) + updates Track C; Docs Hub 0.4.7 |
| **v1.1.81** | Sep 2026 | Shopify UCP mode-aware tools + image cards; FlowHub connection resolution + proxy; JobNavigator CRM + Gmail poller (5 tools); OpenTerminal Financial toolkit (8 tools); multi-recipient result-delivery email |
| **v1.1.80** | Sep 2026 | Assistant export/import everywhere (WP-CLI, REST, admin page, tools; credential hashes never exported); Security Center Usage Monitor sub-tab; Shopify UCP catalog modes replace the deprecated REST API; WP-CLI repairs + native `chat --stream`; WhatsApp webhook self-tests; new `design-brand-assistant-provisioning` + `mcp-ai-wpoos-assistant-portability` skills |
| **v1.1.79** | Sep 2026 | Imaging symlink-deletion hardening (`isLink()`-first removal + `realpath()` containment, byte-identical CG Pro port); Content Graph 1.0.8 Stripe Checkout fixes (billing address + already-licensed gate); Checkout API 0.1.2 license emails + statement descriptor; Docs Hub 0.4.6 wp.org re-upload ready (0 blocking PCP errors); toolkit slash-test repair |
| **v1.1.78** | Sep 2026 | Slash commands as declarative tool wrappers (~10,400 → ~1,000 lines, 36 commands mapped to real slugs, `slash.*` MCP prompts); DeepSeek V4 Pro restored to active ($0.66/$1.98 off-peak) with Content Graph AI mirror catching up; checkout hardening (mtime asset cache-busting, modal price sync, DEFAULT_PRICE_CENTS 3499); Docs Hub 0.4.4 (0 blocking PCP errors); legal consolidation (two-entity seller model); Content Graph 1.0.7 released |
| **v1.1.77** | Sep 2026 | DeepSeek V4.1 Flash refresh (`deepseek-flash` + peak/off-peak cost calculator); knowledge-graph companion onboarding preset; base+pro regression matrix + toolkit gating fix; Pro WP-CLI load-order guard; agent-memory CCT phantom-slug fix; npm bumps; build publish-race fix; Checkout API 0.1.1 + Content Graph 1.0.7 launch; Wave G port clusters complete |
| **v1.1.76** | Sep 2026 | Chat delivery full-report + per-channel formats (Telegram HTML/MarkdownV2 escaping, WhatsApp/Slack/Discord/Teams Markdown, Messenger/Google Chat plain); comic-creation toolkit toggle; NV oOS Complete checkout consent + buyer email + EU billing + Stripe metadata; manual-install primary + legal docs (privacy/AUP/ToS/compliance); playbook-seeder idempotency; security sweeps (tiptap/multer/csv-parse/react-router-dom/svgo/hono/vitest); Docs-Hub ZIP markdown exclusion; Wave F2 port clusters complete |
| **v1.1.75** | Sep 2026 | Telegram delivery fixes (credential normalization + tier-4 Remote Sites fallback); Content Graph memory bridge (write/read graph projection) + NV oOS Complete checkout (conflict-guarded, chunked); Wave F2 financial-planning/social-media/MCP-server/slice-batch ports; nvoos-content-graph 1.0.4 → 1.0.6 |
| **v1.1.74** | Sep 2026 | Google Calendar query encoding fix (raw `+` in RFC3339 offsets → `rawurlencode()`); Result Delivery email formats (Markdown converter + `html`/`markdown`/`both`); Schedule Manager assistant-prompt editing; Wave F2 PM + calendar-booking toolkit ports; MCP-abilities test-infra fix |
| **v1.1.73** | Sep 2026 | Woo tool upgrades (`bulk_update_products` variable scope, `update_woo_product_qty` notify flag); async job-queue table bootstrap fix; Comic Reader 0.5.0 (Komga parity); Docs Hub 0.4.3; Wave F2 + new `nvoos-content-graph-pro` v1.0.0 |
| **v1.1.72** | Sep 2026 | Woo price/qty tools (`update_woo_product_price`/`update_woo_product_qty`) on a shared updater trait; scheduled EZuite/FlowHub sync connection-ID fix; Pro update vendor-integrity check; `gpt-image-2` defaults; ecosystem port Waves D8/E6 + platform Waves E1–E5 + E-UI 1–3 |
| **v1.1.71** | Sep 2026 | REST rate-limit fixed-window rework + Restrictions-tab unlock; MemPalace wing-scope enforcement; September model catalog (217 → 228 models); Content Graph 1.0.4 visual experience; platform E2 queue layer; new `mcp-ai-wpoos-updates` skill |
| **v1.1.70** | Sep 2026 | exec-disabled host shell-call hardening; fifth PHPUnit repair wave (~29 test PRs) with production fixes across transcripts, charts, presets, mesh, memory, REST, and K1