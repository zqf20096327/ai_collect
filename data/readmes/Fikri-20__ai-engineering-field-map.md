# AI Atlas

> **علم ينتفع به، أحتسبه في ميزان حسنات أمي** — اللهم ارحم أمل عبدالرازق واغفر لها، وعافها واعفُ عنها، وأكرم نزلها، ووسّع مدخلها، واجعل قبرها روضةً من رياض الجنة، واجعل هذا العمل في ميزان حسناتها.
>
> *Beneficial knowledge (**ʿIlm Yuntafaʿu Bihi**), dedicated to my mother **Amal Abdelrazek (أمل عبدالرازق)** — may Allah have mercy on her, forgive her, and grant her Paradise.*

[![Version](https://img.shields.io/badge/version-v5.2.1-2a78d6)](https://github.com/Fikri-20/ai-engineering-field-map/releases)
[![Live Atlas](https://img.shields.io/badge/live_atlas-Cloudflare_Pages-1baf7a)](https://ai-field-atlas.pages.dev/)
[![License: MIT](https://img.shields.io/badge/license-MIT-5b6472)](LICENSE)

An interactive, self-contained **13-view field atlas** of AI and AI engineering, for engineers who build with models and for solo founders. One offline page maps **132 topics** in **8 nested domains**, **753 papers** in **16 lineages** (every month of 2024–2026 has papers), **85 pioneers** with portraits, **429 courses** (**135 non-university** in 8 categories and **294 university** courses at 36 schools), **213 books and tutorials** (**106 covers**, 275 prerequisite edges), **321 guides and feeds**, **84 build exercises, 35 projects and 10 routes**, **10 AI system architectures**, a **30-company AI stack matrix**, **8 copyable blueprints**, **24 case studies**, **14 platform evolutions**, **28 techniques**, **14 decision playbooks**, **12 roadmap benchmarks** and **6 role tracks**. Every course, book and guide shows its hours to finish.

Every topic carries a 2025–26 "now" note and meets the coverage floor of 3 papers, 1 course and 3 guides; 124 of 132 topics also have 2 or more books. Five agent topics have no second real book yet, and three vertical electives (bizauto, healthai, legalai) are short because their pre-LLM titles are now background reading instead of counted books. Topics come in four tiers: core, working, deep and elective (industry verticals you pick by need).

**[Open the live atlas](https://ai-field-atlas.pages.dev/)** ([GitHub Pages mirror](https://fikri-20.github.io/ai-engineering-field-map/)) · **[Read as Markdown (`RESOURCE-MAP.md`)](RESOURCE-MAP.md)** · **[Cross-atlas manifest (`atlas-manifest.json`)](atlas-manifest.json)** · **[Changelog](CHANGELOG.md)**

---

## What this project is

**An atlas, not a fixed curriculum.** AI engineering runs from linear algebra and the Transformer through post-training, GPU kernels and serving, to RAG, agents, MCP tools, evaluation, prompt-injection security and cost. Everything compiles from plain Python data modules (standard library only) into **one offline HTML file** (`index.html`), a **Markdown edition** (`RESOURCE-MAP.md`) and a **machine-readable manifest** (`atlas-manifest.json`):

```text
Machine Learning ⊃ Deep Learning ⊃ Language Models ⊃ Large Language Models
                                  ↓ built on the model
LLM Applications:
  • Engineering Ladder: Prompt → Context → Harness → Loop → Graph, plus the AI Workbench
  • Core stack, agent apps, verticals and the research frontier
Cross-cutting: Evaluation · Safety & Security · Governance & Privacy · Cost
Four lenses: Foundations & Theory · Systems & Models · Build · Agentic Production & Craft
```

### The 13 views

| View | What you get |
| --- | --- |
| **History** | AI timeline from 1948 to 2026: yearly to 2023, then month by month for all 36 months of 2024–2026, with domain colours, milestones and jumps into each lens. |
| **Map** | All 132 topics in nested domains, each with a question, a "you have it when" test, papers, courses, books, guides and a 2025–26 "now" note; the 5-rung AI production ladder, the AI Workbench (8 stack recipes), prerequisite arrows, pioneer strips and the 7-stage philosophy view. |
| **Graph** | Pan-and-zoom prerequisite graph of all 132 topics (acyclic), with minimap and lens highlighting. |
| **Papers** | 753 papers on a zoomable timeline in 16 lineages, with lab, university, region and lens filters, five colour modes, a reading list and a core/full reading time per paper. |
| **Pioneers** | 85 researchers, authors and engineers with 240×240 portraits, checked links and their papers. |
| **Courses** | 429 courses in two parts: 135 non-university courses in 8 categories (YouTube, websites, Coursera, Udemy, vendor academies, labs and evals, cohorts, coding agents) and 294 university courses at 36 schools, with syllabi and school profiles. |
| **Books** | 213 books, playbooks, repo tutorials and paper walkthroughs (128 free online, 106 covers), shelves, two start paths (research and application building), a 7-stage reading spine and a dependency canvas with 270 acyclic edges. |
| **Architectures** | 10 AI system families (RAG, hybrid search, tool-using agents and MCP, multi-agent orchestration, eval-driven LLMOps, routing and caching, guardrails, real-time voice, local inference, solo-founder AI workforce), a 30-company stack matrix sourced from each company's own engineering posts, and 8 copyable Markdown blueprints. |
| **Cases** | 24 case studies (shipping wins, migrations, and postmortems of hallucinations, prompt injection, MCP tool poisoning, cost overruns and benchmark contamination), each linked to its primary source; 14 platform evolutions and a case-study anatomy. |
| **Playbooks** | 28 techniques, 14 decision playbooks, 12 roadmap benchmarks and 6 role tracks, with sourced numbers or clearly labelled rules of thumb. |
| **Guides** | 321 videos, open courses and repos, build katas and puzzles, essays and feeds, with searchable drawers and topic previews. |
| **Build** | The Build lens made actionable: 84 exercises (one mechanism in 30–120 minutes, such as backprop, attention, a KV cache or BM25), 35 projects with milestones and a testable "done when", and 10 routes from micrograd to your own coding agent. Topic drawers link to the builds that practise them. |
| **Coverage** | Source × topic matrix to compare courses, books and guides side by side. |

> Course, book and guide filters are multi-select, including a **Time** filter (under 5 h, 5–20 h, 20–60 h, 60 h +). Each resource shows hours for the recommended part and for the whole thing, with how the number was found.
>
> Press `/` anywhere to search all 13 views. Switch light and dark themes, deep-link any entity (`#map/topic/<id>`, `#cases/casestudy/<id>`), and use it fully offline. Preferences and reading progress are stored in your browser under the `aifm-` prefix.

---

## How to run, rebuild and verify

**Python 3.9+ standard library only.** No `pip install`, no Node.js.

```bash
# 1. Build index.html, RESOURCE-MAP.md and atlas-manifest.json (warnings are errors)
python3 -W error src/build_map.py

# 2. Fast data check: in-memory build, writes nothing, lists topics below the coverage floor
python3 src/check_data.py --gaps

# 3. Integrity: v4.5 baseline IDs, DAGs, monthly cadence, portraits, manifest, dedication
python3 src/verify_links.py integrity

# 4. Live links (bot-gated hosts and hosts unreachable from your network are reported separately)
python3 src/verify_links.py urls

# 5. arXiv titles of every arXiv-linked paper
python3 src/verify_links.py arxiv

# 6. Serve locally
python3 -m http.server 8000
```

---

## Project structure

```text
ai-engineering-field-map/
├── VERSION                      # Semantic version (5.2.1)
├── CHANGELOG.md                 # Release history
├── index.html                   # Generated self-contained 13-view atlas
├── RESOURCE-MAP.md              # Generated Markdown edition
├── atlas-manifest.json          # Generated machine-readable manifest and deep links
├── assets/
│   ├── covers/                  # Local book covers (106)
│   └── pioneers/                # 240x240 JPEG portraits (85)
└── src/
    ├── build_map.py             # Build and validation
    ├── check_data.py            # Fast in-memory data and coverage-floor check
    ├── verify_links.py          # integrity, urls and arxiv checks
    ├── manifest_writer.py       # Writes atlas-manifest.json with sibling-atlas links
    ├── baseline_v45.json        # v4.5 IDs that must never disappear
    ├── template.html            # HTML/CSS/JS template for index.html
    ├── map_data.py              # Domains, topics, eras, events and lineages
    ├── lib_foundations.py       # ML/DL/LM taxonomy, bases and classic papers
    ├── lib_apps.py, lib_apps_v7.py   # LLM application and frontier layers
    ├── lib_v5_now.py            # v5 "now" notes and papers for thin topics
    ├── lib_v5_books.py          # v5 books and extra chapter placements
    ├── lib_v5_guides.py, lib_v5_guides_b.py  # v5 guides and extra placements
    ├── lib_v5_courses.py        # v5 courses for topics that had none
    ├── lib_v52_review.py        # v5.2 review overlay: new topics, merges and aliases, prerequisites, tiers, background
    ├── lib_v5_pioneers.py       # v5 pioneers and their triad placement
    ├── lib_workbench.py         # Production ladder and 8 workbench recipes
    ├── lib_architectures.py     # 10 AI system families
    ├── lib_company_matrix.py    # 30-company AI stack matrix
    ├── lib_blueprints.py        # 8 copyable blueprints
    ├── lib_case_studies.py      # 24 case studies
    ├── lib_case_evolutions.py   # 14 platform evolutions and the case anatomy
    ├── lib_playbooks.py         # Techniques, decision playbooks and benchmarks
    ├── lib_role_tracks.py       # 6 role tracks
    ├── lib_pioneers.py          # v4 pioneers
    ├── lib_papers.py, papers.json, lib_paper_orgs.py  # Papers and affiliations
    ├── lib_courses.py, lib_courses_nonuni.py, lib_uni_catalog.py  # Courses
    ├── lib_books.py, lib_book_deps.py, lib_book_philosophy.py      # Books, DAG, reading spine
    ├── lib_guides.py            # v4 guides
    ├── lib_triad.py             # Lens pillars and 7-stage curricula across all views
    ├── lib_build.py             # The Build lens: pillar, lens moves and the Build view
    ├── lib_build_data.py        # Build exercises, projects and routes
    ├── lib_build_sources.py     # From-scratch books, courses and guides for the Build lens
    ├── lib_hours.py             # Hours to finish: conventions and rules for unmeasured items
    ├── hours_research.json      # Researched lengths (pages, lecture hours, platform durations)
    ├── pioneer_photos.json      # Portrait manifest
    └── book_covers.json         # Cover manifest
```

## Curation rules

- Do not pad a topic to reach the floor. A topic stays below the floor until a real, current source exists; `python3 src/check_data.py --gaps` lists the gaps.
- Older or general books (pre-LLM robotics, game theory, popular law and medicine titles) go on a topic as background reading, not as its books.
- Never delete a topic id. When topics merge, the absorbed id becomes an alias in `src/lib_v52_review.py`, so deep links and other atlases' cross-links keep working.
- An application builder must be able to start at prompting without the deep-learning chain. Do not add a prerequisite that pulls model internals in front of `r-prompt`, `rag`, `agents`, `inject`, `obs` or `cost`.

## Related atlases

Browse all 17 maps in the **[Field Atlases Hub](https://fikri-20.github.io/field-atlases-hub/)**. Sibling atlases with direct topic overlap:

- **[Data Engineering Atlas](https://fikri-20.github.io/data-engineering-field-map/)** — Vector search, embedding and RAG data pipelines, LLM data prep (dedup, filtering, PII), eval sets and data flywheels, Text-to-SQL, and MCP over data.
- **[DevOps & Platform Atlas](https://fikri-20.github.io/devops-platform-field-map/)** — Observing LLM apps and GenAI traces (OpenTelemetry), AIOps and AI SRE incident agents, AI agents in CI and code review, and MCP on the platform.
- **[Mobile Engineering Atlas](https://fikri-20.github.io/mobile-engineering-field-map/)** — On-device AI (Gemini Nano, CoreML), edge RAG and quantization, mobile LLM streaming UX, mobile AI evals and prompt-injection defense, and multimodal voice/camera agents.
- **[Business & Startup Atlas](https://fikri-20.github.io/business-field-map/)** — AI-native apps and agent companies, gross margins and AI compute costs, agents running company ops, AI search distribution, and EU AI Act rules.
- **[Security & AppSec Atlas](https://fikri-20.github.io/security-field-map/)** — Prompt injection and agent/MCP tool authorization, RAG access-control isolation, OWASP LLM Top 10, model/weight supply-chain safety, and AI SecOps agents.
- **[Game Development Atlas](https://fikri-20.github.io/game-development-field-map/)** — Neural world models and generative AI in games, generative audio/SFX, GPU roofline profiling, and runtime AI safety guardrails.
- **[Quantitative Finance Atlas](https://fikri-20.github.io/quant-finance-field-map/)** — Linear algebra and convex optimisation, ML on low-signal financial data, features and labels, purged cross-validation, Bayesian shrinkage, and reinforcement learning for execution.
- **[Content & Storytelling Atlas](https://fikri-20.github.io/content-storytelling-field-map/)** — AI image and video generation, AI voice cloning and dubbing, captions and transcripts from speech recognition, and C2PA provenance.

## License

Released under the [MIT License](LICENSE).
