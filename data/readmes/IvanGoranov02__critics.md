# Critics

**Your product works. Would anybody stay — or work in it all day?**

Critics is a software development method. It first profiles your product and
its people from the code, screens and documents — customers, employees,
approvers, auditors — then sends invented users with opposite needs, plus
craft experts, into your site, app or internal system. The users work in a
real browser, with limited patience. When it runs out, they leave or
escalate, and tell you where, why and what they do instead.

![Report on a test page: three critics, three times no, with the moment each of them left](docs/report.png)

Karen wants the latest fashion. Gustav wants every sum to agree to the cent.
Mila has two minutes and one free hand. Boris approves twenty requests before
coffee; Nadia opens the system twice a year and remembers nothing. They cannot
all be pleased by the same compromise, which is the point.

## Install

For Codex/GPT, copy `skills/critics` into the project at the same path and append [these instructions](adapters/AGENTS.md) to the root AGENTS.md. For any browser assistant, paste the [complete prompt](adapters/prompt.md) followed by your task.

In Claude Code:

```
/plugin marketplace add IvanGoranov02/critics
/plugin install critics@critics
```

Or copy the folder `skills/critics` to `~/.claude/skills/`. You need a browser that the agent can control, such as Playwright.

## Use

Say what you want in plain words:

> Send the critics to http://localhost:3000. It is a booking site for hair salons.

> Quick check of this landing page. Would anybody write to us?

> Full panel on our leave system. Would staff survive it, or go back to paper?

> Full panel before launch. Only judge, change nothing.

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

## Does it work?

We put 14 faults in a small page and sent three critics and three plain reviewers. **The critics did not find more faults.** Nearly everybody found all of them. The critics added what the others did not say: where each customer gives up and what would bring them back. So the skill now uses one plain inspector for faults and critics for the decision. [Numbers and weak points of the test](evals/README.md).

An [internal-system eval](evals/internal/key.md) — employee leave and approvals, 14 planted permission, arithmetic and workflow faults — now tests whether profiling and experts aim the panel at the right people. Pilot result, 28 December 2026: all four arms — plain reviewer included — found all 14. The fixture is too easy to separate them; profiling changed the diagnosis (right actors, escalate verdicts), not the detection. [Numbers and limits](evals/internal/results.md).

## What it is not

- **Not user research.** The critics are played by a model. They find faults and irritations. They do not prove that anybody will pay or stay.
- **Not free.** One critic used about 110,000 tokens on a single small page, and up to 240,000 a round on a large product.
- **Not for a live shop or production system.** Use a local or test copy, because critics press buttons.
- **Not an accessibility audit.**

MIT licence. Made by [iGoranov](https://igoranov.com). [На български](README.bg.md)

**Before use** read [preflight](skills/critics/METHOD.md#preflight-and-hard-stop). A browser alone supports planning. A review requires host-enforced token, action and screenshot caps. Installing an adapter does not wire up that gate.

[Release checks](docs/release-checks.md) cover the adapters and offline report.
The [multi-screen benchmark](evals/README.md#second-test--spoke-rental)
awaits independent scoring. Keep [project findings](skills/critics/references/ledger.md)
and [feedback calibration](skills/critics/references/calibration.md) private.
