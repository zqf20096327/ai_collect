<div align="center">

<h1>Awesome CAD Agents</h1>

<p>
  <b>The definitive map of AI agents, funded startups, MCP servers, benchmarks, commercial EDA/CAD tools, and research<br>
  automating hardware design — Schematics (ECAD), PCB Artwork, and Mechanical CAD (MCAD).</b>
</p>

<p>
  <a href="https://awesome.re"><img src="https://awesome.re/badge.svg" alt="Awesome"></a>
  <a href="https://pando-ai-labs.github.io/awesome-cad-agent/benchmarks.html"><img src="https://img.shields.io/badge/Interactive-Leaderboards%20%7C%20Map%20%7C%20Repos-1f5694?style=flat" alt="Interactive Portal"></a>
  <a href="CONTRIBUTING.md"><img src="https://img.shields.io/badge/PRs-welcome-16794c?style=flat" alt="PRs Welcome"></a>
  <a href="https://creativecommons.org/publicdomain/zero/1.0/"><img src="https://img.shields.io/badge/License-CC0%201.0-lightgrey?style=flat" alt="CC0 1.0"></a>
</p>

<p>
  <img src="assets/logo-icon.png" alt="PANDO.AI" width="26" valign="middle">&nbsp;
  Curated by <a href="https://www.pandopcb.com"><b>PANDO.AI</b></a> — building autonomous end-to-end <b>Schematic &amp; PCB Artwork</b> agents <i>(MCAD on roadmap)</i>.
</p>

<p>
  <a href="#-cad-agent-company--market-map--funding">CAD Agent Company Map</a> ·
  <a href="#-live-benchmarks">Benchmarks</a> ·
  <a href="#-ai-agents--mcp-servers">Agents &amp; MCPs</a> ·
  <a href="#-industry-standard-commercial-cad--eda-tools">Commercial Tools</a> ·
  <a href="#-open-source-cad--eda-stack">Open-Source Stack</a> ·
  <a href="#-verification--simulation">Verification</a> ·
  <a href="#-file-formats--plumbing">Formats &amp; BOM</a> ·
  <a href="#-research-papers">Papers</a>
</p>

</div>

---

## Why This List Exists

Most "awesome CAD" lists are either static paper dumps or mechanical-only toy demos. Real hardware engineering breaks across **three tightly coupled stages**—and AI agents only become useful when they close the loop with real verification:

```mermaid
flowchart LR
    A["Spec & Requirements<br/>Features · Power · Cost"] --> B["Schematic Design (ECAD)<br/>Part Selection · Netlist · BOM"]
    A --> D["Mechanical Design (MCAD)<br/>Enclosure · Mounting · Thermal"]
    A --> F["Firmware<br/>Pinmux · Drivers · Bootloader"]
    A --> S["Software<br/>UI · Control Logic · Connectivity"]

    B --> C["PCB Artwork & Layout<br/>Placement · Routing · Stackup"]
    C <--> D
    B <-->|"Pins · Connectors · Power Budget"| F
    C <--> F
    F <-->|"Protocol · Data Model"| S

    B --> E["Automated Verification<br/>ERC · SPICE · SI/PI"]
    C --> V1["Automated Verification<br/>DRC · DFM · EMI"]
    D --> V2["Automated Verification<br/>FEM · Interference · Mass"]
    F --> V3["Automated Verification<br/>Static Analysis · HIL Tests"]
    S --> V4["Automated Verification<br/>Unit · Integration Tests · CI"]

    E & V1 & V2 & V3 & V4 --> H["Manufacturing & Release Outputs<br/>Gerber · Pick&Place · STEP · BOM · FW Image · SW Build"]
```

- **Focused strictly on physical product design**: **Schematic (ECAD) → PCB Artwork → Mechanical CAD (MCAD)**.
- **Market & Capital Intelligence**: Visualizes where **24+ funded AI hardware/CAD companies** sit across the product development lifecycle.
- **Evidence over Hype**: Live public benchmarks (`PCBBench`, `EEBench`, `CADAgentBench`), runnable MCP servers, and both commercial & open-source toolchains.

---

## 💰 CAD Agent Company — Market Map & Funding

Over **$1.3B+** has flowed into AI-native hardware design, simulation, and manufacturing startups. Notice the structural gap: almost every company attacks **only one slice** of the product development lifecycle.

<p align="center">
  <a href="https://pando-ai-labs.github.io/awesome-cad-agent/benchmarks.html#companies">
    <img src="assets/cad-agent-company-map.svg" alt="CAD Agent Company — Hardware Product Development Lifecycle Market Map" width="100%">
  </a>
</p>

