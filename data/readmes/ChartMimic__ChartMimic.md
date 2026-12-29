<div align="center">
<img src="./assets/chartmimic.png" style="width: 20%;height: 10%">
<h1> ChartMimic: Evaluating LMM's Cross-Modal Reasoning Capability via Chart-to-Code Generation </h1>
</div>

<div align="center">

![Data License](https://img.shields.io/badge/Data%20License-Apache--2.0-blue.svg)
![Code License](https://img.shields.io/badge/Code%20License-Apache--2.0-blue.svg)
![Python 3.9+](https://img.shields.io/badge/python-3.9+-blue.svg)
</div>

<div align="center">
  🌐 <a href="https://chartmimic.github.io/">Website</a> |
  🏆 <a href="https://chartmimic.github.io/">Leaderboard</a> |
  📚 <a href="https://huggingface.co/datasets/ChartMimic/ChartMimic">Data</a> |
  📃 <a href="https://arxiv.org/abs/2406.09961">Paper</a>
</div>

## 🎉 What's New

- **[2025.12.04]** ChartMimic has been adopted by Qwen3-VL as one of the benchmarks for Multi-Modal Coding. Please check the [paper](https://arxiv.org/pdf/2511.21631) for more details.
- **[2025.06.18]** 🔧 ChartMimic has been integrated into [VLMEvalKit](https://github.com/open-compass/VLMEvalKit/pull/1056). Welcome to use ChartMimic through [VLMEvalKit](https://github.com/open-compass/VLMEvalKit/pull/1056)! Special thanks to the VLMEvalKit team.
- **[2025.02.01]** 🥳 ChartMimic is accepted by ICLR 2025.
- **[2024.06.13]** 📣 ChartMimic is released.

## 🎏 Introduction

ChartMimic aims at assessing **the visually-grounded code generation capabilities** of large multimodal models (LMMs). ChartMimic utilizes information-intensive visual charts and textual instructions as inputs, requiring LMMs to generate the corresponding code for chart rendering.

ChartMimic includes **4,800 human-curated (figure, instruction, code) triplets**, which represent the authentic chart use cases found in scientific papers across various domains (e.g., Physics, Computer Science, Economics, etc.). These charts span 18 regular types and 4 advanced types, diversifying into 201 subcategories. Furthermore, we propose **multi-level evaluation metrics** to provide an automatic and thorough assessment of the output code and the rendered charts. Unlike existing code generation benchmarks, ChartMimic places emphasis on evaluating LMMs' capacity to harmonize a blend of cognitive capabilities, encompassing **visual understanding, code generation, and cross-modal reasoning**.

<div align="center">
<img src="./assets/framework.jpg" style="width: 100%;height: 100%">
</div>

## 📂 Repository Structure

```text
ChartMimic/
├── assets/                   # Figures and font setup instructions
├── chart2code/               # Core Python package
│   ├── agents/               # Prompting & judge agents (Direct, HintEnhanced, Scaffold, SelfRevision, Edit, GPT4Evaluation)
│   ├── common/               # Path resolution and component registry
│   ├── data/                 # Dataset loaders and O(1) ChartMetadataStore
│   ├── llm/                  # Lazy-loaded wrappers for proprietary and open-weight LMMs
│   ├── prompts/              # Prompt templates (JSON)
│   ├── tasks/                # Generation and evaluation task runners with sharded multiprocessing
│   ├── utils/
│   │   ├── data_process/     # Dot-matrix overlay utilities for Scaffold prompting
│   │   ├── evaluator/        # Low-level Text, Layout, Chart Type, and CIEDE2000 Color evaluators
│   │   ├── logging/          # Structured logger
│   │   ├── post_process/     # Code extraction, headless execution, and PDF-to-PNG rendering
│   │   └── summarize_results.py
│   └── main.py               # CLI entry point
├── data/
│   ├── metadata/             # Canonical figure dimensions & instructions (ICLR 2025, 2,400 each)
│   └── legacy/               # Legacy v1 metadata (500 each)
├── eval_configs/
│   ├── models.yaml           # Single source of truth for all model configurations
│   ├── direct/               # Direct Mimic generation & evaluation configs
│   └── customized/           # Customized Mimic generation & evaluation configs
├── scripts/
│   ├── direct_mimic/         # End-to-end shell scripts for Direct Mimic
│   ├── customized_mimic/     # End-to-end shell scripts for Customized Mimic
│   └── summarize_results.py  # Metrics aggregation CLI
├── tests/                    # Unit test suite
├── pyproject.toml            # Standard PEP 621 package specification
└── environment.yaml          # Conda environment specification
```

## 🚀 Quick Start

> Kind Note: ChartMimic has also been integrated into [VLMEvalKit](https://github.com/open-compass/VLMEvalKit/pull/1056).

### 1. Setup Environment

Install via Conda or editable `pip`:

```shell
# Option A: Conda environment
conda env create -f environment.yaml
conda activate chartmimic
pip install -e . --no-deps

# Option B: pip (install core + optional API/local model extras)
pip install -e ".[api]"        # Proprietary APIs (OpenAI, Anthropic, Gemini)
pip install -e ".[local]"      # Open-weight Transformers models
```

Configure API keys in a `.env` file at the repository root (note: `PROJECT_PATH` is auto-detected if omitted):

```shell
OPENAI_API_KEY=${YOUR_OPENAI_API_KEY}
OPENAI_BASE_URL=${YOUR_OPENAI_BASE_URL}   # optional
ANTHROPIC_API_KEY=${YOUR_ANTHROPIC_API_KEY}
GOOGLE_API_KEY=${YOUR_GOOGLE_API_KEY}
```

### 2. Download Data

```shell
mkdir -p dataset
wget https://huggingface.co/datasets/ChartMimic/ChartMimic/resolve/main/dataset-iclr.tar.gz
tar -xzvf dataset-iclr.tar.gz -C dataset
```

### 3. Evaluate Models

#### Task 1: Direct Mimic

```shell
# Step 1: Generate chart code (defaults to gpt-4o; pass any model key from eval_configs/models.yaml)
bash scripts/direct_mimic/run_generation.sh gpt-4o

# Step 2: Extract & execute generated code and render PDF/PNG charts
bash scripts/direct_mimic/run_code.sh gpt-4o

# Step 3: Compute low-level scores (Text, Layout, Chart Type, Color)
bash scripts/direct_mimic/run_evaluation_lowlevel.sh gpt-4o

# Step 4: Compute high-level GPT-4o visual similarity scores
bash scripts/direct_mimic/run_evaluation_highlevel.sh gpt-4o

# Step 5: Summarize all metrics as a Markdown / JSON / CSV table
python3 scripts/summarize_results.py --task direct --benchmark_size 600
```

#### Task 2: Customized Mimic

```shell
bash scripts/customized_mimic/run_generation.sh gpt-4o
bash scripts/customized_mimic/run_code.sh gpt-4o
bash scripts/customized_mimic/run_evaluation_lowlevel.sh gpt-4o
bash scripts/customized_mimic/run_evaluation_highlevel.sh gpt-4o
python3 scripts/summarize_results.py --task customized --benchmark_size 600
```

#### Supported LMMs

All proprietary and open-weight models evaluated in the ICLR 2025 paper are configured in [`eval_configs/models.yaml`](eval_configs/models.yaml), including `gpt-4o`, `gpt-4-vision-preview`, `claude-3-opus-20240229`, `gemini-pro-vision`, `InternVL2-Llama3-76B`, `InternVL2-26B`, `InternVL2-8B`, `InternVL2-4B`, `InternVL2-2B`, `InternVL-Chat-V1-5`, `cogvlm2-llama3-chat-19B`, `MiniCPM-Llama3-V-2_5`, `Phi-3-vision-128k-instruct`, `deepseek-vl-7b-chat`, `Qwen-VL-Chat`, `idefics2-8b`, `llava-v1.6-34b-hf`, `llava-v1.6-mistral-7b-hf`, `llava-v1.6-vicuna-13b-hf`, `llava-v1.6-vicuna-7b-hf`, `llava-1.5-13b-hf`, and `llava-1.5-7b-hf`.

## 📚 Data

### [ICLR 2025 Version (v2)](https://arxiv.org/abs/2406.09961v2)

```shell
mkdir -p dataset
wget https://huggingface.co/datasets/ChartMimic/ChartMimic/resolve/main/dataset-iclr.tar.gz
tar -xzvf dataset-iclr.tar.gz -C dataset
```

Explore the dataset interactively on Hugging Face: 🤗 [ChartMimic](https://huggingface.co/datasets/ChartMimic/ChartMimic).

```text
dataset/
├── customized_1800/
├── customized_600/
├── direct_1800/
└── direct_600/
```

### [Legacy Version (v1)](https://arxiv.org/abs/2406.09961v1)

⚠️ For reproducing the original 500-sample v1 benchmark, set `legacy: true` in your agent config to load metadata from [`data/legacy/`](data/legacy/) and pass `--benchmark_size 500` when summarizing results:

```shell
mkdir -p dataset
wget https://huggingface.co/datasets/ChartMimic/ChartMimic/resolve/main/dataset-old.tar.gz
tar -xzvf dataset-old.tar.gz -C dataset
```

## 🧪 Running Tests

```shell
python3 -m unittest discover -s tests -v
```

## 💬 Citation

If you find this repository useful, please consider starring and citing our paper:

```bibtex
@inproceedings{yang2025chartmimic,
  title={ChartMimic: Evaluating LMM's Cross-Modal Reasoning Capability via Chart-to-Code Generation},
  author={Yang, Cheng and Shi, Chufan and Liu, Yaxin and Shui, Bo and Wang, Junjie and Jing, Mohan and Xu, Linran and Zhu, Xinyu and Li, Siheng and Zhang, Yuxiang and Liu, Gongye and Nie, Xiaomei and Cai, Deng and Yang, Yujiu},
  booktitle={International Conference on Learning Representations (ICLR)},
  year={2025}
}
```

## 📌 License

[![Apache-2.0 license](https://img.shields.io/badge/Code%20License-Apache--2.0-blue.svg)](https://www.apache.org/licenses/LICENSE-2.0)

The ChartMimic data and codebase are licensed under the [Apache-2.0 License](https://www.apache.org/licenses/LICENSE-2.0).

## 🎙️ Acknowledgements

We would like to express our gratitude to [AgentBoard](https://github.com/hkust-nlp/AgentBoard) for inspiration on the initial project framework.
