<p align="center">
  <img width="120" alt="Explyt logo" src="assets/explyt-logo.png">
</p>

<h1 align="center">Explyt</h1>

<p align="center">
  <b>Developer agents and top models on one subscription that costs less than the others.</b><br>
  Explyt's own agents, Claude Code, Codex or any ACP agent — in your JetBrains IDE, in the terminal and in the tools you already use.
</p>

<p align="center">
  <a href="https://plugins.jetbrains.com/plugin/35626-explyt-ai-agent"><img src="https://img.shields.io/jetbrains/plugin/v/35626?label=JetBrains%20plugin&logo=jetbrains&style=flat-square" alt="JetBrains Plugin Version"></a>
  <a href="https://plugins.jetbrains.com/plugin/35626-explyt-ai-agent"><img src="https://img.shields.io/jetbrains/plugin/d/35626?style=flat-square" alt="JetBrains Plugin Downloads"></a>
  <a href="https://explyt.ai/docs/"><img src="https://img.shields.io/badge/docs-explyt.ai-37C171?style=flat-square" alt="Docs"></a>
  <a href="https://discord.gg/WfJ84YSknF"><img src="https://img.shields.io/discord/1246052956252668044?label=Discord&logo=discord&logoColor=white&style=flat-square" alt="Discord"></a>
</p>

<p align="center">
  <a href="https://app.explyt.ai"><b>Get started free</b></a>
  ·
  <a href="https://explyt.ai/pricing">Pricing</a>
  ·
  <a href="https://explyt.ai/docs/">Docs</a>
  ·
  <a href="https://discord.gg/WfJ84YSknF">Discord</a>
  ·
  <a href="https://github.com/explyt/explyt/issues/new/choose">Report an issue</a>
</p>

---

## One subscription, every entry point

All Explyt products share one plan and one credit balance. Pick the one that fits how you work, or use them all.

| | Product | What it is | Start |
|---|---|---|---|
| 🧩 | **[Explyt JetBrains Plugin](#explyt-jetbrains-plugin)** | Explyt, Claude Code, Codex or any ACP agent in a chat inside any JetBrains IDE | [Install from Marketplace](https://plugins.jetbrains.com/plugin/35626-explyt-ai-agent) |
| ⌨️ | **[Explyt CLI](#explyt-cli)** | A terminal agent with subagents, memory, skills, MCP, hooks and workflows | [One-line install](#install-explyt-cli) |
| 🔑 | **[Explyt Gateway](#explyt-gateway)** | One OpenAI- and Anthropic-compatible URL and key for Claude Code, Cursor, Cline, OpenCode and more | [Get an API key](https://app.explyt.ai) |
| 🖥️ | **Explyt Desktop** | An agent for everyday office work | [Coming soon](https://explyt.ai/desktop) |

## Explyt JetBrains Plugin

<p align="center">
  <a href="assets/explyt-jetbrains-plugin-demo.mp4"><img width="420" src="assets/explyt-jetbrains-plugin-demo.gif" alt="Explyt JetBrains Plugin: the agent connects an MCP server on request"></a>
</p>

AI agents inside your JetBrains IDE. Run the Explyt agent on your Explyt plan, or bring Claude Code, Codex, OpenCode, Qwen Code, Gemini CLI and other ACP agents with their own subscriptions — Explyt credits are not spent.

- **Comments right in the code.** Leave comments on lines, as in a pull request review, and send them to the agent in one message.
- **Changes in plain sight.** See every edited file in Changes. Accept all edits or roll them back.
- **Several tasks side by side.** Chats in editor tabs, a Git worktree per task, status marks where the agent needs you.
- **Permission before action.** Allow a command once, for the session, or decline.
- **Subagents and background tasks.** Follow and stop them in the Tasks tab.
- **Free model.** 300 requests a day per device, no credits spent.

Works in IntelliJ IDEA, PyCharm, WebStorm, GoLand, PhpStorm, Rider, CLion, RubyMine, RustRover, DataGrip and Android Studio.

[Product page](https://explyt.ai/jetbrains-plugin) · [Docs](https://explyt.ai/docs/category/jetbrains-plugin) · [Install](https://plugins.jetbrains.com/plugin/35626-explyt-ai-agent)

## Explyt CLI

<p align="center">
  <a href="assets/explyt-cli-demo.mp4"><img width="720" src="assets/explyt-cli-demo.gif" alt="Explyt CLI finds and fixes failing unit tests"></a>
</p>

A terminal agent with models from every major lab on one balance. Works with any editor, on a server and in CI.

- **Switch models with `/model`**, or let router models (`autobalanced`, `autofrontier`) pick one per step so simple steps cost less.
- **Subagents, workflows and background commands** for large tasks.
- **AGENTS.md, skills, rules, MCP and hooks** — Claude Code hooks work as is.
- **The agent configures itself.** Ask it to connect an MCP server or write a skill.
- **Your own provider or gateway**, a local model, control from Telegram.

### Install Explyt CLI

```bash
# macOS and Linux
curl --proto '=https' --tlsv1.2 -fsSL https://explyt.ai/cli/install.sh | sh
```

```powershell
# Windows
powershell -ExecutionPolicy ByPass -c "irm https://explyt.ai/cli/install.ps1 | iex"
```

[Product page](https://explyt.ai/cli) · [Docs](https://explyt.ai/docs/cli)

## Explyt Gateway

Use your Explyt balance in the tools you already have. One URL and one key for Claude Code, Claude Desktop, Cursor, Cline, Kilo Code, OpenCode and anything that speaks OpenAI Chat Completions, OpenAI Responses or Anthropic Messages.

For example, Claude Code in `~/.claude/settings.json`:

```json
{
  "env": {
    "ANTHROPIC_BASE_URL": "https://api.explyt.ai/openai/api",
    "ANTHROPIC_API_KEY": "<YOUR_API_KEY>",
    "CLAUDE_CODE_ENABLE_GATEWAY_MODEL_DISCOVERY": 1
  }
}
```

Get the key in your [account](https://app.explyt.ai). [Product page](https://explyt.ai/gateway) · [Connection guides](https://explyt.ai/docs/explyt/connect)

## Models

Anthropic, OpenAI, Google, DeepSeek, Qwen, Kimi, GLM and MiniMax on one balance. Start with a fast model and hand the hard part to a frontier one in the same chat.

A credit is a virtual dollar of model usage. Start free; paid plans start at $20 a month; subscription credits expire with the plan period, Flex credits never expire. See [pricing](https://explyt.ai/pricing).

## Teams and Enterprise

From a five-person team on one bill to a self-hosted deployment with your own models:

- **Cloud** — seats, per-user limits, spending reports and one bill.
- **On-premise, VPC or your model gateway** — including air-gapped networks.
- **Control** — admin console, roles, SSO, audit log, DLP.

[Explyt for teams](https://explyt.ai/en/teams) · [sales@explyt.com](mailto:sales@explyt.com)

## Feedback and support

This repository is the public tracker for all Explyt products. Report bugs and request features through the [issue templates](https://github.com/explyt/explyt/issues/new/choose), ask questions on [Discord](https://discord.gg/WfJ84YSknF) or email support@explyt.com.

<sub>Looking for the previous plugin? It is now [Explyt Legacy](https://plugins.jetbrains.com/plugin/27979) and gets critical fixes only. See [how to move to the new plugin](https://explyt.ai/docs/getting-started/migrate-from-legacy).</sub>

<sub>Explyt is a third-party product. It is not affiliated with, endorsed by, or sponsored by JetBrains, Anthropic or OpenAI.</sub>
