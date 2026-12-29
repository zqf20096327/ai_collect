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
| **Akal-MCU (IoT & C99)** | **9,3 KB – 481 KB** | **1,3 KB – 132 KB SRAM** | Mikrokontroler offline (**Wemos D1 Mini/ESP8266, ESP32, RP2040, STM32**) |
| **Akal-Voice-ID (TTS)** | **~105 MB – 500 MB** | **~1 GB RAM (CPU)** | Text-to-Speech Bahasa Indonesia & Islami + *5-Second Voice Cloning* offline |

---

## 4 Cara Mudah Menjalankan Model Akal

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

### Cara 4: Jalankan Akal-MCU di IoT & Mikrokontroler (< 1 MB, Pure C99)
Ingin memasang AI Bahasa Indonesia 100% offline di papan mikrokontroler seperti **Wemos D1 Mini (ESP8266)**, **ESP32**, **RP2040**, atau **STM32**?

- **Wemos D1 Mini (ESP8266)**: Buka langsung `mcu/wemos_d1_mini_demo/wemos_d1_mini_demo.ino` di Arduino IDE (sudah teruji langsung di hardware fisik: **21/21 = 100%**, **18,12 ms @ 160 MHz**, lengkap dengan **WiFi Web UI Offline** & mode `LAMPU_KEDIP`).
- **ESP32 / ESP32-S3**: Buka `mcu/esp32_relay_demo/esp32_relay_demo.ino`.
- **General C99 (STM32, RP2040, Linux/macOS)**:
  ```bash
  cd akal-starter/mcu/c99_portable_example
  bash run_c99_demo.sh
  ```

📖 **Panduan Lengkap Flash & Kode C99**: Baca [Panduan Implementasi Akal-MCU di IoT & Mikrokontroler](guides/PANDUAN_MCU_IOT.md).

---

### Cara 5: Jalankan Akal-Voice-ID (TTS Bahasa Indonesia & Voice Cloning Offline)
Ingin mengubah teks Bahasa Indonesia/Islami menjadi suara jernih 24 kHz atau melakukan *5-Second Voice Cloning* langsung di CPU tanpa GPU?

**Jalankan Web Studio Lokal (`http://localhost:8010`):**
```bash
cd akal-starter/voice
bash run_voice.sh
```

**Atau langsung lewat CLI:**
```bash
bash run_voice.sh --cli "Assalamualaikum, suhu ruangan 28°C dengan kelembaban 65%." -o hasil.wav
# Voice cloning 5 detik:
bash run_voice.sh --cli "Halo, ini uji coba suara lokal." -v sampel_5detik.wav --save-voice suara_saya -o cloned.wav
```

**Chat Akal-1B + Suara (Web Studio):**
Web Studio (`http://localhost:8010`) juga punya panel **Ngobrol dengan Akal-1B**: pertanyaan dijawab model lokal lalu jawabannya langsung dibacakan dengan Akal-Voice-ID — memakai suara default, profil suara tersimpan, atau *voice cloning* dari sampel audio 5–10 detik (unggah di panel chat, atau isi nama profil lalu klik **Simpan Profil Suara**).

- **Backend LLM:** endpoint OpenAI-compatible seperti llama.cpp/LM Studio (`AKAL_LLM_URL`, default `http://127.0.0.1:8080/v1/chat/completions`) atau **Ollama** (`AKAL_OLLAMA_BASE`, default `http://127.0.0.1:11434`, model `akal-1b` — otomatis terdeteksi bila Anda memasang Akal-1B lewat `install.sh`).
- **Belum punya Akal-1B?** Panel chat mendeteksi otomatis dan menampilkan tombol **Download Akal-1B (~769 MB)**: model resmi `akal-lm/Akal-1B-GGUF` diunduh ke `~/.akal-models/akal-1b-q4_k_m.gguf` dengan progres; bila Ollama terpasang, model langsung didaftarkan (`ollama create akal-1b`) sehingga chat siap dipakai.
- **Prasyarat voice cloning:** `ffmpeg` harus tersedia di PATH (mis. `sudo apt install ffmpeg` di Ubuntu/WSL atau `brew install ffmpeg` di macOS).

---

### Cara 5: Customer Service (CS) WhatsApp Otomatis (GOWA + Akal-1B RAG)
Ingin mengintegrasikan **Akal-1B** menjadi admin CS WhatsApp untuk toko/bisnis Anda menggunakan data katalog & FAQ lokal?
Kami menyediakan template standar di folder `whatsapp-cs/` yang sudah menerapkan **3 Standar Wajib CS untuk Model 1B** (Prompt Positif anti *false-refusal*, Ekspansi Sinonim Query CS, dan *Post-Processing* gaya bahasa natural).

Ikuti panduan lengkapnya di [Panduan Standar CS WhatsApp (RAG + GOWA)](guides/PANDUAN_CS_WHATSAPP.md):
```bash
cd whatsapp-cs
bash start.sh
```

---

## Tautan Repositori Model (Hugging Face)
- Organisasi Utama: [huggingface.co/akal-lm](https://huggingface.co/akal-lm)
- Akal-1B GGUF: [akal-lm/Akal-1B-GGUF](https://huggingface.co/akal-lm/Akal-1B-GGUF)
- Akal-Nano-270M GGUF: [akal-lm/Akal-Nano-270M-GGUF](https://huggingface.co/akal-lm/Akal-Nano-270M-GGUF)
- Akal-Embed GGUF: [akal-lm/Akal-Embed-GGUF](https://huggingface.co/akal-lm/Akal-Embed-GGUF)
- Akal-Islamic-1B: [akal-lm/Akal-Islamic-1B](https://huggingface.co/akal-lm/Akal-Islamic-1B)
- Akal-MCU (IoT & C99): [akal-lm/Akal-MCU](https://huggingface.co/akal-lm/Akal-MCU)

---

## Catatan Penting & Batasan Realistis
- **Kejujuran Kemampuan Model 1B**: `Akal-1B` adalah model ringan berukuran 1 miliar parameter. Model ini sangat baik untuk obrolan ringan, ringkasan, *routing*, dan tanya-jawab berbasis dokumen yang Anda berikan (RAG). Namun untuk matematika kompleks, *coding* arsitektur besar, atau fakta ensiklopedis tanpa dokumen rujukan, model ringan tetap bisa keliru.
- **Lisensi**: Skrip dan dokumentasi pada repo ini berlisensi **MIT**. Bobot model berbasis Gemma mengikuti **Gemma Terms of Use** dari Google.
