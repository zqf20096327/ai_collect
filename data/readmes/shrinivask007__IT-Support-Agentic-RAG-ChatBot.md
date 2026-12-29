# Enterprise IT Support Agentic RAG Chatbot

An agentic **Retrieval-Augmented Generation (RAG)** assistant for internal IT support. It combines an internal knowledge base (**Pinecone** + HuggingFace embeddings) with live web results (**Tavily**) through a **LangGraph** workflow, produces grounded answers with inline citations, and exposes a full execution trace inside a modern **React** chat UI.

![Python](https://img.shields.io/badge/Python-3.14+-3776AB?logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-Backend-009688?logo=fastapi&logoColor=white)
![LangGraph](https://img.shields.io/badge/LangGraph-Agentic%20Workflow-1C3C3C)
![React](https://img.shields.io/badge/React-18-61DAFB?logo=react&logoColor=black)
![Vite](https://img.shields.io/badge/Vite-6-646CFF?logo=vite&logoColor=white)
![Pinecone](https://img.shields.io/badge/Pinecone-Vector%20DB-000000?logo=pinecone&logoColor=white)

---

## 🎬 Demo Recording

[![RAG project demo preview](Public/RAG_Demo_Preview.gif)](Public/RAG_Project_Compressed.mp4)

▶️ [Watch the full RAG project recording (4 min)](Public/RAG_Project_Compressed.mp4) (runs the full flow: query → typing loader → grounded answer with inline citations and workflow trace)

### Interface Overview
![IT Support RAG chat interface](Public/Screenshot%201.png)

### Grounded Answer with Inline Citations & Workflow Trace
![Chat response with citations](Public/Screenshot%202.png)

> All screenshots and the demo recording are stored in the [`Public/`](Public) folder. The workflow trace, citations panel, and architecture graph are shown side by side in the [Architecture](#-architecture) section below.

---

## ✨ Features

- **Agentic LangGraph pipeline** — deterministic multi-node workflow with conditional routing, compiled with an in-memory `MemorySaver` checkpointer for per-session (`thread_id`) conversation state.
- **Two-stage retrieval**
  - **Internal KB** — PDF / DOCX / TXT documents chunked and embedded into **Pinecone** serverless (`all-MiniLM-L6-v2`, 384-dim, cosine).
  - **Live Web** — **Tavily** search with Off / Auto / On modes, user-configurable similarity threshold for Auto routing, and configurable max results.
- **PII Guardrail** — regex-based redaction of emails, phone numbers, SSNs, credit cards, Aadhaar, and PAN before retrieval. The UI surfaces `pii_detected: true/false`.
- **Grounded synthesis with LLM fallback chain** — LiteLLM tries the primary model (Gemini) and automatically falls back to Groq and OpenRouter on failure.
- **LLM response caching** — LiteLLM's local in-memory exact-match cache (`Cache(type="local")`) with a 1-hour TTL (`cache={"ttl": 3600}`). Identical prompts return instantly without calling the provider; the workflow trace labels cached responses with `(cache hit)`.
- **Inline citations** — sources are numbered `[1]`, `[2]`, … in the prompt and rendered in the UI as `[KB-xx.x%]` / `[WB-xx.x%]` pills with match scores.
- **Full observability** — every node appends a trace card (`heading` + `text`) showing retrieved chunk counts, average similarity, model used (and cache-hit status), and citation mapping.
- **Document upload & ingestion** — drag-and-drop upload from the UI (`POST /api/upload`) or batch ingestion from the CLI.
- **Polished React UI** — Demo mode (no backend needed) vs. Live API toggle (starts in **Live API** mode), collapsible sidebars, citation filters, payload preview modal, session management (`thread_id`), and copy-to-clipboard.
- **Tavily web search with Off / Auto / On modes** — `Off` skips web search, `On` always calls Tavily, and `Auto` calls Tavily only when the top Pinecone match score falls below the user-configurable **Similarity Threshold** (`similarity_threshold`, default `60%`). The routing reason (e.g., `auto: top KB match 53.7% < 60.0% threshold`) is recorded in the workflow trace.
- **Threshold-aware context filtering** — In `Auto` mode, Pinecone chunks below the similarity threshold are excluded from the prompt and citations so weak local matches cannot outrank live web results; configurable `tavily_max_results` controls how many web results are added.

---

## 🏗️ Architecture

### Workflow, Citations & Architecture at a Glance

| 🧭 Workflow Track | 📚 Citations Panel | 🏗️ LangGraph Architecture |
|:---:|:---:|:---:|
| <img src="Public/Screenshot%203.png" alt="Workflow Track" width="280" /> | <img src="Public/Screenshot%204.png" alt="Citations Panel" width="280" /> | <img src="graph.png" alt="LangGraph Architecture Graph" width="150" /> |
| **Workflow Track** — step-by-step agent execution trace with per-node status and routing reason | **Citations Panel** — filterable knowledge base (KB) and web (WB) sources with match scores | **LangGraph Architecture** — compiled workflow graph ([`graph.png`](graph.png)) |

The compiled LangGraph diagram is committed at [`graph.png`](graph.png).

### Workflow Nodes

| Node | Responsibility |
|---|---|
| `pii_guardrail` | Detects and masks PII in the incoming query; records `pii_detected` in the trace. |
| `pinecone` | Embeds the sanitized query and retrieves the top-K matching chunks from Pinecone with % scores. |
| `web_search` | Conditionally (when `web_search_mode` is `on`, or `auto` and the top KB match falls below `similarity_threshold`) fetches live Tavily results with % scores and logs the routing reason in the trace. |
| `generate` | Combines Pinecone + Tavily context into a numbered prompt, calls LiteLLM with fallbacks and local exact-match caching (1-hour TTL), and returns a grounded answer, citations, and trace. Cached calls are marked `(cache hit)`. |

### Data Flow

```text
Upload / CLI ingest                         Chat request
        │                                       │
        ▼                                       ▼
 load (.pdf/.txt/.docx)                 POST /api/chat
        │                                       │
 chunk (800 / overlap 150)             pii_guardrail (mask PII)
        │                                       │
 embed (all-MiniLM-L6-v2, 384d)        pinecone retrieval (top_k)
        │                                       │
   Pinecone index  ◄───────────────────  web_search (Tavily, optional)
  (`rag-index`)                                 │
                                          generate (LiteLLM fallbacks + local cache)
                                                │
                                    answer + citations + workflow_trace
```

---

## 🧰 Tech Stack

| Layer | Technology |
|---|---|
| Orchestration | LangGraph, LangChain |
| LLM Gateway | LiteLLM (Gemini → Groq → OpenRouter fallback + local in-memory cache) |
| Embeddings | `sentence-transformers/all-MiniLM-L6-v2` via `langchain-huggingface` |
| Vector DB | Pinecone (serverless, 384-dim, cosine) |
| Web Search | Tavily |
| Backend | FastAPI, Uvicorn, Pydantic |
| Document Loaders | pypdf, docx2txt, LangChain text splitters |
| Frontend | React 18, Vite 6, lucide-react, plain CSS |
| Package Manager | `uv` (Python), `npm` (Frontend) |

---

## 📁 Project Structure

```text
IT-Support-Agentic-RAG-ChatBot/
├── backend/               # Backend docs: backend/README.md
│   ├── api.py            # FastAPI app: /api/chat, /api/upload, /health, /v1/models, CORS
│   ├── config.py         # Env vars (loads backend/.env), model fallback list, embedding settings
│   ├── graph.py          # LangGraph state, nodes, routing, LiteLLM cache setup, compiled graph
│   ├── guardrails.py     # PII detection & masking regexes
│   ├── ingest.py         # Load → chunk → embed → upsert into Pinecone
│   ├── vector_db.py      # Pinecone index creation & similarity search
│   ├── web_search.py     # Tavily search wrapper
│   ├── main.py           # CLI runner (`ask_rag`) for quick testing
│   ├── graph.png         # Compiled workflow diagram
│   └── data/             # Sample source documents (HR, remote work, security policies)
├── Frontend/
│   ├── index.html
│   ├── package.json
│   ├── vite.config.js
│   └── src/
│       ├── App.jsx       # Top-level state, handlers, layout
│       ├── api.js        # fetch helpers (/api/chat, /api/upload)
│       ├── config.js     # API base URL, endpoints, model/index names
│       ├── data.js       # Demo-mode sample response, files, workflow
│       ├── styles.css    # Plain CSS styling
│       └── components/
│           ├── Header.jsx       # Branding, Demo/Live toggle, thread_id, New Chat
│           ├── Sidebar.jsx      # KB upload, Pinecone Top-K, Tavily mode/threshold
│           ├── ChatArea.jsx     # Messages, inline citation pills, composer
│           ├── RightPanel.jsx   # Workflow Track & filterable Citations
│           └── PayloadModal.jsx # /api/chat request preview modal
├── Public/               # Screenshots + RAG project recording used in this README
├── pyproject.toml        # Python project metadata & dependencies (uv)
├── requirements.txt      # pip-compatible dependency list
├── uv.lock               # Locked Python dependency versions
└── README.md
```

---

## 🚀 Getting Started

> 📚 **More details:** separate README files for the backend and frontend live in their folders — see [`backend/README.md`](backend/README.md) for API endpoints, guardrails, and backend internals, and [`Frontend/README.md`](Frontend/README.md) for frontend setup and structure.

### Prerequisites

- Python **3.14+** and [`uv`](https://docs.astral.sh/uv/)
- Node.js **18+** and `npm`
- API keys for: **Pinecone**, **Tavily**, and at least one LLM provider (**Google Gemini**, **Groq**, or **OpenRouter**)

### 1. Configure the Backend Environment

Create `backend/.env` (or copy `backend/.env.example`) with the following variables:

```env
# Pinecone (Vector DB)
PINECONE_API_KEY=your_pinecone_api_key
PINECONE_ENVIRONMENT=us-east-1
PINECONE_INDEX_NAME=rag-index

# Tavily (Web Search)
TAVILY_API_KEY=your_tavily_api_key

# Embeddings & retrieval
DOC_SOURCE_DIR=data
EMBED_MODEL=sentence-transformers/all-MiniLM-L6-v2
RAG_TOP_K=4
DEFAULT_SIMILARITY_THRESHOLD=60

# LLM providers (LiteLLM fallback chain: Gemini -> Groq -> OpenRouter)
GOOGLE_API_KEY=your_google_api_key
GROQ_API_KEY=your_groq_api_key
OPENROUTER_API_KEY=your_openrouter_api_key
```

> `PINECONE_INDEX_NAME` defaults to `rag-index` and `PINECONE_ENVIRONMENT` sets the Pinecone region (`us-east-1`). The index is created automatically (AWS, cosine, 384 dims) on first use if it does not exist.
>
> `RAG_TOP_K` is the default retrieval depth (the UI/API `pinecone_top_k` overrides it per request), and `DEFAULT_SIMILARITY_THRESHOLD` is the default Auto-mode web-search cutoff (`0–100`).
>
> `backend/config.py` loads `backend/.env` relative to itself, so the backend works regardless of the working directory you launch it from.

> **LLM caching:** `backend/graph.py` enables LiteLLM's local in-memory exact-match cache (`litellm.cache = Cache(type="local")`) and passes `cache={"ttl": 3600}` to the completion call. Repeated identical prompts are served from memory for 1 hour (no provider call, no cost) and marked `(cache hit)` in the workflow trace. The cache is per-process in memory, so it is cleared when the backend restarts.

### 2. Install Python Dependencies

From the project root:

```bash
uv sync
```

### 3. Ingest Documents

Sample policies are already in `backend/data/` (`HR-Policy.pdf`, `Remote_Working_Policy.pdf`, `IT-Security-Policy-2026.pdf`). To ingest them into Pinecone:

```bash
cd backend
uv run python ingest.py
```

`ingest.py` accepts either a single file or a folder path via `ingest_documents(path)`. You can also upload documents directly from the UI.

### 4. Run the Backend (FastAPI)

From the project root:

```bash
uv run uvicorn api:app --reload --app-dir backend
```

- **API:** http://127.0.0.1:8000/
- **Swagger UI:** http://127.0.0.1:8000/docs
- **ReDoc:** http://127.0.0.1:8000/redoc

### 5. Run the Frontend

```bash
cd Frontend
npm install
npm run dev
```

Open the Vite dev URL (default http://localhost:5173).

By default the UI starts in **Live API** mode (`demoMode` is `false` in `Frontend/src/App.jsx`). Click the **Live API** badge in the header to switch to **Demo Mode** (static sample data, no backend required).

> While waiting for a response, the chat displays an assistant bubble with three bouncing dots (typing indicator) and auto-scrolls to keep it visible.

To point the frontend at a different backend, edit `Frontend/src/config.js`:

```js
export const API_BASE_URL = 'http://localhost:8000';
export const CHAT_ENDPOINT = '/api/chat';
export const UPLOAD_ENDPOINT = '/api/upload';
```

---

## 🚀 Future Improvements

- **Evaluation** — golden-set accuracy and citation validation tests.
- **Confidence gate** — low-score answers clarify or escalate to human support.
- **PII scrubbing** — output-side and ingest-time redaction.
- **SQLite memory** — persist chat history and support follow-up questions.
- **Smart web routing** — auto-enable Tavily on low KB scores or recency queries.
- **Cache invalidation** — document-version salt; Redis for multi-worker setups.
- **Injection guardrails** — input limits, off-topic detection, link filtering.
- **Source metadata** — web publish dates and KB document versions.
- **Prompt versioning** — regression runs across Gemini, Groq, and OpenRouter.

---

## 🔍 Troubleshooting

| Issue | Fix |
|---|---|
| `ModuleNotFoundError: guardrails` / `config` | Run the backend with `--app-dir backend` from the root, or from inside `backend/`. |
| Frontend shows "Request failed" | Ensure FastAPI is running at `http://localhost:8000` and the header badge is set to **Live APP** (not Demo Mode). |
| LLM errors on a provider | LiteLLM automatically falls back across `LLM_MODELS` in `backend/config.py` (Gemini → Groq → OpenRouter); make sure the corresponding API keys are set. |
| Stale/outdated cached answer | LiteLLM caches identical prompts in memory for 1 hour. Restart the backend (or change the prompt/parameters) to bypass the cache. |
| Pinecone index missing | It is created automatically on first use; verify `PINECONE_API_KEY` is valid. |
| Upload rejected | Only `.pdf`, `.txt`, and `.docx` are supported. |
| CORS errors | `backend/api.py` allows only `http://localhost:5173` and `http://127.0.0.1:5173` by default. Add your frontend origin to `allow_origins` if you run Vite on a different host/port. |

---

## 📝 Notes

- `backend/graph.py` previously wrote `graph.png` on import; that auto-generation is now commented out, so the committed `graph.png` / `backend/graph.png` are used as-is.
- The cache in `backend/graph.py` is in-memory (`Cache(type="local")`); switch to a Redis-backed cache in `litellm.cache` if you need shared/persistent caching across workers.
- `uv.lock` pins exact Python dependency versions for reproducible installs; commit it to Git.
- Remember to keep `backend/.env` out of version control and rotate API keys if they are ever shared.
