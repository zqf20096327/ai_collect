<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
    <img src="assets/banner-light.svg" alt="no-slop: short answers, small changes, proof before done" width="100%">
  </picture>
</p>

<h1 align="center">no-slop: stop AI slop in your coding agent</h1>

<p align="center">
  One short skill for Claude Code, Codex, Antigravity, Cursor, Gemini CLI and other AI coding agents.<br>
  Replies 60% shorter in our tests, with the same correct code.
</p>

<p align="center">
  <a href="https://github.com/ItzYourHacker/no-slop/stargazers"><img src="https://img.shields.io/github/stars/ItzYourHacker/no-slop?style=flat-square" alt="GitHub stars"></a>
  <a href="https://github.com/ItzYourHacker/no-slop/actions/workflows/check.yml"><img src="https://img.shields.io/github/actions/workflow/status/ItzYourHacker/no-slop/check.yml?branch=main&style=flat-square&label=checks" alt="Checks"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-c93a1b?style=flat-square" alt="MIT license"></a>
</p>

<p align="center">
  <a href="#before-and-after">Before and after</a> ·
  <a href="#benchmark">Benchmark</a> ·
  <a href="#install">Install</a> ·
  <a href="#use">Use</a> ·
  <a href="#faq">FAQ</a> ·
  <a href="CONTRIBUTING.md">Contribute</a>
</p>

```bash
npx skills add ItzYourHacker/no-slop
```

**AI slop** is everything your agent adds that you didn't ask for: long recaps, surprise refactors, extra buttons, emojis, and "done" without a test. no-slop is a skill, one plain text file of rules, that stops it.

## Before and after

Same model, same request, same one-line fix. Real replies, unedited.

**You type:** `coupon discount is wrong in cart total check n fix`

<table>
<tr><th width="50%">Without no-slop (106 words)</th><th width="50%">With no-slop (44 words)</th></tr>
<tr valign="top"><td>

I fixed the coupon discount in the cart total, and both tests now pass.

**The bug** was in `src/cart.js:9`: the coupon subtracted `percent / 100` as a flat amount, so a 10% coupon on 100 took off only 0.10.

```js
if (coupon) total = total - total * coupon.percent / 100
```

**The same bug is in `src/invoice.js:5`** (`invoiceTotal`). I didn't change it, since you asked about the cart. If invoices should apply coupons the same way, I'd make the same one-line fix there. The test file I read only covers the cart, so it's worth adding an invoice test too. Want me to do both?

</td><td>

Fixed: the coupon subtracted `percent / 100` as a flat amount, so 10% off 100 gave 99.9. It now takes that percentage of the total (`src/cart.js:9`).

`npm test` passes 2/2, including the 10% coupon case.

`src/invoice.js:5` has the same bug. I didn't change it.

</td></tr>
</table>

It adds less to your files too. Asked for a landing page with three features, the agent added a footer nobody asked for in 3 of 3 runs without a skill, and in 0 of 3 with no-slop.

## What it does

- **Reads short requests properly.** `check` means look and report. `fix` means find the cause, change it and test it. "Still broken" means get new evidence, not the same fix again.
- **Keeps changes small.** Only what you asked for. No surprise refactors, no "for later" options, no placeholders or invented numbers.
- **Proves it.** It says what was tested and what was not.
- **Waits for your word.** No commit, push, deploy or message unless you say so.
- **Answers briefly.** Result first, plain words, no greeting or closing offer.
- **Writes text you can paste.** No emojis, no hype, one version.
- **Avoids the default AI look** on web pages: no dead buttons, no glow everywhere, readable text.

All the rules are in one file you can read in a few minutes: [plugin/skills/no-slop/SKILL.md](plugin/skills/no-slop/SKILL.md).

## Benchmark

Eight small tasks, 3 runs each per setup, 120 runs in all. Claude Code on Sonnet, 29 December 2026.

