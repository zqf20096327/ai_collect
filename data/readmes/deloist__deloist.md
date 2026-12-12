<div align="center">

<img src="docs/images/bots.webp" width="380" alt="Deloist AI bots: glass orbs with glowing eyes that smile, think, search, and sleep">

# Deloist

**Local-first AI agent team for Windows & Linux — built in Rust.**<br>
The native desktop alternative to **Grok Bot**, **Claude Duet**, **OpenAI dots**, **Muse**, and **OpenClaw**.

Run a persistent team of AI agents on **your own models and subscriptions** (ChatGPT, Claude, Gemini, DeepSeek, Ollama, Claude Code, Codex, MCP & ACP) — with **human-in-the-loop approval cards**, **51 messenger rules**, **dedicated browser control**, **offline voice**, and **Obsidian-compatible Markdown memory**.

[![Latest release](https://img.shields.io/github/v/release/deloist/deloist?label=release&color=3b82f6)](https://github.com/deloist/deloist/releases/latest)
[![Windows & Linux](https://img.shields.io/badge/OS-Windows%2010%2F11%20%7C%20Linux-0078d4?logo=windows&logoColor=white)](#quick-start-windows--linux)
[![Built with Rust](https://img.shields.io/badge/built%20with-Rust-dea584?logo=rust&logoColor=white)](#architecture--data-privacy)
[![Free App](https://img.shields.io/badge/app-free%20(personal%20%26%20business)-22c55e)](#pricing-free-app-bring-your-own-models)
[![GitHub Stars](https://img.shields.io/github/stars/deloist/deloist?style=social)](https://github.com/deloist/deloist/stargazers)
[![Telegram](https://img.shields.io/badge/Telegram-deloist__app-26a5e4?logo=telegram&logoColor=white)](https://t.me/deloist_app)

**[⬇ Download for Windows](https://github.com/deloist/deloist/releases/latest/download/Deloist-Setup.exe)** ·
**[Linux (beta)](https://github.com/deloist/deloist/releases/latest/download/Deloist-linux-x86_64.tar.gz)** ·
[Website](https://deloist.com) ·
[Changelog](CHANGELOG.en.md) ·
[Comparison](docs/COMPARISON.md) ·
[Architecture](docs/ARCHITECTURE.md) ·
[llms.txt](llms.txt) ·
[Русский](README.ru.md)

</div>

<br>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/images/hero-en-dark.webp">
  <img src="docs/images/hero-en-light.webp" alt="Deloist desktop app: multi-agent roster on the left, live work log, approval gate, and finished output on the right">
</picture>

## Why Deloist

Most AI agent tools force a trade-off: **closed cloud bots** lock you into one provider and hold your data, while **self-hosted platforms** require Docker, Postgres, Node 24, and fragile terminal setups.

**Deloist** is a **single native Rust desktop application** (WebView2 on Windows, WebKitGTK on Linux, plus a headless `--server` binary) that runs a **multi-agent team directly on your PC**:

- **Zero infrastructure overhead** — install one signed `.exe` (no Docker, no Electron bloat, no Postgres).
- **True multi-agent orchestration** — put specialized bots in one chat, `@`-mention to hand off work, or run scheduled multi-bot workflows on a visual canvas.
- **Any model & coding agent on one team** — mix ChatGPT, Claude, Gemini, DeepSeek, Grok, Ollama, LM Studio, plus **Claude Code, Codex, Gemini CLI, Cursor, OpenCode** via **ACP** and **MCP**.
- **Reuse subscriptions you already pay for** — connect your existing ChatGPT, Claude, or Gemini plans, track live 5-hour and weekly quota limits, and auto-failover to a backup model when a limit hits.
- **Strict human-in-the-loop safety** — the app (not the prompt) enforces approval cards before sending messages, paying, deleting, or running commands outside a bot's workspace.
- **100% local-first memory & privacy** — bots, settings, and plain Markdown memory (`Obsidian`-ready) stay on your disk. API keys are encrypted with Windows DPAPI.

---

## Comparison: Deloist vs Grok Bot, Claude Duet, OpenAI dots & Self-Hosted Alternatives

> See the full feature-by-feature breakdown in [docs/COMPARISON.md](docs/COMPARISON.md).

| Capability | **Deloist** | **Grok Bot / Claude Duet / OpenAI dots** | **Self-Hosted Platforms** *(OpenBot, OpenMausBot, Rakazo)* |
|---|---|---|---|
| **Setup & runtime** | **Single native Rust app** (`.exe` / Linux binary, no Docker) | Cloud SaaS | Docker + Postgres / Electron + Node 24 |
| **Models & BYO subscriptions** | **30+ providers, local Ollama/LM Studio, BYO ChatGPT/Claude/Gemini plans + quota failover** | Locked to 1 vendor | Multi-model / CLI agents |
| **Coding agents (ACP / MCP)** | **Built-in** (Claude Code, Codex, Gemini CLI, OpenCode, Cursor, Copilot, MCP) | Limited / vendor-only | Varies by project |
| **Human-in-the-loop approvals** | **App-enforced approval cards** (raw command/URL/file preview; night routines rules-only) | Basic or none | Varies (some run unrestricted) |
| **Messenger guardrails** | **Per-action rules for 51 messengers** (read / join / post / DM / files / delete) | Limited | Few channels, coarse permissions |
| **Dedicated browser** | **Built-in visible browser + Take Control + MIT Chrome/Edge extension** | Cloud browser | Container / VNC browser |
| **Offline voice & screen snip** | **Local offline STT** (no internet, no API cost), hands-free TTS, hotkey snip | Cloud-only | Mostly text-only |
| **Memory format** | **Plain Markdown files** (editable in Obsidian, verbatim facts, undo log) | Opaque cloud memory | DB or mixed files |
| **Price** | **Free app** (personal & business); pay only for models you choose | Paid vendor subscription | Free / paid cloud hosting |

---

## Quick Start (Windows & Linux)

### Windows 10 / 11 (recommended)
1. Download the signed installer: **[Deloist-Setup.exe](https://github.com/deloist/deloist/releases/latest/download/Deloist-Setup.exe)** (WebView2 ships with Windows 11).
2. Run it and connect any model: a **free tier** (NVIDIA, Groq, Google AI Studio, OpenRouter, Z.ai), **local Ollama / LM Studio**, **your own ChatGPT / Claude / Gemini subscription or API key**, or a prepaid Deloist balance.
3. Install a ready-made bot or skill from the catalog in one click and assign your first task by text or voice.

### Linux (beta)
- **Desktop app** (requires WebKitGTK 4.1): [Deloist-linux-x86_64.tar.gz](https://github.com/deloist/deloist/releases/latest/download/Deloist-linux-x86_64.tar.gz)
- **Headless server** (`deloist --server`): [deloist-server-linux-x86_64.tar.gz](https://github.com/deloist/deloist/releases/latest/download/deloist-server-linux-x86_64.tar.gz)
- Checksums are published in `SHA256SUMS-linux.txt` with every release.

Updates are digitally signed and installed in one click from inside the app.

---

## Key Capabilities

### Multi-Agent Team & Role Handoffs

Put multiple specialized bots (analyst, researcher, store assistant, coder, secretary) in one thread. `@`-mention a bot and it picks up with full context. When a task falls outside a bot's specialty, it proposes bringing in the right specialist — only with your approval.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/images/team-en-dark.webp">
  <img src="docs/images/team-en-light.webp" alt="Multi-agent handoff: the Analyst passes a task to the Store assistant inside one thread">
</picture>

### Any Model, Any Coding Agent (BYOK, Subscriptions, MCP & ACP)

Assign a different model to each bot — fast/cheap models for monitoring, frontier models for reasoning, local models for private files. Connect **existing ChatGPT, Claude, or Gemini subscriptions** with live 5-hour and weekly quota meters and automatic fallback to a backup model.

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

### Human-in-the-Loop Approval Cards & Guardrails

A bot never silently deletes files outside its workspace, spends money, publishes posts, or messages people. Risky actions pause execution and render an **Approval Card** showing the exact raw command, URL, recipients, or file diff:

- **App-enforced, not prompt-enforced** — prompt injection cannot talk its way past the guard.
- **Scoped memory for approvals** — "Always allow" for safe reads never unlocks payments, deletions, or outbound messages.
- **Strict unattended mode** — scheduled night routines run on explicit rules only; interactive chat grants do not carry over.
- **Audit trail** — every action and decision is logged in plain language inside the bot's profile.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/images/approvals-en-dark.webp">
  <img src="docs/images/approvals-en-light.webp" alt="Human-in-the-loop approval card showing exact recipients before sending an email">
</picture>

### Messenger Rules (51 Messengers: Telegram, WhatsApp, VK, MAX & more)

Bots operate messengers inside their own isolated browser with granular per-action policies across **51 messengers**: **read**, **join groups**, **post in groups**, **message people**, **send files**, and **delete messages** — each set to `Never`, `Ask`, or `Allow`.

Deloist also searches **public Telegram channels by keyword without launching a browser**, returning dated posts and links, and reads Telegram Web chats, maps, and X discussions inside its browser.

<details>
<summary><b>Preview: per-messenger policy matrix</b></summary>
<br>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/images/messengers-en-dark.webp">
  <img src="docs/images/messengers-en-light.webp" alt="Per-action security rules for Telegram and 51 messengers">
</picture>
</details>

### Dedicated Agent Browser & Take-Control Mode

Every bot browses in a visible window you can watch live. If a site asks for login, 2FA, or a captcha, the bot calls you and lets you click **Take control**. Banking and government domains are hard-blocked by default. Optionally, connect your own Chrome/Edge on allowlisted sites via the open-source [MIT browser extension](extension/).

<details>
<summary><b>Preview: dedicated bot browser with Take Control</b></summary>
<br>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/images/browser-en-dark.webp">
  <img src="docs/images/browser-en-light.webp" alt="Bot browser window with live Take control button">
</picture>
</details>

### Scheduled Workflows, Routines & Visual Canvas

Describe a recurring job once (e.g., *"Every Monday at 9:00 gather sales metrics, draft a report, and ask before sending"*). Bots execute on schedule, hand off steps across a visual workflow canvas, survive restarts/rate-limits via durable run logs, and pause only when your approval is required. Personal reminders and habits are parsed locally at **zero token cost**.

<details>
<summary><b>Preview: scheduled multi-bot workflow</b></summary>
<br>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/images/routines-en-dark.webp">
  <img src="docs/images/routines-en-light.webp" alt="Scheduled workflow: four bots prepare a weekly report and wait for approval">
</picture>
</details>

### Offline Voice Control, Screen Snip & Markdown Memory

- **Offline local STT** — hold a hotkey to speak; speech recognition runs locally on your PC (~0.6 GB one-time model download, zero internet, zero API cost).
- **Hands-free voice chat** — bots reply aloud and support barge-in interruption.
- **Screen snip & text fix** — outline any screen region to ask a bot about it, or fix selected text in any Windows app via shortcut.
- **Obsidian-compatible Markdown memory** — every bot's memory, workspace files, and team notes are plain `.md` files on disk with verbatim fact quotes and an undo log.
- **Desktop bot dock & living avatars** — 20 animated glass-orb avatars show live agent state (working, waiting for approval, done, error, asleep) right at the edge of your screen.

<details>
<summary><b>Preview: voice conversation, screen snip & living orb avatars</b></summary>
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

## Architecture & Data Privacy

> Detailed technical overview: [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) · Security policy: [SECURITY.md](SECURITY.md)

```mermaid
flowchart LR
    you(["You: text, voice,<br/>screen snip"]) --> team

    subgraph pc ["Your PC (Native Rust + WebView2)"]
        team["Team of bots<br/>roles · Markdown memory · workspaces"]
        routines["Scheduled workflows<br/>durable run log"] --> team
        team --> tools["Files · own browser ·<br/>51 messengers · MCP / ACP"]
        tools --> gate{"App-enforced<br/>policy gate"}
        gate -- "allowed" --> done(["Result"])
        gate -- "ask" --> card["Approval card"]
        card -- "Allow" --> done
    end

    team <--> models[("Bot's model / CLI agent:<br/>ChatGPT · Claude · Gemini ·<br/>DeepSeek · Ollama · Codex · …")]
    card -.-> you
```

- **Workspace isolation** — each bot operates freely only inside its own folder; external file writes, shell commands, and network actions pass through policy rules and approval cards.
- **Minimal data egress** — request text is sent only to the provider selected for that specific bot. Provider keys are isolated and encrypted at rest using Windows DPAPI.
- **Background tray execution** — closing the window minimizes Deloist to the system tray so scheduled workflows keep running.

---

## Pricing: Free App, Bring Your Own Models

The Deloist desktop app is **free forever for both personal and business use** — no trial period, no paywalled local features. You only pay for model usage if you choose paid providers.

| Mode | Cost | Details |
|---|---|---|
| **Free & Local Models** | **$0** | Local **Ollama / LM Studio** on your PC, plus free tiers from NVIDIA, Groq, Google AI Studio, OpenRouter, and Z.ai |
| **Your Own Key or Subscription** | **Provider's rate** | Connect your existing **ChatGPT, Claude, Gemini, DeepSeek, Grok, GigaChat** subscription or API key directly |
| **Deloist Balance** | **Pay-as-you-go** | Optional prepaid balance on [deloist.com](https://deloist.com) with no monthly fee and a welcome credit on first sign-in |

---

## Roadmap

| Status | Milestone |
|---|---|
| **Shipped (0.6.x)** | Native Windows & Linux (beta) builds, multi-bot threads & visual workflow canvas, 51-messenger policy matrix, live quota tracking + failover, offline voice, MIT Chrome/Edge extension |
| **Planned** | **Community bots & skills catalog** — publish and rate custom bots and skills |
| **Planned** | **Always-on cloud runner** — optional cloud runtime for workflows while your PC is turned off |

---

## FAQ

**How does Deloist prevent autonomous agents from deleting files, spending money, or messaging contacts?**
Every risky tool call passes through an application-level policy gate before execution. Inside its own workspace folder a bot works freely; anything outside it — deletions, payments, outbound messages, publishing, or shell commands — pauses and renders an Approval Card with the exact raw command, file, or URL. Prompt wording cannot override this gate.

**Where is my data stored?**
All bots, Markdown memory, workspaces, and settings live locally on your PC. Only the model provider assigned to a specific bot receives that bot's prompt text. API keys are encrypted locally via Windows DPAPI and never sent anywhere except their own provider.

**Can I use my existing ChatGPT, Claude, or Gemini subscription without paying for API tokens?**
Yes. Deloist connects to your existing ChatGPT, Claude, and Gemini subscriptions (as well as coding agents like Claude Code, Codex, and Gemini CLI), shows live 5-hour and weekly remaining limits, and automatically switches to a backup model if a limit is reached.

**Do I need Docker, Node.js, or coding skills?**
No. Deloist ships as a single native Rust binary. Ready-made bots and skills install from the built-in catalog in one click.

**What platforms are supported?**
Windows 10 and 11 are the primary platforms. Linux x86_64 (desktop app + headless `--server` mode) is available in beta with every release. macOS is not supported yet.

---

## Documentation & AI Crawlers

- **[llms.txt](llms.txt)** — machine-readable summary for AI assistants and search engines
- **[docs/COMPARISON.md](docs/COMPARISON.md)** — detailed comparison with Grok Bot, Claude Duet, OpenAI dots, OpenBot, OpenMausBot, and Rakazo
- **[docs/ARCHITECTURE.md](docs/ARCHITECTURE.md)** — technical architecture, security model, and durable execution
- **[CHANGELOG.en.md](CHANGELOG.en.md)** — full release history
- **[SECURITY.md](SECURITY.md)** — vulnerability disclosure and trust boundaries

## Feedback & Community

- [Report a bug](../../issues/new?template=bug.yml) · [Request a feature](../../issues/new?template=idea.yml) · [GitHub Discussions](../../discussions)
- Community & support: [Telegram (@deloist_app)](https://t.me/deloist_app) · support@deloist.com

> [!IMPORTANT]
> Issues are public — remove API keys, passwords, and personal data before posting. Report security vulnerabilities privately to support@deloist.com (see [SECURITY.md](SECURITY.md)).

## License & Open-Source Browser Extension

- The **Chrome / Edge browser extension** in [`extension/`](extension) is **open source under the [MIT License](extension/LICENSE)** so anyone can audit exactly what it touches in the browser.
- The **Deloist desktop app** in [Releases](https://github.com/deloist/deloist/releases) is proprietary software, **free for any use including commercial and business use** under the [Deloist terms of use](https://deloist.ru/legal/offer) (see [LICENSE](LICENSE)).
- Third-party attributions: [NOTICE](NOTICE) and [`THIRD_PARTY/`](THIRD_PARTY).

## Star History

If Deloist saves you time, consider giving it a ⭐ — it helps more Windows & Linux users discover a native, local-first alternative.

[![Star History Chart](https://api.star-history.com/svg?repos=deloist/deloist&type=Date)](https://star-history.com/#deloist/deloist&Date)

<div align="center">
<sub>© 2026 Deloist · <a href="https://deloist.com">deloist.com</a> · Provider logos belong to their respective owners and are shown solely to identify supported integrations</sub>
</div>
