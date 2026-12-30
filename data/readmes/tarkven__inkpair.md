<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./apps/web/public/logo-wordmark-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="./apps/web/public/logo-wordmark.svg" />
    <img alt="Inkpair — Realtime Voice AI Whiteboard" src="./apps/web/public/logo-wordmark.svg" width="340" />
  </picture>
</p>

<p align="center">
  <strong>Open-source voice &amp; text AI whiteboard where an AI teammate draws in sync as it explains.</strong><br />
  <code>0.2.0-alpha</code> · Zero-install web app, single-container self-host, or local-first with Ollama.
</p>

<p align="center">
  <a href="./LICENSE"><img alt="License: Apache-2.0" src="https://img.shields.io/badge/License-Apache--2.0-6E2517.svg" /></a>
  <a href="./.github/workflows/ci.yml"><img alt="CI" src="https://github.com/tarkven/inkpair/actions/workflows/ci.yml/badge.svg" /></a>
  <a href="https://nodejs.org/"><img alt="Node.js >= 22" src="https://img.shields.io/badge/Node.js-%3E%3D22-00696D.svg" /></a>
  <a href="https://modelcontextprotocol.io/"><img alt="MCP 2026-07-28" src="https://img.shields.io/badge/MCP-2026--07--28-1F6E43.svg" /></a>
</p>

<p align="center">
  <strong><a href="https://tryinkpair.pages.dev">Try the Live Demo -&gt; tryinkpair.pages.dev</a></strong><br />
  <em>Zero install · Zero API key · Click "Watch Live Demo" with sound on</em>
</p>

https://github.com/user-attachments/assets/036216b3-6221-4ebf-a232-d6ae4705dba2

Most AI tools dump walls of text or pop static boxes onto a screen. **Inkpair** puts an AI teammate on an infinite whiteboard with a marker in hand: talk live or type, drop a PDF, code file, or Mermaid diagram onto the canvas, and watch it **draw in causal story order alongside its voice** — tracing outlines, circling bottlenecks in red pen, proposing dashed draft fixes you can **Accept / Tweak / Dismiss**, and never overwriting your locked sketches.

---

## How AI Modes Work (All 4 Modes, Honestly Compared)

Inkpair supports **both** choreographed lockstep playback and real-time streaming conversation, so you can pick the right trade-off for each task:

| Mode | Where to Trigger | How It Works | Voice Source | Latency & Timing Trade-off |
| :--- | :--- | :--- | :--- | :--- |
| **Zero-Key Live Demo** | **Watch Live Demo** button (Dashboard or blank canvas) | Runs a scripted 4-beat architecture walkthrough directly through the live `ActionQueue` (`demo-script.ts`) — title → boxes & arrows → red-pen circle + spotlight → draft Redis cache proposal → SVG latency chart. | Pre-recorded neural MP3 clips (`apps/web/public/demo/beat-{1..4}.mp3`, ~225 KB, `en-US-AndrewMultilingualNeural`) | Starts instantly with zero API key. **Pre-recorded voice** (not live generation) until you add a key. |
| **Synced Story** *(Hybrid Plan-then-Speak)* | Default for typed prompts, **Explain**, **Critique**, **Quiz me**, **Teach me visually**, and **Walk through** | Plans a complete multi-beat JSON storyboard upfront, prefetches TTS audio **2 beats ahead**, and locks every stroke, arrow, highlight, and SVG polyline directly to `audio.currentTime` with a **160 ms pen-anticipation lead**. | Gemini `gemini-3.8-flash-tts` (→ `lite` fallback, `audio/wav` or auto-wrapped `audio/l16`), OpenAI/local `/audio/speech`, or browser `speechSynthesis` (`onboundary` word sync) | Exact demo-style voice-and-pen lockstep and unobstructed canvas. ~1–3+ s initial planning pause; stop via **Stop** or pen interrupt rather than mid-syllable barge-in. |
| **Live Stream** | Switch **`Live Stream`** in `TeammateDrawer` | Keeps a persistent streaming session open and sends typed turns immediately without upfront storyboard planning. | Same active provider (**Gemini Live**, **OpenAI Realtime**, or **Modular Pipeline**) | Faster start for casual back-and-forth; softer stroke-to-word timing than `Synced Story`. |
| **Live Voice** *(Realtime / Full-Duplex)* | **Start Voice** / **Live** button | Bidirectional audio + tools (plus optional vision snapshots `<= 48 KiB`), with **Hands-free**, **Push-to-Talk** (hold `Space`), or **Ask AI Only** etiquette and barge-in interruption. | **Gemini Live 1**, **Gemini Live Duplex 1** (full-duplex English), **OpenAI Realtime 2.1 / Mini**, or **Modular Pipeline** (VAD + Whisper/Parakeet/Browser STT + Kokoro/Piper/Browser TTS) | Lowest latency and mid-sentence barge-in; timing depends on when the live model emits tool calls. |

