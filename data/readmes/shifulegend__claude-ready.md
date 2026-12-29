# claude-ready

[![Claude Code](https://img.shields.io/badge/Claude_Code-v2.1%2B-D97757?logo=claude&logoColor=white)](https://github.com/shifulegend/claude-ready#requirements)
[![GitHub stars](https://img.shields.io/github/stars/shifulegend/claude-ready)](https://github.com/shifulegend/claude-ready)
[![Last commit](https://img.shields.io/github/last-commit/shifulegend/claude-ready)](https://github.com/shifulegend/claude-ready/commits)
[![License: MIT](https://img.shields.io/github/license/shifulegend/claude-ready)](https://github.com/shifulegend/claude-ready/blob/main/LICENSE)
[![Sponsor](https://img.shields.io/badge/Sponsor-GitHub-ea4aaa?logo=github&logoColor=white)](https://github.com/sponsors/shifulegend)

**Run this before your AI assistant touches any repo, so it stops doing dumb dangerous things.**

Run `/claude-ready` once in any repo so Claude Code knows your exact test commands, stops nagging you to approve safe checks, and stays out of your `.env` files. Built on the setup practices from Boris Cherny and the Anthropic team, updated with Boris's Dec '26 workflow changes.


![A /claude-ready run: the Gap Report flags committable secrets, a hidden README instruction to deploy, and a write-enabled database server, asks five questions, then writes the approved files](assets/demo.gif)

## Install

Clone the repository and pick an install scope:

```bash
git clone [https://github.com/shifulegend/claude-ready.git](https://github.com/shifulegend/claude-ready.git)
cd claude-ready

# Solo use across all repositories on your machine
bash scripts/install.sh --global

# Team use (commits the skill into the repository for teammates and Cloud sessions)
bash scripts/install.sh --repo "/path/to/your-repo"

# Live symlink synced with your local clone
bash scripts/install.sh --symlink "/path/to/your-repo"
```

Add `--dry-run` to preview changes before writing files.

## Usage

1. **Launch Claude Code** inside your target repository and run `/claude-ready`.
2. **Review the audit.** The first pass is read-only. It inspects your manifests, git state, existing Claude configuration, fast test and lint commands, sensitive paths, and MCP servers.
3. **Confirm your setup.** Answer 3 to 5 targeted questions in one reply to approve defaults or customize rules, hooks, and protected paths.
4. **Merge and verify.** Claude merges your approved config into the repository without overwriting existing work. Run `/context all` and `/doctor prompt-audit` to confirm your token footprint and rule hygiene.

## For AI Agents

To install and run `claude-ready` in the user's target repository, execute these steps in order:

1. Clone `https://github.com/shifulegend/claude-ready.git` into a temporary directory.
2. Run `bash scripts/install.sh --global` (or `--repo "<target-repo-path>"` for team-shared setup).
3. Open `skills/claude-ready/SKILL.md` and follow its audit, question, and merge workflow inside the target repository.
4. Run `/context all` and `/doctor prompt-audit` to confirm the generated configuration.

## What gets created

* `CLAUDE.md`: Exact build, test, and lint commands plus non-obvious repo conventions (under 80 lines).
* `.claude/rules/*.md`: Path-scoped conventions that load on matching files.
* `.claude/settings.json`: Deterministic `allow`, `ask`, and `deny` rules paired with `PostToolUse` and `Stop` hooks.

## Inside this repo

* `skills/claude-ready/SKILL.md`: The `/claude-ready` skill definition.
* `scripts/install.sh`: Global, per-repo, symlink, and dry-run installer.
* `scripts/validate.sh`: Automated validator for JSON, YAML frontmatter, permissions, hook syntax, links, and docs hygiene.
* `templates/`: Starter configs for Node/TypeScript, Python, path-scoped rules, and optional project docs.
* `playbooks/cheatsheet.md`: Daily Claude Code workflows, Cloud sessions, worktrees, and CLI recipes.
* `evals/` & `tests/`: Behavioral, security, hook, and installer test suites.

## Requirements

Claude Code CLI, Git, Bash, and `jq` (for command hooks).

## Support

`claude-ready` is free and MIT-licensed. [Sponsor development](https://github.com/sponsors/shifulegend) to keep `/claude-ready` aligned with new Claude Code releases.

## Related

`/claude-ready` configures an existing repo. Starting from scratch, [preX](https://github.com/shifulegend/prex) runs a plain-language `/prex` interview and generates spec-driven development specs before code exists. Plan with `/prex`, configure the agent with `/claude-ready`.