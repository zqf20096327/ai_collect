# Founder Decisions

<p>
  <a href="https://github.com/smukh/founder-decisions/tree/main/skills"><img alt="Skills: 17" src="https://img.shields.io/badge/skills-17-1f6feb"></a>
  <a href="https://agentskills.io/specification"><img alt="Format: Agent Skills" src="https://img.shields.io/badge/format-Agent%20Skills-6f42c1"></a>
  <a href="https://github.com/smukh/founder-decisions/tags"><img alt="Latest version" src="https://img.shields.io/github/v/tag/smukh/founder-decisions?label=version"></a>
  <a href="https://github.com/smukh/founder-decisions/blob/main/LICENSE"><img alt="License: MIT" src="https://img.shields.io/github/license/smukh/founder-decisions?label=license"></a>
  <a href="https://github.com/smukh/founder-decisions/archive/refs/heads/main.zip"><img alt="Download the offline prompt builder and skills" src="https://img.shields.io/badge/offline-prompt%20builder-16764b"></a>
  <a href="https://github.com/smukh/founder-decisions"><img alt="GitHub stars" src="https://img.shields.io/github/stars/smukh/founder-decisions?style=flat&amp;logo=github"></a>
</p>

<p>
  <a href="https://webafterai.substack.com/"><img alt="Subscribe to Web After AI" src="https://img.shields.io/badge/Subscribe-Web%20After%20AI-f65a23?logo=substack&amp;logoColor=white"></a>
</p>

**24 Essays. 14 Thinkers. 17 Decision Skills.**

Should you spend more on acquisition, change your pricing, or fix retention first? Founder Decisions gives your AI assistant a way to work through that question with the numbers and customer evidence you have.

Each skill covers one decision. It asks for the evidence that matters, identifies what could change the answer, and gives you a next step. Use the skills individually in an agent or copy a prompt into a local or hosted model.

