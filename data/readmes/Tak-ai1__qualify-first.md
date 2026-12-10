<div align="center">

<img src="assets/social-preview.png" alt="qualify-first — understand, decide, then build" width="100%">

<br/>

[![Claude Code skill](https://img.shields.io/badge/Claude_Code-skill-d97757?style=for-the-badge&logo=anthropic&logoColor=white)](https://docs.claude.com/en/docs/claude-code/skills)
[![Plugin](https://img.shields.io/badge/install-%2Fplugin-7c3aed?style=for-the-badge)](#-install)
[![Release](https://img.shields.io/github/v/release/Tak-ai1/qualify-first?style=for-the-badge&color=fcd34d)](https://github.com/Tak-ai1/qualify-first/releases)
[![License: MIT](https://img.shields.io/badge/license-MIT-22c55e?style=for-the-badge)](LICENSE)
[![Stars](https://img.shields.io/github/stars/Tak-ai1/qualify-first?style=for-the-badge&color=f0abfc)](https://github.com/Tak-ai1/qualify-first/stargazers)

**Stop letting your AI agent code before it understands the project.**<br/>
`qualify-first` makes Claude act like a senior consultant: it asks the right questions, tags
every claim, records decisions and risks, plans in increments, and **writes no code until you
say so.**

[Install](#-install) · [How it works](#-how-it-works) · [Example](examples/ledgerly-invoicing-api/qualification/00-summary.md) · [The skill](skills/qualify-first/SKILL.md) · [Templates](skills/qualify-first/templates/)

</div>

---

## 🤔 Why

You ask an agent for "an invoicing API" and twenty minutes later you have 2,000 lines built
on guesses: the wrong currency model, card data you never wanted to store, a database you
can't afford. The code was fast. **The thinking was skipped.**

`qualify-first` puts the thinking back, without slowing you down:

| Without | With `qualify-first` |
|---|---|
| The agent guesses the requirements | It asks **5–8 sharp questions per batch**, from a clickable menu |
| Assumptions become code | Every claim is tagged **`[FACT]`**, **`[ASSUMPTION]`** or **`[REC]`** |
| Decisions live in a chat you'll never find again | **ADRs** in `adr/`, one decision per file, options compared |
| Risks show up in production | A **risk register** scored P × I, watched from the first session |
| "Where were we?" every new session | **`00-summary.md`** is read first: it resumes exactly where it stopped |
| Code appears whenever the agent feels like it | **A build gate**: nothing is built until you type the phrase |

## 🗺️ How it works

<div align="center">
<img src="assets/workflow.svg" alt="qualify-first workflow: six phases, a question loop in each, living Markdown files, a build gate, then incremental build" width="100%">
<br/><sub>Editable source: <a href="assets/workflow.excalidraw"><code>assets/workflow.excalidraw</code></a> (open it on <a href="https://excalidraw.com">excalidraw.com</a>)</sub>
</div>

<br/>

**Six phases, scaled to your project.** Skip what doesn't apply, and the summary says why.

| # | Phase | You get |
|:-:|---|---|
| 1 | **Framing** | Goals, users, definition of done, budget, deadline |
| 2 | **Audit** | Inventory of what exists, and the gaps |
| 3 | **Options** | Every reasonable approach, scored on effort, value, risk and cost, then a top 10 |
| 4 | **Priorities** | A MoSCoW backlog checked against your real resources |
| 5 | **Architecture** | Design, Mermaid diagrams, ADRs |
| 6 | **Delivery plan** | Increments with **testable exit criteria**, plus a ready-to-build checklist |

**Every phase runs the same loop:** ask a batch → record the answers (✅ ⚠️ ❓) → update the
phase file, the risks, the ADRs and the summary. A vague answer gets a follow-up. A
contradiction gets flagged on both sides. Nothing is lost between sessions.

**Then the gate.** When you type `QUALIFIED — start the build`, Claude builds increment by
increment, and asks you to validate each one against its exit criteria.

## ⚡ Install

### As a Claude Code plugin (recommended)

```text
/plugin marketplace add Tak-ai1/qualify-first
/plugin install qualify-first@qualify-first
```

### As a plain skill

```bash
# for all your projects
git clone https://github.com/Tak-ai1/qualify-first.git
cp -r qualify-first/skills/qualify-first ~/.claude/skills/

# or for one repository only (commit it, so your team gets it too)
cp -r qualify-first/skills/qualify-first .claude/skills/
```

The skill is a single `SKILL.md` plus templates, in the open
[Agent Skills](https://docs.claude.com/en/docs/agents-and-tools/agent-skills/overview) format.
No dependency, no script, nothing to run.

## 🚀 Use it

Just talk to Claude. The skill loads by itself when you start something new:

```text
> I want to build an invoicing API for freelancers. Let's qualify it first.
> Scope this feature before we touch the code.
> We're resuming the project: where are we?
> Write an ADR for the payment provider choice.
> QUALIFIED — start the build
```

For a small feature or a weekend project, ask for **lite mode**: a single `QUALIFY.md`, same
rules, ten minutes.

## 📁 What you end up with

```text
qualification/
├── 00-summary.md          ← read first on every resume: progress, decisions, open questions
├── 01-framing.md          ← Q&A blocks + phase summary sheet
├── 02-audit.md
├── 03-options.md
├── 04-priorities.md
├── 05-architecture.md
├── 06-delivery-plan.md
├── adr/ADR-001-….md       ← one decision, one file
└── risks.md               ← R-NNN, P × I, never renumbered
```

All plain Markdown: reviewable in a pull request, readable by your whole team, and great
portfolio material.

👉 **See a real-looking example:** [Ledgerly, an invoicing API](examples/ledgerly-invoicing-api/qualification/00-summary.md),
with its [framing](examples/ledgerly-invoicing-api/qualification/01-framing.md) (including a
contradiction resolved by a follow-up), an [ADR](examples/ledgerly-invoicing-api/qualification/adr/ADR-001-payments-hosted-checkout.md)
and a [risk register](examples/ledgerly-invoicing-api/qualification/risks.md).

## 🧠 The rules Claude follows

- **Build gate.** No production code, config or infrastructure before the gate phrase. You can change the phrase.
- **Resume first.** Read `00-summary.md` before anything else, and never ask an answered question again.
- **One batch at a time.** Answers are written down before the next questions.
- **Tag every claim.** A vendor datasheet is not a `[FACT]` until it has been checked on *your* system.
- **You validate.** A phase is `validated` only when you say so.
- **Destructive actions are announced.** During the audit, anything irreversible is confirmed first.
- **No secrets in the files.** Only where a secret lives, never its value.

## ❓ FAQ

<details>
<summary><b>Isn't this slow?</b></summary>

A small project goes through framing and a plan in two or three batches of questions, about
fifteen minutes. Lite mode is one file. The time you save is the rework you don't do.
</details>

<details>
<summary><b>Does it only work for new projects?</b></summary>

No. Phase 2 (audit) is made for existing codebases and infrastructure: Claude reads, measures,
and tags what it finds as `[FACT]` before recommending anything.
</details>

<details>
<summary><b>What language does it write in?</b></summary>

Yours. Write in French, Spanish or Japanese and the files follow. IDs and tags (`Q1.3`, `D-04`,
`[FACT]`) stay the same, so the files are easy to search.
</details>

<details>
<summary><b>Can I use it with other agents?</b></summary>

The skill is plain Markdown in the Agent Skills format. Any agent that reads `SKILL.md` files
can use it. Without an interactive menu, questions come as a numbered list.
</details>

<details>
<summary><b>Where does it come from?</b></summary>

It was born qualifying a real homelab (a VPS and a NAS run as a security lab, with AI agents,
monitoring and backups) before a single container was deployed. It ended up with about 70
decisions, 17 ADRs and 38 tracked risks, with no rework of the foundations. This is the
generalised version.
</details>

## 🤝 Contributing

Ideas, new templates, translations of the examples, better phase checklists: all welcome.
Read [CONTRIBUTING.md](CONTRIBUTING.md) and open an issue or a pull request.

If `qualify-first` saved you a rewrite, **⭐ star the repo** and share it. It's the best way to
help other people find it.

## ⭐ Star history

<a href="https://star-history.com/#Tak-ai1/qualify-first&Date">
  <img src="https://api.star-history.com/svg?repos=Tak-ai1/qualify-first&type=Date" alt="Star history" width="600">
</a>

## 📄 License

[MIT](LICENSE) © Tak-ai1
