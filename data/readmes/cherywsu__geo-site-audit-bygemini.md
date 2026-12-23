<img width="2560" height="1280" alt="Gemini_Generated_Image_c919eec6" src="https://github.com/user-attachments/assets/be4ae948-8611-431b-b2e2-4bcb17ef5b6b" />

[README.md](https://github.com/user-attachments/files/36726064/README.md)
# geo-site-audit-bygemini

An evidence-based **Generative Engine Optimization (GEO)** website audit skill built specifically for **Google Gemini Skills** (pure Markdown, zero executable scripts, 100% compatible with Gemini Chat).

Upload this skill into Google Gemini, paste any website URL, and get a deep, commercially grounded evaluation of how well your site performs across AI search and answer engines (Google Gemini, Google AI Overviews / AI Mode, ChatGPT Search, Perplexity, and Claude), complete with a **0-100 GEO Score**, **A+ to F Grade**, **Data Confidence %**, **Top 5 Commercial Quick Wins**, and a **5-Minute Manual Verification Checklist**.

> **繁體中文簡介**：這是一套專為 **Google Gemini Skills** 設計的網站 GEO（生成式引擎優化）專業體檢技能（純 Markdown 架構，不含任何程式碼或腳本，完全兼容 Gemini 對話環境）。將此 Skill 上載到 Gemini 後，只要貼上任何網站連結，Gemini 便會透過即時搜尋檢視公開資料，按你的商業模式自動調整評分權重，提供 0-100 分評級、數據可信度、5 大高回報快速改善建議，以及避坑指南。支援英文及廣東話／繁體中文輸出。

---

## Why This Repo Exists

Most GEO checklists online recycle outdated SEO advice or fabricate technical scores without checking real evidence. **`geo-site-audit-bygemini`** is engineered around four principles:

1. **Evidence-First (Zero Fabrication):** Uses Gemini's live web search to verify indexed pages, entity consistency, reviews, and competitor citation pools. Anything that requires browser DevTools or server access (such as raw HTML schema, JS-disabled rendering, or firewall rules) is explicitly labeled `Manual Check Needed` and reflected in a transparent **Data Confidence %**.
2. **Auto-Adapts to Your Business Model:** Automatically detects whether a website is **Local / SME Service**, **E-commerce / Retail**, **B2B / SaaS**, or **Creator / Personal Brand**, and adjusts pillar weights accordingly.
3. **Anti-Pattern Guardrails Included:** Actively filters out penalized shortcuts and low-ROI myths (such as self-promotional "Top 10" listicles, fake "Last Updated" date spam, GTM-injected JSON-LD that non-JS crawlers miss, paid mention schemes, and overpaying for `llms.txt`).
4. **Pure Markdown for Gemini Chat Compatibility:** Built strictly with Markdown instructions and reference rubrics (no `.py` or executable scripts), ensuring it loads and executes cleanly inside Google Gemini's standard chat environment without triggering script-restriction errors.

---

## Repository Structure

```text
geo-site-audit-bygemini/
├── README.md                          # Overview and Gemini Skills setup guide
├── SKILL.md                           # Main Gemini skill workflow and rules
├── LICENSE                            # MIT License
├── .gitignore                         # Clean defaults for macOS & editors
└── references/
    ├── scoring-rubric.md              # 6-pillar weighted model, exact formula, A+ to F grades
    ├── geo-anti-patterns.md           # Outdated myths & spam guardrails
    └── report-template.md             # Standardized executive report & checklist format
```

---

## How to Install & Run in Google Gemini (Skills Only)

This repository is packaged to be uploaded and run directly as a **Gemini Skill**:

1. **Download the Skill Package:**
   - Click the green **`<> Code`** button at the top of this repository and select **`Download ZIP`** (or clone the repo locally).
2. **Upload as a Skill in Google Gemini:**
   - Open [Google Gemini](https://gemini.google.com) and navigate to your **Skills** section.
   - Choose to **upload / import a new skill** and select the downloaded `.zip` package (or the unzipped `geo-site-audit-bygemini/` folder) so that `SKILL.md` and `references/` remain intact together.
   - Confirm that the skill **`geo-site-audit-bygemini`** is saved and enabled.
3. **Run an Audit in Any Gemini Chat:**
   - Start a chat in Gemini, paste any website URL, and ask for a GEO audit (see example prompts below). Gemini will automatically trigger the skill, read the rubric and guardrails, run live web checks, and calculate your weighted score.

---

## Example Prompts

**English**
```text
Run a full GEO audit on https://example.com and give me a score, quick wins, and a downloadable PDF report.
```

**Traditional Chinese / HK Cantonese**
```text
幫我用 geo-site-audit-bygemini 檢查呢個網站嘅 GEO 分數同改善建議：https://example.com
```

---

## How the 6-Pillar Scoring Works

Each website is graded from **0 to 100 (A+ to F)** across six weighted pillars:

| Pillar | What It Evaluates |
| :--- | :--- |
| **1. Technical Crawlability & Agent Readiness** | Indexing hygiene, HTML-first renderability, clean URLs, speed, and AI-agent readiness |
| **2. Entity Identity & Cross-Web Corroboration** | Naming/NAP consistency, fact-dense About page, author provenance, and bidirectional `sameAs` links |
| **3. Answer Synthesis & Information Gain** | Query Fan-Out coverage, original data/constraints, natural scannability, and beyond-summary tools |
| **4. Off-Site Reputation & Citation Footprint** | Authentic vertical reviews, authoritative third-party mentions, sentiment, and platform resilience |
| **5. Multimodal & Cross-Platform Ecosystem** | YouTube/video transcripts & chapters, visual alt text/captions, and public social search signals |
| **6. Commercial Readiness & Measurement** | Pricing/attribute clarity, high-intent conversion paths, Search Console AI tracking, and Share of Model |

Pillar weights automatically shift by archetype (`local_sme`, `ecommerce`, `b2b_saas`, `creator_media`). See [`references/scoring-rubric.md`](references/scoring-rubric.md) for the exact weight matrix, step-by-step calculation formula, and worked example.

---

## Disclaimer & License

- Public web audits provide directional visibility insights; always complete the included **5-Minute Manual Verification Checklist** (such as Google Search Console AI metrics, DevTools JS-disabled checks, and raw HTML validation) before making major engineering investments.
- Released under the [MIT License](LICENSE). Feel free to fork, customize, and share with attribution.

---

## Author & Connect

Created by **@cheryng.md**

- **Threads:** [@cheryng.md](https://www.threads.com/@cheryng.md)
- **Instagram:** [@cheryng.md](https://www.instagram.com/cheryng.md/)

- **If this skill helped your site, please give the repo a ⭐ Star so more people can find it!**
