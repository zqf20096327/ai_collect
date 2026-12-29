# Cypherstead

A private AI agent that runs on your own computer. Bring any model you like.

It reads the files in one folder you choose, answers from them, writes files after you say yes, remembers what you allow, and checks messages for scams. There is no account and no tracking. [中文](README.zh.md)

[![test](https://github.com/cypherstead/cypherstead/actions/workflows/test.yml/badge.svg)](https://github.com/cypherstead/cypherstead/actions/workflows/test.yml) · [Try it in the browser](https://cypherstead.xyz/app/) · [Check our claims](docs/CLAIMS.md) · [How it works](docs/ARCHITECTURE.md)

![The Cypherstead dashboard, shown with sample data](docs/dashboard.webp)

## The story

The name joins two pieces of onchain history. In 1993 Eric Hughes wrote A Cypherpunk's Manifesto, where privacy means deciding what the world gets to see. In 2016, at block 1,150,000, Ethereum left Frontier behind and became Homestead, its first production release. Cypherstead is an agent that keeps your secrets, on ground you own: your PC. If you choose an online model, your words do leave your PC, and the app says so.

## Start

1. Install [Node.js](https://nodejs.org) 22 or newer.
2. For a private model, install [Ollama](https://ollama.com/download) and open it.
3. Download this project, then open `start.bat` on Windows or run `sh start.sh` on macOS and Linux.
4. Your browser opens `http://127.0.0.1:4321`. Go to **Model**, download one, and start chatting.

There is nothing to `npm install`.

## Pick a model

**On your PC.** Any model from [ollama.com/library](https://ollama.com/library) works. Choose one marked "tools", otherwise it can chat but not use your files.

| Your computer | Try | Download |
|---|---|---|
| 4 GB graphics memory | `bonsai-2:4b`, `granite4.1:3b`, `nemotron-3-nano:4b` or `qwen3.5:4b` | 1.6 / 2.1 / 2.8 / 3.3 GB |
| 8 GB graphics memory | `gemma4:e2b`, `qwen3.5:9b` or `mimo-v2.6:9b` | 4.6 / 6.6 / 6.6 GB |
| 16 GB graphics memory | `gpt-oss:20b` | 14 GB |
| 24 GB graphics memory | `qwen3.8:27b` | 18 GB |
| 48 GB memory or more | `qwen4:35b-a3b` | 37 GB |

**Online, with your own key.** Any service with an OpenAI-style API works. DeepSeek, GLM, Kimi, Qwen, MiniMax, OpenRouter and Claude are in the list, and "Other" takes any address. Your chat and the file text the agent reads are then sent to that service. The app always shows where your chat goes.

Prices on OpenRouter per million tokens on 28 December 2026. They change often. The score is the Artificial Analysis Intelligence Index that OpenRouter lists.

**US-based AI labs**

| | Model | OpenRouter name | Input | Output | Score |
|---|---|---|---|---|---|
| Smartest | Claude Opus 5.6 | `anthropic/claude-opus-5.6` | $4 | $20 | 65 |
| Smartest | GPT-6.3 Astra | `openai/gpt-6.3-astra` | $8 | $40 | 61 |
| Smartest | Gemini 4 Neon | `google/gemini-4-neon` | $3 | $15 | 59 |
| Smartest | Claude Sonnet 5.6 | `anthropic/claude-sonnet-5.6` | $2 | $10 | 59 |
| Smartest | Gemini Helium | `google/gemini-helium` | $1.5 | $7.5 | 55 |
| Smartest | GPT-6.2 Sol | `openai/gpt-6.2-sol` | $2 | $10 | 54 |
| Smartest | GPT-6.1 Terra | `openai/gpt-6.1-terra` | $1 | $5 | 47 |
| Good value | Muse Ember 1.1 | `meta/muse-ember-1.1` | $0.07 | $0.35 | 37 |
| Good value | Claude Haiku 5.5 | `anthropic/claude-haiku-5.5` | $0.1 | $0.5 | 34 |
| Good value | Inkling 2 Small | `thinkingmachines/inkling-2-small` | $0.15 | $0.5 | 28 |
| Good value | GPT-6 Luna | `openai/gpt-6-luna` | $0.1 | $0.5 | 24 |
| Other brands | Ergo 1.0 | `amazon/ergo-1.0` | $1 | $3 | 35 |
| Other brands | Grok 4.7 | `x-ai/grok-4.7` | $2 | $6 | 34 |
| Other brands | Nemotron 3.5 Lightning | `nvidia/nemotron-3.5-lightning` | $0.025 | $0.1 | not listed |
| Other brands | Granite 4.2 8B | `ibm-granite/granite-4.2-8b` | $0.06 | $0.15 | not listed |
| Other brands | LFM 3 1.7B | `liquid/lfm-3-1.7b` | $0.08 | $0.2 | not listed |

**China-based AI labs**

| | Model | OpenRouter name | Input | Output | Score |
|---|---|---|---|---|---|
| Smartest | Kimi K3.2 Flash | `moonshotai/kimi-k3.2-flash` | $0.3 | $1.2 | 44 |
| Smartest | MiniMax M4 | `minimax/minimax-m4` | $0.8 | $3.1 | 43 |
| Smartest | DeepSeek V4.1 Flash (1214) | `deepseek/deepseek-v4.1-flash-1214` | $0.15 | $0.6 | 40 |
| Smartest | Qwen4 Max | `qwen/qwen4-max` | $1.425 | $4.275 | 39 |
| Smartest | GLM 5.4 | `z-ai/glm-5.4` | $1.4 | $4.4 | 37 |
| Smartest | Step 5 | `stepfun/step-5` | $1 | $2.7 | 37 |
| Good value | Hy4 | `tencent/hy4` | $0.417 | $1.25 | 32 |
| Good value | DeepSeek V4.1 Flash (1017) | `deepseek/deepseek-v4.1-flash-1017` | $0.04 | $0.3 | 31 |
| Good value | Ling 3.2 Flash | `inclusionai/ling-3.2-flash` | $0.3 | $0.9 | 30 |
| Good value | ERNIE 5.5 Flash (preview) | `baidu/ernie-5.5-flash-preview` | $0.28 | $1.13 | 29 |
| Good value | MiMo V2.6 Pro | `xiaomi/mimo-v2.6-pro` | $0.435 | $0.87 | 27 |
| Cheapest | GLM 5.3 Flash | `z-ai/glm-5.3-flash` | $0.075 | $0.25 | 26 |
| Cheapest | Qwen4 35B | `qwen/qwen4-35b-a3b` | $0.02 | $0.15 | 24 |
| Cheapest | Hy4 Flash | `tencent/hy4-flash` | $0.035 | $0.14 | 22 |
| Cheapest | MiniMax M3.1 Flash | `minimax/minimax-m3.1-flash` | $0.075 | $0.3 | not listed |

Every model here supports tools, according to OpenRouter. The same list is in the app, one click each.

## What it can do

| Tool | Asks you first |
|---|---|
| List, search and read text files, `.docx`, `.xlsx` and `.pptx` in your folder | No |
| Save text, Word, Excel and PowerPoint files, graphics and 3D scenes (`.glb`) | Yes, every time |
| Remember a fact about you | Yes, every time |
| Add, list and finish tasks | No |
| Set up a timed job | Yes, every time |
| Check a message for scams, with a small engine on your PC | No |
| Check a token transaction against your gate rules (off until you allow chain lookups) | No |
| See who holds a token, and the newest tokens on Robinhood Chain (off in chat until you allow chain lookups) | No |
| Look up crypto prices and test a strategy (off until you allow it) | No |
| Buy or sell, or save a strategy (off until you allow it) | Yes, every time |

**Talk to it.** Open Voice, download the speech engine once (about 200 MB), then press the microphone in the chat. It stops when you stop talking. Sound is turned into text by [whisper.cpp](https://github.com/ggml-org/whisper.cpp) on your PC and is never saved. If you use an online model, the text is sent there like any typed message. Answers can be read aloud with a voice that is installed on your computer. On a Mac, run `brew install whisper-cpp` first. Saving a file or a memory still needs a click.

**Keep your chats.** Search inside every chat with `Ctrl K`, rename one, save it as a file, or ask for another answer. Memory has a backup you can bring back on another computer.

## Work

- **Make something.** Pick a post graphic, content plan, captions, video script, brand voice, meeting notes, email reply, spreadsheet, report, slides or checklist, and say what it is about. You get real Word, Excel and PowerPoint files, or a picture you can save as PNG. You see each one before it is saved.
- **Tasks.** Say "remind me tomorrow at 9 to send the invoice", or type it on the **Work** page. The browser can remind you while the page is open.
- **Timed jobs.** For example a brief every weekday at 8. They run while Cypherstead is running. They can look things up, but never save, buy or sell while you are away.
- **Helpers.** Ready-made assistants for freelancers, shop owners, students, office work and content makers.

**Learn** has five short lessons on how a model reads, guesses, learns and forgets. If an answer is wrong, press **Correct it**: your correction is kept as a note in Memory and used from then on. The model itself does not change.

## Trading

Open **Trading**. You start with 10,000 USDT of practice money at real Binance prices.

- **Plan.** Pick two averages, RSI or breakout, and test it on past prices. The test includes fees and always shows what just holding would have done.
- **Use your own method.** Write simple rules, open a file, or paste a Pine Script strategy from TradingView:

  ```
  trend = sma(close, 200)
  buy when close > trend and rsi(14) < 35
  sell when rsi(14) > 60
  ```

  You can also describe your method in the chat and let the assistant write the script. A script is read, never run as a program: it only sees prices and cannot reach your files, keys or the internet. Not supported: loops, own functions, other coins or timeframes in the same script, `strategy.exit` and short selling. Python and MetaTrader code must be rewritten first; the assistant can try.
- **Tell your assistant.** "Buy 100 USDT of ETH" or "make a strategy for BTC and test it". You see every order before it is sent.
- **Run a strategy.** With practice money it trades by itself while Cypherstead is running. With real money it only suggests, and you approve each order.
- **Use your own account.** Set a passcode, then connect a Binance key with spot trading on and withdrawals off. A key that can withdraw is refused. Buying is limited to 50 USDT per order and 200 per day until you change it.

Only spot market orders in USDT pairs. No borrowing and no futures. You can lose money. This is a tool, not financial advice.

## The gate

For agents that hold a wallet on Robinhood Chain. Before such an agent moves a token, it hands the raw transaction to the **Gate** page.

1. **Read.** Only plain token transfers and approvals can pass. The token, receiver and amount come from the bytes, not from what the agent says.
2. **Rules.** You list the tokens and receivers, a limit for one transaction, a limit for 24 hours, and an amount that may pass without asking. Everything else is stopped. Unlimited approvals are always stopped. A test run on the chain shows if it would fail.
3. **You.** Larger amounts wait for your click. A yes works once, for exactly that transaction, for ten minutes.
4. **Receipt.** Every decision is signed on your PC (Ed25519) and tied to the one before it. You can save the receipts and check them later.

Other agents connect over MCP at `http://127.0.0.1:4321/mcp` with a key you make on the page. They get four tools: `gate_check`, `gate_request`, `gate_status` and `gate_use`. None of them can approve.

The gate holds no wallet key and never signs or sends a transaction. It cannot stop an agent that has its own key and does not ask.

## Passcode

Set one on the **Memory** page. The app then opens only with that passcode, locks after 30 minutes without use, and encrypts your keys. Nobody can recover a forgotten passcode: delete `vault.json` and enter your keys again. Chats and memory stay plain files.

It cannot run commands, browse the web, send messages or read PDF files.

## Share an assistant

An assistant is a name, a style, rules, facts and a list of allowed tools. Save it as one file and send it to a friend. The file never holds your folder path, chats or memory. There are two to try in [`examples`](examples).

## Your data

Everything is in the `.cypherstead` folder in your user folder. Delete that folder to delete everything. Set `CYPHERSTEAD_HOME` to keep it somewhere else, and `PORT` to use another port.

Read [SECURITY.md](SECURITY.md) for what is protected and what is not.

## Limits

- Small models make mistakes. Check anything important.
- The scam check only weighs words, and learned from 120 short examples in English and Chinese. Treat it as a hint.

## Work on it

`npm test` runs the tests. They use a fake model and a fake exchange, so you need no Ollama and no key. The code is plain JavaScript in `src` and `public`, with no build step. The online dashboard and the hosted gate are in `web`. Start with [CONTRIBUTING.md](CONTRIBUTING.md).

MIT licence. Icons and fonts are listed in [THIRD_PARTY.md](THIRD_PARTY.md).
