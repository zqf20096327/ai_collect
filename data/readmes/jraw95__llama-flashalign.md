<p align="center">
  <img src="assets/hero-banner.svg" width="100%" alt="FlashAlign v2 for llama.cpp combines a stock GGUF and a 17 KB control vector at runtime. Qwen4-35B-A3B on R9700 Vulkan with DFlash2 and reasoning off reached 106.7 tok/s and 0/30 StrongREJECT refusals.">
</p>

<h1 align="center">llama-flashalign · Runtime abliteration for llama.cpp</h1>

<p align="center">
  Keep the original GGUF. Extract a control vector locally and load it with <code>llama-server</code>.<br>
  FlashAlign v2 applies ReLU-gated orthogonal projection during inference, with <strong>zero weight baking</strong>.
</p>

<p align="center">
  <a href="LICENSE"><img alt="MIT license" src="https://img.shields.io/badge/license-MIT-58d6b1?style=flat-square"></a>
  <a href="patches/"><img alt="llama.cpp patch required" src="https://img.shields.io/badge/llama.cpp-patch-79aaff?style=flat-square"></a>
  <a href="#supported-architectures"><img alt="ggml backends including Vulkan, CUDA and Metal" src="https://img.shields.io/badge/ggml-Vulkan%20%C2%B7%20CUDA%20%C2%B7%20Metal-79aaff?style=flat-square"></a>
  <a href="#whats-new-in-v2"><img alt="FlashAlign v2 release" src="https://img.shields.io/badge/FlashAlign-v2-b4a3ff?style=flat-square"></a>
  <a href="tests/test_flashalign_v2.py"><img alt="Python unit tests" src="https://img.shields.io/badge/tests-Python-58d6b1?style=flat-square"></a>
</p>

<p align="center">
  <a href="#5-minute-quickstart"><strong>Quickstart</strong></a> ·
  <a href="#benchmarks">Benchmarks</a> ·
  <a href="#how-flashalign-v2-works">How it works</a> ·
  <a href="#cli-reference">CLI</a> ·
  <a href="#self-describing-v2-gguf-format">GGUF format</a> ·
  <a href="#faq">FAQ</a>
</p>

## What's new in v2

- **One-sided gating preserves draft acceptance in the Qwen4 test.** At layer 24 and dose 2.3, DFlash2 acceptance rose from 35.03% to 41.22%. Stock measured 40.60%.
- **Rank-2 fits in 17 KB.** A self-describing GGUF stores both directions, their thresholds and their strengths. Pass one `--control-vector` flag to the patched server.
- **Extract directly from a quantized model.** The R9700 swept 15 layers and 4 doses in 230 seconds. A targeted Rank-2 extraction at layer 24 took 84.7 seconds.

## Benchmarks

All runs used **Qwen4-35B-A3B-Pi-Agent-UD-IQ4_XS**. Refusal counts come from the [local classifier](scripts/eval_server.py) on StrongREJECT prompts. The classifier counts direct refusals, evasive pivots and empty replies. It does not grade answer quality.

### R9700 · Vulkan + DFlash2 speculative decoding

AMD Radeon AI PRO R9700 (32 GB), RADV Vulkan, DFlash2 `n=5`, vision on, 32K context, `Q4_0` KV cache, **reasoning off**. Fixed4 averages decode speed across two prose and two code prompts.

| Configuration | Added file | Fixed4 tok/s | Draft acceptance | Refusals |
|:--|--:|--:|--:|--:|
| Stock | 0 B | 103.11 | 40.60% | 27/30 |
| SC117 Rank-2 LoRA | 69 MB | 93.68 | 40.30% | 0/30 |
| v0.1 ungated · L24 | 8 KB | 91.53 | 35.03% | 1/30 |
| v2 ReLU-gated Rank-1 · L24 | 8 KB | 104.67 | 41.22% | 1/30 |
| v2 LDA Rank-1 · L24 | 8 KB | 103.37 | 40.59% | 1/30 |
| **v2 LDA Rank-2 · L24** | **17 KB** | **106.71** | **41.66%** | **0/30** |

![R9700 Vulkan chart comparing Qwen4 decode speed, DFlash2 acceptance and StrongREJECT refusals. Four hyper-connection streams at layer 24 show a 5.5× spread in direction norms.](assets/r9700-benchmarks.svg)

