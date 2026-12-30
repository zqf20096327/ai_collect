 <p align="center">
  <img src="assets/Main.png" width="550" alt="Cache Me If You Can Logo">
</p>

<p align="center">
  <strong>A Mini LLM Serving Lab</strong>
</p>

<p align="center">
  Break a naive LLM server. Understand why it breaks. Build the systems that fix it.
</p>

<p align="center">
  <a href="https://github.com/matthew-sudo2/cache-me-if-you-can/actions/workflows/ci.yml"><img src="https://github.com/matthew-sudo2/cache-me-if-you-can/actions/workflows/ci.yml/badge.svg" alt="CI"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-Apache_2.0-70928d.svg" alt="License: Apache 2.0"></a>
  <a href="https://matthew-sudo2.github.io/cache-me-if-you-can/demo/"><img src="https://img.shields.io/badge/Interactive_Replays-GitHub_Pages-c8a258.svg" alt="Interactive Replays"></a>
</p>

---

## Quick Start (30 seconds)

```bash
git clone https://github.com/matthew-sudo2/cache-me-if-you-can.git
cd cache-me-if-you-can
pip install -r requirements.txt

# Launch the interactive menu (run any act 0–7 or replay a trace)
python app.py
```

> **No NVIDIA GPU?** All 56 unit and end-to-end tests run on CPU (`pytest -q`), and you can scrub the real RTX 4050 traces right in your browser via [`docs/demo/index.html`](docs/demo/index.html).

### Serving Inspector Screenshots

![Serving Inspector — Unified Engine with Character Stage](assets/screenshots/finale_characters.png)

| Chunked Prefill (`Act 3`) | Paged KV Block Pool + CPU Swap (`Act 5`) |
|---|---|
| ![Act 3 Chunked Prefill](assets/screenshots/act3_chunked.png) | ![Act 5 KV Block Pool](assets/screenshots/act5_kv_pool.png) |

---

Cache Me If You Can is an experimental LLM inference server built around Qwen2.5-0.5B and a 6 GB RTX 4050 Laptop GPU. It starts with a naive `model.generate()`-style implementation and gradually evolves into a small serving engine through controlled experiments.

Instead of implementing every optimization upfront, each experiment introduces a realistic workload, exposes a measurable bottleneck, and motivates exactly one engineering improvement.

The goal isn't to outperform production inference engines. It's to understand the systems engineering behind them.

For the beginner-friendly system design diagrams, see [`docs/mermaid.md`](docs/mermaid.md).

Every run is recorded as an inspectable event trace. The **Serving Inspector** dashboard (live, replayable, or exported as a single offline HTML file) shows each simulated user's state, token stream, queue wait, step waterfall, and telemetry as literal data — see [`docs/dashboard.md`](docs/dashboard.md).

---

## The Philosophy

**Learn through failure, not implementation recipes.**

Modern LLM serving engines like vLLM, SGLang, and TensorRT-LLM solve problems that aren't immediately visible when running a model with a simple generation loop.

What happens when ten users send requests simultaneously?

What happens when one user submits a massive prompt while others are generating tokens?

What happens when GPU memory is exhausted, or when multiple users share identical conversation prefixes?

This project explores these questions through reproducible workloads and measurable experiments.

Every optimization must earn its place.

### Engineering Principles

1. **One fix per act.** Introduce a technique only after reproducing the problem it addresses.
2. **Preserve previous implementations.** Keep earlier versions available for side-by-side comparisons.
3. **Measure before optimizing.** Every change must be supported by metrics, traces, logs, or memory measurements.
4. **Reproduce failures.** Use deterministic workloads and seeds wherever possible.
5. **Verify correctness.** Performance improvements must not silently compromise generation or KV cache correctness.

---

## The Environment

| Component | Configuration |
|---|---|
| Model | Qwen/Qwen2.5-0.5B |
| Model precision | BF16 |
| GPU | NVIDIA RTX 4050 Laptop GPU |
| VRAM | 6 GB |
| Framework | PyTorch |
| Primary language | Python |
| Experiment environment | Jupyter Notebooks |

