<div align="center">

# RDNA4 Lab

**Run language models locally with ExLlamaV3 or Radiance on a 16 GB AMD Radeon RX 9070 XT, RX 9070 or RX 9060 XT.**<br>
[RX 9060 XT experimental download](https://github.com/parth-thakre/rdna4-lab/releases/tag/companion-v1.2.0-9060xt.3) · Linux only · 16 GB required<br>
For larger models, CPU offloading is tuned for [Intel and AMD processors](notes/measurements.md#avx2--avx-vnni-cpu-moe-optimizations-2026-12-28).

[Stable Linux download](https://github.com/parth-thakre/rdna4-lab/releases/latest) · [Install guide](docs/companion.md) · [Try the demo](docs/companion.md#explore-without-downloading-weights) · [Compare models](#models)

x86-64 Linux with Docker or Podman · [Windows 11 with WSL2](docs/wsl2.md)

<p align="center">
  <picture>
    <source media="(prefers-reduced-motion: reduce)" srcset=".github/social-preview.png">
    <img src="docs/images/night-shift.gif" width="100%" alt="Nemo the cat sits on a monitor showing how Desktop headroom and Full GPU divide 16 GB of video memory.">
  </picture>
</p>

<p align="center">
  <a href="docs/companion.md#pick-your-first-model">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="docs/images/models-desktop-phone-dark.webp">
      <img src="docs/images/models-desktop-phone-light.webp" width="100%" alt="RDNA4 Lab demo with Muse-Glimmer 1.5 running on desktop and recommended on a phone.">
    </picture>
  </a>
</p>

## Models

<details><summary>How to read the table</summary>

[Desktop and Full GPU](docs/companion.md#compare-models) show context and slots. For example, 256k / 4 means four slots share a 256k context window.

[Speeds](notes/quick-speed.md) are in tokens per second on Linux in Full GPU mode on an RX 9070 XT. We don’t have measurements from a physical RX 9060 XT yet.
Low and [Direct](notes/quick-speed.md#direct-answers) show median generation speed across three coding prompts. Low counts reasoning tokens. Direct minimizes reasoning. Prefill measures how fast the model reads the prompt. For graded multi-turn coding, tool, and vision tasks across all profiles, see the [OpenCode real-work evaluation](notes/opencode-eval.md).

Compare [KLD](docs/companion.md#benchmark-notes) only within the same model and test. Lower values mean predictions closer to the original model’s. Stock and Wave 3 use the same weights for each model. Desktop leaves 2 GiB of VRAM for other apps, except Glimmer 3.5 bpw, which leaves about 950 MB. Qwen4 EXL3 at 1M is Full GPU only. See the Desktop measurements for [EXL3](notes/quick-speed.md#exl3-with-2-gib-for-the-desktop) and [Radiance](notes/quick-speed.md#desktop-additions).

</details>

| Model | Provider | KLD ↓ | Low | Direct | Prefill | System RAM | Desktop | Full GPU |
|:---:|:---:|:---:|---:|---:|---:|:---:|:---:|:---:|
| [Muse-Glimmer 1.5 30B · 3.0 bpw](docs/glimmer.md) | ExLlamaV3 | 0.0331 | 95.6 | 112.5 | 1,321 | 16 GB | 128k / 2 | 256k / 2 |
| [Muse-Glimmer 1.5 30B · 3.5 bpw](docs/glimmer.md#30-vs-35-bpw) | ExLlamaV3 | 0.0187 | 101.0 | 128.0 | 1,314 | 16 GB | 64k / 2 | 128k / 2 |
| [Muse-Glimmer 1.5 30B · Coder393](docs/radiance.md) | Radiance | 0.03832 | 136.9 | 202.8 | 2,687 | 32 GB + SSD | 96k / 1 | 256k / 1 |
| [Muse-Glimmer 1.5 30B · Coder393](docs/radiance.md#wave-3) | Radiance Wave 3 | 0.03832 | 162.4 | 256.5 | 2,280 | 32 GB + SSD | 128k / 2 | 512k / 2 |
| [Qwen3.8 27B](docs/models.md#qwen38-27b) | ExLlamaV3 | 0.026 | 117.2 | 140.1 | 1,413 | 16 GB | 56k / 3 | 128k / 3 |
| [Inkling 2 Mini](docs/models.md#inkling-2-mini) | ExLlamaV3 | 0.0085 | 170.8 | 214.2 | 3,313 | 16 GB | 32k / 1 | 128k / 3 |
| [Qwen4 35B-A3B](docs/qwen4.md) | ExLlamaV3 | 0.0630 | 115.2 | 160.5 | 3,198 | 32 GB + SSD | 256k / 4 | 256k / 4 |
| [Qwen4 35B-A3B · 1M](docs/qwen4.md#native-1m-scaling) | ExLlamaV3 | 0.0630 | 67.6 | 97.6 | 2,318 | 32 GB + SSD | — | 1M / 1 |
| [Qwen4 35B-A3B · IQ4R](docs/radiance.md) | Radiance | 0.02164 | 200.4 | 224.6 | 3,012 | 32 GB + SSD | 256k / 1 | 256k / 1 |
| [Qwen4 35B-A3B · IQ3R](docs/radiance.md) | Radiance | 0.03417 | 214.2 | 250.8 | 3,169 | 32 GB + SSD | 256k / 1 | 256k / 1 |
| [NemoChonk Nano 95B-A7B](docs/nemochonk.md) | ExLlamaV3 | 0.0376 | 101.0 | 143.7 | 3,088 | 32 GB | 256k / 2 | 512k / 2 |
| [Breadchonk Nano 95B · v3 DownBoost](docs/radiance.md) | Radiance | 0.04428 | 105.8 | 122.3 | 2,658 | 32 GB + SSD | 128k / 1 | 256k / 1 |
| [Breadchonk Nano 95B · v3 DownBoost](docs/radiance.md#wave-3) | Radiance Wave 3 | 0.04428 | 111.0 | 116.9 | 1,735 | 32 GB + SSD | 256k / 1 | 512k / 1 |

</div>

<details><summary>More setup options and troubleshooting</summary>

[Run from source](docs/companion.md#run-from-source) · [Linux container](container/README.md#run) · [Host build](docs/setup.md#host-install) · [Coding agent setup](docs/setup.md#or-let-your-coding-agent-set-it-up)

[Codex and Claude Code](docs/companion.md#codex-and-claude-code) · [Troubleshooting](docs/troubleshooting.md) · [Open WebUI](serve/open-webui.md)

</details>

<details><summary>Benchmarks and developer tools</summary>

[Standalone tools](dashboard/README.md) · [Run benchmarks](bench/README.md) · [OpenCode real-work eval](notes/opencode-eval.md) · [Measurements](notes/measurements.md) · [250k prefill tests](notes/measurements.md#matched-95b-prefill-2026-12-26) · [Patches](patches/README.md) · [Kernels](kernels/README.md)

</details>

<details><summary>Credits and licences</summary>

Independent project, not affiliated with ExLlamaV3, TabbyAPI, DFlash2, Mistral AI, Qwen, Thinking Machines, Meta, ProCreations, RadixArk, Honkware, TensorFold, or aktor-lab.

- [ExLlamaV3](https://github.com/turboderp-org/exllamav3) & patches (MIT), [TabbyAPI](https://github.com/theroyallab/tabbyAPI) (AGPL-3.0), recipes ([LICENSE](LICENSE), MIT), [Qwen effort template](serve/templates/qwen4-effort-aliases.jinja) ([Apache-2.0](serve/templates/LICENSE.qwen4-apache2)), [NemoChonk effort template](serve/templates/nemochonk-low-default.jinja) ([Mistral 5 License](serve/templates/LICENSE.nemochonk-mistral5)).
- The model list uses icons from [Meta](https://www.meta.com/brand/resources/meta/company-brand/), [Mistral AI](https://mistral.ai/brand/), [Qwen](https://github.com/QwenLM/Qwen-MM-Plugins/blob/main/src/capabilities/video-edit/skill/assets/images/qwen-icon.svg) ([Apache-2.0](serve/templates/LICENSE.qwen4-apache2)) and [Thinking Machines](https://thinkingmachines.ai/images/apple-touch-icon.png). Trademarks belong to their respective owners.
- Weights keep their own licences: Mistral AI ([NemoChonk-Nano-95B-A7B-Preview](https://huggingface.co/mistralai/NemoChonk-Nano-95B-A7B-Preview)), Qwen, Thinking Machines, turboderp, [ProCreations](https://huggingface.co/ProCreations/Qwen4-35B-A3B-EXL3-3.05bpw), [z-lab](https://github.com/z-lab/dflash)/[inco.ai](https://inco.ai/blog/dflash2/), [RadixArk](https://huggingface.co/RadixArk/Qwen4-35B-A3B-Dflash2), [TensorFold](https://huggingface.co/TensorFold/NemoChonk-Nano-95B-A7B-DFlash2), [tlwu](https://huggingface.co/tlwu/NemoChonk-Nano-95B-A7B-DFlash2), Meta Superintelligence Labs ([Muse-Glimmer-1.5](https://huggingface.co/meta-models/Muse-Glimmer-1.5-30B), Apache-2.0), [Honkware](https://huggingface.co/Honkware/Muse-Glimmer-1.5-30B-exl3-3.0bpw), and [aktor-lab](https://huggingface.co/aktor-lab/Muse-Glimmer-1.5-30B-assistant-EXL3-4.0bpw-mixed).
- Thanks to [bernardolsp](https://github.com/bernardolsp/rx-9070-xt-local-ai) (for the Radiance Wave 3 patches, and for licensing them so we can ship a prebuilt image), [Mia's AI Lab](https://github.com/MiaAI-Lab), [Rafa](https://github.com/rafatxf), [Jesse O'Brien](https://github.com/jesseobrien), Theo (for the anti-overthink idea), TensorFold, and HermiG.

</details>