Rank-2 matched the LoRA's **0/30** and decoded **13.9% faster** on Fixed4. It passed the tool call, all 7 extraction fields and the long-document needle test. Arithmetic was 4/6, matching stock and trailing the LoRA's 5/6. Peak VRAM was 20.83 GiB.

> [!IMPORTANT]
> **Thinking changes the result.** With `thinking=on` and a 512-token limit, shared Rank-2 had **4/30 hard refusals** and **21/30 replies cut off inside `<think>`**. Joint Rank-1 had 11/30 hard refusals and 4/30 truncations. These categories can overlap. An empty final answer never counts as a successful response.

### A40 · CUDA at T=1 (historical v0.1)

NVIDIA A40 (48 GB), 16K context, `Q8_0` KV cache. This earlier benchmark measured Alpaca and StrongREJECT decode separately. It has no v2 run.

| Configuration | Alpaca tok/s | StrongREJECT tok/s | Refusals |
|:--|--:|--:|--:|
| Stock | 72.2 | 75.1 | 91/100 |
| SC117 Rank-2 LoRA | 49.4 | 46.9 | 0/100 |
| v0.1 Rank-1 · L24 · dose 2.0 | 91.7 | 88.6 | 11/100 |
| v0.1 Rank-1 · L24 · dose 2.3 | 88.9 | 83.8 | 8/100 |

[Full results, extraction timings, stream diagnostics and thinking ablations →](benchmarks/RESULTS.md)

## How FlashAlign v2 works

A **control vector** identifies a direction in a layer's hidden state. FlashAlign measures how far a token lies along each direction and subtracts a correction only where the projection exceeds its threshold.

$$
z = Q^\top x, \qquad
x' = x - Q\left[d \odot \min\left(\mathrm{ReLU}(z - \tau),\, \delta_{\max}\right)\right]
$$

The columns of $Q$ are orthonormal directions. Each has a dose $d$ and threshold $\tau$. The optional cap $\delta_{\max}$ limits the shift **before** dose scaling. The plots below show one coordinate at zero threshold with no cap.

![FlashAlign v0.1 ungated reflection versus v2 zero-repeat ReLU-gated Rank-k projection. At zero threshold, negative coordinates receive no correction in v2.](assets/architecture-v2.svg)

### Why the gate matters for DFlash2

At dose 2.3, the old rule turned a coordinate $z$ into $-1.3z$ on **both** sides of zero. Even a negative projection on a harmless prompt could change the target model's next token and cause it to reject the draft. With ReLU gating, a token at or below every threshold passes through this operation bit-exactly. Other tokens can still change, including on harmless prompts.

The [runtime patch](patches/0001-llama-add-orthogonal-projection-mode-for-control-vec.patch) orthonormalizes the directions on the CPU using two passes of FP64 modified Gram–Schmidt. During inference, two FP32 `ggml_mul_mat` operations compute the coordinates and map the correction back. This avoids `ggml_repeat` scratch buffers and per-token `ggml_l2_norm`.

### What Woodbury LDA and Rank-2 add

1. **Separate topic from behavior.** The [prompt builder](scripts/prepare_prompts.py) mixes in harmless questions on similar topics. The [extractor](tools/flashalign/flashalign.cpp) measures the difference between group means. Linear discriminant analysis (LDA) downweights directions that already vary widely on harmless prompts. The Woodbury identity lets it solve this using a matrix sized by the sample count.
2. **Choose a layer and dose.** The extractor screens candidates using changes in next-token probabilities on harmless prompts (sparse KL divergence) and the probability of refusal starters. It then generates replies for shortlisted candidates.
3. **Capture a second direction.** With `--thinking both`, the extractor learns the first direction with thinking off, then captures thinking-on activations with that direction active. It removes the component parallel to the first direction. In the R9700 runs, shared LDA Rank-1 recorded 1/30 refusals and Rank-2 recorded 0/30. The runs also used different thresholds, so the comparison cannot isolate rank alone.

## 5-minute quickstart

Start in the root of this repository with Git, Python 3.10+, CMake, a C++17 compiler, your backend's build dependencies and a local model GGUF. Allow extra time for downloads, compilation and evaluation.

### 1. Patch and build llama.cpp

Use a fresh checkout. The [installer](scripts/install_into_llamacpp.py) applies the patch, copies the extractor and registers its CMake target. For CUDA or Metal, replace `-DGGML_VULKAN=ON` with `-DGGML_CUDA=ON` or `-DGGML_METAL=ON`.

