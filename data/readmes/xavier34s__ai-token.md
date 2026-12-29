<p align="center">
  <a href="https://xavier34s.github.io/ai-token/"><img src="docs/readme/banner.webp" alt="AI Token. Threads of light run from every AI lab into one silver coin." width="100%"></a>
</p>

<p align="center">
  <a href="https://xavier34s.github.io/ai-token/"><img alt="Live site" src="https://img.shields.io/badge/site-live-c9ced8?style=flat-square&labelColor=17181b"></a>
  <a href="docs/index.json"><img alt="Today's index" src="https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fraw.githubusercontent.com%2Fxavier34s%2Fai-token%2Fmain%2Fdocs%2Findex.json&query=%24.usd&prefix=%24&label=1%20AIT&style=flat-square&color=c9ced8&labelColor=17181b"></a>
  <a href="https://github.com/xavier34s/ai-token/actions/workflows/test.yml"><img alt="Tests" src="https://img.shields.io/github/actions/workflow/status/xavier34s/ai-token/test.yml?label=tests&style=flat-square&color=c9ced8&labelColor=17181b"></a>
  <img alt="Status: experimental" src="https://img.shields.io/badge/status-experimental-a3a19c?style=flat-square&labelColor=17181b">
  <a href="LICENSE"><img alt="MIT license" src="https://img.shields.io/badge/license-MIT-a3a19c?style=flat-square&labelColor=17181b"></a>
</p>

Every AI lab bills in its own prices, and every model has two of them. **AI Token (AIT)** puts all of them on one scale:

> **1 AIT is what one million tokens cost on average across the major AI labs.**

A model that costs 2 AIT per million tokens is twice as expensive as the average, a model at 0.1 AIT is ten times
cheaper. The same unit works as money: hold a balance in AIT, sign a spending limit, and pay any model in the index
from that one balance.

<p align="center">
  <a href="https://xavier34s.github.io/ai-token/"><b>Open the site</b></a> &nbsp;|&nbsp;
  <a href="https://xavier34s.github.io/ai-token/#prices">Compare models</a> &nbsp;|&nbsp;
  <a href="https://xavier34s.github.io/ai-token/#chat">Use it with your key</a>
</p>

Every thread in the picture above is a real model with a real price, from one of the labs that set the value of AIT.
Models from smaller labs do not move the price, but AIT can pay for them too.

## From hundreds of prices to one

<img src="docs/readme/price.webp" alt="Animation: all model prices on one scale, the median of each lab, and their geometric mean, which is 1 AIT" width="100%">

