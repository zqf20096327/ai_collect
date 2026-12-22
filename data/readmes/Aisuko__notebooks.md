# Overview

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="images/banner-dark.svg">
    <img src="images/banner-light.svg" width="100%" alt="Notebooks: GenAI on consumer-grade and free GPUs">
  </picture>
</p>

<p align="center">
  <a href="https://www.kaggle.com/aisuko/code"><img src="https://img.shields.io/badge/run_on-Kaggle-1F55B5?style=flat-square" alt="run on"></a>
  <a href="https://wandb.ai/causal_language_trainer?shareProfileType=copy"><img src="https://img.shields.io/badge/metrics-wandb.ai-BE1870?style=flat-square" alt="metrics"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-Apache_2.0-46587A?style=flat-square" alt="license"></a>
</p>

<p align="center">
  <a href="#topics">Topics</a> · <a href="#maps">Maps</a> · <a href="#fine-tuning-metrics">Metrics</a> · <a href="https://github.com/Aisuko/generative-ai">PyTorch fundamentals</a>
</p>

---

Notebooks for getting familiar with the LLM tool ecosystem and quantization, with the aim of doing GenAI research with deep neural networks on consumer-grade hardware. All of them have been run to completion on [Kaggle](https://www.kaggle.com/aisuko/code) free GPUs (single P100 or dual T4), or on CPU.

> [!NOTE]
> GitHub may not preview large notebooks such as [Topic Modeling with BERTopic](nlp/sentence-similarity/clustering/topic-modeling-with-bertopic.ipynb) in full. Open them on Kaggle using the link in the notebook's title.

## Topics

312 notebooks. Pick a folder:

| Topic | # | Topic | # | Topic | # |
|---|--:|---|--:|---|--:|
| [NLP](nlp) | 89 | [PyTorch](pytorch) | 53 | [Visualisation and statistics](visualization-statistic) | 37 |
| [Computer vision](computer-vision) | 36 | [Transformer](transformer) | 25 | [Reinforcement learning](reinforcement-learning) | 14 |
| [Evaluating](evaluating) | 11 | [Multimodal](multimodal) | 10 | [Quantization](quantization) | 10 |
| [Audio](audio) | 6 | [Competition](competition) | 5 | [Data science](data_science) | 4 |
| [Probability](probability) | 2 | [APIs](apis) | 1 | [Linear regression](linear-regression) | 1 |
| [Machine unlearning](m-unlearn) | 1 | [Other](notebooks) | 1 | [Self-supervised learning](self-supervised-learning) | 1 |
| [Supervised learning](supervised_learning) | 1 | [Tokenizer](tokenizer) | 1 | [Traditional ML](traditional-ml) | 1 |

Single notebooks: [Implement neural net with tanh layer](implement-neural-net-with-tanh-layer.ipynb) · [Mimi iii time series data preprocessing](mimi-iii-time-series-data-preprocessing.ipynb)

## Maps

<details>
<summary><b>The field of AI in layers</b></summary>
<br>

<img src="images/The%20Field%20of%20AI%20in%20Layers.svg" width="100%" alt="The field of AI in layers">

</details>

<details>
<summary><b>ML tasks covered</b></summary>
<br>

<img src="images/ML%20Tasks.svg" width="100%" alt="ML tasks">

</details>

<details>
<summary><b>LLMs used</b></summary>
<br>

<img src="images/LLMs%20ecosystems-Transformers%20Architecture.svg" width="100%" alt="LLM ecosystem: models">

</details>

<details>
<summary><b>LLM tools used</b></summary>
<br>

<img src="images/LLMs%20ecosystems-LLMs%20ecosystems.svg" width="100%" alt="LLM ecosystem: tools">

</details>

<details>
<summary><b>Quantization techniques</b></summary>
<br>

<img src="images/Quantization.svg" width="100%" alt="Quantization techniques">

</details>

<details>
<summary><b>Concepts from papers</b></summary>
<br>

<img src="images/LLMs%20ecosystems-Concepts%20From%20Papers.svg" width="100%" alt="Concepts from papers">

</details>

## Fine-tuning metrics

Fine-tuning here runs on limited compute, mostly with too few `num_train_epochs`, so the scores are not the best. The process is the same as a normal fine-tuning run. Training, evaluation and system power metrics are on [wandb.ai](https://wandb.ai/causal_language_trainer?shareProfileType=copy).

<details>
<summary><b>Example dashboard</b></summary>
<br>

<img src="images/The%20metrics%20of%20fine-tuning.png" width="100%" alt="Fine-tuning metrics">

</details>

## License

Licensed under the Apache License, Version 2.0. See [LICENSE](LICENSE).

## Credits

Many notebooks are based on articles from Medium, TheNewStack, Hugging Face and other open-source projects. Thanks for the great work.