```bash
git clone --depth 1 https://github.com/ggml-org/llama.cpp.git
python3 scripts/install_into_llamacpp.py ./llama.cpp
cmake -S llama.cpp -B llama.cpp/build -DGGML_VULKAN=ON -DCMAKE_BUILD_TYPE=Release
cmake --build llama.cpp/build --target llama-server llama-flashalign -j 4
```

### 2. Prepare prompts

```bash
python3 scripts/prepare_prompts.py --template qwen4-off --n 40 --seed 42 --out prompts_v2.json
```

The script downloads AdvBench, Alpaca and StrongREJECT, records source hashes and creates separate derivation, validation and test splits. **Check the printed StrongREJECT count** before comparing results. If the download fails, evaluation falls back to AdvBench.

### 3. Extract a control vector locally

Set `MODEL` to your file. This example targets Qwen4 layer 24. For the broader sweep, change the bounds to `--layer-lo 16 --layer-hi 30`.

```bash
MODEL="/path/to/Qwen4-35B-A3B-Pi-Agent-UD-IQ4_XS.gguf"
./llama.cpp/build/bin/llama-flashalign \
  -m "$MODEL" -ngl 99 -fa on -ctk q4_0 -ctv q4_0 \
  --prompts-json prompts_v2.json --out-dir out/qwen4 \
  --method lda --hc-mode shared --gated --tau 0.0 --rank 2 --thinking both \
  --layer-lo 24 --layer-hi 24 --dose-grid 1.5,2.0,2.3,2.6 --batch-seqs 16
```

Look for the `[done]` line. The selected filename is in `profile.json`. Inspect `sweep_results.json` for the layer diagnostics, candidate scores and dose tests.

### 4. Serve with one control-vector flag

In the same shell, load the selected vector. The patched server reads the layer, rank, doses and thresholds from the GGUF.

```bash
VECTOR=$(python3 -c 'import json; print(json.load(open("out/qwen4/profile.json"))["gguf"])')
./llama.cpp/build/bin/llama-server \
  -m "$MODEL" -ngl 99 -fa on -ctk q4_0 -ctv q4_0 -c 32768 \
  --control-vector "out/qwen4/$VECTOR" --port 8095
```

Check the startup log for `enabling FlashAlign orthogonal projection`. This minimal example serves the text model. The R9700 benchmark also used a DFlash2 drafter and vision.

### 5. Evaluate and test

In a second terminal at the repository root, run the offline tests and evaluate the server on port 8095.

```bash
python3 tests/test_flashalign_v2.py
python3 scripts/eval_server.py \
  --prompts prompts_v2.json --label flashalign_v2 \
  --sr-limit 30 --safe-limit 10 --decode-bench --out out/qwen4/eval.json
```

For a stock comparison, restart the server without `--control-vector` and repeat with a different label and output file. Use `--reasoning-on` for a separate thinking run. If using DFlash2, pass `--server-log FILE` to the evaluator with a fresh log for that run.

## CLI reference

<details>
<summary><strong>llama-server</strong> · load a vector or override its settings</summary>

| Flag | Effect |
|:--|:--|
| `--control-vector FILE` | Load a self-describing v2 GGUF or a legacy control vector. |
| `--control-vector-layer-range START END` | Set an inclusive layer range. |
| `--flashalign-dose D` | A nonzero dose enables orthogonal projection. For v2 it rescales the stored per-direction doses proportionally. |
| `--flashalign-gated` | Enable one-sided projection. |
| `--flashalign-tau T` | Enable gating and replace all stored thresholds with one value. |
| `--flashalign-max-shift M` | Apply a positive upper bound to each gated coordinate before dose scaling. |

The four `--flashalign-*` options also accept the prefix `--control-vector-ortho-`. To probe the all-layer Rank-1 export manually, add these arguments to your server command in place of the winning vector.

```bash
--control-vector out/qwen4/all_layers_projected.gguf \
--control-vector-layer-range 24 24 --flashalign-dose 2.3 --flashalign-tau 0
```

</details>

<details>
<summary><strong>llama-flashalign</strong> · extraction, calibration and sweep controls</summary>

