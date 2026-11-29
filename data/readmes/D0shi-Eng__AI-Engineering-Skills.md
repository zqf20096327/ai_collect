<div align="center">

<a href="README.md"><img src="https://img.shields.io/badge/English-selected-0f2238?style=for-the-badge&labelColor=f59e0b" alt="English"/></a>
<a href="README.ar.md"><img src="https://img.shields.io/badge/العربية-اقرأ_بالعربية-0f2238?style=for-the-badge&labelColor=22d3ee" alt="العربية"/></a>

<img src="assets/architecture.svg" alt="AI Engineering Skills: 300 Claude Agent Skills across 15 engineering domains" width="100%"/>

# AI Engineering Skills

**A library of 300 professional Agent Skills for Claude: software engineering, AI, agents, security, hardware, scientific research, media, business and content.**

![Skills](https://img.shields.io/badge/skills-300-f59e0b?style=for-the-badge)
![Domains](https://img.shields.io/badge/domains-15-38bdf8?style=for-the-badge)
![Format](https://img.shields.io/badge/format-Agent%20Skills%20(SKILL.md)-a78bfa?style=for-the-badge)
![Validation](https://img.shields.io/badge/structural%20validation-PASS%20300%2F300-4ade80?style=for-the-badge)
![Trigger eval](https://img.shields.io/badge/trigger%20accuracy%20(held--out)-60%2F60-22d3ee?style=for-the-badge)
![Quality eval](https://img.shields.io/badge/task%20quality-86%25%20%E2%86%92%2099%25-fb7185?style=for-the-badge)

[Overview](#-overview) · [Categories](#️-the-15-categories) · [Installation](#️-installation) · [User guide](#-user-guide-installing-and-using-the-skills) · [Evaluation](#-evaluation-results) · [Catalog](CATALOG-AR.md)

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
| 6 | Verification & testing | 20 | `systematic-debugging`, `test-driven-development`, `mock-detection` |
| 7 | Cybersecurity | 15 | `threat-modeling`, `prompt-injection-defense`, `ai-security-audit` |
| 8 | Hardware & operating systems | 20 | `windows-internals`, `nvidia-hardware-optimization`, `thermal-management` |
| 9 | Scientific research & mathematics | 30 | `ablation-study`, `citation-verification`, `numerical-methods` |
| 10 | UI & desktop applications | 15 | `tauri-engineering`, `webview2-engineering`, `accessibility-engineering` |
| 11 | Media, video & audio | 20 | `ffmpeg-engineering`, `remotion-engineering`, `character-consistency` |
| 12 | Project execution & operations | 15 | `autonomous-task-execution`, `rollback-engineering`, `observability-engineering` |
| 13 | Entrepreneurship & strategy | 15 | `startup-strategy`, `pricing-strategy`, `go-to-market-strategy` |
| 14 | Content & writing | 15 | `arabic-professional-writing`, `technical-translation`, `pdf-engineering` |
| 15 | AI work quality | 20 | `anti-hallucination`, `evidence-first-execution`, `scope-control`, `skill-creator` |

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

### Claude Code (recommended)

```powershell
git clone https://github.com/D0shi-Eng/AI-Engineering-Skills.git
cd AI-Engineering-Skills
.\Validate-Skills.ps1
```

**Install selected skills** (preview the plan with `-WhatIf` first):

```powershell
.\Install-Skills.ps1 -Name systematic-debugging,anti-hallucination,evidence-first-execution -WhatIf
.\Install-Skills.ps1 -Name systematic-debugging,anti-hallucination,evidence-first-execution
```

**Install a whole category:**

```powershell
$m = Get-Content .\SKILLS-MANIFEST.json -Raw -Encoding UTF8 | ConvertFrom-Json
.\Install-Skills.ps1 -Name @($m.skills | Where-Object category -eq 'agents' | ForEach-Object name)
```

**Skills for a single project only:** add `-Destination 'D:\MyProject\.claude\skills'`.

The default path is `%USERPROFILE%\.claude\skills`. The installer verifies fingerprints, refuses to replace an existing folder and never deletes anything. On macOS/Linux, copy the skill folders you need into `~/.claude/skills/`.

> **Tip:** descriptions are always loaded, so do not install all 300 at once unless you need them. Start with the AI work quality category, then add the categories for your field.

### Claude app (claude.ai / Desktop)

Under **Settings → Capabilities → Skills**, upload the skill as a ZIP file that contains its folder:

```powershell
Compress-Archive -Path .\skills\rag-engineering -DestinationPath .\rag-engineering.zip
```

## 📘 User guide: installing and using the skills

### 1) Choose the right location

| Where do you work? | Where do you put the skill? | Who sees it? |
|---|---|---|
| Claude Code, all your projects | `~/.claude/skills/<skill-name>/SKILL.md` (Windows: `%USERPROFILE%\.claude\skills`) | You, in every project |
| Claude Code, one project | `<project>/.claude/skills/<skill-name>/SKILL.md` | Everyone working on the repository |
| Claude app (web and desktop) | Upload a ZIP of the skill folder under **Settings → Capabilities → Skills** | Your account |

> What matters is that **the skill folder itself** sits inside `skills/`, not the whole library folder.

### 2) Step-by-step installation

**Without any script (all systems):**

1. Download the repository: **Code → Download ZIP**, or `git clone`.
2. Open the `skills/` folder and pick the skills you need.
3. Copy each skill folder as-is into `~/.claude/skills/`.
4. Start a new Claude Code session. Skills are discovered when the session starts.

**On Windows with the safe installer:** use `Install-Skills.ps1` as shown in the installation section above. It verifies fingerprints and never replaces anything that already exists.

**In the Claude app:** enable Code execution/Skills in settings if asked, then upload one ZIP per skill.

### 3) How to work with them

- **Automatically:** write your request normally, e.g. *"I have a test that fails intermittently"*. Claude reads the skill descriptions and activates the right one (`systematic-debugging` here) without you naming it.
- **Explicitly in Claude Code:** type the skill name as a command:
  ```text
  /rag-engineering analyze why my search system answers with things that are not in the documents
  ```
- **By name in any interface:** *"Use the threat-modeling skill and review the login design"*.
- **Combining skills:** skills work together, e.g. `anti-hallucination` + `literature-review` for a research review with verified references.

### 4) Ready-made examples

| You want to… | Tell Claude | Skill that activates |
|---|---|---|
| Fix a bug | "This test fails, find the cause before changing anything" | `systematic-debugging` |
| Review code | "Review this PR and focus on logic errors" | `code-review` |
| Run a local model | "llama-server is slow on a 16GB card, tune the settings" | `llama-cpp-engineering` |
| Build an MCP server | "Make an MCP server that exposes my tasks API" | `mcp-server-engineering` |
| Write in Arabic | "Write a formal proposal letter to a government client" | `arabic-professional-writing` |
| Price a product | "How should I price a SaaS subscription for the Saudi market?" | `pricing-strategy` |

### 5) How do you know the skill was used?

- In Claude Code it appears in the `/` menu after a new session starts, and its name is shown when it is activated.
- Ask: *"Which skills do you have available?"*
- Practical sign: the answer follows the skill's structure, with steps, checks marked PASS/FAIL/NOT_RUN, and a statement of what was not verified.

### 6) Tips for the best results

- **Install only what you need.** Every description takes permanent context space; 20–60 skills for your field beat 300 you do not use.
- **Start with the core pack:** `anti-hallucination`, `evidence-first-execution`, `scope-control`, `non-destructive-execution`, `systematic-debugging`.
- **Give context:** versions, constraints and what must not be touched. The skill sets the method; you set the goal.
- **To update:** delete the old skill folder, then copy the new one. The installer deliberately does not overwrite.
- **To remove:** delete the skill folder from `skills/`.

### ❓ FAQ

**Do they work with models other than Claude?** `SKILL.md` is an open format supported by other tools, but this library is designed and evaluated for Claude.

**Do they give Claude new permissions?** No. A skill is instructions only; permissions stay exactly as you configure them.

**A skill does not activate automatically?** Name it explicitly or use `/name`, check that the folder is in the right path, and start a new session.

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

### Structural validation

| Check | Result |
|---|---|
| Count, names and manifest match | **PASS** (300/300) |
| Valid YAML (PyYAML), description ≤ 1024 characters | **PASS** (300/300) |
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
python tools/build_skills.py                                   # rebuild all 300 skills
.\Validate-Skills.ps1                                          # check structure, names and fingerprints
python tools/eval/run_trigger_eval.py --backend lexical        # fast, offline trigger check
python tools/eval/run_quality_eval.py --gen-model haiku        # with/without skill quality check
```

The generator rejects: a skill missing from or extra to the manifest, a description over 1024 characters or without a trigger clause, and fewer than 5 steps.

<div align="center"><sub>Built for engineers who want Claude to work with evidence, scope discipline and domain depth.</sub></div>
