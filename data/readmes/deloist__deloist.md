<div align="center">

<img src="docs/images/bots.webp" width="380" alt="Deloist AI bots: glass orbs with glowing eyes that smile, think, search, and sleep">

# Deloist

**Local-first AI agent team & universal AI agent harness — built in Rust with Liquid Glass UI.**<br>
Native apps for **Windows 10/11, Linux (beta), Android & 24/7 Cloud** — the alternative to **OpenClaw**, **Grok Bot**, **Claude Duet**, **OpenAI dots**, **Claude Cowork**, and **Muse**.

Run a persistent team of AI agents on **your own models and subscriptions** (ChatGPT, Claude, Gemini, DeepSeek, Ollama, Claude Code, Codex, MCP & ACP) — with **3× lighter first turns**, **app-enforced approval cards**, **51 messenger rules**, **dedicated browser control**, **daily self-learning**, **offline voice**, and **Obsidian-compatible Markdown memory**.

[![Latest release](https://img.shields.io/github/v/release/deloist/deloist?label=release&color=3b82f6)](https://github.com/deloist/deloist/releases/latest)
[![Downloads](https://img.shields.io/github/downloads/deloist/deloist/total?label=downloads&color=f97316)](https://github.com/deloist/deloist/releases)
[![Platforms](https://img.shields.io/badge/OS-Windows%20%7C%20Linux%20%7C%20Android%20%7C%20Web-0078d4)](#quick-start-windows-linux-android--web)
[![Built with Rust](https://img.shields.io/badge/built%20with-Rust-dea584?logo=rust&logoColor=white)](#architecture--data-privacy)
[![Free App](https://img.shields.io/badge/app-free%20(personal%20%26%20business)-22c55e)](#pricing-free-app-bring-your-own-models)
[![GitHub Stars](https://img.shields.io/github/stars/deloist/deloist?style=social)](https://github.com/deloist/deloist/stargazers)
[![Telegram](https://img.shields.io/badge/Telegram-deloist__app-26a5e4?logo=telegram&logoColor=white)](https://t.me/deloist_app)
[![X](https://img.shields.io/badge/X-@Deloistbot-111111?logo=x&logoColor=white)](https://x.com/Deloistbot)

**[⬇ Download for Windows](https://github.com/deloist/deloist/releases/latest/download/Deloist-Setup.exe)** ·
**[🌐 Try Online (No Install)](https://my.deloist.com/cloud)** ·
**[Linux (beta)](https://github.com/deloist/deloist/releases/latest/download/Deloist-linux-x86_64.tar.gz)** ·
[Website](https://deloist.com) ·
[Tool Store](toolstore/) ·
[Changelog](CHANGELOG.en.md) ·
[Comparison](docs/COMPARISON.md) ·
[Architecture](docs/ARCHITECTURE.md) ·
[FAQ](docs/FAQ.md) ·
[llms.txt](llms.txt) ·
[简体中文](docs/i18n/README.zh-CN.md) ·
[繁體中文](docs/i18n/README.zh-TW.md) ·
[Русский](README.ru.md) ·
[30 Languages](#languages)

<sub>[Why Deloist](#why-deloist) · [Comparison](#comparison) · [Quick Start](#quick-start-windows-linux-android--web) · [Capabilities](#key-capabilities) · [Use Cases](#use-cases) · [Architecture](#architecture--data-privacy) · [Pricing](#pricing-free-app-bring-your-own-models) · [Roadmap](#roadmap) · [FAQ](#faq)</sub>

</div>

<br>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/images/hero-en-dark.webp">
  <img src="docs/images/hero-en-light.webp" alt="Deloist 0.6.9 Liquid Glass desktop app: multi-agent team sidebar, expanded work log, Markdown answer with emoji reactions, and clean composer">
</picture>

## Why Deloist

Most AI agent tools force a bad trade-off: **closed cloud bots** lock you into one vendor and keep your data on their servers, while **self-hosted platforms** demand Docker, Postgres, Node 24, and fragile terminal setups.

**Deloist** is a **single native Rust application** with a modern **Liquid Glass UI** (WebView2 on Windows, WebKitGTK on Linux, headless `--server`, mobile PWA, and Android app) that runs a **persistent multi-agent team on your PC — or 24/7 in the cloud**:

- **Zero infrastructure overhead** — install one signed `.exe` (no Docker, no Electron bloat, no Postgres) or open the instant browser trial with no install at all.
- **Universal AI agent harness (3× lighter first turn)** — lazy tool loading fetches rare tools on demand instead of bloating every prompt, and live prompt-cache stats keep long runs fast and affordable.
- **Any model & coding agent on one team** — mix ChatGPT, Claude, Gemini, DeepSeek, Grok, Ollama, LM Studio, plus **Claude Code, Codex, Gemini CLI, Cursor, OpenCode** via **MCP** and **ACP** with live 5h/weekly quota tracking and automatic failover.
- **App-enforced human-in-the-loop safety** — the Rust runtime (never the prompt) pauses deletions, payments, outbound messages, and shell commands behind **Approval Cards** with exact raw previews.
- **Hybrid PC + 24/7 Cloud Runner** — keep private files and offline voice local, or move any bot to a 24/7 cloud server in one click when your computer is off.
- **Daily self-learning & Obsidian-ready memory** — bots review daily conversations to update plain `.md` memory and save reusable skill folders (with scripts & references), each with one-click **Undo**.

---

## Comparison

> Full feature-by-feature breakdown: **[docs/COMPARISON.md](docs/COMPARISON.md)**

| Capability | **Deloist 0.6.9** | **Grok Bot / Claude Duet / OpenAI dots / Claude Cowork** | **OpenClaw & Self-Hosted Platforms** *(OpenBot, OpenMausBot, Rakazo, Hermes)* |
|---|---|---|---|
| **Setup & runtime** | **Native Rust + Liquid Glass** (`.exe`, Linux beta, Android, PWA; no Docker) | Cloud SaaS | Docker + Postgres / Electron + Node 24 |
| **24/7 & online trial** | **Instant web trial + 1-click 24/7 Cloud Runner** | Cloud SaaS | Self-managed VPS / container |
| **Models & BYO plans** | **30+ providers, Ollama/LM Studio, BYO ChatGPT/Claude/Gemini plans + failover** | Locked to 1 vendor | Multi-model / CLI agents |
| **Harness efficiency** | **Lazy tool loading (3× lighter first turn)** + cache hit stats | Vendor-managed | Often sends full schemas every turn |
| **Coding agents (ACP / MCP)** | **Built-in** (Claude Code, Codex, Gemini CLI, OpenCode, Cursor, Copilot, MCP) | Limited / vendor-only | Varies by project |
| **Approval cards (HITL)** | **Rust-enforced gate** (exact command/URL/email; night routines rules-only) | Basic or none | Varies (often unrestricted in container) |
| **Messenger guardrails** | **51 messengers × 6 per-action rules** (`Never / Ask / Allow`) | Limited | Few channels, coarse permissions |
| **Dedicated browser** | **Visible Chrome/Obscura/Moli + Take Control + MIT extension** | Cloud browser | Container / VNC browser |
| **Offline voice & snip** | **Local offline STT**, hands-free TTS + barge-in, screen snip | Cloud-only | Mostly text-only |
| **Memory & learning** | **Plain Markdown (Obsidian) + daily self-learning & skill folders** | Opaque cloud memory | DB or mixed files |
| **Price** | **Free app** (personal & business) + BYOM or pay-as-you-go **Credits** | Paid vendor subscription | Free OSS / paid hosting |

---

## Quick Start (Windows, Linux, Android & Web)

### Windows 10 / 11 (recommended)
1. Download the signed installer: **[Deloist-Setup.exe](https://github.com/deloist/deloist/releases/latest/download/Deloist-Setup.exe)** (WebView2 ships with Windows 11).
2. Connect any model: **free tiers** (NVIDIA, Groq, Google AI Studio, OpenRouter, Z.ai), **local Ollama / LM Studio**, **your own ChatGPT / Claude / Gemini subscription or API key**, or prepaid **Deloist Credits**.
3. Install a ready-made team, bot, or skill from the **Catalog** in one click and give your first task by text or voice.

### Try Online (No Install)
- Launch the Liquid Glass workspace directly in your browser: **[my.deloist.com/cloud](https://my.deloist.com/cloud)** (Russian: [my.deloist.ru/cloud](https://my.deloist.ru/cloud)).

### Linux (beta) & Android
- **Linux Desktop** (WebKitGTK 4.1): [Deloist-linux-x86_64.tar.gz](https://github.com/deloist/deloist/releases/latest/download/Deloist-linux-x86_64.tar.gz)
- **Linux Headless Server** (`deloist --server`): [deloist-server-linux-x86_64.tar.gz](https://github.com/deloist/deloist/releases/latest/download/deloist-server-linux-x86_64.tar.gz)
- **Checksums:** published in `SHA256SUMS-linux.txt` with every release.
- **Android & PWA:** install the Android app via RuStore, or install Deloist as a PWA on iPhone, Android, and desktop for live push alerts.

Updates are digitally signed and installed in one click inside the app.

---

## Key Capabilities

### Liquid Glass UI Everywhere (Desktop, Bot Dock & Mobile)

The entire app shares one unified **Liquid Glass** interface built with React 19 and Tailwind v4 — **Simple view** for calm daily work, **Full view** for power users, Dark & Light themes, English & Russian UI, an edge **Desktop Bot Dock** with 20 living glass-orb avatars, and an installable **mobile PWA / Android app** that notifies you whenever a bot needs approval or finishes a task.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/images/mobile-dock-en-dark.webp">
  <img src="docs/images/mobile-dock-en-light.webp" alt="Deloist 0.6.9 Liquid Glass mobile PWA viewport alongside the floating desktop bot dock with waiting approval badge">
</picture>

### Multi-Agent Team, Rich Chat & Markdown Workspaces

Group specialized bots (Sales, Editor, Researcher, Assistant, Coder) into teams with shared memory and `@`-mention handoffs. Since **0.6.9**, chats include **link preview cards**, **YouTube covers**, **inline video playback**, **emoji reactions** (`👍`/`👎` feed back into the next turn), **conversation rewind** (keeps files and memory intact), **editable queued messages** (Up arrow pulls the latest back into the composer), and a one-line intent note before multi-step work.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/images/team-en-dark.webp">
  <img src="docs/images/team-en-light.webp" alt="Multi-agent handoff: the Analyst passes a task to the Store assistant inside one thread">
</picture>

<details>
<summary><b>Preview: built-in Markdown file viewer & Obsidian-ready workspace</b></summary>
<br>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/images/files-en-dark.webp">
  <img src="docs/images/files-en-light.webp" alt="Deloist 0.6.9 Markdown file preview with Preview/Source toggle, Copy, Open in VS Code, and Download">
</picture>
</details>

### Universal AI Agent Harness (30+ Models, Subscriptions, MCP & ACP)

Assign a different model to each bot — fast models for monitoring, frontier models for reasoning, local models for private files. Lazy tool loading cuts first-turn overhead by **~3×** by opening rare tools only on request, and live quota meters track **5-hour and weekly limits** for ChatGPT, Claude, and Gemini plans with automatic failover to a backup model.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/images/models-en-dark.webp">
  <img src="docs/images/models-en-light.webp" alt="Multi-model agent network supporting OpenAI, Anthropic, Google, DeepSeek, Ollama, and coding agents">
</picture>

| Category | Supported Providers & Agents |
|---|---|
| **Cloud LLMs** | ChatGPT (OpenAI), Claude (Anthropic), Gemini (Google), Grok (xAI), DeepSeek, Mistral, Qwen, Kimi, YandexGPT, GigaChat, Z.ai, Perplexity, Cohere |
| **Fast APIs & Routers** | OpenRouter, Groq, Cerebras, NVIDIA NIM, Together, Fireworks, Hugging Face |
| **Local Inference** | Ollama, LM Studio, any OpenAI-compatible endpoint |
| **Coding Agents (ACP / CLI)** | Claude Code, Codex, Gemini CLI, OpenCode, Cursor, GitHub Copilot, Cline, Kilo Code, Goose, Amp, Qoder |
| **Tool Protocols** | MCP (Model Context Protocol), ACP (Agent Client Protocol) |

<details>
<summary><b>Preview: live subscription quota tracker & automatic fallback</b></summary>
<br>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/images/limits-en-dark.webp">
  <img src="docs/images/limits-en-light.webp" alt="Live 5-hour and weekly quota tracking for ChatGPT, Claude, and Gemini subscriptions">
</picture>
</details>

### App-Enforced Approval Cards (`Needs you` Inbox)

A bot never silently deletes files outside its workspace, spends money, publishes posts, or emails people. Risky tool calls pause inside Rust code and render an **Approval Card** displaying the exact raw command, URL, recipients, or email body — prompt injection cannot talk past the gate. Pending cards appear in the **Needs you** inbox and survive restarts.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/images/approvals-en-dark.webp">
  <img src="docs/images/approvals-en-light.webp" alt="Deloist 0.6.9 Liquid Glass approval card asking to send an email with Risk high indicator, Decline, and Allow once buttons">
</picture>

### 51-Messenger Rules & Dedicated Bot Browser

Bots interact with **51 messengers** (Telegram, WhatsApp, VK, MAX & 47 more) under 6 independent permissions (`read`, `join groups`, `post in groups`, `DM people`, `send files`, `delete messages`) set to `Never`, `Ask`, or `Allow`. Search **public Telegram channels by keyword without a browser**. For websites, choose **Chrome, Obscura, or Moli** as the bot's visible browser with one-click **Take Control** — banking and government domains are hard-blocked by default. Optional open-source [MIT Chrome/Edge extension](extension/) grants allowlisted access to your own browser.

<details>
<summary><b>Preview: per-messenger policy matrix</b></summary>
<br>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/images/messengers-en-dark.webp">
  <img src="docs/images/messengers-en-light.webp" alt="Per-action security rules for Telegram and 51 messengers">
</picture>
</details>

<details>
<summary><b>Preview: dedicated bot browser with Take Control</b></summary>
<br>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/images/browser-en-dark.webp">
  <img src="docs/images/browser-en-light.webp" alt="Bot browser window with live Take control button">
</picture>
</details>

### Durable Workflows, Visual Canvas, Tasks & Habits

Describe recurring jobs once and run multi-bot chains (`Trigger → Bot → Bot → Approval → Output`) on schedule or via a visual canvas. Durable run logs survive restarts and rate-limit pauses without blindly repeating external side effects. Built-in **Tasks, Reminders, and Habits** parse simple reminders locally at **zero token cost**.

<details>
<summary><b>Preview: Deloist 0.6.9 Workflows screen & expandable bot chain</b></summary>
<br>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/images/workflows-en-dark.webp">
  <img src="docs/images/workflows-en-light.webp" alt="Deloist 0.6.9 Workflows screen showing scheduled multi-bot chain with trigger, bots, approval, and output">
</picture>
</details>

### Daily Self-Learning, Catalog & Open Tool Store

Once a day, bots review their conversations to turn corrections into plain Markdown memory and package repeated workflows into **skill folders** (with `scripts/` and `references/`), always showing a quiet `Learned today` line with one-click **Undo**. Install ready-made **teams, skills, agents, apps, tools, and Grok bots** from the built-in Catalog — backed by the continuously updated, cryptographically signed public **[`toolstore/`](toolstore/)**.

<details>
<summary><b>Preview: Deloist 0.6.9 Catalog (Ready teams, Skills, Agents, Apps, Tools & Grok bots)</b></summary>
<br>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/images/catalog-en-dark.webp">
  <img src="docs/images/catalog-en-light.webp" alt="Deloist 0.6.9 Catalog showing Ready teams, Skills, Agents, Apps, Tools, and Grok bots tabs">
</picture>
</details>

### Hybrid 24/7 Cloud Runner, Offline Voice & Screen Snip

- **Hybrid PC + 24/7 Cloud Runner** — move any bot between your PC and a Deloist cloud server (or free Instabox runner) in one click; instructions, rules, memory, and routines transfer with it while PC-only features are clearly labeled.
- **Offline local STT** — hold a hotkey to dictate; speech recognition runs locally (~0.5 GB EN / ~0.6 GB RU one-time download, zero internet, zero API fee).
- **Hands-free voice chat** — bots reply aloud and support barge-in interruption.
- **Screen snip & text fix** — outline any region to ask a bot about it, or fix selected text in any Windows app via shortcut.

<details>
<summary><b>Preview: voice conversation, screen snip & 20 living glass-orb avatars</b></summary>
<br>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/images/voice-en-dark.webp">
  <img src="docs/images/voice-en-light.webp" alt="Offline voice conversation and screen snip with a Deloist bot">
</picture>
<br>
<p align="center">
  <img src="docs/images/orbs.webp" width="560" alt="Twenty animated glass orb avatars showing live bot states">
</p>
</details>

---

## Use Cases

| Use Case | How Deloist Helps |
|---|---|
| **Personal AI assistant on Windows** | Sort email, summarize documents, track tasks/habits at zero tokens, control with offline voice & screen snip |
| **Universal AI agent harness** | Run DeepSeek, Claude, ChatGPT, Gemini, or local Ollama with 3× lighter first turns, cache hit stats & quota failover |
| **Developer multi-agent cockpit** | Orchestrate Claude Code, Codex, Gemini CLI, OpenCode & MCP tools across shared workspaces with raw command approvals |
| **E-commerce & marketplace seller team** | Monitor stock, competitor prices, reviews, and weekly sales summaries using dedicated [`toolstore/`](toolstore/) skills |
| **24/7 automated research & monitoring** | Move bots to a cloud runner, run scheduled multi-bot workflows, search public Telegram channels, receive mobile push alerts |

---

## Architecture & Data Privacy

> Detailed technical overview: **[docs/ARCHITECTURE.md](docs/ARCHITECTURE.md)** · Security policy: **[SECURITY.md](SECURITY.md)**

```mermaid
flowchart LR
    you(["You: text, voice,<br/>screen snip, mobile"]) --> team

    subgraph pc ["Your PC or 24/7 Cloud (Rust + Liquid Glass)"]
        team["Team of bots<br/>roles · Markdown memory · skill folders"]
        routines["Workflows & daily self-learning<br/>durable run log"] --> team
        team --> tools["Files · visible browser ·<br/>51 messengers · MCP / ACP"]
        tools --> gate{"Rust-enforced<br/>policy gate"}
        gate -- "allowed" --> done(["Result"])
        gate -- "ask" --> card["Approval card<br/>(Needs you)"]
        card -- "Allow once" --> done
    end

    team <--> models[("Lazy harness → Model / CLI agent:<br/>ChatGPT · Claude · Gemini ·<br/>DeepSeek · Ollama · Codex · …")]
    card -.-> you
```

- **Workspace isolation** — each bot operates freely only inside its own folder; external writes, shell commands, and outbound actions pass through policy rules and approval cards.
- **Minimal data egress** — request text goes only to the provider chosen for that bot. API keys are encrypted at rest using **Windows DPAPI**.
- **Background tray + mobile sync** — closing the window minimizes Deloist to the system tray while workflows run; paired devices stay synced with push alerts.

---

## Pricing: Free App, Bring Your Own Models

The Deloist app is **free forever for both personal and business use** — no trial timer, no paywalled local features.

| Mode | Cost | Details |
|---|---|---|
| **Free & Local Models** | **$0** | Local **Ollama / LM Studio** on your PC, plus free tiers from NVIDIA NIM, Groq, Google AI Studio, OpenRouter, and Z.ai |
| **Your Own Key or Subscription** | **Provider's rate** | Connect your existing **ChatGPT, Claude, Gemini, DeepSeek, Grok, GigaChat** subscription or API key directly |
| **Deloist Credits** | **Pay-as-you-go** | Optional prepaid credit balance with no monthly fee, welcome credits on sign-in, and packages up to **15% off** |

---

## Roadmap

| Status | Milestone |
|---|---|
| **Shipped (0.6.x)** | Liquid Glass UI (desktop, dock, mobile PWA), Android app (RuStore), instant online trial, 1-click 24/7 Cloud Runner, 3× lighter lazy tool loading, daily self-learning & skill folders, link cards & emoji reactions & rewind, 51-messenger policy matrix, offline voice, MIT Chrome/Edge extension, signed public Tool Store |
| **Planned** | **Community catalog publishing & ratings** — share and rate custom bots and skills |
| **Planned** | **External event triggers** — kick off workflows from GitHub, email, and webhook events |
| **Planned** | **macOS build** — native desktop support beyond Windows & Linux |

---

## FAQ

> Extended 15-question FAQ: **[docs/FAQ.md](docs/FAQ.md)**

**How does Deloist prevent autonomous agents from deleting files, spending money, or messaging contacts?**
Every risky tool call is intercepted in Rust code before execution. Inside its own folder a bot works freely; deletions outside it, payments, outbound messages, publishing, and shell commands pause behind an Approval Card showing the exact command, URL, or email body. Prompt wording cannot bypass this gate.

**Where is my data stored?**
All bots, Markdown memory, workspaces, and settings stay locally on your PC unless you choose to move a bot to a cloud server. Only the prompt sent to a bot's selected provider leaves your machine. API keys are encrypted via Windows DPAPI.

**Can I use my existing ChatGPT, Claude, or Gemini subscription?**
Yes. Deloist connects to existing ChatGPT, Claude, and Gemini plans (plus Claude Code, Codex, Gemini CLI, OpenCode, Cursor, and Copilot), displays live 5-hour and weekly quotas, and automatically switches to a backup model when a limit is hit.

**Can I run bots while my PC is turned off?**
Yes. Move any bot to a 24/7 Deloist Cloud Server in one click (instructions, rules, memory, and routines transfer automatically) or connect the free Instabox option. Approval and completion alerts reach your phone via Android or Telegram.

**How does lazy tool loading reduce token usage?**
Instead of sending every tool definition on every message, Deloist loads rare tools (workflows, phone, habits, goals, media, browser devtools) on request. That makes a bot's first turn roughly **3× lighter** and preserves more of your quota or credits.

**Do I need Docker, Node.js, or coding skills?**
No. Windows 10/11 users install one signed `Deloist-Setup.exe`; Linux users extract a single archive. Ready-made teams, bots, and skills install from the built-in Catalog in one click.

**What platforms are supported?**
Windows 10/11 (primary), Linux x86_64 (beta desktop & headless `--server`), Android (RuStore), installable mobile/desktop PWA, and instant browser trial. macOS is not supported yet.

**Is Deloist open source?**
The Chrome/Edge browser extension in [`extension/`](extension/) is open source under the **MIT License**. The desktop app in Releases is proprietary software, free forever for both personal and commercial use.

---

## Documentation & AI Crawlers

- **[llms.txt](llms.txt)** — concise machine-readable overview for AI assistants and search engines
- **[llms-full.txt](llms-full.txt)** — complete self-contained dossier for RAG and AI answer engines
- **[docs/COMPARISON.md](docs/COMPARISON.md)** — detailed comparison vs OpenClaw, Grok Bot, Claude Duet, OpenAI dots, Claude Cowork, Hermes Agent & self-hosted tools
- **[docs/ARCHITECTURE.md](docs/ARCHITECTURE.md)** — Rust architecture, Liquid Glass UI, lazy tool loading, policy gate & 24/7 cloud runner
- **[docs/FAQ.md](docs/FAQ.md)** — 15 concise direct answers
- **[CITATION.cff](CITATION.cff)** — structured citation metadata
- **[CHANGELOG.en.md](CHANGELOG.en.md)** — full release history
- **[SECURITY.md](SECURITY.md)** — vulnerability disclosure and trust boundaries

## Feedback & Community

- [Report a bug](../../issues/new?template=bug.yml) · [Request a feature](../../issues/new?template=idea.yml) · [GitHub Discussions](../../discussions)
- Community & support: [Telegram (@deloist_app)](https://t.me/deloist_app) · [X (@Deloistbot)](https://x.com/Deloistbot) · support@deloist.com

> [!IMPORTANT]
> Issues are public — remove API keys, passwords, and personal data before posting. Report security vulnerabilities privately to support@deloist.com (see [SECURITY.md](SECURITY.md)).

## License & Open-Source Browser Extension

- The **Chrome / Edge browser extension** in [`extension/`](extension) is **open source under the [MIT License](extension/LICENSE)**.
- The **Deloist desktop app** in [Releases](https://github.com/deloist/deloist/releases) is proprietary software, **free for any use including commercial and business use** under the [Deloist terms of use](https://deloist.com/terms) (see [LICENSE](LICENSE)).
- Third-party attributions: [NOTICE](NOTICE) and [`THIRD_PARTY/`](THIRD_PARTY/).

## Languages

<a id="languages"></a>

Read the Deloist documentation in your language:

| | | | | |
|---|---|---|---|---|
| **English** | [简体中文](docs/i18n/README.zh-CN.md) | [繁體中文](docs/i18n/README.zh-TW.md) | [Русский](README.ru.md) | [Español](docs/i18n/README.es.md) |
| [हिन्दी](docs/i18n/README.hi.md) | [العربية](docs/i18n/README.ar.md) | [Português](docs/i18n/README.pt-BR.md) | [বাংলা](docs/i18n/README.bn.md) | [日本語](docs/i18n/README.ja.md) |
| [ਪੰਜਾਬੀ](docs/i18n/README.pa.md) | [Deutsch](docs/i18n/README.de.md) | [Français](docs/i18n/README.fr.md) | [한국어](docs/i18n/README.ko.md) | [Türkçe](docs/i18n/README.tr.md) |
| [Tiếng Việt](docs/i18n/README.vi.md) | [Italiano](docs/i18n/README.it.md) | [ไทย](docs/i18n/README.th.md) | [Bahasa Indonesia](docs/i18n/README.id.md) | [اردو](docs/i18n/README.ur.md) |
| [فارسی](docs/i18n/README.fa.md) | [Polski](docs/i18n/README.pl.md) | [Українська](docs/i18n/README.uk.md) | [Nederlands](docs/i18n/README.nl.md) | [Română](docs/i18n/README.ro.md) |
| [Filipino](docs/i18n/README.tl.md) | [Bahasa Melayu](docs/i18n/README.ms.md) | [Čeština](docs/i18n/README.cs.md) | [Svenska](docs/i18n/README.sv.md) | [עברית](docs/i18n/README.he.md) |

---

## Star History

If Deloist saves you time, consider giving it a ⭐ — it helps more Windows, Linux & Android users discover a native, local-first alternative.

[![Star History Chart](https://api.star-history.com/svg?repos=deloist/deloist&type=Date)](https://star-history.com/#deloist/deloist&Date)

<div align="center">
<sub>© 2026 Deloist · <a href="https://deloist.com">deloist.com</a> · <a href="https://deloist.ru">deloist.ru</a> · Provider logos belong to their respective owners and are shown solely to identify supported integrations</sub>
</div>
