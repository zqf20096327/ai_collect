<div align="center">

<br>

<h1>
  <img src="https://raw.githubusercontent.com/kyrillosishak/Domicile/main/assets/logo.png" alt="Domicile Logo" height="120" align="center"/>
</h1>

**Your data, domiciled on your device.**

<br>

On-prem privacy, in the browser — vector database, RAG, and local LLM. 

All processing stays client-side, with zero egress.

[![npm](https://img.shields.io/npm/v/@kyrillosishak/domicile)](https://www.npmjs.com/package/@kyrillosishak/domicile)
[![License](https://img.shields.io/badge/license-MIT-blue)](./LICENSE)

</div>

---

## Why Domicile?

Domicile is a private AI stack — vector database, RAG, and a local LLM that runs entirely in the browser. On-prem-grade data custody and privilege protection, without the on-prem infrastructure. Your documents never leave their legal residence.

- **Private**: Data never leaves the device — zero egress, zero third-party processors
- **Fast**: WebGPU acceleration with WASM SIMD fallback
- **Free**: Zero cloud costs, no API keys, no per-seat fees
- **Complete**: Vector DB + embeddings + dual LLM + RAG with citations
- **Offline**: Works without internet after initial load

## Quick Start

```bash
npm install @kyrillosishak/domicile
```

```typescript
import { createDomicile } from '@kyrillosishak/domicile';

// A private, in-browser custody layer (auto-selects WebGPU or WASM)
const db = await createDomicile({
  storage:    { dbName: 'matter-files' },
  dimensions: 384,
  metric:     'cosine',
  embedding:  { model: 'Xenova/all-MiniLM-L6-v2' },
});

await db.insert({
  text: 'Privileged communication — attorney work product',
  metadata: { matter: 'M-204', privilege: 'true' },
});

const results = await db.search({ text: 'summary of work product', k: 5 });
console.log(results);
```

## Features

- **Vector Database & Persistent Custody**: Persistent client-side storage in IndexedDB (`IndexedDBStorage`) and atomic Node.js disk custody (`FileStorage`) with a pure-TypeScript HNSW graph index (Malkov–Yashunin diversity heuristic, real similarity scores, non-rebuilding deletes).
- **At-Rest Encryption (`EncryptedStorage`)**: WebCrypto AES-256-GCM encryption wrapping any `StorageManager` with PBKDF2-SHA256 key derivation (210,000 default iterations), fresh 96-bit IVs and AAD binding per record and index write, zero plaintext or embedding leakage to inner storage, and explicit `zeroize()`.
- **Multi-Format Document Parsing (`parseDocument`)**: Zero-dependency client and Node extractor for `.pdf`, `.docx`, `.eml`, `.html`, `.md`, `.csv`, `.json`, and `.txt` returning normalized text, per-page chunks, and structured metadata.
- **Local Embeddings**: Transformers.js with WebGPU acceleration and a WASM fallback. Model weights cached on-device, so repeat queries never reach the network.
- **Dual LLM Runtime**: WebLLM for GPU-fast inference, Wllama for CPU portability — automatic fallback so generation works on any workstation.
- **RAG with Grounded Citations & Abstention**: Hybrid BM25 + dense retrieval (RRF), optional cross-encoder reranking, inline `[n]` citation marking (`citation.cited`), streaming citations on completion, and configurable `minScore` abstention (`result.metadata.abstained`) so weak matches abstain instead of hallucinating.
- **Live Residency Telemetry (`ResidencyGuard`)**: Enabled by default across browser and Node environments; instruments `fetch`, `XMLHttpRequest`, `navigator.sendBeacon`, and `WebSocket`, restricts outbound egress to allowlisted model-weight hosts, and exposes `getMetrics()`, `getAuditLog()`, and `onEvent()`.
- **MCP Integration**: Expose your custody layer as Model Context Protocol tools (`stdio`, `sse`, `streamable-http`) with optional non-bypassable per-matter scoping — wire Domicile into Claude Desktop and agent stacks.

## For Whom

**Law Firms & Legal Teams** — Sensitive matter files, privileged communications, and client data never leave the workstation. Domicile runs RAG and generation locally, so attorney-client privilege is never routed through a third-party cloud. GDPR-compliant by construction, works offline.

**Integration & Infra Teams** — The custody layer you offer clients who want on-prem guarantees without on-prem capital expense. Ship it inside their app, configure residency, walk away — no servers to run, no data plane to secure.

## Core Features

### Vector Search
```typescript
import type { IndexStats } from '@kyrillosishak/domicile';

// Retrieval with metadata filtering
const results = await db.search({
  text: 'indemnification clauses',
  k: 10,
  filter: { field: 'matter', operator: 'eq', value: 'M-204' },
});

for (const r of results) {
  console.log(r.score.toFixed(3), r.metadata);
}

// Direct lookup and custody state inspection
const record = await db.get(results[0].id);
const stats: IndexStats = await db.stats();
console.log(record?.id, stats.vectorCount, stats.memoryUsage);
```

### At-Rest Encryption & Persistent Node Custody
```typescript
import {
  createDomicile,
  EncryptedStorage,
  FileStorage,
} from '@kyrillosishak/domicile';

// Atomic disk custody in Node.js (or pass IndexedDBStorage in the browser)
const disk = new FileStorage({ directory: './custody/matter-204' });

// Wrap any StorageManager with WebCrypto AES-256-GCM at-rest encryption
const encrypted = new EncryptedStorage({
  storage: disk,
  passphrase: process.env.MATTER_PASSPHRASE!,
});

const db = await createDomicile({
  storageAdapter: encrypted,
  dimensions: 384,
  metric: 'cosine',
  embedding: { model: 'Xenova/all-MiniLM-L6-v2' },
});

// Zeroize key material from memory when closing a matter session
await db.dispose();
encrypted.zeroize();
```

### Multi-Format Document Parsing
```typescript
import { parseDocument } from '@kyrillosishak/domicile';

// Supports .pdf, .docx, .eml, .html, .md, .csv, .json, and .txt with zero dependencies
const parsed = await parseDocument({
  name: 'engagement-letter.pdf',
  content: pdfArrayBuffer,
});

console.log(parsed.metadata.format, parsed.metadata.pageCount);
for (const page of parsed.pages) {
  await db.insert({
    text: page.text,
    metadata: { source: parsed.metadata.name, page: page.pageNumber },
  });
}
```

### RAG Pipeline (Grounded Citations & Abstention)
```typescript
import {
  RAGPipelineManager,
  TransformersEmbedding,
  WllamaProvider,
} from '@kyrillosishak/domicile';

const embedding = new TransformersEmbedding({ model: 'Xenova/all-MiniLM-L6-v2' });
const llm = new WllamaProvider({ modelUrl: 'https://...' });
const rag = new RAGPipelineManager({
  vectorDB: db,
  llmProvider: llm,
  embeddingGenerator: embedding,
  hybridByDefault: true,
});

// Keep BM25 sparse index synced with metadata for filter-enforced hybrid retrieval
rag.indexDocument('doc-1', 'Indemnification cap is limited to fees paid.', {
  matter: 'M-204',
});

// Ask grounded questions with abstention when no passage meets minScore
const result = await rag.query('Summarize the indemnification cap.', {
  topK: 3,
  minScore: 0.35,
  abstentionMessage: 'Insufficient evidence in the matter files.',
  generateOptions: { maxTokens: 256, temperature: 0.2 },
});

console.log(result.answer);
console.log(result.metadata.abstained); // true if evidence fell below minScore
console.log(result.citations.filter((c) => c.cited)); // Inline [n]-grounded citations
```

### Live Residency Telemetry
```typescript
import { ResidencyGuard } from '@kyrillosishak/domicile';

// Enabled by default; blocks non-allowlisted egress across fetch, XHR, sendBeacon, WebSocket
const guard = new ResidencyGuard();
guard.install();

const unsubscribe = guard.onEvent((entry) => {
  console.log(entry.transport, entry.host, entry.allowed, entry.bytes);
});

const metrics = guard.getMetrics();
console.log(metrics.egressBytes, metrics.blockedRequests, metrics.allowedRequests);
console.log(guard.getAuditLog());

unsubscribe();
guard.restore();
```

### MCP Integration
```typescript
import { MCPServer } from '@kyrillosishak/domicile';
import type { MCPTool } from '@kyrillosishak/domicile';

// Expose your custody layer as tools for AI agents
const mcp = new MCPServer({ vectorDB: db, ragPipeline: rag });

const tools: MCPTool[] = mcp.getTools();
// → [search_vectors, insert_document, delete_document, rag_query]

// Wire into Claude Desktop or any MCP-aware agent ('stdio' | 'sse' | 'streamable-http')
await mcp.serve('stdio');
```

## Architecture

A layered, resident-by-design stack. Each layer is swappable and runs without a server. Data flows down; answers flow up — all on the device.

- **Interface**: Your application talks to a clean TypeScript API, or to AI agents over MCP — Claude Desktop, ChatGPT, anything that speaks the protocol.
- **Intelligence**: The RAG pipeline manager orchestrates retrieval and generation, with WebLLM and Wllama runtimes and automatic GPU-to-CPU fallback.
- **Retrieval**: Transformers.js produces embeddings; the pure-TS HNSW index returns nearest neighbours with real scores. A BM25 sparse index fuses with dense via reciprocal-rank fusion, and a cross-encoder reranker sharpens the top-k — all filtered by metadata.
- **Custody**: Pluggable `StorageManager` adapters — `IndexedDBStorage` in the browser, atomic `FileStorage` on Node.js disk, and `EncryptedStorage` (WebCrypto AES-256-GCM) wrapping either — plus JSON/binary export-import for migration and client hand-off.
- **Residency**: `ResidencyGuard` enforces zero non-allowlisted egress by default across `fetch`, `XMLHttpRequest`, `navigator.sendBeacon`, and `WebSocket`, with live audit logs and byte metrics.
- **Acceleration**: GPU compute when WebGPU is available, WASM SIMD fallback otherwise, with a worker pool for batched parallelism.
- **Reliability**: A typed error hierarchy, LRU caches, a memory manager, and a built-in benchmark runner to measure it all.

```mermaid
graph TB
    subgraph "Interface"
        APP[User Application]
        MCP[MCP Interface]
    end
    
    subgraph "Intelligence"
        API[VectorDB API]
        RAG[RAG Pipeline Manager]
    end
    
    subgraph "Retrieval"
        TJS[Transformers.js]
        CACHE[Model Cache]
    end
    
    subgraph "LLM Layer"
        WLLAMA[wllama - WASM]
        WEBLLM[WebLLM - WebGPU]
    end
    
    subgraph "Index Layer"
        HNSW[HNSW Graph Index]
        BM25[BM25 Sparse Index]
    end
    
    subgraph "Custody"
        IDB[IndexedDB]
        STORE[Storage Manager]
    end
    
    APP --> API
    MCP --> API
    API --> RAG
    API --> HNSW
    RAG --> TJS
    RAG --> WLLAMA
    RAG --> WEBLLM
    TJS --> CACHE
    HNSW --> STORE
    STORE --> IDB
```

## Performance

Reproducible from `domicile bench` — the same suite that gates the build. Measured on a Linux/server CPU (Node); a browser WebGPU run will differ.

| Operation | Latency | Throughput / Quality | Notes |
|-----------|---------|----------------------|-------|
| Search (10K vectors, 128-dim cosine) | p50 2.4ms / p99 7ms | recall@10 = 0.91 | Pure-TS HNSW, warm cache |
| Search (1K vectors, 128-dim cosine) | p50 1.4ms / p99 1.8ms | recall@10 = 1.00 | Non-rebuilding delete <0.01ms |
| Citation accuracy (legal known-answer corpus) | — | recall@3 = 0.92 | Dense + hybrid + rerank retrieval |
| RAG query (full pipeline) | retrieval + generate | streaming | Local LLM, browser-bound |

*Reproduce: `npm run build && node dist/cli/index.js bench`*

## Development

```bash
# Install dependencies
npm install

# Run tests
npm test

# Run tests in watch mode
npm run test:watch

# Run integration tests (requires network)
npm run test:integration

# Build library
npm run build

# Type check
npm run type-check
npm run type-check:desktop

# Lint
npm run lint

# Run benchmarks
npm run build && node dist/cli/index.js bench
```

## Browser Support

- **Chrome/Edge**: 90+ (WebGPU: 113+)
- **Firefox**: 88+ (WebGPU: Not yet supported)
- **Safari**: 14+ (WebGPU: Not yet supported)

**Requirements:**
- IndexedDB support
- WebAssembly support
- ES2020+ JavaScript

**Optional:**
- WebGPU for accelerated inference
- SharedArrayBuffer for multi-threading

## Roadmap

- ~~Python bindings (PyScript)~~ — shipped as `@kyrillosishak/domicile-pyscript` (separate package)
- ~~React hooks package~~ — exported from the main package (`useDomicile`, `useSearch`, `useRag`, `useRagStream`, `useCapabilities`, `useIngestProgress`)
- ~~Hybrid search (dense + sparse)~~ — implemented in `BM25Index` + reciprocal-rank fusion, integrated into `RAGPipelineManager`
- ~~Multi-modal embeddings (CLIP)~~ — shipped via `createMultiModalGenerator` (CLIP text + image embeddings in shared space)
- ~~Quantization in browser~~ — `quantize` / `dequantize` in `quantization/index.ts` (`fp32`, `fp16`, `int8`, `int4`)

## Desktop App

Domicile Desktop is a Tauri-based native application that runs the full Domicile engine in a webview — no fake keyword ranker, the real HNSW + Transformers.js + WebLLM/Wllama stack.

### Build locally

```bash
# Build the library first
npm run build

# Build the desktop app
cd desktop
npm install
npm run tauri:build
```

The output will be in `desktop/src-tauri/target/release/bundle/` (`.dmg`, `.deb`, `.AppImage`, `.msi`, `.exe` depending on platform).

### What it does

1. **Matter workspace** — drop files or paste text; documents are chunked (passage-level, 256-token sliding window), embedded on-device, and held in IndexedDB custody
2. **Ask** — streaming RAG with hybrid BM25 + dense retrieval, optional cross-encoder rerank, inline citation chips bound to source passages
3. **Custody panel** — live capability matrix (WebGPU / WASM / SIMD / SharedArrayBuffer / IndexedDB), engine + index + document count + device tier, always-zero egress counter
4. **Settings** — embedding model, matter ID, hybrid/rerank toggles, export/clear custody

### Architecture

- **Tauri shell** (~10 MB Rust wrapper) — no Chromium bundle, auditable binary
- **Webview** runs the exact same Domicile engine as the browser/npm package
- **Residency guard** asserts zero network egress except model-weight cache-once downloads

## Contributing

Contributions welcome. Please open an issue or PR.

## License

MIT © 2026

---

<div align="center">

**[Documentation](./docs/QUICKSTART.md)** • **[Examples](./examples/README.md)** • **[GitHub](https://github.com/kyrillosishak/Domicile)**

Built for privacy-conscious legal and integration teams

</div>
