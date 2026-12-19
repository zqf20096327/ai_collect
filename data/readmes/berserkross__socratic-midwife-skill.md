# socratic-midwife

[English](README.md) | [简体中文](README.zh-CN.md)

A dual-mode Socratic questioning skill (the "midwife" method) for Claude Code, Codex and DSH. **It never runs unless you explicitly invoke it.**

- **Dialogue mode (default):** restates your position, then asks exactly one question and waits.
- **Structured mode:** one-shot output of the five-part contract — restatement → three strongest challenges → one unseen perspective → questions you didn't think of → a sharper question.
- **Anti-sycophancy:** no praise, no agreement without a reason, no answering on your behalf.

## Repository layout

```
socratic-midwife/
  SKILL.md              # the skill itself (single source of truth)
  agents/openai.yaml    # Codex UI metadata + allow_implicit_invocation: false
  references/
    frameworks.md       # what was borrowed from which public skill (MIT)
    examples.md         # worked examples for both modes
  tests/cases.md        # acceptance / regression cases
```

## Quick start

Copy the `socratic-midwife/` folder into your harness skill root:

| Harness | Global skill root |
|---|---|
| Claude Code | `~/.claude/skills/` |
| Codex | `~/.agents/skills/` or `~/.codex/skills/` |
| DSH | `~/.agents/skills/` or `<DSH_HOME>/skills/` |
| DeepTutor | system workspace `skills/` (description-triggered, no slash command) |

See [INSTALL.md](INSTALL.md) for per-harness steps, verification and rollback.

### Invocation

- Claude Code: `/socratic-midwife <topic>`
- Codex: `$socratic-midwife <topic>`
- DSH: `/socratic-midwife <topic>`
- Structured mode: append `结构化` / `五段` / `structured`.

`disable-model-invocation: true` (CC/DSH) and `allow_implicit_invocation: false` (Codex) mean the model will **not** pick this skill up on its own.

## Protocol (short)

1. Restate the position and its core assumptions (steelman, not a straw man).
2. Ask one question that could actually change the conclusion.
3. Update on the answer; point out new ambiguity or contradiction.
4. Summarize every three rounds in two sentences.
5. On an explicit stop, compress the whole exchange into one sharper question.

Full rules: [SKILL.md](socratic-midwife/SKILL.md).

## Limitations

- Not for factual lookups, emergencies, emotional crises, or when you explicitly ask for an answer.
- The dialogue cap is 7 proactive rounds; say "continue" to go further.
- Harnesses differ in formatting; the five sections are a content contract, not a layout.

## Versioning

SemVer, see [CHANGELOG.md](CHANGELOG.md). Current: 0.1.1.

## License

MIT, see [LICENSE](LICENSE).
