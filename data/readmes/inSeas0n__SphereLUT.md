<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/hero-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="assets/hero-light.svg">
    <img alt="SphereLUT v2.3: Zero-Multiply K(4) Lattice-Native Qwen3-14B & Qwen2.5-7B Runtime with 8x EZ-Lattice KV" src="assets/hero-light.svg" width="100%">
  </picture>
</p>

<p align="center">
  <a href="https://github.com/inSeas0n/SphereLUT/releases"><img src="https://img.shields.io/github/v/release/inSeas0n/SphereLUT?style=flat-square&color=01AD57&label=Release" alt="Latest Release"></a>
  <a href="https://doi.org/10.5281/zenodo.25168960"><img src="https://img.shields.io/badge/Concept_DOI-10.5281%2Fzenodo.25168960-01AD57?style=flat-square" alt="Concept DOI"></a>
  <a href="https://github.com/inSeas0n/SphereLUT/actions/workflows/ci.yml"><img src="https://img.shields.io/github/actions/workflow/status/inSeas0n/SphereLUT/ci.yml?branch=main&style=flat-square&label=CI" alt="CI"></a>
  <a href="LICENSE-MIT"><img src="https://img.shields.io/badge/License-MIT_OR_Apache--2.0-01AD57?style=flat-square" alt="License: MIT OR Apache-2.0"></a>
  <a href="https://jordanendres.com/spherelut"><img src="https://img.shields.io/badge/Explorer-jordanendres.com-3085FF?style=flat-square" alt="Interactive Explorer"></a>
  <a href="https://huggingface.co/jdendres93/SphereLUT-Qwen3"><img src="https://img.shields.io/badge/HuggingFace-Qwen3--14B-FFD21E?style=flat-square&logo=huggingface&logoColor=black" alt="HuggingFace Qwen3 Checkpoints"></a>
</p>

