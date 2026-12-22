# GraphRAG-rs

GraphRAG-rs is a Rust toolkit for retrieving evidence and answering questions over documents. Use it as a [CLI](#quick-start), a [Rust library](#use-the-rust-library), or a [local REST service](#run-the-rest-service).

- **Pure RAG** retrieves passages directly from text or vector indexes. The Rust library exposes BM25, and the CLI's `evidence` command supports BM25 and BM25 + dense retrieval over prepared passages.
- **Hybrid GraphRAG** combines passage retrieval with entity and relationship context.

The default CLI workflow runs on UTF-8 text with local hash embeddings and rule-based extraction. It returns excerpts offline. Enable an LLM, such as a local llama.cpp server, for model-generated answers.

## Quick start

Run from a checkout with Rust 1.89 or newer. These commands index a sample document and reopen the saved workspace in a separate process.

```bash
cargo install --locked --path graphrag --features cli
workspace="$(mktemp -d)"

graphrag index examples/quickstart/document.txt --workspace "$workspace"
graphrag ask "Who maintains the Prisma project?" --workspace "$workspace"
```

The retrieved excerpt names Maria Rossi. To use your own documents, pass a UTF-8 text or Markdown file. Extract text from a PDF before using this path. See the [CLI guide](graphrag-cli/README.md) for configuration and the [graph-free evidence workflow](graphrag-cli/README.md#retrieve-evidence-from-technical-manuals).

## Tools and algorithms across the seven layers

![Seven pipeline layers. Pure RAG uses passage retrieval and skips graph extraction and construction.](book/src/assets/graphrag-pipeline.png)

| Layer | Standard pipeline | Additional options and entry points |
| --- | --- | --- |
| 1. Ingest | UTF-8 text and Markdown as text | REST JSON, Rust `Document` and pre-chunked passages, Markdown/HTML layout parsers, structured CSV/TSV and JSON/JSONL imports, optional RDF/Turtle and GraphML imports |
| 2. Chunk | Overlapping, sentence-aware passages with adjustable size and overlap | Rust APIs for hierarchical, boundary-aware, semantic, and Tree-sitter Rust chunking. Jina late chunking through its own client |
| 3. Embed | Model-free deterministic hash vectors | Multilingual E5 Small via llama.cpp for native retrieval. MiniLM-L6 via ONNX Runtime Web. Separate Rust adapters for Hugging Face and HTTP embedding providers |
| 4. Extract | Pattern-based entities and relationships | Single-pass LLM extraction, iterative gleaning, GLiNER/GLiNER2.5, and GLiNER entities with LLM relationship extraction |
| 5. Build and persist | Source-linked graph, same-name entity merging, incremental workspace | Curated graph entries, optional LLM alias merging, chapter summaries, and flat or hierarchical Leiden with extractive or LLM-enriched community reports |
| 6. Retrieve | Lexical overlap in sync Rust. Dense + BM25 rank fusion and graph traversal in async Rust and CLI | Graph-free BM25 and BM25 + dense fusion, cross-encoder reranking, HyDE, query decomposition, Personalized PageRank, and Local/Global search with Dynamic Community Selection and DRIFT |
| 7. Answer | Retrieved passages and source references | Direct LLM synthesis, per-passage map/reduce, budgeted Global map/reduce, and structured results with source IDs |

See the [pipeline guide](HOW_IT_WORKS.md) for supported entry points and settings.

## Use the Rust library

The `graphrag` facade exposes synchronous and async APIs. Run the checked examples from the repository root.

```bash
cargo run --locked --manifest-path examples/quickstart-sync/Cargo.toml
cargo run --locked --manifest-path examples/quickstart-async/Cargo.toml
```

Use `GraphRAG::quick_start_sync` and `ask_sync` for an in-process graph workflow, or `graphrag::retrieval::BM25Retriever` for graph-free lexical retrieval over your own passages. See the [facade guide](graphrag/README.md) for dependencies and features.

## Run the REST service

```bash
cargo run --locked -p graphrag-server --no-default-features
```

Open `http://127.0.0.1:8080/swagger` and use `POST /api/documents` to add text, then `POST /api/query` to search it without a graph. Configure a pipeline and build a graph to enable graph-backed retrieval. See the [server guide](graphrag-server/README.md) for API requests, persistence and the listener's trust boundary.

## Documentation

[Configuration templates](config/templates/README.md) · [Developer book](https://automataia.github.io/graphrag-rs/) · [WASM guide](graphrag-wasm/README.md) · [0.3 migration guide](book/src/reference/migration-0.2-to-0.3.md) · [MIT license](LICENSE)
