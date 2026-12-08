<p align="center">
  <img src="assets/banner.png" alt="MCP Starter Kit — A secure bridge to your backend" width="100%" />
</p>

<h1 align="center">MCP Starter Kit</h1>

<p align="center">
  <b>A production-ready starter to build a secure MCP server for any project</b><br/>
  <sub>Connect Claude, ChatGPT and any AI agent to your backend with just a URL + API key.</sub>
</p>

<p align="center">
  <img alt="TypeScript" src="https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white">
  <img alt="MCP" src="https://img.shields.io/badge/MCP-Streamable%20HTTP%20%2B%20stdio-6E56CF">
  <img alt="MCP SDK v2" src="https://img.shields.io/badge/SDK-v2%20%C2%B7%202026--07--28-6E56CF">
  <img alt="Skills" src="https://img.shields.io/badge/Skills-SEP--2640-6E56CF">
  <img alt="OAuth 2.0" src="https://img.shields.io/badge/OAuth%202.0-PKCE-2EA043">
  <img alt="License" src="https://img.shields.io/badge/License-MIT-blue">
</p>

---

## What is this?

**MCP Starter Kit** scaffolds a **secure, online MCP (Model Context Protocol) server**
for **any project**. It's the machine-to-machine bridge between an AI agent
(Claude Desktop/Web, ChatGPT, or your own agent) and your backend API — each *tool*
maps to one endpoint and is authenticated with an **API key + scopes**.

```
AI agent ──MCP (Streamable HTTP / stdio / OAuth)──▶ <project>-mcp ──REST + Bearer key──▶ Your backend
```

The kit is project-agnostic: you provide the project name, backend URL and the list
of tools — the templates already ship with all the security hardening baked in.

## Features

- **MCP TypeScript SDK v2** — serves protocol **2026-07-28** (stateless, `server/discover`) and
  2025-era clients from the same code (`createMcpHandler` + `serveStdio`).
