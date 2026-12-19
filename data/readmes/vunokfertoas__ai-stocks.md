<p align="center">
  <a href="https://vunokfertoas.github.io/ai-stocks/">
    <img src="docs/assets/banner.svg" alt="AI Stocks" width="840">
  </a>
</p>

<a href="https://vunokfertoas.github.io/ai-stocks/">⬆️ Open the AI Stocks website</a>

<h1 align="center">AI Stocks</h1>

<p align="center"><em>AI stocks ranker: score NVIDIA, AMD, Microsoft and other AI names on growth, momentum and valuation from a bundled snapshot.</em></p>

---

## What it does

- Ranks AI-related US names on growth/momentum/valuation
- Explainable factor scores
- Bundled snapshot, offline CSV

## Quick start

```bash
git clone https://github.com/vunokfertoas/ai-stocks
cd ai-stocks
pip install -r requirements.txt
python -m ai_stocks rank
```

## Sample output

```text
NVDA 82.4 growth | AVGO 74.1 growth | MSFT 71.3 quality | AMD 66.8 momentum
```

## Markets & indices

Covers AI-related US stocks on the Nasdaq and NYSE; add tickers from the S&P 500, Dow Jones Industrial Average or global AI names from the Hang Seng Index and Nikkei 225.

## FAQ

**Which AI stocks are ranked?** — A bundled universe of US AI-related names (NVIDIA, AMD, Broadcom, Microsoft, Meta and more).
**How are scores built?** — Weighted growth, momentum and valuation percentiles.
**Is this investment advice?** — No. Educational use only.

## Citation

```bibtex
@software{ai_stocks,
  title = {AI Stocks},
  author = {vunokfertoas},
  year = {2026},
  url = {https://github.com/vunokfertoas/ai-stocks}
}
```

Code: https://github.com/vunokfertoas/ai-stocks

## Disclaimer

Educational and informational use only. Not investment advice.
