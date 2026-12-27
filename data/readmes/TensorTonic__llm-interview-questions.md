![LLM and Transformer Interview Questions](images/banner.svg)

<div align="center">

# LLM and Transformer Interview Questions

![Questions](https://img.shields.io/badge/questions-39-1fc16b) ![Stages](https://img.shields.io/badge/stages-4-1fc16b) ![License](https://img.shields.io/badge/license-MIT-lightgrey)

</div>

This is a list of the transformer and large language model questions that come up most often in ML engineer and research interviews. It has 39 questions across four stages, from tokens and attention to serving, evaluation and system design.

Every question links to an explanation that covers the answer and to practice problems where you implement the idea in Python and check it against tests. Having built attention or a KV cache yourself is the most reliable way to answer follow-up questions about them.

![The roadmap](images/roadmap.svg)

## Table of Contents

- [Who this is for](#who-this-is-for)
- [How to use this roadmap](#how-to-use-this-roadmap)
- [Stage 1: Transformer Foundations](#stage-1-transformer-foundations)
- [Stage 2: Training and Alignment](#stage-2-training-and-alignment)
- [Stage 3: Inference and Serving](#stage-3-inference-and-serving)
- [Stage 4: Evaluation, RAG and System Design](#stage-4-evaluation-rag-and-system-design)
- [What's next](#whats-next)

## Who this is for

This list is for anyone preparing for an interview where transformers or LLMs are likely to come up.

- If you are **preparing for an ML engineer role**, focus on stages 1 and 3, since attention, the KV cache and serving questions are the most common.
- If you are **interviewing for research or post-training roles**, spend extra time on stage 2, where training dynamics and alignment methods are covered.
- If you already **work with LLMs**, use the tables as a self-test and read the explanations only for the questions you cannot answer out loud.

You need basic Python and some familiarity with neural networks. The questions build on each other, so earlier stages make later answers easier.

## How to use this roadmap

Read each question and try to answer it out loud in two minutes before opening the explanation. Interviewers usually follow up with a trade-off or a number, so check that your answer covers why the idea exists and what it costs.

After reading, solve one of the practice problems for that question. When you have finished a stage, the [interview assessments](https://www.tensortonic.com/assessments?utm_source=github&utm_medium=official&utm_campaign=llm-interview-questions) let you test yourself under time pressure, including the [LLM Internals](https://www.tensortonic.com/assessments/re-llm-internals?utm_source=github&utm_medium=official&utm_campaign=llm-interview-questions), [Training and Decoding Primitives](https://www.tensortonic.com/assessments/re-training-decoding?utm_source=github&utm_medium=official&utm_campaign=llm-interview-questions) and [Post-Training and Alignment](https://www.tensortonic.com/assessments/re-post-training-alignment?utm_source=github&utm_medium=official&utm_campaign=llm-interview-questions) sets.

## Stage 1: Transformer Foundations

Almost every LLM interview starts with how a transformer turns text into predictions. These questions cover tokens, positions, attention and the block that repeats through the whole model. Expect to explain each one from scratch and to say how modern models changed the original design.

| Question | Read | Practice |
| --- | --- | --- |
| What is tokenization, and how is a BPE tokenizer trained and applied? | [Tokenization in the Transformer](https://www.tensortonic.com/research/transformer/transformers-tokenization?utm_source=github&utm_medium=official&utm_campaign=llm-interview-questions) | [Train a BPE Tokenizer From Scratch](https://www.tensortonic.com/problems/cs336-l01-train-byte-pair-encoding?utm_source=github&utm_medium=official&utm_campaign=llm-interview-questions), [Apply Ranked BPE Merges](https://www.tensortonic.com/problems/cs336-l01-apply-bpe-merge-ranks?utm_source=github&utm_medium=official&utm_campaign=llm-interview-questions) |
| Why do transformers need positional information, and how does RoPE encode it? | [RoPE: Rotary Position Embedding Explained](https://www.tensortonic.com/llm-internals/rope?utm_source=github&utm_medium=official&utm_campaign=llm-interview-questions) | [RoPE: Rotary Query and Key Embeddings](https://www.tensortonic.com/problems/cs336-l03-rotary-query-key-embeddings?utm_source=github&utm_medium=official&utm_campaign=llm-interview-questions), [Sinusoidal Positional Encoding](https://www.tensortonic.com/problems/positional-encoding?utm_source=github&utm_medium=official&utm_campaign=llm-interview-questions) |
| How does self-attention work, and why are the scores scaled by the square root of the key dimension? | [Attention in LLMs: Queries, Keys and Values Explained](https://www.tensortonic.com/llm-internals/attention-mechanism?utm_source=github&utm_medium=official&utm_campaign=llm-interview-questions) | [Named-Dimension Batched Attention Scores](https://www.tensortonic.com/problems/cs336-l02-einsum-attention-scores?utm_source=github&utm_medium=official&utm_campaign=llm-interview-questions), [Numerically Stable Softmax](https://www.tensortonic.com/problems/softmax-function?utm_source=github&utm_medium=official&utm_campaign=llm-interview-questions) |
| What is the causal mask, and where in attention is it applied? | [Attention in LLMs: Queries, Keys and Values Explained](https://www.tensortonic.com/llm-internals/attention-mechanism?utm_source=github&utm_medium=official&utm_campaign=llm-interview-questions) | [Causal Masking for Attention](https://www.tensortonic.com/problems/causal-masking?utm_source=github&utm_medium=official&utm_campaign=llm-interview-questions) |
| Why use multiple attention heads, and what do MQA and GQA change? | [Multi-head attention in the Transformer](https://www.tensortonic.com/research/transformer/transformers-multi-head-attention?utm_source=github&utm_medium=official&utm_campaign=llm-interview-questions) | [Causal Grouped-Query Attention](https://www.tensortonic.com/problems/cs336-l03-causal-grouped-query-attention?utm_source=github&utm_medium=official&utm_campaign=llm-interview-questions) |
| Walk through a decoder block. Where do the residual connections and normalization go? | [Encoder block in the Transformer](https://www.tensortonic.com/research/transformer/transformers-encoder-block?utm_source=github&utm_medium=official&utm_campaign=llm-interview-questions) | [Transformer Decoder Block](https://www.tensortonic.com/problems/dl-decoder-block?utm_source=github&utm_medium=official&utm_campaign=llm-interview-questions) |
| Why do transformers use LayerNorm instead of BatchNorm, and what does RMSNorm remove? | [Layer Normalization in the Transformer](https://www.tensortonic.com/research/transformer/transformers-layer-normalization?utm_source=github&utm_medium=official&utm_campaign=llm-interview-questions) | [RMSNorm Forward Pass](https://www.tensortonic.com/problems/cs336-l03-rmsnorm-forward?utm_source=github&utm_medium=official&utm_campaign=llm-interview-questions) |
| What does the feed-forward layer do, and why does a SwiGLU block use a smaller hidden size? | [Feed-forward network in the Transformer](https://www.tensortonic.com/research/transformer/transformers-feed-forward?utm_source=github&utm_medium=official&utm_campaign=llm-interview-questions) | [Parameter-Matched SwiGLU Block](https://www.tensortonic.com/problems/cs336-l03-parameter-matched-swiglu?utm_source=github&utm_medium=official&utm_campaign=llm-interview-questions) |
| What is the difference between encoder-only, decoder-only and encoder-decoder models, and why did decoder-only win for LLMs? | [GPT Pretraining: How Next-Token Prediction Works](https://www.tensortonic.com/llm-internals/gpt-pretraining?utm_source=github&utm_medium=official&utm_campaign=llm-interview-questions) | |
| What is a Mixture of Experts model, and what goes wrong when you train one? | [Mixture of Experts (MoE) in LLMs Explained](https://www.tensortonic.com/llm-internals/mixture-of-experts?utm_source=github&utm_medium=official&utm_campaign=llm-interview-questions) | [Top-k MoE Router with Load Statistics](https://www.tensortonic.com/problems/cs336-l04-topk-moe-router?utm_source=github&utm_medium=official&utm_campaign=llm-interview-questions) |

## Stage 2: Training and Alignment

Once the architecture is clear, interviewers move on to how the model is trained and how a base model becomes an assistant. These questions cover the pretraining objective, optimization, memory and scale, and the fine-tuning and preference methods used after pretraining.

| Question | Read | Practice |
| --- | --- | --- |
| What is the pretraining objective of a GPT-style model, and what does perplexity measure? | [GPT Pretraining: How Next-Token Prediction Works](https://www.tensortonic.com/llm-internals/gpt-pretraining?utm_source=github&utm_medium=official&utm_campaign=llm-interview-questions) | [Cross-Entropy Loss](https://www.tensortonic.com/problems/cross-entropy-loss?utm_source=github&utm_medium=official&utm_campaign=llm-interview-questions), [Perplexity Computation](https://www.tensortonic.com/problems/perplexity-computation?utm_source=github&utm_medium=official&utm_campaign=llm-interview-questions) |
| What is the difference between Adam and AdamW, and why does it matter for LLMs? | [Which Optimizer to Use in Deep Learning](https://www.tensortonic.com/guides/which-optimizer-to-use?utm_source=github&utm_medium=official&utm_campaign=llm-interview-questions) | [AdamW (Decoupled Weight Decay)](https://www.tensortonic.com/problems/adamw-optimizer?utm_source=github&utm_medium=official&utm_campaign=llm-interview-questions) |
| Why do LLMs use learning-rate warmup, and what schedule follows it? | | [Warmup + Linear Decay LR Schedule](https://www.tensortonic.com/problems/warmup-decay-lr?utm_source=github&utm_medium=official&utm_campaign=llm-interview-questions), [Generate a Warmup-Stable-Decay Schedule](https://www.tensortonic.com/problems/cs336-l11-wsd-learning-rate?utm_source=github&utm_medium=official&utm_campaign=llm-interview-questions) |
| Your training loss suddenly spikes or turns into NaN. What do you check first? | [Training Loss Not Decreasing? Causes and Fixes](https://www.tensortonic.com/guides/training-loss-not-decreasing?utm_source=github&utm_medium=official&utm_campaign=llm-interview-questions) | [Gradient Clipping (Global Norm)](https://www.tensortonic.com/problems/gradient-clipping?utm_source=github&utm_medium=official&utm_campaign=llm-interview-questions) |
| What is mixed-precision training, and why is bf16 usually preferred over fp16? | [Mixed Precision Training: FP16 vs BF16](https://www.tensortonic.com/llm-internals/mixed-precision?utm_source=github&utm_medium=official&utm_campaign=llm-interview-questions) | [Mixed-Precision Training Memory Accountant](https://www.tensortonic.com/problems/cs336-l02-training-memory-accountant?utm_source=github&utm_medium=official&utm_campaign=llm-interview-questions) |
| What do scaling laws say about how to split compute between model size and data? | [GPT Pretraining: How Next-Token Prediction Works](https://www.tensortonic.com/llm-internals/gpt-pretraining?utm_source=github&utm_medium=official&utm_campaign=llm-interview-questions) | [Recover an IsoFLOP Compute-Optimal Frontier](https://www.tensortonic.com/problems/cs336-l09-isoflop-optimal-frontier?utm_source=github&utm_medium=official&utm_campaign=llm-interview-questions) |
| How do data parallelism and ZeRO reduce the memory needed per GPU? | [Gradient Accumulation in LLM Training](https://www.tensortonic.com/llm-internals/gradient-accumulation?utm_source=github&utm_medium=official&utm_campaign=llm-interview-questions) | [Account for ZeRO Memory by Stage](https://www.tensortonic.com/problems/cs336-l08-zero-memory-accounting?utm_source=github&utm_medium=official&utm_campaign=llm-interview-questions), [Synchronize Data-Parallel Gradients](https://www.tensortonic.com/problems/cs336-l07-data-parallel-gradient-sync?utm_source=github&utm_medium=official&utm_campaign=llm-interview-questions) |
| How does LoRA work, and what does QLoRA add on top of it? | [LoRA in LLMs: Beginner's Guide to Fine-Tuning](https://www.tensortonic.com/llm-internals/lora?utm_source=github&utm_medium=official&utm_campaign=llm-interview-questions), [QLoRA Explained: 4-Bit LLM Fine-Tuning](https://www.tensortonic.com/llm-internals/qlora?utm_source=github&utm_medium=official&utm_campaign=llm-interview-questions) | |
| Walk through RLHF. How does DPO reach a similar goal without a separate reward model? | [RLHF Explained: Reward Models and PPO](https://www.tensortonic.com/llm-internals/rlhf?utm_source=github&utm_medium=official&utm_campaign=llm-interview-questions), [DPO: Direct Preference Optimization Explained](https://www.tensortonic.com/llm-internals/dpo?utm_source=github&utm_medium=official&utm_campaign=llm-interview-questions) | [DPO Loss](https://www.tensortonic.com/problems/cs336-l15-direct-preference-optimization-loss?utm_source=github&utm_medium=official&utm_campaign=llm-interview-questions) |
| What is GRPO, and why does it not need a value network? | [GRPO: Group Relative Policy Optimization](https://www.tensortonic.com/llm-internals/grpo?utm_source=github&utm_medium=official&utm_campaign=llm-interview-questions) | [Normalize GRPO Group Advantages](https://www.tensortonic.com/problems/cs336-l16-grpo-group-advantages?utm_source=github&utm_medium=official&utm_campaign=llm-interview-questions) |

## Stage 3: Inference and Serving

Serving questions are now common even for roles that do not focus on infrastructure, because cost and latency decide whether a model ships. These questions cover how tokens are generated, why decoding is slow, and the techniques that make it faster and cheaper.

| Question | Read | Practice |
| --- | --- | --- |
| How do temperature, top-k and top-p change the way the next token is sampled? | | [Temperature, Top-k, and Top-p Sampling](https://www.tensortonic.com/problems/inference-token-sampling?utm_source=github&utm_medium=official&utm_campaign=llm-interview-questions) |
| What is the KV cache, and why does it speed up generation? | [KV Cache in LLMs: How It Makes Inference Fast](https://www.tensortonic.com/llm-internals/kv-cache?utm_source=github&utm_medium=official&utm_campaign=llm-interview-questions) | [Decode Attention with a KV Cache](https://www.tensortonic.com/problems/cs336-l10-kv-cache-decode-step?utm_source=github&utm_medium=official&utm_campaign=llm-interview-questions) |
| How do you estimate the KV cache size for a given model and context length? | [KV Cache in LLMs: How It Makes Inference Fast](https://www.tensortonic.com/llm-internals/kv-cache?utm_source=github&utm_medium=official&utm_campaign=llm-interview-questions) | [Plan KV-Cache Capacity](https://www.tensortonic.com/problems/cs336-l10-kv-cache-capacity-planner?utm_source=github&utm_medium=official&utm_campaign=llm-interview-questions), [Calculate KV Cache Memory for MHA, MQA, GQA, and MLA](https://www.tensortonic.com/problems/inference-kv-cache-memory?utm_source=github&utm_medium=official&utm_campaign=llm-interview-questions) |
| How do prefill and decode differ, and why is decode limited by memory bandwidth? | [What Is Inference Engineering? How to Learn It](https://www.tensortonic.com/guides/inference-engineering?utm_source=github&utm_medium=official&utm_campaign=llm-interview-questions) | [Analyze Prefill and Decode with the Roofline Model](https://www.tensortonic.com/problems/inference-prefill-decode-roofline?utm_source=github&utm_medium=official&utm_campaign=llm-interview-questions) |
| What is FlashAttention, and is its output exact? | [FlashAttention Explained: Tiling and Memory](https://www.tensortonic.com/llm-internals/flash-attention?utm_source=github&utm_medium=official&utm_campaign=llm-interview-questions) | [Blockwise Online Softmax](https://www.tensortonic.com/problems/cs336-l05-blockwise-online-softmax?utm_source=github&utm_medium=official&utm_campaign=llm-interview-questions) |
| What is quantization, and does INT4 give a four times speedup over FP16? | [LLM Quantization Explained: INT8, INT4, GPTQ and AWQ](https://www.tensortonic.com/llm-internals/quantization?utm_source=github&utm_medium=official&utm_campaign=llm-interview-questions) | [Symmetric INT8 Quantization](https://www.tensortonic.com/problems/inference-symmetric-int8-quantization?utm_source=github&utm_medium=official&utm_campaign=llm-interview-questions), [Group-Wise INT4 Quantization](https://www.tensortonic.com/problems/inference-groupwise-int4-quantization?utm_source=github&utm_medium=official&utm_campaign=llm-interview-questions) |
| What problem does PagedAttention solve? | [PagedAttention Explained: KV Cache Blocks](https://www.tensortonic.com/llm-internals/paged-attention?utm_source=github&utm_medium=official&utm_campaign=llm-interview-questions) | [PagedAttention Block Allocation](https://www.tensortonic.com/problems/inference-paged-attention-allocation?utm_source=github&utm_medium=official&utm_campaign=llm-interview-questions) |
| What is the difference between static and continuous batching? | [LLM serving and RAG](https://www.tensortonic.com/ml-design/llm-serving?utm_source=github&utm_medium=official&utm_campaign=llm-interview-questions) | [Simulate Continuous Decode Batching](https://www.tensortonic.com/problems/cs336-l18-continuous-batching-scheduler?utm_source=github&utm_medium=official&utm_campaign=llm-interview-questions) |
| How does speculative decoding work, and why does it give the same distribution as the target model? | [Speculative Decoding in LLMs Explained](https://www.tensortonic.com/llm-internals/speculative-decoding?utm_source=github&utm_medium=official&utm_campaign=llm-interview-questions) | [Perform Exact Speculative Sampling](https://www.tensortonic.com/problems/cs336-l10-speculative-sampling?utm_source=github&utm_medium=official&utm_campaign=llm-interview-questions) |
| Which metrics would you track for an LLM serving system? | [Latency, throughput, and cost](https://www.tensortonic.com/ml-design/latency?utm_source=github&utm_medium=official&utm_campaign=llm-interview-questions) | [Compute TTFT, TPOT, ITL, and Token Throughput](https://www.tensortonic.com/problems/inference-serving-metrics?utm_source=github&utm_medium=official&utm_campaign=llm-interview-questions) |

## Stage 4: Evaluation, RAG and System Design

Later rounds ask whether you can judge a model and build a product around it. These questions cover evaluation, retrieval-augmented generation, the live coding round and open-ended design prompts.

| Question | Read | Practice |
| --- | --- | --- |
| How do you evaluate an LLM when there is no single correct answer? | [Evaluating generated answers](https://www.tensortonic.com/ml-design/generative-evaluation?utm_source=github&utm_medium=official&utm_campaign=llm-interview-questions) | [Fit Elo Ratings from Pairwise Votes](https://www.tensortonic.com/problems/cs336-l12-pairwise-elo-fit?utm_source=github&utm_medium=official&utm_campaign=llm-interview-questions) |
| How would you measure agreement between human or LLM judges? | [Machine Learning Evaluation Metrics](https://www.tensortonic.com/guides/ml-evaluation-metrics?utm_source=github&utm_medium=official&utm_campaign=llm-interview-questions) | [Cohen's Kappa](https://www.tensortonic.com/problems/cohens-kappa?utm_source=github&utm_medium=official&utm_campaign=llm-interview-questions) |
| What is benchmark contamination, and how would you detect it? | | [Build Deterministic MinHash Signatures](https://www.tensortonic.com/problems/cs336-l14-minhash-signatures?utm_source=github&utm_medium=official&utm_campaign=llm-interview-questions) |
| What is RAG, and what happens between the user's question and the model's answer? | [Retrieval-Augmented Generation (RAG) Explained](https://www.tensortonic.com/llm-internals/rag?utm_source=github&utm_medium=official&utm_campaign=llm-interview-questions) | [Text Chunking for RAG](https://www.tensortonic.com/problems/text-chunking?utm_source=github&utm_medium=official&utm_campaign=llm-interview-questions) |
| What is the difference between dense and sparse retrieval, and when would you combine them? | [Retrieval-Augmented Generation (RAG) Explained](https://www.tensortonic.com/llm-internals/rag?utm_source=github&utm_medium=official&utm_campaign=llm-interview-questions) | [BM25 Ranking](https://www.tensortonic.com/problems/bm25?utm_source=github&utm_medium=official&utm_campaign=llm-interview-questions) |
| How do you evaluate a RAG system, and how do you tell a retrieval failure from a generation failure? | [LLM serving and RAG](https://www.tensortonic.com/ml-design/llm-serving?utm_source=github&utm_medium=official&utm_campaign=llm-interview-questions) | [Precision and Recall at K](https://www.tensortonic.com/problems/precision-recall-at-k?utm_source=github&utm_medium=official&utm_campaign=llm-interview-questions) |
| In a coding round, how would you implement multi-head attention from scratch? | [ML Coding Interview Questions: 20 to Implement](https://www.tensortonic.com/guides/ml-coding-interview-questions?utm_source=github&utm_medium=official&utm_campaign=llm-interview-questions) | [Multi-Head Attention (MHA)](https://www.tensortonic.com/problems/inference-multi-head-attention?utm_source=github&utm_medium=official&utm_campaign=llm-interview-questions) |
| How would you design a support chatbot that answers from company documentation? | [ML System Design Interview Framework](https://www.tensortonic.com/ml-design/interview-framework?utm_source=github&utm_medium=official&utm_campaign=llm-interview-questions) | |
| How would you serve a large open model to thousands of concurrent users within a latency target? | [LLM serving and RAG](https://www.tensortonic.com/ml-design/llm-serving?utm_source=github&utm_medium=official&utm_campaign=llm-interview-questions) | [Optimize Throughput and Cost Under a Latency SLO](https://www.tensortonic.com/problems/inference-throughput-cost-slo?utm_source=github&utm_medium=official&utm_campaign=llm-interview-questions) |

## What's next

To go deeper than single questions, the [Build LLM from Scratch](https://www.tensortonic.com/study-plans/language-modeling-from-scratch?utm_source=github&utm_medium=official&utm_campaign=llm-interview-questions) study plan walks through a full language model piece by piece, and the [Inference Engineering](https://www.tensortonic.com/study-plans/cracking-inference?utm_source=github&utm_medium=official&utm_campaign=llm-interview-questions) plan covers serving in the same way. The [LLM Internals](https://www.tensortonic.com/llm-internals?utm_source=github&utm_medium=official&utm_campaign=llm-interview-questions) pages have visual explanations of most topics above, and the [Transformer research track](https://www.tensortonic.com/research/transformer/transformers-attention?utm_source=github&utm_medium=official&utm_campaign=llm-interview-questions) rebuilds the original paper step by step.

If you want to build the model yourself instead of studying it one question at a time, the [How to Build an LLM from Scratch](https://www.tensortonic.com/guides/build-an-llm-from-scratch?utm_source=github&utm_medium=official&utm_campaign=llm-interview-questions) guide walks through the stages in order, from tokens and embeddings to generation, and lists the mistakes people make when joining the pieces.

For a written walkthrough of how to prepare, the [LLM Interview Questions](https://www.tensortonic.com/guides/llm-interview-questions?utm_source=github&utm_medium=official&utm_campaign=llm-interview-questions) guide explains how to answer the questions interviewers ask most often about large language models.

If you are interviewing for a research engineer role, the [Research Engineer Interview Preparation](https://www.tensortonic.com/guides/research-engineer-interview-preparation?utm_source=github&utm_medium=official&utm_campaign=llm-interview-questions) guide explains how to prepare for those interviews, and the [NLP Interview Questions](https://www.tensortonic.com/guides/nlp-interview-questions?utm_source=github&utm_medium=official&utm_campaign=llm-interview-questions) guide covers the language processing questions that are often asked alongside the LLM ones.

If you are interviewing for an AI engineer role, the [AI Engineer Interview Questions](https://www.tensortonic.com/guides/ai-engineer-interview-questions?utm_source=github&utm_medium=official&utm_campaign=llm-interview-questions) guide covers the questions asked about building applications on top of language models.

## License

MIT
