<p align="center">
  <img src="banner.png" alt="log: your social inboxes, inside your AI agent" width="100%" />
</p>

<p align="center">
  <a href="https://x.com/i/status/2120938715820474690"><img src="media/readme/hermesIntro.gif" alt="Introducing log by ListeningKit, in collaboration with Hermes Agent: Hermes asks who is waiting for a reply, log reads every inbox, and the answer lands on Discord in your own voice" width="100%" /></a>
  <br><sub><a href="https://x.com/i/status/2120938715820474690">Watch the launch video on X →</a></sub>
</p>

<h3 align="center">Your AI agent knows your people, remembers what you promised, and spots the deals you'd miss.</h3>
<p align="center">log connects your X, Discord, Slack, Instagram, Reddit and LinkedIn to the agent you already use,<br>and shows you everything right inside the chat. Nothing is sent until you say yes.</p>

<p align="center">
  <a href="#get-started-in-two-lines"><b>Install in two lines →</b></a> ·
  <a href="docs/useCases/README.md"><b>See what you can ask →</b></a> ·
  <a href="https://github.com/matthewdonsemail-lab/log"><b>Star the repo ⭐</b></a>
</p>

<p align="center">
  <a href="https://www.npmjs.com/package/@listeningkit/log"><img src="https://img.shields.io/npm/v/@listeningkit/log?color=cb3837&label=npm&logo=npm" alt="npm: @listeningkit/log" /></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-blue" alt="License: MIT" /></a>
  <a href="docs/mcp.md"><img src="https://img.shields.io/badge/MCP-logMcp-7c3aed" alt="MCP server: logMcp" /></a>
  <a href="https://log.listeningkit.com/docs"><img src="https://img.shields.io/badge/docs-log.listeningkit.com-2ea44f" alt="Docs: log.listeningkit.com" /></a>
</p>

## Get started in two lines

```bash
curl -fsSL https://log.listeningkit.com/install.sh | sh
claude mcp add log -- logMcp
```

On Windows: `irm https://log.listeningkit.com/install.ps1 | iex`. Then ask your agent: *"who's waiting on a reply from me?"*

**[Full install guide →](docs/install.md)** · **[Sign in your accounts →](docs/accounts.md)**

## See it, right in your chat

log comes with its own apps that open inside your agent's chat (MCP Apps). You don't read a wall of text: you see the people, the chats and what you remember, and you can click on them.

<table>
<tr>
<td width="50%" valign="top">
<img src="media/readme/cardsApp.png" alt="Cards in the chat: a drafted reply to Sam Rivera on Discord with Send and Discard buttons, a promise to Priya Shah on X, and how many chats are waiting" width="100%" />
<p><b>Cards.</b> Who's waiting on you, what you promised, a reply drafted in your voice. Press <b>Send</b> or <b>Discard</b> right there.</p>
</td>
<td width="50%" valign="top">
<img src="media/readme/threadApp.png" alt="A chat with Sam Rivera on Discord drawn as a thread, with Catch me up, Draft a reply and a promise to pick" width="100%" />
<p><b>A person's chat.</b> The conversation, and what to do next: catch up, draft a reply, follow up on a promise.</p>
</td>
</tr>
<tr>
<td colspan="2" valign="top">
<img src="media/readme/mapApp.png" alt="The memory map: everything log remembers as dots grouped into regions such as Promises and money, Who they are, and Pictures and files" width="100%" />
<p><b>Your memory map.</b> Everything log has learned about your people, laid out so you can zoom, search and open any of it: promises, money owed, what they're building, where they work.</p>
</td>
</tr>
</table>

Just ask: *"show me everyone I promised something to"*, *"what do I know about Sam?"*, *"open my chat with Priya"*.

**[How the apps work →](docs/kitWidget.md)**

## What it does

1. **Reads your inboxes.** DMs, group chats, replies and mentions on every account you connect, live as they arrive.
2. **Remembers your people.** Who they are, what they're working on, what you promised them and what they owe you. These facts are kept on your machine and get better over time.
3. **Finds what you'd miss.** Someone waiting three days for a reply. A promise that's due. A lead that went quiet.
4. **Drafts replies in your voice.** Every draft is checked against how you really write to that person.
5. **Sends only when you say so.** You see every message first. Nothing goes out without your yes.

**[Browse the plays: step-by-step things to ask →](docs/useCases/README.md)**

## Where we're going

Most business now happens in DMs. The deals, the intros and the promises live in chats spread across six apps, and nobody can keep up with all of them.

log is a new way to work those chats: your agent keeps a lasting memory of your people and your business, shows you what matters inside the chat, and helps you act on it, in your own voice. We're building toward an agent that knows your world well enough to bring you the next deal before you go looking for it.

