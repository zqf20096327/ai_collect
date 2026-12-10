<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/hero-banner-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="assets/hero-banner-light.svg">
    <img src="assets/hero-banner-light.svg" alt="Dialectical Paper Writing v2.0 — find where the research argument breaks" width="100%">
  </picture>
</p>

<p align="center"><strong>An Agent Skill for value-first research diagnosis, pre-registered experiments, surgical top-venue prose, peer review, and rebuttals.</strong></p>

<p align="center"><em>Stop asking AI to polish weak research. Make it find where the argument breaks.</em></p>

<div align="center">

**English** &nbsp;/&nbsp; [简体中文](README.zh-CN.md)

</div>

<p align="center">
  <a href="https://github.com/XingXingYuoos/dialectical-paper-writing/actions/workflows/tests.yml"><img alt="Tests" src="https://img.shields.io/github/actions/workflow/status/XingXingYuoos/dialectical-paper-writing/tests.yml?style=flat&label=Tests&labelColor=1D1D1F&color=0071E3"></a>
  <a href="LICENSE"><img alt="MIT License" src="https://img.shields.io/badge/License-MIT-3A3A3C?style=flat&labelColor=1D1D1F"></a>
  <img alt="Version 2.0" src="https://img.shields.io/badge/Version-2.0-0071E3?style=flat&labelColor=1D1D1F">
  <img alt="Agent Skill" src="https://img.shields.io/badge/Agent-Skill-3A3A3C?style=flat&labelColor=1D1D1F">
  <img alt="English and Chinese" src="https://img.shields.io/badge/Docs-EN%20%7C%20ZH-3A3A3C?style=flat&labelColor=1D1D1F">
</p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/divider-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="assets/divider-light.svg">
    <img src="assets/divider-light.svg" width="100%" alt="">
  </picture>
</p>

Most AI writing tools ask, “How can this paragraph sound stronger?” This Skill asks two prior questions: **does the problem matter in the real world, and does the evidence actually support the claim?** It runs a real-demand value veto first, separates `Significance` from `Soundness`, guards against Goodhart collapse, and reconstructs the argument before rewriting prose.

## What's new in v2.0

| v2.0 Upgrade | What it changes in observable agent behavior |
|---|---|
| **Gate 0: Real-Demand-First Veto** | Rejects ultra-thin historical incremental residuals carved purely between prior papers; halts methodology patching (`PIVOT / KILL`) instead of masking lack of real value with technical complexity. |
| **AI Capability & Anti-Goodhart Guardrails** | Treats AI as a **Soundness Checker**, not a Significance/Taste Compass; separates `Significance` from `Soundness`; enforces ecological coverage audits against **defensive-bonsai** pruning and preserves human sovereignty. |
| **Surgical Top-Venue Writing Taste** | Enforces concrete physical/behavioral mechanisms over hollow abstract nouns, zero throat-clearing or bilingual AI templates, strict abstract budgets (`<= 180` words ACL/NeurIPS/ICLR; `<= 150` Nature), RQ-driven Results, and 3-pillar Related Work. |
| **Pre-Registered Experiment Guardrails** | Requires a `HARD GO / PIVOT / HARD KILL` decision matrix, fail-fast cheap falsification gates, data-funnel coverage tables, three pre-emptive controls, raw-sample/parser audits, split training/inference naming, and DUA/privacy rules. |
| **Table-Driven Rebuttal Playbook & Validator** | Adds a numbered (`W1/Q1`), non-defensive rebuttal playbook plus `--strict-v2`, `--route experiment`, and `--route rebuttal` validation modes. |

## Installation: 30-second quick start

Works with Codex, Claude Code, Antigravity, or any `SKILL.md`-compatible agent.

1. Clone the repository:

   ```bash
   git clone https://github.com/XingXingYuoos/dialectical-paper-writing.git
   cd dialectical-paper-writing
   ```

