<p align="center">
  <img src="docs/banner.svg" alt="TikTok Viral Factory" width="800">
</p>

<h1 align="center">TikTok Viral Factory</h1>

<p align="center">
  <b>Multi-Agent AI System that researches, scripts, produces, validates, and publishes TikTok Shop Affiliate videos — built for Indonesia.</b><br>
  <sub>8 AI Agents (1 Supervisor + 7 Workers) · LangGraph + SqliteSaver · Seedance via Fliq · ElevenLabs · FFmpeg (.ass Karaoke) · MCP Protocol</sub>
</p>

<p align="center">
  <a href="https://github.com/Vanszs/Tiktok-Agentic-Video/stargazers"><img src="https://img.shields.io/github/stars/Vanszs/Tiktok-Agentic-Video?style=for-the-badge&color=FF0050&logo=github" alt="Stars"></a>
  <a href="https://github.com/Vanszs/Tiktok-Agentic-Video/network/members"><img src="https://img.shields.io/github/forks/Vanszs/Tiktok-Agentic-Video?style=for-the-badge&color=25F4EE&logo=github" alt="Forks"></a>
  <a href="https://github.com/Vanszs/Tiktok-Agentic-Video/blob/main/LICENSE"><img src="https://img.shields.io/github/license/Vanszs/Tiktok-Agentic-Video?style=for-the-badge&color=white" alt="License"></a>
  <img src="https://img.shields.io/badge/Python-3.11+-blue?style=for-the-badge&logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/Tests-458%20passing-brightgreen?style=for-the-badge&logo=pytest&logoColor=white" alt="Tests">
  <img src="https://img.shields.io/badge/LangGraph-1.2+-orange?style=for-the-badge" alt="LangGraph">
</p>

<p align="center">
  <a href="#quick-start"><img src="https://img.shields.io/badge/Quick_Start-FF0050?style=for-the-badge" alt="Quick Start"></a>
  <a href="#architecture"><img src="https://img.shields.io/badge/Architecture-25F4EE?style=for-the-badge" alt="Architecture"></a>
  <a href="#compliance--pre-flight-gates"><img src="https://img.shields.io/badge/Pre--Flight_Gates-111827?style=for-the-badge" alt="Pre-Flight Gates"></a>
  <a href="plan.md"><img src="https://img.shields.io/badge/Full_Plan-white?style=for-the-badge" alt="Full Plan"></a>
</p>

---

<!-- TODO: Replace YOUR_REFERRAL_CODE with your Fliq referral code once signed up at https://letsfliq.com/login -->
<div align="center">

<a href="https://letsfliq.com/login?ref=YOUR_REFERRAL_CODE">
  <img src="https://letsfliq.com/icon.svg" alt="Fliq Icon" width="56" height="56">
</a>

<h2>🚀 Default Video Engine: Seedance via Fliq</h2>

<h1><strong>🎁 Get Your First Month ($9.9) FREE + 10% OFF!</strong></h1>

<p>
  BytePlus-compatible Seedance API (<code>dreamina-seedance-2-0-fast-260128</code>, <code>$0.05/sec</code>) wired out of the box as the default video model.<br>
  Sign up with our referral link to unlock your free first month ($9.9 value) + 10% off.
</p>

<p>
  <a href="https://letsfliq.com/login?ref=YOUR_REFERRAL_CODE"><img src="https://img.shields.io/badge/CLAIM_FREE_FIRST_MONTH_($9.9)_+_10%25_OFF-FF0050?style=for-the-badge&logo=zap&logoColor=white" alt="Claim Fliq Offer"></a>
  <a href="https://letsfliq.com/docs"><img src="https://img.shields.io/badge/FLIQ_API_DOCS-111827?style=for-the-badge&logo=readthedocs&logoColor=white" alt="Fliq Docs"></a>
</p>

</div>

---

## Table of Contents

