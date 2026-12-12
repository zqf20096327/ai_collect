# deslop

[![GitHub stars](https://img.shields.io/github/stars/vibeeval/deslop?style=flat)](https://github.com/vibeeval/deslop/stargazers)
[![skills.sh installs](https://skills.sh/b/vibeeval/deslop)](https://skills.sh/b/vibeeval/deslop)
[![Python 3 stdlib](https://img.shields.io/badge/python-3.8%2B%20(zero%20deps)-blue?style=flat)](scripts/)
[![License: MIT](https://img.shields.io/badge/license-MIT-green?style=flat)](LICENSE)

**deslop** is an open-source **AI text humanizer and anti-slop agent skill** that rewrites AI-sounding prose using a **two-pass pipeline (diagnosis → rewrite)** verified by **5 zero-dependency Python validation gates**. It works out of the box in **Claude Code, Codex, Hermes, Cursor, Windsurf, Gemini CLI, GitHub Copilot, and `pi`** — empirically calibrated for Turkish first, with one-time language setup for any target language.

> **Honest scope:** `deslop` edits for human readers and factual accuracy. It is **not** an AI-detector bypass tool and never promises to fool automated detectors.

---

## Before & After (Real Measured Run)

**Before (raw AI draft — `15.25 words/sentence`, single dense block):**
> ChatGPT'ye "bana 3000 kelimelik bir rehber yaz" demek çoğu zaman hüsranla biter. Model tek seferde uzun metin yazmaya zorlandığında ya yarıda keser ya da sonunu aceleye getirir. İşe yarayan yöntem şu: önce iskelet. "Bu konu için 8 başlıklı bir outline çıkar, sadece başlıklar olsun" de. Sonra her başlığı tek tek iste: "Şimdi 3. başlığı, 400 kelime, örneklerle yaz." Böylece hem derinlik artıyor hem de kontrol sende kalıyor. Bir de şunu unutma: "devam et" komutu senin en iyi arkadaşın. Uzun metin, tek dev promptun değil, küçük ve zincirlenmiş adımların işi.

**After (`deslop` — `7.20 words/sentence`, `0 patterns`, `5/5 locked facts preserved`, passed on retry 2):**
> ChatGPT'ye "bana 3000 kelimelik bir rehber yaz" deyince iş genelde bozulur. Model ya yarıda keser ya da sonunu aceleye getirir.
>
> İşe yarayan yol parça parça istemek. Önce iskelet: "Bu konu için 8 başlıklı bir outline çıkar, sadece başlıklar olsun." Sonra her başlığı tek tek aç: "Şimdi 3. başlığı, 400 kelime, örneklerle yaz." Derinlik artar, kontrol sende kalır.
>
> Model keserse "devam et" yaz, bağlamı özetletip kaldığı yerden yürüt.

Every quoted prompt, number (`3000`, `8`, `400`), and tool name (`ChatGPT`) stayed verbatim. The staged intro, `"hem ... hem de"` pairing, chatbot filler (`"bir de şunu unutma"`, `"senin en iyi arkadaşın"`), and aphorism closer were stripped — and the rubric caught a weak summary closer on Pass 1, triggering an automatic retry.

---

## Why 5 Python Gates Instead of Just a Prompt?

Asking an LLM to *"write more naturally"* fails because models cannot reliably verify their own output — they invent numbers, upgrade rumors (`-miş`) into hard facts (`-di`), leave behind placeholders, or slip back into clichés mid-rewrite. `deslop` separates **rules (`references/`)** from **deterministic checks (`scripts/`)** and forces a retry whenever a gate fails:

| Capability | Prompt-only humanizer | `deslop` |
|---|---|---|
| Workflow | Single-shot rewrite | **Two-pass** (`diagnosis` → `rewrite`) + retry loop (max 3) |
| Fact & number safety | Best-effort instruction | **Deterministic lock script** (`kilit_kontrol.py`) fails if any number, date, quote, URL, or name mutates |
| Hallucinated stats & length | Unchecked | **Drift & length gate** (`sapma_kontrol.py`) catches invented numbers + supports `--same-length` (`±3%`) |
| Rhythm enforcement | Vague ("vary lengths") | **Empirically measured threshold** (`ritim_olc.py` + `references/thresholds.json`) |
| Banned patterns | Prompt text only | **Regex scanner** (`yasak_tara.py`) with hard fail (`[sert]`) vs soft warning (`[yumuşak]`) |
| LLM artifacts & format | Unchecked | **Format & leak gate** (`bicim_kontrol.py`) catches placeholders, hidden citations, meta-intros, bro-poetry fragmentation, and language drift |
| Turkish certainty lock | None | Preserves Turkish epistemic suffixes (`-miş`, `-di`, `-ebilir`, `-dır`) |
| Dependencies | None | **Zero** — pure Python 3 standard library |

---

## Empirically Calibrated Thresholds (Not Guessed)

Instead of guessing arbitrary word-count limits, `deslop`'s default Turkish thresholds in [`references/thresholds.json`](references/thresholds.json) were measured across **101 real posts** (**71 published human Turkish posts** vs **30 memoryless AI posts**):

| Metric | Human median (n=71) | AI median (n=30) | Used as gate? |
|---|---:|---:|---|
| Sentence length variance (CV) | `0.43` | `0.39` | Report only (did not separate sets) |
| Formal long tense (`-maktadır`) | `0` | `0` | Soft warning only |
| **Average words per sentence** | **`7.38`** | **`11.32`** | **Gate: `<= 9.47` (90th percentile of human set)** |

At the `9.47` words/sentence gate, **`26 / 30` AI drafts (86.7%) are caught** while **`64 / 71` human posts (90.1%) pass**. Even classic clichés like `"günümüz dünyasında"` and `"sonuç olarak"` scored `0 / 30` on modern models — proving why measuring on real data beats guessing rules.

---

## Installation

### Claude Code (Plugin Marketplace)

```text
/plugin marketplace add vibeeval/deslop
/plugin install deslop@deslop
```

Or via the Skills CLI:

```bash
npx skills add vibeeval/deslop --global --agent claude-code
```

### Codex

```bash
npx skills add vibeeval/deslop --global --agent codex
```

### Hermes Agent

```bash
git clone https://github.com/vibeeval/deslop.git ~/.hermes/skills/deslop
```

### Cursor

```bash
git clone https://github.com/vibeeval/deslop.git .cursor/skills/deslop
```

### pi

```bash
pi install git:github.com/vibeeval/deslop
```

### All Supported Agents (Windsurf, Gemini CLI, GitHub Copilot, etc.)

```bash
npx skills add vibeeval/deslop --global --agent '*'
```

Omit `--global` to install only inside the current repository.

### Claude.ai / Claude Desktop

Click **Code → Download ZIP** on this repository and upload it as a skill in Settings.

---

## Usage

### 1. First-Run Setup (Asked Once)

The first time you invoke `/deslop`, the agent asks **one quick question** — your preferred output language (default: Turkish) and default preset (`post-x`, `post`, `makale`, `eposta`) — and saves it to `$SKILL/preferences.json` (gitignored). On every future session, it runs immediately without asking again.

### 2. Rewrite Inline Text

```text
/deslop

[paste your AI draft here]
```

### 3. Special Modes

- **Check-only audit:** `"Bu metni sadece kontrol et, yeniden yazma"` — runs Pass 1 + all 5 Python gates and returns the report without altering your text.
- **Scoped edit:** `"Sadece ilk paragrafı düzelt"` — rewrites only the targeted section and keeps the rest verbatim.
- **Same-length rewrite:** `"Aynı uzunlukta doğallaştır"` — enforces `--same-length` (`±3%` character lock) for X limits, slides, UI copy, or subtitles.
- **File-safe editing:** `"Run deslop on docs/launch-post.md"` — updates prose only while preserving YAML frontmatter, fenced code blocks, inline code, tables, URLs, and link targets.
- **Voice matching:** Paste 2–3 paragraphs of your own writing so the agent mirrors your cadence and punctuation.

---

## The 5 Deterministic Python Gates

All validators live in [`scripts/`](scripts/) and require only Python 3 (`stdlib`):

1. **`scripts/kilit_kontrol.py`** — Extracts and verifies locked facts: numbers, percentages (`%30` / `yüzde 30`), dates, currency, proper names (Turkish suffix-aware: `Kadıköy'de` == `Kadıköy'ün`), quoted strings, URLs, and filenames.
2. **`scripts/yasak_tara.py`** — Scans text against 12 categories in [`references/banned-patterns.md`](references/banned-patterns.md) (staged openings, fake-deep closers, inflated verbs, translation calques, forced contrasts, chatbot fillers, em-dash overuse, hashtag clusters) using Turkish-safe lowercasing (`I → ı`, `İ → i`).
3. **`scripts/ritim_olc.py`** — Measures sentence count, average words per sentence, length variation, repeated openings, and formal verb endings against [`references/thresholds.json`](references/thresholds.json).
4. **`scripts/sapma_kontrol.py`** — Checks length ratio (or `--same-length` `±3%` lock), 5-character stem overlap, and **flags any newly invented number** absent from the input.
5. **`scripts/bicim_kontrol.py`** — Catches unresolved placeholders (`[LİNK]`, `{{FİYAT}}`), hidden LLM citation markers, model meta-intros (`"işte düzenlenmiş..."`), curly quotes / em-dashes / semicolons, excessive single-line fragmentation, and output language mismatches.

---

## Calibrate to Your Own Writing Voice

The default `9.47` threshold matches short-form Turkish posts. If you write long-form articles, newsletters, or essays, calibrate `references/thresholds.json` on your own texts in seconds:

```bash
# Measure rhythm across your human texts vs AI drafts
python3 scripts/ritim_olc.py --set path/to/human_texts/ path/to/ai_drafts/

# Check which patterns actually fire on your corpus
python3 scripts/yasak_tara.py --set path/to/human_texts/ path/to/ai_drafts/

# Re-calibrate drift bounds from your own before/after pairs
python3 scripts/sapma_kontrol.py --kalibre references/edit-examples.md
```

Update `references/thresholds.json` with your measured values — the agent reads the updated file automatically on every run without touching prompts.

---

## Repository Structure

```text
deslop/
├── SKILL.md                          # Two-pass workflow router & one-time setup
├── AGENTS.md                         # Maintainer guide for coding agents
├── CHANGELOG.md                      # Version history
├── package.json                      # pi package manifest
├── .claude-plugin/
│   ├── plugin.json                   # Claude Code plugin manifest
│   └── marketplace.json              # Claude Code marketplace definition
├── .cursor-plugin/
│   └── plugin.json                   # Cursor plugin manifest
├── references/
│   ├── banned-patterns.md            # 12 Turkish AI-tell pattern categories (hard/soft regex)
│   ├── thresholds.json               # Empirically measured rhythm & drift gates
│   ├── fact-locks.md                 # Fact-locking & Turkish epistemic suffix rules
│   ├── rubric.md                     # Binary pass/fail rubric (script + agent checks)
│   └── edit-examples.md              # 6 real before/after edit pairs
└── scripts/
    ├── kilit_kontrol.py              # Fact & number preservation validator
    ├── yasak_tara.py                 # Hard/soft regex pattern scanner
    ├── ritim_olc.py                  # Sentence rhythm & length gate
    ├── sapma_kontrol.py              # Semantic drift, invented-number & --same-length gate
    └── bicim_kontrol.py              # Format, placeholder, fragmentation & language-leak gate
```

---

## FAQ

**Does `deslop` bypass AI detectors?**
No. It optimizes for natural human readability and factual accuracy, not detector evasion.

**Does it work for languages other than Turkish?**
Yes. On first run, `deslop` asks your preferred output language once and saves it to `preferences.json`. The two-pass workflow, fact locking (`kilit_kontrol.py`), drift/same-length checks (`sapma_kontrol.py`), format/leak lint (`bicim_kontrol.py`), and rubric apply to any language; the default regex list and `9.47` rhythm threshold are pre-calibrated for Turkish and can be customized for any language or genre.

**Does it need API keys or `pip install`?**
No. All five Python validators use only the Python 3 standard library.

**Does it touch code blocks or numbers when editing Markdown files?**
No. File editing updates only prose while preserving YAML frontmatter, code blocks, tables, URLs, and locked numbers verbatim.

---

## Türkçe Hızlı Özet

**deslop**, yapay zeka kokan Türkçe metinleri tek seferlik `"doğal yaz"` promptu yerine **iki geçiş (`teşhis → yeniden yazım`) + 5 düz Python doğrulama kapısı** ile temizleyen açık kaynaklı ajan skill'idir.

- **İlk kurulumda 1 kez sorar:** Çıktı dilini (varsayılan Türkçe) ve formatı (`post-x`, `post`, `makale`, `eposta`) `$SKILL/preferences.json` içine kaydeder, sonraki kullanımlarda tekrar sormaz.
- **Bilgi uydurmaz ve kesinliği kaydırmaz:** `kilit_kontrol.py` ve `sapma_kontrol.py`, girdideki rakam, tarih, isim ve alıntıları korur; Türkçedeki `-miş/-di/-ebilir/-dır` kesinlik eklerini bozmaz.
- **5. kapı (`bicim_kontrol.py`):** Çözümlenmemiş `[LİNK]` yer tutucularını, gizli model atıf karakterlerini, meta girişleri, aşırı satır parçalamayı ve dil kaymalarını yakalar.
- **Özel modlar:** Sadece denetle (`check-only`), sadece istenen bölümü düzelt (`scoped edit`), aynı uzunlukta yaz (`--same-length`) ve kendi sesini eşleme.
- **Tüm ajanlarla uyumlu:** Claude Code, Codex, Hermes, Cursor, Windsurf, Gemini CLI ve `pi` ile ek kütüphanesiz çalışır.

## License

[MIT](LICENSE)
