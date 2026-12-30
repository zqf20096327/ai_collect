<div align="center">
<a href="https://github.com/VideoBeeYT/BeeFast/releases/tag/v0.3.2"><img src="assets/beefast-banner.svg" alt="BeeFast - Qwen4-35B-A3B inference for Tesla V100 / V100S (sm_70)" width="100%"></a>
<br><br>
<a href="https://github.com/VideoBeeYT/BeeFast/releases/tag/v0.3.2"><img src="assets/badges/version.svg" alt="Version v0.3.2"></a>
<a href="#supported-gpus-and-safety"><img src="assets/badges/arch.svg" alt="Arch: V100 / V100S sm_70"></a>
<a href="#-current-headline-results"><img src="assets/badges/scope.svg" alt="Scope: Qwen4-35B-A3B"></a>
<a href="#license-and-credits"><img src="assets/badges/upstream.svg" alt="Upstream: VoltaXceed v1.1.0"></a>
<a href="LICENSE"><img src="assets/badges/license.svg" alt="License: MIT"></a>
<a href="https://github.com/VideoBeeYT/BeeFast/stargazers"><img src="https://img.shields.io/github/stars/VideoBeeYT/BeeFast?style=for-the-badge&logo=github&color=FFC83D&labelColor=121A23" alt="GitHub stars"></a>
</div>

