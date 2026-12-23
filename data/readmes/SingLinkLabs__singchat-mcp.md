# SingChat MCP

**English** | [简体中文](./README.zh-CN.md) | [繁體中文](./README.zh-TW.md) | [日本語](./README.ja.md) | [한국어](./README.ko.md) | [Français](./README.fr.md) | [Português](./README.pt.md) | [Español](./README.es.md) | [العربية](./README.ar.md) | [Русский](./README.ru.md) | [ไทย](./README.th.md) | [हिन्दी](./README.hi.md) | [اردو](./README.ur.md)

> Free live chat + AI support agent for your website. Set it up from **Claude Code, Cursor, ChatGPT, Grok, or Gemini**. No signup.

[![MCP Registry](https://img.shields.io/badge/MCP%20Registry-org.singchat%2Fsingchat-6E56CF)](https://registry.modelcontextprotocol.io/?search=org.singchat)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](./LICENSE)

**Endpoint:** `https://mcp.singchat.org`

SingChat MCP lets any MCP-capable AI assistant create a free SingChat workspace, drop a live-chat widget on your website, and then manage conversations, train the AI, and read analytics, all from your editor or chat app. One command to start, then claim the workspace in your browser to manage it.

Landing page: **https://mcp.singchat.org**

---

## Quick start

### Claude Code

```bash
claude mcp add --transport http singchat https://mcp.singchat.org
```

Then ask your assistant: *"Set up SingChat for my website."* `singchat_setup` creates a free workspace and returns a ready-to-paste embed snippet plus a short-lived, single-use browser claim link. Open that link to choose your own login details; after claiming, the browser shows the MCP key once. Passwords and long-lived keys are never returned to the model or placed in the URL. The link expires after 15 minutes. After claiming, add the key to your MCP client configuration as the header `Authorization: Bearer <MCP key>`; do not paste it into the chat.

### Cursor

Add to `~/.cursor/mcp.json`:

```json
{
  "mcpServers": {
    "singchat": {
      "url": "https://mcp.singchat.org"
    }
  }
}
```

### ChatGPT

Settings, enable **Developer mode**, then add a remote MCP connector with the URL above. It also works as a `search` / `fetch` connector for company knowledge and deep research.

### Grok (xAI)

`grok.com/connectors`, **New Connector**, **Custom**, then paste the URL above. Grok discovers the tools automatically.

### Gemini (Gemini CLI)

Add the same URL to the `mcpServers` block in Gemini CLI's `settings.json`:

```json
{
  "mcpServers": {
    "singchat": {
      "url": "https://mcp.singchat.org"
    }
  }
}
```

The consumer Gemini app has no "add MCP" button yet, so use the Gemini CLI.

### Any stdio-only client

```bash
npx mcp-remote https://mcp.singchat.org
```

> **Works beyond the command line.** MCP is just an HTTPS endpoint, so it also works wherever the client app supports MCP, including **Claude Desktop (Mac/Windows)**, **ChatGPT desktop**, **claude.ai**, and **ChatGPT on the web**. Use the same URL, `https://mcp.singchat.org`.

---

## What you can do

Connected with your MCP key, your assistant gets the tools below. Every tool acts only on the workspace bound to your API key, no tenant argument is ever accepted.

| Tool | What it does |
| --- | --- |
| `singchat_setup` | Create a free workspace and return its embed snippet plus a short-lived, single-use browser claim link |
| `get_embed_snippet` | Get the HTML / React / Next embed code for your workspace |
| `claim_account` | Get a fresh claim link for an older, unclaimed workspace that already has an API key |
| `list_conversations` / `get_conversation` | Browse and read visitor conversations |
| `reply_to_conversation` / `resolve_conversation` | Reply live and close threads without leaving your editor |
| `add_knowledge` | Crawl a website or add Q&A pairs to train the AI (RAG) |
| `list_knowledge` / `search_knowledge` | Inspect training status and retrieve knowledge |
| `configure_agent` / `set_keywords` | Tune the AI agent, model, and prompt; add keyword auto-replies (on plans that include them) |
| `manage_faq` | Create / update / delete FAQ items |
| `get_analytics` | Conversation, message, and resolution stats |
| `search` / `fetch` | OpenAI-compatible tools so the same URL works as a ChatGPT connector |
| `ping` | Health check |

---

## Why SingChat

- **Free tier, no signup** to start. The `singchat_setup` flow provisions a real workspace instantly.
- **AI support agent** with website-crawl + Q&A training (RAG), keyword rules, and human handoff.
- **Embed on any platform.** A full-screen WebView embed that drops SingChat into any mobile or desktop app (connect once, it auto-updates), a one-script-tag web widget for any site, plus a Telegram channel.
- **50 languages**, white-label branding, and a hosted platform, nothing to self-host.

## Links

- **Landing:** https://mcp.singchat.org
- **Docs:** https://singchat.org/docs/mcp
- **MCP Registry:** [`org.singchat/singchat`](https://registry.modelcontextprotocol.io/?search=org.singchat)
- **Website:** https://singchat.org

## License

MIT, see [LICENSE](./LICENSE). This repository holds the public manifest, examples, and documentation for the hosted SingChat MCP server.
