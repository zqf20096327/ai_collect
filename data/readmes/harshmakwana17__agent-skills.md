<p align="center">
  <img src="assets/hero-banner.svg" alt="Agent Skills - 39 reusable AI agent skills, 680 reference guides, and 82 project documentation templates for Google Antigravity, Claude Code, Cursor, and OpenAI Codex, created and maintained by Harsh Makwana" width="100%" />
</p>

<h1 align="center">Agent Skills - Reusable AI Agent Skills Library</h1>

<p align="center">
  <strong>A documentation-first library of 39 portable <code>SKILL.md</code> packages, 680 specialist reference guides, and 82 project templates for planning, designing, building, auditing, and shipping software with AI coding agents.</strong>
</p>

<p align="center">
  Created and maintained by <a href="https://github.com/harshmakwana17">Harsh Makwana</a> · Follows the <a href="https://agentskills.io/specification">Agent Skills specification</a>
</p>

<p align="center">
  <a href="#interactive-studio-preview">Interactive Studio</a> ·
  <a href="#what-it-does">What It Does</a> ·
  <a href="#how-it-works">How It Works</a> ·
  <a href="#quick-start">Quick Start</a> ·
  <a href="#skill-catalog">Skill Catalog (39 Cards)</a> ·
  <a href="#project-documentation-templates">Templates (82)</a> ·
  <a href="#recommended-project-workflow">Workflow</a> ·
  <a href="#usage-examples">Examples</a> ·
  <a href="#faq">FAQ</a>
</p>

<p align="center">
  <img src="assets/stats-bar.svg" alt="Library inventory: 39 independently versioned skill packages, 680 reference guides, 82 project templates (76 baseline plus 6 supplementary), 4+ documented AI coding tools, and 100% portable Markdown with zero runtime dependencies" width="100%" />
</p>

---

## Interactive Studio Preview

Want a left-sidebar IDE explorer with smooth animated dropdowns, `⌘K` live search across all **39 skills**, **680 reference guides**, and **82 templates**, 1-click prompt copying, and multi-tab Markdown inspection? Launch **Agent Skills Studio**, or use the collapsible quick-jump tree below:

<p align="center">
  <a href="https://harshmakwana17.github.io/agent-skills/studio.html"><img src="assets/studio-showcase.svg" alt="Agent Skills Studio - Interactive Left-Sidebar Explorer preview showing 5 domains, 39 skills, nested SKILL/EVAL/SRCS/TMPL files, and live Markdown workspace. Click to open." width="100%" /></a>
</p>

<p align="center">
  <a href="https://harshmakwana17.github.io/agent-skills/studio.html"><strong>[ LAUNCH FULL INTERACTIVE STUDIO (LEFT SIDEBAR + ⌘K SEARCH) ↗ ]</strong></a>
</p>

<details>
<summary><strong>[ EXPLORER TREE ] Quick-jump to any of the 39 skills directly on GitHub</strong></summary>

- **01 · AI &amp; Project Orchestration (7):** [Project Orchestrator](skills/project-orchestrator/SKILL.md) (`1.1.0`) · [Vibe Coding](skills/vibe-coding/SKILL.md) · [Skill Creator](skills/skill-creator/SKILL.md) · [Prompt Engineering](skills/prompt-engineering/SKILL.md) · [Context Engineering](skills/context-engineering/SKILL.md) · [Agent Engineering](skills/agent-engineering/SKILL.md) · [AI Research](skills/ai-research/SKILL.md)
- **02 · Product, Architecture &amp; Engineering (10):** [Product Management](skills/product-management/SKILL.md) · [System Design](skills/system-design/SKILL.md) · [SaaS Development](skills/saas-development/SKILL.md) · [Full Stack Development](skills/full-stack-development/SKILL.md) · [Frontend Development](skills/frontend-development/SKILL.md) · [Backend Development](skills/backend-development/SKILL.md) · [API Development](skills/api-development/SKILL.md) · [Database Engineering](skills/database-engineering/SKILL.md) · [Auth &amp; Authorization](skills/authentication-authorization/SKILL.md) · [Third-Party Integration](skills/third-party-integration/SKILL.md)
- **03 · Design, Frontend Systems &amp; Creative Dev (8):** [UI/UX Design](skills/ui-ux-design/SKILL.md) · [Brand Identity](skills/brand-identity/SKILL.md) · [Design System](skills/design-system/SKILL.md) · [Responsive Design](skills/responsive-design/SKILL.md) · [Client-First Dev](skills/client-first-development/SKILL.md) · [Webflow Development](skills/webflow-development/SKILL.md) (`1.2.0`) · [GSAP &amp; Motion](skills/gsap-motion-animation/SKILL.md) · [Three.js &amp; 3D Dev](skills/threejs-3d-development/SKILL.md)
- **04 · Quality, Security &amp; Release Engineering (9):** [Code Review](skills/code-review/SKILL.md) · [Debugging](skills/debugging/SKILL.md) · [Refactoring](skills/refactoring/SKILL.md) · [Software Testing](skills/software-testing/SKILL.md) · [Security Audit](skills/security-audit/SKILL.md) · [Accessibility Audit](skills/accessibility-audit/SKILL.md) · [Performance Opt.](skills/performance-optimization/SKILL.md) · [Git &amp; GitHub](skills/git-github/SKILL.md) · [Deployment &amp; DevOps](skills/deployment-devops/SKILL.md)
- **05 · Search, Content &amp; Agency Delivery (5):** [Technical SEO, AEO &amp; GEO](skills/technical-seo/SKILL.md) · [Content &amp; Copywriting](skills/content-copywriting/SKILL.md) · [Technical Docs](skills/technical-documentation/SKILL.md) · [Project Management](skills/project-management/SKILL.md) · [Client Communication](skills/client-communication/SKILL.md)

</details>

---

## What It Does

**Agent Skills** is a canonical library of reusable, domain-specific AI coding workflows written in portable Markdown (`SKILL.md` with YAML frontmatter). Instead of repeating fragile, ad-hoc prompts on every project, developers and agencies copy only the skill folders they need into **Google Antigravity**, **Claude Code**, **Cursor**, or **OpenAI Codex** so AI agents follow structured engineering rules, ask missing decisions up front, stop at explicit human approval gates, and report verified evidence.

Every skill package in this library is independently versioned and designed to work alongside a shared **76-entry documentation baseline** (plus 6 supplementary worksheets), keeping design systems, architecture decisions, security checks, and SEO/AEO/GEO practices aligned from discovery through release readiness.

> **Scope note:** This repository is the canonical source library. Skills define professional workflows, guardrails, and expected deliverables - they do **not** grant permissions, install packages, execute tests automatically, or guarantee agent behavior. Templates are starting points, not approved project documentation.

### Why use Agent Skills instead of ad-hoc prompts?

<p align="center">
  <img src="assets/comparison-matrix.svg" alt="Side-by-side comparison showing Agent Skills Library vs Ad-Hoc Chat Prompts and Single Global Rules File across domain depth, approval safety, portability, documentation baseline, verification honesty, and semantic versioning" width="100%" />
</p>

<details>
<summary><strong>View accessible text comparison summary</strong></summary>

- **Domain depth:** Ad-hoc prompts are forgotten between chats; single global rules bloat context; **Agent Skills** loads only the modular skill needed (**39 skills, 680 reference guides**).
- **Approval safety:** Ad-hoc prompts jump straight into coding; **Agent Skills** enforces explicit **owner sign-off gates** before coding, Git writes, or releases.
- **Portability:** Works across **Google Antigravity, Claude Code, Cursor, and OpenAI Codex** using the open `SKILL.md` format.
- **Documentation baseline:** Includes **82 project worksheets** (76 baseline + 6 supplementary) mapped via [`manifest.json`](templates/project-template/manifest.json).
- **Verification honesty:** Requires distinct `PASS`, `FAIL`, `BLOCKED`, `NOT RUN`, and `N/A` reporting.
- **Versioning:** Independent semantic versioning per skill tracked in [`CHANGELOG.md`](CHANGELOG.md).

</details>

---

## How It Works

<p align="center">
  <img src="assets/how-it-works.svg" alt="How Agent Skills works in 4 steps: 1) Select and install only the skill folders you need, 2) The AI agent loads SKILL.md metadata and relevant reference guides, 3) Approval gates pause for missing decisions and explicit owner sign-off, 4) Scoped delivery executes and reports verified PASS, FAIL, BLOCKED, or NOT RUN evidence" width="100%" />
</p>

<p align="center">
  <img src="assets/inventory-grid.svg" alt="Verified repository inventory: 39 active skill packages, 680 reference guides, 76 core baseline project docs, 6 supplementary worksheets, and 1 inactive skill authoring scaffold" width="100%" />
</p>

<details>
<summary><strong>Read step-by-step execution details</strong></summary>

1. **Select & install only what you need:** Copy complete `<skill-name>/` folders (with `references/`) into your project's skill directory. Never dump the entire library into active discovery.
2. **Agent loads structured rules:** Reads YAML frontmatter (`name`, `description`, `metadata`), scope guardrails, and only the relevant Markdown guides inside `references/`.
3. **Human approval gates pause edits:** Inspects existing docs, asks only missing decisions, drafts the baseline plan, and **stops for explicit owner sign-off** before writing code or running Git writes.
4. **Evidence-based delivery:** Verifies work against acceptance criteria and reports honest status (`PASS`, `FAIL`, `BLOCKED`, `NOT RUN`, `N/A`) with zero fabricated checks.

</details>

---

## Quick Start

<p align="center">
  <img src="assets/quickstart-panel.svg" alt="Quick start compatibility panel showing project-level and user-wide skill directories for Google Antigravity, Claude Code, Cursor, and OpenAI Codex alongside an example target-project folder layout" width="100%" />
</p>

**1. Install via CLI (recommended once published) or clone the repository:**

```bash
# 1-command CLI installer (preview first with --dry-run)
npx @harshmakwana17/agent-skills add project-orchestrator vibe-coding --tool antigravity

# Or clone directly
git clone https://github.com/harshmakwana17/agent-skills.git
```

