# Agent token traces

How much context does a coding agent use when it sends **311,871 input tokens** in one session?

In one Claude Code run, the largest input was **21,959 tokens**. The client sent 18 requests to Qwen4 while adding a Python duration parser. Each request carried the same system instructions and 14 tool definitions, along with a growing conversation.

**[Download the offline viewer](https://raw.githubusercontent.com/voracompute/agent-token-traces/main/viewer.html)** and save it as `viewer.html`, or open [the file](viewer.html) from a local checkout. Explore 144 recorded runs or load your own counts. Everything runs in the browser without a server or API key.

![Eighteen requests in Claude Code. The last request used 21,959 input tokens and 1,849 output tokens.](preview.png)

## Try a different threshold

With Python 3.9 or later, from the repository root, run

```sh
python3 -B verify.py --threshold 32000
```

The script verifies the file hashes and recalculates the derived columns, run summaries and counts below from 1,137 requests. It uses only the Python standard library.

| Runs strictly above 32,000 tokens | Total input | Peak input + output | Peak input + cap |
|---|---:|---:|---:|
| Qwen4 35B-A3B · 4 Dec 2026 | 55/62 | 0/62 | 26/35 |
| Qwen3.8 27B · 3 Dec 2026 | 55/72 | 0/72 | 27/45 |

**Total input** counts repeated material every time it travels to the model. **Peak input + output** is the largest observed sum on any one request. **Peak input + cap** substitutes the requested output limit for the actual reply. That last column requires an explicit cap on every request.

In the opening example, the last request used 21,959 input tokens and generated 1,849 tokens. That comes to 23,808. The requested allowance was 32,000 output tokens, so reserving the full amount would bring the same request to 53,959.

Would a 32,000-token window have worked? We did not test that. A different limit could change which requests the provider accepts and when the agent compresses its history.

## Inspect your own session

Choose **Open CSV** in the viewer and select [this two-request example](examples/session.csv). Replace its rows with the final usage counts from your session, one row per request in order.

```csv
input_tokens,output_tokens,output_cap
100,3,9
50,64,80
```

The largest input is 100. The largest observed sum is **114**, from the second request. Adding the biggest input to the biggest output would give 164, which neither request reached.

The viewer accepts 1–100 rows of plain, unquoted integers. You can omit the entire cap column or leave individual caps blank. If usage is missing, keep the row with both counts empty. Use counts only. You never need to supply a conversation, credentials or a raw API log.

For longer traces or use in a script, pass ordered counts to [`measure`](accounting.py).

```python
from accounting import measure

summary, requests = measure([
    {"input_tokens": 100, "output_tokens": 3, "output_cap": 9},
    {"input_tokens": 50, "output_tokens": 64, "output_cap": 80},
])
assert summary["peak_input_plus_output"] == 114
assert requests[-1]["cumulative_input"] == 150
```

## Inspect the evidence

- [Request counts](data/requests.csv), [run totals](data/runs.csv) and [cohort summaries](data/summary.json) cover eight agents, three synthetic tasks, three repetitions and two model cohorts.
- [Method and field definitions](METHOD.md) explain the ten incomplete runs and the limits of the sample. Missing counts remain unknown.
- [Task kit](tasks/README.md) recreates the starting files for each task. It includes the instructions and the original grading checks.
- [Walk through the 18 requests](https://voracompute.com/research/claude-code-context-window-vs-total-tokens) in the original Qwen4 study.

We selected the example with the largest total input among complete Qwen4 runs. The other two repetitions used 211,972 and 219,165 input tokens. This is a small study of token accounting on one project. The samples cannot establish a ranking of agents or models.

To check the analysis, viewer data and task fixtures offline, run

```sh
python3 -B -m unittest -v
python3 -B tasks/test_prepare.py
```

## Reuse

Vora Compute, *Agent token traces* (2026). [MIT](LICENSE) covers the code, task kit and documentation. [CC BY 4.0](data/LICENSE.md) covers the measurements, including those embedded in the viewer.
