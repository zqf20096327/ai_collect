<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/assets/banner-dark.png" />
    <img src="docs/assets/banner-light.png" alt="SİPER" width="440" />
  </picture>
</p>

<p align="center">
  Şüpheli SMS, e-posta, bağlantı, ekran görüntüsü ve arama kayıtlarını inceleyip riskli parçaları tek tek işaretleyen,<br />
  şimdi ne yapmanız gerektiğini söyleyen, yerelde çalışan Türkçe oltalama ve dolandırıcılık kalkanı.
</p>

<p align="center">
  <img src="docs/screenshots/vaka.png" alt="Vaka dosyası: karar, risk puanı ve kanıtlar" width="100%" />
</p>

> **Siper**, saldırıya karşı arkasına sığınılan korunaktır. Uygulama da bunu yapar: tıklamadan önce mesajı sizin yerinize inceler, dolandırıcının kullandığı ikna taktiklerini kanıtıyla gösterir ve durumunuza göre atmanız gereken adımları sıralar. Her inceleme, kararı, kanıtları ve eylem planıyla bir vaka dosyası olarak saklanır.

## İçindekiler

- [Neler yapabilir?](#neler-yapabilir)
- [Ekran görüntüleri](#ekran-görüntüleri)
- [Tasarım](#tasarım)
- [Nasıl çalışır?](#nasıl-çalışır)
- [Gizlilik ve güvenlik](#gizlilik-ve-güvenlik)
- [Kurulum](#kurulum)
- [Kullanım](#kullanım)
- [Proje yapısı](#proje-yapısı)
- [API](#api)
- [Geliştirme](#geliştirme)
- [Lisans](#lisans)

## Neler yapabilir?

**İncele.** Bir SMS'i, e-postayı ya da bağlantıyı yapıştır; en çok dört ekran görüntüsü (PNG, JPEG, WebP), bir PDF ya da bir arama kaydı (MP3, WAV, M4A, OGG, WebM) ekle. İnceleme aşamaları canlı izlenir; sonuç **Güvenli**, **Şüpheli** ya da **Yüksek risk** kararı, 0–100 arası risk puanı ve karar güveniyle gelir. Model emin değilse bunu açıkça söyler.

**Kanıtı göster.** Mesajdaki riskli ifadeler metnin içinde numaralı olarak işaretlenir ve her biri hangi ikna taktiğine (yapay aciliyet, kurum taklidi, ödeme bilgisi değişikliği, yalnızlaştırma…) dayandığıyla açıklanır. Ekran görüntülerinde şüpheli bölgeler görselin üzerinde çerçevelenir; arama kayıtlarında transkript akar ve riskli anlar dalga formunda işaretlenir. Altı taktiklik bir parmak izi, mesajın hangi baskı araçlarını kullandığını tek bakışta özetler.

**Bağlantı otopsisi.** Bağlantılar hiç açılmadan, tamamen yerelde çözümlenir: gerçek sahip alan adı, alt alan adı sahteciliği, punycode ve karışık alfabe (homograf) hileleri, kısaltıcılar, IP adresli bağlantılar, şüpheli uzantılar ve e-postadaki Gönderen / Yanıtla adresi uyuşmazlığı.

**Ne yapmalı?** Eylem planı durumunuza göre değişir: *Tıklamadım*, *Tıkladım* ya da *Bilgi verdim*. Adımlar tamamlandıkça işaretlenir; USOM, Siber Güvenlik Başkanlığı, EGM SİBERAY ve e-Devlet ihbar kanalları tek tıkla kopyalanır. Gerekçeler SİBERAY rehberlerinden kaynak gösterilerek verilir.

**Yakınlarını uyar.** Aile ya da ekip grubuna gönderilecek kısa bir uyarı metni hazırlanır. Aynı metin, okumakta zorlanan büyükler için yavaş ve net bir Türkçe sesle (Deniz, Emre) seslendirilebilir.

**Toplu tarama.** KOBİ'ler için en çok 64 mesaj (TXT veya CSV) tek seferde taranır ve en riskliden başlayarak sıralanır.

**Farkındalık testi.** SİBERAY'ın "bir daha bak" yaklaşımıyla hazırlanmış sekiz sentetik senaryoda *Tuzak* mı *Güvenli* mi kararını ver; ardından işaretleri birlikte incele.

## Ekran görüntüleri

<table>
  <tr>
    <td width="50%"><img src="docs/screenshots/yeni-vaka.png" alt="Yeni inceleme" /></td>
    <td width="50%"><img src="docs/screenshots/kanit.png" alt="Kanıt ve eylem planı" /></td>
  </tr>
  <tr>
    <td align="center"><sub><b>Yeni inceleme</b> · yapıştır, dosya ekle ya da örnekle dene</sub></td>
    <td align="center"><sub><b>Kanıt</b> · numaralı işaretler, taktik kartları ve eylem planı</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="docs/screenshots/vakalar.png" alt="Vaka arşivi" /></td>
    <td width="50%"><img src="docs/screenshots/egitim.png" alt="Farkındalık testi" /></td>
  </tr>
  <tr>
    <td align="center"><sub><b>Vakalar</b> · karara göre süzülebilen arşiv</sub></td>
    <td align="center"><sub><b>Farkındalık testi</b> · tuzak mı, güvenli mi?</sub></td>
  </tr>
</table>

<p align="center"><img src="docs/screenshots/mobil.png" alt="Mobil görünüm" width="300" /></p>

## Tasarım

- **Adli dosya.** Her inceleme bir vaka dosyasıdır: vaka numarası, zaman damgası, numune metin, işaretli kanıtlar ve teknik iz. Model adları ve gecikmeler yalnızca **Teknik iz** panelinde görünür; ana ekran vatandaşın diliyle konuşur.
- **Renk yalnızca sinyalde.** Arayüz mürekkep ve kâğıt tonlarındadır; renk yalnızca risk kararını taşır. Logodaki sinyal noktası da açık vakanın risk rengini alır.
- **İki tema.** *Açık · kâğıt* ve *Koyu · gece nöbeti*. Varsayılan sistem tercihidir; Ayarlar'dan değiştirilebilir. Renkler `light-dark()` ile tanımlıdır.
- **Yazı.** Başlıklar Fraunces, arayüz Atkinson Hyperlegible Next, kodlar ve etiketler Atkinson Hyperlegible Mono. Atkinson Hyperlegible, az gören okurlar için tasarlanmış bir yazı ailesidir. Hepsi yerelden yüklenir.
- **Logo.** *Kadraj Kalkanı*: vizör köşelerinden çizilmiş bir kalkan ve ortasında sinyal noktası. Yazı markasında İ'nin noktası aynı sinyaldir.
- **Erişilebilirlik.** Okunaklılık için seçilmiş yazı ailesi, klavye kısayolları ve azaltılmış hareket tercihine uyan animasyonlar.

## Nasıl çalışır?

SİPER, [EVREN LLM Gateway](https://evren.ssyz.org.tr) üzerinden sunulan açık modelleri, yerel ve deterministik kontrollerle birleştirir:

```mermaid
flowchart LR
    A[Metin / görsel / PDF / ses] -->|dots-ocr · qwen3-asr-1.7b| B[Metin]
    B --> C[Yerel bağlantı otopsisi + KVKK maskeleme]
    C -->|clef| D[Olasılık kararı + taktik puanları]
    C -->|qwen3-guard-4b| E[Moderasyon sinyali]
    D --> F[Deterministik düzeltme]
    E --> F
    F -->|gemma-4-31b · glm-5.3| G[Açıklama + işaretli kanıt]
    F -->|qwen3-embedding-8b · qwen3-reranker-8b| H[SİBERAY kaynakları]
    G --> I[(Vaka dosyası · SQLite)]
    H --> I
    I -->|voxcpm2 · 48 kHz| J[Sesli uyarı]
```

| Aşama | Model | Uç nokta |
|---|---|---|
| Olasılık kararı ve taktik puanları | `clef` | `POST /v1/systemone` |
| Toplu triyaj | `laya` | `POST /v1/systemone/batch` |
| Moderasyon | `qwen3-guard-4b` | `POST /v1/moderations` |
| Ekran görüntüsü ve PDF metni | `dots-ocr` | `POST /v1/ocr` |
| Arama kaydı transkripti | `qwen3-asr-1.7b` | `POST /v1/audio/transcriptions` |
| Açıklama ve kanıt | `gemma-4-31b` (hızlı), `glm-5.3` (derin analiz) | `POST /v1/chat/completions` |
| Kaynak arama | `qwen3-embedding-8b`, `qwen3-reranker-8b` | `POST /v1/embeddings`, `POST /v1/rerank` |
| Seslendirme | `voxcpm2` (`deniz`, `emre`) | `POST /v1/audio/speech` |

Karar dil modelinin anlatısına bırakılmaz. Risk kararı `clef`'in sınırlı ve doğrulanan cevaplarından gelir; yerel bağlantı otopsisi ve moderasyon sinyali bu kararı yalnızca yükseltebilir, hiçbir zaman düşüremez. Açıklama metni şemaya göre doğrulanır; geçersizse yerel bir şablona düşülür. Kaynak gösterimleri yalnızca uygulamaya gömülü SİBERAY rehberlerinden seçilir. Ses parçaları `ffmpeg` gerektirmeden saf TypeScript ile 48 kHz WAV dosyasına dönüştürülür. Vakalar ve medya Node'un yerleşik `node:sqlite` modülüyle yerel bir veritabanında tutulur; dışarıya yalnızca EVREN API çağrıları gider.

## Gizlilik ve güvenlik

- **Maskele (varsayılan açık).** TCKN, IBAN, kart ve telefon numaraları, bağlantıların içindekiler dahil, modele gitmeden ve kaydedilmeden önce cihazda maskelenir. Kart ve TCKN için sağlama kontrolü yapılır; 112 gibi kısa numaralar korunur.
- **Gizli mod.** Açıkken vaka veritabanına yazılmaz; yüklenen medya diske düşmez, yalnızca 15 dakika boyunca bellekte tutulur.
- **Ağsız bağlantı otopsisi.** İncelenen bağlantılar hiçbir zaman açılmaz, DNS sorgusu bile yapılmaz.
- **Yalnızca yerel erişim.** API `127.0.0.1` üzerinde dinler; yerel olmayan Host adlarını (DNS rebinding) ve başka sitelerden gelen istekleri reddeder. İstek gövdeleri ayrıştırılmadan önce boyutla sınırlanır.
- **Anahtar sunucuda kalır.** `EVREN_API_KEY` yalnızca sunucudan EVREN'e giden `Authorization` başlığında kullanılır; tarayıcıya, yanıtlara ya da loglara hiç ulaşmaz.

## Kurulum

**Gereksinimler**

- Node.js **22.13** veya üzeri (yerleşik `node:sqlite` ve `process.loadEnvFile` için)
- [pnpm](https://pnpm.io)
- Bir EVREN API anahtarı: [evren.ssyz.org.tr/api-keys](https://evren.ssyz.org.tr/api-keys)

**Adımlar**

```bash
git clone https://github.com/gorkemio/siper.git
cd siper
pnpm install
cp .env.example .env
```

`.env` dosyasını açıp anahtarını yaz:

```ini
EVREN_API_KEY=evren_llm_...

# İsteğe bağlı
EVREN_BASE_URL=https://evren-llmapi.ssyz.org.tr/v1
PORT=3001
SIPER_DATA_DIR=./data
```

Geliştirme sunucusunu başlat:

```bash
pnpm dev
```

Arayüz [http://localhost:5173](http://localhost:5173) adresinde açılır; API `3001` portunda çalışır. İlk incelemeden önce EVREN kullanım şartlarını bir kez onaylaman istenir. Anahtarın yoksa `pnpm dev:mock` ile arayüzü sahte bir EVREN sunucusuyla deneyebilirsin.

## Kullanım

1. **İncele.** Mesajı yapıştır ya da dosyayı pencereye bırak. Ekran görüntüsünü doğrudan yapıştırabilirsin. Denemek için **Örnekle deneyin** kartları yeterli.
2. **Seçenekler.** **Maskele** kişisel verileri gizler, **Derin analiz** mantıksal çelişkileri ayrıca inceler, **Gizli** vakanın saklanmasını engeller.
3. **Oku.** Karar, risk puanı ve işaretli kanıtlar vaka dosyasında görünür. Numaralı işaretler aşağıdaki taktik kartlarıyla eşleşir.
4. **Harekete geç.** Eylem planında durumunu seç ve adımları işaretle. Uyarı metnini kopyala, paylaş ya da sesli uyarı oluştur.

**Klavye kısayolları**

| Kısayol | İşlev |
|---|---|
| <kbd>⌘</kbd> / <kbd>Ctrl</kbd> + <kbd>K</kbd> | Komut paleti ve vaka araması |
| <kbd>⌘</kbd> / <kbd>Ctrl</kbd> + <kbd>Enter</kbd> | İncele |
| <kbd>←</kbd> <kbd>→</kbd> | Farkındalık testinde *Tuzak* · *Güvenli*; eylem planında durum değiştir |
| <kbd>Enter</kbd> | Farkındalık testinde sonraki senaryo |
| <kbd>Boşluk</kbd> | Oynat, duraklat (ses oynatıcı odaktayken) |

## Proje yapısı

```
siper/
├── src/
│   ├── client/
│   │   ├── components/
│   │   │   ├── composer/  # İnceleme alanı, dosya bırakma, kurulum uyarısı
│   │   │   ├── scan/      # Canlı inceleme aşamaları
│   │   │   ├── case/      # Vaka dosyası: karar, kanıt, bağlantı otopsisi, eylem planı, paylaşım
│   │   │   ├── cases/     # Vaka arşivi
│   │   │   ├── batch/     # Toplu tarama
│   │   │   ├── quiz/      # Farkındalık testi
│   │   │   ├── shell/     # Kabuk, kenar çubuğu, komut paleti, ayarlar, sistem durumu
│   │   │   ├── brand/     # Logo, köşe çerçeveleri, karar simgeleri
│   │   │   └── ui/        # Düğme, pencere, menü, sekme ve diğer temel bileşenler
│   │   ├── state/         # İnceleme, vaka, toplu tarama, ayar ve durum yönetimi
│   │   └── lib/           # API istemcisi, SSE okuyucu, PDF rasterleştirme, kanıt eşleme, tema
│   ├── server/
│   │   ├── routes/        # Hono API
│   │   ├── services/      # İnceleme hattı, EVREN istemcisi, bağlantı otopsisi, PII maskeleme, RAG, WAV
│   │   └── db/            # node:sqlite vaka ve medya deposu
│   └── shared/            # Ortak tipler, şemalar, SİBERAY rehberleri, test senaryoları
├── tests/                 # Vitest testleri ve sahte EVREN sunucusu
├── scripts/               # Sahte EVREN ile geliştirme sunucusu
├── public/                # Favicon
└── docs/                  # README görselleri
```

## API

| Yöntem | Yol | Açıklama |
|---|---|---|
| `GET` | `/api/health` | Sunucu ve anahtar durumu |
| `GET` | `/api/evren/status` | Anahtar, şart onayı ve günlük kota |
| `GET` | `/api/evren/terms/text` | EVREN kullanım şartları metni |
| `POST` | `/api/evren/terms/accept` | EVREN kullanım şartlarını onaylar |
| `POST` | `/api/analyze/text` | Metin incelemesi; `Accept: text/event-stream` ile aşamalar SSE olarak akar |
| `POST` | `/api/analyze/image` | Ekran görüntüsü / PDF incelemesi (multipart, SSE destekli) |
| `POST` | `/api/analyze/audio` | Arama kaydı incelemesi (multipart, SSE destekli) |
| `POST` | `/api/analyze/batch` | En çok 64 mesajlık toplu triyaj |
| `POST` | `/api/forensics/passive` | Ağsız, anlık bağlantı ön izlemesi |
| `POST` | `/api/tts/alert` | Vakanın sesli uyarısını üretir (48 kHz WAV) |
| `GET` | `/api/analyses` | Vaka listesi |
| `GET` · `DELETE` | `/api/analyses/:id` | Vaka ayrıntısı · silme (medyasıyla birlikte) |
| `GET` | `/api/media/:id` | Görsel ve ses dosyası (aralıklı istek desteğiyle) |
| `DELETE` | `/api/media/ephemeral` | Gizli mod medyasını bellekten temizler |
| `GET` | `/api/kb` | SİBERAY rehberleri |
| `GET` | `/api/quiz` | Farkındalık testi senaryoları |

## Geliştirme

```bash
pnpm dev       # API + arayüz (izleme modunda)
pnpm dev:mock  # Sahte EVREN sunucusuyla, anahtarsız geliştirme
pnpm test      # Vitest: inceleme hattı, gizlilik, bağlantı otopsisi, PII maskeleme, güvenlik
pnpm build     # Tip denetimi + üretim derlemesi (dist/client)
pnpm start     # Derlenmiş arayüzü ve API'yi tek süreçte sunar
```

Arayüz bileşenleri Base UI ve cmdk üzerine kuruludur; ikonlar Lucide'dendir. PDF'ler tarayıcıda pdf.js ile sayfa görüntülerine dönüştürülür. Örnek vakalar ve test senaryoları tamamen sentetiktir; gerçek kişi ya da kurum verisi içermez.

## Lisans

[MIT](LICENSE) © 2026 Görkem İnanç Özdemir