**2. Copy only the skill folders you need**, then verify activation read-only:

```text
Read the installed skill, summarize its workflow and approval gates without editing files, and report missing tools.
```

> Confirm paths against your installed tool version before relying on them - see [Installation](docs/INSTALLATION.md), [Compatibility](docs/COMPATIBILITY.md), and [Usage](docs/USAGE.md). On Windows, the Antigravity user-wide guide uses `%USERPROFILE%\.gemini\config\skills`. Keep `templates/` separate from active skill discovery directories.

<p align="center">
  Official docs:
  <a href="https://antigravity.google/docs/skills">Antigravity</a> ·
  <a href="https://code.claude.com/docs/en/skills">Claude Code</a> ·
  <a href="https://cursor.com/docs/skills">Cursor</a> ·
  <a href="https://developers.openai.com/codex/skills">OpenAI Codex</a> ·
  <a href="https://agentskills.io/specification">Agent Skills Spec</a>
</p>

---

## Skill Catalog

<p align="center">
  <img src="assets/categories-overview.svg" alt="39 Agent Skills organized across 5 engineering domains: AI & Orchestration (7 skills), Product & Engineering (10 skills), Design & Creative (8 skills), Quality, Security & Release Engineering (9 skills), and Search, Content & Agency Delivery (5 skills)" width="100%" />
</p>

Click any animated card below to open its canonical `SKILL.md`, expand any domain's **[ INSPECT &amp; INSTALL ]** drawer for one-line CLI setup and reference links, or launch the full IDE explorer:

<p align="center">
  <a href="https://harshmakwana17.github.io/agent-skills/"><img src="assets/editor-frame-top.svg" alt="Skill Explorer - 39 Skills · 5 Domains. Browse cards below or open Live Studio." width="100%" /></a>
</p>

### [ 01 ] AI &amp; Project Orchestration · `7 skills` · `40 refs`

<p align="center">
  <img src="assets/domain-ai.svg" alt="Domain 01: AI &amp; Project Orchestration - 7 skills and 40 reference guides" width="100%" />
</p>

<p align="center">
  <a href="skills/project-orchestrator/SKILL.md"><img src="assets/cards/project-orchestrator.svg" alt="Project Orchestrator (v1.1.0 · 8 refs) - Discovery, documentation baseline, approval gates and specialist routing." width="372" /></a>
  <a href="skills/vibe-coding/SKILL.md"><img src="assets/cards/vibe-coding.svg" alt="Vibe Coding (v1.0.0 · core) - Documentation-first software development, Git safety and verified delivery." width="372" /></a>
  <a href="skills/skill-creator/SKILL.md"><img src="assets/cards/skill-creator.svg" alt="Skill Creator (v1.0.0 · 6 refs) - Create, maintain, package and evaluate reusable agent skills." width="372" /></a>
  <a href="skills/prompt-engineering/SKILL.md"><img src="assets/cards/prompt-engineering.svg" alt="Prompt Engineering (v1.0.0 · 5 refs) - Design, optimize and evaluate reliable reusable prompts." width="372" /></a>
  <a href="skills/context-engineering/SKILL.md"><img src="assets/cards/context-engineering.svg" alt="Context Engineering (v1.0.0 · 7 refs) - Manage project memory, retrieval, context and handoffs." width="372" /></a>
  <a href="skills/agent-engineering/SKILL.md"><img src="assets/cards/agent-engineering.svg" alt="Agent Engineering (v1.0.0 · 8 refs) - Design bounded agents, tool contracts and multi-agent workflows." width="372" /></a>
  <a href="skills/ai-research/SKILL.md"><img src="assets/cards/ai-research.svg" alt="AI Research (v1.0.0 · 6 refs) - Evidence-led research, comparisons and source verification." width="372" /></a>
</p>

<details>
<summary><strong>[ INSPECT &amp; INSTALL ]</strong> Domain 01 CLI commands, full specs &amp; reference links (7 skills)</summary>

