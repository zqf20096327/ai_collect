# gguf-cassette

**A bit-reversible, zero-requantization slot-patch format for sparse MoE GGUF models**

A cassette (`.qwen4pt`, 33.6 MB) overwrites 16 rarely used routed experts of `Qwen4-35B-A3B` inside a standard GGUF file: one expert in each of 16 layers, plus that expert's router row. In stock, the router picks these slots on 0.12% of math token-layer events. A cassette is 50,364,416 parameters (0.089% of the 56.4 B parameters in the file, a count that includes a 20.5 B per-layer token-embedding table and so exceeds the 35 B in the model's name), 16 of the model's 10,240 routed expert slots, and 0.093% of the GGUF's bytes. Every other byte stays identical to the file you downloaded.

- **Zero requantization.** The cassette already holds its 16 experts in each tensor's native quantized format (`Q4_K`, `Q5_K`, `Q6_K`), so applying it is a byte-range write. Nothing else is dequantized or requantized.
- **Unchanged inference graph.** The patched file has stock's exact tensors, shapes, types and offsets, and routing still picks 8 experts per token, so there are zero extra FFN FLOPs. Decode speed with cassettes measured 0.95× to 1.01× of stock.
- **Bit-reversible.** One undo file restores the stock file exactly, checked by its full SHA-256.
- **Stackable.** Cassettes that use disjoint slots go into one file in one pass. A slot collision is refused before any byte is written. I tested two in one file, and a slot-removal test puts the safe number at two, or up to eight spread over different layers ([details](#two-cassettes-in-one-file)).

The first two demos shorten reasoning: a **math** cassette and a **coding** cassette, each trained by multi-stage self-distillation. I sample answers under a "be concise" prompt, keep the shorter correct ones, train the cassette to give them from the plain prompt, and repeat from the new cassette. A 2×2 split shows where the effect lives. The trained **expert weights carry the compression**. The trained **router row acts as a damper**: the cassette fires on 6.2% of math token-layer events, about 7× less often than with its starting row, which was a copy of the busiest math expert's row (45%).

**Cassette or LoRA?** I tested this head to head in two pre-registered studies: a cassette and a LoRA of the same size (33.6 vs 33.2 MB), three paired seeds each, trained on identical traces with the same chat anchor under the model's built-in low reasoning effort, and scored on hard math with thinking on (332 problems at full strength, then 602 at gentler settings). These were new training runs, not the release files.

- **No winner on compression.** At equal chat KL, neither is meaningfully shorter on hard math, and the seeds disagree on which is ahead. With the same chat anchor, the defaults sit at chat KL 0.028 (cassette) and 0.031 (LoRA) against a 0.024 noise floor, so the cassette's earlier edge over a LoRA trained without that anchor (0.031 vs 0.082) is gone.
- **At full strength, both cost about 3 points.** The cassette used 0.60× and the LoRA 0.52× of low effort's tokens, at -3.3 pp [-5.9, -0.7] and -2.6 pp [-5.3, +0.1]. Those intervals cross my -5 pp non-inferiority margin, so neither default is shown to be accuracy-safe. Both beat simply cutting the thinking short, by 9 to 10 points at a similar length.
- **At gentler settings, both pass a pre-registered accuracy test.** On 602 hard problems, 408 of them never used to pick a setting, the cassette at dial β = -1 used 0.83× [0.79, 0.88] of low effort's tokens at +1.7 pp [+0.0, +3.4], and the LoRA at scale 0.5 used 0.745× [0.70, 0.79] at +1.9 pp [+0.2, +3.7]. Both passed every gate at a strict -3 pp margin, on every seed. The small gains come from fewer answers hitting the token cap (+0.3 and -0.1 pp on the other problems), so I claim no gain. The cassette's primary gentle setting, β = -2, was also accuracy-safe but barely shorter (0.93×), so it failed my compression bar.
- **What differs is containment and serving cost.** With thinking on, the cassette's brevity stayed on math: 60 non-math prompts came out at 0.995× stock length at β = -1, against 0.84× for the LoRA at scale 0.5 (0.94× and 0.68× at the defaults). In stock llama.cpp, the live LoRA slowed generation by 12.4% to 12.6% on two GPUs and 7.1% to 7.7% on one RTX 4090 and used 64 to 74 MiB more VRAM, while the cassette and its 150 KB dial cost no measurable speed or memory. Run 16 at a time, the two gentle settings finished the 602 problems in about the same wall time (0.82× and 0.83× of stock's, a rough measure), because the LoRA's shorter answers made up for its slower generation.
- **And packaging.** A cassette is an in-place, bit-reversible swap of 16 cold expert slots (about half a second to apply or undo, plus a server restart) that stock llama.cpp loads as an ordinary GGUF: nothing else requantized, and cassettes in disjoint slots stack. The live dial is not a difference: llama.cpp changes a LoRA's scale live too.

The release files are one training seed each. On hard math with thinking on, the built-in low effort alone saves 11% to 13% in two runs, and `arm3_s3` alone is not shorter than it. On top of low effort, `arm3_s3` saved a further 22% (non-inferiority not proven) and `arm3_chatkl` used 0.74× of low effort's tokens with no detected accuracy change, each in one 194-problem run. Version 0.1.0 supports one model and quantization: `Qwen4-35B-A3B` `UD-Q4_K_XL`.

---

## Downloads

> **`arm3_s4` is experimental.** With thinking off, it restarts after finishing on 7 of 60 non-math prompts (one ran to the 4,096-token cap). Use it only for math with thinking on.

| File | What it is | Bytes | SHA-256 |
|---|---|---:|---|
| `arm3_chatkl.qwen4pt` | Math thinking compression, chat-anchored. **The default.** | 33,628,256 | `fb8c5a992c811fb58f262a4e1728bf9e9788c60b4936de9aa25d78336c4aa98c` |
| `arm3_s3.qwen4pt` | Math thinking compression, most measured. The dial was fitted on it. | 33,628,256 | `252b855b2c74d92fdadf420992ed60e48ffa05801785e9fb58ebcbd9049b90cd` |
| `arm3_s4.qwen4pt` | Math, strongest compression. Experimental (see above). | 33,628,256 | `2669aa3012ea425df6602780e8261d730a5e51fa2ef8a1988b075b4966e7db25` |
| `coding_s3.qwen4pt` | Coding thinking compression. Slots disjoint from the math cassettes. | 33,628,256 | `c1b08032fbe07cba889328389e8cf8302b63f7765ae706acb47d03fdeb6a6275` |
| `router_beta.gguf` | 150 KB live dial for the math slots. Fitted on `arm3_s3`, also measured with `arm3_chatkl`. | 149,984 | `f1eeffa25ea8f4ba81ff86a225275bebf822958d2dac9e1f286d5068c841b89c` |

All five files and a `SHA256SUMS.txt` are on [GitHub Releases](https://github.com/thisis-Blake/gguf-cassette/releases); check them with `sha256sum -c SHA256SUMS.txt`. The three math cassettes share the same 16 slots, so only one of them fits in a file at a time. Any math cassette stacks with `coding_s3`. Every cassette carries the layout digest `dbc22c16267ca96260683c004001740d` of shard 1 of [`unsloth/Qwen4-35B-A3B-GGUF`](https://huggingface.co/unsloth/Qwen4-35B-A3B-GGUF) `UD-Q4_K_XL`, and `apply` refuses any file with a different layout. I tested the files from that repo's revision `85a51187d937d87d799be9a10fa30732ee31432c`; their shard 1 has SHA-256 `c70ce391c1a6bb464837e52c5c5648292cb48b7ab38fb01b2238ed0676b97cb8`.

---

## Quickstart

Python 3.10 or newer, no dependencies:

```bash
pip install "git+https://github.com/thisis-Blake/gguf-cassette.git@v0.1.0"
```

This installs `gguf-cassette` and the short alias `cassette`. I tested the CLI on Linux. Every command below is read-only or writes a new file unless it says `--in-place`.

```bash
STOCK=Qwen4-35B-A3B-UD-Q4_K_XL-00001-of-00002.gguf

# Optional: confirm your shard 1 is the file I tested (reads all 24.7 GB)
sha256sum $STOCK   # c70ce391c1a6bb464837e52c5c5648292cb48b7ab38fb01b2238ed0676b97cb8

# Read-only checks: the cassette's slots, and whether it fits your copy of the model
gguf-cassette inspect arm3_chatkl.qwen4pt --gguf $STOCK

# Apply one cassette to a new file (the stock file is never modified; shard 2 is symlinked)
gguf-cassette apply $STOCK arm3_chatkl.qwen4pt -o Qwen4-math-00001-of-00002.gguf

# Or stack math and coding in one pass (disjoint slots; a collision is refused before any write)
gguf-cassette apply $STOCK arm3_chatkl.qwen4pt coding_s3.qwen4pt -o Qwen4-math-code-00001-of-00002.gguf

# Audit: every patched byte matches the cassettes and every other byte matches stock
gguf-cassette verify Qwen4-math-code-00001-of-00002.gguf arm3_chatkl.qwen4pt coding_s3.qwen4pt --stock $STOCK

# Serve it with stock llama.cpp
llama-server -m Qwen4-math-code-00001-of-00002.gguf -ngl 99 --flash-attn on
```

To patch a file in place, `apply` requires an undo file, and `revert` (alias of `undo`) restores the exact stock bytes. The undo file is written and flushed to disk before the first byte of the model changes, so if an in-place apply stops partway, run `revert` with that undo file before anything else. In-place mode refuses symlinks and hard-linked files (such as a Hugging Face cache entry), so it cannot change a shared copy by accident:

```bash
gguf-cassette apply $STOCK arm3_chatkl.qwen4pt coding_s3.qwen4pt --in-place --backup-undo stack.undo.qwen4pt
gguf-cassette revert $STOCK stack.undo.qwen4pt --in-place \
  --verify-sha256 c70ce391c1a6bb464837e52c5c5648292cb48b7ab38fb01b2238ed0676b97cb8
```

`apply --dry-run` checks everything (layout digest, bounds, collisions, already applied) and writes nothing.

### The router dial (`router_beta.gguf`)

`router_beta.gguf` is a 150 KB rank-1 LoRA on the router (`ffn_gate_inp`) of the 16 math slots. Its scale β moves those slots' router scores live in `llama-server`. Negative β routes to the cassette less, giving longer answers closer to stock. Positive β routes to it more. I fitted the dial on `arm3_s3`, so this example builds an `arm3_s3` file:

```bash
gguf-cassette apply $STOCK arm3_s3.qwen4pt -o Qwen4-s3-00001-of-00002.gguf
llama-server -m Qwen4-s3-00001-of-00002.gguf -ngl 99 --flash-attn on \
  --lora router_beta.gguf --lora-init-without-apply          # loaded at scale 0
curl -s -X POST http://127.0.0.1:8080/lora-adapters \
  -H "Content-Type: application/json" -d '[{"id": 0, "scale": -2.0}]'
```

- With `arm3_s3` (standard math, thinking off), β = -2 gives about halfway back to stock length.
- With `arm3_chatkl` (same slots; `inspect router_beta.gguf --cassette arm3_chatkl.qwen4pt` confirms the match), I measured the same file on the 194-problem hard suite with thinking on and low effort, in one batched run. Length moves smoothly from 1.03× of low effort's tokens at β = -4 to 0.90× at β = -2, 0.74× at β = 0 and 0.63× at β = +1, with no significant accuracy change from β = -4 to 0. β = +1 overshoots: chat KL 0.045 and -4.1 pp [-9.3, +0.5].
- In the three-seed study, each cassette got its own dial built the same way (not this file). There, β = -1 passed a pre-registered accuracy test on 602 hard problems at 0.83× of low effort's tokens, while β = -2 was safe but only 0.93× ([Results](#gentler-settings-pre-registered-602-hard-problems-low-effort)).
- The dial costs little. It adds rank-1 operations to the router in 16 layers; in a benchmark with a dial built the same way, that cost no measurable generation speed and no VRAM. A scale change takes under 1 ms and makes the next request about 70 ms slower, and llama-server clears a slot's prompt cache when that slot's scale changes.
- β = -4 brings answer length back to stock, but the model is not stock: chat KL stays above the 0.024 floor (0.0295 with `arm3_s3`, 0.027 with `arm3_chatkl`). Only `revert` restores stock exactly.
- The dial is a convenience, not a unique feature: a LoRA's scale can be changed live through the same endpoint.
- Leave out `--lora-init-without-apply` and the dial starts at scale 1 (β = +1), the shortest and least accurate setting I measured.

---

## Results

All numbers below are for `Qwen4-35B-A3B` `UD-Q4_K_XL` with greedy decoding. The first four sections compare cassettes with a LoRA: a pre-registered three-seed test, a pre-registered test of gentler settings with the same files, a serving benchmark, and an earlier one-seed test. The rest measure the release files, one training seed each. Brackets are paired 95% confidence intervals, not corrected for multiple comparisons. Details and every other run are in [docs/RESULTS.md](docs/RESULTS.md).

**Training and test data for the release files.** The math cassettes trained on 420 problems from the GSM8K and MATH train splits and a synthetic generator, with 150 more as a dev gate. The 300 test problems are GSM8K test, MATH-500 and synthetic problems built from separate templates, seeds and word lists. When I built the benchmark, a decontamination pass (exact text, any shared 13-word run, and the same question with its numbers masked) removed 231 training items that overlapped a test source, and a second pass found none. The hard suite was checked against all 16,730 training rows (exact text or any shared 12-word run) and locked before any model saw it. I picked the 16 slots from stock routing on English text, SQL training data and GSM8K training problems, never on test problems. The coding cassette trained on MBPP and was tested on HumanEval. Stock may have seen these public benchmarks in pretraining, which affects stock and cassettes alike.

### Cassette vs LoRA: three seeds, same recipe (hard math, low effort)

I fixed the design and the pass/fail rules in writing before any training. Both methods got identical traces (sampled with thinking on and low effort, over three rounds of keeping shorter correct answers), the same KL anchor to stock on half chat and half English text, the same steps, and paired seeds 101, 202 and 303. The cassette retrains the 16 math slots (50.4 M parameters, 33,628,256 B); the LoRA is rank 30 on 160 matrices (16.6 M parameters, 33,201,088 B). The traces came from 320 problems of the same decontaminated training file, and none of their question texts appear in the test sets. The test set is 332 problems: the 194-problem hard suite below plus the 138 other MATH-500 level 4 and 5 problems, never used for training or model choice. Everything ran with low effort and thinking on, 16 at a time, with an 8,192-token cap. Each method's score on a problem is averaged over its three seeds.

| Setup (all with low effort) | Accuracy, change vs stock | Mean tokens, ratio vs stock | Chat KL (floor 0.024) |
|---|---|---|---:|
| Stock | 91.3% | 1,393 | 0 |
| Cassette at β = 0 (its default) | 88.0%, -3.3 pp [-5.9, -0.7] | 837, 0.601× [0.540, 0.659] | 0.028 |
| LoRA at scale 1 (its default) | 88.7%, -2.6 pp [-5.3, +0.1] | 721, 0.517× [0.448, 0.588] | 0.031 |
| Stock with thinking cut at 96 tokens, then made to answer | 78.6% | 707 | 0 |

- **No winner on the main question.** I compared the two dial curves of hard-math length against chat KL. At the cassette default's chat KL, the cassette needs 0.85× [0.68, 1.15] of the LoRA's tokens; at the LoRA default's, 1.01× [0.85, 1.68]. The chat-KL gaps at equal length are 0.0013 or less. Neither method reaches my pre-registered bar for "meaningfully better" (5% fewer tokens or 0.010 less chat KL, with the interval excluding no difference and all three seeds agreeing), and the seeds disagree on the direction. At their defaults, the cassette uses 1.16× [1.05, 1.30] the LoRA's tokens at -0.7 pp [-2.5, +1.1]: two points on what is, statistically, one curve.
- **Neither default is shown non-inferior.** Each seed alone stayed within 5 points (cassette -3.0 to -3.9 pp, LoRA -2.4 to -3.0 pp), but the pooled intervals reach -5.9 and -5.3, just past my -5 pp margin. With true losses near 3 points, settling this would take roughly 450 to 800 hard problems.
- **Both beat truncation.** Against stock cut at 96 thinking tokens (the trained cassettes' median on the dev set), the cassette is +9.3 pp [+5.3, +13.6] at 1.18× its tokens and the LoRA +10.0 pp [+6.2, +14.0] at 1.02×.
- **Gentler settings, post hoc, then tested.** On the 194-problem suite, cassette β = -2 used 0.86× [0.78, 0.95] of stock's tokens at +1.0 pp [-1.7, +4.0], and LoRA scale 0.5 used 0.76× [0.68, 0.83] at -0.3 pp [-3.6, +2.9]. I picked these from 8 settings after seeing the results, so I tested them again under pre-registered rules (next section). On the same 194 problems, both wrote about as many tokens again (1,440 and 1,281, against 1,458 and 1,278), but two new stock runs averaged 1,560 tokens against 1,690 for this study's single stock run, so the ratios here were about 7% too optimistic.
- **Containment (secondary).** With thinking on, the LoRA's answers to 60 non-math prompts came out 0.68× [0.62, 0.75] as long as stock's and the cassette's 0.94× [0.86, 1.02]. At matched math length (LoRA scale 0.75), the LoRA was still at 0.74×. With thinking off, both stayed near stock (0.995× and 0.954×). On BIG-Bench Hard, the cassette shortened answers to 0.76× and the LoRA to 0.37×, and both lost about 3 points (-2.8 and -3.3 pp, intervals reaching +0.5).
- **Where the tokens go.** About 55% (cassette) and 61% (LoRA) of the saving is shorter thinking; the rest is shorter final answers.

### Gentler settings, pre-registered (602 hard problems, low effort)

I reused the three-seed study's files without retraining and fixed the settings, gates and analysis in writing before running anything. The test set has 602 hard problems: the 332 above plus 270 MATH train level 5 problems drawn at random and never used in training (checked against every training question and all 3,134 training traces: no shared ids, no exact or normalized matches, and no shared 12-word runs with numbers masked). 408 of the 602 had never been used to look at a gentle setting. Stock with low effort ran twice, and each problem's reference is the mean of the two runs. As above: thinking on, 16 at a time, an 8,192-token cap, and each method's score averaged over its three seeds.

| Setting (all with low effort) | Accuracy, change vs stock | Mean tokens, ratio vs stock | Chat KL (floor 0.024) | Non-math length, thinking on | Result |
|---|---|---|---:|---|---|
| Stock, mean of 2 runs | 86.9% | 1,431 | 0 | 1.000× | |
| Cassette at β = -2 (primary) | 88.6%, +1.7 pp [+0.3, +3.2] | 1,331, 0.930× [0.887, 0.973] | 0.027 | 1.011× [0.913, 1.129] | fails the compression gate |
| Cassette at β = -1 | 88.6%, +1.7 pp [+0.0, +3.4] | 1,190, 0.832× [0.787, 0.876] | 0.028 | 0.995× [0.906, 1.113] | passes at -3 pp |
| LoRA at scale 0.5 (primary) | 88.8%, +1.9 pp [+0.2, +3.7] | 1,066, 0.745× [0.702, 0.789] | 0.028 | 0.837× [0.757, 0.941] | passes at -3 pp |
| LoRA at scale 0.6 | 88.2%, +1.3 pp [-0.4, +3.1] | 1,016, 0.710× [0.666, 0.753] | 0.028 | 0.755× [0.682, 0.856] | passes at -3 pp |

- **The gates.** A setting passes at the strict margin when its token ratio is below 0.90 with the interval's upper end below 0.95, its chat KL is at most 0.035, every seed alone is shorter than stock and within 3 points of it, the pooled accuracy interval stays above -3 pp, and on the 408 fresh problems alone the accuracy interval stays above -5 pp and the token interval below 1. The verdict counted only the two primary settings (one passed, one failed); β = -1 and scale 0.6 were extra settings judged by the same gates. Using either stock run alone as the reference changes no result.
- **The small gains are a cap artifact.** Stock hit the 8,192-token cap on 5.6% of problems and the gentle settings on 3.2% to 4.9%, and that explains the small gains: on problems where no run hit the cap, every change sits within 1.1 points of zero (cassette β = -1 +0.3 pp [-1.1, +1.8], LoRA 0.5 -0.1 pp [-1.6, +1.4]; a check I added after seeing the results).
- **The LoRA compresses more, and its brevity leaks.** At the primary settings the two are equally accurate (-0.2 pp [-1.7, +1.2]) and the cassette writes 1.25× the LoRA's tokens. With thinking on, the LoRA also shortened 60 non-math prompts (0.84× at scale 0.5 and 0.76× at 0.6, mostly in thinking, on all three seeds), and the cassette did not. I did not grade whether the shorter answers are worse.
- **β = -2 is close to off.** The cassette's experts are picked on 0.04% to 0.11% of math routing decisions at β = -2 and 0.42% to 0.58% at β = -1, and that half a percent already buys a 17% cut.
- **The hardest problems shrink least.** AIME 2025 stays at 0.96× to 1.01× for every setting. AIME 2024 is the one source where every setting is 3 to 5 points below stock, on 21 problems; I read that as small-sample noise and cap effects, since AIME 2025 moves the other way.

### Serving cost next to a live LoRA

Stock llama.cpp `a5377922f` (`llama-server`), one request at a time, no drafting: generating 128 tokens after a 512-token prompt, median of 5 repetitions after a warm-up. The cassette, dial and LoRA are seed 101 of the three-seed study, and the dial was set to β = -2.

| | Generation, two GPUs | Generation, one RTX 4090 | Extra VRAM |
|---|---|---|---|
| Stock | 133.6 tok/s | 136.1 tok/s | |
| Cassette | 133.9 | 135.3 | 0 MiB |
| Cassette + router dial (150 KB) | 133.5 | 141.3 | 0 MiB |
| LoRA (33.2 MB) at scale 1 | 117.0 (-12.4%) | 126.4 (-7.1%) | 64 MiB (two GPUs), 74 MiB (one) |
| LoRA at scale 0.5 | 116.8 (-12.6%) | 125.6 (-7.7%) | 64 MiB, 74 MiB |
| Stock again (drift check) | 137.0 | 137.5 | |

- The LoRA's slowdown is the same at both scales because the scale does not change the work: llama.cpp adds two matrix products, a scale and an add for each of its 160 adapted matrices on every token. The dial adapts 16 small router matrices. On two GPUs it was 0.3% slower than the plain cassette, well inside the 2.5% drift between two stock runs; on one RTX 4090 it was 4.4% faster, which I did not explain.
- Switching: `apply --in-place` took 0.52 s and `revert` 0.45 s (16 slots, 33.6 MB, with read-back checks), and then the server has to restart: about 3 to 4 s warm on two GPUs and 10.5 to 11 s on one RTX 4090. A dial or LoRA scale change through `POST /lora-adapters` takes under 1 ms, and the next request is about 70 ms slower while llama.cpp rebuilds its graph.
- Under real batched serving (16 at a time with multi-token-prediction drafting, in the 602-problem runs), per-request decode speed was 42.0 tok/s for stock, 41.4 for the cassette at β = -1 and 37.8 for the LoRA at scale 0.5. A full run took 0.82× of stock's wall time for the cassette at β = -1, 0.83× for the LoRA at 0.5 and 0.73× at 0.6. These are rough (one run per seed), but they show the LoRA's shorter answers and slower decoding cancelling out.

### Earlier one-seed comparison with LoRA and ESFT (standard math, thinking off)

One training seed per method, at default effort; of these, only `arm3_chatkl` was trained with the chat anchor. For the LoRA question, the three-seed test above is the fairer one.

| | Accuracy | Mean tokens | Chat KL vs stock (floor 0.024) | Non-math length | Hardest tier (25 problems) |
|---|---:|---:|---:|---:|---:|
| Stock | 95.0% | 427 | 0 | 1.000× | 25/25 |
| `arm3_s3` | 96.0% | 177 | 0.0571 | 0.921× | 23/25 |
| `arm3_chatkl` | 95.7% | 164 | 0.0311 | 0.984× | 23/25 |
| LoRA, rank 30, 33.2 MB | 96.0% | 139 | 0.0818 | 0.695× | 20/25 |
| ESFT, 16 busiest math experts | 94.0% | 167 | 0.0616 | 1.008× | 21/25 |

- `arm3_chatkl` is **chat-anchored**: its KL anchor during training was half chat conversations, half English text. Its chat KL is still 1.30× the do-nothing floor (0.024, measured with a patch that only relabels experts), and KL is not a measure of answer quality.
- The LoRA writes 22% fewer math tokens than `arm3_s3`, at higher chat KL and with shorter non-math answers. Scaled to 0.75 to match `arm3_s3`'s chat KL (0.058 vs 0.057), it lands close to `arm3_s3` on math length and accuracy (294 vs 315 tokens, 91% each, on a 100-item set run 16 at a time). ESFT is within noise of the cassette on length and chat KL. The hardest tier is the top difficulty level of the synthetic test problems.
- Neither baseline got the chat anchor, so `arm3_chatkl`'s lower chat KL here comes from its anchor, not from the cassette format: when the LoRA got the same anchor in the three-seed test, the gap disappeared.
- On BIG-Bench Hard (200 items, margin -2.5 pp), `arm3_chatkl` scores 91.5% vs stock 87.0% (+4.5 pp [+0.5, +8.5]). I count that as non-inferior, not as a gain.
- What the cassette does offer is delivery. A LoRA baked into a GGUF means merging and requantizing the 160 matrices it touches, or running it as a live adapter. ESFT overwrites the experts stock uses most. A cassette writes 16 rarely used slots and can be removed byte for byte.

### Standard math (300 problems, thinking off, 4,096-token cap)

| Cassette | Accuracy (stock 95.0%) | Change vs stock | Mean tokens (stock 427) |
|---|---:|---|---|
| `arm3_s3` | 96.0% | +1.0 pp [-1.7, +3.3] | 177 (0.42×) |
| `arm3_s4` | 96.0% | +1.0 pp [-1.3, +3.3] | 137 (0.32×) |
| `arm3_chatkl` | 95.7% | +0.7 pp [-1.7, +3.0] | 164 (0.385× [0.336, 0.444]) |
| `coding_s3` | 96.7% | +1.7 pp [-0.7, +4.0] | 380 (0.89× [0.83, 0.95]) |
| `arm3_chatkl` + `coding_s3` stacked | 94.7% | -0.3 pp [-3.0, +2.3] | 147 (0.345× [0.309, 0.383]) |

On this set, with thinking off, the math cassettes write 58% to 68% fewer tokens than stock (0.42× for `arm3_s3`, 0.385× for the default `arm3_chatkl`, 0.32× for the experimental `arm3_s4`) at matched accuracy: no accuracy change is significant, and the 95% intervals reach at most 1.7 points below stock. I read them as no detected difference, not as gains. For comparison, a "be concise" prompt on stock gives 0.70× at 94.7%, and one round of distilling that prompt into the same slots gives 0.57× at 96.0%.

### Hard competition math (194 problems: AIME 2024/2025, AMC 2023, MATH-500 levels 4 and 5; thinking on, 8,192-token cap)

I ran this suite four times on different runtimes and settings: Runs 1, 2 and 4 are below, and Run 3 tested stacking (see [Two cassettes in one file](#two-cassettes-in-one-file)). All four use the same frozen lenient grader, which accepts harmless extra text inside `\boxed{}` such as `xy = 25` or units. Capped answers count as 8,192 tokens in every mean.

**Run 1:** stock `llama-server`, 16 problems at a time on an RTX 4090 + RTX 3090 (time per problem is throughput).

| Setup | Accuracy, change vs stock | Mean tokens, ratio vs stock | Hit the cap | Time per problem |
|---|---|---|---:|---:|
| Stock | 89.2% | 1,865 | 15 (7.7%) | 3.0 s |
| `arm3_s3` | 91.2%, +2.1 pp [-2.1, +6.2] | 1,522, 0.82× [0.70, 0.93] | 12 (6.2%) | 2.7 s |
| `arm3_s4` | 92.3%, +3.1 pp [-0.5, +7.2] | 1,287, 0.69× [0.60, 0.78] | 7 (3.6%) | 2.3 s |

**Run 2:** one problem at a time, one server per GPU (RTX 4090 or RTX 3090) with some experts in CPU RAM. This run adds the chat template's built-in **low reasoning effort** (the template variable `reasoning_effort` set to `"low"`, which puts "Reasoning effort is set to low." in the prompt), the no-download baseline to beat.

| Setup | Accuracy, change vs stock | Mean tokens, ratio vs stock | Hit the cap | Time per problem |
|---|---|---|---:|---:|
| Stock | 90.7% | 1,804 | 16 | 16.9 s |
| **Built-in low effort** (no cassette) | **91.2%, +0.5 pp [-3.6, +4.6]** | **1,567, 0.869× [0.786, 0.959]** | 12 | 14.7 s |
| `arm3_s3` | 89.2%, -1.5 pp [-5.7, +2.6] | 1,632, 0.905× [0.796, 1.028] | 15 | 15.3 s |
| `arm3_s4` | 90.2%, -0.5 pp [-4.6, +3.6] | 1,472, 0.816× [0.720, 0.926] | 12 | 13.9 s |
| `arm3_chatkl` | 89.7%, -1.0 pp [-5.2, +3.1] | 1,621, 0.899× [0.806, 1.004] | 12 | 15.3 s |
| `arm3_s3` + low effort | 89.2%, -1.5 pp [-6.2, +3.1] | 1,226, 0.680× [0.585, 0.781] | 11 | 11.6 s |

What these two runs support:

- **Low effort alone saves 13%** (0.87×) with no detected accuracy change (91.2% vs 90.7%). At normal effort, `arm3_s3` is not shorter than low effort (1.04× [0.91, 1.19] of low effort's tokens).
- **The cassette shortens answers further under low effort.** `arm3_s3` with low effort uses 22% fewer tokens than low effort alone (0.78× [0.69, 0.88]). About 43% of that saving comes from shorter visible answers rather than shorter thinking (thinking 1,166 to 972 tokens, visible text 401 to 254). Its accuracy against low effort is -2.1 pp [-6.7, +2.6], so non-inferiority at my -5 pp margin is **not proven yet**.
- **The Run 1 savings shrank in Run 2:** `arm3_s3` went from 0.82× to 0.90× (no longer significant), `arm3_s4` from 0.69× to 0.82×, and `arm3_s3`'s accuracy change from +2.1 to -1.5 pp. I make no hard-math accuracy claim. Batched runs are not repeatable on this suite: two identical stock runs, 16 problems at a time, differed on 16 of 194 problems (+2.1 pp).
- **Tight budgets favor whatever finishes sooner.** At 1,024 tokens (Run 2), stock scores 57.7%, low effort 63.4%, `arm3_s3` 65.5%, `arm3_s4` 66.5% and `arm3_s3` + low effort 71.6%. That is budget completion, not better reasoning.
- **At normal effort, `arm3_s4` is the only cassette with a significant saving against stock in Run 2** (0.82×; `arm3_s3` + low effort reaches 0.68×), but see the warning in [Downloads](#downloads).

**Run 4:** the same runtime as Run 3 (stock `llama-server`, 16 problems at a time with the model's multi-token-prediction drafting), as part of the three-seed study. With low effort, `arm3_chatkl` used 0.740× [0.646, 0.842] of low effort's tokens (1,251 vs 1,690) at 92.3% vs 90.7% (+1.5 pp [-2.1, +5.2]). That is 0.66× of stock's tokens at default effort (1,908). The earlier one-seed LoRA (at scale 1 and 0.75) and ESFT landed at 0.67× to 0.76× of low effort's tokens, with changes of -1.0 to -3.6 pp, none significant. Low effort alone used 0.886× [0.782, 0.996] of default effort's tokens (+1.5 pp [-1.0, +4.1]). A repeat of stock with low effort changed the outcome of 15 of 194 problems.

### Coding (HumanEval, 149 problems, thinking on, every answer run against its tests)

The 149 are HumanEval's 164 problems minus the 15 already in my non-math check set, drawn with a fixed seed before any test run. Every setup ran all 149, and a timeout counts as a failure.

| | Stock | `coding_s3` | `arm3_chatkl` + `coding_s3` stacked |
|---|---|---|---|
| Pass rate | 96.6% | 97.3%, +0.7 pp [-2.0, +3.4] | 96.0%, -0.7 pp [-4.0, +2.7] |
| Mean tokens | 577 | 303, 0.525× [0.409, 0.664] | 299, 0.518× [0.420, 0.656] |
| Thinking tokens | 352 | 106 (0.30×) | 102 (0.29×) |
| Time per problem | 4.4 s | 2.4 s | 2.4 s |

- The best prompt I tried ("solve concisely in minimal thinking steps") gives 0.64× at 96.6%. `coding_s3` uses 0.82× [0.67, 0.97] of that prompt's tokens.
- The math cassette alone does not shorten code with thinking on (0.963× [0.827, 1.135], no significant change). The coding cassette shortens standard math a little (0.89×).
- In at least one trace, stock recites what look like HumanEval's hidden test asserts from memory, so these pass rates overstate fresh problem solving. The cassette was trained only on short single-function tasks (MBPP), with 15 HumanEval look-alikes removed first. I have not yet compared it with low effort or with a coding LoRA in the same run.

### Two cassettes in one file

`arm3_chatkl` and `coding_s3` use disjoint slots. Stacked, they write 32 slots (67.3 MB, 100,728,832 parameters) in one pass. A byte audit confirmed all 128 patched spans and found the other 24,651,849,824 bytes of shard 1 identical to stock. One revert then restored the stock SHA-256.

- Each cassette fires at its solo rate in the stacked file. Math slots are among the top 8 on 8.2% of math token-layer routing events, coding slots on 4.7%.
- Hard math (a third run, 16 at a time): stacked 89.7% vs stock 89.7% (+0.0 pp [-4.1, +4.1]) at 0.67× [0.58, 0.77] the tokens; `arm3_chatkl` alone used 0.86× [0.76, 0.97] in the same run. Against the math cassette alone, the stack is -2.6 pp [-6.7, +1.5]: 17 problems changed (6 better, 11 worse), about the size of the stock-vs-stock noise above.
- Side effects add up to slightly less than their sum. Chat KL above the do-nothing floor is +0.014 stacked, against +0.007 (math) plus +0.010 (coding).

**How many could stack?** Each cassette takes 16 slots away from stock, so I measured what the model loses when its least used slots are switched off (expert bytes zeroed, plus a router row that never picks them), 16 to 256 at a time, under rules fixed before the run: at most 0.01 extra KL on chat and on long-tail text (24 languages, numbers, code) against a matched null, and pooled accuracy on 50 hard math and 40 HumanEval problems no more than 1 point below stock.

- Spread over all 40 layers, switching off 32 slots (two cassettes' worth) changed nothing measurable. At 64, chat KL was still at the floor (+0.0001), but 2 fewer of the 90 problems were right (-2.2 pp), which breaks the 1-point rule. So **2 cassettes is the conservative ceiling**.
- None of the accuracy drops up to 256 slots is statistically significant (McNemar p = 0.22 to 1.0), and stock already gets 49 of the 50 math problems. If a drop must also be significant to count (a secondary rule, also fixed in advance), the ceiling is **8 cassettes (128 slots)**, where chat KL was still at the floor.
- Multilingual text moved first: +0.002 extra KL at 64 slots, +0.006 at 128 and +0.012 at 256 (past the 0.01 bar), most of it in the Chinese sample. Numbers and code moved much less.
- Placement matters. Switching off 64 slots packed into the 16 layers that all release cassettes share raised chat KL by 0.008, against 0.0001 for 64 spread over all layers; at 256 slots, 0.027 against 0.007. For cassettes kept in those 16 layers, the KL-only ceiling is 4, with no generation test.
- This measures the loss of stock experts, not the side effects of trained ones, which add up as shown above. Beyond two cassettes, run a hard-math check on the stacked file.

### Speed: cassettes with DFlash2 speculative decoding

20 standard-math problems (thinking off). Wall time covers all 20, including prompt processing. Every speedup is measured end to end, not multiplied from parts.

| Setup | Two GPUs: wall | Speedup | Correct | s per correct | One RTX 4090: wall | Speedup | Correct | s per correct |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| Stock | 84.2 s | 1.00× | 18/20 | 4.68 | 80.1 s | 1.00× | 18/20 | 4.45 |
| Stock + DFlash2 | 44.3 s | 1.90× | 19/20 | 2.33 | 46.6 s | 1.72× | 19/20 | 2.45 |
| `arm3_s3` + DFlash2 | 25.3 s | 3.33× | 17/20 | 1.49 | 24.2 s | 3.30× | 16/20 | 1.51 |
| `arm3_chatkl` + DFlash2 | 19.4 s | 4.33× | 18/20 | 1.08 | 20.7 s | 3.86× | 18/20 | 1.15 |

- `arm3_chatkl` + DFlash2 is 2.16× faster per correct answer than stock + DFlash2 on two GPUs (2.28× in wall time), and 2.13× (2.25×) on one RTX 4090.
- Draft acceptance rises from 65 to 67% with stock to 73 to 75% with a cassette. I have not isolated the cause.
- **DFlash2 changes exact text, and I do not call it lossless.** Only 3 to 11 of 20 outputs matched plain greedy decoding token for token; the differences trace to floating-point near-ties, not to a verification bug ([RESULTS](docs/RESULTS.md)). Across the 5 setups that ran both with and without DFlash2 (the same 20 problems each, so the 100 pairs are not independent), 7 final answers changed: `arm3_s3` lost 4 and gained 1, stock gained 2, and `arm3_chatkl` changed none. That is too few problems to tell whether DFlash2 costs accuracy.

---

## Tested runtimes

- llama.cpp `a5377922f` (`llama-server`, `llama-perplexity`) on an RTX 4090 + RTX 3090 with a layer split.
- llama.cpp `cc69a1f76` (`llama-server` with DFlash2, draft `dflash-Qwen4-35B-A3B-Q8_0.gguf`) on the same pair, and on one RTX 4090 with `--moe-cache-fit`.
- Run 2 of the hard-math suite ran on a third-party llama.cpp fork (based on upstream `80d05b1e`) with its own feature switched off.

The patched file keeps stock's exact tensor layout, but I have not tested any other runtime, including Ollama, LM Studio, `llama-cli` or other llama.cpp versions. The served files were built by my research patcher; the CLI's stacked output on the real file is byte for byte the same shard 1 (see [RESULTS](docs/RESULTS.md)).

## Limits

1. **One training seed per release file.** Their confidence intervals cover item noise, not training variance. In the three-seed study, the training seed moved the token ratio about as much as the choice of test problems did, but moved accuracy much less. Batched runs add their own noise: two identical stock runs differed on 16 of 194 hard-math problems.
2. **No accuracy gains claimed, and a likely cost at full strength on hard math.** The single runs of the release files show no significant accuracy change, which does not prove they are equal. In the three-seed study, the cassette lost 3.3 points and the LoRA 2.6 on 332 hard problems at their defaults, and neither passed the -5 pp non-inferiority test. Gentler settings (cassette β = -1, LoRA scale 0.5) passed a pre-registered test on 602 problems, but with the study's cassettes and their own dials, not the release files. Non-inferiority of `arm3_s3` + low effort against low effort is not proven either.
3. **Chat and general text move.** Chat KL is 1.30× (`arm3_chatkl`) to 2.4× (`arm3_s3`) the do-nothing floor, and 1.60× for the stacked file. With thinking on, the coding cassette also trims thinking on non-code prompts (-22%, visible answers -4%). I have not graded general answer quality.
4. **`arm3_s4` restarts** after finishing on 7 of 60 non-math prompts with thinking off.
5. **Compression has a cliff.** Two more training stages past `arm3_s4` drop accuracy to 89.7% (-5.3 pp [-9.0, -2.0]).
6. **The dial's effect on answers is measured only in batched runs** (16 requests at a time): with `arm3_s3` on standard math with thinking off and with `arm3_chatkl` on the hard suite with thinking on and low effort (about ±4 to 5 pp each), and with the three-seed study's own cassettes and dials on 602 hard problems. It is untested on coding and one request at a time.
7. **Small or contaminated test sets:** 20 problems for DFlash2, memorization signs on HumanEval.
8. **One model and one quantization.** The layout check refuses any file whose tensor layout differs, but it reads only the tensor table, so a changed file with the same layout passes it. Check the SHA-256 first.
9. **A cassette is not a better compressor than a LoRA.** With the same traces, size and chat anchor, three seeds each, the two were indistinguishable on hard-math length against chat KL. The chat-KL axis has low resolution, though: 7 of the 8 dial settings sit between 0.026 and 0.031, against the 0.024 floor. At the gentle settings that passed, the LoRA was the shorter one (0.745× against 0.83×). The containment difference is a length measure on 60 non-math prompts; I did not grade whether the LoRA's shorter answers are worse. In the earlier one-seed test, ESFT was within noise of the cassette. The coding and DFlash2 results do not compare cassettes with equally trained alternatives.
10. **More than two stacked cassettes are untested.** The ceilings of 2 and 8 come from switching off cold slots, not from stacking trained cassettes, and all release cassettes share the same 16 layers, where packing costs more.

## More

- [docs/RESULTS.md](docs/RESULTS.md): every number, all four hard-math runs, the full three-seed comparison with a LoRA and its follow-up at gentler settings, the serving benchmark, the stacking ceiling, the parameter and byte denominators, figures, and pending work.
- [docs/WRITEUP.md](docs/WRITEUP.md): the method, controls, traces and the compression cliff.
- [llms.txt](llms.txt): a compact machine-readable summary.
- `src/gguf_cassette/`: the zero-dependency reader, patcher, auditor and CLI. `tests/` runs on synthetic GGUFs (`pytest -q`).

## License

Apache-2.0. Copyright 2026 Blake Jacobs. See [LICENSE](LICENSE). The cassette files are derived from `Qwen4-35B-A3B` weights, which the unsloth GGUF release distributes under Apache-2.0.
