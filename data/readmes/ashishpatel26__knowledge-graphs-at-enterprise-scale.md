<p align="center">
  <img src="docs/assets/stratakg-hero.svg" alt="stratakg pipeline: documents flow through ingest, parse, chunk, extract and resolve into a knowledge graph served by a REST API, an MCP server and GraphRAG" width="100%">
</p>

# stratakg

**Turn large volumes of enterprise documents into a trusted, queryable knowledge graph.**

`stratakg` is the companion code for the book *Knowledge Graphs at Enterprise Scale*. It is a working
document-to-graph **data layer**: PDF, DOCX, PPTX, HTML, text and scanned images go in; a knowledge graph
with provenance, a vector index, GraphRAG, a REST API and an MCP server for AI agents come out.

```
ingest ─► parse ─► chunk ─► extract ─► resolve ─► store ─► serve
(hash)   (any     (struct,  (rules +   (merge    (graph +  (REST, GraphRAG,
          format)  PII)      Claude)    log)      vectors)  MCP for agents)
```

Three promises run through every module:

- **Incremental**: a new or changed document updates the graph in place. No full rebuilds.
- **Traceable**: every edge records its source documents, chunk, page, evidence quote and extractor version.
- **Portable**: one `GraphStore` interface; NetworkX for laptops, Neo4j for production.

## Quickstart (2 minutes, no Docker, no API key)

```bash
git clone https://github.com/ashishpatel26/knowledge-graphs-at-enterprise-scale && cd stratakg
python -m venv .venv && source .venv/bin/activate
pip install -e ".[dev]"
stratakg quickstart --data-dir ./data
```

Then explore:

```bash
stratakg stats
stratakg search "Acme"
stratakg relations organization:acme-corporation
stratakg ask "Who supplies Acme Corporation?" --no-llm
stratakg eval                       # precision / recall / F1 vs the gold set
stratakg analytics                  # critical suppliers, communities
```

## The book

<img src="docs/assets/book-cover.png" alt="Book cover: Knowledge Graphs at Enterprise Scale" width="210" align="right">

This repository is the hands-on companion to **_Knowledge Graphs at Enterprise Scale: A hands-on guide in Python_** by Ashish.
The book explains the ideas in short chapters with about 60 diagrams; this repo is where you run them.