2. Copy `skills/dialectical-paper-writing` into your agent's skills directory (for example `~/.codex/skills/`, `~/.claude/skills/`, or `~/.agents/skills/`):

   **PowerShell**

   ```powershell
   Copy-Item -Recurse -Force `
     .\skills\dialectical-paper-writing `
     "$HOME\.codex\skills\dialectical-paper-writing"
   ```

   **macOS or Linux**

   ```bash
   cp -R skills/dialectical-paper-writing ~/.codex/skills/dialectical-paper-writing
   ```

3. Start a new session and try:

   ```text
   Use $dialectical-paper-writing to run Gate 0 (real-world demand vs. thin residual),
   separate Significance from Soundness, and diagnose the broken links between this
   paper's question, mechanism, experiments, results, and conclusion before rewriting.
   ```

## Before → After

The example below is an **illustrative reasoning blueprint**, not a claim about completed experiments.

### Without this Skill

```text
Problem: Existing methods generalize poorly.
Gap: Few studies examine physiological profiles.
Therefore: We propose a new model for cross-dataset transfer.
```

The paragraph sounds fluent, yet it never establishes real-world demand, concrete observations, competing explanations, or what result could distinguish them.

### With Dialectical Paper Writing

```text
Gate 0 & Observation
Clinical deployment fails across unseen cohorts, and transfer performance varies
across physiological profiles even within one dataset.

Competing explanations
A. Dataset identity drives the transfer failures.
B. Incomplete coverage of physiological variation drives the transfer failures.

Testable prediction & Pre-emptive controls
If B adds explanatory value, profile similarity predicts transfer variation beyond
dataset identity under matched splits, plus a structural negative control (Delta ~ 0).

Bounded conclusion
Claim a profile-related mechanism only if B adds evidence beyond A without losing
ecological coverage; otherwise report empirical utility without a mechanism claim.
```

It does not merely rewrite sentences. **It audits problem value and reconstructs the scientific argument behind the paper.** See the complete [input → diagnosis → output example](examples/01_problem_diagnosis/README.md).

## Try it on your paper

| Your task | Ask the Skill to |
|---|---|
| Gate 0 value screening | Check real-world demand vs. thin historical residual; stop complexity masking early. |
| Weak motivation | Recover concrete object, dominant expectation, and real research tension. |
| Experiment guardrail | Lock a `HARD GO / PIVOT / HARD KILL` matrix, data funnel, and three pre-emptive controls. |
| Surgical rewrite | Rebuild Abstract (`<= 180` / `150` words), 3-pillar Related Work, and RQ-driven Results. |
| Converging peer review | Separate `Significance` from `Soundness` and audit filters for defensive-bonsai collapse. |
| Live rebuttal | Build a numbered (`W1/Q1`), table-driven, non-defensive rebuttal with exact manuscript pointers. |
| Chinese ↔ English | Translate with concrete mechanisms, zero AI boilerplate, and full LaTeX/proposition back-check. |

Copy-ready v2.0 prompts live in [examples/prompts.md](examples/prompts.md).

## AI scientific analysis paradigm & anti-Goodhart guardrails

Meta-science evaluations (including Si et al., ICLR 2025 & follow-up studies of the *Ideation-Execution Gap*, and Sun et al., *Nature Machine Intelligence* 2026 on critique obligation thresholds) show a sharp asymmetry: **AI is a strong Soundness Checker, NOT a reliable Significance or Taste Compass.**

