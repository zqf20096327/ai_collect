# Admitigo Open Data 

**English** · [简体中文](README.zh-CN.md)　 [![Data audit](https://github.com/YunxuanSheng/admitigo-open-data/actions/workflows/data-audit.yml/badge.svg)](https://github.com/YunxuanSheng/admitigo-open-data/actions/workflows/data-audit.yml)

Search master’s, PhD and MBA programs at **242 institutions**. Read archived deadline, language and GRE / GMAT text alongside university links. Search runs in your browser, with no account required.

**[Explore programs ↗](https://yunxuansheng.github.io/admitigo-open-data/#en)**　·　[Directory CSV](data/admitigo-programs-sample.csv)　·　[Requirements CSV](data/admitigo-program-requirements.csv)　·　[Python](tools/README.md)

**Build a shortlist.** Save programs and compare deadline, language and GRE / GMAT text side by side. Saves stay in this browser. Copy a search link to share your filters without sharing your shortlist.

[Computer Science](https://yunxuansheng.github.io/admitigo-open-data/#en?q=Computer+Science) · [Data Science](https://yunxuansheng.github.io/admitigo-open-data/#en?q=Data+Science) · [Finance](https://yunxuansheng.github.io/admitigo-open-data/#en?q=Finance) · [Psychology](https://yunxuansheng.github.io/admitigo-open-data/#en?q=Psychology)

[![Computer science search preview](assets/explorer.png)](https://yunxuansheng.github.io/admitigo-open-data/#en)

Try **Computer Science → United States → Master’s → Has language text**. Expand a record to read the excerpt. If this helped you build a shortlist, star the repo to find it again.

## What the snapshot covers

| 2026-12-14 | Directory records | With requirements text |
|---|---:|---:|
| Explorer | 12,613 | 2,382 |
| Public CSVs | 12,624 | 2,384 |

The explorer excludes 11 records labeled bachelor. Some sources refer to past intakes. Blanks mean unknown. Confirm current dates, applicant eligibility and exceptions with the university.

[Data dictionary](data/README.md) · [JSON](data/admitigo-programs-sample.json) · [Link checks](data/link-check.json)

## Query locally

```bash
git clone https://github.com/YunxuanSheng/admitigo-open-data.git
cd admitigo-open-data
python3 tools/admitigo_data.py requirements --country "United States" --field cs
python3 tools/data_audit.py coverage
```

The query and audit tools use the Python standard library.

## Corrections and licensing

[Report a correction](https://github.com/YunxuanSheng/admitigo-open-data/issues/new?template=correction.yml) with the institution, program, intake and official URL. Please omit personal application documents.

Public data is licensed under [CC BY 4.0](data/LICENSE) and tools under [MIT](tools/LICENSE). Third-party pages are excluded.

[Admitigo](https://www.admitigo.com/) helps applicants manage applications and fill forms. The full database, collection and review systems, and product source remain private. [Product overview](PRODUCT.md) · [Demo](DEMO.md)

