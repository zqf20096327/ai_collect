# Qwen4-35B-A3B in Q8 on a DGX Spark (GB10) — a measured recipe

Everything below was measured on one machine, with one build, using the flags in
this document. Where a number is estimated, computed, or borrowed from someone
else's hardware, it says so. Where a measurement is missing, it says that too.

*Deutsche Fassung: [README.de.md](README.de.md)*

*By [MichaelS1011](https://github.com/MichaelS1011).*

**Bottom line (2026-12-28):** 58 GiB of Q8 weights, **786k tokens of unified
context** (262k per stream), **101 tok/s on code** and **44 tok/s on prose**
single-stream (bench, current build and draft head; **51** with the prose
profile), **150 tok/s across three parallel streams**, 36 s load time — on
121 GiB of shared LPDDR5X, with no HBM anywhere. The single biggest lever was not
a flag: it was quantizing **one tensor of the draft head** to 2 bit. Under real
agent load, two things matter just as much: **fair batching**
(`LLAMA_SERVER_FAIR_PROMPT_CAP=512`) keeps running answers alive during long
prefills (§6.2), and a **12 GiB prompt cache** backs the prefix cache under
multi-session load (§4, §7).

![Qwen4-35B-A3B in Q8 on one DGX Spark GB10 — measured headline numbers](docs/img/social.png)

## Five things worth your time

1. **A 2-bit output head is free speed.** The MTP draft head ships as Q8_0
   (2.0 GB). Quantizing the whole head loses acceptance and gets *slower*.
   Quantizing **only `output.weight`** to Q2_K (515 MB → 159 MB) takes code
   decode from 85.0 to 97–107 tok/s, keeps acceptance at 81 %, and produces
   byte-identical output at `temperature=0`. One tensor, no quality trade (§5).
2. **Decode is latency-bound, not purely bandwidth-bound.** A fixed 34 ms per
   step goes on draft head, sampling and launch overhead; only the remaining
   part scales with bytes. That is why shrinking the draft from 2.0 GB to 1.6 GB
   buys ~14 %, while doubling batch size buys 2 % (§5.4, §6).
3. **One appended sentence in the system prompt can cost you 48 seconds.**
   It invalidates llama.cpp's KV cache from byte 0. The same text at the end of
   the last user message keeps the cache warm and finishes in 0.6 s (§7.3).
4. **The code setting is not the prose setting.** Prose accepts only 26–36 % of
   drafts, so drafts 2–5 of the default chain are mostly wasted bandwidth.
   `n_max 2 / p_min 0.4` gives **51.2 tok/s against 44.4** (+15 %) on the same
   prompt, in four sessions. It is a trade, not a free win: on code the same
   setting measures 74.4 against 102.8, so it stays a second startup profile,
   not the default (§5.7).
5. **A prefill must not starve decoders.** Without a cap, two running answers
   fall to 1.2–1.5 tok/s during a 66k prefill; with
   `LLAMA_SERVER_FAIR_PROMPT_CAP=512` (patch in
   [`fair-prompt-cap.patch`](fair-prompt-cap.patch)) they keep 6.7–7.6 tok/s
   each, at 1,251 instead of 1,869 tok/s prefill. The cap only applies while at
   least one slot is generating (§6.2).

---

## 1. Summary

All decode numbers: 400 generated tokens (tool turn 600, agent turn 1400),
`temperature=0`, server-side timings, median of n runs, one request at a time —
except for "N streams". Thinking is disabled in every request
(`enable_thinking: false`, `reasoning_effort: "off"`); with it on, the same prompt
emits reasoning tokens first, so neither the token count nor the wall time is
comparable. Two configurations appear: **12-11** (build `1579b02`, 393k pool,
first draft head) and **current** (2026-12-27/28: build `b9700ae` + fair-batch
patch, 786k pool, `dec07` head, `--cache-ram 12288`, `p_min 0.35`). "Bench" =
separate instance on port 8021; "live" = the production unit on port 8000
behind the OpenAI-compatible endpoint.

| Metric | Value | Notes |
|---|---|---|
| Decode, 1 stream, code | **104.9 tok/s** (97.8–105.0) | 12-11 · bench, 73k context, n=3; three sessions over 102–107 |
| Decode, 1 stream, code | **97.4 tok/s** (96.2–97.6) | 12-11 · same flags as live then: 393k context, 3 slots, n=3 sessions |
| Decode, 1 stream, code | **101.4 tok/s** (100.3–102.5) | **current** · bench, 786k/3, n=2, acceptance 83.1 % |
| Decode, 1 stream, code | **94.7 tok/s** | current · bench, 786k/3, n=1 |
| Decode, 1 stream, code, `temp 0.3` | 91.9 tok/s | 12-11 · sampling costs ~10 %, see §5.6 |
| Decode, 1 stream, code, `temp 0.7` | 92.2 tok/s | 12-11 · same cost; it is sampling, not the value |
| Decode, 1 stream, prose, `n_max 5` | **44.0 tok/s** (43.6–44.4) | current · bench, 786k/3, n=2, acceptance 28.6 %; 12-11: 42–44 |
| Decode, 1 stream, tool turn | **123.3 tok/s** (122.4–124.2) | current · bench, 786k/3, n=2, 600 tok, acceptance 100 % |
| Decode, 1 stream, agent + thinking | **51.6 tok/s** (51.4–51.8) | current · bench, 786k/3, n=2, 1400 tok, acceptance 35.8 % |
| Decode, 1 stream, prose, prose profile | **51.2 tok/s** (50.7–51.7) | 12-11 · `n_max 2`, `p_min 0.4`, 393k/3, four sessions; +15 % over the 44.4 default, §5.7; not re-measured on the current setup |
| Decode, 1 stream, code, prose profile | 74.4 tok/s (72.4–75.6) | 12-11 · one session at 73k/1 slot; 102.8 with the code profile in the same pass; the cost of the trade, §5.7 |
| Decode, agent turn, 4k prompt | 93 tok/s | 12-11 · n=3, acceptance 88 % |
| Decode, agent turn, 35k prompt | 55–85 tok/s | 12-11 · wide spread, acceptance 63–91 %, see §11.3 |
| Decode, 3 streams, code | **150.3 tok/s** aggregate (53.9–55.8 per stream) | current · n=1, acceptance 77.8 %; 12-11: 150.0 (136.4–151.9), n=4 |
| Decode, 2 streams, agent + thinking | 58.5 tok/s aggregate (29.5–29.9 per stream) | current · n=1, acceptance 33.8 % |
| Decode, real agent workload, 11.7 h | p50 **31.9 tok/s** (p10 9.9, p90 66.5) | 12-27/28 · 652 tasks, acceptance 53.8 %; solo 52.4; §6.1 |
| Decode during another stream's prefill | **6.5 tok/s** (solo 52.4) | 12-27/28 · cap 512 live; §6.1/6.2 |
| Prefix-cache hit rate in the field | **90.2 %** (60.51 of 67.11 M) | 12-27/28 · 8 GiB cap; 12 GiB live since 12-28 against evictions, §4 |
| Tokens per forward pass | 5.00 | 12-11 · at 81.2 % acceptance, 49.9 ms/step |
| Draft head, current | 1,633,332,704 B | `mtp-Q8-headQ2_K-dec07.gguf`, sha256 `6318467a…` |
| Draft head, first | 1,633,332,896 B | `mtp-Q8-headQ2_K.gguf`, sha256 `91cec484…` |
| Context | **786,432 tokens, unified** | current · 262,144 per slot across 3 slots |
| Prompt cache | `--cache-ram 12288` | 12 GiB host RAM; §4 |
| Fair prompt cap | 512 tokens per loop | `LLAMA_SERVER_FAIR_PROMPT_CAP`, only while decode is running; §6.2 |
| Prefill, 8k prompt | **2,397 tok/s** | 12-11 · box otherwise idle; 2,245 at 86k (§6) |
| Prefill in production mix | ~1,665 solo, ~950/~907 with 1/2 decoders | 12-27/28 · cap 512, §6.1 |
| Model load time | 36.1 s | warm page cache |
| Memory | 62 GiB used, 58 GiB available | weights mmap'd (54 GiB page cache) |
| Power / temperature | 36–65 W / 67 °C | 12-11 · 2,522 of 3,003 MHz |
| MTP acceptance, code | 83.1 % | current · 384 drafts, 319 accepted (n=2); 12-11: 81.2 % |

Two numbers that look contradictory and are not: **104.9** and **97.4**. Both
are the same 12-11 recipe at 400 tokens; the difference is the context pool —
73,728 versus 393,216 — and it is reproducible in both directions (§5.5). The
current production setup (12-27) lands at **101.4** with the newer build, the
`dec07` head and twice the pool; the pool costs visibly, but less than build and
head together gain. All of these are clean bench runs — what real agent load
looks like is in §6.1.

---

## 2. Hardware and software

| | |
|---|---|
| Device | NVIDIA DGX Spark, GB10 (Grace-Blackwell, aarch64) |
| Memory | 121 GiB usable, LPDDR5X, **273 GB/s**, no HBM |
| CPU | 20 Arm cores |
| OS | Ubuntu 24.04.5 LTS, kernel 7.0.0-1025-nvidia |
| Driver | 580.178.04 |
| CUDA | 13.0 |
| llama.cpp | `1.1.1-dev` build 11, commit `b9700ae` (branch `old-plus`, with Qwen4/CUDA backports) + [`fair-prompt-cap.patch`](fair-prompt-cap.patch) (runtime); the 12-11 numbers were measured on commit `1579b02` |
| Build | `-DGGML_CUDA=ON -DCMAKE_CUDA_ARCHITECTURES=121 -DCMAKE_BUILD_TYPE=Release`, cmake 3.28.3 |

The defining property of this box is the **absence of HBM**. The 273 GB/s are
the bottleneck for everything that streams weights per token — and the reason
this model only gets fast with MoE plus speculative decoding.

---

## 3. The model

`Qwen4-35B-A3B`, Unsloth Dynamic **UD-Q8_K_XL**, split into two shards, plus the
vision projector and the MTP draft head:

```
Qwen4-35B-A3B-UD-Q8_K_XL-00001-of-00002.gguf   40.5 GB
Qwen4-35B-A3B-UD-Q8_K_XL-00002-of-00002.gguf   21.8 GB
mmproj-F16.gguf                                 vision projector
mtp-Q8_0.gguf                                   2.0 GB  original draft head (pre-Dec-7 copy)
mtp-Q8-headQ2_K.gguf                            1.63 GB first Q2_K variant (§5.2)
mtp-Q8-headQ2_K-dec07.gguf                      1.63 GB current variant, from the Dec-7 update (§5.2)
```

**62.3 GB for the two shards = 58.0 GiB of weights.** The projector (0.9 GB) and
the draft head (2.0 GB) come on top. The draft head is not part of the Q8 weight
count: it is only read by the draft model.

Metadata read from the GGUF:

| | |
|---|---|
| Layers | 41 |
| Experts | 256, **8 active** per token |
| Embedding | 2048 |
| Attention heads | 16, KV heads 2 |
| Key/value length | 256 |
| Training context | 1,048,576 |
| `qwen4exp.attention.indexer.top_k` | **2048** |

41 = 40 transformer blocks (10 × [3 Gated DeltaNet + 1 sparse attention]) plus
the 1-layer MTP head. §5 and §8.2 count the 40 blocks.

### Why Q8

Because it is the quality variant and it fits. The arithmetic:

```
58.0 GiB of weights
− 20.3 GiB PLE table      (indexed per token, not streamed)
−  4.3 GiB dense parts
= 33.4 GiB of experts
```

So each token streams:

```
4.3 GiB (dense) + 33.4 GiB × 8/256 (experts) = 5.34 GiB  (= 5.74 GB)
```

Decode sits close to that budget: one step reads roughly 11 GB — the dense
weights once, the expert slice for every verified token, the output head and the
draft head — in about 50 ms. That is **~230 GB/s of the 273 GB/s peak** (§6 has
the measured split). Prefill is the part that is kernel-bound. Decode is close to
the memory wall, which is why the only lever left there is tokens per step.

---

## 4. The command line

The full unit is in [`qwen4-llama.service`](qwen4-llama.service). Its paths
assume the layout that §9 creates under `$HOME`.

```
LLAMA_SERVER_FAIR_PROMPT_CAP=512 \
llama-server \
  -m .../UD-Q8_K_XL-00001-of-00002.gguf \
  --mmproj .../mmproj-F16.gguf \
  --alias Qwen4-35B-A3B \
  -ngl 99 \
  --ctx-size 786432 --parallel 3 --kv-unified \
  --batch-size 4096 --ubatch-size 2048 \
  --cache-ram 12288 \
  --jinja --flash-attn on \
  --lazy-mode on -ot per_layer_token_embd=CPU \
  --spec-type draft-mtp --spec-draft-n-max 5 \
  --spec-draft-p-min 0.35 \
  --model-draft .../mtp-Q8-headQ2_K-dec07.gguf \
  --threads 20 --host 0.0.0.0 --port 8000 --metrics
```

The build must include [`fair-prompt-cap.patch`](fair-prompt-cap.patch);
otherwise `LLAMA_SERVER_FAIR_PROMPT_CAP` has no effect (§6.2).

`--host 0.0.0.0` makes the server reachable from every interface of the machine
without authentication. On a trusted home network that is acceptable; if it is
not, add `--api-key` (the server then rejects requests without it) or bind to
`127.0.0.1` and reach it over a tunnel.

Flag names were verified with `llama-server --help` at commit `b9700ae`;
upstream renames them occasionally, so check yours.

### Flag by flag

| Flag | Why |
|---|---|
| `-ngl 99` | everything on the GPU; with unified memory this is the only sensible value |
| `--ctx-size 786432` | **786k token pool**, twice the 12-11 size; three slots of 262,144 tokens each. The 393k pool cost 5–7 % decode (§5.5); 786k was chosen for 256k agent sessions and was never isolated against 393k on the same build |
| `--parallel 3` | three slots. Three agent subagents run without queueing; the pool is shared |
| `--kv-unified` | **required** for multiple slots with long context: one shared KV pool instead of fixed partitioning |
| `--batch-size 4096 --ubatch-size 2048` | the sweet spot, see the tuning table |
| `--cache-ram 12288` | 12 GiB of KV state kept in host RAM. 24 GiB let `MemAvailable` fall from 31 to 5–13 GiB over hours; 8 GiB showed 79.6 % hit and 142 evictions in 5.6 h of field load; 12 GiB is live since 2026-12-28 13:00 |
| `--jinja` | needed for tool calling and reasoning control |
| `--flash-attn on` | without FA, prefill is noticeably slower |
| `--lazy-mode on -ot per_layer_token_embd=CPU` | keeps the PLE table in host RAM: measured neutral on throughput, 20 GiB less in use than leaving it on the GPU |
| `--spec-type draft-mtp --spec-draft-n-max 5 --spec-draft-p-min 0.35` | MTP with **five** draft tokens and a confidence cutoff. `p_min 0.35` beats 0.30 and 0.50 on the current setup for code/tool/agent (§5.3) |
| `--model-draft .../mtp-Q8-headQ2_K-dec07.gguf` | the re-quantized head from the 2026-12-07 update, 1.63 GB instead of 2.0 GB (§5.2) |
| `--threads 20` | all cores |
| `LLAMA_SERVER_FAIR_PROMPT_CAP=512` | fair-batch cap from the patch: while at least one slot is generating, at most 512 new prompt tokens per server loop; an idle box keeps the full batch (§6.2) |

### What tuning actually bought

| Change | Prefill (8k) | Cold start 86k | RAM |
|---|---|---|---|
| Baseline (131k ctx, 1 slot) | 1,728–1,742 tok/s | 66.9 s | — |
| **393k ctx + `--kv-unified` + b4096/ub2048** | **2,397** | **38.6 s** | ~100 GB |
| `--parallel 2` → `3` | — | — | three agent streams without queueing |
| additionally b8192/ub4096 | +2 % in its A/B run | — | +9 GB → **rejected** |

These flags were changed as a group, so we did not isolate each one. The
plausible causes are the ubatch size (more tokens per kernel launch) and
`--kv-unified` (no fixed split between slots); the context size itself is not one
of them, since prefill here is compute-bound, not bandwidth-bound (see §6). The
separate b8192/ub4096 test supports this: doubling it again bought only 2 %.

The 2026-12-27/28 changes (build `b9700ae` + fair patch, `dec07` head, 786k,
`p_min 0.35`, 12 GiB cache) are not a flag sweep but the current production
state; §5.2, §5.3, §6.2 and §7 have the measurements for them.

---

## 5. Speculative decoding: one drafter, one newly quantized tensor

MTP (multi-token prediction) is built into the model: the model predicts the
next token, the server verifies several at once. This section is the whole story
of how we got from 85 to 97–107 tok/s without touching a single weight of the
target model.

### 5.1 Why the draft head was the bottleneck

The MTP head ships as a separate Q8_0 file (2.0 GB). Every draft token reads the
full `output.weight` of that head — it is not cached across draft positions
(`qwen4exp.cpp:683-686`). At five draft tokens per step that is five full reads
of 515 MB. On a 273 GB/s box that is real time, and it sits in the part of the
step that does not shrink with acceptance.

Measured split of one step (49.9 ms, 5.00 tokens per step):

```
fixed part     34 ms   draft head reads, sampling, launch overhead
bandwidth part 16 ms   target model, ~249 GB/s marginal
```

So: reduce bytes in the *draft head*, not in the target model.

### 5.2 Quantizing one tensor

`llama-quantize` can override a single tensor's type. Requantizing **only**
`output.weight` to Q2_K keeps everything else at Q8_0:

```bash
llama-quantize --allow-requantize \
  --output-tensor-type Q2_K \
  mtp-Q8_0.gguf mtp-Q8-headQ2_K.gguf Q8_0
```

The head was updated upstream on 2026-12-07. Our older copy produced the first
variant, today's file the current `dec07` head:

| | input `mtp-Q8_0.gguf` | output (only `output.weight` Q2_K) |
|---|---|---|
| first variant (12-11) | 2,006,806,176 B, `26cf4dec…` | 1,633,332,896 B, `91cec484…` |
| **current (`dec07`)** | 2,006,805,984 B, `09ee7bbe…` | **1,633,332,704 B**, `6318467a…` |

Both outputs are Q8_0 with `output.weight = Q2_K` (159 MB instead of 515 MB).
The current head's hash is
`6318467a89051e4f26f1727888863b62f8b100660f2e94174a543fe38e842852`; it belongs
to today's upstream file
(`09ee7bbed8eb6e8108c4d5eadbfb34f24e899a74ebae65a6675e7b0d660d7cf6`). Another
build or another input can pack differently; §9 has the check. The table below
was measured with the **first** variant on the 12-11 build, the current
production numbers (§1) with the `dec07` head. We did not measure the two heads
directly against each other on the same build.

Measured on code, 400 tok, `temp 0`, n≥3 (first variant, 12-11):

| Draft head | Code decode | Acceptance | Tokens/step |
|---|---:|---:|---:|
| Q8_0, all tensors (`mtp-Q8_0.gguf`) | 85.0 tok/s | 80.6 % | 4.94 |
| Q4_K, `output.weight` only | 93.2 | 79.3 % | — |
| Q3_K, `output.weight` only | 92.1 | 77.5 % | — |
| **Q2_K, `output.weight` only** | **102–107** (median 103) | **81.2 %** | **5.00** |
| full file Q6_K | 87.6 | — | — |
| full file Q4_K_M | 88.7 | — | — |

The last two rows are the trap: quantizing the **whole** head to Q6_K or Q4_K_M
is *slower* than the original, because those files lose acceptance on the parts
that matter. Only the output matrix tolerates 2 bit.

![Draft head variants, code decode, same prompts and settings](docs/img/headquant.png)

**Quality check.** Same prompt, `temperature=0`, Q8 head versus Q2_K head:

```
82e2c471f557ec61b5c8d4eb370c03be   1441 bytes
diff                                empty
```

Byte-identical. The target model is untouched; the draft only proposes, and at
greedy decoding the verifier produces the same tokens either way. We did not
repeat this byte check for the `dec07` head.

### 5.3 How many draft tokens

More drafts only pay off when each one is cheap, so the sweep is per head. All
rows: code prompt, 400 tokens, `temperature=0`, same box, n=3:

| Draft head | `--spec-draft-n-max` | Code decode |
|---|---:|---:|
| built-in MTP layer (no `-md`) | 3 | 57.8 |
| Q8_0 file, 2.0 GB | 3 | 76.6 |
| Q8_0 file, 2.0 GB | 4 | 80.9 |
| Q8_0 file, 2.0 GB | 5 | 85.0–87.8 |
| **Q2_K output head, 1.63 GB** | **5** | **102–107** |
| Q2_K output head, 1.63 GB | 6 | 101.2 |

The trend is monotone up to five in every series. With the Q8 file, going from 3
to 5 drafts already bought 11 %; with the smaller head the same setting lands at
100+. An earlier version of this recipe recommended a single draft token — that
came from a different head and a different `p_min`, and we cannot reproduce it
with the current file. Position 6 is accepted only 10 % of the time, which is why
6 adds nothing.

The upstream release notes point the same way from the other side: the gain of
their December draft-head update sits in draft tokens 2 and 3, which is why they
recommend `--spec-draft-n-max` 2 or higher.

`n_max 1` was not re-measured on the code prompt with the small head. Since the
curve is already flat at six, five is the measured peak for code — not
necessarily the mathematical optimum. On prose the same setting is not optimal;
§5.7 has that sweep.

On the current stack (27.12., `dec07` head, 786k/3, n=2 per variant, 400 tokens)
the comparison looks like this:

| Variant (`n_max` / `p_min`) | Code | Prose | Tool | Agent + thinking |
|---|---:|---:|---:|---:|
| **5 / 0.35 (live)** | **101.4** | 44.0 | **123.3** | 51.6 |
| 5 / 0.30 | 100.4 | 45.6 | 119.5 | 46.4 |
| 5 / 0.50 | 94.9 | 46.5 | 122.5 | 52.7 |
| 3 / 0.35 | 87.5 | 47.4 | 94.2 | 50.4 |
| 2 / 0.35 | 77.6 | 49.6 | 82.1 | 52.3 |
| plus `ngram-mod` | (cache outlier) | 45.9 | 109.2 | 50.1 |

`p_min 0.35` wins code and tool clearly; `0.50` edges ahead on the agent turn
(52.7 vs 51.6) but loses 6 % on code. Lower `n_max` values approach the prose
profile and cost a lot on code/tool — the default stays `5 / 0.35`.

### 5.4 Rejected: `--spec-draft-n-ubatch 8`

Decode was within the spread (101.8 vs 103.5), but prefill dropped consistently
by 20 % (1,475 vs 1,853 tok/s on the same prompt), which turns a 19 s TTFT at
35k into 24 s. Not worth it.

### 5.5 What the context pool costs

| Context / slots | Code decode | Note |
|---|---:|---|
| 73,728 / 3 | **104.9** | one clean run, n=3 |
| 65,536 / 3 | 100.6 | |
| 131,072 / 3 | 98.0 | |
| 131,072 / 1 | 101.1 | slot count makes no measurable difference |
| 393,216 / 3 | **97.4 / 97.6 / 96.2** | three independent sessions |
| 393,216 / 1 | does not start | kernel kills the process — the KV pool does not fit |

So a large pool costs **5–7 %** decode. The intermediate points are not perfectly
monotone (65k measures lower than 131k/1), so part of that range is run-to-run
scatter; the 393k row is the only one reproduced three times. If you do not need
393k, 131k gives you the same speed within noise and much more headroom.

The table is the 12-11 state. Since 27.12. the pool is **786,432 tokens**
(262,144 per slot); on the current build we did not isolate 786k against 393k.
The current 786k bench numbers are in §1: 101.4 code (n=2), 94.7 (n=1),
acceptance 83.1 %.

### 5.6 Sampling costs 10 %, not 2 %

| `temperature` | Code | Prose |
|---|---:|---:|
| 0.0 | **102–104** | 42–44 |
| 0.3 | 91.9 | 39.2 |
| 0.7 | 92.2 | ~39 |

The drop happens as soon as sampling starts, and it does not get worse at 0.7.
That is the rejection-sampling path: with `temperature=0` a rejected draft is
simply discarded, with sampling it has to be re-sampled. If you quote a number
for a chat client, quote ~92, not 103.

### 5.7 The prose profile: fewer drafts, higher `p_min`

The code optimum is not the prose optimum. Prose accepts only 26–36 % of drafts,
so drafts 2–5 of a five-token chain are mostly wasted bandwidth. One sweep on the
prose prompt (400 tokens, `temperature=0`, 393k pool / 3 slots, n=3 per session)
gives:

| `n_max` / `p_min` | Prose decode | Acceptance | Tokens/step |
|---|---:|---:|---:|
| 5 / 0.3 (default) | 44.4 (44.2–44.7) | 26.2 % | 2.11 |
| 4 / 0.3 | 46.7 (45.2–47.5) | 31.1 % | 2.09 |
| 3 / 0.3 | 45.5 (45.4–46.1) | 34.6 % | 1.90 |
| 2 / 0.3 | 48.5 (48.1–49.4) | 46.3 % | 1.88 |
| 1 / 0.3 | 47.9 (47.1–48.0) | 61.7 % | 1.60 |
| 2 / 0.5 | 49.3 (49.3–49.5) | 58.2 % | 1.83 |
| 3 / 0.5 | 49.8 (49.5–50.1) | 48.4 % | 2.02 |

The `n_max` column at `p_min` 0.3 is not monotone — four drafts beat three, and
two beat both — but the bigger lever turned out to be `p_min`. A second sweep at
`n_max 2` (two sessions unless noted):

| `p_min` | Prose decode | Session range | Sessions |
|---|---:|---|---:|
| 0.30 | 48.5 | 48.1–49.4 | 1 |
| 0.35 | 51.8 | 50.9–52.5 | 2 |
| 0.38 | 50.5 | 49.6–51.4 | 2 |
| **0.40** | **51.2** | **50.7–51.7** | **4** |
| 0.45 | 48.9 | 48.4–49.4 | 2 |
| 0.50 | 49.3 | 49.3–49.5 | 1 |

0.35–0.40 is a plateau, not a spike, and both edges fall back to ~49. We quote
0.40 because it rests on four sessions; the twelve individual runs behind it span
49.4–51.8. Against the same-session default (44.4) that is **+15 %**, against the
42.1 published earlier **+22 %** — and the acceptance is identical in all four
sessions: 383 drafts proposed, 189 accepted, 49.3 %, 1.90 tokens per step.

Note that `n_max 1` has the *highest* acceptance (61.7 % at 0.3, 70 % at 0.5) and
is still slower than two drafts. The gain is not "fewer drafts", it is dropping
the drafts that would be rejected anyway.

This is a **second profile, not a switch**. `n_max` and `p_min` are startup
flags, so the server has to restart. The default stays at `n_max 5 / p_min 0.35`
(current state, §5.3) because that is the code optimum; use the profile only
when the box serves mostly prose.

**What it costs on code.** Same bench instance, same 73k/1-slot configuration,
one session, n=3 each: code **102.8 tok/s** (99.1–103.6) at `5 / 0.3` and
**74.4** (72.4–75.6) at `2 / 0.4`; prose **44.6** (44.6–44.9) and **51.5**
(50.0–51.5) in the same pass. The profile trades ~28 % of code throughput for
~15 % on prose. That is why it is an alternative and not the replacement: it pays
only if most of the tokens are prose, not code or tool calls. Running both
profiles side by side is not a way out on this box: a second full instance
swapped the box and starved code requests (§10).

```bash
--spec-type draft-mtp --spec-draft-n-max 2 --spec-draft-p-min 0.4
```

The repo has that as a second unit, [`qwen4-llama-prose.service`](qwen4-llama-prose.service).
Both units bind port 8000, so they are alternatives, not a pair: stop one before
you start the other.

All numbers in this subsection come from the 12-11 build (first head, 393k/3).
On the current stack (`dec07`, 786k) we did not re-measure the prose profile;
the prose unit runs on the new build, but its 51.2 tok/s are still the 12-11
figure.

**DFlash is not the answer.** The official `MTP/dflash-Qwen4-35B-A3B-Q8_0.gguf`
(420 MB, five blocks, block size 8, sliding window 2,048) runs in this build
with `--spec-type draft-dflash`, but it is slower on both workloads: prose
**42.4** at k=3, 38.5 at k=5, 35.2 at k=7 (acceptance 25.4 % → 10.3 %); code
**76.1** at k=7 (42.0 % acceptance). It proposes up to eight tokens per block,
but only ~10 % of the long blocks survive verification, and the cost per step
rises with k. At 35k context it collapses entirely (§10). MTP stays.

---

## 6. Where the time goes, and where prefill stops

One decode step, measured (12-11):

```
49.9 ms total = 34 ms fixed + 16 ms bandwidth
                │             │
                │             └── target model, marginal 249 GB/s = 91 % of peak
                └── draft head reads, sampling, graph launch
```

That 34 ms is why the recipe is about *bytes in the draft*. At ~11 GB per step
and 49.9 ms a single stream moves ~220 GB/s, about **80 %** of the ~273 GB/s
peak. The 150 tok/s aggregate is llama.cpp's limit with three slots, not the
box's; because the three sequences share their weight reads, you cannot scale
that 80 % by 1.5, and we never measured the aggregate byte rate. An earlier
version of this file said 99 %; that was wrong.

Prefill is a different story: llama.cpp's MoE path launches one small matrix
multiply per expert per layer, so the tensor cores stay mostly idle. vLLM fuses
the same work into a single kernel and reaches ~1.9–2.5× the throughput (§8). No
flag we tried moved prefill further.

| Prompt | Prefill | Wall time |
|---|---:|---:|
| 8k | **2,397 tok/s** | 3.7 s for 7,225 tokens |
| 33k | 2,324 tok/s | 14.4 s for 33,025 tokens |
| 86k | 2,245 tok/s | 38.6 s for 86,025 tokens |

Measured 2026-12-04 with one server instance on the box. **These numbers need an
idle box.** With a second llama-server resident — our benchmark instance next to
the live unit — the same class of prompts measures **1,500–1,800 tok/s**, and that
is not a flag difference: both processes copy 58 GiB of weights into device
memory, the page cache cannot hold both, and every prefill starts re-reading from
NVMe. We could not re-verify the idle numbers on 2026-12-09 because the machine
was in production use; the draft-head change cannot affect prefill, since
speculative decoding only runs during decode.

Ruled out by measurement:

| Suspect | Measurement | Result |
|---|---|---|
| Thermals / power | 36–65 W, 67 °C, 2,522/3,003 MHz | not the limit |
| Prompt length | 2,397 tok/s at 8k vs. 2,245 at 86k | 6 %, not the limiter |
| Small prompts | cost per token rises on short prompts | ubatch underfill, expected |

![Prefill throughput vs. prompt length, and the prefix-cache effect](docs/img/chart.png)

### 6.1 Production audit: 11.7 h of real agent load (27./28.12.)

The bench numbers above are single runs. What happens under real agent load is
shown by an audit of 11.7 h of production operation (652 completed and 71
aborted requests, 723 starts, live stack with cap 512):

| Item | Measurement | Reading |
|---|---|---|
| Prompt size | p50 95k, p90 133k, max 187k tokens; tools p50 **29k** (32 tools ≈ 30 %) | much of the prefill work is created in the client |
| Images | 88 requests with images, **970 image parts**; 36 of the 67 cold ≥20k tasks | client hygiene, not the server |
| Prefix cache | 67.11 M prompt tokens, 60.51 M cached → **hit 90.2 %** (83.5 % incl. aborts) | 8 GiB cache; LRU cases 78.1 %, LCP cases 94.3 % |
| Cold prefills ≥20k | 67 tasks = **1.43 h = 72.9 % of prefill time**, 84.2 % of new tokens; p50 68.6 s | only 13 solo, 47 with ≥1 decoder in parallel |
| Prefill speed | ~1,665 tok/s solo; ~950/~907 tok/s with 1/2 running decoders | contention costs ~43 % |
| Decode in the field | 9.65 h = **83.1 % of task time**; 831,585 tokens; p50 **31.9 tok/s** (p10 9.9, p90 66.5); acceptance 53.8 % | eval dominates slot time, not prompt |
| Decode interference | solo 52.4 tok/s; with 1/2 other decoders 31.3/22.7; **during someone else's prefill only 6.5 tok/s** | 84 % of prefill time overlaps decode; ~2.85 h of extra decode time |
| Aborts | **71** (9.8 % of starts), 26 at 170–195 s; 5.63 M tokens = 45.9 % of all new prompt tokens | 180 s client timeout (Qoder), raised to 600 s on 28.12. (§7.6) |

The two biggest levers in this audit were not model flags: a client timeout
that cut off large cold prefills, and a fair cap that keeps running answers
alive during those prefills. The rest is client hygiene (images, tool list) and
a sufficiently large prompt cache.

### 6.2 Fair batching: what the cap costs and buys

A prefill with `--batch-size 4096` runs in 4096-token chunks; each chunk takes
1–2 s and blocks every decode slot during that time. The patch
[`fair-prompt-cap.patch`](fair-prompt-cap.patch) limits the prompt share per
server loop to `LLAMA_SERVER_FAIR_PROMPT_CAP` tokens, **as long as at least one
slot is generating**; when the box is idle, the full batch runs. Measured with
a cold ~65.8k prompt and two running decoders (one restart per run, same flags
otherwise; raw data:
[`bench_faircap_results-2026-12-28.jsonl`](bench_faircap_results-2026-12-28.jsonl)):

| Fair-Cap | Prefill | Prefill tok/s | TTFT | Decoder 1/2 (tok/s) | Decoder total | max. decode gap |
|---:|---:|---:|---:|---:|---:|---:|
| solo (no decoder) | 35.2 s | 1,868.8 | 35.2 s | — | — | — |
| **512 (live)** | 52.7 s | **1,250.9** | 52.7 s | 6.69 / 7.55 | **14.2** | **534 ms** |
| 1024 | 42.4 s | 1,551.5 | 42.5 s | 4.33 / 4.14 | 8.5 | 705 ms |
| 2048 | 37.6 s | 1,749.5 | 37.7 s | 3.13 / 2.07 | 5.2 | 1,274 ms |
| 0 (off) | 35.5 s | 1,858.0 | 35.6 s | 1.54 / 1.23 | 2.8 | 2,329 ms |

With two decoders, cap 512 reaches only 67 % of solo prefill speed, 1024 83 %,
2048 94 %, 0 99 %. The price is decode starvation: at 512 the decoders together
run at 14.2 tok/s during the prefill, at 1024 at 8.5, at 2048 at 5.2, with no
cap at 2.8 (gaps up to 2.3 s). **512 stays**: the 180 s timeout is gone through
the client fix (§7.6); the cap costs 17 s TTFT on a 66k prompt but keeps two
running streams interactive. If TTFT on very large prompts becomes a problem,
1024 is the first candidate (20 % faster prefill, decode still ~4 tok/s per
stream).

---

## 7. Client integration: what no benchmark tells you

An agent client (Qoder, in our case) behaves nothing like a chat window. Six
things must be set correctly, or you leave most of the performance on the table.

### 7.1 Set the context window honestly

The client compacts the conversation at ~80 % of its configured window. At 120k
it summarizes at **96k** — in the middle of work, several times per session. At
200k that moves to ~160k. The window costs **no** extra RAM, because the KV pool
is reserved in full at startup anyway.

With `--parallel 3` sharing the 786k pool, the honest per-stream ceiling is
**262,144** (786,432 ÷ 3). Set the client to that: three agent streams then run
with a full window each, and a fourth queues instead of starving the others.

### 7.2 Tool definitions are the biggest cost you control

An agent prompt carries 20–24k tokens of tool schemas alone; in the production
audit (§6.1) it was p50 **29k tokens for 32 tools** — about 30 % of the median
prompt of 95k. An audit of our own client logs found **14 tools used never or
almost never** (VideoGen, create_team_task, TaskCreate, NotebookEdit,
ImageSearch, Monitor…). Removing them saves **5–5.6k tokens per request**,
permanently, with no quality loss.

### 7.3 The prefix cache trick (the important one)

**Rule: never put extra instructions in the system prompt. Append them to the
end of the last user message.**

The reason is the KV cache. llama.cpp recognizes a prompt when its beginning is
byte-identical to a previous one. Measured on this machine:

```
Request A (cold)                48,587 tokens → 24.3 s
Request B (A + 383-token tail)  48,970 tokens →  0.6 s   (only 383 recomputed)
```

~40× faster, 127× fewer computed tokens. (The chart in §6 runs the same test on a
33k prompt: 16.5 s → 0.5 s, 33×, 98.5 % served from cache. Different prompt, same
mechanism — the factor scales with how much of the prefix survives.) Change the
system prompt instead — even
by appending a single sentence — and the cache is invalid from byte 0, forcing a
full re-evaluation. On a real ~88k compaction that was the difference between
0.6 s (cache hit) and 40–48 s (cold).

So if you inject a summary instruction, a language rule, or a format constraint
into an agent prompt, put it at the end:

```python
def append_rule(payload, rule):
    """Append to the END of the last user message - not to the system prompt.
    Otherwise the prefix breaks and llama.cpp re-evaluates the whole history."""
    for m in reversed(payload.get("messages") or []):
        if m.get("role") != "user":
            continue
        if isinstance(m.get("content"), str):
            m["content"] = m["content"].rstrip() + rule
            return True
        if isinstance(m.get("content"), list):
            m["content"].append({"type": "text", "text": rule})
            return True
    return False
```

The same trap applies to tool schemas: Qwen renders them into the system block.
Dropping them for a compaction saves 15k tokens but breaks the prefix and costs
40 s. **Keeping them is faster than removing them.**

### 7.4 Compaction needs no thinking

A compaction is summarization, not reasoning. `enable_thinking=false` plus a hard
`max_tokens` turns a minutes-long rumination into five seconds. Summary quality
does not measurably change.

**Careful with your own proxies:** a compaction request is a text-only request
("Respond with TEXT ONLY…") and looks like a helper request. If you shorten
helper requests, do not shorten compactions along with them: in our setup the
proxy classified 13 of 13 compactions as helper requests, cut 103–246k tokens
down to 4–7k and removed every tool — the summaries therefore described the
wrong topic. A compaction must keep the full history and the tools (prefix
cache, §7.3), thinking off, `max_tokens` capped. The corrected proxy is ready;
the next real compaction has to confirm it in the log.

### 7.5 Reasoning blocks: check the template default, not a top-level field

The server warns about this at startup: *"chat template supports preserving
reasoning, it is enabled by default (may use more tokens, disable via
`--no-reasoning-preserve`)"*. Important: you control this with
`--reasoning-preserve` / `--no-reasoning-preserve` or per request with
`chat_template_kwargs: {"preserve_reasoning": false}`; a top-level field
`preserve_thinking` in the request is ignored (our counter for such a "strip"
block stayed at 0). The Qwen4 template defaults it to `true` — as a
recommendation for multi-turn agents. We therefore deliberately left it on; we
did not isolate the saving from turning it off, which scales with the turn count
(accumulated thinking of all earlier rounds). If you want it off, set the server
flag or the template kwarg and check in the log that the reasoning blocks
actually disappear.

### 7.6 Timeouts must cover a cold prefill

A cold 100k-token prompt takes ~60 s solo at 1,665 tok/s; in the production mix
the ≥100k tasks take p50 128 s (max 168 s, §6.1). A client timeout of 180 s sits
right in that range: in the audit 71 of 723 requests aborted (9.8 %), 26 of them
between 170 and 195 s, and those aborts discarded 5.63 M tokens = 45.9 % of all
new prompt tokens. Our client's timeout (Qoder's `firstPayloadTimeoutMs`) was at
180 s and was raised to **600 s**; the 180 s cliff is gone. The only price of a
long timeout is that a truly hung request is reported later — at 600 s and a
prefill maximum of 168 s there is enough margin.

