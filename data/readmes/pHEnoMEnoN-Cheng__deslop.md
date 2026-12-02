# deslop

[![ci](https://github.com/pHEnoMEnoN-Cheng/deslop/actions/workflows/ci.yml/badge.svg)](https://github.com/pHEnoMEnoN-Cheng/deslop/actions/workflows/ci.yml)
[![python 3.9+](https://img.shields.io/badge/python-3.9%2B-blue.svg)](#quick-start)
[![license MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
[![中文](https://img.shields.io/badge/中文-README.zh--CN.md-black)](README.zh-CN.md)

**Your AI wrote it. This tells you exactly why it reads like AI — and how to fix it.**

No model. No API key. No upload. 29 rules, one deterministic score, every point traceable to a line of code.

```console
$ python scripts/slop_scan.py cover-letter.md
cover-letter.md  ·  308 单位  ·  56.0/100  一眼 AI
  维度 用词 72.5 · 结构 89.0 · 节奏 100.0 · 具体性 88.0 · 人味 94.0
  规则 13 处 / 9 条  ·  致命 2  ·  共现封顶生效（命中 9 条）

  ! 全文      P00 全篇无数字        -10
      → 补三个可核对的数字：时间、比例、规模。
  ! 第 3 行   L01 套话开场          -10
      「…在当今新材料快速发展的时代背景下，我深刻认识到…」
      → 删掉整句铺垫，从第二句的事实开始。
  · 第 3 行   L13 空洞自评          -3
      「我是一名对材料行业充满热情的学生」
      → 自评不能靠形容词。换成一件做过的事。
```

Then hand the same file to `slop_brief.py` and get a rewrite contract that forbids inventing facts:

```console
$ python scripts/slop_brief.py cover-letter.md --target 90
# 改写任务书 · cover-letter.md
**现状** 56.0/100（一眼 AI），命中 9 条规则，其中致命 2 条。
**目标** ≥ 90/100，且致命项清零。
## 硬约束（违反即视为失败）
1. 不新增原文没有的事实、数字、机构名、时间。需要数字时，只能标 `[待补: 指标]`。
2. 不改变作者立场与结论…
```

And the result, measured instead of claimed:

| | score | grade | rules hit |
|---|---|---|---|
| [`examples/before.md`](examples/before.md) | **56.0** | 一眼 AI | 9 |
| [`examples/after.md`](examples/after.md) | **94.9** | 像人写的 | 2 |

---

## Why this exists

Every "humanize my text" prompt fails the same way: the model rewrites by vibe. It swaps
one adjective for another, adds a rhetorical question, and declares the text human. There
is no measurement, so there is no way to know whether it worked — and the next model
generates the same tells all over again.

The tells are actually quite specific. Sentence lengths cluster. Paragraphs come out the
same size. Every claim is hedged, every paragraph opens with a connective, every piece
ends with a summary of itself. These are not matters of taste; they are measurable.

deslop measures them, names each one, and produces an editing brief strict enough that an
agent can't cheat by inventing numbers.

## Quick start

```bash
git clone https://github.com/pHEnoMEnoN-Cheng/deslop.git deslop && cd deslop
python scripts/slop_scan.py your-draft.md
```

Python 3.9+. Standard library only. `-` reads stdin:

```bash
pbpaste | python scripts/slop_scan.py -
```

## Install as an agent skill

deslop is packaged as a `SKILL.md` skill, so an agent can pick it up and follow the
workflow instead of improvising.

**From SkillHub** (one prompt, no clone):

> 请根据 https://skillhub.cn/install/skillhub.md，安装 @user_d81b807a/slopscan。

Or copy the folder into your agent's skills directory:

```bash
cp -r deslop ~/.claude/skills/deslop          # Claude Code
cp -r deslop .cursor/skills/deslop            # Cursor (project-local)
```

Any agent that reads `SKILL.md` can use it — the skill tells the agent to scan first,
rewrite against the brief, and **re-scan before delivering**. The last step is the
difference between editing and guessing.

## What it catches

| dimension | weight | what it measures |
|---|---|---|
| 用词 Lexicon | 26 | cliché openers, empty intensifiers, jargon, hedges, English AI words |
| 节奏 Rhythm | 24 | sentence-length variance (**the strongest single tell**), long sentences, dash density |
| 具体性 Specificity | 26 | claims with no number, vague attribution, vague subjects, absolutes |
| 结构 Structure | 14 | equal-length paragraphs, bullet spam, "the following three points", summary endings |
| 人味 Voice | 10 | no first person, no concrete example |

Full rule list with false-positive notes: [`references/rules.md`](references/rules.md).

## Two guardrails that make the score honest

1. **Per-rule caps.** No single rule can sink a text. 20 jargon words still cost at most
   12 points — because a jargon-heavy internal doc is not necessarily machine-written.
2. **Co-occurrence caps.** A text that trips 12+ independent rules cannot score above 40,
   no matter how small each individual deduction was.

> Human writing trips one or two rules. Almost nobody trips ten by accident.

That co-occurrence rule is the whole thesis of this project, and it is the part that
survives contact with real text.

## Why rules instead of a model

- **Deterministic** — same text, same score, next year too.
- **Explainable** — every point maps to a named rule the user can argue with.
- **Private** — résumés and diaries never leave the machine.
- **Testable** — 12 unit tests and 4 calibration fixtures run in CI on every push.

The cost is coverage: 29 rules catch frequent fingerprints, not every one. That trade-off
is stated openly in [`references/calibration.md`](references/calibration.md), not hidden.

## Commands

```bash
python scripts/slop_scan.py draft.md                  # report with per-line issues
python scripts/slop_scan.py draft.md --json           # machine-readable schema
python scripts/slop_scan.py a.md b.md --quiet         # batch: score, grade, rules hit
python scripts/slop_scan.py draft.md --fail-under 90  # exit 1 → usable as a CI gate
python scripts/slop_scan.py --rules                   # print all 29 rules
python scripts/slop_brief.py draft.md --out brief.md  # generate the rewrite contract
python scripts/slop_bench.py                          # calibration must stay in band
python -m unittest discover -s tests -v               # 12 tests
```

Exit codes: `0` ok · `1` below `--fail-under` · `2` bad input.

## Writing a rule

Rules live in one place (`scripts/engine.py`), each with a cap, a severity, a fix line and
a documented false positive. Adding one is a four-step recipe, written up in
[`references/rules.md`](references/rules.md#扩展一条规则). The short version: add the
rule, add a fixture that triggers it **and** one that shouldn't, keep
`scripts/slop_bench.py` green, update the doc.

## Limitations, stated up front

- **Formal genres score low by design.** Government reports really do use 首先/其次 and
  passive voice. The tool will flag them. Read the issues, apply only the ones that are
  noise.
- **Short text (<160 units) is lenient.** Statistical rules switch off; the report says
  `short_text: true` instead of pretending.
- **It judges style, not truth.** A text can score 95 and be entirely false.
- **Irony and quotation confuse it.** Jargon inside a quoted bad example still gets
  counted.
- **Regex is not understanding.** A model deliberately imitating humans can evade most
  rules. That text is no longer "generated in passing", which is the case this tool
  targets.

## 中文速览

给中文写作者的用法：`python scripts/slop_scan.py 稿子.md` 出分和逐行问题，
`python scripts/slop_brief.py 稿子.md --target 90` 出改写指令书，改完再扫一遍。
三条铁律：不编事实、不改立场、不重扫不算改完。

规则细节见 [`references/rules.md`](references/rules.md)，改写手法与 14 组对照见
[`references/rewrite-playbook.md`](references/rewrite-playbook.md)。

## License

MIT. Use it, fork it, ship it inside your own writing tool.
