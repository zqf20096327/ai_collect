# Vade

<picture>
  <source media="(prefers-reduced-motion: reduce)" srcset="docs/assets/vade-banner-static.png">
  <img src="docs/assets/vade-banner.webp" width="100%" alt="VADE drawn in lit monospace characters over a slow field of dots and dashes, as on vade.lol, above one line of text: Pure-Rust inference engine for the DGX Spark.">
</picture>

Vade is a pure-Rust inference engine for the **NVIDIA DGX Spark**, built from the GPU kernels up with zero third-party crates.

- **1 to 8 Sparks, no switch:** Plug 2, 4, or 8 Sparks together with direct 200G copper cables.
- **Exact answers every time:** Identical token IDs on every run at each supported Spark count (and across Spark counts on Qwen3.8 FP4-Local and Inkling 2 Mini; [Inkling 2 Small 4S == 8S](#not-covered-yet) is still open and tracked for a future release).
- **Untouched official weights:** No requantizing, no `sudo`, CUDA 13.0+ driver only, and sharp **BF16 global KV** by default (`--kv-dtype fp8` is strictly opt-in).

---

<a id="pick-your-path"></a>
<a id="install"></a>
<a id="no-model-yet"></a>

## Quick start

Go from a fresh DGX Spark to chatting in **3 steps**.

Need cabling diagrams or full cluster steps? See [Quickstart (1 to 8 Sparks)](docs/quickstart.md).

### 1. Install Vade

Run this one line on each DGX Spark (no `sudo`, no shell profile edits):

```sh
curl -fsSL https://vade.lol/install.sh | sh
```

- **Verify first (optional):** SHA-256 is at https://dl.vade.lol/install.sh.sha256.
- **Finish PATH setup:** If the installer prints `Open a new terminal, then run: vade up`, open a new terminal. Otherwise run `export PATH="$HOME/.vade/bin:$PATH"`.

### 2. Check your cables (multi-Spark only)

**Only have 1 Spark?** Skip to [Step 3](#3-pick-your-model-and-launch).

**Have 2, 4, or 8 Sparks?** Connect them directly with 200G QSFP copper cables (**no network switch**):

- **2 Sparks:** 1 cable (`spark-1` ↔ `spark-2`).
- **4 Sparks:** 3 cables in a row (`spark-1 ── spark-2 ── spark-3 ── spark-4`), or 4 to close a ring.
- **8 Sparks:** 8 cables in a closed ring (two rows of four, side by side).

After one-time port addressing ([network setup](docs/network-setup.md)), check every cable from your controller (your Mac, Linux box, or `spark-1`):

```sh
vade cable --hosts spark-1,spark-2                                    # 2 Sparks
vade cable --hosts spark-1,spark-2,spark-3,spark-4                    # 4 Sparks
vade cable --sparks 8 && vade doctor --fabric --ring                  # 8-Spark closed ring
```

### 3. Pick your model and launch

Find how many Sparks you own, pull the model, and run `vade up`:

<div align="center">

| How many Sparks? | Recommended model | Size & type | Pull command | Start command |
| :---: | :--- | :--- | :--- | :--- |
| **1 Spark** | **Inkling 2 Mini** | 20 GB · text + images | `vade pull inkling` | `vade up inkling` |
| **1 Spark** | **Qwen3.8 Flash-Next FP4-Local** | 102 GB · text | `vade pull qwen` | `vade up` |
| **2 Sparks** | **Inkling 2 Mini** | 20 GB · text + images | `vade pull inkling` | `vade up inkling --sparks spark-1,spark-2` |
| **2 Sparks** | **Qwen3.8 FP4-Local** / **FP8** / **GLM 5.3 Flash** | 102–186 GB · text | See [Official weights](#official-weights) | `vade up --sparks spark-1,spark-2` (add `--fp8` for FP8) |
| **4 Sparks** | **Inkling 2 Small (594B)** | 394 GB · text + images | `vade pull inkling-2-small` | `vade up inkling-2-small --sparks spark-1,spark-2,spark-3,spark-4` |
| **8 Sparks** | **Inkling 2 Small (594B)** | 394 GB · 1M ctx · 8-way split | `vade pull inkling-2-small` | `vade up inkling-2-small --sparks spark-1,spark-2,spark-3,spark-4,spark-5,spark-6,spark-7,spark-8` |
| **8 Sparks** | **Amazon-FMR/Ergo (1.1T)** | ~626 GB MXFP4 + ~6.5 GB draft · 131K qualified ctx | Local checkpoint (`vade stage`) | `flash-serve` over closed 8-Spark ring ([numbers](#amazon-fmrergo-11t--8-sparks-v024)) |

</div>

**Copy-paste 1-Spark default (Qwen3.8 Flash-Next FP4-Local, 102 GB):**

```sh
curl -fsSL https://vade.lol/install.sh | sh
vade pull nvidia/Qwen3.8-Flash-Next-FP4-Local@b9ce18a6887e18c089fdea8509a33e63429a3300
vade up
```

1. **Install:** Checks your GB10 GPU and installs prebuilt binaries into `~/.vade` (no Rust or C compiler needed).
2. **Pull:** Downloads the pinned model and SHA-256 checks every file. Interrupted? Re-run to resume.
3. **Up:** Starts the API at `http://127.0.0.1:18080/v1`. Want terminal chat right away? Run `vade launch` (or `vade launch inkling`). Stop anytime with `vade down`.

**Multi-Spark tips:**
- **First run saves your cable order:** Pass `--sparks spark-1,spark-2,...` in any order once. Next time, just pass the count (`vade up inkling-2-small --sparks 4` or `--sparks 8`).
- **Fast cluster weight copy:** Copy local weights over the 200G cables with `vade stage <DIR> --sparks N`, or download in a ring with `vade pull --fanout`.

**Check that it works:**

```sh
vade doctor                                # one line per check, then PASS or FAIL
vade verify                                # proves 0-diff bit-exact token IDs, drafting OFF vs ON
vade status --watch                        # live tok/s, requests, KV & prefix cache (Ctrl-C to exit)
curl -s http://127.0.0.1:18080/metrics     # Prometheus metrics
```

A passing `vade verify` prints `IDENTICAL` ([what it checks](docs/INSTALL.md#what-vade-verify-checks) · [first-run times](docs/INSTALL.md#first-run-time-and-records)).

**More guides:** [1-to-8 Spark Quickstart](docs/quickstart.md) · [Client Setup Cards](docs/clients.md) · [Full INSTALL.md](docs/INSTALL.md) · [FP8 Install](docs/install-fp8.md) · [Agent Install](docs/agents/install.md) · [Sampling Presets](docs/sampling-presets.md)

---

## Connect your client

Your running engine speaks **OpenAI Chat** (`/v1/chat/completions`), **OpenAI Responses** (`/v1/responses`), and **Anthropic Messages** (`/v1/messages`) at `http://127.0.0.1:18080` — no API key needed on localhost.

```sh
vade chat                         # built-in terminal coding agent (/exit keeps engine running)
vade connect codex                # auto-configures Codex CLI from live /v1/capabilities
vade connect claude               # auto-configures Claude Code (also: opencode, hermes, pi)
```

Using **Cursor**, **T3 Code**, **Open WebUI**, or **MCP servers** (`.vade/mcp.json`)? Grab the 5-line copy-paste configs in **[Client Setup Cards](docs/clients.md)**.

**Python OpenAI SDK:**

```python
from openai import OpenAI

client = OpenAI(base_url="http://127.0.0.1:18080/v1", api_key="unused")
reply = client.chat.completions.create(
    model="qwen3.8-flash-next-fp4-local",
    messages=[{"role": "user", "content": "Name the capital of France in one word."}],
    extra_body={"enable_thinking": False},
)
print(reply.choices[0].message.content)
```

Models think before answering unless you pass `enable_thinking: False`. See [OpenAI API](docs/openai-api.md) for vision, JSON Schema, and tool calling, or [Windows SSH tunneling](docs/INSTALL.md#from-a-windows-computer).

---

<a id="models"></a>
<a id="other-models"></a>

## Models

<div align="center">

| Model | Sparks | Status | Start it with |
| :--- | :---: | :--- | :--- |
| **Inkling 2 Mini** | 1, 2 or 4 | Qualified text + vision, exact | `vade up inkling` / `--sparks 2` / `--sparks 4` |
| **Inkling 2 Small (594B)** | 4 or 8 | Qualified text + vision, TP4/TP8, up to 1M ctx, exact per Spark count | `vade up inkling-2-small --sparks 4` / `--sparks 8` |
| **Qwen3.8 Flash-Next FP4-Local** | 1, 2 or 4 | Supported text, exact | `vade up` / `--sparks 2` / `--sparks 4` |
| **Qwen3.8 Flash-Next FP8** | 2 or 4 | Supported text, exact | `vade up --fp8` (controller) |
| **GLM 5.3 Flash FP4-Local** | 2+ | Qualified text service, exact | `vade up --sparks 2` (controller) |
| **Amazon-FMR/Ergo (1.1T)** | 8 | Qualified text (`flash-serve`, closed 8-Spark ring, 131,072-token qualified ctx, exact) | `flash-serve` (`--draft-dir` for `Ergo-dspark`) |

</div>

**Smart defaults out of the box:**
- **Auto-sized context:** 128K tokens per Spark (`128K` on 1, `256K` on 2, `512K` on 4, `1M` on 8, capped by the checkpoint), with automatic retry on memory refusal. Override anytime with `--context N` and `--output N`.
- **Sharp BF16 KV default:** Global KV stays in checkpoint-declared BF16 at every context (`--kv-dtype bf16`). Pass `--kv-dtype fp8` only if you explicitly want to halve global KV memory.
- **Bit-exact drafting & prefix caching on by default:** `--mtp 0` disables drafting; `--cache-bytes 0` disables RAM prefix caching; `--no-disk-cache` disables Inkling's persistent NVMe prefix cache (`~/.vade/cache/prefix`).
- **LAN & multi-replica serving:** Pass `--bind 0.0.0.0:18080` to listen beyond loopback, or `--replicas N` (and `--pairs`) to run independent copies behind `vade-gateway`.
- **Existing weights or HF cache:** `vade up inkling` auto-detects Hugging Face snapshots (`$HF_HOME/hub` or `~/.cache/huggingface/hub`). Keep `mtp.safetensors` for drafting; for NAS weights see [Use weights you already have](docs/pull-models.md#use-weights-you-already-have).

<a id="official-weights"></a>

### Official, untouched weights

Vade serves each checkpoint exactly as its publisher released it—no requantizing, pruning, or weight edits. `vade pull` pins one publisher commit and verifies every file's size and hash against Hugging Face.

| Model | Pinned checkpoint |
| :--- | :--- |
| Inkling 2 Mini | `thinkingmachines/Inkling-2-Mini@b85c3cfa615fc413cc9af3379f491b963f3b586a` (20.19 GB · alias `inkling`) |
| Inkling 2 Small (594B) | `thinkingmachines/Inkling-2-Small@885d78bfca61a7e9a498e33cfa7ad35850533b8c` (393.5 GB · alias `inkling-2-small`) |
| Qwen3.8 Flash-Next FP4-Local | `nvidia/Qwen3.8-Flash-Next-FP4-Local@b9ce18a6887e18c089fdea8509a33e63429a3300` (102.26 GB · alias `qwen`) |
| Qwen3.8 Flash-Next FP8 | `Qwen/Qwen3.8-Flash-Next-FP8@236dfdf285828023ca3bcd3f37366c58a3469b13` (185.56 GB) |
| GLM 5.3 Flash FP4-Local | `nvidia/GLM-5.3-Flash-FP4-Local@76348ddb2be2e35e39ecfc00e75dc07703f4f3d5` |
| Amazon-FMR/Ergo (1.1T) | Untouched official `Amazon-FMR/Ergo` MXFP4 (~626 GB) + `Ergo-dspark` (~6.5 GB) |

---

<a id="whats-new"></a>

## New in v0.2.5

- **`Amazon-FMR/Ergo` (1.1T MXFP4) 8-Spark RigMark cards & exactness:** Passed **15/15** RigMark basic output gates on both `draft:on` (**28.7 tok/s** prose, **54.8 tok/s** code, **63.9 tok/s** JSON, **347 tok/s** 8K read / **0.05 s** replay, **C1 41.0 / C8 61.9 tok/s**) and `draft:off` (**23.8 / 23.5 / 23.8 tok/s**, **354 tok/s** 8K read), with **15/15 identical** `output_sha256` & token counts between drafted and plain runs, PDL coherent mutable-scratch loads, scalar attention exact defaults, and `VADEKVS2` CRC-32 disk prefix caching.
- **API key protection & `--allow-plain-http`:** Blocks sending bearer keys over plain `http://` to remote hosts unless explicitly opted in with `--allow-plain-http` across `connect`, `swap`, `switch`, `status --watch`, `bench`, and `bench --card`.
- **Dynamic memory, server & kernel safety hardening:** Caps unauthenticated preflight/header intake, reserves control bandwidth so `/health` and `/v1/cancel` stay responsive under streaming load, hardens CUDA/RDMA memory ordering and parsers, and enforces `// SAFETY:` coverage across all `unsafe` GPU/FFI/POSIX boundaries.

Full list: [CHANGELOG.md](CHANGELOG.md#v025---2026-12-02) (and [v0.2.4](CHANGELOG.md#v024---2026-12-02) / [v0.2.3](CHANGELOG.md#v023---2026-12-01)).

---

<a id="what-it-is"></a>

## What you get

- **Exact answers:** Same prompt and settings = identical token IDs every time. Check your own Sparks with `vade verify`.
- **Switchless multi-Spark speed:** Link 2, 4, or 8 Sparks with direct 200G copper cables — no switch needed.
- **Text, images & documents:** Inkling 2 Mini and Small read PNG/JPEG/WebP/GIF/BMP images directly. In `vade chat`, drag or `@file` images and PDF/Office/EPUB docs ([Image input](docs/openai-api.md#image-input) · [Reading files](docs/reading-files.md)).
- **Strict JSON Schema & forced tools:** `response_format` and forced `tool_choice` hold Inkling replies strictly to your schema (50/50 passed A+ on the [quality card](docs/results.md#inkling-rc31-quality-card)).
- **High concurrency & live swaps:** Up to 64 batched chats with drafting on (720–725 tok/s on Inkling 2 Mini). Scale with `vade up --replicas N` ([gateway routing](harness/docs/gateway-routing.md)) and swap models live with `vade switch`.
- **No artificial caps:** Limits follow your hardware and memory — no fake ceilings on request size, context, or files ([v0.2.0](CHANGELOG.md#v020---2026-11-29)).
- **Verified receipts:** [Results](docs/results.md) lists the build, settings, and raw receipt behind every number.

---

<a id="benchmark-results"></a>

## Benchmarks

All speeds below are completion tokens per second (`tok/s`) from live `main` or release builds.

Unmerged development runs live separately in [Results](docs/results.md#unmerged-private-branch-receipts-not-on-main).

### Qwen3.8 Flash-Next

**Drafting** guesses a few tokens ahead and checks them with the full model (on by default, zero output change). Column 1 is the default; column 2 has drafting off.

<!-- bench-docs:start -->

<div align="center">

| Setup | One chat (tok/s) | One chat, drafting off (tok/s) | Eight chats at once, total (tok/s) |
| :---: | :---: | :---: | :---: |
| FP4-Local · 1 Spark | 42.1 | 27.9 | 179.8 |
| FP4-Local · 2 Sparks | 54.5 | 36.1 | 230.9 |
| FP4-Local · 4 Sparks | 61.9 | 41.8 | 243.5 |
| FP8 · 2 Sparks | 39.5 | 28.4 | 106.4 |
| FP8 · 4 Sparks | 52.6 | 36.9 | 136.2 |

</div>

These rows come from two main revisions:

- **FP4-Local.** Main `8976c4f`, measured on the morning of 2026-11-02 ([receipts](bench/receipts/2026-11-02/README.md)).
- **FP8.** Main `acb49bc`, measured on the afternoon of 2026-11-01 ([receipts](bench/receipts/2026-11-01/README.md)).

One chat writes prose of up to 8,192 tokens. Every row is one server start.

Drafting on uses a fixed depth: 3 for FP4-Local and 2 for FP8. A default FP8 server chooses the depth itself ([FP8 chooser speeds](docs/results.md#current-fp8-main-1a07e3a-2026-11-01-morning)).

<!-- bench-docs:end -->

In the [32K-token chat](docs/results.md#fp4-local-32k-token-chat) on those FP4-Local starts, the cached second question returned its first token in 0.366 s on one Spark, 0.767 s on two and 1.058 s on four.

[Results](docs/results.md) lists every cell, build, start command and setting. [Benchmark history](docs/benchmarks.md) keeps all earlier runs.

### GLM 5.3 Flash · 2 Sparks

Measured for rc.24 on one pair of Sparks (mean of two starts against rc.23 on the same pair).

<div align="center">

| Load | rc.23 (tok/s) | rc.24 (tok/s) |
| :--- | :---: | :---: |
| One chat, drafting on, prose | 27.15 | 29.22 |
| One chat, drafting on, code | 33.12 | 35.82 |
| One chat, drafting on, structured | 43.59 | 46.23 |
| One chat, drafting off | 24.2 | 24.2 |
| Two chats at once (total) | 33.81 | 34.88 |
| Four chats at once (total) | 49.94 | 51.50 |
| Eight chats at once (total) | 64.34 | 65.55 |

</div>

All 16,800 compared token IDs matched, and every compared drafted answer matched plain decoding token for token. Source: [rc.24 release](https://github.com/wappy-x/Vade/releases/tag/v0.2.0-rc.24) and [changelog](CHANGELOG.md#v020-rc24---2026-11-21).

### Inkling 2 Mini · 1, 2 and 4 Sparks (v0.2.0-rc.31)

Median tok/s from RigMark cards of the rc.31 candidate (32,768-token context, greedy). Drafted cards ran with `--mtp 7` and plain cards with `--mtp 0`. Prose, code and structured are one chat. `C8` to `C64` are totals for 8 to 64 chats at once.

<div align="center">

| Setup | Prose | Code | Structured | C8 | C16 | C32 | C64 |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 1 Spark · drafted | 51.987 | 91.231 | 142.249 | 223.279 | 370.959 | 525.404 | 720.010 |
| 1 Spark · plain | 43.972 | 43.151 | 44.218 | 177.270 | 287.388 | 375.590 | 561.412 |
| 2 Sparks · drafted | 66.005 | 112.817 | 164.349 | 272.848 | 420.125 | 578.966 | 725.455 |
| 2 Sparks · plain | 64.155 | 62.477 | 64.650 | 205.304 | 306.040 | 440.760 | 608.665 |
| 4 Sparks · drafted | 68.782 | 119.235 | 177.582 | 256.563 | 382.907 | 530.406 | 667.673 |
| 4 Sparks · plain | 71.691 | 69.430 | 72.304 | 212.261 | 291.231 | 413.631 | 570.039 |

</div>

- **Token IDs.** Each card holds 402 streams and 134,172 token IDs. Every compared pair of cards had 0 differences: plain against drafted, and 1 Spark against 2 and 4 Sparks.
- **Images.** Live image requests returned the same token IDs on 1, 2 and 4 Sparks, plain and drafted.
- **Quality card.** The engine quality card graded A+ (5 of 5 checks) with 50 of 50 strict `json_schema` requests.
- **Source.** Private lab cards (not committed under `bench/receipts/`). [Results](docs/results.md#inkling-2-mini-rc31) gives every cell (`C1` to `C64`), the measured builds and the limits.

### Inkling 2 Small (594B) · 4 and 8 Sparks (v0.2.2)

Median `tok/s` from verified RigMark cards (256K context, greedy, `--mtp 7`, thinking off). `C8`–`C32` are total speeds across 8–32 chats; Cold 8K is first-token time on an uncached 8K prompt.

<div align="center">

| Metric | 4 Sparks (engine `6412a4e`) | 8 Sparks (engine `ee136a9`) |
| :--- | ---: | ---: |
| One chat · prose | **50.6** | **72.3** |
| One chat · code | **88.6** | **125.6** |
| One chat · structured JSON | **132.2** | **185.3** |
| Eight chats at once (`C8`) | **173.3** | **240.9** |
| 16 chats at once (`C16`, mixed code and prose) | 357.5 (v0.2.1) | **374.3** |
| 32 chats at once (`C32`, mixed code and prose) | 494.0 (v0.2.1) | **511.9** |
| Cold 8K TTFT | **3.03 s** | **3.39 s** |
| Output checks | 15/15 PASS | 15/15 PASS |
| Drafting on vs off | 66/66 identical | 66/66 identical |
| Batched vs alone | 48/48 C16, 96/96 C32 identical (v0.2.1) | 24/24 C8, 48/48 C16, 96/96 C32 identical |

</div>

- **Hardware.** Four Sparks cabled in a row, or eight Sparks in one closed ring, each link two 200G rails. No network switch.
- **1M admission:** With opt-in `--kv-dtype fp8` (default BF16 holds fewer 1M seats), 8 Sparks admitted **24 simultaneous 1M-token requests** (1,048,575 input tokens each). Measures admission, not decode speed.
- **Startup.** With weights on each Spark's local NVMe, eight Sparks reached ready in 52.7 s (drafting off) and 70.3 s (drafting on) at engine `ee136a9`; four Sparks reached ready in 88.3 s at `6412a4e`.
- **Vision & kernels.** Image requests passed on all three APIs (drafting on and off matched per Spark count); 0 register spills across Core, TC, and Inkling kernels; Compute Sanitizer `memcheck`/`synccheck` clean on all ranks.
- **Source.** Published at https://vade.lol/results/ as runs `20261130-0840-1` (4 Sparks) and `20261130-1458-1` / `20261130-1507-1` (8 Sparks). 4-Spark C16/C32 come from [v0.2.1 changelog](CHANGELOG.md#v021---2026-11-30).

<a id="amazon-fmrergo-11t--8-sparks-v024"></a>

### Amazon-FMR/Ergo (1.1T) · 8 Sparks (`v0.2.5` RigMark & `v0.2.4` bring-up)

Untouched official MXFP4 weights (~626 GB) + `Ergo-dspark` (~6.5 GB) over a closed 8-Spark dual-rail 200G ring with sharp BF16 KV and greedy sampling. In `v0.2.5` (engine `1d455b4718`, zero env flags, `32,768` ctx / `8,192` output), standalone RigMark (`draft:on` and `draft:off`) passed **15/15** output checks with **15/15 identical** `output_sha256` and token counts across all prose, code, and structured JSON runs (**28.7 / 54.8 / 63.9 tok/s** drafted prose / code / JSON; **23.8 / 23.5 / 23.8 tok/s** plain; **347–354 tok/s** cold 8K prefill / **0.05 s** replay; **C1 41.0 / C2 32.5 / C4 46.5 / C8 61.9** drafted and **22.3 / 32.8 / 47.0 / 62.8** plain). Below are the Phase 2D preview (`aa53d560bd`) and zero-env-flag `v0.2.4` RC (`70d6a1da38`, `131,072` ctx) bring-up comparisons:

<div align="center">

| Metric | 8 Sparks · Phase 2D preview | 8 Sparks · v0.2.4 RC (zero-flag defaults) |
| :--- | :---: | :---: |
| One chat · plain decode (512-token prose) | **18.93** tok/s (52.8 ms/token) | **23.54** tok/s (42.5 ms/token) |
| One chat with `Ergo-dspark` · prose / Rust / structured JSON | **15.53 / 36.84 / 39.87** tok/s | **30.30 / 51.25 / 48.69** tok/s |
| Multi-chat (`C8` / `C16` / `C32`, total decode tok/s) | **42.60 / 49.58 / 53.08** | **57.28 / 72.74 / 77.62** |
| Short prompt (74 tokens) prefill | — | **531–536 ms** (Paris TTFT **451 ms** drafted / **474 ms** plain) |
| Cold 8K TTFT (8,944 tokens) | **137.3 s** · disk restore after restart **0.127 s** | **35.0 s** (255.8 tok/s) · RAM hit **49.1 ms** (restore 1.3 ms) · disk restore after restart **0.133 s** (262.9× faster) |
| Cold 32K TTFT | not run | not run |
| Exactness (drafting on vs off, batched vs alone, cache restore) | **27/27** completed checks identical | repeat exact (text), drafting on == off (same-boot token IDs for Paris/trains, text for essay; Rust token IDs vs. Phase 3I plain / Phase 3J drafted), `C=2` drafted solo == batch (token IDs), Paris inside `C=8` (token IDs), `C16` batched == alone **16/16** (2 token IDs + 14 text hashes), 8K cold == RAM == post-restart disk restore (token IDs) (`C32` speed without a 32-chat solo comparison) |

</div>

- **Drafting:** prose with `Ergo-dspark` beats plain decode out of the box (30.30 against 23.51 tok/s on the same boot). The Rust answer (2,104 tokens) compiles and passes 3/3 tests under `rustc --test -O`.
- **Exactness:** within the zero-env-flag `v0.2.4-rc` run, repeat prose runs (output text), same-boot plain vs. drafted probes (token IDs for Paris and both trains prompts; output text for the 512-token essay), `C=2` drafted solo vs. batch (token IDs), the `C=8` Paris probe (token IDs), **16/16** `C=16` batched vs. solo chats (2 probes by token IDs, 14 article chats by output text hash), and 8K cold vs. RAM hit vs. post-restart disk restore (token IDs) all matched identically; `C=32` reports throughput on the exact decode path without a full 32-chat solo comparison. Across phases, drafted Rust SHA-256 (`2,104` token IDs) matched Phase 3J (`69b707c0fe`) drafted and Phase 3I (`53b25124b1`) plain drafting-off (no plain Rust run on the RC boot), and verified probes matched Phase 3J (all 16 `C=16` outputs — 2 by token IDs, 14 by output text hash — 8K token IDs, and prose/JSON text hashes) and Phase 3I (where 256-row and 64-row steps matched on every probe). Opt-in `VADE_OMX_MMA_DECODE=1` is faster at `C16`/`C32` (80.3 / 85.0 tok/s) but gave batched == alone on only 3 of 16 chats, so `v0.2.4` defaults to exact decode (`VADE_OMX_MMA_DECODE=0`).
- **Source.** Private lab bring-up receipts `RESULTS_8S_PHASE2D_LIVE.md`, `RESULTS_8S_PHASE3I_LIVE.md`, `RESULTS_8S_PHASE3J_LIVE.md`, and `RESULTS_8S_V024_RC_FINAL_QUAL.md` (not committed in this public repository; Ergo milestone rows are published at https://vade.lol/results/). The Phase 3I and 3J `C16` / `C32` totals (78.4 / 90.1 and 80.3 / 85.0 tok/s) ran batched decode on the Tensor Core MMA path that is now opt-in (`VADE_OMX_MMA_DECODE=1`) and is not batched == alone exact, so they were withdrawn for `v0.2.4`; the table above carries exact-decode numbers only. These are private lab development receipts, not published RigMark cards.

---

## Exactness

**Same request + same settings = identical token IDs, every time.**

- Holds across repeats, alone or batched, cached or cold, and with drafting on or off.
- Holds across Spark counts on Qwen3.8 FP4-Local, Qwen3.8 FP8 (2S/4S), and Inkling 2 Mini (1S/2S/4S).
- Inkling 2 Small is exact on 4 Sparks and on 8 Sparks separately; cross-count parity (`4S == 8S`) is still open and tracked for a future release ([details](#not-covered-yet)).
- Every math, cache, scheduler, or transport change must pass real-Spark checks before merging.

### Covered today

- **FP4-Local:** 1, 2, and 4 Sparks (plus fixed-`seed` sampling on 1 and 2 Sparks with drafting off).
- **FP8:** 2 and 4 Sparks with default drafting (66/66 match across 2S and 4S; [FP8 token IDs](docs/results.md#fp8-token-ids)).
- **Inkling 2 Mini:** 1, 2, and 4 Sparks, plain and drafted, text and images (0 diffs in 134,172 token IDs / 402 streams; [rc.31](docs/results.md#inkling-rc31-token-ids)).
- **GLM 5.3 Flash:** Linked Sparks ([rc.30 changelog](CHANGELOG.md#v020-rc30---2026-11-27)).
- **Inkling 2 Small (594B):** 4 Sparks (66/66 drafted vs plain) and 8 Sparks (66/66 drafted vs plain; 24/24 C8, 48/48 C16, 96/96 C32 solo vs batch; [v0.2.2](CHANGELOG.md#v022---2026-11-30)).
- **Amazon-FMR/Ergo (1.1T):** 8 Sparks, plain and drafted with `Ergo-dspark` (`v0.2.5` RigMark **15/15** `draft:on == draft:off` exact match; `v0.2.4` bring-up token IDs for Paris, trains, Rust vs. Phase 3I plain/Phase 3J drafted, and 8K cache; output text for essay repeats and 14 of 16 `C16` article chats; [v0.2.5 / v0.2.4 receipts](#amazon-fmrergo-11t--8-sparks-v025-rigmark--v024-bring-up)).

### Not covered yet

- **Inkling 2 Small across Spark counts:** 4 Sparks and 8 Sparks are each exact on their own, but don't yet match each other (9/66 responses matched); still open after `v0.2.4` and tracked for a future release.
- **8 Sparks on other models:** Qwen3.8 Flash-Next, GLM 5.3 Flash, and Inkling 2 Mini.
- **Ergo opt-in MMA decode:** `VADE_OMX_MMA_DECODE=1` is faster at `C16` and `C32` but is not batched == alone exact (3 of 16 chats matched), so it stays off by default.
- **FP8 opt-in modes:** `fast` / `sampled` draft modes, and fixed seeds with drafting on or on 4 Sparks.
- **Other NVIDIA drivers:** Tested on driver `580.178.04` ([receipts](bench/receipts/2026-10-31/README.md#what-was-run)).
- **Vision on Qwen3.8 & GLM:** Text only.

<a id="defaults-by-route"></a>

### Sampling defaults

- **FP4-Local & Inkling:** Greedy by default when you send no sampling fields — exact out of the box.
- **FP8:** Sampled by default (fresh seed each request). Send `temperature: 0` with neutral penalties (`repetition_penalty: 1`, `presence_penalty: 0`, `frequency_penalty: 0`) for exact replies ([FP8 defaults](docs/install-fp8.md#defaults-and-drafting)).
- **Verify anytime:** Run `vade verify` on your Sparks ([Token IDs](docs/results.md#token-ids) · [Architecture](docs/architecture.md#exactness-and-model-quality)).

---

<a id="supported-systems"></a>
<a id="what-works-today-and-what-doesnt-yet"></a>

## What runs where

- **Hardware:** NVIDIA DGX Spark (GB10) on Linux `aarch64`.
- **Spark counts by model:**
  - **Inkling 2 Mini:** 1, 2, or 4 Sparks (direct 200G cables).
  - **Inkling 2 Small (594B):** 4 Sparks in a row or 8 Sparks in a closed ring (no switch).
  - **Qwen3.8 FP4-Local:** 1, 2, or 4 Sparks over RDMA (or a 3+ Spark layer chain over TCP).
  - **Qwen3.8 FP8:** 2 or 4 Sparks (6 start, unmeasured, different IDs; does not fit 1 Spark).
  - **Amazon-FMR/Ergo (1.1T):** 8 Sparks in a closed dual-rail 200G ring (no switch), served by `flash-serve`.
- **Controller:** Drives linked Sparks over SSH from macOS, Linux, or one of the Sparks. Windows connects over SSH ([how](docs/INSTALL.md#from-a-windows-computer)).
- **Built-in agent (`vade chat`):** Reads, searches, and edits files on Linux and macOS. Shell execution requires the macOS sandbox, so on Spark/Linux it edits files without running shell commands.
- **Prefix cache:** On by default for 1 Spark, 2/4-Spark FP4-Local RDMA, FP8, GLM 5.3 Flash, Inkling (RAM + NVMe disk cache), and Amazon-FMR/Ergo on 8 Sparks (RAM, plus an `O_DIRECT` disk prefix cache when `flash-serve` gets `--prefix-cache-dir`); off on the TCP layer chain ([settings](docs/INSTALL.md#the-prefix-cache)).

## Where things are

<div align="center">

| Page | What it is for |
| :---: | :---: |
| [Quickstart (1 to 8 Sparks)](docs/quickstart.md) | Zero to chatting in 3 steps for 1, 2, 4, or 8 Sparks |
| [Client setup cards](docs/clients.md) | 5-line copy-paste configs for Claude Code, Codex, Cursor, T3 Code, Open WebUI & MCP |
| [Verify cables (`vade cable`)](docs/cable.md) | Check switchless 200G QSFP links on 2, 4, or 8 Sparks |
| [INSTALL.md](docs/INSTALL.md) | Full install reference, source builds, settings, and recovery |
| [Download models](docs/pull-models.md) | `vade pull`, `vade models`, fan-out, and NAS weights |
| [Four Sparks](docs/four-sparks.md) / [Eight Sparks](docs/eight-sparks.md) | Multi-Spark cabling, closed ring, groups, and replicas |
| [Install for agents](docs/agents/install.md) / [Agent quickstart](docs/agents/quickstart.md) | Machine JSON install, exit codes, and automated setup |
| [CLI reference](cli/README.md) | Every `vade` command |
| [OpenAI API](docs/openai-api.md) | Endpoints, fields, vision, JSON Schema, and errors |
| [Results](docs/results.md) / [Benchmarks](docs/benchmarks.md) | Every benchmark cell, receipts, and how to repeat them |
| [Architecture](docs/architecture.md) / [Why Vade](docs/why-vade.md) | Request flow, kernels, and the exactness rule |
| [Changelog](CHANGELOG.md) | Every change since v0.1.0 |
| [Contributing](CONTRIBUTING.md) / [Security](.github/SECURITY.md) | Rules, validation, and vulnerability reporting |

</div>

Everything else is indexed in [docs](docs/README.md). Coding agents that modify Vade read [AGENTS.md](AGENTS.md) first.

Built by **wappy-x** ([GitHub](https://github.com/wappy-x) · [X](https://x.com/Wappy_x)) and licensed under [Apache-2.0](LICENSE) (Copyright 2026 wappy-x). Bundled tokenizer fixtures, templates, and models keep their own licenses; see [NOTICE](NOTICE) and [Credits](docs/CREDITS.md).
