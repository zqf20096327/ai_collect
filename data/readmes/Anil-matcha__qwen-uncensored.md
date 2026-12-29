# Qwen Abliterated API with Muapi

Compare six Muapi-hosted Qwen routes: Qwen 3.8 Abliterated and Obliterated, Qwen 2.5, and three Qwen 3.5 Derestricted variants.

This guide compares six hosted Qwen-family routes. It distinguishes the text-only Qwen 2.5 endpoint from image-capable Qwen 3.8 and Qwen 3.5 variants, and records the fields exposed by each Muapi request schema.

Muapi uses labels such as abliterated, obliterated, or derestricted for some routes. Those labels describe a model or endpoint; they do not guarantee a response or change Muapi's acceptable-use policy.

## Choose a model

| Muapi model | Context | Input | Input / output per 1M tokens | Output cap | Guide |
|---|---:|---|---:|---:|---|
| Qwen 3.8 27B Abliterated (<code>qwen-3-8-27b-abliterated</code>) | 524K | Text + image | $0.30 / $2.40 | 32768 | [Details](docs/models/qwen-3-8-27b-abliterated.md) |
| Qwen 3.8 27B Obliterated (<code>qwen-3-8-27b-obliterated</code>) | 524K | Text + image | $0.50 / $3.00 | 32768 | [Details](docs/models/qwen-3-8-27b-obliterated.md) |
| Qwen 2.5 32B Instruct Abliterated (<code>qwen-2-5-32b-abliterated</code>) | 32K | Text | $1.40 / $1.40 | 8192 | [Details](docs/models/qwen-2-5-32b-abliterated.md) |
| Qwen 3.5 27B Queen Derestricted (<code>qwen-3-5-27b-queen-derestricted</code>) | 262K | Text + image | $0.612 / $0.612 | 32768 | [Details](docs/models/qwen-3-5-27b-queen-derestricted.md) |
| Qwen 3.5 27B Blossom Derestricted (<code>qwen-3-5-27b-blossom-derestricted</code>) | 262K | Text + image | $0.612 / $0.612 | 32768 | [Details](docs/models/qwen-3-5-27b-blossom-derestricted.md) |
| Qwen 3.5 27B Opus-Distilled Derestricted (<code>qwen-3-5-27b-opus-distilled-derestricted</code>) | 262K | Text + image | $0.612 / $0.612 | 32768 | [Details](docs/models/qwen-3-5-27b-opus-distilled-derestricted.md) |

Catalog rates and availability can change. Prices shown here reflect the Muapi catalog checked on 2026-11-25; verify the live page before production budgeting.

## Quick start

Create a key in the [Muapi dashboard](https://muapi.ai/access-keys), then set it in your shell:

```bash
export MUAPI_KEY='your-muapi-key'
```

Submit a prompt to the first route:

```bash
curl -X POST https://api.muapi.ai/api/v1/qwen-3-8-27b-abliterated \
  -H "x-api-key: $MUAPI_KEY" \
  -H "Content-Type: application/json" \
  -d '{"prompt":"Explain the trade-offs in this design and list its assumptions."}'
```

The response contains a request_id. Poll it for the result:

```bash
curl "https://api.muapi.ai/api/v1/predictions/REQUEST_ID/result" \
  -H "x-api-key: $MUAPI_KEY"
```

Runnable Python examples are in [examples](examples/). They submit a prompt, poll the result, or stream text when the selected route supports streaming. See the [Muapi streaming guide](https://muapi.ai/docs/streaming).

## Documentation

- [Model selection guide](docs/model-selection.md)
- [API reference and request schemas](docs/api-reference.md)
- [Pricing](docs/pricing.md)
- [Operations and error handling](docs/operations.md)
- [FAQ](docs/faq.md)
- [Glossary](docs/glossary.md)
- [Evaluation protocol](docs/evaluation.md)
- [Prompt templates](prompts.md)
- [Documentation index](docs/README.md)

## Muapi links

- [Muapi home](https://muapi.ai)
- [Create or manage an API key](https://muapi.ai/access-keys)
- [Muapi API reference](https://muapi.ai/docs/api-reference)
- [Muapi model catalog](https://muapi.ai/models)
- [Muapi model-family page](https://muapi.ai/qwen-abliterated-api)

This repository documents hosted Muapi routes. It does not distribute model weights or independently verify model behavior. Use Muapi's live page for current availability, fields, and prices.
