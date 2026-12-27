<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/logo-dark.svg">
    <img src="assets/logo.svg" alt="BareInference" width="440">
  </picture>
</p>

<p align="center">Run language models on Apple Silicon, with an engine written in ARM64 assembly and Metal.</p>

```sh
curl -fsSL https://raw.githubusercontent.com/Vitruves/BareInference/main/install.sh | sh
bare infere model.gguf "What is 2+2?"
```

Or build from a local checkout: `make -j8 && ./bare infere model.gguf "What is 2+2?"`.

<p><br><img src="assets/readme/separator-1.svg" alt="" width="100%"></p>

### Performance

<!-- stats:start -->
<p>
  <picture>
    <source media="(max-width: 600px)" srcset="assets/readme/stats-narrow.svg">
    <img src="assets/readme/stats.svg" alt="Column charts of the tokens per second of bare and llama.cpp when they write an answer, each program in its fastest mode, best of 3 runs, by the size of the model as a multiple of the 16 GiB of memory, with how many times sooner bare has loaded the model: six models that fit, one of them with MLX too, and four models larger than the memory, among them Qwen4 in Q8_0 at 3.5 times the memory, 9.2 tokens per second with bare and 0.4 with llama.cpp, and Llama 4 Scout, which bare runs at 1.4 tokens per second and llama.cpp never loads. The figures are in the table below" width="100%">
  </picture>
</p>

Tokens per second when writing the answer, best of 3 runs, on a MacBook Air M3 with 16 GiB. `× RAM` is the size of the model over the memory, `load` how many times sooner `bare` has loaded it than llama.cpp, or its own loading time where llama.cpp gives none.

<details>
<summary>The figures as a table</summary>

| Model | Format | × RAM | `bare --cpu` | `bare --gpu` | `bare --gcpu` | llama.cpp CPU | llama.cpp GPU |
|---|---|---:|---:|---:|---:|---:|---:|
| Hy-MT2 1.8B | Q8_0 | 0.11 | **46.0** | 42.0 | 42.4 | 33.8 | 39.9 |
| Qwen3.5 4B | Q4_0 | 0.15 | **34.2** | 33.7 | 32.7 | 22.7 | 30.3 |
| Ministral 3 3B | Q8_0 | 0.21 | **25.5** | 25.0 | 24.8 | 15.2 | 22.9 |
| Llama 3.1 8B | Q4_0 | 0.35 | **20.7** | 20.6 | 20.1 | 10.7 | 17.5 |
| Gemma 4 12B | Q4_0 | 0.39 | **12.6** | – | 12.2 | 9.3 | 11.5 |
| gpt-oss 20B | MXFP4 | 0.68 | **36.9** | 8.9 | 32.8 | 10.3 | 32.9 |
| Qwen3 30B-A3B | Q4_0 | 1.0 | **21.3** | 7.7 | 20.1 | 5.1 | 2.2 |
| Qwen4 35B-A3B | IQ2_S | 1.5 | 25.5 | 8.2 | **26.4** | 8.7 | 15.6 |
| Qwen4 35B-A3B | Q8_0 | 3.5 | **9.2** | – | 8.7 | stopped after 18 min | 0.4 |
| Llama 4 Scout 17B-16E | Q4_0 | 3.5 | 1.3 | 1.1 | **1.4** | never loads | never loads |

Qwen4 in Q8_0 is one run of each program. llama.cpp gave no answer with `-ngl 0` or with `--cpu-moe`: both were stopped after 18 minutes.

</details>

<details>
<summary>The loading times</summary>

Seconds until the model is loaded, each program in the mode of the chart:

| Model | `bare` | llama.cpp | `bare` is ready |
|---|---:|---:|---:|
| Hy-MT2 1.8B | 0.05 | 2.2 | 42× sooner |
| Qwen3.5 4B | 0.13 | 1.9 | 14× sooner |
| Ministral 3 3B | 0.09 | 1.6 | 18× sooner |
| Llama 3.1 8B | 0.15 | 3.3 | 23× sooner |
| Gemma 4 12B | 0.44 | ~4.7 | ~11× sooner |
| gpt-oss 20B | 0.73 | ~13 | ~18× sooner |
| Qwen3 30B-A3B | 0.12 | ~65 | ~500× sooner |
| Qwen4 35B-A3B, IQ2_S | 0.33 | ~16 | ~47× sooner |
| Qwen4 35B-A3B, Q8_0 | 0.34 | ~140 | ~400× sooner |
| Llama 4 Scout 17B-16E | 0.83 | never loads | – |

llama.cpp does not print its loading time. The first four lines are a stopwatch on both programs, from the start of the command to the moment the model is ready for the prompt, best of 3 runs with the file already in the memory of macOS (2 runs of llama.cpp for Llama 3.1). The lines with `~` are estimates from one run: the duration of the llama.cpp command less its reading and its writing, against the load that `bare` prints. For Qwen4 in Q8_0 the whole answer took 8 min 42 s with llama.cpp and 16 s with `bare`; its speed is printed with one digit, so its loading time lies between 90 and 175 seconds.

</details>

<details>
<summary>Machine, versions and settings</summary>

| | |
|---|---|
| Machine | MacBook Air (Mac15,12), Apple M3: 8 CPU cores (4 performance + 4 efficiency), 10 GPU cores, Metal 4 |
| Memory | 16 GiB unified, 100 GB/s of bandwidth; 80 % available system-wide and 1.34 GiB of swap in use at the time |
| System | macOS 27.2.1 (26B131) |
| `bare` | A2: native AArch64 assembly, NEON and AMX on the CPU; Metal and handwritten AGX3 assembly on the GPU |
| Build | AppleClang 21.0.0, `-O3 -mcpu=native`, ThinLTO |
| llama.cpp | 1.2.0 (build 13368, commit 7b923e60a), `-n 4098` for every run, set by an environment variable |
| MLX | mlx-lm 0.32.2 |
| Context | 4096 tokens |
| Date | 27 December 2026 |

</details>

<details>
<summary>Exact prompts and commands</summary>

The question, the same for every program:

```text
Explain SIMD NEON in three sentences
```

`bare`, with `--cpu`, `--gpu` or `--gcpu` (`-n 10` for Llama 4 Scout, `-n 100` for Qwen4):

```sh
bare infere MODEL.gguf "PROMPT" --cpu -vvv
```

llama.cpp, with `-ngl 0` for the CPU and nothing for the GPU (`-ngl 99` for Hy-MT2 and Ministral 3; with Qwen4, `-ngl 99` stops with "Compute error"):

```sh
llama-cli -m MODEL.gguf -p "PROMPT" -st --simple-io --chat-template-kwargs '{"enable_thinking":false}' -ngl 0 2>/dev/null | awk 'f { if (/^Exiting/) exit; print } /^> / { f=1 }'
```

MLX, for Qwen3.5 4B in 4 bits (one run; it does not support Qwen4):

```sh
mlx_lm.generate --model Qwen3.5-4B-MLX-4bit/ --prompt "Explain SIMD NEON in three sentences" --max-tokens 100
```

The prompt of 1,017 tokens, for the reading speed (Qwen4-35B-A3B-UD-IQ2_S, 100 tokens written):