**[Read the roadmap →](https://github.com/matthewdonsemail-lab/log/issues)**

## You stay in control

- **You approve every send.** Replies wait for your yes by default.
- **Your voice, checked.** Drafts that don't sound like you are sent back.
- **Daily limits on every account.** If a platform says no, log stops and doesn't retry.
- **Your data stays on your machine.** Chats and memories live in `~/.logCli`. Your agent never sees your sign-ins.

**[Every control, and how to check it yourself →](docs/trust.md)**

## Works with your agent

| Agent | Connect |
|---|---|
| Claude Code | `claude mcp add log -- logMcp` |
| Hermes | `hermes plugins pack install https://log.listeningkit.com/hermes-pack.yaml` ([the log plugin](hermesPlugin/README.md)) |
| Codex, Cursor, OpenCode and other MCP clients | add `logMcp` as an MCP server ([how](docs/mcp.md)) |
| Claude, ChatGPT and Grok | the hosted server, `https://mcp.listeningkit.com/mcp` |

**[What each agent can do →](docs/harnesses/README.md)**

## Platforms

[X](docs/platformGuides/x.md) · [Discord](docs/platformGuides/discord.md) · [Slack](docs/platformGuides/slack.md) · [Instagram](docs/platforms/instagram/README.md) · [Reddit](docs/platformGuides/reddit.md) · [LinkedIn](docs/platformGuides/linkedin.md) · [TikTok](docs/platforms/tiktok/README.md)

Each one uses your own signed-in account, one connection at a time, the way the platform's own app does.

## How it works

```
your accounts ──► log on your machine ──► your agent's chat
  (X, Discord,      reads, remembers,       cards, map, threads,
   Slack, ...)      drafts, waits for you   your yes before sending
```

log runs on your computer. It keeps one live connection per account, saves every message and every fact it learns in one local database, and gives your agent tools (MCP) to read, remember and draft. When something new comes in, your agent gets one short line and shows you a card.

**[The full picture →](docs/howItWorks.md)** · **[Every command and tool →](docs/reference.md)**

## For developers

```bash
git clone https://github.com/matthewdonsemail-lab/log
cd log
bun install
bun run check
```

**[Contributing →](docs/contributing.md)** · **[The rules agents work by →](AGENTS.md)** · **[All docs →](https://log.listeningkit.com/docs)**

## Releases

Newest first. `log update` moves you to the newest one ([how updates work](docs/updates.md)).

<!-- releases:start: written by `bun run docs:releases` from CHANGELOG.md and src/models/manifest, not edited by hand -->
| Version | Date | What's in it | Models |
| --- | --- | --- | --- |
| [0.5.0](https://github.com/matthewdonsemail-lab/log/compare/v0.4.0...v0.5.0) | 2026-11-26 | the relationship state machine as a Hermes GenUI block, its states explaining each point (+44 more) | added: gliner2.5-small-v1@b5d42bf |
| [0.4.0](https://github.com/matthewdonsemail-lab/log/compare/v0.3.0...v0.4.0) | 2026-11-21 | agentWording keeps risk words out of what agents read; rules reworded (+9 more) | same as 0.3.0 |
| [0.3.0](https://github.com/matthewdonsemail-lab/log/pull/212) | 2026-11-20 | one live browser view for console and chat, hidden window when streamed (+41 more) | first pinned: wolf-defender-prompt-injection-small@2484cc9, all-MiniLM-L6-v2@751bff3, roberta-base-go_emotions-onnx@90ee0c1, LFM2.5-VL-450M-ONNX@24e6300, myuri@5.0.0 |
| [0.2.1](https://github.com/matthewdonsemail-lab/log/pull/179) | 2026-11-20 | The relate graph, the live inbox push (messages during tool calls, burst batching, late copies dropped), inbox labels and ignoring a server or chat (+2 more) | not pinned (newest by name) |
| [0.2.0](https://github.com/matthewdonsemail-lab/log/pull/166) | 2026-11-15 | The one-command Hermes pack, the catalog review, the README rewrite and the catch-up machine (+1 more) | not pinned (newest by name) |
<!-- releases:end -->

## Referral links

Some plays link to services log works with (treg, Memelord, Inworld, Fish Audio), and those links carry ListeningKit's referral code (`ref=` or `aff=`). It costs you nothing extra; remove the code from the link if you'd rather not.

## License

MIT

---

<p align="center"><b>If log saves you a missed deal, <a href="https://github.com/matthewdonsemail-lab/log">give it a star ⭐</a> and <a href="#get-started-in-two-lines">install it in two lines</a>.</b></p>

<a href="https://star-history.com/#matthewdonsemail-lab/log&Date">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://api.star-history.com/svg?repos=matthewdonsemail-lab/log&type=Date&theme=dark" />
    <img src="https://api.star-history.com/svg?repos=matthewdonsemail-lab/log&type=Date" alt="Stargazers of matthewdonsemail-lab/log over time" width="100%" />
  </picture>
</a>
