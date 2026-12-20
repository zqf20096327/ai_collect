<p align="center">
  <img src="assets/banner.svg" alt="MedRedact — de-identify clinical notes before they reach AI" width="100%" />
</p>

<p align="center">
  <a href="https://liuxiaomingskm.github.io/MedRedact/"><b>🩺 Open the live app</b></a>
  &nbsp;·&nbsp;
  <a href="#-rx--quick-start">Quick start</a>
  &nbsp;·&nbsp;
  <a href="#-lab-panel--safe-harbor-coverage">Safe Harbor coverage</a>
  &nbsp;·&nbsp;
  <a href="#-pharmacology--javascript-api">API</a>
</p>

<p align="center">
  <a href="https://github.com/liuxiaomingskm/datashield-lightweight-labs"><img src="https://img.shields.io/badge/%F0%9F%9B%A1%EF%B8%8F%20DataShield%20Lightweight%20Labs-initiative%20project-4f46e5?style=flat-square" alt="Developed under the DataShield Lightweight Labs initiative" /></a>
  <img src="https://img.shields.io/badge/HIPAA-Safe%20Harbor-0284c7?style=flat-square" alt="HIPAA Safe Harbor" />
  <img src="https://img.shields.io/badge/runs-100%25%20on--device-10b981?style=flat-square" alt="Runs on-device" />
  <img src="https://img.shields.io/badge/dependencies-0-0369a1?style=flat-square" alt="Zero dependencies" />
  <img src="https://img.shields.io/badge/tests-14%20passing-059669?style=flat-square" alt="Tests" />
  <img src="https://img.shields.io/badge/license-MIT-64748b?style=flat-square" alt="MIT" />
  <img src="https://img.shields.io/github/stars/liuxiaomingskm/MedRedact?style=flat-square&color=e11d48" alt="Stars" />
</p>

<br />

<table>
<tr>
<td>

### 📋 Chief complaint

Clinicians, researchers and health-tech teams want to use LLMs to **summarise discharge notes, draft referral letters and structure chart data**. But pasting a note into ChatGPT or Claude sends names, dates of birth, MRNs and addresses to a third party.

### 🩻 Assessment

Blacking things out isn't enough. A note full of `█████` loses who's who, the timeline breaks, and the AI's answer can't be used without manual rework.

### 💊 Plan

**MedRedact** de-identifies the note *in your browser*, against the 18 identifiers of the **HIPAA Safe Harbor** method:

- every identifier becomes a consistent tag (`[NAME_1]`, `[MRN_1]`, `[DATE_2]`)
- dates can be **shifted by one random offset**, so intervals stay clinically meaningful
- ages over 89 become `90+`, as Safe Harbor requires
- when the AI answers, one click **re-identifies** the reply

</td>
</tr>
</table>

<br />

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/screenshot-dark.png" />
    <img src="assets/screenshot-light.png" alt="MedRedact: a discharge summary on the left, the de-identified version with colour-coded placeholders on the right, and the Safe Harbor coverage checklist in the sidebar" width="94%" />
  </picture>
</p>

## 🔬 Lab panel · Safe Harbor coverage

Every Safe Harbor identifier, and how MedRedact handles it:

| # | Identifier | Status | Example → output |
|:-:|---|:-:|---|
| 1 | Names | 🟢 auto | `Patient: Eleanor Whitaker` → `Patient: [NAME_1]`, then `Ms. Whitaker` → `Ms. [NAME_1]` |
| 2 | Geography smaller than a state | 🟢 auto | `1847 Maple Grove Ave, Apt 2C` → `[ADDRESS_1]`, `Springfield, IL 62704` → `[LOCATION_1]` |
| 3 | Dates (except year), ages > 89 | 🟢 auto | `03/14/2024` → `[DATE_1]` / `2024` / `04/23/2024`, and `93-year-old` → `90+-year-old` |
| 4 | Telephone numbers | 🟢 auto | `(217) 555-0148` → `[PHONE_1]` |
| 5 | Fax numbers | 🟢 auto | `Fax: (217) 555-0199` → `Fax: [FAX_1]` |
| 6 | Email addresses | 🟢 auto | `e.whitaker@mailbox.example` → `[EMAIL_1]` |
| 7 | Social Security numbers | 🟢 auto | `123-45-6789` → `[SSN_1]` |
| 8 | Medical record numbers | 🟢 auto | `MRN: 00483172` → `MRN: [MRN_1]` |
| 9 | Health plan beneficiary numbers | 🟢 auto | `Medicare MBI: 1EG4TE5MK73` → `[PLAN_1]` |
| 10 | Account numbers | 🟢 auto | `Encounter #: 77120456` → `[ACCOUNT_1]` (cards are Luhn-checked) |
| 11 | Certificate / license numbers | 🟢 auto | `NPI: 1093817465` → `[LICENSE_1]` |
| 12 | Vehicle identifiers | 🟢 auto | `VIN 1HGCM82633A004352` → `[VEHICLE_1]` |
| 13 | Device identifiers | 🟢 auto | `Pacemaker S/N: MDT-55410982` → `[DEVICE_1]` |
| 14 | Web URLs | 🟢 auto | `https://portal.example/visits` → `[URL_1]` |
| 15 | IP addresses | 🟢 auto | `10.2.3.4` → `[IP_1]` |
| 16 | Biometric identifiers | 🟡 review | Not present as text; flagged for manual review |
| 17 | Full-face photographs | 🟡 review | Images are out of scope; flagged for manual review |
| 18 | Other unique identifiers | 🟡 assist | Add them under **Also redact** (`Riverside Clinic` → `[TERM_1]`) |

