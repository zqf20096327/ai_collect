# Everything Muse

![Muse AI](https://muse.ai/images/landing/brand/og-image.jpg?v=3)

[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE) [![Muse](https://img.shields.io/badge/Muse-muse.ai-0866FF?logo=meta&logoColor=white)](https://muse.ai) [![Model API](https://img.shields.io/badge/Model%20API-dev.meta.ai-0866FF)](https://dev.meta.ai/docs/overview) [![Muse Code](https://img.shields.io/badge/Muse%20Code-CLI-black?logo=gnubash&logoColor=white)](https://dev.meta.ai/docs/muse-code) [![Chrome Extension](https://img.shields.io/badge/Chrome-Muse%20extension-4285F4?logo=googlechrome&logoColor=white)](https://chromewebstore.google.com/detail/muse-from-meta/jnakhhjmpmoohbjgfccbccfoifnmbdjd) ![Docs](https://img.shields.io/badge/docs-17%20guides-informational) ![Prompts](https://img.shields.io/badge/prompts-10-informational) [![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](CONTRIBUTING.md)

**Everything Muse** is a free, source-backed guide to **Muse** (Meta's personal AI agent at [muse.ai](https://muse.ai)) and the tools around it: **Muse Code** (Meta's terminal coding agent), the **Meta Model API** (Muse Wonder, Spark, Ember, Image, Voice Transcribe, SAM), the **Muse Connector Platform**, **custom connectors and MCP servers**, the **Muse Chrome extension**, and the **Personal Agent Protocol (Poppy)**.

It covers how to use Muse for everyday tasks, image creation, video, social media management, scheduling, PDFs and reports, plus setup guides, security notes, copy-paste prompts and code examples for developers and businesses.

> Independent community project. Not affiliated with or endorsed by Meta. The guide distinguishes official-source citations from community reports and unverified claims. Product details change, so re-check pricing, regions and limits before relying on them. See [source and verification policy](#source-and-verification-policy).

## Table of contents

- [Source and verification policy](#source-and-verification-policy)
- [What is Muse?](#what-is-muse)
- [Guides](#guides)
- [Quick start by role](#quick-start-by-role)
- [FAQ](#faq)
- [Invite codes](#invite-codes)
- [Repository layout](#repository-layout)
- [Further reading](#further-reading)
- [Star history](#star-history)
- [Contributing and license](#contributing-and-license)

## Source and verification policy

| Label | Meaning |
|---|---|
| **Official source cited** | Supported by a linked Meta or protocol documentation source from the original research; not a guarantee that it is still current or independently tested. |
| **Community-reported** | Supplied by a contributor, provider or third-party source; not independently confirmed. |
| **Unverified** | A claim or detail without sufficient confirmation, or an invite code whose redemption has not been independently confirmed. |

For changing details, check the linked official source or your account before acting. See [contribution guidelines](CONTRIBUTING.md#documentation-examples-and-community-resources).

## What is Muse?

Muse is Meta's personal AI agent. You give it a goal or task and it works on it, including in the background. It runs on **Muse Secure VM**, a private cloud computer with a browser, and asks your approval before sensitive actions such as sending an email or making a purchase. It is powered by the **Muse Spark** model and is available in the Muse app, at muse.ai, in WhatsApp and in Chrome.

"Muse" names several things. This repo keeps them apart:

| Name | What it is | Who it is for |
|---|---|---|
| **Muse** (muse.ai) | Consumer personal agent. Runs on a per-user cloud computer (Muse Secure VM). Chat in the app or WhatsApp. | Everyone |
| **Muse Connector Platform** (platform.muse.ai) | Review and directory for third-party connectors (APIs / MCP servers). | Businesses, developers |
| **Personal Agent Protocol / "Poppy"** | Open standard for how personal agents work with businesses. | Businesses, agent builders |
| **Meta Model API** (dev.meta.ai) | Inference API for Muse Wonder, Spark, Ember, Image, Voice Transcribe, SAM. | Developers |
| **Muse Code** | Meta's terminal/CI coding agent on Muse Spark. | Developers |
| **Open-weight models** | Muse Spark Open, Muse Glimmer, SAM 3.1. | ML engineers |

## Guides

| Guide | Topic |
|---|---|
| [What is Meta Muse](docs/01-what-is-muse.md) | Features, availability, plans and pricing |
| [How to use Muse AI well](docs/02-using-muse-well.md) | Goals, memory, side chats, connectors, approvals |
| [Muse security and privacy](docs/03-security-and-privacy.md) | Secure VM, Sentinel, human-in-the-loop, data policy, bug bounty |
| [Muse Connector Platform](docs/04-connector-platform.md) | Build and submit a Muse connector |
| [Personal Agent Protocol (Poppy)](docs/05-personal-agent-protocol.md) | Make your business agent-ready |
| [Meta Model API](docs/06-model-api.md) | Muse Spark, Wonder, Ember, Image: models, endpoints, SDKs |
| [Muse Code CLI](docs/07-muse-code.md) | Commands, permissions, skills, hooks, MCP, CI |
| [Muse models in Claude Code, Codex, OpenCode](docs/08-coding-agents.md) | Use Meta models in other coding agents |
| [Community and resources](docs/09-community-and-resources.md) | Official links and community projects |
| [Muse Chrome extension](docs/10-chrome-extension.md) | Side panel, logged-in browsing, safety |
| [Muse image and video generation](docs/11-image-and-video.md) | Muse Image, Vibes, Image API |
| [Social media management and scheduling with Muse](docs/12-social-media-and-scheduling.md) | Drafts, analytics, reminders, schedulers |
| [Muse for PDFs, documents and reports](docs/13-documents-pdf-and-reports.md) | Artifacts, file types, report recipes |
| [Muse integrations, custom connectors and MCP](docs/14-integrations.md) | Connect apps and APIs |
| [Muse use cases by audience](docs/15-use-cases-by-audience.md) | Users, creators, businesses, agencies, developers |
| [Muse skills, plugins and GitHub tools](docs/16-community-tools-and-skills.md) | Community skills, bridges, vetting checklist |
| [Muse invite codes and free tokens](docs/17-invite-codes.md) | Bonus token codes |

## Quick start by role

**I want to use Muse.** Read [how to use Muse well](docs/02-using-muse-well.md), then try a prompt from [prompts/](prompts/). Browse by goal in [use cases by audience](docs/15-use-cases-by-audience.md).

**I'm a creator or run social accounts.** [Image and video](docs/11-image-and-video.md), [social media and scheduling](docs/12-social-media-and-scheduling.md), [Chrome extension](docs/10-chrome-extension.md).

**I want free tokens.** [Community invite codes](INVITE_CODES.md) and [redemption guide](docs/17-invite-codes.md).

**I need reports, PDFs or integrations.** [Documents and reports](docs/13-documents-pdf-and-reports.md), [Integrations](docs/14-integrations.md).

**I run a business and want Muse to work with my service.** Start with [Poppy](docs/05-personal-agent-protocol.md) (publish `/.well-known/poppy.json`), then apply to the [Connector Platform](docs/04-connector-platform.md) if you have an API or MCP server.

**I want a coding agent on Muse models.**
```powershell
irm https://dev.meta.ai/install.ps1 | iex   # Windows
muse                                         # sign in, trust the workspace
```
macOS/Linux: `curl -fsSL https://dev.meta.ai/install.sh | bash`. Details in [Muse Code](docs/07-muse-code.md).

**I want to call the models from code.**
```powershell
$env:MODEL_API_KEY = "your-key"
python examples/model-api/quickstart.py
```
Details in [Meta Model API](docs/06-model-api.md).

## FAQ

**What is Meta Muse?**
Meta's personal AI agent. It takes tasks and long-term goals, works in the background on its own cloud computer, and asks for approval before actions like sending email or buying. See [What is Muse](docs/01-what-is-muse.md).

**Is Muse free?**
**Official source cited (historical):** Free with a usage limit that refreshes. Paid plans raise the allowance (Power $20/month, Max $100/month at the time of the original research). See [plans](docs/01-what-is-muse.md#plans-as-of-the-help-center-page).

**Is Muse safe? Can it spend money without asking?**
Sensitive actions need your approval each time, and purchases use one-time cards through Stripe Link. Prompt injection is still an open problem, so start with read-only connectors. See [security and privacy](docs/03-security-and-privacy.md).

**Where is Muse available?**
**Official source cited (historical):** The US at launch, with Canada reported on Meta's business page, for adults 18 and over. Check [muse.ai](https://muse.ai) for your region.

**How do I use Muse in Chrome?**
Install the [Muse from Meta extension](https://chromewebstore.google.com/detail/muse-from-meta/jnakhhjmpmoohbjgfccbccfoifnmbdjd) and open the side panel. See the [Chrome extension guide](docs/10-chrome-extension.md).

**Can Muse generate images and videos?**
Images, yes (Muse app and the Muse Image API; **official source cited**, $0.01 per image at the time of the original research). Video is available through Meta AI and Vibes. See [image and video](docs/11-image-and-video.md).

**Can Muse schedule social media posts?**
Meta documents reminders and recurring tasks, not publishing to your accounts. You can draft with Muse and schedule through a connector to a scheduler you control. See [social media and scheduling](docs/12-social-media-and-scheduling.md).

**How do I connect Muse to other apps or an MCP server?**
Use Settings → Connectors, or ask Muse to build a custom connector. See [integrations](docs/14-integrations.md).

**What is Muse Code?**
Meta's terminal and CI coding agent built on Muse Spark, with approvals and an OS sandbox on by default. See [Muse Code](docs/07-muse-code.md).

**What is the Meta Model API?**
An inference API compatible with the OpenAI and Anthropic SDKs for Muse Spark, Wonder, Ember, Image, Voice Transcribe and SAM. See [Model API](docs/06-model-api.md).

**What is Poppy (Personal Agent Protocol)?**
An open standard for how personal agents work with businesses. See [Poppy](docs/05-personal-agent-protocol.md).

**Are there community skills and plugins?**
Yes, with risks. See [community tools and skills](docs/16-community-tools-and-skills.md).

## Invite codes

Looking for a Muse referral or promotional token bonus? Browse the [community invite code directory](INVITE_CODES.md) for publicly shared codes, reported availability and sources.

- [Browse invite codes](INVITE_CODES.md)
- [Share a code or report an exhausted code](https://github.com/iamaanahmad/everything-muse/issues/new?template=invite-code.yml)
- [Redemption instructions and safety tips](docs/17-invite-codes.md)

Codes are community-reported and are not independently verified. Referrers may receive a bonus. Always check the current terms in Muse; never pay for a code.

## Repository layout

```
everything-muse/
├── docs/        17 guides (numbered 01 to 17)
├── prompts/     Copy-paste briefs for Muse (approval-gated)
├── examples/
│   ├── muse-code/    AGENTS.md, settings.json, skills, CI workflow
│   ├── model-api/    curl, Python (text, image, PDF), OpenCode, Codex, Claude Code
│   └── connectors/   Checklist, tool-doc template, custom connector template
├── INVITE_CODES.md   Community invite code directory
└── CONTRIBUTING.md
```

## Further reading

- [How to Use Muse AI: The Complete Guide to Meta's Personal AI Agent (2026)](https://www.knowledgesense.in/how-to-use-muse-ai-complete-guide/) on Knowledge Sense. A beginner walkthrough covering what Muse does, setup steps, cost, availability (including India) and privacy. Independent blog, so check its claims about eligibility and payment requirements against the app.

## Star History

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://api.star-history.com/chart?repos=iamaanahmad/everything-muse&type=date&theme=dark&legend=top-left" />
  <source media="(prefers-color-scheme: light)" srcset="https://api.star-history.com/chart?repos=iamaanahmad/everything-muse&type=date&legend=top-left" />
  <img alt="Star History Chart" src="https://api.star-history.com/chart?repos=iamaanahmad/everything-muse&type=date&legend=top-left" />
</picture>

## Contributing and license

Ground rules: official sources first, unverified items marked `UNVERIFIED`, no secrets, no invented schemas. See [CONTRIBUTING.md](CONTRIBUTING.md). MIT license, see [LICENSE](LICENSE).

---

<sub>Keywords: Meta Muse, Muse AI agent, muse.ai, Muse Spark, Muse Wonder, Muse Ember, Muse Image, Muse Code, Meta Model API, Muse connectors, MCP, Muse Chrome extension, Personal Agent Protocol, Poppy, Muse Secure VM, Sentinel, Meta Superintelligence Labs, AI agent guide, unofficial.</sub>
