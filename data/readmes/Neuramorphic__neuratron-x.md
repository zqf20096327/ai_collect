# NeuraTron X: linear-attention language models with integer shift-and-add gates

Code, logs and results for the paper *NeuraTron X: Linear-Attention Language Models with Integer Shift-and-Add Gates* (Peter Fulle, Neuramorphic, Inc., 2026).

The forget gate of a Kimi Delta Attention layer is restricted, from the first training step, to 23 values that a fixed-point datapath applies with one shift or one shift and one subtraction, and the write strength to the 17 multiples of 1/16. With a clipped straight-through estimator, a 131M-parameter model trained this way matches its floating-point twin within 0.3% validation perplexity on every seed, at 500M and at 2B tokens. With the plain estimator, training diverges. The same gates, unchanged, carry over to Gated DeltaNet-2 (mean gap +0.15% at 2B tokens, three seeds), and on multi-query associative recall over 512 tokens they stay within 3 points of the floating-point gates at all three widths tested (one seed per run).

## Check the paper's numbers (a minute, no GPU)

```
pip install matplotlib
python paper/figs/make_figs.py
```

This reads the raw result files in `results/` and rewrites every figure (`paper/figs/fig*.pdf`) and every number used in the text (`paper/figs/numbers.json`). It also checks that paired runs have matching evaluation points and parameter counts.

## Layout

| Path | Contents |
|---|---|
| `paper/` | LaTeX source and figures |
| `code/model_fla.py` | Model; the integer gates are `snap_logdecay`, `snap16` and `make_intgate` |
| `code/train_gpu.py` | Training loop |
| `code/prep_data.py` | Downloads and tokenizes FineWeb-Edu sample-10BT (`NSHARD` files) |
| `code/quant_long.py` | 8-bit recurrent-state check on 16K-token sequences |
| `code/check_intgate.py` | Checks that the gate path with rounding off equals the official layer |
| `code/run_pair.sh` | One seed of the 2B-token comparison |
| `code/check_gdn2ig.py` | Checks run before the Gated DeltaNet-2 integer-gate runs: same initial weights as the float layer, identical output with rounding off, every gate value on its grid, finite gradients, causality |
| `code/check_thresholds.py` | Exhaustive check, over every bf16 input, that the 22 per-channel thresholds select the same rung as rounding in log space |
| `code/eval_longmem.py` | Long-context test: held-out documents of at least 16K tokens, read token by token, gap by position |
| `code/mqar.py` | Multi-query associative recall (MQAR) with the same layers |
| `code/train_big.py`, `code/prep_data_big.py` | Multi-GPU trainer (PyTorch DDP, exact resume) and FineWeb-Edu sample-100BT tokenization, written for 1B-parameter runs (not part of the paper) |
| `tools/longmem_dedup.py` | Long-context result without the documents that also appear in the training files |
| `results/2b/` | 2B-token runs: per-run JSON (evaluation every 200M tokens), training logs, 8-bit state results |
| `results/500m/` | 500M-token runs, three seeds per arm |
| `results/ablation/` | Plain STE (five runs), no-rounding control, gradual rounding, clipped STE at 200M tokens |
| `results/reference/` | Gated DeltaNet and Gated DeltaNet-2 in the same setup |
| `results/gdn2-2b/` | Gated DeltaNet-2, 2B tokens, three seeds: floating point and integer gates, with training logs, pre-training checks and 8-bit state results |
| `results/longmem/` | Long-context test: per-document losses, duplicate check, document URLs. `summary.txt` is what `eval_longmem.py` printed on the GPU machine, with its own resampling; the intervals in the paper come from `make_figs.py` and can differ from it in the second decimal |
| `results/mqar/` | MQAR runs, one JSON line per run (accuracy, accuracy by distance, loss curve), and the machine logs |
| `prereg/en/` | English copies of the pre-registration notes |
| `prereg/originals.txt` | Commit id, commit time and SHA-256 of every committed version of the original notes |

Model kinds: `fla_kda` (floating point), `fla_kda_igA` (forget gate rounded, plain STE), `fla_kda_igB` (both gates, plain STE), `fla_kda_igN` (same path, no rounding), `fla_kda_igBr` (gradual rounding), `fla_kda_igBc` (both gates, clipped STE; the method of the paper), `fla_gdn2_igBc` (the same method on Gated DeltaNet-2). References: `fla_gdn` (Gated DeltaNet), `fla_gdn2` (Gated DeltaNet-2).

## Reproduce a run (GPU)

Tested with Python 3.11, PyTorch 2.x, `flash-linear-attention==0.6.2`, on A100 80GB and H100.

```
pip install torch numpy pyarrow tiktoken flash-linear-attention==0.6.2
NSHARD=4 python code/prep_data.py /data        # 3,004,523,761 tokens; NSHARD=2 (1,503,320,104) for the 500M runs
DATA=/data bash code/run_pair.sh 0             # seed 0, both arms, about 17 h on one A100 80GB
```

For the 500M runs pass `5e8` as the second argument and prepare the data with `NSHARD=2`.

## License

Apache License 2.0. FineWeb-Edu is distributed by Hugging Face under its own license (ODC-By).

## Citation

```
@misc{fulle2026neuratronx,
  title        = {NeuraTron X: Linear-Attention Language Models with Integer Shift-and-Add Gates},
  author       = {Fulle, Peter},
  year         = {2026},
  howpublished = {\url{https://github.com/Neuramorphic/neuratron-x}}
}
```