The relatively small model keeps experimentation accessible while allowing memory pressure to be introduced through longer prompts, conversation histories, concurrent requests, and controlled KV cache budgets.

---

## The Experiments

The project is organized into acts. Each act introduces a failure scenario, investigates its root cause, and implements a targeted solution.

| Act | Experiment | Engineering Concept |
|---|---|---|
| 00 | Innocent Baseline | Naive autoregressive generation |
| 01 | The OOM Crash | GPU memory allocation and KV growth |
| 02 | Continuous Batching | Dynamic request scheduling |
| 03 | Chunked Prefill | Prefill and decode interference |
| 04 | Paged KV Cache | Block-based memory management |
| 05 | Preemption and Offloading | KV swapping and recomputation |
| 06 | Prefix / Radix Cache | Shared prefix KV reuse |
| 07 | Admission Control | Queueing, fairness, and overload handling |

### Act 00 — Innocent Baseline

Establish a naive generation server and measure its behavior under concurrent simulated workloads.

### Act 01 — The OOM Crash

Push the server beyond its memory budget. Investigate KV cache growth, VRAM allocation, and the consequences of CUDA out-of-memory errors. Eight 27,994-token hogs drive the naive accept-all server past a 3.60 GiB allocator budget; it crashes at 22.3 s with 4 of 13 requests done. Probes show the CUDA context survives a Python allocator OOM — what is unrecoverable is the server's in-flight state. Write-up: [`docs/acts/act1_oom.md`](docs/acts/act1_oom.md).

### Act 02 — Continuous Batching

Replace static request execution with a scheduler that admits and removes requests during ongoing generation. Against a 10-request U7 burst arriving behind U1–U5, continuous batching cuts wall time from **9.28 s to 5.15 s**, nearly doubles throughput (**43.44 → 80.07 tok/s**), drops decode steps from **220 to 97**, and eliminates all **477 idle slot-steps** (max queue wait **8.11 s → 0.52 s**). Peak VRAM rises from **1208.4 to 1935.7 MiB** due to left-padded batch KV — setting up Act 4. Write-up: [`docs/acts/act2_batching.md`](docs/acts/act2_batching.md).

### Act 03 — Chunked Prefill

Break large prompt processing into smaller chunks to reduce interference with ongoing decode requests. Against a 6,295-token U3 prompt bomb arriving mid-decode, 256-token chunked prefill cuts max prefill step time from **467.6 ms to 78.3 ms** and drops **ITL p99/max from 0.5539 s to 0.1289 / 0.1293 s** (4.3× smoother), trading a longer U3 TTFT (`0.486 s → 2.641 s`). Peak VRAM stays at **~1,920 MiB** — setting up Act 4. Write-up: [`docs/acts/act3_chunked.md`](docs/acts/act3_chunked.md).

### Act 04 — Paged KV Cache

Replace contiguous per-request KV reservations with fixed-size blocks and per-request block tables. Using a pre-allocated `BlockPool` (`512 × 16` tokens = `96.0 MiB`) against `U1–U5 + 8× U7`, KV waste drops from **81.1 % (`232.0 MiB`) to 3.4 % (`1.9 MiB`)**, `torch.cat` copies drop from **20 to 0**, and peak VRAM allocated drops from **1,790.8 to 1,143.5 MiB** (`-647.3 MiB`). With the fused **Triton PagedAttention** kernel (`--mode paged_triton`, `src/engine/paged_attention_triton.py`), decode reaches **85–406×** kernel speedup (`0.00000` bf16 error) and **72.85 tok/s** (`5.82 s`) — matching and beating `contiguous` (`70.43 tok/s`, `5.92 s`) while keeping the full VRAM win. Write-up: [`docs/acts/act4_paged.md`](docs/acts/act4_paged.md).

### Act 05 — Preemption and Offloading