- **Project Orchestrator** (`v1.1.0 · 8 refs`) - Orchestrate documentation-driven software projects from idea discovery and iterative requirements through the mandatory 76-entry documentation baseline, explicit approval, skill routing, implementation, change requests, verification, handoff and release. Use for starting, managing, resuming or materially changing a project. Do not use for unrelated standalone writing or skill-library maintenance.
  - Install: `cp -r agent-skills/skills/project-orchestrator my-project/.agents/skills/`
  - Links: [`SKILL.md`](skills/project-orchestrator/SKILL.md) · [Evaluation](skills/project-orchestrator/references/evaluation.md) · [Sources](skills/project-orchestrator/references/sources.md) · [Templates](skills/project-orchestrator/references/templates.md) · [Open in Studio ↗](https://harshmakwana17.github.io/agent-skills/#skill/project-orchestrator)

- **Vibe Coding** (`v1.0.0 · core`) - Use for AI-assisted software development, including new projects, feature implementation, bug fixes, refactoring, code review, testing, security audits, and release preparation. Follow a plan-first, scope-controlled, evidence-driven workflow that preserves existing functionality, uses safe Git checkpoints, maintains project context, and verifies changes before declaring completion.
  - Install: `cp -r agent-skills/skills/vibe-coding my-project/.agents/skills/`
  - Links: [`SKILL.md`](skills/vibe-coding/SKILL.md) · [Open in Studio ↗](https://harshmakwana17.github.io/agent-skills/#skill/vibe-coding)

- **Skill Creator** (`v1.0.0 · 6 refs`) - Create, review, improve, package and validate reusable Agent Skills with portable SKILL.md instructions, references, templates and behavioral tests. Use when authoring or updating a skill library, designing activation descriptions or testing agent skill quality. Not for executing the underlying task or rewriting approved skills without permission.
  - Install: `cp -r agent-skills/skills/skill-creator my-project/.agents/skills/`
  - Links: [`SKILL.md`](skills/skill-creator/SKILL.md) · [Evaluation](skills/skill-creator/references/evaluation.md) · [Sources](skills/skill-creator/references/sources.md) · [Templates](skills/skill-creator/references/templates.md) · [Open in Studio ↗](https://harshmakwana17.github.io/agent-skills/#skill/skill-creator)

- **Prompt Engineering** (`v1.0.0 · 5 refs`) - Design, rewrite, optimize, audit, test, and version prompts for AI assistants, coding agents, APIs, RAG, structured outputs, and tool-using workflows. Use when asked for a prompt, system instructions, reusable templates, prompt reliability, injection defense, evaluation, or model configuration; preserve intent, scope, and authorization.
  - Install: `cp -r agent-skills/skills/prompt-engineering my-project/.agents/skills/`
  - Links: [`SKILL.md`](skills/prompt-engineering/SKILL.md) · [Evaluation](skills/prompt-engineering/references/evaluation-and-security.md) · [Sources](skills/prompt-engineering/references/sources.md) · [Templates](skills/prompt-engineering/references/templates.md) · [Open in Studio ↗](https://harshmakwana17.github.io/agent-skills/#skill/prompt-engineering)

- **Context Engineering** (`v1.0.0 · 7 refs`) - Assemble, select, maintain, retrieve, compress, isolate, and verify context for AI assistants and coding agents. Use for repository onboarding, project memory, long sessions, handoffs, context audits, RAG, tool context, conflicting documentation, or context-window optimization. Preserve approved requirements and access boundaries; never invent memory or authorization.
  - Install: `cp -r agent-skills/skills/context-engineering my-project/.agents/skills/`
  - Links: [`SKILL.md`](skills/context-engineering/SKILL.md) · [Evaluation](skills/context-engineering/references/evaluation-and-security.md) · [Sources](skills/context-engineering/references/sources.md) · [Templates](skills/context-engineering/references/templates.md) · [Open in Studio ↗](https://harshmakwana17.github.io/agent-skills/#skill/context-engineering)

- **Agent Engineering** (`v1.0.0 · 8 refs`) - Design, orchestrate, audit, debug, and evaluate AI agents, tool calling, MCP integrations, subagents, multi-agent workflows, and bounded automation. Use for agent architecture, execution controls, handoffs, permissions, or reliability. Do not use for ordinary prompt drafting, context-only tasks, or routine coding without agent orchestration.
  - Install: `cp -r agent-skills/skills/agent-engineering my-project/.agents/skills/`
  - Links: [`SKILL.md`](skills/agent-engineering/SKILL.md) · [Evaluation](skills/agent-engineering/references/evaluation-and-operations.md) · [Sources](skills/agent-engineering/references/sources.md) · [Templates](skills/agent-engineering/references/templates.md) · [Open in Studio ↗](https://harshmakwana17.github.io/agent-skills/#skill/agent-engineering)

- **AI Research** (`v1.0.0 · 6 refs`) - Plan, conduct, verify, compare and synthesize evidence using authorized documents, web search and technical sources. Use for technical research, market analysis, literature reviews, fact-checking, source audits and evidence-based recommendations. Not for ordinary code implementation or unsupported live monitoring.
  - Install: `cp -r agent-skills/skills/ai-research my-project/.agents/skills/`
  - Links: [`SKILL.md`](skills/ai-research/SKILL.md) · [Evaluation](skills/ai-research/references/evaluation.md) · [Sources](skills/ai-research/references/sources.md) · [Templates](skills/ai-research/references/templates.md) · [Open in Studio ↗](https://harshmakwana17.github.io/agent-skills/#skill/ai-research)

</details>

---

### [ 02 ] Product, Architecture &amp; Engineering · `10 skills` · `194 refs`

<p align="center">
  <img src="assets/domain-engineering.svg" alt="Domain 02: Product, Architecture &amp; Engineering - 10 skills and 194 reference guides" width="100%" />
</p>

<p align="center">
  <a href="skills/product-management/SKILL.md"><img src="assets/cards/product-management.svg" alt="Product Management (v1.0.0 · 31 refs) - Product discovery, PRDs, MVPs, roadmaps and success metrics." width="372" /></a>
  <a href="skills/system-design/SKILL.md"><img src="assets/cards/system-design.svg" alt="System Design (v1.0.0 · 8 refs) - Architecture, capacity, reliability and system trade-offs." width="372" /></a>
  <a href="skills/saas-development/SKILL.md"><img src="assets/cards/saas-development.svg" alt="SaaS Development (v1.0.0 · 59 refs) - Tenancy, billing, entitlements, AI features and release readiness." width="372" /></a>
  <a href="skills/full-stack-development/SKILL.md"><img src="assets/cards/full-stack-development.svg" alt="Full Stack Development (v1.0.0 · 13 refs) - End-to-end implementation across frontend, backend, APIs and data." width="372" /></a>
  <a href="skills/frontend-development/SKILL.md"><img src="assets/cards/frontend-development.svg" alt="Frontend Development (v1.0.0 · 11 refs) - Original responsive interfaces, components, state and API integration." width="372" /></a>
  <a href="skills/backend-development/SKILL.md"><img src="assets/cards/backend-development.svg" alt="Backend Development (v1.0.0 · 13 refs) - Server-side business logic, services, jobs and persistence." width="372" /></a>
  <a href="skills/api-development/SKILL.md"><img src="assets/cards/api-development.svg" alt="API Development (v1.0.0 · 13 refs) - API contracts, validation, authorization, webhooks and tests." width="372" /></a>
  <a href="skills/database-engineering/SKILL.md"><img src="assets/cards/database-engineering.svg" alt="Database Engineering (v1.0.0 · 13 refs) - Schemas, indexes, migrations, data isolation and recovery." width="372" /></a>
  <a href="skills/authentication-authorization/SKILL.md"><img src="assets/cards/authentication-authorization.svg" alt="Authentication &amp; Authorization (v1.0.0 · 16 refs) - Identity, sessions, permissions, MFA and tenant isolation." width="372" /></a>
  <a href="skills/third-party-integration/SKILL.md"><img src="assets/cards/third-party-integration.svg" alt="Third-Party Integration (v1.0.0 · 17 refs) - Payment, email, AI, analytics and external provider integrations." width="372" /></a>
</p>

<details>
<summary><strong>[ INSPECT &amp; INSTALL ]</strong> Domain 02 CLI commands, full specs &amp; reference links (10 skills)</summary>

- **Product Management** (`v1.0.0 · 31 refs`) - Discover and validate product ideas, define strategy, PRDs, MVP scope, requirements, prioritization, roadmaps, pricing, SaaS and AI product rules, analytics, experiments, feedback and launch readiness. Use for product planning and evidence-based decisions; default to read-only research and drafting, protect existing features, and require explicit scope and implementation approval before changes.
  - Install: `cp -r agent-skills/skills/product-management my-project/.agents/skills/`
  - Links: [`SKILL.md`](skills/product-management/SKILL.md) · [Evaluation](skills/product-management/references/evaluation.md) · [Sources](skills/product-management/references/sources.md) · [Templates](skills/product-management/references/templates.md) · [Open in Studio ↗](https://harshmakwana17.github.io/agent-skills/#skill/product-management)

- **System Design** (`v1.0.0 · 8 refs`) - Design, compare, review and evolve software architectures for web apps, SaaS, APIs, databases and distributed systems. Use for functional and nonfunctional requirements, capacity estimates, architecture diagrams, data models, API boundaries, reliability, scalability and design trade-offs. Not for direct implementation or unapproved infrastructure changes.
  - Install: `cp -r agent-skills/skills/system-design my-project/.agents/skills/`
  - Links: [`SKILL.md`](skills/system-design/SKILL.md) · [Evaluation](skills/system-design/references/evaluation.md) · [Sources](skills/system-design/references/sources.md) · [Templates](skills/system-design/references/templates.md) · [Open in Studio ↗](https://harshmakwana17.github.io/agent-skills/#skill/system-design)

- **SaaS Development** (`v1.0.0 · 59 refs`) - Plan, architect, implement and verify SaaS applications using documentation-first, scope-controlled workflows. Use for SaaS product discovery, full-stack development, tenant isolation, identity, billing, subscriptions, entitlements, AI features, API integrations, SEO, security, testing, release readiness and maintenance. Preserve existing approved behavior, enforce server-side trust boundaries and obtain explicit authorization for material changes, financial operations, Git and releases.
  - Install: `cp -r agent-skills/skills/saas-development my-project/.agents/skills/`
  - Links: [`SKILL.md`](skills/saas-development/SKILL.md) · [Evaluation](skills/saas-development/references/evaluation.md) · [Sources](skills/saas-development/references/sources.md) · [Templates](skills/saas-development/references/templates.md) · [Open in Studio ↗](https://harshmakwana17.github.io/agent-skills/#skill/saas-development)

- **Full Stack Development** (`v1.0.0 · 13 refs`) - Lead end-to-end web application and SaaS feature delivery across frontend, backend, API, database, authentication, integrations and deployment readiness. Use for cross-layer architecture, vertical slices, full-stack implementation, integration debugging, contract alignment, secure data flows and end-to-end verification. Requires documentation-first approval and user-approved stack; delegates specialist concerns to relevant installed skills without duplicating their rules.
  - Install: `cp -r agent-skills/skills/full-stack-development my-project/.agents/skills/`
  - Links: [`SKILL.md`](skills/full-stack-development/SKILL.md) · [Evaluation](skills/full-stack-development/references/evaluation.md) · [Sources](skills/full-stack-development/references/sources.md) · [Templates](skills/full-stack-development/references/templates.md) · [Open in Studio ↗](https://harshmakwana17.github.io/agent-skills/#skill/full-stack-development)

- **Frontend Development** (`v1.0.0 · 11 refs`) - Implement approved original, responsive, accessible web interfaces as a senior frontend engineer. Use for frontend architecture, design-to-code, components, CSS and JavaScript or TypeScript stack discovery, forms, state, routing, API integration, smooth FAQ, navigation and sidebar transitions, debugging, testing and frontend handoff. Requires documentation-first approvals; never select an unapproved stack or create generic AI-looking UI.
  - Install: `cp -r agent-skills/skills/frontend-development my-project/.agents/skills/`
  - Links: [`SKILL.md`](skills/frontend-development/SKILL.md) · [Evaluation](skills/frontend-development/references/evaluation.md) · [Sources](skills/frontend-development/references/sources.md) · [Templates](skills/frontend-development/references/templates.md) · [Open in Studio ↗](https://harshmakwana17.github.io/agent-skills/#skill/frontend-development)

- **Backend Development** (`v1.0.0 · 13 refs`) - Design, implement, integrate, secure, debug and verify approved server-side features as a senior backend engineer. Use for backend stack discovery, business logic, modular services, database transactions, APIs, middleware, background jobs, realtime, storage, SaaS billing, reliability and backend testing. Requires documentation-first approval and server-side authorization; never choose an unapproved stack or modify live data without authorization.
  - Install: `cp -r agent-skills/skills/backend-development my-project/.agents/skills/`
  - Links: [`SKILL.md`](skills/backend-development/SKILL.md) · [Evaluation](skills/backend-development/references/evaluation.md) · [Sources](skills/backend-development/references/sources.md) · [Templates](skills/backend-development/references/templates.md) · [Open in Studio ↗](https://harshmakwana17.github.io/agent-skills/#skill/backend-development)

- **API Development** (`v1.0.0 · 13 refs`) - Design, implement, integrate, secure, debug and verify approved APIs and service contracts, including REST, OpenAPI, GraphQL, RPC, WebSocket, SSE, webhooks, pagination, validation, authorization, versioning and reliability. Use for frontend-backend contracts, public or internal APIs, provider integrations and API compatibility testing. Requires proactive requirements discovery, documentation-first approval and least-privilege execution.
  - Install: `cp -r agent-skills/skills/api-development my-project/.agents/skills/`
  - Links: [`SKILL.md`](skills/api-development/SKILL.md) · [Evaluation](skills/api-development/references/evaluation.md) · [Sources](skills/api-development/references/sources.md) · [Templates](skills/api-development/references/templates.md) · [Open in Studio ↗](https://harshmakwana17.github.io/agent-skills/#skill/api-development)

- **Database Engineering** (`v1.0.0 · 13 refs`) - Design, implement, review and optimize approved database schemas, relational and document models, indexes, transactions, migrations, data access policies, tenancy, backup and recovery. Use for PostgreSQL, MySQL, SQLite, MongoDB, Supabase, Firebase and other approved data engines, ORM integration, query debugging and data integrity verification. Requires proactive requirements discovery, documentation-first approval, least privilege and environment-safe execution.
  - Install: `cp -r agent-skills/skills/database-engineering my-project/.agents/skills/`
  - Links: [`SKILL.md`](skills/database-engineering/SKILL.md) · [Evaluation](skills/database-engineering/references/evaluation.md) · [Sources](skills/database-engineering/references/sources.md) · [Templates](skills/database-engineering/references/templates.md) · [Open in Studio ↗](https://harshmakwana17.github.io/agent-skills/#skill/database-engineering)

- **Authentication &amp; Authorization** (`v1.0.0 · 16 refs`) - Design, implement, integrate, audit and test approved identity and access systems for websites, APIs, dashboards and SaaS products. Use for registration, login, recovery, OAuth/OIDC, passkeys, MFA, sessions, RBAC, resource permissions, tenant isolation, account administration and subscription entitlements. Preserve existing providers and require documented user decisions, server-side authorization and real security verification before claiming completion.
  - Install: `cp -r agent-skills/skills/authentication-authorization my-project/.agents/skills/`
  - Links: [`SKILL.md`](skills/authentication-authorization/SKILL.md) · [Evaluation](skills/authentication-authorization/references/evaluation.md) · [Sources](skills/authentication-authorization/references/sources.md) · [Templates](skills/authentication-authorization/references/templates.md) · [Open in Studio ↗](https://harshmakwana17.github.io/agent-skills/#skill/authentication-authorization)

- **Third-Party Integration** (`v1.0.0 · 17 refs`) - Design, implement, secure, debug and verify approved external service integrations for websites, SaaS and applications, including payments, AI APIs, email, messaging, storage, analytics, CRM, automation, search, CMS, realtime and webhooks. Use for provider selection, adapter architecture, credential handling, cost controls, reliability, migration and sandbox verification. Requires documentation-first approval, explicit external-action authorization and evidence-backed testing.
  - Install: `cp -r agent-skills/skills/third-party-integration my-project/.agents/skills/`
  - Links: [`SKILL.md`](skills/third-party-integration/SKILL.md) · [Evaluation](skills/third-party-integration/references/evaluation.md) · [Sources](skills/third-party-integration/references/sources.md) · [Templates](skills/third-party-integration/references/templates.md) · [Open in Studio ↗](https://harshmakwana17.github.io/agent-skills/#skill/third-party-integration)

</details>

---

### [ 03 ] Design, Frontend Systems &amp; Creative Dev · `8 skills` · `77 refs`

<p align="center">
  <img src="assets/domain-design.svg" alt="Domain 03: Design, Frontend Systems &amp; Creative Dev - 8 skills and 77 reference guides" width="100%" />
</p>

<p align="center">
  <a href="skills/ui-ux-design/SKILL.md"><img src="assets/cards/ui-ux-design.svg" alt="UI/UX Design (v1.0.0 · 8 refs) - User journeys, wireframes, interface design and usability." width="372" /></a>
  <a href="skills/brand-identity/SKILL.md"><img src="assets/cards/brand-identity.svg" alt="Brand Identity (v1.0.0 · 8 refs) - Positioning, logos, visual identity and brand guidelines." width="372" /></a>
  <a href="skills/design-system/SKILL.md"><img src="assets/cards/design-system.svg" alt="Design System (v1.0.0 · 9 refs) - Tokens, themes, reusable components and design-to-code parity." width="372" /></a>
  <a href="skills/responsive-design/SKILL.md"><img src="assets/cards/responsive-design.svg" alt="Responsive Design (v1.0.0 · 9 refs) - Fluid layouts, adaptive behavior, device and input testing." width="372" /></a>
  <a href="skills/client-first-development/SKILL.md"><img src="assets/cards/client-first-development.svg" alt="Client-First Development (v1.0.0 · 11 refs) - Approved naming methodology, Style Guide- first and reusable CSS." width="372" /></a>
  <a href="skills/webflow-development/SKILL.md"><img src="assets/cards/webflow-development.svg" alt="Webflow Development (v1.2.0 · 11 refs) - Style Guide setup, HTML/CSS/JS conversion, slots, Swiper &amp; Splide." width="372" /></a>
  <a href="skills/gsap-motion-animation/SKILL.md"><img src="assets/cards/gsap-motion-animation.svg" alt="GSAP &amp; Motion Animation (v1.0.0 · 10 refs) - Motion choreography, GSAP, SplitText, ScrollTrigger and a11y." width="372" /></a>
  <a href="skills/threejs-3d-development/SKILL.md"><img src="assets/cards/threejs-3d-development.svg" alt="Three.js &amp; 3D Development (v1.0.0 · 11 refs) - Interactive 3D scenes, geometry, shaders and optimized rendering." width="372" /></a>
</p>

<details>
<summary><strong>[ INSPECT &amp; INSTALL ]</strong> Domain 03 CLI commands, full specs &amp; reference links (8 skills)</summary>

- **UI/UX Design** (`v1.0.0 · 8 refs`) - Design and review user-centered interfaces for websites, Webflow sites, SaaS, dashboards, ecommerce and apps. Use for UX discovery, information architecture, user journeys, wireframes, visual direction, responsive layouts, interaction states, accessible design, usability testing and developer handoff. Follow project-orchestrator documentation and approval gates; do not implement application code in planning or invent brand or user requirements.
  - Install: `cp -r agent-skills/skills/ui-ux-design my-project/.agents/skills/`
  - Links: [`SKILL.md`](skills/ui-ux-design/SKILL.md) · [Evaluation](skills/ui-ux-design/references/evaluation.md) · [Sources](skills/ui-ux-design/references/sources.md) · [Templates](skills/ui-ux-design/references/templates.md) · [Open in Studio ↗](https://harshmakwana17.github.io/agent-skills/#skill/ui-ux-design)

- **Brand Identity** (`v1.0.0 · 8 refs`) - Discover, design, audit and govern original brand identities for businesses, products, agencies and digital experiences. Use for positioning, naming, brand personality, logo concepts, palettes, typography, visual language, brand kits, asset specifications, usage guidelines and rebranding. Ask for missing decisions, preserve approved branding and follow Project Orchestrator documentation and approval gates. Not UI screen design, software architecture or component implementation.
  - Install: `cp -r agent-skills/skills/brand-identity my-project/.agents/skills/`
  - Links: [`SKILL.md`](skills/brand-identity/SKILL.md) · [Evaluation](skills/brand-identity/references/evaluation.md) · [Sources](skills/brand-identity/references/sources.md) · [Templates](skills/brand-identity/references/templates.md) · [Open in Studio ↗](https://harshmakwana17.github.io/agent-skills/#skill/brand-identity)

- **Design System** (`v1.0.0 · 9 refs`) - Design, audit and evolve reusable UI design systems for websites, Webflow, SaaS and applications. Use for design tokens, color roles, typography, spacing, responsive foundations, component contracts, variants, themes, accessibility, platform mappings and design-to-code consistency. Ask for missing inputs and follow project-orchestrator documentation and approval gates before implementation. Not software system architecture or brand identity creation.
  - Install: `cp -r agent-skills/skills/design-system my-project/.agents/skills/`
  - Links: [`SKILL.md`](skills/design-system/SKILL.md) · [Evaluation](skills/design-system/references/evaluation.md) · [Sources](skills/design-system/references/sources.md) · [Templates](skills/design-system/references/templates.md) · [Open in Studio ↗](https://harshmakwana17.github.io/agent-skills/#skill/design-system)

- **Responsive Design** (`v1.0.0 · 9 refs`) - Plan, specify, audit and implement responsive web layouts across viewport sizes, containers, input modes and browsers. Use for mobile-first or existing desktop-first layouts, fluid typography and spacing, CSS Grid, Flexbox, media and container queries, responsive media, Webflow breakpoints, overflow, touch and device testing. Ask for missing requirements, update canonical project Markdown and respect project-orchestrator approval gates before implementation. Not a substitute for brand, UX, design system or frontend engineering skills.
  - Install: `cp -r agent-skills/skills/responsive-design my-project/.agents/skills/`
  - Links: [`SKILL.md`](skills/responsive-design/SKILL.md) · [Evaluation](skills/responsive-design/references/evaluation.md) · [Sources](skills/responsive-design/references/sources.md) · [Templates](skills/responsive-design/references/templates.md) · [Open in Studio ↗](https://harshmakwana17.github.io/agent-skills/#skill/responsive-design)

- **Client-First Development** (`v1.0.0 · 11 refs`) - Apply a user-approved Client-First-inspired naming methodology to React, Next.js and other web frontends with Tailwind CSS, plain CSS, SCSS or CSS Modules. Use for naming discovery, semantic class architecture, project-specific Style Guide first, reusable components, variants, token mapping, audits and approved migrations. Ask CSS technology and naming separately; do not impose Client-First when another methodology is selected. No Webflow MCP required. Respect documentation and Style Guide approval gates.
  - Install: `cp -r agent-skills/skills/client-first-development my-project/.agents/skills/`
  - Links: [`SKILL.md`](skills/client-first-development/SKILL.md) · [Evaluation](skills/client-first-development/references/evaluation.md) · [Sources](skills/client-first-development/references/sources.md) · [Templates](skills/client-first-development/references/templates.md) · [Open in Studio ↗](https://harshmakwana17.github.io/agent-skills/#skill/client-first-development)

- **Webflow Development** (`v1.2.0 · 11 refs`) - Build, convert, audit or repair editable Webflow Designer sites using Finsweet Client-First. Use for pixel-matched HTML/CSS/JS to Webflow migration, native elements, mandatory Style Guide setup, heading and button classes, responsive rem and clamp(), Webflow components, props, hierarchical slots, CMS, native Sliders, Swiper and Splide carousels on native Div Blocks and Interactions with GSAP. Includes Hinglish requests such as “Webflow me same banao” and “hierarchical component se banao”. For standalone React or CSS naming without Webflow use the relevant frontend skill.
  - Install: `cp -r agent-skills/skills/webflow-development my-project/.agents/skills/`
  - Links: [`SKILL.md`](skills/webflow-development/SKILL.md) · [Evaluation](skills/webflow-development/references/evaluation.md) · [Sources](skills/webflow-development/references/sources.md) · [Templates](skills/webflow-development/references/templates.md) · [Open in Studio ↗](https://harshmakwana17.github.io/agent-skills/#skill/webflow-development)

- **GSAP &amp; Motion Animation** (`v1.0.0 · 10 refs`) - Act as a senior frontend animator and motion engineer for premium web experiences. Use for GSAP, SplitText masked line and word reveals, smooth heading staggers, timelines, ScrollTrigger, Lenis, Motion for React, image reveals, hover interactions, SVG motion, page transitions and animation debugging. Discover missing motion requirements, maintain canonical Markdown specifications, respect project-orchestrator approval gates, implement scoped responsive animations and verify accessibility, cleanup and real performance. Not a substitute for full frontend, brand or 3D engineering.
  - Install: `cp -r agent-skills/skills/gsap-motion-animation my-project/.agents/skills/`
  - Links: [`SKILL.md`](skills/gsap-motion-animation/SKILL.md) · [Evaluation](skills/gsap-motion-animation/references/evaluation.md) · [Sources](skills/gsap-motion-animation/references/sources.md) · [Templates](skills/gsap-motion-animation/references/templates.md) · [Open in Studio ↗](https://harshmakwana17.github.io/agent-skills/#skill/gsap-motion-animation)

- **Three.js &amp; 3D Development** (`v1.0.0 · 11 refs`) - Act as a senior 3D creative developer, real-time 3D artist and motion engineer for premium interactive web experiences. Use for Three.js, React Three Fiber, Drei, procedural geometry, SVG logo extrusion, Blender/glTF model pipelines, PBR materials, lighting, GLSL/TSL shaders, particles, camera choreography, GSAP scroll-driven scenes, responsive WebGL/WebGPU and GPU performance debugging. Discover missing requirements, maintain canonical project documentation, respect project-orchestrator approval gates and deliver accessible, optimized 3D experiences with verified evidence. Not a general frontend, branding or offline VFX replacement.
  - Install: `cp -r agent-skills/skills/threejs-3d-development my-project/.agents/skills/`
  - Links: [`SKILL.md`](skills/threejs-3d-development/SKILL.md) · [Evaluation](skills/threejs-3d-development/references/evaluation.md) · [Sources](skills/threejs-3d-development/references/sources.md) · [Templates](skills/threejs-3d-development/references/templates.md) · [Open in Studio ↗](https://harshmakwana17.github.io/agent-skills/#skill/threejs-3d-development)

</details>

---

### [ 04 ] Quality, Security &amp; Release Engineering · `9 skills` · `195 refs`

<p align="center">
  <img src="assets/domain-quality.svg" alt="Domain 04: Quality, Security &amp; Release Engineering - 9 skills and 195 reference guides" width="100%" />
</p>

<p align="center">
  <a href="skills/code-review/SKILL.md"><img src="assets/cards/code-review.svg" alt="Code Review (v1.0.0 · 18 refs) - Evidence-based review of code, diffs, architecture and risk." width="372" /></a>
  <a href="skills/debugging/SKILL.md"><img src="assets/cards/debugging.svg" alt="Debugging (v1.0.0 · 18 refs) - Reproduce defects, isolate root causes and verify scoped fixes." width="372" /></a>
  <a href="skills/refactoring/SKILL.md"><img src="assets/cards/refactoring.svg" alt="Refactoring (v1.0.0 · 19 refs) - Improve code structure while preserving observable behavior." width="372" /></a>
  <a href="skills/software-testing/SKILL.md"><img src="assets/cards/software-testing.svg" alt="Software Testing (v1.0.0 · 22 refs) - Unit, integration, E2E, regression and acceptance testing." width="372" /></a>
  <a href="skills/security-audit/SKILL.md"><img src="assets/cards/security-audit.svg" alt="Security Audit (v1.0.0 · 25 refs) - Authorized defensive audits, threat models and verification." width="372" /></a>
  <a href="skills/accessibility-audit/SKILL.md"><img src="assets/cards/accessibility-audit.svg" alt="Accessibility Audit (v1.0.0 · 25 refs) - WCAG-oriented audits, keyboard, screen readers and inclusive UI." width="372" /></a>
  <a href="skills/performance-optimization/SKILL.md"><img src="assets/cards/performance-optimization.svg" alt="Performance Optimization (v1.0.0 · 24 refs) - Core Web Vitals, profiling, bundle, API and database speed." width="372" /></a>
  <a href="skills/git-github/SKILL.md"><img src="assets/cards/git-github.svg" alt="Git &amp; GitHub (v1.0.0 · 13 refs) - Version control, reviews, recovery, branches and safe releases." width="372" /></a>
  <a href="skills/deployment-devops/SKILL.md"><img src="assets/cards/deployment-devops.svg" alt="Deployment &amp; DevOps (v1.0.0 · 31 refs) - CI/CD, staging, infrastructure, observability and rollbacks." width="372" /></a>
</p>

<details>
<summary><strong>[ INSPECT &amp; INSTALL ]</strong> Domain 04 CLI commands, full specs &amp; reference links (9 skills)</summary>

- **Code Review** (`v1.0.0 · 18 refs`) - Review application code, Git diffs, pull requests, files and architecture as a senior code reviewer. Identify evidence-backed correctness, security, maintainability, performance, accessibility, testing, documentation and regression risks across frontend, backend, APIs, databases and animations. Use for read-only reviews, prioritized findings, approved remediation planning and verification; never modify code or publish review actions without authorization.
  - Install: `cp -r agent-skills/skills/code-review my-project/.agents/skills/`
  - Links: [`SKILL.md`](skills/code-review/SKILL.md) · [Evaluation](skills/code-review/references/evaluation.md) · [Sources](skills/code-review/references/sources.md) · [Templates](skills/code-review/references/templates.md) · [Open in Studio ↗](https://harshmakwana17.github.io/agent-skills/#skill/code-review)

- **Debugging** (`v1.0.0 · 18 refs`) - Diagnose, reproduce, isolate and resolve software bugs using evidence-driven root cause analysis. Use for frontend, React, Next.js, CSS, GSAP, Three.js, backend, API, database, authentication, payments, integrations, build, deployment and regression debugging. Preserve existing behavior and user work, bound investigation attempts, require scoped approval before fixes, and verify real outcomes without inventing evidence or bypassing security.
  - Install: `cp -r agent-skills/skills/debugging my-project/.agents/skills/`
  - Links: [`SKILL.md`](skills/debugging/SKILL.md) · [Evaluation](skills/debugging/references/evaluation.md) · [Sources](skills/debugging/references/sources.md) · [Templates](skills/debugging/references/templates.md) · [Open in Studio ↗](https://harshmakwana17.github.io/agent-skills/#skill/debugging)

- **Refactoring** (`v1.0.0 · 19 refs`) - Refactor approved software code and architecture without changing observable behavior. Use for clean code, duplicate components, React, Next.js, CSS, Tailwind, Client-First, design tokens, JavaScript, TypeScript, GSAP, Three.js, backend services, APIs, data access, dependencies and module organization. Establish baseline evidence, require scoped approval, preserve UI, motion, security and contracts, apply incremental changes and verify regressions before claiming completion.
  - Install: `cp -r agent-skills/skills/refactoring my-project/.agents/skills/`
  - Links: [`SKILL.md`](skills/refactoring/SKILL.md) · [Evaluation](skills/refactoring/references/evaluation.md) · [Sources](skills/refactoring/references/sources.md) · [Templates](skills/refactoring/references/templates.md) · [Open in Studio ↗](https://harshmakwana17.github.io/agent-skills/#skill/refactoring)

- **Software Testing** (`v1.0.0 · 22 refs`) - Plan, implement and execute evidence-based software QA for websites, applications and SaaS. Use for unit, integration, component, API, database, browser, E2E, visual, responsive, motion, accessibility, performance, regression and acceptance testing. Select project-compatible tools, isolate test data, protect existing behavior, report actual results and obtain approval before changing application code, adding dependencies or running risky tests.
  - Install: `cp -r agent-skills/skills/software-testing my-project/.agents/skills/`
  - Links: [`SKILL.md`](skills/software-testing/SKILL.md) · [Evaluation](skills/software-testing/references/evaluation.md) · [Sources](skills/software-testing/references/sources.md) · [Templates](skills/software-testing/references/templates.md) · [Open in Studio ↗](https://harshmakwana17.github.io/agent-skills/#skill/software-testing)

- **Security Audit** (`v1.0.0 · 25 refs`) - Perform authorized defensive security audits of websites, APIs, SaaS, cloud deployments and AI agents. Review threat models, application controls, authentication, authorization, tenant isolation, payments, secrets, dependencies, privacy and infrastructure. Produce evidence-based prioritized findings, plan approved remediation and verify security regressions without exposing secrets, modifying code by default or testing unauthorized systems.
  - Install: `cp -r agent-skills/skills/security-audit my-project/.agents/skills/`
  - Links: [`SKILL.md`](skills/security-audit/SKILL.md) · [Evaluation](skills/security-audit/references/evaluation.md) · [Sources](skills/security-audit/references/sources.md) · [Templates](skills/security-audit/references/templates.md) · [Open in Studio ↗](https://harshmakwana17.github.io/agent-skills/#skill/security-audit)

- **Accessibility Audit** (`v1.0.0 · 25 refs`) - Audit and improve accessibility of websites, SaaS applications and interactive experiences using WCAG 2.2, semantic HTML, keyboard and screen reader testing, contrast, focus, forms, responsive reflow, ARIA, GSAP, Lenis and Three.js accessibility. Produce evidence-based findings, obtain approval for design-compatible remediation and verify accessibility and functionality without claiming untested conformance.
  - Install: `cp -r agent-skills/skills/accessibility-audit my-project/.agents/skills/`
  - Links: [`SKILL.md`](skills/accessibility-audit/SKILL.md) · [Evaluation](skills/accessibility-audit/references/evaluation.md) · [Sources](skills/accessibility-audit/references/sources.md) · [Templates](skills/accessibility-audit/references/templates.md) · [Open in Studio ↗](https://harshmakwana17.github.io/agent-skills/#skill/accessibility-audit)

- **Performance Optimization** (`v1.0.0 · 24 refs`) - Measure and improve website, SaaS and software performance using reproducible benchmarks, Core Web Vitals, browser and React profiling, asset and bundle analysis, GSAP, Lenis and Three.js optimization, backend, API, database and caching analysis. Produce evidence-based findings, obtain approval for targeted changes and verify performance and functional regressions while preserving approved design, animations, security, SEO and behavior.
  - Install: `cp -r agent-skills/skills/performance-optimization my-project/.agents/skills/`
  - Links: [`SKILL.md`](skills/performance-optimization/SKILL.md) · [Evaluation](skills/performance-optimization/references/evaluation.md) · [Sources](skills/performance-optimization/references/sources.md) · [Templates](skills/performance-optimization/references/templates.md) · [Open in Studio ↗](https://harshmakwana17.github.io/agent-skills/#skill/performance-optimization)

- **Git &amp; GitHub** (`v1.0.0 · 13 refs`) - Manage Git and GitHub safely for documentation-driven software projects. Use for repository discovery, branches and worktrees, commit review, pull requests, merge conflicts, recovery, repository security, hooks, CI/CD planning, versioning and releases. Preserve existing work, inspect actual destination refs and require separate explicit authorization for commit, push, merge, settings changes, destructive operations and deployment. No GitHub MCP required; use available authorized local Git, CLI or connector tools. Do not install automation automatically.
  - Install: `cp -r agent-skills/skills/git-github my-project/.agents/skills/`
  - Links: [`SKILL.md`](skills/git-github/SKILL.md) · [Evaluation](skills/git-github/references/evaluation.md) · [Sources](skills/git-github/references/sources.md) · [Templates](skills/git-github/references/templates.md) · [Open in Studio ↗](https://harshmakwana17.github.io/agent-skills/#skill/git-github)

- **Deployment &amp; DevOps** (`v1.0.0 · 31 refs`) - Plan, audit and safely release applications across hosting, CI/CD, cloud, containers, DNS, environment variables, database migrations, observability and recovery. Use for deployment troubleshooting, preview/staging, Vercel Hybrid React SSG, Webflow publishing, DevSecOps, rollback, infrastructure and reliability. Default to read-only; preserve design, functionality, SEO, data, email and security. Obtain explicit scoped authorization for mutations and verify actual outcomes.
  - Install: `cp -r agent-skills/skills/deployment-devops my-project/.agents/skills/`
  - Links: [`SKILL.md`](skills/deployment-devops/SKILL.md) · [Evaluation](skills/deployment-devops/references/evaluation.md) · [Sources](skills/deployment-devops/references/sources.md) · [Templates](skills/deployment-devops/references/templates.md) · [Open in Studio ↗](https://harshmakwana17.github.io/agent-skills/#skill/deployment-devops)

</details>

---

### [ 05 ] Search, Content &amp; Agency Delivery · `5 skills` · `174 refs`

<p align="center">
  <img src="assets/domain-seo.svg" alt="Domain 05: Search, Content &amp; Agency Delivery - 5 skills and 174 reference guides" width="100%" />
</p>

<p align="center">
  <a href="skills/technical-seo/SKILL.md"><img src="assets/cards/technical-seo.svg" alt="Technical SEO, AEO &amp; GEO (v1.0.0 · 37 refs) - Rendering, crawlability, indexing, structured data and AI visibility." width="372" /></a>
  <a href="skills/content-copywriting/SKILL.md"><img src="assets/cards/content-copywriting.svg" alt="Content &amp; Copywriting (v1.0.0 · 36 refs) - Brand-aligned content, messaging, editorial strategy and UX copy." width="372" /></a>
  <a href="skills/technical-documentation/SKILL.md"><img src="assets/cards/technical-documentation.svg" alt="Technical Documentation (v1.0.0 · 35 refs) - Accurate READMEs, ADRs, API documentation, runbooks and handover." width="372" /></a>
  <a href="skills/project-management/SKILL.md"><img src="assets/cards/project-management.svg" alt="Project Management (v1.0.0 · 32 refs) - Delivery planning, estimates, risks, scope and change control." width="372" /></a>
  <a href="skills/client-communication/SKILL.md"><img src="assets/cards/client-communication.svg" alt="Client Communication (v1.0.0 · 34 refs) - Proposals, discovery, updates, revisions and professional handoffs." width="372" /></a>
</p>

<details>
<summary><strong>[ INSPECT &amp; INSTALL ]</strong> Domain 05 CLI commands, full specs &amp; reference links (5 skills)</summary>

- **Technical SEO, AEO &amp; GEO** (`v1.0.0 · 37 refs`) - Audit, plan and improve technical SEO, AEO, GEO and search experience for websites, Webflow CMS and React/Next.js SaaS. Use Hybrid React SSG plus CSR, strict hyphen-separated meta titles under 60 characters, unique descriptions, large Open Graph cards, H3 FAQ questions, crawl/index controls, schema, redirects, AI crawler policy, content quality and evidence-based search visibility. Preserve approved design, metadata and functionality, obtain approval before changes, and verify outcomes without ranking guarantees.
  - Install: `cp -r agent-skills/skills/technical-seo my-project/.agents/skills/`
  - Links: [`SKILL.md`](skills/technical-seo/SKILL.md) · [Evaluation](skills/technical-seo/references/evaluation.md) · [Sources](skills/technical-seo/references/sources.md) · [Templates](skills/technical-seo/references/templates.md) · [Open in Studio ↗](https://harshmakwana17.github.io/agent-skills/#skill/technical-seo)

- **Content &amp; Copywriting** (`v1.0.0 · 36 refs`) - Audit, plan, write, edit and validate original brand-aligned website, landing page, SaaS, ecommerce, blog, UX, social, email and advertising copy. Use for audience research, messaging, SEO, AEO, GEO, conversion, metadata, editorial calendars, localization, case studies and evidence-based content optimization. Preserve approved content and functionality; never fabricate claims or publish without authorization.
  - Install: `cp -r agent-skills/skills/content-copywriting my-project/.agents/skills/`
  - Links: [`SKILL.md`](skills/content-copywriting/SKILL.md) · [Evaluation](skills/content-copywriting/references/evaluation.md) · [Sources](skills/content-copywriting/references/sources.md) · [Templates](skills/content-copywriting/references/templates.md) · [Open in Studio ↗](https://harshmakwana17.github.io/agent-skills/#skill/content-copywriting)

- **Technical Documentation** (`v1.0.0 · 35 refs`) - Audit, plan, author, review and synchronize accurate technical documentation for software, websites, SaaS, APIs, databases, design systems and AI agents. Use for Markdown docs, README, ADRs, diagrams, API contracts, developer setup, tutorials, runbooks, release notes, documentation readiness and handover. Preserve approved requirements and the existing documentation baseline. Do not use a documentation task to authorize application implementation, publishing or external changes.
  - Install: `cp -r agent-skills/skills/technical-documentation my-project/.agents/skills/`
  - Links: [`SKILL.md`](skills/technical-documentation/SKILL.md) · [Evaluation](skills/technical-documentation/references/evaluation.md) · [Sources](skills/technical-documentation/references/sources.md) · [Templates](skills/technical-documentation/references/templates.md) · [Open in Studio ↗](https://harshmakwana17.github.io/agent-skills/#skill/technical-documentation)

- **Project Management** (`v1.0.0 · 32 refs`) - Plan, estimate, schedule, coordinate, track and close projects using approved scope, work breakdown, Agile, Scrum, Kanban, hybrid delivery, capacity, budgets, risk, change control, acceptance and handover. Use for agency, software, SaaS and AI-assisted delivery. Default to read-only planning; require explicit implementation and external action approval, evidence-based completion and preservation of existing functionality.
  - Install: `cp -r agent-skills/skills/project-management my-project/.agents/skills/`
  - Links: [`SKILL.md`](skills/project-management/SKILL.md) · [Evaluation](skills/project-management/references/evaluation.md) · [Sources](skills/project-management/references/sources.md) · [Templates](skills/project-management/references/templates.md) · [Open in Studio ↗](https://harshmakwana17.github.io/agent-skills/#skill/project-management)

- **Client Communication** (`v1.0.0 · 34 refs`) - Draft and review professional client messages, proposals, quotations, discovery briefs, transcript-derived tasks, onboarding, project updates, revisions, payment communication, escalation, handover and customer success. Use for agency, freelance, website, software and SaaS client work, including Hinglish-to-English communication. Preserve exact instructions and scope, protect confidential data, distinguish verified facts from assumptions, and never send or make commitments without specific authority.
  - Install: `cp -r agent-skills/skills/client-communication my-project/.agents/skills/`
  - Links: [`SKILL.md`](skills/client-communication/SKILL.md) · [Evaluation](skills/client-communication/references/evaluation.md) · [Sources](skills/client-communication/references/sources.md) · [Templates](skills/client-communication/references/templates.md) · [Open in Studio ↗](https://harshmakwana17.github.io/agent-skills/#skill/client-communication)

</details>

<p align="center">
  <a href="https://harshmakwana17.github.io/agent-skills/"><img src="assets/editor-frame-bottom.svg" alt="Skill Explorer Status: Ready - 39 SKILL.md · 680 References · Open Full IDE Studio" width="100%" /></a>
</p>

---

## Project Documentation Templates

<p align="center">
  <img src="assets/templates-showcase.svg" alt="Project Template Library v1.1.0: 82 ready-to-populate worksheets mapped via manifest.json across Root Records (8), Planning & Scope (12), Design & UX (11), Content & SEO (11), Engineering (11), Testing & Launch (10), Agent System (13), and Supplementary worksheets (+6)" width="100%" />
</p>

Explore the full [project-template library](templates/project-template/README.md) (v1.1.0) and its [manifest](templates/project-template/manifest.json). Expand any group below to browse exact worksheet links:

<details>
<summary><strong>[ 08 ] Root project records</strong></summary>

- [CLAUDE.md](templates/project-template/root/CLAUDE.md) · [AGENTS.md](templates/project-template/root/AGENTS.md) · [README.md](templates/project-template/root/README.md) · [TASKS.md](templates/project-template/root/TASKS.md)
- [PROGRESS.md](templates/project-template/root/PROGRESS.md) · [CHANGELOG.md](templates/project-template/root/CHANGELOG.md) · [TODO.md](templates/project-template/root/TODO.md) · [CONTRIBUTING.md](templates/project-template/root/CONTRIBUTING.md)

</details>

<details>
<summary><strong>[ 12 ] Planning &amp; requirements</strong></summary>

- [PRD.md](templates/project-template/planning/PRD.md) · [ARCHITECTURE.md](templates/project-template/planning/ARCHITECTURE.md) · [SITEMAP.md](templates/project-template/planning/SITEMAP.md) · [USER-FLOW.md](templates/project-template/planning/USER-FLOW.md)
- [USER-PERSONAS.md](templates/project-template/planning/USER-PERSONAS.md) · [SCOPE.md](templates/project-template/planning/SCOPE.md) · [ROADMAP.md](templates/project-template/planning/ROADMAP.md) · [DECISIONS.md](templates/project-template/planning/DECISIONS.md)
- [REQUIREMENTS.md](templates/project-template/planning/REQUIREMENTS.md) · [GLOSSARY.md](templates/project-template/planning/GLOSSARY.md) · [COMPETITORS.md](templates/project-template/planning/COMPETITORS.md) · [CLIENT-BRIEF.md](templates/project-template/planning/CLIENT-BRIEF.md)

</details>

<details>
<summary><strong>[ 11 ] Design &amp; experience</strong></summary>

- [DESIGN.md](templates/project-template/design/DESIGN.md) · [STYLE-GUIDE.md](templates/project-template/design/STYLE-GUIDE.md) · [BRAND-KIT.md](templates/project-template/design/BRAND-KIT.md) · [COLORS.md](templates/project-template/design/COLORS.md)
- [TYPOGRAPHY.md](templates/project-template/design/TYPOGRAPHY.md) · [SPACING.md](templates/project-template/design/SPACING.md) · [COMPONENTS.md](templates/project-template/design/COMPONENTS.md) · [ANIMATIONS.md](templates/project-template/design/ANIMATIONS.md)
- [RESPONSIVE.md](templates/project-template/design/RESPONSIVE.md) · [ICONS.md](templates/project-template/design/ICONS.md) · [ACCESSIBILITY.md](templates/project-template/design/ACCESSIBILITY.md)

</details>

<details>
<summary><strong>[ 11 ] Content &amp; SEO</strong></summary>

- [CONTENT.md](templates/project-template/content-and-seo/CONTENT.md) · [COPY-GUIDELINES.md](templates/project-template/content-and-seo/COPY-GUIDELINES.md) · [TONE-OF-VOICE.md](templates/project-template/content-and-seo/TONE-OF-VOICE.md) · [SEO.md](templates/project-template/content-and-seo/SEO.md)
- [KEYWORDS.md](templates/project-template/content-and-seo/KEYWORDS.md) · [SCHEMA.md](templates/project-template/content-and-seo/SCHEMA.md) · [META-TAGS.md](templates/project-template/content-and-seo/META-TAGS.md) · [REDIRECTS.md](templates/project-template/content-and-seo/REDIRECTS.md)
- [INTERNAL-LINKING.md](templates/project-template/content-and-seo/INTERNAL-LINKING.md) · [ASSETS.md](templates/project-template/content-and-seo/ASSETS.md) · [IMAGE-GUIDELINES.md](templates/project-template/content-and-seo/IMAGE-GUIDELINES.md)

</details>

<details>
<summary><strong>[ 11 ] Engineering &amp; integrations</strong></summary>

- [CONVENTIONS.md](templates/project-template/coding/CONVENTIONS.md) · [NAMING.md](templates/project-template/coding/NAMING.md) · [CSS-RULES.md](templates/project-template/coding/CSS-RULES.md) · [JS-RULES.md](templates/project-template/coding/JS-RULES.md)
- [GIT-WORKFLOW.md](templates/project-template/coding/GIT-WORKFLOW.md) · [INTEGRATIONS.md](templates/project-template/coding/INTEGRATIONS.md) · [API.md](templates/project-template/coding/API.md) · [CMS-STRUCTURE.md](templates/project-template/coding/CMS-STRUCTURE.md)
- [DATABASE.md](templates/project-template/coding/DATABASE.md) · [ENV.md](templates/project-template/coding/ENV.md) · [DEPENDENCIES.md](templates/project-template/coding/DEPENDENCIES.md)

</details>

<details>
<summary><strong>[ 10 ] Testing, release &amp; operations</strong></summary>

- [TESTING.md](templates/project-template/testing-and-launch/TESTING.md) · [QA-CHECKLIST.md](templates/project-template/testing-and-launch/QA-CHECKLIST.md) · [PERFORMANCE.md](templates/project-template/testing-and-launch/PERFORMANCE.md) · [LAUNCH-CHECKLIST.md](templates/project-template/testing-and-launch/LAUNCH-CHECKLIST.md)
- [DEPLOY.md](templates/project-template/testing-and-launch/DEPLOY.md) · [KNOWN-ISSUES.md](templates/project-template/testing-and-launch/KNOWN-ISSUES.md) · [BUGS.md](templates/project-template/testing-and-launch/BUGS.md) · [SECURITY.md](templates/project-template/testing-and-launch/SECURITY.md)
- [MAINTENANCE.md](templates/project-template/testing-and-launch/MAINTENANCE.md) · [HANDOVER.md](templates/project-template/testing-and-launch/HANDOVER.md)

</details>

<details>
<summary><strong>[ 13 ] Agent configuration &amp; context</strong></summary>

- [.claude/commands/seo-check.md](templates/project-template/agent-system/commands/seo-check.md) · [review.md](templates/project-template/agent-system/commands/review.md) · [client-first-audit.md](templates/project-template/agent-system/commands/client-first-audit.md) · [deploy.md](templates/project-template/agent-system/commands/deploy.md) · [new-page.md](templates/project-template/agent-system/commands/new-page.md)
- [.claude/agents/designer.md](templates/project-template/agent-system/agents/designer.md) · [seo-specialist.md](templates/project-template/agent-system/agents/seo-specialist.md) · [qa-tester.md](templates/project-template/agent-system/agents/qa-tester.md) · [copywriter.md](templates/project-template/agent-system/agents/copywriter.md)
- [.claude/skills/&lt;name&gt;/SKILL.md](templates/project-template/agent-system/skills/project-workflow/SKILL.md) · [.cursor/rules/*.md](templates/project-template/agent-system/rules/project-workflow.md) · [PROMPTS.md](templates/project-template/agent-system/PROMPTS.md) · [MEMORY.md](templates/project-template/agent-system/MEMORY.md)

</details>

<details>
<summary><strong>[ +6 ] Supplementary worksheets &amp; skill authoring scaffold</strong></summary>

- [PROJECT-STATE.md](templates/project-template/additional/PROJECT-STATE.md) - Track project status and current approved baseline
- [CHANGE-REQUEST.md](templates/project-template/additional/CHANGE-REQUEST.md) - Record and evaluate material scope changes
- [APPROVAL-RECORD.md](templates/project-template/additional/APPROVAL-RECORD.md) - Record explicit owner approval for exact revisions
- [DOCUMENTATION-READINESS.md](templates/project-template/additional/DOCUMENTATION-READINESS.md) - Audit documentation coverage and blockers
- [PAGE-TEMPLATE.md](templates/project-template/pages/PAGE-TEMPLATE.md) - Specify each page and acceptance criteria
- [COMPONENT-TEMPLATE.md](templates/project-template/components/COMPONENT-TEMPLATE.md) - Specify each reusable component and its states
- **Skill scaffold (inactive):** [`templates/skill-template/SKILL.md`](templates/skill-template/SKILL.md) - Copy, rename, replace placeholders and review before publishing under `skills/` (do not install as an active skill).

</details>

<details>
<summary><strong>How to populate the templates (7-step checklist)</strong></summary>

1. Inspect existing project documentation and reuse accepted documents rather than overwriting them.
2. Read the installed approved Vibe Coding baseline and compare it with the manifest's pinned baseline. Resolve version or scope differences with the owner.
3. Map each baseline entry to an actual document or accepted equivalent. Populate relevant worksheets with project-specific facts and requirements.
4. Ask targeted questions for missing consequential decisions. Record answers, sources and blockers in `DECISIONS.md`, using explicit `TBD` or reasoned `N/A` where appropriate.
5. For applicable pages and components, instantiate the supplementary worksheets at approved paths.
6. Keep host-specific configuration inactive until the relevant host, native mapping and authorization are confirmed.
7. Complete the project README documentation index, validate the baseline and implementation plan, and obtain explicit approval before application scaffolding, dependency installation or coding.

</details>

---

## Recommended Project Workflow

<p align="center">
  <img src="assets/workflow-animated.svg" alt="Recommended approval-gated lifecycle: Discover, Baseline Docs, Gate 1 Owner Sign-Off, Route Skills, Implement, Verify, and Gate 2 Release Authorization with scoped feedback loops" width="100%" />
</p>

- **Discovery & planning:** Project Orchestrator leads lifecycle coordination; Vibe Coding supplies standards. Product Management, AI Research & System Design contribute when needed.
- **Design & implementation:** Route to Brand, UI/UX, Design System, Responsive & Client-First only when applicable. Build frontend, backend, SaaS, API, database, auth & Webflow against approved tasks.
- **Verification & release:** Apply Code Review, Debugging, Testing, Security, Accessibility, Performance & Technical SEO checks. Git writes and publishing require separate authorization.

<details>
<summary><strong>View accessible Mermaid flowchart equivalent</strong></summary>

```mermaid
flowchart TD
    A[Idea and discovery] --> B[Gather requirements and resolve decisions]
    B --> C[Populate documentation baseline and plan]
    C --> D{Owner approves exact revisions?}
    D -- No --> B
    D -- Yes --> E[Route relevant specialist skills]
    E --> F[Implement authorized tasks]
    F --> G[Verify against acceptance criteria]
    G --> H{Requirements and checks satisfied?}
    H -- No --> I[Investigate and resolve within scope]
    I --> G
    H -- Yes --> J[Handover and release readiness]
    J --> K{Release separately authorized?}
    K -- Yes --> L[Authorized release and verification]
    K -- No --> M[Stop at readiness report]
```

</details>

---

## Usage Examples

<details open>
<summary><strong>1. New project - documentation first</strong></summary>

```text
Use project-orchestrator and vibe-coding in planning mode.
Inspect the project and existing documentation. Ask only the missing
decision questions. Populate the applicable 76-entry baseline using the
available project templates, and prepare the implementation plan.
Stop before application code, scaffolding or dependency installation.
Wait for my explicit approval of the baseline and plan.
```

</details>

<details>
<summary><strong>2. SaaS application</strong></summary>

```text
Use project-orchestrator as the primary skill and saas-development
as the SaaS specialist. Inspect existing product and architecture docs.
Identify tenant, identity, billing, entitlement, data, security and
deployment decisions. Propose a scoped implementation plan and test
criteria. Do not implement or perform financial operations before approval.
```

</details>

<details>
<summary><strong>3. Webflow &amp; Client-First frontend build</strong></summary>

```text
Use webflow-development and client-first-development for this build.
Set up and verify the native Client-First Style Guide first, confirm
shared classes, heading styles, buttons, responsive sizing and slider
choices, and wait for approval before building pages.
```

</details>

<details>
<summary><strong>4. Design &amp; responsive frontend</strong></summary>

```text
Use ui-ux-design, design-system and frontend-development for this task.
Confirm the approved design, stack and CSS naming approach.
Preserve existing design, responsiveness, functionality and accessibility.
```

</details>

<details>
<summary><strong>5. Technical SEO, AEO &amp; GEO audit</strong></summary>

```text
Use technical-seo in read-only audit mode.
Inspect crawlability, indexing, metadata, canonicals, structured data,
rendering, internal linking and answer clarity across public pages.
Report root blockers, evidence gaps and prioritized fixes without
modifying files or guaranteeing rankings or AI citations.
```

</details>

<details>
<summary><strong>6. Read-only bug investigation</strong></summary>

```text
Use debugging, code-review and the relevant specialist skills.
Inspect the actual behavior, reproduce the issue where possible,
and report evidence, root cause, affected files and a minimal fix plan.
Do not change code before I authorize the fix.
```

</details>

<details>
<summary><strong>7. Release readiness</strong></summary>

```text
Use software-testing, security-audit and deployment-devops.
Report actual checks, failures, blockers and unexecuted scenarios.
Prepare rollback and release readiness evidence.
Do not commit, push, merge, deploy or publish without authorization.
```

</details>

---

## Repository Layout

<p align="center">
  <img src="assets/repo-layout.svg" alt="Repository architecture map showing agent-skills root connected to skills (39 canonical folders, 680 references), templates (76 baseline plus 6 supplementary docs), assets (20 animated banners and 47 SVG cards), and docs & root policies including GitHub Pages Studio and llms.txt" width="100%" />
</p>

<details>
<summary><strong>View full directory tree</strong></summary>

```text
agent-skills/
├── assets/                    # 20 animated thermal banners & 47 clickable SVG cards
├── skills/                    # 39 canonical skill packages (680 reference guides)
│   └── <skill-name>/
│       ├── SKILL.md           # Required skill instructions & YAML frontmatter
│       └── references/        # Supporting guides, templates, evals & sources
├── templates/
│   ├── project-template/      # 76 baseline + 6 supplementary worksheets (v1.1.0)
│   │   ├── README.md
│   │   ├── manifest.json
│   │   └── root/, planning/, design/, content-and-seo/, coding/,
│   │       testing-and-launch/, agent-system/, additional/, pages/, components/
│   └── skill-template/        # Inactive authoring scaffold
├── docs/                      # GitHub Pages Studio + installation, compatibility, usage & standards
├── llms.txt                   # Optional/experimental machine-readable index
├── README.md
├── AGENTS.md
├── CONTRIBUTING.md
├── CHANGELOG.md
├── ROADMAP.md
├── SECURITY.md
└── .gitignore
```

</details>

---

## FAQ

<p align="center">
  <img src="assets/seo-aeo-geo-pillars.svg" alt="Three discoverability pillars: SEO for Google, Bing and GitHub Search, AEO for Featured Snippets and AI Overviews, and GEO for ChatGPT, Perplexity, Gemini and Claude" width="100%" />
</p>

<details open>
<summary><strong>What is an AI agent skill?</strong></summary>
<p>An AI agent skill is a self-contained folder containing a <code>SKILL.md</code> file (with YAML frontmatter <code>name</code>, <code>description</code>, and <code>metadata</code>) plus optional <code>references/</code> guides. Following the <a href="https://agentskills.io/specification">Agent Skills specification</a>, compatible AI coding tools read these instructions to execute repeatable, domain-specific workflows safely.</p>
</details>

<details>
<summary><strong>How do you install Agent Skills in Google Antigravity, Claude Code, Cursor, or OpenAI Codex?</strong></summary>
<p>Clone or download the repository, then copy only the individual <code>&lt;skill-name&gt;/</code> folders you need (including <code>references/</code>) into <code>.agents/skills/</code> for Google Antigravity and OpenAI Codex, <code>.claude/skills/</code> for Claude Code, or <code>.cursor/skills/</code> for Cursor. See <a href="docs/INSTALLATION.md">Installation</a> and <a href="docs/COMPATIBILITY.md">Compatibility</a> for user-wide paths.</p>
</details>

<details>
<summary><strong>Can I install just one skill instead of all 39?</strong></summary>
<p>Yes. Every skill under <code>skills/</code> is packaged independently. Selecting only the smallest skill set needed for your task avoids cluttering the agent's context window.</p>
</details>

<details>
<summary><strong>How is Agent Skills different from a single system prompt?</strong></summary>
<p>A single system prompt must either stay vague or stuff every engineering discipline into every conversation. Agent Skills splits knowledge into <strong>39 modular packages</strong> with <strong>680 focused reference guides</strong>, explicit <strong>approval gates</strong>, <strong>82 documentation templates</strong>, and clear <strong>evidence reporting</strong> rules (<code>PASS</code>, <code>FAIL</code>, <code>BLOCKED</code>, <code>NOT RUN</code>, <code>N/A</code>).</p>
</details>

<details>
<summary><strong>Does installing a skill grant permissions or run scripts automatically?</strong></summary>
<p>No. Skills are Markdown instructions only. They do not grant filesystem, Git, network, or cloud permissions, install dependencies, run tests automatically, or bypass tool approval prompts.</p>
</details>

<details>
<summary><strong>What do SEO, AEO, and GEO mean in this repository?</strong></summary>
<ul>
  <li><strong>SEO (Search Engine Optimization):</strong> Technical crawlability, indexing, semantic structure, metadata, Core Web Vitals, and clean URLs for search engines such as Google.</li>
  <li><strong>AEO (Answer Engine Optimization):</strong> Clear, direct, accurate answers, comparisons, and structured facts that help search features and answer engines extract correct explanations.</li>
  <li><strong>GEO (Generative Engine Optimization):</strong> Consistent entity identity, verifiable facts, original documentation, and authoritative references so generative AI systems can accurately understand and cite the project.</li>
</ul>
<p>This repository also includes an optional, experimental <a href="llms.txt"><code>llms.txt</code></a> index that mirrors public canonical content. Per our own <a href="skills/technical-seo/references/ai-crawler-and-agent-readiness.md">AI crawler readiness guidance</a>, <code>llms.txt</code> is <strong>not</strong> a verified Google ranking requirement, and no optimization guarantees rankings or citations.</p>
</details>

<details>
<summary><strong>Who maintains Agent Skills?</strong></summary>
<p>Agent Skills is created and maintained by <strong><a href="https://github.com/harshmakwana17">Harsh Makwana</a></strong> at <a href="https://github.com/harshmakwana17/agent-skills"><code>harshmakwana17/agent-skills</code></a>.</p>
</details>

<details>
<summary><strong>Is there a distribution license?</strong></summary>
<p>Yes — Agent Skills is licensed under the <a href="LICENSE">MIT License</a> (Copyright © 2026 Harsh Makwana).</p>
</details>

---

## Library Maintenance &amp; Docs

<p align="center">
  <a href="docs/INSTALLATION.md"><img src="assets/cards/doc-installation.svg" alt="Installation Guide - Set up and update complete skill packages across AI tools." width="372" /></a>
  <a href="docs/COMPATIBILITY.md"><img src="assets/cards/doc-compatibility.svg" alt="Compatibility Guide - Host-specific discovery paths, portability rules and limits." width="372" /></a>
  <a href="docs/USAGE.md"><img src="assets/cards/doc-usage.svg" alt="Usage Guide - Invocation examples and evidence-based completion reports." width="372" /></a>
  <a href="docs/SKILL-STANDARDS.md"><img src="assets/cards/doc-standards.svg" alt="Skill Standards - Authoring rules, YAML metadata, SemVer and validation." width="372" /></a>
  <a href="templates/project-template/README.md"><img src="assets/cards/doc-templates.svg" alt="Project Template Guide - Instantiate the 76-entry baseline plus 6 worksheets." width="372" /></a>
  <a href="CONTRIBUTING.md"><img src="assets/cards/doc-contributing.svg" alt="Contribution Guidelines - Feature branches, diff review and approval workflow." width="372" /></a>
  <a href="SECURITY.md"><img src="assets/cards/doc-security.svg" alt="Security Policy - Responsible security practices, secrets and safeguards." width="372" /></a>
  <a href="llms.txt"><img src="assets/cards/doc-llms.svg" alt="llms.txt Index - Optional experimental machine-readable index of public content." width="372" /></a>
</p>

<details>
<summary><strong>Maintenance rules &amp; status reporting policy</strong></summary>

- Keep one canonical folder per skill and preserve approved instructions.
- Use the [Agent Skills specification](https://agentskills.io/specification), valid metadata, independent semantic versions and portable relative references.
- Follow [repository agent instructions](AGENTS.md) and the [contribution guide](CONTRIBUTING.md) for approvals, scoped edits and Git workflow.
- Record meaningful changes in the [changelog](CHANGELOG.md). The [roadmap](ROADMAP.md) is a planning record, not the source of truth for installed capabilities.
- Check frontmatter, canonical names, links, template coverage, secret exposure and representative behavioral cases before calling a package ready.
- Report `PASS`, `FAIL`, `BLOCKED`, `NOT RUN` and applicable `N/A` distinctly.

</details>

## Security &amp; License

Never place credentials, client secrets, production data or unauthorized private information in skill packages or templates. Follow the [security policy](SECURITY.md); use least privilege, preserve user work and request explicit approval for sensitive actions.

Licensed under the [MIT License](LICENSE) — Copyright © 2026 Harsh Makwana.

<p align="center">
  <img src="assets/footer-wave.svg" alt="Agent Skills footer - Maintained by Harsh Makwana - github.com/harshmakwana17/agent-skills" width="100%" />
</p>
