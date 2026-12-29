<div align="center">

<p><strong>English</strong> · <a href="README.zh-CN.md">简体中文</a> · <a href="https://ornitorank.me?utm_source=github&utm_medium=slimdom">OrnitoRank</a></p>

# slimdom

**3.20 MB Rust HTML-to-Agent reader & MCP server for Claude Code, Cursor & computer-use agents — cuts web tokens by 89.5%–97.2% in ~1 ms, zero browser.**

Replace slow Playwright/Chromium page dumps with structured commerce data & clickable action maps · **0.83–1.23 ms/page** (local warm) · Built-in TLS + HTML5 parser + URL resolver + stdio MCP server.

[![CI](https://github.com/emirflux/slimdom/actions/workflows/ci.yml/badge.svg)](https://github.com/emirflux/slimdom/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-6d38f5.svg)](LICENSE)
[![Rust](https://img.shields.io/badge/Rust-3.20%20MB%20binary-orange?logo=rust&logoColor=white)](Cargo.toml)
[![MCP Server](https://img.shields.io/badge/MCP-2%20Tools%20(stdio)-10B981.svg)](server.json)
[![Token Savings](https://img.shields.io/badge/Token%20Savings-89.5%25--97.2%25-059669.svg)](#measured-benchmarks)
[![Listed on mcpservers.org](https://mcpservers.org/badge.svg)](https://mcpservers.org/servers/emirflux/slimdom)

<img src="assets/slimdom-demo-animated.svg" width="880" alt="slimdom terminal demo: 92.0% HTML token reduction in ~1 ms with zero headless browser">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/slimdom-benchmark-dark.svg">
  <img src="assets/slimdom-benchmark-light.svg" width="880" alt="slimdom HTML Token Reduction Benchmarks">
</picture>

</div>

---

## Why `slimdom`?

- **Article extractors** (`Readability`, `webxtract`) strip out buttons, forms, prices, and catalog grids.
- **Headless browsers** (`Playwright`, `Chromium`) burn hundreds of MB of RAM and take seconds per page.
- **`slimdom`** runs in **~1 ms** with zero browser and emits two things AI agents actually need:
  1. **Commerce data (`[PRODUCT]` & `[CATALOG]`):** Name, brand, SKU, price, old price, currency, normalized `InStock`/`OutOfStock`, rating, breadcrumbs, variants, and deduplicated multi-product cards.
  2. **Indexed action map (`[ACTIONS]`):** Clickable references (`[b1..]`, `[i1..]`, `[a1..]`) prioritizing `<main>` / `<article>` controls, skipping hidden nodes & mega-menu noise, and resolving relative URLs automatically.

---

## Measured Benchmarks

Measured on `x86_64-pc-windows-gnu`, release build (`opt-level = "z"`, `lto = true`, `strip = true`):

| Source | Type | Raw HTML | `slimdom` Output | Tokens Saved | Latency |
| :--- | :--- | ---: | ---: | ---: | ---: |
| `fixtures/sample_ecommerce.html` | Product (50 warm runs) | `47,024 B (~11,694 tok)` | `1,372 B (~328 tok)` | **97.2%** | `1.23 ms` (`816 pages/s`) |
| `fixtures/sample_catalog.html` | Catalog, 8 items (50 warm runs) | `24,334 B (~6,072 tok)` | `1,131 B (~278 tok)` | **95.4%** | `0.83 ms` (`1,200 pages/s`) |
| `https://books.toscrape.com/` | Live catalog (20 items) | `51,294 B (~12,819 tok)` | `4,150 B (~1,029 tok)` | **92.0%** | `10.23 ms` (cold parse) |
| `https://books.toscrape.com/catalogue/a-light-in-the-attic_1000/index.html` | Live product | `9,279 B (~2,319 tok)` | `974 B (~243 tok)` | **89.5%** | `4.66 ms` (cold parse) |
| `https://news.ycombinator.com/` | Live feed | `32,430 B (~8,107 tok)` | `1,802 B (~451 tok)` | **94.4%** | `8.30 ms` (cold parse) |

### Local Extractor Comparison (`slimdom` vs. Python HTML Extractors)

Measured locally on this machine via `python bench/compare_extractors.py` (exact same HTML fixtures; `tokens = ceil(chars / 4)`):

**Product page (`fixtures/sample_ecommerce.html` — Raw: `47,023 B`, `~11,694 tok`):**

| Extractor | Output | Est. Tokens | Saved | Parse Time (median) | Commerce Fields | Action Map |
| :--- | ---: | ---: | ---: | ---: | :---: | :---: |
| **`slimdom v0.3.2`** *(in-process)* | **`1,429 B`** | **`~342`** | **97.1%** | **`1.31 ms`** *(`25.93 ms` CLI)* | **Yes** | **Yes** |
| `BeautifulSoup4 (lxml)` `.get_text()` | `4,390 B` | `~1,040` | 91.1% | `6.99 ms` | No | No |
| `lxml.html` `.text_content()` | `39,960 B` | `~9,932` | 15.1% | `1.91 ms` | No | No |
| `markdownify` | `5,827 B` | `~1,398` | 88.0% | `11.87 ms` | No | No |

**Catalog page, 8 items (`fixtures/sample_catalog.html` — Raw: `24,333 B`, `~6,072 tok`):**

| Extractor | Output | Est. Tokens | Saved | Parse Time (median) | Commerce Fields | Action Map |
| :--- | ---: | ---: | ---: | ---: | :---: | :---: |
| **`slimdom v0.3.2`** *(in-process)* | **`1,321 B`** | **`~325`** | **94.6%** | **`1.72 ms`** *(`20.39 ms` CLI)* | **Yes** | **Yes** |
| `BeautifulSoup4 (lxml)` `.get_text()` | `1,163 B` | `~281` | 95.4% | `6.19 ms` | No | No |
| `lxml.html` `.text_content()` | `19,735 B` | `~4,924` | 18.9% | `1.98 ms` | No | No |
| `markdownify` | `1,907 B` | `~467` | 92.3% | `27.87 ms` | No | No |

> *Note:* On `sample_catalog.html`, `BeautifulSoup4` emits slightly fewer bytes only because it strips all URLs, buttons, and structured prices. `slimdom` outputs resolved URLs plus clickable `[b1]` / `[a1]` refs.

### Architecture Comparison vs. Browser & Cloud Extractors

*(Qualitative runtime comparison — `Playwright`, `Crawl4AI`, and `Firecrawl` are **not** run in the local script above because they require headless Chromium or a cloud API key.)*

| Tool | Runtime | JS Execution | Best For |
| :--- | :--- | :---: | :--- |
| **`slimdom`** *(MIT)* | Single `3.20 MB` Rust binary (local, `~1 ms` parse) | No | Fast, zero-browser SSR/static commerce HTML, local MCP & token minimization |
| **`Playwright` / `Crawl4AI`** | Python/Node + headless Chromium | Yes | Client-rendered SPAs, interactive flows, full DOM execution |
| **`Firecrawl`** | Cloud scraping API / self-hosted stack | Yes | Managed anti-bot, proxy rotation, JS-heavy web crawling at scale |

---

## Install & Quick Start

```bash
# Linux x86_64 (one-line prebuilt binary)
curl -fsSL https://raw.githubusercontent.com/emirflux/slimdom/main/install.sh | sh

# Windows (Scoop)
scoop bucket add emirflux https://github.com/emirflux/scoop-bucket
scoop install slimdom

# macOS / Any OS (build from source with Rust)
cargo install --git https://github.com/emirflux/slimdom
```

```bash
# Compress a live catalog page (relative URLs resolved automatically)
slimdom parse https://books.toscrape.com/ --stats

# Smallest prompt: extract only commerce data
slimdom parse https://books.toscrape.com/ --only commerce

# Pipe HTML from stdin with base URL
cat page.html | slimdom parse - --base-url https://example.com --stats

# Structured JSON output
slimdom parse fixtures/sample_catalog.html --format json

# Reproducible local benchmark
slimdom bench fixtures/sample_ecommerce.html --runs 50 --markdown
```

---

## MCP Server Configuration (Claude Code, Cursor, Codex, Antigravity)

```json
{
  "mcpServers": {
    "slimdom": {
      "command": "slimdom",
      "args": ["mcp"]
    }
  }
}
```

### Exposed MCP Tools (`2`)
- `diet_html({ html, base_url?, format?: "compact" | "json", only?: "all" | "commerce" | "actions" | "content", include_nav?: false })`
- `diet_url({ url, format?: "compact" | "json", only?: "all" | "commerce" | "actions" | "content", include_nav?: false })`

*(Tool names `diet_html` / `diet_url` are preserved for full backward compatibility with `dom-diet` v0.3.0.)*

---

## Part of the Agent-Readable Web Ecosystem

- **[`emirflux/ornitorank`](https://github.com/emirflux/ornitorank)** — MIT GEO Fix Compiler, CI Gate & Citation Hijack Engine (10 MCP tools)
- **[`emirflux/coding-agent-sdk-bench`](https://github.com/emirflux/coding-agent-sdk-bench)** — Live benchmark of 50 top API/SDK docs for Claude Code & Cursor
- **[`emirflux/open-geo-benchmarks`](https://github.com/emirflux/open-geo-benchmarks)** — Reproducible GEO Engine benchmark + 10,344-domain index
- **Web Platform:** [ornitorank.me](https://ornitorank.me?utm_source=github&utm_medium=slimdom_footer)

## License

[MIT License](LICENSE) · Copyright © 2026 OrnitoRank.

<!-- mcp-name: io.github.emirflux/slimdom -->
