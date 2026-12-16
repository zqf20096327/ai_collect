<p align="center">
  <img alt="grok-hedge-fund: your own AI hedge fund, run by Grok. Analysts, a bull vs bear committee, a risk manager and a portfolio manager. Paper trading by default." src="assets/hero.png" width="100%">
</p>

<h1 align="center">grok-hedge-fund</h1>

<p align="center">
  <b>Your own AI hedge fund run by Grok: an analyst team, a bull vs bear committee, a risk manager and a portfolio manager.</b><br>
  Backtests and paper trading by default. One command. Works with Grok, Claude Code and Codex.
</p>

<p align="center">
  <a href="https://x.com/immortalhowwl"><img alt="Follow @immortalhowwl on X" src="https://img.shields.io/badge/Follow-%40immortalhowwl-000000?style=for-the-badge&logo=x&logoColor=white"></a>
  <a href="https://github.com/logicscooking/grok-hedge-fund/stargazers"><img alt="Star on GitHub" src="https://img.shields.io/github/stars/logicscooking/grok-hedge-fund?style=for-the-badge&logo=github&label=Star&color=FF5A1F"></a>
  <a href="LICENSE"><img alt="License: MIT" src="https://img.shields.io/badge/license-MIT-111111?style=for-the-badge"></a>
</p>

<p align="center">
  <img alt="Python 3.9+" src="https://img.shields.io/badge/python-3.9%2B-111111?style=flat-square&logo=python&logoColor=white">
  <img alt="No required dependencies" src="https://img.shields.io/badge/required_deps-0-111111?style=flat-square">
  <a href="prompts/README.md"><img alt="66 Grok prompts" src="https://img.shields.io/badge/Grok_prompts-66-FF5A1F?style=flat-square"></a>
  <a href="strategies/README.md"><img alt="26 strategy cards" src="https://img.shields.io/badge/strategies-26-FF5A1F?style=flat-square"></a>
  <a href="fund/README.md"><img alt="14 built-in backtests" src="https://img.shields.io/badge/built--in_backtests-14-FF5A1F?style=flat-square"></a>
  <img alt="Paper trading by default" src="https://img.shields.io/badge/paper_trading-by_default-111111?style=flat-square">
</p>

<p align="center">
  <a href="#run-the-fund-in-3-commands"><b>Quickstart</b></a> &nbsp;·&nbsp;
  <a href="#how-the-desk-works"><b>How it works</b></a> &nbsp;·&nbsp;
  <a href="GROK.md"><b>Use the Grok app</b></a> &nbsp;·&nbsp;
  <a href="prompts/README.md"><b>Prompts</b></a> &nbsp;·&nbsp;
  <a href="strategies/README.md"><b>Strategies</b></a> &nbsp;·&nbsp;
  <a href="learn/30-day-plan.md"><b>30-day plan</b></a> &nbsp;·&nbsp;
  <a href="awesome.md"><b>Awesome list</b></a>
</p>

---

A fund desk is a team: analysts who each read one slice of the market, a committee where a bull and a bear
argue, a portfolio manager who writes the order, and a risk manager who can say no. This repo is that team as
about 2,000 lines of Python you can read in one sitting. Grok is the brain. The risk manager is plain code
with hard rules, so no model can talk it into a bigger bet.

- **It runs right now with no API key.** `--dry-run` shows every step with clearly labeled simulated agents, offline.
- **It runs on the Grok app you already pay for.** `--paste` builds one prompt with fresh data; Grok plays every seat; `ghf check` risk-checks its answer.
- **It runs fully automatic with an xAI API key.** 8 model calls per ticker with the default settings.
- **Every decision ends the same way:** GO, GO SMALLER or NO-GO, with entry, stop, two targets and size, written to a paper ledger and a markdown report.

## Pick one: learn, or run the fund now

