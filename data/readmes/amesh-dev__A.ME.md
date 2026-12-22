<h1 align="center">
  <a href="https://amesh.dev"><img src="public/assets/logo.png" alt="A.ME" width="56" valign="middle" /></a>&nbsp; A.ME (AgentMesh)
</h1>

<p align="center">
  <a href="https://github.com/amesh-dev/A.ME/stargazers"><img src="https://img.shields.io/github/stars/amesh-dev/A.ME?style=flat&amp;label=%E2%98%85%20Stars&amp;color=F43F5E" alt="GitHub stars" /></a>
  <a href="https://github.com/amesh-dev/A.ME/releases"><img src="https://img.shields.io/github/v/release/amesh-dev/A.ME?style=flat&amp;color=6366F1" alt="Latest release" /></a>
  <a href="https://amesh.dev"><img src="https://img.shields.io/badge/website-amesh.dev-111827?style=flat" alt="Website: amesh.dev" /></a>
  <img src="https://img.shields.io/badge/local--first-free%20%C2%B7%200%25%20markup-10B981?style=flat" alt="Local-first, free, zero API markup" />
  <img src="https://img.shields.io/badge/Mobile%202.0-X25519%20E2EE-818CF8?style=flat" alt="Mobile 2.0 X25519 E2EE" />
</p>

<p align="center">
  <sub><strong>English</strong> · <a href="README.zh-CN.md">简体中文</a> · <a href="SECURITY.md">Security &amp; Privacy</a> · <a href="FAQ.md">FAQ</a> · <a href="https://github.com/amesh-dev/A.ME/discussions">Discussions</a></sub>
</p>

<h2 align="center">Orchestrate across machines. Command from anywhere.</h2>

<p align="center">
  Local-first <strong>multi-machine AI coding agent control plane</strong> uniting <strong>Claude Code</strong>, <strong>OpenAI Codex</strong>, and <strong>Antigravity</strong> across your MacBook, always-on Mac mini, Linux servers, and zero-VPN <strong>E2EE Mobile 2.0</strong> — pooling your existing subscriptions with <strong>zero API markup</strong>.
</p>

<h3 align="center">
  <a href="https://amesh.dev"><ins>Download A.ME</ins></a>
  &nbsp;·&nbsp;
  <a href="https://amesh.dev/guide"><ins>Quickstart &amp; Migration →</ins></a>
  &nbsp;·&nbsp;
  <a href="https://amesh.dev/changelog"><ins>Changelog</ins></a>
  &nbsp;·&nbsp;
  <a href="FAQ.md"><ins>FAQ</ins></a>
</h3>

<p align="center">
  <a href="https://amesh.dev/#film">
    <img src="public/assets/art/ame-night-shift.gif" alt="A.ME Launch Film — The Night Shift: 24/7 multi-machine agent orchestration, 1-click lid-closed handoff, zero-VPN E2EE mobile control, and 80s autonomous incident rollback" width="840" />
  </a>
  <br />
  <sub><a href="https://amesh.dev/#film"><strong>▶ Watch the 68s Launch Film with sound (EN / 中文) on amesh.dev/#film →</strong></a></sub>
</p>

> [!TIP]
> **Stop hitting single-machine 5-hour rate limits while your Mac mini or Linux box sits idle.**
> A.ME turns every machine you own into one **24/7 orchestrated agent mesh** — hand off live sessions when you close your lid, send free locally-transcribed voice commands over 5G with **zero VPN**, and let resident watchdogs roll back 2:14 AM production incidents in 80s while you sleep.

---

## How A.ME Compares

Single-machine worktree wrappers solve parallel tabs on one laptop. A.ME is built for what happens next: **cross-machine compute pooling, 24/7 resident bots, and zero-VPN mobile command**.

| Capability | Single-Machine Wrappers<br/><sub>(tmux / worktree tabs)</sub> | Cloud Agent Platforms<br/><sub>(hosted sandboxes)</sub> | **A.ME (AgentMesh)** |
| :--- | :---: | :---: | :---: |
| **Multi-machine cluster** (MacBook + Mac mini + Linux) | ❌ Single host | ⚠️ Cloud-only | ✅ **Native multi-node mesh** |
| **Reuse existing CLI subscriptions** (`0%` API markup) | ✅ | ❌ Token / seat markup | ✅ **Claude Code + Codex + Antigravity** |
| **Quota-aware &amp; model-tier routing across hosts** | ❌ | ❌ | ✅ **Live headroom + fast/standard/hard tiers** |
| **Zero-VPN Mobile 2.0** (graph, voice, 1-tap approve) | ❌ | ⚠️ Cloud plaintext | ✅ **BYO Cloudflare Free DO + X25519 E2EE** |
| **24/7 resident bots &amp; detached sidecar** | ❌ Stops on app close | ⚠️ Metered | ✅ **Cron + `SOUL.md` hot memory + 1-click handoff** |
| **Agent-first zero-config onboarding** | ❌ Manual setup | ⚠️ Web forms | ✅ **Hand `/migrate.md` or `/relay.md` to your agent** |
| **Local-first code privacy** (repos never leave your LAN) | ✅ | ❌ Code uploaded | ✅ **100% local repos · E2EE remote frames** |