> ⭐ **Support this project:** click **Star** and **Watch** on [VideoBeeYT/BeeFast](https://github.com/VideoBeeYT/BeeFast) so it ranks higher on GitHub and gets recommended to more people. That's the least you can do to support my work!

> 💡 **Easiest way to install: let an AI agent do it.** Hand [AGENTS.md](AGENTS.md) to **Codex**, **Claude Code**, or **OpenCode (DeepSeek)** and tell it to follow the playbook to install, verify and benchmark BeeFast. It handles the host/GPU/CUDA checks, build, model fetch, PLE keeper, serve smoke test and troubleshooting — much easier and less error-prone than doing every step manually. The manual 3-command path is below if you prefer.

<div align="center">
<img src="assets/beefast-results.png" alt="BeeFast results on 2x Tesla V100-16GB" width="92%">
</div>

**Current version: [v0.3.2](https://github.com/VideoBeeYT/BeeFast/releases/tag/v0.3.2)** · [version history and progress](docs/VERSIONS.md) · [Releases](https://github.com/VideoBeeYT/BeeFast/releases)

**Status: under active development.** These are current numbers from one
2x V100-PCIE-16GB test rig, not guarantees. The **6,000 tok/s prefill milestone
is reached**; the next stretch targets (6,500 tok/s prefill, 500 tok/s decode,
1M context) are **not yet reached**.

**Model support:** currently built specifically for **Qwen4-35B-A3B**. **Support for more models is coming soon.**

## 📊 Current headline results

| Workload | BeeFast result | Target | Status |
| --- | ---: | ---: | --- |
| Prefill, 4,096-token prompt (warm steady) | **6,055 tok/s** (0.676 s) | 6,500 tok/s | **6,000 milestone reached**; 93% of next stretch target |
| Context | **256K tokens** (`--ctx 262144`) | 1M model max | F16 KV (~4.4 GB budget) fits on 2x V100-16GB; verified `max_context=262144` serving |
| Decode, code prompt, 256 tokens, greedy T=0 | **403.8 tok/s median / 422.1 tok/s peak** | 500 tok/s | ~81% / 84% of target, not reached |
| Decode speculation | **E[tau] 9.68** (765 tokens / 79 windows) | - | mean accepted window length |
| Decode TTFT | **121 ms** | - | first token after prompt prefill |

One rig, one card pair, limited repetitions; results vary with cards, host,
driver, cooling, ambient and model revisions. Full methodology, flags,
command lines and earlier baseline history: [docs/RESULTS.md](docs/RESULTS.md).
Engine overview diagram: [assets/architecture.png](assets/architecture.png).

## 🚀 Concurrent agents (4 slots, 2x V100-16GB)

`vx serve` batches multiple requests with `--slots 4 --max-active 4 --rows 64`.
These results use the **4-slot server config**: f16 KV, 4x64K ctx,
`VX_KV_POOL_PAGES=4096`, stock KO DFlash2-B16, greedy T=0, thinking off, cold
`--no-reuse`, HTTP streaming `/v1/chat/completions`, **128 output tokens**.
Peak VRAM ~12.6 GiB GPU0 / ~14.0 GiB GPU1.

> **Why is 1 agent here ~228 tok/s instead of 403.8?** The 403.8 tok/s headline
> is `beefast bench decode` (1 slot, 4K ctx, rows 16, 256 tokens, in-process).
> The table below is the heavier 4-slot HTTP server config (4x64K KV pool,
> rows 64, 128 tokens, no reuse), so don't compare a lone stream 1:1 with the
> single-slot bench headline.

**How to read:** *combined decode* = total output tokens of all agents divided by
their overlapping decode window (excludes prefill); *combined E2E* includes
prefill/TTFT; *per-agent* = average speed of each stream.

### Best case: code prompt (78 input tokens)

| Agents | Combined decode | Per-agent decode | Combined E2E | Mean TTFT |
|---:|---:|---:|---:|---:|
| 1 | 228.1 tok/s | 228.1 tok/s | 171.1 tok/s | 277 ms |
| 2 | 415.4 tok/s | 194.4 tok/s | 303.0 tok/s | 175 ms |
| 3 | 412.4 tok/s | 124.7 tok/s | 300.0 tok/s | 237 ms |
| 4 | **487.3 tok/s** | 105.4 tok/s | **333.5 tok/s** | 307 ms |

### Worst case: agent/prose prompt (91 input tokens)

| Agents | Combined decode | Per-agent decode | Combined E2E | Mean TTFT |
|---:|---:|---:|---:|---:|
| 1 | 120.8 tok/s | 120.8 tok/s | 99.5 tok/s | 322 ms |
| 2 | 209.4 tok/s | 99.5 tok/s | 169.8 tok/s | 216 ms |
| 3 | 257.5 tok/s | 82.0 tok/s | 200.3 tok/s | 288 ms |
| 4 | **292.1 tok/s** | 67.4 tok/s | **221.4 tok/s** | 359 ms |

Agent/prose draft acceptance is the main limiter (~2.6-3 tokens/window vs ~8-10
on code). q4 KV is experimental-only and was not tested.

### Prefill / context sweep (f16, partial)

Long synthetic prompts (best = code source, worst = docs prose), 4 agents max,
128 output tokens. `vx serve` prefill is measured with the same HTTP config;
the 6,055 tok/s headline comes from the dedicated `vx-prefill` benchmark, not
normal `vx serve`.

| Filler / prompt tokens | 1-agent prefill | 4-agent combined prefill | 4-agent combined decode | 4-agent TTFT (mean / max) |
|---|---:|---:|---:|---:|
| Best code / 4,192 | 727.5 tok/s | 577.6 tok/s | 389.4 tok/s | 16.4 s / 29.0 s |
| Best code / 17,276 | 764.0 tok/s | 976.9 tok/s | 360.0 tok/s | 42.4 s / 70.7 s |
| Best code / 35,821 | 1,042.6 tok/s | 1,058.4 tok/s | 368.3 tok/s | 82.9 s / 135.4 s |
| Worst prose / 3,951 | 1,057.9 tok/s | 681.5 tok/s | 486.9 tok/s | 13.4 s / 23.2 s |
| Worst prose / 17,901 | 1,020.7 tok/s | 994.8 tok/s | 394.9 tok/s | 43.3 s / 72.0 s |

This sweep was interrupted before the 64K points and the i8 4x128K mode
finished. Commands, exact flags, max context per agent (4 agents: **64K f16**,
**128K i8**, q4 experimental only), and 1CatRT-derived next steps (shared KV
pool/max-concurrency, prefill lane, prefix reuse) are in
[docs/CONCURRENCY.md](docs/CONCURRENCY.md).

## ⚡ Quick start (3 commands)

**Recommended:** skip manual setup and give this repo + [AGENTS.md](AGENTS.md) to **Codex**, **Claude Code**, or **OpenCode DeepSeek** - ask it to install and verify BeeFast step by step. The manual path is below.

Requirements: Linux x86_64, NVIDIA driver + CUDA 12.9, CMake 3.25+, Ninja,
GCC/G++ 13 + gold linker, Python 3, **2x Tesla V100-16GB** (V100S 32GB expected
to work via `sm_70` but **untested**), ~28 GB free disk for the model, and
ideally 16 GB+ host RAM (16 GB is tight; PLE keeper locks ~11.5 GB).

```bash
git clone https://github.com/VideoBeeYT/BeeFast.git && cd BeeFast && ./install.sh
beefast fetch && beefast doctor
beefast serve                  # or: beefast bench all
```

1. Clone, build the Qwen4-only V100 binary, and install the `beefast` CLI.
2. Download the model shards + DFlash2-B16 drafter and verify the host.
3. Serve the local OpenAI-compatible API (default `http://127.0.0.1:8094/v1`)
   or run the benchmark suite (`beefast bench all`).

If `beefast` is not found after install, put `~/.local/bin` on your `PATH`:
`export PATH="$HOME/.local/bin:$PATH"` (the installer prints this hint too).

`beefast fetch` downloads the model and drafter into `~/models/beefast` and
records paths in `~/.config/beefast/config` (sources: Hugging Face
`Lithreal/Qwen4-35B-A3B-SWFT-VTQ`, subfolder
`Swift-Qwen4-35B-A3B-VTQ-4.0bpw-upstream-vtq11`, and
`karwin7664/Qwen4-35B-A3B-KO-DFlash2-B16`). Already have the files? Point
BeeFast at them:
`beefast config --model-dir /path/to/model --drafter-dir /path/to/dflash2_qwen4 --write`
or run `beefast edit-config`. Common options: `--ctx N`, `--port N`,
`--no-keeper`, `--no-drafter`, `--dry-run` (see `beefast <cmd> --help`).
`./install.sh` options include `--prefix DIR`, `--system`, `--skip-build`,
`--jobs N`, `--model-dir DIR`, `--drafter-dir DIR`, `--port N`, `--ctx N`,
`--no-keeper`, `--yes` (`./install.sh --help` for all).

More detail: [docs/QUICKSTART.md](docs/QUICKSTART.md).

### Fallback: manual build (advanced)

If you prefer building by hand (Linux, CUDA 12.9 at `/usr/local/cuda-12.9`,
CMake, Ninja, GCC/G++ 13, gold linker):

```bash
cmake --preset bee-qwen4
ninja -C build-qwen4 -j6 vx
./build-qwen4/vx --version
```

Or use the helper: `bash scripts/bee-build.sh qwen4` (set `BEE_JOBS=2` on a
16 GB host if the compiler gets OOM-killed). Then run `scripts/beefast`
directly, or use the benchmark/serve commands in [docs/BUILD.md](docs/BUILD.md)
and [docs/RESULTS.md](docs/RESULTS.md). Builds are slow on a Xeon (the full
`bee` preset is much larger than `bee-qwen4`).

## Why BeeFast is fast

BeeFast keeps the VoltaXceed codebase and CLI and adds V100-specific
optimizations for the Qwen4 VTQ path:

- **Qwen4-only minimal build** (`bee-qwen4` preset): about 15 CUDA translation
  units, unrelated backends excluded/stubbed; the full `bee` and `bee-lean`
  presets remain.
- **Faster VTQ decode:** QP arena + Volta direct decode bridge, fused hc3
  expert path, GDN norm fusion, QSA all-fuse, DFlash2-B16 speculative decode.
- **256K context by default.** `beefast serve` starts with `--ctx 262144` and F16 KV; the 4096-token prefill/decode benchmarks remain the speed reference. Override with `--ctx` (256..1048576).
- **Faster prefill (6,000+ tok/s):** P1 direct FP16 attention output, P3
  RS+inject + HC norm fusion (P2 fallback VTQ fusion for non-cuBLAS path),
  Volta WY2 GDN, Volta FA2 dense + sparse attention, cuBLAS grouped MoE,
  TP-EP 2 P2P and `--opt-in pf_hi`.
- **Host-mapped PLE:** the 11.52 GB per-layer-embedding table maps from shard 2
  in host page cache (`ple-keeper` can warm and `mlock()` it on 16 GB hosts).
- **One friendly CLI:** `beefast` wraps fetch/doctor/serve/bench/keeper and
  config for you.

## Supported GPUs and safety

- **Tested:** 2x Tesla V100-PCIE-16GB (`sm_70`, GV100). **V100S PCIe 32GB** is
  the same GV100 ISA and expected to work, but is **untested**: it has higher
  clocks, HBM2e and 250 W TDP; validate it yourself. No V100S performance
  claims are made.
- **Never overclock HBM.** V100 HBM stays at stock 877.5 MHz; never change
  HBM clocks on V100 or V100S. Keep SM clocks stock too.
- **Keep ECC on, 200 W cap (V100) and 85% chassis fans** (V100/V100S cards are
  passive, no onboard fans). Keep the UnderVolta guard/deadman armed.
- **Undervolt is separate and card-specific.** Our rig runs UnderVolta RAM-only
  VFE offsets GPU0 +200 / GPU1 +200. GPU1 failed a 300 s soak at +300; a
  fresh 300 s soak at +200/+200 passed (STRESS OK, 0 ECC/Xid/memory errors,
  hashes identical), and UnderVolta's own auto-calibration settles on the same
  +200/+200 offsets. Start other cards at the uniform +100 floor, verify, run a
  300 s hard soak, and back off on any anomaly. Never blindly copy our offsets.
  See [UnderVolta](https://github.com/VideoBeeYT/UnderVolta).
- **No warranty / hardware safety:** experimental research software; you are
  responsible for your hardware, cooling, power and configuration. The BeeFast
  authors are not responsible for hardware damage or data loss. Validate
  outputs and check GPU health before trusting long runs.
- **16 GB host RAM is tight:** the optional PLE keeper locks ~11 GB; skip it
  or use `--no-mlock` if memory is short. See
  [docs/TROUBLESHOOTING.md](docs/TROUBLESHOOTING.md).

## Documentation

| Doc | What it covers |
| --- | --- |
| [docs/QUICKSTART.md](docs/QUICKSTART.md) | Step-by-step install, fetch, config, serve, bench, keeper |
| [docs/RESULTS.md](docs/RESULTS.md) | Current results, exact commands, methodology, gaps, history |
| [docs/VERSIONS.md](docs/VERSIONS.md) | Version history, release links and progress tracker |
| [docs/BUILD.md](docs/BUILD.md) | Presets, manual build, Qwen4-only cuts, PLE keeper, runtime env |
| [docs/TROUBLESHOOTING.md](docs/TROUBLESHOOTING.md) | Common errors: CUDA, model files, OOM, ports, V100S, ECC/undervolt |
| [docs/CLI_AND_ENV.md](docs/CLI_AND_ENV.md) | Upstream CLI and environment variable reference |
| [docs/PRECISION_MODES.md](docs/PRECISION_MODES.md) | Upstream precision and VRAM planning notes |
| [AGENTS.md](AGENTS.md) | AI-agent installation and troubleshooting playbook (give this to your AI agent) |
| [docs/MAINTAINERS.md](docs/MAINTAINERS.md) | Maintainer/contributor notes: layout, build/test commands, safety, internals |
| [assets/architecture.png](assets/architecture.png) | Visual overview of quickstart and engine pieces |

## Credits and license

- **Upstream engine:** [VoltaXceed v1.1.0](https://github.com/wjsghk7664/VoltaXceed)
  and [CUDAXceed v1.1.0](https://github.com/wjsghk7664/CUDAXceed) by
  wjsghk7664 (MIT). BeeFast is an independent experimental fork, not affiliated
  with or endorsed by the upstream authors.
- **Model and drafter:** `Swift-Qwen4-35B-A3B` (VTQ 1.1 4.0 bpw, Hugging Face
  `Lithreal/Qwen4-35B-A3B-SWFT-VTQ`) and `DFlash2-B16` drafter (Hugging Face
  `karwin7664/Qwen4-35B-A3B-KO-DFlash2-B16`) by their respective authors.
  Model weights and drafters are not included in this repository and remain
  subject to their own licenses/terms; check those terms before downloading or
  redistributing.
- **Companion project:** [UnderVolta](https://github.com/VideoBeeYT/UnderVolta)
  for RAM-only VFE undervolting and the V100 guard/deadman.
- **Third-party:** see [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md);
  attribution in [NOTICE.md](NOTICE.md).
- **License:** MIT License (see [LICENSE](LICENSE)); upstream VoltaXceed and
  CUDAXceed notices are preserved in [NOTICE.md](NOTICE.md), and BeeFast
  additions are also MIT (Copyright (c) 2026 VideoBeeYT).
