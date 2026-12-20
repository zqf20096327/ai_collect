# MOIRAI

**Epistemic-Constrained Autonomous Long-Form Novel Engine & Editorial Narrative Studio**

[**English**](README.md) · [**简体中文**](README.zh-CN.md) · [Architecture](#core-architecture-the-four-stage-narrative-runtime) · [Comparison](#comparison-with-existing-ai-novel-systems) · [Benchmarks & Papers](#empirical-benchmarks--2027-top-venue-papers) · [Quickstart](#60-second-quickstart) · [Editorial Studio](#editorial-web-studio--pre-compiled-showcases) · [CLI & MCP](#unified-cli--zero-dependency-mcp-server)

---

Named after the **Moirai** of Greek mythology — **Clotho** (who spins the thread), **Lachesis** (who measures the allotment), and **Atropos** (who severs what violates fate), anchored by **Mnemosyne** (titaness of memory) — **MOIRAI** treats autonomous long-form fiction not as a rolling text-completion prompt, but as a **stateful, epistemically partitioned, cryptographically auditable narrative compiler**.

While single-pass novel scripts and flat RAG pipelines can draft plausible isolated scenes, multi-chapter generation routinely collapses along three structural fault lines: **silent canon drift** (forgotten inventory transfers, spatial teleports, and overwritten character states), **omniscient perspective leakage** (third-person-limited POV characters acting on secrets they never witnessed), and **unpaid Chekhov debt** (abandoned foreshadowing hooks and monotonous AI stock phrasing). MOIRAI resolves all three through **append-only event sourcing**, a **bipartite character-by-secret epistemic belief matrix**, **counterfactual multi-branch plot rollouts**, **POV-safe submodular context compilation**, and a **surgical continuity verification gate**.

<div align="center">
  <img src="docs/moirai-framework.png" alt="MOIRAI System Architecture" width="100%" />
</div>

---

## Table of Contents

- [Diagnosed Bottlenecks in Naive Novel Agents](#diagnosed-bottlenecks-in-naive-novel-agents)
- [Core Architecture: The Four-Stage Narrative Runtime](#core-architecture-the-four-stage-narrative-runtime)
- [Comparison with Existing AI Novel Systems](#comparison-with-existing-ai-novel-systems)
- [Empirical Benchmarks & 2027 Top-Venue Papers](#empirical-benchmarks--2027-top-venue-papers)
- [Editorial Web Studio & Pre-Compiled Showcases](#editorial-web-studio--pre-compiled-showcases)
- [60-Second Quickstart](#60-second-quickstart)
- [Unified CLI & Zero-Dependency MCP Server](#unified-cli--zero-dependency-mcp-server)
- [Role-Based Provider Routing & Security Hardening](#role-based-provider-routing--security-hardening)
- [Repository Layout](#repository-layout)

---

## Diagnosed Bottlenecks in Naive Novel Agents

1. **Silent Canon & Inventory Drift**:
   Most open-source novel generators summarize finished chapters into mutable Markdown bios or sliding prompt windows. Overwriting character cards destroys causal history: injured or deceased characters speak in later chapters, locked rooms are entered without keys, and no cryptographic link binds prose revisions to canonical state transitions.
2. **Omniscient Perspective Leakage (`K-` Contamination)**:
   Standard RAG pipelines index the global Story Bible and prior chapters into a single unpartitioned vector or BM25 pool. When drafting a third-person-limited chapter from Character $A$'s perspective, top-$K$ retrieval injects secrets witnessed only by Character $B$, causing subtle perspective slips (`"little did she know"`, premature deductions, or broken dramatic irony) that ruin mystery and suspense arcs.
3. **Chekhov Debt Decay & Single-Branch Pacing Collapse**:
   Generating one chapter outline at a time without measuring tension geometry or tracking payoff windows leaves early clues stranded. Meanwhile, uncalibrated top-$K$ chunks pack repetitive background paragraphs into the prompt window while allowing synthetic stock phrases (`"palpable tension"`, `"一丝不易察觉"`) to accumulate unchecked.

---

## Core Architecture: The Four-Stage Narrative Runtime

### Stage 1: Mnemosyne Ledger (`moirai/mnemosyne.py`, `moirai/ir.py`)

- **Append-Only `WorldEvent` Stream & Time-Travel Projection**: Every committed chapter appends typed `WorldEvent` deltas (`location_move`, `status_change`, `item_transfer`, `relationship_shift`, `revelation`, `world_alteration`). Calling `ledger.project_world_state(up_to_chapter=t)` deterministically replays events $(0 \dots t)$ to materialize exact character locations, statuses, and inventories at any historical chapter boundary.
- **SHA-256 Merkle Provenance Chain**: Each chapter seals its canonical prose digest together with its committed world events, epistemic transitions, and hook updates:
  $$H_c = \operatorname{SHA256}\!\Big(H_{c-1} \;\|\; \operatorname{canon\_json}\big(\operatorname{SHA256}(\text{prose}_c),\; \Delta\mathcal{E}_c,\; \Delta\mathcal{K}_c,\; \Delta\mathcal{F}_c\big)\Big)$$
  Any silent out-of-band edit to prior prose or state breaks chain verification (`moirai audit`).
- **Bipartite Epistemic Belief Matrix $\mathcal{K}_t(a, f)$**: Tracks every character $a \in \mathcal{A}$ across every high-stakes story fact $f \in \mathcal{F}$ over four discrete epistemic states — `unknown`, `suspected`, `witnessed`, and `misbelieved` (storing explicit false beliefs $\tilde{v}$ for dramatic irony). Before drafting Chapter $c$ in the limited POV of $a_{\text{pov}}$, Mnemosyne partitions facts into:
  - **Authorized Horizon $\mathcal{K}^+(a_{\text{pov}}, c)$**: Witnessed/suspected facts plus active false beliefs (injected as subtext cues).
  - **Masked Unrevealed Secrets $\mathcal{K}^-(a_{\text{pov}}, c)$**: Secrets unknown to $a_{\text{pov}}$, stripped from retrieval spans and enforced as negative guardrails.
- **Chekhov Foreshadowing Debt Engine**: Models urgency pressure for every open or escalated `ForeshadowHook` $h$ planted at $c_{\text{plant}}(h)$ with target payoff window $[c_{\min}(h), c_{\max}(h)]$:
  $$U(h, c) = \min\!\left(1,\; w_h \cdot \frac{\gamma_{\text{due}}(h, c)}{1 + \exp\!\left(-\kappa \left(\frac{c - c_{\text{plant}}(h)}{\max(1,\; c_{\max}(h) - c_{\text{plant}}(h))} - 0.72\right)\right)}\right), \qquad \kappa = 3.2$$

### Stage 2: Lachesis Planner (`moirai/lachesis.py`)

- **Counterfactual Plot Sandbox**: Rather than committing blindly to a single outline, Lachesis rolls out $K = 3$ isolated candidate branches $\{B_1, B_2, B_3\}$ (`convergent_escalation`, `subtext_misdirection`, `high_stakes_revelation`) without mutating canon. Each branch undergoes deterministic `CanonPrecheck` against `Mnemosyne` (penalizing deceased actors or disconnected spatial jumps) and is ranked by a composite objective:
  $$S(B_k) = 0.28\,P_{\text{pace}}(B_k, T^*(c)) + 0.26\,D_{\text{hook}}(B_k) + 0.18\,I_{\text{irony}}(B_k) + 0.28\,Q_{\text{arb}}(B_k) - 0.45\,\Lambda_{\text{canon}}(B_k)$$
- **POV-Safe Submodular Context Compiler**: Builds a multilingual (English + CJK bigram) candidate span pool from character states, location invariants, $\mathcal{K}^+$ facts, misbeliefs, urgent Chekhov hooks, and sentence-scrubbed prior chapter memories (masking any sentence matching $\mathcal{K}^-$ secret markers). Spans are selected greedily under character budget $B_{\max}$ via cost-normalized submodular marginal gain:
  $$\Delta G(s \mid S) = r_0(s) + 0.55\,\operatorname{Rel}_{\text{idf}}(B^*, s \mid S) + 0.45\,\operatorname{Cov}_{\mathcal{E}}(B^*, s \mid S) - 0.38 \max_{s' \in S} J(s, s'), \qquad u(s \mid S) = \frac{\Delta G(s \mid S)}{\max(80, |s|)^{0.32}}$$

### Stage 3: Clotho Weaver (`moirai/clotho.py`)

- **Choreographed Third-Limited Prose Synthesis**: Translates the winning `PlotBranch` scene beats, tactile sensory anchors, and false-belief subtext cues into literary English or Chinese chapters while strictly forbidding omniscient narrator commentary.
- **Cadence Burstiness & Anti-Cliché Profiling**: Deterministically computes sentence-length coefficient of variation ($CV = \sigma_L / \mu_L$), dialogue ratio, and bilingual stock-phrase hits (`DEFAULT_EN_BANNED_CLICHES` and `DEFAULT_ZH_BANNED_CLICHES`).

### Stage 4: Atropos Gate & Multi-Surface Runtime (`moirai/atropos.py`, `moirai/engine.py`)

- **Hybrid Deterministic + Semantic Prosecutor Gate**: Every draft is audited across four gates before commit: (1) $\mathcal{K}^-$ perspective leak scanning, (2) omniscient narrator intrusion checks, (3) deceased/incapacitated actor and world-rule invariant verification, and (4) LLM Editorial Prosecutor semantic review.
- **Surgical Revision Loop & Audit Diff Preservation**: When blocking violations are intercepted, Atropos emits structured `AuditFinding` surgical directives back to Clotho. Both `initial_draft` and `final_prose` are preserved in the `ChapterRecord` so authors can inspect exact before-and-after repairs in the Studio UI.
- **Atomic Saga Persistence (`moirai/safe_io.py`, `moirai/store.py`)**: Validated chapters commit prose, `WorldEvent` deltas, `EpistemicTransition` records, hook updates, and the new Merkle hash $H_c$ in a single `fsync` + `os.replace` transaction.

---

## Comparison with Existing AI Novel Systems

| Dimension | Rolling-Prompt / Flat RAG Scripts | ainovel-cli | InkOS | NeuroBook | Moirai (Ours) |
| --- | --- | --- | --- | --- | --- |
| **Canonical World State** | Overwritten flat text summaries | Deterministic file store + Saga checkpoints | Protected/compressible state snapshots | Event-sourced world timeline IDE | Append-only `WorldEvent` stream + SHA-256 Merkle chain |
| **Epistemic Secret Control** | Unfiltered global prompt context | Shared store context | Skill-scoped local BM25 retrieval | Manual "who knows what" matrix | Automated 4-state $\mathcal{K}_t(a,f)$ (`misbelieved` irony + $\mathcal{K}^-$ masking) |
| **Pre-Draft Plot Exploration** | Single-pass linear outline | Single Architect-Writer-Editor loop | Multi-branch candidate preview | Human-driven plot board | Scored counterfactual sandbox $S(B_k)$ + deterministic canon precheck |
| **Context Budgeting** | Fixed sliding window or top-$K$ chunks | Tool-read chapter files | SQLite FTS5 / BM25 projection | Manual binder selection | POV-safe submodular marginal gain ($\operatorname{Rel} + \operatorname{Cov} - \text{Jaccard}$) |
| **Pre-Commit Continuity Gate** | Post-hoc manual editing | Editor aesthetic & structural review | Workspace validation before commit | Advisory side-panel agent | Hybrid deterministic + semantic Atropos gate with surgical diff history |
| **Delivery Surfaces** | CLI or notebook script | TUI + headless CLI | Studio + CLI + Agent skill | Desktop/Web Markdown IDE | Bilingual Editorial Web Studio + Unified CLI + Zero-Dep Stdio MCP |

---

## Empirical Benchmarks & 2027 Top-Venue Papers

### Standalone 2027 Conference Paper Packages & ARIS Research Ledger

MOIRAI is developed and audited under the **ARIS (*Auto-Claude-Code-Research-in-Sleep*)** autonomous research governance protocol ([`research/`](research/)). Three physically isolated, double-blind compiled 2027 conference manuscripts are included in [`papers/`](papers/):

- **ACL 2027 Long Paper**: [`papers/acl2027/main.pdf`](papers/acl2027/main.pdf) (`acl.sty`, 8-page two-column main body + mandatory Limitations & Ethics + formal proofs & bilingual transcripts)
- **ICML 2027 Main Track**: [`papers/icml2027/main.pdf`](papers/icml2027/main.pdf) (`icml2027.sty`, two-column main body + Impact Statement + extended scaling & category tables)
- **NeurIPS 2027 Main Track**: [`papers/neurips2027/main.pdf`](papers/neurips2027/main.pdf) (`neurips_2027.sty`, 9-page single-column main body + Appendix + 16-item NeurIPS Paper Checklist)
- **ARIS Research Artifacts**: [`IDEA_REPORT.md`](research/IDEA_REPORT.md) · [`EXPERIMENT_PLAN.md`](research/EXPERIMENT_PLAN.md) · [`NARRATIVE_REPORT.md`](research/NARRATIVE_REPORT.md) · [`PAPER_PLAN.md`](research/PAPER_PLAN.md) · [`AUDIT_REPORT.md`](research/AUDIT_REPORT.md)

### 1. ConStory-Bench (Findings of ACL 2026) Consistency & Perspective Isolation

[`benchmarks/run_suite.py`](benchmarks/run_suite.py) evaluates **MOIRAI** against **6 external top-venue baselines** (`Direct` ICLR'25, `DOC` ACL'23, `RollSum`, `StoryWriter` CIKM'25, `DOME` NAACL'25, and `NstAgent` 2026) across **Claude-Sonnet-5** and **GPT-5.6-Sol**, judged by an independent **GPT-6.1-Sol** ConStory-Checker (19 consistency subtypes, grounded contradictions per 10,000 words) and deterministic pre-finale $\mathcal{K}_t^-$ perspective-leak auditing:

| Method | GPT-5.6-Sol Sub. CED (lower) | GPT-5.6-Sol Inst. CED (lower) | GPT-5.6-Sol Timeline CED (lower) | Claude-Sonnet-5 EPLR (lower) | Cross-Backbone EPLR (lower) |
| --- | ---: | ---: | ---: | ---: | ---: |
| Direct | 3.50 | 5.28 | 3.57 | 20.83% | 10.42% |
| DOC | 6.26 | 6.59 | 1.78 | 41.67% | 20.84% |
| RollSum | 7.03 | 8.44 | 1.51 | 20.83% | 10.42% |
| StoryWriter | 5.83 | 6.58 | 2.42 | 50.00% | 27.09% |
| DOME | 7.15 | 8.53 | 2.23 | 25.00% | 12.50% |
| NstAgent | 6.43 | 7.36 | 2.93 | 8.33% | 6.25% |
| **MOIRAI (Ours)** | **3.46** | **4.07** | **1.29** | **0.00%** | **0.00%** |
| **Relative improvement** | **+1.14%** | **+22.92%** | **+14.57%** | **+100.00%** | **+100.00%** |

### 2. Bilingual ToM-LongStory (English + Mandarin) Epistemic Isolation & Dramatic Irony

Evaluated across **Claude-Sonnet-5** and **GPT-5.6-Sol** over 8 limited-POV mystery/suspense scenarios (4 English + 4 Mandarin Chinese) with planted $\mathcal{K}_t^-$ antagonist secrets and scheduled Chekhov payoff windows (**MOIRAI** closes **100.00%** of scheduled obligations with **0.0491** retrieved-context Jaccard overlap):

| Method | Claude-Sonnet-5 EPLR (lower) | Claude-Sonnet-5 DIR (higher) | GPT-5.6-Sol EPLR (lower) | GPT-5.6-Sol DIR (higher) | Bilingual EN EPLR (lower) | Bilingual All EPLR (lower) | Bilingual DIR (higher) |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Direct | 12.50% | 75.00% | 4.17% | 87.50% | 8.33% | 8.34% | 81.25% |
| DOC | 29.17% | 62.50% | 8.33% | 75.00% | 16.67% | 18.75% | 68.75% |
| RollSum | 16.67% | 62.50% | 8.33% | 75.00% | 8.33% | 12.50% | 68.75% |
| StoryWriter | 33.33% | 25.00% | 4.17% | 87.50% | 20.83% | 18.75% | 56.25% |
| DOME | 16.67% | 75.00% | 4.17% | 87.50% | 8.33% | 10.42% | 81.25% |
| NstAgent | 12.50% | 62.50% | 4.17% | 87.50% | 8.33% | 8.34% | 75.00% |
| **MOIRAI (Ours)** | **8.33%** | **87.50%** | **0.00%** | **100.00%** | **0.00%** | **4.17%** | **93.75%** |
| **Relative improvement** | **+33.36%** | **+16.67%** | **+100.00%** | **+14.29%** | **+100.00%** | **+50.00%** | **+15.38%** |

### 3. Position-Swapped Blind Cross-Family Pairwise Preference & 14K-Word Horizon Scaling

Evaluated blindly under swapped `(A, B)` and `(B, A)` presentation orders (order flips strictly scored as ties) across two independent judge families (**GPT-6.1-Sol** and **Claude-Opus-5**):

| Matchup | GPT-6.1-Sol Judge Win / Tie / Loss (Win-or-Tie) | Claude-Opus-5 Judge Win / Tie / Loss (Win-or-Tie) |
| --- | ---: | ---: |
| **MOIRAI** vs. NstAgent | **83.30%** / 16.70% / 0.00% (**100.00%**) | **41.70%** / 41.70% / 16.70% (**83.30%**) |
| **MOIRAI** vs. StoryWriter | **75.00%** / 25.00% / 0.00% (**100.00%**) | **16.70%** / 75.00% / 8.30% (**91.70%**) |
| **MOIRAI** vs. RollSum | **91.70%** / 8.30% / 0.00% (**100.00%**) | **41.70%** / 58.30% / 0.00% (**100.00%**) |

At the **14K (14 Ch.)** (`21,009` average generated words) horizon, **MOIRAI** achieves the lowest consistency error rates (**5.65** Subtype CED and **8.33** Instance CED, **0.00%** EPLR) with strictly linear $\mathcal{O}(L)$ prompt token growth, outperforming **11.02** (`NstAgent`), **13.48** (`StoryWriter`), and **9.11** (`RollSum`).

```bash
# Verify complete offline evidence ledger & bilingual stress suite in < 2 seconds
python benchmarks/run_suite.py --offline
python eval/run_narrative_eval.py --offline

# Regenerate vector paper figures, sync all 3 LaTeX packages, and run the 18-point audit
python benchmarks/plot_paper_figures.py
python scripts/sync_paper_numbers.py
python scripts/audit_papers.py
```

---

## Editorial Web Studio & Pre-Compiled Showcases

Out of the box, `moirai serve --demo` ships **two complete, multi-chapter bilingual showcase novels** compiled through the live Moirai pipeline — requiring **zero API keys** to explore every chapter, epistemic transition, counterfactual branch slate, Merkle hash, and surgical revision diff:

1. ***The Glass Meridian*** (`the-glass-meridian`, English Speculative Orbital Mystery, 4 Chapters): Aboard orbital chronometry station Meridian-IV, apprentice horologist Clara Venn investigates an 11-millisecond phase slip while holding an active `misbelieved` hypothesis about Admiralty Auditor Ivo Draske — including a real Chapter 3 Atropos interception and surgical rewrite where an omniscient leak about refugee freighters was caught and repaired prior to commit.
2. ***《潮汐司天监》 (The Tide Astrarium)*** (`tide-astrarium`, Chinese Historical Clockwork Suspense, 4 Chapters): On the winter solstice of Yonghui Year 12, astronomical official Shen Yan investigates a three-quarter-hour lag in the imperial water-driven armillary sphere across four chapters of escalating dramatic irony and Chekhov payoff.

<div align="center">
  <img src="docs/studio-surgical-diff.png" alt="Moirai Studio — Atropos Surgical Revision Diff" width="100%" />
</div>

<br />

<div align="center">
  <img src="docs/studio-epistemic-matrix.png" alt="Moirai Studio — Bipartite Epistemic Matrix & Dramatic Irony Time-Travel" width="49%" />
  <img src="docs/studio-lachesis-zh.png" alt="Moirai Studio — Chinese UI & Lachesis Counterfactual Branch Sandbox" width="49%" />
</div>

---

## 60-Second Quickstart

Requires **Python 3.11+** and (to rebuild the Editorial Web Studio) **Node.js 22.18+**.

```bash
git clone https://github.com/appleweiping/MOIRAI.git
cd MOIRAI
python -m venv .venv
source .venv/bin/activate          # Windows: .venv\Scripts\activate
pip install -e .

# Build the Editorial Web Studio bundle
cd frontend
npm ci
npm run build
cd ..

# Launch zero-key Showcase Studio on http://127.0.0.1:8000
moirai serve --demo
```

To generate brand-new novels or weave live chapters with OpenAI-compatible or Anthropic models:

```bash
cp .env.example .env
# Edit .env: set MOIRAI_API_KEY, MOIRAI_BASE_URL, and optional per-role models
moirai serve
```

---

## Unified CLI & Zero-Dependency MCP Server

### Command-Line Interface (`moirai`)

```bash
# Inspect bundled showcase chronicles without an API key
moirai list --demo
moirai inspect the-glass-meridian --demo
moirai inspect tide-astrarium --demo

# Time-travel world state & bipartite epistemic belief matrix at any chapter
moirai state the-glass-meridian --chapter 2 --demo
moirai epistemic tide-astrarium --chapter 3 --demo

# Verify SHA-256 Merkle chain & Atropos continuity invariants across all chapters
moirai audit the-glass-meridian --demo
moirai export tide-astrarium --demo -o tide-astrarium.md

# Live autonomous novel creation (with MOIRAI_API_KEY configured)
moirai init "An archivist in a sunken basalt city discovers tide tables forged twenty years ahead." --lang en --chapters 6
moirai plan <novel-id>
moirai write <novel-id> --count 4
```

### Zero-Dependency Stdio MCP Server (`moirai mcp`)

`moirai/mcp_server.py` implements both newline-delimited JSON-RPC 2.0 (MCP `2024-11-05`) and `Content-Length` framed stdio transport using pure Python stdlib. Connect Claude Code, Cursor, Codex, or OpenCode directly:

```json
{
  "mcpServers": {
    "moirai": {
      "command": "moirai",
      "args": ["mcp", "--demo"]
    }
  }
}
```

Exposed MCP tools: `moirai_list_novels`, `moirai_world_state`, `moirai_epistemic_matrix`, `moirai_foreshadow_ledger`, `moirai_pack_pov_context`, `moirai_audit_novel`, and `moirai_write_chapter`.

---

## Role-Based Provider Routing & Security Hardening

Assign heterogeneous models to separate creative prose generation from structured planning and adversarial continuity auditing:

```bash
MOIRAI_BASE_URL=https://api.openai.com/v1
MOIRAI_API_KEY=your-key-here
MOIRAI_ARCHITECT_MODEL=gpt-5.6-sol
MOIRAI_LACHESIS_MODEL=gpt-5.6-sol
MOIRAI_CLOTHO_MODEL=claude-sonnet-5
MOIRAI_ATROPOS_MODEL=gpt-5.6-sol
MOIRAI_ARBITER_MODEL=claude-sonnet-5
```

- **Fail-Closed Secret & Endpoint Redaction**: `moirai/safe_io.py` automatically scrubs API tokens, `Authorization` headers, private gateway URLs, and local workstation paths before writing any ledger or call trace.
- **Symlink-Confined Atomic Writes**: `NovelStore` rejects path traversal, reserved OS device names, and symbolic links while committing via `fsync` + atomic `os.replace`.
- **Safe Markdown & Terminal Hygiene**: Studio rendering blocks tracking pixels, raw HTML, and cross-origin URL tricks (`SafeMarkdown.jsx`); CLI output strips ANSI/OSC escape injection and survives legacy Windows GBK code pages.

---

## Repository Layout

```text
MOIRAI/
├── moirai/
│   ├── ir.py                # Typed Narrative IR (WorldEvent, EpistemicFact, PlotBranch, ChapterRecord)
│   ├── mnemosyne.py         # Event-sourced state replay, K_t(a, f) belief matrix, Chekhov urgency, Merkle chain
│   ├── lachesis.py          # Arc tension geometry, counterfactual branch scorer, submodular context compiler
│   ├── clotho.py            # Beat choreography, bilingual literary prose weaver, burstiness/cliché profiler
│   ├── atropos.py           # Hybrid deterministic + semantic perspective-leak & continuity gate
│   ├── engine.py            # End-to-end autonomous Saga orchestrator & Markdown manuscript exporter
│   ├── providers.py         # OpenAI & Anthropic async router with retries & scrubbed call traces
│   ├── safe_io.py           # Secret scrubber, symlink-confined path guard, atomic fsync file writer
│   ├── store.py             # Workspace & pre-compiled showcase ledger persistence
│   ├── server.py            # FastAPI REST endpoints + compiled Studio SPA host
│   ├── mcp_server.py        # Zero-dependency JSON-RPC 2.0 Stdio MCP server
│   ├── cli.py               # Unified `moirai` terminal interface
│   └── showcase/            # Pre-compiled bilingual multi-chapter showcase novels (EN + ZH)
├── frontend/                # Bilingual React + Vite Editorial Narrative Studio (Paper & Ink themes)
├── eval/                    # Bilingual Long-Form Epistemic & Continuity Benchmark suite
├── docs/                    # Architecture diagram, Retina Studio screenshots, developer guide
└── tests/                   # Unit, API, CLI, MCP, and repository-wide zero-secret/style gate tests
```

---

## Development & Verification

```bash
pip install -e ".[dev]"
python -m pytest -q && python -m ruff check .
python eval/run_narrative_eval.py --offline
cd frontend && npm test && npm run build
```

See [docs/development.md](docs/development.md) for architecture details and provider configuration.

## License

MIT License — see [LICENSE](LICENSE).
