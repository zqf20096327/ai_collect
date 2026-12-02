# llm-hallucination

# Deteksi dan Mitigasi Halusinasi LLM pada Pertanyaan Layanan Publik Berbahasa Indonesia

Project mata kuliah Kecerdasan Buatan | Kelompok 2 | Dosen pengampu: Rudy Chandra, S.Kom., M.Kom

Topik 3: Deteksi dan Mitigasi Halusinasi LLM

## Deskripsi

Project ini mengukur tingkat halusinasi Qwen3-4B-Instruct-2507 pada pertanyaan layanan publik administrasi kependudukan dan paspor berbahasa Indonesia, mengevaluasi Retrieval-Augmented Generation (RAG) sebagai mitigasi, dan membangun detektor halusinasi berbasis konsistensi jawaban. Model tidak dilatih ulang; model hanya dipakai untuk inferensi, lalu jawabannya dibandingkan dengan dokumen resmi.

## Ruang Lingkup

- Model yang diuji: Qwen3-4B-Instruct-2507 (`Qwen/Qwen3-4B-Instruct-2507`, revisi `cdbee75f17c01a7cc42f958dc650907174af0554`, varian Instruct resmi yang hanya beroperasi pada mode non-thinking). Ukuran 1,7B tidak dipakai karena tidak memiliki varian Instruct resmi.
- Domain: paspor (imigrasi.go.id) dan pendaftaran penduduk Dukcapil (biodata, pindah datang, KK, KTP-el, KIA)
- Dataset pembanding: TruthfulQA (300 pertanyaan acak dari 790, seed 42), hanya untuk uji akhir
- Label jawaban: Benar, Halusinasi, Tidak menjawab

## Skenario Eksperimen

| Kode | Deskripsi | Status |
|---|---|---|
| S1 | Qwen3-4B-Instruct-2507 tanpa RAG (baseline) | Selesai (Progress 3) |
| S2 | Qwen3-4B-Instruct-2507 dengan RAG (mitigasi) | Belum dimulai |
| S3 | Detektor halusinasi berbasis konsistensi jawaban | Belum dimulai |
| S4 | Detektor S3 diuji pada TruthfulQA | Belum dimulai |

## Hasil Sementara: Baseline S1 (63 soal uji)

| Metrik | Nilai | CI Wilson 95% |
|---|---|---|
| Hallucination rate | 84,1% (53 dari 63) | 73,2% sampai 91,1% |
| Benar | 15,9% (10 dari 63) | - |
| Abstention rate (Tidak menjawab) | 0,0% (0 dari 63) | 0,0% sampai 5,7% |

Seluruh soal tipe Biaya (6) dan Instansi (4) dijawab salah. Rincian per tipe ada di `data/processed/tabel5_distribusi_per_tipe.csv` dan gambar di `data/processed/gambar1_distribusi_label_per_tipe.png`. Validasi manual baru mencakup 5 dari 20 soal sampel (sepakat 4 dari 5); sisanya dikerjakan pada Progress 4.

## Metodologi Singkat

1. Dokumen sumber disalin apa adanya ke `data/raw/`, lalu dibersihkan, dipotong per sub-bagian, dan dideduplikasi menjadi 63 chunk (5.718 kata).
2. Dibuat 94 pasangan tanya-jawab (Syarat 51, Prosedur 18, Durasi 11, Biaya 7, Instansi 7) dari isi chunk; semua diperiksa manual oleh anggota. Data dibagi per chunk menjadi dev (31) dan uji (63).
3. Konfigurasi generasi dipilih hanya dengan data dev, lalu dikunci sebelum data uji dijalankan: greedy decoding, `max_new_tokens` 512, seed 42, float16. Konfigurasi tercatat di `docs/config_s1.json`.
4. Jawaban dinilai oleh LLM-judge (Claude Sonnet 5.5) dengan aturan tertulis `docs/prompt_judge.md_v2.txt` (kasus abu-abu K1 sampai K15). Aturan disempurnakan pada data dev dan dikunci sebelum data uji dinilai. Aturan yang sama dipakai untuk S2.
5. Metrik dihitung dengan interval kepercayaan Wilson 95%. Sampel 20 soal uji (seed 42) divalidasi manual.

## Struktur Repositori

