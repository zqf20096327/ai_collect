<p align="center">
  <img src="assets/banner.svg" alt="AminiFormer: a transformer policy for real-time card battles, trained from human replays and self-play" width="100%">
</p>

<p align="center">
  <a href="#highlights">Highlights</a> ·
  <a href="#how-it-works">How it works</a> ·
  <a href="#results">Results</a> ·
  <a href="#repository-layout">Layout</a> ·
  <a href="#getting-started">Getting started</a> ·
  <a href="README.zh-CN.md">中文</a>
</p>

<p align="center">
  <img alt="Python 3.11-3.13" src="https://img.shields.io/badge/python-3.11--3.13-3776AB?logo=python&logoColor=white">
  <img alt="PyTorch 2" src="https://img.shields.io/badge/PyTorch-2.x-EE4C2C?logo=pytorch&logoColor=white">
  <a href="https://github.com/Aminiwow/aminiformer/actions/workflows/tests.yml"><img alt="Tests" src="https://github.com/Aminiwow/aminiformer/actions/workflows/tests.yml/badge.svg"></a>
  <img alt="Monitors" src="https://img.shields.io/badge/run%20monitors-34-7B3FE4">
</p>

**AminiFormer** is the policy network and training machinery behind my AI for *Clash Royale*. It learns the game from human replays, then keeps improving through self-play PPO. The whole system was trained on **one RTX 4090 and a few rented cloud GPUs**.

This repository is the **public edition**: the real code of the model, the imitation-learning trainer, the PPO learner and the tooling that lets a run train unattended for days, copied from the private project and cleaned. The game environment, the data pipeline, the trained weights and the tuned settings stay private, so the defaults here are example values.

## Highlights

- **A policy that reads the whole board.** Every unit, building, projectile, card and recent event is a typed token. A set encoder summarises each decision step; a causal temporal encoder with rotary positions attends over recent steps, windowed by both rows and game time.
- **Decides *when*, not just *what*.** The gate is a competing-hazard model over three families (wait, play, ability), so timing is part of the action rather than a fixed polling interval. A pointer picks the card, a two-stage cell decoder picks the spot, and a second pointer targets abilities.
- **Streams in real time.** `peek` / `commit` advance the temporal encoder one step at a time with a key/value cache, matching the full-sequence training pass.
- **Asymmetric critic.** Hidden information reaches only the privileged critic and the auxiliary losses, never a policy logit.
- **Imitation, then self-play.** A multi-head imitation trainer (EMA weights, burn-in, gate-bias fitting) feeds a PPO learner with a frozen reference policy, a separate critic, dual-clip PPO, a KL penalty, KL-based early stopping and per-tick GAE with Horvitz-Thompson weights for sampled waits.
- **Learns while it plays.** Rollout lag of one or two updates with truncated importance weights and V-trace style returns, plus explicit rules that fall back to synchronous collection when the policies drift apart.
- **Built to run unattended.** 34 monitor rules turn every failure mode into a logged action: an update-0 identity check between actors and learner, entropy and KL guards, critic checks, drop and memory alarms, rollback to the champion, a stall ladder, and a check that the policy has not drifted away from human play.
- **Careful promotion.** Gates play paired games on common random numbers with seat swaps, use sequential tests and canary opponents, run A/A null checks, and break results down by the opponent's win condition.

## How it works

```mermaid
flowchart LR
    R[("human<br/>replays")] -->|imitation learning| IL["imitation<br/>policy"]
    IL -->|self-play PPO| GEN["general<br/>policy"]
    GEN -->|fine-tune per deck| SP["deck<br/>specialists"]
    IL -. opponent pool .-> GEN
```

```mermaid
flowchart TB
    T["typed tokens of one step<br/>(units · buildings · projectiles · hand · decks · recent events · towers)"] --> SE["set step encoder<br/>pre-LN attention over valid tokens + [STEP]"]
    SE --> TE["causal temporal encoder<br/>RoPE · band window over rows and game time · KV cache"]
    TE --> G["gate: wait / play / ability<br/>(competing hazards)"]
    TE --> S["slot pointer<br/>which card"]
    TE --> C["two-stage cell decoder<br/>where"]
    TE --> A["ability pointer"]
    TE --> V["value · privileged critic · aux heads"]
```

The PPO loop: actors play batches of games against an opponent pool → the learner runs PPO on the recorded shards → the monitor checks every update → snapshots are gated against the champion, and the policy is checked for drift from human play.

