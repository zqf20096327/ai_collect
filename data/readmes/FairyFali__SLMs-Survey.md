# SLMs Survey

[![Awesome](https://awesome.re/badge.svg)](https://awesome.re) ![](https://img.shields.io/badge/PaperNumber-675-brightgreen) ![](https://img.shields.io/badge/PRs-Welcome-red)


## A Comprehensive Survey of Small Language Models: Technology, On-Device Applications, Efficiency, Enhancements for LLMs, and Trustworthiness
This repo includes the papers discussed in our comprehensive survey paper on small language models.    
:book: Read the full paper here: [Paper Link](https://arxiv.org/abs/2411.03350)

## News
* **2025/10/14**: Our extended survey on SLM-LLM collaboration is released on arXiv [[Link](https://www.arxiv.org/abs/2510.13890)]
* **2025/10/11**: Gave a talk at the NLP Reading Group@PSU.
* **2025/08/24**: Our survey paper has been accepted for publication in the ACM TIST. 
* **2025/08/02**: Organized a SLM Tutorial [[Link](https://fairyfali.github.io/kdd2025-tutorial/)]
* **2025/05/06**: Our tutorial on SLMs has been accepted at KDD 2025 [[Website]](https://fairyfali.github.io/kdd2025-tutorial/).
* **2025/04/27**: Gave a talk at the [WWW Workshop on LLMs for E-Commerce](https://llm4ecommerce.github.io/).
* **2025/01/17**: Presented a talk at Amazon [[Slides]](https://fairyfali.github.io/files/SLMs_Survey_Slides.pdf).
* **2024/12/28**: The second version of our SLM survey is now available on arXiv.
* **2024/11/04**: Released the first version of our comprehensive SLM survey on arXiv.


## Reference
If our survey is useful for your research, please kindly cite our [survey paper](https://dl.acm.org/doi/abs/10.1145/3768165) and [tutorial paper](https://dl.acm.org/doi/abs/10.1145/3711896.3736563):
```
@article{wang2024comprehensive,
author = {Wang, Fali and Zhang, Zhiwei and Zhang, Xianren and Wu, Zongyu and Mo, TzuHao and Lu, Qiuhao and Wang, Wanjing and Li, Rui and Xu, Junjie and Tang, Xianfeng and He, Qi and Ma, Yao and Huang, Ming and Wang, Suhang},
title = {A Comprehensive Survey of Small Language Models in the Era of Large Language Models: Techniques, Enhancements, Applications, Collaboration with LLMs, and Trustworthiness},
year = {2025},
publisher = {Association for Computing Machinery},
address = {New York, NY, USA},
issn = {2157-6904},
url = {https://doi.org/10.1145/3768165},
doi = {10.1145/3768165},
note = {Just Accepted},
journal = {ACM Trans. Intell. Syst. Technol.},
month = sep,
keywords = {Small Language Models, On-Device LLMs, Domain-specific Models, Trustworthiness}
}
```
```
@inproceedings{wang2025slmtutorial,
author = {Wang, Fali and Lin, Minhua and Ma, Yao and Liu, Hui and He, Qi and Tang, Xianfeng and Tang, Jiliang and Pei, Jian and Wang, Suhang},
title = {A Survey on Small Language Models in the Era of Large Language Models: Architecture, Capabilities, and Trustworthiness},
year = {2025},
isbn = {9798400714542},
publisher = {Association for Computing Machinery},
address = {New York, NY, USA},
url = {https://doi.org/10.1145/3711896.3736563},
doi = {10.1145/3711896.3736563},
booktitle = {Proceedings of the 31st ACM SIGKDD Conference on Knowledge Discovery and Data Mining V.2},
pages = {6173–6183},
numpages = {11},
keywords = {small language models, trustworthiness, weak-to-strong},
location = {Toronto ON, Canada},
series = {KDD '25}
}
```
```
@misc{wang2025surveycollaboratingsmalllarge,
      title={A Survey on Collaborating Small and Large Language Models for Performance, Cost-effectiveness, Cloud-edge Privacy, and Trustworthiness}, 
      author={Fali Wang and Jihai Chen and Shuhua Yang and Ali Al-Lawati and Linli Tang and Hui Liu and Suhang Wang},
      year={2025},
      eprint={2510.13890},
      archivePrefix={arXiv},
      primaryClass={cs.CL},
      url={https://arxiv.org/abs/2510.13890}, 
}
```

## Overview of SLMs
![Overview of Small Language Models](images/overview_structure.png)

## Timeline of SLMs
![Timeline of Small Language Models](images/overview_of_small_language_models.PNG)

## SLMs Paper List
### Existing SLMs


| Model | #Params | Date | Paradigm | Domain | Code | HF Model | Paper/Blog |
| ---- | ---- | ---- | ---- | ---- | ---- | ---- |---- |
| Aion 1.0 | 2.3B | 2026.11 | Pre-train | Generic | [Github](https://github.com/microsoft/Aion-Instruct-Preview-Sample) | [HF](https://huggingface.co/microsoft/Aion-1.0-Instruct-2.3B) | [Model Card](https://huggingface.co/microsoft/Aion-1.0-Instruct-2.3B) |
| Granite 4.2 | 3B; 8B; 30B | 2026.8 | Pre-train | Generic | [Github](https://github.com/ibm-granite/granite-4.2-language-models) | [HF](https://huggingface.co/ibm-granite/granite-4.2-3b) | [Blog](https://huggingface.co/blog/ibm-granite/granite-4-2) |
| MiniCPM5 | 1B; 2B; 15B | 2026.5 | Pre-train | Generic | [Github](https://github.com/OpenBMB/MiniCPM) | [HF](https://huggingface.co/openbmb/MiniCPM5-2B) | [Model Card](https://huggingface.co/openbmb/MiniCPM5-2B) |
| Gemma 4 | E2B; E4B; 12B; 26B; 31B | 2026.4 | Pre-train | Generic |  | [HF](https://huggingface.co/google/gemma-4-E4B-it) | [Paper](https://arxiv.org/abs/2607.02770) |
| Granite 4.1 | 3B; 8B; 30B | 2026.4 | Pre-train | Generic | [Github](https://github.com/ibm-granite/granite-4.1-language-models) | [HF](https://huggingface.co/ibm-granite/granite-4.1-3b) | [Blog](https://huggingface.co/blog/ibm-granite/granite-4-1) |
| Qwen 3.5 | 0.8B; 2B; 4B; 9B; 27B; 35B; 122B; 397B | 2026.3 | Pre-train | Generic |  | [HF](https://huggingface.co/Qwen/Qwen3.5-4B) | [Blog](https://qwen.ai/blog?id=qwen3.5) |
| LFM2.5 | 230M; 350M; 1.2B; 2.6B; 8B | 2026.1 | Pre-train | Generic |  | [HF](https://huggingface.co/LiquidAI/LFM2.5-1.2B-Instruct) | [Blog](https://www.liquid.ai/blog/introducing-lfm2-5-the-next-generation-of-on-device-ai) |
| Falcon-H1-Tiny | 90M; 100M; 0.6B | 2026.1 | Pre-train | Generic |  | [HF](https://huggingface.co/tiiuae/Falcon-H1-Tiny-90M-Instruct) | [Blog](https://huggingface.co/spaces/tiiuae/tiny-h1-blogpost) |
| Ministral 3 | 3B; 8B; 14B | 2025.12 | Pre-train | Generic |  | [HF](https://huggingface.co/mistralai/Ministral-3-3B-Instruct-2512) | [Paper](https://arxiv.org/abs/2601.08584) |
| Nemotron 3 Nano | 4B; 30B | 2025.12 | Pre-train | Generic |  | [HF](https://huggingface.co/nvidia/NVIDIA-Nemotron-3-Nano-4B-BF16) | [Paper](https://arxiv.org/abs/2512.20848) |
| FunctionGemma | 270M | 2025.12 | Fine-tuning | Function calling |  | [HF](https://huggingface.co/google/functiongemma-270m-it) | [Blog](https://blog.google/technology/developers/functiongemma/) |
| Nemotron-Flash | 1B; 3B | 2025.11 | Pre-train | Generic |  | [HF](https://huggingface.co/nvidia/Nemotron-Flash-3B) | [Paper](https://arxiv.org/abs/2511.18890) |
| Olmo 3 | 7B; 32B | 2025.11 | Pre-train | Generic | [Github](https://github.com/allenai/OLMo-core) | [HF](https://huggingface.co/allenai/Olmo-3-7B-Think) | [Paper](https://arxiv.org/abs/2512.13961) |
| Granite 4.0 | 350M; 1B; 3B; 7B; 32B | 2025.10 | Pre-train | Generic | [Github](https://github.com/ibm-granite/granite-4.0-language-models) | [HF](https://huggingface.co/ibm-granite/granite-4.0-micro) | [Blog](https://www.ibm.com/new/announcements/ibm-granite-4-0-hyper-efficient-high-performance-hybrid-models) |
| MobileLLM-Pro | 1B | 2025.10 | Pre-train | Generic |  | [HF](https://huggingface.co/facebook/MobileLLM-Pro) | [Paper](https://arxiv.org/abs/2511.06719) |
| MobileLLM-R1 | 140M; 360M; 950M | 2025.9 | Pre-train | Generic | [Github](https://github.com/facebookresearch/MobileLLM-R1) | [HF](https://huggingface.co/facebook/MobileLLM-R1-950M) | [Paper](https://arxiv.org/abs/2509.24945) |
| Hunyuan | 0.5B; 1.8B; 4B; 7B | 2025.8 | Pre-train | Generic | [Github](https://github.com/Tencent-Hunyuan/Hunyuan-1.8B) | [HF](https://huggingface.co/tencent/Hunyuan-1.8B-Instruct) | [Model Card](https://huggingface.co/tencent/Hunyuan-1.8B-Instruct) |
| Nemotron Nano 2 | 9B; 12B | 2025.8 | Pre-train | Generic |  | [HF](https://huggingface.co/nvidia/NVIDIA-Nemotron-Nano-9B-v2) | [Paper](https://arxiv.org/abs/2508.14444) |
| SmolLM-3 | 3B | 2025.7 | Pre-train | Generic |  [Github](https://github.com/huggingface/smollm) | [HF](https://huggingface.co/HuggingFaceTB/SmolLM3-3B-Base) | [Blog](https://huggingface.co/blog/smollm3) |
| LFM2 | 350M; 700M; 1.2B; 2.6B; 8B | 2025.7 | Pre-train | Generic |  | [HF](https://huggingface.co/LiquidAI/LFM2-1.2B) | [Blog](https://www.liquid.ai/blog/liquid-foundation-models-v2-our-second-series-of-generative-ai-models) |
| Phi-4-Mini-Flash-Reasoning | 3.8B | 2025.7 | Pre-train | Math reasoning | [Github](https://github.com/microsoft/ArchScale) | [HF](https://huggingface.co/microsoft/Phi-4-mini-flash-reasoning) | [Paper](https://arxiv.org/abs/2507.06607) |
| EXAONE 4.0 | 1.2B; 32B | 2025.7 | Pre-train | Generic | [Github](https://github.com/LG-AI-EXAONE/EXAONE-4.0) | [HF](https://huggingface.co/LGAI-EXAONE/EXAONE-4.0-1.2B) | [Paper](https://arxiv.org/abs/2507.11407) |
| MiniCPM4 | 0.5B; 8B | 2025.6 | Pre-train | Generic | [Github](https://github.com/OpenBMB/MiniCPM) | [HF](https://huggingface.co/openbmb/MiniCPM4-8B) | [Paper](https://arxiv.org/abs/2506.07900) |
| Gemma 3n | E2B; E4B | 2025.6 | Pre-train | Generic |  | [HF](https://huggingface.co/google/gemma-3n-E4B-it) | [Blog](https://developers.googleblog.com/en/introducing-gemma-3n-developer-guide/) |
| Falcon-H1 | 0.5B; 1.5B; 3B; 7B; 34B | 2025.5 | Pre-train | Generic | [Github](https://github.com/tiiuae/Falcon-H1) | [HF](https://huggingface.co/tiiuae/Falcon-H1-1.5B-Base) | [Paper](https://arxiv.org/abs/2507.22448) |
| BitNet b1.58 2B4T | 2B | 2025.4 | Pre-train | Generic | [Github](https://github.com/microsoft/BitNet) | [HF](https://huggingface.co/microsoft/bitnet-b1.58-2B-4T) | [Paper](https://arxiv.org/abs/2504.12285) |
| Qwen 3 | 0.6B; 1.7B; 4B; 8B; 14B; 30B; 32B; 235B | 2025.4 | Pre-train | Generic | [Github](https://github.com/QwenLM/Qwen3) | [HF](https://huggingface.co/Qwen/Qwen3-0.6B) | [Paper](https://arxiv.org/abs/2505.09388) |
| Phi-4-Mini-Reasoning | 3.8B | 2025.4 | Fine-tuning | Math reasoning |  | [HF](https://huggingface.co/microsoft/Phi-4-mini-reasoning) | [Paper](https://arxiv.org/abs/2504.21233) |
| Phi-4-Mini | 3.8B | 2025.3 | Pre-train | Generic |   | [HF](https://huggingface.co/microsoft/Phi-4-mini-instruct) | [Paper](https://arxiv.org/abs/2503.01743) |
| Gemma 3 | 270M; 1B; 4B; 12B; 27B | 2025.3 | Pre-train | Generic |  | [HF](https://huggingface.co/google/gemma-3-1b-it) | [Paper](https://arxiv.org/abs/2503.19786) |
| SmolLM-2 | 135M, 360M, 1.7B | 2025.2 | Pre-train | Generic |  [Github](https://github.com/huggingface/smollm) | [HF](https://huggingface.co/HuggingFaceTB/SmolLM2-1.7B-Instruct) | [Paper](https://arxiv.org/abs/2502.02737) |
| DeepSeek-R1-Distill | 1.5B; 7B; 8B; 14B; 32B; 70B | 2025.1 | Distillation | Generic | [Github](https://github.com/deepseek-ai/DeepSeek-R1) | [HF](https://huggingface.co/deepseek-ai/DeepSeek-R1-Distill-Qwen-1.5B) | [Paper](https://arxiv.org/abs/2501.12948) |
| Falcon 3 | 1B; 3B; 7B; 10B | 2024.12 | Pre-train | Generic |  | [HF](https://huggingface.co/tiiuae/Falcon3-7B-Base) | [Blog](https://huggingface.co/blog/falcon3) |
| Phi-4 | 14B | 2024.12 | Pre-train | Generic |  | [HF](https://huggingface.co/microsoft/phi-4) | [Paper](https://arxiv.org/abs/2412.08905) |
| EXAONE 3.5 | 2.4B; 7.8B; 32B | 2024.12 | Pre-train | Generic | [Github](https://github.com/LG-AI-EXAONE/EXAONE-3.5) | [HF](https://huggingface.co/LGAI-EXAONE/EXAONE-3.5-2.4B-Instruct) | [Paper](https://arxiv.org/abs/2412.04862) |
| PhoneLM | 0.5B; 1.5B | 2024.11 | Pre-train | Generic | [Github](https://github.com/UbiquitousLearning/PhoneLM)  | [HF](https://huggingface.co/mllmTeam/PhoneLM-0.5B) | [Paper](https://arxiv.org/abs/2411.05046) |
| LLM-Neo | 1B | 2024.11 | Continous Training | Generic | | [HF](https://huggingface.co/yang31210999/Llama-3.2-1B-Instruct-Neo-BAAI-10k) | [Paper](https://arxiv.org/pdf/2411.06839) |
| Hymba | 150M; 350M; 1.5B | 2024.11 | Pre-train | Generic | [Github](https://github.com/NVlabs/hymba) | [HF](https://huggingface.co/nvidia/Hymba-1.5B-Base) | [Paper](https://arxiv.org/abs/2411.13676) |
| OLMo 2 | 1B; 7B; 13B; 32B | 2024.11 | Pre-train | Generic | [Github](https://github.com/allenai/OLMo) | [HF](https://huggingface.co/allenai/OLMo-2-1124-7B) | [Paper](https://arxiv.org/abs/2501.00656) |
| Granite 3.0 | 2B; 8B | 2024.10 | Pre-train | Generic | [Github](https://github.com/ibm-granite/granite-3.0-language-models) | [HF](https://huggingface.co/ibm-granite/granite-3.0-2b-instruct) | [Blog](https://www.ibm.com/new/announcements/ibm-granite-3-0-open-state-of-the-art-enterprise-models) |
| Ministral | 3B; 8B | 2024.10 | Pre-train | Generic |  | [HF](https://huggingface.co/mistralai/Ministral-8B-Instruct-2410) | [Blog](https://mistral.ai/news/ministraux) |
| Llama 3.2 | 1B; 3B | 2024.9 | Pre-train | Generic | [Github](https://github.com/meta-llama/llama-models)  | [HF](https://huggingface.co/collections/meta-llama/llama-32-66f448ffc8c32f949b04c8cf) | [Blog](https://ai.meta.com/blog/llama-3-2-connect-2024-vision-edge-mobile-devices/) |
| Qwen 2.5 | 0.5B; 1.5B; 3B; 7B; 14B; 32B; 72B | 2024.9 | Pre-train | Generic | [Github](https://github.com/QwenLM/Qwen) | [HF](https://huggingface.co/Qwen) | [Paper](https://arxiv.org/abs/2407.10671) |
| Gemma 2 | 2B; 9B; 27B | 2024.7 | Pre-train | Generic | | [HF](https://huggingface.co/collections/google/gemma-2-release-667d6600fd5220e7b967f315) | [Paper](https://arxiv.org/abs/2408.00118) |
| SmolLM | 135M; 360M; 1.7B | 2024.7 | Pre-train | Generic | [Github](https://github.com/huggingface/smollm) | [HF](https://huggingface.co/collections/HuggingFaceTB/smollm-6695016cad7167254ce15966) | [Blog](https://huggingface.co/blog/smollm) |
| H2O-Danube3 | 500M; 4B | 2024.7 | Pre-train | Generic | | [HF](https://huggingface.co/collections/h2oai/h2o-danube3-6687a993641452457854c609) | [Paper](https://arxiv.org/abs/2407.09276) |
| MINITRON | 4B; 8B; 15B | 2024.7 | Pruning and Distillation | Generic | [Github](https://github.com/NVlabs/Minitron)  | [HF](https://huggingface.co/nvidia/Llama-3.1-Minitron-4B-Width-Base)| [Paper](https://arxiv.org/abs/2407.14679) |
| MiniMix | 7B | 2024.7 | Pre-train | Generic | [Github](https://github.com/GeneZC/MiniMA)  | [HF](https://huggingface.co/GeneZC/MiniMix-2_4x3B)| [Paper](https://arxiv.org/abs/2311.07052) |
| Zamba2 | 1.2B; 2.7B; 7.4B | 2024.7 | Pre-train | Generic | [Github](https://github.com/Zyphra/Zamba2) | [HF](https://huggingface.co/Zyphra/Zamba2-2.7B) | [Paper](https://arxiv.org/abs/2411.15242) |
| Qwen 2 | 0.5B; 1.5B; 7B; 57B; 72B | 2024.6 | Pre-train | Generic | [Github](https://github.com/QwenLM/Qwen) | [HF](https://huggingface.co/Qwen) | [Paper](https://arxiv.org/abs/2407.10671) |
| Fox-1 | 1.6B | 2024.6 | Pre-train | Generic | | [HF](https://huggingface.co/tensoropera/Fox-1-1.6B) | [Blog](https://blog.tensoropera.ai/tensoropera-unveils-fox-foundation-model-a-pioneering-open-source-slm-leading-the-way-against-tech-giants/) |
| Rene | 1.3B | 2024.5 | Pre-train | Generic | | [HF](https://huggingface.co/cartesia-ai/Rene-v0.1-1.3b-pytorch) | [Paper](https://cartesia.ai/blog/on-device) |
| MiniCPM | 1.2B; 2.4B | 2024.4 | Pre-train | Generic | [Github](https://github.com/OpenBMB/MiniCPM-V) | [HF](https://huggingface.co/collections/openbmb/minicpm-65d48bf958302b9fd25b698f) | [Paper](https://arxiv.org/abs/2404.06395) |
| Phi-3 | 3.8B; 7B; 14B | 2024.4 | Pre-train | Generic | | [HF](https://huggingface.co/collections/microsoft/phi-3-6626e15e9585a200d2d761e3) | [Paper](https://arxiv.org/abs/2404.14219) |
| Phi-3.5 | 3.8B; 4.2B; 6.6B | 2024.4 | Pre-train | Generic | | [HF](https://huggingface.co/collections/microsoft/phi-3-6626e15e9585a200d2d761e3) | [Paper](https://arxiv.org/abs/2404.14219) |
| OpenELM | 270M; 450M; 1.1B; 3B | 2024.4 | Pre-train | Generic|  [Github](https://github.com/CarperAI/OpenELM) | [HF](https://huggingface.co/apple/OpenELM) | [Paper](https://openreview.net/forum?id=XNMbTkxroF) |
| Qwen 1.5 | 0.5B; 1.8B; 4B; 7B; 14B; 32B; 72B | 2024.2 | Pre-train | Generic | [Github](https://github.com/QwenLM/Qwen) | [HF](https://huggingface.co/Qwen) | [Paper](https://arxiv.org/abs/2309.16609) |
| Gemma | 2B; 7B | 2024.2 | Pre-train | Generic | | [HF](https://huggingface.co/collections/google/gemma-release-65d5efbccdbb8c4202ec078b) | [Paper](https://arxiv.org/abs/2403.08295) |
| OLMo | 1B; 7B | 2024.2 | Pre-train | Generic| [Github](https://github.com/allenai/OLMo)   | [HF](https://huggingface.co/collections/allenai/olmo-suite-65aeaae8fe5b6b2122b46778) | [Paper](https://arxiv.org/abs/2402.00838) |
| MobiLlama | 0.5B; 0.8B | 2024.2 | Pre-train | Generic | [Github](https://github.com/mbzuai-oryx/MobiLlama)  | [HF](https://huggingface.co/apple/OpenELM) | [Paper](URL) |
| MobileLLM | 125M; 350M | 2024.2 | Pre-train | Generic| [Github](https://github.com/facebookresearch/MobileLLM)  | [HF](https://huggingface.co/collections/facebook/mobilellm-6722be18cb86c20ebe113e95) | [Paper](https://arxiv.org/abs/2402.14905) |
| StableLM 2 | 1.6B | 2024.2 | Pre-train | Generic | [Github](https://github.com/Stability-AI/StableLM) | [HF](https://huggingface.co/stabilityai/stablelm-2-1_6b) | [Paper](https://arxiv.org/abs/2402.17834) |
| TinyLlama | 1B | 2024.1 | Pre-train | Generic| [Github](https://github.com/jzhang38/TinyLlama) | [HF](https://huggingface.co/TinyLlama) | [Paper](https://arxiv.org/abs/2401.02385) |
| Qwen 1 | 1.8B; 7B; 14B; 72B | 2023.12 | Pre-train | Generic | [Github](https://github.com/QwenLM/Qwen) | [HF](https://huggingface.co/Qwen) | [Paper](https://arxiv.org/abs/2309.16609) |
| Phi-2 | 2.7B | 2023.12 | Pre-train | Generic | | [HF](https://huggingface.co/microsoft/phi-2) | [Paper](https://www.microsoft.com/en-us/research/blog/phi-2-the-surprising-power-of-small-language-models/) |
| MiniMA-2 | 1B; 3B | 2023.12 | Pre-train | Generic | [Github](https://github.com/GeneZC/MiniMA)  | [HF](https://huggingface.co/GeneZC/MiniMA-2-3B)| [Paper](https://arxiv.org/abs/2311.07052) |
| MiniMA | 3B | 2023.11 | Pruning and Distillation | Generic | [Github](https://github.com/GeneZC/MiniMA)  | [HF](https://huggingface.co/GeneZC/MiniMA-3B)| [Paper](https://arxiv.org/abs/2311.07052) |
| Orca 2 | 7B | 2023.11 | Distillation | Generic | | [HF](https://huggingface.co/microsoft/Orca-2-7b) |[Paper](https://arxiv.org/abs/2311.11045) |
| Phi-1.5 | 1.3B | 2023.9 | Pre-train | Generic | | [HF](https://huggingface.co/microsoft/phi-1_5) | [Paper](https://arxiv.org/abs/2309.05463) |
| Phi-1 | 1.3B | 2023.6 | Pre-train | Coding | | [HF](https://huggingface.co/microsoft/phi-1) | [Paper](https://arxiv.org/abs/2306.11644) |
| StableLM | 3B; 7B | 2023.4 | Pre-train | Generic| [Github](https://github.com/Stability-AI/StableLM) | [HF](https://huggingface.co/stabilityai/stablelm-3b-4e1t) | [Paper](https://huggingface.co/stabilityai/stablelm-3b-4e1t) |
| Cerebras-GPT | 111M-13B | 2023.4 | Pre-train | Generic | | [HF](https://huggingface.co/collections/cerebras/cerebras-gpt-66c623297a2370b8e670e0a1) | [Paper](https://arxiv.org/abs/2304.03208) |
| Dolly-v2 | 3B; 7B; 12B | 2023.4 | Instruction tuning | Generic| [Github](https://github.com/databrickslabs/dolly#getting-started-with-response-generation) | [HF](https://huggingface.co/databricks/dolly-v1-6b) | [Blog](https://www.databricks.com/blog/2023/04/12/dolly-first-open-commercially-viable-instruction-tuned-llm) |
| LaMini-LM | 61M-7B | 2023.4 | Distillation | Generic| [Github](https://github.com/mbzuai-nlp/LaMini-LM) | [HF](https://huggingface.co/databricks/dolly-v1-6b) | [Blog](https://www.databricks.com/blog/2023/04/12/dolly-first-open-commercially-viable-instruction-tuned-llm) |
| Specialized FlanT5 | 250M; 760M; 3B | 2023.1 | Instruction Tuning | Generic (math) | [Github](https://github.com/google-research/t5x/blob/main/docs/models.md#flan-t5-checkpoints)  | - | [Paper](https://proceedings.mlr.press/v202/fu23d.html) |
| BLOOM, BLOOMZ | 560M; 1.1B; 1.7B; 3B; 7.1B; 176B | 2022.11 | Pre-train | Generic | | [HF](https://huggingface.co/bigscience) | [Paper](https://arxiv.org/abs/2211.05100) |
| Galactica | 125M; 1.3B; 6.7B | 2022.11 | Pre-train | Scientific | | [HF](https://huggingface.co/NuclearnAI/SPARK-mini-base) | [Paper](https://arxiv.org/abs/2211.09085) |
| FlanT5 | 80M; 250M; 780M; 3B | 2022.10 | Instruction Tuning | Generic | [Gihub](https://github.com/google-research/t5x/blob/main/docs/models.md#flan-t5-checkpoints) | [HF](https://huggingface.co/google/flan-t5-xxl) | [Paper](https://arxiv.org/abs/2210.11416) |
| OPT | 125M; 350M; 1.3B; 2.7B; 5.7B | 2022.5 | Pre-train | Generic | | [HF](https://huggingface.co/facebook/opt-350m) | [Paper](https://arxiv.org/abs/2205.01068) |
| XGLM | 1.7B; 2.9B; 7.5B | 2021.12 | Pre-train | Generic| [Github](https://github.com/facebookresearch/fairseq/tree/main/examples/xglm)  | [HF](https://huggingface.co/facebook/xglm-564M) | [Paper](https://aclanthology.org/2022.emnlp-main.616) |
| GPT-Neo | 125M; 350M; 1.3B; 2.7B | 2021.5 | Pre-train | Generic  | [Github](https://github.com/EleutherAI/gpt-neo/tree/master) |  | [Paper](https://zenodo.org/records/5297715) |
| Megatron-gpt2 | 355M; 2.5B; 8.3B | 2019.9  | Pre-train | Generic| [Github](https://github.com/NVIDIA/Megatron-LM)  |  | [Paper](https://arxiv.org/abs/1909.08053), [Blog](https://huggingface.co/docs/accelerate/en/usage_guides/megatron_lm) |
| T5 | 60M; 220M; 770M; 3B; 11B | 2019.9 | Pre-train | Generic | [Github](https://github.com/google-research/text-to-text-transfer-transformer)   | [HF](https://huggingface.co/google/t5-v1_1-base) | [Paper](https://arxiv.org/abs/1910.10683) |


<!--
## Table of Contents

- [SLM Survey](#slm-survey)
  - [Table of Contents](#table-of-contents)
  - [Overview of SLMs](#overview-of-slms)
  - [Timeline of SLMs](#timeline-of-slms)
  - [SLMs Paper List](#slms-paper-list)
    - [Existing SLMs](#existing-slms)
    - [Foundational Concepts in Building Language Models](#foundational-concepts-in-building-language-models)
    - [Advanced enhancement methods for SLM](#advanced-enhancement-methods-for-slm)
      - [Training from scratch](#training-from-scratch)
      - [Supervised fine-tuning](#supervised-fine-tuning)
      - [Data quality in KD](#data-quality-in-kd)
      - [Distillation for SLM](#distillation-for-slm)
      - [Quantization](#quantization)
      - [LLMs for SLM](#llms-for-slm)
    - [Task-specific SLM Applications](#task-specific-slm-applications)
      - [SLM in QA](#slm-in-qa)
      - [SLM in Coding](#slm-in-coding)
      - [SLM in Recommendation](#slm-in-recommendation)
      - [SLM in Web Search](#slm-in-web-search)
      - [SLM in Mobile-device](#slm-in-mobile-device)
    - [On-device Deployment Optimization Techniques](#on-device-deployment-optimization-techniques) 
      - [Memory Efficiency Optimization](#memory-efficiency-optimization)
      - [Runtime Efficiency Optimization](#runtime-efficiency-optimization)
-->
### SLM Architecture

1. Transformer: **Attention is all you need.** *Ashish Vaswani*. NeurIPS 2017. 
2. Mamba 1: **Mamba: Linear-time sequence modeling with selective state spaces.** *Albert Gu and Tri Dao*. COLM 2024.  [[Paper]](https://openreview.net/forum?id=tEYskw1VY2#discussion).
3. Mamba 2: **Transformers are SSMs: Generalized models and efficient algorithms through structured state space duality.** *Tri Dao and Albert Gu*. ICML 2024. [[Paper]](https://openreview.net/forum?id=ztn8FCR1td) [[Code]](https://github.com/state-spaces/mamba)
4. **Hymba: A Hybrid-head Architecture for Small Language Models.** *Xin Dong, Yonggan Fu, Shizhe Diao, Wonmin Byeon, Zijia Chen, Ameya Sunil Mahabaleshwarkar, Shih-Yang Liu, Matthijs Van Keirsbilck, Min-Hung Chen, Yoshi Suhara, Yingyan Lin, Jan Kautz, Pavlo Molchanov*. arXiv 2024.11. [[Paper]](https://arxiv.org/abs/2411.13676) [[HF]](https://huggingface.co/nvidia/Hymba-1.5B-Base)
5. **xLSTM: Extended Long Short-Term Memory.** *Maximilian Beck, Korbinian Pöppel, Markus Spanring, Andreas Auer, Oleksandra Prudnikova, Michael Kopp, Günter Klambauer, Johannes Brandstetter, Sepp Hochreiter*. arXiv 2024.12. [[Paper]](https://arxiv.org/abs/2405.04517) [[Code]](https://github.com/NX-AI/xlstm)
6. **RWKV: Reinventing RNNs for the Transformer Era** _Bo Peng, Eric Alcaide, Quentin Anthony, Alon Albalak, Samuel Arcadinho, Stella Biderman, Huanqi Cao, Xin Cheng, Michael Chung, Matteo Grella, Kranthi Kiran GV, Xuzheng He, Haowen Hou, Jiaju Lin, Przemyslaw Kazienko, Jan Kocon, Jiaming Kong, Bartlomiej Koptyra, Hayden Lau, Krishna Sri Ipsit Mantri, Ferdinand Mom, Atsushi Saito, Guangyu Song, Xiangru Tang, Bolun Wang, Johan S. Wind, Stanislaw Wozniak, Ruichong Zhang, Zhenyuan Zhang, Qihang Zhao, Peng Zhou, Qinghua Zhou, Jian Zhu, Rui-Jie Zhu_ [[Paper]](https://arxiv.org/abs/2305.13048) [[Code]](https://github.com/BlinkDL/RWKV-LM)
7. **Liquid: Language Models are Scalable and Unified Multi-modal Generators** _Junfeng Wu, Yi Jiang, Chuofan Ma, Yuliang Liu, Hengshuang Zhao, Zehuan Yuan, Song Bai, Xiang Bai_ [[Paper]](https://arxiv.org/abs/2412.04332) [[Code]](https://github.com/FoundationVision/Liquid)
8. **Mixture-of-Recursions: Learning Dynamic Recursive Depths for Adaptive Token-Level Computation** _Sangmin Bae, Yujin Kim, Reza Bayat, Sungnyun Kim, Jiyoun Ha, Tal Schuster, Adam Fisch, Hrayr Harutyunyan, Ziwei Ji, Aaron Courville, Se-Young Yun_ [[Paper]](https://arxiv.org/abs/2507.10524). arXiv 14 Jul 2025
9. **W-PCA Based Gradient-Free Proxy for Efficient Search of Lightweight Language Models.** *Shang Wang.* ICLR 2025. [[Paper]](https://openreview.net/forum?id=YkmbJSHjj7)
10. **Nemotron-Flash: Towards Latency-Optimal Hybrid Small Language Models.** *Yonggan Fu, Xin Dong, Shizhe Diao, Matthijs Van keirsbilck, Hanrong Ye, Wonmin Byeon, Yashaswi Karnati, Lucas Liebenwein, Maksim Khadkevich, Alexander Keller, Jan Kautz, Yingyan (Celine) Lin, Pavlo Molchanov.* NeurIPS 2025. [[Paper]](https://openreview.net/forum?id=KTDAbnFsQj)





### Enhancement for SLM

#### Training from scratch

1. <u>MobiLlama</u>: **"MobiLlama: Towards Accurate and Lightweight Fully Transparent GPT"**. *Omkar Thawakar, Ashmal Vayani, Salman Khan, Hisham Cholakal, Rao M. Anwer, Michael Felsberg, Tim Baldwin, Eric P. Xing, Fahad Shahbaz Khan.* arXiv 2024. [[Paper](https://arxiv.org/abs/2402.16840)] [[Github](https://github.com/mbzuai-oryx/MobiLlama)] [[HuggingFace](https://huggingface.co/collections/MBZUAI/mobillama-65dd4182d588c91e8230332e)]
2. <u>MobileLLM</u>: **"MobileLLM: Optimizing Sub-billion Parameter Language Models for On-Device Use Cases"**. *Zechun Liu, Changsheng Zhao, Forrest Iandola, Chen Lai, Yuandong Tian, Igor Fedorov, Yunyang Xiong, Ernie Chang, Yangyang Shi, Raghuraman Krishnamoorthi, Liangzhen Lai, Vikas Chandra* ICML 2024. [[Paper](https://arxiv.org/abs/2402.14905)] [[Github](https://github.com/facebookresearch/MobileLLM)] [[HuggingFace](https://huggingface.co/papers/2402.14905)]
3. **Rethinking optimization and architecture for tiny language models.** *Yehui Tang, Fangcheng Liu, Yunsheng Ni, Yuchuan Tian, Zheyuan Bai, Yi-Qi Hu, Sichao Liu, Shangling Jui, Kai Han, and Yunhe Wang.* ICML 2024. [[Paper]](https://openreview.net/forum?id=mHIEOZtDDF) [[Code]](https://github.com/YuchuanTian/RethinkTinyLM)
4. <u>MindLLM</u>: **"MindLLM: Pre-training Lightweight Large Language Model from Scratch, Evaluations and Domain Applications"**. *Yizhe Yang, Huashan Sun, Jiawei Li, Runheng Liu, Yinghao Li, Yuhang Liu, Heyan Huang, Yang Gao*. arXiv 2023. [[Paper](https://arxiv.org/abs/2310.15777)] [[HuggingFace](https://huggingface.co/bit-dny/MindLLM-1b3-chat-zh-v2.0)]
5. **EfficientLLM: Unified Pruning-Aware Pretraining for Auto-Designed Compact Language Models.** *Xingrun Xing, Zheng Liu, Shitao Xiao, Boyan Gao, Yiming Liang, Haokun Lin, Xianlin Zeng, Guoqi Li, Jiajun Zhang.* ACL 2026. [[Paper]](https://aclanthology.org/2026.acl-long.355/)
6. **MobileLLM-R1: Exploring the Limits of Sub-Billion Language Model Reasoners with Open Training Recipes.** *Changsheng Zhao, Ernie Chang, Zechun Liu, Chia-Jung Chang, Wei Wen, Chen Lai, Sheng Cao, Yuandong Tian, Raghuraman Krishnamoorthi, Yangyang Shi, Vikas Chandra.* ICLR 2026. [[Paper]](https://openreview.net/forum?id=GMlZt4fZSY)
7. **Dispersion Loss Counteracts Embedding Condensation and Improves Generalization in Small Language Models.** *Chen Liu, Xingzhi Sun, Xi Xiao, Alexandre Van Tassel, Ke Xu, Kristof Reimann, Danqi Liao, Mark Gerstein, Tianyang Wang, Xiao Wang, Smita Krishnaswamy.* ICML 2026. [[Paper]](https://openreview.net/forum?id=pd6A7jB5D6)
8. **On the Efficiency of Structured Pruning in Small Language Model Pretraining.** *Yixiao Li, Xianzhi Du, AJAY JAISWAL, Tao Lei, Tuo Zhao, Chong Wang, Jianyu Wang.* NeurIPS 2026. [[Paper]](https://openreview.net/forum?id=DMQt7OrYIm)


#### Supervised fine-tuning

1. **Direct preference optimization: Your language model is secretly a reward model.** *Rafael Rafailov, Archit Sharma, Eric Mitchell, Christopher D Manning, Stefano Ermon, and Chelsea Finn.* NeurIPS, 2024. [[Paper](https://arxiv.org/abs/2305.18290)] [[Code]](https://github.com/eric-mitchell/direct-preference-optimization)
2. **Enhancing chat language models by scaling high-quality instructional conversations.** *Ning Ding, Yulin Chen, Bokai Xu, Yujia Qin, Zhi Zheng, Shengding Hu, Zhiyuan Liu, Maosong Sun, and Bowen Zhou.* EMNLP 2023. [[Paper]](https://aclanthology.org/2023.emnlp-main.183/) [[Code]](https://github.com/thunlp/UltraChat)
3. **SlimOrca: An Open Dataset of GPT-4 Augmented FLAN Reasoning Traces, with Verification.** *Wing Lian, Guan Wang, Bleys Goodson, Eugene Pentland, Austin Cook, Chanvichet Vong, and "Teknium".* Huggingface, 2023. [[Data]](https://huggingface.co/datasets/Open-Orca/SlimOrca)
4. **Stanford Alpaca: An Instruction-following LLaMA model.** *Rohan Taori, Ishaan Gulrajani, Tianyi Zhang, Yann Dubois, Xuechen Li, Carlos Guestrin, Percy Liang, and Tatsunori B. Hashimoto.* GitHub, 2023. [[Blog](https://crfm.stanford.edu/2023/03/13/alpaca.html)] [[Github](https://github.com/tatsu-lab/stanford_alpaca)] [[HuggingFace](https://huggingface.co/tatsu-lab/alpaca-7b-wdiff)]
5. **OpenChat: Advancing Open-source Language Models with Mixed-Quality Data.** *Guan Wang, Sijie Cheng, Xianyuan Zhan, Xiangang Li, Sen Song, and Yang Liu.* ICLR, 2024. [[Paper]](https://openreview.net/forum?id=AOJyfhWYHf) [[Code]](https://github.com/imoneoi/openchat) [[HuggingFace]](https://huggingface.co/openchat)
6. **Training language models to follow instructions with human feedback.** *Long Ouyang, Jeffrey Wu, Xu Jiang, Diogo Almeida, Carroll Wainwright, Pamela Mishkin, Chong Zhang, Sandhini Agarwal, Katarina Slama, Alex Ray, John Schulman, Jacob Hilton, Fraser Kelton, Luke Miller, Maddie Simens, Amanda Askell, Peter Welinder, Paul F. Christiano, Jan Leike, Ryan Lowe.* NeurIPS, 2022. [[Paper]](https://proceedings.neurips.cc/paper_files/paper/2022/hash/b1efde53be364a73914f58805a001731-Abstract-Conference.html)
7. <u>RLHF</u>: **"Training language models to follow instructions with human feedback"**. *Long Ouyang, Jeff Wu, Xu Jiang, Diogo Almeida, Carroll L. Wainwright, Pamela Mishkin, Chong Zhang, Sandhini Agarwal, Katarina Slama, Alex Ray, John Schulman, Jacob Hilton, Fraser Kelton, Luke Miller, Maddie Simens, Amanda Askell, Peter Welinder, Paul Christiano, Jan Leike, Ryan Lowe.* 2022. [[Paper](https://arxiv.org/abs/2203.02155)]
8. <u>MobileBERT</u>: **"MobileBERT: a Compact Task-Agnostic BERT for Resource-Limited Devices"**. *Zhiqing Sun, Hongkun Yu, Xiaodan Song, Renjie Liu, Yiming Yang, Denny Zhou.* ACL 2020. [[Paper](https://arxiv.org/abs/2004.02984)] [[Github](https://github.com/google-research/google-research/tree/master/mobilebert)] [[HuggingFace](https://huggingface.co/docs/transformers/en/model_doc/mobilebert)]
9. **Language models are unsupervised multitask learners.** *Alec Radford, Jeffrey Wu, Rewon Child, David Luan, Dario Amodei, Ilya Sutskever.* OpenAI Blog, 2019. [[Paper]](https://insightcivic.s3.us-east-1.amazonaws.com/language-models.pdf)
10. **Small Pre-trained Language Models Can be Fine-tuned as Large Models via Over-Parameterization.** *Ze-Feng Gao, Kun Zhou, Peiyu Liu, Wayne Xin Zhao, Ji-Rong Wen.* ACL 2023. [[Paper]](https://aclanthology.org/2023.acl-long.212/)
11. **DialCoT Meets PPO: Decomposing and Exploring Reasoning Paths in Smaller Language Models.** *Chengcheng Han, Xiaowei Du, Che Zhang, Yixin Lian, Xiang Li, Ming Gao, Baoyuan Wang.* EMNLP 2023. [[Paper]](https://aclanthology.org/2023.emnlp-main.501/)
12. **From Complex to Simple: Unraveling the Cognitive Tree for Reasoning with Small Language Models.** *Yan Junbing, Chengyu Wang, Taolin Zhang, Xiaofeng He, Jun Huang, Wei Zhang.* EMNLP 2023 Findings. [[Paper]](https://aclanthology.org/2023.findings-emnlp.828/)
13. **ZARA: Improving Few-Shot Self-Rationalization for Small Language Models.** *Wei-Lin Chen, An-Zi Yen, Cheng-Kuang Wu, Hen-Hsen Huang, Hsin-Hsi Chen.* EMNLP 2023 Findings. [[Paper]](https://aclanthology.org/2023.findings-emnlp.310/)
14. **Learning Together to Perform Better: Teaching Small-Scale LLMs to Collaborate via Preferential Rationale Tuning.** *Sohan Patnaik, Milan Aggarwal, Sumit Bhatia, Balaji Krishnamurthy.* ACL 2025. [[Paper]](https://aclanthology.org/2025.acl-long.754/)
15. **ReflectEvo: Improving Meta Introspection of Small LLMs by Learning Self-Reflection.** *Jiaqi Li, Xinyi Dong, Yang Liu, Zhizhuo Yang, Quansen Wang, Xiaobo Wang, Song-Chun Zhu, Zixia Jia, Zilong Zheng.* ACL 2025 Findings. [[Paper]](https://aclanthology.org/2025.findings-acl.871/)
16. **Enhancing the Reasoning Capabilities of Small Language Models via Solution Guidance Fine-Tuning.** *Jing Bi, Yuting Wu, Weiwei Xing, Zhenjie Wei.* COLING 2025. [[Paper]](https://aclanthology.org/2025.coling-main.609/)
17. **Learning to Reason via Self-Iterative Process Feedback for Small Language Models.** *Kaiyuan Chen, Jin Wang, Xuejie Zhang.* COLING 2025. [[Paper]](https://aclanthology.org/2025.coling-main.203/)
18. **Enhancing Reasoning Abilities of Small LLMs with Cognitive Alignment.** *Wenrui Cai, Chengyu Wang, Junbing Yan, Jun Huang, Xiangzhong Fang.* EMNLP 2025. [[Paper]](https://aclanthology.org/2025.emnlp-main.377/)
19. **Igniting Creative Writing in Small Language Models: LLM-as-a-Judge versus Multi-Agent Refined Rewards.** *Xiaolong Wei, Bo Lu, Xingyu Zhang, Zhejun Zhao, Dongdong Shen, Long Xia, Dawei Yin.* EMNLP 2025. [[Paper]](https://aclanthology.org/2025.emnlp-main.868/)
20. **Through the Valley: Path to Effective Long CoT Training for Small Language Models.** *Renjie Luo, Jiaxi Li, Chen Huang, Wei Lu.* EMNLP 2025. [[Paper]](https://aclanthology.org/2025.emnlp-main.251/)
21. **ReAlign: Structured Revision for Small Language Model Alignment.** *Ruijun Chen, Jiajian Guo, Hongzhan Chen, Fanqi Wan, Qifan Wang, Xiaojun Quan.* EMNLP 2025 Findings. [[Paper]](https://aclanthology.org/2025.findings-emnlp.642/)
22. **It Helps to Take a Second Opinion: Teaching Smaller LLMs To Deliberate Mutually via Selective Rationale Optimisation.** *Sohan Patnaik, Milan Aggarwal, Sumit Bhatia, Balaji Krishnamurthy.* ICLR 2025. [[Paper]](https://openreview.net/forum?id=NHxwxc3ql6)
23. **Unveiling the Secret Recipe: A Guide For Supervised Fine-Tuning Small LLMs.** *Aldo Pareja, Nikhil Shivakumar Nayak, Hao Wang, Krishnateja Killamsetty, Shivchander Sudalairaj, Wenlong Zhao, Seungwook Han, Abhishek Bhandwaldar, Guangxuan Xu, Kai Xu, Ligong Han, Luke Inglis, Akash Srivastava.* ICLR 2025. [[Paper]](https://openreview.net/forum?id=eENHKMTOfW)
24. **Teaching Small Language Models to Learn Logic through Meta-Learning.** *Leonardo Bertolazzi, Manuel Vargas Guzman, Raffaella Bernardi, Maciej Malicki, Jakub Szymanik.* EACL 2026. [[Paper]](https://aclanthology.org/2026.eacl-long.376/)
25. **Reflect, Rewrite, Repeat: How Simple Arithmetic Enables Advanced Reasoning in Small Language Models.** *Mengdie Flora Wang, Haochen Xie, Mun Young Kim, Baishali Chaudhury, Meghana Ashok, Suren Gunturu, Sungmin Hong, Jae Oh Woo.* EACL 2026 Findings. [[Paper]](https://aclanthology.org/2026.findings-eacl.69/)
26. **LoMaR: Local Margin Preservation via Residual Subspace Adaptation for Noisy Prompt Robustness in Small Language Models.** *Jin Hong, Jinghui Zhang, Xuwei Qian, Hongjie Lin, Jiahui Jin, Ding Ding.* EMNLP 2026. [[Paper]](https://aclanthology.org/2026.emnlp-main.1293/)
27. **POLARIS: Guiding Small Models to Write Long Stories.** *Rishanth Rajendhran, Jenna Russell, Mohit Iyyer, John Frederick Wieting.* EMNLP 2026. [[Paper]](https://aclanthology.org/2026.emnlp-main.627/)
28. **Small Models, Fewer Heads, More Forgetting: Sparse Attention Fine-Tuning for SLM Continual Learning.** *Hao Xu, Shezheng Song, Long Peng, Xiaodong Liu, Xiaopeng Li, Ma Jun, Shasha Li, Jie Yu.* EMNLP 2026. [[Paper]](https://aclanthology.org/2026.emnlp-main.1099/)
29. **Geometric Constraints for Small Language Models to Understand and Expand Scientific Taxonomies.** *Liri Fang, Dongqi Fu, Jiawei Han, Jingrui He, Vetle Torvik.* ICLR 2026. [[Paper]](https://openreview.net/forum?id=FI075FwAnb)
30. **DACE RL for Compute Efficient Reinforcement Learning in Small Model Reasoning.** *Guo Yue, Yang Liu, Tang Qingkang, Donghui Zhang, Rong Fu, Li Aoyu.* NeurIPS 2026. [[Paper]](https://openreview.net/forum?id=asPNY0YBKr)


#### Test-time Scaling
1. Scaling LLM Test-Time Compute Optimally Can be More Effective than Scaling Parameters for Reasoning. [[Paper]](https://arxiv.org/abs/2408.03314)
2. Scaling Inference Computation: Compute-Optimal Inference for ProblemSolving with Language Models [[Paper]](https://arxiv.org/abs/2408.00724)
3. Can 1B LLM Surpass 405B LLM? Rethinking ComputeOptimal Test-Time Scaling [[Paper]](https://arxiv.org/abs/2502.06703)
4. **Entrospect: Information-Theoretic Self-Reflection Elicits Better Response Refinement of Small Language Models.** *Tianqiang Yan, Ziqiao Lin, Lin Zhang, Zhenglong Sun, Yuan Gao.* ACL 2025 Findings. [[Paper]](https://aclanthology.org/2025.findings-acl.1261/)
5. **CCQA: Generating Question from Solution Can Improve Inference-Time Reasoning in SLMs.** *Jinyoung Kim, Ji Won Yoon.* EMNLP 2025. [[Paper]](https://aclanthology.org/2025.emnlp-main.704/)
6. **Mutual Reasoning Makes Smaller LLMs Stronger Problem-Solver.** *Zhenting Qi, Mingyuan MA, Jiahang Xu, Li Lyna Zhang, Fan Yang, Mao Yang.* ICLR 2025. [[Paper]](https://openreview.net/forum?id=6aHUmotXaw)
7. **rStar-Math: Small LLMs Can Master Math Reasoning with Self-Evolved Deep Thinking.** *Xinyu Guan, Li Lyna Zhang, Yifei Liu, Ning Shang, Youran Sun, Yi Zhu, Fan Yang, Mao Yang.* ICML 2025. [[Paper]](https://openreview.net/forum?id=5zwF1GizFa)
8. **SLM-MUX: Orchestrating Small Language Models for Reasoning.** *Chenyu Wang, Zishen Wan, Hao Kang, Emma Chen, Zhiqiang Xie, Tushar Krishna, Vijay Janapa Reddi, Yilun Du.* ICLR 2026. [[Paper]](https://openreview.net/forum?id=317bcKF4zv)
9. **T1: Tool-integrated Verification for Test-time Compute Scaling in Small Language Models.** *Minki Kang, Jongwon Jeong, Jaewoong Cho.* ICLR 2026. [[Paper]](https://openreview.net/forum?id=tBkLWfmugI)
10. **DenseSteer: Steering Small Language Models towards Dense Math Reasoning.** *Yang Ouyang, Shuhang Lin, Jung-Eun Kim.* ICML 2026. [[Paper]](https://openreview.net/forum?id=bkcxLMm3Gp)

#### Data quality in KD

1. <u>TinyStory</u>: **"TinyStories: How Small Can Language Models Be and Still Speak Coherent English?"**. *Ronen Eldan, Yuanzhi Li.* 2023. [[Paper](https://arxiv.org/abs/2305.07759)] [[HuggingFace](https://huggingface.co/papers/2305.07759)]
2. <u>AS-ES</u>: **"AS-ES Learning: Towards Efficient CoT Learning in Small Models"**. *Nuwa Xi, Yuhan Chen, Sendong Zhao, Haochun Wang, Bing Qin, Ting Liu.* 2024. [[Paper](https://arxiv.org/abs/2403.01969)]
3. <u>Self-Amplify</u>: **"Self-AMPLIFY: Improving Small Language Models with Self Post Hoc Explanations"**. *Milan Bhan, Jean-Noel Vittaut, Nicolas Chesneau, Marie-Jeanne Lesot.* 2024. [[Paper](https://arxiv.org/abs/2402.12038)] 
4. **Large Language Models Can Self-Improve.** *Jiaxin Huang, Shixiang Shane Gu, Le Hou, Yuexin Wu, Xuezhi Wang, Hongkun Yu, and Jiawei Han.* EMNLP 2023. [[Paper]](https://aclanthology.org/2023.emnlp-main.67/) 
5. **Toward Self-Improvement of LLMs via Imagination, Searching, and Criticizing.** *Ye Tian, Baolin Peng, Linfeng Song, Lifeng Jin, Dian Yu, Haitao Mi, and Dong Yu.* NeurIPS 2024. [[Paper]](https://openreview.net/forum?id=tPdJ2qHkOB) [[Code]](https://github.com/YeTianJHU/AlphaLLM)
6. **Let's Synthesize Step by Step: Iterative Dataset Synthesis with Large Language Models by Extrapolating Errors from Small Models.** *Ruida Wang, Wangchunshu Zhou, Mrinmaya Sachan.* EMNLP 2023 Findings. [[Paper]](https://aclanthology.org/2023.findings-emnlp.791/)
7. **Synthesizing Text-to-SQL Data from Weak and Strong LLMs.** *Jiaxi Yang, Binyuan Hui, Min Yang, Jian Yang, Junyang Lin, Chang Zhou.* ACL 2024. [[Paper]](https://aclanthology.org/2024.acl-long.425/)
8. **Weak2Wise: An Automated, Lightweight Framework for Weak-LLM-Friendly Reasoning Synthesis.** *Jianing Lin, Yuanfang Guo, Shunning Liu, Zeming Liu, Yunhong Wang.* EMNLP 2025 Findings. [[Paper]](https://aclanthology.org/2025.findings-emnlp.1070/)
9. **The Quality-Utility Paradox: Why High-Reward Data Impairs Small Model Mathematical Reasoning.** *Haolong Qian, Xianliang Yang, Ma yinuo, Lirong Che, Feng Lu, Ye Guo, Lei Song, Jiang Bian, Chun Yuan.* ICML 2026. [[Paper]](https://openreview.net/forum?id=ZL2XH58JTi)

#### Distillation for SLMs


1. <u>GKD</u>: **"On-Policy Distillation of Language Models: Learning from Self-Generated Mistakes"**. *Rishabh Agarwal et al.* ICLR 2024. [[Paper](https://arxiv.org/abs/2306.13649)] 
2. <u>DistilLLM</u>: **"DistiLLM: Towards Streamlined Distillation for Large Language Models"**. *Jongwoo Ko et al.* ICML 2024. [[Paper](https://arxiv.org/abs/2402.03898)] [[Github](https://github.com/jongwooko/distillm)]
3. <u>Adapt-and-Distill</u>: **"Adapt-and-Distill: Developing Small, Fast and Effective Pretrained Language Models for Domains"**. *Yunzhi Yao et al.* ACL2021. [[Paper](https://arxiv.org/abs/2106.13474)] [[Github](https://github.com/microsoft/unilm/tree/master/adalm)] 
4. <u>AKL</u>: **"Rethinking kullback-leibler divergence in knowledge distillation for large language models"**. *Taiqiang Wu, Chaofan Tao, Jiahao Wang, Runming Yang, Zhe Zhao, Ngai Wong.* COLING 2025. [[Paper](https://arxiv.org/pdf/2404.02657)] [[Github](https://github.com/wutaiqiang/LLM_KD_AKL)]
5. **Weight-inherited distillation for task-agnostic bert compression** *Taiqiang Wu, Cheng Hou, Shanshan Lao, Jiayi Li, Ngai Wong, Zhe Zhao, Yujiu Yang* NAACL, 2024, [[Paper]](https://arxiv.org/abs/2305.09098) [[Code]](https://github.com/wutaiqiang/WID-NAACL2024)
6. **Symbolic Chain-of-Thought Distillation: Small Models Can Also "Think" Step-by-Step.** *Liunian Harold Li, Jack Hessel, Youngjae Yu, Xiang Ren, Kai-Wei Chang, Yejin Choi.* ACL 2023. [[Paper]](https://aclanthology.org/2023.acl-long.150/)
7. **Teaching Small Language Models to Reason.** *Lucie Charlotte Magister, Jonathan Mallinson, Jakub Adamek, Eric Malmi, Aliaksei Severyn.* ACL 2023. [[Paper]](https://aclanthology.org/2023.acl-short.151/)
8. **Distilling Reasoning Capabilities into Smaller Language Models.** *Kumar Shridhar, Alessandro Stolfo, Mrinmaya Sachan.* ACL 2023 Findings. [[Paper]](https://aclanthology.org/2023.findings-acl.441/)
9. **Distilling Step-by-Step! Outperforming Larger Language Models with Less Training Data and Smaller Model Sizes.** *Cheng-Yu Hsieh, Chun-Liang Li, Chih-kuan Yeh, Hootan Nakhost, Yasuhisa Fujii, Alex Ratner, Ranjay Krishna, Chen-Yu Lee, Tomas Pfister.* ACL 2023 Findings. [[Paper]](https://aclanthology.org/2023.findings-acl.507/)
10. **Length-Adaptive Distillation: Customizing Small Language Model for Dynamic Token Pruning.** *Chang Liu, Chongyang Tao, Jianxin Liang, Jiazhan Feng, Tao Shen, Quzhe Huang, Dongyan Zhao.* EMNLP 2023 Findings. [[Paper]](https://aclanthology.org/2023.findings-emnlp.294/)
11. **Specializing Smaller Language Models towards Multi-Step Reasoning.** *Yao Fu, Hao Peng, Litu Ou, Ashish Sabharwal, Tushar Khot.* ICML 2023. [[Paper]](https://icml.cc/virtual/2023/oral/25465)
12. **Knowledge-Augmented Reasoning Distillation for Small Language Models in Knowledge-Intensive Tasks.** *Minki Kang, Seanie Lee, Jinheon Baek, Kenji Kawaguchi, Sung Ju Hwang.* NeurIPS 2023. [[Paper]](https://proceedings.neurips.cc/paper_files/paper/2023/hash/97faedc90260eae5c400f92d5831c3d7-Abstract-Conference.html)
13. **Small But Funny: A Feedback-Driven Approach to Humor Distillation.** *Sahithya Ravi, Patrick Huber, Akshat Shrivastava, Vered Shwartz, Arash Einolghozati.* ACL 2024. [[Paper]](https://aclanthology.org/2024.acl-long.706/)
14. **Aligning Large and Small Language Models via Chain-of-Thought Reasoning.** *Leonardo Ranaldi, Andre Freitas.* EACL 2024. [[Paper]](https://aclanthology.org/2024.eacl-long.109/)
15. **Mentor-KD: Making Small Language Models Better Multi-step Reasoners.** *Hojae Lee, Junho Kim, SangKeun Lee.* EMNLP 2024. [[Paper]](https://aclanthology.org/2024.emnlp-main.977/)
16. **Teaching Small Language Models Reasoning through Counterfactual Distillation.** *Tao Feng, Yicheng Li, Chenglin Li, Hao Chen, Fei Yu, Yin Zhang.* EMNLP 2024. [[Paper]](https://aclanthology.org/2024.emnlp-main.333/)
17. **Mixed Distillation Helps Smaller Language Models Reason Better.** *Chenglin Li, Qianglong Chen, Liangyue Li, Caiyu Wang, Feng Tao, Yicheng Li, Zulong Chen, Yin Zhang.* EMNLP 2024 Findings. [[Paper]](https://aclanthology.org/2024.findings-emnlp.91/)
18. **MAGDi: Structured Distillation of Multi-Agent Interaction Graphs Improves Reasoning in Smaller Language Models.** *Justin Chih-Yao Chen, Swarnadeep Saha, Elias Stengel-Eskin, Mohit Bansal.* ICML 2024. [[Paper]](https://icml.cc/virtual/2024/poster/33459)
19. **PaD: Program-aided Distillation Can Teach Small Models Reasoning Better than Chain-of-thought Fine-tuning.** *Xuekai Zhu, Biqing Qi, Kaiyan Zhang, Xinwei Long, Zhouhan Lin, Bowen Zhou.* NAACL 2024. [[Paper]](https://aclanthology.org/2024.naacl-long.142/)
20. **Compact Language Models via Pruning and Knowledge Distillation.** *Saurav Muralidharan, Sharath Turuvekere Sreenivas, Raviraj Joshi, Marcin Chochowski, Mostofa Patwary, Mohammad Shoeybi, Bryan Catanzaro, Jan Kautz, Pavlo Molchanov.* NeurIPS 2024. [[Paper]](https://proceedings.neurips.cc/paper_files/paper/2024/hash/4822991365c962105b1b95b1107d30e5-Abstract-Conference.html)
21. **BayesKD: Bayesian Knowledge Distillation for Compact LLMs in Constrained Fine-tuning Scenarios.** *Wei Li, Lujun Li, Mark G. Lee, Shengjie Sun, Lei Zhang, Wei Xue, Yike Guo.* ACL 2025 Findings. [[Paper]](https://aclanthology.org/2025.findings-acl.7/)
22. **Capturing Nuanced Preferences: Preference-Aligned Distillation for Small Language Models.** *Yanggan Gu, Junzhuo Li, Sirui Huang, Xin Zou, Zhenghua Li, Xuming Hu.* ACL 2025 Findings. [[Paper]](https://aclanthology.org/2025.findings-acl.822/)
23. **SKIntern: Internalizing Symbolic Knowledge for Distilling Better CoT Capabilities into Small Language Models.** *Huanxuan Liao, Shizhu He, Yupu Hao, Xiang Li, Yuanzhe Zhang, Jun Zhao, Kang Liu.* COLING 2025. [[Paper]](https://aclanthology.org/2025.coling-main.215/)
24. **Improving Reasoning Capabilities in Small Models through Mixture-of-layers Distillation with Stepwise Attention on Key Information.** *Yao Chen, Jiawei Sheng, Wenyuan Zhang, Tingwen Liu.* EMNLP 2025. [[Paper]](https://aclanthology.org/2025.emnlp-main.250/)
25. **Skip-Thinking: Chunk-wise Chain-of-Thought Distillation Enable Smaller Language Models to Reason Better and Faster.** *Xiaoshu Chen, Sihang Zhou, Ke Liang, Xiaoyu Sun, Xinwang Liu.* EMNLP 2025. [[Paper]](https://aclanthology.org/2025.emnlp-main.610/)
26. **Teach Small Models to Reason by Curriculum Distillation.** *Wangyi Jiang, Yaojie Lu, Hongyu Lin, Xianpei Han, Le Sun.* EMNLP 2025. [[Paper]](https://aclanthology.org/2025.emnlp-main.376/)
27. **SuperCorrect: Advancing Small LLM Reasoning with Thought Template Distillation and Self-Correction.** *Ling Yang, Zhaochen Yu, Tianjun Zhang, Minkai Xu, Joseph E Gonzalez, Bin CUI, Shuicheng YAN.* ICLR 2025. [[Paper]](https://openreview.net/forum?id=PyjZO7oSw2)
28. **FutureMind: Equipping Small Language Models with Strategic Thinking-Pattern Priors via Adaptive Knowledge Distillation.** *Shaoxiong Yang, Junting Li, Mengyuan Zhang, Chao Li, WEI LIU, Jian Luan.* ICLR 2026. [[Paper]](https://openreview.net/forum?id=gX42SSbjcC)
29. **Positive–Unlabeled Reinforcement Learning Distillation for On-Premise Small Models.** *Zhiqiang Kou, Junyang Chen, Xin-Qiang Cai, Xiaobo Xia, Ming-Kun Xie, Dong-Dong Wu, Biao Liu, Yuheng Jia, Xin Geng, Masashi Sugiyama, Tat-Seng Chua.* ICML 2026. [[Paper]](https://openreview.net/forum?id=WyQlim30lN)

#### Quantization

1. <u>SmoothQuant</u>: **"SmoothQuant: Accurate and Efficient Post-Training Quantization for Large Language Models"**. *Guangxuan Xiao, Ji Lin, Mickael Seznec, Hao Wu, Julien Demouth, Song Han.* ICML 2023. [[Paper](https://arxiv.org/abs/2211.10438)] [[Github](https://github.com/mit-han-lab/smoothquant)][[Slides](https://github.com/mit-han-lab/smoothquant/blob/main/assets/SmoothQuant.pdf)][[Video](https://www.youtube.com/watch?v=U0yvqjdMfr0)]
2. <u>BiLLM</u>: **"BiLLM: Pushing the Limit of Post-Training Quantization for LLMs"**. *Wei Huang, Yangdong Liu, Haotong Qin, Ying Li, Shiming Zhang, Xianglong Liu, Michele Magno, Xiaojuan Qi.* 2024. [[Paper](https://arxiv.org/abs/2402.04291)] [[Github](https://github.com/Aaronhuang-778/BiLLM)]
3. <u>LLM-QAT</u>: **"LLM-QAT: Data-Free Quantization Aware Training for Large Language Models"**. *Zechun Liu, Barlas Oguz, Changsheng Zhao, Ernie Chang, Pierre Stock, Yashar Mehdad, Yangyang Shi, Raghuraman Krishnamoorthi, Vikas Chandra.* 2023. [[Paper](https://arxiv.org/abs/2305.17888)]
4. <u>PB-LLM</u>: **"PB-LLM: Partially Binarized Large Language Models"**. *Zhihang Yuan, Yuzhang Shang, Zhen Dong.* ICLR 2024. [[Paper](https://openreview.net/forum?id=BifeBRhikU)] [[Github](https://github.com/hahnyuan/PB-LLM)]
5. <u>OneBit</u>: **"OneBit: Towards Extremely Low-bit Large Language Models"**. *Yuzhuang Xu, Xu Han, Zonghan Yang, Shuo Wang, Qingfu Zhu, Zhiyuan Liu, Weidong Liu, Wanxiang Che.* NeurIPS 2024. [[Paper](https://arxiv.org/abs/2402.11295)]
6. <u>BitNet</u>: **"BitNet: Scaling 1-bit Transformers for Large Language Models"**. *Hongyu Wang, Shuming Ma, Li Dong, Shaohan Huang, Huaijie Wang, Lingxiao Ma, Fan Yang, Ruiping Wang, Yi Wu, Furu Wei.* 2023. [[Paper](https://arxiv.org/abs/2310.11453)]
7. <u>BitNet b1.58</u>: **"The Era of 1-bit LLMs: All Large Language Models are in 1.58 Bits"**. *Shuming Ma, Hongyu Wang, Lingxiao Ma, Lei Wang, Wenhui Wang, Shaohan Huang, Li Dong, Ruiping Wang, Jilong Xue, Furu Wei.* 2024. [[Paper](https://arxiv.org/abs/2402.17764)]
8. <u>SqueezeLLM</u>: **"SqueezeLLM: Dense-and-Sparse Quantization"**. *Sehoon Kim, Coleman Hooper, Amir Gholami, Zhen Dong, Xiuyu Li, Sheng Shen, Michael W. Mahoney, Kurt Keutzer.* ICML 2024. [[Paper](https://arxiv.org/abs/2306.07629)] [[Github](https://github.com/SqueezeAILab/SqueezeLLM)]
9. <u>JSQ</u>: **"Compressing Large Language Models by Joint Sparsification and Quantization"**. *Jinyang Guo, Jianyu Wu, Zining Wang, Jiaheng Liu, Ge Yang, Yifu Ding, Ruihao Gong, Haotong Qin, Xianglong Liu.* ICML 2024. [[Paper](https://proceedings.mlr.press/v235/guo24g.html)] [[Github](https://github.com/uanu2002/JSQ)]
10. <u>FrameQuant</u>: **"FrameQuant: Flexible Low-Bit Quantization for Transformers"**. *Harshavardhan Adepu, Zhanpeng Zeng, Li Zhang, Vikas Singh.* 2024. [[Paper](https://arxiv.org/abs/2403.06082)] [[Github](https://github.com/vsingh-group/FrameQuant)]
11. <u>BiLLM</u>: **"BiLLM: Pushing the Limit of Post-Training Quantization for LLMs"**. *Wei Huang, Yangdong Liu, Haotong Qin, Ying Li, Shiming Zhang, Xianglong Liu, Michele Magno, Xiaojuan Qi.* 2024. [[Paper](https://arxiv.org/abs/2402.04291)] [[Github](https://github.com/Aaronhuang-778/BiLLM)]
12. <u>LQER</u>: **"LQER: Low-Rank Quantization Error Reconstruction for LLMs"**. *Cheng Zhang, Jianyi Cheng, George A. Constantinides, Yiren Zhao.* ICML 2024. [[Paper](https://arxiv.org/abs/2402.02446)] [[Github](https://github.com/ChengZhang-98/lqer)]
13. <u>I-LLM</u>: **"I-LLM: Efficient Integer-Only Inference for Fully-Quantized Low-Bit Large Language Models"**. *Xing Hu, Yuan Cheng, Dawei Yang, Zhihang Yuan, Jiangyong Yu, Chen Xu, Sifan Zhou.* 2024. [[Paper](https://arxiv.org/abs/2405.17849)] [[Github](https://anonymous.4open.science/r/I-LLM-F242/README.md)]
14. <u>PV-Tuning</u>: **"PV-Tuning: Beyond Straight-Through Estimation for Extreme LLM Compression"**. *Vladimir Malinovskii, Denis Mazur, Ivan Ilin, Denis Kuznedelev, Konstantin Burlachenko, Kai Yi, Dan Alistarh, Peter Richtarik.* 2024. [[Paper](https://arxiv.org/abs/2405.14852)]
15. <u>PEQA</u>: **"Memory-efficient fine-tuning of compressed large language models via sub-4-bit integer quantization"**. *Jeonghoon Kim, Jung Hyun Lee, Sungdong Kim, Joonsuk Park, Kang Min Yoo, Se Jung Kwon, Dongsoo Lee.* NIPS 2023. [[Paper](https://dl.acm.org/doi/10.5555/3666122.3667691)]
16. <u>QLoRA</u>: **"QLORA: efficient finetuning of quantized LLMs"**. *Tim Dettmers, Artidoro Pagnoni, Ari Holtzman, Luke ZettlemoyerAuthors Info & Claims.* NIPS 2023. [[Paper](https://dl.acm.org/doi/abs/10.5555/3666122.3666563)] [[Github](https://github.com/artidoro/qlora)]
17. **MobileQuant: Mobile-friendly Quantization for On-device Language Models.** *Fuwen Tan, Royson Lee, \Lukasz Dudziak, Shell Xu Hu, Sourav Bhattacharya, Timothy Hospedales, Georgios Tzimiropoulos, Brais Martinez.* EMNLP 2024 Findings. [[Paper]](https://aclanthology.org/2024.findings-emnlp.570/)
18. **GSQ-Tuning: Group-Shared Exponents Integer in Fully Quantized Training for LLMs On-Device Fine-tuning.** *Sifan Zhou, Shuo Wang, Zhihang Yuan, Mingjia Shi, Yuzhang Shang, Dawei Yang.* ACL 2025 Findings. [[Paper]](https://aclanthology.org/2025.findings-acl.1178/)
19. **MLWQ: Efficient Small Language Model Deployment via Multi-Level Weight Quantization.** *Chun Hu, Junhui He, Shangyu Wu, Yuxin He, Chun Jason Xue, Qingan Li.* EMNLP 2025. [[Paper]](https://aclanthology.org/2025.emnlp-main.408/)
20. **Revisiting Pruning vs Quantization for Small Language Models.** *Zihan Zhou, Simon Kurz, Zhixue Zhao.* EMNLP 2025 Findings. [[Paper]](https://aclanthology.org/2025.findings-emnlp.645/)
21. **Training with Fewer Bits: Unlocking Edge LLMs Training with Stochastic Rounding.** *Taowen Liu, Marta Andronic, Deniz Gunduz, George Anthony Constantinides.* EMNLP 2025 Findings. [[Paper]](https://aclanthology.org/2025.findings-emnlp.784/)
22. **LBLLM: Lightweight Binarization of Large Language Models via Three-Stage Distillation.** *Siqing Song, Chuang Wang, Yong Lang, Yi Yang, Xu-Yao Zhang.* ACL 2026. [[Paper]](https://aclanthology.org/2026.acl-long.1640/)
23. **Exploring Layer-wise Information Effectiveness for Post-Training Quantization in Small Language Models.** *He Xiao, Qingyao Yang, Dirui Xie, Wendong XU, Zunhai Su, Runming Yang, Haobo Liu, Wenyong Zhou, Zhengwu Liu, Ngai Wong.* ACL 2026 Findings. [[Paper]](https://aclanthology.org/2026.findings-acl.771/)
24. **End-to-End On-Device Quantization-Aware Training for LLMs at Inference Cost.** *Qitao Tan, Xiaoying Song, Ningxi Cheng, Guoming Li, Jun Liu, Lingzi Hong, Caiwen Ding, Jundong Li, Xiaoming Zhai, Shaoyi Huang, Jin Lu, Ninghao Liu, Wei Niu, Geng Yuan.* EMNLP 2026 Findings. [[Paper]](https://aclanthology.org/2026.findings-emnlp.28/)
25. **UniQL: Unified Quantization and Low-rank Compression for Adaptive Edge LLMs.** *Hung-Yueh Chiang, Chi-Chih Chang, Yu-Chen Lu, Chien-Yu Lin, Kai-Chiang Wu, Mohamed Abdelfattah, Diana Marculescu.* ICLR 2026. [[Paper]](https://openreview.net/forum?id=iOGu4wtDTF)

#### LLM techniques for SLMs

1. **"Large Language Model Is Not a Good Few-shot Information Extractor, but a Good Reranker for Hard Samples!"**. *Yubo Ma, Yixin Cao, YongChing Hong, Aixin Sun.* EMNLP 2023. [[Paper](https://arxiv.org/abs/2303.08559)] [[Github](https://github.com/mayubo2333/LLM-IE)]
2. <u>MoQE</u>: **"Mixture of Quantized Experts (MoQE): Complementary Effect of Low-bit Quantization and Robustness"**. *Young Jin Kim, Raffy Fahim, Hany Hassan Awadalla.* 2023. [[Paper](https://arxiv.org/abs/2310.02410)]
3. <u>SLM-RAG</u>: **"Can Small Language Models With Retrieval-Augmented Generation Replace Large Language Models When Learning Computer Science?"**. *Suqing Liu, Zezhu Yu, Feiran Huang, Yousef Bulbulia, Andreas Bergen, Michael Liut.* ITiCSE 2024. [[Paper](https://dl.acm.org/doi/10.1145/3649217.3653554)] 
4. **Small Language Models Need Strong Verifiers to Self-Correct Reasoning.** *Yunxiang Zhang, Muhammad Khalifa, Lajanugen Logeswaran, Jaekyeom Kim, Moontae Lee, Honglak Lee, Lu Wang.* ACL 2024 Findings. [[Paper]](https://aclanthology.org/2024.findings-acl.924/)
5. **Direct Behavior Optimization: Unlocking the Potential of Lightweight LLMs.** *Hongming Yang, Shi Lin, Jun Shao, Changting Lin, Donghai Zhu, Meng Han, Qinglei Kong.* ACL 2025 Findings. [[Paper]](https://aclanthology.org/2025.findings-acl.998/)
6. **RoseRAG: Robust Retrieval-augmented Generation with Small-scale LLMs via Margin-aware Preference Optimization.** *Tianci Liu, Haoxiang Jiang, Tianze Wang, Ran Xu, Yue Yu, Linjun Zhang, Tuo Zhao, Haoyu Wang.* ACL 2025 Findings. [[Paper]](https://aclanthology.org/2025.findings-acl.676/)
7. **GReaTer: Gradients Over Reasoning Makes Smaller Language Models Strong Prompt Optimizers.** *Sarkar Snigdha Sarathi Das, Ryo Kamoi, Bo Pang, Yusen Zhang, Caiming Xiong, Rui Zhang.* ICLR 2025. [[Paper]](https://openreview.net/forum?id=fWRBheSJth)
8. **MiniRAG: A Lightweight RAG system with Small Language Models.** *Tianyu Fan, Jingyuan Wang, Xubin Ren, Chao Huang.* ACL 2026. [[Paper]](https://aclanthology.org/2026.acl-long.1721/)
9. **From Evidence to Exact Answers: Copy-Preserving Compression and Conversion-Aware Calibration for Frozen SLM RAG.** *Dong Ho Kang, HyeonJeong Cha, Daein Weon.* EMNLP 2026. [[Paper]](https://aclanthology.org/2026.emnlp-main.849/)

### Task-specific SLM Applications

#### SLM in QA

1. <u>Alpaca</u>: **"Alpaca: A Strong, Replicable Instruction-Following Model"**. *Rohan Taori, Ishaan Gulrajani, Tianyi Zhang, Yann Dubois, Xuechen Li, Carlos Guestrin, Percy Liang, Tatsunori B. Hashimoto.*  2023. [[Paper](https://crfm.stanford.edu/2023/03/13/alpaca.html)] [[Github](https://github.com/tatsu-lab/stanford_alpaca)] [[HuggingFace](https://huggingface.co/stabilityai/StableBeluga2)] [[Website](https://crfm.stanford.edu/2023/03/13/alpaca.html)]
2. <u>Stable Beluga 7B</u>: **"Stable Beluga 2"**. *Mahan, Dakota and Carlow, Ryan and Castricato, Louis and Cooper, Nathan and Laforte, Christian.*  2023. [[HuggingFace](https://huggingface.co/stabilityai/StableBeluga2)] 
3. <u>Fine-tuned BioGPT Guo et al.</u>: **"Improving Small Language Models on PubMedQA via Generative Data Augmentation"**. *Zhen Guo, Peiqi Wang, Yanwei Wang, Shangdi Yu.*  2023. [[Paper](https://arxiv.org/abs/2305.07804)]
4. <u>Financial SLMs</u>: **"Fine-tuning Smaller Language Models for Question Answering over Financial Documents"**. *Karmvir Singh Phogat Karmvir Singh Phogat, Sai Akhil Puranam, Sridhar Dasaratha, Chetan Harsha, Shashishekar Ramakrishna.*  2024. [[Paper](https://arxiv.org/abs/2408.12337)]
5. <u>ColBERT</u>: **"ColBERT Retrieval and Ensemble Response Scoring for Language Model Question Answering"**. *Alex Gichamba, Tewodros Kederalah Idris, Brian Ebiyau, Eric Nyberg, Teruko Mitamura.*  IEEE 2024. [[Paper](https://arxiv.org/abs/2408.10808)] 
6. <u>T-SAS</u>: **"Test-Time Self-Adaptive Small Language Models for Question Answering"**. *Soyeong Jeong, Jinheon Baek, Sukmin Cho, Sung Hwang, Jong Park.* ACL 2023. [[Paper](https://aclanthology.org/2023.findings-emnlp.1033)] [[Github](https://github.com/starsuzi/T-SAS)]
7. <u>Rationale Ranking</u>: **"Answering Unseen Questions With Smaller Language Models Using Rationale Generation and Dense Retrieval"**. *Tim Hartill, Diana Benavides-Prado, Michael Witbrock, Patricia J. Riddle.*  2023. [[Paper](https://arxiv.org/abs/2308.04711)]
8. **Teaching Small Language Models to Reason for Knowledge-Intensive Multi-Hop Question Answering.** *Xiang Li, Shizhu He, Fangyu Lei, Jun Yang, Tianhuang Su, Kang Liu, Jun Zhao.* ACL 2024 Findings. [[Paper]](https://aclanthology.org/2024.findings-acl.464/)
9. **CSLM: A Framework for Question Answering Dataset Generation through Collaborative Small Language Models.** *Yiming Wang, Yang Liu, Lingchen Wang, An Xiao.* EMNLP 2024 Findings. [[Paper]](https://aclanthology.org/2024.findings-emnlp.690/)
10. **Long-Document QA with Chain-of-Structured-Thought and Fine-Tuned SLMs.** *Zhuowen Liang, Xiaotian LIN, Zhengxuan Zhang, Yuyu Luo, Haixun Wang, Nan Tang.* ICLR 2026. [[Paper]](https://openreview.net/forum?id=faECRsdRav)

#### SLM in Coding

1. <u>Phi-3.5-mini</u>: **"Phi-3 Technical Report: A Highly Capable Language Model Locally on Your Phone"**. *Marah Abdin, Jyoti Aneja, Hany Awadalla, Ahmed Awadallah, Ammar Ahmad Awan, Nguyen Bach, Amit Bahree, Arash Bakhtiari, Jianmin Bao, Harkirat Behl, ..., Chunyu Wang, Guanhua Wang, Lijuan Wang et al.*  2024. [[Paper](https://arxiv.org/abs/2404.14219)] [[HuggingFace](https://huggingface.co/microsoft/Phi-3.5-mini-instruct)] [[Website](https://azure.microsoft.com/en-us/products/phi)]
2. <u>TinyLlama</u>: **"TinyLlama: An Open-Source Small Language Model"**. *Peiyuan Zhang, Guangtao Zeng, Tianduo Wang, Wei Lu.*  2024. [[Paper](https://arxiv.org/abs/2401.02385)] [[HuggingFace](https://huggingface.co/microsoft/Phi-3.5-mini-instruct)] [[Chat Demo](https://huggingface.co/spaces/TinyLlama/tinyllama-chat)] [[Discord](https://discord.com/invite/74Wcx4j5Nb)]
3. <u>CodeLlama</u>: **"Code Llama: Open Foundation Models for Code"**. *Baptiste Rozière, Jonas Gehring, Fabian Gloeckle, Sten Sootla, Itai Gat, Xiaoqing Ellen Tan, Yossi Adi, Jingyu Liu, Romain Sauvestre, Tal Remez, ..., Nicolas Usunier, Thomas Scialom, Gabriel Synnaeve.*  2024. [[Paper](https://arxiv.org/abs/2308.12950)] [[HuggingFace](https://huggingface.co/codellama)] 
4. <u>CodeGemma</u>: **"CodeGemma: Open Code Models Based on Gemma"**. *CodeGemma Team: Heri Zhao, Jeffrey Hui, Joshua Howland, Nam Nguyen, Siqi Zuo, Andrea Hu, Christopher A. Choquette-Choo, Jingyue Shen, Joe Kelley, Kshitij Bansal, ..., Kathy Korevec, Kelly Schaefer, Scott Huffman.*  2024. [[Paper](https://arxiv.org/abs/2406.11409)] [[HuggingFace](https://huggingface.co/google/codegemma-7b-it)] 
5. **DTS-SQL: Decomposed Text-to-SQL with Small Large Language Models.** *Mohammadreza Pourreza, Davood Rafiei.* EMNLP 2024 Findings. [[Paper]](https://aclanthology.org/2024.findings-emnlp.481/)
6. **Self-Correcting Code Generation Using Small Language Models.** *Jeonghun Cho, Deokhyung Kang, Hyounghun Kim, Gary Lee.* EMNLP 2025 Findings. [[Paper]](https://aclanthology.org/2025.findings-emnlp.127/)
7. **Unlocking SLM Potential for Data Analysis Code Generation via Non-Parametric Knowledge Distillation.** *Jinyang Li, Jack Williams, Nick McKenna, Arian Askari, Nicholas Wilson, Reynold Cheng.* NeurIPS 2025. [[Paper]](https://openreview.net/forum?id=xud9JYzgSp)
8. **MapCoder-Lite: Distilling Multi-Agent Coding into a Single Small LLM.** *Woongkyu Lee, Junhee Cho, Jungwook Choi.* EACL 2026 Findings. [[Paper]](https://aclanthology.org/2026.findings-eacl.346/)
9. **SLIT: Execution-Grounded Small Language Models for Issue-Reproducing Test Generation.** *Runlin Liu, Zhe Zhang, Zeren Chen, Xiang Gao, Lu Sheng, Ping Yang, Mu Li, Hailong Sun.* EMNLP 2026. [[Paper]](https://aclanthology.org/2026.emnlp-main.945/)
10. **SLMFix: Leveraging Small Language Models for Domain Specific Language Error Fixing with Reinforcement Learning.** *David Jiahao Fu, Aryan Gupta, Aaron Councilman, Yu-Xiong Wang, Vikram S. Adve.* EMNLP 2026 Findings. [[Paper]](https://aclanthology.org/2026.findings-emnlp.1567/)
11. **SWE-Protégé: Small Language Models for Software Engineering Through Learned Expert Collaboration.** *Patrick Tser Jern Kon, Archana Pradeep, Ang Chen, Alex Ellis, Warren Hunt, Zijian Wang, John Yang, Samuel Thompson.* NeurIPS 2026. [[Paper]](https://openreview.net/forum?id=1gT9qIbj9f)

#### SLM in Recommendation

1. <u>PromptRec</u>: **"Could Small Language Models Serve as Recommenders? Towards Data-centric Cold-start Recommendations"**. *Xuansheng Wu, Huachi Zhou, Yucheng Shi, Wenlin Yao, Xiao Huang, Ninghao Liu.*  2024. [[Paper](https://arxiv.org/abs/2306.17256v4)] [[Github](https://github.com/JacksonWuxs/PromptRec)] 
2. <u>SLIM</u>: **"Can Small Language Models be Good Reasoners for Sequential Recommendation?"**. *Yuling Wang, Changxin Tian, Binbin Hu, Yanhua Yu, Ziqi Liu, Zhiqiang Zhang, Jun Zhou, Liang Pang, Xiao Wang.*  2024. [[Paper](https://arxiv.org/abs/2403.04260v1)]
3. <u>BiLLP</u>: **"Large Language Models are Learnable Planners for Long-Term Recommendation"**. *Wentao Shi, Xiangnan He, Yang Zhang, Chongming Gao, Xinyue Li, Jizhi Zhang, Qifan Wang, Fuli Feng.*  2024. [[Paper](https://arxiv.org/abs/2403.00843v2)] 
4. <u>ONCE</u>: **"ONCE: Boosting Content-based Recommendation with Both Open- and Closed-source Large Language Models"**. *Qijiong Liu, Nuo Chen, Tetsuya Sakai, Xiao-Ming Wu.*  WSDM 2024. [[Paper](https://dl.acm.org/doi/10.1145/3616855.3635845)] [[Github](https://github.com/Jyonn/ONCE)]
5. <u>RecLoRA</u>: **"Lifelong Personalized Low-Rank Adaptation of Large Language Models for Recommendation"**. *Jiachen Zhu, Jianghao Lin, Xinyi Dai, Bo Chen, Rong Shan, Jieming Zhu, Ruiming Tang, Yong Yu, Weinan Zhang.*  2024. [[Paper](https://arxiv.org/abs/2408.03533v2)] 

#### SLM in Web Search

1. <u>Content encoder</u>: **"Pre-training Tasks for Embedding-based Large-scale Retrieval"**. *Wei-Cheng Chang, Felix X. Yu, Yin-Wen Chang, Yiming Yang, Sanjiv Kumar.*  ICLR 2020. [[Paper](https://arxiv.org/abs/2002.03932)]
2. <u>Poly-encoders</u>: **"Poly-encoders: Transformer Architectures and Pre-training Strategies for Fast and Accurate Multi-sentence Scoring"**. *Samuel Humeau, Kurt Shuster, Marie-Anne Lachaux, Jason Weston.*  ICLR 2020. [[Paper](https://arxiv.org/abs/1905.01969)]
3. <u>Twin-BERT</u>: **"TwinBERT: Distilling Knowledge to Twin-Structured BERT Models for Efficient Retrieval"**. *Wenhao Lu, Jian Jiao, Ruofei Zhang.*  2020. [[Paper](https://arxiv.org/abs/2002.06275)]
4. <u>H-ERNIE</u>: **"H-ERNIE: A Multi-Granularity Pre-Trained Language Model for Web Search"**. *Xiaokai Chu, Jiashu Zhao, Lixin Zou, Dawei Yin.*  SIGIR 2022. [[Paper](https://dl.acm.org/doi/10.1145/3477495.3531986)]
5. <u>Ranker</u>: **"Passage Re-ranking with BERT"**. *Rodrigo Nogueira, Kyunghyun Cho.*  2019. [[Paper](https://arxiv.org/abs/1901.04085)] [[Github](https://github.com/nyu-dl/dl4marco-bert)]
6. <u>Rewriter</u>: **"Query Rewriting for Retrieval-Augmented Large Language Models"**. *Xinbei Ma, Yeyun Gong, Pengcheng He, Hai Zhao, Nan Duan.*  EMNLP2023. [[Paper](https://arxiv.org/abs/2305.14283)] [[Github](https://github.com/xbmxb/RAG-query-rewriting)]
7. **HotelMatch-LLM: Joint Multi-Task Training of Small and Large Language Models for Efficient Multimodal Hotel Retrieval.** *Arian Askari, Emmanouil Stergiadis, Ilya Gusev, Moran Beladev.* ACL 2025. [[Paper]](https://aclanthology.org/2025.acl-long.30/)
8. **ProRank: Prompt Warmup via Reinforcement Learning for Small Language Models Reranking.** *Xianming LI, Aamir Shakir, Rui Huang, Julius Lipp, Benjamin Clavie, Jing Li.* ACL 2026 Findings. [[Paper]](https://aclanthology.org/2026.findings-acl.51/)

#### SLM in Mobile-device

1. <u>Octopus</u>: **"Octopus: On-device language model for function calling of software APIs"**. *Wei Chen, Zhiyuan Li, Mingyuan Ma.*  2024. [[Paper](https://arxiv.org/abs/2404.01549)] [[HuggingFace](https://huggingface.co/NexaAIDev/Octopus-v1-gemma-7B)]
2. <u>MobileAgent</u>: **"Mobile-Agent-v2: Mobile Device Operation Assistant with Effective Navigation via Multi-Agent Collaboration"**. *Junyang Wang, Haiyang Xu, Haitao Jia, Xi Zhang, Ming Yan, Weizhou Shen, Ji Zhang, Fei Huang, Jitao Sang.*  2024. [[Paper](https://arxiv.org/abs/2406.01014)] [[Github](https://github.com/X-PLUG/MobileAgent)] [[HuggingFace](https://huggingface.co/spaces/junyangwang0410/Mobile-Agent)]
3. <u>Revolutionizing Mobile Interaction</u>: **"Revolutionizing Mobile Interaction: Enabling a 3 Billion Parameter GPT LLM on Mobile"**. *Samuel Carreira, Tomás Marques, José Ribeiro, Carlos Grilo.*  2023. [[Paper](https://arxiv.org/abs/2310.01434)] 
4. <u>AutoDroid</u>: **"AutoDroid: LLM-powered Task Automation in Android"**. *Hao Wen, Yuanchun Li, Guohong Liu, Shanhui Zhao, Tao Yu, Toby Jia-Jun Li, Shiqi Jiang, Yunhao Liu, Yaqin Zhang, Yunxin Liu.*  2023. [[Paper](https://arxiv.org/abs/2308.15272)]
5. <u>On-device Agent for Text Rewriting</u>: **"Towards an On-device Agent for Text Rewriting"**. *Yun Zhu, Yinxiao Liu, Felix Stahlberg, Shankar Kumar, Yu-hui Chen, Liangchen Luo, Lei Shu, Renjie Liu, Jindong Chen, Lei Meng.*  2023. [[Paper](https://arxiv.org/abs/2308.11807)]
6. **CoCo-Agent: A Comprehensive Cognitive MLLM Agent for Smartphone GUI Automation.** *Xinbei Ma, Zhuosheng Zhang, Hai Zhao.* ACL 2024 Findings. [[Paper]](https://aclanthology.org/2024.findings-acl.539/)
7. **Small Models, Big Results: Achieving Superior Intent Extraction through Decomposition.** *Danielle Cohen, Yoni Halpern, Noam Kahlon, Joel Oren, Omri Berkovitch, Sapir Caduri, Ido Dagan, Anatoly Efros.* EMNLP 2025. [[Paper]](https://aclanthology.org/2025.emnlp-main.949/)
8. **SmartBench: Is Your LLM Truly a Good Chinese Smartphone Assistant?** *Xudong Lu, Haohao Gao, Renshou Wu, Shuai Ren, Xiaoxin Chen, Hongsheng Li, Fangyuan Li.* EMNLP 2025. [[Paper]](https://aclanthology.org/2025.emnlp-main.194/)
9. **DistRL: An Asynchronous Distributed Reinforcement Learning Framework for On-Device Control Agent.** *Taiyi Wang, Zhihao Wu, Jianheng Liu, Jianye HAO, Jun Wang, Kun Shao.* ICLR 2025. [[Paper]](https://openreview.net/forum?id=LPG8pPSfQD)
10. **Robust Function-Calling for On-Device Language Model via Function Masking.** *Qiqiang Lin, Muning Wen, Qiuying Peng, Guanyu Nie, Junwei Liao, Jun Wang, Xiaoyun Mo, Jiamu Zhou, Cheng Cheng, Yin Zhao, Jun Wang, Weinan Zhang.* ICLR 2025. [[Paper]](https://openreview.net/forum?id=yVQcr4qjD6)
11. **SPA-BENCH: A COMPREHENSIVE BENCHMARK FOR SMARTPHONE AGENT EVALUATION.** *Jingxuan Chen, Derek Yuen, Bin Xie, Yuhao Yang, Gongwei Chen, Zhihao Wu, Li Yixing, Xurui Zhou, Weiwen Liu, Shuai Wang, Kaiwen Zhou, Rui Shao, Liqiang Nie, Yasheng Wang, Jianye HAO, Jun Wang, Kun Shao.* ICLR 2025. [[Paper]](https://openreview.net/forum?id=OZbFRNhpwr)
12. **Chain-of-Rank: Enhancing Large Language Models for Domain-Specific RAG in Edge Device.** *Juntae Lee, Jihwan Bang, Kyuhong Shim, Seunghan Yang, Simyung Chang.* NAACL 2025 Findings. [[Paper]](https://aclanthology.org/2025.findings-naacl.311/)
13. **DaMo: Data Mixing Optimizer in Fine-tuning Multimodal LLMs for Mobile Phone Agents.** *Kai Shi, Jun Yang, Ni Yang, Binqiang Pan, Qingsong Xie, Zhangchao, Zhenyu Yang, Tianhuang Su, Haonan Lu.* ACL 2026 Findings. [[Paper]](https://aclanthology.org/2026.findings-acl.1439/)
14. **OpenPhone: Mobile Agentic Foundation Models.** *Yangqin Jiang, Chao Huang.* ACL 2026 Findings. [[Paper]](https://aclanthology.org/2026.findings-acl.1518/)
15. **DeARAG: Decoupled Agentic RAG for On-Device and Precise Multi-Hop Question Answering.** *Qiuchang Shi, Tianqi Liu, Feng Zhang, Peng Chen, Jianjun Liu, Gaoyun An.* EMNLP 2026. [[Paper]](https://aclanthology.org/2026.emnlp-main.2320/)
16. **HGP: An on-device personalized agent memory via hybrid graph storage.** *Ran Zhou, Xueming Han, Jiaheng Liu, Yuyao Zhang, Fanyu Meng, Junlan Feng, Yuxiang Ren.* EMNLP 2026 Findings. [[Paper]](https://aclanthology.org/2026.findings-emnlp.406/)
17. **FingerTip 20K: A Benchmark for Proactive and Personalized Mobile LLM Agents.** *Qinglong Yang, Haoming Li, Haotian Zhao, Xiaokai Yan, Jingtao Ding, Fengli Xu, Yong Li.* ICLR 2026. [[Paper]](https://openreview.net/forum?id=n3iFV0gLMc)
18. **GhostEI-Bench: Do Mobile Agent Resilience to Environmental Injection in Dynamic On-Device Environments?** *Chiyu Chen, Xinhao Song, Yunkai Chai, Yang Yao, Haodong Zhao, Lijun Li, Jie Li, Yan Teng, Gongshen Liu, Yingchun Wang.* ICLR 2026. [[Paper]](https://openreview.net/forum?id=2zi9z2geAO)
19. **From Volume to Value: Preference-Aligned Memory Construction for On-Device RAG.** *Changmin Lee, Jaemin Kim, Taesik Gong.* ICML 2026. [[Paper]](https://openreview.net/forum?id=fdrkyBHleI)
20. **MemArena: An Ego-Centric Benchmark for On-Device Agentic Personal Memory Assistants at Scale.** *Jiadong Zhang, Xiaosong Ma.* NeurIPS 2026. [[Paper]](https://openreview.net/forum?id=Ae9Cmj7ofy)

#### SLM in Agents and Tool Use

1. **Can Compact Language Models Search Like Agents? Distillation-Guided Policy Optimization for Preserving Agentic RAG Capabilities.** *Rikuto Kotoge, Mai Nishimura, Jiaxin Ma.* ACL 2026. [[Paper]](https://aclanthology.org/2026.acl-long.1751/)
2. **Don't Adapt Small Language Models for Tools; Adapt Tool Schemas to the Models.** *Jonggeun Lee, Woojung Song, Jongwook Han, Haesung Pyun, Yohan Jo.* ACL 2026. [[Paper]](https://aclanthology.org/2026.acl-long.948/)
3. **Lightweight LLM Agent Memory with Small Language Models.** *Jiaquan Zhang, Chaoning Zhang, Shuxu Chen, Zhenzhen Huang, Pengcheng Zheng, Zhicheng Wang, Ping Guo, Fan Mo, Sung-Ho Bae, Jie Zou, Jiwei Wei, Yang Yang.* ACL 2026. [[Paper]](https://aclanthology.org/2026.acl-long.588/)
4. **CLAG: Adaptive Memory Organization via Agent-Driven Clustering for Small Language Model Agents.** *Taeyun Roh, WonJune Jang, Junha Jung, Jaewoo Kang.* ACL 2026 Findings. [[Paper]](https://aclanthology.org/2026.findings-acl.824/)
5. **Meta-Tool: Efficient Few-Shot Tool Adaptation for Small Language Models.** *Sachin Kumar.* ACL 2026 Findings. [[Paper]](https://aclanthology.org/2026.findings-acl.492/)
6. **SmartAD: Capacity-Aligned Agent Distillation for Small Language Models.** *Guokai Tang, Feng Zhao.* ACL 2026 Findings. [[Paper]](https://aclanthology.org/2026.findings-acl.1349/)
7. **Agent Memory Distillation: Empowering Small LLM Agents with Hierarchical Teacher Memory.** *Taeil Kim, Kangsan Kim, Sung Ju Hwang.* EMNLP 2026 Findings. [[Paper]](https://aclanthology.org/2026.findings-emnlp.2407/)
8. **From Monolithic Prompts to Scaffolded Execution for Memory Agents with Small Language Models.** *Seunghan Yang, Jihwan Bang, Sungha Choi, Juntae Lee.* EMNLP 2026 Findings. [[Paper]](https://aclanthology.org/2026.findings-emnlp.968/)
9. **EffGen: Enabling Small Language Models as Capable Autonomous Agents.** *Gaurav Srivastava, Aafiya Hussain, Chi Wang, Yingyan (Celine) Lin, Xuan Wang.* ICML 2026. [[Paper]](https://openreview.net/forum?id=WUBn9uJuvj)
10. **Efficient Skill Grounding via Code Refactoring with Small Language Models.** *Sera Choi, Wonje Choi, Saehun Chun, Daehee Lee, Jooyoung Kim, Chaeun Lee, Honguk Woo.* ICML 2026. [[Paper]](https://openreview.net/forum?id=GQ4zj5YiyC)
11. **LightWM: Training-Free Hierarchical Working Memory for Small Language Model Agents.** *Ziyi Wang, Haonan Jin, Zian Wang, Wendong Wang, Lanshan Zhang.* ICML 2026. [[Paper]](https://openreview.net/forum?id=WLnpZpShzr)
12. **Student-Centered Distillation Narrows the Agentic Gap Between Small and Large LLMs.** *Yuanjie Lyu, Chengyu Wang, Jun Huang, Tong Xu.* ICML 2026. [[Paper]](https://openreview.net/forum?id=KaTYG9LGJv)
13. **PACE: Two-Timescale Self-Evolution for Small Language Model Agents.** *Chen Ling, Pei Chen, Xiangchen Guan, Jiaming Qu, Shayan Ali Akbar, Madhu Gopinathan, Erwin Cornejo.* NeurIPS 2026. [[Paper]](https://openreview.net/forum?id=oJZW5RKOB4)
14. **Progress-Aware Distillation for Mitigating Stagnation in Small Language Model Agents.** *Yuanpu Cao, Saket Sathe, Hanyu Wang, Ziyi Yin, Fenglong Ma, Jinghui Chen.* NeurIPS 2026. [[Paper]](https://openreview.net/forum?id=sJMXfTlER4)

#### SLM in Specialized Domains

1. **A Modular Approach for Clinical SLMs Driven by Synthetic Data with Pre-Instruction Tuning, Model Merging, and Clinical-Tasks Alignment.** *Jean-Philippe Corbeil, Amin Dada, Jean-Michel Attendu, Asma Ben Abacha, Alessandro Sordoni, Lucas Caccia, Francois Beaulieu, Thomas Lin, Jens Kleesiek, Paul Vozila.* ACL 2025. [[Paper]](https://aclanthology.org/2025.acl-long.950/)
2. **Knowledge-Augmented Multimodal Clinical Rationale Generation for Disease Diagnosis with Small Language Models.** *Shuai Niu, Jing Ma, Hongzhan Lin, Liang Bai, Zhihua Wang, Yida Xu, Yunya Song, Xian Yang.* ACL 2025. [[Paper]](https://aclanthology.org/2025.acl-long.540/)
3. **The Pursuit of Empathy: Evaluating Small Language Models for PTSD Dialogue Support.** *Suhas Bn, Yash Mahajan, Dominik O. Mattioli, Andrew M. Sherrill, Rosa I. Arriaga, Christopher Wiese, Saeed Abdullah.* EMNLP 2025. [[Paper]](https://aclanthology.org/2025.emnlp-main.1573/)
4. **Ro-SLM: Onboard Small Language Models for Robot Task Planning and Operation Code Generation.** *Wenhao Wang, Yanyan Li, Long Jiao, Jiawei Yuan.* ACL 2026 Findings. [[Paper]](https://aclanthology.org/2026.findings-acl.1720/)
5. **Compact Language Models with Iterative Text Refinement for Health Dialogue Summarization.** *Kellen Tan Cheng, Ganesh Ramesh, Nafiul Rashid, Geoffrey Jay Tso, Jilong Kuang.* EACL 2026. [[Paper]](https://aclanthology.org/2026.eacl-long.105/)
6. **Grammar Control for Language Learning with Sequential Monte Carlo and Small Language Models.** *Kate McCurdy, Jacob Hoover Vigly, Thomas Hikaru Clark, Karolina Stanczak, Yahya Emara, Joshua B. Tenenbaum, Alexander K. Lew, Ryan Cotterell, Timothy J. O'Donnell.* EMNLP 2026. [[Paper]](https://aclanthology.org/2026.emnlp-main.1579/)
7. **Improving Argument Saliency Coverage in Small LLMs for Long Legal Opinion Summarization via Sequence-Level Distillation.** *Mohamed Elaraby, Ahmed Elhady, Diane Litman.* EMNLP 2026. [[Paper]](https://aclanthology.org/2026.emnlp-main.1825/)
8. **Toward Cybersecurity-Expert Small Language Models.** *Matan Levi, Daniel Ohayon, Ariel Blobstein, Ravid Sa, Ian Molloy, Yair Allouche.* ICML 2026. [[Paper]](https://openreview.net/forum?id=4Ec15Uj8Nd)
9. **MedPsy: State‑of‑the‑Art Small Medical Language Models for Efficient Edge Deployment.** *Davide Vitabile, Alexandro Buffa, Akshay Prasoon Nambiar, Amril Nurman Nazir.* NeurIPS 2026. [[Paper]](https://openreview.net/forum?id=hFZMVwxkFw)
10. **OmniSimulator: Aligning Small Language Models for Authentic Heterogeneous Behavior Modeling.** *Jiawei Chen, Ruoxi Xu, Boxi Cao, Zhuoqun Li, Ruotong Pan, Zhang yunfei, Zhirui Yang, Jingyan Chen, Tingting Gao, Han Li, Yaojie Lu, Xianpei Han, Le Sun, Xiangyu Wu, Hongyu Lin.* NeurIPS 2026. [[Paper]](https://openreview.net/forum?id=qXsCWWLLPq)
11. **OptiMind: Improving Small Language Models for Optimization Modeling through Formulation Guidance and Multi-Turn Learning.** *Xinzhi Zhang, Zeyi Chen, Humishka Zope, Hugo Barbalho, Konstantina Mellou, Marco Molinaro, Janardhan Kulkarni, Ishai Menache, Sirui Li.* NeurIPS 2026. [[Paper]](https://openreview.net/forum?id=PDqLeHA8wd)

### On-device Deployment Optimization Techniques

#### Memory Efficiency Optimization

1. <u>EDGE-LLM</u>: **"EDGE-LLM: Enabling Efficient Large Language Model Adaptation on Edge Devices via Layerwise Unified Compression and Adaptive Layer Tuning and Voting"**. *Zhongzhi Yu, Zheng Wang, Yuhan Li, Haoran You, Ruijie Gao, Xiaoya Zhou, Sreenidhi Reedy Bommu, Yang Katie Zhao, Yingyan Celine Lin.*  2024. [[Paper](https://arxiv.org/abs/2406.15758)] [[Github](https://github.com/GATECH-EIC/Edge-LLM)]
2. <u>LLM-PQ</u>: **"LLM-PQ: Serving LLM on Heterogeneous Clusters with Phase-Aware Partition and Adaptive Quantization"**. *Juntao Zhao, Borui Wan, Yanghua Peng, Haibin Lin, Chuan Wu.*  2024. [[Paper](https://arxiv.org/abs/2403.01136)] [[Github](https://github.com/tonyzhao-jt/LLM-PQ?tab=readme-ov-file)]
3. <u>AWQ</u>: **"AWQ: Activation-aware Weight Quantization for LLM Compression and Acceleration"**. *Ji Lin, Jiaming Tang, Haotian Tang, Shang Yang, Wei-Ming Chen, Wei-Chen Wang, Guangxuan Xiao, Xingyu Dang, Chuang Gan, Song Han.*  MLSys 2024. [[Paper](https://arxiv.org/abs/2306.00978)] [[Github](https://github.com/mit-han-lab/llm-awq)]
4. <u>MobileAIBench</u>: **"MobileAIBench: Benchmarking LLMs and LMMs for On-Device Use Cases"**. *Rithesh Murthy, Liangwei Yang, Juntao Tan, Tulika Manoj Awalgaonkar, Yilun Zhou, Shelby Heinecke, Sachin Desai, Jason Wu, Ran Xu, Sarah Tan, Jianguo Zhang, Zhiwei Liu, Shirley Kokane, Zuxin Liu, Ming Zhu, Huan Wang, Caiming Xiong, Silvio Savaresel.*  2024. [[Paper](https://arxiv.org/abs/2406.10290)] [[Github](https://github.com/XiaoMi/mobile-ai-bench)]
5. <u>MobileLLM</u>: **"MobileLLM: Optimizing Sub-billion Parameter Language Models for On-Device Use Cases"**. *Zechun Liu, Changsheng Zhao, Forrest Iandola, Chen Lai, Yuandong Tian, Igor Fedorov, Yunyang Xiong, Ernie Chang, Yangyang Shi, Raghuraman Krishnamoorthi, Liangzhen Lai, Vikas Chandra.* ICML 2024. [[Paper](https://arxiv.org/abs/2402.14905)] [[Github](https://github.com/facebookresearch/MobileLLM)] [[HuggingFace](https://huggingface.co/papers/2402.14905)]
6. <u>EdgeMoE</u>: **"EdgeMoE: Fast On-Device Inference of MoE-based Large Language Models"**. *Rongjie Yi, Liwei Guo, Shiyun Wei, Ao Zhou, Shangguang Wang, Mengwei Xu.*  2023. [[Paper](https://arxiv.org/abs/2308.14352)] [[Github](https://github.com/sharc-lab/Edge-MoE)] 
7. <u>GEAR</u>: **"GEAR: An Efficient KV Cache Compression Recipe for Near-Lossless Generative Inference of LLM"**. *Hao Kang, Qingru Zhang, Souvik Kundu, Geonhwa Jeong, Zaoxing Liu, Tushar Krishna, Tuo Zhao.*  2024. [[Paper](https://arxiv.org/abs/2403.05527)] [[Github](https://github.com/opengear-project/GEAR)]
8. <u>DMC</u>: **"Dynamic Memory Compression: Retrofitting LLMs for Accelerated Inference"**. *Piotr Nawrot, Adrian Łańcucki, Marcin Chochowski, David Tarjan, Edoardo M. Ponti.*  2024. [[Paper](https://arxiv.org/abs/2403.09636)]
9. <u>Transformer-Lite</u>: **"Transformer-Lite: High-efficiency Deployment of Large Language Models on Mobile Phone GPUs"**. *Luchang Li, Sheng Qian, Jie Lu, Lunxi Yuan, Rui Wang, Qin Xie.*  2024. [[Paper](https://arxiv.org/abs/2403.20041)]
10. <u>LLMaaS</u>: **"LLM as a System Service on Mobile Devices"**. *Wangsong Yin, Mengwei Xu, Yuanchun Li, Xuanzhe Liu.*  2024. [[Paper](https://arxiv.org/abs/2403.11805)]
11. **Efficient Compositional Multi-tasking for On-device Large Language Models.** *Ondrej Bohdal, Mete Ozay, Jijoong Moon, Kyenghun Lee, Hyeonmok Ko, Umberto Michieli.* EMNLP 2025. [[Paper]](https://aclanthology.org/2025.emnlp-main.1429/)
12. **MobiZO: Enabling Efficient LLM Fine-Tuning at the Edge via Inference Engines.** *Lei Gao, Amir Ziashahabi, Yue Niu, Salman Avestimehr, Murali Annavaram.* EMNLP 2025. [[Paper]](https://aclanthology.org/2025.emnlp-main.1022/)
13. **KeyDiff: Key Similarity-Based KV Cache Eviction for Long-Context LLM Inference in Resource-Constrained Environments.** *Junyoung Park, Dalton Jones, Matthew Morse, Raghavv Goel, Mingu Lee, Christopher Lott.* NeurIPS 2025. [[Paper]](https://openreview.net/forum?id=uBaFH7aQnC)
14. **LLM at Network Edge: A Layer-wise Efficient Federated Fine-tuning Approach.** *Jinglong Shen, Nan Cheng, Wenchao Xu, Haozhao Wang, Yifan guo, Jiajie Xu.* NeurIPS 2025. [[Paper]](https://openreview.net/forum?id=DqRbfiTdKK)
15. **Beyond End-to-End: Dynamic Chain Optimization for Private LLM Adaptation on the Edge.** *Yebo Wu, Jingguang Li, Chunlin Tian, KaHou Tam, Zhijiang Guo, Li Li.* ACL 2026. [[Paper]](https://aclanthology.org/2026.acl-long.839/)
16. **K-Merge: Online Continual Merging of Adapters for On-device Large Language Models.** *Donald Shenaj, Ondrej Bohdal, Taha Ceritli, Mete Ozay, Pietro Zanuttigh, Umberto Michieli.* ACL 2026. [[Paper]](https://aclanthology.org/2026.acl-long.137/)
17. **VocabTailor: Dynamic Vocabulary Selection for Downstream Tasks in Small Language Models.** *Hanling Zhang, Yayu Zhou, Tongcheng Fang, Zhihang Yuan, Guohao Dai, Wanli Ouyang, Yu Wang.* ACL 2026 Findings. [[Paper]](https://aclanthology.org/2026.findings-acl.1418/)
18. **MobiEdit: Resource-efficient Knowledge Editing for Personalized On-device LLMs.** *Zhenyan Lu, Daliang Xu, Dongqi Cai, Zexi Li, WEI LIU, Jian Luan, Fangming Liu, Shangguang Wang, Mengwei Xu.* ICLR 2026. [[Paper]](https://openreview.net/forum?id=fb7yTBOV3p)
19. **EAT: Eviction-Aware Training for Long-Context LLM Inference on Edge Devices.** *Ke Chen, Xiaohui Song, Chi Xie, ZhiGuang Zhu, ZIXIAN LI, Hao-Yun Chen, Peng-Wen Chen, Chen Chen, Haonan Lu.* NeurIPS 2026. [[Paper]](https://openreview.net/forum?id=4YJpkRqrAO)

#### Runtime Efficiency Optimization

1. <u>EdgeMoE</u>: **"EdgeMoE: Fast On-Device Inference of MoE-based Large Language Models"**. *Rongjie Yi, Liwei Guo, Shiyun Wei, Ao Zhou, Shangguang Wang, Mengwei Xu.*  2023. [[Paper](https://arxiv.org/abs/2308.14352)] [[Github](https://github.com/sharc-lab/Edge-MoE)] 
2. <u>LLMCad</u>: **"LLMCad: Fast and Scalable On-device Large Language Model Inference"**. *Daliang Xu, Wangsong Yin, Xin Jin, Ying Zhang, Shiyun Wei, Mengwei Xu, Xuanzhe Liu.*  2023. [[Paper](https://arxiv.org/abs/2309.04255)]
3. <u>LinguaLinked</u>: **"LinguaLinked: A Distributed Large Language Model Inference System for Mobile Devices"**. *Junchen Zhao, Yurun Song, Simeng Liu, Ian G. Harris, Sangeetha Abdu Jyothi.*  2023 [[Paper](https://arxiv.org/abs/2312.00388)]
4. **Bitnet.cpp: Efficient Edge Inference for Ternary LLMs.** *Jinheng Wang, Hansong Zhou, Ting Song, Shijie Cao, Yan Xia, Ting Cao, Jianyu Wei, Shuming Ma, Hongyu Wang, Furu Wei.* ACL 2025. [[Paper]](https://aclanthology.org/2025.acl-long.457/)
5. **MobiLoRA: Accelerating LoRA-based LLM Inference on Mobile Devices via Context-aware KV Cache Optimization.** *Borui Li, Yitao Wang, Haoran Ma, Ligeng Chen, Jun Xiao, Shuai Wang.* ACL 2025. [[Paper]](https://aclanthology.org/2025.acl-long.1140/)
6. **CIFLEX: Contextual Instruction Flow for Sub-task Execution in Multi-Turn Interactions with a Single On-Device LLM.** *Juntae Lee, Jihwan Bang, Seunghan Yang, Simyung Chang.* EMNLP 2025. [[Paper]](https://aclanthology.org/2025.emnlp-main.533/)
7. **Grammar Pruning: Enabling Low-Latency Zero-Shot Task-Oriented Language Models for Edge AI.** *Octavian Alexandru Trifan, Jason Lee Weber, Marc Titus Trifan, Alexandru Nicolau, Alexander Veidenbaum.* EMNLP 2025. [[Paper]](https://aclanthology.org/2025.emnlp-main.858/)
8. **Sim-LLM: Optimizing LLM Inference at the Edge through Inter-Task KV Reuse.** *Ruikun Luo, Changwei Gu, Qiang He, Feifei Chen, Song Wu, Hai Jin, Yun Yang.* NeurIPS 2025. [[Paper]](https://openreview.net/forum?id=z1Cvcovlms)
9. **EdgeFormer: Latency-Aware Collaborative Multi-Head Attention of Transformer Inference in Edge Networks.** *Yiming Yao, Jianwei Niu, Bin Dai, Tao Ren.* ACL 2026. [[Paper]](https://aclanthology.org/2026.acl-long.2007/)
10. **How Do Prompt Variations Affect Energy Consumption in On-Device LLMs?** *Wei Hu, Xiaolong Tu, Dawei Chen, Yitao Chen, Kyungtae Han, Haoxin Wang.* EMNLP 2026. [[Paper]](https://aclanthology.org/2026.emnlp-main.2460/)
11. **Adaptive Fine-Tuning Scheduler for Multi-Tenant Edge LLM via Convergence-Aware Bandits.** *Yandi Li, Jianxiong Guo, Yupeng Li, Zhiqing Tang, Tian Wang, Weijia Jia.* NeurIPS 2026. [[Paper]](https://openreview.net/forum?id=JjNnUtfLn8)
12. **CECAR: Cache & Expert Co-Aware Routing Accelerates On-Device Inference of MoE LLMs.** *Byeongju Kim, Hoonki Lee, Byungjun Kim, Inyul Ra, Yongjin Kim, Yongseong Lee, Sangyeob Kim.* NeurIPS 2026. [[Paper]](https://openreview.net/forum?id=UBnFBfqZgu)
13. **Dancing in Fetters: Pareto-Optimal On-Device LLMs via Hardware Co-Design.** *Luoyang Sun, Jiwen Jiang, Yifeng Ding, Fengfa Li, Yan Song, Haifeng Zhang, Lei Ren, Kun Zhan, Chen Wei, Xie Yan, Jun Wang, Cheng Deng.* NeurIPS 2026. [[Paper]](https://openreview.net/forum?id=bR5Ck67tHh)
14. **CG-TTRL: Context-Guided Test-Time Reinforcement Learning for On-Device Large Language Models.** *Peyman Hosseini, Ondrej Bohdal, Taha Ceritli, Ignacio Castro, Matthew Purver, Mete Ozay, Umberto Michieli.* TACL 2026. [[Paper]](https://aclanthology.org/2026.tacl-1.85/)

### Benchmarks, Evaluation and Analysis of SLMs

1. **Revisiting OPRO: The Limitations of Small-Scale LLMs as Optimizers.** *Tuo Zhang, Jinyue Yuan, Salman Avestimehr.* ACL 2024 Findings. [[Paper]](https://aclanthology.org/2024.findings-acl.100/)
2. **Tending Towards Stability: Convergence Challenges in Small Language Models.** *Richard Diehl Martinez, Pietro Lesci, Paula Buttery.* EMNLP 2024 Findings. [[Paper]](https://aclanthology.org/2024.findings-emnlp.187/)
3. **Demystifying Small Language Models for Edge Deployment.** *Zhenyan Lu, Xiang Li, Dongqi Cai, Rongjie Yi, Fangming Liu, Wei Liu, Jian Luan, Xiwen Zhang, Nicholas D. Lane, Mengwei Xu.* ACL 2025. [[Paper]](https://aclanthology.org/2025.acl-long.718/)
4. **Beyond the Tip of Efficiency: Uncovering the Submerged Threats of Jailbreak Attacks in Small Language Models.** *Sibo Yi, Tianshuo Cong, Xinlei He, Qi Li, Jiaxing Song.* ACL 2025 Findings. [[Paper]](https://aclanthology.org/2025.findings-acl.885/)
5. **Small Language Models can Outperform Humans in Short Creative Writing: A Study Comparing SLMs with Humans and LLMs.** *Guillermo Marco, Luz Rello, Julio Gonzalo.* COLING 2025. [[Paper]](https://aclanthology.org/2025.coling-main.437/)
6. **Comparing Specialised Small and General Large Language Models on Text Classification: 100 Labelled Samples to Achieve Break-Even Performance.** *Branislav Pecher, Ivan Srba, Maria Bielikova.* EMNLP 2025. [[Paper]](https://aclanthology.org/2025.emnlp-main.9/)
7. **Investigating Value-Reasoning Reliability in Small Large Language Models.** *Xia Du, Shuhan Sun, Pengyuan Liu, Dong Yu.* EMNLP 2025. [[Paper]](https://aclanthology.org/2025.emnlp-main.395/)
8. **ThinkSLM: Towards Reasoning in Small Language Models.** *Gaurav Srivastava, Shuxiang Cao, Xuan Wang.* EMNLP 2025. [[Paper]](https://aclanthology.org/2025.emnlp-main.1659/)
9. **SLM-Bench: A Comprehensive Benchmark of Small Language Models on Environmental Impacts.** *Nghiem Thanh Pham, Tung Kieu, Duc Manh Nguyen, Son Ha Xuan, Nghia Duong-Trung, Danh Le-Phuoc.* EMNLP 2025 Findings. [[Paper]](https://aclanthology.org/2025.findings-emnlp.1165/)
10. **Evaluating Small Language Models for News Summarization: Implications and Factors Influencing Performance.** *Borui Xu, Yao Chen, Zeyi Wen, Weiguo Liu, Bingsheng He.* NAACL 2025. [[Paper]](https://aclanthology.org/2025.naacl-long.253/)
11. **ReTraceQA: Evaluating Reasoning Traces of Small Language Models in Commonsense Question Answering.** *Francesco Maria Molfese, Luca Moroni, Ciro Porcaro, Simone Conia, Roberto Navigli.* ACL 2026. [[Paper]](https://aclanthology.org/2026.acl-long.1798/)
12. **Can Small LLMs Learn a Robust Theory of Mind via RLVR? Investigating Generalization through the False-Belief Task.** *Sneheel Sarangi, Hanan Salam.* ACL 2026 Findings. [[Paper]](https://aclanthology.org/2026.findings-acl.2061/)
13. **Structural Inference: Interpreting Small Language Models with Susceptibilities.** *Garrett Baker, George Wang, Jesse Hoogland, Vinayak Pathak, Daniel Murfet.* ICLR 2026. [[Paper]](https://openreview.net/forum?id=J4GYMiE3JT)

### SLMs enhance LLMs

#### SLMs for LLM Calibration and Hallucination Detection

1. **Calibrating Large Language Models Using Their Generations Only.** *Dennis Ulmer, Martin Gubri, Hwaran Lee, Sangdoo Yun, Seong Joon Oh*. ACL 2024 Long, [[pdf]](https://aclanthology.org/2024.acl-long.824/) [[code]](https://github.com/parameterlab/apricot)
2. **Pareto Optimal Learning for Estimating Large Language Model Errors.** *Theodore Zhao, Mu Wei, J. Samuel Preston, Hoifung Poon*. ACL 2024 Long, [[pdf]](https://aclanthology.org/2024.acl-long.566/)
3. **The Internal State of an LLM Knows When It’s Lying.** *Amos Azaria, Tom Mitchell*. EMNLP 2023 Findings. [[pdf]](https://aclanthology.org/2023.findings-emnlp.68/)
4. **Small agent can also rock! empowering small language models as hallucination detector.** _Xiaoxue Cheng, Junyi Li, Wayne Xin Zhao, Hongzhi Zhang, Fuzheng Zhang, Di Zhang, Kun Gai, Ji-Rong Wen._ EMNLP 2024 Long. [[pdf]](https://aclanthology.org/2024.emnlp-main.809/)
5. **Reconfidencing llms from the grouping loss perspective.** _Lihu Chen, Alexandre Perez-Lebel, Fabian M. Suchanek, Gaël Varoquaux._ EMNLP 2024 Findings. [[pdf]](https://aclanthology.org/2024.findings-emnlp.85/)
6. Weijia Xu, Sweta Agrawal, Eleftheria Briakou, Marianna Martindale, and Marine Carpuat. 2023. Understanding and Detecting Hallucinations in Neural Machine Translation via Model Introspection. Transactions of the Association for Computational Linguistics 11 (2023), 546–564.


#### SLMs for LLM RAG

1. **Small Models, Big Insights: Leveraging Slim Proxy Models To Decide When and What to Retrieve for LLMs.** *Jiejun Tan, Zhicheng Dou, Yutao Zhu, Peidong Guo, Kun Fang, Ji-Rong Wen.* ACL 2024 Long.  [[pdf]](https://aclanthology.org/2024.acl-long.242/) [[code]](https://github.com/plageon/SlimPlm) [[huggingface]](https://huggingface.co/zstanjj/SlimPLM-Query-Rewriting)
2. **Self-RAG: Learning to Retrieve, Generate, and Critique through Self-Reflection.** *Akari Asai, Zeqiu Wu, Yizhong Wang, Avirup Sil, Hannaneh Hajishirzi.* ICLR 2024 Oral. [[pdf]](https://openreview.net/forum?id=hSyW5go0v8) [[huggingface]](https://huggingface.co/papers/2310.11511) [[code]](https://github.com/AkariAsai/self-rag) [[website]](https://selfrag.github.io/) [[model]](https://huggingface.co/selfrag/selfrag_llama2_7b) [[data]](https://huggingface.co/datasets/selfrag/selfrag_train_data) 
3. **LongLLMLingua: Accelerating and Enhancing LLMs in Long Context Scenarios via Prompt Compression.** *Huiqiang Jiang, Qianhui Wu, Xufang Luo, Dongsheng Li, Chin-Yew Lin, Yuqing Yang, Lili Qiu.* ICLR 2024 Workshop ME-FoMo Poster. [[pdf]](https://openreview.net/forum?id=9YvfRrpmyw) 
4. **Corrective Retrieval Augmented Generation.** *Shi-Qi Yan, Jia-Chen Gu, Yun Zhu, Zhen-Hua Ling.* arXiv 2024.1. [[pdf]](https://arxiv.org/abs/2401.15884) [[code]](https://github.com/HuskyInSalt/CRAG)
5. **Self-Knowledge Guided Retrieval Augmentation for Large Language Models.** *Yile Wang, Peng Li, Maosong Sun, Yang Liu.* EMNLP 2023 Findings. [[pdf]](https://aclanthology.org/2023.findings-emnlp.691/) [[code]](https://github.com/THUNLP-MT/SKR)
6. **In-Context Retrieval-Augmented Language Models.** *Ori Ram, Yoav Levine, Itay Dalmedigos, Dor Muhlgay, Amnon Shashua, Kevin Leyton-Brown, Yoav Shoham.* TACL 2023. [[pdf]](https://aclanthology.org/2023.tacl-1.75/) [[code]](https://github.com/AI21Labs/in-context-ralm)
7. **RA-ISF: Learning to Answer and Understand from Retrieval Augmentation via Iterative Self-Feedback.** _Liu, Yanming and Peng, Xinyue and Zhang, Xuhong and Liu, Weihao and Yin, Jianwei and Cao, Jiannan and Du, Tianyu._ ACL 2024 Findings. [[pdf]](https://aclanthology.org/2024.findings-acl.281/)
8. **Less is More: Making Smaller Language Models Competent Subgraph Retrievers for Multi-hop {KGQA}.** _Wenyu Huang, Guancheng Zhou, Hongru Wang, Pavlos Vougiouklis, Mirella Lapata, Jeff Z. Pan._ EMNLP 2024 Findings. [[pdf]](https://aclanthology.org/2024.findings-emnlp.927/)

#### SLMs for LLM Reasoning
1. _Canwen Xu, Yichong Xu, Shuohang Wang, Yang Liu, Chenguang Zhu, and Julian McAuley._ **Small models are valuable plug-ins for large language models.** ACL 2024 Findings. [[pdf]](https://aclanthology.org/2024.findings-acl.18/)
2. _Linyi Yang, Shuibai Zhang, Zhuohao Yu, Guangsheng Bao, Yidong Wang, Jindong Wang, Ruochen Xu, Wei Ye, Xing Xie, Weizhu Chen, and Yue Zhang._ **Supervised Knowledge Makes Large Language Models Better In-context Learners.** ICLR 2024 Poster. [[pdf]](https://openreview.net/forum?id=bAMPOUF227)
3. _Zhuofeng Wu, He Bai, Aonan Zhang, Jiatao Gu, VG Vydiswaran, Navdeep Jaitly, and Yizhe Zhang._  **Divide-or-Conquer? Which Part Should You Distill Your LLM?** EMNLP 2024 Findings. [[pdf]](https://aclanthology.org/2024.findings-emnlp.145/)

#### SLMs for alleviating Copyright and Privacy of LLMs
1. _Tianlin Li, Qian Liu, Tianyu Pang, Chao Du, Qing Guo, Yang Liu, and Min Lin._ **Purifying large language models by ensembling a small language model.** arXiv 2024. [[pdf]](https://arxiv.org/abs/2402.14845)

#### SLMs for extracting LLM prompts
1. _Yiming Zhang, Nicholas Carlini, and Daphne Ippolito._ **Effective Prompt Extraction from Language Models.** COLM 2024 [[pdf]](https://openreview.net/forum?id=0o95CVdNuz#discussion)
2. _Zeyang Sha and Yang Zhang._ Prompt stealing attacks against large language models. arXiv (2024). [[pdf]](https://arxiv.org/abs/2402.12959)
3. _Collin Zhang, John X Morris, and Vitaly Shmatikov._ **Extracting Prompts by Inverting LLM Outputs.** [[pdf]](https://aclanthology.org/2024.emnlp-main.819/)


#### SLMs for Fine-tuning LLMs
1. _Eric Mitchell, Rafael Rafailov, Archit Sharma, Chelsea Finn, and Christopher D Manning._ 2024. **An Emulator for Fine-tuning Large Language Models using Small Language Models.** ICLR 2024. [[pdf]](https://openreview.net/forum?id=Eo7kv0sllr)
2. _Alisa Liu, Xiaochuang Han, Yizhong Wang, Yulia Tsvetkov, Yejin Choi, and Noah A Smith._ 2024. **Tuning language models by proxy.** COLM 2024. [[pdf]](https://openreview.net/forum?id=dribhnhm1i)
3. _Dheeraj Mekala, Alex Nguyen, and Jingbo Shang._ 2024. **Smaller language models are capable of selecting instruction-tuning training data for larger language models.** ACL 2024 Findings. [[pdf]](https://aclanthology.org/2024.findings-acl.623/)
4. _Yongheng Deng, Ziqing Qiao, Ju Ren, Yang Liu, and Yaoxue Zhang._ 2023. **Mutual enhancement of large and small language models with cross-silo knowledge transfer.** arXiv 2023. [[pdf]](https://arxiv.org/abs/2312.05842)
5. **SmallToLarge (S2L): Scalable Data Selection for Fine-tuning Large Language Models by Summarizing Training Trajectories of Small Models.** _Yu Yang · Siddhartha Mishra · Jeffrey Chiang · Baharan Mirzasoleiman._ NIPS 2024 Poster. [[pdf]](https://neurips.cc/virtual/2024/poster/95679)
6. **Weak-to-Strong Search: Align Large Language Models via Searching over Small Language Models.** _Zhanhui Zhou · Zhixuan Liu · Jie Liu · Zhichen Dong · Chao Yang · Yu Qiao._ NIPS 2024 Poster. [[pdf]](https://neurips.cc/virtual/2024/poster/94341)
7. Collin Burns, Pavel Izmailov, Jan Hendrik Kirchner, Bowen Baker, Leo Gao,Le opold Aschenbrenner, Yining Chen, Adrien Ecoffet, Manas Joglekar, Jan Leike, et al. 2024. Weak-to-strong generalization: eliciting strong capabilities with weak supervision. In Proceedings of the 41st International Conference on Machine Learning. 4971–5012.
8. Ming Li, Yong Zhang, Shwai He, Zhitao Li, Hongyu Zhao, Jianzong Wang, Ning Cheng, and Tianyi Zhou. 2024. Superfiltering: Weak-to-Strong Data Filtering for Fast Instruction-Tuning. In Proceedings of the 62nd Annual Meeting of the Association for Computational Linguistics (Volume 1: Long Papers). 14255–14273.
9. Yuqing Yang, Yan Ma, and Pengfei Liu. 2024. Weak-to-Strong Reasoning. In Findings of the Association for Computational Linguistics: EMNLP 2024. 8350–8367.
10. Shaokun Zhang, Xiaobo Xia, Zhaoqing Wang, Ling-Hao Chen, Jiale Liu, Qingyun Wu, and Tongliang Liu. 2024. IDEAL: Influence-Driven Selective Annotations Empower In-Context Learners in Large Language Models. In ICLR.
11. Yucheng Zhou, Jianbing Shen, and Yu Cheng. 2024. Weak to strong generalization for large language models with multi-capabilities. In The Thirteenth International Conference on Learning Representations.
12. Jun Zhang, Jue WANG, Huan Li, Lidan Shou, Ke Chen, Yang You, Guiming Xie, Xuejian Gong, and Kunlong Zhou. 2025. Train Small, Infer Large: MemoryEfficient LoRA Training for Large Language Models. In The Thirteenth International Conference on Learning Representations. https://openreview.net/forum?id=s7DkcgpRxL
13. Shaokun Zhang, Jieyu Zhang, Jiale Liu, Linxin Song, Chi Wang, Ranjay Krishna, and Qingyun Wu. 2024. Training language model agents without modifying language models. arXiv e-prints (2024), arXiv–2402.
14. **Quantifying the Gain in Weak-to-Strong Generalization.** *Moses Charikar, Chirag Pabbaraju, Kirankumar Shiragur.* NeurIPS 2024. [[Paper]](https://proceedings.neurips.cc/paper_files/paper/2024/hash/e4a0d8aef3567f742b0794844d9b5847-Abstract-Conference.html)
15. **Theoretical Analysis of Weak-to-Strong Generalization.** *Hunter Lang, David Sontag, Aravindan Vijayaraghavan.* NeurIPS 2024. [[Paper]](https://proceedings.neurips.cc/paper_files/paper/2024/hash/5358d1e6138dff5718c5e9790f5fa593-Abstract-Conference.html)
16. **ATLANTIS: Weak-to-Strong Learning via Importance Sampling.** *Yi Liu, Guoyin Wang, Shicheng Li, Feifan Song, Xu Sun.* ACL 2025. [[Paper]](https://aclanthology.org/2025.acl-long.52/)
17. **How to Mitigate Overfitting in Weak-to-strong Generalization?** *Junhao Shi, Qinyuan Cheng, Zhaoye Fei, Yining Zheng, Qipeng Guo, Xipeng Qiu.* ACL 2025. [[Paper]](https://aclanthology.org/2025.acl-long.784/)
18. **Revisiting Weak-to-Strong Generalization in Theory and Practice: Reverse KL vs. Forward KL.** *Wei Yao, Wenkai Yang, Ziqiao Wang, Yankai Lin, Yong Liu.* ACL 2025 Findings. [[Paper]](https://aclanthology.org/2025.findings-acl.148/)
19. **Weak-to-Strong Honesty Alignment via Learning-to-Rank Supervision.** *Yunfan Xie, Lixin Zou, Dan Luo, Min Tang, Chenliang Li.* ACL 2025 Findings. [[Paper]](https://aclanthology.org/2025.findings-acl.529/)
20. **A transfer learning framework for weak to strong generalization.** *Seamus Somerstep, Felipe Maia Polo, Moulinath Banerjee, Yaacov Ritov, Mikhail Yurochkin, Yuekai Sun.* ICLR 2025. [[Paper]](https://openreview.net/forum?id=PeLLMw3wLX)
21. **MACPO: Weak-to-Strong Alignment via Multi-Agent Contrastive Preference Optimization.** *Yougang Lyu, Lingyong Yan, Zihan Wang, Dawei Yin, Pengjie Ren, Maarten de Rijke, Zhaochun Ren.* ICLR 2025. [[Paper]](https://openreview.net/forum?id=x1Okv4kbVR)
22. **Super(ficial)-alignment: Strong Models May Deceive Weak Models in Weak-to-Strong Generalization.** *Wenkai Yang, Shiqi Shen, Guangyao Shen, Wei Yao, Yong Liu, Gong Zhi, Yankai Lin