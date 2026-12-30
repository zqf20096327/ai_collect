<p align="center">
  <img src="assets/logo.png" width="120" alt="NullReader logo">
</p>

<h1 align="center">NullReader</h1>

<h3 align="center">A Rust-native distributed platform for collecting data from the web.</h3>

<p align="center">Scrape any page, turn websites into APIs, and watch what changes: by API, in Studio, or from your AI.</p>

<p align="center">
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-Apache--2.0-6a3ffc?style=flat-square" alt="Apache-2.0"></a>
  <a href="https://hub.docker.com/r/nullreader/nullreader"><img src="https://img.shields.io/docker/pulls/nullreader/nullreader?style=flat-square&color=6a3ffc" alt="Docker pulls"></a>
  <img src="https://img.shields.io/badge/MCP-ready-6a3ffc?style=flat-square" alt="MCP">
  <img src="https://img.shields.io/badge/Rust-native-6a3ffc?style=flat-square" alt="Rust">
</p>

<p align="center">
  <strong>English</strong> · <a href="README.zh-CN.md">简体中文</a>
</p>

<p align="center">
  <a href="#playground">Playground</a> ·
  <a href="#web-to-api">Web to API</a> ·
  <a href="#automations">Automations</a> ·
  <a href="#quickstart">Quickstart</a> ·
  <a href="#architecture">Architecture</a> ·
  <a href="docs/api.md">API</a>
</p>

<p align="center">
  <img src="assets/overview.svg" width="100%" alt="The platform's three parts. Playground turns a page into Markdown, HTML, tables, records, links or a screenshot. Web to API: an AI agent builds an endpoint from a site, and it answers as JSON. Automations read a page on a schedule, show what changed and send a webhook.">
</p>

## Playground

The full scraping service behind one box: scrape, crawl, map, search, batch, and file parsing. Get Markdown, HTML, tables, records, links, or a screenshot.

<p align="center">
  <img src="assets/studio-playground.webp" width="100%" alt="A page's address typed in Studio's playground and scraped, and the page read as clean Markdown">
</p>

## Web to API

Tell your AI which site and what data. It opens the page, finds the request behind it, tests it, and saves a clean JSON endpoint.

<p align="center">
  <img src="assets/web-to-api.svg" width="100%" alt="Asked to build an API from hn.algolia.com, an AI agent opens the page, finds the request with the data, checks the answer and saves the API in 25 seconds and 4.1k tokens. Called with a search word, it returns the stories as JSON in 0.4 seconds, with no page rendered.">
</p>

- **Under 10k tokens an endpoint.** 2.1k to 4.1k on five real sites, in under 30 seconds each. [How it was measured](docs/benchmarks.md#making-an-api-with-ai)
- **Answers in a second or two.** Where the site has an endpoint of its own, the API calls it directly and renders no page.
- **Sessions look after themselves.** When a site asks for one, a browser earns it in the background, and later calls reuse it.

Every API you make lands in Studio's API market, ready to run. The 210 shown here were made this way; a new install starts empty.

<p align="center">
  <img src="assets/studio-api.webp" width="100%" alt="Studio's API market: cards of sites with their APIs. The App Store's search is opened, run with another word, and its apps come back as JSON">
</p>

## Automations

Point at the data on a live page, with no code or selectors. Run it on a schedule, see what changed side by side, and get a webhook.

<p align="center">
  <img src="assets/studio-automation.webp" width="100%" alt="A page opened in Studio: its list of quotes is found and marked by itself, then its tags are added with one click, each beside the table read off it">
</p>

<p align="center">
  <img src="assets/studio-changes.webp" width="100%" alt="What changed between two runs of a news list, opened from its runs: before and now side by side, with the changed ranks marked">
</p>

## Quickstart

You need Docker with Compose 5.1.1 or newer, on a host with cgroup v2.

```sh
git clone https://github.com/ltlkong/NullReader.git
cd NullReader
docker compose -f deploy/compose.bundled.yml up -d --wait
```

Open Studio at [http://127.0.0.1:3000](http://127.0.0.1:3000), or call the API:

```sh
curl http://127.0.0.1:8088/v1/scrape \
  -H 'Content-Type: application/json' \
  -d '{"url": "https://example.com", "formats": ["markdown"]}'
```

### Connect your AI

```sh
claude mcp add --transport http nullreader http://127.0.0.1:8088/mcp
```

```sh
codex mcp add nullreader --url http://127.0.0.1:8088/mcp
```

Then ask it:

> Build an API from hn.algolia.com that returns the title, points, author and comments of every story.

## Architecture

<p align="center">
  <img src="assets/architecture.svg" width="100%" alt="AI agents, apps and Studio reach the gateway. The planner picks a route, a light or Chromium scraper gets the page, and the parser converts it. The worker sends webhooks and checks proxies. State is in Valkey, Postgres, etcd and S3.">
</p>

- **Light first.** Most pages need only HTTP or a small renderer. Chromium takes the rest.
- **It learns.** The planner remembers which scraper and exit work for each site, and tries another when one fails.
- **It scales by part.** Planning, scraping and parsing are separate services.

[Architecture in detail](docs/architecture.md) · [API reference](docs/api.md) · [Deployment guide](deploy/README.md)

## Benchmarks

Requests per second on local test pages, the median of three runs. Measured on December 28, 2026, with v0.1.7. The tools' default CPU limits differ: see the [notes](docs/benchmarks.md).

<p align="center">
  <img src="assets/benchmark.svg" width="100%" alt="Requests per second. Small page, 128 at once: NullReader 371, Crawl4AI 43, Firecrawl 13. Large page, 64 at once: NullReader 73, Crawl4AI 5.8, Firecrawl 3.2">
</p>

## Good to know

- **Security.** The gateway and Studio listen on this machine only and have no login. Put authentication and TLS in front before you share them: [security policy](SECURITY.md).
- **Advanced Stealth.** `nr-engine`, a separately distributed closed-source extension for demanding browser workloads.
- **Contributing.** Start with [CONTRIBUTING.md](CONTRIBUTING.md).

## License

[Apache-2.0](LICENSE). Third-party notices and terms are in [licenses](licenses); the [Lightpanda patches](packages/lightpanda-patches) are [AGPL-3.0-only](licenses/AGPL-3.0.txt).