[Browse the skills](#choose-a-skill) · [Try 17 examples](EXAMPLES.md) · [Explore the essays](docs/READINGS.md) · [Download the pack](https://github.com/smukh/founder-decisions/archive/refs/heads/main.zip)

## Quick start

From your project directory, install the pack with the [Skills CLI](https://github.com/vercel-labs/skills).

```sh
npx skills add smukh/founder-decisions
```

To preview the available skills or install just one, use the corresponding command below.

```sh
npx skills add smukh/founder-decisions --list
npx skills add smukh/founder-decisions --skill channel-decay
```

**Without installation**, open any skill in the table below and paste its instructions into a chat with your question. You can also [download the ZIP](https://github.com/smukh/founder-decisions/archive/refs/heads/main.zip), extract it, and open [site/index.html](site/index.html) in your browser to build a prompt offline.

## Try a decision

Ask your agent to use [channel-decay](skills/channel-decay/SKILL.md) with this example.

> We spent $600 on each of two campaigns. Each had 10,000 impressions. The old campaign got 500 clicks and 30 paying customers, of whom 12 stayed through day 30. The new campaign got 250 clicks and 25 paying customers, of whom 20 stayed. Should we double spend?

| Metric | Old campaign | New campaign |
|---|---:|---:|
| Click-through rate | 5% | 2.5% |
| Cost per new paying customer | $20 | $24 |
| Cost per customer still paying on day 30 | $50 | $30 |

**Hold spending steady for one more test.** Clicks fell by half, yet the same budget brought in eight more customers who stayed. Check whether those customers generate enough gross profit to cover acquisition. Then compare both ads with the same audience and budget before deciding how much more to spend.

[Work through the example step by step](docs/MODEL-WORKFLOWS.md)

## Choose a skill

| Founder question | Skill | What you get |
|---|---|---|
| Who needs this enough to switch today? | [find-a-wedge](skills/find-a-wedge/SKILL.md) | A first customer segment and a concrete commitment to request |
| Will improving technology make this viable? | [test-the-toy](skills/test-the-toy/SKILL.md) | A buyer threshold and a build, watch or stop decision |
| How do we recruit our first users? | [fd-first-users](skills/fd-first-users/SKILL.md) | An invitation, hands-on pilot and repeat-use test |
| Do customers need this product? | [diagnose-pmf](skills/diagnose-pmf/SKILL.md) | A comparison of survey results, behavior and roadmap options |
| What is blocking growth? | [fd-four-fits](skills/fd-four-fits/SKILL.md) | A check of the market, product, channel and business model |
| Has our acquisition channel stopped working? | [channel-decay](skills/channel-decay/SKILL.md) | A funnel comparison and a bounded spending test |
| What changed in our growth numbers? | [fd-growth-review](skills/fd-growth-review/SKILL.md) | A reconciliation of gains and losses and one experiment |
| Who captures the value if our supplier cuts prices? | [market-power](skills/market-power/SKILL.md) | A map of market power and dependencies |
| How can newcomers earn recognition? | [status-loop](skills/status-loop/SKILL.md) | A community experiment with quality and abuse checks |
| How many paying members do we need? | [true-fan-math](skills/true-fan-math/SKILL.md) | An income target translated into paying members and service hours |
| Which contract is worth more? | [revenue-quality](skills/revenue-quality/SKILL.md) | A comparison of margin, renewal risk and cash timing |
| Can we reach break-even without another round? | [default-alive](skills/default-alive/SKILL.md) | A cash forecast and a deadline for a fallback plan |
| Where should the founder spend time? | [founder-leverage](skills/founder-leverage/SKILL.md) | A ranked set of commitments and a task to drop |
| Which feature should ship next? | [fd-product-brief](skills/fd-product-brief/SKILL.md) | A decision brief with scope, ownership and acceptance criteria |
| When should a founder step in? | [fd-founder-mode](skills/fd-founder-mode/SKILL.md) | Clear decision rights and a condition for handing control back |
| What do we do after a serious setback? | [crisis-brief](skills/crisis-brief/SKILL.md) | Immediate actions, a fallback and a draft team update |
| How can we protect uninterrupted work? | [maker-schedule](skills/maker-schedule/SKILL.md) | A revised calendar and a count of usable focus blocks |

## Working with local and hosted models

The offline builder lets you choose how much work to give the model.

- **One task** produces a focused prompt. Supply a few checked facts and ask for a single output, such as an interview question.
- **Full guide** includes the decision process and asks the model to consider a competing explanation and evidence that could reverse its recommendation.

Five built-in calculators cover survey responses, acquisition costs, growth, paying supporters and cash flow. The builder runs locally and makes no network requests. Review what you copy into an external service, especially customer information and financial figures.

For a shorter standing instruction, use the [one-page guide](guidance/founder-decisions.md). To compare outputs across models, use the [practice cases](EXAMPLES.md) and [evaluation rubric](evals/README.md).

## Other installation options

Each folder under [skills](skills/) contains one self-contained `SKILL.md`. Copy selected folders into your project’s `.agents/skills/` for Codex or `.claude/skills/` for Claude Code. Choose one installation method per agent to avoid duplicates.

<details>
<summary>Codex plugin</summary>

```sh
codex plugin marketplace add smukh/founder-decisions
codex plugin add founder-decisions@founder-decisions
```

In a fresh conversation, try `$diagnose-pmf` with a recent survey and a matching retention cohort.

</details>

<details>
<summary>Claude Code plugin</summary>

```text
/plugin marketplace add smukh/founder-decisions
/plugin install founder-decisions@founder-decisions-skills
```

</details>

<details>
<summary>Hermes Agent</summary>

After extracting the pack, add the absolute path to its skills directory under `skills.external_dirs` in your Hermes configuration. Keep existing entries.

```yaml
skills:
  external_dirs:
    - /absolute/path/to/founder-decisions/skills
```

Check the available names with `hermes skills list`.

</details>

## Sources

The [reading guide](docs/READINGS.md) connects each of the [24 original selections](https://24-founder-essays.vercel.app/) to the skills that use it. The authors are Marc Andreessen, Paul Graham, Andrew Chen, Ben Horowitz, Kevin Kelly, Sam Altman, Ben Thompson, Eugene Wei, Naval Ravikant, Brian Balfour, Joel Spolsky, Bill Gurley, Chris Dixon and Rahul Vohra.

The packaging follows [Neeeophytee’s Finding-Unknowns Skills](https://github.com/Neeeophytee/finding-unknowns-skills). The workflows and synthetic examples are independent adaptations. See [attribution](NOTICE.md) and the [bibliography](references.bib).

## License

Founder Decisions is available under the [MIT License](LICENSE). The original essays remain under their authors’ respective terms. See [attribution](NOTICE.md).
