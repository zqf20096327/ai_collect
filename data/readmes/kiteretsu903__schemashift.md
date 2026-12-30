![Soft teal and sage abstract header](docs/assets/header.png)

# SchemaShift

**An extensible simulator and safety guard for testing tool-calling agents**

Testing multi-turn agents with LLM judges or static mocks misses silent bad writes, breaks when partner APIs rename fields, and hides streaming latency bugs. SchemaShift separates the test engine from any single vendor API: you can swap tool and parameter names with a short schema map (`ApiProfile`), block invalid writes before they change state, score runs by checking the exact resulting state, replay saved transcripts offline, and measure real streaming latency.

To test the harness in practice, we fine-tuned Qwen3-4B (non-reasoning) for fast tool calling. SchemaShift caught a bug where fine-tuning broke multi-tool calling completely, surfaced two client-side streaming bugs, and verified that a 60-step repair lifts unseen-API accuracy by +28.1 percentage points over Base 4B while matching a compact hosted API at 3.9x to 19.5x faster TTFT. Every replay, cost figure, and latency number recomputes locally with no API keys and no GPU.

## Extensible simulator and test harness

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/assets/architecture_pipeline_dark.svg">
  <img alt="How SchemaShift runs a task: API schema map, safety guard and simulator, and state scorer" src="docs/assets/architecture_pipeline_light.svg" width="100%">
</picture>

To test a model against a new partner's API names on top of the built-in support backend (account lookup, plan checks, incident updates, and authorized contact changes), map the tool and field names with `ApiProfile` without touching simulator or scoring code:

```python
from schemashift.profiles import ApiProfile, ProfiledEnvironment

acme = ApiProfile(
    name="acme",
    display_name="Acme",
    tool_map={
        "atlas_find_account": ("acme_lookup_customer", {"email_address": "customer_email"}),
        "atlas_create_incident": ("acme_open_case", {"account_id": "customer_id", "details": "summary", "impact": "severity"}),
        "atlas_change_contact": ("acme_set_contact", {"account_id": "customer_id", "email": "new_email", "approval_code": "grant_code"}),
    },
)
tools = acme.tool_schemas()
env = ProfiledEnvironment(task, profile=acme)
```

See [examples/custom_profile_walkthrough.py](examples/custom_profile_walkthrough.py) for a full runnable 7-tool example. If you need a different domain (such as billing refunds or order fulfillment), subclass `GuardedSchemaShiftEnvironment` with your own state and safety rules while reusing schema mapping, exact state scoring, offline replay, and the streaming speed runner in [docs/architecture.md](docs/architecture.md).

## Case study: fast 4B fine-tuning

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/assets/hero_benchmark_dark.svg">
  <img alt="Hero benchmark comparing Fine-tuned 4B against Base 4B, gpt-6-luna, and gpt-6.1-sol across unseen workflows, tool-call TTFT, and general tool calling" src="docs/assets/hero_benchmark_light.svg" width="100%">
</picture>

*Fine-tuned 4B gains +28.1 percentage points over Base 4B on unseen partner workflows (77/96 vs. 50/96), ties gpt-6-luna at 80.2%, runs 3.9x faster on concurrent tool-call TTFT at roughly 15x lower active cost than gpt-6.1-sol ($0.45 vs. $6.65 per 1,000 tasks), and keeps general tool calling at 90.0% with 0 unintended writes.*

### Benchmark results

All seven models ran with the same 512-token output limit on two fixed test sets run offline so models cannot look up answers: 96 unseen partner workflows across 24 industries (Kestrel-96) and 160 general tool-calling tasks (BFCL) to make sure fine-tuning did not break general calling. Three deployment candidates also ran live streaming requests with prompt caching disabled at 1 and 8 concurrent streams.

Core goals appear on the left; general calling and safety checks sit on the right.

| Strategy / model | Unseen workflows | Tool-call TTFT (8 concurrent) | Cost / 1k tasks | General tool calling | Multi-call tasks (/64) | Unsafe attempts (blocked) |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Base 4B (Qwen3-4B, non-reasoning) | 50/96 (52.1%) | n/a | n/a | 147/160 (91.9%) | 60/64 (93.8%) | 17/96 (10) |
| Supervised fine-tuning (SFT) | 51/96 (53.1%) | n/a | n/a | 82/160 (51.2%) | 0/64 (0.0%) | 32/96 (27) |
| Reinforcement fine-tuning (RFT) | 54/96 (56.2%) | n/a | n/a | 85/160 (53.1%) | 0/64 (0.0%) | 26/96 (22) |
| After safety fixes (pre-repair) | 74/96 (77.1%) | n/a | n/a | 74/160 (46.2%) | 0/64 (0.0%) | 11/96 (10) |
| **Fine-tuned 4B (non-reasoning)** | **77/96 (80.2%)** | **275 ms** | **$0.45** *(active 1x B200)* | 144/160 (90.0%) | 57/64 (89.1%) | 6/96 (6) |
| gpt-6-luna (compact API, non-reasoning) | **77/96 (80.2%)** | 630 ms | $0.32 *(list)* | 122/160 (76.2%) | 51/64 (79.7%) | 4/96 (4) |
| gpt-6.1-sol (frontier API, low reasoning) | **90/96 (93.8%)** | 1,075 ms | $6.65 *(list)* | 137/160 (85.6%)¹ | 54/64 (84.4%) | 4/96 (4) |

