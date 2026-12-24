# Medical Graph RAG Explorer

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Python 3.11+](https://img.shields.io/badge/python-3.11+-blue.svg)](https://www.python.org/downloads/)
[![Tests](https://github.com/Chrisolande/Medical-Research-Assistant/actions/workflows/main.yml/badge.svg)](https://github.com/Chrisolande/Medical-Research-Assistant/actions/workflows/main.yml)
[![Code Quality](https://github.com/Chrisolande/Medical-Research-Assistant/actions/workflows/code-quality.yml/badge.svg)](https://github.com/Chrisolande/Medical-Research-Assistant/actions/workflows/code-quality.yml)
[![uv](https://img.shields.io/endpoint?url=https://raw.githubusercontent.com/astral-sh/uv/main/assets/badge/v0.json)](https://github.com/astral-sh/uv)
[![Ruff](https://img.shields.io/endpoint?url=https://raw.githubusercontent.com/astral-sh/ruff/main/assets/badge/v2.json)](https://github.com/astral-sh/ruff)

A library-first biomedical Graph RAG system combining **Qdrant local vector search + SQLite FTS5 BM25 hybrid retrieval**, **FlashRank reranking**, an **IDF-weighted bipartite `Chunk <-> Entity/MeSH` knowledge graph with Personalized PageRank**, and **single-call streaming synthesis** via any OpenAI-compatible LLM (DeepSeek, Ollama, LM Studio, vLLM, or a Kaggle proxy) with inline `[PMID]` citations.

---

## Architecture

1. **Ingestion (`pubmed.py`, `ingest.py`):** Async `httpx` + `defusedxml` client for NCBI E-utilities with strict pre-request rate limiting (`2.8 req/s` default, `9 req/s` with `NCBI_API_KEY`) and retry on 429/5xx. Abstracts <= 1,500 chars stay intact to preserve clinical context.
2. **Embedded Hybrid Store (`store.py`):** Single `SentenceTransformer` pass (`abhinand/MedEmbed-large-v0.1`, 1024-dim; runs on Kaggle CUDA in GPU mode) persisted in **Qdrant (local mode)** + stdlib **SQLite FTS5** (Okapi BM25), fused with RRF and idempotent upserts (zero `pickle`, CPU-friendly without AVX2).
3. **Bipartite Knowledge Graph (`graph.py`):** Extracts biomedical entities via the **OpenMed SuperClinical** ensemble (`DiseaseDetect-434M`, `ChemicalDetect-184M`, `GenomeDetect-434M` on Kaggle CUDA GPU; falls back to `d4data/biomedical-ner-all` locally) merged with MeSH terms and links `Chunk <-> Entity` in `O(mentions)` time, plus sparse top-k semantic edges via Qdrant (`O(N log N)`). Entity edges are IDF-weighted and persisted atomically as JSON.
4. **Single-Pass Graph Retrieval (`retriever.py`):** Qdrant + FTS5 hybrid RRF search -> single **FlashRank** cross-encoder reranker -> **NetworkX Personalized PageRank** over the bipartite graph to pull multi-hop evidence within a character budget (zero LLM calls during traversal).
5. **Streaming Generation & Caching (`generator.py`, `cache.py`):** Direct `openai` SDK targeting DeepSeek or any OpenAI-compatible endpoint (`1` streaming LLM call per uncached query) backed by **`diskcache`** exact caching (keyed on query, corpus version, and model) with optional **Qdrant** semantic caching.
6. **Interactive UI (`app.py`, `viz.py`):** Streamlit dashboard with sidebar LLM endpoint switching, interactive **Apache ECharts** bipartite subgraph visualization, Evidence Matrix table, Claim Support audit, and PubMed/ClinicalTrials.gov citation cards.

---

## Project Structure

```text
Medical-Research-Assistant/
├── app.py                         # Streamlit chat & ingestion UI
├── scripts/
│   └── seed_corpus.py             # CLI corpus seeder (JSON or live PubMed)
├── medical_graph_rag/
│   ├── settings.py                # pydantic-settings runtime config
│   ├── models.py                  # Pydantic domain models
│   ├── pubmed.py                  # Async rate-limited NCBI E-utilities client
│   ├── ingest.py                  # Unified JSON loader & sentence chunker
│   ├── store.py                   # Qdrant local + SQLite FTS5 hybrid store
│   ├── graph.py                   # Bipartite Chunk <-> Entity graph + PPR
│   ├── retriever.py               # Hybrid -> FlashRank -> PPR retriever
│   ├── cache.py                   # diskcache exact + optional Qdrant semantic cache
│   ├── generator.py               # Direct OpenAI-SDK streaming LLM client
│   ├── pipeline.py                # MedicalGraphRAG facade
│   └── viz.py                     # Interactive Apache ECharts & Plotly viz
└── tests/                         # Fast deterministic pytest suite + sample fixture
```

---

## Quickstart

**Requirements:** Python 3.11+ and a DeepSeek API key.

```bash
git clone https://github.com/Chrisolande/Medical-Research-Assistant.git
cd Medical-Research-Assistant
uv sync --extra dev --extra test
```

Create `.env`:

```env
DEEPSEEK_API_KEY=your_deepseek_key_here
NCBI_EMAIL=your@email.com
# Optional: raises NCBI PubMed rate limit from ~3 req/s to ~9 req/s
# NCBI_API_KEY=your_ncbi_key
```

Seed the local index (optional; you can also load directly from the Streamlit sidebar):

```bash
# Seed from the bundled 20-article fixture
uv run python scripts/seed_corpus.py

# Or fetch live PubMed articles
uv run python scripts/seed_corpus.py --pubmed-query "metformin diabetes inflammation" --max-results 50 --email your@email.com
```

Launch the app:

```bash
uv run streamlit run app.py
```

---

## Benchmarks (`scripts/eval_rag.py`)

Measured on the **50-query golden set** (`tests/fixtures/golden_eval_50.json`: 35 single-doc + 15 multi-doc rare MeSH) over **200 real PubMed articles** (`tests/fixtures/eval_corpus_200.json`, 319 chunks) using **`abhinand/MedEmbed-large-v0.1`** on Kaggle T4 CUDA:

| Retrieval Mode | Recall@5 | MRR@5 |
|---|---:|---:|
| `vector_only` | 0.817 | 0.845 |
| `hybrid_rrf` (Qdrant + SQLite FTS5) | **0.897** | **0.887** |
| `hybrid_plus_ppr` (Hybrid + Bipartite PPR) | 0.887 | 0.880 |

Hybrid RRF improves Recall@5 by **+8.0 pts** and MRR@5 by **+4.2 pts** over dense vector search alone. Run `.venv/bin/python scripts/eval_rag.py` to reproduce on your environment.

---

## Development

```bash
# Run test suite
uv run pytest --cov=medical_graph_rag --cov-report=term-missing

# Lint, format, and type check
uv run ruff check . && uv run mypy medical_graph_rag/

# Complexity and security checks
uv run radon cc app.py medical_graph_rag/ -s --min C
uv run bandit -r medical_graph_rag/ app.py -c pyproject.toml -ll
```

---

## License

MIT. See [LICENSE](LICENSE).
