<img width="2560" height="1280" alt="Gemini_Generated_Image_c919eec6" src="https://github.com/user-attachments/assets/be4ae948-8611-431b-b2e2-4bcb17ef5b6b" />

# geo-site-audit-bygemini

An evidence-based **Generative Engine Optimization (GEO)** website audit skill built specifically for **Google Gemini Skills** (pure Markdown, zero executable scripts, 100% compatible with Gemini Chat).

Upload this skill into Google Gemini, paste any website URL, and get a deep, commercially grounded evaluation of how well your site performs across AI search and answer engines (Google Gemini, Google AI Overviews / AI Mode, ChatGPT Search, Perplexity, and Claude), complete with a **0-100 GEO Score**, **A+ to F Grade**, **Data Confidence %**, **Top 5 Commercial Quick Wins**, and a **5-Minute Manual Verification Checklist**.

> **繁體中文簡介**：這是一套專為 **Google Gemini Skills** 設計的網站 GEO（生成式引擎優化）專業體檢技能（純 Markdown 架構，不含任何程式碼或腳本，完全兼容 Gemini 對話環境）。將此 Skill 上載到 Gemini 後，只要貼上任何網站連結，Gemini 便會透過即時搜尋檢視公開資料，按你的商業模式自動調整評分權重，提供 0-100 分評級、數據可信度、5 大高回報快速改善建議，以及避坑指南。支援英文及廣東話／繁體中文輸出。

**Where you can install it:** uploads successfully to **Google Gemini** and **Microsoft Copilot**. It was written for Gemini, so results in Copilot may differ. It uses the common `SKILL.md` format, so other AI apps that support skills may accept it too, but those are not tested yet.

**可以喺邊度用：** 已成功上載到 **Google Gemini** 同 **Microsoft Copilot**。呢個 skill 係為 Gemini 而寫，所以 Copilot 嘅結果可能有少少唔同。其他支援 `SKILL.md` 嘅 AI 都可以試，但暫時未測試。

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
├── SKILL.md                           # Main workflow and rules
├── references/
│   ├── scoring-rubric.md              # 6-pillar weights, formula, A+ to F grades
│   ├── geo-anti-patterns.md           # Outdated myths and spam guardrails
│   └── report-template.md             # Report and checklist format
├── README.md                          # This page
└── LICENSE                            # MIT License
```

---

## How to Install in Google Gemini

1. **Download the skill:** [geo-site-audit-bygemini.zip](https://github.com/cherywsu/geo-site-audit/releases/latest/download/geo-site-audit-bygemini.zip). The green **Code → Download ZIP** button works too. If your computer unzips it for you, upload the unzipped folder instead.
2. **Upload it:** on a computer, open [Google Gemini](https://gemini.google.com), open **Skills**, then click **Create → Upload** and select the ZIP. When the skill opens, click **Create** to save it. (The phone app can't upload skills.)
3. **Run it:** start a new chat, paste your website link, and ask for a GEO audit. You can copy a prompt below.

**Already have an older version?** Delete it in Gemini first, then upload the new ZIP.

### Using Microsoft Copilot?

Download the same ZIP from step 1, open **Upload skill** in Copilot, choose the ZIP, and click **Upload**.

### 繁體中文安裝步驟

1. **下載：** [geo-site-audit-bygemini.zip](https://github.com/cherywsu/geo-site-audit/releases/latest/download/geo-site-audit-bygemini.zip)。撳綠色 **Code → Download ZIP** 都得。如果電腦自動解壓咗，上載個資料夾都得。
2. **上載：** 用電腦打開 [Google Gemini](https://gemini.google.com)，入 **Skills**，撳 **Create → Upload**，再揀個 ZIP。見到個 skill 打開咗，撳 **Create** 儲存。（手機 app 上載唔到。）
3. **開始：** 開個新對話，貼上你個網站連結，叫佢做 GEO 體檢。下面有現成指令可以直接抄。

**用 Microsoft Copilot？** 下載第 1 步同一個 ZIP，喺 Copilot 打開 **Upload skill**，揀個 ZIP，再撳 **Upload**。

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
