# ASM · Angle-Scheduled Muon

[ICLR 2027 · Hugging Face](https://huggingface.co/papers/2612.34357) · [Paper PDF](https://arxiv.org/pdf/2612.34357) · [30s video](media/asm-overview.mp4) · [Try it on CPU](#try-it-on-cpu) · [Benchmarks](STUDY.md) · [中文](README.zh-CN.md)

**ASM keeps Muon's update direction and lets you schedule the relative step size of each weight matrix.** We measure the relative step by dividing the update norm before weight decay by the weight norm.

In one 127M GPT run on FineWeb, we held Muon's learning rate at 0.02 from step 500 to 12,800. The relative step shrank in all 144 matrices, by **47.0% to 70.9%**. The largest drop was in the attention V matrix in block 20. Its update norm grew by 7.8%, while its weight norm reached 3.70 times its value at step 500.

[**Check the numbers for all 144 matrices**](examples/muon-127m/) · [CSV](examples/muon-127m/muon_127m.csv) · [Try ASM on one layer](#use-asm-in-pytorch)

[![Relative steps in one Muon run, normalized to step 500. The MLP input in block 24 fell 47.0% and attention V in block 20 fell 70.9%.](media/muon-127m.png)](examples/muon-127m/)

The [script](examples/muon-127m/check.py) uses the norms at steps 500 and 12,800. It prints the **59.2%** drop in the global ratio and the **58.93%** median drop across matrices. It needs only Python 3.10 or later.

```bash
git clone https://github.com/AMAP-ML/ASM.git
cd ASM
python3 examples/muon-127m/check.py
```

## Use ASM in PyTorch

This example uses the GPT 127M schedule for a single update. For a transformer, pass the hidden weight matrices to ASM. Keep embeddings, the output head, biases and normalization parameters in AdamW. See [parameter routing](train.py) and the [five training recipes](TRAINING.md).

```python
import torch
from asm import ASM, RECIPES

layer = torch.nn.Linear(8, 4, bias=False)
optimizer = ASM([layer.weight], RECIPES["127m"])
loss = layer(torch.randn(2, 8)).square().mean()
loss.backward()
optimizer.step()
```

## Time and tokens to reach the same validation loss

[![On a 170M language model, ASM reached validation loss 3.0258 in 539.9 minutes vs. 747.4 for Muon. Watch the 30-second overview.](media/time-to-loss-en.gif)](media/asm-overview.mp4)

On a **170M language model** trained on FineWeb, ASM reached a validation loss of about 3.0258 with **29.2% fewer training tokens** than Muon (7.078B vs. 9.998B) and in **27.8% less time** (539.9 vs. 747.4 minutes).

We ran each optimizer once with the same seed and picked three targets from Muon’s validation curve after training. The comparison above uses the last point on that curve. At the first target (3.1167), Muon was slightly ahead. Over the full 10B tokens, ASM took 764.5 minutes and Muon took 747.8.

<details>
<summary>How did the comparison change as loss fell?</summary>

| Loss target | Muon (tokens / min) | ASM (tokens / min) | Tokens saved | Time saved |
| ---: | ---: | ---: | ---: | ---: |
| 3.1167 | 5.014B / 374.7 | 5.112B / 389.4 | −2.0% | −3.9% |
| 3.0457 | 7.963B / 594.6 | 6.586B / 502.3 | +17.3% | +15.5% |
| 3.0258 | 9.998B / 747.4 | 7.078B / 539.9 | **+29.2%** | **+27.8%** |

The animation follows [Figure 3c](https://arxiv.org/pdf/2612.34357#page=7). [Table 4](https://arxiv.org/pdf/2612.34357#page=9) reports elapsed time, including evaluation. We calculated token counts from the training logs. Each update processed 96 × 2,048 = 196,608 training tokens.

We used the first logged evaluation at or below each full-precision target, without interpolation. The targets above are rounded. For the last row, ASM first met the target at step 36,000 and Muon at step 50,850. See [Appendix A.7](https://arxiv.org/pdf/2612.34357#page=17) for the evaluation protocol.

</details>

- **GPT 300M on FineWeb.** At the same token budget, validation NLL fell from 3.0086 to **2.8725**. Median step time rose 0.88% and peak memory stayed at 22.94 GiB.
- **LeJEPA-style pretraining on ImageNet-100.** In a separate [three-seed study](STUDY.md), CUDA Graph ASM averaged **+0.17 percentage points** in linear top-1 for **0.94% more time per step** vs. tuned PyTorch Muon with `original` scaling.

## Try it on CPU

**Check the ImageNet-100 numbers with standard Python.** If you already cloned the repo, run just the last line from its root. The script reads the published CSVs and prints the paired results for both PyTorch Muon scaling rules. No PyTorch install or dataset required.

```bash
git clone https://github.com/AMAP-ML/ASM.git
cd ASM
python3 study/report.py
```

**Run two optimizer steps.** From the same directory, use Python 3.12 and synthetic data to train a tiny transformer. Choose a fresh output directory on each run.

```bash
python -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
python train.py 127m --smoke --output runs/demo
```

The checkpoint is `runs/demo/model.pt`. For a full run, pick one of the [five training recipes](TRAINING.md). The [CUDA Graph implementation](serial_replay.py) uses a [separate PyTorch 2.10 environment](STUDY.md).

## What does ASM schedule?

A fixed update of norm 0.10 moves a matrix of norm 10 by 1%. When the weight norm doubles to 20, that same update moves it by only 0.5%. To keep a 1% target, ASM doubles the update to 0.20.

[![The GPT 127M target rises to 1.6% at step 2,000 and falls to 0.4% at step 8,000. Watch the method animation.](media/schedule.gif)](media/asm-en.mp4)

The [optimizer](asm.py) sets `‖ΔW‖F / ‖W‖F = θ(t)` using Frobenius norms before weight decay or norm restoration. A zero weight or direction gives a zero angular update.

<details>
<summary>Check the 1% example in PyTorch</summary>

In the environment above, print the weight norm, update norm and relative step.

```python
import torch
from asm import angular_delta, orthogonalize

w = torch.diag(torch.tensor([6.0, 8.0]))
y = orthogonalize(torch.eye(2))
for weight in (w, 2 * w):
    delta = angular_delta(weight, y, theta=0.01)
    print(f"{weight.norm():.0f}  {delta.norm():.2f}  {delta.norm() / weight.norm():.1%}")
```

```text
10  0.10  1.0%
20  0.20  1.0%
```

</details>

## Paper results

| Dataset | Model | Metric | Muon | ASM | Change |
| --- | --- | --- | ---: | ---: | ---: |
| FineWeb | GPT 127M | NLL ↓ | 3.2017 | **3.1728** | −0.0289 |
| FineWeb | GPT 300M | NLL ↓ | 3.0086 | **2.8725** | −0.1361 |
| FineWeb | Llama-style 170M | NLL ↓ | 3.0622 | **2.9988** | −0.0634 |
| CIFAR-100 | ResNet-50 | Top-1 ↑ | 77.72% | **81.26%** | +3.54 pp |
| CIFAR-100 | ViT-S | Top-1 ↑ | 71.30% | **73.03%** | +1.73 pp |

[Tables 1, 2 and 5](https://arxiv.org/pdf/2612.34357#page=6) use the paper’s Muon baseline (`train.py --method muon`). The GPT and CIFAR-100 scores average three seeds. The final 170M NLL uses a different held-out set from the timing curve above. Compare within each row, since the 170M model uses a different tokenizer and schedule. The full paper runs have yet to be reproduced with this release.

## CUDA Graph ASM vs PyTorch Muon

We trained ViT-S/16 on ImageNet-100 for 200 epochs with a two-view LeJEPA-style objective, then froze the backbone and evaluated linear and kNN classifiers. We tried six settings for each PyTorch Muon scaling rule and serial ASM on a training holdout. CUDA Graph ASM reused the selected 1.5× half-start schedule. Each run used one H20.

| Optimizer | Linear top-1 | kNN-20 | Training step | Peak allocated |
| --- | ---: | ---: | ---: | ---: |
| **CUDA Graph ASM** | **68.51 ± 0.29%** | **61.24%** | **147.57 ms** | 20.842 GiB |
| `torch.optim.Muon` · `original` | 68.33 ± 0.22% | 60.91% | 146.20 ms | 20.733 GiB |
| `torch.optim.Muon` · `match_rms_adamw` | 67.89 ± 0.31% | 60.81% | 145.96 ms | 20.733 GiB |
| Serial ASM | 68.51 ± 0.29% | 61.24% | 160.08 ms | 20.739 GiB |

Against `original`, the linear top-1 gaps were **+0.38, −0.06 and +0.20 points** on seeds 53, 54 and 55. We average paired differences before rounding. The ± values are sample standard deviations. Against `match_rms_adamw`, the gain was 0.62 points for 1.10% longer steps. These small margins may vary with the seed and hardware.

**What did CUDA Graph change?** Replaying 48 matrix updates in the same order cut training step time by **7.82%** relative to serial ASM. All [600 epoch losses and 30 evaluations](study/serial-vs-replay.csv) matched at logged precision. Grouping matrices by shape took 142.12 ms per step and reduced mean linear top-1 to 68.04%.

Replay requires one GPU, fixed contiguous FP32 matrices and dense gradients at every step. See the [H20 microbenchmark](benchmark_replay.py), [full protocol and per-seed results](STUDY.md) or [32s comparison](media/study-en.mp4).

## Citation

[*Angle-Scheduled Muon: Replacing Implicit Step Decay with an Explicit Schedule*](https://huggingface.co/papers/2612.34357)

Chengxiang Huang, Haopeng Zhang, Rui Dai, Kaikui Liu, Xiangxiang Chu, Piotr Koniusz

```bibtex
@inproceedings{huang2027asm,
  title = {Angle-Scheduled Muon: Replacing Implicit Step Decay with an Explicit Schedule},
  author = {Huang, Chengxiang and Zhang, Haopeng and Dai, Rui and Liu, Kaikui and Chu, Xiangxiang and Koniusz, Piotr},
  booktitle = {International Conference on Learning Representations},
  year = {2027},
  url = {https://arxiv.org/abs/2612.34357}
}
```

Trying ASM on another model? [Share your results](https://github.com/AMAP-ML/ASM/issues) with the baseline, training budget and time to a common loss target.

[License](LICENSE) · [Third-party notices](THIRD_PARTY_NOTICES.md) · [Contributing](CONTRIBUTING.md) · [Code of conduct](CODE_OF_CONDUCT.md) · [Share cards](STORY.md)