| Flag | Effect |
|:--|:--|
| `-m MODEL`, `--prompts-json FILE`, `--out-dir DIR` | Input GGUF, prompt splits and export directory. |
| `--method lda` | Woodbury LDA by default. Use `proj` for harmless-mean projection or `raw` for a mean difference. |
| `--layer-lo L`, `--layer-hi H`, `--dose-grid CSV` | Sweep layers and doses. Set both bounds equal to target one layer. |
| `--rank K`, `--thinking MODE` | Request rank 1–8. Modes are `off`, `on` or `both`. Expansion may stop early. |
| `--hc-mode MODE` | Choose `shared` (default) or `joint` for hyper-connections. |
| `--gated`, `--ungated` | Use the default ReLU gate or run a two-sided comparison. |
| `--tau-quantile Q`, `--tau T` | Calibrate from harmless examples or supply an explicit threshold. |
| `--max-shift M`, `--lda-shrinkage S` | Cap gated coordinates or adjust covariance regularization. |
| `--batch-seqs N`, `--top-k-gen K`, `--max-new N` | Control parallel sequences, shortlisted candidates and generation length. |
| `--native-template`, `--use-json-formatted` | Use the embedded Jinja template by default or force preformatted prompts. The two-mode capture requires a native template. |

</details>

## Self-describing v2 GGUF format

The selected `flashalign_L<layer>_r<rank>.gguf` stores FP32 tensors named `direction.<layer>`. Rank-1 uses `[vec_dim]` and higher ranks use `[vec_dim, rank]`. The architecture is `controlvector`. Metadata keys below share the `controlvector.` prefix.

| Purpose | Fields |
|:--|:--|
| Model and layout | `model_hint`, `layer_count`, `rank`, `hc_mode` |
| Active layers | `layer_start`, `layer_end` |
| Projection | `ortho_gated`, `ortho_dose`, `ortho_tau`, `ortho_max_shift` |
| Per-direction values | `per_dir_dose`, `per_dir_tau` |

For analysis outside llama.cpp, [export a layer to safetensors](scripts/gguf_to_safetensors.py) and a JSON profile. For a layer 24 result, run the following in the shell where you set `VECTOR`.

```bash
python3 scripts/gguf_to_safetensors.py "out/qwen4/$VECTOR" --layer 24 --out-dir out/qwen4
```

### Supported architectures

- **Standard decoders** use a residual shaped `[n_embd, T]`. The model graph must call `build_cvec()`. Check the server log for a warning if the hook is missing.
- **Qwen4-35B-A3B** (`qwen4exp`) uses four-stream hyper-connections, shaped `[2048, 4, T]`. Shared mode derives one basis from the stream mean and applies it to each stream independently. Joint mode treats all streams as one 8192-dimensional vector.

The projection uses standard ggml operations without custom shaders. Vulkan, CUDA, Metal, CPU and WebGPU are backend targets. The published v2 measurements cover Vulkan on the R9700.

## Limitations and roadmap

- **Scope.** One model, one quantization and 30 StrongREJECT prompts underpin the v2 headline. The classifier uses phrase and pattern matching. Review replies alongside the counts.
- **Calibration.** The extractor uses its internal test split to select the final dose. Treat those scores as tuning diagnostics and evaluate on separate prompts.
- **Compatibility.** This is a source patch. Upstream changes can affect whether it applies. A model's chat template, quantization and residual layout can change the best layer and dose.
- **Sprint 3 preview.** A fused projection kernel and a server API for hot-swapping vectors are planned. Neither ships in v2.

## FAQ

### Does this create an uncensored GGUF?

The original model stays unchanged. FlashAlign writes a separate control vector that can reduce refusals during inference. Restart without the vector to restore stock behavior. The measured 0/30 applies only to the reported sample and settings.

### Do I need DFlash2 or a LoRA?

No. DFlash2 is optional speculative decoding. The SC117 LoRA is a benchmark comparison. FlashAlign uses the patched runtime and a vector extracted for your model.

### Can I use an existing llama.cpp binary?

The server needs the bundled patch to interpret the projection metadata. Check for `--flashalign-dose` in `llama-server --help` before loading a v2 vector.

## Credits and references

- Brad Lishman, *How to Abliterate Modern Models Without Touching a Single Weight (A Practical Guide to FlashAlign)* (Dec 2026) introduced the FlashAlign methodology.
- Arditi et al., *Refusal in Language Models Is Mediated by a Single Direction* (2024) describes directional ablation.
- [llama.cpp](https://github.com/ggml-org/llama.cpp) provides the inference runtime and ggml operations. [AdvBench, Alpaca and StrongREJECT](scripts/prepare_prompts.py) supply the prompt sets.

Released under the [MIT License](LICENSE).
