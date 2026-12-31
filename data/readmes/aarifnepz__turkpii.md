# turkpii

**Find and mask personal data in Turkish text.** Names, T.C. Kimlik numbers, phone numbers, e-mail addresses and IBANs, with checksum validation, consistent pseudonyms and a CLI.

![Demo: a Turkish message whose name, T.C. Kimlik number, phone number, e-mail and IBAN are replaced with placeholders, then a round trip through a language model that puts the real values back](https://raw.githubusercontent.com/aarifnepz/turkpii/main/docs/assets/demo.gif)

<video src="https://github.com/user-attachments/assets/5634f00a-9d40-4f3d-a71a-cc26bd075cf1" controls>
<a href="https://github.com/aarifnepz/turkpii/raw/main/docs/assets/demo.mp4">Download the demo as an MP4</a>
</video>

```python
>>> from turkpii import anonymize
>>> anonymize("Ben Ayşe Demir, TC 10000000146, tel 0532 000 00 00, IBAN TR05 0009 9000 0000 0000 0000 01")
'Ben [AD], TC [TCKN], tel [TELEFON], IBAN [IBAN]'
```

- **Zero dependencies** by default. Name detection with a Turkish NER model is an optional extra.
- **Validated, not just pattern-matched**: TCKN checksum, IBAN mod-97, real Turkish area codes. Fewer false positives on order numbers and dates.
- **Built for LLM pipelines**: consistent pseudonyms (`[AD_1]`, `[AD_2]`) and a mapping to put the original values back after the model answers.
- **Turkish-aware**: `İ/ı` casing, titles (`Sayın`, `Prof. Dr.`), honorifics (`Bey`, `Hanım`) and case suffixes (`Ahmet'in` → `[AD]'in`). Names typed without Turkish letters (`Ayse Yilmaz`) are found too.
- Typed (`py.typed`), tested, Python 3.10+.

> Türkçe açıklama için [aşağıya](#türkçe) bakın.

## Install

```bash
pip install turkpii            # regex detectors + name gazetteer, no dependencies
pip install "turkpii[ner]"     # + Turkish NER model for names (transformers, torch)
```

## What it detects

| Type | Placeholder (tr / en) | How |
|---|---|---|
| `PERSON` | `[AD]` / `[NAME]` | Turkish NER model ([`savasy/bert-base-turkish-ner-cased`](https://huggingface.co/savasy/bert-base-turkish-ner-cased)) when installed, otherwise a gazetteer of common Turkish given names plus title and honorific rules |
| `TCKN` | `[TCKN]` | 11 digits, first digit not 0, official 10th and 11th digit checksum. Also `123 456 789 50` grouping |
| `PHONE` | `[TELEFON]` / `[PHONE]` | Mobile (5xx) and landline numbers with `+90`, `0090`, `90`, `0`, `(0)` prefixes, spaces, dots, dashes and parentheses. Area code must be a real mobile prefix, province code, 850 or 800 |
| `EMAIL` | `[EPOSTA]` / `[EMAIL]` | Practical e-mail pattern, Unicode letters allowed |
| `IBAN` | `[IBAN]` | `TR` + 24 digits, any spacing, ISO 13616 mod-97 check |

![Masked: a valid T.C. Kimlik number, a name with a suffix, a name typed without Turkish letters, a phone number with +90 and brackets. Left alone: an order number that fails the checksum, a university name, the word deniz meaning sea, a phone number with no such area code](https://raw.githubusercontent.com/aarifnepz/turkpii/main/docs/assets/masked-vs-left-alone.png)

When matches overlap, the more specific type wins (IBAN > e-mail > TCKN > phone > name), so a name inside an e-mail or digits inside an IBAN are never masked twice.

## Usage

### One-off

```python
from turkpii import anonymize, detect

anonymize("Mehmet Bey 0212 000 00 00 numarasından aradı.")
# '[AD] Bey [TELEFON] numarasından aradı.'

for e in detect("Mail: ornek@example.com"):
    print(e.type, e.start, e.end, e.text)
# EMAIL 6 23 ornek@example.com
```

### Reuse an `Anonymizer`

Create one instance and reuse it. It loads the NER model once and keeps pseudonyms consistent across calls.

```python
from turkpii import Anonymizer

anon = Anonymizer(style="pseudonym", labels="en")
result = anon.anonymize("Ahmet Yılmaz called from 0532 000 00 00. Later AHMET YILMAZ wrote again.")

result.text      # '[NAME_1] called from [PHONE_1]. Later [NAME_1] wrote again.'
result.entities  # [Entity(type=PERSON, start=0, end=12, text='Ahmet Yılmaz', ...), ...]
result.mapping   # {'[NAME_1]': 'Ahmet Yılmaz', '[PHONE_1]': '0532 000 00 00'}
```

### Round trip through an LLM

```python
from turkpii import Anonymizer, deanonymize

anon = Anonymizer(style="pseudonym")
masked = anon.anonymize(user_message)

answer = call_your_llm(masked.text)          # the model never sees the real values
reply = deanonymize(answer, masked.mapping)  # put them back for the user
```

![Round trip: the user writes real values, the model sees and answers with placeholders such as AD_1, and the user reads the answer with the real values restored](https://raw.githubusercontent.com/aarifnepz/turkpii/main/docs/assets/llm-roundtrip.png)

See [`examples/llm_roundtrip.py`](https://github.com/aarifnepz/turkpii/blob/main/examples/llm_roundtrip.py) and [`examples/fastapi_app.py`](https://github.com/aarifnepz/turkpii/blob/main/examples/fastapi_app.py).

### Mask styles

Input: `Merhaba, ben Ayşe Demir. TC kimlik numaram 10000000146, telefonum 0532 000 00 00, e-postam ayse.demir@example.com ve IBAN'ım TR05 0009 9000 0000 0000 0000 01.`

| `style=` | Output |
|---|---|
| `"tag"` (default) | `ben [AD]. TC kimlik numaram [TCKN], telefonum [TELEFON], e-postam [EPOSTA] ve IBAN'ım [IBAN].` |
| `"pseudonym"` | `ben [AD_1]. ... [TCKN_1] ... [TELEFON_1] ... [EPOSTA_1] ... [IBAN_1].` |
| `"hash"` | `ben [AD_3c128603]. ... [TCKN_7473f0dc] ...` (HMAC-SHA256 with your `salt`) |
| `"redact"` | `ben **** *****. ... *********** ... **** *** ** ** ... ****.*****@*******.***` |
| `"partial"` | `ben A*** D****. ... *********46 ... **** *** ** 00 ... a*********@example.com ... TR** **** **** **** **** **00 01` |
| any callable | `style=lambda e: f"<{e.type.value}>"` |

Notes:

- `pseudonym` gives the same value the same placeholder, even in different formats (`0532 000 00 00` and `+90 532 000 0000`). Call `anon.reset()` to start numbering again.
- `hash` uses a random secret per `Anonymizer` unless you pass `salt=`. Pass a secret `salt` if you need the same hash across runs. Never use an unsalted hash for TCKNs: there are only about a billion valid ones, so they can be brute-forced.
- `partial` keeps some characters visible. It is meant for display, not for anonymization in the legal sense.

### Options

```python
Anonymizer(
    entities=["TCKN", "IBAN"],    # only these types (default: all)
    exclude=["PERSON"],           # or skip some
    style="tag",                  # tag | pseudonym | hash | redact | partial | callable
    labels="tr",                  # "tr", "en" or a dict like {"PERSON": "KISI"}
    names="auto",                 # auto | ner | gazetteer | both | off | your detector
    ner_model=None,               # any Hugging Face token-classification model id
    device=None,                  # e.g. 0 for the first GPU
    validate=True,                # False also masks numbers that fail checksums (typos)
    tckn_check="checksum",        # checksum | lenient (last digit even) | none
    phone_kinds=None,             # e.g. ["mobile"] to leave landlines alone
    allowlist=None,               # public contact details to keep, see below
    salt=None,                    # secret for style="hash"
    mask_char="*",                # for redact / partial
    detectors=[],                 # your own detectors
)
```

### Keep public contact details: allowlist

A chatbot or help desk often has to show the institution's own e-mail and phone
numbers while hiding the user's. Put them in an allowlist:

```python
from turkpii import Allowlist, Anonymizer

allow = Allowlist(
    domains=["example.edu.tr"],          # also covers bim.example.edu.tr
    emails=["destek@partner.example.com"],
    phones=["0212 000 00 00"],           # any format: +90 (212) 000-00-00 matches too
    values=["Ahmet Yılmaz"],             # anything else, e.g. a public spokesperson
)
anon = Anonymizer(allowlist=allow)
anon.anonymize("Yazın: bilgi@example.edu.tr, öğrenci: ali@mail.example.com").text
# 'Yazın: bilgi@example.edu.tr, öğrenci: [EPOSTA]'
```

A dict with the same keys works too (handy when the list comes from a database
or a JSON file): `Anonymizer(allowlist={"domains": ["example.edu.tr"]})`.

### Lenient TCKN check and phone kinds

- `tckn_check="lenient"` masks any 11-digit number that starts with 1-9 and ends
  with an even digit. Every real TCKN passes, and so do most mistyped ones, so
  use it when a missed typo is worse than an extra mask.
- `phone_kinds=["mobile"]` masks mobile numbers only, which keeps switchboard
  and office numbers readable. Kinds: `mobile`, `landline`, `special` (850/800).

### Name detection modes

| `names=` | What happens |
|---|---|
| `"auto"` (default) | NER model if `turkpii[ner]` is installed, otherwise the gazetteer |
| `"ner"` | Always the NER model (raises a clear error if it is not installed) |
| `"gazetteer"` | Rules and name lists only. Fast, no downloads, lower recall |
| `"both"` | NER and gazetteer together, for the highest recall |
| `"off"` | Do not look for names |

The NER model is downloaded from the Hugging Face Hub on first use (about 400 MB) and cached by `transformers`. Long texts are split into chunks automatically.

**Which one should I use?** When a missed name matters more than speed, install `turkpii[ner]` and use `names="both"`. The model can recognise names that are on no list, and the gazetteer adds the rules below. With the model installed, `"auto"` and `"ner"` use the model alone.

```python
anon = Anonymizer(names="both")   # needs: pip install "turkpii[ner]"
```

The gazetteer finds a capitalised word when

- it is one of about 1,700 given names used in Türkiye, with or without Turkish letters (`Ayşe`, `Ayse`)
- it follows a title (`Sayın`, `Bay`, `Bayan`, `Dr.`, `Prof. Dr.`, `Av.`, ...) or comes before an honorific (`Bey`, `Hanım`, `Hoca`)
- it comes before a common surname or any surname ending in `-oğlu` (`Tuvana Korkmaz`)
- the text says it is a name: `Ad Soyad:`, `İmza:`, `ben ...`, `adım ...`, `... adlı öğrenci`, or a line under `Saygılarımla,`

Names that are also everyday words (`Deniz`, `Can`, `Umut`, `Bahar`...) need a surname or a title next to them. Organisation names such as `Ahmet Yesevi Üniversitesi` are left alone. Names in lowercase are only found after `Ad Soyad:`. You can extend it:

```python
from turkpii import Anonymizer, GazetteerNameDetector

names = GazetteerNameDetector(extra_names=["Tuvana", "Gökova"], extra_stopwords=["Plaza"])
anon = Anonymizer(names=names)
```

### Your own detectors

Anything with an `entity_type` and a `detect(text) -> list[Entity]` method can be plugged in:

```python
import re
from turkpii import Anonymizer, Entity, EntityType

class StudentNumber:
    entity_type = EntityType.PERSON

    def detect(self, text):
        return [Entity(EntityType.PERSON, m.start(), m.end(), m.group(), source="student-no")
                for m in re.finditer(r"\b\d{2}[a-z]{3}\d{3}\b", text)]

anon = Anonymizer(detectors=[StudentNumber()])
```

You can also pass your own NER pipeline (for example one you already loaded) with `TransformersNameDetector(pipeline=my_pipeline)`.

### Validators

The checksum functions work on their own, for example for form validation:

```python
from turkpii import is_valid_tckn, is_valid_tr_iban, is_valid_iban, is_valid_tr_phone, tr_phone_kind, is_plausible_tckn

is_valid_tckn("10000000146")                        # True
is_valid_tr_iban("TR05 0009 9000 0000 0000 0000 01")  # True
is_valid_tr_phone("+90 532 000 00 00")              # True
tr_phone_kind("0212 000 00 00")                     # 'landline'
is_plausible_tckn("10000000148")                    # True (lenient check)
```

## Command line

```bash
echo "Ahmet Yılmaz, TC 10000000146" | turkpii
# [AD], TC [TCKN]

turkpii input.txt -o output.txt --style pseudonym
turkpii input.txt --only TCKN,IBAN --style partial
turkpii input.txt --names gazetteer --labels en
turkpii input.txt --json          # text + entities + mapping
turkpii input.txt --detect        # only list what was found
turkpii input.txt --allow-domain example.edu.tr --phone-kinds mobile --tckn-check lenient
```

`python -m turkpii` works too. Run `turkpii --help` for all options.

Files and piped text are read as UTF-8. Use `--encoding` for anything else.

> **Windows PowerShell 5.1** replaces letters like `ı` and `ş` with `?` before piped text reaches turkpii, so names can be missed. Pass a file instead, or run `$OutputEncoding = [System.Text.UTF8Encoding]::new($false)` first.

## Limits

- No detector is perfect. Always review the output before you rely on it for compliance (KVKK, GDPR).
- The gazetteer misses rare names that have no title, common surname or other clue next to them, and names in lowercase. It can also mask a capitalised word that is not a name. Use `names="both"` with `turkpii[ner]` for better recall.
- Phone detection covers Turkish numbers only. Short numbers like `444 0 444` and foreign numbers are not detected.
- IBAN detection covers TR IBANs. `is_valid_iban()` validates most European and Gulf IBANs if you need them in a custom detector.
- Addresses, dates of birth, licence plates and passport numbers are not detected yet. Contributions are welcome.

## Development

```bash
git clone https://github.com/aarifnepz/turkpii.git && cd turkpii
python -m venv .venv && source .venv/bin/activate
pip install -e ".[dev]"
pytest                 # unit tests + doctests
ruff check . && ruff format --check . && mypy
```

The real NER model test is skipped by default. Run it with:

```bash
pip install -e ".[ner,dev]"
TURKPII_RUN_NER=1 pytest -m ner
```

All test data is made up. Valid TCKNs and IBANs in tests are generated from the checksum rules and do not belong to anyone. Please keep it that way. See [CONTRIBUTING.md](https://github.com/aarifnepz/turkpii/blob/main/CONTRIBUTING.md).

## License

[MIT](https://github.com/aarifnepz/turkpii/blob/main/LICENSE)

---

## Türkçe

**turkpii**, Türkçe metinlerdeki kişisel verileri bulup maskeleyen bir Python paketidir: kişi adları, T.C. Kimlik numaraları, telefon numaraları, e-posta adresleri ve IBAN'lar.

### Kurulum

```bash
pip install turkpii            # bağımlılık yok: düzenli ifadeler + isim sözlüğü
pip install "turkpii[ner]"     # isimler için Türkçe NER modeli (transformers, torch)
```

### Hızlı başlangıç

```python
from turkpii import Anonymizer, anonymize, deanonymize

anonymize("Sayın Korkmaz, 0532 000 00 00 numaralı hattınız aktif edildi.")
# 'Sayın [AD], [TELEFON] numaralı hattınız aktif edildi.'

anon = Anonymizer(style="pseudonym")
sonuc = anon.anonymize("Ahmet Yılmaz'ın TC numarası 10000000146.")
sonuc.text      # "[AD_1]'ın TC numarası [TCKN_1]."
sonuc.mapping   # {'[AD_1]': 'Ahmet Yılmaz', '[TCKN_1]': '10000000146'}
deanonymize(sonuc.text, sonuc.mapping)  # orijinal metin geri gelir
```

### Neleri bulur?

- **Kişi adları**: kuruluysa Türkçe NER modeli, değilse yaygın Türkçe isimler sözlüğü ve kurallar: unvanlar (`Sayın`, `Prof. Dr.`, `Bey`, `Hanım`), yaygın soyadları (`Tuvana Korkmaz`) ve bağlam (`Ad Soyad:`, `İmza:`, `ben ...`, `adım ...`). İsim kaçırmamak hızdan önemliyse `turkpii[ner]` kurup `names="both"` kullanın. Ekler korunur: `Ahmet'in` → `[AD]'in`. Türkçe karakter kullanılmadan yazılan isimler de bulunur (`Ayse Yilmaz`).
- **T.C. Kimlik No**: 11 hane, ilk hane 0 olamaz, 10. ve 11. hane resmi algoritmayla kontrol edilir.
- **Telefon**: cep (5xx) ve sabit hat; `+90`, `0090`, `0`, parantez, boşluk, nokta ve tire biçimleri. Alan kodu gerçek bir il kodu, operatör kodu, 850 veya 800 olmalıdır.
- **E-posta** adresleri.
- **IBAN**: `TR` ile başlayan 26 karakterlik IBAN'lar, mod-97 doğrulamasıyla.

### Maskeleme biçimleri

Kurumun herkese açık e-posta ve telefonlarını maskelememek için `Allowlist(domains=["example.edu.tr"], phones=["0212 000 00 00"])` kullanın. Yazım hatalı TC numaralarını da yakalamak için `tckn_check="lenient"`, yalnızca cep telefonlarını maskelemek için `phone_kinds=["mobile"]` seçeneği vardır.

`tag` (`[AD]`), `pseudonym` (`[AD_1]`, tutarlı ve geri alınabilir), `hash` (anahtarlı HMAC), `redact` (`*****`) ve `partial` (`*********46`). `labels="en"` ile İngilizce etiketler (`[NAME]`, `[PHONE]`) kullanılabilir.

### Komut satırı

```bash
echo "Ahmet Yılmaz, TC 10000000146" | turkpii
turkpii girdi.txt -o cikti.txt --style pseudonym
```

> **Windows PowerShell 5.1**, komuta aktarılan metindeki `ı` ve `ş` gibi harfleri `?` yapar ve isimler gözden kaçabilir. Bunun yerine dosya verin ya da önce `$OutputEncoding = [System.Text.UTF8Encoding]::new($false)` komutunu çalıştırın.

### Uyarı

Bu araç KVKK uyumluluğuna yardımcı olur ama tek başına garanti vermez. Çıktıyı mutlaka kontrol edin. Testlerdeki tüm veriler uydurmadır; gerçek kişilere ait numara kullanmayın.
