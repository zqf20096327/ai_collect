# Choir

![Choir-1.15B Toroid Transformer](assets/choir_toroid_x_hero.jpg)

**Choir-1.15B** is a `1,145.4M`-parameter recurrent plural language model (`Toroid Transformer v2 + Nine Coupled SwiGLU Muses`) built from just **`10` unique transformer layers** (`520.2M` shared trunk + nine `69.2M` private SwiGLU specialists), trained on `~23.5B` developmentally ordered tokens (`~1.0e20` FLOPs, `<$250` on indie compute), alongside a native C++/CUDA + Qt6 studio for plural language models (building on [Kotodama Strands](https://huggingface.co/LuxiaSL/kotodama-strands-500m)).

- **Weights (`Choir-1.15B-Base` & `Choir-1.15B-Muses-Chat`):** [huggingface.co/Multiqueue/choir-1.15b](https://huggingface.co/Multiqueue/choir-1.15b)
- **520M Foundation Trajectory (83 checkpoints):** [huggingface.co/Multiqueue/choir-toroid-520m](https://huggingface.co/Multiqueue/choir-toroid-520m) & [choir-toroid-520m-surgical](https://huggingface.co/Multiqueue/choir-toroid-520m-surgical)
- **Full Writeup, Interactive 9-Muse Outputs, & Pareto Benchmarks:** [azoa.online/writing/choir-and-the-toroid-transformer.html](https://azoa.online/writing/choir-and-the-toroid-transformer.html)
- **Native C++/CUDA Runner & Live 3×3 Xenobrane Observatory:** [github.com/MLTQ/Autobrane](https://github.com/MLTQ/Autobrane)

---

## Choir-1.15B Data-Flow & Highlights

![Choir-1.15B Technical Data-Flow Diagram](assets/choir_toroid_dataflow_x.png)

- **Strict science & reasoning Pareto frontier (`5B` to `300B` tokens):** On byte-identical zero-shot scoring (`choir800m/pareto_benchmark.py`, `SR-6` = ARC-E, ARC-C, PIQA, WinoGrande, SciQ, OpenBookQA), `Choir-520M` (`5.2B` tok) reaches `47.43%` (ahead of `OLMo-2-1B@21B`'s `46.83%`), and **`Choir-1.15B`** (`23.4B` tok, `1.0e20` FLOPs) reaches **`50.90%`** — beating `OLMo-2-1B@21B` (`+4.07 pp`), `kotodama-strands-500m@25B` (`+6.33 pp`), `Pythia-1.4B@25B` (`+6.47 pp`), and full `300B`-token `Pythia-1.4B` (`49.90%`) on `13×` fewer tokens and `25×` fewer FLOPs.
- **Monotonic test-time depth scaling on identical weights:** Dialing toroidal passes `N = 1 → 6` (`10L → 40L` on the same 10 unique layers) lifts SciQ (`50.0% → 54.4%`), LAMBADA (`31.6% → 38.2%`), and WikiText-103 BPB (`1.1527 → 1.0946`) with zero weight changes.
- **Negative fronting tax & zero-supervision specialization:** Enabling all nine coupled SwiGLU Muses improves over the frozen trunk on 8 of 9 evaluated metrics, routes `65.5%` of validation math to `Urania + Polyhymnia` with zero routing labels, and puts **Solo Urania** (`589M` active params) #1 of 9 on SciQ at `57.0%`.
- **Exact per-`(pass, layer)` KV-caching:** Serves at `~80 tok/s` full 9-Muse BF16 Choir in [Autobrane](https://github.com/MLTQ/Autobrane) (`max |Δlogits| = 4.8e-5` vs. uncached).

### Quickstart (`Choir-1.15B`)
```bash
huggingface-cli download Multiqueue/choir-1.15b --include "chat_muses/*" --local-dir ./checkpoints/choir-1.15b-chat-muses
python3 choir800m/chat_cli.py --ckpt ./checkpoints/choir-1.15b-chat-muses --mode choir --passes 4
# Reproduce the 12-task Pareto benchmark suite:
python3 choir800m/pareto_benchmark.py --help
```

---

## Native C++/CUDA + Qt6 Desktop Studio

Zero Python. Zero PyTorch. Zero virtualenvs. Everything — SafeTensors mmap loading, SmolLM2 byte-level BPE tokenization, custom BF16/FP32 CUDA + cuBLAS forward & KV-cached decode kernels, 3D Optical Lenses, Per-Strand Affect steering, EGV Levers, native CUDA two-stage `grow_strands` training with `libpoppler-cpp` PDF ingestion, an embedded HTTP API (`--serve`), and an 8-tab Qt6 Quick desktop UI — compiles into a single **~1.7 MB** native binary (`/usr/bin/choir`).

---

## Multi-Filament Euler Toroidal Transformer

Choir extends Kotodama Strands with **weight-tied vertical ODE looping** ($\Delta t = \frac{1}{N-1}$) atop the horizontal braided strands, supporting both **Multi-Filament Braided Tori** (`strand`: $K$ individuated vertical loops over `L18..L29` coupled laterally by 4 `StrandLink`s on every lap before a single `L30` merge) and **Pinched Consensus Torus** (`torus`: `L30 → L10` consensus re-entry).

![Choir Multi-Filament Euler Toroidal Transformer — Grab, Drop, Glue Data-Flow Diagram](docs/toroidal_choir_gdg.svg)

For **Choir-520M**, the [Toroid v2 data flow](docs/toroid-v2-architecture.svg) shows how the six-layer core repeats between a two-layer prelude and coda. The [Nine-Muse diagram](docs/muse-coupling-ring.svg) shows the optional overlay’s directed links and per-Muse validation results.

---

## Architecture Highlights

- **Exact Kotodama Strands Math in Native CUDA (`kernels.cu`, `choir_engine.cpp`)**:
  - 40-layer GQA (`8Q / 4KV`, `d=1024`, `FFN=2816` SwiGLU, `QK-norm`, half-split FP32 `RoPE` $\theta=500000$, tied BF16 embeddings).
  - **Block Attention Residuals** (`[0, 4, 10, 18, 30, 36]`) with fused **2-step Simplex Energy Routing** (`rank=32`).
  - **`StrandDelta`** (`L10..L29`, rank 96 on `o, gate, up, down`) via strided batched cuBLAS GEMMs (`A`/`B` + `A_grow`/`B_grow`).
  - **Joint `StrandLink`** (`L11, 15, 19, 23, 26, 29`, `partners="all"`, tick-RoPE $\theta=10000$, `src_k`, `trunk_k`, gated values, null slot, `strand_hear`, `value_off`, exact `record_mass`).
  - **`StrandMerge`** (`L30`, smoothed softmax / `present` subset / manual `mix` voice dial).
  - **Full $O(T)$ KV Caching** across all 40 transformer layers **and** all 6 `StrandLink` layers for fast fronted & multi-self decoding.
- **Direct HuggingFace Cache + Auto-Download**: Reads `~/.cache/huggingface/hub/models--LuxiaSL--kotodama-strands-500m` directly via zero-copy `mmap` SafeTensors (and downloads `main`, `shared`, `private`, `trunk`, `ctrl` over HTTPS automatically if not yet cached).
- **8-Tab Native Desktop Workbench (Qt6 Quick + Omarchy live theme)**:
  1. **`[1] WEAVE`** — Real-time token streaming colored by winning self at Merge `L30`, live Voice Dial, and 4-way causal lesion matrix (`plain` vs `live` vs `cut` vs `no_deltas`).
  2. **`[2] SELVES`** — Multi-Self Memory Lab: give each self its own branch text & tick clock (`-1` trunk, `0/1/2` branches), inspect next-token recall & parallel continuations.
  3. **`[3] LINKS`** — Interactive $K \times K$ `strand_hear` matrix, `value_off` switches, and 6-layer live `LinkMassCanvas` attention-mass heatmaps.
  4. **`[4] LEVERS`** — Native CUDA orthogonal EGV Bank (`V7`, `Vrep⊥V7`, `Vmargin⊥`, `Veos⊥`) + `RankMe` / anisotropy geometric health telemetry.
  5. **`[5] LOGS`** — Live native CUDA engine console & embedded HTTP API status.
  6. **`[6] GROW`** — Native CUDA two-stage `grow_strands` trainer (`A_grow`, `B_grow`, `strand_embed_grow`, `StrandMerge`), `libpoppler-cpp` PDF/MD/TXT corpus reader with SHA1 cache & dotfile filtering, native `xdg-desktop-portal` file/folder picker, and live loss chart.
  7. **`[7] LENS`** — Interactive 3D **Surprisal Sphere** (3D PCA/SVD paths for every strand + Whole spine), Surprisal Waveform, Depth Bifurcation Ribbon (`L0→L39`), and Cohesion Matrix (cosine similarity + next-token JS divergence).
  8. **`[8] AFFECT`** — 8-axis contrastive Affect Bank (`warmth`, `curiosity`, `urgency`, `playful`, `certainty`, `melancholy`, `poetic`, `defiance`) across `L14, 18, 22, 26` with independent per-strand emotional steering and ensemble presets.

---

## Build & Install

### Dependencies (Arch Linux / Omarchy)
- `qt6-base`, `qt6-declarative`, `qt6-wayland`
- `cuda` (`/opt/cuda/bin/nvcc`, `libcudart`, `libcublas`)
- `poppler` (`libpoppler-cpp` for native PDF parsing)

### Compile Single Binary
```bash
./desktop/bin/build
```
This compiles `desktop/build/choir` (~1.7 MB, targeting `sm_75` and `sm_89`; edit `desktop/choir.pro` to add other CUDA SM architectures).

### Install as Arch Package (`/usr/bin/choir` + App Launcher Entry)
```bash
./desktop/bin/install
```

### Run
- **Desktop Studio**: `choir` (or launch **Choir** from your app launcher). Click **LAUNCH** in the top bar to load `kotodama-strands-500m@main` directly into CUDA memory (~1s).
- **Headless OpenAI + Strands API Server**:
  ```bash
  choir --serve --host 127.0.0.1 --port 8011 --revision main
  ```
  Endpoints: `/health`, `/v1/state`, `/v1/models`, `/v1/chat/completions`, `/v1/weave`, `/v1/selves`, `/v1/lesion`, `/v1/lens/trace`, `/v1/affect`, `/v1/affect/build`, `/v1/egv/build`, `/v1/strands`, `/v1/levers`, `/v1/model/switch`.

---

## Keyboard Shortcuts
- `1`–`8`: Switch tabs (`WEAVE`, `SELVES`, `LINKS`, `LEVERS`, `LOGS`, `GROW`, `LENS`, `AFFECT`)
- `L`: Launch / reload model
- `D`: Toggle right-hand control deck
- `?`: Show shortcut help
- `Ctrl+Q`: Quit

---

## License
MIT License — see [LICENSE](LICENSE).
