# make-no-mistakes-twice

[![CI](https://github.com/kartikayverma56/make-no-mistakes-twice/actions/workflows/ci.yml/badge.svg)](https://github.com/kartikayverma56/make-no-mistakes-twice/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](https://github.com/kartikayverma56/make-no-mistakes-twice/blob/main/LICENSE)
![Python 3.9+](https://img.shields.io/badge/python-3.9%2B-blue)
![Works with](https://img.shields.io/badge/works%20with-Claude%20Code%20%C2%B7%20Codex%20%C2%B7%20Gemini%20CLI%20%C2%B7%20Cursor%20%C2%B7%20Copilot%20%C2%B7%20git-8A2BE2)

**Stop your AI coding agent from repeating the bugs your team already fixed.**

![What an AI coding agent sees right after it edits a file where this repo has made the same mistake before](https://raw.githubusercontent.com/kartikayverma56/make-no-mistakes-twice/main/docs/demo.svg)

`make-no-mistakes-twice` (`mnmt`) is a small CLI and Claude Code plugin. It reads your repo's git
history, learns the mistakes that keep coming back, and checks every new edit against them, whether
it comes from Claude Code, OpenAI Codex, Gemini CLI, Cursor, GitHub Copilot or a person. It works
without good commit messages, in any language, and costs zero tokens while you code unless an edit
touches a known mistake.

```
pipx install git+https://github.com/kartikayverma56/make-no-mistakes-twice
mnmt init     # adds hooks to every AI coding tool it finds, plus a git pre-commit hook
mnmt learn    # once per repo; commit .mnmt/ and your whole team shares what it learned
```

- `mnmt init` merges into your existing config, keeps a backup, and `mnmt init --uninstall` removes
  exactly what it added. The hooks make no network calls.
- `mnmt learn` is the only step that uses a model: it sends compact diffs of about 200 commits to
  the model you choose (30k to 50k input tokens on the repos measured below, or a local model
  through Ollama).

Or paste this into your AI coding agent and let it do the setup:

```
Install https://github.com/kartikayverma56/make-no-mistakes-twice with pipx, run `mnmt init`,
then run `mnmt learn` in this repo and show me the traps it learned.
```

<details>
<summary>The warning in the picture, as text</summary>

```
make-no-mistakes-twice (this repo's fix history):
- src/billing/InvoiceService.java has needed 7 fixes before; re-read the code around your change.
- Filter every list and lookup query by the caller's tenant, not only the detail endpoint.
  [list-queries-tenant-scope, 9 past fixes]
- This line matches a mistake this repo already fixed [today-in-user-zone]: take today with
  LocalDate.now(zone), never LocalDate.now()
    LocalDate due = LocalDate.now();
- Usually changed together with InvoiceService.java: InvoiceResource.java. Check whether they need the same change.
```

This is an example. Your repo's traps come from your repo's own history.

</details>

## Sound familiar?

- "We fixed this bug last month and the AI just wrote it again."
- "Claude Code keeps making the same mistake, even though the rule is in CLAUDE.md."
- "QA keeps reopening the same kind of ticket."
- "The agent fixed one endpoint and missed the two others that needed the same change."

A rule written in `CLAUDE.md` or `AGENTS.md` sits in the context on every prompt, and a model can
skip it. This tool uses hooks: the reminder arrives at the moment the agent edits the file where
the mistake happened before, and a check runs on the lines it wrote before it finishes.

## Why

AI coding agents start every session with no memory of last month's bug. The same kinds of
mistake come back: an endpoint that forgets the caller's scope, an update that wipes fields it
should keep, "today" computed in UTC. QA and review keep sending them back.

| | Hand-written AGENTS.md / CLAUDE.md rules | Linters | AI review bots | make-no-mistakes-twice |
|---|---|---|---|---|
| Knows *your* repo's past bugs | only what someone remembered to write | no | no | learned from history |
| Speaks up only where it matters | no, always in context | yes | after the PR | only on matching files and lines |
| Checks are proven | no | yes | no | each guard must catch the original bug |
| Works across AI tools | partly | yes | yes | yes, one shared map |
| Cost while coding | every prompt | 0 | per PR | 0 unless something matches |

It works alongside linters and code review, not instead of them.

## Install for your tool

Every tool uses the same `mnmt` core and the same learned map in `.mnmt/`.

| Tool | Setup | Warns while editing | Checks before finishing |
|---|---|---|---|
| Claude Code | `mnmt init` (or the plugin, below) | yes | yes, blocks once per finding |
| OpenAI Codex CLI | `mnmt init`, then trust the hook once with `/hooks` | yes | yes |
| Gemini CLI | `mnmt init` | yes | yes |
| Cursor | `mnmt init` | yes, on the next tool call | yes, as a follow-up message |
| GitHub Copilot, Windsurf, Aider and others | `mnmt agents-md` writes the learned traps into `AGENTS.md` | always-on list (~200 tokens) | via the git hook |
| People and CI | the pre-commit hook from `mnmt init`; `mnmt check --base origin/main` in CI | | yes |

Other ways to install the same thing:

- **npm:** `npx github:kartikayverma56/make-no-mistakes-twice init`
- **From source:** `git clone` this repo, then `python mnmt/__main__.py init`
- **[pre-commit](https://pre-commit.com) framework:** add this to `.pre-commit-config.yaml`:

  ```yaml
  repos:
    - repo: https://github.com/kartikayverma56/make-no-mistakes-twice
      rev: v0.2.1
      hooks:
        - id: mnmt
  ```
- **Claude Code plugin marketplace:**
  `/plugin marketplace add kartikayverma56/make-no-mistakes-twice`, then
  `/plugin install make-no-mistakes-twice@make-no-mistakes-twice`, then
  `/make-no-mistakes-twice:setup`

`mnmt init` merges into your existing config, never replaces it, and keeps a backup the first time.
`mnmt init --project` writes the hooks into the repo's own `.claude/`, `.codex/`, `.gemini/` and
`.cursor/` folders, for teams that commit them. `mnmt init --uninstall` removes exactly what it added.

## How it works

```mermaid
flowchart TB
  H[(git history)] --> C["1 . candidates (free)<br/>reworked code, reverts, review rounds,<br/>fix messages if any"]
  C --> R["2 . read each diff (cheap model)<br/>FIX type :: the mistake :: regex  |  NO"]
  R --> V[(.mnmt/verdicts.jsonl<br/>each commit read once)]
  V --> G["3 . group (free)<br/>same mistake type x same kind of file, 3+ commits"]
  G --> W["4 . write traps (one call)<br/>one mistake each, names the API"]
  W --> P["5 . prove (free)<br/>evidence must be real fixes;<br/>guards must catch the original bug"]
  P --> M[(.mnmt/ map<br/>committed, shared by the team)]
  M --> CORE{{mnmt core: one hook contract}}
  CORE --> CC[Claude Code] & CX[Codex CLI] & GM[Gemini CLI] & CU[Cursor] & AG[AGENTS.md<br/>Copilot and others] & GIT[git pre-commit / CI]
```

**It reads code, not commit messages.** Many teams write "changes", "wip" or "review fixes", so
candidates come from signals in the code itself:

- lines changed again within 30 days of being written (rework);
- reverts and review-round commits;
- fix messages, when they exist.

Commits that only touch kinds of file that no longer exist (a folder that was deleted or moved long
ago) are skipped: a trap is tied to a kind of file, so that history cannot protect today's code.

A cheap model reads each compact diff and answers in one line: was the old code wrong, which kind of
mistake it was, and a regex for the bad line when there is one. The kinds are: access/scope, missing
guard, null/empty, validation, date/time, partial update, stale state, race, query, contract, error
handling, sibling missed, UI state.

Mistakes of the same kind on the same kind of file (`**/*Service.java`, `src/pages/*.tsx`) become
**traps**. A regex becomes a **guard** only if it matches the code each fix removed and is rare in
today's code.

**While you code:**

| Moment | What happens | Tokens |
|---|---|---|
| Edit to a file with no trap | nothing | 0 |
| First edit to a matching file | up to 3 traps, a hot-file note, files usually changed with it | ~100-150, once |
| New lines match a guard | one line, right away | small |
| The agent finishes | guards run on the lines **the agent** wrote this session (never your own work in progress); one block if something new matches | 0 if clean |
| `git commit` | the same guards on staged lines, for people and every tool | 0 |

## Learning with any model

| Way | Command | Needs |
|---|---|---|
| The AI CLI you already use | `mnmt learn --llm "<command>"`, for example `claude -p --model haiku`, `codex exec -`, `gemini -m gemini-2.5-flash` or `ollama run qwen3` (any command that reads a prompt on stdin) | your existing login |
| An API key | `mnmt learn --provider anthropic`, `openai`, `gemini` or `ollama` (`--model` to choose) | the key in the usual environment variable |
| Inside your agent | `mnmt learn prepare`; your agent reads the batch files; then `mnmt learn import`, `group` and `finish` | nothing extra |

With no flag, `mnmt learn` uses an API key if one is set. Otherwise it uses the first logged-in AI
CLI it finds (`claude`, `codex`, `gemini`). Failing both, it prints the agent-mode steps.

Local models work too: `--provider ollama --model <name>` keeps your code on your machine.

**Cost, once per repo:** about 200 commits are read. On the three repos measured below that was
110 to 190 KB of compact diffs, roughly 30k to 50k input tokens on a cheap model, plus one call of
about 4k tokens to write the traps. `mnmt update` reads only
new commits. Agent mode costs more, because every subagent carries its own overhead.

## Does it work?

The numbers below are published as they came out, including where it does not help.

**What it learns (0.2.1).** One default `mnmt learn` run on three public repositories. Claude Haiku
read the diffs (10 of the 564 commits were read by a larger Claude model) and Claude Sonnet wrote
the traps.

| Repo (commit) | Commits read | Were fixes of a mistake | Traps | Guards that catch the original bug | Later fixes whose kind of mistake already had a trap |
|---|---|---|---|---|---|
| expressjs/express (`43fca52d28`) | 179 | 123 | 10 | 7 | **52%** of 31 |
| honojs/hono (`602ee7762c`) | 200 | 137 | 5 | 5 | 11% of 35 |
| pallets/flask (`49943b5a94`) | 185 | 39 | 3 | 1 | 10% of 10: too few fixes to judge |

The last column is `mnmt backtest`. It learns from the older 75% of the fixes it read and replays
the newer 25%. It reports the share of later fixes whose kind of mistake already had a trap for that
kind of file. That means a reminder would have been on screen during the edit. It does not mean the
bug would have been prevented.

Some of the traps, exactly as the tool wrote them:

| Repo | Trap | Past fixes |
|---|---|---|
| express | When allow-listing redirect targets by host, also check protocol-relative and backslash-prefixed URLs, not only ones starting with http(s). | 2 |
| express | When setting or comparing the aborted-request error code, spell it exactly ECONNABORTED, matching Node's code, not ECONNABORT. | 3 |
| express | When ending a response differently for HEAD requests, put the body-carrying end() call in an else branch (or return early) so the response is never ended twice. | 2 |
| hono | Test each Content-Type regex against parameters (charset), no space after ';', dotted +json subtypes and every legal boundary character, so valid requests are not refused. | 5 |
| hono | When a type adds routes to the schema (route, use, on), build each path with the base path merged in (MergePath), not the raw sub-app or middleware path. | 3 |
| flask | When registering a nested blueprint, make each option such as url_prefix or subdomain fall back to the parent's value when the child's is None. | 2 |

The full output of these runs is in [benchmarks/](https://github.com/kartikayverma56/make-no-mistakes-twice/tree/main/benchmarks).
Measure it on your own repo with `mnmt backtest`.

**Hot files (free, since 0.1).** After an edit to a file that keeps needing fixes, how often did a
fix touch that file within 14 days, compared with edits to other code files?

| Repo (commit) | Hot-file edits needing a fix within 14 days | Other code edits | Lift |
|---|---|---|---|
| django/django (`06ab068c2e`) | 20.4% of 186 | 3.6% of 878 | **5.7x** |
| expressjs/express (`43fca52d`) | 12.6% of 207 | 3.3% of 635 | **3.8x** |
| pallets/flask (`49943b5a`) | 3.3% of 30 | 7.3% of 974 | 0.45x: too few hot-file edits to judge |

## Commands

| Command | What it does |
|---|---|
| `mnmt init` | Add the hooks to every AI tool found, plus the git pre-commit hook |
| `mnmt learn` | Learn this repo's recurring mistakes (once) |
| `mnmt update` | Read only commits that are new since last time |
| `mnmt status` | Show what has been learned here |
| `mnmt forget <id>` | Delete a trap and its guards; never learn it again |
| `mnmt add --glob G --trap T` | Add a trap by hand, for a mistake that never got a fix commit |
| `mnmt check [--base REF]` | Run the guards on staged lines, or on everything since REF (for CI) |
| `mnmt agents-md` | Write the traps into AGENTS.md for tools without hooks |
| `mnmt backtest` | Measure the traps on this repo's own history |

## Files

| File | Commit it? | What |
|---|---|---|
| `.mnmt/rules.json` | yes | the traps |
| `.mnmt/guards.json` | yes | replay-tested guards |
| `.mnmt/verdicts.jsonl` | yes | one line per commit read, so nobody pays to read it again |
| `.mnmt/TRAPS.md` | yes | a readable view for the team |
| `.mnmt/ignore.txt` | yes | traps you deleted |
| `.mnmt/cache.json`, `work/` | no (gitignored) | rebuilt for free |

Session state lives in `~/.cache/mnmt/`, never in the repo.

Before a repo has learned anything, a **starter pack** of 9 traps applies:

- time zones and swallowed errors;
- the same access rule on list, detail and export;
- input validation and strict number parsing;
- migrations that were actually applied, and unbounded queries;
- UI loading, empty and error states;
- fixing every sibling of a bug.

Starter traps fire only on their code pattern and never on test files.

## FAQ

**Does it need good commit messages?** No. It finds mistakes from rework, reverts and review rounds
in the code, and reads the diffs themselves. Good messages help, but they are optional.

**Which languages?** Any language in a git repo. Traps are tied to kinds of file and code patterns,
not to a parser.

**Does my code leave my machine?** Only during `mnmt learn`, and only to the model you choose, as
compact diffs. With Ollama nothing leaves at all. The hooks make no network calls.

**How is it different from memory plugins and review bots?** They learn from other places:

- Session-memory plugins (claude-mem and similar) remember what happened in your past chat sessions.
- Correction-learning plugins (claude-reflect and similar) turn the corrections you type into rules.
- Review bots with learned rules (Cursor Bugbot, Qodo) learn from pull request feedback, and speak
  up after the pull request is open.

This tool learns from the code history itself. So it also knows the bugs a teammate fixed, and the
ones fixed before anybody used an AI tool. It speaks up while the edit is being made, and it keeps a
check only if that check catches the original bug. It works alongside any of the others.

**Does it replace code review, QA or linters?** No. It takes the repeats off their plate, so people
can spend their time on new problems.

**Can my team share it?** Yes. Commit `.mnmt/`. Everyone gets the same traps in whatever AI tool they
use, and nobody pays to learn them again.

**What about a mistake that was never committed as a fix?** Add it with `mnmt add`.

## What it does not do

- It does not make code bug-free. A brand-new kind of mistake is not in any history.
- It cannot see a browser, production data or a third-party system.
- The edit hooks do not see edits made through shell commands (`sed`, `cat >`). The git hook still
  checks them at commit time.
- A hook is advice, and an agent can still ignore it. The finish check makes skipping visible, not
  impossible.

## Security

`.mnmt/*` is committed with the repo, so in a repo you cloned, someone else wrote it.

- Every rule and guard is validated when loaded: sizes, one-line text, regex length, hex commit ids.
- Globs are matched without backtracking.
- A regex that ever stalls a hook is quarantined.
- Git runs with `--end-of-options` and without external diff drivers.
- `mnmt init` only touches the hook entries it added.

See [SECURITY.md](https://github.com/kartikayverma56/make-no-mistakes-twice/blob/main/SECURITY.md).

## Switches

- `touch .mnmt/off` or `MNMT_OFF=1`: turn it off in this repo, or for this session.
- `MNMT_PRIORS=0`: no starter pack.
- `MNMT_SKIP=1`: skip the pre-commit check once.
- `MNMT_DIR=/some/dir`: keep the map outside the repo.

## Development

```
python -m unittest discover -s tests
```

The tests build throwaway repos with planted bugs and check:

- every tool's hook format: Claude Code, Codex `apply_patch`, Gemini `replace`, and Cursor's
  afterFileEdit, postToolUse and stop;
- the installer: merging, running twice, uninstalling;
- the pre-commit hook;
- learning from diffs whose commit messages say nothing;
- part-of-line edits, and the user's own work never being flagged;
- hostile map files.

Issues and pull requests are welcome, especially adapters for more tools and backtest results on
public repositories. See [CONTRIBUTING.md](https://github.com/kartikayverma56/make-no-mistakes-twice/blob/main/CONTRIBUTING.md).

## License

MIT