| Guardrail | Failure mode prevented | Mandatory agent behavior |
|---|---|---|
| **Gate 0 & Anti-Residual Veto** | Carving ultra-thin historical incremental residuals between prior papers | Require real-world demand + a one-sentence community core question; stop and flag `PIVOT / KILL` if hollow. |
| **No Complexity-Masking** | Stacking equations, modules, or ablations onto weak motivation | Halt methodological patching when problem value fails Gate 0; propose problem-level re-anchoring instead. |
| **Significance vs. Soundness** | Confusing local compliance with scientific importance | Report `Significance` and `Soundness` verdicts independently in every diagnosis and review cycle. |
| **Anti-Defensive-Bonsai** | Pruning a frequent real-world issue into a sterile `0.01%` edge case | Audit ecological coverage cost for every filter; prefer orthogonal controls + honest scope bounds over sample deletion. |
| **Critique-Inflation Brake & Human Sovereignty** | Multi-round AI self-review flattening tension via Goodhart collapse | Stop automatic narrowing whenever a rigor fix threatens ecological coverage or core significance; hand the tradeoff to the author. |

## The core logic chain

**Gate 0 + Six movements. Two decision gates. One anti-Goodhart feedback loop.**

<p align="center"><strong>GATE 0 · GROUND · EXPLAIN · DISCRIMINATE · BOUND · DISPLAY · CONVERGE</strong></p>

```mermaid
flowchart TB
    subgraph GROUND["01 · GATE 0 & GROUND THE OBJECT"]
        direction LR
        A(["Gate 0: real demand<br/>+ concrete object & level"]) --> B["Dominant expectation<br/>+ valid range"] --> C{{"Real tension<br/>or competing account"}}
    end

    subgraph DEPTH["02 · BUILD EXPLANATORY DEPTH"]
        direction LR
        D["Phenomenon<br/>what occurs"] --> E["Mechanism<br/>how it could occur"] --> F["Conditions<br/>when it holds, fails, or reverses"]
    end

    subgraph TEST["03 · PRE-REGISTERED DISCRIMINATING TESTS"]
        direction LR
        G{"Different predictions<br/>+ intact coverage?"}
        G -->|yes| H["Fail-fast test + 3 controls"] --> I["Raw-sample audit<br/>GO · PIVOT · KILL"]
        G -->|no| R["Redesign test, add orthogonal control,<br/>or narrow claim to utility"]
        R -.-> G
    end

    subgraph BOUND["04 · BOUND THE KNOWLEDGE"]
        direction LR
        J["Bounded synthesis<br/>resolved · preserved · rejected · open"] --> K(["Falsifier<br/>+ ecological scope"])
    end

    subgraph DISPLAY["05 · SURGICAL DISPLAY-FIRST PROSE"]
        direction LR
        L["Display, don't defend"] --> M["Finding → evidence → interpretation → boundary"]
    end

    subgraph REVIEW["06 · SEPARATE SIGNIFICANCE & CONVERGE"]
        direction LR
        N{"Fresh pass<br/>Significance vs Soundness"}
        N -->|two clean passes| O(["Narrative convergence"])
        N -->|Gate 0 fail or external blocker| P["Stop prose iteration<br/>escalate to human author"]
        N -->|major defect| Q["Reopen broken link<br/>(no defensive bonsai)"]
        Q -. after revision .-> N
    end

    GROUND ==> DEPTH ==> TEST ==> BOUND ==> DISPLAY ==> REVIEW

    classDef ground fill:#EAF2FF,stroke:#4F6BED,stroke-width:1.5px,color:#172554;
    classDef depth fill:#F2EAFE,stroke:#7C3AED,stroke-width:1.5px,color:#3B0764;
    classDef evidence fill:#E8F7F0,stroke:#16825D,stroke-width:1.5px,color:#064E3B;
    classDef synthesis fill:#FFF4D6,stroke:#B7791F,stroke-width:1.5px,color:#713F12;
    classDef writing fill:#FDECEF,stroke:#C2415D,stroke-width:1.5px,color:#831843;
    classDef review fill:#EEF2F6,stroke:#52606D,stroke-width:1.5px,color:#1F2937;
    classDef success fill:#DCFCE7,stroke:#15803D,stroke-width:2px,color:#14532D;
    classDef blocker fill:#FEE2E2,stroke:#B91C1C,stroke-width:1.5px,color:#7F1D1D;

    class A,B,C ground;
    class D,E,F depth;
    class G,H,I,R evidence;
    class J,K synthesis;
    class L,M writing;
    class N,Q review;
    class O success;
    class P blocker;

    style GROUND fill:#F8FAFF,stroke:#B9CCFF,stroke-width:1px
    style DEPTH fill:#FCFAFF,stroke:#D8C3FF,stroke-width:1px
    style TEST fill:#F6FCF9,stroke:#A7E2C8,stroke-width:1px
    style BOUND fill:#FFFCF3,stroke:#F1D58A,stroke-width:1px
    style DISPLAY fill:#FFF8FA,stroke:#F2B8C6,stroke-width:1px
    style REVIEW fill:#F8FAFC,stroke:#CBD5E1,stroke-width:1px
```

