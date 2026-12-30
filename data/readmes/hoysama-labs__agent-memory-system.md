# Agent Memory System

A local-first memory system for AI agents: durable facts live in a SQLite
`memory.db`, while `MEMORY.md` stays a small router + standing-rules file
under 4KB that is injected every turn. It ships a local SQLite core (included under `repo/`, MIT), an agent skill,
and a maintenance wrapper
that keep facts clean and active automatically.

![Architecture](assets/architecture-en.webp)

![Fact lifecycle](assets/lifecycle-en.webp)

## Why

- A growing `MEMORY.md` costs tokens every turn and mixes rules with facts.
- Facts in a database are queried only when needed, with provenance
  (source file:line + quote), lifecycle states
  (active / superseded / archived), and Arabic-aware retrieval
  (normalization, trigram search, Arabic-to-English query expansion).
- Maintenance is event-driven, not scheduled: every write runs dedup,
  bundled-fact splitting, a semantic supersede guard for changed numbers,
  cancellation/revival sweeps, filter tagging, and a router-bloat alert.

## Layout

- `intelligent_memory/SKILL.md` — the agent skill: when to recall, how to write.
- `intelligent_memory/scripts/memory.py` — the wrapper CLI:
  `recall`, `remember`, `revise`, `forget`, `status`, `hygiene`, `tag`.
- `repo/` — the core store (SQLite WAL + FTS5, zero runtime dependencies,
  Python >= 3.11, local only; cloud and projections stay off).
- `ADOPTION-PROMPT.md` — a ready prompt to hand to your agent to adopt this.
- `MEMORY.template.md` — a starting router + rules file.

## Install

1. Back up your current memory files.
2. Copy `intelligent_memory/` to `~/workspace/custom-skills/intelligent_memory/`
   and `repo/` to `~/workspace/intelligent-memory/repo/`
   (or point `MEMORY_REPO` / `MEMORY_DB` elsewhere).
3. Test on a copy first:
   `MEMORY_DB=/tmp/test-memory.db python3 ~/workspace/custom-skills/intelligent_memory/scripts/memory.py status`
4. Import your existing facts with `remember`, each with a `file:line`
   source and a quote. Then run `tag` and `hygiene`.
5. Replace `MEMORY.md` with the router template (under 4KB, no facts).

## Rules of the system

- Query before acting on prior facts, decisions, people, money, or dates.
- Write durable facts with a source quote; revise replaces, never stacks.
- Resolve any `possible_supersede` candidates immediately.
- No secrets in memory, ever. No projections, no weekly schedule.
- Death candidates are report-only; archiving them is a human/agent decision.

## Guides

- [Full guide (English)](docs/guide-en.md)
- [الدليل الكامل (العربية)](docs/guide-ar.md)
- [README بالعربية](README.ar.md)

## License

MIT. The core under `repo/` is (c) 2026 hoysama.
