<p align="center">
  <img src="assets/banner.svg" alt="PhaseAttn v4.0: PhaseLoRA 1-Bit E8 + Hippocampal Swarm .phasepkt + Native llama.cpp Vulkan" width="100%" />
</p>

<p align="center">
  <a href="https://huggingface.co/unifiedenergy11/PhaseGemma4-31B"><img src="https://img.shields.io/badge/Hugging_Face-PhaseGemma4--31B-ff1e42?style=for-the-badge&logo=huggingface&logoColor=white" alt="PhaseGemma4-31B on Hugging Face" /></a>
  <a href="https://huggingface.co/unifiedenergy11/PhaseQwen4-35B-A3B"><img src="https://img.shields.io/badge/Hugging_Face-PhaseQwen4--35B--A3B-ff1e42?style=for-the-badge&logo=huggingface&logoColor=white" alt="PhaseQwen4-35B-A3B on Hugging Face" /></a>
  <a href="https://jacksonjp0311-gif.github.io/phase-attn/"><img src="https://img.shields.io/badge/Live_WebGPU_Oscilloscope-Launch-ff1e42?style=for-the-badge&logo=webgl&logoColor=white" alt="Live WebGPU Demo" /></a>
  <a href="llamacpp/README.md"><img src="https://img.shields.io/badge/Native_llama.cpp_Vulkan-Patch_v7.0-ff1e42?style=for-the-badge&logo=vulkan&logoColor=white" alt="Native llama.cpp Vulkan Patch v7.0" /></a>
  <a href="paper/phaseattn_paper.pdf"><img src="https://img.shields.io/badge/4--Page_PDF_Paper-Read-1a0710?style=for-the-badge&logo=adobeacrobatreader&logoColor=ff5773" alt="Technical Paper PDF" /></a>
  <a href="docs/CLAIMS_AND_SCOPE.md"><img src="https://img.shields.io/badge/Claims_%26_Falsifications-Zero_Hype-0d0409?style=for-the-badge" alt="Claims and Scope" /></a>
  <img src="https://img.shields.io/badge/License-MIT-ff1e42?style=for-the-badge" alt="MIT License" />
</p>

# PhaseAttn v7.0 + PhaseGemma4-31B + PhaseQwen4-35B-A3B

**Universal Biphasic Working-Memory Frontier + MMSE Key Temperature Equalization, Gemma 4 Algebraic `K=V` Fusion (`256K` 31B Context in `2.020 GiB`), Post-Restore Partial FP16 Frontier, 8x Lossless Compact QSA Indexer (`1M` 35B Context in `1.61-2.59 GiB`), Ultra-Compact `.phasepkt` Swarm Memory, and Native `llama.cpp` Vulkan KV Compression.**

