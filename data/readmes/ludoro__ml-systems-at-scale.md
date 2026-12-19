# Machine Learning Systems at Scale — Free Books, Study Roadmap & Framework

[![Newsletter](https://img.shields.io/badge/Newsletter-13k%2B%20ML%20Engineers-orange?logo=substack)](https://machinelearningatscale.substack.com)
[![Website](https://img.shields.io/badge/Read%20Online-100%25%20Free-blue)](https://www.machinelearningatscale.com/)
[![License](https://img.shields.io/badge/License-CC%20BY%204.0-lightgrey)](LICENSE)

Five **100% free online books**, an **ML System Design Framework (with PDF)**, 87 production engineering guides, and an L4 → L5+ Senior ML Engineer career roadmap—written by [Ludovico Bessi](https://www.linkedin.com/in/ludovico-bessi/) (Senior Machine Learning Engineer at Google in Zurich).

> **No paywall, no signup required to read.** New chapters, big-tech architecture teardowns, and ML career essays go out weekly in the free [Machine Learning at Scale newsletter on Substack](https://machinelearningatscale.substack.com/subscribe).

---

## Contents

- [Free Online Books](#free-online-books)
  - [1. Recommendation Systems at Scale (21 Chapters)](#1-recommendation-systems-at-scale-21-chapters)
  - [2. LLM Inference at Scale (12 Chapters)](#2-llm-inference-at-scale-12-chapters)
  - [3. RAG Systems at Scale (14 Chapters)](#3-rag-systems-at-scale-14-chapters)
  - [4. Ads Systems at Scale](#4-ads-systems-at-scale)
  - [5. Search in the AI Era (4 Chapters)](#5-search-in-the-ai-era-4-chapters)
- [ML System Design Framework & Free PDF](#ml-system-design-framework--free-pdf)
- [Growing from Mid-Level (L4) to Senior (L5+) ML Engineer](#growing-from-mid-level-l4-to-senior-l5-ml-engineer)
- [Top Industry Case Studies & Design Patterns](#top-industry-case-studies--design-patterns)
- [Resource Comparisons](#resource-comparisons)
- [ML Jobs in Zurich](#ml-jobs-in-zurich)

---

## Free Online Books

### 1. [Recommendation Systems at Scale](https://www.machinelearningatscale.com/recommendation-systems-at-scale/) (21 Chapters)
A production-focused book on how large-scale recommenders work at YouTube, Meta, TikTok, Pinterest, and LinkedIn:
- **Foundations:** [Introduction](https://www.machinelearningatscale.com/recommendation-systems-at-scale/introduction/), [Multi-Stage Funnel Architecture](https://www.machinelearningatscale.com/recommendation-systems-at-scale/multi-stage-funnel-architecture/), [Metrics That Matter](https://www.machinelearningatscale.com/recommendation-systems-at-scale/metrics-that-matter/), [Offline vs. Online Evaluation](https://www.machinelearningatscale.com/recommendation-systems-at-scale/offline-vs-online-evaluation/), [Failure Modes](https://www.machinelearningatscale.com/recommendation-systems-at-scale/failure-modes/)
- **Candidate Generation:** [Two-Tower Models](https://www.machinelearningatscale.com/recommendation-systems-at-scale/two-tower-models/), [Approximate Nearest Neighbor Search](https://www.machinelearningatscale.com/recommendation-systems-at-scale/approximate-nearest-neighbor-search/), [Multiple Retrieval Paths & Blending](https://www.machinelearningatscale.com/recommendation-systems-at-scale/multiple-retrieval-paths-blending/), [Candidate Generation in the Wild](https://www.machinelearningatscale.com/recommendation-systems-at-scale/candidate-generation-wild/)
- **Ranking:** [Deep Ranking Models](https://www.machinelearningatscale.com/recommendation-systems-at-scale/deep-ranking-models/), [User Behavior Modeling](https://www.machinelearningatscale.com/recommendation-systems-at-scale/user-behavior-modeling/), [Feature Interactions & Engineering](https://www.machinelearningatscale.com/recommendation-systems-at-scale/feature-interactions-engineering/), [Multi-Objective Optimization](https://www.machinelearningatscale.com/recommendation-systems-at-scale/multi-objective-optimization/), [Bias & Debiasing](https://www.machinelearningatscale.com/recommendation-systems-at-scale/bias-debiasing/)
- **Generative & Production:** [Sequential Generative Recommenders (HSTU)](https://www.machinelearningatscale.com/recommendation-systems-at-scale/sequential-generative-recommenders/), [LLM-Based Recommendations](https://www.machinelearningatscale.com/recommendation-systems-at-scale/llm-based-recommendations/), [Foundation Models](https://www.machinelearningatscale.com/recommendation-systems-at-scale/foundation-models-recommendations/), [Training at Scale](https://www.machinelearningatscale.com/recommendation-systems-at-scale/training-at-scale/), [Feedback Loops](https://www.machinelearningatscale.com/recommendation-systems-at-scale/feedback-loops-data-flywheel/), [Re-ranking & Business Logic](https://www.machinelearningatscale.com/recommendation-systems-at-scale/reranking-business-logic/), [Industry Case Studies](https://www.machinelearningatscale.com/recommendation-systems-at-scale/case-studies-industry/)

### 2. [LLM Inference at Scale](https://www.machinelearningatscale.com/llm-inference-at-scale/) (12 Chapters)
Serving large language models fast and cheaply in production:
- [Introduction](https://www.machinelearningatscale.com/llm-inference-at-scale/introduction/) · [LLM Architecture](https://www.machinelearningatscale.com/llm-inference-at-scale/llm-architecture/) · [Training vs. Inference Challenges](https://www.machinelearningatscale.com/llm-inference-at-scale/training-vs-inference-challenges/)
- [Distributed Training](https://www.machinelearningatscale.com/llm-inference-at-scale/training-distributed-training/) · [KV Cache Basics](https://www.machinelearningatscale.com/llm-inference-at-scale/inference-kv-cache-basics/) · [Attention Optimizations (FlashAttention, GQA, MLA)](https://www.machinelearningatscale.com/llm-inference-at-scale/inference-attention-optimizations/)
- [Decoding Strategies (Speculative Decoding)](https://www.machinelearningatscale.com/llm-inference-at-scale/inference-decoding-strategies/) · [Memory Optimizations & Quantization](https://www.machinelearningatscale.com/llm-inference-at-scale/inference-memory-optimizations/) · [Computation Reduction](https://www.machinelearningatscale.com/llm-inference-at-scale/inference-computation-reduction/) · [Continuous Batching](https://www.machinelearningatscale.com/llm-inference-at-scale/inference-batching-techniques/)

### 3. [RAG Systems at Scale](https://www.machinelearningatscale.com/rag-systems-at-scale/) (14 Chapters)
Production retrieval-augmented generation beyond toy demos:
- [Introduction](https://www.machinelearningatscale.com/rag-systems-at-scale/introduction/) · [Failure Modes](https://www.machinelearningatscale.com/rag-systems-at-scale/failure-modes/) · [End-to-End Design](https://www.machinelearningatscale.com/rag-systems-at-scale/end-to-end-design/)
- [Retrieval Algorithms](https://www.machinelearningatscale.com/rag-systems-at-scale/retrieval-algorithms/) · [Compression (PQ, SQ, BQ)](https://www.machinelearningatscale.com/rag-systems-at-scale/compression-algorithms/) · [Vector Retrieval in the Wild](https://www.machinelearningatscale.com/rag-systems-at-scale/vector-retrieval-wild/)
- [Indexing & Chunking](https://www.machinelearningatscale.com/rag-systems-at-scale/indexing-data-preparation/) · [Pre-Retrieval](https://www.machinelearningatscale.com/rag-systems-at-scale/pre-retrieval-techniques/) · [Retrieval & Post-Retrieval (Hybrid, ColBERT, Reranking)](https://www.machinelearningatscale.com/rag-systems-at-scale/post-retrieval-optimization/) · [Advanced Architectures (GraphRAG, Agentic RAG)](https://www.machinelearningatscale.com/rag-systems-at-scale/advanced-architectures/) · [Evaluation (RAGAS)](https://www.machinelearningatscale.com/rag-systems-at-scale/evaluation/)

### 4. [Ads Systems at Scale](https://www.machinelearningatscale.com/ads-systems-at-scale/)
End-to-end machine learning behind online advertising:
- [System Architecture](https://www.machinelearningatscale.com/ads-systems-at-scale/system-architecture/) · [Candidate Retrieval](https://www.machinelearningatscale.com/ads-systems-at-scale/candidate-retrieval/) · [Filtering](https://www.machinelearningatscale.com/ads-systems-at-scale/filtering/) · [CTR/CVR Prediction & Calibration](https://www.machinelearningatscale.com/ads-systems-at-scale/prediction-models/)
- [Ranking & Scoring](https://www.machinelearningatscale.com/ads-systems-at-scale/ranking-scoring/) · [Auction Mechanisms](https://www.machinelearningatscale.com/ads-systems-at-scale/auction-mechanisms/) · [Budget Pacing](https://www.machinelearningatscale.com/ads-systems-at-scale/budget-pacing/) · [Frequency Capping](https://www.machinelearningatscale.com/ads-systems-at-scale/frequency-capping/) · [Fraud Detection](https://www.machinelearningatscale.com/ads-systems-at-scale/fraud-detection/)

### 5. [Search in the AI Era](https://www.machinelearningatscale.com/search-in-the-ai-era/) (4 Chapters)
- [Introduction](https://www.machinelearningatscale.com/search-in-the-ai-era/introduction/) · [Search Infrastructure](https://www.machinelearningatscale.com/search-in-the-ai-era/search-infrastructure/) · [Neural Retrieval & Ranking](https://www.machinelearningatscale.com/search-in-the-ai-era/neural-retrieval-ranking/) · [Industry Case Studies](https://www.machinelearningatscale.com/search-in-the-ai-era/case-studies/)

---

## ML System Design Framework & Free PDF

Use this repeatable 6-step framework for ML system design interviews and real production design docs:

1. **Clarify Requirements & Constraints** — business objective, scale (QPS, corpus size), p99 latency budget, freshness, cost ceiling.
2. **Problem Framing & Metrics** — ML task formulation, offline metrics (Recall@K, AUC, Calibration, NDCG), online metrics & guardrails.
3. **Data, Labeling & Feature Store** — implicit/explicit labels, delayed feedback, debiasing, point-in-time joins, online/offline feature parity.
4. **Multi-Stage Modeling Funnel** — strong baseline → retrieval (two-tower + ANN) → deep ranking (multi-task) → re-ranking & business logic.
5. **Serving Infrastructure & Fallbacks** — precomputed vs. online embeddings, caching, quantization/batching, timeout fallbacks.
6. **Evaluation, Monitoring & Feedback Loops** — shadow → canary → A/B test, feature/prediction drift alerts, retraining triggers.

- **Read online:** [ML System Design Framework Guide](https://www.machinelearningatscale.com/ml-system-design-framework/)
- **Download PDF directly:** [`ml_framework.pdf`](./ml_framework.pdf)

---

## Growing from Mid-Level (L4) to Senior (L5+) ML Engineer

- [How to Get Promoted from L4 to L5 ML Engineer (Scope & Promo Playbook)](https://www.machinelearningatscale.com/l4-to-l5-ml-engineer/)
- [How to Become a Senior ML Engineer: The Full Roadmap](https://www.machinelearningatscale.com/blog/how-to-become-senior-ml-engineer/)
- [Transitioning from SWE to ML Engineer](https://www.machinelearningatscale.com/blog/ml-career-transition-from-swe/)
- [ML Engineer Compensation Guide](https://www.machinelearningatscale.com/blog/ml-engineer-compensation-guide/)
- [All ML Career Advice Essays](https://www.machinelearningatscale.com/ml-career-advice/)

---

## Top Industry Case Studies & Design Patterns

- [Deep Neural Networks for YouTube Recommendations](https://www.machinelearningatscale.com/blog/youtube-deep-neural-networks-recommendations/)
- [Two-Tower Models in Industry: Implementation Guide](https://www.machinelearningatscale.com/blog/two-tower-models-industry-guide/)
- [LLM Quantization Explained: GPTQ vs. AWQ vs. GGUF](https://www.machinelearningatscale.com/blog/llm-quantization-gptq-awq-gguf/)
- [RLHF with Rubrics as Rewards](https://www.machinelearningatscale.com/blog/rlhf-rubrics-rewards-guide/)
- [LinkedIn's MixLM: 10x Faster LLM Ranking](https://www.machinelearningatscale.com/blog/linkedin-mixlm-faster-llm-ranking/)
- [Meta's GEM: LLM-Scale Architectures for Ads Recommendation](https://www.machinelearningatscale.com/blog/meta-gem-llm-ads-recommendation/)
- [Browse all 87 engineering guides →](https://www.machinelearningatscale.com/blog/)

---

## Resource Comparisons

- [ByteByteGo vs. Chip Huyen vs. Educative vs. Free ML System Design Resources](https://www.machinelearningatscale.com/ml-system-design-comparison/)
- [Best Newsletters for Machine Learning Engineers](https://www.machinelearningatscale.com/best-ml-newsletters/)
- [Best Resources to Learn ML Systems](https://www.machinelearningatscale.com/learn-ml-systems/)

---

## ML Jobs in Zurich

Curated ML, AI, and research engineering openings in Zurich (Google, DeepMind, Meta, Apple, NVIDIA, Microsoft, Anthropic, ETH spin-offs):
- [ML Jobs in Zurich — The Zürich Feed](https://www.machinelearningatscale.com/ml-jobs-zurich/)

---

## Stay Updated

Subscribe free to **[Machine Learning at Scale on Substack](https://machinelearningatscale.substack.com/subscribe)** (13k+ ML engineers) for weekly production ML breakdowns and Senior+ career essays.
