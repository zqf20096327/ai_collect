# ⚡ Awesome-Machine-Learning-Acceleration-On-Apple-Silicon

<p align="center">
  <img src="./assets/banner.svg" alt="Awesome Machine Learning Acceleration On Apple Silicon Banner" width="100%" />
</p>

<p align="center">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <a href="https://github.com/ishandutta2007/Awesome-Machine-Learning-Acceleration-On-Apple-Silicon/stargazers"><img src="https://img.shields.io/github/stars/ishandutta2007/Awesome-Machine-Learning-Acceleration-On-Apple-Silicon?style=social&color=white" alt="GitHub_Stars" /></a>
  <a href="https://github.com/ishandutta2007/Awesome-Machine-Learning-Acceleration-On-Apple-Silicon/network/members"><img src="https://img.shields.io/github/forks/ishandutta2007/Awesome-Machine-Learning-Acceleration-On-Apple-Silicon?style=social&color=white" alt="GitHub Forks" /></a>
  <a href="https://github.com/ishandutta2007/Awesome-Machine-Learning-Acceleration-On-Apple-Silicon/blob/main/LICENSE"><img src="https://img.shields.io/badge/License-MIT-green.svg?style=flat-square" alt="License: MIT" /></a>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

<p align="center">
  🚀 <strong>Top Machine Learning Acceleration On Apple Silicon (Open-Source &amp; Cloud)</strong> 🌟 Star if you like it! 🌟
</p>

<p align="center">
  <em>A comprehensive, SEO-optimized curated catalog of machine learning acceleration frameworks, Apple Silicon (M1/M2/M3/M4/M5) MLX &amp; Metal Performance Shaders (MPS) GPU libraries, Apple Neural Engine (ANE) compilers, local LLM inference engines, distributed Mac compute clusters, and multi-modal AI runtimes.</em>
</p>

---

## 📑 Table of Contents

