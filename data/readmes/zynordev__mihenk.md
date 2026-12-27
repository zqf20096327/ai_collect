# Mihenk

[![Denetim](https://github.com/zynordev/mihenk/actions/workflows/ci.yml/badge.svg)](https://github.com/zynordev/mihenk/actions/workflows/ci.yml)

Türkçe yapay zekâ asistanı: iPhone, Android ve web. Sohbet eder, belge okur, PDF hazırlar, şekil ve grafik çizer, sesle konuşur. Ücretsiz, hesap gerekmez.

**[Tarayıcıda aç](https://mihenkai.com.tr)** · [Tanıtım ve indirme](https://mihenkai.com.tr/indir) · [Gizlilik](https://bilge.bilgicoderteam.tr/gizlilik)

<p align="center">
  <img src="site/indir/v3/ios-ana.webp" width="190" alt="Açılış ekranı">
  <img src="site/indir/v3/kars.webp" width="190" alt="İki modelin yanıtını karşılaştırma">
  <img src="site/indir/v3/pdf.webp" width="190" alt="Hazırlanan PDF'in önizlemesi">
  <img src="site/indir/v3/sesli.webp" width="190" alt="Sesli sohbet">
</p>

| Platform | Durum (26 Aralık 2026) |
|---|---|
| Web | [mihenkai.com.tr](https://mihenkai.com.tr) |
| Android | 1.9.2, APK [tanıtım sayfasında](https://mihenkai.com.tr/indir). Google Play kapalı testte ([test grubuna katılın](https://groups.google.com/g/mihenk-test)) |
| iPhone | [TestFlight](https://testflight.apple.com/join/36fqqXXM) ile deneme. App Store incelemesi bekleniyor |

**İçindekiler:** [Neler yapıyor](#neler-yapıyor) · [Mimari](#mimari) · [Parçalar](#parçalar) · [Modeller](#modeller) · [Güvenlik ve gizlilik](#güvenlik-ve-gizlilik) ·
[Ölçümler](#ölçümler) · [Öğrendiklerimiz](#öğrendiklerimiz) · [Yayın](#yayın) · [Kurulum](#kurulum) · [Sürümler](#sürümler) · [Lisans ve atıf](#lisans-ve-atıf)

## Neler yapıyor

- **Sohbet:** yedi Türkçe odaklı model. Aynı soruyu başka bir modele sorup yanıtları yan yana görebilirsiniz.
- **Belge okuma:** PDF, Word, Excel, sunum, OpenDocument, CSV, RTF, HTML ve metin. Belgenin yalnız soruyla ilgili bölümleri modele gider.
- **PDF hazırlama:** "kira sözleşmesi hazırla" deyin; belgeyi model tasarlar, sistem çizer, uygulamada önizlenir.
- **Şekil ve grafik:** üçgen, çember, cisim, kuvvet, eğik düzlem, sayı doğrusu gibi 12 tür ölçülü şekil; çizgi, çubuk, pasta ve fonksiyon grafiği.
- **Matematik:** LaTeX formülleri vektör olarak çizilir.
- **Ses:** sesle yazdırma ve karşılıklı sesli sohbet.
- **Web araması ve görsel anlama:** yalnız Magibu Melez'de. Öteki modeller internete bakmaz; menüde böyle yazar ve güncel soru gelince uydurmamaları istenir (Kumru küçük olduğu için yine de uydurabilir).
- **Arka planda yanıt:** uygulamadan çıkınca yanıt sürer, bitince telefon bildirim gösterir. Google Play paketinde yoktur.

## Mimari

```mermaid
flowchart LR
  U["iPhone · Android · Web<br/>Expo, React Native"] -->|HTTPS| C["Caddy<br/>vekil sunucu"]
  C -->|"/api/run"| S["Sohbet sunucusu<br/>Node.js, bu depoda yok"]
  C -->|"/api/pdf"| P["pdf/<br/>Rust"]
  C -->|"/llm"| G["llm/<br/>Node.js ağ geçidi"]
  C -->|"/ses"| V["ses/<br/>Python"]
  S --> M["Magibu Melez<br/>Magibu API"]
  S -->|belge varsa| P
  P --> M
  P -->|tasarım| A["atolye/<br/>kapalı ortamda PDF"]
  G --> L["7 model<br/>llama.cpp, işlemcide"]
```

| Klasör | Görev | Dil | Boyut |
|---|---|---|---|
| [`app/`](app) | iPhone, Android ve web uygulaması | TypeScript, Expo 58, React Native 0.88 | ~8.200 satır |
| [`pdf/`](pdf) | belge okuma, bölüm seçme, PDF oluşturma | Rust | ~4.700 satır, 45 test |
| [`atolye/`](atolye) | modelin tasarladığı belgeyi kapalı ortamda çizer | Python, WeasyPrint | küçük servis |
| [`llm/`](llm) | işlemcide çalışan modellerin sırası, sınırı, istatistiği | Node.js, bağımlılıksız | 8 test |
| [`ses/`](ses) | konuşma tanıma ve seslendirme | Python, FastAPI | küçük servis |
| [`site/`](site) | tanıtım ve indirme sayfası | düz HTML | tek sayfa |
| [`docs/`](docs) | örnek vekil sunucu ayarı | Caddy | |

Servislerin hepsi yalnız `127.0.0.1` dinler; dışarıya tek kapı vekil sunucudur. Magibu isteklerini karşılayan sohbet sunucusu (`/api/run`, `/api/status`)
bu depoda **değildir**: günlük hakkı, web aramasını ve modele verilen yönergeyi o yönetir. Model ağırlıkları da depoda yer almaz.

### Belgeyle ilgili bir sorunun yolu

```mermaid
sequenceDiagram
  participant U as Uygulama
  participant S as Sohbet sunucusu
  participant P as pdf (Rust)
  participant M as Magibu Melez
  U->>P: dosya, en çok 20 MB
  P->>P: ayrı alt süreçte oku, bölümlere ayır
  P-->>U: belge kimliği
  U->>S: soru + belge kimliği
  S->>P: soruyu ilet
  P->>P: soruyla ilgili bölümleri seç
  P->>M: soru + seçilen bölümler
  M-->>P: yanıt akar
  P-->>S: akış
  S-->>U: yanıt parça parça görünür
```

## Parçalar

### Uygulama

- Tek kod tabanı üç platformda çalışır. Tarayıcıya özgü davranış `*.web.tsx` dosyalarındadır.
- Yanıtlar SSE ile akar: `start`, `queue`, `token`, `done`. Sohbetler yalnız cihazda durur: telefonda SQLite, tarayıcıda IndexedDB.
- **Model listesi uygulamada yazılı değildir.** Sunucudaki [`katalog.json`](llm/katalog.json) okunur; yeni model eklemek için güncelleme gerekmez.
- **Şekilleri model çizmez.** Model yalnız problemin bilgisini yazar (kenarlar, açılar, kuvvetler); koordinatları [`cizim.ts`](app/src/cizim.ts) hesaplar.
  Kapanmayan üçgen gibi tutarsız bilgi çizilmez.
- Formüller MathJax ile SVG'ye çevrilir, WebView kullanılmaz ([`latex.ts`](app/src/latex.ts)).
- Arka plan modülü Kotlin ve Swift ile yazıldı. Bildirimde soru ve yanıt metni görünmez.

### Belge servisi

1. **Oku.** Her dosya kısa ömürlü bir alt süreçte açılır. PDF için pdfium, Excel için calamine, öteki ofis dosyaları için kendi okuyucumuz.
2. **Düzeni çöz.** Harflerin konumundan satır, sütun, başlık ve tablo çıkarılır; her sayfada yinelenen üst ve alt bilgiler atılır.
3. **Seç.** Belge bütçeye (9.000 token) sığıyorsa tamamı gider. Sığmıyorsa BM25 ile soruyla ilgili bölümler seçilir; Türkçe ekler için kök eşlemesi vardır.
4. **Taranmış sayfalar** görüntü olarak gönderilir. Ayrı bir OCR yoktur.
5. **Tablolar:** satır sayısı, toplam, ortalama ve uç değerler sunucuda hesaplanır. Uzun sütunları dil modeline toplatmıyoruz.

### PDF hazırlama

```mermaid
flowchart LR
  Q["'Kira sözleşmesi hazırla'"] --> M["Magibu Melez<br/>belge gerektiğine kendi karar verir<br/>HTML ve CSS ile tasarlar"]
  M --> P["pdf/"]
  P --> A["atolye/<br/>ağsız, kapalı ortam"]
  A --> D["A4 PDF"]
  A -.->|çizilemezse| T["Typst<br/>sade düzen"]
  T --> D
  D --> U["Uygulamada önizleme"]
```

Ne zaman PDF yapılacağını kelime listesi değil, modelin kendisi belirler.

### İşlemcide çalışan modeller

- Her model ayrı bir `llama-server` sürecidir; önlerinde tek bir ağ geçidi durur ([`server.mjs`](llm/server.mjs)).
- İşlemci paylaşıldığı için aynı anda **tek yanıt** üretilir, ötekiler sıraya girer. Kullanıcı sıradaki yerini görür.
- Sınırlar: IP başına günde 30 mesaj ve aynı anda 2 istek, sırada en çok 20 kişi, mesaj 2.000 harf, yanıt 768 token.

### Ses

- **Tanıma:** [ufakzeka-kulak](https://huggingface.co/ufakai/ufakzeka-kulak). Olmazsa Whisper, uygulamada da telefonun kendi tanıyıcısı devreye girer.
- **Seslendirme:** [Ahenk](https://github.com/ozguradmin/ahenk-turkish-tts). Ses yapaydır, arayüzde yazar.

## Modeller

| Model | Geliştiren | Boyut | Nerede çalışır | Lisans |
|---|---|---|---|---|
| [Magibu Melez](https://huggingface.co/alibayram/magibu-melez) | Magibu AI | 34B | Magibu API, ekran kartı | Apache 2.0 |
| [ufakzeka-2](https://huggingface.co/ufakai/ufakzeka-2) | ufak AI | 1.5B | bizim sunucu, işlemci | Apache 2.0 |
| [Kıvılcım-Bilge-9B](https://huggingface.co/merterbak/Kivilcim-Bilge-9B-Instruct-TR) | merterbak | 9B | bizim sunucu, işlemci | Bilge Topluluk Lisansı |
| [Ersa-Bilge-9B](https://huggingface.co/ersaayan/Ersa-Bilge-9B-Chat-TR) | ersaayan | 9B | bizim sunucu, işlemci | Bilge Topluluk Lisansı |
| [Cisimcik-4B](https://huggingface.co/cisimcik/cisimcik-4b) | Cisimcik | 4B | bizim sunucu, işlemci | Apache 2.0 |
| [Vorn-1.0-3B](https://huggingface.co/Polyvorn/Vorn-1.0-3B) | Polyvorn | 3B | bizim sunucu, işlemci | Apache 2.0 |
| [Kumru-2B](https://huggingface.co/vngrs/Kumru-2B) | VNGRS | 2B | bizim sunucu, işlemci | Apache 2.0 |

## Güvenlik ve gizlilik

**Güvenilmeyen dosya ve metin**

- Belgeler bellek (1,5 GB), işlemci (30 sn) ve süre (40 sn) sınırı olan ayrı bir süreçte açılır. Bozuk bir PDF yalnız o süreci düşürür.
- Modelin tasarladığı belge `bwrap` ile kurulan kapalı ortamda çizilir: ağ yok, sunucu dosyaları görünmez. Betik ve dış adresler ayıklanır; modelin yazdığı kod çalıştırılmaz.
- Uygulamada API anahtarı bulunmaz. Depoda ve yayın akışında sunucu anahtarı yoktur.

**Veriler**

- Mesaj içeriğini sunucumuza kaydetmeyiz. Magibu Melez seçildiğinde mesaj, yanıt üretilmesi için Magibu AI'a iletilir; öteki modeller kendi sunucumuzda çalışır.
- Eklenen dosyayı diske yazmayız: bellekte tutulur, 1 saat kullanılmazsa silinir.
- Ses kaydı sunucumuzda yazıya çevrilir ve hemen silinir.
- İstatistiklerde yalnız zaman, model, başarı, süre ve token sayısı vardır; 90 gün sonra sileriz. Cihaz kimliği ve IP tek yönlü özetlenir.
- Soru ve yanıt metni yalnız değerlendirme gönderirken kendiniz açarsanız saklanır.

Ayrıntısı [gizlilik metninde](https://bilge.bilgicoderteam.tr/gizlilik).

## Ölçümler

Model ve ses ölçümleri kendi sunucumuzda, ekran kartı olmadan yapıldı.

| Ne | Sonuç |
|---|---|
| Konuşma tanıma, 40 Türkçe FLEURS kaydı | Kulak %6,3 kelime hatası, ~0,2 sn. Whisper large-v3-turbo %6,3, ~2,9 sn |
| Kumru-2B, 4 iş parçacığı | 39 token/sn |
| Vorn-1.0-3B, 4 iş parçacığı | 11,7 token/sn |
| Magibu Melez'de bir görselin karşılığı | ~262 token, boyuttan bağımsız |
| Klavye açılışında en yavaş kareler (99p), Android 15 emülatörü | 46 ms → 16 ms ([PR #4](https://github.com/zynordev/mihenk/pull/4)) |

## Öğrendiklerimiz

- **Kod yazdırmak yerine tasarım yazdır.** Belgeyi modele Python ile ürettirmeyi denedik, 6 denemenin hiçbiri olmadı. Aynı model HTML ve CSS ile düzgün belge tasarlıyor.
- **Hesabı modele bırakma.** Şekillerde koordinatı, tablolarda toplamı kod hesaplıyor; model yalnız neyin çizileceğini ya da sorulduğunu söylüyor.
- **Daha çok iş parçacığı daha hızlı değil.** 8 çekirdekli paylaşılan sunucuda 8 iş parçacığı hızı düşürdü, 4 en iyisi çıktı.
- **Her modelin kendi ayarı var.** Vorn, düşünme kapalıyken aynı şeyi yineleyip duruyordu; açınca düzeldi.
- **Ters çevrilmiş liste metin seçimini bozuyor.** Android'de seçim tutamakları kayıyordu; sohbet listesi düz yöne çevrildi ([PR #3](https://github.com/zynordev/mihenk/pull/3)).
- **Yalnız sayısı farklı paragraf yinelenen metin değildir.** Belge temizliği bunları filigran sanıp siliyordu ([PR #1](https://github.com/zynordev/mihenk/pull/1)).

## Yayın

```mermaid
flowchart LR
  PR["PR"] --> D["Denetim<br/>tip, web derlemesi<br/>Rust ve Node testleri"]
  D --> M["main"]
  M --> K["Site paketi"]
  K --> O{"Onay"}
  O -->|verildi| S["Sunucu paketi<br/>kendisi indirir"]
  S --> C["Canlı site"]
  S -.->|açılmazsa| G["Önceki sürüm"]
```

`main`'e giren web kodu önce denetimden geçer, sonra **Canlı site** akışı `canli` ortamının onayını bekler (Actions → ilgili çalışma → *Review deployments*).
Onaydan sonra sunucu paketi kendisi indirir; yalnız durağan dosyalar alınır, paketten hiçbir şey çalıştırılmaz. Telefon uygulamaları ve servisler ayrıca yayınlanır.

## Kurulum

```bash
git clone https://github.com/zynordev/mihenk && cd mihenk/app
npm ci && npx tsc --noEmit
npx expo start --web          # tarayıcıda (Node 22)
npx expo run:android          # telefonda ya da emülatörde (JDK 21, Android SDK)
```

Uygulama varsayılan olarak bizim günlük sınırlı sunucumuza bağlanır. Kendi sürümünüzü yayımlayacaksanız kendi sunucunuzu kurun; paket adını, uygulama adını ve simgeyi değiştirin.
Her parçanın kurulumu kendi klasöründedir: [`app`](app/README.md) · [`pdf`](pdf/README.md) · [`atolye`](atolye/README.md) · [`llm`](llm/README.md) · [`ses`](ses/README.md) ·
[vekil sunucu örneği](docs/Caddyfile.ornek).

## Sürümler

| Sürüm | Tarih | Öne çıkan |
|---|---|---|
| 1.0 | 21 Aralık 2026 | İlk açık sürüm: sohbet, karşılaştırma, sesli sohbet |
| 1.1 – 1.2 | 22 Aralık | PDF okuma; konuşma tanımada Kulak |
| 1.3 – 1.5 | 23 Aralık | PDF hazırlama ve uygulama içi önizleme |
| 1.6 – 1.7 | 23 Aralık | Word, Excel, sunum desteği; model listesinin sunucudan gelmesi; ufakzeka-2 |
| 1.8 | 24 Aralık | iPhone sürümü, arka planda yanıt ve bildirim |
| 1.9 | 25 Aralık | Şekil, grafik ve fotoğraflar; web sürümü |
| 1.9.2 | 26 Aralık | Vektör formüller, paragraflar arası metin seçme, akıcı animasyonlar |

**Katkı:** hata ve öneriler için issue açın, değişiklik için PR gönderin. Güvenlik açıklarını herkese açık yazmadan önce info@hkyazilim.com.tr adresine bildirin.

## Lisans ve atıf

Bu depodaki kod [MIT](LICENSE) lisanslıdır. Mihenk bağımsız bir projedir; Magibu AI, TÜBİTAK BİLGEM ya da öteki model geliştiricilerinin resmî ürünü değildir.
Model adları sahiplerine aittir. Yapay zekâ yanıtları hatalı olabilir; önemli bilgileri doğrulayın.

- **Modeller:** tablodaki lisanslar geçerlidir. Kıvılcım ve Ersa **Bilge ile geliştirilmiştir** ([Bilge lisansı](https://bilge.gov.tr/license)).
- **Konuşma tanıma:** ufakzeka-kulak, ufak AI (Apache 2.0) · **Seslendirme:** Ahenk (CC BY 4.0)
- **Hazır nesne çizimleri:** Twemoji (CC BY 4.0) · **Formüller:** MathJax (Apache 2.0)
- **Yazı tipleri:** SIL OFL 1.1 ([`atolye/fontlar/OFL.txt`](atolye/fontlar/OFL.txt), [`site/indir/f/OFL.txt`](site/indir/f/OFL.txt))
