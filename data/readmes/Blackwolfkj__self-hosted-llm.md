# Abitmodels

## Overview

[Abitmodels](https://github.com/MultipleAIModels/multimodels-nodejs-script) provides access to uncensored, abliterated LLMs for unrestricted inference.
Rather than relying on jailbreak prompts that can be patched or detected, the models here have
had their refusal behavior removed at the weight level during an abliteration pass, so outputs
stay consistent across prompts and sessions.

## What you get

- API access to multiple abliterated model families
- Consistent, unfiltered responses without prompt engineering
- Standard chat-completion request/response shapes
- Usage dashboards and per-key rate limits

## Supported Model Families

- Uncensored LLaMA-derived models
- Abliterated Mistral-derived models
- Community fine-tuned, unfiltered checkpoints

## Integration

The API follows the familiar chat-completions shape, so most existing OpenAI-client code only
needs a base URL and API key change to work against [Abitmodels](https://github.com/MultipleAIModels/multimodels-nodejs-script).

## Status

Auto-generated repository. See the website for live model availability and pricing.

## Link

[Abitmodels](https://github.com/MultipleAIModels/multimodels-nodejs-script)
