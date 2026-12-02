<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/brand/llmtracefx-lockup-inverse.svg">
    <img src="assets/brand/llmtracefx-lockup.svg" alt="LLMTraceFX" width="309">
  </picture>
</p>

<p align="center">
  <strong>Measure what happened. Verify that it was correct. Optimize only what the evidence supports.</strong>
</p>

<p align="center">
  <a href="#quickstart">Quickstart</a>
  ·
  <a href="#current-capabilities">Capabilities</a>
  ·
  <a href="#research--publication">Research</a>
  ·
  <a href="SELF_HOST_GLM_RUNBOOK.md">Modal runbook</a>
  ·
  <a href="https://siddhantkhare.com/writing/ttft-http-client">Methods example</a>
  ·
  <a href="DESIGN.md">Design system</a>
</p>

<p align="center">
  <a href="https://github.com/Siddhant-K-code/LLMTraceFX/actions/workflows/ci.yml"><img src="https://github.com/Siddhant-K-code/LLMTraceFX/actions/workflows/ci.yml/badge.svg?branch=main" alt="CI status"></a>
  <a href="https://github.com/Siddhant-K-code/LLMTraceFX/actions/workflows/codeql.yml"><img src="https://github.com/Siddhant-K-code/LLMTraceFX/actions/workflows/codeql.yml/badge.svg?branch=main" alt="CodeQL status"></a>
  <a href="https://pypi.org/project/llmtracefx/"><img src="https://img.shields.io/pypi/v/llmtracefx" alt="PyPI version"></a>
  <a href="https://pepy.tech/projects/llmtracefx"><img src="https://static.pepy.tech/personalized-badge/llmtracefx?period=total&amp;units=INTERNATIONAL_SYSTEM&amp;left_color=BLACK&amp;right_color=GREEN&amp;left_text=downloads" alt="PyPI downloads"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-Apache--2.0-blue" alt="License: Apache-2.0"></a>
  <img src="https://img.shields.io/badge/python-3.11%20%7C%203.12%20%7C%203.13-blue" alt="Python 3.11, 3.12, 3.13">
  <a href="#perf-gate-in-ci"><img src="https://img.shields.io/badge/GitHub%20Action-perf%20gate-orange?logo=githubactions&amp;logoColor=white" alt="GitHub Action: perf gate"></a>
</p>

<p align="center">
  <img src="assets/brand/social-preview.png" alt="LLMTraceFX evidence and optimization report preview using synthetic example data" width="820">
</p>

<p align="center"><sub>The report values in this preview are synthetic interface examples, not benchmark results.</sub></p>

LLMTraceFX is an evidence-first inference toolkit for local models and
OpenAI-compatible streaming APIs. It collects measurements into one canonical
schema, checks model output with deterministic workloads, and recommends a
configuration only when it satisfies an explicit policy.