A [daily job](.github/workflows/index.yml) reads the public [OpenRouter model catalog](https://openrouter.ai/models) and
computes the price in four steps:

1. **Collect.** Every text model with a fixed price is in. Free, variable-price and duplicate entries are dropped.
2. **Blend.** Each model gets one price: three prompt tokens for every answer token.
3. **Balance.** Each lab with at least five models counts once, with its median. Listing more models does not add weight.
4. **Combine.** The geometric mean of those medians is 1 AIT in US dollars.

AIT follows the cost of AI. When models get cheaper, 1 AIT costs fewer dollars but still stands for one million average
tokens. The result and its complete input are in [`docs/index.json`](docs/index.json), past values in
[`docs/history.json`](docs/history.json). A jump of more than 30 % is not published until someone has checked it.

## One balance, any model

<img src="docs/readme/flow.webp" alt="Animation: you sign a hold, the gateway calls the model, settles the exact cost and returns the rest. Each step is added to the ledger." width="100%">

You never sign a blank cheque. A **hold** names one request, one model and the most it may cost. The gateway can only
book what follows from the metered tokens and the published price, never more than the hold. If the call fails, nothing
is charged. If the gateway disappears, you take the hold back once it expires.

Every step is a signed entry that carries the hash of the one before it. Change a single number and the chain no longer
checks out.

## Read the coin

<img src="docs/readme/anatomy.webp" alt="Animation: the coin opens into its layers: the unit, the woven bands, the lab names, the notches and the blank" width="100%">

The coin is drawn from the index by [`docs/seal.js`](docs/seal.js), like the line work on a banknote. On the site it
changes with the market: when a lab joins the index, its band, its name and its threads appear.

## Preview

<table>
  <tr><td colspan="2"><a href="https://xavier34s.github.io/ai-token/"><img src="docs/readme/site.png" alt="Home page with the AIT coin and today's rate"></a></td></tr>
  <tr>
    <td width="50%" valign="top"><img src="docs/readme/prices.png" alt="Price comparison in AIT"><br><sub><b>Prices.</b> Enter the size of a job and see what it costs on each model.</sub></td>
    <td width="50%" valign="top"><img src="docs/readme/payment.png" alt="Payment demo with a caught manipulation"><br><sub><b>Payment.</b> Hold, settle and verify in the browser with real signatures. Changing an entry is caught.</sub></td>
  </tr>
</table>

## Use it with your own key

There is no central server and no account. You bring a key from [OpenRouter](https://openrouter.ai/keys), OpenRouter bills
you as usual, and AIT gives you one budget and one price scale across all models.

**In the browser.** Open [the chat](https://xavier34s.github.io/ai-token/#chat), enter your key, set a budget in AIT and
pick a model. The key goes straight from your browser to OpenRouter. The page does not store it.

**On your own computer.** For apps, agents and scripts. Needs [Node](https://nodejs.org) 22.9 or newer, there is nothing
else to install.

```bash
git clone https://github.com/xavier34s/ai-token
cd ai-token
npm run gateway:demo        # try it without a key
```

For real models, copy `.env.example` to `.env`, put your OpenRouter key in and start `npm run gateway`.

## One key for every app

The gateway speaks the OpenAI chat format, with streaming and function tools. Give each app or agent its own budget:

```console
$ npm run budget -- add my-agent 5
my-agent: 5.00 AIT

Base URL  http://127.0.0.1:8787/v1
API key   ait-...
```

Any program that accepts an OpenAI base URL can use these two values. Nothing else in the app changes:

```python
from openai import OpenAI

client = OpenAI(base_url="http://127.0.0.1:8787/v1", api_key="ait-...")
stream = client.chat.completions.create(
    model="anthropic/claude-opus-5.6",       # any id from docs/index.json
    messages=[{"role": "user", "content": "Explain hash chains"}],
    stream=True,
)
```

- **The limit holds before the money is spent.** The most a request can cost is set aside first. If the budget does not
  cover it, the model is never called. Twenty requests at once cannot overrun it either.
- **Your OpenRouter key stays in the gateway.** Apps only see their budget key, which you can remove at any time.
- **You see where it went.** `npm run budget -- list` shows each budget and what it spent on which model.

If an app sets no answer limit, the gateway uses 4,096 tokens. The gateway only listens on your own machine. Do not put it
on the internet: it pays with your key.

| Command | What it does |
|---|---|
| `npm run gateway:demo` | A gateway with canned answers, no key needed. Add `--demo` to budget commands |
| `npm run budget -- add NAME AIT` | Creates a budget, or adds to it |
| `npm run budget -- list` | What is left, and what it was spent on |
| `npm run budget -- remove NAME` | Ends a budget and its key |
| `npm run site` | The site on http://127.0.0.1:8095 |

<details>
<summary><b>Keep the wallet in your own code</b></summary>

With a budget key the gateway signs for you. If the paying side should not have to trust it with a wallet, sign each hold
yourself:

```js
import { connect } from './gateway/client.mjs';
import { createWallet, format } from './docs/ait.js';

const ait = await connect('http://127.0.0.1:8787', await createWallet());
await ait.faucet();                                    // 5 test AIT

const answer = await ait.chat({
  model: 'anthropic/claude-opus-5.6',
  max_tokens: 300,
  messages: [{ role: 'user', content: 'Hello' }],
});
console.log(answer.choices[0].message.content);
console.log(format(answer.ait.charged), 'AIT');
```

</details>

## Check it yourself

Do not take the claims above on trust. Each one has a test, and [CI](https://github.com/xavier34s/ai-token/actions/workflows/test.yml)
runs them on Linux and Windows.

| Claim | How it is checked |
|---|---|
| The ledger rules are exact | A [specification](spec/README.md) and a [second verifier](spec/verify.py) in Python that shares no code with the first. Both must agree on 27 [test ledgers](spec/vectors.json), 22 of them broken in one way each |
| AIT is never created, lost or overdrawn | [600 random operations](tests/ait.test.mjs), valid and invalid, with the balance sheet checked after each |
| A budget cannot be overrun | [20 parallel requests](tests/gateway.test.mjs) against a budget for three: three reach the model |
| It survives a crash | The ledger file is cut in the middle of a line, then the gateway restarts and carries on |
| It works with OpenAI clients | The [official Python SDK](tests/openai_sdk.py): plain, streaming and tool calls |
| It is fast enough | `npm run bench`: about 2 ms added per request; the same command reports ledger throughput on the machine it runs on |

```bash
npm test
pip install cryptography openai
python spec/verify.py data/live/ledger.jsonl     # check your own ledger
```

## Specification

| | |
|---|---|
| Name, ticker | AI Token, AIT |
| Unit | 1 AIT = 1,000,000 micro-AIT, and 1 micro-AIT is about one average token |
| Test supply | 1,000,000,000 AIT, created once in the first entry |
| Signatures | Ed25519 |
| Ledger | SHA-256 hash chain of signed entries: genesis, transfer, hold, settle, release |
| Verification | `Ledger.replay()` in JavaScript, [`spec/verify.py`](spec/verify.py) in Python |
| Full rules | [`spec/README.md`](spec/README.md) |

| Path | What it does |
|---|---|
| [`docs/ait.js`](docs/ait.js) | Index, wallets and ledger. The same file runs in the browser and in Node |
| [`docs/chat.js`](docs/chat.js) | The chat on the site |
| [`gateway/`](gateway) | The OpenAI-compatible endpoint, budgets and a client that signs its own holds |
| [`spec/`](spec) | Ledger specification, test ledgers and the second verifier |
| [`docs/seal.js`](docs/seal.js), [`docs/converge.js`](docs/converge.js) | The coin and the threads that run into it |
| [`docs/`](docs) | The site |
| [`tools/`](tools) | Daily index, local server, README pictures |

## What it is not

- **Not a coin you can buy.** AIT here means test units. They are not for sale, have no market value and exist on no
  blockchain. Anyone selling "AIT" is not selling this.
- **Not decentralised.** Each gateway keeps its own ledger. Anyone can verify it, but one operator writes it.
- **Not trustless metering.** The ledger proves that a charge matches the reported tokens and price. That the gateway
  reported them correctly is up to the gateway.
- **Not a way to pay OpenRouter.** Your key pays in dollars. AIT measures and limits what you spend.
- **Not your exact invoice.** AIT charges list price. Cache discounts, or a provider that costs more, show up only on your
  OpenRouter bill.
- **Early.** Text and function tools only, no images or files. The automated tests use simulated model answers.

Lab and model names belong to their owners. None of them are affiliated with this project.

## Roadmap

See [ROADMAP.md](ROADMAP.md) for the next steps: image and file inputs, multiple gateways, a longer index history and a published package.

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md). Run `npm test` before opening a pull request.

## Security

See [SECURITY.md](SECURITY.md) for the threat model and how to report a problem.

## Changelog

See [CHANGELOG.md](CHANGELOG.md).

## Maintainer

Maintained by [Owen Marsh](https://github.com/xavier34s).

## License

[MIT](LICENSE)
