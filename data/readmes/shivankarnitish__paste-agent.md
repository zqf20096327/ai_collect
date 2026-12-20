# PASTE — Pattern-Aware Speculative Tool Execution

An open-source implementation of **[Act While Thinking: Accelerating LLM Agents
via Pattern-Aware Speculative Tool Execution](https://arxiv.org/abs/2603.18897)**
(arXiv:2603.18897). The paper's authors have not released code; to our
knowledge this is the only implementation of the paper's specific design —
PrefixSpan pattern mining, symbolic value-mapping inference, probabilistic
validation, utility-ranked scheduling, and promotion. See Related Work below
for concept-sibling projects that implement speculative tool execution with
different designs.

LLM agents are slow because they serialize: the model thinks, calls a tool,
waits, thinks again. PASTE borrows speculative execution from CPU design —
it mines recurring tool-call patterns from an agent's past runs, predicts the
next tool invocation *while the LLM is still generating*, runs it in the
background, and serves the result instantly if the prediction was right.
Wrong guesses are discarded in isolation and never reach the model.

## Results (mock benchmark, deterministic)

20 tasks across two demo agents, paired baseline-vs-PASTE runs, simulated
tool latencies, identical LLM behavior in both arms:

| Domain   | E2E latency      | Tool wait         | Hit rate | Answer divergence |
| -------- | ---------------- | ----------------- | -------- | ----------------- |
| Research | **18.9% faster** | **47.8% less**    | 70%      | 0                 |
| Coding   | **24.4% faster** | **82.9% less**    | 75%      | 0                 |

(The paper reports 48.5% average E2E reduction on production-scale workloads
with much longer tool latencies; the mock setup here is intentionally
conservative.)

## Results (live, Claude Haiku 4.5 as the agent brain)

Same tasks and simulated tool latencies (search 1.5s, fetch 2.5s, tests 4s),
but a real LLM deciding every tool call, with patterns mined from that same
LLM's recorded traces:

| Domain   | E2E latency     | Tool wait      | Hit rate |
| -------- | --------------- | -------------- | -------- |
| Coding   | **10.0% faster**| **33.8% less** | 67%      |
| Research | 1.7% faster     | 10.2% less     | 64%      |

Two honest lessons from the live runs:

1. **Patterns must be mined from the same agent's traces.** Mock-mined
   patterns applied to live Haiku scored hits but saved no wall-clock time —
   a turn waits for its slowest *unspeculated* call, and live behavior
   (multiple searches, extra fetches) differed from the mock distribution.
   Re-mining from 20 live traces lifted the hit rate and produced real
   savings. This matches the paper's methodology.
2. **Data-flow steps speculate well; generation steps don't.** Haiku's
   `grep -> read_file(matches[0].file)` is pure data flow and mined at
   p=1.0 — big wins. Research queries are freshly *generated* text each
   turn, not derivable from prior payloads, so only the fetch-top-result
   step is predictable. The paper's "shallow speculation" (environment
   warm-up for partially-specified predictions) targets exactly this gap
   and is future work here.

"Answer divergence" between arms in live mode reflects LLM sampling (two
independent runs word answers differently), not speculation errors —
isolation still guarantees only byte-identical tool results are served.

## How it works

```
recorded traces ──► mining (offline) ──► patterns.json
                      │ Phase I: PrefixSpan over payload-free event
                      │          signatures (control flow)
                      │ Phase II: infer symbolic value mappings
                      │          (data flow, late binding)
                      │ validate: empirical probability p, drop p < τ

agent loop ──► PasteRuntime.execute_tool()
                 │ 1. claim: completed speculation? -> serve instantly
                 │           in-flight match? -> PROMOTE (await, commit)
                 │ 2. else execute authoritatively
                 │ 3. observe event -> Predictor fires matching patterns
                 │ 4. Scheduler ranks by utility U = p·T / (c·d),
                 │    within concurrency budget + eligibility policy
                 │ 5. Executor launches speculative asyncio tasks
                 ▼    (they overlap with the LLM's next generation)
```

A pattern is the paper's four-tuple **(C, T, f, p)**:

- **C** — context: an order-preserving subsequence of event *signatures*
  (tool name + status only; payloads are excluded so patterns generalize
  across differently-worded requests)
