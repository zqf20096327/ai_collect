<!--
SPDX-FileCopyrightText: 2026 Siemens
SPDX-License-Identifier: MIT
-->

<h1 align="center">Polarion MCP Server</h1>

<p align="center">
<b>The official Model Context Protocol (MCP) server for Siemens Polarion ALM. It is built into Polarion and gives your AI assistants and agents secure access to requirements, tests, LiveDocs, plans and traceability, with your own Polarion permissions.</b>
</p>

<p align="center">
<a href="https://github.com/siemens/polarion-mcp-server"><img src="https://img.shields.io/badge/Official-Siemens_Polarion-009999" alt="Official Siemens Polarion"></a>
<a href="https://modelcontextprotocol.io"><img src="https://img.shields.io/badge/Model_Context_Protocol-compatible-000000?logo=modelcontextprotocol&logoColor=white" alt="Model Context Protocol compatible"></a>
<a href="#before-you-start"><img src="https://img.shields.io/badge/Polarion-2612_or_later-009999" alt="Polarion 2612 or later"></a>
<a href="#how-it-works"><img src="https://img.shields.io/badge/Transport-Streamable_HTTP-2EBC4F" alt="Transport: Streamable HTTP"></a>
<a href="#how-it-works"><img src="https://img.shields.io/badge/Auth-Personal_access_token-2EBC4F" alt="Auth: personal access token"></a>
<a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-009999" alt="License: MIT"></a>
</p>

<p align="center">
<a href="#quick-start"><b>Quick start</b></a> ·
<a href="docs/installation-guides/README.md"><b>Client guides</b></a> ·
<a href="#what-the-server-can-do"><b>Tools</b></a> ·
<a href="#admin-notes"><b>Admin notes</b></a> ·
<a href="https://docs.sw.siemens.com/en-US/doc/230235217/PL20260609990343258.polarion_help_sc.vhb0395745403420/ect6483442721433"><b>Documentation</b></a>
</p>

---

The **official Polarion MCP server** ships with Polarion 2612 and later. It runs inside your Polarion server, so there is nothing extra to install, host or maintain. Once an administrator switches it on, any MCP-compatible AI assistant or agent can work with your Polarion data in real time. Every call goes through the Polarion REST API as the connected user, so roles, permissions, workflow rules and history apply as usual.

With the Polarion MCP server you can:

* **Ask about your project** in plain language: coverage, open items, what changed, who owns what.
* **Create and update** Work Items, links, LiveDocs content, comments and test cases from a conversation.
* **Trace across the lifecycle** from requirements to design, tests and results.
* **Automate routine work**, like turning a customer email or meeting notes into linked requirements and tests.

