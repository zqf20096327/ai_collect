<div align="center">

# 🧭 StarTok

**Turn your messy GitHub Stars into a self-updating, LLM-curated knowledge map — in one clean `README.md`.**

[![License](https://img.shields.io/badge/License-Apache_2.0-blue?style=flat-square)](LICENSE)
[![Python](https://img.shields.io/badge/Python-3.10%2B_Stdlib_Only-3776AB?style=flat-square&logo=python&logoColor=white)](.github/scripts/startok.py)
[![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-Every_3_Days-2088FF?style=flat-square&logo=githubactions&logoColor=white)](.github/workflows/sync-stars.yml)
[![LLM](https://img.shields.io/badge/LLM-Any_OpenAI--Compatible-10A37F?style=flat-square)](#llm-provider-presets)

English | [简体中文](README.zh-CN.md) | [Full Real-World Showcase](examples/researchtok_showcase.md) | [Compact Sample (EN)](examples/sample_output.md)

</div>

---

## ✨ Why StarTok?

Every researcher and developer stars hundreds of repos—and never looks at 90% of them again. Default GitHub Star Lists are manual, flat, and quickly go stale: you forget which arXiv repos finally released code, which projects are still actively updated, and what big-picture trends connect your stars.

**StarTok** turns any GitHub user's Stars into a **living, single-README knowledge map** powered by GitHub Actions and any OpenAI-compatible LLM (including Google AI Studio's free Gemini tier):

- **🧠 Automatic Multi-Level Taxonomy & Domain Takeaways**: On your first run, StarTok analyzes all your stars and automatically builds a tailored **Pillars → Modules → Fine-Grained Topics** hierarchy, plus **Macro Trends** and **💡 Domain Takeaways** tailored to your focus.
- **🔄 Hands-Free 3-Day Incremental Sync**: Every 3 days via GitHub Actions, StarTok pulls new stars, drops unstarred repos, refreshes last-push dates, re-sorts tables, and calls the LLM **only for newly starred repos** (preserving all your curated notes and takeaways).
- **🕵️ Smart Code-Release Watchlist**: Automatically inspects each repo's real file tree & code size to distinguish **`✅ Open`** vs **`⏳ Pending` (README-only / empty `__init__.py` stubs)** vs **`🌐 Web Only`** vs **`📚 Awesome / 🧩 Skill / 📄 Template`**. Whenever an author finally pushes code to a placeholder paper repo, StarTok **automatically flips it to `✅ Open`** and removes it from your pending watchlist!
- **🔗 Auto Website + Paper/arXiv + Repo Buttons**: Project titles link directly to the official Project Page / Website (parsed from `homepageUrl` and README headers, including nested badges), while the right column renders clean vertically stacked **`Paper`** (arXiv / CVF / OpenReview / DOI) and **`Repo`** buttons.
- **🎨 Crisp, Zero-Wrap GitHub Table Design**: Compact `<small>` HTML tables with explicit column widths, `nowrap` cells, `.` date formatting (`2026.12.15`), and vertically stacked `18px` badges—zero ugly mid-word wraps and zero horizontal scrollbars.
- **🪶 Zero Dependencies & Graceful Zero-Key Mode**: Pure Python 3.10+ stdlib (`urllib`, `json`, `re`). Even without any LLM API key, StarTok still syncs dates, checks open-source status, extracts website/paper links, and groups repos cleanly.

---

## 👀 Visual Preview

Every fine-grained topic renders in a clean, compact, zero-wrap table sorted by **last repository update**:

<table width="100%">
<thead><tr>
<th align="left" width="20%" nowrap><small>Project</small></th>
<th align="left" width="51%"><small>Highlights</small></th>
<th align="center" width="12%" nowrap><small>Updated / Starred</small></th>
<th align="center" width="8%" nowrap><small>Status</small></th>
<th align="center" width="9%" nowrap><small>Links</small></th>
</tr></thead>
<tbody>
<tr>
<td align="left"><small><a href="https://vgg-t.github.io/"><b>vggt</b></a><br><sub>facebookresearch</sub></small></td>
<td align="left"><small>[CVPR'25 Best Paper] Feed-forward visual geometry foundation model predicting cameras, depth, and point maps in one pass</small></td>
<td align="center" nowrap><small><code>2026.08.15</code><br><sub>★ 2026.02.08</sub></small></td>
<td align="center" nowrap><small>✅ Open</small></td>
<td align="center" nowrap><a href="https://arxiv.org/abs/2503.11651"><img src="https://img.shields.io/badge/Paper-B31B1B?style=flat-square&logo=arxiv&logoColor=white" height="18" alt="Paper"></a><br><a href="https://github.com/facebookresearch/vggt"><img src="https://img.shields.io/badge/Repo-24292F?style=flat-square&logo=github&logoColor=white" height="18" alt="Repo"></a></td>
</tr>
<tr>
<td align="left"><small><a href="https://wang-pengfei.github.io/WorldMirror3_page/"><b>WorldMirror-3</b></a><br><sub>Wang-pengfei</sub></small></td>
<td align="left"><small>Scalable 3D reconstruction from unordered images and streaming video (WorldMirror 3 &amp; Delta3R)</small></td>
<td align="center" nowrap><small><code>2026.12.21</code><br><sub>★ 2026.12.21</sub></small></td>
<td align="center" nowrap><small>⏳ Pending</small></td>
<td align="center" nowrap><a href="https://arxiv.org/abs/2612.30758"><img src="https://img.shields.io/badge/Paper-B31B1B?style=flat-square&logo=arxiv&logoColor=white" height="18" alt="Paper"></a><br><a href="https://github.com/Wang-pengfei/WorldMirror-3"><img src="https://img.shields.io/badge/Repo-24292F?style=flat-square&logo=github&logoColor=white" height="18" alt="Repo"></a></td>
</tr>
</tbody>
</table>

Explore a **full-scale real-world showcase** rendered from live GitHub Stars in **[examples/researchtok_showcase.md](examples/researchtok_showcase.md)** (8 pillars · 25 modules · 77 fine-grained topics + domain takeaways + pending code-release watchlist), or check the compact English snippet in [examples/sample_output.md](examples/sample_output.md).

---

## 🚀 3-Minute Quick Start

### Step 1: Create Your Own Repository
Click **Use this template** (or **Fork**) at the top right of [`Nova-chen151/StarTok`](https://github.com/Nova-chen151/StarTok) to create your own repository (public or private—both work!).

### Step 2: Configure LLM API (Recommended: Free Gemini Tier)
Go to your repository's **Settings → Secrets and variables → Actions**:

1. Under **Secrets → New repository secret**, add:
   - `LLM_API_KEY`: Your API key (leave unset if you want Zero-Key Mode)
2. Under **Variables → New repository variable**, add:
   - `LLM_BASE_URL` & `LLM_MODEL` from the table below:

<a id="llm-provider-presets"></a>

<table width="100%">
<thead><tr>
<th align="left" width="24%" nowrap><small>Provider</small></th>
<th align="left" width="42%"><small><code>LLM_BASE_URL</code></small></th>
<th align="left" width="34%"><small><code>LLM_MODEL</code> (comma-separated fallback)</small></th>
</tr></thead>
<tbody>
<tr>
<td align="left" nowrap><small><b>Google AI Studio (Free)</b> ⭐</small></td>
<td align="left"><small><code>https://generativelanguage.googleapis.com/v1beta/openai</code></small></td>
<td align="left"><small><code>gemini-3.8-flash,gemini-3.5-flash-lite</code></small></td>
</tr>
<tr>
<td align="left" nowrap><small><b>OpenAI</b></small></td>
<td align="left"><small><code>https://api.openai.com/v1</code></small></td>
<td align="left"><small><code>gpt-4.1-mini,gpt-4o-mini</code></small></td>
</tr>
<tr>
<td align="left" nowrap><small><b>DeepSeek</b></small></td>
<td align="left"><small><code>https://api.deepseek.com/v1</code></small></td>
<td align="left"><small><code>deepseek-chat</code></small></td>
</tr>
<tr>
<td align="left" nowrap><small><b>SiliconFlow</b></small></td>
<td align="left"><small><code>https://api.siliconflow.cn/v1</code></small></td>
<td align="left"><small><code>Qwen/Qwen2.5-7B-Instruct</code></small></td>
</tr>
<tr>
<td align="left" nowrap><small><b>OpenRouter</b></small></td>
<td align="left"><small><code>https://openrouter.ai/api/v1</code></small></td>
<td align="left"><small><code>google/gemini-2.5-flash</code></small></td>
</tr>
<tr>
<td align="left" nowrap><small><b>Local / Campus Gateway</b></small></td>
<td align="left"><small><code>http://localhost:11434/v1</code> (or campus URL)</small></td>
<td align="left"><small>Any supported model ID</small></td>
</tr>
</tbody>
</table>

### Step 3: Trigger Your First Build!
1. Open the **Actions** tab in your new repository and enable workflows if prompted.
2. Select **StarTok Auto Sync → Run workflow** (check `test_llm` if you want to verify your LLM key in the logs).
3. Wait ~1–2 minutes—your `README.md` will automatically transform into your personal knowledge map, and will stay up to date **every 3 days at 02:00 UTC**!

---

## ⚙️ Optional Configuration Variables

Set any of these under **Settings → Secrets and variables → Actions → Variables**:

| Variable | Default | Description |
| :--- | :--- | :--- |
| `README_LANG` | `zh` | Output language: `zh` (Chinese) or `en` (English) |
| `SORT_BY` | `pushed` | Table sort order: `pushed` (last repo commit) or `starred` (star date) |
| `OUTPUT_FILE` | `README.md` | Output file path (e.g. set to `STARS.md` to keep a separate `README.md`) |
| `TARGET_GITHUB_USER` | *(repo owner)* | Track another GitHub user's public stars instead of the repo owner |
| `USER_FOCUS` | *(empty)* | Describe your research/engineering goals so generated takeaways are personalized |
| `README_TITLE` | *(auto)* | Custom H1 title for the generated knowledge map |

---

## 💻 Local CLI Usage (Great for Campus / Intranet / Ollama APIs)

Want to run StarTok locally with a university API gateway or local Ollama model? Zero `pip install` needed:

```bash
# 1. Authenticate GitHub CLI (or export GITHUB_TOKEN=ghp_...)
gh auth login

# 2. First-time full bootstrap (designs taxonomy + classifies all stars)
LLM_BASE_URL="https://generativelanguage.googleapis.com/v1beta/openai" \
LLM_MODEL="gemini-3.8-flash" \
LLM_API_KEY="your-api-key" \
python3 .github/scripts/startok.py --user your-username --lang en --bootstrap

# 3. Incremental sync later (only classifies newly starred repos!)
python3 .github/scripts/startok.py

# 4. Hand-edit .github/data/catalog.json (e.g. refine takeaways or move a repo) and re-render offline
python3 .github/scripts/startok.py --render-only
```

---

## 🏗️ How It Works

```text
.
├── README.md                         # Generated knowledge map (in your fork)
└── .github/
    ├── workflows/sync-stars.yml      # Runs every 3 days + manual dispatch
    ├── scripts/startok.py            # Zero-dependency sync, inspector, LLM classifier & renderer
    └── data/catalog.json             # Persistent taxonomy, takeaways & repo metadata cache
```

1. **Fetch Stars**: Paginates your public stars via GitHub GraphQL (`100 repos/page`).
2. **Deep Inspect (Delta Only)**: Inspects root file trees, language byte sizes, and README headers in batches (`20 repos/query`) ONLY for new stars, previously `⏳ Pending` repos, or newly pushed repos missing links.
3. **LLM Curate (Delta Only)**: Calls your OpenAI-compatible model only for brand-new stars (or full bootstrap when `pillars` is empty). Supports comma-separated fallback models and automatic retry with exponential backoff.
4. **Deterministic Render & Clean Commit**: Writes `catalog.json` + `README.md` deterministically; GitHub Actions skips committing when nothing changed.

---

## 🤝 Contributing & License

Issues, PRs, and layout ideas are warmly welcome! Released under the [Apache-2.0 License](LICENSE).
