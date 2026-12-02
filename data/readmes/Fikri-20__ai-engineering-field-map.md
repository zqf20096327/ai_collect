# AI Atlas

> **علم ينتفع به، أحتسبه في ميزان حسنات أمي** — اللهم ارحم أمل عبدالرازق واغفر لها، وعافها واعفُ عنها، وأكرم نزلها، ووسّع مدخلها، واجعل قبرها روضةً من رياض الجنة، واجعل هذا العمل في ميزان حسناتها.
>
> *Beneficial knowledge (**ʿIlm Yuntafaʿu Bihi**), dedicated to my mother **Amal Abdelrazek (أمل عبدالرازق)** — may Allah have mercy on her, forgive her, and grant her Paradise.*

[![Version](https://img.shields.io/badge/version-v4.7.0-2a78d6)](https://github.com/Fikri-20/ai-engineering-field-map/releases)
[![Live Atlas](https://img.shields.io/badge/live_atlas-GitHub_Pages-1baf7a)](https://fikri-20.github.io/ai-engineering-field-map/)
[![License: MIT](https://img.shields.io/badge/license-MIT-5b6472)](LICENSE)

An interactive, self-contained **atlas** and field map of modern AI & AI engineering — mapping **131 topics** anchored in canonical textbooks and landmark papers, **717 papers** across **16 lineages**, **61 pioneers** (with portraits, verified social links & clickable research papers), and **717 curated resources** (**380 courses**, **170 books & tutorials** with **74 real covers**, and **167 guides & feeds**), read through **four lenses — Intuition · Rigor · Build · Applications** — plus a **Build** view of **84 exercises, 35 projects and 10 routes** for learning each mechanism by implementing it. Every resource and paper shows **hours to finish**: the recommended part and the whole thing. All of it is in one searchable, offline-ready page.

**[Open the Live Interactive Atlas](https://fikri-20.github.io/ai-engineering-field-map/)** · **[Read as Markdown (`RESOURCE-MAP.md`)](RESOURCE-MAP.md)** · **[Releases & Changelog](CHANGELOG.md)**

---

## What This Project Is

**An atlas, not a prescribed curriculum.** AI engineering moves fast and spans everything from linear algebra and Transformers to RAG, agents, evals, inference kernels, and frontier world models. It is easy to lose track of how a new paper, course, book, or concept fits into the bigger picture.

This project maps the entire field into **one interactive, offline-friendly HTML file** (plus an auto-generated Markdown edition) built from structured Python data:

```text
Machine Learning ⊃ Deep Learning ⊃ Language Models ⊃ Large Language Models
                                  ↓ built on the model
LLM Applications:
  • Engineering Ladder: Prompt → Context → Harness → Loop → Graph
  • Core Stack, Autonomous Agent Apps, Verticals & 2027+ Frontier
Cross-cutting: Evaluation · Safety & Security · Governance & Privacy · Operations
```

### What's Inside (10 Interactive Views)

| Tab | What You Get |
| --- | --- |
| **History** | Interactive **1948–2026** AI history timeline — yearly through 2023 and segmented **month by month across 2024–2026** — with an interactive **8-domain color legend**, milestone markers, period scrubber/playback, and a **Four Lenses** quick-jump strip into every section. |
| **The Map** | All **131 topics** arranged in nested domains across **Atlas Grid** (including the 5-rung **Engineering Ladder** + **Build with AI Practitioner's Workbench** covering Matt Pocock Skills, Superpowers, TanStack AI Code Mode & Orca ADE, inline **Intuition · Rigor · Build · Applications** lens highlighting, prerequisite arrows, **Pioneers** strips, 2026 ribbon, and source lens) and **Philosophy & Lenses** (7-stage four-lens view with `Highlight on Map` & `Trace on Graph`). |
| **Graph** | Interactive pan-and-zoom prerequisite dependency graph across all 131 topics with live minimap, floating dock, and **Intuition · Rigor · Build · Applications** lens highlighting. |
| **Papers** | **717 papers** on a zoomable interactive timeline with **16 lineages**, dynamic interval-aware **Top AI Labs**, **Top Universities**, **Region** (`US`, `China`, `Europe & UK`, `Canada`, `Asia-Pacific`) and **Lens** filters, 5 **`Color by`** modes (`Domain`, `Lens`, `Labs vs. Uni`, `Company`, `US vs. China`), **Philosophy & Lenses** (7-stage canon, incl. 18 **papers to reimplement**), reading list, and learning flow. |
| **Pioneers** | **61 pioneering researchers, authors, and engineers** across **Category Grid** (with verified portraits, social/academic links, lens filters & clickable papers) and **Philosophy & Lenses** (7-stage **Intuition · Rigor · Build · Applications** lineage). |
| **Courses** | **380 courses** across **36 universities** (North America, Europe & UK, Asia), **DeepLearning.AI & Coursera**, **Hugging Face Learn**, **Kaggle Learn & Google Intensives**, **Famous YouTube Courses**, **Lab Academies**, **Cohorts (Maven, AI Hero, fast.ai, FSDL)**, and **Udemy** — with **Schools & Focus** comparison profiles, per-course syllabus outlines, **filter-scoped topic previews inside every card**, university heatmap, **Philosophy & Lenses** (7-stage four-lens curriculum), and **Learning flow**. |
| **Books & Tutorials** | **170 books, playbooks, guides, repo tutorials, and paper walkthroughs** (**115 free online**, **74 real book cover photos**) across 4 views: **Shelves & Paths** (with lens filters & filter-scoped topic badges), **Philosophy & Lenses** (7-stage **Intuition · Rigor · Build · Applications**), an upgraded **Dependency Canvas** (235 prerequisites, live minimap, floating dock & lens presets), and **Learning flow**. |
| **Guides & Feeds** | **167 videos, visual explainers, open courses, build katas & puzzles, essays, blogs, Ladder toolkits, and trackers** across **Catalogue** (with filter-scoped topic previews & lens filters), **Philosophy & Lenses** (7-stage four-lens view), and **Learning flow**. |
| **Build** | The **Build lens made actionable**: **84 exercises** (one mechanism in 30–120 min — backprop, attention, RoPE, BM25, a KV cache, ring all-reduce…), **35 projects** (milestones + a testable *Done when*), and **10 routes** (Karpathy, Raschka, graded assignments, kernels, inference engine, coding agent, RAG from raw parts, and a 7-stage capstone *From micrograd to your own coding agent*), filterable by stage, level, topic and search; every topic drawer links its builds. |
| **Coverage** | Source × topic coverage matrix with **Intuition · Rigor · Build · Applications** lens filtering to compare resources side by side. |

### Authoritative Taxonomy Bases

Each domain on the Atlas is grounded in canonical textbooks and survey papers, extended with 2025–2026 frontier developments:

- **Machine Learning (15 topics, 4 stages):** Murphy (*Probabilistic ML*), Bishop (*PRML*), Hastie–Tibshirani–Friedman (*ESL*), Shalev-Shwartz & Ben-David (*UML*), Sutton & Barto (*RL*), Pearl (*Causality*) + TabPFN v2 & double descent.
- **Deep Learning (9 topics, 3 stages):** Goodfellow–Bengio–Courville (*Deep Learning*), Prince (*UDL*), Bishop & Bishop (*DL*), Bronstein et al. (*Geometric DL*) + Muon, JEPA/DINOv3 & flow matching.
- **Language Models & NLP (7 topics, 3 stages):** Jurafsky & Martin (*SLP3*), Eisenstein (*Intro to NLP*), Vaswani et al. (2017).
- **Large Language Models (17 topics, 6 stages):** Stanford CS336, Zhao et al. (*Survey of LLMs*), Raschka + 2026 MoE/Engram, RLVR/GSPO & FlashAttention-4.
- **LLM Applications & Engineering Ladder (50 topics):** Chip Huyen (*AI Engineering*), Anthropic (*Building Effective Agents* / *Context Engineering*), OpenAI (*Harness Engineering*), Lilian Weng + 2026–27 agentic horizons.
- **Cross-cuts & Frontier (14 topics):** HELM, OWASP Top 10 for LLM Apps (2026), NIST AI RMF / EU AI Act, Sculley et al., Huyen (*Designing ML Systems*) & 2025–26 frontier surveys.

> **Built-in conveniences:** Press `/` anywhere for instant global search across all topics, papers, and resources; toggle light/dark mode; and use everything offline with zero accounts or external dependencies.

---

## How to Run It

### Option 1: Open Online (No Setup)

Browse the live atlas directly in your browser:
👉 **https://fikri-20.github.io/ai-engineering-field-map/**

### Option 2: Run Locally (Zero Dependencies)

`index.html` is completely self-contained (HTML, CSS, JS, and all data bundled into a single file).

```bash
git clone https://github.com/Fikri-20/ai-engineering-field-map.git
cd ai-engineering-field-map
```

Then either:
- **Double-click `index.html`** (or run `open index.html` on macOS / `xdg-open index.html` on Linux), **or**
- Serve it locally with Python:
  ```bash
  python3 -m http.server 8000
  ```
  and visit `http://localhost:8000`.

### Option 3: Read Directly on GitHub

Prefer plain Markdown? Browse the generated text edition right in the repository:
- [`RESOURCE-MAP.md`](RESOURCE-MAP.md) — Complete field atlas with topics, dependencies, papers, lineages, courses, books, and guides.

---

## How to Edit & Rebuild

All content is authored in Python modules under `src/` and compiled into `index.html` and `RESOURCE-MAP.md`. **No `pip install` or Node.js is required** — only **Python 3.9+** (standard library only).

1. Edit any data file in `src/` (for example `src/map_data.py`, `src/lib_papers.py`, `src/lib_courses.py`, `src/lib_books.py`, or `src/template.html`).
2. Rebuild all outputs with one command:
   ```bash
   python3 src/build_map.py
   ```
   The build script validates every topic prerequisite, paper reference, lineage, and source ID before writing `index.html` and `RESOURCE-MAP.md`.
3. *(Optional)* Verify live links and arXiv IDs (requires `curl`):
   ```bash
   python3 src/verify_links.py arxiv
   python3 src/verify_links.py urls
   ```

---

## Versioning & Releases

This project stays on the `v4.x` [Semantic Versioning](https://semver.org/) line (`v4.1.0`, `v4.2.0`, `v4.3.0` for feature releases; `v4.1.1`, `v4.1.2` for bug fixes):
- Current version lives in [`VERSION`](VERSION) (`v4.5.0`) and is embedded automatically into `index.html` and `RESOURCE-MAP.md` on build.
- Full version history is tracked in [`CHANGELOG.md`](CHANGELOG.md) and published on [GitHub Releases](https://github.com/Fikri-20/ai-engineering-field-map/releases).
- Looking for the earlier `v1.0.0` edition that included the opinionated Skills, Industry, Products, and Route tabs? It remains archived under the [`v1.0.0` release tag](https://github.com/Fikri-20/ai-engineering-field-map/releases/tag/v1.0.0).

---

## Project Structure

```text
ai-engineering-field-map/
├── VERSION                 # Single source of truth for semantic version
├── CHANGELOG.md            # Release history
├── index.html              # Generated self-contained interactive visual atlas
├── RESOURCE-MAP.md         # Generated full Markdown edition
├── README.md               # This file
├── LICENSE                 # MIT License
├── assets/
│   ├── covers/             # Verified local book cover thumbnails (74 books)
│   └── pioneers/           # Verified local pioneer portrait photos (61 pioneers)
└── src/
    ├── build_map.py        # Main build & validation script (Python stdlib only)
    ├── verify_links.py     # arXiv title & URL verification utility
    ├── template.html       # HTML/CSS/JS template for index.html
    ├── map_data.py         # Core domains, topics, eras, events, and lineages
    ├── lib_foundations.py  # Authoritative ML/DL/LM taxonomy, bases & classic papers
    ├── lib_pioneers.py     # Pioneering figures with verified socials & linked papers
    ├── pioneer_photos.json # Manifest mapping pioneer IDs to assets/pioneers/
    ├── book_covers.json    # Manifest mapping book IDs to assets/covers/
    ├── papers.json         # Base papers dataset
    ├── lib_papers.py       # Extended papers catalogue
    ├── lib_paper_orgs.py   # OpenAlex + arXiv verified lab, university & region affiliations (677/717 papers)
    ├── lib_courses.py      # University & platform courses
    ├── lib_uni_catalog.py  # Extended 36-university AI/ML course catalogue, syllabi & school focus profiles
    ├── lib_books.py        # Books, playbooks, guides & tutorials
    ├── lib_book_deps.py    # Curated book prerequisite DAG for Dependency Canvas
    ├── lib_book_philosophy.py # 7-stage Philosophy & Lenses for Books (three curated lenses)
    ├── lib_triad.py        # 7-stage lenses for Courses, Guides, Papers, Topics & Pioneers
    ├── lib_build.py        # The Build lens: pillar, lens moves, and the Build view's content
    ├── lib_build_data.py   # Build exercises, projects & routes (Dec 2026 research pass)
    ├── lib_build_sources.py # New from-scratch books, courses & guides (Dec 2026 research pass)
    ├── lib_hours.py        # Hours to finish: conventions, rules for unmeasured items, paper & route totals
    ├── hours_research.json # Researched lengths (page counts, lecture hours, platform durations) + arXiv page counts
    ├── lib_guides.py       # Videos, essays, blogs & feeds
    ├── lib_apps.py         # LLM application stack topics & resources
    └── lib_apps_v7.py      # Whole-field & 2026–2027 frontier extensions
```

---

## Contributing

Contributions are welcome! If you spot a broken link, missing foundational paper, or high-signal free resource:

1. Fork the repo and edit the relevant module in `src/`.
2. Run `python3 src/build_map.py` to regenerate `index.html` and `RESOURCE-MAP.md` and confirm all validations pass.
3. Open a Pull Request describing what you added or updated.

## License

Released under the [MIT License](LICENSE).