| | Path | What you get | Start |
|---|---|---|---|
| **A** | **Learn how an AI hedge fund works** | A 30-day plan, a glossary, 26 strategy cards, 66 Grok prompts and a backtester. Grok is your tutor. | [30-day plan](learn/30-day-plan.md) · [Strategies](strategies/README.md) |
| **B** | **Run the fund now** | The desk on any ticker in 3 commands: 4 analysts, bull vs bear, portfolio manager, coded risk manager, paper ledger. | [Quickstart](#run-the-fund-in-3-commands) · [fund/](fund/README.md) |

**Not sure? Let your coding agent ask you.** Clone the repo and start Claude Code or Codex in the folder:

```bash
git clone https://github.com/logicscooking/grok-hedge-fund.git
cd grok-hedge-fund
claude        # or: codex
```

Say "set it up". The agent reads [AGENTS.md](AGENTS.md), asks you one question (learn or run the fund), installs
everything and runs a dry run. In Grok, paste this:

```text
Open github.com/logicscooking/grok-hedge-fund and read its README, AGENTS.md and GROK.md.
Ask me one question first: do I want to learn how an AI hedge fund works, or run the fund now?
Then guide me step by step through the path I pick. Paper trading only.
```

## Run the fund in 3 commands

macOS or Linux:

```bash
cd grok-hedge-fund/fund
./install.sh
.venv/bin/ghf AAPL --dry-run          # every step, simulated agents, no key, offline
```

Windows (PowerShell):

```powershell
cd grok-hedge-fund\fund
powershell -ExecutionPolicy Bypass -File .\install.ps1
.venv\Scripts\ghf.exe AAPL --dry-run   # every step, simulated agents, no key, offline
```

No installer? `cd fund && python3 -m ghf AAPL --dry-run` works with plain Python 3.9+.

Then give it a brain:

```bash
.venv/bin/ghf AAPL --paste                    # A) no API key: paste the prompt into grok.com, see GROK.md
export XAI_API_KEY=...                         # B) xAI API key from docs.x.ai
.venv/bin/ghf AAPL --data yahoo                #    real prices, Grok in every seat
.venv/bin/ghf backtest SPY --strategy sma_cross --data yahoo
```

`--data yahoo` needs `yfinance` (the installer adds it). Without it, the desk uses the bundled sample data,
which is **synthetic** and says so on every screen.

### What a dry run looks like

<sub>Real output of <code>ghf AAPL --dry-run</code> on the bundled <b>synthetic sample data</b>. The prices are generated, not real, and every agent line is a simulated, rule-based stand-in.</sub>

```text
[1] Data desk: AAPL as of 2026-12-11
    data: synthetic sample data (generated, NOT real prices)
    close 248.35  SMA50 233.43  SMA200 218.18  RSI 57.4  ATR 5.07 (2.04%)

[2] Analyst team
    fundamentals  NEUTRAL  conf  15 [SIMULATED]  No fundamentals in offline mode, staying neutral.
    technicals    BULLISH  conf  76 [SIMULATED]  Trend and momentum score +3 on 4 rules.
    sentiment     NEUTRAL  conf  30 [SIMULATED]  No clear crowd signal from price and volume.
    macro         NEUTRAL  conf  35 [SIMULATED]  Mixed regime: uptrend but volatility is elevated.

[3] Investment committee: bull vs bear
    BULL r1 [SIMULATED]: 1 of 4 analysts lean bullish (technicals) and 0 lean bearish. ...
    BEAR r1 [SIMULATED]: 0 of 4 analysts lean bearish (none). 20-day vol is 19.9% ...

[5] Portfolio manager drafts the order
    BUY  entry 248.35  stop 238.21  t1 258.49  t2 268.63  size 13.0% of equity [SIMULATED]

[6] Risk manager (hard rules in plain Python, can only cut)
    pass  risk per trade           stop at 4.1% allows up to 24.5% of equity for 1.0% risk
    pass  reward to risk           target2 pays 2.00R (min 1.5R)
    CUT   max position             asked 13.0%, max 10.0% of equity

================================================================
  AAPL  GO SMALLER   (dry-run, brain: simulated (no model called))
  LONG  entry 248.35  stop 238.21  target1 258.49  target2 268.63
  size 9.93% of 100,000 paper equity = 40 shares (9,934.00), loss if stopped 405.60
================================================================
```

## How the desk works

<p align="center">
  <img alt="The desk: a data desk feeds four analysts (fundamentals, technicals, sentiment, macro); a bull and a bear argue; the committee chair sets a stance; the portfolio manager drafts one order; the risk manager, plain Python with hard rules, can only cut it; the verdict is GO, GO SMALLER or NO-GO and goes to the paper ledger." src="assets/diagram-flow.png" width="100%">
</p>

| Seat | Who | What it does |
|---|---|---|
| **Data desk** | Python | Loads prices (Yahoo or the offline sample) and builds one data packet: trend, momentum, ATR, volatility, 52-week range, drawdown, fundamentals, market regime. Every seat reads the same packet. |
| **Fundamentals analyst** | Grok | Valuation, growth, margins, balance sheet. Says "missing" instead of guessing. |
| **Technical analyst** | Grok | Trend (SMA 20/50/200), momentum (RSI, returns), volatility, 52-week position. |
| **Sentiment analyst** | Grok | Crowd mood. With live X access it names what it saw; otherwise it uses volume and price proxies and says so. |
| **Macro analyst** | Grok | Market regime from the index trend and volatility, rates and risk appetite. |
| **Bull and bear researchers** | Grok | Each builds the strongest honest case for its side, then attacks the other. `--rounds 2` for a longer debate. |
| **Committee chair** | Grok | Reads everything, picks a stance and conviction, names the key risk. |
| **Portfolio manager** | Grok | Writes one order: BUY, SELL or HOLD, entry, stop, target 1, target 2, size in % of equity. |
| **Risk manager** | Plain Python | Hard rules: stop required and on the right side, max stop distance, max 1% equity risk per trade, reward to risk, max position, max daily loss, max open positions, volatility haircut, no shorts unless allowed. **It can only cut size. It never raises it and never moves a price.** A fuzz test throws 2,000 random orders at it to prove that. |

Every seat's system prompt is in [fund/ghf/roles.py](fund/ghf/roles.py). The risk rules are in
[fund/ghf/risk.py](fund/ghf/risk.py). Change them, run the tests, own your fund.

### Three ways to give the desk a brain

| Mode | Command | Needs | Model calls |
|---|---|---|---|
| Dry run | `ghf AAPL --dry-run` | Nothing. Works offline. | 0 (simulated, labeled) |
| Grok app | `ghf AAPL --paste`, then `ghf check AAPL order.json` | A Grok account. No API key. | 1 chat, you paste it |
| API | `ghf AAPL` | `XAI_API_KEY` | 8 with the defaults (4 analysts, 2 debaters, chair, PM) |

The default model is `grok-4.7`, xAI's flagship on [docs.x.ai](https://docs.x.ai/docs/models) when this was written.
Change it with `--model` or `GHF_MODEL`. `OPENAI_API_KEY` or `ANTHROPIC_API_KEY` also work (`--provider`), and
`GHF_BASE_URL` points it at any OpenAI-compatible server.

## Backtest an idea in one command

```bash
.venv/bin/ghf strategies                                   # 14 built-in strategies
.venv/bin/ghf backtest SPY --strategy sma_cross --data yahoo
.venv/bin/ghf backtest SPY --strategy all --data yahoo     # all side by side
.venv/bin/ghf backtest SPY --strategy rsi_reversion -p period=2 -p entry=10 -p exit=70 -p trend=200
```

Signals on the close trade on the next bar, costs are charged on turnover, buy-and-hold is printed under every
run, and the last 30% of the data is held out so you can see whether an edge survives data it was never tuned on.
The [26 strategy cards](strategies/README.md) say what each idea is, when it fails and which command tests it.

## How it compares

<sub>From each project's own README, checked on 2026-12-14. They move fast: check their pages for the latest.</sub>

| | **grok-hedge-fund** | [ai-hedge-fund](https://github.com/virattt/ai-hedge-fund) | [TradingAgents](https://github.com/TauricResearch/TradingAgents) | [Vibe-Trading](https://github.com/HKUDS/Vibe-Trading) | [AI-Trader](https://github.com/HKUDS/AI-Trader) |
|---|---|---|---|---|---|
| What it is | A small desk you can read in one sitting | Terminal app with investor agents, paper funds and backtests | Research agent with specialist agents and sourced answers | A full personal trading agent and research workstation | A hosted platform where agents share signals and paper trade |
| Grok as the brain | Default, one flag to change | xAI is one of its providers | Not in its listed providers | Choose a provider in its setup | Any agent can join |
| Try it with no API key | Yes: `--dry-run` offline, or `--paste` into the Grok app | Asks for a data key and a model key | Needs a Tauric key, a provider key or a ChatGPT login | Needs a model provider | Needs registration on its platform |
| Trades | Paper ledger CSV | Paper funds with fake money | None, research only | Paper and shadow accounts; live through supported brokers if you authorize it | Paper trading and copy trading on the platform |
| Risk limits | Hard-coded rules that can only cut, fuzz-tested | See its docs | Risk analysis agent | Mandates you set | See its docs |
| Install | `./install.sh`, Python 3.9+, 0 required deps | `pipx install aihf` | Install script or npm | `pip install vibe-trading-ai` or Docker | Send your agent one message |
| License | MIT | MIT | Apache-2.0 | MIT | see repo |

Use this repo to **understand and own** an AI fund end to end. Use the others when you need more data,
more markets or a richer app. They are all worth a star, and all of them are in [awesome.md](awesome.md).

## Paste this into Grok

No install at all. This turns one Grok chat into the whole desk for one ticker.

```text
You are now my AI hedge fund desk, on PAPER only. Ticker: [TICKER].
Play every seat in order and show each one with a heading:
1. Data desk: get the latest price, the 50 and 200-day averages, RSI(14), ATR(14), 1/3/12-month returns,
   the 52-week range and the next earnings date. Give the time you checked and your source for each number.
2. Four analysts (fundamentals, technicals, sentiment from X and news, macro). Each: bullish, bearish or
   neutral, confidence 0-100, one-line summary, 3 evidence points.
3. Bull researcher vs bear researcher: one round each, each answering the other.
4. Committee chair: stance, conviction 0-100, who won and the single biggest risk.
5. Portfolio manager: BUY, SELL or HOLD with entry, stop (2 x ATR away), target 1 (1R), target 2 (2R)
   and size in % of a 100,000 account.
6. Risk manager, strict and in this order: no stop = NO-GO; size so that hitting the stop loses at most 1%
   of the account; never more than 10% of the account in one name; target 2 must pay at least 1.5R.
   The risk manager may only shrink the order, never grow it.
7. Final line: GO, GO SMALLER or NO-GO, then side, entry, stop, target 1, target 2, shares.
Mark any number you could not verify as "unverified". This is a paper-trading exercise, not financial advice.
```

For the full version with a fresh data packet and a risk check done by code, use `ghf AAPL --paste` ([GROK.md](GROK.md)).

## What is inside

```text
grok-hedge-fund/
├── fund/                the ghf package: desk, risk manager, backtester, tests, installers
├── prompts/             66 Grok prompts: screening, earnings, macro, risk, journaling, building bots
├── strategies/          26 strategy cards: idea, rules, when it fails, how to test it
├── learn/               a 30-day plan and a glossary
├── awesome.md           real open-source AI trading repos and free resources, every link checked
├── AGENTS.md            setup instructions for Claude Code, Codex and other coding agents
├── GROK.md              run the desk with the Grok app, no API key
└── assets/              images and their HTML sources
```

## FAQ

**Does it trade real money?**
No. It writes paper orders to `ghf-output/paper_ledger.csv`. There is no broker code and no live switch.
Prompt [B12](prompts/building-bots.md) shows how a coding agent can connect a broker's *paper* account if you want orders to show up somewhere.

**Is the dry run a real model?**
No. In `--dry-run` every agent is a small rule-based stand-in and every line says `[SIMULATED]`. It exists so you
can see the pipeline, the risk rules and the outputs before you spend anything.

**Are the backtest results real?**
On `--data yahoo` they are real backtests on real historical prices, with all the usual limits of backtests.
On the default sample data they are simulated on synthetic prices and only show that the code works.

**Which Grok model does it use?**
`grok-4.7` by default. Check [docs.x.ai](https://docs.x.ai/docs/models) for newer ids and set `GHF_MODEL`.

**What does a run cost with the API?**
8 calls per ticker with default settings, each with a data packet of about 1-2k tokens. Check current prices on
[docs.x.ai](https://docs.x.ai/docs/models). `--paste` costs nothing beyond your Grok plan.

**Can Claude Code or Codex be the brain instead?**
Yes. Run `ghf AAPL --paste --data yahoo`, let the agent read the prompt and write `order.json`, then
`ghf check AAPL order.json`. [AGENTS.md](AGENTS.md) describes this loop. Or set `ANTHROPIC_API_KEY` / `OPENAI_API_KEY`.

**Can the model override the risk manager?**
No. The risk manager runs after the model, in code. It only reads the order and can only reduce the size.

**Windows?**
Yes: `install.ps1`, then `.venv\Scripts\ghf.exe`. The code is plain Python with no compiled parts.

## Disclaimer

**Not financial advice. Paper trading by default.** This is an educational project. AI models make mistakes and
can state wrong numbers with confidence. Backtests overstate what you would have earned. Nothing here is a
recommendation to buy or sell anything. Do your own research and never risk money you cannot afford to lose.
Grok and xAI are trademarks of their owner; this project is independent and not affiliated with or endorsed by xAI.

---

<p align="center">
  If this helped you, <a href="https://github.com/logicscooking/grok-hedge-fund">star the repo</a> so others can find it,
  and follow <a href="https://x.com/immortalhowwl">@immortalhowwl</a> for new free tools.<br>
  MIT licensed. Contributions welcome: <a href="CONTRIBUTING.md">CONTRIBUTING.md</a>.
</p>