### Six gates against shallow or hollow writing

| Gate | Passage criterion | Failure signal |
|---|---|---|
| **Gate 0 (Value)** | Real-world demand and a community core question are explicit; not a thin residual. | Technical complexity or extra ablations are masking weak problem value (`PIVOT / KILL`). |
| **Grounding** | Concrete object, analysis level, ecological prevalence, dominant expectation, and real tension are explicit. | The paper names a topic or module with no researchable contradiction. |
| **Explanation** | Phenomenon, mechanism, and conditions form a testable process. | A module name or “better features” stands in for an observable mechanism. |
| **Discrimination** | Competing accounts predict divergent outcomes and yield discriminating evidence under pre-registered controls and intact coverage. | Evidence shows only an aggregate gain, or filters shrink data into a defensive bonsai. |
| **Boundary** | Bounded synthesis states what is resolved, preserved, rejected, open, and falsifiable. | The conclusion exceeds the tested protocol or mixes training and inference regimes. |
| **Convergence** | Fresh reviews separate Significance from Soundness and recover the same spine without critique inflation. | Extra rewrites only rotate synonyms or pile caveats onto missing evidence. |

### The depth kernel: a three-layer onion

The sequence **phenomenon → mechanism → conditions** is the explanatory kernel inside the larger control system.

| Layer | It must reveal | It fails when |
|---|---|---|
| **Phenomenon** | A measurable pattern relative to a comparator or default expectation | The paper names a broad topic without a concrete diagnostic observation. |
| **Mechanism** | An intermediate process tested against alternatives and a negative control | A method component is presented as its own explanation. |
| **Conditions** | Where the process strengthens, weakens, disappears, or reverses | Limitations are listed generically without changing any prediction. |

## Scientific integrity: two ledgers, not one

Every consequential proposition is tracked along two independent axes so authorship and epistemic truth are never conflated.

### Provenance

| Label | Origin | Rule |
|---|---|---|
| `R` | Reference paper or supplied external material | Transfer logic with attribution; never present it as the user's contribution. |
| `U` | User draft, notes, code, data, or explicit instruction | Preserve authorship and technical meaning. |
| `S` | Structure synthesized from reference and user material | Present as synthesis, not an established experimental result. |
| `A` | New AI proposal | Mark explicitly as proposed, unverified, or requiring a test. |

### Evidence status

| Status | Meaning | Allowed treatment |
|---|---|---|
| `recorded` | Directly locatable in supplied text, code, table, figure, or log | Report strictly within the recorded scope and dataset. |
| `externally verified` | Checked against a reliable primary or official source | Preserve the verification source. |
| `inferred` | Reasonable interpretation not directly established | Use bounded interpretive language (`indicates`, `suggests`). |
| `untested` | Candidate mechanism, condition, method, or prediction | Keep visibly hypothetical or planned. |

## One argument, carried through the whole paper

Sections are rebuilt by scientific function with surgical restraint—never edited as disconnected prose blocks.

