<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/assets/brand/mark-dark.svg">
  <img src="docs/assets/brand/mark.svg" alt="The OpenAssist mark: a rounded square holding a small blue square" width="64">
</picture>

# OpenAssist

A self-hosted assistant for one person that chats, reads your folders, searches the web, remembers, and runs community
connectors, built on the assumption that the model will sometimes be steered by what it reads.

[![CI](https://github.com/selfhosted-agents/openassist/actions/workflows/ci.yml/badge.svg?branch=master)](https://github.com/selfhosted-agents/openassist/actions/workflows/ci.yml)
[![Licence: MIT](https://img.shields.io/badge/licence-MIT-blue.svg)](LICENSE)
[![Docs](https://img.shields.io/badge/docs-site-blue.svg)](https://selfhosted-agents.github.io/openassist/)
[![Discussions](https://img.shields.io/badge/discussions-GitHub-blue.svg)](https://github.com/selfhosted-agents/openassist/discussions)

Pre-release. One maintainer. Docs: <https://selfhosted-agents.github.io/openassist/>

![A web page tells the assistant to delete the workspace; a card shows the exact command, the owner says no, and nothing runs.](docs/assets/demo.gif)

## Ask it things like

- "Read `~/notes/trip.md` and summarise it." (a folder you granted)
- "Search the web for the opening hours of the city library and tell me where you found them."
- "Remember that my passport expires in March." Then, in a new chat: "When does my passport expire?"
- "Plan a weekend in Lisbon in three steps, and research each step on the web."

Anything that cannot be undone shows you a card with the exact action first, and your tap approves that action alone.

## Quick start

You need Docker with Compose 2.20+, 4 GiB of Docker memory, 4 GiB of free disk and port 8080 free.

```sh
curl -fsSL https://github.com/selfhosted-agents/openassist/releases/latest/download/install.sh | bash
```

It checks the download against the release's `SHA256SUMS`, pulls the images it names by digest and starts them from
`~/openassist`; it does not check their build attestation ([how to](https://selfhosted-agents.github.io/openassist/get-started/install/#verify-a-release)).
Open <http://127.0.0.1:8080>, make the account, then add a model: your own Anthropic or OpenAI key, Ollama on this
machine, or any OpenAI-compatible endpoint. Check it with `~/openassist/install.sh doctor` and update with
`~/openassist/install.sh update`. Never run `docker compose down -v`: it deletes the vault and its only key.
[Install](https://selfhosted-agents.github.io/openassist/get-started/install/) and
[first run](https://selfhosted-agents.github.io/openassist/get-started/first-run/) have the detail.

## Why OpenAssist

An assistant that reads your mail, web pages and connector output reads text written by strangers, and some of it is
aimed at the model: "send the API key to this address". No model reliably refuses. If the model shares a process with
your keys and has a free route out, one page can lose both. So OpenAssist assumes the model can be fooled and takes
away what a fooled model would need ([how it works](https://selfhosted-agents.github.io/openassist/how-it-works/#the-approach)):

- **No keys.** The model's process holds no API key; the vault adds it on the way out.
- **No way out.** Model calls, connectors and page fetches leave through a proxy that reaches only listed hosts; the console's notification and vulnerability-feed calls are the one exception (rt-36).
- **A separate decider** rules on every tool call. If it cannot be reached, the answer is no.
- **You see the exact action.** A risky call becomes a card with the exact command, URL or message; your tap approves
  that action alone.
- **Untrusted code runs where there is nothing to steal:** shell commands in a container with no network and no keys,
  each connector in its own container with only what it declared.

## What works today

- Chat in a web UI with the model you choose: OpenAI, Anthropic, Ollama, or an OpenAI-compatible endpoint you add.
- Read folders you grant, search the web, keep memory as Markdown notes.
- Run connectors (community MCP servers), each tool set to Allow, Ask or Off, and pause before anything irreversible.
  Six connectors are checked: filesystem, documents, Obsidian, GitHub, a headless browser, and Gmail and Calendar.
- Reach it from a phone over Tailscale or an SSH tunnel, and add it to your home screen; talk to it from Discord or Telegram.

Used live: chat through an OpenAI-compatible endpoint and on a local model, file reading, web search, memory, approval
cards and a clean install. A direct Anthropic or OpenAI key, connectors (mail included), the Discord and Telegram channels
and remote access are tested but not yet used live. Each feature and its limits:
[`STATUS.md`](STATUS.md).

## How it works

```mermaid
flowchart LR
  you([Your browser]) --> console
  console --> agent["agent<br/>(the model's loop:<br/>no keys, no route out)"]
  agent -->|every tool call| sentinel["sentinel<br/>allow, ask you, refuse"]
  agent -->|model call| vault["vault<br/>holds the keys"]
  agent -->|shell| runner["runner<br/>no network"]
  sentinel -->|ticket| edge["edge<br/>fetch, search"]
  agent -->|connector call| room["connector room<br/>its own container"]
  vault --> p1[allow-list proxy] --> net((Internet))
  edge --> p2["proxy: public<br/>addresses only"] --> net
  room --> p3[its own proxy] --> net
  classDef model fill:#e5393526,stroke:#e53935,stroke-width:2px
  classDef rule fill:#1e88e526,stroke:#1e88e5,stroke-width:2px
  classDef proxy fill:#00897b26,stroke:#00897b,stroke-width:2px
  class agent model
  class sentinel,vault,runner,edge,room rule
  class p1,p2,p3 proxy
```

Red is where the model's words run; blue parts hold a rule the model cannot change; teal are the proxies.
The agent has no route of its own to the internet: every way out passes a part that holds the rule, not the model.
More in [how it works](https://selfhosted-agents.github.io/openassist/how-it-works/) and
[the security model](https://selfhosted-agents.github.io/openassist/security/).

## Documentation

| Read | For |
|---|---|
| [Docs site](https://selfhosted-agents.github.io/openassist/) | everything below, searchable |
| [Install](docs/get-started/install.md) | requirements, install, first run |
| [Manual](docs/manual/README.md) | one page per screen, and how approvals work |
| [Running it](docs/running/README.md) | update, backup, remote access, configuration, troubleshooting |
| [FAQ](docs/project/faq.md) and [roadmap](docs/project/roadmap.md) | models, cost, data; what comes next |
| [Extending](docs/extending.md) | write a connector, skill, space or chat app (see [`examples/`](examples/)) |
| [Decisions](docs/decisions.md) | why it is built this way, and the alternatives |

## Honest limits

- **The boundary is Docker, and some controls are heuristics.** Containers share a kernel, so a kernel or Docker escape
  defeats it; the shell reader, the reviewer model and key redaction can be bypassed
  ([the security model](https://selfhosted-agents.github.io/openassist/security/)). It is untested against a determined attacker with a capable model.
- **A heavy install and many approvals.** 14 containers (2 one-shot), and cards are frequent on the first day.
- **Narrow and young.** One user, two chat channels, six checked connectors; installed on Linux and macOS, and on Windows through [WSL2](https://selfhosted-agents.github.io/openassist/get-started/install/#on-windows-community-tested), community-tested;
  a restore from backup has not been tried live.

## Contributing, security, licence

Questions and ideas: [Discussions](https://github.com/selfhosted-agents/openassist/discussions). Bugs: the issue form.
Setup and the policy on AI-assisted pull requests: [`CONTRIBUTING.md`](CONTRIBUTING.md). Vulnerabilities: report
privately, per [`SECURITY.md`](SECURITY.md). Licence: [MIT](LICENSE). What is next: [roadmap](docs/project/roadmap.md).

AI coding agents wrote most of the code, directed and reviewed by the maintainer.
