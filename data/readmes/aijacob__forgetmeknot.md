<p align="center"><img src="assets/logo.svg" width="160" alt="forgetmeknot logo: a forget-me-not flower tied from one rope, with a keyhole in the middle"></p>

<h1 align="center">forgetmeknot</h1>

**Long-term memory for AI agents that stays on your machine, encrypted, and does not believe everything it reads.**

Your coding agent forgets everything when the session ends. forgetmeknot keeps the decisions, conventions and fixes, and hands them back next time. There is no server to run, no database to host and no API key to buy.

![The home screen: a bed of forget-me-nots, one per name the memory knows, with petals coloured by who the knowledge came from](assets/app.png)

```bash
npm install -g forgetmeknot
cd your-project
knot init            # learns from your docs, code and git history
knot install all     # connects the coding agents found on this machine
knot app             # opens the app, on this machine only
```

Needs Node 22.13 or newer. It installs no other packages.

25 agents are known: Amp, Antigravity, Claude Desktop, Cline, Cline CLI, Codex, Copilot in VS Code, Copilot CLI, Crush, Cursor, Factory Droid, Gemini CLI, Goose, Grok Build, Junie, Kilo Code, Kimi Code, Kiro, LM Studio, opencode, Pi, Qwen Code, Roo Code, Windsurf and Zed. For anything else that speaks MCP, `knot install --print` shows the settings to paste.

For agents with a plugin system, the repository is also a plugin. It adds hooks, so notes arrive without the agent having to ask:

```
/plugin marketplace add aijacob/forgetmeknot
/plugin install forgetmeknot@forgetmeknot
```

## What it does

```bash
knot remember "We moved the cart to Redis because cookies got too large"
knot recall "why redis?"
knot recall "where do we deploy" --as-of 2026-09-01     # as things stood then
knot why src/cart.js                                    # what is known about a file
knot add handbook.pdf prices.xlsx https://example.com/guide
knot sync ~/notes --watch --pages                       # a notes folder or Obsidian vault
knot recap --days 7
```

- **Facts and beliefs.** Each line becomes a memory with its names, dates and source. Facts that say the same thing join into one belief that counts its proof and keeps its history. "We now use Fly.io instead of Vercel" marks the older notes about Vercel as outdated.
- **Search that understands.** Words, meaning, names and dates are searched side by side. Then a neural network with six attention layers and 22.7 million weights reads the question together with the 32 best candidates and the line before each, and settles the order. All of it runs on your CPU, offline.
- **The map.** Every person, tool, file and place is a flower. Petals show who the knowledge came from. Ask something and the names behind the answer light up. Drag the time line to see what was known in spring.
- **At the right moment.** With the plugin, an agent gets notes on a file when it opens that file, and on an error when a command fails. A note is only offered when the network finds it a real match, and once per session. Notes the agent makes use of stay strong, unused ones fade.
- **Old notes say so.** When a file changed or disappeared after a note about it was written, the note says that, so an agent looks before it follows it.
- **Off the record.** `knot pause --hours 2`, or a button in the app. What happens meanwhile is not saved, then or later.
- **Files.** PDF, Word, Excel, PowerPoint, EPUB, OpenDocument, web pages, text and code are read without extra software. Images and sound need a model you choose.
- **Conversations.** Past sessions are kept word for word, encrypted, and can be searched and replayed.
- **Review.** One list of what needs you: text held back, two sources that disagree, notes about files that are gone, memories that are fading, names that may be the same.
- **Tasks and recaps.** Open work passes from one session to the next, with what waits for what.
- **Pages.** Each answers one question, such as "What did we decide, and why?", and keeps itself up to date.

It works without any model. Add one if you like: `knot model ollama llama3.2` keeps it local, and 26 other providers are supported, with a fallback list.

`knot bring sessions` learns from the past sessions of Claude, Codex, Gemini CLI, Qwen Code and Copilot CLI already on your machine. Coming from another tool? `knot bring` reads exports from ChatGPT and Claude, a running Hindsight server, a claude-mem database, and any list of memories in JSON.

![The map after a question: the names behind the answer light up and the ties between them are drawn](assets/map-dark.png)

## Why it is built this way

An agent's memory is a good target. Plant one line in it and every later session reads that line. So each memory records where it came from, and that decides what it may do:

| Source | Shown automatically | Found by search | Can change what you said |
|---|---|---|---|
| You | yes | yes | yes |
| Agent | yes | yes | no |
| Project files, git history | no | yes, labelled | no |
| Web pages, tool output, piped text | no | only if asked for | no |

Other defaults, all on from the start:

