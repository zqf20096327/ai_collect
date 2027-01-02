<p align="center">
  <img src="brand/napkin-logo.png" alt="NAPKIN" width="260">
</p>

<h1 align="center">NAPKIN</h1>

<p align="center">
  <strong>Open-source local LLM inference for AMD Ryzen AI APUs on Windows 11 and Linux.</strong><br>
  Native RDNA 3.5 GPU + XDNA 2 NPU · Strix Halo, Strix Point and Krackan Point<br>
  <a href="LICENSE">Apache 2.0</a> · <a href="kernels/">Engine source</a> · <a href="docs/BUILDING.md">Build from source</a> · <a href="https://github.com/mavizao/napkin/releases/latest">Latest release</a>
</p>

[Hardware and memory](#hardware-and-memory) · [Install](#install) · [Models](#models) · [Use it](#use-it) · [Speed](#speed) · [Quality](docs/QUALITY.md) · [Guide](docs/GUIDE.md)

NAPKIN runs language and vision models locally. It includes a chat, a dashboard and an HTTP API compatible with OpenAI and Anthropic clients. The [native engine and GPU kernels](kernels/), [NPU tooling](tools/README.md), [model loaders and CLI](napkin/) are available as source. You can build the engine yourself or use the prebuilt binaries. **Model weights are downloaded separately and have their own licenses.**

## Hardware and memory

**Do I need 128 GB for Strix Halo? No.** On a **64 GB Strix Halo** machine you can run **Qwen4-35B-A3B or Muse Glimmer 1.5**. The 128 GB requirement belongs to **Flash Next and Mistral 5 Nano**, not to `gfx1151`. The Ryzen AI Max+ 395 with 128 GB is our benchmark machine.

| Model | Minimum installed RAM | Supported GPU targets | Model download |
|---|---:|---|---:|
| Qwen4-35B-A3B v2 | **48 GB** | Strix Halo, Strix Point, Krackan Point | 42 GB |
| Muse Glimmer 1.5 30B | **48 GB** | Strix Halo, Strix Point, Krackan Point | 18 GB |
| Mistral 5 Nano | **128 GB** | Strix Halo | 65 GB |
| Qwen3.8-Flash-Next | **128 GB** | Strix Halo | 123 GB |

Strix Halo is `gfx1151`, Strix Point `gfx1150` and Krackan Point `gfx1152`. The [catalog](models/catalog.json) lists **per-model** requirements, not a guarantee that every slot count, context size or pair of models fits. On a smaller system, start with one model and let NAPKIN choose the profile. The largest models also need a compatible GPU, not just enough RAM.

- **Installed RAM** is system memory shared by the CPU and integrated GPU. The download column is disk space for the model, not a VRAM requirement.
- **2 GB UMA** is the graphics reservation at boot, **not** the maximum memory available for inference. NAPKIN uses a shared host pool configured for 90% of RAM. Supported reservation: 2–4 GB; target: 2 GB. Windows requires HAGS disabled.
- **Free memory matters.** A loaded model also needs session buffers, KV cache and NPU workspace. Larger contexts, more slots, other applications and additional loaded models compete for the same physical RAM. See [memory budgets](docs/GUIDE.md#slots-context-and-memory).

## Install

Use Git and Python 3.12 on Windows or Python 3.12+ on Linux. Read the [requirements](docs/GUIDE.md#requirements) first: the memory setup changes system settings and may require a reboot. Run `napkin doctor` after rebooting. The examples use Qwen4 so they also work on supported 48 GB and 64 GB machines with enough free memory.

**Windows 11 — PowerShell**

```powershell
git clone https://github.com/mavizao/napkin.git C:\NAPKIN
cd C:\NAPKIN
.\installer\install.ps1
# After the required reboot, reopen PowerShell in C:\NAPKIN.
.\napkin doctor
.\napkin pull qwen4-35b-a3b
.\napkin serve qwen4-35b-a3b
```

The installer configures the shared pool and HAGS and attempts to set UMA through AMD Variable Graphics Memory. If unsupported, set UMA in firmware. If PowerShell blocks scripts, see your local execution policy before changing it.

**Native Linux**

```sh
git clone https://github.com/mavizao/napkin.git ~/napkin && cd ~/napkin
./installer/install.sh --configure-unified-memory
# If /opt/rocm is not installed:
./installer/install.sh --install-rocm-wheel
# Reboot with 2 GB UMA, then return to ~/napkin.
./napkin.sh doctor
./napkin.sh pull qwen4-35b-a3b
./napkin.sh serve qwen4-35b-a3b
```

Keep the IOMMU enabled for the NPU. Check the [Linux firmware requirement](docs/GUIDE.md#npu-firmware-on-linux) and [ROCm setup](docs/GUIDE.md#which-rocm-napkin-uses). GPU + NPU is the default. On affected Strix Halo firmware, Windows may disable the NPU automatically and native Linux may pin FCLK to 2 GHz while the model is loaded. See [firmware safeguards and GPU-only mode](docs/GUIDE.md#loading-and-serving) before overriding them. WSL2 does not expose the NPU.

Open the [chat](http://127.0.0.1:8080/chat) or [dashboard](http://127.0.0.1:8080). The server listens locally by default. See [network access](docs/GUIDE.md#network-access) before exposing it.

**Updating:** `napkin update` can restore a single loaded model; unload additional models first. For a manual update, stop the server and residents, update the clone, rerun the installer and run `napkin pull <model-id>` for each installed model. `napkin pull all` can download additional compatible models. See [updating an old clone](docs/GUIDE.md#updating-from-an-old-clone) and the [changelog](CHANGELOG.md).

## Models

All four models support text, images and scanned PDFs. Context limits below are **per slot** and depend on free memory. They are not retrieval accuracy claims.

| Model ID | Native context | Thinking levels |
|---|---:|---|
| `qwen4-35b-a3b` | 1,048,576 | low, high, xhigh |
| `muse-glimmer-1.5` | 1,048,576 | low, medium, high, xhigh |
| `mistral-5-nano` | 1,048,576 | low, high, max |
| `qwen3.8-flash-next` | 262,144 (up to 1,048,576 with `--yarn`) | low, medium, xhigh |

Glimmer loads Meta's official QAT INT4 weights without requantization and uses a DFlash2 assistant. Qwen4 v2 keeps the shared expert in BF16 on disk. `--fast` changes selected projections on Qwen and Nano; it does not change Glimmer's weight format. See [architecture and precision](ARCHITECTURE.md) and [API settings](docs/GUIDE.md#api-details) for details.

**How much memory does a loaded model use?** Windows 11 release measurements on the 128 GB machine, in GiB of shared GPU memory, before opening a serving session:

| Model | Fast | Normal |
|---|---:|---:|
| Qwen4 | 18.538 | 19.121 |
| Glimmer | 13.517 | 13.517 |
| Nano | 49.457 | 51.205 |
| Flash Next | 61.760 | 62.987 |

These are process allocations, not minimum RAM requirements. The [release data](benchmarks/results/windows/results_v3.0.0_win_93w.json) also include session snapshots. On models with a shared cache, `--kv-pool` limits the total tokens shared across slots, which can exceed one slot's context. Nano uses dedicated FP8 KV per slot and rejects this option. See [examples](docs/GUIDE.md#slots-context-and-memory).

## Use it

**Keep two models loaded.** For example, on a 128 GB system with enough free memory, download both models and start one server:

```sh
napkin pull qwen4-35b-a3b
napkin pull muse-glimmer-1.5
napkin serve qwen4-35b-a3b muse-glimmer-1.5
```

Select Qwen4 for coding and Glimmer for screenshots by model ID. The [dashboard and chat](docs/GUIDE.md#loading-and-changing-models) can load, replace or unload a model and change its slots or context without restarting the server. Check `/v1/models` for the loaded IDs. The throughput tables below measure **one model at a time**.

**Send a request**

```sh
curl http://127.0.0.1:8080/v1/chat/completions -H "Content-Type: application/json" \
  -d '{"model":"Qwen4-35B-A3B","messages":[{"role":"user","content":"Hello!"}]}'
```

| Address | What it is |
|---|---|
| `/v1/chat/completions`, `/v1/responses`, `/v1/completions`, `/v1/models` | OpenAI-compatible API |
| `/v1/messages`, `/v1/messages/count_tokens` | Anthropic-compatible API |
| `/chat`, `/` | Chat and dashboard from [llm-http-server](https://github.com/mavizao/llm-http-server) |

**Choose a mode.** With the server stopped and no conflicting resident, for example:

```powershell
.\napkin resident --fast --model qwen4-35b-a3b
.\napkin serve --model qwen4-35b-a3b
# After stopping the server, unload the weights when finished:
.\napkin resident --stop
```

`--fast` belongs to `resident`. [Eco mode](docs/GUIDE.md#eco-mode---eco-mode-and---apply-system-power) uses the NPU and checks the host power settings without changing them by default. Add `--apply-system-power` only if you want NAPKIN to switch the host power profile and restore it afterward. A power profile is not a power measurement.

- [Claude Code](docs/GUIDE.md#claude-code): use `claude-wrapper.ps1` or `claude-wrapper.sh` with the context size of your slot.
- [Lemonade Server](integrations/lemonade/README.md): register the models with `napkin lemonade install-user-models` on a compatible Lemonade build.
- [Import a fine-tune, merge or LoRA](docs/GUIDE.md#importing-other-versions-of-the-models) for any of the four catalog models. Preview with `napkin import <owner>/<model> --dry-run`.

## Speed

**Published v3.0.0 measurements**, Ryzen AI Max+ 395, 128 GB, 93 W package limit, ROCm 10.3, GPU + NPU, temperature zero, streaming HTTP. Prompt size is nominal. Warm prefill uses no cached prefix. Four-request rows are aggregate rates, not per-user speed. The platforms used different code prompts and sampling protocols; this is not an OS A/B test.

![Native Linux release throughput by context and workload](assets/charts/performance/00_tok_s.png)

### Native Linux (`93 W`, `--fast`, `2 GB` UMA + `90%` `amdgpu` `GTT`)

<!-- speed:readme -->
| Tokens per second | Qwen3.8-Flash-Next | Qwen4-35B-A3B | Mistral 5 Nano | Muse Glimmer 1.5 |
| :--- | ---: | ---: | ---: | ---: |
| **Reading the prompt** | | | | |
| 4k-token prompt | 1,989 | 4,478 | 2,718 | 746 |
| 8k-token prompt | 2,212 | 4,553 | 2,703 | 748 |
| 32k-token prompt | 1,972 | 4,371 | 2,635 | 686 |
| **Writing, one request** | | | | |
| JSON answer | 117 | 180 | 137 | 105 |
| Code answer | 87 | 172 | 106 | 46 |
| Prose answer | 55 | 103 | 87 | 22 |
| Prose answer, after a 32k-token prompt | 57 | 115 | 84 | 17 |
| **Writing, four requests at the same time, the four added** | | | | |
| Four JSON answers | 183 | 359 | 168 | 92 |
| Four code answers | 140 | 315 | 166 | 42 |
| Four prose answers | 103 | 216 | 159 | 21 |
<!-- /speed -->

[Linux Fast](benchmarks/results/linux/results_v3.0.0_linux_93w.json): median of three runs, up to 256 output tokens, module-with-docstrings code prompt. In [Normal](benchmarks/results/linux/results_v3.0.0_linux_normal_93w.json), Qwen4 reached 4,568.2 tok/s at 8K. In [36 W Eco](benchmarks/results/linux/results_v3.0.0_linux_eco36w.json), Qwen4 Fast averaged 1,999.9 tok/s at 8K and 79.8 tok/s for prose.

### Windows 11 (`93 W`, `--fast`, `2 GB` UMA + `90%` WDDM `Segment 3`)

<!-- speed_win:readme -->
| Tokens per second | Qwen3.8-Flash-Next | Qwen4-35B-A3B | Mistral 5 Nano | Muse Glimmer 1.5 |
| :--- | ---: | ---: | ---: | ---: |
| **Reading the prompt** | | | | |
| 4k-token prompt | 1,748 | 4,022 | 2,455 | 746 |
| 8k-token prompt | 1,884 | 4,296 | 2,516 | 740 |
| 32k-token prompt | 1,856 | 4,099 | 2,438 | 666 |
| **Writing, one request** | | | | |
| JSON answer | 113 | 169 | 119 | 109 |
| Pure code answer | 105 | 174 | 123 | 60 |
| Prose answer | 51 | 88 | 75 | 22 |
| Prose answer, after a 32k-token prompt (192-tok single pass) | 50 | 91 | 147 | 14 |
| **Writing, four requests at the same time, the four added** | | | | |
| Four JSON answers | 170 | 330 | 222 | 177 |
| Four pure code answers | 194 | 375 | 221 | 125 |
| Four prose answers | 98 | 195 | 151 | 62 |
<!-- /speed_win -->

[Windows release](benchmarks/results/windows/results_v3.0.0_win_93w.json): one sample per point, collected in stages. Pure code asks for a Java class implementing quicksort and mergesort. For the later run with different continuation lengths and an unconfirmed power restoration, see [supplemental Windows results](benchmarks/results/windows/supplemental-93w/README.md). It is not the release baseline.

## How it works

NAPKIN uses its own weight loader, GPU kernels and scheduler rather than wrapping llama.cpp, vLLM or PyTorch. During long-prompt prefill, the GPU and NPU can compute different projections of the same layer in parallel. During decode, the target verifies proposed tokens. How much speculation helps depends on the workload.

## Documentation

| Document | What to look for |
|---|---|
| [Guide](docs/GUIDE.md) | Installation, profiles, memory, networking and API settings |
| [Benchmarks](BENCHMARKS.md) | Release tables, power, temperatures and methodology |
| [Reproduction](benchmarks/README.md) · [History](benchmarks/history/HISTORY.md) | Running the suite and comparing older campaigns |
| [Quality](docs/QUALITY.md) | HumanEval, retrieval, numerical agreement and limitations |
| [Architecture](ARCHITECTURE.md) · [Building](docs/BUILDING.md) | Implementation, compilation and tests |
| [Changelog](CHANGELOG.md) · [Contributing](CONTRIBUTING.md) | Changes by version, bug reports and pull requests |

## License

NAPKIN is open source under the [Apache License 2.0](LICENSE). You may use, modify and redistribute the code under its terms. Model weights, assistants, third-party dependencies and drivers are subject to their respective licenses. See [Qwen DFlash2 sources and licenses](tools/README.md#3-auxiliary-trained-weights-dflash2).
