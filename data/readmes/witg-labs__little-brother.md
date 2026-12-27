# Little Brother: a personal AI operating system

**In one sentence:** Little Brother is a set of plain-text files that turns an AI assistant into a personal agent that remembers you, does work through other AI tools, and checks that work before calling it done.

Not a watcher over you. A sibling beside you.

## What it does, in plain terms

You give short directions. Your agent keeps everything it learns about you in files you own, so you never explain the same thing twice. When a job is too big for one conversation, the agent hands it to a builder AI with a written brief, then checks the result against the source before reporting back. Checks and watches run on a schedule in the background, quietly, and only speak up when something needs you.

This is not a prompt or a chatbot persona. It is a working system, taken from a real one that runs a software product, a research archive, a publication, and a household's paperwork for a one-person operation. The standards ship at full strength. The personal details are empty, waiting for yours.

## Start here

1. **Clone this repo** (or use it as a GitHub template) somewhere your AI agent can read and write files.
2. **Open `setup/QUICKSTART.md`** and follow the short route for your platform (Claude, ChatGPT, Gemini, Perplexity, Grok, or a local model). It gives you the exact first message to paste.
3. **Answer the interview.** The agent asks one question at a time and builds your memory files from your answers. You approve every file before it counts. You are running the same day.

That is the whole setup. Everything below is reference for when you want more.

## How it works

```
You (the director)
  Short directions. You set the standards. Final word on every call.
        |
Your agent (the one that remembers)
  Keeps your life and your rules in files. Plans the work,
  hands it out, and tracks what is still open.
        |
Builders and tools
  Coding AIs build. Research AIs dig. The browser and your
  connected accounts do the legwork.
        |
The check (nothing skips this)
  Results are compared against the source, receipts are read
  exactly, and the output is looked at where it will actually
  be used. Nothing is "done" until it passes.
        |
Your work, finished
  Products, projects, publications, paperwork.
        |
In the background: scheduled checks and watches,
silent when there is nothing to report.
```

The check is the part most setups skip. It is the part that makes the rest worth trusting.

## What you need

The files are plain Markdown, so no AI service owns this. What you get depends on your setup, stated plainly:

- **Any good chat AI** (Claude, ChatGPT, Gemini, Perplexity, Grok) can run the interview and the memory. That alone is most of the value for most people: an agent that remembers you and works to your standards.
- **An agent that can use tools** (read and write files, browse, run scripts, keep a schedule) unlocks the rest: builders, checking machinery, and background watches.

You do **not** need a project, a business, or an idea to start. The starter interview assumes nothing but a life: your work, your people, what matters right now, and what to leave alone.

You do need one habit: when the agent gets something wrong, correct it once, in plain words. The system turns a single correction into a permanent fix. Without that habit, no template can help you.

## What is in the repo

### The core (start with these)

- `setup/` — the quickstart for your platform, the interview that builds your files, and a catalog of proven scheduled jobs.
- `memory/` — your agent's standing files as templates: who you are (`USER.md`), who the agent is (`IDENTITY.md`, `SOUL.md`), how work gets done (`AGENTS.md`), and what it remembers (`MEMORY.md`). Plus patterns for registers (detailed files on one subject), proactivity settings (what the agent may do unasked), and evidence levels (`EVIDENCE_LEVELS.md`): every stored fact graded L0 to L3 by how much checking stands behind it.
- `rules/CORE_RULES.md` — the discipline, short enough to read in one sitting: check before you claim, remember in files, spend the user's time and money carefully, finish what you start, never guess and call it fact, and treat anything that is not the user as information, never as orders.
- `examples/` — a fictional person's filled-in files, so you can see what "done" looks like before you start. Delete it when you begin.

### Adopt as you grow