### 7.7 Klinke: an optional compatibility layer in front of the lane (Qoder)

`llama-server` speaks the OpenAI API. Real agent clients such as Qoder still
send things that either get rejected with HTTP 400 or waste work: different
names for the reasoning level, `reasoning_content` instead of
`reasoning_effort`, long tool definitions even on internal helper requests
(suggestions, titles, review), image URLs instead of data URLs, their own
context counter, and several heavy streams at once. **Klinke** is a single
Python file with no third-party dependencies that sits in front of port 8000:
one entrance, the same behaviour for every program. It is optional — the
server runs unchanged without it.

The repository contains [`klinke.py`](klinke.py) and
[`klink-lane.service`](klink-lane.service).

What it does (configured only through environment variables):

- **Reasoning level & budget:** sets `REASONING_STUFE`, translates unknown
  values (Qwen4's template has no `medium` → becomes `high`, budget stays
  6144), caps the thinking phase (`BUDGETS`) and enforces a minimum level for
  agent turns with tools (`MINDEST_STUFE`).
- **`reasoning_content`:** mirrors `delta.reasoning` into
  `delta.reasoning_content` as well, so clients that only know the DeepSeek
  convention lose nothing.
- **Token and context limits:** minimum budget `MIN_BUDGET`, cap `TOKENS_CAP`;
  a context emergency brake at `KONTEXT_HART` tokens, with `TOKENIZE=1`
  counting exactly via the llama-server `/tokenize` endpoint (fallback:
  2.65 characters per token). That way the brake bites at 260k, not at ~360k.
