# multi-model cheat codes

[![check](https://github.com/51bodila/multi-model-cheat-codes/actions/workflows/check.yml/badge.svg)](https://github.com/51bodila/multi-model-cheat-codes/actions/workflows/check.yml)
[![checked live](https://img.shields.io/badge/checked_live-Claude_Code_%7C_Codex_%7C_Antigravity-2ea44f)](#checked-live)
[![license](https://img.shields.io/badge/license-MIT-blue)](LICENSE)

![Claude, Gemini and Codex, four models each, all in one repo](assets/cover.png)

**Stop running one model on every task.** These are the official ways Anthropic, OpenAI and Google pair a strong
"brain" model with cheaper "worker" models in their own coding agents. Paste one line, and your agent sets itself up
using only what the companies' docs say.

## Paste this into Claude Code, Codex or Antigravity

```
Read SETUP.md in github.com/51bodila/multi-model-cheat-codes and set up the official multi-model setup for the app you are running in. Show me the plan first.
```

Your agent works out which app it is in, shows you exactly what it will change, asks once, and tells you how to undo
it.

- **Claude Code** asks before it writes to the `.claude` folder: allow it.
- **Codex** asks twice: once to open the link, once to write into `.codex`. Approve both. If it still can't read the
  link, clone this repo or paste SETUP.md into the chat.
- **Antigravity** can't change its own settings, so it gives you the 3 clicks.

It doesn't work in the plain claude.ai, ChatGPT or Gemini chat apps. They can read this repo and explain it, but they
can't change their own model setup.

## What you get

| App | Brain | Workers | You need |
| --- | --- | --- | --- |
| Claude Code | Opus 5.5 or Fable 5.2 as the advisor (or Opus in plan mode) | Sonnet 5.5 does the work | Claude Pro or higher, Claude Code 2.1.330+ |
| Codex | your main model: GPT-6.2 Sol or GPT-6.3 Astra | pr_explorer on GPT-6 Luna, reviewer on GPT-6.2 Sol | a ChatGPT plan that includes Codex |
| Antigravity | Gemini Neon plans | Gemini Helium executes | Google AI Pro or Ultra |

## What's inside

| Folder | What's in it |
| --- | --- |
| [claude-code](claude-code/) | 3 ready settings files (Opus or Fable advises Sonnet, or opusplan), and Anthropic's own Haiku + Sonnet + Opus review team |
| [codex](codex/) | OpenAI's 2 example agent teams as ready files: pr-review and ui-debugging |
| [antigravity](antigravity/) | Orchestrator, /swarm, subagents, /boost and /teamwork, plus Google's own "which one when" table |
| [gemini-api](gemini-api/) | Google's "Carbon plans, Helium codes" example in Python, JavaScript and curl |
| [prompts](prompts/) | Copy-paste prompts from all three companies' docs |
| [rules](rules/) | An optional 6-line rules file, each line from the companies' own files |
| [numbers](numbers/) | What the companies measured, and API prices |
| [limits](limits/) | When it doesn't help, and what each plan gives you |
| [mixing-companies](mixing-companies/) | Claude inside Antigravity, Codex inside Claude Code, and one study |
| [SETUP.md](SETUP.md) | The exact steps your agent follows |
| [SOURCES.md](SOURCES.md) | Every quote, with its link |

## What the companies say

- **Anthropic:** "pairing a faster main model with a stronger advisor typically costs less than running the stronger
  model throughout." ([advisor docs](https://code.claude.com/docs/en/advisor))
- **OpenAI:** on ChatGPT Plus, OpenAI estimates 350-3,000 GPT-6 Luna messages per 5 hours, against 18-150 for
  GPT-6.3 Astra. "These estimates are not fixed message limits." ([Codex pricing](https://learn.chatgpt.com/docs/pricing))
- **Google:** "On Terminal-Bench 4.1, Orchestrator reached near-Carbon task success rates while, on average,
  consuming 24% less quota and completing 19% faster." (measured with Gemini 4 Carbon and Hydrogen)
  ([Antigravity blog](https://antigravity.google/blog/gemini-4-hydrogen-in-google-antigravity))

## When it doesn't help

In the companies' own words: more agents burn more tokens, and short or step-by-step tasks gain little. All the
quotes are in [limits](limits/).

## Undo

Each setup is one settings file, two agent files, or two app settings in your project. [SETUP.md](SETUP.md) lists
exactly what to remove.

## Checked live

18 and 19 December 2026, by pasting the line above:

- **Claude Code 2.1.332:** read SETUP.md from this link and showed the plan. The logs showed Sonnet working with the
  Opus advisor, and Opus planning under opusplan.
- **Codex CLI 0.178.0:** read SETUP.md and showed the plan. The logs showed pr_explorer on GPT-6 Luna and reviewer on
  GPT-6.2 Sol.
- **Antigravity:** gave the clicks, and Orchestrator ran a coding task. The log doesn't show which executor ran.

Model names and plans change. If something doesn't match, your agent stops and tells you.

---

Quotes and code samples belong to Anthropic, OpenAI and Google, and each file links its source. Not affiliated with
them. Claude, Codex and Gemini are their trademarks. Everything else: [MIT license](LICENSE).