---

## Architecture at a Glance

```mermaid
flowchart LR
  subgraph LAN["Your Local Network (Millisecond Direct · mDNS Auto-Heal)"]
    D["A.ME Desktop (macOS)<br/>Neural Swarm · Side Chat · Audit"] <--> CP["Control Plane (Rust / Axum / SQLite)<br/>Quota Scheduler · A2A Bus · Cron"]
    CP <--> N1["Mac mini (Always-On Node)<br/>Antigravity · Codex · 24/7 Bots"]
    CP <--> N2["MacBook Pro (Detached Node)<br/>Isolated Git Worktrees · 1-Click Handoff"]
    CP <--> N3["Linux Host (Headless Node)<br/>Claude Code · cua-driver · Playwright QA"]
  end

  CP <== "X25519 + Ed25519 E2EE" ==> CF["BYO Cloudflare Durable Objects<br/>(Your Free Plan · Opaque Ciphertext Only)"]
  CF <== "Zero-VPN 5G / Wi-Fi" ==> M["Mobile 2.0 PWA<br/>Live Graph · Encrypted Voice · 1-Tap Approve"]
```

<p align="center">
  <img src="public/assets/art/showcase-swarm.webp" alt="A.ME Neural Swarm Graph coordinating parallel AI coding agents across Mac mini, MacBook, and Linux in isolated Git worktrees" width="920" />
</p>

---

## Why A.ME

<table>
<tr>
<td width="48%" valign="middle">

### Live Neural Swarm &amp; Isolated Worktrees

Give a complex task to a coordinator bot. It splits work across parallel workers in isolated Git worktrees, tracks live A2A signals, verifies diffs, and funnels deploys through a single serialized Release Gatekeeper — zero branch collisions, zero stale overwrite rollbacks.

