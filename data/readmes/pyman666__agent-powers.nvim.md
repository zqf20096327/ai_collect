# agent-powers.nvim

A lightweight, **Spec-Driven, Audit-Centered** Agent workflow toolkit for Neovim **0.13+**, built on top of
[agent-buffer.nvim](https://github.com/pyman666/agent-buffer.nvim).

[简体中文](./README.zh-CN.md)

## Why Spec & Fresh-Context Audit (Not Multi-Agent Roleplay)

In real AI-assisted engineering, the bottleneck is rarely generating code — it is **thinking clearly before coding** and **challenging the result without confirmation bias**:

- **Explore & Specify first (SDD)**: Spend human attention upfront clarifying intent, non-goals, boundaries, and verifiable acceptance criteria in `spec.md`.
- **One continuous Agent implements**: Avoid fragmented Orchestrator/Subagent telephone-game handoffs; let one capable Agent keep coherent context from code through tests.
- **Repeated Fresh-Context Audits until convergence**: Challenge the implementation with brand-new, **zero-history** read-only audit sessions (preferring a different CLI model when 2+ CLIs are installed), each pinned to a concrete Git snapshot (`audit-round-1.md`, `audit-round-2.md`, …). Fix verified findings (`:AgentPowersRework`) and re-audit with a fresh session until independent audits converge.

## Built-in Workflows

- **`sdd`** *(default)*: `spec` → `implement` → `audit` *(with repeatable Fresh-Context Audit & Rework convergence loop)*
- **`audit`**: `audit` → `fix` → `reaudit` *(standalone fresh-context audit & remediation on existing code/diffs)*
- Plus **declarative custom linear workflows** (`workflows = { ... }`) for any team-specific stage chain.

## Design Principles

- **100% Runtime reuse** — All CLI Agent processes, Terminal Buffers, and RPC messaging stay in `agent-buffer.nvim`.
- **Zero Git engine bloat** — `agent-powers.nvim` never implements a Git UI or Diff engine; Git commands stay with the CLI Agent and `git` CLI.
- **Physical fresh context** — Every `:AgentPowersAudit` round spawns a brand-new isolated Agent buffer with zero prior conversation history, stamped with the current code snapshot SHA/dirty digest.
- **Evidence-backed findings & human gates** — Stages read and write plain Markdown (`spec.md`, `audit-round-N.md`); unexecuted stages can never be skipped, and humans always hold final approval.
- **Built-in Skills** — Ships three focused methodology skills (`agent-powers-spec`, `agent-powers-implement`, `agent-powers-audit`) with conflict-safe sync (`:AgentPowersSyncSkills`).

## Installation (lazy.nvim)

```lua
{
  "pyman666/agent-powers.nvim",
  dependencies = { "pyman666/agent-buffer.nvim" },
  opts = {
    default_workflow = "sdd", -- "sdd" or "audit" (or any custom workflow name)
    default_audit_angle = "all", -- "all" | "spec_compliance" | "correctness" | "regression" | "architecture" | "security"
    roles = {
      main = nil,    -- defaults to agent-buffer default_profile
      auditor = nil, -- auto-picks another runnable CLI profile when available
    },
    -- Optional declarative custom linear workflows:
    workflows = {
      -- bugfix = {
      --   description = "Reproduce -> Fix -> Fresh-Context Audit",
      --   stages = {
      --     { name = "reproduce", role = "main", artifact = "repro.md" },
      --     { name = "fix", role = "main", artifact = "repro.md" },
      --     { name = "audit", role = "auditor", artifact_key = "audit", avoid_role = "main", fresh_context = true, repeatable = true, rework_stage = "fix" },
      --   },
      -- },
    },
  },
}
```

## Commands

| Command | Behavior |
|---|---|
| `:AgentPowersStart[!] [goal]` | Start the default `sdd` workflow (`!` opens the workflow picker) |
| `:AgentPowersWorkflow [name]` | Pick or launch `sdd`, `audit`, or any custom linear workflow |
| `:AgentPowersStatus` | Open the visual Spec & Audit board (stages + audit round history) |
| `:AgentPowersRun[!] [stage]` | Run current stage (`!` restarts a running stage) |
| `:AgentPowersAudit [angle]` | Launch a new **Fresh-Context Audit** round (`audit-round-N.md`) with optional focus angle |
| `:AgentPowersRework[!]` | Send audit findings back to `implement`/`fix` (`!` launches Agent immediately) |
| `:AgentPowersMarkReady` | Mark the active stage ready for the human approval gate |
| `:AgentPowersApprove[!]` | Approve the current human gate (`!` also launches the next stage) |
| `:AgentPowersFocus [stage]` | Focus the Agent buffer for the given (or current) stage |
| `:AgentPowersStop[!]` | Pause (`!` abort) the workflow for human takeover |
| `:AgentPowersResume` | Resume a paused workflow |
| `:AgentPowersSyncSkills[!] [scope]` | Sync built-in skills (`all`, `agents`, `claude`, `project`; `!` backs up & overwrites conflicts) |
| `:checkhealth agent-powers` | Verify runtime, role resolution, synced skills, and active runs |

## License

MIT
