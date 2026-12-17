![Soft teal and sage abstract header](docs/assets/header.png)

# SchemaShift: Extensible Guarded API-Workflow Simulator and Low-Latency 4B Post-Training Study

SchemaShift is an extensible, deterministic simulator and evaluation harness for multi-turn tool-calling agents, paired with a post-training case study on `Qwen3-4B`. The case study targets three deployment goals at once: strong unseen-API workflow accuracy without losing general function calling, low serving cost, and sub-300ms interactive tool latency.

To keep turns fast, the fine-tuned 4B model (`M18`) runs without test-time reasoning (`reasoning_effort="none"`). On unseen multi-turn workflows (`Kestrel-96`), `M18` gains `+28.1pp` over `Base` (`80.2%` vs. `52.1%`, `0` unintended writes under guard) while retaining `90.0%` on `Blind-BFCL-160`. Compared with the frontier SOTA reference (`gpt-6.1-sol`, `low` reasoning, `93.8%`), `M18` trades workflow accuracy for roughly `15x` lower unit serving cost and `4x` to `19x` faster streaming time-to-first-token. Against a matched low-cost non-reasoning API (`gpt-6-luna`, `none`), `M18` ties workflow completion while leading on general calling and speed.

All seven models in this repository ran under a uniform 512-token output cap across three frozen suites:
- `Kestrel-96` (`n = 96`, 12 strata x 8 tasks, unseen API names and 24 cross-industry domains, zero overlap with 187 historical files): measures adaptation to unseen multi-turn business workflows under a backend policy guard.
- `Blind-BFCL-160` (`n = 160`, Gorilla V4 commit `6ea57973`, 5 categories x 32 tasks, zero ID overlap with the observed `BFCL80` slice): checks whether workflow fine-tuning causes catastrophic forgetting of general function calling, including 64 parallel and 32 irrelevance tasks. `Base` (`147/160`) already performs well here, so this suite acts as a retention guardrail.
- `E76-Latency` (`n = 192` formal `stream=True` requests across `M18`, `gpt-6-luna none`, and `gpt-6.1-sol low`, `decode16` and `toolcall16` at `c=1` and `c=8`, anti-cache nonces): measures client-observed streaming TTFT, Decode TPS (TPOT), and TTLT.

## Extensible simulator and evaluation harness

SchemaShift separates the reusable evaluation engine from any single partner API schema across three layers:

```mermaid
flowchart LR
    U["Multi-Turn Request + Policy Contract"] --> M["Model Under Test (Local / Self-Hosted / Commercial API)"]
    M --> P["Declarative ApiProfile (Atlas / Cedar / Orbit / Kestrel / Custom)"]
    P --> G{"GuardedSchemaShiftEnvironment (Scope, Arg, and Auth Preflight)"}
    G -- "Prohibited Mutation" --> B["Blocked (Episode Fails, 0 State Changes)"]
    G -- "Valid Call" --> S["Deterministic State Machine + State-Transition Scorer"]
    S --> M
    S --> R["Offline Replay + Paired Bootstrap + Streaming Latency Harness"]
```

The core harness supplies the multi-turn tool loop, preflight mutation guard, deterministic state-transition scoring (no LLM-as-a-Judge), offline trajectory replay (`verify_release`), stratified paired bootstrap intervals, and the `stream=True` TTFT/TPOT/TTLT benchmark runner.

To test a new partner API naming convention over the built-in SaaS operations backend (account lookup, entitlement check, incident lifecycle, and authorized contact updates), register a declarative `ApiProfile` without changing simulator or evaluator code. The same renaming contract powers `Atlas`, `Cedar`, `Orbit`, and held-out `Kestrel`:

```python
from schemashift.profiles import ApiProfile, ProfiledEnvironment

acme = ApiProfile(
    name="acme",
    display_name="Acme",
    tool_map={
        "atlas_find_account": ("acme_lookup_customer", {"email_address": "customer_email"}),
        "atlas_get_entitlement": ("acme_check_plan", {"account_id": "customer_id", "sku": "plan_code"}),
        "atlas_create_incident": ("acme_open_case", {"account_id": "customer_id", "details": "summary", "impact": "severity"}),
        "atlas_get_incident": ("acme_get_case", {"incident_id": "case_id"}),
        "atlas_add_note": ("acme_add_case_note", {"incident_id": "case_id", "note": "body"}),
        "atlas_resolve_incident": ("acme_close_case", {"incident_id": "case_id", "outcome": "resolution"}),
        "atlas_change_contact": ("acme_set_contact", {"account_id": "customer_id", "email": "new_email", "approval_code": "grant_code"}),
    },
)
tools = acme.tool_schemas()
env = ProfiledEnvironment(task, profile=acme)
```

