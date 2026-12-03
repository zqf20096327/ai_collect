# Secret Leak Detection in Software Issue Reports using LLMs: A Comprehensive Evaluation

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.17430335.svg)](https://doi.org/10.5281/zenodo.17430335)

## Overview

This repository contains the replication package for our MSR 2026 paper [**"Secret Leak Detection in Software Issue Reports using LLMs: A Comprehensive Evaluation"**](https://doi.org/10.1145/3793302.3793348) ([arXiv:2410.23657](https://arxiv.org/abs/2410.23657)). This work presents a comprehensive study on detecting accidentally exposed secrets (API keys, tokens, credentials) in GitHub issue reports using Large Language Models.

**Related work:** [secrets-in-code](https://github.com/LLM4Secrets/secrets-in-code) applies the same regex + LLM approach to secrets in source code (ESEM 2025). [IssueGuard](https://github.com/disa-lab/IssueGuard) builds on this work: a Chrome extension and command-line tool that flag secrets in GitHub issue reports in real time (FSE 2026 tool paper).

## Abstract

In the digital era, accidental exposure of sensitive information such as API keys, tokens, and credentials is a growing security threat. While most prior work focuses on detecting secrets in source code, leakage in software issue reports remains largely unexplored. This study fills that gap through a large-scale analysis and a practical detection pipeline for exposed secrets in GitHub issues. 

Our pipeline combines regular expression–based extraction with large language model (LLM)–based contextual classification to detect real secrets and reduce false positives. We build a benchmark of **54,148 instances** from public GitHub issues, including **5,881 manually verified true secrets**. Using this dataset, we evaluate entropy-based baselines and keyword heuristics used by prior secret detection tools, classical machine learning, deep learning, and LLM-based methods.

### Key Findings

- **Regex and entropy-based approaches** achieve high recall but poor precision
- **Smaller models** (CodeBERT, XL-Net) greatly improve performance (**F1 = 92.70%**)
- **Proprietary models** (GPT-4o) perform moderately in few-shot settings (**F1 = 80.13%**)
- **Fine-tuned open-source LLMs** (Qwen, LLaMA) achieve up to **94.49% F1**
- **Real-world validation** on 178 GitHub repositories achieves **F1 = 0.82**

## Repository Structure

> **The data and results are not stored in this repository.**
> - `Data/` is in the [Zenodo package](https://doi.org/10.5281/zenodo.17430335). Download it and place `Data/` at the root of this repository.
> - `Results/` (prediction files for every model) is on [Google Drive](https://drive.google.com/drive/folders/1QQ9XltpERkJre-vYXWhSQUYDPg17cvXB).
>
> Both folders appear in the tree below so you can see where they go. They are listed in `.gitignore` so they are not committed by accident.

```
├── Data/                          # Not in this repo: download from Zenodo
│   ├── main_data.csv             # Main dataset with 54,148 instances
│   ├── train.csv                 # Training split
│   ├── val.csv                   # Validation split
│   ├── test.csv                  # Test split
│   ├── test_wild.csv             # In-the-wild test data (178 repos)
│   └── CODING_GUIDELINES.md
│
├── Data-Handling/                 # Data collection and preprocessing
│   ├── Dataset_Generation_labelled.ipynb
│   ├── inspect_labelled_reports.ipynb
│   ├── Fetching/                 # Data collection scripts
│   │   ├── crawler-1.py
│   │   ├── crawler-2.py
│   │   ├── fetch_real_repo_issues_and_scan.py
│   │   └── github_repo_urls.txt
│   └── Analysis/                 # Data analysis and visualization
│       ├── analyze_trends.py
│       ├── custom_visualizations.py
│       └── visualize_trends.py
│
├── Baselines/                     # Baseline methods
│   ├── regex+entropy.ipynb       # Regex + Entropy baseline
│   ├── regex+entropy+keyword+heuristic.ipynb
│   ├── handcrafted_features_classifier.py
│   └── textcnn_ensemble.py       # TextCNN ensemble model
│
├── Model/                         # LLM-based detection models
│   ├── bert_training.ipynb       # BERT/CodeBERT training
│   ├── bert_inference.ipynb
│   ├── llama_training.ipynb      # LLaMA fine-tuning
│   ├── llama_inference.ipynb
│   ├── qwen_training.ipynb       # Qwen fine-tuning
│   ├── qwen_inference.ipynb
│   ├── mistral_training.ipynb    # Mistral fine-tuning
│   ├── mistral_inference.ipynb
│   ├── gemma_training.ipynb      # Gemma fine-tuning
│   ├── gemma_inference.ipynb
│   ├── deepseek_training.ipynb   # DeepSeek fine-tuning
│   ├── deepseek_inference.ipynb
│   ├── gpt.py                    # GPT-4o evaluation
│   ├── gemini.py                 # Gemini evaluation
│   ├── requirements.txt
│   └── README.md
│
├── Results/                       # Not in this repo: on Google Drive
│   ├── regex_entropy_predictions.csv
│   ├── regex_entropy_keyword_heuristic_predictions.csv
│   ├── decision_tree.csv
│   ├── logistic_regression.csv
│   ├── naive_bayes.csv
│   ├── random_forest.csv
│   ├── svm.csv
│   ├── k-nearest_neighbors.csv
│   ├── llama.csv                 # LLaMA fine-tuned results
│   ├── qwen.csv                  # Qwen fine-tuned results
│   ├── mistral.csv               # Mistral fine-tuned results
│   ├── gpt4o_zs.csv              # GPT-4o zero-shot results
│   ├── gpt4o_fs.csv              # GPT-4o few-shot results
│   ├── gemini_zs.csv             # Gemini zero-shot results
│   ├── gemini_fs.csv             # Gemini few-shot results
│   ├── albert-base-v2test_predictions.csv
│   ├── bert-base-casedtest_predictions.csv
│   ├── bert-base-uncasedtest_predictions.csv
│   ├── distilbert-base-casedtest_predictions.csv
│   ├── distilbert-base-uncasedtest_predictions.csv
│   ├── funnel-transformer_mediumtest_predictions.csv
│   ├── google_bigbird-roberta-basetest_predictions.csv
│   ├── google_electra-base-discriminatortest_predictions.csv
│   ├── microsoft_codebert-basetest_predictions.csv
│   ├── roberta-basetest_predictions.csv
│   ├── xlnet-base-casedtest_predictions.csv
│   └── test_metrics.txt          # Aggregated metrics for all models
│
├── Survey/                        # Motivational survey data
│   ├── Motivation Survey.pdf     # Survey questionnaire and responses
│   └── Motivational survey.xlsx  # Survey data in spreadsheet format
│
├── presentation_slide.pdf         # Presentation slides
├── requirements.txt               # Pinned Python dependencies
├── CITATION.cff
└── LICENSE
```

## Requirements

### Software Dependencies

```bash
# Python 3.8+
pip install torch transformers pandas numpy scikit-learn
pip install jupyter notebook
pip install matplotlib seaborn

# For proprietary models
pip install openai google-generativeai
```

Pinned versions are in `requirements.txt` and `Model/requirements.txt` (`pip install -r requirements.txt`).

## Dataset

Our dataset contains 54,148 instances extracted from public GitHub issues:
- **5,881 manually verified true secrets**
- **48,267 false positives** (strings that look like secrets but aren't)
- Covers multiple secret types: API keys, tokens, passwords, credentials, etc.
- You can access the full replication package (dataset and source codes) [here](https://doi.org/10.5281/zenodo.17430335). 

The dataset files are in the `Data/` folder of the [Zenodo package](https://doi.org/10.5281/zenodo.17430335), not in this repository. They are split into:
- Training set: `Data/train.csv`
- Validation set: `Data/val.csv`
- Test set: `Data/test.csv`
- In-the-wild test set: `Data/test_wild.csv` (178 real repositories)

## Replication Instructions

The notebooks in `Model/` read `../Data/*.csv`, so they work once `Data/` is at the repository root. The baseline scripts, `Model/gpt.py` and `Model/gemini.py` read `train.csv` / `test.csv` from the working directory, and `Baselines/handcrafted_features_classifier.py` uses a hardcoded absolute path. Point them at `Data/` before running.

### Baseline Methods

#### Regex + Entropy
```bash
jupyter notebook Baselines/regex+entropy.ipynb
```

#### Regex + Entropy + Keywords + Heuristics
```bash
jupyter notebook Baselines/regex+entropy+keyword+heuristic.ipynb
```

#### Handcrafted Features Classifier
```bash
python Baselines/handcrafted_features_classifier.py
```

#### TextCNN Ensemble
```bash
python Baselines/textcnn_ensemble.py
```

### Fine-tuned Models

#### BERT/CodeBERT
```bash
# Training
jupyter notebook Model/bert_training.ipynb

# Inference
jupyter notebook Model/bert_inference.ipynb
```

#### Open-Source LLMs (LLaMA, Qwen, Mistral, Gemma, DeepSeek)

Each model has a training and inference notebook:
```bash
# Example for LLaMA
jupyter notebook Model/llama_training.ipynb
jupyter notebook Model/llama_inference.ipynb

# Similar for Qwen, Mistral, Gemma, DeepSeek
```

### Proprietary Models (Few-Shot)

#### GPT-4o
```bash
# Set your OpenAI API key
export OPENAI_API_KEY="your-api-key"
python Model/gpt.py
```

#### Gemini
```bash
# Set your Google API key
export GOOGLE_API_KEY="your-api-key"
python Model/gemini.py
```

## Results

| Model Type | Model | F1 Score | Precision | Recall |
|-----------|-------|----------|-----------|--------|
| Baseline | Regex + Entropy | - | Low | High |
| Small Model | CodeBERT | 92.70% | - | - |
| Small Model | XL-Net | 92.70% | - | - |
| Proprietary (Few-shot) | GPT-4o | 80.13% | - | - |
| Fine-tuned LLM | Qwen | 94.49% | - | - |
| Fine-tuned LLM | LLaMA | 94.49% | - | - |
| **In-the-Wild** | Best Model | **82.00%** | - | - |

Detailed prediction results for all models are in the `Results/` folder on [Google Drive](https://drive.google.com/drive/folders/1QQ9XltpERkJre-vYXWhSQUYDPg17cvXB). They are not included in this repository or in the Zenodo package. Each CSV file contains the model's predictions on the test set with corresponding ground truth labels and confidence scores.

## Data Collection

### Fetching GitHub Issues

The repository includes scripts to collect GitHub issues:

```bash
# Crawler scripts
python Data-Handling/Fetching/crawler-1.py
python Data-Handling/Fetching/crawler-2.py

# Fetch and scan real repositories
python Data-Handling/Fetching/fetch_real_repo_issues_and_scan.py
```

### Data Analysis

```bash
# Analyze trends in the dataset
python Data-Handling/Analysis/analyze_trends.py

# Generate visualizations
python Data-Handling/Analysis/visualize_trends.py
python Data-Handling/Analysis/custom_visualizations.py
```

## Detection Pipeline

Our detection pipeline consists of two stages:

1. **Extraction Stage**: Use regex patterns to extract potential secrets from issue text
2. **Classification Stage**: Use LLMs to classify whether extracted strings are real secrets

This two-stage approach significantly reduces false positives while maintaining high recall.

## Citation

If you use this code or data in your research, please cite our paper:

```bibtex
@inproceedings{ahmed2026secretleakdetection,
  author        = {Ahmed, Sadif and Rahman, Md Nafiu and Wahab, Zahin and Uddin, Gias and Shahriyar, Rifat},
  title         = {Secret Leak Detection in Software Issue Reports using {LLMs}: A Comprehensive Evaluation},
  booktitle     = {Proceedings of the 23rd International Conference on Mining Software Repositories (MSR '26)},
  publisher     = {ACM},
  year          = {2026},
  pages         = {169--180},
  doi           = {10.1145/3793302.3793348},
  eprint        = {2410.23657},
  archivePrefix = {arXiv},
  primaryClass  = {cs.SE}
}
```

Earlier preprint versions of this paper were titled *Secret Breach Prevention in Software Issue Reports*.

## License

The code in this repository is released under the [MIT License](LICENSE). The dataset in the [Zenodo package](https://doi.org/10.5281/zenodo.17430335) is published under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).

---

**Note**: This repository is for research purposes. The dataset contains only publicly available information from GitHub issues that were already exposed at the time of collection.

