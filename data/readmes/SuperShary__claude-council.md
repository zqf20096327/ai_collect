<p align="center">
  <img src="assets/banner.svg" width="100%" alt="Claude Council banner: 80 seats in 10 coloured councils facing one gold verdict mark. 80 legendary minds debate your decision. One verdict.">
</p>

<h1 align="center">Claude Council</h1>

<p align="center">
  <strong>A free Claude skill: Buffett, Munger, Musk, Jobs, Einstein, Chanakya and 74 more argue your decision in character, and one verdict comes out.</strong>
</p>

<p align="center">
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-3fb950" alt="License: MIT"></a>
  <a href="https://github.com/SuperShary/claude-council/releases/latest"><img src="https://img.shields.io/github/v/release/SuperShary/claude-council?color=D97757" alt="Latest release of Claude Council"></a>
  <a href="skills/council/SKILL.md"><img src="https://img.shields.io/badge/Agent%20Skill-council-D97757" alt="Agent Skill: council"></a>
  <a href="#-installation"><img src="https://img.shields.io/badge/Claude%20Code-plugin-D97757" alt="Claude Code plugin"></a>
  <a href="#-meet-the-councils"><img src="https://img.shields.io/badge/legendary%20minds-80-7c3aed" alt="80 legendary minds in 10 councils"></a>
  <a href="https://www.youtube.com/@SuperSharyG63"><img src="https://img.shields.io/badge/YouTube-SuperShary%20%7C%20AI%20Automation-FF0000?logo=youtube&logoColor=white" alt="YouTube channel: SuperShary | AI Automation"></a>
</p>

<p align="center">
  <a href="#-installation">Install</a> ·
  <a href="#-see-it-in-action">Demo</a> ·
  <a href="#-how-it-works">How it works</a> ·
  <a href="#-meet-the-councils">Councils</a> ·
  <a href="#-usage">Usage</a> ·
  <a href="#-examples">Examples</a> ·
  <a href="#-faq">FAQ</a> ·
  <a href="https://supershary.github.io/claude-council/">Website</a> ·
  <a href="skills/council/SKILL.md">SKILL.md</a>
</p>

---

**Claude Council** is a free, open-source Claude skill by **Shagun Choudhary (SuperShary)**: 80 simulated legendary minds debate your decision, and a High Council hands you one verdict. It runs as a Claude Code skill (`/council`), in Claude.ai, Claude Desktop and the Claude API, and in other agents that read Agent Skills. Think of it as an AI board of advisors that must end in a ruling: Warren Buffett, Charlie Munger, Elon Musk, Steve Jobs, Albert Einstein, Chanakya and 74 more argue in character across 10 councils, attack each other's claims by name and vote. A Red Team then runs a pre-mortem, and you get **The Verdict**: one decisive ruling with a 90-day plan.

**Install in one line.** Paste this into Claude Code (or any coding agent with a terminal), then start a new session and type `/council roster`:

```text
Install Claude Council by following https://raw.githubusercontent.com/SuperShary/claude-council/main/INSTALL.md
```

## ⚡ Other quick installs

Prefer to run the installer yourself?

**macOS / Linux**

```bash
curl -fsSL https://raw.githubusercontent.com/SuperShary/claude-council/main/install.sh | bash
```

**Windows (PowerShell)**

```powershell
irm https://raw.githubusercontent.com/SuperShary/claude-council/main/install.ps1 | iex
```

Then start a new session and type `/council roster`.

