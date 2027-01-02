<div align="center">

<a href="https://paddockai.dev">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/logo/dark.svg">
    <img alt="Paddock" src="docs/logo/light.svg" width="260">
  </picture>
</a>

### The open-source platform for building self-improving, always-on agents at scale.

Run Claude Code, Codex or Pi as long-lived agents, each with its own sandbox, memory and git history.<br>
They wake on any event, work for days, and rewrite their own playbook as they go.

[![License](https://img.shields.io/badge/license-AGPL--3.0%20%7C%20Apache--2.0-2F5BFF)](#license)
[![Release](https://img.shields.io/github/v/release/wenfengwang/paddock?color=2F5BFF)](https://github.com/wenfengwang/paddock/releases)
[![npm](https://img.shields.io/npm/v/@paddockai/server?label=%40paddockai%2Fserver&color=2F5BFF)](https://www.npmjs.com/package/@paddockai/server)
[![Go Reference](https://pkg.go.dev/badge/go.paddockai.dev/paddock.svg)](https://pkg.go.dev/go.paddockai.dev/paddock)

**[Docs](https://docs.paddockai.dev)** · **[Quickstart](https://docs.paddockai.dev/quickstart)** · **[Website](https://paddockai.dev)**

<img alt="A terminal: paddock server start, a new agent, a message telling it to sign every answer, and the agent committing that rule to its own .paddock folder, shown in git log" src=".github/images/demo.gif" width="860">

</div>

## Why Paddock

- **Self-improving.** An agent is a git repository, its `.paddock` folder. Tell it something once and it edits its own instructions, skills, tools and triggers, and commits. Paddock checks every commit, applies it live, and rolls back a version that does not start.
- **Always-on.** A GitHub webhook, a Slack message, an alert, a cron schedule or your own backend wakes it. It sleeps when idle, works for days, and recovers from crashes without losing a message.
- **At scale.** Stamp out fleets of agents from versioned templates, each in its own sandbox. Drive them from your backend with the SDKs or the HTTP API, and stream every session into your own UI.

> ⭐ **Building agents that should run while you sleep?** [Star Paddock](https://github.com/wenfengwang/paddock) to follow the project and help other builders find it.

## Install

```bash
curl -fsSL https://paddockai.dev/install | sh
paddock server start
```

One binary runs the whole server on macOS or Linux: no Docker, no account. The [Quickstart](#quickstart) takes it from here to a working agent.

## What it looks like

Your backend starts a session, sends the first message, and streams every reply until the agent is done:

```ts
// hello.mjs
import { Paddock } from "@paddockai/server";

const paddock = new Paddock();
const { session } = await paddock.agent(process.argv[2]).sessions.create({
  message: { text: "Write and run a hello script" },
});

for await (const update of paddock.session(session.id).watch()) {
  if (update.kind === "item" && update.item.state === "complete" && update.item.message?.kind === "assistant.text") {
    console.log(update.item.message.text);
  }
  if (update.kind === "turn" && update.turn.threadId === "main" && update.turn.endedAt) break;
}
```

```console
$ node hello.mjs AGENT_ID
I wrote `hello.sh` in the workspace and ran it. It printed `Hello, world!`.
```

The same session streams to the browser with the [client SDK and React hooks](https://docs.paddockai.dev/frontend-sdk/overview).

## Paddock vs. the alternatives

| | **Paddock** | Claude Code on your laptop | Agent frameworks |
|---|---|---|---|
| Works while you are away | ✅ Webhooks, Slack, alerts and schedules wake it | ❌ Stops when you close the lid | 🛠️ You build the server, queue and scheduler |
| Its own sandbox | ✅ Per agent: E2B, InstaBox or your machines over SSH | ❌ Runs as you, on your machine | 🛠️ You wire one up |
| Survives crashes and restarts | ✅ Picks up where it left off, no message lost | ❌ A crash or a reboot ends the run | 🛠️ You build recovery |
| Improves itself, safely | ✅ Versioned in git, checked on commit, rolled back when broken | ⚠️ Edits its memory file, with no checks or rollback | ❌ Your code changes, not the agent |
| The best coding agents | ✅ Claude Code, Codex and Pi, unmodified | ✅ Claude Code | ❌ You rebuild the agent loop |
| Many agents | ✅ Versioned templates, SDKs and an HTTP API | ❌ One terminal at a time | 🛠️ You build the control plane |
| A live UI in your app | ✅ Client SDK and React hooks | ❌ A terminal | 🛠️ You build the streaming |

## Quickstart

You need macOS or Linux, Node.js 22.19 or later, Git 2.38 or later, `jq`, and an Anthropic API key in `ANTHROPIC_API_KEY`.

**1. Install and start Paddock**, as in [Install](#install).

**2. Add your model key.** It is stored on the server:

```bash
paddock model-providers create anthropic --local \
  --protocols anthropic --models claude-sonnet-5-5 --api-key-env ANTHROPIC_API_KEY
```

**3. Create an agent** from the [basic template](examples/basic), or from any directory on GitHub with a `paddock.yaml`:

```bash
paddock agents create --local \
  --url https://github.com/wenfengwang/paddock/tree/main/examples/basic
```

**4. Use it from your code.** Save [the program above](#what-it-looks-like) as `hello.mjs` and run it with the agent ID that the last command printed:

```bash
npm install @paddockai/server
export PADDOCK_BASE_URL=http://127.0.0.1:8080
export PADDOCK_CREDENTIAL=$(jq -r .credential ~/.config/paddock/server/credentials)
node hello.mjs AGENT_ID
```

> [!WARNING]
> The local server has no sandbox: agents run as you, on your machine, and can use what you are logged in to. To isolate them, add a [sandbox provider](https://docs.paddockai.dev/guides/sandbox-providers).

**Make it yours.** Write your own [template](https://docs.paddockai.dev/guides/templates), publish versions of it, and create as many agents from it as you need. The CLI is only one way in: your backend creates and manages templates, agents and sessions with the [server SDK](https://docs.paddockai.dev/server-sdk/overview) or the [HTTP API](https://docs.paddockai.dev/api-reference/introduction), and your frontend shows a session with the [React hooks](https://docs.paddockai.dev/react-quickstart).

## Self-improving

**The `.paddock` folder is the agent, and it is a git repository.** It sits in the agent's own home directory and declares what the agent should be:

```text
~/.paddock/
├── AGENTS.md       how it works: its standing instructions
├── skills/         what it knows how to do, step by step
├── inbox/          what wakes it: webhooks and schedules
└── paddock.yaml    its model, its tools (MCP servers, plugins) and its settings
```

**Paddock reconciles the agent with that folder.** On every commit it checks the new version and makes the running agent match it: a new file in `inbox/`, listed in `paddock.yaml`, gets its webhook address, and a new MCP server is there from the next turn. So an agent improves itself by editing files, and nothing has to be redeployed.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset=".github/images/self-improving-dark.svg">
  <img alt="You tell the agent something once. It edits its .paddock folder and commits. Paddock checks the commit, applies it and goes back if the new version does not start. Every conversation follows, and the loop goes on." src=".github/images/self-improving-light.svg">
</picture>

- **It gives itself tools.** Ask for an MCP server, a plugin or a skill, and it adds it. You supply the keys and logins that a tool needs.
- **A broken version is taken back.** If a new version does not start, the last good one runs again and the agent is told why.
- **You can see and undo everything.** `git log` shows what changed, and `git revert` takes it back.
- **You decide how far it goes.** Commit to the folder from your own code, or turn the agent's own changes off.

What the agent learns about people and projects goes into its [memory](https://docs.paddockai.dev/patterns/memory), which every conversation shares and which needs no commit. See [the agent's directory](https://docs.paddockai.dev/guides/agent-directory) for every file and field.

## Features

- **[Long-running sessions](https://docs.paddockai.dev/guides/agents-and-sessions).** Steer a running turn or queue the next message at any time.
- **[Webhooks and schedules](https://docs.paddockai.dev/guides/inbox).** A small TypeScript function turns an event into a message for the right session.
- **[Memory](https://docs.paddockai.dev/patterns/memory).** What one session learns, every later session knows.
- **Your choice of agent.** [Claude Code](https://docs.paddockai.dev/harnesses/claude-code), [Codex](https://docs.paddockai.dev/harnesses/codex) and [Pi](https://docs.paddockai.dev/harnesses/pi), unmodified, with [models](https://docs.paddockai.dev/guides/models) from Anthropic, OpenAI or any endpoint with one of their APIs.
- **[Your choice of sandbox](https://docs.paddockai.dev/guides/sandbox-providers).** E2B, InstaBox, or your own machine over SSH.
- **[Live UI](https://docs.paddockai.dev/frontend-sdk/overview).** Stream sessions to the browser with a client SDK and React hooks.

## Installation

**CLI and local server**, for macOS and Linux:

```bash
curl -fsSL https://paddockai.dev/install | sh
```

**Server in Docker**, with its data in a volume:

```bash
docker run -d --name paddock -p 127.0.0.1:8080:8080 -v paddock:/var/lib/paddock paddockai/paddock
```

**SDKs:**

| | Install |
|---|---|
| TypeScript, backend | `npm install @paddockai/server` |
| TypeScript, browser | `npm install @paddockai/client` |
| React | `npm install @paddockai/react @paddockai/react-dom` |
| Go | `go get go.paddockai.dev/paddock` |

To configure a deployment, see [Server configuration](https://docs.paddockai.dev/platform/server-configuration).

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md). Report vulnerabilities as described in [SECURITY.md](SECURITY.md).

## License

- **Apache 2.0:** [`sdk/`](sdk/), [`agentsdk/`](agentsdk/), [`harness/`](harness/) and [`examples/`](examples/). You can use them in closed-source products.
- **AGPL v3:** everything else, including the server, the `paddockd` daemon and the CLI. If you modify it and offer it to users over a network, you must offer them your modified source.

[LICENSE](LICENSE) has the exact terms. The Paddock name and logo are covered by the [trademark policy](TRADEMARK.md).

⭐ **Like where this is going? [Star Paddock on GitHub](https://github.com/wenfengwang/paddock)**: it is the fastest way to follow each release and to tell us what to build next.
