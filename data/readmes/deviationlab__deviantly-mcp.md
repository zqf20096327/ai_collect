# Deviantly MCP Server

<img src="https://raw.githubusercontent.com/deviationlab/deviantly-mcp/main/assets/logo.png" width="96" alt="Deviantly logo">

[![Official MCP Registry](https://img.shields.io/badge/MCP%20Registry-io.github.deviationlab%2Fdeviantly-blue)](https://registry.modelcontextprotocol.io/v0/servers/io.github.deviationlab%2Fdeviantly/versions/latest)
[![MCP Badge](https://lobehub.com/badge/mcp/deviationlab-deviantly-mcp)](https://lobehub.com/mcp/deviationlab-deviantly-mcp)
[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-deviationlab-deviantly-mcp-febb0936/badge.svg)](https://www.tensorblock.co/mcp/servers/github-deviationlab-deviantly-mcp-febb0936)

**Find products people want before the market gets crowded.**

Official Model Context Protocol (MCP) server for **Deviantly**. Connect your AI assistant to live **TikTok Shop product research**, **dropshipping winning products**, **print-on-demand (POD) trend data**, **niche saturation analysis**, **viral TikTok video hooks**, and **creator analytics**.

This is a hosted remote MCP server (`streamable-http`): nothing to install locally, no API key to copy. This repository holds setup guides, the Official MCP Registry manifest (`server.json`), and agent skills. The server source code is not included.

## Connect

Server URL:

```text
https://mcp.deviantly.ai/connect
```

You need a [Deviantly account](https://app.deviantly.ai). Sign in through your browser when your client asks.

### Claude Code

```bash
claude mcp add --transport http deviantly https://mcp.deviantly.ai/connect
```

### Claude Desktop & Claude.ai

1. Open **Settings** -> **Connectors** -> **Add custom connector**.
2. Enter `https://mcp.deviantly.ai/connect` as the server URL and complete sign-in in your browser.

### VS Code (`.vscode/mcp.json`)

```json
{
  "servers": {
    "deviantly": { "type": "http", "url": "https://mcp.deviantly.ai/connect" }
  }
}
```

### Cursor (`.cursor/mcp.json`)

```json
{
  "mcpServers": {
    "deviantly": { "url": "https://mcp.deviantly.ai/connect" }
  }
}
```

### Windsurf (`~/.codeium/windsurf/mcp_config.json`)

```json
{
  "mcpServers": {
    "deviantly": { "serverUrl": "https://mcp.deviantly.ai/connect" }
  }
}
```

### LobeHub / LobeChat

Install with one click from the [Deviantly page on LobeHub MCP Marketplace](https://lobehub.com/mcp/deviationlab-deviantly-mcp).

## Example Prompts

- Find 5 rising TikTok Shop pet products and compare competing shops.
- Is the LED lamp dropshipping niche too crowded? Give a Go, Differentiate, or Avoid verdict.
- Find Christmas t-shirt and hoodie print-on-demand ideas with strong buyer intent.
- Show top viral TikTok Shop seller videos for posture correctors and break down their hooks.
- Check creator `@handle` followers, average views, and engagement before booking.

## Main Tools

| Tool | What it does |
| --- | --- |
| `deviantly_get_trending_ideas` | Finds rising TikTok Shop, dropshipping, and print-on-demand product ideas |
| `deviantly_get_category_map` | Maps e-commerce categories and sub-niches by opportunity and saturation |
| `deviantly_get_saturation_radar` | Compares niche competition and lifecycle state (`emerging`, `rising`, `peaking`, `saturated`, `evergreen`) |
| `deviantly_search_clusters` | Searches product niches and trend clusters by keyword |
| `deviantly_get_trend_trajectory` | Shows a 30-day sales, view, and momentum trajectory for a product or niche |
| `deviantly_get_trend_spikes` | Detects sudden multi-creator breakout spikes (6–72h window) |
| `deviantly_search_videos` | Searches TikTok seller and product videos by niche or keyword |
| `deviantly_get_trending_feed` | Pulls trending TikTok seller videos across niches |
| `deviantly_get_video_insights` | Shows public views, engagement, and metrics for one video |
| `deviantly_find_similar_videos` | Finds similar high-performing videos for creative and hook research |
| `deviantly_get_author_insights` | Reviews a TikTok creator's followers, average views, engagement, and top videos |
| `whoami` | Shows the connected Deviantly account profile |
| `submit_feedback` | Sends feedback to Deviantly |

All of these only read data, except `submit_feedback`. The server may offer more tools; your client shows the full list.

## Agent Skills

The [`skills`](skills) folder includes ready-made research playbooks for AI agents that support skills:

| Skill | Use case |
| --- | --- |
| [`dropship-trend-radar`](skills/dropship-trend-radar/SKILL.md) | Discover and validate rising TikTok Shop and dropshipping products with breakout spike and saturation checks |
| [`pod-winner-research`](skills/pod-winner-research/SKILL.md) | Research print-on-demand (POD) ideas for t-shirts, hoodies, mugs, tumblers, and more with buyer-intent proof |
| [`niche-check`](skills/niche-check/SKILL.md) | Evaluate whether a TikTok Shop, dropshipping, or POD niche is worth entering (`Go`, `Differentiate`, or `Avoid`) |
| [`viral-video-hooks`](skills/viral-video-hooks/SKILL.md) | Analyze viral TikTok seller videos, extract hooks and ad angles, and draft original scripts |
| [`creator-check`](skills/creator-check/SKILL.md) | Vet TikTok creators and affiliates by followers, average views, engagement, and top videos |
| [`deviantly-metrics`](skills/deviantly-metrics/SKILL.md) | Reference guide for reading `opportunity_score`, `buy_intent_pct`, `saturation_pct`, `growth_pct`, and lifecycle `state` |

## Good to Know

- Sales and revenue figures are estimates. No score guarantees sales.
- Product data focuses on TikTok Shop in the US.
- Requests may use Deviantly credits. Limits depend on your plan.
- Queries go to `https://mcp.deviantly.ai`. Your AI model also sees the results.

[Website](https://deviantly.ai) | [App](https://app.deviantly.ai) | [Privacy](https://deviantly.ai/privacy) | [Terms](https://deviantly.ai/terms) | [Contact](https://deviantly.ai/contact)

## License

The files in this repository use the [MIT License](LICENSE). It does not cover the hosted service or its data.
