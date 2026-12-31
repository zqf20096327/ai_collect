# Train, Slice, Teach or Stay Out?

**What job should a weak, GPU-less device do when many computers train one language model together?**

[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
![Python 3.11+](https://img.shields.io/badge/python-3.11%2B-blue.svg)
![PyTorch](https://img.shields.io/badge/PyTorch-CPU-ee4c2c.svg)
![Status: paper in preparation](https://img.shields.io/badge/status-paper%20in%20preparation-orange.svg)

Training language models takes data centres full of GPUs, while billions of laptops and phones sit idle. Volunteer projects such as
[Fishtest](https://tests.stockfishchess.org/) (for the Stockfish chess engine) and [Petals](https://github.com/bigscience-workshop/petals)
show that ordinary computers can work on one shared model. I ask a narrower question that matters for any such network:
**when a device is much slower than the others and has no GPU at all, how should it help, and does it help at all?**

I built a small, open training network that runs on GPU-less laptops and an **unrooted Android phone** over home internet, and used it
to measure four jobs a weak device can do: train the whole model, train a slice of it, *teach* (label data with an existing better model),
or stay out.

<p align="center"><img src="assets/fig1_weak_devices.png" width="560" alt="Held-out loss against the number of quarter-speed devices, for four combining rules"></p>
<p align="center"><sub><b>Figure 1.</b> A strong device plus N quarter-speed devices (lower is better). Plain averaging gets worse with
every weak device; "add" breaks with 8; with outer momentum, the same weak devices beat the strong device alone.</sub></p>

## Key findings

Small GPT (0.8M parameters), character-level Shakespeare, 2,000 steps of the strong device, 3-8 seeds, 95% confidence intervals.
Details and every per-seed number are in [`experiments/`](experiments/).

| Question | Finding |
|---|---|
| Do two equal CPU laptops help each other? | **Yes.** Sharing every 50 steps in 8 bits, two are worth about 1.5, with 200x less data than sharing every step. |
| Do quarter-speed devices help with plain averaging? | **No, they hurt**, more with every device: +0.011 / +0.030 / +0.059 loss with 2 / 4 / 8 devices. |
| Why? | Their updates point almost the same way as the strong device's but are **only ~41% as long** (Figure 4), so averaging shrinks the step. Adding them instead overshoots. |
| What fixes it? | **Outer momentum.** 4 weak devices + momentum beat the strong device alone on **7 of 7 seeds** (-0.023). Momentum *hurts* a device alone (+0.030), so turn it on only when weak devices join. The value matters: **0.7** beat 0.5 and 0.9, and the gain reproduced on a second laptop (-0.021); 0.9 overshoots (+0.044). |
| How fast must a device be? | Without momentum, about **¾ of the fastest device's speed** to help measurably. |
| Should a weak device train a slice of the model? | At equal compute, a slice was **no better** than fewer steps on the whole model. |
| Should it teach instead? | A **small, consistent gain**: -0.008, better on 8 of 8 seeds. Needs a better model to already exist. |
| Can a phone really join? | **Yes.** A Samsung Galaxy M31 trained in the network over USB and over Tailscale, matching PyTorch (within about 0.5% in 8-bit mode). |

These are results on one small model and one dataset, so treat them as a careful starting point, not a law. Many-device results come from
an exact single-process simulation of the network, which matches the real network to 4 decimal places (1.7628 vs 1.7626).

<p align="center"><img src="assets/fig4_update_length.png" width="760" alt="Update size and direction per round for strong, weak and equal devices"></p>
<p align="center"><sub><b>Figure 4.</b> Left: a quarter-speed device's update (orange) is much shorter than the strong device's. Right: it
points almost the same way as an equal device's would.</sub></p>

<p align="center"><img src="assets/fig5_momentum.png" width="460" alt="Change in loss against outer momentum with 4 weak devices"></p>
<p align="center"><sub><b>Figure 5.</b> With 4 weak devices, outer momentum has a clear best value: 0.7. Too little leaves the step short; 0.9 overshoots.
Dots are seeds; below the grey line is better than the strong device alone.</sub></p>

## How it works

```mermaid
flowchart LR
    C["Coordinator<br/>holds the shared model"] -- "model (8-bit)" --> L["Laptop<br/>50 local steps"]
    C -- "model (8-bit)" --> P["Phone<br/>12 local steps or a slice"]
    L -- "weight change (8-bit)" --> C
    P -- "weight change (8-bit)" --> C
    C --> R{"Combine:<br/>average / add / hybrid<br/>+ outer momentum"}
    R --> C
```

- **Rounds, not every step** (DiLoCo-style local SGD): each device trains for a while on its own, then sends only what changed.
- **8-bit updates with error feedback** in both directions, so nothing is lost over time.
- **Join and leave freely.** Killed, frozen and disconnected trainers are skipped and can come back; tests cover each case.
- **Three combining rules.** `average` (step-weighted), `add` (count the busiest device fully, add the rest), and **`hybrid`** (new:
  average the slow devices among themselves, then add them on top, so their weight stays bounded no matter how many join).
- **A phone trainer in C** ([`phone/`](phone/)): one static 1.9 MB file, no root, no app, runs through `adb`, pauses above 42 °C.
- **An update check against bad devices**: the coordinator clips each update to twice the median length per step and drops any
  update not aimed like the coordinate-wise median update. In a short test on a tiny model, a device sending reversed, 4x-long updates had no effect with the check (full results are running).
- **Simple, safe messages**: a length, a JSON header and raw numbers, so they cannot run code. Each device proves it knows a shared
  token (HMAC challenge).

## Quick start

```bash
git clone https://github.com/DevadathanBijunath/weak-devices-llm-training
cd weak-devices-llm-training
pip install -r requirements.txt

python tests/test_network.py              # 11 checks of the network (about 3 minutes on a laptop CPU)
python tests/test_sim.py                  # 3 fast checks of the simulator, including the bad-device check (~30 s)
python src/sim.py many my_results 1       # one seed of the main experiment
python src/sim.py report my_results       # scores, "worth" in strong-device steps, share of weak work counted
```

To run on real machines (laptops and a phone), see [`examples/real_devices.md`](examples/real_devices.md).

## Reproducing the results

| What | Command |
|---|---|
| Statistics (paired differences, 95% intervals) | `python analysis/stats.py` |
| All figures, from the saved results | `python analysis/figures.py` |
| Update length and direction (Figure 4) | `python analysis/trace_updates.py` |
| Main experiment, any seeds | `python src/sim.py many <out> 1,2,3` |
| Weak-device speed, momentum, larger model | `python src/sim.py speed\|mom-confirm\|medium <out> <seeds>` |
| Momentum value (0.5 / 0.7 / 0.9) | `python src/sim.py mom-sweep <out> 1,2,3` |
| Higher learning rate on weak devices | `python src/sim.py lr-scale <out> 1,2,3` |
| A broken or cheating device, with and without the update check | `python src/sim.py bad-device <out> 1,2,3` |
| Teaching | `python src/teach.py <out> <seeds> <teacher.pt> "teach 0 (control),teach 8 per round"` |
| Phone trainer against PyTorch | `python tests/test_phone.py <port> <ix file> <command that runs the trainer>` |
| Energy per step on Windows (Intel RAPL) | `powershell -File energy\bench.ps1 <python.exe> 120 4 <teacher.pt>` |

The teacher for `teach.py` (a 10.7M-parameter nanoGPT checkpoint) is not included; train one with nanoGPT's `shakespeare_char` config.

## Repository layout

```
src/          the network (coordinator, trainer, 8-bit wire format), the simulator, the teaching job, data
phone/        C trainer for Android phones
tests/        network, simulator and phone tests
experiments/  per-seed results (JSON) for every experiment
analysis/     statistics, figures and the website's data
assets/       figures
energy/       energy measurement on Windows laptops
examples/     running on real devices
docs/         project website (index.html, data.json) and the full lab notebook
```

## Status and roadmap

A paper is in preparation. Next: a second dataset (TinyStories), energy per job on laptops and the phone, and
larger models (a 5-seed check of the main result on the 3.2M-parameter model is running).

## Citation

If you use this code or these results, please cite:

```bibtex
@misc{devadathan2026weakdevices,
  title  = {Train, Slice, Teach or Stay Out? Weak, GPU-less Devices in Decentralised Language-Model Training},
  author = {Devadathan B},
  year   = {2026},
  url    = {https://github.com/DevadathanBijunath/weak-devices-llm-training}
}
```

## Acknowledgements

Built on [nanoGPT](https://github.com/karpathy/nanoGPT) (model code, MIT) and [PhoneGPT](licenses/PhoneGPT.txt) (C training core, MIT).
Related work this project builds on and compares with: DiLoCo, DeDLOC, Petals, SWARM, Hivemind, FedNova, HeteroFL and Async Local-SGD.
Licence: [MIT](LICENSE).