Clinical values like **BP 128/76, SpO₂ 96%, doses, versions and lab ranges stay untouched**.

## 🧬 Treatment plan · how it works

```mermaid
sequenceDiagram
    autonumber
    participant C as 🧑‍⚕️ Clinician
    participant M as 🛡️ MedRedact (your browser)
    participant A as 🤖 AI model
    C->>M: Paste discharge summary
    M->>M: Detect 18 Safe Harbor identifiers<br/>shift dates · ages >89 → 90+
    M-->>C: De-identified note + coverage checklist
    C->>A: "Summarise for the GP: [NAME_1] admitted [DATE_2]…"
    A-->>C: Draft letter mentioning [NAME_1], [DATE_2]
    C->>M: Paste the AI's reply
    M-->>C: Re-identified letter (mapping never left the tab)
```

**Three date strategies**, switchable in the toolbar:

| Mode | `Admitted 03/03/2024` becomes | Best for |
|---|---|---|
| **Placeholder** | `Admitted [DATE_2]` | Maximum privacy, fully reversible |
| **Year only** | `Admitted 2024` | Strict Safe Harbor output |
| **Shift** (random ±365 d) | `Admitted 01/16/2024` | Keeping timelines: length of stay, days post-op |

## 💉 Rx · quick start

**No install:** open **[liuxiaomingskm.github.io/MedRedact](https://liuxiaomingskm.github.io/MedRedact/)** and click **Load sample**. The sample is a synthetic patient.

**Local:**

```bash
git clone https://github.com/liuxiaomingskm/MedRedact.git
cd MedRedact
open index.html            # or: npx serve .
npm test                   # 14 engine tests, Node 18+
```

## 🧪 Pharmacology · JavaScript API

`src/medredact.js` is dependency-free and runs in the browser (`window.MedRedact`) or Node:

```js
const { redact, restore } = require('./src/medredact.js');

const note = 'Patient: Eleanor Whitaker, MRN: 00483172. Admitted 2024-03-03, discharged 2024-03-09.';

const res = redact(note, { dateMode: 'shift', shiftDays: -47 });
res.text;
// 'Patient: [NAME_1], MRN: [MRN_1]. Admitted 2024-01-16, discharged 2024-01-22.'

restore('Letter for [NAME_1]: stay 2024-01-16 → 2024-01-22.', res.mapping);
// 'Letter for Eleanor Whitaker: stay 2024-03-03 → 2024-03-09.'
```

<details>
<summary><b>Options and return value</b></summary>

<br />

| Option | Default | |
|---|---|---|
| `dateMode` | `'tag'` | `'tag'` · `'year'` · `'shift'` |
| `shiftDays` | `0` | Offset for `'shift'` (use `randomShift()`) |
| `propagateNames` | `true` | Also redact later mentions such as `Ms. Whitaker` or `Eleanor` |
| `terms` | `[]` | Extra words or phrases to redact |
| `enabled` | all on | `{ fax: false, … }` to turn detectors off |

Returns `{ text, items, mapping, counts, coverage }`. `coverage` holds 18 entries, one per Safe Harbor category, each with `found`, `active` and `manual`.

</details>

<details>
<summary><b>Project anatomy</b></summary>

<br />

```
index.html               App shell
src/medredact.js         De-identification engine (pure functions)
src/app.js               UI: coverage ring, date modes, findings, re-identify
src/styles.css           Clinical light / dark theme
src/sample.js            Synthetic sample note (fictional patient)
tests/medredact.test.js  node --test suite
assets/                  Banner and screenshots
```

</details>

## ⚠️ Contraindications

- **Not a compliance certification.** MedRedact is a pattern-based assistant for the Safe Harbor method, not an Expert Determination. A human must review the output.
- Names are found from context (`Patient:`, `Dr.`, `Mrs.` …) and then followed through the note. Unlabelled names need **Also redact**.
- English-language, US-style formats only for now.
- Your organisation's policies, and any BAA with your AI vendor, still apply.

## 📅 Follow-up · roadmap

- [x] 15 of 18 Safe Harbor categories detected automatically
- [x] Date shifting with reversible mapping
- [x] Name propagation across the note
- [ ] Export / import the mapping (encrypted) to re-identify later
- [ ] FHIR / HL7 v2 message mode
- [ ] Non-US formats (UK NHS number, EU dates, CN ID numbers)
- [ ] Browser extension for AI chat inputs

## 🤝 Consults welcome

Found a false negative? Please open an issue with a **synthetic** example. Never post real patient data. PRs that add detectors should include tests for text that **should** and **should not** match.

---

<p align="center">
  <sub>MIT © 2026 liuxiaomingskm · No server · No analytics · No PHI leaves your device</sub><br />
  <sub>⭐ Star it if it keeps patient data out of a prompt</sub>
</p>
