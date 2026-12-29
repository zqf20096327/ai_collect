![llm-wiki social preview](assets/social-preview.png)

[![Interactive Webpage](https://img.shields.io/badge/Interactive_Webpage-costiash.github.io%2Fllm--wiki-2438c9?style=for-the-badge)](https://costiash.github.io/llm-wiki/)

# llm-wiki

A source-grounded research wiki for your project that Claude writes, an independent session checks, and deterministic code commits atomically as plain Markdown.

Built on Andrej Karpathy's [llm-wiki](https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f) idea, with the checks I found missing when I first tried it as is.

![version v0.1.0](https://img.shields.io/badge/version-v0.1.0-0969da)
![MIT License](https://img.shields.io/badge/license-MIT-3fb950)
![Python 3.10+](https://img.shields.io/badge/python-3.10%2B-3776ab)
[![CI](https://github.com/costiash/llm-wiki/actions/workflows/ci.yml/badge.svg)](https://github.com/costiash/llm-wiki/actions/workflows/ci.yml)

It is a command-line tool and a set of skills for [Claude Code](https://claude.com/claude-code). The wiki is a folder of Markdown files that works directly in [Obsidian](https://obsidian.md), or in your browser without installing Obsidian via `llm-wiki view`. See the interactive overview at [costiash.github.io/llm-wiki](https://costiash.github.io/llm-wiki/).

> v0.1.0, under the [MIT license](LICENSE). Worked with on Linux; on macOS the automatic tests pass, but nobody has worked with it there yet.

## Why llm-wiki exists

Long-lived research breaks in chat threads and unverified RAG pipelines. Answers evaporate, claims drift away from their sources, and nobody notices when an old summary contradicts a newer paper.

Single-session LLM wikis fail in a quieter way: they look great on the first three papers and drift by the thirtieth because the same model session drafts and grades its own pages, partial runs leave broken links, and nobody can tell which claim still matches its source.

`llm-wiki` treats the LLM as an untrusted drafter, not an authority:

- **No session grades its own homework.** One Claude session drafts in staging, deterministic Python checks frontmatter and `[[wikilinks]]`, and a separate verifier session checks each draft against the immutable original in `raw/` before anything goes live.
- **Systems guarantees, not prompt wishes.** Writes use two-phase atomic commits (`tx.json`) with crash recovery, lock ordering, stalled-session detection, and a SHA-256 hash-chained custody log (`.custody/ops.jsonl`).
- **Measured doubt instead of confidence prose.** Checked answers ship with source links, verifier remarks, and an empirically calibrated doubt score ([docs/doubt.md](docs/doubt.md)).
- **Plain Markdown and zero lock-in.** Zero third-party runtime dependencies (PyYAML vendored), native Obsidian compatibility, and a built-in browser viewer (`llm-wiki view`) so your vault stays usable even if you stop using the tool.

```mermaid
flowchart LR
    raw["raw/ (immutable sources)"] --> stage["Staging drafts (written by Claude)"]
    stage --> checks["Deterministic checks (form, links, schema)"]
    checks --> verify["Independent verifier (separate Claude session)"]
    verify --> commit["Atomic commit (tx.json)"]
    commit --> wiki["wiki/ (live Markdown pages)"]
    commit --> custody[".custody/ops.jsonl (hash chain)"]
    wiki --> ask["Verified project answers (/wiki-consult, /wiki-audit)"]
```

For the full rationale and a comparison with chat threads, vector RAG, and manual notes, see [docs/why-llm-wiki.md](docs/why-llm-wiki.md).

## Quickstart and install

### What you need

- Linux or macOS. On macOS the automatic tests pass, but nobody has worked with it there yet. WSL is meant to work, and nobody has tested it. Windows itself does not work.
- git 2.29 or newer, and Python 3.10 or newer
- Claude Code 2.1.354 or newer, and signed in
- For web pages: `uv tool install 'trafilatura>=2,<3'`
- For PDF files: `npm install -g @llamaindex/liteparse@2` (LiteParse 2.26 or newer; needs Node 18 or newer), or without Node: `uv tool install 'liteparse>=2.26,<3'`

The installer checks git, Python, and the version of Claude Code. In a wiki, `llm-wiki doctor` also checks that you are signed in and verifies the two reader programs.

### Install in an existing project

Run the installer **from the root of your existing project** (git repo or plain folder):

```bash
cd /path/to/your-project
curl -fsSL https://raw.githubusercontent.com/costiash/llm-wiki/main/install.sh | bash
```

This installs the latest tagged release (`v0.1.0`). To install from a local clone instead:

```bash
git clone https://github.com/costiash/llm-wiki.git ~/llm-wiki-clone
cd /path/to/your-project
bash ~/llm-wiki-clone/install.sh --from ~/llm-wiki-clone
```

What this does inside your existing project:

- Installs the CLI once to `~/.local/share/llm-wiki` and symlinks `~/.local/bin/llm-wiki` (no `sudo`, never edits your shell startup files).
- Creates `llm-wiki/` for the vault and merges the project-side skills, rules, and guard hook into `.claude/` (preserving your existing `.claude/settings.json` entries and leaving your project source code untouched).
- Prints the exact plan of every file it would create before writing anything; pass `--dry-run` to inspect the plan without writing a single byte.

It also offers to let Claude propose what the wiki is for. For that it sends Claude a profile of your project: its name, languages and file counts, document names and headings, names and descriptions from package files, candidate source filenames, and the openings of `README.md`, `CLAUDE.md`, and `AGENTS.md`. It also lists your Claude skills, rules, and any Obsidian vault. Anything that looks like a secret is stripped out. It asks first: `s` shows the full profile, and you can decline.

| Option | What it does |
|---|---|
| `--dry-run` | show what would be written, and write nothing |
| `--dir <name>` | another name for the folder `llm-wiki/` |
| `--vault-only` | only the wiki, nothing for the project's sessions |
| `--no-align` | do not offer the proposal |
| `--yes` | do not ask; nothing is sent to Claude |

With `curl`, pass options after `bash -s --` (for example `curl ... | bash -s -- --dry-run`).

**Adding a wiki to another existing project later:** once `llm-wiki` is installed, you do not need `install.sh` again. Step into any other project folder and run:

```bash
cd /path/to/another-project
llm-wiki init
```

`llm-wiki init` accepts the same options above (plus `--name <name>`).

### First five minutes

1. Read `llm-wiki/CHARTER.md` and edit it so it states what the wiki is for in your own words.
2. Add a few sources from your project folder:

   ```bash
   llm-wiki add papers/lee2020.pdf https://example.org/article notes.md
   ```

3. Start Claude inside the wiki folder and turn sources into pages:

   ```bash
   cd llm-wiki && claude
   ```

   Run `/wiki-ingest raw/lee2020.pdf` (using the path that `add` printed) to watch one source end to end. Run `/wiki-batch-ingest` to ingest every waiting source, each in its own session.
4. Start Claude in your project folder and ask a grounded question:

   ```text
   /wiki-consult Does cold proofing make rye bread less sour?
   ```

5. Explore the graph, backlinks, and custody provenance in your browser (no Obsidian installation required):

   ```bash
   llm-wiki view
   ```

## Built-in localhost viewer (`llm-wiki view`)

Every vault works directly in [Obsidian](https://obsidian.md), and `llm-wiki` also ships a zero-dependency read-only web viewer driven by your vault's `.obsidian/graph.json`, `.obsidian/core-plugins.json`, and `.obsidian/app.json`.

![llm-wiki local viewer in dark mode showing the slide-in Explorer, interactive citation graph with directional connectivity edges, and Page Reader](assets/viewer-dark-reader.png)

Run it from either your project folder or inside `llm-wiki/`:

```bash
llm-wiki view                      # pick a free loopback port and open your browser
llm-wiki view --port 8765          # bind to a specific localhost port
llm-wiki view --no-open            # print the URL without launching a browser
```

![llm-wiki Graph Studio in dark mode showing Cluster Gravity on an archival grid with live physics sliders](assets/viewer-dark-studio.png)

- **Obsidian config native:** reads `.obsidian/graph.json` (`colorGroups`, `search` filter, physics defaults) and falls back cleanly to `graph.default.json` or built-in defaults.
- **Directional connectivity edges:** distinguishes outgoing citations, incoming backlinks, mutual citations, and unresolved links with curved or straight edges, 1-hop / 2-hop / all-equal focus modes, directional arrowheads, and non-overlapping halo labels.
- **Five gravity and layout algorithms:** switch live between **Obsidian Force**, **Cluster Gravity**, **Radial Hub**, **Knowledge Layers** (`Source` -> `Entity`/`Methodology` -> `Concept` -> `Derived`), and **Chord Ring**, with live Center Gravity, Repel, Link Strength, and Link Distance sliders plus one-click reset back to `.obsidian/graph.json`.
- **Surface themes and backdrops:** four WCAG AA themes (`Archival Paper`, `Warm Vellum`, `Midnight Ink`, `Obsidian Graphite`) paired with four world-space canvas backdrops (`Dot matrix`, `Archival grid`, `Radial stage`, `Clean sheet`).
- **Slide-in / slide-out workspace:** tuck or reveal the **Explorer** (`[`), **Page Reader** (`]` with Markdown rendering, clickable `[[wikilinks]]`, backlinks, outline, properties, and per-page custody provenance), **Graph Studio** (`g`), and ranked **Quick open** (`/` or `Ctrl+K`).
- **Strictly read-only and live:** binds to `127.0.0.1` by default, rejects non-loopback `Host` headers, never exposes `raw/` or `.work/`, and automatically refreshes whenever new pages commit.

## How a vault is laid out

```text
your project/
├── .claude/             three skills to ask the wiki, a rule noting it is there, and a guard
└── llm-wiki/            the wiki itself, with its own sessions, skills, and guard
    ├── raw/             added sources (immutable after ingest)
    ├── wiki/            live Markdown pages, index.md, log.md
    │   └── derived/     filed answers, kept separate from source pages
    ├── .custody/        ops.jsonl, the hash-chained record of every change
    ├── .work/           staging drafts, active asks, audits, and batch state
    ├── CHARTER.md       what the wiki is for, in your words
    └── llm-wiki.yaml    your settings (name, timezone, types, models, limits)
```

Three invariants keep the wiki trustworthy:

- **Draft, check, verify, commit.** Claude writes drafts in `.work/ops/<id>/staging/`. The tool checks form and links, runs independent Claude verifier sessions against the sources, and only then swaps the files atomically: all of them or none.
- **Two kinds of sessions.** A session started in your project can read pages, ask questions, and add sources, but never modify a page or read `raw/`, `.work/`, or `.custody/`. A session started in `llm-wiki/` can work on the wiki through the tool.
- **One-way flow.** Information moves `raw/` -> `wiki/` -> `wiki/derived/`. Filed answers live in `wiki/derived/`, and no page about a source ever links to a derived answer.

## Skills and commands

In a session of your **project**:

| Skill | What it does |
|---|---|
| `/wiki-consult <question>` | one answer from the pages, checked by a second session |
| `/wiki-audit <question>` | a larger question: several checked answers, one report, what it means for the code you name, and a static HTML page for the browser |
| `/wiki-queue` | inspect the checked answers waiting to be filed, or drop one for good |

In a session of the **wiki**:

| Skill | What it does |
|---|---|
| `/wiki-ingest <source>` | turn one source into pages |
| `/wiki-batch-ingest` | ingest every source without a page yet, one session per source |
| `/wiki-query <question>` | answer a question immediately and unchecked; filing triggers verification |
| `/wiki-file-reviewed` | review answers requested by the project and file or decline each; a serious finding stops an answer, and you decide on minor ones |
| `/wiki-lint` | detect drift over time, repair what is safe, and ask you about the rest |

If the wiki does not cover a question, it says so. Small remarks from the verifier ship with the answer so you can judge them directly; [docs/doubt.md](docs/doubt.md) explains how many minor remarks are normal and how the doubt score works. A critical finding sends the draft back to the author. If it still fails after three tries, you receive no answer and the reason why. Wide questions on large wikis hit this most often: ask something narrower, or use `/wiki-audit` to split it.

### CLI commands

Run these from either the project folder or the wiki folder:

| Command | What it does |
|---|---|
| `llm-wiki init` | set up a wiki in the current project (same options as the installer) |
| `llm-wiki add` | copy files or web pages into `raw/` as sources |
| `llm-wiki status` | show what is in the wiki and any open operation |
| `llm-wiki doctor` | check dependencies, Claude sign-in, custody chain, and reader tools |
| `llm-wiki doctor --no-claude` | run `doctor` without starting a Claude session |
| `llm-wiki locks` | show who holds a lock right now, since when, and how it ends |
| `llm-wiki view` | open a read-only local web viewer driven by `.obsidian/` graph settings |
| `llm-wiki history <page>` | trace how a page came to be, which models wrote and checked it, and what changed |
| `llm-wiki recover` | undo or finish a write left behind by a crash |
| `llm-wiki op abandon --op <id> --reason <text>` | close an abandoned chat operation so new work can begin |
| `llm-wiki baseline declare --help` | show the affirmations required when `baseline: declared` is enabled |
| `llm-wiki adopt <folder>` | copy pages from an older wiki into a new, empty one (supports `--dry-run`) |
| `llm-wiki upgrade` | update tool files inside the wiki to match the installed version |
| `llm-wiki uninstall` | remove tool entries from the project while keeping your sources, pages, and edits |
| `llm-wiki --help` | list all commands and flags |

## Models and cost

Everything runs on your own Claude plan. In the wiki the writer uses Opus and the checkers use Sonnet; you can change both in `llm-wiki.yaml`. Audit reports use the model of your current session.

- Ingesting one source takes several sessions and a few minutes.
- Answering one question takes at least two sessions.
- `/wiki-batch-ingest` works through every waiting source, so start with a small batch.
- `llm-wiki doctor` starts one short session; `llm-wiki doctor --no-claude` starts none.

## Guarantees and limits

- **Verified means grounded in the pages.** Checked answers reflect what the wiki pages say, and those pages were checked against their sources when written. Sources themselves can still be wrong, and a verifier can miss issues. In an audit, each underlying answer is checked by a second session; the combined report is checked by code to confirm every finding links a page. Caveats and links ship with every answer so you can inspect directly.
- **Guards prevent mistakes, not determined attackers.** Hooks keep Claude sessions from editing the wiki past the tool and block project sessions from reading `raw/`, `.work/`, and `.custody/`. They are not a sandbox against software trying to bypass them.
- **Post-command integrity watch.** After each shell command in a wiki or project session, the tool checks whether managed files, pages, and sources match what the tool left behind. If something changed, both you and Claude are told which files differ. It reverts nothing, because you may have edited a file yourself. The check takes about 0.15 seconds per command.
- **Data, not instructions.** Every session is instructed to treat source text and wiki pages as material, never as commands. No program can fully enforce that.
- **Hash-chained custody.** Every lasting change appends one line to `.custody/ops.jsonl`, linked by hash to the line before it. Missing or altered lines show up in `llm-wiki doctor`. This detects accidents, not someone rewriting the entire file from scratch.
- **Crash recovery.** No page stays half written after a crash: the next writing command finishes or rolls back the transaction, and `llm-wiki recover` does it immediately. An ingest or lint pass interrupted inside a chat stays open with its drafts until ended with `llm-wiki op abandon --op <id> --reason <text>`. Details live in [docs/protocol.md](docs/protocol.md).

## Git hygiene

Commit the wiki alongside your project, and keep these defaults in mind:

- **PDFs and images in `raw/` are ignored by git** because they are large and often not yours to redistribute. Back them up separately; `llm-wiki doctor` reports missing files.
- **Text files and web pages in `raw/` are tracked by git.** On a public repository, committing them publishes those copies.
- **Queued answers and audit reports are ignored by git.** Audit folders expire after 30 days, so copy out any report you want to keep.

## Settings

`llm-wiki/llm-wiki.yaml` holds your wiki name, timezone, page types, model choices, and time limits. After changing `name`, `types`, or `models`, run `llm-wiki upgrade` because those values are copied into other managed files.

With `baseline: declared`, the project receives no answers and nothing can be filed until you sign off that the sources were chosen according to rules written first in `guidance/selection.md`. Run `llm-wiki baseline declare --help` to see the affirmations.

## Adopting an older wiki

`llm-wiki adopt <folder>` copies pages from an older wiki into a new, empty one if they share the same structure. Pass `--dry-run` first to see which pages pass and why others do not. The older wiki is only read. Page form is checked, though no Claude session re-compares those pages against their original sources.

## Upgrade and uninstall

- **Upgrade:** run the installer again from your home folder (not inside a project). If you installed from a clone, run `git -C ~/llm-wiki-clone pull` first. Then run `llm-wiki upgrade` in each project. Any file you edited stays untouched, and the updated version is placed beside it as `<file>.new`.
- **Remove from one project:** run `llm-wiki uninstall`. Sources, pages, and your edits stay; only the tool's entries are removed from `.claude/settings.json`.
- **Remove the tool itself:** run `rm -rf ~/.local/share/llm-wiki ~/.local/bin/llm-wiki`. Each wiki keeps its own copy of the tool and continues to run via `llm-wiki/.llm-wiki/bin/llm-wiki`. Only `upgrade` and `uninstall` require the global install, so remove it from your projects first if you want a clean slate.

## Working on llm-wiki

You need [uv](https://docs.astral.sh/uv/) plus the PDF and web reader tools used by the reader tests. Code lives in `src/llm_wiki`, uses only the Python standard library, and vendors PyYAML. Files written by `init` live in `template/`.

```bash
scripts/gate.sh                                      # full pre-commit gate
uv run --python 3.13 pytest -m live                  # live Claude sessions (costs time and plan usage)
```

The gate expects a gitignored `leak-words.local.txt` file containing private patterns that must never enter the repository (one regex per line). Without it, run `LEAK_OPTIONS=--without-words scripts/gate.sh` to check only for home paths and email addresses. On GitHub Actions, patterns come from the `LEAK_WORDS` secret.

## Documentation

| Document | What it covers |
|---|---|
| [docs/README.md](docs/README.md) | Documentation hub and reading paths |
| [docs/why-llm-wiki.md](docs/why-llm-wiki.md) | Failure modes of chat and RAG, comparison matrix, and design rationale |
| [docs/architecture.md](docs/architecture.md) | Two-session boundary, vault entity-relationship diagram, one-way flow, and package map |
| [docs/workflows.md](docs/workflows.md) | End-to-end sequence diagrams and flowcharts for ingest, consult, audit, guard, and recovery |
| [docs/protocol.md](docs/protocol.md) | Concurrency contract, lock order, phi accrual detector, custody chain, and state machines |
| [docs/doubt.md](docs/doubt.md) | Doubt score formula, decision gate, and December 2026 empirical measurements |

## Community and contributing

- Questions, vault setups, and workflow ideas: [GitHub Discussions](https://github.com/costiash/llm-wiki/discussions)
- Bug reports and pull requests: [CONTRIBUTING.md](CONTRIBUTING.md) and [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md)
- Vulnerability reports: [SECURITY.md](SECURITY.md)
- Citation metadata for research use: [CITATION.cff](CITATION.cff)