| Section | Weak default | Target move (v2.0 surgical craft) |
|---|---|---|
| Title & Abstract | Announce a method, cram 10+ metrics and defensive hashes | Crisp principle or tested relation; `<= 180` words (`<= 150` Nature), 2–3 contrast numbers, locked scope, zero engineering defense. |
| Introduction | Macro warm-up + generic literature gap | Zero throat-clearing; physical task definition in 2 sentences; expand acronyms; closed-loop diagnostic-to-intervention arc. |
| Related Work | Chronological author-by-author inventory | 3-pillar thematic taxonomy by assumptions/mechanisms, each ending in one scalpel sentence naming the structural difference. |
| Methods | Component walk-through and padded equations | Why before how; concise equations with immediate boundary-intuition sentences; split protocol names for training vs. inference regimes. |
| Results | Generic headers and table-cell narration | RQ-driven subheadings; finding → direct evidence → bounded interpretation → boundary; closed-loop re-measurement of the pathology. |
| Discussion & Conclusion | Repeat gains + generic caution | Return to the opening puzzle, evaluate surviving alternatives, state concrete operational limits, and summarize only verified scope. |

## Pre-registered experiments and reviewer-proof controls

Before scaling compute, lock a **Hypothesis–Experiment–Decision Matrix** (`HARD GO / PIVOT / HARD KILL`) and build validity controls into the first draft rather than waiting for rebuttal:

| Guardrail | Operational requirement |
|---|---|
| **Fail-Fast Cheap Gate** | Run the lowest-cost de-confounding probe first to kill brittle or residual hypotheses within hours. |
| **Data-Funnel Transparency** | Log removed count, retained `n`, and `%` of the raw population at every filtering step (Anti-Defensive-Bonsai check). |
| **Three Pre-Emptive Controls** | (1) Confounder-decoupling orthogonal arm (paired within-item deltas, no dual-variable metrics); (2) Structural Negative Control (`Delta ~ 0` where mechanism is inactive); (3) Selectivity / Complementarity Control (zero harm on clean inputs). |
| **Raw-Sample & Parser Audit** | The more astonishing a jump looks, the faster you suspect a bug or leak; inspect random and extreme raw inputs/outputs/parses after every core run. |
| **Protocol Naming & DUA Guardrail** | Never share one ambiguous name across source-only training vs. target-adaptive inference; never send DUA-restricted clinical/private data to non-ZDR external APIs. |

## Review that converges instead of circling

Deep revision uses fresh draft–review–revision cycles that evaluate **`Significance`** and **`Soundness`** separately, classify issues (`FATAL`, `MAJOR`, `MINOR`, `EXPRESSION`, `EXTERNAL-EVIDENCE`), and keep **Narrative**, **Submission**, and **Translation** verdicts independent. Iteration halts when two consecutive fresh passes find no unresolved fatal or major narrative defect, when Gate 0 flags a thin residual, or when further prose edits would only inflate caveats around missing evidence. For live reviews, `rebuttal-playbook.md` provides a crisp, numbered (`W1/Q1`), table-driven, non-defensive response workflow.

## Display the research; do not defend it

Final prose follows a display-first order with concrete physical/behavioral verbs instead of hollow abstract nouns:

```text
core finding -> direct evidence -> bounded interpretation -> necessary applicability boundary
```

Cleanup strips throat-clearing, bilingual AI-template sentence openers, promotional adjectives, engineering defenses in abstracts/introductions, and hedge stacks, while preserving exact scope locks, verb discipline (`prove` for math only; `significantly` only with a statistical test), and concrete boundaries.

## Bilingual academic writing

Chinese–English work preserves the source language as the semantic authority unless the user approves newer target-language claims. Translation preserves propositions, negation, comparisons, causal strength, analysis units, training-versus-inference assumptions, terminology, numbers, citations, symbols, and LaTeX commands, then runs a six-point red-line audit and a fresh back-check against the original source.

## What the Skill can do

