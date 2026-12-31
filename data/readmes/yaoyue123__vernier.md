<div align="center">
<img src="docs/assets/hero.png" alt="Vernier·微尔 — A-share research, natively" width="100%" />

# Vernier·微尔

**Vernier·微尔 (formerly ATW) is a native A-share research terminal for Windows and Linux, built from scratch in Rust + GPUI.**

**量出零头看清市场 · Measure every tick. See the market clearly.**

Formerly ATW (Astock Trading Workbench). Live A-share data. One portable binary.<br>
Live quotes · K-line workspace · screening · 41 backtests · DeepSeek agents · local MCP.

<a href="https://github.com/yaoyue123/vernier/releases/latest/download/vernier-portable-win64.zip"><img src="https://img.shields.io/badge/Download-Windows%20x64-2563eb?style=for-the-badge&logo=windows&logoColor=white" alt="Download Vernier portable Windows x64" height="40"></a>
<a href="https://github.com/yaoyue123/vernier/releases/latest/download/vernier-portable-linux-x64.tar.gz"><img src="https://img.shields.io/badge/Download-Linux%20x64-0e9db5?style=for-the-badge&logo=linux&logoColor=white" alt="Download Vernier portable Linux x64" height="40"></a>
<a href="https://github.com/yaoyue123/vernier"><img src="https://img.shields.io/github/stars/yaoyue123/vernier?style=for-the-badge&logo=github&label=Star" alt="GitHub stars" height="40"></a>
<a href="https://yaoyue123.github.io/vernier/"><img src="https://img.shields.io/badge/Website-Vernier-111827?style=for-the-badge&logo=githubpages&logoColor=white" alt="Vernier website" height="40"></a>

