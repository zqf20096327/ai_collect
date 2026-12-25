<div align="center">

# Time Series Forecasting and Deep Learning

A curated, searchable list of deep learning papers and resources for time series forecasting.

[![GitHub Repo stars](https://img.shields.io/github/stars/DaoSword/Time-Series-Forecasting-and-Deep-Learning?style=flat-square)](https://github.com/DaoSword/Time-Series-Forecasting-and-Deep-Learning)
[![GitHub forks](https://img.shields.io/github/forks/DaoSword/Time-Series-Forecasting-and-Deep-Learning?style=flat-square)](https://github.com/DaoSword/Time-Series-Forecasting-and-Deep-Learning/forks)
[![Papers](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fdaosword.github.io%2FTime-Series-Forecasting-and-Deep-Learning%2Fpapers.json&query=%24.papers.length&label=papers&color=3157d5&style=flat-square)](https://daosword.github.io/Time-Series-Forecasting-and-Deep-Learning/)
[![GitHub last commit](https://img.shields.io/github/last-commit/DaoSword/Time-Series-Forecasting-and-Deep-Learning?style=flat-square)](https://github.com/DaoSword/Time-Series-Forecasting-and-Deep-Learning/commits/main)
[![License: CC BY 4.0](https://img.shields.io/badge/license-CC%20BY%204.0-lightgrey?style=flat-square)](LICENSE)
[![PRs welcome](https://img.shields.io/badge/PRs-welcome-brightgreen?style=flat-square)](CONTRIBUTING.md)

**[Search the papers](https://daosword.github.io/Time-Series-Forecasting-and-Deep-Learning/)** · [Compare foundation models](https://daosword.github.io/Time-Series-Forecasting-and-Deep-Learning/models.html) · [Papers by venue](https://daosword.github.io/Time-Series-Forecasting-and-Deep-Learning/venues/) · [Start here](#Start-Here) · [Papers](#Papers) · [Libraries](#Libraries) · [Datasets](#Datasets) · [Contribute](#Contributing)

<a href="https://daosword.github.io/Time-Series-Forecasting-and-Deep-Learning/">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/website-dark.png" />
    <source media="(prefers-color-scheme: light)" srcset="assets/website-light.png" />
    <img alt="The website, showing the papers on foundation models" src="assets/website-light.png" width="860" />
  </picture>
</a>

</div>

## What Is Here

- **Papers from 2017 to today**, newest first. Each one has its first author and date, and where they exist its publication venue and official code.
- **A [website](https://daosword.github.io/Time-Series-Forecasting-and-Deep-Learning/)** that searches the papers by keyword and filters them by topic, year, venue and code availability.
- **[Venue roundups](https://daosword.github.io/Time-Series-Forecasting-and-Deep-Learning/venues/):** the papers from NeurIPS, ICML, ICLR, AAAI and KDD, one page for each year, grouped by topic.
- **A [reading path](#Start-Here)** through the papers that shaped the field, for anyone new to it.
- **A [comparison of time series foundation models](#Foundation-Model-Comparison):** architecture, size, pretraining data, inputs, forecast type and license, each checked against the paper, the model card and the license file. On the website it is a [table you can sort and filter](https://daosword.github.io/Time-Series-Forecasting-and-Deep-Learning/models.html).
- **More than papers:** [benchmarks](#Benchmarks), [libraries](#Libraries), [datasets](#Datasets), [courses](#Courses), [books](#Books), [competitions](#Competitions) and [tutorials](#Tutorials).
- **Open data:** the paper list is one file, [`data/papers.yaml`](data/papers.yaml), also served as [JSON](https://daosword.github.io/Time-Series-Forecasting-and-Deep-Learning/papers.json). The model comparison is [`data/foundation_models.yaml`](data/foundation_models.yaml), also served as [JSON](https://daosword.github.io/Time-Series-Forecasting-and-Deep-Learning/models.json). Duplicates are rejected when a paper is added, and every link is checked weekly.

If the list helps your work, a star helps other people find it.

## Table of Contents

- [Scope](#Scope)
- [Start Here](#Start-Here)
- [Foundation Model Comparison](#Foundation-Model-Comparison)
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
  - [Pretraining corpora](#Pretraining-corpora)
  - [Forecasting datasets](#Forecasting-datasets)
  - [Classification, anomaly detection and irregular data](#Classification-anomaly-detection-and-irregular-data)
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

## Foundation Model Comparison

Pretrained models that forecast series they were not trained on, one row for each model generation, newest first. Every value comes from the paper, the model card or the license file of the model, as of December 2026. The table describes the models and does not rank their accuracy; for that, see the leaderboards under [Benchmarks](#Benchmarks).

The [website](https://daosword.github.io/Time-Series-Forecasting-and-Deep-Learning/models.html) has the same table with a column for each value. There you can sort the models by release date, name or size, and filter them by inputs, forecast type and what the license means for commercial use.

<!-- MODELS_START -->
<!-- Generated from data/foundation_models.yaml by scripts/build_readme.py. Do not edit this section by hand. -->

| Model | Architecture | Parameters | Pretraining data | Inputs and forecast | License and links |
| --- | --- | --- | --- | --- | --- |
| [Chronos-3](https://huggingface.co/amazon/chronos-3-base)<br>Amazon<br>Dec 2026 | Encoder-only Transformer with time and group attention | 25M to 1.5B, 5 sizes | Real and synthetic series | Multivariate, covariates<br>Quantiles | Apache-2.0<br>[Weights](https://huggingface.co/amazon/chronos-3-base) · [Code](https://github.com/amazon-science/chronos-forecasting) |
| [Timestral](https://arxiv.org/abs/2610.37585)<br>Mistral AI<br>Oct 2026 | Transformer with time and variate attention | 5M to 209M, 4 sizes | Synthetic series, then real and synthetic series | Multivariate, covariates<br>Quantiles | Modified MIT<br>[Weights](https://huggingface.co/mistralai/Timestral-209M) · [Code](https://github.com/mistralai/timestral) |
| [TimesFM 3.0](https://huggingface.co/google/timesfm-3.0-pytorch)<br>Google<br>Aug 2026 | Stacked mixing Transformer with variate attention | 331M | GIFT-Eval Pretrain, Wikipedia page views, Google Trends, synthetic series | Multivariate, covariates<br>Quantiles | TimesFM Non-Commercial License v1.0<br>[Weights](https://huggingface.co/google/timesfm-3.0-pytorch) · [Code](https://github.com/google-research/timesfm) |
| [TiRex-2](https://arxiv.org/abs/2607.01204)<br>NXAI<br>Jun 2026 | xLSTM with a group-attention variate mixer | 83M | Chronos data, synthetic series, subset of GIFT-Eval Pretrain | Multivariate, covariates<br>Quantiles | Apache-2.0<br>[Weights](https://huggingface.co/NX-AI/TiRex-2) · [Code](https://github.com/NX-AI/tirex-2) |
| [Toto 2.0](https://arxiv.org/abs/2605.20119)<br>Datadog<br>Apr 2026 | Decoder-only Transformer alternating time and variate attention | 4M to 2.5B, 5 sizes | Up to 5.04T points: Datadog telemetry, synthetic series | Multivariate<br>Quantiles | Apache-2.0<br>[Weights](https://huggingface.co/Datadog/Toto-2.0-313m) · [Code](https://github.com/DataDog/toto) |
| [Timer-S1](https://arxiv.org/abs/2603.04791)<br>Tsinghua University, ByteDance<br>Mar 2026 | Decoder-only Transformer with a mixture of experts and serial-token prediction | 8.3B | TimeBench, 1 trillion time points | Univariate<br>Quantiles | Apache-2.0<br>[Weights](https://huggingface.co/bytedance-research/Timer-S1) |
| [PatchTST-FM](https://arxiv.org/abs/2602.06909)<br>IBM, Rensselaer Polytechnic Institute<br>Feb 2026 | Encoder-only Transformer on patches | 258M, 385M | Subset of GIFT-Eval Pretrain, synthetic series | Univariate<br>Quantiles | Apache-2.0<br>[Weights](https://huggingface.co/ibm-granite/granite-timeseries-patchtst-fm-r2) · [Code](https://github.com/ibm-granite/granite-tsfm) |
| [TTM r3](https://huggingface.co/ibm-granite/granite-timeseries-ttm-r3)<br>IBM<br>Feb 2026 | Mixture of MLP-Mixer experts with a router | 1M to 35M | Subsets of GIFT-Eval Pretrain and GIFT-Eval Train, synthetic series | Univariate<br>Quantiles | Apache-2.0<br>[Weights](https://huggingface.co/ibm-granite/granite-timeseries-ttm-r3) · [Code](https://github.com/ibm-granite/granite-tsfm) |
| [Chronos-2](https://arxiv.org/abs/2510.15821)<br>Amazon<br>Oct 2025 | Encoder-only Transformer with time and group attention | 28M, 120M | Subsets of the Chronos data and GIFT-Eval Pretrain, synthetic series | Multivariate, covariates<br>Quantiles | Apache-2.0<br>[Weights](https://huggingface.co/amazon/chronos-2) · [Code](https://github.com/amazon-science/chronos-forecasting) |
| [TempoPFN](https://arxiv.org/abs/2510.25502)<br>University of Freiburg<br>Oct 2025 | Linear RNN (GatedDeltaProduct) | 38M | Synthetic series only | Univariate<br>Quantiles | Apache-2.0<br>[Weights](https://huggingface.co/AutoML-org/TempoPFN) · [Code](https://github.com/automl/TempoPFN) |
| [Kairos](https://arxiv.org/abs/2509.25826)<br>ShanghaiTech University, Ant Group<br>Sep 2025 | Transformer with mixed patch sizes and a multi-patch decoder | 10M, 23M, 50M | PreSTS, over 300B time points | Univariate<br>Quantiles | Apache-2.0<br>[Weights](https://huggingface.co/mldi-lab/Kairos_50m) · [Code](https://github.com/foundation-model-research/Kairos) |
| [TimesFM 2.5](https://huggingface.co/google/timesfm-2.5-200m-pytorch)<br>Google<br>Sep 2025 | Decoder-only Transformer on patches | 200M, plus a 30M quantile head | GIFT-Eval Pretrain, Wikimedia page views, Google Trends, synthetic series | Univariate<br>Quantiles | Apache-2.0<br>[Weights](https://huggingface.co/google/timesfm-2.5-200m-pytorch) · [Code](https://github.com/google-research/timesfm) |
| [FlowState](https://arxiv.org/abs/2508.05287)<br>IBM<br>Aug 2025 | State space model encoder with a functional basis decoder | 9.1M, 18.5M | GIFT-Eval Pretrain, Chronos data, synthetic series | Univariate<br>Quantiles | Apache-2.0<br>[Weights](https://huggingface.co/ibm-granite/granite-timeseries-flowstate-r1) · [Code](https://github.com/ibm-granite/granite-tsfm) |
| [Moirai 2.0](https://arxiv.org/abs/2511.11698)<br>Salesforce<br>Aug 2025 | Decoder-only Transformer with multi-token prediction | 11M | 36M series: GIFT-Eval Pretrain, Chronos mixup, KernelSynth, internal Salesforce data | Univariate<br>Quantiles | CC BY-NC 4.0<br>[Weights](https://huggingface.co/Salesforce/moirai-2.0-R-small) · [Code](https://github.com/SalesforceAIResearch/uni2ts) |
| [TiRex](https://arxiv.org/abs/2505.23719)<br>NXAI<br>May 2025 | xLSTM | 35M | Chronos data with TSMixup, synthetic series, subset of GIFT-Eval Pretrain | Univariate<br>Quantiles | NXAI Community License<br>[Weights](https://huggingface.co/NX-AI/TiRex) · [Code](https://github.com/NX-AI/tirex) |
| [Toto](https://arxiv.org/abs/2505.14766)<br>Datadog<br>May 2025 | Decoder-only Transformer with factorized time and variate attention | 151M | 2.36T points: Datadog metrics, GIFT-Eval Pretrain, Chronos data, synthetic series | Multivariate<br>Distribution | Apache-2.0<br>[Weights](https://huggingface.co/Datadog/Toto-Open-Base-1.0) · [Code](https://github.com/DataDog/toto) |
| [Sundial](https://arxiv.org/abs/2502.00816)<br>Tsinghua University<br>Feb 2025 | Decoder-only Transformer with a flow-matching head | 128M | TimeBench, 1 trillion time points | Univariate<br>Samples | Apache-2.0<br>[Weights](https://huggingface.co/thuml/sundial-base-128m) · [Code](https://github.com/thuml/Sundial) |
| [TabPFN-TS](https://arxiv.org/abs/2501.02945)<br>University of Freiburg, Prior Labs<br>Jan 2025 | Tabular Transformer (TabPFN-v2) on time features | 11M | Synthetic tables, no time series | Univariate, covariates<br>Quantiles | Prior Labs License<br>[Weights](https://huggingface.co/Prior-Labs/TabPFN-v2-reg) · [Code](https://github.com/PriorLabs/tabpfn-time-series) |
| [TimesFM 2.0](https://huggingface.co/google/timesfm-2.0-500m-pytorch)<br>Google<br>Dec 2024 | Decoder-only Transformer on patches | 500M | TimesFM 1.0 data and a subset of LOTSA | Univariate<br>Point | Apache-2.0<br>[Weights](https://huggingface.co/google/timesfm-2.0-500m-pytorch) · [Code](https://github.com/google-research/timesfm) |
| [Chronos-Bolt](https://huggingface.co/amazon/chronos-bolt-base)<br>Amazon<br>Nov 2024 | T5 encoder-decoder on patches | 9M to 205M, 4 sizes | Nearly 100B observations | Univariate<br>Quantiles | Apache-2.0<br>[Weights](https://huggingface.co/amazon/chronos-bolt-base) · [Code](https://github.com/amazon-science/chronos-forecasting) |
| [Moirai-MoE](https://arxiv.org/abs/2410.10469)<br>Salesforce<br>Oct 2024 | Decoder-only Transformer with a sparse mixture of experts | 117M, 935M | LOTSA, over 27B observations | Multivariate, covariates<br>Distribution | CC BY-NC 4.0<br>[Weights](https://huggingface.co/Salesforce/moirai-moe-1.0-R-base) · [Code](https://github.com/SalesforceAIResearch/uni2ts) |
| [Time-MoE](https://arxiv.org/abs/2409.16040)<br>Xiaohongshu, Princeton University, Squirrel Ai Learning, Griffith University<br>Sep 2024 | Decoder-only Transformer with a sparse mixture of experts | 113M, 453M | Time-300B, over 300B time points | Univariate<br>Point | Apache-2.0<br>[Weights](https://huggingface.co/Maple728/TimeMoE-200M) · [Code](https://github.com/Time-MoE/Time-MoE) |
| [VisionTS](https://arxiv.org/abs/2408.17253)<br>Zhejiang University, State Street, Salesforce<br>Aug 2024 | Masked autoencoder for images, applied to series drawn as images | 112M | ImageNet images, no time series | Univariate<br>Point | CC BY-NC 4.0<br>[Weights](https://github.com/facebookresearch/mae) · [Code](https://github.com/Keytoyze/VisionTS) |
| [Chronos](https://arxiv.org/abs/2403.07815)<br>Amazon<br>Mar 2024 | T5 encoder-decoder on quantized values | 8M to 709M, 5 sizes | Public datasets with TSMixup, KernelSynth synthetic series | Univariate<br>Samples | Apache-2.0<br>[Weights](https://huggingface.co/amazon/chronos-t5-large) · [Code](https://github.com/amazon-science/chronos-forecasting) |
| [Moirai](https://arxiv.org/abs/2402.02592)<br>Salesforce<br>Feb 2024 | Masked encoder Transformer with any-variate attention | 14M, 91M, 311M | LOTSA, over 27B observations | Multivariate, covariates<br>Distribution | CC BY-NC 4.0<br>[Weights](https://huggingface.co/Salesforce/moirai-1.1-R-large) · [Code](https://github.com/SalesforceAIResearch/uni2ts) |
| [MOMENT](https://arxiv.org/abs/2402.03885)<br>Carnegie Mellon University<br>Feb 2024 | T5 encoder trained to reconstruct masked patches | 40M, 125M, 385M | Time Series Pile: 13M series, 1.23B timestamps | Univariate<br>Point | MIT<br>[Weights](https://huggingface.co/AutonLab/MOMENT-1-large) · [Code](https://github.com/moment-timeseries-foundation-model/moment) |
| [Timer](https://arxiv.org/abs/2402.02368)<br>Tsinghua University<br>Feb 2024 | Decoder-only Transformer | 84M | 260B time points | Univariate<br>Point | Apache-2.0<br>[Weights](https://huggingface.co/thuml/timer-base-84m) · [Code](https://github.com/thuml/Large-Time-Series-Model) |
| [TTM](https://arxiv.org/abs/2401.03955)<br>IBM<br>Jan 2024 | MLP-Mixer with adaptive patching | 1M to 5M | Monash and LibCity datasets, up to 1B samples | Univariate<br>Point | Apache-2.0<br>[Weights](https://huggingface.co/ibm-granite/granite-timeseries-ttm-r2) · [Code](https://github.com/ibm-granite/granite-tsfm) |
| [Lag-Llama](https://arxiv.org/abs/2310.08278)<br>ServiceNow, Morgan Stanley, Mila<br>Oct 2023 | Decoder-only Transformer on lagged values | 2.4M | 7,965 series, 352M data windows | Univariate<br>Distribution | Apache-2.0<br>[Weights](https://huggingface.co/time-series-foundation-models/Lag-Llama) · [Code](https://github.com/time-series-foundation-models/lag-llama) |
| [TimeGPT-1](https://arxiv.org/abs/2310.03589)<br>Nixtla<br>Oct 2023 | Encoder-decoder Transformer | Not disclosed | Over 100B data points from public series | Univariate, covariates<br>Intervals | Proprietary<br>[API](https://docs.nixtla.io/) |
| [TimesFM 1.0](https://arxiv.org/abs/2310.10688)<br>Google<br>Oct 2023 | Decoder-only Transformer on patches | 200M | About 100B time points: Google Trends, Wikipedia page views, synthetic series | Univariate<br>Point | Apache-2.0<br>[Weights](https://huggingface.co/google/timesfm-1.0-200m) · [Code](https://github.com/google-research/timesfm) |

Notes:

- **Timestral**: The license gives no rights to a company with more than 20 million US dollars of monthly revenue. Such a company needs a commercial license. The code is Apache-2.0.
- **TimesFM 3.0**: The code is Apache-2.0. Commercial use of the model is offered through Google Cloud.
- **Timer-S1**: 0.75B parameters are active for a token.
- **PatchTST-FM**: The 385M model (r2) is under OpenMDW-1.0 or Apache-2.0. The first release, `ibm-research/patchtst-fm-r1`, is under CC BY-NC-SA 4.0.
- **TTM r3**: The first release, `ibm-research/ttm-r3`, is under CC BY-NC-SA 4.0.
- **TiRex**: A company with more than 100 million euros of annual revenue needs a commercial license to use it in a commercial product or service.
- **TabPFN-TS**: The license is Apache-2.0 with an attribution requirement and covers the TabPFN-v2 weights of the paper. Since version 1.3.0 the package runs newer TabPFN models by default. The weights of TabPFN-3.5, its local default, are for non-commercial use.
- **Moirai-MoE**: A token uses 2 of the 32 experts, so 11M and 86M parameters are active.
- **Time-MoE**: 50M and 200M parameters are active for a token, which gives the checkpoints their names.
- **VisionTS**: The weights are the MAE checkpoint of Meta, which is CC BY-NC 4.0. The VisionTS code is MIT.
- **MOMENT**: Forecasting needs a linear head trained on the target data.
- **Timer**: The numbers describe the released checkpoint. The paper pretrains on up to 1B time points.
- **TTM**: Channel mixing and exogenous variables are available after fine-tuning.

<!-- MODELS_END -->

How to read the table:

- **Model** links to the paper, or to the model card when there is no paper. Under the name are the organization and the release month. That month is the first arXiv version of the paper. For a model that has no paper, or whose weights came out before the paper, it is the month the weights were published.
- **Parameters** are the total parameters of each released size.
- **Pretraining data** is the corpus as the paper or the model card describes it.
- **Inputs** are what the pretrained model reads without fine-tuning. A `Univariate` model forecasts each series on its own, and a `Multivariate` model forecasts related series together. With `covariates`, the model also reads other variables that help the forecast.
- **Forecast** is the form of the output. `Point` is one value for each step. `Intervals` is a point forecast with prediction intervals from conformal prediction. `Quantiles`, `Samples` and `Distribution` are probabilistic forecasts, given as fixed quantile levels, as sample paths or as the parameters of a distribution.
- **License** is the license of the released weights, which can differ from the license of the code. `Proprietary` means that no weights are released. Read the license text before you use a model in a product.

The table lists general-purpose forecasting models that have a paper or a model card, and that anyone can use through released weights or a public API. It is a selection and not a complete list. To add a model or correct a value, edit [`data/foundation_models.yaml`](data/foundation_models.yaml) as [CONTRIBUTING.md](CONTRIBUTING.md) describes.

## Applications

- [TimeGPT](https://docs.nixtla.io/)

  - Nixtla’s `TimeGPT` is a generative pre-trained forecasting model for time series data.

## Benchmarks

Public benchmarks for forecasting and for the adjacent tasks, in alphabetical order. Each number comes from the paper, the repository or the dataset card, as of December 2026.

- [BOOM](https://huggingface.co/datasets/Datadog/BOOM)

  - `BOOM` is a benchmark of observability metrics from Datadog's own systems: 2,807 series with 32,887 variates and about 350 million points. [Leaderboard](https://huggingface.co/spaces/Datadog/BOOM) · [Paper](https://arxiv.org/abs/2505.14766)

- [BuildingsBench](https://github.com/NatLabRockies/BuildingsBench)

  - `BuildingsBench` tests short-term load forecasting on more than 1,900 real buildings, zero-shot and after fine-tuning, and comes with Buildings-900K, a pretraining set of 900,000 simulated buildings. [Paper](https://arxiv.org/abs/2307.00142)

- [Context is Key](https://github.com/ServiceNow/context-is-key-forecasting)

  - `Context is Key` pairs numerical series with written context, and every task needs the text to be solved. [Website](https://servicenow.github.io/context-is-key-forecasting/) · [Data](https://huggingface.co/datasets/ServiceNow/context-is-key) · [Paper](https://arxiv.org/abs/2410.18959)

- [fev-bench](https://huggingface.co/spaces/autogluon/fev-bench)

  - `fev-bench` has 100 forecasting tasks in seven domains, 46 of them with covariates, and reports win rates and skill scores with bootstrapped confidence intervals. [Code](https://github.com/autogluon/fev) · [Paper](https://arxiv.org/abs/2509.26468)

- [FinTSB](https://github.com/TongjiFinLab/FinTSB)

  - `FinTSB` is a benchmark for stock forecasting that sorts the data into four movement patterns and evaluates with trading constraints such as transaction fees. [Paper](https://arxiv.org/abs/2502.18834)

- [GIFT-Eval](https://huggingface.co/spaces/Salesforce/GIFT-Eval)

  - `GIFT-Eval` is a leaderboard for general forecasting models over 23 datasets with more than 144,000 series and 177 million points, in seven domains and 10 frequencies. [Code](https://github.com/SalesforceAIResearch/gift-eval) · [Paper](https://arxiv.org/abs/2410.10393)

- [ProbTS](https://github.com/microsoft/ProbTS)

  - `ProbTS` evaluates point and distributional forecasts over short and long horizons in one pipeline, for models trained on one dataset and for foundation models. [Paper](https://arxiv.org/abs/2310.07446)

- [QuitoBench](https://hq-bench.github.io/quito/)

  - `QuitoBench` balances its test data over eight regimes of trend, seasonality and forecastability, and is built on Quito, a corpus of application traffic from Alipay. [Code](https://github.com/alipay/quito) · [Paper](https://arxiv.org/abs/2603.26017)

- [TFB](https://github.com/decisionintelligence/TFB)

  - `TFB` compares statistical, machine learning and deep learning methods on 8,068 univariate series and 25 multivariate datasets from 10 domains. [Leaderboard](https://decisionintelligence.github.io/OpenTS/leaderboards/) · [Paper](https://arxiv.org/abs/2403.20150)

- [TIME](https://github.com/zqiao11/TIME)

  - `TIME` tests foundation models zero-shot on 98 forecasting tasks from 50 new datasets, chosen so that no test data leaks from pretraining. [Leaderboard](https://huggingface.co/spaces/Real-TSF/TIME-leaderboard) · [Paper](https://arxiv.org/abs/2602.12147)

- [TSB-AD](https://github.com/TheDatumOrg/TSB-AD)

  - `TSB-AD` is an anomaly detection benchmark of 1,070 curated series from 40 datasets. [Leaderboard](https://thedatumorg.github.io/TSB-AD/)

- [TSI-Bench](https://github.com/WenjieDu/Awesome_Imputation)

  - `TSI-Bench` compares 28 imputation algorithms on 8 datasets under different missing rates and patterns. [Paper](https://arxiv.org/abs/2406.12747)

- [WeatherBench 2](https://sites.research.google/weatherbench)

  - `WeatherBench 2` is a benchmark for global weather forecasts 1 to 14 days ahead, with an evaluation framework, ground truth and baseline data, and a website with the scores of current models. [Code](https://github.com/google-research/weatherbench2) · [Paper](https://arxiv.org/abs/2308.15560)

## Papers

<!-- PAPERS_START -->
<!-- Generated from data/papers.yaml by scripts/build_readme.py. Do not edit this section by hand. -->
**Paper count:** **961**

| Year | Papers |
| --- | ---: |
| 2026 | 209 |
| 2025 | 247 |
| 2024 | 195 |
| 2023 | 150 |
| 2022 | 78 |
| 2021 | 44 |
| 2020 | 11 |
| 2019 | 17 |
| 2018 | 5 |
| 2017 | 5 |
| **Total** | **961** |

**Papers by topic**, on the website: [Foundation models](https://daosword.github.io/Time-Series-Forecasting-and-Deep-Learning/?topic=foundation-models) (151) · [Large language models](https://daosword.github.io/Time-Series-Forecasting-and-Deep-Learning/?topic=llm) (94) · [Multimodal](https://daosword.github.io/Time-Series-Forecasting-and-Deep-Learning/?topic=multimodal) (51) · [Transformers](https://daosword.github.io/Time-Series-Forecasting-and-Deep-Learning/?topic=transformers) (128) · [Linear and MLP models](https://daosword.github.io/Time-Series-Forecasting-and-Deep-Learning/?topic=linear-mlp) (65) · [CNNs and RNNs](https://daosword.github.io/Time-Series-Forecasting-and-Deep-Learning/?topic=cnn-rnn) (63) · [Mamba and state space models](https://daosword.github.io/Time-Series-Forecasting-and-Deep-Learning/?topic=state-space) (29) · [Graph neural networks](https://daosword.github.io/Time-Series-Forecasting-and-Deep-Learning/?topic=gnn) (51) · [Diffusion and generative models](https://daosword.github.io/Time-Series-Forecasting-and-Deep-Learning/?topic=generative) (73) · [Probabilistic forecasting](https://daosword.github.io/Time-Series-Forecasting-and-Deep-Learning/?topic=probabilistic) (84) · [Cross-variable modeling](https://daosword.github.io/Time-Series-Forecasting-and-Deep-Learning/?topic=multivariate) (127) · [Decomposition and frequency](https://daosword.github.io/Time-Series-Forecasting-and-Deep-Learning/?topic=decomposition) (178) · [Distribution shift](https://daosword.github.io/Time-Series-Forecasting-and-Deep-Learning/?topic=distribution-shift) (81) · [Irregular and missing data](https://daosword.github.io/Time-Series-Forecasting-and-Deep-Learning/?topic=irregular) (65) · [Spatio-temporal](https://daosword.github.io/Time-Series-Forecasting-and-Deep-Learning/?topic=spatio-temporal) (48) · [Efficient models](https://daosword.github.io/Time-Series-Forecasting-and-Deep-Learning/?topic=efficiency) (73) · [Training and loss functions](https://daosword.github.io/Time-Series-Forecasting-and-Deep-Learning/?topic=training) (85) · [Representation learning](https://daosword.github.io/Time-Series-Forecasting-and-Deep-Learning/?topic=representation-learning) (55) · [Interpretability and causality](https://daosword.github.io/Time-Series-Forecasting-and-Deep-Learning/?topic=interpretability) (53) · [AutoML and model selection](https://daosword.github.io/Time-Series-Forecasting-and-Deep-Learning/?topic=automl) (24) · [Anomaly detection](https://daosword.github.io/Time-Series-Forecasting-and-Deep-Learning/?topic=anomaly-detection) (27) · [Classification](https://daosword.github.io/Time-Series-Forecasting-and-Deep-Learning/?topic=classification) (22) · [Surveys and position papers](https://daosword.github.io/Time-Series-Forecasting-and-Deep-Learning/?topic=survey) (36) · [Benchmarks and datasets](https://daosword.github.io/Time-Series-Forecasting-and-Deep-Learning/?topic=benchmark) (77) · [Finance](https://daosword.github.io/Time-Series-Forecasting-and-Deep-Learning/?topic=finance) (30)

**Papers by venue**, on the website. A year is listed when the list has at least 5 of its papers. The [venue page](https://daosword.github.io/Time-Series-Forecasting-and-Deep-Learning/venues/) has every venue.

| Venue | Papers | By year |
| --- | ---: | --- |
| NeurIPS | 209 | [2026](https://daosword.github.io/Time-Series-Forecasting-and-Deep-Learning/venues/neurips-2026.html) (95) · [2025](https://daosword.github.io/Time-Series-Forecasting-and-Deep-Learning/venues/neurips-2025.html) (51) · [2024](https://daosword.github.io/Time-Series-Forecasting-and-Deep-Learning/venues/neurips-2024.html) (24) · [2023](https://daosword.github.io/Time-Series-Forecasting-and-Deep-Learning/venues/neurips-2023.html) (16) · [2022](https://daosword.github.io/Time-Series-Forecasting-and-Deep-Learning/venues/neurips-2022.html) (11) · [2019](https://daosword.github.io/Time-Series-Forecasting-and-Deep-Learning/venues/neurips-2019.html) (5) |
| ICML | 198 | [2026](https://daosword.github.io/Time-Series-Forecasting-and-Deep-Learning/venues/icml-2026.html) (100) · [2025](https://daosword.github.io/Time-Series-Forecasting-and-Deep-Learning/venues/icml-2025.html) (49) · [2024](https://daosword.github.io/Time-Series-Forecasting-and-Deep-Learning/venues/icml-2024.html) (19) · [2023](https://daosword.github.io/Time-Series-Forecasting-and-Deep-Learning/venues/icml-2023.html) (15) · [2022](https://daosword.github.io/Time-Series-Forecasting-and-Deep-Learning/venues/icml-2022.html) (11) |
| ICLR | 144 | [2026](https://daosword.github.io/Time-Series-Forecasting-and-Deep-Learning/venues/iclr-2026.html) (67) · [2025](https://daosword.github.io/Time-Series-Forecasting-and-Deep-Learning/venues/iclr-2025.html) (31) · [2024](https://daosword.github.io/Time-Series-Forecasting-and-Deep-Learning/venues/iclr-2024.html) (28) · [2023](https://daosword.github.io/Time-Series-Forecasting-and-Deep-Learning/venues/iclr-2023.html) (10) · [2022](https://daosword.github.io/Time-Series-Forecasting-and-Deep-Learning/venues/iclr-2022.html) (5) |
| AAAI | 69 | [2026](https://daosword.github.io/Time-Series-Forecasting-and-Deep-Learning/venues/aaai-2026.html) (12) · [2025](https://daosword.github.io/Time-Series-Forecasting-and-Deep-Learning/venues/aaai-2025.html) (22) · [2024](https://daosword.github.io/Time-Series-Forecasting-and-Deep-Learning/venues/aaai-2024.html) (14) · [2023](https://daosword.github.io/Time-Series-Forecasting-and-Deep-Learning/venues/aaai-2023.html) (10) · [2022](https://daosword.github.io/Time-Series-Forecasting-and-Deep-Learning/venues/aaai-2022.html) (5) |
| KDD | 31 | [2025](https://daosword.github.io/Time-Series-Forecasting-and-Deep-Learning/venues/kdd-2025.html) (8) · [2024](https://daosword.github.io/Time-Series-Forecasting-and-Deep-Learning/venues/kdd-2024.html) (9) · [2023](https://daosword.github.io/Time-Series-Forecasting-and-Deep-Learning/venues/kdd-2023.html) (5) |
| TKDE | 9 | [2024](https://daosword.github.io/Time-Series-Forecasting-and-Deep-Learning/venues/tkde-2024.html) (5) |

### 2026

- [Spectral Energy Allocation Enables Source-Free Domain Adaptation in Time Series Forecasting](https://arxiv.org/abs/2612.27960) `NeurIPS 2026`

  - 17 Dec 2026, Zhimin Mei, et al.

- [DynaPFN: Zero-Shot Dynamical System Forecasting with Tabular Prior-Fitted Networks](https://openreview.net/forum?id=m581slK2rD) `NeurIPS 2026`

  - 06 Dec 2026, Chiara Roverato, et al.

- [Learning Continuously Evolving Spatio-Temporal Explanations for Traffic Flow Forecasting](https://openreview.net/forum?id=FTEcriFiDS) `NeurIPS 2026`

  - 06 Dec 2026, Cuiying Huo, et al.

- [Knowing When Multivariate Forecasts Are Wrong](https://openreview.net/forum?id=B9zr3wpMiV) `NeurIPS 2026`

  - 06 Dec 2026, Binli Luo, et al.

- [Beyond Linear Decoders: Dynamic Expert-Coupled Optimal Decoding for Time Series Forecasting](https://openreview.net/forum?id=IVoznSuKtE) `NeurIPS 2026`

  - 06 Dec 2026, Binwu Wang, et al.

- [CREF: Forecasting Benchmarks for the Age of Agents](https://openreview.net/forum?id=QrrgR9gtNJ) `NeurIPS 2026`

  - 06 Dec 2026, Andreas Auer, et al.

- [Forecasting Microbial Dynamics: Evaluation Protocol and Prior-Spectrum Benchmark](https://openreview.net/forum?id=BxpHKQSVDH) `NeurIPS 2026`

  - 06 Dec 2026, Fedor Sergeev, et al.

- [Stability-Constrained Regime-Aware Forecasting for Heterogeneous Panel Time Series](https://openreview.net/forum?id=IJ0jP4TvfO) `NeurIPS 2026`

  - 06 Dec 2026, Dmitry Zaytsev, et al.

  - [[Official Code - PANAR-X](https://github.com/vkuskova/NeurIPS-18877)]

- [PAS²: Physics-Anchored Spectral Reasoning for Air Quality Forecasting](https://openreview.net/forum?id=vqRvL96UZ4) `NeurIPS 2026`

  - 06 Dec 2026, Haofeng Ying, et al.

- [Filter Banks: from Low-Rank Representations to Deep Models for Efficient Time Series Forecasting](https://openreview.net/forum?id=VuOChaTi6n) `NeurIPS 2026`

  - 06 Dec 2026, Ashutosh Vaishnav, et al.

  - [[Official Code - FilterBanks](https://github.com/ashutoshvai1/FilterBanks)]

- [WILD: Widely Linear Conditioning for Time Series Forecasting](https://openreview.net/forum?id=uQqn3Dq2Xm) `NeurIPS 2026`

  - 06 Dec 2026, Binli Luo, et al.

- [GAPS: Gradient-Aware Adaptation-Gap Scoring for Time-Series Anomaly Detection with Foundation Models](https://openreview.net/forum?id=ewNIO4p75i) `NeurIPS 2026`

  - 06 Dec 2026, Jongwon Kim, et al.

- [Understanding and Mitigating Structural Forgetting in Fine-Tuned Time Series Foundation Models](https://openreview.net/forum?id=xOIgmApw6e) `NeurIPS 2026`

  - 06 Dec 2026, ZEYU SHI, et al.

- [Visual Anchoring for Scenario-Guided Forecasting](https://openreview.net/forum?id=cINiv4G0rX) `NeurIPS 2026`

  - 06 Dec 2026, Patara Trirat, et al.

- [SDHilb: Schrödinger Dynamics-Guided Neural Network with Adaptive Multi-Scale Hilbert Transform for Time Series Forecasting](https://openreview.net/forum?id=QhvWgfIvTX) `NeurIPS 2026`

  - 06 Dec 2026, Caihua He, et al.

- [Online Change-point Detection using Foundation Probabilistic Forecasting Models](https://openreview.net/forum?id=xIyD2dHHEW) `NeurIPS 2026`

  - 06 Dec 2026, Alan Moore, et al.

- [Beyond Isolation: Neighbor-Consistent Data Pruning for Multivariate Time Series Forecasting](https://openreview.net/forum?id=B5ACjqvQ2x) `NeurIPS 2026`

  - 06 Dec 2026, Zi Yang, et al.

- [FISC: Time-Series Forecasting via First-Layer Statistical Calibration Constraints](https://openreview.net/forum?id=pAAOZakP4Y) `NeurIPS 2026`

  - 06 Dec 2026, Hua Wang, et al.

- [HAMSTAR: Hamiltonian Structured Inter-Period Refinement for Long-Term Time Series Forecasting](https://openreview.net/forum?id=eEsQ0do6ZT) `NeurIPS 2026`

  - 06 Dec 2026, Jaeyo Chang, et al.

- [BucpTSF: Breaking the Uniform Computation Paradigm in Time-Series Forecasting](https://openreview.net/forum?id=zMcy2fY2hW) `NeurIPS 2026`

  - 06 Dec 2026, Hua Wang, et al.

  - [[Official Code - BucpTSF](https://github.com/SIXLJH/BucpTSF)]

- [TailFix: Mitigating Error Accumulation and Correcting Tail Deterioration in Long-Horizon Forecasting](https://openreview.net/forum?id=As8bch5HUh) `NeurIPS 2026`

  - 06 Dec 2026, Hua Wang, et al.

- [DSR-TSF: Spectrum-Driven Dynamic Routing for Efficient Long-Horizon Time Series Forecasting](https://openreview.net/forum?id=PwJVOO6ibd) `NeurIPS 2026`

  - 06 Dec 2026, Hua Wang, et al.

  - [[Official Code - DSR-TSF](https://github.com/leyiice/DSR-TSF)]

- [Volatility-Whitened Probabilistic Residual Modeling for Long-Term Time Series Forecasting](https://openreview.net/forum?id=6UKbpYP6hi) `NeurIPS 2026`

  - 06 Dec 2026, Fan Zhang, et al.

- [QWaveNet: Quantum-Enhanced Wavelet Network for Time Series Forecasting](https://openreview.net/forum?id=Q75FP4Lcsi) `NeurIPS 2026`

  - 06 Dec 2026, Fan Zhang, et al.

- [ToLD: Efficient Time Series Forecasting via Tokenized Truncated Latent Diffusion](https://openreview.net/forum?id=0Gm2nx7nXH) `NeurIPS 2026`

  - 06 Dec 2026, Jiayi Tian, et al.

- [MDK-MoE: Multi-view Decomposed Kalman Mixture of Experts Framework for Non-stationary Time Series Forecasting](https://openreview.net/forum?id=cj2uMjP8zE) `NeurIPS 2026`

  - 06 Dec 2026, Rui Hou, et al.

  - [[Official Code - MDK-MoE](https://github.com/HRFarsighted/MDK-MOE)]

- [IMTS-Tokenizer: Time-Aware Tokenization for Irregular Multivariate Time Series Forecasting](https://openreview.net/forum?id=ByB7qk2CMI) `NeurIPS 2026`

  - 06 Dec 2026, Bin Xu, et al.

  - [[Official Code - IMTS-Tokenizer](https://github.com/baimao00001/IMTS-Tokenizer)]

- [REACT: A Lightweight Reliability-Aware Framework for Spatio-Temporal Out-of-Distribution Prediction](https://openreview.net/forum?id=QhZRZ8Fqcc) `NeurIPS 2026`

  - 06 Dec 2026, Yongfeng Su, et al.

- [Time–Frequency Non-Stationary Modeling for Multivariate Time Series Forecasting](https://openreview.net/forum?id=ToQ5pSsGvK) `NeurIPS 2026`

  - 06 Dec 2026, Haoyi Zhao, et al.

  - [[Official Code - TFNS](https://github.com/Yoon1230/TFNS)]

- [FedCAG: Federated Causality-Aware Graph Learning for Multi-Cloud Workload Forecasting](https://openreview.net/forum?id=IvCj0BCLBL) `NeurIPS 2026`

  - 06 Dec 2026, Yongcan Luo, et al.

- [DSSNet: Deep Spectral Structure Profiling Network for Traffic Flow Prediction](https://openreview.net/forum?id=GLEaq95PAw) `NeurIPS 2026`

  - 06 Dec 2026, Tao Wang, et al.

- [Decomposing Temporal and Job-Induced Dynamics for Probabilistic Computing Workload Forecasting via Graph-Conditioned Dual-Branch Diffusion](https://openreview.net/forum?id=PQGRbKCkdM) `NeurIPS 2026`

  - 06 Dec 2026, Baozhen Luo, et al.

  - [[Official Code - GD-Diff](https://github.com/linb21/GD-Diff)]

- [Rubato: Signature Attention for Irregular Multivariate Time Series Forecasting](https://openreview.net/forum?id=O1QyK9MzL5) `NeurIPS 2026`

  - 06 Dec 2026, Jintao Yang, et al.

- [OTformer: Non-Stationarity-Aware Adaptive Optimal Transport Attention for Time Series Forecasting](https://openreview.net/forum?id=vNR0rYjfuq) `NeurIPS 2026`

  - 06 Dec 2026, Zhaowei Liu, et al.

- [Nuwa: Evaluation-Grounded Agentic Construction of Time Series Forecasting Systems](https://openreview.net/forum?id=M7a9vo8Nj6) `NeurIPS 2026`

  - 06 Dec 2026, Fanda Fan, et al.

- [TimeOperator: A Function-to-Function Approach to Time Series Modeling](https://openreview.net/forum?id=5xJlZgQDqJ) `NeurIPS 2026`

  - 06 Dec 2026, SheoYon Jhin, et al.

- [OrangeTree: A Linear and Tree-based Time Series Forecasting Model Supporting Multiple Input and Output Lengths](https://arxiv.org/abs/2611.31905) `NeurIPS 2026`

  - 24 Nov 2026, Yiqi Tang, et al.

  - [[Official Code - OrangeTree](https://github.com/Tang-Yiqi/OrangeTree)]

- [MSAR: Next-Scale Autoregressive Forecasting for Time Series via Modular Multi-Scale Decoupling](https://arxiv.org/abs/2611.20714) `NeurIPS 2026`

  - 16 Nov 2026, Fanda Fan, et al.

  - [[Official Code - MSAR](https://github.com/BenchCouncil/MSAR)]

- [SLiDE: Structured Linear Dynamics for Forecasting with Exogenous Inputs](https://arxiv.org/abs/2611.19586) `NeurIPS 2026`

  - 14 Nov 2026, Sebastian Pütz, et al.

- [SIMBAD: Spatio-Temporal Traffic Forecasting Robust to Aperiodicity](https://arxiv.org/abs/2611.09015) `NeurIPS 2026`

  - 06 Nov 2026, Daniel Y. Lee, et al.

- [Echoes of Error: Residual-Directional Local Rollout Consistency for Timeseries Forecasting](https://arxiv.org/abs/2611.07473) `NeurIPS 2026`

  - 05 Nov 2026, Zheng Wang, et al.

  - [[Official Code - Echoes-Of-Error](https://github.com/Wangzzzzzzzz/Echoes-Of-Error)]

- [Koopman Generative Operators for Efficient Probabilistic Time-Series Forecasting](https://arxiv.org/abs/2611.04760) `NeurIPS 2026`

  - 03 Nov 2026, Raz Marshanski, et al.

  - [[Official Code - KGO](https://github.com/azencot-group/KGO)]

- [TSFM Meets LLM: Context as Covariates](https://arxiv.org/abs/2611.05515) `NeurIPS 2026`

  - 03 Nov 2026, Hemanth Ram, et al.

- [Evaluating Uncertainty Calibration in Probabilistic Time Series Foundation Models](https://arxiv.org/abs/2611.03592) `NeurIPS 2026`

  - 02 Nov 2026, Thomas Decker, et al.

  - [[Official Code - tsfm-calibration](https://github.com/thomdeck/tsfm-calibration)]

- [Timestral](https://arxiv.org/abs/2610.37585)

  - 27 Oct 2026, Adrien Petralia, et al.

  - [[Official Code - timestral](https://github.com/mistralai/timestral)]

- [TimePrune: Budgeted Temporal Pruning for Efficient Multimodal Time Series Analysis](https://aclanthology.org/2026.emnlp-main.805/) `EMNLP 2026`

  - 24 Oct 2026, Chenghao Liu, et al.

  - [[Official Code - TimePrune](https://github.com/coenliu/timeprune)]

- [When to Trust Memory: Retrieval-Guided Probabilistic Spatiotemporal Forecasting under Distribution Shift](https://arxiv.org/abs/2610.32329) `NeurIPS 2026`

  - 23 Oct 2026, Haochen Lv, et al.

  - [[Official Code - REMIND](https://github.com/LvHaochenBANG/REMIND)]

- [Dynamic Dual-Feedback Conformal Inference for Time Series Forecasting](https://arxiv.org/abs/2610.26987) `NeurIPS 2026`

  - 19 Oct 2026, Songlin Du, et al.

  - [[Official Code - DDCI](https://github.com/sdu1998/DDCI)]

- [From Retrieval to Recognition:Knowledge-Enhanced Post-training of Time Series Foundation Models for Classification](https://arxiv.org/abs/2610.26114) `NeurIPS 2026`

  - 19 Oct 2026, Zhen Liu, et al.

  - [[Official Code - R2R](https://github.com/ZLiu21/R2R)]

- [CVTA: Cross-Variable Temporal Attention for Multivariate Irregular Time Series Prediction](https://arxiv.org/abs/2610.25584) `NeurIPS 2026`

  - 18 Oct 2026, Ankitkumar Joshi, et al.

- [Paloma: Phase-Conditioned Residual Modulation for Time Series Forecasting](https://arxiv.org/abs/2610.25392) `NeurIPS 2026`

  - 18 Oct 2026, Jingru Fei, et al.

  - [[Official Code - Paloma](https://github.com/TSTS13/Paloma)]

- [OliO: ODE-based Linear Transition Operator for Self-Supervised Time Series Forecasting](https://arxiv.org/abs/2610.23345) `NeurIPS 2026`

  - 16 Oct 2026, Kwangryeol Park, et al.

  - [[Official Code - OliO](https://github.com/eai-lab/OliO)]

- [TStruct: Learning Shared Temporal Structures for Long-Term Time Series Forecasting](https://arxiv.org/abs/2610.17864) `NeurIPS 2026`

  - 13 Oct 2026, Yangze Li, et al.

  - [[Official Code - TStruct](https://github.com/yangzeli/TStruct)]

- [MMTA: Benchmarking Multimodal Temporal Analysis with Time Series, Text, and Vision](https://arxiv.org/abs/2610.17856) `NeurIPS 2026`

  - 13 Oct 2026, Ziyang Zhang, et al.

- [AeroChem: Closed-loop Physics-Informed State Space Modeling for Long-term Chemically-Reactive Air Quality Forecasting](https://arxiv.org/abs/2610.16630) `NeurIPS 2026`

  - 12 Oct 2026, Kien Le Trung, et al.

- [SteerCast: Retrieval-Based Latent Steering for Decoder-Only Time Series Forecasting](https://arxiv.org/abs/2610.11229) `NeurIPS 2026`

  - 08 Oct 2026, Van Dai Do, et al.

- [Raw-Routed Mixture of Adapters: A Causal Intervention for Routing Collapse in Time Series Foundation Models](https://arxiv.org/abs/2609.39445) `NeurIPS 2026`

  - 30 Sep 2026, Hung Phan, et al.

- [ZeroDiff: Zero-Shot Time Series Reconstruction via Informed-Prior Diffusion](https://arxiv.org/abs/2609.37078) `ICML 2026`

  - 29 Sep 2026, Yingda Fan, et al.

  - [[Official Code - ZeroDiff](https://github.com/YingdaFan/ZeroDiff-ICML2026)]

- [AdaST: Adaptive Coupling for Spatial-Temporal Forecasting](https://arxiv.org/abs/2609.36119) `NeurIPS 2026`

  - 28 Sep 2026, Zhenyu Lei, et al.

- [DiffPTS: Rethinking Diffusion ELBO for Probabilistic Time Series Forecasting](https://arxiv.org/abs/2609.32363) `NeurIPS 2026`

  - 26 Sep 2026, Weiwei Ye, et al.

  - [[Official Code - DiffPTS](https://github.com/wwy155/DiffPTS)]

- [TimeES: Probabilistic and Deterministic Time Series Forecasting via Evolutionary Spectra](https://arxiv.org/abs/2609.32384) `NeurIPS 2026`

  - 26 Sep 2026, Weiwei Ye, et al.

  - [[Official Code - TimeES](https://github.com/wwy155/TimeES)]

- [Memory in Deep Time-Series Models](https://arxiv.org/abs/2609.06006)

  - 05 Sep 2026, Minh Hoang Nguyen, et al.

  - [[Official Code - Time-series-memory](https://github.com/DA2I2-SLM/Time-series-memory)]

- [MetaCaster: Meta-Harness-Optimized Agent for End-to-End Few-Shot Learning of Lightweight Time Series Forecasters](https://arxiv.org/abs/2608.23473) `EMNLP 2026`

  - 24 Aug 2026, ChengAo Shen, et al.

  - [[Official Code - MetaCaster](https://github.com/D2I-Group/metacaster)]

- [Multivariate Time Series Forecasting needs Cross Variable Loss](https://arxiv.org/abs/2608.05742) `NeurIPS 2026`

  - 06 Aug 2026, Kuiye Ding, et al.

  - [[Official Code - CvLoss](https://github.com/Day333/CvLoss)]

- [Align-RAG: Alignment Is All You Need for TSFM In-Context Learning](https://arxiv.org/abs/2608.05571) `NeurIPS 2026`

  - 06 Aug 2026, Mohammad Asadi, et al.

  - [[Official Code - Align-RAG](https://github.com/masadi-99/align-rag)]

- [Residual-Guided Multi-Resolution Refinement of Foundation Models: A Case Study in Drought Forecasting](https://arxiv.org/abs/2607.17507) `ICML 2026`

  - 20 Jul 2026, Wentao Gao, et al.

- [Rethinking Multimodal Time-Series Forecasting Evaluation](https://arxiv.org/abs/2607.06973) `ICML 2026`

  - 08 Jul 2026, Haoxin Liu, et al.

- [Channel Adapter for Time Series Foundation Models in Zero-Shot Multivariate Forecasting](https://proceedings.mlr.press/v306/li26bu.html) `ICML 2026`

  - 06 Jul 2026, Dongyuan Li, et al.

  - [[Official Code - ChaTSFM](https://github.com/Clearloveyuan/ChaTSFM)]

- [DualTimesField: Rethinking Time Series as Continuous-Time Trends and Events](https://icml.cc/virtual/2026/poster/60845) `ICML 2026`

  - 06 Jul 2026, Wencheng Zhang, et al.

  - [[Official Code - DualTimesField](https://github.com/WisdomTogether/DualTimesField)]

- [Information Geometry Loss for Time Series Forecasting](https://openreview.net/forum?id=2NbXZDl4nB) `ICML 2026`

  - 06 Jul 2026, Jiayu Fang, et al.

- [ConFlux: Multivariate Time Series in Flux, One Unified Forecast in Confluence](https://openreview.net/forum?id=qugRvYjaFx) `ICML 2026`

  - 06 Jul 2026, Shiyu Wang, et al.

- [Generative Modeling of Irregular Time Series via SDE-Induced Continuous-Discrete Variational Inference](https://openreview.net/forum?id=IXdjkxDXI0) `ICML 2026`

  - 06 Jul 2026, Zexin Yuan, et al.

  - [[Official Code - SDE-VI](https://github.com/SamoyedY/SDE-VI)]

- [One Batch Is Enough: A Unified Dataset Condensation Framework for General Time Series Analysis](https://openreview.net/forum?id=i8FO7f2OYJ) `ICML 2026`

  - 06 Jul 2026, Wei Shao, et al.

- [Robust Inter-Series Dependency Modeling for Time Series Forecasting via Information-Theoretic Alignment](https://openreview.net/forum?id=YQPQuHVLLQ) `ICML 2026`

  - 06 Jul 2026, Wuqing Yu, et al.

  - [[Official Code - Consistent-CGTFra](https://github.com/05Pikachu24/Consistent-CGTFra)]

- [Time-Series Decomposition as a Standalone Task: A Mechanism-Driven Diagnostic Benchmark](https://openreview.net/forum?id=U5ZRwmfhTF) `ICML 2026`

  - 06 Jul 2026, Zipeng Wu, et al.

- [FIPN: Forward Self-Organizing Interpretable Polynomial Networks for Time Series Forecasting](https://openreview.net/forum?id=QlLPY2cWh4) `ICML 2026`

  - 06 Jul 2026, YiZhen Wang, et al.

- [See More, Forecast Better and Faster: Enhancing Time Series Foundation Models via Inference-Time Plug-and-Play Downsampling](https://openreview.net/forum?id=Ql4P9hu3Pa) `ICML 2026`

  - 06 Jul 2026, Longlong Xu, et al.

  - [[Official Code - SPRINT](https://github.com/NetManAIOps/SPRINT)]

- [Parameter Decorrelation via Transition-Variance Alignment for Multivariate Time-series Forecasting](https://openreview.net/forum?id=LIQfBYvHei) `ICML 2026`

  - 06 Jul 2026, Ji-Eun Choi, et al.

- [KITE: Knowledge-Guided Probabilistic Modeling for Time Series Forecasting with Exogenous Variables](https://openreview.net/forum?id=FYkXNAqq2D) `ICML 2026`

  - 06 Jul 2026, Hanyin Cheng, et al.

- [LagLLM: LLM-empowered lead–lag dependency learning for spatial-temporal time series forecasting](https://openreview.net/forum?id=64LGgWZ47X) `ICML 2026`

  - 06 Jul 2026, Binqing Wu, et al.

  - [[Official Code - LagLLM](https://github.com/w2obin/LagLLM-2026)]

- [KineFlow: Kinematic Second-Order Flow Matching for Time-Series Forecasting](https://openreview.net/forum?id=5uxdusZsa7) `ICML 2026`

  - 06 Jul 2026, Haiqi Jiang, et al.

- [TSFAdv: Frequency-Guided Black-Box Adversarial Attacks on Time Series Forecasting](https://openreview.net/forum?id=5i3hT9eZCT) `ICML 2026`

  - 06 Jul 2026, Qizhuo Han, et al.

- [Not All Frequencies Are Equal: Energy-Adaptive Diffusion for Time Series Forecasting](https://openreview.net/forum?id=4kdkm56U5b) `ICML 2026`

  - 06 Jul 2026, Zining Qin, et al.

  - [[Official Code - EADiff](https://github.com/KurohaneReko/EADiff)]

- [Position: Time-Series Foundation Models Require Explicit Domain-Level Benchmarks](https://openreview.net/forum?id=W2eEMPjzIQ) `ICML 2026`

  - 06 Jul 2026, Md Asif Bin Syed, et al.

- [Revealing Scaling Paradox in Large-scale Time Series Models: Implications for More Efficient and Accurate Forecasting](https://openreview.net/forum?id=YmFkYtD6wO) `ICML 2026`

  - 06 Jul 2026, Xin Qiu, et al.

- [Time-PEFT: Temporal and Multichannel Complexity-Based Fine-Tuning for Time-Series Foundation Models](https://openreview.net/forum?id=n8seTOinYs) `ICML 2026`

  - 06 Jul 2026, Jihye Na, et al.

- [TimeSeed: Effective Time Series Forecasting with Sparse Endogenous Variables](https://openreview.net/forum?id=p6VlvdOky9) `ICML 2026`

  - 06 Jul 2026, Zhaowang Wu, et al.

- [Conditional Quantile Adjusted Conformal Prediction for Time Series](https://openreview.net/forum?id=I7qW7mXhRF) `ICML 2026`

  - 06 Jul 2026, Cheng Yu, et al.

- [TimeMRA: LLM-Empowered Time Series Forecasting via Multi-Scale Retrieval-Augmented Representations](https://openreview.net/forum?id=h3HLLGCfVy) `ICML 2026`

  - 06 Jul 2026, Zongjiang Shang, et al.

  - [[Official Code - TimeMRA](https://github.com/shangzongjiang/TimeMRA)]

- [Crisp: A Spectral-Based Interaction Strategy for Multivariate Time Series Forecasting](https://openreview.net/forum?id=avYLuILgcr) `ICML 2026`

  - 06 Jul 2026, Binwu Wang, et al.

- [DSENet: A Novel Dual-Stream Enhancement Network for Multi-Scale Non-Stationary Time Series Forecasting](https://openreview.net/forum?id=jAJJfsEwtd) `ICML 2026`

  - 06 Jul 2026, Yuhan Wang, et al.

- [Anti-Aliasing Matters: A Dynamic Network for Time Series Forecasting](https://openreview.net/forum?id=fvfJWiTrfF) `ICML 2026`

  - 06 Jul 2026, Heng Zhou, et al.

  - [[Official Code - DMANet](https://github.com/HenryZhou2024/DMANet)]

- [Decoupling Universal Laws and Environmental Heterogeneity: A Physics-Inspired Framework for Robust Spatio-Temporal Forecasting](https://openreview.net/forum?id=qiy68EEwhh) `ICML 2026`

  - 06 Jul 2026, Aoyu Liu, et al.

- [KUMA: A Novel Framework with Koopman Separation and Efficient Multilevel Extraction in Time Series Forecasting](https://openreview.net/forum?id=KIJq2riCoy) `ICML 2026`

  - 06 Jul 2026, Sijie Xiong, et al.

- [Bridging Dynamics and Data: A Unified Diffusion Framework for Mechanistically-Informed Epidemic Forecasting](https://openreview.net/forum?id=AY7L7acRtD) `ICML 2026`

  - 06 Jul 2026, Guanghui Min, et al.

- [Bootstrapped Exploration with Causal Reasoning: A Training Paradigm for Adaptive Forecasting Agent](https://openreview.net/forum?id=8d2LLxwU1r) `ICML 2026`

  - 06 Jul 2026, Qingwen Zeng, et al.

- [Taming the Recent-Data Bias: Towards Robust Time Series Forecasting with Global Context](https://openreview.net/forum?id=gDA03Yn3fi) `ICML 2026`

  - 06 Jul 2026, Longlong Xu, et al.

  - [[Official Code - TameR](https://github.com/NetManAIOps/TameR)]

- [Zeus: Towards Tuning-Free Foundation Model for Time Series Analysis](https://arxiv.org/abs/2607.01918) `ICML 2026`

  - 02 Jul 2026, Yisong Fu, et al.

  - [[Official Code - Zeus](https://github.com/GestaltCogTeam/Zeus)]

- [TiRex-2: Generalizing TiRex to Multivariate Data and Streaming](https://arxiv.org/abs/2607.01204) `NeurIPS 2026`

  - 01 Jul 2026, Patrick Podest, et al.

  - [[Official Code - tirex-2](https://github.com/NX-AI/tirex-2)]

- [Re-Diffusion: Modeling Latent Residuals with Diffusion for Time-Series Forecasting](https://doi.org/10.1145/3774904.3792539) `WWW 2026`

  - 29 Jun 2026, Boning Zhang, et al.

- [PMDformer: Patch-Mean Decoupling Information Transformer for Long-term Forecasting](https://arxiv.org/abs/2606.26549) `ICLR 2026`

  - 25 Jun 2026, Ao Hu, et al.

  - [[Official Code - PMDformer](https://github.com/aohu1105/PMDformer)]

- [Filtered Conformal Ellipsoids for Graph-Native Time Series](https://arxiv.org/abs/2606.17014) `NeurIPS 2026`

  - 15 Jun 2026, Yannick Limmer

  - [[Official Code - filter-cp](https://github.com/YannickLimmer/filter-cp)]

- [Differencing the Diffusion Trajectory toward Uncertain Components for Time Series Forecasting](https://arxiv.org/abs/2607.22599) `NeurIPS 2026`

  - 12 Jun 2026, Chen Su, et al.

  - [[Official Code - DiffDiff](https://github.com/synlp/DiffDiff)]

- [Learning the Context of Errors: Black-Box Online Adaptation of Time Series Foundation Models](https://arxiv.org/abs/2606.14222) `NeurIPS 2026`

  - 12 Jun 2026, Xilin Dai, et al.

  - [[Official Code - ORCA](https://github.com/Fifthky/ORCA)]

- [Existence Precedes Value: Joint Modeling of Observational Existence and Evolving States in Time Series Forecasting](https://arxiv.org/abs/2606.13571) `NeurIPS 2026`

  - 11 Jun 2026, Yifan Hu, et al.

- [Dirichlet-Guided Group Forecasting for Alleviating Over-smoothing in Time Series Forecasting](https://arxiv.org/abs/2606.10592) `NeurIPS 2026`

  - 09 Jun 2026, Xingyu Zhang, et al.

  - [[Official Code - DGF](https://github.com/Zh-XY22/DGF)]

- [Lost in the Non-convex Loss Landscape: How to Fine-tune the Large Time Series Model?](https://arxiv.org/abs/2606.08578) `ICLR 2026`

  - 07 Jun 2026, Xu Zhang, et al.

  - [[Official Code - SFF](https://github.com/Meteor-Stars/SFF)]

- [GlucoFM-Bench: Benchmarking Time-Series Foundation Models for Blood Glucose Forecasting](https://arxiv.org/abs/2606.06881) `NeurIPS 2026`

  - 05 Jun 2026, Baiying Lu, et al.

  - [[Official Code - GlucoFM-Bench](https://github.com/Augmented-Health-Lab/GlucoseML_benchmark)]

- [TS-ICL: A Flexible Time-Indexed Foundation Model for Time Series via In-Context Learning](https://arxiv.org/abs/2606.05878) `NeurIPS 2026`

  - 04 Jun 2026, Etienne Le Naour, et al.

  - [[Official Code - TS-ICL](https://github.com/EDF-Lab/ts-icl)]

- [TSQAgent: Rating Time Series Data Quality via Dedicated Agentic Reasoning](https://arxiv.org/abs/2606.03629) `NeurIPS 2026`

  - 02 Jun 2026, Shunyu Wu, et al.

- [RESCAST-100K: A Comprehensive Dataset for Cross-Domain Residential Load and Indoor Temperature Forecasting](https://arxiv.org/abs/2606.02852) `NeurIPS 2026`

  - 01 Jun 2026, Jainam Dhruva, et al.

  - [[Official Code - RESCAST-100K](https://github.com/jdhruva03/RESCAST-100K)]

- [Why Do Time Series Models Need Long Context Windows?](https://arxiv.org/abs/2606.01999) `NeurIPS 2026`

  - 01 Jun 2026, Luca Butera, et al.

  - [[Official Code - wlcw](https://github.com/LucaButera/wlcw)]

- [DistMatch: Adaptive Binning via Distribution Matching for Robust Sequential Conformal Prediction](https://arxiv.org/abs/2606.00690) `ICML 2026`

  - 30 May 2026, Enver Menadjiev, et al.

  - [[Official Code - DistMatch](https://github.com/enver1323/dist_match_conformal)]

- [Generalizing Multi-Scale Time-Series Modeling with a Single Operator](https://arxiv.org/abs/2605.31129) `ICML 2026`

  - 29 May 2026, Cheonwoo Lee, et al.

  - [[Official Code - SiGMA](https://github.com/cheonwoolee/SiGMA)]

- [Rethinking Post-Training Recipes for Multimodal Time-Series Forecasting](https://arxiv.org/abs/2605.29401) `NeurIPS 2026`

  - 28 May 2026, Haoxin Liu, et al.

- [Falcon-X: A Time Series Foundation Model for Heterogeneous Multivariate Modeling](https://arxiv.org/abs/2605.27286) `NeurIPS 2026`

  - 26 May 2026, Yiding Liu, et al.

  - [[Official Code - Falcon-TST](https://github.com/ant-intl/Falcon-TST)]

- [Beyond Holistic Models: Systematic Component-level Benchmarking of Deep Multivariate Time-Series Forecasting](https://arxiv.org/abs/2605.26562) `KDD 2026`

  - 26 May 2026, Shuang Liang, et al.

  - [[Official Code - TSCOMP](https://github.com/SUFE-AILAB/TSCOMP)]

- [AME-TS: Anchored Mixture-of-Experts for Time Series Forecasting](https://arxiv.org/abs/2605.25166) `NeurIPS 2026`

  - 24 May 2026, Rui Wang, et al.

- [Parametric Prior Mapping Framework for Non-stationary Probabilistic Time Series Forecasting](https://arxiv.org/abs/2605.23402) `ICML 2026`

  - 22 May 2026, Jinglin Li, et al.

  - [[Official Code - PPM](https://github.com/ljl8336/PPM)]

- [TimeGuard: Channel-wise Pool Training for Backdoor Defense in Time Series Forecasting](https://arxiv.org/abs/2605.22365) `ICML 2026`

  - 21 May 2026, Quang Duc Nguyen, et al.

  - [[Official Code - TimeGuard](https://github.com/qducnguyen/TimeGuard)]

- [Dynamic TMoE: A Drift-Aware Dynamic Mixture of Experts Framework for Non-Stationary Time Series Forecasting](https://arxiv.org/abs/2605.20678) `ICML 2026`

  - 20 May 2026, Jiawen Zhu, et al.

  - [[Official Code - Dynamic TMoE](https://github.com/andone-07/Dynamic-TMoE)]

- [Reviving Error Correction in Modern Deep Time-Series Forecasting](https://arxiv.org/abs/2605.21088) `ICML 2026`

  - 20 May 2026, Minh Hoang Nguyen, et al.

- [Toto 2.0: Time Series Forecasting Enters the Scaling Era](https://arxiv.org/abs/2605.20119)

  - 19 May 2026, Emaad Khwaja, et al.

  - [[Official Code - toto](https://github.com/DataDog/toto)]

- [Latent Laplace Diffusion for Irregular Multivariate Time Series](https://arxiv.org/abs/2605.19805) `ICML 2026`

  - 19 May 2026, Zinuo You, et al.

  - [[Official Code - LLapDiffusion](https://github.com/pixelhero98/LLapDiffusion)]

- [Beyond Extrapolation: Knowledge Utilization Paradigm with Bidirectional Inspiration for Time Series Forecasting](https://arxiv.org/abs/2605.19249) `ICML 2026`

  - 19 May 2026, Liu Chong, et al.

- [L-Drive: Beyond a Single Mapping-Latent Context Drives Time Series Forecasting](https://arxiv.org/abs/2605.17730) `ICML 2026`

  - 18 May 2026, Fan Zhang, et al.

- [Olivia: Harmonizing Time Series Foundation Models with Power Spectral Density](https://arxiv.org/abs/2605.17340) `ICML 2026`

  - 17 May 2026, Jingru Fei, et al.

  - [[Official Code - Olivia](https://github.com/TSTS13/Olivia)]

- [PULSE: Generative Phase Evolution for Non-Stationary Time Series Forecasting](https://arxiv.org/abs/2605.16793) `ICML 2026`

  - 16 May 2026, Yangyou Liu, et al.

  - [[Official Code - PULSE](https://github.com/Gemost/PULSE)]

- [Nested Spatio-Temporal Time Series Forecasting](https://arxiv.org/abs/2605.16447) `ICML 2026`

  - 15 May 2026, Yinghao Ai, et al.

- [PESD-TSF: A Period-Aware and Explicit Structured Decomposition Framework for Long-Term Time Series Forecasting](https://arxiv.org/abs/2605.16449) `ICML 2026`

  - 15 May 2026, Hua Wang, et al.

- [SeesawNet: Towards Non-stationary Time Series Forecasting with Balanced Modeling of Common and Specific Dependencies](https://arxiv.org/abs/2605.14551) `IJCAI 2026`

  - 14 May 2026, Hao Li, et al.

  - [[Official Code - SeesawNet](https://github.com/dreamone-Lee/SeesawNet)]

- [What if Tomorrow is the World Cup Final? Counterfactual Time Series Forecasting with Textual Conditions](https://arxiv.org/abs/2605.14422) `ICML 2026`

  - 14 May 2026, Shuqi Gu, et al.

- [DRL-STAF: A Deep Reinforcement Learning Framework for State-Aware Forecasting of Complex Multivariate Hidden Markov Processes](https://arxiv.org/abs/2605.14632) `ICML 2026`

  - 14 May 2026, Manrui Jiang, et al.

  - [[Official Code - DRL-STAF](https://github.com/Jiangmanrui/DRL-STAF)]

- [Benchmarking Sensor-Fault Robustness in Forecasting](https://arxiv.org/abs/2605.10822) `NeurIPS 2026`

  - 11 May 2026, Alexander Windmann, et al.

  - [[Official Code - SensorFault-Bench](https://github.com/awindmann/SensorFault-Bench)]

- [TimeClaw: A Time-Series AI Agent with Exploratory Execution Learning](https://arxiv.org/abs/2605.10038) `NeurIPS 2026`

  - 11 May 2026, Hangchen Liu, et al.

- [What If We Let Forecasting Forget? A Sparse Bottleneck for Cross-Variable Dependencies](https://arxiv.org/abs/2605.08289) `ICML 2026`

  - 08 May 2026, Fan Zhang, et al.

- [SpatialEpiBench: Benchmarking Spatial Information and Epidemic Priors in Forecasting](https://arxiv.org/abs/2605.06530) `NeurIPS 2026`

  - 07 May 2026, Ruiqi Lyu, et al.

  - [[Official Code - SpatialEpiBench](https://github.com/Rachel-Lyu/SpatialEpiBench)]

- [Does Synthetic Data Help? Empirical Evidence from Deep Learning Time Series Forecasters](https://arxiv.org/abs/2605.06032) `NeurIPS 2026`

  - 07 May 2026, Hugo Cazaux, et al.

  - [[Official Code - synthetic-ts](https://github.com/hugoiscracked/synthetic-ts)]

- [Delving into Non-Exchangeability for Conformal Prediction in Graph-Structured Multivariate Time Series](https://arxiv.org/abs/2605.04957) `ICML 2026`

  - 06 May 2026, Ruichao Guo, et al.

- [HELIX: Hybrid Encoding with Learnable Identity and Cross-dimensional Synthesis for Time Series Imputation](https://arxiv.org/abs/2605.02278) `ICML 2026`

  - 04 May 2026, Fengming Zhang, et al.

  - [[Official Code - HELIX](https://github.com/milaogou/HELIX)]

- [CombinationTS: A Modular Framework for Understanding Time-Series Forecasting Models](https://arxiv.org/abs/2605.01231) `ICML 2026`

  - 02 May 2026, Xiaorui Wang, et al.

  - [[Official Code - CombinationTS](https://github.com/BenchCouncil/CombinationTS)]

- [PAMod: Modeling Cyclical Shifts via Phase-Amplitude Modulation for Non-stationary Time Series Forecasting](https://arxiv.org/abs/2605.00466) `NeurIPS 2026`

  - 01 May 2026, Yingbo Zhou, et al.

  - [[Official Code - PAMod](https://github.com/ZYBOBO/PAMod_NeurIPS)]

- [Probabilistic Circuits for Irregular Multivariate Time Series Forecasting](https://arxiv.org/abs/2604.27814) `NeurIPS 2026`

  - 30 Apr 2026, Christian Klötergens, et al.

  - [[Official Code - CircuITS-for-IMTS](https://github.com/kloetergensc/CircuITS-for-IMTS)]

- [TEDM: Time Series Forecasting with Elucidated Diffusion Models](https://proceedings.iclr.cc/paper_files/paper/2026/hash/0ba40a7aaea28fb9b4fc4a2229fddb71-Abstract-Conference.html) `ICLR 2026`

  - 23 Apr 2026, Edgardo Solano Carrillo, et al.

  - [[Official Code - TEDM](https://gitlab.com/dlr-dw/tedm)]

- [FACT: Fine-grained Across-variable Convolution for Multivariate Time Series Forecasting](https://openreview.net/forum?id=j3gNYqrHtl) `ICLR 2026`

  - 23 Apr 2026, Huiqiang Wang, et al.

- [PINFDiT: Energy-Based Physics-Informed Diffusion Transformers for General-purpose Time Series Tasks](https://openreview.net/forum?id=EphTlUJ4XN) `ICLR 2026`

  - 23 Apr 2026, Defu Cao, et al.

- [When Foundation Models are One-Liners: Limitations and Future Directions for Time Series Anomaly Detection](https://openreview.net/forum?id=H27kvyG4qf) `ICLR 2026`

  - 23 Apr 2026, Xiaokun Zhu, et al.

- [Reliable Probabilistic Forecasting of Irregular Time Series through Marginalization-Consistent Flows](https://openreview.net/forum?id=awWi4hJI7O) `ICLR 2026`

  - 23 Apr 2026, Vijaya Krishna Yalavarthi, et al.

  - [[Official Code - separable_flows](https://github.com/yalavarthivk/separable_flows)]

- [MMPD: Diverse Time Series Forecasting via Multi-Mode Patch Diffusion Loss](https://openreview.net/forum?id=NEUgHT8dvH) `ICLR 2026`

  - 23 Apr 2026, Yunhao Zhang, et al.

  - [[Official Code - MMPD](https://github.com/Thinklab-SJTU/MMPD)]

- [A General Spatio-Temporal Backbone with Scalable Contextual Pattern Bank for Urban Continual Forecasting](https://openreview.net/forum?id=LHSea6DI8U) `ICLR 2026`

  - 23 Apr 2026, Aoyu Liu, et al.

  - [[Official Code - STBP](https://github.com/Aoyu-Liu/STBP)]

- [Understanding Transformers for Time Series Forecasting: A Case Study on Moirai](https://openreview.net/forum?id=iAPSx90gwJ) `ICLR 2026`

  - 23 Apr 2026, Yu-Hsuan Wu, et al.

- [Local Geometry Attention for Time Series Forecasting under Realistic Corruptions](https://openreview.net/forum?id=NCQPCxN7ds) `ICLR 2026`

  - 23 Apr 2026, Dongbin Kim, et al.

  - [[Official Code - LGA](https://github.com/dongbeank/LGA)]

- [COSA: Context-aware Output-Space Adapter for Test-Time Adaptation in Time Series Forecasting](https://openreview.net/forum?id=L7Z5wBMPrW) `ICLR 2026`

  - 23 Apr 2026, Jeonghwan Im, et al.

  - [[Official Code - COSA](https://github.com/bigbases/COSA_ICLR2026)]

- [Are Global Dependencies Necessary? Scalable Time Series Forecasting via Local Cross-Variate Modeling](https://openreview.net/forum?id=CNVL194fO5) `ICLR 2026`

  - 23 Apr 2026, Kun Liu, et al.

  - [[Official Code - VPNet](https://github.com/iuaku/VPNet)]

- [Complexity- and Statistics-Guided Anomaly Detection in Time Series Foundation Models](https://openreview.net/forum?id=rBt9aW3Mx7) `ICLR 2026`

  - 23 Apr 2026, Jongwon Kim, et al.

- [Beyond Accuracy: Are Time Series Foundation Models Well-Calibrated?](https://openreview.net/forum?id=nGBN7UjHcy) `ICLR 2026`

  - 23 Apr 2026, Coen Adler, et al.

  - [[Official Code - Beyond-Accuracy-TSFM-Calibration](https://github.com/Coaster41/Beyond-Accuracy-TSFM-Calibration)]

- [Adaptive Conformal Anomaly Detection with Time Series Foundation Models for Signal Monitoring](https://arxiv.org/abs/2604.20122) `ICLR 2026`

  - 22 Apr 2026, Natalia Martinez Gil, et al.

  - [[Official Code - granite-tsfm](https://github.com/ibm-granite/granite-tsfm)]

- [TimeSeriesExamAgent: Creating Time Series Reasoning Benchmarks at Scale](https://arxiv.org/abs/2604.10291) `ICLR 2026`

  - 11 Apr 2026, Malgorzata Gwiazda, et al.

  - [[Official Code - TimeSeriesExamAgent](https://github.com/magwiazda/TimeSeriesExamAgent)]

- [TFRBench: A Reasoning Benchmark for Evaluating Forecasting Systems](https://arxiv.org/abs/2604.05364) `ICML 2026`

  - 07 Apr 2026, Md Atik Ahamed, et al.

- [CoRA: Boosting Time Series Foundation Models for Multivariate Forecasting through Correlation-aware Adapter](https://arxiv.org/abs/2603.21828) `ICLR 2026`

  - 23 Mar 2026, Hanyin Cheng, et al.

  - [[Official Code - CoRA](https://github.com/decisionintelligence/CoRA)]

- [Baguan-TS: A Sequence-Native In-Context Learning Model for Time Series Forecasting with Covariates](https://arxiv.org/abs/2603.17439) `ICML 2026`

  - 18 Mar 2026, Linxiao Yang, et al.

- [Unlocking the Value of Text: Event-Driven Reasoning and Multi-Level Alignment for Time Series Forecasting](https://arxiv.org/abs/2603.15452) `ICLR 2026`

  - 16 Mar 2026, Siyuan Wang, et al.

  - [[Official Code - VoT](https://github.com/decisionintelligence/VoT)]

- [Routing Channel-Patch Dependencies in Time Series Forecasting with Graph Spectral Decomposition](https://arxiv.org/abs/2603.13702) `ICLR 2026`

  - 14 Mar 2026, Dongyuan Li, et al.

  - [[Official Code - xCPD](https://github.com/Clearloveyuan/xCPD)]

- [From Text to Forecasts: Bridging Modality Gap with Temporal Evolution Semantic Space](https://arxiv.org/abs/2603.12664) `ICML 2026`

  - 13 Mar 2026, Lehui Li, et al.

- [Overcoming the Modality Gap in Context-Aided Forecasting](https://arxiv.org/abs/2603.12451) `ICML 2026`

  - 12 Mar 2026, Vincent Zhihao Zheng, et al.

- [GCGNet: Graph-Consistent Generative Network for Time Series Forecasting with Exogenous Variables](https://arxiv.org/abs/2603.08032) `ICLR 2026`

  - 09 Mar 2026, Zhengyu Li, et al.

- [Timer-S1: A Billion-Scale Time Series Foundation Model with Serial Scaling](https://arxiv.org/abs/2603.04791)

  - 05 Mar 2026, Yong Liu, et al.

  - [[Official Code - Timer-S1](https://huggingface.co/bytedance-research/Timer-S1)]

- [Adapt Data to Model: Adaptive Transformation Optimization for Domain-shared Time Series Foundation Models](https://arxiv.org/abs/2603.00629) `ICLR 2026`

  - 28 Feb 2026, Yunzhong Qiu, et al.

  - [[Official Code - TATO](https://github.com/thulab/TATO)]

- [PATRA: Pattern-Aware Alignment and Balanced Reasoning for Time Series Question Answering](https://arxiv.org/abs/2602.23161) `ICML 2026`

  - 26 Feb 2026, Junkai Lu, et al.

- [TiMi: Empower Time Series Transformers with Multimodal Mixture of Experts](https://arxiv.org/abs/2602.21693) `ICML 2026`

  - 25 Feb 2026, Jiafeng Lin, et al.

- [HEARTS: Benchmarking LLM Reasoning on Health Time Series](https://arxiv.org/abs/2603.06638) `ICML 2026`

  - 25 Feb 2026, Sirui Li, et al.

- [Learning Recursive Multi-Scale Representations for Irregular Multivariate Time Series Forecasting](https://arxiv.org/abs/2602.21498) `ICLR 2026`

  - 25 Feb 2026, Boyuan Li, et al.

  - [[Official Code - PyOmniTS](https://github.com/Ladbaby/PyOmniTS)]

- [Adaptive Time Series Reasoning via Segment Selection](https://arxiv.org/abs/2602.18645) `ICML 2026`

  - 20 Feb 2026, Shvat Messica, et al.

- [TimeOmni-VL: Unified Models for Time Series Understanding and Generation](https://arxiv.org/abs/2602.17149) `ICML 2026`

  - 19 Feb 2026, Tong Guan, et al.

  - [[Official Code - TimeOmni-VL](https://github.com/AntonGuan/TimeOmni-VL)]

- [VETime: Vision Enhanced Zero-Shot Time Series Anomaly Detection](https://arxiv.org/abs/2602.16681) `NeurIPS 2026`

  - 18 Feb 2026, Yingyuan Yang, et al.

- [Position: A Dynamical Systems Perspective is Needed to Advance Time Series Modeling](https://arxiv.org/abs/2602.16864) `ICML 2026`

  - 18 Feb 2026, Daniel Durstewitz, et al.

- [SEMixer: Semantics Enhanced MLP-Mixer for Multiscale Mixing and Long-term Time Series Forecasting](https://arxiv.org/abs/2602.16220) `WWW 2026`

  - 18 Feb 2026, Xu Zhang, et al.

  - [[Official Code - SEMixer](https://github.com/Meteor-Stars/SEMixer)]

- [It's TIME: Towards the Next Generation of Time Series Forecasting Benchmarks](https://arxiv.org/abs/2602.12147) `ICML 2026`

  - 12 Feb 2026, Zhongzheng Qiao, et al.

- [Enhancing Multivariate Time Series Forecasting with Global Temporal Retrieval](https://arxiv.org/abs/2602.10847) `ICLR 2026`

  - 11 Feb 2026, Fanpu Cao, et al.

  - [[Official Code - GTR](https://github.com/macovaseas/GTR)]

- [Signature-Kernel Based Evaluation Metrics for Robust Probabilistic and Tail-Event Forecasting](https://arxiv.org/abs/2602.10182) `NeurIPS 2026`

  - 10 Feb 2026, Benjamin R. Redhead, et al.

  - [[Official Code - CSigSuite](https://github.com/BenjaminRedhead/CSigSuite)]

- [StretchTime: Adaptive Time Series Forecasting via Symplectic Attention](https://arxiv.org/abs/2602.08983) `ICML 2026`

  - 09 Feb 2026, Yubin Kim, et al.

- [AnomSeer: Reinforcing Multimodal LLMs to Reason for Time-Series Anomaly Detection](https://arxiv.org/abs/2602.08868) `ICML 2026`

  - 09 Feb 2026, Junru Zhang, et al.

- [Decentralized Attention Fails Centralized Signals: Rethinking Transformers for Medical Time Series](https://arxiv.org/abs/2602.18473) `ICLR 2026`

  - 09 Feb 2026, Guoqi Yu, et al.

  - [[Official Code - TeCh](https://github.com/Levi-Ackman/TeCh)]

- [Time Series Reasoning via Process-Verifiable Thinking Data Synthesis and Scheduling for Tailored LLM Reasoning](https://arxiv.org/abs/2602.07830) `ICML 2026`

  - 08 Feb 2026, Jiahui Zhou, et al.

- [Revisiting the Generic Transformer: Deconstructing a Strong Baseline for Time Series Foundation Models](https://arxiv.org/abs/2602.06909) `NeurIPS 2026`

  - 06 Feb 2026, Yunshi Wen, et al.

  - [[Official Code - PatchTST-FM](https://github.com/ibm-granite/granite-tsfm)]

- [How (Not) to Hybridize Neural and Mechanistic Models for Epidemiological Forecasting](https://arxiv.org/abs/2602.06323) `ICML 2026`

  - 06 Feb 2026, Yiqi Su, et al.

- [Empowering Time Series Analysis with Large-Scale Multimodal Pretraining](https://arxiv.org/abs/2602.05646) `NeurIPS 2026`

  - 05 Feb 2026, Peng Chen, et al.

  - [[Official Code - HORAI](https://github.com/decisionintelligence/HORAI)]

- [Multi-scale hypergraph meets LLMs: Aligning large language models for time series analysis](https://arxiv.org/abs/2602.04369) `ICLR 2026`

  - 04 Feb 2026, Zongjiang Shang, et al.

  - [[Official Code - MSH-LLM](https://github.com/shangzongjiang/MSH-LLM)]

- [CoGenCast: A Coupled Autoregressive-Flow Generative Framework for Time Series Forecasting](https://arxiv.org/abs/2602.03564) `ICML 2026`

  - 03 Feb 2026, Mingyue Cheng, et al.

  - [[Official Code - CoGenCast](https://github.com/ustc-time-series/CoGenCast)]

- [MemCast: Memory-Driven Time Series Forecasting with Experience-Conditioned Reasoning](https://arxiv.org/abs/2602.03164) `ICML 2026`

  - 03 Feb 2026, Xiaoyu Tao, et al.

  - [[Official Code - MemCast](https://github.com/ustc-time-series/MemCast)]

- [The Label Horizon Paradox: Rethinking Supervision Targets in Financial Forecasting](https://arxiv.org/abs/2602.03395) `ICML 2026`

  - 03 Feb 2026, Chen-Hui Song, et al.

- [Universal Redundancies in Time Series Foundation Models](https://arxiv.org/abs/2602.01605) `ICML 2026`

  - 02 Feb 2026, Anthony Bao, et al.

  - [[Official Code - tsfm-lens](https://github.com/abao1999/tsfm-lens)]

- [Interpretability in Deep Time Series Models Demands Semantic Alignment](https://arxiv.org/abs/2602.02239) `ICML 2026`

  - 02 Feb 2026, Giovanni De Felice, et al.

- [Position: Beyond Model-Centric Prediction -- Agentic Time Series Forecasting](https://arxiv.org/abs/2602.01776)

  - 02 Feb 2026, Mingyue Cheng, et al.

- [Position: The Inevitable End of One-Architecture-Fits-All-Domains in Time Series Forecasting](https://arxiv.org/abs/2602.01736)

  - 02 Feb 2026, Qinwei Ma, et al.

- [PHAT: Modeling Period Heterogeneity for Multivariate Time Series Forecasting](https://arxiv.org/abs/2602.00654) `ICLR 2026`

  - 31 Jan 2026, Jiaming Ma, et al.

- [SEER: Transformer-based Robust Time Series Forecasting via Automated Patch Enhancement and Replacement](https://arxiv.org/abs/2602.00589) `ICML 2026`

  - 31 Jan 2026, Xiangfei Qiu, et al.

- [Bridging Time and Frequency: A Joint Modeling Framework for Irregular Multivariate Time Series Forecasting](https://arxiv.org/abs/2602.00582) `ICML 2026`

  - 31 Jan 2026, Xiangfei Qiu, et al.

- [From Observations to States: Latent Time Series Forecasting](https://arxiv.org/abs/2602.00297) `ICML 2026`

  - 30 Jan 2026, Jie Yang, et al.

  - [[Official Code - LatentTSF](https://github.com/Muyiiiii/LatentTSF)]

- [To See Far, Look Close: Evolutionary Forecasting for Long-term Time Series](https://arxiv.org/abs/2601.23114) `NeurIPS 2026`

  - 30 Jan 2026, Jiaming Ma, et al.

  - [[Official Code - EvolutionaryForecasting](https://github.com/PoorOtterBob/EvolutionaryForecasting)]

- [DropoutTS: Sample-Adaptive Dropout for Robust Time Series Forecasting](https://arxiv.org/abs/2601.21726) `ICML 2026`

  - 29 Jan 2026, Siru Zhong, et al.

  - [[Official Code - DropoutTS](https://github.com/CityMind-Lab/DropoutTS)]

- [CPiRi: Channel Permutation-Invariant Relational Interaction for Multivariate Time Series Forecasting](https://arxiv.org/abs/2601.20318) `ICLR 2026`

  - 28 Jan 2026, Jiyuan Xu, et al.

  - [[Official Code - CPiRi](https://github.com/JasonStraka/CPiRi)]

- [The Forecast After the Forecast: A Post-Processing Shift in Time Series](https://arxiv.org/abs/2601.20280) `ICLR 2026`

  - 28 Jan 2026, Daojun Liang, et al.

  - [[Official Code - Adapter](https://github.com/Anoise/Adapter)]

- [OATS: Online Data Augmentation for Time Series Foundation Models](https://arxiv.org/abs/2601.19040) `NeurIPS 2026`

  - 26 Jan 2026, Junwei Deng, et al.

  - [[Official Code - OATS](https://github.com/microsoft/TimeCraft)]

- [TSRBench: A Comprehensive Multi-task Multi-modal Time Series Reasoning Benchmark for Generalist Models](https://arxiv.org/abs/2601.18744) `ICML 2026`

  - 26 Jan 2026, Fangxu Yu, et al.

- [Conformal Prediction Algorithms for Time Series Forecasting: Methods and Benchmarking](https://arxiv.org/abs/2601.18509)

  - 26 Jan 2026, Andro Sabashvili, et al.

- [Time series forecasting with Hahn Kolmogorov-Arnold networks](https://arxiv.org/abs/2601.18837)

  - 25 Jan 2026, Md Zahidul Hasan, et al.

  - [[Official Code - HaKAN](https://github.com/zadidhasan/HaKAN)]

- [TimeCAP: A Channel-Aware Pre-Training Framework for Multivariate Time Series Forecasting](https://ojs.aaai.org/index.php/AAAI/article/view/39700) `AAAI 2026`

  - 20 Jan 2026, Chuanru Ren, et al.

  - [[Official Code - TimeCAP](https://github.com/RCR-LYY/TimeCAP)]

- [Zero-shot Forecasting by Simulation Alone](https://arxiv.org/abs/2601.00970) `ICLR 2026`

  - 02 Jan 2026, Boris N. Oreshkin, et al.

### 2025

- [Robust Residual Correction via Selective Deployment for Time Series Forecasting](https://arxiv.org/abs/2512.22428) `NeurIPS 2026`

  - 27 Dec 2025, Jianxiang Xie, et al.

  - [[Official Code - CRC](https://github.com/cruiseresearchgroup/CRC)]

- [Position: Current Benchmarking Hinders Real Progress in Deep Learning for Time Series Forecasting](https://arxiv.org/abs/2512.22702) `ICML 2026`

  - 27 Dec 2025, Valentina Moretti, et al.

  - [[Official Code - deep-forecasting-benchmarking-issues](https://github.com/valentina-moretti/deep-forecasting-benchmarking-issues)]

- [TimePerceiver: An Encoder-Decoder Framework for Generalized Time-Series Forecasting](https://arxiv.org/abs/2512.22550) `NeurIPS 2025`

  - 27 Dec 2025, Jaebin Lee, et al.

  - [[Official Code - TimePerceiver](https://github.com/efficient-learning-lab/TimePerceiver)]

- [FLAME: Flow Enhanced Legendre Memory Models for General Time Series Forecasting](https://arxiv.org/abs/2512.14253) `NeurIPS 2026`

  - 16 Dec 2025, Xingjian Wu, et al.

- [FusAD: Time-Frequency Fusion with Adaptive Denoising for General Time Series Analysis](https://arxiv.org/abs/2512.14078) `ICDE 2026`

  - 16 Dec 2025, Da Zhang, et al.

  - [[Official Code - FusAD](https://github.com/zhangda1018/FusAD)]

- [TwinFormer: A Dual-Level Transformer for Long-Sequence Time-Series Forecasting](https://arxiv.org/abs/2512.12301)

  - 13 Dec 2025, Mahima Kumavat, et al.

  - [[Official Code - TwinFormer](https://github.com/Mahimakumavat1205/TwinFormer)]

- [AliO: Output Alignment Matters in Long-Term Time Series Forecasting](https://arxiv.org/abs/2610.11213) `NeurIPS 2025`

  - 02 Dec 2025, Kwangryeol Park, et al.

  - [[Official Code - AliO](https://github.com/eai-lab/AliO)]

- [Bridging Time and Linguistics: LLMs as Time Series Analyzer through Symbolization and Segmentation](https://openreview.net/forum?id=nOv6z9RHA5) `NeurIPS 2025`

  - 02 Dec 2025, Jianyang Qin, et al.

  - [[Official Code - S2TS-LLM](https://github.com/JianyangQin/S2TS-LLM)]

- [Delving into Large Language Models for Effective Time-Series Anomaly Detection](https://openreview.net/forum?id=6rpy7X1Of8) `NeurIPS 2025`

  - 02 Dec 2025, JUN WOO PARK, et al.

  - [[Official Code - LLM-TSAD](https://github.com/junwoopark92/LLM-TSAD)]

- [Unified Transferability Metrics for Time Series Foundation Models](https://openreview.net/forum?id=atY7t0Krp6) `NeurIPS 2025`

  - 02 Dec 2025, Weiyang Zhang, et al.

- [Towards Accurate Time Series Forecasting via Implicit Decoding](https://openreview.net/forum?id=gqoeQPhQcE) `NeurIPS 2025`

  - 02 Dec 2025, Xinyu Li, et al.

  - [[Official Code - Implicit-Forecaster](https://github.com/rakuyorain/Implicit-Forecaster)]

- [DecompNet: Enhancing Time Series Forecasting Models with Implicit Decomposition](https://openreview.net/forum?id=ioXn68lBjO) `NeurIPS 2025`

  - 02 Dec 2025, Donghao Luo, et al.

- [Less but More: Linear Adaptive Graph Learning Empowering Spatiotemporal Forecasting](https://openreview.net/forum?id=jCGwSLwOt9) `NeurIPS 2025`

  - 02 Dec 2025, Jiaming Ma, et al.

  - [[Official Code - MAGE](https://github.com/PoorOtterBob/MAGE)]

- [MoFo: Empowering Long-term Time Series Forecasting with Periodic Pattern Modeling](https://openreview.net/forum?id=sbvLts2HqR) `NeurIPS 2025`

  - 02 Dec 2025, Jiaming Ma, et al.

  - [[Official Code - MoFo](https://github.com/PoorOtterBob/MoFo)]

- [Many Minds, One Goal: Time Series Forecasting via Sub-task Specialization and Inter-agent Cooperation](https://openreview.net/forum?id=Uon41HfqR3) `NeurIPS 2025`

  - 02 Dec 2025, Qihe Huang, et al.

- [Enhancing the Maximum Effective Window for Long-Term Time Series Forecasting](https://openreview.net/forum?id=Gmwsy7TlFI) `NeurIPS 2025`

  - 02 Dec 2025, Jiahui Zhang, et al.

  - [[Official Code - PIH](https://github.com/forever-ly/PIH)]

- [Investigating Hallucinations of Time Series Foundation Models through Signal Subspace Analysis](https://openreview.net/forum?id=vgfG8sEVf9) `NeurIPS 2025`

  - 02 Dec 2025, Yufeng Zou, et al.

- [Learning to Factorize Spatio-Temporal Foundation Models](https://openreview.net/forum?id=d4CZoiaXeC) `NeurIPS 2025`

  - 02 Dec 2025, Siru Zhong, et al.

- [Self-Perturbed Anomaly-Aware Graph Dynamics for Multivariate Time-Series Anomaly Detection](https://openreview.net/forum?id=hJJnwcvE2M) `NeurIPS 2025`

  - 02 Dec 2025, Jinyu Cai, et al.

- [Time Series Forecasting via Direct Per-Step Probability Distribution Modeling](https://arxiv.org/abs/2511.23260) `AAAI 2026`

  - 28 Nov 2025, Linghao Kong, et al.

  - [[Official Code - interPDN](https://github.com/leonardokong486/interPDN)]

- [TARFVAE: Efficient One-Step Generative Time Series Forecasting via TARFLOW based VAE](https://arxiv.org/abs/2511.22853) `NeurIPS 2025`

  - 28 Nov 2025, Jiawen Wei, et al.

  - [[Official Code - TARFVAE](https://github.com/Gavine77/TARFVAE)]

- [SimDiff: Simpler Yet Better Diffusion Model for Time Series Point Forecasting](https://arxiv.org/abs/2511.19256) `AAAI 2026`

  - 24 Nov 2025, Hang Ding, et al.

- [Adapformer: Adaptive Channel Management for Multivariate Time Series Forecasting](https://arxiv.org/abs/2511.14632) `Neural Networks 2026`

  - 18 Nov 2025, Yuchen Luo, et al.

- [ReCast: Reliability-aware Codebook Assisted Lightweight Time Series Forecasting](https://arxiv.org/abs/2511.11991) `AAAI 2026`

  - 15 Nov 2025, Xiang Ma, et al.

- [RI-Loss: A Learnable Residual-Informed Loss for Time Series Forecasting](https://arxiv.org/abs/2511.10130) `AAAI 2026`

  - 13 Nov 2025, Jieting Wang, et al.

  - [[Official Code - RI-Loss](https://github.com/shang-xl/RI-Loss)]

- [Beyond MSE: Ordinal Cross-Entropy for Probabilistic Time Series Forecasting](https://arxiv.org/abs/2511.10200) `AAAI 2026`

  - 13 Nov 2025, Jieting Wang, et al.

  - [[Official Code - OCE-TS](https://github.com/Shi-hm/OCE-TS)]

- [MDMLP-EIA: Multi-domain Dynamic MLPs with Energy Invariant Attention for Time Series Forecasting](https://arxiv.org/abs/2511.09924) `AAAI 2026`

  - 13 Nov 2025, Hu Zhang, et al.

  - [[Official Code - MDMLP-EIA](https://github.com/zh1985csuccsu/MDMLP-EIA)]

- [AlphaCast: A Human Wisdom-LLM Intelligence Co-Reasoning Framework for Time Series Forecasting](https://arxiv.org/abs/2511.08947) `CIKM 2026`

  - 12 Nov 2025, Xiaohan Zhang, et al.

  - [[Official Code - AlphaCast](https://github.com/echo01-ai/AlphaCast)]

- [Trend-Aware Multi-Task Learning for Short-Term Energy Forecasting](https://arxiv.org/abs/2511.09789)

  - 12 Nov 2025, Fulong Yao, et al.

- [Moirai 2.0: When Less Is More for Time Series Forecasting](https://arxiv.org/abs/2511.11698)

  - 12 Nov 2025, Chenghao Liu, et al.

  - [[Official Code - uni2ts](https://github.com/SalesforceAIResearch/uni2ts)]

- [EMAformer: Enhancing Transformer through Embedding Armor for Time Series Forecasting](https://arxiv.org/abs/2511.08396) `AAAI 2026`

  - 11 Nov 2025, Zhiwei Zhang, et al.

  - [[Official Code - EMAformer](https://github.com/PlanckChang/EMAformer)]

- [Reasoning on Time-Series for Financial Technical Analysis](https://arxiv.org/abs/2511.08616) `ICLR 2026`

  - 06 Nov 2025, Kelvin J. L. Koa, et al.

  - [[Official Code - VTA](https://github.com/chen-jan/VTA)]

- [LEAF: Large Language Diffusion Model for Time Series Forecasting](https://aclanthology.org/2025.findings-emnlp.58/) `EMNLP 2025 Findings`

  - 04 Nov 2025, Yuhang Pei, et al.

  - [[Official Code - LEAF](https://github.com/YushengZhao/LEAF)]

- [DoFlow: Flow-based Generative Models for Interventional and Counterfactual Forecasting on Time Series](https://arxiv.org/abs/2511.02137) `ICLR 2026`

  - 04 Nov 2025, Dongze Wu, et al.

- [TempoPFN: Synthetic Pre-training of Linear RNNs for Zero-shot Time Series Forecasting](https://arxiv.org/abs/2510.25502) `NeurIPS 2026`

  - 29 Oct 2025, Vladyslav Moroshan, et al.

- [Selective Learning for Deep Time Series Forecasting](https://arxiv.org/abs/2510.25207) `NeurIPS 2025`

  - 29 Oct 2025, Yisong Fu, et al.

  - [[Official Code - selective-learning](https://github.com/GestaltCogTeam/selective-learning)]

- [DistDF: Time-Series Forecasting Needs Joint-Distribution Wasserstein Alignment](https://arxiv.org/abs/2510.24574) `ICLR 2026`

  - 28 Oct 2025, Hao Wang, et al.

  - [[Official Code - DistDF](https://github.com/Master-PLC/DistDF)]

- [Quadratic Direct Forecast for Training Multi-Step Time-Series Forecast Models](https://arxiv.org/abs/2511.00053) `ICLR 2026`

  - 28 Oct 2025, Hao Wang, et al.

  - [[Official Code - QDF](https://github.com/Master-PLC/QDF)]

- [SwiftTS: A Swift Selection Framework for Time Series Pre-trained Models via Multi-task Meta-Learning](https://arxiv.org/abs/2510.23051) `ICLR 2026`

  - 27 Oct 2025, Tengxue Zhang, et al.

- [DBLoss: Decomposition-based Loss Function for Time Series Forecasting](https://arxiv.org/abs/2510.23672) `NeurIPS 2025`

  - 27 Oct 2025, Xiangfei Qiu, et al.

  - [[Official Code - DBLoss](https://github.com/decisionintelligence/DBLoss)]

- [Abstain Mask Retain Core: Time Series Prediction by Adaptive Masking Loss with Representation Consistency](https://arxiv.org/abs/2510.19980) `NeurIPS 2025`

  - 22 Oct 2025, Renzhao Liang, et al.

  - [[Official Code - AMRC](https://github.com/MazelTovy/AMRC)]

- [SEMPO: Lightweight Foundation Models for Time Series Forecasting](https://arxiv.org/abs/2510.19710) `NeurIPS 2025`

  - 22 Oct 2025, Hui He, et al.

  - [[Official Code - SEMPO](https://github.com/mala-lab/SEMPO)]

- [Understanding the Implicit Biases of Design Choices for Time Series Foundation Models](https://arxiv.org/abs/2510.19236) `ICLR 2026`

  - 22 Oct 2025, Annan Yu, et al.

  - [[Official Code - TSFM-Biases](https://github.com/amazon-science/TSFM-Biases)]

- [Online Time Series Forecasting with Theoretical Guarantees](https://arxiv.org/abs/2510.18281) `NeurIPS 2025`

  - 21 Oct 2025, Zijian Li, et al.

- [Chronos-2: From Univariate to Universal Forecasting](https://arxiv.org/abs/2510.15821)

  - 17 Oct 2025, Abdul Fatir Ansari, et al.

  - [[Official Code - chronos-2](https://huggingface.co/amazon/chronos-2)]

- [Tackling Time-Series Forecasting Generalization via Mitigating Concept Drift](https://arxiv.org/abs/2510.14814) `ICLR 2026`

  - 16 Oct 2025, Zhiyuan Zhao, et al.

  - [[Official Code - ShifTS](https://github.com/AdityaLab/ShifTS)]

- [Enhancing Time Series Forecasting through Selective Representation Spaces: A Patch Perspective](https://arxiv.org/abs/2510.14510) `NeurIPS 2025`

  - 16 Oct 2025, Xingjian Wu, et al.

  - [[Official Code - SRSNet](https://github.com/decisionintelligence/SRSNet)]

- [Rethinking Evaluation in the Era of Time Series Foundation Models: (Un)known Information Leakage Challenges](https://arxiv.org/abs/2510.13654)

  - 15 Oct 2025, Marcel Meyer, et al.

- [STAR: Boosting Time Series Foundation Models for Anomaly Detection through State-aware Adapter](https://arxiv.org/abs/2510.16014) `NeurIPS 2026`

  - 15 Oct 2025, Hanyin Cheng, et al.

- [Synthetic Series-Symbol Data Generation for Time Series Foundation Models](https://arxiv.org/abs/2510.08445) `NeurIPS 2025`

  - 09 Oct 2025, Wenxuan Wang, et al.

  - [[Official Code - SymTime](https://github.com/wwhenxuan/SymTime)]

- [StarEmbed: Benchmarking Time Series Foundation Models on Astronomical Observations of Variable Stars](https://arxiv.org/abs/2510.06200) `ICML 2026`

  - 07 Oct 2025, Weijian Li, et al.

- [Invariant Representation Learning for Source-Free Time Series Forecasting with LLM-Centric Proxy Denoising](https://arxiv.org/abs/2510.05589) `ICML 2026`

  - 07 Oct 2025, Kangjia Yan, et al.

  - [[Official Code - TimeID](https://github.com/decisionintelligence/TimeID)]

- [TelecomTS: A Multi-Modal Observability Dataset for Time Series and Language Analysis](https://arxiv.org/abs/2510.06063) `ICML 2026`

  - 07 Oct 2025, Austin Feng, et al.

  - [[Official Code - TelecomTS](https://github.com/Ali-maatouk/TelecomTS)]

- [Test-Time Efficient Pretrained Model Portfolios for Time Series Forecasting](https://arxiv.org/abs/2510.06419) `ICLR 2026`

  - 07 Oct 2025, Mert Kayaalp, et al.

- [Benchmarking M-LTSF: Frequency and Noise-Based Evaluation of Multivariate Long Time Series Forecasting Models](https://arxiv.org/abs/2510.04900)

  - 06 Oct 2025, Nick Janßen, et al.

- [ResCP: Reservoir Conformal Prediction for Time Series Forecasting](https://arxiv.org/abs/2510.05060) `ICLR 2026`

  - 06 Oct 2025, Roberto Neglia, et al.

  - [[Official Code - ResCP](https://github.com/RobertoNeglia/reservoir-conformal-prediction)]

- [How Different from the Past? Spatio-Temporal Time Series Forecasting with Self-Supervised Deviation Learning](https://arxiv.org/abs/2510.04908) `NeurIPS 2025`

  - 06 Oct 2025, Haotian Gao, et al.

  - [[Official Code - ST-SSDL](https://github.com/Jimmy-7664/ST-SSDL)]

- [PhaseFormer: From Patches to Phases for Efficient and Effective Time Series Forecasting](https://arxiv.org/abs/2510.04134) `ICLR 2026`

  - 05 Oct 2025, Yiming Niu, et al.

  - [[Official Code - PhaseFormer_TSL](https://github.com/neumyor/PhaseFormer_TSL)]

- [OpenTSLM: Time-Series Language Models for Reasoning over Multivariate Medical Text- and Time-Series Data](https://arxiv.org/abs/2510.02410) `ICML 2026`

  - 02 Oct 2025, Patrick Langer, et al.

- [Understanding Transformers for Time Series: Rank Structure, Flow-of-ranks, and Compressibility](https://arxiv.org/abs/2510.03358) `ICLR 2026`

  - 02 Oct 2025, Annan Yu, et al.

- [TsLLM: Augmenting LLMs for General Time Series Understanding and Prediction](https://arxiv.org/abs/2510.01111) `ICML 2026`

  - 01 Oct 2025, Felix Parker, et al.

- [TimeEmb: A Lightweight Static-Dynamic Disentanglement Framework for Time Series Forecasting](https://arxiv.org/abs/2510.00461) `NeurIPS 2025`

  - 01 Oct 2025, Mingyuan Xia, et al.

  - [[Official Code - TimeEmb](https://github.com/showmeon/TimeEmb)]

- [fev-bench: A Realistic Benchmark for Time Series Forecasting](https://arxiv.org/abs/2509.26468) `NeurIPS 2026`

  - 30 Sep 2025, Oleksandr Shchur, et al.

- [Kairos: Toward Adaptive and Parameter-Efficient Time Series Foundation Models](https://arxiv.org/abs/2509.25826) `NeurIPS 2026`

  - 30 Sep 2025, Kun Feng, et al.

  - [[Official Code - Kairos](https://github.com/foundation-model-research/Kairos)]

- [ReNF: Rethinking the Design of Neural Long-Term Time Series Forecasters](https://arxiv.org/abs/2509.25914) `ICML 2026`

  - 30 Sep 2025, Yihang Lu, et al.

  - [[Official Code - ReNF](https://github.com/Luoauoa/ReNF)]

- [TimeOmni-1: Incentivizing Complex Reasoning with Time Series in Large Language Models](https://arxiv.org/abs/2509.24803) `ICLR 2026`

  - 29 Sep 2025, Tong Guan, et al.

  - [[Official Code - TimeOmni-1](https://github.com/AntonGuan/TimeOmni-1)]

- [MAESTRO : Adaptive Sparse Attention and Robust Learning for Multimodal Dynamic Time Series](https://arxiv.org/abs/2509.25278) `NeurIPS 2025`

  - 29 Sep 2025, Payal Mohapatra, et al.

- [Characteristic Root Analysis and Regularization for Linear Time Series Forecasting](https://arxiv.org/abs/2509.23597) `ICLR 2026`

  - 28 Sep 2025, Zheng Wang, et al.

  - [[Official Code - RootPurge](https://github.com/Wangzzzzzzzz/RootPurge)]

- [Hermes: A Multi-Scale Spatial-Temporal Hypergraph Network for Stock Time Series Forecasting](https://arxiv.org/abs/2509.23668) `NeurIPS 2026`

  - 28 Sep 2025, Xiangfei Qiu, et al.

- [Beyond Model Ranking: Predictability-Aligned Evaluation for Time Series Forecasting](https://arxiv.org/abs/2509.23074) `ICML 2026`

  - 27 Sep 2025, Wanjin Feng, et al.

  - [[Official Code - TS_Predictability](https://github.com/WanjinVon/TS_Predictability)]

- [ASTGI: Adaptive Spatio-Temporal Graph Interactions for Irregular Multivariate Time Series Forecasting](https://arxiv.org/abs/2509.23313) `ICLR 2026`

  - 27 Sep 2025, Xvyuan Liu, et al.

- [ProtoTS: Learning Hierarchical Prototypes for Explainable Time Series Forecasting](https://arxiv.org/abs/2509.23159) `ICLR 2026`

  - 27 Sep 2025, Ziheng Peng, et al.

  - [[Official Code - ProtoTS](https://github.com/SKURA502/ProtoTS)]

- [Aurora: Towards Universal Generative Multimodal Time Series Forecasting](https://arxiv.org/abs/2509.22295) `ICLR 2026`

  - 26 Sep 2025, Xingjian Wu, et al.

- [SciTS: Scientific Time Series Understanding and Generation with LLMs](https://arxiv.org/abs/2510.03255) `ICLR 2026`

  - 26 Sep 2025, Wen Wu, et al.

- [ChaosNexus: A Foundation Model for ODE-based Chaotic System Forecasting with Hierarchical Multi-scale Awareness](https://arxiv.org/abs/2509.21802) `ICML 2026`

  - 26 Sep 2025, Chang Liu, et al.

  - [[Official Code - ChaosNexus](https://github.com/tsinghua-fib-lab/ChaosNexus)]

- [Numerion: A Multi-Hypercomplex Model for Time Series Forecasting](https://arxiv.org/abs/2510.03251) `ICLR 2026`

  - 26 Sep 2025, Hanzhong Cao, et al.

- [Towards Foundation Models for Zero-Shot Time Series Anomaly Detection: Leveraging Synthetic Data and Relative Context Discrepancy](https://arxiv.org/abs/2509.21190) `ICML 2026`

  - 25 Sep 2025, Tian Lan, et al.

  - [[Official Code - Time-RCD](https://github.com/thu-sail-lab/Time-RCD)]

- [Conditionally Whitened Generative Models for Probabilistic Time Series Forecasting](https://arxiv.org/abs/2509.20928) `ICLR 2026`

  - 25 Sep 2025, Yanfeng Yang, et al.

- [Why Attention Fails: The Degeneration of Transformers into MLPs in Time Series Forecasting](https://arxiv.org/abs/2509.20942)

  - 25 Sep 2025, Zida Liang, et al.

  - [[Official Code - TST-Degeneration](https://github.com/Greek-Guardian/TST-Degeneration)]

- [From Samples to Scenarios: A New Paradigm for Probabilistic Forecasting](https://arxiv.org/abs/2509.19975) `ICLR 2026`

  - 24 Sep 2025, Xilin Dai, et al.

  - [[Official Code - TimePrism](https://github.com/Fifthky/TimePrism)]

- [Super-Linear: A Lightweight Pretrained Mixture of Linear Experts for Time Series Forecasting](https://arxiv.org/abs/2509.15105) `TMLR 2026`

  - 18