- [🌐 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)
- [💼 SaaS & Hosted Cloud Platforms](#-saas--hosted-cloud-platforms)
- [🛠️ Open-Source Acceleration Frameworks & Tools](#️-open-source-acceleration-frameworks--tools)
  - [⚡ High-Speed LLM Inference Engines & Compilers](#-high-speed-llm-inference-engines--compilers)
  - [🧠 Core Apple Silicon ML Frameworks & Metal/ANE Accelerators](#-core-apple-silicon-ml-frameworks--metalane-accelerators)
  - [💻 Cross-Platform Local Model Runners & Desktop AI Studios](#-cross-platform-local-model-runners--desktop-ai-studios)
  - [🖥️ Distributed Mac Clustering & Multi-Device Compute](#️-distributed-mac-clustering--multi-device-compute)
  - [🎨 Multi-Modal AI, Fine-Tuning, Vision, Audio & Diffusion](#-multi-modal-ai-fine-tuning-vision-audio--diffusion)
- [⭐ Star History](#-star-history)
- [💖 Support & Sponsorship](#-support--sponsorship)
- [🤝 Contributing](#-contributing)
- [📜 License](#-license)

---

## 🌐 Sector Overview & Market Dynamics

The global AI inference market is projected to reach approximately **$117B–$132B in 2026**, advancing at a **15–18% CAGR toward $300B+ by 2030** as enterprise compute spending transitions decisively from training to production serving. The sector exhibits a distinct structural duality:
* **Infrastructure Layer (High Concentration):** Foundational silicon accelerators and hyperscale cloud infrastructure remain highly concentrated among market giants (Apple, NVIDIA, Google, AWS, Microsoft).
* **Application & Edge Layer (Moderate-to-High Fragmentation):** Local runtime engines, desktop AI interfaces, on-device compilers, and peer-to-peer Mac clusters are actively fragmented across dynamic open-source teams, independent developers, and specialized boutique hosting providers.

---

## 💼 SaaS & Hosted Cloud Platforms

Commercial, cloud-hosted inference platforms, proprietary desktop wrappers, and managed Apple Silicon infrastructure. Sorted in descending order by company valuation / revenue.

| Platform | Company Size (Valuation / Revenue) | Pricing (Starting Tier) | Free Tier Limits | Description |
| :--- | :--- | :--- | :--- | :--- |
| **[Apple Private Cloud Compute](https://apple.com)** | **$5.15T+ Market Cap** ($478.8B FY26 Revenue) | Included with Apple Hardware & Apple Intelligence | **Free lifetime inclusion** for supported Apple hardware (iPhone 15 Pro+, M-series Macs & iPads); requires eligible Apple device | Apple's proprietary stateless cloud AI infrastructure built on custom Apple Silicon data center servers for foundation model inference. |
| **[vLLM Cloud / Red Hat AI Inference Server](https://redhat.com)** | **$220B+ Market Cap (IBM Parent)** ($6.5B+ Red Hat Revenue) | **$0.05 / hour per GPU** (Pay-as-you-go Azure/Cloud Marketplace add-on) | **60-day free trial** for Red Hat Enterprise Linux / OpenShift AI software evaluations; self-hosted open-source core engine is 100% free under Apache 2.0 | Enterprise-hardened, high-throughput model serving platform utilizing vLLM and Neural Magic runtimes with production SLAs and multi-node scaling. |
| **[Scaleway Apple Silicon Cloud](https://scaleway.com)** | **$4.5B+ Valuation (Iliad Group)** ($10B+ Iliad Annual Revenue) | **€0.11 / hour (~€75 / month)** for Mac mini M1 (24-hour minimum allocation) | **No free trial for dedicated Apple Silicon hardware** (standard cloud trial promotions exclude bare-metal Mac hardware; minimum €2.64 24h charge) | Bare-metal Apple Silicon (M1/M2/M4) Mac mini cloud instances hosted in Tier III European data centers for continuous integration, MLX compilation, and model serving. |
| **[Ollama Cloud & Enterprise](https://ollama.com)** | **$88M Total Funding Raised** (~$500M+ Est. Valuation) | **$20 / month** (Ollama Cloud Pro tier) | **Free forever plan** for local execution on developer machines with unlimited open-weight models, model registry pulling, and local CLI/API serving | Managed cloud registry sync, hosted remote accelerator endpoints, and enterprise security compliance complementing the open-source Ollama runtime. |
| **[MacStadium](https://macstadium.com)** | **$68M Total Funding Raised** ($35M Est. Annual Revenue) | **$79 / month** for dedicated Apple Silicon Mac mini (month-to-month) | **No free tier or trial** on dedicated bare-metal Mac hardware; requires paid monthly lease with root access and unmetered 1Gbps uplink | Dedicated, enterprise-grade bare-metal Apple Silicon (Mac mini and Mac Studio) cloud hosting, virtualization (Orka), and remote GPU clusters. |
| **[LM Studio](https://lmstudio.ai)** | **$19.3M Total Funding Raised** ($4.5M Est. ARR) | **$20 / month** (Bionic+ tier with hosted open-source models) | **Free forever plan** for local model execution (llama.cpp/MLX), offline voice transcription, LM Link device pairing for up to 5 devices, and basic web lookups | Popular desktop workspace and developer runtime for discovering, downloading, and executing quantized GGUF and MLX models with an OpenAI-compatible endpoint. |
| **[Msty](https://msty.app)** | **Bootstrapped / Indie Private** (<$2M Est. ARR) | **$12.42 / month** ($149 / year billed annually for Msty Aurum / Studio) | **Free forever plan** with unlimited local offline model execution, local document chats/knowledge stacks, and Msty Nexus gateway with 1 managed machine | Local-first desktop AI workspace and gateway integrating local MLX/Ollama execution with multi-model side-by-side chats and privacy guardrails. |
| **[Backyard AI](https://backyard.ai)** | **Early-Stage Seed (Ahoy Labs)** (<$1M Est. ARR) | **$12 / month** (Standard Cloud tier prior to platform sunset) | **Free tier limited to 300 messages / week** with standard cloud models and 16,384-token context window (service officially shut down) | Hybrid desktop and cloud character roleplay platform optimized for local Apple Silicon execution with mobile device tethering. |

---

## 🛠️ Open-Source Acceleration Frameworks & Tools

Free and open-source software (FOSS) Apple Silicon array frameworks, Metal/ANE kernels, MLX inference servers, GGUF runtimes, and distributed Mac clustering systems. Each section is sorted by GitHub stargazers in descending order.

### ⚡ High-Speed LLM Inference Engines & Compilers

High-throughput, low-latency open-source inference servers and runtimes featuring custom Apple Metal shaders, FlashAttention, and unified memory optimizations.

* **[llama.cpp (Apple Metal Backend)](https://github.com/ggml-org/llama.cpp)** [![Stars](https://img.shields.io/github/stars/ggml-org/llama.cpp?style=social&color=white)](https://github.com/ggml-org/llama.cpp/stargazers) - Foundational LLM inference framework in C/C++ with hand-crafted Metal kernels, FlashAttention, GGUF quantization, and native macOS acceleration.
* **[vLLM (Apple Silicon Support)](https://github.com/vllm-project/vllm)** [![Stars](https://img.shields.io/github/stars/vllm-project/vllm?style=social&color=white)](https://github.com/vllm-project/vllm/stargazers) - High-throughput LLM serving engine featuring PagedAttention and continuous batching with community macOS CPU/Metal backends.
* **[SGLang](https://github.com/sgl-project/sglang)** [![Stars](https://img.shields.io/github/stars/sgl-project/sglang?style=social&color=white)](https://github.com/sgl-project/sglang/stargazers) - High-performance structured generation and LLM serving framework supporting RadixAttention prefix caching and local macOS execution.
* **[MLX-LM (Apple)](https://github.com/ml-explore/mlx-lm)** [![Stars](https://img.shields.io/github/stars/ml-explore/mlx-lm?style=social&color=white)](https://github.com/ml-explore/mlx-lm/stargazers) - Apple's official high-level Python library for downloading, quantizing (4-bit/8-bit), generating, and fine-tuning (LoRA) LLMs natively on Apple Silicon.
* **[Mistral.rs](https://github.com/EricLBuehler/mistral.rs)** [![Stars](https://img.shields.io/github/stars/EricLBuehler/mistral.rs?style=social&color=white)](https://github.com/EricLBuehler/mistral.rs/stargazers) - Fast multi-platform LLM inference engine implemented in Rust with first-class Apple Metal acceleration, In-Situ Quantization (ISQ), and vision support.
* **[Rapid-MLX (raullenchai)](https://github.com/raullenchai/rapid-mlx)** [![Stars](https://img.shields.io/github/stars/raullenchai/rapid-mlx?style=social&color=white)](https://github.com/raullenchai/rapid-mlx/stargazers) - Performance-tuned MLX acceleration toolkit engineered specifically for low-latency LLM generation on Apple Silicon GPUs.
* **[Anemll](https://github.com/Anemll/Anemll)** [![Stars](https://img.shields.io/github/stars/Anemll/Anemll?style=social&color=white)](https://github.com/Anemll/Anemll/stargazers) - Dedicated compiler and runner mapping open-weights large language models to execute entirely on the Apple Neural Engine (ANE) for ultra-low power consumption.
* **[vllm-mlx](https://github.com/waybarrios/vllm-mlx)** [![Stars](https://img.shields.io/github/stars/waybarrios/vllm-mlx?style=social&color=white)](https://github.com/waybarrios/vllm-mlx/stargazers) - High-throughput vLLM-compatible serving architecture redesigned from scratch for Apple MLX and macOS unified memory.
* **[Aphrodite Engine](https://github.com/PlayForm/Aphrodite)** [![Stars](https://img.shields.io/github/stars/PlayForm/Aphrodite?style=social&color=white)](https://github.com/PlayForm/Aphrodite/stargazers) - Open-source LLM serving engine built for high-concurrency throughput with cross-platform macOS and Metal acceleration.

---

### 🧠 Core Apple Silicon ML Frameworks & Metal/ANE Accelerators

Foundational deep learning and array libraries providing direct hardware acceleration across Apple Silicon unified memory, Metal GPUs, and the Neural Engine.

* **[PyTorch (MPS Backend)](https://github.com/pytorch/pytorch)** [![Stars](https://img.shields.io/github/stars/pytorch/pytorch?style=social&color=white)](https://github.com/pytorch/pytorch/stargazers) - Native PyTorch backend utilizing Apple's Metal Performance Shaders (MPS) for GPU-accelerated tensor operations on macOS.
* **[tinygrad](https://github.com/tinygrad/tinygrad)** [![Stars](https://img.shields.io/github/stars/tinygrad/tinygrad?style=social&color=white)](https://github.com/tinygrad/tinygrad/stargazers) - George Hotz's minimalist, hackable deep learning framework featuring native Apple Metal compute and AMX matrix coprocessor acceleration.
* **[Apple MLX](https://github.com/ml-explore/mlx)** [![Stars](https://img.shields.io/github/stars/ml-explore/mlx?style=social&color=white)](https://github.com/ml-explore/mlx/stargazers) - Apple's flagship open-source NumPy-like array framework crafted specifically for unified memory architectures and Metal hardware acceleration.
* **[Candle (Hugging Face)](https://github.com/huggingface/candle)** [![Stars](https://img.shields.io/github/stars/huggingface/candle?style=social&color=white)](https://github.com/huggingface/candle/stargazers) - Minimalist Rust machine learning framework with native Apple Metal kernels enabling zero-Python, serverless model inference.
* **[CoreMLTools (Apple)](https://github.com/apple/coremltools)** [![Stars](https://img.shields.io/github/stars/apple/coremltools?style=social&color=white)](https://github.com/apple/coremltools/stargazers) - Apple's official toolkit for converting PyTorch, TensorFlow, and JAX models into optimized Core ML models targeted for the Apple Neural Engine (ANE).
* **[MLX Swift](https://github.com/ml-explore/mlx-swift)** [![Stars](https://img.shields.io/github/stars/ml-explore/mlx-swift?style=social&color=white)](https://github.com/ml-explore/mlx-swift/stargazers) - Native Swift bindings for Apple MLX enabling full-performance on-device training and inference across macOS, iOS, iPadOS, and visionOS.
* **[MLX Data](https://github.com/ml-explore/mlx-data)** [![Stars](https://img.shields.io/github/stars/ml-explore/mlx-data?style=social&color=white)](https://github.com/ml-explore/mlx-data/stargazers) - Fast, parallel data loading and preprocessing library designed to feed tensors directly into MLX pipelines without Python GIL bottlenecks.
* **[MLX Graphs](https://github.com/mlx-graphs/mlx-graphs)** [![Stars](https://img.shields.io/github/stars/mlx-graphs/mlx-graphs?style=social&color=white)](https://github.com/mlx-graphs/mlx-graphs/stargazers) - Graph Neural Network (GNN) library built directly on Apple MLX for accelerated geometric deep learning on Mac GPUs.

---

### 💻 Cross-Platform Local Model Runners & Desktop AI Studios

Open-source desktop applications, local servers, and runtime environments providing one-click model deployment on Mac hardware.

* **[Ollama](https://github.com/ollama/ollama)** [![Stars](https://img.shields.io/github/stars/ollama/ollama?style=social&color=white)](https://github.com/ollama/ollama/stargazers) - Leading open-source local model runner and REST API server with automated Apple Metal GPU offloading and seamless model pulling.
* **[LocalAI](https://github.com/mudler/LocalAI)** [![Stars](https://img.shields.io/github/stars/mudler/LocalAI?style=social&color=white)](https://github.com/mudler/LocalAI/stargazers) - Self-hosted, drop-in replacement REST API for OpenAI specifications supporting Metal-accelerated LLMs, audio transcription, and image synthesis.
* **[Jan (Jan.ai)](https://github.com/janhq/jan)** [![Stars](https://img.shields.io/github/stars/janhq/jan?style=social&color=white)](https://github.com/janhq/jan/stargazers) - Privacy-first, open-source ChatGPT desktop alternative running local models on Apple Silicon via llama.cpp and MLX with a built-in API server.
* **[llamafile (Mozilla Ocho)](https://github.com/Mozilla-Ocho/llamafile)** [![Stars](https://img.shields.io/github/stars/Mozilla-Ocho/llamafile?style=social&color=white)](https://github.com/Mozilla-Ocho/llamafile/stargazers) - Single-file executable architecture that packages LLM weights with llama.cpp and Cosmopolitan Libc for instant zero-install Metal inference.
* **[KoboldCpp](https://github.com/LostRuins/koboldcpp)** [![Stars](https://img.shields.io/github/stars/LostRuins/koboldcpp?style=social&color=white)](https://github.com/LostRuins/koboldcpp/stargazers) - Easy-to-use, single-binary llama.cpp distribution with integrated web GUI, text generation tools, and native Apple Silicon GPU offloading.

---

### 🖥️ Distributed Mac Clustering & Multi-Device Compute

Open-source clustering tools and RPC frameworks that aggregate multiple Apple Silicon devices into coordinated distributed supercomputers.

* **[Exo](https://github.com/exo-explore/exo)** [![Stars](https://img.shields.io/github/stars/exo-explore/exo?style=social&color=white)](https://github.com/exo-explore/exo/stargazers) - Distributed peer-to-peer AI cluster framework pooling unified memory across Macs, iPhones, and iPads to run 70B+ parameter models via MLX and tinygrad.
* **[MLX Examples (Distributed Training & Inference)](https://github.com/ml-explore/mlx-examples)** [![Stars](https://img.shields.io/github/stars/ml-explore/mlx-examples?style=social&color=white)](https://github.com/ml-explore/mlx-examples/stargazers) - Apple's official repository demonstrating distributed tensor and pipeline parallelism across Mac Studios over Thunderbolt 4/5 high-bandwidth links.
* **[llama.cpp RPC Server](https://github.com/ggml-org/llama.cpp)** [![Stars](https://img.shields.io/github/stars/ggml-org/llama.cpp?style=social&color=white)](https://github.com/ggml-org/llama.cpp/stargazers) - Native Remote Procedure Call (RPC) layer allowing a host Mac to distribute model tensor shards across multiple Apple Silicon nodes over local networks.

---

### 🎨 Multi-Modal AI, Fine-Tuning, Vision, Audio & Diffusion

Specialized Apple Silicon open-source repositories for computer vision, speech transcription, text-to-speech, LoRA fine-tuning, and image generation.

* **[whisper.cpp](https://github.com/ggml-org/whisper.cpp)** [![Stars](https://img.shields.io/github/stars/ggml-org/whisper.cpp?style=social&color=white)](https://github.com/ggml-org/whisper.cpp/stargazers) - High-performance C/C++ port of OpenAI's Whisper model featuring direct Apple Neural Engine (ANE) and Metal acceleration.
* **[Axolotl](https://github.com/axolotl-ai-cloud/axolotl)** [![Stars](https://img.shields.io/github/stars/axolotl-ai-cloud/axolotl?style=social&color=white)](https://github.com/axolotl-ai-cloud/axolotl/stargazers) - Modern LLM fine-tuning framework supporting Apple Silicon Mac training via PyTorch MPS and Apple unified memory.
* **[InternVL](https://github.com/OpenGVLab/InternVL)** [![Stars](https://img.shields.io/github/stars/OpenGVLab/InternVL?style=social&color=white)](https://github.com/OpenGVLab/InternVL/stargazers) - Leading open-source multimodal large language model with community support for MLX and Mac deployment.
* **[MLX-Audio](https://github.com/Blaizzy/mlx-audio)** [![Stars](https://img.shields.io/github/stars/Blaizzy/mlx-audio?style=social&color=white)](https://github.com/Blaizzy/mlx-audio/stargazers) - Accelerated speech-to-text (STT) and text-to-speech (TTS) framework built natively for Apple MLX (ChatTTS, CosyVoice, Whisper).
* **[WhisperKit (Argmax)](https://github.com/argmaxinc/WhisperKit)** [![Stars](https://img.shields.io/github/stars/argmaxinc/WhisperKit?style=social&color=white)](https://github.com/argmaxinc/WhisperKit/stargazers) - Production Swift framework pairing Whisper with Core ML to achieve extreme on-device transcription speeds on the Apple Neural Engine.
* **[MLX-VLM](https://github.com/Blaizzy/mlx-vlm)** [![Stars](https://img.shields.io/github/stars/Blaizzy/mlx-vlm?style=social&color=white)](https://github.com/Blaizzy/mlx-vlm/stargazers) - Open-source MLX implementation for running modern Vision-Language Models (Qwen2.5-VL, Gemma-3, Llama-3.2-Vision, Pixtral) locally on Mac.
* **[mflux (FLUX on MLX)](https://github.com/filipstrand/mflux)** [![Stars](https://img.shields.io/github/stars/filipstrand/mflux?style=social&color=white)](https://github.com/filipstrand/mflux/stargazers) - Pure-MLX implementation of Black Forest Labs' FLUX.1 image generation architecture optimized for high-resolution rendering within Apple unified RAM.
* **[DiffusionKit (Argmax)](https://github.com/argmaxinc/DiffusionKit)** [![Stars](https://img.shields.io/github/stars/argmaxinc/DiffusionKit?style=social&color=white)](https://github.com/argmaxinc/DiffusionKit/stargazers) - High-efficiency Swift and Python framework running Stable Diffusion 3 and FLUX architectures natively on Apple Silicon via Core ML and MLX.

---

## 📈 Star History

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Machine-Learning-Acceleration-On-Apple-Silicon&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Machine-Learning-Acceleration-On-Apple-Silicon&type=date&legend=top-left)

---

## 💖 Support & Sponsorship

Thank you for exploring this curated repository! If you find this resource helpful for accelerating your machine learning workloads on Apple Silicon:

- ⭐ **Star this repository** to help others discover it.
- 🍴 **Fork the repo** to contribute or customize your local collection.
- 📢 **Share with colleagues & community** across Discord, X, and Reddit.
- ☕ **Support future development:** If this project saved you time or compute costs, you can buy me a coffee by visiting the [GitHub Sponsor Dashboard](https://github.com/sponsors/ishandutta2007).

---

## 🤝 Contributing

Contributions are warmly welcomed! If you know of an awesome Apple Silicon ML acceleration library, MLX utility, Metal shader, or cluster framework:

1. 🍴 Fork the repository.
2. 🌿 Create a descriptive feature branch (`git checkout -b add-my-framework`).
3. 📝 Add your framework under the appropriate category with Stars_Badges and a clear description.
4. 🚀 Open a Pull Request.

---

## 📜 License

This project is licensed under the [MIT License](LICENSE).