| Route | Typical task | Primary output |
|---|---|---|
| `diagnose` | Run Gate 0 and test whether a problem is real | Significance vs. Soundness diagnosis and broken-link map |
| `idea-fusion` | Integrate reference papers with user notes | Provenance-controlled synthesis (`R/U/S/A`) and premise conflicts |
| `method-design` | Design or audit a method architecture | Component rationale, simpler alternatives, risks, and protocol boundaries |
| `experiment-design` | Pre-register falsification tests and controls | `HARD GO / PIVOT / HARD KILL` matrix, data funnel, and 3 pre-emptive controls |
| `section-rewrite` | Rebuild Abstract, Intro, Related Work, Methods, or Results | Complete surgical replacement text from a section blueprint |
| `full-paper` | Reconstruct a manuscript and converge via fresh reviews | Auditable writing package and converged display-first narrative |
| `review-only` | Simulate a strict, fair area-chair review | Location-specific report separating Significance and Soundness |
| `review-response` | Triage live reviews and draft a rebuttal | Numbered (`W1/Q1`) issue ledger and table-driven non-defensive rebuttal |
| `translate` | Translate or audit Chinese–English research text | Concrete, restrained target text plus bilingual fidelity audit |
| `code-latex` | Audit research code, raw parsers, figures, or LaTeX | Verified implementation, DUA/leakage audit, or file-level revision |

## Auditable long-form work & ecosystem

Short tasks keep maps internal. Long-form projects can create `research_writing_output/` and validate with backward-compatible v1 or strict v2 checks:

```bash
python skills/dialectical-paper-writing/scripts/validate_work_product.py \
  research_writing_output --route full --min-review-rounds 2 --strict-v2
```

Also supports `--route experiment`, `--route rebuttal`, and `--translation`. `dialectical-paper-writing` runs 100% standalone and pairs optionally with two open-source companion repositories:

| Companion repository | Role in the research workflow |
|---|---|
| **[XingXingYuoos/academic-visual-craft](https://github.com/XingXingYuoos/academic-visual-craft)** | Publication-grade statistical plots, scannable architecture diagrams (`<= 4` semantic colors), and `booktabs` LaTeX tables. |
| **[XingXingYuoos/paper-workbench](https://github.com/XingXingYuoos/paper-workbench)** | Structured LaTeX workspace, compilation/audit scripts, and numbered (`W1/Q1`) rebuttal management tooling. |

## Repository map

```text
.
├── README.md / README.zh-CN.md / CONTRIBUTING.md / LICENSE
├── .github/workflows/tests.yml
├── assets/
│   ├── social-preview.svg
│   └── social-preview.png
├── examples/
│   ├── README.md / prompts.md
│   └── 01_problem_diagnosis/ (input.md · analysis.md · output.md)
├── skills/dialectical-paper-writing/
│   ├── SKILL.md
│   ├── agents/openai.yaml
│   ├── references/
│   │   ├── scientific-taste-and-anti-goodhart.md  # v2.0 Gate 0, AI boundaries, taste
│   │   ├── dialectical-core.md
│   │   ├── evidence-and-experiments.md            # v2.0 decision matrix & 3 controls
│   │   ├── section-playbook.md                    # v2.0 surgical top-venue craft
│   │   ├── review-and-convergence.md              # v2.0 Significance vs Soundness
│   │   ├── rebuttal-playbook.md                   # v2.0 W1/Q1 table-driven rebuttal
│   │   ├── translation-and-language.md            # v2.0 concrete prose & 6-point audit
│   │   └── artifact-templates.md
│   └── scripts/validate_work_product.py
└── tests/
```

## Validation

```bash
python -m unittest discover -s tests -v
```

The test suite verifies Skill files, frontmatter, UI metadata, Markdown links, reference contents, public redaction hygiene, bilingual README parity, and v1/v2 work-product validation.

## Contributing

Read [CONTRIBUTING.md](CONTRIBUTING.md). A useful contribution changes observable agent behavior, respects Gate 0 and provenance boundaries, and avoids duplicating guidance owned by another reference.

## License

Released under the [MIT License](LICENSE).