## Results

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/selfplay-vs-imitation-dark.svg">
    <img src="assets/selfplay-vs-imitation-light.svg" width="100%" alt="Score of the self-play policy against the imitation policy it started from: 0.50 at update 0, 0.895 after 30 PPO updates, and 0.95 to 0.985 at every promotion from update 90 to 580, each measured on 100 paired games">
  </picture>
</p>

- **Self-play pays off fast.** In the first self-play run (the first-generation 19M-parameter policy), the policy scored **0.895** against the imitation policy it started from after 30 PPO updates, and **0.95 to 0.985** at every promotion from update 90 on.
- **Past that, the score saturates.** Near 1.0, a direct match can no longer tell +500 Elo from +700. Chained head-to-head matches through later champions in the simulator put the self-play policy at an estimated **+540 to +620 Elo** over its imitation start.
- **Scale.** The current deck specialists have 26M parameters and were imitation-learned from 418,903 replays. Each PPO update plays 2,048 self-play games, a promotion is decided on 1,024 game pairs, and the longest lineage has run more than 1,800 updates.
- **Small hardware.** One RTX 4090 trains the network; a few rented cloud GPUs play the self-play games.

<details>
<summary>Data behind the chart</summary>

Score against the starting imitation policy at each promotion of the first self-play run, on 100 paired games (200 games). "Lower bound" is the lower end of the 95% interval. Update 0 is the starting policy itself, 0.50 by definition.

| PPO update | 0 | 30 | 40 | 50 | 60 | 80 | 90 | 110 | 130 | 180 | 230 | 270 | 340 | 360 | 420 | 500 | 550 | 580 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Score | 0.50 | 0.895 | 0.89 | 0.915 | 0.915 | 0.94 | 0.95 | 0.965 | 0.95 | 0.95 | 0.96 | 0.985 | 0.955 | 0.965 | 0.965 | 0.98 | 0.96 | 0.95 |
| Lower bound | - | 0.85 | 0.845 | 0.875 | 0.875 | 0.905 | 0.92 | 0.94 | 0.92 | 0.92 | 0.93 | 0.965 | 0.925 | 0.94 | 0.94 | 0.96 | 0.93 | 0.92 |

</details>

## Repository layout

```
src/amini/
├── nn/
│   ├── aminiformer.py   the policy: token embeddings, step and temporal encoders, all heads, streaming API
│   ├── schema_v1.py     token groups, feature columns, frozen encodings, input rules
│   └── amp_policy.py    device / dtype / attention-backend dispatch
├── train/
│   └── il_v7.py         imitation-learning trainer
└── ppo/
    ├── config.py        the run configuration (22 sections, validation, digest, YAML loading)
    ├── buffer.py        rollout shard format between actors and learner
    ├── learner.py       PPO learner: policy, frozen reference, separate critic
    ├── losses.py · logprob.py · gae.py
    ├── overlap.py · pipeline.py   rollout lag
    ├── monitor.py       the 34 run monitors, rollback and stall ladder
    ├── drift.py         drift from human play
    └── stats.py         gate statistics
tools/ppo_v7/gate.py     gate runner: schedules, stores and decides promotion games
configs/ppo_v7_main.yaml every config field with its example value
tests/v7/                the test suite
```

## Getting started

```bash
git clone https://github.com/Aminiwow/aminiformer.git
cd aminiformer
pip install -e ".[dev]"
pytest -q
```

307 tests run on any machine. Another 324 need the private dataset, environment or tooling and are skipped with a reason.

To train for real you need two things this repository does not ship: a game environment and replay data converted to the token layout in `schema_v1.py`. Code paths that need a private module raise a clear error saying which part is missing.

## What is not included

- the game environment, and any code that connects to, reads or controls the game client;
- replays, the data pipeline and the tokenizer that turns game records into tokens;
- trained weights;
- tuned hyperparameters, the opponent and deck mix, the specialisation recipe, training phase rules, and the client-side action rules.

## Disclaimer

This is an independent, unofficial project. It is not affiliated with, endorsed, sponsored or specifically approved by Supercell, and Supercell is not responsible for it. *Clash Royale* is a trademark of Supercell Oy. This repository contains no game code, assets or data.

## License

No license is granted at this time: all rights reserved. You are welcome to read the code and learn from it. Open an issue if you would like to use it.
