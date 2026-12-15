# Awesome Bible AI & Web Development

A curated catalog of open-source Bible datasets, original-language corpora, MCP servers, RAG pipelines, web workbenches, and visualization tools for **AI developers, software engineers, and digital humanities builders**.

> **Why this repo exists:** General-purpose LLMs frequently hallucinate verse references, misparse Hebrew/Greek morphology, and conflate theological traditions. Building reliable AI Bible applications requires **deterministic, machine-readable grounding**—structured corpora, verified lexicons, syntax trees, cross-reference graphs, and Model Context Protocol (MCP) servers.

## Contents

* [Core Linguistic & Original-Language Corpora](#core-linguistic--original-language-corpora)

* [Jewish Texts, Rabbinic Literature & Historical Context](#jewish-texts-rabbinic-literature--historical-context)

* [Cross-References, Atlases & Knowledge Graphs](#cross-references-atlases--knowledge-graphs)

* [AI Agents, MCP Servers & RAG Pipelines](#ai-agents-mcp-servers--rag-pipelines)

* [Open-Source Web Apps, Engines & Developer Libraries](#open-source-web-apps-engines--developer-libraries)

* [Meta-Catalogs & Open Standards](#meta-catalogs--open-standards)

* [Architecture Patterns for AI Builders](#architecture-patterns-for-ai-builders)

* [Notable Developers & Organizations](#notable-developers--organizations)

## Core Linguistic & Original-Language Corpora

Machine-readable primary texts, morphological tagging, syntax trees, and lexicons ready for SQLite, JSON, TSV, or XML ingestion.

| Project | Focus | Formats / Stack | License | 
| ----- | ----- | ----- | ----- | 
| [openscriptures/morphhb](https://github.com/openscriptures/morphhb) | Open Scriptures Hebrew Bible (OSHB): Westminster Leningrad Codex (WLC) with lemma & morphology parsing | XML, JS | Public Domain (WLC) / CC BY 4.0 (Morphology) | 
| [eliranwong/OpenGNT](https://github.com/eliranwong/OpenGNT) | Open Greek New Testament (NA28/NA27-equivalent text, morphology, Strong's, clause & discourse data) | CSV, SQLite | CC BY-SA 4.0 | 
| [eliranwong/OpenHebrewBible](https://github.com/eliranwong/OpenHebrewBible) | Aligns BHS with WLC, ETCBC BHSA annotations, and translations (including CUV, BSB, KJV) | TSV, SQLite | CC BY-SA 4.0 | 
| [eliranwong/BHS-morphology](https://github.com/eliranwong/BHS-morphology) | BHS / ETCBC morphological dictionary dataset | Structured text / DB | CC BY-SA 4.0 | 
| [eliranwong/unabridged-BDB-Hebrew-lexicon](https://github.com/eliranwong/unabridged-BDB-Hebrew-lexicon) | Unabridged Brown-Driver-Briggs Hebrew and English Lexicon | Structured data | Open / Public Domain base | 
| [STEPBible/STEPBible-Data](https://github.com/STEPBible/STEPBible-Data) | Tyndale House Cambridge curated Hebrew/Greek lexicons, morphology, variants, and proper nouns (TIPNR) | TSV, TXT | CC BY 4.0 | 
| [Clear-Bible/macula-greek](https://github.com/Clear-Bible/macula-greek) | Nestle 1904 & SBLGNT syntax trees, morphology, UBS semantic domains, semantic roles, and participant referents | XML (LOWFAT/TEI), TSV | CC BY 4.0 | 
| [Clear-Bible/macula-hebrew](https://github.com/Clear-Bible/macula-hebrew) | WLC + OSHB morphology + Groves syntax trees + UBS SDBH word senses & semantic roles | XML (LOWFAT/Nodes), TSV | CC BY 4.0 | 
| [morphgnt/sblgnt](https://github.com/morphgnt/sblgnt) | Morphologically parsed SBL Greek New Testament | Text / Python | CC BY-SA 3.0 | 
| [unfoldingWord](https://github.com/unfoldingWord) | Open-licensed translation resources, literal/simplified texts, and alignment tools for Bible translators | USFM, JSON, TSV | CC BY-SA 4.0 | 

## Jewish Texts, Rabbinic Literature & Historical Context

Essential corpora for Second Temple, rabbinic, and intertextual grounding.

* [**Sefaria**](https://github.com/Sefaria) — Open-source digital library of Jewish texts ([Sefaria-Project](https://github.com/Sefaria/Sefaria-Project)) and its massive structured export ([Sefaria-Export](https://github.com/Sefaria/Sefaria-Export), \~26 GB of Tanakh, Talmud, Midrash, Mishnah, and rabbinic commentaries in JSON/TXT via GCS). Ideal for RAG pipelines on Second Temple and rabbinic parallels.

* [**mitkin89/Safran**](https://github.com/mitkin89/Safran) — MIT-licensed cross-platform offline library for Tanakh, Talmud, Midrash, and commentaries with German translations, BDB/Gesenius/Jastrow/Levy/LSJ dictionaries, textual apparatus (Qumran, LXX, Hexapla, Peshitta, Masorah), ANET/inscriptions index, and open Zenodo datasets (macOS, Windows, Linux).

* [**ETCBC/dss**](https://github.com/ETCBC/dss) — The CACCHT Dead Sea Scrolls dataset: transcriptions of biblical and non-biblical Qumran scrolls (e.g., 1QIsaᵃ, 1QS, 1QM, 1QHa, 1QpHab, 11Q19) with morphological parsing and linguistic annotations in **Text-Fabric** (`TF`) format for Python/Jupyter (`CC BY-NC 4.0`).

## Cross-References, Atlases & Knowledge Graphs

Structured relational datasets and interactive visualizations for graph RAG and spatial-temporal reasoning.

* [**trekhleb/bible-cross-references**](https://github.com/trekhleb/bible-cross-references) — Interactive TypeScript visualization of 344,799 Bible cross-references, mapping verse-level arcs and chapter-level connection threads. Great reference for building graph-based scripture retrieval.

* [**GeiserX/biblical-atlas**](https://github.com/GeiserX/biblical-atlas) — Source-linked biblical atlas and historical timeline covering people, places, events, and reigns.

* [**donjmilligan/flare-bible-study**](https://github.com/donjmilligan/flare-bible-study) — Interactive Bible cross-reference charts built with D3.js and SQL-backed translations.

## AI Agents, MCP Servers & RAG Pipelines

Ready-to-use Model Context Protocol (MCP) servers, agentic workspaces, and verification-first RAG architectures.

* [**ytssamuel/FHL-MCP-Server**](https://github.com/ytssamuel/FHL-MCP-Server) — FHL Bible MCP Server connecting AI agents to the Faith Hope Love (信望愛) biblical database for Chinese/multilingual scripture lookup and study workflows.

* [**eliranwong/biblemate-agentic-workspace**](https://github.com/eliranwong/biblemate-agentic-workspace) — Integrates UniqueBible/BibleMate AI databases, modular study skills, and specialized AI personas for Claude Code, Cursor, Gemini, OpenAI Codex, and Grok Build.

* [**GeiserX/biblical-atlas-mcp**](https://github.com/GeiserX/biblical-atlas-mcp) — Go-based MCP server exposing 9 read-only tools for AI agents to query source-linked biblical people, places, events, reigns, journeys, and timelines.

* [**AdbC99/ai-bible**](https://github.com/AdbC99/ai-bible) — MCP server and Dockerized OpenAI-compatible wrapper (`mcpo`) for deterministic verse lookup with local LLMs (e.g., Ollama / Open WebUI).

* [**Trevato/bible-mcp**](https://github.com/Trevato/bible-mcp) — Lightweight MCP server exposing Bible verses and chapters as LLM resources.

* [**OragantiSagar041/RAG_2_Christian_AI_Bot**](https://github.com/OragantiSagar041/RAG_2_Christian_AI_Bot) — ChromaDB + sentence-transformers scripture RAG pipeline featuring a post-generation **Verse Verification Engine** and intent routing.

* [**arvicco/nabu**](https://github.com/arvicco/nabu) — Local SQLite-backed ingestion store for ancient-text corpora (Ruby) with a 14-tool read-only **MCP server** (`bin/nabu mcp`), 15-witness parallel Bible alignment, Perseus/First1KGreek/ORACC/DDbDP/Sefaria shelves, lemma/fuzzy search, and per-passage license tracking (`MIT` code; `PD`/`CC BY`/`CC BY-SA`/`CC BY-NC-SA` corpora).

## Open-Source Web Apps, Engines & Developer Libraries

Full-stack applications, offline-first PWAs, and reusable engines to fork or study.

* [**ryderwishart/scriptureworks**](https://github.com/ryderwishart/scriptureworks) ([Web App](https://scriptureworks.app/app/)) — MIT-licensed, offline-first PWA tribute to BibleWorks (macOS, Windows, Web). Bundles 19 compiled `.spack` primary source packs: Nestle 1904, WLC, LXX, MACULA syntax trees, UBS/BDB/LSJ lexicons, 325k+ cross-references, 68k+ Church Fathers excerpts, and IIIF manuscript deep-zoom.

* [**placek/deepbible**](https://github.com/placek/deepbible) — Full-stack multilingual Bible study workspace (PureScript + Halogen frontend, PostgreSQL + PostgREST backend) supporting side-by-side pericope layout, Markdown annotations, and lexical/semantic search.

* [**smontlouis/bible-strong**](https://github.com/smontlouis/bible-strong) — TypeScript cross-platform Bible study app integrating Strong's concordance, lexicons, and multiple translations.

* [**machshev/haqor-core**](https://github.com/machshev/haqor-core) — Rust library (`haqor-core`, `haqor-morphology`) providing DB-free Hebrew morphology parsing and vendored OSHB + STEPBible TAHOT glosses.

* [**STEPBible**](https://github.com/STEPBible) — Includes `step` (C++), `BibleEngine` (TypeScript library for JS Bible apps), and `stepmobile` (React Native).

* [**ezra-bible-app/ezra-bible-app**](https://github.com/ezra-bible-app/ezra-bible-app) — Cross-platform topical Bible study app built on SWORD modules with tagging and note-taking.

* [**akribos-biblestudy/akribos**](https://github.com/akribos-biblestudy/akribos) ([akribos.de](https://akribos.de)) — Self-hosted Bible study web app (SvelteKit, TypeScript, PostgreSQL/Drizzle, Docker) with parallel translations, Strong's numbers, Greek/Hebrew lexicons, morphology, and cross-references (`AGPL-3.0`).

* [**darrenrowse.com/pages/projects**](https://darrenrowse.com/pages/projects) / [**darrenrowse-stack**](https://github.com/darrenrowse-stack) — Developer portfolio and GitHub projects exploring Bible web development.

## Meta-Catalogs & Open Standards

* [**jcuenod/awesome-bible-data**](https://github.com/jcuenod/awesome-bible-data) — The canonical index of open biblical datasets (tagged texts, syntax trees, discourse analysis, Deuterocanonical/Qumran/Early Church texts, and cross-references).

* [**Biblical Humanities Guidelines**](http://biblicalhumanities.org/guidelines/) — Community standards for open licensing (CC BY / MIT), NFC Unicode normalization, and interoperable XML/JSON formats.

## Architecture Patterns for AI Builders

1. **Deterministic Tooling First, LLM Synthesis Second**: Never ask an LLM to recall Greek/Hebrew parsing or verse text from weights. Expose `OpenGNT`, `morphhb`, `STEPBible-Data`, or `Sefaria-Export` via SQLite/DuckDB or an MCP server, then let the LLM synthesize over retrieved rows.

2. **Syntax & Semantic Role Grounding**: When building exegesis assistants, prefer `Clear-Bible/macula-greek` and `macula-hebrew` TSV/LOWFAT trees over plain verse text—they encode clause boundaries, semantic roles (Agent/Patient), and Louw-Nida/SDBH domains.

3. **Graph RAG for Intertextuality**: Combine `trekhleb/bible-cross-references` (344k+ edges) with `biblical-atlas-mcp` entity records to answer multi-hop theological, historical, and geographical queries with verifiable citations.

4. **Check Licenses Before Shipping**: Most scholarly corpora use **CC BY 4.0** or **CC BY-SA 4.0** (requiring attribution, and for SA, share-alike on derivative datasets), whereas code engines like `scriptureworks` use **MIT**. Keep raw data attribution intact in your app's `ATTRIBUTIONS.md`.

## Notable Developers & Organizations

* [**Eliran Wong (`eliranwong`)**](https://github.com/eliranwong) — Creator of OpenGNT, OpenHebrewBible, UniqueBible, and BibleMate AI.

* [**STEPBible / Tyndale House (`STEPBible`)**](https://github.com/STEPBible) — Cambridge-based open-data biblical scholarship and TypeScript/C++ engines.

* [**Clear Bible (`Clear-Bible`)**](https://github.com/Clear-Bible) — Maintainers of the MACULA Greek & Hebrew linguistic datasets.

* [**Open Scriptures (`openscriptures`)**](https://github.com/openscriptures) — Maintainers of OSHB (`morphhb`) and open Strong's dictionaries.

* [**Sefaria (`Sefaria`)**](https://github.com/Sefaria) — Open-source Jewish text infrastructure and GCS text corpus.

* [**ytssamuel (`ytssamuel`)**](https://github.com/ytssamuel/FHL-MCP-Server) — Creator of `FHL-MCP-Server` (Faith Hope Love Bible MCP Server).

* [**Oleksii Trekhleb (`trekhleb`)**](https://github.com/trekhleb) — Creator of `bible-cross-references`.

* [**GeiserX (`GeiserX`)**](https://github.com/GeiserX) — Creator of `biblical-atlas` and `biblical-atlas-mcp`.

* [**Ryder Wishart (`ryderwishart`)**](https://github.com/ryderwishart) — Creator of `scriptureworks`.

* [**James Cuénod (`jcuenod`)**](https://github.com/jcuenod) — Curator of `awesome-bible-data`.

## Contributing

Contributions are welcome! Please read [CONTRIBUTING.md](CONTRIBUTING.md) before opening a pull request.