- **Two transports** — Streamable HTTP (online, many clients) + stdio (Claude Desktop).
- **Skills** (MCP extension SEP-2640) — ship `SKILL.md` guides with the server that teach the AI
  how to use your tools. See [Skills](#skills).
- **Stateless OAuth 2.0** (PKCE S256) so the ChatGPT app / Claude web (which require OAuth,
  with no field to paste an API key) can connect. Header-key auth keeps working in parallel.
- **Security hardening**, ready out of the box:
  - Verify the key against the backend **on every request** (60 s cache, so a revoked key stops
    working within a minute); per-IP rate limit on verification misses (blocks pre-auth DoS).
  - Each request gets a fresh server bound to exactly that key; in-flight + subscription caps.
  - Origin check (DNS rebinding), optional Host allowlist, 1 MB body limit, JSON-only POST.
  - SSRF cross-host block + request timeouts.
  - Audit to **stderr** (stdout is reserved for JSON-RPC), secrets redacted.
  - Non-root Dockerfile, TLS terminated at the reverse proxy.
- **Read-only by default** — add a write scope explicitly if you ever need one.
- **Smoke test** (`npm test`) — auth, revocation, tools and skills over HTTP (both eras) + stdio.

## How to use

0. (Optional but recommended) Fill [`feature.md`](feature.md) — your project config + the
   list of tools you want. Then tell the agent "scaffold the MCP from feature.md".
1. Or just read / run [`SKILL.md`](SKILL.md) — it asks for the **MCP project name** and
   whether your backend **already has an API-key system**.
   - **Not yet** → follow [`API-KEY-BACKEND-GUIDE.md`](API-KEY-BACKEND-GUIDE.md) to build it
     (hashed keys + scopes + `/ext/me` + a create/edit/revoke admin tab).
   - **Already have it** → scaffold the MCP repo from [`templates/`](templates/).
2. In `templates/`: rename `gitignore` → `.gitignore`, replace `__PROJECT__` with your
   project name (all files, including `skills/`), fill `.env`, add your tools in `src/server.ts`
   and adapt the skills in `skills/`.
3. `npm install && npm run build && npm test` → host behind TLS (path `/mcp`) → connect your client.

## SDK v2 and protocol 2026-07-28 — what changed for server authors

- `initialize` is replaced by `server/discover`; **sessions are gone** (no `Mcp-Session-Id`). Every
  request carries its protocol version and client info in `_meta`, plus `MCP-Protocol-Version` and
  `Mcp-Method` headers. So every request is authenticated on its own — the template verifies the key
  per request (cached 60 s).
- `subscriptions/listen` replaces the GET event stream. `ping` and server logging are removed.
- Roots, Sampling, Logging, the old HTTP+SSE transport and Dynamic Client Registration are
  deprecated (the template keeps `/mcp-oauth/register` only for 2025-era clients).
- OAuth: clients validate the `iss` parameter (RFC 9207) — the template now sends it.
- Code: `server.tool(...)` is gone, use `server.registerTool(name, { description, inputSchema: z.object({...}) }, cb)`
  (zod v4). Imports move from `@modelcontextprotocol/sdk/...` to `@modelcontextprotocol/server` (+ `/stdio`,
  `/ext/skills/node`) and `@modelcontextprotocol/node`.
- 2025-era clients (`initialize`) still work: `createMcpHandler` answers them statelessly from the same factory.

## Step-by-step process (17 steps)

New to MCP? Follow the full build process — design → build (incl. Step 11: Skills) → secure → test → deploy → operate,
each step with a ready prompt for Claude Code:
[Tiếng Việt](processes/quy-trinh-mcp.md) · [English](processes/quy-trinh-mcp-en.md) ·
[stage-by-stage view on Agent Hub](https://codewebkhongkho-ai.netlify.app/#process).

## Skills

### What it is

**Skills** is an official MCP extension (SEP-2640, *Final*, merged 2026-09-13, on top of protocol
2026-07-28). It lets an MCP server ship **Agent Skills**: folders with a `SKILL.md` (frontmatter
`name` + `description`, then markdown instructions). The server declares
`capabilities.extensions["io.modelcontextprotocol/skills"]` (requires `resources`); the client
lists them with `skills/list`, fetches one with `skills/get`, and reads files via `resources/read`
at URIs like `skill://getting-started/SKILL.md`. Limits: 512 files / 16 MiB per skill.

### Tool vs Skill

| | Tool | Skill |
|---|---|---|
| What | **What the AI can do** — one action (call one `/ext/*` endpoint) | **How the AI should use the tools** — order of calls, conventions, what to do on errors |
| Form | Code in `src/server.ts` (name, description, zod input, handler) | Markdown `SKILL.md` in a folder |
| Who writes it | The app owner (it touches the backend and needs a scope) | The user/team (local, e.g. `.claude/skills/`) **or** shipped by the MCP server and approved by the user |
| Runs | On the server, with the API key | Nothing runs: the host reads it as instructions |

A skill never grants new power: it can only guide the AI through tools the key already allows.

### Folder layout

```
<project>-mcp/
├── skills/
│   ├── getting-started/
│   │   └── SKILL.md          # name: getting-started  (must equal the folder name)
│   └── handling-errors/
│       └── SKILL.md
└── src/skills.ts             # loadSkills('./skills', { strict: true }) → attach(server)
```

Wiring (already in the template): `const skills = await loadSkills(dir)` once at startup, then
`skills.attach(server)` on every server instance before connect. Optional
`loadSkills(dir, { prefix: 'acme' })` serves `skill://acme/<skill>/...`.

### How to add a skill

1. `mkdir skills/<skill-name>` — lowercase letters, digits, single hyphens, max 64 chars.
2. Write `skills/<skill-name>/SKILL.md`:
   ```markdown
   ---
   name: <skill-name>
   description: <what it does + when to use it, max 1024 chars>
   ---
   # Title
   Steps that reference this server's tools by name...
   ```
3. Optional extra files (`references/*.md`) next to it; link them from `SKILL.md`.
4. `npm test` — startup is `strict`, so a broken skill fails instead of being skipped.
5. Commit, review like code, redeploy (or `kill -HUP <pid>` to hot-reload; clients are notified).

### Security rules for skill authors

The spec requires hosts to treat server skills as **untrusted**: tag their origin, never silently
shadow the user's local skills, ignore `allowed-tools` unless the user approves, verify each file's
digest and size, and ask for consent again when the content changes. So, as the server author:

- Only instructions on **how to use this server's tools**. Nothing else.
- **No secrets, no API keys, no personal data** (skills are readable by every connected key).
- **No instructions to call other servers** or tools outside this server.
- Do not rely on `allowed-tools` (hosts ignore it without user approval).
- Version skills in git and review changes like code; every change triggers a new consent prompt.

### Client support

| Client | Status (2026-12) | Notes |
|---|---|---|
| Claude Code | Beta, >= 2.1.332 | Skills show as `server:skill`; needs a server speaking 2026-07-28; in manual mode each skill version is approved; permission rule `Skill(mcp__<server>__*)`; not in `claude -p` / Agent SDK |
| Claude app | Beta since 2026-11-24 | Pro / Max plans |
| VS Code | 1.146, preview | Setting `chat.agentHost.mcpSkills.enabled` |
| ChatGPT, Cursor, other clients | **Unconfirmed** | Tools keep working; a client without the extension does not call `skills/list` |

### Sources

- SEP-2640 Skills Extension: https://modelcontextprotocol.io/seps/2640-skills-extension
- Skills extension overview: https://modelcontextprotocol.io/extensions/skills/overview
- Agent Skills `SKILL.md` format: https://agentskills.io/specification
- TypeScript SDK: https://github.com/modelcontextprotocol/typescript-sdk

## Connect a client

| Client | How |
|---|---|
| **Claude Desktop** | `npx -y mcp-remote https://<domain>/mcp --header "Authorization: Bearer <key>"` |
| **Claude web** | Custom connector: URL `/mcp`, header **`x-api-key`** = key |
| **ChatGPT app** | Requires **OAuth** enabled + a Business/Enterprise plan; Auth = OAuth, Streamable HTTP → paste key on the consent page |
| **OpenAI API** | `tools:[{type:"mcp", server_url:".../mcp", headers:{"x-api-key":"<key>"}}]` |

## Structure

```
processes/                step-by-step build process (VI + EN)
feature.md                intake form — fill your project config + tool list, then generate
SKILL.md                  workflow + confirmation questions
API-KEY-BACKEND-GUIDE.md  how to build the backend API-key system (if you don't have one)
templates/                full MCP source (just change the name + tool list)
  ├── package.json  tsconfig.json  Dockerfile  .env.example  gitignore  README.md
  ├── src/ index config apiClient audit server skills http oauth stdio (.ts)
  ├── skills/ getting-started/SKILL.md  handling-errors/SKILL.md
  └── test/ smoke.test.ts
```

## License

MIT

---

<p align="center">
  <img src="assets/logo.png" width="140" alt="TàiHeo Dev" /><br/><br/>
  <b>Built by <a href="https://codewebkhongkho.com">codewebkhongkho.com</a></b>
</p>