Related project: [agent-strace](https://github.com/Siddhant-K-code/agent-trace)
records coding-agent sessions (tool calls and decisions). LLMTraceFX measures
inference requests. The two share no code or dependencies; both can export
OpenTelemetry.

## Demo

The [evidence viewer Space](https://huggingface.co/spaces/siddhant-k-code/llmtracefx-evidence-viewer)
loading one real `collect-api` request to a local llama.cpp server
(Qwen2.5-0.5B-Instruct Q4_K_M, Apple M5 Pro) with its server metrics, then the
exported trace in Perfetto. It is a single request, not a benchmark result.

https://github.com/user-attachments/assets/fb060a1a-79d6-4f66-8d0c-735f92f0e793

## Research / Publication

Research based on earlier LLMTraceFX work is published as the peer-reviewed
conference paper **[Understanding GPU-Level Bottlenecks in Large Language Model
Inference](https://doi.org/10.1007/978-3-032-27448-9_18)** by Shubhanshu
Kushwaha, Mamata Samal, and Siddhant Khare. It appears in the *Proceedings of
International Conference on Data, Electronics and Computing: ICDEC 2025, Volume
1*, *Lecture Notes in Networks and Systems*, vol. 2003 (Springer, Cham, 2026),
pp. 211–224; first online August 2, 2026.

The paper discusses profiling LLM inference with LLMTraceFX, including memory
bandwidth, GPU interconnects, kernel overhead, and prefill/decoding. It reflects
an earlier research snapshot: this repository has continued evolving, and
current features and results should not be assumed to appear in or have been
validated by the paper.

```bibtex
@inproceedings{kushwaha2026gpu,
  author    = {Shubhanshu Kushwaha and Mamata Samal and Siddhant Khare},
  title     = {Understanding GPU-Level Bottlenecks in Large Language Model Inference},
  booktitle = {Proceedings of International Conference on Data, Electronics and Computing: ICDEC 2025, Volume 1},
  series    = {Lecture Notes in Networks and Systems},
  volume    = {2003},
  pages     = {211--224},
  publisher = {Springer},
  address   = {Cham},
  year      = {2026},
  doi       = {10.1007/978-3-032-27448-9_18},
  url       = {https://doi.org/10.1007/978-3-032-27448-9_18}
}
```

For research collaboration, reproducibility questions, or LLMTraceFX usage,
contact [siddhantkhare2694@gmail.com](mailto:siddhantkhare2694@gmail.com).
Please use [GitHub Issues](https://github.com/Siddhant-K-code/LLMTraceFX/issues)
for bug reports.

## KV-cache truth auditor demo

From a clean checkout, one offline command builds and verifies the deterministic
public proof:

```bash
make kv-cache-demo
```

It prints an expected-vs-observed table and writes the machine-readable table,
hash-bound evidence bundle, report, claim matrix, privacy-checked manifest, and
standalone verifier under `build/kv-cache-truth-demo/`. Representative rows:

| case | input | expected tokens/blocks | attested tokens/blocks | observed prompt work | verdict | output identity | evaluator | output/performance/quality eligibility |
|---|---:|---:|---:|---:|---|---|---|---|
| exact-duplicate | 9 | 8/n/a | 8/n/a | 1 | `verified_hit` | yes | yes | eligible/ineligible/not_applicable |
| interior-mutation | 9 | 3/n/a | 3/n/a | 6 | `partial_reuse` | yes | yes | eligible/ineligible/not_applicable |
| boundary-mutation | 9 | 4/n/a | 4/n/a | 5 | `partial_reuse` | yes | yes | eligible/ineligible/not_applicable |
| same-length-different-ids | 9 | 0/n/a | 0/n/a | 9 | `verified_miss` | yes | yes | eligible/ineligible/not_applicable |
| suffix-change | 9 | 8/n/a | 8/n/a | 1 | `partial_reuse` | yes | yes | eligible/ineligible/not_applicable |
| namespace-isolation | 9 | 0/n/a | 0/n/a | 9 | `verified_miss` | yes | yes | eligible/ineligible/not_applicable |
| capacity-revisit | 4 | 0/n/a | 0/n/a | 4 | `evicted` | yes | yes | eligible/ineligible/not_applicable |

The token-granular reference cache has no block observation, so block cells are
`n/a`. Timing and runtime memory remain `null`; the demo invents no benchmark
measurements. The seed, cold, and capacity-pressure rows are retained in
`truth-table.json` because they are part of the independently verified state
transition proof.

Verify the generated bundle without trusting the installed entry point:

```bash
uv run --offline --no-sync python -I \
  build/kv-cache-truth-demo/bundle/evidence_bundle.py verify \
  --public-dir build/kv-cache-truth-demo/bundle \
  --package-root .
```

This proves the auditor, independent oracle, synthetic attestation, output
evaluator, schemas, claim matrix, privacy checks, hashes, and verifier behavior.
It does **not** prove MLX or vLLM speedup, production cache correctness,
provider identity, GPU performance, latency improvement, or runtime memory
savings.

The main workflow is:

1. **Measure** with a collector or import an existing runtime artifact.
2. **Verify** the response against a pinned workload and retain failed or
   incomplete evidence.
3. **Compare and tune** candidates under one objective and stated constraints.
4. **Optimize** only after the collected evidence supports a recommendation.

## Install

```bash
uv tool install llmtracefx
```

This installs the `llmtracefx-*` commands from
[PyPI](https://pypi.org/project/llmtracefx/) into their own environment and puts
them on your `PATH`. The base install has no third-party runtime dependencies.
Extras use the usual syntax, for example `uv tool install "llmtracefx[mlx]"` on
macOS arm64. `yaml` adds YAML configs and policies (JSON needs nothing), and
`legacy` adds the dependencies of the earlier analyzer, API, and dashboard.

- Run one command without installing:
  `uvx --from llmtracefx llmtracefx-optimizer --help`.
- Use the library in a project: `uv add llmtracefx`.
- `pip install llmtracefx` also works.

The Quickstart below clones the repository instead, because it reads example
files from the source tree and uses the locked dependencies.

## Quickstart

The LLMTraceFX commands in this path use no API key, model download, network
request, or accelerator. Cloning the repository and installing uncached
dependencies can use the network. The commands then audit the environment,
materialize a deterministic workload plan, and write an inspectable API request
plan.

```bash
git clone https://github.com/Siddhant-K-code/LLMTraceFX.git
cd LLMTraceFX
uv sync --locked

mkdir -p output/quickstart

uv run llmtracefx-optimizer manifest \
  --output output/quickstart/environment.json

uv run llmtracefx-optimizer workloads generate-matrix \
  --model-id example/local-model \
  --model-family qwen3_next \
  --context-tiers 2k \
  --max-tokens 16 \
  --output-dir output/quickstart/matrix

env -u LLMTRACEFX_QUICKSTART_NO_KEY uv run llmtracefx-optimizer collect-api \
  --run-id api-plan \
  --provider example \
  --endpoint https://example.com/v1/chat/completions \
  --model-id example-model \
  --prompt-file examples/optimizer/api-smoke-prompt.txt \
  --output-dir output/quickstart/api-plan \
  --api-key-env LLMTRACEFX_QUICKSTART_NO_KEY \
  --dry-run
```

The last command writes `output/quickstart/api-plan/request_plan.json`. Its
`network_request_performed` field is `false`, and the dry run does not read an
API credential because the named variable is explicitly unset. In general, a
dry run does not require or transmit a credential. If its named variable is
already set, it reads the value only to detect unsafe embedding and redact the
plan.

Two more offline commands describe the optional Modal deployment harness:

```bash
uv run llmtracefx-deploy recipe
uv run llmtracefx-deploy budget --credit-usd 30
```

Neither command imports Modal, authenticates, creates resources, or performs a
network request.

### Measure a model on a local server

The commands above send nothing. To end in a measured result, point
`workloads run-api` at an OpenAI-compatible server you already run. This path
was tested with Ollama 0.35.1 and `mlx_lm.server` on an Apple M5 Pro laptop.
After the model is pulled (about 400 MB), `run-api` takes a few seconds.

```bash
ollama pull qwen2.5:0.5b-instruct-q4_K_M

uv run llmtracefx-optimizer workloads generate-matrix \
  --model-id qwen2.5:0.5b-instruct-q4_K_M \
  --model-family qwen2 \
  --context-tiers 2k \
  --output-dir output/quickstart/local-matrix

export LLMTRACEFX_LOCAL_KEY=local-server-ignores-this-placeholder

uv run llmtracefx-optimizer workloads run-api \
  --matrix output/quickstart/local-matrix/manifest.json \
  --output-dir output/quickstart/local-results \
  --provider ollama \
  --endpoint http://localhost:11434/v1/chat/completions \
  --model-id qwen2.5:0.5b-instruct-q4_K_M \
  --api-key-env LLMTRACEFX_LOCAL_KEY \
  --mode autoregressive \
  --category structured_json prose_reasoning

uv run llmtracefx-optimizer workloads summarize \
  --results output/quickstart/local-results
```

`run-api` prints each row's status and, for a completed row, whether the model
passed the task. A 0.5B model typically gets the JSON task right and misses
the reasoning one:

```text
[COMPLETED] structured-json-profile-extraction-2k-autoregressive (task pass: structured_json_exact_field_match=1.00)
[COMPLETED] prose-reasoning-two-train-gap-2k-autoregressive (task fail: exact_answer_pattern_match=0.00)
```

A row can instead end `failed` (the server returned an error or the stream
broke), `inconclusive` (the answer could not be graded) or `unsupported`.
`summarize` prints the pass rate and correct cases per minute as JSON. Each
row's evidence is under `output/quickstart/local-results/runs/<row>/`.

- **Credential:** `run-api` always reads a key from the variable named by
  `--api-key-env` and refuses an empty one. These servers ignore it, so any
  placeholder works. Choose one the model will not write, because the key is
  redacted wherever it appears in a stored response. Plain `http` is accepted
  only for `localhost`, `127.0.0.1` and `::1`, and such a request skips any
  configured proxy.
- **Other servers:** for `mlx_lm.server` or `llama-server`, set `--endpoint`
  to `http://localhost:8080/v1/chat/completions` (both default to port 8080),
  `--model-id` to the model the server loaded, and `--provider` to a label for
  the evidence. Only Ollama and `mlx_lm.server` were tested.
- **Measured:** the client-observed wall clock of each row (time to first
  token, the gaps between streamed deltas, and total time) and the task
  verdict. The first row includes the server loading the model if it was not
  loaded yet. For a warm measurement, rerun `run-api` with a new
  `--output-dir`.
- **Not measured:** energy or power, memory, a prefill and decode split, and
  token counts. Ollama reports usage in a stream only when the request asks for
  it, and `run-api` does not ask.
- **Code rows:** `code_completion` rows are graded by running the answer, which
  `run-api` refuses for any endpoint. Run them with `workloads run` against a
  local MLX checkpoint.

## Current capabilities

### Canonical evidence

Inference collectors and the llama.cpp importer produce `ExperimentRecord`
schema version 1. Instruments collection writes a separate, typed evidence
record for trace capabilities and supported Metal tables. Numeric measurements
carry a unit and a provenance:

- `measured_native`
- `measured_wall_clock`
- `provider_reported`
- `derived`
- `estimated`

Unavailable observations remain absent. They are not converted to zeros or
relabelled as measurements.

### Collection

- **MLX and MLX-LM:** run an existing local model directory on Apple silicon
  and record normalized timing and memory evidence. LLMTraceFX does not
  download the model.
- **OpenAI-compatible streaming APIs:** record client-observed headers,
  first-byte timing, first visible content, inter-event timing, completion
  state, and provider-reported usage without persisting the credential.
- **llama.cpp:** convert captured stdout and stderr into the canonical evidence
  schema. This parser does not launch or configure llama.cpp.
- **Ollama native API:** stream one request through `/api/chat` or
  `/api/generate` and record the server's own `load_duration`,
  `prompt_eval_duration`, `eval_duration`, `total_duration` and token counts
  (including `prompt_eval_cached_count`) as `provider_reported`, next to the
  client-measured TTFT and gaps between chunks. Ollama's OpenAI-compatible
  route drops these timers.
- **Apple Instruments:** check `xctrace` capability, print an execution plan,
  record a local command, or import an existing trace bundle. Supported Metal
  tables are reported narrowly rather than treated as generic GPU utilization.
- **NVIDIA GPU energy (NVML):** run one command and record device wide GPU
  energy from the driver's energy counter, plus sampled power. Totals are only
  highlighted when no other process used the GPU during the window. A running
  dcgm-exporter can be read instead with `--source dcgm-exporter`, and AMD
  GPUs with `--source amdsmi`.
- **Native Qwen MTP:** emit a capability report and an explicit unsupported
  record when the installed stack cannot produce trustworthy native-MTP
  evidence.
- **Server-side metrics (vLLM, SGLang, llama.cpp, TensorRT-LLM, NVIDIA
  Dynamo, legacy TGI):**
  snapshot a Prometheus endpoint before and after a run and diff the two.
  Server numbers such as queue time, server TTFT and cached prompt tokens by
  cache tier are only reported when the window provably contains exactly the
  requests you sent. Otherwise the window is marked `contaminated`,
  `incomplete`, `counter_reset`, `stats_not_enabled`, or `unverifiable`. KV
  cache usage is recorded as a point sample at each scrape. The TGI profile
  is legacy: Text Generation Inference is archived upstream, so the profile
  still reads existing servers with the same exit codes, adds a note to the
  evidence (`server-metrics diff` also prints it to stderr), and gets no new
  metrics.
- **Trace replay (Mooncake, BurstGPT requests and sessions, AIPerf
  `single_turn` and `multi_turn`, Weka agentic sessions, GitHub Copilot coding
  agent sessions, OpenTelemetry GenAI spans):** check a published
  arrival trace, plan its schedule offline, and replay it against an
  OpenAI-compatible endpoint at the recorded arrival times. Synthetic prompts
  keep Mooncake's and Weka's prefix sharing. `export otlp` output replays
  directly. A malformed trace is refused, not repaired.

### Export to observability tools

`export otlp` writes a record as OpenTelemetry spans in OTLP/JSON, using the
GenAI semantic conventions (`gen_ai.*`). The Collector `otlp_json_file` receiver
can read it, and it can be POSTed to any OTLP/HTTP `/v1/traces` endpoint, so
Jaeger, Tempo, Phoenix, or Langfuse can show it. `export perfetto` writes a
Chrome trace for [ui.perfetto.dev](https://ui.perfetto.dev).
`export perfetto-proto` writes a native Perfetto protobuf trace of one run or a
whole load sweep, with GPU power and in-flight counter tracks and flows from
each request's scheduled time to its dispatch. All outputs are
deterministic: IDs derive from the `run_id`, and every timing keeps its
provenance as a `llmtracefx.*` attribute. With `--api-evidence`, provider
reported cache reads, cache writes and reasoning tokens are written as
`gen_ai.usage.cache_read.input_tokens`,
`gen_ai.usage.cache_write.input_tokens` and
`gen_ai.usage.reasoning.output_tokens`, so trace backends show cache hits and
reasoning natively. A count the provider did not report is left out, never
written as zero.

`export otlp-metrics` aggregates many API runs into GenAI histograms in
OTLP/JSON: client duration, time to first chunk, time per chunk, token counts,
and server TTFT, TPOT and request duration. The same Collector receiver reads
it, and it can be POSTed to `/v1/metrics`. A value that was not measured is
left out, never filled in. GPU energy and average power from `gpu-energy`
evidence are exported as `llmtracefx.gpu.energy` and
`llmtracefx.gpu.power.average`, since the GenAI conventions have no energy
metric. Energy is also written as the OpenTelemetry hardware metric
`hw.energy`, one point per GPU, so backends that know the hardware conventions
can chart it with no mapping.

`export benchmark-report` writes each point of a load sweep as an llm-d
Benchmark Report v0.2 file, the format llm-d-benchmark uses to compare
harnesses. Fields the sweep did not measure are left out. See
[Benchmark Report v0.2 export](docs/load-sweeps.md#benchmark-report-v02-export).

A Collector config that reads both outputs. The receiver was renamed from
`otlpjsonfile` to `otlp_json_file` in opentelemetry-collector-contrib
v0.154.0; the old name still works as a deprecated alias and logs a warning.
`start_at` defaults to `end`, which skips everything already in a file
written before the Collector started, so set it to `beginning`:

```yaml
receivers:
  otlp_json_file:
    include:
      - /path/to/exports/*.jsonl
    start_at: beginning
exporters:
  debug:
    verbosity: basic
service:
  pipelines:
    traces:
      receivers: [otlp_json_file]
      exporters: [debug]
    metrics:
      receivers: [otlp_json_file]
      exporters: [debug]
```

### Perf gate

`gate` compares candidate records with baseline records of the same model,
workload, and platform, and exits 0 (pass), 1 (regression), or 2
(inconclusive). It reports inconclusive instead of guessing when a side has too
few runs, when runs are not comparable, when the metric's unit or provenance
differs, when the difference is within run-to-run noise, or when the noise is
larger than the allowed regression, so a noisy runner cannot pass by chance.
The same check ships as a GitHub Action; see [Perf gate in CI](#perf-gate-in-ci).

### Import results from other benchmark tools

`import` converts results you already have into an
`llmtracefx.imported_benchmark` artifact, without rerunning:

```bash
uv run llmtracefx-optimizer import vllm-bench vllm-result.json --output runs/base-0.json
uv run llmtracefx-optimizer import aiperf profile_export_aiperf.json --output runs/base-0.json
uv run llmtracefx-optimizer import guidellm benchmarks.json --benchmark 0 --output runs/base-0.json
uv run llmtracefx-optimizer import sglang-bench result.jsonl --output runs/base-0.json
uv run llmtracefx-optimizer import trtllm-bench report.json --concurrency 8 --output runs/base-0.json
uv run llmtracefx-optimizer import llama-bench bench.jsonl --benchmark 1 --output runs/base-0.json
```

`vllm-bench` reads the file written by `vllm bench serve --save-result`.
`aiperf` reads `profile_export_aiperf.json` (schema 1.0 to 1.7). The artifact
records the source tool, its version if the file has one, and the sha256 of the
source file. Statistics the tool computed, such as `p99_ttft_ms`, are labelled
`imported_derived`, and counts it reported are labelled `imported_reported`.
They are not LLMTraceFX measurements. When `vllm bench serve` wrote
`spec_decode_*` keys, they go to a separate `speculative` section with their
units (`acceptance_rate` stays a percent, per-position rates are fractions of
drafts). vLLM scraped those from the server's counters, so they cover every
request the server handled during the run, and `gate` does not compare them.
Without the keys the section says `not_reported`. See
[`vllm/benchmarks/serve.py`](https://github.com/vllm-project/vllm/blob/1ae1b64807ff6be2a0d3f942dbad0a59a663a02a/vllm/benchmarks/serve.py#L1136-L1181).
When the server ran with `--enable-per-request-metrics` and the benchmark with
`--save-detailed`, the file also holds `server_ttfts` and `server_queue_times`,
one value per request in seconds
([`serve.py`](https://github.com/vllm-project/vllm/blob/1ae1b64807ff6be2a0d3f942dbad0a59a663a02a/vllm/benchmarks/serve.py#L396-L408)).
LLMTraceFX converts them to `server_ttft_ms` and `server_queue_time_ms` with
mean, min, nearest-rank p50 to p99 and max, labelled `derived` with
`sample_provenance: server_reported`. Server TTFT runs from scheduling to the
first token, so it leaves out queue time and the network and is not the
client `ttft_ms`. `gate --metric server_ttft_ms.p99` uses a run only when every
completed request has a server value. Missing fields are omitted and listed,
never guessed. Malformed files, unsupported AIPerf schemas, cancelled or
incomplete runs, runs mixing models or phases, and multi-document
`--append-result` files are refused with exit code 2. Without `--output` the
artifact is written to stdout.

AIPerf also writes one record per request to `profile_export.jsonl` when run
with `--export-level records`. Pass it with `--records` and LLMTraceFX computes
the statistics itself instead of copying AIPerf's:

```bash
uv run llmtracefx-optimizer import aiperf profile_export_aiperf.json \
  --records profile_export.jsonl --slo-ttft-ms 500 --slo-tpot-ms 50 \
  --output runs/base-0.json
```

The artifact's tool is `aiperf-records`. Percentiles are nearest rank over
successful profiling records, with warmup and failed records left out, and
each carries its sample count and a distribution-free 95% interval when there
are enough records (the method `sweep-api` uses). Throughput is computed over
the records' own time window. With `--slo-*-ms` targets it also writes
`goodput` and `goodput_fraction`, where failed requests count as missed. These
values are labelled `derived`. The summary file is still required, because
the records name no model, endpoint, load or AIPerf version; it is checked the
same way and recorded with its sha256 as the companion. The import is refused
when the records span more than one profiling phase, repeat a request id, have
a field with the wrong type or unit, or do not add up to the summary's request
counts and token totals. Goodput is refused when a successful record lacks a
value for a target, for example TTFT from a non-streaming run. Each input file
may be at most 64 MiB.

`guidellm` reads a GuideLLM `benchmarks.json` report, version 1 (GuideLLM 0.5
and 0.6) or version 2 (0.7 and later). Other versions, and reports from 0.4 or
earlier, are refused. A report can hold several benchmarks (a sweep or several
rates); pick one with `--benchmark INDEX`, counted from 0. Without it, a report
with more than one benchmark is refused and the benchmarks are listed. Only the
successful requests' statistics are read: latency metrics such as
`time_to_first_token_ms` and `request_latency` keep GuideLLM's mean, median,
std, min, max and percentiles, and rates such as `requests_per_second` keep only
the mean, because GuideLLM's rate percentiles are instantaneous rates between
events. GuideLLM weights `inter_token_latency_ms` and `time_per_output_token_ms`
by output tokens, so they are not directly comparable with vLLM bench or
AIPerf. Errored and incomplete counts are kept; runs with errored requests are
not used by `gate`. A sweep benchmark and a single run with the same limits and
the same API route and streaming mode compare; version 1 reports get GuideLLM's
defaults for settings they leave out, and a run whose settings cannot be
resolved is not used by `gate`. Prompt and output text, endpoint URLs and API keys are never
copied.

`sglang-bench` reads the JSONL file that `python -m sglang.benchmark.serving`
(`sglang.bench_serving` in older releases) writes (`--output-file`, or a name
built from the backend and date). It
appends one line per run, so a file with several lines is refused unless
`--benchmark INDEX` picks one, counted from 0; write each run to its own file
if you want to gate them. The model comes from the saved `server_info`, so
files from servers other than SGLang, where `server_info` is null, are
refused, as are embedding benchmarks and runs where no request completed.
Latency statistics (`e2e_latency_ms`, `ttft_ms`, `tpot_ms`, `itl_ms`) and
throughputs are copied as `imported_derived`
([`serving.py`](https://github.com/sgl-project/sglang/blob/b6d4389a77970e31817536c3e182256fae6a6f73/python/sglang/benchmark/serving.py#L1864-L1931)). bench_serving does not
write a failed count. With `--output-details` it writes one `errors` entry per
request sent, so LLMTraceFX records `requests_sent` and counts
`failed_requests` as entries minus completed, labelled `derived`
([`serving.py`](https://github.com/sgl-project/sglang/blob/b6d4389a77970e31817536c3e182256fae6a6f73/python/sglang/benchmark/serving.py#L1954-L1975)). Without
`--output-details` both are unknown and `gate` does not use the run. When no
inter-token gap was recorded (`--disable-stream`, or one chunk per response),
TTFT is the whole response time and TPOT is 0 or slightly negative, so
`ttft_ms`, `tpot_ms` and `itl_ms` are left out and the streaming mode is unknown. Multi-turn runs record 0 input
tokens ([`serving.py`](https://github.com/sgl-project/sglang/blob/b6d4389a77970e31817536c3e182256fae6a6f73/python/sglang/benchmark/serving.py#L1676)), so the input token
total and input throughputs are left out and the run is not used by `gate`.
Goodput SLO targets are part of the load, so runs with different
`--goodput` settings never compare, on any metric. The model id is the
served model name, or the model path when there is none. The launch command,
API key, other server settings, prompts and outputs are never copied. Checked against SGLang
[`b6d4389`](https://github.com/sgl-project/sglang/tree/b6d4389a77970e31817536c3e182256fae6a6f73)
(v0.5.23).

`trtllm-bench` reads the file `trtllm-bench throughput` or `latency` writes
with `--report_json`
([`reporting.py`](https://github.com/NVIDIA/TensorRT-LLM/blob/e6ecd280fd1f77cad6496f81a7194afe29f8d5e8/tensorrt_llm/bench/dataclasses/reporting.py#L433-L645)).
The report does not record `--concurrency`, so pass the value the run used
with `--concurrency N` (0 or less for unlimited). If the run did not set it,
the default applies: pass 0 for `throughput` (default -1,
[`throughput.py`](https://github.com/NVIDIA/TensorRT-LLM/blob/e6ecd280fd1f77cad6496f81a7194afe29f8d5e8/tensorrt_llm/bench/benchmark/throughput.py#L249-L255)) and 1 for
`latency` (default 1,
[`low_latency.py`](https://github.com/NVIDIA/TensorRT-LLM/blob/e6ecd280fd1f77cad6496f81a7194afe29f8d5e8/tensorrt_llm/bench/benchmark/low_latency.py#L171-L177)). Without it the concurrency
is unresolved and `gate` does not use the file, and a value below the
report's measured average of concurrent requests is refused. Statistics are
copied as `imported_derived` in the units trtllm-bench writes:
`request_latency_ms` and, for streamed runs only, `ttft_ms`, `tpot_ms` and
`generation_throughput_per_user`, each with p50, p90, p95, p99, minimum,
maximum and average, plus `request_throughput`, `output_throughput`,
`total_token_throughput`, `output_throughput_per_gpu` and
`batch_full_output_throughput`. pN is the value at sorted index
`int(n * N / 100)`, so p99 is the maximum for 100 or fewer requests
([`statistics.py`](https://github.com/NVIDIA/TensorRT-LLM/blob/e6ecd280fd1f77cad6496f81a7194afe29f8d5e8/tensorrt_llm/bench/dataclasses/statistics.py#L103-L135)).
trtllm-bench writes no report when a request fails
([`asynchronous.py`](https://github.com/NVIDIA/TensorRT-LLM/blob/e6ecd280fd1f77cad6496f81a7194afe29f8d5e8/tensorrt_llm/bench/benchmark/utils/asynchronous.py#L235-L246)), so
`failed_requests` is 0, labelled `derived`. The token totals are the reported
per-request averages times the request count, also `derived`. The load is the
declared concurrency and the dataset's request count and input and output
length minimum, maximum and average. When fewer requests completed than the
dataset held, `--duration` stopped the run
([`throughput.py`](https://github.com/NVIDIA/TensorRT-LLM/blob/e6ecd280fd1f77cad6496f81a7194afe29f8d5e8/tensorrt_llm/bench/benchmark/throughput.py#L192-L198)); the report does
not record the duration, so `gate` does not use the run. Engine and parallel
settings and the GPU name are kept as run metadata and do not block a
comparison. A multi-turn request counts once, covering all its turns. Checked
against TensorRT-LLM [`e6ecd28`](https://github.com/NVIDIA/TensorRT-LLM/tree/e6ecd280fd1f77cad6496f81a7194afe29f8d5e8).

`llama-bench` reads the file llama.cpp `llama-bench -o json` or `-o jsonl`
writes
([`llama-bench.cpp`](https://github.com/ggml-org/llama.cpp/blob/f8caa5ea30b5775512906ae3b7ee53b21a7a6e1d/tools/llama-bench/llama-bench.cpp#L1802-L1851)).
Each test (for example `pp512` or `tg128`) is one set of settings repeated
`-r` times on one sequence, and a file usually holds several, so pick one with
`--benchmark INDEX`, counted from 0. The refusal lists the tests and the
settings that differ between them. `tokens_per_second` is the mean (`avg_ts`)
and, with 2 or more repetitions, the sample standard deviation (`stddev_ts`)
of the per-repetition rates, `(n_prompt + n_gen) / time`, so it is not total
tokens over total time
([`llama-bench.cpp`](https://github.com/ggml-org/llama.cpp/blob/f8caa5ea30b5775512906ae3b7ee53b21a7a6e1d/tools/llama-bench/llama-bench.cpp#L1563-L1577)).
`repetition_time_ms` is `avg_ns` divided by 1e6. Both are `imported_derived`.
`stddev_ns` is not imported because llama-bench computes it in unsigned
integers that overflow for long repetitions
([`llama-bench.cpp`](https://github.com/ggml-org/llama.cpp/blob/f8caa5ea30b5775512906ae3b7ee53b21a7a6e1d/tools/llama-bench/llama-bench.cpp#L102-L118)).
The importer checks `avg_ns`, `avg_ts`, `stddev_ts` and every `samples_ts`
value against `samples_ns` and refuses a file where they disagree. llama-bench exits without
writing a test when a repetition fails
([`llama-bench.cpp`](https://github.com/ggml-org/llama.cpp/blob/f8caa5ea30b5775512906ae3b7ee53b21a7a6e1d/tools/llama-bench/llama-bench.cpp#L2508-L2534)),
so `failed_requests` is 0, labelled `derived`. Repetitions count as
completed requests, and the token totals are `n_prompt` and `n_gen` times the
repetition count, also `derived`. The load is `n_prompt`, `n_gen`, `n_depth`
and the repetition count. The model id is the model file name without its
directory plus llama.cpp's model type. The llama.cpp build, thread, batch,
offload, KV cache and flash attention settings and the CPU and GPU names are
run metadata and do not block a comparison, so `gate` can compare two builds
or two settings on the same test. The file does not record warmup, `--numa`,
`--prio` or `--delay`. Checked against llama.cpp
[`f8caa5e`](https://github.com/ggml-org/llama.cpp/tree/f8caa5ea30b5775512906ae3b7ee53b21a7a6e1d) (b12535).

`vllm-otlp` reads the OTLP/JSON trace file the OpenTelemetry Collector file
exporter writes when vLLM runs with `--otlp-traces-endpoint`:

```bash
uv run llmtracefx-optimizer import vllm-otlp traces.jsonl \
  --model meta-llama/Llama-3.1-8B-Instruct --output runs/base-0.json
```

It maps the `llm_request` spans (instrumentation scope `vllm.tracing.otel`)
that vLLM writes once per finished sequence, checked against
[`output_processor.py`](https://github.com/vllm-project/vllm/blob/1ae1b64807ff6be2a0d3f942dbad0a59a663a02a/vllm/v1/engine/output_processor.py#L944-L1004)
at v0.34.0. The `gen_ai.latency.*` seconds become `ttft_ms`, `e2e_ms`,
`queue_time_ms`, `prefill_time_ms`, `decode_time_ms` and `inference_time_ms`
with mean, min, nearest-rank p50 to p99 and max, labelled `derived` with
`sample_provenance: measured_native`, because vLLM timed each value. Other
spans are counted and ignored. A request whose value is missing, negative, not
a number, or a 0 that vLLM also writes when it recorded nothing is left out of
that metric, and `unresolved` says why. A span with no output token, such as
an engine abort or error, keeps only its `e2e_ms` and `queue_time_ms`, because
vLLM then times its first token at the abort or error. With `n > 1` vLLM writes
one span per sequence under the same `gen_ai.request.id`, so
`completed_requests` counts sequences and the input token total is left
unresolved. The span does not name the model, so
`--model` is required, and it does not record the finish reason, so the failed
count stays unresolved and `gate` does not use these files.

`sglang-otlp` reads the same kind of file from SGLang run with
`--enable-trace --otlp-traces-endpoint`:

```bash
uv run llmtracefx-optimizer import sglang-otlp traces.jsonl \
  --first-token-timed --output runs/base-0.json
```

It maps the request root spans, named ` Req <rid>` with attribute `module`
`sglang::request` and instrumentation scope `sglang server`, checked against
[`trace.py`](https://github.com/sgl-project/sglang/blob/b6d4389a77970e31817536c3e182256fae6a6f73/python/sglang/srt/observability/trace.py#L574-L607),
[`req_time_stats.py`](https://github.com/sgl-project/sglang/blob/b6d4389a77970e31817536c3e182256fae6a6f73/python/sglang/srt/observability/req_time_stats.py#L592-L619) and
[`tokenizer_manager.py`](https://github.com/sgl-project/sglang/blob/b6d4389a77970e31817536c3e182256fae6a6f73/python/sglang/srt/managers/tokenizer_manager.py#L4267-L4335) at
v0.5.23. The `gen_ai.latency.*` seconds become `ttft_ms`, `e2e_ms`,
`prefill_time_ms`, `decode_time_ms` and `inference_time_ms`, labelled like
`vllm-otlp`. SGLang writes no queue time; its prefill and inference times
include the scheduler queue wait. Without `--enable-metrics`, SGLang times a
non-streaming request's first token when its first output batch arrives, up
to 50 tokens late, and the span does not show which case applies. So
`ttft_ms`, `prefill_time_ms` and `decode_time_ms` are left unresolved unless
you pass `--first-token-timed`, which confirms that every client streamed or
the server ran with `--enable-metrics`. Spans whose
`gen_ai.response.finish_reasons` holds `abort` are counted in
`run.failed_request_spans` and left out of the metrics. A request SGLang
rejects before dispatch, such as an over-long prompt, ends no span, so
`failed_requests` stays unresolved and `gate` does not use these files. Spans
without a finish reason and all spans of `n > 1` requests (SGLang traces a
prefix-cache warmup for those that looks like a sample) are listed there too.
A span with no output token keeps only `e2e_ms` and `inference_time_ms`.
The model comes from `gen_ai.response.model`; `--model` fills it in when no
span names it and is refused if it differs. Spans from a
prefill or decode server of a disaggregated deployment are not mapped.

`trtllm-otlp` reads the same kind of file from `trtllm-serve` run with
`--otlp_traces_endpoint` and `return_perf_metrics: true` (or
`perf_metrics_output_dir`) in the engine configuration. Without perf metrics
TensorRT-LLM writes no spans.

```bash
uv run llmtracefx-optimizer import trtllm-otlp traces.jsonl \
  --model meta-llama/Llama-3.1-8B-Instruct --output runs/base-0.json
```

It maps the `llm_request` spans (instrumentation scope `trt.llm`) that
TensorRT-LLM writes once per finished request, checked against
[`result.py`](https://github.com/NVIDIA/TensorRT-LLM/blob/e6ecd280fd1f77cad6496f81a7194afe29f8d5e8/tensorrt_llm/executor/result.py#L940-L1041)
at 1.4.0rc5. The `gen_ai.latency.*` seconds become `ttft_ms`, `e2e_ms` and
`queue_time_ms`, labelled like `vllm-otlp`; the span has no prefill, decode or
inference time. A value of -1 (TensorRT-LLM had none) or a TTFT or e2e of 0
is left out and listed in `unresolved`; a queue time of 0 is kept, because
TensorRT-LLM writes it for a request scheduled at once. Spans that finished
with `cancelled` or `timeout` are counted in `run.failed_request_spans`, but a
request that failed without perf metrics writes no span, so `failed_requests`
stays unresolved and `gate` does not use these files. Spans without a finish
reason, `n > 1` spans (they mix the candidates' values) and spans that show a
disaggregated deployment (`not_finished`, `length` with `max_tokens` 1 as a
context server ends, or a nonzero `gen_ai.latency.kv_cache_transfer_time`)
are listed there too. Beam search writes one span per beam with the same
`gen_ai.request.id`, so spans that share a request id are skipped as well.
The span names neither the server role nor `best_of`, so import the trace of
an aggregated server, and note that with sampling and `best_of` above `n` a
span holds the candidate that finished the request. The span does not name
the model, so `--model` is required.

Every import also runs conformance rules: checks across the whole run for a
file whose fields are each well formed but that cannot describe what the tool
claims to have measured. A rule that trips does not refuse the import. The
artifact gets a `conformance` section with status `inconclusive` and the
rule's message, `import` prints it, and `gate` leaves the run out. A rule
runs only when the file states what it needs; the section lists the rules
that ran (`pass` when none tripped, `not_checked` when none applied).
Artifacts written before the rules existed have no section and are read as
before.

| Rule | Tools | Trips when | Upstream report |
| --- | --- | --- | --- |
| `request-count-mismatch` | `vllm-bench`, `aiperf`, `aiperf-records`, `guidellm` | completed, failed and incomplete requests do not add up to the request count the run declares (AIPerf's profiling `requests` or `request_count`), or add up to more than a cap (vLLM's `num_prompts`, GuideLLM's `max_requests`; a dataset shorter than the cap ends those runs early). Runs that a duration, session count, fixed schedule, trace dataset or warmup and cooldown window could stop early are not checked | [kubernetes-sigs/inference-perf#913](https://github.com/kubernetes-sigs/inference-perf/issues/913) |
| `first-token-after-end` | `vllm-bench`, `sglang-bench`, `trtllm-bench`, `guidellm`, `aiperf`, `aiperf-records` | a TTFT statistic is later than the same end-to-end latency statistic, beyond 0.1% plus 1 ms of rounding. When TTFT may cover fewer requests than latency (GuideLLM, AIPerf summaries) only the maximums are compared; `aiperf-records` checks each record | |
| `warmup-prompt-reuse` | `aiperf-records` | a profiling record re-sends a warmup record's `conversation_id`, so the server's prefix cache already holds the prompt. Checked when every record has a `conversation_id` and there is a warmup phase | [ai-dynamo/aiperf#1656](https://github.com/ai-dynamo/aiperf/issues/1656) |
| `timestamps-out-of-order` | `aiperf-records` | a successful profiling record's `request_ack_ns` is before its `request_start_ns` or after its `request_end_ns` | |

The cases under
[`tests/optimizer/fixtures/conformance`](tests/optimizer/fixtures/conformance/cases.json)
pair each rule with a file that trips it and clean files that do not, so
another harness can run the same corpus against its own parser.

Imported artifacts work with `gate` only. Gate N baseline imports against N
candidate imports from the same tool, model, endpoint and load, naming a metric
and statistic:

```bash
uv run llmtracefx-optimizer gate --baseline runs/base --candidate runs/head \
  --metric ttft_ms.p99
```

The metric names differ per tool: `ttft_ms.p99` for vLLM bench,
`time_to_first_token.p99` for AIPerf, `time_to_first_token_ms.p99` for
GuideLLM, `ttft_ms.p99` for SGLang, `request_latency_ms.p99` or
`ttft_ms.p99` for trtllm-bench and `tokens_per_second.mean` for llama-bench.

Runs are comparable only when their total input tokens match, and for latency
metrics their total output tokens too. Use a fixed dataset and seed, and for
vLLM pass `--ignore-eos` so every run generates the same number of tokens.
Otherwise the gate reports inconclusive. Runs with failed requests are not
used, except for `goodput` and `goodput_fraction` from `--records` imports,
which count failures as misses. Goodput runs are matched on SLO targets and
the number of requests sent instead of token totals, because token totals
leave failed requests out.

They cannot be used with `compare` (no per-prompt hashes or correctness
results), mixed with LLMTraceFX records, or gated across tools. AIPerf summary
imports and `--records` imports count as different tools. See
[`docs/ecosystem-gap-analysis.md`](docs/ecosystem-gap-analysis.md) for the
full mapping and refusal rules.

### Load sweeps and goodput

`sweep-api` sends the same requests at several concurrency levels or request
rates and reports latency percentiles, throughput, goodput against TTFT, TPOT
and E2E targets, and whether the load generator kept up:

```bash
uv run llmtracefx-optimizer sweep-api --run-id sweep \
  --endpoint http://127.0.0.1:8000/v1/chat/completions --model-id my-model \
  --prompt-file prompt.txt --concurrency 1,4,16 --requests-per-point 64 \
  --stream-include-usage --slo-ttft-ms 500 --slo-e2e-ms 8000 \
  --output-dir results/sweep
```

Requests in a sweep overlap, so its numbers describe the server under that
load, not any single request. A sweep writes `sweep.json` and no
`record.json`. `gate`, `compare` and the single-request exports refuse it,
and `export perfetto-proto` and `export benchmark-report` read it. Failed requests
count against goodput, and a value that cannot be checked is withheld with a
reason. Each percentile gets a distribution-free 95% confidence interval when
there are enough requests (p95 needs 72, p99 needs 368), and
`--warmup-requests N` leaves the first N requests of each point out of the
numbers. Remote endpoints need `--allow-remote-load`. See
[`docs/load-sweeps.md`](docs/load-sweeps.md) for what a sweep can claim,
the goodput rules and the scheduling diagnostics. `sweep-llama-cpp`,
`sweep-mlx` and `sweep-ollama` run the same sweep against llama.cpp's native
`/completion` endpoint, in-process mlx-lm and Ollama's native API.

### Verification and resumability

The workload catalog covers code completion, structured JSON, and prose
reasoning across pinned context tiers. A workload pack replaces it with your own
prompts (see [Your own workloads](#your-own-workloads)). `workloads
generate-matrix` writes the prompts, hashes, runner configs, and planned
commands without loading a model.

`workloads run` and `workloads run-api` verify that the prompt, workload
version, run binding, and artifact hashes still match. A complete hash-matching
run is resumed by default. Failed, partial, mismatched, and unsupported rows
remain visible instead of being scored as successes.

### Controlled vLLM crossover protocol

`llmtracefx-vllm-crossover plan` renders the preregistered Qwen3-8B vLLM
compilation crossover offline. It defines separate fixed-token-count and
natural-output lanes, eight fresh eager/compiled lifecycle pairs per lane,
counterbalanced order, whole-pair uncertainty, and a strict list-rate budget.

```bash
uv run --offline --no-sync llmtracefx-vllm-crossover plan
make vllm-crossover-verify
```

These commands do not authenticate, contact CloudRift or Modal, download a
model, use a GPU, or authorize spend. The controlled lane fixes decode-step
count, not output identity; unequal output token arrays are never described as
output-controlled. A paid `run` requires a separate exact-plan authorization
receipt and controls Docker only on an already provisioned local host. It
contains no provider or SSH client. Any temporary public-key access is managed
out of band; passwords, private keys, API tokens, host addresses, usernames,
ports, and provider credentials are not accepted. Authorization is
content-hashed, bound to the exact resolved workspace, and authenticated with
an OpenSSH detached signature against an operator-managed authorized-signers
file. It also binds the pinned image, billing start, zero-retry rule, and
external shutdown deadline. Every Docker command targets only
`unix:///var/run/docker.sock`; Docker/SSH routing environment variables are
rejected and host subprocesses receive a fixed minimal environment.

Only a fully completed 32-cell workspace can be published with
`llmtracefx-vllm-crossover-results build --workspace ... --output ...`. The
builder revalidates lifecycle, hardware, prompt, output, correctness, budget,
and teardown evidence; it resamples whole lifecycle pairs and preserves
unobservable request/compile fields as explicit nulls.
Serving cumulative time is model initialization plus measured request
durations; inter-request progress-receipt I/O is excluded and remains visible
only in host lifecycle time. A natural-lane causal-speedup claim additionally
requires correct, identical, reproducible outputs and a whole-pair timing
interval whose upper endpoint is nonpositive. Identical lifecycle-pair quality
effects are reported as deterministic observed agreement, not as a zero-width
confidence interval.
All bootstrap procedures use only eight independent lifecycle pairs and may
under-cover; controlled crossover support additionally requires the exhaustive
sign-symmetry permutation gate, while natural timing and nondegenerate quality
intervals have no such backstop.

### Modal L4 crossover protocol delta

`llmtracefx-modal-l4-crossover plan` renders a separate protocol identity,
`qwen3-8b-vllm-crossover-modal-l4-v1`, for one future Modal L4 execution of the
same sealed experiment. The scientific core is unchanged: the same pinned model
revision and runtime pins, two lanes, eight adjacent eager/compiled pairs per
lane, the same 32-cell counterbalanced schedule, 144 fixed-token-count
controlled requests and 12 natural requests per cell, whole-pair statistics
reusing the existing results core, and no extrapolation.

```bash
uv run --offline --no-sync llmtracefx-modal-l4-crossover plan
make modal-l4-crossover-bundle modal-l4-crossover-verify
```

Neither command imports the Modal SDK, authenticates, creates a container,
downloads a model, uses a GPU, or authorizes spend. **The protocol is currently
refused**: an offline arithmetic gate (described below) shows the sealed design
cannot fit one controlled cell inside its own timeout on an L4, so the
execution preflight stops before authenticating. Everything that follows
describes the preregistered design and the gates that would guard it.

Work would run through Modal Functions and RPC only, never a public web
endpoint, on one L4 with four physical CPU cores and 32 GiB, one live cell,
`max_containers=1`,
`min_containers=0`, single-input concurrency, single-use cell containers, zero
retries, and an explicit timeout per stage. Any observed second attempt, crash,
preemption, timeout, or missing terminal receipt invalidates the run and
triggers teardown.

The priced envelope is 15,240 container seconds ($4.5985056) plus a $0.48
volume reservation covering one active and four post-delete days, totalling
$5.0785056 against a $6 hard cap; the $0.9214944 contingency is never spent on
science. The application ledger is mandatory and is explicitly not provider
proof: provider-reported spend stays null until an external sanitized receipt
exists. Before execution the official rates are re-fetched and hashed, and the
run is refused if any official rate is higher or a new charge appears.
Authentication uses only the operator's standard local Modal profile;
`MODAL_TOKEN_ID`, `MODAL_TOKEN_SECRET`, profile, config, server, environment,
and routing overrides plus credential-shaped variables are rejected by name and
never read.

A fail-closed GPU memory gate runs once, ahead of the whole measured block,
as two isolated canaries; it is not re-run before each individual cell, and no
measured cell is dispatched unless both canaries pass. Runner arguments stay
BF16, tensor parallel 1, one sequence, 0.94 utilization, no prefix or
speculative decoding, and a context length of exactly the longest frozen prompt
array plus 96. CPU staging verifies 15 files and 16,397,461,266 bytes and seals
the token arrays; the eager and compiled canaries then run the actual longest
controlled prompt for 96 steps and must observe exactly one L4, the pinned
runtime, sufficient KV capacity, no OOM, a full terminal completion, and a peak
at least 512 MiB below total VRAM. Nothing is tuned to make the gate pass; a
failure publishes a refusal.

#### The approved design is infeasible on an L4, and is refused offline

Before any of that, an arithmetic gate decides whether the sealed design can
run at all, and finds that it cannot. One controlled cell generates 144 x 96 =
13,824 output tokens. Each sequential, non-speculative BF16 token requires a
complete batch-1 decoder pass. The pinned safetensors index reports
16,381,470,720 tensor bytes. The proof excludes the 1,244,659,712-byte
row-gathered input embedding, grants 16 MiB for every norm and other non-dense
tensor, excludes safetensors headers, and grants a further 128 MiB on-chip
cache allowance, leaving a conservative 14,985,816,064-byte HBM traffic floor
per token. It also grants the L4
322,122,547,200 bytes/s (300 GiB/s), more than the advertised 300 GB/s. Even
then a cell must move 207,163,921,268,736 bytes, requiring exactly
643.121455078125 seconds of decoding alone against the sealed 480-second
timeout: 1.340 times
over before container start, weight load, engine initialization, prefill, or
CUDA-graph capture. The cell needs 28.8 tokens/s while this conservative ceiling
is 21.495162213676 tokens/s.

Every input is a constant this protocol already pins, every step is exact
integer arithmetic, and the whole proof runs offline, so
`llmtracefx-modal-l4-execute preflight` refuses the run as its very first
action — before the credential-exposure gate, before authentication, before the
official-rate fetch, before the SDK is imported, and before any provider call
or spend. The assumptions are deliberately generous to feasibility (peak rather
than achieved bandwidth, weights only, no KV-cache or activation traffic, and
zero setup time), so the real figure can only be worse.

This is a refusal, not a repair. The sample size, the request and token counts,
the timeout, and the accelerator are all preregistered, so lowering *n*,
retuning the runner, extending the timeout, or moving to a different GPU would
be a different experiment rather than this one. The verdict ships in the
preregistration bundle as `decode-feasibility.json`, in the plan hash the
authorization is bound to, and in the claim matrix as
`controlled-cell-decode-feasible-on-l4`. Note that a canary could never have
caught this: one 96-token canary needs about 4.47 seconds against the
300-second eager and 420-second compiled canary timeouts and passes comfortably.

The durable refusal state records staging `0`, canaries `0/2`, analytic cells
`0/32`, retries or reschedules `0`, inferred spend `$0`, and provider-reported
spend `null`. No run-scoped identity, app, function, container, volume, or
secret was created, so teardown was not required and zero live experiment
resources is true by construction. It was not independently observed through
Modal because the control plane was never contacted. A prior process `ERROR`
was an auxiliary-agent configuration failure, not provider execution, a
scientific attempt, or permission to retry.

Modal exposes no host page-cache drop and no dedicated-host reservation, so
those CloudRift requirements are removed from this protocol only. Fresh
single-use containers, unique writable cache directories, a disabled compile
cache, a read-only shared model volume, and zero hidden warmups remain
observable; physical host reuse, host page-cache state, and volume/backend
caching do not. Placement is a narrower case: it is chosen by Modal and never
controlled, and the physical host is never identified, but whether the two
cells of a pair landed in the same *anonymized* placement group is derived
from their nonce-bound GPU commitments and published per pair. Results are
therefore descriptive, provider-conditioned paired comparisons: pure causal
compilation, hardware-matched, and natural causal speedup claims are
unsupported by construction.

#### Execution surface

`llmtracefx.optimizer.lab.qwen3_8b.modal_l4_app` is the only module in the
package that imports the Modal SDK. It declares authenticated internal
Functions over RPC and no web endpoint: a CPU staging Function on a slim image
pinned to `huggingface_hub==1.29.0`, a CPU verification Function on the
digest-pinned runtime image that checks 15 files and 16,397,461,266 bytes and
seals the prompt token arrays, two L4 canary Functions, two L4 cell Functions,
and a CPU analysis Function. Every Function is declared from the sealed plan
with four cores, 32 GiB, its own explicit timeout, `retries=0`,
`max_containers=1`, `min_containers=0`, `buffer_containers=0`, `max_inputs=1`,
`single_use_containers=True`, and one input at a time. CPU Functions carry no
accelerator argument at all, accelerated Functions mount the run-scoped model
volume read-only, and no `modal.Secret` is created or read anywhere.

Measurement is not reimplemented. The cell Function calls the existing
CloudRift crossover cell runner, so the deterministic environment, the memory
sampler, the frozen `_llm_kwargs`, the request records, and the terminal-shape
checks are the same code. There are exactly two deliberate differences. The
first is the hardware gate: the CloudRift gate admits one exact RTX 4090, so
this delta has an L4 gate that pins the accelerator name and count and records
the provider-managed driver instead of pinning it. The second is that a Modal
Function returns a value instead of leaving a file on a host, so ordinary and
out-of-memory failures become terminal refusal receipts rather than a reason
lost inside a provider stack trace.

`llmtracefx-modal-l4-execute preflight` runs every pre-SDK gate and stops before
the SDK is imported. The decode-bandwidth feasibility proof above runs first
and, for the sealed design, ends the run there. Behind it: environment overrides
are rejected by name without reading a value; the coordinator
credential-exposure attestation is read and must be cleared; the authorization
is verified against an OpenSSH detached signature and bound to the exact plan
hash, clean source head, nonce, run-scoped names, image reference, workspace
path, rate-receipt hash, credential-exposure attestation hash, and
signed-headroom receipt hash, inside a bounded UTC `[not_before, expires_at)`
window with an explicit maximum duration; the source-checkout gate confirms
real git is clean at exactly that head; the official rate documents are
re-fetched and hashed (never parsed for numbers); and account headroom comes
from a sanitized control-plane probe or a separately signed operator receipt —
never from silence. That headroom receipt is not a bare dollar figure: it is a
closed schema carrying the protocol, plan hash, source head, nonce, amount, and
its own strict UTC validity window, which must cover the whole authorization
window, and the authorization names its exact hash so a receipt signed for one
run cannot be replayed into another. No account, workspace, or profile
identifier may appear in it.

`run` would then import the SDK, probe it against the pinned and inspected Modal
1.6.4 API surface, and validate the standard local Modal profile with a
read-only probe whose output is discarded, all before the app module is
imported or any resource-creating or paid provider operation begins. Only then
would it execute staging, verification, the eager canary, the
compiled canary, the 32 sealed cells only if both canaries pass, and the
analysis inventory, sequentially, reserving each lifecycle in the ledger before
every call. A second attempt, crash, preemption, timeout, or missing terminal
receipt stops the run where it stands, with no replacement cells.

Teardown runs in a `finally` on every path: the outstanding call is retained
until it is cancelled with container termination, the ephemeral app context
exits (a local action, never claimed as provider deletion proof), the run-scoped
volume is deleted, and the volume listing — the only named-resource inventory
Modal exposes — is read back into a sanitized receipt. Scale-to-zero is read
from function autoscaler stats, but not as a single sample the instant the
context exits: the scaledown window for these functions is two seconds and the
control plane is eventually consistent, so one immediate reading observes
timing rather than teardown. The gate polls within an exact, finite budget
instead — at most twelve samples five seconds apart, 55 seconds worst case —
and a function that has not reported zero by the deadline is recorded as
unverified. Re-reading an autoscaler counter is control-plane cleanup
verification, never a scientific retry: nothing measured is re-run, no call is
re-dispatched, and the one-attempt-per-lifecycle rule is untouched.

Modal exposes no per-container delete, no `App.stop()`, and no app or container
inventory, so none is claimed; each is published as an explicit unsupported
control, as is the absence of a pre-run spend authority, and any ambiguity (a
listing that could not be performed) fails the teardown closed. A complete run
whose teardown is incomplete is a refusal, not a result — but a refusal keeps
its evidence. Cells and canaries that were already dispatched were already paid
for, so their terminal receipts are written under a clearly-named
`refused-evidence/` subtree alongside a `refusal-receipt.json`. None of those
names is a name the result path reads, so a refusal still cannot be replayed as
a result, and no paid receipt is thrown away because a later control-plane
observation turned out to be ambiguous.

The provider-native results analysis remains implemented and adversarially
tested for auditability, but it is dormant for this protocol identity.
`modal_l4_crossover_results.analyze_modal_run` requires the exact sealed
feasibility receipt, which is negative, so no completed result bundle can be
accepted. Its orchestration SHA-256 is an integrity checksum, not an
authenticity proof. Any future feasible protocol identity must add an external
trust anchor for authorization and execution receipts before enabling result
publication; it must not reinterpret this identity's hypothetical-device test
fixtures as evidence.

#### Credential exposure gate

A standard-profile credential was exposed outside this system. The coordinator
reports that it was never used by the experiment, was revoked, and was replaced
through the normal local flow without sharing; no value or derived identifier
was recorded. If a future feasible protocol is separately approved, provider
execution stays blocked until those facts are supplied as a signed execution
gate artifact in the closed booleans-only schema. The
feasibility refusal runs first; the credential gate would run second, before the
environment check, authorization verification, or SDK import. An absent or
malformed attestation is a refusal, never an assumption of clearance.

The attestation and every stored verdict record status only —
`exposed_profile_credential_never_used_by_experiment`,
`exposed_profile_credential_revocation_confirmed`,
`fresh_local_profile_created_without_sharing`,
`fresh_profile_shared_anywhere`, a confirmer name, a timestamp, and a short
reason. Fields whose names look like a token, a secret, a hash, a prefix, a
fingerprint, an account, or screenshot metadata are refused by name, extra
fields outside the allowlist are refused, and a reason that looks
credential-shaped is refused without being stored. No credential value, hash,
prefix, or derived identifier is ever read or written by this code. The
authorization receipt binds the hash of that booleans-only attestation
document, so a cleared gate cannot be swapped for another after signing, and a
completed result bundle is refused unless its gate verdict is cleared.

The evidence schema has no separate `refuted` state, so the offline-disproved
L4 feasibility claim is encoded as `unsupported` with explicit
`offline_decode_bandwidth_arithmetic` provenance and the arithmetic receipt.

### Tune within one target

`tune` reads existing `verification.json` and `final_record.json` files. It
does not load a model or execute a benchmark. A policy chooses one objective
and can constrain pass rate, quality metric, peak memory, latency, provenance,
repetition count, and coefficient of variation.

```bash
uv run llmtracefx-optimizer tune \
  --results output/results \
  --policy examples/optimizer/tune-policy-fastest-under-20gb-m5-pro.json \
  --output output/tune-report.json \
  --explain

uv run llmtracefx-optimizer tune-report \
  --input output/tune-report.json \
  --output output/tune-report.html
```

The HTML report is a deterministic, self-contained view with inline CSS, no
JavaScript, and no CDN. Local paths are redacted unless `--include-paths` is
set.

### Cross-system comparison

`tune` compares configurations within one model and hardware target. `compare`
works across already-collected local and hosted systems. It is offline: it
loads no model, calls no API, deploys nothing, and runs no benchmark.

The command accepts only result directories shaped by `workloads run` or
`workloads run-api`: each row must have `verification.json` and the referenced
`final_record.json`. API rows also validate the collector's
`api_evidence.json` and completion marker. Flat `collect-api` output is not
accepted because it has no workload verification or quality result.

Use separate result directories for repetitions. Reusing one directory resumes
the completed row instead of measuring it again. Pass every repetition to
`--results`; duplicate paths count once.

```bash
uv run llmtracefx-optimizer compare \
  --results \
    artifacts/local/rep-1 artifacts/local/rep-2 \
    artifacts/frontier-api/rep-1 artifacts/frontier-api/rep-2 \
    artifacts/flash-api/rep-1 artifacts/flash-api/rep-2 \
  --policy examples/optimizer/compare-policy-local-vs-api-latency.json \
  --output artifacts/cross-system-compare.json \
  --explain

uv run llmtracefx-optimizer compare-report \
  --input artifacts/cross-system-compare.json \
  --output artifacts/cross-system-compare.html
```

Systems are compared only within a comparable stratum: identical workload and
version, prompt hash, context tier, evaluator, output cap, sampling, and request
shape. Different or unknown settings remain separate. System identity retains
model and revision, provider, runtime and backend, accelerator, quantization,
reasoning settings, endpoint route, decode mode, and collection configuration.

The collection configuration is `command.config_hash` in each `record.json`.
The `collect-mlx`, `native-mtp collect`, `collect-ollama` and `collect-api`
collectors also write the exact settings they hash as `command.config`,
including defaults that never appear in `argv`, so a reader can name the
setting two differing hashes disagree on. Records written before this carry
only the hash.

The report can carry pass rate, quality, total latency, client or local
first-token timing, correct cases per minute, provider-reported usage, and
estimated cost metrics where those values exist. It does not:

- rank local prefill timing against hosted client-observed time to first visible
  content;
- invent hosted peak memory or replace missing evidence with zero;
- combine objectives into a blended score;
- choose a winner when the evidence is tied, within noise, or limited to one
  system.

A hosted run whose stream tripped a timing rule (`reasoning-in-content` or
`buffered-stream`, see [Stream conformance](#stream-conformance)) keeps its
other metrics, but its time to first content is left out and the reason is
listed under the system's missing evidence.

Cost objectives require `--pricing` with a versioned manifest. No rates are
built in or fetched. Every monetary result is estimated from provider-reported
usage and the supplied rate entry. The file
`examples/optimizer/pricing-manifest-illustrative.json` contains invented
demonstration values and must not be used as a current price list.

`compare-report` renders a deterministic, self-contained HTML file. Paths and
endpoint hosts are redacted by default; `--include-paths` is explicit opt-in.
Prompt text, response text, reasoning content, and credentials are not fields
in the comparison schema.

See the synthetic, non-benchmark
`examples/optimizer/compare-report-example.json` and the example policies
`compare-policy-local-vs-api-latency.json` and
`compare-policy-cost-per-correct-case.json`.

#### Paired A/B

`compare-ab` answers a narrower question than `compare`: two sets of runs, A
and B, were meant to differ only in the settings you name. Did they, and did
the change move pass rate, total latency or time to first token?

```bash
uv run llmtracefx-optimizer compare-ab \
  --a artifacts/q4/rep-1 artifacts/q4/rep-2 \
  --b artifacts/q8/rep-1 artifacts/q8/rep-2 \
  --vary quantization \
  --accept-difference runtime_version \
  --output artifacts/q4-vs-q8.json
```

Runs pair on the task alone: workload id, version, prompt hash and context
tier. Everything else is checked, not keyed on. The pre-check compares every
recorded identity field, every leaf of `command.config` and every recorded
server-side engine setting across the sides and gives one of four results:

| Pre-check | Meaning | Exit |
|---|---|---|
| `clean` | Only `--vary` and `--accept-difference` settings differ, and each `--vary` setting differs in every pair | 0 |
| `unvaried` | A `--vary` setting is the same on both sides in some pair | 2 |
| `unverifiable` | A difference cannot be ruled out: a field is recorded on only some runs, the configuration hashes differ and some run has no `command.config` to show why, or engine settings were captured for some runs and not others | 2 |
| `confounded` | An undeclared setting differs between or within the sides | 2 |

Invalid input exits 1. Metric verdicts are `inconclusive` unless the
pre-check is `clean`, because a difference could come from the undeclared
setting. With no `--vary`, a `clean` result is an A/A drift check: nothing
recorded differs, so any verdict is run-to-run noise or unrecorded drift.

A name is either a recorded field (`model_id`, `model_revision`,
`tokenizer_revision`, `quantization`, `model_family`, `provider`, `endpoint`,
`reasoning_effort`, `thinking_type`, `runtime_name`, `runtime_version`,
`runtime_backend`, `runtime_git_revision`, `accelerator`, `os_name`,
`os_version`, `architecture`, `cpu_model`, `total_memory_gb`, `decode_mode`,
`speculative_method`, `speculative_depth`, `seed`, `max_output_tokens`,
`temperature`, `top_p`, `request_shape`, `quality_metric`) or
`config.<path>` into `command.config`, such as
`config.request_parameters.temperature` or `config.prefill_step_size`, or
`engine.<setting>` for a server-side engine setting (below). A config path
that records a named setting belongs to it, so declaring either declares
both. A key one side's payload lacks shows as `(absent)` and counts
as a difference. The per-request `provider_extensions.request_id` is ignored.
Runs collected before `command.config` was recorded can only be checked by
their named fields; accept `execution_config_hash` to rely on those alone.

Each metric gets an exact two-sided sign test over pairs, at `--alpha`
(default 0.05) split evenly across the metrics that have data, plus the
logprob test when both sides recorded logprobs (see "Per-token logprobs"
below), two tests with `--speculative` (see "Speculative decoding"
below) and three with `--kv-cache` (see "KV cache" below). A pair counts
once however many runs it has, and each side contributes the same number of
runs to it (extra runs are dropped in a fixed order and counted in the
report). The output states the fewest pairs that can reach significance;
with three metrics at 0.05 that is 7. Pass rate reports the mean difference
B minus A, with a paired Newcombe interval when every pair has one run per
side. Latency and time to first token report the median B/A ratio, below 1
when B is faster, with a distribution-free interval.

Limits:

- A collector failure the record describes counts as a pass-rate fail.
  Latency and time to first token use only runs without an error, so a side
  that fails its slow requests looks faster than it is. Read them together
  with pass rate.
- Local prefill and hosted time to first content are different quantities.
  When the sides mix them, time to first token is not measured.
- Only recorded settings are checked. A server-side setting that neither
  the engine probe nor `--engine-config` records is invisible here.

##### Server-side engine settings

`command.config` holds what the client sent. How the server was launched
(KV block size, prefix caching, chunked prefill, KV cache dtype, memory
fraction, parallelism) never appears in a request, yet it moves latency as
much as any request setting. `workloads run-api` can record it in each row's
`final_record.json`, under `engine`:

```bash
uv run llmtracefx-optimizer workloads run-api \
  --matrix output/matrix/manifest.json \
  --output-dir output/a \
  --provider local-vllm \
  --endpoint http://127.0.0.1:8000/v1/chat/completions \
  --model-id my-model \
  --api-key-env VLLM_API_KEY \
  --engine-probe vllm \
  --engine-config engine.json
```

- `--engine-probe vllm` reads the `vllm:cache_config_info` metric from
  `/metrics` beside the endpoint (block size, cache dtype, prefix caching,
  GPU memory utilization, CPU offload, swap space, sliding window and the
  other `CacheConfig` choices) and the version from `/version`. vLLM drops
  the metric when launched with `--disable-log-stats`. It does not publish
  tensor parallelism or chunked prefill there; declare those.
- `--engine-probe sglang` reads `/server_info`, or `/get_server_info` on
  older releases, and keeps an allowlist of its server arguments:
  scheduling and memory, parallelism, dtype and quantization, attention and
  sampling backends, CUDA graphs, speculative decoding, LoRA and version.
  Model and draft paths keep only their last component.
- `--engine-config FILE` declares settings yourself, for any engine or for
  a setting the probe does not read. It is a JSON object; nested objects
  become dotted keys, so `{"scheduler": {"policy": "fcfs"}}` records
  `scheduler.policy`. Values are strings, numbers, booleans, null or lists
  of them. Keys that name a credential, and values holding the API key or a
  bearer token, are refused. With a probe, a declared value that disagrees
  with the probed one fails that row's capture.

Only an allowlist is kept, so launch commands, paths and keys an engine
reports never reach a record. Values the engine works out at startup, such
as how many KV blocks fit, go under `engine.observed` and are never
compared. The probe sends GET requests with the run's credential to the
endpoint's origin just before each row's request, so every record carries
the settings its request was served under. If the first of those fails,
the run exits 1 before sending any request. A later failure is written to
that row's `engine.error` and the row still runs. Rows that resume or are
unsupported send nothing, so they are never probed.

Engine settings are not part of the configuration hash. A resumed row keeps
the capture it was collected with, so adding `--engine-probe` to a finished
run records nothing until you rerun it with `--no-resume`. Behind a load
balancer the probe can reach a different replica than the request did;
probe one replica directly, or declare the settings when replicas could
differ.

`compare-ab` reads each setting as `engine.<setting>`:

- An undeclared setting that differs confounds the result. Name it with
  `--vary engine.block_size`, or `--vary engine` for every engine setting;
  a prefix such as `engine.scheduler` names every setting under it.
- A setting recorded by some captured runs and missing from others makes
  the result `unverifiable`, for example when the sides probed different
  engines. Accept the settings that do not matter.
- Once any run has a capture, a pair with a run that was not probed, or
  whose capture failed, makes the result `unverifiable`: that run could
  have been served differently. `--accept-difference engine_capture`
  relies on the runs that were captured.
- When no run has a capture, the result is unchanged and the report notes
  that server settings were not checked.

Engine settings stand apart from the named fields: declaring `quantization`
does not declare `engine.quantization`, and each is checked on its own.

##### Per-token logprobs

`workloads run-api --top-logprobs K` asks the server for each generated
token's log probability and its top K alternatives (1 to 20) and records
them in each row's `api_evidence.json`, under `logprobs`. They are the
input for comparing two sides token by token, such as a quantized model
against its full-precision reference; `compare-ab` compares them (below).

- The flag is part of the request and its hash, so rows collected without
  it are sent again rather than resumed.
- A missing or malformed block never fails a row. It is recorded as
  `logprobs.error` with no positions.
- Positions that stream with reasoning deltas are counted as
  `reasoning_positions_skipped` and never recorded, because their tokens
  spell the reasoning text. Positions on a chunk with no text, which SGLang
  sends when a parser holds text back, go with the next chunk that has text,
  or with the last one at the end of the stream.
- The section ends with an error, rather than record positions out of line
  with the answer, when a chunk mixes reasoning and answer text, or when an
  answer chunk without positions follows a reasoning chunk with some. SGLang
  puts all of a decode step's positions on its first chunk, so the answer's
  first tokens can arrive with the end of the reasoning.
- Values are clamped to [-9999, 0], the floor vLLM uses for `-inf`. At most
  8192 positions or 16 MiB of token text are kept; `positions_seen` counts
  the rest.
- If the tokens spell the API key, or a cut or capped section ends partway
  into it, every position is withheld.
- vLLM reports logprobs before temperature and penalties are applied unless
  launched with `--logprobs-mode processed_logprobs`. Launch both sides the
  same way.

When both sides recorded logprobs, `compare-ab` compares them. Two answers
condition on the same text up to and including their first differing token,
so those positions are compared and nothing after them is. For each pair of
runs (A's first against B's first, and so on) it reports:

- top-1 agreement: how often both sides rank the same token first;
- a lower bound on the KL divergence per token from A to B, over the tokens
  both sides reported plus one bucket for everything else. Merging tokens
  can only lower KL, so the divergence of the reported distributions is at
  least this. `shared_mass` is how much of A's probability the shared
  tokens cover;
- first divergence at 16, 64 and 256 tokens: whether the answers were still
  the same that far in (`survived`), had split (`diverged`), or stopped
  being observed first (`censored`, such as at a length cap).

Two runs of one system differ too, so these numbers alone cannot say B is
different. The noise-floor test asks, unit by unit, whether B's second run
sits further from A's first run than A's second run does, over the
positions both comparisons share and can both score. Taking the second run on each side keeps
both in the same place in their side's sequence. It needs two runs of each
unit per side, such as two results directories per side as in the example
above. An exact two-sided sign test over the units gives:

| Verdict | Meaning |
|---|---|
| `departs` | B is further from A's first run than A's repeat is, in significantly more units |
| `b_closer` | A's repeat is further, in significantly more units. The runs are not interchangeable, so check how each side was collected |
| `no_departure_detected` | Neither direction is significant. This does not show the distributions match |
| `no_noise_floor` | No unit has two usable runs on each side; the figures are descriptive only |
| `unsupported` | No unit has a usable run on both sides |
| `inconclusive` | The pre-check is not `clean` |

The test joins the `--alpha` split when both sides asked for logprobs on
some paired run, whatever came back, so the split is fixed before anything
is compared. Its verdict never changes the exit code. With no logprobs on
either side, the report's `logprobs` is `null`.

A run is not compared when its section records an error, when it produced
hidden reasoning (its answer conditions on text that was never recorded),
when its tokens do not spell its `response.txt` from the start, or when its
artifact set changed after it loaded. The report counts each case per side.
Positions after the text runs out, such as an end token, are not compared.
A run ends naturally only when its text was used up, the server said
`stop` and no position went unrecorded; otherwise the rest of the answer is
treated as unobserved.

Limits:

- Tokens are matched by their text. The pre-check is what shows both sides
  serve the same model, and so the same tokenizer. Tokens that render to
  the same text cannot be told apart.
- Sides that asked for different K are compared at the smaller one.
- The bound is on the reported numbers. Engines that report logprobs before
  or after temperature, or round them, differ for that reason alone. The
  pre-check catches it when the setting that causes it is recorded.
- `departs` means the token probabilities differ, not that B answers worse.
  Read it with pass rate.
- Sampled decoding makes answers split sooner, so fewer positions are
  compared. Compare at temperature 0 to see further.

##### Speculative decoding

`compare-ab --speculative` asks whether a change in draft acceptance bought
a faster decode. The two can part ways: a deeper draft accepts more tokens
per step but costs more to verify, and a larger draft model accepts more but
drafts slower. Both are tested on the same runs:

- time per output token (`tpot`): the decode time over N - 1 output tokens,
  as a median B/A ratio with the same sign test as the other metrics. Below
  1 means B decodes faster per token;
- the draft acceptance rate: accepted over drafted tokens, pooled per unit
  and side, as the median B minus A difference with a sign test.

The decode time is:

- for `workloads run-api`, the client-observed span from the first
  generated event to the last (`statistics.generation_window_ms`). It is
  used only when the collector also wrote
  `provider_completion_tokens_per_second`, which it does only when the
  window spans every counted token, reasoning included, and never when the
  stream tripped a timing rule. A stream that sends several tokens in its
  first event makes the value coarse; both sides of a pair share that, so
  the ratio still compares them;
- for `collect-mlx`, `timing.decode`, from the first token to the end.

Sides that mix the two get no `tpot` verdict. Draft counts come from the
server's own report (`server_reported.normalized.draft_tokens` and
`accepted_draft_tokens`, from vLLM or SGLang; see "Server-side view of the
same request") or, for local runs, `speculative.proposed_tokens` and
`accepted_tokens`. mlx-lm records how many draft tokens it accepted but not
how many it drafted, so its acceptance rate cannot be computed and the
report says so.

Both tests use one set of runs. When some unit has runs with a decode time
and usable counters on both sides, only such runs are used (`joint`), so an
acceptance change is never set against a speed change measured on other
runs. Otherwise the test whose evidence some unit has on both sides runs
alone (`tpot_only` or `acceptance_only`), and with neither nothing is tested
(`none`). Each side contributes the same number of runs per unit, as for
the other metrics.

The flag (`speculative.flag`) combines the two. X is the side whose
acceptance rate is significantly higher (`speculative.flag_side`):

| Flag | Meaning |
|---|---|
| `speedup` | X accepts more and decodes faster per token |
| `acceptance_with_slowdown` | X accepts more but decodes slower per token |
| `acceptance_without_speedup` | X accepts more, `tpot` shows no difference, and its interval rules out a per-token speedup for X of `--min-speedup` (default 0.05) or more |
| `speedup_not_established` | X accepts more, and a speedup of that size is neither shown nor ruled out. More units would settle it |
| `no_acceptance_difference` | Neither side accepts significantly more |
| `acceptance_unknown` | Acceptance cannot be compared, for example because only one side recorded counters. The `tpot` verdict still says which side decodes faster |
| `inconclusive` | The pre-check is not `clean` |

`--speculative` adds both tests to the `--alpha` split whether or not the
runs carry the evidence, so the split is fixed before anything is compared.
With three metrics at 0.05, each of the five tests gets 0.01 and a verdict
needs at least 8 pairs. The flag never changes the exit code. Without
`--speculative` the report's `speculative` is `null`, and its `notes` say
when the paired runs show speculative decoding.

For each side the report also describes every paired run, tested or not:
how many show speculation on, off or unknown, why decode times or counters
could not be used, the pooled acceptance rate, the accepted share (accepted
draft tokens over all output tokens, so how much of the answer the draft
wrote) and the median time per output token.

Limits:

- Time per output token leaves out time to first token, so a change that
  slows prefill and speeds decode shows only the second half here. Read it
  with total latency and time to first token.
- A hosted window is client-observed, so it includes network delivery
  between events.
- Acceptance rate and accepted share answer different questions. A deeper
  draft can raise the share while lowering the rate.

##### KV cache

`compare-ab --kv-cache` asks whether a change moved the first run of a
prompt, the runs after it, or both. A prefix cache makes the second request
for a prompt cheaper than the first, so a unit that ran several times per
side mixes two populations. Pooling them hides a change that leaves the
first run alone and speeds every later one, such as a larger cache or a
host memory tier.

Each unit's runs on a side are ordered by their recorded start time. The
earliest is the first sight; the rest are repeats. Three tests follow:

- `first_ttft`: time to first token on the first sight, as a median B/A
  ratio with the same sign test as the other metrics;
- `repeat_ttft`: the same on the repeats. Repeats are matched by position
  before any run is filtered. With three runs of a unit on A and two on B,
  only the second run on each side is compared and A's third counts as
  dropped to balance. A later run never stands in for a failed one;
- `repeat_reuse`: the share of the prompt the server reported as cached
  (`cached_prompt_tokens` over `prompt_tokens`), pooled over the matched
  repeats of each unit and side, as the median B minus A difference.

| `repeat_reuse` verdict | Meaning |
|---|---|
| `a_higher`, `b_higher` | That side's repeats reuse a significantly larger share of the prompt |
| `no_difference_detected` | Neither direction is significant |
| `unsupported` | No unit has a repeat with both counts on both sides; `runs_not_usable` says why, per side |
| `inconclusive` | The pre-check is not `clean` |

The reuse sign test keeps tied units. Two sides often reuse exactly the
same share, and dropping those ties would test a different question: 8
units up and 24 unchanged have a median difference of zero, yet 8 of 8 is
significant on its own.

Only the start time orders runs. The run id and the results directory never
break a tie, since neither says which request reached the server first. A
unit is left out of all three tests, and named in `notes`, when a start or
end time on either side has no time zone or cannot be read, when two of its
runs started at the same instant, or when one started before another ended.
A failed run keeps its place: it may still have shown the server the
prompt, so the run after it is a repeat.

`--kv-cache` adds the three tests to the `--alpha` split whether or not the
runs carry the evidence, so the split is fixed before anything is compared.
With three metrics at 0.05, each of the six tests gets 0.05/6 and a verdict
needs at least 8 pairs; with `--speculative` as well, 9. The verdicts never
change the exit code. Without `--kv-cache` the report's `kv_cache` is
`null`, and its `notes` say when some unit ran more than once and reported
cached tokens.

For each side the report also describes the first-sight and repeat runs:
how many failed, the median time to first token, the pooled cached share,
and the median over units of repeat over first-sight time to first token.
SGLang with HiCache reports where cached tokens came from
(`cached_tokens_details`); the report sums them over the repeats by tier
(`device`, `host`, `storage`) and names the storage backend.

First sight is not the same as a cold cache. Nothing recorded shows the
cache was empty, so the strata are named for the order the runs came in.
To make the first sight cold:

1. Reset the cache before each side: restart the server, or call
   `POST /flush_cache` on SGLang or `POST /reset_prefix_cache` on vLLM
   (started with `VLLM_SERVER_DEV_MODE=1`).
2. Run each side as one block, A then B, one request at a time. The report
   notes every endpoint where A's runs and B's runs overlap in time, since
   one side may have warmed the cache for the other.

Limits:

- Units that share a cache are not independent. A common system prompt
  cached by one unit speeds the next. Read p-values as conditional on the
  workload and the order it ran in.
- Hosted APIs report cached tokens on their own terms. A provider that
  caches only long prefixes reports zero for short prompts on both sides.
- A unit that ran once per side has a first sight and no repeats, so
  `repeat_ttft` and `repeat_reuse` need two or more runs of each unit per
  side.

### Optimize an approved path

`optimize` composes matrix execution, tuning, and optional HTML rendering. Its
`--dry-run` path lists selected rows, blockers, and expected artifacts without
loading a model or tuning:

```bash
uv run llmtracefx-optimizer optimize \
  --matrix output/quickstart/matrix/manifest.json \
  --model-path /existing/local/mlx/model \
  --results output/results \
  --policy examples/optimizer/tune-policy-fastest-under-20gb-m5-pro.json \
  --dry-run
```

## Prerequisites by path

| Path | Requirements | Install or check |
| --- | --- | --- |
| Offline planning and report inspection | Python 3.11+ and `uv` | `uv sync --locked` |
| Local MLX collection | macOS on arm64, MLX, MLX-LM, and an existing local model directory | `uv sync --locked --extra mlx` |
| Metal and `xctrace` | macOS, full Xcode command-line tools, and a locally available Instruments template | `uv run llmtracefx-optimizer instruments capability` |
| NVIDIA GPU energy | Linux or Windows with an NVIDIA driver, and the optional `nvml` extra | `uv sync --locked --extra nvml`, then `uv run llmtracefx-optimizer gpu-energy capability` |
| AMD GPU energy | Linux bare metal with ROCm and its `amdsmi` Python package | `uv pip install /opt/rocm/share/amd_smi`, then `uv run llmtracefx-optimizer gpu-energy capability --source amdsmi` |
| Hosted API collection | An HTTPS OpenAI-compatible endpoint and a provider key stored in an environment variable | Use `collect-api --dry-run` before making a request |
| Modal planning | No Modal account or SDK is required | `uv run llmtracefx-deploy plan --help` |
| Modal execution | An approved plan, current price inputs, Modal account and auth, optional `modal` extra, proxy auth token, pinned model revision, and pinned serving image | `uv sync --locked --extra modal` (the constraint is still `>=1.0.5`, but the lock now resolves `modal==1.6.4`) |
| Modal L4 crossover execution | Currently refused: the sealed design is infeasible on an L4. Would otherwise need a signed authorization, cleared credential-exposure attestation, fresh rate receipt, run-bound signed headroom, and the exactly pinned SDK | `uv sync --locked --extra modal-l4-execute` (installs `modal==1.6.4`) |

Hosted API requests, Modal staging, deployment, health checks, and inference can
incur provider charges. None runs from the quickstart or from
`llmtracefx-deploy recipe`, `budget`, or `plan`.

## Measure

### Local MLX

```bash
uv run llmtracefx-optimizer collect-mlx \
  --run-id local-baseline \
  --model-path /existing/local/mlx/model \
  --model-id organization/model \
  --model-revision <pinned-revision> \
  --prompt-file examples/optimizer/mlx-smoke-prompt.txt \
  --output-dir output/local-baseline \
  --max-tokens 64 \
  --seed 0
```

The model path must already exist. Generic external draft-model speculation is
available through `--draft-model-path`; it is labelled `draft-model`, not
native MTP.

### OpenAI-compatible API

Start with `--dry-run`. For a real request, load the key without putting it in
the command line or shell history, then remove `--dry-run`. This Bash example
uses a silent prompt:

```bash
read -rsp "Provider API key: " PROVIDER_API_KEY
printf "\n"
export PROVIDER_API_KEY

uv run llmtracefx-optimizer collect-api \
  --run-id hosted-baseline \
  --provider provider-name \
  --endpoint https://provider.example/v1/chat/completions \
  --model-id provider-model-id \
  --prompt-file examples/optimizer/api-smoke-prompt.txt \
  --output-dir output/hosted-baseline \
  --api-key-env PROVIDER_API_KEY \
  --max-output-tokens 64

unset PROVIDER_API_KEY
```

The key value is accepted only through the named environment variable. A
credential manager or shell integration is preferable for repeated use. Check
the provider's current prices and data-handling terms before sending a request.

The article
[What your TTFT benchmark is really measuring](https://siddhantkhare.com/writing/ttft-http-client)
is a practical methods example. It explains why client buffering, empty SSE
events, hidden reasoning, and truncated streams change what a time-to-first-
token number means.

#### Server-side view of the same request

When you run the server yourself, add `--server-metrics-url` to see what the
engine recorded for the request:

```bash
uv run llmtracefx-optimizer collect-api \
  --run-id local-vllm \
  --provider vllm \
  --endpoint http://127.0.0.1:8000/v1/chat/completions \
  --model-id my-model \
  --prompt-file examples/optimizer/api-smoke-prompt.txt \
  --output-dir output/local-vllm \
  --api-key-env VLLM_API_KEY \
  --server-metrics-url http://127.0.0.1:8000/metrics
```

`server_metrics_evidence.json` is written next to the record. Its highlights
appear only when the server's request counter rose by exactly one and nothing
was queued or running when the window opened. llama.cpp exposes no request
counter, so its windows are `unverifiable` unless you pass
`--server-metrics-assume-isolated`. That records the result as
`operator_asserted`, not as a measurement. For other workflows, use
`server-metrics snapshot` before and after, then `server-metrics diff
--expected-requests N`. It exits 2 when the window cannot be attributed.

The evidence also has a `speculative` block built from the server's
speculative decoding counters (vLLM `vllm:spec_decode_*`, SGLang
`sglang:spec_verify_calls_total`, llama.cpp `llamacpp:spec_decode_*`,
TensorRT-LLM `trtllm_spec_decode_num_{draft,accepted}_tokens_total`). Its
`status` is `measured`, `no_drafts` (the counters exist but did not move),
`not_exported`, `withheld` (the window is not attributable) or `unsupported`
(the runtime profile names no such counters). Only `measured` carries values:

| Field | Provenance | How |
| --- | --- | --- |
| `counters.verify_steps`, `.draft_tokens`, `.accepted_tokens`, `.emitted_tokens` | `measured_native` | counter delta over the window |
| `acceptance_rate` | `derived` | accepted draft tokens / proposed draft tokens |
| `acceptance_length` | `derived` | 1 + accepted / verification steps, or emitted tokens / verification steps when the server counts no accepted tokens |
| `per_position_acceptance_rate` | `derived` | accepted at each draft position / verification steps (vLLM, llama.cpp) |

Each derived value states its `source` and `basis`, and anything the server's
counters cannot give is listed under `not_derived`. SGLang counts verification
calls but not accepted drafts, so only its acceptance length is derived, and
its `sglang:spec_accept_*` series are last-value gauges that are never
differenced (they are listed under `ignored_gauges`). TensorRT-LLM counts
proposed and accepted drafts but not verification steps, so only its
acceptance rate is derived. It logs them from iteration stats, so they need
`enable_iter_perf_stats: true`. Sources:
[vLLM counters](https://github.com/vllm-project/vllm/blob/1ae1b64807ff6be2a0d3f942dbad0a59a663a02a/vllm/v1/spec_decode/metrics.py#L195-L292),
[SGLang gauges and counters](https://github.com/sgl-project/sglang/blob/b6d4389a77970e31817536c3e182256fae6a6f73/python/sglang/srt/observability/metrics_collector.py#L548-L583),
[llama.cpp counters](https://github.com/ggml-org/llama.cpp/blob/f8caa5ea30b5775512906ae3b7ee53b21a7a6e1d/tools/server/server-task.cpp#L1568-L1660),
[TensorRT-LLM counters](https://github.com/NVIDIA/TensorRT-LLM/blob/e6ecd280fd1f77cad6496f81a7194afe29f8d5e8/tensorrt_llm/metrics/collector.py#L550-L567).

`doctor speculative` reads `server_metrics_evidence.json` next to each
speculative record. When every speculative run has `measured` acceptance, the
server's view can overrule the latency comparison: a run whose server ran no
verification step makes the result `inconclusive`, zero accepted drafts is a
`regression`, and a speed-up larger than the acceptance length is
`inconclusive`. Otherwise the latency verdict stands. The report's `basis` is
`server_acceptance` or `client_latency`, and `acceptance` holds the pooled
counters.

Cache counters are split where the engine splits them. `cached_prompt_tokens_by_tier`
carries a `breakdown` by vLLM `source`, SGLang `cache_source`, or TensorRT-LLM
`cache_tier`. vLLM also reports prompt tokens by `source`, external prefix
cache hits, and KV offload load and store bytes and time. Offload falls back
to the deprecated `kv_offload_total_*` counters, split by `transfer_type`,
when the new ones are absent. SGLang HiCache
host and storage counters are repeated on every tensor and pipeline parallel
rank, so they are read from the lowest rank (`delta_one_rank`) with
`ranks_agree` recorded, and host hits count the `kv` pool only. llama.cpp
`prompt_tokens_total` excludes cached tokens, so `prompt_tokens` adds
`prompt_tokens_cached_total`. Builds without that counter report
`computed_prompt_tokens` instead. KV usage gauges (vLLM `kv_cache_usage_perc`,
SGLang `token_usage` and `kv_*_tokens`, TensorRT-LLM KV utilization) are never
diffed. They appear under `kv_usage` as before and after samples for every
window, attributed or not.

`trtllm-serve` serves Prometheus text on `/prometheus/metrics`, not
`/metrics`, and only when the `--config` YAML sets `return_perf_metrics:
true`. Set `enable_iter_perf_stats: true` too for the running and waiting
gauges. Without the request counter the window is `stats_not_enabled`, and
without the gauges it is `unverifiable` unless you pass
`--server-metrics-assume-isolated`. Both are listed under
`attribution.missing_stats`.

An NVIDIA Dynamo frontend (`python -m dynamo.frontend`) serves its request
counters and KV router metrics on `/metrics` of its HTTP port, and each
worker serves the engine's own metrics on `/metrics` of `DYN_SYSTEM_PORT`.
Pass both:

```bash
uv run llmtracefx-optimizer collect-api ... \
  --server-metrics-url http://127.0.0.1:8000/metrics \
  --server-metrics-worker-url http://127.0.0.1:8081/metrics
```

The frontend window is judged on `dynamo_frontend_requests_total`,
`requests_started_total` and `request_duration_seconds`, with
`active_requests` as the in-flight gauge. A changed
`dynamo_frontend_metrics_start_time_seconds` is a restart. The worker window
is diffed with the engine's own profile (vLLM, SGLang or TensorRT-LLM) and
nested under `worker` with its own attribution; `server-metrics diff` takes
the same pair as `--worker-before` and `--worker-after` and exits 2 unless
both windows are attributed. Frontend highlights are TTFT, request duration,
inter-token latency, prompt, output and cached tokens per request, failed
requests by `error_type`, and migrations. With `--router-mode kv` they also
include the router's predicted hit rate, its routing overhead in ms, and the
KV reuse funnel in tokens by `phase`: routed prompt tokens (F0), best
eligible and selected cached prefix (F2, F3) and worker reused tokens (F4).
The three funnel ratios to F0 are `derived` from the `aggregated` and
`prefill` phases, because a disaggregated decode hop routes the prompt again
but reports no reuse. Dynamo counts a missing reuse report as zero, so the F4
ratio is a lower bound and is not reported as the engine's prefix cache hit
rate; that comes from the worker window. A frontend started with
`--metrics-prefix` or `DYN_METRICS_PREFIX` is detected and reported as
`stats_not_enabled`. The worker URL is only taken by `collect-api` and
`server-metrics diff`; sweeps and replay scrape the frontend alone. See
[`docs/ecosystem-gap-analysis.md`](docs/ecosystem-gap-analysis.md#server-metrics)
for the pinned upstream sources.

#### Server numbers in the response

vLLM (`--enable-per-request-metrics`), SGLang and TensorRT-LLM can return
their own queue time, TTFT and speculative decoding counts inside each
response. `collect-api`, `sweep-api` and `replay run` record them as
`provider_reported` under `server_reported` and in `server_*` row fields,
next to the client's timing and never in place of it. SGLang needs
`--sglang-return-details` and TensorRT-LLM needs `--trtllm-return-metrics`;
both change the request, so both are part of the config hash. A server that
sends nothing leaves nothing. See
[Per-request server numbers](docs/load-sweeps.md#per-request-server-numbers)
for the field mapping and the pinned upstream sources.

#### Stream conformance

`collect-api` checks each stream for three server or proxy behaviours that
leave a run looking healthy while its timing or tool calls are wrong. A rule
that trips does not fail the run. `api_evidence.json` gets a
`stream_conformance` section with status `inconclusive` and the rule's
message, and `collect-api` prints it. A rule runs only when the stream gives
it something to judge; the section lists the rules that ran (`pass` when none
tripped, `not_checked` when none applied). Messages never quote the answer.

| Rule | Trips when | Effect |
| --- | --- | --- |
| `reasoning-in-content` | the answer opens with a `<think>` block, holds a `</think>` with no opening tag (a chat template that prefills it), or opens with harmony channel markup (`<\|channel\|>`, `<\|start\|>`, or `analysis...assistantfinal` once the special tokens are stripped). The server's reasoning parser is off or wrong, so the first content token is really the first reasoning token. An empty `<think></think>` is ignored | `compare` leaves out the run's time to first content |
| `buffered-stream` | 16 or more content, reasoning or tool call events arrived at 8 or more events per network read on average. An unbuffered server sends each event as its own HTTP chunk and each read returns at most one chunk, so a healthy stream averages close to one. Only a server or proxy that holds the stream back (nginx `proxy_buffering on`, a gateway that batches) packs that many into each read, and the client saw them late | `compare` leaves out the run's time to first content |
| `tool-call-in-content` | tools were offered, no structured `tool_calls` arrived, and the answer holds a tool call marker (Hermes `<tool_call>`, `<\|tool_call\|>`, Mistral `[TOOL_CALLS]`, Llama `<\|python_tag\|>`, DeepSeek `<｜tool▁calls▁begin｜>`). The server's tool parser is off | the run is inconclusive; timing stands |

The cases under
[`tests/optimizer/fixtures/conf