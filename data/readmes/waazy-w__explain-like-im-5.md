<img src="assets/icon.svg" width="72" height="72" alt="Explain Like I'm 5 icon">

# Explain Like I'm 5

A Claude skill that turns jargon into plain technical English — without dropping the facts.

[![CI](https://github.com/waazy-w/explain-like-im-5/actions/workflows/ci.yml/badge.svg)](https://github.com/waazy-w/explain-like-im-5/actions/workflows/ci.yml)

**Before**

> Our robust, scalable orchestration layer leverages event-driven paradigms to facilitate near-real-time data ingestion across heterogeneous sources. The pipeline guarantees at-least-once delivery and retries five times with exponential backoff capped at 30 seconds.

**After**

> Our orchestration layer — the part that coordinates the data pipeline — can handle more work as load grows. It reacts to events as they arrive instead of checking on a fixed schedule, so it loads data from many different kinds of sources with little delay. The pipeline guarantees **at-least-once delivery**: a message may arrive more than once, but it will not be lost. When delivery fails, it retries up to five times. The wait doubles after each failure (`exponential backoff`) and never goes over 30 seconds.

## What it does

- **Explains** a term in one plain sentence, then says why it matters and gives a concrete example.
- **Rewrites** jargon-heavy text while keeping every number, condition, deadline, and warning.
- **Explains errors and code** without changing the error text, paths, or commands.
- **Keeps the right terms** — like `idempotent`, `at-least-once delivery`, or `CORS` — and defines them once instead of dumbing them down.

Plain here means standard technical English for a smart newcomer: short sentences, common words, no baby talk, no filler, and no invented claims.

## Install

With the [skills CLI](https://github.com/vercel-labs/skills):

```bash
npx skills add waazy-w/explain-like-im-5 -g
```

Or clone it into your personal skills folder:

```bash
git clone https://github.com/waazy-w/explain-like-im-5 ~/.claude/skills/explain-like-im-5
```

Start a new Claude session. The skill loads automatically when a request fits, or invoke it by name with `/explain-like-im-5`.

To package it as a `.skill` file (for example, to upload to Claude.ai):

```bash
python scripts/package_skill.py . dist
```

## Try it

- "ELI5 what a race condition is."
- "Rewrite this PR description for someone who just joined the team: …"
- "What does `429 Too Many Requests` mean, and how do I fix it?"
- "Explain this error: `Module not found: Can't resolve '../lib/token'`"
- "What's the difference between authentication and authorization?"

## FAQ

**How is this different from asking Claude to explain something simply?**

The skill gives Claude a repeatable order for each task. For a concept, it asks for a definition, why it matters, and an example. For an error, it asks for likely causes and what to check next.

**What happens to technical terms?**

Claude is instructed to keep terms you'll need again and define them on first use. For example, it should explain the difference between authentication and authorization instead of calling both “logging in.”

**Can I use it for pull requests or release notes?**

Yes. Paste the draft and ask for a rewrite. The instructions put the revised text first and preserve facts, numbers, conditions, and warnings.

**Does the skill add tools or send my text anywhere?**

The skill itself consists of instructions and reference files. It adds no tools or network calls. Your text is still processed by the Claude environment where you use it.

## What's inside

```text
SKILL.md                     instructions Claude follows
references/word-swaps.md     plain-word replacements and technical terms to keep
references/examples.md       worked before/after examples
evals/                       test prompts with pass/fail checks
scripts/                     validator and .skill packager
tests/                       unit tests for the scripts
```

## Check it yourself

Run `make` or `make check` to validate, test and package the skill with Python 3.
If you do not have Make, run the commands below with your Python 3 interpreter.

```bash
python scripts/validate_skill.py .
python -m unittest discover -s tests -v
python scripts/package_skill.py . dist
```

## License

MIT

For maintainers cutting a release, see [RELEASING.md](RELEASING.md).
