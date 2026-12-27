<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/assets/neuroplex-hero-dark.svg">
    <img src="docs/assets/neuroplex-hero-light.svg" alt="Neuroplex: a plug-and-play brain for your AI" width="100%">
  </picture>
</p>

<p align="center">
  <a href="https://neuroplex.dev"><img src="https://img.shields.io/badge/website-neuroplex.dev-8B5CF6?style=flat&logo=googlechrome&logoColor=white" alt="Website"></a>
  <a href="https://docs.neuroplex.dev"><img src="https://img.shields.io/badge/docs-read-8B5CF6?style=flat&logo=readthedocs&logoColor=white" alt="Documentation"></a>
  <a href="https://www.npmjs.com/package/neuroplex"><img src="https://img.shields.io/npm/v/neuroplex?style=flat&color=8B5CF6&logo=npm&logoColor=white&label=npm" alt="npm version"></a>
  <a href="https://www.npmjs.com/package/neuroplex"><img src="https://img.shields.io/npm/dm/neuroplex?style=flat&color=8B5CF6&label=downloads" alt="npm downloads"></a>
  <a href="https://github.com/MurilloY/Neuroplex/actions/workflows/ci.yml"><img src="https://github.com/MurilloY/Neuroplex/actions/workflows/ci.yml/badge.svg" alt="CI"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-Apache_2.0-8B5CF6?style=flat" alt="Apache 2.0 license"></a>
  <img src="https://img.shields.io/badge/node-%E2%89%A520-8B5CF6?style=flat&logo=node.js&logoColor=white" alt="Node 20+">
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Claude%20Code-ready-1f2328?style=flat&logo=claude&logoColor=D97757" alt="Claude Code">
  <img src="https://img.shields.io/badge/Cursor-ready-1f2328?style=flat&logo=cursor&logoColor=white" alt="Cursor">
  <img src="https://img.shields.io/badge/Copilot-ready-1f2328?style=flat&logo=githubcopilot&logoColor=white" alt="GitHub Copilot">
  <img src="https://img.shields.io/badge/Codex-ready-1f2328?style=flat" alt="Codex">
  <img src="https://img.shields.io/badge/any%20MCP%20client-ready-1f2328?style=flat" alt="Any MCP client">
</p>

<p align="center">
  <b>Your AI forgets your codebase every session. Neuroplex gives it a brain.</b><br>
  Turn any codebase into a living knowledge graph and let your AI query it over MCP,<br>
  instead of rereading files, guessing at architecture and burning tokens.
</p>

<p align="center">
  <a href="https://neuroplex.dev"><b>Website</b></a> ·
  <a href="https://docs.neuroplex.dev"><b>Documentation</b></a> ·
  <a href="#get-started-in-30-seconds">Get started</a> ·
  <a href="#see-it-in-action">Demo</a> ·
  <a href="#what-it-does">Features</a> ·
  <a href="#benchmark">Benchmark</a> ·
  <a href="#one-brain-for-the-whole-system">Languages</a> ·
  <a href="#share-it-with-your-team">Team brain</a> ·
  <a href="https://docs.neuroplex.dev/reference/mcp-tools/">MCP tools</a>
</p>

