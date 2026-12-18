<div align="center">

# Time Series Forecasting and Deep Learning

A curated, searchable list of deep learning papers and resources for time series forecasting.

[![GitHub Repo stars](https://img.shields.io/github/stars/DaoSword/Time-Series-Forecasting-and-Deep-Learning?style=flat-square)](https://github.com/DaoSword/Time-Series-Forecasting-and-Deep-Learning/stargazers)
[![GitHub forks](https://img.shields.io/github/forks/DaoSword/Time-Series-Forecasting-and-Deep-Learning?style=flat-square)](https://github.com/DaoSword/Time-Series-Forecasting-and-Deep-Learning/forks)
[![Papers](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fdaosword.github.io%2FTime-Series-Forecasting-and-Deep-Learning%2Fpapers.json&query=%24.papers.length&label=papers&color=3157d5&style=flat-square)](https://daosword.github.io/Time-Series-Forecasting-and-Deep-Learning/)
[![GitHub last commit](https://img.shields.io/github/last-commit/DaoSword/Time-Series-Forecasting-and-Deep-Learning?style=flat-square)](https://github.com/DaoSword/Time-Series-Forecasting-and-Deep-Learning/commits/main)
[![License: CC BY 4.0](https://img.shields.io/badge/license-CC%20BY%204.0-lightgrey?style=flat-square)](LICENSE)
[![PRs welcome](https://img.shields.io/badge/PRs-welcome-brightgreen?style=flat-square)](CONTRIBUTING.md)

**[Search the papers](https://daosword.github.io/Time-Series-Forecasting-and-Deep-Learning/)** · [Start here](#Start-Here) · [Papers](#Papers) · [Libraries](#Libraries) · [Datasets](#Datasets) · [Contribute](#Contributing)

<a href="https://daosword.github.io/Time-Series-Forecasting-and-Deep-Learning/">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/website-dark.png" />
    <source media="(prefers-color-scheme: light)" srcset="assets/website-light.png" />
    <img alt="The website, searching the papers for foundation model" src="assets/website-light.png" width="860" />
  </picture>
</a>

</div>

## What Is Here

- **Papers from 2017 to today**, newest first. Each one has its first author and date, and where they exist its publication venue and official code.
- **A [website](https://daosword.github.io/Time-Series-Forecasting-and-Deep-Learning/)** that searches the papers by keyword and filters them by year, venue and code availability.
- **A [reading path](#Start-Here)** through the papers that shaped the field, for anyone new to it.
- **More than papers:** [benchmarks](#Benchmarks), [libraries](#Libraries), [datasets](#Datasets), [courses](#Courses), [books](#Books), [competitions](#Competitions) and [tutorials](#Tutorials).
- **Open data:** the paper list is one file, [`data/papers.yaml`](data/papers.yaml), also served as [JSON](https://daosword.github.io/Time-Series-Forecasting-and-Deep-Learning/papers.json). Duplicates are rejected when a paper is added, and every link is checked weekly.

If the list helps your work, a star helps other people find it.

## Table of Contents

- [Scope](#Scope)
- [Start Here](#Start-Here)
- [Applications](#Applications)
- [Benchmarks](#Benchmarks)
- [Papers](#Papers)
  - [2026](#2026)
  - [2025](#2025)
  - [2024](#2024)
  - [2023](#2023)
  - [2022](#2022)
  - [2021](#2021)
  - [2020](#2020)
  - [2019](#2019)
  - [2018](#2018)
  - [2017](#2017)
- [Blogs](#Blogs)
- [Competitions](#Competitions)
- [Courses](#Courses)
- [Libraries](#Libraries)
- [Datasets](#Datasets)
- [Books](#Books)
- [Repositories](#Repositories)
- [Tutorials](#Tutorials)
- [Contributing](#Contributing)
- [License](#License)

## Scope

This collection primarily focuses on time series forecasting. It also covers adjacent time series tasks, including anomaly detection, classification, imputation, generation, and representation learning.

## Start Here

A short reading path through the papers that shaped deep learning for time series forecasting, oldest first within each group. All of them are in the [paper list](#Papers) below. The selection is a judgment call, so open an issue if something important is missing.

### Foundations

- [DeepAR: Probabilistic Forecasting with Autoregressive Recurrent Networks](https://arxiv.org/abs/1704.04110) `IJF 2020`

  - `DeepAR` is an autoregressive recurrent network, trained across many related series, that outputs a full predictive distribution instead of a point forecast.

- [N-BEATS: Neural basis expansion analysis for interpretable time series forecasting](https://arxiv.org/abs/1905.10437) `ICLR 2020`

  - `N-BEATS` is a deep stack of fully connected blocks with backward and forward residual links. It showed that a pure deep learning model with no time-series-specific components could beat the winner of the M4 competition.

- [Temporal Fusion Transformers for Interpretable Multi-horizon Time Series Forecasting](https://arxiv.org/abs/1912.09363) `IJF 2021`

  - `TFT` combines recurrent layers and attention for multi-horizon forecasting with static covariates and known future inputs, and shows which variables and time steps drive a forecast.

### Transformers for long-horizon forecasting

- [Informer: Beyond Efficient Transformer for Long Sequence Time-Series Forecasting](https://arxiv.org/abs/2012.07436) `AAAI 2021`

  - `Informer` makes Transformers practical for long sequences with ProbSparse attention and a decoder that predicts the whole horizon in one pass. It also introduced the ETT datasets that most later papers evaluate on.

- [Autoformer: Decomposition Transformers with Auto-Correlation for Long-Term Series Forecasting](https://arxiv.org/abs/2106.13008) `NeurIPS 2021`

  - `Autoformer` builds trend-seasonal decomposition into the network and replaces self-attention with an Auto-Correlation mechanism that connects similar sub-series.

- [A Time Series is Worth 64 Words: Long-term Forecasting with Transformers](https://arxiv.org/abs/2211.14730) `ICLR 2023`

  - `PatchTST` uses patches of a series as tokens and processes every channel independently with shared weights. Both ideas became standard in later models, including foundation models.

- [iTransformer: Inverted Transformers Are Effective for Time Series Forecasting](https://arxiv.org/abs/2310.06625) `ICLR 2024`

  - `iTransformer` inverts the usual design: the whole series of each variate becomes one token, so attention models the relations between variates and a feed-forward network models each series.

### Linear, MLP and convolutional models

- [Are Transformers Effective for Time Series Forecasting?](https://arxiv.org/abs/2205.13504) `AAAI 2023`

  - `DLinear`, a one-layer linear model with trend-seasonal decomposition, beat the Transformer forecasters of its time on the standard long-term benchmarks and reset what counts as a baseline.

- [TimesNet: Temporal 2D-Variation Modeling for General Time Series Analysis](https://arxiv.org/abs/2210.02186) `ICLR 2023`

  - `TimesNet` folds a series into 2D tensors along its main periods and applies 2D convolutions, as one backbone for forecasting, imputation, classification and anomaly detection.

- [Long-term Forecasting with TiDE: Time-series Dense Encoder](https://arxiv.org/abs/2304.08424) `TMLR 2023`

  - `TiDE` is an MLP encoder-decoder that handles covariates and matches Transformer models on long-term forecasting at a fraction of the cost.

- [TimeMixer: Decomposable Multiscale Mixing for Time Series Forecasting](https://arxiv.org/abs/2405.14616) `ICLR 2024`

  - `TimeMixer` is an all-MLP model that decomposes a series at several sampling scales and mixes the seasonal and trend parts across them.

### Diffusion models

- [Autoregressive Denoising Diffusion Models for Multivariate Probabilistic Time Series Forecasting](https://arxiv.org/abs/2101.12072) `ICML 2021`

  - `TimeGrad` is an early diffusion model for forecasting: it samples each time step from a denoising diffusion process conditioned on the state of a recurrent network.

- [CSDI: Conditional Score-based Diffusion Models for Probabilistic Time Series Imputation](https://arxiv.org/abs/2107.03502) `NeurIPS 2021`

  - `CSDI` is a score-based diffusion model conditioned on the observed values, built for probabilistic imputation and also usable for forecasting.

### Foundation models

- [Lag-Llama: Towards Foundation Models for Probabilistic Time Series Forecasting](https://arxiv.org/abs/2310.08278)

  - `Lag-Llama` is a decoder-only Transformer that uses lagged values as covariates and is pretrained on a large corpus of series for zero-shot probabilistic forecasting.

- [A decoder-only foundation model for time-series forecasting](https://arxiv.org/abs/2310.10688) `ICML 2024`

  - `TimesFM` is a patched decoder-only model from Google, pretrained on real and synthetic series, whose zero-shot forecasts come close to models trained on each dataset.

- [Unified Training of Universal Time Series Forecasting Transformers](https://arxiv.org/abs/2402.02592) `ICML 2024`

  - `Moirai` is a masked encoder that handles any number of variates and any frequency in one model, trained on the LOTSA archive released with it.

- [MOMENT: A Family of Open Time-series Foundation Models](https://arxiv.org/abs/2402.03885) `ICML 2024`

  - `MOMENT` is a family of open pretrained models for forecasting, classification, anomaly detection and imputation, released with the Time Series Pile of public data they are trained on.

- [Chronos: Learning the Language of Time Series](https://arxiv.org/abs/2403.07815) `TMLR 2024`

  - `Chronos` turns values into tokens by scaling and quantization and trains T5 language model architectures on them, with synthetic series added to the training data.

- [Time-MoE: Billion-Scale Time Series Foundation Models with Mixture of Experts](https://arxiv.org/abs/2409.16040) `ICLR 2025`

  - `Time-MoE` is a decoder-only family with a sparse mixture of experts, pretrained on Time-300B, a corpus of more than 300 billion time points.

- [Chronos-2: From Univariate to Universal Forecasting](https://arxiv.org/abs/2510.15821)

  - `Chronos-2` extends Chronos from univariate series to multivariate series and covariates, which it handles zero-shot through in-context learning.

### Language models for forecasting

- [One Fits All:Power General Time Series Analysis by Pretrained LM](https://arxiv.org/abs/2302.11939) `NeurIPS 2023`

  - `GPT4TS` keeps the self-attention and feed-forward layers of a pretrained GPT-2 frozen and fine-tunes the rest, as one backbone for the main time series tasks.

- [Time-LLM: Time Series Forecasting by Reprogramming Large Language Models](https://arxiv.org/abs/2310.01728) `ICLR 2024`

  - `Time-LLM` reprograms patches of a series into text prototypes and adds a prompt prefix, so that a frozen language model produces the forecast.

- [Large Language Models Are Zero-Shot Time Series Forecasters](https://arxiv.org/abs/2310.07820) `NeurIPS 2023`

  - `LLMTime` encodes numbers as strings of digits, so that GPT-3 and LLaMA-2 forecast zero-shot by continuing the text.

- [Are Language Models Actually Useful for Time Series Forecasting?](https://arxiv.org/abs/2406.16964) `NeurIPS 2024`

  - An ablation study of forecasters built on language models: removing the language model, or replacing it with a basic attention layer, does not hurt the results and often improves them.

### Surveys and benchmarks

- [Transformers in Time Series: A Survey](https://arxiv.org/abs/2202.07125) `IJCAI 2023`

  - Reviews Transformer variants for time series, by how they change the network and by the task they are applied to.

- [Foundation Models for Time Series Analysis: A Tutorial and Survey](https://arxiv.org/abs/2403.14735) `KDD 2024`

  - Organizes foundation models for time series by architecture, pre-training, adaptation and data modality.

- [TFB: Towards Comprehensive and Fair Benchmarking of Time Series Forecasting Methods](https://arxiv.org/abs/2403.20150) `VLDB 2024`

  - `TFB` compares statistical, machine learning and deep learning methods on univariate and multivariate datasets in one pipeline built to avoid common evaluation pitfalls.

- [Deep Time Series Models: A Comprehensive Survey and Benchmark](https://arxiv.org/abs/2407.13278) `TPAMI 2026`

  - Reviews deep time series models by basic module and architecture, and benchmarks them across tasks with the Time Series Library (`TSLib`).

## Applications

- [TimeGPT](https://docs.nixtla.io/)

  - Nixtla’s `TimeGPT` is a generative pre-trained forecasting model for time series data.

## Benchmarks

- [FinTSB: A Comprehensive and Practical Benchmark for Financial Time Series Forecasting](https://github.com/TongjiFinLab/FinTSB)

  - `FinTSB` is a comprehensive and practical financial time series benchmark.

- [GIFT-Eval Time Series Forecasting Leaderboard](https://huggingface.co/spaces/Salesforce/GIFT-Eval)

  -  `GIFT-Eval` is a pioneering benchmark aimed at promoting evaluation across diverse datasets.

- [It's TIME: Towards the Next Generation of Time Series Forecasting Benchmarks](https://github.com/zqiao11/TIME)

  - `TIME` is a task-centric time series forecasting benchmark comprising various fresh datasets, tailored for zero-shot TSFM evaluation.

- [QuitoBench — A High-Quality Open Time Series Forecasting Benchmark](https://hq-bench.github.io/quito/)

  - `QuitoBench` is an evaluation benchmark with balanced coverage across eight trend×seasonality×forecastability (TSF) regimes—a difficulty-centric design that captures forecasting-relevant properties rather than application-defined domain labels.

## Papers

<!-- PAPERS_START -->
<!-- Generated from data/papers.yaml by scripts/build_readme.py. Do not edit this section by hand. -->
**Paper count:** **641**

| Year | Papers |
| --- | ---: |
| 2026 | 40 |
| 2025 | 132 |
| 2024 | 180 |
| 2023 | 136 |
| 2022 | 72 |
| 2021 | 44 |
| 2020 | 10 |
| 2019 | 17 |
| 2018 | 5 |
| 2017 | 5 |
| **Total** | **641** |

### 2026

- [TimePrune: Budgeted Temporal Pruning for Efficient Multimodal Time Series Analysis](https://aclanthology.org/2026.emnlp-main.805/) `EMNLP 2026`

  - 24 Oct 2026, Chenghao Liu, et al.

  - [[Official Code - TimePrune](https://github.com/coenliu/timeprune)]

- [DiffPTS: Rethinking Diffusion ELBO for Probabilistic Time Series Forecasting](https://arxiv.org/abs/2609.32363) `NeurIPS 2026`

  - 14 Oct 2026, Weiwei Ye, et al.

  - [[Official Code - DiffPTS](https://github.com/wwy155/DiffPTS)]

- [DistDF: Time-Series Forecasting Needs Joint-Distribution Wasserstein Alignment](https://arxiv.org/abs/2510.24574) `ICLR 2026`

  - 06 Oct 2026, Hao Wang, et al.

  - [[Official Code - DistDF](https://github.com/Master-PLC/DistDF)]

- [Learning the Context of Errors: Black-Box Online Adaptation of Time Series Foundation Models](https://arxiv.org/abs/2606.14222) `NeurIPS 2026`

  - 03 Oct 2026, Xilin Dai, et al.

  - [[Official Code - ORCA](https://github.com/Fifthky/ORCA)]

- [MetaCaster: Meta-Harness-Optimized Agent for End-to-End Few-Shot Learning of Lightweight Time Series Forecasters](https://arxiv.org/abs/2608.23473) `EMNLP 2026`

  - 03 Sep 2026, ChengAo Shen, et al.

  - [[Official Code - MetaCaster](https://github.com/D2I-Group/metacaster)]

- [Channel Adapter for Time Series Foundation Models in Zero-Shot Multivariate Forecasting](https://proceedings.mlr.press/v306/li26bu.html) `ICML 2026`

  - 06 Jul 2026, Dongyuan Li, et al.

  - [[Official Code - ChaTSFM](https://github.com/Clearloveyuan/ChaTSFM)]

- [DualTimesField: Rethinking Time Series as Continuous-Time Trends and Events](https://icml.cc/virtual/2026/poster/60845) `ICML 2026`

  - 06 Jul 2026, Wencheng Zhang, et al.

  - [[Official Code - DualTimesField](https://github.com/WisdomTogether/DualTimesField)]

- [Falcon-X: A Time Series Foundation Model for Heterogeneous Multivariate Modeling](https://arxiv.org/abs/2605.27286) `NeurIPS 2026`

  - 09 Jun 2026, Yiding Liu, et al.

  - [[Official Code - Falcon-TST](https://github.com/ant-intl/Falcon-TST)]

- [Position: Current Benchmarking Hinders Real Progress in Deep Learning for Time Series Forecasting](https://arxiv.org/abs/2512.22702) `ICML 2026`

  - 30 May 2026, Valentina Moretti, et al.

  - [[Official Code - deep-forecasting-benchmarking-issues](https://github.com/valentina-moretti/deep-forecasting-benchmarking-issues)]

- [Beyond Holistic Models: Systematic Component-level Benchmarking of Deep Multivariate Time-Series Forecasting](https://arxiv.org/abs/2605.26562) `KDD 2026`

  - 26 May 2026, Shuang Liang, et al.

  - [[Official Code - TSCOMP](https://github.com/SUFE-AILAB/TSCOMP)]

- [SeesawNet: Towards Non-stationary Time Series Forecasting with Balanced Modeling of Common and Specific Dependencies](https://arxiv.org/abs/2605.14551) `IJCAI 2026`

  - 14 May 2026, Hao Li, et al.

  - [[Official Code - SeesawNet](https://github.com/dreamone-Lee/SeesawNet)]

- [Characteristic Root Analysis and Regularization for Linear Time Series Forecasting](https://arxiv.org/abs/2509.23597) `ICLR 2026`

  - 13 May 2026, Zheng Wang, et al.

  - [[Official Code - RootPurge](https://github.com/Wangzzzzzzzz/RootPurge)]

- [EventTSF: Event-Aware Non-Stationary Time Series Forecasting](https://arxiv.org/abs/2508.13434) `IJCAI 2026`

  - 10 May 2026, Yunfeng Ge, et al.

  - [[Official Code - EventTSF](https://github.com/WinfredGe/EventTSF)]

- [TEDM: Time Series Forecasting with Elucidated Diffusion Models](https://proceedings.iclr.cc/paper_files/paper/2026/hash/0ba40a7aaea28fb9b4fc4a2229fddb71-Abstract-Conference.html) `ICLR 2026`

  - 25 Apr 2026, Edgardo Solano Carrillo, et al.

  - [[Official Code - TEDM](https://gitlab.com/dlr-dw/tedm)]

- [Re-Diffusion: Modeling Latent Residuals with Diffusion for Time-Series Forecasting](https://doi.org/10.1145/3774904.3792539) `WWW 2026`

  - 12 Apr 2026, Boning Zhang, et al.

- [AlphaCast: A Human Wisdom-LLM Intelligence Co-Reasoning Framework for Interactive Time Series Forecasting](https://arxiv.org/abs/2511.08947) `CIKM 2026`

  - 10 Apr 2026, Xiaohan Zhang, et al.

  - [[Official Code - AlphaCast](https://github.com/echo01-ai/AlphaCast)]

- [TimeRecipe: A Time-Series Forecasting Recipe via Benchmarking Module Level Effectiveness](https://arxiv.org/abs/2506.06482) `ICLR 2026`

  - 25 Mar 2026, Zhiyuan Zhao, et al.

  - [[Official Code - TimeRecipe](https://github.com/AdityaLab/TimeRecipe)]

- [CoRA: Boosting Time Series Foundation Models for Multivariate Forecasting through Correlation-aware Adapter](https://arxiv.org/abs/2603.21828) `ICLR 2026`

  - 23 Mar 2026, Hanyin Cheng, et al.

  - [[Official Code - CoRA](https://github.com/decisionintelligence/CoRA)]

- [Time Tracker: Mixture-of-Experts-Enhanced Foundation Time Series Forecasting Model with Decoupled Training Pipelines](https://arxiv.org/abs/2505.15151)

  - 18 Mar 2026, Aobo Liang, et al.

- [Unlocking the Value of Text: Event-Driven Reasoning and Multi-Level Alignment for Time Series Forecasting](https://arxiv.org/abs/2603.15452) `ICLR 2026`

  - 16 Mar 2026, Siyuan Wang, et al.

  - [[Official Code - VoT](https://github.com/decisionintelligence/VoT)]

- [TimeCAP: A Channel-Aware Pre-Training Framework for Multivariate Time Series Forecasting](https://ojs.aaai.org/index.php/AAAI/article/view/39700) `AAAI 2026`

  - 14 Mar 2026, Chuanru Ren, et al.

  - [[Official Code - TimeCAP](https://github.com/RCR-LYY/TimeCAP)]

- [From Tokenizer Bias to Backbone Capability: A Controlled Study of LLMs for Time Series Forecasting](https://arxiv.org/abs/2504.08818) `KDD 2026`

  - 06 Mar 2026, Xinyu Zhang, et al.

- [Position: Beyond Model-Centric Prediction -- Agentic Time Series Forecasting](https://arxiv.org/abs/2602.01776)

  - 05 Mar 2026, Mingyue Cheng, et al.

- [Adapt Data to Model: Adaptive Transformation Optimization for Domain-shared Time Series Foundation Models](https://arxiv.org/abs/2603.00629) `ICLR 2026`

  - 28 Feb 2026, Yunzhong Qiu, et al.

  - [[Official Code - TATO](https://github.com/thulab/TATO)]

- [CPiRi: Channel Permutation-Invariant Relational Interaction for Multivariate Time Series Forecasting](https://arxiv.org/abs/2601.20318) `ICLR 2026`

  - 27 Feb 2026, Jiyuan Xu, et al.

  - [[Official Code - CPiRi](https://github.com/JasonStraka/CPiRi)]

- [Learning Recursive Multi-Scale Representations for Irregular Multivariate Time Series Forecasting](https://arxiv.org/abs/2602.21498) `ICLR 2026`

  - 25 Feb 2026, Boyuan Li, et al.

  - [[Official Code - PyOmniTS](https://github.com/Ladbaby/PyOmniTS)]

- [SciTS: Scientific Time Series Understanding and Generation with LLMs](https://arxiv.org/abs/2510.03255) `ICLR 2026`

  - 25 Feb 2026, Wen Wu, et al.

- [TiMi: Empower Time Series Transformers with Multimodal Mixture of Experts](https://arxiv.org/abs/2602.21693) `ICML 2026`

  - 25 Feb 2026, Jiafeng Lin, et al.

- [TimeOmni-1: Incentivizing Complex Reasoning with Time Series in Large Language Models](https://arxiv.org/abs/2509.24803) `ICLR 2026`

  - 24 Feb 2026, Tong Guan, et al.

  - [[Official Code - TimeOmni-1](https://github.com/AntonGuan/TimeOmni-1)]

- [SEMixer: Semantics Enhanced MLP-Mixer for Multiscale Mixing and Long-term Time Series Forecasting](https://arxiv.org/abs/2602.16220) `WWW 2026`

  - 18 Feb 2026, Xu Zhang, et al.

  - [[Official Code - SEMixer](https://github.com/Meteor-Stars/SEMixer)]

- [MixLinear: Extreme Low Resource Multivariate Time Series Forecasting with 0.1K Parameters](https://arxiv.org/abs/2410.02081) `ICLR 2026`

  - 16 Feb 2026, Aitian Ma, et al.

  - [[Official Code - MixLinear](https://github.com/aitianma/MixLinear)]

- [Test-Time Efficient Pretrained Model Portfolios for Time Series Forecasting](https://arxiv.org/abs/2510.06419) `ICLR 2026`

  - 11 Feb 2026, Mert Kayaalp, et al.

- [StretchTime: Adaptive Time Series Forecasting via Symplectic Attention](https://arxiv.org/abs/2602.08983) `ICML 2026`

  - 09 Feb 2026, Yubin Kim, et al.

- [Position: The Inevitable End of One-Architecture-Fits-All-Domains in Time Series Forecasting](https://arxiv.org/abs/2602.01736)

  - 02 Feb 2026, Qinwei Ma, et al.

- [Conformal Prediction Algorithms for Time Series Forecasting: Methods and Benchmarking](https://arxiv.org/abs/2601.18509)

  - 30 Jan 2026, Andro Sabashvili, et al.

- [A Comprehensive Survey of Deep Learning for Multivariate Time Series Forecasting: A Channel Strategy Perspective](https://arxiv.org/abs/2502.10721) `IJCAI 2026`

  - 27 Jan 2026, Xiangfei Qiu, et al.

  - [[Official Code - CS4TS](https://github.com/decisionintelligence/CS4TS)]

- [Beyond Accuracy: Are Time Series Foundation Models Well-Calibrated?](https://openreview.net/forum?id=nGBN7UjHcy) `ICLR 2026`

  - 26 Jan 2026, Coen Adler, et al.

  - [[Official Code - Beyond-Accuracy-TSFM-Calibration](https://github.com/Coaster41/Beyond-Accuracy-TSFM-Calibration)]

- [Time series forecasting with Hahn Kolmogorov-Arnold networks](https://arxiv.org/abs/2601.18837)

  - 25 Jan 2026, Md Zahidul Hasan, et al.

  - [[Official Code - HaKAN](https://github.com/zadidhasan/HaKAN)]

- [ReCast: Reliability-aware Codebook Assisted Lightweight Time Series Forecasting](https://arxiv.org/abs/2511.11991) `AAAI 2026`

  - 09 Jan 2026, Xiang Ma, et al.

- [TimeDistill: Efficient Long-Term Time Series Forecasting with MLP via Cross-Architecture Distillation](https://arxiv.org/abs/2502.15016) `KDD 2026`

  - 07 Jan 2026, Juntong Ni, et al.

  - [[Official Code - TimeDistill](https://github.com/LingFengGold/TimeDistill)]

### 2025

- [Dynamic Sector Fusion Transformer for Stock Index Prediction](https://dl.acm.org/doi/10.1145/3772726.3772794) `ICDA 2025`

  - 16 Dec 2025, Xu Wang, et al.

- [FusAD: Time-Frequency Fusion with Adaptive Denoising for General Time Series Analysis](https://arxiv.org/abs/2512.14078) `ICDE 2026`

  - 16 Dec 2025, Da Zhang, et al.

  - [[Official Code - FusAD](https://github.com/zhangda1018/FusAD)]

- [TwinFormer: A Dual-Level Transformer for Long-Sequence Time-Series Forecasting](https://arxiv.org/abs/2512.12301)

  - 13 Dec 2025, Mahima Kumavat, et al.

  - [[Official Code - TwinFormer](https://github.com/Mahimakumavat1205/TwinFormer)]

- [Sonnet: Spectral Operator Neural Network for Multivariable Time Series Forecasting](https://arxiv.org/abs/2505.15312) `AAAI 2026`

  - 09 Dec 2025, Yuxuan Shu, et al.

  - [[Official Code - Sonnet](https://github.com/ClaudiaShu/Sonnet)]

- [Time Series Forecasting via Direct Per-Step Probability Distribution Modeling](https://arxiv.org/abs/2511.23260) `AAAI 2026`

  - 28 Nov 2025, Linghao Kong, et al.

  - [[Official Code - interPDN](https://github.com/leonardokong486/interPDN)]

- [RI-Loss: A Learnable Residual-Informed Loss for Time Series Forecasting](https://arxiv.org/abs/2511.10130) `AAAI 2026`

  - 27 Nov 2025, Jieting Wang, et al.

  - [[Official Code - RI-Loss](https://github.com/shang-xl/RI-Loss)]

- [SimDiff: Simpler Yet Better Diffusion Model for Time Series Point Forecasting](https://arxiv.org/abs/2511.19256) `AAAI 2026`

  - 24 Nov 2025, Hang Ding, et al.

- [Adapformer: Adaptive Channel Management for Multivariate Time Series Forecasting](https://arxiv.org/abs/2511.14632) `Neural Networks 2026`

  - 18 Nov 2025, Yuchen Luo, et al.

- [Rethinking Irregular Time Series Forecasting: A Simple yet Effective Baseline](https://arxiv.org/abs/2505.11250) `AAAI 2026`

  - 17 Nov 2025, Xvyuan Liu, et al.

  - [[Official Code - APN](https://github.com/decisionintelligence/APN)]

- [OccamVTS: Distilling Vision Models to 1% Parameters for Time Series Forecasting](https://arxiv.org/abs/2508.01727) `AAAI 2026`

  - 14 Nov 2025, Sisuo Lyu, et al.

  - [[Official Code - OccamVTS](https://github.com/sisuolv/OccamVTS)]

- [Beyond MSE: Ordinal Cross-Entropy for Probabilistic Time Series Forecasting](https://arxiv.org/abs/2511.10200) `AAAI 2026`

  - 13 Nov 2025, Jieting Wang, et al.

  - [[Official Code - OCE-TS](https://github.com/Shi-hm/OCE-TS)]

- [MDMLP-EIA: Multi-domain Dynamic MLPs with Energy Invariant Attention for Time Series Forecasting](https://arxiv.org/abs/2511.09924) `AAAI 2026`

  - 13 Nov 2025, Hu Zhang, et al.

  - [[Official Code - MDMLP-EIA](https://github.com/zh1985csuccsu/MDMLP-EIA)]

- [CaReTS: A Multi-Task Framework Unifying Classification and Regression for Time Series Forecasting](https://arxiv.org/abs/2511.09789)

  - 12 Nov 2025, Fulong Yao, et al.

- [EMAformer: Enhancing Transformer through Embedding Armor for Time Series Forecasting](https://arxiv.org/abs/2511.08396) `AAAI 2026`

  - 11 Nov 2025, Zhiwei Zhang, et al.

  - [[Official Code - EMAformer](https://github.com/PlanckChang/EMAformer)]

- [LEAF: Large Language Diffusion Model for Time Series Forecasting](https://aclanthology.org/2025.findings-emnlp.58/) `EMNLP 2025 Findings`

  - 09 Nov 2025, Yuhang Pei, et al.

  - [[Official Code - LEAF](https://github.com/YushengZhao/LEAF)]

- [This Time is Different: An Observability Perspective on Time Series Foundation Models](https://arxiv.org/abs/2505.14766) `NeurIPS 2025`

  - 04 Nov 2025, Ben Cohen, et al.

  - [[Official Code - toto](https://github.com/DataDog/toto)]

- [SST: Multi-Scale Hybrid Mamba-Transformer Experts for Time Series Forecasting](https://arxiv.org/abs/2404.14757) `CIKM 2025`

  - 02 Nov 2025, Xiongxiao Xu, et al.

  - [[Official Code - SST](https://github.com/XiongxiaoXu/SST)]

- [Multi-Modal View Enhanced Large Vision Models for Long-Term Time Series Forecasting](https://arxiv.org/abs/2505.24003) `NeurIPS 2025`

  - 31 Oct 2025, ChengAo Shen, et al.

  - [[Official Code - dmmv](https://github.com/D2I-Group/dmmv)]

- [TempoPFN: Synthetic Pre-training of Linear RNNs for Zero-shot Time Series Forecasting](https://arxiv.org/abs/2510.25502) `NeurIPS 2026`

  - 31 Oct 2025, Vladyslav Moroshan, et al.

- [Selective Learning for Deep Time Series Forecasting](https://arxiv.org/abs/2510.25207) `NeurIPS 2025`

  - 29 Oct 2025, Yisong Fu, et al.

  - [[Official Code - selective-learning](https://github.com/GestaltCogTeam/selective-learning)]

- [Quadratic Direct Forecast for Training Multi-Step Time-Series Forecast Models](https://arxiv.org/abs/2511.00053) `ICLR 2026`

  - 28 Oct 2025, Hao Wang, et al.

  - [[Official Code - QDF](https://github.com/Master-PLC/QDF)]

- [Not All Data are Good Labels: On the Self-supervised Labeling for Time Series Forecasting](https://arxiv.org/abs/2502.14704) `NeurIPS 2025`

  - 27 Oct 2025, Yuxuan Yang, et al.

  - [[Official Code - SCAM](https://github.com/Dutch-voyage/SCAM)]

- [SwiftTS: A Swift Selection Framework for Time Series Pre-trained Models via Multi-task Meta-Learning](https://arxiv.org/abs/2510.23051) `ICLR 2026`

  - 27 Oct 2025, Tengxue Zhang, et al.

- [DMSC: Dynamic Multi-Scale Coordination Framework for Time Series Forecasting](https://arxiv.org/abs/2508.02753) `TKDD 2026`

  - 23 Oct 2025, Haonan Yang, et al.

  - [[Official Code - DMSC](https://github.com/1327679995/DMSC)]

- [Abstain Mask Retain Core: Time Series Prediction by Adaptive Masking Loss with Representation Consistency](https://arxiv.org/abs/2510.19980) `NeurIPS 2025`

  - 22 Oct 2025, Renzhao Liang, et al.

  - [[Official Code - AMRC](https://github.com/MazelTovy/AMRC)]

- [SEMPO: Lightweight Foundation Models for Time Series Forecasting](https://arxiv.org/abs/2510.19710) `NeurIPS 2025`

  - 22 Oct 2025, Hui He, et al.

  - [[Official Code - SEMPO](https://github.com/mala-lab/SEMPO)]

- [Understanding the Implicit Biases of Design Choices for Time Series Foundation Models](https://arxiv.org/abs/2510.19236) `ICLR 2026`

  - 22 Oct 2025, Annan Yu, et al.

  - [[Official Code - TSFM-Biases](https://github.com/amazon-science/TSFM-Biases)]

- [Enhancing Time Series Forecasting through Selective Representation Spaces: A Patch Perspective](https://arxiv.org/abs/2510.14510) `NeurIPS 2025`

  - 20 Oct 2025, Xingjian Wu, et al.

  - [[Official Code - SRSNet](https://github.com/decisionintelligence/SRSNet)]

- [Chronos-2: From Univariate to Universal Forecasting](https://arxiv.org/abs/2510.15821)

  - 17 Oct 2025, Abdul Fatir Ansari, et al.

  - [[Official Code - chronos-2](https://huggingface.co/amazon/chronos-2)]

- [Tackling Time-Series Forecasting Generalization via Mitigating Concept Drift](https://arxiv.org/abs/2510.14814) `ICLR 2026`

  - 16 Oct 2025, Zhiyuan Zhao, et al.

  - [[Official Code - ShifTS](https://github.com/AdityaLab/ShifTS)]

- [Time Series Foundation Models: Benchmarking Challenges and Requirements](https://arxiv.org/abs/2510.13654)

  - 15 Oct 2025, Marcel Meyer, et al.

- [Multi-Scale Finetuning for Encoder-based Time Series Foundation Models](https://arxiv.org/abs/2506.14087) `NeurIPS 2025`

  - 10 Oct 2025, Zhongzheng Qiao, et al.

  - [[Official Code - MSFT](https://github.com/zqiao11/MSFT)]

- [Benchmarking M-LTSF: Frequency and Noise-Based Evaluation of Multivariate Long Time Series Forecasting Models](https://arxiv.org/abs/2510.04900)

  - 06 Oct 2025, Nick Janßen, et al.

- [PhaseFormer: From Patches to Phases for Efficient and Effective Time Series Forecasting](https://arxiv.org/abs/2510.04134) `ICLR 2026`

  - 05 Oct 2025, Yiming Niu, et al.

  - [[Official Code - PhaseFormer_TSL](https://github.com/neumyor/PhaseFormer_TSL)]

- [Understanding Transformers for Time Series: Rank Structure, Flow-of-ranks, and Compressibility](https://arxiv.org/abs/2510.03358) `ICLR 2026`

  - 02 Oct 2025, Annan Yu, et al.

- [U-Cast: Learning Hierarchical Structures for High-Dimensional Time Series Forecasting](https://arxiv.org/abs/2507.15119)

  - 29 Sep 2025, Juntong Ni, et al.

  - [[Official Code - Time-HD-Lib](https://github.com/UnifiedTSAI/Time-HD-Lib)]

- [Why Attention Fails: The Degeneration of Transformers into MLPs in Time Series Forecasting](https://arxiv.org/abs/2509.20942)

  - 25 Sep 2025, Zida Liang, et al.

  - [[Official Code - TST-Degeneration](https://github.com/Greek-Guardian/TST-Degeneration)]

- [DPANet: Dual Pyramid Attention Network for Multivariate Time Series Forecasting](https://arxiv.org/abs/2509.14868) `ICASSP 2026`

  - 19 Sep 2025, Qianyang Li, et al.

  - [[Official Code - DPANet](https://github.com/hit636/DPANet)]

- [DAG: A Dual Causal Network for Time Series Forecasting with Exogenous Variables](https://arxiv.org/abs/2509.14933) `ICML 2026`

  - 18 Sep 2025, Xiangfei Qiu, et al.

  - [[Official Code - DAG](https://github.com/decisionintelligence/DAG)]

- [Super-Linear: A Lightweight Pretrained Mixture of Linear Experts for Time Series Forecasting](https://arxiv.org/abs/2509.15105) `TMLR 2026`

  - 18 Sep 2025, Liran Nochumsohn, et al.

  - [[Official Code - SuperLinear](https://github.com/azencot-group/SuperLinear)]

- [Text Reinforcement for Multimodal Time Series Forecasting](https://arxiv.org/abs/2509.00687)

  - 31 Aug 2025, Chen Su, et al.

  - [[Official Code - TeR-TSF](https://github.com/synlp/TeR-TSF)]

- [FinCast: A Foundation Model for Financial Time-Series Forecasting](https://arxiv.org/abs/2508.19609) `CIKM 2025`

  - 27 Aug 2025, Zhuohang Zhu, et al.

- [FLAIRR-TS -- Forecasting LLM-Agents with Iterative Refinement and Retrieval for Time Series](https://arxiv.org/abs/2508.19279) `EMNLP 2025 Findings`

  - 24 Aug 2025, Gunjan Jalori, et al.

- [Interpreting Time Series Forecasts with LIME and SHAP: A Case Study on the Air Passengers Dataset](https://arxiv.org/abs/2508.12253)

  - 17 Aug 2025, Manish Shukla, et al.

- [Wavelet Mixture of Experts for Time Series Forecasting](https://arxiv.org/abs/2508.08825) `Expert Systems with Applications 2026`

  - 12 Aug 2025, Zheng Zhou, et al.

- [From Values to Tokens: An LLM-Driven Framework for Context-aware Time Series Forecasting via Symbolic Discretization](https://arxiv.org/abs/2508.09191) `IJCAI 2026`

  - 08 Aug 2025, Xiaoyu Tao, et al.

  - [[Official Code - TokenCast](https://github.com/Xiaoyu-Tao/TokenCast)]

- [T3Time: Tri-Modal Time Series Forecasting via Adaptive Multi-Head Alignment and Residual Fusion](https://arxiv.org/abs/2508.04251) `AAAI 2026`

  - 06 Aug 2025, Abdul Monaf Chowdhury, et al.

  - [[Official Code - T3Time](https://github.com/monaf-chowdhury/T3Time)]

- [CMA: A Unified Contextual Meta-Adaptation Methodology for Time-Series Denoising and Prediction](https://dl.acm.org/doi/10.1145/3711896.3736881) `KDD 2025`

  - 03 Aug 2025, Haiqi Jiang, et al.

  - [[Official Code - CMA_KDD_2025](https://github.com/FancyAI-SCNU/CMA_KDD_2025)]

- [Enhancer: A Distribution-Aware Framework with Temporal-Relational Meta-Learning for Stock Prediction](https://dl.acm.org/doi/10.1145/3711896.3736934) `KDD 2025`

  - 03 Aug 2025, Weijun Chen, et al.

- [Tailored Forecasting from Short Time Series via Meta-learning](https://arxiv.org/abs/2501.16325) `Science Advances 2026`

  - 31 Jul 2025, Declan A. Norton, et al.

- [Multi-period Learning for Financial Time Series Forecasting](https://dl.acm.org/doi/10.1145/3690624.3709422) `KDD 2025`

  - 20 Jul 2025, Xu Zhang, et al.

  - [[Official Code - MLF](https://github.com/Meteor-Stars/MLF)]

- [FLDmamba: Integrating Fourier and Laplace Transform Decomposition with Mamba for Enhanced Time Series Prediction](https://arxiv.org/abs/2507.12803) `Neural Networks 2027`

  - 17 Jul 2025, Qianru Zhang, et al.

- [The Power of Architecture: Deep Dive into Transformer Architectures for Long-Term Time Series Forecasting](https://arxiv.org/abs/2507.13043)

  - 17 Jul 2025, Lefei Shen, et al.

  - [[Official Code - TSF_architecture](https://github.com/HALF111/TSF_architecture)]

- [Fourier Basis Mapping: A Time-Frequency Learning Framework for Time Series Forecasting](https://arxiv.org/abs/2507.09445)

  - 13 Jul 2025, Runze Yang, et al.

  - [[Official Code - FBM-S](https://github.com/runze1223/FBM-S)]

- [TimeBase: The Power of Minimalism in Efficient Long-term Time Series Forecasting](https://proceedings.mlr.press/v267/huang25az.html) `ICML 2025`

  - 13 Jul 2025, Qihe Huang, et al.

  - [[Official Code - TimeBase](https://github.com/hqh0728/TimeBase)]

- [MoFE-Time: Mixture of Frequency Domain Experts for Time-Series Forecasting Models](https://arxiv.org/abs/2507.06502)

  - 09 Jul 2025, Yiwen Liu, et al.

  - [[Official Code - mofe-time](https://github.com/alg-znsy-li/mofe-time)]

- [Non-collective Calibrating Strategy for Time Series Forecasting](https://arxiv.org/abs/2506.03176) `IJCAI 2025`

  - 02 Jul 2025, Bin Wang, et al.

  - [[Official Code - SoP](https://github.com/hanyuki23/SoP)]

- [LangTime: A Language-Guided Unified Model for Time Series Forecasting with Proximal Policy Optimization](https://arxiv.org/abs/2503.08271) `ICML 2025`

  - 01 Jul 2025, Wenzhe Niu, et al.

  - [[Official Code - LangTime](https://github.com/niuwz/LangTime)]

- [The language of time: a language model perspective on time-series foundation models](https://arxiv.org/abs/2507.00078)

  - 29 Jun 2025, Yi Xie, et al.

- [Time Series Forecasting as Reasoning: A Slow-Thinking Approach with Reinforced LLMs](https://arxiv.org/abs/2506.10630) `CIKM 2026`

  - 12 Jun 2025, Yucong Luo, et al.

  - [[Official Code - Time-R1](https://github.com/lqzxt/Time-R1)]

- [TSFM-Bench: A Comprehensive and Unified Benchmark of Foundation Models for Time Series Forecasting](https://arxiv.org/abs/2410.11802) `KDD 2025`

  - 12 Jun 2025, Zhe Li, et al.

  - [[Official Code - TSFM-Bench](https://github.com/decisionintelligence/TSFM-Bench)]

- [Mamba time series forecasting with uncertainty quantification](https://arxiv.org/abs/2503.10873) `Machine Learning: Science and Technology 2025`

  - 11 Jun 2025, Pedro Pessoa, et al.

  - [[Official Code - Mamba-ProbTSF](https://github.com/PessoaP/Mamba-ProbTSF)]

- [Can Slow-thinking LLMs Reason Over Time? Empirical Studies in Time Series Forecasting](https://arxiv.org/abs/2505.24511) `WSDM 2026`

  - 10 Jun 2025, Jiahao Wang, et al.

  - [[Official Code - TimeReasoner](https://github.com/realwangjiahao/TimeReasoner)]

- [Explore the Time Series Forecasting Potential of TabPFN Leveraging the Intrinsic Periodicity of Data](https://openreview.net/forum?id=7JGD1kNlzU)

  - 10 Jun 2025, Sibo Cai, et al.

  - [[Official Code - TabPFN-TSP](https://github.com/sibo-cai/TabPFN-TSP)]

- [KARMA: A Multilevel Decomposition Hybrid Mamba Framework for Multivariate Long-Term Time Series Forecasting](https://arxiv.org/abs/2506.08939) `WASA 2025`

  - 10 Jun 2025, Hang Ye, et al.

  - [[Official Code - KARMA](https://github.com/yedadasd/KARMA)]

- [LightGTS: A Lightweight General Time Series Forecasting Model](https://arxiv.org/abs/2506.06005) `ICML 2025`

  - 06 Jun 2025, Yihang Wang, et al.

  - [[Official Code - LightGTS](https://github.com/decisionintelligence/LightGTS)]

- [Timing is Important: Risk-aware Fund Allocation based on Time-Series Forecasting](https://arxiv.org/abs/2505.24835) `KDD 2025`

  - 05 Jun 2025, Fuyuan Lyu, et al.

  - [[Official Code - RTS-PnO](https://github.com/fuyuanlyu/RTS-PnO)]

- [Winner-takes-all for Multivariate Probabilistic Time Series Forecasting](https://arxiv.org/abs/2506.05515) `ICML 2025`

  - 05 Jun 2025, Adrien Cortés, et al.

  - [[Official Code - timeMCL](https://github.com/Victorletzelter/timeMCL)]

- [Language in the Flow of Time: Time-Series-Paired Texts Weaved into a Unified Temporal Narrative](https://arxiv.org/abs/2502.08942) `ICLR 2026`

  - 01 Jun 2025, Zihao Li, et al.

  - [[Official Code - TaTS](https://github.com/iDEA-iSAIL-Lab-UIUC/TaTS)]

- [IMTS is Worth Time × Channel Patches: Visual Masked Autoencoders for Irregular Multivariate Time Series Prediction](https://arxiv.org/abs/2505.22815) `ICML 2025`

  - 30 May 2025, Zhangyi Hu, et al.

  - [[Official Code - VIMTS](https://github.com/WHU-HZY/VIMTS)]

- [K2 VAE: A Koopman-Kalman Enhanced Variational AutoEncoder for Probabilistic Time Series Forecasting](https://arxiv.org/abs/2505.23017) `ICML 2025`

  - 30 May 2025, Xingjian Wu, et al.

  - [[Official Code - K2VAE](https://github.com/decisionintelligence/K2VAE)]

- [Sundial: A Family of Highly Capable Time Series Foundation Models](https://arxiv.org/abs/2502.00816) `ICML 2025`

  - 30 May 2025, Yong Liu, et al.

  - [[Official Code - Sundial](https://github.com/thuml/Sundial)]

- [Improving Time Series Forecasting via Instance-aware Post-hoc Revision](https://arxiv.org/abs/2505.23583) `NeurIPS 2025`

  - 29 May 2025, Zhiding Liu, et al.

  - [[Official Code - PIR](https://github.com/icantnamemyself/PIR)]

- [Less is More: Unlocking Specialization of Time Series Foundation Models via Structured Pruning](https://arxiv.org/abs/2505.23195) `NeurIPS 2025`

  - 29 May 2025, Lifan Zhao, et al.

- [Explainable Multi-modal Time Series Prediction with LLM-in-the-Loop](https://arxiv.org/abs/2503.01013) `NeurIPS 2025`

  - 27 May 2025, Yushan Jiang, et al.

- [TimePro: Efficient Multivariate Long-term Time Series Forecasting with Variable- and Time-Aware Hyper-state](https://arxiv.org/abs/2505.20774) `ICML 2025`

  - 27 May 2025, Xiaowen Ma, et al.

  - [[Official Code - TimePro](https://github.com/xwmaxwma/TimePro)]

- [BLAST: Balanced Sampling Time Series Corpus for Universal Forecasting Models](https://arxiv.org/abs/2505.17871) `KDD 2025`

  - 27 May 2025, Zezhi Shao, et al.

  - [[Official Code - BLAST](https://github.com/GestaltCogTeam/BLAST)]

- [CMoS: Rethinking Time Series Prediction Through the Lens of Chunk-wise Spatial Correlations](https://arxiv.org/abs/2505.19090) `ICML 2025`

  - 25 May 2025, Haotian Si, et al.

  - [[Official Code - CMoS](https://github.com/CSTCloudOps/CMoS)]

- [HyperIMTS: Hypergraph Neural Network for Irregular Multivariate Time Series Forecasting](https://arxiv.org/abs/2505.17431) `ICML 2025`

  - 23 May 2025, Boyuan Li, et al.

  - [[Official Code - PyOmniTS](https://github.com/Ladbaby/PyOmniTS)]

- [ReAugment: Model Zoo-Guided RL for Few-Shot Time Series Augmentation and Forecasting](https://arxiv.org/abs/2409.06282) `ICML 2026`

  - 22 May 2025, Haochen Yuan, et al.

- [Output Scaling: YingLong-Delayed Chain of Thought in a Large Pretrained Time Series Forecasting Model](https://arxiv.org/abs/2506.11029)

  - 20 May 2025, Xue Wang, et al.

  - [[Official Code - YingLong](https://github.com/wxie9/YingLong)]

- [TimeFilter: Patch-Specific Spatial-Temporal Graph Filtration for Time Series Forecasting](https://arxiv.org/abs/2501.13041) `ICML 2025`

  - 20 May 2025, Yifan Hu, et al.

  - [[Official Code - TimeFilter](https://github.com/TROUBADOUR000/TimeFilter)]

- [Non-stationary Diffusion For Probabilistic Time Series Forecasting](https://arxiv.org/abs/2505.04278) `ICML 2025`

  - 19 May 2025, Weiwei Ye, et al.

  - [[Official Code - NsDiff](https://github.com/wwy155/NsDiff)]

- [Temporal Query Network for Efficient Multivariate Time Series Forecasting](https://arxiv.org/abs/2505.12917) `ICML 2025`

  - 19 May 2025, Shengsheng Lin, et al.

  - [[Official Code - TQNet](https://github.com/ACAT-SCUT/TQNet)]

- [Intervention-Aware Forecasting: Breaking Historical Limits from a System Perspective](https://arxiv.org/abs/2405.13522)

  - 16 May 2025, Zhijian Xu, et al.

  - [[Official Code - TGTSF](https://github.com/VEWOXIC/TGTSF)]

- [OLinear: A Linear Model for Time Series Forecasting in Orthogonally Transformed Domain](https://arxiv.org/abs/2505.08550) `NeurIPS 2025`

  - 14 May 2025, Wenzhen Yue, et al.

  - [[Official Code - OLinear](https://github.com/jackyue1994/OLinear)]

- [DELPHYNE: A Pre-Trained Model for General and Financial Time Series](https://arxiv.org/abs/2506.06288)

  - 12 May 2025, Xueying Ding, et al.

- [FilterTS: Comprehensive Frequency Filtering for Multivariate Time Series Forecasting](https://arxiv.org/abs/2505.04158) `AAAI 2025`

  - 07 May 2025, Yulong Wang, et al.

  - [[Official Code - FilterTS](https://github.com/wyl010607/FilterTS)]

- [Retrieval Augmented Time Series Forecasting](https://arxiv.org/abs/2505.04163) `ICML 2025`

  - 07 May 2025, Sungwon Han, et al.

  - [[Official Code - RAFT](https://github.com/archon159/RAFT)]

- [Efficient Multivariate Time Series Forecasting via Calibrated Language Models with Privileged Knowledge Distillation](https://arxiv.org/abs/2505.02138) `ICDE 2025`

  - 06 May 2025, Chenxi Liu, et al.

  - [[Official Code - TimeKD](https://github.com/ChenxiLiu-HNU/TimeKD)]

- [FreDF: Learning to Forecast in the Frequency Domain](https://arxiv.org/abs/2402.02399) `ICLR 2025`

  - 06 May 2025, Hao Wang, et al.

  - [[Official Code - FreDF](https://github.com/Master-PLC/FreDF)]

- [CASA: CNN Autoencoder-based Score Attention for Efficient Multivariate Long-term Time-series Forecasting](https://arxiv.org/abs/2505.02011) `IJCAI 2025`

  - 04 May 2025, Minhyuk Lee, et al.

- [A Closer Look at Transformers for Time Series Forecasting: Understanding Why They Work and Where They Struggle](https://openreview.net/forum?id=kHEVCfES4Q) `ICML 2025`

  - 01 May 2025, Yu Chen, et al.

- [Hi-Patch: Hierarchical Patch GNN for Irregular Multivariate Time Series](https://openreview.net/forum?id=nBgQ66iEUu) `ICML 2025`

  - 01 May 2025, Yicheng Luo, et al.

  - [[Official Code - Hi-Patch](https://github.com/easonLuo2001/Hi-Patch)]

- [ChatTS: Aligning Time Series with LLMs via Synthetic Data for Enhanced Understanding and Reasoning](https://arxiv.org/abs/2412.03104) `VLDB 2025`

  - 16 Apr 2025, Zhe Xie, et al.

  - [[Official Code - ChatTS](https://github.com/NetManAIOps/ChatTS)]

- [A Comprehensive Survey of Time Series Forecasting: Concepts, Challenges, and Future Directions](https://www.techrxiv.org/users/909144/articles/1283131-a-comprehensive-survey-of-time-series-forecasting-concepts-challenges-and-future-directions) `TKDE 2026`

  - 10 Apr 2025, Mingyue Cheng, et al.

  - [[Official Code - Awesome-Papers-Time-Series-Forecasting](https://github.com/USTCAGI/Awesome-Papers-Time-Series-Forecasting)]

- [ms-Mamba: Multi-scale Mamba for Time-Series Forecasting](https://arxiv.org/abs/2504.07654) `Neurocomputing 2026`

  - 10 Apr 2025, Yusuf Meric Karadag, et al.

- [Foundation Models for Time Series: A Survey](https://arxiv.org/abs/2504.04011)

  - 05 Apr 2025, Siva Rama Krishna Kottapalli, et al.

- [Integrating Quantum-Classical Attention in Patch Transformers for Enhanced Time Series Forecasting](https://arxiv.org/abs/2504.00068)

  - 31 Mar 2025, Sanjay Chakraborty, et al.

  - [[Official Code - QCAAPatchTF](https://github.com/sanjaylopa22/QCAAPatchTF)]

- [TimeCMA: Towards LLM-Empowered Multivariate Time Series Forecasting via Cross-Modality Alignment](https://arxiv.org/abs/2406.01638) `AAAI 2025`

  - 29 Mar 2025, Chenxi Liu, et al.

  - [[Official Code - TimeCMA](https://github.com/ChenxiLiu-HNU/TimeCMA)]

- [TSKANMixer: Kolmogorov-Arnold Networks with MLP-Mixer Model for Time Series Forecasting](https://arxiv.org/abs/2502.18410) `AAAI 2025 Workshop`

  - 27 Mar 2025, Young-Chae Hong, et al.

- [Towards Neural Scaling Laws for Time Series Foundation Models](https://arxiv.org/abs/2410.12360) `ICLR 2025`

  - 18 Mar 2025, Qingren Yao, et al.

  - [[Official Code - TSFM-ScalingLaws](https://github.com/Qingrenn/TSFM-ScalingLaws)]

- [FreqMoE: Enhancing Time Series Forecasting through Frequency Decomposition Mixture of Experts](https://arxiv.org/abs/2501.15125) `AISTATS 2025`

  - 16 Mar 2025, Ziqi Liu.

  - [[Official Code - FreqMoE-main](https://github.com/sunbus100/FreqMoE-main)]

- [ChronosX: Adapting Pretrained Time Series Models with Exogenous Variables](https://arxiv.org/abs/2503.12107) `AISTATS 2025`

  - 15 Mar 2025, Sebastian Pineda Arango, et al.

  - [[Official Code - chronosx](https://github.com/amazon-science/chronos-forecasting/tree/chronosx)]

- [Adversarial Vulnerabilities in Large Language Models for Time Series Forecasting](https://arxiv.org/abs/2412.08099) `AISTATS 2025`

  - 12 Mar 2025, Fuqiang Liu, et al.

  - [[Official Code - AdvAttack_LLM4TS](https://github.com/JohnsonJiang1996/AdvAttack_LLM4TS)]

- [Minimal Time Series Transformer](https://arxiv.org/abs/2503.09791)

  - 12 Mar 2025, Joni-Kristian Kämäräinen

  - [[Official Code - minimal_time_series_transformer](https://github.com/kamarain/minimal_time_series_transformer)]

- [TimeCAP: Learning to Contextualize, Augment, and Predict Time Series Events with Large Language Model Agents](https://arxiv.org/abs/2502.11418) `AAAI 2025`

  - 10 Mar 2025, Geon Lee, et al.

- [TS-LIF: A Temporal Segment Spiking Neuron Network for Time Series Forecasting](https://arxiv.org/abs/2503.05108) `ICLR 2025`

  - 07 Mar 2025, Shibo Feng, et al.

  - [[Official Code - TS-LIF](https://github.com/kkking-kk/TS-LIF)]

- [TimeFound: A Foundation Model for Time Series Forecasting](https://arxiv.org/abs/2503.04118)

  - 06 Mar 2025, Congxi Xiao, et al.

- [Patch-wise Structural Loss for Time Series Forecasting](https://arxiv.org/abs/2503.00877) `ICML 2025`

  - 02 Mar 2025, Dilfira Kudrat, et al.

  - [[Official Code - PS_Loss](https://github.com/Dilfiraa/PS_Loss)]

- [TimesBERT: A BERT-Style Foundation Model for Time Series Understanding](https://arxiv.org/abs/2502.21245) `ACM MM 2025`

  - 28 Feb 2025, Haoran Zhang, et al

- [Efficient Time Series Forecasting via Hyper-Complex Models and Frequency Aggregation](https://arxiv.org/abs/2502.19983)

  - 27 Feb 2025, Eyal Yakir, et al.

- [TimeKAN: KAN-based Frequency Decomposition Learning Architecture for Long-term Time Series Forecasting](https://arxiv.org/abs/2502.06910) `ICLR 2025`

  - 26 Feb 2025, Songtao Huang, et al.

  - [[Official Code - TimeKAN](https://github.com/huangst21/TimeKAN)]

- [Amplifier: Bringing Attention to Neglected Low-Energy Components in Time Series Forecasting](https://arxiv.org/abs/2501.17216) `AAAI 2025`

  - 22 Feb 2025, Jingru Fei, et al.

  - [[Official Code - Amplifier](https://github.com/aikunyi/Amplifier)]

- [TimePFN: Effective Multivariate Time Series Forecasting with Synthetic Data](https://arxiv.org/abs/2502.16294) `AAAI 2025`

  - 22 Feb 2025, Ege Onur Taga, et al.

  - [[Official Code - TimePFN](https://github.com/egetaga/TimePFN)]

- [TimeDART: A Diffusion Autoregressive Transformer for Self-Supervised Time Series Representation](https://arxiv.org/abs/2410.05711) `ICML 2025`

  - 21 Feb 2025, Daoyu Wang, et al.

  - [[Official Code - TimeDART](https://github.com/Melmaphother/TimeDART)]

- [Adapting Large Language Models for Time Series Modeling via a Novel Parameter-efficient Adaptation Method](https://arxiv.org/abs/2502.13725) `ACL 2025 Workshop`

  - 19 Feb 2025, Juyuan Zhang, et al.

- [AdaPTS: Adapting Univariate Foundation Models to Probabilistic Multivariate Time Series Forecasting](https://arxiv.org/abs/2502.10235) `ICML 2025`

  - 14 Feb 2025, Abdelhakim Benechehab, et al.

  - [[Official Code - AdaPTS](https://github.com/abenechehab/AdaPTS)]

- [Harnessing Vision Models for Time Series Analysis: A Survey](https://arxiv.org/abs/2502.08869) `IJCAI 2025`

  - 13 Feb 2025, Jingchao Ni, et al.

  - [[Official Code - awesome-vision-time-series](https://github.com/D2I-Group/awesome-vision-time-series)]

- [HDT: Hierarchical Discrete Transformer for Multivariate Time Series Forecasting](https://arxiv.org/abs/2502.08302) `AAAI 2025`

  - 12 Feb 2025, Shibo Feng, et al.

  - [[Official Code - HDT](https://github.com/hdtkk/HDT)]

- [Are KANs Effective for Multivariate Time Series Forecasting?](https://arxiv.org/abs/2408.11306)

  - 11 Feb 2025, Xiao Han, et al.

  - [[Official Code - EasyTSF](https://github.com/smilehanCN/EasyTSF)]

- [xPatch: Dual-Stream Time Series Forecasting with Exponential Seasonal-Trend Decomposition](https://arxiv.org/abs/2412.17323) `AAAI 2025`

  - 11 Feb 2025, Artyom Stitsyuk, et al.

  - [[Official Code - xPatch](https://github.com/stitsyuk/xPatch)]

- [IN-Flow: Instance Normalization Flow for Non-stationary Time Series Forecasting](https://arxiv.org/abs/2401.16777) `KDD 2025`

  - 06 Feb 2025, Wei Fan, et al.

- [Error-quantified Conformal Inference for Time Series](https://arxiv.org/abs/2502.00818) `ICLR 2025`

  - 02 Feb 2025, Junxi Wu, et al.

  - [[Official Code - Error-quantified-Conformal-Inference](https://github.com/creator-xi/Error-quantified-Conformal-Inference)]

- [FreEformer: Frequency Enhanced Transformer for Multivariate Time Series Forecasting](https://arxiv.org/abs/2501.13989) `IJCAI 2025`

  - 23 Jan 2025, Wenzhen Yue, et al.

  - [[Official Code - FreEformer](https://github.com/jackyue1994/FreEformer)]

- [TVNet: A Novel Time Series Analysis Method Based on Dynamic Convolution and 3D-Variation](https://openreview.net/forum?id=MZDdTzN6Cy) `ICLR 2025`

  - 23 Jan 2025, Chenghan Li, et al.

- [Towards Lightweight Time Series Forecasting: a Patch-wise Transformer with Weak Data Enriching](https://arxiv.org/abs/2501.10448) `ICDE 2025`

  - 14 Jan 2025, Meng Wang, et al.

- [Battling the Non-stationarity in Time Series Forecasting via Test-time Adaptation](https://arxiv.org/abs/2501.04970) `AAAI 2025`

  - 09 Jan 2025, HyunGi Kim, et al.

  - [[Official Code - TAFAS](https://github.com/kimanki/TAFAS)]

- [The Tabular Foundation Model TabPFN Outperforms Specialized Time Series Forecasting Models Based on Simple Features](https://arxiv.org/abs/2501.02945) `TMLR 2026`

  - 09 Jan 2025, Shi Bin Hoo, et al.

  - [[Official Code - tabpfn-time-series](https://github.com/liam-sbhoo/tabpfn-time-series)]

- [Context-Alignment: Activating and Enhancing LLM Capabilities in Time Series](https://arxiv.org/abs/2501.03747) `ICLR 2025`

  - 07 Jan 2025, Yuxiao Hu, et al.

- [LMS-AutoTSF: Learnable Multi-Scale Decomposition and Integrated Autocorrelation for Time Series Forecasting](https://arxiv.org/abs/2412.06866) `Engineering Applications of Artificial Intelligence 2026`

  - 07 Jan 2025, Ibrahim Delibasoglu, et al.

  - [[Official Code - LMS-TSF](https://github.com/mribrahim/LMS-TSF)]

- [Sequence Complementor: Complementing Transformers For Time Series Forecasting with Learnable Sequences](https://arxiv.org/abs/2501.02735) `AAAI 2025`

  - 06 Jan 2025, Xiwen Chen, et al.

### 2024

- [AverageLinear: Enhance Long-Term Time series forcasting with simple averaging](https://arxiv.org/abs/2412.20727)

  - 30 Dec 2024, Gaoxiang Zhao, et al.

  - [[Official Code - AverageLinear](https://github.com/UniqueoneZ/AverageLinear)]

- [TimeRAF: Retrieval-Augmented Foundation model for Zero-shot Time Series Forecasting](https://arxiv.org/abs/2412.20810) `TKDE 2025`

  - 30 Dec 2024, Huanyu Zhang, et al.

- [Unlocking the Power of Patch: Patch-Based MLP for Long-Term Time Series Forecasting](https://arxiv.org/abs/2405.13575) `AAAI 2025`

  - 25 Dec 2024, Peiwang Tang, et al.

- [Hierarchical Classification Auxiliary Network for Time Series Forecasting](https://arxiv.org/abs/2405.18975) `AAAI 2025`

  - 24 Dec 2024, Yanru Sun, et al.

  - [[Official Code - HCAN](https://github.com/syrgithub/hcan)]

- [DUET: Dual Clustering Enhanced Multivariate Time Series Forecasting](https://arxiv.org/abs/2412.10859) `KDD 2025`

  - 23 Dec 2024, Xiangfei Qiu, et al.

  - [[Official Code - DUET](https://github.com/decisionintelligence/duet)]

- [WPMixer: Efficient Multi-Resolution Mixing for Long-Term Time Series Forecasting](https://arxiv.org/abs/2412.17176) `AAAI 2025`

  - 22 Dec 2024, Md Mahmuddun Nabi Murad, et al.

  - [[Official Code - WPMixer](https://github.com/Secure-and-Intelligent-Systems-Lab/WPMixer)]

- [TimeRAG: BOOSTING LLM Time Series Forecasting via Retrieval-Augmented Generation](https://arxiv.org/abs/2412.16643) `ICASSP 2025`

  - 21 Dec 2024, Silin Yang, et al.

- [Cherry-Picking in Time Series Forecasting: How to Select Datasets to Make Your Model Shine](https://arxiv.org/abs/2412.14435) `AAAI 2025`

  - 19 Dec 2024, Luis Roque, et al.

  - [[Official Code - bench](https://github.com/luisroque/bench)]

- [CSformer: Combining Channel Independence and Mixing for Robust Multivariate Time Series Forecasting](https://arxiv.org/abs/2312.06220) `AAAI 2025`

  - 17 Dec 2024, Haoxin Wang, et al.

- [LiNo: Advancing Recursive Residual Decomposition of Linear and Nonlinear Patterns for Robust Time Series Forecasting](https://arxiv.org/abs/2410.17159)

  - 17 Dec 2024, Guoqi Yu, et al.

  - [[Official Code - LiNo](https://github.com/levi-ackman/lino)]

- [TimeCHEAT: A Channel Harmony Strategy for Irregularly Sampled Multivariate Time Series Analysis](https://arxiv.org/abs/2412.12886) `AAAI 2025`

  - 17 Dec 2024, Jiexi Liu, et al.

  - [[Official Code - TimeCHEAT](https://github.com/Alrash/TimeCHEAT)]

- [ChatTime: A Unified Multimodal Time Series Foundation Model Bridging Numerical and Textual Data](https://arxiv.org/abs/2412.11376) `AAAI 2025`

  - 16 Dec 2024, Chengsen Wang, et al.

  - [[Official Code - ChatTime](https://github.com/forestsking/chattime)]

- [ConvTimeNet: A Deep Hierarchical Fully Convolutional Model for Multivariate Time Series Analysis](https://arxiv.org/abs/2403.01493) `WWW 2025 Companion`

  - 14 Dec 2024, Mingyue Cheng, et al.

  - [[Official Code - ConvTimeNet](https://github.com/Mingyue-Cheng/ConvTimeNet)]

- [Auto-Regressive Moving Diffusion Models for Time Series Forecasting](https://arxiv.org/abs/2412.09328) `AAAI 2025`

  - 12 Dec 2024, Jiaxin Gao, et al.

  - [[Official Code - ARMD](https://github.com/daxin007/ARMD)]

- [Rethinking Time Series Forecasting with LLMs via Nearest Neighbor Contrastive Learning](https://arxiv.org/abs/2412.04806)

  - 06 Dec 2024, Jayanie Bogahawatte, et al.

- [Area2Area Forecasting: Looser Constraints, Better Predictions](https://doi.org/10.1016/j.ins.2024.121715) `Information Sciences 2025`

  - 29 Nov 2024, Yuning Wei, et al.

  - [[Official Code](https://github.com/OrigamiSL/A2A)]

- [Disentangled Interpretable Representation for Efficient Long-term Time Series Forecasting](https://arxiv.org/abs/2411.17257) `DASFAA 2026`

  - 26 Nov 2024, Yuang Zhao, et al.

  - [[Official Code - DiPE-Linear](https://github.com/wintertee/dipe-linear)]

- [Rethinking the Power of Timestamps for Robust Time Series Forecasting: A Global-Local Fusion Perspective](https://arxiv.org/abs/2409.18696) `NeurIPS 2024`

  - 13 Nov 2024, Chengsen Wang, et al.

  - [[Official Code - GLAFF](https://github.com/ForestsKing/GLAFF)]

- [Scaling Law for Time Series Forecasting](https://arxiv.org/abs/2405.15124) `NeurIPS 2024`

  - 09 Nov 2024, Jingzhe Shi, et al.

  - [[Official Code - ScalingLawForTimeSeriesForecasting](https://github.com/jingzheshi/scalinglawfortimeseriesforecasting)]

- [EffiCANet: Efficient Time Series Forecasting with Convolutional Attention](https://arxiv.org/abs/2411.04669)

  - 07 Nov 2024, Xinxing Zhou, et al.

- [Peri-midFormer: Periodic Pyramid Transformer for Time Series Analysis](https://arxiv.org/abs/2411.04554) `NeurIPS 2024`

  - 07 Nov 2024, Qiang Wu, et al.

  - [[Official Code - Peri-midFormer](https://github.com/WuQiangXDU/Peri-midFormer)]

- [From Similarity to Superiority: Channel Clustering for Time Series Forecasting](https://arxiv.org/abs/2404.01340) `NeurIPS 2024`

  - 06 Nov 2024, Jialin Chen, et al.

  - [[Official Code - TimeSeriesCCM](https://github.com/graph-and-geometric-learning/timeseriesccm)]

- [A Mamba Foundation Model for Time Series Forecasting](https://arxiv.org/abs/2411.02941)

  - 05 Nov 2024, Haoyu Ma, et al.

- [Cross-Domain Pre-training with Language Models for Transferable Time Series Representations](https://arxiv.org/abs/2403.12372) `WSDM 2025`

  - 05 Nov 2024, Mingyue Cheng, et al.

  - [[Official Code - CrossTimeNet](https://github.com/mingyue-cheng/crosstimenet)]

- [Not All Frequencies Are Created Equal:Towards a Dynamic Fusion of Frequencies in Time-Series Forecasting](https://arxiv.org/abs/2407.12415) `ACM MM 2024`

  - 05 Nov 2024, Xingyu Zhang, et al.

  - [[Official Code - FreDF](https://github.com/Zh-XY22/FreDF)]

- [ElasTST: Towards Robust Varied-Horizon Forecasting with Elastic Time-Series Transformer](https://arxiv.org/abs/2411.01842) `NeurIPS 2024`

  - 04 Nov 2024, Jiawen Zhang, et al.

  - [[Official Code - ElasTST](https://github.com/microsoft/ProbTS/tree/elastst)]

- [FilterNet: Harnessing Frequency Filters for Time Series Forecasting](https://arxiv.org/abs/2411.01623) `NeurIPS 2024`

  - 03 Nov 2024, Kun Yi, et al.

  - [[Official Code - FilterNet](https://github.com/aikunyi/filternet)]

- [Ada-MSHyper: Adaptive Multi-Scale Hypergraph Transformer for Time Series Forecasting](https://arxiv.org/abs/2410.23992) `NeurIPS 2024`

  - 31 Oct 2024, Zongjiang Shang, et al.

  - [[Official Code - Ada-MSHyper](https://github.com/shangzongjiang/Ada-MSHyper)]

- [FlexTSF: A Universal Forecasting Model for Time Series with Variable Regularities](https://arxiv.org/abs/2410.23160) `TKDE 2026`

  - 30 Oct 2024, Jingge Xiao, et al.

  - [[Official Code - FlexTSF](https://github.com/jingge326/flextsf)]

- [From News to Forecast: Integrating Event Analysis in LLM-Based Time Series Forecasting with Reflection](https://arxiv.org/abs/2409.17515) `NeurIPS 2024`

  - 30 Oct 2024, Xinlei Wang, et al.

  - [[Official Code - From_News_to_Forecast](https://github.com/ameliawong1996/From_News_to_Forecast)]

- [Sequential Order-Robust Mamba for Time Series Forecasting](https://arxiv.org/abs/2410.23356) `NeurIPS 2024 Workshop`

  - 30 Oct 2024, Seunghan Lee, et al.

- [LTBoost: Boosted Hybrids of Ensemble Linear and Gradient Algorithms for the Long-term Time Series Forecasting](https://dl.acm.org/doi/10.1145/3627673.3679527) `CIKM 2024`

  - 21 Oct 2024, Hubert Truchan, et al.

  - [[Official Code - LTBoost](https://github.com/hubtru/LTBoost)]

- [TimeMixer++: A General Time Series Pattern Machine for Universal Predictive Analysis](https://arxiv.org/abs/2410.16032) `ICLR 2025`

  - 21 Oct 2024, Shiyu Wang, et al.

  - [[Official Code - TimeMixer](https://github.com/kwuking/TimeMixer)]

- [HiPPO-KAN: Efficient KAN Model for Time Series Analysis](https://arxiv.org/abs/2410.14939)

  - 19 Oct 2024, SangJong Lee, et al.

- [Parsimony or Capability? Decomposition Delivers Both in Long-term Time Series Forecasting](https://arxiv.org/abs/2401.11929) `NeurIPS 2024`

  - 16 Oct 2024, Jinliang Deng, et al.

- [LLM-Mixer: Multiscale Mixing in LLMs for Time Series Forecasting](https://arxiv.org/abs/2410.11674) `ACL 2025 Workshop`

  - 15 Oct 2024, Md Kowsher, et al.

  - [[Official Code - LLMMixer](https://github.com/Kowsher/LLMMixer)]

- [Moirai-MoE: Empowering Time Series Foundation Models with Sparse Mixture of Experts](https://arxiv.org/abs/2410.10469) `ICML 2025`

  - 14 Oct 2024, Xu Liu, et al.

  - [[Official Code - moirai-moe-1](https://github.com/SalesforceAIResearch/uni2ts/tree/main/project/moirai-moe-1)]

- [Learning Pattern-Specific Experts for Time Series Forecasting Under Patch-level Distribution Shift](https://arxiv.org/abs/2410.09836) `NeurIPS 2025`

  - 13 Oct 2024, Yanru Sun, et al.

  - [[Official Code - TFPS](https://github.com/syrGitHub/TFPS)]

- [Are Self-Attentions Effective for Time Series Forecasting?](https://arxiv.org/abs/2405.16877) `NeurIPS 2024`

  - 12 Oct 2024, Dongbin Kim, et al.

  - [[Official Code - CATS](https://github.com/dongbeank/cats)]

- [Mamba4Cast: Efficient Zero-Shot Time Series Forecasting with State Space Models](https://arxiv.org/abs/2410.09385)

  - 12 Oct 2024, Sathya Kamesh Bhethanabhotla, et al.

  - [[Official Code - Mamba4Cast](https://github.com/automl/mamba4cast)]

- [TimeBridge: Non-Stationarity Matters for Long-term Time Series Forecasting](https://arxiv.org/abs/2410.04442) `ICML 2025`

  - 12 Oct 2024, Peiyuan Liu, et al.

  - [[Official Code - TimeBridge](https://github.com/hank0626/timebridge)]

- [Time-FFM: Towards LM-Empowered Federated Foundation Model for Time Series Forecasting](https://arxiv.org/abs/2405.14252) `NeurIPS 2024`

  - 08 Oct 2024, Qingxiang Liu, et al.

- [Timer-XL: Long-Context Transformers for Unified Time Series Forecasting](https://arxiv.org/abs/2410.04803) `ICLR 2025`

  - 07 Oct 2024, Yong Liu, et al.

- [Autoregressive Moving-average Attention Mechanism for Time Series Forecasting](https://arxiv.org/abs/2410.03159) `ICML 2025`

  - 04 Oct 2024, Jiecheng Lu, et al.

  - [[Official Code - ARMA-Attention](https://github.com/ljc-fvnr/arma-attention)]

- [MMFNet: Multi-Scale Frequency Masking Neural Network for Multivariate Time Series Forecasting](https://arxiv.org/abs/2410.02070) `SAC 2026`

  - 02 Oct 2024, Aitian Ma, et al.

- [NuwaTS: a Foundation Model Mending Every Incomplete Time Series](https://arxiv.org/abs/2405.15317)

  - 02 Oct 2024, Jinguo Cheng, et al.

  - [[Official Code - NuwaTS](https://github.com/chengyui/nuwats)]

- [Frequency Adaptive Normalization For Non-stationary Time Series Forecasting](https://arxiv.org/abs/2409.20371) `NeurIPS 2024`

  - 30 Sep 2024, Weiwei Ye, et al.

  - [[Official Code - FAN](https://github.com/wayne155/FAN)]

- [Evolving Multi-Scale Normalization for Time Series Forecasting under Distribution Shifts](https://arxiv.org/abs/2409.19718)

  - 29 Sep 2024, Dalin Qin, et al.

  - [[Official Code - EvoMSN](https://github.com/qindalin/evomsn)]

- [CycleNet: Enhancing Time Series Forecasting through Modeling Periodic Patterns](https://arxiv.org/abs/2409.18479) `NeurIPS 2024`

  - 27 Sep 2024, Shengsheng Lin, et al.

  - [[Official Code - CycleNet](https://github.com/ACAT-SCUT/CycleNet)]

- [CMamba: Channel Correlation Enhanced State Space Models for Multivariate Time Series Forecasting](https://arxiv.org/abs/2406.05316)

  - 26 Sep 2024, Chaolv Zeng, et al.

  - [[Official Code - CMamba](https://github.com/zclzcl0223/CMamba)]

- [PGN: The RNN's New Successor is Effective for Long-Range Time Series Forecasting](https://arxiv.org/abs/2409.17703) `NeurIPS 2024`

  - 26 Sep 2024, Yuxin Jia, et al.

  - [[Official Code - TPGN](https://github.com/Water2sea/TPGN)]

- [Double-Path Adaptive-correlation Spatial-Temporal Inverted Transformer for Stock Time Series Forecasting](https://arxiv.org/abs/2409.15662) `ECAI 2025`

  - 24 Sep 2024, Wenbo Yan, et al.

- [Time-MoE: Billion-Scale Time Series Foundation Models with Mixture of Experts](https://arxiv.org/abs/2409.16040) `ICLR 2025`

  - 24 Sep 2024, Xiaoming Shi, et al.

  - [[Official Code - Time-MoE](https://github.com/time-moe/time-moe)]

- [D2Vformer: A Flexible Time Series Prediction Model Based on Time Position Embedding](https://arxiv.org/abs/2409.11024) `TNNLS 2026`

  - 17 Sep 2024, Xiaobao Song, et al.

  - [[Official Code - D2Vformer](https://github.com/TeamofHaoWang/D2Vformer)]

- [TimeDiT: General-purpose Diffusion Transformers for Time Series Foundation Model](https://arxiv.org/abs/2409.02322) `ICML 2024 Workshop`

  - 03 Sep 2024, Defu Cao, et al.

- [VisionTS: Visual Masked Autoencoders Are Free-Lunch Zero-Shot Time Series Forecasters](https://arxiv.org/abs/2408.17253) `ICML 2025`

  - 30 Aug 2024, Mouxiang Chen, et al.

  - [[Official Code - VisionTS](https://github.com/keytoyze/visionts)]

- [Mamba or Transformer for Time Series Forecasting? Mixture of Universals (MoU) Is All You Need](https://arxiv.org/abs/2408.15997)

  - 28 Aug 2024, Sijia Peng, et al.

  - [[Official Code - mou](https://github.com/lunaaa95/mou)]

- [PRformer: Pyramidal Recurrent Transformer for Multivariate Time Series Forecasting](https://arxiv.org/abs/2408.10483) `Neural Networks 2025`

  - 20 Aug 2024, Yongbo Yu, et al.

  - [[Official Code - PRformer](https://github.com/usualheart/prformer)]

- [Unlocking the Power of LSTM for Long Term Time Series Forecasting](https://arxiv.org/abs/2408.10006) `AAAI 2025`

  - 19 Aug 2024, Yaxuan Kong, et al.

- [Rethinking Channel Dependence for Multivariate Time Series Forecasting: Learning from Leading Indicators](https://arxiv.org/abs/2401.17548) `ICLR 2024`

  - 13 Aug 2024, Lifan Zhao, et al.

  - [[Official Code - LIFT](https://github.com/sjtu-dmtai/lift)]

- [Bidirectional Generative Pre-training for Improving Time Series Representation Learning](https://arxiv.org/abs/2402.09558)

  - 11 Aug 2024, Ziyang Song, et al.

  - [[Official Code - BiTimelyGPT](https://github.com/li-lab-mcgill/bitimelygpt)]

- [Scalable Transformer for High Dimensional Multivariate Time Series Forecasting](https://arxiv.org/abs/2408.04245) `CIKM 2024`

  - 08 Aug 2024, Xin Zhou, et al.

  - [[Official Code - ScalableTransformer4HighDimensionMTSF](https://github.com/xinzzzhou/scalabletransformer4highdimensionmtsf)]

- [RHiOTS: A Framework for Evaluating Hierarchical Time Series Forecasting Algorithms](https://arxiv.org/abs/2408.03399) `KDD 2024`

  - 06 Aug 2024, Luis Roque, et al.

  - [[Official Code - robustness_hierarchical_time_series_forecasting_algorithms](https://github.com/luisroque/robustness_hierarchical_time_series_forecasting_algorithms)]

- [Fine-grained Attention in Hierarchical Transformers for Tabular Time-series](https://arxiv.org/abs/2406.15327)

  - 02 Aug 2024, Raphael Azorin, et al.

  - [[Official Code - fieldy](https://github.com/raphaaal/fieldy)]

- [HiMTM: Hierarchical Multi-Scale Masked Time Series Modeling with Self-Distillation for Long-Term Forecasting](https://arxiv.org/abs/2401.05012) `CIKM 2024`

  - 01 Aug 2024, Shubao Zhao, et al.

- [DAM: Towards A Foundation Model for Time Series Forecasting](https://arxiv.org/abs/2407.17880) `ICLR 2024`

  - 25 Jul 2024, Luke Darlow, et al.

- [A Survey of Explainable Artificial Intelligence (XAI) in Financial Time Series Forecasting](https://arxiv.org/abs/2407.15909) `ACM Computing Surveys 2025`

  - 22 Jul 2024, Pierre-Daniel Arsenault, et al.

- [Omni-Dimensional Frequency Learner for General Time Series Analysis](https://arxiv.org/abs/2407.10419)

  - 19 Jul 2024, Xianing Chen, et al.

- [Deep Functional Factor Models: Forecasting High-Dimensional Functional Time Series via Bayesian Nonparametric Factorization](https://arxiv.org/abs/2305.14543) `ICML 2024`

  - 18 Jul 2024, Yirui Liu, et al.

  - [[Official Code - df2m](https://github.com/yiruiliu110/df2m)]

- [Deep Time Series Models: A Comprehensive Survey and Benchmark](https://arxiv.org/abs/2407.13278) `TPAMI 2026`

  - 18 Jul 2024, Yuxuan Wang, et al.

  - [[Official Code - Time-Series-Library](https://github.com/thuml/Time-Series-Library)]

- [Long Input Sequence Network for Long Time Series Forecasting](https://arxiv.org/abs/2407.15869)

  - 18 Jul 2024, Chao Ma, et al.

- [Revisiting Attention for Multivariate Time Series Forecasting](https://arxiv.org/abs/2407.13806) `AAAI 2025`

  - 18 Jul 2024, Haixiang Wu, et al.

  - [[Official Code - FSatten-SOatten](https://github.com/Joeland4/FSatten-SOatten)]

- [Large Pre-trained time series models for cross-domain Time series analysis tasks](https://arxiv.org/abs/2311.11413) `NeurIPS 2024`

  - 11 Jul 2024, Harshavardhan Kamarthi, et al.

- [Loss Shaping Constraints for Long-Term Time Series Forecasting](https://arxiv.org/abs/2402.09373) `ICML 2024`

  - 11 Jul 2024, Ignacio Hounie, et al.

- [ViTime: A Visual Intelligence-Based Foundation Model for Time Series Forecasting](https://arxiv.org/abs/2407.07311) `TMLR 2025`

  - 10 Jul 2024, Luoxiao Yang, et al.

  - [[Official Code - ViTime](https://github.com/IkeYang/ViTime)]

- [S2IP-LLM: Semantic Space Informed Prompt Learning with LLM for Time Series Forecasting](https://arxiv.org/abs/2403.05798) `ICML 2024`

  - 07 Jul 2024, Zijie Pan, et al.

  - [[Official Code - S2IP-LLM](https://github.com/panzijie825/s2ip-llm)]

- [Fredformer: Frequency Debiased Transformer for Time Series Forecasting](https://arxiv.org/abs/2406.09009) `KDD 2024`

  - 03 Jul 2024, Xihao Piao, et al.

  - [[Official Code - Fredformer](https://github.com/chenzrg/fredformer)]

- [Revitalizing Multivariate Time Series Forecasting: Learnable Decomposition with Inter-Series Dependencies and Intra-Series Variations Modeling](https://arxiv.org/abs/2402.12694) `ICML 2024`

  - 01 Jul 2024, Guoqi Yu, et al.

  - [[Official Code - Leddam](https://github.com/Levi-Ackman/Leddam)]

- [Addressing Prediction Delays in Time Series Forecasting: A Continuous GRU Approach with Derivative Regularization](https://arxiv.org/abs/2407.01622) `KDD 2024`

  - 29 Jun 2024, SheoYon Jhin, et al.

  - [[Official Code - CONTIME](https://github.com/sheoyon-jhin/contime)]

- [Deep Frequency Derivative Learning for Non-stationary Time Series Forecasting](https://arxiv.org/abs/2407.00502) `IJCAI 2024`

  - 29 Jun 2024, Wei Fan, et al.

- [SigKAN: Signature-Weighted Kolmogorov-Arnold Networks for Time Series](https://arxiv.org/abs/2406.17890)

  - 25 Jun 2024, Hugo Inzirillo, et al.

  - [[Official Code - SigKAN](https://github.com/remigenet/SigKAN)]

- [Are Language Models Actually Useful for Time Series Forecasting?](https://arxiv.org/abs/2406.16964) `NeurIPS 2024`

  - 22 Jun 2024, Mingtian Tan, et al.

  - [[Official Code - TS_Models](https://github.com/bennytmt/ts_models)]

- [DeciMamba: Exploring the Length Extrapolation Potential of Mamba](https://arxiv.org/abs/2406.14528) `ICLR 2025`

  - 20 Jun 2024, Assaf Ben-Kish, et al.

  - [[Official Code - DeciMamba](https://github.com/assafbk/decimamba)]

- [Understanding Different Design Choices in Training Large Time Series Models](https://arxiv.org/abs/2406.14045)

  - 20 Jun 2024, Yu-Neng Chuang, et al.

  - [[Official Code - ltsm](https://github.com/daochenzha/ltsm/)]

- [Foundation Models for Time Series Analysis: A Tutorial and Survey](https://arxiv.org/abs/2403.14735) `KDD 2024`

  - 18 Jun 2024, Yuxuan Liang, et al.

- [Generative Pretrained Hierarchical Transformer for Time Series Forecasting](https://arxiv.org/abs/2402.16516) `KDD 2024`

  - 18 Jun 2024, Zhiding Liu, et al.

  - [[Official Code - GPHT](https://github.com/icantnamemyself/gpht)]

- [ProbTS: Benchmarking Point and Distributional Forecasting across Diverse Prediction Horizons](https://arxiv.org/abs/2310.07446) `NeurIPS 2024`

  - 17 Jun 2024, Jiawen Zhang, et al.

  - [[Official Code - ProbTS](https://github.com/microsoft/probts)]

- [LLMFactor: Extracting Profitable Factors through Prompts for Explainable Stock Movement Prediction](https://arxiv.org/abs/2406.10811) `ACL 2024 Findings`

  - 16 Jun 2024, Meiyun Wang, et al.

- [RPMixer: Shaking Up Time Series Forecasting with Random Projections for Large Spatial-Temporal Data](https://arxiv.org/abs/2402.10487) `KDD 2024`

  - 12 Jun 2024, Chin-Chia Michael Yeh, et al.

- [SOFTS: Efficient Multivariate Time Series Forecasting with Series-Core Fusion](https://arxiv.org/abs/2404.14197) `NeurIPS 2024`

  - 12 Jun 2024, Lu Han, et al.

  - [[Official Code - SOFTS](https://github.com/secilia-cxy/softs)]

- [Time-MMD: A New Multi-Domain Multimodal Dataset for Time Series Analysis](https://arxiv.org/abs/2406.08627) `NeurIPS 2024`

  - 12 Jun 2024, Haoxin Liu, et al.

  - [[Official Code - Time-MMD](https://github.com/adityalab/time-mmd)]

- [A Survey on Diffusion Models for Time Series and Spatio-Temporal Data](https://arxiv.org/abs/2404.18886) `ACM Computing Surveys 2026`

  - 11 Jun 2024, Yiyuan Yang, et al.

  - [[Official Code - Awesome-TimeSeries-SpatioTemporal-Diffusion-Model](https://github.com/yyysjz1997/awesome-timeseries-spatiotemporal-diffusion-model)]

- [Calibration of Time-Series Forecasting: Detecting and Adapting Context-Driven Distribution Shift](https://arxiv.org/abs/2310.14838) `KDD 2024`

  - 11 Jun 2024, Mouxiang Chen, et al.

  - [[Official Code - Calibration-CDS](https://github.com/half111/calibration_cds)]

- [When and How: Learning Identifiable Latent States for Nonstationary Time Series Forecasting](https://arxiv.org/abs/2402.12767)

  - 07 Jun 2024, Zijian Li, et al.

- [Adaptive Multi-Scale Decomposition Framework for Time Series Forecasting](https://arxiv.org/abs/2406.03751) `AAAI 2025`

  - 06 Jun 2024, Yifan Hu, et al.

  - [[Official Code - AMD](https://github.com/troubadour000/amd)]

- [Kolmogorov-Arnold Networks for Time Series: Bridging Predictive Power and Interpretability](https://arxiv.org/abs/2406.02496)

  - 04 Jun 2024, Kunpeng Xu, et al.

- [Timer: Generative Pre-trained Transformers Are Large Time Series Models](https://arxiv.org/abs/2402.02368) `ICML 2024`

  - 04 Jun 2024, Yong Liu, et al.

  - [[Official Code - Large-Time-Series-Model](https://github.com/thuml/Large-Time-Series-Model)]

- [SAMformer: Unlocking the Potential of Transformers in Time Series Forecasting with Sharpness-Aware Minimization and Channel-Wise Attention](https://arxiv.org/abs/2402.10198) `ICML 2024`

  - 03 Jun 2024, Romain Ilbert, et al.

  - [[Official Code - samformer](https://github.com/romilbert/samformer)]

- [SparseTSF: Modeling Long-term Time Series Forecasting with 1k Parameters](https://arxiv.org/abs/2405.00946) `ICML 2024`

  - 03 Jun 2024, Shengsheng Lin, et al.

  - [[Official Code - SparseTSF](https://github.com/lss-1138/SparseTSF)]

- [BayOTIDE: Bayesian Online Multivariate Time series Imputation with functional decomposition](https://arxiv.org/abs/2308.14906) `ICML 2024`

  - 30 May 2024, Shikai Fang, et al.

  - [[Official Code - BayOTIDE](https://github.com/xuangu-fang/bayotide)]

- [Efficient and Effective Time-Series Forecasting with Spiking Neural Networks](https://arxiv.org/abs/2402.01533) `ICML 2024`

  - 29 May 2024, Changze Lv, et al.

  - [[Official Code - SeqSNN](https://github.com/microsoft/seqsnn)]

- [UNITS: A Unified Multi-Task Time Series Model](https://arxiv.org/abs/2403.00131) `NeurIPS 2024`

  - 29 May 2024, Shanghua Gao, et al.

  - [[Official Code - UniTS](https://github.com/mims-harvard/UniTS)]

- [ForecastGrapher: Redefining Multivariate Time Series Forecasting with Graph Neural Networks](https://arxiv.org/abs/2405.18036)

  - 28 May 2024, Wanlin Cai, et al.

- [MambaTS: Improved Selective State Space Models for Long-term Time Series Forecasting](https://arxiv.org/abs/2405.16440) `Pattern Recognition 2026`

  - 26 May 2024, Xiuding Cai, et al.

  - [[Official Code - MambaTS-pytorch](https://github.com/XiudingCai/MambaTS-pytorch)]

- [CALF: Aligning LLMs for Time Series Forecasting via Cross-modal Fine-Tuning](https://arxiv.org/abs/2403.07300) `AAAI 2025`

  - 23 May 2024, Peiyuan Liu, et al.

  - [[Official Code - CALF](https://github.com/Hank0626/CALF)]

- [TimeMixer: Decomposable Multiscale Mixing for Time Series Forecasting](https://arxiv.org/abs/2405.14616) `ICLR 2024`

  - 23 May 2024, Shiyu Wang, et al.

  - [[Official Code - TimeMixer](https://github.com/kwuking/TimeMixer)]

- [GinAR: An End-To-End Multivariate Time Series Forecasting Model Suitable for Variable Missing](https://arxiv.org/abs/2405.11333) `KDD 2024`

  - 18 May 2024, Chengqing Yu, et al.

  - [[Official Code - GinAR](https://github.com/chengqingyu/ginar)]

- [Bi-Mamba+: Bidirectional Mamba for Time Series Forecasting](https://arxiv.org/abs/2404.15772)

  - 17 May 2024, Aobo Liang, et al.

- [DGCformer: Deep Graph Clustering Transformer for Multivariate Time Series Forecasting](https://arxiv.org/abs/2405.08440)

  - 14 May 2024, Qinshuo Liu, et al.

- [Multi-Scale Dilated Convolution Network for Long-Term Time Series Forecasting](https://arxiv.org/abs/2405.05499)

  - 14 May 2024, Feifei Li, et al

- [Kolmogorov-Arnold Networks (KANs) for Time Series Analysis](https://arxiv.org/abs/2405.08790) `GLOBECOM 2024 Workshop`

  - 14 May 2024, Cristian J. Vaca-Rubio, et al.

- [TKAN: Temporal Kolmogorov-Arnold Networks](https://arxiv.org/abs/2405.07344)

  - 12 May 2024, Remi Genet, et al.

  - [[Official Code - TKAN](https://github.com/remigenet/tkan)]

- [DTMamba : Dual Twin Mamba for Time Series Forecasting](https://arxiv.org/abs/2405.07022) `Tsinghua Science and Technology 2026`

  - 11 May 2024, Zexue Wu, et al.

- [Time Evidence Fusion Network: Multi-source View in Long-Term Time Series Forecasting](https://arxiv.org/abs/2405.06419) `TPAMI 2025`

  - 10 May 2024, Tianxiang Zhan, et al.

  - [[Official Code - TEFN](https://github.com/ztxtech/Time-Evidence-Fusion-Network)]

- [T-Rep: Representation Learning for Time Series using Time-Embeddings](https://arxiv.org/abs/2310.04486) `ICLR 2024`

  - 09 May 2024, Archibald Fraikin, et al.

  - [[Official Code - T-Rep](https://github.com/let-it-care/t-rep)]

- [A Survey of Time Series Foundation Models: Generalizing Time Series Representation with Large Language Model](https://arxiv.org/abs/2405.02358)

  - 07 May 2024, Jiexia Ye, et al.

  - [[Official Code - Awesome-TimeSeries-LLM-FM](https://github.com/start2020/awesome-timeseries-llm-fm)]

- [TSLANet: Rethinking Transformers for Time Series Representation Learning](https://arxiv.org/abs/2404.08472) `ICML 2024`

  - 06 May 2024, Emadeldeen Eldele, et al.

  - [[Official Code - TSLANet](https://github.com/emadeldeen24/tslanet)]

- [Irregular Multivariate Time Series Forecasting: A Transformable Patching Graph Neural Networks Approach](https://openreview.net/forum?id=UZlMXUGI6e) `ICML 2024`

  - 02 May 2024, Weijia Zhang, et al.

- [Biased Temporal Convolution Graph Network for Time Series Forecasting with Missing Values](https://openreview.net/forum?id=O9nZCwdGcG) `ICLR 2024`

  - 21 Apr 2024, Xiaodan Chen, et al.

  - [[Official Code - BiTGraph](https://github.com/chenxiaodanhit/BiTGraph)]

- [A decoder-only foundation model for time-series forecasting](https://arxiv.org/abs/2310.10688) `ICML 2024`

  - 17 Apr 2024, Abhimanyu Das, et al.

  - [[Official Code - timesfm](https://github.com/google-research/timesfm)]

- [Towards Transparent Time Series Forecasting](https://openreview.net/forum?id=TYXtXLYHpR) `ICLR 2024`

  - 15 Apr 2024, Krzysztof Kacprzyk, et al.

- [Tiny Time Mixers (TTMs): Fast Pre-trained Models for Enhanced Zero/Few-Shot Forecasting of Multivariate Time Series](https://arxiv.org/abs/2401.03955) `NeurIPS 2024`

  - 09 Apr 2024, Vijay Ekambaram, et al.

  - [[Official Code - granite-tsfm](https://github.com/ibm-granite/granite-tsfm)]

- [ATFNet: Adaptive Time-Frequency Ensembled Network for Long-term Time Series Forecasting](https://arxiv.org/abs/2404.05192)

  - 08 Apr 2024, Hengyu Ye, et al.

  - [[Official Code - ATFNet](https://github.com/yhyhyhyhyhy/atfnet)]

- [Is Mamba Effective for Time Series Forecasting?](https://arxiv.org/abs/2403.11144) `Neurocomputing 2025`

  - 02 Apr 2024, Zihan Wang, et al.

  - [[Official Code - S-D-Mamba](https://github.com/wzhwzhwzh0921/S-D-Mamba)]

- [TEMPO: Prompt-based Generative Pre-trained Transformer for Time Series Forecasting](https://arxiv.org/abs/2310.04948) `ICLR 2024`

  - 02 Apr 2024, Defu Cao, et al.

  - [[Official Code - TEMPO](https://github.com/dc-research/tempo)]

- [MambaMixer: Efficient Selective State Space Models with Dual Token and Channel Selection](https://arxiv.org/abs/2403.19888)

  - 29 Mar 2024, Ali Behrouz, et al.

- [TFB: Towards Comprehensive and Fair Benchmarking of Time Series Forecasting Methods](https://arxiv.org/abs/2403.20150) `VLDB 2024`

  - 29 Mar 2024, Xiangfei Qiu, et al.

  - [[Official Code - TFB](https://github.com/decisionintelligence/TFB)]

- [An Analysis of Linear Time Series Forecasting Models](https://arxiv.org/abs/2403.14587) `ICML 2024`

  - 25 Mar 2024, William Toner, et al.

  - [[Official Code - linear-forecasting](https://github.com/sir-lab/linear-forecasting)]

- [An End-to-End Structure with Novel Position Mechanism and Improved EMD for Stock Forecasting](https://arxiv.org/abs/2404.07969) `ICONIP 2023`

  - 25 Mar 2024, Chufeng Li, et al.

  - [[Official Code - ACEFormer](https://github.com/durandallee/aceformer)]

- [HDMixer: Hierarchical Dependency with Extendable Patch for Multivariate Time Series Forecasting](https://ojs.aaai.org/index.php/AAAI/article/view/29155) `AAAI 2024`

  - 24 Mar 2024, Qihe Huang, et al.

- [Latent Diffusion Transformer for Probabilistic Time Series Forecasting](https://ojs.aaai.org/index.php/AAAI/article/view/29085) `AAAI 2024`

  - 24 Mar 2024, Shibo Feng, et al.

- [StockMixer: A Simple Yet Strong MLP-Based Architecture for Stock Price Forecasting](https://ojs.aaai.org/index.php/AAAI/article/view/28681) `AAAI 2024`

  - 24 Mar 2024, Jinyong Fan, et al.

  - [[Official Code - StockMixer](https://github.com/SJTU-Quant/StockMixer)]

- [ModernTCN: A Modern Pure Convolution Structure for General Time Series Analysis](https://openreview.net/forum?id=vpJMJerXHU) `ICLR 2024`

  - 22 Mar 2024, Donghao Luo, et al.

  - [[Official Code - ModernTCN](https://github.com/luodhhh/ModernTCN)]

- [SiMBA: Simplified Mamba-Based Architecture for Vision and Multivariate Time series](https://arxiv.org/abs/2403.15360)

  - 22 Mar 2024, Badri N. Patro, et al.

  - [[Official Code - simba](https://github.com/badripatro/simba)]

- [iTransformer: Inverted Transformers Are Effective for Time Series Forecasting](https://arxiv.org/abs/2310.06625) `ICLR 2024`

  - 14 Mar 2024, Yong Liu, et al.

  - [[Official Code - iTransformer](https://github.com/thuml/iTransformer)]

- [Self-Supervised Learning for Time Series: Contrastive or Generative?](https://arxiv.org/abs/2403.09809) `IJCAI 2023 Workshop`

  - 14 Mar 2024, Ziyu Liu, et al.

  - [[Official Code - SSL_Comparison](https://github.com/dl4mhealth/ssl_comparison)]

- [TimeMachine: A Time Series is Worth 4 Mambas for Long-term Forecasting](https://arxiv.org/abs/2403.09898) `ECAI 2024`

  - 14 Mar 2024, Md Atik Ahamed, et al.

  - [[Official Code - TimeMachine](https://github.com/atik-ahamed/timemachine)]

- [TimeDRL: Disentangled Representation Learning for Multivariate Time-Series](https://arxiv.org/abs/2312.04142) `ICDE 2024`

  - 13 Mar 2024, Ching Chang, et al.

  - [[Official Code - TimeDRL](https://github.com/blacksnail789521/timedrl)]

- [Chronos: Learning the Language of Time Series](https://arxiv.org/abs/2403.07815) `TMLR 2024`

  - 12 Mar 2024, Abdul Fatir Ansari, et al.

  - [[Official Code - chronos-forecasting](https://github.com/amazon-science/chronos-forecasting)]

- [Multi-Patch Prediction: Adapting LLMs for Time Series Representation Learning](https://arxiv.org/abs/2402.04852) `ICML 2024`

  - 10 Mar 2024, Yuxuan Bian, et al.

  - [[Official Code - aLLM4TS](https://github.com/yxbian23/aLLM4TS)]

- [MG-TSD: Multi-Granularity Time Series Diffusion Models with Guided Learning Process](https://arxiv.org/abs/2403.05751) `ICLR 2024`

  - 09 Mar 2024, Xinyao Fan, et al.

  - [[Official Code - MG-TSD](https://github.com/hundredl/mg-tsd)]

- [Considering Nonstationary within Multivariate Time Series with Variational Hierarchical Transformer for Forecasting](https://arxiv.org/abs/2403.05406) `AAAI 2024`

  - 08 Mar 2024, Muyao Wang, et al.

  - [[Official Code - HTV_Trans](https://github.com/flare200020/HTV_Trans)]

- [Pathformer: Multi-scale Transformers with Adaptive Pathways for Time Series Forecasting](https://arxiv.org/abs/2402.05956) `ICLR 2024`

  - 07 Mar 2024, Peng Chen, et al.

  - [[Official Code - pathformer](https://github.com/decisionintelligence/pathformer)]

- [Periodicity Decoupling Framework for Long-term Series Forecasting](https://openreview.net/forum?id=dp27P5HBBt) `ICLR 2024`

  - 06 Mar 2024, Tao Dai, et al.

  - [[Official Code - PDF](https://github.com/Hank0626/PDF)]

- [InjectTST: A Transformer Method of Injecting Global Information into Independent Channels for Long Time Series Forecasting](https://arxiv.org/abs/2403.02814) `ICASSP 2025`

  - 05 Mar 2024, Ce Chi, et al.

- [CATS: Enhancing Multivariate Time Series Forecasting by Constructing Auxiliary Time Series as Exogenous Variables](https://arxiv.org/abs/2403.01673) `ICML 2024`

  - 04 Mar 2024, Jiecheng Lu, et al.

  - [[Official Code - CATS](https://github.com/LJC-FVNR/CATS)]

- [Diffusion-TS: Interpretable Diffusion for General Time Series Generation](https://arxiv.org/abs/2403.01742) `ICLR 2024`

  - 04 Mar 2024, Xinyu Yuan, et al.

  - [[Official Code - Diffusion-TS](https://github.com/y-debug-sys/diffusion-ts)]

- [Learning to Generate Explainable Stock Predictions using Self-Reflective Large Language Models](https://arxiv.org/abs/2402.03659) `WWW 2024`

  - 29 Feb 2024, Kelvin Koa, et al.

  - [[Official Code - SEP](https://github.com/koa-fin/sep)]

- [TimeXer: Empowering Transformers for Time Series Forecasting with Exogenous Variables](https://arxiv.org/abs/2402.19072) `NeurIPS 2024`

  - 29 Feb 2024, Yuxuan Wang, et al.

  - [[Official Code - TimeXer](https://github.com/thuml/timexer)]

- [TOTEM: TOkenized Time Series EMbeddings for General Time Series Analysis](https://arxiv.org/abs/2402.16412) `TMLR 2024`

  - 26 Feb 2024, Sabera Talukder, et al.

  - [[Official Code - TOTEM](https://github.com/saberatalukder/totem)]

- [LSTPrompt: Large Language Models as Zero-Shot Time Series Forecasters by Long-Short-Term Prompting](https://arxiv.org/abs/2402.16132) `ACL 2024 Findings`

  - 25 Feb 2024, Haoxin Liu, et al.

  - [[Official Code - lstprompt](https://github.com/AdityaLab/lstprompt)]

- [Deep Coupling Network For Multivariate Time Series Forecasting](https://arxiv.org/abs/2402.15134) `TOIS 2024`

  - 23 Feb 2024, Kun Yi, et al.

- [TEST: Text Prototype Aligned Embedding to Activate LLM's Ability for Time Series](https://arxiv.org/abs/2308.08241) `ICLR 2024`

  - 22 Feb 2024, Chenxi Sun, et al.

  - [[Official Code - TEST](https://github.com/scxsunchenxi/test)]

- [CARD: Channel Aligned Robust Blend Transformer for Time Series Forecasting](https://arxiv.org/abs/2305.12095) `ICLR 2024`

  - 16 Feb 2024, Wang Xue, et al.

  - [[Official Code - CARD](https://github.com/wxie9/card)]

- [ContiFormer: Continuous-Time Transformer for Irregular Time Series Modeling](https://arxiv.org/abs/2402.10635) `NeurIPS 2023`

  - 16 Feb 2024, Yuqi Chen, et al.

  - [[Official Code - ContiFormer](https://github.com/microsoft/SeqML/tree/main/ContiFormer)]

- [Large Language Models for Forecasting and Anomaly Detection: A Systematic Literature Review](https://arxiv.org/abs/2402.10350)

  - 15 Feb 2024, Jing Su, et al.

- [Lag-Llama: Towards Foundation Models for Probabilistic Time Series Forecasting](https://arxiv.org/abs/2310.08278)

  - 08 Feb 2024, Kashif Rasul, et al.

  - [[Official Code - lag-llama](https://github.com/time-series-foundation-models/lag-llama)]

- [MultiResFormer: Transformer with Adaptive Multi-Resolution Modeling for General Time Series Forecasting](https://arxiv.org/abs/2311.18780)

  - 08 Feb 2024, Linfeng Du, et al.

- [MOMENT: A Family of Open Time-series Foundation Models](https://arxiv.org/abs/2402.03885) `ICML 2024`

  - 06 Feb 2024, Mononito Goswami, et al.

  - [[Official Code - MOMENT](https://github.com/moment-timeseries-foundation-model/moment)]

- [DiffsFormer: A Diffusion Transformer on Stock Factor Augmentation](https://arxiv.org/abs/2402.06656)

  - 05 Feb 2024, Yuan Gao, et al.

- [Position Paper: What Can Large Language Models Tell Us about Time Series Analysis](https://arxiv.org/abs/2402.02713) `ICML 2024`

  - 05 Feb 2024, Ming Jin, et al.

- [AutoTimes: Autoregressive Time Series Forecasters via Large Language Models](https://arxiv.org/abs/2402.02370) `NeurIPS 2024`

  - 04 Feb 2024, Yong Liu, et al.

  - [[Official Code - AutoTimes](https://github.com/thuml/AutoTimes)]

- [Unified Training of Universal Time Series Forecasting Transformers](https://arxiv.org/abs/2402.02592) `ICML 2024`

  - 04 Feb 2024, Gerald Woo, et al.

  - [[Official Code - uni2ts](https://github.com/SalesforceAIResearch/uni2ts)]

- [RobustTSF: Towards Theory and Design of Robust Time Series Forecasting with Anomalies](https://arxiv.org/abs/2402.02032) `ICLR 2024`

  - 03 Feb 2024, Hao Cheng, et al.

  - [[Official Code - RobustTSF](https://github.com/haochenglouis/robusttsf)]

- [Large Language Models for Time Series: A Survey](https://arxiv.org/abs/2402.01801) `IJCAI 2024`

  - 02 Feb 2024, Xiyuan Zhang, et al.

  - [[Official Code - awesome-llm-time-series](https://github.com/xiyuanzh/awesome-llm-time-series)]

- [A Survey of Deep Learning and Foundation Models for Time Series Forecasting](https://arxiv.org/abs/2401.13912)

  - 25 Jan 2024, John A. Miller, et al.

- [LLM4TS: Aligning Pre-Trained LLMs as Data-Efficient Time-Series Forecasters](https://arxiv.org/abs/2308.08469) `TIST 2025`

  - 18 Jan 2024, Ching Chang, et al.

- [MSHyper: Multi-Scale Hypergraph Transformer for Long-Range Time Series Forecasting](https://arxiv.org/abs/2401.09261) `Information Sciences 2027`

  - 17 Jan 2024, Zongjiang Shang, et al.

- [RWKV-TS: Beyond Traditional Recurrent Neural Network for Time Series Tasks](https://arxiv.org/abs/2401.09093)

  - 17 Jan 2024, Haowen Hou, et al.

  - [[Official Code - RWKV-TS](https://github.com/howard-hou/RWKV-TS)]

- [CNN Kernels Can Be the Best Shapelets](https://openreview.net/forum?id=O8ouVV8PjF) `ICLR 2024`

  - 16 Jan 2024, Eric Qu, et al.

- [GAFormer: Enhancing Timeseries Transformers Through Group-Aware Embeddings](https://openreview.net/forum?id=c56TWtYp0W) `ICLR 2024`

  - 16 Jan 2024, Jingyun Xiao, et al.

  - [[Official Code - GAFormer](https://github.com/nerdslab/GAFormer)]

- [Generative Learning for Financial Time Series with Irregular and Scale-Invariant Patterns](https://openreview.net/forum?id=CdjnzWsQax) `ICLR 2024`

  - 16 Jan 2024, Hongbin Huang, et al.

- [Interpretable Sparse System Identification: Beyond Recent Deep Learning Techniques on Time-Series Prediction](https://openreview.net/forum?id=aFWUY3E7ws) `ICLR 2024`

  - 16 Jan 2024, Xiaoyi Liu, et al.

- [Leveraging Generative Models for Unsupervised Alignment of Neural Time Series Data](https://openreview.net/forum?id=9zhHVyLY4K) `ICLR 2024`

  - 16 Jan 2024, Ayesha Vermani, et al.

- [Self-Supervised Contrastive Learning for Long-term Forecasting](https://openreview.net/forum?id=nBCuRzjqK7) `ICLR 2024`

  - 16 Jan 2024, Junwoo Park, et al.

  - [[Official Code - Self-Supervised-Contrastive-Forecsating](https://github.com/junwoopark92/Self-Supervised-Contrastive-Forecsating)]

- [SocioDojo: Building Lifelong Analytical Agents with Real-world Text and Time Series](https://openreview.net/forum?id=s9z0HzWJJp) `ICLR 2024`

  - 16 Jan 2024, Junyan Cheng, et al.

- [Transformer-Modulated Diffusion Models for Probabilistic Multivariate Time Series Forecasting](https://openreview.net/forum?id=qae04YACHs) `ICLR 2024`

  - 16 Jan 2024, Yuxin Li, et al.

- [Universal Time-Series Representation Learning: A Survey](https://arxiv.org/abs/2401.03717) `ACM Computing Surveys 2026`

  - 08 Jan 2024, Patara Trirat, et al.

  - [[Official Code - awesome-deep-time-series-representations](https://github.com/itouchz/awesome-deep-time-series-representations)]

- [UnetTSF: A Better Performance Linear Complexity Time Series Prediction Model](https://arxiv.org/abs/2401.03001)

  - 05 Jan 2024, Chu Li, et al.

  - [[Official Code - UnetTSF](https://github.com/lichuustc/UnetTSF)]

- [U-Mixer: An Unet-Mixer Architecture with Stationarity Correction for Time Series Forecasting](https://arxiv.org/abs/2401.02236) `AAAI 2024`

  - 04 Jan 2024, Xiang Ma, et al.

  - [[Official Code - U-Mixer](https://github.com/XiangMa-Shaun/U-Mixer)]

### 2023

- [MSGNet: Learning Multi-Scale Inter-Series Correlations for Multivariate Time Series Forecasting](https://arxiv.org/abs/2401.00423) `AAAI 2024`

  - 31 Dec 2023, Wanlin Cai, et al.

  - [[Official Code - MSGNet](https://github.com/yozhibo/msgnet)]

- [Learning the Dynamic Correlations and Mitigating Noise by Hierarchical Convolution for Long-term Sequence Forecasting](https://arxiv.org/abs/2312.16790)

  - 28 Dec 2023, Zhihao Yu, et al.

  - [[Official Code - HMNet](https://github.com/yzhhoward/hmnet)]

- [TSPP: A Unified Benchmarking Tool for Time-series Forecasting](https://arxiv.org/abs/2312.17100)

  - 28 Dec 2023, Jan Bączek, et al.

  - [[Official Code - TimeSeriesPredictionPlatform](https://github.com/NVIDIA/DeepLearningExamples/tree/master/Tools/PyTorch/TimeSeriesPredictionPlatform)]

- [Continuous-time Autoencoders for Regular and Irregular Time Series Imputation](https://arxiv.org/abs/2312.16581) `WSDM 2024`

  - 27 Dec 2023, Hyowon Wi, et al.

- [Learning to Embed Time Series Patches Independently](https://arxiv.org/abs/2312.16427) `ICLR 2024`

  - 27 Dec 2023, Seunghan Lee, et al.

  - [[Official Code - pits](https://github.com/seunghan96/pits)]

- [TimesURL: Self-supervised Contrastive Learning for Universal Time Series Representation Learning](https://arxiv.org/abs/2312.15709) `AAAI 2024`

  - 25 Dec 2023, Jiexi Liu, et al.

- [AutoXPCR: Automated Multi-Objective Model Selection for Time Series Forecasting](https://arxiv.org/abs/2312.13038) `KDD 2024`

  - 20 Dec 2023, Raphael Fischer, et al.

  - [[Official Code - xpcr](https://github.com/raphischer/xpcr)]

- [CGS-Mask: Making Time Series Predictions Intuitive for All](https://arxiv.org/abs/2312.09513) `AAAI 2024`

  - 15 Dec 2023, Feng Lu, et al.

- [Learning from Polar Representation: An Extreme-Adaptive Model for Long-Term Time Series Forecasting](https://arxiv.org/abs/2312.08763) `AAAI 2024`

  - 14 Dec 2023, Yanhong Li, et al.

  - [[Official Code - DAN](https://github.com/davidanastasiu/dan)]

- [SimPSI: A Simple Strategy to Preserve Spectral Information in Time Series Data Augmentation](https://arxiv.org/abs/2312.05790) `AAAI 2024`

  - 10 Dec 2023, Hyun Ryu, et al.

  - [[Official Code - simpsi](https://github.com/hyun-ryu/simpsi)]

- [Mamba: Linear-Time Sequence Modeling with Selective State Spaces](https://arxiv.org/abs/2312.00752) `COLM 2024`

  - 01 Dec 2023, Albert Gu, et al.

  - [[Official Code - mamba](https://github.com/state-spaces/mamba)]

- [Non-stationary Transformers: Exploring the Stationarity in Time Series Forecasting](https://arxiv.org/abs/2205.14415) `NeurIPS 2022`

  - 24 Nov 2023, Yong Liu, et al.

  - [[Official Code - Nonstationary_Transformers](https://github.com/thuml/Nonstationary_Transformers)]

- [FourierGNN: Rethinking Multivariate Time Series Forecasting from a Pure Graph Perspective](https://arxiv.org/abs/2311.06190) `NeurIPS 2023`

  - 10 Nov 2023, Kun Yi, et al.

  - [[Official Code - FourierGNN](https://github.com/aikunyi/fouriergnn)]

- [Frequency-domain MLPs are More Effective Learners in Time Series Forecasting](https://arxiv.org/abs/2311.06184) `NeurIPS 2023`

  - 10 Nov 2023, Kun Yi, et al.

  - [[Official Code - FreTS](https://github.com/aikunyi/frets)]

- [Multi-resolution Time-Series Transformer for Long-term Forecasting](https://arxiv.org/abs/2311.04147) `AISTATS 2024`

  - 07 Nov 2023, Yitian Zhang, et al.

  - [[Official Code - MTST](https://github.com/networkslab/MTST)]

- [PT-Tuning: Bridging the Gap between Time Series Masked Reconstruction and Forecasting via Prompt Token Tuning](https://arxiv.org/abs/2311.03768) `DASFAA 2024`

  - 07 Nov 2023, Hao Liu, et al.

- [BasisFormer: Attention-based Time Series Forecasting with Learnable and Interpretable Basis](https://arxiv.org/abs/2310.20496) `NeurIPS 2023`

  - 31 Oct 2023, Zelin Ni, et al.

  - [[Official Code - Basisformer](https://github.com/nzl5116190/basisformer)]

- [ProNet: Progressive Neural Network for Multi-Horizon Time Series Forecasting](https://arxiv.org/abs/2310.19322) `Information Sciences 2024`

  - 30 Oct 2023, Yang Lin

- [Hierarchical Ensemble-Based Feature Selection for Time Series Forecasting](https://arxiv.org/abs/2310.17544)

  - 26 Oct 2023, Ayşın Tümay, et al.

- [Attention-Based Ensemble Pooling for Time Series Forecasting](https://arxiv.org/abs/2310.16231)

  - 24 Oct 2023, Dhruvit Patel, et al.

  - [[Official Code - denpool](https://github.com/awikner/denpool)]

- [Blending gradient boosted trees and neural networks for point and probabilistic forecasting of hierarchical time series](https://arxiv.org/abs/2310.13029) `IJF 2022`

  - 19 Oct 2023, Ioannis Nasios, et al.

  - [[Official Code - M5_Uncertainty_3rd_place](https://github.com/IoannisNasios/M5_Uncertainty_3rd_place)]

- [A Multi-Scale Decomposition MLP-Mixer for Time Series Analysis](https://arxiv.org/abs/2310.11959) `VLDB 2024`

  - 18 Oct 2023, Shuhan Zhong, et al.

  - [[Official Code - MSD-Mixer](https://github.com/zshhans/msd-mixer)]

- [Large Models for Time Series and Spatio-Temporal Data: A Survey and Outlook](https://arxiv.org/abs/2310.10196) `ACM Computing Surveys 2026`

  - 16 Oct 2023, Ming Jin, et al.

  - [[Official Code - awesome-timeseries-spatiotemporal-lm-llm](https://github.com/qingsongedu/awesome-timeseries-spatiotemporal-lm-llm)]

- [UniTime: A Language-Empowered Unified Model for Cross-Domain Time Series Forecasting](https://arxiv.org/abs/2310.09751) `WWW 2024`

  - 15 Oct 2023, Xu Liu, et al.

  - [[Official Code - UniTime](https://github.com/liuxu77/unitime)]

- [Counterfactual Explanations for Time Series Forecasting](https://arxiv.org/abs/2310.08137) `ICDM 2023`

  - 12 Oct 2023, Zhendong Wang, et al.

  - [[Official Code - counterfactual-explanations-for-forecasting](https://github.com/zhendong3wang/counterfactual-explanations-for-forecasting)]

- [Large Language Models Are Zero-Shot Time Series Forecasters](https://arxiv.org/abs/2310.07820) `NeurIPS 2023`

  - 11 Oct 2023, Nate Gruver, et al.

  - [[Official Code - llmtime](https://github.com/ngruver/llmtime)]

- [Pushing the Limits of Pre-training for Time Series Forecasting in the CloudOps Domain](https://arxiv.org/abs/2310.05063)

  - 08 Oct 2023, Gerald Woo, et al.

  - [[Official Code - pretrain-time-series-cloudops](https://github.com/salesforceairesearch/pretrain-time-series-cloudops)]

- [Generative Modeling of Regular and Irregular Time Series Data via Koopman VAEs](https://arxiv.org/abs/2310.02619) `ICLR 2024`

  - 04 Oct 2023, Ilan Naiman, et al.

- [Time-LLM: Time Series Forecasting by Reprogramming Large Language Models](https://arxiv.org/abs/2310.01728) `ICLR 2024`

  - 03 Oct 2023, Ming Jin, et al.

  - [[Official Code - Time-LLM](https://github.com/kimmeen/time-llm)]

- [Modality-aware Transformer for Time series Forecasting](https://arxiv.org/abs/2310.01232)

  - 02 Oct 2023, Hajar Emami, et al.

- [PatchMixer: A Patch-Mixing Architecture for Long-Term Time Series Forecasting](https://arxiv.org/abs/2310.00655) `IJCAI 2024 Workshop`

  - 01 Oct 2023, Zeying Gong, et al.

  - [[Official Code - PatchMixer](https://github.com/Zeying-Gong/PatchMixer)]

- [Adaptive Normalization for Non-stationary Time Series Forecasting: A Temporal Slice Perspective](https://openreview.net/forum?id=5BqDSw8r5j) `NeurIPS 2023`

  - 22 Sep 2023, Zhiding Liu, et al.

- [OneNet: Enhancing Time Series Forecasting Models under Concept Drift by Online Ensembling](https://arxiv.org/abs/2309.12659) `NeurIPS 2023`

  - 22 Sep 2023, Yi-Fan Zhang, et al.

  - [[Official Code - OneNet](https://github.com/yfzhang114/onenet)]

- [WFTNet: Exploiting Global and Local Periodicity in Long-term Time Series Forecasting](https://arxiv.org/abs/2309.11319) `ICASSP 2024`

  - 20 Sep 2023, Peiyuan Liu, et al.

  - [[Official Code - WFTNet](https://github.com/Hank0626/WFTNet)]

- [Fully-Connected Spatial-Temporal Graph for Multivariate Time-Series Data](https://arxiv.org/abs/2309.05305) `AAAI 2024`

  - 11 Sep 2023, Yucheng Wang, et al.

  - [[Official Code - FCSTGNN](https://github.com/Frank-Wang-oss/FCSTGNN)]

- [PAITS: Pretraining and Augmentation for Irregularly-Sampled Time Series](https://arxiv.org/abs/2308.13703)

  - 25 Aug 2023, Nicasia Beebe-Wang, et al.

  - [[Off