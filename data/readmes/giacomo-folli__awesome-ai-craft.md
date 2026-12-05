# Awesome AI Craft [![Awesome](https://awesome.re/badge.svg)](https://awesome.re) <!-- omit in toc -->
 
> Software products, applications, and desktop suites created through AI-driven clean-room reimplementation, reverse engineering, and agentic workflows.
 
 
## Contents <!-- omit in toc -->
 
- [AI-Built Software Reimplementations](#ai-built-software-reimplementations)
- [Audio \& CAD Systems](#audio--cad-systems)
- [Core Engine \& Framework](#core-engine--framework)
- [Creative \& Media Suite (Adobe Alternatives)](#creative--media-suite-adobe-alternatives)
- [Game Reimplementations](#game-reimplementations)
- [Office \& Productivity Suite (Microsoft Alternatives)](#office--productivity-suite-microsoft-alternatives)
- [Parametric 3D Engineering \& Simulation](#parametric-3d-engineering--simulation)
- [Reverse Engineering \& Agent Tooling](#reverse-engineering--agent-tooling)
- [Clean-Room Methodology](#clean-room-methodology)
- [Community \& Discussions](#community--discussions)
- [Legend](#legend)
- [Other Awesome Lists](#other-awesome-lists)
- [Contributing](#contributing)
  
---
  
## AI-Built Software Reimplementations
 
*Frameworks, compilers, parsers, and engines rebuilt or ported mostly by coding agents, with humans directing the work.*
 
- [chardet 7](https://github.com/chardet/chardet) - AI-driven rewrite of the Python character encoding detector that changed its license from LGPL to MIT and then 0BSD, a case study in contested AI clean-room relicensing. `status: active` `legal-risk: medium`
- [Claude's C Compiler](https://github.com/anthropics/claudes-c-compiler) - Dependency-free C compiler in Rust written by sixteen parallel Claude agents that can build the Linux kernel, though it is not validated for production use. `status: active` `legal-risk: low`
- [claurst](https://github.com/alexcode-cc/claurst) - Clean-room Rust reimplementation of Claude Code’s behavior, produced in two phases: AI-generated behavioral specifications followed by an implementation agent that did not reference the original TypeScript. `status: unverified` `legal-risk: medium`
- [Claw Code](https://github.com/ultraworkers/claw-code) - Clean-room Python and Rust rewrite of Claude Code’s agent harness, built overnight with oh-my-codex after the March 2026 source-map leak. `status: active` `legal-risk: medium`
- [Craft Anything](https://github.com/craft-anything/craft-anything) - Agent-driven application that studies how existing software works and produces clean-room or deep-mode rebuilds. `status: active` `legal-risk: medium`
- [FastRender](https://github.com/wilsonzlin/fastrender) - Experimental browser engine written by thousands of parallel agents in Cursor's research on long-running autonomous coding. `status: active` `legal-risk: low`
- [Grit](https://github.com/gitbutlerapp/grit) - Agent-driven reimplementation of Git in Rust, built by GitButler with coding agents as a library-first Git implementation checked against Git's own test suite. `status: active` `legal-risk: low`
- [JustHTML](https://github.com/EmilStenstrom/justhtml) - Pure-Python HTML5 parser built with coding agents that passes the full html5lib test suite. `status: active` `legal-risk: low`
- [justjshtml](https://github.com/simonw/justjshtml) - JavaScript port of JustHTML, produced by a coding agent and checked against the same test suite. `status: active` `legal-risk: low`
- [Ladybird LibJS in Rust](https://github.com/LadybirdBrowser/ladybird) - Rust port of Ladybird's C++ JavaScript engine frontend, with its lexer, parser, AST, and bytecode generator rewritten in about two weeks using Claude Code and Codex. `status: active` `legal-risk: unverified`
- [open-sbsar](https://github.com/wtfmydarling/open-sbsar) - AI-assisted clean-room reimplementation of Adobe Substance 3D Engine in Rust, featuring CPU and Vulkan GPU rendering, an SBSAR writer, and open bit-level format specs obtained through black-box reverse engineering, tested on 1,388 real Substance materials. `status: active` `legal-risk: medium`
- [OpenIDEA](https://github.com/openidea/openidea) - Native IDE with a Rust core that reimplements IntelliJ IDEA’s keymap, tool windows, debugger, Git, terminal, and database-client workflow. `status: active` `legal-risk: medium`
- [pgrust](https://github.com/malisper/pgrust) - Postgres-compatible database rewritten in Rust by coding agents, now passing PostgreSQL's regression suite with a new JIT-compiled query engine; still in beta. `status: active` `legal-risk: medium`
- [vinext](https://github.com/cloudflare/vinext) - Cloudflare's reimplementation of the Next.js API surface on top of Vite, built in about a week by one engineer directing AI models. `status: active` `legal-risk: low`

## Audio & CAD Systems
 
*Specialized engineering and audio production tools.*
 
- [CadCraft](https://github.com/storytold/cadcraft) - Computer-aided design and drafting application built in Rust as an open alternative to Autodesk AutoCAD. `status: active` `legal-risk: unverified`
- [FaderFrame](https://github.com/BurningTreeC/faderframe/) - Digital audio workstation for Linux. `status: active` `legal-risk: low`
- [SoundCraft](https://github.com/storytold/soundcraft) - Digital audio workstation (DAW) and clean-room reimplementation of Avid Pro Tools and Adobe Audition in Rust for multi-track audio mixing and mastering. `status: active` `legal-risk: unverified`

## Core Engine & Framework
 
*Underlying engine architectures and agent bridges.*
 
- [ArtCraft](https://github.com/storytold/artcraft) - The core intentional crafting engine and unified UI framework that powers the entire Craft suite, with native Model Context Protocol (MCP) servers and JSON-RPC automation channels. `status: active` `legal-risk: low`
- [Craft Launcher](https://github.com/storytold/craft-launcher) - Native desktop application manager and installer built in Rust for discovering, installing, and updating the Craft suite. `status: active` `legal-risk: low`

## Creative & Media Suite (Adobe Alternatives)
 
*Pure-Rust replacements for proprietary Adobe Creative Cloud desktop applications.*
 
- [AniCraft](https://github.com/storytold/AniCraft) - 2D animation editor written from scratch in Rust as a clean-room alternative to Adobe Animate. `status: active` `legal-risk: low`
- [DesignCraft](https://github.com/storytold/designcraft) - Page design and typography desktop publisher built in pure Rust as a clean-room alternative to Adobe InDesign. `status: active` `legal-risk: low`
- [EffectCraft](https://github.com/storytold/effectcraft) - Digital visual effects, compositing, and motion graphics suite written in Rust as an open-source alternative to Adobe After Effects. `status: active` `legal-risk: low`
- [FigCraft](https://github.com/storytold/figcraft) - Clean-room interface design and prototyping tool written in Rust as an alternative to Figma. `status: active` `legal-risk: low`
- [FilmCraft](https://github.com/storytold/filmcraft) - Clean-room non-linear video editor reimplementing Adobe Premiere Pro in Rust, with multi-track timeline editing, audio waveform sync, color correction, and hardware-accelerated rendering. `status: active` `legal-risk: low`
- [LightCraft](https://github.com/storytold/lightcraft) - Non-destructive RAW photo development and cataloging tool built in Rust as a clean-room alternative to Adobe Lightroom. `status: active` `legal-risk: low`
- [MaterialCraft](https://github.com/storytold/materialcraft) - Node-based procedural material and PBR texture designer built in pure Rust as a clean-room alternative to Adobe Substance 3D Designer, featuring live 2D/3D previews and MCP integration. `status: active` `legal-risk: low`
- [PdfCraft](https://github.com/storytold/pdfcraft) - High-performance PDF reader, annotator, form filler, and page organizer replacing Adobe Acrobat Pro. `status: active` `legal-risk: low`
- [PhotoCraft](https://github.com/storytold/photocraft) - Clean-room reimplementation of Adobe Photoshop written from scratch in pure Rust, featuring multi-layer editing, PSD file parsing, non-destructive adjustment layers, and native AI agent scripting. `status: active` `legal-risk: low`
- [PhotoSplice](https://github.com/eolix/photosplice) - Desktop image editor replicating Adobe Photoshop with native PSD/PSB compatibility. `status: active` `legal-risk: unverified`
- [Sketch](https://github.com/michaelshimeles/sketch) - Native Rust infinite-canvas design and whiteboard app, clean-room reimplemented from Paper’s behavior using REA and Claude Code. `status: active` `legal-risk: unverified`
- [TextureCraft](https://github.com/storytold/texturecraft) - 3D texture painting workflow tool written in pure Rust as a clean-room alternative to Adobe Substance 3D Painter, featuring cross-seam painting, PBR material layers, and native AI agent control. `status: active` `legal-risk: low`
- [TraceDraw](https://github.com/igtoth/tracedraw) - CorelDRAW-style vector editor, also available as a browser-based app. `status: active` `legal-risk: unverified`
- [VectorCraft](https://github.com/storytold/vectorcraft) - Pure-Rust clean-room replacement for Adobe Illustrator, featuring Bézier path manipulation, SVG/AI import/export, typography layout, and boolean shape operations. `status: active` `legal-risk: low`

## Game Reimplementations
 
*Clean-room recreations, decompilations, and recompilations of commercial games, many produced with AI agents.*
 
- [A Link Between Worlds decompilation](https://github.com/7akeem0/albw-decomp-ai) - Matching decompilation of *The Legend of Zelda: A Link Between Worlds* (3DS, 2013), with coding agents reconstructing individual functions and verifying byte-identical output against the original binary; about 63.7% matched. `status: active` `legal-risk: high`
- [Brave Fencer Musashi decompilation](https://github.com/Druthulu/BFM-decomp) - Matching decompilation of Brave Fencer Musashi (PlayStation, 1998) whose rebuilt binaries are byte-identical to the originals, with its AI-assisted workflow documented in the repository. `status: active` `legal-risk: medium`
- [DX-Ball reconstruction](https://github.com/N0zoM1z0/dx-ball) - Reconstruction of DX-Ball 1.07 (Windows, 1996) by a coding agent driving REA, checked against the original x86 with differential tests and a pinned MSVC toolchain. `status: active` `legal-risk: medium`
- [Free Heroes IV](https://github.com/tallowmere/free-heroes4) - C++23 reimplementation of the *Heroes of Might and Magic IV* engine; requires the player’s own GOG game files. `status: stub` `legal-risk: medium`
- [Horizon](https://github.com/ludovic111/horizon) - Minecraft: Java Edition rewritten from scratch in Rust, checked against vanilla by 281 differential harnesses, reading your own copy's worlds and assets, with native agent control through a CLI and MCP server. `status: active` `legal-risk: medium`
- [IGI-RE](https://github.com/neonixmoddingteam/IGI-RE) - AI-assisted decompilation of Project I.G.I. (2000), rewriting all 5,376 game and engine functions in readable C with differential verification against the original executable. `status: active` `legal-risk: high`
- [Klonoa: Empire of Dreams decompilation](https://github.com/Dream-Atelier/kl-eod-decomp) - Matching decompilation of Klonoa: Empire of Dreams (GBA, 2001), in progress, with Claude Code credited in its commits. `status: active` `legal-risk: high`
- [Little Planet](https://github.com/carl0srmz/littleplanet) - Static recompilation of Sonic CD (Mega-CD, 1993) into a native PC program, built with AI assistance. `status: unverified` `legal-risk: high`
- [Ocarina Recomp](https://github.com/sostenesfreitas/ocarina-recomp) - Static recompilation of *The Legend of Zelda: Ocarina of Time* for native Windows play, built from a user-owned copy. `status: active` `legal-risk: medium`
- [OpenBattlefield2](https://github.com/Moxnatiy/OpenBattlefield2) - C++20 clean-room reimplementation of DICE’s Refractor 2 engine behind *Battlefield 2*, studied with REA and loading content from your own installed copy. `status: active` `legal-risk: medium`
- [Rook](https://github.com/AsyncFinn/rook) - Rust reimplementation of the Roblox engine, validated against Studio recordings. `status: active` `legal-risk: medium`
- [Skate 3 Rust Engine](https://github.com/SK8-ENGINE/skate-3-rust-engine) - Rust and Bevy recreation of Skate 3 built on years of community reverse-engineering research, with skating, tricks, grinds, offboard movement, and `.skate` map support. Ships no original game assets. `status: active` `legal-risk: medium`
- [Snowboard Kids 2 decompilation](https://github.com/cdlewis/snowboardkids2-decomp) - 100% matching decompilation of Snowboard Kids 2 (N64, 1999) produced by running Claude in an unattended loop, one function at a time. `status: active` `legal-risk: high`
- [Snowboard Kids decompilation](https://github.com/cdlewis/snowboardkids-decomp) - 100% matching decompilation of Snowboard Kids (N64, 1998) using the same agent-driven approach as its sequel, with several AI models. `status: active` `legal-risk: high`
- [Super Mario 64 DS decompilation](https://github.com/tangosdev/sm64ds-decomp) - Byte-matching decompilation of Super Mario 64 DS (Nintendo DS, 2004) into C and C++, built from scratch with Claude, Codex, and other models. `status: active` `legal-risk: high`
- [Super Smash Bros. Melee decompilation](https://github.com/doldecomp/melee) - Human-led decompilation of Super Smash Bros. Melee (GameCube, 2001) that finished matching all functions in 2026, with AI tools proposing candidates and some commits crediting AI co-authors. `status: active` `legal-risk: high`

## Office & Productivity Suite (Microsoft Alternatives)
 
*Pure-Rust desktop replacements for Microsoft Office desktop software.*
 
- [DeckCraft](https://github.com/storytold/deckcraft) - Native presentation software written in Rust for crafting, styling, and presenting slide decks, replacing Microsoft PowerPoint. `status: active` `legal-risk: low`
- [GridCraft](https://github.com/storytold/gridcraft) - Spreadsheet application written active scratch in Rust with formula calculation engines and XLSX import/export, replacing Microsoft Excel. `status: active` `legal-risk: low`
- [MailCraft](https://github.com/UCS-Care-Group/mailcraft) - Open-source clean-room mail, calendar, and contacts client in pure Rust for Microsoft 365, Outlook.com, and IMAP. `status: active` `legal-risk: medium`
- [MisterDiagram](https://github.com/MisterDiagram/MisterDiagram) - Clean-room, headless Rust core for Visio `.vsdx` files and ShapeSheet, with a CLI and MCP server. `status: active` `legal-risk: unverified`
- [WordCraft](https://github.com/storytold/wordcraft) - Clean-room word processor written in pure Rust supporting DOCX and ODT formats, designed as a fast native alternative to Microsoft Word. `status: active` `legal-risk: low`


## Parametric 3D Engineering & Simulation
 
*Independent clean-room engineering tools extending the Craft paradigm into mechanical CAD, finite element analysis (FEA), and multi-physics simulation.*
 
- [BIMCraft](https://github.com/tangency-labs/bimcraft) - Clean-room building-information-modeling application in pure Rust, built as an agent-native alternative to Autodesk Revit. `status: active` `legal-risk: unverified`
- [FieldCraft](https://github.com/tangency-labs/fieldcraft) - Open-source multi-physics modeler and simulation workbench written from scratch in pure Rust by Tangency Labs as a clean-room alternative to Abaqus/CAE, ANSYS, and COMSOL Multiphysics. Features automated meshing, nonlinear implicit and explicit FEA, heat transfer, lattice Boltzmann CFD, and native Model Context Protocol (MCP) and CLI interfaces. `status: active` `legal-risk: unverified`
- [solidcore](https://github.com/tangency-labs/solidcore) - Safe-Rust port of NVIDIA’s SMLib B-rep kernel that powers SolidCraft, built by parallel coding agents under a shared rulebook and since extended beyond the original design. `status: active` `legal-risk: unverified`
- [SolidCraft](https://github.com/tangency-labs/solidcraft) - Open-source, parametric 3D CAD application written in pure Rust by Tangency Labs as a clean-room alternative to Dassault Systèmes SolidWorks and Autodesk Fusion 360. Features a parametric history timeline, 2D constraint solver, multi-platform runtime, STEP/IGES/STL/3MF export, and a built-in Model Context Protocol (MCP) server. `status: active` `legal-risk: unverified`

## Reverse Engineering & Agent Tooling
 
*Bridges, MCP servers, and harnesses that let AI agents study binaries and check a rebuild against the original.*
 
- [CRAB](https://github.com/lemonadesaltbagel/crab) - MCP-powered clean-room toolkit where an observer agent studies an app as a black box and a separate implementer agent rebuilds it from a sanitized behavioral spec, with an enforced isolation boundary and audit log. `status: active` `legal-risk: medium`
- [decomp.wtf](https://github.com/i12bp8/decomp.wtf) - Command-line tool that lets Claude Code and similar agents decompile GameCube and Wii games you own, function by function; archived by its author in October 2026. `status: archived` `legal-risk: medium`
- [GhidraMCP](https://github.com/LaurieWired/GhidraMCP) - MCP server that lets an AI model drive Ghidra. `status: active` `legal-risk: low`
- [GhidrAssist](https://github.com/symgraph/GhidrAssist) - Ghidra extension that explains functions and suggests names with an LLM. `status: active` `legal-risk: low`
- [IDA Pro MCP](https://github.com/mrexodia/ida-pro-mcp) - MCP server that connects IDA Pro to language models. `status: active` `legal-risk: low`
- [REA](https://github.com/morluto/rea) - Reverse-engineering toolkit that gives coding agents tools to study apps and binaries, including APKs, native code, .NET, Electron, and web pages, with evidence cited for every finding. `status: active` `legal-risk: low`
- [Xbox Boot RE](https://github.com/bennyborn/xbox-boot-re) - Reconstruction of the original Xbox boot animation from a retail BIOS image, driven mainly by Claude Opus 5.5 in Claude Code and rebuilt as a standalone renderer, with geometry, textures, and GPU command stream verified against xemu recordings. `status: active` `legal-risk: medium`

---
 
 
## Clean-Room Methodology
 
How AI agents enable clean-room software recreation:
 
```
┌───────────────────────────┐         ┌──────────────────────────┐
│  Target Proprietary App   │         │    Public Specifications  │
│  (UI / UX / Formats)      │         │    (PSD, STEP, OOXML, SVG)│
└─────────────┬─────────────┘         └─────────────┬────────────┘
              │                                     │
              ▼                                     ▼
      ┌──────────────────────────────────────────────────┐
      │  Reverse-Engineering Bridge (e.g. morluto/rea)  │
      │  - Extracts data schemas, UI hierarchies, formats│
      │  - Traces protocols, shortcuts, and capabilities │
      └───────────────────────┬──────────────────────────┘
                              │
                              ▼ [High-level Behavioral Spec]
      ┌──────────────────────────────────────────────────┐
      │     Clean-Room Coding Agent (Claude / Codex)     │
      │  - Writes 100% fresh, original code (e.g. Rust)   │
      │  - Never incorporates original decompiled sources│
      │  - Equips native MCP / CLI / JSON-RPC interfaces │
      └───────────────────────┬──────────────────────────┘
                              │
                              ▼
      ┌──────────────────────────────────────────────────┐
      │          New Open-Source Product                 │
      │ (PhotoCraft, SolidCraft, VectorCraft, OpenPencil)│
      └──────────────────────────────────────────────────┘
```
 
1. **Specification Extraction**: The analyst uses tools like `rea`, `mitmproxy`, or public RFCs to document interface behaviors, file formats, and features.
2. **Clean-Room Barrier**: The AI coding agent is tasked with writing fresh, unencumbered code (e.g., in pure Rust or TypeScript) strictly conforming to the behavioral specification.
3. **Agent-Native Architecture**: Modern clones build native Model Context Protocol (MCP) servers and JSON control layers directly into the app so AI agents can control the software programmatically.
---
 
## Community & Discussions
 
- [Hacker News Discussions on Clean-Room AI](https://news.ycombinator.com) - Debate and analysis on whether LLM-driven clean-room implementations qualify under traditional IP laws.
- [Reddit r/ReverseEngineering](https://www.reddit.com/r/ReverseEngineering/) - Technical discussions regarding binary analysis, Ghidra, IDA Pro, and machine-assisted decompilation.
- [The Storytold ArtCraft Announcement](https://github.com/storytold) - Home of the pure-Rust ArtCraft ecosystem and creative suite.
- [Tangency Labs (SolidCraft & Fieldcraft)](https://github.com/tangency-labs) - Parametric 3D CAD modeling and multi-physics simulation in pure Rust with MCP integration.
---

## Legend
 
Every project entry ends with two tags. `unverified` means nobody has checked yet.
 
- `status`: `active` (recent commits, working), `stale` (no recent activity), `archived` (read-only or abandoned), `stub` (early-stage, little working), `unverified`.
- `legal-risk`: 
  - `low`: Independent implementation with no apparent use of protected code or assets.
  - `medium`: Compatibility or behavioral reimplementation involving proprietary software or unresolved licensing and contractual questions.
  - `high`: Evidence of reconstructed proprietary code, circumvention of technical protections, or other substantial IP concerns.
  - `unverified`: Insufficient information to make a meaningful assessment.

Entries are sorted alphabetically within each section.
 
---

## Other Awesome Lists
 
- [AI Rebuilds](https://github.com/a-barzanti/ai-rebuilds#readme) - Tracked list of software and games rebuilt by AI agents and clean-room teams, with weekly star and activity refreshes.
- [Model Context Protocol (MCP)](https://github.com/punkpeye/awesome-mcp-servers#readme) - Curated list of Model Context Protocol servers and developer bridges.
- [Open Source Alternatives](https://github.com/cloudcommunity/Cloud-Computing-Awesome-List#readme) - Open-source alternatives to commercial software.
- [Reverse Engineering](https://github.com/michalmalik/awesome-reversing#readme) - Curated list of reverse engineering resources, tools, and training materials.
---
 
## Contributing
 
Contributions welcome! Read the [contribution guidelines](CONTRIBUTING.md) first.
 
If you know of an awesome project created via reverse engineering, clean-room reimplementation, or AI-assisted cloning:
 
1. Fork this repository.
2. Create a new branch: `git checkout -b add-my-project`.
3. Add your entry under the appropriate section, in alphabetical order, using the standard format (see the [Legend](#legend) for tag values):
   `- [ProjectName](https://url) - Brief description specifying what proprietary software it was cloned or reverse-engineered from. `status: ...` `legal-risk: ...``
4. Commit your changes: `git commit -m "Add ProjectName"`.
5. Push to the branch: `git push origin add-my-project`.
6. Submit a pull request.
 