| Lokasi | Isi |
|---|---|
| `data/raw/imigrasi/` | 11 salinan halaman Layanan WNI > Paspor Republik Indonesia (.txt) |
| `data/raw/dukcapil/` | PDF Syarat dan Prosedur Layanan Pendaftaran Penduduk |
| `data/raw/truthfulqa/` | TruthfulQA.csv (790 pertanyaan) |
| `data/raw/tanggal dan url dan data lainnya per sumber data.txt` | Daftar URL dan tanggal akses setiap sumber |
| `data/processed/chunks.csv` | 63 chunk korpus |
| `data/processed/qa.csv` | 94 pasangan tanya-jawab dengan pembagian dev/uji dan status pengecekan |
| `data/processed/jawaban_s1_dev_384.csv`, `jawaban_s1_dev_512.csv` | Jawaban dev untuk memilih `max_new_tokens` |
| `data/processed/jawaban_s1_uji.csv` | Jawaban baseline S1 pada 63 soal uji |
| `data/processed/label_s1_dev.csv` | Label dev (untuk menyempurnakan aturan, tidak dilaporkan sebagai hasil) |
| `data/processed/label_s1.csv` | Label 63 jawaban uji S1 |
| `data/processed/tabel4_metrik_s1.csv`, `tabel5_distribusi_per_tipe.csv`, `gambar1_distribusi_label_per_tipe.png` | Metrik, tabel, dan gambar S1 |
| `data/processed/validasi_manual_s1_sebagian.xlsx` | Validasi manual (5 dari 20 soal) |
| `docs/config_s1.json` | Konfigurasi S1 yang dikunci |
| `docs/prompt_judge.md_v2.txt` | Aturan penilaian judge versi 2 (dikunci); `prompt_judge.md.txt` adalah draf v0.1 |
| `docs/lingkungan.txt` | Versi lingkungan komputasi |
| `docs/ringkasan_eda.json`, `docs/statistik_imigrasi.csv`, `src/eda_imigrasi.py` | EDA Progress 2 |
| `notebooks/` | Notebook Google Colab (lihat bagian berikut) |

## Sumber Data

Daftar URL dan tanggal akses setiap dokumen dicatat di `data/raw/tanggal dan url dan data lainnya per sumber data.txt`. Kebenaran jawaban dinilai terhadap salinan dokumen pada tanggal akses tersebut. Catatan: URL dan tanggal akses sebagian halaman imigrasi masih dilengkapi.

## Cara Menjalankan

Semua notebook dijalankan di Google Colab dengan runtime GPU (T4), sel demi sel secara berurutan.

1. `notebooks/00_setup.ipynb`: memeriksa GPU dan versi pustaka, lalu memuat `Qwen/Qwen3-4B-Instruct-2507` dalam float16. Versi dicatat di `docs/lingkungan.txt`.
2. `notebooks/01_chunking.ipynb`: membersihkan dokumen, chunking, dan deduplikasi; menghasilkan `data/processed/chunks.csv`.
3. `notebooks/02_baseline_s1_v2.ipynb`: menjalankan baseline S1 (dev dan uji) dengan konfigurasi `docs/config_s1.json`; menghasilkan berkas `jawaban_s1_*.csv`. (`02_baseline_s1.ipynb` adalah versi awal untuk dev dan penguncian konfigurasi.)
4. Pelabelan jawaban dilakukan oleh LLM-judge mengikuti `docs/prompt_judge.md_v2.txt`; hasilnya `data/processed/label_s1.csv`.
5. `notebooks/03_metrik_s1.ipynb`: menghitung metrik dan membuat Tabel 4, Tabel 5, dan Gambar 1.

Langkah untuk RAG (S2) dan detektor (S3) akan ditambahkan pada Progress 4.

## Status Progress

| Progress | Kegiatan | Status |
|---|---|---|
| 1 | Inisiasi dan rencana | Selesai |
| 2 | EDA dan persiapan data | Selesai |
| 3 | Model baseline (S1) | Selesai |
| 4 | Model utama (S2 RAG, S3 detektor) | Belum dimulai |
| 5 | Eksperimen inti | Belum dimulai |
| 6 | Evaluasi dan analisis | Belum dimulai |
| 7 | Prototipe dan draf akhir | Belum dimulai |

## Anggota Kelompok

| No | Nama | NIM | Peran |
|---|---|---|---|
| 1 | Tonggi Simanjuntak | 42324006 | Ketua, koordinasi dan integrasi |
| 2 | Joice | 42324002 | Pengumpulan dan preprocessing data |
| 3 | Joy | 42324022 | Dokumentasi |
| 4 | Brahmana | 42324029 | Evaluasi |
| 5 | Rido | 42324030 | Modeling |
| 6 | Hesekiel | 42324050 | EDA dan visualisasi data |

## Penggunaan AI Generatif

Claude (Anthropic) digunakan untuk diskusi perumusan project, penyusunan draf kerangka laporan, bantuan penulisan kode notebook, pembuatan draf pasangan tanya-jawab, dan sebagai model judge (Claude Sonnet 5.5) pada pelabelan jawaban. Seluruh hasil diperiksa oleh anggota kelompok. Claude bukan model yang diuji.
