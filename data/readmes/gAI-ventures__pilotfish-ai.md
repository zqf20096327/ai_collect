<a href="https://pilotfish.gai.ventures">
<picture>
  <source media="(max-width: 600px)" srcset="assets/readme/hero-phone.svg">
  <img alt="pilotfish: a browser for your agent, in half the steps. 72% fewer tokens and 55% fewer tool calls than Playwright MCP. No key, no account." src="assets/readme/hero.svg" width="100%">
</picture>
</a>

<div align="center">

**[pilotfish.gai.ventures](https://pilotfish.gai.ventures)** &nbsp;·&nbsp; [Docs](https://pilotfish.gai.ventures/docs/open) &nbsp;·&nbsp; [Watch it work](#watch-it-work) &nbsp;·&nbsp; [Install](#install) &nbsp;·&nbsp; [Benchmarks](https://pilotfish.gai.ventures/benchmarks) &nbsp;·&nbsp; [**Break the fish**](#break-the-fish)

[![npm](https://img.shields.io/npm/v/@gaiventures/pilotfish-mcp?label=npm&color=0071e3)](https://www.npmjs.com/package/@gaiventures/pilotfish-mcp)
[![PyPI](https://img.shields.io/pypi/v/pilotfish-ai?label=pypi&color=0071e3)](https://pypi.org/project/pilotfish-ai/)
[![CI](https://img.shields.io/github/actions/workflow/status/gAI-ventures/pilotfish-ai/ci.yml?branch=main&label=reef%20and%20tests)](https://github.com/gAI-ventures/pilotfish-ai/actions/workflows/ci.yml)
[![MIT](https://img.shields.io/badge/license-MIT-0071e3)](LICENSE)
[![Stars](https://img.shields.io/github/stars/gAI-ventures/pilotfish-ai?color=0071e3)](https://github.com/gAI-ventures/pilotfish-ai)
[![X](https://img.shields.io/badge/X-gai__ventures__-101820)](https://x.com/gai_ventures_)

</div>

pilotfish gives an AI agent a real Chrome. Your agent sees the screen once, as a short outline, and after each click
only what changed. It works with Claude Code, Codex, Cursor, VS Code and any other MCP client, on your own computer, for free.

## Watch it work

![Claude Code uses pilotfish to find the cheapest pliers in a practice shop, puts two in the cart and reads the total: 12 tool calls, about 3,300 tokens, 39.8 seconds](assets/readme/demo.webp)

<sub>A real run, recorded on 30 Dec 2026: Claude Code with Sonnet, in a [practice shop](https://practicesoftwaretesting.com), played at 2× speed. The fish and the panels were drawn on afterwards, and the prompt is shortened. Tokens are what the browser tools returned, counted as characters divided by four.</sub>

## Install

**Let your agent do it.** Paste this into Claude Code, Codex or Cursor:

```text
Add the open pilotfish MCP to this client: npx -y @gaiventures/pilotfish-mcp. Then open example.com with it and tell me the heading.
```

**Or do it yourself.** Claude Code:

```sh
claude mcp add pilotfish -- npx -y @gaiventures/pilotfish-mcp
```

[![Install in Cursor](https://cursor.com/deeplink/mcp-install-dark.svg)](https://cursor.com/install-mcp?name=pilotfish&config=eyJjb21tYW5kIjoibnB4IiwiYXJncyI6WyIteSIsIkBnYWl2ZW50dXJlcy9waWxvdGZpc2gtbWNwIl19)
[![Install in VS Code](https://img.shields.io/badge/VS_Code-Install_pilotfish-0098FF?style=for-the-badge)](https://vscode.dev/redirect?url=vscode%3Amcp%2Finstall%3F%257B%2522name%2522%253A%2522pilotfish%2522%252C%2522command%2522%253A%2522npx%2522%252C%2522args%2522%253A%255B%2522-y%2522%252C%2522%2540gaiventures%252Fpilotfish-mcp%2522%255D%257D)
[![Install in VS Code Insiders](https://img.shields.io/badge/VS_Code_Insiders-Install_pilotfish-24bfa5?style=for-the-badge)](https://insiders.vscode.dev/redirect?url=vscode-insiders%3Amcp%2Finstall%3F%257B%2522name%2522%253A%2522pilotfish%2522%252C%2522command%2522%253A%2522npx%2522%252C%2522args%2522%253A%255B%2522-y%2522%252C%2522%2540gaiventures%252Fpilotfish-mcp%2522%255D%257D)

You need Node 22 or later and Chrome, Edge or Chromium.

<details>
<summary><b>Codex, Claude Desktop, Windsurf, Cline and other clients</b></summary>
<br>

Add this to the client's MCP settings:

```json
{
  "mcpServers": {
    "pilotfish": { "command": "npx", "args": ["-y", "@gaiventures/pilotfish-mcp"] }
  }
}
```

Codex uses `~/.codex/config.toml`:

```toml
[mcp_servers.pilotfish]
command = "npx"
args = ["-y", "@gaiventures/pilotfish-mcp"]
tool_timeout_sec = 330
```

On Windows, Claude Code needs `claude mcp add pilotfish -- cmd /c npx -y @gaiventures/pilotfish-mcp`.
Every client, step by step: [pilotfish.gai.ventures/docs/open](https://pilotfish.gai.ventures/docs/open).

</details>

<details>
<summary><b>As a Claude Code plugin</b></summary>
<br>

```text
/plugin marketplace add gAI-ventures/pilotfish-ai
/plugin install pilotfish-browser@pilotfish
```

</details>

<details>
<summary><b>In the Chrome, Edge or Brave you already use, signed in as you</b></summary>
<br>

1. Open `chrome://inspect/#remote-debugging` (`edge://` or `brave://` in those), version 144 or later, and turn remote debugging on.
2. Add `-e PILOTFISH_CONNECT=chrome` (or `edge`, `brave`, `auto`) to the server.
3. Click **Allow** if your browser asks, once a session.

pilotfish opens a window of its own there and leaves your other tabs alone unless you ask it to work in one.

![Remote debugging turned on at chrome://inspect/#remote-debugging](https://pilotfish.gai.ventures/shots/connect-switch.webp)

![The browser's "Allow remote debugging?" pop-up, shown in Brave](https://pilotfish.gai.ventures/shots/connect-allow.webp)

</details>

**Then try one of these:**

```text
Open Hacker News and give me the top five stories with their points, as a table.
```

```text
On practicesoftwaretesting.com, find the cheapest hammer in stock, put it in the cart and tell me the total. Don't check out.
```

```text
Open localhost:3000, sign up as a new user, and tell me anything that looks broken.
```

The last one needs `-e PILOTFISH_ALLOW_PRIVATE=1` on the server: pages on your own machine are off until you turn them on.

## Which pilotfish do I need?

<picture>
  <source media="(max-width: 600px) and (prefers-color-scheme: dark)" srcset="assets/readme/paths-dark-phone.svg">
  <source media="(max-width: 600px)" srcset="assets/readme/paths-light-phone.svg">
  <source media="(prefers-color-scheme: dark)" srcset="assets/readme/paths-dark.svg">
  <img alt="Who drives the browser? Your agent's model: the open MCP. Your own code: the open SDKs. Both are free, on your computer. pilotfish does the whole task: the managed MCP or API. Your own browser agent: cloud browsers. Both run in pilotfish's cloud, pay as you go." src="assets/readme/paths-light.svg" width="100%">
</picture>

| You want | Use | Start here |
| --- | --- | --- |
| Your agent to use a browser on your computer | **Open MCP**, in this repository | [Install](#install) |
| Your code to drive Chrome | **Open SDKs**, in this repository | [From your own code](#from-your-own-code) |
| A whole task done, signed in, while your laptop is closed | **Managed MCP or REST API** | [pilotfish.gai.ventures](https://pilotfish.gai.ventures) |
| A cloud browser for an agent you already have | **Cloud browser sessions**, on request | [How to get access](https://pilotfish.gai.ventures/docs/browsers#get-access) |

## How one step works

<picture>
  <source media="(max-width: 600px) and (prefers-color-scheme: dark)" srcset="assets/readme/loop-dark-phone.svg">
  <source media="(max-width: 600px)" srcset="assets/readme/loop-light-phone.svg">
  <source media="(prefers-color-scheme: dark)" srcset="assets/readme/loop-dark.svg">
  <img alt="Look: the screen in view as a short outline. Act: click a ref, refused if it is covered or gone. Prove: only what changed comes back. Then the next step." src="assets/readme/loop-light.svg" width="100%">
</picture>

This is what your agent gets back after pressing "+" on a product page, word for word from the run above:

```text
EVIDENCE:
- value e59: "1" → "2"
- scrolled by (0, 5)
- focus: none → e60
- no network; network idle, DOM quiet

(No page snapshot, as asked.)
```

- **It clicks what it means to.** A covered, hidden or replaced element is refused, with the reason.
- **Your passwords stay out of the model.** Secrets are typed as `{{name}}`, and a result that would show one is withheld.
- **You keep the last word.** Sign-ins, codes and CAPTCHAs come to you in the browser window. Paying, sending and deleting wait for your yes.
- **It cleans the page first.** Cookie banners are declined, ads and trackers blocked.
- **It uses a site's own tools** when a page offers them through [WebMCP](https://webmachinelearning.github.io/webmcp/).

More: [how pilotfish works](docs/ARCHITECTURE.md) and [every tool](https://pilotfish.gai.ventures/docs/open).

## Against Playwright MCP

<picture>
  <source media="(max-width: 600px) and (prefers-color-scheme: dark)" srcset="assets/readme/race-dark-phone.svg">
  <source media="(max-width: 600px)" srcset="assets/readme/race-light-phone.svg">
  <source media="(prefers-color-scheme: dark)" srcset="assets/readme/race-dark.svg">
  <img alt="Median a task, pilotfish against Playwright MCP: 24.1k against 85.5k tokens, 4.5 against 10 tool calls, 95 against 107 seconds, 66 against 63 right answers of 100." src="assets/readme/race-light.svg" width="100%">
</picture>

LangChain's 100 WebVoyager tasks, 11 Nov 2026: both servers driven by GPT-6 Luna, on the same pages at the same time, with the same judge.
Run it yourself: the runner, the tasks and every result row are in [`benchmarks/`](benchmarks/).

<details>
<summary><b>The numbers as a table</b></summary>
<br>

| Median per task | pilotfish | Playwright MCP |
| --- | --- | --- |
| Input tokens | **24.1k** (72% fewer) | 85.5k |
| Tool calls | **4.5** (55% fewer) | 10 |
| Time | **95 s** (11% faster) | 107 s |
| Answers judged correct | **66** | 63 |

</details>

<details>
<summary><b>Run by someone else: Lightpanda's team, 30 Nov 2026</b></summary>
<br>

Lightpanda's team ran the pilotfish open MCP (`@gaiventures/pilotfish-mcp@0.1.73`) against their own MCP server in
their open [agent-benchmarks](https://github.com/lightpanda-io/agent-benchmarks) harness: Claude Sonnet 4.6 in Claude Code with the browser MCP
as its only tool, answer-key lookups blocked and benchmark copies filtered out of search results for both. The same
GAIA accuracy and the same AssistantBench strict score; Lightpanda's MCP took fewer turns and less time per task on
AssistantBench. Their numbers, as they posted them ([source](https://github.com/lightpanda-io/agent-benchmarks/issues/21#issuecomment-7273018020)):

| As Lightpanda posted it | pilotfish | Lightpanda MCP |
| --- | --- | --- |
| GAIA Level 1 (53 tasks): accuracy | 86.8% | 86.8% |
| GAIA Level 1: cost | $13.8 | $16.8 |
| AssistantBench (33 tasks): strict | 66.7% | 66.7% |
| AssistantBench: soft | 58.2% | 60.8% |
| AssistantBench: turns per task | 51 | 42 |
| AssistantBench: time per task | 420 s | 331 s |
| AssistantBench: cost | $31.0 | $27.3 |

</details>

More comparisons, with the method: [benchmarks](https://pilotfish.gai.ventures/benchmarks) and [compare](https://pilotfish.gai.ventures/compare).

## Break the fish

Some pages beat browser agents: a button that is only a `div`, a list that rebuilds itself under the pointer. Each one
we meet becomes a level in **the reef**, and pilotfish has to clear every level, in a real Chrome, on every pull request.

<a href="reef/README.md">
<picture>
  <source media="(max-width: 600px) and (prefers-color-scheme: dark)" srcset="assets/readme/reef-dark-phone.svg">
  <source media="(max-width: 600px)" srcset="assets/readme/reef-light-phone.svg">
  <source media="(prefers-color-scheme: dark)" srcset="assets/readme/reef-dark.svg">
  <img alt="The reef: a board of test pages, each a level pilotfish clears, with its calls and tokens. The next level is empty: yours." src="assets/readme/reef-light.svg" width="100%">
</picture>
</a>

**Pick a quest:**

| Quest | What you do | You become |
| --- | --- | --- |
| **Stump it** | [Send a page](https://github.com/gAI-ventures/pilotfish-ai/issues/new?template=break-the-fish.yml) pilotfish cannot get through. You don't have to fix it. A page in the reef keeps your name on it. | Reef scout |
| **First bite** | Take a [good first issue](https://github.com/gAI-ventures/pilotfish-ai/issues?q=is%3Aissue+is%3Aopen+label%3A%22good+first+issue%22) and get it merged. | Remora |
| **Rescue** | Fix something a reef page caught. | Navigator |
| **Speedrun** | Make a level cost fewer tokens on the [scoreboard](docs/SCOREBOARD.md), with nothing broken. | Pilot |

<picture>
  <source media="(max-width: 600px) and (prefers-color-scheme: dark)" srcset="assets/readme/ranks-dark-phone.svg">
  <source media="(max-width: 600px)" srcset="assets/readme/ranks-light-phone.svg">
  <source media="(prefers-color-scheme: dark)" srcset="assets/readme/ranks-dark.svg">
  <img alt="Ranks: Remora for your first merged pull request, Reef scout for a page of yours in the reef, Navigator for fixing what a reef page caught, Pilot for three catches or fixes, or a cheaper page." src="assets/readme/ranks-light.svg" width="100%">
</picture>

Play the levels on your own machine: `npm ci && npm run build && npm run reef`. Who holds which rank: [CONTRIBUTORS.md](CONTRIBUTORS.md).

## From your own code

The same browser from TypeScript or Python. `LocalBrowser` needs no key and makes no model calls.

```sh
npm install @gaiventures/pilotfish     # TypeScript and JavaScript
pip install pilotfish-ai               # Python
```

```ts
import { LocalBrowser } from "@gaiventures/pilotfish";

const browser = await LocalBrowser.start();
await browser.navigate("https://news.ycombinator.com");
console.log((await browser.query("document.title")).value);
await browser.close();
```

<details>
<summary><b>The same in Python</b></summary>
<br>

```python
from pilotfish import LocalBrowser

with LocalBrowser.start() as browser:
    browser.navigate("https://news.ycombinator.com")
    print(browser.query("document.title").value)
```

</details>

<details>
<summary><b>Send a whole task to pilotfish's cloud</b></summary>
<br>

Make an API key in the [app](https://pilotfish.gai.ventures) (Org settings → API keys) and set `PILOTFISH_API_KEY`.

```ts
import { Pilotfish } from "@gaiventures/pilotfish";

const pf = new Pilotfish();
const task = await pf.tasks.run("Top story on Hacker News right now, with its points");
console.log(task.result?.result);
```

```python
from pilotfish import Pilotfish

pf = Pilotfish()
task = pf.tasks.run("Top story on Hacker News right now, with its points")
print(task["result"]["result"])
```

</details>

SDK docs: [pilotfish.gai.ventures/docs/sdk](https://pilotfish.gai.ventures/docs/sdk). REST API: [pilotfish.gai.ventures/docs/api](https://pilotfish.gai.ventures/docs/api).

## Hand off the whole task

[![The pilotfish app: type a task and it works through it in a live browser](https://pilotfish.gai.ventures/shots/home.webp)](https://pilotfish.gai.ventures)

[**pilotfish.gai.ventures**](https://pilotfish.gai.ventures) runs whole tasks for you in a cloud browser, from the app, over MCP or through the API. It is a paid service, separate from this repository: pay as you go, from $5.

```sh
claude mcp add --transport http pilotfish https://pilotfish-be.gai.ventures/mcp
```

|  | **Local** (this repository) | **Managed** |
| --- | --- | --- |
| Who does the work | Your agent's model, step by step | pilotfish does the whole task and returns the answer |
| Browser | Chrome on your computer, your own IP | A cloud browser that keeps going when your computer is off |
| Sign-ins | You sign in, or use the browser you are signed in to | Saved logins in an encrypted vault, with codes from your app, email or phone |
| Sites that block bots | You clear each check yourself | Handled for you, and you are asked last |
| Watching | The browser window | Live view, take control, replays and the cost of each task |
| The same job again and again | Your agent's model, each time | Connectors with fixed steps and no model, chained into errands on a schedule |
| Compliance | Under your own controls | SOC 2 Type II ([report](https://pilotfish.gai.ventures/security#soc-2)) |
| Price | Free | [Pay as you go](https://pilotfish.gai.ventures/pricing) |

[Open the app](https://pilotfish.gai.ventures/signup) · [Managed MCP docs](https://pilotfish.gai.ventures/docs/managed) · [Connectors](https://pilotfish.gai.ventures/docs/connectors) · [Pricing](https://pilotfish.gai.ventures/pricing)

## Questions

<details>
<summary><b>Is it really free?</b></summary>
<br>

The MCP and both SDKs' local browser are free and MIT licensed, with no account and no key. Your agent's own model reads the pages, so you pay your model provider as you already do. Only pilotfish's cloud costs money.

</details>

<details>
<summary><b>Which models and agents does it work with?</b></summary>
<br>

Any MCP client and any model that can call tools. This server makes no model calls of its own.

</details>

<details>
<summary><b>Can it see my passwords?</b></summary>
<br>

You type them into the browser window yourself, or set them in `PILOTFISH_SECRETS`, where the model only sees `{{name}}`. [How secrets are kept](https://www.npmjs.com/package/@gaiventures/pilotfish-mcp).

</details>

<details>
<summary><b>Does it solve CAPTCHAs?</b></summary>
<br>

The open MCP doesn't. It says <code>NEEDS A PERSON</code>, you clear the check in the window, and your agent carries on. The managed service handles them for you.

</details>

<details>
<summary><b>What is in this repository?</b></summary>
<br>

| Folder | What |
| --- | --- |
| `packages/mcp` | The open MCP server, `@gaiventures/pilotfish-mcp` |
| `packages/sdk`, `sdks/python` | The SDKs, `@gaiventures/pilotfish` and `pilotfish-ai` |
| `packages/mcp-managed` | A small relay to the hosted MCP, for clients that only start local servers |
| `packages/cdp`, `packages/browser` | Chrome over its DevTools Protocol: launching, pages, frames, input |
| `packages/perception` | Page outlines, refs, and what changed after each action |
| `packages/interrupts` | Cookie banners and ads |
| `packages/agent` | The rules every action passes: approvals, secrets, evidence |
| `reef` | The levels |
| `benchmarks` | The runners, tasks and results |
| `plugins/pilotfish-browser` | The plugin for Claude Code and Cursor |

</details>

> **AI agents:** read [pilotfish.gai.ventures/llms.txt](https://pilotfish.gai.ventures/llms.txt) for the product map, or [SKILL.md](https://pilotfish.gai.ventures/SKILL.md) to set pilotfish up for the person you work for.

## Build it and join in

```sh
npm ci && npm run build
npm test          # unit tests
npm run reef      # the levels, in a real Chrome
```

Pull requests are merged here. Start with [CONTRIBUTING.md](CONTRIBUTING.md), then the [roadmap](ROADMAP.md).
Ask anything in [Discussions](https://github.com/gAI-ventures/pilotfish-ai/discussions). Also here:
[governance](GOVERNANCE.md), [code of conduct](CODE_OF_CONDUCT.md), [changelog](CHANGELOG.md), and
[how to report a security problem](SECURITY.md) privately.

## Acceptable use

The MIT License covers the code, not what you automate with it. By using pilotfish you agree to automate only sites and
accounts you are authorized to use, in line with each site's terms and the law, and never to use it for:

- spam or creating accounts in bulk;
- collecting personal data you have no right to, credential harvesting or phishing;
- getting around blocks, bans, paywalls or rate limits a site has placed on you.

The hosted service has its own [terms](https://pilotfish.gai.ventures/terms).

---

<div align="center">

**If pilotfish saves you some tokens, [give it a star](https://github.com/gAI-ventures/pilotfish-ai). If it doesn't, [break it](https://github.com/gAI-ventures/pilotfish-ai/issues/new?template=break-the-fish.yml).**

[pilotfish.gai.ventures](https://pilotfish.gai.ventures) · [MIT](LICENSE) · made by [gAI Ventures](https://gai.ventures)

</div>