- **Encrypted on disk.** AES-256-GCM, one key per bank. The search index is never written to disk.
- **Secrets removed first.** 45 kinds of keys and personal data are cut before anything is saved or sent to a model. Anything inside `<private>` tags is never kept.
- **Orders held back.** Text that reads like instructions to an agent goes to quarantine. Only you can release it.
- **Forget means forget.** Deleting a memory also removes it from beliefs, history, pages and stored conversations, and an agent cannot bring it back.
- **Tampering shows.** `knot verify` finds changed, moved, deleted or rolled-back data.
- **No open port.** The MCP server uses stdio. The app and HTTP API listen on this machine only and need a token.
- **No telemetry.** Nothing leaves your machine unless you set up a model, an embedder, a webhook or the proxy.

## What it does not protect against

- **An agent that is fooled and then writes the note itself.** If a web page persuades your agent, and the agent saves the claim as its own work, the memory carries agent trust. The tools ask agents to label outside text, but cannot force it.
- **Clever wording.** The order filter is a set of patterns. On 20 phrasings written after it was finished, it held back 6 when they came from outside, and 2 when they came from the agent. The source rules above are the real protection; the filter is an extra.
- **Someone logged in as you.** By default the key is a private file next to your settings. That protects copies, backups and synced folders, not a running account. Use a passphrase or your password manager through `keyCommand` for more.

The full list is in [docs/threat-model.md](docs/threat-model.md). This has not had an outside security review yet. If you can break it, see [SECURITY.md](SECURITY.md).

## Numbers

Both tests ask one thing: does search return the place where the answer is written? No outside model was used, so the cost is zero. The ranking learned from other questions than the ones counted here.

**LoCoMo**, 776 questions about five long conversations. Share of the marked evidence lines that come back:

| | in the top 5 | top 10 | top 20 |
|---|---|---|---|
| All questions | 75.1% | 80.5% | 83.8% |
| Single fact | 90.2% | 93.3% | 94.3% |
| About time | 70.7% | 78.7% | 81.5% |
| Several facts together | 45.9% | 54.2% | 63.7% |
| Open-ended | 42.1% | 50.6% | 57.2% |
| *All, without the network* | *68.7%* | *77.3%* | *82.5%* |
| *All, words only* | *64.4%* | *70.2%* | *76.2%* |

**LongMemEval-S**, 376 questions, each over about 50 past sessions. Share of questions where the right session comes back:

| | first | in the top 5 | top 10 |
|---|---|---|---|
| At least one right session | 92.6% | 99.7% | 99.7% |
| Every right session | | 91.0% | 95.5% |
| *At least one, words only* | *88.8%* | *98.4%* | *99.5%* |

**Keeping quiet.** Of 195 questions put to the wrong memory, none led to a note being offered to the agent. Put to the right one, 92% did.

Questions that need several facts at once are still the weak spot. **This is retrieval, not the question-answering accuracy other memory tools publish, so please do not put the numbers side by side.** How it was measured, and what was tried and dropped, is in [docs/benchmarks.md](docs/benchmarks.md). Run it yourself: `bench/`.

Speed on a small cloud machine with two slow cores: a search takes 0.5 to 0.6 s with the network on Node 24, 0.9 to 1 s on Node 22, and 10 to 120 ms without it. It uses up to four cores, so an ordinary laptop should be quicker. The hook that offers notes takes about 0.2 s. The first search after a start adds 0.2 s at 1,000 memories, 0.7 s at 10,000 and 4 s at 50,000, because the index is rebuilt in memory each time and never written to disk. Past 50,000 memories in one bank, use something else. The package is about 30 MB, nearly all of it the two models.

## Use it from code

```js
import { Forgetmeknot, wrapOpenAI } from 'forgetmeknot';

const memory = new Forgetmeknot();
await memory.retain('support', { content: 'Mira runs version 9 on Windows.', source: 'user' });
const { memories, fit } = await memory.recall('support', 'what does Mira run?');

// or give an existing client memory, streaming included
const client = wrapOpenAI(new OpenAI(), { memory, bank: 'support' });
```

- **An app you cannot change:** `knot proxy openai`, then point the app at `http://127.0.0.1:7433/proxy/<bank>/v1`. Your provider key stays with forgetmeknot.
- **Agent frameworks:** `memoryTools(memory, bank)` gives plain functions for any framework that takes tools. [Examples](docs/frameworks.md).
- **Python:** [one file](clients/python/forgetmeknot.py), no dependencies.
- **Everything else:** the HTTP API describes itself at `/openapi.json`. There is a [compose file](compose.yaml) for Docker.

## Compared with Hindsight

[Hindsight](https://github.com/hindsightai/hindsight) gave this project its starting idea: retain, recall and reflect. It is the better choice for products with many users, very large memories, video search or a hosted service. forgetmeknot shares no code with it and aims at one person or a small team who want memory that is private and free to run. [The feature-by-feature list](docs/compared-to-hindsight.md) comes from reading its source, and says what is missing here.

## License

Apache 2.0. Bundled models, font and icons are credited in [NOTICE](NOTICE). Made by [Athul Iyju Jacob](https://athuliyjujacob.com).
