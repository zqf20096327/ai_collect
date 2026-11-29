<div align="center">

<a href="https://soumyarauth.github.io/skills-hub/">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset=".github/assets/banner-dark.svg">
    <img alt="Skills Hub: engineering disciplines your agent brings in on its own" src=".github/assets/banner-light.svg" width="100%">
  </picture>
</a>

<br>

[![Validate](https://img.shields.io/github/actions/workflow/status/soumyaRauth/skills-hub/validate.yml?branch=main&style=for-the-badge&label=validate&logo=githubactions&logoColor=white)](https://github.com/soumyaRauth/skills-hub/actions/workflows/validate.yml)
[![Skills](https://img.shields.io/badge/skills-20-ea580c?style=for-the-badge&logo=bookstack&logoColor=white)](#-the-skills)
[![Agent Skills](https://img.shields.io/badge/Agent_Skills-compatible-1c1917?style=for-the-badge&logo=markdown&logoColor=white)](https://code.claude.com/docs/en/skills)
[![Claude Code](https://img.shields.io/badge/Claude_Code-plugin-D97757?style=for-the-badge&logo=claude&logoColor=white)](integrations/claude-code/README.md)
[![License: MIT](https://img.shields.io/github/license/soumyaRauth/skills-hub?style=for-the-badge&color=16a34a)](LICENSE)
[![Stars](https://img.shields.io/github/stars/soumyaRauth/skills-hub?style=for-the-badge&logo=github&color=eab308)](https://github.com/soumyaRauth/skills-hub/stargazers)

**Agent Skills for real engineering work.** Installable with the Skills CLI, and usable with<br>
Claude Code and other agents that support Agent Skills. No hosted service: markdown, one optional MCP server that serves a project's knowledge,<br>
and [Runway](#-runway), a local tool that tells you whether a prompt will finish before your Claude Code limit.

[**🌐 Website**](https://soumyaRauth.github.io/skills-hub/) &nbsp;·&nbsp;
[**⚡ Install**](#installation) &nbsp;·&nbsp;
[**🧰 Skills**](#-the-skills) &nbsp;·&nbsp;
[**💛 Empathy**](#-empathy) &nbsp;·&nbsp;
[**📈 Growth**](#-growth) &nbsp;·&nbsp;
[**🔀 How they compose**](#-how-they-compose) &nbsp;·&nbsp;
[**🔧 Tools**](#-tools) &nbsp;·&nbsp;
[**🧹 Uninstall**](#uninstalling) &nbsp;·&nbsp;
[**📖 Ecosystem**](ECOSYSTEM.md)

</div>

<br>

```bash
# install all twenty skills; asks which agents, and project or global
npx skills add soumyaRauth/skills-hub --skill '*'

# uninstall all twenty, and nothing else
npx github:soumyaRauth/skills-hub uninstall
```

One skill only: `npx skills add soumyaRauth/skills-hub --skill impact-map`.
Claude Code only, or as a plugin: see [Installation](#installation).

> [!IMPORTANT]
> **Leaving takes one command too.** [Uninstalling](#uninstalling) removes all
> twenty skills from every agent, and leaves your other skills alone.

## 🧰 The skills

| | Skill | What it does | When | Security |
| :-: | --- | --- | --- | :-: |
| 🗺️ | **[impact-map](skills/impact-map/README.md)** | Maps the blast radius of a proposed change: what it affects, why, and how confident the analysis is | *Before* you write the code | [![Security: A — Skills Directory](https://www.skillsdirectory.com/api/skills/soumyarauth-impact-map/badge)](https://www.skillsdirectory.com/skills/soumyarauth-impact-map) |
| ✅ | **[proof-driven-dev](skills/proof-driven-dev/README.md)** | Turns a request into an outcome contract, implements it, and proves each requirement with evidence. You get VERIFIED / REVIEW / BLOCKED, not an essay | *While* you write it | [![Security: A — Skills Directory](https://www.skillsdirectory.com/api/skills/soumyarauth-proof-driven-dev/badge)](https://www.skillsdirectory.com/skills/soumyarauth-proof-driven-dev) |
| 🛡️ | **[production-guard](skills/production-guard/README.md)** | Validates whether a change is safe to ship: behavior, regressions, failures, security, data integrity, performance, operations | *After* you write it, before you merge | [![Security: A — Skills Directory](https://www.skillsdirectory.com/api/skills/soumyarauth-production-guard/badge)](https://www.skillsdirectory.com/skills/soumyarauth-production-guard) |
| 🌐 | **[practical-localizer](skills/practical-localizer/README.md)** | Localizes an app into natural, context-aware target-language product copy instead of literal translation | *When* you take the product to another language | [![Security: A — Skills Directory](https://www.skillsdirectory.com/api/skills/soumyarauth-practical-localizer/badge)](https://www.skillsdirectory.com/skills/soumyarauth-practical-localizer) |
| 🔎 | **[engineering-investigator](skills/engineering-investigator/README.md)** | Investigates a vague complaint by evidence: competing hypotheses, discriminating experiments, and a short conclusion that may be *not our fault* | *When* something is already broken and nobody knows why | [![Security: A — Skills Directory](https://www.skillsdirectory.com/api/skills/soumyarauth-engineering-investigator/badge)](https://www.skillsdirectory.com/skills/soumyarauth-engineering-investigator) |
| 🧭 | **[project-compass](skills/project-compass/README.md)** | Works out what the project is becoming and what you are actually trying to accomplish, then tells you what to do next. Usually that means building what you asked for and saying nothing | *Across* everything, quietly | [![Security: A — Skills Directory](https://www.skillsdirectory.com/api/skills/soumyarauth-project-compass/badge)](https://www.skillsdirectory.com/skills/soumyarauth-project-compass) |
| 📐 | **[standards-compass](skills/standards-compass/README.md)** | Works out which standards, security frameworks, accessibility requirements, privacy obligations and AI governance frameworks actually apply to your software, then audits it against them with evidence | *Whichever* of those you never consciously chose | [![Security: A — Skills Directory](https://www.skillsdirectory.com/api/skills/soumyarauth-standards-compass/badge)](https://www.skillsdirectory.com/skills/soumyarauth-standards-compass) |
| 📦 | **[dependency-guard](skills/dependency-guard/README.md)** | Decides whether a dependency should come in: whether it is needed at all, whether the package is the one you meant, what it brings with it | *Before* anything is installed | [![Security: A — Skills Directory](https://www.skillsdirectory.com/api/skills/soumyarauth-dependency-guard/badge)](https://www.skillsdirectory.com/skills/soumyarauth-dependency-guard) |
| 🤝 | **[api-contract-guard](skills/api-contract-guard/README.md)** | Settles what an API, webhook or event promises: the house conventions, the decisions consumers will build against, breaking or not | *Before* anyone integrates | [![Security: A — Skills Directory](https://www.skillsdirectory.com/api/skills/soumyarauth-api-contract-guard/badge)](https://www.skillsdirectory.com/skills/soumyarauth-api-contract-guard) |
| 🚀 | **[deployment-compatibility](skills/deployment-compatibility/README.md)** | Assesses a project against a specific target server: what it requires, what the server provides, what has to change. Then it verifies what it can | *Before* you deploy it there | [![Security: A — Skills Directory](https://www.skillsdirectory.com/api/skills/soumyarauth-deployment-compatibility/badge)](https://www.skillsdirectory.com/skills/soumyarauth-deployment-compatibility) |
| 🏛️ | **[architecture-engineer](skills/architecture-engineer/README.md)** | Works out what a system's structure should be, through questions, options and recorded decisions. Then it plans the migration and verifies the result | *Before* the shape is decided, and when it has to change | [![Security: A — Skills Directory](https://www.skillsdirectory.com/api/skills/soumyarauth-architecture-engineer/badge)](https://www.skillsdirectory.com/skills/soumyarauth-architecture-engineer) |
| 🌱 | **[project-kickoff](skills/project-kickoff/README.md)** | Turns an idea into a written spec, a boring stack you already know, and a skeleton whose install, test and run commands actually ran | *Before* there is any code | [![Security: A — Skills Directory](https://www.skillsdirectory.com/api/skills/soumyarauth-project-kickoff/badge)](https://www.skillsdirectory.com/skills/soumyarauth-project-kickoff) |
| 🗂️ | **[delivery-planner](skills/delivery-planner/README.md)** | Turns a spec into milestones and vertical-slice tickets, and keeps Jira, Trello, Nextcloud Deck, GitHub, GitLab, Linear or plain files in sync as work moves | *Before* the building starts, and whenever a ticket moves | [![Security: A — Skills Directory](https://www.skillsdirectory.com/api/skills/soumyarauth-delivery-planner/badge)](https://www.skillsdirectory.com/skills/soumyarauth-delivery-planner) |
| 🚢 | **[release-engineer](skills/release-engineer/README.md)** | Builds and runs the path to users: PR checks, one artifact, staging on merge, an authorized production promotion, a smoke check, a rollback tried before it is needed | *When* a verified change has to reach users | [![Security: A — Skills Directory](https://www.skillsdirectory.com/api/skills/soumyarauth-release-engineer/badge)](https://www.skillsdirectory.com/skills/soumyarauth-release-engineer) |
| 📡 | **[observability-baseline](skills/observability-baseline/README.md)** | Puts logs, health checks, error tracking, an uptime check, one alert, a restore-tested backup and a runbook in place, each proven by making it fire | *Before* the first production launch | [![Security: A — Skills Directory](https://www.skillsdirectory.com/api/skills/soumyarauth-observability-baseline/badge)](https://www.skillsdirectory.com/skills/soumyarauth-observability-baseline) |
| 📓 | **[project-knowledge](skills/project-knowledge/README.md)** | Writes down how the codebase works (architecture, dated decisions, gotchas) in committed files, keeps it current from each diff, and serves it to the next developer through an MCP server | *Once*, then every few commits on its own | — |
| 🔗 | **[skills-pipeline](skills/skills-pipeline/README.md)** | Runs the skills you pick from a numbered menu, in the order you pick, and ends in a ledger with one status per stage | *Only* when you type `/skills-pipeline` | [![Security: A — Skills Directory](https://www.skillsdirectory.com/api/skills/soumyarauth-skills-pipeline/badge)](https://www.skillsdirectory.com/skills/soumyarauth-skills-pipeline) |
| 🏁 | **[delivery-lead](skills/delivery-lead/README.md)** | Takes the next ready ticket and drives it to done (proven, merged, tracker moved), then the next, until the milestone ships or only you can decide | *Only* when you ask it to work through the tickets | [![Security: A — Skills Directory](https://www.skillsdirectory.com/api/skills/soumyarauth-delivery-lead/badge)](https://www.skillsdirectory.com/skills/soumyarauth-delivery-lead) |

Each badge is a live [Skills Directory](https://www.skillsdirectory.com/authors/soumyarauth)
scan of that skill's `SKILL.md`, re-rendered whenever the listing is re-scanned;
the link goes to the skill's own page with the full findings. Grade A means the
static scan found few risk signals — a starting point, not a guarantee, and
bundled scripts and references are not part of the score.
`project-knowledge` is not listed there yet, so it has no badge.

## 💛 Empathy

The skills above ask whether the work is correct. This one asks whether it is
good *for the person on the other end*. **Design with empathy:** start by
asking how people feel while they use what we build, understand their needs
more deeply than anyone else does, then build for those people. It applies the
same standard to software products and to books, because both are an
experience between a creator and one human being.

| | Skill | What it does | When |
| :-: | --- | --- | --- |
| 💛 | **[human-empathy](skills/human-empathy/README.md)** | Evaluates and improves how people experience a product or a book: journeys, errors, forms and trust; reader fit, learning progression, explanation, technical accuracy, page design and PDF accessibility. Separates evidence from imagination, scores ten empathy dimensions against a published rubric, finds root causes, and makes the changes when you ask | *When* you want to know what it is like to use or read what you made |

```bash
npx skills add soumyaRauth/skills-hub --skill human-empathy
```

It never invents users, readers, quotes or research, runs a book's code
rather than trusting it, renders PDF pages rather than reading extracted
text, and hands conformance questions (WCAG, PDF/UA, consent) to
`standards-compass`. A typo or a label change stays a typo or a label change.

## 📈 Growth

The skills above make the work correct and good for the people using it.
This one makes sure the right people can *find* it. It runs a website's
search visibility as a long-term project, with the person behind the site as
a first-class target: when someone searches your name, what do they find?

| | Skill | What it does | When |
| :-: | --- | --- | --- |
| 📈 | **[seo-growth](skills/seo-growth/README.md)** | Discovers the site and its owner, verifies what stands between them and search results, ranks the next best action, makes the safe changes in the site's own code and validates them, and keeps per-domain records (strategy, backlog, history, baselines, experiments) so each session continues the last. Personal-brand work covers name searches, namesakes, identity consistency and Person structured data | *Whenever* you want to be found: `/seo-growth https://your-site` |

```bash
npx skills add soumyaRauth/skills-hub --skill seo-growth
```

It never invents search volumes, rankings or traffic, never promises
rankings, and labels every claim with its evidence. It asks before
publishing, redirects, robots, canonical or sitemap changes, outreach or
anything paid, and it declines link schemes and other spam tactics even when
asked. Two bundled standard-library scripts audit pages and crawl a site
(including a local build checked against production URLs) and analyze a
Search Console export.

## 🔀 How they compose

They compose, and none requires the others.

```mermaid
flowchart LR
    ticket([🎫 ticket]) --> IM[🗺️ impact-map] --> PD[✅ proof-driven-dev] --> PG[🛡️ production-guard] --> ship([🚢 ship])
    AC[🤝 api-contract-guard] -. interface others deploy against .-> PD
    DG[📦 dependency-guard] -. brings in a dependency .-> PD
    PG --> PL[🌐 practical-localizer] --> ship2([🚢 ship in another language])
    incident([🔥 incident]) --> EI[🔎 engineering-investigator] -- cause --> PD
    server([🖥️ a named server]) --> DC[🚀 deployment-compatibility] -- remediate · verify --> deploy([📦 deploy])
    design([💭 a design question]) --> AE[🏛️ architecture-engineer] -- options · decision · migration --> target([🎯 target])

    classDef skill fill:#fff7ed,stroke:#ea580c,color:#7c2d12
    classDef io fill:#f5f5f4,stroke:#a8a29e,color:#1c1917
    class IM,PD,PG,PL,EI,DC,AE,AC,DG skill
    class ticket,ship,ship2,incident,server,deploy,design,target io
```

| | |
| --- | --- |
| 🏛️ **architecture-engineer** | Invited only. It never opens a review uninvited |
| 🏁 **delivery-lead** | Opt-in only. *"Work through the backlog"* → next ticket → proven → merged → tracker moved → next |
| 🔗 **skills-pipeline** | Opt-in only. `/skills-pipeline` → pick `1,3,6,7,10` → each runs → ledger |
| 🧭 **project-compass** | Sits underneath all of it, and answers a different question: given where this project is heading, is this ticket the right next thing at all |
| 📐 **standards-compass** | Sits underneath it too, and answers another one: what this software should have been measured against all along |

## 🧑‍🚀 From idea to production, alone

The goal: one developer, even a first-timer, takes a project from an idea to a
monitored production app and works like a team of specialists.

```
💭 idea ─▶ 🌱 project-kickoff ─▶ 🗂️ delivery-planner ─▶ 🏁 delivery-lead ─┐
            spec · stack · skeleton   milestones · tickets     next ticket    │
                                      any tracker                             ▼
     ┌──────────── per ticket: the disciplines that ticket earns ────────────┐
     │ 🗺️ impact · 📐 standards · 🤝 contract · 📦 dependency · ✅ proof      │
     └───────────────────────────────────┬──────────────────────────────────┘
                                         ▼
       🛡️ production-guard ─▶ 🚢 release-engineer ─▶ 📡 observability-baseline ─▶ 🌍 users
```

Tickets live wherever you already keep them (Jira, Trello, Nextcloud Deck,
GitHub, GitLab, Linear) or in plain files. They move on their own as work
happens, within the autonomy you set once in `.delivery/config.yml`. Merging to
the main branch and deploying to production wait for your yes unless you say
otherwise. The lead stops for a product decision only you can make.

## ✨ You don't call them. They show up

There are no slash commands to remember. The agent sees every installed
skill's description, and each description says when that skill applies *and
when it does not*. The agent brings in the ones the request needs, judging
from the request and from what the repository shows.

| | |
| --- | --- |
| 🤖 **Automatic** | *"Add password reset"* is a Standards Compass and ProofBuild request. *"Why does checkout randomly fail?"* is an Engineering Investigator one. You don't have to say so |
| 🧩 **Composed** | Several skills can share one task. Impact Map maps the surface, Standards Compass names the controls, ProofBuild proves the result, and each hands the rest on in a one-line `HANDOFF` |
| 🤫 **Quiet** | A button label, a typo, a patch bump: nothing loads. A skill loaded for the last request says nothing on this one unless this one earns it |
| 👁️ **Visible** | When skills shape the work, one line says which: `⚡ Impact Map · Standards Compass — rename reaches report SQL; export carries personal data` |
| 🎛️ **Still manual** | Name one (*"use Impact Map first"*) or type `/impact-map`. Type `/skills-pipeline` to pick a sequence of them yourself. *"Skip the standards review"* is honored. A live hazard (a reachable security hole, data loss, money at risk) is still said, once |

This is the agent's judgment steered by the descriptions, not a keyword router,
and it is measured, not promised. [`evals/activation/`](evals/activation/README.md)
runs real sessions against the fixtures and checks which skills load, and which
must not. [ECOSYSTEM.md](ECOSYSTEM.md) explains how the pieces fit, including
the skills considered and deliberately not added.

> [!TIP]
> **In Claude Code, also add the short standing instruction** from
> [integrations/claude-code](integrations/claude-code/README.md). In the
> activation suite, it is what gets Claude to reach for the skills during
> implementation work, not only when a request sounds like the skill's own name.
> The skills alone passed 30 of 38 cases, and with the instruction they passed 37
> of 38. Neither setup loaded a skill where it should have stayed quiet. The same
> folder has an optional colored active-skills status line, and Runway, which
> estimates each prompt before it runs and lets you decide whether to send it.

## 📚 Meet the skills

A walkthrough of every skill, with an example of what each one produces, is in
**[SKILLS.md](SKILLS.md)**. Each skill's own README, linked from
[the table above](#-the-skills), is the full reference.

## 🔧 Tools

Skills shape how the agent works. Tools are small programs that run on your
machine and do one job exactly, so the model never has to estimate it. They
cost no tokens.

### ⛽ Runway

**Can I afford this prompt? Runway estimates it before it runs, and lets you decide.**

```bash
npx -y github:soumyaRauth/skills-hub runway install-hooks --statusline
npx -y github:soumyaRauth/skills-hub runway calibrate
```

For Claude Code. It needs Python 3, with no packages, no API key and no network.

When you press Enter, Runway estimates the prompt before Claude sees it, and
holds it back so you decide. It answers the question that matters: **how long
you can keep working once this prompt has run**, if it turns out quick, typical
or heavy. Nothing is sent and nothing is spent until you decide:

```
⛽ Runway · waiting for you to confirm this prompt

⏳ TIME LEFT after this prompt: ~1h05m
   if it turns out typical, at your pace over the last hour · ~1h07m left right now

✅ Should fit, even if it turns out heavy.

   If it turns out  Steps   Tokens   Time left after
   quick                1   360.7k   ~1h06m
 ▸ typical              3     1.1M   ~1h05m
   heavy               19     6.9M   ~55m

   5h window   46% used · resets in 3h53m
   Context     36% used
   Based on    your last 20 prompts · 13 of 15 landed in this range

👉 To run it: press ↑ then Enter within 2 min. To drop it, do nothing; it was not sent.
```

Send it again (Up, Enter) to run it, or do nothing to drop it. When a prompt
could run out partway, the message says so (here with the quota set to 92%
used, to show it):

```
⛽ Runway · waiting for you to confirm this prompt

⏳ TIME LEFT after this prompt: ~3m
   if it turns out typical, at your pace over the last hour · ~5m left right now

⚠️  May not finish before your 5-hour limit if it turns out heavy.

   If it turns out  Steps   Tokens   Time left after
   quick                1   360.7k   ~4m
 ▸ typical              3     1.1M   ~3m
   heavy               19     6.9M   limit hit partway

   5h window   92% used · resets in 2h00m
   Context     36% used
   Based on    your last 20 prompts · 13 of 15 landed in this range

👉 Run it anyway: press ↑ then Enter within 2 min. To drop it, do nothing; it was not sent.
```

The status line shows what is left all the time:

```
⛽ context 10% · 5h used 33% · resets in 4h00m · time left ~1h05m at this pace
```

<details>
<summary><b>Deep dive</b>: how it estimates, and the limits</summary>

One prompt runs several steps (API calls), and each step re-reads the whole
context. So a prompt of N steps costs at least N × the current context, plus
outputs and tool results. What a prompt costs depends almost entirely
on how many steps Claude takes, and that is decided while it works. On real
history, neither the prompt's wording nor the prompts before it predicted the
number of steps. Once the steps are known, though, the cost is close to
exact. So Runway shows the time left after a quick, a typical and a heavy
outcome, with step counts from your own prompts (10th percentile, median, 90th
percentile), and says how often past prompts landed inside that range. *Fits*
means even the heavy case fits, *won't fit* means not even the quick case
does, and *may not fit* is everything in between.

*Time left* is the room left after the prompt, divided by your pace over the
last hour (or your average this window, after a break), and it stops at the
reset. The quota is Claude Code's own reading (percent used, reset time),
which the status line receives on Pro, Max and Ultra plans, so Runway never
guesses your plan's limit. The measurements refresh in the background every
six hours.

`"gate"` in `~/.claude/runway/config.json` sets when it holds a prompt back:
`"always"` (the default) before every prompt, `"risky"` only when a prompt may
not fit, or `"off"`. Only the quota
can pause a prompt. A full context is compacted and the turn carries on.
`runway check "<prompt>"` gives the same verdict from a terminal without
sending anything, and `runway status` shows context, quota, burn rate and time
left.

It checks itself: `runway backtest` replays your transcripts, predicting each
prompt only from the prompts before it, and reports how many landed inside the
range. `runway accuracy` does the same for live prompts. A prompt heavier than
nine in ten of your past prompts lands above the range: that is the case it
cannot foresee. Until you have five prompts of history, the range uses
starting defaults and says so. The status line example is illustrative.

</details>

**[Full documentation →](integrations/claude-code/README.md#6-runway-how-much-room-is-left)** &nbsp;·&nbsp; **[Website →](https://soumyarauth.github.io/skills-hub/runway.html)**

<br>

## Installation

```bash
# every skill; asks which agents, and project or global
npx skills add soumyaRauth/skills-hub --skill '*'

# every skill, no prompts: add -g for global, leave it out for this project
npx skills add soumyaRauth/skills-hub --skill '*' -g -y

# every skill, Claude Code only
npx skills add soumyaRauth/skills-hub --skill '*' -a claude-code --copy

# choose from a list, or name one
npx skills add soumyaRauth/skills-hub
npx skills add soumyaRauth/skills-hub --skill impact-map
```

<details>
<summary>One skill at a time: every install command</summary>

```bash
npx skills add soumyaRauth/skills-hub --skill api-contract-guard
npx skills add soumyaRauth/skills-hub --skill architecture-engineer
npx skills add soumyaRauth/skills-hub --skill delivery-lead
npx skills add soumyaRauth/skills-hub --skill delivery-planner
npx skills add soumyaRauth/skills-hub --skill dependency-guard
npx skills add soumyaRauth/skills-hub --skill deployment-compatibility
npx skills add soumyaRauth/skills-hub --skill engineering-investigator
npx skills add soumyaRauth/skills-hub --skill human-empathy
npx skills add soumyaRauth/skills-hub --skill impact-map
npx skills add soumyaRauth/skills-hub --skill observability-baseline
npx skills add soumyaRauth/skills-hub --skill practical-localizer
npx skills add soumyaRauth/skills-hub --skill production-guard
npx skills add soumyaRauth/skills-hub --skill project-compass
npx skills add soumyaRauth/skills-hub --skill project-kickoff
npx skills add soumyaRauth/skills-hub --skill project-knowledge
npx skills add soumyaRauth/skills-hub --skill proof-driven-dev
npx skills add soumyaRauth/skills-hub --skill release-engineer
npx skills add soumyaRauth/skills-hub --skill seo-growth
npx skills add soumyaRauth/skills-hub --skill skills-pipeline
npx skills add soumyaRauth/skills-hub --skill standards-compass
```

</details>

Without `-g` or `-y` the CLI asks whether to install into the current project
or globally. `-g` answers globally, into `~/<agent>/skills/`, so the skills are
there in every project; `-y` skips the prompts, and without `-g` installs into
the current repository. Prefer
`--skill '*'` over the CLI's `--all`: `--all` also expands the agent list to
every agent the CLI supports, not the ones you have, and writes skill
directories into all of them. For Claude Code only, keep `--copy`. Without it
the CLI stores the skills in `~/.agents/skills` and links Claude Code to them,
and Codex, Cursor, Gemini CLI and the other agents that read that folder pick
them up too.

Claude Code can also install the whole repository as a plugin, which keeps the
twenty skills together under one namespace and updates them in one step:

```
/plugin marketplace add soumyaRauth/skills-hub
/plugin install skills-hub@skills-hub
```

Install a skill one way or the other, not both — the same skill installed
twice shows up twice.

Then work as you normally would. Installed skills are matched by description,
so the agent brings them in without a slash command. You can also ask for one
directly:

```
What's the blast radius of adding an approval step to course completions?
Before you change anything, map the impact of renaming this status.
Is this payment flow safe to ship?
Analyze this app for Bengali localization.
Review the French locale — I think it reads like a translation.
What should I work on next?
What do you think I'm missing here?
Which standards actually apply to this project?
Audit this application against the standards that matter.
```

## Uninstalling

> [!IMPORTANT]
> **Uninstalling should be as easy as installing. It is your right.** One command
> removes every Skills Hub skill from every agent it went into, and nothing else.
> Your other skills stay exactly where they are. The skills are plain files and
> nothing of theirs runs in the background, so there is nothing else to stop.

```bash
npx github:soumyaRauth/skills-hub uninstall
```

`skills-hub` stands for all twenty skills. The command reads the list from this
repository and passes it to the Skills CLI's own `npx skills remove`, one name
per skill, for every agent. It never uses `--skill '*'`, which would remove
every skill on the machine, including ones that have nothing to do with this
repository. A skill that is not installed is skipped, so the same command works
whether you installed one skill or all twenty, and running it twice is harmless.
Skills added to this repository later are covered without a new command.

| Option | Does |
| --- | --- |
| `--dry-run` | Prints the exact `npx skills remove` command it would run, and removes nothing |
| `--project` | Removes skills installed into the current repository instead of globally (`-g`) |

Skills are matched by name, so a different skill you installed under one of
these exact names goes too. Check with `--dry-run` if that could be you.

Installed as a Claude Code plugin instead:

```
/plugin uninstall skills-hub@skills-hub
/plugin marketplace remove skills-hub
```

Nothing is left running, but a few files stay behind, because they are yours
and not the skills'. Here is where each one lives:

| What | Where | To remove it |
| --- | --- | --- |
| Lessons the skills learned | `~/.skills-hub/` | `rm -rf ~/.skills-hub` |
| Project state | `.project-compass/`, `.project-standards/`, `.proofbuild/`, `.agent-investigation/`, `.deployment-compatibility/`, `.architecture/` in each repository | Delete the folders, or keep them. They are plain notes and still readable without the skills |
| The standing instruction, if you added it | a line or `@` import in a `CLAUDE.md` | Delete that line |
| The status line, if you added it | `statusLine` in `~/.claude/settings.json` | Delete that entry |
| The Stop hook, if you added it | `hooks.Stop` in `~/.claude/settings.json` | Delete that entry |
| Runway, if you installed it | a `UserPromptSubmit` hook and maybe `statusLine` in `~/.claude/settings.json`, and `~/.claude/runway/` | `npx -y github:soumyaRauth/skills-hub runway uninstall-hooks`, then `rm -rf ~/.claude/runway` |

## Supported agents

These skills are plain Agent Skills markdown. They require **no MCP server, no
custom CLI, no hosted service, and no proprietary API** — only the repository
inspection an agent already has.

| Agent | Status |
| --- | --- |
| Claude Code | Primary target; installable via the Skills CLI |
| Other Agent Skills-compatible agents | Expected to work — the skill uses no agent-specific features |

If your agent supports the Agent Skills format and can read files and search a
repository, it can run these skills.

Everything Claude Code-specific is kept outside the skills:

- a short standing instruction for `CLAUDE.md`, which is recommended,
  because the activation suite measures a clear difference with it
- a Stop hook that makes every skill named in the ⚡ line actually load, or be
  dropped in one line, before the turn ends
- a status line segment that shows the active skills in color
- Runway, a standard-library Python tool that estimates each prompt before it
  runs, pauses it when it may not finish before the 5-hour limit, reports how
  much context and quota is left, and scores its estimates against your own
  transcripts
- a plugin manifest and a marketplace manifest, so `/plugin install` or
  `claude --plugin-dir` can load all twenty at once and `claude plugin eval`
  can test them

See [integrations/claude-code](integrations/claude-code/README.md).

## Documentation

- **[SKILLS.md](SKILLS.md)**: a walkthrough of every skill, with example output
- **Each skill's README**, linked from [the skills table](#-the-skills), with its `SKILL.md` beside it
- **[How they work together](ECOSYSTEM.md)**: activation, composition, visibility, overrides, and what was not added
- **[Activation suite](evals/activation/README.md)**: which skill a request should load, and which it must not
- **[Benchmarks](benchmarks/README.md)**: the same task with and without Skills Hub, scored on the outcome
- **[Claude Code integration](integrations/claude-code/README.md)**: optional standing instruction, status line, and Runway
- **[Testing](tests/README.md)**: fixtures and expected reasoning behavior
- **[Contributing](CONTRIBUTING.md)**: how to improve them safely, and the [repository structure](CONTRIBUTING.md#repository-structure)
- **[Roadmap](ROADMAP.md)** and **[Changelog](CHANGELOG.md)**

## Contributing

Improvements to the methodologies, framework guidance, examples, and fixtures
are all welcome. Two hard rules:

- **Do not make the skills more speculative.** A finding without evidence is
  worse than no finding — it costs the reader time and teaches them to distrust
  the report.
- **No invented numbers.** No fabricated file counts, no quality percentages, no
  claiming a check ran when it did not.

See [CONTRIBUTING.md](CONTRIBUTING.md). Run `./scripts/validate.sh` before
opening a pull request.

## Limitations

These skills are instruction-driven, not static analyzers. None claims
completeness, and none can prove it.

- Results vary with the agent, the repository, and how the request is phrased
- Dynamic dispatch, reflection, runtime configuration, and generated clients are
  where they are weakest
- They only see this repository — cross-repo consumers and external systems
  surface as open questions at best
- Large monorepos need scoping
- Impact Map does not run anything; Production Guard runs only what the local
  environment allows, and labels the rest unverified
- Practical Localizer is not a replacement for a native reviewer. It produces
  context-aware, evidence-driven localization designed to be more natural than
  literal translation — not guaranteed native-quality output, and it says where
  it is unsure
- Standards Compass reads a repository: production configuration, organizational
  process, contracts and legal applicability are outside it, and it says so
  rather than guessing. Its bundled registry ages, and every entry carries the
  date and method of its last verification
- Deployment Compatibility Engineer reads a repository and whatever the target
  lets it read. Behavior under real traffic, real data volume and real
  concurrency is reproducible from neither; a requirement the repository does
  not establish stays unknown rather than being estimated; and an external
  service is reachable or not *from where the check ran*, which is a claim about
  that place and not about the server. `READY` is deliberately hard to reach,
  and `NOT ASSESSED` is a real answer rather than a failure
- Architecture Engineer reasons from the repository and from what you tell it.
  Business strategy, budget, team skill and roadmap are things you supply — it
  asks rather than inventing them, and scale requirements cannot be derived from
  source code at all. Its fitness checks verify structure, never behavior: that
  a module no longer imports the ORM says nothing about whether the feature
  still works
- An absent finding is not proof of absence
- Automatic activation is the agent's judgment, steered by descriptions. It is
  not a guarantee. The activation suite measures it on a fixed set of requests
  and one model at a time, and a skill that should have loaded and did not is
  still possible. Name it and it loads

Production Guard improves the evidence available before shipping. It does not
guarantee production safety, and a human owns the release decision.

## License

[MIT](LICENSE) · Created and maintained by [Soumya Rauth](https://soumya-rauth.cyou)

<div align="center">
<br>
<sub>Built for agents that should prove things, not narrate them. <a href="#readme">Back to top ↑</a></sub>
</div>