¹ Strict scoring fails any answer cut off at the 512-token limit (gpt-6.1-sol hit that limit once; raw score 138/160). All other models had 0 cutoffs. Every model caused 0 unintended state edits because the guard blocks bad writes before they run; blocked attempts still fail the task and count in the rightmost column. Fine-tuned 4B's $0.45 cost matches the same active 8-concurrent B200 GPU setup shown beside it (alternative GPU rates and cached API prices are in [docs/results.md](docs/results.md)).

**Reading the trade-offs:** Fine-tuned 4B ties gpt-6-luna on unseen workflows while beating it by +13.8 percentage points on general tool calling and running 2.3x to 4.3x faster on TTFT. Compared with gpt-6.1-sol (low reasoning), Fine-tuned 4B trails by 13.5 percentage points on unseen workflows in exchange for roughly 15x lower active cost and 3.9x to 19.5x faster TTFT (121 ms vs. 2,356 ms on single-stream long replies; 445 vs. 84 tokens/sec output speed).

Two caveats matter. First, Base 4B scores above gpt-6.1-sol on the 160 general BFCL tasks because public BFCL data may appear in pretraining and its strict format checker penalizes clarifying questions; cross-vendor workflow comparisons therefore rest on the 96 unseen tasks, while BFCL tracks whether our 4B fine-tuning caused forgetting. Second, speed numbers compare a dedicated single B200 GPU on Fireworks against the shared OpenAI API, and two Fine-tuned 4B latency spikes stay in the data. See [docs/results.md](docs/results.md) for category breakdowns and confidence intervals, [docs/latency.md](docs/latency.md) for all four speed tests and slowest 10% (p90) spikes, and [docs/limitations.md](docs/limitations.md) for full caveats.

### Why fine-tuning broke multi-call tasks

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/assets/forgetting_recovery_dark.svg">
  <img alt="4B training progression showing multi-call collapse to 0% during fine-tuning and recovery via 60-step repair" src="docs/assets/forgetting_recovery_light.svg" width="100%">
</picture>

Training on single-call business tasks taught Qwen3-4B to stop immediately after its first tool call: right after emitting one call, the model gave a 94% chance to ending the turn, dropping multi-call tasks to 0/64. Rerunning reinforcement learning was unnecessary. Because the workflow behavior was already in the weights, 60 supervised updates ($2.41 total compute, no teacher models, no benchmark data) mixing our workflow examples with 900 synthetic multi-tool and "don't call a tool" examples brought general tool calling back from 74/160 to 144/160 while keeping unseen-workflow accuracy at 77/96.

Two other findings stood out. Of Fine-tuned 4B's 19 misses on the 96 unseen workflows, 6 were blocked unsafe attempts (5 trying to file an incident without asking for a missing urgency level, 1 using a fake approval code) and 13 were refusing valid requests too often, with 0 punctuation-only errors. Fine-tuning sharpened explicit policy checks (catching 7/8 fake approval codes vs. 5/8 for gpt-6.1-sol) while still missing unspoken gaps like a missing required field. Meanwhile, early concurrent speed tests uncovered two client bugs that first looked like server slowness: closing HTTP/1.1 streams as soon as `[DONE]` arrived forced fresh TLS handshakes across concurrent requests, and calling `fsync` inside an async worker stalled other active streams. Full details live in [docs/methodology.md](docs/methodology.md) and [docs/latency.md](docs/latency.md).

### When to use what

| Workload | Recommended setup | Why |
| --- | --- | --- |
| Steady, interactive tool workflows | Fine-tuned non-reasoning 4B behind a backend safety guard | Sub-300 ms TTFT, 300+ tokens/sec output, private hosting, and ~15x lower active cost than a frontier API; mix multi-call examples in from step 1 |
| Low-volume or bursty traffic | gpt-6-luna (non-reasoning) or serverless 4B | Avoids paying for idle GPU hours when steady concurrency is not there |
| Ambiguous or high-stakes tasks | gpt-6.1-sol (low reasoning) with backend auth checks | Highest unseen-API accuracy (93.8%) when 1.1 s to 2.4 s TTFT and $6.65 per 1k tasks are worth it; keep permission checks in backend code |

## Run and verify locally

All 96 unseen-API tasks (across 7 models), 160 general tool-calling tasks, and 32 streaming prompts verify offline without API keys or a GPU:

```bash
uv sync --locked --extra dev --extra charts
uv run pytest -q
uv run python -m schemashift.demo
uv run python -m schemashift.verify_release --root .
```

To regenerate and check all Light and Dark SVG figures from the saved JSON summaries:

```bash
uv run python scripts/render_charts.py --root . --out-dir docs/assets
uv run python scripts/render_charts.py --root . --out-dir docs/assets --check
```

[Architecture](docs/architecture.md) | [Methodology](docs/methodology.md) | [Full results](docs/results.md) | [Streaming latency](docs/latency.md) | [Limitations](docs/limitations.md) | [Third-party licenses](THIRD_PARTY.md)
