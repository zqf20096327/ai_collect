# Akal Starter — Jalankan AI Lokal di Perangkat Sendiri

Selamat datang di **Akal Starter**, panduan dan paket siap pakai untuk menjalankan ekosistem **Model Akal** (*AI ringan berbahasa Indonesia*) langsung di laptop, PC, maupun HP Anda — **100% offline, gratis, tanpa GPU mahal, dan menjaga privasi data Anda**.

> Model Akal dikembangkan untuk perangkat dengan spesifikasi terbatas (RAM < 1 GB sudah bisa jalan!).

---

## Pilih Model yang Sesuai dengan Perangkat Anda

| Model | Ukuran File | Kebutuhan RAM | Cocok Untuk |
| :--- | :--- | :--- | :--- |
| **Akal-1B** *(Rekomendasi)* | ~768 MB | Min. 2 GB RAM kosong | Laptop/PC standar tanpa GPU, chat harian, ringkas teks, asisten kerja |
| **Akal-Nano-270M** | ~240 MB | Min. 1 GB RAM kosong | HP Android/iPhone atau laptop lawas (RAM 2–4 GB) |
| **Akal-Embed-Indo** | ~119 MB | ~300 MB RAM | Pencarian & tanya-jawab dokumen lokal (`.txt`, `.pdf`) bersama Akal-1B |
| **Akal-Islamic-1B** | ~768 MB | Min. 2 GB RAM kosong | Asisten tanya-jawab dasar keislaman & istilah fikih |

---

## 3 Cara Mudah Menjalankan Model Akal

Pilih cara yang paling nyaman untuk Anda:

### Cara 1: Tanpa Terminal / Tanpa Koding (Paling Mudah untuk Pemula)
Cocok untuk Anda yang ingin langsung pakai aplikasi berantarmuka grafis:
- **Di HP Android / iPhone**: Ikuti [Panduan PocketPal AI](guides/PANDUAN_HP_ANDROID_IOS.md)
- **Di Laptop Windows / Mac / Linux**: Ikuti [Panduan LM Studio & Jan.ai](guides/PANDUAN_GUI_LAPTOP.md)

---

### Cara 2: 1-Baris Perintah via Ollama (Cepat & Otomatis)
Jika Anda nyaman membuka Terminal (Mac/Linux) atau PowerShell (Windows), cukup jalankan installer otomatis kami:

**Linux / macOS:**
```bash
git clone https://github.com/luqni/akal-starter.git
cd akal-starter
bash install.sh
```

**Windows (PowerShell):**
```powershell
git clone https://github.com/luqni/akal-starter.git
cd akal-starter
powershell -ExecutionPolicy Bypass -File install.ps1
```

Installer akan otomatis mengecek Ollama, mengunduh model Akal pilihan Anda, memasang template percakapan yang tepat, dan langsung membuka sesi obrolan.

---

### Cara 3: Web UI Lokal + Tanya-Jawab Dokumen (RAG Offline)
Ingin tampilan web mirip ChatGPT atau CLI praktis yang bisa membaca file `.txt`, `.md`, atau `.pdf` milik Anda secara offline?

Cukup 1 perintah menggunakan skrip siap pakai:

**Linux / macOS:**
```bash
cd akal-starter/web-rag
bash run_rag.sh
```

**Windows (PowerShell):**
```powershell
cd akal-starter\web-rag
powershell -ExecutionPolicy Bypass -File run_rag.ps1
```

Atau jalankan mode **RAG CLI interaktif di terminal** dengan `bash run_rag.sh --cli` (atau `python rag_cli.py --doc contoh_dokumen/panduan_umkm.txt --q "..."`).

📖 **Tutorial Lengkap Implementasi RAG**: Baca [Panduan Implementasi RAG Offline](guides/PANDUAN_IMPLEMENTASI_RAG.md) untuk memahami alur *chunking*, *embedding* (`Akal-Embed-Indo`), dan contoh kode Python siap pakai.

Setelah selesai mengunduh model otomatis (~887 MB total untuk `Akal-1B` + `Akal-Embed-Indo`), buka browser ke **`http://localhost:8000`**.

---

## Tautan Repositori Model (Hugging Face)
- Organisasi Utama: [huggingface.co/akal-lm](https://huggingface.co/akal-lm)
- Akal-1B GGUF: [akal-lm/Akal-1B-GGUF](https://huggingface.co/akal-lm/Akal-1B-GGUF)
- Akal-Nano-270M GGUF: [akal-lm/Akal-Nano-270M-GGUF](https://huggingface.co/akal-lm/Akal-Nano-270M-GGUF)
- Akal-Embed GGUF: [akal-lm/Akal-Embed-GGUF](https://huggingface.co/akal-lm/Akal-Embed-GGUF)
- Akal-Islamic-1B: [akal-lm/Akal-Islamic-1B](https://huggingface.co/akal-lm/Akal-Islamic-1B)

---

## Catatan Penting & Batasan Realistis
- **Kejujuran Kemampuan Model 1B**: `Akal-1B` adalah model ringan berukuran 1 miliar parameter. Model ini sangat baik untuk obrolan ringan, ringkasan, *routing*, dan tanya-jawab berbasis dokumen yang Anda berikan (RAG). Namun untuk matematika kompleks, *coding* arsitektur besar, atau fakta ensiklopedis tanpa dokumen rujukan, model ringan tetap bisa keliru.
- **Lisensi**: Skrip dan dokumentasi pada repo ini berlisensi **MIT**. Bobot model berbasis Gemma mengikuti **Gemma Terms of Use** dari Google.
