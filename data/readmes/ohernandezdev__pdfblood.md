![Red ink drips from the page in the pdfblood logo. A PDF invoice turns into Markdown with its table intact. In the benchmark, pdfblood markdown reads 364 pages in 0.21 s. pdfblood from-html prints the same invoice from HTML in 7 ms, compared with 68 ms for Chromium. One 13 MB program. No Python, no Java, no browser.](https://raw.githubusercontent.com/ohernandezdev/pdfblood/main/docs/demo.gif)

# pdfblood

**[Try it in your browser](https://pdfblood.com)**: your file never leaves the page.

[![npm version](https://img.shields.io/npm/v/pdfblood?style=for-the-badge&labelColor=1a1a1a&color=8a0303&logo=npm&logoColor=white)](https://www.npmjs.com/package/pdfblood)
[![Written in Blood](https://img.shields.io/badge/written_in-Blood-8a0303?style=for-the-badge&labelColor=1a1a1a&logo=data:image/svg%2bxml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgZmlsbD0iI2U1MzgzYiI%2BPHBhdGggZD0iTTEyIDEuNVM0LjUgMTAgNC41IDE1LjJhNy41IDcuNSAwIDAgMCAxNSAwQzE5LjUwMCAxMCAxMiAxLjUwMCAxMiAxLjUwMHoiLz48L3N2Zz4%3D)](https://github.com/anomalyco/blood)
[![1750 pages a second to Markdown](https://img.shields.io/badge/speed-1750_pages%2Fs-c1121f?style=for-the-badge&labelColor=1a1a1a)](docs/benchmark.md)
[![One 13 MB binary](https://img.shields.io/badge/binary-13_MB-c1121f?style=for-the-badge&labelColor=1a1a1a)](docs/benchmark.md#speed-memory-and-size)
[![Linux, macOS and Windows](https://img.shields.io/badge/runs_on-Linux_%7C_macOS_%7C_Windows-444?style=for-the-badge&labelColor=1a1a1a)](#limits)
[![Agent skill](https://img.shields.io/badge/AI_agents-skill_included-444?style=for-the-badge&labelColor=1a1a1a)](skills/pdfblood/SKILL.md)
[![MIT licence](https://img.shields.io/badge/licence-MIT-444?style=for-the-badge&labelColor=1a1a1a)](LICENSE)

**Read, edit and make PDFs: one small program instead of several packages.**

Tables and clean Markdown come out of a PDF. HTML goes in, and a PDF comes out, without a browser. Merge, split, turn and fill them, make them smaller, put a password on them, and take names and numbers out of them.
For people, pipelines and AI agents. Written in [Blood](https://github.com/anomalyco/blood), our own code, MIT.

<!-- numbers: top -->
- **Better.** Every table is exact on 61 % of the business pages; the best other tool that we measured gets 48 %.
- **Faster.** 364 pages to Markdown in 0.21 s, 37 times as fast as the next one. It reads a long file with up to three threads, which takes more memory; `--jobs 1` keeps it to one. Merges, splits and turns pages 2 to 4 times as fast.
- **Lighter.** One binary of 13 MB: no Python, no Java, no models. That Markdown takes 35 MB of memory; the next lightest takes 189 MB.
<!-- end -->

## Install

**With your agent.** Copy this and paste it to Claude Code, Codex, Cursor or the one you use:

```
Install pdfblood and use it whenever you work with PDFs: to read them, get tables or pictures
out, merge, split, turn or reorder pages, fill forms, make them smaller, lock them with a
password, find and take out personal data, and make PDFs from HTML.
1. Install it with the first of these that this computer has:
   npm:             npm install -g pdfblood
   pip:             pip install pdfblood
   Homebrew:        brew install ohernandezdev/tap/pdfblood
   Linux or macOS:  curl -fsSL https://github.com/ohernandezdev/pdfblood/releases/latest/download/install.sh | sh
   Windows:         irm https://github.com/ohernandezdev/pdfblood/releases/latest/download/install.ps1 | iex
2. If there is npx, add the skill: npx -y skills add ohernandezdev/pdfblood -g -y
Then check it with: pdfblood --version
```

As a plugin for Claude Code or Codex, and what to allow so that it reads without a question: [with coding agents](docs/agents.md).

**Linux and macOS:**

```sh
curl -fsSL https://github.com/ohernandezdev/pdfblood/releases/latest/download/install.sh | sh
```

**Windows**, in PowerShell:

```powershell
irm https://github.com/ohernandezdev/pdfblood/releases/latest/download/install.ps1 | iex
```

By hand, from the [releases](https://github.com/ohernandezdev/pdfblood/releases): the program for Windows is not signed yet, so a double click on it stops at "Windows protected your PC".
*More info* and *Run anyway* start it.

**Or with what you have:** `pip install pdfblood`, `brew install ohernandezdev/tap/pdfblood` or `npm install -g pdfblood`.
With Scoop: `scoop bucket add ohernandezdev https://github.com/ohernandezdev/scoop-bucket`, then `scoop install pdfblood`.
With Nix: `nix profile install github:ohernandezdev/pdfblood`.
To try it first: `uvx pdfblood read report.pdf` or `npx -y pdfblood read report.pdf`.
Tab completes commands, options and file names in bash, zsh, fish and PowerShell: `pdfblood completions SHELL` prints the script, [how to install it](docs/reference.md#completions).

## Read

![On the left, a page of a PDF: a report to the US Congress with a table of the energy that servers use, in three scenarios over five years. On the right, a terminal with the command "pdfblood markdown server-energy.pdf" and the same table as Markdown, number by number](https://raw.githubusercontent.com/ohernandezdev/pdfblood/main/docs/example.png)

| `pdfblood` ... | What it gives |
|---|---|
| `read` | Markdown within a size limit, for agents: start here. `--find WORDS` searches |
| `markdown` | headings, paragraphs, lists, tables, bold and italic, and links to the web, in reading order |
| `tables` | tables, with lines or without; `--csv`, `--json` |
| `text` | text, page by page; `--layout` keeps the places |
| `words`, `chars` | words or characters with their boxes |
| `links` | where every link, button and bookmark leads, with the text it stands on; nothing is opened |
| `inspect` | which pages are text, a scan or empty, and what needs OCR |
| `info` | encryption, page count and sizes |

Each takes a file or `-` for standard input, and all but `read` many files or a folder. Most give JSON. A damaged file is read as
far as it goes, and what is missing is said.

**A 16-page report as one CSV**

```console
$ pdfblood tables --csv warn-report.pdf > notices.csv
pdfblood: note: pages 2-16: the first table continues the last one of the page before
pdfblood: note: pages 15-16: figures with a comma in them stand in quotes: a CSV reader keeps them whole, cutting the lines at commas does not
$ head -3 notices.csv
Notice Date,Effective,Received,Company,City,No. Of,Layoff/Closure
06/22/2015,03/25/2016,07/01/2015,Maxim Integrated Product,San Jose,150,Closure Permanent
06/30/2015,08/29/2015,07/01/2015,McGraw-Hill Education,Monterey,137,Layoff Unknown at this time
```

**The lines you need from a long file, with their pages**

```console
$ pdfblood read warn-report.pdf --find 'Motorola|NetApp'
<!-- warn-report.pdf, 16 pages -->
<!-- page 3, lines with matches -->
<!-- this table seems to go on from page 1, where it begins with: -->
Fiscal Year

*Publication Note: This bi-weekly report is updated on the 10th and 25th of each month, if these dates fall on a weekend or holiday then the report is published the following working day.

| Notice Date | Effective | Received | Company | City | No. Of | Layoff/Closure |
| --- | --- | --- | --- | --- | --- | --- |
<!-- and on this page with: -->
| 08/03/2015 | 10/05/2015 | 08/04/2015 | Owens-Brockway Glass Container Inc. | Oakland | 202 | Closure Permanent |
| 08/13/2015 | 10/23/2015 | 08/13/2015 | Motorola Mobility LLC | Sunnyvale | 213 | Layoff Permanent |
<!-- page 14, lines with matches -->
<!-- the same table from page 1 seems to go on -->
<!-- and on this page with: -->
| 02/19/2016 | 04/19/2016 | 02/22/2016 | Vintage Estates | Yountville | 326 | Layoff Permanent |
| 03/01/2016 | 04/30/2016 | 03/03/2016 | NetApp, Inc. | Sunnyvale | 376 | Layoff Permanent |

<!-- next: pdfblood read warn-report.pdf --pages 3,14 -->
```

**Where the links behind the words lead**

```console
$ pdfblood links attention-paper.pdf --pages 10 | grep arXiv
10	link	web	http://arxiv.org/abs/1607.06450	arXiv:1607.06450
10	link	web	http://arxiv.org/abs/1601.06733	arXiv:1601.06733
```

## HTML to PDF

An invoice, a report or a letter from a page of HTML and CSS. No browser, nothing to keep running, nothing from the network: one command for one file.

```console
$ pdfblood from-html invoice.html -o invoice.pdf
invoice.pdf: 1 page, 9319 bytes
```

<img src="https://raw.githubusercontent.com/ohernandezdev/pdfblood/main/docs/invoice.png" alt="The PDF that comes out: an invoice on A5 with a red heading, a table with a red head and four rows, and the page number at the foot" width="380">

<details>
<summary>The page</summary>

```html
<!doctype html>
<html lang="en">
<title>Invoice 2026-017</title>
<style>
  @page { size: A5; margin: 16mm; @bottom-right { content: "Page " counter(page) " of " counter(pages); font-size: 8pt; color: #777 } }
  body { font: 10pt/1.5 sans-serif; color: #222 }
  header { display: flex; justify-content: space-between; border-bottom: 3px solid #a00; margin-bottom: 8mm }
  h1 { font-size: 20pt; margin: 0; color: #a00 }
  table { width: 100%; border-collapse: collapse }
  th, td { padding: 6px 8px; text-align: right; border-bottom: 1px solid #ddd }
  th { background: #a00; color: white } :is(th, td):first-child { text-align: left }
  .total { font-weight: bold; font-size: 12pt }
</style>
<header><h1>Invoice 2026-017</h1><p>Harbour Joinery<br>12 Quay Street, Bergen</header>
<p>For: Nora Lind, 29 December 2026
<table>
  <tr><th>Item<th>Quantity<th>Price<th>Amount
  <tr><td>Oak shelf, 120 cm<td>2<td>129.50<td>259.00
  <tr><td>Brackets, black steel<td>4<td>12.00<td>48.00
  <tr><td>Fitting, by the hour<td>3<td>65.00<td>195.00
  <tr class="total"><td>Total<td><td><td>502.00
</table>
```

</details>

And the table is whole when the PDF is read again:

```console
$ pdfblood markdown invoice.pdf
# Invoice 2026-017

Harbour Joinery

12 Quay Street, Bergen

For: Nora Lind, 29 December 2026

| Item | Quantity | Price | Amount |
| --- | --- | --- | --- |
| Oak shelf, 120 cm | 2 | 129.50 | 259.00 |
| Brackets, black steel | 4 | 12.00 | 48.00 |
| Fitting, by the hour | 3 | 65.00 | 195.00 |
| Total |  |  | 502.00 |

Page 1 of 1
```

- **CSS for print:** `@page` with page numbers, table heads that come again on each page, flex, grid, columns, your own fonts, SVG, PNG, JPEG, WebP.
- **Quick, start included:** that invoice in 7 ms (Chromium 68, WeasyPrint 280). A ledger of 9,000 rows, 265 pages, in 0.16 s and 32 MB of memory
  (Chromium 3.3 s and 2.0 GB, WeasyPrint 18 s and 965 MB). [How it was measured](docs/benchmark.md)
- **Modern CSS:** of twenty documents with gradients, shadows, filters and icons as masks, 19 print without a visible difference from Chromium. [How we looked](docs/benchmark.md#new-files)
- **For screen readers:** `--pdf-ua` writes headings, lists, tables and the words of pictures into the file, and passes veraPDF's check for PDF/UA-1. A page that
  lacks a title, a language or an `alt` is refused, and told what is missing. We have not tried it with a screen reader.
- **For archives:** `--pdf-a 3b` makes a PDF/A, the kind of PDF that many archives and public offices ask for. In our tests veraPDF passed every one. A page that cannot be one is refused, and told why.
- **Electronic invoices:** `--invoice invoice.xml` puts your invoice as XML into the PDF, for Factur-X and ZUGFeRD, also with the XRechnung profile: people read the page, programs the XML. It says when the number, the date, the tax or a total
  of the two do not agree. Your invoicing program makes the XML. pdfblood looks at some 90 of the rules for such invoices and never calls an invoice valid: let a validator have the last word. [How it works](docs/reference.md#from-html)
- **What it cannot do is said**, with exit status 6 when something is missing from the PDF.

What it does not do: scripts in the page do not run, so render React or a chart to HTML first. Rows of tables and headings are kept whole, where browsers cut them; CSS changes
that. Hindi, Bengali, Tamil and the other scripts of India are shaped, but nobody who reads them has looked at the pages yet: [tell us](https://github.com/ohernandezdev/pdfblood/issues/new?template=letters.yml) if you do.
Khmer, Burmese and some other scripts that need more than their letters in a row are not shaped yet. [What is supported](docs/reference.md#from-html)

## Edit

| `pdfblood` ... | What it makes |
|---|---|
| `merge` | one file of several, or of some of their pages |
| `split` | a file for each page, every N pages, each range or each bookmark |
| `pages` | pages in a new order, or without some |
| `rotate` | turned pages |
| `form` | a filled form, from JSON or one value at a time; `--flatten` fixes it; alone it lists the fields |
| `images` | the pictures of the pages, as files |
| `attachments` | the files inside a PDF, listed or taken out |
| `compress` | a smaller file: every page looks the same, to the pixel. `--for screen` takes detail out of photographs too |
| `encrypt`, `decrypt` | a file that opens only with a password (AES-256), and an open one again when you have it |

`-o` names the new file or folder, and the file you start from is never changed. Links, bookmarks, form fields and layers go
along, and what cannot is named.

**Two files into one, and one into its chapters**

```console
$ pdfblood merge server-energy.pdf warn-report.pdf --pages 1-2 -o both.pdf
pdfblood: note: left out: the tags for accessibility, which describe the whole document
both.pdf: 3 pages, 62761 bytes
$ pdfblood split attention-paper.pdf --bookmarks -o chapters
pdfblood: note: 67 links to pages in other parts lead nowhere now
pdfblood: note: left out: private data of programs, which can lead to other pages
chapters/attention-paper-01.pdf: page 1, 89899 bytes
chapters/attention-paper-02-05.pdf: pages 2-5, 396932 bytes, 'Introduction'
chapters/attention-paper-06.pdf: page 6, 111939 bytes, 'Why Self-Attention'
[...]
```

**A form filled from JSON**

```console
$ echo '{"City 1": "Bergen", "State 1": "ND", "RadioButton6": "Off", "RadioButton7": "Female"}' > patient.json
$ pdfblood form medicare-forms.pdf --fill patient.json -o filled.pdf
filled.pdf: 4 fields filled, 185961 bytes
```

**The pictures of a paper**

```console
$ pdfblood images attention-paper.pdf -o pictures
pictures/p003-01.png	page 3	1520x2239	500 dpi
pictures/p004-01.png	page 4	445x884	500 dpi
pictures/p004-02.png	page 4	835x1282	500 dpi
```

**A smaller file, with nothing lost**

```console
$ pdfblood compress warn-report.pdf -o small.pdf
small.pdf: 16 pages, 478619 -> 207057 bytes (-56.7 %)
  pictures: 25537 -> 24052 bytes
  content: 101756 -> 90292 bytes
  other: 351326 -> 92713 bytes
```

980 public files come to 79 % of their size, where qpdf gets to 92 %, in less than half its time. [What it does, and what `--for screen` keeps](docs/reference.md#compress)

**A file that asks for a password**

```console
$ pdfblood encrypt small.pdf -o locked.pdf
New password:
The same again:
locked.pdf: 16 pages, 211284 bytes
```

It asks on the terminal and never takes a password as an argument, which other programs could see. Nothing is sent anywhere. Without the password the file does not open, in pdfblood either: it does not guess or break any.

**From Python**, after `pip install pdfblood`

```python
import pdfblood

with pdfblood.open("warn-report.pdf") as pdf:
    table = pdf.pages[0].extract_table()
print(len(table), "rows, the first company is", table[1][3])
```

```text
37 rows, the first company is Maxim Integrated Product
```

`merge`, `split`, `fill_form`, `extract_images`, `compress`, `encrypt`, `decrypt`, `pii`, `redact` and `from_html` are there too: [Python](docs/python.md).

**From TypeScript and JavaScript**, after `npm install pdfblood`: Node.js, Bun and Deno

```ts
import { open } from 'pdfblood'

const pdf = await open('warn-report.pdf')
let words = 0
for await (const page of pdf) {
  words += (await page.extractWords()).length
}
console.log(pdf.pageCount, 'pages,', words, 'words')
```

```text
16 pages, 7240 words
```

With types, and `merge`, `fillForm`, `compress`, `encrypt`, `redact`, `fromHtml` and the rest: [Node.js](docs/node.md). In browsers and Cloudflare Workers the same import runs as WebAssembly, 4.5 MB with
gzip, bytes in and bytes out: [how](docs/node.md#in-browsers-and-on-the-edge). `encrypt` and `decrypt` do not run there.

The files of all examples are public: `python3 benchmark/files.py` downloads them, and a test compares every output on this
page with what the program prints.

## Find and remove personal data

| `pdfblood` ... | |
|---|---|
| `pii` | lists names, numbers, birth dates, addresses and the like: where each stands, why it was taken for one, and how sure that is. Values stay half hidden |
| `redact` | a new file without what you name: the text itself goes, not only its look |

```console
$ echo '<p>Patient: Jane Roe, MRN 48213377<p>Ms. Roe has a cough. Jane Roe will call.' | pdfblood from-html - -o note.pdf
[...]
$ pdfblood pii note.pdf
# place	type	value	sure	why
page 1	name	J*** R***	high	after "patient"
page 1	mrn	****3377	medium	after "mrn"
page 1	name	R***	medium	after "ms"
page 1	name	J*** R***	medium	with a common first name
$ echo 'Jane Roe' > names.txt
$ pdfblood redact note.pdf --text-file names.txt --mark label -o clean.pdf
[...]
$ pdfblood text clean.pdf
Patient: [REDACTED], MRN 48213377
Ms. [REDACTED] has a cough. [REDACTED] will call.
```

- **Give it a list when you know what has to go**, one name or number on each line. Each is found in the ways that papers write it: `Roe, Jane`, `J. Roe`, over the end of a line, in form fields, notes, links and hidden text.
  Then the new file is read again and searched. If anything of the list can still be read, nothing is written.
- **Without a list**, `--profile hipaa` and `--profile court` take what `pii` finds. These rules are made for papers of the United States in English, and they miss things. In our test with 40 made-up
  papers in English, `--profile hipaa` left 13.6 of 100 values in the file: 6.5 in papers with headings and sentences, 22.4 in papers full of codes. With `--strict`, which takes all that nothing explains, it left
  0.49 of 100, and 87 % of the harmless words stood. For papers that leave the house use a list or `--strict`; in other languages a list.
- **Look at every page before you send it.** Pictures and scans are not read, and no program knows what else tells who is meant. `pii` names pages to look at first: 27 of the 39 on which it had missed something, so a page that is not named can still hold something. Exit status 6 says that there is something to look at; 0 does not say that nothing is left.
  It does not make a file meet a law.

**In Python, Node.js and the browser** the same two are functions, such as `redact('chart.pdf', { texts: ['Jane Roe'] })`. When something may be left and a person has to look first, the call fails and nothing is written, unless you ask for a draft.
In the browser the file never leaves the device: [Node.js and browsers](docs/node.md#personal-data), [Python](docs/python.md#personal-data).

Everything happens on your computer. [What is found, what goes, and what cannot be done](docs/reference.md#redact)

## Benchmark

**Tables**, on 97 pages from real business documents. The quality test is our own:
[how it was done, and the full comparison](docs/benchmark.md).

<!-- numbers: exact-tables -->
| | pdfblood | OCRia-nano | Granite Docling | PyMuPDF4LLM | bloodparse | opendataloader | pdfplumber |
|---|---|---|---|---|---|---|---|
| Pages with every table exact | **61 %** (`tables`: **59 %**) | 48 % | 47 % | 41 % | 39 % | 37 % | 25 % (against `tables`) |
<!-- end -->

**New files**, in a test of our own as well: [what counts as right](docs/benchmark.md#new-files). The HTML documents are of common kinds, written for this test and frozen before any converter but Chromium ran, on 31 December 2026. All figures of this table are of 0.7.0.

<!-- numbers: making -->
| | pdfblood | Next best |
|---|---|---|
| Edits that came out right | **268 of 268** | 240 (qpdf) |
| Forms filled and flattened without a fault | **48 of 48** | 22 (pdf-lib) |
| Kinds of picture with the right pixels | **55 of 55** | 48 (pdfimages) |
| New HTML documents that look as in Chromium | **19 of 20** | 14 (blood-pdf) |
<!-- end -->

**Speed and memory** you can measure yourself: `python3 benchmark/run.py`. For the native programs (pdfblood, pdftotext, qpdf,
pdfimages) the start is counted; for the tools in Python, Java and JavaScript it is not.

<!-- numbers: chart -->
![Time and peak memory to turn 364 pages into Markdown: pdfblood 0.21 s and 35 MB; opendataloader 7.8 s and 715 MB; MarkItDown 15 s and 189 MB; PyMuPDF4LLM 51 s and 431 MB](https://raw.githubusercontent.com/ohernandezdev/pdfblood/main/docs/speed.svg)
<!-- end -->

<!-- numbers: speed -->
| | | 364 pages | Peak memory | On disk |
|---|---|---|---|---|
| Plain text | pdfblood | **0.12 s** | 29 MB | **13 MB** |
|  | PyMuPDF | 0.55 s | 64 MB | 263 MB |
|  | pdftotext | 0.69 s | **22 MB** | part of Poppler |
|  | pdfplumber | 13 s | 124 MB | 56 MB |
| Tables | pdfblood | **0.31 s** | **21 MB** | **13 MB** |
|  | pdfplumber | 14 s | 140 MB | 56 MB |
| Markdown with tables | pdfblood | **0.21 s** | **35 MB** | **13 MB** |
|  | opendataloader | 7.8 s | 715 MB | 25 MB and Java |
|  | MarkItDown | 15 s | 189 MB | 198 MB |
|  | PyMuPDF4LLM | 51 s | 431 MB | 257 MB |
<!-- end -->

**Editing** the same files:

<!-- numbers: edit -->
| | Merge into one | Split into pages | Turn all pages | Peak memory |
|---|---|---|---|---|
| pdfblood | **53 ms** | **138 ms** | **74 ms** | **19 MB** |
| qpdf | 255 ms | 334 ms | 324 ms | 93 MB |
| pdf-lib | 838 ms | 1.39 s | 1.02 s | 268 MB |
| pypdf | 1.05 s | 2.3 s | 1.78 s | 136 MB |
<!-- end -->

**Pictures** of the same files:

<!-- numbers: pictures -->
| | All pictures of 17 files |
|---|---|
| pdfblood | **479 ms** |
| PyMuPDF | 992 ms |
| pdfimages | 3.1 s |
<!-- end -->

<!-- numbers: conditions -->
17 public PDFs, 364 pages, one process per file, medians of 3 to 10 runs, AMD Ryzen 7 9800X3D 8-Core Processor, 2026-12-27, 2026-12-30 and 2027-01-01, pdfblood at `77fb2a79`.
<!-- end -->

[How it was measured, with versions](docs/benchmark.md#speed-memory-and-size)

## Limits

- No OCR: it names the pages that need it.
- It does not change the text or the pictures on a page, but for `redact`, which takes them out.
- `attachments`, PDF/A and electronic invoices are in the command only: the libraries for Python and Node.js do not have them yet.
- HTML to PDF: no scripts, no pages from the web, no filters; see [above](#html-to-pdf).
- In browsers and Workers it works in your thread. 100 MB of memory hold files of some 14 MB, and the first request of a Worker takes longer than the 10 ms of the free plan.
- `compress` keeps the pixels that print needs, so many scans of text get hardly smaller. `encrypt` hides what is in a file, and does not show whether somebody changed it. The cryptography has had no audit.
- What the other commands make of a locked file is open, and they say so. Files over 1 GiB are not taken.
- Forms: no XFA, and scripts are not run.
- Linux (x86-64, arm64), macOS 15 or later on Apple silicon, Windows 10 or later (x86-64, tested on 10 and 11).
- It is version 0.8.0, written in a language that is still pre-alpha.

Everything else is in the [reference](docs/reference.md), and what happens with damaged and hostile files in
[robustness](docs/robustness.md).

## Build it yourself

You need git, curl and Clang 16 or later (`sudo apt install git curl clang`, or `xcode-select --install` on macOS); on Linux
arm64 Clang 18 or later, on macOS Apple Clang 17 or later. The rest is the [Blood](https://github.com/anomalyco/blood)
compiler, which goes in `~/.blood`:

```sh
git clone https://github.com/ohernandezdev/pdfblood
cd pdfblood
curl -fsSL https://blood-lang.org/install.sh | sh -s -- --version "$(cat .blood-version)"
scripts/build.sh
./pdfblood read report.pdf
```

The build takes some seconds and writes one file, `./pdfblood`. To have the command everywhere, copy it to a folder of your
`PATH`: `mkdir -p ~/.local/bin && cp pdfblood ~/.local/bin/`.

Tests, benchmark and packaging: [development](docs/development.md).

## Contributing

A PDF that comes out wrong is the best thing you can send: [open an issue](https://github.com/ohernandezdev/pdfblood/issues/new/choose),
but never with personal data in the file. For a change, `scripts/test.sh` builds and tests in a minute or two: [how it goes](CONTRIBUTING.md).
[What is planned](https://github.com/ohernandezdev/pdfblood/issues/10), and [good first issues](https://github.com/ohernandezdev/pdfblood/labels/good%20first%20issue).

## Licence

MIT, see [LICENSE](LICENSE). The notices of the data and libraries inside the binary are in
[THIRD_PARTY.md](THIRD_PARTY.md) and `pdfblood --licenses`.
