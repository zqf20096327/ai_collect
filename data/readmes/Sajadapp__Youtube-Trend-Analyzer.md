![YouTube Trend Analyzer — from channel feeds to Persian Telegram reports](assets/trend-banner.svg)

[![Python 3.11+](https://img.shields.io/badge/Python-3.11%2B-3776ab)](requirements.txt) [![Stars](https://img.shields.io/github/stars/Sajadapp/Youtube-Trend-Analyzer?style=flat&color=ff8296)](https://github.com/Sajadapp/Youtube-Trend-Analyzer/stargazers) [![Last commit](https://img.shields.io/github/last-commit/Sajadapp/Youtube-Trend-Analyzer?color=0f766e)](https://github.com/Sajadapp/Youtube-Trend-Analyzer/commits/main/)

**Which videos are picking up views fastest, and what could you try next?** Track YouTube channels, rank recent uploads by views per hour, and get a Persian report in Telegram with audience reactions, possible hooks, and ideas for your next video.

[Quick start](#quick-start) · [Architecture](ARCHITECTURE.md) · [راهنمای فارسی](README-FA.md)

## Inside a report

<img src="assets/report.png" width="520" alt="Sample Persian report: 12,600 views in six hours, a curiosity hook, and a follow-up video idea">

*Local rendering of the [bot’s HTML formatter](services/notifier/card_formatter.py) with fictional data. Telegram may display it differently.*

The view count comes from YouTube. Velocity is the average since publication. The model estimates sentiment and suggests hooks from the metadata and sampled comments. Its score is a suggestion for editorial review, not a probability of going viral.

## How it works

```mermaid
flowchart TD
    A[Channel RSS feeds] --> B{Under 5 entries?}
    B -->|Yes| C[Add topic search results]
    B -->|No| D[Remove seen and stale videos]
    C --> D
    D --> E[Fetch YouTube stats and rank by views per hour]
    E --> F[Analyze metadata and comments with an LLM]
    F --> G[Validate with Pydantic]
    G --> H[(SQLite)]
    G --> I[Persian Telegram card]
```

RSS reduces search calls. YouTube Data API v3 is still needed for statistics and comments. See [the implementation map](ARCHITECTURE.md) for filtering, storage and delivery.

## Quick start

Use **Python 3.11+** and Git. For a live run, you need a YouTube Data API v3 key, a GapGPT account for the default model, and a Telegram bot with permission to post in the destination chat.

> **Network:** YouTube and Telegram connect directly unless `HTTP_PROXY` is set in the environment or `.env`. To keep using a local proxy after upgrading, set its URL explicitly (e.g. `socks5://127.0.0.1:1080` or `http://127.0.0.1:8080`). Environment variables take precedence. Model requests connect directly.

### 1. Install

```sh
git clone https://github.com/Sajadapp/Youtube-Trend-Analyzer.git
cd Youtube-Trend-Analyzer
python -m venv .venv
```

Activate with `.\.venv\Scripts\Activate.ps1` in PowerShell or `source .venv/bin/activate` in Bash. Then run:

```sh
python -m pip install -r requirements.txt
python main.py --help
python -m unittest discover -s tests
```

Help should list `once` and `scheduled`. Tests run offline with dummy settings.

### 2. Configure

Copy [`.env.example`](.env.example) to `.env` beside `main.py` or use the example below. Replace the placeholders and keep the file private. If upgrading from the old template, replace `ACTIVE_LLM_API_KEY` and `ACTIVE_LLM_MODEL` with the provider-specific settings below.

```dotenv
YOUTUBE_API_KEY=replace_me
LLM_PROVIDER=gemini
GEMINI_BASE_URL=https://api.gapgpt.app/v1
GEMINI_MODEL=deepseek-chat
GEMINI_API_KEYS=replace_with_gapgpt_key
TELEGRAM_BOT_TOKEN=replace_me
TELEGRAM_CHAT_ID=replace_me
TARGET_TOPICS=["video editing","filmmaking"]
TARGET_CHANNEL_IDS=[]
```

For channel monitoring, put channel IDs in the array, e.g. `["UC..."]`. With an empty list, discovery uses topic search. The `gemini` adapter sends requests to the configured OpenAI-compatible endpoint. Use a key issued for that endpoint. Review [settings](config/settings.py) before changing providers.

For OpenAI only, set `LLM_PROVIDER=openai` and `OPENAI_API_KEY`; the `GEMINI_*` settings are unnecessary. With `LLM_PROVIDER=gemini`, setting `OPENAI_API_KEY` enables a fallback that can send the same prompt to OpenAI if the first provider fails.

### 3. Run one cycle

```sh
python main.py --mode once
```

This contacts external services, uses API quota, and can send Telegram messages. Video metadata and sampled comments go to the model provider. A cycle can finish without a report if no new video meets the thresholds. Check the logs for `Notification sent` or `Notification FAILED`.

For recurring checks, run `python main.py --mode scheduled`. The default interval is 60 minutes; set `POLL_INTERVAL_MINUTES` to 5 or more to change it. Local state defaults to `data/trends.db`.

## License

The original project documentation specifies MIT. A standalone license file is pending.

Built by [Sajad Kazemi](https://github.com/Sajadapp) · [LinkedIn](https://www.linkedin.com/in/sajad-kazemi/)
