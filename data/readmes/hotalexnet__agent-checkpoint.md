# agent-checkpoint

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Runtime: Python 3](https://img.shields.io/badge/runtime-python3-blue.svg)](https://www.python.org/)
[![Version: 0.7.0](https://img.shields.io/badge/version-0.7.0-2ea44f.svg)](VERSION)

**English** | [中文](./README.zh-CN.md)

**Hand off work between coding agents in the same Git project.** Start in
Codex, then pick up in Claude Code, Pi, OpenCode, or any tool that reads
Markdown. The next agent can see what changed, what you verified, and what
still needs work without access to the original chat.

You control the Markdown files in `.agents/checkpoints/`. The scripts record
Git state and validate the handoff you or your agent write. They need no
model API and do not summarize chats, plan tasks, or sync data.

## Demo

![Terminal demo of repo-checkpoint and repo-resume](./assets/demo.gif)

The workflow is simple: save a handoff at the end of a session, then read it
before exploring the repository in the next session.

## Quick start

Requirements: macOS or Linux, Python 3.10+, Git, and Bash.

```bash
git clone https://github.com/hotalexnet/agent-checkpoint.git
cd agent-checkpoint
bash install-repo-skills.sh
```

From the root of any Git repository:

```bash
SAVE=~/.agents/skills/repo-checkpoint/scripts/save_checkpoint.py
RESUME=~/.agents/skills/repo-resume/scripts/resume_snapshot.py
python3 "$SAVE" --title "fix-login-flow" --agent codex
```

Open the generated draft and replace every `TODO` with actual progress.
Replace the example filename below with the draft’s filename, without its path.
`publish` updates the local `current.md`; it does not push to GitHub.

```bash
python3 "$RESUME" publish 20261213-015017-fix-login-flow.md
```

In the next session, read the handoff from the same repository root:

```bash
python3 ~/.agents/skills/repo-resume/scripts/resume_snapshot.py
```

## What gets installed

The installer places two companion skills under `~/.agents/skills/`:

- `repo-checkpoint` — creates a Markdown handoff in
  `.agents/checkpoints/`.
- `repo-resume` — reads the current handoff, Git status, branch, and recent
  commits.

Both scripts can also be run directly, without an agent runtime.

## Commands

Run these commands from the target repository root.

The table omits the `python3 ~/.agents/skills/.../scripts/` prefix for
readability; use the full paths shown in the example below when copying a
command into a shell.

| Need | Command |
| --- | --- |
| Create a timestamped checkpoint | `save_checkpoint.py --title "work"` |
| Initialize an absent current handoff | `save_checkpoint.py --current --title "active-lane"` |
| Keep a checkpoint indefinitely | `save_checkpoint.py --expires-in 0` |
| Publish a completed draft locally (filename only) | `resume_snapshot.py publish FILENAME` |
| Resume the active lane | `resume_snapshot.py` |
| List lanes | `resume_snapshot.py lanes` |
| Show recent local events for this lane | `resume_snapshot.py recent` |
| List checkpoints and status | `resume_snapshot.py list` |
| Validate structure and metadata | `resume_snapshot.py validate` |
| Reject unfinished `TODO`s too | `resume_snapshot.py validate --strict` |
| Preview cleanup keeping five | `resume_snapshot.py prune 5` |

For example:

```bash
CHECKPOINT=~/.agents/skills/repo-checkpoint/scripts/save_checkpoint.py
RESUME=~/.agents/skills/repo-resume/scripts/resume_snapshot.py

python3 "$CHECKPOINT" --title "fix-login-flow" --agent codex
python3 "$RESUME" validate
python3 "$RESUME" list
```

The generated file is a scaffold. Replace every `TODO` with concrete session
information before handing the repository to another agent.

## Features

Install both skills together. The Python scripts use only the standard library.

- **Local publication:** `publish` validates a completed draft before replacing
  `current.md`. Keep hidden `.bak` backups private. Use `--current` on the save
  script only for first-time initialization. Resume prefers a valid current
  handoff. Check the branch, expiry, and HEAD before continuing.
- **Lanes:** Set `export AGENT_CHECKPOINT_LANE=api` per terminal or pass
  `--lane api` before a subcommand. Lanes separate handoffs, not source edits.
  The default lane keeps the original paths and reads existing handoffs.
- **Conflict protection:** A per-lane lock serializes writes. If the current
  handoff changed since you started the draft, publication exits with code 2.
  Review both files and create a new draft instead of editing the revision.
- **Validation and cleanup:** `validate --strict --current` checks only the
  current handoff. Omit `--current` to include history. Review the `prune`
  preview before authorizing deletion with `--apply`.
- **Optional event logging:** Off by default. Enable it per worktree and lane
  and configure the client. Local events and optional short excerpts never
  replace the handoff. See [setup and privacy](repo-checkpoint/AUTOSAVE.md).

- **Expiry tracking:** new checkpoints expire after 30 days by default.
  Use `--expires-in 0` to disable expiry.
- **Git association:** checkpoints record the branch and base commit. Resume
  reports branch mismatches and missing commits.
- **Secret redaction:** common passwords, tokens, API keys, bearer credentials,
  private keys, and credential-bearing URLs are redacted from generated fields
  before writing. Content you add manually should still be reviewed.
- **Validation:** `validate` checks frontmatter, required sections, expiry,
  credentials, and the recorded commit. `--strict` also rejects `TODO`s.
- **Safe writes:** checkpoint files are written to a temporary file and then
  replaced atomically.

Older timestamped checkpoints without the new metadata remain readable and are
reported as `legacy`.

## How a checkpoint works

Each checkpoint contains these sections:

```text
Agent Handoff       who can resume it and how
Session Goal        what must be completed
Current State       what is already true
Key Chat Context    user intent and constraints
Files In Play       files and data paths that matter
Verification        tests and checks already run
Next Step           the next executable actions
Resume Recipe       the standard recovery command
Git Snapshot        working tree and recent commits
```

The files are ordinary Markdown. You can review, edit, commit, ignore, copy,
or archive them with normal Git workflows.

## Install and upgrade

Install to a different skill directory:

```bash
bash install-repo-skills.sh --target /path/to/skills
```

Upgrade an existing installation from a cloned checkout:

```bash
bash upgrade-repo-skills.sh
```

Upgrade directly from GitHub:

```bash
bash <(curl -fsSL \
  https://raw.githubusercontent.com/hotalexnet/agent-checkpoint/main/upgrade-repo-skills.sh)
```

Use `--no-pull` when testing the current checkout, or `--target DIR` to choose
another installation directory. The installer backs up an existing skill
directory before replacing it.

## Cross-agent and multi-machine use

The handoff is intentionally tool-independent. A typical workflow is:

1. Agent A runs `save_checkpoint.py` and fills in the draft, then publishes it locally.
2. The checkpoint is committed, copied, or left locally according to your
   privacy needs.
3. Agent B runs `resume_snapshot.py` from the same repository.

On another machine, clone this repository and run the installer, or copy the
`repo-checkpoint/` and `repo-resume/` directories into that machine's skill
directory.

## Privacy and Git policy

Checkpoint files may contain project names, paths, task details, and Git output.
Common credential patterns are redacted, but no pattern-based scanner can find
every possible secret. Review a checkpoint before committing it.

To keep personal handoffs out of Git:

```gitignore
.agents/checkpoints/
```

Share only reviewed handoffs with explicit permission. Keep hidden backups and event stores private.

## Limitations

- Resume quality depends on the details written into the checkpoint.
- The scaffold does not summarize an entire conversation automatically.
- A checkpoint with unfilled `TODO`s is a template, not a complete handoff.
- The project targets Git repositories and requires Python 3.10+ and Git.

## Development

Run the test suite and static checks from the project root:

```bash
pytest -q
bash -n install-repo-skills.sh upgrade-repo-skills.sh
python3 -m compileall -q repo-checkpoint repo-resume tests
git diff --check
```

## Project structure

```text
agent-checkpoint/
├── install-repo-skills.sh
├── upgrade-repo-skills.sh
├── repo-checkpoint/
│   ├── SKILL.md
│   ├── adapters/
│   └── scripts/
│       ├── autosave.py
│       ├── lanes.py
│       ├── redact.py
│       └── save_checkpoint.py
├── repo-resume/
│   ├── SKILL.md
│   └── scripts/
│       ├── redact.py
│       └── resume_snapshot.py
├── tests/
├── assets/demo.gif
├── CHANGELOG.md
└── VERSION
```

## License

[MIT License](LICENSE)
