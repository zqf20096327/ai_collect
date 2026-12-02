<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/assets/logo-dark.svg" />
    <img src="docs/assets/logo-light.svg" alt="İzlek" width="288" />
  </picture>
</p>

<p align="center">
  <b>Şartnameyi madde madde oku, teklifle karşılaştır, kararı izlenebilir kıl.</b><br />
  <sub>Teknik şartnameleri ayrıştıran, tekliflerle kanıt alıntılarıyla karşılaştıran ve izlenebilirlik matrisi (RTM) ile risk raporu çıkaran, yerelde çalışan Türkçe ihale inceleme aracı.</sub>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Node.js-22.13%2B-2f5bea?style=flat-square&labelColor=0e1116&logo=nodedotjs&logoColor=white" alt="Node.js 22.13+" />
  <img src="https://img.shields.io/badge/React-19-2f5bea?style=flat-square&labelColor=0e1116&logo=react&logoColor=white" alt="React 19" />
  <img src="https://img.shields.io/badge/Hono-API-2f5bea?style=flat-square&labelColor=0e1116&logo=hono&logoColor=white" alt="Hono" />
  <img src="https://img.shields.io/badge/SQLite-yerel-2f5bea?style=flat-square&labelColor=0e1116&logo=sqlite&logoColor=white" alt="SQLite, yerel" />
  <img src="https://img.shields.io/badge/lisans-MIT-2f5bea?style=flat-square&labelColor=0e1116" alt="MIT lisansı" />
</p>

<p align="center">
  <a href="#neler-yapabilir">Özellikler</a> ·
  <a href="#ekran-görüntüleri">Ekranlar</a> ·
  <a href="#nasıl-çalışır">Nasıl çalışır?</a> ·
  <a href="#kurulum">Kurulum</a> ·
  <a href="#kullanım">Kullanım</a> ·
  <a href="#geliştirme">Geliştirme</a>
</p>

<br />

<p align="center">
  <img src="docs/screenshots/gereksinimler-light.png" alt="Gereksinimler: solda madde listesi, ortada şartname ve teklif alıntısı yan yana, sağda özellikler" width="100%" />
  <br />
  <sub><b>Gereksinimler</b> · şartname maddesi, teklifteki kanıt alıntısı ve önerilen karar tek ekranda</sub>
</p>

<br />

> [!NOTE]
> **İzlek**, bir şeyin izlediği yol demektir. Uygulama da her kararın yolunu açık tutar: şartnamedeki madde, sayfası, teklifte ona karşılık gelen cümle, modelin önerisi ve insanın onayı birbirine bağlı kalır. Rapordaki her satırın nereden geldiği görülebilir.

## Neler yapabilir?

<table>
  <tr>
    <td width="50%" valign="top">
      <h3>📄&nbsp; Ayrıştır</h3>
      Teknik şartnameyi PDF, görsel (PNG, JPEG, WebP), Markdown ya da düz metin olarak yükle. Metin sayfa sayfa çıkarılır; numaralı başlıklar (<code>4.2.1</code>, <code>REQ-001</code>…) maddelere dönüşür, şemalar temizlenmiş SVG olarak maddenin yanında durur. Uzun PDF'ler 20 sayfalık parçalara bölünür.
    </td>
    <td width="50%" valign="top">
      <h3>🏷️&nbsp; Sınıflandır</h3>
      Her madde için zorunluluk derecesi, disiplin, ilgili standart ya da mevzuat, sertifika gereksinimi ve 0–3 arası ticari/cezai risk puanı çıkarılır. Toplu işler hızlı <code>laya</code> ile yapılır, belirsiz kalanlar ve şekilli maddeler <code>clef</code>'e yükseltilir.
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3>⚖️&nbsp; Karşılaştır</h3>
      Teklif dokümanını şartnameyle karşılaştır: her madde için <b>Karşılanıyor</b>, <b>Kısmen</b>, <b>Eksik</b> ya da <b>Uyumsuz</b> kararı, tekliften birebir alıntı, boşluk analizi ve önerilen aksiyon gelir. Tek bir madde için <b>Derin inceleme</b> akıl yürütme iziyle birlikte daha güçlü modelle yapılır. Birden çok teklif yan yana kıyaslanır.
    </td>
    <td width="50%" valign="top">
      <h3>✅&nbsp; Karar ver</h3>
      Model kararı yalnızca öneridir. Maddeler arasında <kbd>J</kbd> <kbd>K</kbd> ile gezip <kbd>1</kbd>–<kbd>4</kbd> ile karar ver, <kbd>Enter</kbd> ile onayla. İnsan onaylı kararlar sonraki toplu karşılaştırmalarda ezilmez; her maddeye çözüm notu düşülebilir.
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3>🧠&nbsp; Kurumsal hafıza</h3>
      Geçmiş projelerdeki maddeler ve çözüm notları anlamsal olarak aranır. Her maddede "Emsaller" bölümü benzer eski maddeleri gösterir; <b>Hafıza</b> ekranında bütün projelere kaynak atıflı soru sorulabilir.
    </td>
    <td width="50%" valign="top">
      <h3>📊&nbsp; Raporla</h3>
      İzlenebilirlik matrisi Excel uyumlu CSV (UTF-8 BOM) ya da yönetici özeti, RTM tablosu ve kritik kayıtları içeren Markdown rapor olarak dışa aktarılır. Hücreler formül enjeksiyonuna, rapor yapı enjeksiyonuna karşı kaçışlanır.
    </td>
  </tr>
  <tr>
    <td colspan="2" valign="top">
      <h3>🧭&nbsp; Alana göre denetim profilleri</h3>
      Disiplinler, standart aileleri ve sınıflandırma ölçütleri seçilen profile göre değişir: <b>Genel Kurumsal & Kamu İhale</b> (4734 KİK / EKAP), <b>Savunma & Havacılık</b>, <b>BT, Telekom & Finans</b>, <b>Sağlık & Medikal Tedarik</b>, <b>Enerji, Altyapı & İnşaat</b>. Kurumun kendi rubriği de tanımlanıp JSON olarak içe ve dışa aktarılabilir.
    </td>
  </tr>
