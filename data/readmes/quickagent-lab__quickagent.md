<p align="center">
  <img src="docs/assets/quickagent-cover.svg" alt="QuickAgent — Think. Code. Do." width="100%">
</p>

<p align="center">
  <img src="desktop-iced/assets/icons/icon.png" alt="QuickAgent Logo" width="72" height="72">
</p>

<h1 align="center">QuickAgent</h1>

<p align="center">
  <strong>Fast, Local-First Pure-Rust AI Agent Desktop &amp; Embeddable Agent SDK — Zero Electron, Zero Python.</strong><br/>
  Use it as a lightweight native AI coding &amp; Office/3D/DB/SSH desktop, <strong>or embed the QuickAgent kernel directly inside your own Web/Native app with role-scoped permissions</strong> (like AI PPT &amp; medical workstations). Powered by a resumable Rust JS/TS VM (<strong>99.6%+ KV-Cache hit rate</strong>).
</p>

<p align="center">
  <a href="README.md"><strong>English</strong></a> ·
  <a href="README.zh-CN.md">简体中文</a> ·
  <a href="https://github.com/quickagent-lab/quickagent/releases/latest"><strong>⬇ Download (Win / macOS / Linux)</strong></a> ·
  <a href="docs/architecture-v2.md">Architecture v2</a> ·
  <a href="docs/desktop-packaging.md">Packaging</a>
</p>

<p align="center">
  <img alt="Rust" src="https://img.shields.io/badge/Rust-610k%2B%20LOC-orange?logo=rust">
  <img alt="Desktop" src="https://img.shields.io/badge/Desktop-iced%200.14%20%C2%B7%20Zero%20Electron-0ea5b7">
  <img alt="Runtime" src="https://img.shields.io/badge/Runtime-Resumable%20Rust%20JS%2FTS%20VM-10b981">
  <img alt="Memory" src="https://img.shields.io/badge/Memory-Blueprint%20KG%20%2B%20HermitCrab-f59e0b">
  <img alt="Models" src="https://img.shields.io/badge/Models-DeepSeek%20%C2%B7%20Claude%20%C2%B7%20OpenAI%20%C2%B7%20Ollama-6366f1">
  <img alt="License" src="https://img.shields.io/badge/License-Apache--2.0-22c55e">
</p>

> **Free for personal &amp; team daily use** — download the prebuilt desktop installer for Windows, macOS, or Linux, bring your own API key (DeepSeek / Claude / OpenAI / Ollama / local LAN model), and start in 30 seconds.

<h3 align="center">🎬 60-Second Launch Trailer — Think. Code. Model. Paint. Play</h3>

https://github.com/user-attachments/assets/84df99ef-478b-4878-b971-283a52ba0b6a

<p align="center">
  <img src="docs/assets/showcase/hero-overview.png" alt="QuickAgent Native Rust Desktop Overview — Dual-Brain Observer, Task Plan & Atomic Diffs" width="100%">
</p>

---

## Bidirectional Architecture: Mount Plugins in QuickAgent — or Embed QuickAgent Inside Your Own App

Unlike traditional AI IDEs that force every workflow into their own monolith, **QuickAgent is designed for bidirectional hosting**: you never have to move your product into QuickAgent just to gain an autonomous AI agent.

| Mode | Direction | How It Works | Ideal For |
| --- | --- | --- | --- |
| **1. Plugins inside QuickAgent** | `Your Plugin ──▶ QuickAgent` | Mount native Studios, MCP servers, or CLI/HTTP tools directly into the QuickAgent desktop workbench (`iced 0.14`). | Engineering teams &amp; power users wanting an all-in-one Code / Office / DB / SSH / 3D / Team Hub desktop. |
| **2. QuickAgent inside YOUR App** *(Agent-as-a-Plugin / Embeddable SDK)* | `QuickAgent Kernel ──▶ Your Web / Native App` | Keep your own brand, UI, and user system. Mount QuickAgent's headless Rust kernel (HTTP/SSE/MCP) or reusable side AI dock (`qa-iced-ai-dock`) inside your product, and **selectively grant Agent capabilities &amp; tool permissions per user role**. | **Enterprise &amp; vertical SaaS apps** (AI PPT, Office automation, CAD, Medical DICOM) that need a controllable, sandboxed Agent engine without giving end users raw Shell or filesystem access. |

