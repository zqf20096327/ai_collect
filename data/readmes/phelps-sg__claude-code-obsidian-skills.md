# Claude Code + Obsidian Skills

A [Claude Code](https://claude.ai/claude-code) plugin that turns an Obsidian vault into a shared knowledge base for human and AI collaboration. The subject can be anything: ideas for a business, research, the facts of a case, decisions and their reasons, how a codebase works.

The vault is a git repository. Every change a session makes is a commit that names the session and the model. Every claim carries a citation of what it rests on (another note, a document, a web page, a file of code), pinned to the version that was read, so whether the source has since moved is computed and not guessed. Several sessions can write to the vault at once, including unattended ones, without overwriting each other.

The skills began as companion material for the blog post [A Shared Memory for Claude Code: Using Obsidian to Organise Human and AI Knowledge](https://sphelps.substack.com/p/a-shared-memory-for-claude-code). The post describes the note conventions; version control, provenance and multi-session support came later and are described here.

## What's included

| Part | Invocation | Purpose |
|------|-----------|---------|
| **Vault Manager** | `/obsidian-vault:pkm` | Core read/write skill. Defines vault conventions, how to cite and commit, and what to do when notes disagree. Orients the agent at the start of each session. |
| **Vault Auditor** | `/obsidian-vault:vault-insights` | Periodic audit for contradictions, claims whose sources have moved on, claims and decisions that rest on nothing, unsettled conflicts, and latent cross-cutting insights implied by the graph structure. |
| **External Sync** | `/obsidian-vault:external-sync` | Bridges an external knowledge source (e.g. Notion, Confluence) into the vault, recording which version of each page a note reflects. |
| **WIP Dashboard** | `/obsidian-vault:wip` | For software work: generates an Obsidian Kanban board from the vault, GitHub, and external project tools. |
| **`pkm`** | a command on the Bash tool's `PATH` | Commits, citations, staleness checks, line-by-line authorship, per-note claims, and listing and search that respect excluded folders. One Python file, standard library only. |
| **Hooks** | automatic | Claim a note on the first Edit or Write, refuse a second session, stop a session from ending a turn with uncommitted vault edits, and release everything when the session ends. |

## Installation

Requires Claude Code 2.1.275 or later, git, Python 3.9 or later, and Linux or macOS.

1. Install the plugin:

   ```
   /plugin install obsidian-vault --marketplace phelps-sg/claude-code-obsidian-skills
   ```

   To try it from a clone without installing: `claude --plugin-dir /path/to/claude-code-obsidian-skills`.

2. Tell Claude Code where the vault is, and let `pkm` run without a prompt, in `~/.claude/settings.json`:

   ```json
   {
     "env": { "OBSIDIAN_VAULT": "~/Documents/obsidian-vault" },
     "permissions": { "allow": ["Bash(pkm *)"] }
   }
   ```

   Set `OBSIDIAN_VAULT` in a project's `.claude/settings.json` instead if different projects use different vaults.

3. Put the vault under version control. In a Claude Code session, ask Claude to run `pkm init`. In a new vault it creates a git repository and commits the existing notes as a baseline. If the vault is already a repository, that repository is used and its history is untouched. Either way it adds ignore rules for Obsidian's workspace files. If the vault is a folder inside a larger repository (for example `vault/` in a code repository), `pkm init --in-repo` keeps the notes in that repository.

   To keep a folder out of this altogether, name it: `pkm init --exclude private`. `pkm` then never claims, commits, scans, lists, searches or cites anything in that folder, and can be re-run to add more. `pkm status` tells each session that the folder is to be left alone, and the skills sweep the vault only with `pkm notes` and `pkm grep`, which leave it out. This keeps pkm and the skills out of the folder; it does not stop a session that is told to open a file there. (Add the folder to `.gitignore` too if git itself should ignore it.)

   Until a vault has been through `pkm init`, the hooks leave it alone.

4. Adapt the conventions to your vault. The defaults are a flat vault with tags on the line under each title (`#project/`, `#domain/`, `#idea`, `#decision`, and `#service/`, `#lib/` and the like for software). A `README.md` or `CLAUDE.md` at the vault root that states other conventions (folders, front-matter tags, your own taxonomy) takes precedence over them. For External Sync, replace the Notion MCP tool references with whatever API your external source uses. For the WIP Dashboard, replace the GitHub repo references with your own.

To use `pkm` in your own terminal, put `bin/pkm` on your `PATH`.

## Recommended CLAUDE.md configuration

The skills define *how* to read and write the vault, but you also need to tell the agent *when* to use it. Add the following to your `CLAUDE.md` (project-level or `~/.claude/CLAUDE.md` for global):

```markdown
# IMPORTANT: Vault before research

A shared Obsidian vault (`pkm path` prints where it is) serves as a knowledge
base and persistent memory across sessions and projects. Use the `pkm` skill
to read and write notes.

Before researching any question (searching the web, reading documents,
exploring code), ALWAYS search the vault first. It contains accumulated
context — prior investigations, decision records, reference material and
domain knowledge — that prevents redundant work. Do NOT launch search or
Explore agents until you have checked the vault for existing notes on the
topic. Run `pkm stale` on a note before relying on what it says.

When you record something in the vault, cite what it rests on with `pkm cite`,
and mark anything taken on trust as `#assumption`.
```

**Why this matters**: Without an explicit instruction, the agent will default to researching from scratch. A vault with accumulated context is often faster and more comprehensive than a fresh search, but the agent needs to be told to check it first. Place this instruction near the top of your `CLAUDE.md` so it's read with highest priority. Mentioning the `pkm` skill ensures the agent knows *how* to interact with the vault, not just that it exists.

## How it works

### Provenance: who said it, and on what grounds

A note is a set of assertions, and each should be traceable two ways.

**To its author.** Sessions edit notes with the ordinary Edit and Write tools, then run `pkm commit -m "what changed and why"`. The commit takes in only the notes that session edited and records where the change came from:

```
Record how token expiry works; raise a conflict on the auth note's "sessions last a day"

Agent-Session: b2aea4a1-8628-4c13-b464-407025183b9d
Agent-Model: claude-haiku-5-5
Agent-Harness: claude-code
Written-Against: my-app@85513f941d (main)
```

The commit's author is `Claude`, so any git tool, including the line-author view of the Obsidian Git plugin, shows at a glance which lines a person wrote and which an agent wrote. `pkm blame <note>` gives the detail:

```
L1-L4     6d633e4a  2026-12-18  Pat Person  — Baseline: the vault as it stood before version control
L5-L9     5329fe6c  2026-12-20  claude-haiku-5-5, session b2aea4a1  — Record how token expiry works  [against my-app@85513f941d (main)]
```

**To its evidence.** `pkm cite` prints a citation to paste beside the claim it supports. The citation names the source and the version of it that was read. What can pin a version depends on the kind of source:

| The claim rests on | `pkm cite …` prints | `pkm stale` can tell |
|--------------------|---------------------|----------------------|
| Another note in the vault | `` `vault@96710014ad:market-sizing.md#L12-L18` `` | Whether those lines have changed in any later commit to the vault |
| A file in a git repository | `` `my-app@85513f941d:src/session.py#L3-L4` `` | The same, against the repository's later commits |
| Any other file (a PDF, a spreadsheet, a scan) | `` `file@9f2c4e1ab03d:~/Documents/lease.pdf#p3` `` | Whether the file's content is still what was cited |
| A web page | `` `web@2026-12-20:https://example.org/pricing` `` | Only how long ago it was read |

For the two git-backed kinds, `pkm stale` distinguishes a file that changed somewhere else (the cited lines are `intact`, and it reports their new line numbers) from one whose cited lines `changed`, and it reports files that `moved` or are `gone`. A citation of another note is how a conclusion records its premises: when a market estimate is revised, `pkm stale` names every plan and decision that cited the old figure.

`pkm` does not fetch web pages, so a page pinned by date is `dated` until it passes an age limit (180 days; `git config pkm.maxage` in the vault, or `--max-age`) and `aged` after. Where a claim matters, the skills keep the evidence instead: a reference note that quotes the passage word for word, with front matter recording where and when it was read, which other notes then cite as a note:

```markdown
---
source: https://example.org/terms
retrieved: 2026-12-20
version: terms dated 1 January 2026
---
```

`pkm stale` reads this front matter and reports the note's age in the same way.

Not everything has a source that can be pointed at. The skills ask that what someone said is attributed in words with a date, that an inference says so and cites its premises, and that a guess is marked `#assumption`. The audit lists assumptions that decisions rest on, and notes that state facts with nothing behind them.

### Several sessions at once

Three things go wrong when sessions share a vault: two sessions edit one note and one loses its changes; a commit sweeps up someone else's half-finished edit and attributes it to the wrong author; and a session that crashes leaves a lock nobody can clear. The plugin handles each.

| Event | What happens |
|-------|--------------|
| A session's first Edit or Write to a note | The note is claimed for that session. If a person edited the note in Obsidian since the last commit, those edits are committed first, under the person's name. |
| A second session edits the same note | The edit is refused, with who holds the note and for how long. The session is told to work elsewhere, wait (`pkm claim --wait`), or leave an addition in the daily note. |
| The holder runs `pkm commit` | Its edits are committed under its name and its claims released. |
| The holder tries to end its turn with uncommitted vault edits | It is stopped once and asked to commit with a message. If it still does not, the edits are committed with a generic message and the claims released. A claim is never held while waiting for a person. |
| The holder goes quiet (15 minutes without an edit; `PKM_CLAIM_TTL` seconds) or crashes | The claim lapses. The next session to touch the note first commits what was left, under the *lapsed* session's name, then takes the claim. |
| Anyone adds to a note everyone writes to, such as the daily note | `pkm append` appends and commits in one locked step, so concurrent appends cannot collide and need no claim. |

Claims and the lock live inside the vault's `.git` directory, so they are never tracked, never synced, and never appear in Obsidian. A session and its subagents count as one writer.

### When notes disagree

A disagreement between a note and its source, or between two notes, is treated as a finding and recorded, not resolved by whoever writes last.

- **Stale.** A line an agent wrote reports what a source says, and the source has changed. The agent rewrites it from the source and cites again. The old text stays in history.
- **Contested.** A line a person wrote, or a line stating an intention, a judgement or a decision, disagrees with a source. Either may be wrong: the note may be out of date, or the source may be mistaken (a page out of date, code with a bug). The agent leaves the line alone and adds a `> [!conflict]` callout beneath it with both sides and their sources. A second reader settles it: the person, or a different session.
- **Checked and upheld.** When a challenge turns out to be wrong, the callout becomes a one-line `> [!resolved]` note saying why, so that the next session does not raise it again.

`pkm status` lists notes with open conflicts, and the audit skill reports them oldest first. The audit also discounts agreement that is not independent: three notes written in one session are one reading, not three.

### Where the design comes from

The approach to conflicts and concurrency is adapted from [scibraid](https://github.com/phelps-sg/scibraid), which builds evidence graphs of the scientific literature with many agents working on a shared pool. The ideas carried over:

- Each session works on its own piece. One writer per note, and a new narrowly scoped note is preferred to a large edit of a shared one.
- Evidence stays attached to its source. A claim cites what it rests on; items are not copied from note to note.
- Nothing is merged or overwritten on disagreement. A disagreement is recorded with who holds each side and why, and anyone can inspect and revise it.
- Outcomes are kept, including rejected ones, so the same question is not reopened.
- Every piece of work records who did it (person, harness, model, session), because agreement only counts as confirmation between independent readers.
- Writes are atomic, shared state is changed under a file lock, and a write from a stale view is refused.

## `pkm` commands

| Command | What it does |
|---------|--------------|
| `pkm init [--in-repo] [--exclude FOLDER]` | Put the vault under git and switch on claims |
| `pkm status` | Who holds which notes, what is uncommitted, open conflicts, folders left alone |
| `pkm notes` | List the notes, leaving out excluded folders |
| `pkm grep [-l] [-i] PATTERN` | Search the notes with an extended regular expression, leaving out excluded folders |
| `pkm commit -m MESSAGE [NOTES…] [--model ID] [--keep]` | Commit this session's edits under its name and release its claims |
| `pkm append NOTE\|today [--under HEADING] [--text TEXT]` | Append to a note and commit, in one locked step |
| `pkm cite SOURCE [--at WHERE] [--retrieved DATE]` | Print a citation. `SOURCE` is a note name, a file path (`path:10-42` for lines) or a web address. `--at p3` points into a file that has no lines; `--retrieved` gives the day a page was read, if not today |
| `pkm stale [NOTES…] [--max-age DAYS] [--all] [--json]` | Check every cited source against what it is now |
| `pkm blame NOTE [-L 10,20]` | For each line: who wrote it, when, and in which session |
| `pkm claim NOTES… [--wait SECONDS]`, `pkm release [NOTES…]` | Take or give up a claim by hand; Edit and Write normally do this |
| `pkm repo list`, `pkm repo add NAME PATH` | The checkouts that citations of code resolve against |
| `pkm path` | Print the vault's path |

All four skills can be invoked by the model as well as by name. To make one run only when you type its name, add `disable-model-invocation: true` to its frontmatter; External Sync and the WIP Dashboard are the two that write without being asked to record something.

## Limits

- **Claims bind the Edit and Write tools.** A session that writes to a note with shell redirection bypasses them; the skills tell it not to. A person typing in Obsidian is not bound either. Their edits are committed under their name the next time a session claims the note, but edits a person makes *while* a session holds the note go into that session's commit.
- **The lock is local.** It is an advisory file lock and does not protect a vault on a network file system or coordinate sessions on different machines. Across machines, sync is ordinary `git pull` and `git push`; daily notes are set to union-merge so that appends from two machines both survive.
- **Turn off timed auto-commit in the Obsidian Git plugin** for a vault used this way. It commits sessions' in-progress edits under your name, which defeats the attribution.
- **Attribution is per note, not per line, within one commit.** If you name a note explicitly in `pkm commit <note>` that you did not claim, everything uncommitted in it is recorded as yours.
- **Citations resolve against what is on this machine.** `pkm cite` registers each repository it sees; register others with `pkm repo add <name> <path>`. A citation pinned to a commit that was rebased away is reported as `unknown-commit`. A file cited by its content is looked for at the path it had, so moving it reads as `gone`; a document worth keeping is better copied into the vault and cited there.
- **A web page is pinned by date, not by content.** `pkm` makes no network requests, so it cannot say whether a page changed, only how long ago it was read.
- **Speech and reasoning are attributed by convention.** Nothing checks that "per Sam Lee, 2026-02-18" is true, or that every guess is marked `#assumption`. The audit looks for claims with nothing behind them, but it is a reader's judgement, not a check.
- POSIX only (`fcntl`); on Windows use WSL.

## Adapting to your vault

These skills were extracted from a real working setup and anonymised. You will need to customise:

- **Vault path**: set `OBSIDIAN_VAULT`; the default is `~/Documents/obsidian-vault/`
- **Tag taxonomy and layout**: `#project/`, `#domain/`, `#idea` and `#decision` suit most subjects, and `#service/`, `#lib/` reflect a monorepo with multiple services. State your own in a `README.md` at the vault root and the skills follow it
- **External tools**: the sync and WIP skills reference Notion and GitHub — swap for your equivalents
- **File naming prefixes**: `idea-`, `decision-`, `ref-`, `pr-NNNNN-`, `lib-` etc. — adjust to match your workflow

The vault manager skill is the foundation. Start there, get the conventions working, then add the others incrementally.

## Upgrading from the first version

The first version was four skill folders copied into `.claude/skills/`, with the vault path written into each.

1. Delete the copied `pkm`, `vault-insights`, `external-sync` and `wip` folders from `.claude/skills/`, keeping a note of any changes you made to the tag taxonomy or tool references, and install the plugin.
2. Set `OBSIDIAN_VAULT` and run `pkm init`. Existing notes become the baseline commit; nothing in them is rewritten.
3. The skills are now invoked as `/obsidian-vault:pkm` and so on.
4. Two conventions changed. Backlog items are no longer carried forward from one daily note to the next: an item stays where it was added and the search finds it there. And notes say what each claim rests on with a pinned citation, not a bare file path or link; existing notes can gain citations as they are next edited. External Sync now records a page's address, version and retrieval date in front matter, and moves the older `**Source**:` lines there when it refreshes a note.

## Development

```
python3 -m unittest discover tests
claude plugin validate .
```

The tests run `bin/pkm` against throwaway vaults and repositories, including races between a dozen sessions for one note, concurrent appends to the daily note, and each kind of cited source going stale.

## License

MIT