```text
Imagine that you are responsible for designing an advanced autonomous research station located on a remote island in the North Atlantic Ocean, where a multidisciplinary team of scientists, engineers, physicians, computer specialists, and environmental researchers must operate independently for several years while maintaining reliable communication with the outside world, and explain in considerable technical detail how you would organize the infrastructure, select the most appropriate energy production systems, implement efficient energy storage solutions, establish redundant communication networks, develop automated monitoring mechanisms, design water purification and waste management facilities, optimize the allocation of computational resources, ensure the physical and digital security of sensitive scientific equipment, create a resilient architecture capable of recovering from unexpected hardware failures, establish procedures for maintaining essential services during extreme weather events, develop intelligent software agents capable of coordinating complex tasks without requiring continuous human supervision, integrate local artificial intelligence models that can perform scientific reasoning and analyze large volumes of experimental data without relying on external cloud providers, determine which computational workloads should be executed on central processing units and which would benefit from specialized graphics processors or dedicated neural accelerators, evaluate the advantages and disadvantages of different memory architectures and storage technologies, implement efficient scheduling algorithms that prioritize urgent computational tasks while minimizing overall energy consumption, develop a comprehensive system for collecting environmental measurements including atmospheric pressure, temperature, humidity, ocean currents, wind speed, precipitation, solar radiation, and changes in local biodiversity, describe how these heterogeneous data sources could be combined into a unified analytical framework capable of identifying meaningful correlations and detecting unusual patterns, propose appropriate statistical methods for distinguishing genuine environmental changes from measurement errors and random fluctuations, establish protocols for calibrating scientific instruments and validating experimental results, explain how autonomous robotic systems could assist researchers in collecting samples from inaccessible locations and performing repetitive laboratory procedures, discuss the potential benefits of using simulation software to predict equipment degradation and anticipate maintenance requirements before critical components fail, outline the design of a local pharmaceutical laboratory capable of synthesizing and characterizing useful chemical compounds under resource constraints, consider how molecular modeling, computational chemistry, molecular docking, and machine learning could accelerate the identification of promising therapeutic molecules, describe the challenges associated with maintaining sterile conditions and preserving temperature-sensitive biological materials, develop strategies for managing medical emergencies when immediate evacuation is impossible, evaluate the ethical implications of allowing autonomous artificial intelligence systems to participate in decisions that affect human health and safety, explain how transparent decision-making mechanisms and comprehensive audit logs could increase confidence in automated recommendations, propose a system for allocating limited resources fairly among competing scientific projects, analyze the economic feasibility of constructing such a facility using currently available technologies, compare the long-term operational costs of renewable energy systems with conventional fuel-based alternatives, discuss the environmental consequences of construction activities and identify practical methods for minimizing ecological disruption, describe how the research station could gradually expand its capabilities through modular infrastructure rather than requiring expensive and disruptive reconstruction, explain how open standards and interchangeable components could improve the maintainability of both hardware and software systems, investigate the potential advantages of distributed computing architectures in which multiple specialized devices collaborate to solve complex scientific problems, evaluate the importance of network latency, memory bandwidth, computational throughput, storage performance, numerical precision, and thermal management when designing an efficient computational platform, discuss how hardware-specific optimizations such as vectorized instructions, matrix multiplication accelerators, asynchronous input and output operations, memory mapping, intelligent caching, and speculative execution could improve the performance of computationally demanding applications, propose rigorous benchmarking methodologies that measure not only execution speed but also numerical accuracy, reliability, energy efficiency, memory consumption, scalability, and performance under realistic operating conditions, explain how software developers could maintain compatibility with future hardware generations without sacrificing the advantages of low-level optimization, consider the implications of using highly specialized assembly language implementations instead of portable high-level programming languages, identify circumstances in which the additional engineering complexity would be justified by measurable performance improvements, describe how automated testing frameworks could detect subtle numerical inconsistencies across different processor architectures, outline strategies for documenting complex software systems so that new researchers can understand and maintain them without depending excessively on their original developers, evaluate the psychological challenges associated with prolonged isolation and propose measures that promote collaboration, personal autonomy, intellectual stimulation, and constructive conflict resolution, explain how the station could establish productive partnerships with universities and research institutions while preserving its operational independence, consider the value of publishing scientific discoveries and releasing innovative software under appropriate open-source licenses, identify potential commercial applications arising from the technologies developed within the facility, discuss the importance of balancing ambitious scientific objectives with realistic financial and logistical constraints, establish measurable performance indicators that could be used to evaluate the success of the project after one year, five years, and ten years of operation, identify the most significant technical, environmental, organizational, and economic risks that could threaten the long-term viability of the station, propose practical mitigation measures for each of these risks, and finally present a coherent implementation roadmap that prioritizes essential infrastructure during the initial construction phase, progressively introduces advanced automation and scientific capabilities as resources become available, and ultimately transforms the facility into a sustainable, resilient, technologically innovative, and internationally recognized center for interdisciplinary scientific research.
```

