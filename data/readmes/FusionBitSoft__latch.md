# <img src="assets/latch-icon.png" alt="Latch icon" width="40" height="40" align="absmiddle" /> Latch

*by FusionBitSoft — zero-CGo local AI server with 1-step editable memory (`SparseMem`), a Directional-RLS reasoning `LoopDetector`, and a universal OpenAI-compatible `/v1` proxy.*

Run quantized models directly on plain CPUs (with AVX2 Plan 9 assembly), or sit in front of **Ollama**, **llama.cpp**, **LM Studio**, **vLLM**, or any cloud OpenAI-compatible API — giving every model shared, instant, zero-retraining factual memory.

```mermaid
flowchart LR
    Client["Web UI / Open WebUI / OpenAI SDKs / MCP"] --> Proxy["Latch Server (:8105)\n• SparseMem (1-Step Add / Edit / Delete)\n• Directional-RLS LoopDetector & Shield\n• Paperless-ngx & File / Folder Ingest\n• OpenAI /v1 Proxy & Prometheus /metrics"]
    Proxy --> Up["Any OpenAI-Compatible Backend\nOllama • llama.cpp • LM Studio\nvLLM • OpenRouter • Groq • DeepSeek"]
    Proxy --> Local["Optional Built-In CPU Engines\n(see models_catalog.json)"]
```

> **The Mental Model (No Magic — Just Fast Math):** Think of Latch as a lightweight, deterministic **memory micro-agent** sitting in front of any AI engine (similar to a tool-calling agent, but with **`0` extra LLM calls** and millisecond latency):
> 1. **Intercept** the incoming user prompt (text or voice transcript).
> 2. **Search** `SparseMem` using **isometric `FWHT` 16-table E₈ Voronoi + `InvertedIndex` BM25 + `DBSF` Z-score / Weighted RRF** (plus optional hub-damped **Bipartite `PPR` + anchored `MMR`** under `multi_hop`).
> 3. **Attach** the best matching verified fact(s) to the prompt (leaving leading `system` prompts untouched so KV/prefix caches stay warm) and forward to any AI engine.
> 4. **Verify** the reply with `VerifyGrounding` (numbers, ISO/EU dates, RO/EN polarity) before returning it.

---

## Key Capabilities

- **1-Step Editable Memory (`SparseMem`)**
  - In-memory isometric `FWHT` 16-table E₈ Voronoi vector index + `InvertedIndex` + Adaptive-Sigmoid BM25 + exact entity boost + `CSLS` hubness penalty + `DBSF` Z-score fusion (`0` LLM calls on write/edit/delete; supports `upsert: true`, multi-version `revisions[]`, `as_of` temporal queries, and `citations[]`) — [architecture](docs/ARCHITECTURE.md), [plain-English guide](docs/HOW_MEMORY_WORKS.md), and [formal equations](docs/MATH_SPEC.md).
  - **Zero-config `NamespaceProfile` (`X-Latch-Profile`, `v0.1.51`):** Automatically detects `small`, `docs+ids`, `dialogue`, or `large-kb` stores (`< 1 ms`, `0` LLM calls) and picks safe defaults for `top_k`, `multi_hop`, and `verify_answerability` (`"off"` / `"auto"` / `"always"`).
  - **Deterministic & opt-in LLM guards:** Hard structured-ID mismatch rejection (`INV-2026-999` ≠ `INV-2026-403`, `# 49461` OCR whitespace), deterministic `VerifyGrounding` (**`RAGTruth` full `2,700` held-out `test`: `OVERALL 87.3%` Prec · `51.3%` F1 · `2.8%` FPR**; **`Data2txt` `93.5%` Prec · `62.5%` F1 · `5.9%` FPR**; `QA` `73.3%` Prec · `1.6%` FPR; `Summary` `66.7%` Prec · `2.7%` FPR, `v0.18.x`), plus opt-in **`verify_mode: "semantic"`** (**full `900/900` natural `RAGTruth QA`: `Rec 48.8%`, `F1 55.1%`, `FPR 6.1%`** with local `gemma3:27b`) and **`query_expand: true`** (`LoCoMo multi-hop` R@1 `25.8% → 35.5%`, R@10 `54.8% → 61.3%`).
  - Versioned edit history (`valid_from`, `revisions[]`, `as_of` point-in-time query, `previous_fact`, `source`), structured `citations[]`, deterministic conflict detection + `upsert: true`, optional `-rerank-url` after ID guards, and opt-in `/api/proposals` approval queue — all stored in readable JSON with **`0` LLM calls on write/edit/delete**.
