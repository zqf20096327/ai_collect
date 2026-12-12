# Prompt UMKM Indonesia

[![Powered by Ezkielyna API](https://ezkielyna.store/badge/powered-by-ezkielyna.svg)](https://ezkielyna.store/)

Kumpulan **45 prompt AI berbahasa Indonesia** yang siap salin untuk UMKM dan developer: jualan di marketplace, membalas chat pelanggan, konten Instagram dan TikTok, SOP dan laporan, keuangan sederhana, coding, otomasi n8n, rekrutmen, dan draf dokumen hukum ringan.

Setiap prompt bisa dipakai di ChatGPT, Claude, Gemini, atau lewat API mana pun. Semua prompt ditulis asli untuk repo ini dan dirilis dengan lisensi [CC BY 4.0](LICENSE).

> English summary: [see below](#english-summary).

## Isi setiap prompt

Satu file Markdown per kebutuhan, di folder `prompts/<kategori>/`, dengan bagian yang selalu sama:

| Bagian | Isi |
|---|---|
| **Tujuan** | Masalah yang diselesaikan dan batasannya |
| **Prompt siap salin** | Teks prompt dengan variabel dalam `{KURUNG_KURAWAL}` yang tinggal diganti |
| **Contoh isi** | Contoh nilai setiap variabel dari usaha yang realistis |
| **Contoh hasil** | Potongan jawaban yang wajar diharapkan |
| **Tips** | Cara mendapat hasil lebih baik dan jebakan yang perlu dihindari |
| **Model yang cocok** | Saran umum: kapan model "flash" yang murah sudah cukup, kapan perlu model yang lebih besar |

## Cara memakai

1. Buka file prompt yang kamu butuhkan dan salin isi blok **Prompt siap salin**.
2. Ganti setiap `{VARIABEL}` dengan data usahamu. Lihat **Contoh isi** bila bingung.
3. Tempel ke asisten AI pilihanmu:
   - **ChatGPT, Claude, Gemini, atau aplikasi chat lain:** tempel langsung di kolom chat. Untuk dipakai berulang, simpan sebagai instruksi khusus, Project, atau Gem.
   - **Lewat API** (bot WhatsApp/Telegram, n8n, Google Sheets, aplikasi sendiri): kirim prompt sebagai pesan `user`, atau bagian aturannya sebagai pesan `system`. Contoh dengan format OpenAI yang didukung banyak penyedia:

```bash
curl https://<base-url-penyedia>/v1/chat/completions \
  -H "Authorization: Bearer $API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "<nama-model>",
    "max_tokens": 800,
    "messages": [
      {"role": "user", "content": "<prompt yang variabelnya sudah diisi>"}
    ]
  }'
```

4. Baca hasilnya sebelum dipakai. Cek angka di spreadsheet, cek fakta produk, dan untuk dokumen hukum minta pemeriksaan ahli.

Menjalankan prompt ini lewat API untuk bot atau otomasi? [Ezkielyna](https://ezkielyna.store/?utm_source=github&utm_medium=readme&utm_campaign=prompt-umkm-indonesia) adalah gateway API AI independen yang kompatibel dengan format OpenAI dan Anthropic, dengan saldo yang bisa dibayar QRIS mulai $0.5.

## Daftar prompt

### Jualan & copywriting (marketplace, IG, TikTok)

| Prompt | Untuk | Tingkat |
|---|---|---|
| [Pesan broadcast WhatsApp promo yang tidak terasa spam](prompts/jualan-copywriting/broadcast-whatsapp-promo.md) | toko yang punya daftar kontak pelanggan | pemula |
| [Deskripsi produk untuk Shopee, Tokopedia, dan marketplace lain](prompts/jualan-copywriting/deskripsi-produk-marketplace.md) | penjual marketplace | pemula |
| [10 hook pembuka video jualan TikTok Shop](prompts/jualan-copywriting/hook-video-tiktok-shop.md) | penjual TikTok Shop dan affiliator | pemula |
| [Ide paket bundling dan penawaran yang tetap untung](prompts/jualan-copywriting/ide-bundling-penawaran.md) | UMKM yang ingin menaikkan nilai belanja per pembeli | menengah |
| [Teks iklan Instagram/Facebook dalam 3 variasi sudut pandang](prompts/jualan-copywriting/iklan-instagram-tiga-variasi.md) | UMKM yang memasang iklan Meta | menengah |
| [Judul produk marketplace yang mudah ditemukan di pencarian](prompts/jualan-copywriting/judul-produk-marketplace.md) | penjual Shopee, Tokopedia, TikTok Shop, Lazada | pemula |

### CS & balas chat

| Prompt | Untuk | Tingkat |
|---|---|---|
| [Membalas komplain pesanan terlambat dengan tenang](prompts/cs-balas-chat/balas-komplain-pesanan-terlambat.md) | admin CS, pemilik toko | pemula |
| [Balasan cepat untuk pertanyaan umum pembeli (stok, ongkir, ukuran)](prompts/cs-balas-chat/balas-pertanyaan-umum-pembeli.md) | admin chat toko online | pemula |
| [Membalas ulasan bintang 1-2 di marketplace atau Google Maps](prompts/cs-balas-chat/balas-ulasan-bintang-rendah.md) | pemilik toko, kafe, jasa lokal | pemula |
| [Follow-up pembeli yang sudah tanya tapi belum bayar](prompts/cs-balas-chat/follow-up-pembeli-belum-bayar.md) | penjual via WhatsApp/DM | pemula |
| [Menyusun FAQ toko dari catatan chat yang berulang](prompts/cs-balas-chat/susun-faq-dari-catatan-toko.md) | pemilik toko yang lelah menjawab pertanyaan yang sama | pemula |
| [Instruksi sistem untuk bot CS WhatsApp atau Telegram](prompts/cs-balas-chat/system-prompt-bot-cs.md) | developer dan pemilik toko yang membuat chatbot | menengah |

### Konten (caption, script video pendek)

| Prompt | Untuk | Tingkat |
|---|---|---|
| [Caption Instagram untuk foto atau Reels produk](prompts/konten/caption-instagram-produk.md) | UMKM dan admin media sosial | pemula |
| [Mengubah pertanyaan pelanggan menjadi ide konten](prompts/konten/ide-konten-dari-pertanyaan-pelanggan.md) | pemilik usaha yang kehabisan ide posting | pemula |
| [Kalender konten 30 hari untuk Instagram dan TikTok](prompts/konten/kalender-konten-30-hari.md) | UMKM yang mengelola media sosial sendiri | pemula |
| [Satu konten panjang dijadikan banyak format (repurpose)](prompts/konten/satu-konten-jadi-banyak-format.md) | UMKM, kreator, tim pemasaran kecil | menengah |
| [Script video pendek 30-60 detik (Reels, TikTok, Shorts)](prompts/konten/script-video-pendek-60-detik.md) | UMKM, kreator, affiliator | menengah |

### Operasional (SOP, laporan)

| Prompt | Untuk | Tingkat |
|---|---|---|
| [Checklist buka dan tutup toko atau outlet](prompts/operasional/checklist-buka-tutup-toko.md) | toko fisik, kafe, warung, outlet franchise kecil | pemula |
| [Email atau pesan ke supplier: minta penawaran dan negosiasi sopan](prompts/operasional/email-penawaran-ke-supplier.md) | UMKM yang membeli bahan baku atau barang dagangan | pemula |
| [Laporan penjualan harian singkat dari data mentah](prompts/operasional/laporan-penjualan-harian.md) | pemilik toko, kepala cabang | pemula |
| [Notulen rapat menjadi daftar tugas yang jelas](prompts/operasional/notulen-rapat-jadi-tugas.md) | tim kecil, pemilik usaha, koordinator proyek | pemula |
| [Membuat SOP dari cara kerja yang selama ini hanya di kepala](prompts/operasional/sop-dari-cara-kerja.md) | pemilik usaha yang mulai punya karyawan | pemula |

### Keuangan sederhana

| Prompt | Untuk | Tingkat |
|---|---|---|
| [Menghitung HPP per porsi dan simulasi harga jual](prompts/keuangan-sederhana/hitung-hpp-dan-harga-jual.md) | usaha makanan, minuman, dan produk rumahan | pemula |
| [Menghitung titik impas (BEP): berapa yang harus terjual agar tidak rugi](prompts/keuangan-sederhana/hitung-titik-impas-bep.md) | UMKM yang merencanakan produk baru atau membuka cabang | menengah |
| [Mengelompokkan pengeluaran usaha dari mutasi rekening atau catatan](prompts/keuangan-sederhana/kategorikan-pengeluaran-usaha.md) | pemilik UMKM yang mencatat sendiri | pemula |
| [Ringkasan arus kas bulanan yang mudah dibaca](prompts/keuangan-sederhana/ringkasan-arus-kas-bulanan.md) | pemilik UMKM, bendahara komunitas | pemula |

### Coding (debug, review, dokumentasi)

| Prompt | Untuk | Tingkat |
|---|---|---|
| [Membuat unit test untuk fungsi yang sudah ada](prompts/coding/buat-unit-test.md) | developer yang ingin menambah tes sebelum refactor | menengah |
| [Debug error dari pesan error dan log](prompts/coding/debug-error-dari-log.md) | developer pemula sampai menengah | menengah |
| [Menulis docstring dan README dari kode yang sudah ada](prompts/coding/dokumentasi-docstring-dan-readme.md) | developer yang perlu merapikan proyek sebelum dibagikan | pemula |
| [Memahami kode lama (legacy) yang tidak ada dokumentasinya](prompts/coding/jelaskan-kode-warisan.md) | developer yang mewarisi proyek dari orang lain | menengah |
| [Review kode sebelum merge (pull request)](prompts/coding/review-kode-sebelum-merge.md) | developer, tim kecil tanpa reviewer khusus | menengah |
| [Menulis query SQL dari pertanyaan bisnis](prompts/coding/sql-dari-pertanyaan-bisnis.md) | developer, analis data pemula, pemilik usaha yang punya database | menengah |

### n8n & otomasi

| Prompt | Untuk | Tingkat |
|---|---|---|
| [Memperbaiki expression dan error di node n8n](prompts/otomasi-n8n/debug-expression-n8n.md) | pengguna n8n pemula sampai menengah | menengah |
| [Mengekstrak data pesanan dari chat menjadi JSON](prompts/otomasi-n8n/ekstrak-pesanan-chat-ke-json.md) | developer bot, pengguna n8n/Make/Zapier | menengah |
| [Klasifikasi pesan masuk untuk routing otomatis](prompts/otomasi-n8n/klasifikasi-pesan-masuk.md) | tim CS, developer bot, pengguna n8n | menengah |
| [Merancang workflow n8n dari kebutuhan sehari-hari](prompts/otomasi-n8n/rancang-workflow-n8n.md) | UMKM dan developer yang mulai memakai n8n | menengah |

### HR (lowongan, wawancara)

| Prompt | Untuk | Tingkat |
|---|---|---|
| [Iklan lowongan kerja yang jelas dan menarik pelamar yang tepat](prompts/hr/iklan-lowongan-kerja.md) | pemilik UMKM yang merekrut sendiri | pemula |
| [Pertanyaan wawancara terstruktur dan lembar penilaian](prompts/hr/pertanyaan-wawancara-terstruktur.md) | pemilik usaha, supervisor yang mewawancarai sendiri | menengah |
| [Rencana onboarding karyawan baru minggu pertama](prompts/hr/rencana-onboarding-karyawan-baru.md) | UMKM yang baru menambah karyawan | pemula |
| [Meringkas CV pelamar terhadap kebutuhan posisi](prompts/hr/ringkas-cv-pelamar.md) | pemilik usaha yang menerima banyak lamaran | menengah |

### Hukum ringan (hanya draf)

| Prompt | Untuk | Tingkat |
|---|---|---|
| [Draf kebijakan privasi sederhana untuk toko online atau aplikasi kecil](prompts/hukum-ringan/draf-kebijakan-privasi-sederhana.md) | UMKM dan developer yang menyimpan data pelanggan | menengah |
| [Draf awal perjanjian kerja sama reseller](prompts/hukum-ringan/draf-perjanjian-reseller.md) | UMKM yang mulai membuka reseller atau agen | menengah |
| [Draf syarat dan ketentuan toko online](prompts/hukum-ringan/draf-syarat-ketentuan-toko-online.md) | UMKM dengan website atau toko online sendiri | menengah |
| [Meringkas kontrak dan menandai poin yang perlu ditanyakan](prompts/hukum-ringan/ringkas-kontrak-tandai-risiko.md) | pemilik UMKM yang menerima kontrak sewa, kerja sama, atau vendor | menengah |
| [Surat penagihan piutang bertahap yang sopan dan tegas](prompts/hukum-ringan/surat-penagihan-piutang-bertahap.md) | UMKM yang punya pelanggan B2B atau reseller yang telat bayar | pemula |
## Memilih model

- **Mulai dari model kecil.** Untuk deskripsi produk, balas chat, klasifikasi, dan ringkasan, model "flash" atau "mini" yang murah biasanya sudah cukup.
- **Naik ke model kelas menengah atau besar** bila hasil model kecil sering salah: dokumen panjang, kode yang melibatkan banyak file, hitungan bertingkat, atau draf dokumen hukum.
- **Jangan percaya angka begitu saja.** Model bahasa apa pun bisa salah menjumlah. Biarkan spreadsheet yang menghitung.
- **Jangan tempel data sensitif** (NIK, nomor rekening, password, data pelanggan yang tidak perlu) ke layanan AI mana pun.

## Tanya jawab

**Apa contoh prompt AI untuk jualan online di Shopee atau Tokopedia?**
Mulai dari [deskripsi produk](prompts/jualan-copywriting/deskripsi-produk-marketplace.md) dan [judul produk](prompts/jualan-copywriting/judul-produk-marketplace.md). Keduanya meminta data produkmu sendiri dan melarang klaim yang tidak bisa dibuktikan.

**Apakah prompt ini bisa dipakai di ChatGPT gratis, Claude, atau Gemini?**
Bisa. Prompt ditulis dalam teks biasa tanpa fitur khusus satu aplikasi. Hasil antarmodel bisa sedikit berbeda, jadi sesuaikan contoh dan aturannya bila perlu.

**Bagaimana membuat bot CS WhatsApp dengan AI?**
Pakai [instruksi sistem untuk bot CS](prompts/cs-balas-chat/system-prompt-bot-cs.md) sebagai pesan `system`, tempel data tokomu di bawahnya, lalu hubungkan ke WhatsApp Business API lewat n8n atau kode sendiri. Uji dengan chat lama sebelum dipakai pelanggan.

**Apakah AI boleh dipakai untuk membuat kontrak atau surat perjanjian?**
Untuk draf awal dan memahami isi kontrak, ya; prompt di kategori hukum ringan selalu menandai bagian yang perlu dicek dan menyarankan pemeriksaan oleh notaris atau konsultan hukum. Hasil AI bukan nasihat hukum.

**Apakah prompt keuangan di sini memberi saran investasi?**
Tidak. Prompt keuangan hanya membantu mencatat, mengelompokkan, dan menghitung (HPP, arus kas, titik impas). Untuk keputusan investasi, pinjaman, atau pajak, berkonsultasilah dengan profesional.

**Boleh saya salin prompt ini ke blog, kelas, atau produk saya?**
Boleh, termasuk untuk komersial, asalkan menyebut sumber sesuai [CC BY 4.0](LICENSE), misalnya dengan link ke repo ini.

## Kontribusi

Punya prompt yang sudah teruji di usahamu? Kirim pull request. Format dan aturannya ada di [CONTRIBUTING.md](CONTRIBUTING.md). Setiap perubahan dicek otomatis oleh `scripts/check_prompts.py` (GitHub Actions); jalankan juga di komputermu:

```bash
python3 scripts/check_prompts.py
```

## Repo terkait

- [tips-ai-indonesia](https://github.com/EzkielynaGroup/tips-ai-indonesia): tips memilih model, hemat token, dan keamanan API key.
- [n8n-workflows-indonesia](https://github.com/EzkielynaGroup/n8n-workflows-indonesia): workflow n8n siap impor untuk UMKM.

## Lisensi

Isi prompt dan teks di repo ini: [Creative Commons Attribution 4.0 International (CC BY 4.0)](LICENSE). Skrip pengecek dan workflow GitHub Actions: [MIT](LICENSE-CODE). Nama produk dan merek yang disebut adalah milik pemiliknya masing-masing; repo ini tidak berafiliasi dengan mereka.

Dirawat oleh Ezekiel Lieberhart ([Ezkielyna](https://ezkielyna.store/?utm_source=github&utm_medium=readme&utm_campaign=prompt-umkm-indonesia)).

---

## English summary

**Prompt UMKM Indonesia** is a library of 45 original, ready-to-copy AI prompts in Bahasa Indonesia for small businesses (UMKM) and developers in Indonesia: marketplace copywriting, customer service replies, Instagram/TikTok content, SOPs and reports, simple bookkeeping (no investment advice), coding (debugging, code review, docs, tests, SQL), n8n automation, hiring, and light legal drafts (always flagged for professional review).

Each prompt lives in its own Markdown file with the same sections: goal, the prompt with `{VARIABLES}`, example inputs, a realistic short example output, tips, and which class of model is usually enough. Works with ChatGPT, Claude, Gemini or any OpenAI-compatible API. Content is licensed CC BY 4.0; the checker script is MIT.