<!-- fleet:constellation:start -->
> **[@inSeas0n Research Constellation](https://github.com/inSeas0n)** · [Pillar II · Silicon & ML](https://jordanendres.com/systems) · Related: [`lattice-simd`](https://github.com/inSeas0n/lattice-simd) · [`Cone-RaBitQ`](https://github.com/inSeas0n/Cone-RaBitQ) · [`relu-cone-packing`](https://github.com/inSeas0n/relu-cone-packing) · [Agent Index](llms.txt) · [All 16 Repos](https://github.com/inSeas0n/inSeas0n/blob/main/docs/CATALOG.md)
<!-- fleet:constellation:end -->

# SphereLUT & SpecGrammarLUT (`v2.5.0`)

**SphereLUT** is a zero-Python C++20 lattice-native LLM runtime (`CUDA sm_89` NVRTC + `Zen 5 AVX-512` + scalar) evaluating Kerdock `K(4)` weights via lookup tables with zero floating-point weight multiplications ([Preprint PDF](https://jordanendres.com/papers/spherelut.pdf)).

**`v2.5.0`** ships **certified Split-K Sink+Recency-seeded 4×-ILP sparse-value `sm_89` EZ-KV decode (`--kv-skip-tau`)** atop `v2.4`'s `BQ=16` EZ-Lattice FlashPrefill (`2.05×–2.19×` on `Qwen3-14B`) and AVX-512 `KeyWi + ZipBack + LITHE` (`52.6%` B saved, `104×` CRC32), backed by **60 audited Lean 4.36.0 theorems (`130+` positive, `+21` negative controls, 8-kernel Palomar verified)** and honest kills of `M2-ZeroByte` / `M2-PageBall` (`0/64` greedy mismatches on 30K `Qwen2.5-7B` NIAH at `τ >= 12.0`).

### Key Verified Results (RTX 4070 Ti SUPER & Ryzen 7 9800X3D)

| Benchmark / Gate | Baseline (`llama.cpp b12987` / BF16 / FP16-KV) | **SphereLUT `v2.5.0`** | Verdict |
| :--- | :--- | :--- | :--- |
| **`v2.5` `--kv-skip-tau` 4×-ILP Decode** | Dense EZ-KV (`τ=0`: `76.4` @32K; `83.3` @30K NIAH) | **`79.1–80.1 tok/s` @32K · `83.5` @30K NIAH (`τ=12`) · `0%` dense pen.** | **`0/64` 30K NIAH mm (`τ>=12`) · `0 B` spills · `M2` honest kills** |
| **`v2.4` `BQ=16` EZ-KV FlashPrefill** | `v2.3` untiled EZ-KV (`228.6 tok/s` @32K) | **`468.7 tok/s` @32K (`2.05×`) · up to `2.19×` · `68` `sm_89` kernels** | **`0 B` PTX spills · `0` `#include` · `4/4` 32K NIAH** |
| **`v2.4` `KeyWi+ZipBack+LITHE` AVX-512** | Full FP16 KV reads / ref CRC32 / scalar | **`73.7%` skip · `52.6%` B saved · `104×` PCLMUL CRC32 · `46×` ZipBack** | **`0/71,680` violations · `0.0` GQA diff · `<=1 ULP` exp** |
| **`v2.3` `Qwen3-14B` `EZ-Lattice KV`** | `FP16-KV`: `10.48 GiB` @32K (`40.6 tok/s`), OOM @64K/128K | **`6.14 GiB` @32K (`46.7 tok/s`, `+15.1%`) · `6.79 GiB` @64K · `8.07 GiB` @128K (`26.9 tok/s`)** | **`8.000×` KV · `6/6` 32K NIAH · `90%` GSM (`p=0.289`) · `0 B` spills** |
| **`v2.3` `Qwen2.5-7B` `EZ-Lattice KV`** | `FP16-KV`: `4.80 GiB` @32K (`61.7 tok/s`), `82/100` GSM | **`3.28 GiB` @32K (`79.3 tok/s`, `+28.6%`) · `548.5 pp` (`+59.3%`)** | **`4/4` 32K NIAH · `82/100` GSM (`+0.0 pp`, `p=1.0`)** |
| **`Qwen3-14B` Speed (`B=1`, 5r)** | `IQ2_XS`/`Q2_K`/`Q4_K_M`: `106–108` / `93–95` / `66–67` | **`231.6` tools · `149.9` CRANE · `123.5` chat** | **`1.14–4.30×` `llama.cpp` · `42.8–98.8×` BF16 · `0` mm** |
| **`Qwen3-14B` MATH-500 (`500`)** | `BF16*`: `71.0%` · `Q4_K_M`: `63.6%` · `IQ2_XS`: `56.4%` | **`75.00%` (`3072-JF`) · `96.72%` non-trunc (`53.0%` raw)** | **`+13.0 pp` vs BF16 (`p=0.0024`) · `+11.4 pp` vs `Q4_K_M`** |
| **`Qwen3-14B` Agent & Reason** | `IQ2_XS`: `89.8%` GSM · `79.9%` IF · `90.6%` TC (`BF16`: `92.2%`) | **`91.21%` GSM · `81.89%` IF · `93.75%` TC (`100%` sch)** | **Beats BF16 on Tools · `78.1%` CRANE · `50/50` JSON** |
| **`Qwen3-14B` `--prefix-cache`** | Cache OFF: `10,789.4 ms` (`2,771` tok, 4 turns) | **`372.7 ms` follow-up prefill (`0 B` extra VRAM)** | **`28.95×` TTFT speedup · `6.26 / 7.30 GiB` active VRAM** |
| **`Qwen2.5-7B-Inst` (`v2.1.0`)** | `llama.cpp`: `123–188 tok/s` · `IQ2_XS`: `76.6%` GSM | **`384.7` tools · `249.0` CRANE · `93.75%` TC · `83.9%` GSM** | **`2.05–3.13×` `llama.cpp` · `28.78×` TTFT · `<= 4.50 GiB`** |
| **Base `7B` / `3B` GPU & CPU** | `IQ2_XS`/`Q2_K`: `164–257` GPU / `16–46` CPU | **`304.9` (7B) / `374.5` (3B) GPU · `39.7` / `72.6` CPU** | **`1.31–1.62×` GPU · `1.59–2.00×` CPU AVX-512** |
| **Parity, Z3 & Lean 4.36.0** | FP32 PyTorch · MicroOre v2 / EZ-KV Z3 · 8 Palomar Kernels | **`<= 5.1e-5` 3-way EZ-KV · `128/128` Qwen3 · `60` Lean + `21` neg** | **`0` greedy mm · `0` `sorryAx` · 8-kernel PASS** |

*\*Footprint, Grading & Ablation Notes:* `.slm` v1 retains host-only BF16 `embed_tokens` (`0 GiB` VRAM) and GPU-resident BF16 `lm_head` (`1.45 GiB` on 14B): `Qwen3-14B 5x K(4)` uses **`2.5625 bpd` body**, **`5.39 GiB` GPU weights**, **`6.26 GiB` active VRAM** standalone / **`7.30 GiB`** with `0.6B` draft (`4K FP16-KV`), and **`6.84 GiB` disk** (`IQ2_XS`: `4.37 GiB`, `Q2_K`: `5.36 GiB`, `Q4_K_M`: `8.38 GiB`). `MATH-500` runs at `max_tokens=4096` with strict visible-answer-only grading (`bf16_ref` uses `ADAPTIVE_MATH100`: `N=100` stratified `20/level` L1..L5, verified `3/3` vs PyTorch). Opt-in `--kv-mode ezlattice` (`64.0 B`, `8.000×`) recovers `+40.0 pp` on `Qwen3-14B GSM8K-100` over `v2.2`'s experimental `kvhist20` (`90%` vs `50%`, `KL = 0.0621` vs `0.9462`, `15.2×` reduction) while accelerating `32K` prefill (`+51–59%`) and decode (`+15–29%`); `--kv-mode fp16` stays default for short `<= 4K` sessions. See [`docs/BENCHMARKS.md`](docs/BENCHMARKS.md).

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/pareto-runtime-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="assets/pareto-runtime-light.svg">
    <img alt="SphereLUT v2.2 Qwen3-14B and Qwen2.5 GPU and CPU Decode Frontier vs llama.cpp" src="assets/pareto-runtime-light.svg" width="100%">
  </picture>
</p>

## 60-Second Quickstart & Verification

```bash
# 1. Build zero-Python C++20 runtime (Windows MSVC: pass --config Release)
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release -DSPHERELUT_NATIVE=ON && cmake --build build --config Release -j 4

# 2. Long-context 64K/128K Qwen3-14B with 8.000x EZ-Lattice KV (6.79 GiB @64K / 8.07 GiB @128K)
./build/spherelut-cli --model qwen3_14b_k4_5st_2.56b_qat.slm \
  --backend cuda --kv-mode ezlattice --kv-calib results/v2_3/qwen3_14b.ezkv \
  --max-context 65536 --thinking auto --prefix-cache --serve --port 8080

# 3. Speculative Qwen3-14B OpenAI server (short-ctx 231.6 tok/s tools, CRANE, reasoning_content)
./build/spherelut-cli --model qwen3_14b_k4_5st_2.56b_qat.slm \
  --draft-model qwen3_0p6b_k4_8st_4.06b.slm --draft-k 2 \
  --backend cuda --kv-mode fp16 --head-mode fp16 --draft-head-mode mips10 \
  --thinking auto --prefix-cache --serve --port 8080

# 4. Verify 60 audited Lean 4.36.0 theorems (+ 21 neg controls) & pytest
cd lean && lake env lean -D warningAsError=true -D warn.sorry=true Challenge.lean && cd ..
pytest tests/ -q
```

## Deep-Dive Documentation

- **Benchmarks & Silicon Scorecards:** [`docs/BENCHMARKS.md`](docs/BENCHMARKS.md) · **CLI & Architecture:** [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md)
- **Releases:** [`v2.5.0`](docs/v2.5.0_release_notes.md) · [`v2.3.0`](docs/v2.3.0_release_notes.md) · [`v2.2.0`](docs/v2.2.0_release_notes.md) · [`v2.1.0`](docs/v2.1.0_release_notes.md) · [`v2.0.0`](docs/v2.0.0_release_notes.md) · [`v1.1.0`](docs/v1.1.0_release_notes.md) · **Paper:** [`paper/main.tex`](paper/main.tex) ([PDF](https://jordanendres.com/papers/spherelut.pdf))
- **Checkpoints & Index:** [HF Qwen3](https://huggingface.co/jdendres93/SphereLUT-Qwen3) · [HF Qwen2.5 Instruct](https://huggingface.co/jdendres93/SphereLUT-Qwen2.5-Instruct) · [HF Qwen2.5 Base](https://huggingface.co/jdendres93/SphereLUT-Qwen2.5) · [`llms.txt`](llms.txt) · [`AGENTS.md`](AGENTS.md) · [`SHA256SUMS.txt`](SHA256SUMS.txt) · Concept DOI [`10.5281/zenodo.25168960`](https://doi.org/10.5281/zenodo.25168960)

<details>
<summary>BibTeX Citation (SphereLUT)</summary>

```bibtex
@software{endres2026spherelut,
  author    = {Jordan D. Endres},
  title     = {SphereLUT and SpecGrammarLUT: Zero-Mul K(4) Lattice-Native LLM Runtime, 8x EZ-Lattice KV-Cache, Speculative Tool-Calling, Native Thinking CRANE & Lean 4.36.0 Proofs},
  year      = {2026},
  month     = dec,
  version   = {2.5.0},
  publisher = {Zenodo},
  doi       = {10.5281/zenodo.25168960},
  url       = {https://doi.org/10.5281/zenodo.25168960}
}
```

</details>

## Licensing & Attribution

- **Code & Lean 4:** `MIT OR Apache-2.0` ([MIT](LICENSE-MIT), [Apache-2.0](LICENSE-APACHE)) · **Data:** `CC0-1.0` ([CC0](LICENSE-DATA-CC0)) · **Paper:** `CC-BY-4.0` ([CC-BY](LICENSE-PAPER-CCBY4)) · **`.slm` Checkpoints:** `Apache-2.0`.
- **Author:** Jordan D. Endres — Independent Researcher ([jordanendres.com](https://jordanendres.com) · [ORCID `0009-0007-1081-324X`](https://orcid.org/0009-0007-1081-324X) · [jdendres93@gmail.com](mailto:jdendres93@gmail.com)).

*AI Assistance:* Developed with Gemini 4 Neon xHigh; all math, Lean 4 / Z3 proofs, and benchmarks are independently machine-verified and human-reviewed.

*Affiliation Disclaimer:* Independent research by Jordan D. Endres; not affiliated with, endorsed by, sponsored by, or officially connected to Google LLC, Google DeepMind, Alphabet Inc., or Springer Nature / Nature Portfolio. Preprints are self-published independent technical reports; any references to Gemini or Google products denote third-party tools used or evaluated, and all trademarks belong to their respective owners.