> Prefer interactive filters and searchable GitHub repos? Open the **[Interactive Portal (Company Map · Leaderboards · GitHub Repos · Paper TL;DRs) →](https://pando-ai-labs.github.io/awesome-cad-agent/benchmarks.html)**

### ECAD — Schematics & PCB Artwork

| Company | Schematic | PCB Artwork | MCAD | Funding (Latest Round) | Notable Investors | Core Approach |
|---|:---:|:---:|:---:|---|---|---|
| <img src="https://www.google.com/s2/favicons?domain=flux.ai&sz=64" width="26" valign="middle">&nbsp; **[Flux.ai](https://www.flux.ai)** | ✅ | ✅ | ❌ | **~$49M** *(Series B, 2026)* | 8VC, Bain Capital Ventures, Outsiders Fund | Browser-based ECAD with AI Hardware Engineer copilot |
| <img src="https://www.google.com/s2/favicons?domain=quilter.ai&sz=64" width="26" valign="middle">&nbsp; **[Quilter](https://www.quilter.ai)** | ❌ | ✅ | ❌ | **$40M** *($25M Series B, Oct 2025)* | Index Ventures, Benchmark, Coatue, Lip-Bu Tan | Physics-driven RL for autonomous PCB layout & routing |
| <img src="https://www.google.com/s2/favicons?domain=circuitmind.io&sz=64" width="26" valign="middle">&nbsp; **[Circuit Mind](https://www.circuitmind.io)** | ✅ | ❌ | ❌ | **$33.4M** *($18.5M Series A, 2026)* | Norwest, IQT, Entrepreneurs First | AI electronics architecture, part selection & schematic generation |
| <img src="https://www.google.com/s2/favicons?domain=celus.io&sz=64" width="26" valign="middle">&nbsp; **[CELUS](https://www.celus.io)** | ✅ | ⚠️ | ❌ | **~$28.8M** *(€25M Series A)* | Earlybird, Speedinvest | AI block-based schematic & BOM automation platform |
| <img src="https://www.google.com/s2/favicons?domain=diode.computer&sz=64" width="26" valign="middle">&nbsp; **[Diode Computers](https://www.diode.computer)** | ✅ | ✅ | ❌ | **$14M+** *($11.4M Series A, Jul 2025)* | a16z, YC S24, BoxGroup | Code-driven AI PCB design & manufacturing automation |
| <img src="https://www.google.com/s2/favicons?domain=jitx.com&sz=64" width="26" valign="middle">&nbsp; **[JITX](https://www.jitx.com)** | ✅ | ✅ | ❌ | **~$12.2M** *($12M Series A)* | Sequoia Capital, YC | Software-defined electronics via programmatic PCB language |
| <img src="https://www.google.com/s2/favicons?domain=instadeep.com&sz=64" width="26" valign="middle">&nbsp; **[DeepPCB (InstaDeep)](https://deeppcb.ai)** | ❌ | ✅ | ❌ | **InstaDeep** *(BioNTech Acq.)* | BioNTech, Alpha Intelligence | Cloud RL-based automated PCB routing engine |
| <img src="https://www.google.com/s2/favicons?domain=atopile.io&sz=64" width="26" valign="middle">&nbsp; **[atopile](https://atopile.io)** | ✅ | ⚠️ | ❌ | **~$500K** *(YC)* | Y Combinator, Offline Ventures | Open-source code-first circuit design language (`.ato`) |
| <img src="https://www.google.com/s2/favicons?domain=tscircuit.com&sz=64" width="26" valign="middle">&nbsp; **[tscircuit](https://tscircuit.com)** | ✅ | ⚠️ | ❌ | **Seed** *(Undisclosed)* | Boost VC | Open-source TypeScript/React electronics & PCB toolchain |
| <img src="assets/logo-icon.png" width="26" valign="middle">&nbsp; **[PANDO.AI](https://www.pandopcb.com)** | ✅ | ✅ | 🗓️ | **Building** *(Maintainer)* | — | Autonomous end-to-end Schematic & PCB Artwork agents *(MCAD on roadmap)* |

### Mechanical CAD (MCAD) & Generative 3D

| Company | Concept | MCAD | CAE / Sim | Funding (Latest Round) | Notable Investors | Core Approach |
|---|:---:|:---:|:---:|---|---|---|
| <img src="https://www.google.com/s2/favicons?domain=ntop.com&sz=64" width="26" valign="middle">&nbsp; **[nTop (nTopology)](https://www.ntop.com)** | ❌ | ✅ | ✅ | **$135M+** *($65M Series D)* | Tiger Global, Insight Partners | Computational & implicit-geometry design for advanced manufacturing |
| <img src="https://www.google.com/s2/favicons?domain=vizcom.com&sz=64" width="26" valign="middle">&nbsp; **[Vizcom](https://www.vizcom.com)** | ✅ | ⚠️ | ❌ | **$47M+** *($27M Series B, 2025)* | Radical Ventures, Index Ventures | AI industrial design platform turning 2D sketches into 3D concepts |
| <img src="https://www.google.com/s2/favicons?domain=backflip.ai&sz=64" width="26" valign="middle">&nbsp; **[Backflip AI](https://www.backflip.ai)** | ✅ | ✅ | ❌ | **$30M** *(Series A)* | NEA, a16z, Kevin Scott, Ashish Vaswani | 3D foundation model turning text/photos into manufacturable 3D parts |
| <img src="https://www.google.com/s2/favicons?domain=getleo.ai&sz=64" width="26" valign="middle">&nbsp; **[Leo AI](https://www.getleo.ai)** | ❌ | ✅ | ❌ | **$9.7M** *(Seed, Sep 2025)* | Flint Capital, Bertrand Sicot (ex-SolidWorks CEO) | Large Mechanical Model (LMM) copilot for 3D CAD |
| <img src="https://www.google.com/s2/favicons?domain=zoo.dev&sz=64" width="26" valign="middle">&nbsp; **[Zoo (KittyCAD)](https://zoo.dev)** | ❌ | ✅ | ❌ | **~$5M+** *(Seed)* | Sequoia Capital, Embedded Ventures | Cloud CAD geometry engine, KCL language & Text-to-CAD API |
| <img src="https://www.google.com/s2/favicons?domain=adam.new&sz=64" width="26" valign="middle">&nbsp; **[Adam](https://adam.new)** | ❌ | ✅ | ❌ | **$4.1M** *(Seed, YC W25)* | TQ Ventures, 468 Capital, Guillermo Rauch | Text-to-CAD parametric 3D modeling ([CADAM](https://github.com/Adam-CAD/CADAM)) |
| <img src="https://www.google.com/s2/favicons?domain=mecagent.com&sz=64" width="26" valign="middle">&nbsp; **[MecAgent](https://www.mecagent.com)** | ❌ | ✅ | ❌ | **$3M** *(Seed)* | Kima Ventures | AI copilot embedded inside mechanical CAD workflows |

### Physics AI, CAE Simulation & Engineering Workflow Agents

| Company | Stage | Funding (Latest Round) | Notable Investors | Core Approach |
|---|---|---|---|---|
| <img src="https://www.google.com/s2/favicons?domain=physicsx.ai&sz=64" width="26" valign="middle">&nbsp; **[PhysicsX](https://www.physicsx.ai)** | CAE / Physics AI | **$400M+** *($300M Series C, 2026)* | Temasek, NVentures, Siemens, General Catalyst | Large Physics Models for aerospace, auto & hardware simulation |
| <img src="https://www.google.com/s2/favicons?domain=luminarycloud.com&sz=64" width="26" valign="middle">&nbsp; **[Luminary Cloud](https://www.luminarycloud.com)** | CAE / Physics AI | **~$187M** *($72M Series B, Sep 2025)* | N47, Sutter Hill Ventures, NVentures | Cloud-native real-time Physics AI & CFD/FEA simulation |
| <img src="https://www.google.com/s2/favicons?domain=neuralconcept.com&sz=64" width="26" valign="middle">&nbsp; **[Neural Concept](https://www.neuralconcept.com)** | CAD-Native CAE AI | **~$140M** *($100M Series C)* | Goldman Sachs Alternatives, Forestay, Alven | 3D deep learning engineering intelligence embedded in CAD/CAE |
| <img src="https://www.google.com/s2/favicons?domain=synera.io&sz=64" width="26" valign="middle">&nbsp; **[Synera](https://www.synera.io)** | Workflow Agents | **~$60M** *($40M Series B, Apr 2026)* | Revaia, UVC Partners, BMW iVentures, Spark | Agentic engineering workflow automation connecting CAD/CAE tools |
| <img src="https://www.google.com/s2/favicons?domain=monolithai.com&sz=64" width="26" valign="middle">&nbsp; **[Monolith AI](https://www.monolithai.com)** | CAE / Test AI | **$15M+** *(Series A)* | Insight Partners, Pentech | ML platform predicting physical test & product performance |

### BOM, Supply Chain & Manufacturing QA AI

| Company | Stage | Funding (Latest Round) | Notable Investors | Core Approach |
|---|---|---|---|---|
| <img src="https://www.google.com/s2/favicons?domain=lumafield.com&sz=64" width="26" valign="middle">&nbsp; **[Lumafield](https://www.lumafield.com)** | QA / Inspection | **$160M+** *($75M Series C + $50M Debt, 2025)* | IVP, Spark Capital, SVB | Accessible industrial X-ray CT + AI defect & geometry inspection |
| <img src="https://www.google.com/s2/favicons?domain=instrumental.com&sz=64" width="26" valign="middle">&nbsp; **[Instrumental](https://www.instrumental.com)** | Manufacturing AI | **$80M+** *($50M Series C + NVentures, 2026)* | BAM Elevate, Canaan, NVentures | Vision AI & production data platform for electronics/PCB defect detection |
| <img src="https://www.google.com/s2/favicons?domain=cofactr.com&sz=64" width="26" valign="middle">&nbsp; **[Cofactr](https://www.cofactr.com)** | BOM & Supply Chain | **$28.8M** *($17.2M Series A, Dec 2024)* | Bain Capital Ventures, YC | AI-powered electronics procurement, BOM risk & logistics |
| <img src="https://www.google.com/s2/favicons?domain=breadboard.com&sz=64" width="26" valign="middle">&nbsp; **[Breadboard](https://www.breadboard.com)** | BOM & Sourcing | **$5M** *(Acquired by EETech, Jul 2025)* | Founder Collective, Twelve Below | Automated electronics component sourcing & purchasing workflows |

<sub>Legend: ✅ Core focus · ⚠️ Partial / assisted · ❌ Not covered · 🗓️ On roadmap. Funding figures reflect publicly announced rounds; PRs welcome for updates.</sub>

---

## 📊 Live Benchmarks

Hardware agents must pass **three distinct physical tests**: design a valid circuit (**Schematic**), route a manufacturable board (**PCB Artwork**), and model a load-bearing part (**MCAD**).

> **Snapshot `2026-12-14`** from public leaderboards, plus GPT-Ada results added `2026-12-21` (separate vendor-reported subsection below). For sortable tables, cost-vs-accuracy views, and interactive paper TL;DR animations, open the **[Interactive Benchmark Portal →](https://pando-ai-labs.github.io/awesome-cad-agent/benchmarks.html)**

**Key Takeaway:** Frontier models now clear **89%** on pilot PCB tasks (`PCBBench`) and **84%** on physics-graded circuit tasks (`EEBench`), while FEM-constrained mechanical design (`CADAgentBench`) tops out at **75%**—showing that **tool harnesses and automated verification loops** matter as much as raw model scale.

### PCB Artwork — PCBBench
[PCBBench](https://pcbbench.org/) · 120 tasks / 10 suites (datasheet, selection, symbols, schematic, review, ECO, routing, board, debug) · Pass = clean **ERC + DRC**.

| Model | Pass % | Passed | Cost/task | Cost/solved |
|---|---:|---:|---:|---:|
| **Claude Opus 5.5** | **89.2** | 107 / 120 | $1.93 | $2.16 |
| **GPT-6 Astra** | **86.7** | 104 / 120 | — | — |
| **GPT-6.1 Sol** | **85.8** | 103 / 120 | — | — |
| Claude Sonnet 5.5 | 81.7 | 98 / 120 | $1.68 | $2.06 |
| GPT-6 Sol | 80.8 | 97 / 120 | — | — |
| GPT-5.6 Sol | 79.2 | 95 / 120 | — | — |
| GPT-6.1 Terra | 75.8 | 91 / 120 | — | — |
| GPT-6 Luna | 72.5 | 87 / 120 | — | — |
| Gemini 3.8 Flash · Antigravity High † | 70.3 | 83 / 118 † | $0.95 | $1.35 |
| DeepSeek V4.1 Flash | 65.0 | 78 / 120 | $0.07 | $0.10 |

### Circuit — EEBench
[EEBench](https://www.eebench.org/) (by atopile) · 13 physics-graded electrical engineering tasks · Score (% correct), API cost, wall-clock time.

| Model | Score % | Cost/task | Time (min) | Tokens |
|---|---:|---:|---:|---:|
| **Gemini 4 Carbon** | **83.9** | $6.11 | 49.8 | 124,587 |
| **Gemini 4 Neon** | **79.2** | $2.02 | 11.3 | 64,820 |
| **Claude Fable 5.2** | **77.3** | $8.87 | 29.5 | 139,765 |
| Claude Opus 5.5 | 75.0 | $2.37 | 13.4 | 65,077 |
| GPT-6.2 Astra | 74.6 | $2.31 | 9.3 | 21,271 |
| GPT-6.3 Astra | 73.4 | $1.99 | 4.9 | 13,575 |
| Gemini 4 Hydrogen | 69.8 | $1.92 | 9.6 | 71,280 |
| GPT-6 Astra | 69.3 | $0.83 | 1.8 | 5,967 |
| Claude Sonnet 5.5 | 67.2 | $0.83 | 7.6 | 44,780 |
| GPT-6.1 Sol | 63.6 | $0.30 | 5.3 | 17,181 |

### Mechanical — CADAgentBench
[CADAgentBench](https://cadagentbench.github.io/) · [PDF](https://arxiv.org/pdf/2612.06015) · 200 tasks: 100 *Reconstruction* (Mass + Visual match) + 100 *Design* (FEM-feasible load-bearing optimization).

| Model | Overall % | Recon % | Mass | Visual | Feasible % | Reward | Time (min) |
|---|---:|---:|---:|---:|---:|---:|---:|
| **Gemini 4 Argon** | **75.0** | 89.0 | 0.918 | 0.916 | 61.0 | 1.082 | 60.9 |
| **GPT-6.1 Sol** | **73.0** | 76.0 | 0.995 | 0.961 | 70.0 | 1.054 | 26.4 |
| **Claude Opus 5.5** | **63.0** | 65.0 | 0.980 | 0.922 | 61.0 | 0.994 | 44.1 |
| GPT-6.1 Terra | 62.0 | 62.0 | 0.930 | 0.886 | 62.0 | 0.738 | 21.6 |
| Gemini 3.8 Flash | 51.0 | 47.0 | 0.759 | 0.755 | 55.0 | 0.619 | 53.3 |
| DeepSeek V4.1 Flash | 34.0 | 20.0 | 0.211 | 0.210 | 48.0 | 0.509 | 67.8 |
| Claude Sonnet 5.5 | 26.5 | 30.0 | 0.673 | 0.689 | 23.0 | 0.322 | 38.1 |
| Qwen3.8-27B | 13.5 | 6.0 | 0.181 | 0.220 | 21.0 | 0.247 | 84.1 |
| GLM-5.3-Flash | 11.0 | 11.0 | 0.208 | 0.263 | 11.0 | 0.124 | 81.5 |
| Claude Haiku 4.5 | 0.5 | 1.0 | 0.100 | 0.139 | 0.0 | 0.000 | 22.7 |

<sub>† Partial public run (118/120). Pilot results; always verify against the live source leaderboards.</sub>

### Chip & Physical Engineering — GPT-Ada vs Astra

[OpenAI Voyager](https://openai.com/index/voyager/) (2026-12-21) introduces **GPT-Ada**, the first Voyager model — invitation-only enterprise preview, **no public price or API listing at launch**, so treat these as vendor-reported early results, not leaderboard entries. Ada beats GPT-6.3 Astra on every hardware task OpenAI charted:

OpenAI internal physical engineering eval (mean task score, 0–100):

| Task group | GPT-Ada | GPT-6.3 Astra |
|---|---:|---:|
| Circuit board layout | 45.48 | 23.57 |
| FreeCAD design | 17.74 | 13.07 |
| Equipment design | 5.49 | 3.28 |
| Fluid & structural design | 36.32 | 31.45 |
| Physics prediction | 28.21 | 19.94 |

Diode [PCB Gym](https://pcbgym.diode.computer/) — hardest layouts, placement & routing (0–100, OpenAI chart):

| Model | Score |
|---|---:|
| GPT-Ada | 62.6 |
| GPT-6.3 Astra | 33.1 |
| GPT-6.2 Astra | 30.6 |
| Claude Fable 5.2 | 24.5 |
| Gemini 4 Neon | 11.0 |

Chip design: from a written spec, Ada designed a **64-bit RV64GC out-of-order RISC-V core** (RTL via EDA tools, checked against the Spike simulator); at max reasoning, **90%** of designs met all criteria and beat the reference on every held-out workload. Passing designs averaged **5.0× the reference core's estimated throughput** (simulated IPC × estimated max clock — not measured silicon), vs **2.1×** for GPT-6.3 Astra and **1.6×** for GPT-6.2 Astra. On SemiAnalysis [GDPx](https://gdpx.semianalysis.com/) chip design (34 tasks, Persistent mode for both OpenAI models; Ada has no public price): **GPT-Ada 37.1 vs GPT-6.3 Astra 29.4** — note Claude Opus 5.6 leads this domain overall at 61.0 under a different harness.

<sub>Vendor-reported (OpenAI Voyager charts, 2026-12-21) except GDPx (SemiAnalysis official leaderboard). Effort/harness settings differ between models on some charts — check the source footnotes before quoting a gap. Equipment design is still below 6/100 for both models.</sub>

---

## 🤖 AI Agents & MCP Servers

> Browse & filter all repositories in the **[Interactive GitHub Repos Tab →](https://pando-ai-labs.github.io/awesome-cad-agent/benchmarks.html#repos)**

### Schematic & PCB MCP Servers
- <img src="https://github.com/Seeed-Studio.png?size=40" width="22" valign="middle">&nbsp; [Seeed-Studio/kicad-mcp-server](https://github.com/Seeed-Studio/kicad-mcp-server) - MCP server for KiCad 9+ to analyze schematics, inspect PCBs, trace nets, and validate designs.
- <img src="https://github.com/mixelpixx.png?size=40" width="22" valign="middle">&nbsp; [KiCAD-MCP-Server](https://github.com/mixelpixx/KiCAD-MCP-Server) - Model Context Protocol server enabling LLMs to drive KiCad schematic capture, layout, routing, and audits.

### Mechanical CAD (MCAD) MCP Servers
- <img src="https://github.com/ACs-del.png?size=40" width="16" valign="middle">&nbsp; [aicad-mcp](https://github.com/ACs-del/aicad-mcp) - MIT-licensed TypeScript MCP server, CLI, and library (npm `aicad-mcp`) generating watertight manifold STL, exact B-rep STEP, and DXF for 3D printing.
- <img src="https://github.com/contextform.png?size=40" width="22" valign="middle">&nbsp; [contextform/freecad-mcp](https://github.com/contextform/freecad-mcp) - Open-source FreeCAD MCP server with automated installer and AI copilot workbench integration.
- <img src="https://github.com/tjwnsdhfz.png?size=40" width="16" valign="middle">&nbsp; [DatumGuard](https://github.com/tjwnsdhfz/datumguard) - Local Python MCP server that reopens plate DXFs to check hole positions and diameters against design requirements.
- <img src="https://github.com/jangtrinh.png?size=40" width="22" valign="middle">&nbsp; [DESIGN:OS 3D Blender](https://github.com/jangtrinh/design-os-3d-blender) - Free MCP server and agent skill for modeling, rendering, and checking millimeter-scale mechanical parts in Blender 5.2, with STL and glTF export.
- <img src="https://github.com/neka-nat.png?size=40" width="22" valign="middle">&nbsp; [neka-nat/freecad-mcp](https://github.com/neka-nat/freecad-mcp) - Lightweight FreeCAD bridge and MCP server for parametric 3D modeling from Claude/Cursor.
- <img src="https://github.com/shinobi81.png?size=40" width="22" valign="middle">&nbsp; [fusion360-mcp-server](https://github.com/shinobi81/fusion360-mcp-server) - Autodesk Fusion MCP server exposing ~100 tools across sketching, features, bodies, and CAM.
- <img src="https://github.com/alphadl.png?size=40" width="16" valign="middle">&nbsp; [Mesh Repair MCP](https://github.com/alphadl/mesh-repair-mcp) - Local MCP server that checks hole diameters and spacing in exported STL plates against a drawing and verifies repaired meshes after export.
- <img src="https://github.com/mst-sg.png?size=40" width="22" valign="middle">&nbsp; [mst-cad-mcp](https://github.com/mst-sg/mst-cad-mcp) - MIT-licensed TypeScript MCP server (13 tools) for offline DXF/STEP inspection, STEP duplicate audit, SEMI F78 IGS catalog, STEP-to-SolidWorks feature tree, CNC DFM and 3D dedup.
- <img src="https://github.com/hedless.png?size=40" width="22" valign="middle">&nbsp; [onshape-mcp](https://github.com/hedless/onshape-mcp) - Onshape cloud CAD MCP server supporting parametric sketches, FeatureScript, assemblies, and STEP export.
- <img src="https://github.com/sergiudanstan.png?size=40" width="22" valign="middle">&nbsp; [openscad-mcp](https://github.com/sergiudanstan/openscad-mcp) - OpenSCAD MCP server for generating, previewing, and exporting code-based 3D solids.
- <img src="https://github.com/outprinted.png?size=40" width="22" valign="middle">&nbsp; [outprinted](https://github.com/outprinted/outprinted) - AGPL-3.0 local-first parametric CAD desktop app and MCP server for 3D printing (`build123d` Python, C++ printability & hardware-collision checks, local MuJoCo physics & FEA beta, phone QR caliper sheets, embedded OrcaSlicer).
- <img src="https://github.com/ratchet-design.png?size=40" width="22" valign="middle">&nbsp; [ratchet](https://github.com/ratchet-design/ratchet) - Free, open-source local MCP server that runs a CalculiX FEA check on a single STEP part and returns safety factor, stress pictures and a report.
- <img src="https://github.com/tanishqbhattad.png?size=40" width="22" valign="middle">&nbsp; [rhino-mcp](https://github.com/tanishqbhattad/rhino-mcp) - Rhino 8 MCP server with 100+ modeling tools and geometry validation.
- <img src="https://github.com/simriot.png?size=40" width="22" valign="middle">&nbsp; [sim4](https://github.com/simriot/sim4agent) - Hosted MCP server that runs finite-element stress checks on STEP parts and returns safety factor, displacement and a 3D result page (account needed, free monthly credits, beta).
- <img src="https://github.com/soheil-mp.png?size=40" width="22" valign="middle">&nbsp; [solidworks-mcp](https://github.com/soheil-mp/solidworks-mcp) - C# (.NET) MCP server controlling live SolidWorks instances via COM API for parts, assemblies, and drawings.
- <img src="https://github.com/darg-labs.png?size=40" width="22" valign="middle">&nbsp; [worldir](https://github.com/darg-labs/worldir) - MIT/Apache-2.0 Rust CLI and read-only MCP server that compiles STEP assemblies into an engineering IR and derives screw-by-screw assembly operations and robot-cell requirements.

### Open-Source Agents & Generative CAD
- <img src="https://github.com/amagine-ai.png?size=40" width="22" valign="middle">&nbsp; [Amagine3D](https://github.com/amagine-ai/Amagine3D) - Translates hardware requirements into editable 3D CAD designs.
- <img src="https://github.com/BackplaneWorks.png?size=40" width="22" valign="middle">&nbsp; [BackplaneWorks/Backplane](https://github.com/BackplaneWorks/Backplane) - Open-source (Rust, MIT) agentic hardware workspace: agents edit KiCad boards/schematics via an IPC fork plus SolidCraft/FreeCAD mechanical files, with live board/schematic/3D review and bundled [KiStack](https://github.com/BackplaneWorks/kistack) KiCad skills.
- <img src="https://github.com/Adam-CAD.png?size=40" width="22" valign="middle">&nbsp; [CADAM](https://github.com/Adam-CAD/CADAM) - Open-source text-to-CAD web application by Adam for generating parametric 3D models.
- <img src="https://github.com/ghbalf.png?size=40" width="22" valign="middle">&nbsp; [freecad-ai](https://github.com/ghbalf/freecad-ai) - AI assistant workbench embedded directly inside FreeCAD.
- <img src="https://github.com/abdumutalipabay0.png?size=40" width="22" valign="middle">&nbsp; [itwalks](https://github.com/abdumutalipabay0/itwalks) - Agent skill for 3D-printable legged robots: the agent edits one parametric Python file, then collision, assembly, strength and MuJoCo walking checks run on the result.
- <img src="https://github.com/Pan-Chera.png?size=40" width="22" valign="middle">&nbsp; [Multi-Agent CAD (MAC)](https://github.com/Pan-Chera/Multi-Agent-CAD) - Decoupled multi-agent framework for iterative text-to-CAD generation.
- <img src="https://github.com/mlightcad.png?size=40" width="22" valign="middle">&nbsp; [mlightcad/awesome-cad-agent](https://github.com/mlightcad/awesome-cad-agent) - Sister curated list focused on open-source CAD MCP servers and agent skills.

---

## 🏭 Industry-Standard Commercial CAD & EDA Tools

Real-world hardware teams overwhelmingly run on these incumbent suites. Understanding their **file formats, scripting APIs, and AI/MCP hooks** is essential for deploying hardware agents in production.

### Commercial ECAD (Schematics & PCB Artwork)

| Tool | Vendor | Industry Role | Automation / Scripting / AI Hooks |
|---|---|---|---|
| <img src="https://www.google.com/s2/favicons?domain=altium.com&sz=64" width="24" valign="middle">&nbsp; **[Altium Designer](https://www.altium.com/altium-designer)** | Altium (Renesas) | Dominant unified schematic + PCB suite for hardware startups & mid-market | DelphiScript / Altium 365 Cloud API / `.SchDoc` `.PcbDoc` |
| <img src="https://www.google.com/s2/favicons?domain=cadence.com&sz=64" width="24" valign="middle">&nbsp; **[Cadence OrCAD X](https://www.cadence.com/en_US/home/tools/pcb-design-and-analysis/orcad.html)** | Cadence | Industry-standard schematic capture (Capture CIS) & mainstream PCB design | Tcl/Tk scripting, PSpice integration, Live BOM |
| <img src="https://www.google.com/s2/favicons?domain=cadence.com&sz=64" width="24" valign="middle">&nbsp; **[Cadence Allegro X](https://www.cadence.com/en_US/home/tools/pcb-design-and-analysis/pcb-layout/allegro-pcb-designer.html)** | Cadence | High-speed, high-density enterprise PCB artwork & SI/PI signoff | SKILL API, built-in **Allegro X AI** placement & routing |
| <img src="https://www.google.com/s2/favicons?domain=eda.sw.siemens.com&sz=64" width="24" valign="middle">&nbsp; **[Siemens PADS](https://eda.sw.siemens.com/en-US/pcb/pads/)** | Siemens EDA | Widely used schematic & PCB artwork suite across Asia, industrial & SMB teams | COM / VBScript automation, PADS Professional / HyperLynx |
| <img src="https://www.google.com/s2/favicons?domain=eda.sw.siemens.com&sz=64" width="24" valign="middle">&nbsp; **[Siemens Xpedition](https://eda.sw.siemens.com/en-US/pcb/xpedition/)** | Siemens EDA | Enterprise multi-board, aerospace, defense & complex PCB systems | Automation API, built-in AI-assisted placement/routing |
| <img src="https://www.google.com/s2/favicons?domain=zuken.com&sz=64" width="24" valign="middle">&nbsp; **[Zuken CR-8000](https://www.zuken.com/en/product/cr-8000/)** | Zuken | High-density multi-board & automotive/telecom EDA platform | Design Force 3D co-design, DFM/SI automation |
| <img src="https://www.google.com/s2/favicons?domain=autodesk.com&sz=64" width="24" valign="middle">&nbsp; **[Autodesk Fusion Electronics](https://www.autodesk.com/products/fusion-360/overview)** | Autodesk | Unified ECAD (formerly EAGLE) + MCAD cloud/desktop workspace | ULP scripting, Python API, native 3D PCB ↔ MCAD sync |
| <img src="https://www.google.com/s2/favicons?domain=easyeda.com&sz=64" width="24" valign="middle">&nbsp; **[EasyEDA Pro](https://easyeda.com/)** | JLCPCB | Fast browser-based schematic & PCB suite tied directly to LCSC / JLCPCB | JSON project format, JS extension API, 1-click PCBA |

### Commercial MCAD (Mechanical Design)

| Tool | Vendor | Industry Role | Automation / Scripting / AI Hooks |
|---|---|---|---|
| <img src="https://www.google.com/s2/favicons?domain=solidworks.com&sz=64" width="24" valign="middle">&nbsp; **[SOLIDWORKS](https://www.solidworks.com/)** | Dassault Systèmes | De-facto standard 3D parametric MCAD for product & machinery design | COM API (C#/VBA/Python) + community **SolidWorks MCP** |
| <img src="https://www.google.com/s2/favicons?domain=3ds.com&sz=64" width="24" valign="middle">&nbsp; **[CATIA](https://www.3ds.com/products/catia)** | Dassault Systèmes | Aerospace, automotive & complex Class-A surfacing enterprise CAD | CAA C++, VB/Python automation, 3DEXPERIENCE |
| <img src="https://www.google.com/s2/favicons?domain=sw.siemens.com&sz=64" width="24" valign="middle">&nbsp; **[Siemens NX](https://plm.sw.siemens.com/en-US/nx/)** | Siemens | High-end integrated CAD / CAM / CAE for automotive, aerospace & precision | **NX Open** (Python / C++ / C#), Parasolid native |
| <img src="https://www.google.com/s2/favicons?domain=ptc.com&sz=64" width="24" valign="middle">&nbsp; **[PTC Creo](https://www.ptc.com/en/products/creo)** | PTC | Enterprise parametric CAD, complex assemblies & generative design | Creo Toolkit, J-Link, generative topology optimization |
| <img src="https://www.google.com/s2/favicons?domain=onshape.com&sz=64" width="24" valign="middle">&nbsp; **[PTC Onshape](https://www.onshape.com/)** | PTC | Cloud-native parametric CAD with Git-like branching & versioning | Full **REST API**, **FeatureScript**, community **Onshape MCP** |
| <img src="https://www.google.com/s2/favicons?domain=autodesk.com&sz=64" width="24" valign="middle">&nbsp; **[Autodesk Fusion / Inventor](https://www.autodesk.com/products/fusion-360/overview)** | Autodesk | Parametric mechanical CAD + CAM + ECAD for product design & machining | Rich Python/C++ API + community **Fusion MCP** |
| <img src="https://www.google.com/s2/favicons?domain=rhino3d.com&sz=64" width="24" valign="middle">&nbsp; **[Rhino 3D + Grasshopper](https://www.rhino3d.com/)** | McNeel | Freeform NURBS industrial design & algorithmic parametric modeling | RhinoCommon (Python/C#), Grasshopper + **Rhino MCP** |

---

## 🛠️ Open-Source CAD & EDA Stack

### ECAD — Schematics & Code-First PCB
- <img src="https://github.com/atopile.png?size=40" width="22" valign="middle">&nbsp; [atopile](https://github.com/atopile/atopile) - Design circuit boards with code (`.ato`) — version control, constraint validation, and package reuse.
- <img src="https://github.com/horizon-eda.png?size=40" width="22" valign="middle">&nbsp; [Horizon EDA](https://github.com/horizon-eda/horizon) - Open-source EDA suite with a clean, structured JSON pool data model.
- <img src="https://github.com/KiCad.png?size=40" width="22" valign="middle">&nbsp; [KiCad](https://www.kicad.org/) - The open-source EDA standard; human-readable S-expression files + headless `kicad-cli` make it ideal for AI agents.
- <img src="https://github.com/LibrePCB.png?size=40" width="22" valign="middle">&nbsp; [LibrePCB](https://github.com/LibrePCB/LibrePCB) - Cross-platform open-source EDA suite with self-contained, Git-friendly library management.
- <img src="https://github.com/devbisme.png?size=40" width="22" valign="middle">&nbsp; [SKiDL](https://github.com/devbisme/skidl) - Python module to describe electronic circuits programmatically and export netlists/PCBs.
- <img src="https://github.com/tscircuit.png?size=40" width="22" valign="middle">&nbsp; [tscircuit](https://github.com/tscircuit/tscircuit) - Build schematics and PCBs using TypeScript and React components.

### PCB Artwork, Auto-Routing & Manufacturing CI
- <img src="https://github.com/freerouting.png?size=40" width="22" valign="middle">&nbsp; [FreeRouting](https://github.com/freerouting/freerouting) - Open-source automatic PCB router supporting Specctra DSN/SES workflows.
- <img src="https://github.com/openscopeproject.png?size=40" width="22" valign="middle">&nbsp; [InteractiveHtmlBom](https://github.com/openscopeproject/InteractiveHtmlBom) - Generates interactive visual assembly & BOM pages for KiCad, EasyEDA, Eagle, and Allegro.
- <img src="https://github.com/INTI-CMNB.png?size=40" width="22" valign="middle">&nbsp; [KiBot](https://github.com/INTI-CMNB/KiBot) - Headless CI automation for KiCad: generates Gerbers, drills, BOMs, 3D renders, and DRC/ERC reports.
- <img src="https://github.com/curtacircuitos.png?size=40" width="22" valign="middle">&nbsp; [pcb-tools](https://github.com/curtacircuitos/pcb-tools) - Python library for parsing and rendering Gerber and Excellon manufacturing files.

### Mechanical CAD (MCAD) — Scriptable & Code-First
- <img src="https://github.com/gumyr.png?size=40" width="22" valign="middle">&nbsp; [build123d](https://github.com/gumyr/build123d) - Pythonic, context-managed B-Rep CAD library built on OpenCASCADE.
- <img src="https://github.com/CadQuery.png?size=40" width="22" valign="middle">&nbsp; [CadQuery](https://github.com/CadQuery/cadquery) - Popular Python parametric CAD scripting framework widely used as an LLM code-generation target.
- <img src="https://github.com/FreeCAD.png?size=40" width="22" valign="middle">&nbsp; [FreeCAD](https://github.com/FreeCAD/FreeCAD) - Open-source parametric 3D modeler with full Python API and headless execution mode.
- <img src="https://github.com/openscad.png?size=40" width="22" valign="middle">&nbsp; [OpenSCAD](https://github.com/openscad/openscad) - Declarative CSG solid modeler for programmers and text-to-CAD pipelines.
- <img src="https://github.com/KittyCAD.png?size=40" width="22" valign="middle">&nbsp; [Zoo Modeling App (KCL)](https://github.com/KittyCAD/modeling-app) - Open-source code-first CAD app powered by the KittyCAD Language (KCL).

---

## 🧪 Verification & Simulation (Closing the Agent Loop)

Agents without physics or rule feedback hallucinate unmanufacturable boards and broken parts.

- **[KiCad CLI (`kicad-cli`)](https://docs.kicad.org/master/en/cli/cli.html)** - Headless ERC, DRC, BOM export, Gerber/drill generation, and SVG/3D rendering for automated agent checks.
- **[LTspice](https://www.analog.com/en/resources/design-tools-and-calculators/ltspice-simulator.html)** - Industry-standard free SPICE simulator (Analog Devices) supporting batch CLI verification.
- **[ngspice](https://ngspice.sourceforge.io/)** - Open-source mixed-level/mixed-signal SPICE circuit simulator for automated electrical verification.
- **[PySpice](https://github.com/PySpice-org/PySpice)** - Python interface to ngspice/Xyce for programmatic circuit simulation inside agent loops.
- **[CalculiX](https://www.calculix.de/)** - Open-source 3D structural finite element method (FEM) solver for mechanical stress/thermal checks.
- **[Gmsh](https://gmsh.info/)** - Scriptable 3D finite element mesh generator bridging STEP geometry to FEM solvers.
- **[Ansys SIwave / HFSS / Mechanical](https://www.ansys.com/)** · **[Keysight ADS](https://www.keysight.com/)** · **[COMSOL](https://www.comsol.com/)** - Commercial gold-standard SI/PI, RF, thermal, and structural signoff solvers.

---

## 📦 File Formats & Plumbing

### File Formats an Agent Must Read & Write

| Domain | Format | Extensions | Notes |
|---|---|---|---|
| Schematic / PCB | **KiCad** | `.kicad_sch` `.kicad_pcb` `.kicad_sym` `.kicad_mod` | S-expression plain text; best format for LLM agents |
| Schematic / PCB | **Altium** | `.SchDoc` `.PcbDoc` | Industry-standard commercial EDA |
| Schematic / PCB | **OrCAD / Allegro** | `.dsn` `.brd` `.dra` | Cadence schematic & high-speed PCB layout |
| Schematic / PCB | **PADS** | `.sch` `.pcb` `.asc` | Siemens PADS (ASCII `.asc` useful for parsing) |
| Schematic / PCB | **Eagle** | `.sch` `.brd` | XML-based (Autodesk Fusion Electronics) |
| Circuit netlist | **SPICE** | `.cir` `.sp` `.spice` `.asc` | Analog / mixed-signal simulation input |
| PCB fabrication | **Gerber (RS-274X)** | `.gbr` `.gtl` `.gbl` `.gto` `.gbo` `.gts` `.gbs` | Copper, silkscreen, soldermask, paste layers |
| PCB drilling | **Excellon** | `.drl` `.nc` `.xln` | NC drill and hole data |
| PCB manufacturing | **IPC-2581 / ODB++** | `.xml` `.cvg` / `.tgz` | Unified CAM + BOM + netlist manufacturing handoff |
| PCB ↔ MCAD | **IDF / IDX** | `.emn` `.emp` / `.idx` | Board outline, keepout & component height exchange |
| 3D CAD exchange | **STEP** | `.step` `.stp` | ISO 10303; the de-facto neutral B-Rep CAD standard |
| 3D CAD kernel | **Parasolid / IGES** | `.x_t` `.x_b` / `.igs` `.iges` | Commercial kernel & legacy neutral exchange |
| 3D mesh / print | **3MF / STL / OBJ** | `.3mf` `.stl` `.obj` | Mesh outputs (3MF is the modern metadata-rich standard) |
| 2D drawing | **DXF / DWG** | `.dxf` `.dwg` | 2D mechanical drawings and board outlines |
| Sourcing | **BOM** | `.csv` `.xlsx` | Component list with MPN, footprint, quantity, DNP |

### Datasheets, Component Libraries & Sourcing APIs
- **[Digi-Key API](https://developer.digikey.com/)** - Programmatic component search, real-time stock, pricing, and datasheet URLs.
- **[IPC-2581 Consortium](https://www.ipc2581.com/)** - Open XML standard unifying PCB fabrication, assembly, BOM, and netlist data.
- **[KiCad Official Libraries](https://gitlab.com/kicad/libraries)** - Canonical open-source schematic symbols (`kicad-symbols`) and PCB footprints (`kicad-footprints`).
- **[Mouser API](https://www.mouser.com/api-hub/)** - Distributor API for automated BOM pricing, lifecycle status, and datasheets.
- **[Octopart](https://octopart.com/)** - Aggregated component search, pricing, availability, and datasheets across distributors.
- **[SnapMagic (SnapEDA)](https://www.snapeda.com/)** - Verified schematic symbols, PCB footprints, and 3D STEP models for millions of parts.
- **[Ultra Librarian](https://www.ultralibrarian.com/)** - Manufacturer-verified CAD models, symbols, and footprints.

---

## 📄 Research Papers

> Prefer a visual overview? Open the **[Interactive Paper Table with Method TL;DR Animations →](https://pando-ai-labs.github.io/awesome-cad-agent/benchmarks.html#papers)**

### PCB & Schematic Agents (2023–2026)
- [PCBRouteAgent: How Close Are LLM Agents to Becoming PCB Routing Engineers?](https://arxiv.org/pdf/2611.08175) — **arXiv, 2026** · Multimodal global routing planner + KiCad detailed routing executor with feedback recovery.
- [pcbGPT: Automatic PCB Schematic Synthesis from Natural Language Requirements](https://arxiv.org/pdf/2606.01188) — **arXiv, 2026** · Grounded Python DSL + component library search synthesizing editable KiCad schematics.
- [SchGen: PCB Schematic Generation with Semantic-Grounded Code Representations](https://arxiv.org/abs/2605.30345) — **arXiv, 2026** · LLM generates editable PCB schematics via relative placement and pin-name wiring code.
- [TopoScope: A Graph-Scoped LLM Agent for Printed Circuit Board Schematic Design](https://openreview.net/forum?id=et1Tk9D1jg) — **NeurIPS, 2026** · Training-free agent with graph-scoped context and datasheet-pattern rule feedback.
- [PCBSchemaGen: Reward-Guided LLM Code Synthesis for PCB Schematic Design](https://arxiv.org/pdf/2602.00510) — **NeurIPS, 2026** · Training-free schematic synthesis with datasheet-induced schemas and deterministic structural verification.
- [PCBgen: Self-Evolving LLM Agent for Specification-to-Schematic PCB Design](https://doi.org/10.1145/3770743.3803934) — **DAC, 2026** · PCB knowledge graph + SPICE-in-the-loop + TF-GRPO closed loop for spec-to-schematic design.
- [CircuitLM: A Multi-Agent LLM-Aided Design Framework for Generating Circuit Schematics](https://ieeexplore.ieee.org/document/11768139) — **ICLAD, 2026** · Five-stage agent pipeline emits CircuitJSON schematics checked by ERC and LLM judge.
- [Weave: Verified Netlist-to-Schematic Conversion via Layered Graph Layout](https://arxiv.org/abs/2607.03835) — **arXiv, 2026** · Deterministic SPICE netlist → LTspice schematic with round-trip connectivity verification.
- [AMSchem: Automated Schematic Visualization of AMS Circuits via Verifiable Agentic Generation](https://arxiv.org/abs/2611.12333) — **arXiv, 2026** · Training-free, verifier-guided agent renders readable schematics from AMS netlists.
- [PCB-QA: Task-Specific QA for Chip Datasheet Queries in PCB Design](https://dl.acm.org/doi/pdf/10.1145/3811922) — **TODAES, 2026** · Domain-tuned QA framework for pinout, electrical spec, and datasheet reasoning.
- [SINA: Circuit Schematic Image-to-Netlist Generator Using AI](https://arxiv.org/pdf/2601.22114) — **DATE, 2026** · End-to-end OCR + VLM pipeline converting schematic drawings into SPICE netlists.
- [EEschematic: Multimodal-LLM Based AI Agent for Schematic Generation of Analog Circuit](https://arxiv.org/abs/2510.17002) — **arXiv, 2025** · MLLM agent fuses text, vision, and symbols to turn SPICE netlists into schematics.
- [Evaluating LLM-based Workflows for Switched-Mode Power Supply Design](https://arxiv.org/abs/2507.10639) — **arXiv, 2025** · Reasoning + RAG + SPICE toolkit lifts solve rate on 269 SMPS tasks from 15% to 91%.
- [Graph Neural Networks for Automatic Addition of Optimizing Components in PCB Schematics](https://arxiv.org/abs/2506.10577) — **arXiv, 2025** · GNN adds pull-ups and decoupling capacitors to improve draft schematics.
- [GenEDA: Generative Netlist Functional Reasoning via Cross-Modal Circuit Encoder-Decoder Alignment](https://arxiv.org/abs/2504.09485) — **arXiv, 2025** · Aligns circuit encoder and decoder in a shared latent space for netlist reasoning.
- [PCBAgent: An Agent-based Framework for High-Density Printed Circuit Board Placement](https://doi.org/10.1145/3658617.3697736) — **ASP-DAC, 2025** · RL layout agent + interactive refinement meets industrial placement constraints.
- [Cypress: VLSI-Inspired PCB Placement with GPU Acceleration](https://doi.org/10.1145/3698364.3705346) — **ISPD, 2025** · VLSI-style analytical placement for PCBs with 10,000+ components.
- [Applying Existing Large Language Models for Print Circuit Board Routing](https://doi.org/10.3390/engproc2025086002) — **Eng. Proc., 2025** · Benchmarks off-the-shelf LLMs on PCB routing tasks.
- [Leveraging Large Language Models for Intelligent Power Electronics PCB Routing Optimization](https://doi.org/10.1109/ecce-europe62795.2025.11238369) — **ECCE Europe, 2025** · LLM sets routing priorities and constraints for an A* router.
- [SRL: A Segmented Reinforcement Learning Framework for Long Sequence Layout Decisions](https://doi.org/10.1007/s40747-025-02193-0) — **Complex Intell. Syst., 2025** · Segmented RL handles long-sequence PCB schematic layout decisions.
- [Intelligent Ordered Escape Routing via Deep Reinforcement Learning and Hybrid Heuristics](https://doi.org/10.1109/cei66465.2025.11398471) — **CEI, 2025** · PPO + hybrid heuristics route ordered escapes from dense pin arrays.
- [Netlistify: Transforming Circuit Schematics into Netlists with Deep Learning](https://doi.org/10.1109/mlcad65511.2025.11189145) — **MLCAD, 2025** · Extracts structured electrical netlists directly from schematic images.
- [Security-Oriented PCB Routing with Deep Reinforcement Learning](https://doi.org/10.1016/j.vlsi.2025.102602) — **Integration, 2025** · RL-based PCB trace routing optimizing signal/security constraints.
- [Schemato — An LLM for Netlist-to-Schematic Conversion](https://arxiv.org/abs/2411.13899) — **arXiv, 2024** · Fine-tuned LLM converts SPICE netlists into editable LTspice `.asc` schematics.
- [Masala-CHAI: A Large-Scale SPICE Netlist Dataset for Analog Circuits by Harnessing AI](https://arxiv.org/abs/2411.14299) — **arXiv, 2024** · LLM workflow labels analog circuits, tunes prompts, and generates SPICE netlists at scale.
- [SER-NET: A Neuralized PCB Simultaneous Escape Routing Method Using Deep RL](https://doi.org/10.1109/icicm63644.2024.10814469) — **ICICM, 2024** · GCN + deep RL escapes pins between two ICs under net-order constraints.
- [Reinforcement Learning Based PCB Routing Using Dueling Double Deep Q Network](https://doi.org/10.1109/icicm63644.2024.10814351) — **ICICM, 2024** · Multi-agent D3QN optimizes PCB auto-routing from local observations.
- [Learning Circuit Placement Techniques Through Reinforcement Learning with Adaptive Rewards](https://doi.org/10.23919/date58400.2024.10546526) — **DATE, 2024** · End-to-end RL learns PCB placement techniques with adaptive rewards.
- [From Words to Wires: Generating Functioning Electronic Devices from Natural Language Descriptions](https://arxiv.org/abs/2305.14874) — **arXiv, 2023** · Pins100 and Micro25 benchmarks for generating working microcontroller circuits from text.
- [FanoutNet: Neuralized PCB Fanout Automation Using Deep RL](https://ojs.aaai.org/index.php/AAAI/article/download/26030/25802) — **AAAI, 2023** · Automates BGA/dense-pin PCB fanout routing with deep reinforcement learning.

### Analog Circuit & Topology Generation
- [AnalogCoder: Analog Circuit Design via Training-Free Code Generation](https://ojs.aaai.org/index.php/AAAI/article/download/32016/34171) — **AAAI, 2025** · Training-free LLM pipeline generating SPICE-verified analog circuits with feedback loops.
- [LaMAGIC2: Advanced Circuit Formulations for Language Model-Based Analog Topology Generation](https://proceedings.mlr.press/v267/chang25b.html) — **ICML, 2025** · SFCI representation shrinks token length to O(|V|) and lifts tight-tolerance success by 34%.
- [AUTOCIRCUIT-RL: Reinforcement Learning-Driven LLM for Automated Circuit Topology Generation](https://proceedings.mlr.press/v267/vijayaraghavan25a.html) — **ICML, 2025** · Instruction tuning + RL refinement yields 12% more valid topologies.
- [AnalogGenie: A Generative Engine for Automatic Discovery of Analog Circuit Topologies](https://proceedings.iclr.cc/paper_files/paper/2025/hash/f0552f14388d95b19740dee809f5cad1-Abstract-Conference.html) — **ICLR, 2025** · Universal sequence-graph representation and dataset for analog topology discovery.
- [AnalogGenie-Lite: Enhancing Scalability and Precision in Circuit Topology Discovery through Lightweight Graph Modeling](https://proceedings.mlr.press/v267/gao25a.html) — **ICML, 2025** · Lightweight graph model scales topology discovery 5–71× with higher validity.
- [MAGICAL: Toward Fully Automated Analog IC Layout Leveraging Human and Machine Intelligence](https://doi.org/10.1109/ICCAD45719.2019.8942060) — **ICCAD, 2019** · Netlist-to-GDSII flow with symmetry extraction, placement, and routing (open-source journal version: **IEEE D&T, 2021**).

### HDL & LLM-for-EDA Surveys
- [QiMeng-CodeV-R1: Reasoning-Enhanced Verilog Generation](https://proceedings.neurips.cc/paper_files/paper/2025/hash/e2f7407b62f152b7fe533fbc077fddb7-Abstract-Conference.html) — **NeurIPS, 2025** · RLVR with rule-based testbench equivalence checking hits 68.6% on VerilogEval v2.
- [LLM4EDA: Emerging Progress in Large Language Models for Electronic Design Automation](https://arxiv.org/abs/2401.12224) — **arXiv, 2024** · Survey across assistant chatbots, HDL/script generation, verification, logic synthesis, and physical design.
- [A Survey of Research in Large Language Models for Electronic Design Automation](https://arxiv.org/abs/2501.09655) — **TODAES, 2025** · Venue-based meta-survey of 2022–2024 LLM-for-EDA papers.

### Text, Multimodal & Agentic CAD (MCAD)
- [ToolCAD: Exploring Tool-Using LLMs in Text-to-CAD Generation with RL](https://arxiv.org/pdf/2604.07960) — **arXiv, 2026** · Interactive CAD modeling gym + curriculum RL for tool-augmented CAD Chain-of-Thought.
- [FutureCAD: High-Fidelity CAD Generation via LLM Program Generation and Text-Based B-Rep Grounding](https://arxiv.org/abs/2603.11831) — **ICML, 2026** · LLM writes CadQuery scripts; B-Rep grounding transformer resolves fillet/chamfer selections.
- [CAD-Coder: Text-to-CAD Generation with Chain-of-Thought and Geometric Reward](https://arxiv.org/pdf/2505.19713) — **NeurIPS, 2025** · Combines CoT reasoning and geometric execution rewards to generate valid CadQuery code.
- [CADDesigner: Conceptual Design of CAD Models Based on General-Purpose Agent](https://arxiv.org/abs/2508.01031v4) — **arXiv, 2025** · LLM agent clarifies text/sketch requirements through dialogue and generates CAD modeling code with vision-based correction.
- [CADMorph: Geometry-Driven Parametric CAD Editing via a Plan-Generate-Verify Loop](https://proceedings.neurips.cc/paper_files/paper/2025/file/909d6b6a7c6ac13ea51de4c4cace35db-Paper-Conference.pdf) — **NeurIPS, 2025** · Uses shape latent diffusion and masked-parameter prediction for geometry-driven edits.
- [GeoCAD: Local Geometry-Controllable CAD Generation with Large Language Models](https://proceedings.neurips.cc/paper_files/paper/2025/file/bdd4cb9ca5cf3bed4fa66e0677a0ab6a-Paper-Conference.pdf) — **NeurIPS, 2025** · Masks a local part and predicts it from geometric instructions for controllable edits.
- [CAD-GPT: Synthesising CAD Construction Sequences with Spatial Reasoning MLLMs](https://arxiv.org/pdf/2412.19663) — **AAAI, 2025** · Spatial localization mechanism mapping 3D CAD parameters into 1D linguistic sequences.
- [CAD-Recode: Reverse Engineering CAD Code from Point Clouds](https://arxiv.org/pdf/2412.14042) — **ICCV, 2025** · Translates 3D point clouds directly into editable CadQuery Python programs.
- [FlexCAD: Controllable CAD Generation with Fine-tuned LLMs](https://arxiv.org/pdf/2411.05823) — **ICLR, 2025** · Hierarchy-aware LLM fine-tuning for partial and full CAD model generation.
- [From Idea to CAD: A Language Model-Driven Multi-Agent System for Collaborative Design](https://arxiv.org/abs/2503.04417v1) — **arXiv, 2025** · Requirements, CAD engineering, and vision-QA agents collaborate to generate parametric CAD models from sketches and text.
- [Img2CAD: Single-Image 3D CAD Generation with Structured Visual Geometry](https://arxiv.org/pdf/2410.03417) — **IEEE TII, 2025** · Recovers editable parametric CAD structures from a single 2D image.
- [CAD-Assistant: Tool-Augmented VLLMs as Generic CAD Task Solvers](https://arxiv.org/pdf/2412.13810) — **arXiv, 2024** · Couples VLLMs with FreeCAD's Python API to execute, render, and inspect geometry iteratively.
- [CAD-MLLM: Unifying Multimodality-Conditioned CAD Generation](https://arxiv.org/pdf/2411.04954) — **arXiv, 2024** · Unified MLLM generating parametric CAD from text, images, and point clouds.
- [Text2CAD: Sequential CAD Designs from Beginner-to-Expert Prompts](https://proceedings.neurips.cc/paper_files/paper/2024/file/0e5b96f97c1813bb75f6c28532c2ecc7-Paper-Conference.pdf) — **NeurIPS, 2024** · Large-scale dataset and transformer for multi-level natural language to CAD sequences.

### CAD Representation & B-Rep Foundations
- [Point2CAD: Reverse Engineering CAD Models from 3D Point Clouds](https://arxiv.org/pdf/2312.04962) — **CVPR, 2024** · Hybrid neural-analytic reconstruction of B-Rep solids from raw scans.
- [SolidGen: Autoregressive Model for Direct B-Rep Synthesis](https://arxiv.org/pdf/2203.13944) — **TMLR, 2023** · Generates B-Rep vertices, edges, and faces directly via pointer networks.
- [SkexGen: Autoregressive CAD Construction Sequences with Disentangled Codebooks](https://arxiv.org/pdf/2207.04632) — **ICML, 2022** · Separates topology and geometry codebooks for diverse, controllable CAD synthesis.
- [BRepNet: Topological Message Passing for Solid Models](https://arxiv.org/pdf/2104.00706) — **CVPR, 2021** · Direct convolution over B-Rep coedges, faces, and vertices.
- [DeepCAD: Deep Generative Network for CAD Models](https://arxiv.org/pdf/2105.09492) — **ICCV, 2021** · Pioneering sequence-based generative model and dataset for sketch-and-extrude CAD.
- [UV-Net: Learning from Boundary Representations](https://arxiv.org/pdf/2006.10211) — **CVPR, 2021** · Represents B-Rep faces/edges as regular UV-grids for graph neural networks.

### Datasets & Evaluation Suites
- [ABC Dataset](https://deep-geometry.github.io/abc-dataset/) — **CVPR, 2019** · 1M+ real-world B-Rep CAD models with analytic surfaces.
- [CADAgentBench](https://cadagentbench.github.io/) · [PDF](https://arxiv.org/pdf/2612.06015) — **2026** · 200-task mechanical reconstruction & FEM-verified design benchmark.
- [CADET / RouteDemos](https://arxiv.org/abs/2611.16913) — **arXiv, 2026** · 100,000 synthetic PCB routing boards with engine-executable demonstrations (zero DRV); behavior cloning + RL baseline.
- [CADFlow: Evaluating Multimodal Agents on Productivity Tasks via Professional CAD Workflows](https://arxiv.org/abs/2612.41332v1) — **arXiv, 2026** · 130 professional CAD assignments across mechanical, architecture, circuit, and PCB design; strongest of 12 frontier MLLM agents scores 71.93/100.
- [DeepCAD Dataset](https://github.com/ChrisWu1997/DeepCAD) — **ICCV, 2021** · 178K parametric sketch-and-extrude CAD sequences.
- [EEBench](https://www.eebench.org/) — **atopile** · Physics-graded electrical engineering benchmark for LLMs.
- [ENGDESIGN](https://proceedings.neurips.cc/paper_files/paper/2025/file/664f777548205fb6e0cbb0965e8d2e16-Paper-Datasets_and_Benchmarks_Track.pdf) — **NeurIPS, 2025** · Simulation-verified engineering design benchmark across nine domains.
- [Fusion 360 Gallery](https://github.com/AutodeskAILab/Fusion360GalleryDataset) — **TOG, 2021** · Parametric modeling sequences, assemblies, and segmentation benchmarks.
- [GDPx](https://gdpx.semianalysis.com/) — **SemiAnalysis** · Cross-industry agentic benchmark (chip design & hardware design domains).
- [HWE-Bench](https://arxiv.org/abs/2603.18102) — **arXiv, 2026** · 300 board-level schematic design tasks, 2,914 real IC datasheets; static ERC + SPICE transient verification.
- [PCB-Bench](https://openreview.net/forum?id=051f3997af1dd65da8e14397b6a72f8e) — **ICLR, 2026** · ~3,700 text Q&A, ~500 image-text problems, and 170+ complete PCB projects for LLM evaluation.
- [PCB Gym](https://pcbgym.diode.computer/) — **Diode Computers** · KiCad board placement & routing benchmark (hard-layout scores charted in OpenAI Voyager).
- [PCBBench](https://pcbbench.org/) — **ProtoFlow** · 120-task, 10-suite end-to-end PCB engineering & ERC/DRC benchmark. *(Distinct from PCB-Bench above and PCBSchemaGen's internal PCBBench.)*
- [PCBInnoBench](https://neurips.cc/virtual/2026/loc/sydney/poster/139034) — **NeurIPS, 2026** · 372 expert-built KiCad design-and-upgrade tasks with hidden validators; best agent 22.0% / 7.3% Pass@1.
- [PCBWorld](https://arxiv.org/abs/2607.05915) — **KDD Workshop, 2026** · KiCad-based Gym environment with 58 native APIs, 679 real boards, synthetic generators, and 8 engine-checked metrics.

---

## Contributing

Contributions are welcome! Please read [CONTRIBUTING.md](CONTRIBUTING.md) before opening a PR.

- **Startups / Funding updates**: Include a verifiable public source (TechCrunch, official blog, Press Release) in your PR description.
- **Tools / MCPs**: Must be real, runnable, and relevant to **MCAD, Schematic, or PCB Artwork**.
- **No duplicates, no hype**: One factual line per entry, alphabetical within each section.

## License

[![CC0](https://licensebuttons.net/p/zero/1.0/88x31.png)](https://creativecommons.org/publicdomain/zero/1.0/)

Dedicated to the public domain under [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/).

---

<div align="center">
  <img src="assets/logo.png" alt="PANDO.AI" width="240"><br>
  <b>Curated by <a href="https://www.pandopcb.com">PANDO.AI</a></b> — Automating end-to-end Schematic &amp; PCB Artwork design with AI.<br>
  <sub>Building hardware? <a href="mailto:chan@pandoai.net?subject=PANDO.AI%20Early%20Access">Request Early Access (chan@pandoai.net)</a> · <a href="https://www.pandopcb.com">www.pandopcb.com</a> · Star this repo to track the Hardware AI landscape.</sub>
</div>