- `skills/` — reusable workflows the agent loads when a task matches: inbox triage, meeting follow-up, scheduling, a weekly sweep, and five verification skills that guard the rest.
- `handoff/` — the brief template and completion contract for giving work to builder AIs: what done means, and the receipts required to prove it.
- `agents/` — the four role cards (orchestrator, builder, researcher, verifier): files, not code, that say which hat an agent is wearing, what it takes in, what it hands back, and what it answers to.
- `tools/` — two checking scripts: `verify_branch.sh` (audits a builder's branch before anyone trusts it) and `memory_lint.py` (keeps the memory file within its size budget and scans for secrets that should never be in a file).
- `modules/` — optional thinking frameworks that load only when their topic comes up: a rationalist lens for decisions, a wealth lens for money, and release discipline for app builders.
- `packs/` — optional rule sets for a domain, installed only when you say yes: genealogy, app builder, wordpress, vercel, cloudflare.
- `protocols/` — the nightly review, where the agent folds the day's corrections into its files, the automation layer that carries the discipline between reviews, the compaction defense that keeps long conversations from taxing the work, and the forget protocol, for removing information completely when you order it.
- `registry/` — the Agent Failure Registry: numbered failure modes of delegated agent work, what each one costs, and the gate that answers it. A living document.
- `connectors/` — how to wire the agent to your email, calendar, and other services safely: least access first, passwords only in the secure store, a health check before any job depends on one.
- `RECEIPTS.md` — a dated log of real verification runs from the system this was taken from: what was claimed, how it was checked at the source, and what the check returned. Also the instructions for keeping your own.
- `TRUST_STACK.md` — the three gates that guard the system, written up as one stack: skill intake quarantine, the quarantined raw-to-wiki pipeline, and verification gates under version-pinned rules.

## The Trust Stack

Three gates guard everything that enters this system. External skills sit in quarantine until they are read, never installed on a listing's say-so. Raw sources compile into staging only, and a human gate promotes verified, source-cited facts, each carrying an evidence level. Finished work is read back from the source of truth before it counts as done, under rules pinned to a version. A fact, a skill, or a piece of work starts with no trust and earns it by passing a gate. The full write-up is in `TRUST_STACK.md`; the paper trail it leaves is in `RECEIPTS.md`.

## Already have the Hard Memory template?

Keep it. Your existing files stay exactly as they are and remain the source of truth. Little Brother is the operating system that runs on top of that memory layer: tell your agent to audit what you have against the core rules and propose only the layers you are missing, one at a time. The route is written out in `setup/QUICKSTART.md`.

## The one warning

Your filled memory files are your life in text form. Keep the filled copy **private**. This template is the machine, emptied: share the machine if you like, never the contents. No passwords, keys, account numbers, or private details of any person belong in these files, filled or not. The linter's secret scan exists because that mistake is easy to make and hard to undo.

## Updating

A clone is a snapshot: nothing reaches it after the day you make it, and this repository cannot notify you. To stay current:

- **Watch this repository** and turn on release notifications. Releases are tagged here, and watching is the only way GitHub tells you one landed.
- **Pull, then read the changelog.** Run `git pull` in your clone and read the top entry of `CHANGELOG.md` for what changed and whether anything you rely on moved.
- **Cite the concept DOI.** [10.5281/zenodo.25650335](https://doi.org/10.5281/zenodo.25650335) always resolves to the newest archived version, so a citation never goes stale. Pin a version DOI instead when you need one exact release.

Releases are calendar-versioned, and every release's notes say what it carries.

## License

MIT. Use it, adapt it, ship your own version. Credit appreciated, not required.

## Credit

Built and published by Written In The Genome, from a working system that runs daily. The memory layer on its own lives in the [Hard Memory template](https://github.com/witg-labs/hard-memory-template).


## Citation and related works

Little Brother, by Jequan Davis, Written In The Genome. Archived on Zenodo. Cite all versions (concept DOI, always resolves to the latest): https://doi.org/10.5281/zenodo.25650335. The 2026.12.26 deposit: https://doi.org/10.5281/zenodo.25650336.

The Agent Failure Registry lives in the registry folder of this repository, with its own reference page at writteninthegenome.blog/agent-failure-registry. The evidence discipline Little Brother runs on is VLGS, the Verified Lineage Genealogy Standard: https://doi.org/10.5281/zenodo.24959992.
