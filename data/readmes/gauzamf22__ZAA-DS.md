<div align="center">

<img src="docs/assets/zaads-banner.png" alt="ZAA'DS — From Beginner to Advanced" width="100%" />

<br />

# ZAA'DS (ZAA DS)

### **From Beginner to Advanced**
*Platform Open Source Belajar Data Science, SQL, Big Data, Tabular ML, PCD, Computer Vision, Deep Learning, LLM/RAG, & MLOps Setara Kaggle*

<br />

[![Live Demo](https://img.shields.io/badge/Live_Demo-zaa--ds.vercel.app-2f7d57?style=for-the-badge&logo=vercel&logoColor=white)](https://zaa-ds.vercel.app)
[![Cloud Backend](https://img.shields.io/badge/Cloud_API-Railway_24%2F7-0B0D0E?style=for-the-badge&logo=railway&logoColor=white)](https://ds-backend-production-ea4091cb.up.railway.app/api/health)
[![GitHub Stars](https://img.shields.io/github/stars/gauzamf22/ZAA-DS?style=for-the-badge&color=2f7d57&logo=github&label=Stars&cacheSeconds=60)](https://github.com/gauzamf22/ZAA-DS/stargazers)
[![GitHub Watchers](https://img.shields.io/github/watchers/gauzamf22/ZAA-DS?style=for-the-badge&color=1f5c42&logo=github&label=Watchers&cacheSeconds=60)](https://github.com/gauzamf22/ZAA-DS/watchers)
[![GitHub Forks](https://img.shields.io/github/forks/gauzamf22/ZAA-DS?style=for-the-badge&color=246348&logo=github&label=Forks&cacheSeconds=60)](https://github.com/gauzamf22/ZAA-DS/forks)
[![GitHub Release](https://img.shields.io/github/v/release/gauzamf22/ZAA-DS?style=for-the-badge&color=1f5c42)](https://github.com/gauzamf22/ZAA-DS/releases)
[![GHCR Package](https://img.shields.io/badge/GHCR-zaa--ds--backend-2496ED?style=for-the-badge&logo=docker&logoColor=white)](https://github.com/gauzamf22/ZAA-DS/pkgs/container/zaa-ds-backend)
[![License: MIT](https://img.shields.io/badge/License-MIT-3b82f6?style=for-the-badge)](LICENSE)

<p>
  <a href="https://zaa-ds.vercel.app"><strong>Coba Live Website »</strong></a>
  &nbsp;•&nbsp;
  <a href="#daftar-lengkap-17-menu-website">17 Menu Lab</a>
  &nbsp;•&nbsp;
  <a href="#urutan-belajar-38-notebook">38 Notebook</a>
  &nbsp;•&nbsp;
  <a href="#cara-menjalankan">Quickstart Docker & GHCR</a>
  &nbsp;•&nbsp;
  <a href="#router-ai-tutor-gratis-5-lapis-anti-macet">AI Tutor 5 Lapis</a>
</p>

> Kalau proyek open source **ZAA'DS** ini membantu perjalanan belajarmu dari nol sampai mahir, bantu kasih **Star** di pojok kanan atas ya!

</div>

---

## Kenapa ZAA'DS Dibuat?

Banyak pemula bingung saat belajar Data Science dan AI karena materi tersebar di puluhan tempat, tidak urut, tidak ada lingkungan praktik langsung, dan sering terjebak teori tanpa proyek nyata. **ZAA'DS** menyatukan semuanya ke dalam satu **Workbench Open Source setara Kaggle** berbahasa Indonesia yang siap dipakai langsung dari browser maupun Docker lokal (dukungan GPU RTX):

* **57 Pertemuan Terstruktur (15 Bulan)** dari nol Python sampai spesialisasi Tabular Grandmaster, Pengolahan Citra Digital (PCD), Computer Vision, Deep Learning, LLM/RAG/Agents, Big Data, dan MLOps.
* **38 Notebook Interaktif** (22 wajib + 6 opsional + 10 lanjutan termasuk XGBoost/LightGBM/CatBoost/Optuna/SHAP, Imbalanced & Calibration, Big Data DuckDB/Polars, PyTorch GPU, RAG, Fine Tuning LoRA, PCD Step by Step, CV Klasik + CNN, serta **Tabular Grandmaster: OOF Target Encoding, GroupKFold, Rank Blending & Tabular DL**).
* **Workspace Pribadi (`/workspace`)**: Buat folder proyek baru, buat notebook `.ipynb` baru dari 5 template siap jalan, serta tulis & jalankan skrip `.py`, `.sql`, dan `.md`.
* **470 Soal Kuis Pilihan Ganda Instan**: Langsung tampil hijau (benar) atau merah (salah) beserta pembahasan tanpa menunggu.
* **21 Dataset Nyata & Ringan**: Dataset inti, 9 dataset Kaggle nyata, data simulasi Lomba DS, 106 gambar ringan PCD & digit tulisan tangan (`102,6 KB`), serta 2 dataset Big Data Parquet ZSTD 1,74 juta baris.
* **14 Ensiklopedia Algoritma & 8 Kamus Rumus Statistika** dalam persamaan KaTeX lengkap dengan peta simbol rumus ke sintaks Python dan kode siap jalan.
* **30 Tantangan SQL Auto Grader** (20 SQLite + 10 Big Data DuckDB) + 20 query referensi `Q01` sampai `Q20`.
* **Router AI Tutor Gratis 5 Lapis Anti Macet** & **Bot Pengingat WhatsApp 24/7**.

---

## Tautan Live Produksi

| Layanan | Alamat | Keterangan |
|---|---|---|
| **Website Utama (Vercel)** | `https://zaa-ds.vercel.app` | Next.js 15 Hibrida (Docker Lokal RTX + 2 Node Cloud Railway Round Robin + Browser WASM) |
| **Backend Cloud 24 Jam (Railway)** | `https://ds-backend-production-ea4091cb.up.railway.app` | FastAPI Python 3.13, IPython Kernel, SQLite & DuckDB, 21 Dataset, Workspace API |
| **Swagger API Docs** | `https://ds-backend-production-ea4091cb.up.railway.app/docs` | Dokumentasi interaktif seluruh endpoint REST & WebSocket |
| **GHCR Docker Packages** | `ghcr.io/gauzamf22/zaa-ds-backend:latest` | Image Docker resmi siap `docker pull` (`zaa-ds-backend` & `zaa-ds-frontend`) |
| **Publikasi Kaggle** | `https://www.kaggle.com/code/muhammadgauzafaliha/belajar-data-science-dan-machine-learning-lengkap` | Notebook *self contained* versi 3 (CV, NLP, dan LLM tahap demi tahap) |

---

## Arsitektur Sistem Hibrida 3 Lapis

```mermaid
flowchart LR
    U[Browser Pengguna] --> V[ZAA'DS Frontend Next.js 15 di Vercel]
    V -->|Prioritas 1: Saat Docker Nyala| L[Docker Lokal FastAPI + GPU RTX]
    V -->|Prioritas 2: Saat Laptop Mati| R[Cloud Backend FastAPI di Railway 24/7]
    V -->|Prioritas 3: Cadangan Offline| W[Browser WASM Pyodide + sql.js]
    V --> AI[Router AI Gratis 5 Lapis]
    R --> AI
    WA[Bot WhatsApp 07:00 WIB di Railway] --> AI
    WA -->|Kirim Jadwal & Link| HP[WhatsApp Pengguna]
```

---

## Daftar Lengkap 17 Menu Website

| Menu Sidebar | Rute | Fungsi Utama |
|---|---|---|
| **Beranda & Peta** | `/` | Dasbor progres belajar 1 tahun, ringkasan jalur, dan pintasan mulai cepat |
| **Kurikulum 57 Minggu** | `/kurikulum` | Urutan materi Minggu 01 sampai Minggu 57 lengkap checklist, refleksi, dan 285 kuis |
| **Notebook Lab (38)** | `/notebook` | Editor & runner 38 notebook bergaya Kaggle dengan grafik inline, Variable Inspector, AI sisip kode, dan 140 kuis |
| **Workspace & File Baru** | `/workspace` | Buat folder proyek baru, buat notebook `.ipynb` baru dari 5 template siap pakai (ML, EDA, PCD, DL PyTorch, Kosong), tulis & jalankan `.py`/`.sql`/`.md` |
| **Dataset Hub (21)** | `/datasets` | Katalog 21 dataset (lokal, Kaggle, Lomba, gambar PCD, & Big Data) lengkap preview tabel dan profil kolom |
| **SQL Studio & Big Data** | `/sql` | Editor SQL interaktif (SQLite & DuckDB OLAP), 20 query referensi `Q01` sampai `Q20`, dan 30 tantangan auto grader |
| **Kompetisi & Kasus** | `/kasus` | Simulasi Lomba DS, papan peringkat pribadi instan (< 5 ms) + upload CSV, 12 studi kasus, & latihan interview |
| **Algoritma & Arsitektur** | `/algoritma` | 14 algoritma utama (termasuk GBDT, Tabular Grandmaster & Tabular DL) + 8 rumus statistika inti dalam persamaan KaTeX, peta simbol ke Python, & kode siap jalan |
| **Big Data & GPU Lab** | `/bigdata` | Eksperimen Parquet ZSTD, perbandingan Polars vs Pandas, DuckDB OLAP jutaan baris, & panduan tuning GPU |
| **MLOps & HF Spaces** | `/mlops` | Pengemasan model (`joblib`, ONNX), FastAPI, Docker, CI/CD, pemantauan drift PSI, & panduan deploy ML |
| **CV, DL & AI Maxing** | `/ai-ml-mastery` | Jalur lanjutan 9 fase: **PCD Step by Step**, **CV Klasik + ML (HOG/LBP/SVM)**, Deep Learning PyTorch, CV Modern, Transformer/LLM, Fine Tuning LoRA, RAG, AI Agents, & LLMOps + 45 kuis |
| **Dokumen & Diagram** | `/docs` | 15 dokumen inti, 15 deep dive, 15 diagram visual arsitektur, & PDF Handbook |
| **Cheatsheet Warna** | `/cheatsheet` | Contekan cepat sintaks Python, Pandas, Matplotlib, Scikit Learn, & SQL berwarna |
| **Glosarium Analogi** | `/glosarium` | Kamus istilah Data Science & AI memakai analogi sehari hari khusus pemula |
| **55 Repo GitHub** | `/referensi` | Kurasi 55 repositori open source terbaik (28 bawaan + 27 AI/ML tingkat lanjut) beserta bintang GitHub |
| **AI Tutor OVHcloud** | `/ai-tutor` | UI chat murni dengan riwayat sesi tersimpan otomatis, judul otomatis, bebas proses berpikir, & RAG 450+ chunk |
| **Pencarian Kilat** | `Ctrl K` | Pencarian instan ke seluruh pertemuan, notebook, dokumen, rumus, & query SQL |

---

## Router AI Tutor Gratis 5 Lapis Anti Macet

Tersedia seragam di Website (`website/frontend/src/app/api/ai/chat/route.ts`), Backend FastAPI (`website/backend/app/services/ovh_client.py`), dan Bot WhatsApp (`website/wa-bot/src/ai-agent.js`):

1. **Lapis 0 (6 Penyedia Free Tier API Super Cepat, Opsional)**: Pasang salah satu kunci gratis di Environment Variable (`GROQ_API_KEY`, `CEREBRAS_API_KEY`, `GEMINI_API_KEY`, `SAMBANOVA_API_KEY`, `OPENROUTER_API_KEY`, atau `MISTRAL_API_KEY`) untuk kecepatan ~0,2 sampai 0,5 detik hingga puluhan ribu pesan per hari.
2. **Lapis 1 (OVHcloud 17 Model Live Tanpa Kunci)**: Memprioritaskan 3 model non reasoning tercepat (`Meta-Llama-3_3-70B-Instruct`, `Mistral-Small-3.2-24B-Instruct-2506`, `Qwen2.5-VL-72B-Instruct`) dengan *short circuit* instan saat 429 pertama.
3. **Lapis 2 (Pollinations.ai 4 Jalur Tanpa Kunci)**: Rotasi mulus dari `openai` streaming, `openai-fast`, `openai` langsung, hingga `text.pollinations.ai/`.
4. **Lapis 3 (Lompat Lintas IP Server)**: Website Vercel, Backend Cloud Railway, & Bot WA saling meminjam kuota IP gratis yang terpisah.
5. **Lapis 4 (Sintesis Knowledge Base Lokal)**: Tetap menyajikan rangkuman akurat dari materi lokal bila seluruh jaringan LLM eksternal sedang padat bersamaan.

---

## Cara Menjalankan

### 1. Pakai Langsung di Browser (0 Detik Setup)
Buka **`https://zaa-ds.vercel.app`**. Website otomatis terhubung ke klaster 2 node Cloud Backend Railway Round Robin dengan cadangan Browser WASM.

### 2. Tarik Paket Docker Resmi dari GitHub Packages (GHCR)
```bash
# Backend FastAPI (IPython Kernel, SQLite, DuckDB, 21 Dataset, Workspace, AI Router)
docker pull ghcr.io/gauzamf22/zaa-ds-backend:latest
docker run -p 8000:10000 ghcr.io/gauzamf22/zaa-ds-backend:latest

# Frontend Next.js 15 Standalone
docker pull ghcr.io/gauzamf22/zaa-ds-frontend:latest
docker run -p 3000:3000 ghcr.io/gauzamf22/zaa-ds-frontend:latest
```

### 3. Jalankan Penuh Lokal dengan Docker Compose (GPU RTX Ready)
```bash
git clone https://github.com/gauzamf22/ZAA-DS.git
cd ZAA-DS

# Opsional: unduh dataset Big Data Parquet 1,74 juta baris (lokal)
python scripts/fetch_bigdata_kaggle.py

# Jalankan backend (:8000) dan frontend (:3000)
cd website
docker compose up -d --build
```

### 4. Quickstart Python Lokal (Jupyter & Skrip Asli)
```bash
python -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt
python scripts/check_env.py
python scripts/fetch_data.py
python scripts/make_extra_data.py
python scripts/make_pcd_image_datasets.py
python scripts/setup_sql.py
python scripts/build_visuals.py
python scripts/run_all.py
python scripts/build_pdf.py
```

---

## Cara Setup Bot WhatsApp Pribadi (Untuk Masing Masing Pengguna)

Setiap pengguna open source **ZAA'DS** bisa menjalankan **Bot Pengingat Jadwal Belajar 07:00 WIB & AI Tutor WhatsApp** sendiri memakai nomor HP cadangan:

### Langkah 1: Siapkan Konfigurasi `.env` Pribadi
```bash
git clone https://github.com/gauzamf22/ZAA-DS.git
cd ZAA-DS/website/wa-bot
cp .env.example .env
```
Isi berkas `.env` dengan nomor milikmu sendiri:
```env
WA_BOT_NUMBER=62812xxxxxxxx       # Nomor WA khusus bot (format 62 tanpa +)
WA_TARGET_NUMBER=62895xxxxxxxx    # Nomor WA utama kamu penerima pengingat
WA_AUTH_MODE=qr                   # Login paling mudah via scan QR
REMINDER_CRON=0 7 * * *           # Jadwal pengingat otomatis setiap 07:00 WIB
REMINDER_TZ=Asia/Jakarta
SITE_URL=https://zaa-ds.vercel.app
# Opsional (untuk jawaban AI kilat 0,25 detik):
# GROQ_API_KEY=gsk_...
```

### Langkah 2: Jalankan Lokal & Scan QR WhatsApp
```bash
pnpm install
pnpm start
```
1. Di terminal akan muncul **QR Code**.
2. Buka WhatsApp di HP nomor bot -> **Titik Tiga -> Perangkat Tertaut -> Tautkan Perangkat** -> scan QR.
3. Begitu tersambung, bot langsung merespons perintah WhatsApp: `jadwal`, `selesai`, `kuis` (balas `A`/`B`/`C`/`D`), `progres`, `minggu 12`, `link`, `menu`, atau ketik pertanyaan bebas apa saja ke AI Tutor.

### Langkah 3 (Opsional): Deploy 24/7 di Railway (Tetap Hidup Saat Laptop Mati)
1. Setelah sukses scan QR di Langkah 2, ekspor sesi login aman ke base64:
   ```bash
   pnpm run export-auth
   ```
2. **Matikan `pnpm start` di laptop** (`Ctrl + C`) agar sesi WhatsApp tidak bentrok (`kode 440`).
3. Deploy folder repo di `https://railway.com/new`, set variabel `RAILWAY_DOCKERFILE_PATH=website/wa-bot/Dockerfile`, `WA_BOT_NUMBER`, `WA_TARGET_NUMBER`, `SITE_URL`, dan tempelkan output langkah 1 ke variabel `WA_AUTH_BUNDLE`.

---

## Lapisan Keamanan (Security Audit)

**ZAA'DS** telah diaudit mengikuti metodologi keamanan **Cloudflare Security Audit** dengan 7 lapisan perlindungan aktif:

1. **Isolasi & Sanitasi Kernel Cloud**: Seluruh variabel rahasia (`*KEY*`, `*TOKEN*`, `*SECRET*`, `*PASSWORD*`, `RAILWAY_*`) dibuang dari proses anak IPython Kernel; perintah sistem sensitif (`subprocess`, `socket`, `ctypes`, `os.system`, `/etc/`, `/proc/`) diblokir pada mode cloud publik dengan batas `RLIMIT_CPU` 25 detik dan `RLIMIT_FSIZE` 16 MB.
2. **Kunci SQL Read Only & Anti LFI DuckDB**: SQLite dibuka dalam mode baca murni (`?mode=ro`), sedangkan DuckDB mematikan `enable_external_access` dan `allow_community_extensions` serta memblokir fungsi pembaca berkas arbitrer (`read_text`, `read_csv`, `COPY`, `ATTACH`, `INSTALL`, `LOAD`).
3. **Anti XSS Diagram & Markdown**: Mermaid dirender pada `securityLevel: "strict"` agar tidak ada eksekusi JavaScript berbahaya di dalam diagram SVG.
4. **Anti Path Traversal & Kuota Storage**: Seluruh akses berkas memakai validasi `.resolve()` dan `is_relative_to(base)`, dilengkapi pembatasan ukuran file (512 KB/berkas, 25 MB total workspace cloud), pembatasan CSV submission (2 MB), dan kunci tulis notebook publik pada server cloud.
5. **CORS Ketat & HTTP Security Headers**: CORS hanya mengizinkan domain resmi `zaa-ds.vercel.app` & `localhost:3000` (`allow_credentials=False`), ditambah header `Strict-Transport-Security`, `X-Content-Type-Options: nosniff`, `X-Frame-Options`, `Referrer-Policy`, dan `Permissions-Policy`.
6. **Klaster 2 Node Round Robin, Circuit Breaker, Anti OOM, & Rate Limiter**: Membatasi maksimal 4 kernel aktif per node cloud dengan pembersih otomatis kernel idle 5 menit, batas RAM 88%, pelindung *rate limit* per IP, batas konkurensi Uvicorn, serta *failover* otomatis ke **Browser Pyodide WASM** agar server tidak pernah down saat ramai pengunjung.
7. **Isolasi Privasi Chat per Pengguna**: Sesi chat tersimpan lokal di browser masing masing pengguna dan disinkronkan per `client_id` unik sehingga riwayat antar pengunjung tidak pernah tercampur.

Lihat rincian kebijakan pelaporan kerentanan di [SECURITY.md](SECURITY.md).

---

## Urutan Belajar 38 Notebook

<details>
<summary><strong>Lihat daftar lengkap 22 Notebook Wajib Inti (Klik untuk buka)</strong></summary>

1. `notebooks/00_mulai_di_sini.ipynb`
2. `notebooks/01_python_untuk_data.ipynb`
3. `notebooks/02_numpy.ipynb`
4. `notebooks/03_pandas_dasar.ipynb`
5. `notebooks/04_data_cleaning.ipynb`
6. `notebooks/05_visualisasi_dan_eda.ipynb`
7. `notebooks/06_statistika_dan_ab_testing.ipynb`
8. `notebooks/07_sql_dasar_sampai_window.ipynb`
9. `notebooks/08_ml_fondasi_dan_pipeline.ipynb`
10. `notebooks/09_regresi_end_to_end.ipynb`
11. `notebooks/10_klasifikasi_dan_metrik_bisnis.ipynb`
12. `notebooks/11_feature_engineering_gbdt_explainability.ipynb`
13. `notebooks/16_simulasi_ara_its.ipynb`
14. `notebooks/17_template_notebook_ara.ipynb`
15. `notebooks/12_unsupervised_clustering_pca_anomaly.ipynb`
16. `notebooks/13_time_series_forecasting.ipynb`
17. `notebooks/14_nlp_dasar_tfidf.ipynb`
18. `notebooks/15_deep_learning_dasar_mlp.ipynb`
19. `notebooks/18_ai_modern_rag_demo.ipynb`
20. `notebooks/19_computer_vision_pipeline_lengkap.ipynb`
21. `notebooks/20_nlp_pipeline_lengkap.ipynb`
22. `notebooks/21_llm_tokenizer_attention_rag_evaluasi.ipynb`

</details>

### 6 Notebook Opsional (`notebooks/optional/`) & 10 Notebook Lanjutan (`notebooks/advanced/`)
* **Opsional**: ML dari nol, Bayesian A/B Testing, Attention dari nol, Recommender, Causal DiD, hingga `06_cv_image_enhancement_lanjut.ipynb`.
* **10 Notebook Lanjutan (`notebooks/advanced/`)**:
  * `a01_xgboost_lightgbm_catboost_optuna_shap.ipynb` *(Trio GBDT + Optuna + SHAP)*
  * `a02_imbalanced_credit_stroke_calibration.ipynb` *(Imbalanced Tabular + Kalibrasi + Threshold)*
  * `a03_bigdata_duckdb_polars_parquet_million_rows.ipynb` *(Big Data Tabular DuckDB & Polars)*
  * `a04_pytorch_gpu_cnn_transfer_learning.ipynb` *(PyTorch GPU & Transfer Learning)*
  * `a05_transformers_nlp_finetuning_sentiment.ipynb` *(Transformers NLP & Fine Tuning)*
  * `a06_rag_vector_search_evaluation_agent.ipynb` *(Hybrid RAG, Reranking & Agent Loop)*
  * `a07_mlops_packaging_fastapi_drift_hf_deploy.ipynb` *(MLOps, FastAPI, ONNX & PSI Drift)*
  * `a08_pengolahan_citra_digital_step_by_step.ipynb` *(PCD dari Akuisisi Citra sampai Segmentasi Otsu)*
  * `a09_cv_klasik_ml_dan_deep_learning_cnn.ipynb` *(HOG/LBP/Hu Moments + ML Klasik vs CNN PyTorch)*
  * `a10_tabular_grandmaster_oof_target_encoding_dan_tabular_dl.ipynb` *(OOF Target Encoding, GroupKFold, Rank Blending, Neural Tabular MLP, & Optimasi Threshold)*

---

## Struktur Monorepo

| Lapis | Folder | Tanggung Jawab |
|---|---|---|
| **Website Frontend** | `website/frontend/` | Next.js 15 (`pnpm`), Logo & Apple Icon `ZAA'DS`, Shiki, CodeMirror 6, KaTeX, Mermaid, Pyodide, sql.js, Workspace Hub |
| **Website Backend** | `website/backend/` | FastAPI Python 3.13, IPython Kernel Pool, WebSocket Streaming, SQLite & DuckDB, Workspace API, RAG |
| **Bot WhatsApp 24/7** | `website/wa-bot/` | Baileys v7 + Cron 07:00 WIB (jadwal harian, kuis interaktif, progres, & AI Tutor dari WhatsApp) |
| **Katalog & Kuis** | `website/shared/` | 470 soal kuis JSON, 30 latihan SQL, 12 kasus, 14 algoritma + rumus statistika, 21 dataset, 55 repo GitHub |
| **Kurikulum & Teori** | `kurikulum/`, `docs/` | 57 pertemuan mingguan, 15 dokumen inti, 15 deep dive, handbook, PDF, 15 diagram |
| **Praktik & Data** | `notebooks/`, `data/`, `sql/`, `src/`, `scripts/` | 38 notebook, dataset lokal/Kaggle/Lomba/PCD/Big Data, `belajar.db`, utilitas & skrip otomasi |
| **CI/CD & Packages** | `.github/workflows/`, `render.yaml`, `railway.json` | Validasi otomatis, pytest, build Next.js & Docker, publikasi otomatis GHCR `zaa-ds-*` |

---

## Alur Data Science & 7 Aturan Emas Belajar

```mermaid
flowchart TD
    A[Pertanyaan bisnis] --> B[Pahami data]
    B --> C[Bersihkan data]
    C --> D[EDA dan visualisasi]
    D --> E[Feature engineering]
    E --> F[Baseline model]
    F --> G[Evaluasi dan error analysis]
    G --> H{Naik CV?}
    H -- belum --> I[Ubah satu hal dan uji hipotesis]
    I --> E
    H -- ya --> J[Model final dan threshold]
    J --> K[Storytelling dan keputusan]
    K --> L[Deploy dan monitoring]
```

1. Tulis ulang kode dari ingatan. Jangan sekadar copy paste.
2. Setiap grafik harus memiliki satu insight dan satu keputusan.
3. Setiap eksperimen mengubah satu hal. Catat hipotesis, skor CV, dan keputusan.
4. Jangan menyentuh test set untuk memilih model.
5. Jangan memakai fitur yang tidak tersedia saat prediksi (cegah data leakage).
6. Setiap error dicatat di learning log: masalah, penyebab, solusi.
7. Seminggu sekali buka notebook kosong di `/workspace` lalu ulangi alur EDA sampai baseline tanpa melihat catatan.

---

## Roadmap 1 Tahun & Kontribusi Open Source

* **Bulan 1**: Orientasi, Python, NumPy, Pandas, cleaning, visualisasi, statistik, & SQL.
* **Bulan 2**: Fondasi ML Tabular, regresi, klasifikasi, feature engineering, GBDT, explainability, & simulasi Lomba.
* **Bulan 3**: Unsupervised, time series, NLP, deep learning dasar, & AI modern.
* **Bulan 4 sampai 6**: Pengolahan Citra Digital (PCD), CV Klasik + ML, Tabular Grandmaster, proyek nyata, MLOps, deployment, & portofolio.
* **Bulan 7 sampai 12**: Spesialisasi Deep Learning, LLM/RAG/Agents, Big Data & GPU tuning, mock interview, & persiapan Lomba.

**Ingin ikut berkontribusi?** Fork repositori ini, buat branch baru, tambahkan notebook/studi kasus/perbaikan, pastikan `node website/frontend/scripts/validate-content.mjs` lulus 100%, lalu kirimkan Pull Request!

---

## Perbandingan ZAA'DS dengan Platform Belajar Lain

Kenapa **ZAA'DS** dirancang untuk jauh lebih unggul dan praktis dibanding jalur belajar biasa?

| Aspek | **ZAA'DS (Open Source)** | Kaggle Learn | Bootcamp / Kursus Berbayar | Google Colab + YouTube | Platform Interaktif Berbayar |
|---|---|---|---|---|---|
| **Biaya & Lisensi** | **100% Gratis (MIT License)**, bisa di *self host* & dikustomisasi | Gratis, tetapi materi terbatas dasar | Jutaan rupiah, akses sering berakhir | Gratis, tetapi tidak terstruktur | Langganan bulanan berbayar |
| **Kelengkapan Kurikulum** | **Utuh 57 Minggu**: Python, SQL, Big Data, Tabular Grandmaster, PCD, CV, Deep Learning, LLM/RAG, & MLOps | Kursus mikro terpisah tanpa peta 1 tahun | Bervariasi, jarang sampai Tabular DL, PCD, & MLOps produksi | Terpecah di puluhan channel & sering usang | Umumnya berhenti di level pemula/menengah |
| **Eksekusi Kode & GPU** | **Hibrida 3 Lapis**: Docker Lokal GPU RTX + Klaster Cloud 2 Node Round Robin + Browser WASM offline | Cloud dengan batas kuota mingguan & tanpa integrasi lokal | Biasanya hanya video tanpa lab terintegrasi | Sesi sering putus (*timeout*) & wajib unggah ulang data | Sandbox sempit, tidak bisa buat struktur proyek bebas |
| **Workspace & Proyek Bebas** | **Ada `/workspace`**: buat folder, 5 template `.ipynb`, `.py`, `.sql`, `.md` | Notebook satu file per kernel | Tidak tersedia | File tercecer di Google Drive | Tidak tersedia |
| **Kuis, SQL, & Rumus** | **470 Kuis koreksi instan** + 30 SQL Auto Grader (SQLite & DuckDB) + **Rumus KaTeX dipetakan ke Python** | Latihan pendek tanpa kamus rumus ke sintaks | Kuis jarang interaktif instan | Tidak ada auto grader atau kuis | Ada latihan, tetapi terbatas bahasa Inggris |
| **AI Tutor & Pengingat Harian** | **AI Tutor Gratis 5 Lapis Anti Macet** (tersambung RAG 450+ chunk + riwayat sesi) & **Bot WA 07:00 WIB** | Tidak ada AI Tutor kurikulum lokal | Mentor antre & terbatas jam kerja | Harus copy paste manual ke chat luar | AI terbatas paywall berbayar |
| **Bahasa & Aksesibilitas** | **100% Bahasa Indonesia** ramah pemula dengan analogi nyata | Bahasa Inggris | Campuran | Campuran & tidak konsisten | Bahasa Inggris |

### 5 Keunggulan Utama ZAA'DS
1. **Satu Pintu dari Nol sampai Produksi**: Tidak perlu berpindah antara 20 tab untuk belajar teori, matematika, kode Python, SQL Big Data, Pengolahan Citra Digital, hingga MLOps.
2. **Tidak Pernah Down Saat Ramai**: Klaster 2 node Round Robin di Railway secara otomatis menyeimbangkan beban dan langsung jatuh ke **Browser WASM (Pyodide + sql.js)** bila trafik melonjak tinggi.
3. **Jembatan Matematika ke Kode**: Setiap algoritma & rumus statistika ditulis memakai persamaan **KaTeX** lengkap dengan tabel pemetaan setiap simbol rumus langsung ke baris sintaks Python.
4. **Siap Dipakai Pribadi Maupun Komunitas**: Sudah dilengkapi sistem akun **Sign Up / Sign In** terisolasi per pengguna, penyimpanan sesi chat ganda (`localStorage` + PostgreSQL), serta paket Docker resmi di GHCR.
5. **Teruji Keamanan 7 Lapis**: Diaudit mengikuti standar *Cloudflare Security Audit* sehingga aman dibuka publik maupun dijalankan mandiri.

---

## Arsitektur Lengkap ZAA'DS (Frontend, Backend, AI, Database, & Keamanan)

> **Tip Interaktif di GitHub**: Arahkan kursor ke pojok kanan atas setiap diagram di bawah untuk memakai tombol **Zoom In, Zoom Out, Pan (geser), dan Reset** secara interaktif langsung di halaman README ini.

### 1. Arsitektur Sistem End to End (Hibrida 3 Lapis + Klaster 2 Node)

```mermaid
flowchart TD
    User["Pengunjung & Member (HP / Tablet / Desktop)"] --> Vercel["Frontend Next.js 15 di Vercel (zaa-ds.vercel.app)"]

    subgraph FrontendLayer["Lapisan Frontend & Client"]
        Vercel --> Landing["Landing Page Interaktif (Three.js + PowerShell 3D)"]
        Vercel --> Workbench["Workbench (57 Minggu, 38 Notebook, Workspace, SQL, Algoritma)"]
        Vercel --> AuthUI["Autentikasi (/auth) & Pantauan Owner (/admin)"]
        Vercel --> WASM["Fallback Instan Browser WASM (Pyodide Python + sql.js)"]
        Vercel --> LB["Client Round Robin Load Balancer + Circuit Breaker"]
    end

    LB -->|"Prioritas 1: Saat Docker Nyala"| LocalDocker["Docker Lokal (FastAPI :8000 + GPU RTX 4050 + Parquet 1,74 Juta Baris)"]
    LB -->|"Prioritas 2: Round Robin Node 1"| Node1["Railway Node 1: ds-backend (FastAPI + Kernel Pool + DuckDB)"]
    LB -->|"Prioritas 2: Round Robin Node 2"| Node2["Railway Node 2: ds-backend-2 (FastAPI + Kernel Pool + DuckDB)"]
    LB -->|"Prioritas 3: Saat Penuh / Offline"| WASM

    Node1 --> PG[("Shared PostgreSQL di Railway (Users, Presence, Events, Chat Sessions)")]
    Node2 --> PG
    LocalDocker --> SQLiteLocal[("SQLite Lokal (app_progress.db & belajar.db)")]

    Vercel --> AIRouter["Router AI Gratis 5 Lapis (/api/ai/chat)"]
    Node1 --> AIRouter
    Node2 --> AIRouter
    WABot["Bot WhatsApp 24/7 di Railway (Baileys v7 + Cron 07:00 WIB)"] --> AIRouter
    WABot --> WAUser["WhatsApp Pengguna (Jadwal, Kuis, & Tanya AI)"]
```

### 2. Arsitektur Frontend, Autentikasi, & Pemantauan Live Owner

```mermaid
flowchart LR
    Browser["Browser Pengguna"] --> Shell["AppShell (Sticky Sidebar + Navbar Dinamis)"]
    Shell -->|"Belum Login"| GuestBtn["Tombol Masuk (/auth) + Visitor ID Anonim"]
    Shell -->|"Sudah Login"| MemberBtn["Navbar Statis Workspace (/workspace) + Token JWT"]
    Shell -->|"Role = Owner"| OwnerBtn["Badge & Menu Pantauan Live Owner (/admin)"]

    Shell --> Tracker["Activity Tracker (page_view + Heartbeat 35 dtk)"]
    Tracker -->|"POST /api/auth/telemetry"| BackendAuth["FastAPI Auth & Telemetry Router"]
    BackendAuth --> PGDB[("PostgreSQL: users, user_presence, user_events")]

    OwnerBtn -->|"GET /api/auth/admin/overview (Auto Refresh 10 dtk)"| BackendAuth
    BackendAuth -->|"Verifikasi Role Owner (401/403 untuk Non Owner)"| AdminDash["Dashboard Live: Online Now, Daftar User, Log Aktivitas, Top Pages"]

    Browser --> ChatUI["AI Chat Panel (200 Sesi + Cross Tab Sync)"]
    ChatUI --> LS["localStorage (Simpan Instan & Flush pagehide)"]
    ChatUI -->|"PUT/GET /api/progress/chat-sessions (per user_id)"| PGDB
```

### 3. Arsitektur Router AI Tutor Gratis 5 Lapis Anti Macet

```mermaid
sequenceDiagram
    autonumber
    actor Pengguna
    participant UI as Chat UI (Web / WA Bot)
    participant RAG as Local BM25 RAG (452+ Chunk)
    participant L0 as Lapis 0: 6 Free API Keys (Opsional)
    participant L1 as Lapis 1: OVHcloud (Round Robin 3 Model Cepat)
    participant L2 as Lapis 2: Pollinations (4 Jalur Tanpa Kunci)
    participant L3 as Lapis 3: Cross IP Cloud Hop (Node 1 & 2)
    participant L4 as Lapis 4: Local RAG Synthesizer

    Pengguna->>UI: Kirim pertanyaan (Guide / Tulis Kode / Debug)
    UI->>RAG: Cari 3 kutipan materi paling relevan
    RAG-->>UI: Kembalikan konteks kurikulum lokal
    UI->>L0: Cek kunci gratis (Groq / Cerebras / Gemini / dll)
    alt Kunci Lapis 0 tersedia & sehat
        L0-->>UI: Stream jawaban bersih (0,2 sampai 0,5 dtk)
    else Lanjut ke Lapis 1 (Zero Key)
        UI->>L1: Panggil model non reasoning (Llama 3.3 / Mistral / Qwen2.5)
        alt OVHcloud OK
            L1-->>UI: Stream jawaban (ThinkStreamFilter aktif)
        else HTTP 429 (Short Circuit Instan)
            UI->>L2: Rotasi 4 jalur Pollinations (stream -> fast -> direct)
            alt Pollinations OK
                L2-->>UI: Kembalikan jawaban bersih
            else Lompat Lintas IP Server
                UI->>L3: Hop Round Robin ke IP Server Railway (kuota terpisah)
                alt Cloud Hop OK
                    L3-->>UI: Stream jawaban dari IP cadangan
                else Semua server luar padat bersamaan
                    UI->>L4: Sintesis jawaban langsung dari chunk RAG lokal
                    L4-->>UI: Jawaban lokal (tidak pernah error buntu)
                end
            end
        end
    end
    UI-->>Pengguna: Tampilkan jawaban bersih & simpan ke sesi chat
```

### 4. Arsitektur Keamanan 7 Lapis (Cloudflare Security Audit)

```mermaid
flowchart LR
    Req["HTTP / WebSocket Request"] --> Hdr["1. HTTP Security Headers (HSTS, nosniff, X-Frame, Permissions)"]
    Hdr --> CORS["2. CORS Whitelist Ketat (zaa-ds.vercel.app & localhost)"]
    CORS --> RL["3. Per IP Sliding Window Rate Limiter + Uvicorn Concurrency Cap"]
    RL --> AuthCheck["4. PBKDF2 SHA 256 (260k) + HMAC JWT & Owner Role Guard"]
    AuthCheck --> RouteSplit{"Jenis Endpoint"}

    RouteSplit -->|"Python Kernel"| KGuard["5. Cloud Kernel Sandbox (Env Sanitized, Blokir OS/Subprocess, RLIMIT CPU/FSIZE, Anti OOM 4 Kernel)"]
    RouteSplit -->|"SQL Studio"| SGuard["6. SQLite Read Only (?mode=ro) + DuckDB enable_external_access=false (Anti LFI)"]
    RouteSplit -->|"Workspace & File"| FGuard["7. Path resolve() + is_relative_to() + Kuota 512 KB/file & 25 MB + Mermaid Strict XSS"]
```

### Ringkasan Tech Stack Lengkap

| Lapisan | Teknologi & Komponen |
|---|---|
| **Frontend & UI** | Next.js 15 (App Router, SSG/SSR), React 19, TypeScript, Tailwind CSS, Three.js (3D PowerShell Hero), CodeMirror 6, Shiki, KaTeX, Mermaid (`strict`), Pyodide WASM, sql.js |
| **Backend & Compute** | FastAPI (Python 3.13), Uvicorn (bounded concurrency), IPython / Jupyter Kernel Pool (WebSocket streaming & Variable Inspector), DuckDB OLAP, Polars, PyArrow, Scikit Learn, LightGBM, XGBoost, Pillow |
| **Database & Storage** | Dual Driver: Shared **PostgreSQL** (`psycopg2`) pada klaster cloud Railway + **SQLite** lokal (`belajar.db`, `kaggle_lab.db`, `app_progress.db`), ditambah sinkronisasi `localStorage` lintas tab |
| **AI & RAG Engine** | BM25 Full Knowledge RAG (452 sampai 906 chunk), Router AI 5 Lapis (6 penyedia Free Tier opsional + 17 model OVHcloud + 4 jalur Pollinations + Cross IP Hop + Local RAG Fallback), `ThinkStreamFilter` |
| **DevOps, SEO, & Bot** | Vercel (`zaa-ds.vercel.app`, 143 URL dynamic `sitemap.xml`, JSON LD `@graph`), Railway (2 Node Round Robin + Postgres + Bot WA Baileys v7), GitHub Actions CI/CD, GHCR Docker Packages (`zaa-ds-*`) |

---

## Statistik Repositori Live (Auto Update)

Seluruh penghitung **Stars**, **Watchers**, **Forks**, dan grafik **Star History** di bawah ini diperbarui otomatis secara real time langsung dari GitHub setiap kali halaman dibuka.

<div align="center">

[![Live Stars](https://img.shields.io/github/stars/gauzamf22/ZAA-DS?style=social&cacheSeconds=60)](https://github.com/gauzamf22/ZAA-DS/stargazers)
&nbsp;
[![Live Watchers](https://img.shields.io/github/watchers/gauzamf22/ZAA-DS?style=social&cacheSeconds=60)](https://github.com/gauzamf22/ZAA-DS/watchers)
&nbsp;
[![Live Forks](https://img.shields.io/github/forks/gauzamf22/ZAA-DS?style=social&cacheSeconds=60)](https://github.com/gauzamf22/ZAA-DS/forks)
&nbsp;
[![Last Commit](https://img.shields.io/github/last-commit/gauzamf22/ZAA-DS?style=flat-square&color=2f7d57&label=Update%20Terakhir&cacheSeconds=60)](https://github.com/gauzamf22/ZAA-DS/commits/main)

<br />

<a href="https://github.com/gauzamf22/ZAA-DS/stargazers">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://zaa-ds.vercel.app/api/github-stars-svg?theme=dark" />
    <source media="(prefers-color-scheme: light)" srcset="https://zaa-ds.vercel.app/api/github-stars-svg?theme=light" />
    <img alt="ZAA'DS Live Star History Real Time" src="https://zaa-ds.vercel.app/api/github-stars-svg?theme=dark" width="100%" />
  </picture>
</a>

</div>

---

## Lisensi

Dilisensikan di bawah **MIT License**. Lihat berkas [LICENSE](LICENSE) untuk rincian lengkap.

<div align="center">
  <br />
  <sub>Dibangun dengan semangat open source oleh <strong>ZAA'DS</strong> • <em>From Beginner to Advanced</em></sub>
</div>
