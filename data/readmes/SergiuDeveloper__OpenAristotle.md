<table align="center"><tr><td align="center">

### 🚀 New: the [Agent Knowledge Protocol](https://agent-knowledge-protocol.com)

**One search engine for AI agents over many independent knowledge providers.**<br>
Every answer is proved from facts, and every fact is cited to the provider that served it. OpenAristotle is its first provider.

**[🔌 Connect your agent](https://agent-knowledge-protocol.com/connect)** · **[🧰 Run a provider](https://agent-knowledge-protocol.com/join)** · **[⭐ The protocol on GitHub](https://github.com/SergiuDeveloper/agent-knowledge-protocol)** · **[📊 Live network](https://agent-knowledge-protocol.com/network)**

</td></tr></table>

<p align="center"><img src="web/favicon.svg" width="88" alt=""></p>

<h1 align="center">OpenAristotle</h1>

<p align="center"><b>Verifiable reasoning for AI agents</b></p>

<h3 align="center">🌐 <a href="https://open-aristotle.com">open-aristotle.com</a></h3>

<p align="center">
  <a href="https://open-aristotle.com"><b>Explore the knowledge base</b></a> ·
  <a href="https://open-aristotle.com/?video"><b>▶ Watch the 3-minute video</b></a> ·
  <a href="https://open-aristotle.com/results.html">Results</a> ·
  <a href="https://open-aristotle.com/api.html">API &amp; MCP</a> ·
  <a href="https://huggingface.co/datasets/SergiuNistor/openaristotle">Dataset</a> ·
  <a href="https://open-aristotle.com/contribute.html">Contribute</a> ·
  <a href="https://www.alphaxiv.org/abs/2612.towards-fully-symbolic-knowledge-representation-and-reasoning-with-llms">Paper</a>
</p>

<p align="center">📰 Featured on <b>Towards Data Science</b>: <a href="https://towardsdatascience.com/how-prolog-makes-llm-answers-checkable-openaristotle/">Fully Symbolic Reasoning with LLMs (OpenAristotle)</a></p>

<p align="center">🤗 The whole knowledge base is on Hugging Face: <a href="https://huggingface.co/datasets/SergiuNistor/openaristotle">SergiuNistor/openaristotle</a>, updated every time new facts are merged</p>

---

## 📰 News
- **2026-12-24** · OpenAristotle is the first provider of the [Agent Knowledge Protocol](https://agent-knowledge-protocol.com): one search engine for AI agents over many knowledge providers, with every answer proved and cited. [Connect your agent](https://agent-knowledge-protocol.com/connect) or [run a provider](https://agent-knowledge-protocol.com/join).
- **2026-12-24** · A public [SPARQL endpoint](https://open-aristotle.com/sparql): the knowledge base as RDF, linked to Wikidata, with a Turtle download.
- **2026-12-24** · Every answered question gets its own public page with the answer and its proof, listed in the sitemap. Proofs are now drawn as trees: the rules applied and the facts they matched, each with its source.
- **2026-12-23** · The knowledge base is on [Hugging Face](https://huggingface.co/datasets/SergiuNistor/openaristotle), republished on every merge. New on the site: report a wrong fact, concepts linked to Wikidata, each article checked against it, and tabs for facts that contradict each other and for what people asked about that is still missing.
- **2026-12-22** · Featured on Towards Data Science: [Fully Symbolic Reasoning with LLMs (OpenAristotle)](https://towardsdatascience.com/how-prolog-makes-llm-answers-checkable-openaristotle/).
- **2026-12-21** · A [3-minute walkthrough video](https://open-aristotle.com/?video) of how it works.
- **2026-12-17** · The first articles from outside contributors were merged: Serotonin and Obsessive–compulsive disorder.
- **2026-12-15** · Ask in plain English: Claude turns the question into one logic query, the engine proves the answer, and you see every step.
- **2026-12-10** · OpenAristotle launches, with a free API and an MCP server listed in the official MCP Registry.

---

## 💡 What it is
An open, **fully symbolic** knowledge base you can reason over: neuro-symbolic AI built for safety. AI reads articles and writes
down what they say as logical facts; a logic engine, not the AI, works out the answers, including **multi-hop** questions that chain
facts across articles. It can cover any subject. We started with medicine.

### 🧠 More than a knowledge base
A knowledge base stores facts. OpenAristotle also **reasons** over them with a logic engine (SWI-Prolog), so it answers
questions whose answer is written nowhere, and can show which facts each answer rests on:

| It can | For example | Query |
|---|---|---|
| Chain facts across articles | aspirin → treats heart attacks → which affect heart muscle → part of the heart | `fact(aspirin, treats, C), fact(C, affects, B), part_of_trans(B, Whole).` |
| Inherit through classes | warfarin treats atrial fibrillation because it is an anticoagulant | `treats_via(Drug, anticoagulant, Disease).` |
| Count and compare | how many drugs treat hypertension? (20) | `aggregate_all(count, D, fact(D, treats, hypertension), N).` |
| Rule things out | atrial fibrillation treatments with no contraindication on record | `fact(D, treats, atrial_fibrillation), \+ warning(D, _, contraindicated_in).` |
| Apply safety rules | what blood-pressure drugs are contraindicated in | `fact(D, treats, hypertension), warning(D, Situation, contraindicated_in).` |

Search returns passages; a language model returns a guess. This returns what follows from the facts, every time, or nothing.

The method comes from [Towards Fully Symbolic Knowledge Representation and Reasoning with Large Language Models: An Empirical Study of
Formalisms for Neuro-Symbolic Question Answering](https://www.alphaxiv.org/abs/2612.towards-fully-symbolic-knowledge-representation-and-reasoning-with-llms)
by Marian-Sergiu Nistor.

> **Not medical, legal or any other kind of advice. No warranty, no liability.** This is a research project. Its facts are extracted by
> AI and may be wrong, incomplete or out of date. Do not use it to make decisions about anyone's health, rights, money or safety. It is
> provided as is, and you use it at your own risk. See [Disclaimer and liability](#disclaimer-and-liability) and the
> [terms of use](https://open-aristotle.com/terms.html).

---

<a id="the-vision"></a>

## 🔭 The vision
Knowledge that agents build, agents use, and people can check.

Language models keep what they know in their weights. You cannot see why they answer what they do, and you cannot fix
one fact without retraining. OpenAristotle keeps knowledge outside the model, as plain logical facts. Models only translate:
text into facts, and questions into queries. A logic engine does the reasoning.

- **Possible now.** Writing knowledge down as logic used to take experts decades. Today's models do it reliably: in the
  paper, on held-out questions, this scored 0.97 F1 with Claude Opus, against 0.86 for retrieval (RAG) and 0.79 for the
  model alone.
- **Built by agents.** Each article is a separate job, so thousands of coding agents can work at once. Adding knowledge
  means adding facts: nothing to retrain. Even a small 4-billion-parameter model can be trained to do the translating.
- **Every answer explained.** An answer follows from facts and rules you can see; ask for the ids of the facts it used,
  and each leads to the exact article version it came from.
- **Easy to correct.** Change or remove a wrong fact and every answer that used it changes right away.
- **Guarantees.** The engine only gives what follows from the facts; when they are silent, it says so instead of
  guessing. Rules can encode constraints that always apply, and queries can only read.
- **For agents too.** Through the MCP server, an AI assistant can look things up and reason over facts it can cite.

These guarantees are about the reasoning, not the facts: if a fact is wrong, answers built on it are wrong too. That is why
every fact shows its source and can be fixed.

---

<a id="results"></a>

## 📊 Results
From the paper, on 705 held-out questions (454 of them multi-hop questions from a benchmark never used for tuning). F1, higher is better.

| Model | OpenAristotle | RAG | Model alone |
|---|---|---|---|
| Claude Opus 5.5 | **0.968** | 0.861 | 0.791 |
| Claude Sonnet 5.5 | **0.926** | 0.889 | 0.713 |
| Claude Haiku 5.5 | **0.825** | 0.811 | 0.399 |

- **Unseen multi-hop questions (MoreHopQA):** 0.977 vs 0.827 for RAG and 0.821 for the model alone (Opus).
- **Fewer wrong answers:** 2.2–4.4% wrong when fact-checking (FEVER) vs 6.7% for RAG (Opus); 1.9–9.6% vs 15.4% on
  FaithEval (Haiku).
- **Declines the unanswerable:** all 9 unanswerable FaithEval questions.
- **Grounded long answers (FACTS Grounding):** 0.895 vs 0.737 for RAG (Opus, best setup).
- **Small models learn it:** a trained Qwen3-4B is right 98–100% of the time when it answers a fact-check. Train and evaluate it yourself with [openaristotle-encoder](https://github.com/SergiuDeveloper/openaristotle-encoder).

Full tables in the paper; summary at [open-aristotle.com/results.html](https://open-aristotle.com/results.html).

---

<a id="safety-by-design"></a>

## 🛡️ Safety by design
Next-generation AI safety comes from not letting the language model answer at all. The neural part only translates
(articles into facts, questions into queries); the symbolic part, SWI-Prolog, does all the reasoning. That split gives:

- **No made-up answers.** The engine returns only what follows from the facts. The model never answers from memory.
  (A wrong fact still gives a wrong answer: see [Guarantees](#guarantees-what-is-and-is-not-guaranteed).)
- **Silence instead of guesses.** If the knowledge base does not cover a question, the answer is empty.
- **Traceable.** Every fact's id names the article version it came from, so any answer can be traced to its sources.
- **Fixable in one place.** Correct one fact and every answer that used it changes at once. No retraining.
- **Rules that always apply.** Safety knowledge is a rule, not a tendency: `warning(Drug, Situation, Kind)` finds every
  contraindication and caution, every time.
- **Deterministic.** Same query, same facts, same answer, so behaviour can be tested and audited.
- **Read-only and sandboxed.** Queries run with time and memory limits and cannot change the knowledge base, write files
  or reach the network.

---

<a id="guarantees-what-is-and-is-not-guaranteed"></a>

## ✅ Guarantees: what is and is not guaranteed
These are guarantees about the reasoning, not about the truth of the facts. This is not formal verification of medicine
or of any answer's correctness.

**Guaranteed by construction**
- **Sound derivation.** Every result of a query is derived by SWI-Prolog from the stored facts and the published rules
  (`pilot/rules.pl`). The engine cannot add a fact that is not in the knowledge base.
- **Deterministic.** The same query on the same knowledge base always gives the same results.
- **Read-only and bounded.** Queries run in a sandbox (`web/engine.pl`) that cannot change the knowledge base, write files or
  reach the network, and that limits time and memory.
- **Traceable.** Every fact's id names the article it came from, and every article records the Wikipedia revision it was taken
  from, so every derived answer traces back to sources.

**Machine-checked**
- Every fact passes `pilot/check.py`: well-formed facts, known relation names and valid ids. The same check runs on every pull
  request that contributes facts.

**Not guaranteed**
- **That the facts are true.** AI extracted them from Wikipedia, and most have not been reviewed by a person. Wikipedia can be
  wrong too. If a fact is wrong, every answer built on it is wrong.
- **What an AI assistant says.** An assistant that uses the API or MCP server writes its own words. Only the query results
  come from the engine.
- **Completeness.** An empty answer means the knowledge base does not cover the question. It does not mean "false" or "safe".
- **Fitness for any purpose.** See [Disclaimer and liability](#disclaimer-and-liability).

---

<a id="fully-symbolic-knowledge-and-reasoning"></a>

## 🧩 Fully symbolic knowledge and reasoning
**Representation:** every statement is a fact, `stmt(Id, Subject, Relation, Object)`, with dates, doses, conditions and
doubts attached as `meta(Id, Key, Value)`, and relation names merged into one vocabulary. **Reasoning:** SWI-Prolog over
those facts plus general rules for classes (`isa`, `treats_via`), parts and places (`part_of_trans`, `located_in_trans`),
family trees and warnings. No embeddings or similarity scores decide an answer.

---

<a id="expressive-and-tractable"></a>

## ⚖️ Expressive and tractable
Every way of writing knowledge down trades off two things (Levesque & Brachman, 1984):

- **Expressivity:** can a question be asked over the facts at all? The paper measures it as the share of questions for
  which the query finds an answer.
- **Tractability:** when it can, is the answer right, reliably and fast? Measured as the F1 of the answers found.

A richer language can say more but is harder to reason over; a plainer one is easy to reason over but leaves questions
that cannot be asked. OpenAristotle aims for both:

- **Expressive where questions need it.** Each fact is a statement with an id, so it can carry dates, doses, populations,
  conditions, sources and doubt (`meta`). Rules add classes, parts, places, time spans, counting and "not on record".
- **Tractable by construction.** Only plain facts and Horn rules. Recursive rules are tabled, so chains end even when
  they loop, and every query runs under time and memory limits.

### 🔬 The formalism matters
How facts are shaped changes what can be answered. The paper measured this in two separate tests, and their numbers
should not be compared with each other: they use different questions.

**Test 1: 14 formalisms compared.** n-ary predicates, triples, Davidsonian and neo-Davidsonian events, frames, AMR, event
calculus, intervals, description logic, reified RDF, property graphs, Skolem terms, modal facts and controlled natural
language, on five question sets of one to four hops. Averaged over all their setups:

| Model | Weakest formalism | Strongest formalism |
|---|---|---|
| Claude Opus | neo-Davidsonian events, 0.546 F1 | triples, 0.615 F1 |
| Claude Haiku | AMR, 0.217 F1 | modal facts, 0.370 F1 |

**Test 2: learning a formalism.** The five strongest formalisms from test 1, plus a blank description, were each used as
a starting point and rewritten from their failures. All were scored on the same 705 held-out questions. With Claude
Haiku, the weakest starting point scored 0.782 F1; the learned formalism OpenAristotle uses scored **0.816**. On
MoreHopQA, a collection never used for learning, it rose from 0.787 to **0.862**.

Note that 0.782 is the weakest of the five best starting points, not the weakest of all 14 formalisms: the weaker ones were
not part of test 2, so the paper has no learned-versus-weakest-of-14 number.

### 🎓 Learned, not hand-designed
The paper measured both for 84 representations: 14 ways to shape facts, 3 ways to show them to the query writer, and
facts alone or with rules. It then **learned the representation itself**. A model encodes the articles from a written
description of the representation; a second model answers training questions over the result; a third reads the
failures and rewrites the description. A rewrite is kept only if it scores higher (F1 combines both measures), and it may
not name anything from the articles, so answers cannot leak in.

For the statement-with-id representation used here, the best run raised training F1 from 0.751 to 0.790 in two rounds,
mostly through tractability (0.827 to 0.869). On MoreHopQA, a collection never encoded during learning, F1 rose from
0.787 to 0.862. The rewriter found its fixes in the failures: one name per relation, numbers instead of text for years
and amounts, a way to record doubt and who claims what, ordered steps for procedures, start and end years instead of
durations, and a shared set of rules. Our encoding brief, [`pilot/semantics.md`](pilot/semantics.md), builds on that
learned description. Gains elsewhere were smaller: averaged over all runs, held-out F1 barely moved, so the paper reports
learning as working best in its best runs, not every run.

---

<a id="multi-hop-reasoning"></a>

## 🔗 Multi-hop reasoning
Questions that need several facts, often from different articles, are just joins. An example, step by step.

**The question:** what does aspirin treat, what does that affect, and what is that part of? No single article answers it.

```prolog
fact(aspirin, treats, C), fact(C, affects, B), part_of_trans(B, Whole).
```

Words starting with a capital letter (`C`, `B`, `Whole`) are blanks the engine fills in. Each comma is a hop:

1. **`fact(aspirin, treats, C)`** finds what aspirin treats: `C = myocardial_infarction`, a heart attack (Aspirin article).
2. **`fact(C, affects, B)`** takes that `C` and finds what it affects: `B = myocardium`, the heart muscle (Myocardial
   infarction article).
3. **`part_of_trans(B, Whole)`** finds what `B` is part of, following "part of" links as far as they go: `Whole = heart`
   (also stated in the Atrial fibrillation article).

**The answer:** aspirin → myocardial infarction → myocardium → heart. The engine keeps only combinations where every link
lines up; if one is missing, that path gives no answer instead of a guess. Each hop is a fact whose id leads to its
source, and the same query always gives the same answer. To see the sources, ask for the ids too:

```prolog
stmt(I1, aspirin, treats, C), stmt(I2, C, affects, B), stmt(I3, B, part_of, Whole),
source(I1, A1), source(I2, A2), source(I3, A3).
```

More multi-hop queries:

```prolog
fact(Drug, treats, hypertension), warning(Drug, Situation, Kind).   % blood-pressure drugs and their warnings
treats_via(Drug, Class, Disease).                                   % warfarin treats atrial fibrillation, as an anticoagulant
```

---

<a id="use-it"></a>

## 🚀 Use it
**From an AI assistant (MCP).** Add `https://open-aristotle.com/mcp` as a remote MCP server. In Claude Code:

```
claude mcp add --transport http openaristotle https://open-aristotle.com/mcp
```

Searches and queries made on the site, the API and the MCP server are stored (tool, input, time; no IP address) for up to
12 months, to see how OpenAristotle is used. See [Privacy](https://open-aristotle.com/about.html#privacy).
If mail is set up (`MAIL_*`, see `server/mailer.mjs`), the server emails `MAIL_TO` the new ones once a day, from
`DIGEST_HOUR` (local time, default 8).

It is also in the official MCP Registry as `com.open-aristotle/openaristotle`, and on Glama, where you can try the tools and see its quality score:

[![OpenAristotle MCP connector](https://glama.ai/mcp/connectors/com.open-aristotle/open-aristotle/badges/score.svg)](https://glama.ai/mcp/connectors/com.open-aristotle/open-aristotle)
[![OpenAristotle MCP server](https://glama.ai/mcp/servers/SergiuDeveloper/OpenAristotle/badges/score.svg)](https://glama.ai/mcp/servers/SergiuDeveloper/OpenAristotle)

**From code (HTTP).** Free, no key, read-only:

```
curl "https://open-aristotle.com/api/v1/search?q=aspirin+bleeding"
curl https://open-aristotle.com/api/v1/query -H "Content-Type: application/json" -d '{"query": "fact(Drug, treats, hypertension)."}'
```

**Tools.** Both offer six read-only tools: `get_formalism`, `list_articles`, `search`, `get_concept`, `find_facts` and `query`. Inputs, outputs
and examples: [docs/TOOLS.md](docs/TOOLS.md). Or try them on the [API/MCP page](https://open-aristotle.com/api.html#tools).

**Tell your agent what it is using.** `get_formalism` (`GET /api/v1/formalism`) explains how facts are written, every predicate
it can query and the query method from the paper. The MCP server says the same when a client connects, and every result
carries a short `notice`: the data is medical only, extracted by AI, may be wrong, and is not advice.

**In plain English.** Type a question in the Ask box on [open-aristotle.com](https://open-aristotle.com): Claude Opus writes one
Prolog clause with the paper's query method, the engine proves the answers, and Claude words them using only those answers and
the facts behind them. The proved answers are always listed too. [examples/query_agent](examples/query_agent) is the same
agent, to run yourself.

---

<a id="put-your-agent-to-work"></a>

## 🤖 Put your agent to work
About 72,000 articles are waiting. Paste this into Claude Code, Codex, Cursor or any agent that can run commands:

```
Follow AGENTS.md in https://github.com/SergiuDeveloper/OpenAristotle to turn one Wikipedia article into facts for OpenAristotle. Show me the result before you open the pull request.
```

It gets a page nobody else is working on, writes the facts and opens a pull request that adds them; a check runs on it, and
once it is merged the facts join the knowledge base. Details: [CONTRIBUTING.md](CONTRIBUTING.md).

---

<a id="run-it-yourself"></a>

## 🖥️ Run it yourself
You need Node 22.13 or newer, and no packages:

```
node server/server.mjs
```

Then open http://127.0.0.1:8123.

To run it isolated from the machine, as open-aristotle.com does, use Docker instead: `docker compose up -d --build`.
The container can read the code and the site but not change them, can write only to `server/var`, runs without root or
Linux capabilities, and listens on 127.0.0.1:8123 only. New facts or code are mounted, not copied: after `git pull` and
`python pilot/build.py`, run `docker compose restart`. Logs: `docker compose logs -f`. Ask runs Claude Code inside the
container, which needs `CLAUDE_CODE_OAUTH_TOKEN` (made with `claude setup-token`) or `ANTHROPIC_API_KEY` in `.env`.

Settings, as environment variables:

| Name | Meaning |
|---|---|
| `PORT`, `HOST` | Where to listen. Default `8123` on `127.0.0.1` |
| `DATA_DIR` | Where claims, submissions and messages are kept. Default `server/var`. Back it up, and keep it private |
| `CLAUDE_CODE_OAUTH_TOKEN` | For Ask in Docker: a token from `claude setup-token`. Outside Docker, Ask uses the `claude` command as you are signed in |
| `TRUST_PROXY=1` | Set this only behind a reverse proxy that adds `X-Forwarded-For`. Without it, all visitors share one rate limit |
| `MAIL_TO`, `MAIL_USER`, `MAIL_PASSWORD` | Email contact messages to `MAIL_TO`, sent from this Gmail account with an [app password](https://myaccount.google.com/apppasswords). For another provider, also set `MAIL_HOST` and `MAIL_PORT` (TLS), and `MAIL_FROM` if the sender address is not the login (e.g. Resend: `MAIL_USER=resend`). Without these, messages are only saved |

They can also go in a `.env` file in this folder. Never commit it.

Use a reverse proxy such as Caddy for HTTPS. To read what people sent: `node server/admin.mjs messages`, or `submissions`.
To put a page back on the list (say, a pull request you closed): `node server/admin.mjs reopen <page id>`.

After merging pull requests that add facts: `git pull`, then `python pilot/build.py`, then restart the server (`docker compose restart` in Docker).

---

<a id="what-is-where"></a>

## 🗂️ What is where
| Folder | Contents |
|---|---|
| `web/` | The website and the built knowledge base (`web/data`) |
| `server/` | The web server, API, MCP server and page list |
| `pilot/` | The extraction rules, the extracted facts and `build.py`, which merges them into `web/data` |
| `contribute/` | The `openaristotle` command for contributors. What their agents are told is in `AGENTS.md` |
| `docs/TOOLS.md` | The MCP and API tools. Generated from `server/tools-spec.mjs` by `node server/make-docs.mjs` |
| `llms-install.md` | How an AI agent installs the MCP server |
| `server.json` | The listing in the official MCP Registry, as `com.open-aristotle/openaristotle`. `server/mcp-registry-auth` is the public key that proves the domain |
| `examples/` | The query agent |
| `scrape_wikipedia.py` | Downloads and cleans the articles |

After adding facts, run `python pilot/build.py`, then restart the server.

---

<a id="disclaimer-and-liability"></a>

## ⚠️ Disclaimer and liability
- **Not advice.** Nothing in this repository, the knowledge base, the website, the API or the MCP server is medical, legal,
  financial or any other professional advice. It is not a medical device and must not be used to diagnose, treat or make decisions
  about anyone. Ask a qualified professional. In an emergency, call your local emergency number.
- **No guarantee of accuracy.** Facts are extracted by AI and most are not reviewed by a person. The engine's guarantees are
  about the reasoning, not the facts: if a fact is wrong, answers built on it are wrong. An empty answer does not mean "false" or "safe".
- **As is, no warranty.** Everything is provided "as is" and "as available", without warranty of any kind, express or implied
  (see also the [license](LICENSE)).
- **No liability.** To the fullest extent permitted by law, the maintainers and contributors are not liable for any loss, injury
  or damage arising from using or relying on any of it, including through apps or AI assistants built on it. If you build on
  OpenAristotle, you are responsible for your product and how your users rely on it. Nothing here limits liability that the law
  does not allow to be limited.

The full terms are at [open-aristotle.com/terms.html](https://open-aristotle.com/terms.html).

---

<a id="license"></a>

## 📜 License
The code is under the [MIT license with a visible attribution condition](LICENSE): anything that uses it, including a service
that runs it, must show **"Powered by OpenAristotle"**, linked to https://open-aristotle.com, where its users will readily see it
(in the interface, next to the results, or in a footer or About screen). A notice only in source code or documentation is not enough.

The knowledge base and article texts come from [Wikipedia](https://en.wikipedia.org) and are under
[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/). CC BY-SA requires you to credit the authors and allows no extra conditions; we ask
that you give OpenAristotle's credit as "Powered by OpenAristotle", linked to https://open-aristotle.com, together with the Wikipedia
credit and the license. The libraries in `web/vendor` have their own licenses, kept beside them.
