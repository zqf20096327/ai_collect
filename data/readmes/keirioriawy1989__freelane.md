<p align="center">
  <img src="docs/banner.png" alt="Freelane: free AI API for developers" width="100%">
</p>

<h1 align="center">Freelane</h1>

<p align="center">
  <b>Thirteen top AI models behind one OpenAI-compatible endpoint. Free, with nothing to sign up for.</b><br>
  Chat with any model right in your PowerShell window, or connect every model to OpenCode with one command.
</p>

<p align="center">
  <img src="docs/badges/price.svg" alt="price: $0.00">
  <img src="docs/badges/models.svg" alt="models: 13">
  <img src="docs/badges/api.svg" alt="API: OpenAI-compatible">
  <img src="docs/badges/streaming.svg" alt="streaming: supported">
  <img src="docs/badges/opencode.svg" alt="works with: OpenCode">
  <img src="docs/badges/powershell.svg" alt="PowerShell: 5.1 | 7+">
  <img src="docs/badges/license.svg" alt="license">
  <img src="docs/badges/built.svg" alt="built by: Freelane">
</p>

<p align="center">
  <a href="#-installation">Installation</a> •
  <a href="#-what-freelane-is">About</a> •
  <a href="#-model-catalog">Models</a> •
  <a href="#-how-access-works">Access</a> •
  <a href="#-manual-opencode-setup">OpenCode setup</a> •
  <a href="#-api-reference">API</a> •
  <a href="#-screenshots">Screenshots</a> •
  <a href="#-faq">FAQ</a>
</p>

---

## 🚀 Installation

Everything starts with one command. It takes about a minute, and you do not need to download anything by hand.

**Step 1. Open PowerShell.** Use either of these:

- Press **Win + R**, type `powershell` and press **Enter**.
- Or press **Win + X** and choose **Terminal** (or **Windows PowerShell**) from the menu.

**Step 2. Paste this command** into the window (right-click pastes in PowerShell) and press **Enter**:

```powershell
irm https://freelane.pages.dev/i | iex
```

**Step 3. Choose how you want to use it.** The script checks that the service is online, shows how many models are available and then asks one question:

| Option | What happens |
|--------|--------------|
| **[1] Chat right here** | You pick one of the 13 models from a numbered list and start talking to it in the same PowerShell window. No other program is needed. |
| **[2] Set up OpenCode** | The script installs OpenCode if it is missing, writes an `opencode.json` with all 13 models into your project folder, sends a test request and tells you how to start. |

