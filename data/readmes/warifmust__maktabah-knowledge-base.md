# Maktabah Knowledge Base

Open-source, plug-and-play Islamic RAG knowledge bases (**Hadith, Dua, Fiqh, Tafsir**) with pre-computed vector embeddings ready to import into **Qdrant**, **Postgres (`pgvector`)**, **ChromaDB**, **`sqlite-vec`**, **Agenta**, or any vector database, with **zero re-embedding**.

## Available Knowledge Bases

All KBs use `openai/text-embedding-3-large` (`1024`-dim Cosine) with Arabic + English text unless noted otherwise.

### Standalone Books

| ID | Title | Category | Chunks | Release |
| :--- | :--- | :--- | ---: | :--- |
| `hisnul-muslim` | [Hisnul Muslim (Fortress of the Muslim)](kbs/dua/hisnul-muslim/README.md) | Dua | 223 | [`hisnul-muslim-v1.0.0`](https://github.com/warifmust/maktabah-knowledge-base/releases/tag/hisnul-muslim-v1.0.0) |
| `nawawi-40` | [An-Nawawi's 40 Hadith (with Commentary)](kbs/hadith/nawawi-40/README.md) | Hadith | 182 | [`nawawi-40-v1.0.0`](https://github.com/warifmust/maktabah-knowledge-base/releases/tag/nawawi-40-v1.0.0) |

### Multi-Book Collections

<details>
<summary><strong>Sahih al-Bukhari</strong> - Books 1-30 (30 KBs, 1,954 chunks)</summary>

| ID | Book / Title | Chunks | Release |
| :--- | :--- | ---: | :--- |
| `sahih-bukhari-01-revelation` | [Book 1: Revelation (1-7)](kbs/hadith/sahih-bukhari-01-revelation/README.md) | 10 | [`sahih-bukhari-01-revelation-v1.0.0`](https://github.com/warifmust/maktabah-knowledge-base/releases/tag/sahih-bukhari-01-revelation-v1.0.0) |
| `sahih-bukhari-02-belief` | [Book 2: Belief (8-58)](kbs/hadith/sahih-bukhari-02-belief/README.md) | 51 | [`sahih-bukhari-02-belief-v1.0.0`](https://github.com/warifmust/maktabah-knowledge-base/releases/tag/sahih-bukhari-02-belief-v1.0.0) |
| `sahih-bukhari-03-knowledge` | [Book 3: Knowledge (59-134)](kbs/hadith/sahih-bukhari-03-knowledge/README.md) | 77 | [`sahih-bukhari-03-knowledge-v1.0.0`](https://github.com/warifmust/maktabah-knowledge-base/releases/tag/sahih-bukhari-03-knowledge-v1.0.0) |
| `sahih-bukhari-04-wudu` | [Book 4: Ablutions / Wudu (135-247)](kbs/hadith/sahih-bukhari-04-wudu/README.md) | 113 | [`sahih-bukhari-04-wudu-v1.0.0`](https://github.com/warifmust/maktabah-knowledge-base/releases/tag/sahih-bukhari-04-wudu-v1.0.0) |
| `sahih-bukhari-05-ghusl` | [Book 5: Bathing / Ghusl (248-293)](kbs/hadith/sahih-bukhari-05-ghusl/README.md) | 46 | [`sahih-bukhari-05-ghusl-v1.0.0`](https://github.com/warifmust/maktabah-knowledge-base/releases/tag/sahih-bukhari-05-ghusl-v1.0.0) |
| `sahih-bukhari-06-hayd` | [Book 6: Menstrual Periods / Hayd (294-333)](kbs/hadith/sahih-bukhari-06-hayd/README.md) | 37 | [`sahih-bukhari-06-hayd-v1.0.0`](https://github.com/warifmust/maktabah-knowledge-base/releases/tag/sahih-bukhari-06-hayd-v1.0.0) |
| `sahih-bukhari-07-tayammum` | [Book 7: Tayammum (334-348)](kbs/hadith/sahih-bukhari-07-tayammum/README.md) | 16 | [`sahih-bukhari-07-tayammum-v1.0.0`](https://github.com/warifmust/maktabah-knowledge-base/releases/tag/sahih-bukhari-07-tayammum-v1.0.0) |
| `sahih-bukhari-08-salat` | [Book 8: Prayers / Salat (349-520)](kbs/hadith/sahih-bukhari-08-salat/README.md) | 168 | [`sahih-bukhari-08-salat-v1.0.0`](https://github.com/warifmust/maktabah-knowledge-base/releases/tag/sahih-bukhari-08-salat-v1.0.0) |
| `sahih-bukhari-09-prayer-times` | [Book 9: Times of the Prayers (522-602)](kbs/hadith/sahih-bukhari-09-prayer-times/README.md) | 77 | [`sahih-bukhari-09-prayer-times-v1.0.0`](https://github.com/warifmust/maktabah-knowledge-base/releases/tag/sahih-bukhari-09-prayer-times-v1.0.0) |
| `sahih-bukhari-10-adhan` | [Book 10: Call to Prayers / Adhan (603-875)](kbs/hadith/sahih-bukhari-10-adhan/README.md) | 278 | [`sahih-bukhari-10-adhan-v1.0.0`](https://github.com/warifmust/maktabah-knowledge-base/releases/tag/sahih-bukhari-10-adhan-v1.0.0) |
| `sahih-bukhari-11-jumuah` | [Book 11: Friday Prayer / Jumu'ah (876-941)](kbs/hadith/sahih-bukhari-11-jumuah/README.md) ([QA](kbs/hadith/sahih-bukhari-11-jumuah/QA.md)) | 65 | [`sahih-bukhari-11-jumuah-v1.0.0`](https://github.com/warifmust/maktabah-knowledge-base/releases/tag/sahih-bukhari-11-jumuah-v1.0.0) |
| `sahih-bukhari-12-fear-prayer` | [Book 12: Fear Prayer / Salat al-Khawf (942-947)](kbs/hadith/sahih-bukhari-12-fear-prayer/README.md) ([QA](kbs/hadith/sahih-bukhari-12-fear-prayer/QA.md)) | 6 | [`sahih-bukhari-12-fear-prayer-v1.0.0`](https://github.com/warifmust/maktabah-knowledge-base/releases/tag/sahih-bukhari-12-fear-prayer-v1.0.0) |
| `sahih-bukhari-13-eids` | [Book 13: The Two Festivals / Eids (948-989)](kbs/hadith/sahih-bukhari-13-eids/README.md) ([QA](kbs/hadith/sahih-bukhari-13-eids/QA.md)) | 37 | [`sahih-bukhari-13-eids-v1.0.0`](https://github.com/warifmust/maktabah-knowledge-base/releases/tag/sahih-bukhari-13-eids-v1.0.0) |
| `sahih-bukhari-14-witr` | [Book 14: Witr Prayer / Kitab al-Witr (990-1004)](kbs/hadith/sahih-bukhari-14-witr/README.md) ([QA](kbs/hadith/sahih-bukhari-14-witr/QA.md)) | 15 | [`sahih-bukhari-14-witr-v1.0.0`](https://github.com/warifmust/maktabah-knowledge-base/releases/tag/sahih-bukhari-14-witr-v1.0.0) |
| `sahih-bukhari-15-istisqa` | [Book 15: Invoking Allah for Rain / Istisqa (1005-1039)](kbs/hadith/sahih-bukhari-15-istisqa/README.md) ([QA](kbs/hadith/sahih-bukhari-15-istisqa/QA.md)) | 35 | [`sahih-bukhari-15-istisqa-v1.0.0`](https://github.com/warifmust/maktabah-knowledge-base/releases/tag/sahih-bukhari-15-istisqa-v1.0.0) |
| `sahih-bukhari-16-eclipses` | [Book 16: Eclipses / Kitab al-Kusuf (1040-1066)](kbs/hadith/sahih-bukhari-16-eclipses/README.md) ([QA](kbs/hadith/sahih-bukhari-16-eclipses/QA.md)) | 24 | [`sahih-bukhari-16-eclipses-v1.0.0`](https://github.com/warifmust/maktabah-knowledge-base/releases/tag/sahih-bukhari-16-eclipses-v1.0.0) |
| `sahih-bukhari-17-sujud-quran` | [Book 17: Prostration During Recital of Qur'an (1067-1079)](kbs/hadith/sahih-bukhari-17-sujud-quran/README.md) ([QA](kbs/hadith/sahih-bukhari-17-sujud-quran/QA.md)) | 15 | [`sahih-bukhari-17-sujud-quran-v1.0.0`](https://github.com/warifmust/maktabah-knowledge-base/releases/tag/sahih-bukhari-17-sujud-quran-v1.0.0) |
| `sahih-bukhari-18-taqsir` | [Book 18: Shortening the Prayers / At-Taqsir (1080-1119)](kbs/hadith/sahih-bukhari-18-taqsir/README.md) ([QA](kbs/hadith/sahih-bukhari-18-taqsir/QA.md)) | 39 | [`sahih-bukhari-18-taqsir-v1.0.0`](https://github.com/warifmust/maktabah-knowledge-base/releases/tag/sahih-bukhari-18-taqsir-v1.0.0) |
| `sahih-bukhari-19-tahajjud` | [Book 19: Prayer at Night / Tahajjud (1120-1187)](kbs/hadith/sahih-bukhari-19-tahajjud/README.md) ([QA](kbs/hadith/sahih-bukhari-19-tahajjud/QA.md)) | 63 | [`sahih-bukhari-19-tahajjud-v1.0.0`](https://github.com/warifmust/maktabah-knowledge-base/releases/tag/sahih-bukhari-19-tahajjud-v1.0.0) |
| `sahih-bukhari-20-makkah-madinah-prayer` | [Book 20: Virtues of Prayer at Masjid Makkah & Madinah (1188-1197)](kbs/hadith/sahih-bukhari-20-makkah-madinah-prayer/README.md) ([QA](kbs/hadith/sahih-bukhari-20-makkah-madinah-prayer/QA.md)) | 9 | [`sahih-bukhari-20-makkah-madinah-prayer-v1.0.0`](https://github.com/warifmust/maktabah-knowledge-base/releases/tag/sahih-bukhari-20-makkah-madinah-prayer-v1.0.0) |
| `sahih-bukhari-21-actions-in-prayer` | [Book 21: Actions while Praying (1198-1223)](kbs/hadith/sahih-bukhari-21-actions-in-prayer/README.md) ([QA](kbs/hadith/sahih-bukhari-21-actions-in-prayer/QA.md)) | 26 | [`sahih-bukhari-21-actions-in-prayer-v1.0.0`](https://github.com/warifmust/maktabah-knowledge-base/releases/tag/sahih-bukhari-21-actions-in-prayer-v1.0.0) |
| `sahih-bukhari-22-forgetfulness-in-prayer` | [Book 22: Forgetfulness in Prayer / Sujud as-Sahw (1224-1236)](kbs/hadith/sahih-bukhari-22-forgetfulness-in-prayer/README.md) ([QA](kbs/hadith/sahih-bukhari-22-forgetfulness-in-prayer/QA.md)) | 13 | [`sahih-bukhari-22-forgetfulness-in-prayer-v1.0.0`](https://github.com/warifmust/maktabah-knowledge-base/releases/tag/sahih-bukhari-22-forgetfulness-in-prayer-v1.0.0) |
| `sahih-bukhari-23-funerals` | [Book 23: Funerals / Al-Jana'iz (1237-1394)](kbs/hadith/sahih-bukhari-23-funerals/README.md) ([QA](kbs/hadith/sahih-bukhari-23-funerals/QA.md)) | 148 | [`sahih-bukhari-23-funerals-v1.0.0`](https://github.com/warifmust/maktabah-knowledge-base/releases/tag/sahih-bukhari-23-funerals-v1.0.0) |
| `sahih-bukhari-24-zakat` | [Book 24: Obligatory Charity Tax / Zakat (1395-1512)](kbs/hadith/sahih-bukhari-24-zakat/README.md) ([QA](kbs/hadith/sahih-bukhari-24-zakat/QA.md)) | 112 | [`sahih-bukhari-24-zakat-v1.0.0`](https://github.com/warifmust/maktabah-knowledge-base/releases/tag/sahih-bukhari-24-zakat-v1.0.0) |
| `sahih-bukhari-25-hajj` | [Book 25: Hajj / Pilgrimage (1513-1772)](kbs/hadith/sahih-bukhari-25-hajj/README.md) ([QA](kbs/hadith/sahih-bukhari-25-hajj/QA.md)) | 247 | [`sahih-bukhari-25-hajj-v1.0.0`](https://github.com/warifmust/maktabah-knowledge-base/releases/tag/sahih-bukhari-25-hajj-v1.0.0) |
| `sahih-bukhari-26-umrah` | [Book 26: 'Umrah / Minor Pilgrimage (1773-1805)](kbs/hadith/sahih-bukhari-26-umrah/README.md) ([QA](kbs/hadith/sahih-bukhari-26-umrah/QA.md)) | 30 | [`sahih-bukhari-26-umrah-v1.0.0`](https://github.com/warifmust/maktabah-knowledge-base/releases/tag/sahih-bukhari-26-umrah-v1.0.0) |
| `sahih-bukhari-27-pilgrims-prevented` | [Book 27: Pilgrims Prevented / Al-Muhsar (1806-1820)](kbs/hadith/sahih-bukhari-27-pilgrims-prevented/README.md) ([QA](kbs/hadith/sahih-bukhari-27-pilgrims-prevented/QA.md)) | 15 | [`sahih-bukhari-27-pilgrims-prevented-v1.0.0`](https://github.com/warifmust/maktabah-knowledge-base/releases/tag/sahih-bukhari-27-pilgrims-prevented-v1.0.0) |
| `sahih-bukhari-28-penalty-of-hunting` | [Book 28: Penalty of Hunting / Jaza' as-Sayd (1821-1866)](kbs/hadith/sahih-bukhari-28-penalty-of-hunting/README.md) ([QA](kbs/hadith/sahih-bukhari-28-penalty-of-hunting/QA.md)) | 46 | [`sahih-bukhari-28-penalty-of-hunting-v1.0.0`](https://github.com/warifmust/maktabah-knowledge-base/releases/tag/sahih-bukhari-28-penalty-of-hunting-v1.0.0) |
| `sahih-bukhari-29-virtues-of-madinah` | [Book 29: Virtues of Madinah (1867-1890)](kbs/hadith/sahih-bukhari-29-virtues-of-madinah/README.md) ([QA](kbs/hadith/sahih-bukhari-29-virtues-of-madinah/QA.md)) | 24 | [`sahih-bukhari-29-virtues-of-madinah-v1.0.0`](https://github.com/warifmust/maktabah-knowledge-base/releases/tag/sahih-bukhari-29-virtues-of-madinah-v1.0.0) |
| `sahih-bukhari-30-fasting` | [Book 30: Fasting / Kitab as-Sawm (1891-2007)](kbs/hadith/sahih-bukhari-30-fasting/README.md) ([QA](kbs/hadith/sahih-bukhari-30-fasting/QA.md)) | 112 | [`sahih-bukhari-30-fasting-v1.0.0`](https://github.com/warifmust/maktabah-knowledge-base/releases/tag/sahih-bukhari-30-fasting-v1.0.0) |

</details>

<details>
<summary><strong>Riyad as-Salihin</strong> - Book 0: Miscellany (1 KB, 717 chunks)</summary>

| ID | Book / Title | Chunks | Release |
| :--- | :--- | ---: | :--- |
| `riyad-as-salihin-00-miscellany` | [Book 0: The Book of Miscellany (1-679)](kbs/hadith/riyad-as-salihin-00-miscellany/README.md) ([QA](kbs/hadith/riyad-as-salihin-00-miscellany/QA.md)) | 717 | [`riyad-as-salihin-00-miscellany-v1.0.0`](https://github.com/warifmust/maktabah-knowledge-base/releases/tag/riyad-as-salihin-00-miscellany-v1.0.0) |

</details>

See [`catalog.json`](catalog.json) for the machine-readable registry of all KBs, and [`SETUP_GUIDE.md`](SETUP_GUIDE.md) for a step-by-step walkthrough with **Qdrant + n8n**.

## Compatible Agents & Platforms

- **No-code / native RAG platforms:** n8n, Agenta, Dify, Flowise, Open WebUI, AnythingLLM
- **Code-based agent frameworks:** LangChain, LlamaIndex, Strands, CrewAI, PydanticAI, Vercel AI SDK, or custom RAG apps
- **Note:** Desktop/coding agents (Claude Desktop, Codex, Gemini CLI) do not connect directly to vector databases out of the box and require an MCP server wrapper in front of the DB.

---

## Important: Query-Time Embedding Model

Pre-computed vectors are bound to the **exact embedding model and dimension** listed in each KB's `manifest.json`.
- To search a KB **without re-embedding**, embed user queries with the **same model and dimension** (e.g., `openai/text-embedding-3-large` with `dimensions: 1024`).
- Want to use a different model (e.g., local `BAAI/bge-m3`)? Every `.jsonl.gz` bundle also contains the clean, pre-chunked UTF-8 Arabic + English text and metadata, so you can re-embed it directly with your preferred model.

---

## How to Import (Plug-and-Play)

All importer scripts accept either a **local `.jsonl.gz` file** or a **direct GitHub Release HTTPS URL**. Replace `<host>`, `<port>`, `<username>`, `<password>`, and `<database>` with your own values (for example `localhost` or your server IP).

### 1. Qdrant
**Fastest (1-command `.snapshot` restore, zero Python needed):**
```bash
curl -X PUT "http://<host>:<port>/collections/agenta_kb_hisnul-muslim/snapshots/recover" \
  -H "Content-Type: application/json" \
  -d '{"location": "https://github.com/warifmust/maktabah-knowledge-base/releases/download/hisnul-muslim-v1.0.0/hisnul-muslim-v1.0.0.snapshot"}'
```

**Or from the universal `.jsonl.gz` bundle** (zero pip dependencies):
```bash
python3 scripts/import_qdrant.py \
  https://github.com/warifmust/maktabah-knowledge-base/releases/download/hisnul-muslim-v1.0.0/hisnul-muslim-v1.0.0.jsonl.gz \
  --url http://<host>:<port>
```

---

### 2. Postgres / `pgvector` (and Agenta)
**With local `psql`:**
```bash
python3 scripts/import_pgvector.py \
  https://github.com/warifmust/maktabah-knowledge-base/releases/download/hisnul-muslim-v1.0.0/hisnul-muslim-v1.0.0.jsonl.gz \
  --database-url "postgres://<username>:<password>@<host>:<port>/<database>"
```

**Or directly into a `pgvector` Docker container (no local `psql` needed):**
```bash
python3 scripts/import_pgvector.py \
  https://github.com/warifmust/maktabah-knowledge-base/releases/download/hisnul-muslim-v1.0.0/hisnul-muslim-v1.0.0.jsonl.gz \
  --docker-container <container> --user <username> --db <database>
```

---

### 3. ChromaDB
```bash
pip install chromadb

# Local persistent folder:
python3 scripts/import_chroma.py \
  https://github.com/warifmust/maktabah-knowledge-base/releases/download/hisnul-muslim-v1.0.0/hisnul-muslim-v1.0.0.jsonl.gz \
  --path ./chroma_db

# Or remote Chroma server:
python3 scripts/import_chroma.py \
  https://github.com/warifmust/maktabah-knowledge-base/releases/download/hisnul-muslim-v1.0.0/hisnul-muslim-v1.0.0.jsonl.gz \
  --host <host> --port <port>
```

---

### 4. `sqlite-vec` (Zero-Server Local SQLite)
```bash
pip install sqlite-vec

python3 scripts/import_sqlite_vec.py \
  https://github.com/warifmust/maktabah-knowledge-base/releases/download/hisnul-muslim-v1.0.0/hisnul-muslim-v1.0.0.jsonl.gz \
  --db ./maktabah.db
```

---

### 5. Any Other Vector DB (Milvus, Weaviate, Pinecone, LanceDB, FAISS, DuckDB)
Every `.jsonl.gz` bundle has a simple, standard format:
- **Line 1:** manifest JSON (`{"_type": "manifest", "name", "embedder", "dimension", "distance", "chunk_count"}`)
- **Lines 2+:** one chunk per line (`{"id", "source", "chunk_index", "text", "metadata", "embedding"}`)

```python
import gzip, json

with gzip.open("hisnul-muslim-v1.0.0.jsonl.gz", "rt", encoding="utf-8") as f:
    manifest = json.loads(f.readline())
    for line in f:
        chunk = json.loads(line)
        # chunk["id"], chunk["text"], chunk["metadata"], chunk["embedding"] (list[float])
```

---

## How These Knowledge Bases Are Built (Process Flow)

Every knowledge base in this repository goes through a verified ingestion, grounding, and packaging pipeline powered by [Agenta](https://github.com/warifmust/agenta) before release:

```text
Authoritative Islamic Source (Verified Digital JSON or Source PDF)
  └─▶ 1. Prepare & Verify    (align numbering/citations or trim non-content PDF pages)
        └─▶ 2. Extract Text  (Verified UTF-8 JSON or Vision OCR for Arabic + harakat)
              └─▶ 3. Chunk, Enrich & Embed  (Agenta RAG -> pgvector + structured metadata)
                    └─▶ 4. Grounding & QA   (Agenta agent tests + maintainer cross-reference)
                          └─▶ 5. Export & Verify  (.jsonl.gz + Qdrant .snapshot + SHA-256)
                                └─▶ 6. Publish Release  (GitHub Releases + catalog.json)
```

1. **Source Preparation & Verification:** Verify edition authenticity and standard numbering (e.g., Sunnah.com reference alignment for major Hadith collections), or trim non-content pages (covers, tables of contents, transliteration guides) from PDF editions so only authentic source material and commentary are indexed.
2. **Text Extraction (Verified JSON or Vision OCR):**
   - **Verified Digital Sources (JSON):** Preferred for major Hadith collections (e.g., *Sahih al-Bukhari*, *Riyad as-Salihin*) to ensure zero Arabic OCR typos, clean UTF-8 harakat, and accurate narrator and citation fields.
   - **Vision OCR (PDF):** Used for curated print/PDF editions without clean digital Arabic text (e.g., *Hisnul Muslim*, *An-Nawawi's 40 Hadith with Commentary*). Pages are extracted via vision OCR (`agenta knowledge add --ocr ...`) with a page-1 preview check before processing the full book.
3. **Structure-Aware Chunking, Metadata & Embedding (Agenta RAG):**
   - Numbered collections (e.g., *Hisnul Muslim*, *Sahih al-Bukhari*, *Riyad as-Salihin*) use `--chunk-strategy entries` so each entry stays atomic with its header and citation attached (with long hadiths safely split into numbered parts).
   - Multi-page commentary books (e.g., *An-Nawawi's 40 Hadith*) use `--chunk-strategy words` (350 words, 40-word overlap).
   - Chunks are embedded into `pgvector` using `openai/text-embedding-3-large` (`1024`-dim, Cosine) and enriched with flat structured JSONB metadata (`collection`, `book_*`, `hadith_number`, `narrator`, `reference`, `source_url`) verified at 100% chunk coverage.
4. **Two-Layer Grounding & Retrieval QA (Agent + Maintainer Cross-Reference):** Before publishing, each KB is verified in two stages:
   - **Agent QA (Agenta):** Attached to a dedicated Agenta agent and tested for exact Arabic + English fidelity, start/middle/end and long-hadith retrieval, synonym and cross-lingual queries (e.g., Malay or Arabic queries against English + Arabic KBs), and out-of-scope anti-hallucination checks.
   - **Maintainer Cross-Reference:** Manually spot-checked by the maintainer against authoritative references (e.g., Sunnah.com and print editions) to confirm verbatim text, narrator, and citation accuracy.
5. **Portable Export & Cross-DB Verification:** Exported from `pgvector` into a database-agnostic `.jsonl.gz` bundle, imported into **Qdrant** (zero re-embedding) to verify cross-DB portability and generate a 1-command `.snapshot`.
6. **Release & Catalog Update:** Heavy vector artifacts are uploaded to GitHub Releases with SHA-256 checksums, and `manifest.json` + `catalog.json` are updated in `git`.

---

## Requests & Error Reports

To protect authenticity and Arabic text accuracy, all knowledge bases in this repository are curated and verified by the maintainer. Please open a **GitHub Issue** if you would like to request a book or report any text, harakat, or citation error.

---

## Repository Structure

```text
maktabah-knowledge-base/
├── catalog.json                  # Master catalog of all KBs
├── schemas/
│   └── manifest.schema.json      # Manifest JSON Schema
├── scripts/
│   ├── import_qdrant.py          # .jsonl.gz -> Qdrant (zero deps)
│   ├── import_pgvector.py        # .jsonl.gz -> Postgres/pgvector & Agenta
│   ├── import_chroma.py          # .jsonl.gz -> ChromaDB
│   ├── import_sqlite_vec.py      # .jsonl.gz -> SQLite (sqlite-vec)
│   └── export_pgvector.py        # pgvector -> portable .jsonl.gz
└── kbs/
    ├── dua/
    │   └── hisnul-muslim/
    │       ├── manifest.json
    │       └── README.md
    ├── hadith/
    │   └── nawawi-40/
    │       ├── manifest.json
    │       └── README.md
    ├── fiqh/
    └── tafsir/
```

## License

Scripts and schemas in this repository are MIT-licensed (see [`LICENSE`](LICENSE)). Individual knowledge bases note their source editions and attribution in their respective `manifest.json` and `README.md`.