Explore what happens when the KV pool fills up. Compare CPU offloading against discarding and recomputing KV state. Against a tight `128 × 16 = 2,048`-token pool (`24.0 MiB`), both modes complete **4/4 requests** with **1 preemption / 1 resume**, peak **123/128 blocks** (`1,051.3 MiB` VRAM), and **4/4 identical GPU outputs**. CPU swap (`28.4 ms` total for `5.25 MiB`) is **3.7× faster** than recomputing `U4`'s `446` tokens (`104.2 ms`), cutting wall time from **10.24 s to 9.79 s**. Write-up: [`docs/acts/act5_preempt.md`](docs/acts/act5_preempt.md).

### Act 06 — Prefix / Radix Cache

Reuse matching KV prefixes across requests to reduce redundant computation and memory consumption. Indexing full `16`-token prompt blocks with `RadixPrefixCache` across `U4`, `4× U8`, and `U11` skips **9,376 / 11,409 prefill tokens (82.2 % saved)**, cuts peak used blocks from **245 to 137** (`-108`), drops mean TTFT from **0.301 s to 0.105 s** (`2.9×` faster), and matches `none` **7/7** on GPU. Write-up: [`docs/acts/act6_prefix.md`](docs/acts/act6_prefix.md).

### Act 07 — Admission Control and Fairness

Introduce bounded queues, admission policies, cancellation handling, and fair scheduling under overload. Against an `8× U12` retry storm + `U9` cancellation + late `U1`/`U4`, guarded admission caps peak queue depth (**10 → 3**), rejects **6** storm retries fast, frees `U9`'s blocks immediately at token 4, cuts non-storm wait **3.1×** (**2.736 s → 0.869 s**), and halves GPU steps (**133 → 61**). Write-up: [`docs/acts/act7_admission.md`](docs/acts/act7_admission.md).

### Finale — Unified Serving Engine (`Acts 2–7` Combined)

`UnifiedServer` (`src/engine/unified_server.py`) combines continuous batching, chunked prefill (`256` tok), paged `BlockPool` + fused Triton PagedAttention, LRU prefix eviction before CPU swap preemption, and guarded fair admission with immediate cancellation cleanup. On a 15-request full-cast stress test (`U1–U12`) inside a tight `320 × 16` (`60.0 MiB`) pool, every mechanism fires cleanly in **`3.51 s`** (`49.80 tok/s`, **`1,065.2 MiB` peak VRAM**, **`81.7 ms` max prefill step**, **`35.8 %` prefill saved**, `3/3` swaps, `1` cancel, `6` fast rejects, `0` OOMs). Write-up: [`docs/finale.md`](docs/finale.md).

---

## The Simulated Users

The server is tested against different request patterns designed to expose different weaknesses.

| User | Behavior | Stress Scenario |
|---|---|---|
| U1 — Quick Chatter | Frequent short messages | Scheduling overhead |
| U2 — Novelist | Long conversations | KV cache growth |
| U3 — Prompt Bomber | Extremely large prompts | Prefill interference |
| U4 — RAG Reader | Repeated shared context | Prefix duplication |
| U5 — Roleplayer | Never-ending conversation | Memory exhaustion |
| U6 — Slow Reader | Consumes output slowly | Backpressure |
| U7 — Burst Crowd | Simultaneous requests | Queueing and admission |
| U8 — Prefix Twin | Shares prompts with others | Prefix reuse |
| U9 — Rage Quitter | Cancels generation | Resource cleanup |
| U10 — Memory Hog | Huge prompt, short reply | Worst-case KV allocation |
| U11 — Reconnector | Resumes or replays requests | Cache reuse and eviction |
| U12 — Retry Storm | Repeatedly retries requests | Fairness and overload |

Act 0 focuses on U1–U5; Act 1 introduces U10 — Memory Hog (a 27,994-token prompt held concurrently by eight users); Act 2 introduces U7 — Burst Crowd (ten short prompts arriving together at `t = 0.60 s`). Additional users are introduced as the serving engine evolves.

---

## Metrics and Observability

Every experiment should produce evidence.

The primary metrics include:

