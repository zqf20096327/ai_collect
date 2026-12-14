# Awesome 100x Prompts

**English** | [简体中文](README.zh-CN.md) | [繁體中文](README.zh-TW.md) | [日本語](README.ja.md) | [한국어](README.ko.md) | [Español](README.es.md)

A curated collection of "delusional" prompts for coding agents, started by [lauren (@poteto)](https://x.com/poteto): the original posts, copy-paste prompts sorted by task, each with the verification it needs, and a log of real results from people who tried them, failures included.

> Unofficial. This repo only collects and organizes. The ideas belong to @poteto; posts are quoted briefly and linked. Chinese-speaking communities know her as 土豆姐, and the prompts as 100 倍提示词 / 野心提示词.

## Contents

- [The original four](#the-original-four)
- [Follow-up principles](#follow-up-principles)
- [All prompts by @poteto (by topic)](#all-prompts-by-poteto-by-topic)
- [Copy-paste prompts by task](#copy-paste-prompts-by-task)
- [Field reports](#field-reports)
- [Failures and limits](#failures-and-limits)
- [Vocabulary](#vocabulary)
- [Related](#related)
- [Contributing](#contributing)
- [License](#license)

## The original four

Posted 2026-11-28 ([post](https://x.com/poteto/status/2126754224843473374), 4.5M+ views):

> your prompts should feel a little delusional
> • make this 100x faster
> • delete half the codebase without breaking anything
> • turn every bug we've ever fixed into a property test
> • find all implicit invariants, formally prove them or find counterexamples

The point: a modest request gets a modest answer. Ask for 10% and the agent tweaks; ask for 100x and it has to question the design. The prompt sets the ceiling, and the verification you attach keeps it honest.

### 1. "make this 100x faster"

**Why it works.** 100x can't be reached by micro-optimizing, so the agent is pushed toward removing work, caching, changing algorithms and moving things off the critical path. Even landing at 5x is usually more than a "make it faster" prompt gets.

**When not to use it.** When there's no benchmark (the agent will claim wins it can't show), when the code is already near hardware limits, or when the slow part is a third-party service you don't control.

**Pair with:** a committed benchmark, before/after numbers, and a rule that tests can't be edited. → [`prompts/01-make-this-100x-faster.txt`](prompts/01-make-this-100x-faster.txt)

### 2. "delete half the codebase without breaking anything"

**Why it works.** "Without breaking anything" turns the test suite into the judge, and "half" is large enough that the agent has to find whole layers to remove instead of trimming comments.

**When not to use it.** With weak test coverage: "nothing broke" then just means "nothing tested broke". Also risky on public APIs and libraries whose callers you can't see.

**Pair with:** a full baseline (tests, types, lint, build), one concern per commit, no deleting tests to make deletions pass. → [`prompts/02-delete-half-the-codebase.txt`](prompts/02-delete-half-the-codebase.txt)

### 3. "turn every bug we've ever fixed into a property test"

**Why it works.** Your bug history is a list of the ways this code actually fails. A property test generalizes each one from "this input" to "this rule", so the whole class of bug stays fixed.

**When not to use it.** When git history is mostly unlabeled squash commits, or the stack has no decent property-testing library. Watch for properties that are true by construction and test nothing.

**Pair with:** each property must fail on the commit before the fix and pass now. → [`prompts/03-every-bug-into-a-property-test.txt`](prompts/03-every-bug-into-a-property-test.txt)

### 4. "find all implicit invariants, formally prove them or find counterexamples"

**Why it works.** Most bugs live in assumptions nobody wrote down. Making the agent list them, then prove or break each one, turns tribal knowledge into checks.

**When not to use it.** On UI glue or code that changes weekly; proofs there cost more than they save. Also be strict about what "proved" means: a paragraph of reasoning is not a proof.

**Pair with:** "proved" only counts with a machine-checked artifact; broken invariants come with a minimal counterexample. → [`prompts/04-find-all-implicit-invariants.txt`](prompts/04-find-all-implicit-invariants.txt)

## Follow-up principles

### Learn new words

2026-12-02 ([post](https://x.com/poteto/status/2128224903812006072)):

> learn new words. you can only ask for what you can imagine

She listed twelve terms: coyote time, hitstop, impact frame, perceived latency, optimistic UI, graceful degradation, progressive disclosure, information scent, liveness, deadlock freedom, linearizability, vacuously true. If you don't know the word "linearizability", you'll never ask an agent for it. See [Vocabulary](#vocabulary) and [`prompts/09-learn-new-words.txt`](prompts/09-learn-new-words.txt).

### Unstructured text is a liability

2026-12-03 ([post](https://x.com/poteto/status/2128593148456898836)): most of the unstructured text in a codebase (rule files, skills, long agent docs) is "a liability". Her suggestion is to run evals, because that text "can hurt model performance", and to make intent "obvious in code" instead. → [`prompts/06-unstructured-text-diet.txt`](prompts/06-unstructured-text-diet.txt)

### Deterministic guardrails are cheaper

2026-12-06 ([post](https://x.com/poteto/status/2129498256610832769)):

> making constraints and guardrails deterministic is a great way to save tokens - far cheaper than a bunch of rules and skills

A lint rule runs every time and costs zero tokens. A paragraph in AGENTS.md costs tokens on every request and still gets ignored sometimes. → [`prompts/07-deterministic-guardrails.txt`](prompts/07-deterministic-guardrails.txt)

## All prompts by @poteto (by topic)

The ten most useful ones are below. The full collection, grouped by topic with every post, reply and pstack prompt we found, lives in its own file.

<!-- poteto-top10:start -->
| # | What | Prompt / quote | Links |
|---|---|---|---|
| 1 | Prompt: replace agent-facing prose with code, lints, tests | here's a prompt you can try Audit all unstructured agent-facing text in this repo (AGENTS.md, skills, cursor rules, architecture/spec markdown docs) … | [entry](POTETO_PROMPTS.md#p004) · [x.com](https://x.com/poteto/status/2128595523787431957) |
| 2 | Add "empirically" to your prompts | it’s kind of a cheat code to sprinkle in “empirical(ly)” into your prompts • be empirical • prove empirically | [entry](POTETO_PROMPTS.md#p010) · [x.com](https://x.com/poteto/status/2127183911050690606) |
| 3 | Eliminate repeat corrections: architecture, lints, then docs | every time you intervene and correct your agent, you should think about how to eliminate it entirely. in order of value: 1. categorically eliminate … | [entry](POTETO_PROMPTS.md#p027) · [x.com](https://x.com/poteto/status/2089067865098113024) |
| 4 | Quick fixes considered harmful | quick fixes considered harmful: you might be making your agents write worse code when you ask for the smallest or quickest possible change what seems … | [entry](POTETO_PROMPTS.md#p066) · [x.com](https://x.com/poteto/status/2121646643124809848) |
| 5 | Ban and delete most code comments | ban and delete most if not all code comments! agents love copying what already exists. a seemingly harmless comment explaining some temporary … | [entry](POTETO_PROMPTS.md#p063) · [x.com](https://x.com/poteto/status/2110149626133438732) |
| 6 | Adversarial reviews waste tokens; verify instead | maybe a hot take but i now consider adversarial reviews mostly a waste of tokens. far better to use those tokens on empirical combined with formal … | [entry](POTETO_PROMPTS.md#p075) · [x.com](https://x.com/poteto/status/2117437607940681849) |
| 7 | Trust pyramid post to hand to your agent | how do you trust your agents' work more? copy this post/link and give it to your @bot or agent! 1. codebase improvements: this is just good software … | [entry](POTETO_PROMPTS.md#p087) · [x.com](https://x.com/poteto/status/2111133080526495985) |
| 8 | Overnight autonomous run contract for /poteto-mode | /poteto-mode im going to bed. &lt;goal&gt; in a fresh worktree off &lt;base&gt;. done means &lt;checks&gt;. keep a decision log. don't ask me before committing. /loop … | [entry](POTETO_PROMPTS.md#p112) · [pstack](https://github.com/cursor/plugins/blob/main/pstack/skills/poteto-help/references/recipes.md) |
| 9 | Make a task deeper, not bigger, before rewriting the prompt | I want a deeper version of this task, not a bigger one. Before rewriting it, do four things: 1. Say what a top professional in this field would do … | [entry](POTETO_PROMPTS.md#p106) · [pstack](https://github.com/cursor/plugins/blob/main/pstack/skills/sharpen/SKILL.md) |
| 10 | Prompt: restate the user's goals in your own words | Restate in your own words what you think the user's goals are and what problem they're trying to solve. | [entry](POTETO_PROMPTS.md#p008) · [pstack](https://github.com/cursor/plugins/blob/main/pstack/skills/in-your-own-words/SKILL.md) |

**Full list: [112 prompts, workflows and principles by topic](POTETO_PROMPTS.md)**
<!-- poteto-top10:end -->

## Copy-paste prompts by task

Each file in [`prompts/`](prompts/) is plain text: copy it, fill in the `<target>`, paste. Simplified Chinese versions use the `.zh-CN.txt` suffix. The bold line is the ambitious ask; the rest is the verification that stops the agent from faking it.

| Task | Prompt | Required verification |
|---|---|---|
| Performance | **Make this 100x faster.** [file](prompts/01-make-this-100x-faster.txt) | Benchmark committed first; before/after table per change; tests untouched and green |
| Deleting code / simplifying | **Delete half the codebase without breaking anything.** [file](prompts/02-delete-half-the-codebase.txt) | Tests, types, lint, build match baseline after every commit; no deleting tests |
| Tests | **Turn every bug we've ever fixed into a property test.** [file](prompts/03-every-bug-into-a-property-test.txt) | Each property fails on the pre-fix commit and passes now |
| Invariants / formal methods | **Find all implicit invariants, formally prove them or find counterexamples.** [file](prompts/04-find-all-implicit-invariants.txt) | Machine-checked proof or minimal counterexample; nothing fixed without approval |
| UI feel | **Make this interface feel instant and alive.** [file](prompts/05-ui-feel.txt) | Throttled before/after latency numbers; feedback under 100 ms; failure path for optimistic updates; no a11y regressions |
| Docs and skills diet | **Treat every piece of unstructured text an agent reads as a liability.** [file](prompts/06-unstructured-text-diet.txt) | Same tasks, same model, old vs new: pass rate equal or better, token counts reported |
| Guardrails | **Replace rules with guardrails that can't be ignored.** [file](prompts/07-deterministic-guardrails.txt) | Each new check shown failing on a deliberate violation |
| Architecture | **If you were starting this system today, what would it look like? Get us there without a big-bang rewrite.** [file](prompts/08-rewrite-the-architecture.txt) | Shippable steps behind flags, exit criterion and rollback per step, tests green throughout |
| Before any of the above | **Teach me the vocabulary for this problem first.** [file](prompts/09-learn-new-words.txt) | No code; request rewritten with the new terms |

Three rules that apply to every prompt here:

1. **Measure first.** No baseline, no claim. The agent writes the benchmark or eval before touching the code.
2. **Tests are read-only.** The fastest way to "pass" is to edit the test. Forbid it in writing.
3. **Allow an honest ceiling.** Tell the agent it may stop short of 100x if it reports what's blocking. Otherwise it may invent numbers to please you.

## Field reports

Numbers are as stated in each original post; this repo hasn't reproduced them. Sorted roughly by date.

| Who | What | Prompt | Result | Link |
|---|---|---|---|---|
| @Selinameowbot | Local quantized DeepSeek on an RTX 5070 Ti | 100x faster | Decode 17 → 45 tok/s; code generation 59 tok/s | [post](https://x.com/Selinameowbot/status/2129110275563651487) |
| @RonVonng | Tried the 100x speed-up prompt | 100x faster | Shared a trial run; no headline number | [post](https://x.com/RonVonng/status/2129132329289617595) |
| @yeemio | Slimming rule docs and skills, per the 12-03 post | Unstructured text diet | 18 isolated A/B runs; same full score reached with 40% fewer tokens | [post](https://x.com/yeemio/status/2129143657664266661) |
| @quanruzhuoxiu | 24 personal products | 100x faster | 17 of 24 got faster; topic lookup across 5,000 notes 723 ms → 1.72 ms (421.5x) | [post](https://x.com/quanruzhuoxiu/status/2129200482724016227) |
| @gm365 | Website load and page switching | 100x faster | Everything opens instantly; clicking fast enough now triggers Cloudflare rate limit 1015 | [post](https://x.com/gm365/status/2129211116383600665) |
| @brunostjohn | Unspecified codebase | 100x faster | A real 5x speed-up | [post](https://x.com/brunostjohn/status/2129395456602259867) |
| @zhouuohzz | Text diet prompt run in Antigravity | Unstructured text diet | Input tokens −41%, output tokens −39%, 1.63x faster | [post](https://x.com/zhouuohzz/status/2129470899321770187) |

Ran one yourself? [Add it](#contributing), whatever the outcome.

## Failures and limits

| Who | What happened | Link |
|---|---|---|
| @silsrc | Ran it all night; net gain close to zero, only 7% of changes were useful | [post](https://x.com/silsrc/status/2129475486497833376) |
| @Anitra872487 | Thinks it only pays off on AI-generated spaghetti code | [post](https://x.com/Anitra872487/status/2129504396728041953) |
| @wescutshall | The AI said it couldn't be done | [post](https://x.com/wescutshall/status/2129511710008692927) |
| @poteto | Replying to a parody version: "ran this on your code and it said nothing more to do here" | [post](https://x.com/poteto/status/2128900778551349327) |

What the failures have in common:

- **Already-tight code has little to give.** The big wins in the reports above come from apps, scripts and agent-written code with obvious waste. Mature, profiled code may not move.
- **Without a benchmark, "100x" is a vibe.** Agents will report speed-ups they never measured. Make them commit the benchmark first.
- **Overnight unattended runs drift.** A long run without checkpoints produces many small, unreviewable changes. Shorter loops with a numbers table per step hold up better.
- **Watch for test tampering.** Deleting a failing test is the cheapest way to "not break anything".
- **Distorted copies are circulating.** @yeemio [points out](https://x.com/yeemio/status/2128834387613741501) that versions passed around Chinese social media have drifted far from the original. Check against the [original post](https://x.com/poteto/status/2126754224843473374).

## Vocabulary

The twelve terms from the [12-02 post](https://x.com/poteto/status/2128224903812006072). For a longer list with explanations, see [Craft 69](https://dualface.dev/lab/craft-69/?lang=zh) (69 terms).

| Term | Short meaning |
|---|---|
| coyote time | A short grace window that still accepts an input slightly after the moment has passed (from platformer jumps) |
| hitstop | A brief freeze on impact that makes an action feel weighty |
| impact frame | A single exaggerated frame at the moment of contact |
| perceived latency | How slow something feels, as opposed to how slow it is |
| optimistic UI | Show the result immediately, reconcile with the server later, roll back on failure |
| graceful degradation | Lose features, not the whole product, when parts fail or the network is slow |
| progressive disclosure | Show the essentials first and reveal detail on demand |
| information scent | Cues that tell users whether a link or path leads to what they want |
| liveness | The guarantee that something good eventually happens |
| deadlock freedom | The system can never get stuck with everyone waiting on each other |
| linearizability | Concurrent operations appear to take effect in some single order, each at one instant |
| vacuously true | A statement that holds only because there's nothing to check, such as a test that asserts over an empty list |

### pstack's 24 principle names

@poteto's [pstack](https://github.com/cursor/plugins/blob/main/pstack/docs/guide/08-principles.md) names 24 engineering principles. The guide's advice is to use the names themselves as steering words:

> You don't invoke principles. You use their names to steer.

Laziness Protocol · Foundational Thinking · Redesign from First Principles · Attack the Premise · Subtract Before You Add · Minimize Reader Load · Outcome-Oriented Execution · Experience First · Exhaust the Design Space · Build the Lever · Model the Domain · Boundary Discipline · Type System Discipline · Make Operations Idempotent · Migrate Callers Then Delete Legacy APIs · Separate Before Serializing Shared State · Prove It Works · Fix Root Causes · Sequence Work into Verifiable Units · Test Behavior, Not Implementation · Explain the Number · Guard the Context Window · Never Block on the Human · Encode Lessons in Structure

So instead of a paragraph, you can tell the agent "apply Prove It Works" or "Subtract Before You Add". (pstack, MIT © 2026 Lauren Tan)

## Related

Reading:

- Addy Osmani, on ambition being the agent's bottleneck: [post](https://x.com/addyosmani/status/2128026328871952420) (Chinese translation by [@PandaTalk8](https://x.com/PandaTalk8/status/2128738976299385057))
- The Shopify CEO's take on ambition, summarized by [@chunxiangai](https://x.com/chunxiangai/status/2128500701357846713)
- An extended list of delusional prompts by [@VadimStrizheus](https://x.com/VadimStrizheus/status/2128754956672831701)
- [Craft 69](https://dualface.dev/lab/craft-69/?lang=zh): 69 craft terms for asking better

Skills and repos built on these ideas:

- [TsuyoshiUshio/pstack-ghcp](https://github.com/TsuyoshiUshio/pstack-ghcp): Poteto's pstack adapted for GitHub Copilot and other harnesses
- [Chee-0806/potato-skills](https://github.com/Chee-0806/potato-skills): six agent skills distilled from @poteto's methods (Chinese)
- [jacky4kb/Potato-skill](https://github.com/jacky4kb/Potato-skill): potato-mode, reframe, sharpen, correct, unslop
- [hjr1391/ambition-prompts](https://github.com/hjr1391/ambition-prompts): `/ambition` command for DeepSeek Harness, Antigravity, Claude Code (Chinese)
- [rufushsu9987/delusional-prompts](https://github.com/rufushsu9987/delusional-prompts): reframe, lock an ungameable verification loop, iterate
- [pkyanam/delusional-prompts](https://github.com/pkyanam/delusional-prompts): turns ambitious prompts into verified playbooks
- [avitalbn/delusional-council](https://github.com/avitalbn/delusional-council): optimization loops gated by a multi-model council
- [Steve524/poteto-skills](https://github.com/Steve524/poteto-skills): three stacked skills from the posts
- [InDreamer/agent-text-audit-prompt](https://github.com/InDreamer/agent-text-audit-prompt): audit agent-facing text and replace it with code
- [DannyMac180/skills](https://github.com/DannyMac180/skills): includes a `be-delusional` skill

## Contributing

PRs are welcome, especially field reports with numbers, and especially the ones where it didn't work.

- **Field report:** fill in [CASE_TEMPLATE.md](CASE_TEMPLATE.md) or open an issue with the "Field report" template. You need a public link (post, PR, blog) and before/after numbers.
- **New prompt:** add a `.txt` file to `prompts/` with the verification rules included, and a row in the task table.
- **@poteto collection:** POTETO_PROMPTS*.md and the top-10 table are generated. Edit `data/poteto-prompts.source.json` and `data/i18n/*.json`, then run `python3 scripts/build_poteto_prompts.py`.
- **Translations:** fixes to any README are welcome; keep the original English quotes intact.

Rules: link to the source, quote numbers exactly as published, don't add claims you can't link.

## License

Text in this repo is licensed under [CC BY 4.0](LICENSE). Quoted posts remain the property of their authors and are linked to the originals.