[Quickstart Guide →](https://amesh.dev/guide)

</td>
<td width="52%">
  <img src="public/assets/art/showcase-workspace.webp" alt="A.ME workspace with inline Mermaid architecture diagrams, verified test badges, and integrated mesh CLI terminal" width="100%" />
</td>
</tr>
<tr>
<td width="48%" valign="middle">

### Quota-Aware &amp; Model-Tiered Routing

Stop hitting 5-hour rate limits on one machine while another sits idle. A.ME monitors live model-group headroom across every connected node, reserves flagship reasoning for Owners and hard debugging, routes routine child workers to fast balanced tiers, and shields turns with built-in stall watchdogs.

[How Scheduling Works →](https://amesh.dev/guide#rules)

</td>
<td width="52%">
  <img src="public/assets/art/showcase-quota.webp" alt="A.ME Cluster Hub showing live Antigravity, Codex, and Claude Code quota headroom across Mac mini, MacBook Pro, and Linux" width="100%" />
</td>
</tr>
<tr>
<td width="48%" valign="middle">

### 24/7 Resident Bots &amp; Detached Sidecar

Run autonomous Domain Owners, Release Gatekeepers, and Ops Watchdogs on an always-on Mac mini or Linux host with cron schedules and plain-Markdown hot memory (`SOUL.md` &amp; `memory/`). Update or close `A.ME.app` anytime — detached local nodes keep every running agent uninterrupted.

[Agent Migration Protocol →](https://amesh.dev/migrate.md)

</td>
<td width="52%">
  <img src="public/assets/art/card-sidecar.webp" alt="24/7 Resident Bots with cron schedules and detached sidecar protection during desktop updates" width="100%" />
</td>
</tr>
<tr>
<td width="48%" valign="middle">

### 1-Click Shift Handoff &amp; Native A2A Everywhere

Leaving your desk? Transfer any live session — context, memory, and cron schedules intact — from your laptop to an always-on host in one click. Or call `$agentmesh` right inside Antigravity, Claude Code, or Codex to offload work over native A2A.

[Daily Rhythm →](https://amesh.dev/guide#daily)

</td>
<td width="52%">
  <img src="public/assets/art/card-handoff.webp" alt="1-click shift handoff between MacBook and Mac mini plus native A2A invocation from Antigravity, Claude Code, and Codex" width="100%" />
</td>
</tr>
<tr>
<td width="48%" valign="middle">

### Dual-Path Roaming &amp; Zero-VPN Mobile 2.0 (E2EE)

Direct millisecond LAN routing at the office with automatic mDNS IP self-healing; seamless failover to your private **Cloudflare Durable Objects** relay (Free Plan supported) on 5G or home Wi-Fi with **X25519 + Ed25519 end-to-end encryption**. Zero VPN, zero OAuth setup — members self-bind Google/GitHub and scan their personal QR code to inspect swarms, send encrypted voice prompts, and tap-approve blockers.

[Private Relay Protocol →](https://amesh.dev/relay.md)

</td>
<td width="52%">
  <img src="public/assets/art/card-automesh.webp" alt="Zero-config LAN mDNS auto-discovery, Tailscale peering, and encrypted dual-path roaming across devices" width="100%" />
</td>
</tr>
</table>

---

## Agent-First Onboarding (Zero Manual Wiring)

Don't configure bot teams or Cloudflare workers by hand. A.ME publishes machine-readable protocols you can paste straight into **Claude Code**, **Codex**, or **Antigravity**:

| Goal | Hand this URL to your AI Agent | What it does |
| :--- | :--- | :--- |
| **Migrate an existing repo** | **[`https://amesh.dev/migrate.md`](https://amesh.dev/migrate.md)** | Audits your repo (`AGENTS.md`, CI, scripts, issues) read-only, proposes a Lite / Standard / Full resident team for your approval, then provisions bots, A2A routes &amp; crons. |
| **Deploy private Cloudflare Relay** | **[`https://amesh.dev/relay.md`](https://amesh.dev/relay.md)** | Checks `wrangler`, deploys a locked SQLite Durable Object relay on your Cloudflare Free Plan (`*.workers.dev` or custom domain), verifies `/health` &amp; `/c/<cluster_id>/health`, and hands back your HTTPS origin (zero OAuth config needed). |
| **LLM / Tool Discovery** | **[`https://amesh.dev/llms.txt`](https://amesh.dev/llms.txt)** | Canonical index of A.ME protocols, CLI installer, and release feeds. |

---

## Also in the Box

- **Universal Free Local Voice STT (`v1.1.0`)**: Built-in 1-click local **SenseVoice / Whisper** speech-to-text transcribes encrypted 16kHz WAV voice prompts from Mobile 2.0 directly on your host — **$0 cloud speech API cost**.
- **7-Day Read-Only Project Workflow Audit**: Analyzes real GitHub PR velocity, rework loops, A2A bottlenecks, and prompt bloat — prefers minimal invariants and applies 1-click org improvements only when evidence justifies it.
- **Per-Bot Visibility &amp; Member Isolation**: Switch any bot between `Private` and `LAN Visible` anytime; teammates get isolated workspaces and per-member Git/`gh` bindings while shared bots collaborate natively over A2A.
- **Built-in Browser &amp; Computer Control**: Ships bundled `cua-driver` MCP (background desktop &amp; isolated Chromium CDP without stealing cursor focus) plus optional headless **Playwright `browser` MCP** (`--browser`) for DOM/hover checks, console errors, network capture, and screenshots on macOS and headless Linux.
- **Side Chat (Non-Blocking Progress Check)**: Ask a running agent about its live progress or inspect its memory files without interrupting its active turn.
- **Self-Service Mobile 2.0 Pairing**: Both admins and regular members sign in directly in Desktop and generate their own single-use 5-minute E2EE QR codes — no admin hand-holding.
- **Hot-Memory Hygiene**: Structured `SOUL.md` + `memory/` rotation keeps resident bots lean (`<= 16 KB`) and automatically archives closed tickets.

---

## Supported Engines

Reuses your existing local CLI subscriptions — no proxy keys, no token markup.

<p>
  <kbd>Claude Code</kbd> &nbsp;
  <kbd>OpenAI Codex CLI</kbd> &nbsp;
  <kbd>Antigravity (Gemini / Claude / GPT)</kbd>
</p>

---

## Install &amp; Platform Matrix

| Platform | Target | Status | How to Install |
| :--- | :--- | :---: | :--- |
| **macOS Desktop** | Apple Silicon (`arm64`) | ✅ Available | `brew install --cask --no-quarantine amesh-dev/tap/ame` or [`.dmg`](https://amesh.dev) |
| **Linux Desktop** | `x86_64` (`.AppImage` / `.deb`) | ✅ Available | [GitHub Releases (`v1.1.0`)](https://github.com/amesh-dev/A.ME/releases/latest) |
| **Headless Node CLI** | macOS (`arm64`), Linux (`x64` &amp; `arm64`) | ✅ Available | `curl -fsSL https://amesh.dev/install.sh \| sh` |
| **Mobile 2.0** | iOS &amp; Android (E2EE PWA) | ✅ Available | Scan QR code in A.ME Desktop (Zero VPN) |
| **Intel Mac / Windows** | `darwin-x64`, `win32-x64` | 🚧 Roadmap | Track &amp; upvote on [Roadmap Issue #2](https://github.com/amesh-dev/A.ME/issues/2) |

### 1. Desktop — macOS (Apple Silicon)

**Option A — Homebrew (1-line, zero Gatekeeper prompt):**

```bash
brew install --cask --no-quarantine amesh-dev/tap/ame
```

**Option B — Direct DMG Installer:**

1. Download **`A.ME-*-arm64.dmg`** from **[amesh.dev](https://amesh.dev)** or **[GitHub Releases](https://github.com/amesh-dev/A.ME/releases/latest)**.
2. Drag `A.ME.app` into `/Applications`.
3. If macOS Gatekeeper flags the unsigned preview build on first launch, run:
   ```bash
   xattr -dr com.apple.quarantine /Applications/A.ME.app
   ```
4. First launch automatically starts your local detached node, syncs the `mesh` CLI, and installs the `$agentmesh` skill.

### 2. Headless Compute Node

One-line installer (downloads `mesh` + SHA-256 verified `cua-driver`):

```bash
curl -fsSL https://amesh.dev/install.sh | sh
```

Start a headless node with optional computer-use &amp; isolated headless Playwright browser QA:

```bash
mesh node \
  --control ws://<host>:7878/ws/node \
  --token <join-token> \
  --name "worker-01" \
  --computer-use \
  --browser
```

### 3. Private Zero-VPN Relay (Cloudflare Free Plan)

```bash
mesh relay deploy --cluster-id <c-32hex>
```

Or click **"Copy for Agent"** inside **A.ME Desktop → Cluster Hub → Access &amp; Permissions → Remote Access** and let your agent deploy and verify it automatically via [`/relay.md`](https://amesh.dev/relay.md).

---

## Security &amp; Privacy Guarantee

- **100% Local Repos &amp; Credentials**: Code never leaves your machines; A.ME executes your locally authenticated `claude`, `codex`, and `antigravity` CLIs directly with zero proxy and zero token markup.
- **End-to-End Encrypted Remote Control**: Mobile 2.0 traffic uses **X25519 + Ed25519 E2EE** over your own Cloudflare Durable Objects worker (inspectable via `mesh relay export` before deploy).
- **Verifiable Releases**: Every release publishes SHA-256 checksums in [`latest.json`](https://amesh.dev/updates/latest.json).

Read the full architecture &amp; threat model in **[`SECURITY.md`](SECURITY.md)** and common answers in **[`FAQ.md`](FAQ.md)**.

---

## Community, Roadmap &amp; Updates

- Website &amp; Quickstart: **[https://amesh.dev](https://amesh.dev)** · **[https://amesh.dev/guide](https://amesh.dev/guide)**
- Release Feeds: [`latest.json`](https://amesh.dev/updates/latest.json) · [`releases.json`](https://amesh.dev/updates/releases.json)
- Questions &amp; Setup Showcases: **[GitHub Discussions](https://github.com/amesh-dev/A.ME/discussions)**
- Bug Reports &amp; Feature Requests: **[GitHub Issues](https://github.com/amesh-dev/A.ME/issues)**

If A.ME helps you break free from single-machine rate limits, **please give this repository a ⭐ Star** — it directly helps us prioritize Linux/Windows builds, Apple notarization, and new engine adapters!

<p align="center">
  <a href="https://star-history.com/#amesh-dev/A.ME&Date">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://api.star-history.com/svg?repos=amesh-dev/A.ME&type=Date&theme=dark" />
      <source media="(prefers-color-scheme: light)" srcset="https://api.star-history.com/svg?repos=amesh-dev/A.ME&type=Date" />
      <img alt="Star History Chart" src="https://api.star-history.com/svg?repos=amesh-dev/A.ME&type=Date" width="680" />
    </picture>
  </a>
</p>
