# 🌉 Gemini Web Bridge

### Extend your Gemini quota — use your Gemini Web + AI Studio quota in any coding agent

[![Bridge](https://img.shields.io/badge/bridge-gemini--web2api--go%20v4.34.1-blue)](https://github.com/zexadev/gemini-web2api-go)
[![License: MIT](https://img.shields.io/badge/license-MIT-green)](LICENSE)
[![MCP](https://img.shields.io/badge/MCP-stdio%20%7C%20zero--deps-purple)](#-connect-any-agent-two-ways)
[![Platforms](https://img.shields.io/badge/Windows%20%C2%B7%20Mac%20%C2%B7%20Linux-lightgrey)](#-quick-start-3-minutes)

<p align="center"><img src=".github/social-preview-nano.jpg" alt="Extend your Gemini quota — Gemini Web + AI Studio, inside any coding agent" width="100%"></p>

Your Gemini quota doesn't have to live only in the Gemini app and AI Studio tabs. This repo **extends your usable quota into your coding agent**: it bridges your signed-in **Gemini Web** session into a local OpenAI-compatible API (+ MCP server), so the models your plan already includes — **Gemini 4 Neon** on Pro, Hydrogen everywhere signed-in, Carbon on Ultra — answer inside OpenCode, Cline, Continue and friends.

Why this matters: **promotional Google AI Pro** (e.g. the 18-month Jio offer, student & carrier bundles) works in the Gemini app but is rejected by Antigravity/API clients — that quota was stranded. And since the bridge is just another OpenAI-compatible endpoint, you can **stack** it with your **AI Studio** free-tier quota in the same agent and switch pools whenever one throttles. Two pools, one agent. 🧮

```text
$ ./install.sh --opencode     # verified binary + secrets + config, ~1 min
$ ./start.sh                  # bridge up on 127.0.0.1:8083
$ ./scripts/check.sh --live   # [OK] live Neon reply received
$ opencode run --model gemini-web/gemini-4-neon "review this diff"

→ Neon answers. Your promo plan. In your agent. Done. ✨
```

---

## ⚡ Quick start (3 minutes)

```sh
git clone https://github.com/sparshsri2102-jpg/gemini-web-bridge.git
cd gemini-web-bridge
./install.sh --opencode     # --opencode is optional; see clients/
./start.sh
```

> **Windows:** run the commands above inside **WSL 2 (Ubuntu)**, or use **Docker Desktop** instead ([`docker-compose.yml`](docker-compose.yml)) — everything else is identical. macOS/Linux: as-is.

**One manual step:** import your browser session once.

1. In **Firefox**, sign in at [gemini.google.com](https://gemini.google.com) with your AI Pro account — confirm Neon is selectable there.
2. Open <http://127.0.0.1:8083/admin/> (token in `keys.env`) → **Cookie pool → + Import Cookie** → paste the `Cookie:` header from any gemini.google.com DevTools request.
3. `./scripts/check.sh --live` → pick `gemini-web/gemini-4-neon` in your agent. 🎉

> 📱 **No computer handy?** The whole flow also works on a phone (Termux + Android Firefox/Cookie-Editor) — optional guide: [`docs/PHONE_SETUP.md`](docs/PHONE_SETUP.md). Desktop (Windows · Mac · Linux) is the primary path — no phone required.

Prefer containers? `docker compose up -d` works too ([`docker-compose.yml`](docker-compose.yml)).

---

## 🎁 What you unlock

| Your plan | Models through the bridge |
|---|---|
| Free (signed in) | `gemini-4-hydrogen`, Flash routes |
| **Google AI Pro / promo** | **+ `gemini-4-neon`** (+ thinking), higher limits |
| Google AI Ultra | + `gemini-4-carbon`, highest limits |

Why promo plans qualify: Google already entitles the **web session** — only API-side clients refuse the subscription type. The bridge faithfully serves whatever your account can see in the app.
Details & quotas: [`docs/MODELS_AND_PLANS.md`](docs/MODELS_AND_PLANS.md).

### 🧮 Stack two quota pools in one agent

Your agent can hold **both** pools side by side — switch models when one throttles:

| Pool | Quota comes from | Endpoint in your agent | Unlocks |
|---|---|---|---|
| **Gemini Web** (this repo) | Your AI Pro / promo / Ultra web subscription | `http://127.0.0.1:8083/v1` (bridge) | **4 Neon**, 4 Hydrogen, (Ultra: 4 Carbon) |
| **AI Studio API** | Free-tier API quota on your Google account | `https://generativelanguage.googleapis.com/v1beta/openai/` | Whatever Gemini API models AI Studio lists for your key |

Separate limits, separate metering — your web subscription stops being stranded, and your AI Studio free tier covers overflow (or vice versa). Snippet: [`clients/ai-studio.md`](clients/ai-studio.md).

---

## 🔌 Connect any agent (two ways)

| Route | Best for | Setup |
|---|---|---|
| **OpenAI-compatible HTTP** — `http://127.0.0.1:8083/v1` | OpenCode, Cline/Roo, Continue, Cherry Studio, Open WebUI, any SDK | [`clients/`](clients/README.md) — ready snippets included |
| **MCP server** — zero-dependency Python, stdio | Claude Desktop, Cursor, Zed, MCP agents | [`mcp/`](mcp/README.md) — tools: `gemini_chat` · `gemini_models` · `gemini_health` |

Works with streaming, tool calling, and model reasoning (`reasoning_content`) — real agentic coding, not just chat.<sub> Set a 10-min client timeout; web replies can be slow.</sub>

---

## 🧭 How it works

```
coding agent ──OpenAI API──► bridge :8083 ──web protocol──► gemini.google.com
     ▲                            ▲   your imported cookie, Chrome TLS
     └── MCP server (optional) ───┘   entitlements from YOUR account
```

| Piece | Role |
|---|---|
| **Bridge binary** | Pinned upstream ([zexadev/gemini-web2api-go](https://github.com/zexadev/gemini-web2api-go)), checksum-verified by `install.sh` |
| **`install.sh`** | Binary + secrets + config in one command; idempotent; backs up before touching your OpenCode config |
| **Cookie import** | One-time paste of your browser session (no password stored, ever) |
| **MCP server** | Stdlib-only Python wrapping the same API for MCP clients |

Deep dive: [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md) · Step-by-step: [`docs/GETTING_STARTED.md`](docs/GETTING_STARTED.md)

---

## ✅ Good to know

- **Any machine, any agent** — Windows (WSL 2/Docker), macOS, Linux; OpenCode, Cline, Continue, Cursor, Claude Desktop (MCP), or plain OpenAI SDKs. One local endpoint serves them all.
- **No silent downgrades** — `strict_model` is on: if Google would swap Neon for a weaker model, you get a clean `429`, never a wrong-model answer.
- **Localhost-first** — binds `127.0.0.1`, API key + admin token required, prompts/replies never stored by the bridge.
- **Sessions self-renew** — the bridge rotates session cookies automatically; if one ever expires, re-export (30 s) — guide in [`docs/TROUBLESHOOTING.md`](docs/TROUBLESHOOTING.md).
- **Firefox > Chrome for export** — Chrome-bound sessions expire within hours; Firefox sessions auto-renew.
- **Offline-tested** — `tests/` covers the MCP server and installer merge with zero network.

```sh
./start.sh                 # start (idempotent)
./stop.sh                  # stop
./scripts/check.sh --live  # health + one live probe
python3 tests/test_mcp.py  # offline test suite
```

---

## 📚 Docs

[`GETTING_STARTED`](docs/GETTING_STARTED.md) · [`PHONE_SETUP`](docs/PHONE_SETUP.md) · [`MODELS_AND_PLANS`](docs/MODELS_AND_PLANS.md) · [`ARCHITECTURE`](docs/ARCHITECTURE.md) · [`TROUBLESHOOTING`](docs/TROUBLESHOOTING.md) · [`clients/`](clients/README.md) · [`mcp/`](mcp/README.md)

## ⚠️ Disclaimer — please read

Unofficial community project, not affiliated with Google. It automates the consumer Gemini web app using **your own** account, which may violate Google's Terms of Service and can lead to rate-limiting or account action. Use only your own accounts, keep rates low, never share cookies/keys, and never send secrets through it. Core bridge protocol credit: [zexadev/gemini-web2api-go](https://github.com/zexadev/gemini-web2api-go) (MIT).

## 📄 License

MIT — see [LICENSE](LICENSE). Upstream binary: MIT (its repo).

---

<sub>Built by <a href="https://github.com/sparshsri2102-jpg">Spywrites</a> — if this freed your promo plan, ⭐ the repo and share it with anyone stuck outside Antigravity. 💙</sub>