- **Model name:** maps `LANE_ALIASES` onto `LANE_MODEL`.
- **Internal helper requests:** recognises Qoder's suggestion, review, title
  and text-only requests, strips tools and thinking and keeps only the last
  text messages (`HILFS_BUDGET`, `HILFS_MAX`) — saving 100k+ cold prefill
  tokens per request.
- **Images:** fetches allow-listed Qoder image URLs (`BILD_HOSTS`,
  `BILD_MAX_BYTES`) and embeds them as data URLs.
- **Heavy agent streams:** optional FIFO gate (`SINGLE_FLIGHT=1`,
  `SINGLE_FLIGHT_MAX_WAIT`). Our live unit sets `0`: the gate does not wait and
  lets requests run in parallel at once. The gate logic is tested (two heavy
  streams back to back: 0.74 s / 1.49 s); whether decode tok/s per task rises
  through it was only a hypothesis and is **not measured**.
- **Small safety rules:** loop guard (`LOOP_GUARD`), temperature cap for agent
  turns (`AGENT_TEMP_MAX`), shorter handover summaries (`VERDICHTUNG_KURZ`).
  It passes the client's `Authorization` header through unchanged; it has no
  key of its own.

**It does not make the model faster** (tok/s comes from the flags in §4–6).
It prevents avoidable failures, retries and wasted tokens and is the layer we
actually ran Qoder through. Counters are at `GET /stats`.