> [!NOTE]
> This repository holds documentation and configuration examples only. The server itself is part of Polarion; product questions and issues go through [Siemens Support](https://support.sw.siemens.com).

## Quick start

1. **Enable the server (administrator).** Add both properties to `polarion.properties` and restart Polarion:

   ```properties
   com.siemens.polarion.rest.enabled=true
   com.siemens.polarion.mcp.enabled=true
   ```

2. **Create a personal access token.** In Polarion, open your user menu and create a personal access token.

3. **Connect your AI client** to `https://<your-polarion-server>/polarion/mcp/` with the header `Authorization: Bearer <your token>`:

   | Client | Command or configuration | Guide |
   | --- | --- | --- |
   | VS Code (GitHub Copilot) | `.vscode/mcp.json` with a token prompt | [VS Code](docs/installation-guides/install-vscode.md) |
   | GitHub Copilot CLI | `/mcp add`, type HTTP | [Copilot CLI](docs/installation-guides/install-copilot-cli.md) |
   | Claude Code | `claude mcp add --transport http polarion <url> --header "Authorization: Bearer $POLARION_TOKEN"` | [Claude](docs/installation-guides/install-claude.md) |
   | Claude Desktop | Local proxy `mcp-remote` in `claude_desktop_config.json` | [Claude](docs/installation-guides/install-claude.md#claude-desktop) |
   | Cursor | `~/.cursor/mcp.json` with `url` and `headers` | [Cursor](docs/installation-guides/install-cursor.md) |
   | OpenAI Codex | `codex mcp add polarion --url <url> --bearer-token-env-var POLARION_TOKEN` | [Codex](docs/installation-guides/install-codex.md) |
   | Gemini CLI | `~/.gemini/settings.json` with `httpUrl` and `headers` | [Gemini CLI](docs/installation-guides/install-gemini-cli.md) |
   | OpenCode | `opencode.json` with a `remote` server and `headers` | [OpenCode](docs/installation-guides/install-opencode.md) |
   | Windsurf | `mcp_config.json` with `serverUrl` and `headers` | [Windsurf](docs/installation-guides/install-windsurf.md) |
   | Any other MCP client | Streamable HTTP URL plus `Authorization` header | [Other clients](docs/installation-guides/install-other-clients.md) |

4. **Ask your first question**, for example: *"Which requirements in project X have no linked test case?"*

### Let your agent do the setup

Most AI coding agents can configure the server themselves. Set `POLARION_TOKEN` in your environment, then paste this prompt into your agent:

```text
Add the official Polarion MCP server to your MCP configuration.
Server URL: https://<your-polarion-server>/polarion/mcp/ (Streamable HTTP)
Authentication: header "Authorization: Bearer <token>", read the token from the
POLARION_TOKEN environment variable and never write it into a file in this repository.
Follow https://github.com/siemens/polarion-mcp-server for my client, then list the
Polarion projects I can access to confirm the connection.
```

## Contents

* [Quick start](#quick-start)
* [Before you start](#before-you-start)
* [What the server can do](#what-the-server-can-do)
* [Example workflows](#example-workflows)
* [Tips](#tips)
* [How it works](#how-it-works)
* [Admin notes](#admin-notes)
* [Troubleshooting](#troubleshooting)
* [Security](#security)
* [Support and feedback](#support-and-feedback)
* [License](#license)

---

## Before you start

* **Polarion 2612 or later**, with the REST API enabled
* The MCP server **enabled by an administrator** (it is off by default)
* A **personal access token** for your Polarion user
* An **MCP client that supports Streamable HTTP and custom headers**. Clients that only connect through a web connector UI without custom headers can't connect yet; use a local proxy such as [`mcp-remote`](https://www.npmjs.com/package/mcp-remote) where the client supports local servers.

## What the server can do

About 30 tools, grouped by area. What a tool may read or change is always limited by the connected user's Polarion permissions.

| Area | What the assistant can do |
| --- | --- |
| **Projects and users** | List projects, read the current user, check server health |
| **Work Items** | Search, read, create and update Work Items; read work records |
| **Links and traceability** | Read linked items, create links and back links, create external links |
| **LiveDocs** | Read, create and update documents, work with document parts, branch documents |
| **Comments and attachments** | Read and add comments on Work Items, LiveDocs and test runs; manage attachments |
| **Testing** | Read and create test runs, test records and test steps |
| **Plans and collections** | Read, create and update plans; create and update collections |
| **Metadata** | Enumerations, custom fields, field metadata, revisions, jobs |

> [!NOTE]
> The exact tool list depends on your Polarion version. Your client shows the tools the server offers after it connects.

## Example workflows

### Requirements

* **Gap check:** "Here is a customer email. Which of these asks do our requirements in project X already cover?"
* **Create and link:** "Add the two missing requirements to the specification and link them to the related system requirements."
* **Review:** "Go through chapter 3 of the specification. Which requirements are vague or not testable? Leave a review comment on each."

### Testing

* **Coverage:** "Which Must Have requirements have no test case, and which of their tests failed in the last test run?"
* **Draft tests:** "Draft test cases with steps for DP-550 and DP-551."

### Change and compliance

* **Impact analysis:** "The threshold in DP-550 changes from 0.3 to 0.25. Which requirements, design items and test cases are affected?"
* **Audit preparation:** "List all safety requirements that changed since the last baseline, with who changed them."

### Across your toolchain

* With CI or an issue tracker also connected: "Nightly build 1287 failed. Which test cases and requirements does the failing test cover, and who owns them?"

> [!NOTE]
> Assistants usually ask for approval before a tool changes data. Every change is made as you and recorded in the Polarion history.

## Tips

### Set defaults for your agent

Add a section like this to your [AGENTS.md](https://agents.md/) (or your client's instructions file) to save discovery calls and keep answers focused:

```md
## Polarion MCP

When using the polarion MCP server:
- Use Polarion project ID = YOURPROJECT unless I name another project.
- Search with a limit of 20 results and ask before fetching more.
- Create new Work Items in status Draft and show me what you created.
```

### Keep tokens out of files

Read the token from an environment variable or let your client prompt for it. Each guide in [docs/installation-guides](docs/installation-guides/README.md) shows the secure option for that client.

## How it works

```text
AI client ──Streamable HTTP──▶ https://<your-polarion-server>/polarion/mcp/
  Authorization: Bearer <token>        │
                                       ▼
                         Polarion REST API, as the connected user
                         (permissions, workflow, history, audit trail)
```

* **Endpoint:** `https://<your-polarion-server>/polarion/mcp/`
* **Transport:** Streamable HTTP
* **Authentication:** Polarion personal access token in the `Authorization: Bearer` header
* **Permissions:** the server calls the Polarion REST API with the user's identity, so it can't see or change anything the user couldn't

## Admin notes

* **Enable or disable:** set `com.siemens.polarion.mcp.enabled` in `polarion.properties` and restart Polarion. The REST API must be enabled too. See [Enable the server](docs/enable.md).
* **Check it is running:** `curl -i https://<your-polarion-server>/polarion/mcp/` returns `401 Unauthorized` without a token.
* **Control access:** access follows Polarion roles and project permissions. Users can revoke their personal access tokens at any time.
* **Traceability:** all changes go through Polarion's workflow, history and audit trail.
* **Licensing:** running the server in production, or any agentic access to Polarion APIs in production, requires a dedicated agentic access license from early 2027. Contact your Siemens representative.

## Troubleshooting

| Symptom | Likely cause |
| --- | --- |
| `404` on `/polarion/mcp/` | Polarion older than 2612, or not restarted after enabling |
| Page says the server is disabled | `com.siemens.polarion.mcp.enabled` is missing or `false` |
| `401 Unauthorized` | Missing, expired or revoked personal access token, or the header isn't sent |
| Tools return permission errors | The user lacks the Polarion permission for that action, which is expected |
| Client can't connect at all | The client doesn't support Streamable HTTP or custom headers; see [Other clients](docs/installation-guides/install-other-clients.md) |

## Security

* The server is **off by default**.
* Users connect with **their own personal access token** and see only what they may see.
* Data goes only to the AI client the user connected. Use an assistant your company has approved for engineering data.
* Never commit tokens to version control.

To report a vulnerability, see [SECURITY.md](SECURITY.md).

## Support and feedback

* **Product support:** [Siemens Support Center](https://support.sw.siemens.com)
* **Documentation:** [Polarion MCP server setup](https://docs.sw.siemens.com/en-US/doc/230235217/PL20260609990343258.polarion_help_sc.vhb0395745403420/ect6483442721433)
* **What's new:** [Polarion ALM 2612 – What's New and Noteworthy](https://blogs.sw.siemens.com/polarion/polarion-alm-2612-whats-new-and-noteworthy/)
* **Community:** [Polarion community](https://community.plm.automation.siemens.com/t5/Polarion/ct-p/Polarion)
* **This repository:** improvements to the guides are welcome, see [CONTRIBUTING.md](CONTRIBUTING.md).

## License

Copyright (C) Siemens 2026. The documentation and examples in this repository are licensed under the [MIT License](LICENSE). Polarion is licensed separately under your Siemens agreement.

Polarion is a trademark or registered trademark of Siemens Industry Software Inc. or its subsidiaries. Other names may be trademarks of their respective owners.