**[Read the book online, free](https://ashishpatel26.github.io/knowledge-graphs-at-enterprise-scale/)**, and run every
chapter's lab in your browser with nothing to install ([virtual labs](https://ashishpatel26.github.io/knowledge-graphs-at-enterprise-scale/labs/)).
The site is built from [`book/`](book/).

- **7 parts, 22 chapters, 8 appendices**, in plain language with a diagram for every key idea.
- **One lab per chapter**: every chapter has a folder in [`chapters/`](chapters/) with a short README and a
  `lab.py` that uses the same `stratakg` package you would deploy.
- **One running example**: fictional companies (Acme, Chipco, Beta GmbH, Northwind) across Markdown, HTML,
  DOCX and PPTX files, with a gold set to measure extraction quality.

| Part | Chapters | What you build |
|---|---|---|
| I. Foundations | 1-3 | why graphs, the ontology and schema, the package skeleton |
| II. Ingestion and parsing | 4-6 | idempotent ingest at volume, every format, chunking and the lexical graph |
| III. Extraction | 7-9 | a rules baseline, schema-strict LLM extraction, evaluation and cost |
| IV. Resolution and storage | 10-14 | entity resolution, master-data links, GraphStore, graph + vectors, incremental and temporal updates |
| V. Querying and serving | 15-17 | analytics, GraphRAG with citations, REST API and MCP server |
| VI. Scale and production | 18-21 | distributed workers, observability, security and multi-tenancy, deployment |
| VII. Capstone | 22 | the whole enterprise knowledge layer, end to end |

<br clear="right">

Turn on LLM extraction and cited answers with Claude:

```bash
export ANTHROPIC_API_KEY=...        # or: ant auth login
stratakg run samples/docs --llm
stratakg ask "Which suppliers does Acme depend on, and where are they?"
```

Or run everything on your own machine with an open model through [Ollama](https://ollama.com). No API key,
and no document leaves your network:

```bash
ollama pull qwen3:8b                       # any model that supports structured outputs
ollama pull nomic-embed-text               # optional: local embeddings
export STRATAKG_LLM_PROVIDER=ollama
export STRATAKG_OLLAMA_MODEL=qwen3:8b
export STRATAKG_OLLAMA_EMBED_MODEL=nomic-embed-text   # optional
stratakg run samples/docs
stratakg ask "Which suppliers does Acme depend on, and where are they?"
```

Ollama gets the same ontology prompt, the same JSON schema (through Ollama's `format` field), the same evidence
check and the same validation as Claude, so you can compare them on the gold set with `stratakg eval`.
Ollama in Docker: `docker compose -f deploy/docker-compose.yml --profile ollama up -d`.

## Repository map

| Path | What it is | Book chapter |
|---|---|---|
| `stratakg/schema/` | Pydantic models, DocumentIR, ontology loader + validator | 2 |
| `stratakg/core/` | Settings, plugin registry, interfaces, CLI | 3 |
| `stratakg/ingest/` | Content-addressed ingest, catalog with versions, connectors (folder, SEC EDGAR) | 4 |
| `stratakg/parse/` | PDF, DOCX, PPTX, HTML, text, OCR parsers + router | 5 |
| `stratakg/chunk/` | Structure-aware chunking, PII redaction, embeddings | 6 |
| `stratakg/extract/` | Rules extractor, schema-strict Claude and Ollama extractors, router | 7, 8, 9 |
| `stratakg/llm/` | LLM provider selection (Claude, Ollama, none) and the Ollama client | 8, 16 |
| `stratakg/eval/` | Gold-set P/R/F1 per relation, release gate | 9 |
| `stratakg/resolve/` | Blocking, scoring, clustering, reversible merge log | 10 |
| `stratakg/link/` | Crosswalks to master data (CRM, MDM) | 11 |
| `stratakg/store/` | GraphStore (NetworkX, Neo4j), vector index, outbox | 12, 13 |
| `stratakg/incremental/` | Chunk diffs, extraction cache (retraction lives in the store) | 14 |
| `stratakg/analytics/` | PageRank, communities, paths | 15 |
| `stratakg/retrieve/` | Local GraphRAG with citations, text-to-Cypher guardrails | 16 |
| `stratakg/serve/`, `stratakg/mcp/` | Service core, FastAPI, MCP server | 17 |
| `stratakg/pipeline/` | Local pipeline, queues, reliable workers | 1, 18 |
| `stratakg/observe/` | Metrics, cost, tracing, quality and consistency checks | 19 |
| `stratakg/security/` | Users, groups, ACL-aware reads | 20 |
| `deploy/` | Dockerfile, docker-compose (Neo4j, Redis, MinIO), Helm chart | 21 |
| `chapters/` | One folder per chapter: README + runnable `lab.py` | 1 to 22 |
| `samples/`, `gold/` | Fictional multi-format corpus and its gold labels | all |

## Working chapter by chapter

Every chapter folder has a short README (what you build, how to run it, what to check) and a `lab.py`:

```bash
python chapters/ch01_why_knowledge_graphs/lab.py
python chapters/ch14_incremental_temporal/lab.py
```

Labs write to `./data/labs/<chapter>` and never touch your main graph. Run all 22 with `make labs`; the full list is in [`chapters/README.md`](chapters/README.md).

## Production setup

```bash
cp .env.example .env                 # set STRATAKG_GRAPH_BACKEND=neo4j and a password
docker compose -f deploy/docker-compose.yml up -d
pip install -e ".[all]"
stratakg run samples/docs && stratakg serve
```

See `chapters/ch21_deploying/README.md` for Kubernetes with the Helm chart.

## Defaults (all swappable)

| Choice | Default |
|---|---|
| Graph database | NetworkX locally, Neo4j in production |
| LLM | Claude `claude-opus-5-5`; `claude-haiku-5-5` for easy chunks. Local: Ollama (`STRATAKG_LLM_PROVIDER=ollama`, default `qwen3:8b`) |
| Embeddings | Offline hashing embedder; swap for `sentence-transformers` or Ollama (`nomic-embed-text`) |
| Queue | In-memory for labs, Redis Streams for production |

## License

Apache-2.0. Sample documents are fictional.