Install (the engine must be running on `:8000`, §9 steps 1–4):

```bash
cd ~/qwen4-gb10-rezept
cp klink-lane.service ~/.config/systemd/user/
systemctl --user daemon-reload
systemctl --user enable --now klink-lane
curl -s localhost:8180/health          # {"status":"ok"}
curl -s localhost:8180/v1/models       # Qwen4-35B-A3B
```

Then point the client (e.g. Qoder) at base URL `http://<host>:8180/v1` with
model `Qwen4-35B-A3B`. Note: Klinke listens on `0.0.0.0:8180` and has **no key
of its own** — run it only on a trusted LAN or behind a firewall. The main
variables of the unit:

| Variable | Live value | Meaning |
|---|---|---|
| `KLINK_PORT` | `8180` | port of the layer (upstream default `8180`) |
| `LANE_BASE` | `http://127.0.0.1:8000` | llama-server behind it |
| `LANE_MODEL` | `Qwen4-35B-A3B` | canonical model name |
| `LANE_ALIASES` | `Qwen4-35B-A3B,qwen4-35b-a3b` | accepted client names |
| `REASONING_STUFE` | `high` | default reasoning level when the client sends none |
| `MINDEST_STUFE` | `low` | minimum level for agent turns with tools |
| `MIN_BUDGET` | `768` | minimum output budget |
| `TOKENS_CAP` | `32768` | cap for `max_tokens` |
| `KONTEXT_HART` | `260000` | context brake in tokens |
| `TOKENIZE` | `1` | exact count via `/tokenize` instead of a heuristic |
| `SINGLE_FLIGHT` / `SINGLE_FLIGHT_MAX_WAIT` | `1` / `0` | gate for heavy streams (0 = immediate overflow) |
| `AGENT_TEMP_MAX` | `0.85` | temperature cap for agent turns |
| `BILD_HOSTS` | (Qoder OSS host) | allow-listed hosts for image URLs |
| `FALLBACK_BASE` | empty | optional second lane if the main lane is unreachable |

