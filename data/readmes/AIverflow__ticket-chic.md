# ticket-chic

![ticket-chic 0.2: tickets, agent, moultipass](docs/ticket-chic-0.2.0.png)

Plain markdown tickets in git, for solo devs who build with an AI coding agent across several projects. Not a team tool: just you, your agents and some markdown.

- **Light.** Two Python files (`tickets.py`, `moultipass.py`), standard library only. No server, no account, no database.
- **Plain files.** One markdown file per ticket. Read, grep and diff them like code.
- **Made for agents.** Say "do T3, T4, T5" to Claude Code, Codex or any agent that reads files. Each ticket has a difficulty and a size.
- **A real board.** A static HTML page with filters, search and the full text of each ticket.
- **Private by default.** Your project's repo never names a ticket.

## Quick start
```bash
./install.sh /path/to/project                 # run from this folder; answer 3 questions
# then tell your agent: "read .tickets/WORKFLOW.md, then add 3 tickets for ..."
python3 /path/to/project/.tickets/tickets.py board   # open .tickets/board.html
```
That is all. Then say "do T1, T2" and the agent works through them, one commit each, closing each ticket.

Run `install.sh` again later to update. Your tickets and config stay.

![The board](docs/board.png)

## moultipass: all your projects on one page
Working on several projects at once? `moultipass.py` scans a folder for projects that use ticket-chic and writes one static page, `moultipass.html`, next to itself.
```bash
python3 moultipass.py board ~/projects        # prints the file:// path to open
```
Views (pick one at the top of the page):
- **Cards**: one per project, most recent first. Counts, active goals, last tickets and commits, red/yellow/grey alerts.

  ![Cards](docs/moultipass-cards.png)
- **Table**: one sortable row per project (tickets per status, done and commits this week, not pushed, not committed).

  ![Table](docs/moultipass-table.png)
- **To finish**: what is left behind (commits not pushed, files not committed, old branches, sleeping tickets), each with a command to copy. The page never runs anything.

  ![To finish](docs/moultipass-finish.png)
- **History**: tickets created, started and done, and commits, by day. Narrow it to today or the last 7 days.

  ![History](docs/moultipass-history.png)
- **Activity** (above the cards): one line per project, one mark per event, zoom from 1 day to 30 days.
- **Waiting for you**: the `doing` and `blocked` tickets of all projects, with how long they have waited.

Also:
- `python3 moultipass.py update ~/projects` runs `install.sh` on each project found, one after the other.
- `python3 moultipass.py json ~/projects [--days N]` prints a short JSON summary for an agent. Try: "run `python3 moultipass.py json ~/projects`, then tell me which project and ticket to work on next".

It only reads: nothing is written in your projects, and the folder is scanned on every run (use **How to refresh** in the page header after running `board` again). Projects, the theme and your display choices are kept in the browser.

## Goals and project state
- **Goals** (optional): write outcomes in `.tickets/goals.md` and name one in a ticket with `goal: G1` (or `new -g G1`). The board and moultipass show `done/total` and a bar per active goal.
  ```
  ## G1 The dashboard shows the cost of each session
  status: active
  Why: know what costs me most.
  Done when: I open the page and see the cost of my last session.
  ```
- **State**: `"state": "standby"` or `"finished"` in `.tickets/config.json` folds the project away in moultipass (its git alerts stay). Default is `active`.

## Commands
```bash
python3 .tickets/tickets.py new "Fix the export bug" -d 2 -s S
python3 .tickets/tickets.py set T3 ready
python3 .tickets/tickets.py list         # or: list ready
python3 .tickets/tickets.py board        # then open .tickets/board.html
python3 .tickets/tickets.py done T3 --commit abc1234   # after the commit lands on main
```
Also `show T3`, `done T3`, `sync`, `stats` (counts and tickets as JSON). IDs may be lowercase (`t3`). `list` warns if tickets block each other in a loop. Your agent runs these for you.

---

# Reference

## Install details
1. `./install.sh /path/to/project`.
2. Three questions (Enter takes the default; without a terminal the defaults are used): the ticket folder name (default `.tickets`, used for every `.tickets/` in these docs), the board title, and whether to use git worktrees for parallel tickets (and their folder, as a full path).
3. On a terminal it offers a private `AGENTS.local.md`: the real file goes in `.tickets/` (versioned), a one-line pointer goes in the project root (git-ignored), and one line for `AGENTS.md` tells agents to read it. Without a terminal, or if you say no, it creates nothing and prints the line to add. An existing `AGENTS.local.md` is never overwritten.

