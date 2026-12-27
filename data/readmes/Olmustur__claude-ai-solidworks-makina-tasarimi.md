# Claude AI ve SolidWorks ile Makina Tasarımı

**Yapay zekâ (AI) ile tasarlanmış döner tablalı şişe dolum ve kapak kapatma makinası**

<img src="gorseller/calisan-makina-720.gif" width="100%" alt="Çalışan makina">

Saatte 7200 şişe hedefiyle tasarlanmış, sürekli döner bir makina. 24 dolum istasyonu ve 8 kapatma başlığı var. Bütün imalat parçaları ve montajlar SolidWorks 2024 dosyası olarak bu depoda. **Deneme tasarımıdır, imalata hazır değildir** ([ayrıntı](#not)).

[Nasıl yapıldı](#nasıl-yapıldı) · [Yolculuk](#şişenin-yolculuğu) · [Özellikler](#özellikler) · [Gruplar](#gruplar) · [Patlatılmış görünüş](#patlatılmış-görünüş) · [Denetim](#bağımsız-denetim-ne-buldu) · [Dosyalar](#dosyalar) · [Nasıl açılır](#nasıl-açılır)

## Nasıl yapıldı?

3B modelleri yapay zekâ asistanı Claude, SolidWorks'ün programlama arayüzü (COM API) üzerinden betiklerle yaptı. İstekleri ve ana kararları ben verdim. Görseller aynı modelden Blender'da üretildi. Animasyonda ve yakın çekimlerde, içi görünsün diye koruma kabini, kapak besleyicisi ve kapatma karuselinin üst kapağı gizlendi. Renkler temsilidir; şişe ve kapaklar yalnız görsellerde var.

## Şişenin yolculuğu

Bant → helezon → giriş yıldızı → **dolum karuseli** → aktarma yıldızı → **kapatma karuseli** → çıkış yıldızı → bant

**1. Giriş.** Helezon, sırada bekleyen şişeleri birbirinden ayırır ve giriş yıldızının yuvalarına verir.

![Helezon ve giriş yıldızı](gorseller/yakin-giris.jpg)

**2. Dolum.** Şişe karuselle birlikte döner. Üstündeki pistonun makarası sabit bir kamın kanalında gider; piston iner ve ürünü şişeye basar. Öndeki çapraz parça kapak oluğudur.

![Dolum karuseli](gorseller/yakin-dolum.jpg)

**3. Kapak ve kapatma.** Dolu şişe aktarma yıldızında kapak oluğunun altından geçerken kapağını alır. Sonra kapatma karuselinde bir başlık inip kapağı sıkar.

![Kapak oluğu ve kapatma karuseli](gorseller/yakin-kapatma.jpg)

| Olay | Süre |
|---|---|
| Her yeni şişe | 0,5 s |
| Dolum karuselinin bir turu | 12 s |
| Bir şişenin dolumu | 6,8 s |
| Kapatma karuselinin bir turu | 4 s |

<sub>Süreler tasarım değeridir. Animasyon gerçek hızın yaklaşık üçte ikisiyle oynar.</sub>

## Özellikler

| Özellik | Değer |
|---|---|
| Kapasite | 7200 şişe/saat (tasarım hedefi, denenmedi) |
| Şişe | 250 ml, Ø60 × 150 mm (varsayım) |
| Kapak | Ø28 vidalı, dış ölçü Ø31 × 18 mm (varsayım) |
| Dolum | 24 istasyon, sabit kamdan sürülen Ø63 piston |
| Hazne | Çalışma seviyesinde yaklaşık 55 litre, halka biçiminde |
| Kapatma | 8 başlık, manyetik tork kavraması, 1,6 Nm |
| Ana tahrik | 0,75 kW motor-redüktör, dişli ve triger kayış |
| Dış ölçü | 3414 × 2220 × 1934 mm (modelde, kapılar kapalı) |
| Başlıca malzemeler | AISI 304 gövde, sıvıya değen metal imalat parçalarında AISI 316L, POM yıldız ve helezon |

<table>
  <tr>
    <td width="50%"><img src="gorseller/genel-on.jpg" alt="Makinanın önden görünüşü"></td>
    <td width="50%"><img src="gorseller/genel-arka.jpg" alt="Makinanın arkadan görünüşü"></td>
  </tr>
  <tr>
    <td align="center"><sub>Önden, solda şişe girişi</sub></td>
    <td align="center"><sub>Arkadan</sub></td>
  </tr>
</table>

## Gruplar

Her grup makinadan ayrı gösterildi, bu yüzden bazı parçalar havada durur. Resme tıklayınca grubun klasörü açılır.

<table>
  <tr>
    <td align="center" valign="top" width="50%"><a href="cizimler/01%20-%20%C5%9Ease%20Grubu"><img src="gorseller/grup-01-sase.jpg" width="400" alt="Şase"></a><br><b>Şase</b><br><sub>Makinayı taşıyan gövde. İki karusel ve üç yıldız, 25 mm kalınlığındaki tek bir plakaya bağlanır.</sub></td>
    <td align="center" valign="top" width="50%"><a href="cizimler/02%20-%20Dolum%20Karuseli"><img src="gorseller/grup-02-dolum-karuseli.jpg" width="400" alt="Dolum karuseli"></a><br><b>Dolum karuseli</b><br><sub>24 piston, sabit bir kamın kanalında giden makaralarla iner ve kalkar. Şişe gelmezse ürün hazneye geri döner.</sub></td>
  </tr>
  <tr>
    <td align="center" valign="top" width="50%"><a href="cizimler/03%20-%20Kapatma%20Karuseli"><img src="gorseller/grup-03-kapatma-karuseli.jpg" width="400" alt="Kapatma karuseli"></a><br><b>Kapatma karuseli</b><br><sub>8 başlık şişeyle birlikte dönerken kapağı sıkar. Torku manyetik kavrama sınırlar, şişeyi makas kıskaç tutar.</sub></td>
    <td align="center" valign="top" width="50%"><a href="cizimler/04%20-%20Kapak%20Besleme%20Grubu"><img src="gorseller/grup-04-kapak-besleme.jpg" width="400" alt="Kapak besleme"></a><br><b>Kapak besleme</b><br><sub>Kapaklar besleyiciden oluğa iner. Şişe, oluğun ucunun altından geçerken kapağını kendisi alır.</sub></td>
  </tr>
  <tr>
    <td align="center" valign="top" width="50%"><a href="cizimler/05%20-%20%C5%9Ei%C5%9Fe%20Aktarma%20ve%20Helezon"><img src="gorseller/grup-05-sise-aktarma.jpg" width="400" alt="Şişe aktarma"></a><br><b>Şişe aktarma</b><br><sub>Helezon sıradaki şişeleri aralar, üç yıldız onları karusellerden geçirip banda geri verir.</sub></td>
    <td align="center" valign="top" width="50%"><a href="cizimler/06%20-%20Konvey%C3%B6r%20Grubu"><img src="gorseller/grup-06-konveyor.jpg" width="400" alt="Konveyör"></a><br><b>Konveyör</b><br><sub>Şişeleri getirip götüren bant. Çıkıştaki yönlendirici, kapaksız ya da eğik kapaklı şişeyi banttan ayırır; öndeki kutu bu şişeler içindir.</sub></td>
  </tr>
  <tr>
    <td align="center" valign="top" width="50%"><a href="cizimler/07%20-%20Ana%20Tahrik%20Grubu"><img src="gorseller/grup-07-ana-tahrik.jpg" width="400" alt="Ana tahrik"></a><br><b>Ana tahrik</b><br><sub>Tek motor karuselleri dişlilerle, giriş ve çıkış yıldızlarını triger kayışlarla döndürür. Elle çevirme kolu vardır.</sub></td>
    <td align="center" valign="top" width="50%"><a href="cizimler/08%20-%20Koruma%20Kabini"><img src="gorseller/grup-08-koruma-kabini.jpg" width="400" alt="Koruma kabini"></a><br><b>Koruma kabini</b><br><sub>Paslanmaz çerçeve, saydam polikarbonat panolar ve dört kapı. Sağ öndeki eğik oluk, ayrılan hatalı şişeleri kapalı kutuya indirir.</sub></td>
  </tr>
</table>

## Patlatılmış görünüş

![Patlatılmış görünüş](gorseller/patlatilmis-yatay.jpg)

[Dikey hali](gorseller/patlatilmis-dikey.jpg)

## Bağımsız denetim ne buldu?

Grup montajlarında ilişki hatası ve açıklanamayan çakışma yoktu. Modelleri çizenlerden ayrı çalışan denetçiler yine de **8 kritik hata** buldu. Hepsi düzeltildi:

| Yer | Hata | Düzeltme |
|---|---|---|
| Kapatma karuseli, tabla | Cıvata 58 mm, gireceği aralık 36 mm: takılamıyor | Üstten uzun cıvata |
| Kapatma karuseli, manyetik kavrama | Kavramayı mile bağlayan parça yok, düşebilir | Göbeğe 2 setskur, milde düz freze |
| Kapatma karuseli, sıkma halkası | Halkanın dişleri kapağa değmiyor | Diş uçları Ø31,4 yerine Ø30,4 |
| Dolum karuseli, tetik pimi | Dönen kapak, duran pime 0,34 mm yaklaşıyor | Boşluk 1,84 mm |
| Ana tahrik, redüktör mili | Mili aşağı doğru tutan yüzey yok | Segman, cıvata ve pul |
| Ana tahrik, ana kavrama | Kavrama altta boşta, düşerse tahrik kesilir | Millere düz freze; setskurlu göbek, kavramanın sipariş şartı |
| Şase, pano kutusu | Kutu yerindeyken somunlara el girmiyor | Kaynak somunu |
| Kabin, hatalı şişe oluğu | Oluk, muhafazası ve kapısı hiçbir yere bağlı değil | Kulak, konsol ve menteşe |

Parçalar iç içe girmediği için bu hataları çakışma taraması göstermez. Son denetimde açık kritik ya da orta önemde bulgu kalmadı.

## Dosyalar

| Klasör | İmalat parçası (çeşit) | Montaj |
|---|---|---|
| [00 - Ana Montaj](cizimler/00%20-%20Ana%20Montaj) | – | 1 |
| [01 - Şase Grubu](cizimler/01%20-%20%C5%9Ease%20Grubu) | 45 | 1 |
| [02 - Dolum Karuseli](cizimler/02%20-%20Dolum%20Karuseli) | 45 | 4 |
| [03 - Kapatma Karuseli](cizimler/03%20-%20Kapatma%20Karuseli) | 35 | 4 |
| [04 - Kapak Besleme Grubu](cizimler/04%20-%20Kapak%20Besleme%20Grubu) | 22 | 1 |
| [05 - Şişe Aktarma ve Helezon](cizimler/05%20-%20%C5%9Ei%C5%9Fe%20Aktarma%20ve%20Helezon) | 37 | 6 |
| [06 - Konveyör Grubu](cizimler/06%20-%20Konvey%C3%B6r%20Grubu) | 32 | 1 |
| [07 - Ana Tahrik Grubu](cizimler/07%20-%20Ana%20Tahrik%20Grubu) | 45 | 9 |
| [08 - Koruma Kabini](cizimler/08%20-%20Koruma%20Kabini) | 52 | 1 |
| **Toplam** | **313** | **28** |

- [Sarf Malzemeler](cizimler/Sarf%20Malzemeler): cıvata, rulman, motor, sensör gibi hazır parçalar. Bir kısmı üreticilerin paylaştığı modeller, bir kısmı sade temsil.
- [Malzeme Listesi.xlsx](cizimler/Malzeme%20Listesi/Malzeme%20Listesi.xlsx): imalat parçaları, satın alınanlar ve bağlantı elemanları.
- [Video](gorseller/calisan-makina.mp4) ve [büyük GIF](gorseller/calisan-makina.gif)

## Nasıl açılır?

1. Depoyu indirin (yaklaşık 220 MB). Klasör düzenini ve dosya adlarını değiştirmeyin, montajlar parçaları bu düzenle bulur.
2. SolidWorks 2024 ya da daha yeni bir sürümle `cizimler/00 - Ana Montaj/261224-008 Dolum ve Kapatma Makinası.SLDASM` dosyasını açın.

Ana montajın iki konfigürasyonu var: `Çalışma` sabittir. `Serbest` konumunda karuseller, yıldızlar ve helezon elle döndürülebilir; birbirlerini çevirmezler.

## Not

Bu bir deneme tasarımıdır, imalata hazır değildir. Şişe ve kapak ölçüleri varsayımdır, bazı hazır ürünler seçilmemiştir ve risk değerlendirmesi yapılmamıştır. Teknik resim yoktur.

Kablo, hortum, kapı ve kapak contaları, kapı switchleri, ekran, butonlar, ikaz lambası, gövdenin ayar ayakları, ürün giriş vanası ve pano içi elemanlar montajda yer almaz. Ayar ayakları olmadığı için gövde resimlerde yerden biraz yukarıda görünür. Tam döküm malzeme listesinin "Modelde" sütunundadır.