</details>

<details>
<summary>More measurements</summary>

Reading the prompt of 1,017 tokens with Qwen4, in tokens per second, best of 3 runs:

| | `bare --cpu` | `bare --gcpu` | llama.cpp CPU | llama.cpp GPU |
|---|---:|---:|---:|---:|
| Reading | 185 | **231** | 26.7 | 103.1 |
| Writing after it | **29.8** | 28.4 | 10.5 | 16.4 |

MLX: Qwen3.5 4B in 4 bits 31.7 (one run); Qwen4 does not run, `ValueError: Model type qwen4_moe not supported`.

Qwen3.5 4B in a `.bare` file: `bare --cpu` from B4 tiles in a `.bare` file 36.3, from the Q4_0 GGUF file 34.6 (`--temp 0 -n 100`, the two files in turn, best of 3 runs).

26 December, `bare` A1, mostly one run:

| Model | Format | `bare` CPU | `bare` GPU | llama.cpp CPU | llama.cpp GPU |
|---|---|---:|---:|---:|---:|
| MedGemma 2 E4B | Q4_K_XL | 23.2 | 23.3 | 15.1 | 21.7 |
| Nemotron Nano 12B v2 | Q4_0 | 13.3 | – | 9.0 | 10.4 |
| Llama 3.2 3B | Q8_0 | 27.9 | 26.3 | – | – |
| Qwen3.5 9B | B4 | 20.5 | 19.7 | – | – |
| Qwen3.5 9B | BP4 | 19.7 | 19.4 | – | – |
| GLM-4.1V 9B | Q4_K_M | 15.6 | 15.3 | – | – |
| Qwen3.5 9B | Q8_0 | 11.8 | 11.2 | – | – |
| Qwen3 235B-A22B | Q2_K | 0.4 | – | – | – |

Qwen3 235B-A22B has 85.5 GB of weights: a five-word answer in 54 seconds, loading included. llama.cpp stopped with "Compute error" on it with `-ngl 99`.

Seconds to the first token with `bare`, for a one-line question, the same day. "First" is the first run of a model, "again" a run right after:

| Model | Format | Loading, first | Loading, again | First token, first | First token, again |
|---|---|---:|---:|---:|---:|
| Qwen3.5 4B | Q4_0 | – | 0.10 | – | 0.25 |
| MedGemma 2 E4B | Q4_K_XL | 1.23 | 0.33 | 1.44 | 0.44 |
| Qwen4 35B-A3B | IQ2 | 1.25 | 0.22 | 2.71 | 1.56 |
| Nemotron Nano 12B v2 | Q4_0 | 2.10 | 0.13 | 2.50 | 0.54 |
| Llama 3.2 3B | Q8_0 | 1.01 | 0.06 | 1.15 | 0.21 |
| gpt-oss 20B | Q4_0 | 0.67 | 0.17 | 3.48 | 2.88 |
| Qwen3.5 9B | B4 | 1.45 | 0.12 | 1.68 | 0.37 |
| Qwen3.5 9B | BP4 | 1.45 | 0.13 | 1.69 | 0.38 |
| GLM-4.1V 9B | Q4_K_M | 1.73 | 0.15 | 1.88 | 0.48 |
| Qwen3.5 9B | Q8_0 | 2.52 | 0.14 | 2.86 | 0.42 |

</details>
<!-- stats:end -->

<p><br><img src="assets/readme/separator-2.svg" alt="" width="100%"></p>

### Supported models

| You have | To run it |
|---|---|
| A GGUF file (v2 or v3, one file or split in parts), in any of the 23 GGML formats | `bare infere model.gguf "..."` |
| A `.bare` or `.br` file | `bare infere model.bare "..."` |
| The folder of a PyTorch or MLX model (`config.json`, `tokenizer.json`, `.safetensors` or `pytorch_model*.bin`) | `bare convert FOLDER` makes a `.bare` file from it, without Python |

