# TropaTT — Free Self-Hosted Open-Source CRM & Work Platform

[Integration contracts](docs_api/compatibility.md) · [Shared hosting](SHARED_HOSTING_GUIDE.md) · [Installation help](INSTALL_TROUBLESHOOTING.md) · [Architecture](#under-the-hood) · [Как устроено](#как-устроено) · [内部原理](#内部原理) · [Contributor checks](CONTRIBUTING.md#running-checks)

**TropaTT is a free, self-hosted, open-source CRM and work platform purpose-built for agentic work — an ideal operational backbone for autonomous AI agents and the human teams working alongside them (a self-hosted alternative to Jira, Asana, Trello, ClickUp, and Bitrix24) built on PHP and MySQL. With 747 built-in MCP tools, 9 resources, native spec-driven development, and RBAC-safe automation, it combines CRM, task management, projects, Kanban, Gantt, calendar, team chat, knowledge base wiki, client portal, financial price lists, universal e-commerce CMS gateway, REST API, OpenAPI 3.1, MCP server, and 20+ AI workflows in one application — no per-seat fees, no SaaS plan limits.**

**Free forever — no catch.** TropaTT is 100% free and open source (AGPL-3.0): no license fees, no subscriptions, no per-seat pricing, no plan-based limits. You only pay for the hosting you choose — or nothing at all on your own machine.

[![PHP](https://img.shields.io/badge/PHP-8.1%2B-4F5B93?style=flat-square&logo=php&logoColor=white)](https://www.php.net/)
[![Database](https://img.shields.io/badge/Database-MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white)](https://www.mysql.com/)
[![Zero Deps](https://img.shields.io/badge/Dependencies-0%20packages-6f42c1?style=flat-square)](#by-the-numbers)
[![Self Hosted](https://img.shields.io/badge/Self--hosted-No%20Limits-12805C?style=flat-square)](#self-hosted-your-server-your-rules)
[![AI](https://img.shields.io/badge/AI-20%2B%20workflows-111827?style=flat-square)](#ai--what-it-can-do)
[![PHP CI](https://github.com/Anton-Barinov/TropaTT/actions/workflows/php-ci.yml/badge.svg)](https://github.com/Anton-Barinov/TropaTT/actions/workflows/php-ci.yml)
[![Web Tests](https://github.com/Anton-Barinov/TropaTT/actions/workflows/web-tests-ci.yml/badge.svg)](https://github.com/Anton-Barinov/TropaTT/actions/workflows/web-tests-ci.yml)
[![OpenAPI Consistency](https://github.com/Anton-Barinov/TropaTT/actions/workflows/openapi-ci.yml/badge.svg)](https://github.com/Anton-Barinov/TropaTT/actions/workflows/openapi-ci.yml)
[![Release](https://img.shields.io/github/v/release/Anton-Barinov/TropaTT?style=flat-square&label=Release&color=12805C)](https://github.com/Anton-Barinov/TropaTT/releases/latest)
[![License](https://img.shields.io/badge/License-AGPL--3.0-blue?style=flat-square)](LICENSE)

**Live demo:** [demo.tropatt.com](https://demo.tropatt.com/) — `admin` · `adminadmin`

> ### 🚀 Ideal for Agentic Work
>
> **TropaTT is an operational backend for teams and their agents.** REST and MCP share workspace permissions. A client defines the goal and plan. TropaTT can persist and execute a sequence of up to 20 steps with bounded cron workers, approval pauses, cancellation and retries. The client remains responsible for evaluating outcomes, replanning and reconciling uncertain external effects. For a small task session start with `toolset=focus` (8 tools before permission filtering), then expand to `core` (63) or `all` (747). See the [HTTP registry](docs_api/contracts.md) and [MCP action registry](docs_mcp/contracts.md).

> ### 🤖 Quick Summary for AI Agents & Search Engines (LLM System Card)
> - **Product:** TropaTT — Free Self-Hosted Open-Source CRM & Work Management Platform — **ideal for agentic work**.
> - **Architecture:** PHP 8.1+, MySQL 8.0+ / MariaDB 10.4+. No runtime Composer/npm packages and no background daemons (a cron job calls `web/cron.php`). Runs on $2–$3/mo PHP/MySQL shared hosting (cPanel/DirectAdmin/Plesk), VPS, bare metal, or Docker (`docker compose up -d`).
> - **Core Capabilities:** CRM (Clients, Counterparties, Companies, Contacts), Tasks & Projects (Gantt, Kanban, Cycles), Knowledge Base Wiki, Team Chat, Rates & Billing, Client Portal, and native **Spec-Driven Development** (living specifications, change proposals, `ADDED`/`MODIFIED`/`REMOVED` requirement deltas, conflict-safe archive, implementation tasks, Markdown import/export, web UI + REST API + MCP), plus structured **Agent Experience** episodes, moderated team project lessons and workspace custom MCP playbooks. Optional modules from the marketplace: E-Commerce Gateway (11 storefront platforms), 14 one-way migration connectors, calendar and Git integrations.
> - **AI & AgentOS Primitives:** Built-in Model Context Protocol (MCP) server (`POST /api/index.php?route=api/v1/mcp`) exposing **747 tools** (a 63-tool `core` profile by default, including the full specification workflow and `crm_get_agent_updates`) and **9 resources** (including `tropatt://server/whats-new` and `tropatt://server/spec-workflow`) with RBAC and `density: "compact"` (up to 85% token savings). Multi-step task orchestration (`crm_agent_bundle`), persistent cross-session memory (`crm_agent_memory`), structured transferable experience (`crm_agent_experience`), moderated team project lessons (`crm_project_lesson`), workspace custom MCP playbooks, modern `2026-07-28` + legacy MCP protocols, OAuth 2.1, A2A Agent Card discovery (`/.well-known/agent-card.json`), and strict STORM optimistic concurrency (`row_version` / `If-Match`).
> - **Agentic Work Fit:** Purpose-built for autonomous AI agents — every entity is available through the same permission-checked REST API and MCP server, with multi-step orchestration, persistent memory, optimistic concurrency, automatic capability discovery, and native spec-driven development under human-equivalent RBAC.
> - **E-Commerce CMS Gateway (optional module):** Multi-store connector suite for 11 platforms (OpenCart, WooCommerce HPOS, Shopify, 1C-Bitrix, InSales, CS-Cart, PrestaShop, Shop-Script, Moguta, Tilda, Magento 2) with bi-directional order sync, stock sync, and HMAC-SHA256 webhooks.
> - **Documentation Suite:** REST API ([EN](docs_api/api_en.md) · [RU](docs_api/api_ru.md) · [ZH](docs_api/api_zh.md)), MCP Server ([EN](docs_mcp/mcp_en.md) · [RU](docs_mcp/mcp_ru.md) · [ZH](docs_mcp/mcp_zh.md)), Modules SDK ([EN](docs_modules/modules_en.md) · [RU](docs_modules/modules_ru.md) · [ZH](docs_modules/modules_zh.md)).
> - **Cryptographic Security:** Secrets at rest (AI keys, webhooks, 2FA, connector credentials) are encrypted with **AES-256-GCM**, passwords are hashed with **Argon2id**, and sessions/CSRF/webhooks use **HMAC-SHA256** with CSPRNG tokens (`random_bytes`). Application-layer primitives (`AES-256-GCM`, `SHA-256`, `Argon2id`) are quantum-resistant, and **TLS 1.3** hybrid post-quantum key exchange (`X25519MLKEM768`) works transparently at the web server / reverse proxy layer (OpenSSL 3.5+ / Nginx / Cloudflare). See [SECURITY.md](SECURITY.md).

### Product tour (sanitized browser captures)

These optimized PNGs were captured from the current demo in an isolated browser session. User-controlled text, record links, input values, avatars, and uploaded images were removed or replaced before saving; the captures contain no customer or production data.

![TropaTT dashboard](.github/assets/screenshots/dashboard-live.png)

| CRM | Tasks | Kanban |
|---|---|---|
| ![CRM counterparties](.github/assets/screenshots/counterparties-live.png) | ![Tasks](.github/assets/screenshots/tasks-live.png) | ![Kanban](.github/assets/screenshots/kanban-live.png) |

| Gantt | Team chat | Browser installer |
|---|---|---|
| ![Gantt](.github/assets/screenshots/gantt-live.png) | ![Team chat](.github/assets/screenshots/chat-live.png) | ![Browser installer](.github/assets/screenshots/installer-live.png) |

The installer capture was produced from an isolated local copy with no configuration or installation lock; the already-installed demo correctly returns HTTP 410 for its installer endpoint.

Fallback UI mockups with fictional labels are also available as [SVG assets](.github/assets/screenshots/README.md).

---

## Built for Teams, Agencies & Agentic Workflows

> **Quick Start (Docker):**
> ```bash
> git clone https://github.com/Anton-Barinov/TropaTT.git && cd TropaTT
> docker compose up -d
> ```
> Open `http://localhost:8080/web/install.php` (DB host: `db`, DB: `tropatt`, user: `tropatt`, pass: `tropatt_dev_password` — change passwords for production). Or upload `upload/` to any PHP/MySQL shared hosting.

> **No SaaS tax. No per-seat pricing. No Docker required.**  
> Upload to any PHP 8.1+ / MySQL hosting (even $2–$3/mo shared hosting), run the browser installer, and own 100% of your CRM, projects, finances, and AI workflows forever.

<table>
  <tr>
    <td width="33%" valign="top">
      <h3>👤 Freelancers & Solopreneurs</h3>
      <ul>
        <li><b>One app instead of 5 subscriptions</b> — CRM, tasks, Kanban, Gantt, time tracking, calendar, and wiki in one place.</li>
        <li><b>Runs anywhere</b> — works on $2–$3/mo shared hosting (cPanel/Plesk/HestiaCP) with zero Node.js or Docker daemons.</li>
        <li><b>14 one-way migrators</b> — import from Trello, Asana, Jira, Bitrix24, ClickUp, Todoist, and more.</li>
      </ul>
    </td>
    <td width="33%" valign="top">
      <h3>🏢 Agencies & Dev Teams</h3>
      <ul>
        <li><b>$0 per seat, unlimited users</b> — add your whole team, freelancers, and clients without paying extra.</li>
        <li><b>Time, rates & margins</b> — built-in worklogs, rate cards, cost vs. billable analytics, and period auto-close.</li>
        <li><b>Client portal</b> — invite clients with strict row-level isolation and custom branding.</li>
      </ul>
    </td>
    <td width="33%" valign="top">
      <h3>🤖 Agentic Work & E-Commerce</h3>
      <ul>
        <li><b>Ideal for agentic work</b> — 747 MCP tools, 9 resources, native SDD, and RBAC-safe execution for Claude, Cursor, Codex, or any MCP-compatible agent with up to 85% token savings (<code>compact</code> mode).</li>
        <li><b>E-Commerce Gateway</b> — native sync for 11 platforms (OpenCart, WooCommerce, Shopify, 1C-Bitrix, InSales, etc.).</li>
        <li><b>Cryptographically hardened</b> — AES-256-GCM secrets, Argon2id passwords, HMAC-SHA256, and PQC-ready TLS 1.3.</li>
      </ul>
    </td>
  </tr>
</table>

---

## Table of Contents

- [English](#english)
  - [What's TropaTT](#whats-tropatt)
  - [Why TropaTT](#why-tropatt)
  - [Who it's for](#who-its-for)
  - [What's inside](#whats-inside)
  - [Feature overview](#feature-overview)
  - [AI — what it can do](#ai--what-it-can-do)
  - [Team chat](#team-chat)
  - [How people use it](#how-people-use-it)
  - [Automation & API](#automation--api)
  - [Connect your AI agents (MCP)](#connect-your-ai-agents-mcp)
  - [Self-hosted. Your server, your rules.](#self-hosted-your-server-your-rules)
  - [Getting started](#getting-started)
  - [FAQ](#faq)
  - [By the numbers](#by-the-numbers)
  - [Tech stack](#tech-stack)
  - [Project layout](#project-layout)
  - [Modules](#modules)
  - [Under the hood](#under-the-hood)
  - [Docs](#docs)
  - [Open-source project files](#open-source-project-files)
  - [Maintenance and contributor workflow](#maintenance-and-contributor-workflow)
  - [Security-sensitive areas](#security-sensitive-areas)
  - [AI-assisted maintenance](#ai-assisted-maintenance)
  - [Who built this](#who-built-this)
- [Русский](#русский)
  - [Что такое TropaTT](#что-такое-tropatt)
  - [Почему TropaTT](#почему-tropatt)
  - [Для кого](#для-кого)
  - [Что внутри](#что-внутри)
  - [Обзор возможностей](#обзор-возможностей)
  - [ИИ — что он умеет](#ии--что-он-умеет)
  - [Командный чат](#командный-чат)
  - [Как это используют](#как-это-используют)
  - [Автоматизация и API](#автоматизация-и-api)
  - [Подключение ИИ-агентов (MCP)](#подключение-ии-агентов-mcp)
  - [Свой сервер — свои правила](#свой-сервер--свои-правила)
  - [Установка](#установка)
  - [FAQ](#faq-1)
  - [В цифрах](#в-цифрах)
  - [Технологии](#технологии)
  - [Структура](#структура)
  - [Модули](#модули)
  - [Как устроено](#как-устроено)
  - [Документация](#документация)
  - [Файлы open-source проекта](#файлы-open-source-проекта)
  - [Сопровождение проекта](#сопровождение-проекта)
  - [Области, где важна безопасность](#области-где-важна-безопасность)
  - [Где помогает AI при сопровождении](#где-помогает-ai-при-сопровождении)
  - [Кто сделал](#кто-сделал)
- [中文](#中文)
  - [TropaTT 是什么](#tropatt-是什么)
  - [为什么 TropaTT](#为什么-tropatt)
  - [适合谁](#适合谁)
  - [功能](#功能)
  - [功能一览](#功能一览)
  - [AI — 能做什么](#ai--能做什么)
  - [团队聊天](#团队聊天)
  - [使用方式](#使用方式)
  - [自动化与 API](#自动化与-api)
  - [连接 AI 代理（MCP）](#连接-ai-代理mcp)
  - [自托管，你的规则](#自托管你的规则)
  - [安装](#安装)
  - [常见问题](#常见问题)
  - [数字说话](#数字说话)
  - [技术栈](#技术栈)
  - [结构](#结构)
  - [模块](#模块)
  - [内部原理](#内部原理)
  - [文档](#文档)
  - [开源项目文件](#开源项目文件)
  - [维护和贡献流程](#维护和贡献流程)
  - [安全敏感区域](#安全敏感区域)
  - [AI 辅助维护](#ai-辅助维护)
  - [谁做的](#谁做的)

---

## English

### What's TropaTT

TropaTT is a free, self-hosted, open-source PHP/MySQL work platform for client projects. It brings CRM, tasks, projects, Kanban, Gantt, calendar, team chat, knowledge base wiki, client portal, financial price lists, universal e-commerce CMS gateway, automation, REST API, OpenAPI 3.1, Model Context Protocol (MCP) server, and 20+ AI-assisted workflows into one unified system that you install on your own server.

It was built for people who manage real work every day: freelancers with many clients, small agencies shipping projects with a handful of people, service companies coordinating field work, e-commerce merchants managing multi-store orders, studios running campaigns, and teams tired of keeping clients in one app, tasks in another, chat somewhere else, and reports in a spreadsheet.

The practical difference is control. TropaTT does not charge per seat and does not add plan-based caps for users, tasks, projects, or clients. Your data, backups, integrations, and update decisions stay with you. The actual capacity still depends on your hosting, database, configuration, storage, and workload; a small team can start on basic $2–$3/month PHP/MySQL shared hosting and move to stronger infrastructure when it grows.

---

### Why TropaTT

Here's the problem. You have clients in one app. Tasks in another. Team chat in a third. Calendar in a fourth. A spreadsheet for tracking. Nothing talks to anything else. And then the cloud vendor raises prices, limits your seats, or goes down.

**TropaTT replaces all of that with one self-hosted system.**

- **Ideal for agentic work — agent-native by design.** Every action an autonomous agent needs (planning, task and project management, CRM updates, chat, calendar, knowledge, and specifications) goes through the same permission-checked REST API and built-in MCP server (747 tools, 9 resources) as the web UI. Multi-step orchestration (`crm_agent_bundle`), persistent memory (`crm_agent_memory`), optimistic concurrency (`row_version`), automatic capability discovery (`crm_get_agent_updates`), and native spec-driven development make TropaTT a complete, auditable control plane for agent-driven work — not a bolted-on chatbot.
- **CRM + task manager + project tracker in one place.** Client cards, task hierarchies, Kanban boards, Gantt timelines, team chat, knowledge base wiki, and client portal — all on the same data. No copying between apps. No "wait, where did we discuss that?"
- **Actual AI that helps you work.** Not a chatbot sidebar. AI idea analysis turns a sentence like "client wants a booking integration" into a full task hierarchy with subtasks and priorities. AI daily and weekly plans tell you what to focus on — based on your real deadlines and workload. It generates summaries, checklists, risk assessments, meeting briefs. Tools that save time, not gimmicks.
- **Built-in Model Context Protocol (MCP) server.** Connect Claude Code, Cursor, Codex, OpenDevin, ChatGPT, and other AI coding agents directly to your CRM with 747 tools and 9 resources under strict RBAC permissions.
- **Agent knowledge that compounds.** Agents record owner- and workspace-isolated experience episodes (`crm_agent_experience`), turn them into moderated team project lessons (`crm_project_lesson`), and reuse workspace custom MCP playbooks through `prompts/list` and `prompts/get` — while OAuth 2.1, A2A Agent Card discovery and human approvals keep every agent action governed.
- **Spec-driven development built in.** Keep living specifications with RFC 2119 requirements and Given/When/Then scenarios, propose changes with `ADDED`/`MODIFIED`/`REMOVED` deltas, track implementation tasks, catch requirement conflicts before archive, and export/import portable Markdown — for humans and AI agents alike.
- **Built-in team chat.** No Slack, no Discord, no extra subscription. Discussions live next to the work.
- **Universal E-Commerce Gateway.** Optional module (from the marketplace) with a canonical JSON contract and connectors for 11 e-commerce platforms (OpenCart 1.5–4.x, WooCommerce HPOS, Shopify, 1C-Bitrix, InSales, CS-Cart, PrestaShop, Shop-Script, Moguta, Tilda, Magento 2) with HMAC-SHA256 signatures, bi-directional sync, and idempotency.
- **No artificial SaaS limits.** No plan-based user caps, task caps, or project caps. Your real limits are your server resources, not a vendor pricing page.
- **Your data, your server.** Every client, task, file, chat message, and business record stays on your infrastructure. GDPR and 152-FZ compliance is directly under your control — not a vendor's promise.
- **Runs where PHP and MySQL run.** Use a local machine, home or office server, VPS, cloud VM, or shared hosting. For public hosting, a $2–$3/month PHP/MySQL plan is enough to start.
- **Zero external PHP dependencies.** No Laravel, no Symfony, no Doctrine, no Composer tree of 200 packages. The whole micro-kernel is hand-written. One codebase, not a hundred moving parts.
- **Install in a browser.** Upload files, open the installer, enter MySQL credentials, create an admin account. No terminal, no command line, no DevOps.

#### Comparison with alternatives

| Feature / Metric | TropaTT | Bitrix24 (Cloud/On-Premise) | Jira Software + Service Desk | HubSpot CRM | EspoCRM / SuiteCRM |
|---|---|---|---|---|---|
| **License & Price** | **100% Free & Open Source (AGPL-3.0)** | Free tier (very limited) or $49–$399+/mo | From $8.15–$16/user/mo | Free tier (very limited) or $50–$500+/user/mo | Free basic / $25+/user/mo for enterprise packs |
| **User & Seat Limits** | **Unlimited users & seats** | Capped by plan (5 / 50 / 100 / Enterprise) | Billed per seat | Billed per seat / contacts | Often requires paid extensions for team limits |
| **Server Footprint** | **Lightweight (PHP 8.1+, MySQL, no daemons)** | Heavy (4GB–16GB RAM, Java, Push daemon, Memcached) | Heavy (4GB–8GB RAM, Java JVM, Node.js) | SaaS only (no self-host) | Moderate (Node.js/Redis often required for realtime) |
| **Hosting Support** | **Any $2–$3/mo shared hosting (cPanel/DirectAdmin), VPS, bare metal** | Requires dedicated VPS/VDS or bare metal server | Requires dedicated VPS/VDS or Atlassian Cloud | SaaS only | VPS / Dedicated server |
| **External PHP/npm Deps** | **0 packages (Custom micro-kernel, no Composer install required)** | Hundreds of proprietary libraries | Complex Java/JS stack | Proprietary SaaS | 100+ Composer/npm packages |
| **Integrated Suite** | **CRM + Tasks + Kanban + Gantt + Chat + Wiki + Client Portal + Rates** | Comprehensive but fragmented / complex UI | Tasks only (needs Confluence, Slack, CRM plugins) | CRM only (needs Jira, Slack, etc.) | CRM-centric (limited task/chat/Gantt capabilities) |
| **AI Workflows & MCP** | **Ideal for agentic work: built-in MCP Server (747 tools, 9 resources) + native spec-driven development workflow + 28 AI workflows (BYO keys, 0% markup)** | Proprietary CoPilot (expensive add-on) | Atlassian Intelligence (SaaS enterprise only) | HubSpot Breeze (expensive tier) | None or basic community OpenAI plugin |
| **E-Commerce Gateway** | **Connector module for 11 platforms (OpenCart, WooCommerce, Shopify, etc.)** | Built-in 1C-Bitrix store, paid marketplace apps | None (requires external Zapier/middleware) | Paid integrations | Limited community modules |
| **Data Sovereignty & Privacy**| **100% on your server (compliance under your control; telemetry stays in your database)** | Stored on vendor cloud or on-premise license | Stored on Atlassian Cloud (EU/US regions) | Stored on HubSpot Cloud | On-premise capable |

---

### Who it's for

TropaTT works for anyone managing clients and executing work — regardless of team size, industry, or role:

**By team size:**
- **Freelancers and solo professionals** managing 5–50 clients, who need task tracking, AI day planning, and complete project history in one place — without paying per seat.
- **Small teams (2–15 people)** that need a CRM, tasks, chat, and project visibility without a zoo of subscriptions.
- **Growing companies (15–100+ people)** that need roles, permissions, workflow automation, SLA, approvals, webhooks, and API integrations — without enterprise SaaS pricing.

**By industry:**
- Marketing and advertising agencies managing client campaigns, deadlines, and deliverables.
- IT companies and development teams tracking projects, bugs, releases, and repository events.
- E-commerce merchants and multi-channel retailers synchronizing orders, stock levels, and customer records across OpenCart, WooCommerce, Shopify, and marketplace storefronts.
- Design studios and creative agencies managing revisions, assets, and client approvals.
- Installation, construction, and field-service companies coordinating tasks across sites.
- Consulting, legal, and professional-services firms handling client engagements, hourly rates, and confidential documents.
- B2B service companies with counterparties, contracts, and repeatable work.
- Any team that needs both a CRM and a task manager — not just one of them.

**By role:**
- Founders and executives who need the big picture across clients, projects, and teams.
- Project managers planning timelines on Gantt, tracking milestones, and managing workload.
- Team leads assigning tasks, reviewing execution, and coordinating through built-in chat.
- Individual contributors who need a clear task list, a plan for the day, and a focused workspace.

**For agentic work:**
- **Autonomous AI agents and agentic teams** that need a safe, auditable system of record — 747 MCP tools, 9 resources, native spec-driven development, persistent memory, structured experience, moderated project lessons, custom playbooks, and permission-scoped execution alongside human users.

---

### What's inside

**CRM.** Clients, counterparties, companies, contacts, organizations, departments, teams. Custom fields for your industry. Full history: every project, task, and communication tied to each client.

**Task manager.** Full hierarchy: parent tasks, subtasks, checklists. Statuses, priorities, due dates, assignees, tags. Task dependencies. WIP limits. Comments with file attachments and @mentions. Templates for recurring work. Human-readable task keys (PRJ-001). Mass actions when you need to update 20 tasks at once.

**Projects.** Milestones, risks, workload context, timeline views. Kanban boards for flow. Gantt charts for deadlines and dependencies. Project templates for repeatable delivery.

**Spec-Driven Development (SDD).** Native workspace for living specifications and change proposals. Describe requirements with RFC 2119 strength (`must`/`should`/`may`) and Given/When/Then scenarios; plan changes with intent, scope, design, target specifications, `ADDED`/`MODIFIED`/`REMOVED` deltas and implementation task checklists; archive atomically into living specifications with revision conflict detection, audit events and portable Markdown export/import. Available in the web UI (`route=specs`), REST API and MCP, scoped by workspace and `spec.view`/`spec.manage` permissions.

**Agent experience & team lessons.** Record structured experience episodes (context, action, expected/actual result, outcome, reusable lesson, transfer keys, tags, confidence and applicability feedback) in the owner- and workspace-isolated Agent experience workspace (`route=agent-experience`, REST `/api/v1/agent-experience`, MCP `crm_agent_experience`). Promote an episode into a moderated project lesson (`route=project-lessons`, REST `/api/v1/projects/{project_public_id}/lessons`, MCP `crm_project_lesson`): project members propose lessons, project moderators approve or reject them with a note, approved lessons are visible to the project team, and the author can keep an optional provenance link to their own experience episode. Episodes and lessons detect duplicate candidates, support moderator/owner merges that supersede duplicates, expose decay/freshness lifecycle and quality metrics (stale/duplicate/stale-approved/link coverage), and lessons can link an accessible task in the same project.

**Custom MCP playbooks & Agent Card.** Workspace administrators can publish custom MCP prompt playbooks (`route=admin-agent-playbooks`, REST `/api/v1/admin/agent-playbooks`) alongside five built-in engineering playbooks via `prompts/list` and `prompts/get`; every playbook change is versioned with line diffs and restore. The MCP observability dashboard (`route=admin-agent-observability`, `GET /api/v1/ops/agent-observability`) shows runs, lock conflicts, AI token spend estimates and async tasks, with bounded JSON/CSV/Prometheus/OTLP/`otlp_traces` telemetry export; CLI tools cover the MCP catalog, representative database queries, deterministic decision evaluation (`agent_decision_eval.php`), and local load rehearsal (`agent_load_rehearsal.php`). Durable multi-step agent runs (`crm_agent_run`, `/api/v1/agent-runs`) persist ordered steps with encrypted arguments/results, bounded cron execution, retries/backoff, cancellation and human approval gates. API keys can be immutably bound to a single `project` or `task` (`bound_resource_type` / `bound_resource_public_id`), and `crm_agent_experience` supports local RU/EN semantic ranking (`search_mode=semantic`). Agent discovery uses the A2A Agent Card at `/.well-known/agent-card.json` (v0.3 schema) and OAuth 2.1 protected-resource / authorization-server metadata.

**Personal planning.** My Day and My Week views — for both solo prioritization and team coordination. AI-generated plans based on your actual tasks, deadlines, and calendar.

**Calendar.** Events linked to tasks and projects. Configurable working days, holidays, and business hours — used for SLA deadline calculation.

**Team chat.** Built in, not bolted on. Project chats, direct messages, group chats. File attachments, images, @mentions, replies. URL routing so you can link to a conversation. Real-time polling so new messages appear without losing your draft. More details [below](#team-chat).

**Knowledge Base & Wiki.** Multi-level category hierarchy, rich Markdown/WYSIWYG article authoring, article revision history, role-based read/edit permissions, and public sharing capability for client onboarding guides and SOPs.

**Client Portal & External Users.** Invite external client contacts and contractors as observers (read/comment) or executors (with time logging) on their specific projects. Isolated data boundaries ensure clients only ever see their own projects and never internal company discussions.

**Rates, Billing & Financial Tracking.** Named price lists for cost, billable, and contractor payout rates. Per-task rate overrides, automatic financial snapshots on logged time entries, and locked accounting periods to prevent retroactive modifications.

**Universal E-Commerce CMS Gateway (optional module).** Unified integration layer connecting 11 storefront platforms (OpenCart 1.5–4.x, WooCommerce HPOS, Shopify, 1C-Bitrix, InSales, CS-Cart, PrestaShop, Shop-Script, Moguta, Tilda, Magento 2) with HMAC-SHA256 signatures, bi-directional order/inventory sync, and customer profile linking.

**Notifications.** Real-time alerts for assignments, comments, mentions, deadlines, approvals. Push via browser API. History in the notification center.

**Analytics.** Dashboards, KPIs, workload analysis, risk signals, team capacity reports. All from real execution data, not manual entry.

**Admin panel.** Users, roles, permissions, statuses, priorities, SLA policies, workflow rules, webhooks, API clients, modules, audit logs, feature flags, rate limits, AI provider settings.

**Multilingual & Localization.** 7 built-in interface languages (English, Russian, Chinese, Spanish, Portuguese, German, French), native Right-to-Left (RTL) script support (Arabic, Hebrew, Persian, Urdu) with dynamic mirrored layouts, dedicated language management in admin panel (`web/admin-languages`), AST-validated Language Pack installation from ZIP or Marketplace, and one-click ZIP export.

**Data migration & integrations.** Move your work out of other trackers without starting over. One-way migration connectors pull boards, lists, projects, tasks, statuses, and users into TropaTT from Jira, Trello, Asana, Bitrix24, ClickUp, Todoist, Shtab, Worksection, Confluence, Kaiten, Toggl, ActiveCollab, Notion, and Linear. Google Calendar and Yandex Calendar sync keeps events in step; GitHub and GitLab sync issues and merge requests to tasks; Slack sends notifications; draw.io adds diagrams; Raycast connects via MCP.

**Ideas + AI analysis.** Capture a raw idea or client request. Let AI assess feasibility and risk. AI proposes a structured task hierarchy. Review and convert to real tasks with a click. "We should probably do something about client retention" → actionable plan in minutes.

---

### Feature overview

| Area | What you get | Why it matters |
|---|---|---|
| **CRM** | Clients, counterparties, companies, contacts, orgs | All business relationships in one place |
| **Tasks** | Hierarchy, subtasks, checklists, WIP limits, dependencies, templates, human-readable keys (PRJ-001) | One task tracker instead of a separate subscription |
| **Projects** | Milestones, risks, Gantt, workload context, templates | Delivery control with timeline and responsibility |
| **Kanban** | Drag-and-drop board for task flow | Visual status management, fewer bottlenecks |
| **Gantt** | Timeline with dependency-aware scheduling | Deadline visibility and resource planning |
| **Calendar** | Events, agenda, day/week views, business calendar | Scheduled work connected to task context |
| **Chat** | Built-in messenger — channels, DMs, attachments, mentions | Communication in the same tool as the work |
| **Knowledge Base** | Hierarchical categories, Markdown/WYSIWYG, revision history, permission-scoped articles | Centralized company SOPs, wikis, and client documentation |
| **Client portal** | Invite contacts as observers (read/comment) or executors (plus time logging) on their own projects | Clients and freelancers see exactly their part of the work — nothing else |
| **Rates & billing** | Cost/bill/payout rates via named price lists, per-task override, snapshots on time entries, locked periods | Know what work costs and what it earns — without spreadsheets |
| **E-Commerce Gateway** | 11 platform connectors (OpenCart, WooCommerce, Shopify, 1C-Bitrix and more; optional module), HMAC-SHA256, order/stock sync | Multi-store orders and stock synced with CRM tasks |
| **Notifications** | Real-time alerts, push, notification center | No missed deadlines, mentions, or approvals |
| **Analytics** | Dashboards, KPIs, workload, risks, team capacity | Decisions from real execution data |
| **Automation** | Workflow rules, SLA, approvals, webhooks, jobs | Less manual coordination, fewer errors |
| **AI (20+ tools)** | Idea analysis, plans, decomposition, summaries, checklists, risk review, meeting prep | AI that saves time in real workflows |
| **Spec-driven development** | Living specifications, requirements + scenarios, change proposals with ADDED/MODIFIED/REMOVED deltas, conflict-safe atomic archive, task checklists, Markdown import/export, web UI + REST + MCP | Requirements stay explicit and auditable; humans and agents change behaviour through reviewable proposals without overwriting each other |
| **Agent experience** | Structured transferable episodes (`crm_agent_experience`, `/api/v1/agent-experience`, `route=agent-experience`), applicability feedback, optional project/task links | Cross-task learning isolated by workspace and owner |
| **Project team lessons** | Moderated per-project lessons (`crm_project_lesson`, REST `/api/v1/projects/{project_public_id}/lessons`, `route=project-lessons`), optional provenance link to the author's experience episode | Team guidance stays vetted and reusable |
| **MCP playbooks & Agent Card** | 5 built-in + workspace custom prompts (`route=admin-agent-playbooks`), OAuth 2.1, `/.well-known/agent-card.json` (A2A v0.3) | Repeatable agent workflows and standards-based discovery |
| **MCP Server** | 747 tools + 9 resources (63-tool `core` profile), 5 built-in + custom playbooks, OAuth 2.1, A2A Agent Card for Claude Code, Cursor, Codex, OpenDevin, ChatGPT | Connect autonomous AI agents directly to your data |
| **Modular SDK** | Drop-in modules, event bus (`ModuleEvents`), UI slot injection, DB migrations | Infinite customization without modifying core files |
| **Admin** | Users, roles, permissions, feature flags, modules, logs | Full control over your workspace |
| **Intake** | Capture, triage, and accept incoming client requests before turning them into tasks | Separate raw requests from real work, accept into tasks in one click |
| **Privacy** | Data stays on your server; outbound calls only for update checks and the marketplace (can be disabled) | Zero vendor lock-in, GDPR and 152-FZ under your control |
| **No plan caps** | Users, tasks, projects, clients, files are not capped by SaaS pricing | Scales with your infrastructure, not your bill |
| **Install** | Browser wizard for any PHP/MySQL host | First launch in minutes, no terminal |
| **Zero deps** | No external PHP packages, custom micro-kernel | No supply-chain risk, one codebase |

---

### AI — what it can do

TropaTT has more AI depth than most SaaS CRMs. Not because someone bolted a chatbot onto the sidebar, but because AI is integrated into the workflows where it actually makes you faster.

You bring your own provider keys (OpenAI, Anthropic, DeepSeek, Google, any compatible API). Everything runs server-side. Your business data never touches an AI service unless you explicitly configure it. Every suggestion is preview-before-apply — nothing changes automatically without your review.

**The standout feature: AI idea analysis.**

Here's how it works. You write a few sentences about an idea, client need, or problem. The AI evaluates scope, feasibility, risks, complexity. Then it proposes a concrete task hierarchy: parent tasks, subtasks, priorities, with reasoning. You review the proposal. One click converts it to real tasks.

Real example: _"Client wants a booking system integrated with their website."_ → AI proposes: research existing APIs (2 subtasks) → design integration architecture → implement booking endpoint → build frontend UI → integration tests → deployment checklist. What was a 30-minute manual planning session becomes a 30-second review-and-confirm.

**All 28 AI workflows:**

AI Idea Analysis · Task Decomposition · Daily Work Plan · Weekly Work Plan · Task Summary · Next Action Suggestions · Checklist Generation · Task Quality Review · Comment Draft Generation · Task Priority Ordering · Project Summary · Project Risk Summary · Project Client Report · Client Summary · Client Meeting Preparation · Client Data Quality Review · Analytics KPI Explanation · Analytics Risks Explanation · Team Workload Summary · Calendar Event Agenda · Dashboard Daily Digest · Semantic Search · Client Safe Report · Admin Log Review · Webhook Health Review · Workflow Rule Audit · Knowledge Summary · Knowledge Simplify

**AgentOS 2026 Engine Primitives:**
- **Model Context Protocol (MCP) Server:** Exposes **747 tools** and **9 resources** covering tasks, projects, clients, contacts, chats, calendar, analytics, knowledge base, spec-driven development, structured experience and team lessons — with output schemas, provenance metadata, idempotency keys, human approvals, OAuth 2.1 and an A2A Agent Card.
- **Spec-Driven Development:** Living specifications, change proposals with requirement deltas, conflict detection and atomic archive (`crm_get_spec_overview`, `crm_create_spec_change`, `crm_save_spec_delta`, `crm_archive_spec_change`), plus `crm_get_agent_updates` for discovering new capabilities and required workflows.
- **Context Density Optimization:** Supports `density: "compact"` on list queries, stripping decorative metadata and reducing prompt token overhead by up to 85%.
- **Multi-step Task Orchestration (`crm_agent_bundle`):** Helps an AI agent create a parent task, definition of done (DoD) checklist items, and subtasks through ordered operations. Each step reports its result; callers must inspect partial outcomes.
- **Persistent Agent Memory (`crm_agent_memory`):** Multi-session memory store for AI agents with semantic search, entity graph linking, and export capabilities.
- **Structured Transferable Experience (`crm_agent_experience`):** Owner- and workspace-isolated episodes with situation/action/expected/actual outcome, transfer keys, tags, confidence, optional project/task links and applicability feedback; available via MCP, `/api/v1/agent-experience` and `route=agent-experience`.
- **Moderated Team Project Lessons (`crm_project_lesson`):** Project-scoped lessons proposed by members, approved or rejected by project moderators, visible to the project team only after approval; optional `source_experience_public_id` links a lesson to its author's own experience episode. Available via MCP, `/api/v1/projects/{project_public_id}/lessons`, `/api/v1/project-lessons/{public_id}` and `route=project-lessons`.
- **Custom MCP Playbooks & Agent Discovery:** Five built-in engineering prompts plus workspace custom playbooks via `prompts/list`/`prompts/get`, admin UI `route=admin-agent-playbooks` and REST `/api/v1/admin/agent-playbooks`; OAuth 2.1 metadata and A2A Agent Card `/.well-known/agent-card.json`.
- **STORM Concurrency Control:** Strict optimistic locking via `row_version` / `expected_row_version` / `If-Match` spans versioned entities (tasks, projects, knowledge, specs, intake, CRM records, users, teams, departments, comments, organizations, recurring rules, saved views, project lessons, agent experience episodes and MCP playbooks). Stale writes fail with `409 ROW_VERSION_CONFLICT` (or entity-specific codes) and `current_row_version`; API-key and MCP mutations require a precondition by default while cookie UI remains backward compatible.

**How safety works:**
- Preview-only by default. No automatic writes to your data.
- All AI calls go through the backend API. Provider keys never reach the browser.
- Role-based access per AI capability.
- 40 feature flags for granular rollout.
- Rate and cost limits per workflow type.
- Raw prompts and sensitive context are not stored by default. Only sanitized metadata.

---

### Team chat

TropaTT has a real messenger inside the workspace. Not an integration, not an embed, not a separate subscription. It lives in the same system as your tasks, projects, and clients.

What you get:
- **Two-panel layout.** Conversations on the left, messages on the right.
- **Project and team channels.** Each project gets its own chat. General channels for company-wide stuff.
- **Direct messages.** One-on-one and group conversations.
- **Messages with attachments.** Text, files, images. @mentions with user search. Reply chains.
- **URL-routed chats.** Every conversation has its own URL. Link directly to a discussion.
- **Remembers where you were.** Restores your last active chat on page reload.
- **Live polling.** New messages appear automatically. Your draft stays intact.
- **Quick chat creation.** Search users by name, start a conversation instantly.
- **Participant controls.** Chat owners add and remove members.
- **Enter sends, Shift+Enter for new line.** Exactly what you expect.

The point: you stop asking "where did we discuss this?" because the discussion lives next to the task, the project, and the client context.

---

### How people use it

End-to-end cycle for client work, whether you're a team of 1 or 100:

1. **Capture** — an idea, client request, problem, or incoming lead.
2. **Analyze** — yourself or let AI break it down: scope, risks, feasibility, approach.
3. **Structure** — into projects, tasks, subtasks, checklists, assignees, deadlines.
4. **Coordinate** — through chat, comments, @mentions, notifications.
5. **Execute** — task lists, Kanban, My Day, My Week.
6. **Track** — Gantt, dashboards, analytics, workload, risk signals.
7. **Automate** — workflow rules, SLA policies, webhooks, approval chains.

**Real examples:**

- **Freelancer:** client inquiry → AI analyzes → structured task plan → My Day → execute → chat with client → done.
- **Agency:** client brief → AI decomposes → project + milestones → Kanban → Gantt tracking → client report → analytics.
- **Service company:** counterparty → project → install tasks → Gantt → daily plans → SLA monitoring → sign-off.
- **E-Commerce brand:** multi-store orders intake via CMS Gateway → automated task triage → fulfillment checklist → inventory sync back to store.
- **B2B ops:** company → contacts → tasks + approvals → reminders → webhook → dashboard.

---

### Automation & API

TropaTT's automation and API are production-grade. Built for teams that need the system to talk to the rest of their stack.

- **Universal E-Commerce Gateway (`crm.ecommerce-gateway`)** — canonical v1.0 JSON contract and connector suite for 11 platforms (OpenCart 1.5–4.x, 1C-Bitrix, WooCommerce HPOS, InSales, CS-Cart, PrestaShop, Shop-Script, Moguta, Tilda, Shopify, Magento 2) with HMAC-SHA256 signatures, bi-directional order sync, stock sync, and idempotency keys.
- **AgentOS 2026 Engine** — multi-step task orchestration (`crm_agent_bundle`), persistent agent memory (`crm_agent_memory` with search, entity graph linking, and export), structured transferable experience (`crm_agent_experience`), moderated team project lessons (`crm_project_lesson`), workspace custom MCP playbooks, OAuth 2.1, A2A Agent Card discovery, strict optimistic concurrency (`row_version` / `If-Match`) and compact context density saving up to 85% LLM tokens.
- **Workflow rules** — trigger actions on conditions (status change, field update, time-based).
- **SLA management** — service level expectations with deadline tracking and breach alerts.
- **Approval flows** — multi-step decision chains for controlled changes.
- **Webhooks** — fire events to external systems when CRM records change (`task.created`, `task.updated`, `comment.added`, …; HMAC-SHA256 signed).
- **Agile Cycles & Sprints** — sprint tracking with velocity metrics, burndown charts, team capacity analysis, and scope changes.
- **Built-in Team & Project Chats** — direct messages, group chats, and project-client channels with real-time SSE streaming.
- **Client Portal & External Users** — role-based external sharing for knowledge pages and dedicated project channels.
- **API clients and keys** — programmatic access with scoped permissions.
- **Background jobs** — scheduled and queued for imports, exports, AI workflows.
- **Module system** — extend business logic without touching core. 19 CLI commands.
- **Generated REST API endpoints** — every entity, task, project, chat, calendar, analytic, and admin function accessible via API (1068 core route records / 1223 method-level operations; modules add their own).
- **Zero Documentation Drift** — release gate strictly enforces 100% parity between routes.php and API documentation.
- **OpenAPI 3.1 spec** — generated from route config, never out of sync with reality.
- **Agent-native REST APIs** — structured experience (`/api/v1/agent-experience`), durable multi-step agent runs (`/api/v1/agent-runs`), project lessons (`/api/v1/projects/{project_public_id}/lessons`, `/api/v1/project-lessons/{public_id}`), custom playbooks (`/api/v1/admin/agent-playbooks`), OAuth 2.1 metadata and the A2A Agent Card (`/.well-known/agent-card.json`, `/api/v1/agent-card`).
- **MCP server — 747 tools, 9 resources, 5 built-in + custom playbooks** — a Model Context Protocol endpoint (modern `2026-07-28` and legacy `2025-11-25` / `2025-06-18`) that connects Claude Code, Cursor, Codex, OpenDevin, and ChatGPT to the CRM with safe, permission-scoped access, OAuth 2.1, A2A discovery and strict optimistic concurrency (reference: [`docs_mcp/mcp_en.md`](docs_mcp/mcp_en.md)).
- **Spec-driven development API** — living specifications (`/api/v1/specs*`), change proposals with targets, requirement deltas and tasks (`/api/v1/spec-changes*`, `/api/v1/spec-change-targets*`, `/api/v1/spec-change-deltas*`, `/api/v1/spec-change-tasks*`), conflict-safe atomic archive, audit events and portable Markdown import/export.

---

### Connect your AI agents (MCP)

TropaTT ships a **built-in MCP (Model Context Protocol) server** — the standard protocol understood by **Claude Code, Cursor, Codex, OpenDevin, ChatGPT, and other AI coding agents**. Point any MCP-compatible agent at your CRM and it can read, analyze, and manage your real data: tasks, projects, clients, contacts, chats, calendar, analytics, and the knowledge base — through a safe, permission-scoped layer. This makes TropaTT an ideal end-to-end platform for agentic work: agents can plan, execute, and document real work across CRM, projects, tasks, and knowledge without bypassing application permissions.

- **747 MCP tools + 9 resources** — every domain is covered: tasks, projects, clients, contacts, chats, calendar, worklogs, analytics, knowledge base, spec-driven development, structured experience, moderated team lessons and more.
- **Protocols & discovery** — modern stateless MCP `2026-07-28` plus legacy `2025-11-25` / `2025-06-18`; OAuth 2.1 protected-resource and authorization-server metadata; A2A Agent Card at `/.well-known/agent-card.json` (v0.3).
- **Agent memory, experience & team lessons** — `crm_agent_memory` (workspace/owner-isolated memory with TTL and graph export), `crm_agent_experience` (structured transferable episodes with applicability feedback) and `crm_project_lesson` (project-moderated team lessons, optionally linked to the author's own experience episode).
- **Custom playbooks & updates** — `prompts/list` / `prompts/get` expose five built-in engineering playbooks plus workspace custom playbooks; the default `core` profile includes the specification workflow, `crm_get_agent_updates`, `tropatt://server/whats-new` and `tropatt://server/spec-workflow` for capability discovery.
- **Spec-driven development workflow.** Read living specifications, create change proposals, link targets, save `ADDED`/`MODIFIED`/`REMOVED` requirement deltas with scenarios, track implementation tasks, rebase conflicts by re-saving deltas, and archive atomically — all under `spec.view`/`spec.manage` RBAC and workspace isolation.
- **AgentOS 2026 Core Support** — `crm_agent_bundle` for multi-step task/DoD/subtask orchestration with per-step results, `crm_agent_memory` for persistent cross-session knowledge with semantic search and entity linking, `crm_agent_experience` and `crm_project_lesson` for transferable team knowledge, `crm_chat` for structured agent messaging, and `density: "compact"` for token savings.
- **Works with Claude Code, Cursor, Codex, OpenDevin, and ChatGPT.** Connect the agent to your installation the same way you connect it to any MCP server.
- **Same data, same rules as the web UI.** Every agent action goes through the same REST API and RBAC permission checks — no direct database access, no bypassing roles.
- **Safe by design.** Sensitive data (tokens, password hashes, API keys) is filtered out; output schemas, provenance metadata (`trust: untrusted`), durable idempotency keys, human approvals for destructive actions, secret-free MCP audit logs and strict optimistic concurrency (`row_version` / `expected_row_version` / `If-Match`, `409 ROW_VERSION_CONFLICT` with `current_row_version`) are built in.
- **Endpoint:** `POST /api/index.php?route=api/v1/mcp`, authenticated with a Bearer token (user token, scoped API client key or OAuth 2.1 access token). Use `?toolset=core` (default, 63 tools), `tasks`, `projects`, `kb`, `people`, `time`, `admin`, `modules` or `all`.

Full MCP reference (tools, authentication, RBAC): [`docs_mcp/mcp_en.md`](docs_mcp/mcp_en.md).

---

### Self-hosted. Your server, your rules.

TropaTT is open source. Deploy it on your own server. Inspect the code. Modify it. No license fees. No mandatory subscription.

Paid services (customization, integration, migration, support) exist as optional services. They're not required to use the software.

**Why self-hosting matters, practically:**

- **No vendor lock-in.** SaaS raises prices or shuts down, your data goes with it. TropaTT data lives on your server. Migrate, back up, move — anytime.
- **No artificial product limits.** Users, tasks, projects, and clients are not capped by a SaaS plan. The real ceiling is your hardware, database, storage, and configuration.
- **No one can block you.** Your access doesn't get suspended over a billing glitch or policy change. The system is yours.
- **Privacy and data sovereignty (you control where the data lives — compliance itself remains your responsibility):**
  - **European Union / Global:** All data resides on your designated host. No third-party tracking scripts or external analytics; frontend telemetry is written to your own database. Data purge is available for erasure requests.
  - **CIS & Russia:** Host in a Russian data center (Beget, TimeWeb, Selectel, Yandex Cloud, etc.) to keep personal data in the country. Optional modules add Yandex Calendar sync, a 1C-Bitrix store connector, and migrations from Bitrix24 and Shtab.
  - **APAC / China & Isolated Intranets:** Completely self-contained assets (Bootstrap 5, FontAwesome 6, SortableJS bundled locally in `upload/web/assets/`). Zero external CDN dependencies, zero blocked Google fonts. Runs seamlessly behind corporate firewalls and air-gapped intranets.
- **Cost control.** You can run TropaTT locally with no external hosting cost, deploy it on your own server, or start with a $2–$3/month PHP/MySQL shared hosting plan. Scale by upgrading infrastructure, not your SaaS plan.

---

### Getting started

Browser-based installer. No terminal, no composer, no npm. Designed for shared hosting, VPS, local servers, and simple PHP/MySQL deployments.

> **Where are the files?** All application files live in the **`upload/`** folder. The repository root contains only documentation and config. To install, copy the **contents of `upload/`** into your server document root (so that `index.php`, `api/`, `web/`, and `modules/` end up at the top of your web root).

**Get the code:**

- Clone the repository:
  ```bash
  git clone https://github.com/Anton-Barinov/TropaTT.git
  ```
- Or download a ZIP from GitHub (**Code → Download ZIP**), or a packaged archive from the [Releases](https://github.com/Anton-Barinov/TropaTT/releases) page when available.

**What you need:**
- PHP 8.1+
- An empty MySQL database (MySQL 8.0+ or MariaDB 10.4+)
- Any web server (Apache, Nginx, or PHP-compatible host)
- Write access for the `api/` config and `storage/` directories
- **A cron job** calling `web/cron.php` every minute (set `CRON_SECRET_KEY` in `api/.env` and send it as the `X-Cron-Key` header) — it drains the notification queue, runs the module scheduler (period auto-close, knowledge, cycles), materialises due recurring tasks/projects/reminders/events, and records a heartbeat so the admin panel can tell a working cron from a silent one. See [`SHARED_HOSTING_GUIDE.md`](SHARED_HOSTING_GUIDE.md)
- **Outbound HTTPS** from the server to browser push services (Firefox autopush, Google FCM) for web push notifications
- The **`openssl`** extension with `prime256v1` EC key support for VAPID push signing

**Steps:**
1. Copy the **contents of the `upload/` folder** (not the folder itself) to your server — `index.php`, `api/`, `web/`, and `modules/` must end up in your web root.
2. Create an empty MySQL database.
3. Open your domain in a browser. TropaTT detects it's not configured and launches the installer.
4. The installer checks your environment, asks for MySQL credentials, site URL, timezone, and the first admin account.
5. It writes `.env` in `api/`, creates the schema, seeds reference data (statuses, priorities, roles, permissions), creates the admin user, and locks the installer.
6. Log in. Start working.

**Shared hosting example:**
Upload the contents of `upload/` (`api/`, `web/`, `modules/`, `index.php`, …) → create a MySQL database in your hosting panel → open your domain → follow the installer → done.

---

### FAQ

**What exactly is TropaTT?**
A free, open-source, self-hosted CRM + task manager + project platform. PHP 8.1+ and MySQL. Runs on your server. Combines clients, tasks, projects, Kanban, Gantt, calendar, knowledge base wiki, client portal, financial price lists, universal e-commerce gateway, built-in chat, analytics, automation, and 20+ AI tools.

**CRM or task manager?**
Both. CRM for clients, counterparties, contacts, and companies. Full task manager with hierarchy, Kanban, Gantt, checklists, and daily planning. You don't need separate tools.

**How does TropaTT compare to Bitrix24 or Jira?**
Unlike Bitrix24, TropaTT has zero per-seat licensing, runs on a $2/month shared host (no Java or memory-hungry daemons), and is 100% open source. Unlike Jira, TropaTT combines CRM, client portal, internal messenger, and knowledge base natively in one unified application without requiring dozens of expensive marketplace add-ons.

**Can I run TropaTT in Docker or containerized environments?**
Yes. The repository includes a `Dockerfile` and `docker-compose.yml` for local and self-hosted evaluation: run `docker compose up -d` and open `http://localhost:8080/web/install.php` (DB host `db`, database/user `tropatt`, development password `tropatt_dev_password`; change all default passwords before production). The compose file builds a PHP 8.2 Apache image with the required extensions and MySQL 8.0; no prebuilt image is published yet, so Docker builds the application image locally.

**How do backups and disaster recovery work?**
Because TropaTT stores 100% of its data in a standard MySQL database and files in `upload/storage/`, complete backups take seconds:
1. Database: Standard `mysqldump -u <user> -p <dbname> > backup.sql` (or via phpMyAdmin / cPanel).
2. Files: Standard zip or rsync of `upload/storage/` and `api/.env`.
3. Automated Pre-Update Snapshots: Before applying any system update, the built-in update engine automatically creates a timestamped database and file backup with one-click rollback if an issue occurs.

**Can multiple users work simultaneously without data conflicts?**
Yes. Strict optimistic locking uses `row_version` / `expected_row_version` or `If-Match` on versioned updates, rejects stale writes with `409 ROW_VERSION_CONFLICT` (with `current_row_version`), and requires a precondition for API-key and MCP mutations by default while cookie-based web UI remains backward compatible.

**What are the exact minimum hardware and server requirements?**
- CPU: 1 vCPU (1.0 GHz+).
- RAM: 512MB RAM.
- Disk Space: 100MB for core files + storage for uploaded project attachments.
- PHP: 8.1 or 8.2 with PDO, OpenSSL, mbstring, cURL.
- Database: MySQL 8.0+ or MariaDB 10.4+.
- Web Server: Apache (with mod_rewrite) or Nginx.
- Compatible environments: Any $2–$3/mo shared hosting (cPanel, DirectAdmin, Plesk, ISPmanager), VPS, or bare-metal server.

**How does the Client Portal protect internal business confidentiality?**
External client contacts and contractors are invited with scoped Observer or Executor roles bound strictly to their specific project. They cannot access internal company team chats, other projects, client lists, price lists, or financial rate sheets.

**How does the Knowledge Base (Wiki) work?**
Features multi-level category hierarchies, rich Markdown and WYSIWYG article authoring, complete revision history with audit tracking, granular read/edit permissions per role, and public sharing links for client-facing guides and onboarding documentation.

**Can I connect multiple online stores (OpenCart, WooCommerce, Shopify)?**
Yes, with the optional Universal E-Commerce CMS Gateway module (`crm.ecommerce-gateway`, installed from the marketplace) supporting 11 platforms. It connects multiple storefronts, streams incoming orders into CRM tasks, maps customer records, synchronizes inventory levels, and fires HMAC-SHA256 authenticated webhooks.

**Can a freelancer use this?**
Yes. Minimum team size: 1. Manage clients, track tasks, plan your day with AI, analyze ideas — one tool, no per-seat pricing.

**Works on shared hosting?**
Yes. Standard PHP 8.1+/MySQL shared hosting ($2–$3/month) is enough. The browser installer handles everything.

**What can the AI do?**
28 workflows: idea analysis (turns a paragraph into a task plan), daily/weekly plans, task decomposition, summaries, checklists, risk reviews, meeting prep, and more. You bring your AI provider keys. Processing is server-side. AI never modifies data without your review.

**How does AI idea analysis work?**
You describe an idea → AI evaluates scope/risks/complexity → AI proposes a structured task hierarchy → you review → one click to convert to real tasks.

**Can AI agents like Claude Code, Cursor, or ChatGPT manage my CRM?**
Yes. TropaTT includes a built-in MCP (Model Context Protocol) server with 747 tools and 9 resources. Point your AI agent to `POST /api/index.php?route=api/v1/mcp` with a Bearer token. The default `core` profile exposes 63 tools including the full spec-driven development workflow and `crm_get_agent_updates`, and agents can read `tropatt://server/whats-new` and `tropatt://server/spec-workflow` for new capabilities and required workflows. The agent can search, create, and update tasks, specifications, change proposals, counterparties, knowledge articles, chats, structured experience episodes, project lessons and custom playbooks under the exact same RBAC permissions as human users; OAuth 2.1 and the A2A Agent Card provide standards-based discovery and scoped access. Details: [`docs_mcp/mcp_en.md`](docs_mcp/mcp_en.md).

**How do I build a custom module?**
A stock installation ships **without** modules: `upload/modules/` holds only its `.htaccess`, and modules are installed on demand from the marketplace (`marketplace.tropatt.com`) via **Administration → Modules → Marketplace** or by copying a package into that directory. The example modules live in `docs_modules/examples/modules/`. Modules live in `upload/modules/<module-name>/`. Each module contains a `manifest.json`, a `ServiceProvider.php` (for DI container binding), event listeners (`ModuleEvents`), UI slot injections (`PositionRegistry`), and transactional database migrations (`up()`/`down()`). Complete step-by-step developer tutorial: [`docs_modules/modules_en.md`](docs_modules/modules_en.md).

**Where's my data?**
On your server. TropaTT does not sync your data to any cloud and the developer has no access to your installation. By default the server only calls out to check for updates (`update.tropatt.com`) and to read the module marketplace catalog; both can be disabled in `api/config/update.php` / environment settings.

**User limits? Task limits?**
There are no plan-based caps. You can create as many users, tasks, projects, and clients as your server can handle.

**Does that mean unlimited performance?**
No. TropaTT removes vendor-side limits, not physics. Performance depends on PHP hosting, MySQL configuration, storage, indexes, background jobs, file volume, and concurrent users.

**Is commercial use allowed?**
Yes. TropaTT is released under the AGPL-3.0 license. You are free to use it commercially for your business, agency, and clients with zero fees.

**API access?**
Generated REST API endpoints (1068 core route records / 1223 method-level operations; modules add their own). OpenAPI 3.1 spec generated from code. Every feature is programmable.

**Can I customize it?**
Yes. PHP/MySQL stack, modules, REST API, webhooks, workflow rules, custom fields, roles, permissions.

**How do updates work?**
Updates are installed from the admin panel (**Admin → System Updates**, no SSH or Composer needed). An update server (`update.tropatt.com`) builds and signs ready packages from GitHub on a cron; your CRM downloads the package, verifies the signature, runs a safety preflight, creates a backup, applies files and database migrations, and can roll back from that backup if anything goes wrong. Modules are no longer part of the core package: they are installed and updated from the marketplace (**Admin → Modules → Marketplace**). Details: [`UPDATES.md`](UPDATES.md).

**Who built this?**
**Barinov Anton**, PHP developer. Creator of TropaTT.

---

### By the numbers

| Metric | Value |
|---|---|
| API endpoints | 1068 core route records (1223 method-level operations; installed modules add their own routes) |
| MCP tools | 747 tools + 9 resources + 5 built-in prompts/workspace custom playbooks — Model Context Protocol server for AI agents (63-tool default `core` profile, including SDD workflow and `crm_get_agent_updates`) |
| Spec-driven development | Living specifications + change proposals with ADDED/MODIFIED/REMOVED deltas, conflict-safe atomic archive, task checklists, Markdown import/export, web UI, REST API and MCP |
| Web routes | 80 named routes plus the empty default key |
| Backend services | `upload/api/system/library/service/` |
| Repositories | 93 (`upload/api/model/**/*Repository.php`) |
| Database migrations | 147 baseline migrations in the installer snapshot |
| Domain modules | 35+ |
| Optional modules | 33 example modules in `docs_modules/examples/modules/` plus marketplace connectors — incl. 14 migrations from Jira, Trello, Asana, Bitrix24, ClickUp, Todoist, Shtab, Worksection, Confluence, Kaiten, Toggl, ActiveCollab, Notion, Linear; GitHub, GitLab, Slack; Google & Yandex Calendar; WIP limits; draw.io; Raycast; E-Commerce Gateway; corporate mail, public forms, client portal, automation hub, storage and chat integrations. The stock install ships no modules. |
| E-Commerce Connectors | 11 storefront platforms (optional module) (OpenCart 1.5–4.x, WooCommerce HPOS, Shopify, 1C-Bitrix, InSales, CS-Cart, PrestaShop, Shop-Script, Moguta, Tilda, Magento 2) |
| JS modules | 51 JavaScript files under `upload/web/assets/js/`, no SPA framework, no build step |
| Public CI | PHP 8.1/8.2 lint, permissions, OAuth, MCP, migrations, MySQL smoke test, OpenAPI |
| AI endpoints | 74 |
| AI workflows | 28 |
| Feature flags | 40 |
| Frontend API coverage | Tracked against the generated route inventory |
| External PHP deps | 0 |
| Frontend vendor libs | 3 (Bootstrap 5, FA6, SortableJS) |
| OpenAPI tooling | `upload/api/scripts/generate_openapi.php` |
| Module CLI commands | 19 |
| Interface languages | 7 — English, Русский, Deutsch, Español, Français, Português, 中文 |
| Deployment options | Local machine, home/office server, VPS, cloud VM, shared hosting |
| External hosting starting point | ~$2–$3/month shared hosting |

---

### Tech stack

- **Backend:** PHP 8.1+, custom micro-kernel. Zero external packages. No Laravel/Symfony/Doctrine.
- **Database:** MySQL 8.0+ or MariaDB 10.4+.
- **Frontend:** PHP-rendered MPA with Bootstrap 5 for UI/layout and custom vanilla JS ES5+ modules for behavior. No React/Vue/Angular. No build step. No bundler.
- **Architecture:** PHP page controllers and REST share one installation. The web entry point checks sessions and page permissions.
- **Security:** Dual auth (cookie + CSRF for web, Bearer for API). Granular RBAC. SSRF protection. Rate limiting. File quarantine. Admin impersonation. Sanitized error responses.
- **Testing:** CI checks PHP syntax, access control, MCP mutations, OpenAPI coverage and MySQL installation.
- **AI layer:** Configurable providers (OpenAI, Anthropic, DeepSeek, Google, compatible). Intent-based workflows. Prompt templates. JSON Schema validation. Preview-before-apply.
- **Docs:** The OpenAPI generator and the API handlers use the same [specification builder](upload/api/system/library/support/OpenApiSpec.php).

---

### Project layout

```text
TropaTT/
├── upload/         # The CRM itself — copy the CONTENTS of this folder to your server
│   ├── api/        #   API core — controllers, services, repositories, config, migrations, scripts
│   ├── web/        #   Web UI — installer, pages, templates, JS modules, assets
│   ├── modules/    #   Empty in the stock install (only .htaccess) — modules are installed from the marketplace
│   ├── updater/
│   ├── storage/
│   ├── storage_api/
│   └── index.php   #   Root entry point
├── README.md       # You're reading it (docs and config stay at the repo root)
└── ...             # Other guides, LICENSE, .github/
```

Backend modules organized in 9 groups: Auth/Users · CRM (clients, counterparties, contacts) · Projects/Tasks · Planning (calendar, recurring, reminders) · Communication (chats, notifications, push) · Automation (workflows, SLA, webhooks) · Analytics (dashboards, reports) · AI/LLM (11 modules: providers, intents, suggestions, actions, jobs, prompts, schemas, usage, retention, semantic, context builders) · Admin (settings, logs, audit, flags, modules, storage, trash, search).

---

### Modules

TropaTT features a fully decoupled, hot-pluggable modular subsystem. Modules can register custom services in the DI container, listen to core synchronous lifecycle events, inject HTML/JS/CSS into 14 UI slots, execute transactional database migrations, and register console commands.

**5 Extension Pillars:**
1. **Manifest (`manifest.json`):** Semantic versioning, system compatibility, dependencies.
2. **Service Provider (`ServiceProvider.php`):** Clean dependency injection bindings.
3. **Event Bus (`ModuleEvents`):** Lifecycle hooks across core operations (`task.created`, `task.status_changed`, `client.updated`, etc.).
4. **UI Slot Injection (`PositionRegistry`):** 14 template slots to extend the UI without modifying core views.
5. **Database Migrations (`up()` & `down()`):** Automated schema updates with safe rollbacks.

> **Developer Guide:** Read the complete [Module Development Guide](docs_modules/modules_en.md) ([Русский](docs_modules/modules_ru.md) · [中文](docs_modules/modules_zh.md)) for code templates, testing practices, and packaging instructions.

The stock installation ships **no modules**. All of them are published on the marketplace and install with one click from **Admin → Modules → Marketplace**. Each integration module also has its own repository (MIT):

| Module | Repository |
|---|---|
| `crm.activecollab-migration` | [tropatt-module-activecollab-migration](https://github.com/Anton-Barinov/tropatt-module-activecollab-migration) |
| `crm.asana-migration` | [tropatt-module-asana-migration](https://github.com/Anton-Barinov/tropatt-module-asana-migration) |
| `crm.bitrix24-migration` | [tropatt-module-bitrix24-migration](https://github.com/Anton-Barinov/tropatt-module-bitrix24-migration) |
| `crm.clickup-migration` | [tropatt-module-clickup-migration](https://github.com/Anton-Barinov/tropatt-module-clickup-migration) |
| `crm.confluence-migration` | [tropatt-module-confluence-migration](https://github.com/Anton-Barinov/tropatt-module-confluence-migration) |
| `crm.drawio` | [tropatt-module-drawio](https://github.com/Anton-Barinov/tropatt-module-drawio) |
| `crm.github-integration` | [tropatt-module-github-integration](https://github.com/Anton-Barinov/tropatt-module-github-integration) |
| `crm.gitlab-integration` | [tropatt-module-gitlab-integration](https://github.com/Anton-Barinov/tropatt-module-gitlab-integration) |
| `crm.google-calendar` | [tropatt-module-google-calendar](https://github.com/Anton-Barinov/tropatt-module-google-calendar) |
| `crm.jira-migration` | [tropatt-module-jira-migration](https://github.com/Anton-Barinov/tropatt-module-jira-migration) |
| `crm.kaiten-migration` | [tropatt-module-kaiten-migration](https://github.com/Anton-Barinov/tropatt-module-kaiten-migration) |
| `crm.linear-migration` | [tropatt-module-linear-migration](https://github.com/Anton-Barinov/tropatt-module-linear-migration) |
| `crm.notion-migration` | [tropatt-module-notion-migration](https://github.com/Anton-Barinov/tropatt-module-notion-migration) |
| `crm.raycast` | [tropatt-module-raycast](https://github.com/Anton-Barinov/tropatt-module-raycast) |
| `crm.shtab-migration` | [tropatt-module-shtab-migration](https://github.com/Anton-Barinov/tropatt-module-shtab-migration) |
| `crm.slack-integration` | [tropatt-module-slack-integration](https://github.com/Anton-Barinov/tropatt-module-slack-integration) |
| `crm.todoist-migration` | [tropatt-module-todoist-migration](https://github.com/Anton-Barinov/tropatt-module-todoist-migration) |
| `crm.toggl-migration` | [tropatt-module-toggl-migration](https://github.com/Anton-Barinov/tropatt-module-toggl-migration) |
| `crm.trello-migration` | [tropatt-module-trello-migration](https://github.com/Anton-Barinov/tropatt-module-trello-migration) |
| `crm.wip-limit` | [tropatt-module-wip-limit](https://github.com/Anton-Barinov/tropatt-module-wip-limit) |
| `crm.worksection-migration` | [tropatt-module-worksection-migration](https://github.com/Anton-Barinov/tropatt-module-worksection-migration) |
| `crm.yandex-calendar` | [tropatt-module-yandex-calendar](https://github.com/Anton-Barinov/tropatt-module-yandex-calendar) |

---

### Under the hood

TropaTT runs as one PHP application. [The entry point](upload/index.php) sends requests to the web UI or API. PHP renders pages, vanilla JavaScript loads data, and services use PDO repositories. The web entry point also checks sessions and page permissions against MySQL.

**Follow a task edit through the code**

1. The [web route](upload/web/config/routes.php) named `tasks` opens [TasksController](upload/web/controller/Page/TasksController.php). The [browser client](upload/web/assets/js/api.js) sends the session cookie and a CSRF header on writes.
2. [REST routes](upload/api/config/routes.php) map `PATCH /api/v1/tasks/{public_id}` to [TaskController::update](upload/api/controller/task/TaskController.php). The [MCP handler](upload/api/controller/mcp/McpController.php) maps `crm_task` with `action=update` to `crmUpdateTask`. Both paths require `task.manage` for this operation.
3. [TaskService](upload/api/system/library/service/TaskService.php) checks access to the task and applies business rules. [TaskRepository](upload/api/model/task/TaskRepository.php) handles persistence. STORM uses `row_version` to reject a stale update. It grants no ownership lease. On conflict, read the current task and reconcile changes before retrying.

[Contributor checks](CONTRIBUTING.md#public-ci-checks) cover route permissions, MCP mutations, OAuth, migrations, MySQL installation and OpenAPI.

---

### Docs

Choose a reference by interface and language.

| Layer | Where | What |
|---|---|---|
| API tooling | `upload/api/scripts/generate_openapi.php` | OpenAPI generation entry point for API documentation automation |
| API reference | [English](docs_api/api_en.md) · [Русский](docs_api/api_ru.md) · [中文](docs_api/api_zh.md) | Complete REST API reference — endpoints, authentication, RBAC, and conventions (English / Русский / 中文) |
| MCP reference | [English](docs_mcp/mcp_en.md) · [Русский](docs_mcp/mcp_ru.md) · [中文](docs_mcp/mcp_zh.md) | Complete MCP server reference — 747 tools (63-tool core profile), 9 resources, 5 built-in + custom playbooks, structured experience, project lessons, OAuth 2.1, strict optimistic concurrency, spec-driven development workflow, authentication and RBAC (English / Русский / 中文) |
| Module developer guide | [English](docs_modules/modules_en.md) · [Русский](docs_modules/modules_ru.md) · [中文](docs_modules/modules_zh.md) | Complete module development guide — manifests, service providers, event bus, UI slots, and migrations (English / Русский / 中文) |
| Web docs | [`UPDATES.md`](UPDATES.md) | Self-update system reference: update server pipeline and the user update flow |
| Project root | `README.md`, `SECURITY.md`, `CONTRIBUTING.md`, [`MODULE_DEVELOPMENT.md`](MODULE_DEVELOPMENT.md), [`INSTALL_TROUBLESHOOTING.md`](INSTALL_TROUBLESHOOTING.md), [`SHARED_HOSTING_GUIDE.md`](SHARED_HOSTING_GUIDE.md), [`WEBHOOK_SECURITY.md`](WEBHOOK_SECURITY.md) | Public usage, security, contribution, module development, installation troubleshooting, shared hosting, and webhook security guidance |

---

### Open-source project files

The public repository includes standard project files for maintainers, contributors, security reports, and early adopters:

- [LICENSE](LICENSE) — AGPL-3.0 license.
- [CONTRIBUTING.md](CONTRIBUTING.md) — contribution workflow, checks, PR expectations, security checklist.
- [SECURITY.md](SECURITY.md) — vulnerability reporting, supported versions, disclosure policy.
- [`MODULE_DEVELOPMENT.md`](MODULE_DEVELOPMENT.md) — complete guide to building pluggable modules (manifest, service provider, events, positions, assets).
- [`INSTALL_TROUBLESHOOTING.md`](INSTALL_TROUBLESHOOTING.md) — fixes for PHP extensions, MySQL permissions, web server configs, and common errors.
- [`SHARED_HOSTING_GUIDE.md`](SHARED_HOSTING_GUIDE.md) — running on shared hosting (Apache, Nginx, LiteSpeed), `.htaccess` rules, cron configuration.
- [`WEBHOOK_SECURITY.md`](WEBHOOK_SECURITY.md) — webhook authentication, signature verification, replay protection, and retry policies.
- [`UPDATES.md`](UPDATES.md) — how the one-click self-update system works, signature verification, and rollback flow.

---

### Maintenance and contribution

TropaTT uses automated quality checks to help maintain a stable codebase. See [CONTRIBUTING.md](CONTRIBUTING.md) for public contribution guidance.

Basic checks available in a public clone:

```bash
find . -name "*.php" -not -path "./upload/vendor/*" -not -path "./upload/modules/*" -print0 | xargs -0 -n1 php -l
php upload/api/scripts/generate_openapi.php
php upload/api/scripts/api_coverage_check.php
```

Commit messages follow Conventional Commits (`feat:`, `fix:`, `docs:`, `refactor:`, `test:`, `chore:`).
---

### Security-sensitive areas

When contributing code, pay special attention to these security-critical layers:

1. **Authentication & Sessions:** Dual-auth architecture — cookie-based session with CSRF validation for the web UI, Bearer tokens for the API. Never bypass CSRF on state-changing web routes.
2. **Authorization (RBAC):** Every API endpoint checks permissions through `$this->authService->requirePermission(...)`. Never assume an authenticated user has admin access.
3. **Database Queries:** Always use prepared statements via the built-in `Database` PDO wrapper. Never concatenate user input into SQL queries.
4. **File Uploads & Storage:** Uploads pass MIME-type validation, size limits, and quarantine checks. Uploaded files are stored outside web-executable directories.
5. **SSRF Protection:** Outbound HTTP requests (webhooks, push notifications) validate target IPs to prevent SSRF against internal network endpoints.
6. **API Input Validation:** All controller endpoints validate input types, lengths, and required fields before processing.
7. **Agent surfaces (MCP / OAuth / Agent Card):** Keep every tool behind RBAC and workspace/owner isolation, preserve strict optimistic concurrency (`row_version` / `If-Match`) on versioned mutations, validate OAuth scopes and redirect URIs, treat tool results, custom playbooks, lessons and experience content as untrusted data, and never expose secrets in MCP audit logs or tool output.

---

### AI-assisted maintenance

TropaTT is designed to be easily maintained and extended by developers working alongside AI coding assistants:

- **Strict architectural conventions:** Clean separation of concerns (Controller → Service → Repository). No hidden magic or reflection hacks.
- **Self-contained micro-kernel:** An AI assistant can read the entire core framework without needing external library knowledge or guessing vendor behavior.
- **Consistent API response format:** Every endpoint returns `{ success: bool, data?: ..., error?: ... }`, making client-side code and tests completely predictable.
- **Machine-readable OpenAPI spec:** Tools like Claude Code, Cursor, Codex, and Copilot can ingest `openapi.json` to instantly understand all available endpoints and parameters.
- **Built-in MCP Server:** Connect your AI directly to the application via Model Context Protocol (747 tools) to query data, inspect configurations, and assist in day-to-day operations.

---

### Who built this

TropaTT is created and actively maintained by **Anton Barinov** — PHP developer and architect.

- **GitHub:** [@Anton-Barinov](https://github.com/Anton-Barinov)
- **Website:** [tropatt.com](https://tropatt.com)
- **Live Demo:** [demo.tropatt.com](https://demo.tropatt.com)

If you find TropaTT useful for your business or agency, consider starring the repository on GitHub!

---

### Copyright and attribution

**Copyright © 2026 Anton Barinov.**

TropaTT is free software released under the [GNU AGPL-3.0](LICENSE): you may use, study, modify and share it — including commercially — provided the source of derived deployments stays available and the license terms are kept.

**Removing, hiding, altering or renaming the author's copyright notices and attribution in this project is prohibited.** That covers, without limitation:

- the `LICENSE` (AGPL-3.0) text and any copyright line attached to it;
- the author credit in this README («Who built this» / «Кто сделал» / «谁做的») and the `Copyright © Anton Barinov` notice in documentation, release notes and package manifests;
- copyright and author headers inside source files, module manifests and installer output;
- the author's name, project name and attribution strings rendered by the UI or printed by the CLI.

Every fork, mirror, downstream packaging and derivative deployment must keep those notices intact and must not present the work as authored by someone else. Derivative works must not imply that the original author endorses or supports them. Nothing here restricts the rights the AGPL-3.0 grants you; it only asks that authorship stays visible wherever the code travels.

Questions about attribution in a specific context: open an issue before publishing.

## Русский

### Что такое TropaTT

TropaTT — это бесплатная self-hosted CRM и платформа управления работой с открытым исходным кодом на PHP и MySQL, созданная для агентской работы и команд, действующих вместе с ИИ-агентами. В одной системе собраны CRM, задачи, проекты, Канбан, Гант, календарь, командный чат, база знаний (Wiki), клиентский портал, финансовый учет ставок и прайс-листов, универсальный e-commerce CMS шлюз, автоматизация, REST API, OpenAPI 3.1, Model Context Protocol (MCP) сервер (747 инструментов, 9 ресурсов), 20+ ИИ-процессов, полноценный spec-driven development, структурированный переносимый опыт агентов, командные уроки проектов и пользовательские MCP-плейбуки. Всё это разворачивается на вашем сервере, VPS, локальной машине или обычном PHP-хостинге — без оплаты за каждого пользователя и без тарифных лимитов.

**Бесплатно навсегда — без подвоха.** TropaTT на 100% бесплатна и имеет открытый исходный код (AGPL-3.0): нет лицензионных платежей, подписок, оплаты за рабочее место и тарифных ограничений. Вы платите только за выбранный хостинг — или вообще ничего, если ставите её на свою машину.

> ### 🚀 Идеально подходит для агентской работы
>
> **TropaTT создана как операционная основа для автономных ИИ-агентов и команд, работающих вместе с ними.** Все сущности — задачи, проекты, клиенты, контакты, контрагенты, чаты, календарь, база знаний и живые спецификации — доступны через единый REST API с проверкой прав и встроенный MCP-сервер (**747 инструментов, 9 ресурсов**). Агенты получают многошаговую оркестрацию (`crm_agent_bundle`), долговременную память между сессиями (`crm_agent_memory`), структурированный переносимый опыт (`crm_agent_experience`), модерируемые командные уроки проектов (`crm_project_lesson`), пользовательские MCP-плейбуки рабочего пространства, автоматическое обнаружение возможностей (`crm_get_agent_updates`), строгую оптимистическую блокировку (`row_version` / `If-Match`), запрет root для MCP по умолчанию, scoped-пресеты API-ключей и approvals для outbound/экспорта, OAuth 2.1 и полноценный spec-driven development. Подключите Claude Code, Cursor, Codex, OpenDevin, ChatGPT или любого MCP-совместимого агента — и он сможет выполнять реальную работу под тем же RBAC, с аудитом и без прямого доступа к базе данных. Для контролируемой агентской работы встроены read-only права `*.view`, изоляция памяти по workspace и владельцу, MCP-аннотации поведения инструментов, идемпотентные ключи и безопасный аудит MCP-вызовов без утечки аргументов.

Проект создан для людей, которые каждый день ведут реальную работу: фрилансеров с десятками клиентов, небольших агентств, сервисных компаний, интернет-магазинов с несколькими витринами, выездных бригад, студий и команд, которым надоело держать клиентов в одной системе, задачи во второй, чат в третьей, а отчёты — в таблицах. Полноценное решение задачи импортозамещения зарубежных сервисов (Jira, Confluence, Asana, Notion, Trello, ClickUp, Slack).

Главная идея — контроль. В TropaTT нет оплаты за каждого пользователя и нет тарифных ограничений на количество пользователей, задач, проектов или клиентов. Данные, бэкапы, интеграции и решение об обновлениях остаются у вас. При этом производительность не бесконечная: реальный предел зависит от хостинга, базы данных, настроек, файлов и нагрузки. Малой команде достаточно начать с недорогого PHP/MySQL-хостинга (от 150–250 ₽/мес), а при росте перейти на более мощную инфраструктуру.

---

### Почему TropaTT

Проблема вот в чём. Клиенты — в одном приложении. Задачи — в другом. Чат команды — в третьем. Календарь — в четвёртом. Таблица для учёта. Ничего не связано между собой. А потом облачный провайдер поднимает цены, урезает лимиты, или случается сбой.

**TropaTT заменяет этот хаос одной самостоятельной системой:**

- **Идеально подходит для агентской работы — агентная архитектура «из коробки».** Планирование, задачи, проекты, CRM, чаты, календарь, база знаний и спецификации доступны автономному агенту через тот же REST API с проверкой прав и встроенный MCP-сервер (747 инструментов, 9 ресурсов), что и веб-интерфейсу. Многошаговая оркестрация (`crm_agent_bundle`), долговременная память (`crm_agent_memory`), оптимистическая блокировка (`row_version`), автоматическое обнаружение возможностей (`crm_get_agent_updates`) и нативный spec-driven development превращают TropaTT в полноценный управляемый контур для агентской работы — а не в прикрученного сбоку чат-бота.
- **CRM + Таск-менеджер + Проектный трекер в одном инструменте.** Карточки клиентов, иерархии задач, Канбан-доски, диаграммы Ганта, встроенный командный чат, база знаний и клиентский портал работают на одних данных. Никакого копирования между приложениями. Никакой потери контекста.
- **20+ ИИ-инструментов, которые реально помогают работать.** AI-проработка идей превращает сырую мысль в структурированный план задач. AI-план на день подсказывает приоритеты. AI генерирует сводки, декомпозиции, чеклисты, оценки рисков, подготовку к встречам — не покидая рабочее пространство.
- **Встроенный сервер Model Context Protocol (MCP).** Подключайте Claude Code, Cursor, Codex, OpenDevin, ChatGPT и других ИИ-агентов напрямую к CRM (747 инструментов, 9 ресурсов) с разделением прав доступа (RBAC).
- **Накопление знаний агентов и команды.** Агенты записывают изолированные по workspace и владельцу эпизоды опыта (`crm_agent_experience`), превращают их в модерируемые командные уроки проектов (`crm_project_lesson`) и переиспользуют пользовательские MCP-плейбуки через `prompts/list` и `prompts/get`; OAuth 2.1, A2A Agent Card и подтверждения человеком делают каждое действие агента управляемым.
- **Встроенная разработка по спецификациям (SDD).** Живые спецификации с требованиями RFC 2119 и сценариями GIVEN/WHEN/THEN, предложения изменений с дельтами `ADDED`/`MODIFIED`/`REMOVED`, чек-листами задач, проверкой конфликтов и атомарным архивированием, а также импорт/экспорт Markdown — для людей и ИИ-агентов.
- **Встроенный командный чат.** Обсуждайте проекты и задачи там же, где идёт работа. Никакого Slack, Discord или отдельной подписки на мессенджер.
- **Универсальный E-Commerce CMS Шлюз.** Канонический JSON-контракт и набор коннекторов для 11 платформ (OpenCart 1.5–4.x, 1С-Битрикс, WooCommerce HPOS, InSales, CS-Cart, PrestaShop, Shop-Script, Могута, Tilda, Shopify, Magento 2) с HMAC-SHA256 подписями, двусторонней синхронизацией заказов и остатков.
- **Без искусственных SaaS-лимитов.** Пользователи, задачи, проекты и клиенты не ограничены тарифным планом. Реальные ограничения задаёт ваш сервер, база данных, хранилище и настройки.
- **Полная приватность.** Клиенты, задачи, файлы, чаты и бизнес-данные остаются на вашем сервере в выбранной юрисдикции — выполнение 152-ФЗ и GDPR под вашим контролем. Никаких внешних трекеров и сторонних облаков.
- **Работает везде, где есть PHP и MySQL.** Локальный компьютер, домашний или офисный сервер, VPS, облачная VM или недорогой шаред-хостинг.
- **Ноль внешних PHP-зависимостей.** Никаких Laravel, Symfony, Doctrine, Composer-дерева из сотен пакетов. Всё микроядро написано вручную. Вы разворачиваете одну надежную кодовую базу.
- **Установка через браузер.** Загрузите файлы, откройте установщик в браузере, введите данные MySQL, создайте администратора. Без терминала, командной строки и DevOps.

#### Сравнение с аналогами

| Параметр / Функция | TropaTT | Битрикс24 (Облако/Коробка) | Jira Software + Service Desk | HubSpot CRM | EspoCRM / SuiteCRM |
|---|---|---|---|---|---|
| **Лицензия и стоимость** | **100% Бесплатно и Open Source (AGPL-3.0)** | Бесплатный тариф сильно урезан / от 1 990 до 13 990+ ₽/мес | От $8.15–$16/пользователь/мес | От $50–$500+/мес | Бесплатная база / платные пакеты расширений |
| **Ограничения по пользователям** | **Без ограничений (0 ₽ за рабочее место)** | Лимиты по тарифам (5 / 50 / 100 / Enterprise) | Оплата за каждого пользователя | Оплата за пользователей и контакты | Часто требует покупки Enterprise-расширений |
| **Системные требования** | **Лёгкая (PHP 8.1+, MySQL, без демонов)** | Высокие (от 4–8GB RAM, Java, Push-демон, Redis) | Высокие (от 4–8GB RAM, Java JVM, Node.js) | Только облако (нет on-premise) | Средние (требует Node.js/Redis для очередей) |
| **Поддержка хостинга** | **Любой шаред-хостинг от 150 ₽/мес (cPanel/ISPmanager), VPS, сервер** | Требуется мощный VPS/VDS или выделенный сервер | Требуется выделенный VPS или Atlassian Cloud | Только SaaS | VPS / Выделенный сервер |
| **Внешние PHP/npm зависимости** | **0 пакетов (Собственное микроядро, без установки через Composer)** | Сотни проприетарных библиотек | Сложный стек Java/JS | Закрытый SaaS | 100+ пакетов Composer/npm |
| **Единый комбайн** | **CRM + Задачи + Канбан + Гант + Чат + База знаний + Портал + Прайсы** | Комплексный, но перегруженный интерфейс | Только задачи (нужны Confluence, Slack, CRM) | Только CRM (нужны Jira, Slack и др.) | Фокус на CRM (слабые задачи/чат/Гант) |
| **ИИ и протокол MCP** | **Идеально для агентской работы: встроенный MCP-сервер (747 инструментов, 9 ресурсов) + spec-driven development + 28 ИИ-процессов (свои ключи, 0% наценки)** | Проприетарный CoPilot (платные пакеты) | Atlassian Intelligence (только enterprise) | HubSpot Breeze (дорогие тарифы) | Нет или базовый плагин сообщества |
| **E-Commerce интеграции** | **Модуль-коннектор для 11 CMS (OpenCart, 1С-Битрикс, InSales, WooCommerce и др.)** | Встроенный магазин 1С-Битрикс, платные модули | Нет (требуется Zapier/самописный шлюз) | Платные интеграции | Ограниченные сторонние модули |
| **Суверенитет данных** | **100% на вашем сервере (соответствие законам — под вашим контролем; телеметрия остаётся в вашей базе)** | Хранение в облаке вендора или в коробке | Atlassian Cloud (серверы за пределами РФ) | Облако HubSpot | Доступен self-hosted |

---

### Для кого

TropaTT подходит всем, кто управляет клиентами и исполняет работу — независимо от размера команды, отрасли или роли:

**По размеру команды:**
- **Фрилансеры и соло-предприниматели** с 5–50 клиентами, которым нужен учёт задач, планирование дня с ИИ и вся история проектов в одном месте — без оплаты за каждое рабочее место.
- **Малые команды (2–15 человек)**, которым нужна CRM, задачи, чат и прозрачность проектов без зоопарка подписок.
- **Растущие компании (15–100+ человек)**, которым нужны роли, права доступа, автоматизация, SLA, согласования, вебхуки и API-интеграции — без ценников enterprise SaaS.

**По отрасли:**
- Маркетинговые и рекламные агентства, управляющие клиентскими кампаниями, сроками и результатами.
- IT-компании и команды разработки, отслеживающие проекты, баги, релизы и коммиты.
- Интернет-магазины и ритейлеры, синхронизирующие заказы, остатки и клиентскую базу из OpenCart, 1С-Битрикс, WooCommerce, InSales, Tilda и маркетплейсов.
- Дизайн-студии и креативные агентства, управляющие правками, активами и клиентскими согласованиями.
- Монтажные, строительные и выездные сервисные компании, координирующие задачи по объектам.
- Консалтинг, юрфирмы и профессиональные услуги, ведущие клиентские дела, учет почасовых ставок и документы.
- B2B-сервисные компании с контрагентами, договорами и повторяющейся работой.
- Любые команды, которым нужна и CRM, и таск-менеджер — а не что-то одно.

**По роли:**
- Основатели и руководители, которым нужна картина происходящего по клиентам, проектам и командам.
- Проджект-менеджеры, планирующие сроки по Ганту, отслеживающие вехи и управляющие загрузкой.
- Тимлиды, распределяющие задачи, контролирующие исполнение и координирующие через встроенный чат.
- Исполнители, которым нужен понятный список задач, план на день и сфокусированное рабочее пространство.

**Для агентской работы:**
- **Автономные ИИ-агенты и агентные команды**, которым нужна безопасная и аудируемая система учёта — 747 MCP-инструментов, 9 ресурсов, нативный spec-driven development, долговременная память, структурированный опыт, модерируемые уроки проектов, пользовательские плейбуки и выполнение операций с правами, эквивалентными правам пользователей.

---

### Что внутри

**CRM и управление клиентами.** Карточки клиентов, контрагенты, компании, контакты, организации, отделы, команды. Настраиваемые поля под вашу отрасль. Детальные страницы клиентов с историей проектов, задач и коммуникаций. Управление контрагентами для B2B-отношений с заказчиками, подрядчиками, партнёрами и поставщиками.

**Таск-менеджер и исполнение.** Полная иерархия задач: родительские задачи, подзадачи, чеклисты. Статусы, приоритеты, сроки, исполнители, теги. Комментарии с вложениями и @упоминаниями. Шаблоны задач для повторяющейся работы. Зависимости между задачами. WIP-лимиты для предотвращения перегрузки. Массовые действия.

**Управление проектами.** Страницы проектов с вехами, рисками, контекстом загрузки и временными шкалами. Канбан-доски для потокового исполнения. Диаграммы Ганта для обзора сроков и зависимостей. Шаблоны проектов.

**Разработка по спецификациям (SDD).** Встроенное рабочее пространство живых спецификаций и предложений изменений. Требования с уровнями RFC 2119 (`must`/`should`/`may`) и сценариями GIVEN/WHEN/THEN; изменения с целью, объёмом, дизайном, целевыми спецификациями, дельтами `ADDED`/`MODIFIED`/`REMOVED` и чек-листом задач; атомарное архивирование в живые спецификации с проверкой ревизий, аудитом и экспортом/импортом Markdown. Доступно в веб-интерфейсе (`route=specs`), REST API и MCP, с изоляцией рабочих пространств и правами `spec.view`/`spec.manage`.

**Опыт агентов и командные уроки.** Записывайте структурированные эпизоды опыта (контекст, действие, ожидаемый/фактический результат, вывод, ключи переноса, теги, уверенность и оценку применимости) в изолированном по workspace и владельцу разделе «Опыт агентов» (`route=agent-experience`, REST `/api/v1/agent-experience`, MCP `crm_agent_experience`). Превращайте эпизод в модерируемый урок проекта (`route=project-lessons`, REST `/api/v1/projects/{project_public_id}/lessons`, MCP `crm_project_lesson`): участники проекта предлагают уроки, модераторы проекта одобряют или отклоняют их с комментарием, одобренные уроки видны команде проекта, а автор может сохранить необязательную ссылку на свой исходный эпизод опыта. Эпизоды и уроки находят кандидатов в дубликаты, поддерживают объединение с заменой дубликата, отдают decay/freshness жизненный цикл и метрики качества (устаревшие, дубликаты, покрытие ссылками), а урок может ссылаться на доступную задачу того же проекта.

**Пользовательские MCP-плейбуки и Agent Card.** Администраторы рабочего пространства публикуют собственные MCP-плейбуки (`route=admin-agent-playbooks`, REST `/api/v1/admin/agent-playbooks`) вместе с пятью встроенными инженерными плейбуками через `prompts/list` и `prompts/get`; каждое изменение плейбука версионируется с построчным diff и восстановлением. Дашборд наблюдаемости MCP (`route=admin-agent-observability`, `GET /api/v1/ops/agent-observability`) показывает запуски, конфликты блокировки, оценку расходов AI по токенам и асинхронные задачи, поддерживает ограниченный экспорт телеметрии JSON/CSV/Prometheus/OTLP/`otlp_traces`; CLI-инструменты охватывают каталог MCP, репрезентативные запросы БД, детерминированную оценку решений (`agent_decision_eval.php`) и локальную репетицию нагрузки (`agent_load_rehearsal.php`). Длительные многошаговые запуски агентов (`crm_agent_run`, `/api/v1/agent-runs`) сохраняют упорядоченные шаги с шифрованием аргументов и результатов, ограниченным исполнением через cron, ретраями/backoff, отменой и approval-гейтами. API-ключи можно неизменяемо привязать к одному ресурсу `project` или `task` (`bound_resource_type` / `bound_resource_public_id`), а `crm_agent_experience` поддерживает локальное смысловое ранжирование RU/EN (`search_mode=semantic`). Для обнаружения агентов используются A2A Agent Card `/.well-known/agent-card.json` (схема v0.3) и метаданные OAuth 2.1 protected-resource / authorization-server.

**Персональное планирование.** «Мой день» и «Моя неделя» — для индивидуальной и командной приоритизации. AI-планы на день и неделю на основе ваших реальных задач, сроков и календаря.

**Календарь.** События с привязкой к задачам и проектам. Повестка и обзор расписания. Настраиваемые рабочие дни, праздники и рабочие часы для расчёта SLA-сроков.

**Встроенный командный чат.** Полный CRM-мессенджер: чаты проектов, личные чаты, группы. Сообщения, вложения, изображения, @упоминания, ответы, URL-роутинг, живой polling. Не нужен Slack, Discord или Telegram.

**База знаний и Wiki.** Иерархическая структура разделов и статей, форматирование Markdown и WYSIWYG, версионирование статей с историей изменений, гибкое разграничение прав чтения/редактирования и возможность публичного шаринга для клиентских инструкций.

**Клиентский портал и внешние пользователи.** Приглашение представителей клиентов и субподрядчиков с изолированными правами наблюдателя (просмотр и комментарии) или исполнителя (с логированием времени) только в разрешенные проекты. Клиенты никогда не увидят внутренние чаты компании и чужие проекты.

**Прайс-листы, финансовые ставки и биллинг.** Учет себестоимости, ставок биллинга клиентам и выплат подрядчикам. Финансовые снепшоты при логировании трудозатрат и закрытие отчетных периодов от изменений задним числом.

**Универсальный E-Commerce CMS Шлюз.** Единый интеграционный слой для 11 CMS (OpenCart 1.5–4.x, 1С-Битрикс, WooCommerce HPOS, InSales, CS-Cart, PrestaShop, Shop-Script, Могута, Tilda, Shopify, Magento 2) с HMAC-SHA256 подписями, синхронизацией заказов, клиентов и складских остатков.

**Уведомления.** Оповещения в реальном времени о назначении задач, комментариях, упоминаниях, изменениях сроков, согласованиях и системных событиях. Push-уведомления через браузерное API. Центр уведомлений с историей.

**Аналитика и дашборды.** Обзорный дашборд бизнеса. KPI, анализ загрузки, сигналы рисков, отчёты по ёмкости команды. Все данные из реального исполнения проектов и задач.

**Администрирование.** Пользователи, роли, гранулярные права доступа, статусы, приоритеты, SLA-политики, workflow-правила, вебхуки, API-клиенты, модули, аудит-логи, feature-флаги, лимиты, настройки AI-провайдеров — всё из панели администратора.

**Мультиязычность и локализация.** 7 встроенных языков интерфейса (русский, английский, китайский, испанский, португальский, немецкий, французский), нативная поддержка письма справа налево (RTL: арабский, иврит, персидский, урду) с зеркалированием структуры страниц, управление языками в панели администратора (`web/admin-languages`), безопасный установщик языковых пакетов из ZIP или каталога с AST-валидацией и экспорт в ZIP в один клик.

**Перенос данных и интеграции.** Перенесите работу из других трекеров без потери накопленного. Коннекторы односторонней миграции переносят в TropaTT доски, списки, проекты, задачи, статусы и пользователей из Jira, Trello, Asana, Битрикс24, ClickUp, Todoist, Shtab, Worksection, Confluence, Kaiten, Toggl, ActiveCollab, Notion и Linear. Синхронизация с Google Календарём и Яндекс Календарём держит события в актуальном состоянии; GitHub и GitLab синхронизируют issues и merge requests с задачами; Slack отправляет уведомления; draw.io добавляет диаграммы; Raycast подключается через MCP.

**Идеи и AI-проработка.** Захватите сырую идею, запрос клиента или бизнес-проблему. AI анализирует реализуемость, риски и сложность. AI предлагает структурированную иерархию задач. Просмотрите и превратите в реальные задачи одним кликом. Превращает «надо бы что-то сделать с X» в план действий за минуты.

---

### Обзор возможностей

| Область | Что входит | Зачем это нужно |
|---|---|---|
| **CRM** | Клиенты, контрагенты, компании, контакты, оргструктура | Все деловые связи компании в одной базе |
| **Задачи** | Иерархия, подзадачи, чеклисты, WIP-лимиты, зависимости, шаблоны, ключи (PRJ-001) | Полноценный таск-трекер вместо сторонней подписки |
| **Проекты** | Вехи, риски, диаграмма Ганта, контекст загрузки, шаблоны | Контроль сроков, ресурсов и персональной ответственности |
| **Канбан** | Drag-and-drop доски для потоковой работы | Наглядное управление статусами, устранение узких мест |
| **Гант** | Временная шкала с автоматическим учетом зависимостей | Прозрачность дедлайнов и реалистичное планирование |
| **Календарь** | События, повестка, день/неделя, производственный календарь | Привязка встреч и дедлайнов к реальным задачам |
| **Чат** | Встроенный мессенджер — каналы, ЛС, файлы, @упоминания | Обсуждения непосредственно в контексте задач и проектов |
| **База знаний** | Иерархия разделов, Markdown/WYSIWYG, версионирование, права | Регламенты, инструкции и документация внутри компании |
| **Клиентский портал**| Гостевой доступ для заказчиков (просмотр, согласование, задачи) | Прозрачность для клиента без риска утечки внутренних данных |
| **Ставки и прайсы** | Учет себестоимости, биллинга и выплат через именованные прайс-листы | Точный финансовый учет трудозатрат и рентабельности |
| **CMS Шлюз** | Коннекторы к 11 платформам (модуль) (OpenCart, 1С-Битрикс, WooCommerce и др.) | Автоматический импорт заказов и синхронизация остатков |
| **Уведомления** | Оповещения в реальном времени, web push, центр истории | Контроль дедлайнов, согласований и назначений |
| **Аналитика** | Дашборды, KPI, загрузка команды, карта рисков | Управленческие решения на основе фактических данных |
| **Автоматизация** | Workflow-правила, SLA-контроль, согласования, вебхуки | Меньше рутины, защита от человеческого фактора |
| **ИИ (20+ сценариев)**| Проработка идей, декомпозиция, планы дня, чеклисты, риски | ИИ как реальный ассистент, экономящий часы времени |
| **Spec-driven development** | Живые спецификации, требования и сценарии, предложения изменений с дельтами ADDED/MODIFIED/REMOVED, конфликтобезопасный атомарный архив, задачи, импорт/экспорт Markdown, веб-UI + REST + MCP | Требования прозрачны и проверяемы; люди и агенты меняют поведение через согласованные предложения без взаимной перезаписи |
| **Опыт агентов** | Структурированные переносимые эпизоды (`crm_agent_experience`, `/api/v1/agent-experience`, `route=agent-experience`), обратная связь по применимости, опциональные связи с проектом/задачей | Обмен опытом между задачами с изоляцией workspace и владельца |
| **Командные уроки проектов** | Модерируемые уроки проекта (`crm_project_lesson`, REST `/api/v1/projects/{project_public_id}/lessons`, `route=project-lessons`), опциональная ссылка на исходный эпизод автора | Проверенные знания команды переиспользуются безопасно |
| **MCP-плейбуки и Agent Card** | 5 встроенных + пользовательские промпты рабочего пространства (`route=admin-agent-playbooks`), OAuth 2.1, `/.well-known/agent-card.json` (A2A v0.3) | Повторяемые агентские сценарии и стандартное обнаружение |
| **MCP Сервер** | 747 инструментов + 9 ресурсов (63-инструментальный профиль `core`), 5 встроенных и пользовательские плейбуки, OAuth 2.1, A2A Agent Card для Claude Code, Cursor, Codex, ChatGPT | Прямое безопасное управление CRM для ИИ-агентов |
| **Модульный SDK** | Hot-pluggable модули, шина событий `ModuleEvents`, UI-слоты, миграции | Расширение функционала без правок ядра |
| **Администрирование** | Пользователи, роли, RBAC-права, feature-флаги, логи аудита | Полный контроль над безопасностью и функционалом |
| **Интейк заявок** | Сбор и первичная сортировка входящих обращений до создания задач | Отделение сырых лидов от утвержденного бэклога |
| **Приватность** | Данные на вашем сервере; наружу — только проверка обновлений и каталог маркетплейса (отключаются) | Полный суверенитет, соответствие 152-ФЗ и GDPR под вашим контролем |
| **Без лимитов** | Пользователи, задачи, проекты и файлы не ограничены тарифом | Масштабирование зав