- **T** — target: the predicted next tool
- **f** — value mapping: symbolic rules deriving each argument from matched
  events' payloads (e.g. `url ← search.results[0].url`), inferred offline and
  bound late at runtime
- **p** — empirical probability from trace validation; graded, not binary.
  Multiple well-supported mappings per context give top-k predictions
  (fetch top result p=1.0, fetch second result p=0.4)

### Safety model

- **Isolation** — speculative results live only in the executor's job table,
  keyed by canonical arguments. They reach the LLM only when an authoritative
  call matches byte-identically. Mispredictions are discarded unseen.
- **Explicit eligibility** — only tools *declared* `side_effect_free=True` are
  speculated; side-effect freedom is never inferred. Per-tool policy
  overrides and a concurrency budget bound resource waste.
- **Promotion** — an authoritative call matching an in-flight speculation
  awaits it (non-preemptible from then on) instead of re-executing.

## Quickstart

```bash
pip install -e ".[dev]"
pytest                                   # 22 tests, zero API calls

python benchmarks/record.py --domain all # record baseline traces (mock LLM)
python benchmarks/mine.py                # traces -> patterns.json
python benchmarks/run.py --domain all    # paired baseline-vs-PASTE comparison
```

Live mode (real Claude as the agent brain, same simulated tools):

```bash
export ANTHROPIC_API_KEY=...
python benchmarks/run.py --backend claude --model claude-haiku-4-5 --domain research
```

## Using PASTE in your own agent

```python
from paste.runtime import PasteRuntime
from paste.trace import TraceLogger
from paste.mining import mine
from paste.trace import load_traces

patterns = mine(list(load_traces("traces/")))
runtime = PasteRuntime(tools, TraceLogger("task-1", "my-agent"), patterns)

# in your tool-execution path:
result = await runtime.execute_tool(name, args)
```

Declare your tools as `ToolSpec`s (`paste.toolspec`) and mark read-only ones
`side_effect_free=True`. Record traces with `BaselineRuntime` first; mine;
then switch to `PasteRuntime`.

## Repository layout

```
src/paste/
  events.py     tool events + payload-free signatures
  trace.py      trace recording / loading (JSONL-ish JSON per run)
  patterns.py   (C, T, f, p) pattern model + context matching
  mining.py     PrefixSpan + value-mapping inference + validation
  predictor.py  online matcher over a bounded event window
  policy.py     speculation eligibility (explicit, default-deny)
  scheduler.py  greedy utility ranking under a concurrency budget
  executor.py   isolated speculative asyncio tasks, promotion, accounting
  runtime.py    BaselineRuntime / PasteRuntime integration surface
  agents/       demo agents: research + coding, MockLLM + ClaudeLLM
benchmarks/     record -> mine -> paired run scripts + task sets
tests/          mining, predictor/scheduler, executor, end-to-end
```

## Deviations from the paper

The paper evaluates on a 4-node GPU cluster with serverless tool backends and
a joint tool/LLM-session scheduler. This implementation targets a single
process with API-based LLMs; CPU-level preemption and container warm-up
("shallow speculation") are out of scope — speculative tasks are asyncio
tasks, always cancellable, and the scheduler's budget is a concurrency cap.
Pattern mining, value-mapping inference, probabilistic validation, online
matching, utility-ranked scheduling, isolation, and promotion follow the
paper.

## Related work

- [DevPatel3547/speculate](https://github.com/DevPatel3547/speculate) —
  TypeScript speculative tool execution (n-gram + LLM predictor, exact-match
  cache), PASTE-acknowledged but a different design. Notably reports a
  **measured negative result** on 8,754 real coding-agent trajectories:
  ~0.1–0.2% wall-time savings, because real coding agents are
  generation-bound rather than tool-bound. That finding bounds where
  speculation pays off: it needs workloads whose tools are genuinely slow
  (network calls, test suites, deploys) relative to generation.
- [joelvarun/speculative-tools](https://github.com/joelvarun/speculative-tools)
  — early-stage prototype inspired by PASTE (n-gram prediction, no pattern
  mining or value-mapping inference).
- Follow-up papers: [B-PASTE](https://arxiv.org/abs/2604.16469) (beam-aware,
  resource-constrained) and [SpecHop](https://arxiv.org/abs/2605.21965)
  (continuous speculation for retrieval agents).

## License

MIT
