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
> 2. **Search** `SparseMem` using **E₈ Voronoi geometry + Parallel Dense + BM25 + Weighted RRF** (and optional 1-hop `multi_hop`).
> 3. **Attach** the best matching verified fact(s) to the prompt (leaving leading `system` prompts untouched so KV/prefix caches stay warm) and forward to any AI engine.
> 4. **Verify** the reply with `VerifyGrounding` (numbers, ISO/EU dates, RO/EN polarity) before returning it.

---

## Key Capabilities

- **1-Step Editable Memory (`SparseMem`)**
  - O(1) E₈ Voronoi + hybrid Adaptive-Sigmoid BM25 + exact entity boost (`0.0%` stale-fact leakage on updates/deletes, `0` background LLM calls) — [plain-English explanation & examples](HOW_MEMORY_WORKS.md).
  - Bi-temporal audit fields (`valid_from`, `superseded_at`, `previous_fact`, `source`) stored directly in readable JSON.
  - Works in **zero-weight sidecar mode** (`-no-local`, `< 20 MB` RAM) with optional dense `/v1/embeddings` support.
- **Universal OpenAI `/v1` Proxy & Cache Preservation**
  - Sits in front of **Ollama**, **llama.cpp**, **LM Studio**, **vLLM**, or cloud APIs (`/v1/models`, `/v1/chat/completions`, `<model>+latch` vs transparent passthrough, `model: "auto"` failover).
  - Leaves leading `system` prompts byte-for-byte untouched so **vLLM Automatic Prefix Caching**, **llama.cpp KV reuse**, and cloud prompt caches stay warm.
  - Includes a zero-dependency **MCP stdio server** (`cmd/fusionbit_mcp`), **Paperless-ngx OCR ingest** (`/api/ingest/paperless`), **Prometheus `/metrics`**, and **Save/Load Setup JSON**.
- **Directional-RLS `LoopDetector` & Epistemic Shield**
  - Tracks novelty/uncertainty (`64D`, `32 KB` RAM, `0` extra LLM calls) to catch direct (`A→A`) and alternating (`A→B→A→B`) reasoning loops, with false-positive feedback logging.
- **Optional Built-In Pure-Go CPU Engines (`CGO_ENABLED=0`)**
  - Run standalone without a GPU or external backend using our researched & benchmarked quantized CPU engines — see [models_catalog.json](models_catalog.json) and [RESEARCH_LOG.md](RESEARCH_LOG.md) for the full list of tested architectures, formats, and reproducible benchmarks.
- **Local-Safe Default (Configurable Bind)**
  - Standalone runs bind to `127.0.0.1:8105` by default. Override with `-host <ip>` (e.g. `-host 0.0.0.0`) or `-pick-host` for LAN/server access; the Proxmox LXC installers bind `-host 0.0.0.0` inside the isolated container so it is reachable at its container IP.

---

## Use Cases — Who Is Latch For?

- **Local LLM Users (`Ollama`, `llama.cpp`, `LM Studio`, `vLLM`)** — Add instant, 1-step editable factual memory in front of your existing models via a single OpenAI-compatible `/v1` endpoint, without modifying weights or invalidating KV/prefix caches.
- **AI Agents & Coding Tools (MCP + `LoopDetector`)** — Give agents persistent verbatim memory (preserving exact IPs, commit SHAs, error codes, and config lines) over zero-dependency MCP (`cmd/fusionbit_mcp`), plus a `64D` `Directional-RLS` loop detector that catches `A→A` and `A→B→A→B` reasoning cycles with zero extra LLM calls.
- **Self-Hosted & Proxmox Homelabs** — Run as a tiny `< 20 MB` RAM sidecar inside an unprivileged Debian LXC (`1 vCPU / 512 MB RAM / 2 GB disk`) alongside `Ollama`, `Open WebUI`, `Paperless-ngx`, and `n8n`. Includes Prometheus `/metrics` and `Save / Load Setup JSON`.
- **Small Private Offices (Law, Accounting, Consulting)** — Pull already-OCR'd PDFs and scans directly from **Paperless-ngx** (`/api/ingest/paperless`) into a local, auditable knowledge bank with bi-temporal history (`valid_from`, `superseded_at`, `previous_fact`, `source`).

