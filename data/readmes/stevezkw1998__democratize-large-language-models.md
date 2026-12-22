# Democratize Large Language Models

Four visual cheat sheets for large language models (LLMs) and Vision Transformers (ViT). The “rocket science” behind LLMs should be accessible to everyone.

Start with the [Transformer cheatsheet](#transformers) to follow a prompt through an LLM. Then explore the [self-attention visualization](#self-attention), compare [MoE routing](#mixture-of-experts), or see [how a Vision Transformer reads an image](#vision-transformers).

## Transformers

**How does a prompt become a next-token prediction?** A decoder-only Transformer tokenizes the prompt, maps tokens to embeddings, adds positional information, applies causal Transformer blocks, then uses an output projection and softmax to produce the next-token distribution. Causal attention lets each position attend to itself and earlier tokens. The selected token is fed back for the next step.

![Transformer cheat sheet tracing tokenization, embeddings, Transformer blocks, and next-token probabilities](Transformer-cheatsheet.png)

[Open full-size PNG](https://raw.githubusercontent.com/stevezkw1998/democratize-large-language-models/main/Transformer-cheatsheet.png)

## Self-attention

**How do Q, K, and V become context?** In multi-head attention, each token is projected into a query, key, and value for each head. Query-key scores determine how values are weighted and mixed within each head. Causal masks enforce decoder-only ordering, while the KV cache reuses earlier keys and values at inference instead of recomputing them for every new token.

![Self-attention cheat sheet showing Q/K/V projections, causal masks, autoregressive attention, and KV cache](Self-Attention-cheatsheet.png)

[Open full-size PNG](https://raw.githubusercontent.com/stevezkw1998/democratize-large-language-models/main/Self-Attention-cheatsheet.png)

## Mixture of Experts

**Who chooses whom in MoE routing?** In Token Choice, each token picks its top k experts. In Expert Choice, each expert picks a fixed number of tokens. DeepSeekMoE also uses shared experts that process every token, alongside routed experts that specialize in subsets of tokens. The sheet compares these routing strategies and their load-balancing tradeoffs.

![Mixture of Experts cheat sheet comparing token choice, expert choice, shared experts, and routing](MoE-cheatsheet.png)

[Open full-size PNG](https://raw.githubusercontent.com/stevezkw1998/democratize-large-language-models/main/MoE-cheatsheet.png)

## Vision Transformers

**How does a Transformer read an image?** A ViT splits an image into patches, linearly embeds them, adds position information, and sends the patch tokens through a Transformer encoder. CLIP pairs separate image and text encoders for aligned representations, while Qwen2.5-VL connects visual inputs to a language model for multimodal interaction.

![Vision Transformer cheat sheet showing image patches, patch embeddings, Transformer encoders, and multimodal models](ViT%20cheatsheet.png)

[Open full-size PNG](https://raw.githubusercontent.com/stevezkw1998/democratize-large-language-models/main/ViT%20cheatsheet.png)

## Further reading

[Attention Is All You Need](https://arxiv.org/abs/1706.03762) · [Expert Choice Routing](https://arxiv.org/abs/2202.09368) · [DeepSeekMoE](https://arxiv.org/abs/2401.06066) · [An Image is Worth 16x16 Words](https://arxiv.org/abs/2010.11929)
