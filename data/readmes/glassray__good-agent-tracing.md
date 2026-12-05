<div align="center">

# good-agent-tracing

An agent skill that adds, audits and fixes tracing for AI agents, so a person or an LLM judge can
see what the agent did and where it went wrong.

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Agent Skills](https://img.shields.io/badge/format-Agent%20Skills-6f42c1)](https://agentskills.io)
[![OpenTelemetry](https://img.shields.io/badge/OpenTelemetry-Python%20%7C%20TypeScript-425CC7?logo=opentelemetry&logoColor=white)](https://opentelemetry.io)
[![Version 0.1.0](https://img.shields.io/badge/version-0.1.0-informational)](SKILL.md)
[![Glassray](https://img.shields.io/badge/by-Glassray-black)](https://www.glassray.ai)

<img src="docs/demo.gif" alt="Claude Code runs the skill on a travel assistant: 13 of 16 tracing items are missing and 2 are partial, each with the file and line, followed by what to fix first" width="780">

</div>

---

An agent traced only by its LLM SDK's auto-instrumentation records each model call as a separate
trace, with no tool output, no question or answer on the root, and no record of which version
ran. Give this skill to your coding agent and it does three things.

1. It audits your tracing. It checks the code against 16 items, such as "every tool call's
   output is recorded" and "secrets are removed before export", and reports each as ok, partial or
   missing, with the file and line.
2. It fixes what the audit finds, one item at a time, without changing what the agent does.
3. It adds tracing to an agent that has none.

It uses OpenTelemetry, so the traces work in any backend that accepts OTLP.

## Before and after

[`examples/before.py`](examples/before.py) is a travel assistant that answers visa questions with a
web search. Its only tracing is the LLM SDK's auto-instrumentation:

```python
trace.set_tracer_provider(TracerProvider())
trace.get_tracer_provider().add_span_processor(SimpleSpanProcessor(OTLPSpanExporter()))
AnthropicInstrumentor().instrument()
```

Asked to "Audit the tracing in agent.py" (that file under another name), Claude Code with this
skill finds 13 of the 16 items missing and 2 partial ([full output](examples/audit-claude-code.md)).
The table shows four of its rows, the last one shortened.

| # | Item | Status | Evidence | What's wrong |
| --- | --- | --- | --- | --- |
| 2 | Steps under one root span | missing | `agent.py:15` auto-instrumentation only; `agent.py:32-35` loop | Each pass through the tool loop is its own root-level trace; you can't see which search fed which prompt |
| 5 | Request and answer on root | missing | `agent.py:37` returns the text, records nothing | No span holds the question or the final answer; the trace list shows bare model calls |
| 8 | Tool call input and output | missing | `agent.py:26-28`, called at `:42` | Search results are never recorded as a tool span; when an answer is wrong you can't tell a search that missed the rule from an agent that ignored it |
| 10 | Empty results and failures | missing | `agent.py:28` `.get("results", [])` | A 500, a changed payload shape and a genuine no-hit all become `[]`, with no error status anywhere |

[`examples/after.py`](examples/after.py) is the same agent after the skill fixed its tracing. The
prompt, model and tools are unchanged. One user message is one trace, with both model calls and
the search under it.

<img src="docs/before-after.png" alt="Before: two loose traces, one per model call, with no search and no conversation id. After: one trace for the visa question with both model calls and the web search nested under it" width="680">

A hand-checked audit of the fixed version has 13 items ok and 2 partial
([full report](examples/audit-after.md)).

## The checklist

#### Structure

1. One task per trace
2. Every step under one root span
3. Ids that connect traces (`session.id`, your own ids, span links)
4. Metadata to filter by
5. Request and answer on the root, detail on each step

#### What to record

6. Each model call: full prompt, response, model and tokens
7. The instructions as text
8. Every tool call's input and output
9. For RAG: every chunk in full, which were kept, and the final prompt
10. Empty results and failures recorded explicitly
11. The final answer as structured fields

#### Comparing versions

12. Which version ran: commit, uncommitted changes, prompt hashes
13. Human feedback linked to the answer

#### Safe and affordable

14. Cut repetition, not evidence
15. Tracing never breaks the agent
16. Secrets and personal data removed before export

The reasoning and an example for each item are in [references/rules.md](references/rules.md). The
long-form guide is [What to do to make your AI traces useful](https://www.glassray.ai/blog/make-ai-traces-useful).

## Install

The skill is the whole folder: `SKILL.md` loads files from `references/`, so copy all of it. The
Agent Skills format requires the folder name to match the `name` in `SKILL.md`, which is
`good-agent-tracing`.

### Claude Code

```bash
git clone https://github.com/glassray/good-agent-tracing ~/.claude/skills/good-agent-tracing
```

For one repository, clone it into `.claude/skills/good-agent-tracing` at the repository root
instead.

### Cursor

```bash
git clone https://github.com/glassray/good-agent-tracing ~/.cursor/skills/good-agent-tracing
```

### OpenAI Codex

```bash
git clone https://github.com/glassray/good-agent-tracing ~/.agents/skills/good-agent-tracing
```

### Other agents

Any agent that reads `SKILL.md` folders takes the same folder. For a tool without skill support,
add the contents of `SKILL.md` to its instructions file and keep `references/` next to it.

## Using it

Ask in plain words, for example:

- "Audit the tracing in this agent"
- "Fix the top three items from the audit"
- "Add tracing to the support agent in `src/agent`"

When the request is vague ("our traces are useless"), the skill audits first and shows the report
before changing any code. When you haven't picked a tracing backend, it sets up a console exporter
and asks before sending data anywhere.

## What's in the repository

| Path | What it holds |
| --- | --- |
| [SKILL.md](SKILL.md) | The checklist and how to add, audit or fix tracing |
| [references/rules.md](references/rules.md) | Each item with the reasoning and an example |
| [references/python.md](references/python.md) | OpenTelemetry setup and helpers for Python |
| [references/typescript.md](references/typescript.md) | OpenTelemetry setup and helpers for TypeScript |
| [references/audit.md](references/audit.md) | The audit report format |
| [examples/](examples/) | The travel assistant before and after, Claude Code's audit of the first, and hand-checked audits of both |
| [docs/](docs/) | The demo animation (`demo.html` renders it) and the before-and-after image |

## License

MIT, see [LICENSE](LICENSE). The skill is maintained by [Glassray](https://www.glassray.ai).
