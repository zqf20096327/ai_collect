<div align="center">

# ZAA'DS (ZAA DS)

### **From Beginner to Advanced**
*Open Source Data Science, SQL, Big Data, Tabular ML, Digital Image Processing, Computer Vision, Deep Learning, LLM/RAG, and MLOps Workbench*

<br />

[![Live Demo](https://img.shields.io/badge/Live_Demo-zaa--ds.vercel.app-2f7d57?style=for-the-badge&logo=vercel&logoColor=white)](https://zaa-ds.vercel.app)
[![Cloud Backend](https://img.shields.io/badge/Cloud_API-Railway_HA_2_Node-0B0D0E?style=for-the-badge&logo=railway&logoColor=white)](https://ds-backend-production-ea4091cb.up.railway.app/api/health)
[![GitHub Stars](https://img.shields.io/github/stars/gauzamf22/ZAA-DS?style=for-the-badge&color=2f7d57&logo=github&label=Stars&cacheSeconds=60)](https://github.com/gauzamf22/ZAA-DS/stargazers)
[![GitHub Watchers](https://img.shields.io/github/watchers/gauzamf22/ZAA-DS?style=for-the-badge&color=1f5c42&logo=github&label=Watchers&cacheSeconds=60)](https://github.com/gauzamf22/ZAA-DS/watchers)
[![GitHub Forks](https://img.shields.io/github/forks/gauzamf22/ZAA-DS?style=for-the-badge&color=246348&logo=github&label=Forks&cacheSeconds=60)](https://github.com/gauzamf22/ZAA-DS/forks)
[![GitHub Release](https://img.shields.io/github/v/release/gauzamf22/ZAA-DS?style=for-the-badge&color=1f5c42)](https://github.com/gauzamf22/ZAA-DS/releases)
[![GHCR Package](https://img.shields.io/badge/GHCR-zaa--ds--backend-2496ED?style=for-the-badge&logo=docker&logoColor=white)](https://github.com/gauzamf22/ZAA-DS/pkgs/container/zaa-ds-backend)
[![License: MIT](https://img.shields.io/badge/License-MIT-3b82f6?style=for-the-badge)](LICENSE)

<p>
  <a href="https://zaa-ds.vercel.app"><strong>Launch Production App »</strong></a>
  &nbsp;•&nbsp;
  <a href="#platform-modules">Platform Modules</a>
  &nbsp;•&nbsp;
  <a href="#curriculum-notebooks-45">45 Notebooks</a>
  &nbsp;•&nbsp;
  <a href="#installation-and-deployment">Installation &amp; Docker</a>
  &nbsp;•&nbsp;
  <a href="#system-architecture">System Architecture</a>
</p>

</div>

---

## Overview

**ZAA'DS** is an open-source, end-to-end learning and experimentation workbench for Data Science and Artificial Intelligence. It brings together a 57-week structured curriculum, live Python and SQL execution environments, an automated competition scoring platform, mathematical foundations with KaTeX-to-Python mappings, and bilingual support (Indonesian default with full-page English translation via the navigation switcher).

### Core Scope

* **57-Week Structured Curriculum**: Covers Python fundamentals, NumPy, Pandas, SQL, and statistics through advanced Tabular Machine Learning, Digital Image Processing (DIP), Computer Vision, PyTorch Deep Learning, LLM/RAG, Big Data, and MLOps.
* **45 Interactive Notebooks**: Includes 22 core mandatory notebooks, 6 optional deep dives, and 17 advanced notebooks spanning XGBoost, LightGBM, CatBoost, Optuna, SHAP, Out-of-Fold Target Encoding, Tabular Deep Learning, DuckDB and Polars, PyTorch GPU training, Transformers, RAG, LoRA fine-tuning, step-by-step DIP, and competition reference pipelines.
* **37 Ready-to-Run Datasets**: Core practice tables, curated public datasets, DIP image sets, competition benchmarks, and a **1.5M-row (~175 MB CSV equivalent) Parquet ZSTD dataset (15.95 MB compressed)** engineered to run on free-tier cloud servers with under 310 MB peak RAM.
* **Personal Workspace (`/workspace`)**: Project folder management, custom file creation (`.ipynb`, `.py`, `.sql`, `.md`), `Tab` code completion and real-time red/yellow syntax diagnostics, WebP image upload compression, public Google Drive dataset import, Python web scraping libraries, Markdown `###` live preview, undo history, and ZIP project export.
* **Full SQL Studio (`/sql`)**: Supports read-only SQLite, DuckDB OLAP, an isolated browser **DDL/DML Sandbox** (`CREATE`, `INSERT`, `UPDATE`, `DELETE`), table previews, ERD diagrams, automatic charts, MySQL/MariaDB-to-SQLite syntax migration guides, Functional Dependency audits (1NF through BCNF), recursive SQL graphs (`WITH RECURSIVE`), and 30 auto-graded SQL challenges.
* **Competition Arena & Auto-Scoring Engine (`/kasus`)**: Features 13+ national and international benchmark arenas (GDGoC UGM Academic Hacker 2026, OmahTI UGM, Satria Data BDC 2026, Arkavidia, JOINTS, GEMASTIK, ZAA'DS Big Scale 1.5M, and global benchmarks), 18 business case studies, a **Data Sense & 7-Chapter Winning Write-Up Guide**, an interactive **Global User Ranking** leaderboard, and an **Admin Competition Hosting Engine** where admins upload `train`, `test`, and hidden `solution.csv` files while participants upload `submission.csv` for automated scoring (`ROC AUC`, `Macro F1`, `Accuracy`, `RMSE`, `RMSLE`, `MAE`, `Log Loss`).
* **470 Instant-Feedback Quizzes, 14 Algorithm Guides, 8 Statistical Formula References, & 151 Curated Resources**: Every mathematical equation is rendered in KaTeX and mapped directly to Python variables and executable snippets.
* **Account Settings, Study Streaks, & Live Notifications**: Includes `/settings` for 256×256 WebP avatar uploads, profile editing, and password updates; daily study streak tracking with achievement badges (1, 7, 14, 30, 50, and 100 days); live Admin broadcast notifications; and an optional 07:00 WIB WhatsApp study reminder bot.

---

## Live Production Endpoints

| Service | URL | Role |
|---|---|---|
| **Web Application (Vercel)** | `https://zaa-ds.vercel.app` | Hybrid Next.js 15 Frontend (Local GPU Docker + 2-Node Railway Cloud + Browser WASM) |
| **Cloud API Node 1 (Railway)** | `https://ds-backend-production-ea4091cb.up.railway.app` | FastAPI Python 3.13, IPython Kernel Pool, SQLite, DuckDB, Workspace API, Auth, Competitions |
| **Cloud API Node 2 (Railway)** | `https://ds-backend-2-production.up.railway.app` | Round-robin failover node backed by shared PostgreSQL |
| **OpenAPI Documentation** | `https://ds-backend-production-ea4091cb.up.railway.app/docs` | Interactive REST & WebSocket API specification |
| **GHCR Container Images** | `ghcr.io/gauzamf22/zaa-ds-backend:latest` | Official Docker packages (`zaa-ds-backend` and `zaa-ds-frontend`) |
| **Kaggle Publication** | `https://www.kaggle.com/code/muhammadgauzafaliha/belajar-data-science-dan-machine-learning-lengkap` | Self-contained end-to-end CV, NLP, and LLM reference notebook |

---

## Platform Modules

| Module | Route | Capabilities |
|---|---|---|
| **Landing & Auth** | `/`, `/auth` | Interactive 3D terminal hero, live API dataset counter, dual-confirmation signup, 7-day sliding session, and full-page `ID`/`EN` language switcher |
| **Feature Walkthrough** | `/onboarding` | Step-by-step guided tour across all platform capabilities |
| **Workspace & Files** | `/workspace` | Folder explorer, 8 `.ipynb` templates, custom `.py`/`.sql`/`.md` files, `Tab` autocomplete, red/yellow linter, WebP image import, Google Drive import, and ZIP export |
| **1-Year Progress Map** | `/dashboard` | Weekly completion tracker, quiz performance overview, and quick launchpad |
| **57-Week Curriculum** | `/kurikulum` | Weekly modules from Week 01 through Week 57 with checklists, reflection notes, and 285 quizzes |
| **Notebook Lab (45)** | `/notebook` | Interactive notebook editor and runner with inline plots, Variable Inspector, Markdown preview, and 140 quizzes |
| **Dataset Hub (37)** | `/datasets` | Catalog of 37 local, curated, DIP image, and Parquet Big Data datasets with table previews and column profiles |
| **SQL Studio & Big Data** | `/sql` | SQLite, DuckDB OLAP, DDL/DML Sandbox, MySQL migration table, 1NF–BCNF FD audit, SQL Graph, 20 reference queries, and 30 auto-graded challenges |
| **Competitions & Cases** | `/kasus` | Card-based catalog of 13+ arenas, automated `submission.csv` scoring attributed to user profiles, interactive **Global User Rankings**, 18 case studies, Data Sense KaTeX guide, and interview prep |
| **Algorithms & Formulas** | `/algoritma` | 14 core ML/DL algorithms and 8 statistical formulas in KaTeX with symbol-to-Python mappings |
| **Big Data & GPU Lab** | `/bigdata` | Parquet ZSTD compression benchmarks, Polars vs. Pandas comparisons, DuckDB OLAP queries, and GPU tuning guides |
| **MLOps & Deployment** | `/mlops` | Model packaging (`joblib`, ONNX), FastAPI serving, Docker, PSI drift monitoring, and deployment playbooks |
| **CV, DL & Modern AI** | `/ai-ml-mastery` | 9-phase specialization covering DIP, classical CV, PyTorch CNNs, Transformers, LoRA, RAG, AI Agents, and LLMOps |
| **Docs, Cheatsheet & Glossary** | `/docs`, `/cheatsheet`, `/glosarium` | 15 core theory docs, 15 deep dives, 15 architecture diagrams, PDF handbook, syntax cheatsheets, and analogy glossary |
| **151 Curated Resources** | `/referensi` | 105 GitHub repositories (including scraping libraries), 34 Kaggle competitions, and 12 Hugging Face references |
| **AI Tutor, Settings & Admin** | `/ai-tutor`, `/settings`, `/admin` | Floating and dedicated RAG-powered AI Tutor; `/settings` for profile, WebP avatar, and password updates; `/admin` for live user telemetry, `+` competition hosting, and notification broadcasts |

---

## 5-Layer Free AI Tutor Router

The AI Tutor runs consistently across the Next.js frontend (`website/frontend/src/app/api/ai/chat/route.ts`), FastAPI backend (`website/backend/app/services/ovh_client.py`), and WhatsApp bot (`website/wa-bot/src/ai-agent.js`) using a tiered failover chain:

1. **Layer 0 (Optional Fast-Tier Keys)**: Supports `GROQ_API_KEY`, `CEREBRAS_API_KEY`, `GEMINI_API_KEY`, `SAMBANOVA_API_KEY`, `OPENROUTER_API_KEY`, or `MISTRAL_API_KEY` for sub-second streaming responses.
2. **Layer 1 (Keyless Inference Endpoints)**: Rotates fast non-reasoning instruction models (`Meta-Llama-3_3-70B-Instruct`, `Mistral-Small-3.2-24B-Instruct-2506`, `Qwen2.5-VL-72B-Instruct`) with immediate short-circuit on HTTP 429.
3. **Layer 2 (Pollinations.ai Keyless Fallback)**: Rotates 4 zero-key endpoints sequentially.
4. **Layer 3 (Cross-Node IP Hopping)**: Distributes requests across independent Vercel, Railway Node 1, and Railway Node 2 egress IPs.
5. **Layer 4 (Local BM25 RAG Synthesizer)**: Synthesizes grounded answers directly from the 470+ local curriculum knowledge chunks if all external providers are unreachable.

---

## Installation and Deployment

### 1. Browser Zero-Setup Mode
Open **`https://zaa-ds.vercel.app`**. The frontend connects automatically to the 2-node Railway cloud cluster with instant client-side Browser WASM fallback (`Pyodide` and `sql.js`).

### 2. Pull Official Docker Images (GHCR)
```bash
docker pull ghcr.io/gauzamf22/zaa-ds-backend:latest
docker run -p 8000:10000 ghcr.io/gauzamf22/zaa-ds-backend:latest

docker pull ghcr.io/gauzamf22/zaa-ds-frontend:latest
docker run -p 3000:3000 ghcr.io/gauzamf22/zaa-ds-frontend:latest
```

### 3. Run Locally with Docker Compose (NVIDIA GPU Ready)
```bash
git clone https://github.com/gauzamf22/ZAA-DS.git
cd ZAA-DS/website
docker compose up -d --build
```
The frontend runs at `http://localhost:3000` and the FastAPI backend at `http://localhost:8000`.

### 4. Local Python Environment (Notebooks & Scripts)
```bash
python -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt
python scripts/check_env.py
python scripts/fetch_data.py
python scripts/make_extra_data.py
python scripts/make_pcd_image_datasets.py
python scripts/setup_sql.py
python scripts/build_visuals.py
python scripts/run_all.py
python scripts/build_pdf.py
```

### 5. Optional WhatsApp Study Reminder Bot
```bash
cd ZAA-DS/website/wa-bot
cp .env.example .env
pnpm install
pnpm start
```
Scan the terminal QR code with a dedicated WhatsApp device. For 24/7 Railway hosting, export the session via `pnpm run export-auth`, stop the local process, and set the output in the `WA_AUTH_BUNDLE` environment variable.

---

## Security Architecture (7 Layers)

1. **Cloud Kernel Sandbox & SSRF Guard**: Strips sensitive environment variables from IPython subprocesses, blocks unsafe OS commands and internal metadata targets (`127.0.0.1`, `169.254.169.254`), and enforces CPU and file size limits (`RLIMIT_CPU`, `RLIMIT_FSIZE`).
2. **SQL Isolation & DuckDB LFI Protection**: Reference SQLite databases open strictly read-only (`?mode=ro`); DuckDB disables external file access and community extensions; DDL/DML practice runs in isolated browser memory.
3. **XSS Protection**: Mermaid diagrams render with `securityLevel: "strict"`, and avatar uploads validate base64 image MIME headers and size ceilings.
4. **Canonical Path Validation & Storage Quotas**: All file operations verify `.resolve()` and `is_relative_to()` with per-file and total workspace ceilings.
5. **Strict CORS & HTTP Security Headers**: Enforces an explicit Origin allowlist plus `Strict-Transport-Security`, `X-Content-Type-Options: nosniff`, `X-Frame-Options`, `Referrer-Policy`, and `Permissions-Policy`.
6. **Role-Based Access Control (RBAC) & Hidden Solution Isolation**: Admin endpoints (`/api/auth/admin/*`, `/api/competitions/admin/*`) verify PBKDF2-SHA256 + HMAC JWT tokens and live database `role == "owner"`. Competition ground-truth `solution_blob` files are never exposed via public download endpoints.
7. **Rate Limiting, Anti-OOM, & Per-User Data Isolation**: Enforces per-IP sliding-window rate limits, bounded active kernels with idle eviction, and strict user-scoped chat history isolation.

See [SECURITY.md](SECURITY.md) for vulnerability disclosure guidelines.

---

## Curriculum Notebooks (45)

<details>
<summary><strong>View all 22 Core Mandatory Notebooks (Click to expand)</strong></summary>

1. `notebooks/00_mulai_di_sini.ipynb`
2. `notebooks/01_python_untuk_data.ipynb`
3. `notebooks/02_numpy.ipynb`
4. `notebooks/03_pandas_dasar.ipynb`
5. `notebooks/04_data_cleaning.ipynb`
6. `notebooks/05_visualisasi_dan_eda.ipynb`
7. `notebooks/06_statistika_dan_ab_testing.ipynb`
8. `notebooks/07_sql_dasar_sampai_window.ipynb`
9. `notebooks/08_ml_fondasi_dan_pipeline.ipynb`
10. `notebooks/09_regresi_end_to_end.ipynb`
11. `notebooks/10_klasifikasi_dan_metrik_bisnis.ipynb`
12. `notebooks/11_feature_engineering_gbdt_explainability.ipynb`
13. `notebooks/16_simulasi_ara_its.ipynb`
14. `notebooks/17_template_notebook_ara.ipynb`
15. `notebooks/12_unsupervised_clustering_pca_anomaly.ipynb`
16. `notebooks/13_time_series_forecasting.ipynb`
17. `notebooks/14_nlp_dasar_tfidf.ipynb`
18. `notebooks/15_deep_learning_dasar_mlp.ipynb`
19. `notebooks/18_ai_modern_rag_demo.ipynb`
20. `notebooks/19_computer_vision_pipeline_lengkap.ipynb`
21. `notebooks/20_nlp_pipeline_lengkap.ipynb`
22. `notebooks/21_llm_tokenizer_attention_rag_evaluasi.ipynb`

</details>

* **6 Optional Notebooks (`notebooks/optional/`)**: ML from scratch, Bayesian A/B testing, Attention from scratch, recommender systems, Difference-in-Differences causal inference, and advanced image enhancement.
* **17 Advanced Notebooks (`notebooks/advanced/` & `website/shared/advanced-notebooks/`)**: GBDT trio + Optuna + SHAP, imbalanced classification & probability calibration, DuckDB & Polars million-row analytics, PyTorch GPU & transfer learning, Transformers NLP, hybrid RAG & agents, MLOps & PSI drift, step-by-step DIP, classical CV vs. CNNs, Tabular Grandmaster (OOF target encoding & Tabular DL), GDGoC UGM 2026 clinical triage reference pipeline, and ZAA'DS Big Scale 1.5M.

---

## Monorepo Structure

| Layer | Directory | Responsibility |
|---|---|---|
| **Frontend** | `website/frontend/` | Next.js 15, React 19, TypeScript, Tailwind CSS, Three.js, CodeMirror 6, Shiki, KaTeX, Mermaid, Pyodide WASM, sql.js, full-page `ID`/`EN` translator |
| **Backend** | `website/backend/` | FastAPI (Python 3.13), IPython Kernel Pool, WebSocket streaming, SQLite, DuckDB, Workspace API, RBAC Auth & Profiles, Competition Auto-Scoring Engine |
| **WhatsApp Bot** | `website/wa-bot/` | Baileys v7 + 07:00 WIB cron scheduler for daily schedules, interactive quizzes, and AI Q&A |
| **Shared Catalogs** | `website/shared/` | 470 JSON quizzes, 30 SQL challenges, 18 case studies, 13+ competition specs, 14 algorithms, 37 datasets, 151 curated references |
| **Content & Data** | `kurikulum/`, `docs/`, `notebooks/`, `data/`, `sql/`, `src/`, `scripts/` | 57 weekly lessons, PDF handbook, 45 notebooks, Parquet ZSTD datasets, and automation scripts |
| **CI/CD & Branching** | `.github/workflows/`, `docs/BRANCHING.md`, `render.yaml`, `railway.json` | Automated content validation, pytest, Next.js build checks, GHCR image publishing, and PR review guards |

---

## Technical Comparison

| Dimension | **ZAA'DS (Open Source)** | Kaggle Learn | Paid Bootcamps | Colab + Video Tutorials | Paid Interactive Platforms |
|---|---|---|---|---|---|
| **Cost & License** | 100% Free (MIT License), self-hostable | Free, introductory scope | High tuition, expiring access | Free, fragmented | Monthly subscription |
| **Curriculum Depth** | 57 weeks: Python, SQL, Big Data, Tabular ML, DIP, CV, DL, LLM/RAG, MLOps | Short micro-courses without yearly roadmap | Variable; rarely covers Parquet Big Data or MLOps | Scattered across outdated channels | Usually stops at intermediate level |
| **Compute Architecture** | 3-tier hybrid: Local GPU Docker + 2-Node Railway + Browser WASM | Weekly cloud quotas, no local bridge | Mostly video without integrated labs | Frequent timeouts and manual re-uploads | Restricted single-file sandbox |
| **Competitions & Scoring** | 13+ arenas + Admin Hosting Engine (hidden `solution.csv` auto-scoring) | Public Kaggle competitions | Manual grading | None | None |
| **SQL & Database Lab** | SQLite, DuckDB OLAP, DDL/DML Sandbox, MySQL migration, 1NF–BCNF FD, SQL Graph | Basic SQL | Limited | Manual setup | Basic `SELECT` exercises |
| **Language Support** | Indonesian default + instant full-page English translation | English only | Mixed | Mixed | English only |

---

## System Architecture

> **Interactive Mermaid Controls**: Hover over the top-right corner of any diagram on GitHub to zoom, pan, or reset the view.

### 1. End-to-End Hybrid 3-Tier Architecture

```mermaid
flowchart TD
    User["Learners & Admin (Mobile / Tablet / Desktop)"] --> Vercel["Next.js 15 Frontend on Vercel (zaa-ds.vercel.app)"]

    subgraph FrontendLayer["Frontend & Client Layer"]
        Vercel --> Landing["Interactive 3D Hero + Scroll-Morphing Navbar + Full-Page ID/EN"]
        Vercel --> Workbench["Workbench (57 Weeks, 45 Notebooks, Workspace, SQL, 13+ Competitions)"]
        Vercel --> Engage["Daily Streaks, Badges, Interactive Global Rankings & Live Notifications"]
        Vercel --> AuthUI["Auth (/auth), Profile & Avatar Settings (/settings), Admin Panel (/admin)"]
        Vercel --> WASM["Client Fallback: Browser WASM (Pyodide Python + sql.js DDL/DML)"]
        Vercel --> LB["Client Round-Robin Load Balancer + Circuit Breaker"]
    end

    LB -->|"Priority 1: Local Docker Active"| LocalDocker["Local Docker (FastAPI :8000 + NVIDIA RTX GPU)"]
    LB -->|"Priority 2: Round-Robin Node 1"| Node1["Railway Node 1: ds-backend (FastAPI + Kernel + DuckDB + Auto-Scorer)"]
    LB -->|"Priority 2: Round-Robin Node 2"| Node2["Railway Node 2: ds-backend-2 (FastAPI + Kernel + DuckDB + Auto-Scorer)"]
    LB -->|"Priority 3: Offline / Peak Load"| WASM

    Node1 --> PG[("Shared Railway PostgreSQL (Users + Avatars, Streaks, Hosted Competitions, Secret Solutions, Leaderboard, Announcements)")]
    Node2 --> PG
    LocalDocker --> SQLiteLocal[("Local SQLite (app_progress.db & belajar.db)")]

    Vercel --> AIRouter["5-Layer AI Tutor Router (/api/ai/chat)"]
    Node1 --> AIRouter
    Node2 --> AIRouter
    WABot["24/7 WhatsApp Bot (Baileys v7 + 07:00 WIB Cron)"] --> AIRouter
    WABot --> WAUser["User WhatsApp"]
```

### 2. Live Competition Hosting & Automated Scoring Flow

```mermaid
sequenceDiagram
    autonumber
    actor Admin as Admin (Role: owner)
    participant API as FastAPI Backend (RBAC)
    participant DB as Shared PostgreSQL
    actor Member as Participant

    Admin->>API: POST /api/competitions/admin/host (train, test, hidden solution.csv)
    API->>API: Verify JWT + Owner Role + Solution Schema
    API->>DB: Store metadata, public train/test blobs, private solution blob, & broadcast notification
    API-->>Admin: 200 OK (Competition Live)

    Member->>API: GET /api/competitions/catalog & GET /announcements
    API->>DB: Fetch public catalog (excluding solution_blob) & latest alerts
    API-->>Member: Render new competition card in /kasus & notification badge

    Member->>API: GET /api/competitions/{id}/download/train & /test
    API-->>Member: Stream train/test files (/download/solution blocked 404)

    Member->>API: POST /api/competitions/{id}/submit (submission.csv + Bearer JWT)
    API->>DB: Load private solution_blob internally for grading
    API->>API: Compute metric (ROC AUC / Macro F1 / RMSE / RMSLE / LogLoss)
    API->>DB: Persist score attributed to participant profile name
    API-->>Member: Return verified score & updated Global Rankings
```

### 3. 5-Layer AI Tutor Failover Flow

```mermaid
sequenceDiagram
    autonumber
    actor Learner
    participant UI as AI Tutor UI (Page / Floating / WA Bot)
    participant RAG as Local BM25 RAG (470+ Chunks)
    participant L0 as Layer 0: Optional Fast API Keys
    participant L1 as Layer 1: Keyless Primary Models
    participant L2 as Layer 2: Pollinations (4 Routes)
    participant L3 as Layer 3: Cross-IP Cloud Hop
    participant L4 as Layer 4: Local RAG Synthesizer

    Learner->>UI: Submit question (Guide / Write Code / Debug)
    UI->>RAG: Retrieve top-3 relevant curriculum excerpts
    RAG-->>UI: Local curriculum context
    UI->>L0: Check optional fast API key
    alt Layer 0 available
        L0-->>UI: Stream clean response
    else Proceed to Layer 1
        UI->>L1: Invoke primary model
        alt Primary model OK
            L1-->>UI: Stream clean response
        else HTTP 429
            UI->>L2: Rotate 4 Pollinations routes
            alt Pollinations OK
                L2-->>UI: Clean text response
            else Proceed to Layer 3
                UI->>L3: Hop to alternate Railway node IP
                alt Cloud hop OK
                    L3-->>UI: Stream response
                else All external providers congested
                    UI->>L4: Synthesize grounded local RAG summary
                    L4-->>UI: Local curriculum response
                end
            end
        end
    end
    UI-->>Learner: Render answer and persist chat session
```

### 4. 7-Layer Security Architecture

```mermaid
flowchart LR
    Req["HTTP / WebSocket Request"] --> Hdr["1. HTTP Security Headers (HSTS, nosniff, X-Frame, Permissions)"]
    Hdr --> CORS["2. Explicit CORS Origin Allowlist"]
    CORS --> RL["3. Per-IP Sliding-Window Rate Limiter + Uvicorn Concurrency Cap"]
    RL --> AuthCheck["4. PBKDF2-SHA256 + HMAC JWT + Live DB Owner RBAC"]
    AuthCheck --> RouteSplit{"Endpoint Type"}

    RouteSplit -->|"Python Kernel"| KGuard["5. Cloud Kernel Sandbox (Env Sanitized, SSRF Guard, RLIMIT CPU/FSIZE)"]
    RouteSplit -->|"SQL Studio"| SGuard["6. Read-Only SQLite + DuckDB External Access Off + Browser Sandbox"]
    RouteSplit -->|"Workspace & Arena"| FGuard["7. Canonical Path Check + Secret Solution Isolation + Mermaid Strict XSS"]
```

### Technology Stack

| Layer | Technologies |
|---|---|
| **Frontend** | Next.js 15, React 19, TypeScript, Tailwind CSS, Three.js, CodeMirror 6 (`@codemirror/autocomplete`, `@codemirror/lint`), Shiki, KaTeX, Mermaid (`strict`), Pyodide WASM, sql.js |
| **Backend** | FastAPI (Python 3.13), Uvicorn, IPython Kernel Pool, DuckDB, Polars, PyArrow, Scikit-Learn, LightGBM, XGBoost, CatBoost, OpenCV, Scikit-Image, BeautifulSoup4 |
| **Persistence** | Dual-driver shared **PostgreSQL** (`psycopg2`) on Railway + local **SQLite** (`belajar.db`, `kaggle_lab.db`, `app_progress.db`) + `localStorage` cache |
| **AI & Translation** | BM25 Full-Knowledge RAG, 5-Layer AI Tutor Router, `ThinkStreamFilter`, batch `/api/translate` full-page bilingual engine |
| **Infrastructure** | Vercel (`zaa-ds.vercel.app`), Railway (2-Node HA + PostgreSQL + Baileys v7 WA Bot), GitHub Actions CI/CD, GHCR Docker Packages |

---

## Live Repository Statistics (Auto-Updating)

Stars, Watchers, Forks, and the Star History chart update live directly from GitHub on every page load.

<div align="center">

[![Live Stars](https://img.shields.io/github/stars/gauzamf22/ZAA-DS?style=social&cacheSeconds=60)](https://github.com/gauzamf22/ZAA-DS/stargazers)
&nbsp;
[![Live Watchers](https://img.shields.io/github/watchers/gauzamf22/ZAA-DS?style=social&cacheSeconds=60)](https://github.com/gauzamf22/ZAA-DS/watchers)
&nbsp;
[![Live Forks](https://img.shields.io/github/forks/gauzamf22/ZAA-DS?style=social&cacheSeconds=60)](https://github.com/gauzamf22/ZAA-DS/forks)
&nbsp;
[![Last Commit](https://img.shields.io/github/last-commit/gauzamf22/ZAA-DS?style=flat-square&color=2f7d57&label=Last%20Commit&cacheSeconds=60)](https://github.com/gauzamf22/ZAA-DS/commits/main)

<br />

<a href="https://github.com/gauzamf22/ZAA-DS/stargazers">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://zaa-ds.vercel.app/api/github-stars-svg?theme=dark" />
    <source media="(prefers-color-scheme: light)" srcset="https://zaa-ds.vercel.app/api/github-stars-svg?theme=light" />
    <img alt="ZAA'DS Live Star History" src="https://zaa-ds.vercel.app/api/github-stars-svg?theme=dark" width="100%" />
  </picture>
</a>

</div>

---

## Contributing and License

Contributions are welcome via Pull Request following [docs/BRANCHING.md](docs/BRANCHING.md). Before submitting a PR, verify that `node website/frontend/scripts/validate-content.mjs` and `pnpm run typecheck` pass with zero errors.

Licensed under the **MIT License**. See [LICENSE](LICENSE) for full details.

<div align="center">
  <br />
  <sub><strong>ZAA'DS</strong> • <em>From Beginner to Advanced</em></sub>
</div>