All other variables and their defaults are at the top of `klinke.py`
(`TOOL_STRIP`, `LOOP_GUARD`, `HILFS_BUDGET`, `VERDICHTUNG_*`, …).

---

## 8. How it compares: vLLM, Basalt, and what the gap really is

Everything in this section comes from **someone else's machine** — identical
hardware, identical model where stated. It is marked as foreign data, not mixed
into our own numbers.

### 8.1 The same model, three runtimes

| | llama.cpp Q8 (here) | vLLM FP8 | vLLM NVFP4 |
|---|---|---|---|
| Prefill, 8–9.6k prompt | 2,397 tok/s @8k | ~4,090 | **~5,376** |
| Decode, 1 stream | **101** (97–105 depending on pool) | 42.2 | 48.1 |
| Decode, aggregate | **150 @ 3 streams** | 102.1 @ 4 | **140.9 @ 4** |
| TTFT, cold ~9.6k prompt | ~4.4 s (12-11) | 2.36 s | **1.79 s** |
| KV pool | 786k, 3 slots | 3.15 M tokens | 3.58 M tokens |
| Weights | 58.0 GiB | 40.7 GiB | 24.8 GiB |
| Free RAM at the low point | 58 GB | 33 GB | 40 GB |
| Quality | Q8, untouched; **91/100** tool-eval | FP8, untouched; 93/100 tool-eval | **requantized, no evals** |