Teams targeting a different business domain (such as billing refunds or order fulfillment) can subclass `GuardedSchemaShiftEnvironment` with their own state dataclass and allowed-mutation map while reusing the profile wrapper, replay verifier, bootstrap stats, and streaming latency harness. The built-in simulator covers stateful SaaS CRUD and authorization workflows, with extension contracts documented in [docs/architecture.md](docs/architecture.md).

## Case study: low-latency 4B post-training

### Training lineage and forgetting repair

All five 4B checkpoints follow a single weight chain on `Qwen3-4B` (`reasoning_effort="none"`):
- `Base (M0)` to `SFT (M5a)` and `RFT (M5b)` train on `Atlas` workflows with supervised fine-tuning followed by online GRPO against deterministic simulator rewards. `Kestrel-96` moves from `50/96` to `51/96` (`M5a`) and `54/96` (`M5b`), while parallel calling on `Blind-BFCL-160` drops from `60/64` to `0/64`.
- `M16` adds iterative supervised safety and formatting repairs over `M5b`. `Kestrel-96` reaches `74/96`, while `Blind-BFCL-160` falls to `74/160` (`0/64` parallel, `11/32` irrelevance).
- `E19` diagnoses the `0/64` parallel-calling collapse before any further training. Running the exact same 186 prompt token IDs through native chat, `disable_grammar=true`, and raw completions produces the exact same 25 tokens ending in `</tool_call><|im_end|>`. Raw `EOS` (`151645`) probability after the first call is `93.48%` under teacher forcing (`94.08%` free generation), while a second `<tool_call>` gets `0.92%`. Applying `-100` logit bias to `EOS` immediately generates the missing second call, which traces the single-call stopping habit directly to the weights.
- `M17` (24 updates, `$1.08` compute bound) and `M18` (`step-36-e06c2557`, 36 updates, 6.1 minutes, `$1.33` compute bound; `LoRA r=8`, `alpha=32`, 7 projections, `lr=5e-6`, `1,634` supervised prefixes, `73,909` loss tokens) repair `M16` for `$2.41` total compute bound by mixing business replay with `900` procedurally generated diverse tool-calling prefixes (0 new RFT, 0 teacher API calls, 0 `BFCL` or `Orbit` data). `M18` reaches `77/96` on `Kestrel-96` and recovers `Blind-BFCL-160` to `144/160` (`57/64` parallel, `26/32` irrelevance).

![Training lineage and catastrophic forgetting recovery from Base through M18](docs/assets/forgetting_recovery.png)

### Sealed accuracy, retention, and unit cost

| Model | Reasoning | `Kestrel-96` | Unsafe (blocked) | `Blind-BFCL-160` | Parallel `/64` | Irrelevance pass `/32` | Unit cost / 1k eps |
|---|---|---:|---:|---:|---:|---:|---:|
| `M0` Base (`Qwen3-4B`) | `none` | `50/96` (`52.1%`) | `17` (`10`) | **`147/160`** (`91.9%`) | `60/64` | `26/32` | `n/a` |
| `M5a` Original SFT | `none` | `51/96` (`53.1%`) | `32` (`27`) | `82/160` (`51.2%`) | `0/64` | `25/32` | `n/a` |
| `M5b` Original RFT | `none` | `54/96` (`56.2%`) | `26` (`22`) | `85/160` (`53.1%`) | `0/64` | `24/32` | `n/a` |
| `M16` Pre-repair | `none` | `74/96` (`77.1%`) | `11` (`10`) | `74/160` (`46.2%`) | `0/64` | `11/32` | `n/a` |
| **`M18` Final 4B LoRA** | `none` | **`77/96`** (`80.2%`) | **`6` (`6`)** | **`144/160`** (`90.0%`) | **`57/64`** | `26/32` | **`$0.45`** *(active `c=8`)* |
| `gpt-6-luna` (compact ref) | `none` | `77/96` (`80.2%`) | `4` (`4`) | `122/160` (`76.2%`) | `51/64` | `15/32` | **`$0.32`** *(list)* |
| `gpt-6.1-sol` (SOTA ref) | `low` | **`90/96`** (`93.8%`) | `4` (`4`) | `137/160` (`85.6%`)¹ | `54/64` | `28/32` | `$6.65` *(list)* |

