# Scavio MCP Server

![GitHub Repo stars](https://img.shields.io/github/stars/scavio-ai/scavio-mcp?style=social)
![License](https://img.shields.io/github/license/scavio-ai/scavio-mcp)

[Scavio](https://scavio.dev?utm_source=npm-mcp&utm_medium=package&utm_campaign=readme) is a unified [Web Search API](https://scavio.dev/docs/search-api?utm_source=npm-mcp&utm_medium=package&utm_campaign=readme) and MCP server that gives AI agents web search, page extraction, and structured data from e-commerce, social, travel, jobs, real-estate, app-store, ad-library and company-filing sources. 2276 tools across 317 platforms plus Extract, Company Enrich, map, crawl and batch, one API key.

**The 22 platforms added in 0.13.0 are opt-in.** Registering all 2276 tools puts ~5205KB of tool definitions — over a million tokens — into every session before you type anything. So the default is the platform set 0.12.x already had, plus Extract, Batch and Company Enrich: 146 tools, 119KB. Upgrading never removes a tool you were using. Everything else is one env var away: see [Choosing which tools load](#choosing-which-tools-load).

## Remote MCP Server

Connect directly to Scavio's remote MCP server without any local installation:

```
https://mcp.scavio.dev/mcp
```

Two ways to authenticate:

- **Sign in with OAuth, no key to copy.** Claude Desktop, claude.ai and Claude Code sign in to your Scavio account through the server. In Claude Desktop or claude.ai: Settings > Connectors > Add custom connector, name it Scavio, paste the URL, then Connect and Authorize. In Claude Code: `claude mcp add --transport http scavio https://mcp.scavio.dev/mcp`, then run `/mcp` and choose Authenticate.
- **API key.** Pass it in the `x-api-key` header. Get your key at [scavio.dev](https://scavio.dev?utm_source=npm-mcp&utm_medium=package&utm_campaign=readme).

---

## Run Locally (npx)

Prefer to run the server on your own machine? Use `npx` with no clone or build. The server runs over stdio and only needs your `SCAVIO_API_KEY`.

### Claude Code

```bash
claude mcp add scavio -e SCAVIO_API_KEY=YOUR_SCAVIO_API_KEY -- npx -y @scavio/mcp-server
```

### Any MCP-Compatible Client (Claude Desktop, Cursor, Windsurf, VS Code, etc.)

```json
{
  "mcpServers": {
    "scavio": {
      "command": "npx",
      "args": ["-y", "@scavio/mcp-server"],
      "env": {
        "SCAVIO_API_KEY": "YOUR_SCAVIO_API_KEY"
      }
    }
  }
}
```

Requires Node.js 20+. Get your API key at [scavio.dev](https://scavio.dev?utm_source=npm-mcp&utm_medium=package&utm_campaign=readme).

---

## Install

### Claude Code

Sign in with OAuth, then run `/mcp` inside Claude Code and choose Authenticate:

```bash
claude mcp add --transport http scavio https://mcp.scavio.dev/mcp
```

Or pass an API key:

```bash
claude mcp add --transport http scavio https://mcp.scavio.dev/mcp --header "x-api-key: YOUR_SCAVIO_API_KEY"
```

### Claude Desktop

No API key needed: Settings > Connectors > Add custom connector, name it Scavio, paste `https://mcp.scavio.dev/mcp`, then Connect and sign in to your Scavio account. The same steps work on claude.ai.

Or run the server locally. Add to `claude_desktop_config.json` (`~/Library/Application Support/Claude/claude_desktop_config.json` on macOS, `%APPDATA%\Claude\claude_desktop_config.json` on Windows):

```json
{
  "mcpServers": {
    "scavio": {
      "command": "npx",
      "args": ["-y", "@scavio/mcp-server"],
      "env": {
        "SCAVIO_API_KEY": "YOUR_SCAVIO_API_KEY"
      }
    }
  }
}
```

Requires Node.js 20+. Restart Claude Desktop after saving.

### Cursor

[![Install MCP Server](https://cursor.com/deeplink/mcp-install-dark.svg)](https://cursor.com/en/install-mcp?name=scavio&config=eyJ1cmwiOiJodHRwczovL21jcC5zY2F2aW8uZGV2L21jcCIsImhlYWRlcnMiOnsieC1hcGkta2V5IjoiWU9VUl9TQ0FWSU9fQVBJX0tFWSJ9fQ%3D%3D)

Or add to `.cursor/mcp.json` in your project root or `~/.cursor/mcp.json` for global:

```json
{
  "mcpServers": {
    "scavio": {
      "type": "http",
      "url": "https://mcp.scavio.dev/mcp",
      "headers": {
        "x-api-key": "YOUR_SCAVIO_API_KEY"
      }
    }
  }
}
```

### Windsurf

Add to `~/.codeium/windsurf/mcp_config.json`:

```json
{
  "mcpServers": {
    "scavio": {
      "type": "http",
      "url": "https://mcp.scavio.dev/mcp",
      "headers": {
        "x-api-key": "YOUR_SCAVIO_API_KEY"
      }
    }
  }
}
```

### VS Code

Create `.vscode/mcp.json` in your project root:

```json
{
  "servers": {
    "scavio": {
      "type": "http",
      "url": "https://mcp.scavio.dev/mcp",
      "headers": {
        "x-api-key": "YOUR_SCAVIO_API_KEY"
      }
    }
  }
}
```

### ChatGPT

1. Go to [ChatGPT](https://chatgpt.com) > **Settings** > **Apps & Connectors**
2. Click **Add custom connector**
3. Enter the MCP server URL: `https://mcp.scavio.dev/mcp`
4. Configure authentication with your API key

### Cline

Add to `cline_mcp_settings.json` (open via Cline sidebar > MCP Servers > Configure):

```json
{
  "mcpServers": {
    "scavio": {
      "type": "http",
      "url": "https://mcp.scavio.dev/mcp",
      "headers": {
        "x-api-key": "YOUR_SCAVIO_API_KEY"
      }
    }
  }
}
```

### Zed

Add to settings (`Cmd+,`):

```json
{
  "assistant": {
    "mcp_servers": {
      "scavio": {
        "type": "http",
        "url": "https://mcp.scavio.dev/mcp",
        "headers": {
          "x-api-key": "YOUR_SCAVIO_API_KEY"
        }
      }
    }
  }
}
```

### Any MCP-Compatible Client

```json
{
  "type": "http",
  "url": "https://mcp.scavio.dev/mcp",
  "headers": {
    "x-api-key": "YOUR_SCAVIO_API_KEY"
  }
}
```

---

## Choosing which tools load

Scavio exposes 2276 tools. Loading all of them costs ~5205KB of `tools/list` —
over a million tokens of context in every session before the user has said anything,
and more tools than some clients will accept at all. So the server registers a
curated subset by default and lets you pick the rest. The sizes below are
measured, not estimated: `npm run toolslist` reproduces them.

`SCAVIO_PLATFORMS` is a comma-separated allowlist of platform keys:

| Value | Registers |
|-------|-----------|
| *(unset)* or `default` | Every platform 0.12.x had, plus `extract` and `company` — **146 tools, 119KB** |
| `all` | every platform — **2276 tools, ~5205KB** |
| `extract,sec,g2` | just those platforms — 18 tools, 21KB |
| `default,zillow,metaads` | the default set plus two more — 149 tools, 122KB |
| `default,chatgpt,gemini` | the default set plus ChatGPT and Gemini — 145 tools, 117KB |
| `none` | no platform tools, only `get_usage` |

Keys are matched case- and punctuation-insensitively, so `meta-ads`, `metaads`
and `META_ADS` are the same thing, `twitter` resolves to `x` and `1688` to
`alibaba1688`. An unknown key
is logged to stderr and skipped rather than failing the server.

`get_usage` always registers — it is free, and it is what every install guide
tells you to call to check the server works.

**Platform keys:** `extract`, `company`, `google`, `chatgpt`, `gemini`, `youtube`, `tiktok`, `instagram`,
`reddit`, `x`, `linkedin`, `threads`, `kuaishou`, `amazon`, `walmart`, `ebay`,
`target`, `homedepot`, `costco`, `heb`, `kroger`, `publix`, `ikea`, `wayfair`, `ashley`, `maisonsdumonde`, `williamssonoma`, `bedbathbeyond`, `decathlon`, `specs`, `lowes`, `acehardware`, `tractorsupply`, `michaels`, `nike`, `staples`, `samsclub`, `bjs`, `canadiantire`, `sportchek`, `marks`, `rona`, `dollargeneral`, `dollartree`, `discounttire`, `vevor`, `nellis`, `estatesales`, `bringatrailer`, `sephora`, `ulta`, `dermstore`, `bathandbodyworks`, `spacenk`, `lookfantastic`, `cultbeauty`, `yesstyle`, `notino`, `douglas`, `boots`, `aldi`, `instacart`, `pcexpress`, `microcenter`, `walgreens`, `cvs`, `wholefoods`, `harborfreight`, `autozone`, `oreilly`, `rockauto`, `carscom`, `autotrader`, `cargurus`, `carmax`, `carvana`, `truecar`, `edmunds`, `kbb`, `petsmart`, `petco`, `iherb`, `chewy`, `menards`, `nordstrom`, `nordstromrack`, `bestbuy`, `newegg`, `tcgplayer`, `nintendo`, `hm`, `zara`, `uniqlo`, `asos`, `fashionnova`, `gap`, `zappos`, `vinted`, `mercari`, `depop`, `poshmark`, `offerup`, `thredup`, `macys`, `saks`, `kohls`, `jcpenney`, `dicks`, `footlocker`, `fanatics`, `academy`, `rei`, `qvc`, `barnesandnoble`, `thriftbooks`, `belk`, `abercrombie`, `llbean`, `sweetwater`, `argos`, `mediaexpert`, `action`, `hema`, `carrefour`, `allegro`, `bolcom`, `olx`, `trendyol`, `mercadolibre`, `kabum`, `magalu`, `casasbahia`, `buscape`, `rdsaude`, `reclameaqui`, `leroymerlin`, `natura`, `boticario`, `centauro`, `enjoei`, `atacadao`, `carrefourbr`, `terabyte`, `cobasi`, `netshoes`, `estantevirtual`, `cea`, `renner`, `pichau`, `dafiti`, `riachuelo`, `petz`, `globalindustrial`, `msc`, `zoro`, `bstock`, `mcmaster`, `sallybeauty`, `liquidation`, `ferguson`, `supplyhouse`, `digikey`, `mouser`, `rscomponents`, `meijer`, `aliexpress`, `metro`, `ankorstore`, `veepee`, `alibaba`, `alibaba1688`, `mercato`, `coles`, `woolworths`, `bunnings`, `tesco`, `sainsburys`, `asda`, `marktplaats`, `cdiscount`, `otto`, `mediamarkt`, `fnac`, `darty`, `currys`, `pccomponentes`, `albertheijn`, `jumbo`, `jbhifi`, `elcorteingles`, `bigw`, `goat`, `stockx`, `ssense`, `vestiaire`, `ebid`, `bonanza`, `discogs`, `whatnot`, `grailed`, `curtsy`, `reverb`, `shopify`, `hottopic`, `spencers`, `partycity`, `fivebelow`, `familydollar`, `officedepot`, `quill`, `tjmaxx`, `albertsons`, `skatewarehouse`, `booksamillion`, `disneystore`, `buildabear`, `hallmark`, `entertainmentearth`, `journeys`, `pacsun`, `rackroomshoes`, `scheels`, `farmandfleet`, `tackledirect`, `adidas`, `coach`, `crocs`, `onrunning`, `underarmour`, `rakuten`, `tiktok-shop`, `booking`, `airbnb`, `vrbo`, `expedia`, `harleydavidson`, `yeti`, `sharkninja`, `titleist`, `taylormade`, `stoneisland`, `louisvuitton`, `supreme`, `hersheys`, `asics`, `pokemoncenter`, `subito`, `wallapop`, `victoriassecret`, `microsoftstore`, `playstationdirect`, `bhphoto`, `adorama`, `dyson`, `lenovo`, `msi`, `overclockers`, `michaelkors`, `jellycat`, `americaneagle`, `scan`, `lg`, `lululemon`, `woot`, `ugg`, `revolve`, `asus`, `dell`, `corsair`, `canadacomputers`, `ubiquiti`, `sparkfun`, `pishop`, `hpstore`, `verizon`, `canon`, `brother`, `antonline`, `canakit`, `samsung`, `razer`, `onbuy`, `waterstones`, `theworks`, `vidaxl`, `hmv`, `costway`, `overstock`,
`tripadvisor`, `yelp`, `zillow`, `redfin`, `realtor`, `rightmove`, `rentcom`, `trulia`, `streeteasy`, `rentcafe`, `movoto`, `hotpads`, `apartmentlist`, `compass`, `affordablehousing`, `lennar`, `extraspace`, `publicstorage`, `uhaul`, `indeed`, `glassdoor`,
`appstore`, `googleplay`, `g2`, `capterra`, `trustpilot`, `goodreads`, `googleads`, `metaads`, `sec`, `companieshouse`

### Local (stdio)

```json
{
  "mcpServers": {
    "scavio": {
      "command": "npx",
      "args": ["-y", "@scavio/mcp-server"],
      "env": {
        "SCAVIO_API_KEY": "YOUR_SCAVIO_API_KEY",
        "SCAVIO_PLATFORMS": "extract,google,zillow,redfin"
      }
    }
  }
}
```

### Remote (HTTP)

The hosted server has no env var to read, so pass the allowlist per connection —
either as a header or as a query parameter:

```json
{
  "scavio": {
    "type": "http",
    "url": "https://mcp.scavio.dev/mcp",
    "headers": {
      "x-api-key": "YOUR_SCAVIO_API_KEY",
      "x-scavio-platforms": "extract,google,sec,companieshouse"
    }
  }
}
```

```
https://mcp.scavio.dev/mcp?platforms=all
```

### Upgrading from 0.12.x

Nothing to do. The default set is exactly the 10 platforms 0.12.x registered,
plus Extract — every tool you were using still loads. Those platforms keep gaining
tools (Walmart grew from 2 to 7; TikTok, YouTube, Reddit and X gained 19 in 0.20.0;
Extract gained map, crawl and batch in 0.21.0; Instagram gained 8 in 0.22.0; Google gained google_custom_search in 0.23.0; company_enrich joined the default in 0.50.0), which is why the default count is now 143.

The 22 platforms added in 0.13.0 are opt-in. Add them additively:

```
SCAVIO_PLATFORMS=default,zillow,redfin,sec
```

One breaking fix worth knowing: `search_walmart` previously sent
`fulfillment_speed: "anytime"` on every call, which the API rejects. The
parameter is now `today` or `tomorrow` with no default.

---

## Available Tools

Every tool costs 1 credit per call unless its section says otherwise. Several
platforms price per endpoint (YouTube, Instagram, LinkedIn, Kuaishou) or per
request body (Extract, Threads, Walmart); `get_amazon_options` and `get_usage`
are free.

### [Extract](https://scavio.dev/docs/extract?utm_source=npm-mcp&utm_medium=package&utm_campaign=readme)

| Tool | Description |
|------|-------------|
| `extract_url` | Read any web page and return it as clean Markdown, plain text, or raw HTML |
| `map_website` | List a site's page URLs from its sitemaps and start page, path-filtered, with `lastmod` when known |
| `crawl_website` | Crawl a site from one URL and extract every same-site page; waits up to `wait_seconds` and returns results, or the job id |
| `get_crawl_status` | A crawl's status, page counts, credits used and page results, paged by cursor; can wait for completion |
| `cancel_crawl` | Stop a running crawl; nothing more is billed, results so far stay readable |
| `batch_extract` | Extract a list of URLs in one job, results in input order; waits up to `wait_seconds` |
| `get_batch_status` | A batch's status and results, paged by cursor; can wait for completion |
| `cancel_batch` | Stop a running batch |

Extract is tier-priced by the `mode` parameter, not flat: `normal` (the default)
and `advanced` (renders JavaScript) cost 1 credit, `ultra` (for the hardest pages)
costs 2. Start at `normal` and escalate only when the
content comes back empty or blocked. You are billed only on a successful
extraction — a dead link, a bot wall or a timeout costs nothing. There is no
pagination: the whole page comes back in one call.

**Map, crawl and batch** (new in 0.21.0) are the multi-page operations:

- **Pricing.** `map_website` costs 1 credit. Crawl and batch bill per
  *successful* page at Extract's price for the tier (normal 1, advanced 1,
  ultra 2); failed and skipped pages are free, and status and cancel calls are
  free. Credits are taken page by page, and a job stops cleanly with
  `stopped_reason: "insufficient_credits"` if the balance runs out.
- **Plan limits** (max pages per crawl / active jobs / URLs per batch): Free
  10 / 1 / 10, PAYG 100 / 1 / 50, Project 500 / 2 / 100, Bootstrap 2,000 / 3 / 500,
  Startup 5,000 / 5 / 1,000, Growth 10,000 / 10 / 1,000. Starting a job past the
  active-job limit returns a 429 that names the running jobs.
- **Behaviour.** Robots.txt is always obeyed for map and crawl. A crawl stays on
  the start URL's site (subdomains optional) and visits pages under the start
  path first. Results are kept for 3 days; a job runs for at most 6 hours.
- **Built for tool-call time limits.** MCP clients usually cancel a tool call
  after about 60 seconds, so a crawl is a job, not one long call.
  `crawl_website` / `batch_extract` start the job and wait up to `wait_seconds`
  (default 30, max 50): a small job comes back finished with its first page of
  results; a large one returns the job id (and `webhook_secret`, shown only
  once, if you set `webhook_url`). `get_crawl_status` / `get_batch_status` take
  the same `wait_seconds` to long-poll, and `cursor` to page.
- **Output stays small.** Status calls return 10 results per call by default
  (`limit` up to 100) and clip each page's content to `max_content_chars`
  (default 4,000); clipped pages carry `content_clipped: true` next to the full
  `content_length`. `map_website` asks for 200 links when you set no `limit`
  (the API default is 1,000). Every response that has more to read carries a
  `_hint` naming the exact next call. Repeat a start call with the same
  `idempotency_key` and you get the original job back instead of a second one.

### [Batch API](https://scavio.dev/docs/batch?utm_source=npm-mcp&utm_medium=package&utm_campaign=readme)

Run many calls to any data endpoint as one background job instead of calling a tool in a loop: a list of requests, a matrix (every product at every store), or both. Each item costs what the single call costs; failed and skipped items, polling and cancel are free. In the default set.

| Tool | Description |
|------|-------------|
| `create_api_batch` | Start a batch (`requests` and/or `matrix`); waits up to `wait_seconds` and returns the first results, else the batch id |
| `get_api_batch` | Live progress and items in input order with each endpoint's response, paged by cursor; can wait |
| `cancel_api_batch` | Stop a batch; unstarted items are skipped free |

Each item's response is clipped to `max_response_chars` (default 4,000) so a page of a large batch stays small. Items per batch: Free 25, PAYG 2,000, Hobby 1,000, Project 2,000, Bootstrap 5,000, Startup and above 10,000.

### [Company Enrich](https://scavio.dev/docs/company-enrich?utm_source=npm-mcp&utm_medium=package&utm_campaign=readme)

| Tool | Description |
|------|-------------|
| `company_enrich` | A company's published emails, phone numbers, social profiles and contact page, plus the owner or founder's name and title with the page that names them, from its website or a Google Maps `place_id` |

Platform key `company`, in the default set. The step after `google_maps_search`:
pass each local result's `place_id` and get the business's contact details, a
lead list from a Maps search in two calls. Provide `url` (the company's own
site; a social profile is a 400) or `place_id` (the listing is looked up first,
then its website is read).

Returns `data.company` (`name`, `website`, `domain`, `emails[]`, `phones[]`,
`socials` keyed by network, `contact_page`, `address`, `place_id`),
`data.owner` (`name`, `title`, `source_url`, `email`, `email_status`) or null
when no page names one. An owner is only returned when
the cited page names them; `email_status` is `published` when an address on the
site matches the owner's name, otherwise `not_found`.

10 credits from a `url`, 20 from a `place_id` (1 when the listing has no
readable website); a site that cannot be reached is free. Each call reads
several pages live, so it takes 10-45 seconds; a `place_id` call can pass 60
seconds, so raise the client's tool-call timeout if it cancels at 60.

### [Google Search API](https://scavio.dev/docs/search-api?utm_source=npm-mcp&utm_medium=package&utm_campaign=readme)

| Tool | Description |
|------|-------------|
| `search_google` | Web search (v2) with organic results, ads, and AI Overview; `web_only` + `location` for organic rankings as seen from a city (local rank tracking) |
| `google_custom_search` | Google results in the Custom Search JSON API format (`items[]`, `searchInformation`, `queries.nextPage`) for code ported from CSE |
| `google_ai_mode` | AI Mode conversational answer with cited sources |
| `google_maps_search` | Search Google Maps for local businesses |
| `google_maps_place` | Place details: address, phone, hours, rating |
| `google_maps_reviews` | Reviews for a place with pagination |
| `google_shopping` | Product listings with price, store, and rating |
| `google_shopping_product` | Product detail and sellers |
| `google_shopping_stores` | More sellers for a product (pagination) |
| `google_flights` | Flight itineraries with prices and stops |
| `google_hotels` | Hotel search with prices and ratings |
| `google_hotels_detail` | Hotel property details |
| `google_news` | News results by query, topic, story, or publication |
| `google_trends` | Interest-over-time and related queries |
| `google_trending` | Trending searches |

### [ChatGPT and Gemini](https://scavio.dev/docs/chatgpt-api?utm_source=npm-mcp&utm_medium=package&utm_campaign=readme)

| Tool | Description |
|------|-------------|
| `chatgpt_prompt` | Ask ChatGPT a prompt: the full Markdown answer, every cited page (title, publisher, date), the web searches it ran and the products it recommended |
| `gemini_prompt` | Ask Google Gemini a prompt: the full Markdown answer, the URLs it cites and the products it recommended |

For AI visibility and brand monitoring: ask what a buyer would ask ("best CRM for small
agencies") and see whether a brand is recommended, which competitors are, and which pages
the answer cites. Both tools return the same shape (`answer.markdown`, `sources[]`,
`search_queries[]`, `shopping[]`), so comparing assistants needs one parser. Every call is a
fresh answer and takes 10-40 seconds. ChatGPT costs 2 credits and Gemini 5 credits per answered
prompt; failed prompts are free.
Opt-in: add `chatgpt` and `gemini` to `SCAVIO_PLATFORMS` (e.g. `default,chatgpt,gemini`).
Docs: [ChatGPT](https://scavio.dev/docs/chatgpt-api?utm_source=npm-mcp&utm_medium=package&utm_campaign=readme),
[Gemini](https://scavio.dev/docs/gemini-api?utm_source=npm-mcp&utm_medium=package&utm_campaign=readme).

### [YouTube Data API](https://scavio.dev/docs/youtube-api?utm_source=npm-mcp&utm_medium=package&utm_campaign=readme)

| Tool | Description |
|------|-------------|
| `search_youtube` | Search videos, channels, and playlists |
| `search_youtube_shorts` | Search short-form videos |
| `youtube_search_suggestions` | Get search autocomplete suggestions |
| `get_youtube_video` | Get full video details, chapters, and captions |
| `get_youtube_metadata` | Deprecated alias of `get_youtube_video` |
| `get_youtube_comments` | Get comments on a video with pagination |
| `get_youtube_comment_replies` | Get replies to a specific comment |
| `get_youtube_transcript` | Get a video transcript as plain text or SRT |
| `get_youtube_related` | Get videos related to a video |
| `search_youtube_channels` | Search channels by keyword |
| `get_youtube_channel` | Get channel profile by ID, handle, or URL |
| `get_youtube_channel_videos` | List a channel's videos |
| `get_youtube_channel_shorts` | List a channel's Shorts |
| `get_youtube_channel_community` | List a channel's community posts |
| `resolve_youtube_channel` | Resolve a handle or URL to a channel ID |
| `get_youtube_streams` | Get direct media stream URLs for a video |
| `get_youtube_community_post` | Get one community post: text, author, likes, images, comments cursor |
| `get_youtube_community_post_comments` | Get comments on a community post with pagination |

Credit cost varies: `get_youtube_transcript` costs 5, `get_youtube_streams` 3,
`search_youtube` and `search_youtube_shorts` 2, and every other YouTube tool 1.
`get_youtube_related` accepts a cursor but never returns one, so treat it as a
single page.

### [Amazon Product API](https://scavio.dev/docs/amazon-api?utm_source=npm-mcp&utm_medium=package&utm_campaign=readme)

| Tool | Description |
|------|-------------|
| `search_amazon` | Search product listings across 22 marketplaces (no sort option; optional price range) |
| `get_amazon_product` | Get full product details by ASIN |
| `get_amazon_offers` | List every seller offering an ASIN, with buy-box winner; filter to Amazon itself, one seller or a price range |
| `get_amazon_options` | List the supported marketplaces and their country codes (free) |

### [Walmart API](https://scavio.dev/docs/walmart-api?utm_source=npm-mcp&utm_medium=package&utm_campaign=readme)

| Tool | Description |
|------|-------------|
| `search_walmart` | Search product listings with price, delivery and sold-by-Walmart filters |
| `get_walmart_product` | Get full product details by product ID |
| `get_walmart_reviews` | Customer reviews with ratings, text, author, date and the rating breakdown |
| `get_walmart_category` | Products within a category, same product shape as search; `sold_by_walmart` drops marketplace sellers |
| `get_walmart_offers` | The buy-box offer for a product: price, seller, condition, buy-box flag |
| `get_walmart_seller` | Marketplace seller storefront: name, rating, Pro Seller badge, business details |
| `get_walmart_seller_products` | A seller's catalogue; `total_count` is the real size |
| `get_walmart_stores` | Stores near a US ZIP or Canadian postal code, nearest first, with `store_id`, address, distance and hours |

Walmart is priced by the request body, not at a flat rate: `com` (US, default)
and `ca` cost 1 credit, `com.mx` costs 2. Only `search_walmart` and
`get_walmart_category` accept every `domain`.

Store targeting: pass `delivery_zip` and `store_id` together on `search_walmart`
or `get_walmart_product` to get one store's assortment and availability. Take the
`store_id` from `get_walmart_stores` on the same domain (walmart.com or
walmart.ca). A store-targeted call costs 2 credits, takes 10-60 seconds, and
echoes the store it used in `data.location`. `get_walmart_product` accepts
`domain: "ca"` only together with a store pair.

Two shapes to plan for. `get_walmart_offers` returns the buy-box winner only —
Walmart server-renders just that one offer, so expect a single row even when
`total_offer_count` is higher. And `get_walmart_seller_products` is capped at
roughly the first 40 items with no page or cursor parameter; read `total_count`
to know you are looking at a slice. Both seller tools need the NUMERIC
`seller_catalog_id` from a product, search or offers response — the GUID-form
`seller_id` in those same responses 404s.

### [TikTok API](https://scavio.dev/docs/tiktok-api?utm_source=npm-mcp&utm_medium=package&utm_campaign=readme)

| Tool | Description |
|------|-------------|
| `get_tiktok_profile` | Get user profile (bio, follower/following counts, likes) |
| `get_tiktok_user_posts` | List a user's videos with stats |
| `get_tiktok_video` | Get detailed info for a single video |
| `get_tiktok_video_comments` | Get comments on a video |
| `get_tiktok_comment_replies` | Get replies to a specific comment |
| `search_tiktok_videos` | Search videos by keyword |
| `search_tiktok_users` | Search users by keyword |
| `get_tiktok_hashtag` | Get hashtag details and stats |
| `get_tiktok_hashtag_videos` | List videos for a hashtag |
| `get_tiktok_user_followers` | Get a user's follower list |
| `get_tiktok_user_followings` | Get a user's following list |
| `get_tiktok_trending_searches` | Search terms trending now (about 90, no region filter) |
| `get_tiktok_trending_videos` | A sample of trending videos (about 6 per call) |
| `get_tiktok_search_suggestions` | Search autocomplete suggestions for a keyword |
| `get_tiktok_music` | Get a sound: artist, album, duration, videos using it, chart rank |
| `get_tiktok_music_videos` | List videos that use a sound (about 14 per page) |
| `search_tiktok_music` | Search sounds by keyword |
| `get_tiktok_music_chart` | Top 50 or Viral 50 sound chart (global) |
| `get_tiktok_user_similar` | Creators similar to a user (about 30 per page) |
| `get_tiktok_user_playlists` | List a user's playlists (series) |
| `get_tiktok_playlist_videos` | List the videos in a playlist |
| `get_tiktok_user_live` | Is a user live now: room status, title, viewers |
| `get_tiktok_user_region` | The region an account is registered in, plus sec_user_id |

Every TikTok tool costs 1 credit. The trending, sound, playlist, similar-creator, live
and region tools return TikTok's own payload shape, trimmed for context: large numeric
ids can lose precision as JSON numbers, so use the string forms (`id_str`, `sec_uid`,
`sec_user_id`). `get_tiktok_trending_videos` returns about 6 videos per call whatever
`count` says, and `get_tiktok_music_videos` ignores `count` (about 14 per page). Search
suggestions can be empty for long-tail keywords and still bill. An unknown username is
a billed 404 on `get_tiktok_user_live` and an unbilled 404 on `get_tiktok_user_region`.

### [Instagram API](https://scavio.dev/docs/instagram-api?utm_source=npm-mcp&utm_medium=package&utm_campaign=readme)

| Tool | Description |
|------|-------------|
| `get_instagram_profile` | Get user profile (bio, follower/following/post counts) |
| `get_instagram_user_posts` | List a user's posts with pagination |
| `get_instagram_user_reels` | List a user's Reels with pagination |
| `get_instagram_user_tagged` | List posts a user is tagged in |
| `get_instagram_user_stories` | Get a user's active stories |
| `get_instagram_post` | Get a single post by url, media_id, or shortcode |
| `get_instagram_post_comments` | Get comments on a post |
| `get_instagram_comment_replies` | Get replies to a specific comment |
| `search_instagram_users` | Search users by keyword |
| `search_instagram_hashtags` | Search hashtags by keyword |
| `get_instagram_user_followers` | Get a user's follower list |
| `get_instagram_user_followings` | Get a user's following list |
| `get_instagram_user_highlights` | List a user's story highlights (id, title, cover, item count) |
| `get_instagram_highlight_stories` | Get every story in one highlight, with media URLs |
| `search_instagram_reels` | Search Reels by keyword with pagination |
| `search_instagram_music` | Search audio tracks by song or artist |
| `get_instagram_music_posts` | List the Reels that use an audio track, plus its total reel count |
| `search_instagram_locations` | Search places by name (id, address, coordinates) |
| `get_instagram_user_similar` | Get accounts similar to a creator |
| `get_instagram_post_likers` | Get accounts that liked a post, plus its total like count |

Instagram is priced per endpoint: `get_instagram_profile`, `get_instagram_user_reels`,
`get_instagram_user_tagged` and `get_instagram_music_posts` cost 1 credit (reels and
tagged cost 2 the first time a username is looked up), and the other tools cost 2.
`search_instagram_users` and `search_instagram_hashtags` cost 8 when you pass a
`cursor` for the next page. Any request can cost up to 10 when it needs extra work;
`credits_used` in the response is always the exact charge.

### [Reddit API](https://scavio.dev/docs/reddit-api?utm_source=npm-mcp&utm_medium=package&utm_campaign=readme)

| Tool | Description |
|------|-------------|
| `search_reddit` | Search Reddit posts by query, relevance order, cursor pagination |
| `get_reddit_post` | Get a single post by URL or id (no comments; see below) |
| `get_reddit_search_suggestions` | Get search autocomplete suggestions |
| `get_reddit_post_comments` | Get a post's top-level comments with pagination |
| `get_reddit_comment_replies` | Get replies to a specific comment |
| `get_reddit_subreddit` | Get subreddit metadata and subscriber count |
| `get_reddit_subreddit_posts` | List a subreddit's post feed |
| `get_reddit_user` | Get a redditor's profile |
| `get_reddit_user_posts` | List a redditor's submitted posts |
| `get_reddit_user_comments` | List a redditor's comments |
| `get_reddit_popular` | Get the site-wide popular feed |
| `get_reddit_trending` | Get current trending search queries |
| `search_reddit_comments` | Search comments by keyword, with the post and subreddit each was left on |
| `search_reddit_subreddits` | Find subreddits by keyword, with subscriber counts |

Every Reddit tool costs 1 credit. Two things to know: `search_reddit` takes a query
and a cursor only - there is no sort or post-type filter, results come back in
relevance order (`search_reddit_comments` does sort: relevance, hot, top or new) - and `get_reddit_post` returns a flat post object with no comments,
so call `get_reddit_post_comments` with the post id for those. Reddit is the slowest
platform here, typically 5-15 seconds per call.

### [X API](https://scavio.dev/docs/x-search?utm_source=npm-mcp&utm_medium=package&utm_campaign=readme)

| Tool | Description |
|------|-------------|
| `search_x` | Search tweets and people by keyword |
| `get_tweet` | Get full details for a single tweet |
| `get_tweet_comments` | Get replies to a tweet (ranked or chronological) |
| `get_tweet_retweeters` | List users who retweeted a tweet |
| `get_x_user` | Get a user's profile by handle |
| `get_x_user_tweets` | List a user's tweets |
| `get_x_user_replies` | List a user's tweets and replies |
| `get_x_user_media` | List a user's media tweets |
| `get_x_user_followers` | List a user's followers |
| `get_x_user_followings` | List accounts a user follows |
| `get_x_trending` | Get trending topics for a country |
| `search_x_communities` | Find X Communities by keyword, with member counts |
| `get_x_community` | Get a Community's description, member count, topic and rules |
| `get_x_community_tweets` | List a Community's posts by relevance or recency |

`get_x_user_tweets`, `get_x_user_replies` and `get_x_user_media` return a
`next_cursor` but no `has_more`, so page until the cursor is absent or the timeline
comes back empty.

### [LinkedIn API](https://scavio.dev/docs/linkedin-person?utm_source=npm-mcp&utm_medium=package&utm_campaign=readme)

| Tool | Description |
|------|-------------|
| `get_linkedin_person` | Get a member's full profile, experience and education |
| `get_linkedin_person_about` | Get a member's about/overview sections |
| `get_linkedin_person_posts` | List a member's recent posts (up to 50) |
| `get_linkedin_company` | Get a company's profile, locations and related companies |
| `get_linkedin_company_posts` | List a company's recent posts (up to 50) |
| `search_linkedin_jobs` | Search for jobs by keyword and location |
| `get_linkedin_job` | Get full details for a job listing |
| `get_linkedin_post` | Get full details for a single post |
| `get_linkedin_post_comments` | Get comments on a post, 10 per page |

All take a vanity handle, slug or id, or a full LinkedIn URL. Credit cost varies:
`get_linkedin_person`, `get_linkedin_person_about`, `get_linkedin_company` and
`get_linkedin_post` cost 1; `get_linkedin_person_posts`,
`get_linkedin_company_posts`, `search_linkedin_jobs` and
`get_linkedin_post_comments` cost 10 per page; `get_linkedin_job` costs 30.

Member contact info, the company employee directory, per-company job listings,
people search and post search are no longer available, so those five tools were
removed. `get_linkedin_company` still returns a
small sample of featured employees, and `search_linkedin_jobs` with a company
name substitutes for per-company listings.

### [TikTok Shop API](https://scavio.dev/docs/tiktok-shop-search?utm_source=npm-mcp&utm_medium=package&utm_campaign=readme)

| Tool | Description |
|------|-------------|
| `search_tiktok_shop` | Search TikTok Shop products by keyword (US catalog, exact prices) |
| `get_tiktok_shop_search_suggestions` | Keyword autocomplete for a partial query, 8 regions |
| `get_tiktok_shop_product` | Full product detail (no price; ~44% of search IDs resolve) |
| `get_tiktok_shop_product_reviews` | Paginated product reviews, up to 200 per call |
| `get_tiktok_shop_categories` | The global category tree (28 top-level, 240 nodes) |
| `get_tiktok_shop_category_products` | List products under a category ID, with exact prices |
| `get_tiktok_shop_shop_products` | List a seller's catalog, 30 per page, with exact prices |
| `resolve_tiktok_shop_url` | Resolve a TikTok Shop URL or share link to a product/shop ID |

Two things to know: `get_tiktok_shop_product` does not return a price (TikTok masks it on the
product page) - exact prices come from `search_tiktok_shop`,
`get_tiktok_shop_shop_products` and `get_tiktok_shop_category_products`. And only about 44% of the
product IDs returned by search resolve on `get_tiktok_shop_product` (11 of 25 measured), because
TikTok Shop has no detail data for the rest. That miss is signalled by the HTTP 404 status, not by any
field in the response body, and it is a normal outcome rather than an error to retry - the tool
returns it as a plain result with `status: "no_detail_data"` so agents skip the product instead of
looping. For an id that will not resolve, `get_tiktok_shop_product_reviews` is often still usable:
across 8 measured ids that failed on detail, 8 of 8 returned HTTP 200 on reviews and 7 of 8 returned
at least one review.

### [Threads](https://scavio.dev/docs/threads-profile?utm_source=npm-mcp&utm_medium=package&utm_campaign=readme)

| Tool | Description |
|------|-------------|
| `get_threads_profile` | Profile details for a Threads user, by `user_id` or `username` |
| `get_threads_user_posts` | A user's Threads posts, cursor-paginated |
| `get_threads_user_replies` | A user's replies, cursor-paginated |
| `get_threads_post` | A single post by id or threads.net URL |
| `get_threads_post_comments` | Replies to a post, cursor-paginated |
| `search_threads_users` | Profiles matching a name or handle - the only search Threads exposes |

Threads is priced by how you address a user, not per endpoint: 2 credits when you pass `user_id`, 4 credits when you pass `username`. Only `get_threads_profile`, `get_threads_user_posts` and `get_threads_user_replies` accept a username; the other three are always 2. Prefer `user_id` - a handle costs a second lookup.

### [Kuaishou (China)](https://scavio.dev/docs/kuaishou-profile?utm_source=npm-mcp&utm_medium=package&utm_campaign=readme)

| Tool | Description |
|------|-------------|
| `get_kuaishou_profile` | Profile details for a Kuaishou user (10 credits) |
| `get_kuaishou_user_posts` | A user's top posts, cursor-paginated |
| `get_kuaishou_user_live` | A user's current live-stream status |
| `resolve_kuaishou_user` | Turn a Kuaishou share link into a user id |
| `get_kuaishou_video` | A single video by photo id or URL (2 credits) |
| `get_kuaishou_video_comments` | Comments on a video, cursor-paginated |
| `get_kuaishou_comment_replies` | Replies under a root comment |
| `get_kuaishou_videos_batch` | Up to 20 videos in one call (40 credits) |
| `search_kuaishou` | Mixed-result search across Kuaishou (10 credits) |
| `search_kuaishou_videos` | Video search results (10 credits) |
| `search_kuaishou_users` | User search results (10 credits) |
| `search_kuaishou_live` | Live-stream search results (10 credits) |
| `get_kuaishou_tag_feed` | Posts under a hashtag, cursor-paginated |
| `get_kuaishou_trending` | Hot, live, shopping, brand and music leaderboards |

Kuaishou is priced per endpoint, not at a flat rate: `get_kuaishou_profile` and all four search tools cost 10, `get_kuaishou_video` 2, `get_kuaishou_videos_batch` 40, and every other tool 1.

### [eBay](https://scavio.dev/docs/ebay-search?utm_source=npm-mcp&utm_medium=package&utm_campaign=readme)

| Tool | Description |
|------|-------------|
| `search_ebay` | Search live or SOLD listings: price, condition, bids, shipping, seller feedback |
| `get_ebay_product` | One listing in full: price, condition, images, item specifics, shipping, returns, auction state |
| `get_ebay_seller` | Seller profile card: store name, feedback score, items sold, followers, location |

1 credit per call. `get_ebay_seller` is a profile card and cannot enumerate a catalogue - list a seller's inventory with `search_ebay` and `seller` set and no keyword. `sold: true` searches completed listings that actually sold; on that view eBay publishes no headline count, so `total_results` is null. `per_page` accepts only 60, 120 or 240.

### [Target](https://scavio.dev/docs/target-search?utm_source=npm-mcp&utm_medium=package&utm_campaign=readme)

| Tool | Description |
|------|-------------|
| `search_target_products` | Search Target.com: prices, ratings, badges and promotions |
| `get_target_category` | Products in a category, same shape as search plus the breadcrumb |
| `get_target_product` | Product details by TCIN: price, images, specifications, variants, fulfillment |
| `get_target_reviews` | Reviews with the rating breakdown, per-attribute averages and guest photos |
| `get_target_availability` | In-store stock at every Target near a ZIP: units, in-store, pickup, curbside and ship-to-store status, distance, address, hours |

1 credit per call. `get_target_product`, `get_target_reviews` and `get_target_availability` are single-shot; search and category page with `page` + `count`. `store_id` on search, category, product and reviews sets the store for prices only; `get_target_availability` is the store-stock tool.

### [Home Depot](https://scavio.dev/docs/home-depot-search?utm_source=npm-mcp&utm_medium=package&utm_campaign=readme)

| Tool | Description |
|------|-------------|
| `search_home_depot` | Search Home Depot: price, brand and model, ratings, per-store pickup/delivery; `country: "ca"` for Home Depot Canada |
| `get_home_depot_product` | Full item detail: pricing, media, spec table, dimensions, documents, return policy; for Canada a store's price next to the online price |
| `get_home_depot_reviews` | Full review bodies, rating distribution, per-attribute ratings, seller responses; for Canada the first 8 reviews and the first page of questions |
| `get_home_depot_stores` | Stores near a ZIP, city or address (US) or a postal code, city or latitude / longitude (`country: "ca"`): store number, address, coordinates, hours, services |
| `get_home_depot_availability` | One item at a store: price, promotions and pickup stock at `store_id`, delivery to a `zip` (US); for Canada the store's price, exact units, aisle and bay (`store_id` required) |
| `get_home_depot_shipping` | US only: every delivery option for an item to a ZIP for a quantity: charge, dates, delivery level, states it will not ship to |
| `get_home_depot_category` | Home Depot Canada only: one category or collection page by `category_id`, priced at a store |
| `get_home_depot_categories` | Home Depot Canada only: the department tree and the current event and collection pages |
| `get_home_depot_stock` | Home Depot Canada only: exact units of one item at every store near a postal code or city, no prices |
| `get_home_depot_store` | Home Depot Canada only: one store with address, services, 7 dated days of hours and nearby stores |
| `get_home_depot_suggestions` | Home Depot Canada only: search-box keyword suggestions |

US (homedepot.com, the default): 2 credits per call, `get_home_depot_shipping` 4. Search page size is fixed at 12 and cannot be changed. Reviews return 30 per page; `total_pages` is the last page that exists and asking past it is a 404.

**Home Depot Canada** (homedepot.ca, The Home Depot's Canadian store: 182 stores in 10 provinces): pass `country: "ca"` to `search_home_depot`, `get_home_depot_product`, `get_home_depot_reviews`, `get_home_depot_stores` and `get_home_depot_availability`; the five Canada-only tools need no country. `get_home_depot_shipping` with `country: "ca"` is a 400, not charged (no delivery quotes for Canada). 1 credit per call on every Canada tool. Prices in CAD as Home Depot Canada gives them; `language: "fr"` returns French names and links (same ids and prices). Search and category take `store_id` (default store 7274; `data.store` says which), 1-40 products a page, the sorts `best_match`, `price_low`, `price_high` and `top_rated` (`top_sellers` is a 400 for Canada), facet `filters` (from `include_facets`) and `deals` (`special_buy`, `new_lower_price`, `savings`, `clearance`). Every product carries `store_units` (exact units at that store) and aisle / bay.

Prices can differ by store (lumber does; the tools, Christmas tree and fridge sampled had one price everywhere), and the online price can differ from a store's price. `get_home_depot_product` with `store_id` returns `price` as that store's price (`price_source: "store"`) and `online_price` beside it; `get_home_depot_availability` with `country: "ca"` returns one store's price, exact units, aisle and bay. Captured 2026-11-25: the 2-inch x 4-inch x 8-ft SPF Premium Stud (1000112108) at store 7128 (ST-HENRI, QC) at 4.14 CAD with 2858 units in aisle 19, bay 001, and an `online_price` of 6.58. When Home Depot Canada has no store record for an item that exists, `get_home_depot_product` returns the online price with `store_price_returned: false`, and `get_home_depot_availability` and `get_home_depot_stock` answer an unbilled 502.

Not available for Canada: UPC or barcodes (Home Depot Canada shows none), structured sale end dates (the price badge and Home Depot's promotion text only), reviews past the first 8 per language, delivery quotes, the flyer, cart or checkout, price history (poll and store the answers). Home Depot Canada has no public API. For the same item at other Canadian retailers use the [Canadian Tire](https://scavio.dev/canadiantire-api?utm_source=npm-mcp&utm_medium=package&utm_campaign=readme), [Walmart](https://scavio.dev/walmart-api?utm_source=npm-mcp&utm_medium=package&utm_campaign=readme) (`domain: "ca"`) and Amazon (`country: "ca"`) tools; match on brand and model. See the [Home Depot API page](https://scavio.dev/homedepot-api?utm_source=npm-mcp&utm_medium=package&utm_campaign=readme).

### [Costco](https://scavio.dev/docs/costco-search?utm_source=npm-mcp&utm_medium=package&utm_campaign=readme)

| Tool | Description |
|------|-------------|
| `search_costco` | Search by keyword or item number: online and original price, rating, member-only and stock flags, promotions, facets |
| `get_costco_category` | Products in a category, same filters and shape as search |
| `get_costco_categories` | Department list, or the full subcategory tree under one department |
| `get_costco_product` | Full detail for up to 20 items: description, features, specs, variants, purchase limits, delivery fee, promotion dates; optional live online (ship-to-home) stock and delivery date, and whether each product page is open, in a waiting room or ended |
| `get_costco_prices` | Online vs in-warehouse price at up to 10 warehouses: discount, final price, promotion dates, per-member limits, price code |
| `get_costco_availability` | In-warehouse stock status for one item at up to 10 warehouses, plus pickup and same-day delivery |
| `get_costco_reviews` | Reviews with rating distribution and recommend count; sort, star filter, up to 100 per page |
| `get_costco_warehouses` | Warehouses near a US zip or coordinates: `warehouse_id`, address, hours, departments, services, gas prices |
| `get_costco_gas_prices` | Regular, premium and diesel prices at Costco gas stations near a location or at given warehouses |
| `get_costco_coupons` | The current member coupon book: item number, amount off, final price, scope, limits, valid dates |
| `get_costco_deals` | Deal feeds: new, while supplies last, treasure hunt, member favorites, online only, on sale |
| `get_costco_clearance` | Clearance and manager-markdown items at one warehouse, decoded from the shelf price ending |
| `get_costco_search_suggestions` | Search suggestions for a partial query, plus matching warehouses |

1 credit per call, except the multi-warehouse tools: `get_costco_prices` makes one
lookup per two locations (online counts as one) and `get_costco_availability` one per
warehouse, billed 1 credit per 5 lookups, so 10 warehouses cost 2 credits.
`get_costco_warehouses` and `get_costco_gas_prices` cost 2 for `country: "ca"`; gas by
`warehouse_ids` is 1 credit per 5 warehouses (2 per warehouse on ca).

`search_costco`, `get_costco_category` and `get_costco_deals` take `warehouse_id` to add
that warehouse's in-store price, stock and price code to every result. Get the id from
`get_costco_warehouses`. `country` is `us` (default) or `ca` everywhere except
`get_costco_coupons` (US only); `search_costco`, `get_costco_product` and
`get_costco_warehouses` also accept `uk`, `au`, `mx`, `jp`, `kr` and `tw` for keyword,
sort and paging only. Price codes in `get_costco_clearance` are the member-community
decode (.97 clearance, .00/.88 manager markdown; .49/.79/.89 special buy on request),
not something Costco publishes, and only items Costco lists online are covered.
`get_costco_coupons` returns the first 50 offers of a ~200-offer book by default; pass
`limit` for more.

### HEB

| Tool | Description |
|------|-------------|
| `search_heb` | Search HEB grocery products: price (cents), sale status, unit price, size, UPC, stock, EBT/SNAP, aisle location |
| `get_heb_product` | Full detail: nutrition facts, ingredients, images, similar products, coupons, EBT/SNAP, breadcrumbs |
| `get_heb_stores` | Store locator by ZIP or city: address, hours, pharmacy, fulfillment channels, distance |

2 credits per call. HEB is a Texas-based grocery chain. Pass `product_url` (from
`search_heb`) or `slug` + `product_id` for product detail. Pass `store_id` (the
`store_number` from `get_heb_stores`, e.g. `"441"`) to `search_heb` or
`get_heb_product` for that store's prices, stock, aisle location and assortment;
the store used is echoed in `data.store`, and `product_id` alone is enough with a
`store_id`. US only.

HEB Mexico: pass `country: "mx"` to `search_heb` and `get_heb_product` for
heb.com.mx. Prices are Mexican peso cents (`10000` = MX$100.00) for HEB Mexico's
default store, and every row adds `stock` (units on hand), `promotions` (price
cuts, multi-buys, free gifts, with end dates), `is_sponsored` and the EAN barcode
in `upc`. Search pages are 20 rows with `total_pages`. `get_heb_stores` is US only.

### Spec's

| Tool | Description |
|------|-------------|
| `search_specs` | Search Spec's (Texas liquor): online price (cents), case price, promo and Keyclub flags, stock, SKU, UPC, slug |
| `get_specs_product` | Every store's price and stock for one product in `store_prices` (about 200 stores), plus the online price and details |
| `get_specs_stores` | Stores in a Texas region: store_id, address, phone, coordinates, hours |

5 credits per call. Pass the `slug` from `search_specs` to `get_specs_product`;
add `store_id` (from `get_specs_stores`, e.g. `"169"`) to put that store's price
at the top.

### Lowe's

| Tool | Description |
|------|-------------|
| `search_lowes` | Search Lowe's at one store by keyword or category: that store's price, was-price and savings, stock quantity, pickup/delivery/parcel availability, rating; `on_sale` for the store's deals |
| `get_lowes_product` | One item at one store: price, on-hand stock and lead times, stock at nearby stores, aisle and bay, specifications, UPC, dimensions |
| `get_lowes_stores` | Stores near a ZIP: store_id, address, phone, coordinates, distance, hours, features |
| `get_lowes_reviews` | Review bodies, 10 per page: rating, title, text, recommended, helpful votes, verified flag, photos, brand replies, star counts |

2 credits per call; `get_lowes_reviews` is 1. Prices and stock are per store, so
`store_id` and that store's own `zip` (both from `get_lowes_stores`, e.g. `"0595"`
and `"28117"`) are required on search and product. Deals are `search_lowes` with
`on_sale: true`; there is no clearance tool.

### [Ace Hardware](https://scavio.dev/docs/acehardware-search?utm_source=npm-mcp&utm_medium=package&utm_campaign=readme)

Ace Hardware API for Ace Hardware (acehardware.com, the US hardware cooperative): Ace Hardware prices by store (an item's price at the Ace store you pick, named in `priced_for`), exact units on hand at that store and its 25 nearest, and that store's weekly ad; plus search, categories, brands, deals with promo codes, store details and Ace's paint colours. Pair it with [Home Depot](https://scavio.dev/homedepot-api?utm_source=npm-mcp&utm_medium=package&utm_campaign=readme) and [Lowe's](https://scavio.dev/lowes-api?utm_source=npm-mcp&utm_medium=package&utm_campaign=readme) for a local hardware price check on the same item (brand + model).

| Tool | Description |
|------|-------------|
| `search_acehardware` | Search by keywords, an Ace item number or a UPC: 15-200 a page, with total, price, list price, sale price, msrp, `price_list`, rating, review count, Special Offers, fulfilment, facets; sorts relevance, price, name, newest, oldest; `brand`, `offer` (sale, ace_rewards, buy_and_get, buy_more_save), `on_sale` and facet filters; `redirected_to` when Ace sends the search to a category or product |
| `get_acehardware_product` | One product by item number or link, priced for an Ace store with `store`: `priced_for` {store_id, price_list}, price, list and sale price, msrp, promotions, UPC, specifications, measurements, images, assembly options, fulfilment, rating and review count |
| `get_acehardware_store_stock` | Exact units on hand (`units_in_stock`, `soft_units`, shelf `location_code`, regional distribution centre units) for one product at 1-25 stores, or at one store and its 25 nearest (`nearby`) |
| `get_acehardware_store` | One store by store number: address, phone, coordinates, hours, services, departments, brands, programs, features (pickup, curbside, delivery, assembly, propane, Benjamin Moore, Ace Rewards), price zones, nearest stores, same-owner stores |
| `get_acehardware_stores` | The 25 stores Ace lists as nearest an Ace store; with `details` each one's name, address, phone, coordinates, `distance_miles`, hours, services |
| `get_acehardware_category` | One category's products by link, path or id, with the list sorts, filters and paging |
| `get_acehardware_categories` | Ace's departments and their categories (two levels), or one department's |
| `get_acehardware_brand` | One brand's products by slug or link, or without one Ace's brand index (about 5,700 brands, filtered by `query`) |
| `get_acehardware_deals` | Ace's sales and specials list plus its site-wide promotions with codes and start / end dates |
| `get_acehardware_weekly_ad` | One store's weekly ad, page by page: title, `valid_from`, `valid_to`, items with price text and the Ace item numbers each tile names |
| `get_acehardware_paint_colors` | Ace's paint colours (about 5,300: Benjamin Moore, Clark+Kensington, Magnolia Home) with hex, RGB, families and collections, filtered by name or code, family, brand or collection |

Platform key `acehardware`. 1 credit per call, with these exceptions:
`search_acehardware` 2 (3 when Ace redirects the search to a category and the
list options are applied to it); `get_acehardware_product` 2 (with or without
`store`); `get_acehardware_store_stock` 1 per 5 stores (1 store 1, 5 stores 1,
25 stores 5; `nearby` 6); `get_acehardware_stores` with `details` 1 lookup per
store (25 stores 6). An occasional call costs 2 instead of 1; `credits_used` in
the response is what was charged. US only (acehardware.com, USD), so no tool
takes `country`.

Ace stores are independently owned and operated, and the same item can be
priced differently at different stores (Ace's terms: pricing varies by
location). `get_acehardware_product` with `store` (a 5-digit Ace store number,
sent as a string to keep leading zeros, e.g. `"03085"`) returns the price as
Ace shows it for that store, with `priced_for` {store_id, price_list}; without
a store, `priced_for` names the price list Ace used (`CORP` is Ace's online
price). `msrp` is reported as Ace gives it and can be below a store's price.
Listing prices (`search_acehardware`, category, brand and deals) are the price
Ace shows in its listing (`price_list` per item), not a store's price. Store
stock is exact units as Ace reports them; Ace answers 0 for a store number or
product it does not know, exactly as for one out of stock. There is no store
search by ZIP or city: every store tool takes an Ace store number, shown in
each Ace store page link (acehardware.com/store-details/<number>), and
`get_acehardware_stores` lists the 25 nearest to one. Not available: review or
Q&A text (rating and count only), search suggestions, ZIP or city store
search, pickup or delivery dates, price history (poll and store the answers),
Ace Rewards member prices, Ace Handyman, rentals, Ace-licensed stores outside
the US, checkout. Failed calls and refused inputs are not charged; a not-found
(an unknown product, category, brand or store) is charged.

### [Tractor Supply](https://scavio.dev/docs/tractorsupply-search?utm_source=npm-mcp&utm_medium=package&utm_campaign=readme)

Tractor Supply API for Tractor Supply (tractorsupply.com, the US rural lifestyle retailer): an item's price at the store you pick (named in `priced_for` with the store's price zone), one item's price at up to 25 stores in one call, exact units on hand per store with stock in transit and its pickup date, and pickup and delivery options for a ZIP; plus search, categories, brands, deals, promotions with dates and store details. Pair it with [Ace Hardware](https://scavio.dev/acehardware-api?utm_source=npm-mcp&utm_medium=package&utm_campaign=readme), [Walmart](https://scavio.dev/walmart-api?utm_source=npm-mcp&utm_medium=package&utm_campaign=readme) and [Chewy](https://scavio.dev/chewy-api?utm_source=npm-mcp&utm_medium=package&utm_campaign=readme) for a price check on the same item.

| Tool | Description |
|------|-------------|
| `search_tractorsupply` | Search by keywords, an item number or a UPC, priced for one store (`store` or `zip`): 24-200 a page, with total, price, was price, unit price, rating, review count, availability, pickup and delivery flags, facets; sorts popular, rating, name, price, recent, new arrivals; `brand`, `on_sale`, `new`, `pickup`, `rating` and facet filters; `redirected_to` when Tractor Supply sends the search to a category |
| `get_tractorsupply_product` | One product or size by item number or link, priced for one store: `priced_for` {store_id, zone, city, state, from, zip}, price, was price, pickup price, `mapp`, UPC, specifications, variants, fulfilment, promotions, rating and review count |
| `get_tractorsupply_store_prices` | One item's price at up to 25 stores, or at the stores nearest a ZIP: price, was price, pickup price and zone per store, plus `price_range` {min, max} |
| `get_tractorsupply_store_stock` | Exact units per store as Tractor Supply reports them, status, and in-transit units with their pickup date, at up to 25 stores or near a ZIP |
| `get_tractorsupply_fulfillment` | Pickup units and delivery options (standard, same day, ship to store) with dates and order cut-offs, for one item at one store and a ZIP |
| `get_tractorsupply_stores` | The stores nearest a US ZIP: address, phone, coordinates, distance, price zone, hours, services (propane, trailer rental, PetVet, pet wash, ...), dated store events |
| `get_tractorsupply_store` | One store by store number: address, phone, zone, hours, services, events |
| `get_tractorsupply_category` | One category's products by link, path, slug or id, priced for one store, with the list sorts, filters and paging |
| `get_tractorsupply_categories` | Tractor Supply's departments, or one department's categories (two levels) |
| `get_tractorsupply_brand` | One brand's products, priced for one store, optionally matching keywords |
| `get_tractorsupply_deals` | Products on sale (`type: sale`) or new arrivals (`type: new`), priced for one store |
| `get_tractorsupply_promotions` | The promotions Tractor Supply lists for one item, with start and end dates |

Platform key `tractorsupply`. 1 credit per call, with these exceptions:
`get_tractorsupply_product` 2 on the first call for a store not yet looked up;
`get_tractorsupply_store_prices` 1 per 5 lookups (each store's price, a store's
details when not yet known, the item: 25 new stores cost 11). `credits_used` in
the response is what was charged. US only (tractorsupply.com, USD), so no tool
takes `country`.

Tractor Supply prices by store, so search, product, category, brand and deals
need `store` (a Tractor Supply store number, e.g. `"1933"`) or `zip` (the
nearest store Tractor Supply lists for it is used); there is no default store.
Every price answer carries `priced_for` {store_id, zone, city, state, from,
zip}. Tractor Supply's terms note that prices may vary in different geographic
markets, and the same item can be priced differently at different stores: the
same 50 lb bag of Producer's Pride 16% Layer Pellets (item 2340147) was $14.49
at store 1933 Glendive MT (zone 81) and $20.19 at store 1923 Port Orchard WA
(zone 92). Some items carry a manufacturer's minimum advertised price (`mapp`)
and show one price everywhere. Item numbers are 7 digits (`items[].item_number`)
and are the input of product, store prices, store stock, fulfilment and
promotions. Store stock is units as Tractor Supply reports them, not a promise.
Not available: review or Q&A text (rating and count only), search suggestions,
the weekly ad, a clearance list, price history (poll and store the answers),
Neighbor's Club member prices, live chick availability, Petsense, checkout.
Failed calls and refused inputs are not charged; a not-found (an unknown item,
category, brand, store or a ZIP with no store) is charged.

### [Michaels](https://scavio.dev/docs/michaels-search?utm_source=npm-mcp&utm_medium=package&utm_campaign=readme)

Michaels API for Michaels (michaels.com, the US and Canada arts and crafts retailer): units of one SKU at the Michaels stores near a ZIP or postal code exactly as Michaels reports them, units of up to 30 SKUs at one store, a product with every colour and size, its price next to Michaels' own "Reg." label and its promotions with Michaels' own start and end dates; plus search, categories, brands, deals (Sale, New, Clearance, Great Buy), stores and search suggestions, for www.michaels.com (USD) and canada.michaels.com (CAD, English or French). Pair it with [Walmart](https://scavio.dev/walmart-api?utm_source=npm-mcp&utm_medium=package&utm_campaign=readme), [Amazon](https://scavio.dev/amazon-api?utm_source=npm-mcp&utm_medium=package&utm_campaign=readme) and [Etsy](https://scavio.dev/etsy-api?utm_source=npm-mcp&utm_medium=package&utm_campaign=readme) for a price check on the same item.

| Tool | Description |
|------|-------------|
| `search_michaels` | Search by keywords, an item number or a UPC: up to 100 a page, with total, price, was price, `was_price_text` (Michaels' own label), unit price, rating, review count, seller type, pickup and delivery flags, promotions, facets; sorts best match, best sellers, new arrivals, price, rating; brand, price, rating, store pickup, sale, new, clearance, great buy, seller and facet filters |
| `get_michaels_product` | One product by SKU or link: variants (colours, sizes) with price, sale price and UPC, promotions with start and end, online stock (not store stock), Pro-pack unit price, specifications, rating and review count |
| `get_michaels_store_stock` | Units of one SKU at the stores near a US ZIP or Canadian postal code, as Michaels reports them, with pickup message, distance, hours and a `virtual` flag for pop-up stores |
| `get_michaels_store_inventory` | Units of up to 30 SKUs at one store |
| `get_michaels_stores` | The stores near a US ZIP, a city or a point: address, phone, coordinates, distance, hours, services (custom framing, curbside pickup, same-day delivery, ...) |
| `get_michaels_store` | One store by store number (US or Canada): address, phone, hours, services, opening and closing dates |
| `get_michaels_category` | One category's products by `/shop/` link or path or by code path, with the list sorts, filters and paging |
| `get_michaels_categories` | Michaels' departments, or one category's subcategories, with the code paths the list tools take |
| `get_michaels_brand` | One brand's products, optionally matching keywords or within a category |
| `get_michaels_deals` | Michaels' Sale, New, Clearance or Great Buy (US) products matching keywords or within a category |
| `get_michaels_suggestions` | The search suggestions Michaels shows as you type, with suggested categories and brands |

Platform key `michaels`. 2 credits per call; `get_michaels_category` and
`get_michaels_deals` cost 4 when the category is a `/shop/` link or path (one
more call finds its code path; a code path costs 2). `credits_used` in the
response is what was charged.

`country` is `us` (default, www.michaels.com, USD) or `ca`
(canada.michaels.com, CAD); `language` is `en` (default) or `fr` (with `ca`
only). `get_michaels_stores`, `get_michaels_categories` and
`get_michaels_suggestions` are US only; with `ca`, list tools take a category
code path (search facets list them), not a `/shop/` path. Prices are national
per country: the store does not change them, it matters for stock. The same
Cricut Explore 5 bundle (SKU 10816737) was $199.00 next to Michaels' "Reg.$249.00"
on www.michaels.com and CAD 269.99 next to "Reg.$349.99" on canada.michaels.com.
Store stock is units as Michaels reports them, not a promise: Soft Classic Solid
Yarn by Loops & Threads (SKU 10228177) showed 85 units at store 1191 (New York,
Chelsea). `online_stock` on a product is Michaels' online stock, not a store's.
Search and the list tools mix Michaels items and Marketplace items
(`seller_type`); Marketplace items carry a seller id, no seller name. A UPC
search answers with the product group's lead SKU. Not available: review or Q&A
text (rating and count only), the weekly ad, coupons, classes and events, aisle
locations, Marketplace seller names, custom framing, price history (poll and
store the answers), checkout. Failed calls and refused inputs are not charged;
a not-found (an unknown product, category, brand or store) is charged.

### [Nike](https://scavio.dev/docs/nike-search?utm_source=npm-mcp&utm_medium=package&utm_campaign=readme)

Nike API for Nike (nike.com, including Jordan Brand): Nike's sale price next to its own full price and discount percent as Nike gives them, every size with its GTIN, and Nike's launch calendar with price, release start, method and a per-size level for each launch item; the same style code priced on 62 storefronts in 42 countries, each in its own currency. Plus search, listings, Jordan / ACG / SB, the Sale listing and review summaries. Nike has no public API for catalog, prices or launches. Pair it with [Foot Locker](https://scavio.dev/footlocker-api?utm_source=npm-mcp&utm_medium=package&utm_campaign=readme), [Dick's](https://scavio.dev/dicks-api?utm_source=npm-mcp&utm_medium=package&utm_campaign=readme), [Amazon](https://scavio.dev/amazon-api?utm_source=npm-mcp&utm_medium=package&utm_campaign=readme) and [eBay](https://scavio.dev/ebay-api?utm_source=npm-mcp&utm_medium=package&utm_campaign=readme) for a price check on the same style code.

| Tool | Description |
|------|-------------|
| `search_nike` | Search by keywords or a style color: the first 24 product groups with price, full price, discount percent, promotions with dates, colorways, facets; sorts featured, newest, price high or low; one facet token narrows step by step |
| `get_nike_product` | One product by link or style color: every size with its GTIN and Nike's status (sizes, not stock levels), colorways with prices, launch dates, member product and Nike By You flags, features and details |
| `get_nike_category` | One listing by path token or link (men's shoes, running, a collection), sorted and filtered by up to 6 facet tokens |
| `get_nike_brand` | Jordan Brand, ACG or Nike SB products, sorted and filtered |
| `get_nike_deals` | Nike's Sale listing, optionally for one gender or one category, sorted and filtered (e.g. by discount band) |
| `get_nike_releases` | Nike's launch calendar (upcoming, feed or in stock): price, release start, method (LINE or DRAW as Nike labels it) and per-size level HIGH / MEDIUM / LOW / OOS with GTIN |
| `get_nike_release` | One launch by link, thread slug or style color, past launches too (back to 2022) |
| `get_nike_reviews` | One product's review summary: total, average rating, size and comfort ratings, Nike's own summary where Nike shows one, and the 3 newest reviews |

Platform key `nike`. 1 credit per call; `credits_used` in the response is what
was charged.

`country` is a two-letter storefront code (default `us`, www.nike.com; `cn` is
www.nike.com.cn) and `language` picks the storefront language where a country
has several (`ch`: de, en, fr, it; `be`: nl, de, en, fr; `ca`: en, fr; `us`:
en, es; `jp`: ja, en). `get_nike_releases` and `get_nike_release` are not
offered on `vn`, `cn` or `jp` in English (Nike's launch calendar lists no
launches there); `get_nike_reviews` is not offered on `cn`. Prices are per
storefront and differ between markets, also inside the euro zone: the same
Nike Dunk Low (style color DD1503-103) was $78.97 next to a $120 full price
(34%) on www.nike.com, £54.99 next to £109.99 (50%) on nike.com/gb, €59.99 next
to €119.99 (50%) on nike.com/fr and ¥17,050 on nike.com/jp. Search and the list
tools return Nike's first page only (24 product groups; total and total_pages
as Nike gives them). Product sizes carry a GTIN and Nike's status, not a stock
level; launch items carry a per-size level as Nike gives it, and before a
launch Nike can show LOW on every size. Read-only data: no entry or purchase.
Not available: store locator, in-store or pickup stock, stock levels for
regular products, review paging or Q&A, search suggestions, pages past the
first, member prices, gift cards, Nike Factory store prices, Converse,
checkout. Failed calls and refused inputs are not charged; a not-found (an
unknown product, listing or launch) is charged.

### [Staples](https://scavio.dev/docs/staples-search?utm_source=npm-mcp&utm_medium=package&utm_campaign=readme)

Staples API for Staples (staples.com, the US office supply retailer; Staples Canada at staples.ca): an ink cartridge's price next to Staples' own cost per page and the stated page yield, copy paper per ream, and the units of one item at the Staples stores near a ZIP exactly as Staples reports them; plus search, categories, On Promotion and Clearance deals, coupons with Staples' own end dates, stores, reviews with full paging, customer Q&A and trending searches. Staples has no public API for its catalog, prices or store stock (Staples Business Advantage connects contract buyers' purchasing systems). Pair it with [Amazon](https://scavio.dev/amazon-api?utm_source=npm-mcp&utm_medium=package&utm_campaign=readme), [Walmart](https://scavio.dev/walmart-api?utm_source=npm-mcp&utm_medium=package&utm_campaign=readme), [Target](https://scavio.dev/target-api?utm_source=npm-mcp&utm_medium=package&utm_campaign=readme) and [Best Buy](https://scavio.dev/bestbuy-api?utm_source=npm-mcp&utm_medium=package&utm_campaign=readme) for a price check on the same item.

| Tool | Description |
|------|-------------|
| `search_staples` | Search by keywords, a model number or an item number: 40 a page to page 250, with total, price, was price, Staples' own price per unit (`$5.00/Ream`, `$0.10 Cost Per Page`), rating, delivery and pickup flags, facets; sorts best match, price low or high, top rated, newest; brand, facet, price, On Promotion and Clearance filters. Canada: Staples Canada's top matches in English or French |
| `get_staples_product` | One product by item number or link: price, was price, price per unit, pack size, page yield, sheets per ream, Staples' promotion texts with their expiry, coupon codes, specifications, rating breakdown, ream / carton variants, delivery dates for a ZIP and pickup units at a store. Canada: CAD price, barcode, variants |
| `get_staples_category` | One class listing by CL id or link, with the list sorts, filters and paging |
| `get_staples_categories` | Staples' departments, or one department's sub-departments and classes |
| `get_staples_deals` | Staples' On Promotion or Clearance products for keywords or a class |
| `get_staples_coupons` | The coupons on Staples' coupons page: code, headline, details, end date, channel |
| `get_staples_store_stock` | Units of one item at the stores near a US ZIP that have it for pickup, as Staples reports them, with the pickup text (Ready in 30 mins), distance and hours |
| `get_staples_stores` | The stores near a US ZIP or city: address, phone, coordinates, distance, this week's hours, services |
| `get_staples_store` | One store by store number |
| `get_staples_reviews` | One item's reviews, up to 100 a page, 6 sorts, star and photo filters, verified and incentivized flags, Staples' own review summary |
| `get_staples_questions` | One item's customer questions with their answers, 10 a page |
| `get_staples_trending` | The trending searches Staples shows in its search box |

Platform key `staples`. 1 credit per call; `credits_used` in the response is
what was charged.

`country` is `us` (default, www.staples.com, USD) or `ca` (www.staples.ca,
Staples Canada, CAD) on `search_staples` and `get_staples_product`; `language`
is `en` (default) or `fr` (with `ca` only). Every other tool is US only. Prices
are national: the ZIP changes delivery availability and dates, the store
changes pickup units, neither changes the price. The HP 64XL Black High Yield
cartridge (item 2724258, "Prints Up to 600 Pages") carried Staples' own "$0.10
Cost Per Page"; Hammermill Copy Plus (item 122374, 10 reams) was $49.99 at
"$5.00/Ream". Store stock lists only the stores that have the item: the same
HP 64XL showed 7 stores near ZIP 60540 with 63 units in all (12 at store 1633,
Naperville). An empty list means no nearby store has it or it is not offered
for store pickup. Staples returns a `threshold` value beside the units; it is
passed through as given. staples.com publishes no UPC (the model number is the
manufacturer part number); Staples Canada products carry a barcode. Canada
answers search with Staples Canada's top matches (about 5, no paging) and
offers product only. Not available: the weekly ad, search suggestions, print
and tech service prices, ink recycling rewards, Rewards member prices, price
match requests, Staples Business Advantage contract prices, price history
(poll and store the answers), checkout. Failed calls and refused inputs are not
charged; a not-found (an unknown item, class, department or store) is charged.

### Sam's Club

| Tool | Description |
|------|-------------|
| `search_sams_club` | Search Sam's Club: price, was price, savings, unit price, Instant Savings, rating, stock, fulfillment, aisle |
| `get_sams_club_product` | One item: online and club shelf price, Instant Savings, rating histogram, specifications, per-method stock and aisle; `club_id` for a specific club |
| `get_sams_club_clubs` | Clubs near a ZIP: club_id, address, coordinates, distance, phone, hours, services |
| `get_sams_club_savings` | Every Instant Savings item: offer amount, end date, purchase limit, channels |
| `get_sams_club_category` | Products in a category, same fields as search; clearance is category `1150109` |
| `get_sams_club_reviews` | Review bodies, 10 per page, with average rating and 1-5 star breakdown |

`get_sams_club_clubs` is 1 credit per call; every other Sam's Club tool is 2.
Search, savings and category use a nearby club chosen by
location (echoed in `club`); for one specific club, call `get_sams_club_product`
with a `club_id` from `get_sams_club_clubs`. `available_quantity` is capped at 8 by
the site, so 8 means 8 or more.

### [BJ's Wholesale Club](https://scavio.dev/docs/bjs-search?utm_source=npm-mcp&utm_medium=package&utm_campaign=readme)

BJ's Wholesale Club API for BJ's Wholesale Club (bjs.com, the US warehouse club), US only, prices in USD: keyword search and category listings with the online price, sale price and its dates, the price of the club BJ's assigned to the visit, availability, fulfillment and EBT flags, coupons and bought-last-month counts; one product in full with every variant, regular price, savings, offer dates and fulfillment per item number; the category tree; customer reviews with BJ's own review summary and questions with answers; the guest coupon book; and the club directory by state. See the [BJ's Wholesale Club API page](https://scavio.dev/bjs-api?utm_source=npm-mcp&utm_medium=package&utm_campaign=readme).

| Tool | Description |
|------|-------------|
| `search_bjs` | Keyword search: up to 40 results with total, departments, related searches, facets and priced_for (the club BJ's assigned, or null) |
| `get_bjs_product` | One product by product id or link: online price, regular price, savings, offer dates, unit price, variants with GTIN, availability and fulfillment per item number |
| `get_bjs_category` | The products of one category (ids from `get_bjs_categories`): up to 40 results with total, subcategories and facets |
| `get_bjs_categories` | The full category tree (about 980 categories) or one category's subtree, with product counts |
| `get_bjs_reviews` | Customer reviews, 10 a page newest first, with summary, BJ's own AI review summary and questions with answers (no names) |
| `get_bjs_coupons` | The guest coupon book: manufacturer and BJ's coupons with value, limits, dates and qualifying UPCs |
| `get_bjs_clubs` | The club directory (about 280 clubs in 22 states), all or one state |

Platform key `bjs`. Credits: 1 per call on every tool; `credits_used` in the
response is what was charged. `search_bjs`, `get_bjs_category`,
`get_bjs_reviews` and `get_bjs_coupons` take 15 to 100 seconds: allow a client
timeout of at least 240 s.

US only, prices in USD. Search and category pages list up to 40 results: BJ's
ignores its own page parameter, so there is no deeper paging; total is BJ's own
count. price is the online price; club_price, club_sale and in-club stock are
for the club BJ's assigned to the visit (priced_for), which cannot be chosen:
there is no price, stock or availability for a club you pick and no club finder
by ZIP code. Where BJ's shows "Member Only Price" to a visitor,
member_only_price is true and the answer carries the list price only, never a
member price, sale price or sale dates. A club-only item has price null and
club_only true. Reviews carry no reviewer, asker or answerer names or locations.
Captured 2026-11-26: coffee gave 125 results (40 listed), the first Folgers
Classic Roast Ground Coffee 43.5 oz. at 24.79 USD with 8158 reviews; TVs held
162 products priced for the Jersey City, NJ club, the first a Samsung 75" 4K TV
at 599.99 USD with a 397.99 USD sale to 2026-11-30; Scotch-Brite 420-Sheet Lint
Rollers, 4 pk. were 9.99 USD (regular 12.99); the coupon book loaded 268 of 567
offers; New York had 50 clubs. Not available: a chosen club's price or stock,
member prices, deeper search pages, clipping coupons, price history (poll and
store the answers). Failed calls and refused inputs are not charged; a not-found
(an unknown product or a category with no product list) is charged.

### Canadian Tire

| Tool | Description |
|------|-------------|
| `search_canadian_tire` | Search at one store by keyword or category: price and regular price (CAD), savings, clearance/sale/rebate badges, rating, SKU, stock at the store |
| `get_canadian_tire_product` | One product at one store: specifications, variants with SKUs, warranty, manuals, store price, stock, pickup and ship-to-home dates |
| `get_canadian_tire_stores` | Stores near a postal code or coordinates; with `sku`, each store's stock quantity and aisle for it |
| `get_canadian_tire_availability` | Up to 50 SKUs at one store in one call: price, clearance and sale flags, price valid-until date, stock, aisle |
| `get_canadian_tire_clearance` | Every clearance item at one store, 100 per page |
| `get_canadian_tire_deals` | Sale, instant rebate, special buy or Triangle Rewards items at one store |

1 credit per call. `store_id` (from `get_canadian_tire_stores`, e.g. `"600"`) is
required on search, product, availability, clearance and deals. Prices differ by
store and province (Quebec prices differ). Rating and review count only, no
review text.

### [SportChek](https://scavio.dev/docs/sportchek-search?utm_source=npm-mcp&utm_medium=package&utm_campaign=readme)

SportChek API for SportChek (sportchek.ca, Canada's sporting goods retailer, a Canadian Tire Corporation banner): SportChek prices in CAD with the was price, sale label and the sale's posted end date SportChek shows, filters from the site's own facets, one product's sizes and colours with online units and the units at the store SportChek assigns, customer reviews with a rating summary, search suggestions, one store's hours and nearby stores, and the brand and category lists. See the [SportChek API page](https://scavio.dev/sportchek-api?utm_source=npm-mcp&utm_medium=package&utm_campaign=readme).

| Tool | Description |
|------|-------------|
| `search_sportchek` | Search by keywords or a product code: price, was price, `sale_ends`, `price_message`, badges, rating, colours with online units; 4 sorts, brand, sale or clearance and any facet filter; 24 a page |
| `get_sportchek_list` | A category or deals page (sale, clearance, Black Friday) by path or link, with the same sorts and filters |
| `get_sportchek_product` | One product by code or link: variants (colour, size, width) with their own price, was price and `sale_ends`, `units_at_store`, `units_online`, ship to home and store pickup; specifications, features, images, `assigned_store` |
| `get_sportchek_reviews` | Reviews with a summary (average, count, star distribution, recommended); page 1 the first 8, pages 2-4 the next 30 each; 5 sorts and a star filter |
| `get_sportchek_suggestions` | Search-box suggestions for typed text |
| `get_sportchek_store` | One store by number: address, phone, coordinates, hours, special hours, curbside, up to 49 nearby stores with distance |
| `get_sportchek_brands` | SportChek's brand pages (164 captured 2026-11-25) |
| `get_sportchek_categories` | The category tree; `path` is the input of `get_sportchek_list` |

### [Mark's](https://scavio.dev/docs/marks-search?utm_source=npm-mcp&utm_medium=package&utm_campaign=readme)

Mark's API for Mark's (marks.com, the Canadian workwear, casual clothing and footwear retailer, a Canadian Tire Corporation banner; L'Equipeur in French): Mark's prices in CAD with the was price, sale label and the sale's posted end date Mark's shows, filters from the site's own facets, one product's sizes, widths and colours with online units and the units at the store Mark's assigns, customer questions and answers, search suggestions, one store's hours and nearby stores, and the brand and category lists. `language: "fr"` reads L'Equipeur (lequipeur.com): the same product codes and CAD prices, French titles. See the [Mark's API page](https://scavio.dev/marks-api?utm_source=npm-mcp&utm_medium=package&utm_campaign=readme).

| Tool | Description |
|------|-------------|
| `search_marks` | Search by keywords or a product code: price, was price, `sale_ends`, `price_message`, badges, rating, colours with online units; 4 sorts, brand, sale or clearance and any facet filter; 24 a page; `language` en or fr |
| `get_marks_list` | A category or deals page (sale, clearance, Black Friday) by path or link, with the same sorts and filters; 12 a page on category pages; `language` en or fr |
| `get_marks_product` | One product by code or link: variants (colour, size, width) with their own price, was price and `sale_ends`, `units_at_store`, `units_online`, ship to home and store pickup; specifications, features, images, `assigned_store`; `language` en or fr |
| `get_marks_questions` | The newest 10 customer questions with their answers (`brand_answer` flag) |
| `get_marks_suggestions` | Search-box suggestions for typed text |
| `get_marks_store` | One store by number: address, phone, coordinates, hours, special hours, curbside, up to 49 nearby stores with distance |
| `get_marks_brands` | Mark's brand pages (113 captured 2026-11-25); `language` en or fr |
| `get_marks_categories` | The category tree; `path` is the input of `get_marks_list`; `language` en or fr |

Platform keys `sportchek` and `marks`. 1 credit per call on every tool of both
banners; `credits_used` in the response is what was charged. Calls take about
10-90 seconds: allow up to 2 minutes. Canada only, prices in CAD.

`was_price` is the site's was price as given, only where the site shows one;
`footnote` carries the site's own sentence on it ("Was price reflects the last
national regular price this product was sold for.", English pages). A percent
off is not returned: compute it from `price` and `was_price` and label it
computed. `sale_ends` is the sale end date the site shows, as given.
`units_at_store` are the units at the store the site assigns to the request's
region (`assigned_store`); a caller cannot choose a store. In our checks prices
were the same at every store sampled. Filters come from `facets`
(`include_facets: true`); list paths come from the categories tools; `deals` on
a deals page is a 400 (the page already is one). Captured 2026-11-25:
SportChek's Columbia Women's Amaze Puff Down Jacket (84166659F) at 206.24 CAD
with the promotion "25% Off* - Discount Applied. See details." and `sale_ends`
December 1, 2026; Mark's Dakota WorkPro Series 6114 work boots (75983776F) at
124.99 CAD with a was price of 199.99, the same price on L'Equipeur.

Reviews are SportChek only (no reviewer names); questions are Mark's only (no
asker names); SportChek is English only. Not available: choosing a store for
price or stock, stores near a postal code, the flyer, Triangle Rewards or CT
Money prices, price history (poll and store the answers), UPC or barcodes (the
site shows none), cart or checkout. For the same model at Amazon.ca and
Walmart.ca use the Amazon and Walmart tools; match on brand, model, colour and
size. Failed calls and refused inputs are not charged; a not-found is charged.

### [RONA](https://scavio.dev/docs/rona-search?utm_source=npm-mcp&utm_medium=package&utm_campaign=readme)

RONA API for RONA (rona.ca, the Canadian home improvement retailer: RONA+ and RONA stores, about 425 corporate and affiliated dealer stores per RONA inc.): RONA store prices in CAD for up to 60 article numbers at one store in one call, with the regular price, rebate and exact store units, so the same lumber, panels or tools can be priced store by store and next to Home Depot Canada; keyword search, category and weekly deals lists priced at the store you choose; one product with the sale end RONA shows; the 403 stores on RONA's store locator by province, city, banner or nearest a point; one store's hours; and which stores near a store have an article. See the [RONA API page](https://scavio.dev/rona-api?utm_source=npm-mcp&utm_medium=package&utm_campaign=readme).

| Tool | Description |
|------|-------------|
| `search_rona` | Search by keywords: price, regular price, on sale, unit, rating, review count, store units; 6 sorts, RONA's filters (brand, price band, rating, on sale, clearance, Buy in Bulk, category); 24, 48 or 96 a page; `redirected_to` when RONA sends the term to a category |
| `get_rona_product` | One product by article number or link: price, regular price, rebate, `sale_ends_text` as RONA shows it, `sale_ends` (ISO, when unambiguous), store units, aisle, DC and parcel units, nearby stores with units, specifications, UPC, model, rating and review count |
| `get_rona_prices` | Up to 60 article numbers at one store (`store_id` required): price, regular price, rebate, on sale, exact store units, DC and parcel units, aisle, UPC, model |
| `get_rona_category` | One category by path, with the search sorts, filters and paging; with `family_id` and `store_id`, the category's products at that store for 1 credit |
| `get_rona_categories` | The department tree; `path` is the input of `get_rona_category` |
| `get_rona_stores` | RONA's 403 stores (RONA+ and RONA; corporate and dealer) by province, city and banner, or nearest a latitude and longitude, with services |
| `get_rona_store` | One store by number: address, phone, coordinates, hours, special hours, department hours |
| `get_rona_stock` | Which stores near a store (or a point) have one article, with exact units, nearest first |
| `get_rona_deals` | RONA's weekly deals or clearance listing: sale price and regular price, paged and filtered like search (RONA's own order, no sort) |

Platform key `rona`. Credits: `get_rona_prices`, `get_rona_categories`,
`get_rona_stores` and `get_rona_store` 1; `search_rona` and `get_rona_deals`
2 (3 with `store_id`; 2 more when RONA redirects a search term);
`get_rona_product` 3; `get_rona_stock` 3; `get_rona_category` 2 (3 with
`store_id`), or 1 with `family_id` and `store_id`. `credits_used` in the
response is what was charged. Answers can take up to about a minute: allow up
to 2 minutes.

Canada only, prices in CAD; `language` is `en` (default) or `fr` on every
tool (article numbers and prices are the same in both). Without `store_id`,
search, category and deals are priced at the store RONA's site picks for the
visit (`store.requested` false); with `store_id` prices and units are that
store's. RONA prices some goods per store: captured 2026-11-26, 2-in x 4-in x
8-ft SPF Select Lumber (0971073) was 4.35 CAD at store 41460 (Quebec), 4.22 at
55130 (Ontario) and 4.19 at 62860 (Alberta), while the DEWALT 20 V MAX
Brushless Compact Drill/Driver Kit on sale (00277649) was 118 at all three.
`units` are exact store units; `null` means RONA showed no count, not zero.
Article numbers are strings (leading zeros count). `get_rona_stock`: RONA
offers no nearby-store list for some articles (lumber), and the list can come
back empty now and then (retry once). For the same item at Home Depot Canada
use the Home Depot tools with `country: "ca"`, matching the same grade and
length or the same model. Not available: review text (rating and review count
only), search suggestions, postal-code store lookup (pass latitude and
longitude, or a city or province), the printed flyer, cart or checkout, price
history (poll and store the answers). Failed calls and refused inputs are not
charged; a not-found (an unknown article, category or store) is charged.

### Dollar General

| Tool | Description |
|------|-------------|
| `search_dollar_general` | Search at one store: price, original price, units on hand at that store, rating, coupons and promotions, UPC |
| `get_dollar_general_product` | One product by UPC at one store: price, units on hand, nearby stores with stock, description, images, coupons |
| `get_dollar_general_stores` | Stores near a ZIP or coordinates (up to 25); with `upc`, that product's unit count at every store in one call |
| `get_dollar_general_deals` | On-sale or clearance items priced and stocked at one store |
| `get_dollar_general_coupons` | Current digital coupons: value, brand, minimum quantity, start and expiration dates |

1 credit per call. `store_id` (from `get_dollar_general_stores`, e.g. `"14838"`) is
required on search, product and deals. Clearance items carry the current price
only, with no was-price. Rating and review count only, no review text.

### [Dollar Tree](https://scavio.dev/docs/dollartree-search?utm_source=npm-mcp&utm_medium=package&utm_campaign=readme)

Dollar Tree API for Dollar Tree (dollartree.com, the US and Canada discount variety store chain): an item's online case price next to its unit price, case pack, minimum order and split-case multiple as Dollar Tree gives them, and the units of one item at a Dollar Tree store plus the nearby stores; plus search, categories, brands, sale, clearance, New Arrivals and More Choices listings, stores with hours and services, and reviews. Dollar Tree has no public API for its catalog, prices or store stock (suppliers work through its vendor portal and EDI). Pair it with [Dollar General](https://scavio.dev/dollargeneral-api?utm_source=npm-mcp&utm_medium=package&utm_campaign=readme), [Walmart](https://scavio.dev/walmart-api?utm_source=npm-mcp&utm_medium=package&utm_campaign=readme), [Target](https://scavio.dev/target-api?utm_source=npm-mcp&utm_medium=package&utm_campaign=readme) and [Instacart](https://scavio.dev/instacart-api?utm_source=npm-mcp&utm_medium=package&utm_campaign=readme) for a price check on the same item.

| Tool | Description |
|------|-------------|
| `search_dollartree` | Search by keywords or an item number: 48 a page (up to 250) to page 200, with total, unit price, list price, case price, case pack, minimum quantity, split-case flags, rating, in-store-only and clearance flags, facets; sorts relevance, price low or high, newest, rating; category, brand, price point, rating, in-store-only, price and facet filters |
| `get_dollartree_product` | One item by item number or link: unit price, case price, case pack, minimum quantity, split case, banner code (DT or FD), UPCs as given, online stock units, specifications, categories, SKU variants |
| `get_dollartree_category` | One category listing by dimension id or link, with the list sorts, filters and paging |
| `get_dollartree_categories` | Dollar Tree's departments with every sub-category, or one category's sub-categories |
| `get_dollartree_brand` | One brand's items, with the other spellings Dollar Tree lists the same brand under |
| `get_dollartree_deals` | Sale, clearance, New Arrivals or More Choices (Dollar Tree's multi-price assortment) items |
| `get_dollartree_store_stock` | Units of one item at a Dollar Tree store (store number required) plus up to about 63 nearby stores (none at some rural stores), ship-to-home cases and the most units orderable for delivery with an ETA, and ship-to-store with its distribution centre and ETA |
| `get_dollartree_stores` | The stores near a US ZIP or city (20 per answer): address, phone, coordinates, distance, hours, holiday hours, EBT, frozen foods, More Choices |
| `get_dollartree_store` | One store page by link or slug; Canada store pages with `country: "ca"` |
| `get_dollartree_reviews` | One item's newest English reviews (up to about 98 per call) with rating breakdown and syndication flags |

Platform key `dollartree`. 1 credit per call, `get_dollartree_stores` 5;
`credits_used` in the response is what was charged.

`country` is `us` (www.dollartree.com, USD) on every tool; `ca` (Dollar Tree
Canada store pages, English, no prices) is taken by `get_dollartree_store` only,
because Dollar Tree Canada has no shopping site. Prices are Dollar Tree's online
unit prices from one national online price list (the same at every store and ZIP
measured); Dollar Tree notes that prices and availability may vary between stores
and online, and in-store shelf prices are not published online. Online orders are
by the case: item 221159 (9-in. White Paper Plates, 40-ct. Packs) was $1.50 a
unit with a case pack of 30 at a case price of $45.00 and a minimum quantity of 5;
stores sell single units. A case pack or case price Dollar Tree gives as 0 is
null, never computed. `split_case.available` is computed by Scavio as
`minimum_quantity < case_pack` (Dollar Tree's own flag reads N on every item);
on `get_dollartree_product`, `split_case_fee` is Dollar Tree's raw field as
given: its meaning is not published, so it is not a fee. `banner_code` (product
only) is Dollar Tree's banner code (DT or FD), not a store-brand flag. `get_dollartree_store_stock` needs a store number (from
`get_dollartree_stores`; a ZIP alone does not pick a store): the same item showed
116 units at store 5126 (New York) and 63 nearby stores, 59 of them with stock;
`ship_to_home` came from distribution centre 99006 with 2,374 cases of 30 and
`max_order_units` 75,570 (the most units orderable for delivery, the same at
every store, not cases x case_size). `store.status` can be null, and some rural
stores list no nearby stores. Changed in 0.84.1: `split_case.fee` and
`store_brand` removed, `split_case_fee` and `banner_code` added on product,
`ship_to_home.units` replaced by `max_order_units`, `dc_number` added to
`ship_to_home` and `ship_to_store`.
Store stock, stores and reviews are slow (usually 10-35 s, up to about 2.5
minutes). Search matches item numbers, not UPCs. Reviews are the newest only (no
other sort, no star filter, no Q&A, no reviewer names); many are syndicated from
brand sites and flagged. Not available: search suggestions, the weekly ad, deal
validity dates, Quick Order / bulk ordering, gift cards, Canada products and
prices, price history (poll and store the answers), checkout. Failed calls and
refused inputs are not charged; a not-found (an unknown item, category, brand or
store) is charged.

### [Discount Tire](https://scavio.dev/docs/discounttire-search?utm_source=npm-mcp&utm_medium=package&utm_campaign=readme)

Discount Tire API for Discount Tire (discounttire.com, the US tire and wheel retailer, America's Tire in parts of CA, PA, NJ and NY): the price of a tire at a named store, the same tire at other Discount Tire and America's Tire stores, the tires that fit a vehicle (year, make, model, trim, size option) with the original-equipment tire flagged and staggered front / rear sets, and the exact units at the stores near a ZIP; plus tires by size, wheels, models with every size, promotions with their end dates, categories, search suggestions, stores, store hours, tire and store reviews, and the read-only appointment calendar. Discount Tire has no public product API (it runs an affiliate programme through CJ, and fleet customers use an account portal). See the [Discount Tire API page](https://scavio.dev/discounttire-api?utm_source=npm-mcp&utm_medium=package&utm_campaign=readme). Pair it with [Walmart](https://scavio.dev/walmart-api?utm_source=npm-mcp&utm_medium=package&utm_campaign=readme), [Sam's Club](https://scavio.dev/samsclub-api?utm_source=npm-mcp&utm_medium=package&utm_campaign=readme) and [Amazon](https://scavio.dev/amazon-api?utm_source=npm-mcp&utm_medium=package&utm_campaign=readme) for the same tire (match on manufacturer part number or GTIN), and with [AutoZone](https://scavio.dev/autozone-api?utm_source=npm-mcp&utm_medium=package&utm_campaign=readme) and [O'Reilly](https://scavio.dev/oreilly-api?utm_source=npm-mcp&utm_medium=package&utm_campaign=readme) for parts.

| Tool | Description |
|------|-------------|
| `search_discounttire` | Tires in one size (225/65R17, LT, flotation, or width + aspect ratio + diameter; optional rear size for staggered pairs) at one store: price per tire, promotions with end dates, exact units at the store, GTIN, manufacturer part number, Good / Better / Best tier, facets; sorts best seller, price, rating; brand, category, speed rating, load range, Three-Peak, run flat, rebates, instant savings, in stock and price filters |
| `get_discounttire_vehicle` | The vehicle selector, one step per call: years, makes, models, trims, tire size options, then the fitment (front and rear size, staggered, wheel diameters, optional plus sizes) |
| `get_discounttire_vehicle_tires` | The tires that fit a vehicle at one store, original-equipment tire flagged; staggered vehicles as front / rear sets; optional Treadwell ranking with Discount Tire's own estimates |
| `get_discounttire_product` | One tire or wheel by item number at one store: price, promotions, units, load index, speed rating, UTQG, tread depth, sidewall, run flat, wheel specs, FAQs |
| `get_discounttire_model` | Every size of one tire or wheel model at one store, with each size's price and the price range |
| `get_discounttire_store_stock` | Exact units of 1-4 items at the stores near a ZIP (5 per page, 10-150 miles), with Discount Tire's availability text |
| `get_discounttire_stores` | Discount Tire and America's Tire stores near a ZIP, city or point (10 per page), with rating and store code |
| `get_discounttire_store` | One store: address, dated hours for the coming week, ratings, services, nearby stores |
| `get_discounttire_reviews` | Discount Tire's own reviews of a tire model or one size, with category ratings; sorts, star filter, full paging |
| `get_discounttire_store_reviews` | Discount Tire's own reviews of one store (5 per page), with cleanliness and knowledge ratings |
| `get_discounttire_wheels` | Wheels by size and bolt pattern, or that fit a vehicle, at one store |
| `get_discounttire_browse` | Tire models in a category, of a brand, or matching keywords, with the price range at one store |
| `get_discounttire_categories` | Discount Tire's tire or wheel types (the category filter and the browse slug) |
| `get_discounttire_suggestions` | What Discount Tire's search box suggests for a few letters (models and categories, no prices) |
| `get_discounttire_appointments` | One store's appointment calendar for a month, read only: bookable days, hours and open slots (start and end in the store's local time) |

Platform key `discounttire`. 1 credit per call; `credits_used` in the response is
what was charged.

`country` is `us` (www.discounttire.com, USD) on every tool: Discount Tire and
America's Tire are one catalog sold in the United States only. Prices, stock and
promotions are per store: the price tools (search, vehicle tires, product,
model, wheels, browse) take `store` (a store code from `get_discounttire_stores`)
or `zip` (the nearest store is used), and every answer names the store used in
`store`. Price can differ between stores and is not different at every store:
measured 2026-11-25, Michelin Defender 2 225/65R17 (item 108547) was $206 a tire
at 9 stores in 8 states and $205 at an America's Tire store in New Jersey; across
45 tires, the stores measured in Texas, Florida and Washington showed no
differences, a California store 1, a Michigan store 3 and the New Jersey store
13 of 32. `price` is
per tire or wheel: Discount Tire publishes no set-of-four price, so 4 x price is
arithmetic, not a Discount Tire price. Promotions are Discount Tire's own title
and text with its end date (`ends`, ISO 8601 UTC, and `ends_text` as given); no
start date. The vehicle chain for a 2022 Ford F-150 XLT Crew Cab 2WD is year
2022, make Ford, `vehicle_id` 17361, `trim_id` 52455, `assembly_id` 0000E28B
(245/70R17); a staggered vehicle such as the 2022 Corvette Stingray (245/35R19
front, 305/30R20 rear) comes back as front / rear sets, each tire with its own
per-tire price (a set is 2 front + 2 rear). Treadwell ranking fields (rank,
mileage, miles per dollar, ride and stopping ratings) are Discount Tire's own
estimates, as given. Store stock is the exact unit count per store; a store with
0 units can still say "Available as soon as <date>". Reviews are Discount Tire's
own, fully paged, with no reviewer names. Appointments are read only: Scavio
never books; slot start and end times are the store's local time
(YYYY-MM-DDTHH:MM, no time zone). Not available: the deals page text, road hazard and certificate
prices, financing, installation and fee amounts, the Treadwell chat, fleet
accounts, Tire Rack, price history (poll and store the answers), checkout and
booking. Failed calls and refused inputs are not charged; a not-found (an unknown
item, model, category, brand or store) is charged.

### [Vevor](https://scavio.dev/docs/vevor-search?utm_source=npm-mcp&utm_medium=package&utm_campaign=readme)

Vevor API for VEVOR (vevor.com, the tools and