> [!NOTE]
> **0.10.0 is out**: share a brain with your team on [Neuroplex Cloud](https://docs.neuroplex.dev/team/cloud/), free to start. Neuroplex is still young, so expect a few rough edges. [Changelog](https://docs.neuroplex.dev/project/changelog/) · [Documentation](https://docs.neuroplex.dev)

## Why Neuroplex

AI coding assistants start every session knowing almost nothing about your project. They reread the same files, guess at the architecture, miss how modules connect, and burn context rediscovering what they "knew" yesterday.

Neuroplex gives your AI a **persistent, structured memory of your project**: a separate *brain repository* that maps how your code fits together, and an **MCP server** that lets any compatible AI ask it questions.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/assets/neuroplex-idea-dark.svg">
    <img src="docs/assets/neuroplex-idea-light.svg" alt="Your AI runs /neuroplex to read and map your project into a separate brain repository (knowledge graph + MCP server), then asks it questions over MCP instead of rereading the code" width="100%">
  </picture>
</p>

## See it in action

<p align="center">
  <img src="docs/assets/neuroplex-demo.svg" alt="neuroplex impact validateToken lights up every function that depends on it in the knowledge graph" width="100%">
</p>

<p align="center"><i>"What breaks if I change <code>validateToken</code>?" The brain answers from the graph, without rereading the codebase.</i></p>

## Get started in 30 seconds

Requires **Node.js 20+**. Everything runs on your machine.

### Option 1: let your AI install it

Open your project in your AI assistant and send it one line:

```text
Give this project a Neuroplex brain: https://github.com/MurilloY/Neuroplex (follow INSTALL.md)
```

That's it. Your AI follows [INSTALL.md](INSTALL.md) and:

1. **Sets itself up:** installs the `/neuroplex` skills (it asks first).
2. **Scans your project:** files, modules, symbols, imports, calls, CLI commands, HTTP routes and MCP tools, parsed locally with tree-sitter.
3. **Understands it:** writes summaries, domain concepts and end-to-end flows into the graph.
4. **Saves a brain repo:** everything lands in `your-project-brain/`, versioned apart from your code.
5. **Plugs it in over MCP:** from then on, every session asks the brain first.

### Option 2: install the CLI yourself

```bash
npm install -g neuroplex
```

Then, in your project:

```bash
neuroplex init    # installs the /neuroplex skills and scans the project into ../your-project-brain
```

Finish in Claude Code with **`/neuroplex`**: it adds the AI knowledge, builds the brain and connects it over MCP. Using another assistant? Have it follow [`skills/neuroplex/SKILL.md`](skills/neuroplex/SKILL.md).

<details>
<summary><b>Without installing, or step by step</b></summary>

Every command also works through `npx`, with no global install:

```bash
npx neuroplex init
```

The steps `init` and `/neuroplex` cover, one by one:

```bash
neuroplex install                                    # /neuroplex and /neuroplex-update skills for Claude Code
neuroplex scan .                                     # structural graph into ../your-project-brain
neuroplex tasks --brain ../your-project-brain        # AI enrichment: read the code, answer with `neuroplex write`
neuroplex build --brain ../your-project-brain --git  # notes, Obsidian vault, commit
neuroplex connect --brain ../your-project-brain      # register the MCP server in Claude Code
```

Add `--scope project` to `install` or `connect` to set it up for this project only (`connect` then writes the project's `.mcp.json`, so the whole team gets it). After the code changes, run `/neuroplex-update` or `neuroplex update`.

</details>

**Next:** [Quickstart](https://docs.neuroplex.dev/start/quickstart/) · [Connect Cursor, VS Code or Codex](https://docs.neuroplex.dev/start/connect/) · [How the brain works](https://docs.neuroplex.dev/start/how-it-works/)

## What it does

| Capability | What you get |
|---|---|
| **Maps your code** | Files, modules, symbols, imports, calls, HTTP routes, CLI commands and MCP tools, parsed locally with tree-sitter. Doc comments and Markdown are searchable before any AI work. |
| **Understands it** | Your AI writes summaries, domain concepts and end-to-end flows into the graph, so the *why* survives between sessions. |
| **Serves it over MCP** | `ask`, `overview`, `search`, `explain`, `impact`, `path`, `neighbors`, `flow`, `source` and `status`, with compact answers that keep sessions cheap. |
| **Links your repos** | One brain for frontend and backend. A frontend HTTP call is linked to the backend route that serves it, so `impact` crosses repositories. |
| **Stays fresh** | `neuroplex update` refreshes what changed and flags outdated AI knowledge. Auto-sync follows `main` while the server runs. |
| **Opens in Obsidian** | Every build writes an Obsidian vault. Turn on graph view to browse modules, symbols, concepts and flows. |
| **Scales to your team** | Serve one brain over HTTP with a token, on a VM or in Docker. Every teammate's AI connects to the same brain. |

Every tool and its inputs: [MCP tools reference](https://docs.neuroplex.dev/reference/mcp-tools/).

## When to reach for it

| You want to… | Ask your AI |
|---|---|
| Get up to speed on an unfamiliar codebase | *"Give me an overview of this project"* |
| Change something without breaking things | *"What breaks if I change `validateToken`?"* |
| Follow a feature end to end | *"How does login work, from the form to the database?"* |
| Connect the frontend to the backend | *"Which screens call `GET /orders/{id}`?"* |
| Find where something lives | *"Where is authentication handled?"* |
| Read code from another repository | *"Show me `TicketService.getById` in the backend"* |

## How it compares

| | Neuroplex | Reading files (grep) | Vector search (RAG) |
|---|---|---|---|
| Knows who calls what | **Yes**, resolved calls and imports | One search at a time | No |
| Follows an HTTP call to its route | **Yes**, across repositories | No | No |
| "What breaks if I change this?" | **Yes**, every dependent | Partially | No |
| Remembers what the AI learned | **Yes**, and flags it stale when the code changes | No | No |
| Cost to build | Seconds of local parsing, no LLM tokens | None | An embedding pass |

Grep still has its place: the brain tells your AI where to look, a file read confirms the detail. More in [Why a graph](https://docs.neuroplex.dev/guides/why-a-graph/).

## Benchmark

We built a brain of [fastapi/full-stack-fastapi-template](examples/full-stack-fastapi-template-brain) and had Claude Code (Sonnet) answer 8 questions about it, 16 runs per mode. *Brain + guidance* means the MCP server plus the one-line "start with `ask`" note that `neuroplex connect` adds to `CLAUDE.md`.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/assets/neuroplex-benchmark-dark.svg">
    <img src="docs/assets/neuroplex-benchmark-light.svg" alt="100% answer quality versus 94% without the brain; impact questions 50% to 100%; 18% faster; 21% fewer tool turns" width="100%">
  </picture>
</p>

| | Without brain | Brain + guidance |
|---|---|---|
| Answer quality (gold facts found) | 94% | **100%** |
| "What breaks in the frontend if I change this endpoint?" | 50% | **100%** |
| Time to answer | 14.8 s | **12.1 s** (-18%) |
| Tool turns | 4.5 | **3.6** (-21%) |
| Cost per question | $0.063 | **$0.056** (-10%) |
| Input tokens (incl. cache) | 115k | 127k (+11%) |

- **Accuracy is the big win.** Cross-stack and impact questions improve the most, because the graph links frontend calls to backend routes that grep can't connect.
- **One call is usually enough.** `ask` returns the relevant code, its callers and dependents, and the matching flows at once.
- **Guidance matters.** With the server merely available, Claude often ignored it. The one-line note is what turns it into the first stop.
- **Tokens aren't saved on a project this small** (about 135 files): each turn rereads Claude Code's own context. Larger codebases are next to measure.

Full numbers and method: [benchmarks/fastapi/RESULTS.md](benchmarks/fastapi/RESULTS.md).

### Large codebase: ERPNext

We also ran two pre-registered benchmarks on [ERPNext](https://github.com/frappe/erpnext), about 700k lines, comparing Claude Code with and without Neuroplex. The setup:

- **Questions:** published, with gold facts and dev/held-out splits.
- **Runs:** 3 per question and mode.
- **Grading:** two LLM judges, bootstrap confidence intervals and a hallucination check.

Held-out results with Opus 5.5:

| | 18 questions: without tool | 18 questions: Neuroplex | 12 harder questions: without tool | 12 harder questions: Neuroplex |
|---|---|---|---|---|
| Answer coverage | 100% | 99% | 95% | **99%** |
| Hallucinated citations | 0.5% | **0.3%** | 0.4% | **0.3%** |
| Time to answer | 31.6 s | **26.6 s** | 41.3 s | 43.0 s |
| Cost per answer | $0.275 | **$0.225** | $0.348 | **$0.335** |

- **Easier questions:** plain search is already at the ceiling. Neuroplex matches its accuracy, and is 16% faster and 18% cheaper.
- **Harder questions:** these were written to defeat plain search. Neuroplex adds 3.6 pts of coverage and never runs out of turns, at a lower cost. The gain is consistent but not yet significant (p = 0.11).
- **Build:** the brain builds in 184 s with no LLM tokens.
- **AI enrichment:** we also enriched the stock and accounts modules with AI summaries ($80, 14,684 summaries). At first it made answers slightly worse (97% coverage against 99% with the scan alone), because summaries crowded the code out of `ask`. After the fix, a short check ties the scan on coverage with about 10% fewer turns and lower cost ([details](benchmarks/erpnext-enriched/RESULTS.md#what-we-did-about-it)). The free structural scan stays the default.

Full results: [benchmarks/erpnext/RESULTS.md](benchmarks/erpnext/RESULTS.md), [benchmarks/erpnext-hard/RESULTS.md](benchmarks/erpnext-hard/RESULTS.md) and [benchmarks/erpnext-enriched/RESULTS.md](benchmarks/erpnext-enriched/RESULTS.md).

## Explore your brain

**In Obsidian:** open `your-project-brain/vault/` with *Open folder as vault* and turn on graph view. Modules, files, symbols, concepts and flows are linked notes, colored by type.

**From the terminal:** the same questions your AI asks, answered from the graph.

```bash
npx neuroplex ask "how does login work" --brain ../your-project-brain
```

<details>
<summary><b>All terminal queries</b></summary>

```bash
npx neuroplex ask "how does login work" --brain ../your-project-brain   # what your AI calls first
npx neuroplex overview --brain ../your-project-brain
npx neuroplex search "authentication" --brain ../your-project-brain
npx neuroplex explain src/auth/login.ts --brain ../your-project-brain
npx neuroplex impact validateToken --brain ../your-project-brain
npx neuroplex path handleLogin Session --brain ../your-project-brain
npx neuroplex source TicketService.getById --brain ../your-project-brain   # code from any repo of the brain
```

</details>

Every command and option: [CLI reference](https://docs.neuroplex.dev/reference/cli/).

## One brain for the whole system

Real systems live in several repositories. Put them all in one brain:

```bash
npx neuroplex repo add ../shop-backend  --name backend  --brain ../shop-brain
npx neuroplex repo add ../shop-frontend --name frontend --brain ../shop-brain
npx neuroplex scan --brain ../shop-brain
```

Neuroplex links the frontend's HTTP calls to the backend routes that serve them. `` http.get(`/orders/${id}`) `` in a React service is linked to `[HttpGet("{id}")]` in an ASP.NET controller, so `impact` on a backend endpoint lists the frontend code that breaks.

| Language | HTTP routes | HTTP clients |
|---|---|---|
| **TypeScript / JavaScript** | Express, NestJS | fetch, axios and similar |
| **Python** | Flask, FastAPI | requests, httpx |
| **C#** | ASP.NET controllers and minimal APIs | `HttpClient` |
| **Java** | Spring, JAX-RS | RestTemplate, WebClient, `HttpRequest` |
| **Go** | net/http, gin, echo, chi, fiber | net/http, resty |
| **Rust** | actix, Rocket, axum | reqwest |
| **PHP** | Laravel, Symfony | Laravel `Http`, Guzzle |

Markdown docs are indexed too, so your READMEs show up in search alongside the code.

## Share it with your team

Run one brain for everyone, on a VM or in Docker, and let each teammate's AI connect over HTTP:

```bash
NEUROPLEX_TOKEN=<secret> npx neuroplex serve --http --host 0.0.0.0 --brain ../your-project-brain
claude mcp add --transport http your-project https://brain.your-company.com/mcp --header "Authorization: Bearer <secret>"
```

It's read-only by default, requires a token, and can follow `main` with auto-sync. See [Shared brain for a team](https://docs.neuroplex.dev/team/shared-brain/) for Docker, docker-compose, HTTPS and security.

Rather not run the server yourself? **Neuroplex Cloud**, a hosted shared brain for teams, is in beta and free to start: `neuroplex push` uploads the graph and notes, never your code unless you ask. [Start free](https://neuroplex.dev/app/) or read the [guide](https://docs.neuroplex.dev/team/cloud/).

## Principles

- **Free and open source.** The CLI and the MCP server are free and Apache 2.0 licensed: no account, no lock-in.
- **Plug-and-play.** If your AI can follow a link, it can install Neuroplex.
- **AI-agnostic.** Works with any assistant that speaks MCP.
- **Your code stays yours.** Everything runs locally, with no telemetry. Nothing is sent anywhere you didn't choose.
- **Separate brain.** The graph lives in its own repo, so it never clutters your codebase and can be shared with your team.

## Roadmap

**Next:** more languages (Kotlin, Ruby, C++…) and benchmarks on larger codebases. See [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) for the full design and [How the brain works](https://docs.neuroplex.dev/start/how-it-works/) for the short version.

<details>
<summary><b>Shipped so far</b></summary>

- [x] Graph schema (nodes, edges, metadata)
- [x] Structural scan into a knowledge graph
- [x] Brain repository generator (`scan`, `build`, `status`)
- [x] AI enrichment (summaries, concepts, flows) via `neuroplex tasks` / `write` and [`skills/neuroplex`](skills/neuroplex/SKILL.md)
- [x] MCP server (`ask`, `overview`, `search`, `explain`, `impact`, `path`, `neighbors`, `flow`, `source`, `status`), with compact answers
- [x] One-link installation for AI assistants ([INSTALL.md](INSTALL.md), `neuroplex init` / `install` / `connect`)
- [x] Incremental updates (`neuroplex update`, `/neuroplex-update`), with stale AI knowledge flagged
- [x] Auto-sync with `main` while the MCP server runs (`neuroplex config set sync.autoSync true`)
- [x] Obsidian vault generated with every build
- [x] Terminal queries
- [x] Shared team brain over HTTP, with Docker ([docs/DEPLOY.md](docs/DEPLOY.md))
- [x] One brain for several repositories, with HTTP calls linked to the routes that serve them
- [x] C# / ASP.NET, Java, Go, Rust and PHP
- [x] Searchable before any AI work: doc comments, docstrings and Markdown intros
- [x] `source` tool: read code from any repository of the brain
- [x] `ask` tool: one call for most questions (0.8.0)
- [x] `ask` keeps the code in view with AI-enriched brains (0.9.0)

</details>

## Documentation

| | |
|---|---|
| [**Quickstart**](https://docs.neuroplex.dev/start/quickstart/) | From zero to a connected brain in a few minutes |
| [**Connect your AI**](https://docs.neuroplex.dev/start/connect/) | Claude Code, Cursor, VS Code, Codex or any MCP client |
| [**Guides**](https://docs.neuroplex.dev/guides/ask/) | Asking good questions, impact, multi-repo brains, keeping it fresh, Obsidian |
| [**Reference**](https://docs.neuroplex.dev/reference/mcp-tools/) | MCP tools, CLI commands, `neuroplex.json`, supported languages |
| [**Team**](https://docs.neuroplex.dev/team/shared-brain/) | A shared brain over HTTP, in Docker, with a token |
| [**FAQ**](https://docs.neuroplex.dev/project/faq/) · [**Troubleshooting**](https://docs.neuroplex.dev/project/troubleshooting/) | Common questions, and fixes for the problems people hit most |
| [**Changelog**](https://docs.neuroplex.dev/project/changelog/) | What changed in each release |

## Development

The core lives in [`packages/npm`](packages/npm) (TypeScript, Node 22.12+ for development; CI runs Node 22 and 24 on Linux and Windows). The npm package [`neuroplex`](https://www.npmjs.com/package/neuroplex) is the CLI and MCP server and ships the skills. The [PyPI package](https://pypi.org/project/neuroplex/) is a placeholder for a future Python wrapper. The documentation site lives in [`docs-site`](docs-site) (Astro Starlight).

<details>
<summary><b>Build, test and run from source</b></summary>

```bash
cd packages/npm
npm install
npm run check    # typecheck + tests + build
npm run schema   # regenerate schema/neuroplex.schema.json after changing the config schema
```

Try it on any project (the brain goes to `../<project>-brain` by default):

```bash
node dist/cli/index.js scan /path/to/project                                # structural graph
node dist/cli/index.js tasks --brain /path/to/project-brain --brief         # AI enrichment still to do
node dist/cli/index.js build --brain /path/to/project-brain --git           # notes, Obsidian vault, commit
node dist/cli/index.js status --brain /path/to/project-brain
node dist/cli/index.js connect --brain /path/to/project-brain               # plug it into Claude Code
node dist/cli/index.js serve --brain /path/to/project-brain                 # MCP server over stdio
```

Enrichment (summaries, concepts, flows) is done by an AI: run `/neuroplex` in Claude Code, or answer the tasks yourself with `tasks` and `write`. `build` ends by printing the `connect` command for that brain.

</details>

## Contributing

Ideas, feedback, bug reports and pull requests are welcome. See [CONTRIBUTING.md](CONTRIBUTING.md) for the setup and how changes are reviewed, and [SECURITY.md](SECURITY.md) to report a vulnerability privately. Before your first pull request is merged, a bot will ask you to sign the [Contributor License Agreement](CLA.md) with a one-line comment. You keep the copyright to your work.

---

<p align="center">
  <img src="docs/assets/brand/neuroplex-icon.svg" alt="" width="40"><br>
  <a href="https://neuroplex.dev">Website</a> · <a href="https://docs.neuroplex.dev">Docs</a> · <a href="https://www.npmjs.com/package/neuroplex">npm</a> · <a href="https://neuroplex.dev/#cloud">Neuroplex Cloud</a><br>
  <sub><a href="LICENSE">Apache 2.0</a> © Murillo Yamamoto · Built so your AI never starts from zero again.</sub><br>
  <sub>"Neuroplex" and its logo are trademarks of Murillo Yamamoto. See <a href="TRADEMARKS.md">TRADEMARKS.md</a> and <a href="NOTICE">NOTICE</a>.</sub>
</p>
