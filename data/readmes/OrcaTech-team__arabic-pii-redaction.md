<p align="center">
  <img src="docs/banner.png" srcset="docs/banner.png 1x, docs/banner@2x.png 2x" alt="arabic-pii-redaction by OrcaTech">
</p>

<p align="center">Remove Egyptian, Saudi and Emirati personal data before it reaches a model: 18 entity types, six redaction policies, a reversible vault, and a local OpenAI-compatible proxy</p>

<p align="center">
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-1F6FA5" alt="MIT license"></a>
  <img src="https://img.shields.io/badge/node-%3E%3D18-339933?logo=node.js&logoColor=white" alt="Node 18 or newer">
  <img src="https://img.shields.io/badge/tests-69%20passing-2ea44f" alt="69 tests passing">
  <img src="https://img.shields.io/badge/coverage-99%25%20lines-2ea44f" alt="99% line coverage">
  <img src="https://img.shields.io/badge/types-checkJs%20strict-2A6DB2" alt="checkJs strict">
  <img src="https://img.shields.io/badge/lint-eslint%20clean-2A6DB2" alt="eslint clean">
  <a href="https://github.com/OrcaTech-team/arabic-pii-redaction/stargazers"><img src="https://img.shields.io/github/stars/OrcaTech-team/arabic-pii-redaction?style=social" alt="GitHub stars"></a>
</p>

<p align="center">
  <a href="#quickstart">Quick start</a> · <a href="#types">Types</a> · <a href="#policies">Policies</a> · <a href="#benchmark">Benchmark</a> · <a href="#proxy">Proxy</a> · <a href="#cli">CLI</a> · <a href="#quality">Quality gate</a> · <a href="docs/architecture.md">Architecture</a> · <a href="docs/design-decisions.md">Design decisions</a> · <a href="docs/faq.md">FAQ</a> · <a href="README.ar.md">العربية</a>
</p>

<p align="center"><strong>Developed by the OrcaTech team</strong> · <a href="https://orcatech.online">orcatech.online</a></p>

# arabic-pii-redaction

```bash
npm install arabic-pii-redaction
npx pii scan "العميل سالم الحمادي، موبايل 01065701624"
npx pii redact "العميل سالم الحمادي، موبايل 01065701624" --policy token
```

<a id="quickstart"></a>

## Quick start

```js
import { redactText, scan, createVault } from 'arabic-pii-redaction';

const text = 'العميل سالم الحمادي، موبايل 01065701624، بريد salem@example.com';

scan(text).counts;                       // { NAME: 1, MOBILE: 1, EMAIL: 1 }
redactText(text, { policy: 'label' }).text;
// 'العميل [NAME]، موبايل [MOBILE]، بريد [EMAIL]'

const vault = createVault();
const safe = redactText(text, { policy: 'token', vault });
safe.text;                               // 'العميل [[PII_NAME_1]]، موبايل [[PII_MOBILE_1]]، بريد [[PII_EMAIL_1]]'
vault.restore(safe.text);                // the original sentence again
```

<p align="center">
  <img src="docs/scan.png" alt="pii scan listing every finding with its offsets">
</p>

`scan` reports what is in the text and where: the type, the character offsets, whether the checksum agreed, and which recognizer found it. It never prints a redacted value as if it were safe; it shows you the span so you can decide.

<a id="types"></a>

## What it finds

| type | what | how it is recognised |
| --- | --- | --- |
| `EG_NID` | Egyptian national ID | 14 digits, governorate and birth-date shape, check digit |
| `SA_ID` | Saudi national ID / Iqama | 10 digits starting 1 or 2, Luhn |
| `AE_EID` | Emirates ID | `784-YYYY-NNNNNNN-C`, Luhn |
| `PASSPORT` | Egyptian and Saudi passports | `A` + 8 digits, or a letter prefix + 7-8 digits |
| `TAX_ID` | Egyptian tax registration | `123-456-789`, or 9 digits after a tax label |
| `IBAN` | Egypt, Saudi Arabia, UAE | length per country, mod-97 |
| `CARD` | payment cards | 13-19 digits, Luhn, spaces and dashes allowed |
| `MOBILE` | Egyptian, Saudi, UAE mobiles | local, `+20`, `0020`, `00966`, `00971` forms |
| `LANDLINE` | landlines | area codes 2/3/4x-9x (EG), 11-17 (SA), 2-9 (AE) |
| `EMAIL` | email addresses | local part, domain, optional plus tag |
| `URL` | links | `http`, `https`, `www`, query string included |
| `IP` | IPv4 and IPv6 | octet range checks, `::` compression |
| `DOB` | dates of birth | `dd/mm/yyyy`, `yyyy-mm-dd`, `12 مارس 1985`, plausible year |
| `GEO` | coordinates | a latitude and longitude pair written together |
| `PLATE` | Egyptian plates | three spaced Arabic letters and up to four digits |
| `USERNAME` | social handles | `@name`, never the local part of an email |
| `NAME` | Arabic names | gazetteer of given and family names, honouring honorifics |
| `ADDRESS` | Arabic addresses | marker + place, number + place, place + postal number |

