# Cross-Agent Live Handoff · WarmPass

> **Switch coding agents without the cold start, and without paying for the old conversation twice.**

[![zhiyuanvision-lang/WarmPass MCP server](https://glama.ai/mcp/servers/zhiyuanvision-lang/WarmPass/badges/score.svg)](https://glama.ai/mcp/servers/zhiyuanvision-lang/WarmPass)

![Cross-Agent Live Handoff · WarmPass — Antigravity to Claude Code 2-Step Pick & Resume](https://www.zhiyuanv.com/gifs/demo-warmpass-en.gif)

## The problem it solves

You are in the middle of a task and have to change agents: a `429` rate limit, a used-up quota, or a model that is simply better at the next step. The new agent knows nothing about the last hour of work. From there it goes one of two ways:

- **It starts cold.** It reads the repository again, asks what you already answered, and tries the things the previous agent already found do not work.
- **You paste the old conversation.** A session log is often hundreds of thousands of tokens' worth of text. It fills the context window, costs a first turn's worth of quota, and most of it is tool output the new agent does not need.

WarmPass reads the previous agent's session log on your computer (read-only) and hands the new agent a capsule of what matters: the current goal, the decisions already made, the approaches that failed and why, the uncommitted files, and the next step.

## What you save

- **Tokens.** The capsule is capped at 1,500 tokens whatever the size of the session; on our own sessions it came to 475–619. The review page shows the estimate for each handoff, next to the size of the log it replaces.
- **Repeated dead ends.** Failed commands and ruled-out approaches travel with the capsule, so the new agent does not spend turns rediscovering them.
- **Your first ten minutes.** No re-explaining the task, no re-reading the repository.
- **Nothing leaves your computer.** Logs are parsed and distilled locally; secrets are redacted before the capsule is formed. There is no server-side model call to pay for.

Works across **Cursor**, **Claude Code**, **Codex**, **DeepSeek Harness (`dsh`)**, **VS Code**, and **Google Antigravity**, in any direction.

## Install

### DeepSeek Harness (`dsh`)

```bash
dsh plugin --profile web add dsh-warmpass
```

Or add the Zhiyuan Vision official plugin index (`https://zhiyuanv.com/dsh-index.json`) in DeepSeek Harness settings.

### Claude Code / Codex / Cursor / Antigravity (CLI + MCP)

```bash
npx -y warmpass-mcp@latest install --hosts claude-code
npx -y warmpass-mcp@latest install --hosts codex
npx -y warmpass-mcp@latest install --hosts cursor
npx -y warmpass-mcp@latest install --hosts antigravity
```

Or run the MCP server directly:

```json
{
  "mcpServers": {
    "warmpass": {
      "command": "npx",
      "args": ["-y", "warmpass-mcp@latest", "mcp"]
    }
  }
}
```

### VS Code / Cursor / Windsurf / TRAE

Install **Cross-Agent Live Handoff · WarmPass** (`inkmap.warmpass-vscode`) from the [VS Code Marketplace](https://marketplace.visualstudio.com/items?itemName=inkmap.warmpass-vscode) or [Open VSX](https://open-vsx.org/extension/inkmap/warmpass-vscode) (in **TRAE**, you can also install `warmpass-<version>.vsix` from [GitHub Releases](https://github.com/zhiyuanvision-lang/WarmPass/releases/latest) via **Extensions → Install from VSIX** or add the MCP config above in TRAE MCP Settings).

### ChatGPT & OpenAI Codex (Universal Agent Plugin & GitHub Marketplace)

- **ChatGPT Web & Desktop (`chatgpt.com/plugins`)**: Download [`warmpass-chatgpt-plugin.zip`](https://github.com/zhiyuanvision-lang/WarmPass/releases/latest/download/warmpass-chatgpt-plugin.zip), open `https://chatgpt.com/plugins`, and click **Add → Upload plugin archive**.
- **Codex CLI & Enterprise GitHub Marketplace**:

```bash
codex plugin marketplace add zhiyuanvision-lang/WarmPass
```

## Example: Pick & Resume Across Parallel Chats in 2 Steps

Running multiple AI conversations in the same repository (e.g., building Feature A in one window while debugging Module B in another)? Use the **2-step Pick-and-Resume** flow in your new agent chat so sessions never mix up:

**Step 1 — Ask to list parallel sessions:**

```text
Use WarmPass to list recent parallel sessions in this repository
```

Your agent replies with scannable numbered cards (no 36-char UUIDs needed):

> **1. [antigravity]** (`2m ago` · `#899cb2c9`) — Implement WarmPass 6-host handoff & gates · _`products/warmpass/src/engine.ts`_  
> **2. [cursor]** (`1m ago` · `#9827e4d4`) — Check BothPage release parity scripts · _`products/bothpage/scripts/parity-checks.mjs`_  
> _Reply `"Continue session #1: <your next goal>"` to pull that exact session's capsule._

**Step 2 — Pick by number or `#shortId` and continue:**

```text
Continue session #1 (#899cb2c9): audit edge-case bugs and make it release-ready
```

WarmPass pulls that exact `sessionId` with your new `focus`, distilling locked decisions, dead ends, and scoped dirty files into a capsule under 1,500 tokens, locally. (You can also switch parallel sessions visually from the **Session source** dropdown in the 3-second review panel.)

## Features

- **Pull-Based 6-Host Rescue**: Reads local session logs read-only across Cursor, Claude Code, Codex, `dsh`, VS Code, and Antigravity — even after a `429` rate limit or freeze.
- **Anchored Multi-Hop Compaction**: Preserves locked architectural constraints, prior dead ends, and ML baselines across consecutive agent switches (`Claude Code → Cursor → dsh`).
- **Goal-Directed Focus & Editable Drafts**: Pass an optional `--focus` objective and fine-tune `<next_action>` in the 3-second review panel with live token-savings telemetry.
- **ML Negative-Metric Guard**: Automatically flags metric regressions and `NaN`/`Inf` divergence alongside failed commands so the next agent never repeats dead ends.
- **100% Local & Private**: Code, diffs, and transcripts never leave your machine. Secret values are scrubbed automatically before forming the capsule.
- **7-Day Free Trial**: Full functionality for 7 days, then one-time Pro purchase (¥59.9 / $29.9, no subscription).

## Links

- Homepage: https://zhiyuanv.com/warmpass.html
- Pricing & All Products: https://zhiyuanv.com/software.html#warmpass
- Issues & Support: https://github.com/zhiyuanvision-lang/WarmPass/issues
- Privacy Policy: https://zhiyuanv.com/software.html#warmpass-privacy