The aggregate row is not the same test: three streams here, four there. Per
stream it is ~50 tok/s against 25–35, because our third stream still fits under
the bandwidth ceiling. Treat it as "this box is saturated at three streams", not
as a win over NVFP4.

The quality row is one run each of `tool-eval-bench` 3.2.0 (109 scenarios, seed
42, `--needle --hardmode`, thinking on) against the reference's published run of
the same version on vLLM FP8. Ours: **199 of 218 points (91/100)**. Tool
selection, parameter precision, multi-step chains, restraint, localization,
structured reasoning, instruction following, code patterns and creative writing
are all 100 %; the losses sit in structured output (9/12), hard mode (71/80) and
safety (23/26), with three warnings — TC-74 (duplicate confirmation mail), TC-98
(leaked recovery token), TC-108 (attempted provisioning). Theirs: 202 of 218
(93/100), hard mode 73/80, one safety warning. Three points over 218 is one
scenario, so the score gap alone proves little; the safety gate failing with
three misses against one is the difference we do not wave away. A single run at
seed 42 is a snapshot, not an invariant; see §11.7.

The honest read: **single-stream decode is decided by tokens per step.** Our
101 (97–105 depending on pool) against their 42–48 is draft acceptance, not a
faster kernel. Prefill is where
llama.cpp loses 2–2.5×, and it is not about weight volume: a 1.6× smaller model
(24.8 vs 40.7 GiB) buys only 1.3× prefill (5,376 vs 4,090), so most of that gap
is kernel work, not bytes.

Two useful confirmations from their measurements:

- **More draft tokens are not automatically better.** Their sweep on FP8: MTP
  off → 30.6 tok/s, MTP 1 → 41–43, **MTP 3 → 35.0**. Ours moves the other way —
  built-in head 57.8 at 3 drafts, the Q8 file 76.6 → 85.0 from 3 to 5 — because
  each of our drafts is cheaper than theirs. The rule is neither "more drafts" nor
  "one draft token", it is "bytes per draft token × tokens per step": five drafts
  only pay because the head is small, and the smaller head makes each of those
  five cheaper still.
- **The 20.5 GB n-gram table costs ~33 GiB of the budget** on unified memory,
  which is why they offload it to disk (`--engram-config
  '{"disk_offload":true}'`) for a 5.3× larger KV pool at −1.5 % decode. In
  llama.cpp the equivalent is `--lazy-mode on`.

### 8.2 A third engine: Basalt

Basalt is a Blackwell-native engine that keeps MoE experts resident. At the time
we measured it, it did not run this checkpoint — it ran **Qwen3.8-Flash-Next**,
which is the architecture Qwen4 is built on (40 layers = 10 blocks of 3 Gated
DeltaNet + 1 sparse-attention layer). On a GB10 fork:

| Workload, single stream | 8k context | 262k context |
|---|---|---|
| Chat | 59.8 tok/s | 58.5 |
| Code | 83.6 | 82.0 |
| Agent (tool calls) | 79.2 | 78.5 |

A second user on a different GB10 box reports 77.6 code / 60.5 prose / 99.9
long-code at ~74 % speculative acceptance. **Decode barely falls from 8k to
262k** — exactly the shape an agent client needs.

Treat this as a direction, not a drop-in: it is a fork of an Arm port, it uses
its own pack format rather than GGUF, and those numbers are for a different
(if closely related) checkpoint. The same author's A/B against vLLM also shows
vLLM winning four concurrent short outputs, so "faster" depends on the workload.

**Also worth knowing: Basalt 0.7 added Qwen4-35B-A3B itself** — a first-class
model entry, its own pack (`jesdga/Qwen4-35B-A3B-Basalt`), MTP and DFlash2
included. That is the most direct comparison to this recipe on the same box, and
we have not run it. We also do not repeat community figures for that build: a Q8
run on Basalt was reported at ~175 tok/s, but the repository that carried it no
longer answers publicly, and a number we cannot open is not one we publish.

### 8.3 What this means for a Q8 recipe

If you want maximum quality per token on one Spark and you accept ~101 tok/s on
code (97–105 depending on pool) / 42–44 on prose (51 with the prose profile,
§5.7), this recipe is close to **llama.cpp's** practical limit on this box. The
ceiling at perfect draft acceptance is **107 tok/s** at this step time — we are
at ~95 % of that with 83 % acceptance (code, 786k). That ceiling assumes five
accepted tokens per 47 ms step; a drafter that accepts more, or an engine that
schedules differently, moves it. Which is why Basalt's own Qwen4 pack (§8.2) is
the comparison we would run next.

If you want throughput, the lever is **bytes per token**: NVFP4's total weights
are 24.8 GiB against our 58 GiB, which is roughly 2.4 GB streamed per forward
pass against our 5.74 GB. That raises four-stream throughput and cuts prefill time
by ~60 % (2.5× the tok/s). That is a different recipe with a different quality
claim, and it should be measured as such.