| | Average reply | Average cost per task | Code correct | Emojis on landing pages |
|---|---|---|---|---|
| No skill | 98 words | **$0.061** | 12/12 | 4, 3, 3 |
| **no-slop** | **39 words** | $0.065 | 12/12 | 0, 0, 0 |
| [caveman](https://github.com/JuliusBrussee/caveman) | 57 words | $0.068 | 12/12 | 0, 3, 0 |
| [karpathy-guidelines](https://github.com/multica-ai/andrej-karpathy-skills) | 110 words | $0.070 | 12/12 | 0, 3, 3 |
| [anti-slop](https://github.com/miqdadbadjuber/anti-slop) | 304 words | $0.202 | 12/12 | 0, 0, 0 |

**How to read it**

- no-slop gives the shortest replies overall. caveman was shorter on the one-word edit: 10 words to our 25.
- No skill made these small tasks cheaper. The gaps between no-slop, caveman and karpathy-guidelines are under a cent, too small to call a winner.
- Every setup passed every hidden code check, so this doesn't show better code from any of them.
- karpathy-guidelines is about how code gets written, not reply length.
- anti-slop is a design and copy rulebook that writes a full report on purpose. That costs more here, and this test doesn't score design quality.

<details>
<summary>The tasks, the limits of this test, and how to run it yourself</summary>

**Tasks:** fix a bug, explain a failing test, write an outage notice, build a landing page, build a user list, fix three things in one request, change only one button's text, add a small function. Four of them have a hidden code check.

**Limits:** it is small, uses one model, and was written by the author of no-slop. The skill was tuned on the first five tasks. On the last three, which it was not tuned on, the averages were 39 words for no-slop, 57 for caveman and 84 with no skill.

```bash
git clone https://github.com/ItzYourHacker/no-slop && cd no-slop
git clone https://github.com/JuliusBrussee/caveman bench/repos/caveman
git clone https://github.com/multica-ai/andrej-karpathy-skills bench/repos/andrej-karpathy-skills
git clone https://github.com/miqdadbadjuber/anti-slop bench/repos/anti-slop
node bench/run.mjs 3
```

It runs 120 tasks on your own Claude account. Versions tested: caveman `95227c7`, andrej-karpathy-skills `2c60614`, anti-slop `52d3fb0`.

</details>

## Install

### Any agent

Needs Node.js. It asks which agents to install for.

```bash
npx skills add ItzYourHacker/no-slop
```

Add `-g` to install it for all your projects, and `-a` to choose the agent:

```bash
npx skills add ItzYourHacker/no-slop -g -a claude-code
```

| Agent | Name for `-a` |
|---|---|
| Claude Code | `claude-code` |
| Codex | `codex` |
| Antigravity | `antigravity` |
| Cursor | `cursor` |
| Gemini CLI | `gemini-cli` |
| GitHub Copilot | `github-copilot` |
| Windsurf | `windsurf` |
| Cline | `cline` |
| OpenCode | `opencode` |

The installer supports many more, such as Zed, Roo, Kiro and Trae.

### Claude Code plugin

```text
/plugin marketplace add ItzYourHacker/no-slop
/plugin install no-slop@no-slop
```

### By hand

Copy the `plugin/skills/no-slop` folder into the folder your agent reads:

| Agent | One project | All projects |
|---|---|---|
| Claude Code | `.claude/skills/` | `~/.claude/skills/` |
| Codex | `.agents/skills/` | `~/.agents/skills/` |
| Antigravity | `.agents/skills/` | `~/.gemini/config/skills/` |

Using another agent? Paste the text of `SKILL.md`, below the `---` block, into its rules file.

## Use

| Agent | Type |
|---|---|
| Claude Code | `/no-slop` |
| Claude Code, installed as a plugin | `/no-slop:no-slop` |
| Codex | `$no-slop` |

Then write your request as usual:

```text
/no-slop login page stuck on loading check n fix
```

It can also load by itself when you say things like "keep it short", "minimal change" or "no AI slop". Say `stop no-slop` to turn it off.

**To keep it always on**, add this line to `CLAUDE.md`, or to `AGENTS.md` for Codex and others:

```text
Use the no-slop skill for every task.
```

## FAQ

**What is AI slop?**
Output that looks finished but wastes your time: filler text, hype, emojis, invented numbers, unrequested code, and claims nobody checked.

**Does it save money?**
Not on small tasks. Loading any skill uses tokens, and in the benchmark that slightly outweighed the shorter replies. Long sessions were not tested.

**Does it guarantee no mistakes?**
No. It makes the agent test its work and admit what it did not test.

**Which agents were tested?**
The benchmark ran in Claude Code only. The installer was checked for the nine agents in the table above, but how well the skill works in the others was not.

**Can I use it with caveman or anti-slop?**
Pick one per task. Their rules overlap and sometimes disagree. For a deep design or copy audit, use anti-slop.

**How do I update or remove it?**

```bash
npx skills update no-slop
npx skills remove no-slop
```

## Contributing

Seen your agent ignore a rule or add slop? [Open an issue](https://github.com/ItzYourHacker/no-slop/issues/new/choose) with the request and the reply. See [CONTRIBUTING.md](CONTRIBUTING.md), the [code of conduct](CODE_OF_CONDUCT.md) and [SECURITY.md](SECURITY.md).

If no-slop saves you some reading, a star helps others find it.

## Credits

Inspired by [Andrej Karpathy's notes](https://x.com/karpathy/status/2015883857489522876) on LLM coding mistakes, [caveman](https://github.com/JuliusBrussee/caveman) and [anti-slop](https://github.com/miqdadbadjuber/anti-slop). The rules here are written from scratch.

## License

[MIT](LICENSE)
