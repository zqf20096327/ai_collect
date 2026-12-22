# Amrender Skill

![Amrender Skill](https://u.pone.rs/ostbfuwf.jpg)

Skill agen ai dan pembungkus cli sumber terbuka untuk memeriksa serta merender preset alight motion (`alight.link` maupun gambar qr 5mb) langsung dari terminal. Kompatibel dengan berbagai agen ai seperti claude code, codex, cursor, opencode, antigravity, dan muse.

Dikembangkan oleh **[@adamnurs_](https://github.com/adamnursetyawan3)** di atas mesin **`am-render`** karya **kukuh**, pengembang **[am web](https://am.zervida.my.id/)**.

## Ditenagai Oleh Am Web

Seluruh proses render preset di proyek ini berdiri di atas fondasi **[am web](https://am.zervida.my.id/)** buatan kukuh. Am web adalah platform alat alight motion yang memungkinkan pengguna membuka preset, mencari template, mengonversi tautan 5mb menjadi xml, hingga mengekspor video langsung dari peramban. Melalui paket `am-render`, seluruh kemampuan mesin produksi tersebut dibawa ke lingkungan node.js dengan dukungan webgl2, gles, nanovg wasm, dan mesin native `amcore`.

Jika proyek ini membantu pekerjaan anda, sempatkan untuk mengunjungi dan mendukung **[https://am.zervida.my.id/](https://am.zervida.my.id/)**.

## Kebutuhan Sistem

- Node.js versi 24 atau lebih baru.
- Ffmpeg dan ffprobe dengan dukungan `libx264` serta `aac` yang aktif di `PATH`.

## Cara Pemasangan

```bash
npm install
npx am-render setup
```

Untuk pengguna termux di android, jalankan perintah setup berikut:

```bash
npx am-render setup --backend android-system
```

Kondisi gpu dan ffmpeg bisa dicek kapan saja lewat perintah:

```bash
npx am-render doctor
```

## Contoh Penggunaan

Membaca tautan preset dari gambar qr 5mb:

```bash
node scripts/amrendercli.js qr ./preset-qr.jpg
```

Melihat detail preset dan jumlah slot media yang dibutuhkan:

```bash
node scripts/amrendercli.js inspect "https://alight.link/..."
```

Merender preset menjadi video mp4 dengan foto atau klip sendiri:

```bash
node scripts/amrendercli.js render "https://alight.link/..." \
  --media "foto1.jpg,foto2.jpg" \
  --res 480 \
  --out "./output.mp4"
```

### Ringkasan Opsi Cli

- `--media`: Path foto atau video dipisahkan koma (wajib untuk perintah `render`).
- `--res`: Tinggi video keluaran dalam piksel (`320`, `480`, `720`, `1080`). Bawaannya `320`.
- `--fps`: Frame rate video keluaran. Bawaannya `30`.
- `--engine`: Pilihan mesin render (`js` atau `native`). Bawaannya `js`.
- `--keepwm`: Membiarkan layer watermark tetap tampil. Bawaannya disembunyikan.
- `--out`: Lokasi simpan berkas mp4 keluaran. Bawaannya `/tmp/amrender_out.mp4`.

## Isi Paket

- `SKILL.md`: Panduan skill siap pakai untuk berbagai agen ai (claude code, codex, cursor, opencode, antigravity, muse) yang mendukung format `SKILL.md`.
- `scripts/amrendercli.js`: Skrip cli untuk membaca qr, mengecek slot preset, dan merender video.
- `scripts/amffmpegwrapper.mjs`: Pembungkus ffmpeg untuk menormalkan layout channel audio yang tidak standar sebelum proses encoding.
- `am-render.tgz`: Paket `am-render` v0.2.2 dari `am.zervida.my.id`.

## Kredit Dan Lisensi

- Penulis skill dan wrapper: [@adamnurs_](https://github.com/adamnursetyawan3) dengan lisensi mit pada berkas `LICENSE`.
- Mesin render inti: `am-render` oleh kukuh ([https://am.zervida.my.id/](https://am.zervida.my.id/)). Paket `am-render.tgz` tidak tercakup dalam lisensi mit repositori ini dan tetap tunduk pada ketentuan pembuatnya. Jika tidak ingin mendistribusikan ulang berkas tar tersebut di repositori publik, hapus `am-render.tgz` lalu arahkan pengguna memasangnya langsung dari `https://am.zervida.my.id/downloads/am-render.tgz`.