Arabic-Indic digits (`٠١٢٣`) are read as ASCII without moving any offset, so a national ID typed in Arabic numerals is still found.

<p align="center">
  <img src="docs/types.png" alt="pii types listing every entity type with a description">
</p>

`pii types` is the machine-readable version of the table above: it is what the policy config validates against, so a typo in a config file is an error instead of a rule that never fires.

<a id="policies"></a>

## Six policies, because one boolean is not enough

| policy | output | use it for |
| --- | --- | --- |
| `label` | `[EMAIL]` | logs, tickets, anything a human reads |
| `mask` | `s***@e***.com` | support transcripts where shape matters |
| `hash` | `EMAIL:f5d5dc4a` | analytics that must join rows without seeing values |
| `token` | `[[PII_EMAIL_1]]` | a model conversation that must stay coherent |
| `remove` | (nothing) | exports that should not carry the field |
| `keep` | the value | types you have decided are not personal data |

```json
{
  "default": "mask",
  "types": { "EMAIL": "hash", "NAME": "label" },
  "allow": ["URL"],
  "salt": "a team secret",
  "labels": { "EMAIL": "بريد" }
}
```

`pii redact --config pii.json` applies it. `allow` is the explicit shortcut for `keep`, and every finding carries the policy that was applied, so a scan can show what a redaction would do before it runs.

<p align="center">
  <img src="docs/redact.png" alt="the same sentence redacted under four policies">
</p>

The four policies on one sentence: `label` keeps the shape of the sentence readable, `mask` keeps enough to recognise a field, `hash` is stable across documents, `token` is reversible through the session vault.

<a id="benchmark"></a>

## Benchmark, on a labelled corpus

`fixtures/corpus.jsonl` holds 58 documents with 110 hand-labelled values. `npm run bench` scores it:

```
documents : 58 (7213 characters)
labels    : 110 · predicted: 122
overall   : precision 90.2% · recall 100.0% · f1 94.8%
           tp 110 · fp 12 · fn 0
speed     : 229.0 µs per KB
```

With `--strict` (checksum-valid identifiers only): precision 99.0%, recall 94.5%. The twelve false positives in default mode are all look-alike internal reference numbers with a bad check digit, and redacting them is the point. Full per-type numbers, the corpus rules and the throughput method are in [docs/benchmark.md](docs/benchmark.md).

<p align="center">
  <img src="docs/bench.png" alt="pii bench scoring the corpus per type">
</p>

<a id="proxy"></a>

## The proxy: redact out, restore in

```bash
OPENAI_BASE_URL=http://127.0.0.1:8787/v1 npx pii proxy --upstream https://api.openai.com/v1
```

The proxy redacts the request body with the `token` policy, forwards it, and restores the tokens in the answer. The provider never receives the value, your client still gets it back, and every request logs the counts per type (never the values). A body that is not JSON is forwarded untouched and logged instead of being dropped.

<a id="cli"></a>

## CLI

```bash
pii scan "text"                  # findings, offsets, which recognizer
pii scan --file in.txt --json    # for a script
pii redact "text" --policy mask  # one policy
pii redact "text" --config pii.json --out clean.txt
pii types                        # the entity types
pii policy --config pii.json     # the resolved policy config
pii bench --strict               # score the corpus
pii demo                         # the same sentence under four policies
pii proxy --upstream URL
```

Exit codes: `0` clean, `1` findings with `--fail-on-findings`, `2` usage or runtime error. Every command takes `--json`.

<a id="quality"></a>

## Quality gate

```bash
npm run lint        # eslint, flat config
npm run types       # tsc --checkJs, strict, on src and index
npm test            # node --test, 69 tests
npm run test:coverage  # 99% lines, 90% branches
node scripts/check-corpus.mjs  # every label points at real text
```

The tests drive a real loopback HTTP server for the proxy, spawn the real CLI for every command, and score the labelled corpus. CI runs lint, types, the corpus check and the tests on Node 18, 20 and 22, then packs the tarball, installs it in a clean directory and runs the binary from it.

## Limits

- The name recognizer is a gazetteer. An unusual transliteration or a foreign name written in Arabic is missed; that is the known gap, and it is why the recall number above is for this corpus and not for the world.
- Egypt, Saudi Arabia and the UAE are covered by checksums and phone formats. Other Arab countries fall back to the generic patterns only.
- Detection is deterministic and offline: no model runs in the detection path.
- `keep` is available and audited, not forbidden; a team can decide a type is not personal data, and the report shows the decision on every finding.
- The proxy handles JSON bodies. Streaming responses are restored per chunk, but a token split across two chunks is only restored by the streaming restorer (`createRestorer`), which the CLI does not wire up yet.

## License

MIT. See [LICENSE](LICENSE).

---

<p align="center">
  <img src="docs/mark.png" width="34" alt="OrcaTech">
</p>

<p align="center"><strong>Developed by the OrcaTech team</strong> · <a href="https://orcatech.online">orcatech.online</a> · MIT</p>

<p align="center"><a href="docs/mark-dark.svg">mark</a> · <a href="docs/mark-light.svg">mark (light)</a> · <a href="docs/icon-512.png">icon</a> · <a href="docs/social-preview.png">social preview</a></p>
