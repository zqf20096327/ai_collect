# hermes-agent-blood

A rewrite of [Hermes Agent](https://github.com/NousResearch/hermes-agent) in
[Blood](https://github.com/anomalyco/blood). One native binary instead of a Python and Node.js install.

> **Unofficial community port.** Hermes Agent is made by [Nous Research](https://nousresearch.com), who are not
> affiliated with this project. For the real thing, with support, apps and docs, go to
> [hermesagent.com](https://hermesagent.com/).

**Status: work in progress.** 7,242 of 7,875 upstream behaviours are proven by a test or a recorded run
against the original. What is missing says "not ported yet" instead of pretending. The lists are in
[docs/port](docs/port).

`main` moves with the work: every commit there passes `blood check`, but a full build may still fail
now and then. Only the builds under [Releases](https://github.com/duozokker/hermes-agent-blood/releases)
went through the whole test round.

## What works

Proven with the built program and fake servers on one machine. No channel or provider has been tried with a real account yet.

| | |
|---|---|
| **Chat** | Streaming answers, tools with approval, resume, `/rollback`, `/pause`, `/personality`, skills and plugin commands. One question with `-z`, full screen with `--tui`. Several windows can sit in the same conversation of a running gateway |
| **Models** | OpenAI-compatible, Anthropic, Responses, Bedrock and Gemini formats, retries, fallbacks, several keys per provider. Codex and agents that speak ACP can be the model of a conversation |
| **Tools** | Files, terminal, `execute_code`, web, MCP servers with optional spend limits, a browser if Chromium is installed, language server checks after edits (off by default, as in the original). Sandboxes can get tokens instead of real keys (`hermes egress`) |
| **Gateway** | IRC, Telegram, Slack, Discord, Matrix, Buzz, WhatsApp, Photon, webhooks and Microsoft Graph run end to end. Signal, Teams, LINE, Mattermost, email, ntfy, BlueBubbles, Google Chat and WhatsApp Cloud are tested one by one |
| **Dashboard** | `hermes dashboard` and `hermes webapp` serve a small page with chat, conversations, settings and logs, and most of the original's dashboard API |
| **Agents** | ACP server for editors with approval of each edit, A2A server, background review, cron, kanban board. Plugins for tools, memory, context and media, changed while the program runs |
| **Safety** | Keys in tool output are hidden before a model, a log or the database sees them. Risky commands ask first |

## Build

You need the Blood compiler, version 0.0.28, and about 12 GB of free memory. A development build of `main` took 44
minutes on a machine that was busy with other builds, 9 minutes for a smaller state on a free one.

```bash
git clone https://github.com/duozokker/hermes-agent-blood
cd hermes-agent-blood
blood build --dev hermes.main -o hermes
./hermes setup
./hermes
```

The port uses the same `~/.hermes` folder as the original: `config.yaml`, `.env`, skills, memory files and personalities.
Your old conversations are not picked up by themselves. Blood's SQLite can't open the original's `state.db`, so the port
leaves that file alone and keeps its own `state.blood.db` next to it. Move conversations over with
`hermes sessions export` in the original and `hermes sessions import` here.

Both programs share that folder. When the original is there too, `hermes uninstall` of the port says what the original
would lose and asks first; with `--yes` it refuses. To remove only the port, delete its one binary.

Try it on a copy first:

```bash
cp -r ~/.hermes /tmp/hermes-try
HERMES_HOME=/tmp/hermes-try ./hermes
```

## What is different from the original

- **Plugins** are programs that speak JSON over stdin and stdout, not Python modules. `plugin.yaml` stays the same.
  See [docs/plugins.md](docs/plugins.md).
- **Sign-in with Google and other providers** needs your own OAuth client. The original's client ids belong to Nous
  Research and may not be reused, so this port asks for yours in the config.
- **Python stays optional.** Skills that ship Python scripts, `execute_code` and `browser_exec` use the Python on your
  machine, if there is one.
- **The desktop app** is an early native window (`blood build packages/desktop`) that connects to a running session host.
  It has the chat, approvals, sessions, the board, the library and a terminal, and is still less complete than the
  original. There is no mobile app.
- **The web interface** of the original is not ported. The dashboard here is a plain page of its own.
- **Matrix** works in unencrypted rooms only. As in the original, somebody who may talk to the bot may also invite it to a room.
- **Buzz** trusts the relay you configure, as the original does: signatures of incoming messages are not checked.
- **WhatsApp Web and Photon** need the original's Node bridge running; the port only talks to it.
- **Telemetry, Nous billing screens and the anonymous free tier** are left out.

## Security notes

**Third-party plugins could read a provider's key** (v0.2.0, v0.2.1, v0.3.0 and `main` from 31 December 2026 until `851a7b87` of
2 January 2027; v0.1.0 and v0.1.1 are not affected). If an enabled plugin listed a key that Hermes itself uses, such as
`ANTHROPIC_API_KEY`, under `requires_env` or `optional_env`, and that key was set, Hermes handed it over without asking. Now such a
key reaches a third-party plugin only after you say yes to it by name; `hermes plugins list` and `hermes doctor` show which ones are
waiting. If you used a plugin you do not fully trust, create a new key at the provider and revoke the old one. We know of no case
where this was misused.

## How it was made

The port was written by AI agents (Claude and GPT, large parts reviewed by a second model), working from upstream commit [`932ca7f`](https://github.com/NousResearch/hermes-agent/commit/932ca7f). For every area
they first listed what upstream does, line by line, then ported it and compared the two programs side by side. A box in
those lists is ticked only when a test or a run proves it.

## Numbers

Measured on one machine (Ryzen 9 7950X3D, 125 GB RAM, Linux), the original and v0.1.0 of the port in the same state. How: [docs/numbers.md](docs/numbers.md).

| | Original | Port |
|---|---:|---:|
| Install size | 630 MB in 43,220 files | 64.6 MB in 1 file |
| First answer from a local test server | 553 ms | 60 ms |
| `hermes --help` | 475 ms | 2 ms |
| Memory of an open chat | 233 MB | 41 MB |

The port does less than the original so far, and that is part of the difference.

## Tests

```bash
blood test              # everything
blood test packages/llm # one package
```

Tests use temporary folders and local fake servers. They never touch `~/.hermes` or real accounts.

## Contributing

Pick an open row in [docs/port](docs/port), port the behaviour, add a test that proves it, tick the box.
[AGENTS.md](AGENTS.md) has the rules for people and for agents.

## License

[MIT](LICENSE), like the original. Copyright of the original work: Nous Research.
