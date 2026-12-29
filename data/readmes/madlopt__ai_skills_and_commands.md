# mad-commands

**Pick up where your last AI coding session left off, even if you switch assistants.**

Save a bug investigation as task 1 in Claude Code today. Tomorrow, run `$mad-resume 1` in Codex to see which fixes failed, what the tests showed, and what to try next. The task lives in a Markdown file in your repo, so you can skip the recap.

The eight skills also help you choose which tests to run and see what’s still unverified. Review a tricky decision with one assistant or ask Claude, Codex, and Gemini to check each other’s answers and flag disagreements.

Start with one assistant. Hooks and background sessions are optional.

## Install

Use Python 3.11 or later, Git and a POSIX shell. From this package, choose the main checkout of a separate Git project. Review the preview before installing.

```sh
./install.sh --preview ../project
./install.sh ../project
cd ../project
python3 tools/doctor.py
python3 tools/continuity/session.py packet 1
```

In a new project the last command shows the sample task and its next action. Replace the sample and its entry in `docs/tasks/README.md` with your task. Save decisions and pending approvals in CURRENT. Open another chat and ask it to resume task 1. In Claude Code use `/mad-resume 1`. In Codex use `$mad-resume 1`. Verify what the client discovered before using a skill.

The installer copies the skills to `.claude/skills` and `.agents/skills` along with the required tools and guides in the checkout. Keep runtime state in the ignored `.mad/` directory. Keep a backup of local changes. To update, preview again and use `./install.sh --upgrade ../project` from the package. Resolve conflicts first. Task records are yours to maintain. Check `.mad/installed-files.json` and your Git changes before removing installed files. Preserve task records and remove any optional hook entries before removing their scripts.

## Commands

| Skill | What to expect |
| --- | --- |
| [mad-doctor](docs/workflow/DOCTOR.md) | Inspect local clients, hooks and context. Share configuration with the other skills offline. |
| [mad-resume](docs/workflow/SESSION.md) | Read the saved task and reserve its worktree for implementation. |
| [mad-investigate](docs/workflow/INVESTIGATE.md) | Compare explanations and identify the next check. |
| [mad-verify](docs/workflow/VERIFY.md) | Choose a test plan and retain evidence for reuse. |
| [mad-council](docs/workflow/COUNCIL.md) | Review a question alone or with one or two guests. |
| [mad-ceo](docs/workflow/CEO.md) | Inspect sessions and relay an authorized answer. |
| [mad-next](docs/workflow/CONTINUITY.md) | Transfer a saved task to a new Codex chat when supported. |
| [mad-cleanup](docs/workflow/STORAGE_CLEANUP.md) | Preview removable worktrees. Removal requires an explicit request and Linux process inspection. |

Run from the main checkout. The basic install leaves client settings alone. For optional hooks, read the continuity guide first. Background launches and live reviews can consume quota or incur charges. Keep session data and approval records private. Local records do not authenticate a person.

## Offline checks

From the package run `python3 scripts/test_install.py`. In a disposable installed project run

```sh
python3 tools/test_council.py
python3 tools/test_ceo.py
python3 -m unittest discover -s tools -p test_doctor.py
python3 -m unittest discover -s tools -p test_checkrun.py
python3 -m unittest discover -s tools -p test_storage_cleanup.py
cd tools/continuity && python3 -m unittest discover
```

These checks use fixtures. Verify client logins, permissions, hooks and messaging on your own supported client versions before relying on automation.
