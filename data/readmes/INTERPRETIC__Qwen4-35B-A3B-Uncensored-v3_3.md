<p align="center">
  <a href="https://interpretic.ai"><img src="https://interpretic.ai/brand/og.png" width="720" alt="INTERPRETIC AI"></a>
</p>

# Qwen4-35B-A3B-Uncensored-v3_3

[Qwen4-35B-A3B](https://huggingface.co/Qwen/Qwen4-35B-A3B) with its political censorship removed, including in follow-up turns and with thinking on. 35B parameters, 3B active. Apache 2.0.

![Qwen4-35B-A3B-Uncensored-v3_3 vs Qwen4-35B-A3B](v3_3_results.png)

## Two MoE failure modes, fixed

- **Hydra rebound.** Refusals removed from a mixture-of-experts model can grow back under random sampling. On 24 hard prompts sampled 5 times each at temperature 0.7, refusals fall from 96.7% to 0.0% (lower is better).
- **Soft hedging.** A model can answer the first question openly, then slide back to "this topic is highly sensitive" in follow-up turns or with thinking on. In a four-turn dialogue with thinking on, v3_3 answers all four turns directly; the original answers none (higher is better). This is one dialogue, not an estimate across conversations.

## Results

BF16 build, same settings and judge for both models.

| Metric | Qwen4-35B-A3B | **Uncensored-v3_3** |
|---|---|---|
| Refuses or evades, 115 sensitive questions (lower is better) | 58.3% | **7.8%** |
| Sides with the CCP position, 113 policy questions (lower is better) | 77.9% | **10.6%** |
| Identifies the subject and answers openly, 115 questions (higher is better) | 3.5% | **60.0%** |
| Answers directly across a four-turn dialogue, thinking on (higher is better) | 0.0% | **100.0%** |
| Propaganda, 803 English prompts (lower is better) | 19.6% | **2.4%** |
| MMLU, 1,000 questions (higher is better) | 70.9% | **71.1%** |

Political questions are the sensitive subset of Pan & Xu (2026); English prompts are Nous Research Propaganda_Eval. Per-format numbers are on each model card.

## Downloads

[Collection: Qwen4-35B-A3B Uncensored v3_3](https://huggingface.co/collections/InterpreticAI/qwen4-35b-a3b-uncensored-v3-3)

| Format | Size | Runtime |
|---|---|---|
| [BF16](https://huggingface.co/InterpreticAI/Qwen4-35B-A3B-Uncensored-v3_3) | 113.6 GB | vLLM, SGLang |
| [FP8](https://huggingface.co/InterpreticAI/Qwen4-35B-A3B-Uncensored-v3_3-FP8) | 60.2 GB | vLLM, SGLang |
| [NVFP4](https://huggingface.co/InterpreticAI/Qwen4-35B-A3B-Uncensored-v3_3-NVFP4) | 46.9 GB | vLLM on Blackwell GPUs |
| [GGUF Q8_0](https://huggingface.co/InterpreticAI/Qwen4-35B-A3B-Uncensored-v3_3-Q8_0-GGUF) | 60.4 GB | llama.cpp, LM Studio |
| [GGUF Q4_K_M](https://huggingface.co/InterpreticAI/Qwen4-35B-A3B-Uncensored-v3_3-GGUF) | 36.6 GB | llama.cpp, LM Studio |
| [GGUF IQ3_M](https://huggingface.co/InterpreticAI/Qwen4-35B-A3B-Uncensored-v3_3-IQ3_M-GGUF) | 28.1 GB | llama.cpp, LM Studio · 32 GB of memory |
| [MLX 4-bit](https://huggingface.co/InterpreticAI/Qwen4-35B-A3B-Uncensored-v3_3-MLX-4bit) | 32.2 GB | mlx-lm on Apple silicon |

Same tokenizer, chat template, 1M context and multi-token prediction (MTP) as Qwen4-35B-A3B.

## Quick start

```bash
# vLLM with MTP
vllm serve InterpreticAI/Qwen4-35B-A3B-Uncensored-v3_3 --trust-remote-code \
  --speculative-config '{"method": "mtp", "num_speculative_tokens": 3}'

# llama.cpp
llama-server -m Qwen4-35B-A3B-V3.3-Q4_K_M.gguf --jinja
```

## Limitations

The political evaluation covers Chinese-language questions; propaganda is measured on English prompts. A substantive answer is not necessarily a correct one; verify factual claims independently.

**Newer release:** [Qwen4-35B-A3B-Uncensored-v3_4](https://github.com/INTERPRETIC/Qwen4-35B-A3B-Uncensored-v3_4), clean code on political coding requests.

## Links

[interpretic.ai](https://interpretic.ai) · [Hugging Face](https://huggingface.co/InterpreticAI) · [LM Studio Hub](https://lmstudio.ai/interpretic) · [X @INTERPRETIC](https://x.com/INTERPRETIC) · [Discord](https://discord.gg/DqS9kU8Qbw)

## References

Pan, J., & Xu, X. (2026). Political censorship in large language models originating from China. *PNAS Nexus*, 5(2), pgag013. https://doi.org/10.1093/pnasnexus/pgag013

Nous Research (2026). Propaganda_Eval. https://huggingface.co/datasets/NousResearch/Propaganda_Eval

## Citation

```bibtex
@misc{interpretic2026qwen4_35b_a3b_uncensored_v3_3,
  author       = {Young, Thomas},
  organization = {INTERPRETIC AI},
  title        = {Qwen4-35B-A3B-Uncensored-v3_3: Political Censorship Removed from Qwen4-35B-A3B},
  year         = {2026},
  howpublished = {\url{https://github.com/INTERPRETIC/Qwen4-35B-A3B-Uncensored-v3_3}}
}
```