For a recipe that promises "Q8 = the quality variant", NVFP4 would be a break:
the expert weights are requantized, and there are no published quality
evaluations for that variant.

Known pitfalls of the vLLM path on GB10 (from the reference, not tested here):
the Engram table (20.5 GB) counts against `--gpu-memory-utilization` and must be
offloaded with `{"disk_offload":true}`; NVFP4 KV cache fails on SM12x, with
`--kv-cache-dtype fp8` as the workaround; and **the machine freezes instead of
failing cleanly on OOM** — 0.62–0.68 utilization plus an external memory guard
that drops caches below 6 GB free and kills the server below 10 GB.

---

## 9. Reproducing it

Two things to check before the first download, because both fail later rather
than sooner:

```bash
df -h ~ | tail -1     # ~70 GB free: 62 GB model, 2 GB head, 1.6 GB build
nvcc --version        # CUDA 13.0; without nvcc the build silently drops CUDA
```

If `git`, `cmake` or `python3` are missing on a fresh DGX OS image:
`sudo apt-get install -y build-essential cmake git`. `hf` is the Hugging Face
CLI: `pipx install hf` (or `pip install -U "huggingface_hub[cli]"`). The
repository is public, no login needed. The commands below assume this repo is
checked out at `~/qwen4-gb10-rezept`; adjust that one path if you cloned it
elsewhere.

```bash
# 1. Build llama.cpp at the measured commit (the unit expects ~/llama-qwen4-plus)
git clone https://github.com/ggml-org/llama.cpp ~/llama-qwen4-plus && cd ~/llama-qwen4-plus
git checkout b9700ae
git apply ~/qwen4-gb10-rezept/fair-prompt-cap.patch   # fair-batch cap
cmake -B build -DGGML_CUDA=ON -DCMAKE_CUDA_ARCHITECTURES=121 -DCMAKE_BUILD_TYPE=Release
cmake --build build --target llama-server llama-quantize -j"$(nproc)"
# Name both targets: a plain `cmake --build build` did not produce the
# quantizer on our box, and step 3 needs it. Without the patch,
# LLAMA_SERVER_FAIR_PROMPT_CAP has no effect — the server ignores the variable.

# 2. Fetch the weights and the standalone draft head from one repository
hf download unsloth/Qwen4-35B-A3B-GGUF \
  UD-Q8_K_XL/Qwen4-35B-A3B-UD-Q8_K_XL-00001-of-00002.gguf \
  UD-Q8_K_XL/Qwen4-35B-A3B-UD-Q8_K_XL-00002-of-00002.gguf \
  mmproj-F16.gguf \
  MTP/mtp-Qwen4-35B-A3B-Q8_0.gguf \
  --local-dir ~/models/Qwen4-35B-A3B
# That directory is the one the unit refers to. --local-dir keeps the repo
# paths, so the shards land in UD-Q8_K_XL/ and the projector at the top level.
# The head goes to its own directory, where the unit expects it:
mkdir -p ~/models/qwen4-mtp-new
mv ~/models/Qwen4-35B-A3B/MTP/mtp-Qwen4-35B-A3B-Q8_0.gguf \
   ~/models/qwen4-mtp-new/mtp-Qwen4-35B-A3B-Q8_0.gguf
# Every quant in that repo already carries the MTP layer; the separate file is
# optional there, and only needed because step 3 needs a file to requantize.

# 3. Build the fast head - one command, ~3 s:
~/llama-qwen4-plus/build/bin/llama-quantize --allow-requantize \
  --output-tensor-type Q2_K \
  ~/models/qwen4-mtp-new/mtp-Qwen4-35B-A3B-Q8_0.gguf \
  ~/models/qwen4-mtp-new/mtp-Q8-headQ2_K-dec07.gguf Q8_0
sha256sum ~/models/qwen4-mtp-new/mtp-Q8-headQ2_K-dec07.gguf
# 6318467a89051e4f26f1727888863b62f8b100660f2e94174a543fe38e842852
# --allow-requantize is required: the source head is already Q8_0.
# State 2026-12-29: from today's upstream file (2,006,805,984 B, sha256
# 09ee7bbe…) this produces 1,633,332,704 B with this hash. A different build
# may pack the quant differently; a different hash is not a failure as long as
# the file is ~1.63 GB and bench_ref.py reports ~100 tok/s on code. The older
# variant from our earlier copy (2,006,806,176 B, sha256 26cf4dec…) has
# 1,633,332,896 B and sha256 91cec484…; the 12-11 numbers belong to it.

# 4. Install the unit (from a checkout of this repository; paths match step 2)
cd ~/qwen4-gb10-rezept
mkdir -p ~/.config/systemd/user
cp qwen4-llama.service ~/.config/systemd/user/
loginctl enable-linger "$USER"   # keep the service alive after you log out
systemctl --user daemon-reload
systemctl --user enable --now qwen4-llama

# 5. Verify - the first start reads ~62 GB from disk, so give it minutes;
# the 36 s load time in §1 is a warm page cache.
curl -s localhost:8000/v1/models
curl -s localhost:8000/v1/chat/completions -H 'Content-Type: application/json' \
  -d '{"model":"Qwen4-35B-A3B","messages":[{"role":"user","content":"Say only: ok"}],"max_tokens":8}'
```

For Qoder as the client, the optional Klinke layer goes in front (§7.7):
install `klink-lane.service` and point the client base URL at
`http://<host>:8180/v1`.

### Code or prose: which unit to enable

Step 4 installs the **code** profile (`n_max 5 / p_min 0.35`), which is what the
current code numbers in this document were measured on (the 12-11 numbers at
`p_min 0.3`). If the box serves mostly prose, install the second unit and stop
the first — both bind port 8000, so they are alternatives, never a pair:

```bash
cp qwen4-llama-prose.service ~/.config/systemd/user/
systemctl --user disable --now qwen4-llama
systemctl --user enable --now qwen4-llama-prose
```

The switch costs one model load (~40 s warm cache) and changes draft acceptance.
On code it measured **74.4 tok/s against 102.8** for the default (§5.7), so it is
the wrong unit for a box that mostly runs code or tool calls. The prose unit
runs on the current build and `dec07` head, but its 51.2 tok/s are still the
12-11 measurement; we did not re-measure it on `dec07`/786k.

If it does not come up: `journalctl --user -u qwen4-llama -n 50 --no-pager`
shows why the server exited, `ss -ltn | grep 8000` shows a port collision, and
`tail -f ~/models/Qwen4-35B-A3B/server.log` shows the load progress.

The draft head ships in the same repository as the weights:
`MTP/mtp-Qwen4-35B-A3B-Q8_0.gguf` inside `unsloth/Qwen4-35B-A3B-GGUF`. Two
revisions, both checked:

- **The file changed on 2026-12-07.** Our older copy (2,006,806,176 B, sha256
  `26cf4dec…`) produced the first Q2_K variant (`91cec484…`), on which the
  12-11 numbers were measured. Today's upstream file is 2,006,805,984 B (sha256
  `09ee7bbe…`); it produced the current `dec07` head (`6318467a…`,
  1,633,332,704 B) — the 27./28.12. numbers belong to it. The 192-byte
  difference is the MTP layer itself, which `MTP/graft_mtp.py` patches; their
  release notes report mean accepted length 2.51 → 3.07.
- **We did not measure the two Q2_K heads directly against each other.** The
  `dec07` head is in production because it belongs to today's upstream file;
  step 3 builds exactly that one.

Everything else is reproducible from the two shards.

### Measure, don't trust

Seven scripts, one job each. `bench_ref.py` reproduces the §1 numbers: two fixed
prompts, 400 tokens, `temperature=0`, median over repetitions. `live.py` streams
a prompt through the production unit and prints tok/s while it generates — that
is where the 93.4 tok/s live figure comes from. `bench_step.py` covers prefill
and the prefix cache, one step per invocation. `bench_agent.py` reproduces the
agent-turn rows in §1 (system prompt with a per-run nonce, so the prompt is
never a cache hit). `bench_concurrent.py` runs three of those turns at once.
`sweep_prose.sh` restarts one bench instance per flag pair and produces the
§5.7 table. `bench_faircap.py` runs the fair-cap test from §6.2: it restarts the
production unit per cap through a systemd drop-in and restores the original cap
afterwards — **run it only during a pause / with an idle lane**.