### Featured Showcase: AI PPT Workstation (*Lingxi AI Workstation*) — Role-Scoped Embedded Agent

Below is a real production **AI PPT &amp; Word Workstation** powered by QuickAgent embedded *inside* an independent Web application (combined with QuickAgent's zero-dependency Rust Office engine [`quickoffice`](https://github.com/quickagent-lab/quickoffice)):

- **Zero UI Lock-In**: Users stay inside the clean AI PPT creation &amp; template studio — never leaving the host product.
- **Role-Based Capability &amp; Permission Scoping (bottom-left role switcher)**:
  - **Standard User (`普通用户角色`)**: Scoped strictly to **PPT / Word generation, document parsing (PDF / DOCX / TXT / Image), and template authoring** — zero Shell execution, zero local filesystem escape.
  - **Super Admin (`超级管理员`)**: Unlocks full template engineering, model center routing, and advanced Agent capabilities on the exact same kernel.
- **Works for Both Web &amp; Native Apps**: The exact same embeddable kernel powers Web apps like **AI PPT** and native Rust desktop apps like [**QuickDICOM**](https://github.com/quickagent-lab/quickdicom) (via `qa-iced-ai-dock`).

<p align="center">
  <img src="docs/assets/showcase/embed-ai-ppt.jpg" alt="Lingxi AI PPT Workstation — QuickAgent Embedded Inside a Business App with Role-Scoped Permissions (Super Admin vs Standard User)" width="100%">
</p>

---

## Why QuickAgent?

Most AI coding tools are **heavy Electron chat wrappers** that bounce one JSON tool call per turn, flood context with raw files and terminal logs, and save static Markdown notes as "memory."

**QuickAgent** is built from scratch in **100% Rust** around four core breakthroughs (plus a native plugin ecosystem proving its performance headroom):

1. **Context-as-Code v2 — Resumable Rust JS/TS VM &amp; Event-Driven Builds** — Instead of 20+ fragmented tool turns, the agent writes concise JavaScript/TypeScript (`Promise.all`, `async/await`, `@virtual` isolated sub-frames) executed inside `qa-agent-vm` (SWC TS parser, Ephemeron GC, O(1) slots/object index, compile LRU cache, and per-instance memory guardrails). Large files stay in VM memory as lazy `ResourceHandle`s, long builds run with OS-level exit callbacks (zero polling), and immutable append-only prefixes deliver **99.6%+ KV-Cache hit rates** in real multi-hour sessions.
2. **Beyond `/goal` — Dual-Brain Autonomous Observer &amp; External-Brain MCP** — A detached read-only Observer daemon runs inside the Rust kernel (persisted in SQLite, surviving UI switches), inspects live in-flight terminal tails and the full `user_instructions` timeline (newer overrides always beat stale turn-1 rules), catches silent stalls with a zero-token watchdog, and triggers `stop_and_continue` course corrections. You can also mount external agents (e.g. Antigravity) into QuickAgent's sidebar via the **External-Brain MCP Bridge** at zero main-LLM quota.
3. **HermitCrab Code Vector Base ⇄ Executable Blueprint CodeKG** — Replaces static `MEMORY.md` and heavy Python vector DBs with a two-layer in-process engine:
   - **HermitCrab (`qa-hermitcrab`)**: pure-CPU, zero-Python geometric vector &amp; causal memory on SQLite WAL covering **100% of workspace code symbols (`file:Lstart-Lend`)** + work/chat memories with sparse `ReLU²` multi-hop recall, **active contradiction screening**, and an optional local Teacher LLM loop.
   - **Blueprint CodeKG**: stores architecture contracts and playbooks as **executable JS classes** (`.quickagent/blueprint/modules/**/*.js`) visualized in a **UE-style interactive node canvas** and mounted as `bp.<namespace>.<Class>` SDKs with bidirectional code-anchor binding and blind-spot self-healing.
4. **Zero-Electron Native Dev &amp; Office Workspace (`iced 0.14`)** — One lightweight native app integrating chat, code editor (`qa-editor-core` with IDEA-style file-tree reveal), LSP (`qa-lsp`), terminal (`qa-terminal`), Git commit graph, DB-to-code lineage diagnosis, managed SSH/SFTP, **zero-dependency Office Suite** (Word + Typst PDF, Excel, PPT, PDF, Markdown), and a **LAN Team Collaboration Hub** (IM, 80 custom stickers, voice/screen-share &amp; session quoting).
5. **Native Plugin Ecosystem Showcase (Proving Pure-Rust Headroom)** — Beyond coding &amp; office workflows, the same Rust plugin host powers a **pure-Rust 3D Studio + WGSL GPU Path Tracer** (`quick3d`, 13 semantic selectors + BVH geometry linter), **Vector Design Studio**, **16-bit Medical DICOM 3D Studio** (`quickdicom`), and even a **60fps tri-core retro console (FC/GBA/FBNeo with 1P–4P netplay)** — all running smoothly without Electron, Blender, or LibreOffice.

---

## Native Workbenches & Studio Ecosystem

QuickAgent treats every domain as a **first-class native Studio** that both humans and AI agents can manipulate side by side:

| Category | Built-in Studios & Workbenches | Highlights |
| --- | --- | --- |
| **3D & Creative** | **3D Studio** (`qa-3d-core`, `qa-3d-renderer`)<br/>**Design Studio** (`qa-plugin-design`) | Pure-Rust modeling (boolean, bevel, lathe, bend/taper, Catmull-Clark, **13 semantic face/edge selectors**), **BVH scene lint & contact graph**, node graphs, skeletal rig, physics, timeline, WGSL GPU path tracer & denoiser; interactive vector & illustration studio. |
| **Memory & Architecture** | **HermitCrab Vector Base** (`qa-hermitcrab`)<br/>**Blueprint CodeKG** (`blueprint`)<br/>**Observer Daemon** (`observer_daemon`) | Bottom-layer pure-CPU code symbol vectors (live `file:Lstart-Lend`) + SQLite work/chat memories + local Teacher LLM self-asking; top-layer UE-style interactive knowledge graph canvas + executable JS classes + bidirectional bindings & blind-spot detection; dual-brain autonomous supervision. |
| **Engineering & Infra** | **Code Editor + LSP + Terminal**<br/>**Git Workbench** · **Database Studio** · **SSH Workbench** | 4-language symbol & call-flow index (Rust/TS/Go/Python); commit graph & staging UI; **DB-to-code schema lineage & dirty-data diagnosis graph** (pinpointing drift, zombie columns & exact source lines); live SSH terminal ring-buffer + SFTP + idle-timeout guard. |
| **Office & Documents** | **Word** · **Excel** · **PowerPoint** · **PDF** · **Markdown** | **100% self-built Office suite (Zero LibreOffice / Zero MS Office)** — native visual editors with contextual table tools, **Typst PDF export**, format painters, formula/heatmap views, alignment guides, eye-care multi-page PDF reader, and live AI co-authoring. |
| **Vertical & Native Host Proof** | **Medical Studio** (`qa-plugin-medical`)<br/>**Tri-Core Retro Console** (`qa-plugin-nes`)<br/>**Open Plugin & JS-VM Ecosystem** | Proving the native Rust host's headroom: 16-bit HU DICOM medical imaging studio, a **60fps pure-Rust tri-core retro console (FC/NES + GBA + FBNeo arcade · xBRZ 4× · 1P–4P netplay & mobile web gamepad)**, plus an open plugin/MCP SDK and reusable Rust JS-VM (`qa-agent-vm`) adopted by real-world community projects such as [**Maiyulao CAD (`maiyulao-cad`)**](https://github.com/daugf2527/maiyulao-cad). |

### Visual Tour

| 3D Studio (Pure-Rust WGSL PBR & GPU Path Tracer) | Blueprint CodeKG (UE-Style Interactive Canvas) |
| :---: | :---: |
| ![3D Studio](docs/assets/showcase/studio-3d.png) | ![Blueprint Workbench](docs/assets/showcase/workbench-blueprint.png) |
| **DB-to-Code Lineage & Dirty-Data Diagnosis Graph** | **11-in-1 Native Studio Ecosystem** |
| ![DB Diagnosis Graph](docs/assets/showcase/studio-db-diagnosis.png) | ![Studio Ecosystem](docs/assets/showcase/studio-office.png) |
| **Word Studio (Contextual Table Tools · Dynamic TOC · Typst PDF)** | **Excel Studio (Format Painter · Live Formulas · Heatmap & Views)** |
| ![Word Studio](docs/assets/showcase/studio-word.png) | ![Excel Studio](docs/assets/showcase/studio-excel.png) |
| **PowerPoint Studio (Alignment Guides · Distribution · SVG-to-PPTX)** | **PDF Studio (Single / Continuous / Two-Page · Eye-Care & Annotate)** |
| ![PowerPoint Studio](docs/assets/showcase/studio-ppt.png) | ![PDF Studio](docs/assets/showcase/studio-pdf.png) |
| **Git Workbench & Commit Graph** | **AI SSH Workbench & SFTP Browser** |
| ![Git Workbench](docs/assets/showcase/workbench-dev.png) | ![SSH Workbench](docs/assets/showcase/workbench-ssh.png) |
| **Design Studio (Vector & Illustration)** | **Native Host Proof: 60fps Tri-Core Retro Console (FC/GBA/FBNeo)** |
| ![Design Studio](docs/assets/showcase/studio-design.png) | ![Retro Console Studio](docs/assets/showcase/studio-nes.png) |

---

## QuickAgent vs. Traditional AI Tools — Where Every Pillar Wins

| Capability | Traditional AI Agents & Toolchains | QuickAgent (100% Rust AI-Native Workspace) |
| --- | --- | --- |
| **Autonomous Loop** | **Single-agent `/goal` loops**: same agent judges itself inside a polluted context; falls into tunnel vision, waits blindly on hung commands, or clings to stale turn-1 rules | **Beyond `/goal` — Dual-Brain Kernel Observer**: independent read-only Rust daemon (SQLite-persisted); inspects `in_flight_tools` live terminal tails & full `user_instructions` timeline; zero-token stall watchdog + auto `stop_and_continue` course correction |
| **Long-Term Memory & Knowledge** | **Dead `MEMORY.md` or external Python/Vector-DB RAG**: static text chunks, heavy DB/embedding setup, softmax dilution, blindly injects contradictory old & new rules together | **HermitCrab Code Vector Base ⇄ Executable Blueprint CodeKG**: in-process pure-CPU vector base covers **100% of code symbols (`file:Lstart-Lend`) + SQLite memories** with sparse `ReLU²` multi-hop recall, **active contradiction detection**, and optional local Teacher LLM; top-layer **executable JS classes** (`bp.<ns>.<Class>`) bind bidirectionally to vectors with automatic blind-spot reporting |
| **Tool Orchestration & Cost** | **One JSON call per turn**: fragmented round-trips, dumps whole files & 500-line shell noise into context, breaks KV-Cache, high token bills | **Context-as-Code v2 (Resumable Rust JS-VM)**: writes modern JS (`Promise.all`, `@virtual` isolated sub-frames), snapshots heap/stack to SQLite across I/O/approvals, lazy `ResourceHandle` slicing, append-only prefix → **99.6%+ real KV-Cache hit rate** |
| **Desktop & UI Runtime** | **Heavy Electron / browser wrappers**: high memory overhead, slow startup, disconnected web tabs for chat vs. editors vs. tools | **Zero-Electron Native Desktop (`iced 0.14`)**: single native Rust workspace integrating chat, code editor (`qa-editor-core`), LSP (`qa-lsp`), terminal (`qa-terminal`), and all domain Studios in one responsive UI |
| **3D Modeling & Rendering** | **Brittle `bpy` scripts on ~1 GB Blender or headless-only CLI tools**: no native interactive viewport, GPU path tracing, rig, or physics in the same workspace | **Built-in Pure-Rust 3D Studio (Zero Blender)**: native PBR viewport + **WGSL GPU Path Tracer & Denoiser**, **13 semantic face/edge selectors** (`select_semantic`), **BVH whole-scene lint & assembly contact graph** (`lint_scene`), booleans/bevel/Catmull-Clark/deformers, node graphs, timeline, skeletal rig & physics — human- and AI-editable side by side |
| **Office & Documents** | **Depends on LibreOffice / MS Office / Python scripts**, or outputs broken Markdown with zero visual fidelity | **100% Self-Built Native Office Suite (Zero LibreOffice / Zero MS Office)**: native structured reading, editing, and live visual co-authoring for **Word, Excel, PowerPoint, PDF & Markdown** |
| **Safety, Ops & Extensibility** | **Unconstrained raw shell + thin plugins**: fragile bash/SSH hangs, no transactional undo, plugins limited to basic text tools | **69 Typed Host Tools + High-Headroom Native SDK**: atomic cross-file `apply_edits` with per-turn undo, `bwrap` sandbox, **DB-to-code lineage diagnosis**, SSH live ring-buffer + `idle_timeout_secs` guard, Medical DICOM Studio, **60fps tri-core retro console (FC/GBA/FBNeo)**, and External-Brain MCP bridge |

---

## Deep Dive: How Context-as-Code v2 Works

Instead of bouncing back and forth one JSON call at a time, QuickAgent writes concise JavaScript that executes inside its resumable Rust JS-VM:

```js
// Parallel reads, lazy handles (zero full-file context flooding), and structured verification in one turn
await plan.set({ steps: [
  { id: "inspect", title: "Inspect module wiring", status: "in_progress" },
  { id: "verify",  title: "Run structured checks", status: "pending" },
]});

const [a, b] = await Promise.all([
  io.promises.read({ path: "src/tools/tool_registry.rs" }),
  io.promises.read({ path: "src/runtime/single_agent.rs" }),
]);
a.grep(/ToolSpec/); // Lazy ResourceHandle — slices on demand instead of dumping thousands of lines

const check = await verify.check({ include_tests: true });
({ ok: check.ok, errors: check.diagnostics });
```

### Designed for KV-Cache Economics (99.6%+ Cache Hit Rate)
- **Immutable Prefix + Single-Step `EPHEMERAL_PEEK`**: Historical steps remain byte-for-byte append-only; detailed file views appear only in the trailing ephemeral window.
- **Idle-TTL Soft Folding**: Old turns are folded only after provider-side short-term cache naturally expires, never invalidating a hot cache mid-session.
- **Native Dual-Protocol Gateway**: First-class support for OpenAI Responses API (encrypted reasoning replay) and Anthropic Messages API (sliding 4-breakpoint `cache_control`, real-time USD/CNY cost tracking).
- **69 Strongly Typed Host Tools**: `io.*` (atomic cross-file `apply_edits` with rollback), `verify.*` (argv-only structured diagnostics for Rust/TS/Go/Python), `browser.*` + `vision.*` (CDP visual QA), `git.*`, `plan.*`, `code_index.*`, and `blueprint.*`.
- **Battle-Tested Beyond QuickAgent**: QuickAgent's embedded Rust JS-VM (`qa-agent-vm`) is also adopted in the wild by [**Maiyulao CAD (`maiyulao-cad`)**](https://github.com/daugf2527/maiyulao-cad) to power AI-driven pure-Rust CAD workflows.

---

## Real-World Self-Hosting Benchmarks

All runs below are real engineering sessions of **QuickAgent refactoring, developing, and verifying its own codebase** (not synthetic benchmarks):

| Real-World Task | Model | Scale & Duration | Cache Hit & Actual Cost | Outcome |
| --- | --- | --- | --- | --- |
| **109k LOC Rust 3-Phase Self-Refactor**<br/>(`ToolRegistry` + 4 Facades + 7 Domains) | `gpt-6.2-sol` | 3 turns · 34.7 min · 93 steps · 968 tool calls | **94.6%–95.3%** hit<br/>Total **\$3.10 USD** | Root files 75 → 1, **1,124/1,124** tests green, **0 warnings** |
| **Full-Stack Tooling Suite Build**<br/>(`browser` + `verify` + `plan` + `git` + `apply_edits`) | `gpt-6.2-sol` | 37.0 min · 121 steps · 450 tool calls | **94.0%** hit<br/>Total **\$3.95 USD** | +2,665 LOC net, 1,117 tests green, light/dark Chrome visual QA passed |
| **Feature Dev + Dead-Code Cleanup + UI Polish**<br/>(Attachments, `vision.register_image`, -1,429 dead LOC) | `deepseek-flash` | 2h continuous · 363 requests · 49.6M tokens | **99.58%–99.83%** hit<br/>Total **¥2.12 CNY** | All tests green, warnings 58 → 0, converged in 2 visual self-review passes |

> *Note: Model names in the table (`gpt-6.2-sol`, `deepseek-flash`) are the exact provider route aliases configured in the local QuickAgent gateway during those sessions.*

---

## Supported Model Providers (Cloud & Local)

QuickAgent works out of the box with both cloud APIs and self-hosted local inference — configure separate dedicated routes for **Main Agent**, **Sub-Agent**, **Blueprint Archivist**, **Observer**, and **HermitCrab Teacher** right inside **Settings → Dedicated Models**:
- **Cloud Protocols**: OpenAI Responses & Chat Completions API, Anthropic Messages API (with sliding 4-breakpoint prompt caching), DeepSeek, and any OpenAI-compatible gateway.
- **Local / Self-Hosted**: Ollama, vLLM, LM Studio, llama.cpp, or internal LAN endpoints (e.g., local Qwen4 / DeepSeek models — keyless HTTP supported).
- **External-Brain MCP Mode**: Connect Antigravity or external MCP agents directly to QuickAgent's live workspace (`qa_ext_*`) with zero QuickAgent main-LLM token usage.

---

## Quick Start

### Option 1: Prebuilt Desktop Releases (Recommended)

Download prebuilt installers for **Windows (`.exe` / `.zip`)**, **macOS (`.dmg`)**, or **Linux (`.deb` / `.tar.gz`)** from [GitHub Releases](https://github.com/quickagent-lab/quickagent/releases).

### Option 2: Run Native Rust Desktop from Source (`desktop-iced`)

Requires Rust (`edition 2024` toolchain) and at least 20 GiB free disk space for full release builds.

```bash
# Run the native iced desktop app
cargo run --manifest-path desktop-iced/Cargo.toml --bin quickagent-iced --release

# Optional: enable the experimental HermitCrab pure-CPU geometric memory engine
cargo run --manifest-path desktop-iced/Cargo.toml --bin quickagent-iced --release --features experimental-smart-search
```

### Option 3: Build Cross-Platform Installers

See [docs/desktop-packaging.md](docs/desktop-packaging.md) for full prerequisites (and optional `scripts/bundle-all-plugins.*` for bundled Office webviews):

```bash
# macOS (.dmg) / Linux (.tar.gz + .deb)
./package.sh                 # add --smart-search to include HermitCrab

# Windows (Inno Setup .exe + portable .zip)
.\package.cmd                # add -IncludeSmartSearch to include HermitCrab
```

### Option 4: Headless Server + Web Workbench

```bash
npm --prefix frontend ci
npm --prefix frontend run build
cargo run --release --bin codex-workspace-mcp
```

Open **http://127.0.0.1:41201/agent** and configure your model provider & API key in Settings.

<details>
<summary><strong>Environment Variables &amp; Test Commands</strong></summary>

| Variable | Default | Description |
| --- | --- | --- |
| `WORKSPACE_ROOT` | Current directory | Default task workspace root |
| `AGENT_BIND` | `127.0.0.1:41201` | HTTP/SSE Agent & Web Workbench bind address |
| `MCP_BIND` | `127.0.0.1:41200` | MCP server bind address (`/mcp`) |
| `GROW_CONFIG_DIR` | `~/.config/grow` | Local model routing, credentials, and parameter config |
| `AGENT_WEB_DIR` | `frontend/dist` | Static web frontend bundle directory |

```bash
# Core backend tests
cargo check --bin codex-workspace-mcp --tests
cargo test --lib -- --test-threads=2

# Native iced desktop check & headless UI verification
cargo check --manifest-path desktop-iced/Cargo.toml --tests
```

</details>

---

## Workspace Architecture (~611k LOC Rust)

```text
quickAgent/
├── desktop-iced/           # Native Rust Desktop UI (iced 0.14, ~355k LOC) + editor/LSP/terminal/office crates
├── src/                    # Core Agent Backend (~152k LOC): runtime, context, tools (69), model, media, server
├── crates/
│   ├── qa-agent-vm/        # Resumable, snapshottable Rust JS-VM (~30k LOC, SWC frontend)
│   ├── qa-plugin-design/   # Native Design & Drawing Studio (~12.7k LOC)
│   ├── qa-code-index/      # Rust / TypeScript / Go / Python symbol & call-flow index (~11.2k LOC)
│   ├── qa-plugin-nes/      # Pure-Rust 60fps Tri-Core Retro Console (FC/GBA/FBNeo · ~9.5k LOC)
│   ├── qa-plugin-medical/  # Medical Imaging Studio (~5.6k LOC)
│   ├── qa-hermitcrab/      # In-process pure-CPU code vector base & causal memory engine (~4.9k LOC)
│   └── qa-plugin-ssh/      # Managed SSH Workbench with live ring-buffer & idle guard (~3.3k LOC)
├── bundled_plugins/        # Word, Excel, PowerPoint, PDF, Markdown, DB studio bundles
└── quickagent-bridge/      # Shared native bridge between desktop-iced and core runtime
```

> **Standalone Modular Engines & Companion Apps**:
> - **3D Engine (`qa-3d-core` + `qa-3d-renderer`)**: independent Apache-2.0 repository & MCP/CLI/JS-VM plugin at [**quickagent-lab/quick3d**](https://github.com/quickagent-lab/quick3d).
> - **Office Suite (`rust-docx`, `excel-editor-engine`, `rust-pptx`, `rust-pdf`)**: independent Apache-2.0 repository & MCP/CLI/JS-VM plugin at [**quickagent-lab/quickoffice**](https://github.com/quickagent-lab/quickoffice).
> - **Clinical 3D Medical Imaging (`QuickDICOM`)**: standalone pure-Rust DICOM 3D viewer & Mini QuickAgent diagnostic report studio at [**quickagent-lab/quickdicom**](https://github.com/quickagent-lab/quickdicom).

---

## Security & Permission Boundaries

QuickAgent enforces 5 permission levels (`ReadOnly` / `WorkspaceWrite` / `Ask` / `AutoReview` / `FullAccess`):
- **Transactional Undo & Workspace Guard**: Native file writes, renames, atomic multi-file edits, and deletions are logged in `workspace_changes` for one-click per-turn undo, blocking escapes outside the workspace root or into `.git`.
- **Process Sandboxing**: Linux `WorkspaceWrite` runs child commands inside **bubblewrap (`bwrap`)**; on Windows, use built-in typed host tools (`io` / `verify` / `git` / `browser`) with `Ask` approval mode.

---

## Documentation

- [Architecture Design v2](docs/architecture-v2.md) — Context-as-Code v2, 7 domains, 4 runtime facades, `ToolRegistry`
- [Agent Program Language Guide](docs/agent-program.md) — JS-VM syntax, `@virtual` / `@module`, host library contracts
- [Agent Design Guide](docs/agent-design-guide.md) — Full design principles and invariants
- [Desktop Packaging Guide](docs/desktop-packaging.md) — Windows / macOS / Linux installer builds
- [Skill & Plugin Packages](docs/skill_packages.md) — Building external studios and custom host tools
- [Kylin ARM64 Environment](docs/kylin-arm64-environment.md) — ARM64 Docker toolchain & deployment notes

---

## Roadmap & Contributing

- **Near-Term Focus**: Standalone modular packaging for vertical studios (AI 3D Studio, Blueprint + HermitCrab Memory Server), richer 3D sculpting & UV workflows, and multi-workspace cloud sync.
- **Contributing**: Issues, bug reports, studio plugin ideas, and PRs are welcome! Please run `cargo test` and keep every `desktop-iced/src/` file under 2,000 lines before opening a PR. If QuickAgent helps your workflow, consider giving the repo a ⭐!

---

## Acknowledgments

QuickAgent's architecture, testing, and UI refinement were co-built with **Google Gemini (Antigravity)**, **DeepSeek**, **OpenAI Codex**, and **Claude**, with the full evolution preserved in Git history.

---

## License

**Copyright © 2026 [hahaliangchen](https://github.com/hahaliangchen). All rights reserved.**

Licensed under the **Apache License, Version 2.0** — see [LICENSE](LICENSE) and [NOTICE](NOTICE) for details. Free for personal, academic, and commercial use; please retain the original copyright and `NOTICE` attributions when redistributing or building derivative works.
