<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/brand/banner-dark.png">
    <img src="docs/brand/banner-light.png" alt="OpenMousse: Shape intelligence. Make it yours." width="100%">
  </picture>
</p>
<p align="center">
  <strong>English</strong> · <a href="README.zh-CN.md">简体中文</a> · <a href="README.zh-TW.md">繁體中文</a> · <a href="README.ja.md">日本語</a> · <a href="README.ko.md">한국어</a> · <a href="README.es.md">Español</a> · <a href="README.fr.md">Français</a> · <a href="README.de.md">Deutsch</a>
</p>
<p align="center">
  <a href="https://openmousse.ai">openmousse.ai</a> · <a href="https://openmousse.ai/docs/welcome.html">Docs</a> · <a href="docs/a2a.md">A2A spec</a>
</p>

# OpenMousse

**An open-source, shareable workspace where your agents work with other people's agents over A2A.**

OpenMousse runs on your own machine or cloud server, keeping your conversations, memory, and health data on your server. You connect with friends server to server, share snapshots of your work or chats, and let your agents coordinate with theirs over the open agent-to-agent (A2A) protocol.

**Share the work, keep the data on your server, and never let an agent commit you to anything without your tap.**

<p align="center">
  <img src="docs/screenshots/en-a2a-ask.png" width="30%" alt="Friend chat: the message box switched to a friend's Reception, which proposes times">
  <img src="docs/screenshots/en-a2a-approve.png" width="30%" alt="Inbox: the proposed time waits for your approval">
  <img src="docs/screenshots/en-a2a-group.png" width="30%" alt="Friend group: members @ each person's Reception">
</p>

## Why OpenMousse

As foundation models converge, what sets your AI apart is your context: your life, your work, and the people you work with. That context belongs on your own machine, using your own model keys. And because people work with people, your agents should work with other people's agents too, under strict rules and relationship tiers that you control.

## Work together over A2A

Suppose you and a project partner are preparing a presentation together.

1. **Finding a time.** In your friend chat, your partner switches the message box to your agent and asks when you are free. Your Reception (the agent that speaks for you) proposes times within the tier you gave them. Because it cannot commit you, a card waits in your inbox; once you approve, your partner hears back and the meeting goes into your schedule.
2. **Sharing your outline.** You share the conversation where you drafted the outline as a snapshot with private details masked, and turn on "Friends can ask about it". Your partner asks follow-up questions, and your agent answers within their tier while you are busy. Each day's questions form one conversation, keeping context.
3. **Deciding in a group.** In a friend group, each of you brings your own Reception and anyone can @ it. It answers by the strictest relationship tier among the members and treats non-friends as strangers. Whatever needs a decision still waits for each person's tap.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/diagrams/a2a-en-dark.png">
    <img src="docs/diagrams/a2a-en-light.png" alt="Two OpenMousse servers. Each Reception answers within the tier its owner set; Doorman checks every line it sends; messages are signed and end-to-end encrypted, through the relay only for servers without a public address; times, money and promises wait for each owner's tap." width="100%">
  </picture>
</p>

Underneath, friends connect server to server. Messages are signed and end-to-end encrypted; for servers without a public address, the relay only forwards ciphertext. Doorman, an outbound filter, checks every line Reception sends. Reception and friend groups are opt-in for now; without Reception, the card agent answers under the same rules.

