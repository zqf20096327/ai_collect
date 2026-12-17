<div align="center">

# Awesome AI [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

**A curated, hand-checked list of AI tools, MCP servers, agent skills and open models.**
588 entries in 15 categories, 571 with a copy-paste setup command.

[![Entries](https://img.shields.io/badge/entries-588-6366f1?style=flat-square)](#-contents)
[![Setup commands](https://img.shields.io/badge/setup%20commands-571-0ea5e9?style=flat-square)](SECURITY.md)
[![MCP server](https://img.shields.io/badge/MCP-server-84cc16?style=flat-square)](#-use-this-list-from-your-ai)
[![Updated twice a week](https://img.shields.io/github/last-commit/YusufStar/awesome-ai?style=flat-square&label=updated)](CHANGELOG.md)
[![Stars](https://img.shields.io/github/stars/YusufStar/awesome-ai?style=flat-square&color=f59e0b)](https://github.com/YusufStar/awesome-ai)
[![Sponsors](https://img.shields.io/github/sponsors/YusufStar?style=flat-square&color=ea4aaa&label=sponsors)](https://github.com/sponsors/YusufStar)
[![License: CC0](https://img.shields.io/badge/license-CC0-64748b?style=flat-square)](LICENSE)
[![mcptry](https://mcptry.com/badge/io.github.YusufStar/awesome-ai)](https://mcptry.com/servers/io.github.YusufStar/awesome-ai)

[🌐 **Browse the website**](https://awesome-ai.yusufstar.com) · [🔌 Connect your AI](#-use-this-list-from-your-ai) · [📰 Changelog](CHANGELOG.md) · [🤝 Contribute](CONTRIBUTING.md) · [💖 Sponsor](https://github.com/sponsors/YusufStar)

<sub>Last updated: 2026-12-17 · Every link checked by hand and by a weekly link checker.</sub>

</div>

## 🔌 Use this list from your AI

This list is also an MCP server. Add it once, and your agent can search the list and get the exact setup command for any MCP server, skill or tool on it.

**Claude Code**

```bash
claude mcp add --transport http awesome-ai https://awesome-ai.yusufstar.com/mcp
```

**Codex**

```bash
codex mcp add awesome-ai --url https://awesome-ai.yusufstar.com/mcp
```

**VS Code**

```bash
code --add-mcp '{"name":"awesome-ai","type":"http","url":"https://awesome-ai.yusufstar.com/mcp"}'
```

<details>
<summary><b>Cursor and other clients</b> (JSON config)</summary>

Cursor: add this to `~/.cursor/mcp.json` (every project) or `.cursor/mcp.json` (one project).

```json
{
  "mcpServers": {
    "awesome-ai": {
      "url": "https://awesome-ai.yusufstar.com/mcp"
    }
  }
}
```

Any other client that supports remote MCP servers: add the same address as a Streamable HTTP server. Most take this entry in their MCP config file:

```json
{
  "mcpServers": {
    "awesome-ai": {
      "type": "http",
      "url": "https://awesome-ai.yusufstar.com/mcp"
    }
  }
}
```

</details>

No account, no API key. One-click install links for VS Code and Cursor are on the [Connect page](https://awesome-ai.yusufstar.com/connect). The server is also on the [official MCP Registry](https://registry.modelcontextprotocol.io/v0.1/servers?search=io.github.YusufStar/awesome-ai) as `io.github.YusufStar/awesome-ai`, and on [Glama](https://glama.ai/mcp/connectors/io.github.YusufStar/awesome-ai), where you can browse its tools and test it online.

Then ask things like:

- "Find an MCP server for Postgres and set it up."
- "Which skills help with frontend design? Install the best one."
- "What open-source tools turn text into speech?"

The server is read-only: it returns commands, and your agent shows them to you before running anything. Every command it returns was first checked by a maintainer against the project's own docs ([how that works](SECURITY.md)).

## ✨ Why this list

- 🔄 **Fresh.** Reviewed twice a week. Dead projects, pivoted companies and archived repos are removed, not left to rot.
- ✂️ **Short.** The tools worth knowing in each category, most useful first. Not every AI startup that launched this month.
- 📋 **Ready to install.** Where a project documents a one-line install, it sits right under the entry, copied from the official docs.
- ⚖️ **License-aware.** Non-commercial models are tagged `NC`, so you know what you can use in a product.

### Legend

| Tag | Meaning |
|---|---|
| `OSS` | 🟢 Open source |
| `Free` | 🔵 Free to use, not open source |
| `Freemium` | 🟡 Free tier plus paid plans |
| `Paid` | 🟠 Paid only |
| `NC` | 🔴 Non-commercial license: not for use in a product |

> [!TIP]
> Read a command before you run it: these are copied from each project's own docs, and they run on your machine.

## 📑 Contents

<!-- CONTENTS:START -->
| | Category | Entries |
|:-:|---|--:|
| 💬 | [Chat Assistants](#chat-assistants) | 16 |
| 🔎 | [Search & Research](#search--research) | 7 |
| ✍️ | [Writing & Productivity](#writing--productivity) | 9 |
| 🧑‍💻 | [Coding Agents & IDEs](#coding-agents--ides) | 25 |
| 🔌 | [MCP Servers](#mcp-servers) | 163 |
| 🧩 | [Agent Skills & Plugins](#agent-skills--plugins) | 90 |
| 🤖 | [Agent Frameworks](#agent-frameworks) | 15 |
| 🧠 | [Open Models & Local AI](#open-models--local-ai) | 19 |
| 🛠️ | [LLM Developer Tools](#llm-developer-tools) | 20 |
| 🎨 | [Image Generation & Editing](#image-generation--editing) | 35 |
| 🎬 | [Video Generation & Editing](#video-generation--editing) | 18 |
| 🎧 | [Audio, Music & Voice](#audio-music--voice) | 30 |
| 🧊 | [3D & Animation](#3d--animation) | 35 |
| 🎮 | [Game Development](#game-development) | 81 |
| 📚 | [Learning & Community](#learning--community) | 25 |
<!-- CONTENTS:END -->

<!-- LIST:START -->

## 💬 <a name="chat-assistants"></a>Chat Assistants

General-purpose AI assistants, agent workspaces that turn a goal into finished work, and open-source chat interfaces you can self-host.

### Assistants

- [ChatGPT](https://chatgpt.com) - OpenAI's general-purpose assistant with web search, deep research, file analysis, image generation and agent mode. `Freemium`
- [Claude](https://claude.com) - Anthropic's assistant for writing, analysis and coding, with desktop/mobile apps and Microsoft 365, Google Workspace and Chrome integrations. `Freemium`
- [Gemini](https://gemini.google.com) - Google's assistant integrated with Search, Gmail, Docs and the rest of Google Workspace. `Freemium`
- [Grok](https://grok.com) - xAI's assistant with real-time answers drawn from the web and X, plus image generation. `Freemium`
- [Microsoft Copilot](https://copilot.com) - Microsoft's consumer AI assistant available on the web, Windows and mobile. `Freemium`
- [Mistral Vibe](https://chat.mistral.ai) - Mistral AI's assistant (formerly Le Chat) for chat, research and coding, from a European provider. `Freemium`
- [DeepSeek](https://chat.deepseek.com) - Chat interface for DeepSeek's open-weight models, including a reasoning mode. `Free`
- [Meta AI](https://www.meta.ai) - Meta's assistant available on the web and inside WhatsApp, Instagram and Messenger. `Free`

### AI Agents & Workspaces

- [Genspark](https://www.genspark.ai) - All-in-one AI workspace that produces slides, docs, sheets, images and research with agents. `Freemium`
- [Orkas](https://github.com/Orkas-AI/Orkas) - Open-source, local-first desktop workspace that coordinates specialist agents to produce reports, editable presentations and other project deliverables. `OSS`

### Open-Source Chat UIs

- [Open WebUI](https://github.com/open-webui/open-webui) - Self-hosted ChatGPT-style interface for Ollama and OpenAI-compatible APIs, with RAG, tools and multi-user support. `OSS`
  - pip: `pip install open-webui`
  - Docker: `docker run -d -p 3000:8080 --add-host=host.docker.internal:host-gateway -v open-webui:/app/backend/data --name open-webui --restart always ghcr.io/open-webui/open-webui:main`
- [LobeHub](https://github.com/lobehub/lobehub) - Polished multi-provider chat and agent workspace (formerly LobeChat) with plugins, knowledge bases and self-hosting. `OSS`
- [AnythingLLM](https://github.com/Mintplex-Labs/anything-llm) - All-in-one desktop and Docker app for chatting with your documents using local or cloud models, with agents. `OSS`
- [Cherry Studio](https://github.com/CherryHQ/cherry-studio) - Desktop client that unifies many LLM providers, assistants and knowledge bases in one app. `OSS`
- [LibreChat](https://github.com/LibreChat-AI/LibreChat) - Self-hosted ChatGPT clone supporting many providers, agents, MCP and multi-user auth. `OSS`
- [Jan](https://github.com/janhq/jan) - Offline-first desktop app for running and chatting with local LLMs, with optional cloud providers. `OSS`
  - Linux: `flatpak install flathub ai.jan.Jan`

**[⬆ back to top](#-contents)**

## 🔎 <a name="search--research"></a>Search & Research

AI search engines and deep-research tools that cite their sources.

### AI Search & Deep Research

- [Perplexity](https://www.perplexity.ai) - AI answer engine that searches the web in real time and responds with cited sources. `Freemium`
- [Kagi](https://kagi.com) - Ad-free paid search engine with a built-in multi-model AI Assistant and quick answers. `Paid`
- [Gemini Notebook](https://notebooklm.google) - Google's source-grounded research notebook (formerly NotebookLM) that analyzes your uploads and generates summaries and audio overviews. `Freemium`
- [Elicit](https://elicit.com) - AI research assistant that searches, screens and extracts data from scientific papers. `Freemium`
- [Consensus](https://consensus.app) - AI academic search engine that answers questions from peer-reviewed literature. `Freemium`
- [Vane](https://github.com/ItzCrazyKns/Vane) - Self-hosted, privacy-focused AI answer engine (formerly Perplexica) with cited sources and local model support. `OSS`
- [GPT Researcher](https://github.com/assafelovic/gpt-researcher) - Autonomous agent that researches a topic across the web and local docs and writes a cited report. `OSS`

**[⬆ back to top](#-contents)**

## ✍️ <a name="writing--productivity"></a>Writing & Productivity

AI for writing, meetings, notes, presentations and translation.

### Writing, Docs & Presentations

- [Grammarly](https://www.grammarly.com) - Writing assistant (now part of Superhuman) for grammar, tone and AI text generation that works across apps and websites. `Freemium`
- [Notion AI](https://www.notion.com/product/ai) - AI search, writing, analysis and agents built into the Notion workspace. `Paid`
- [Gamma](https://gamma.app) - Generates presentations, documents and web pages from a text prompt. `Freemium`

### Meetings, Notes & Transcription

- [Granola](https://www.granola.ai) - AI notepad that combines your rough meeting notes with the transcript to produce clean notes, without a bot joining the call. `Freemium`
- [Otter](https://otter.ai) - Meeting agent that records, transcribes and summarizes meetings in real time. `Freemium`
- [Fireflies.ai](https://fireflies.ai) - Meeting assistant that records, transcribes and summarizes calls across Zoom, Meet and Teams. `Freemium`
- [Meetily](https://github.com/Zackriya-Solutions/meetily) - Privacy-first, self-hosted meeting assistant with local transcription and summarization. `OSS`
- [MacWhisper](https://www.macwhisper.com) - Mac app that transcribes audio, video and meetings locally using Whisper and other models. `Freemium`

### Translation

- [DeepL](https://www.deepl.com/en/translator) - High-quality text and document translator, with DeepL Write for rewriting and polishing text. `Freemium`

**[⬆ back to top](#-contents)**

## 🧑‍💻 <a name="coding-agents--ides"></a>Coding Agents & IDEs

AI coding agents, editors and app builders that write, run and review code.

### Coding Agents

- [Claude Code](https://code.claude.com/docs/en/overview) - Anthropic's agentic coding tool for the terminal, IDEs, desktop and web that reads, edits and runs code across a repo. `Paid`
  - macOS/Linux: `curl -fsSL https://claude.ai/install.sh | bash`
  - Windows: `irm https://claude.ai/install.ps1 | iex`
- [OpenAI Codex](https://github.com/openai/codex) - OpenAI's coding agent, available as an open-source CLI and as a cloud agent in ChatGPT and IDEs. `OSS`
  - macOS/Linux: `curl -fsSL https://chatgpt.com/codex/install.sh | sh`
  - Windows: `powershell -ExecutionPolicy ByPass -c "irm https://chatgpt.com/codex/install.ps1 | iex"`
- [Gemini CLI](https://github.com/google-gemini/gemini-cli) - Google's open-source terminal agent that brings Gemini models to coding and shell tasks; since June 2026 it is offered through enterprise Gemini Code Assist. `OSS`
  - npm: `npm install -g @google/gemini-cli`
  - Homebrew: `brew install gemini-cli`
- [OpenCode](https://github.com/anomalyco/opencode) - Open-source terminal coding agent that works with many model providers (repo moved from sst/opencode). `OSS`
  - macOS/Linux: `curl -fsSL https://opencode.ai/v2/install | bash`
  - npm: `npm i -g @opencode/cli@latest`
- [OpenHands](https://github.com/OpenHands/OpenHands) - Open-source platform for running autonomous coding agents locally or in the cloud (formerly All-Hands-AI/OpenHands). `OSS`
  - npm: `npm install -g @openhands/agent-canvas`
- [goose](https://github.com/aaif-goose/goose) - Extensible open-source on-machine agent for coding and automation, built around MCP (moved from block/goose). `OSS`
  - macOS/Linux: `curl -fsSL https://github.com/aaif-goose/goose/releases/download/stable/download_cli.sh | bash`
  - Homebrew: `brew install block-goose-cli`
- [Aider](https://github.com/Aider-AI/aider) - Terminal pair-programming tool that edits code in your local git repo with any LLM. `OSS`
  - macOS/Linux: `curl -LsSf https://aider.chat/install.sh | sh`
  - Windows: `powershell -ExecutionPolicy ByPass -c "irm https://aider.chat/install.ps1 | iex"`
- [Jules](https://jules.google) - Google's asynchronous coding agent that works on GitHub repos and opens pull requests. `Freemium`
  - npm: `npm install -g @google/jules`
- [Devin](https://devin.ai) - Cognition's autonomous cloud software-engineering agent. `Paid`
  - macOS/Linux: `curl -fsSL https://cli.devin.ai/install.sh | bash`
  - Windows: `irm https://static.devin.ai/cli/setup.ps1 | iex`

### AI IDEs & Editor Extensions

- [Cursor](https://cursor.com) - AI-first code editor with agent mode, tab completion and cloud agents (acquired by SpaceX in 2026 and being rebranded as Grok Build). `Freemium`
- [GitHub Copilot](https://github.com/features/copilot) - GitHub's AI assistant across editors, CLI and github.com, including an agent that works from issues to PRs. `Freemium`
  - macOS/Linux: `curl -fsSL https://gh.io/copilot-install | bash`
  - Windows: `winget install GitHub.Copilot`
- [Devin Desktop](https://devin.ai/desktop) - Cognition's agent IDE and command center, formerly Windsurf (renamed June 2026). `Freemium`
- [Google Antigravity](https://antigravity.google) - Google's Gemini-powered agent platform, shipped as a desktop app, IDE, CLI and Python SDK. `Free`
  - macOS/Linux: `curl -fsSL https://antigravity.google/cli/install.sh | bash`
  - Windows: `irm https://antigravity.google/cli/install.ps1 | iex`
- [Kiro](https://kiro.dev) - Spec-driven agentic IDE and CLI that plans, builds and verifies work. `Freemium`
  - macOS/Linux: `curl -fsSL https://cli.kiro.dev/install | bash`
  - Windows: `irm 'https://cli.kiro.dev/install.ps1' | iex`
- [Zed](https://github.com/zed-industries/zed) - High-performance open-source editor with built-in agent panel and support for external agents. `OSS`
  - Linux: `curl -f https://zed.dev/install.sh | sh`
  - macOS: `brew install --cask zed`
- [Cline](https://github.com/cline/cline) - Open-source autonomous coding agent for VS Code and the terminal, with Plan/Act modes and MCP support. `OSS`
  - npm: `npm i -g cline`
- [Kilo Code](https://github.com/Kilo-Org/kilocode) - Open-source coding agent for VS Code, JetBrains, CLI and cloud with 500+ models. `OSS`
  - npm: `npm install -g @kilocode/cli`
  - macOS/Linux: `curl -fsSL https://kilo.ai/cli/install | bash`

### App Builders

- [v0](https://v0.app) - Vercel's AI builder that turns prompts into full-stack Next.js apps and UI. `Freemium`
- [Lovable](https://lovable.dev) - Prompt-to-app builder that generates and hosts full-stack web apps. `Freemium`
- [Bolt](https://bolt.new) - In-browser AI builder for websites, apps and prototypes. `Freemium`
- [Replit](https://replit.com) - Cloud IDE whose Agent builds, runs and deploys apps from natural language. `Freemium`

### Code Review

- [CodeRabbit](https://www.coderabbit.ai) - AI pull-request reviewer with line-by-line comments, PR triage and security checks. `Freemium`
  - macOS/Linux: `curl -fsSL https://cli.coderabbit.ai/install.sh | sh`
  - Windows: `irm https://cli.coderabbit.ai/install.ps1 | iex`
- [Greptile](https://www.greptile.com) - AI code reviewer that indexes the whole codebase for context-aware PR reviews. `Freemium`
- [Cursor Bugbot](https://cursor.com/bugbot) - Cursor's PR review agent focused on catching logic bugs and security issues. `Paid`
- [PR-Agent](https://github.com/The-PR-Agent/pr-agent) - Open-source AI PR reviewer for GitHub, GitLab and Bitbucket (moved from qodo-ai/pr-agent). `OSS`
  - pip: `pip install "pr-agent[github]"`

**[⬆ back to top](#-contents)**

## 🔌 <a name="mcp-servers"></a>MCP Servers

Model Context Protocol servers that connect AI agents to browsers, code hosts, databases, clouds and apps. Engine servers for Unity, Unreal, Godot and Blender are under [Game Development](#game-development).

### Protocol & Registries

- [Model Context Protocol](https://modelcontextprotocol.io) - Official site and specification for the open protocol that connects AI apps to tools and data. `OSS`
- [MCP Reference Servers](https://github.com/modelcontextprotocol/servers) - Reference server implementations maintained by the MCP steering group (Everything, Fetch, Filesystem, Git, Memory, Sequential Thinking, Time). `OSS`
- [awesome-mcp-servers](https://github.com/punkpeye/awesome-mcp-servers) - Large community-curated list of MCP servers by category. `OSS`
- [MCP Registry](https://registry.modelcontextprotocol.io) - Official community registry and API for discovering published MCP servers. `OSS`
- [GitHub MCP Registry](https://github.com/mcp) - GitHub's directory that centralizes MCP servers for discovery and integration. `Free`

### Browser & Web

- [Playwright MCP](https://github.com/microsoft/playwright-mcp) - Microsoft's server that lets agents drive a browser through structured accessibility snapshots instead of screenshots. `OSS`
  - Claude Code: `claude mcp add playwright npx @playwright/mcp@latest`
  - npx: `npx @playwright/mcp@latest`
- [Chrome DevTools MCP](https://github.com/ChromeDevTools/chrome-devtools-mcp) - Lets coding agents control and inspect a live Chrome browser for debugging, network and performance analysis. `OSS`
  - Claude Code: `claude mcp add chrome-devtools --scope user npx chrome-devtools-mcp@latest`
- [Firecrawl MCP](https://github.com/firecrawl/firecrawl-mcp-server) - Web search, scraping and page extraction through the Firecrawl API. `OSS`
  - Claude Code: `claude mcp add --web firecrawl https://mcp.firecrawl.dev/v2/mcp-search`
  - npx: `env FIRECRAWL_API_KEY=fc-YOUR_API_KEY npx -y firecrawl-mcp@latest`
- [Fetch](https://github.com/modelcontextprotocol/servers/tree/main/src/fetch) - Reference server that fetches web pages and converts HTML to markdown for LLM use. `OSS`
  - pip: `pip install mcp-server-fetch`
- [Browser MCP](https://github.com/BrowserMCP/mcp) - Lets AI apps use your own Chrome profile and signed-in sites through a local server and a browser extension. `OSS`
  - npx: `npx @browsermcp/mcp@latest`
- [Exa MCP Server](https://github.com/exa-labs/exa-mcp-server) - Connects agents to Exa for web search, content fetching and multi-step research. `OSS`
  - Claude Code: `claude plugin install exa@claude-plugins-official`
- [Perplexity MCP Server](https://github.com/perplexityai/modelcontextprotocol) - Official server for the Perplexity API with real-time web search, reasoning and research tools. `OSS`
  - Claude Code: `claude mcp add --transport http perplexity https://api.perplexity.ai/mcp --header "Authorization: Bearer YOUR_API_KEY"`
  - npx: `claude mcp add perplexity --env PERPLEXITY_API_KEY="your_key_here" -- npx -y @perplexity-ai/mcp-server`
- [Tavily MCP](https://github.com/tavily-ai/tavily-mcp) - Web search, extract, map, crawl and research tools backed by the Tavily API. `OSS`
  - Claude Code: `claude mcp add --transport http tavily https://mcp.tavily.com/mcp`
  - npx: `npx -y tavily-mcp@latest`
- [Lightpanda](https://github.com/lightpanda-io/browser) - Headless browser written in Zig for agents and automation, with a built-in MCP server alongside CDP and a page fetch mode. `OSS`
  - Homebrew: `brew install lightpanda-io/browser/lightpanda`
- [Brave Search MCP Server](https://github.com/brave/brave-search-mcp-server) - Brave's official server for web, news, image, video and local search and grounded answers. `OSS`
- [Apify MCP Server](https://github.com/apify/apify-mcp-server) - Apify's official server that lets agents find and run thousands of ready-made scrapers and automation Actors from Apify Store. `OSS`
  - Claude Code: `claude mcp add apify "https://mcp.apify.com" -t http`
  - npx: `npx @apify/actors-mcp-server`
- [Bright Data MCP](https://github.com/brightdata/brightdata-mcp) - Bright Data's official server for web search, page scraping, pre-built scrapers and remote browser automation. `OSS`
  - Claude Code: `claude mcp add --transport http brightdata "https://mcp.brightdata.com/mcp?token=YOUR_API_TOKEN"`
  - npx: `npx @brightdata/mcp`
- [SearXNG MCP Server](https://github.com/ihor-sokoliuk/mcp-searxng) - Web search and URL reading for AI clients through a SearXNG instance you run or trust, with no search API key. `OSS`
  - npm: `npm install -g mcp-searxng`
  - Docker: `docker pull isokoliuk/mcp-searxng:latest`
- [Browserless MCP Server](https://docs.browserless.io/ai-integrations/mcp) - Browserless's hosted server for scraping, searching, mapping and crawling sites, exporting pages and running browser agents in cloud browsers that handle anti-bot measures. `Freemium`
  - Codex: `codex mcp add browserless --url https://mcp.browserless.io/mcp`
- [Social Fetch MCP](https://www.socialfetch.dev/docs/integrations/mcp) - Social Fetch's hosted server for public profiles, posts, comments, transcripts and search results from TikTok, Instagram, YouTube, X, Reddit, LinkedIn and other platforms. `Freemium`
  - Claude Code: `claude mcp add --transport http socialfetch https://api.socialfetch.dev/mcp`

### Developer Tools & Git

- [GitHub MCP Server](https://github.com/github/github-mcp-server) - GitHub's official server for repositories, issues, pull requests, Actions and code security. `OSS`
  - Claude Code: `claude mcp add-json github '{"type":"http","url":"https://api.githubcopilot.com/mcp","headers":{"Authorization":"Bearer YOUR_GITHUB_PAT"}}'`
  - Docker: `claude mcp add github -e GITHUB_PERSONAL_ACCESS_TOKEN=YOUR_GITHUB_PAT -- docker run -i --rm -e GITHUB_PERSONAL_ACCESS_TOKEN ghcr.io/github/github-mcp-server`
- [Context7](https://github.com/upstash/context7) - Feeds agents up-to-date, version-specific library documentation and code examples. `OSS`
  - Claude Code: `claude mcp add --scope user context7 -- npx -y @upstash/context7-mcp --api-key YOUR_API_KEY`
  - npx: `npx ctx7 setup`
- [Serena](https://github.com/oraios/serena) - Symbol-level code retrieval, editing and refactoring tools for coding agents, backed by language servers. `OSS`
  - uv: `uv tool install -p 3.13 serena-agent`
  - Claude Code: `claude mcp add --scope user serena -- serena start-mcp-server --context claude-code --project-from-cwd`
- [Filesystem](https://github.com/modelcontextprotocol/servers/tree/main/src/filesystem) - Reference server for file operations restricted to allowed directories. `OSS`
- [Memory](https://github.com/modelcontextprotocol/servers/tree/main/src/memory) - Reference server that keeps persistent memory in a local knowledge graph. `OSS`
  - npx: `npx -y @modelcontextprotocol/server-memory`
- [Sequential Thinking](https://github.com/modelcontextprotocol/servers/tree/main/src/sequentialthinking) - Reference server offering a tool for step-by-step, revisable problem solving. `OSS`
- [Git](https://github.com/modelcontextprotocol/servers/tree/main/src/git) - Reference server with tools to read, search and manipulate Git repositories. `OSS`
  - uvx: `uvx mcp-server-git`
- [Sentry MCP](https://mcp.sentry.dev) - Sentry's hosted server for searching errors, triaging issues and analyzing traces from a coding agent. `Freemium`
  - Claude Code: `claude mcp add --transport http sentry https://mcp.sentry.dev/mcp`
- [Linear MCP](https://linear.app/docs/mcp) - Linear's hosted server that gives AI models and agents access to Linear issues, projects and comments. `Freemium`
  - Claude Code: `claude mcp add --transport http linear-server https://mcp.linear.app/mcp`
- [GitLab MCP Server](https://docs.gitlab.com/user/model_context_protocol/mcp_server/) - Built-in GitLab server that lets AI tools work with projects, issues, merge requests and pipelines. `Freemium`
  - Claude Code: `claude mcp add -s user --transport http GitLab https://<gitlab.example.com>/api/v4/mcp`
- [Expo MCP Server](https://docs.expo.dev/eas/ai/mcp/) - Expo's hosted server for Expo and React Native projects; with the expo-mcp package in the app it also takes simulator screenshots, taps views by testID and reads app logs. `Freemium`
  - Claude Code: `claude mcp add --transport http expo https://mcp.expo.dev/mcp`
- [Maestro MCP](https://docs.maestro.dev/get-started/maestro-mcp) - Server built into the Maestro CLI that lets coding agents inspect screens and write, run and debug end-to-end UI tests for mobile and web apps. `OSS`
  - Claude Code: `claude mcp add maestro -- maestro mcp`
  - Codex: `codex mcp add maestro -- maestro mcp`
- [Mobile MCP](https://github.com/mobile-next/mobile-mcp) - Lets agents drive iOS and Android simulators, emulators and real devices through accessibility snapshots or screenshots, for testing apps from a coding agent. `OSS`
  - Claude Code: `claude mcp add mobile-mcp -- npx -y @mobilenext/mobile-mcp@latest`
- [Lingo.dev MCP](https://lingo.dev/en/docs/mcp/setup) - Lingo.dev's hosted server that lets a coding agent create and tune a localization engine with glossary terms and rules; its open-source CLI translates i18n files from a terminal or CI. `Freemium`
  - Claude Code: `claude mcp add lingo --transport http https://mcp.lingo.dev/mcp --scope user`
- [Crowdin MCP Server](https://support.crowdin.com/developer/crowdin-mcp-server/) - Crowdin's hosted server that gives AI agents access to Crowdin projects and the localization workflow through the Crowdin API, with OAuth sign-in. `Freemium`
  - Claude Code: `claude mcp add --transport http crowdin https://mcp.crowdin.com/v2/mcp`
- [iOS Simulator MCP](https://github.com/joshuayoes/ios-simulator-mcp) - Lets agents inspect and control iOS simulators: tap, type, swipe, take screenshots, record video and manage apps. `OSS`
  - Claude Code: `claude mcp add ios-simulator npx ios-simulator-mcp`
- [agent-device](https://github.com/callstack/agent-device) - Callstack's CLI and MCP server for agents to inspect, control and verify apps on mobile, TV, web and desktop devices. `OSS`
  - npm: `npm install -g agent-device@latest`
  - Claude Code: `claude mcp add --transport stdio --scope user agent-device -- agent-device mcp`
- [Storybook MCP](https://storybook.js.org/docs/ai/reference/mcp-server) - Storybook's official addon that lets agents look up components, write and test stories, and create UI reviews. `OSS`
  - npx: `npx storybook add @storybook/addon-mcp`
- [PostHog MCP](https://posthog.com/docs/model-context-protocol) - PostHog's official hosted server for analytics queries, feature flags, experiments, error tracking and surveys. `Freemium`
  - Claude Code: `claude mcp add --transport http posthog https://mcp.posthog.com/mcp -s user`
  - Codex: `codex mcp add posthog --url https://mcp.posthog.com/mcp`
  - npx: `npx @posthog/wizard mcp add`
- [Semgrep Guardian](https://docs.semgrep.dev/semgrep-guardian/overview) - Semgrep's official MCP server, hooks and skills that security-scan code written by coding agents. `Freemium`
  - Claude Code: `claude plugin install semgrep@claude-plugins-official`
  - Docker: `docker run -i --rm semgrep/semgrep semgrep mcp -t stdio`
- [Next.js DevTools MCP](https://github.com/vercel/next-devtools-mcp) - Vercel's official server that connects coding agents to running Next.js 16+ dev servers for live errors, routes and logs. `OSS`
  - Claude Code: `claude mcp add next-devtools npx next-devtools-mcp@latest`
  - Codex: `codex mcp add next-devtools -- npx next-devtools-mcp@latest`
  - npx: `npx add-mcp next-devtools-mcp@latest`
- [Desktop Commander MCP](https://github.com/wonderwhy-er/DesktopCommanderMCP) - Server that gives AI clients terminal control, process management, file search and diff-based edits. `OSS`
  - Claude Code: `claude mcp add --scope user desktop-commander -- npx -y @wonderwhy-er/desktop-commander@latest`
  - Codex: `codex mcp add desktop-commander -- npx -y @wonderwhy-er/desktop-commander@latest`
  - npx: `npx @wonderwhy-er/desktop-commander@latest setup`
- [Task Master](https://github.com/eyaltoledano/claude-task-master) - MCP server and CLI that turns a product requirements document into dependency-aware tasks that coding agents work through. `Free`
  - Claude Code: `claude mcp add taskmaster-ai -- npx -y task-master-ai`
  - npm: `npm install -g task-master-ai`
- [Codebase Memory MCP](https://github.com/DeusData/codebase-memory-mcp) - Local server that indexes code, docs and infrastructure into a persistent knowledge graph for agents. `OSS`
- [GhidraMCP](https://github.com/LaurieWired/GhidraMCP) - Ghidra plugin and MCP server that let AI clients decompile, analyze and annotate binaries for reverse engineering. `OSS`
  - Claude Code: `claude mcp add ghidra -- uvx --from git+https://github.com/LaurieWired/GhidraMCP ghidra-mcp --ghidra-server http://127.0.0.1:8080/`
  - pip: `pip install git+https://github.com/LaurieWired/GhidraMCP`
- [Octocode](https://github.com/bgauryy/octocode) - MCP server and CLI for code research across GitHub and local code, with PR history, package lookups and LSP navigation. `OSS`
  - npx: `npx -y octocode-mcp install --enable-local true`
- [SafeDep MCP](https://docs.safedep.io/ai-security/mcp-server) - SafeDep's hosted server that lets coding agents check packages for malware before installing them. `Freemium`
  - npx: `npx @safedep/cli setup mcp install`
- [MCP-NixOS](https://github.com/utensils/mcp-nixos) - Server that gives AI clients current data on NixOS packages and options, Home Manager, nix-darwin, flakes and Nix docs. `OSS`
  - Claude Code: `claude mcp add nixos -- uvx mcp-nixos`
  - Codex: `codex mcp add nixos -- uvx mcp-nixos`
  - uvx: `uvx mcp-nixos`
- [Docker Hub MCP Server](https://github.com/docker/hub-mcp) - Docker's official server for searching Docker Hub images and managing repositories and tags. `OSS`
- [Opik MCP Server](https://github.com/comet-ml/opik-mcp) - Comet's official server for reading Opik LLM traces, logging scores and managing prompts from coding agents. `OSS`
  - Claude Code: `claude mcp add --scope user --transport http opik-mcp https://www.comet.com/opik/api/v1/mcp`
  - Codex: `codex mcp add opik-mcp --url https://www.comet.com/opik/api/v1/mcp`
  - uvx: `uvx opik@latest mcp configure`
- [Postman MCP Server](https://github.com/postmanlabs/postman-mcp-server) - Postman's official server that connects agents to Postman workspaces, collections, specs and environments. `Freemium`
  - Claude Code: `claude mcp add --transport http postman https://mcp.postman.com/minimal`
  - Codex: `codex mcp add postman --url https://mcp.postman.com/minimal`
  - npx: `npx @postman/postman-mcp-server`
- [Xcode MCP](https://developer.apple.com/documentation/xcode/giving-external-agents-access-to-xcode) - Apple's built-in Xcode server that lets external coding agents work on the open project and build it. `Free`
  - Claude Code: `claude mcp add --transport stdio xcode -- xcrun mcpbridge`
  - Codex: `codex mcp add xcode -- xcrun mcpbridge`
- [Stripe MCP](https://docs.stripe.com/mcp) - Stripe's official hosted server for calling the Stripe API, searching Stripe docs and querying billing analytics from an agent. `Free`
  - Claude Code: `claude mcp add --transport http stripe https://mcp.stripe.com/`
  - Codex: `codex mcp add stripe --url https://mcp.stripe.com`
- [Shopify Dev MCP](https://shopify.dev/docs/api/ai-toolkit) - Shopify's official local server for searching Shopify docs and API schemas and validating GraphQL, Liquid and extension code. `Free`
  - Claude Code: `claude mcp add --transport stdio shopify-dev-mcp -- npx -y @shopify/dev-mcp@latest`
  - Claude Code: `claude plugin install shopify-ai-toolkit@claude-plugins-official`
  - Codex: `codex plugin add shopify@openai-curated`
- [Square MCP](https://developer.squareup.com/docs/mcp) - Square's official server for the Square API, hosted with OAuth sign-in or run locally with an access token. `OSS`
  - npx: `npx mcp-remote https://mcp.squareup.com/mcp`
  - npx: `npx square-mcp-server start`
- [Twilio Docs MCP](https://www.twilio.com/docs/ai/mcp) - Twilio's official hosted, read-only server for searching Twilio, SendGrid and Segment API docs and retrieving endpoint schemas. `Free`
  - Claude Code: `claude mcp add --transport http twilio-docs https://mcp.twilio.com/docs`
  - Codex: `codex mcp add twilio-docs --url https://mcp.twilio.com/docs`
- [Auth0 MCP](https://auth0.com/docs/get-started/auth0-mcp-server/configure-auth0-mcp) - Auth0's official server for managing apps, APIs, Actions, logs, users and roles in an Auth0 tenant. `Freemium`
  - Claude Code: `claude mcp add --transport http -s user auth0-management https://mcp.auth0.com/mcp/management`
  - npx: `npx @auth0/auth0-mcp-server init --client claude-code`
- [Buildkite MCP Server](https://buildkite.com/docs/apis/mcp-server) - Buildkite's open-source server, hosted or local, for reading pipelines, builds, job logs and test results and retrying failed jobs from an agent. `Freemium`
  - Claude Code: `claude mcp add --transport http buildkite https://mcp.buildkite.com/mcp`
- [GitKraken MCP Server](https://help.gitkraken.com/mcp/mcp-getting-started/) - GitKraken's local server for git operations, issues and pull requests across GitHub, GitLab, Jira and Azure DevOps, shipped with GitLens and the GitKraken CLI. `Freemium`
  - Claude Code: `claude mcp add -t stdio gitkraken gk mcp`
  - Homebrew: `brew install gitkraken-cli`
- [GrowthBook MCP](https://github.com/growthbook/growthbook-mcp) - GrowthBook's server for creating and managing feature flags and experiments, with bundled GrowthBook skills and read and write passthrough to its API. `OSS`
  - npx: `npx @growthbook/mcp`
- [Optuna MCP](https://github.com/optuna/optuna-mcp) - The Optuna project's server that lets an agent run hyperparameter optimization studies, add trials, plot results and open the Optuna Dashboard. `OSS`
- [CircleCI MCP Server](https://circleci.com/docs/guides/toolkit/circleci-mcp-overview/) - CircleCI's hosted server for inspecting projects, pipelines, failed jobs, logs, tests and artifacts and for rerunning or canceling workflows. `Freemium`
  - Claude Code: `claude mcp add --transport http circleci-mcp-server https://mcp.circleci.com/v1/mcp`
- [Clerk MCP Server](https://clerk.com/docs/guides/ai/mcp/clerk-mcp-server) - Clerk's hosted server for creating and configuring Clerk applications, managing users and Organizations, setting up production domains and getting SDK snippets. `Freemium`
  - Claude Code: `claude mcp add clerk --transport http https://mcp.clerk.com/mcp`
  - Codex: `codex mcp add clerk --url https://mcp.clerk.com/mcp`

### Databases & Data

- [MCP Toolbox for Databases](https://github.com/googleapis/mcp-toolbox) - Google's open-source MCP server that connects agents and IDEs to databases with prebuilt or custom tools. `OSS`
  - npx: `npx @toolbox-sdk/server --config tools.yaml`
- [DBHub](https://github.com/bytebase/dbhub) - One database server for Postgres, MySQL, SQL Server, Oracle, MariaDB, SQLite and ClickHouse from Bytebase. `OSS`
  - npx: `npx @bytebase/dbhub@latest --transport http --port 8080 --dsn "postgres://user:password@localhost:5432/dbname?sslmode=disable"`
- [Postgres MCP Pro](https://github.com/crystaldba/postgres-mcp) - Postgres server with index tuning, explain plans, health checks and safe SQL execution. `OSS`
  - pipx: `pipx install postgres-mcp`
- [Supabase MCP](https://github.com/supabase/mcp) - Connects AI assistants to Supabase projects for tables, queries, logs and configuration. `OSS`
  - Claude Code: `claude mcp add --scope project --transport http supabase "https://mcp.supabase.com/mcp?features=docs%2Caccount%2Cdatabase%2Cdebugging%2Cdevelopment%2Cfunctions%2Cbranching%2Cfeedback%2Cnotebooks"`
- [Qdrant MCP Server](https://github.com/qdrant/mcp-server-qdrant) - Official server that stores and retrieves memories in the Qdrant vector search engine. `OSS`
- [MongoDB MCP Server](https://github.com/mongodb-js/mongodb-mcp-server) - Official server for MongoDB databases and MongoDB Atlas. `OSS`
  - npx: `npx -y mongodb-mcp-server@latest setup`
- [Redis MCP Server](https://github.com/redis/mcp-redis) - Official natural-language interface for managing and searching data in Redis. `OSS`
  - uvx: `uvx --from git+https://github.com/redis/mcp-redis.git redis-mcp-server --url redis://localhost:6379/0`
- [DuckDB / MotherDuck MCP Server](https://github.com/motherduckdb/mcp-server-motherduck) - SQL analytics over local DuckDB files, in-memory databases or MotherDuck. `OSS`
  - Claude Code: `claude mcp add --scope user duckdb --transport stdio -- uvx mcp-server-motherduck --db-path :memory: --read-write --allow-switch-databases`
- [Convex MCP](https://docs.convex.dev/ai/convex-mcp-server) - Convex's official server, built into its CLI, for reading tables, running functions and checking logs. `OSS`
  - npx: `npx -y convex@latest mcp start`
  - Claude Code: `claude plugin marketplace add convex/convex-backend-skill`
  - Claude Code: `claude plugin install convex@convex`
- [dbt MCP](https://github.com/dbt-labs/dbt-mcp) - dbt Labs' official server that gives agents dbt project context, lineage, Semantic Layer queries and dbt commands. `OSS`
  - uvx: `uvx dbt-mcp`
- [Vizro MCP](https://vizro.readthedocs.io/projects/vizro-mcp/) - McKinsey's MCP server that helps an LLM build Vizro dashboards and charts from local or remote data. `OSS`
- [BigQuery MCP Server](https://docs.cloud.google.com/bigquery/docs/use-bigquery-mcp) - Google's official remote server for listing BigQuery datasets and tables, reading metadata and running SQL. `Freemium`
- [ClickHouse MCP Server](https://github.com/ClickHouse/mcp-clickhouse) - ClickHouse's official server for listing databases and tables and running read-only SQL on ClickHouse or embedded chDB. `OSS`
  - pip: `python3 -m pip install mcp-clickhouse`
- [Elastic Agent Builder MCP Server](https://www.elastic.co/docs/explore-analyze/ai-features/agent-builder/mcp-server) - Elastic's official MCP endpoint, built into Kibana, that exposes Agent Builder tools such as ES|QL search to external agents. `Paid`
- [Neon MCP Server](https://neon.com/docs/ai/neon-mcp-server) - Neon's official hosted server for managing Neon Postgres projects and branches and running SQL. `Freemium`
  - Claude Code: `claude mcp add --transport http neon https://mcp.neon.tech/mcp`
  - npx: `npx neon@latest mcp`
- [Pinecone Developer MCP Server](https://github.com/pinecone-io/pinecone-mcp) - Pinecone's official server for searching Pinecone docs and creating, upserting into and querying indexes from coding agents. `OSS`
  - Gemini CLI: `gemini extensions install https://github.com/pinecone-io/pinecone-mcp`
- [Prisma MCP Server](https://www.prisma.io/docs/ai/tools/mcp-server) - Prisma's official hosted server for Prisma Postgres databases, backups and Compute deployments. `Freemium`
  - Claude Code: `claude mcp add --transport http prisma https://mcp.prisma.io/mcp`
  - Codex: `codex plugin marketplace add prisma/codex-plugin`
- [Snowflake-managed MCP Server](https://docs.snowflake.com/en/user-guide/snowflake-cortex/cortex-agents-mcp) - Snowflake's official hosted server that exposes Cortex Agents, Cortex Analyst, Cortex Search and SQL as tools. `Paid`
- [Jupyter MCP Server](https://github.com/datalayer/jupyter-mcp-server) - Datalayer's server that lets agents edit and run Jupyter notebook cells in real time. `OSS`
  - Claude Code: `claude mcp add datalayer --transport http https://mcp.datalayer.run/mcp`
- [AntV MCP Server Chart](https://github.com/antvis/mcp-server-chart) - AntV's server that turns data into 26+ chart types, from line and sankey charts to mind maps, flow diagrams and pivot tables. `OSS`
  - npm: `npm install -g @antv/mcp-server-chart`
- [Appwrite MCP Server](https://github.com/appwrite/mcp) - Appwrite's hosted server for databases, users, functions, teams and storage, with a no-account mode that spins up a temporary project. `OSS`
  - Claude Code: `claude mcp add --transport http appwrite https://mcp.appwrite.io/`
  - Claude Code: `claude mcp add appwrite-zero -- uvx mcp-server-appwrite`
- [Couchbase MCP Server](https://github.com/Couchbase-Ecosystem/mcp-server-couchbase) - Couchbase's server for querying and inspecting Capella or self-managed clusters, with SQL++ queries, schema inference, cluster health tools and a read-only mode. `OSS`
- [InfluxDB 3 MCP Server](https://github.com/influxdata/influxdb3_mcp_server) - InfluxData's server for InfluxDB 3 Core, Enterprise, Cloud, Dedicated and Clustered, exposing SQL queries, schema discovery, writes and health checks with tool profiles. `OSS`
- [Improvado MCP](https://improvado.io/docs-section-topic/improvado-mcp) - Improvado's hosted server that lets agents query and act on the advertising, analytics and CRM data connected to an Improvado workspace. `Freemium`
- [Amplitude MCP Server](https://amplitude.com/docs/amplitude-ai/amplitude-mcp) - Amplitude's hosted server for querying product analytics, running funnels and retention, reading experiments and managing charts, dashboards and the tracking plan. `Freemium`
  - Claude Code: `claude mcp add --transport http --scope user Amplitude https://mcp.amplitude.com/mcp`
  - Codex: `codex mcp add amplitude --url https://mcp.amplitude.com/mcp`

### Cloud & Infrastructure

- [AWS MCP Servers](https://github.com/awslabs/mcp) - AWS Labs suite of servers for the AWS API, documentation, pricing, infrastructure as code and more. `OSS`
  - Claude Code: `claude mcp add aws-api uvx awslabs.aws-api-mcp-server@latest`
- [Cloudflare MCP Servers](https://github.com/cloudflare/mcp-server-cloudflare) - Cloudflare's remote servers for its API, documentation, containers, browser rendering and other products. `OSS`
  - Claude Code: `claude mcp add --transport http cloudflare https://mcp.cloudflare.com/mcp`
- [Azure MCP Server](https://github.com/microsoft/mcp) - Microsoft's server that exposes Azure services to AI agents, built from the Microsoft MCP repository. `OSS`
  - npx: `npx -y @azure/mcp@latest server start`
- [Grafana MCP](https://github.com/grafana/mcp-grafana) - Grafana's server for access to a Grafana instance and its surrounding ecosystem. `OSS`
  - uvx: `uvx mcp-grafana`
  - Docker: `docker run --rm -i -e GRAFANA_URL=http://localhost:3000 -e GRAFANA_SERVICE_ACCOUNT_TOKEN=<your service account token> grafana/mcp-grafana -t stdio`
- [Vercel MCP](https://vercel.com/docs/mcp/vercel-mcp) - Vercel's hosted server for searching docs, managing projects and deployments and reading logs. `Freemium`
  - Claude Code: `claude mcp add --transport http vercel https://mcp.vercel.com`
  - npx: `npx -y add-mcp https://mcp.vercel.com -g`
- [Kubernetes MCP Server](https://github.com/Flux159/mcp-server-kubernetes) - Connects agents to a Kubernetes cluster through kubectl and Helm. `OSS`
  - Claude Code: `claude mcp add kubernetes -- npx mcp-server-kubernetes`
  - npx: `npx mcp-server-kubernetes`
- [Terraform MCP Server](https://github.com/hashicorp/terraform-mcp-server) - HashiCorp's server for the Terraform Registry and HCP Terraform workspaces. `OSS`
  - Claude Code: `claude mcp add terraform -s user -t stdio -- docker run -i --rm hashicorp/terraform-mcp-server`
- [Netdata MCP](https://learn.netdata.cloud/docs/netdata-ai/mcp) - Netdata's server, built into its Agent and hosted in Netdata Cloud, for querying metrics, alerts and logs. `OSS`
- [SSH MCP Server](https://github.com/tufantunc/ssh-mcp) - Server that gives agents SSH access to remote hosts with command classification, role-based policy, approvals and audit logs. `OSS`
  - Claude Code: `claude mcp add --transport stdio ssh-mcp -- ssh-mcp`
  - npm: `npm install -g ssh-mcp`
- [Kubernetes MCP Server (containers)](https://github.com/containers/kubernetes-mcp-server) - Go server for Kubernetes and OpenShift that calls the API directly, with optional Helm and Tekton tools. `OSS`
- [Datadog MCP Server](https://docs.datadoghq.com/mcp_server/) - Datadog's official hosted server for querying logs, metrics, traces, incidents and monitors from AI agents. `Paid`
  - Claude Code: `claude mcp add --transport http datadog https://mcp.datadoghq.com/v1/mcp`
- [DigitalOcean MCP Server](https://docs.digitalocean.com/reference/mcp/configure-mcp/) - DigitalOcean's official hosted servers for Droplets, App Platform, Kubernetes, databases and more. `Paid`
  - Claude Code: `claude mcp add --transport http digitalocean --scope user https://mcp.digitalocean.com/mcp`
  - Codex: `codex mcp add digitalocean --url https://mcp.digitalocean.com/mcp`
- [Dynatrace MCP Server](https://docs.dynatrace.com/docs/shortlink/dynatrace-mcp-server) - Dynatrace's official remote server for DQL queries, problems, vulnerabilities, logs and anomaly detection from AI agents. `Paid`
  - Claude Code: `claude plugin install dynatrace@claude-plugins-official`
- [Firebase MCP Server](https://firebase.google.com/docs/ai-assistance/mcp-server) - Firebase's official local server, part of the Firebase CLI, for projects, Auth, Firestore, rules and deploys. `Freemium`
  - Claude Code: `claude mcp add firebase -- npx -y firebase-tools@latest mcp`
  - Codex: `codex mcp add firebase -- npx -y firebase-tools@latest mcp`
- [Heroku MCP Server](https://github.com/heroku/heroku-mcp-server) - Heroku's official server for deploying and scaling apps, add-ons, logs and Postgres via the Heroku CLI. `Paid`
- [Honeycomb MCP](https://docs.honeycomb.io/integrations/mcp/) - Honeycomb's official hosted server for querying traces and events, running BubbleUp and managing boards, triggers and SLOs from AI agents. `Freemium`
  - Claude Code: `claude mcp add honeycomb --transport http https://mcp.honeycomb.io/mcp`
  - Claude Code: `claude plugin marketplace add honeycombio/agent-skill`
  - Claude Code: `claude plugin install honeycomb`
- [Netlify MCP Server](https://docs.netlify.com/build/build-with-ai/agent-setup-guides/agent-setup-overview/) - Netlify's official server for creating, deploying and managing Netlify projects and settings. `Freemium`
  - Claude Code: `claude mcp add --transport http netlify https://mcp.netlify.com/mcp`
  - Codex: `codex mcp add netlify --url https://mcp.netlify.com/mcp`
  - Claude Code: `claude mcp add netlify -- npx -y @netlify/mcp`
- [New Relic MCP Server](https://docs.newrelic.com/docs/agentic-ai/mcp/overview) - New Relic's official hosted server for NRQL queries, alerts, incidents, logs and deployment analysis from AI agents. `Paid`
  - Claude Code: `claude mcp add --transport http --scope user newrelic https://mcp.newrelic.com/mcp/`
  - Codex: `codex mcp add newrelic --url https://mcp.newrelic.com/mcp/`
- [PagerDuty MCP Server](https://docs.pagerduty.com/ai-automation/advance/pagerduty-mcp-server) - PagerDuty's official hosted server for managing incidents, services, schedules, on-call and event orchestration from AI agents. `Paid`
  - Claude Code: `claude mcp add --transport http pagerduty "https://mcp.pagerduty.com/mcp?tool_groups=full-tools,ai-agents"`
- [Pulumi MCP Server](https://www.pulumi.com/docs/ai/guides/set-up-mcp-server/) - Pulumi's official hosted server for querying stacks, searching resources and Registry schemas. `Freemium`
  - Claude Code: `claude mcp add --transport http pulumi https://mcp.ai.pulumi.com/mcp`
  - Codex: `codex mcp add pulumi --url https://mcp.ai.pulumi.com/mcp`
- [Railway MCP Server](https://docs.railway.com/ai/mcp-server) - Railway's official hosted server for projects, deploys, databases and automations on Railway. `Freemium`
  - Claude Code: `/plugin install railway@claude-plugins-official`
  - Codex: `codex plugin marketplace add railwayapp/railway-skills`
- [Globalping MCP Server](https://github.com/jsdelivr/globalping-mcp-server) - jsDelivr's hosted server for running ping, traceroute, DNS, MTR and HTTP tests from Globalping's worldwide probe network. `Free`
  - Claude Code: `claude mcp add --transport http globalping https://mcp.globalping.dev/mcp`
  - Codex: `codex mcp add globalping --url https://mcp.globalping.dev/mcp`
- [LocalStack MCP Server](https://github.com/localstack/localstack-mcp-server) - LocalStack's server that lets an agent run the local AWS, Azure and Snowflake emulators, deploy CDK, Terraform and SAM projects, analyze IAM denials and inject chaos faults. `Freemium`
  - npx: `npx -y @localstack/localstack-mcp-server init`
- [Rootly MCP Server](https://github.com/rootlyhq/rootly-mcp-server) - Rootly's hosted server for incidents, alerts, on-call schedules, workflows, status pages and AI SRE investigations, split into toolsets to save context. `Paid`
  - Claude Code: `claude mcp add --transport http rootly https://mcp.rootly.com/mcp`
- [VictoriaMetrics MCP Server](https://github.com/VictoriaMetrics/mcp-victoriametrics) - VictoriaMetrics' server for querying metrics, exploring labels and cardinality, testing alerting rules and searching embedded docs on a VictoriaMetrics instance. `OSS`
- [Panther MCP Server](https://github.com/panther-labs/mcp-panther) - Panther's server for its cloud SIEM, letting an agent write and tune detections, query security logs in the data lake and triage alerts. `Paid`
- [Kong Konnect MCP Server](https://developer.konghq.com/konnect-platform/konnect-mcp/) - Kong's hosted regional server for querying Konnect gateway entities, tracing API performance, querying traffic analytics, searching Kong docs and editing Dev Portal pages. `Paid`

### Productivity & Knowledge

- [Notion MCP](https://developers.notion.com/docs/mcp) - Notion's hosted server for searching, reading and editing workspace pages. `Freemium`
  - Claude Code: `claude mcp add --transport http notion https://mcp.notion.com/mcp`
- [Atlassian MCP Server](https://github.com/atlassian/atlassian-mcp-server) - Official cloud-hosted server for Jira, Confluence, Jira Service Management, Bitbucket and Compass. `Freemium`
  - Claude Code: `claude mcp add --transport http atlassian https://mcp.atlassian.com/v2/mcp`
- [Google Workspace MCP](https://github.com/taylorwilsdon/google_workspace_mcp) - Community server covering Gmail, Drive, Calendar, Docs, Sheets and other Workspace services. `OSS`
  - uvx: `uvx workspace-mcp --tool-tier core`
- [Slack MCP Server](https://docs.slack.dev/ai/slack-mcp-server/) - Slack's hosted server that lets approved apps search channels, send messages and perform other Slack actions. `Freemium`
- [Obsidian MCP](https://github.com/MarkusPfundstein/mcp-obsidian) - Community server that reads, searches and edits an Obsidian vault through the Local REST API plugin. `OSS`
- [Todoist MCP](https://github.com/todoist/todoist-mcp) - Official server that lets agents read and modify a Todoist account. `OSS`
  - Claude Code: `claude mcp add --transport http todoist https://ai.todoist.net/mcp`
- [MarkItDown MCP](https://github.com/microsoft/markitdown/tree/main/packages/markitdown-mcp) - Microsoft's server that converts PDFs, Office files, web pages and other URIs to Markdown. `OSS`
  - pip: `pip install markitdown-mcp`
- [Cognee](https://github.com/topoteretes/cognee) - Open-source memory engine that builds a knowledge graph from documents, code and conversations, with an MCP server for recall. `OSS`
  - Docker: `docker run -e TRANSPORT_MODE=http --env-file ./.env -p 8000:8000 --rm -it cognee/cognee-mcp:main`
  - Claude Code: `claude mcp add cognee-http -t http http://localhost:8000/mcp`
- [Basic Memory](https://github.com/basicmachines-co/basic-memory) - Local-first server that stores AI and human notes as linked Markdown files and serves them as a searchable knowledge graph. `OSS`
  - Claude Code: `claude mcp add basic-memory -- uvx basic-memory mcp`
  - uv: `uv tool install basic-memory`
- [Hindsight](https://github.com/hindsightai/hindsight) - Agent memory server whose built-in MCP endpoint lets agents retain, recall and reflect on long-term memories per memory bank. `OSS`
  - pip: `pip install hindsight-api`
  - npx: `npx @vectorize-io/hindsight-coding-agents install claude-code`
- [Excel MCP Server](https://github.com/haris-musa/excel-mcp-server) - Community server that edits Excel workbooks, including formulas, charts and PivotTables, without Excel installed. `OSS`
  - Claude Code: `claude mcp add excel --scope user -- uvx excel-mcp-server stdio --allow-dir /path/to/workbooks`
  - Codex: `codex mcp add excel -- uvx excel-mcp-server stdio --allow-dir /path/to/workbooks`
- [arXiv MCP Server](https://github.com/blazickjp/arxiv-mcp-server) - Local server for searching arXiv, reading papers section by section, exporting BibTeX and watching topics. `OSS`
  - Claude Code: `claude mcp add --transport stdio --scope user arxiv -- uvx arxiv-mcp-server`
  - Codex: `codex mcp add arxiv -- uvx arxiv-mcp-server`
  - uvx: `uvx arxiv-mcp-server`
- [Screenpipe](https://github.com/screenpipe/screenpipe) - Records screen and audio locally into a searchable history that AI clients can query over MCP. `Freemium` `NC`
  - Claude Code: `claude mcp add screenpipe -- npx -y screenpipe-mcp@latest`
  - npx: `npx screenpipe record`
  - npx: `npx screenpipe setup`
- [Asana MCP Server](https://developers.asana.com/docs/using-asanas-mcp-server) - Asana's hosted server for reading and managing tasks, projects and reports in an Asana workspace. `Freemium`
- [ClickUp MCP Server](https://developer.clickup.com/docs/connect-an-ai-assistant-to-clickups-mcp-server) - ClickUp's hosted server for managing tasks, docs, comments and time tracking. `Freemium`
  - Claude Code: `claude mcp add --transport http clickup https://mcp.clickup.com/mcp`
- [Dropbox MCP Server](https://help.dropbox.com/integrations/connect-dropbox-mcp-server) - Dropbox's hosted beta server for file search, reading, sharing, Paper docs and Sign requests. `Freemium`
  - Claude Code: `claude mcp add --transport http DropboxMCP https://mcp.dropbox.com/mcp`
  - Codex: `codex mcp add DropboxMCP --url https://mcp.dropbox.com/mcp`
- [HubSpot MCP Server](https://developers.hubspot.com/mcp) - HubSpot's hosted server for reading and writing CRM records, activities, marketing content and campaigns. `Freemium`
- [Intercom MCP Server](https://developers.intercom.com/docs/guides/mcp) - Intercom's hosted server for searching conversations and contacts, adding notes and managing Help Center articles. `Paid`
- [monday.com MCP](https://github.com/mondaycom/mcp) - monday.com's official server, hosted or local, for managing boards, items, columns, users and forms. `Freemium`
  - Gemini CLI: `gemini mcp add -t http monday https://mcp.monday.com/mcp`
  - Gemini CLI: `gemini extensions install https://github.com/mondaycom/mcp`
- [Zapier MCP](https://docs.zapier.com/mcp/home) - Zapier's hosted server that lets an agent run actions across thousands of apps connected to a Zapier account. `Freemium`
  - Claude Code: `claude mcp add --transport http "Zapier-MCP" https://mcp.zapier.com/api/v1/connect`
  - Claude Code: `/plugin install zapier@claude-plugins-official`
- [Zotero MCP](https://github.com/54yyyu/zotero-mcp) - Community server and CLI for searching, reading, annotating and adding items to a Zotero research library. `OSS`
  - uv: `uv tool install zotero-mcp-server`
  - pip: `pip install zotero-mcp-server`
- [Mintlify Docs MCP](https://www.mintlify.com/docs/ai/model-context-protocol) - Mintlify's built-in feature that gives every Mintlify docs site a hosted MCP server for searching its pages. `Freemium`
  - Claude Code: `claude mcp add --transport http Mintlify https://mintlify.com/docs/mcp`
- [GitBook MCP](https://gitbook.com/docs/docs-as-code/gitbook-mcp) - GitBook's official hosted server for creating sites, opening change requests and editing pages in GitBook. `Freemium`
  - Claude Code: `claude mcp add --transport http gitbook https://mcp.gitbook.com/mcp`
  - Codex: `codex mcp add gitbook --url https://mcp.gitbook.com/mcp`
- [Discourse MCP](https://github.com/discourse/discourse-mcp) - Discourse's server for searching and reading forum topics, posts, users and chat, with opt-in writes, moderation, Data Explorer queries and admin toolsets. `OSS`
  - npx: `npx -y @discourse/mcp@latest`
- [Lara Translate MCP](https://github.com/translated/lara-mcp) - Translated's hosted server for Lara Translate, adding context-aware translation, language detection, translation memories and glossaries to an agent. `Freemium`
  - Claude Code: `claude mcp add --transport http lara-translate https://mcp.laratranslate.com/v1`
- [Airtable MCP Server](https://support.airtable.com/docs/using-the-airtable-mcp-server) - Airtable's hosted server for searching and editing records, creating bases, interfaces and forms, and reading automations, with the user's own permissions. `Freemium`
  - Claude Code: `claude mcp add --transport http airtable https://mcp.airtable.com/mcp`
- [Basecamp MCP](https://basecamp.com/ai) - Basecamp's hosted server for projects, to-dos, card tables, message boards, docs, schedules and Campfire chats. `Freemium`
  - Claude Code: `claude mcp add --transport http basecamp https://mcp.basecamp.com/mcp`
- [Evernote MCP](https://dev.evernote.com/mcp) - Evernote's hosted server for searching, reading and creating notes, notebooks, tags, tasks and attachments, in beta. `Freemium`

### Design & Creative

- [Figma MCP Server](https://github.com/figma/mcp-server-guide) - Figma's official server that gives coding agents design context from Figma files. `Freemium`
  - Claude Code: `claude mcp add --transport http figma https://mcp.figma.com/mcp`
  - Claude plugin: `claude plugin install figma@claude-plugins-official`
- [Framelink MCP for Figma](https://github.com/GLips/Figma-Context-MCP) - Community server that gives coding agents simplified layout and styling data from Figma files. `OSS`
- [Hugging Face MCP Server](https://github.com/huggingface/hf-mcp-server) - Official server that connects an LLM to the Hugging Face Hub and Gradio apps. `OSS`
  - Claude Code: `claude mcp add hf-mcp-server -t http https://huggingface.co/mcp?login`
  - npx: `npx @llmindset/hf-mcp-server`
- [Replicate MCP](https://replicate.com/docs/reference/mcp) - Replicate's server for searching hosted models, running predictions and fetching model metadata through its HTTP API. `Paid`
  - Claude Code: `claude mcp add replicate https://mcp.replicate.com/sse --transport sse --scope user`
  - npx: `npx -y replicate-mcp`
- [TwelveLabs Jockey MCP](https://docs.twelvelabs.io/docs/advanced/model-context-protocol) - TwelveLabs' hosted video-understanding server that indexes videos from URLs, searches across them and answers questions with cited clips. `Freemium`
  - Claude Code: `claude mcp add --transport http --scope user jockey https://mcp.twelvelabs.io/jockey/mcp`
- [Next AI Draw.io](https://github.com/DayuanJiang/next-ai-draw-io) - Web app and MCP server that let an AI draw and edit draw.io diagrams on a live canvas shared with the user. `OSS`
  - Claude Code: `claude mcp add --scope user drawio -- npx @next-ai-drawio/mcp-server@latest`
  - Claude Code: `/plugin install next-ai-drawio --marketplace anthropics/claude-plugins-community`
  - Codex: `codex mcp add drawio -- npx @next-ai-drawio/mcp-server@latest`
- [21st.dev MCP](https://21st.dev/mcp) - 21st.dev's hosted server, formerly Magic MCP, for searching React and Tailwind components and generating UI from prompts. `Freemium`
  - Claude Code: `/plugin install 21st --marketplace 21st-dev/magic-mcp`
  - npx: `npx @21st-dev/cli@latest init --client cursor`
- [DaVinci Resolve MCP](https://github.com/samuelgursky/davinci-resolve-mcp) - Community server that drives DaVinci Resolve's scripting API for editing, media management, grading and rendering. `OSS`
  - npx: `npx davinci-resolve-mcp setup`
- [shadcn MCP Server](https://ui.shadcn.com/docs/mcp) - shadcn/ui's official server for browsing, searching and installing components from shadcn and custom registries. `OSS`
  - Claude Code: `npx shadcn@latest mcp init --client claude`
  - Cursor: `npx shadcn@latest mcp init --client cursor`
  - VS Code: `npx shadcn@latest mcp init --client vscode`
- [Miro MCP Server](https://github.com/miroapp/miro-ai) - Miro's hosted beta server and plugins that let agents read boards and create diagrams, docs and tables on them. `Freemium`
  - Claude Code: `claude mcp add --transport http miro https://mcp.miro.com`
  - Claude Code: `/plugin marketplace add miroapp/miro-ai`
  - Claude Code: `/plugin install miro@miro-ai`
- [Webflow MCP](https://developers.webflow.com/mcp/reference/overview) - Webflow's official hosted server for designing pages and managing CMS, SEO and analytics on Webflow sites. `Freemium`
  - Claude Code: `claude mcp add --transport http webflow https://mcp.webflow.com/mcp`
- [Wix MCP](https://dev.wix.com/docs/overview/ai-the-wix-platform/the-wix-mcp) - Wix's official hosted server for searching Wix docs, writing Wix code and building and managing Wix sites. `Freemium`
  - Claude Code: `claude mcp add --transport http wix-mcp-remote https://mcp.wix.com/mcp`
  - Claude Code: `/plugin marketplace add wix/skills`
  - Claude Code: `/plugin install wix@wix`
- [AssemblyAI MCP Server](https://www.assemblyai.com/docs/mcp-server) - AssemblyAI's hosted server that transcribes, summarizes and analyzes audio on the user's AssemblyAI account. `Freemium`
  - Claude Code: `claude mcp add --transport http assemblyai https://mcp.assemblyai.com/mcp`
- [Cartesia MCP Server](https://docs.cartesia.ai/tools/ai/mcp) - Cartesia's hosted or local server for text-to-speech, speech-to-text, voice cloning, voice management and pronunciation dictionaries. `Freemium`
  - Claude Code: `claude mcp add --transport http --scope user cartesia-mcp https://mcp.cartesia.ai/mcp`
  - Codex: `codex mcp add cartesia --url https://mcp.cartesia.ai/mcp`
  - uvx: `uvx cartesia-mcp`

### MCP Tooling

- [FastMCP](https://github.com/PrefectHQ/fastmcp) - Python framework for building MCP servers, clients and interactive apps. `OSS`
  - uv: `uv add fastmcp`
- [MCP Python SDK](https://github.com/modelcontextprotocol/python-sdk) - Official Python SDK for building MCP servers and clients. `OSS`
  - uv: `uv add "mcp[cli]"`
- [MCP TypeScript SDK](https://github.com/modelcontextprotocol/typescript-sdk) - Official TypeScript SDK for building MCP servers and clients. `OSS`
  - npm: `npm install @modelcontextprotocol/server`
- [MCP Inspector](https://github.com/modelcontextprotocol/inspector) - Official developer tool for inspecting and testing MCP servers from a web UI, CLI or TUI. `OSS`
  - npx: `npx @modelcontextprotocol/inspector`
- [ContextForge](https://github.com/IBM/mcp-context-forge) - IBM's open-source registry and proxy that federates MCP, A2A and REST/gRPC APIs behind one endpoint. `OSS`
  - pip: `pip install mcp-contextforge-gateway`
- [Docker MCP Gateway](https://github.com/docker/mcp-gateway) - Docker CLI plugin that runs MCP servers in isolated containers behind a single gateway. `OSS`
  - Docker: `docker mcp gateway run`

**[⬆ back to top](#-contents)**

## 🧩 <a name="agent-skills--plugins"></a>Agent Skills & Plugins

Skill packs, plugins, subagents and rule files that teach coding agents new workflows, plus the tools to install them.

### Official Collections & Docs

- [Anthropic Skills](https://github.com/anthropics/skills) - Anthropic's own repository of Agent Skills for Claude, including the document skills (docx, pdf, pptx, xlsx), example skills and a skill template. `OSS`
  - Claude Code: `/plugin marketplace add anthropics/skills`
  - Claude Code: `/plugin install document-skills@anthropic-agent-skills`
- [Claude Code Plugins (official)](https://github.com/anthropics/claude-plugins-official) - Home of Anthropic's own Claude Code plugins and the claude-plugins-official marketplace that Claude Code registers by default. `OSS`
  - Claude Code: `/plugin install commit-commands@claude-plugins-official`
- [Vercel Agent Skills](https://github.com/vercel-labs/agent-skills) - Vercel's skill collection for coding agents, covering React and web design guidelines plus Vercel deployment and optimization. `OSS`
  - npx: `npx skills add vercel-labs/agent-skills`
- [Agent Skills Specification](https://agentskills.io) - Open specification and documentation for the SKILL.md format, originally developed by Anthropic and adopted across agent products. `OSS`
- [Google Skills](https://github.com/google/skills) - Google's official Agent Skills for its products and technologies, including Google Cloud. `OSS`
  - npx: `npx skills add google/skills`
- [Hugging Face Skills](https://github.com/huggingface/skills) - Hugging Face's skills for AI/ML tasks such as dataset creation, model training and evaluation, bootstrapped by the hf-cli skill. `OSS`
  - Claude Code: `/plugin marketplace add huggingface/skills`
  - Claude Code: `/plugin install hf-cli@huggingface-skills`
- [OpenAI Codex Plugins](https://github.com/openai/plugins) - OpenAI's curated collection of Codex plugin examples that bundle skills, MCP servers, agents and hooks, replacing the deprecated openai/skills repo. `Free`
- [Cloudflare Skills](https://github.com/cloudflare/skills) - Cloudflare's Agent Skills for building on Workers, the Agents SDK and the wider Cloudflare Developer Platform. `OSS`
  - Claude Code: `/plugin marketplace add cloudflare/skills`
  - Claude Code: `/plugin install cloudflare@cloudflare`
- [Microsoft Skills](https://github.com/microsoft/skills) - Microsoft's skills, custom agents, AGENTS.md templates and MCP configurations for agents working with Azure SDKs and Microsoft AI Foundry. `OSS`
  - npx: `npx skills add microsoft/skills`
- [Supabase Agent Skills](https://github.com/supabase/agent-skills) - Supabase's official Agent Skills for building with Supabase and following Postgres best practices. `OSS`
  - npx: `npx skills add supabase/agent-skills`
- [Stripe AI](https://github.com/stripe/ai) - Stripe's agent plugins and skills for building Stripe integrations with current best practices. `OSS`
  - Claude Code: `claude plugin install stripe@claude-plugins-official`
  - Codex: `codex plugin add stripe@openai-curated`
- [Expo Skills](https://github.com/expo/skills) - The Expo team's official agent skills for Expo Router, native UI, SDK upgrades and EAS builds, updates and workflows; the Claude Code plugin also adds the Expo MCP server. `OSS`
  - Claude Code: `claude plugin install expo@claude-plugins-official`
  - npx: `npx skills@latest add expo/skills --skill '*'`
- [Remotion Skills](https://github.com/remotion-dev/skills) - Remotion's official Agent Skills for creating, editing and rendering videos written in React with Remotion. `Freemium`
  - npx: `npx skills add remotion-dev/skills`
  - npx: `npx remotion skills add`
- [Obsidian Skills](https://github.com/obsidianmd/obsidian-skills) - Obsidian's official Agent Skills for working with Obsidian Markdown, Bases, JSON Canvas, the Obsidian CLI and vaults. `OSS`
  - Claude Code: `claude plugin marketplace add obsidianmd/obsidian-skills`
  - Claude Code: `claude plugin install obsidian@obsidian-skills`
  - npx: `npx skills add https://github.com/obsidianmd/obsidian-skills`
- [Trail of Bits Skills](https://github.com/trailofbits/skills) - Trail of Bits' plugin marketplace of security auditing, vulnerability research and verification skills for Claude Code and Codex. `OSS`
  - Claude Code: `/plugin marketplace add trailofbits/skills`
  - Codex: `codex plugin marketplace add trailofbits/skills`
- [Elephant-Goldfish Model](https://github.com/google/elephant-goldfish-model) - Google plugin that drafts software designs with project context and reviews them with fresh-context subagents. `OSS`
  - Claude Code: `claude plugin marketplace add google/elephant-goldfish-model`
  - Claude Code: `claude plugin install egm@egm`
  - Codex: `codex plugin marketplace add google/elephant-goldfish-model`
- [Angular Skills](https://github.com/angular/skills) - The Angular team's Agent Skills for generating idiomatic modern Angular code and scaffolding new Angular apps with the Angular CLI. `OSS`
  - npx: `npx skills add https://github.com/angular/skills`
- [Better Auth Skills](https://github.com/better-auth/skills) - Better Auth's Agent Skills for setting up authentication in TypeScript projects, covering best practices, email and password, two-factor, organizations and security. `Free`
  - npx: `npx skills add better-auth/skills`
- [Firecrawl Skills](https://github.com/firecrawl/skills) - Firecrawl's full catalog of Agent Skills for web search, scraping, crawling and browser interaction, plus skills for integrating the Firecrawl API and ready-made workflows. `OSS`
  - npx: `npx skills add firecrawl/skills`
  - npx: `npx -y firecrawl-cli@latest init`
- [Flutter Agent Plugins](https://github.com/flutter/agent-plugins) - The Flutter team's agent plugin with Flutter skills, rules and the Dart and Flutter MCP server, for testing, layouts, routing, localization and architecture. `OSS`
  - Claude Code: `claude plugin install dart-and-flutter@anthropic-plugin-directory`
  - Codex: `codex plugin marketplace add flutter/agent-plugins`
  - npx: `npx skills add flutter/agent-plugins --skill '*' --agent universal --yes`
- [Gemini Skills](https://github.com/google-gemini/gemini-skills) - Google's Agent Skills for building with the Gemini API, Live API and Gemini SDKs, packaged as a plugin for Claude Code, Codex, Cursor and Antigravity. `OSS`
  - Claude Code: `/plugin marketplace add google-gemini/gemini-skills`
  - Claude Code: `/plugin install gemini-skills@gemini-skills`
  - npx: `npx skills add google-gemini/gemini-skills --skill gemini-api-dev`
- [HashiCorp Agent Skills](https://github.com/hashicorp/agent-skills) - HashiCorp's Agent Skills and Claude Code plugins for Terraform and Packer, covering provider development, modules, tests, policy and image builds. `OSS`
  - Claude Code: `claude plugin marketplace add hashicorp/agent-skills`
  - Claude Code: `claude plugin install terraform@hashicorp`
  - npx: `npx skills add hashicorp/agent-skills`
- [LangChain Skills](https://github.com/langchain-ai/langchain-skills) - LangChain's plugin of skills for building agents with Deep Agents, LangGraph and LangChain and evaluating them with LangSmith, bundled with LangChain docs MCP servers. `OSS`
  - Claude Code: `claude plugin install langchain-skills --marketplace langchain-ai/langchain-skills`
  - Codex: `codex plugin marketplace add langchain-ai/langchain-skills`
  - npx: `npx skills add langchain-ai/langchain-skills --skill '*' --yes`
- [MongoDB Agent Skills](https://github.com/mongodb/agent-skills) - MongoDB's official Agent Skills for queries, schema design, query optimization, Atlas Search and Vector Search, with plugins that add the MongoDB MCP server. `OSS`
  - Claude Code: `/plugin install mongodb-atlas`
  - npx: `npx skills add mongodb/agent-skills`
- [Neon Agent Skills](https://github.com/neondatabase/agent-skills) - Neon's Agent Skills for its Postgres platform, covering branching, Neon Auth, object storage, functions and AI Gateway, with a plugin that adds the Neon MCP server. `OSS`
  - Claude Code: `/plugin marketplace add neondatabase/agent-skills`
  - Claude Code: `/plugin install neon-postgres@neon`
  - npx: `npx skills add neondatabase/agent-skills`
- [Prisma Skills](https://github.com/prisma/skills) - Prisma's Agent Skills for Prisma ORM, Prisma Postgres and Prisma Compute, covering the CLI, Client API, version upgrades, setup and deployment. `OSS`
  - npx: `npx skills add prisma/skills`
- [Sentry Skills](https://github.com/getsentry/skills) - Sentry's engineering team's own skills for code review, commits, PR writing, security review and skill authoring, published as a Claude Code plugin marketplace. `OSS`
  - Claude Code: `claude plugin marketplace add getsentry/skills`
  - Claude Code: `claude plugin install sentry-skills@sentry-skills`
  - npx: `npx skills add getsentry/skills`
- [AntV Chart Visualization Skills](https://github.com/antvis/chart-visualization-skills) - AntV's skills for picking and generating charts, G2 charts, G6 graphs, X6 diagram editors, infographics and narrative text visualizations. `OSS`
  - npx: `npx skills add antvis/chart-visualization-skills`
  - Claude Code: `/plugin marketplace add antvis/chart-visualization-skills`
- [Azure Skills Plugin](https://github.com/microsoft/azure-skills) - Microsoft's plugin of Azure skills for preparing, validating and deploying apps, diagnostics, cost and RBAC, wired to the Azure MCP Server and Foundry MCP. `OSS`
  - Claude Code: `/plugin install azure@claude-plugins-official`
  - Codex: `codex plugin marketplace add microsoft/azure-skills`
  - Gemini CLI: `gemini extensions install https://github.com/microsoft/azure-skills`
- [ClickHouse Agent Skills](https://github.com/ClickHouse/agent-skills) - ClickHouse's official skills with impact-ranked rules for schema design, queries and ingestion, an architecture advisor and chDB guidance. `OSS`
  - npx: `npx skills add clickhouse/agent-skills`
- [Databricks Agent Skills](https://github.com/databricks/databricks-agent-skills) - Databricks' skills and plugins for building apps, jobs and pipelines, Lakebase, Model Serving and Declarative Automation Bundles. `Free`
  - Claude Code: `/plugin marketplace add databricks/databricks-agent-skills`
  - Claude Code: `/plugin install databricks@databricks-agent-skills`
  - Codex: `codex plugin marketplace add databricks/databricks-agent-skills`
- [DuckDB Skills](https://github.com/duckdb/duckdb-skills) - DuckDB's Claude Code plugin with skills to query databases and any data file, search DuckDB docs and search past Claude Code sessions. `OSS`
  - Claude Code: `/plugin marketplace add duckdb/duckdb-skills`
  - Claude Code: `/plugin install duckdb-skills@duckdb-skills`
- [Apollo GraphQL Skills](https://github.com/apollographql/skills) - Apollo GraphQL's skills for Apollo Client, Server, iOS, Kotlin, Rover, GraphOS, Apollo MCP Server and GraphQL schema and operation design. `OSS`
  - npx: `npx skills add apollographql/skills`
  - Claude Code: `/plugin marketplace add apollographql/skills`
  - Claude Code: `/plugin install apollo-skills@apollo-marketplace`
- [MLflow Skills](https://github.com/mlflow/skills) - MLflow's skills for tracing, evaluating and improving AI agents with MLflow, from instrumenting code to trace analysis, metrics and evaluation. `OSS`
  - npx: `npx skills add mlflow/skills`
- [Mapbox Agent Skills](https://github.com/mapbox/mapbox-agent-skills) - Mapbox's skills for building map apps on web, iOS, Android and Flutter, covering performance, cartography, search, navigation, token security and migrations. `OSS`
  - Claude Code: `/plugin marketplace add mapbox/mapbox-agent-skills`
  - Claude Code: `/plugin install mapbox`
  - npx: `npx skills add mapbox/mapbox-agent-skills`
- [Modern Web Guidance](https://github.com/GoogleChrome/modern-web-guidance) - Skills from the Chrome, Edge, Firefox and MDN teams that steer coding agents to current web platform features, with browser compatibility data and a legacy-code scan. `OSS`
  - npx: `npx skills add GoogleChrome/modern-web-guidance`
  - Claude Code: `/plugin marketplace add GoogleChrome/modern-web-guidance`
  - Claude Code: `/plugin install modern-web-guidance@googlechrome`
- [Agent Toolkit for AWS](https://github.com/aws/agent-toolkit-for-aws) - AWS's plugins of skills and AWS MCP Server setup for building and deploying on AWS, building agents on Bedrock and AgentCore, data analytics and DevSecOps. `OSS`
  - Claude Code: `/plugin install aws-core@claude-plugins-official`
  - Claude Code: `/plugin install aws-agents@claude-plugins-official`
- [incident.io Skills](https://github.com/incident-io/skills) - incident.io's plugin that bundles its skills with the incident.io MCP server, for responding to incidents, on-call schedules and escalations, and writing investigation runbooks. `OSS`
  - Claude Code: `/plugin install incident-io@claude-plugins-official`
- [Canva Skills](https://github.com/canva-sdks/canva-skills) - Canva's skills on top of the Canva MCP server for creating, editing, resizing, autofilling and brand-checking designs such as social posts, flyers and ads. `OSS`
  - Claude Code: `/plugin marketplace add canva-sdks/canva-skills`
  - Claude Code: `/plugin install canva@canva-skills`
- [Pydantic Skills](https://github.com/pydantic/skills) - Pydantic's plugins for adding Logfire observability and querying telemetry, building agents with Pydantic AI and its harness, and validating data with Pydantic. `OSS`
  - Claude Code: `claude plugin marketplace add pydantic/skills`
  - Claude Code: `claude plugin install logfire@pydantic-skills`
  - Claude Code: `claude plugin install ai@pydantic-skills`
- [Clerk Skills](https://github.com/clerk/skills) - Clerk's Agent Skills for adding Clerk authentication to any framework, custom sign-in UI, user migration, the Clerk CLI and protecting MCP servers, with a plugin that adds the Clerk MCP server. `OSS`
  - Claude Code: `/plugin marketplace add clerk/skills`
  - Claude Code: `/plugin install clerk@clerk-skills`
  - npx: `npx skills add clerk/skills`
- [Pulumi Agent Skills](https://github.com/pulumi/agent-skills) - Pulumi's Agent Skills for writing and operating Pulumi programs and migrating Terraform, AWS CDK, CloudFormation and Azure ARM projects to Pulumi. `OSS`
  - Claude Code: `/plugin marketplace add pulumi/agent-skills`
  - Claude Code: `/plugin install pulumi`
  - Codex: `codex plugin marketplace add pulumi/agent-skills`
- [Auth0 Agent Skills](https://github.com/auth0/agent-skills) - Auth0's Agent Skills for adding Auth0 login to web, mobile, desktop and API projects, with one skill that detects the framework and loads the matching guide. `OSS`
  - Claude Code: `claude plugin install auth0@claude-plugins-official`
  - npx: `npx skills add auth0/agent-skills`
- [Elastic Agent Skills](https://github.com/elastic/agent-skills) - Elastic's Agent Skills for Elasticsearch, Kibana, Elastic Observability, Elastic Security and Elastic Cloud, covering ES|QL, index design, ingest, relevance tuning and alerting. `OSS`
  - Claude Code: `claude plugin marketplace add https://github.com/elastic/agent-skills`
  - Claude Code: `claude plugin install elastic-elasticsearch@elastic-agent-skills`

### Skill Managers & Directories

- [skills CLI](https://github.com/vercel-labs/skills) - Vercel Labs' command-line installer for the open agent skills ecosystem, supporting Claude Code, Codex, Cursor, OpenCode and dozens of other agents. `OSS`
  - npx: `npx skills add vercel-labs/agent-skills`
  - npx: `npx skills find`
- [skills.sh](https://skills.sh) - Vercel-run directory and leaderboard of agent skills, ranked by anonymous install telemetry from the skills CLI. `Free`
- [GitHub CLI gh skill](https://cli.github.com/manual/gh_skill) - GitHub CLI command group (in preview) for installing, searching, previewing, updating and publishing agent skills from GitHub repositories. `OSS`
  - GitHub CLI: `gh skill install github/awesome-copilot git-commit`
  - GitHub CLI: `gh skill search terraform`
- [Claude Marketplace Plugins](https://claude.com/plugins) - Anthropic's web catalog of plugins for Claude and Claude Code that bundle tools, skills and integrations. `Free`
- [ClawHub](https://clawhub.ai) - Public registry for publishing, versioning and installing skills and plugins for OpenClaw agents. `OSS`
  - npm: `npm i -g clawhub`
- [Skill Seekers](https://github.com/yusufkaraaslan/Skill_Seekers) - Python CLI and MCP server that turns documentation sites, GitHub repos, PDFs, videos and other sources into Claude skills or RAG-ready data. `OSS`
  - pip: `pip install skill-seekers`
- [SkillSpector](https://github.com/NVIDIA/SkillSpector) - NVIDIA's security scanner that checks agent skills for prompt injection, data exfiltration, malicious code and supply-chain risks before installation. `OSS`
  - pip: `python -m pip install --upgrade skillspector`
  - uv: `uv tool install --python 3.13 git+https://github.com/NVIDIA/skillspector.git`

### Community Skill Packs

- [Matt Pocock Skills](https://github.com/mattpocock/skills) - Matt Pocock's small, composable engineering skills for planning, TDD, triage and code review with any coding agent. `OSS`
  - Claude Code: `claude plugin install mattpocock-skills@claude-plugins-official`
- [Superpowers](https://github.com/obra/superpowers) - Software development methodology for coding agents built from composable skills for brainstorming, planning, TDD and subagent-driven development. `OSS`
  - Claude Code: `/plugin install superpowers@claude-plugins-official`
- [ECC](https://github.com/affaan-m/ECC) - Large engineering system of skills, agents, commands and hooks for Claude Code and Codex, formerly named everything-claude-code. `OSS`
  - Claude Code: `/plugin marketplace add https://github.com/affaan-m/ECC`
  - Claude Code: `/plugin install ecc@ecc`
- [UI UX Pro Max](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill) - Design-intelligence skill that generates tailored design systems from a searchable database of styles, palettes and font pairings. `OSS`
  - Claude Code: `/plugin marketplace add nextlevelbuilder/ui-ux-pro-max-skill`
  - Claude Code: `/plugin install ui-ux-pro-max@ui-ux-pro-max-skill`
- [gstack](https://github.com/garrytan/gstack) - Garry Tan's slash-command roles for Claude Code and Codex that review diffs, run browser QA, guard destructive commands and ship PRs. `OSS`
  - git: `git clone --single-branch --depth 1 https://github.com/garrytan/gstack.git ~/.claude/skills/gstack && cd ~/.claude/skills/gstack && ./setup`
- [Taste Skill](https://github.com/Leonxlnx/taste-skill) - Agent Skill that pushes coding agents toward professional website design instead of generic landing pages. `OSS`
  - npx: `npx skills add https://github.com/Leonxlnx/taste-skill --skill "design-taste-frontend"`
- [Caveman](https://github.com/JuliusBrussee/caveman) - Skill and plugin that makes agents answer in terse language to cut output tokens while keeping code exact. `OSS`
  - npx: `npx skills add JuliusBrussee/caveman -g`
  - Claude Code: `claude plugin marketplace add JuliusBrussee/caveman && claude plugin install caveman@caveman`
- [Impeccable](https://github.com/pbakaus/impeccable) - Frontend design skills with critique and audit commands plus a CLI detector for common AI-generated design flaws. `OSS`
  - npx: `npx impeccable install`
- [Addy Osmani Agent Skills](https://github.com/addyosmani/agent-skills) - Addy Osmani's 26 production-grade engineering skills covering spec, plan, build, test, review and ship phases. `OSS`
  - Claude Code: `/plugin marketplace add addyosmani/agent-skills`
  - Claude Code: `/plugin install agent-skills@addy-agent-skills`
- [Marketing Skills](https://github.com/coreyhaines31/marketingskills) - Corey Haines' skills for marketing work such as conversion optimization, copywriting, SEO and analytics. `OSS`
  - npx: `npx skills add coreyhaines31/marketingskills`
- [Callstack React Native Skills](https://github.com/callstackincubator/agent-skills) - Callstack's React Native skills for performance, React Navigation, upgrades, library creation and brownfield migration. `OSS`
  - npx: `npx skills@latest add callstackincubator/agent-skills --skill react-native-best-practices`
- [ffmpeg-skill](https://github.com/kajisho5/ffmpeg-skill) - Local FFmpeg toolkit for coding agents, as a skill or MCP server: probes media, finds scene changes, silence and black or frozen frames, builds contact sheets and checks its own edits. `OSS`
  - npx: `npx ffmpeg-skill`
- [Scientific Agent Skills](https://github.com/K-Dense-AI/scientific-agent-skills) - K-Dense's collection of 177 Agent Skills for scientific libraries, databases and research workflows. `OSS`
  - npx: `npx skills add K-Dense-AI/scientific-agent-skills`
  - GitHub CLI: `gh skill install K-Dense-AI/scientific-agent-skills --agent claude-code`
- [Emil Kowalski Skills](https://github.com/emilkowalski/skills) - Emil Kowalski's design engineering skills for building, reviewing and improving UI animations and interfaces. `OSS`
  - npx: `npx skills@latest add emilkowalski/skills`
  - Claude Code: `/plugin marketplace add emilkowalski/skills`
  - Claude Code: `/plugin install emil@emilkowalski`
- [Humanizer](https://github.com/blader/humanizer) - Agent skill that rewrites text to remove 26 common signs of AI-generated writing, based on Wikipedia's guide. `OSS`
  - Claude Code: `/plugin marketplace add blader/humanizer`
  - Claude Code: `/plugin install humanizer@humanizer`
  - Codex: `npx skills add blader/humanizer --global --agent codex`
- [Planning with Files](https://github.com/OthmanAdi/planning-with-files) - Skill and hooks that keep an agent's plan, findings and progress in Markdown files to survive /clear and compaction. `OSS`
  - Claude Code: `/plugin marketplace add OthmanAdi/planning-with-files`
  - Claude Code: `/plugin install planning-with-files@planning-with-files`
  - npx: `npx skills add OthmanAdi/planning-with-files --skill planning-with-files -g`
- [PM Skills](https://github.com/phuryn/pm-skills) - Plugin marketplace of product management skills and chained workflows for discovery, strategy, PRDs, launches and growth. `OSS`
  - Claude Code: `claude plugin marketplace add phuryn/pm-skills`
  - Claude Code: `claude plugin install pm-product-discovery@pm-skills`
  - Codex: `codex plugin marketplace add phuryn/pm-skills`
- [last30days](https://github.com/mvanhorn/last30days-skill) - Agent skill that researches a topic across Reddit, X, YouTube, Hacker News, Polymarket and other sources from the last 30 days and writes one brief. `OSS`
  - Claude Code: `/plugin marketplace add mvanhorn/last30days-skill`
  - Claude Code: `/plugin install last30days`
  - npx: `npx skills add mvanhorn/last30days-skill -g`
- [Archify](https://github.com/tt-a1i/archify) - Agent skill that turns a description or a codebase into validated interactive HTML diagrams, one-page explainers and PR walkthroughs. `OSS`
- [Diagram Design](https://github.com/cathrynlavery/diagram-design) - Agent skill that draws 54 diagram types as self-contained HTML and SVG files in an editorial style that can match your brand. `OSS`
  - npx: `npx skills add cathrynlavery/diagram-design`
  - Claude Code: `/plugin marketplace add cathrynlavery/diagram-design`
  - Claude Code: `/plugin install diagram-design@diagram-design`
- [HyperFrames](https://github.com/heygen-com/hyperframes) - HeyGen's open-source framework and agent skills for making and editing videos as HTML and rendering them to MP4. `OSS`
  - npx: `npx skills add heygen-com/hyperframes`
  - Claude Code: `claude plugin marketplace add heygen-com/hyperframes`
  - Claude Code: `claude plugin install hyperframes@hyperframes`

### Claude Code Plugins, Subagents & Hooks

- [Agency Agents](https://github.com/msitarzewski/agency-agents) - Roster of 230+ specialist agent definitions organized by division, installable into Claude Code, Cursor, Codex and other tools. `OSS`
  - Homebrew: `brew install --cask msitarzewski/agency-agents/agency-agents`
- [claude-mem](https://github.com/thedotmack/claude-mem) - Persistent memory plugin that records session observations through hooks and loads a compact index of them into later sessions. `OSS`
  - npx: `npx claude-mem install`
- [wshobson/agents](https://github.com/wshobson/agents) - Marketplace of 93 plugins with 199 agents, 185 skills and 103 commands, generated for Claude Code, Codex, Cursor and other harnesses. `OSS`
  - Claude Code: `/plugin marketplace add wshobson/agents`
  - Claude Code: `/plugin install python-development@claude-code-workflows`
- [oh-my-claudecode](https://github.com/Yeachan-Heo/oh-my-claudecode) - Multi-agent orchestration plugin for Claude Code with autopilot and team modes. `OSS`
  - Claude Code: `/plugin marketplace add https://github.com/Yeachan-Heo/oh-my-claudecode`
  - Claude Code: `/plugin install oh-my-claudecode`
- [Claude Code Templates](https://github.com/davila7/claude-code-templates) - Open catalog and CLI for installing Claude Code skills, subagents, slash commands, hooks, MCP servers and settings. `OSS`
  - npx: `npx claude-code-templates@latest`
- [Claude HUD](https://github.com/jarrodwatts/claude-hud) - Claude Code statusline plugin showing context usage, rate limits, active tools, running agents and todo progress. `OSS`
  - Claude Code: `/plugin marketplace add jarrodwatts/claude-hud`
  - Claude Code: `/plugin install claude-hud`
- [Awesome Claude Code Subagents](https://github.com/VoltAgent/awesome-claude-code-subagents) - VoltAgent's collection of specialized Claude Code subagents across 10 categories, packaged as installable plugins. `OSS`
  - Claude Code: `claude plugin marketplace add VoltAgent/awesome-claude-code-subagents`
- [Ponytail](https://github.com/DietrichGebert/ponytail) - Skill and plugin that makes coding agents reuse existing code, the standard library and native features before writing new code. `OSS`
  - Claude Code: `/plugin marketplace add DietrichGebert/ponytail`
  - Claude Code: `/plugin install ponytail@ponytail`
- [Understand Anything](https://github.com/Egonex-AI/Understand-Anything) - Claude Code plugin that builds an explorable knowledge graph of a codebase with a multi-agent pipeline and a local dashboard. `OSS`
  - Claude Code: `/plugin marketplace add Egonex-AI/Understand-Anything`
  - Claude Code: `/plugin install understand-anything`
  - Copilot CLI: `copilot plugin install Egonex-AI/Understand-Anything:understand-anything-plugin`

### Rules & Instruction Files

- [AGENTS.md](https://agents.md) - Open Markdown format for giving coding agents project instructions, stewarded by the Agentic AI Foundation under the Linux Foundation. `OSS`
- [Claude Code Memory (CLAUDE.md)](https://code.claude.com/docs/en/memory) - Official documentation for CLAUDE.md files, AGENTS.md support, .claude/rules and auto memory in Claude Code. `Free`
  - Claude Code: `/init`
- [Karpathy-Inspired Claude Code Guidelines](https://github.com/multica-ai/andrej-karpathy-skills) - Single CLAUDE.md file of coding guidelines derived from Andrej Karpathy's observations on LLM coding pitfalls. `OSS`
- [claude-code-best-practice](https://github.com/shanraisshan/claude-code-best-practice) - Reference repository of Claude Code concepts, tips and workflows for CLAUDE.md, skills, subagents, commands and hooks. `OSS`
- [Awesome GitHub Copilot](https://github.com/github/awesome-copilot) - GitHub's community-created collection of custom instructions, agents, skills, hooks and plugins for GitHub Copilot. `OSS`
  - Copilot CLI: `copilot plugin marketplace add github/awesome-copilot`
- [awesome-cursorrules](https://github.com/PatrickJS/awesome-cursorrules) - Collection of Cursor project rule files (.mdc) organized by framework, language and workflow. `OSS`

### Curated Lists

- [awesome-claude-skills (Composio)](https://github.com/ComposioHQ/awesome-claude-skills) - Curated list of Claude Skills and plugins that also work across Codex, Cursor, Gemini CLI and other agents. `OSS`
- [awesome-claude-code](https://github.com/hesreallyhim/awesome-claude-code) - Hand-picked list of Claude Code skills, agents, status lines, hooks, slash commands and tooling. `Free` `NC`
- [awesome-agent-skills](https://github.com/VoltAgent/awesome-agent-skills) - Curated list of official and community Agent Skills from engineering teams, compatible with many coding agents. `OSS`

**[⬆ back to top](#-contents)**

## 🤖 <a name="agent-frameworks"></a>Agent Frameworks

SDKs and frameworks for building your own agents, and agents that drive a browser or a desktop.

### Frameworks & SDKs

- [Claude Agent SDK](https://code.claude.com/docs/en/agent-sdk/overview) - The agent harness behind Claude Code, packaged as Python and TypeScript SDKs for building custom agents. `Free`
  - npm: `npm install @anthropic-ai/claude-agent-sdk`
  - pip: `pip install claude-agent-sdk`
- [OpenAI Agents SDK](https://github.com/openai/openai-agents-python) - Lightweight Python framework for multi-agent workflows with handoffs, guardrails and tracing. `OSS`
  - pip: `pip install openai-agents`
- [LangGraph](https://github.com/langchain-ai/langgraph) - Low-level framework for building stateful, long-running agents as graphs. `OSS`
  - pip: `pip install -U langgraph`
- [CrewAI](https://github.com/crewAIInc/crewAI) - Python framework for orchestrating teams of role-playing autonomous agents. `OSS`
  - uv: `uv tool install crewai`
- [Mastra](https://github.com/mastra-ai/mastra) - TypeScript framework for agents, workflows, RAG and evals. `OSS`
  - npm: `npm create mastra@latest`
- [Pydantic AI](https://github.com/pydantic/pydantic-ai) - Type-safe Python agent framework from the Pydantic team. `OSS`
  - pip: `pip install pydantic-ai`
  - uv: `uv add pydantic-ai`
- [Google ADK](https://github.com/google/adk-python) - Google's Agent Development Kit for building, evaluating and deploying agents in Python. `OSS`
  - pip: `pip install google-adk`
- [AI SDK](https://github.com/vercel/ai) - Vercel's TypeScript toolkit for LLM apps and agents with a unified provider API. `OSS`
  - npm: `npm install ai`
- [smolagents](https://github.com/huggingface/smolagents) - Hugging Face's minimal library for agents that think in code. `OSS`
  - pip: `pip install "smolagents[toolkit]"`

### Browser & Computer-Use Agents

- [Comet](https://www.perplexity.ai/comet) - Perplexity's AI browser with a built-in assistant that summarizes pages, navigates sites and completes tasks. `Free`
- [Claude in Chrome](https://claude.com/chrome) - Chrome extension that lets Claude read, click, type and fill forms in your signed-in browser. `Paid`
- [Dia](https://www.diabrowser.com) - AI-first browser from The Browser Company that answers questions and works across your tabs; AI features need a paid plan after a 14-day trial. `Freemium`
- [Browser Use](https://github.com/browser-use/browser-use) - Python library that lets LLM agents control a real browser to complete web tasks. `OSS`
  - pip: `pip install 'browser-use==1.0.12'`
  - uv: `uv add 'browser-use==1.0.12'`
- [Stagehand](https://github.com/browserbase/stagehand) - Browserbase's SDK mixing code and natural-language actions for browser automation. `OSS`
  - pnpm: `pnpm add @browserbasehq/stagehand 'zod@~4.4.3'`
  - pip: `pip install stagehand`
- [Claude Computer Use](https://platform.claude.com/docs/en/agents-and-tools/tool-use/computer-use-tool) - Claude API tool for controlling a desktop through screenshots, mouse and keyboard. `Paid`

**[⬆ back to top](#-contents)**

## 🧠 <a name="open-models--local-ai"></a>Open Models & Local AI

Open-weight models and the tools to run them on your own hardware.

### Open-Weight Model Families

- [Qwen](https://qwen.ai) - Alibaba's open-weight LLM and multimodal family, latest Qwen4 (Qwen4-35B-A3B, Dec 2026) and Qwen3.8 series. `OSS`
  - Ollama: `ollama run qwen4`
- [DeepSeek](https://www.deepseek.com) - Open-weight MoE reasoning and chat models, latest DeepSeek-V4.1-Flash and V4-Pro. `OSS`
  - Ollama cloud: `ollama run deepseek-v4.1-flash:cloud`
- [Mistral AI Models](https://mistral.ai/models) - French lab's open-weight models including Mistral Large 4 (1T MoE), Timestral and multimodal embeddings. `OSS`
  - Ollama cloud: `ollama run mistral-large-4:cloud`
- [Gemma](https://ai.google.dev/gemma) - Google's lightweight open models, latest Gemma 4 (E2B to 31B) plus MedGemma 2 and EmbeddingGemma 2 variants. `OSS`
  - Ollama: `ollama run gemma4`
- [gpt-oss](https://openai.com/open-models) - OpenAI's open-weight reasoning models gpt-oss-120b and gpt-oss-20b. `OSS`
  - Ollama: `ollama run gpt-oss`
- [Llama](https://www.llama.com) - Meta's open-weight model family, latest Llama 4 Scout and Maverick (no new Llama weights since 2025-04). `Free`
  - Ollama: `ollama run llama4`
- [Kimi](https://huggingface.co/moonshotai) - Moonshot AI's open-weight agentic MoE models, latest Kimi K3.1 Pro. `OSS`
  - Ollama cloud: `ollama run kimi-k3.1-pro:cloud`
- [GLM](https://huggingface.co/zai-org) - Z.ai's open-weight GLM models for coding and agents, latest GLM-5.3. `OSS`
  - Ollama cloud: `ollama run glm-5.3:cloud`

### Local Inference & Serving

- [Ollama](https://ollama.com) - Command-line tool and local server for downloading and running open models with one command. `OSS`
  - macOS/Linux: `curl -fsSL https://ollama.com/install.sh | sh`
  - Windows: `irm https://ollama.com/install.ps1 | iex`
- [llama.cpp](https://github.com/ggml-org/llama.cpp) - C/C++ inference engine for GGUF models on CPUs and GPUs that underpins most local runners. `OSS`
  - macOS/Linux: `curl -LsSf https://llama.app/install.sh | sh`
  - Windows: `irm https://llama.app/install.ps1 | iex`
- [LM Studio](https://lmstudio.ai) - Desktop app for discovering, running and serving local models with an OpenAI-compatible API. `Free`
  - macOS/Linux: `curl -fsSL https://lmstudio.ai/install.sh | bash`
  - Windows: `irm https://lmstudio.ai/install.ps1 | iex`
- [Jan](https://jan.ai) - Open-source offline ChatGPT-style desktop app that runs local models or connects to remote APIs. `OSS`
  - Linux: `flatpak install flathub ai.jan.Jan`
- [vLLM](https://docs.vllm.ai) - High-throughput LLM serving engine with PagedAttention and an OpenAI-compatible server. `OSS`
  - uv: `uv pip install vllm --torch-backend=auto`
- [SGLang](https://docs.sglang.ai) - Fast serving framework for LLMs and vision-language models with RadixAttention prefix caching. `OSS`
  - uv: `uv pip install --prerelease=allow sglang`
  - Docker: `docker pull lmsysorg/sglang:latest`
- [MLX LM](https://github.com/ml-explore/mlx-lm) - Apple's package for running and fine-tuning LLMs on Apple silicon via the MLX framework. `OSS`
  - pip: `pip install mlx-lm`
- [LocalAI](https://github.com/mudler/LocalAI) - Self-hosted drop-in replacement for the OpenAI API that runs text, image and audio models locally. `OSS`
  - macOS/Linux: `curl -sSL https://localai.io/install.sh | sh`

### Model Hubs & Gateways

- [Hugging Face](https://huggingface.co) - Central hub for open models, datasets and Spaces, plus the Transformers library. `Freemium`
  - macOS/Linux: `curl -LsSf https://hf.co/cli/install.sh | bash`
  - Windows: `powershell -ExecutionPolicy ByPass -c "irm https://hf.co/cli/install.ps1 | iex"`
- [OpenRouter](https://openrouter.ai) - Unified API and marketplace that routes requests to hundreds of open and proprietary models. `Paid`
  - npm: `npm install @openrouter/sdk`
  - pip: `pip install openrouter`
- [LiteLLM](https://docs.litellm.ai) - Python SDK and proxy that calls 100+ LLM APIs in the OpenAI format with budgets and fallbacks. `OSS`
  - macOS/Linux: `curl -fsSL https://raw.githubusercontent.com/BerriAI/litellm/main/litellm/scripts/quickstart.sh | sh`
  - uv: `uv add litellm`

**[⬆ back to top](#-contents)**

## 🛠️ <a name="llm-developer-tools"></a>LLM Developer Tools

APIs, RAG, vector databases, evaluation, observability and fine-tuning.

### RAG & Vector Databases

- [LlamaIndex](https://www.llamaindex.ai) - Framework for connecting LLMs to private data with ingestion, indexing and retrieval pipelines. `OSS`
  - pip: `pip install llama-index`
- [LangChain](https://github.com/langchain-ai/langchain) - Framework for building LLM applications and agents from composable components and integrations. `OSS`
  - pip: `pip install -U langchain`
  - uv: `uv add langchain`
- [Qdrant](https://qdrant.tech) - Rust vector database and similarity search engine with filtering and hybrid search. `OSS`
  - Docker: `docker run -p 6333:6333 qdrant/qdrant`
- [Chroma](https://www.trychroma.com) - Open-source embedding database aimed at simple AI application development. `OSS`
  - pip: `pip install chromadb`
  - npm: `npm install chromadb @chroma-core/default-embed`
- [pgvector](https://github.com/pgvector/pgvector) - PostgreSQL extension for vector similarity search alongside relational data. `OSS`
  - Homebrew: `brew install pgvector`
  - Docker: `docker pull pgvector/pgvector:pg19-trixie`
- [Milvus](https://milvus.io) - Cloud-native vector database built for billion-scale similarity search. `OSS`
  - pip: `pip install -U pymilvus`
- [LanceDB](https://lancedb.com) - Embedded, serverless multimodal vector database built on the Lance columnar format. `OSS`
  - pip: `pip install lancedb`
  - npm: `npm install @lancedb/lancedb`

### Evaluation & Observability

- [Langfuse](https://langfuse.com) - Open-source LLM engineering platform for tracing, prompt management, evals and metrics. `OSS`
  - pip: `pip install langfuse`
- [promptfoo](https://www.promptfoo.dev) - CLI and library for testing prompts, comparing models and red-teaming LLM apps. `OSS`
  - npm: `npm install -g promptfoo`
  - Homebrew: `brew install promptfoo`
- [DeepEval](https://github.com/confident-ai/deepeval) - Pytest-style framework for unit-testing LLM outputs with research-backed metrics. `OSS`
  - pip: `pip install -U deepeval`
- [Arize Phoenix](https://github.com/Arize-ai/phoenix) - Source-available (Elastic License 2.0) AI observability tool for tracing, evaluating and troubleshooting LLM apps. `Free`
  - pip: `pip install arize-phoenix`
  - uv: `uvx arize-phoenix serve`
- [lm-evaluation-harness](https://github.com/EleutherAI/lm-evaluation-harness) - EleutherAI's standard framework for few-shot benchmark evaluation of language models. `OSS`
  - pip: `pip install "lm_eval[hf]