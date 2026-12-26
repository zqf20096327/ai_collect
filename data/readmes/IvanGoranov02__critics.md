# Critics

**Your product works. Would anybody stay?**

Critics is a software development method. It sends invented customers into your site, app or demo. They use it in a real browser, with limited patience. When it runs out, they leave, and tell you where, why and where they went instead.

![Report on a test page: three critics, three times no, with the moment each of them left](docs/report.png)

Karen wants the latest fashion. Gustav wants every sum to agree to the cent. Mila has two minutes and one free hand. They cannot all be pleased by the same compromise, which is the point.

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

> Full panel before launch. Only judge, change nothing.

| | Who goes | Rounds |
|---|---|---|
| quick | 2 critics, 1 inspector | 1, report only |
| normal | 3 or 4 critics, 1 inspector | up to 3, with fixes |
| full | 5 to 8 critics, 1 inspector | up to 3, with fixes |

## How it works

1. **Learns who your customers are.** It searches for complaints about similar products, how people buy and published statistics, and marks what is measured and what is assumed.
2. **Casts opposites.** [Twelve characters](skills/critics/references/cast.md), changed to fit your product. You can name your own.
3. **Gives each one a way of thinking.** [Six dials and four forces](skills/critics/references/minds.md): how they read, what they risk, what keeps them with the old way.
4. **Lets them leave.** Every irritation costs patience. A broken promise costs more. At zero they are gone.
5. **Fixes and brings them back.** The same critics check their old list first, so you see whether it got better.
6. **Writes one page you can share.** Look at the [example data](examples/yoga/result.json), or download [the report](examples/yoga/report.html) and open it.

## Does it work?

We put 14 faults in a small page and sent three critics and three plain reviewers. **The critics did not find more faults.** Nearly everybody found all of them. The critics added what the others did not say: where each customer gives up and what would bring them back. So the skill now uses one plain inspector for faults and critics for the decision. [Numbers and weak points of the test](evals/README.md).

## What it is not

- **Not customer research.** The critics are played by a model. They find faults and irritations. They do not prove that anybody will pay.
- **Not free.** One critic used about 110,000 tokens on a single small page, and up to 240,000 a round on a large product.
- **Not for a live shop.** Use a local or test copy, because critics press buttons.
- **Not an accessibility audit.**

MIT licence. Made by [iGoranov](https://igoranov.com). [На български](README.bg.md)

**Before use** read [preflight](skills/critics/METHOD.md#preflight-and-hard-stop). A browser alone supports planning. A review requires host-enforced token, action and screenshot caps. Installing an adapter does not wire up that gate.

[Release checks](docs/release-checks.md) cover the adapters and offline report.
The [new multi-screen benchmark](evals/README.md#second-test--spoke-rental)
awaits independent scoring. Keep [project findings](skills/critics/references/ledger.md)
and [feedback calibration](skills/critics/references/calibration.md) private.