- [What Is This](#what-is-this)
- [Architecture](#architecture)
- [Commercial Intelligence & Dynamic Ad Engine](#commercial-intelligence--dynamic-ad-engine)
- [Supported Niches (TikTok Shop ID)](#supported-niches-tiktok-shop-id)
- [Video & Audio Pipeline](#video--audio-pipeline)
- [Compliance & Pre-Flight Gates](#compliance--pre-flight-gates)
- [Tech Stack](#tech-stack)
- [Cost Breakdown (100 Videos/Month)](#cost-breakdown-100-videosmonth)
- [Quick Start](#quick-start)
- [CLI Reference](#cli-reference)
- [Environment Variables](#environment-variables)
- [MCP Bridge](#mcp-bridge)
- [Testing & Verification](#testing--verification)
- [Troubleshooting](#troubleshooting)
- [Project Structure](#project-structure)
- [Roadmap](#roadmap)
- [Contributing & License](#contributing--license)

---

## What Is This

**TikTok Viral Factory** is a production-hardened **8-agent LangGraph system** (all Phases 1–8 implemented, **458 passing tests**) that automates TikTok Shop Affiliate video production for the Indonesian market:

1. **Researches** products across 5 faceless-friendly niches with verified-scrape merge guards, price-tier detection, awareness stage derivation, and real objection mining.
2. **Strategizes** dynamic ad duration (`15s` / `28s` / `45s`), creative format, hook formula, WIB posting time, and comment trigger.
3. **Writes** 3 genuinely distinct A/B/C Indonesian scripts with modular tags, proof stacking, product-in-frame `<2s`, retention-loop chaining, and brand-free AI hero prompts.
4. **Guards** every variation via Supervisor QA (`BLOCKER` + `WARNING` checks, bounded retry loop with structured feedback, editorial winner selection).
5. **Optimizes** buyer-intent SEO captions (`150–300 chars`), subtype-safe tiered hashtags (no `#fyp` spam), and pinned-comment triggers — re-audited by a post-SEO gate.
6. **Produces** vertical `1080×1920` MP4s mixing stock clips, **Seedance via Fliq** (default) or **Kling v2.6 Pro**, **ElevenLabs `eleven_flash_v2_5`** voiceover, `.ass` karaoke subtitles (`MarginV=25%`), SFX mixing, BGM `sidechaincompress` ducking, `-14 LUFS` loudness normalization, and non-black cover thumbnails.
7. **Publishes / Exports** fail-closed bundles (`PF-01`..`PF-05`) with `cover_title.txt`, `pinned_comment.txt`, `metadata.json`, mandatory AIGC/commercial disclosures, and TikTok Content Posting API v2 chunked upload (`Idempotency-Key`, `429` retry, `poll_publish_status()`).
8. **Analyzes** KPI performance (`3s` thumbstop, `6s` hold, completion, `CTR`, `CVR`, `EPC`, `ROAS`, 7-day rolling `stock_fatigue`) with `<500 views` mutation suppression and `L0–L9` drop-off diagnosis.

> [!NOTE]
> Works completely offline in `--dry-run` mode with deterministic scripts, SEO, QA, and cost tracking (`$0.0000`). Add API keys in `.env` when ready for live LLM/video/voice generation.

---

## Architecture

Compiled LangGraph `StateGraph(AgentState)` ([`workflows/content_pipeline.py`](workflows/content_pipeline.py)) with optional `SqliteSaver` durable checkpointing (`thread_id=run_id`):

```text
                         USER (Typer + Rich CLI)
                                    │
                                    ▼
                        ┌───────────────────────┐
                        │   supervisor_init     │  assigns run_id
                        └───────────┬───────────┘
                                    ▼
                        ┌───────────────────────┐
                        │      researcher       │  scrape + merge-guard + objections
                        └───────────┬───────────┘
                                    ▼
                        ┌───────────────────────┐
                        │      strategist       │  5×4 matrix → 15s / 28s / 45s
                        └───────────┬───────────┘
                                    ▼
                  ┌────►┌───────────────────────┐
                  │     │     scriptwriter      │  3 A/B/C scripts + director fields
                  │     └───────────┬───────────┘
                  │                 ▼
     retry (≤2×)  │     ┌───────────────────────┐
   with [FAIL]    └─────┤       qa_gate         │  compliance + retention + winner idx
     feedback           └─────┬───────────┬─────┘
                              │ pass      │ fail after max retries → END (fail-closed)
                              ▼
                        ┌───────────────────────┐
                        │      seo_agent        │  150–300c + subtype tags + comment cue
                        └───────────┬───────────┘
                                    ▼
                        ┌───────────────────────┐
                        │     seo_qa_gate       │  re-checks claims, tags, bounds, bio-only
                        └─────┬───────────┬─────┘
                              │ pass      │ BLOCKER → END (never produces/publishes)
                              ▼
                        ┌───────────────────────┐
                        │       producer        │  winning var → Fliq/Kling + stock +
                        │                       │  ElevenLabs + .ass + amix + thumb
                        └───────────┬───────────┘
                                    ▼
                        ┌───────────────────────┐
                        │       publisher       │  PF-01..PF-05 → manual bundle / API v2
                        └───────────┬───────────┘
                                    ▼
                                   END

      ┌────────────────────────────────────────────────────────────┐
      │     MCP BRIDGE (stdio / streamable-http; sse deprecated)   │
      │   Client (consume external tools) ↔ Server (7 tools out)   │
      └────────────────────────────────────────────────────────────┘
```

### 8 Agents (1 Supervisor + 7 Workers)

| Agent | Module | Responsibility |
|---|---|---|
| **Supervisor** | [`agents/supervisor.py`](agents/supervisor.py) | Assigns `run_id`, audits **all** A/B/C variations, emits `[FAIL] Var X \| code \| defect \| fix`, checks `BUDGET_EXCEEDED`/`VIDEO_EMPTY`, selects `winning_variation_index` |
| **Research** | [`agents/researcher.py`](agents/researcher.py) | Derives `price_tier`, `awareness_stage`, `product_archetype`, `pain_scene`, `objections`; protects verified scraped `ProductData` via merge-guard; rejects unverified `trending_sounds` |
| **Strategy** | [`agents/strategist.py`](agents/strategist.py) | Maps `AwarenessStage × PriceTier × AdFormat` to hook formula, dynamic duration (`15s`/`28s`/`45s`), creative treatment, WIB posting slot, and `comment_trigger` |
| **Script Writer** | [`agents/scriptwriter.py`](agents/scriptwriter.py) | Generates 3 distinct A/B/C scripts with `DurationProfile` beats, product `<2s`, subtype-aware copy/stock queries, `modular_tags`, `proof_types`, `comment_cue`, and post-LLM self-repair |
| **SEO** | [`agents/seo_agent.py`](agents/seo_agent.py) | Enforces `150–300` char captions (front-loaded `90c` hook + `comment_trigger` + CTA + AIGC marker), subtype-safe tiered hashtags, strips `#fyp`/`#foryou`/`#foryoupage`/`bio_link` |
| **Producer** | [`agents/producer.py`](agents/producer.py) | Consumes winning variation, tracks per-model AI cost vs `monthly_budget_usd`, writes `.ass` karaoke subtitles, mixes audio/SFX/BGM ducking/`-14 LUFS`, deduplicates AIGC badge, checks dark thumbnails |
| **Publisher** | [`agents/publisher.py`](agents/publisher.py) | Runs `PF-01`..`PF-05` pre-flight gates, blocks with `BLOCKED.txt` on hard failure, exports manual bundle (`cover_title.txt`, `pinned_comment.txt`, `metadata.json`), or uploads via API v2 |
| **Analytics** | [`agents/analytics.py`](agents/analytics.py) | Computes `CVR`, `EPC`, `ROAS`, rolling 7-day `stock_fatigue`, `L0–L9` drop-off map, `P1/P2/P3` mutation table; **hard-suppresses mutations below 500 views** |

---

## Commercial Intelligence & Dynamic Ad Engine

### Price Tiers → Dynamic Duration Profiles

| `PriceTier` | IDR Band | Duration | Beats | Creative Psychology |
|---|---|---:|---:|---|
| `impulse` | `≤ Rp50.000` | **15s** | 4 (`L0–L3`) | Price anchor, fast visual proof, low-risk try |
| `mid` | `Rp50.001 – Rp150.000` | **28s** | 7 (`L0–L6`) | Hook → problem → AI hero → proof → value → CTA |
| `consideration` | `Rp150.001 – Rp500.000` | **28s** | 7 (`L0–L6`) | Objection crush, texture/spec proof, fit framing |
| `high_ticket` | `> Rp500.000` | **45s** | 10 (`L0–L9`) | Spec contrast, durability, **honest disqualifier** (`L7`), softer CTA (`L9`) |

### Eugene Schwartz Awareness Matrix & Ad Formats

- **5 `AwarenessStage` values:** `unaware` · `problem_aware` · `solution_aware` · `product_aware` · `most_aware`
- **5 `AdFormat` values:** `problem_demo` · `pov` · `myth_bust` · `asmr_macro` · `comparison`
- **6 `HookFormula` values:** `bold_statement` · `curiosity_gap` · `social_proof` (blocked when `rating == 0 and sold_count == 0`) · `pattern_interrupt` · `negative_hook` · `before_after` (blocked on faceless high-risk niches)
- **Modular testing tags** saved on every `ScriptVariation`: `modular_tags` (`hook`, `angle`, `proof`, `cta`, `format`, `duration_profile`), `proof_types`, and `comment_cue`.

---

## Supported Niches (TikTok Shop ID)

Configured via the open-closed registry in [`config/niches.py`](config/niches.py), with automatic subtype detection (`cleaning`, `keyboard_desk`, `makeup`, `food_beverage`, `sunscreen`/`skincare`) so copy, stock queries, and hashtags stay relevant:

| Niche ID | ID Demand | Typical Comm % | Compliance Risk | AI Hero + Stock Fit | Posting Windows (WIB) |
|---|---|---:|---|---|---|
| `beauty_skincare` | Very High (saturated) | 5–15% mass; 15–25% launch | **high** (BPOM strict) | Good (liquid/tube hero) | 12:00–13:00, 19:00–21:00 |
| `fashion_accessories` | Very High | 8–18% | **low** | High (flat-lay, orbit pan) | 11:30–13:00, 18:30–22:00 |
| `home_living` | High (repeat utility) | 5–15% | **low** | **Very High** (best faceless fit) | 07:00–08:30, 12:00–13:30, 19:30–21:30 |
| `tech_gadgets` | High (higher AOV) | 1–8% mall; 8–15% accs | **medium** (spec/IP claims) | High (macro tabletop) | 12:00–13:00, 19:00–22:00 |
| `health_wellness` | Medium-High | 10–20% | **high** (BPOM/Depkes strict) | Medium (abstract/bottle/jar) | 06:30–08:00, 12:00–13:00, 20:00–21:00 |

---

## Video & Audio Pipeline

```text
Stock Footage (Pixabay / Pexels)   AI Product Hero (Default: Fliq)   FFmpeg Post-Production
─────────────────────────────────  ───────────────────────────────   ──────────────────────────
Vertical-first search + dedup      Seedance 2.0 Fast ($0.05/sec)     Per-beat clip trimming
Subtype-aware unique queries       Kling v2.6 Pro ($0.07/sec opt.)   .ass karaoke (MarginV 25%)
Fallback: zoompan hero image       Brand-free + label-lock prompt    sidechaincompress ducking
                                   Idempotency cache + retry split   loudnorm (-14 LUFS)
                                   No retry on ambiguous POST 5xx    is_frame_dark() thumb retry
```

- **No `ffmpeg-python` dependency:** [`tools/ffmpeg_tools.py`](tools/ffmpeg_tools.py) invokes the system `ffmpeg`/`ffprobe` binaries directly via `subprocess.run(argv, shell=False)` with `expansion=none` and safe filter-path escaping.
- **No double-billing:** Paid video/TTS calls generate deterministic SHA-256 `make_idempotency_key()` cache entries and never auto-retry ambiguous `POST >= 500` / timeout responses.
- **Single AIGC badge:** `Visual dibantu AI` is rendered once at `y=h*0.14` strictly when `kling_shots_used` is non-empty (stripped automatically when AI shots fail or are skipped for budget).

---

## Compliance & Pre-Flight Gates

Every video runs through [`tools/validators.py`](tools/validators.py) and `preflight_check_package()` ([`agents/publisher.py`](agents/publisher.py)) before export or TikTok API v2 upload:

| Code | Gate | Behavior |
|---|---|---|
| `PF-01_MEDIA_INVALID` | File exists, non-empty, `ffprobe` confirms video stream (required in `auto_post=True`) | Hard block → `BLOCKED_COMPLIANCE` |
| `PF-02_AIGC_MISSING` | `is_commercial_content is True`; when AI shots used, `is_aigc_disclosed` **and** AI marker in caption/overlays | Hard block → `BLOCKED_COMPLIANCE` |
| `PF-03_COMPLIANCE_BLOCKED` | `ComplianceReport.passed` (zero BPOM/TikTok Shop ID banned medical/exaggeration claims) | Hard block → `BLOCKED_COMPLIANCE` |
| `PF-04_CAPTION_BOUNDS` | Caption `150–300 chars`, zero `#fyp`/`#foryou`/`#foryoupage`/`#fypシ` (tags or caption), no `bio_link` / `link di bio` | Hard block → `BLOCKED_COMPLIANCE` |
| `PF-05_AFFILIATE_URL_INVALID` | Affiliate URL empty (manual Showcase tag) or valid `https://` URL | Hard block → `BLOCKED_COMPLIANCE` |

Additional safeguards:
- **Clipping Copyright Gate:** `python main.py clip` refuses to download without explicit `--i-have-permission` (UU No. 28/2014 / DMCA warning).
- **Analytics Sample-Size Guard:** When `total_views < 500`, `mutation_table` is emptied (`sample_size_sufficient=False`) and only a directional-only note is emitted.
- **Blocked Export Safety:** Hard-blocked packages never write a publish-ready bundle — only `BLOCKED.txt` with exact PF failure codes.

---

## Tech Stack

| Layer | Technology | Notes |
|---|---|---|
| **Orchestration** | LangGraph `1.2+` + `langgraph-checkpoint-sqlite` | Cyclic QA retry, `seo_qa_gate`, durable `SqliteSaver` |
| **LLM** | OpenAI-compatible (`gpt-6-luna` default) | Works with OpenAI, DeepSeek, Gemini, Groq, Ollama (`localhost` keyless) |
| **AI Video (Default)** | **Seedance via Fliq** (`api.letsfliq.com/api/v3`) | BytePlus-compatible HTTP client; `$0.05/sec` fast, `$0.08/sec` std — [claim $9.9 free + 10% off](https://letsfliq.com/login?ref=YOUR_REFERRAL_CODE) |
| **AI Video (Optional)** | Kling v2.6 Pro (`fal.ai`) | `--video-provider kling`, `$0.07/sec` (audio off) |
| **AI Image Fallback** | `fal-ai/flux/schnell` (`fal.ai`) | Replaces shut-down `dall-e-3` |
| **Stock Footage** | Pixabay + Pexels | Free HD stock search with atomic download & dedup |
| **Voiceover** | ElevenLabs `eleven_flash_v2_5` | `$0.04/1k chars`, `language_code="id"`, `convert_with_timestamps` |
| **Transcription** | `faster-whisper` `large-v3-turbo` (`int8`, `id`) | High Indonesian accuracy, fits 4GB RTX 3050 VRAM |
| **Background Removal** | `rembg` (`birefnet-general`, MIT) | Cached session, commercial-safe clean product cutouts |
| **Video Engine** | System `ffmpeg` / `ffprobe` (`libass`) | `.ass` karaoke, `sidechaincompress`, `loudnorm -14 LUFS`, `shell=False` |
| **Web Search & Scrape** | Tavily / Serper (DDG fallback) + `httpx` / `bs4` | Product enrichment; handles DDG HTTP 202 rate-limits cleanly |
| **Protocol** | MCP `>=1.29,<2.0` (`streamable-http` default) | External tool client + 7-tool server (`stdio` / `streamable-http`) |
| **CLI & Packaging** | Typer + Rich + Pydantic Settings + `pyproject.toml` (`uv`) | Isolated dependency lock ready, 47 typed settings |

---

## Cost Breakdown (100 Videos/Month)

Assumes 5s AI hero shot + ~400-char Indonesian voiceover per video:

| Service | Seedance Fast (Default) | Kling v2.6 Pro (Optional) |
|---|---:|---:|
| AI Video (100 × 5s hero shots) | **$25.00** (`$0.05/s`) | **$35.00** (`$0.07/s`) |
| ElevenLabs `eleven_flash_v2_5` (~40k chars) | **~$1.60** (`$0.04/1k`) | **~$1.60** (`$0.04/1k`) |
| LLM API (`gpt-6-luna` / equiv.) | **~$3–5** | **~$3–5** |
| Pixabay / Pexels / FFmpeg / `rembg` | **$0.00** | **$0.00** |
| **Estimated Monthly Total** | **~$30–32/mo** | **~$40–42/mo** |

> Both options sit safely under the default `MONTHLY_BUDGET_USD=50.0` cap. When projected spend exceeds budget, `producer` skips paid AI shots and falls back to stock/static zoompan hero visuals.

---

## Quick Start

### Prerequisites

- **Python 3.11+**
- **FFmpeg & FFprobe** installed (`ffmpeg -version`, `libass` enabled recommended)
- **Node.js** (optional, used by `yt-dlp` EJS runtime for clipping)
- API keys for live mode (none required for `--dry-run`)

### 1. Clone & Install

Recommended with [`uv`](https://docs.astral.sh/uv/) (isolated venv, avoids global pip conflicts):

```bash
git clone https://github.com/Vanszs/Tiktok-Agentic-Video.git
cd Tiktok-Agentic-Video
uv sync
```

Alternative with `pip`:

```bash
python3 -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
```

### 2. Configure Environment

```bash
cp .env.example .env
# Edit .env with your API keys (see Environment Variables below)
```

### 3. Smoke Test (Zero Cost, Offline)

```bash
python main.py niches
python main.py create --product "Sunscreen SPF 50" --niche beauty_skincare --dry-run
python -m pytest -q
```

---

## CLI Reference

| Command | Example | Description |
|---|---|---|
| `create` | `python main.py create --product "Sunscreen SPF 50" --niche beauty_skincare --dry-run` | Run full faceless LangGraph pipeline. Flags: `--target`, `--source-url`, `--video-provider fliq_seedance\|kling`, `--dry-run/--no-dry-run` |
| `batch` | `python main.py batch --niche home_living --products "Sikat Botol,Rak Dapur" --max-budget 10 --dry-run` | Process multiple products with per-item error isolation, retries, cumulative spend cap, and cost logging |
| `clip` | `python main.py clip --url "https://youtube.com/watch?v=..." --count 3 --i-have-permission` | Download & transcribe clips. **Refuses to run without `--i-have-permission`** |
| `niches` | `python main.py niches` | Print Rich table of all 5 registered niches, commission %, risk, and WIB windows |
| `costs` | `python main.py costs --month 2026-12` | Show monthly spend summary from `output/cost_log.jsonl` (optional `--budget`) |
| `mcp-serve` | `python main.py mcp-serve --transport streamable-http --port 3001` | Expose all 7 pipeline tools via MCP (`stdio` \| `streamable-http`; `sse` deprecated) |
| `chat` | `python main.py chat --niche home_living --dry-run` | Interactive prompt loop (`create <product>` or `quit`/`exit`) |

### Output Layout

```text
output/
├── <run_id>_final.mp4         # Composed 1080×1920 MP4 (live mode)
├── <run_id>_subtitles.ass     # Grouped karaoke ASS subtitles (MarginV 25%)
├── <run_id>_thumb.jpg         # Non-black cover thumbnail (0.5 / 1.5 / 3.0s)
├── cache/                     # Idempotency JSON cache for paid API calls
├── <pkg_dir>/
│   ├── caption.txt            # 150–300 char SEO caption + AIGC/affiliate marker
│   ├── hashtags.txt           # Subtype-safe tiered hashtags (no #fyp)
│   ├── cover_title.txt        # Clean 2–4 word product title (no "Variasi A")
│   ├── pinned_comment.txt     # Comment trigger + Keranjang Kuning reminder
│   ├── schedule.json          # WIB posting slot & metadata
│   ├── metadata.json          # Disclosures, status, CTA channel, publish_id
│   └── BLOCKED.txt            # Written INSTEAD of bundle when PF-* blocks
├── cost_log.jsonl             # Append-only per-run API spend log
└── dedup_state.json           # Atomic DeduplicationTracker state
```

---

## Environment Variables

All **47 typed settings** live in [`config/settings.py`](config/settings.py) and are documented in [`.env.example`](.env.example). Key groups:

| Group | Variables | Default |
|---|---|---|
| **LLM** | `OPENAI_BASE_URL`, `OPENAI_API_KEY`, `LLM_MODEL`, `LLM_TEMPERATURE`, `LLM_TIMEOUT`, `LLM_MAX_RETRIES`, `DEFAULT_NICHE` | `gpt-6-luna`, `0.7`, `60s`, `2`, `beauty_skincare` |
| **Video (Default: Fliq)** | `VIDEO_PROVIDER`, `FLIQ_API_KEY`, `FLIQ_BASE_URL`, `FLIQ_MODEL`, `FLIQ_REFERRAL_CODE` | `fliq_seedance`, `dreamina-seedance-2-0-fast-260128` |
| **Video (Fallback: Kling)** | `FAL_KEY`, `KLING_MODEL`, `KLING_DEFAULT_DURATION`, `KLING_MAX_RETRIES` | `fal-ai/kling-video/v2.6/pro/image-to-video`, `5`, `2` |
| **Voice & Whisper** | `ELEVENLABS_API_KEY`, `ELEVENLABS_VOICE_ID`, `ELEVENLABS_MODEL`, `WHISPER_MODEL`, `WHISPER_COMPUTE_TYPE`, `WHISPER_LANGUAGE`, `WHISPER_USE_GPU` | `eleven_flash_v2_5`, `large-v3-turbo`, `int8`, `id`, `false` |
| **Stock, Search & Image** | `PIXABAY_API_KEY`, `PEXELS_API_KEY`, `SEARCH_PROVIDER`, `TAVILY_API_KEY`, `SERPER_API_KEY`, `AI_IMAGE_MODEL`, `REMBG_MODEL` | `ddg`, `fal-ai/flux/schnell`, `birefnet-general` |
| **FFmpeg & Subtitles** | `FFMPEG_PATH`, `VIDEO_WIDTH`, `VIDEO_HEIGHT`, `VIDEO_FPS`, `SUBTITLE_FONT_PATH`, `SUBTITLE_FONT_SIZE`, `SUBTITLE_COLOR`, `SUBTITLE_BORDER_COLOR` | `ffmpeg`, `1080×1920 @ 30fps`, `48` |
| **TikTok, MCP & Budget** | `TIKTOK_CLIENT_KEY`, `TIKTOK_CLIENT_SECRET`, `TIKTOK_REDIRECT_URI`, `MCP_SERVERS`, `MONTHLY_BUDGET_USD`, `OUTPUT_DIR`, `LOG_LEVEL` | `50.0`, `./output`, `INFO` |

---

## MCP Bridge

### Expose Pipeline Tools (Server)

```bash
python main.py mcp-serve --transport streamable-http --port 3001
```

Exposes 7 callable tools with automatic Pydantic payload coercion & JSON serialization ([`mcp_bridge/server.py`](mcp_bridge/server.py)):
`research_product` · `generate_strategy` · `write_script` · `optimize_seo` · `create_video` · `publish_video` · `run_full_pipeline`.

### Consume External MCP Servers (Client)

Set `MCP_SERVERS` in `.env` using `name|transport|target` (comma-separated, `shlex.split` safe for quoted args):

```env
MCP_SERVERS=playwright|stdio|npx @playwright/mcp@latest,search|streamable-http|http://localhost:3002/mcp
```

---

## Testing & Verification

```bash
# Full TDD suite (458 tests, 0 warnings)
python -m pytest -q

# Verbose per module
python -m pytest tests/test_commercial_intel.py tests/test_agents_planning.py tests/test_agents_execution.py -v
```

Coverage spans 13 test modules: `test_settings`, `test_schemas`, `test_llm`, `test_niches`, `test_validators`, `test_mcp_bridge`, `test_tools_core` (incl. real FFmpeg compose/ducking/ASS/thumbnail smoke tests), `test_tools_external`, `test_fliq_video`, `test_commercial_intel`, `test_agents_planning`, `test_agents_execution`, and `test_workflows_cli`.

---

## Troubleshooting

| Symptom | Cause / Fix |
|---|---|
| `Unknown niche '...'` (exit 1) | Use one of the 5 registered IDs (`python main.py niches`) or register a custom `NicheProfile` via `config.niches.register_niche()`. |
| `OPENAI_API_KEY` error on non-local URL | Set `OPENAI_API_KEY` in `.env`, or point `OPENAI_BASE_URL` at `http://localhost:11434/v1` (Ollama keyless local allowed). |
| `clip` exits with copyright error | Add `--i-have-permission` only when you own the content or hold written license. |
| `yt-dlp` YouTube JS challenge fails | Install `yt-dlp[default]` and ensure `node` (or `deno>=2.0`) is on `PATH`. |
| `rembg` slow on first run | Downloads `birefnet-general` weights once, then reuses cached `new_session()`. |
| `SSE transport is deprecated` warning | Switch to `--transport streamable-http` (remote) or `--transport stdio` (local). |
| Global `pip` dependency conflicts | Run inside an isolated venv using `uv sync` with `pyproject.toml`. |
| `BLOCKED.txt` written instead of bundle | Inspect listed `PF-01`..`PF-05` codes (missing media, missing AIGC marker, banned claim, caption length/`#fyp`/`bio_link`, or non-HTTPS affiliate URL). |

---

## Project Structure

```text
Tiktok-Agentic-Video/
├── agents/                  # 8 LangGraph agents (supervisor + 7 workers)
│   ├── analytics.py         # KPI diagnostics, 7d stock fatigue, <500v suppression
│   ├── producer.py          # Winner routing, budget cap, ASS, amix, thumb retry
│   ├── publisher.py         # PF-01..PF-05 hard gates, BLOCKED.txt, API v2
│   ├── researcher.py        # Price tier, awareness, archetype, merge-guard
│   ├── scriptwriter.py      # Dynamic 15s/28s/45s, subtype copy, self-repair
│   ├── seo_agent.py         # 150–300c bounds, subtype tags, comment trigger
│   ├── strategist.py        # 5×4 matrix, AdFormat, hook & duration selection
│   └── supervisor.py        # All-variant QA, [FAIL] feedback, winner scoring
├── config/
│   ├── niches.py            # 5-niche registry (NicheProfile, label-lock templates)
│   ├── prompts/templates.py # Code-synced system prompts for all 8 agents
│   └── settings.py          # Pydantic settings (47 typed fields)
├── mcp_bridge/              # client.py, discovery.py, server.py, tool_adapter.py
├── models/schemas.py        # 18 BaseModel schemas + 11 Enums
├── tools/                   # fliq_video, kling_video, elevenlabs_tts, ffmpeg_tools,
│                            # image_search, web_search, background_removal, whisper_tools,
│                            # yt_downloader, tiktok_tools, hook_formulas, cost_tracker,
│                            # dedup_tracker, validators
├── utils/                   # llm.py (keyed cache + structured output), file_handler.py
├── workflows/               # content_pipeline, faceless_pipeline, clipping_pipeline, batch_pipeline
├── tests/                   # 13 TDD pytest modules (458 tests passing)
├── fonts/                   # Optional custom .ttf fonts for overlays/subtitles
├── sfx/                     # Optional SFX files (<sfx_type>.mp3 / .wav)
├── output/                  # Generated media, bundles, cost_log.jsonl, dedup_state.json
├── main.py                  # Typer + Rich CLI entry point
├── pyproject.toml           # PEP 621 deps, uv-ready, pytest config
├── requirements.txt         # Mirrors pyproject.toml floors
├── .env.example             # Documented template for all 47 settings
└── plan.md                  # Architecture & implementation plan
```

---

## Roadmap

- [x] Phase 1: Foundation hardening (`settings.py`, `niches.py`, `llm.py`, `schemas.py`, `validators.py`)
- [x] Phase 2: MCP Bridge (`client`, `server`, `tool_adapter`, `discovery`)
- [x] Phase 3: Core & external tools (Fliq Seedance, Kling v2.6, ElevenLabs v2.5, FFmpeg `.ass` + ducking + `loudnorm`, `rembg`, `faster-whisper`, `yt-dlp`, Tavily/Serper)
- [x] Phase 4: 8 Agents + commercial intelligence (`PriceTier`, `AwarenessStage`, `AdFormat`, dynamic `15s/28s/45s`, winner selection, post-SEO gate)
- [x] Phase 5: LangGraph workflows (`SqliteSaver` checkpointing, faceless, permission-gated clipping, isolated batch)
- [x] Phase 6: Typer + Rich CLI (`create`, `batch`, `clip`, `niches`, `costs`, `mcp-serve`, `chat`)
- [x] Phase 7: TikTok export bundles (`cover_title.txt`, `pinned_comment.txt`, `BLOCKED.txt`) & API v2 chunked upload + `poll_publish_status()`
- [x] Phase 8: Documentation sync (`plan.md`, `README.md`) & 458-test TDD suite
- [ ] Live production scaling (bundled `.ttf` / SFX pack, web monitoring dashboard, live TikTok Creative Center sound sync)

---

## Contributing

PRs welcome. High-leverage areas:

- **More niches & subtypes** in `config/niches.py` and `agents/seo_agent.py`
- **Bundled OFL fonts & royalty-free SFX pack** under `fonts/` and `sfx/`
- **Live TikTok Creative Center** commercial-sound integration
- **Lightweight web dashboard** for run history, `cost_log.jsonl`, and A/B/C analytics

---

## License

MIT — do whatever you want with it.

<p align="center">
  <b>If this helps you scale TikTok Shop Affiliate, drop a star.</b><br>
  <a href="https://github.com/Vanszs/Tiktok-Agentic-Video/stargazers">
    <img src="https://img.shields.io/badge/Star_this_repo-FF0050?style=for-the-badge&logo=github" alt="Star">
  </a>
</p>

<p align="center">
  <sub>Built with LangGraph in Indonesia · Default video powered by <a href="https://letsfliq.com/login?ref=YOUR_REFERRAL_CODE">Seedance via Fliq ($9.9 first month free + 10% off)</a></sub>
</p>
