<div align="center">

<img src="web/public/icons/icon-192.png" width="88" alt="Hob's pixel flame icon">

# Hob Bot

**Leave it to Hob.** Your personal AI agent team, working 24/7.<br>
Hand off email, research, websites and code, and get the finished work back.

[![npm version](https://img.shields.io/npm/v/hob-bot?color=e8590c)](https://www.npmjs.com/package/hob-bot)
[![Docker image](https://img.shields.io/badge/docker-ghcr.io%2Fhob--bot%2Fhob-2496ed)](https://github.com/hob-bot/hob-bot/pkgs/container/hob)
[![Requires Node.js 22 or newer](https://img.shields.io/badge/node-%E2%89%A5%2022-339933)](package.json)
[![Hob Community License](https://img.shields.io/badge/license-Hob%20Community-blue)](LICENSE)

[Website](https://hob-bot.com/en/) · [Hob Cloud](https://app.hob-bot.com) · [Plugins](https://hob-bot.com/en/market/) · [Quick start](#quick-start) · [中文](README.zh-CN.md)

</div>

![Hob is asked to compare three photography quotes: a job reads the emails, the answer comes back with a table, and Hob asks before sending the reply](docs/screenshots/en/assistant.webp)

Use [Hob Cloud](https://app.hob-bot.com), or run Hob free on your own computer or server with your own model API keys. Talk to it in the browser, on your phone, in chat apps such as Telegram and Slack, or from your code editor. The interface is in English and Chinese.

## Things you can hand over

| You say | What happens |
| --- | --- |
| "Sort my inbox every morning and draft the replies" | Runs on schedule. Drafts wait for your approval before they go out. |
| "Sign in to the power company and download this year's bills" | Opens the site, pages through it and saves the files where you want them. |
| "Tell me when flights to Lisbon drop below $400" | Checks the price on a schedule and stays quiet until something changes. |
| "Write a weekly report from this week's meeting notes" | Drafts it the way you usually write. Just say what to change. |
| "Which of these three projectors works in daylight?" | Reads specs and owner reviews, then answers with its sources. |
| "Have Claude Code fix the failing test in my blog repo" | Runs Claude Code on your computer, checks the result and tells you what changed. |
| "Make a sign-up page that collects names and headcount" | Builds it, runs it and gives you a link to share. |

## What it's like to use

### It works on websites, and you can step in

Every assistant has its own browser on a cloud desktop. It signs in, pages through, fills in forms and downloads files while you watch live. Take over at any point, click and type yourself, then hand it back. When a site needs a password, you approve it and Hob fills it in. The assistant never sees it.

![An assistant downloads bills one by one in its browser; the user takes over, looks around and hands it back](docs/screenshots/en/desktop.webp)

### You answer with a click

When something is yours to decide, Hob puts the choices, fields and dates on a card in the chat. Fill it in and the work goes on. Your rules say what needs your approval; confirm something once and you can save it as a rule, so the same kind of request isn't asked again.

![A card in the chat asks which restaurant, a note and a date for a team dinner; the user fills it in and Hob goes on to book](docs/screenshots/en/cards.webp)

### Everything in progress is on one page

Home shows what waits for your answer, what is running, today's schedule and your apps. Long work runs in the background as a job you can open, add to or stop.

![Home: two decisions waiting, three jobs in progress, today's schedule and apps](docs/screenshots/en/home.png)

### It finds you on your phone

Add Hob to your home screen for a morning brief, a notification when it needs you, and the same conversations as on your computer.

![Hob on a phone: home, a morning brief, and a reply waiting for approval](docs/screenshots/en/mobile.png)

### Talk to it in the chat apps you already use

Connect a bot on Telegram, Slack, WhatsApp, Discord, LINE, Messenger, WeChat or Feishu. It is the same conversation as on the web, with the same memory, rules and jobs, so you can start something on the train and finish it at your desk. Questions and approvals can be answered in the chat, tables and charts arrive as pictures, and each assistant or group can have a bot of its own. To set one up, tell Hob which app you want and follow the card it sends. WhatsApp, LINE and Messenger need Hob to have a public HTTPS address.

![Channel settings: Telegram, Slack, WhatsApp, Discord, LINE, Messenger, WeChat and Feishu bots, each connected to an assistant or a group](docs/screenshots/en/channels.png)

### Different assistants for different work

Give writing, travel or budgeting to assistants of their own, each with its own duties, rules, skills and schedules. They hand work to one another. Put several in a group for a larger project, and they split it into topics and to-dos.

![A group topic where three assistants work on one project, with a question, job cards and to-do progress](docs/screenshots/en/chat.png)

### Works with your coding agents and your editor

Hob supports the [Agent Client Protocol (ACP)](https://agentclientprotocol.com) both ways.

**Hob puts coding agents to work.** Say "ask Claude Code to fix it", and Claude Code, Codex, Antigravity CLI or pi does the job in the project folder on your Mac or Linux computer, with your own account there. You can name the model. Every step shows in Hob, where you can add to the job, stop it, or approve commands one by one if you want to. Hob checks the result before it reports back. You switch each agent on per computer.

![Claude Code fixed one issue in the blog and asks in the chat before running a command for the next](docs/screenshots/en/agents.png)

**Your editor talks to Hob.** Zed, JetBrains IDEs, T3 Code and other ACP clients can open a chat with any of your assistants. On the computer with the editor, install Hob from npm, run `hob login <your Hob address>` once, then add `hob acp` as an agent. In Zed's `settings.json`:

```json
{ "agent_servers": { "Hob": { "command": "hob", "args": ["acp"] } } }
```

### Small apps that stay up

Ask for a check-in page, a dashboard or a form. Hob writes it, keeps it running and restarts it if it stops. Only you can open it until you share it.

![A check-in app made in the chat, its page with visits, and sharing it with an access key](docs/screenshots/en/apps.webp)

### Plugins for the apps you already use

More than 300 plugins connect Gmail, Slack, Notion, Google Calendar, GitHub, Stripe and others. Install one, sign in, choose which assistants may use it, and ask in the chat. Any MCP server can be added as well. [Browse them all](https://hob-bot.com/en/market/).

![The plugin market with categories on the left and plugins for communication, productivity and developer tools](docs/screenshots/en/plugins.png)

## Also included

- **Your own computers**: connect macOS, Windows or Linux with one command, and assistants can use the files and programs there. No port has to be opened.
- **Skills and memory**: an approach that worked can be saved as a skill and reused. Memory stays on your machine, or in Kioku or [Lore](https://github.com/FFatTiger/lore).
- **Comes to you when it matters**: a daily feed on what you care about, ideas to pick from, and assistants that follow up on their own. Each can be switched off.
- **Knowledge base**: keep files together, let assistants search them, and follow citations back to the source.
- **Passwords**: a built-in encrypted vault, or Bitwarden.
- **Models**: Anthropic, OpenAI, Google, DeepSeek, OpenRouter, any OpenAI- or Anthropic-compatible endpoint, or a subscription you already have through a plugin.
- **Web search and images**: a dozen search providers, and image generation through an OpenAI-compatible API.
- **Several people**: accounts, data and containers of their own on one server, with email, third-party sign-in or OIDC. See [deploy/server](deploy/server).
- **Remote access**: reach Hob from anywhere through Tailscale or your own reverse proxy. Off by default.
- **For automation**: [webhooks](docs/webhooks.md) and the `hob` command line.
- **Usage**: requests, tokens and estimated cost by model, assistant and background feature.

## Quick start

**No setup:** sign up for [Hob Cloud](https://app.hob-bot.com). Models, web search and the cloud desktop are ready.

**On your own computer**, with Node.js 22 or newer and an API key for at least one model provider:

```bash
npm install -g hob-bot
HOB_PASSWORD='choose-a-password' hob
```

If Chrome, Edge or Chromium is installed, assistants can work with websites right away, with no cloud desktop to deploy. Works on Windows, macOS and Linux.

**With Docker**, including the full cloud desktop:

```bash
curl -O https://raw.githubusercontent.com/hob-bot/hob-bot/main/compose.yaml
echo "HOB_PASSWORD=choose-a-password" > .env
docker compose --profile desktop up -d
```

Open <http://127.0.0.1:30148>, sign in with that password, then:

1. **Settings → Providers**: add a provider and its API key.
2. **Settings → Models**: pick the models for chat and for jobs.
3. Send Hob a message. A reply means you are set.

The password is only needed on the first start. Schedules use UTC in Docker unless you add `TZ=Europe/Berlin` (your time zone) to `.env`.

### Which desktop do you need?

| | Local browser | Full cloud desktop | Hob Cloud |
|---|---|---|---|
| Setup | Comes with the npm install, on by default | Docker | None |
| Work with websites, watch live, take over | ✓ | ✓ | ✓ |
| Install software, use a terminal and desktop apps | — | ✓ | ✓ |
| Reach this computer and your local network | ✓ | Depends on the container network | — |
| Isolated from your computer | Browser data only | ✓ | ✓ |

An npm install can also use a full cloud desktop you deploy separately: enter its address and token in Settings → Cloud desktop. See the [desktop guide](desktop/README.md).

You can also try Hob in a temporary workspace on [CNB](https://cnb.cool/hob-bot/hob): click **🚀 一键启动 Hob** and sign in with `hob123456`.

## Documentation

- [Self-hosting](docs/self-hosting.md): keeping it running, HTTPS, app addresses, backups, subpaths and environment variables
- [Hob for several people](deploy/server/README.md) and the [cloud desktop](desktop/README.md)
- [Webhooks](docs/webhooks.md)
- [Changelog](https://hob-bot.com/en/changelog/) and [questions](https://hob-bot.com/en/faq/)
- [Architecture](docs/architecture.md) (in Chinese)

Inside Hob, you can simply ask: the main assistant knows the manual and can change most settings for you.

## Development

```bash
git clone https://github.com/hob-bot/hob-bot.git
cd hob-bot
npm install
npm run build && npm start   # run from source, same as the hob command
npm run dev:server           # API server with reload, port 30148
npm run dev:web              # Vite dev server; proxies /api to 30148
npm test
npm run test:visual          # compare UI screenshots; -- --update re-takes the baselines
npm run typecheck
```

Add `?mock=1` to the dev URL to run the interface on demo data, with no model or server. The pictures above are taken that way.

Hob is Node 22 and TypeScript, with Hono on the server and Vite and React in the browser. The agent engine is the [pi](https://github.com/earendil-works/pi) SDK.

Plugins live in [hob-bot/hob-plugins](https://github.com/hob-bot/hob-plugins). Its [contributing guide](https://github.com/hob-bot/hob-plugins/blob/main/CONTRIBUTING.md) explains the format, testing and review.

## License

[Hob Community License](LICENSE): Apache License 2.0 with additional conditions.

- **Free**: using and modifying Hob for yourself, your household or your own organization, commercially or not, and passing on unmodified copies.
- **Needs a commercial license**: offering Hob to third parties as a hosted service, and distributing modified versions or products that include a substantial part of Hob. Forks made to propose changes, and plugins, apps and skills that contain no Hob code, are not affected.
- **Contributions**: by submitting one, you agree that it may be used under this license, under other terms and in commercial products, and that future versions may change the license.

Versions already released under the MIT License remain under it. The [license text](LICENSE) takes precedence over this summary. The bundled noVNC client is licensed under MPL-2.0 and Playwright under Apache-2.0.

## Community

Join the [WeChat group](https://github.com/hob-bot/hob-bot/issues/69), or open an [issue](https://github.com/hob-bot/hob-bot/issues). This project is linked with and endorses the [LINUX DO community](https://linux.do).
