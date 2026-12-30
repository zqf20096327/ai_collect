<div align="center">

<a href="README.md"><img src="https://img.shields.io/badge/English-selected-0f2238?style=for-the-badge&labelColor=f59e0b" alt="English"/></a>
<a href="README.ar.md"><img src="https://img.shields.io/badge/العربية-اقرأ_بالعربية-0f2238?style=for-the-badge&labelColor=22d3ee" alt="العربية"/></a>

<img src="assets/architecture.svg" alt="AI Engineering Skills: 304 Claude Agent Skills across 15 engineering domains" width="100%"/>

# AI Engineering Skills

**A library of 304 professional Agent Skills for Claude: software engineering, AI, agents, security, hardware, scientific research, media, business and content.**

![Skills](https://img.shields.io/badge/skills-304-f59e0b?style=for-the-badge)
![Domains](https://img.shields.io/badge/domains-15-38bdf8?style=for-the-badge)
![Format](https://img.shields.io/badge/format-Agent%20Skills%20(SKILL.md)-a78bfa?style=for-the-badge)
![License](https://img.shields.io/badge/license-MIT-94a3b8?style=for-the-badge)
![Validation](https://img.shields.io/badge/structural%20validation-PASS%20304%2F304-4ade80?style=for-the-badge)
![Trigger eval](https://img.shields.io/badge/trigger%20accuracy%20(held--out)-60%2F60-22d3ee?style=for-the-badge)
![Quality eval](https://img.shields.io/badge/task%20quality-86%25%20%E2%86%92%2099%25-fb7185?style=for-the-badge)

[Overview](#-overview) · [Categories](#️-the-15-categories) · [Installation](#️-installation) · [User guide](#-using-the-skills) · [Evaluation](#-evaluation-results) · [Catalog](CATALOG-AR.md)

</div>

---

## 🧭 Overview

This library follows the **Agent Skills format** used by Claude (Claude Code and the Claude app). Each skill is a self-contained folder with a `SKILL.md` file and YAML frontmatter, loaded through **progressive disclosure**:

1. **Metadata** (`name` + `description`): the only part that stays in Claude's context all the time, roughly 100 tokens per skill. The description says **what the skill does** and **when to use it**, so Claude knows when to activate it on its own.
2. **Skill body**: loaded only when the skill is activated, and contains specialized, actionable steps.

### Anatomy of every skill

| Section | Content |
|---|---|
| **Workflow** | 5–7 ordered, domain-specific practical steps that name real tools and commands |
| **Verification** | Executable checks, each reported as PASS / FAIL / NOT_RUN with evidence |
| **Pitfalls** | Common mistakes engineers and models make in this domain |
| **Ground rules** | Category-specific safety and scope rules (data, hardware, permissions, sources) |
| **Output** | The concrete deliverable expected and what must be disclosed |

### What changed in version 2

The first version was reviewed and rebuilt from scratch. All 300 skills had been generated from a single template: about 70% of every file was identical boilerplate, each skill had only three generic steps, and descriptions such as *"Use for X tasks involving…"* did not tell Claude when to activate the skill.

| Criterion | v1 | v2 |
|---|---|---|
| Workflow steps per skill | 3 generic steps | **5–7 specialized steps** |
| Description (activation trigger) | Generic, no trigger conditions | **What + when**, plus the words users actually type (`Keywords:`) |
| Repeated text in every file | ~70% (a long resource paragraph in 300 files) | **Short category-specific rules only** |
| Common pitfalls | None | **3 per skill** |
| Verification checks | One generic line | **3 specific checks + the evidence rule** |
| Build source | Separate hand-written files | **One generator over reviewable sources** (`tools/`) |
| Evaluation | None | **Trigger accuracy + task quality** (`tools/eval/`) |

## 🗂️ The 15 categories

| # | Category | Count | Examples |
|---|---|---|---|
| 1 | Software engineering & systems | 20 | `software-architecture`, `domain-driven-design`, `distributed-systems` |
| 2 | Programming languages | 20 | `rust-engineering`, `python-engineering`, `powershell-engineering`, `cuda-programming` |
| 3 | AI models | 25 | `llm-architecture`, `rag-engineering`, `mechanistic-interpretability` |
| 4 | Training & inference | 25 | `qlora-training`, `grpo-training`, `llama-cpp-engineering`, `vram-optimization` |
| 5 | Agents | 25 | `agent-harness-engineering`, `mcp-server-engineering`, `agent-sandboxing` |
| 6 | Verification & testing | 21 | `systematic-debugging`, `test-driven-development`, `mock-detection` |
| 7 | Cybersecurity | 15 | `threat-modeling`, `prompt-injection-defense`, `ai-security-audit` |
| 8 | Hardware & operating systems | 20 | `windows-internals`, `nvidia-hardware-optimization`, `thermal-management` |
| 9 | Scientific research & mathematics | 30 | `ablation-study`, `citation-verification`, `numerical-methods` |
| 10 | UI & desktop applications | 16 | `tauri-engineering`, `webview2-engineering`, `accessibility-engineering` |
| 11 | Media, video & audio | 20 | `ffmpeg-engineering`, `remotion-engineering`, `character-consistency` |
| 12 | Project execution & operations | 16 | `autonomous-task-execution`, `rollback-engineering`, `observability-engineering` |
| 13 | Entrepreneurship & strategy | 15 | `startup-strategy`, `pricing-strategy`, `go-to-market-strategy` |
| 14 | Content & writing | 15 | `arabic-professional-writing`, `technical-translation`, `pdf-engineering` |
| 15 | AI work quality | 21 | `anti-hallucination`, `evidence-first-execution`, `scope-control`, `skill-creator` |

The full list with Arabic descriptions is in [CATALOG-AR.md](CATALOG-AR.md); machine-readable data is in [SKILLS-MANIFEST.json](SKILLS-MANIFEST.json).

## 🔬 Example: a complete skill

<details>
<summary><code>skills/systematic-debugging/SKILL.md</code></summary>

```markdown
---
name: systematic-debugging
description: "Debugs systematically: reproduce, observe, form hypotheses, test them one at a time, bisect, find the root cause and verify the fix with a regression test. Use when encountering a bug, crash, failing test, flaky behavior or any unexpected result, before proposing a fix. Keywords: bug, debug, error, crash, failing test, flaky, broken, not working, exception, investigate."
---

# Systematic Debugging

## Workflow
1. Reproduce the problem reliably with the smallest input and record exact error text.
2. Gather facts: logs, stack traces, recent changes (git log/diff), environment versions.
3. Form explicit hypotheses ranked by likelihood and cheapness to test.
4. Test one hypothesis at a time with a decisive experiment (log, breakpoint, assertion).
5. Narrow down with bisection (git bisect, input reduction, disabling components).
6. Identify the root cause and explain the full causal chain.
7. Write a failing test, fix, confirm it passes, run the broader suite.

## Verification
- Regression test fails before the fix and passes after.
...
```
</details>

## ⚙️ Installation

### Claude Code: one command (Windows, macOS, Linux)

Type this inside Claude Code (version 2.1.275 or later):

```text
/plugin install starter --marketplace D0shi-Eng/AI-Engineering-Skills
```

`starter` holds 10 everyday skills and costs about 1,400 tokens per session. Add the packs for your field in the same way:

| Pack | Covers | Pack | Covers |
|---|---|---|---|
| `software-systems` | Architecture, APIs, databases | `research-science` | Research, statistics, mathematics |
| `programming-languages` | 20 languages | `ui-desktop` | React, Tauri, design, RTL |
| `ai-models` | LLMs, RAG, interpretability | `media` | Video, audio, FFmpeg |
| `training-inference` | Fine-tuning, quantization, VRAM | `project-execution` | Planning, CI/CD, releases |
| `agents` | Agents, tools, MCP | `business` | Strategy, pricing, pitching |
| `verification` | Debugging, testing, audits | `content` | Writing, translation, social media |
| `security` | Threat modeling, secure code | `ai-quality` | Evidence, scope, anti-hallucination |
| `hardware-os` | Windows, Linux, GPU | | |

On an older version, run `/plugin marketplace add D0shi-Eng/AI-Engineering-Skills`, then `/plugin install starter@ai-engineering-skills`.

### Single skills

```bash
npx skills add D0shi-Eng/AI-Engineering-Skills --skill systematic-debugging -a claude-code -g
```

Add `--list` instead of `--skill` to see them all, or leave out `-g` to install into the current project only.

### Claude app (claude.ai and Desktop)

1. Download this repository (**Code → Download ZIP**) and unzip it.
2. Make a ZIP of **one skill folder**, for example `skills/rag-engineering`. The folder itself must be at the top of the ZIP.
3. In Claude, turn on code execution under **Settings → Capabilities**.
4. Open your skills list (**Customize → Skills**), click **+**, then **Create skill → Upload a skill**, and choose the ZIP.

Menu names change now and then; the [Claude Help Center](https://support.claude.com/en/articles/12512180-use-skills-in-claude) has the current steps.

### Windows installer with fingerprint checks

`Install-Skills.ps1` verifies SHA256 fingerprints and never replaces an existing folder:

```powershell
.\Install-Skills.ps1 -Name systematic-debugging,anti-hallucination -WhatIf   # preview
.\Install-Skills.ps1 -Name systematic-debugging,anti-hallucination
```

## 📘 Using the skills

### How a skill works

1. Claude always sees the **name and description** of each installed skill, and nothing else.
2. When your request matches a description, Claude opens that skill and reads its steps.
3. Claude follows the steps, runs the checks, and reports each one as PASS, FAIL or NOT_RUN.

A skill is written instructions. It adds no tools, permissions or accounts.

### Three ways to use one

- **Just ask.** *"This test fails one time in five, find out why"* activates `systematic-debugging`.
- **Call it by name in Claude Code.** Type `/` and pick it. Skills from a pack carry the pack name: `/starter:systematic-debugging`. Skills installed one by one do not: `/systematic-debugging`.
- **Name it in any app.** *"Use the threat-modeling skill to review this login design."*

| You want to… | Tell Claude | Skill |
|---|---|---|
| Fix a bug | "This test fails, find the cause before changing anything" | `systematic-debugging` |
| Clear red Dependabot PRs | "All my update PRs are red, get them merged" | `dependency-update-triage` |
| Check AI-written tests | "Do these tests really check anything?" | `vacuous-test-detection` |
| Continue in a new chat | "Context is nearly full, write a handoff" | `session-handoff` |
| Add Arabic to an app | "Paths and arrows look wrong in Arabic" | `rtl-localization` |
| Build an MCP server | "Make an MCP server that exposes my tasks API" | `mcp-server-engineering` |

### Check, update, remove

- **Check:** run `/skills` in Claude Code, or ask *"Which skills do you have?"*
- **Update or remove a pack:** open `/plugin`.
- **Update or remove a single skill:** `npx skills update -g`, `npx skills remove -g <name>`.
- **A skill does not activate?** Call it by name, and check that it appears in `/skills`.

> **Tip:** install only what you need. Descriptions stay in the context permanently, so 20 to 60 skills for your field work better than all 304.

**Other models?** `SKILL.md` is an open format that other tools read too, but this library is written and evaluated for Claude.

## 📊 Evaluation results

Two evaluations were run on 2026-11-29. Full methodology, data and per-case outputs are in [tools/eval](tools/eval/README.md).

### Trigger accuracy: does Claude pick the right skill out of 300?

| Metric | Backend | Set | v2.0 | v2.1 |
|---|---|---|---|---|
| Top-1 | Claude Haiku | held-out (60) | not run | **100% (60/60)** |
| Rejecting off-topic prompts (`none`) | Claude Haiku | 10 negatives | not run | 9/10 → **10/10** after one fix |
| Top-1 | lexical BM25 (hardest proxy) | dev (300) | 74.7% | **89.7%** |
| Top-1 | lexical BM25 | held-out (60) | 33.3% | **55.0%** |

### Task quality: with the skill vs without it

20 real tasks across 20 skills. Claude Haiku answered each task twice, in an isolated session (no tools, no user settings): **without** and **with** the skill. Claude Sonnet graded every answer blind against 5 task-specific criteria written independently of the skill text, then compared the two answers side by side in randomized order.

| Metric | Without skill | With skill |
|---|---|---|
| Rubric score (100 criteria) | 86/100 (86%) | **99/100 (99%)** |
| Tasks improved / equal / worse | — | **10 / 10 / 0** (sign test p ≈ 0.002) |
| Blind side-by-side preference | 8 | **11** (1 tie) — not statistically significant |
| Average answer length | 511 words | 660 words |

Largest gains: `debug-flaky` 2→5, `decision-db` 3→5, and +1 on `scope-fix`, `tdd-feature`, `refactor-safe`, `ffmpeg-compress`, `dpo-setup`, `anti-halluc`, `incident`, `pitch-deck`.

**Reading the result honestly:** with a skill, answers reliably cover the steps that matter (reproducing first, deterministic fixes, rollback, verification). The holistic side-by-side judgment is mixed: in 8 tasks the judge preferred the answer without the skill, sometimes even when it scored lower on the rubric (e.g. `decision-db`, `anti-halluc`, `incident`). Skill answers are on average 29% longer. Skills make answers more complete, not always more concise.

### New skills in v2.2: with and without

Before writing a skill for v2.2, I measured nine candidate topics without one. Claude already did well on Windows code signing, SQLite migrations and analyzer benchmarking, so those got no skill. Four topics showed repeated gaps and became skills.

Each skill was then tested on a new scenario that differs from its own example, with Haiku and Sonnet, three runs each (2026-12-30):

| Skill | Without | With |
|---|---|---|
| `dependency-update-triage` | 19/42 | **42/42** |
| `session-handoff` | 29/42 | **41/42** |
| `rtl-localization` | 28/36 | **34/36** |
| `vacuous-test-detection` | 28/30 | **30/30** |
| **Total** | **104/150 (69%)** | **147/150 (98%)** |

The author wrote the scenarios and the criteria, there is one scenario per skill, and answers are 29% longer. `vacuous-test-detection` gained little here because the unaided models already handle the obvious cases. Data: [ab-eval.json](tools/eval/results/ab-eval.json).

### Structural validation

| Check | Result |
|---|---|
| Count, names and manifest match | **PASS** (304/304) |
| Valid YAML (PyYAML), description ≤ 1024 characters | **PASS** (304/304) |
| SHA256 and size match for every file | **PASS** |
| Secret scan of all files and git history | **PASS** (no findings) |

### Limits

- Evaluation tasks, prompts and rubrics were written by the same author as the skills. The held-out set was written before tuning but does not come from real users.
- One generation model (Haiku), one judge (Sonnet), one run per task: 20 tasks give a directional result, not a precise effect size.
- Skills are procedural instructions. They add no tools, permissions or model capabilities. Security skills are only for systems you are authorized to assess. Business skills are analysis, not legal or financial advice.

## 🛠️ Development and maintenance

Content lives in reviewable source files, and the skill files are generated from them:

```text
tools/
├── build_skills.py     # generator: validates sources, builds SKILL.md, updates manifest and fingerprints
├── skill-src/          # 15 per-category sources (D / S / C / P / O) + keywords.txt
└── eval/               # trigger-accuracy and task-quality evaluations, with a held-out set
```

```powershell
python tools/build_skills.py                                   # rebuild skills, packs, fingerprints
.\Validate-Skills.ps1                                          # check structure, names and fingerprints
python tools/eval/run_trigger_eval.py --backend lexical        # fast, offline trigger check
python tools/eval/run_quality_eval.py --gen-model haiku        # with/without skill quality check
```

The generator rejects: a skill missing from or extra to the manifest, a description over 1024 characters or without a trigger clause, and fewer than 5 steps.

## 📄 License

[MIT](LICENSE). Use, change and share the skills, also commercially, as long as you keep the copyright notice.

<div align="center"><sub>Built for engineers who want Claude to work with evidence, scope discipline and domain depth.</sub></div>
