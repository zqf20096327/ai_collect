# Claude ile SolidWorks: bir yapay zekâ ajanına CAD öğretme günlüğü

🇬🇧 English summary: [README.en.md](README.en.md)

<p>
  <img src="https://img.shields.io/badge/SolidWorks-2024%20SP1-c8102e" alt="SolidWorks 2024 SP1">
  <img src="https://img.shields.io/badge/deneme-57-2b6cb0" alt="57 deneme">
  <img src="https://img.shields.io/badge/mekanizma-19-2f855a" alt="19 mekanizma">
  <img src="https://img.shields.io/badge/model-STEP%20%C2%B7%20STL%20%C2%B7%20SLDPRT-6b46c1" alt="STEP, STL, SLDPRT">
  <a href="LICENSE"><img src="https://img.shields.io/badge/lisans-CC%20BY%204.0-lightgrey" alt="CC BY 4.0"></a>
</p>

12 Kasım 2026'da Claude'a SolidWorks'te ilk parçasını çizdirdim: ortasında delik olan bir plaka. 9 Aralık 2026'ya geldiğimizde aynı ajan evolvent dişliler kuruyor, çift kardanda sabit hız ayarı yapıyor ve kendi eski sonuçlarını denetleyip yanlışlarını düzeltiyordu.

Bu depo o dört haftanın günlüğü: 57 deneme, ne yapıldığı, neyin kırıldığı ve ne öğrenildiği.

<table>
  <tr>
    <td align="center"><a href="bolumler/7-mekanizma.md"><img src="gorseller/hareket/43-dort-cubuk.gif" width="185" alt="Dört çubuk mekanizması"></a><br><sub><b>Dört çubuk</b></sub></td>
    <td align="center"><a href="bolumler/7-mekanizma.md"><img src="gorseller/hareket/43-disli-kremayer.gif" width="185" alt="Dişli ve kremayer"></a><br><sub><b>Dişli ve kremayer</b></sub></td>
    <td align="center"><a href="bolumler/7-mekanizma.md"><img src="gorseller/hareket/52-kulis.gif" width="185" alt="Kulisli kol"></a><br><sub><b>Kulisli kol</b></sub></td>
    <td align="center"><a href="bolumler/7-mekanizma.md"><img src="gorseller/hareket/45-krank-biyel-kizak.gif" width="185" alt="Krank-biyel-kızak"></a><br><sub><b>Krank-biyel-kızak</b></sub></td>
  </tr>
</table>

<p align="center">
  <a href="bolumler/7-mekanizma.md"><b>▶ Mekanizma serisinin tamamını izleyin: 19 deneme, hareketli görüntüler ve öğrenilenler → Bölüm 7</b></a>
</p>

<sub>Görüntüler SolidWorks hareket etüdünden (Basic Motion) okunan konumlarla canlandırıldı. Dört çubuğun ara kareleri, SolidWorks karelerini 0,004 mm içinde tutturan kapanma denklemiyle eşit adımlara bölündü. GIF'lere tıklayınca da Bölüm 7 açılır.</sub>

### Denemelerden seçilmiş modeller

![Denemelerden seçilmiş modeller](gorseller/00-pano.png)

## Nasıl çalıştık?

- **Araç:** SolidWorks 2024. Claude, SolidWorks'e bir MCP bağlantısı ve PowerShell/C# betikleriyle doğrudan COM API'si üzerinden erişti. Fare ve klavye kullanılmadı; her parça bir betikle kuruldu.
- **Benim rolüm:** Görevi vermek, sorularına cevap vermek, standartlarımı öğretmek ve sonucu denetlemek.
- **Kural:** Her iddia ölçülerek doğrulandı. Hacim elle hesaplandı, ölçüler değiştirilip model yeniden kuruldu, sonuçlar kaydedilip kapatılıp yeniden açılarak sınandı. Tahmin yerine küçük bir deneme parçasıyla ölçüldü.
- **Zamanla:** Tek ajanla başladık. Sonra birden fazla ajan aynı SolidWorks'ü sırayla kullanmaya başladı; biri planı yazıyor, biri uyguluyor, biri bağımsız olarak denetliyordu.

```mermaid
flowchart TD
    U["Ben: görev ve standartlar"]
    P["Planlayan ajan: planı yazar"]
    X["Uygulayan ajan: betikle kurar"]
    L["SolidWorks kilidi: sırayla erişim"]
    SW["SolidWorks (COM API)"]
    D["Bağımsız denetleyen ajan: plana ve sonuca bakar"]
    Q{"Bulgu var mı?"}
    O["Ben: sonucu denetler, onaylarım"]

    U -->|"görev"| P
    P -->|"sorular (K1, K2, …)"| U
    P -->|"plan"| X
    X -->|"kilidi alır"| L
    L -->|"tek yazan ajan"| SW
    SW -->|"model"| D
    P -.->|"plan"| D
    D --> Q
    Q -->|"Evet: yeni tur"| X
    Q -->|"Hayır"| O
```

