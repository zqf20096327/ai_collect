![Kamangar Muse Skills](assets/banner.svg)

# Kamangar Muse Skills

**An honest, hand-audited selection of Muse agent skills — what actually helps, what is only a good idea, and what to reject.**

[![License: MIT](https://img.shields.io/github/license/farouq11/kamangar-muse-skills)](LICENSE)
[![Last commit](https://img.shields.io/github/last-commit/farouq11/kamangar-muse-skills)](https://github.com/farouq11/kamangar-muse-skills/commits/main)

**English** | [فارسی](README.fa.md)

## Quick start

- **Direct download:** [this repo as ZIP](https://github.com/farouq11/kamangar-muse-skills/archive/refs/heads/main.zip)
- **Audit details:** [docs/AUDIT.md](docs/AUDIT.md) · [ممیزی فارسی](docs/AUDIT.fa.md)
- **Source catalog:** [aicodedecode/awesome-muse-skills](https://github.com/aicodedecode/awesome-muse-skills) (MIT) — a community project, not official Meta.

> A skill is a text file (`SKILL.md`) that tells an agent how to do a task. It is instructions, not a harmless program. Read every skill in full before using it. Never bulk-install; one at a time, only what you need.

## What this is and why

I found a large catalog of agent skills for Muse; its own numbers disagreed with each other and I could not verify its "everything is safety-checked" claim. So I did not install everything. I separated them: which ones actually help, which are only good ideas, and which to reject.

This repo is **not a copy** of that catalog. It is my own selection and audit, linking back to the original source.

## ✅ Audited and adopted

| Skill | What it does | My status |
|---|---|---|
| [gsc-performance-report](https://github.com/aicodedecode/awesome-muse-skills/tree/main/skills/gsc-performance-report) | Turns Search Console output into an SEO fix list: near-page-one queries, CTR/rank problems, internal page competition | Took the method and merged it into my own SEO audit skill |
| [scheduled-approval-gate](https://github.com/aicodedecode/awesome-muse-skills/tree/main/skills/scheduled-approval-gate) | Does not count a scheduled post stuck on approval as "published"; re-checks the channel before resending | Took the method and merged it into my own Persian content skill |

## 👀 Useful candidates — unaudited, read before installing

These were separated by description and category only; they were **not fully audited (unaudited)**. I list them so you do not start from zero, not to endorse them:

- [getting-started-with-muse-skills](https://github.com/aicodedecode/awesome-muse-skills/tree/main/skills/getting-started-with-muse-skills) — Getting started with skills: file structure and safety rules
- [seo-site-auditor](https://github.com/aicodedecode/awesome-muse-skills/tree/main/skills/seo-site-auditor) — Technical SEO audit with ranked fixes
- [local-seo-specialist](https://github.com/aicodedecode/awesome-muse-skills/tree/main/skills/local-seo-specialist) — Local SEO and “near me” searches
- [social-media-manager](https://github.com/aicodedecode/awesome-muse-skills/tree/main/skills/social-media-manager) — Content calendar and social media management
- [telegram-pro](https://github.com/aicodedecode/awesome-muse-skills/tree/main/skills/telegram-pro) — Telegram channels, groups and bots
- [ai-video-prompts](https://github.com/aicodedecode/awesome-muse-skills/tree/main/skills/ai-video-prompts) — AI video prompts that have worked before
- [video-editor](https://github.com/aicodedecode/awesome-muse-skills/tree/main/skills/video-editor) — Editing: rhythm, cuts, audio, color
- [subtitle-pro](https://github.com/aicodedecode/awesome-muse-skills/tree/main/skills/subtitle-pro) — Subtitles and SRT/VTT timing
- [ecommerce-pro](https://github.com/aicodedecode/awesome-muse-skills/tree/main/skills/ecommerce-pro) — Store: catalog, cart, checkout
- [github-pro](https://github.com/aicodedecode/awesome-muse-skills/tree/main/skills/github-pro) — GitHub: Actions, PRs, automation

## ❌ Rejected

- **hyperframes** — telemetry, account connection and external CLI execution; not worth it for my work.
- **budget-checkin** — generic 50/30/20 rule; useless for irregular income, and a duplicate.
- **content-strategy** — the catalog description did not match the file itself.
- **forecast-accuracy-review** — it is demand forecasting, not trading; only its principle (simple benchmark, no future leakage in backtests) transfers.

Full audit: [docs/AUDIT.md](docs/AUDIT.md)

## Audit status (honest, dated)

- Audited on **26–27 December 2026**: 6 skills read in full (2 adopted, 4 rejected) — see [docs/AUDIT.md](docs/AUDIT.md).
- The 10 candidates above are **unaudited**; that label stays until each is read in full.
- The source catalog's own skill count is inconsistent (2,648 in one place, 3,467 in another, as of 27 December 2026) and its "all safety-checked" claim was **not independently verified**.
- Imported skills keep their own licenses; check the license of the specific skill before reuse.

## How to use (tested steps)

1. Open the skill in the original source and read it in full.
2. Paste the `SKILL.md` text into your Muse and say: "Whenever I ask about this topic, use this skill and remember it."
3. Test it first on a small task. If it works, keep it; if not, remove it.

These steps were used for the two adopted skills above (merged into my own skills, December 2026). The 10 candidates have **not** been install-tested.

## Troubleshooting

- **A skill behaves oddly or asks for accounts/keys:** stop, re-read the full `SKILL.md`, and remove it if anything is unclear. Instructions in a skill are not a safety guarantee.
- **Numbers in the source catalog disagree:** that is a known issue (see Audit status); trust the file you read, not the catalog count.
- **A link breaks:** skills live in the source repo; search the skill name there, or open an issue here.

## Contributing, changelog, security

- [CONTRIBUTING.md](CONTRIBUTING.md) · [CHANGELOG.md](CHANGELOG.md) · [SECURITY.md](SECURITY.md)

## License

[MIT](LICENSE) for this selection/audit text. Linked skills keep their own licenses.

---

Selection and audit: Kamangar — [@Kamangar__](https://x.com/Kamangar__) · Telegram: [@KamangarMarket](https://t.me/KamangarMarket)