[Website](https://yaoyue123.github.io/vernier/) · [中文文档](README.zh-CN.md) · [Screenshots](#screenshots) · [Features](#features) · [Quick Start](#quick-start) · [Architecture](#architecture) · [API & MCP](#local-api--mcp)

![Platform](https://img.shields.io/badge/platform-Windows%2010%2F11%20%7C%20Linux%20x64-0078D4)
![Rust](https://img.shields.io/badge/Rust-2024%20edition-orange)
![UI](https://img.shields.io/badge/UI-GPUI%200.3-0ea5e9)
![Components](https://img.shields.io/badge/components-GPUI%20Component%201.2-1B66E8)
![Icons](https://img.shields.io/badge/icons-Lucide-000000)
![Fonts](https://img.shields.io/badge/fonts-Manrope%20%2B%20JetBrains%20Mono-3E7BFA)
![Storage](https://img.shields.io/badge/storage-SQLite-003B57)
![License](https://img.shields.io/badge/license-MIT-green)
![Release](https://img.shields.io/github/v/release/yaoyue123/vernier?color=6c5ce7)
![Downloads](https://img.shields.io/github/downloads/yaoyue123/vernier/total?label=downloads&color=22c55e)
[![Vernier MCP server](https://glama.ai/mcp/servers/yaoyue123/vernier/badges/score.svg)](https://glama.ai/mcp/servers/yaoyue123/vernier)

<sub>5,500+ symbols · 41 backtest strategies · 65 factors · 19 technical indicators · 43 MCP tools</sub>

</div>

> **The short version:** Vernier is what you get when a K-line terminal, a stock screener, a quant backtest lab and an AI research desk share one process, one SQLite database and one local API. No Python. No Node. No browser tab.

## What you get

- **Live market data.** Quotes, K-lines, intraday, 5-level order book, limit-up pools, sectors, capital flow, Dragon-Tiger, F10, announcements, reports and news come from public A-share feeds.
- **A serious K-line workspace.** Daily, weekly and monthly bars with MA5/10/20/60, volume, MACD, KDJ, RSI, crosshair OHLC, intraday chart, 19 technical indicators and a decision panel.
- **Screening to backtest in one place.** 12 screener strategies over a full-market snapshot, 9-factor scoring, 41 backtest strategies, 65 factors and reinforcement-learning experiments on local SQLite history.
- **DeepSeek when you want it.** Optional AI chat, natural-language screening, multi-agent research, six-stage deep reports and portfolio/review diagnosis. Rule-based features work without a key.
- **Built for automation.** A read-only local REST API and a 43-tool MCP server expose the same workflows as the desktop UI.


## How Vernier compares

| | Vernier | Qlib | vn.py | 同花顺 / 通达信 |
|---|---|---|---|---|
| Form | Native desktop app for Windows/Linux, one portable binary | Python quant research framework | Python trading framework | Commercial desktop / mobile terminals |
| Install | Download zip, extract, run — no Python | Python environment + data setup | Python environment + gateway setup | Installer / account registration |
| Live A-share quotes & K-lines | Yes, built-in terminal | Research data pipelines, no live terminal UI | Via data/trading gateways | Yes, core strength |
| Screening | 12 built-in strategies, 9-factor scoring | Factor/model research workflows | Strategy modules | Built-in screeners (some paid) |
| Backtesting | 41 strategies, 65 factors, local SQLite history | ML-oriented backtesting | Event-driven backtesting | Limited / paid tiers |
| AI agents | Optional DeepSeek multi-agent research | Model research, bring your own stack | Bring your own | Built-in AI features |
| MCP for AI coding tools | 43-tool local MCP server | No | No | No |
| License | MIT, open source | MIT, open source | MIT, open source | Proprietary |

Qlib and vn.py are excellent if you want a Python quant stack; 同花顺/通达信 are mature commercial terminals. Vernier is for people who want screening, backtesting and AI research in one native app without setting up Python.

## Screenshots

| Stock workspace — K-line, MA, volume and crosshair OHLC | Quant lab — 41 backtests, 65 factors, RL |
|---|---|
| ![Vernier stock K-line workspace](docs/screenshots/02_stock_kline.png) | ![Vernier quant lab](docs/screenshots/04_quant.png) |
| **Deep research** — evidence ledger, calculations and data gaps | **Smart screener** — full-market filters and factor scoring |
| ![Vernier deep research report](docs/screenshots/08_research.png) | ![Vernier smart screener](docs/screenshots/05_screen.png) |

More views: [AI assistant](docs/screenshots/06_ai.png) · [multi-agent research](docs/screenshots/07_agents.png) · [review](docs/screenshots/09_review.png) · [portfolio](docs/screenshots/10_portfolio.png) · [news](docs/screenshots/13_news.png) · [settings](docs/screenshots/11_settings.png) · [light theme](docs/screenshots/12_dashboard_light.png).

## Features

| Module | Capabilities |
|---|---|
| Market Overview | Major indices, market breadth and turnover, watchlist, sentiment, limit-up ladder, top gainers/losers, most active stocks, hot sectors, main capital flow, Dragon-Tiger list, 7×24 news |
| Stock Workspace | Intraday/daily/weekly/monthly K-lines, wheel zoom, drag pan, double-click fullscreen, trendline/horizontal/Fibonacci/rectangle/text/eraser drawing tools, MA5/10/20/60, volume, MACD/KDJ/RSI, crosshair OHLC, 5-level order book, 19 indicators, capital & chips, F10, reports, signals and decision dashboard |
| Smart Screener | 12 built-in strategies, full-market snapshot, technical filters, F10 verification, 9-factor scoring, risk controls, AI re-ranking and natural-language screening |
| AI Assistant | Research Q&A grounded in live stock/market context with DeepSeek streaming and stop control, natural-language stock screening (问财) and chat export |
| Signal & Alerts | Price, change %, volume ratio and signal alerts with trigger history and configurable sensitivity |
| Quant Lab | 41 backtest strategies, 65 factors and reinforcement-learning experiments, using the SQLite history database and cached fundamentals |
| Multi-Agent Research | Parallel analysts, bull/bear debate, risk control and manager decision; historical calls scored against 5-day returns |
| Deep Research | Six-stage research reports with evidence ledger, calculations, conflicts and data gaps; archived as JSON/Markdown |
| Short-Term Review | Limit-up, failed-board, limit-down and previous-day limit-up pools, sentiment cycle, consecutive-board ladder, sector rotation, Dragon-Tiger list, news, journal and next-day verification |
| Portfolio & Journal | Trade replay, holdings, returns, drawdown, VaR/ES, risk contribution, correlations, stress tests, AI diagnosis |
| News Center | 7×24 flash news, announcements, industry/macro research and Dragon-Tiger list |
| Settings | Light theme by default (dark optional), settings search, proxy and refresh interval, SQLite history status and retention, provider health, DeepSeek and local REST/MCP; confirm dialogs, alert drawer and shortcut panel |

## Quick Start

### Portable package

**Windows (x64)**

1. Download `vernier-portable-win64.zip` from **[Releases](https://github.com/yaoyue123/vernier/releases/latest)**.
2. Extract it and run `vernier.exe`.
3. Data is stored next to the executable in `data/` (`vernier.db`, `settings.json`, `local-api.json`). Set `VERNIER_HOME` to use another data directory.
4. No runtime installation is required. The bundled SQLite database already contains full-market daily K-line history; on first launch Vernier refreshes it in the background.

**Linux (x64)**

1. Download `vernier-portable-linux-x64.tar.gz` from **[Releases](https://github.com/yaoyue123/vernier/releases/latest)**.
2. Extract and run:

   ```bash
   tar -xzf vernier-portable-linux-x64.tar.gz
   ./vernier-linux-x64/vernier
   ```

3. Requires 64-bit desktop Linux (glibc 2.30+), an X11 or Wayland session, and a Vulkan-capable driver (OpenGL fallback supported). On minimal Debian/Ubuntu installs:

   ```bash
   sudo apt install libxcb1 libxcb-xkb1 libxkbcommon0 libxkbcommon-x11-0 libfontconfig1 libfreetype6 libvulkan1 mesa-vulkan-drivers
   ```

4. The archive includes the same SQLite history snapshot (`data/vernier.db`). Data is stored next to the binary in `data/`, or in `VERNIER_HOME` if set.

### DeepSeek (optional)

Open **Settings → DeepSeek**, enter your API key (or set the `DEEPSEEK_API_KEY` environment variable), and test the connection. The default endpoint is `https://api.deepseek.com` and the default model is `deepseek-flash`. The key is stored locally in `data/settings.json` and is never committed to the repository.

## Architecture

```
vernier/
├── crates/core/          library: providers, SQLite, indicators, engines, AI, workflows, REST/MCP
│   └── src/
│       ├── providers/    capability chains: quotes, K-lines, market, news, fundamentals
│       ├── db.rs         SQLite schema, WAL, transactions, history sync
│       ├── screener.rs   strategy filters and scoring
│       ├── backtest.rs   backtest engine and 41-strategy catalog
│       ├── factor_lab.rs factor calculations
│       ├── rl.rs         reinforcement-learning experiments
│       ├── ai.rs         DeepSeek client and prompts
│       ├── research.rs   multi-agent and deep research
│       ├── portfolio.rs  portfolio risk analytics
│       ├── review.rs     short-term review
│       ├── api.rs        local REST + MCP server
│       └── workflows.rs  shared orchestration for UI and API
├── crates/app/           GPUI desktop application (12 pages, theme, chart, widgets)
├── docs/                 GitHub Pages site, screenshots, design notes, press kit
└── 使用说明.txt           portable usage guide (Chinese)
```

The core crate is UI-independent. Pages only render state and dispatch actions; the same `workflows` layer powers the desktop UI, REST endpoints and MCP tools. Market data flows through capability chains with retry/circuit-breaker behavior, then into an in-memory TTL cache and the SQLite history store. See [Chinese design notes](docs/DESIGN.zh-CN.md) for the detailed data-source and engine design.

### SQLite history store

- Database file: `data/vernier.db` (bundled `rusqlite`, WAL mode).
- `bars(symbol, period, trade_date)` stores open/high/low/close/volume/amount/turnover/change %, amplitude and volume ratio for daily, weekly and monthly bars.
- Default retention: 365 calendar days for daily bars (configurable 30–3650 days); full available history is fetched on demand for weekly/monthly views.
- Full-market sync covers ~5,500 A-share symbols. Backtests, RL, factors, charts and screeners read the same history database, so research is reproducible without re-downloading data.
- Caches for F10 and full-market snapshots live in SQLite as well; small configuration files remain readable JSON.

## Local API & MCP

The desktop app starts a local API at `http://127.0.0.1:32170` by default (port is configurable; it advances if occupied). It is read-only and shares the same data and workflows as the UI. Every endpoint except `/health` requires:

```http
Authorization: Bearer <token>
```

The token is generated in `data/local-api.json` and shown in **Settings → Local API / MCP**. MCP clients connect to `http://127.0.0.1:<port>/mcp` over HTTP.

```json
{
  "mcpServers": {
    "vernier": {
      "type": "http",
      "url": "http://127.0.0.1:32170/mcp",
      "headers": { "Authorization": "Bearer <token>" }
    }
  }
}
```


### MCP tool categories (43 tools)

| Category | What AI clients can query |
|---|---|
| Market & quotes | Indices, breadth, sectors, capital flow, limit-up pools, Dragon-Tiger list |
| Stock & K-lines | Quotes, daily/weekly/monthly bars, intraday, 19 technical indicators, F10 |
| Screening | 12 screener strategies, factor scoring, natural-language screening |
| Backtesting & factors | 41 backtest strategies, 65 factors on local SQLite history |
| AI research | Multi-agent analysis, deep research reports, portfolio/review diagnosis |
| Portfolio & alerts | Holdings, risk metrics, signal and price alerts |

Works with Claude Code, Cursor, Cline and any MCP client that supports HTTP transport — see the configuration above. Also listed on [Glama](https://glama.ai/mcp/servers/yaoyue123/vernier).

## Build from Source

Requirements: Rust stable toolchain, Windows 10/11 x64 or Linux x64. On Windows, either the MSVC or GNU Rust toolchain works. On Linux, install the native build dependencies first:

```bash
sudo apt install build-essential pkg-config libwayland-dev libxkbcommon-dev libxkbcommon-x11-dev \
  libx11-dev libx11-xcb-dev libxcursor-dev libxrandr-dev libxi-dev libfontconfig1-dev \
  libfreetype6-dev libasound2-dev libxcb1-dev libxcb-render0-dev libxcb-shape0-dev \
  libxcb-xfixes0-dev libxcb-xkb-dev libxcb-icccm4-dev libxcb-keysyms1-dev libxcb-cursor-dev \
  libvulkan-dev libssl-dev libdbus-1-dev
```

The project uses GPUI 0.3, GPUI Component 1.2 and bundled SQLite.

```powershell
git clone https://github.com/yaoyue123/vernier.git
cd vernier
cargo test -p vernier-core
cargo build --release -p vernier
```

The executable is written to `target/release/vernier.exe` on Windows and `target/release/vernier` on Linux. To package a Linux release directory and `vernier-portable-linux-x64.tar.gz`:

```bash
bash scripts/build_linux.sh
```

If the repository path contains non-ASCII characters, point `CARGO_TARGET_DIR` to an ASCII path:

```powershell
$env:CARGO_TARGET_DIR = "C:/temp/vernier-target"
cargo test -p vernier-core
cargo build --release -p vernier
```

Test fixtures are compiled only under `#[cfg(test)]`. Current test suite: **47 tests** covering indicators, signals, strategies, backtesting, RL, factors, agents, research, portfolio, storage, provider parsers and SQLite history operations.

UI regression is repeatable on Windows: `powershell -ExecutionPolicy Bypass -File scripts/ui_audit.ps1` launches `vernier`, captures all 12 pages by keyboard shortcut, writes a contact sheet and `ui-audit.md` density report to `%TEMP%\vernier-ui-audit`, and stops the app. Pass `-Exe <path>` or `-LeaveOpen` when iterating locally.


## FAQ

**Where does the data come from? Is it delayed?**
Public Eastmoney and Tencent A-share interfaces, cached into local SQLite. If a source is delayed or rate-limited, retry or refresh later.

**Do I need a DeepSeek API key?**
No. Quotes, K-lines, screening (12 strategies), backtesting (41 strategies, 65 factors) and portfolio tools work without one. A key enables AI chat, natural-language screening and multi-agent research.

**Windows SmartScreen / antivirus warns about the exe. Why?**
The portable build is not code-signed yet, so SmartScreen may warn on first run. Verify the download against `vernier-SHA256SUMS.txt` in the release, or build from source.

**Where is my data stored?**
Next to the executable in `data/` (`vernier.db`, `settings.json`, `local-api.json`), or in `VERNIER_HOME` if set. Nothing is uploaded to an Vernier cloud — there isn't one.

**What works offline?**
Charts, screening and backtests can read the bundled/cached SQLite history for 5,500+ symbols. Live quotes and history refresh need network access.

**Which platforms are supported?**
Windows 10/11 x64 and Linux x64 are supported. macOS is not supported yet. The Linux build requires an X11 or Wayland desktop session and Vulkan/OpenGL drivers.

**Is this investment advice?**
No. Vernier is a research and learning tool; it does not guarantee returns. Verify data independently.

## Data, Limitations & Disclaimer

- Market and reference data come from public Eastmoney and Tencent interfaces. They may be delayed, rate-limited or temporarily unavailable; retry or refresh if a source is down.
- K-line history in the bundled database is a snapshot; run the app or use the history sync action to refresh it.
- AI outputs are generated by third-party models when configured and may be inaccurate. Verify all data independently.
- This project is for research and learning only. It is **not investment advice** and does not guarantee returns.
- Vernier is an independent project and is not affiliated with any exchange, broker or data vendor.

## License

[MIT](LICENSE) © 2026 yaoyue123

<sub>If Vernier saves you time, consider giving the repo a star — it helps more A-share developers find it.</sub>