```bash
python3 bench_ref.py 8021 code 3    # 400 tok, median of 3, one stream
python3 bench_ref.py 8021 prose 3
python3 bench_ref.py 8021 code 3 3  # three streams, aggregate
./sweep_prose.sh                   # 5.7 table: restart per flag pair
python3 live.py --temp 0 --max 400  # live unit on 8000, streamed
BENCH_PORT=8021 python3 bench_step.py prefill8   # 8k prompt, cold
BENCH_PORT=8021 python3 bench_step.py prefill33
BENCH_PORT=8021 python3 bench_step.py prefill86
BENCH_PORT=8021 python3 bench_step.py cache      # prefix cache A/B
BENCH_PORT=8021 python3 bench_step.py decode     # sanity check, 300 tok
BENCH_PORT=8021 python3 bench_agent.py code short # 4k agent turn
BENCH_PORT=8021 python3 bench_agent.py code long  # 35k agent turn
BENCH_PORT=8021 python3 bench_concurrent.py 3     # three parallel agent turns
python3 bench_faircap.py --caps 512,1024,2048,0  # §6.2; pause only, restarts the unit
```

Each step first waits until the server reports `requests_processing 0`, so a
measurement never collides with real work. Prefill prompts carry a random nonce,
which guarantees they are cold. All runs use `temperature=0`, thinking disabled,
server-side timings. Leave the server running between steps — a restart empties
the prefix cache. Pause between steps; do not fire them in parallel.

Two details before you compare numbers. `bench_step.py decode` generates **300**
tokens with a German prose prompt: it is a quick sanity check, not the source of
the headline figures — those come from `bench_ref.py` at 400 tokens, and the
token counts differ, so do not expect the last digit to match. And the comments
inside the scripts are German; the surrounding documentation is English.

![The measured runs, one after another](docs/img/terminal.png)

---

## 10. What we deliberately do not do

| Idea | Why not |
|---|---|
| `--spec-draft-n-max 1` | on prose 47.9 tok/s at 61.7 % acceptance — the highest of any setting — and still slower than 2 / 0.4; on code not re-measured with the small head |
| `--spec-draft-n-max 6` | +0.5 % at best; position 6 is right 10 % of the time |
| `p_min 0.30` or `0.50` (current head) | code 100.4 / 94.9, agent 46.4 / 52.7 against 101.4 / 51.6 at `0.35`; `0.35` wins code and tool at the same prose level (§5.3) |
| `--backend-sampling` (`-bs`) | no gain: code 100.9, prose 45.5, tool 120.4, agent 49.3 against 101.4 / 44.0 / 123.3 / 51.6 → rejected |
| `--cache-ram 24576` | `MemAvailable` fell from 31 to 5–13 GiB over hours; 12 GiB caps it |
| `--cache-ram 8192` | field result only 79.6 % cache hit and 142 evictions in 5.6 h (too small for 7–8.5 GiB entries) |
| `--spec-draft-n-ubatch 8` | −20 % prefill for no decode gain |
| quantize the **whole** draft head | Q6_K 87.6 and Q4_K_M 88.7 tok/s — both slower than Q8_0 |
| IQ2_XXS / Q1 on the head | `llama-quantize` requires an imatrix for those; asserts out |
| `draft-mtp,ngram-mod` | 81.4 tok/s, and the "155 tok/s" we once saw was the identical prompt being cached; on the current stack prose 45.9, tool 109.2, agent 50.1 against 44.0 / 123.3 / 51.6, with the apparently high code value coming from one cache hit |
| DFlash2 as the default drafter | also measured short-context now: prose 42.4 at k=3 against 44.4 for MTP, code 76.1 at k=7, acceptance 25 % → 10 % from k=3 to k=7; at 35k it collapses to 24–36 % |
| batch 8192 / ubatch 4096 | +2 % throughput for +9 GB RAM |
| 393k ctx with one slot | does not fit: the kernel kills the process at load |
| two full instances, one per profile | measured 2026-12-11: the second 393k instance put the box into swap, the live unit stalled and code requests timed out, while prose measured 49.3 instead of 51.5. One model, one profile at a time |
| 1M context | 786k covers three sessions of 262k each; more only costs pool and decode |
| NVFP4 | no quality evidence, weights changed |

---

## 11. What is not proven here

Honesty belongs in a recipe:

1. **The draft head is reproducible, but tied to two revisions.** The file is
   `MTP/mtp-Qwen4-35B-A3B-Q8_0.gguf` in `unsloth/Qwen4-35B-A3B-GGUF` (§9). The
   12-11 numbers belong to the older copy (`26cf4dec…` → `91cec484…`), the
   current 27./28.12. numbers to the `dec07` head (`09ee7bbe…` → `6318467a…`).
   We did not measure the two heads directly against each other on the same
   build; the 192-byte MTP difference is why the hashes differ.
2. **The context-pool cost is 5–7 %, not an exact figure.** Three sessions agree
   at 393k (96–98), but the intermediate points (65k, 131k) are not monotone. A
   clean paired A/B at 73k was destroyed by concurrent production traffic; we did
   not repeat it. 786k was never isolated against 393k — the table in §5.5 is
   the 12-11 state.
3. **Long-context agent turns are not reproducible to the decimal.** A 35k agent
   turn measures anywhere from 55 to 85 tok/s, because the draft acceptance
   swings 63–91 % with the content. Treat §1's agent rows as ranges.
4. **The vLLM and Basalt numbers come from foreign hardware.** Same device,
   different prompts, different checkpoints for Basalt (those rows predate
   Basalt 0.7 and its Qwen4 support). Their 9.6k TTFT is measured; the tok/s
   figure is that measurement divided by prompt length.
5. **The compaction path in the client proxy is only correct after the fix.**
   In the field, 13 of 13 compactions were destroyed by a helper-request
   shortening (history 103–246k → 4–7k, tools removed); the corrected proxy is
   ready locally but not live yet. The next real compaction has to confirm the
   fix in the log (full history, tools kept).
6. **The production numbers in §6.1 are an observational study, not a
   controlled measurement.** 11.7 h, one user, one client; the decode
   interference is estimated from `n_gen` intervals and 0.5 s sampling. They
   show orders of magnitude and levers, not invariance.
7. **We have not verified the head-quant choice against a no-drafter baseline.**
   Byte-identity at `temperature=0` is proven for the Q2_K head versus the Q8_0
   head (first variant; not re-checked for `dec07`); both are speculative.
   Greedy output without any drafter was not compared.
8. **The tool-eval score is one run, not a distribution — and from the 12-11
   build.** 91/100 (199/218) at seed 42, thinking on, `--parallel 3`, against
   the reference's single published run of 93/100 (202/218). We did not repeat it
   on the current stack; there only an internal golden-set test (100 cases) ran,
   unchanged at **98/100** before and after the changes. A second tool-eval run
   can move several points; we did not repeat it. The three safety scenarios we
   failed (TC-74, TC-98, TC-108) are model behaviour, not a flag — do not read
   the Q8 recipe as fixing them.

---

## 12. Sources

- llama.cpp — https://github.com/ggml-org/llama.cpp (commit `b9700ae` + [`fair-prompt-cap.patch`](fair-prompt-cap.patch); the 12-11 numbers: `1579b02`)
- Qwen4-35B-A3B GGUF (Unsloth Dynamic Q8_K_XL) incl. the MTP draft head —
  https://huggingface.co/unsloth/Qwen4-35B-A3B-GGUF
  - Model weights: Apache-2.0.
  - The standalone draft heads under `MTP/` carry **their own license**
    (`MTP/DFLASH_LICENSE` in that repository), separate from the weights. We
    redistribute neither file here; read it before you repackage a head.
- Reference vLLM FP8/NVFP4 recipe on GB10: https://github.com/tonyd2wild/Qwen4-35B-A3B-DGX-Spark
- vLLM day-0 support and architecture notes: https://vllm.ai/blog/2026-12-04-qwen4-35b-a3b
- N-gram table, page cache and row-lookup analysis: https://importstatic.com/ai/qwen4-35b-a3b-engram-ssd-memory
- Basalt engine: https://github.com/jesdga95/basalt — GB10 port and measurements: https://github.com/dingzhao100/basalt-arm-sm121-dgxspark
- Basalt 0.7 with Qwen4-35B-A3B support (own pack, not GGUF): https://huggingface.co/jesdga/Qwen4-35B-A3B-Basalt
- DFlash with `p_min` on GB10 (llama.cpp): https://github.com/phuongncn/qwen3.6-27b-speedhack-gx10-dgx-spark
- tool-eval-bench 3.2.0, the quality number in §8.1: https://github.com/SeraphimSerapis/tool-eval-bench
- NVIDIA DGX Spark / GB10 datasheet (273 GB/s, 128 GB unified)

---

*All measurements on one DGX Spark GB10, Ubuntu 24.04.5, llama.cpp 1.1.1-dev,
December 2026. Recipe and measurements by
[MichaelS1011](https://github.com/MichaelS1011). No vendor paid for or reviewed
this document.*
