<p align="center">
  <img src="assets/banner.svg" alt="Awesome Enterprise Machine Learning Platform Banner" width="100%"/>
</p>

<p align="center">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <a href="https://github.com/ishandutta2007/Awesome-Enterprise-Machine-Learning-Platform/stargazers"><img src="https://img.shields.io/github/stars/ishandutta2007/Awesome-Enterprise-Machine-Learning-Platform?style=flat-square" alt="GitHub_Stars"/></a>
  <a href="https://github.com/ishandutta2007/Awesome-Enterprise-Machine-Learning-Platform/network/members"><img src="https://img.shields.io/github/forks/ishandutta2007/Awesome-Enterprise-Machine-Learning-Platform?style=flat-square" alt="GitHub Forks"/></a>
  <a href="https://github.com/ishandutta2007/Awesome-Enterprise-Machine-Learning-Platform/pulls"><img src="https://img.shields.io/badge/PRs-welcome-brightgreen.svg?style=flat-square" alt="PRs Welcome"/></a>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

# 🚀 Awesome Enterprise Machine Learning Platform

> **Curated Directory of Enterprise MLOps Platforms, SaaS AI Suites & Open-Source Machine Learning Infrastructure**  
> *Focused on End-to-End MLOps, Experiment Tracking & Model Registries, Distributed Training, Hyperparameter Optimization, Feature Stores, AutoML & Production Model Serving*  
> **Last updated: December 2026**

This repository tracks the leading **SaaS/commercial platforms** and **open-source projects** for **Enterprise Machine Learning Platforms** and **MLOps**. These end-to-end systems orchestrate the complete machine learning lifecycle—spanning reproducible feature engineering and online/offline feature stores, distributed GPU/CPU training pipelines, experiment tracking and model versioning, AutoML, scalable low-latency model inference serving, and continuous production drift monitoring.

---

## 📑 Table of Contents

