# People API

**Give it a company's website. It tells you who runs it, what it does, what happened there lately and who may buy from it. Every answer links the page it came from.**

Open source, MIT. [Try it now, no account](https://trysumora.com/people-api) · [Docs](https://freeapi.trysumora.com/docs) · [How it was tested](https://trysumora.com/benchmark)

![vercel.com, four questions, four real answers with their pages](.github/images/four-questions.png)

```sh
npx sumora login            # a key by e-mail: 200 answers free, no card
npx sumora who vercel.com   # Guillermo Rauch, CEO, https://vercel.com/
```

In Claude, ChatGPT, Cursor, VS Code or Codex add `https://freeapi.trysumora.com/mcp` and sign in. Or [run all of it yourself](#run-it-yourself) and pay us nothing.

**Same question, 79 companies: we named the right person 49 times, Treg 24, Monid 17.** Our own test, with [every vote public](https://github.com/Sumora/whorunsit-benchmark) and [where we lose](#how-good-is-it).

## The four questions

| Question | Ask | You get |
| - | - | - |
| **People:** who runs this company? | `GET /v1/who?website=acme.com` | name, job, how sure, the page that says so |
| **Company:** what is this company? | `GET /v1/company?website=acme.com` | what it does, where it is, size, year, contact; a proof for each fact |
| **Signals:** what happened there lately? | `GET /v1/signals?website=acme.com&days=7` | hiring, funding, launches and more, with date, proof and why it matters |
| **Buyers:** who has a reason to buy from me now? | `GET /v1/buyers?website=your-own.com` | up to ten companies that may need what you sell, because something happened there, with day, proof and reason. New: the reason is a conclusion, so read the page before you write. Costs half a cent for each company |

Everything is here: the code that finds, the whole service around it (accounts, keys, credit, payments, limits, MCP), the tests, and [the comparison with others](https://trysumora.com/benchmark). Only our own secret keys are not. MIT licence: you may run it for others too.

### Use ours

[freeapi.trysumora.com](https://freeapi.trysumora.com). A key takes a minute, comes with $1 of credit and needs no card. An answer costs half a cent (buyers: each company), so that is 200 answers. When nothing is found, you pay nothing.

```sh
curl "https://freeapi.trysumora.com/v1/who?website=trysumora.com" -H "Authorization: Bearer YOUR_KEY"
```

```json
{
  "found": true,
  "name": "Devansh Ranjan",
  "job": "Co-Founder and CEO",
  "sure": "sure",
  "source": "https://trysumora.com/",
  "charged_usd": 0.005
}
```

**In your code or terminal:** `npm install sumora` or `pip install sumora` ([JavaScript](packages/js), [Python](packages/python)). `npx sumora login`, then `npx sumora who acme.com`.

**For an agent**, paste this: `Read https://freeapi.trysumora.com/llms.txt and set it up for me`. **In Claude, ChatGPT, Cursor, VS Code or Codex** add the MCP address `https://freeapi.trysumora.com/mcp` and sign in. You need no key ([how](https://freeapi.trysumora.com/docs#agents)). An app that starts MCP servers itself takes `npx -y sumora mcp` or `uvx sumora mcp`. Claude Code can also take it as a [plugin](plugin): `/plugin marketplace add Sumora/people-api`, then `/plugin install sumora-free-api@sumora`.

Want to see the tools before you add them? They are on Glama: [the hosted address with its four tools](https://glama.ai/mcp/connectors/com.trysumora/free-api) and [the server you run yourself](https://glama.ai/mcp/servers/Sumora/people-api).

### Run it yourself

With your own keys ([which ones](finder#keys)):

```sh
pip install sumora-finder
export GEMINI_API_KEY=...  LINKUP_API_KEY=...
people-finder acme.com
sumora-finder          # the same as an MCP server on your computer
```

[`finder/`](finder) works alone on your computer. [`api/`](api) is the hosted service around it: accounts, credit, limits, MCP.

## How good is it?

We asked our People question, Treg and Monid about the same 79 companies, drawn by lot, and let AI readers who did not know whose answer they saw look every name up.

![Right names out of 79, against what one right name costs](.github/images/test.png)

| | right | wrong | undecided | nobody named |
| - | - | - | - | - |
| **This finder** | **49** | 12 | 3 | 15 |
| Treg | 24 | 12 | 5 | 38 |
| Monid | 17 | 14 | 2 | 46 |

Of the 36 names it called "sure", 32 were right. So: trust "sure", check "likely". (Since then "sure" also needs the company's own page, a register or two websites that agree. In that test it would have turned one right "sure" into "likely", and nothing else.) It was run once, about three hours after the others, after its code was fixed (28 December 2026, UTC). The rules, the companies and the verdicts are in [whorunsit-benchmark](https://github.com/Sumora/whorunsit-benchmark). The test is ours, so read how it was done before you believe it.

An earlier build had already been tried on the same 79 companies and got 52 right.

**Again, with open-source tools (29 December, 30 new companies, all with the same small model and the same search):** this finder 23 right, [Local Deep Research](https://github.com/LearningCircuit/local-deep-research) 22, [CEO Finder](https://github.com/Aboodseada1/CEO-Finder) 17, [ScrapeGraphAI](https://github.com/ScrapeGraphAI/Scrapegraph-ai) 11. We and Local Deep Research are level.

**Company facts (28 December, 60 companies, seven facts each):**

| | right of 420 | wrong | undecided | nothing said |
| - | - | - | - | - |
| **Our company finder** | **281** | 7 | 6 | 126 |
| [Crawl4AI](https://github.com/unclecode/crawl4ai) | 247 | 12 | 3 | 158 |
| ScrapeGraphAI | 222 | 12 | 4 | 182 |
| People Data Labs, free file | 151 | 24 | 21 | 224 |

On websites that open, Crawl4AI is as good as we are (247 to our 250 at 51 companies). Our lead comes from websites it could not open. We knew the size of only 4 of the 60 companies, the free People Data Labs file of 23. All tools, all votes and what this cannot tell you: [trysumora.com/benchmark](https://trysumora.com/benchmark).

**Signals (29 December, 36 companies, 63 true events): here we lose.** One plain web search with a small model found 23 events and got 18 wrong. [smolagents](https://github.com/huggingface/smolagents) found 17 (13 wrong), [GPT Researcher](https://github.com/assafelovic/gpt-researcher) 16 (22 wrong), our signal finder 8 (1 wrong). It is careful and misses too much; an empty answer does not mean that nothing happened. Pull requests are welcome. That was the version of commit `5068807`. The finder was reworked afterwards (`91ac89b`) to miss less; the new one has not taken a public test yet, so these numbers stay until it does.

**Buyers: not tested in public yet.** It is new. Its reasons are conclusions, so read the page before you write to anybody. We will put a test here when there is one.

**What a right name costs:** with the hits of that test and today's prices about 0.7 cents here, 0.8 at Treg and 2.0 at Monid. One call costs less at Treg, but it names nobody more often. On your own computer you pay your model (about 0.2 cents a company) and your search service, and us nothing.

**What it is not:** the fastest. In that test half of the answers took more than 11 seconds, Treg's 4. The search behind our server can change; the test was run with Linkup.

## What it does not do

- No e-mail addresses or telephone numbers of persons, nothing about a person beyond the job.
- It does not open LinkedIn, Facebook, Instagram, X or Reddit, or anything behind a log-in. A web search can show a line from them, and then we link to it.
- It asks `robots.txt` and takes a no for a no.
- No list of people is kept. A copy of an answer is deleted after 30 days at most.

You run a company and do not want to be named? [Leave me out](https://freeapi.trysumora.com/remove) works at once, without an account.

## Help

Wrong answers are the most useful thing you can send: [open an issue](../../issues/new/choose). How to change the code: [CONTRIBUTING.md](CONTRIBUTING.md).

Made by [Sumora](https://trysumora.com). The part that needs no key at all is a package of its own: [whorunsit](https://github.com/Sumora/whorunsit).

The name Sumora and its sign are ours and not part of the licence. If you run this for others, put your own in [`api/public/static/logo.png`](api/public/static/logo.png), `touch.png` and `share.png`, the picture for shared links, and leave out [`plugin/`](plugin): it points to our server.