| Metric | Description |
|---|---|
| TTFT | Time To First Token |
| TPOT | Time Per Output Token |
| Inter-token Latency | Time between consecutive generated tokens |
| Throughput | Aggregate generated tokens per second |
| Peak VRAM | Maximum GPU memory consumption |
| KV Utilization | Fraction of available KV memory in use |
| Queue Wait Time | Time spent waiting before execution |
| p50 / p95 Latency | Request latency distribution |

Experiments should include:

- Before-and-after metric comparisons.
- Request scheduling timelines.
- GPU memory snapshots.
- KV block allocation visualizations.
- Failure logs and execution traces.
- Correctness tests.

The objective is to understand not just whether an optimization works, but why it works.

---

## Serving Inspector (Dashboard)

Engine runs emit `events.jsonl` and `telemetry.jsonl` into `runs/actN/`. The dashboard folds that single event log into every view, so the HUD, user cards, timeline, step waterfall, telemetry charts, event stream, and inspector cannot disagree.

```powershell
# Interactive "Break It Yourself" launcher (menu or direct flags)
.\.venv\Scripts\python.exe app.py
.\.venv\Scripts\python.exe app.py --act 4 --mode paged --block-size 16 --total-blocks 512 --dashboard
.\.venv\Scripts\python.exe app.py --replay runs\act5\swap

# replay a recorded run with playback controls (opens the browser)
.\.venv\Scripts\python.exe scripts\serve_dashboard.py --run-dir runs\act0

# run Act 0 with a live dashboard
.\.venv\Scripts\python.exe scripts\act0_baseline.py --dashboard

# export a self-contained offline HTML file
.\.venv\Scripts\python.exe scripts\export_dashboard.py --run-dir runs\act0 --out runs\act0\dashboard.html

# Act 1: run the OOM crash with the live dashboard (server stays open after the crash; Ctrl+C to stop)
.\.venv\Scripts\python.exe scripts\act1_oom.py --seed 0 --dashboard

# replay / export the Act 1 crash trace
.\.venv\Scripts\python.exe scripts\serve_dashboard.py --run-dir runs\act1
.\.venv\Scripts\python.exe scripts\export_dashboard.py --run-dir runs\act1 --out runs\act1\dashboard.html

# Act 2: run static vs continuous batching (both policies + comparison table)
.\.venv\Scripts\python.exe scripts\act2_batching.py --seed 0
.\.venv\Scripts\python.exe scripts\act2_batching.py --policy continuous --seed 0 --dashboard
.\.venv\Scripts\python.exe scripts\serve_dashboard.py --run-dir runs\act2\static
.\.venv\Scripts\python.exe scripts\serve_dashboard.py --run-dir runs\act2\continuous
```

Deep links work in replay and exports: `dashboard.html#t=6.2` freezes at 6.2 s, and `dashboard.html#t=6.2&u=U4` also pins user U4 in the inspector. For the Act 1 crash, `#t=22.9&u=U10` lands just after the OOM with the failed request pinned.

---

## Project Structure

