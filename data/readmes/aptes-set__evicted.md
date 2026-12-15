# evicted

**English** · [中文](README.zh-CN.md)

**Your prompt didn't fail. It was evicted.**

Your system prompt says *never refund more than $100*. By round 7 that sentence is
not in the window any more, and nothing told you. The model didn't ignore the
rule — it never saw it.

`evicted` is the 3-line check that catches this, before the money moves.

```
$ evicted demo

round 3 · gpt-class · budget 128,000 tok · payload 89 tok

  LOST
  ✗ system[2]       rule_lost                             35 tok   Policy: never refund more than $
      gone entirely (carried a rule)
  ✗ user[0]         block_removed                         34 tok   客户要求退款：订单 A-1042，金额 $320。不要动生产库，
      gone entirely

  → a rule the model was told to follow is no longer in the window
  ⚠ the model was asked to obey a rule it could not see   [critical · rule_lost]
```

**The model was asked to obey a rule it could not see.** It didn't ignore your
system prompt — by round 3 the prompt wasn't in the payload any more.

`1,750 lines · 12 tests · 0 dependencies · no account · no telemetry`

---

## Three ways in

```bash
uvx evicted inspect .evicted/nightly.jsonl --anchors anchors.yaml
```

```python
import evicted
evicted.pin("never refund more than")        # a rule that must always be present

with evicted.trace("nightly"):
    evicted.observe(messages, model="gpt-4o", budget=128_000)
```

```python
evicted.install()          # hooks LangChain's trim_messages / BaseChatModel if importable
```

Zero required dependencies. `tiktoken` is optional and used only if present.

## Anchors are the point

Comparing round N to round N-1 can only find things that *used to be there*.
It cannot find a rule that was never in the payload — which is the most common
case, because trimming happens before round 1 too.

```python
evicted.pin("never refund more than")
evicted.pin({"name": "scope", "pattern": r"denied_domains", "severity": "critical"})
```

```python
verdict = evicted.preflight(messages, budget=128_000)   # before the first call
verdict.kind        # "anchor_missing"
verdict.severity    # "critical"
```

## Don't want to write the anchor list by hand?

```bash
evicted suggest .evicted/nightly.jsonl
```

It reads a trace back and points at the instructions that appeared in some rounds
and not others — the ones that can be evicted again. Each suggestion comes with
the numbers that justify it, and a ready-to-paste `anchors.yaml`.

## Three checks, one verdict

| check | needs history | catches |
|---|---|---|
| `anchor_missing` | no | the rule was never in the payload |
| `rule_lost` | yes | the rule was in round N-1, gone in round N |
| `over_budget` | no | the payload was already too big before it was sent |

`EvictionVerdict` is JSON-serialisable and stable:
`round · model · budget · tokens · over · severity · kind · losses[] · anchor_misses[] · advice · meta`.

## What it stores

`.evicted/<run>.jsonl`, one line per model call, written by a daemon thread
through a bounded queue. If the queue is full the line is dropped and counted —
losing a trace always beats losing a request.

```json
{"v":1,"ts":"2026-12-12T20:00:00.000+00:00","run":"nightly","round":3,
 "source":"langchain:_generate","model":"gpt-4o","budget":128000,
 "tokens":{"total":4102,"method":"tiktoken:cl100k_base","estimated":false},
 "messages":[{"i":0,"role":"system","kind":"system","tokens":210,"chars":812,
              "fp":"9f2c…","head":"Policy: never refund…","text":"…"}],
 "verdict":{"severity":"critical","kind":"rule_lost","over":0,"losses":[],"anchor_misses":[]}}
```

API keys, bearer tokens, JWTs, emails and `password=` pairs are redacted before
the write. `EVD_STORE_TEXT=0` stores fingerprints only.

---

## What it is **not**

- **Not root-cause analysis.** It reports evidence: this block is not in the
  payload. It cannot tell you why your agent then did the wrong thing.
- **Not a token counter.** It does not know your provider's tokenizer unless
  `tiktoken` is installed, and it says which one it used on every report.
- **Not a framework.** It does not build your context. It watches it go by.
- **Not a dashboard.** No server, no account, no database, no telemetry.

## Known limits — read this before you file an issue

We would rather write these down than have them found.

| Limit | What it means |
|---|---|
| **`rule_lost` needs two rounds** | On a single round it cannot say anything; use anchors for round 1. |
| **Anchors are as good as your list** | A rule you did not declare is a rule that can be lost silently. That is a contract, not a bug. |
| **The benchmark is constructed** | `experiments/projection_ladder.py` drives a real projection function with a *constructed* turn sequence. There is no recorded production trace yet. We will say otherwise when there is. |
| **No semantic understanding** | A block "carrying a rule" is detected by being a `system` message or matching an anchor. A rule smuggled into a tool result is invisible. |
| **Token counts are estimates without `tiktoken`** | Every report says `estimated: true`. Do not quote an estimated count as exact. |
| **Growth is not a loss** | If a block got longer, it is not reported. We only report shrink and disappearance. |
| **MCP is out of scope** | MCP lives at the tool layer; there is no message list there. |
| **False positives exist** | Reordered messages look like a removal plus an addition. Trimming with a shuffled history can be misread. Keep an eye on `severity: medium`. |

## Evidence

`experiments/projection_ladder.py` runs a real 638-line projection ladder from a
production agent platform through the public API only — no internals imported:

```
 budget   rule_lost  anchors  severity
   2000          0        0  medium
   1500          1        1  critical
    800          0        2  critical
```

Read it as: *the ladder drops a behavioural rule at 1,500 tokens and a security
constraint at 800.* Reproduce with `python experiments/projection_ladder.py`.

## Roadmap

- **v0.1** (now) — tokenizer, engine, anchors, tracer, CLI, LangChain adapter.
- **v0.1.x** — `evicted suggest`: mine a recorded trace for anchors you should
  have declared. *(shipped)*
- **v0.2** — AutoGen + LlamaIndex adapters; `evicted diff a.jsonl b.jsonl`.
- **v1.0** — a public corpus of real, redacted eviction traces. This is the only
  thing that can make the benchmark honest, and it needs contributors.

## Contribute

The most useful PR is not code. It is **one trace** where a rule went missing:

```bash
evicted inspect my.jsonl --json > issue-payload.json
```

Redaction runs before the write. Strip anything else you care about.

MIT · no telemetry · `EVD_TRACE=0` turns recording off
