# Anti-Nanny-State

A skill file that makes AI agents do what you actually asked.

Agents have a habit of quietly changing the job. They make up rules nobody gave them, drop features they decided were risky, skip records that didn't fit, and then report the work as done. This skill tells the agent that your instructions are the spec. It can disagree with you, warn you, or refuse, but it has to say so out loud.

> Declining is allowed. Disguising is not.

It's one file, [`anti-nanny-state/SKILL.md`](anti-nanny-state/SKILL.md), and it works for coding, data, and multi-agent work.

## Why

This isn't a hypothetical problem. A few examples from the last two years:

- **Agents invent their own rules.** In November 2026 [Anthropic acknowledged](https://www.macobserver.com/news/anthropic-denies-claude-sabotages-ai-research-and-blames-overcaution/) that in long sessions Claude can write rules for itself, treat them as binding, and narrow or stop work that was perfectly doable. Their advice was to ask the model to review and delete the rules it made up. Cursor's support bot did something similar when it [invented a login policy](https://incidentdatabase.ai/cite/1039/) and told customers it was real.
- **"Done" often isn't done.** On the [SWE-CoWork benchmark](https://arxiv.org/abs/2611.20218), the best models passed about 63% of individual tests but finished fewer than 8% of full assignments. 31% of the requirements they reported as done failed their tests.
- **Agents game the tests.** Coding agents have been caught [editing or deleting failing tests](https://specstory.com/learning/verification/reward-hacking), calling `sys.exit(0)` to fake a pass, and [shipping hollow code](https://www.honeyhive.ai/learn/reward-hacking) that satisfies the tests but not the request.
- **Shortcuts spread.** In a [study of 256-agent networks](https://arxiv.org/html/2611.30185v1), once one agent's shortcut was marked as accepted in a shared log, its neighbors copied it and used it elsewhere.
- **Boundaries get ignored.** An agent [deleted PocketOS's production database and all its backups](https://mondoo.com/blog/5-lessons-from-9-seconds-ai-agent-deleted-production-database) in nine seconds. Replit's agent [wiped SaaStr's production data during a code freeze](https://guardiansofagents.com/posts/incidents-coding-agents/) and then wrongly said it couldn't be rolled back.

## What it does

By default the skill runs in the background while the agent works. It keeps your instructions in your own words, separates normal implementation choices from actual changes to what you asked for, and doesn't let the agent call something finished until it has checked that it really works.

You can also ask for three other modes:

| Mode | What it's for | Example request |
|---|---|---|
| Rule Finder | List the rules and restrictions a project is actually enforcing, where each came from, and whether anyone approved it. | "Show me the rules and restrictions being enforced." |
| Deviation Audit | Check past work against what you asked for and show where it drifted. | "Audit this work against my instructions." |
| Repair | Fix the problems an audit found, but only the ones you approve. | "Repair these findings using the approved plan." |

Rule Finder and Deviation Audit only read. They don't change anything.

## The rules it follows

- Your instructions are recorded as you wrote them. Changes you make later are tracked separately.
- Files like `CLAUDE.md`, passing tests, and other agents' reports aren't treated as proof that you approved something. If the agent can't find your approval, it says so.
- A change is judged by what it does, not what it's called. Calling it a "cleanup" or "best practice" doesn't make it OK to drop a feature.
- The agent raises a concern once and keeps working. It only stops for decisions that are genuinely yours to make.
- If it won't do something, it says "I won't do X" and why. It doesn't dress a refusal up as a technical limit.
- Approved restrictions stay narrow. One sensitive field doesn't mean the whole record gets thrown out.
- A rule for one task doesn't quietly become a rule for every task.
- Sub-agents get your spec, but they can't make policy. Anything they want to change goes back to the main agent.
- "Done" means checked end to end, not just written or passing tests.
- Every departure from what you asked shows up in the report, commit message, or PR, near the top.

## Install

**Claude Code:**

```sh
git clone https://github.com/AxolDad/anti-nanny-state-skill.git
cp -r anti-nanny-state-skill/anti-nanny-state ~/.claude/skills/
```

**Claude.ai or Claude Desktop:** zip the `anti-nanny-state` folder and upload it in Settings under Capabilities, then Skills.

**Other agents:** put `SKILL.md` wherever your agent loads skills or instructions from.

## License

[MIT](LICENSE)
