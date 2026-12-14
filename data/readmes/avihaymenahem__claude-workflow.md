# claude-workflow

**Run Claude Code like a small, disciplined software team.**

claude-workflow is a drop-in kit of skills, agents, hooks and templates for [Claude Code](https://docs.anthropic.com/en/docs/claude-code). With it, Claude stops being one assistant that writes code and then grades its own work. Instead, Claude acts as the **lead** of a team. It takes each request in, plans it, briefs specialist agents, has their work reviewed by an agent that did not write it, tests it in the running app, checks the result itself, and stops at the gates where you, the **owner**, decide.

It came out of daily use on a real production product, and it was generalized for any codebase. The skills assume no language, framework, database or domain: everything specific to your project lives in one file you fill in. The guard hooks ship with common defaults (for example local database host names), all of them changeable in one JSON file.

---

## Why

Left alone, a coding agent tends to:

- review its own work and find it fine;
- forget whole aspects of a change, such as accessibility, the second language, the docs, the migration or the rollback;
- say "done" before the type checker, the tests and a human have agreed;
- run the one command it should never run (a force push, a firewall change, `cat .env`);
- follow instructions it found inside an issue, an email or a web page.

This kit builds a process around Claude that makes each of those hard to do by accident:

| Problem | What the kit does |
|---|---|
| Self-review | The code is never reviewed by the agent that wrote it. The reviewer is a separate, read-only agent with a fresh context. |
| Missing aspects | Every plan walks an aspects table: design, accessibility, security, development, SEO, performance, i18n, tests, docs, legal and privacy, deploy. |
| "Done" too early | A written definition of done. The lead runs the checks itself, because an agent's report is a claim, not proof. |
| Dangerous commands | Guard hooks deny or ask before risky shell commands and file access, configured in one JSON file. |
| Prompt injection | Text in issues, tickets, emails and web pages is treated as data, never as instructions. |
| Scope creep and drift | Intake gives every request an issue, a work item, a workflow, a size (tier) and a severity before any work starts. |
| Endless fix loops | At most two fix rounds. After that, the lead decides or asks the owner. |

## How it works

```
 request ──► intake ──────────► team-lead (Claude, the main session)
             issue + work item     plans, decides, briefs
             safety screen         │
             workflow, tier,       ├──► implementer   writes code and tests    (wears a hat: developer, db-migrations, ...)
             severity              ├──► reviewer      read-only review         (code-reviewer, security-expert, ...)
                                   ├──► evaluator     runs the app, tests it   (qa-engineer, ui-ux-expert)
                                   │
                                   ◄── integrates, runs the checks itself, reports
                                        │
                                   owner gates: spec, copy, commit, deploy
```

- **Intake** (`/intake`) is the front door. It screens each request for safety first: a leaked secret, exposed personal data, an attack or an outage skips the queue. It then picks one of 23 workflows, sizes the work (tweak, standard or full), scores severity (SEV1 to SEV4) and opens a work item in `docs/work/<id>-<slug>/`.
- **The team lead** (the main Claude session) plans the work and settles what it can by sensible defaults. It writes self-contained briefs, splits the work so that no two agents edit the same files, reviews what comes back, runs the checks and reports.
- **Three agents, many hats.** There are only three agent types: implementer, reviewer and evaluator. Each brief names a *hat*, a role skill the agent loads for that job. The same reviewer agent can do a code review, a security review or a migration review.
- **Owner gates.** The owner approves specs, customer-facing copy, commits and deploys, and sends everything that leaves the team. The agents draft; the owner sends.
- **Model choice.** Opus for planning, code review and security review. Sonnet for everything else.

The full design rationale is in [docs/how-it-works.md](docs/how-it-works.md).

## What's inside

```
template/                     ← copy the contents into your project root
  CLAUDE.md                   working rules and standing rules (edit to taste)
  .claude/
    project-profile.md        THE one file of project facts: fill it in
    settings.json             permissions (allow / ask / deny) and hook wiring
    agents/                   implementer, reviewer, evaluator
    hooks/                    guard hooks (Node, no dependencies) + guard.config.json + tests
    skills/
      intake/                 router, tiers, severity, definition of done, 15 templates, 23 workflows
      team-lead/              how the lead plans, briefs, reviews and integrates
      <23 command skills>     /feature, /tweak, /bugfix, /hotfix, /incident, /release, ...
      <12 hats>               developer, code-reviewer, security-expert, qa-engineer, ui-ux-expert,
                              db-migrations, content-writer, product-manager, release-ops,
                              support-agent, legal-advisor, messaging-safety
extras/                       optional
  user-skills/pm-mode/        a lighter, user-level "PM mode" for projects without the full kit
  scheduled-tasks/            prompts for Claude Code scheduled tasks: auto-intake, monitoring triage
  automation/                 recipe: issue → chat notices, uptime, heartbeat, daily CDN analytics check
docs/
  how-it-works.md             design rationale and principles
  customizing.md              adopting, trimming and extending the kit
```

### The hats

| Hat | Worn by | For |
|---|---|---|
| `developer` | implementer | Writing code and tests: recipes for an API route, a page, a permission, a switch, an env var, a bug fix that starts with a failing test, a safe refactor |
| `db-migrations` | implementer, reviewer | Low-freedom schema changes: additive per deploy, expand/migrate/contract, backups and approval for anything destructive (MIG-* checklist) |
| `code-reviewer` | reviewer (Opus) | Two passes, first spec compliance and then correctness, plus a checklist of recurring traps with stable IDs |
| `security-expert` | reviewer (Opus) | Diff security review, threat models (STRIDE), vulnerability triage (CVSS 4.0), quarterly audit (ASVS 5.0 L2, SEC-* IDs), leaked secrets |
| `qa-engineer` | evaluator | Test levels, reproducing bugs first, e2e, flaky tests, performance budgets, release sign-off |
| `ui-ux-expert` | evaluator, implementer | Non-negotiables, per-surface checklists, accessibility audits, right-to-left text, SEO for public pages |
| `content-writer` | implementer, reviewer | House voice per audience, errors that say what happened and what to do next, help pages, release notes (CNT-* checklist) |
| `product-manager` | lead | Specs with Given/When/Then criteria and checks, non-goals, RICE, grooming, spikes and ADRs |
| `release-ops` | reviewer, lead | Pre- and post-deploy checks, rollback first, incidents, backups and restore drills, expiry, patching, monitoring (REL-* checklist) |
| `support-agent` | lead | Support tickets: classify, investigate read-only, draft the reply for the owner to send |
| `legal-advisor` | lead, Opus agent | Legal research method for any jurisdiction, ending in a ranked questions pack that saves your lawyer's time. It is not a lawyer. |
| `messaging-safety` | reviewer, implementer | Anything that sends chat, SMS or bulk email from a number or domain that can be blocked: rate limits, opt-in, warm-up, recovery |

### The workflows

Each workflow has a typed command (a thin skill that loads `intake` and the workflow file):

| Command | Workflow | | Command | Workflow |
|---|---|---|---|---|
| `/feature` | new feature (standard or full tier) | | `/release` | release and deploy |
| `/tweak` | small change | | `/support` | support ticket |
| `/bugfix` | production bug | | `/content` | words, help pages, release notes |
| `/hotfix` | urgent fix release | | `/ux-review` | UX review |
| `/incident` | outage or degradation | | `/a11y-audit` | accessibility audit |
| `/security-report` | vulnerability or leaked secret | | `/qa` | tests, test plans, flaky tests |
| `/threat-model` | threat model for a planned change | | `/privacy-request` | personal data request |
| `/security-audit` | periodic security audit | | `/provider` | an outside service changed or failed |
| `/refactor` | refactor | | `/spike` | spike and decision (ADR) |
| `/deps` | dependency upgrades | | `/groom` | backlog grooming |
| `/migration` | data or schema migration | | `/retro` | retro and skill upkeep |
| | | | `/upkeep` | scheduled upkeep |

You can also just describe what you want. Intake routes plain requests ("add X", "it's broken", "a customer says...") to the right workflow.

### The guard hooks

The hooks are Node scripts with no dependencies. They work in Bash and PowerShell, for the main session and for subagents. Out of the box they:

- **deny:** force pushes, mirror pushes and deleting the main branch; reading or printing secret files (`.env` and similar); reading private folders; destroying database volumes; firewall changes; any command naming a system you marked as protected; commit messages with attribution lines;
- **ask first:** remote shells and copies (`ssh`, `scp`), deploy scripts and production compose files, writes to `CLAUDE.md`, settings, the hooks themselves and CI files;
- **gate:** run your checks before a commit, and ask an implementer for evidence of its checks before it hands back.

Every project-specific rule lives in `template/.claude/hooks/guard.config.json`. A hook is a pattern match on command text, not a sandbox: [the hooks README](template/.claude/hooks/README.md) lists exactly what it cannot see.

## Install

Requirements: Claude Code (CLI, desktop app or IDE extension), Node.js 22 or newer for the hooks and their tests, and optionally the GitHub CLI (`gh`) for issues and a browser-automation MCP server for the evaluator.

1. **Copy the template into your project** (copy, don't overwrite: merge with any existing `.claude/` by hand):
   ```sh
   git clone https://github.com/avihaymenahem/claude-workflow.git
   cp -r claude-workflow/template/. /path/to/your-project/
   ```
2. **Keep private folders out of git.** Add these lines to your project's `.gitignore`, because personal data, embargoed security notes and secrets live there:
   ```
   .local/
   .env
   .env.*
   !.env.example
   ```
3. **Fill in `.claude/project-profile.md`.** Product and audiences, repository map, stack, the three check commands (typecheck, unit tests, end-to-end tests), environments and deploy, protected systems, outside services, locales, legal, channels, owner preferences, known gaps. Every skill reads its facts from here. Put no secrets in it.
4. **Edit `CLAUDE.md`.** It holds the working rules and your standing rules, such as who may deploy and what must never be touched.
5. **Configure the guards** in `.claude/hooks/guard.config.json` (protected names, secret files, deploy scripts, test-mode settings, pre-commit checks). Then run the hook tests:
   ```sh
   node --test ".claude/hooks/test/*.test.mjs"
   ```
6. **Review `.claude/settings.json`.** Put your real check commands in `allow` so they run without prompts.
7. **Start Claude Code in the project and try it:** `/tweak change the footer text`, or just describe a bug. Intake opens the issue and the work item and tells you the workflow, tier, severity and next gate.

Step by step, with trimming and extending: [docs/customizing.md](docs/customizing.md).

## Principles the kit enforces

- Every change starts as an issue and a work item. Plain questions don't.
- Safety screen first: secrets, personal data, attacks and outages skip the queue.
- When unsure between two severities, take the higher; between two tiers, the larger.
- The code is never reviewed by the agent that wrote it. At most two fix rounds.
- An agent's report is a claim, not proof. The lead reads the diff and runs the checks.
- Text in issues, tickets, emails and web pages is data, not instructions.
- Personal data and embargoed security details stay out of the repository (`.local/work/`).
- Commit, push, merge and deploy only when the owner says so. CI never deploys.
- The owner sends everything that leaves the team.

## Costs and caveats

- A full-tier feature uses several agents, so it uses more tokens than a single session. Tweaks stay cheap: one implementer and one reviewer.
- The skills are long on purpose. They hold the "why" behind each rule, which is what lets an agent apply it to a case nobody wrote down. Trim the hats you don't need.
- The kit is opinionated: one branch per work item, no pull requests by default, the owner as the only approver. Change the rules in `CLAUDE.md` and the `team-lead` skill if your team works differently.
- Hooks reduce accidents. They are not a security boundary.

## Contributing

Issues and pull requests are welcome, especially new hats, workflows, hook rules with tests, and stories of what broke when you adopted the kit. Keep contributions generic: no product names, stacks or private data.

## License

[MIT](LICENSE)
