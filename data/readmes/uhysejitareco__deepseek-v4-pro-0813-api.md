# DeepSeek V4 Pro 0813 API

The **DeepSeek V4 Pro 0813 API** is available through the OpenAI-compatible endpoint on [NanoGPT][nanogpt]. Use `deepseek/deepseek-v4-pro-0813` as the model ID. The catalog lists a 1M-token context figure and support for reasoning, tool calling and structured output.

> **[Get 5% off eligible API usage on NanoGPT][nanogpt]**
>
> Referral offer for new accounts. Create a key and start with pay-as-you-go requests.

## DeepSeek V4 Pro 0813 API pricing

[NanoGPT][nanogpt] lists the following rates for automatic routing as of December 23, 2026.

| Token type | USD per 1 million tokens |
| --- | ---: |
| Input | $1.30 |
| Output | $2.60 |
| Cached input reads | $0.10 |

At the listed rates, 10,000 uncached input tokens and 1,000 output tokens cost about **$0.0156**.

## How to get an API key and call the model

[Sign up for NanoGPT][nanogpt], open **API**, and generate a key. For pay-as-you-go requests, add funds to your balance and use a key that allows balance billing.

| OpenAI-compatible setting | Value |
| --- | --- |
| Base URL | `https://api.nano-gpt.com/api/v1` |
| Model ID | `deepseek/deepseek-v4-pro-0813` |
| Chat Completions | `POST /chat/completions` |
| Authorization | `Bearer <API key>` |

## Context window and capabilities

The catalog lists **1M tokens** of context and a maximum output of **384K tokens**. The available response budget can also depend on the input size and reasoning tokens.

The 0813 general-availability release is geared toward longer coding and automation tasks. It can read substantial project context and return a structured plan.

## API code examples

Set `NANOGPT_API_KEY` in your shell before running an example. Each sample sends the same text request to the model shown above.

### Python

Run `python example.py` from this repository, or paste the example into `example.py`.

```python
import json
import os
from urllib.error import HTTPError
from urllib.request import Request, urlopen

api_key = os.environ.get("NANOGPT_API_KEY")
if not api_key:
    raise SystemExit("Set NANOGPT_API_KEY first.")

payload = {
    "model": "deepseek/deepseek-v4-pro-0813",
    "messages": [
        {"role": "user", "content": "List two benefits of API request timeouts."}
    ],
}

request = Request(
    "https://api.nano-gpt.com/api/v1/chat/completions",
    data=json.dumps(payload).encode("utf-8"),
    headers={
        "Authorization": f"Bearer {api_key}",
        "Content-Type": "application/json",
    },
    method="POST",
)

try:
    with urlopen(request, timeout=60) as response:
        result = json.load(response)
except HTTPError as error:
    body = error.read().decode("utf-8", errors="replace")
    raise SystemExit(f"HTTP {error.code}: {body}") from None

print(result["choices"][0]["message"]["content"])
```

### Node.js

Run `node example.mjs` from this repository, or paste the example into `example.mjs`. Use Node.js 22 or later.

```javascript
const apiKey = process.env.NANOGPT_API_KEY;
if (!apiKey) throw new Error("Set NANOGPT_API_KEY first.");

const response = await fetch("https://api.nano-gpt.com/api/v1/chat/completions", {
  method: "POST",
  headers: {
    Authorization: "Bearer " + apiKey,
    "Content-Type": "application/json",
  },
  body: JSON.stringify({
    model: "deepseek/deepseek-v4-pro-0813",
    messages: [
      { role: "user", content: "List two benefits of API request timeouts." },
    ],
  }),
  signal: AbortSignal.timeout(60_000),
});

if (!response.ok) {
  throw new Error("HTTP " + response.status + ": " + (await response.text()));
}

const result = await response.json();
console.log(result.choices[0].message.content);
```

### TypeScript

Run `node --experimental-strip-types example.ts` from this repository, or paste the example into `example.ts`. Use Node.js 22.14 or later.

```typescript
type ChatCompletion = {
  choices: Array<{ message: { content: string | null } }>;
};

const apiKey = process.env.NANOGPT_API_KEY;
if (!apiKey) throw new Error("Set NANOGPT_API_KEY first.");

const response = await fetch("https://api.nano-gpt.com/api/v1/chat/completions", {
  method: "POST",
  headers: {
    Authorization: "Bearer " + apiKey,
    "Content-Type": "application/json",
  },
  body: JSON.stringify({
    model: "deepseek/deepseek-v4-pro-0813",
    messages: [
      { role: "user", content: "List two benefits of API request timeouts." },
    ],
  }),
  signal: AbortSignal.timeout(60_000),
});

if (!response.ok) {
  throw new Error("HTTP " + response.status + ": " + (await response.text()));
}

const result = (await response.json()) as ChatCompletion;
const content = result.choices?.[0]?.message?.content;
if (typeof content !== "string") {
  throw new Error("The response contains no text.");
}

console.log(content);
```

### Go (Golang)

Run `go run main.go` from this repository, or paste the example into `main.go`.

```go
package main

import (
	"encoding/json"
	"fmt"
	"io"
	"log"
	"net/http"
	"os"
	"strings"
	"time"
)

func main() {
	apiKey := os.Getenv("NANOGPT_API_KEY")
	if apiKey == "" {
		log.Fatal("Set NANOGPT_API_KEY first.")
	}

	body := `{
		"model": "deepseek/deepseek-v4-pro-0813",
		"messages": [
			{"role": "user", "content": "List two benefits of API request timeouts."}
		]
	}`
	url := "https://api.nano-gpt.com/api/v1/chat/completions"
	request, err := http.NewRequest(http.MethodPost, url, strings.NewReader(body))
	if err != nil {
		log.Fatal(err)
	}
	request.Header.Set("Authorization", "Bearer "+apiKey)
	request.Header.Set("Content-Type", "application/json")

	client := &http.Client{Timeout: 60 * time.Second}
	response, err := client.Do(request)
	if err != nil {
		log.Fatal(err)
	}
	defer response.Body.Close()

	if response.StatusCode < 200 || response.StatusCode >= 300 {
		details, err := io.ReadAll(io.LimitReader(response.Body, 4096))
		if err != nil {
			log.Fatalf("HTTP %d (%v)", response.StatusCode, err)
		}
		log.Fatalf("HTTP %d: %s", response.StatusCode, details)
	}

	var result struct {
		Choices []struct {
			Message struct {
				Content string `json:"content"`
			} `json:"message"`
		} `json:"choices"`
	}
	if err := json.NewDecoder(response.Body).Decode(&result); err != nil {
		log.Fatal(err)
	}
	if len(result.Choices) == 0 {
		log.Fatal("The response contains no choices.")
	}
	fmt.Println(result.Choices[0].Message.Content)
}
```

### cURL

Run `bash request.sh` from this repository or paste the command below into Bash.

```bash
curl --silent --show-error --fail-with-body --max-time 60 \
  https://api.nano-gpt.com/api/v1/chat/completions \
  -H "Authorization: Bearer $NANOGPT_API_KEY" \
  -H 'Content-Type: application/json' \
  --data-binary '{
    "model": "deepseek/deepseek-v4-pro-0813",
    "messages": [
      {"role": "user", "content": "List two benefits of API request timeouts."}
    ]
  }'
```

The generated text is in `choices[0].message.content`. cURL prints the full JSON response.

**[Create a NanoGPT API key and send your first request][nanogpt].**

[nanogpt]: https://nano-gpt.com/r/jJTHbNpp
