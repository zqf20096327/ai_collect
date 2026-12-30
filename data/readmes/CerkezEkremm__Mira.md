# M.I.R.A.

*Machine Intelligence, Resident Assistant*

**Windows için Türkçe sesli masaüstü asistanı.** "Hey Mira" ya da çift alkışla uyanır, komutu anlar, işi yapar, sonucu
Windows'tan geri okuyup doğrular ve sesli cevap verir. Ses tanıma, sohbet modeli ve konuşma sesi kendi bilgisayarında
çalışır; ücretli API ya da hesap gerekmez.

> **Bu bir prototiptir.** Tek bir geliştirici tarafından, tek bir bilgisayarda denenerek yapıldı; hatalar ve eksikler
> olabilir. Yalnız Windows 11 içindir; Mac ve Linux'ta çalışmaz.

*A local, Turkish-speaking voice assistant for Windows. Speech recognition, chat and speech synthesis all run on your own
PC. The interface, commands and documentation are in Turkish. This is a prototype for Windows 11 only; it does not run on
macOS or Linux.*

![Mira ana ekranı](docs/ekran.png)

## Neler yapar
| Alan | Örnek sözler |
|---|---|
| Uygulama ve pencere | "Chrome'u aç", "Not Defteri'ni kapat", "masaüstünü göster" |
| Ses, ekran, güç | "sesi yüzde otuz yap", "parlaklığı artır", "bilgisayarı kilitle" |
| Müzik (YouTube Music) | "bana sakin bir şarkı aç", "sonraki şarkı", "ne çalıyor" |
| Zaman | "beş dakikalık zamanlayıcı kur", "yarın dokuzda toplantıyı hatırlat", "bu hafta neyim var" |
| Dosya ve belge | "son indirdiğim dosyayı aç", "bu belgeyi özetle", "belgelerime göre garanti ne zaman bitiyor" |
| Durum ve bakım | "bilgisayar neden yavaş", "diski ne doldurdu", "işlemci kullanımı" |
| Otomasyon | rutinler, klasör izleme, yedekleme |
| Bilgi ve sohbet | "hava nasıl", "dolar kaç lira", "uzay hakkında bir şey anlat" |

## Gereksinimler
- Windows 11 ve Python 3.11 (bu ikisiyle geliştirildi ve denendi)
- Mikrofon ve hoparlör
- [Ollama](https://ollama.com) (sohbet için; `--no-llm` ile onsuz da çalışır)
- Önerilen: 8 GB bellekli NVIDIA ekran kartı. Kart yoksa ses tanıma işlemcide çalışır ve belirgin biçimde yavaşlar.
- En az 20 GB boş alan (modeller yaklaşık 6 GB, gerisi Python paketleri ve kurulum payı)

## Kurulum
1. Bu sayfada **Code → Download ZIP** ile indir ve bir klasöre çıkar.
2. **`KUR.bat`** dosyasına çift tıkla. Python paketlerini, ses modellerini ve sohbet modelini indirip kurar. Python 3.11 ya
   da Ollama eksikse sorar ve onayınla kurar. Yarıda kalırsa yeniden çalıştırman yeterli.
3. Bitince **`MIRA.bat`** ile aç.

İndirme toplamı 10 GB'a yaklaşabilir. Windows "bilinmeyen yayıncı" uyarısı gösterebilir, çünkü dosyalar imzalı değildir.
Kurmadan önce bilgisayarının uygunluğuna bakmak için: `.\KUR.bat -Kontrol`

<details>
<summary>Elle kurulum</summary>

PowerShell'de, proje klasöründe:

```powershell
py -3.11 -m venv .venv
.\.venv\Scripts\python -m pip install torch --index-url https://download.pytorch.org/whl/cu128
.\.venv\Scripts\python -m pip install -r requirements.txt
.\.venv\Scripts\python scripts\modelleri_indir.py
ollama pull qwen3:4b-instruct-2507-q4_K_M
.\.venv\Scripts\python scripts\check_env.py
```

NVIDIA kartın yoksa ikinci satır yerine `.\.venv\Scripts\python -m pip install torch` kullan.
Son komut eksikleri listeler; hiçbir şeyi değiştirmez.

</details>

## Çalıştırma
`MIRA.bat` pencereyi, tepsi simgesini ve küreyi açar. Diğer yollar:

```powershell
.\.venv\Scripts\python main.py           # konsolda
.\.venv\Scripts\python main.py --text    # mikrofonsuz, yazarak dene
```

- Uyandırma: "Hey Mira", çift alkış ya da Ctrl+Alt+J
- Konuşurken susturma: Esc, çift alkış ya da "dur"
- Beklemeye alma: "çekilebilirsin" · Kapatma: "Mira, kendini kapat"
- Windows ile başlatma: `.\.venv\Scripts\python scripts\autostart.py ekle` (geri almak için `kaldir`)

Ayarlar uygulama içinden ya da `configs/settings.toml` dosyasından değişir.

## Güvenlik ve gizlilik
- **Onay:** Kapatma, kaldırma, silme gibi riskli işlerden önce Mira onay ister. `ui.confirm = false` bunu kapatır; yanlış
  duyulan bir söz o zaman doğrudan uygulanabilir.
- **Bilgisayarında kalanlar:** Ses, konuşma kayıtları ve hafıza `data/` klasöründe durur. Son 40 uyandırma denemesinin
  sesi `data/uyandirma/`, son 300 sözün metni `data/konusma_izi.jsonl` içindedir. Bu klasör git'e girmez; silebilirsin.
- **İnternete çıkanlar:** Hava durumu (wttr.in), döviz (Frankfurter), araştırma (Vikipedi, Google Haberler) ve müzik
  (YouTube Music) isteklerinde sorgu ilgili servise gider. Güncelleme komutları WinGet ve Windows Update'i kullanır.

## Bilinen sınırlar
- `KUR.bat` ile sıfırdan tam kurulum ve NVIDIA kartı olmayan bilgisayarlar henüz baştan sona denenmedi.
- "Hey Mira" uzaktan ya da gürültüde her zaman duyulmaz; en güvenilir yol çift alkış ve kısayoldur.
- Yalnız Türkçe anlar ve konuşur.
- Performans modu komutları Game Garaj Kontrol Merkezi içindir; diğer bilgisayarlarda Windows güç planları kullanılır.
- Ses tanıma çıktıları makine üretimidir ve hata içerebilir.

## Kod düzeni
| Yer | Görev |
|---|---|
| `main.py` | ses döngüsü: uyan → dinle → yazıya çevir → asistan |
| `assistant.py`, `handlers/` | metin → karar → araç ya da sohbet → cevap |
| `commands.py` | Türkçe komut kuralları ve araç tablosu |
| `llm.py` | Ollama ile akışlı sohbet |
| `audio/` | mikrofon, alkış, uyandırma, ses tanıma, konuşma, yankı giderme |
| `tools/` | Windows, dosya, müzik, internet ve bakım araçları |
| `ui/` | pencere ve küre |
| `benchmarks/` | doğruluk ve hız ölçüm betikleri |

## Testler
```powershell
.\.venv\Scripts\python -m pip install pytest
.\.venv\Scripts\python -m pytest tests -q
```
Testler sistemi taklit eder; ses modeli ya da mikrofon gerekmez.

## Lisans
Kod [MIT](LICENSE) lisanslıdır. Paketlerin ve modellerin lisansları ayrıdır: [LICENSES.md](LICENSES.md).
Varsayılan ses, wite-tech'in [Pocket TTS Turkish](https://huggingface.co/wite-tech/pocket-tts-turkish) modelidir (CC BY 4.0).