On update, `install.sh` finds the ticket folder itself, asks the board title and worktree questions again with your current values as defaults, and commits a change to `config.json` as `Settings`. It removes the old git hook of earlier versions, if it is ours.

## Four ways to work
- **A list of small fixes.** "do T3, T4, T5". This is `chain` mode, the default: one after another, one commit each, each ticket closed right after. You test on the project's `main` after the series.
- **One big or delicate ticket.** "do T12 in validate mode". The agent works on a branch, a reviewer checks, you test and say OK, the agent merges and closes T12.
- **Several tickets in parallel.** Needs `"worktrees": true` and a `worktree_dir` in `config.json` (install can set both). "do T7, T8, T9 in parallel": one worktree per ticket.
- **Add a ticket.** "add a ticket: fix the export bug, difficulty 2".

Mode: say it in your request, or set `"mode"` in `config.json`. Tiers to models: tell the agent, e.g. "light = Haiku, standard = Sonnet, strong = Opus"; if you do not, it asks. Before a run of several tickets, the agent shows a run plan (batches, tests, review) and waits for your OK. Details: [`WORKFLOW.md`](WORKFLOW.md).

## Tickets and roles
A ticket is a markdown file with a short frontmatter: `title`, `status`, `difficulty` (1 to 3: how smart the worker must be), `size` (S, M, L: how much work), `blocked_by` (optional), `goal` (optional). After the work lands on the project's `main`, `tickets.py done <ID> --commit <hash>` moves it to `done/` and records the commit.

Three roles: orchestrator (the agent you talk to; it commits), implementer (codes), reviewer (checks). Tickets ask for a tier (`light`, `standard`, `strong`), never a model. `"roles": false` makes the agent you talk to do the work itself. See [`modules/roles.md`](modules/roles.md) and [`modules/worktrees.md`](modules/worktrees.md).

## Settings
`.tickets/config.json`. All keys are optional. Full detail: [`WORKFLOW.md`](WORKFLOW.md), Settings.
```json
{"title": "My project", "id_prefix": "T", "auto_commit": true, "roles": true,
 "worktrees": false, "worktree_dir": "/home/me/worktrees/app", "mode": "chain"}
```
| Key | Default | Meaning |
|---|---|---|
| `title` | project folder name | board title |
| `id_prefix` | `T` | ticket ID letters |
| `auto_commit` | `true` | commit `.tickets/` after every change |
| `roles` | `true` | agents follow `modules/roles.md` |
| `private` | `true` | the project never names tickets (see Privacy in `WORKFLOW.md`) |
| `worktrees` | `false` | allow a worktree per parallel ticket |
| `worktree_dir` | none | full path of the worktree folder |
| `mode` | `chain` | `chain` or `validate` |
| `state` | `active` | `active`, `standby` or `finished` (read by moultipass) |
| `board_commits` | `10` | recent project commits and branches shown below the board table; `0` hides them |

Statuses are configurable too: see [`WORKFLOW.md`](WORKFLOW.md), Status.

## Storage
`.tickets/` is its own git repo, separate from your project's (which ignores it). Its two branches are not your project's branches:
- **`core`**: the system (`tickets.py`, `WORKFLOW.md`, modules). `install.sh` updates it.
- **`main`**: your tickets and `config.json`. This is not your project's `main`.

```
.tickets/
  T12-login-timeout.md      open ticket
  done/T11-fix-export.md    finished ticket
  board.html                generated board
  config.json               your settings
  WORKFLOW.md  tickets.py  modules/   (the system, from core)
```
Browser choices (pins, project selection, display, theme) live in the browser's `localStorage`; the moultipass page also keeps its view in the URL hash. A different browser or folder starts fresh; nothing breaks if storage is blocked.

## Several machines (optional, lightly tested)
For a few people who sync often; not a team tracker. Off until you use it.
- Share `.tickets/` through its own remote, not `origin`: `git -C .tickets push -u <remote> main` once, then `python3 .tickets/tickets.py sync` commits, pulls and pushes.
- If two machines edit the same ticket, `sync` aborts the rebase, pushes nothing and names the files: fix by hand.
- A second machine: `git clone <remote> /path/to/project/.tickets`, then `./install.sh /path/to/project`.
- One prefix per machine so numbers never clash: `"id_prefix": ["T", "L"]`, and `export TICKETS_PREFIX=L` on the second one.
- Anyone who can push can change `tickets.py`, which agents run: share only with people you trust.

## Develop
Tests: `python3 -m unittest discover -s tests`, or `python3 tests/run.py` (parallel). Lint: `ruff check .`.

MIT license. See [`CHANGELOG.md`](CHANGELOG.md).
