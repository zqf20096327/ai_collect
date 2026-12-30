# BriefReady

**Transform unclear client requests into structured, evidence-verified project briefs.**

- **Live Application:** https://briefready-sltr.onrender.com
- **GitHub Repository:** https://github.com/vishalvivek14332-source/Brief-Ready
- **Extended Reference:** [Technical Details](docs/TECHNICAL_DETAILS.md) (full API reference, environment variables, folder tree, deployment, troubleshooting)

---

## 1. Project Overview

BriefReady is an AI-powered client requirement analysis platform built with React, Flask, and Google Gemini. It turns informal client messages and uploaded requirement documents into structured, evidence-backed project briefs, deliverables checklists, and prioritised clarification questions for human review before committing to project scope.

The application uses a **login-first** experience: visitors start at `/login` where they can sign in, register a new account, or click **Continue as Guest (Demo)** to explore pre-seeded sample analyses immediately.

---

## 2. Problem We Solve

Early-stage client requests are often unstructured, ambiguous, or missing critical constraints such as budget, timelines, and target platforms—and frequently contain hidden contradictions (e.g., offline-only operation alongside real-time cloud sync). Committing to scope before resolving these gaps causes scope creep and rework.

BriefReady addresses this by extracting atomic requirements, attaching **exact verbatim source quotes** verified deterministically on the backend, flagging vague wording and requirement conflicts, and keeping unconfirmed details explicitly marked `"To be confirmed"`.

---

## 3. Key Features

- **Requirement Analysis (`Quick`, `Standard`, `Deep`)**: Structured Gemini extraction with bounded retries, `Retry-After` handling, and per-user single-flight caching.
- **Confirmed, Unclear & Missing Classification**: Separates verifiable commitments from ambiguities and missing project context.
- **Evidence-Based Verification**: Deterministic Python + Pydantic v2 checks verify that Confirmed, Unclear, and Vague-term quotes exist verbatim in the original request.
- **Vague Requirement Detection**: Flags subjective terms (such as `"fast"`, `"modern"`, `"simple"`) lacking measurable criteria.
- **Conflict Detection & Resolution**: Identifies contradictory requirements with evidence, severity, and persistent resolution states (`Unresolved`, `Resolved`, `Needs Client Clarification`).
- **Clarification Questions & Deliverables**: Prioritised High/Medium/Low questions and an interactive deliverables checklist derived strictly from confirmed requirements.
- **Document Upload**: Drag-and-drop or browse `.pdf` and `.docx` files (up to `5 MB`) plus `.txt` and `.md` files (up to `100 KB`), with editable extracted text before analysis.
- **Project Brief & PDF/DOCX Export**: Inline brief editing with unsaved-edit protection, live preview, Markdown download, and formatted PDF (`reportlab`) and DOCX (`python-docx`) export.
- **Analysis History & Guest Access**: Paginated per-user history with delete confirmations, plus server-side **Continue as Guest (Demo)** authentication.

---

## 📸 Screenshots

| Login | Sign Up |
|---|---|
| ![Login Page](Brief_images/Login.jpg) | ![Sign Up Page](Brief_images/Signup.jpg) |

| Dashboard | Requirement Analysis |
|---|---|
| ![Dashboard](Brief_images/Dashboard.png) | ![Requirement Analysis](Brief_images/My_Analysis2.png) |

| Conflict Detection | Generated Project Brief |
|---|---|
| ![Conflict Detection](Brief_images/conflict-detection.png) | ![Generated Project Brief](Brief_images/Project_Brief.png) |

---

## 5. Technology Stack

| Layer | Technologies |
|---|---|
| **Frontend** | React 19, Vite 7.3.8, React Router 7, Tailwind CSS 3.4, Axios, Lucide React |
| **Backend** | Python 3.12, Flask 3.1, Flask-CORS, Flask-Limiter, Pydantic v2, Gunicorn |
| **AI & Documents** | Google Gemini (`google-genai` 1.10.0), `pypdf`, `python-docx`, `reportlab` |
| **Database** | SQLite (local development), PostgreSQL via `psycopg` 3.2 (production) |
| **Testing & Linting** | Pytest 8.3.5, Vitest 5.1.2, React Testing Library (`jsdom`), Ruff |

---

## 6. Architecture Overview