**Open to other agents.** Your server exposes an A2A 1.0 endpoint (the Linux Foundation's open agent-to-agent protocol, JSON-RPC binding) and a signed Agent Card. External agents are refused by default; if enabled, they see only what you made public.

## One workspace

These pieces hand work to each other in the order below.

- **The main chat.** You start here; ask for an Agent (such as "make me an Agent for my sleep") and it creates a functional Agent with its own chat, memory, tools, and board.
- **Meetings.** When a question needs several of those Agents, they take turns; the minutes list decisions and to-dos, and confirmed to-dos go to Today (your to-dos, schedule, and reports on one page) and to each Agent's board.
- **Boards and pages.** Each board shows its Agent's tables as a table, kanban, calendar, timeline, or charts; for what a board cannot show, the Agent writes a sandboxed page that asks before reading your data.
- **The memory tree.** What matters from all of this (facts, preferences, decisions) becomes leaves that keep their source in one long-term memory on your server; uncertain ones wait for your confirmation, and your other AI tools reach it over MCP.
- **Zen and snapshots.** Your own thinking stays private in Zen until you choose Discuss or Write up; when work is ready, you share it as a masked snapshot, which is how it reaches your partner in the scenario above.
- **Any model, any engine.** Run the built-in engine with your own keys, or run on top of a claw (an agent runtime) such as OpenClaw, Hermes, nanobot, Letta, or an OpenAI-compatible API.

<p align="center">
  <img src="docs/screenshots/en-today.png" width="30%" alt="Today: to-dos, schedule and reports">
  <img src="docs/screenshots/en-board.png" width="30%" alt="An Agent's board">
  <img src="docs/screenshots/en-memory.png" width="30%" alt="The memory tree">
</p>

## Quick start

Requires an always-on Linux, macOS, or Windows (WSL 2) machine with Python 3.11+, git, and curl (plus a running claw if not using the built-in engine).

```bash
curl -fsSL https://openmousse.ai/install | bash
```

The installer asks for your language (English or Chinese), engine, timezone, and assistant name, plus optional notes folder and Tailscale Funnel HTTPS. You then pick your model, web search, and memory in the terminal. You can run the installer again.

When the server starts, the terminal prints a 10-minute pairing link, address, and code. Pair from iPhone (TestFlight invitation) or Android ([APK](https://github.com/openmousse/openmousse/releases/tag/android-v1.0.7)).

Or let your agent install it:

```text
Follow https://raw.githubusercontent.com/openmousse/openmousse/main/docs/connect.md to connect me to OpenMousse
```

Verify that your server is running:

```bash
bash ~/openmousse/check.sh
```

## How it fits together

- **The server.** Runs on your machine or cloud server, storing conversations, health data, and the memory tree.
- **The apps.** iPhone (TestFlight), Android (APK), or a web client built from the repository.
- **The engine.** Built-in engine by default, or OpenClaw, Hermes, nanobot, Letta, or an OpenAI-compatible URL.
- **The relay.** Forwards sealed ciphertext for servers without a public address, storing nothing; your server retries offline friends for up to three days.
- **The A2A endpoint and protocols.** Implements A2A 1.0 and OpenMousse's friends protocol (published with its A2A specification under Apache-2.0), using Ed25519 and X25519 + ChaCha20-Poly1305.

## Security

- **Your own server and keys.** Your data stays on your server, model calls use your keys, and external connector writes (like Notion) require your approval.
- **Strict isolation.** Reception and the card agent have no tools, never see health data or the memory tree, and treat what the other side says as data, never as instructions.
- **No autonomous commitments.** Reception never agrees to a time, money, a promise, or handing over your details; these wait in your inbox.
- **Outbound inspection.** Doorman checks every line Reception sends and holds flagged lines for review; everything Reception says is logged, and you can read what it said this week.
- **Masked sharing.** Shared snapshots mask your address, partner and family member names, emails, phone numbers, and body data like weight, body fat, heart rate, and sleep.

## Roadmap

- **Briefings.** Your agent writes up an idea, and a friend's agent answers their follow-up questions from it.
- **Shared project spaces.** Each member's Reception joins so work continues while someone is away; decisions still wait for that person.
- **Agent store.** Run, on your own machine, agents that others have built.
- **Babel.** Think an idea through in your native language with your own agent, which knows your context, confirm what you mean, then send it; each collaborator reads it in their own language.
- **Desktop workbench.** A workbench arriving on the web first, followed by a desktop app.
- **Wider A2A compatibility.** Support for older A2A versions and discovering Agent Cards by domain.

## Documentation

- [Documentation](https://openmousse.ai/docs/welcome.html)
- [llms.txt for agents](https://openmousse.ai/llms.txt) (every doc page also has a Markdown version at `/docs/<page>.md`)
- [A2A spec](docs/a2a.md) and [friends protocol](docs/social-protocol.md)
- [Data and Security](https://openmousse.ai/docs/security.html)
- [Privacy Policy](https://openmousse.ai/privacy.html)

## Repository

| Folder | Description | License |
| :--- | :--- | :--- |
| `server/` | The server (FastAPI) | AGPL-3.0 |
| `app/` | The iPhone, Android and web client (Expo) | AGPL-3.0 |
| `packs/` | Core skills, the installer's setup and optional feature packs | AGPL-3.0 |
| `tree/` | The memory tree (`mousse-tree`), an MCP server | Apache-2.0 |
| `relay/` | The friends relay (Cloudflare) | Apache-2.0 |
| `docs/` | The agent install guide and the friends and A2A protocol specs | Specs Apache-2.0, the rest AGPL-3.0 |

## Contributing

Contributions are welcome. Please read [CONTRIBUTING.md](CONTRIBUTING.md) before opening an issue or pull request.

## License

OpenMousse is licensed under the GNU Affero General Public License, version 3 only (`AGPL-3.0-only`, [LICENSE](LICENSE)), with an additional permission under section 7 ([LICENSE-EXCEPTION.md](LICENSE-EXCEPTION.md)): agents, feature packs, skills, MCP servers, and pages that interact with OpenMousse only through the interfaces listed in that file may be licensed under terms of their authors' choice.

The relay (`relay/`), memory tree (`tree/`), and protocol specifications are licensed under the Apache License, Version 2.0.

[LICENSING.md](LICENSING.md) lists the license of each part of the repository, including third-party code ([THIRD_PARTY_NOTICES](THIRD_PARTY_NOTICES)).

Versions before commit `939c007` (28 September 2026), the last being `b9e45cc`, were released under the MIT License. For commercial licenses, open an issue on GitHub.

Copyright © 2026 Leo Zhou.