> **Guides & Ecosystem:** See **[USE_CASES.md](USE_CASES.md)** for **Home Assistant**, **Open WebUI**, **Telegram/Matrix**, **Node-RED**, and multi-friend namespace isolation examples. For optional connectors, demos, and sidecars (`node-red-contrib-latch`, `hub`, `audio-sidecar`, `reranker-sidecar`, `probe`, `killer-demo`), see **[FusionBitSoft/latch-demos](https://github.com/FusionBitSoft/latch-demos)**.

## Why Latch vs. Append-Only RAG / Heavy Memory Stacks

| Capability | Typical Append-Only RAG / Graph Stack | **Latch (`-no-local` Sidecar)** |
| :--- | :---: | :---: |
| **External DB / Docker required** | Vector DB / Neo4j / Postgres | **None** (plain readable JSON) |
| **Extra LLM calls on write/edit** | `1–2` calls per fact (slow / hangs on local Ollama) | **`0` LLM calls** (instant) |
| **Old-fact leakage after update** | Up to `100%` (old chunks still retrieved) | **`0.0%`** (measured on `100` facts + `50` edits + `25` deletes) |
| **Exact ID preservation (IPs, SHAs, codes)** | Often lost in lossy summaries | **Verbatim** + adaptive BM25 entity boost |
| **Hybrid query latency** | `~100 ms – 1.1 s` | **`~0.53 ms`** (local in-process) |
| **Sidecar RAM footprint** | `500 MB – 4 GB+` | **`< 20 MB` RAM** (`~8 MB` single binary) |

*All numbers above are reproducible via `cmd/bench_sparsemem_vs_rag` and saved in [`experiments/sparsemem_mutation_bench.json`](experiments/sparsemem_mutation_bench.json).*

### Verified Benchmarks (Dense `bge-m3` Mode vs. Built-In Default)
Latch runs zero-weight out of the box using the built-in `portable_hash` (`512D`) embedder, or upgrades to dense semantic recall with **`-embed-url http://127.0.0.1:11434/v1 -embed-model bge-m3`**:

| Benchmark | Result | Details |
| :--- | :---: | :--- |
| **`latch-probe` (`default` ns, `bge-m3`)** | **`Recall@1 100.0%` (`45/45`)** | `blind: 13 → 0`, `noise: 52 → 0 (-100%)` after `v0.1.23–v0.1.25` (Parallel Dense + BM25 + RRF `k=60`) |
| **`latch-probe` (`real-docs`, `663` chunks, `80` terms)** | **`Recall@1 100.0%` (`80/80`)** | `blind: 35 → 0`, `noise: 628 → 37 (-94.1%)`; query `p50 = 46.4 ms` (`6.5 ms` lookup) |
| **Append-only `WAL` single-fact write (`v0.1.27`)** | **`~8,300×` less I/O** | `408 B` WAL append vs `3.4 MB` full JSON rewrite (`ADD 30.6 ms`, `PUT 12.6 ms`) |
| **`50,000 × 1024D` E₈ Voronoi (synthetic 50 clusters)** | **`1.17%` scanned, `Recall@1/5 100.0%`** | `1.97 s` insert (`25,357 vec/s`), `201.6 MiB` RAM, `p50 < 1 ms` / `p95 4.01 ms` / `p99 10.10 ms`, `UpdateKey 25.2 µs/op` |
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

### 0. Download Official Unmodified Models (Optional)
FusionBitSoft does **not** modify or redistribute model weights. You can pull official weights directly from HuggingFace (or skip this step entirely and run with `-no-local`):
```powershell
# Windows (bitnet | qwen | all)
.\scripts\download_models.ps1 -Model all
```
```bash
# Linux / macOS (bitnet | qwen | all)
bash scripts/download_models.sh all
```
- `microsoft/bitnet-b1.58-2B-4T` (MIT) — on first boot, a local derived cache `bitnet2b.fbs2` is created on your machine for fast loading.
- `Qwen/Qwen2.5-Coder-3B-Instruct-GGUF` (Apache-2.0, `q4_0.gguf`, `~1.9 GB`) — read directly without modification.

### 1. Run with Local Models (Pure Go, Zero GPU Required)
```bash
go run ./cmd/fusionbit_server -host 127.0.0.1 -port 8105
```
Want to pick between loopback, Ethernet, or Wi-Fi (without exposing on an untrusted Wi-Fi)?
```bash
go run ./cmd/fusionbit_server -list-interfaces   # list local IPv4 interfaces & exit
go run ./cmd/fusionbit_server -pick-host         # interactive bind menu at startup
```
Open:
- **Chat + SparseMem:** `http://127.0.0.1:8105/`
- **Telemetry & Providers Dashboard:** `http://127.0.0.1:8105/dashboard`
- **OpenAI-compatible API:** `http://127.0.0.1:8105/v1`

### 2. Run as a Universal Sidecar (`< 20 MB` RAM, Zero Local Weights)
```bash
# In front of Ollama:
go run ./cmd/fusionbit_server -no-local -upstream http://127.0.0.1:11434/v1 -upstream-name ollama

# In front of llama.cpp server:
go run ./cmd/fusionbit_server -no-local -upstream http://127.0.0.1:8080/v1 -upstream-name llamacpp

# With multiple providers configured in providers.json (see providers.example.json):
go run ./cmd/fusionbit_server -providers providers.json
```

### 3. MCP Server (`SparseMem` Tools for Any Agent)
Connect Claude, Hermes, Cursor, or any MCP-compatible client to your live `SparseMem`:
```json
{
  "mcpServers": {
    "fusionbitsoft": {
      "command": "go",
      "args": ["run", "./cmd/fusionbit_mcp", "-url", "http://127.0.0.1:8105"]
    }
  }
}
```
Exposes `sparsemem_search`, `sparsemem_add`, `sparsemem_edit`, `sparsemem_delete`, `sparsemem_list`, `sparsemem_ingest`, and `sparsemem_delete_doc`.

### 4. Run Tests & Build All Binaries
```bash
go test -v -count=1 ./...
go build ./cmd/...
```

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
│   ├── sparsemem.go        # O(1) E8 Voronoi sparse fact memory
│   ├── epistemic_shield.go # Directional-RLS uncertainty & rank-1 unlearning
│   ├── episodic.go         # Persistent fact store, ingestion & portable hash embedder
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
