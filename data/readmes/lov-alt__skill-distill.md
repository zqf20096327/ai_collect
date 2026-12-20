# skill-distill

[![Python](https://img.shields.io/badge/python-3.10%2B-blue)](pyproject.toml)
[![License](https://img.shields.io/badge/license-MIT-green)](LICENSE)
[![Tests](https://img.shields.io/badge/tests-passing-brightgreen)](tests/)
[![Status](https://img.shields.io/badge/status-active-success)](https://github.com/lov-alt/skill-distill)

> Sharpen AI agent skills. Better descriptions = better routing.

**skill-distill** is a CLI toolkit that helps you write clear, distinguishable skill descriptions so AI agents (Claude Code, Cursor, etc.) pick the right skill every time — even with 50+ skills installed.

---

## Why?

When your skill library grows, routing accuracy collapses because **descriptions overlap and the agent can't tell skills apart**:

| Problem | Data |
| ------- | ---- |
| Public skills with descriptions too short to be useful | **44%** |
| Non-actionable noise in skill body text | **60%+** |
| Routing accuracy without description optimization | **~49%** |
| Routing accuracy with clean, distinct descriptions | **~74%** |

When `api-reviewer`, `code-quality-checker`, and `pr-review-standards` all match "review this PR", the agent guesses. skill-distill finds these overlaps and tells you exactly what to fix.

---

## Install

```powershell
pip install skill-distill

# Bleeding-edge from GitHub
pip install git+https://github.com/lov-alt/skill-distill.git

# With embedding support (semantic overlap detection)
pip install skill-distill[embed]
```

---

## Quick demo

```bash
$ skill-distill lint ./skills/ --score

Quality Scores
Skill              Score  Grade  Bar                         Issues
security-review      85   B      =====================-----  0e 1w 0i
css-animations       78   B      ====================------  0e 2w 0i
code-style           55   D      ==============-----------   1e 2w 1i
helper-utils         35   F      =========----------------   2e 3w 1i

$ skill-distill health ./skills/
Skills on disk:     14
Parseable:          12
Unparseable:         0
Missing description: 2
Status: DEGRADED

Skills missing descriptions: deploy-helper, misc-tools
```

---

## Commands

### `lint` — check description quality (with scoring)

```bash
skill-distill lint ./skills/              # list issues
skill-distill lint ./skills/ --score      # show 0-100 quality grade per skill
skill-distill lint ./skills/ -f json      # JSON output for CI/scripts
```

Six dimensions: triggers, length, vague terms, scope, negative constraints, structure. Each rule has a weight — deductions produce a 0–100 score with an A–F grade.

### `diff` — find overlapping skills

```bash
skill-distill diff ./skills/ --threshold 0.75
```

Pairwise comparison using Jaccard keyword overlap and (optionally) embedding cosine similarity. Flags descriptions an agent would confuse.

### `optimize` — get improvement suggestions

```bash
skill-distill optimize ./skills/bad-skill.md --dry-run   # preview changes
skill-distill optimize ./skills/bad-skill.md --apply      # write to file
```

Decomposes descriptions into clauses, scores each for distinguishability contribution, removes generic noise, and adds missing constraints.

### `bench` — measure routing accuracy

```bash
skill-distill bench suite.yaml --skills ./skills/ --output report.json
```

Test suite of natural language queries → Hit@1, Hit@5, precision, recall, confusion matrix.

### `health` — audit registry

```bash
skill-distill health ./skills/
```

Reports parseable/unparseable counts, missing descriptions, and overall health status. Catch broken skills before they silently fail.

### `init` — create project config

```bash
skill-distill init
```

Generates `.skill-distill.yaml` with customizable rule thresholds.

---

## Claude Code integration

Drop `SKILL.md` into your skills directory and the agent will invoke skill-distill automatically when you ask it to check your skills:

```powershell
curl -o .claude/skills/skill-distill.md \
  https://raw.githubusercontent.com/lov-alt/skill-distill/master/SKILL.md
```

Then: *"Check my skills for routing issues"* → agent picks it up.

> We [dogfood our own tool](SKILL.md) — the bundled SKILL.md passes `skill-distill lint` with 0 errors.

---

## Scoring model

| Rule | Weight | What it checks |
|------|--------|---------------|
| `no-triggers` | 30 | Has phrases like "Use when..." so the agent can find the skill |
| `min-length` | 20 | Description >= 50 chars for sufficient signal |
| `vague-terms` | 20 | Avoids "utility", "helper", "misc" that create ambiguity |
| `missing-scope` | 15 | Defines when to use AND when not to use |
| `max-length` | 10 | Description <= 500 chars to avoid context bloat |
| `no-negative` | 5 | Tells the agent when NOT to invoke |

Severity multipliers: ERROR ×1.0, WARNING ×0.6, INFO ×0.3. Grade: A≥90, B≥75, C≥60, D≥40, F<40.

---

## Philosophy

- **Description-first.** The description is the only signal the agent has before deciding. Make it count.
- **Less is more.** Removing non-essential content improves routing accuracy ([SkillReducer](https://arxiv.org/abs/2603.29919): 48% compression → 2.8% quality gain).
- **Mutual exclusivity.** Every skill needs a clear, non-overlapping reason to exist.
- **Score, don't just flag.** A 0–100 grade communicates urgency better than a raw issue count.

---

## Further reading

- [ARCHITECTURE.md](ARCHITECTURE.md) — design decisions, data flow, module map
- [CHANGELOG.md](CHANGELOG.md) — version history

## License

MIT
