# Abitmodels

## What is this?

A collection of abliterated (refusal-removed) language models, served as an uncensored API.
Abliteration edits the model's weights to delete the internal direction responsible for
refusals, rather than relying on fragile jailbreak prompts layered on top of a normally-aligned
model.

## Why it matters

- Jailbreak prompts can be patched by model providers at any time
- Abliteration changes the model itself, so behavior stays stable across updates
- Useful for research into model alignment, refusal mechanisms and model interpretability

## API

- OpenAI-compatible `chat/completions` endpoint
- Bearer-token authentication
- JSON request and response bodies

## Models

- Uncensored LLaMA family
- Abliterated Mistral family
- Assorted unfiltered community checkpoints

## Home

[Abitmodels](https://github.com/MultipleAIModels/multimodels-nodejs-script)