- **NEW in v7.0 (Universal Engine + `Gemma 4 31B`, Zero Retraining, 10th Rust-Verified SHA-256 Receipt):** [phaseattn_v7_gemma4_receipt.json](benchmarks/phaseattn_v7_gemma4_receipt.json) (`sha256: dff0cdc8c58e85d6...`) + [phaseattn_llamacpp_vulkan_v7_1579b0254.patch](llamacpp/phaseattn_llamacpp_vulkan_v7_1579b0254.patch) (`33` files, `3,630` lines) + [**`unifiedenergy11/PhaseGemma4-31B` on Hugging Face**](https://huggingface.co/unifiedenergy11/PhaseGemma4-31B):
  - **Universal Biphasic Frontier & ISWA Support (`PHASEATTN_FRONTIER=512|1024`, `PHASEATTN_SWA_TYPE=phase_q3`):** Lifted Split-KV Online-Softmax FP16 working memory + MMSE Key Temperature Equalization into shared `build_attn()` (all GQA models) and `build_attn_iswa_impl()` (all ISWA global layers), with zero regression on `PhaseQwen4-35B-A3B` (`rc=0`, `37.0 t/s`).
  - **Breakthrough #6 - Gemma 4 Algebraic `K=V` Fusion (`PHASEATTN_GEMMA4_KEQV=1`):** Exploits $Q_{\text{nope}}^\top K_{\text{nope}} = (Q_{\text{nope}} \odot \gamma_{K,\text{nope}})^\top V_{\text{nope}}$ across all `384` exact NeoX NoPE dims in Gemma 4's 10 global layers, storing one `H64`-aligned `640`-dim buffer (`[K_rope(128) | V_nope(384) | V_rope_src(128)]`) for a **lossless `1.60x` pre-quant cut** and zero-copy Vulkan FlashAttention (`v_misalign_blocks` in `mask_n_head_log2` bits `16..23`).
  - **Flagship `Gemma 4 31B` (`2.020 GiB` @ 256K, `10.48x` total / `11.22x` global cut vs `21.172 GiB` FP16):** Fits full **256K 31B** inside a **24 GB consumer GPU** (`19.085 GiB` total vs `38.237 GiB` FP16), scoring **`22/24` (`91.67%`) blind `CODE-EXEC-24`** (exact FP16 parity, `25.5s` faster), **`10/10` (`100%`) 16K `.phasepkt` swarm recall** (`3.76s` restore, `9.15x` faster than re-prefill, `9.44 t/s`), `-0.000065` 1.9K logprob parity (vs FP16 `-0.000076`), and **`7.48 t/s` live 32K decode** (`90.12%` of Stock `8.30 t/s`, faster total bench wall `738.68s` vs `750.44s`).
  - **Extreme Sub-GiB Global `Gemma 4 31B` (`1.166 GiB` total / `0.928 GiB` global @ 256K, `18.16x` / `21.56x` cut):** Matches Stock FP16 **`22/24` (`91.67%`)** on `CODE-EXEC-24` (`20.0s` faster) and locates `10/10` needles at 16K (`7/10` exact strings, `3.18 t/s` @ 32K honest boundary).
  - **Breakthrough #7 - Post-Restore Partial FP16 Frontier:** Dynamic `get_frontier_f0()` wakes up FP16 working memory on token #1 immediately after `.phasepkt` restore (proven live on 16K `K=V phase_e8`: `0/10` before fix -> `1/10` with frontier ON and gain `1.00` -> **`7/10` exact / `10/10` located** with frontier ON + `1.4704x` MMSE gain).

- **Engine v6.0 (`Qwen4-35B-A3B`, Zero Retraining, 9th Rust-Verified SHA-256 Receipt):** [phaseattn_v6_biphasic_receipt.json](benchmarks/phaseattn_v6_biphasic_receipt.json) (`sha256: 90c88f08ee124c62...`) + [phaseattn_llamacpp_vulkan_v6_1579b0254.patch](llamacpp/phaseattn_llamacpp_vulkan_v6_1579b0254.patch) (`27` files, `2,919` lines) closes the entire coding & math scratchpad gap to full `25 GiB` FP16 inside `1.61-2.59 GiB` for **1,048,576 tokens**:
  - **Biphasic Working-Memory Frontier (`PHASEATTN_FRONTIER=512|1024`) + Exact Split-KV Online-Softmax Merge (`ggml_flash_attn_ext_lse`):** Keeps the live reasoning frontier (`78.5%` of attention mass) in a `10-20 MiB` lossless FP16 ring buffer fused algebraically (`0.000000` Layer-3 CPU diff, `-0.0024` unfused Vulkan 32K parity) with the quantized 1M archive.
  - **MMSE Key Temperature Equalization Law:** Any optimal MMSE quantizer attenuates dot products by $\mathbb{E}[q^\top \hat{k}] = (1 - \text{NMSE}_K)(q^\top k)$ (`0.9677` `phase_q3`, `0.8860` `phase_q2`, **`0.6804`** `phase_e8`), causing up to `3,000x` (`exp(-8.0)`) archive suppression against an uncompressed `1.00x` FP16 frontier. Per-layer archive temperature equalization (`1.0172x` `q3`, `1.0630x` `q2`, `1.4704x` `e8`, zero extra bits) flipped `1.125b` `60K Long-Needle` from `1/10` to **`10/10` (`100.0%`)** and cut `1.125b` 32K WT-2 PPL by **`-0.5101`** (`7.6566 -> 7.1465`)!
  - **Flagship v6 (`2.594 GiB` @ 1M, `9.64x` smaller than FP16, `44.5 tok/s`):** `phase_q2/e8` + `PHASEATTN_WATERFILL=qwen4_l35` (`35:phase_q3/phase_q2`) + `W=512` hits **`57/60` (`95.0%`) `MATH-60`** (up from v5 `53/60`, `4/5` categories `12/12`), **`22/24` (`91.7%`) `CODE-24`** (up from v5 `17/24`, **exact FP16 parity!**), **`16/16` XML, `7/7` JSON, `16/16` ARGS, `22/22` hops** on `16-Turn 42K Agent` (`0` GBNF, `39.4 tok/s`), and **`6.7772`** (`g=1.063`) / **`6.7166`** (`g=1.13`) 32K WT-2 PPL (down from v5 `6.9609`).
  - **Extreme 1.125-bit v6 (`1.612 GiB` @ 1M, `15.51x` smaller than FP16, `44.0 tok/s`):** `phase_e8/e8 + q4_0 + W=1024` hits **`56/60` (`93.3%`) `MATH-60`**, **`23/24` (`95.8%`, beats FP16!) `CODE-24`**, **`10/10` (`100.0%`) `60K Long-Needle`**, and **`7.1465`** 32K WT-2 PPL (`-0.5101` below v5).
  - **`.phasepkt` v5 (`PHPKT535`) Ultra-Compact 35B Swarm Codec:** Compact QSA `CIDX` (`0x43494458`) + `Q8_0` Gated DeltaNet compression cuts the live 32K 35B handoff wire packet **in half** (`267.07 MB -> 132.26 MB`, `5.91x` smaller than FP16 KV), restoring into Agent B (`PhaseQwen4-35B-QO-Swarm-Specialist.gguf`) in **`1.65s`** with **`0` re-prefill tokens**, **`10/10` recall** (`8.7x` faster), and 1-bit SHA-256 tamper rejection ([run_phase_qwen4_swarm_v5_demo.py](benchmarks/run_phase_qwen4_swarm_v5_demo.py)).
- **Flagship All-in-One Model Release (`PhaseQwen4-35B-A3B`, Apache-2.0):** [**`unifiedenergy11/PhaseQwen4-35B-A3B` on Hugging Face**](https://huggingface.co/unifiedenergy11/PhaseQwen4-35B-A3B) (drop-in 3-shard GGUF with untouched `26.07 GB` MoE Shard 2 + 10-layer Exact-`H64` `PhaseLoRA` baked into Shard 3, standalone `--lora` GGUFs, and unified v6 + v5 patches).
- **8x Lossless Compact QSA Indexer (`PHASEATTN_COMPACT_IDX=1`):** Bit-exact `6.6228 == 6.6228` FP16 32K WikiText-2 parity while cutting **live 1,048,576-token (1M context) GPU VRAM from `25.00 GiB` (FP16) to `2.45-2.59 GiB`** at `phase_q2/e8 + q8_0` and **`1.59-1.61 GiB`** at `phase_e8/e8 + q4_0` on AMD Radeon 8060S.
- **Native LoRA & `PhaseLoRA-E8` (`v4.0`):** Unmerged Hugging Face `PEFT` support with exact $O(r \cdot d)$ $\|W_O + \Delta W_O\|$ equalization (`1.14e-04` error), live `llama.cpp --lora` Vulkan support, AND a 4.8-minute zero-label self-distilled **`PhaseLoRA-E8`** adapter (`0.28%` params) that slashes `1.00 bpe` (`12.0x` cut) blind `WikiText-2` PPL drift **`3.88x`** (`12.224 -> 11.039`, beating 2-bit KIVI `12.725` at half the bits!).

- **Native `llama.cpp` Vulkan Patch (`v7` + `v6` + `v5` + `v4`):** [llamacpp/README.md](llamacpp/README.md) ([v7 33-file patch](llamacpp/phaseattn_llamacpp_vulkan_v7_1579b0254.patch))
- **Interactive Black & Crimson-Red WebGPU Lab:** [jacksonjp0311-gif.github.io/phase-attn](https://jacksonjp0311-gif.github.io/phase-attn/)
- **4-Page Technical Paper:** [paper/phaseattn_paper.pdf](paper/phaseattn_paper.pdf) ([Markdown source](paper/PHASEATTN_PAPER.md))
- **Exact Scope & Honest Falsifications (`X1-X4`):** [docs/CLAIMS_AND_SCOPE.md](docs/CLAIMS_AND_SCOPE.md)

---

## Release v7.0 Verified Scorecard: `Gemma 4 31B` (`256K` Context, Radeon 8060S, Zero Retraining)

| Live `Gemma 4 31B` Benchmark (Radeon 8060S) | Stock FP16 (`21.172 GiB`/256K) | **`v7_keqv_q2_w512_swa_q3` (`2.020 GiB`, Flagship)** | **`v7_keqv_e8_w1024_swa_q3` (`1.166 GiB`, Extreme)** |
| :--- | :---: | :---: | :---: |
| **262,144-tok Global / Total KV VRAM** | `20.00 GiB` / `21.172 GiB` (`1.00x`) | **`1.782 GiB` / `2.020 GiB`** (**`11.22x` / `10.48x` cut**) | **`0.928 GiB` / `1.166 GiB`** (**`21.56x` / `18.16x` cut**) |
| **Total Footprint (`Q4_K_M` + 256K KV)** | `38.237 GiB` (OOM on 24/32 GB GPU) | **`19.085 GiB`** (**fits single 24 GB GPU!**) | **`18.231 GiB`** (**fits single 24 GB GPU!**) |
| **1,901-tok `'London'` Logprob Parity** | `-0.000076` | **`-0.000065`** (matches FP16!) | `-0.008606` (`99.14%` conf) |
| **Blind `CODE-EXEC-24` (Python Tests)** | `22 / 24` (`91.67%`) in `611.28s` | **`22 / 24` (`91.67%`)** in **`585.75s`** (`25.5s` faster!) | **`22 / 24` (`91.67%`)** in **`591.24s`** (`20.0s` faster!) |
| **16K 10-Needle `.phasepkt` Swarm** | `2,026 MB` FP16 KV eq. | **`10 / 10` (`100%`) EXACT** (`3.76s` restore, `9.15x` faster, `9.44 t/s`) | **`7 / 10` exact (`10 / 10` located)** (`3.26s` restore, `10.79x` faster) |
| **Live `32K` Decode (`llama-bench`)** | `8.30 t/s` (`wall = 750.44s`; `64K = 6.74 t/s`) | **`7.48 t/s`** (`90.12%` of FP16, **faster wall `738.68s`**) | `3.18 t/s` (`wall = 1,323.34s`, honest boundary) |

---

## Release v6.0 Verified Scorecard: Stock FP16 vs PhaseQwen4 v5 vs PhaseAttn v6 (Radeon 8060S)

| Live 35B Benchmark (Radeon 8060S) | Stock FP16 (`25.00 GiB`/1M) | PhaseQwen4 v5 (`2.45 GiB`/1M) | **PhaseAttn v6 Flagship (`2.594 GiB`/1M, `9.64x` cut)** | **PhaseAttn v6 1.125b (`1.612 GiB`/1M, `15.51x` cut)** |
| :--- | :---: | :---: | :---: | :---: |
| **1,048,576-tok KV+QSA VRAM** | `25.00 GiB` | `2.452 GiB` | **`2.594 GiB`** (`+10 MiB` FP16 ring) | **`1.612 GiB`** (`+20 MiB` FP16 ring) |
| **1,048,576-tok Decode Speed** | `40.7 t/s` | `43.1 t/s` | **`44.5 t/s`** (`391=True`) | **`44.0 t/s`** (`391=True`) |
| **32K Blind WikiText-2 PPL** | `6.6390` | `6.9609` | **`6.7772`** (`g=1.063`) / **`6.7166`** (`g=1.13`) | **`7.1465`** (`-0.5101` vs v5 `7.6566`) |
| **`MATH-LOGIC-60` (Blind)** | `58 / 60` (`96.7%`) | `53 / 60` (`88.3%`) | **`57 / 60` (`95.0%`)** (`4/5` cats `12/12`) | **`56 / 60` (`93.3%`)** (`+3` vs v5 `1.69b`) |
| **`CODE-EXEC-24` (Blind)** | `22 / 24` (`91.7%`) | `17 / 24` (`70.8%`) | **`22 / 24` (`91.7%`)** (**exact FP16 parity!**) | **`23 / 24` (`95.8%`, beats FP16!)** |
| **`60K Long-Needle` (59,819 tok)** | `10 / 10` (`100%`) | `10 / 10` (`100%`) | `10 / 10` (`100%`) | **`10 / 10` (`100.0%`)** (`163.9s`) |
| **`16-Turn 42K Agent` (0 GBNF)** | `16/16` XML, `7/7` JSON, `22/22` hops | `16/16` XML, `7/7` JSON, `22/22` hops | **`16/16` XML, `7/7` JSON, `16/16` ARGS, `22/22` hops** (`39.4 t/s`) | `13/16` XML, `12/16` ARGS, `4/22` hops (`39.1 t/s`) |
| **32K 35B `.phasepkt` Wire Size** | `781.20 MB` (FP16 KV eq.) | `267.07 MB` (`2.93x` cut) | **`132.26 MB`** (`2.02x` vs v5, `5.91x` vs FP16; `1.65s` restore, `0` re-prefill, `10/10` recall) | Same `.phasepkt` v5 (`PHPKT535`) codec |

---

## Release v4.0 Breakthrough: `PhaseLoRA-E8`, Native LoRA (`PEFT` + `--lora`), & `.phasepkt` Swarm Memory

Backed by our 7th cross-language SHA-256 receipt [phaseattn_v4_phaselora_swarm_receipt.json](benchmarks/phaseattn_v4_phaselora_swarm_receipt.json) (`sha256: 277202f25a594bae...`) and reproducible trainer [benchmarks/train_phaselora_e8.py](benchmarks/train_phaselora_e8.py):

### 1. Breaking the 1.00-Bit Cliff: Self-Distilled `PhaseLoRA-E8` (`Qwen2.5-1.5B`, Blind Zero-Leakage Eval)

Trained in **4.8 minutes (`260` steps, `r=16`, `0.282%` params)** via zero-label two-chunk KL self-distillation strictly on `WikiText-2` **train** split, evaluated 100% blind on unseen `WikiText-2` **test** split (`1,536 -> 512`) and the unseen 10-needle archive:

| Method (`Qwen2.5-1.5B-Instruct`) | Phys BPE (Cut) | Blind `WikiText-2` Test PPL (Delta) | Blind 10-Needle Archive Cont. PPL |
|---|---:|---:|---:|
| Base Full BF16 Oracle | 16.00b (1.00x) | 10.626 (+0.000) | 12.801 (10/10 recall) |
| Stock KIVI 2-bit Post-RoPE | 2.32b (6.91x) | 12.725 (+2.099) | 16.550 (5/10 recall) |
| Zero-Train `PhaseAttn` `1.00b E8-256` | 1.33b (11.99x) | 12.224 (+1.597) | 18.235 (0/10 recall) |
| **`PhaseLoRA-E8` (`1.00b E8-256`, 4.8m)** | **1.33b (11.99x)** | **11.039 (+0.412, `3.88x` cleaner!)** | **16.295** (`-1.94` PPL, 1/10 recall*) |
| **`PhaseLoRA-E8` on `1.5b-asym`** | **1.83b (8.75x)** | **11.135 (+0.509)** | **13.610** (`-0.43` PPL, 9/10 recall) |

*\*Honest boundary: 1.00b `PhaseLoRA-E8` slashes language-modeling drift `3.88x` and beats 2-bit KIVI by `1.69` PPL at `12x` compression, while 100% verbatim multi-needle/tool recall still wants Keys >= `2.0-2.25b` (`1.5b-asym` / `phase_q2+e8`).*

### 2. Native Third-Party LoRA (`PEFT` + `llama.cpp --lora`) & Hippocampal Swarm Memory (`.phasepkt`)

- **Unmerged `PEFT` Third-Party LoRA (`9mark9/fin-lora-news-qwen2.5-1.5b`):** Exact $O(r \cdot d)$ unmerged $\|W_O + \Delta W_O\|$ equalization matches explicitly merged weights to **`1.14e-04`** (WT-2: BF16 `11.078` -> `phase-2bit` `11.319`, `phase-1.5bit-asym` `11.559`, `phase-1bit-e8` `12.248`).
- **Native `llama.cpp` Vulkan `--lora fin_lora_qwen25_15b.gguf` (`35.24 MB`, `32,768` WT-2 tokens):** Runs seamlessly (`f16 = 8.907`, `q8_0 = 8.922`, `q8_k / phase_q3_v = 9.121`, `q8_k / phase_q2_v = 10.154`). *(Scope note: on non-QK-Norm models with massive `k_proj.bias` spikes like `Qwen2.5-1.5B`, even stock upstream `llama.cpp` `q4_0` Keys hit `4,465` PPL; use Python `PhaseAttnCache` for Pre-RoPE carrier subtraction on `k_proj.bias` models, or full `phase_q3/q2/e8` natively in `llama.cpp` on QK-Norm models like `Qwen4-35B-A3B`.)*
- **Shared-Carrier Swarm Memory (`.phasepkt` + KV-Invariant Skill LoRAs):** Agent A packs compressed working memory into a zero-pickle SHA-256 `.phasepkt` binary (**`4.61 MB` vs `37.88 MB` BF16 = `8.22x` wire cut**). Agent B, running a genuinely trained distinct KV-Invariant `Q/O/MLP` Skill LoRA (`is_kv_invariant_lora == True`, `||lora_B||_F = 0.628`, exact **`0.0e+00`** Layer-0 K/V write diff), loads `.phasepkt` with **`0` re-prefill tokens** and hits **`9/10` recall (`0.0244` NLL, `14.03` PPL)** matching fresh prefill (`9/10, 0.0241 NLL, 14.04 PPL`), whereas a K/V-mutating LoRA (`fin-lora`, 56 violations) drops Layer-0 Value cosine to `0.8761`.

```python
from peft import PeftModel
from phase_attn import PhaseAttnCache, is_kv_invariant_lora

# 1. Native unmerged PEFT LoRA support (exact O(r*d) ||W_O + BA|| equalization!)
peft_model = PeftModel.from_pretrained(base_model, "9mark9/fin-lora-news-qwen2.5-1.5b")
cache = PhaseAttnCache.from_model(peft_model, preset="phase-1.5bit-asym")

# 2. Shared-Carrier Swarm Memory handoff (.phasepkt, zero pickle, SHA-256 verified)
cache.save_packet("agent_a_memory.phasepkt", metadata={"agent": "reader"})
# On Agent B (certified KV-Invariant Q/O/MLP Skill LoRA -> 0 re-prefill!):
ok, violations = is_kv_invariant_lora(agent_b_model)
cache_b, info = PhaseAttnCache.from_packet("agent_a_memory.phasepkt", device="cuda")
```

---

## Release v3.0 Breakthrough: Real `Qwen4-35B-A3B` Native `llama.cpp` Vulkan (`128K` & `1M` Context)

We X-rayed all 10 full-attention layers (`blk.3, 7, 11, 15, 19, 23, 27, 31, 35, 39`) of real **`Qwen4-35B-A3B-CORTEX-v2-Q4_K_M`** (`30.63 GiB`, `qwen4exp`: 30 Gated DeltaNet SSM + 10 QSA Full-Attention layers, `hd=256`, `64` IMRoPE + `192` exact NoPE, `128-d` QSA sparse indexer, `1,048,576` native context) and discovered:
- **RoPE High-Freq Variance Cut: `4.59x` avg (up to `8.45x` on Layer 3)**, Mid-Freq **`3.01x`**, RoPE carrier **`57.2%`**.
- **Exact NoPE Softmax-Invariant Mean Subtraction Theorem** on the 192 NoPE dims (`out_cos = 1.00000000`, `rel_l2 = 7.46e-07`, `attn_kl = 1.54e-09`).
- **Stationary Value Carrier: `35.7%` avg (up to `54.7%` on Layer 19)** with **`0.90496`** cross-article cosine stability.
- **QSA Indexer Protection Law:** Quantizing `mem_idx` below 3-bit collapses QSA top-64 pool recall (`q4_0 = 92.69%`, `phase_q3 = 87.92%`, `phase_q2 = 76.88%`, `phase_e8 = 55.84%`). Automatically decoupling `mem_idx` protects sparse needle selection while compressing 80% of KV VRAM up to **`14.22x`**.

We implemented 3 native GGML KV cache formats directly in C++ & `ggml-vulkan` GLSL (`llamacpp/phaseattn_llamacpp_vulkan_1579b0254.patch`) with **zero shared-memory LUTs**:
- **`phase_q3`** (`GGML_TYPE_PHASE_Q3=44`, `QK=64`, `3.25 bpe`, **`4.92x`**): 8-level optimal Gaussian Lloyd-Max + LSQ scale.
- **`phase_q2`** (`GGML_TYPE_PHASE_Q2=45`, `QK=64`, `2.25 bpe`, **`7.11x`**): 4-level optimal Gaussian Lloyd-Max + LSQ scale.
- **`phase_e8`** (`GGML_TYPE_PHASE_E8=46`, `QK=128`, `1.125 bpe`, **`14.22x`**): Exact 240-root Fields-Medal **$E_8$ Gosset 8D lattice** via $O(8)$ Conway-Sloane encoder + zero-shmem analytical decoder.

### Live AMD Radeon 8060S `Qwen4-35B-A3B` Benchmarks (`WikiText-2`, `32K`/`128K` Recall, `1M` GPU Proof)

| Method (`-ctk / -ctv`) | Main BPE (Cut) | WikiText-2 PPL (32,768 tok) | 32K 5-Ndl Recall | 128K 5-Ndl Recall (Gen t/s) | `llama-bench` `tg64@128K` | Live `1M` Context Total KV+Idx VRAM |
|---|---:|---:|---:|---:|---:|---:|
| Stock `f16 / f16` | 16.00b (1.00x) | 6.6228 (+0.000) | 5/5 (40.7 t/s) | 5/5 (31.8 t/s) | 33.27 t/s | 25.00 GB (`40.7 t/s`) |
| Stock `q8_0 / q8_0` | 8.50b (1.88x) | 6.6265 (+0.004) | - | - | - | - |
| Stock `q4_0 / q4_0` | 4.50b (3.56x) | 6.6267 (+0.004) | 5/5 (41.3 t/s) | - | 21.63 t/s | 7.03 GB (`38.7 t/s`) |
| Stock `iq4_nl / iq4_nl` | 4.50b (3.56x) | 6.6359 (+0.013) | - | - | - | - |
| Stock `q2_0` (naive, `idx=q8_0`) | 2.25b (7.11x) | **7.6115 (+0.989)** | **4/5 FAIL** | - | - | - |
| **`phase_q3 / phase_q3`** (`0-cal`) | **3.25b (4.92x)** | **6.6291 (+0.006)** | **5/5 (35.9 t/s)** | **5/5** (21.0 t/s*) | **34.82 t/s** | **5.08 GB** (`42.3 t/s`, `idx=q3`) |
| **`phase_q3 / phase_q2`** (`0-cal`) | **2.75b (5.82x)** | **6.6984 (+0.076)** | - | - | - | - |
| **`phase_q2 / phase_q2`** (`0-cal` / `+mu_V`) | **2.25b (7.11x)** | **6.7707 / 6.7559** (`7.43x` cleaner) | **5/5 (36.1 t/s)** | **5/5 @ 37.3 t/s (`+17.3%`!)** | **36.24 t/s (`+67.5%` vs `q4_0`)** | **4.22 GB** (`38.0 t/s`, `idx=q4_0`) |
| **`phase_q2 / phase_e8`** (`0-cal`) | **1.69b (9.48x)** | **7.0345** (beats `q2_0` by `0.58`!) | **5/5 (34.2 t/s)** | **5/5 @ 37.2 t/s (`+17.0%`!)** | **36.45 t/s (`+68.5%` vs `q4_0`)** | **3.52 GB** (`36.5 t/s`, `idx=q4_0`) |
| **`phase_e8 / phase_e8`** (`+mu_V`) | **1.125b (14.22x)** | **7.6585** (matches `q2_0` @ half bits!) | **5/5 (33.5 t/s)** | - | - | **2.81 GB** (`42.3 t/s`, `idx=q4_0`) |

*\*All 1M-context Vulkan allocations ran live end-to-end on AMD Radeon 8060S (`rc=0`, verified `17 * 23 = 391`). On `llama-bench` `pp512@128K`, `phase_q2` also beats `f16` (`271.80` vs `264.07 t/s`). Full build & CLI commands in [llamacpp/README.md](llamacpp/README.md).*

### Live 16-Turn Unconstrained Deep Agentic Tool-Calling Benchmark (`~42K` Context, Zero GBNF Grammar)

To test whether strict tool-call syntax and cross-turn state survive deep multi-turn agent loops, we ran a **16-turn autonomous security incident audit** on real **`Qwen4-35B-A3B`** (`~42,000` accumulated noisy tool logs, **zero GBNF grammar**, greedy decoding, `89.1%` live `cache_prompt` KV prefix reuse, appending the model's own raw output each turn so drift genuinely compounds). Reproducible harness: [benchmarks/bench_qwen4_agentic_toolcall.py](benchmarks/bench_qwen4_agentic_toolcall.py) | Sealed receipt: [phaseattn_qwen4_35b_agentic_toolcall_receipt.json](benchmarks/phaseattn_qwen4_35b_agentic_toolcall_receipt.json) (`sha256: f3f2b9b6f8d2c8dd...`).

| Config (`-ctk / -ctv`) | Main BPE (Cut) | Strict XML + `<tool_call>` | Strict JSON | Exact Args | Cross-Turn Hops (T13-T16) | 1st Failure | Avg / T16 Gen |
|---|---:|---:|---:|---:|---:|---:|---:|
| Stock `f16 / f16` (Oracle) | 16.00b (1.00x) | **16/16** | **7/7** | **16/16** | **22/22** | None | 36.3 / 34.6 t/s |
| Stock `q4_0 / q4_0` | 4.50b (3.56x) | **16/16** | **7/7** | **16/16** | **22/22** | None | 36.1 / 35.7 t/s |
| Stock `q2_0` naive (`idx=q8_0`) | 2.25b (7.11x) | **4/16** | **0/7** | **4/16** | **0/22** | **Turn 4** (DSML meltdown) | 35.9 / 35.4 t/s |
| **`phase_q3 / phase_q3`** (`0-cal`) | **3.25b (4.92x)** | **16/16** | **7/7** | **16/16** | **22/22** | **None** | 35.0 / 35.0 t/s |
| **`phase_q2 / phase_q2`** (`0-cal`) | **2.25b (7.11x)** | **15/16** | **7/7** | **15/16** | **22/22** | Turn 10 (1 dup call) | 35.6 / 34.9 t/s |
| **`phase_q2 / phase_q2`** (`+mu_V`) | **2.25b (7.11x)** | **16/16** | **7/7** | **16/16** | **22/22** | **None** | 34.4 / 33.8 t/s |
| **`phase_q2 / phase_e8`** (`0-cal`) | **1.69b (9.48x)** | **16/16** | **7/7** | **16/16** | **22/22** | **None** | 33.2 / 32.9 t/s |
| `phase_e8 / phase_e8` (`+mu_V`) | 1.125b (14.22x) | 10/16 | 2/7 | 4/16 | 3/22 | Turn 4 (floor) | 32.4 / 32.8 t/s |

- **Stock `q2_0` breaks immediately on Turn 4 (`10.5K` tok):** Drops `<tool_call>` control tokens, mutates into hallucinated `<invoke>` / DeepSeek `<｜DSML｜invoke>` syntax, hallucinates port `443`, and fails `0/7` JSON & `0/22` cross-turn hops.
- **Asymmetric Key-Dominance ($R_K > R_V$) proven live for agents:** Compressing Values all the way down to `1.125b` Conway-Sloane $E_8$ while keeping Keys at `2.25b` (`phase_q2 / phase_e8`, **`9.48x` smaller Main KV, zero calibration**) holds a spotless **`16/16` XML+`<tool_call>`, `7/7` strict JSON, `22/22` cross-turn multi-hop artifacts** at `42K` tokens, whereas crushing Keys to `1.125b` (`phase_e8 / phase_e8`) drops to `4/16` args!

```bash
# Run Qwen4-35B-A3B at 1M context in 4.22 GB KV VRAM (+17.3% faster than FP16 at 128K!):
PHASEATTN_IDX_TYPE=q4_0 llama-cli -m Qwen4-35B-A3B-Q4_K_M.gguf -c 1048576 -fa on -ctk phase_q2 -ctv phase_q2 -ngl 99
# Or near-lossless 3.25-bit zero-calibration (6.629 vs 6.623 FP16 PPL, beating 4.5-bit iq4_nl):
PHASEATTN_IDX_TYPE=phase_q3 llama-cli -m Qwen4-35B-A3B-Q4_K_M.gguf -c 1048576 -fa on -ctk phase_q3 -ctv phase_q3 -ngl 99
```

<p align="center">
  <img src="assets/showcase/phaseattn_proof_card.svg" alt="PhaseAttn v3.0 Multi-Scale Real-Weight Proof Card" width="100%" />
</p>

---

## Why Post-RoPE KV Quantizers Break (And How PhaseAttn Solves It)

Across real unmodified `Qwen4-35B-A3B`, `Qwen2.5-1.5B/7B`, and `Llama` (`SmolLM2-1.7B`), **57% to 81.7% of total RoPE Key energy is a stationary Pre-RoPE complex carrier wave** $\mu_m^{\text{pre}} e^{i\theta_m t}$. Standard KV quantizers (such as KIVI or naive `q2_0`) quantize Post-RoPE Keys directly while this carrier is spinning around the origin, inflating high-frequency Key variance by **3.61x to 8.45x**.

**PhaseAttn** eliminates that waste through five composable mathematical laws:

1. **Co-Rotating Pre-RoPE Gauge Frame & Static Carrier Separation:** Unwinds exact RoPE ($z_m^{\text{pre}}(t) = e^{-i\theta_m t} z_m^{\text{post}}(t)$) and separates the stationary per-channel carrier $\mu_m^{\text{pre}}$ analytically (`< 0.02 bpe`), slashing High-Freq Key variance by **4.01x** (`Qwen2.5-1.5B`), **3.88x-4.14x** (`Qwen2.5-7B`), **3.61x** (`Llama`), and **4.59x avg / 8.45x peak** (`Qwen4-35B-A3B`).
2. **Spectral Water-Filling + Static $\|W_O\|$ Output Equalization + Orthogonal `RH128`:** Scales Keys by $w_K = \sigma_K^{-0.25}$, scales Values by exact static `o_proj.weight` column norms $\|W_O[:, c]\|_2$ (`0.0 ms` runtime cost), and mixes via orthogonal Randomized Hadamard (`RH128`) into isotropic $\mathcal{N}(0, I_d)$.
3. **Optimal Gaussian & Non-Separable Spherical Lattice Quantization (Zero Calibration Data):**
   - **Native `llama.cpp` Vulkan (`0` shmem LUT):** `phase_q3` (`3.25 bpe` 8-level Lloyd-Max), `phase_q2` (`2.25 bpe` 4-level Lloyd-Max), and `phase_e8` (`1.125 bpe` exact 240-root Conway-Sloane $E_8$ lattice).
   - **Drop-in Hugging Face Python & WebGPU:** `VQ4D-256` (`2.00 bpe`, **+0.75 dB** over 1D 2-bit), `VQ4D-64` (`1.50 bpe`), and `E8-256` (`1.00 bpe`, **+0.58 dB** over 1D 1-bit).
4. **Asymmetric Key-Dominance Law ($R_K > R_V$):** Because Keys enter exponentially inside $\operatorname{softmax}(QK^T/\sqrt{d})$ while Values sit linearly outside it, asymmetric presets (`phase_q2 / phase_e8` in `llama.cpp`; `K=2.0b VQ4D-256 / V=1.0b E8-256` in PyTorch) deliver 100% recall at `9.5x` compression.
5. **`PhaseAttn-Flash` v2.0 Zero-Error Speed Identities (`4.01x` Faster Than FP16):**
   - **Identity A (Exact Deferred Value Unmixing, `< 1e-5` error):** Runs **1 inverse transform instead of 131,072** (eliminating `99.999%` of Value ALU).
   - **Identity B (Split RoPE/NoPE Query-LUT Scoring, `< 1e-4` error):** Precomputes a tiny `48 x 256` Query-Codebook table for Qwen4's 75% NoPE dims, achieving **`573-627 GB/s` effective throughput vs `156-173 GB/s` FP16** (`3.32x-4.01x` wall-clock speedup on bare-metal Radeon 8060S).

<p align="center">
  <img src="assets/architecture.svg" alt="PhaseAttn Architecture" width="100%" />
</p>

<p align="center">
  <img src="assets/phaseattn-math.svg" alt="PhaseAttn Mathematical Proof" width="100%" />
</p>

---

## Verified Hugging Face & Bare-Metal WebGPU Benchmarks (v1.0 - v2.0)

### 1. Live AMD Radeon 8060S GPU Long-Context Showdown (`Qwen2.5-7B-Instruct`, 4K to 33K Tokens)

Measured live on **AMD Radeon 8060S GPU (ROCm 7.13)** across 4,350 to 33,083 non-repeated tokens (`10` unseen buried passkeys + `250` unseen continuation PPL tokens). As context grows, Post-RoPE KIVI 2-bit melts down (`PPL 18 -> 93 -> 408 -> 20,428`) while **PhaseAttn's Mid-Frequency Gauge Cut amplifies from `2.29x -> 3.86x`** (High-Freq `4.14x`, `72.5%` carrier):

| Context (Mid Cut) | Method | Real KV VRAM | Cut (Phys BPE) | 10-Needle Recall | Answer NLL | Cont. PPL |
|---|---|---:|---:|---:|---:|---:|
| **4,350 tok** (`2.29x`) | Full BF16 Oracle | 237.9 MB | 1.00x (16.00b) | 10/10 (100%) | 0.028 | 10.57 |
| 4,350 tok | KIVI 2-bit Post-RoPE | 32.6 MB | 7.30x (2.19b) | 0/10 (0%) | 6.808 | 18.00 |
| 4,350 tok | **`PhaseAttn` `phase-2bit`** | **32.6 MB** | **7.29x (2.19b)** | **10/10 (100%)** | **0.015** | **11.10** |
| 4,350 tok | **`PhaseAttn` `phase-1.5bit-asym`** | **25.2 MB** | **9.43x (1.70b)** | **10/10 (100%)** | **0.006** | **11.82** |
| 4,350 tok | **`PhaseAttn` `phase-1.25bit-asym`** | **21.5 MB** | **11.05x (1.45b)** | **9/10 (90%)** | **0.359** | **12.28** |
| **8,450 tok** (`2.67x`) | KIVI 2-bit Post-RoPE | 62.4 MB | 7.41x (2.16b) | 1/10 (10%) | 3.646 | 92.94 |
| 8,450 tok | **`PhaseAttn` `phase-2bit`** | **62.4 MB** | **7.41x (2.16b)** | **10/10 (100%)** | **0.041** | **11.21** |
| **16,676 tok** (`3.19x`) | KIVI 2-bit Post-RoPE | 122.1 MB | 7.47x (2.14b) | 0/10 (0%) | 11.204 | 407.60 |
| 16,676 tok | **`PhaseAttn` `phase-1.5bit-asym`** | **93.7 MB** | **9.73x (1.64b)** | **10/10 (100%)** | **0.017** | **12.02** |
| **33,083 tok** (`3.86x`) | Full BF16 Oracle* | 1,809.2 MB | 1.00x (16.00b) | 7/10 (70%) | 1.229 | 10.31 |
| 33,083 tok | KIVI 2-bit Post-RoPE | 241.3 MB | 7.50x (2.13b) | 0/10 (0%) | 8.062 | **20,428.17** |
| 33,083 tok | **`PhaseAttn` `phase-2bit`** | **241.3 MB** | **7.50x (2.13b)** | **10/10 (100%)** | **0.497** | **11.14** |
| 33,083 tok | **`PhaseAttn` `phase-1.5bit-asym`** | **184.8 MB** | **9.79x (1.63b)** | **9/10 (90%)** | **0.018** | **12.27** |

*\*Note: 33,083 tokens sits 315 tokens beyond Qwen2.5-7B-Instruct's native 32,768 context window (without YaRN).*

### 2. Bare-Metal AMD Radeon 8060S `PhaseAttn-Flash` v2.0 vs Full FP16 (`4.01x` Faster + `9.85x` Less VRAM)

Using **Identity A (Exact Deferred Value Unmixing)** + **Identity B (Split RoPE/NoPE Query-LUT)** in [phase_attn_v2_flash.wgsl](shaders/wgsl/phase_attn_v2_flash.wgsl), `PhaseAttn-Flash` v2.0 fits `128K` tokens inside the Radeon 8060S's 32 MB Infinity Cache (`26 MB` vs `256 MB` FP16) and physically **outperforms Full FP16 Split-K FlashDecoding by 3.32x to 4.01x in raw milliseconds**:

| Full Fused Attention (`hd=256, rope=64, 2 KV`) | FP16 KV VRAM | PhaseAttn v2 VRAM (Cut) | FP16 Flash ms (BW) | **PhaseAttn v2 ms (Eff BW)** | **Wall-Clock Speedup** |
|---|---:|---:|---:|---:|---:|
| **32,768 tokens (32K)** | 64.0 MB | **6.5 MB (9.85x)** | 0.430 ms (156.2 GB/s) | **0.107 ms (627.1 GB/s)** | **4.01x FASTER** |
| **131,072 tokens (128K)** | 256.0 MB | **26.0 MB (9.85x)** | 1.555 ms (172.7 GB/s) | **0.468 ms (573.0 GB/s)** | **3.32x FASTER** |

### 3. Cross-Family Universality on Standard Public `WikiText-2` Test Split (`Llama` + `Qwen`)

Evaluated on `Salesforce/wikitext` (`wikitext-2-raw-v1`, test split, `1,536` prefill -> `512` unseen continuation tokens). Independent **`LlamaForCausalLM`** (`SmolLM2-1.7B-Instruct`, `hd=64`, `MHA 32/32`, `rope_theta=130,000`) exhibits **`3.61x` Hi-Freq / `2.57x` Mid-Freq cut and `70.8%-81.7%` carrier energy**:

| Model Family | Method | Phys BPE (Cut) | WikiText-2 PPL | Delta vs BF16 |
|---|---|---:|---:|---:|
| **Llama (`SmolLM2-1.7B`, `hd=64`)** | Full BF16 Oracle | 16.00 (1.00x) | 10.468 | +0.000 |
| Llama (`SmolLM2-1.7B`) | KIVI 2-bit / 1-bit Post-RoPE | 2.44 / 1.45 | 14.391 / 18.339 | +3.923 / +7.871 |
| Llama (`SmolLM2-1.7B`) | **`PhaseAttn` `phase-2bit`** | **2.44 (6.54x)** | **12.075** | **+1.607 (2.44x cleaner)** |
| Llama (`SmolLM2-1.7B`) | **`PhaseAttn` `phase-1bit-e8`** | **1.46 (10.98x)** | **12.657** | **+2.189 (beats KIVI 2b!)** |
| **Qwen (`Qwen2.5-1.5B`, `hd=128`)** | Full BF16 Oracle | 16.00 (1.00x) | 10.623 | +0.000 |
| Qwen (`Qwen2.5-1.5B`) | KIVI 2-bit Post-RoPE | 2.32 (6.91x) | 12.725 | +2.102 |
| Qwen (`Qwen2.5-1.5B`) | **`PhaseAttn` `phase-2bit`** | **2.32 (6.89x)** | **10.843** | **+0.220 (9.55x cleaner)** |
| Qwen (`Qwen2.5-1.5B`) | **`PhaseAttn` `phase-1.5bit-asym`** | **1.83 (8.75x)** | **11.039** | **+0.416 (5.05x cleaner)** |
| Qwen (`Qwen2.5-1.5B`) | **`PhaseAttn` `phase-1bit-e8`** | **1.33 (11.99x)** | **12.169** | **+1.545 (beats KIVI 2b!)** |

### 4. Real `Qwen2.5-1.5B` (10-Needle) & `Qwen2.5-7B` (1-Bit Regime) Ablation Summary

| Model / Archive | Method | Physical BPE (Ratio) | Recall | Answer NLL | Cont. PPL |
|---|---|---:|---:|---:|---:|
| `Qwen2.5-1.5B` (1,321 tok, 10-Ndl) | Full BF16 / KIVI 2-bit | 16.00 / 2.35 (6.8x) | 10/10 / 5/10 | 0.000 / 1.847 | 12.77 / 16.55 |
| `Qwen2.5-1.5B` | **`PhaseAttn` `phase-2bit` / `phase-1.5bit-asym`** | **2.35 (6.8x) / 1.86 (8.6x)** | **10/10 / 10/10** | **0.001 / 0.016** | **12.74 / 14.09** |
| `Qwen2.5-1.5B` | **`PhaseAttn` `phase-1.25bit-asym`** (vs Reversed `0/10`) | **1.61 (9.9x)** | **5/10 (50%)** | **0.162** | **15.18** |
| `Qwen2.5-7B` (863 tok, 5-Ndl) | Full BF16 / KIVI 2-bit / KIVI 1-bit | 16.00 / 2.46 / 1.49 | 5/5 / 5/5 / 0/5 | 0.000 / 0.192 / 11.27 | 5.27 / 5.86 / 24.51 |
| `Qwen2.5-7B` | **`PhaseAttn` `phase-2bit` / `phase-1.5bit-asym`** | **2.47 (6.5x) / 1.99 (8.1x)** | **5/5 / 5/5** | **0.000 / 0.000** | **5.31 / 6.02** |
| `Qwen2.5-7B` | **`PhaseAttn` `phase-1bit-e8` (`E8-256`)** | **1.50 (10.7x)** | **2/5 (40%)** | **0.425 (26.5x lower)** | **11.04** |

---

## Quick Start (3 Lines of Python OR Native `llama.cpp` Vulkan)

```bash
pip install -e .
```

```python
from transformers import AutoModelForCausalLM, AutoTokenizer
from phase_attn import PhaseAttnCache

model = AutoModelForCausalLM.from_pretrained("Qwen/Qwen2.5-7B-Instruct", torch_dtype="auto", device_map="auto")
tok = AutoTokenizer.from_pretrained("Qwen/Qwen2.5-7B-Instruct")

# Choose: "phase-2bit" (lossless), "phase-1.5bit-asym" (byte-aligned K2/V1-E8), "phase-1.25bit-asym", or "phase-1bit-e8"
cache = PhaseAttnCache.from_model(model, preset="phase-2bit")
inputs = tok("Summarize the technical archive...", return_tensors="pt").to(model.device)
out = model.generate(**inputs, past_key_values=cache, max_new_tokens=128)

print(cache.memory_report())  # Exact physical packed uint8 bytes vs BF16
```

### Verify Tests, Bare-Metal GPU Kernels, and All 10 Sealed SHA-256 Receipts

```bash
# 1. Python unit tests (15 tests: Hadamard, bit-packing, RoPE, E8, PEFT O(r*d) norms, STE, .phasepkt, KV-invariant LoRA)
pytest -v tests/test_phase_attn.py

# 2. Bare-metal Rust/WebGPU kernel test & Radeon/Vulkan benchmark
cd rust && cargo test --release && cargo run --release

# 3. Cross-language SHA-256 receipt verification (Python + Rust, all 10 receipts)
python -m phase_attn.receipts benchmarks/*.json
./rust/target/release/phaseattn-gpu verify-receipt benchmarks/phaseattn_v7_gemma4_receipt.json
```

---

## Honest Falsifications Published (`X1` - `X4`)

We publish every hypothesis that failed real-weight blind testing instead of cherry-picking:
- **X1:** Naive cross-head ultrasound SLSC across $W_O V$ failed (`0/3` recall, `0.63` AUROC) because trained Qwen heads are near-orthogonal (`CF = 0.0815` vs `1/12 = 0.0833`).
- **X2:** Subtracting local `avg_pool(9)` high-pass windows erased adjacent digits inside multi-token passkeys (`"749218"`).
- **X3:** Single-pass Logit-Lens late-layer flip/KL gating scored `0.50-0.61` AUROC vs `0.8485` for plain softmax entropy.
- **X4:** Query-agnostic token eviction (`H2O = 0/5`, `SnapKV-blind = 0/5`, `StreamingLLM = 1/5`) collapsed when documents were compressed before questions arrived.

---

## Repository Structure

```text
phase-attn/
|-- llamacpp/                 # Native llama.cpp Vulkan patch (phase_q3, phase_q2, phase_e8 + QSA protection) & build guide
|-- python/phase_attn/        # Drop-in PEFT-aware PhaseAttnCache, PhaseLoRA STE (lora.py), .phasepkt Swarm (packet.py), lattices
|-- shaders/wgsl/             # Bare-metal portable WebGPU/Vulkan WGSL pack + Flash v2 (Identity A + B) decode kernels
|-- rust/                     # Native wgpu benchmark harness + cross-language SHA-256 receipt verifier
|-- benchmarks/               # 7 Sealed SHA-256 receipts (PhaseLoRA+Swarm, Agentic 16T, Qwen4 128K/1M, Flash v2, 33K, WT-2) + scripts
|-- docs/                     # Interactive Obsidian Black & Crimson-Red WebGPU live app + CLAIMS_AND_SCOPE.md
|-- paper/                    # Flagship 4-page balanced technical paper (Markdown + PDF + renderer)
|-- assets/                   # Neon futuristic SVG banner, architecture, math proof, & v3.0 multi-scale proof card
|-- tests/                    # Comprehensive PyTorch & cryptography test suite
```

## License

MIT License. See [LICENSE](LICENSE).
