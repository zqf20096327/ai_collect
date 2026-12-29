<div align="center">

# AI Space

**A space for agentic AI work.**

Every AI session is a node on a graph. You and your agents share the same space:<br>
create sessions, connect them, group them, give them roles and tools, and let them work together.

[![License: Apache 2.0](https://img.shields.io/badge/license-Apache%202.0-blue.svg)](LICENSE)
[![Node.js 20+](https://img.shields.io/badge/node-%3E%3D20-339933?logo=node.js&logoColor=white)](https://nodejs.org)
[![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6?logo=typescript&logoColor=white)](https://www.typescriptlang.org)
[![GitHub Copilot CLI](https://img.shields.io/badge/GitHub%20Copilot%20CLI-supported-000000?logo=githubcopilot&logoColor=white)](https://github.com/github/copilot-cli)
[![Claude Code](https://img.shields.io/badge/Claude%20Code-supported-D97757?logo=anthropic&logoColor=white)](https://docs.anthropic.com/en/docs/claude-code)
[![GitHub stars](https://img.shields.io/github/stars/tawfiknasser/AISpace?style=social)](https://github.com/tawfiknasser/AISpace/stargazers)

[Quick start](#quick-start) ·
[Features](#features) ·
[How it works](#how-it-works) ·
[Guide](docs/guide.md) ·
[Copilot plugin](copilot-plugin/README.md)

<br>

<img src="docs/screenshots/graph.png" alt="The AI Space graph: sessions, a plan document, containers, a group chat, a queue, a trigger and a boundary, with the Lead session's chat open" width="100%">

</div>

---

## Why AI Space?

Complex agentic work doesn't fit in one chat. You need a dynamic graph, the right
context, the right tools and skills, clear relationships between agents, and a
way to work together. AI Space gives you all of that in one place.

<table>
<tr>
<td width="33%" valign="top">

### For you *and* for AI

You shape the work on the graph. Agents can do the same through an API: start
workers, fork themselves, write documents and talk in group chats.

</td>
<td width="33%" valign="top">

### Made for complex work

Split a big task across agents, share only the context each one needs, review
the results, and keep sensitive data behind boundaries.

</td>
<td width="33%" valign="top">

### Built from simple parts

Sessions, links, containers, documents, group chats, queues, triggers,
databases, agents and plugins. Combine them into your own setup.

</td>
</tr>
</table>

## Quick start

```bash
git clone https://github.com/tawfiknasser/AISpace.git && cd AISpace
npm install && (cd server && npm install) && (cd client && npm install)
npm run dev
```

Open **http://localhost:5173**. The API runs on port `3001` and listens only on `127.0.0.1`.

<details>
<summary><b>Install as a global <code>aispace</code> command</b></summary>

<br>

```bash
npm run package                            # creates release/aispace-cli-<version>.tgz
npm install -g release/aispace-cli-<version>.tgz
aispace                                    # starts AI Space and opens your browser
```

Run `aispace --help` for options. The installed command keeps its data in `~/.aispace`
(set `CLI_MANAGER_DATA_DIR` to change it).

</details>

<details>
<summary><b>Add the GitHub Copilot plugin (optional)</b></summary>

<br>

```bash
copilot plugin marketplace add tawfiknasser/cli-manager
copilot plugin install ai-space@ai-space-marketplace
```

The plugin shows the graph inside GitHub Copilot. See [copilot-plugin/README.md](copilot-plugin/README.md).

</details>

### Requirements

| | |
|---|---|
| **Runtime** | Node.js 20 or newer |
| **AI CLI** | At least one on your `PATH`, picked per session:<br>• [GitHub Copilot CLI](https://github.com/github/copilot-cli) (`copilot`): supports everything<br>• [Claude Code](https://docs.anthropic.com/en/docs/claude-code) (`claude`): runs in a terminal on this computer. Background runs (agent flows, scheduled agents, workers, auto-replies to messages) and remote machines need Copilot CLI for now. |
| **Terminal** | macOS (Terminal.app) or Windows (Windows Terminal) to open session terminals |

## Features

| | Feature | What you get |
|:-:|---|---|
| 🔗 | **Context links** | Share a summary, the full history, or a worktree between sessions. Add your own semantic relationship with a name and instructions, or block sharing with a boundary. |
| 📦 | **Containers** | Group sessions to share context, skills, agents or memory. |
| 🌿 | **Forks and timeline** | Fork a session from any point in its conversation, and replay how the space grew. |
| 🤖 | **Agents and plugins** | Give a session a role, agents and Copilot plugins. |
| 💬 | **Teamwork** | Messages between sessions, group chats, and agent teams with a lead and teammates. |
| ⚡ | **Automation** | Agent flows, scheduled agents, queues, triggers and hooks (webhooks, file changes, new GitHub PRs, command output). |
| 📝 | **Documents** | Markdown nodes on the graph that people and agents can edit and review line by line. |
| 🔌 | **Agent API** | Sessions read their context and change the graph through a token-scoped API and the skills in [`.github/skills`](.github/skills). |
| 🌌 | **2D and 3D map** | The same space as a 2D canvas or a 3D view, with a timeline to replay changes. |
| 🖥️ | **Remote machines** | Run workers on other connected machines or GitHub Codespaces. |

<p align="center">
  <img src="docs/screenshots/agentic-pattern.png" alt="The Review panel (voting) agentic pattern: one agent collects the change, three reviewers check it in parallel, and a judge gives the verdict, run as an Agent Flow" width="100%">
  <br>
  <sub><i>The “Review panel (voting)” pattern: one agent collects the change, three reviewers check it in parallel, and a judge gives the verdict.</i></sub>
</p>

<p align="center">
  <img src="docs/screenshots/document-review.png" alt="Reviewing a document: comment on any line, the AI answers in the thread, and you keep the discussion going" width="100%">
  <br>
  <sub><i>Document review: comment on any line, the AI answers in the thread, and you keep the discussion going.</i></sub>
</p>

## How it works

AI Space doesn't wrap or replace your AI CLI. It runs real sessions, reads their
own session data, and gives each one generated instructions, a scoped token and
the context its links allow.

```mermaid
flowchart LR
    You([You]) --> UI[AI Space UI<br/>React · 2D / 3D graph]
    UI <--> Server[AI Space server<br/>Node.js · Express · SQLite]
    Server -- instructions + token --> S1[Copilot CLI session]
    Server -- instructions + token --> S2[Claude Code session]
    S1 -- Agent API + skills --> Server
    S2 -- Agent API + skills --> Server
    S1 <-. context links .-> S2
```

1. **Create sessions** on the graph and give each one a role, tools and skills.
2. **Connect them** with links, containers and boundaries to decide who sees what.
3. **Let them work**: agents message each other, spin up workers, post to group
   chats and write documents, while you watch and steer from the map.

## Security

- The server binds to `127.0.0.1` and every control route requires a random,
  process-local capability. Remote listening is opt-in and fail-closed.
- Each session gets its own token. A session may read another session's
  transcript only through a link or a shared container; anything else is `403`.

Read the full [security model](docs/guide.md#security-model), including its
deliberate limits.

## Documentation

| Topic | Link |
|---|---|
| Full feature guide | [docs/guide.md](docs/guide.md) |
| Agent Flow mode | [docs/guide.md#agent-flow-mode](docs/guide.md#agent-flow-mode) |
| How context sharing works | [docs/guide.md#how-context-sharing-works](docs/guide.md#how-context-sharing-works) |
| API reference | [docs/guide.md#api](docs/guide.md#api) |
| Architecture | [docs/guide.md#architecture](docs/guide.md#architecture) |
| Copilot plugin | [copilot-plugin/README.md](copilot-plugin/README.md) |

## Development

```bash
npm run dev            # server and client with hot reload
npm run build          # production build
npm test               # server and client tests
npm run test:plugin    # Copilot plugin tests
```

**Stack:** React, TypeScript, Vite, React Flow and three.js on the client;
Node.js, Express, WebSocket and SQLite on the server.

## Contributing

Issues and pull requests are welcome. Please run `npm test` before opening a pull
request, and update [docs/guide.md](docs/guide.md) when you change behavior.

## License

Released under the [Apache License 2.0](LICENSE).

<div align="center">
<br>

If AI Space helps you, consider giving it a ⭐

</div>