### Under the Hood of Synced Story (`packages/providers/src/hybrid-storyboard.ts`)
- **Provider fallback ladder (no single-model fragility):**
  - **Gemini:** `gemini-3.8-flash` (`thinking_level: "low"` + JSON schema) → `gemini-3.8-flash` (plain JSON) → `gemini-3.6-flash` → `gemini-3.5-flash-lite` (fails fast on HTTP 401/403).
  - **OpenAI:** `gpt-5.4-mini` → `gpt-4o-mini` (`response_format: json_object`).
  - **Modular / Local:** Any OpenAI-compatible `${llmBaseUrl}/chat/completions` endpoint (Ollama, llama.cpp, vLLM, LM Studio, OpenRouter, Groq) with balanced JSON extraction that strips `<think>...</think>` blocks and Markdown fences.
- **Audio resilience & quota safety:** 25 s planner timeout and 9 s TTS timeout; synchronous RIFF WAV duration parsing (with automatic 24 kHz `audio/l16` PCM-to-WAV wrapping); `Fola → Sulafat` mapping to a valid Gemini 3.8 TTS studio voice; automatic fallback to browser `speechSynthesis` (`onboundary` `charIndex` tracking) if neural TTS fails or is unavailable; skips TTS API calls completely when muted; revokes every blob URL on completion or abort.
- **Cinema framing & collision safety:** Auto-closes `TeammateDrawer` and expands the clickable bottom `Live Captions · Synced Story` strip once Beat 1 starts playing (re-opening the drawer on error so failures stay visible). Uses `suppressAutoFrame` + union-bounds viewport checks for calm tripod camera motion, namespaced storyboard-local IDs (`sb_<turn>_<id>`) to avoid collisions across repeat runs, and honest banner status labels (`Neural voice` / `Browser voice` / `Captions only` + `Enable Audio` if autoplay-blocked).

### Under the Hood of Modular Pipeline (`packages/providers/src/modular-pipeline.ts`)
- Streams any OpenAI-compatible LLM with inline `<wb-action>{...}</wb-action>` tag parsing (`StreamingActionTagParser`), abbreviation-safe sentence splitting (`splitSpeakableSentences`), and Markdown stripping (`sanitizeForTts`).
- Adaptive RMS VAD endpointing (~680 ms trailing silence) for Whisper/Parakeet endpoints (or Browser `SpeechRecognition`), plus pipelined sentence-by-sentence TTS prefetch.

---

## Core Whiteboard & Collaboration Features