- **Universal OpenAI `/v1` Proxy & Cache Preservation**
  - Sits in front of **Ollama**, **llama.cpp**, **LM Studio**, **vLLM**, or cloud APIs (`/v1/models`, `/v1/chat/completions`, `<model>+latch` vs transparent passthrough, `model: "auto"` failover, full streaming **`tools` / `tool_calls` / `reasoning_content`** passthrough since `v0.1.43`).
  - Leaves leading `system` prompts byte-for-byte untouched so **vLLM Automatic Prefix Caching**, **llama.cpp KV reuse**, and cloud prompt caches stay warm.
  - Includes a zero-dependency **MCP stdio server** (`cmd/fusionbit_mcp`), **Paperless-ngx OCR ingest** (`/api/ingest/paperless`), **Prometheus `/metrics`**, and **Save/Load Setup JSON**.
- **Directional-RLS `LoopDetector` & Epistemic Shield**
  - Tracks novelty/uncertainty (`64D`, `32 KB` RAM, `0` extra LLM calls) to catch direct (`A→A`) and alternating (`A→B→A→B`) reasoning loops, with false-positive feedback logging.
- **Optional Built-In Pure-Go CPU Engines (`CGO_ENABLED=0`)**
  - Run standalone without a GPU or external backend using our researched & benchmarked quantized CPU engines — see [models_catalog.json](models_catalog.json) and the [historical `M0–M5` research archive](docs/research/README.md) for the full list of tested architectures, formats, and reproducible benchmarks.
- **Local-Safe Default (Configurable Bind)**
  - Standalone runs bind to `127.0.0.1:8105` by default. Override with `-host <ip>` (e.g. `-host 0.0.0.0`) or `-pick-host` for LAN/server access; the Proxmox LXC installers bind `-host 0.0.0.0` inside the isolated container so it is reachable at its container IP.

---

## Use Cases — Who Is Latch For?

- **Local LLM Users (`Ollama`, `llama.cpp`, `LM Studio`, `vLLM`)** — Add instant, 1-step editable factual memory in front of your existing models via a single OpenAI-compatible `/v1` endpoint, without modifying weights or invalidating KV/prefix caches.
- **AI Agents & Coding Tools (MCP + `LoopDetector`)** — Give agents persistent verbatim memory (preserving exact IPs, commit SHAs, error codes, and config lines) over zero-dependency MCP (`cmd/fusionbit_mcp`), plus a `64D` `Directional-RLS` loop detector that catches `A→A` and `A→B→A→B` reasoning cycles with zero extra LLM calls.
- **Self-Hosted & Proxmox Homelabs** — Run as a tiny `< 20 MB` RAM sidecar inside an unprivileged Debian LXC (`1 vCPU / 512 MB RAM / 2 GB disk`) alongside `Ollama`, `Open WebUI`, `Paperless-ngx`, and `n8n`. Includes Prometheus `/metrics` and `Save / Load Setup JSON`.
- **Small Private Offices (Law, Accounting, Consulting)** — Pull already-OCR'd PDFs and scans directly from **Paperless-ngx** (`/api/ingest/paperless`) into a local, auditable knowledge bank with versioned history (`valid_from`, `revisions[]`, `as_of`, `previous_fact`, `source`).