- [📊 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)
- [☁️ SaaS / Hosted Platforms](#️-saas--hosted-platforms)
- [🛠️ Open-Source GitHub Projects](#️-open-source-github-projects)
- [⭐ Star History](#-star-history)
- [🤝 How to Contribute](#-how-to-contribute)
- [⚠️ Disclaimer](#️-disclaimer)

---

## 📊 Sector Overview & Market Dynamics

- **Estimated Market Size:** The global Enterprise Machine Learning Platform and MLOps market is valued at roughly **$4.0B–$5.8B in 2025–2026**, growing at a **~38%–40% CAGR** as organizations move AI/GenAI pilots into governed production.
- **Market Structure:** The ecosystem is **fragmented at the point-tool layer** (hundreds of specialized open-source and niche vendors for tracking, feature stores, and serving) but **consolidating at the enterprise platform layer** around hyperscalers (AWS, Google Cloud, Azure) and unified AI/data platforms (Databricks, Dataiku, DataRobot).

---

## ☁️ SaaS / Hosted Platforms

*Sorted by Company Size (Revenue / Valuation, descending).*

| Platform | Description | Company Size (Revenue / Valuation) | Starting Pricing | Free Tier / Trial Limits |
| --- | --- | --- | --- | --- |
| **[Amazon SageMaker](https://amazon.com)** | Comprehensive AWS cloud machine learning platform offering SageMaker Studio IDEs, Feature Store, HyperPod distributed training clusters, Pipelines CI/CD, and multi-model endpoints. | **~$100B+ AWS annual run-rate** (Amazon ~$2T+ market cap) | Starts at **~$0.05/hr** (`ml.t3.medium` Studio), **~$0.23/hr** (`ml.m5.xlarge` training/inference), and **~$0.74/hr** (`ml.g4dn.xlarge` GPU) | **2-Month Free Trial:** 250 hrs/mo Studio (`ml.t3.medium`), 50 hrs/mo training (`ml.m4/m5.xlarge`), 125 hrs/mo inference, 150,000 sec/mo serverless inference, 160 hrs/mo Canvas. |
| **[Google Cloud Vertex AI](https://google.com)** | Unified enterprise AI and ML platform combining custom model training, Vertex AI Pipelines (Kubeflow-compatible), Feature Store, Model Registry, AutoML, and Model Garden. | **~$45B+ Google Cloud annual run-rate** (Alphabet ~$2T+ market cap) | Starts at **~$0.08/hr** (CPU Workbench) and **~$0.75+/hr** (deployed endpoint node-hour); GenAI billed per 1M tokens | **90-Day Free Trial:** **$300 in free credits** for new GCP accounts (no permanent always-free tier for Vertex AI endpoints/training). |
| **[Databricks Machine Learning & Mosaic AI](https://databricks.com)** | Unified lakehouse ML and GenAI platform integrating managed MLflow, Unity Catalog Model Registry, Feature Store, AutoML, distributed GPU training, and serverless model serving. | **~$236B valuation** ($8B+ revenue run-rate) | Starts at **$0.07 / DBU** (Model Serving), **$0.15 / DBU** (Jobs), and **$0.40 / DBU** (All-Purpose Compute) + cloud VM costs | **Free Edition (Forever):** Serverless compute only, 1 SQL warehouse, max 5 concurrent jobs, no GPUs.<br>**Free Trial:** 14 days (capped at 50 DBUs/hr). |
| **[Dataiku](https://dataiku.com)** | Collaborative Everyday AI and data science platform uniting visual and code-first data preparation, AutoML, MLOps governance, and model monitoring for technical and business teams. | **~$3.7B valuation** ($350M+ ARR) | Estimated starting at **~$4,000/month** (~$50,000+/year) for commercial deployments (~$100–$5,000+/user/year) | **Free Edition (Forever):** Local desktop/self-hosted for 1 user (no enterprise automation/governance).<br>**Cloud Free Trial:** 14 days (up to 5 users, 4 CPUs / 32 GiB). |
| **[DataRobot](https://datarobot.com)** | Enterprise AI lifecycle platform renowned for automated machine learning (AutoML), time-series forecasting, MLOps deployment governance, and automated drift/bias detection. | **~$6.3B peak valuation** (~$100M–$225M+ est. ARR) | Annual enterprise contracts (custom quote; typically **~$50,000+/year** depending on deployment & compute) | **Free Trial:** 30-day hosted trial with strict caps on model calls and processing compute (no permanent free tier). |
| **[H2O.ai (H2O Driverless AI & H2O AI Cloud)](https://h2o.ai)** | Enterprise AI and AutoML platform delivering automated feature engineering, interpretable machine learning, low-latency MOJO model scoring, and enterprise GenAI apps. | **~$1.7B valuation** (~$72M–$75M est. revenue) | Capacity-based annual enterprise bundles (custom quote; historically starting upwards of **~$250,000/year** for multi-GPU bundles) | **Evaluation Trial:** 21–30 day free evaluation license for Driverless AI (Puddle sandbox: 256 GiB storage, auto-shutdown after 30m–4h idle).<br>**Open-Source H2O-3:** Free forever. |
| **[Weights & Biases (W&B)](https://wandb.ai)** | Industry-standard developer-first MLOps platform offering experiment tracking, Sweeps hyperparameter tuning, Artifacts dataset/model versioning, and Weave AI evaluations. | **~$1.7B acquisition** by CoreWeave ($1.25B prior valuation) | **Pro Plan:** Starts at **$60/month** (up to 10 seats, 100 GB storage, 1.5 GB/mo Weave ingestion) | **Free Tier (Forever):** Up to 5 model seats, 5 GB total storage (30-day rolling avg), 1 GB/mo Weave data ingestion (Academic: 100 seats, 200 GB). |
| **[Domino Data Lab](https://domino.ai)** | Enterprise MLOps and collaborative research platform providing reproducible cloud workspaces, hybrid multi-cloud GPU orchestration, model governance, and regulated-industry audit trails. | **~$417M–$583M est. valuation** (~$43M–$83M est. ARR) | Role-based annual enterprise subscription (custom quote; Domino Cloud / Premium / Enterprise tiers) | **No self-serve free tier or free trial**; requires a guided sales demo or Proof of Concept (PoC). |
| **[Comet ML](https://comet.com)** | Enterprise ML experimentation and model management platform enabling teams to track code, hyperparameters, metrics, model registries, and production drift across frameworks. | **~$15M–$31M est. annual revenue** (private) | **Pro Plan:** Starts at **$19/month** (up to $39/mo depending on team/MLOps package) | **Free Tier (Forever):** 1 user for MLOps experiment tracking (fair-use data); Opik LLM Cloud free for up to 10 users, 25,000 spans/mo, 60-day retention. |
| **[Valohai](https://valohai.com)** | Cloud-agnostic MLOps automation platform orchestrating containerized ML pipelines, version-controlled data/model lineage, and multi-cloud GPU execution without boilerplate SDKs. | **~$2.5M total funding** (boutique scale) | Starts at **~$350/user/month** (unlimited projects, experiments, pipelines, and deployments; cloud compute billed separately) | **Free Trial:** 14-day free trial with full feature access (no permanent free tier). |

---

## 🛠️ Open-Source GitHub Projects

*Sorted by GitHub_Stars (descending).*

- **[PyTorch (`pytorch/pytorch`)](https://github.com/pytorch/pytorch)** <a href="https://github.com/pytorch/pytorch/stargazers"><img src="https://img.shields.io/github/stars/pytorch/pytorch?style=social&color=white" alt="PyTorch Stars"/></a>  
  Foundational open-source deep learning framework enabling dynamic computation graphs, distributed GPU training, and production deployment via TorchServe and ExecuTorch.

- **[scikit-learn (`scikit-learn/scikit-learn`)](https://github.com/scikit-learn/scikit-learn)** <a href="https://github.com/scikit-learn/scikit-learn/stargazers"><img src="https://img.shields.io/github/stars/scikit-learn/scikit-learn?style=social&color=white" alt="scikit-learn Stars"/></a>  
  Core open-source Python machine learning library powering classical tabular modeling, preprocessing pipelines, and model evaluation across enterprises worldwide.

- **[Ray (`ray-project/ray`)](https://github.com/ray-project/ray)** <a href="https://github.com/ray-project/ray/stargazers"><img src="https://img.shields.io/github/stars/ray-project/ray?style=social&color=white" alt="Ray Stars"/></a>  
  Leading open-source unified compute engine for scaling Python and AI workloads across clusters—powering distributed data processing (`Ray Data`), `Ray Train`, `Ray Tune`, and `Ray Serve`.

- **[DeepSpeed (`microsoft/DeepSpeed`)](https://github.com/microsoft/DeepSpeed)** <a href="https://github.com/microsoft/DeepSpeed/stargazers"><img src="https://img.shields.io/github/stars/microsoft/DeepSpeed?style=social&color=white" alt="DeepSpeed Stars"/></a>  
  Deep learning optimization library enabling ZeRO memory partitioning, mixed precision, and multi-node GPU scaling for massive foundation models.

- **[MLflow (`mlflow/mlflow`)](https://github.com/mlflow/mlflow)** <a href="https://github.com/mlflow/mlflow/stargazers"><img src="https://img.shields.io/github/stars/mlflow/mlflow?style=social&color=white" alt="MLflow Stars"/></a>  
  Flagship open-source MLOps lifecycle platform providing experiment tracking, centralized Model Registry, standardized MLproject packaging, model evaluation, and REST/Docker serving.

- **[Label Studio (`HumanSignal/label-studio`)](https://github.com/HumanSignal/label-studio)** <a href="https://github.com/HumanSignal/label-studio/stargazers"><img src="https://img.shields.io/github/stars/HumanSignal/label-studio?style=social&color=white" alt="Label Studio Stars"/></a>  
  Versatile open-source data labeling and annotation platform supporting computer vision, NLP, audio, time-series, and RLHF datasets with ML-assisted pre-labeling.

- **[DVC (`iterative/dvc`)](https://github.com/iterative/dvc)** <a href="https://github.com/iterative/dvc/stargazers"><img src="https://img.shields.io/github/stars/iterative/dvc?style=social&color=white" alt="DVC Stars"/></a>  
  Open-source Git-native data and model versioning system storing large datasets and model weights in S3/GCS/MinIO while keeping lightweight metadata pointers in Git.

- **[Kubeflow (`kubeflow/kubeflow`)](https://github.com/kubeflow/kubeflow)** <a href="https://github.com/kubeflow/kubeflow/stargazers"><img src="https://img.shields.io/github/stars/kubeflow/kubeflow?style=social&color=white" alt="Kubeflow Stars"/></a>  
  CNCF open-source Cloud-Native AI/ML platform on Kubernetes delivering multi-user Jupyter/VS Code workspaces, Kubeflow Pipelines, distributed training operators, and Katib hyperparameter tuning.

- **[Optuna (`optuna/optuna`)](https://github.com/optuna/optuna)** <a href="https://github.com/optuna/optuna/stargazers"><img src="https://img.shields.io/github/stars/optuna/optuna?style=social&color=white" alt="Optuna Stars"/></a>  
  Modern, define-by-run open-source hyperparameter optimization framework written in Python featuring Tree-structured Parzen Estimators (TPE), pruning, and parallel distributed trials.

- **[NVIDIA Triton Inference Server (`triton-inference-server/server`)](https://github.com/triton-inference-server/server)** <a href="https://github.com/triton-inference-server/server/stargazers"><img src="https://img.shields.io/github/stars/triton-inference-server/server?style=social&color=white" alt="Triton Stars"/></a>  
  Enterprise-grade open-source multi-framework inference server supporting TensorRT, PyTorch, ONNX Runtime, OpenVINO, XGBoost, and Python backends with dynamic batching and concurrent GPU execution.

- **[AutoGluon (`autogluon/autogluon`)](https://github.com/autogluon/autogluon)** <a href="https://github.com/autogluon/autogluon/stargazers"><img src="https://img.shields.io/github/stars/autogluon/autogluon?style=social&color=white" alt="AutoGluon Stars"/></a>  
  State-of-the-art open-source AutoML library from AWS automating multi-layer ensembling and hyperparameter tuning across tabular, time-series, text, and multimodal datasets.

- **[Metaflow (`Netflix/metaflow`)](https://github.com/Netflix/metaflow)** <a href="https://github.com/Netflix/metaflow/stargazers"><img src="https://img.shields.io/github/stars/Netflix/metaflow?style=social&color=white" alt="Metaflow Stars"/></a>  
  Human-centric open-source ML infrastructure framework originally built at Netflix enabling data scientists to prototype locally and scale Python/GPU pipelines seamlessly on Kubernetes and AWS.

- **[BentoML (`bentoml/BentoML`)](https://github.com/bentoml/BentoML)** <a href="https://github.com/bentoml/BentoML/stargazers"><img src="https://img.shields.io/github/stars/bentoml/BentoML?style=social&color=white" alt="BentoML Stars"/></a>  
  Developer-friendly open-source model serving framework allowing ML engineers to package models, custom pre/post-processing pipelines, and adaptive batching into production OCI containers.

- **[Evidently AI (`evidentlyai/evidently`)](https://github.com/evidentlyai/evidently)** <a href="https://github.com/evidentlyai/evidently/stargazers"><img src="https://img.shields.io/github/stars/evidentlyai/evidently?style=social&color=white" alt="Evidently Stars"/></a>  
  Leading open-source ML and LLM observability library evaluating data drift, target drift, model decay, and prediction quality with interactive dashboards and Prometheus/Grafana integration.

- **[Flyte (`flyteorg/flyte`)](https://github.com/flyteorg/flyte)** <a href="https://github.com/flyteorg/flyte/stargazers"><img src="https://img.shields.io/github/stars/flyteorg/flyte?style=social&color=white" alt="Flyte Stars"/></a>  
  Linux Foundation AI & Data open-source, strongly typed workflow and ML orchestration platform on Kubernetes featuring immutable data lineage, caching, and dynamic scaling.

- **[H2O-3 (`h2oai/h2o-3`)](https://github.com/h2oai/h2o-3)** <a href="https://github.com/h2oai/h2o-3/stargazers"><img src="https://img.shields.io/github/stars/h2oai/h2o-3?style=social&color=white" alt="H2O-3 Stars"/></a>  
  Mature open-source distributed in-memory machine learning platform supporting gradient boosted trees, GLMs, deep learning, and AutoML.

- **[Feast (`feast-dev/feast`)](https://github.com/feast-dev/feast)** <a href="https://github.com/feast-dev/feast/stargazers"><img src="https://img.shields.io/github/stars/feast-dev/feast?style=social&color=white" alt="Feast Stars"/></a>  
  Industry-standard open-source Feature Store for machine learning managing and serving consistent historical offline features and low-latency online features without training-serving skew.

- **[ClearML (`clearml/clearml`)](https://github.com/clearml/clearml)** <a href="https://github.com/clearml/clearml/stargazers"><img src="https://img.shields.io/github/stars/clearml/clearml?style=social&color=white" alt="ClearML Stars"/></a>  
  All-in-one open-source MLOps suite uniting automated experiment tracking, data versioning, remote agent orchestration, pipeline automation, and model serving.

- **[KServe (`kserve/kserve`)](https://github.com/kserve/kserve)** <a href="https://github.com/kserve/kserve/stargazers"><img src="https://img.shields.io/github/stars/kserve/kserve?style=social&color=white" alt="KServe Stars"/></a>  
  CNCF standard open-source model inference platform on Kubernetes supporting serverless scale-to-zero autoscaling, canary rollouts, explainability, and vLLM/Triton/PyTorch/ONNX runtimes.

- **[Aim (`aimhubio/aim`)](https://github.com/aimhubio/aim)** <a href="https://github.com/aimhubio/aim/stargazers"><img src="https://img.shields.io/github/stars/aimhubio/aim?style=social&color=white" alt="Aim Stars"/></a>  
  Fast, self-hosted open-source AI experiment tracker engineered to log, query, and compare thousands of hyperparameter runs, loss curves, and system metrics with a rich explorer UI.

- **[ZenML (`zenml-io/zenml`)](https://github.com/zenml-io/zenml)** <a href="https://github.com/zenml-io/zenml/stargazers"><img src="https://img.shields.io/github/stars/zenml-io/zenml?style=social&color=white" alt="ZenML Stars"/></a>  
  Extensible open-source MLOps framework standardizing portable, reproducible ML and LLMOps pipelines across local laptops, Airflow, Kubeflow, Kubernetes, and cloud registries.

- **[FLAML (`microsoft/FLAML`)](https://github.com/microsoft/FLAML)** <a href="https://github.com/microsoft/FLAML/stargazers"><img src="https://img.shields.io/github/stars/microsoft/FLAML?style=social&color=white" alt="FLAML Stars"/></a>  
  Fast and lightweight open-source AutoML library from Microsoft for low-cost hyperparameter tuning and model selection.

---

## ⭐ Star History

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Enterprise-Machine-Learning-Platform&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Enterprise-Machine-Learning-Platform&type=date&legend=top-left)

---

## 💖 Support

Thank you for exploring **Awesome Enterprise Machine Learning Platform**! If you find this directory helpful, please consider:

- ⭐ **Starring** the repository
- 🍴 **Forking** and contributing updates via Pull Requests
- 📢 **Sharing** it with your team and the MLOps community
- ☕ **Buying a coffee / Sponsoring** on the [GitHub Sponsor Dashboard](https://github.com/sponsors/ishandutta2007)

---

## 🤝 How to Contribute

Contributions are welcome! Open a Pull Request to add or update entries. Keep descriptions factual, include official links, and follow the existing formatting.

## ⚠️ Disclaimer

Pricing, free tier limits, valuations, and GitHub Stars_Counts are point-in-time estimates as of December 2026 and may change. Always verify current terms on each vendor's official website.
