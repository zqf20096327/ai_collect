# Critics

An open-source AI skill for reviewing websites, applications and internal tools.

The idea is to test the same application from different users' perspectives, alongside specialists and a separate bug inspector. Each reviewer follows real workflows in a browser and reports problems, how to reproduce them and what to change. After fixes, the same reviewers can check the affected flows again.

## Install

In Claude Code:

```
/plugin marketplace add IvanGoranov02/critics
/plugin install critics@critics
```

You can also copy `skills/critics` into `~/.claude/skills/`, or upload that folder as a ZIP in Claude's [Customize → Skills](https://support.claude.com/en/articles/12512180-use-skills-in-claude).

For Codex, copy `skills/critics` into the project at the same path and append the [adapter instructions](adapters/AGENTS.md) to the root `AGENTS.md`. For another browser-capable assistant, use the [complete prompt](adapters/prompt.md).

Browser-based testing requires a browser the agent can control, such as Playwright. Use a local or test instance, not production.

## Use

> Run a quick Critics review of http://localhost:3000. Test the booking flow and report findings without changing anything.

| | Who goes | Rounds |
|---|---|---|
| quick | 2 critics, 1 expert, 1 inspector | 1, report only |
| normal | 3 or 4 critics, 1–2 experts, 1 inspector | up to 3, with fixes |
| full | 5 to 8 critics, 2–3 experts, 1 inspector | up to 3, with fixes |

## How it works

1. **Profiles the product and its people.** Recon of documents, screens and code (roles, permissions, data) produces a short Product & People Brief: what kind of product this is, who pays, who uses it daily, who approves, what a mistake costs — each claim tagged with its source. [How](skills/critics/references/profiling.md).
2. **Learns who those people are.** It searches for complaints about similar products, how people buy or work and published statistics, and marks what is measured and what is assumed.
3. **Casts opposites.** [Twelve seed characters](skills/critics/references/cast.md) and a casting matrix, changed to fit your actors. You can name your own.
4. **Adds experts.** Design, anti-boredom, layout, accessibility, motion, content, domain, data and trust — picked from the brief, judging the craft against a standard, escalating fact, safety, law and accessibility concerns for verification. [The roster](skills/critics/references/experts.md).
5. **Gives each critic a way of thinking.** [Six dials and four forces](skills/critics/references/minds.md): how they read, what they risk, what keeps them with the old way.
6. **Lets them leave.** Every irritation costs patience. A broken promise costs more. At zero they are gone — or, where leaving is impossible, they escalate or work around.
7. **Decides democratically.** Taste and trade-offs are settled by weighted vote of the user critics, with dissent recorded in a decision log. Facts are not voted on.
8. **Fixes and brings them back.** The same critics check their old list first, so you see whether it got better.
9. **Writes one page you can share.** Look at the [example data](examples/yoga/result.json), or download [the report](examples/yoga/report.html) and open it.

<details>
<summary>Example report</summary>

![Example report from a booking page review](docs/report.png)

</details>

## Does it work?

We put 14 faults in a small page and sent three critics and three plain reviewers. **The critics did not find more faults.** Nearly everybody found all of them. The critics added what the others did not say: where each customer gives up and what would bring them back. So the skill now uses one plain inspector for faults and critics for the decision. [Numbers and weak points of the test](evals/README.md).

An [internal-system eval](evals/internal/key.md) — employee leave and approvals, 14 planted permission, arithmetic and workflow faults — now tests whether profiling and experts aim the panel at the right people. Pilot result, 28 December 2026: all four arms — plain reviewer included — found all 14. The fixture is too easy to separate them; profiling changed the diagnosis (right actors, escalate verdicts), not the detection. [Numbers and limits](evals/internal/results.md).

## What it is not

- **Not user research.** The critics are played by a model. They find faults and irritations. They do not prove that anybody will pay or stay.
- **Not free.** One critic used about 110,000 tokens on a single small page, and up to 240,000 a round on a large product.
- **Not for a live shop or production system.** Use a local or test copy, because critics press buttons.
- **Not an accessibility audit.**

MIT licence. Made by [iGoranov](https://igoranov.com). [На български](README.bg.md)

**Before use** read [preflight](skills/critics/METHOD.md#preflight-and-hard-stop). Every run has token, action and screenshot caps. A host that can meter enforces them. Elsewhere each reviewer counts its own share and the report says that the limits were counted, not enforced. Installing an adapter does not wire up an enforcing gate. For a shared, signed-in test environment use [mode 2](skills/critics/references/safety.md).

[Release checks](docs/release-checks.md) cover the adapters and offline report.
The [multi-screen benchmark](evals/README.md#second-test--spoke-rental)
awaits independent scoring. Keep [project findings](skills/critics/references/ledger.md)
and [feedback calibration](skills/critics/references/calibration.md) private.