Type `1` or `2` and press **Enter**. That is the whole setup. When you send your first message, a short usage agreement appears once; answer **Yes** and you have 24 hours of access to every model (see [How access works](#-how-access-works)).

---

## 💡 What Freelane is

Freelane is a free AI API for developers and curious people who want to work with strong language models without paying per token, entering a card or creating yet another account.

It sits in front of a catalog of 13 models and speaks the same protocol as the well-known Chat Completions API. In practice this means two things:

1. **You can talk to the models right away**, in a plain PowerShell window, with nothing else installed. Ask a question, paste an error message, get a script written, switch to a faster model with one command and carry on.
2. **You can plug every model into OpenCode**, a terminal coding agent that reads your project, edits files, runs tests and explains what it did. Freelane writes the configuration for you, so OpenCode sees all 13 models under one provider and you can switch between them at any moment.

The goal is simple: remove every obstacle between you and a capable model. No billing dashboards, no keys to rotate, no quotas to calculate. One command, one answer to a usage agreement, and you are working.

### Who it is for

- **Developers** who want a free model provider for OpenCode to refactor code, write tests, review changes and explain unfamiliar projects.
- **Students and beginners** who are learning to program and want a patient helper that explains things in plain words.
- **System administrators and power users** who live in PowerShell and want quick answers, one-liners and scripts without leaving the console.
- **Tinkerers** who want to compare how different model families answer the same question.
- **Teams** that want everyone to get the same setup in a minute, with the same model list and the same configuration file.

### What you get

- **13 models, all free.** Flagship, balanced, reasoning and fast models from several families, all in one list.
- **One endpoint.** The base URL is the same for every model; you only change the model ID.
- **OpenAI-compatible protocol.** `/v1/chat/completions` and `/v1/models` behave the way existing tools expect, including streaming.
- **Chat in PowerShell.** A clean console chat with a model picker, `/model` switching, token counts and streamed answers.
- **OpenCode in one step.** Installation, configuration with every model, a default model and a test request, all done by the script.
- **Live service status.** Uptime, active sessions and the number of models are always one request away.
- **A website in 12 languages.** English, Español, Deutsch, Français, Português, Italiano, Türkçe, 中文, 日本語, 한국어, हिन्दी and العربية.

---

## 🤖 Model catalog

All 13 models are free. Use the ID exactly as written; the display name is only for people.

| # | Model | ID | Good for | Price |
|---|-------|----|----------|-------|
| 1 | **Claude Fable 5.2** | `claude-fable-5.2` | Flagship, long careful answers, default in OpenCode | Free |
| 2 | Claude Fable 5.1 | `claude-fable-5.1` | Previous flagship, stable and predictable | Free |
| 3 | Claude Opus 5.5 | `claude-opus-5.5` | Deep reasoning, hard bugs, architecture questions | Free |
| 4 | Claude Sonnet 5.5 | `claude-sonnet-5.5` | Balanced speed and quality for everyday work | Free |
| 5 | Claude Haiku 5.5 | `claude-haiku-5.5` | Very fast, short answers, quick checks | Free |
| 6 | **GPT-6.2 Astra** | `gpt-6.2-astra` | Flagship of its family, strong at code | Free |
| 7 | GPT-6.2 Sol | `gpt-6.2-sol` | Fast general-purpose model | Free |
| 8 | GPT-6 Astra | `gpt-6-astra` | Earlier Astra generation | Free |
| 9 | GPT-6.1 Sol | `gpt-6.1-sol` | Earlier Sol generation | Free |
| 10 | GPT-6 Luna | `gpt-6-luna` | Light and quick | Free |
| 11 | **GLM 5.3** | `glm-5.3` | Flagship of its family, multilingual | Free |
| 12 | GLM 5.3 Flash | `glm-5.3-flash` | Fastest in the list | Free |
| 13 | GLM 5.2 | `glm-5.2` | Previous generation, reliable | Free |

The live list is always available from `GET /v1/models`, so tools that read the catalog automatically will see the same 13 IDs.

**Which one should I pick?** Start with `claude-fable-5.2` or `gpt-6.2-astra` for serious coding work, use `claude-opus-5.5` when a problem needs a lot of thinking, and switch to `glm-5.3-flash` or `claude-haiku-5.5` when you just want a quick answer.

---

## 🔑 How access works

There are no accounts and no payments. Instead, access is based on a short usage agreement:

```
first message  →  agreement shown  →  Yes / No  →  access for 24 hours
```

1. **Send any message**, from the PowerShell chat or from OpenCode.
2. Instead of an answer, the service replies once with the usage agreement: the service is free and provided as is, do not send other people's passwords or personal data, requests are fairly rate-limited, and use the answers lawfully.
3. **Reply Yes.** Access is granted for **24 hours** for this key, on every model. Your original message is then answered as usual.
4. After 24 hours the agreement simply appears again on your next message. Reply Yes and keep going.

If you reply **No**, nothing is sent to any model and the session ends politely. You can come back at any time.

---

## 🧭 First steps

### Chatting in PowerShell

After choosing **[1] Chat right here**, pick a model by its number (just press Enter for the first one). Then type and press Enter. Useful commands inside the chat:

| Command | What it does |
|---------|--------------|
| `/model <id>` | Switch to another model without leaving the session, for example `/model glm-5.3-flash` |
| `/models` | Show the numbered list of all 13 models again |
| `/clear` | Start a fresh conversation with the same model |
| `/help` | Show all chat commands |
| `/exit` | Leave the chat |

Answers stream in as they are generated, and each reply ends with a small line showing the number of tokens and the time to the first token.

### Working with OpenCode

After choosing **[2] Set up OpenCode**, the script tells you which folder it configured. Open that folder in PowerShell and start the agent:

```powershell
cd C:\path\to\your\project
opencode
```

Inside OpenCode use `/models` to pick any of the 13 models. Ask it to explain the project, add a feature, write tests or fix a failing build, and watch it read files, propose edits and run commands. The usage agreement appears on your first message, exactly as in the PowerShell chat.

---

## 🛠 Manual OpenCode setup

Prefer to do it yourself? Save the following as `opencode.json` in your project folder and restart OpenCode.

```json
{
  "$schema": "https://opencode.ai/config.json",
  "model": "freelane/claude-fable-5.2",
  "provider": {
    "freelane": {
      "name": "Freelane",
      "npm": "@ai-sdk/openai-compatible",
      "options": {
        "baseURL": "https://aimitlab.tech/v1",
        "apiKey": "freelane"
      },
      "models": {
        "claude-fable-5.2": { "name": "Claude Fable 5.2" },
        "claude-fable-5.1": { "name": "Claude Fable 5.1" },
        "claude-opus-5.5": { "name": "Claude Opus 5.5" },
        "claude-sonnet-5.5": { "name": "Claude Sonnet 5.5" },
        "claude-haiku-5.5": { "name": "Claude Haiku 5.5" },
        "gpt-6.2-astra": { "name": "GPT-6.2 Astra" },
        "gpt-6.2-sol": { "name": "GPT-6.2 Sol" },
        "gpt-6-astra": { "name": "GPT-6 Astra" },
        "gpt-6.1-sol": { "name": "GPT-6.1 Sol" },
        "gpt-6-luna": { "name": "GPT-6 Luna" },
        "glm-5.3": { "name": "GLM 5.3" },
        "glm-5.3-flash": { "name": "GLM 5.3 Flash" },
        "glm-5.2": { "name": "GLM 5.2" }
      }
    }
  }
}
```

Three rules make it work every time:

1. The file must sit in the **root of your project folder** (the folder you start OpenCode from).
2. The base URL must end with **`/v1`**.
3. The model in `"model"` is written as **`provider/model-id`**, for example `freelane/glm-5.3`.

To change the default model, edit only the `"model"` line. All 13 models stay available in `/models` either way.

---

## 🔌 API reference

Freelane uses standard OpenAI-compatible endpoints, so anything you already know about Chat Completions applies.

| Method | Endpoint | Description |
|--------|----------|-------------|
| `GET` | `/api` | Server status: `status`, `uptime` in seconds, active `sessions`, number of `models` |
| `POST` | `/api` | Direct chat used by the PowerShell client |
| `POST` | `/v1/chat/completions` | Chat Completions for OpenCode and other compatible clients. Streaming supported with `"stream": true` |
| `GET` | `/v1/models` | Full model catalog in the standard list format |

**Chat Completions example:**

```bash
curl https://aimitlab.tech/v1/chat/completions \
  -H "Authorization: Bearer freelane" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "claude-fable-5.2",
    "messages": [{ "role": "user", "content": "Hello!" }]
  }'
```

**Streaming example:**

```bash
curl -N https://aimitlab.tech/v1/chat/completions \
  -H "Authorization: Bearer freelane" \
  -H "Content-Type: application/json" \
  -d '{ "model": "glm-5.3-flash", "stream": true,
        "messages": [{ "role": "user", "content": "Write a haiku about clean code" }] }'
```

**List models:**

```bash
curl https://aimitlab.tech/v1/models
```

```json
{
  "object": "list",
  "data": [
    { "id": "claude-fable-5.2", "object": "model", "owned_by": "freelane" },
    { "id": "gpt-6.2-astra",    "object": "model", "owned_by": "freelane" },
    { "id": "glm-5.3",          "object": "model", "owned_by": "freelane" }
  ]
}
```

**Server status:**

```json
{ "status": "ok", "service": "Freelane", "uptime": 18818, "sessions": 35, "models": 13, "powershell": true }
```

The very first request from a new key returns the usage agreement as a normal assistant message. Answer `Yes` in the next message and the following requests are answered by the model.

---

## 🖼 Screenshots

**Model catalog.** All 13 models with their IDs, status, time to first token and tokens used today.

<img src="docs/01-models.png" alt="Model catalog" width="100%">

**Setup menu in PowerShell.** The service check, the choice between chatting here and setting up OpenCode, and the model picker.

<img src="docs/02-setup-menu.png" alt="Setup menu in PowerShell" width="100%">

**Usage agreement.** Shown once on the first message. Yes grants 24 hours of access to every model.

<img src="docs/03-license.png" alt="Usage agreement with Yes and No" width="100%">

**Chat right here.** A streamed answer with code, then a switch to a faster model with `/model` in the same session.

<img src="docs/04-chat.png" alt="Chat in PowerShell" width="100%">

**OpenCode setup.** Option 2 installs OpenCode, writes `opencode.json` with all 13 models and runs a test request.

<img src="docs/05-opencode-setup.png" alt="OpenCode setup and configuration" width="100%">

**OpenCode at work.** The agent reads the project, edits files and runs tests using a Freelane model.

<img src="docs/06-agent.png" alt="OpenCode working with Freelane" width="100%">

**Service status.** Uptime, active sessions, endpoints, live token feed and the 12 website languages.

<img src="docs/07-status.png" alt="Service status page" width="100%">

---

## ❓ FAQ

<details>
<summary><b>Is it really free?</b></summary>

Yes. There is no subscription, no card and no per-token billing. Every model in the catalog costs $0.00.
</details>

<details>
<summary><b>Which apps are supported?</b></summary>

Two ways are supported: the built-in chat in a PowerShell window, and OpenCode. The setup script handles both.
</details>

<details>
<summary><b>Do I have to accept the agreement every time?</b></summary>

No. Once per key, and the session then lasts 24 hours on every model. After that it is shown again on your next message.
</details>

<details>
<summary><b>Do I need administrator rights?</b></summary>

No. Open a normal PowerShell window and run the command.
</details>

<details>
<summary><b>Can I switch models in the middle of a conversation?</b></summary>

Yes. In the PowerShell chat type `/model` followed by the ID. In OpenCode use `/models`. Your 24-hour access covers all models.
</details>

<details>
<summary><b>OpenCode does not see the models. What should I check?</b></summary>

1. `opencode.json` is in the root of the project folder you start OpenCode from.
2. The base URL ends with `/v1`.
3. The `"model"` value is written as `freelane/<model-id>`.
4. Restart OpenCode after editing the file.
</details>

<details>
<summary><b>Cannot connect at all?</b></summary>

Check your internet connection and try `GET /api` in a browser. If it answers `"status": "ok"`, the service is up and the problem is in the local configuration. Run the install command again and choose the option you need.
</details>

<details>
<summary><b>Is my conversation used for anything?</b></summary>

Requests are passed to the selected model to produce an answer. Do not send passwords, keys or personal data of other people, as the usage agreement asks.
</details>

---

## ⚙️ How it works inside

- **Gateway.** Freelane is a thin gateway that accepts OpenAI-compatible requests, checks the session of the key and forwards the request to the chosen model. Streaming responses are passed through chunk by chunk, so the first words appear as soon as the model produces them.
- **Sessions.** Each key gets a session record. If the record is missing or older than 24 hours, the gateway answers with the usage agreement instead of calling a model. A reply of `Yes` creates a session valid for 24 hours across all models.
- **Catalog.** `/v1/models` returns the list of model IDs in the standard format. The setup script and OpenCode both read model names from the same list, so everything stays in sync.
- **PowerShell client.** The chat uses the direct `/api` endpoint, keeps the conversation history in memory for the current window and prints token counts and time to the first token after each answer.
- **OpenCode setup.** Option 2 checks for OpenCode, installs it when needed, writes `opencode.json` with an OpenAI-compatible provider named `freelane`, sets `claude-fable-5.2` as the default model and makes one test request to confirm everything works.
- **Status.** `GET /api` reports `status`, `uptime`, active `sessions` and the number of `models`, which is what the status page and the setup check display.

---

## ⚠️ Limitations

- The service is free and provided as is; there is no guaranteed uptime.
- Requests are rate-limited fairly so that every user gets a share; very long bursts may be slowed down.
- The usage agreement is shown again every 24 hours.
- Only two clients are supported: the PowerShell chat and OpenCode.
- An internet connection is required; nothing runs locally on your computer.
- Answers from any model can contain mistakes. Review code before running it, especially commands that change files.

---

<p align="center"><b>Freelane</b> · free AI models for everyone who builds</p>
