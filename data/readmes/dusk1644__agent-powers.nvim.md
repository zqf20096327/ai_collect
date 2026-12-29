# agent-powers.nvim

**Native CLI Skill workflows for Neovim 0.13+ — built-in SDD, Fresh-Context Audit, and Git-Backed LLM Wiki.**

Built strictly on top of [agent-buffer.nvim](https://github.com/dusk1644/agent-buffer.nvim).

> **Specify deeply. Implement continuously. Audit independently.**

[简体中文](./README.zh-CN.md)

---

**`agent-powers.nvim`** packages battle-tested engineering methodology as short-name CLI Agent **Skills** (`sdd`, `audit`, `wiki`, `engineering-principles`) paired with a lightweight Neovim launcher, a 3-pane floating Role Composer, and physical fresh-context isolation via `agent-buffer.nvim`.

- **Host launches cleanly; Skills carry the methodology; the CLI Agent does the work.**
- **Human-in-the-loop by default**: `:AgentPowersLaunch` always prefills the shortest native Skill invocation (`/sdd [preset] `, `$audit [simple] `, `/wiki `) with `submit = false` so you inspect or refine the request before pressing Enter, and the skills stop at truth docs / findings for human review.

## Built-in Native-Skill Workflows

| Workflow | Invocation | Modes | Context & Isolation Model | Designed For |
|---|---|---|---|---|
| **`sdd`** *(default)* | `/sdd [preset\|simple]` (`$sdd` on Codex) | `preset` (4-role team via `$AGENT_BUFFER_CLI`) / `simple` (solo) | Continuous `main` session + optional spawned `worker`/`helper`/`auditor` | End-to-end feature delivery & architectural refactors |
| **`audit`** | `/audit [preset\|simple]` (`$audit` on Codex) | `preset` (Auditor + Helper cross-check) / `simple` (solo) | Forced `fresh = true` isolated session, heterogeneous CLI when 2+ CLIs installed, state-isolated report (`AVIM_AUDIT_PATH`) | Whole-project blind audits & hardening |
| **`wiki`** | `/wiki` (`$wiki` on Codex) | Single continuous Agent | Immutable `raw/` → cross-linked `wiki/` + `INDEX.md`, using Git history/diff for change tracking | Vim-as-Obsidian personal vaults & RAG-replacing project knowledge bases |

## Installation (lazy.nvim)

```lua
{
  "dusk1644/agent-powers.nvim",
  dependencies = { "dusk1644/agent-buffer.nvim" },
  opts = {
    default_workflow = "sdd",    -- "sdd" | "audit" | "wiki"
    mode = "preset",             -- "preset" (multi-role team) | "simple" (single Agent solo)
    profile = "collaborative",   -- "solo" | "collaborative" | "audit_focused"
    audit_storage = "state",     -- "state" (outside repo under stdpath("state")/agent-powers/audits/) or "project"
    roles = {
      main = nil,    -- planner & orchestrator (defaults to agent-buffer default_profile)
      worker = nil,  -- primary executor & code builder
      helper = nil,  -- read-only assistant (codebase / docs / research)
      auditor = nil, -- independent blind auditor (auto-picks heterogeneous CLI)
    },
    role_notes = {
      worker = "Execute & code",
      helper = "Search & assist",
      auditor = "Review & guard",
    },
  },
}
```

## Commands

| Command | Behavior |
|---|---|
| `:AgentPowersPresets` | Open the 3-pane floating Workflow Role Composer (`SDD`, `Audit` & `Wiki`: pick Workflow, Mode, assign CLI roles, edit role notes, `Prepare`) |
| `:AgentPowersLaunch <wf> [mode] [args]` | Prepare `sdd`, `audit`, or `wiki` by prefilling the native CLI Skill invocation (`/sdd [preset] `, `/audit [simple] `, `/wiki `) without auto-submitting |
| `:AgentPowersLinkSkills[!] [scope]` | Live-link bundled skills (`sdd`, `audit`, `wiki`, `engineering-principles`, plus `buffer` from `agent-buffer.nvim`) via Junction/Symlink (`detected` default, `all`, `agents`, `claude`, `gemini`, `project`; `!` backs up & replaces conflicts) |
| `:AgentPowersSyncSkills[!] [scope]` | Copy-sync bundled skills safely (`detected` default, `all`, `agents`, `claude`, `gemini`, `project`; `!` backs up & overwrites modified files) |
| `:checkhealth agent-powers` | Verify runtime, role resolution, heterogeneous auditor pairing, resume-flag hygiene, bundled skills, and audit storage |

---

## Core Engineering Principles

1. **Physical Fresh-Context Blind Audits (`Fresh Context ≠ Blind Context`)** — Every `/audit` launch forces `fresh = true` in `agent-buffer.nvim` (stripping session-resume flags like `-c` / `--continue` / `resume`), prefers a heterogeneous CLI profile when 2+ CLIs are installed, and defaults report output (`AVIM_AUDIT_PATH`) outside the repository (`stdpath("state")/agent-powers/audits/<hash>/`) so prior rounds never anchor future blind audits.
2. **Pragmatic Materiality & 4-Bucket Triage** — Bundled `engineering-principles`, `sdd`, and `audit` skills enforce concrete evidence-backed findings on real user paths and prohibit over-engineered defensive code whose maintenance cost outweighs the real risk.
3. **Zero Runtime Reimplementation** — All CLI Agent processes, Terminal Buffers, profile metadata, and inter-agent RPC (`$AGENT_BUFFER_CLI`) live strictly in `agent-buffer.nvim` via its public API.
4. **Standardized Skill Env Contract** — Native Skill launches export `AVIM_AGENT_ROLE`, `AVIM_WORKFLOW`, `AVIM_WORKFLOW_MODE`, `AVIM_PROFILE`, and `AVIM_AUDIT_PATH` (for `/audit`); hosts like aVim additionally export `AVIM_ROLES_FILE` and `AVIM_ROLE_{MAIN,WORKER,HELPER,AUDITOR}` via `agent-buffer.set_env` (skills fall back gracefully to `AGENT_BUFFER_PROFILE` when running standalone).

## License

MIT
