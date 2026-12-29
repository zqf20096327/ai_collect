<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./apps/web/public/logo-wordmark-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="./apps/web/public/logo-wordmark.svg" />
    <img alt="Inkpair — Realtime Voice AI Whiteboard" src="./apps/web/public/logo-wordmark.svg" width="340" />
  </picture>
</p>

<p align="center">
  <strong>Open-source voice &amp; text AI whiteboard where an AI teammate draws in sync as it explains.</strong><br />
  Zero-install web app, single-container self-host, or local-first with Ollama.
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

Most AI tools dump walls of text or pop static boxes onto a screen. **Inkpair** puts an AI teammate on an infinite whiteboard with a marker in hand: talk live or type, drop a PDF, code file, or Mermaid diagram onto the canvas, and watch it **draw in causal story order right in sync with its voice** — tracing every outline, circling bottlenecks in red pen, proposing draft fixes you can Accept or Dismiss, and never overwriting your locked sketches.

---

## Core Architecture & Features

- **Synced Story (Plan-then-Speak Lockstep):** For typed prompts, walkthroughs, and explanations, Inkpair plans a multi-beat storyboard upfront, **prefetches TTS audio 2 beats ahead** (`gemini-3.8-flash-tts`, OpenAI-compatible `/audio/speech`, or browser `speechSynthesis` with `onboundary` sync), and locks every stroke, arrow, highlight, and SVG polyline directly to **`audio.currentTime`** with a **160 ms pen-anticipation lead** and **calm tripod camera framing** (`suppressAutoFrame` + union-bounds viewport checks). The drawer auto-closes during playback so the full canvas and clickable `Live Captions` strip stay unobstructed.
- **Full-Duplex Live Voice:** Click **Start Voice** for low-latency, bidirectional speech and drawing with **Gemini Live 1** (`gemini-live-1`), **Gemini Live Duplex 1**, or **OpenAI Realtime 2.1 / Mini** — with non-blocking tool execution, instant geometry reservation, and barge-in interruption.
- **Drop-Anything Front Door:** Drag and drop a PDF, Markdown chapter, code file, or image anywhere on the canvas to ingest it into board sources and trigger **Teach me visually** or **Critique this**. Drop a Mermaid flowchart (`.mmd` / `.mermaid`) to render it as a reviewable draft.
- **Point & Ask Deixis Pill:** Select any element(s) to open a floating pill with **Explain**, **Quiz me** (Study lens) / **Critique** (Design lens), and an inline **Ask…** prompt tied directly to your selection.
- **BYOK & 100% Local Stack:** Save your own `GEMINI_API_KEY` or `OPENAI_API_KEY` locally in the browser, or point the Modular Pipeline at **Ollama, llama.cpp, vLLM, Groq, or OpenRouter** plus Whisper / Kokoro / Piper.
- **Fast Canvas2D + Export Handoffs:** 4-layer HiDPI Canvas2D engine (`rbush` spatial culling, dirty-flagged idle rendering, Sketchy & Crisp styles, `perfect-freehand`, markdown tables, math cards, syntax-highlighted code blocks, pinned comments, snap guides, Auto-Tidy LR/TB, `.excalidraw` import, and 4 themes). Export **ADR (`.md`)**, **Study Sheet (`.md`)**, **2× PNG**, **SVG**, **Printable PDF**, **`.wb` bundles**, or **Forkable Links (`?fork=1`)**.

---

## Quick Start

### Option A — Use Online (Zero Install)
Open **[tryinkpair.pages.dev](https://tryinkpair.pages.dev)** and click **Watch Live Demo** with sound on — or add your own API key in **AI & Keys** to run **Synced Story** and **Live Voice** directly in the browser (boards persist offline in IndexedDB).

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
Enable **Developer & MCP Mode** in **Settings**, mint a scoped room token (`viewer`, `commenter`, `drafter`, or `collaborator`), and register the server:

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
    UI["Inkpair Studio UI\n(Synced Story · Point & Ask · Drop Front Door)"]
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
| `Double-click` | Edit node text or arrow label |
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
<summary><strong>Workspace Packages, Desktop Wrapper &amp; Optional Offline Voice Sidecar</strong></summary>

### Optional Offline Voice Sidecar (`services/voice-local`)
Run the local `faster-whisper` STT + `kokoro-onnx` streaming PCM16 TTS sidecar on `:8090` alongside the Docker stack:

```bash
docker compose --profile local-voice up --build
```

### Additional Modes & Desktop Wrapper
- **Workspace modes (`@inkpair/mode-packs`):** `Tutor`, `Architect`, `Facilitator`, `Co-Thinker`, and `Kids Explorer` plus 8 starter templates.
- **Desktop app (`apps/desktop`):** Tauri v2 wrapper with OS icons, runtime probe, and app-scoped `.wb` bundle I/O.

### Full Workspace Packages (13)

| Package | Responsibility |
| :--- | :--- |
| `@inkpair/schema` | Zod contracts for elements, comments, templates, authorship, RBAC, Action Protocol v1, scene graphs |
| `@inkpair/layout-engine` | Relative placement, spiral collision avoidance, port spreading, LR/TB Auto-Tidy, 10 diagram layouts |
| `@inkpair/canvas-engine` | 4-layer Canvas2D engine, perimeter + writing-phase animator, `MoveAnimation`, SVG/PNG/PDF/ADR/Study Sheet/`.wb` exporters, Excalidraw importer |
| `@inkpair/ai-core` | Causal story-order `ActionQueue`, SVG stroke sanitizer, board-first perception prompts, Sources PDF/file extraction, WebAudio PCM scheduler |
| `@inkpair/providers` | `HybridStoryboard` (Synced Story), `GeminiLiveSession`, `OpenAIRealtimeSession`, `ModularPipelineSession`, `<wb-action>` stream parser |
| `@inkpair/mode-packs` | `Tutor`, `Architect`, `Facilitator`, `Co-Thinker`, and `Kids Explorer` modes + 8 starter templates |
| `@inkpair/platform` | `PlatformBridge` abstraction for Web storage/files vs. Desktop OS integration |
| `@inkpair/mcp-server` | Stateless MCP `2026-07-28` JSON-RPC 2.0 handler + `inkpair-mcp` stdio CLI |
| `@inkpair/agent-sdk` | Lightweight TypeScript client SDK for external agents |
| `apps/server` | Single-port Hono API + Hocuspocus Yjs WS (`/collab`), auth, SSRF guards, hashed tokens, `/mcp`, OpenAPI |
| `apps/web` | Zero-install PWA React 19 + Vite flagship studio app |
| `apps/desktop` | Tauri v2 desktop wrapper (icons, runtime probe, local bundle I/O) |
| `services/voice-local` | Optional offline FastAPI sidecar (`faster-whisper` STT + `kokoro-onnx` streaming TTS) |

</details>

---

## Security & Privacy

- Direct BYOK keys stay locally in your browser (`localStorage`) or OS vault on Desktop — never embedded in bundles or logged.
- Public self-hosts support `INKPAIR_REQUIRE_AUTH=true`, `INKPAIR_ADMIN_KEY`, SHA-256 hashed room tokens with TTL & revocation, `ALLOWED_ORIGINS` checks, and DNS + private-IP SSRF protection.
- See [`SECURITY.md`](./SECURITY.md) to report vulnerabilities.

## Contributing

Contributions are welcome! Read [`CONTRIBUTING.md`](./CONTRIBUTING.md) and [`CODE_OF_CONDUCT.md`](./CODE_OF_CONDUCT.md) before opening a pull request.

## License

[Apache-2.0](./LICENSE)