- **4-Layer HiDPI Canvas2D Engine (`@inkpair/canvas-engine`):** `rbush` spatial culling, dirty-flagged idle rendering, Sketchy (`roughjs`) & Crisp render styles, `perfect-freehand` ink, magnetic alignment snap guides (`Alt` to bypass), align/distribute/group (`Ctrl/Cmd + G`), interactive **Minimap**, **Command Palette (`Ctrl/Cmd + K`)**, and **Auto-Tidy LR/TB** (`Ctrl/Cmd + Shift + L`).
- **14 Element Types:** `rect`, `ellipse`, `diamond`, `sticky`, `text`, `freehand`, `arrow`, `line`, `frame`, `image`, `code_block` (syntax-highlighted), `math` cards, markdown `table`s, and `subboard_portal`s — plus pinned element comments and 4 themes (**Sunlit Vellum**, **Paper**, **Dark**, **Blueprint**) with `dots`, `grid`, `ruled`, or `none` backgrounds.
- **3 Semantic Layers & Human Control:** `committed`, `draft` (dashed ghost proposals with inline **Accept / Tweak / Dismiss**), and `annotation` (red-pen circles, underlines, checks, crosses, highlights, hints). Human-locked elements are protected from AI overwrites, **Undo AI** rolls back the last AI turn without touching your sketches, and clicking any linked caption pans and spotlights what was drawn during that moment.
- **Causal Story-Order Drawing (`@inkpair/ai-core`):** Diagrams animate title first, then root node → connecting arrow → next node in BFS/topological order, wrapping completed clusters in frames last. Inline SVGs are sanitized and drawn stroke-by-stroke as polylines.
- **Drop-Anything Front Door:** Drag and drop a PDF, Markdown file, notes, code, or image anywhere on the canvas to store it in board **Sources** (IndexedDB) and trigger **Teach me visually** or **Critique this**. Drop a Mermaid flowchart (`.mmd` / `.mermaid`) to insert it as a reviewable draft.
- **Point & Ask Deixis Pill:** Select any element(s) to open a floating pill right above your selection with **Explain**, **Quiz me** (Study lens) / **Critique** (Design lens), and an inline **Ask…** prompt tied to your selection.
- **Workspace Lenses & Controls:** Switch **`Study` / `Design` / `All`** (`Ctrl/Cmd + Shift + M`), Explanation Depth (**`Quick` / `Full` / `Deep`**), optional synthesized marker SFX, **Teammate Drawers** (Decisions / Open Questions / Actions memory), and **Developer & MCP Mode** toggle in Settings.
- **Exports, Imports & Sharing:** Export **`.wb` portable bundles (with Sources)**, **2× PNG**, **theme-aware SVG**, **Printable PDF/HTML sheet**, **Markdown + Mermaid**, **ADR (`.md`)**, and **Study Sheet (`.md`)**. Import **`.wb`** (Zod-validated) and **`.excalidraw`** files. Copy **Forkable Links (`?fork=1`)** — shared URLs omit `?token=` credentials.
- **Built-in Web Search:** Free built-in DuckDuckGo search via `/api/search`, or bring your own **Tavily**, **Brave**, **Exa**, or **Serper** key.
- **Real-Time Multiplayer & MCP `2026-07-28`:** Offline-first locally with `y-indexeddb`. When paired with `apps/server`, adds **Hocuspocus Yjs (`/collab`)** multiplayer with live collaborator cursors, SHA-256 hashed room tokens with TTL & revocation, RBAC roles (`viewer`, `commenter`, `drafter`, `collaborator`, `facilitator`, `owner`), SSE live agent events, Streamable HTTP `POST /mcp`, and the `inkpair-mcp` stdio CLI.

---

## Static Demo vs. Full-Stack Server

Be clear on what runs where:

| Capability | Static Web App (`tryinkpair.pages.dev`) | With `@inkpair/server` (Local Dev / Docker) |
| :--- | :---: | :---: |
| Zero-Key Live Demo, Canvas, Themes, Exports, `.wb` / `.excalidraw` / `.mmd` drop | ✅ | ✅ |
| Offline IndexedDB persistence & local Sources panel | ✅ | ✅ |
| Direct BYOK **Synced Story** & **Live Voice** (Gemini, OpenAI, Local/Ollama)* | ✅ | ✅ |
| Yjs multiplayer `/collab` & live teammate cursors | — | ✅ |
| `POST /mcp`, SSE external agent streams, scoped room tokens | — | ✅ |
| Server-side `/api/search`, `/api/sources/fetch`, ephemeral key brokering | — | ✅ |