## Bölümler

| # | Bölüm | Denemeler | Ne var? |
|---|---|---|---|
| 1 | [İlk adımlar](bolumler/1-ilk-adimlar.md) | 01-09 | İlk plaka, tersine modelleme, sac, torna, ilk teknik resim |
| 2 | [Resimden model: körlemesine test setleri](bolumler/2-test-setleri.md) | 10, 11, 14 | Kendi çizdiğim 30 parça yalnız teknik resimden; ölçülebilir öğrenme eğrisi |
| 3 | [API dedektifliği](bolumler/3-api-dedektifligi.md) | 12, 13, 16-21, 27 | Belgede yazanla gerçekte olanın farkı; sessizce başarısız olan çağrılar |
| 4 | [Şablonlar ve standartlar](bolumler/4-sablonlar.md) | 15, 22, 36 | Kendi şablonlarımı bozmadan değiştirmek |
| 5 | [Serbest form ve ürün modelleme](bolumler/5-serbest-form.md) | 23-34 | Bardak, parfüm şişeleri, oyuncu faresi, yüzey modelleme |
| 6 | [Çok ajan ve altyapı](bolumler/6-cok-ajan.md) | 30, 32, 35, 37, 38 | Aynı işi ajanlara bölmek, iki SolidWorks'ü paralel çalıştırmak |
| 7 | [Mekanizma serisi](bolumler/7-mekanizma.md) | 39-57 | Dört çubuktan çift kardana: mate'ler gerçekte nasıl davranıyor? |

## Modeller

Denemelerin SolidWorks dosyaları [`modeller/`](modeller/README.md) klasöründe: 29 deneme klasörü, 123 SolidWorks dosyası, 110 STEP ve 108 STL.

- **Programınız yoksa:** GitHub'da herhangi bir `.stl` dosyasına tıklayın; model tarayıcıda açılır, fareyle döndürüp yakınlaştırabilirsiniz. STEP dosyaları ise her CAD programında açılır.

- **Sürüm:** Dosyalar SolidWorks 2024 SP1 ile kaydedildi. SolidWorks eski sürümlerle geriye dönük açılmaz; 2023 ve öncesini kullanıyorsanız STEP dosyalarını açın.
- **Toplu indirme:** Bütün modeller tek zip olarak [Sürümler](https://github.com/Olmustur/claude-ile-solidworks/releases/latest) sayfasında.

## Öne çıkan altı ders

1. **"Hatasız" doğru demek değil.** SolidWorks hata vermediği hâlde yanlış fazda bir dişli, yanlış dalda bir mekanizma, kilitli bir kol gördük. Sonucu her zaman formülle karşılaştırmak gerekiyor.
2. **Hacim tutuyor diye model doğru değil.** Test setlerinde 10 parçanın 7'sinde hacim birebir tuttu, ama unsur ağacı hiçbirinde tam tutmadı. Diş çapı, boşaltma tipi, ölçü adı gibi bilgiler hacim kontrolünde görünmüyor.
3. **Belge yanılabilir, deney karar verir.** Bazı resmi API açıklamaları deneyle çürütüldü. Bazı çağrılar hata vermeden hiçbir şey yapmıyor.
4. **Kural yazmanın da riski var.** İlk test setinden çıkarılan kuralların yaklaşık yarısı ikinci sette tutmadı. Kurallar "varsayılan + emin değilsen sor" biçimine geçti.
5. **Statik çözüm ile hareket simülasyonu farklı dünyalar.** Dişli, vida, kardan ve kayış mate'leri API'nin normal çözümünde hareketi iletmiyor; hareket etüdünde (Basic Motion) kuramla birebir çalışıyor.
6. **Ajan kendi yanlışını bulabiliyor.** Bir tuzak keşfedilince önceki sonuçların envanteri çıkarıldı, riskli olanlar yeniden sınandı. Bu öz denetim, işin en değerli kısmı oldu.

## Rakamlarla

![Üç körlemesine test setinde öğrenme eğrisi: taslak düzlemi uyumu 2/10'dan 9/10'a çıktı, alışkanlıktan gelen hata 35'ten 15'e indi](gorseller/ogrenme-egrisi.png)

- 57 deneme, 4 hafta (12 Kasım - 9 Aralık 2026)
- Kendi çizdiğim 30 parçayla 3 körlemesine test seti
- Taslak düzlemi bana uyan parça sayısı: 2/10 → 5/10 → 9/10
- Alışkanlıktan gelen hata sayısı: 35 → 15
- 19 mekanizma denemesi, kuramla uyum çoğunlukla 0,001° içinde

## Lisans

Metinler, görseller ve modeller [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/deed.tr) ile paylaşılmıştır: kaynak göstererek kullanabilir, değiştirebilir ve paylaşabilirsiniz. Lisansın tam metni: [LICENSE](LICENSE).
