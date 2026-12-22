# GraphFlow AI — Stateful Multi-Agent Workflow & Checkpoint Time-Travel Debugger

[![Live Demo](https://img.shields.io/badge/Live%20Demo-Vercel-06b6d4?style=for-the-badge&logo=vercel)](https://langgraph-agent-studio-app.vercel.app)
[![FastAPI](https://img.shields.io/badge/FastAPI-0.115+-10b981?style=for-the-badge&logo=fastapi)](https://fastapi.tiangolo.com)
[![React + TypeScript](https://img.shields.io/badge/React%2018-TypeScript%205-3b82f6?style=for-the-badge&logo=react)](https://react.dev)
[![Tests](https://img.shields.io/badge/Pytest-21%20Passed-22d3ee?style=for-the-badge&logo=pytest)](#testing)

**GraphFlow AI** is a full-stack interactive debugger for **stateful cyclic multi-agent workflows** modeled after LangGraph `StateGraph` execution, **Self-Correcting Adaptive RAG**, **Human-in-the-Loop (HITL) checkpoint interrupts**, and **multi-layer LLM guardrails**.

---

## Key Capabilities

### 1. Deterministic Cyclic `StateGraph` Engine (`backend/app/graph_engine.py`)
- Executes a 7-node directed cyclic workflow with immutable typed state snapshots (`Checkpoint`) at every node transition:
  `START` → `input_guardrail` → `intent_router` → `hybrid_retriever` → `document_grader` ──(`low_relevance` & `retries < max_retries`)──▶ `query_rewriter` ↺ `hybrid_retriever` | ──(`relevant`)──▶ `grounded_synthesizer` → `output_guardrail` → `END`
- **Early Guardrail Short-Circuit**: Prompt injection, system-prompt exfiltration, and DAN jailbreak attempts terminate immediately at `input_guardrail → END` with zero wasted retrieval or synthesis latency.
- **Self-Correcting Adaptive RAG**: Built-in 14-document enterprise AI engineering corpus with pure-Python **Hybrid BM25 + Semantic Concept Overlap + Reciprocal Rank Fusion (RRF)** scoring. Vague queries (e.g., `"How do we stop voice lag?"`) score below threshold (`~0.38`), trigger `document_grader → query_rewriter → hybrid_retriever`, expand to domain terms (`LiveKit WebRTC VAD ASR LLM TTS voice latency under 500ms barge-in`), and raise relevance to `>0.90`.
- **Output PII Redaction**: Deterministic scanner masks emails, SSNs, API keys, phone numbers, and credit card numbers (`[REDACTED_EMAIL]`, `[REDACTED_SSN]`, `[REDACTED_API_KEY]`, etc.) with structured redaction audit trails.
- **Human-in-the-Loop (HITL) Interrupt Gates**: Optionally pause execution before `grounded_synthesizer` or `output_guardrail`, inspect state diffs, and resume via operator approval.

### 2. Time-Travel Checkpoint Scrubber & State Fork (`POST /api/graph/fork`)
- Scrub step-by-step across every immutable checkpoint (`Step 1..N`) with exact `before → after` state diffs and full JSON snapshots.
- Mutate any checkpoint's `rewritten_query`, `relevance_threshold`, `max_retries`, `enable_guardrails`, or `human_approved` flag and **Fork & Replay** into an alternate timeline with side-by-side branch delta comparison.

### 3. 10-Scenario Reliability & Guardrail Stress Suite (`POST /api/graph/benchmark`)
- Evaluates **5 canonical workflows** + **5 adversarial/edge workflows** (DAN jailbreak, vague bot hallucination, HITL interrupt gate, phone/card PII scrubbing, and out-of-domain safe abstention), reporting pass rate, self-correction recovery, guardrail accuracy, groundedness %, and P50/P95 graph latency.

---

## Architecture

```text
langgraph-agent-studio-app/
├── api/
│   └── index.py              # Vercel serverless entrypoint (FastAPI + built React SPA)
├── backend/
│   ├── app/
│   │   ├── corpus.py         # 14-doc enterprise corpus + BM25/Semantic RRF retriever
│   │   ├── graph_engine.py   # Cyclic StateGraph executor, checkpointing, fork, benchmark
│   │   ├── main.py           # FastAPI routes (/api/health, /api/scenarios, /api/graph/*)
│   │   └── schemas.py        # Pydantic v2 typed state snapshots & contracts
│   └── tests/
│       └── test_graphflow.py # 21 automated pytest tests (engine, API, Vercel entrypoint)
├── frontend/
│   ├── index.html            # Inter + JetBrains Mono fonts + inline SVG favicon
│   └── src/
│       ├── components/
│       │   ├── StateGraphCanvas.tsx  # Interactive SVG directed cyclic graph
│       │   ├── LiveDebuggerTab.tsx   # Scenario controls, scrubber, evidence & guardrails
│       │   ├── TimeTravelForkTab.tsx # Checkpoint mutation & side-by-side branch replay
│       │   └── BenchmarkSuiteTab.tsx # 10-scenario stress matrix & KPIs
│       ├── App.tsx
│       ├── api.ts
│       ├── types.ts
│       └── styles.css
├── requirements.txt
└── vercel.json
```

---

## API Endpoints

| Method | Endpoint | Description |
| :--- | :--- | :--- |
| `GET` | `/api/health` | Service health, graph node/edge count, corpus document count |
| `GET` | `/api/scenarios` | 5 one-click preset scenarios + full graph topology |
| `POST` | `/api/graph/run` | Execute `StateGraph`, returning checkpoints, state diffs, citations & guardrails |
| `POST` | `/api/graph/fork` | Fork execution from a selected checkpoint with mutated state overrides |
| `POST` | `/api/graph/benchmark` | Run the 10-scenario reliability & guardrail stress suite |

---

## Local Development

```bash
# Backend
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt pytest
uvicorn app.main:app --app-dir backend --reload --port 8000

# Frontend
cd frontend
npm ci
npm run dev
```

## Testing

```bash
pytest -v
```
