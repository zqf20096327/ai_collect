# undoc

[![CI](https://github.com/eduardperreca/undoc/actions/workflows/ci.yml/badge.svg)](https://github.com/eduardperreca/undoc/actions/workflows/ci.yml)
[![Hex.pm](https://img.shields.io/hexpm/v/undoc.svg)](https://hex.pm/packages/undoc)

Turn PDF, Word, PowerPoint, Excel, OpenDocument, RTF, email, EPUB and HTML files into
Markdown that an LLM can read. A port of Microsoft's
[MarkItDown](https://github.com/microsoft/markitdown) in pure Elixir: no
Python, no NIFs, no external programs.

![A PDF with two columns and a table becomes Markdown, then rows of cells and chunks](https://raw.githubusercontent.com/eduardperreca/undoc/main/.github/demo.gif)

```elixir
iex> {:ok, markdown} = Undoc.convert_file("slides.pptx")
iex> IO.puts(markdown)
```

```markdown
<!-- Slide number: 3 -->
# A table to test parsing:
| ColA | ColB | ColC |
| --- | --- | --- |
| 1 | 2 | 3 |

<!-- Slide number: 4 -->
# A chart to test parsing:

### Chart: Sales

| Category | Series 1 |
| --- | --- |
| 2000 | 2000 |
| 2001 | 2001 |
```

## Install

```elixir
# mix.exs
{:undoc, "~> 0.14"}
```

It needs Elixir 1.18 or later. [Floki](https://hex.pm/packages/floki) is the
only dependency.

## Use

```elixir
Undoc.convert_file("report.pdf")           # {:ok, markdown} | {:error, %Undoc.Error{}}
Undoc.convert(binary)                      # detects the format from the content
Undoc.convert(binary, format: :csv)        # CSV looks like plain text, so say so
Undoc.convert_pages(binary)                # {:ok, ["page 1", "page 2", ...]}
Undoc.convert_file!("report.pdf")          # returns the Markdown or raises
```

For RAG, split the pages where sections and paragraphs end. Each chunk has the
headings and the pages it comes from:

```elixir
Undoc.chunks(pages)
# [%{text: "## 3.1 Results\n\n...", headings: ["Annual report", "3.1 Results"], pages: 4..5}, ...]
```

The tables as rows of cells, and what the file says of itself:

```elixir
Undoc.tables(pages)
# [%{rows: [["Item", "Price"], ["Tea", "2.50"]], headings: ["Invoice"], page: 1}, ...]

Undoc.metadata(binary)
# {:ok, %{title: "Report", author: "Ada", created_at: ~U[2024-01-31 09:30:00Z], modified_at: nil}}
```

With a function that reads pictures, from OCR or a model, images get a text and
scanned PDFs can be read:

```elixir
Undoc.convert(binary, images: fn image -> MyApp.OCR.read(image.data, image.media_type) end)
```

In a LiveView upload:

```elixir
consume_uploaded_entries(socket, :document, fn %{path: path}, _entry ->
  with {:ok, binary} <- File.read(path), do: {:ok, Undoc.convert(binary)}
end)
```

From the shell:

```sh
mix escript.install hex undoc
undoc report.docx > report.md
```

With [Arcana](https://github.com/georgeguimaraes/arcana), to ingest PDFs without
Poppler and Office files at all, with page numbers in the citations:

```elixir
config :arcana,
  pdf_parser: Undoc.Arcana,
  file_parsers: %{".docx" => Undoc.Arcana, ".pptx" => Undoc.Arcana, ".xlsx" => Undoc.Arcana}
```

With [Jido](https://github.com/agentjido/jido), to let an agent read documents part by
part, only in the directories you allow:

```elixir
use Jido.AI.Agent, name: "contract_agent", model: :fast, tools: [Undoc.Jido]

ask_sync(pid, "When does contract.pdf expire?",
  tool_context: %{allowed_file_roots: ["/srv/contracts"]}
)
```

## Guides

- [Getting started](guides/getting_started.md)
- [Uploads in Phoenix](guides/phoenix_uploads.md)
- [Documents for RAG](guides/rag.md)
- [What to expect from PDFs](guides/pdf.md)
- [Images and scans](guides/images.md)
- [Files you don't trust](guides/untrusted_files.md)

## What it reads

| Format | What you get |
| --- | --- |
| PDF | Text in reading order, columns included, with headings, paragraphs, tables and web links |
| DOCX | Headings, nested lists, tables, links, footnotes, equations as LaTeX |
| PPTX | Titles, text, tables, chart data and speaker notes, slide by slide |
| XLSX, XLS | One table per sheet, with dates as dates |
| ODT, ODS, ODP | The same as Word, Excel and PowerPoint |
| RTF | Headings, nested lists, tables, links and footnotes |
| EML, MSG | The headers, the text, and the attachments it can read |
| EPUB | Metadata and chapters |
| HTML | Everything Markdown can express, `rowspan` and `colspan` included |
| RSS, Atom | Entries with their dates and full content |
| CSV, TSV | A table. Commas, semicolons and tabs are detected |
| Jupyter | Markdown and code cells |
| ZIP | Every file inside that it can read |
| Text, JSON, XML | As they are, in UTF-8. Other charsets with the `:charset` option |

## Uploads from strangers

Documents are untrusted input, so:

- Compressed data is inflated up to `:max_size` (256 MiB by default), whatever
  size the file claims. A zip bomb returns `{:error, %Undoc.Error{reason: :too_large}}`.
- XML entities are refused, and nothing is ever fetched from the network.
- A damaged file returns an error. It doesn't raise.

`:max_size` doesn't bound time, nor all the memory. If your users can upload anything,
run conversions in a `Task` with [a timeout and a heap limit](guides/phoenix_uploads.md).

## Compared with MarkItDown

[`bench`](https://github.com/eduardperreca/undoc/tree/main/bench) has a comparison
with MarkItDown, xberg and pymupdf4llm that you can run, with what undoc got wrong.

The tests use MarkItDown's own fixtures and check for the same content. These
differences are on purpose:

- The first row of a table is its header. MarkItDown adds an empty one to Word
  tables that don't mark theirs.
- Empty spreadsheet cells are empty, not `NaN`. Empty rows and columns go away.
- Word's "Title" style is a `#` heading, and footnotes are kept.
- Powers of ten keep their exponent: `3 × 10^19`, not `3 × 1019`.
- Images keep the name they have inside the file. The bytes are left out, and
  go to the `:images` function if you give one.
- Feeds give the full content of an entry, or its summary, but not both.

Not here yet:

- **Every table in a PDF.** A PDF doesn't say where its tables are. They are
  found from the lines around the cells, or from text that lines up in three or
  more columns. The rest comes out as lines of text, and now and then a diagram
  is taken for a table.
- **Every title in a PDF.** They are told from the text by a larger font, or by
  bold and either a number ("2.1 Setup") or a paragraph right below. Other bold
  lines stay text.
- **Scanned PDFs.** There is no OCR: you get `reason: :no_text`. The `:images`
  option takes one of yours, but not yet for scans in JBIG2.
- Audio, image captions, YouTube and other URLs.

If you need those today and can ship a NIF,
[xberg](https://hex.pm/packages/xberg) covers more formats.

## License

MIT. Ported from MarkItDown, Copyright (c) Microsoft Corporation, MIT.

The tables for Chinese, Japanese and Korean fonts come from Adobe's
[mapping resources](https://github.com/adobe-type-tools/mapping-resources-pdf),
under the BSD license in `priv/LICENSE-Adobe.txt`.
