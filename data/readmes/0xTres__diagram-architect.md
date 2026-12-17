# Diagram Architect (`diagram-architect`)

[![Agent Skill](https://img.shields.io/badge/Agent%20Skill-SKILL.md-024176)](./SKILL.md)
[![Standards](https://img.shields.io/badge/Standards-C4%20%7C%20UML%202.5.1%20%7C%20ISO%205807%20%7C%20DFD%20%7C%20ERD%20%7C%20BPMN-0F766E)](./references/03-notation-standards.md)
[![Accessibility](https://img.shields.io/badge/Accessibility-WCAG%202.1%20AA%20%2B%20Okabe--Ito-D55E00)](./references/04-visual-design-and-accessibility.md)

A production-grade AI Agent Skill (`SKILL.md` standard — compatible with **Antigravity** and any `SKILL.md`-compatible coding/architecture agent) that enables AI agents to design, author, validate, auto-layout, and visually verify technical, software, engineering, academic, and business diagrams with maximum accuracy.

> **[اقرأ الدليل والشرح الكامل بالعربية ↓](#الشرح-بالعربية)**

---

## Core Engineering Verdict: Code vs. Image

Empirical AI diagramming research (*DiagramAgent*, *DiagrammerGPT*, *PaperBanana*, *FigureCode*) shows a decisive accuracy gap between paradigms:

| Paradigm | Topological Fidelity | Text & Label Accuracy | Spatial Routing | Incremental Edits | Verdict |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Diagram-as-Code + Auto-Layout (ELK / Sugiyama) + Vision Loop** | **Highest** (explicit nodes & edges) | **100% crisp** (vector typography & Unicode/Arabic) | **Optimal** (mathematical crossing minimization) | **1-line Git diffs** | **Use for 95%+ of diagrams** |
| **Raw Hand-Typed SVG / XML Coordinates** | Medium | Crisp, but easily clipped | Poor on >6 nodes (LLM coordinate errors) | Fragile | **Avoid** unless computed via constraint solver |
| **Text-to-Image Diffusion (T2I)** | Low (hallucinated edges) | Poor (garbled dense labels) | Unpredictable | Near zero | **Forbidden** for topologies; **Hybrid-only (~5%)** |

- **Hybrid Exception (~5% conceptual/editorial visuals)**: Generate a **textless** background illustration first, then overlay crisp vector shapes, arrows, and labels via SVG/`draw.io` code and verify visually.

---

## Task-Routed Multi-Engine Strategy

Instead of forcing one language onto every diagram, the skill routes each notation to its highest-accuracy engine:

| Diagram Type | Primary Engine | Secondary Engine | Why / Avoid Anti-Pattern |
| :--- | :--- | :--- | :--- |
| **System / Cloud Architecture & Hardware Blocks** | `draw.io` XML + `--layout elkLayered` | `D2` (`--layout=elk`) | Zero manual coordinate guessing (`x="0" y="0"`); clean orthogonal ELK routing |
| **C4 Model (Context / Container / Component / Deployment)** | `draw.io` XML + ELK **or** `Structurizr DSL` | `C4-PlantUML` / `D2` | Enforces `[Type/Tech]` + verb-labeled edges + boundary enclosures |
| **Formal DFD (Context, Level 0, Level 1+)** | `draw.io` XML (Gane-Sarson / Yourdon) | Constraint-Driven Python SVG | Never abuse Mermaid `flowchart` (lacks true open-sided data stores & balancing) |
| **UML Use Case** | `PlantUML` (`actor` + `usecase`) | `draw.io` XML | True stick figures outside boundary + ovals + exact `«include»`/`«extend»` directions |
| **UML Sequence** | `Mermaid` (`sequenceDiagram`) | `PlantUML` | Clean lifelines, activations, `alt`/`opt`/`loop` frames |
| **UML Class / Component / Deployment / Activity** | `PlantUML` | `draw.io` XML / `Mermaid` | Exact OMG UML 2.5.1 arrowheads (inheritance vs realization vs composition) |
| **UML State Machine** | `Mermaid` (`stateDiagram-v2`) | `PlantUML` | Explicit `event [guard] / action` transitions |
| **ERD (Crow's Foot / Physical SQL)** | `draw.io` XML (`ERmandOne`/`ERmany`) **or** `D2` (`sql_table`) | `Mermaid` (`erDiagram`) | Enforces PK/FK/UK and optionality glyphs (`\|\|`, `\|o`, `}\|`, `}o`) |
| **ISO 5807 Flowchart / BPMN 2.0** | `draw.io` XML + ELK | `Mermaid` (`flowchart`, ≤15 nodes) | Strict 1:1 shape semantics & labeled decision branches |
| **Gantt / Timeline / Git Graph** | `Mermaid` (`gantt` / `timeline` / `gitGraph`) | — | Native schedule & branch rendering |
| **Pure Dependency DAG / AST / Math Graph** | `Graphviz DOT` (`dot` / `neato`) | `Mermaid` | Mathematical layered / force-directed layouts |
| **Bespoke Academic / Pinout Grid Figures** | Constraint-Driven Python SVG | `draw.io` XML | 2-pass programmatic bounding-box & gutter calculation |

---

## The 5-Stage Closed-Loop Agent Workflow

1. **Stage 1 — Viewpoint Spec & Semantic IR (ISO/IEC/IEEE 42010)**: Define Stakeholder, Concern, Notation Standard, canonical Nodes/Boundaries/Verb-Labeled Edges, and enforce the **Cognitive Budget** (5–12 primary nodes ideal, hard cap 15–20 per view).
2. **Stage 2 — Toolchain Probe & Engine Selection**: Check locally installed binaries (`drawio`, `d2`, `plantuml`, `dot`, `mmdc`, `rsvg-convert`). If the optimal Primary Engine is missing, **proactively inform the user** which tool is best, give the exact install command, and ask whether to install it or proceed with the best installed fallback.
3. **Stage 3 — Standards-Compliant Authoring & Verified Visual Tokens**: Author clean diagram code using [design-tokens.json](./resources/design-tokens.json) (Okabe-Ito colorblind-safe palette, `≥4.5:1` / `≥3.0:1` WCAG contrast, redundant shape+dash+color encoding, `≥10px` font floor, `≥25–35%` whitespace).
4. **Stage 4 — Deterministic Compile, Auto-Layout & Static Lint**:
   - Validate source & exported SVG via [validate_diagram.py](./scripts/validate_diagram.py) (XML integrity, dangling edges, unbalanced blocks, font floor `<10px`, text overlaps, `viewBox` overflow, WCAG contrast).
   - Auto-layout & export PNG/SVG via [render_diagram.sh](./scripts/render_diagram.sh) (uses `drawio --normalize --layout elkLayered`, `d2 --layout=elk`, `plantuml`, `dot`, `mmdc`, or `rsvg-convert`).
5. **Stage 5 — Multimodal Vision Critique Loop (Max 3 Iterations)**: Visually inspect the rendered PNG against the **10-Point Vision Audit Rubric** ([06-visual-verification-rubric.md](./references/06-visual-verification-rubric.md)), fix any `P0`/`P1` defects, or decompose into hierarchical views if overcrowded.

---

## Authoritative References Encoded

- **Daniel L. Moody (2009, IEEE TSE)** — *The Physics of Notations* (9 principles & 4 semiotic anomalies)
- **Simon Brown** — *The C4 Model* (Context, Container, Component, Code, Dynamic, Deployment + ADRs)
- **ISO/IEC/IEEE 42010** — Architecture Viewpoints, Views, Stakeholder Concerns & Cross-View Correspondences
- **Helen C. Purchase & Sugiyama et al.** — Empirical Graph Drawing Aesthetics (crossings, bends, symmetry) & Layered Sugiyama/ELK Layout
- **Edward R. Tufte, Colin Ware & Tamara Munzner** — Data-Ink Ratio, Chartjunk elimination, Gestalt Laws, Pre-Attentive Channels, *No Unjustified 3D*
- **Formal Notation Standards** — OMG UML 2.5.1, ISO 5807, Yourdon-DeMarco & Gane-Sarson DFD, Crow's Foot ERD, BPMN 2.0, AWS/GCP/Azure Architecture Guidelines
- **Color & Accessibility** — Okabe-Ito Color Universal Design (CUD), WCAG 2.1 AA/AAA (`4.5:1` / `3.0:1`), Redundant Encoding
- **AI Diagram Research** — *DiagramAgent* (CVPR), *DiagrammerGPT* (COLM), *PaperBanana*, *FigureCode*

---

## Repository Structure

```text
diagram-architect/
├── SKILL.md                                  # Agent entrypoint & 5-stage operational workflow
├── README.md                                 # Bilingual documentation & installation guide
├── .gitignore
├── references/
│   ├── 01-theoretical-foundations.md         # Synthesis of global theory, standards & AI research
│   ├── 02-code-vs-image-and-engines.md       # Code vs. Image matrix, engine routing & install guide
│   ├── 03-notation-standards.md              # Strict invariants for C4, UML 2.5.1, ISO 5807, DFD, ERD, BPMN
│   ├── 04-visual-design-and-accessibility.md # Okabe-Ito palette, WCAG contrast, typography & Arabic/RTL
│   ├── 05-engine-playbooks.md                # Templates & CLI flags (draw.io ELK, D2, PlantUML, Mermaid, DOT, Python SVG)
│   └── 06-visual-verification-rubric.md      # 10-point Vision Audit Rubric & P0/P1/P2 fix playbook
├── resources/
│   └── design-tokens.json                    # Mathematically audited WCAG & CVD-safe color/layout tokens
├── scripts/
│   ├── check_palette_contrast.py             # WCAG 2.1 ratio + Protanopia/Deuteranopia/Tritanopia CVD simulator
│   ├── validate_diagram.py                   # Static validator for .drawio, .svg, and .mmd files
│   └── render_diagram.sh                     # Unified renderer & ELK auto-layout runner
└── examples/
    ├── 01-c4-container.drawio                # Zero-coordinate C4 Container XML ready for ELK auto-layout
    ├── 02-sequence-auth.mmd                  # Standards-compliant Mermaid UML sequence diagram
    ├── 03-architecture-elk.d2                # D2 architecture + SQL ERD example
    └── 04-usecase-uml.puml                   # Strict PlantUML UML 2.5.1 Use Case diagram
```

---

## Installation & Quickstart

### 1. Install the Skill for Your AI Agent

**Global installation (available across all projects in Antigravity / `~/.gemini/config`):**
```bash
mkdir -p ~/.gemini/config/skills
git clone https://github.com/0xTres/diagram-architect.git ~/.gemini/config/skills/diagram-architect
```

**Workspace-only installation (for a single repository):**
```bash
mkdir -p .agents/skills
git clone https://github.com/0xTres/diagram-architect.git .agents/skills/diagram-architect
```

### 2. Install Recommended Local Diagram Engines

- **Arch / CachyOS** *(Core Triad + Mermaid CLI)*:
  ```bash
  sudo pacman -S d2 plantuml graphviz mermaid-cli
  ```
  *(Plus `draw.io` Desktop on `PATH` for `.drawio` XML + ELK auto-layout.)*
- **Debian / Ubuntu**:
  ```bash
  sudo apt install plantuml graphviz librsvg2-bin
  curl -fsSL https://d2lang.com/install.sh | sh -s --
  npm install -g @mermaid-js/mermaid-cli
  ```
- **macOS (Homebrew)**:
  ```bash
  brew install d2 plantuml graphviz mermaid-cli librsvg
  brew install --cask drawio
  ```

### 3. Run the Included Scripts

```bash
# Audit color tokens for WCAG 2.1 contrast & colorblind (CVD) separability
python3 ./scripts/check_palette_contrast.py ./resources/design-tokens.json

# Validate diagram structure, syntax, typography, overlaps & contrast
python3 ./scripts/validate_diagram.py ./examples/01-c4-container.drawio --strict
python3 ./scripts/validate_diagram.py ./examples/02-sequence-auth.mmd --strict

# Apply ELK auto-layout and export to SVG + PNG
./scripts/render_diagram.sh ./examples/01-c4-container.drawio \
  --format both \
  --layout '[{"layout":"elkLayered","config":{"elk.direction":"RIGHT","elk.hierarchyHandling":"INCLUDE_CHILDREN","elk.spacing.nodeNode":40,"elk.layered.spacing.nodeNodeBetweenLayers":58,"elk.layered.spacing.edgeNodeBetweenLayers":24,"elk.padding":"[top=48,left=24,bottom=24,right=24]"}}]'
```

---

## الشرح بالعربية

حزمة **`diagram-architect`** هي **Agent Skill** احترافية تجعل وكيل الذكاء الاصطناعي (AI Agent) يصمم ويرسم المخططات الهندسية والتقنية والأكاديمية بأعلى دقة ممكنة وفق أهم المراجع العلمية والهندسية العالمية، مع فحص آلي وبصري قبل التسليم.

### 1. الخلاصة الهندسية: الكود أم الصورة؟ وأي محرك هو الأدق؟

- **في 95%+ من الحالات (المخططات الهندسية والبرمجية والأكاديمية)**: **Diagram-as-Code + محرك تخطيط حتمي (ELK / Sugiyama) + حلقة تحقق بصري** هو الأسلوب الأدق عالمياً:
  - توليد الصور بالذكاء الاصطناعي (Diffusion/T2I) يفشل في الوصلات الدقيقة ويشوّه النصوص ولا يقبل التعديل الجزئي.
  - كتابة إحداثيات SVG/XML يدوياً من الـ LLM تؤدي غالباً إلى تداخل الصناديق أو قص النصوص.
  - الاستثناء الوحيد (~5%): المخططات الفنية المفاهيمية باستخدام **النمط الهجين** (صورة خلفية بدون نصوص + نصوص وأسهم Vector نظيفة فوقها).
- **التوجيه الذكي للمحرك حسب نوع المخطط**:
  - **`draw.io` (`mxGraph` XML + `--normalize --layout elkLayered`)**: المحرك الشامل الأفضل لـ **C4** والمعمارية و**DFD الرسمي (Gane-Sarson / Yourdon)** و**Crow's Foot ERD** و**ISO 5807** و**BPMN 2.0** — يكتب الوكيل البنية الدلالية فقط (`x="0" y="0"`) ويتولى **ELK** حساب المواقع وتوجيه الأسهم تلقائياً.
  - **`D2` (`--layout=elk`)**: أفضل لغة نصية خالصة لمعمارية الأنظمة والسحابة و`sql_table` ERD مع مخرجات نظيفة لـ Git.
  - **`PlantUML`**: الأدق لمعيار **OMG UML 2.5.1** الصارم (`Use Case`, `Class`, `Activity`, `Component`, `Deployment`).
  - **`Mermaid`**: الأعلى موثوقية وتكاملاً مع Markdown لـ `sequenceDiagram` و`stateDiagram-v2` و`gantt` والمخططات الصغيرة (≤15 عقدة).
  - **`Graphviz DOT` / `Constraint-Driven Python SVG`**: لرسوم التبعيات الرياضية (DAGs/ASTs) أو الأشكال الهندسية الشبكية المحسوبة برمجياً.

### 2. كيف يعمل الوكيل مع هذه الـ Skill؟ (5 مراحل إلزامية)
1. **التخطيط الدلالي (IR) وتحديد زاوية النظر (`ISO/IEC/IEEE 42010`)**: تحديد الجمهور، المعيار، العقد، الحدود، والالتزام بميزانية إدراكية (5–12 عقدة مثالية، حد أقصى 15–20 في اللوحة الواحدة).
2. **فحص الأدوات المثبتة والتوصية الاستباقية**: يفحص الـ Agent الأدوات المتاحة؛ وإذا كانت الأداة المثلى للمخطط غير مثبتة، لا يكتفي ببديل أضعف بصمت بل يخبرك بالأداة الأنسب وأمر تثبيتها ويسألك أولاً.
3. **التأليف وفق المعايير والتوكنز**: تطبيق قواعد الترميز الدقيقة مع لوحة **Okabe-Ito** الآمنة لعمى الألوان وتباين **WCAG 2.1** (`4.5:1` للنصوص و`3.0:1` للخطوط) والترميز المزدوج، مع دعم العربية RTL.
4. **التصيير التلقائي والفحص الثابت**: تشغيل [validate_diagram.py](./scripts/validate_diagram.py) و[render_diagram.sh](./scripts/render_diagram.sh) وفحص التباين عبر [check_palette_contrast.py](./scripts/check_palette_contrast.py).
5. **حلقة التحقق البصري المغلقة (حتى 3 دورات)**: يفتح الوكيل الصورة المصدّرة PNG ويفحصها وفق قائمة التحقق ذات الـ 10 نقاط قبل التسليم.

### 3. التفعيل السريع
لتثبيت الـ Skill عالمياً في Antigravity:
```bash
mkdir -p ~/.gemini/config/skills
git clone https://github.com/0xTres/diagram-architect.git ~/.gemini/config/skills/diagram-architect
```
ولفحص ملفاتك وتشغيل التصيير يدوياً:
```bash
python3 ./scripts/check_palette_contrast.py ./resources/design-tokens.json
python3 ./scripts/validate_diagram.py ./examples/01-c4-container.drawio --strict
./scripts/render_diagram.sh ./examples/01-c4-container.drawio --format both --layout horizontalFlow
```
