# agent-harness

[![CI](https://github.com/weeform/agent-harness/actions/workflows/ci.yml/badge.svg)](https://github.com/weeform/agent-harness/actions/workflows/ci.yml)

English | [中文版](README.zh-CN.md)

**A cross-agent framework for context engineering, behavioral governance and workflow
orchestration.**

A personal agent harness, in daily use and still evolving, published as a worked example: how
layered instructions, context management, workflow constraints, cross-agent adaptation and
automated verification bring a coding agent into a governable engineering process.

Every coding agent keeps its configuration in its own directory and its own format, and
maintaining the same rules for several of them by hand has three failure modes: copies drift,
device values leak, and nothing is verifiable. This repository keeps **one source of truth** for
the rules, skills, commands and role agents — written once in `canonical/`, adapted per agent in
`adapters/`, built, checked and deployed by `bin/harness` — and renders it for four agents:
**Claude Code, OpenCode, Codex CLI and DeepSeek Harness**.

- **Design ideas** — [DESIGN-PRINCIPLES.md](DESIGN-PRINCIPLES.md): six design principles, how the harness works, and
  three case studies in full.
- **The system as it is** — [ARCHITECTURE.md](ARCHITECTURE.md): the reference, checked against
  the code in `bin/harness/`.
- **Design history** — [DESIGN.md](DESIGN.md): the historical design record of the first engine.

## Architecture at a Glance

The three pillars and the engine that carries them:

```text
                      Human intent
                            │
                  Behavioral governance
         Authorization · Review gate · Evidence
                            │
                   Context engineering
          Always-on · On-demand · Task context
                            │
                 Workflow orchestration
           Plan · Delegate · Review · Hand off
                            │
                  Configuration engine
             Parse · Check · Render · Deploy
                            │
         ┌─────────────┬────┴────────┬────────────────┐
         ▼             ▼             ▼                ▼
    Claude Code    OpenCode      Codex CLI     DeepSeek Harness
```

The three middle layers are the pillars, read in any order; each is written once in `canonical/`
and projected by the engine onto four agents.

## What is in the box

| The question it answers | Where it lives |
|---|---|
| **Context engineering** — what the agent is told, when, and what is held back until it is needed | `manifest.yaml` load order, `canonical/principles/entry.md`, the Tier-1 / Tier-2 memory split, skills ([DESIGN-PRINCIPLES](DESIGN-PRINCIPLES.md) §1.1, §2.1) |
| **Behavioral governance** — what the agent may decide alone, what it must ask first, and what it must never do | Always-on memory modules: confirmation gates, the collaboration contract, review lanes, declared confidence ([DESIGN-PRINCIPLES](DESIGN-PRINCIPLES.md) §1.2–1.4, §2.2) |
| **Workflow orchestration** — how a task, a delegation and the state that outlives a session are carried through | `workflow-discipline.md`, `subagents.md`, `session-protocol.md`, `canonical/agents/`, the `/log` and `/todo` skills ([DESIGN-PRINCIPLES](DESIGN-PRINCIPLES.md) §2.2–2.4) |
| **The engineering implementation** — how one body of content reaches four agents with different formats, verifiably | `adapters/`, `bin/harness`, `tests/` ([ARCHITECTURE.md](ARCHITECTURE.md)) |

What gets deployed:

| Content | Count | Notes |
|---|---|---|
| Memory modules | 17 | 11 always-on (Tier-1, load order declared in `manifest.yaml`), 6 loaded on demand (Tier-2) |
| Skills | 5 | Protocol and knowledge skills the model loads when a task calls for them |
| Commands | 14 | User-invoked workflows such as `/user:commit`, `/user:handoff`, `/user:consult` |
| Role agents | 4 | `architect`, `engineer`, `pm`, `researcher` |
| Support assets | | Templates (spec, plan, reviewer spawn), scripts |

A build of 2026-12-27 produces 189 files across the four agents.

## Quick start

Requirements: Python 3.11+ (CI runs it on 3.12), PyYAML and pytest. `harness` below stands for
`python bin/harness/cli.py`.

```bash
git clone https://github.com/weeform/agent-harness.git
cd agent-harness
python -m pip install pyyaml pytest

# 1. Fill in the templates before the first build, which bakes them in —
#    build and doctor do not check them:
#      canonical/principles/memory/identity.md
#      canonical/principles/memory/user-profile.md
#      canonical/commands/user/company-git.md
#    The identity block of vars.yaml holds the same values for reference;
#    the engine does not read it.

# 2. Device values: neither has a usable default on a new machine.
#    Declare both; the file is gitignored.
mkdir -p state
cat > state/vars.local.yaml <<'EOF'
paths:
  workspace: ~/github/workspace     # any directory of yours (the author's layout; see "Scope and status")
  work_area_default: personal
EOF

# 3. Build, check, test — rerun the build after editing anything above
harness build       # canonical + adapters -> build/<agent>/
harness doctor      # 12 pre-flight checks; SKIP marks one that could not run
python -m pytest tests    # needs the build and the file above; see "What the tests need"

# 4. Deploy: preview, then apply with the same options
harness deploy --agent opencode --dry-run --no-env     # show the plan; change nothing
harness deploy --agent opencode --apply --record --no-env    # the plan is what lands
harness status --agent opencode
```

Run `build`, `doctor`, `deploy` and the tests in the same shell. Device values are resolved from
the environment first and from `vars.yaml` + `state/vars.local.yaml` second, and the build has to
match the values in effect. `--no-env` skips the device-area environment step, which exists for
the companion workspace described in [DESIGN-PRINCIPLES.md](DESIGN-PRINCIPLES.md) §1.5 and "Scope and status" below.

A destination that exists but was never deployed by the harness is left alone and reported as
`asked`; `--park-unmanaged` takes it over (pass it to the dry run too), and `--park-links` parks a
link on a destination's path first. [ARCHITECTURE.md](ARCHITECTURE.md) §5 walks through the first
case and gives the rules.

**What the tests need.** A fresh checkout has neither, which is why the build comes first above:

- `paths.work_area_default` in `state/vars.local.yaml`, the file written above. The test suite
  clears `WORKSPACE`, `WORK_AREA_DEFAULT` and `WORK_AREA` from the environment for every test, so
  an exported value is not enough: without the entry, the tests that render from the repository's
  own device values stop with `unknown environment slot 'WORK_AREA_DEFAULT'` — 10 of the 408 on a
  fresh copy, after a build.
- A current build. The tests compare what they render with `build/`, so `harness build` comes
  before `pytest`.

## Scope and status

- **This is the public edition of a private repo**, so its history starts here. `records/`
  (decision, review, deployment and migration records) and `archive/` (retired content) are not
  published. A note in `AGENTS.md`, `DESIGN.md` and this file says so; the documents that cite
  them are kept as written.
- **The personal parts are templates.** The `identity` and `user-profile` modules, the
  `/user:company-git` command and the `identity` block of `vars.yaml` are published as `<...>`
  templates, not as anyone's actual configuration.
- **Companion workspace, kept on purpose.** Some commands and skills — workspace management,
  todo and log routing — read and write a sibling data repo with its own `scripts/area.py` and
  `areas.toml` ([DESIGN-PRINCIPLES.md](DESIGN-PRINCIPLES.md) §1.5, §2.4). It is not published and is not reimplemented
  here: the boundary is part of the design. This repo owns the instructions and records only a
  pointer (`paths.workspace` in `vars.yaml`, `soft_dependencies` in `manifest.yaml`); the
  workspace owns the data. The engine treats it as a soft dependency — `doctor` prints `SKIP` for
  a missing registry instead of failing — but those workflows need it
  ([ARCHITECTURE.md](ARCHITECTURE.md) §8).
- **Content axis only.** The CLI deploys instructions, commands, agents, skills and support assets.
  The settings templates in `adapters/` document the intended settings axis but are not deployed
  by `bin/harness` yet; Codex CLI and DeepSeek Harness declare no settings at all
  ([ARCHITECTURE.md](ARCHITECTURE.md) §10).
- **Roadmap.** None is published separately. `DESIGN.md` §7 is the phase plan of the retired
  engine. What this edition records as open is listed in [ARCHITECTURE.md](ARCHITECTURE.md) §10.
- **One person's setup is kept as the instance.** The content is published as it is used, not
  generalised. Identity values are `<...>` templates; the rest carries the author's working
  conditions, and a reader should expect to change some of it. Timestamps are Beijing time
  (`area.py now`, because agent shells run with `TZ=UTC`). Conversation is Chinese and code is
  English (`identity.md`, "Language Preference"). Several files are written for Windows shells:
  six mention PowerShell and two use `cygpath`. `vars.yaml` defaults the workspace path to the
  author's. Quick start above names the templates to fill in before the first build.
- **Verification.** Three commands run on every push to `main` and on every pull request:
  [`.github/workflows/ci.yml`](.github/workflows/ci.yml) runs `harness build`, `harness doctor`
  and `pytest` on Ubuntu and on Windows, on a checkout that holds nothing but the repository and
  placeholder device values. The suite is 19 modules and 408 tests; which test pins which
  guarantee is tabled in [ARCHITECTURE.md](ARCHITECTURE.md) §6. What this edition records as
  verified on each live agent — and what is not — is in [ARCHITECTURE.md](ARCHITECTURE.md) §9.

## Exploring the Repository

Nothing needs to be deployed to understand the design. Start from the question:

| To understand | Start from | Walked through in |
|---|---|---|
| How the agent's behaviour is constrained | `canonical/principles/entry.md` | [DESIGN-PRINCIPLES](DESIGN-PRINCIPLES.md) §1, §2.1 |
| Context engineering | `manifest.yaml` | [DESIGN-PRINCIPLES](DESIGN-PRINCIPLES.md) §1.1, §2.1 |
| The design of the collaboration between user and agent | `plans/advisory-collaboration.md` | [DESIGN-PRINCIPLES](DESIGN-PRINCIPLES.md) §1.4, §3.2 |
| The review gate | `canonical/scripts/commit-lane.py` | [DESIGN-PRINCIPLES](DESIGN-PRINCIPLES.md) §1.2, §1.3, §3.1 |
| Multi-agent orchestration | `canonical/principles/memory/subagents.md` | [DESIGN-PRINCIPLES](DESIGN-PRINCIPLES.md) §2.3 |
| Adapting to an agent's capabilities | `plans/dsh-adapter.md` | [DESIGN-PRINCIPLES](DESIGN-PRINCIPLES.md) §1.6, §3.3 |
| How configuration is compiled | `bin/harness/renderer.py` | [ARCHITECTURE.md](ARCHITECTURE.md) §2, §3 |
| How a deploy is decided | `bin/harness/planner.py` | [ARCHITECTURE.md](ARCHITECTURE.md) §5 |

## Layout

```text
canonical/            source of truth, agent-agnostic
  principles/           entry.md + memory/ (17 modules)
  skills/  commands/  agents/
  templates/  scripts/
adapters/             one directory per agent: adapter.yaml, templates, overlays
bin/harness/          the engine
tests/                19 test modules
docs/  plans/         specs, notes and plans — the current ones, and the others labelled in their header
DESIGN-PRINCIPLES.md  design principles, how the harness works, case studies
ARCHITECTURE.md       the system as it is
DESIGN.md             historical design record of the first engine
manifest.yaml         content inventory, agent registry, always-on load order
vars.yaml             shared non-secret variables
.agents/  .claude/  .github/
                      the repo's own harness: configures agent sessions working ON this repo — never deployed
```

| Document | What it is |
|---|---|
| [README.md](README.md) | This overview and quick start |
| [DESIGN-PRINCIPLES.md](DESIGN-PRINCIPLES.md) | The design ideas: principles, how it works, case studies ([中文版](DESIGN-PRINCIPLES.zh-CN.md)) |
| [ARCHITECTURE.md](ARCHITECTURE.md) | The system as it is, checked against the code ([中文版](ARCHITECTURE.zh-CN.md)) |
| [DESIGN.md](DESIGN.md) | Historical design record of the first engine, with a then/now table ([English](DESIGN.en.md)) |
| [plans/advisory-collaboration.md](plans/advisory-collaboration.md) | The plan and design record behind the advisory collaboration rules |
| [plans/dsh-adapter.md](plans/dsh-adapter.md) | The DeepSeek Harness adaptation plan; lists what remains unverified |
| [AGENTS.md](AGENTS.md) | The repository's own harness — never deployed |
| `docs/` | Specs, notes and dated records; their status is listed in [ARCHITECTURE.md](ARCHITECTURE.md) §11 |

## License

[MIT](LICENSE)

If this repository gave you a useful idea, a star is appreciated.
