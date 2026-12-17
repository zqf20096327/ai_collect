# aiopsterm

English | [简体中文](README.zh-CN.md)

**An open-source operations terminal built for humans and AI (macOS / Windows / Linux)**: unify SSH & bastion terminals, agentless AI host troubleshooting, multi-agent session management (Codex, Claude Code, Google Antigravity, Kimi Code, OpenCode), remote IM gateway control (Feishu, Telegram, Infoflow), Dual-Pane SFTP, assets, two-way MCP, Database AI, and Kubernetes in one local-first desktop workspace.

[Website](https://aiopsterm.com/) · [Download v0.1.5](https://aiopsterm.com/download/) · [Docs](https://aiopsterm.com/docs/) · [Release Notes](docs/usage/release-0.1.5.md) · [GitHub Releases](https://github.com/TangGee/aiopsterm/releases)

[![GitHub Release](https://img.shields.io/github/v/release/TangGee/aiopsterm)](https://github.com/TangGee/aiopsterm/releases)
[![License](https://img.shields.io/badge/license-Apache--2.0-blue.svg)](LICENSE)
[![CI](https://github.com/TangGee/aiopsterm/actions/workflows/ci.yml/badge.svg)](https://github.com/TangGee/aiopsterm/actions/workflows/ci.yml)
[![Platforms](https://img.shields.io/badge/platforms-macOS%20%7C%20Windows%20%7C%20Linux-lightgrey)](https://aiopsterm.com/download/)
[![Discord](https://img.shields.io/badge/Discord-join-5865F2?logo=discord&logoColor=white)](https://discord.gg/jbWEjKCm8w)

![aiopsterm main window: Agents session list, split terminals, and the AI panel](docs/usage/best-practices/images/en-US/agents-mode.png)

## Why aiopsterm?

| Everyday Ops Friction | How aiopsterm Solves It |
| --- | --- |
| Copy-pasting logs and commands back and forth between SSH and web AI chats | **Target-bound Host Agent**: AI inspects live output and runs approved commands through your active terminal—**zero remote agent installation** |
| Running multiple Codex / Claude Code / Antigravity sessions and missing approval prompts | **Unified AI Session Hub**: central inbox with live status, desktop notifications, full transcript search/revision, and project file diff review |
| Needing to check a server, run a command, or guide Codex while away from your desk | **IM Gateway Control**: pick terminals, drive interactive TUIs via `/key`, view terminal screenshots, control embedded AI (`/ai`), and complete SSH `/auth` from Telegram, Feishu, or Infoflow |
| Paying recurring subscriptions for closed SSH clients while juggling separate K8s/DB tools | **Apache-2.0, local-first**: SSH/bastion, Dual-Pane SFTP, Kubernetes, read-only Database AI, and two-way MCP in one signed desktop workspace |

## Features (Current Stable Release v0.1.5)

- **Multi-tab terminal workspace** — local and remote terminals share tabs, right/down splits, drag-to-merge, scrollback search, session recovery, explicit tab rename dialog, and multi-terminal broadcast, plus built-in `aio` / `aiossh` control commands.
- **SSH and bastion hosts** — password, private key, Keychain, and SSH Agent auth, standard jump hosts and `relay-shell` fallback, plus JumpServer bastion asset sync; double-click any host to connect.
- **Agentless Host Agent** — embedded Codex CLI and Classic AI assistant run bounded read-only checks and approval-gated commands through the bound terminal; works across proxies and jump hosts without installing anything on remote servers.
- **Multi-Agent Session Hub** — tracks external coding-agent sessions from Codex, Claude Code, Google Antigravity, OpenCode, and Kimi Code in one inbox with live status, desktop notifications, transcript search/revision, and project file review.
- **IM Gateway remote control** — connect Telegram, Feishu, or Baidu Infoflow to select/create remote SSH or local terminals (`/sessions`, `/bind`, `/new`), drive interactive remote TUIs with `/key` (`down`, `enter`, `ctrl c`, etc.), attach to a remote host's embedded AI (`/ai`, `/switch t|c`), grab terminal PNG snapshots (`/screenshot`), and complete SSH password/OTP prompts in private chat (`/auth`).
- **Voice input** — dictate prompts in Classic AI or interactive terminal Codex with explicit manual review and submission before running anything.
- **Two-way MCP integration** — connect third-party MCP servers to extend AI tools, and export host SSH, managed AI sessions, and read-only database queries to external agents over MCP.
- **Kubernetes operations** — kubeconfig import, resource overview, pod logs & describe, isolated `kubectl` terminals, and a cluster agent command bar.
- **Database and DB AI** — connection management and SQL consoles for MySQL, PostgreSQL, Oracle, SQL Server, SQLite, and more; strictly read-only DB AI generates, explains, optimizes, and diagnoses SQL.
- **Security and privacy** — every stable installer is signed and published with SHA-256 checksums (Apple-notarized macOS DMG/ZIP, Authenticode-signed Windows installer, Linux AppImage/DEB); anonymous telemetry is opt-out and never collects terminal content, SSH credentials, or AI conversations.

## Live Remote-SSH & Feature Walkthroughs (Native English UI)

- 72-second Narrated English Flagship Tour: [Watch on YouTube](https://youtu.be/usjTGIHP0x0) · [Interactive Demos on aiopsterm.com](https://aiopsterm.com/)

**Right-Hand Embedded Codex Controlling a Real Remote SSH Host (`prod-api-01` HTTP 502 → Read-Only Diagnostics → Approved Fix → HTTP 200)**

![Embedded Codex controlling remote SSH host prod-api-01](https://aiopsterm.com/demos/en-US/01-remote-ssh-502-codex-repair.gif)

**Mobile IM Remote SSH Control: `/sessions` Host Bind + `/key` Interactive Remote TUI Navigation + `/ai` + `/screenshot`**

![Mobile IM remote SSH host control with /key TUI navigation and Embedded Codex](https://aiopsterm.com/demos/en-US/03-im-remote-host-key-and-codex.gif)

<details>
<summary><strong>Expand more native English workflow GIFs (Deep Multi-Fault 503 RCA / Split Remote SSH + Bound Codex / 5-Agent Inbox / K8s & Read-Only DB AI / Bastions, SFTP & Controlled MCP)</strong></summary>

<br />

**Deep Multi-Fault Remote Troubleshooting: Embedded Codex Uncovers Both Stale Dead-PID Lock & 30MB Debug Spool Trip over SSH (`503 → 200 healthy`)**

![Deep multi-fault remote worker troubleshooting over SSH](https://aiopsterm.com/demos/en-US/02-remote-worker-multifault-rca.gif)

**Split Remote SSH Terminals Paired Live with Actively Bound Right-Hand Embedded Codex & Quick Commands**

![Split remote SSH workspace with bound right-hand Embedded Codex](https://aiopsterm.com/demos/en-US/04-split-remote-terminals-with-codex.gif)

**Unified 5-Agent Coding Inbox, Full Transcript Editor & Live Project File Review**

![5-agent coding inbox and transcript editor](https://aiopsterm.com/demos/en-US/05-multi-agent-inbox-and-transcript.gif)

**Cross-Stack Infrastructure Ops: Kubernetes Workspace & Strictly Read-Only Database AI**

![Kubernetes workspace and read-only Database AI](https://aiopsterm.com/demos/en-US/06-kubernetes-and-readonly-db-ai.gif)

**Local-First Foundation: SSH Hosts/Bastions/Keys, Dual-Pane SFTP, Markdown Runbooks & Controlled MCP Export**

![Bastions, SFTP, runbook knowledge base, and controlled MCP export](https://aiopsterm.com/demos/en-US/07-assets-sftp-knowledge-and-mcp.gif)

</details>

## Download

- Website download page (global & China mirrors): [aiopsterm.com/download/](https://aiopsterm.com/download/) (macOS / Windows / Linux)
- GitHub Releases: [github.com/TangGee/aiopsterm/releases](https://github.com/TangGee/aiopsterm/releases)

Every stable release ships with `SHA256SUMS.txt` checksums. macOS packages (DMG/ZIP) are signed and notarized by Apple for Gatekeeper, and Windows installers are Authenticode-signed.

## Documentation

Complete documentation ships inside the desktop app and is also available on the [website docs](https://aiopsterm.com/docs/) or directly on GitHub:

- [Usage documentation index](docs/usage/index.md) · [v0.1.5 Release Notes](docs/usage/release-0.1.5.md) · [Changelog](CHANGELOG.md)
- [Installation and runtime dependencies](docs/usage/installation.md) · [Package verification](docs/usage/package-verification.md)
- [Bilingual task-oriented guide (17 guides)](docs/usage/best-practices/index.md)
- [Product tour and getting started](docs/usage/best-practices/en-US/01-getting-started.md)
- [Terminal and main workspace](docs/usage/best-practices/en-US/02-terminal-workspace.md)
- [Host Agent](docs/usage/best-practices/en-US/03-host-agent.md) · [Agents product sessions](docs/usage/best-practices/en-US/04-agents-product-sessions.md) · [AI session management](docs/usage/best-practices/en-US/05-ai-sessions.md)
- [IM Gateway (Feishu / Telegram / Infoflow)](docs/usage/im-gateway.md) · [Antigravity sessions](docs/usage/antigravity.md)
- [Quick Commands and macros](docs/usage/best-practices/en-US/06-quick-commands.md) · [Keyboard shortcuts and built-in commands](docs/usage/best-practices/en-US/07-shortcuts.md)
- [Kubernetes](docs/usage/best-practices/en-US/14-kubernetes.md) · [Database and DB AI](docs/usage/best-practices/en-US/15-database.md) · [Troubleshooting](docs/usage/best-practices/en-US/17-troubleshooting.md)

## Building From Source

Built with Electron, Vue 3, and TypeScript:

```bash
npm ci
npm run dev
npm run typecheck
npm test
```

Platform builds and release audits are documented in [development commands](docs/usage/development-commands.md) and [technical development notes](docs/technical/development.md).

## Contributing

Contributions, bug reports, and workflow improvements are welcome! Please read [CONTRIBUTING.md](CONTRIBUTING.md) for local setup, coding conventions, testing requirements, and pull request guidelines before submitting changes.

## Privacy

Anonymous telemetry is enabled by default and can be disabled anytime in Settings. Telemetry is limited to version, platform, architecture, launch, and feature-usage counts. It never collects terminal content, commands, paths, logs, SSH credentials, or AI conversation content.

## Community And Support

- Bug reports & feature requests: [GitHub Issues](https://github.com/TangGee/aiopsterm/issues)
- Live chat: [Discord Community](https://discord.gg/jbWEjKCm8w)
- Email support: support@aiopsterm.com
- Security reports: follow [SECURITY.md](SECURITY.md)

## License

aiopsterm-owned code is licensed under the [Apache License 2.0](LICENSE). Third-party attributions are listed in [NOTICE](NOTICE), and dependency licenses in [THIRD-PARTY-NOTICES.txt](THIRD-PARTY-NOTICES.txt).