> **Documentation Map:**
> | Topic | Document |
> | :--- | :--- |
> | **Architecture, Concurrency & WAL Persistence** | [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md) · [`docs/STACK_OVERVIEW.md`](docs/STACK_OVERVIEW.md) |
> | **HTTP REST, OpenAI `/v1` & MCP Reference** | [`docs/API.md`](docs/API.md) *(live OpenAPI at `/v1/openapi.json`)* |
> | **Production Deployment (systemd, LXC, TLS, Backup)** | [`docs/DEPLOYMENT.md`](docs/DEPLOYMENT.md) |
> | **Benchmarks & Honest Comparison vs. Alternatives** | [`OFFICIAL_BENCHMARKS.md`](OFFICIAL_BENCHMARKS.md) · [`docs/COMPARISON.md`](docs/COMPARISON.md) |
> | **How Memory Works, Math Spec & Constants** | [`docs/HOW_MEMORY_WORKS.md`](docs/HOW_MEMORY_WORKS.md) · [`docs/MATH_SPEC.md`](docs/MATH_SPEC.md) · [`docs/MAGIC_CONSTANTS.md`](docs/MAGIC_CONSTANTS.md) |
> | **Use Cases, Security, Roadmap & Changelog** | [`docs/USE_CASES.md`](docs/USE_CASES.md) · [`SECURITY.md`](SECURITY.md) · [`docs/ROADMAP.md`](docs/ROADMAP.md) · [`CHANGELOG.md`](CHANGELOG.md) |
> | **Contributing, Research Archive & Ecosystem** | [`CONTRIBUTING.md`](CONTRIBUTING.md) · [`docs/research/README.md`](docs/research/README.md) · **[`FusionBitSoft/latch-demos`](https://github.com/FusionBitSoft/latch-demos)** |

## Why Latch vs. Append-Only RAG / Heavy Memory Stacks

| Capability | Typical Append-Only RAG / Graph Stack | **Latch (`-no-local` Sidecar)** |
| :--- | :---: | :---: |
| **External DB / Docker required** | Vector DB / Neo4j / Postgres | **None** (plain readable JSON) |
| **Extra LLM calls on write/edit** | `1–2` calls per fact (slow / hangs on local Ollama) | **`0` LLM calls** (instant) |
| **Old-fact leakage after in-place update/upsert** | Append-only stores retain old chunks unless deleted | **`0.0%`** (in-place slot overwrite by ID or `upsert: true`) |
| **Exact ID preservation (IPs, SHAs, codes)** | Often lost in lossy summaries | **Verbatim** + adaptive BM25 entity boost + ID mismatch guard |
| **Vector lookup / hybrid latency** | `~100 ms – 1.1 s` | **`< 1 ms` vector lookup** (`InvertedIndex` sparse rescue in RAM) |
| **Sidecar RAM footprint** | `500 MB – 4 GB+` | **`< 20 MB` RAM** (`~8.5 MB` single binary) |

*In-place mutation benchmarks are reproducible via `cmd/bench_sparsemem_vs_rag` (simulating an append-only list vs. in-place slot edits, not a live external RAG product) and saved in [`experiments/sparsemem_mutation_bench.json`](experiments/sparsemem_mutation_bench.json).*

### Verified Benchmarks (Dense `bge-m3` Mode vs. Built-In Default)
Latch runs zero-weight out of the box using the built-in `portable_hash` (`512D`) + BM25 rescue (**`LoCoMo R@10 62.6%`** in `26s` with zero GPU), or upgrades to dense semantic recall with **`-embed-url http://127.0.0.1:11434/v1 -embed-model bge-m3`**:

| Benchmark | Result | Details |
| :--- | :---: | :--- |
| **`LongMemEval_S` (ICLR, UCLA — FULL `500/500` Qs, `172,486` chunks)** | **Ret: `99.1% R@5 · 99.4% R@10 · 78.1% TurnAll@8` · E2E QA: `74.0–74.4%`** | Full official `v0.19.0` (zero sampling, `$0` local): **`0`-LLM Retrieval `R@1 87.7% · R@5 99.1% (466/470) · R@10 99.4% (467/470) · AllEv@5 88.9% · TurnAll@8 77.7% (78.1% @ top-k 8) · MRR@10 0.9248`** (`assistant 100%`, `update 98.6% R@1`, `multi-session TurnAll@8 +5.0 pp`) · **Full `500/500` E2E QA (`gemma3:27b` local, dual-judge):** `v0.19.0` **`74.3%` positive (`update 90.3%`, `user 96.9%`, `74.0%` all 500 `gemma` / `71.8%` `qwen`)**; `v0.18.1` `74.0%` (`qwen`) / `74.4%` (`gemma`) ([full report](OFFICIAL_BENCHMARKS.md)) |
| **`LoCoMo` (ACL, Snap — FULL `10` convs, `5,882` turns, `1,986` Qs)** | **Ret: `46.7% R@1 · 81.0% R@10 · 0.5800 MRR` · E2E QA: `45.6%` (`$0`) / `48.7%` (API)** | `v0.19.0` (`0` LLM, `4s` cached): local `$0` `bge-m3` **`81.0% R@10 · 67.6% AllEv@10 · 0.5800 MRR`** (`temporal R@1 62.0%`, `single-hop R@10 84.9% / AllEv 82.3%`, `multi-hop R@10 77.0%`) · **Full `100%` (`1,986/1,986`) E2E QA (`$0` local `gemma3:27b`):** **`45.6%` F1 · `89.9%` adv refusal (`401/446`)** (`qwen2.5-coder:14b`: **`92.6%` adv refusal `413/446`**; cloud `gemini-4-carbon` `80%`: `48.7%` F1 · `96.4%` adv) ([full report](OFFICIAL_BENCHMARKS.md)) |
| **`RAGTruth` (ACL — FULL `2,700` `test` + FULL `900/900` QA semantic)** | **`0` LLM: `87.3%` Prec · `51.3%` F1 · `2.8%` FPR** / **`+1` LLM: `55.1%` QA F1** | Default deterministic `v0.19.0` (`N=2,700`, `< 0.2 ms`): **`OVERALL 87.3%` Prec · `36.4%` Rec · `51.3%` F1 · `2.8%` FPR** (**`Data2txt` `93.5%` Prec · `62.5%` F1**; `QA` `73.3%` Prec · `1.6%` FPR; `Summary` `66.7%` Prec · `2.7%` FPR) · Full **`900/900` natural `QA` `verify_mode: "semantic"`** (`Det OR gemma3:27b`): **`Rec 48.8% (+28.2)` · `F1 55.1% (+22.9)` · `FPR 6.1%`** *(Det adds `+9` TPs missed by 27B!)* ([full report](OFFICIAL_BENCHMARKS.md)) |
| **`latch-probe` (`default` ns, `bge-m3`)** | **`Recall@1 100.0%` (`45/45`)** | `blind: 13 → 0`, `noise: 52 → 0 (-100%)` after `v0.1.23–v0.1.25` (Parallel Dense + BM25 + RRF `k=60`) |
| **`latch-probe` (`real-docs`, `663` chunks, `80` terms)** | **`Recall@1 100.0%` (`80/80`)** | `blind: 35 → 0`, `noise: 628 → 37 (-94.1%)`; query `p50 = 46.4 ms` (`6.5 ms` lookup) |
| **Append-only `WAL` single-fact write (`v0.1.27`)** | **`~8,300×` less I/O** | `408 B` WAL append vs `3.4 MB` full JSON rewrite (`ADD 30.6 ms`, `PUT 12.6 ms`) |
| **`50,695 × 1024D` real `bge-m3` scale (`v0.19.0`, non-synthetic)** | **`0.53 ms` vec · `1.51 ms` hybrid · `4.83 ms` multi-hop · `2,882 QPS`** | `500` real Qs vs FP32 brute-force (**`100.0%` R@5/10**, `99.0%` R@1, `99.1%` Top-10): **`122.5 MiB`** standalone RAM (`2.47 KiB`/fact, `141.1 MiB` live), **`4.83 ms`** `multi_hop` (**`2.64×` faster!**), **`0.48 ms`** small-NS, **`0.19 s`** `.latchidx` v5 cold-boot ([full report](OFFICIAL_BENCHMARKS.md)) |
| **`186,060 × 1024D` real `bge-m3` mega-scale (`v0.19.0`, all `LongMemEval_S`)** | **`1.34 ms` vec · `2.69 ms` hybrid · `7.31 ms` multi-hop · `1,003 QPS`** | `500` real Qs vs FP32 brute-force (**`100.0%` R@5/10**, `98.6%` R@1, `99.0%` Top-10): **`443.5 MiB`** standalone RAM (`2.44 KiB`/fact, `-122 MiB` vs `v0.18`!), **`7.31 ms`** `multi_hop` (**`2.00×` faster!**), **`0.46 ms`** small-NS (`O(|ns|)`!), **`0.22 ms`** edit, **`0.72 s`** `.latchidx` v5 cold-boot ([full report](OFFICIAL_BENCHMARKS.md)) |
| **Node.js / Node-RED coupling (`100` calls)** | **`+0.21 ms` / `+1.93 ms` (`p50`)** | Raw Node.js proxy: `16.86 ms` vs `16.74 ms` direct; full Node-RED flow: `18.67 ms` |
| **Optional `bge-reranker-v2-m3` (`RTX 3070`, `float16`)** | **`+9.9–49.3 ms` / query** | `1,091 MiB` VRAM, auto-disables when no GPU or free VRAM `< 1500 MiB` (`latch-demos`) |

*Honest note: the built-in `portable_hash` (`512D`) embedder is designed only for zero-dependency startup and exact lexical recall. For real semantic matching (e.g. multilingual RO/EN documents), pair Latch with a dense embedder like **`bge-m3`** via `-embed-url`.*

### A Word Ahead: Does Latch Add API / Token Costs?
- **Write / edit / delete in `SparseMem`:** **`0` LLM calls** (`$0`).
- **`LoopDetector`:** **`0` LLM calls** — and can *save* tokens by stopping stuck `A→A` / `A→B→A→B` agent loops early.
- **Miss or transparent passthrough (`<model>` without `+latch`):** **`0` extra tokens** added.
- **Hit on paid cloud APIs:** only the matched fact(s) are injected (~30–120 input tokens, placed *after* your leading system prompt so prefix/KV caching stays warm), while lossless compaction reports savings via `X-Tokens-Saved-Est`. On local `Ollama` / `llama.cpp` / `vLLM`, API cost is `$0`.

---

## Quickstart

### 1. Sidecar Proxy (Recommended — Zero Local Weights Required)
Download a prebuilt zero-CGo binary from **[GitHub Releases](https://github.com/FusionBitSoft/latch/releases)** (or run with Go):
```bash
# In front of Ollama with dense bge-m3 embeddings (recommended for real semantic recall):
go run ./cmd/fusionbit_server -no-local \
  -upstream http://127.0.0.1:11434/v1 -upstream-name ollama \
  -embed-url http://127.0.0.1:11434/v1 -embed-model bge-m3

# In front of llama.cpp server:
go run ./cmd/fusionbit_server -no-local -upstream http://127.0.0.1:8080/v1 -upstream-name llamacpp

# With multiple providers configured in providers.json (see providers.example.json):
go run ./cmd/fusionbit_server -providers providers.json
```

> **Note:** Omitting `-embed-url` falls back to `portable_hash` (512D lexical-only), which has **very low recall** on paraphrased natural-language queries. Always pass `-embed-url` (e.g. Ollama `bge-m3`) for production use.

**Try it in 10 seconds (add a fact, then query with memory):**
```bash
curl -s http://127.0.0.1:8105/api/facts \
  -H 'Content-Type: application/json' \
  -d '{"namespace":"demo","question":"Invoice INV-2026-0412","fact":"INV-2026-0412 total is 4200 EUR, due 2027-03-04."}'

curl -s http://127.0.0.1:8105/v1/chat/completions \
  -H 'Content-Type: application/json' \
  -d '{"model":"auto+latch","namespace":"demo","messages":[{"role":"user","content":"What is the total for INV-2026-0412?"}]}'
```

Open:
- **Chat + SparseMem:** `http://127.0.0.1:8105/`
- **Telemetry & Providers Dashboard:** `http://127.0.0.1:8105/dashboard`
- **OpenAI-compatible API:** `http://127.0.0.1:8105/v1`

### 2. Optional: Run with Local Models (Pure Go, Zero GPU Required)
First download unmodified official weights from HuggingFace:
```powershell
# Windows (bitnet | qwen | all)
.\scripts\download_models.ps1 -Model all
```
```bash
# Linux / macOS (bitnet | qwen | all)
bash scripts/download_models.sh all
```
Then start:
```bash
go run ./cmd/fusionbit_server -host 127.0.0.1 -port 8105
```
Use `-list-interfaces` or `-pick-host` to choose loopback, Ethernet, or Wi-Fi explicitly.

### 3. MCP Server (`SparseMem` Tools for Any Agent)
Build `latch-mcp` once (recommended so MCP clients don't depend on the repo cwd) or run from the repo directory:
```json
{
  "mcpServers": {
    "fusionbitsoft": {
      "command": "/absolute/path/to/latch-mcp",
      "args": ["-url", "http://127.0.0.1:8105"]
    }
  }
}
```
Exposes `sparsemem_search` (`namespace`, `multi_hop`, `as_of`), `sparsemem_add` (`upsert`, `valid_from`, `source`), `sparsemem_edit`, `sparsemem_delete`, `sparsemem_list`, `sparsemem_ingest`, `sparsemem_delete_doc`, `sparsemem_propose`, `sparsemem_proposals_list`, `sparsemem_proposal_approve`, `sparsemem_proposal_reject`, plus `loop_check` / `loop_reset` / `loop_feedback`. Set `LATCH_API_KEY` in env if Latch runs with `-api-keys`.

### 4. Run Tests & Build All Binaries
```bash
go test -v -count=1 ./...
go build ./cmd/...
```

### Known Limitations & Design Scope (Honest Notes)
- **Deterministic `VerifyGrounding`:** checks numeric presence (including European/Romanian decimals, written numbers, scale shorthands, unit conversions `°F↔°C`/`in↔cm`/`ft↔cm`/`mi↔km`/`lb↔kg`, and verified chained arithmetic `A op B = C`), canonical `12h ↔ 24h` clock times, ISO/EU/written month-day dates, invented keyboard shortcuts, hyphen/stem-normalized invented proper nouns, structured KV/JSON `false|no|none` & partial-week schedule contradictions, short-answer polarity, and reciprocal value swaps (`RAGTruth` `2,700` `test`: **`87.3%` Prec / `36.4%` Rec / `51.3%` F1 / `2.8%` FPR**). It does **not** perform free-form semantic entailment — use opt-in `verify_mode: "semantic"` when full NLI-style checks are needed.
- **Temporal history (`revisions[]` + `as_of`):** tracks full per-fact multi-version history (`valid_from`, `valid_to`, `previous_fact`, `superseded_at`) and supports point-in-time `as_of: "YYYY-MM-DD"` queries on `/api/facts/query` (`0` LLM, `0` Neo4j). It is not a full cross-entity bitemporal knowledge graph.
- **`NamespaceProfile` auto-defaults:** namespaces classified as `dialogue` or `>= 100` facts default `verify_answerability` to `"auto"` (which may run a 1-token LLM check on borderline hits). Pass `verify_answerability: false` / `"off"` to guarantee strictly zero extra LLM calls.
- **Retrieval latency:** sub-millisecond timing applies to vector lookup (`0.53 ms` @ `50K`, `1.33 ms` @ `186K`) and small-namespace filtered queries (`0.44 ms` @ `186K`); full-corpus hybrid runs in `1.49 / 2.64 ms` and full-corpus `multi_hop` (Tri-Edge PPR + Dense Rocchio PRF, no 20K cap) runs in `13.0 / 14.4 ms` @ `50K / 186K`.
- **Bipartite `PPR` graph:** links facts via stemmed lowercase word/ID co-occurrence (`>= 3` chars), same-source sequential neighbors (`t±1..t±3`), and high-cosine cross-session dense bridges (`>= 0.78`), rather than a trained NER/ontology pipeline.

---

## Measured CPU Performance (6-Core Intel i7-6700, DDR4, 0 GPU, 0 CGo)

| Engine / Model | Weights RAM | Cold Boot | Prefill | Decode Speed | Notes |
| :--- | :---: | :---: | :---: | :---: | :--- |
| **BitNet b1.58 2B-4T** (`FBS2` + AVX2 `TL1`) | `1,123 MB` | `~0.6 s` | `1.5–1.65×` (`Batch4`) | **`14.1 – 18.4 tok/s`** | Bit-exact `61%` Up / `83%` Down skip + N-gram verify |
| **Qwen2.5-Coder-3B** (`GGUF Q4_0 + Q6_K`) | `2,157 MB` | `~4.4 s` | `2.23×` (`Batch4`) | **`4.4 – 5.7 tok/s`** | `16.7 GB/s` packed AVX2 `Q4_0`, exact 2-pass `Q6_K` head |
| PyTorch CPU baseline (`BitNet 2B`) | `3,240 MB` | `12.4 s` | `2,810 ms` | `0.47 tok/s` | Reference comparison on the same `bitnet2b.fbs2` weights |

---

## Repository Structure

```text
FusionBitSoft/
├── cmd/
│   ├── fusionbit_server/   # HTTP/SSE Chat UI, /dashboard, /v1 OpenAI API & proxy
│   ├── bench_m7c_coder/    # Qwen2.5-Coder-3B parity & coding benchmark
│   ├── bench_m7a_spec/     # BitNet 2B Batch4 prefill & speculative verify benchmark
│   ├── bench_m6_bridges/   # Bit-exact sparse FFN skip benchmark
│   └── ...                 # Core roofline, AVX2, and export utilities
├── pkg/fusionbit/
│   ├── bitnet2b.go         # Pure-Go BitNet b1.58 2B engine
│   ├── tl1*.{go,s}         # Zero-CGo AVX2 VPSHUFB TL1 & Batch4 kernels
│   ├── sparse2b*.{go,s}    # Zero-CGo AVX2 VPSIGNB bit-exact sparse FFN kernels
│   ├── qwen_gguf.go        # Pure-Go Qwen2.5 GGUF Transformer engine
│   ├── q4_0*.{go,s}        # Zero-CGo AVX2 VPMADDUBSW 4-row & 4-token Q4_0 kernels
│   ├── gguf.go             # GGUF v2/v3 streaming reader
│   ├── bpe.go              # Pure-Go GPT-2 / Llama-3 / Qwen2 BPE tokenizer
│   ├── sparsemem.go        # Isometric FWHT + 16-table 4-probe E8 Voronoi index (RAM)
│   ├── invindex.go         # Pure-Go in-memory BM25 InvertedIndex (O(postings))
│   ├── dbsf.go             # Scale-invariant Distribution-Based Score Fusion (Z-score)
│   ├── ppr.go              # Hub-damped pure-Go Bipartite Personalized PageRank
│   ├── mmr.go              # Anchored submodular Maximal Marginal Relevance (MMR)
│   ├── conflicts.go        # Deterministic 0-LLM conflict detection & upsert matching
│   ├── temporal.go         # Multi-version revisions[], as_of queries & citations[]
│   ├── reranker.go         # Optional cross-encoder reranker hook (post ID-guard)
│   ├── epistemic_shield.go # Directional-RLS uncertainty & exact spectral unlearning
│   ├── episodic.go         # Persistent WAL fact store, ingestion & portable hash embedder
│   └── upstream.go         # Universal OpenAI /v1 upstream registry & SSE proxy
├── providers.example.json  # Example multi-provider configuration
└── experiments/            # Versioned JSON benchmark artifacts
```

## Proxmox VE LXC (Optional)

In sidecar mode (`-no-local`), `Latch` is a single ~8 MB Go binary using `< 20 MB` RAM — ideal as a tiny unprivileged LXC container (`1 vCPU / 512 MB RAM / 2 GB disk`) alongside your existing self-hosted stack (`Ollama`, `Open WebUI`, `Paperless-ngx`, `n8n`):

```bash
bash scripts/install_proxmox_lxc.sh
```

Override defaults via environment variables (`CT_ID`, `RAM_MB`, `DISK_GB`, `STORAGE`, `BRIDGE`, `PORT`, `NO_LOCAL`, `AUTO_UPDATE`, `BIN_URL`). Data persists in `/var/lib/latch` inside the container, and the service runs under `systemd` (`latch.service`). Auto-update is strictly **opt-in** (default off): answer `y` at the prompt or pass `AUTO_UPDATE=1` to install a weekly `latch-update.timer` that swaps the binary atomically only when changed.
