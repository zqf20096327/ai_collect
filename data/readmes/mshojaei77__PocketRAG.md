# PocketRAG

**Your documents. Your machine.**

[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)

Lightweight local PDF question answering with Ollama, FAISS and reusable document embeddings.

> Status: existing prototype under active refinement. Current features are based on the source tree; no new runtime tests were run for this documentation change.

## What it does

PocketRAG is a small Python reference implementation of retrieval-augmented generation for local documents. Unlike a full research workspace, it concentrates on a minimal ingestion, indexing, retrieval and answer-generation loop.

- Read text-layer PDFs from a local knowledge directory.
- Split text into overlapping chunks and embed them through Ollama.
- Index and retrieve document chunks with FAISS; reuse cached embeddings.
- Generate an answer using a local Ollama model.

```mermaid
flowchart LR
  A[Local PDFs] --> B[Text extraction and chunks]
  B --> C[Ollama embeddings]
  C --> D[FAISS index]
  E[Question] --> D
  D --> F[Ollama generation]
  F --> G[Answer]
```

## Quick start

Install [Ollama](https://ollama.com/) and start its local service. Use a compatible Python environment.

```bash
git clone https://github.com/mshojaei77/PocketRAG.git
cd PocketRAG
python -m venv .venv
```

Activate the environment (`source .venv/bin/activate` on POSIX or `.venv\Scripts\Activate.ps1` in PowerShell).

```bash
python -m pip install -r requirements.txt
ollama pull nomic-embed-text
ollama pull gemma3:1b
```

Place authorized text-layer PDFs in `knowledge_base/`. Set the question in the `main()` function of [rag.py](rag.py), then run:

```bash
python rag.py
```

**Important:** this is a source-derived setup, not a freshly tested installation. Verify dependency and model compatibility. The legacy implementation permits dangerous FAISS deserialization. Do not load downloaded, shared or untrusted index files (including bundled caches unless independently verified); use a clean, trusted local cache directory.

## Configuration

| RAGConfig setting | Existing default |
| --- | --- |
| Embedding model | nomic-embed-text |
| Generation model | gemma3:1b |
| Chunk size / overlap | 1000 / 50 |
| Retrieved chunks | 2 |
| Embedding batch size | 10 |

## Scope and limitations

The current prototype is designed for local Ollama use, not a cloud service. It does not provide verified page citations, OCR, an interactive chat UI, hybrid retrieval or an independently measured accuracy guarantee. Text may be sent to a remote service if you change the endpoint. Treat document text as untrusted evidence. Do not assume the included PDF or prebuilt indexes have redistribution clearance.

## Project map

- [rag.py](rag.py): configuration, ingestion, indexing and query flow.
- [requirements.txt](requirements.txt): current Python dependencies.
- `knowledge_base/`: local source PDFs.
- `embeddings/`: local cache artifacts.

The project was previously named ollama_rag. Existing Python entry points remain unchanged.

## Roadmap and contribution

See [ROADMAP.md](ROADMAP.md), [engineering instructions](AGENTS.md), [CONTRIBUTING.md](CONTRIBUTING.md) and [SECURITY.md](SECURITY.md). New capabilities in the roadmap are planned, not shipped.

## License

[MIT](LICENSE) for original project code and documentation. Third-party dependencies and source data retain applicable rights.
