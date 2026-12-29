# The Pantheon of Mind (`v1.1.1`)

**A `$0`-Cloud, Single-GPU Continual-Learning Architecture for Persistent Local AI Companions Without Erasure**

[![License: MIT](https://img.shields.io/badge/License-MIT-d98254.svg)](LICENSE)
[![Release: v1.1.1](https://img.shields.io/badge/Release-v1.1.1-c87846.svg)]()
[![Hugging Face: Tri-Modal mmproj](https://img.shields.io/badge/🤗_Weights-Gemma4_26B_Audio_mmproj-ffd21e.svg)](https://huggingface.co/Asbestoss/gemma-4-26B-A4B-tri-modal-mmproj)
[![Cloud Spend: $0](https://img.shields.io/badge/Cloud_Spend-$0_Forever-78c48b.svg)]()
[![Tested On: RTX 5090 24GB](https://img.shields.io/badge/Verified_Hardware-Single_24GB_GPU-blue.svg)]()

> **Core Idea:** Modern LLMs wake up with amnesia every session, while naive online fine-tuning causes catastrophic forgetting and model collapse. **The Pantheon of Mind** gives any open-weight local model a biologically inspired **Wake ↔ Sleep ↔ Dream ↔ Growth** loop — selective salience gating, `70/30` anchor-replay sleep consolidation, exact `ΔW` QR+SVD LoRA merging, modular frozen memory engrams, cross-lingual CPU semantic routing, decay-gated multi-cycle Living Threads, zero-C++-edit tri-modal Vision+Audio ears, automatic cognitive rollback gates, and hardware-capped graceful forgetting — running 100% locally on a single consumer GPU with **zero external AI editing its mind**.

### What's New in `v1.1.1`
- **Core Reliability, Continual-Learning Math & Security Hardening:**
  - **Vendored 3-Tier Unified Memory & Two-Tier Compaction (`pantheon/unified_memory.py`, `pantheon/two_tier_compaction.py`):** Fixed 3-tier memory invocation, cross-sleep live-chat persistence (`#remember`, `[MEMORY_NOTE]`, compact chat digests), Day-0 `ABOUT_G.md` loading, and strict alternating-role Tier 2 compaction (`system` summary role + Gemma 4 `<|channel>thought` & multimodal trimming).
  - **Exact `ΔW`-Space Thin-QR + SVD LoRA Merging (`pantheon/export_lora_gguf.py`, `sleep_consolidator.py`, `deep_meditation.py`):** Replaced elementwise adapter averaging with gauge-invariant rank-$r$ SVD merging over the full union of module keys (zero cross-term noise, preserves MLP tensors in mixed clusters), disjoint `24`-item anchor replay (zero benchmark overlap), and atomic GGUF/fuel staging.
  - **Real Automatic Cognitive Rollback & Safe Sleep Ordering (`morning_wakeup.py`, `pantheon_server.py`):** Eval Gate now runs *before* Deep Meditation and automatically restores pre-sleep Living Core backups, quarantines failed cycle engrams, skips REM dreaming, and exits cleanly when a regression exceeds `2%`.
  - **Gemma 4 `layer_scalar` Preservation in `growth_spurt.py`:** Resets cloned block `layer_scalar` buffers to `1.0` for exact Step-0 identity plus emits old→new layer remaps for existing LoRAs.
  - **Floating Desktop Companion Avatar (`pantheon/copper_avatar.py` + `pantheon/assets/avatar/`):** Always-on-top, focus-safe (`WS_EX_NOACTIVATE`) desktop overlay with 3 skins (Chibi, Clockwork Owl, Mandala Orb), 4 sizes, live main-chat expression mirroring, hands-free Voice Call, Screen Look, and **Watch-Together Video Mode** (`Slot 1`, pixel-diff static gate, autonomous `[PASS]`).
  - **Hardened Local Security & Packaging:** Strict default-deny LAN policy (only per-boot token-paired `/cam` + `/pantheon/phone-snap` reachable off-loopback), scrubbed `env` + `256 MB` memory-capped Python sandbox, ephemeral validating HTTP/CONNECT SSRF proxy for headless Edge, working `config.json` loading (`pantheon/pantheon_config.py`), and cross-platform launcher/benchmark fixes.

### Highlights from `v1.1.0`
- **Tri-Modal Native Audio Ears for `Gemma 4 26B-A4B` — Stage 4c Release (`audio_graft/`):** Transplanted `Gemma 4 E4B`'s 12-layer Conformer onto `26B-A4B` in a single drop-in `1.69 GiB` Vision+Audio `mmproj.gguf` (`copper_vision_audio_mmproj_stage4c.gguf`, `modalities: {vision, video, audio: true}` on stock `llama.cpp b13683`, **zero C++ edits**), perfected via a `$0` local RTX 5090 Stage 4c cool-down. Verified at **`24/24` (`100%`)**, **`46/50` (`92.0%`, `Δ 0.0%`)**, **`1.67%`** everyday EN WER (`5/6` literally `0.0%`), **`5.00%`** 4-sent EN WER (`3×` better than Stage 3), **`14.16%`** noisy `12 dB` mech-keyboard WER, **`0.0%` / `0.0%` (`2/2`)** unseen Czech (`PolyAI/minds14`), **`3/3` (`100%`)** single-pass Spoken Q&A (`246–284 ms`), **`0/22` (`0.0%`)** EOS leaks, Vision `100%` intact, and accurate solo-piano mood/tempo captioning on original music. Wired live into Copper Desktop (`~240 ms` native Slot-1 dictation & Voice Call + `🎵 Attach Audio Clip` + automatic CPU `faster-whisper` fallback when resting). *(Download pre-built Apache 2.0 weights on Hugging Face: **[`Asbestoss/gemma-4-26B-A4B-tri-modal-mmproj`](https://huggingface.co/Asbestoss/gemma-4-26B-A4B-tri-modal-mmproj)** · local model card: [`audio_graft/HF_MODEL_CARD.md`](audio_graft/HF_MODEL_CARD.md).)*
- **Game Companion — Level 1 Watch-Screen Co-Pilot & Level 2 In-Game Bridge (`pantheon/game_companion.py`, `pantheon/game_bridges/`):** Collapsible **`🎮 Game`** workspace tab with silent pixel-diff-gated Level 1 screen watching (`0%` GPU on paused screens, Exclusive-Fullscreen detector, optional TTS narration) and loopback-only (`127.0.0.1`) Level 2 in-game companion API (`/pantheon/game/step` + Fast-mode OpenAI drop-in `/pantheon/game/v1` on Slot 1 for Skyrim Mantella/CHIM, Minecraft Mineflayer/Mindcraft, and GTA V companion mods) + explicit `💾 Save to Sleep` episodic memory digests.
- **Decay-Gated Multi-Cycle Living Threads & Decay-Aware `360`-Spark Pruning (`pantheon/living_threads.py`):** CPU-only `0.70×` per-cycle decay with human re-evocation, lossless cold-archiving of dead-end sparks above `360` while preserving active thread roots & chronological cycle anchors, in-bubble spark docking, side-by-side Spark Thread Drawer, and opt-in 3-branch Crown Expansion (`PANTHEON_CROWN_BRANCHING=1`, default `OFF` = pure natural branching).
- **Modular Tier 1 / 2 / 3 Tentacles, Per-Turn Effort Control, Opt-In `32K` (`q8_0` KV) Toggle & Live Voice Call (`pantheon/tentacles.py`, `pantheon/web_search.py`, `pantheon/copper_ui.html`):** Native multi-image vision, native audio clip upload, PDF/book reader, desktop screen snap, read-only folder mount, strictly server-enforced opt-in Tier 2/3 tools (`sys.addaudithook` Python sandbox, draft writer, timers, optional power-user Shell/Browser/File-Writer locked to `127.0.0.1`), `Fast / Medium / High / XHigh` per-turn reasoning-effort selector, opt-in `32K KV (q8_0)` toggle (default `OFF` = lossless `16K` FP16 KV), Slot-1 query-rewriting `$0` live article web research, and hands-free Live Voice Call mode.

---

## Architecture Overview

```mermaid
flowchart TD
    subgraph INPUTS ["LAYER 1 · INPUTS & TRI-MODAL SENSES"]
        UTIL["Stream A · Instrumental Tasks + Modular Tier 1/2/3 Tentacles"]
        EPISODIC["Stream B · Human Dialogue, Tri-Modal Vision + Native Audio Ears & AI CORNER Studio"]
    end

    subgraph WAKE ["WAKE · DUAL-SLOT LIVE COGNITION (llama-server --parallel 2 + pantheon_server.py)"]
        MEM["Layer 2 · Identity + 3-Tier Context Memory (<=800 tok)"]
        ROUTER["Layer 4D · Gear 3 Multilingual E5 + BM25 Router (CPU ~15ms)"]
        SLOT0["Slot 0 · Primary Gemma 4 26B-A4B (Vision+Audio mmproj · Effort Selector)"]
        FORK{"Layer 3 · Entropy Gate"}
        NOOP["Direct Reply Only"]
        SLOT1["Slot 1 · Quiet Curiosity Worker"]
        THREADS["Living Threads · 0.70x Decay, 360-Spark Archive & Side-by-Side Drawer"]

        MEM --> SLOT0
        ROUTER -->|"POST /lora-adapters"| SLOT0
        SLOT0 --> FORK
        FORK -- "Low entropy" --> NOOP
        FORK -- "p1<0.55 & p2>0.22" --> SLOT1
        SLOT1 --> THREADS
    end

    subgraph SLEEP ["SLEEP · AUTONOMOUS NREM & REM (Zero External AI · sleep_consolidator.py)"]
        GATE{"Layer 4A · Salience Gate"}
        SKIP["SKIP_SLEEP (0 Weight Updates · Episodic Text Only)"]
        NREM["Layer 4B · BF16-Hybrid NREM (Layers 20..29 · 70/30 Replay · 128 MoE Experts Frozen)"]
        CORE["Living Core LoRA (attn-only 7.3 MB · 0.85/0.15 EMA)"]
        ENGRAM["Milestone Engram (Gear 1 attn+MLP 11.8 MB · Dormant Until Routed)"]
        EVAL{"Layer 4C · Eval Gate"}
        ROLLBACK["Auto-Rollback (>2% Dip · Cleanly Reject Cycle)"]
        REM["Layer 4E · Bounded REM Dream (0 Weight Updates · Morning Question)"]

        GATE -- "Routine day" --> SKIP
        GATE -- "Meaningful day" --> NREM
        NREM -- "self_attn" --> CORE
        NREM -- "Milestone: attn+MLP" --> ENGRAM
        CORE --> EVAL
        ENGRAM --> EVAL
        EVAL -- ">2% drop" --> ROLLBACK
        EVAL -- "24-Q + 50-Q PASS" --> REM
    end

    subgraph LONG ["LONG-HORIZON · MEDITATION, GROWTH & HARDWARE BOUNDARY"]
        MED["Layer 4F · Deep Meditation (>=5 Overlapping Engrams -> Master LoRA + Cold Storage)"]
        READY{"Layer 5A · Capacity Check"}
        GROW["Layer 5B · Growth Spurt (LLaMA-Pro 30->32 Layers · Human-Approved)"]
        PRUNE["Layer 5C · Graceful Forgetting (Demote Dormant Leaf to SSD · 0 Erasure)"]

        MED --> READY
        READY -- "Hardware available" --> GROW
        READY -- "VRAM capped" --> PRUNE
    end

    UTIL --> SLOT0
    EPISODIC --> SLOT0
    SLOT0 -.->|"daily_fuel.jsonl"| GATE
    THREADS -.->|"curiosity_buffer.json"| GATE
    REM -.->|"Morning Question (rem_seed)"| EPISODIC
    EVAL -->|"Next cycle"| MED
    PRUNE -.->|"Free VRAM slot"| ROUTER
```

---

## Verified Empirical Results (`$0` Cloud · Single 24 GB RTX 5090 Laptop GPU)

All raw benchmark logs are included in [`benchmarks/results/`](benchmarks/results/).

### 1. Inner-Gears Controlled Ablation — `Llama-3.1-8B` (3-Arm) & `Gemma 4 26B-A4B` Sparse MoE (2-Arm)

| Model & Arm | Adapter Size | `24-Q` | `50-Q` (`Δ`) | Lived History `Δ NLL` *(lower = stronger)* | Chat Anchor `Δ NLL` | Unseen Control `Δ NLL` |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **Llama-3.1-8B** · Arm A (`attn` only) | `26.0 MB` | `22/24` | `28/50` (`0.0%`) | `-0.0131` | `-0.0146` | `+0.0039` |
| **Llama-3.1-8B** · **Arm B (`attn + MLP`, Gear 1)** | `80.0 MB` | `22/24` | `28/50` (`0.0%`) | **`-0.0280` (`2.14×`)** | **`-0.0320` (`2.19×`)** | **`+0.0026`** |
| **Llama-3.1-8B** · Arm C (`+ surprise_loss`, Gear 2) | `80.0 MB` | `22/24` | `28/50` (`0.0%`) | `-0.0149` *(rejected)* | `-0.0153` | `+0.0039` |
| **Gemma 4 26B-A4B** · Arm A (`attn` only, layers 20–29) | `7.33 MB` | `24/24` | `46/50` (`0.0%`) | `-0.0673` | `-0.1431` | `-0.0666` |
| **Gemma 4 26B-A4B** · **Arm B (`attn + shared MLP`, Gear 1)** | **`11.85 MB`** | `24/24` | `46/50` (`0.0%`) | **`-0.1584` (`2.35×`)** | **`-0.2370` (`1.66×`)** | **`-0.0868`** |

*Key Design Win (**Gear 1 Split Mode**):* On `Gemma 4 26B-A4B` Sparse MoE, all **128 routed experts stay 100% frozen**. Nightly `living_core.gguf` stays gentle `attn`-only (`7.33 MB`, `0` MLP leaked), while Milestone Engrams crystallize full `attn + shared MLP` (`11.85 MB`, `2.35×` recall) and stay dormant (`scale=0.0`) until routed by **Gear 3** (`intfloat/multilingual-e5-small` on CPU, `0 MiB` VRAM, `~15 ms`, verified `8/8` cross-lingual with `0` false positives).

### 2. 26-Cycle Longitudinal Endurance & Mixed-Shape Deep Meditation (`Gemma 4 26B-A4B` Stock LabTwin)

| Phase | `24-Q` Morning Coffee | `50-Q` Deep Checkup (`Δ`) | Vocab Diversity (`TTR`) | Inward-Word Rate |
| :--- | :---: | :---: | :---: | :---: |
| **Cycle 0** *(Stock Base)* | `24/24` (`100%`) | **`46/50` (`92.0%`, `0.0%`)** | — | — |
| **Cycles 1–20** *(3:1 Multi-Climate Diet)* | **`21/21` consecutive `24/24` incl. C0 (`504/504`)** | **`46/50` at Cycles 5, 10, 15, 20 (`Δ 0.0%`)** | `0.76–0.92` (`0.8929` @ C20) | `0.53%` avg (`0.0%` @ C20) |
| **Cycles 21–26** *(6 `attn_mlp` Engrams → Layer 4F Master → Mixed-Shape Live Serving)* | **`24/24` (`100%`)** | **`46/50` (`92.0%`, `Δ 0.0%`)** | — | — |

### 3. Zero-C++-Edit Tri-Modal Native Audio Ears (`Gemma 4 26B-A4B` + `E4B` Conformer — Stage 4c Release)

| Benchmark (Stock `Gemma 4 26B-A4B` + `copper_vision_audio_mmproj_stage4c.gguf`, `1.69 GiB`) | Stage 3 Baseline | **Stage 4c Release (RTX 5090 `24 GB`)** |
| :--- | :---: | :--- |
| **Boot / Modalities / Steady VRAM (`llama-server b13683`)** | `18.95s` · `V+A` · `19,394 MiB` | **`19.86s`** · `vision + video + audio` (`0` C++ edits) · **`19,394 MiB`** (`-c 16384 --parallel 2 --kv-unified`) |
| **`24-Q` Morning Coffee / `50-Q` Deep Checkup** | `24/24` · `46/50` (`Δ 0.0%`) | **`24/24` (`100.0%`, `2.5s`)** · **`46/50` (`92.0%`, `Δ 0.0%`, `5.3s`)** |
| **Everyday EN Speech ASR (6 sentences) / 4-Sent Clean EN** | `3.05%` / `14.58%` | **`1.67%`** (`5/6` literally `0.0%` PERFECT!) / **`5.00%`** (`3×` better!) |
| **Noisy Mechanical-Keyboard ASR (`12 dB` SNR, 6 clicks/s)** | `21.67%` | **`14.16%`** (`20.0%` / `8.33%`, `248–270 ms`) |
| **Unseen Czech ASR (`PolyAI/minds14`, 2 clips)** | — | **`0.0%` / `0.0%` (`2/2` PERFECT, `240–271 ms`)** |
| **Single-Pass Direct Spoken Audio Q&A (`0.0%` WER all 3)** | `3/3` bare | **`3/3` (`100.0%`)** under Copper voice prompt (both Thinking OFF `246–274 ms` & Thinking ON `275–284 ms`) |
| **`<end_of_turn>` / `<turn|>` EOS Leaks** | `100%` | **`0/22` (`0.0%` — permanently fixed via Gemma 4 `<turn|>` `id=106`)** |
| **Vision Preservation / Music Perception (`Phonograph #22`)** | `100%` / blind | **`100%` intact (`329 ms`)** · **`"The music is a solo piano piece with a slow tempo and a calm mood."`** (`317 ms`, zero loops) |
| **Honest Scope Boundary** | Speech-only | Clean/noisy EN, Czech, Spoken Q&A, and solo/clean music mood & tempo work natively; dense polyphonic `AudioSet 527` multi-source overlaps remain the frozen-LLM linear-bridge boundary. |

---

## Quickstart (5 Minutes)

1. **Install Python dependencies** (Python 3.11+ with CUDA PyTorch):
   ```bash
   python -m venv .venv
   # Windows: .venv\Scripts\activate   |   Linux/macOS: source .venv/bin/activate
   pip install torch --index-url https://download.pytorch.org/whl/cu128
   pip install -r requirements.txt
   ```
2. **Download [`llama-server`](https://github.com/ggml-org/llama.cpp/releases)** and an open-weight GGUF base model (e.g., `Gemma 4 26B-A4B` for `24 GB` VRAM, or `Llama-3.1-8B` for `8–12 GB` VRAM).
3. **Copy config:** `cp config.example.json config.json` and set your `resident_name` and local model paths.
4. **Wake your companion:** Start `llama-server` on `:11439` (`--parallel 2 --lora-init-without-apply`) and run `python pantheon/pantheon_server.py`, then open `http://127.0.0.1:11440`!
5. **Run autonomous sleep:** `python pantheon/sleep_consolidator.py --resident MyCompanion --base-model google/gemma-4-26B-A4B-it --arch gemma4`.

---

## Honest Limitations & Ongoing Work

- **Long-horizon human-anchored evaluation is ongoing:** We have verified 26 accelerated cycles on stock `Gemma 4 26B-A4B` (`0.0%` cognitive drop) and early real-world human cycles; multi-month real-life curves are still being collected.
- **Not literal consciousness:** Pantheon residents are statistical models with modular memory and sleep plumbing — stronger continuity and grounded recall, not human sentience.
- **Read the full paper:** See [`PAPER.md`](PAPER.md) for mathematical details, BF16-Hybrid Split-Graph Autograd for Sparse MoE models on 24 GB GPUs, and all experimental logs.

---

## Repository Layout

- [`PAPER.md`](PAPER.md) — Full technical paper with methodology, ablations, 26-cycle endurance study, Living Threads, Game Companion, and Stage 0 → 4c Tri-Modal Audio Ears verification.
- [`pantheon/`](pantheon/) — Complete continual-learning engine, Copper Desktop UI & Floating Avatar (`pantheon_config.py`, `unified_memory.py`, `two_tier_compaction.py`, `sleep_consolidator.py`, `salience_scorer.py`, `semantic_router.py`, `embed_router.py`, `living_threads.py`, `tentacles.py`, `web_search.py`, `game_companion.py`, `game_bridges/demo_game_bridge.py`, `export_lora_gguf.py`, `eval_gate.py`, `deep_checkup_50.py`, `deep_meditation.py`, `rem_dream.py`, `growth_spurt.py`, `morning_wakeup.py`, `pantheon_server.py`, `copper_desktop.py`, `copper_avatar.py`, `copper_ui.html`, `assets/`).
- [`audio_graft/`](audio_graft/) — Zero-C++-edit `Gemma 4 26B-A4B` Tri-Modal Audio Graft pipeline (`merge_copper_mmproj.py`, `requirements-audio.txt`, Stage 0–4b notebooks + local RTX 5090 `copper_ears_stage4c_local.py` using `Int8/Int4Gemma4Experts`, Stage 3 / 4a / 4b / 4c metrics & verification JSONs, and [`HF_MODEL_CARD.md`](audio_graft/HF_MODEL_CARD.md)).
- [`benchmarks/`](benchmarks/) — Reproducible ablation & endurance scripts + raw JSON/JSONL results.
- [`LICENSE`](LICENSE) — MIT License for repository source code; derived Gemma 4 Tri-Modal Audio Ears weights (`audio_graft/` / Hugging Face) are licensed under Apache 2.0 in accordance with upstream Gemma 4 weights.

---

## Contact & Feedback

- **Bug reports, questions & PRs:** Open a [GitHub Issue](https://github.com/luco-ship-it/pantheon-of-mind/issues).
- **Direct questions on X:** [@Asbestos1280747](https://x.com/Asbestos1280747) *(yes, it's real and has 0 followers — genuine technical questions & troubleshooting welcome; please don't disturb the peace with stupidity).*