</table>

## Ekran görüntüleri

<p align="center">
  <img src="docs/screenshots/ozet-dark.png" alt="Özet ekranı, koyu tema" width="100%" />
  <br />
  <sub><b>Özet</b> · seçili teklifin uyum dağılımı, yüksek riskli ve dikkat gerektiren maddeler</sub>
</p>

<table>
  <tr>
    <td width="50%" align="center">
      <img src="docs/screenshots/projeler-light.png" alt="Projeler" /><br />
      <sub><b>Projeler</b> · her ihale, alanı, uyum çubuğu ve belge sayısıyla</sub>
    </td>
    <td width="50%" align="center">
      <img src="docs/screenshots/belgeler-light.png" alt="Belgeler" /><br />
      <sub><b>Belgeler</b> · şartnameden çıkarılan maddeler ve metindeki yerinde şemalar</sub>
    </td>
  </tr>
  <tr>
    <td colspan="2" align="center">
      <img src="docs/screenshots/gereksinimler-dark.png" alt="Gereksinimler, koyu tema" width="100%" /><br />
      <sub><b>Koyu tema</b> · aynı inceleme düzeni</sub>
    </td>
  </tr>
</table>

## Tasarım

- **Sakin, yoğun bir çalışma yüzeyi.** İnceleme ekranı üç sütundur: madde listesi, şartname ile teklif alıntısının iz çizgisiyle bağlandığı orta alan ve maddenin özellikleri. Gözün aradığı tek şey karardır.
- **Durum glifleri.** Dört uyum durumu renkle birlikte biçimle de ayrılır (dolu, yarım, kesikli, çarpı); renk körlüğünde de okunur.
- **Tek vurgu rengi.** Mavi (`#2f5bea`) yalnızca etkin durum ve ana eylemde kullanılır; risk ve uyumsuzluk kendi anlam renklerini taşır.
- **Yazı.** Arayüz Geist, kod ve numaralar Geist Mono; ikisi de yerelden yüklenir.
- **Logo.** Bir noktadan çıkıp dönen ve mavi bir noktada biten çizgi: bir maddenin şartnameden teklife izlediği yol.
- **Erişilebilirlik.** Açık ve koyu tema, sistem tercihine uyum, her şey klavyeyle kullanılabilir; <kbd>?</kbd> kısayol listesini açar.

## Nasıl çalışır?