```mermaid
flowchart LR
    UI["React + Vite Frontend"] -->|Cookie + X-CSRF-Token| API["Flask REST API<br/>(Auth, Limiter, CSRF)"]
    API -->|Users & Analyses| DB[("SQLite / PostgreSQL")]
    API -->|POST /api/documents/extract| EXT["PDF / DOCX Extractor"]
    API -->|POST /api/analyze| SVC["AnalysisService + GeminiClient"]
    SVC -->|Backend Key Only| GEM["Google Gemini API"]
    GEM -->|JSON| VAL["Evidence & Conflict Validator"]
    VAL -->|Validated Result| UI
    API -->|POST /api/analyses/:id/export| EXP["PDF / DOCX Exporter"]
```

In local development, Vite (`http://localhost:5173`) proxies `/api/*` requests to Flask (`http://127.0.0.1:5001`). In production on Render, `run.py` serves both `/api/*` and the built `frontend/dist` SPA from a single Python Web Service. See [Technical Details](docs/TECHNICAL_DETAILS.md) for the full folder tree and API table.

---

## 7. Getting Started

### Prerequisites
- Python `3.12.x`, Node.js `18+`, npm, Git, and a Google Gemini API key.

### 1. Clone the Repository (Windows PowerShell)

```powershell
git clone https://github.com/vishalvivek14332-source/Brief-Ready.git
cd Brief-Ready
```

### 2. Backend Setup (Terminal 1)

```powershell
cd backend
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
copy .env.example .env
```

Edit `backend/.env` and set `GEMINI_API_KEY`. Leave `DATABASE_URL` empty to use local SQLite (`backend/data/briefready.db`, initialized automatically on startup). To enable **Continue as Guest** locally, set `DEMO_ACCOUNT_ENABLED=true`, `DEMO_ACCOUNT_EMAIL`, and `DEMO_ACCOUNT_PASSWORD` in `backend/.env`.

Start the backend from `backend\`:

```powershell
.\.venv\Scripts\python.exe run.py
```

### 3. Frontend Setup (Terminal 2)

```powershell
cd frontend
npm install
npm run dev
```

Open **http://localhost:5173** in your browser.

---

## 8. Testing and Verification

| Check | Directory | Command | Verified Result |
|---|---|---|---|
| **Backend Suite** | `backend\` | `.\.venv\Scripts\pytest.exe -q` | **177 passed** (0 failed) |
| **Frontend Suite** | `frontend\` | `npm test` | **7 test files passed (32 tests)** (`jsdom`) |
| **Linter** | repo root | `ruff check backend` | **All checks passed!** (0 errors) |
| **Production Build** | `frontend\` | `npm run build` | **Succeeded** (`248.08 kB` / `78.20 kB` gzip entry chunk) |

- **Automated vs. Manual HTTP Verification:** In addition to the automated suites above, live local HTTP checks verified `/api/auth/demo`, `/api/auth/login`, PDF/DOCX document extraction, invalid/oversized upload rejections, PDF/DOCX brief exports, CSRF rejection (`403`), and cross-user isolation (`404`).
- **Browser Testing Limitation:** Automated real-browser Chrome click-through was not completed in this environment because Chrome remote debugging (`DevToolsActivePort`) was unavailable; UI behavior is verified via Vitest + React Testing Library (`jsdom`) and `vite build`.

---

## 9. Security and Known Limitations

- **Authentication & CSRF:** Passwords use Werkzeug hashing (`generate_password_hash`/`check_password_hash`) with `HttpOnly`, `SameSite=Lax` session cookies (`Secure=True` in production). Pre-authentication endpoints (`/api/auth/login`, `/api/auth/signup`, `/api/auth/demo-login`) are rate-limited; all authenticated mutating requests require `X-CSRF-Token`.
- **Guest Demo Security:** `GET /api/auth/demo` returns only `{ enabled: true/false }` without exposing credentials, and `POST /api/auth/demo-login` authenticates server-side. Seeded `[Demo Sample]` records and demo profile/password/deletion mutations are protected (`403`).
- **Data Isolation:** All `/api/analyses` queries filter strictly by `session["user_id"]`; `GEMINI_API_KEY` stays exclusively on the backend.
- **Known Limitations:** Self-service email password reset is not implemented; `Flask-Limiter` and the analysis cache are in-memory (`memory://`) for single-worker deployments; concurrent guests share the same demo `user_id`; AI outputs require human review.

---

## 10. Future Improvements and Team

- **Roadmap:** Signed email password-reset flow, Redis-backed rate limiting (`RATELIMIT_STORAGE_URI`) for multi-instance scaling, Playwright E2E CI tests, and isolated per-session guest sandboxes.
- **Team:** KOLONIA
- **Project Context:** CodeCrafters India Round 3 Build
