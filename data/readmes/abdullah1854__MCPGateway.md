# MCP Gateway

[![MIT license](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
[![Node.js 20 or newer](https://img.shields.io/badge/node-%3E%3D20-339933?logo=node.js&logoColor=white)](https://nodejs.org/)
[![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![MCP Gateway on LobeHub](https://lobehub.com/badge/mcp/abdullah1854-mcpgateway)](https://lobehub.com/mcp/abdullah1854-mcpgateway)

Connect your AI clients to **one Model Context Protocol (MCP) endpoint**. Configure each server once and share its tools across your editors and coding assistants.

An assistant can search for GitHub and Jira tools, find open issues labeled `bug`, and prepare a ticket for each. Run those steps in one script and return just the matching titles.

## Quick Links

[Quick start](#quick-start-in-3-commands) · [Clients](#supported-mcp-clients) · [Guides](#guides) · [Benchmarks](benchmarks/README.md) · [Issues](https://github.com/abdullah1854/MCPGateway/issues)

## Quick Start in 3 Commands

Install **Node.js 20+** and **Git**, then run the following in a terminal.

```sh
git clone https://github.com/abdullah1854/MCPGateway.git
cd MCPGateway
npm ci && npm run dev
```

1. In the [dashboard](http://localhost:3010/dashboard), choose [**Add your first server**](guides/servers.md#add-your-first-server). If the browser didn't open, run `npm run dashboard` in a second terminal from the same folder.
2. Connect your client to `http://localhost:3010/mcp` using Streamable HTTP.
3. [Make your first tool call](guides/servers.md#make-your-first-tool-call). If the catalog is empty, run [`npm run doctor`](guides/doctor.md).

> [!IMPORTANT]
> The default setup is for a trusted, single-user computer. The dashboard uses a private browser session, but local MCP calls require no sign-in. [Configure authentication](guides/operations.md#authentication) before sharing the gateway.

## Supported MCP Clients

[Claude Code](guides/clients.md#claude-code) · [Claude Desktop](guides/clients.md#claude-desktop) · [Codex](guides/clients.md#codex) · [Cursor](guides/clients.md#cursor) · [VS Code](guides/clients.md#vs-code)

## Dashboard

Manage connections, inspect tool descriptions, and enable or disable individual tools. The example below uses six simulated servers. A new installation starts empty.

![Servers and Tools search for issue, with jira selected and its five issue tools expanded](screenshots/gateway-tool-discovery.png)

## Guides

| I want to… | Start here |
| --- | --- |
| Diagnose a connection or missing tools | [Connection doctor](guides/doctor.md) |
| Understand routing, sessions and storage | [Architecture](guides/architecture.md) |
| Connect a local process or remote MCP server | [Server configuration](guides/servers.md) |
| Search tools, select fields, or run a script | [Tool usage and skills](guides/tools.md) |
| Look up routes and request formats | [HTTP API](guides/api.md) |
| Configure access, Docker, or background startup | [Deployment and operations](guides/operations.md) |
| Check performance on a 441-tool test fleet | [Reproduce the benchmark](benchmarks/README.md) |

## Contributing

See the [contribution guide](CONTRIBUTING.md) for development and testing. Follow the [security policy](SECURITY.md) to report a vulnerability privately.

[MIT license](LICENSE) · [Code of conduct](CODE_OF_CONDUCT.md)
