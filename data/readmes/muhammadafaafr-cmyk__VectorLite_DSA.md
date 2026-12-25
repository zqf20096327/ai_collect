# VectorLite

[![CI](https://github.com/muhammadafaafr-cmyk/VectorLite_DSA/actions/workflows/ci.yml/badge.svg)](https://github.com/muhammadafaafr-cmyk/VectorLite_DSA/actions/workflows/ci.yml)

**A local vector database engine built from first principles in Python — featuring a from-scratch HNSW graph, Okapi BM25 inverted index with Reciprocal Rank Fusion (Hybrid Search), Int8 Scalar Quantization, CRC32 Write-Ahead Logging (WAL), FastAPI REST API, Python SDK, and a developer console.**

> Originally created for Data Structures & Algorithms (BS CS, 3rd Semester — UET Lahore), then evolved into a clean, self-contained local vector database engine with real persistence, crash recovery, and benchmarks.
>
> **Complete Engineering Handbook (330 pages, 22 chapters):** Read or download [`Docs/VectorLite_Complete_Build_Guide.pdf`](Docs/VectorLite_Complete_Build_Guide.pdf) — a from-scratch walkthrough explaining every data structure, algorithm, mathematical proof, storage format, API route, UI component, bug postmortem, and viva defense question in this repository.

---

## Core Design Principle

Every core data structure inside [`src/vectorlite/core/`](src/vectorlite/core) is written from scratch — **zero** `heapq`, `functools.lru_cache`, `OrderedDict`, `faiss`, `hnswlib`, `chromadb`, or `networkx`:

| Component | Module | Complexity | Role |
| :--- | :--- | :---: | :--- |
| **HNSW Graph** | `core/hnsw.py` | `~O(log N)` avg | Multi-layer skip-graph ANN index with BLAS Gram-matrix heuristic pruning, contiguous float32 slab, thread-safe visitation markers, and bounded in-graph filtering |
| **Binary Heap & TopKSelector** | `core/binary_heap.py` | `O(log K)` / `O(1)` | Array-backed Min-Heap & Max-Heap with inlined hole-shifting and single-pass `replace_root` |
| **FNV-1a HashMap** | `core/hash_map.py` | `O(1)` avg | 64-bit FNV-1a separate-chaining table with dynamic power-of-2 resizing (`LF <= 0.75`) |
| **LRU Query Cache** | `core/lru_cache.py` | `O(1)` | Doubly-linked list + custom HashMap caching query responses; `O(1)` invalidation on writes |
| **BM25 Inverted Index & RRF** | `core/bm25.py` | `O(sum df_t)` | Okapi BM25 lexical index built on custom `HashMap` + `TopKSelector`, fused with HNSW via weighted Reciprocal Rank Fusion |
| **Int8 Scalar Quantization** | `core/quantization.py` | `O(N · D)` | Per-vector symmetric `float32` -> `int8` + `float32` scale (~3.96x vector compression, >0.999 mean cosine fidelity) |
| **Brute-Force Index** | `core/brute_force.py` | `O(N · D)` | Exact unit-normalized cosine baseline (`mat @ q`) for ground-truth Recall@K evaluation |

---

## Key Features

- **Hybrid Search (BM25 + HNSW via RRF):** Combines semantic retrieval (`BAAI/bge-small-en-v1.5`, 384-D) with exact lexical keyword matching (technical identifiers like `fnv-1a`, `c++`, `avl`, `o(log n)`) via configurable weighted Reciprocal Rank Fusion.
- **Int8 Scalar Quantization:** Optional per-collection symmetric Int8 storage (`vectors_int8.npy` + `vector_scales.npy`) cutting vector storage by **~3.96x** while preserving **>99% Recall@10** and full SHA-256 integrity checks.
- **Crash-Safe WAL & Auto-Compaction:** Append-only CRC32-verified Write-Ahead Log (`wal.jsonl`) with automatic tail-truncation recovery on load, atomic snapshot checkpointing (`.vlite`), and automatic HNSW compaction when soft-deleted tombstones exceed 25%.
- **Fast Document Ingestion & Inline Page Viewer:** Native PyMuPDF text extraction, multi-core **Fast OCR (Tesseract)** with SHA-256 disk caching for scanned PDFs, sentence-aware sliding-window chunking, and an inline PDF page renderer with query-term highlighting and Prev/Next navigation.
- **REST API, Python SDK & CLI:** Embedded FastAPI server (`vectorlite serve`), zero-dependency stdlib `VectorLiteClient`, and `vectorlite` CLI (`serve`, `ui`, `collections`, `compact`).
- **Dark Developer Console:** Clean 4-tab Streamlit console (**Query**, **Data & Ingest**, **Benchmarks**, **Index Inspector**) with HNSW layer pyramid, live LRU linked-list strip, HashMap bucket distribution, and side-by-side HNSW vs Exact Scan comparison.

---

## Architecture

```text
app.py                          Thin Streamlit Console Entry Point
src/vectorlite/
├── cli.py                      CLI: vectorlite serve | ui | collections | compact
├── api/
│   ├── server.py               FastAPI REST API (CRUD, HNSW/Hybrid/Exact search, WAL checkpoint)
│   ├── client.py               Zero-dependency HTTP Python SDK (VectorLiteClient)
│   └── schemas.py              Pydantic v2 request & response contracts
├── core/                       100% From-Scratch DSA Engine
│   ├── hnsw.py                 Multi-layer HNSW Graph + contiguous vector slab + Gram heuristic
│   ├── bm25.py                 Okapi BM25 Inverted Index + Reciprocal Rank Fusion (RRF)
│   ├── quantization.py         Per-vector symmetric Int8 Scalar Quantization
│   ├── binary_heap.py          Array-backed Min/Max BinaryHeap & TopKSelector
│   ├── hash_map.py             64-bit FNV-1a Separate-Chaining HashMap
│   ├── lru_cache.py            Doubly-Linked-List O(1) LRU Cache
│   ├── brute_force.py          Exact O(N x D) cosine baseline
│   └── distance.py             L2-normalized float32 dot-product math
├── engine/
│   ├── collection.py           Unified VectorCollection facade (HNSW + BM25 + HashMap + LRU + WAL)
│   └── benchmark.py            Recall@K, latency scaling, and warm-cache benchmark runner
├── storage/
│   ├── wal.py                  CRC32-protected NDJSON Write-Ahead Log & replay
│   ├── serializer.py           Atomic .vlite persistence (fp32 / int8 + SHA-256 checksums)
│   ├── collection_manager.py   Multi-collection workspace lifecycle manager
│   └── models.py               Slotted dataclasses (VectorRecord, DocumentMeta, FilterSpec)
├── ingestion/
│   ├── parsers.py              PyMuPDF native text + multi-core Fast OCR (Tesseract) + SHA-256 cache
│   ├── chunker.py              Sentence-aware sliding-window chunker (120w / 25w overlap)
│   ├── embedder.py             Lazy CPU BAAI/bge-small-en-v1.5 384-D embedder with query instruction
│   └── viewer.py               Inline PDF page renderer with query-term highlights
└── ui/                         Streamlit Developer Console (Query, Data & Ingest, Benchmarks, Inspector)
```

---

## Quick Start

Requires [`uv`](https://docs.astral.sh/uv/) (Python `3.12` and dependencies install automatically). For scanned PDF Fast OCR, install system `tesseract`.

```bash
# 1. Install dependencies
uv sync

# 2. Launch the Developer Console (http://127.0.0.1:8501)
uv run vectorlite ui

# 3. Or start the REST API server (OpenAPI docs at http://127.0.0.1:6333/docs)
uv run vectorlite serve --port 6333
```

### Python SDK Example

```python
from vectorlite import VectorLiteClient

client = VectorLiteClient("http://127.0.0.1:6333")
client.create_collection("notes", quantization="int8")

client.upsert_point(
    "notes",
    text="FNV-1a separate-chaining hash map achieves O(1) average point lookup.",
    topic="Hashing",
    tags=["fnv-1a", "hashmap"],
)

# Hybrid search (HNSW semantic + BM25 lexical via Reciprocal Rank Fusion)
res = client.search("notes", query="FNV-1a hash lookup", k=5, mode="hybrid")
for hit in res["hits"]:
    print(hit["rank"], round(hit["score"], 4), hit["text"])
```

---

## Measured Performance (384-D, CPU, Pure Python Core)

Measured locally on `N = 1,000` clustered 384-D unit vectors (`M = 16`, `ef_construction = 100`, `ef_search = 64`):

| Metric | Result | Notes |
| :--- | :---: | :--- |
| **HNSW Recall@10** | **99.2% – 100.0%** | Matches exact brute-force ground truth |
| **HNSW Query Latency (p50)** | **~1.60 ms** | Contiguous float32 slab + payload-bearing BinaryHeap |
| **Warm LRU Cache Hit** | **~0.02 ms** | `O(1)` HashMap + Doubly-Linked-List lookup |
| **Int8 Quantization Fidelity** | **>0.999 mean cosine** | **3.96x** smaller vector storage (`388 B` vs `1,536 B` / vec) |
| **Practical Scale Envelope** | **Up to ~10k–50k vectors** | Pure-Python in-RAM engine; ideal for personal docs & local apps |

---

## Verification & Quality Checks

```bash
# Verify zero forbidden libraries in custom DSA core
! grep -rnE "(^|\s)(import|from)\s+(heapq|functools.*lru_cache|collections.*OrderedDict|faiss|hnswlib|chromadb|networkx)" src/vectorlite/core/ --include="*.py"

# Lint and run the full test suite (67 tests)
uv run ruff check src/ tests/ app.py
uv run pytest -q
```