İzlek, [EVREN LLM Gateway](https://evren.ssyz.org.tr) üzerinden sunulan modelleri bir araya getirir:

```mermaid
flowchart LR
    A[Şartname PDF / görsel / md] -->|dots-ocr · deepseek-ocr-2| B[Sayfa metni + SVG şemalar]
    B -->|madde ayrıştırıcı| C[(SQLite)]
    C -->|laya → clef| D[Zorunluluk · disiplin · standart · risk]
    T[Teklif dokümanı] -->|OCR| C
    C -->|deepseek-v4.1-flash · glm-5.3| E[Uyum kararı + kanıt alıntısı]
    E -->|insan onayı| F[RTM · CSV / Markdown rapor]
    C -->|qwen3-embedding-8b → qwen3-reranker-8b| G[Kurumsal hafıza · emsaller]
```

| Aşama | Model | Uç nokta |
|---|---|---|
| OCR ve şema çıkarımı | `dots-ocr`, `deepseek-ocr-2` | `POST /v1/ocr` |
| Madde sınıflandırma | `laya` (toplu, 64 madde/çağrı), `clef`, `clef-flash` (görselli) | `POST /v1/systemone`, `/v1/systemone/batch` |
| Teklif karşılaştırma, derin inceleme | `deepseek-v4.1-flash`, `glm-5.3` | `POST /v1/chat/completions` |
| Gömme (1024 boyut) | `qwen3-embedding-8b` | `POST /v1/embeddings` |
| Yeniden sıralama | `qwen3-reranker-8b` | `POST /v1/rerank` |

Model çıktıları şemayla doğrulanır ve yalnızca o anki batch'teki maddelere yazılır; model başka bir maddenin kararını değiştiremez. Düz metin ve Markdown belgeler yerelde, hiç token harcamadan ayrıştırılır. Projeler, belgeler, maddeler, kararlar ve vektörler Node'un yerleşik `node:sqlite` modülüyle yerel bir veritabanında tutulur; dışarıya yalnızca EVREN API çağrıları gider. EVREN anahtarı olmadan da örnek projelerle **demo modunda** gezilebilir.

## Kurulum

**Gereksinimler**

- Node.js **22.13** veya üzeri (yerleşik `node:sqlite` için)
- npm (workspaces)
- Bir EVREN API anahtarı: [evren.ssyz.org.tr/api-keys](https://evren.ssyz.org.tr/api-keys) (demo modu için gerekmez)

**Adımlar**

```bash
git clone https://github.com/gorkemio/izlek.git
cd izlek
npm install
cp .env.example .env
```

`.env` dosyasını açıp anahtarını yaz:

```ini
EVREN_API_KEY=evren_llm_...

# İsteğe bağlı
EVREN_BASE_URL=https://evren-llmapi.ssyz.org.tr/v1
PORT=3001
DB_PATH=./data/izlek.sqlite
UPLOAD_DIR=./data/uploads
HOST=127.0.0.1             # varsayılan: yalnızca bu bilgisayar
IZLEK_ALLOWED_HOSTS=       # localhost dışında bir adla erişilecekse (virgülle)
IZLEK_MAX_UPLOAD_MB=45     # yükleme boyutu sınırı
IZLEK_MAX_PDF_PAGES=500    # PDF sayfa sınırı (her 20 sayfa bir OCR çağrısı)
```

Kurum içi (air-gapped) kurulumlar için OCR, SystemOne ve gömme uç noktaları `EVREN_OCR_BASE_URL`, `EVREN_SYSTEMONE_BASE_URL` ve `EVREN_EMBED_BASE_URL` ile ayrı ayrı yönlendirilebilir.

> [!IMPORTANT]
> **Güvenlik.** İzlek'te kimlik doğrulaması yoktur; bu yüzden sunucu varsayılan olarak yalnızca `127.0.0.1` üzerinde dinler. Başka sitelerden gelen istekler (CSRF) ve yabancı `Host` başlıkları (DNS rebinding) reddedilir, yüklemeler boyut ve sayfa sayısıyla sınırlanır, belgelerden gelen SVG'ler sunucuda ve tarayıcıda iki kez temizlenir. `HOST=0.0.0.0` yazarsan ağdaki herkes ihale dokümanlarını okuyabilir ve API kotanı kullanabilir.

Geliştirme sunucusunu başlat:

```bash
npm run dev
```

Arayüz [http://localhost:5173](http://localhost:5173) adresinde açılır; API `3001` portunda çalışır. İlk analizden önce EVREN kullanım şartlarını bir kez onaylaman istenir.

## Kullanım

1. **Proje oluştur.** İhale kodunu, adını ve denetim profilini seç. Denemek için ilk açılıştaki **örnek proje** yeterli (savunma, BT/finans ve sağlık paketleri).
2. **Belgeleri yükle.** **Belgeler** sekmesinden şartnameyi ve teklifleri bırak; şartname maddeleri otomatik ayrıştırılır.
3. **Sınıflandır ve karşılaştır.** **Gereksinimler** ekranında maddeleri sınıflandır, üstten bir teklif seçip karşılaştır.
4. **Kararları onayla.** Her maddede önerilen kararı kabul et ya da değiştir, gerekirse derin inceleme iste ve not düş.
5. **Raporla.** **Özet** ekranından tabloyu gözden geçir, CSV ya da Markdown raporu indir.

<details>
<summary><b>Klavye kısayolları</b></summary>

| Kısayol | İşlev |
|---|---|
| <kbd>⌘</kbd> / <kbd>Ctrl</kbd> + <kbd>K</kbd> | Komut paleti: madde, görünüm ya da eylem ara |
| <kbd>J</kbd> · <kbd>K</kbd> (ya da <kbd>↓</kbd> · <kbd>↑</kbd>) | Sonraki · önceki madde |
| <kbd>1</kbd> – <kbd>4</kbd> | Karar ver: karşılanıyor, kısmen, eksik, uyumsuz |
| <kbd>Enter</kbd> | Kararı onayla ve sonraki maddeye geç |
| <kbd>E</kbd> · <kbd>N</kbd> · <kbd>D</kbd> | Kararı düzenle · not düş · derin inceleme |
| <kbd>X</kbd> | Maddeyi seç (toplu işlem) |
| <kbd>/</kbd> | Madde aramasına geç |
| <kbd>Esc</kbd> | Seçimi temizle |
| <kbd>?</kbd> | Kısayol listesi |

</details>

## Proje yapısı

<details>
<summary>Dizin ağacını göster</summary>

```
izlek/
├── client/                 # React 19 + Vite + Tailwind arayüzü
│   └── src/
│       ├── app/            # Kabuk, yönlendirme, proje bağlamı, komut paleti
│       ├── features/
│       │   ├── projects/   # Proje listesi, ilk açılış
│       │   ├── overview/   # Özet: uyum dağılımı, dikkat gerektirenler, teklif kıyası
│       │   ├── requirements/ # Madde listesi, dosya, iz çizgisi, matris görünümü
│       │   ├── documents/  # Yükleme, sayfa önizlemesi, şemalar
│       │   └── memory/     # Kurumsal hafıza
│       ├── components/     # UI parçaları, rubrik düzenleyici, EVREN pencereleri
│       └── lib/            # API istemcisi, SVG temizleyici, karar/iz yardımcıları
├── server/                 # Hono API
│   ├── src/
│   │   ├── evren/          # EVREN istemcisi, OCR, SystemOne, RTM karşılaştırma, hafıza, SVG temizleyici
│   │   ├── services/       # Madde ayrıştırıcı, dışa aktarım, örnek veri
│   │   ├── db/             # node:sqlite şeması ve erişim katmanı
│   │   └── security.ts     # Host / Origin denetimi, gövde sınırları, güvenlik başlıkları
│   └── tests/              # Vitest
├── shared/                 # Ortak zod şemaları, denetim profilleri, SystemOne rubriği
└── docs/                   # README görselleri
```

</details>

## API

<details>
<summary>Uç noktaları göster</summary>

| Yöntem | Yol | Açıklama |
|---|---|---|
| `GET` | `/api/health` | Sağlık kontrolü |
| `GET` | `/api/evren/status` | Anahtar, şart onayı ve kota |
| `GET` · `POST` | `/api/evren/terms` · `/api/evren/terms/accept` | Kullanım şartları · onay |
| `GET` | `/api/profiles` | Denetim profilleri |
| `GET` · `POST` | `/api/projects` | Proje listesi · yeni proje |
| `PATCH` · `DELETE` | `/api/projects/:id/profile` · `/api/projects/:id` | Profil/rubrik değiştirme · proje silme |
| `POST` | `/api/projects/seed-demo` | Örnek projeleri yükler |
| `GET` · `POST` | `/api/projects/:id/documents` | Belgeler · yükleme (multipart) |
| `DELETE` | `/api/documents/:docId` | Belge silme |
| `GET` | `/api/documents/:docId/pages` · `/pages/:n/image` | Sayfa metni ve şemalar · sayfa görseli |
| `GET` | `/api/projects/:id/clauses` | Maddeler (sınıflandırma, karar, notlarla) |
| `POST` | `/api/projects/:id/classify` · `/api/clauses/:id/classify` | Toplu · tekil sınıflandırma |
| `POST` | `/api/projects/:id/rtm/compare` | Teklif karşılaştırma |
| `PATCH` | `/api/clauses/:id/rtm` | İnsan kararı |
| `POST` | `/api/clauses/:id/deep-audit` | Derin inceleme |
| `POST` | `/api/clauses/:id/notes` | Çözüm notu |
| `GET` | `/api/clauses/:id/similar` | Emsaller |
| `POST` | `/api/memory/search` · `/api/memory/ask` | Hafızada arama · soru |
| `POST` | `/api/projects/:id/reindex` | Hafızayı yeniden indeksler |
| `GET` | `/api/projects/:id/export/csv` · `/export/markdown` | RTM dışa aktarımı |

</details>

## Geliştirme

```bash
npm run dev        # API + arayüz (izleme modunda)
npm test           # Vitest: ayrıştırıcı, sınıflandırma, karşılaştırma, dışa aktarım, güvenlik
npm run typecheck  # Üç paketin tip denetimi
npm run build      # Üretim derlemesi (server/dist, client/dist)
npm start          # Derlenmiş arayüzü ve API'yi tek süreçte sunar
```

Arayüz bileşenleri Radix ve cmdk üzerine kuruludur; ikonlar Lucide'dandır.

## Lisans

[MIT](LICENSE) © 2026 Görkem İnanç Özdemir

<p align="center"><sub>her kararın izlediği yol</sub></p>
