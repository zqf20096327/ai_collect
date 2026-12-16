# Pythia

**Ask a question. Get a report.**

Pythia is a reporting app for FileMaker that you talk to. Point it at any
FileMaker Server file, pick the tables, and ask your questions the way you'd
ask a person. You get back real numbers, charts and printable reports. No
layouts to build, no relationships required, no plugins.

Nothing about your schema is baked in. Pythia reads the connected database's
structure when it runs, and the dashboard and starter reports come from your
own data.

## Install

One line. Mac or Linux, any terminal:

```bash
curl -fsSL https://navarre.ai/get/pythia | sh
```

Windows, plain PowerShell (no WSL, no admin):

```powershell
irm https://navarre.ai/get/pythia.ps1 | iex
```

It installs the Fly CLI if you don't have it, and puts YOUR copy of the
source in `~/Pythia/<name>`. That's a local git repo, so your edits diff
against a clean baseline. Then it deploys Pythia to your own Fly.io account
and opens your browser. Fly builds it in the cloud, so there's no Node, no
Docker, nothing else to install on your machine. The rest (the FileMaker
connection, the AI key, the tables) happens in the browser.

What do you need? A hosted FileMaker database with OData turned on, a Fly.io
account (a Pythia instance runs a few dollars a month), and an API key from
Anthropic or OpenAI. The key goes in after the install, in the browser, not
during.

Something odd during the install? [TROUBLESHOOTING.md](TROUBLESHOOTING.md)
covers every failure real users have hit, and it ends with a free call if
you're still stuck. Installing with an AI tool? Point it at
[AGENTS.md](AGENTS.md). The whole install is one command, and a good agent
run needs only a handful of approvals.

## The two rules

1. **FileMaker is the source of truth.** The AI writes the queries, and DuckDB
   (a SQL engine running next to your data copy) computes every result. So the
   figures in a chart or table come from your synced data. The AI's own prose
   can still get something wrong, and when the answer mentions a number Pythia
   couldn't find in the query results, it says so right under the answer. A
   saved report reruns its SQL with no AI call at all, against the current
   synced copy. Its figures move when new data arrives, or when its date
   window does ("last 30 days" is a different 30 days next week).
2. **You never see the plumbing.** No SQL, no UUIDs, no internal keys on
   screen. Answers come back in plain business English.

## How it works

Node + Express, one npm dependency, and a web UI in a single file. Pythia
syncs the tables you pick over OData into a DuckDB copy on a volume in your own
Fly account. Questions are fast, and your FileMaker Server isn't getting
hammered. Give a table a UUID primary key and a modification timestamp and the
syncs go incremental (only changed records travel). Some tables sync faster
still with two optional FileMaker conventions. The details are in
[help/SYNC-LANES.md](help/SYNC-LANES.md).

So what goes to the AI provider? Your table and field names, your questions,
and up to 60 rows of each query result so the AI can read what it found. Bulk
data stays in your Fly account. Want less than that? Turn on strict privacy in
Settings. Query-result rows then stay home, but plenty still goes: your
questions, field notes, data rules, the database description, the earlier
conversation and some numeric checks on the results. Curious what actually
went? Settings shows a preview of each outgoing call (the first 2,000
characters or so) and keeps the last 500.

One more thing to know (because someone will ask). The server's SQL log masks
quoted text in each query, but a bare number in the SQL shows up as written.

## Your own copy

The installer already left you one. `~/Pythia/<name>` is the full source, with
a local git repo and a `fly.toml` pointing at your app. Edit it right there:

```bash
cd ~/Pythia/<name>
npm install && npm start        # run it locally on http://localhost:8080
fly deploy                      # ship your changes to your own app
```

Running it locally takes Node 24 or later.

Using an AI coding tool? Open that folder and point it at
[AGENTS.md](AGENTS.md), which explains the codebase. The installer can be
driven by an agent too. Its header documents the flags (`--name`, `--dir`,
`--key`, `--yes`) for a terminal with nobody at the keyboard.

Want a private copy on GitHub? Don't fork it, because a fork of a public repo
can't be private. Use GitHub's *Import repository*, or push your clone to a
new private repo with `git remote set-url origin <your-repo-url>`.

## The FileMaker side: use ADK

Claris's FileMaker ADK (Agentic Development Kit) is here, and it's huge.
Everything FileMaker does becomes a command you can give from Claude Code or
Codex. I use it every day and I highly recommend it.

Do you need it to run Pythia? No. Pythia's server lives on Fly and never
touches ADK, and nobody using Pythia needs it either. It matters when you
build out the FileMaker side with a coding agent: reading your real schema
instead of guessing, building the `pythia_<table>` layouts and `cJSON_Pythia`
fields from [help/SYNC-LANES.md](help/SYNC-LANES.md), and checking a Pythia
answer against FileMaker itself. Work on a copy, in small bits, and read back
what it built. It's like a really good intern. You're still in charge.

The details are in [EXTENDING.md](EXTENDING.md#the-filemaker-side-with-adk),
and Claris's own help is at
https://help.claris.com/en/agentic-development-kit-help/content/introduction-index.html

## More

- [EXTENDING.md](EXTENDING.md): fork it and build. The architecture, the seams,
  ADK, and recipes for write-back, semantic search, logging, dashboards and UI
  generation.
- [SETUP.md](SETUP.md): the FileMaker Server side (turn on OData, one scoped
  account with `fmodata`).
- [TROUBLESHOOTING.md](TROUBLESHOOTING.md): install first aid, from real field
  failures.
- [GOTCHAS.md](GOTCHAS.md): FileMaker and OData quirks this code handles.
- [ANALYTICS.md](ANALYTICS.md): what the engine can answer.
- [help/SYNC-LANES.md](help/SYNC-LANES.md): five roads to sync your data.
- [help/DATA-RULES.md](help/DATA-RULES.md): how Pythia stores confirmed facts
  about your data (currency, official fields, named measures) so every answer
  uses the same definition.
- License: MIT. See [LICENSE](LICENSE). © 2026 Navarre AI (Fermata Software LLC),
  created by Matt Navarre. [navarre.ai](https://navarre.ai)