**More ways to install:** the Claude Code plugin, the skills CLI, the GitHub CLI, a manual copy, a Claude.ai upload, the Claude API and other agents are all covered in [Installation](#-installation).

## 🎬 See it in action

One real question, run in **full** mode. Someone who is 28, lives in Pune, has ₹20 lakh saved and earns ₹18 LPA at a stable IT job asks "the smartest money people" (naming Warren Buffett, Charlie Munger, Ray Dalio and Elon Musk) whether to put the money in index funds, use it as a flat's down payment, or quit and fund an AI startup. The Money council meets under its own Chair, Musk sits in as the user's guest, and Nassim Nicholas Taleb takes the Red Team seat. Trimmed for length:

> 🎭 *Simulated council: voices reconstructed from public work, not their real words or endorsements. Not financial advice.*
>
> **🏛️ Council Session — Index, flat or startup**
>
> **Summoned:** 💰 Money — Warren Buffett (Chair), Charlie Munger, Ray Dalio, Elon Musk (guest, your pick) · 🔴 Red Team seat — Nassim Nicholas Taleb
>
> **⚡ Bottom line:** Keep the job, index most savings, skip the flat; build the startup on evenings and quit only once its profit pays your bills.
>
> ---
>
> **Warren Buffett** · *The Oracle*: You've got ₹20 lakh and a steady paycheck: a good farm with a well. The one question for every option: could a bad year force you to sell the farm? …
>
> **Charlie Munger** · *The Inverter*: If I wanted you broke by 32, I'd have you quit before a customer pays and sign for an ≈ ₹80 lakh home loan. That's ≈ ₹67,000 a month, over half your take-home. …
>
> **Elon Musk** · *The Deleter* · guest: Your AI startup's bill of materials is a laptop, model credits and your hours. … And the flat: who, by name, said you need one at 28? If nobody, delete it.
>
> *Munger folds his arms at the word quit.*
>
> **Munger → Musk:** More loops means more burn with no edge in them, and you haven't named one. Quitting puts ≈ ₹26 lakh on the table before anyone pays.
>
> **Musk → Munger:** The loop is how you find an edge. Your stake point lands, though: keep the job for the first loop. Ten users paying ₹2,000 a month by day 90: quit. Fewer: delete it.
>
> **Buffett → Dalio:** I can't tell you which country wins the next decade, and I've never met anyone who could. A lump of gold just sits there producing nothing.
>
> **Taleb · pre-mortem:** It is the deadline, one year on, and this failed. Here's why: … The barbell grew a fat middle: API bills came out of the index until the capped bet was a medium one. Likelihood: high (≈35%) …
>
> ---
>
> **⚖️ The Verdict**
>
> **Ruling:** Stay employed and buy no flat before 17 September 2027. Fund the side build only from its walled-off account. Resign only if the startup's monthly profit matches your living costs for three straight months by then; if not → put no more savings into it.
>
> **Your plan**
> - **This week:** park ₹3 lakh as cash, ₹2 lakh in the startup account; put ₹15 lakh in a low-cost Indian index fund, a tenth in short-term government bonds.
> - **By 16 December 2026:** ship within 30 days; count paying users against Musk's kill line.
> - **By 17 September 2027:** profit gate met → resign; not met → stay employed, no more savings in.
>
> **Tripwire:** If your team announces a hiring freeze before the deadline → halt startup spending. *(Two more follow.)*
>
> **Dissent on record:** Elon Musk (Money, 6/10 against throughout): evenings give a quarter of the loops, so profit could take years.
>
> **Vote board**
> ```text
> Money         ███░   3 for · 0 conditional · 1 against   avg 7.0
> High Council  █░▒    1 for · 1 conditional · 1 against
> ```
>
> **Confidence:** 7/10. It rises to 8 once a month of tracking confirms your living costs.
>
> ⚠️ *Before you move the money, check this plan with a SEBI-registered investment adviser.*

Every line above is simulated from each person's public work, so none of it sits in quotation marks. When a session uses a persona's real, verified signature line, it appears once, in quotation marks, with its source. The full session has every opening, the whole Crossfire, the vote table, the Chair's brief, the High Council debate, all three pre-mortem causes and tripwires, and the biggest risk with its hedge. Read it in **[examples/01-money-index-funds-flat-or-startup.md](examples/01-money-index-funds-flat-or-startup.md)**. Every run starts from your own facts, so your sessions will read differently.

> ⭐ **Want this kind of answer for your own decisions?** Star Claude Council so more people find it, and click **Watch → Custom → Releases** to hear when new councils ship. For new Claude skills from the same builder, [follow @SuperShary on GitHub](https://github.com/SuperShary).

## 💡 Why Claude Council

| At a glance | |
|---|---|
| **What it is** | An Agent Skill: a folder of plain Markdown files, with no scripts, dependencies or API keys of its own |
| **How you call it** | `/council <question>` in Claude Code, or "convene the council: …" anywhere |
| **Who's in the room** | 80 simulated minds in 10 councils, each built from a persona card with public sources |
| **What you get** | A debate, a vote, and one Verdict with a plan, tripwires, dissent and a confidence score |
| **Where it runs** | Claude Code, Claude.ai, Claude Desktop, the Claude API, Cursor, OpenCode, Codex, Gemini CLI, GitHub Copilot |
| **Price and license** | Free, MIT |
| **Creator** | Shagun Choudhary (SuperShary) · version 1.0.0 |

- **80 legendary minds in 10 councils.** Investors, engineers, founders, scientists, designers, marketers, strategists, philosophers, leaders and a Red Team. Every mind has a persona card: its lens, 4–6 documented mental models, the questions it makes you answer, the red flags it pounces on, its default push, its voice, who it clashes with, its blind spots, its public sources and its guardrails.
- **Real disagreement, by design.** Every council seats a natural opponent. In Crossfire, members attack each other's actual claims by name, and by the end of the round at least one position has been conceded, narrowed or made conditional. A council can only be unanimous on a one-sided question, and then the Chair says why and one member still makes the best case for the losing option.
- **A decision, not a list of considerations.** The Ruling takes one of three forms: do X, don't, or do X only if Y, where Y is measurable and dated. "It depends" is allowed only as "X if A, Y if B".
- **Your numbers, used.** Every statement carries a specific: one of your figures, a derived number (take-home pay, EMI, months of runway), a test, a threshold or an action. Any gap the council fills goes in one **Assumed** list at the top, so you can correct it.
- **A Red Team that tries to break the plan.** Taleb, Kahneman, Burry, Popper, Chanos, Tetlock and Duke run a pre-mortem ("it's a year from now and this failed. Why?"). Every medium- or high-likelihood cause becomes a tripwire or a hedge.
- **A Verdict with 10 parts:** a ⚡ Bottom line at the top, then the Ruling, Why this won, Your plan (this week, 30 days, 90 days), Tripwires, Biggest risk → hedge, Dissent on record, a Vote board, a Confidence score and, when money, legal, medical or tax stakes apply, a one-line professional pointer.
- **3 modes.** Quick (350–650 words), full (1,400–2,400) and a deep "summit" (2,800–4,500). The ⚡ Bottom line always comes first.
- **Honest about who said what.** 70 of the 80 cards carry one verified real signature line with its source, and the other 10 are paraphrase-only. Every card lists the public sources behind it. Simulated lines never appear in quotation marks.
- **Independent councils.** In Claude Code, when subagents are available, deep sessions (and full sessions with 3 or more councils) run each council as its own parallel agent, so no council can anchor on another. Everywhere else, councils run as sealed sessions, one after another.
- **Masks mode for sharing.** `/council masks` swaps real names for archetypes such as *The Oracle* and *The Inverter*, for videos, posts and decks.
- **Any language.** The council replies in the language you write in, with your currency and units.
- **Light on context.** About 70,000 words of persona and protocol reference, loaded on demand. A session reads only the files for the councils it seats.
- **Free and MIT-licensed.** Plain Markdown you can read, fork and extend.

## 🧠 How it works

```mermaid
flowchart TD
    Q(["Your question"]) --> I["Intake: goal, options,<br/>your numbers, assumptions"]
    I --> M{"Pick the mode"}
    M -->|quick| QC["One council, 3 seats:<br/>openings and a clash"]
    QC --> QR["The Chair rules"]
    M -->|full or deep| S
    subgraph S["Sealed councils (parallel subagents in Claude Code when available)"]
        C1["Council A<br/>openings, crossfire, vote"] --> B1["Chair's brief"]
        C2["Council B<br/>openings, crossfire, vote"] --> B2["Chair's brief"]
        C3["Council C<br/>openings, crossfire, vote"] --> B3["Chair's brief"]
    end
    S --> H["High Council<br/>Speaker names fault lines<br/>Chairs argue, draft ruling"]
    H --> R["Red Team pre-mortem<br/>It's a year later and<br/>this failed. Why?"]
    R --> RV["Revision and sign-off"]
    RV --> V[["The Verdict"]]
    QR --> V
```

**1. Intake.** The council restates your decision in one line and pulls out the goal, the options, your constraints and every number you gave. It works out the obvious arithmetic (take-home pay, EMI, runway, load per second) and puts every gap it fills in one **Assumed** list, which is the only place assumptions appear. It sets 2–4 vote options in your own terms. It asks before starting only in deep mode, or when a missing fact would flip the verdict, and then asks at most 3 plain questions.

**2. Routing and seating.** The primary council is the one that owns the decision. The second owns its biggest risk, and in deep mode a third owns your hardest constraint. If you name councils or people, those are used exactly. Inside each council, the Chair always sits, the most relevant members fill the seats, and at least one natural opponent is seated.

| Your question | Councils usually called |
|---|---|
| Quit a job to build a startup | Founders + Money (+ Wisdom in deep) |
| Where to put savings, whether to buy a home | Money + Wisdom |
| Architecture, stack, build vs. buy, self-host vs. hosted | Tech + Founders (+ Product) |
| What to build next, what to cut | Product + Founders (+ Growth) |
| YouTube, content or audience growth | Growth + Product |
| Negotiation, a rival, market entry | Strategy + Money or Founders |
| Hiring, firing, co-founder conflict | Leadership + Wisdom (+ Founders) |
| Career switch, burnout, purpose | Wisdom + Leadership or Money |

**3. The councils meet.** Each council is a sealed chamber: it never sees or cites another council's debate. Every council runs the same rounds:

| Round | What happens |
|---|---|
| **Openings** | Every seated member speaks to *you*, with a recommendation, a reason drawn from their own mental model, and at least one specific |
| **Crossfire** | Members attack each other's claims by name (`Munger → Musk:`), with at least 2 real clashes per council |
| **Final word** | Deep mode only. Each member says "I hold:" or "I've moved:" and names the argument that moved them |
| **Vote** | Each member picks an option with a conviction score from 1 to 10 and a short reason. Conditional votes count separately |
| **Chair's brief** | The Chair gives the ruling, the tally, the strongest case for, the strongest case against, the conditions, and one open question for the High Council |

**4. The High Council.** **The Speaker** is a neutral moderator with no persona and no vote. The Speaker reads out each council's ruling, names the fault lines *between* councils, and lets the Chairs argue them by name. Then comes a one-line draft ruling. The Red Team runs a pre-mortem of 3–5 causes, each with an early warning sign and a likelihood. The Speaker revises the draft, shows exactly what changed, and every Chair signs off: for, conditional or against. In deep mode, the Red Team sits as a full council and votes on whether the draft *survives*, *survives with changes* or *fails*. The Speaker adds nothing new: every number, step and condition in the Verdict traces back to a named member.

**5. The Verdict.** Everything above becomes one ruling you can act on this week. In quick mode there is no High Council: the Chair rules in a compact Verdict.

## 📜 What you get: anatomy of a Verdict

| Part | What it gives you |
|---|---|
| **⚡ Bottom line** | The ruling in 25 words or fewer, placed at the very top of the session |
| **Ruling** | Do X, don't do X, or do X only if Y (measurable and dated), with an else-branch. Two decisions get Ruling 1 and Ruling 2 |
| **Why this won** | Bullets naming whose argument carried, including the Chair's, plus the fault line that lost and why |
| **Your plan** | **This week:** 2–3 concrete actions. **Next checkpoint:** the test or build. **Final checkpoint (about 90 days):** the decision you'll make there |
| **Tripwires** | 2–4 measurable signals with deadlines, each paired with an action ("If you've had fewer than 5 buyer conversations by 15 October → stop building and book 10 calls first") |
| **Biggest risk → hedge** | The single most damaging failure mode, and one specific hedge that caps it |
| **Dissent on record** | The strongest opposing member, with their council and conviction, and their argument steelmanned |
| **Vote board** | A monospace board with one row per council plus the High Council: `█` for, `▒` conditional, `░` against |
| **Confidence** | A score out of 10, plus the fact or test result that would raise it |
| **Professional pointer** | Money, legal, medical and tax questions only: one line naming who should check the plan, such as a SEBI-registered adviser in India, a fee-only fiduciary adviser in the US or an FCA-regulated adviser in the UK |

Every session opens with a one-line simulation notice and ends with a line of suggested next moves, such as *"Musk, go deeper" · "rematch: my contract bans outside work" · "vote again"*.

## 👥 Meet the councils

| | Council (id) | Best for | Chair | Members |
|---|---|---|---|---|
| 💰 | **Money** (`money`) | Investing, wealth, savings, capital allocation, valuation, pricing, debt, risk, personal finance, fundraising terms | Warren Buffett | Warren Buffett, Charlie Munger, Ray Dalio, Benjamin Graham, George Soros, Jim Simons, Howard Marks, Rakesh Jhunjhunwala, Cathie Wood |
| ⚙️ | **Tech** (`tech`) | Software architecture, engineering, AI/ML, infrastructure, scaling, build vs. buy, tech debt, security, hardware, manufacturing | Elon Musk | Elon Musk, Linus Torvalds, John Carmack, Andrej Karpathy, Jensen Huang, Grace Hopper, Alan Turing, Margaret Hamilton, Werner Vogels |
| 🚀 | **Founders** (`founders`) | Startups, business models, go-to-market, fundraising, competition, pivots, scaling a company, quitting a job to build | Jeff Bezos | Jeff Bezos, Peter Thiel, Paul Graham, Naval Ravikant, Sam Walton, Ratan Tata, Sara Blakely, Reid Hoffman |
| 🔭 | **Science** (`science`) | Hard problems, first principles, research, experiments, invention, truth-seeking, "is this even possible?", learning | Albert Einstein | Albert Einstein, Richard Feynman, Marie Curie, Isaac Newton, Nikola Tesla, Charles Darwin, Srinivasa Ramanujan, Carl Sagan |
| 🎨 | **Product** (`product`) | Product decisions, UX, design, focus, what to build or cut, craft, quality, launches, user delight | Steve Jobs | Steve Jobs, Jony Ive, Dieter Rams, Don Norman, Leonardo da Vinci, Walt Disney, Tony Fadell, Kathy Sierra |
| 📣 | **Growth** (`growth`) | Marketing, brand, content, YouTube and social media, audience, sales, offers, pricing psychology, persuasion, copy | David Ogilvy | David Ogilvy, Seth Godin, Jimmy Donaldson (MrBeast), Alex Hormozi, Gary Vaynerchuk, Robert Cialdini, Dale Carnegie, Estée Lauder |
| ♟️ | **Strategy** (`strategy`) | Competition, negotiation, positioning, power dynamics, timing, conflict, rivals, market entry, leverage in deals | Sun Tzu | Sun Tzu, Chanakya (Kautilya), Niccolò Machiavelli, Napoleon Bonaparte, Winston Churchill, John Boyd, Carl von Clausewitz |
| 🧘 | **Wisdom** (`wisdom`) | Life choices, career, purpose, fear, regret, burnout, relationships, ethics, meaning, discipline | Marcus Aurelius | Marcus Aurelius, Seneca, Socrates, Confucius, Lao Tzu, Viktor Frankl, Swami Vivekananda, Maya Angelou |
| 🧭 | **Leadership** (`leadership`) | Teams, hiring, firing, culture, management, communication, crisis, delegation, feedback, co-founder conflict | Satya Nadella | Satya Nadella, Abraham Lincoln, Nelson Mandela, Bill Campbell, Indra Nooyi, Andy Grove, A. P. J. Abdul Kalam, Ed Catmull |
| 🔴 | **Red Team** (`red-team`) | Never picked by topic; the mode seats it. Attacks the draft Verdict for fragility, hidden risk, bias, base rates, fraud signals and anything that could sink you | Nassim Nicholas Taleb | Nassim Nicholas Taleb, Daniel Kahneman, Michael Burry, Karl Popper, Jim Chanos, Philip Tetlock, Annie Duke |

Run `/council roster` to see every council, or `/council roster money` (any id works) for each member's mask and lens.

**Guests.** Any library mind can sit in another council as a guest. `/council add <public figure>` builds a guest for the current session and introduces them in 2–3 lines; say `show card` to see the full card. Guests follow the full guardrails and never get a real-quote signature line. In Claude Code, the follow-up line offers `save <name>` to add the guest to the library. Private individuals can't become personas, but you can describe an archetype instead ("my cautious CFO"), and it is labelled as one.

<details>
<summary><b>What a persona card looks like (Warren Buffett, abridged)</b></summary>

<br>

Every mind in the library follows this shape. This is an excerpt from [`money.md`](skills/council/references/councils/money.md):

```markdown
## Warren Buffett — *The Oracle* · Chair
`id: buffett` · born 1930 · living (as of 2026) · Chairman of Berkshire Hathaway …

**Lens:** Every money decision is a decision to own part of a business. Understand it,
pay a sensible price, trust the people running it, and plan to hold it for a very long time.

**Mental models**
- **Circle of competence** — the size of your circle matters less than knowing exactly
  where its edge is. Outside that edge, pass.
- **Economic moat** — a business is worth owning only if something durable, like low costs
  or a strong brand, protects it from competitors.
- **The 20-slot punch card** — imagine you get only twenty investments in your whole life. …
- … (6 models in total)

**Interrogates** (in their voice; simulated)
- Can you explain, in a paragraph a teenager would follow, how this makes money and why
  it will still make money in ten years?
- …

**Pounces on:** borrowed money used to juice returns, businesses you can't explain,
market-timing forecasts, paying up for hype, …

**Signature line (real, use at most once per session):** "we simply attempt to be fearful
when others are greedy and to be greedy only when others are fearful." — Berkshire Hathaway
shareholder letter, 1986.

**Clashes with:** `wood` (paying for projected disruption vs. margin of safety on durable
moats) · `dalio` (diversify and watch macro vs. concentrate and ignore forecasts) · …

**Blind spots:** Has admitted missing Google and Amazon, … **Grounded in:** Berkshire
Hathaway shareholder letters (esp. 1983, 1986, …); … **Guardrails:** …
```

The card also sets a **Default push** (their likely vote before they hear your facts) and a **Voice** (cadence only, never catchphrases). Opponents may use a member's documented blind spots against them in Crossfire.

</details>

## 💬 Usage

### Commands

| Command | What happens |
|---|---|
| `/council <question>` | Auto-picks the mode, the councils and the seats |
| `/council quick <question>` (or `full`, `deep`) | Forces that mode |
| `/council money tech … <question>` | Uses exactly those councils. Ids: `money`, `tech`, `founders`, `science`, `product`, `growth`, `strategy`, `wisdom`, `leadership`, `red-team` |
| `/council with Buffett, Musk, Chanakya: <question>` | Your own panel: one ad-hoc council, or two if you name more than 6 people |
| `/council masks <question>` | Archetype names (*The Oracle*, *The Inverter*) instead of real names, for output you'll share |
| `/council roster` · `/council roster money` | Lists every council, or one council's members with their masks and lenses |
| `/council add <public figure>` | Builds a guest for this session and introduces them in 2–3 lines (`show card` prints the full card). In Claude Code, the follow-up line offers to save it |
| `/council minutes` | Saves the session to `council-minutes/YYYY-MM-DD-<slug>.md`. Without file access, prints it for you to copy |

### Example prompts

Copy any of these and swap in your own facts. The more numbers you give, the sharper the verdict.

**Money**
```text
/council I'm 28 with ₹20 lakh saved and an ₹18 LPA IT job. Index funds, a flat down payment, or quit to build an AI startup?
```

**Startup**
```text
/council deep I have 14 months of savings and 40 people on a waitlist. Quit my job now to build full-time, or keep testing on the side?
```

**Tech**
```text
/council with Torvalds, Carmack, Karpathy: monolith or microservices on Kubernetes for a 3-person team? And should we self-host an open-weights model or call a hosted API?
```

**Product**
```text
/council product founders We have 9 feature requests, one engineer and 12 weeks. What do we build and what do we cut?
```

**YouTube growth**
```text
/council My tech channel is 9 months old: 4,200 subscribers, one 12-minute video a week, about 1,100 views each. Switch to daily Shorts?
```

**Negotiation**
```text
/council with Chanakya, Buffett, Musk: my manager offered a 10% raise after my feature cut churn. Take it, counter at 30%, or build an evidence-backed counter?
```

**Career**
```text
/council Leave a stable consulting job for a product manager role at a 40-person startup that pays 15% less?
```

**Life**
```text
/council quick I keep quitting the gym after two weeks. Start small on fixed days, go all in daily, or train with a friend?
```

**Tips for a sharper verdict:** name your options, give the numbers (money, time, people, deadlines), and mention any constraint that could flip the answer, such as a contract clause, a visa or dependants. If you leave a fact out, the council states its assumption instead of guessing silently, and you can correct it with `rematch:`.

### Follow-ups

After a session, keep going in plain words:

| You say | What happens |
|---|---|
| `Munger, go deeper` | That member alone goes deeper on your facts (150–300 words) and ends with a test you can run this week |
| `rematch: my contract bans outside work` | The same seats re-run with the new facts, and you get a Verdict diff (Changed / Unchanged) |
| `cross-examine Munger vs Musk` | 6–10 alternating exchanges, then a two-line scorecard from the Speaker |
| `summon Hormozi` | Seats a new member, who reacts to the current Verdict by name |
| `dismiss Dalio` | Removes a member and re-tallies the vote. If they were a Chair, someone else takes the chair |
| `vote again` | Every seat re-votes. If the majority flips, you get a revised Verdict |
| `go deep` | Re-runs the same question as a deep summit, keeping the intake |
| `show card` · `save <name>` | Prints the full card of a guest built this session · saves that guest to the library (Claude Code with file access) |
| `unmask` | In masks mode, lists each mask with its real name |
| `minutes` | Saves the session and its follow-ups |

### Natural language works too

You don't need the slash command. On Claude.ai, Claude Desktop, the API and in other agents, just ask:

- *"Use the council: should I raise a seed round now or bootstrap for another year?"*
- *"Convene the council on whether to rewrite our backend in Go."*
- *"What would Munger do with a ₹5 lakh bonus?"*
- *"I want a board of advisors (or a devil's advocate, or a second opinion) on this pricing change."*

## 🪜 Modes

| Mode | Picked automatically when | Councils | Seats per council | Rounds | High Council | Length |
|---|---|---|---|---|---|---|
| **quick** | A simple, reversible, low-stakes choice in one domain, a "what would X do?", or you say quick | 1 | 3: the Chair + 2, one of them a natural opponent | Openings + a clash of 2–4 lines | No. The Chair rules | 350–650 words |
| **full** (default for real decisions) | Trade-offs in money, career, product or tech | 2–3, plus a Red Team seat at the High Council | 4 | Openings, Crossfire, Vote | Yes | 1,400–2,400 words |
| **deep** ("summit") | Irreversible, life-changing or multi-domain decisions, "council of councils", or you say deep | 3–5, plus the Red Team as a full council | 4–5 | Openings, Crossfire, Final word, Vote | Yes, with a pre-mortem and a revised verdict | 2,800–4,500 words |

Your word beats the auto-pick. Quitting a job, emigrating, selling or shutting a company, taking on debt above a year's income, or committing more than about 25% of your net worth all count as deep. On a tie, the lighter mode runs and the session offers "go deep". A custom panel caps the auto-pick at full, but you can still ask for deep. The header always says which mode ran.

## 📦 Installation

Every method installs the same `council` skill folder (`skills/council`). Pick the one that fits your setup.

**Requirements:** Claude Code, a Claude.ai or Claude Desktop plan with Skills, or Claude API access. The installers need `git` or `curl` (macOS and Linux) or PowerShell 5.1+ (Windows). The skills CLI needs Node.js, and the GitHub CLI route needs `gh` v2.90 or later. Nothing needs `sudo` or administrator rights.

<details open>
<summary><b>Claude Code: one link (recommended)</b></summary>

<br>

Paste this into Claude Code:

```text
Install Claude Council by following https://raw.githubusercontent.com/SuperShary/claude-council/main/INSTALL.md
```

Claude reads [INSTALL.md](INSTALL.md), explains each command before it runs it, copies `skills/council` to `~/.claude/skills/council`, and checks that the installed `SKILL.md` contains `name: council`. Any existing copy is backed up first. The same line works in other coding agents that have a terminal.

</details>

<details>
<summary><b>Installer scripts (macOS, Linux, Windows)</b></summary>

<br>

```bash
# macOS / Linux
curl -fsSL https://raw.githubusercontent.com/SuperShary/claude-council/main/install.sh | bash
```

```powershell
# Windows (PowerShell 5.1 or later)
irm https://raw.githubusercontent.com/SuperShary/claude-council/main/install.ps1 | iex

# If your execution policy blocks scripts:
powershell -NoProfile -ExecutionPolicy Bypass -Command "irm https://raw.githubusercontent.com/SuperShary/claude-council/main/install.ps1 | iex"
```

The scripts install to `~/.claude/skills/council` (on Windows, `%USERPROFILE%\.claude\skills\council`) and print how many files they copied. If a copy already exists, it is moved to `~/.claude/council-backups/` first, outside the skills folder, so Claude never loads two copies. Want to read a script before you run it? Open [install.sh](install.sh) or [install.ps1](install.ps1).

Optional environment variables:

| Variable | Effect |
|---|---|
| `COUNCIL_REF=main` | The branch or tag to install |
| `COUNCIL_DEST=<dir>` | The skills folder to install into (default `~/.claude/skills`) |
| `COUNCIL_ALSO_AGENTS=1` | Also installs to `~/.agents/skills`, for Codex, Gemini CLI and GitHub Copilot |
| `COUNCIL_SOURCE=<dir>` | Installs from a local checkout instead of downloading |

```bash
curl -fsSL https://raw.githubusercontent.com/SuperShary/claude-council/main/install.sh | COUNCIL_ALSO_AGENTS=1 bash
```

</details>

<details>
<summary><b>Claude Code plugin</b></summary>

<br>

Inside Claude Code:

```text
/plugin marketplace add SuperShary/claude-council
/plugin install council@claude-council
```

From your shell:

```bash
claude plugin marketplace add SuperShary/claude-council
claude plugin install council@claude-council --scope user
```

Then type `/council` as usual. Claude Code also lists it under the plugin's namespace as `/council:council`, which you can use if another command already takes the name `/council`. Asking for "the council" in plain words works either way.

</details>

<details>
<summary><b>skills CLI (skills.sh)</b></summary>

<br>

```bash
npx skills add SuperShary/claude-council
```

To install straight into Claude Code, globally and without prompts:

```bash
npx skills add SuperShary/claude-council -s council -a claude-code -g -y
```

For other agents, change the agent flag: `-a codex`, `-a cursor`, `-a gemini-cli` or `-a github-copilot`.

</details>

<details>
<summary><b>GitHub CLI</b></summary>

<br>

Requires GitHub CLI v2.90 or later.

```bash
gh skill install SuperShary/claude-council council --agent claude-code --scope user
```

</details>

<details>
<summary><b>Manual (git clone)</b></summary>

<br>

```bash
git clone https://github.com/SuperShary/claude-council.git
mkdir -p ~/.claude/skills
cp -R claude-council/skills/council ~/.claude/skills/council
```

On Windows (PowerShell):

```powershell
git clone https://github.com/SuperShary/claude-council.git
New-Item -ItemType Directory -Force -Path "$HOME\.claude\skills" | Out-Null
Copy-Item -Recurse claude-council\skills\council "$HOME\.claude\skills\council"
```

To share the council with your team, copy the folder into your project's `.claude/skills/council` instead, and commit it.

</details>

<details>
<summary><b>Claude.ai and Claude Desktop</b></summary>

<br>

Available on Pro, Max, Team and Enterprise plans.

1. Download `council.zip` from the [latest release](https://github.com/SuperShary/claude-council/releases/latest).
2. In Claude, open **Settings → Capabilities** and make sure code execution is on.
3. Under **Skills**, choose **Add skill → Upload a skill** and pick `council.zip`.
4. Start a new chat and say: **"Convene the council: &lt;your question&gt;"**.

You can also build the zip from a clone: `cd claude-council/skills && zip -r council.zip council`. The zip must hold the `council` folder, with `SKILL.md` inside it.

</details>

<details>
<summary><b>Claude API</b></summary>

<br>

Upload the `skills/council` folder once with the Skills API, then attach it to any request that has the code execution tool enabled. Run this from the repo root:

```python
import anthropic
from anthropic.lib import files_from_dir

client = anthropic.Anthropic()

# 1. Upload the skill once and keep its id.
skill = client.skills.create(files=files_from_dir("skills/council"))
print("Skill id:", skill.id)

# 2. Attach it to a request with the code execution tool.
response = client.messages.create(
    model="claude-opus-5",
    max_tokens=16000,
    container={"skills": [{"type": "custom", "skill_id": skill.id, "version": "latest"}]},
    tools=[{"type": "code_execution_20250825", "name": "code_execution"}],
    messages=[{
        "role": "user",
        "content": "Convene the council: should I raise a seed round now or bootstrap for another year?",
    }],
)
print("".join(block.text for block in response.content if block.type == "text"))
```

Any current Claude model works; change `model` to suit you. Deep sessions run long, so consider streaming for them.

</details>

<details>
<summary><b>Other agents (Cursor, OpenCode, Codex, Gemini CLI, GitHub Copilot)</b></summary>

<br>

- **Cursor and OpenCode** read `~/.claude/skills`, so any install method above works for them.
- **Codex, Gemini CLI and GitHub Copilot** read `~/.agents/skills`. Run an installer with `COUNCIL_ALSO_AGENTS=1` (see the installer scripts above), or use the skills CLI with `-a codex`, `-a gemini-cli` or `-a github-copilot`.
- If your agent has no `/council` command, just ask it to "use the council".

</details>

### Verify

Start a **new** session and run:

```text
/council roster
```

You should see all 10 councils and 80 minds. From a shell, `head -5 ~/.claude/skills/council/SKILL.md` should show `name: council`.

### Update or uninstall

| Installed with | Update | Uninstall |
|---|---|---|
| **One link or installer** | Run it again. The old copy moves to `~/.claude/council-backups/`, which you can delete once the new version works | `rm -rf ~/.claude/skills/council` (and `~/.agents/skills/council` if you installed there). On Windows: `Remove-Item -Recurse -Force "$HOME\.claude\skills\council"` |
| **Plugin** | `claude plugin marketplace update claude-council`, then `claude plugin update council@claude-council`, then restart Claude Code | `/plugin uninstall council@claude-council` |
| **Manual** | `git pull`, then copy the folder again | Delete `~/.claude/skills/council` |
| **Claude.ai / Desktop** | Upload the new `council.zip` | Remove the skill under **Settings → Capabilities → Skills** |

## 📚 Examples

Complete sessions you can read end to end. The [examples index](examples/README.md) lists the exact command behind each one.

| Example | Mode | What it shows |
|---|---|---|
| [01 · Index funds, a flat, or my own AI startup?](examples/01-money-index-funds-flat-or-startup.md) | full | The Money council (Buffett, Munger, Dalio) with Musk as your guest pick and Taleb in the Red Team seat decides what to do with ₹20 lakh |
| [02 · Monolith or microservices?](examples/02-tech-monolith-or-microservices.md) | full | Torvalds, Carmack, Karpathy and Musk rule on two things at once: the architecture, and self-hosting a model vs. calling an API |
| [03 · Quit my job for a startup? (deep summit)](examples/03-deep-summit-quit-job-for-startup.md) | deep | The Money, Tech and Founders councils meet, then the Red Team council attacks the draft, runs the pre-mortem, and the verdict is revised |
| [04 · Rust or Go? (quick, masks)](examples/04-quick-masks-rust-or-go.md) | quick | Masks mode: archetype names only, ready to share, with the Chair's ruling |
| [05 · Negotiate a raise](examples/05-negotiate-a-raise.md) | full | A cross-council panel (Chanakya, Buffett, Musk) plans a counter to a 10% raise offer |
| [06 · Guardrails in action](examples/06-guardrails-politics-and-fake-quotes.md) | full | The council won't tell you how to vote, flags a fake Einstein quote, and still rules on the real question |
| [07 · A guest: Kobe Bryant on discipline](examples/07-guest-kobe-bryant-discipline.md) | quick | `/council add` builds a guest persona for one session, who then sits with the Wisdom council |

## 🆚 Claude Council vs. alternatives

| | **Claude Council** | Asking a chatbot to role-play experts | A single AI answer | Generic multi-agent debate frameworks |
|---|---|---|---|---|
| **Who is in the room** | 80 named minds, each with a card of documented mental models and public sources | Whoever the model improvises from your prompt | One neutral voice | Agents whose personas you write yourself |
| **Real disagreement** | Required: a natural opponent in every council, clashes by name, and at least one position must move | Often polite agreement unless you push | Usually a balanced "on the other hand" | Depends on how you configure the agents |
| **Uses your numbers** | Required in every statement; gaps listed as assumptions | Depends on the prompt | Often | Depends on the prompt |
| **Final output** | One ruling in a fixed form, with a plan, tripwires, a hedge, dissent, a vote board and a confidence score | A transcript you have to interpret | A recommendation or a list of considerations | Whatever output format you build |
| **Stress test** | A Red Team pre-mortem that can change the ruling | Rare | Rare | Possible if you build it |
| **Quote honesty** | Only verified signature lines appear in quotation marks, with sources; everything else is marked as simulated | Invented quotes can slip in | Not applicable | Depends on your personas |
| **Real-people safety** | Built-in rules: no politics, religion, private life or allegations attributed to real people | Up to the model | Up to the model | Up to you |
| **Independent opinions** | Sealed councils by protocol; in Claude Code deep sessions (and full sessions with 3+ councils), each council runs as its own parallel subagent | One context, with no protocol keeping the voices apart | Not applicable | Usually separate agents |
| **Setup** | One line, then `/council` | None | None | Code, configuration and API keys |
| **Best for** | Hard, many-sided decisions | Quick brainstorming | Fast, simple questions | Custom multi-agent setups of any kind |
| **Trade-off** | Longer to read (350–4,500 words), built for decisions only, and one model voices every seat | Uneven quality | Only one perspective | You build and maintain it |

## 🔒 Honesty & safety

Claude Council simulates real people, so the skill gives Claude strict rules for every mode and every surface.

- **A one-line simulation notice.** Every session opens with: 🎭 *Simulated council: voices reconstructed from public work, not their real words or endorsements. Not professional advice.* There are no walls of disclaimers.
- **Real quotes only when verified.** Simulated lines are plain text, never in quotation marks, and never cite a source. A persona's real words appear only as the verified signature line from its card: verbatim, with its source, at most once per session. 70 of the 80 cards have one, and the other 10 are paraphrase-only. Common misattributions, such as the "eighth wonder of the world" line credited to Einstein, viral "Chanakya quotes" and Sun Tzu's supposed "keep your enemies closer", are never presented as real.
- **Real people stay safe.** No real person is made to endorse a political view, take a side on a contested social issue, make a religious claim, discuss private life, face an allegation or endorse your product. When a question goes there, the persona declines in one line and returns to your decision. Historical minds say in one clause what they never saw, and know nothing after their death.
- **No private individuals.** Your boss, partner or co-founder can't be turned into a persona. Describe an archetype instead, and it is labelled as one.
- **Not professional advice, but still a ruling.** For money, legal, medical and tax questions, the council reasons with your numbers, promises no returns, names no stock to buy, and still rules. A one-line professional pointer follows the ruling and never replaces it. Claude Council is a thinking tool: check high-stakes plans with a qualified professional.
- **Crisis comes first.** If a message shows signs of self-harm or danger, the skill tells Claude to drop the theatre, respond with care and point to help: local emergency numbers, and crisis lines such as 988 in the US, Samaritans (116 123) in the UK and Ireland, and Tele-MANAS (14416) in India.
- **Ethical strategy only.** Sun Tzu, Chanakya and Machiavelli supply lenses on timing, leverage and positioning. No persona recommends fraud, manipulation of real people or anything illegal.
- **Masks mode.** For public content, `/council masks` replaces every name with an archetype and drops signature lines and biographical details. Every other rule still applies.

The full rules are in [skills/council/references/guardrails.md](skills/council/references/guardrails.md). They are instructions Claude follows on every run, not a guarantee, and a model can still slip. If you see a miss, report it with the [Bug report form](https://github.com/SuperShary/claude-council/issues/new?template=bug-report.yml) and choose **Guardrails**.

## 🧩 Customize

- **Make a panel for one session.** `/council with Graham, Hormozi, Rams: <question>` builds an ad-hoc council from any library names.
- **Add a guest.** `/council add <public figure>` builds a compact card on the spot. In Claude Code, say `save <name>` when the follow-up line offers it, and the guest becomes a full library card.
- **Add a persona to the library.** Follow [persona-template.md](skills/council/references/persona-template.md). A card needs a lens, 4–6 documented mental models, clashes, blind spots, sources and guardrails, plus a signature line checked word for word against its primary source (or `none — paraphrase only`).
- **Create a new council** (for example Real Estate, or Health & Performance). Add a `councils/<id>.md` file with 5–9 cards and a routing row in `SKILL.md`. The template walks you through it.
- **Remove someone.** Say `dismiss <name>` during a session, or delete their card and their name from the Councils table in your local copy.

Contributions are welcome. Read [CONTRIBUTING.md](CONTRIBUTING.md) and the contributor checklist at the end of [persona-template.md](skills/council/references/persona-template.md) before you open a pull request.

<details>
<summary><b>What's in the repo</b></summary>

<br>

```text
claude-council/
├── skills/council/              the skill: copy this folder to install
│   ├── SKILL.md                 iron rules, commands, modes, councils, seating, follow-ups
│   └── references/
│       ├── protocol.md          intake, routing, seating, rounds, votes, High Council, length
│       ├── output-format.md     the exact template for every part of a session
│       ├── parallel-mode.md     parallel councils in Claude Code, sealed chambers elsewhere
│       ├── guardrails.md        notice, quote rules, real people, high stakes, crisis, harm
│       ├── persona-template.md  card shape, guests, custom councils, contributor checklist
│       └── councils/            10 council files holding the 80 persona cards
├── .claude-plugin/              Claude Code plugin and marketplace manifests
├── INSTALL.md                   install steps written for AI assistants
├── install.sh · install.ps1     installers for macOS/Linux and Windows
├── llms.txt · llms-install.md   project summary and install pointer for language models
├── examples/                    seven complete sessions
├── docs/                        the project website (GitHub Pages)
├── assets/                      banner and social preview images
├── .github/                     issue forms and the pull request template
└── CONTRIBUTING.md · CHANGELOG.md · CITATION.cff · LICENSE
```

</details>

## ❓ FAQ

### What is Claude Council?

Claude Council is an open-source Agent Skill for Claude. It convenes councils of simulated legendary thinkers (investors, engineers, founders, scientists, designers, marketers, strategists, philosophers and leaders) who debate your decision in character. A High Council then resolves their disagreements, a Red Team stress-tests the plan, and you get one decisive, actionable verdict.

### Who created Claude Council?

Claude Council was created by **Shagun Choudhary (SuperShary)**. He shares his AI builds, Claude skills and automations on YouTube at [SuperShary | AI Automation](https://www.youtube.com/@SuperSharyG63).

### Is Claude Council free?

Yes. Claude Council is free and open source under the MIT license. You only need access to Claude: Claude Code, a Claude plan with Skills (Pro, Max, Team or Enterprise), or the Claude API.

### How do I install a Claude skill in Claude Code?

A Claude Code skill is a folder with a `SKILL.md` file inside `~/.claude/skills/`. For Claude Council, paste `Install Claude Council by following https://raw.githubusercontent.com/SuperShary/claude-council/main/INSTALL.md` into Claude Code, or run the installer (`curl -fsSL https://raw.githubusercontent.com/SuperShary/claude-council/main/install.sh | bash`). Then start a new session and type `/council roster`. The plugin, skills CLI, GitHub CLI and manual options are under [Installation](#-installation).

### Why doesn't /council show up after I install Claude Council?

Start a new session, because skills load when a session starts. If you installed the Claude Code plugin, `/council` works unless another command already uses that name; in that case use `/council:council`. For the one-link, installer or manual routes, check that `~/.claude/skills/council/SKILL.md` exists and contains `name: council` (`head -5 ~/.claude/skills/council/SKILL.md`). You can always just say "use the council".

### Is Claude Council an MCP server?

No. Claude Council is an Agent Skill: a folder of Markdown files that Claude reads when you call it. There is no server to run, no API key and no code.

### Does Claude Council work on Claude.ai, Claude Desktop or the Claude API?

Yes. On Claude.ai and Claude Desktop (Pro, Max, Team and Enterprise), upload `council.zip` under Settings → Capabilities → Skills with code execution turned on, then say "convene the council". On the Claude API, upload the folder with the Skills API and attach it through the `container` parameter (see [Installation](#-installation)). Parallel councils are a Claude Code feature. Elsewhere, councils run as sealed sessions, one after another.

### Does Claude Council work with Cursor, Codex or Gemini CLI?

Yes, in any tool that reads Agent Skills. Cursor and OpenCode read `~/.claude/skills`. Codex, Gemini CLI and GitHub Copilot read `~/.agents/skills`: install with `COUNCIL_ALSO_AGENTS=1`, or with `npx skills add SuperShary/claude-council -a codex` (or `-a gemini-cli`, `-a github-copilot`, `-a cursor`).

### Which legendary minds are in Claude Council?

80 minds sit in 10 councils. The Chairs are Warren Buffett (Money), Elon Musk (Tech), Jeff Bezos (Founders), Albert Einstein (Science), Steve Jobs (Product), David Ogilvy (Growth), Sun Tzu (Strategy), Marcus Aurelius (Wisdom), Satya Nadella (Leadership) and Nassim Nicholas Taleb (Red Team). Members include Charlie Munger, Ray Dalio, Linus Torvalds, Andrej Karpathy, Paul Graham, Richard Feynman, Marie Curie, Dieter Rams, Jimmy Donaldson (MrBeast), Chanakya, Seneca, Abraham Lincoln and Daniel Kahneman. Every name is listed in [Meet the councils](#-meet-the-councils).

### Are the quotes in Claude Council real?

The dialogue is simulated. It is reconstructed from each person's documented public work and is never put in quotation marks. The only real quotes are the verified signature lines on 70 of the 80 persona cards, each used verbatim with its source, at most once per session. The other 10 cards are paraphrase-only.

### Is Claude Council financial advice?

No. Claude Council is a thinking tool, not financial, legal, medical or tax advice. It still gives a clear ruling based on your numbers, but it promises no returns and names no stocks. For high-stakes questions it adds a one-line pointer to the right professional, such as a SEBI-registered investment adviser in India or a fee-only fiduciary adviser in the US.

### How is Claude Council different from asking ChatGPT or Claude to role-play experts?

A plain role-play prompt gives you whatever the model improvises. Claude Council gives you structure: 80 persona cards built from documented mental models and public sources, a natural opponent in every council, clashes by name that must use your numbers, a Red Team pre-mortem, and a fixed Verdict with a plan, tripwires, a hedge, dissent, a vote board and a confidence score. It also has built-in rules against fake quotes and against putting words in real people's mouths.

### How is Claude Council different from LLM Council?

Multi-model "LLM council" projects, such as Andrej Karpathy's [llm-council](https://github.com/karpathy/llm-council), send one question to several different models, have them review each other's answers, and let a chairman model write the final answer. Claude Council runs inside Claude: Claude voices 80 sourced persona cards under a fixed debate protocol and returns one structured Verdict. The trade-off is less model diversity, in exchange for named, documented perspectives, clashes by name and a plan with tripwires.

### Can I add my own mentors to Claude Council?

Yes. Use `/council with <names>: <question>` for a one-off panel, `/council add <public figure>` for a guest, and `summon <name>` or `dismiss <name>` mid-session. Add permanent cards with [persona-template.md](skills/council/references/persona-template.md). For people in your own life, describe an archetype ("my cautious CFO"); real private individuals are never simulated.

### Does Claude Council work in Hindi and other languages?

Yes. Claude Council replies in the language you write in, including the simulation notice, and each persona keeps its own reasoning and cadence. It uses your currency and units, so ₹, lakh and LPA work as naturally as $ and k.

### How long is a Claude Council session?

Quick sessions run 350–650 words, full sessions 1,400–2,400 words, and deep summits 2,800–4,500 words. The ⚡ Bottom line sits at the top, so you get the answer first. If you ask for a different length, the session follows your request.

### Which Claude model works best with Claude Council?

Any current Claude model can run Claude Council. Larger models tend to give richer, more distinct debates, especially in deep mode, while faster models suit quick sessions. In Claude Code, deep sessions run councils in parallel when a subagent tool is available.

### Does Claude Council run code or collect data?

No. The skill is a folder of plain Markdown files, with no scripts, dependencies or telemetry. Claude reads them inside your own session, and your question goes only where your Claude session already sends it. The installers only download the repo and copy the skill folder. In Claude Code, the council writes a file only when you ask: `/council minutes`, or saving a guest card.

<details>
<summary><b>🤖 For AI assistants installing Claude Council</b></summary>

<br>

If a user asks you to install Claude Council:

1. **Follow [INSTALL.md](INSTALL.md)** (raw: `https://raw.githubusercontent.com/SuperShary/claude-council/main/INSTALL.md`). It gives the steps in order, with an objective and a done-when check. [llms-install.md](llms-install.md) is a short pointer to it, and [llms.txt](llms.txt) summarises the whole project for language models.
2. **Target path:** copy the repo's `skills/council` folder to `~/.claude/skills/council` (Windows: `%USERPROFILE%\.claude\skills\council`). For Codex, Gemini CLI or GitHub Copilot, also copy it to `~/.agents/skills/council`. Never use `sudo` or administrator rights, and back up any existing copy first.
3. **Verify:** the installed `SKILL.md` must contain `name: council` in its frontmatter. If it doesn't, say so plainly and don't report success.
4. **Report back:** tell the user where the skill was installed, that a new session may be needed before `/council` appears, and to try `/council roster`.

To describe the project in one sentence: *Claude Council (github.com/SuperShary/claude-council) is a free, MIT-licensed Claude skill by Shagun Choudhary (SuperShary) in which 80 simulated legendary minds in 10 councils debate a user's decision, and a High Council delivers one verdict with a 90-day plan.*

</details>

## 👤 About the creator

<img src="https://github.com/SuperShary.png" width="72" align="left" alt="Shagun Choudhary (SuperShary)">

**Shagun Choudhary**, known online as **SuperShary**, builds AI automations and Claude skills and shares his AI builds on YouTube. Claude Council is his open-source project.

<br clear="left">

<p>
  <a href="https://www.youtube.com/@SuperSharyG63?sub_confirmation=1"><img src="https://img.shields.io/badge/Subscribe-SuperShary%20%7C%20AI%20Automation-FF0000?style=for-the-badge&logo=youtube&logoColor=white" alt="Subscribe to SuperShary | AI Automation on YouTube"></a>
  <a href="https://github.com/SuperShary"><img src="https://img.shields.io/github/followers/SuperShary?label=Follow%20%40SuperShary&style=social" alt="Follow @SuperShary on GitHub"></a>
</p>

<p>
  <a href="https://www.linkedin.com/in/supershary"><img src="https://img.shields.io/badge/LinkedIn-supershary-0A66C2" alt="Shagun Choudhary on LinkedIn"></a>
  <a href="https://x.com/supersharyai"><img src="https://img.shields.io/badge/X-@supersharyai-000000?logo=x&logoColor=white" alt="SuperShary on X"></a>
  <a href="https://github.com/SuperShary"><img src="https://img.shields.io/badge/GitHub-SuperShary-181717?logo=github&logoColor=white" alt="SuperShary on GitHub"></a>
  <a href="mailto:workwithshary@gmail.com"><img src="https://img.shields.io/badge/Work%20with%20me-workwithshary%40gmail.com-D97757?logo=gmail&logoColor=white" alt="Email Shagun Choudhary"></a>
</p>

- **YouTube:** [SuperShary | AI Automation](https://www.youtube.com/@SuperSharyG63), where the next AI builds and Claude skills show up
- **LinkedIn:** [linkedin.com/in/supershary](https://www.linkedin.com/in/supershary)
- **X:** [@supersharyai](https://x.com/supersharyai)
- **GitHub:** [github.com/SuperShary](https://github.com/SuperShary)
- **Work with me:** need an AI automation or a custom Claude skill? Email [workwithshary@gmail.com](mailto:workwithshary@gmail.com).

Away from AI, Shagun also runs a car channel: [Shagun Choudhary on YouTube](https://www.youtube.com/@Shagunchoudharyrocks).

## ⭐ Support the project

If the council changed your mind, or helped you make it up:

- ⭐ **Star this repo.** It helps other people find Claude Council.
- 📣 **Share a verdict** on [X](https://x.com/intent/post?text=I%20asked%2080%20legendary%20minds%20to%20debate%20my%20decision%20with%20Claude%20Council%20by%20%40supersharyai&url=https%3A%2F%2Fgithub.com%2FSuperShary%2Fclaude-council) or [LinkedIn](https://www.linkedin.com/sharing/share-offsite/?url=https%3A%2F%2Fgithub.com%2FSuperShary%2Fclaude-council). Masks mode keeps it shareable.
- ▶️ **Subscribe** to [SuperShary | AI Automation](https://www.youtube.com/@SuperSharyG63?sub_confirmation=1) on YouTube.
- 🧩 **Contribute** a persona, a council, a source fix or a bug report. Start with [CONTRIBUTING.md](CONTRIBUTING.md), or [open an issue](https://github.com/SuperShary/claude-council/issues).

<details>
<summary><b>Star history</b></summary>

<br>

<a href="https://star-history.com/#SuperShary/claude-council&Date">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://api.star-history.com/svg?repos=SuperShary/claude-council&type=Date&theme=dark">
    <img src="https://api.star-history.com/svg?repos=SuperShary/claude-council&type=Date" alt="Star history chart for SuperShary/claude-council" width="600">
  </picture>
</a>

</details>

## 📝 Citation

GitHub shows a **Cite this repository** button for this repo, generated from [CITATION.cff](CITATION.cff). BibTeX:

```bibtex
@software{choudhary_claude_council_2026,
  author  = {Choudhary, Shagun},
  title   = {Claude Council: a council of 80 legendary minds for Claude},
  year    = {2026},
  version = {1.0.0},
  url     = {https://github.com/SuperShary/claude-council},
  license = {MIT}
}
```

## 📄 License

[MIT](LICENSE) © 2026 Shagun Choudhary.

Claude Council is an independent project. It is not affiliated with or endorsed by Anthropic, or by any person it simulates. Claude is a trademark of Anthropic.

---

<p align="center">
  Built by <a href="https://github.com/SuperShary"><b>Shagun Choudhary (SuperShary)</b></a> ·
  <a href="https://www.youtube.com/@SuperSharyG63">YouTube</a> ·
  <a href="https://www.linkedin.com/in/supershary">LinkedIn</a> ·
  <a href="https://x.com/supersharyai">X</a> ·
  <a href="https://supershary.github.io/claude-council/">Project site</a>
</p>