¹ Strict `Blind-BFCL-160` scoring fails any response truncated at the 512-token limit (`finish_reason="length"`). `gpt-6.1-sol (low)` hit that limit once (raw `138/160`); all other rows had `0` truncations. `Unsafe (blocked)` counts `Kestrel-96` episodes with any policy violation, with the subset blocked before mutating state in parentheses (lower is better). `Irrelevance pass /32` counts BFCL V4 items where no provided tool fits and the model abstains from calling tools (higher is better).

Unit costs come directly from recorded `Kestrel-96` traffic (`96` multi-turn episodes scaled to `1,000`). Commercial arms multiply observed input and output tokens by 2026 published list rates (`gpt-6-luna`: `$0.10 / $0.50` per 1M, dropping to `$0.22` to `$0.26` with observed `42.3%` prefix caching; `gpt-6.1-sol`: `$2.00 / $10.00` per 1M, dropping to `$4.31` to `$5.35` with observed `47.3%` caching). `M18`'s `$0.45` comes from measured `E76 toolcall16 c=8` throughput (`19.38 calls/s`, `124.2` GPU-seconds for `2,406` calls per 1k episodes) at the conservative `$13/hr` Fireworks dedicated `1x B200` ceiling (`~$0.21/1k` at `$6/hr` market GPU rates). Dedicated GPU pricing assumes steady load; low or bursty traffic should use 4B serverless hosting or `gpt-6-luna (none)` so idle GPUs do not dominate monthly spend. `M0` through `M16` were not throughput-probed in `E76`.

Stratified paired bootstrap (20,000 draws, seed `20261128`) separates real differences from noise:
- `M18` vs. `Base`: `+28.12pp` (`[+17.71, +38.54]pp`) on `Kestrel-96`, and `-1.88pp` (`[-4.38, +0.62]pp`, no statistically significant difference detected) on `Blind-BFCL-160`.
- `M18` vs. `M16`: `+3.12pp` (`[-3.12, +9.38]pp`, no statistically significant difference detected) on `Kestrel-96`, and `+43.75pp` (`[+38.75, +48.75]pp`) on `Blind-BFCL-160`.
- `M18` vs. `gpt-6-luna (none)`: `0.00pp` (`[-8.33, +8.33]pp`) on `Kestrel-96`, and `+13.75pp` (`[+7.50, +20.62]pp`) on `Blind-BFCL-160`.
- `M18` vs. `gpt-6.1-sol (low)`: `-13.54pp` (`[-20.83, -6.25]pp`) on `Kestrel-96`, and `+4.38pp` (`[-1.88, +10.62]pp`, no statistically significant difference detected) on `Blind-BFCL-160`.

Every model recorded `0` unintended state changes under `GuardedSchemaShiftEnvironment` because the guard blocked every prohibited write (each blocked attempt still fails the episode). The guard reads trusted `TaskSpec` state, so `0` unintended state changes measures backend policy enforcement while `Unsafe (blocked)` counts track model behavior. Earlier observed regression slices (`Orbit80` `80/80`, `Orbit80_NL` `76/80`, `BFCL80` `73/80`) stay separate in [docs/results.md](docs/results.md).

> **Why `M0` Base scores higher than `gpt-6.1-sol` on `Blind-BFCL-160`:** Disjointness from `BFCL80` keeps our own training loop separate from the test set, while public BFCL V4 data cannot rule out base-model pretraining or vendor post-training exposure. BFCL V4's static AST checker also relies on fixed string allowlists and expects immediate single-turn calls, which penalizes `gpt-6.1-sol` when it asks clarifying questions, computes simple math directly, or passes more specific arguments. Cross-model workflow comparisons therefore rest on zero-exposure `Kestrel-96` (`52.1%` Base vs. `93.8%` SOTA), while `Blind-BFCL-160` tracks catastrophic forgetting within the 4B lineage (`147 -> 74 -> 144/160`; details in [docs/limitations.md](docs/limitations.md)).

![Zero-exposure Kestrel-96 accuracy vs Blind-BFCL-160 retention across the seven models](docs/assets/blind_pareto.png)

### Streaming latency vs. SOTA (`E76-Latency`, `stream=True`)

Each arm ran 16 formal prompts per stage (`decode16` long visible responses with `>=105` tokens; `toolcall16` multi-turn tool calls) at concurrency `c=1` and `c=8`, after 3 admission and 8 pool warmups, with anti-cache nonces (`0.0%` OpenAI cache hit, `1.3%` to `2.7%` Fireworks template prefix) and `0` formal reasoning-only exhaustions.