*\*In static/browser-only mode, cloud and local endpoints must allow browser CORS requests directly from your origin.*

---

## Quick Start

### Option A — Use Online (Zero Install)
Open **[tryinkpair.pages.dev](https://tryinkpair.pages.dev)** and click **Watch Live Demo** with sound on — or add your own API key in **AI & Keys** to run **Synced Story** and **Live Voice** directly in the browser.

To deploy your own static copy on Cloudflare Pages, Vercel, or Netlify:
- **Build command:** `pnpm build`
- **Publish directory:** `apps/web/dist` (includes [`_redirects`](./apps/web/public/_redirects) and [`vercel.json`](./apps/web/vercel.json))

### Option B — Local Development
```bash
pnpm install
pnpm build
pnpm dev
```

- **Web App:** `http://localhost:5173`
- **API / `/mcp` / SSE / Yjs WS (`/collab`):** `http://localhost:8787` (`GET /api/health`, `POST /mcp`, `GET /openapi.json`)

### Option C — Single-Container Self-Host (Docker)
One Node 24 container serves the web app, HTTP API, `/mcp`, SSE, and **Hocuspocus Yjs (`/collab`)** multiplayer on port `8787`:

```bash
cp .env.example .env   # Set INKPAIR_REQUIRE_AUTH=true and INKPAIR_ADMIN_KEY for shared hosts
docker compose up --build
```

### Connect External Agents via MCP (`2026-07-28`)
Enable **Developer & MCP Mode** in **Settings**, mint a scoped room token, and register the server:

```bash
# Claude Code
claude mcp add --transport http inkpair http://localhost:8787/mcp --header "Authorization: Bearer <TOKEN>"

# Codex
codex mcp add inkpair --url http://localhost:8787/mcp
```

---

## Architecture

```mermaid
flowchart LR
  subgraph Client["Web PWA (@inkpair/web)"]
    UI["Inkpair Studio UI\n(Synced Story · Live Voice · Point & Ask · Drop Front Door)"]
    CE["@inkpair/canvas-engine\n(Canvas2D · Yjs · Animator · Exporters)"]
    AQ["@inkpair/ai-core\n(Causal ActionQueue · Audio · Sources)"]
    PR["@inkpair/providers\n(Hybrid Storyboard · Gemini Live · OpenAI · Modular)"]
  end

  subgraph Server["Single-Port Self-Host (@inkpair/server :8787)"]
    API["Hono API\nToken Broker · /mcp · SSE · Static SPA"]
    WS["Hocuspocus Yjs (/collab)\nSync · Presence · onAuthenticate"]
    HUB["RoomHub\n(.yjs persistence · Hashed Tokens · RBAC)"]
  end

  UI --> CE
  AQ --> CE
  PR --> AQ
  CE <-->|"CRDT + Cursors"| WS
  WS <--> HUB
  API <--> HUB
  PR <-->|"WebRTC / WS"| API
```

---

## Keyboard Shortcuts

| Shortcut | Action |
| :--- | :--- |
| `Ctrl/Cmd + K` | Command palette |
| `V` / `H` | Select / Pan hand |
| `P` / `M` / `L` | Pen / Highlighter / Laser pointer |
| `R` / `O` / `D` | Rectangle / Ellipse / Diamond |
| `S` / `A` / `T` / `F` | Sticky / Arrow / Text / Frame |
| `E` | Eraser |
| `Alt + drag` | Bypass magnetic snap guides |
| `Space + drag` | Pan canvas quickly |
| `Ctrl/Cmd + Wheel` | Zoom at cursor |
| `Double-click` | Edit text or arrow label |
| `Ctrl/Cmd + C / V / D` | Copy / Paste / Duplicate |
| `Ctrl/Cmd + G` (`Shift`) | Group / Ungroup selection |
| `Ctrl/Cmd + Shift + M` | Cycle workspace lens (Study → Design → All) |
| `Ctrl/Cmd + Shift + L` | Auto-Tidy layered flow layout (Undo-able) |
| `Ctrl/Cmd + Z` (`Shift`) | Undo / Redo |
| `?` | Toggle Keyboard Shortcuts modal |

---

## Verification & Quality

```bash
pnpm build       # Builds all 9 packages + server + web
pnpm typecheck   # Strict TypeScript checks across all 12 workspace projects
pnpm test        # Vitest suite (12 test files, 66 tests)
```

---

<details>
<summary><strong>AI Tools (27), Modes (5), Templates (8), HTTP API &amp; Server Config</strong></summary>

### 27 Shared AI Tool Declarations (`@inkpair/ai-core`)
- **Attention & camera:** `cursor_move`, `attention_point`, `attention_circle_highlight`, `attention_laser_sweep`, `attention_spotlight`, `attention_walk_edge`, `camera_pan_to`
- **Drawing & layout:** `diagram_create` (10 layouts: `flowchart`, `architecture`, `pipeline`, `hierarchy`, `sequence`, `mindmap`, `timeline`, `comparison`, `cycle`, `kanban`), `diagram_illustration` (sanitized SVG), `node_create`, `node_update`, `node_move`, `edge_connect`, `sketch_freehand_path`, `frame_group`, `annotation_mark`, `element_erase`, `board_tidy`
- **Proposals:** `proposal_begin`, `proposal_commit`, `proposal_discard`
- **Teaching & memory:** `teaching_ask_and_wait`, `teaching_checkpoint`, `memory_record`
- **Perception & search:** `board_get_scene`, `web_search`, `source_search`

### Modes & Starter Templates (`@inkpair/mode-packs`)
- **Modes (5):** `Tutor`, `Architect`, `Facilitator`, `Co-Thinker`, `Kids Explorer`
- **Starter templates (8):** Blank Whiteboard, Project Launch Roadmap, Team Workshop, System Design, Raft Consensus Study, Water Cycle Adventure, How Plants Make Food, Fractions Pizza Party

### Server HTTP & WS Endpoints (`apps/server`)
- `GET /api/health` · `GET /openapi.json` · `WS /collab` (Hocuspocus Yjs)
- `GET /api/rooms` · `POST /api/rooms` · `GET /api/rooms/:roomId/scene`
- `POST /api/rooms/:roomId/actions` · `GET /api/rooms/:roomId/events` (SSE)
- `GET /api/rooms/:roomId/tokens` · `POST /api/rooms/:roomId/tokens` · `DELETE /api/rooms/:roomId/tokens/:tokenId`
- `POST /api/search` · `POST /api/sources/fetch` · `POST /api/mcp-client/rpc` · `POST /mcp`
- `POST /api/live/gemini/session` · `POST /api/live/gemini/verify` · `POST /api/live/openai/session`

### Environment Variables (`.env.example`)
`PORT` (`8787`), `SINGLE_PORT_COLLAB` (`true`), `COLLAB_PORT` (`8788`), `ALLOWED_ORIGINS`, `INKPAIR_DATA_DIR`, `INKPAIR_REQUIRE_AUTH` (`false`), `INKPAIR_ADMIN_KEY`, `INKPAIR_ALLOW_LOCAL_MCP` (`false`), optional `GEMINI_API_KEY`, `OPENAI_API_KEY`, `TAVILY_API_KEY`, `BRAVE_SEARCH_API_KEY`, `EXA_API_KEY`, `SERPER_API_KEY`, and voice sidecar `WHISPER_MODEL`, `KOKORO_VOICE`, `VOICE_API_KEY`.

</details>

<details>
<summary><strong>Workspace Packages (13), Desktop Wrapper &amp; Optional Offline Voice Sidecar</strong></summary>

### Optional Offline Voice Sidecar (`services/voice-local`)
Optional FastAPI sidecar exposing OpenAI-compatible `POST /v1/audio/transcriptions` (`faster-whisper`), `POST /v1/audio/speech` (`kokoro-onnx` WAV), `POST /v1/audio/speech/stream` (sentence-chunked streaming PCM16), and `GET /health` on `:8090` (optional `VOICE_API_KEY` bearer auth; requires mounting `kokoro-v1.0.onnx` & `voices-v1.0.bin`):

```bash
docker compose --profile local-voice up --build
```

### Desktop Wrapper (`apps/desktop`)
Optional Tauri v2 desktop wrapper with OS icons, runtime probe, CSP allowing local `blob:` TTS audio, and app-scoped `.wb` bundle I/O (`app_data_dir()/bundles`).

### Full Workspace Packages (13)

| Package | Responsibility |
| :--- | :--- |
| `@inkpair/schema` | Zod contracts for 14 element types, comments, templates, authorship, RBAC, Action Protocol v1, scene graphs |
| `@inkpair/layout-engine` | Relative placement, spiral collision avoidance, port spreading, LR/TB Auto-Tidy, 10 diagram layouts |
| `@inkpair/canvas-engine` | 4-layer Canvas2D engine, perimeter + writing-phase animator, `MoveAnimation`, SVG/PNG/PDF/ADR/Study Sheet/`.wb` exporters, Excalidraw & Mermaid importers |
| `@inkpair/ai-core` | Causal story-order `ActionQueue`, SVG stroke sanitizer, board-first perception prompts, Sources PDF/file extraction, WebAudio PCM scheduler |
| `@inkpair/providers` | `HybridStoryboard` (`Synced Story`), `GeminiLiveSession`, `OpenAIRealtimeSession`, `ModularPipelineSession`, `<wb-action>` stream parser |
| `@inkpair/mode-packs` | `Tutor`, `Architect`, `Facilitator`, `Co-Thinker`, and `Kids Explorer` modes + 8 starter templates |
| `@inkpair/platform` | `PlatformBridge` abstraction for Web storage/files vs. Desktop OS integration |
| `@inkpair/mcp-server` | Stateless MCP `2026-07-28` JSON-RPC 2.0 handler + `inkpair-mcp` stdio CLI |
| `@inkpair/agent-sdk` | Lightweight TypeScript client SDK for external agents |
| `apps/server` | Single-port Hono API + Hocuspocus Yjs WS (`/collab`), auth, SSRF guards, hashed tokens, `/mcp`, OpenAPI |
| `apps/web` | Zero-install PWA React 19 + Vite flagship studio app |
| `apps/desktop` | Tauri v2 desktop wrapper (icons, runtime probe, app-scoped `.wb` bundle I/O) |
| `services/voice-local` | Optional offline FastAPI sidecar (`faster-whisper` STT + `kokoro-onnx` streaming TTS) |

</details>

---

## Known Status & Honest Notes

- **`0.2.0-alpha`:** Actively evolving. Core web, server, and desktop IPC paths are hardened and tested (`pnpm test`: 12 files, 66 tests), while live end-to-end voice/TTS quality depends on your API key, quota, network, and browser autoplay permissions.
- **OpenAI TTS deprecation notice:** OpenAI has scheduled legacy `/v1/audio/speech` models (`tts-1`, `tts-1-hd`, `gpt-4o-mini-tts`) to shut down on January 6, 2027. `Synced Story` automatically falls back to browser `speechSynthesis` (`onboundary` word sync) if `/v1/audio/speech` fails.
- **Security model:** Direct BYOK keys stay locally in your browser (`localStorage`) or OS vault on Desktop — never embedded in bundles or logged. Public self-hosts support `INKPAIR_REQUIRE_AUTH=true`, `INKPAIR_ADMIN_KEY`, SHA-256 hashed room tokens with TTL & revocation, `ALLOWED_ORIGINS` checks, and DNS + private-IP/IPv6 SSRF protection. See [`SECURITY.md`](./SECURITY.md) to report vulnerabilities.

## Contributing

Contributions are welcome! Read [`CONTRIBUTING.md`](./CONTRIBUTING.md) and [`CODE_OF_CONDUCT.md`](./CODE_OF_CONDUCT.md) before opening a pull request.

## License

[Apache-2.0](./LICENSE)