- **On the CPU and the GPU:** Llama, Qwen2, Qwen2.5, Qwen3, Qwen3.5, Mistral, Gemma 2, 3 and 4, Phi-3 and GLM-4.
- **On the CPU, with the GPU for the experts of some:** more than 100 other architectures, among them mixtures of experts (Qwen4, Qwen3-MoE, gpt-oss, Llama 4, GLM-4 MoE, MiniMax), latent attention (DeepSeek, Kimi), state spaces (Mamba, Nemotron-H, Falcon-H1, Jamba, Granite hybrid, LFM2) and RWKV-7. Most were checked on small random models, not on real files.
- **From a folder:** Llama, Mistral, Qwen2, Qwen3, Qwen3.5, Gemma 1 to 3 and Phi-3, text only, in BF16, F16, F32 or quantized by MLX. Any other architecture runs from a GGUF file.

<details>
<summary>The 23 GGML formats</summary>

`F32`, `F16`, `BF16`, `Q4_0`, `Q4_1`, `Q5_0`, `Q5_1`, `Q8_0`, `Q2_K`, `Q3_K`, `Q4_K`, `Q5_K`, `Q6_K`, `IQ2_XXS`, `IQ2_XS`, `IQ2_S`, `IQ3_XXS`, `IQ3_S`, `IQ4_NL`, `IQ4_XS`, `TQ1_0`, `TQ2_0`, `MXFP4`.

</details>

<p><br><img src="assets/readme/separator-3.svg" alt="" width="100%"></p>

### How it works

There is nothing to configure: `bare` reads the architecture and the weight format from the model file.

- `--cpu` computes on the CPU only.
- `--gpu` computes the layers on the GPU. A model that the GPU cannot run stops with `--gpu unavailable` instead of running on the CPU. With a mixture of experts it is the slow mode.
- `--gcpu` lets the CPU and the GPU share the work, and keeps what it measures as faster.

Without a flag, `bare` chooses. A model larger than the memory runs too: what fits stays in memory, the rest is read from the disk, and `--memory` sets how much the weights may take.

The program links to macOS only, no other library.

<p><br><img src="assets/readme/separator-4.svg" alt="" width="100%"></p>

### Supported Macs

| Mac | Status | CPU | GPU |
|---|---|---|---|
| M1 | Tested on one Mac (M1, 16 GB). The chip has no `i8mm` instructions, so `make` on it, or `make CPU=apple-m1` elsewhere, builds a version that uses the matrix unit instead (`src/core/m1.h`) | NEON, AMX | Metal |
| M2 | Should work, not tested yet | NEON, AMX | Metal |
| M3 | Developed and tested on this chip | NEON, AMX | Metal, plus GPU machine code for the BP4 format |
| M4, M5 | Should work, not tested yet | NEON, SME | Metal |

Building needs macOS 15 or later, Xcode with its Metal toolchain, and Python 3. When available, the offline compiler builds a pipeline archive for the local GPU. Only a matching GPU family receives the verified hand-written BP4 kernels. Missing pipelines use the embedded Metal library. `./bare audit` checks every kernel on your Mac.

<p><br><img src="assets/readme/separator-5.svg" alt="" width="100%"></p>

### Command line

<p>
  <picture>
    <source media="(max-width: 600px)" srcset="assets/readme/terminal-narrow.svg">
    <img src="assets/readme/terminal.svg" alt="Terminal with the commands of bare, listed as text below" width="100%">
  </picture>
</p>

<details>
<summary>The commands as text, to copy</summary>

```
bare infere MODEL PROMPT                    # answers one prompt
bare conversational MODEL                   # opens a chat, keeps the model in memory
bare server MODEL                           # HTTP server, compatible with the OpenAI API
bare decide MODEL REQUEST                   # typed questions, answered with probabilities
bare convert MODEL                          # makes a .bare file from GGUF, PyTorch or MLX, without loss
bare quantiz MODEL                          # makes a model smaller: measures the formats, you choose
bare audit [FILE]                           # checks the program on this Mac, or a model file
bare help [COMMAND]                         # lists the options
```