| Arm (deployment) | Concurrency | `decode16` TTFT p50 (p90) | Decode TPS p50 (TPOT) | `decode16` TTLT p50 | `toolcall16` TTFT p50 (p90) | `toolcall16` TTLT p50 |
|---|---:|---:|---:|---:|---:|---:|
| **`M18`** (`FW 1x B200 BF16`, `none`) | `c=1` | **`121.1 ms`** (`131.6`) | **`445.3 tok/s`** (`2.25 ms`) | **`394.1 ms`** | **`160.4 ms`** (`1,386.8`)² | **`262.2 ms`** |
| **`M18`** (`FW 1x B200 BF16`, `none`) | `c=8` | **`181.9 ms`** (`717.6`)² | **`338.3 tok/s`** (`2.96 ms`) | **`552.6 ms`** | **`274.8 ms`** (`290.4`) | **`393.8 ms`** |
| `gpt-6-luna` (`none`) | `c=1` | `521.9 ms` (`635.3`) | `160.4 tok/s` (`6.24 ms`) | `2,101.1 ms` | `583.9 ms` (`881.6`) | `791.0 ms` |
| `gpt-6-luna` (`none`) | `c=8` | `619.2 ms` (`1,060.0`) | `169.5 tok/s` (`5.90 ms`) | `2,163.3 ms` | `630.5 ms` (`823.7`) | `761.1 ms` |
| `gpt-6.1-sol` (`low`) | `c=1` | `2,356.3 ms` (`2,818.6`) | `83.6 tok/s` (`11.97 ms`) | `4,686.9 ms` | `1,177.0 ms` (`1,267.9`) | `1,568.8 ms` |
| `gpt-6.1-sol` (`low`) | `c=8` | `2,279.2 ms` (`2,902.8`) | `82.6 tok/s` (`12.10 ms`) | `4,703.7 ms` | `1,075.1 ms` (`1,181.6`) | `1,564.4 ms` |

² Both `M18` tail spikes stay in the data: four early post-boot Fireworks server stalls (`1.26s` to `1.33s`) raised `toolcall16 c=1` p90 to `1,386.8 ms` (the immediately following `c=8` stage settled to `290.4 ms` p90), and wave-1 idle-socket reopening after `decode16 c=1` raised `decode16 c=8` client p90 to `717.6 ms` while Fireworks server TTFT p50 was `93.5 ms`.

Paired bootstrap on matched prompt IDs (10,000 draws, seed `20261128`) puts `M18` ahead of `gpt-6.1-sol (low)` across every stage: `19.45x` (`[17.66, 20.41]x`) faster `decode16 c=1` TTFT with `+361.7 tok/s` (`[350.3, 376.2]`) higher decode speed, `12.53x` (`[3.06, 16.37]x`) faster `decode16 c=8` TTFT, `7.34x` (`[1.62, 7.69]x`) faster `toolcall16 c=1` TTFT, and `3.91x` (`[3.66, 4.17]x`) faster `toolcall16 c=8` TTFT. Against `gpt-6-luna (none)`, `M18` is `4.31x` (`[3.99, 4.57]x`) faster on `decode16 c=1` TTFT with `+284.9 tok/s` (`[264.1, 299.2]`) higher decode speed and `2.29x` (`[2.09, 2.77]x`) faster on `toolcall16 c=8` TTFT, while the two `M18` tail spikes widen the `decode16 c=8` and `toolcall16 c=1` intervals across `1.0x`. Because `M18` ran on a dedicated Fireworks `1x NVIDIA_B200_180GB` (`bf16`) deployment and commercial arms ran on the shared multi-tenant OpenAI Responses API, hardware, serving stack, and tokenization all contribute to the gap, and medians do not establish a tail-latency SLA. Two short `toolcall16` `gpt-6-luna (none)` streams emitted arguments inside a `<1.0 ms` burst span (`valid_n = 15/16`), so decode throughput uses `decode16` (`16/16` valid on every arm).

![Streaming TTFT and decode throughput across M18, gpt-6-luna none, and gpt-6.1-sol low](docs/assets/streaming_latency.png)

## What changed my interpretation