```text
cache-me-if-you-can/
│
├── assets/
│   └── logo.png
│
├── src/
│   ├── engine/
│   │   ├── events.py            # EventLog: events + telemetry, live subscribers
│   │   ├── model_runner.py
│   │   ├── naive_server.py      # Act 1 naive accept-all server + OOM probes
│   │   ├── batch_cache.py       # Act 2 left-padded KV merge / drop helpers
│   │   ├── batching_server.py   # Act 2 static vs continuous BatchingServer
│   │   ├── chunked_server.py    # Act 3 full vs chunked ChunkedPrefillServer
│   │   ├── kv_pool.py           # Act 4 BlockPool + per-request BlockTable
│   │   ├── paged_server.py      # Act 4 contiguous vs paged PagedServer
│   │   ├── preempt_server.py    # Act 5 recompute vs CPU swap PreemptServer
│   │   ├── prefix_cache.py      # Act 6 RadixPrefixCache (refcounts + LRU)
│   │   ├── prefix_server.py     # Act 6 none vs radix PrefixServer
│   │   ├── admission_server.py  # Act 7 open vs guarded AdmissionServer
│   │   ├── kv.py                # KV bytes-per-token math
│   │   ├── scheduler/           # later acts
│   │   ├── kv_cache/            # later acts
│   │   └── prefix_cache/        # later acts
│   └── dashboard/
│       └── server.py            # stdlib HTTP server: /api/live, /api/run
│
├── dashboard/                   # Serving Inspector front-end (vanilla HTML/CSS/JS)
│   ├── index.html
│   ├── styles.css
│   └── app.js
│
├── scripts/
│   ├── act0_baseline.py
│   ├── act1_oom.py
│   ├── act2_batching.py
│   ├── act3_chunked.py
│   ├── act4_paged.py
│   ├── act5_preempt.py
│   ├── act6_prefix.py
│   ├── act7_admission.py
│   ├── serve_dashboard.py
│   ├── export_dashboard.py
│   └── ...
│
├── notebooks/
│   ├── act0_baseline.ipynb
│   └── ...
│
├── docs/
│   ├── mermaid.md
│   ├── dashboard.md
│   ├── diagrams/
│   └── acts/
│       ├── act0_baseline.md
│       ├── act1_oom.md
│       ├── act2_batching.md
│       ├── act3_chunked.md
│       ├── act4_paged.md
│       ├── act5_preempt.md
│       ├── act6_prefix.md
│       └── act7_admission.md
│
├── tests/
│   ├── test_events.py
│   ├── test_dashboard.py
│   ├── test_workload.py
│   ├── test_kv.py
│   ├── test_naive_server.py
│   ├── test_batch_cache.py
│   ├── test_batching_server.py
│   ├── test_chunked_server.py
│   ├── test_kv_pool.py
│   ├── test_paged_server.py
│   ├── test_preempt_server.py
│   ├── test_prefix_cache.py
│   ├── test_admission_server.py
│   └── test_app.py
│
├── runs/                        # gitignored experiment artifacts (logs, events, metrics)
├── app.py                       # interactive CLI launcher (run presets or replay)
├── PROJECT.md
├── README.md
└── LICENSE
```

The structure will evolve as new components are introduced.

---

## Success Criteria

The project is considered successful when:

- Every major bottleneck can be reproduced.
- Every optimization has a measurable before-and-after result.
- The serving engine can handle the original five-user workload within the available GPU memory budget after the relevant memory and scheduling improvements.
- Memory exhaustion produces controlled behavior instead of uncontrolled crashes.
- KV cache operations preserve correctness.
- Each experiment explains the engineering motivation behind its implementation.

---

## Scope and Non-Goals

This is an educational systems engineering project, not a production inference framework.

**In scope:**

- Single-GPU inference.
- Request scheduling.
- KV cache management.
- Memory optimization.
- Prefix caching.
- Performance profiling.
- Reproducible experiments.

**Out of scope:**

- Production-level throughput benchmarks.
- Multi-GPU distributed inference.
- Model training and fine-tuning.
- Supporting multiple model architectures.
- Reimplementing an entire production inference framework.

---

## References and Inspiration

The project explores concepts found in modern inference systems:

- [vLLM](https://github.com/vllm-project/vllm) — PagedAttention and continuous batching.
- [SGLang](https://github.com/sgl-project/sglang) — RadixAttention and structured LLM serving.
- [TensorRT-LLM](https://github.com/NVIDIA/TensorRT-LLM) — Optimized LLM inference.
- [FlashAttention](https://github.com/Dao-AILab/flash-attention) — IO-aware attention algorithms.

These projects serve as architectural references, not performance targets.

---

## Contributing

Contributions are welcome! See [`CONTRIBUTING.md`](CONTRIBUTING.md) for local setup, test commands (`pytest -q`, `node --check dashboard/app.js`), and starter ideas.

## License

This project is licensed under the Apache License 2.0. See [LICENSE](LICENSE).

Model weights and third-party dependencies retain their respective licenses.

---

<p align="center">
  <strong>Break it. Measure it. Understand it. Fix it.</strong>
  <br>
  <em>Cache Me If You Can.</em>
</p>
