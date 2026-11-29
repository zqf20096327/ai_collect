
<div align="center">

<img src="docs/images/machx-logo.png" alt="Mach X" width="420">

# Mach X — LLM Inference Engine for Intel Arc

**A C++/SYCL local LLM inference engine for Intel Arc GPUs, built and tuned on two Arc Pro B70 cards: XMX kernels, quantized models, multi-GPU execution, an OpenAI-compatible server — and now text-to-video.**

![License](https://img.shields.io/badge/license-Apache%202.0-blue)
![Language](https://img.shields.io/badge/C%2B%2B20-SYCL%20%2F%20DPC%2B%2B-orange)
![Platform](https://img.shields.io/badge/Intel%20Arc-Battlemage%20B70-0071C5?logo=intel&logoColor=white)
[![Model coverage](https://img.shields.io/badge/models-dense%20%2B%20MoE%20%2B%20hybrid-brightgreen)](#supported-architectures)
![Vision](https://img.shields.io/badge/vision-VLM%20ready-purple)
![Multi-GPU](https://img.shields.io/badge/multi--GPU-tensor--parallel-success)
[![Release](https://img.shields.io/github/v/release/Red-Weasel/machx-inference-engine)](https://github.com/Red-Weasel/machx-inference-engine/releases)

</div>

☕ **Buy me a coffee.** -- extremely grateful for any support -- If Mach X saves you time — or you want to see more fast local inference on Intel Arc —
donations are welcome, one-time or monthly. All donations support the project.

[![Buy me a coffee on Ko-fi](https://img.shields.io/badge/Buy%20me%20a%20coffee-Ko--fi-FF5E5B?logo=ko-fi&logoColor=white)](https://ko-fi.com/redweasel) **[ko-fi.com/redweasel](https://ko-fi.com/redweasel)**

<a id="models"></a>
## 🤗 Our models on Hugging Face

Models we build and tune for this engine are published at [**huggingface.co/weasel2004**](https://huggingface.co/weasel2004).

| Model | What it is | Runs in Mach X |
|---|---|---|
| [**Inkling 2 Mini — Uncensored (Red Weasel)**](https://huggingface.co/weasel2004/inkling-2-mini-uncensored-red-weasel) | Thinking Machines' Inkling 2 Mini with the refusal direction removed in the weights; text and images, Apache 2.0, its own NVFP4 / MXFP8 weights | `ie serve <folder> --gpus 2` ([v0.2.46](#new-in-v0246)) |

---

<a id="dream"></a>
## 🌙 Dream — the desktop workspace that drives Mach X

[**Dream**](https://github.com/Red-Weasel/Dream-Agent-Harness) is the companion app: a free desktop workspace where local models served by Mach X sit beside Claude, Codex, Grok and Gemini in one window. Dream starts and stops the engine itself.

![Dream's Lucid Dream view: an orchestrator's plan on the left, four workers on different models on the right, one of them a local Qwen model](docs/images/dream-lucid.png)
<sub>Lucid Dream: an orchestrator and four workers, each on a different model, one of them local. Sample project with made-up content.</sub>

- **Every model in one place:** Claude, Codex, Grok, Gemini, any OpenAI-compatible endpoint, and models on your own Arc cards. A conversation can move from one model to another without starting over.
- **Chat that shows its work:** every thought and tool call is a line you can open, and a message sent mid-turn is read at the model's next step.
- **Lucid Dream:** an orchestrator plans the phases, builders do the work, and a separate verifier has to pass each phase before it counts as done.
- **Agents:** saved, specialized agents you make once and start by name.
- **Bots:** persistent characters on their own models, one-to-one or in groups, each with its own sandbox computer and routines.
- **Factory:** a zoomable board of terminals running Claude Code, Codex, Grok Build and others side by side, linked so one hands work to the next.
- **Evaluations:** host-graded checks, a coding quiz on a local model, and the DeepSWE benchmark with each task in its own container.
- **Train:** fine-tune a local model from a `.jsonl` file through this engine, with a live loss chart; the original model is never changed.
- **Sandman:** the main model asks your other signed-in models for advice or a pass / not-yet check of finished work.
- **And:** artifacts with a live preview, projects, skills, editable memories, and scheduled read-only runs.

Dream looks for the engine at `~/machx-inference-engine`; clone both repositories into your home folder and nothing needs configuring. [Get started with Dream →](https://github.com/Red-Weasel/Dream-Agent-Harness#get-started)

---

> [!IMPORTANT]
> ## 🚀 Qwen 4 — ready to run on Intel Arc the day it is released
>
> **We will have Qwen 4 up on Mach X the same day it drops.** Qwen3.8-Flash-Next is the public preview of Qwen 4's architecture (`qwen4exp`: QSA sparse attention + Gated DeltaNet, a 512-expert MoE, hyper-connections, per-layer n-gram embeddings, an MTP draft head), and Mach X already runs it on Arc Pro B70 cards. In v0.2.36–v0.2.38 we built ahead of time everything a Qwen 4 release is expected to ship with:
>
> - **Every community quant on its own kernels:** Q4_K, Q5_K, Q6_K, Q8_0, Q5_0 and Q4_0 expert banks stream as they lie on disk (no host F16 copy). Unsloth's UD-Q5_K_XL, UD-Q6_K_XL and Q8_0 Flash-Next builds were downloaded, loaded and checked against an fp64 reference, then perplexity, lossless speculation and speed.
> - **The draft head and the config the way the converters write them:** the MTP head in llama.cpp's `nextn` layout (Unsloth's `MTP/*.gguf` or inside the model), the hyperparameters llama.cpp reads (per-block attention schedule, per-block arrays), and the `qwen35` pre-tokenizer (30 of 30 lines identical to the HF tokenizer).
> - **Whatever shape Qwen 4 ships in:** a dense model with no experts, hidden size 5120, 4 KV heads, no sparse-attention indexer, fused gate/up expert banks, the `qwen4` / `qwen4moe` arch names. Each was built as a small random model from the Hugging Face reference code, written as a GGUF in llama.cpp's layout and run through the engine end to end: **15 shapes match the reference's output**. Four failed before v0.2.37 (hidden 5120 lost the GPU; dense and indexer-less files were refused) and are fixed.
> - **One card to four:** `--gpus N` splits the model into N stages, and on three or more cards every stage reads the prompt on its own thread (v0.2.38): a 12K-token prompt on four stages reads 572 → 910 tok/s, measured with two stages per card here.
> - **Fast where it counts:** integer-dot and XMX (DPAS) kernels for the K-quant and Q8_0 banks, and a faster decode step (two cards 41.1 → 49.7 tok/s over v0.2.36 and v0.2.37, the long-context step 26.2 → 20.1 ms of GPU time), all with identical output.
>
> <table>
> <tr><th align="left">Qwen 4 on Mach X</th><th align="left">Status</th></tr>
> <tr><td>Weights released</td><td><i>waiting for Alibaba's release</i></td></tr>
> <tr><td>Running in <code>ie serve</code></td><td><b>release day</b> — the model link, the files and the launch line go here</td></tr>
> <tr><td>Decode / prompt reading, 1 and 2 × Arc Pro B70</td><td><b>release day</b> — measured, not estimated</td></tr>
> </table>
>
> <sub>Placeholder: this box is replaced with the measured numbers the day Qwen 4 is out. If the release changes the preview architecture (other sizes, other head counts), the config reader already takes llama.cpp's hyperparameters, 15 such shapes already run against the reference, and anything the engine cannot run yet is refused by name instead of guessed.</sub>

**Latest**

- **v0.2.53, November 29 — more requests at once on the 27B, Inkling 2 Mini reads prompts faster and guards its tool calls:** [Qwen3.8-27B Q8_0 with four and five requests at once](#new-in-v0253) runs 111.5 and 120.2 tok/s together (88.6 and 104.0), two at once 75.4 (63.0). Inkling 2 Mini reads a prompt at 889 tok/s on one card (690) at the same precision, gets a tool-call guard that honours `tool_choice`, and its main-lane card no longer idles for clients that never ask for it.
- **v0.2.52, November 28 — the tool-call grammar is enforced on every sampled token of the Qwen request lanes, without losing the drafts:** the grammar was [not applied inside the 27B's draft rounds](#new-in-v0252); it is now, row by row, and in ordinary text the few invalid tokens are ruled out on the card instead of moving the whole logits row to the CPU. A 27B request with a tools list runs at the same 36 tok/s as one without.
- **v0.2.51, November 28 — Qwen3.8-27B: drafts now pay on the K-quant files, and two requests share each draft round:** with `--spec`, one request on a Q6_K / Q5_K / Q4_K file runs at [50 / 50 / 58 tok/s](#new-in-v0251) (36 / 36 / 39 in v0.2.50, where the drafts gained nothing over plain decoding), and two requests at once run 52 → 63 tok/s on Q8_0 and 60 → 73 on Q6_K, with identical replies.
- **v0.2.50, November 28 — Qwen3.8-27B: five lanes, faster pairs, and Unsloth's mixed quants at full speed with several requests:** the draft head keeps only the embedding rows it can use, so [a fifth request lane fits](#new-in-v0250) (five at once 102.5 tok/s together); two requests at once run 41 → 52 tok/s in the both-cards mode; and a file with a few IQ4 tensors (Unsloth's UD-Q5_K_XL) no longer drops to 33.6 tok/s total as soon as two requests overlap (now 63 / 102 / 104 at 2 / 4 / 8).
- **v0.2.49, November 28 — Qwen3.8-27B: four request lanes where three fit, 88 tok/s together:** in the both-cards mode the output head moves to card 1 and the draft head stops holding [1.5 GiB of VRAM it never read](#new-in-v0249), so the cards' free memory is even and one more lane fits: eight requests at once finish at 88.6 tok/s together (60.0 in v0.2.48). The layer split gains too (four at once 40.3 → 61.3 tok/s).
- **v0.2.48, November 28 — Qwen3.8-27B on both cards at once: 46 tok/s where it was 31:** with `IE_QWEN35_TP=1` [both cards work on every layer](#new-in-v0248) instead of taking turns, so a Q8_0 reply with `--spec` runs at 46.2 tok/s greedy (30.8 in the layer split) and 35–39 at temperature 0.7 (23.3). Reading a new prompt is slower in this mode (1,504 against 2,467 tok/s), so it is opt-in. Also: a request lane that does not fit in free VRAM is no longer created (eight requests at once finish at 60 tok/s together instead of stalling the cards), a memory-corruption fix for the layer split with `--spec` and several lanes, a VRAM floor for DeepSeek-V4.1, and a confidence-gated depth for variable-loop Inkling models.
- **v0.2.47, November 26 — Inkling 2 Mini gives the main conversation its full context beside five sub-agents:** at `--gpus 2 --parallel 6 --ctx 256000` every lane used to hold 32,768 positions, the main conversation's too. Now card 0 holds [one lane at the full 256,000](#new-in-v0247) for requests marked `"ie_lane": "main"`, and card 1 holds the other five at 66,560 (was 32,768). Images work on every lane, and training tools for a harness are included.
- **v0.2.46, November 23 — Inkling 2 Mini runs, with images, two cards on one conversation, and up to 24 agents:** Thinking Machines' 26B model (24 layers, the middle 12 run three times a token) is served from its own NVFP4 / MXFP8 weights: [62 tok/s on one card, 82 on two](#new-in-v0246), prompts read at 734 tok/s. Tool-call ids are now unique for the life of the server. Also in this release: Xing4.0-29B-A4B, a tool-call guard on the daily architectures, and a first LoRA trainer for the cards (`scripts/train`).
- **v0.2.45, November 20 — Hy4-flash gives its spare VRAM to experts:** the context cache is backed for 32K tokens and grows in steps to the full context only when a conversation gets that long (and shrinks again for the next short one), and the image tower loads at the first image. Until then that VRAM holds expert slots: 160 / 156 → 176 / 164 a layer on two Arc Pro B70 at `--ctx 262144`, 5–8 % fewer experts computed on the CPU per token. [Details](#-new-in-v0245)
- **v0.2.44, November 19 — Tencent Hy4-flash runs, with images, tool calls and long prompts:** the 220B model (512 experts a layer, 16 a token, four n-gram memories) is served from an 8-bit expert pack made from Tencent's full-precision release: a 25,000-token prompt reads at 462–470 tok/s and replies decode at 20–26 tok/s on two Arc Pro B70 cards, with the output closer to exact arithmetic than the reference is in bfloat16. Also: sampling with no top-p cut no longer sorts the whole vocabulary every token (DeepSeek-V4.1, MiMo-V2.6, Hy4-flash: 9.3 → 1.3 ms a token), and DeepSeek-V4.1 keeps a parked conversation in RAM down to 12 GiB free (it was 24, which a 256 GB machine never had). [Details](#-new-in-v0244)
- **v0.2.43, November 13 — DeepSeek-V4.1 reads images again:** from v0.2.36 through v0.2.42 every image request to DeepSeek-V4.1 failed with `the prompt holds fewer image placeholders than images`. The guard that keeps control-token spellings in a request plain text also caught the engine's own image placeholder. Fixed, with a test; a placeholder typed by a client still stays text. Also new: `IE_DS41_ACT_DUMP=<dir>` records DeepSeek-V4.1's internal activations (the stream entering every layer) while a file `RECORD` exists in that folder, for work on the weights; `scripts/ds41_acts.py` reads them.
- **v0.2.42, November 13 — DeepSeek-V4.1's VRAM expert set follows the conversation too:** a hot RAM expert trades places with the coldest expert of the fixed VRAM set, about once a token and card, with no extra memory: **16.4 → 17.7 tok/s** on one conversation, **13.8 → 17.2 tok/s** with three requests at once, greedy replies identical on and off. Also: Flash-Next honours `--no-prompt-cache` at one request lane and says when it does not take `--prefill-chunk`, a contributed container build (`Containerfile.b70`), and the first four-card numbers measured by a user. [Details](#new-in-v0242).
- **v0.2.41, November 12 — DeepSeek-V4.1 and MiMo-V2.6 keep the experts the conversation is using in fast memory:** both models held a fixed set of experts in VRAM and RAM, chosen by a ranking file. On real traffic expert use is strongly recent, so the sets now follow it. **DeepSeek-V4.1** (default on): an expert read from the NVMe tier takes the RAM place of the layer's coldest RAM expert, with no extra memory: one conversation of prose / code / prose turns decodes at **12.4 / 6.9 / 10.6 → 14.1 / 13.1 / 14.6 tok/s**, and greedy replies are identical with it on and off. **MiMo-V2.6** (opt-in, `IE_MIMO26_ADAPTIVE=1`, 34 GiB more RAM): every VRAM slot follows recent use: **19.0 → 23.9 tok/s**. [Details](#new-in-v0241). Also in v0.2.41: a Flash-Next load without its image encoder file is text-only again, not an error: v0.2.40 refused to load Flash-Next when no mmproj file was beside the model. The encoder is still loaded at the start whenever the file is there; without it the model now loads text-only with a warning that says what to add. `IE_VISION_REQUIRED=1` keeps v0.2.40's behaviour for a deployment where a model that cannot see must not load, and a file `ie.env` beside the `ie` binary can hold such `IE_NAME=value` defaults for one machine.
- **v0.2.40, November 10 — Flash-Next decodes 24 % faster with the same tokens, uses the whole card, and always reads images:** at `--gpus 2 --ctx 262000 --parallel 4 --spec` one conversation at 33–39K tokens decodes at **37.3 → 46.2 tok/s** (**36.6 → 44.9 tok/s** at temperature 1.0) and its 33.4K-token prompt reads in 33.1 s instead of 37.0, every greedy reply byte-identical to v0.2.39. Found with a [profile](#new-in-v0240): the card no longer idles while a missed expert uploads, the speculation guard re-tries rounds after 6 steps instead of 48, and three changes give the expert cache memory that sat unused — the token embedding moved to system RAM, the context buffers grow with the conversation, and the cards are filled to a real 1 GiB margin instead of leaving ~4 GiB free (**304 / 280 expert slots a layer, were 203 / 165**). The image encoder loads with every Flash-Next load that has its file. One lane (`--parallel 1`): 38.2 → 45.9 tok/s.
- **v0.2.39, November 10 — long conversations stop re-reading themselves:** on the request lanes (`--parallel N`) one changed token anywhere in a conversation's history used to re-read the whole prompt — 53 times and 7,711 seconds in one 37-hour session. Every lane now keeps [restart points](#new-in-v0239): a prompt with one word changed 85 % in reads in **14.6 s instead of 38.3 s**, a rewritten last turn reads 30 tokens instead of 33,609, replies byte-identical. Also: a reference check for [any architecture and any quant](#new-in-v0239) that found and fixed five engine defects, dense models on Intel GPUs without a matrix engine, and a 40-minute soak gate.
- **v0.2.38, November 8 — Flash-Next on four cards reads prompts up to 60 % faster:** on three or more cards every stage of the [layer split](#new-in-v0238) now reads its part of the prompt on its own thread; before, stages 1 … N − 1 read one after another. A 12,069-token prompt on four stages (two per card here) reads **572 → 910 tok/s**, and **610 → 975** with the request lanes, with byte-identical replies. The scheduling is a small header with its own race test, and two cards are unchanged. [Details](#new-in-v0238)
- **v0.2.37, November 8 — Qwen 4's possible shapes tested before the weights exist, and Flash-Next decodes 12 % faster:** a new [mini end-to-end check](#new-in-v0237) builds small random models from the Hugging Face reference code in 15 shapes a Qwen 4 tier may take (dense, hidden 5120, 4 KV heads, no sparse-attention indexer, fused expert banks, …), writes them in llama.cpp's layout and compares the engine's output with the reference. It found that hidden 5120 lost the GPU and that dense and indexer-less files were refused; all fixed. Fused gate/up expert banks load. Flash-Next's hyper-connection mixing reads 8-bit and its expert routing runs on the GPU when that pays: two cards **44.4 → 49.7 tok/s**, the tokens unchanged. [Details](#new-in-v0237)
- **v0.2.36, November 8 — Qwen 4 day-one readiness, Flash-Next decodes faster, and a request can no longer forge a control token:** every community quant of [Flash-Next](#new-in-v0236) (the Qwen 4 preview architecture) streams on its own kernels — Q8_0, Q5_K, Q6_K, Q5_0 and Q4_0 expert banks beside Q4_K — proven on Unsloth's UD-Q5_K_XL, UD-Q6_K_XL and Q8_0 builds; the MTP head loads in llama.cpp's layout; integer-dot and XMX kernels for the bigger quants (the Q8_0 build reads 87.4 → 103.9 tok/s on two cards). The decode step lost launches, a 3× faster sparse attention and a 4× faster router GEMV: two cards **41.1 → 44.4 tok/s**, the step at ~3K context 26.2 → 21.0 ms of GPU time, the output identical. Every chat renderer now keeps a control-token spelling inside a request's own text as text (a fetched page could open a turn or a tool call), a tool call whose JSON lost its last bracket is repaired, and DeepSeek-V4.1 serves with the expert ranking profiled on its own traffic (code-writing replies 7.8 → 12.8 tok/s). [Details](#new-in-v0236)
- **v0.2.35, November 2 — Flash-Next on N cards, and community GGUFs read right:** `ie serve --gpus N` runs [Flash-Next](#new-in-v0235) as an N-stage layer split (stage s owns layers [s·48/N, (s+1)·48/N)), with the request lanes, the draft head's rounds, the prompt cache, the restart points and the pictures all going through one chain, so no path can skip a stage; on this two-card box the 4-stage chain was proven byte-identical to the 2-stage one by running two stages per card (`IE_Q4E_LOGICAL_CARDS=2`), the way DeepSeek-V4.1's 4-card split was. The per-layer-embedding table of a community Q8_0 / UD-Q6_K_XL GGUF was read with the converter's IQ4_NL layout (garbage replies); it is read by its dtype now, and anything else is refused by name. The P2P context takes every card. An opt-in pinned-memory path for the expert uploads is there for boxes whose copy engine faults on the file mapping; here it cost 14–23 % of decode and made the first token 47 % later, so it is off by default.
- **v0.2.34, October 29 — Nanbeige4.3-33B, and the dense path three times faster with a prompt cache and prompt-lookup speculation:** [Nanbeige4.3-33B](https://huggingface.co/Nanbeige/Nanbeige4.3-33B) (a plain Llama-architecture dense model, Apache 2.0, 512K context, Qwen's ChatML `<think>` template) serves at **28.7 / 27.8 tok/s on two cards** at 0.9K / 5.3K of context in 65K (6.3 / 2.6 before the port), 19.3 on one card. The shared dense path (every K-quant `llama` / `qwen3` dense GGUF) got its Q6_K projections on the c32 int-dot kernel, the fa2 decode attention under tensor parallel, a prompt cache (turn 2 of a 5.4K-token conversation prefills in 1.7 s instead of 21.4, the reply byte-identical) and prompt-lookup `--spec` (a repeated passage at **78 tok/s** on two cards, 50 on one, the texts byte-identical to plain). The Nanbeige file is our own build from the authors' release. [Details](#new-in-v0234)
- **v0.2.33, October 23 — Flash-Next's request lanes take pictures, wake on demand, and run the draft head with `--spec`:** at `ie serve --parallel 4` an image prompt was refused and the three idle lanes took 20 % of the expert cache at the load; now a request's images are staged on its lane (the replies byte-identical to one lane's, alone or in a decoding group), a lane's VRAM is allocated on its first request (**224 / 227** resident experts a layer on the cards with one conversation, were 179 / 193), and `--spec` — Dream's speculation toggle — runs the MTP draft head's rounds on a lane decoding alone. At `--ctx 262000 --parallel 4 --slot-ctx 75000`, temperature 1.0: a 9.8K-token conversation **27.3 / 26.1 / 25.4 → 28.3 / 27.2 / 26.5 tok/s** over three turns, with `--spec` **29.5 / 28.0 / 27.2**; a 17.3K document 26.3 → 26.9, with `--spec` **30.0**; the tokens the same. [Details](#new-in-v0233)
- **v0.2.32, October 22 — the XMX decode attention keeps its output in registers:** the kernel the Qwen3.8-27B and the 35B-A3B class run from 4K context now uses one 32-lane work-group of two sub-groups per 64-key chunk (the scores and the softmax once, the next block's scores computed under this block's softmax, each sub-group's half of the output in registers), with the same bits. On the 35B-A3B: a 9.8K conversation **83.7 → 86.5 tok/s**, a 17K document 77.2 → 82.0, greedy decode at a 32K-token prompt 62.8 → 69.8 (+11 %); prompt reading unchanged. [Details](#new-in-v0232)
- **v0.2.31, October 22 — Qwen3.8-35B-A3B decodes 5–6 % faster, byte-identically:** the decode step's 705 kernel launches a card are now ~460 (one quantize per activation, the shared-expert gate inside the router launch, the DeltaNet prepare in one kernel, the residual folded into the next norm, SiLU fused with its quantize), with the same tokens. In `ie serve` at ctx 262144 with 6 lanes: one request **85.4 → 90.6 tok/s**, a 9.8K conversation 80.0 → 83.7, a 17K document 73.8 → 77.2, three at once 69.7 → 71.7 each; prompt reading unchanged. [Details](#new-in-v0231)
- **v0.2.30, October 22 — Flash-Next reads 35–45 % faster and its draft head is on by default; the 27B's lanes no longer starve its rounds and cache:** in `ie serve` on two cards at `--ctx 262000`, [Flash-Next](#new-in-v0230) reads a 9.8K-token conversation to its first token in **13.0 s** (was 16.7) and a 17.3K-token document in **21.1 s** (was 26.9); the bench reads unique text at **589 / 897 / 946 / 945 tok/s** at 2K / 8K / 16K / 32K (was 466 / 666 / 698 / 711), output byte-identical. The MTP draft head loads by itself when `mtp-head.gguf` sits beside the model (greedy decode +9–19 %, tokens identical; a sampled request gets speculative sampling and the rounds pause while they do not pay). The Qwen3.8-27B at `--parallel 8 --slot-ctx 60000` decodes **17.5 → 28.7 tok/s** and answers later turns from the prompt cache in **0.6–0.75 s** (were 4 s re-reads): its idle lanes had taken the VRAM the rounds and the cache needed. [Details](#new-in-v0230)
- **v0.2.28, October 21 — DeepSeek-V4.1's October 17 weights, faster tensor parallel, 27B Q8_0 drafts:** the [1017 update of DeepSeek-V4.1-Flash](#new-in-v0228) runs unchanged (perplexity 1.538 vs 1.517 for the September weights), and the disk prompt cache and the NVMe expert file now record the weight files they were made from. Tensor parallel (`IE_DS41_TP=1`) reads a 23.6K-token prompt at **325–352 tok/s** (was 280–288). The 27B's `--spec` lanes check three rows on Q8_0: one request **30.6 tok/s** (27.4), two at once 53.1 together (49.0), the same replies. GLM-5.3-Flash no longer refuses a conversation whose earlier reply was cut inside a tool call.
- **v0.2.27, October 21 — Qwen3.8-27B: MTP on the request lanes, Q4, pictures on the lanes; DeepSeek-V4.1 on more than two cards:** with `--spec --parallel N` the [27B's request lanes](#new-in-v0227) draft with its MTP head: one request writes **38 tok/s** at Q4_K_M (27.2 plain) and **27.4** at Q8_0 (17.4), two at once 63.1 together (51.8), with the same replies. The 27B's Q4_K_M decodes 27.5 tok/s on two cards (22.8) and 27.8 on one (19.1). Pictures work on the request lanes of the 27B and the 35B-A3B class, a VRAM leak of about 100 MiB a card per request is fixed, and DeepSeek-V4.1-Flash runs on more than two cards, with opt-in tensor parallel (`IE_DS41_TP=1`: 17.2 tok/s decode on two B70s against 14.6). [Details](#new-in-v0227)
- **v0.2.26, October 20 — GLM-5.3-Flash served fast, and issue #2:** in `ie serve`, [GLM-5.3-Flash](#new-in-v0226) reads a 9.6K-token agent prompt in **32.4 s** (was 243 s), answers later turns from the prompt cache in **9.5–9.7 s** (was 273–311 s) and decodes **13.5–14.3 tok/s** (was 10.8–11.5); the re-published `glm5-next` GGUF loads. Host↔device copies on the Qwen3.8-27B and 35B-A3B two-card splits and in `--spec`'s draft head go through pinned memory, at most 64 MiB a copy, for [issue #2](https://github.com/Red-Weasel/machx-inference-engine/issues/2) (a B70 wedged under the 27B). [Details](#new-in-v0226)
- **v0.2.25, October 20 — two new models:** [Laguna S 2.1](#new-in-v0225) (118B-A8B) and Inkling-Small (276B-A12B) run in `ie serve` on one card or two; Laguna writes **33.7–35.1 tok/s** on two cards. DeepSeek-V4.1-Flash decodes **10.6 % faster** with byte-identical output. Host↔device copies on the new models and in the VRAM self-test go through pinned memory, and the 27B's `ie serve` no longer crashes on exit. [Details](#new-in-v0225)
- **Video, October 5–6:** [LTX-2.5](docs/ltx25/LTX25_ON_ARC.md) makes 5 seconds of 1280×704 video with sound in about 21 s on two Arc Pro B70 cards (stock PyTorch: 79 s).
- **v0.2.23, October 12 — MiMo faster:** MiMo-V2.6-Flash writes **23–26 % faster** with the same tokens (27.8–28.3 tok/s with its drafter, 21.8–23.3 before) and reads long prompts up to **43 % faster** in `ie serve` (37,810 tokens: 92.5 → 53.4 s). DeepSeek-V4.1-Flash decodes about 7 % faster. [Details](#new-in-v0223)
- **v0.2.21, October 7 — Flash-Next sees long images:** Flash-Next answered image prompts of more than 2,048 tokens as if there were no image (v0.2.10 through v0.2.20); fixed. A conversation edited in the middle restarts from a saved point on Flash-Next too (28.5 → 18.4 s on a 15.7K-token prompt), and image conversations keep their restart points (second turn on Flash-Next 24.8 → 3.0 s). `--spec` is now offered for the 35B-A3B class and Flash-Next. [Details](#new-in-v0221)
- **v0.2.20, October 5 — one card:** an Arc Pro B70 now runs the Qwen models on the same fast code as two cards. On **one** card the 27B at Q6_K reads **823 tok/s** (it was 190) and writes 22 (33 with `--spec`), and the 35B-A3B class at Q5_K_M reads **1,337** (that file did not load before) and writes 87. A load is tried as asked: memory estimates warn, they do not refuse. [Details](#new-in-v0220)
- **v0.2.18, October 5:** replies that copy text already in the conversation are written several times faster with `--spec` (a 1,800-token file edit: 108 s → 28 s on the 27B, 24 s → 7 s on the 35B-A3B class, 69 s → 31 s on Flash-Next), and a conversation edited in the middle restarts from a saved point. [Details](#new-in-v0218)
- **v0.2.13, October 4 — two cards:** prompts are read 1.4–3.7× faster on the Qwen models. The 27B goes from 1,037 to **2,962 tok/s** at Q8_0 and from 987 to 1,378 at Q6_K; the 35B-A3B class at Q8_0 from 1,816 to 2,896. [Details](#new-in-v0213)

<sub>Why 2,962 and 823 are not a slowdown: reading speed depends on the card count and the file. The same 27B reads 2,962 tok/s at Q8_0 on two cards, 1,378 at Q6_K on two cards and 823 at Q6_K on one card.</sub>

Intel Arc is a genuinely capable AI GPU that inference tooling has mostly ignored. **Mach X is built for it from the metal up** — no fork of llama.cpp, no PyTorch in the language-model engine (the video pipeline uses PyTorch's Intel GPU build), no vendor runtime. Hand-written SYCL kernels (XMX matrix engines, int-dot quantized GEMV, tiled FlashAttention), an OpenAI-compatible server, tensor-parallel multi-GPU, and day-one support for the newest model architectures — often running them fast on Arc *before* anyone else does.

---

## ⚡ What people run on it

<sub>Per-model launch settings, the sampler each model is served with, and the figures measured there: [docs/MODEL_SETTINGS.md](docs/MODEL_SETTINGS.md).</sub>

One video model and seven language models, each run on **two Arc Pro B70 cards** (64 GB VRAM), with host RAM holding the
experts that do not fit. Dates, workloads and methods are in [Benchmarks](#benchmarks); every date is 2026.

### 🆕 New: video with LTX-2.5

<table>
<tr>
<td width="64" align="center" valign="middle"><img src="docs/images/logo-ltx.png" width="48" height="48" alt="Lightricks LTX"></td>
<td align="left" valign="middle"><b>LTX-2.5</b> · Lightricks' text-to-video model, with sound<br>
<b>5 s of 1280×704 video in about 21 s</b> on two Arc Pro B70 cards (stock PyTorch: 79 s) · <b>a clip every 17 s</b> with one process per card · loads in 20 s</td>
</tr>
</table>

- **What runs:** the transformer is stored in 8 bits (the Q8_0 layout, 19 GB, so a whole copy fits one 32 GB card). Both cards work in every block, the 8-bit weights go straight into the XMX multiply through Mach X's own video kernels, and the model card's two-stage flow does the rest (8 steps at half size, a 2× upscale, 3 steps at full size). Measured October 5–6.
- **Not the language-model engine:** the video pipeline runs in Python on PyTorch's Intel GPU build, with Mach X kernels called on PyTorch's own queue. The video scripts are not in this repository yet.
- **Quality:** the Mach X kernels add no loss of their own against stock operations on the same 8-bit weights (28.4 dB PSNR, 0.954 SSIM); the 8-bit weights themselves cost about 26 dB against bf16 — the same scenes, with small changes in detail.
- **Known issue:** about one clip in 30 comes out invalid (all NaN) on the test machine. The script catches it, saves the evidence and makes the clip again once; the cause is not found yet.
- **Every step, the rejected experiments and the numbers:** [LTX-2.5 on two Arc Pro B70 cards](docs/ltx25/LTX25_ON_ARC.md).

### Language models

<table>
<thead>
<tr>
<th align="left" colspan="2">Model</th>
<th align="left">Weights</th>
<th align="left">Prefill <sub>tok/s</sub></th>
<th align="left">Decode <sub>tok/s</sub></th>
</tr>
</thead>
<tbody>
<tr>
<td width="48" align="center" valign="middle"><img src="docs/images/logo-qwen.png" width="36" height="36" alt="Qwen"></td>
<td align="left" valign="middle" nowrap><b>Qwen3.8-27B</b><br><sub>dense · measured Oct 4–5<br>prompt cache · vision · 16 lanes</sub></td>
<td align="left" valign="middle" nowrap>Q8_0 GGUF</td>
<td align="left" valign="middle" nowrap><b>2,962</b> <sub>2.4K</sub><br><b>3,001</b> <sub>10.7K</sub></td>
<td align="left" valign="middle" nowrap><b>46.2</b> <sub>both cards per layer, <code>--spec</code></sub><br><b>24.3</b> <sub>layer split, <code>--spec</code></sub> · <b>17.1</b> <sub>plain</sub></td>
</tr>
<tr>
<td width="48" align="center" valign="middle"></td>
<td align="left" valign="middle" nowrap><b>Nanbeige4.3-33B</b><br><sub>dense (llama arch) · measured Oct 29<br>two cards · 65K context · prompt cache · lookup spec</sub></td>
<td align="left" valign="middle" nowrap>Q6_K GGUF<br><sub>27 GB</sub></td>
<td align="left" valign="middle" nowrap><b>367</b> <sub>at 0.9K</sub><br><b>254</b> <sub>at 5.3K</sub></td>
<td align="left" valign="middle" nowrap><b>28.7</b> <sub>at 0.9K</sub><br><b>27.8</b> <sub>at 5.3K</sub> · <b>78</b> <sub>on repeats, --spec</sub></td>
</tr>
<tr>
<td width="48" align="center" valign="middle"><img src="docs/images/logo-qwen.png" width="36" height="36" alt="Qwen"></td>
<td align="left" valign="middle" nowrap><b>Qwen3.8-35B-A3B</b><br><sub>MoE · measured Oct 4–22<br>16 lanes · 15-agent replay in 77 s</sub></td>
<td align="left" valign="middle" nowrap>Q8_0 GGUF</td>
<td align="left" valign="middle" nowrap><b>2,896</b> <sub>2.4K</sub><br><b>2,808</b> <sub>10.7K</sub></td>
<td align="left" valign="middle" nowrap><b>89.0</b> <sub>at 2K</sub><br><b>86.6</b> <sub>at 9.8K</sub></td>
</tr>
<tr>
<td width="48" align="center" valign="middle"><img src="docs/images/logo-qwen.png" width="36" height="36" alt="Qwen"></td>
<td align="left" valign="middle" nowrap><b>Qwen3.8-Flash-Next</b><br><sub>MoE · measured Oct 22<br>native vision · 16 lanes</sub></td>
<td align="left" valign="middle" nowrap>UD-Q4_K_XL GGUF<br><sub>104 GB</sub></td>
<td align="left" valign="middle" nowrap><b>978</b> <sub>at 8K</sub><br><b>1,031</b> <sub>at 16K</sub></td>
<td align="left" valign="middle" nowrap><b>38.9</b> <sub>MTP head, greedy</sub><br><b>35.6</b> <sub>plain</sub></td>
</tr>
<tr>
<td width="48" align="center" valign="middle"><img src="docs/images/logo-mimo.png" width="36" height="36" alt="Xiaomi MiMo"></td>
<td align="left" valign="middle" nowrap><b>Xiaomi MiMo-V2.6-Flash</b><br><sub>MoE · measured Oct 12<br>native vision · tool calls · 120K context</sub></td>
<td align="left" valign="middle" nowrap>FP8 + MXFP4<br><sub>178 GB safetensors</sub></td>
<td align="left" valign="middle" nowrap><b>596–630</b> <sub>at 5–6K</sub><br><b>708–716</b> <sub>at 38K</sub></td>
<td align="left" valign="middle" nowrap><b>27.8–28.3</b> <sub>with drafter</sub><br><b>16.9–18.9</b> <sub>plain</sub></td>
</tr>
<tr>
<td width="48" align="center" valign="middle"></td>
<td align="left" valign="middle" nowrap><b>Tencent Hy4-flash</b><br><sub>MoE + n-gram memories · measured Nov 19<br>native vision · tool calls · 262K context</sub></td>
<td align="left" valign="middle" nowrap>8-bit expert pack<br><sub>225 GB, made from the BF16 release</sub></td>
<td align="left" valign="middle" nowrap><b>487</b> <sub>at 4.9K</sub><br><b>462–470</b> <sub>at 25K</sub></td>
<td align="left" valign="middle" nowrap><b>22.6–25.8</b> <sub>short prompt</sub><br><b>22.4–24.2</b> <sub>after 25K</sub></td>
</tr>
<tr>
<td width="48" align="center" valign="middle"><img src="docs/images/logo-deepseek.png" width="36" height="36" alt="DeepSeek"></td>
<td align="left" valign="middle" nowrap><b>DeepSeek-V4.1-Flash</b><br><sub>MoE · measured Sep 16–27<br>native vision · tool calls · 223K context</sub></td>
<td align="left" valign="middle" nowrap>FP8 + MXFP4<br><sub>475 GB safetensors</sub></td>
<td align="left" valign="middle" nowrap><b>304</b> <sub>at 2K</sub><br><b>319</b> <sub>at 32K–223K</sub></td>
<td align="left" valign="middle" nowrap><b>14.9–15.3</b> <sub>one request</sub><br><b>25.1–25.8</b> <sub>two lanes together</sub></td>
</tr>
<tr>
<td width="48" align="center" valign="middle"><img src="docs/images/logo-deepseek.png" width="36" height="36" alt="DeepSeek"></td>
<td align="left" valign="middle" nowrap><b>DeepSeek-V4-Flash</b><br><sub>MoE · measured Sep 11<br>tool calls · prompt cache</sub></td>
<td align="left" valign="middle" nowrap>MXFP4 + Q8_0<br><sub>155 GB GGUF</sub></td>
<td align="left" valign="middle" nowrap><b>571</b> <sub>at 4K</sub></td>
<td align="left" valign="middle" nowrap><b>26.1</b> <sub>at 4K</sub><br><b>32.7</b> <sub>short prompt</sub></td>
</tr>
<tr>
<td width="48" align="center" valign="middle"><img src="docs/images/logo-glm.png" width="36" height="36" alt="Z.ai GLM"></td>
<td align="left" valign="middle" nowrap><b>GLM-5.3-Flash</b><br><sub>MoE · measured Oct 20<br>MTP draft · prompt cache</sub></td>
<td align="left" valign="middle" nowrap>UD-Q4_K_XL GGUF<br><sub>host-resident experts</sub></td>
<td align="left" valign="middle" nowrap><b>300</b> <sub>at 9.6K, served</sub></td>
<td align="left" valign="middle" nowrap><b>13.5–14.3</b> <sub>as served</sub><br><b>14.0–14.4</b> <sub>runner, at 16K</sub></td>
</tr>
</tbody>
</table>

<sub>Prefill is prompt reading and decode is writing, in tokens per second; 2.4K and 10.7K are prompt lengths in tokens (`ie-prompt-bench`, prompt cache off, greedy). "Plain" is without speculative decoding; `--spec` is speculative decoding: the 27B's own MTP draft head, and on Flash-Next lookup drafts, which pay only on replies that copy text already in the conversation. Qwen figures were measured on community fine-tunes of the models: the 35B-A3B on the Qwen3.8-35B-A3B Distill (the September 26 – October 1 rows of [Benchmarks](#benchmarks) used a Qwen3.6-35B-A3B fine-tune). GLM's 300 and 13.5–14.3 are `ie serve` with its defaults on a 9.6K-token agent prompt (October 20), and 14.0–14.4 the standalone runner with its MTP draft at 16K; Flash-Next's decode with its MTP head in the standalone runner is 37.1–38.2 chat and 44.4–44.6 code (September 27), and `ie serve` does not load that head. Every figure, with its date and conditions, is listed below.</sub>

<details>
<summary><b>Every figure, with its date and conditions</b></summary>

**Qwen3.8-27B** · Q8_0 GGUF, split over both cards
- **Prefill:** 2,962 / 3,001 tok/s at 2.4K / 10.7K tokens (`ie-prompt-bench`, prompt cache off, greedy; October 4, v0.2.13; it was 1,037 / 820 before). Q6_K: 1,378 / 1,549. An earlier version of this table said 945 tok/s at 2K, measured in August.
- **Decode:** 17.1 tok/s plain; 24.3 with `--spec` (`ie serve`, temperature 0.7, short prompt) and 29.7 as the median of five short prompts (bench, greedy). Q6_K 21.5 / 19.8 plain, 26.9 / 21.6 with `--spec`; Q5_K 23.3 / 21.4 and 26.3 / 22.9 (2.4K / 10.7K-token prompts, October 4–5). With `IE_QWEN35_TP=1` (both cards on every layer, [v0.2.48](#new-in-v0248), November 28): 46.2 greedy and 35–39 at temperature 0.7 with `--spec`, against 30.8 and 23.3 in the layer split at the same launch.
- **Serving:** prompt cache (layer-split); 16 requests at once at 153.5 tok/s together, 17.2–17.3 alone (`--ctx 8192 --parallel 16`, October 1); a reply that returns a file with one identifier renamed (1,800 tokens, temperature 0.7) takes 108.5 s plain and 28.4 s with `--spec`. With `--spec --parallel N` the lanes draft with the MTP head (v0.2.27, October 21, greedy): one request 17.4 → 27.4 tok/s, four at once 64.8 / 63.9 together.
- **Q4_K_M** (October 21, v0.2.27, a Q4_K_M re-quantized from the Q8_0): decode 27.5 tok/s on two cards and 27.8 on one; a 3,382-token prompt read at 1,393 / 1,045 tok/s; one request with `--spec` 37.1–39.6, at `--parallel N` 36.0–40.2 alone and 63.1 for two together. v0.2.29 (3 rows a round, the integer-dot kernel): one request 41.9 tok/s on the lanes and 38.9 at `--parallel 1`, two together 67.8; huihui-ai's Q4_K made from BF16 43.4 / 42.5 / 74.0.
- **One card** (Q6_K, October 5): prefill 823 / 830, decode 22.0 / 20.4, 32.6 / 19.8 with `--spec`.

**Qwen3.8-35B-A3B** · Q8_0 GGUF, split over both cards; measured on community fine-tunes (October 4–5: the Qwen3.8-35B-A3B Distill; earlier rows: a Qwen3.6-35B-A3B fine-tune, where this README says "35B-A3B class")
- **Prefill:** 2,896 / 2,808 tok/s at 2.4K / 10.7K tokens (October 4, v0.2.13; it was 1,816 / 1,256). One request, cold prompt: 2K in 1.28 s (October 2), 8K in 5.96 s, 32K in 48.4 s (October 1, before v0.2.13).
- **Decode (v0.2.32, October 22):** the XMX decode attention rewritten with the same bits: served at ctx 262144 with 6 lanes a 9.8K-token conversation 86.5 / 86.1 / 83.3 tok/s over three turns (v0.2.31: 83.7 / 82.9 / 78.7), a 17.3K-token document 82.0 (77.2); `ie-prompt-bench` greedy at 2K / 9.8K / 17K / 32K-token prompts 89.0 / 86.6 / 82.4 / 69.8 (89.2 / 83.8 / 77.2 / 62.8); prefill unchanged. [Details](#new-in-v0232)
- **Decode (v0.2.31, October 22):** served at ctx 262144 with 6 lanes, temperature 0.6: 90.6 tok/s on short prompts, 83.7 / 82.9 / 78.7 over the three turns of a 9.8K-token conversation, 77.2 at a 17.3K-token document, 71.7 each with three requests at once (v0.2.30: 85.4; 80.0 / 79.5 / 75.0; 73.8; 69.7), the same tokens; `ie-prompt-bench` (greedy, prompt cache off) at 2K / 9.8K / 17K / 32K-token prompts 84.4 / 78.9 / 73.4 / 60.5 → 89.2 / 83.8 / 77.2 / 62.8, prefill unchanged at 2,465 / 2,677 / 2,643 / 2,219. [Details](#new-in-v0231)
- **Decode (earlier):** 78.2 / 72.5 tok/s plain at 2.4K / 10.7K tokens (October 4–5); 85.7 on a short prompt (October 1); 60.9 at a 33K-token prompt (September 30). One card, Q5_K_M: 87.2 / 82.9 (October 5).
- **Serving:** up to 16 requests at once, the lane count picked at load: 16 at 414.1 tok/s together, 25.9 each (October 1); the 15-agent replay takes 77.1–77.2 s (October 4; 116.1 s before v0.2.13); a file edit takes 24.3 s plain and 7.1 s with `--spec`; XML tool calls and reasoning in the OpenAI fields; native Q6_K / Q5_K; image input with `--mmproj`, on every request lane since v0.2.27.

**Qwen3.8-Flash-Next** · UD-Q4_K_XL GGUF (104 GB)
- **Lanes (v0.2.33, October 23):** pictures on all request lanes (replies byte-identical to one lane's); a lane's VRAM is allocated on its first request, so one conversation keeps 224 / 227 resident experts a layer on the cards (were 179 / 193 with three idle lanes); the MTP draft head's rounds run on a lane decoding alone with `--spec` (Dream's speculation toggle). At `--ctx 262000 --parallel 4 --slot-ctx 75000`, temperature 1.0: a 9.8K-token conversation 27.3 / 26.1 / 25.4 → 28.3 / 27.2 / 26.5 tok/s over three turns, with `--spec` 29.5 / 28.0 / 27.2; a 17.3K-token document 26.3 → 26.9, with `--spec` 30.0. [Details](#new-in-v0233)
- **Prefill:** 628 / 978 / 1,031 / 1,006 tok/s on unique 2K / 8K / 16K / 32K-token prompts at `--ctx 40000` (bench, October 22, v0.2.30; it was 461 / 677 / 712 / 725) and 589 / 897 / 946 / 945 at `--ctx 262000`; served at that context a 9.8K-token conversation reaches its first token in 13.0 s (was 16.7) and a 17.3K-token document in 21.1 s (was 26.9). The expert cache kept re-uploading the whole bank every chunk (`IE_Q4E_PF_RING`, default 96 slots; 0 = the old behaviour); output byte-identical (greedy text and a 4,096-token perplexity to every digit). Earlier figures: 470 new text / 688 repeated prompt (October 4).
- **Decode:** the MTP draft head loads by itself from `mtp-head.gguf` beside the model (`scripts/fetch_mtp_head.py` + `scripts/mtp_to_gguf.py` make it from the official checkpoint; `IE_Q4E_MTP=0` = off): greedy 35.6 → 38.9 tok/s on short prompts and 26.4 → 31.4 at 8–64K of context, tokens identical to plain decoding; a sampled request (temperature 1.0, top_k 20) gets speculative sampling — the plain sampler's distribution — at 30–33 tok/s where plain gives 31 (the rounds pause by themselves while they do not pay). Its prefill cost is ~1 % (was 17 %) and its experts load as a Q8_0 bank. `--spec` alone = the lookup drafts (40.7 on a copy prompt, 26.9 plain).
- **Serving:** native vision; up to 16 requests at once (two at 59.0–62.6 tok/s together, ×1.94–2.06; 16 at 118.4 with row batching and 128.0 at `--ctx 8192`); a file edit takes 68.7 s plain and 30.7 s with `--spec`. Image prompts longer than 2,048 tokens are read with the image since v0.2.21 (v0.2.10 through v0.2.20 dropped it).

**Xiaomi MiMo-V2.6-Flash** · 178 GB safetensors (FP8 dense, MXFP4 experts), 256 GB RAM
- **Prefill:** 596–630 tok/s at 5.4–6K and 708–716 at 38K in `ie serve`, the two cards reading overlapping pieces of the prompt (v0.2.23, October 12; 416–465 and 409–414 with that off, same build); earlier builds 434–438 at 32K and 322 at 120K (September 22–27).
- **Decode:** 27.8–28.3 tok/s with its DFlash drafter on seven agent-style prompts and 16.9–18.9 without (v0.2.23, October 12; 21.8–23.3 and 14.1–14.7 with the new code switched off, same tokens); four requests at once 25.6 tok/s together (20.6 off). Earlier builds: 23.1–23.9 chat with the drafter, 24.3 on agent-style copy edits (September 22); `--parallel 2` / `4` 28.38 / 28.46 together (September 26).
- **Also:** released and running the same day; its bundled DFlash drafter, native vision, tool calls, thinking on/off, 120K context verified, other conversations kept in host memory, up to 16 requests at once in `ie serve` (`--parallel N`, [below](#several-requests-at-once-request-lanes)).

**DeepSeek-V4.1-Flash** · 475 GB safetensors (FP8 dense, MXFP4 experts), 256 GB RAM
- **Prefill:** 304 tok/s at 2K, 319 at 32K–223K (September 16–17).
- **Decode:** 12.8 tok/s chat, 14.0 in agent loops (September 17–18); 14.9–15.3 for one request on two tool-calling prompts (September 27); with `ie serve --parallel 2`, 25.1–25.8 together (×1.68–1.69 against one request in the same run); 25.7 together at 16.
- **Also:** native vision, tool calls, 223K context, 1–2 s follow-up turns from the prompt cache, a disk prompt cache that survives rebuilds, up to 16 requests at once in `ie serve` (`--parallel N`, [below](#several-requests-at-once-request-lanes)).

**DeepSeek-V4-Flash** · 155 GB GGUF (MXFP4 experts, Q8_0 dense)
- **Prefill** 571 tok/s at 4K; **decode** 26.1 tok/s at 4K, 32.7 on a short prompt; tool calls, prompt cache. Measured on the previous driver stack (September 11).

**GLM-5.3-Flash** · UD-Q4_K_XL GGUF, host-resident experts
- **Served (`ie serve`, October 20):** a 9.6K-token agent prompt is read at 300 tok/s (first token in 32.4 s, was 243 s); each later turn restores the conversation from the prompt cache and answers in 9.5–9.7 s (was 273–311 s); decode 13.5–14.3 tok/s with the MTP draft, which is on by default (was 10.8–11.5). Prefill runs expert batches of 32+ rows (split-K GEMMs), dense projections and MLA absorbs on XMX, in 2048-token chunks. [Measurements](docs/glm53/SERVE_SPEED_2026-10-19.md).
- **Standalone runner:** prefill 156.4 tok/s at 16K (September 27); decode 14.0–14.4 tok/s at 16K (`ie-glm5next-run`, MTP draft).
- **Also:** two-GPU pipelined prefill, request lanes in a test tool (two lanes ×1.68 against one request). `ie serve` runs GLM one request at a time.

</details>

**Also runs:** <img src="docs/images/logo-openai.png" width="22" height="22" alt="OpenAI" align="middle"> gpt-oss-120B (the former flagship) and 20B · <img src="docs/images/logo-gemma.svg" width="22" height="22" alt="Gemma" align="middle"> Gemma-4 31B and 26B-A4B · the Qwen3, Qwen3-Next and Qwen2.5 families · Llama-, Mistral-, Phi- and Granite-compatible GGUFs. See [Supported architectures](#supported-architectures).

Everything runs behind one OpenAI-compatible server (`ie serve`) with tool calls. Since v0.2.0, `ie supervise` puts
several servers — one per card set — behind **one endpoint that routes by model name**, and the
[Dream Agent Harness](https://github.com/Red-Weasel/Dream-Agent-Harness) drives either one as a local agent. Since
v0.2.6, `ie serve` picks its own number of request lanes and serves a lead with up to 15 sub-agents on the 35B-A3B
class ([New in v0.2.6](#new-in-v026)).

<sub>Logos are trademarks of their owners and identify the models only; they imply no endorsement.</sub>

---

### Serving and evaluation notes

- **Guarded Qwen request lanes.** Flash-Next, 35B-A3B and 27B apply the request's grammar to every sampled token. On the 27B a guarded request keeps its draft rounds: the grammar is applied row by row inside the round ([v0.2.52](#new-in-v0252)). On Flash-Next a guarded request uses ordinary decoding so the grammar advances between picks; other requests still use draft rounds. A single active request on a lane server is covered. Explicit `--parallel 1` takes a separate serial path, guarded since [v0.2.53](#new-in-v0253).
- **27B placement.** On two B70s, use `IE_QWEN35_TP=1` for cached conversations. For fresh long prompts the layer split reads faster. At the 222222-token Q8_0 preset, tensor parallel measured 46.2 tok/s greedy decode and 1504 tok/s cold prefill. The layer split measured 30.8 and 2467 respectively.
- **27B evaluation.** `ie-q27-ppl` puts the output head on the serving card in both modes. Its reference identifies the evaluated token sequence and ordered vocabulary. Regenerate older references with `--ref-out` before comparing another quant with `--ref-in`. Across 511 next-token predictions on coding prompts, Q8_0 and Q6_K measured perplexity 3.2186 and 3.2246. Top-token agreement was 98.43%, with 0.00176 nats of KL over the 64 reference tokens and the remaining vocabulary grouped together.
- **Flash-Next continuations.** `IE_Q4E_PREFILL_STATS=1` reports resident jobs, uploaded bytes and wave counts. On three cached tool returns, `IE_Q4E_PF_RETAIN_FREQ=1` cut expert upload payload from 57.18 to 53.78 GiB. Median prefill was 2.962 s by default, 2.956 s with retention and 2.984 s with the separate `IE_Q4E_PF_HITS_FIRST=1` wave split. Both experiments remain opt-in. [Measurement procedure](tools/qwen4exp_prefill_measurement.md).
- **DeepSeek-V4.1.** `IE_DS41_MISS_WAIT_PROFILE=1` reports the remaining upload, disk-reader and CPU-worker waits per layer, plus any pending exchange or prefetch wait on one-row decode with a layer split. The diagnostic synchronizes the compute queue. Use a separate uninstrumented run for serving latency. Expert prefetch remains off by default. In a four-token run at 265000 context with host pinning capped at 96 GiB, the 95th-percentile layer waits were 16.06 ms for disk, 0.75 ms for demand uploads and 0.81 ms for CPU work (160 samples). An earlier run at the automatic 196.8 GiB cap encountered severe host paging and was stopped. These measurements do not establish an optimal pin cap.

On the two-card 27B preset, Q8_0 and Q6_K each made 8/8 expected tool calls with two requests in flight. Both also honored a named tool choice on a solo sampled request. In three greedy coding tasks with reasoning off, both passed the retry decorator and failed the same reversed-range and rollback-DSU tests. Median per-request decode across those three coding answers was 32.4 tok/s for Q8_0 and 38.1 for Q6_K. (Those two figures are from before v0.2.52, when a request with tools ran without draft rounds.) With reasoning enabled at seed 19, each passed an additional tool call. On the range fix, Q8_0 exhausted its 3,072-token budget before producing code. Q6_K finished in 1,237 tokens and still failed the reversed-range check. These small samples support a speed-oriented Q6_K choice for cached conversations.

<a id="new-in-v0253"></a>
## 🆕 New in v0.2.53

### Qwen3.8-27B: several requests at once, with drafts

With `--spec`, requests that decode together can share one step in which each checks its own drafts. Three or more doing so used to be slower than not drafting at all, for two reasons that are both fixed:

- **Row groups of six or more rows use the matrix engine.** The batched integer dot reads the weights at full bandwidth up to about four rows and is compute-bound above that (`ffn_down`: 212 µs at 4 rows, 388 at 8, 788 at 16). From six rows a group now takes the in-place 8-bit matmul the prompt chunks use (`IE_QWEN35_ROWS_S8_MIN`, default 6).
- **The lanes' drafts are made in one pass.** Each lane's draft reads the whole draft head; they ran one after another while the cards waited. Now two to eight lanes draft together, each weight read once.

Measured on 2 × Arc Pro B70, November 29, Q8_0, `IE_QWEN35_TP=1 --gpus 2 --ctx 222222 --parallel 8 --slot-ctx 60000 --spec`, greedy, tok/s of all requests together:

| Requests at once | v0.2.52 | v0.2.53 |
|---|---|---|
| 1 | 43.9 | 43.9 |
| 2 | 63.0 | **75.4** |
| 3 | 72.1 | **89.4** |
| 4 | 88.6 | **111.5** |
| 5 | 104.0 | **120.2** |
| 8 <sub>(five lanes, the rest queue)</sub> | not measured | 110.9 |

- **On an all-Q8_0 file** up to five lanes share draft rounds (`IE_QWEN35_ROUND_LANES`). **A file with K-quant tensors keeps two**: its row kernel has no matrix-engine route, and five lanes in shared rounds measured slower there (Q6_K: 77 against 114 tok/s at five). Two at once on Q6_K: 72.7 → 82.5.
- **These are short-prompt figures; the gain shrinks with context.** A round's rows each pay their request's attention over its whole context, while the weights are read once a step. With four 40K-token conversations already read and decoding together, shared rounds give 54.2 tok/s and plain shared steps 59.3. So lanes share rounds only while their contexts sum to at most 100,000 tokens (`IE_QWEN35_ROUND_CTX_BUDGET`); above that they decode in plain shared steps as before. One request alone at 40K: 24.6 tok/s without drafts (27.7 at a short context).
- **Checked:** the 45-question quiz, 45 of 45 with the same token count; tool calls 4 of 4 and 2 of 2; a staggered pair in both modes. A request that shares a step is not bit-equal to the same request alone: a near-tie token can differ.

### Qwen3.8-27B both-cards mode: prompts read 22–27 % faster

In `IE_QWEN35_TP=1` the two cards exchange their partial sums twice a layer. For a prompt chunk that is 5 MB each way, 128 times a chunk, and the direct card-to-card copy moves it at 5.45 GB/s here (960 µs). Card → pinned host memory → the other card runs at about 27 GB/s a hop (390 µs for both hops), so a chunk's sums now take that route (`IE_QWEN35_TP_HOST_MIN_KB`, default 256; a decode step's 10 KB stays on the direct copy). A new 12.6K-token prompt: 1,574 → 1,994 tok/s; a 39.9K-token one: 1,349 → 1,641. The layer split still reads faster (2,467 at 10.7K).

### Inkling 2 Mini

- **Prompt reading: 690 → 889 tok/s on one card, at the same precision** (7,900 tokens, prompt chunk 256). Its dense projections were 40 % of a prompt read on a tiled fp32 kernel. A chunk's rows now go through oneDNN's fp32 matmul, the weights rewritten into a scratch per call, so no extra copy is stored. After an 8K-token prompt the last-position logits sit as close to the pure fp32 path as before (KL divergence 1.8e-8 both ways). At `--gpus 2 --ctx 256000 --parallel 6` a new 16.3K-token prompt reads at 798 tok/s on a sub-agent lane (634).
  - **`IE_INKLING2_LINEAR_GEMM_F16=1`** runs them in fp16 on the matrix engine instead: 939 tok/s, at a KL divergence of 1.0e-3 from the fp32 path (same top-5 tokens). Off by default. `IE_INKLING2_LINEAR_GEMM=0` restores the tiled kernel.
- **The main lane reads prompts in chunks of 512** when card 0 has the memory (it holds one lane capped at `--ctx`, so memory is left that no context can use): a new 16.3K-token prompt on the main lane reads at 859 tok/s against 798 on a sub-agent lane at `--ctx 256000 --parallel 6`, the lane still 256,000 positions.
- **A tool-call guard.** Inkling had none: a call's JSON was unchecked and a forced `tool_choice` was ignored. A call's body is now checked character by character while it is written (`{"name": string, "args": object}`, valid JSON throughout, closed only when complete), `tool_choice` `none` / `required` / a named function is honoured, and a stop token cannot land inside a call. No speed cost (58.6–59.3 tok/s with tools against 58.1–60.6 without).
- **The main-lane card no longer idles.** With the main lane on, card 0 took only `"ie_lane": "main"` requests. A client that never sends that left it unused: on four cards, prompt reading was capped at three streams and a fourth new prompt waited a whole read behind them. Until the first `main` request, card 0 serves any request; that request reserves it.

### Also new

- **Flash-Next lanes:** a request with tools keeps its draft rounds (the guard applied row by row, as on the 27B).
- **`--parallel 1` on the Qwen family now has the tool-call guard** (Flash-Next, 27B, 35B): the serial decode loop applies the request's grammar before each sample, and a named or required `tool_choice` is honoured. Drafts stay on. Checked November 30 at `--gpus 2 --ctx 131000 --parallel 1 --spec` on Flash-Next (UD-Q4_K_XL) and the 27B layer split (Q8_0): tool calls 4 of 4, a forced or required choice gave a call in 10 of 10, `tool_choice: none` gave none. A 300-token prose reply with a tools list: 28–33 tok/s against 33–37 without on Flash-Next, 25–27 against 23–24 on the 27B (two runs each). The 35B takes the same loop and was not run. `IE_TOOL_GUARD=0` turns it off.
- **Measured and left off:** Inkling 2 Mini's own draft head (33–49 tok/s against 59.6 plain: every extra row reads its own experts); 8-bit copies of its dense matrices for decode (`IE_INKLING2_DENSE_Q8=1`: +13 % for one conversation, KL 1.6e-3, +1.1 GiB).


---

<a id="new-in-v0252"></a>
## 🆕 New in v0.2.52

### The tool-call grammar on every token, and the drafts stay on

A request with `tools` gets a guard: a grammar over the reply that rules out tokens which would break a tool call (an unknown tool name, a parameter the schema does not have, a call cut off by a stop token).

- **The hole:** on the Qwen request lanes the guard was not applied inside a draft round (`--spec`), where several rows are sampled before any token is committed. A tool call written during a round was unchecked.
- **Enforced everywhere:** Flash-Next, 35B-A3B and 27B lanes now filter the whole vocabulary on every sampled token, and a row with no valid token ends that request alone instead of the whole step.
- **The 27B keeps its drafts:** a guarded round's rows are sampled in order against a copy of the request's guard that advances with each pick; the request's own guard advances on the rows that are kept. (Flash-Next takes ordinary steps for a guarded request.)
- **No row copies in ordinary text:** which tokens are invalid does not depend on their scores, and outside a call's tags only the stop tokens and the tokens holding the tag's first character can be. Those are named on the CPU and ruled out on the card. The whole 248,320-entry row goes to the CPU and back only inside a call.

Measured on 2 × Arc Pro B70, November 28, Qwen3.8-27B Q8_0, `IE_QWEN35_TP=1 --gpus 2 --ctx 222222 --parallel 8 --slot-ctx 60000 --spec`, one greedy request of 300 tokens that calls no tool:

| | tok/s |
|---|---|
| No `tools` in the request | 35.1 |
| `tools`, v0.2.51 (no guard inside a round) | 36.0 |
| `tools`, guard enforced by turning the rounds off | 25.6 |
| `tools`, guard inside the round | 32.2 |
| `tools`, guard inside the round, invalid tokens ruled out on the card (v0.2.52) | **36.1** |

Checked: four tool-call prompts give 4 of 4 correct calls one at a time and 2 of 2 with two sampled requests at once (their draft rounds share a step); a named `tool_choice` is honoured; the 45-question quiz gives 45 of 45; the guard's and the scheduler's unit tests pass.

### Known in this release

- **DeepSeek-V4.1 stalled once in a release check, cause not found.** Loaded after four other models, it reported serving and then answered no request while the host swapped (25 GB of swap in use, 43 GiB available). An earlier version of this note blamed the page cache (the pinned-RAM size is taken from the available memory, which counted 194 GB of cached files). That was a guess and it did not hold: with 220 GB of other models' files in the page cache the same build loaded in 63 s and answered at 14–18 tok/s, and loaded on its own it passed every check. If a load stalls, `IE_DS41_PIN_CAP_GIB` below the automatic 196.8 GiB leaves the host more room.

### Also new

- **Flash-Next:** `IE_Q4E_PREFILL_STATS=1` reports a prompt piece's resident experts, uploads and waves; two opt-in experiments for short continuations, `IE_Q4E_PF_RETAIN_FREQ=1` (keeps the most-routed experts: 5.9 % less upload traffic, no measurable time gain) and `IE_Q4E_PF_HITS_FIRST=1`. Both off by default.
- **DeepSeek-V4.1:** `IE_DS41_MISS_WAIT_PROFILE=1` prints, per layer, what a one-row decode step still waits for (uploads, the disk reader, the CPU experts).
- **`ie-q27-ppl`:** the output head on the serving card in both modes; a reference file names its token sequence and vocabulary, and a mismatched one is refused before the cards are touched.
- **`scripts/env.sh`** pins oneAPI to the compiler the build is configured with (`IE_ONEAPI_COMPILER`, default 2026.1).
- **Training tools:** `scripts/train/coding_dataset/export.py` exports graded coding sessions for the trainer, with a round-trip check.

---

<a id="new-in-v0251"></a>
## 🆕 New in v0.2.51

### Qwen3.8-27B with `--spec`: the K-quant files get their drafts' speed

A draft round checks the draft head's two guesses and the next token in one step of three rows. On a Q6_K, Q5_K or Q4_K file that step cost almost twice a plain step, so the drafts gained nothing. The layers were not the cost: the round's output-head product (three rows over the 248,320-token vocabulary) was taking the prompt-reading route, which expands a K-quant head to F16 every round. It now runs through the same few-row kernel as the rest of the round.

One request alone, 2 × Arc Pro B70, November 28, `IE_QWEN35_TP=1 --gpus 2 --ctx 222222 --parallel 8 --slot-ctx 60000`, greedy, the same prompt:

| File | Plain | `--spec`, v0.2.50 | `--spec`, v0.2.51 | A round |
|---|---|---|---|---|
| Q8_0 | 27.7 tok/s | 41.7 | 41.1 | 45.8 → 45.0 ms |
| Q6_K | 34.5 | 35.7 | **50.2** | 53.6 → 38.0 ms |
| Q5_K | 37.1 | 35.7 | **50.5** | 51.2 → 36.0 ms |
| Q4_K | 40.4 | 39.3 | **57.6** | 49.2 → 33.6 ms |

### Two requests share each draft round

On one stage (the both-cards mode, or one card) two lanes' draft rounds used to take turns, or fall back to a plain two-row step. Now the two rounds run as one step: every weight is read once for both lanes' rows, and each lane's own state (the recurrent layers' scan and checkpoints, its attention cache) is advanced on its own rows by the same kernel calls a round alone makes.

| Two requests at once, tok/s together | v0.2.50 | v0.2.51 |
|---|---|---|
| Q8_0, both cards | 51.6 | **63.0** |
| Q6_K, both cards | 60.3 | **72.7** |
| Q4_K, one card (`--gpus 1 --ctx 32768 --parallel 4`) | 49.8 | **57.8** |

- **Same replies:** with the shared rounds off (`IE_QWEN35_ROUND_GROUPS=0`) and on, the reply texts are identical at 1 to 5 requests at once on Q8_0 and Q6_K, and at 1 to 3 on one card. The 45-question quiz gives 45 of 45.
- **Two lanes, not more:** three, four and five lanes in shared rounds measured slower than the plain shared steps they use today (Q8_0: 68 / 69 / 69 against 72 / 89 / 104 tok/s together), so from three requests up nothing changes. `IE_QWEN35_ROUND_LANES` sets the limit.
- **The table now**, tok/s together at 1 / 2 / 3 / 4 / 5 requests: Q8_0 43.9 / 63.0 / 72.1 / 88.6 / 104.0; Q6_K 49.8 / 72.7 / 82.4 / 99.6 / 114.4.

---

<a id="new-in-v0250"></a>
## 🆕 New in v0.2.50

### Qwen3.8-27B: several requests at once

- **A fifth request lane.** With `--spec` the draft head kept its own copy of the whole embedding table (1.35 GiB). Its drafts only ever come from the draft vocabulary's prefix, so it now keeps those rows (0.36 GiB at 65,536) and one spare row; when a burst starts from a token past the prefix, that token's row is copied into the spare one. `IE_QWEN35_MTP_FULL_EMBD=1` keeps the whole table.
- **Two requests at once in the both-cards mode.** The lanes' draft rounds were allowed while two lanes decode, which pays in the layer split (each lane's round on its own card) and not in the both-cards mode, where the two rounds took turns. The limit is now the number of stages, and two lanes share each step.
- **Mixed files with IQ4 tensors.** Unsloth's UD-Q5_K_XL has ten IQ4_XS / IQ4_NL tensors (0.42 GiB). They were loaded as F16, and one F16 projection turned the lanes' shared steps off for the whole model. They are now re-rounded to Q8_0 at load (one scale per 32 weights), which keeps every fast path on and takes half the VRAM of the F16 copy. `IE_QWEN35_IQ_Q8=0` restores the F16 route.

Measured on 2 × Arc Pro B70, November 28, `IE_QWEN35_TP=1`, `--gpus 2 --ctx 222222 --parallel 8 --slot-ctx 60000 --spec`, greedy, tok/s of all requests together:

| Requests at once | Q8_0, v0.2.49 | Q8_0, v0.2.50 | UD-Q5_K_XL, v0.2.49 | UD-Q5_K_XL, v0.2.50 |
|---|---|---|---|---|
| 1 | 41.3 | 41.3 | 48.6 | 49.4 |
| 2 | 41.2 | **52.1** | 33.6 | **63.1** |
| 4 | 87.6 | 87.6 | 33.6 | **102.4** |
| 5 (Q8_0) / 8 (UD) | 88.6 <sub>(4 lanes, 8 at once)</sub> | **102.5** | 33.5 | **104.4** |

- **Checked:** the 45-question quiz, 45 of 45 on both files, the Q8_0 run with the same token count as before (the drafts are unchanged). For the IQ4 re-rounding: KL divergence from the F16 route 0.00057 nats (the same file's mode-to-mode difference is 0.0010), perplexity 6.3561 → 6.3518 on 2,047 tokens.
- **Measured and left alone:** with the card-to-card sums removed entirely (a timing test, the output is garbage), plain Q8_0 decode in the both-cards mode goes from 27.8 to 29.9 tok/s. The layout is within about 7 % of what the kernels allow; more speed for one request comes from fewer bytes a token.

---

<a id="new-in-v0249"></a>
## 🆕 New in v0.2.49

### Qwen3.8-27B: one more request lane on the same cards

- **The output head is on card 1 in the both-cards mode** (`IE_QWEN35_TP=1`). v0.2.48 kept the embedding table, the output head and the draft head all on card 0, which left 6.4 GiB free there against 12.1 GiB on card 1. The number of lanes is set by the fuller card.
- **The draft head (`--spec`) held VRAM it never read**, in both modes:
  - its private attention cache was sized to `--ctx` (0.85 GiB at 222,222), though every draft burst starts at position 0 and is a few tokens long. It now holds 256 positions.
  - its F16 copy of the output head (0.67 GB) stayed allocated beside the Q8_0 head it borrows from the model. It is freed.

Measured on 2 × Arc Pro B70, November 28, Q8_0, `--gpus 2 --ctx 222222 --parallel 8 --slot-ctx 60000 --spec`:

| | v0.2.48 | v0.2.49 |
|---|---|---|
| Free VRAM after the load, card 0 / card 1, both-cards mode | 6.42 / 12.09 GiB | 10.83 / 9.15 |
| Request lanes that fit | 3 | 4 |
| Eight requests at once, total | 60.0 tok/s | **88.6** |
| Four at once, layer split | 40.3 tok/s | **61.3** |

One request alone is as fast as before, and a 45-question quiz gives the same 45 answers with the same token count.

---

<a id="new-in-v0248"></a>
## 🆕 New in v0.2.48

### Qwen3.8-27B: both cards on every layer (`IE_QWEN35_TP=1`)

The 27B is a dense model: every token reads all of its weights. In the layer split, card 0 runs the first half of the layers while card 1 waits, then they swap, so the pair reads weights at one card's speed. With `IE_QWEN35_TP=1` each card holds half of every weight matrix and both read at once; the halves are summed card to card after each block.

This mode existed since August as an experiment and was written off after wrong results. The cause was a race, not the design: a kernel on one card does not wait for an event from the other card's queue (`depends_on` and a barrier are both ignored across devices), so a card sometimes summed a buffer the other card was still writing. Each card's thread now waits on the host for the other card's copy.

Measured on 2 × Arc Pro B70, November 28, Q8_0, `--gpus 2 --ctx 222222 --parallel 8 --slot-ctx 60000 --spec`:

| | layer split | `IE_QWEN35_TP=1` |
|---|---|---|
| Decode, greedy, short prompt | 30.8 tok/s | **46.2** |
| Decode, temperature 0.7 | 23.3 | **35–39** |
| Decode at 18K tokens of context | 19.9 | **29.5** |
| Reading a new prompt | **2,467 tok/s** | 1,504 |
| Eight requests at once, total | — | 60.1 tok/s |

- **It is opt-in** because a new prompt is read 39 % slower. With the prompt cache a conversation reads only what is new each turn, so an agent session is faster overall; a workload of long, never-repeated prompts is not.
- **Checked:** a 45-question quiz, 45 of 45 in both modes; the KL divergence between the two modes on the same Q8_0 file is 0.0010 (`ie-q27-ppl`), the size of an fp16 rounding difference.
- **Other quants in this mode** (temperature 0.7 with `--spec`; KL against Q8_0 on the serving path):

| File | Decode | KL from Q8_0 |
|---|---|---|
| Q6_K | 46.8 tok/s | 0.0031 |
| Unsloth UD-Q5_K_XL | 47.1 | 0.0038 |
| Q5_K | 48.8 | 0.0078 |
| Q4_K | 52.4 | 0.0194 |

A file with IQ3 tensors (Unsloth's UD-Q4_K_XL) is refused at load: the engine has no IQ3 kernel.

### A request lane that does not fit is not created

With `--spec --parallel N` the 27B creates a lane on its first request. At a long `--slot-ctx` the cards hold fewer lanes than `--parallel`, and the lane past the limit used to be created anyway: the driver then moved buffers in and out of VRAM and every lane slowed to a crawl. Now a lane is created only if its buffers fit in free VRAM with 1 GiB to spare (the prompt cache's entries count as free, since they are dropped first). Otherwise the request takes another idle lane or waits in the queue, and the log says so once. At the launch above three lanes run and eight requests at once finish at 60.1 tok/s together.

### Fixed: garbage from every lane after two requests overlapped (27B layer split, `--spec`)

- **Seen as:** a reply that starts or turns into one repeated fragment, and every later reply the same, until the model is reloaded. It needed two cards in the layer split, `--spec`, more than one lane, and a second request arriving while the first was still writing.
- **Cause:** the switch that lets the in-place Q8_0 product round its row count up to 64 was one flag for the whole model. Card 0 set it while reading a prompt piece; card 1, at that moment checking another lane's three draft tokens, ran its vocabulary product with the flag on and wrote 64 rows into a 3-row buffer, over the weights of the last layers stored behind it.
- **Fix:** the flag is per card. The 35B's split had the same single flag and gets the same change before it could happen there.
- **Checked:** the sequence that failed every time (six requests, then two started 1 to 3 s apart) and four requests at once, in the layer split; the staggered pair, the quiz and eight at once in tensor parallel; the 35B at `--ctx 262144 --parallel 6`.

### DeepSeek-V4.1: `--vram-reserve-gib 0` no longer over-fills the cards

The reserve is VRAM kept free of experts. At 0 the experts took everything, and the buffers allocated after them (the batch workspace, the elastic block, the serving buffers) pushed the cards past their memory: the driver evicted buffers on every page fault and decode fell under 1 tok/s. The reserve now has a floor of what those later buffers measure, so 0 means "the minimum that works" (5.97 GiB at `--ctx 265000` here).

### Variable-loop Inkling models: fewer passes when the model is already sure

For an Inkling model trained to run its middle block a variable number of times:

- **`IE_INKLING2_PASSES=N`** sets the pass count: 116 / 79 / 59 / 41 tok/s at 1 / 2 / 3 / 5 passes on one B70.
- **`IE_INKLING2_GATE=<0..1>`** in `ie serve` runs one pass, and the remaining passes only when the top token's probability is under the threshold. For a greedy request without penalties the reply is identical to the full-depth one (tokens are emitted after the full-depth check confirms them): 74.1 against 60.5 tok/s at 0.6 on a 90-question quiz, 81 of 81 comparable replies identical. With sampling it is not checked, and it is off by default.
- Inkling 2 Mini itself is trained for three passes; its one-pass token agrees only 77 % of the time, so the gate gains little there.

### Also new

- **`ie-q27-ppl`**: perplexity of a 27B GGUF on the serving path (two cards, either mode), and its KL divergence from a reference run's top-64 probabilities (`--ref-out`, `--ref-in`). The quant table above comes from it.
- **DeepSeek-V4.1 `IE_DS41_PREFETCH`** (off): the next layer's router, applied one layer early, names 67 % of that layer's experts, and a prefetch built on it doubles the hits on streamed experts. The step is not shorter (a layer still waits for its slowest expert), so it stays off; `IE_DS41_LOOKAHEAD_PROBE` prints the measurement.

---

<a id="new-in-v0242"></a>
## 🆕 New in v0.2.47

### Inkling 2 Mini: a full-context main lane beside the sub-agents

Before, `--gpus 2 --parallel N` gave every conversation slot 32,768 positions whatever `--ctx` said, the main conversation's too, and a harness then compacted it to 32K. Now, with `--parallel` above 1 on two cards and `--ctx` above the lanes' size:

- **Card 0 holds one lane at the full `--ctx`** for the main conversation. A request with `"ie_lane": "main"` goes there, and so does any prompt too long for the other lanes.
- **Card 1 holds the other lanes** at `--slot-ctx` when given, otherwise at the most positions that fit. A second `"main"` request takes a free lane there while the main lane is busy.
- **`/props` reports both sizes:** `n_ctx` is the main lane's, and `slot_ctx` is the other lanes'.
- **Images work on every lane.** The image tower on card 0 encodes them for whichever lane runs the request.
- **To turn it off,** set `IE_INKLING2_MAIN_LANE=0` for the old layout, with every lane the same size.

Measured on 2 × Arc Pro B70, November 26, `--gpus 2 --ctx 256000 --parallel 6`:

| | |
|---|---|
| Layout | card 0: 1 lane × 256,000; card 1: 5 lanes × 66,560 (was 6 × 32,768) |
| 1 main + 5 other requests at once | the main one on card 0, all five on card 1, all finished |
| 100,850-token prompt, needle in the middle | found, in the main lane; the same prompt without the mark was routed there too |
| An image on a sub-agent lane and on the main lane | described correctly on both |

### Also new

- **Training tools for a harness** (`scripts/train/`):
  - `dream_rl.py` trains on real Dream agent sessions graded by hidden tests (GRPO, or supervised on the model's own passing sessions).
  - `merge.py` averages several fine-tunes' weight changes onto one base.
  - `coding_dataset/` runs held-out tasks through Dream or straight through the engine, and adds a scorecard and a setup audit.

<a id="new-in-v0246"></a>
## 🆕 New in v0.2.46

### Inkling 2 Mini (`inkling2_loop`)

[Inkling 2 Mini](https://huggingface.co/thinkingmachines/Inkling-2-Mini) has 26.4B parameters, 128 experts a layer of which a token uses 8, and a loop: layers 6 to 17 run three passes, so a token is 48 layer calls. `ie serve <directory>` runs the publisher's 19 GB checkpoint as it is, with the experts kept in NVFP4 / MXFP8 on the card and decoded in the kernels. The forward pass was checked call by call against the publisher's reference code.

Measured on Arc Pro B70 cards, November 23, single runs:

| Launch | Decode at context 30 / 2K / 8K / 32K | Prompt reading at 2K / 8K / 25K |
|---|---|---|
| One card, one conversation (`--ctx 32768`) | 62.4 / 58.6 / 56.5 / 49.0 tok/s | 734 / 696 / 624 tok/s |
| Two cards, one conversation (`--gpus 2 --parallel 1`) | 82.4 / 78.1 / 75.8 / 64.4 tok/s | 868 / 843 / 789 tok/s |

Many conversations at temperature 1.0, through HTTP, `--gpus 2 --ctx 16384`, a copy of the model on each card:

| At once | Each | Total |
|---|---|---|
| 6 | 38.6 tok/s | |
| 12 | 27.3 tok/s | 302 tok/s |
| 24 (`--parallel 24`) | 18.6 tok/s | 380 tok/s |

- **Two cards on one token.** Each card holds a full copy; attention heads, four of the eight experts and the output rows are split, and the cards exchange results on the device. The output matches one card bit for bit in the checks we ran. On this driver a queue barrier does not order a read of the other card's memory, so the cards synchronise on a flag word.
- **Prompt reading.** Attention shares key tiles across query rows, and the experts run on the matrix engines with the activations fed as fp16 plus their fp16 remainder, which lands within 2e-7 of the fp32 path.
- **A long prompt no longer starves the others.** While other conversations decode, prompt reading gets 45 % of the card's time (`IE_INKLING2_PREFILL_SHARE`). A 25K prompt arriving beside five decoding conversations starts in 98 s and the five keep 49 % of their speed.
- **Images.** Single images, several in one request, images in tool results, and video sent as ordered frames. Images above 4096 image tokens (about 2560 × 2560) are scaled down, which the publisher's code does not do.
- **Sampling on the card.** Temperature, top-k, top-p, min-p and the repetition penalties are drawn on the card for multi-conversation serving.
- **Run-time ablation sets.** A set file beside the model (`ie_ablation.json`) edits the stream as the engine runs. It works only in Mach X; `scripts/inkling2_ablit/bake.py` writes a refusal set into the weights for other runtimes.

Known limits:

- **The draft head is built but not served.** It drafts correctly, but verifying a draft reads every expert its tokens picked, and decoding with it was slower than without it (56 against 60 tok/s on code).
- With several conversations, asking the same prompt twice can differ at a near-tie, because a cached re-ask recomputes the last row with a different attention kernel.
- Contexts above 131K have not been measured on this model.

### Also new

- **Tool-call ids are unique for the life of the server** (`call_<salt>_<n>`). They used to be `call_0`, `call_1`, ... in every response, so a multi-turn client could send back an id that matched several earlier calls. A client that treats ids as opaque strings is unaffected.
- **Xing4.0-29B-A4B** in `ie serve`: Q8_0 and K-quants on two cards, with request lanes.
- **A tool-call guard** keeps the calls a model writes valid for the request's tools (Xing4, DeepSeek-V4.1, the Qwen XML form, MiMo-V2.6). `"ie_tool_guard": false` turns it off for a request.
- **`machx-train` (`scripts/train`)**: LoRA fine-tuning of Inkling 2 Mini on one or two B70 cards, about 370 tok/s on two. It has only had short test runs so far, and no run has yet been shown to improve the model.

## 🆕 New in v0.2.45

### Hy4-flash: the VRAM a short conversation does not need holds experts

Two allocations sat on the cards from the load on, whether a request used them or not: the indexed layers' context cache for the whole `--ctx` (2.4 GiB a card at 262,144) and the image tower (1.2 GiB on the first card). Both are now taken when needed.

- **Elastic context.** An indexed layer's cache is a reserved address range backed for 32,768 tokens. When a conversation grows past a tier (64K, 128K, the full context) the expert slots give up a piece of their VRAM in every layer and the cache maps it; when a conversation at most half the lower tier follows, the piece goes back and its slots are refilled with the best-scoring experts. A page remap, not a copy. A 50,654-token prompt grows the cache in the middle of the read (461–469 tok/s) and, with every expert on the cards' arithmetic (`IE_HY4F_Q8_CPU=0`), produces the same reply token for token as the whole-cache allocation. `IE_HY4F_ELASTIC_CTX=0` allocates the whole cache at load, as before.
- **The image tower loads at the first image.** It is still built at load (so a load that cannot see fails or warns there), measured and freed; the first image of a load takes about 3 s longer, once, and the tower stays resident after it. `IE_HY4F_VISION_LAZY=0` keeps it resident from the load.
- **What it gives.** At `--ctx 262144` on 2 × Arc Pro B70: 160 / 156 → 176 / 164 expert slots a layer. On one reply replayed token for token, 5–8 % fewer experts miss the cards per token and a token takes 2–4 % less time; `ie serve` replies measured 22–28 tok/s that evening on a desktop with other work going on, so the gain is inside the run-to-run spread there. A conversation past 32K tokens gives part of it back, one past 128K all of it.
- **Also in the source:** `ie-hy4flash-run` prints the decode alone by 50 tokens (experts computed on the CPU, their time, the token's time) and can replay a reply from a file for like-for-like timing.

Not kept: the slot count rounded to a multiple of 2 instead of 4 (one card came up with 164 slots on one load and 166 on the next, which changes which experts run where and with it the exact tokens); a smaller prompt workspace (no slots gained).

## 🆕 New in v0.2.44

### Tencent Hy4-flash

Hy4-flash (released November 18: 220B parameters, about 12B active a token) is a 42-layer model with 512 small routed experts a layer of which a token uses 16, four n-gram memories, sliding-window and indexed attention, a SigLIP2 image tower and a draft head. `ie serve <directory>` now runs it: text and images, reasoning split from the reply, tool calls in the OpenAI shape, a prompt cache. One request at a time, two cards.

Measured in `ie serve` on 2 × Arc Pro B70 + 256 GB RAM, `--ctx 262144`, thinking on, November 19. Single runs on a desktop with other work going on; decode moves by about ±2 tok/s between runs.

| | |
|---|---|
| Prompt read, 4,882 tokens | **487 tok/s** |
| Prompt read, 25,332 tokens | **462–470 tok/s** (54 s) |
| Decode, short prompt, greedy | 23.8–25.8 tok/s |
| Decode, short prompt, temperature 0.9 | 22.6–23.0 tok/s |
| Decode after the 25,332-token prompt | 22.4–24.2 tok/s |
| Decode after the 4,882-token prompt | 18.2–21.6 tok/s |
| Load | 73–79 s |
| An image (336 prompt rows) | read correctly; the tower matches the reference within 1.0e-3 to 2.2e-3 |

**The format, and why 8 bits.** The release is bfloat16 and was not trained for a low-bit format, and the model is touchy: on most tokens the 16th and 17th expert candidates are nearly tied, so a small change in the weights changes which experts run. Measured against Tencent's reference code in exact arithmetic on a 554-token chat sample (KL divergence of the next-token distribution, lower is better):

| Experts | KL, the reference's expert picks forced | KL, free-running | Same top token |
|---|---|---|---|
| The reference itself in bfloat16 | | 0.0195 | 525 of 554 |
| 8-bit integers, one scale per 32 weights (what is served) | 0.0002 | 0.0124 | 529 of 554 |
| 5-bit, error-fed rounding plus code flips, all three matrices | 0.0104 | 0.0379 | 512 of 554 |
| 5-bit gate / up, 8-bit down | 0.0057 | 0.0336 | 521 of 554 |
| MXFP4 (the format DeepSeek-V4.1 and MiMo ship in) | | 0.125 | 476 of 554 |

So the experts are served at 8 bits, where the engine sits closer to exact arithmetic than the reference does in bfloat16. The large matrices outside the experts are 8-bit too (KL 0.0007 with the picks forced). The n-gram tables are stored as the exact FP8 values the reference rounds them to (61.5 GB instead of 127 GB, every row compared). 5 bits would put about 60 % more experts on the cards; it was measured and not adopted. `ie-hy4flash-quant` (experts at 4 / 5 / 8 bits on the card, the whole model in under five minutes on two cards) stays in the tree for anyone who wants to try another format against the same yardstick.

**Where the time goes.** At 8 bits an expert is 7.5 MB and a layer's 512 are 3.6 GiB, so two 32 GB cards hold about 160 of each layer's 512. The engine keeps the ones the conversation is using on the cards and computes the rest on the CPU from RAM:

- *Decode:* 130–200 of a token's 656 expert picks miss the cards. Reading them from RAM is 17–25 ms of a 40–47 ms token, at 58–65 GB/s on a machine whose plain read test tops out at 81. The cards' own work is about 30 ms of kernels a token, shared between two cards that take turns. With the CPU work skipped (a timing test with wrong output) decode is 34–35 tok/s: that is the bound for a machine with enough VRAM for every expert.
- *Prompt reading:* a chunk of prompt rows touches nearly every expert, so the missed ones are streamed to the cards over PCIe (from a pinned copy of the pack, about 21 GB/s a card) while the CPU takes the least-used ones. Each expert on a card is read once per 32 of its picks, on the XMX units. For a long prompt the expert slots lend part of their VRAM to an 8,192-row workspace (a page remap, under a millisecond) and get it back, refilled, before the reply starts: 154–163 → 474–487 tok/s on the 4,882-token prompt. Decode right after is about 4 % slower than after the old path.
- *Attention* runs on the XMX units in both phases (decode: 74 → 15 µs a layer-half); the sliding layers' attention runs on both cards at once; the indexed layers pick their keys on the card.

**What did not pay, for the record.** The draft head is ported and matches a PyTorch forward, but it keeps about 1.4 of 5 drafts a round and a multi-token check touches more experts than the cards hold: 8–16 % slower in the server with thinking on, +36–48 % on plain code in the test tool. It is off by default (`IE_HY4F_DRAFT=1`). Merging the small kernels of a layer (2,349 → 2,026 launches a token) gave identical tokens and no speed. Moving experts onto the cards faster during a reply: +1–2 %.

**Making the directory.** The engine reads its own directory, built once from `tencent/Hy4-flash` (the 440 GB bfloat16 release), with the reference environment the model card describes (PyTorch and the transformers build with Hy4-flash):

```bash
python scripts/hy4flash_oracle/pack.py     <download> <dir> --no-experts   # sidecar, config, tokenizer, template
python scripts/hy4flash_oracle/pack_q8.py  <download> <dir>                # the 8-bit expert pack, 147 GiB
python scripts/hy4flash_oracle/make_selfcontained.py <download> <dir> --link-tables
ie-hy4flash-run <dir> --pack-tables                                        # the n-gram tables as exact FP8, 61.5 GB
python scripts/hy4flash_oracle/make_selfcontained.py <download> <dir>      # drops the links to the download
cp scripts/hy4flash_oracle/expert_ranking.u32 <dir>/                       # which experts start on the cards
ie serve <dir> --ctx 262144
```

The directory is 225 GB and no longer needs the download. These are the steps the measured directory was built with over two days; the sequence as a whole has not been re-run from a fresh download.

**Requirements and limits.**

- The 8-bit pack is pinned in RAM (about 158 GB) so the cards can pull experts from it directly: this is a 256 GB machine's configuration. `IE_HY4F_PIN_PACK=0` maps the file instead (prompt reading is then slower).
- One request at a time; no request lanes yet.
- Two cards were measured. One card and three or more were not.
- The Tencent Hy licence applies to the weights and to anything made from them.

### Sampling without a top-p cut

The host sampler shared by DeepSeek-V4.1, MiMo-V2.6 and Hy4-flash sorts only as far as the top-p nucleus reaches. With `top_p` 1 there is no nucleus to reach, and it grew its sorted prefix to the whole vocabulary: a full sort a token. It now stops as soon as the draw (or the `min_p` floor) is settled inside the prefix: 9.3 → 1.3 ms a row in its test, the same pick for the same seed in 720 of 720 cases, and Hy4-flash at temperature 0.9 goes 20.0 → 22.7 tok/s. Requests that set `top_p` below 1 were already fast.

### DeepSeek-V4.1: a parked conversation stays in RAM

The prompt cache keeps other conversations' state in host RAM only while a floor of memory stays available. The floor was 24 GiB, and the expert tier leaves 20–24 GiB on a 256 GB machine, so nearly every slot was refused: a 145K-token conversation was re-read in full twelve times in one day whenever another conversation had used the lane. The default is 12 GiB (`IE_DS41_CACHE_KEEP_FREE_GIB`); with it the same switch back takes a quarter of a second.

## 🆕 New in v0.2.42

### DeepSeek-V4.1: the fixed VRAM expert set follows the conversation

v0.2.41 let the RAM set follow the traffic (an expert read from NVMe takes the coldest RAM expert's place). The VRAM set was still fixed by the ranking file: its experts have no copy in RAM, and RAM is full, so they cannot simply be made replaceable. Now, at the end of a decode step, the hottest RAM expert the step found in a replaceable slot trades places with the coldest fixed-set expert the step did not use: the old one is read back into the newcomer's place in RAM, the newcomer is copied into the fixed slot. A step's uploads also go to the experts used most lately. No extra RAM or VRAM. Default on; `IE_DS41_EXCHANGE=0` turns it off.

Measured on 2 × Arc Pro B70 + 256 GB RAM, `--gpus 2 --ctx 265000 --parallel 4 --slot-ctx 75000 --prefill-chunk 2048 --thinking on --reasoning-effort high`, temperature 1.0, the v0.2.41 conversation (a 7.7K-token document, then prose / code / prose turns of 450 tokens). Single runs; both columns were measured the same day (the v0.2.41 section's 13.9 tok/s was a slower day for the whole machine).

| | v0.2.41 | v0.2.42 |
|---|---|---|
| Decode, all three turns | 16.4 tok/s | **17.7 tok/s** |
| Experts computed on the CPU per token | 58 | 45 |
| Three requests at once (different tasks, two turns each), together | 13.8 tok/s | **17.2 tok/s** |

With the CPU leg off (`IE_DS41_CPU_MISS=0`, the bit-exact mode) and greedy sampling, the replies are identical with the exchange on and off (2,458 exchanges in that run).

What did not work, for the record: the first version exchanged whenever a candidate had twice the recent use, about six times a token. Each exchange costs about 0.8 ms of the card, so it took back five of the six milliseconds the better set saved (16.4 → 16.6 tok/s). The replay of the recorded trace found the settings that keep the set nearly as good with a fifth of the exchanges (four times the recent use, a longer memory, eight steps of rest for a layer after one) and predicted the 0.9 exchanges a token that the real run then showed.

MiMo-V2.6 can use the same exchange (`IE_DS41_EXCHANGE=1`) when the RAM for `IE_MIMO26_ADAPTIVE=1` is not there: 19.5 → 21.0 tok/s, against 25.7 for adaptive residency.

### Flash-Next: two flags that were dropped without a word

Both were found by a user on a four-card box ([issue #3](https://github.com/Red-Weasel/machx-inference-engine/issues/3#issuecomment-6805091553)).

- `--no-prompt-cache` at one request lane now reads every prompt from its first token. It was ignored: a prompt that continued the previous one still reused it. With `--parallel` above 1 a lane still continues its own conversation, and the load says so; the per-request log line states the cached tokens either way.
- `--prefill-chunk N` is not used by Flash-Next, which reads in chunks of 4096 (the fastest measured). The load now says so and names `IE_Q4E_PREFILL_CHUNK=N`, the switch that does change it.

### A container build, and the first four-card numbers

`Containerfile.b70` at the top of the tree is a contributed, pinned container build (oneAPI 2026.0.0, compute-runtime 26.35.39758.10, IGC 2.41.5) with a slim runtime image: `podman build -f Containerfile.b70 -t machx-b70 .`. It is shipped as its author built and ran it on four Arc Pro B70 cards with v0.2.39; we have not built it in our own CI yet.

The same user measured v0.2.39 on four physical B70 cards (Flash-Next Q8_0, one stage a card, one request lane, no draft head, ctx 262144), from the server's own log lines with 0 cached tokens. Their caveats apply: single observations per arm, warm caches, not a general speedup estimate.

| Prompt | Deep pipeline (default) | `IE_Q4E_NO_DEEP_PIPE=1` |
|---|---|---|
| Prose, 33,804 tokens | 564 / 549 tok/s | 414 / 432 tok/s |
| Code, 8,768 tokens | 599 / 564 tok/s | 416 / 427 tok/s |
| Code, 34,370 tokens | 836 / 824 tok/s | 494 / 503 tok/s |
| Filler with a hidden code, 195,432 tokens | 1,171 tok/s | 499 tok/s |

Replies were byte-identical across the arms, decode ran at about 31 tok/s, and the hidden code was returned at every length up to 195K tokens. The device loss they reported on v0.2.38 happened with `IE_Q4E_NO_PIN_BANKS=1`, the case v0.2.39 moved onto pinned staging by itself; their v0.2.39 runs showed no fault.

---

<a id="new-in-v0241"></a>
## 🆕 New in v0.2.41

### DeepSeek-V4.1 and MiMo-V2.6: the expert sets follow the conversation

Both models are larger than the two cards, so each layer's experts live in three places: VRAM, pinned system RAM (computed on the CPU or uploaded when needed) and, for DeepSeek-V4.1, the NVMe drive. Until now a ranking file fixed which expert lives where, on the reasoning that training equalises expert use and no replacement policy can beat a fixed set. A recorded trace of real decode traffic says otherwise: expert use is strongly recent, and a change of subject (prose to code) moves it.

`IE_DS41_PICK_TRACE=<prefix>` records every expert a decode step uses and where it lived; `scripts/ds41_cache_sim.py` replays the record through other policies without a GPU. The replay predicted the MiMo result below within 1.5 points before any engine code was written.

**DeepSeek-V4.1, default on** (`IE_DS41_PROMOTE=0` turns it off). A decode step that reads an expert from the NVMe tier already holds its bytes; when that expert has been used more lately than the layer's coldest RAM expert, the bytes are copied into that expert's place in RAM and the two trade tiers. No extra RAM, no extra read.

Measured on 2 × Arc Pro B70 + 256 GB RAM, `--gpus 2 --ctx 265000 --parallel 4 --slot-ctx 75000 --prefill-chunk 2048 --thinking on --reasoning-effort high`, temperature 1.0, one conversation: a 7.7K-token document, then three turns of 450 tokens (prose, C++ code, prose). Single runs.

| | v0.2.40 | v0.2.41 |
|---|---|---|
| Decode, prose / code / prose turn | 12.4 / 6.9 / 10.6 tok/s | **14.1 / 13.1 / 14.6 tok/s** |
| Decode, all three turns | 9.4 tok/s | **13.9 tok/s** |
| Expert uses served from NVMe, card 0 / card 1 | 7.2 / 5.6 % | 1.3 / 0.6 % |
| Prompt reading (7.7K tokens) | 238 tok/s | 244 tok/s |

The code turn's first 100 tokens ran at 8.6 tok/s and the rest at 15.5: the set adapts within about a hundred tokens of a change of subject. With the CPU leg off (`IE_DS41_CPU_MISS=0`, the bit-exact mode) and greedy sampling, the three replies are identical with promotion on and off (3,581 promotions in that run).

**MiMo-V2.6, opt-in** (`IE_MIMO26_ADAPTIVE=1`). No fixed VRAM set: every slot starts from the ranking file and is then replaced by recency; the uploads a decode step already made go to the experts used most lately; a prompt read may only replace the 8 coldest slots of a layer, so reading does not flush the set. The cost is system RAM: every expert keeps a pinned copy (149.8 GiB, about 34 GiB more than before), which is why it is not the default. When RAM is short at load the engine says so and serves on the fixed set.

| `--gpus 2 --parallel 1`, same conversation | fixed set | `IE_MIMO26_ADAPTIVE=1` |
|---|---|---|
| Experts not in VRAM when a step needs them, card 0 / card 1 | 52.0 / 42.6 % | 36.4 / 24.9 % |
| Decode, greedy, ctx 200000 | 21.0 tok/s | **27.6 tok/s** |
| Decode, temperature 1.0, thinking on, ctx 250000 | 19.0 tok/s | **23.9 tok/s** |
| Prompt reading (8.2K tokens) | 646 tok/s | 653 tok/s |

Single runs on one conversation; MiMo's output is not deterministic run to run (its CPU expert leg), so the texts of the two arms differ. Raising the share of misses that is uploaded did not help with it on (0.4: 24.4 tok/s, 0.6: 18.9).

Not built yet: the same exchange between VRAM and RAM for DeepSeek-V4.1, where RAM is too full for MiMo's "every expert has a RAM copy" (the replay: experts not in VRAM 44 → 33 % and 34 → 26 %).

### A Flash-Next load without its image encoder file is text-only again

v0.2.40 refused to load Flash-Next when no mmproj file was beside the model. The encoder is still loaded at the start whenever the file is there; without it the model loads text-only with a warning that says what to add, and image requests are refused by name. `IE_VISION_REQUIRED=1` keeps v0.2.40's behaviour, and a file `ie.env` beside the `ie` binary can hold `IE_NAME=value` defaults for one machine (the environment wins).

---

<a id="new-in-v0240"></a>
## 🆕 New in v0.2.40

### Flash-Next decodes 24 % faster, with identical output

Measured on 2 × Arc Pro B70, UD-Q4_K_XL, `--gpus 2 --ctx 262000 --parallel 4 --slot-ctx 75000 --spec --spec-k 3`, one conversation at 33–39K tokens (6 turns of 300 tokens, each after a ~1K-token tool result). Greedy replies are byte-identical to v0.2.39 in every comparison below.

| | v0.2.39 | v0.2.40 |
|---|---|---|
| decode, greedy | 37.3 tok/s | **46.2 tok/s** |
| decode, temperature 1.0 | 36.6 tok/s | **44.9 tok/s** |
| a plain step | 29.1 ms | 26.9 ms |
| a 4-row speculative round | 73.2 ms | 59.6 ms |
| the 33.4K-token prompt, read cold | 37.0 s | 33.1 s |
| ~1K new tokens a turn | 333 tok/s | 396 tok/s |
| expert slots a layer at the load (card 0 / card 1) | 221 / 185 | 304 / 280 |
| free memory on the cards while serving | ~2.2 GiB (of a nominal 4) | ~1.0–1.6 GiB |
| one lane (`--parallel 1`), decode | 38.2 tok/s | 45.9 tok/s |

A profile came first. Flash-Next has 512 experts a layer and two 32 GB cards hold about 40 % of them, so a decode step missed ~36 experts and a 4-row speculative round ~141, each a 3 MiB upload at the PCIe rate; a quarter of a round was the card waiting for those uploads. Attention does not matter here: its cost is the same at 3K and at 39K tokens.

- **Cached experts compute while missed ones upload.** The kernels of the experts already in the cache are launched first; the uploads stream beside them and only the missed experts' jobs wait. A first version that merely reordered the launches gained nothing — the small job table's upload sat behind the expert uploads on the copy engine and held everything back. `IE_Q4E_HITS_FIRST=0` = the old order. **+8 %.**
- **The speculation guard re-tries after 6 plain steps, not 48** (`IE_Q4E_MTP_OFF_STEPS=N`). With rounds cheaper, the text passes the break-even again long before 48 steps are over. **+6 %**, on the request lanes and on one lane.
- **The token embedding lives in system RAM.** The 1.2 GiB table sat on both cards (the second only embeds the draft head's 1–3 tokens a round). Rows are now gathered on the host and uploaded, 5 KiB each: 17 more expert slots a layer on each card. Costs 1.2 GiB of RAM for each stage that embeds. `IE_Q4E_HOST_EMBED=0` keeps it on the cards. **+2.7 %.**
- **Lane 0's context grows with its conversation.** The lane that holds the whole `--ctx` (lane 0 with `--parallel N`, the only lane at `--parallel 1`) took 4.3 GiB on card 0 and 4.8 GiB on card 1 from the first token. They now start at 16,384 tokens and grow in 32,768-token steps before a longer prompt is read (rows saved to RAM, slots taken from the expert cache, buffers remade, rows restored: about a second a step at 100K tokens). The cache keeps what the conversation does not use yet. Gated on a conversation from 83K to 123K tokens with a history edit and a second conversation beside it, and the same on one lane: identical replies. `IE_Q4E_ELASTIC_CTX=0` = allocated whole. **+3.8 %** at 33–39K, less as a conversation nears the full context.

- **The cards are filled to a real margin.** The expert cache used to be sized before several workspaces existed, against an estimate plus a 4 GiB reserve; in practice ~2.2 GiB stayed free, and with the elastic context ~3.8 GiB. The cache is now sized last, against the memory really left, with a 1 GiB reserve (`IE_Q4E_RESERVE_GIB=N.N`) plus the image encoder's scratch on its card. Probed through a load, a 33K read, a 1024 × 1024 image, a second lane's wake and a context growth: nothing after the load took more than 0.25 GiB. **A guard** checks free memory at every request's start and has the cache give slots back below 384 MiB (another process, the driver's own growth), so an over-committed card — where the driver starts moving device memory and decode falls to a fraction of a token a second — is not reached silently. `IE_Q4E_VRAM_GUARD=0` = off.

### Several agents at once

The same launch with C conversations decoding at once (short 4K-token conversations, 300 tokens each, greedy; `--parallel 4` for up to 4, `--parallel 8 --slot-ctx 32768` for 8, `--parallel 16 --slot-ctx 16384` for 16). Tokens a second of all conversations together:

| conversations at once | v0.2.39 | v0.2.40 | each, v0.2.40 |
|---|---|---|---|
| 1 | 35.3 | 44.8 | 44.8 tok/s |
| 2 | 55.7 | 66.7 | 33.3 |
| 4 | 59.8 | **90.0** | 22.5 |
| 8 | 65.0 | **110.8** | 13.8 |
| 16 | 47.6 | **109.2** | 6.8 |

v0.2.39 lost ground past 8 conversations (every awake lane took expert slots from a cache that was already short); v0.2.40 holds its ceiling of about 110 tok/s from 8 on.

### Flash-Next always reads images

The image encoder is part of the load at every lane count: its weights go up before the expert cache of its card is sized and its scratch is reserved, so the first picture allocates nothing. Without an mmproj file beside the model (or `--mmproj`) the model loads text-only and says so; `IE_VISION_REQUIRED=1` makes that load fail instead, naming the files to add (v0.2.40 failed it always; v0.2.41 made that a choice).

### Measuring it

- `ie-qwen4exp-profile <gguf> [gpu] [ctx] [depth]`: a plain step against 2- and 4-row verify forwards, kernel by kernel, at any depth, with miss counts; with `IE_QUEUE_PROFILING=1` or without (true wall time).
- Counters, all off by default: `IE_Q4E_FWD_STATS=1` (forwards by kind: wall, expert accesses, misses, evictions), `IE_LANES_ROUND_STATS=1` (plain steps and rounds: tokens, pipe / draft / sampling ms), `IE_Q4E_MTP_STATS=1` (the draft head's step), `IE_ALLOC_LOG_MIB=N` (every device allocation of N MiB or more).
- `tests/unit/fill_overlap_bench`: does a cache fill run beside a compute kernel on this card, alone and in a 24-layer stage in miniature.

### Tried and left off

- The per-layer router copy and job table as compute-queue kernels (`IE_Q4E_KCOPY`): 3.7 % slower / no change.
- The existing segmented-LRU eviction (`IE_Q4E_ECACHE_SLRU=1`): more misses than the default on real traffic.

### What is still slow, and not checked

- The draft head costs 9 ms of a 60 ms round, and its expert bank holds 2.4 GiB of card 1.
- A ~1K-token tool result still reads at ~370 tok/s: each chunk streams most of the expert bank across PCIe.

---

<a id="new-in-v0239"></a>
## 🆕 New in v0.2.39

### Long conversations stop re-reading themselves (Flash-Next, request lanes)

With `--parallel N` a lane's prompt cache was all or nothing: one changed token anywhere in the history re-read the whole prompt. In one 37-hour session at `--parallel 4 --spec`, ctx 262000, that happened 53 times and cost 7,711 seconds — the worst single read took 332 s for 215,566 tokens.

- **Restart points on every lane.** While a prompt is read, every stage k