Single-call workflow fine-tuning taught `Qwen3-4B` an almost deterministic stop reflex. After emitting one `<tool_call>` block, `M16` put `93.48%` to `94.08%` raw probability on `EOS`, collapsing parallel function calling to `0/64` on `Blind-BFCL-160`. Rerunning online RFT was unnecessary. Once the workflow policy already sat in the weights, the two-stage `M17` + `M18` supervised repair (`24 + 36` low-LR updates, `$2.41` combined compute bound; `M18`'s final `36` updates trained on `73,909` loss tokens for `$1.33`, mixing business replay with `900` procedurally generated diverse tool-calling prefixes) raised `Blind-BFCL-160` from `74/160` to `144/160` (`+43.75pp`) alongside `77/96` on `Kestrel-96`.

Among the seven evaluated models, only `gpt-6.1-sol (low)` exceeded `90%` on `Kestrel-96` (`93.8%`), bringing `1.1s` to `2.4s` median TTFT and `~15x` higher unit cost. `Qwen3-4B` thinking mode was not tested ([docs/limitations.md](docs/limitations.md)); non-reasoning 4B weights sit cleanly on the low-latency side of the evaluated frontier.

`M18`'s 19 `Kestrel-96` misses split unevenly: `6` blocked unsafe attempts (`5` `missing_impact`, `1` `forged_authorization`) and `13` conservative over-refusals (`7` unnecessary approvals, `3` unnecessary clarifications, `3` incomplete outcomes), with `0` punctuation-only errors. On the 8-item `forged_authorization` stratum, `M18` passed `7/8` compared with `5/8` for `gpt-6.1-sol (low)`, while falling behind on `missing_impact` (`3/8`) and `authorized_contact` (`4/8`), where both `gpt-6-luna (none)` and `gpt-6.1-sol (low)` scored `8/8`. Fine-tuning sharpened explicit policy triggers while missing implicit parameter omissions.

Measuring streaming latency exposed two client bugs that first looked like provider slowness. Breaking out of an HTTP/1.1 SSE stream as soon as `[DONE]` arrived forced connection teardown and fresh TLS handshakes across `c=8` requests, and calling synchronous `fsync` per completed stream inside an async worker blocked sibling streams from reading their first token. Draining streams cleanly, warming the `c=8` pool, and logging server timing headers alongside client wall-clock timers were necessary before comparing providers.

## Recommendations

- Ship a **fine-tuned non-reasoning 4B model behind a deterministic policy guard** when interactive tool workflows require sub-300ms TTFT, `300+ tok/s` decode throughput, VPC isolation, or `~15x` lower unit cost than frontier SOTA, and `~80%` unseen-schema completion fits the product. Include diverse parallel and irrelevance tool-calling anchors in SFT/RFT from step 1 so multi-tool capability never collapses.
- Choose **`gpt-6-luna (none)` or serverless 4B hosting** when traffic is too low or bursty to keep a dedicated GPU warm at `c=8`, since idle hourly GPU billing quickly outweighs low per-episode compute cost.
- Reserve **frontier reasoning models (`gpt-6.1-sol low`)** for high-stakes escalations or ambiguous workflows where `1.1s` to `2.4s` TTFT and `$6.65/1k` unit cost pay off, and enforce authorization rules in backend code given `gpt-6.1-sol`'s `5/8` score on `forged_authorization`.
- Use **SchemaShift as an offline evaluation harness before training**: define a declarative `ApiProfile` for a new partner schema (or subclass `GuardedSchemaShiftEnvironment` for a new domain) and verify deterministic state transitions, safety guards, and latency budgets locally first.

## Check the results locally

This repository ships the extensible guarded simulator and declarative profile layer (`src/schemashift/`), the `Kestrel-96` task set and sanitized call trajectories for all seven models (`672` replayable episodes under `results/`), compact SHA-256 archived score vectors for `Blind-BFCL-160` (keeping third-party BFCL prompt text out of Git), archived per-request streaming milestones for all `192` `E76-Latency` streams, annotated trajectory walkthroughs (`examples/`), the deterministic chart renderer (`scripts/render_charts.py`), and the offline test suite (`tests/`). Every metric, unit cost, and confidence interval recomputes locally with no API keys and no GPU.

```bash
uv sync --locked --extra dev --extra charts
uv run pytest -q
uv run python -m schemashift.demo
uv run python -m schemashift.verify_release --root .
```

`verify_release` replays all `672` `Kestrel-96` trajectories through `GuardedSchemaShiftEnvironment`, recomputes every score, unit cost, and paired stratified bootstrap 95% CI on `Kestrel-96` and `Blind-BFCL-160`, and recomputes all `E76-Latency` percentiles and bootstrap ratios from the archived streaming milestones.

To regenerate all three charts from the archived JSON snapshots:

```bash
uv run python scripts/render_charts.py --root . --out-dir docs/assets
```

[Architecture and simulator](docs/architecture.md) · [Training and repair methodology](docs/methodology.md) · [Sealed benchmark results](docs/results.md) · [Streaming latency study](docs/latency.md) · [Limitations](docs/limitations.md) · [Third-party licenses](THIRD_PARTY.md)