</details>

`-v` adds model info and TTFT, `-vv` also shows the memory and the load of the CPU and the GPU, `-vvv` prints the prompt and its tokens, and `infere --bench` measures the speed without a prompt. `curl -fsSL https://raw.githubusercontent.com/Vitruves/BareInference/main/install.sh | sh` (or `make install`) puts `bare` and its shell completions in `~/.local`.

<p><br><img src="assets/readme/separator-6.svg" alt="" width="100%"></p>

### Smaller and faster models

A `.bare` (or `.br`) file holds a model in the layout this engine reads fastest. `convert` makes one without losing anything, and it is faster too: Qwen3.5 4B writes 13 % faster from its B4 file than from the Q4_0 GGUF file, and more steadily. `quantiz` makes smaller ones: it tries every format on your model, shows what each one costs in quality, and you tick the ones to keep. With a format such as `--bp4` it writes that one at once:

<p>
  <picture>
    <source media="(max-width: 600px)" srcset="assets/readme/quantiz-narrow.svg">
    <img src="assets/readme/quantiz.svg" alt="Terminal that converts a model, makes it smaller with quantiz, runs it, and compares the size of five formats, listed as text below" width="100%">
  </picture>
</p>

<details>
<summary>The commands and sizes as text, to copy</summary>

```
./bare convert model-Q8_0.gguf             # makes model-Q8_0-b8.bare, same weights
./bare quantiz model-Q8_0.gguf             # compares the smaller formats and asks which to keep
./bare quantiz model-Q8_0.gguf --bp4       # makes model-Q8_0-bp4.bare
./bare infere model-Q8_0-bp4.bare "Hello"
```

File sizes for Llama 3.2 3B:

| Format | Bits per weight | Size | Choose it for |
|---|---:|---:|---|
| `--b8` | 8.5 | 3.19 GiB | Reference quality |
| `--b6` | 6.5 | 2.53 GiB | Quality close to 8 bits |
| `--bp4` | 4.5 | 1.87 GiB | Most uses |
| `--vq3` | 3.5 | 1.55 GiB | The best quality at 3.5 bits |
| `--vq2m` | about 3.1 | 1.45 GiB | Tight memory |

</details>

<details>
<summary>The speed of a converted file</summary>

Qwen3.5 4B, the Q4_0 GGUF file against the B4 file that `bare convert` makes from it, `--cpu --temp 0 -n 100`, mean of 2 runs each:

| | Q4_0 GGUF | B4 `.bare` | Change |
|---|---:|---:|---:|
| Read per token | 2.32 GB | 2.28 GB | −1.7 % |
| Memory bandwidth reached | 73 GB/s | 80.5 GB/s | +10.3 % |
| Speed | 31.4 tokens/s | 35.45 tokens/s | +12.9 % |
| Spread of the speed, range over mean | 10.8 % | 1.4 % | −87 % |

</details>

Fewer bits mean a smaller file, less memory and usually more speed, at some cost in quality.

- Start from the most precise file you have. Adding bits later does not bring the lost precision back.
- Only the matrices of the layers change, and 16-bit embeddings, which get 8 bits. The rest is copied as it is.
- An existing file is never overwritten.
- A BP4 file can also run with fewer bits, without a new conversion: add `--bp4 3`, `mix`, `mix2` or `2` to `infere`.
- A GGUF file that already has the size you want runs directly. From Q4_0, `convert` gave 13 % more speed at the same size; from Q4_K it gave none.

`bare convert --more-documentation` prints the full `.bare` v3 binary specification and tile layouts, and `bare help formats` lists the quick format table. The [reference](docs/reference.md) covers the modes, PyTorch and MLX models, the source code and the tests.

<p><br><img src="assets/readme/separator-7.svg" alt="" width="100%"></p>

### License

The source is public, but this is not open source. You may read it, build it and run it unmodified, for personal and non-commercial use. Everything else needs a written permission: see [LICENSE](LICENSE). Some parts come from other projects and keep their own terms: see [THIRD_PARTY.md](THIRD_PARTY.md).
