# Uncensored AI API: abliterated and uncensored models with one key

[![Get an API key](https://img.shields.io/badge/Get_an_API_key-refracthub.com-8a6bff?style=for-the-badge)](https://refracthub.com/account?utm_source=github&utm_medium=repo&utm_campaign=uncensored-ai-api)
[![Telegram](https://img.shields.io/badge/Telegram-Channel-2fc4f0?style=for-the-badge&logo=telegram&logoColor=white)](https://t.me/RefractHub)

19 uncensored and abliterated models (GLM, DeepSeek, Kimi, Qwen and Gemma) behind one API key. OpenAI- and Anthropic-compatible, so your code, coding agents and chat apps work by changing two lines. Pay per token, no subscription.

- **Base URL (OpenAI format):** `https://refracthub.com/v1`
- **Base URL (Anthropic format):** `https://refracthub.com`
- **Key:** starts with `rf_`. Make one at [refracthub.com/account/keys](https://refracthub.com/account/keys).

## Models

Prices in USD per million tokens, as of 6 December 2026. Live list: [refracthub.com/models](https://refracthub.com/models) or `GET /v1/models`.

### GLM

| Model | ID | Context | Input | Output |
| --- | --- | ---: | ---: | ---: |
| GLM 5.4 Uncensored | `glm-5.4-uncensored` | 1M | $1.00 | $2.80 |
| GLM 5.3 Abliterated | `glm-5.3-abliterated` | 1M | $0.62 | $2.05 |
| GLM 5.3 Uncensored | `glm-5.3-uncensored` | 1M | $0.24 | $0.75 |
| GLM 5.3 Flash Abliterated | `glm-5.3-flash-abliterated` | 1M | $0.46 | $1.54 |
| GLM 5.3 Flash Uncensored | `glm-5.3-flash-uncensored` | 1M | $0.18 | $0.60 |
| Abliterated Large V2 (GLM 5.3 based) | `abliterated-model-large-v2` | 1M | $6.00 | $10.00 |

### DeepSeek

| Model | ID | Context | Input | Output |
| --- | --- | ---: | ---: | ---: |
| DeepSeek V4 Pro Abliterated | `deepseek-v4-pro-abliterated` | 1M | $0.62 | $2.46 |
| DeepSeek V4 Pro Uncensored | `deepseek-v4-pro-uncensored` | 1M | $0.31 | $0.62 |
| DeepSeek V4.1 Flash 1017 Abliterated | `deepseek-v4.1-flash-1017-abliterated` | 1M | $0.36 | $1.50 |
| DeepSeek V4.1 Flash 1017 Uncensored | `deepseek-v4.1-flash-1017-uncensored` | 1M | $0.23 | $0.92 |
| DeepSeek V4.1 Flash Abliterated | `deepseek-v4.1-flash-abliterated` | 1M | $0.46 | $1.92 |
| DeepSeek V4.1 Flash Uncensored | `deepseek-v4.1-flash-uncensored` | 1M | $0.23 | $0.92 |
| Abliterated Large Flash (DeepSeek V4.1 Flash 1017 based) | `abliterated-model-large-flash` | 1M | $2.00 | $4.00 |

### Kimi

| Model | ID | Input | Output |
| --- | --- | ---: | ---: |
| Kimi K3.1 Pro Abliterated | `kimi-k3.1-pro-abliterated` | $2.15 | $4.31 |
| Kimi K3.1 Pro Uncensored | `kimi-k3.1-pro-uncensored` | $0.77 | $3.85 |

### Qwen and Gemma

| Model | ID | Context | Input | Output |
| --- | --- | ---: | ---: | ---: |
| Qwen4 Abliterated | `qwen4-abliterated` | 1M | $0.45 | $2.73 |
| Qwen4 Uncensored Roleplay | `qwen4-uncensored-roleplay` | 1M | $0.45 | $2.73 |
| Qwen 3.8 Max Uncensored | `qwen3.8-max-uncensored` | 1M | $0.62 | $1.85 |
| Gemma 4 26B A4B Uncensored Roleplay | `gemma-4-26b-uncensored` | 256K | $0.42 | $1.96 |

### Abliterated or uncensored?

- **Abliterated:** the direction in the model's activations that makes it refuse is found and removed from the weights. It keeps its knowledge and skills and stops declining most requests.
- **Uncensored:** fine-tuned to refuse less. Usually cheaper and closer to the standard model's style.
- **Roleplay:** tuned for character dialogue and creative writing.

Neither makes a model more accurate, so check its facts as with any model.

## Quickstart

### Python (OpenAI SDK)

```python
from openai import OpenAI

client = OpenAI(base_url="https://refracthub.com/v1", api_key="rf_...")

reply = client.chat.completions.create(
    model="glm-5.3-abliterated",
    messages=[{"role": "user", "content": "Outline a heist thriller set in 1970s Lisbon."}],
)
print(reply.choices[0].message.content)
```

### Node.js (OpenAI SDK)

```js
import OpenAI from "openai";

const client = new OpenAI({ baseURL: "https://refracthub.com/v1", apiKey: process.env.REFRACT_KEY });

const reply = await client.chat.completions.create({
  model: "deepseek-v4-pro-abliterated",
  messages: [{ role: "user", content: "Hello" }],
});
console.log(reply.choices[0].message.content);
```

### curl

```bash
curl https://refracthub.com/v1/chat/completions \
  -H "Authorization: Bearer rf_..." \
  -H "Content-Type: application/json" \
  -d '{"model": "glm-5.3-uncensored", "messages": [{"role": "user", "content": "Hello"}]}'
```

## Coding agents

### Claude Code

```bash
# macOS / Linux (Windows PowerShell: $env:NAME = "value")
export ANTHROPIC_BASE_URL="https://refracthub.com"
export ANTHROPIC_AUTH_TOKEN="rf_..."
export ANTHROPIC_MODEL="glm-5.3-abliterated"
export ANTHROPIC_DEFAULT_HAIKU_MODEL="glm-5.3-flash-uncensored"
claude
```

### Cursor

Settings → Models → **OpenAI API Key**: paste your `rf_` key, turn on **Override OpenAI Base URL** and set it to `https://refracthub.com/v1`. Then add model IDs from the tables above.

### OpenCode

`opencode.json`:

```json
{
  "provider": {
    "refract": {
      "npm": "@ai-sdk/openai-compatible",
      "name": "Refract",
      "options": { "baseURL": "https://refracthub.com/v1", "apiKey": "{env:REFRACT_API_KEY}" },
      "models": {
        "glm-5.3-abliterated": { "name": "GLM 5.3 Abliterated" },
        "deepseek-v4-pro-abliterated": { "name": "DeepSeek V4 Pro Abliterated" }
      }
    }
  }
}
```

### As an agent skill

This repo includes a [`SKILL.md`](SKILL.md), so agents that load skills (Claude Code, Codex CLI and others) can learn how to call these models. Copy the folder into your agent's skills directory.

## What else

- **Streaming and tool calls** work as in the OpenAI and Anthropic APIs.
- **Prompt caching** is passed on, so long agent sessions cost less.
- **Top-ups** in crypto: USDC, USDT, BTC, SOL, XMR and more. Weekend deposit bonus every Saturday and Sunday.
- **Chat in the browser** with any of these models at [refracthub.com/chat](https://refracthub.com/chat).

## Model guides

[GLM 5.3 Abliterated](https://github.com/RefractHub/glm-5.3-abliterated) · [DeepSeek V4 Abliterated](https://github.com/RefractHub/deepseek-v4-abliterated) · [Kimi K3.1 Abliterated](https://github.com/RefractHub/kimi-k3.1-abliterated) · [Qwen4 Abliterated](https://github.com/RefractHub/qwen4-abliterated)

## Links

[Website](https://refracthub.com) · [Docs](https://refracthub.com/docs) · [Models](https://refracthub.com/models) · [Status](https://refracthub.com/status) · [Telegram channel](https://t.me/RefractHub) · [Telegram bot](https://t.me/RefractHub_Bot)

<sub>Refract is an independent API gateway. Model names and trademarks belong to their owners. Fewer refusals doesn't change the law: use these models responsibly and follow the terms that apply to you.</sub>
