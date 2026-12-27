# muse-canvas · Infinite Canvas

**English** | [简体中文](README.zh-CN.md)

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Runtime: Muse Space](https://img.shields.io/badge/Runtime-Muse%20Space-7c5cff.svg)](https://muse.ai)
[![TypeScript](https://img.shields.io/badge/TypeScript-React%20%2B%20Bun-3178c6.svg)](package.json)

An infinite-canvas workflow app that runs inside [Muse](https://muse.ai)
(a TypeScript Space). Connect text, image, image-generation, video, and skill
nodes into a workflow, hit **Run**, and your own Muse executes it personally —
generating images and video, running skills, writing text — with results
filled back into the node cards. You never leave the canvas, and no external
API key is required.

> **Core idea**: the canvas is not a toolbox that calls external services; it
> is a control deck for your Muse. What you write in a node is a task for
> Muse, and `@[Node name]` references the real output of an upstream node.
> At run time, images are actually passed into the generation tools and text
> is embedded in full — what you see is what gets sent.

## Features

- **Node workflows**: five node types — text / image / image generation /
  video / skill. Drag to connect, pan and zoom, selected node comes to front,
  right-click empty canvas to add a node, every node can have a custom name
  and description. Shift + drag box-selects multiple nodes to move together,
  Backspace deletes the selection; right-click a node card for a menu
  (copy result / download / edit final text / run / delete).
- **@ references to upstream outputs**: write `@[Node name]` in the content
  and it is formatted inline as a small tag with a thumbnail; click an
  upstream output tag to insert the reference at the cursor. At run time it
  expands into the actual upstream output (full text, image files passed in).
  Connected nodes that are not referenced are only attached as background.
- **Results live on the node card**: generated output shows directly on the
  generating node's own card — no separate result card — with a dot-matrix
  breathing animation while generating. Text nodes can be double-clicked to
  edit the final text shown on the card (without touching the template in
  the editor).
- **Run the whole workflow in order**: "Run workflow" (bottom left) executes
  nodes in topological order, skipping completed and pure-resource nodes;
  "Run from start" re-runs everything (with confirmation). It pauses before
  video nodes — confirm the preview first, then run again to generate video.
  Any node failure stops the run with an error; you can stop at any time.
  Upstream edges of the running node show a blue flowing animation so you
  can see where it is.
- **Home screen canvas manager**: the app opens on a home screen — big title,
  a wide "New canvas" card, search, and a grid of recent-canvas cover cards
  (cover from the latest generated image, node count, last-opened time,
  running badge); card menu for rename / export / delete, and workflow JSON
  import right from home. A home icon in the canvas takes you back anytime;
  if a workflow is running, opening the app goes straight to the canvas to
  watch progress instead of bouncing to home.
- **Mobile interaction**: opaque top title bar with canvas content kept clear
  of it, so nodes never cover the title. On phones, tapping a node opens a
  large bottom drawer (about 72% of screen height, full width, unaffected by
  canvas zoom) with icon-only buttons and save/run pinned at the bottom;
  the resource library opened from the drawer layers above it. On desktop,
  selecting a node shows an editor panel below the card (also taller, with
  scrollable content).
- **Built-in resource library**: three categories — outfits / backgrounds /
  poses. Upload directly in the canvas (click to choose / drag & drop /
  paste, multi-select batch), edit code/name/description, delete, search and
  filter. Cards are uniform height with ellipsized text; click a card to put
  the image into a node, click the eye icon at the image's bottom-right for
  the full-size original (prev/next, select directly). Swapping an image
  does not rename the node, so downstream `@references` never break; after a
  swap, downstream nodes reset to pending. **The library ships empty** — all
  images are uploaded by you and stored in your own Muse storage.
- **Result backfill validation**: image/video tasks must return a real media
  file (file-header check); text-only completions are rejected — no more
  "completed but the result is empty".
- **Result copying**: right-click a node to copy — text copies the full final
  text on the card; images copy the actual image to the clipboard (on
  failure it only shows a message, never auto-downloads).
- **Workflow export/import JSON**: export the current canvas from the project
  menu (nodes, edges, content, positions, library references, result text);
  importing restores it into a new canvas, with library images matched back
  by code.
- **Multiple canvases**: create / open / rename / export / import / delete
  from home; refreshing returns to the last opened canvas, with pan/zoom
  viewport saved and restored.

## Install into your Muse

You need a Muse environment that supports TypeScript Spaces (web artifacts).
No API key needed: node execution goes through Muse's own agent task channel,
and image/video generation uses Muse's built-in capabilities.

### Option 1: Send the repo link to your Muse (recommended)

Send this repo's GitHub link to your Muse and say:

> Install this repo as my Space: clone it, put it at
> `~/workspace/ts-spaces/muse-canvas/`, then build and open it.

Muse will clone, install dependencies, and build it; afterwards you can open
"Infinite Canvas" from your Spaces.

### Option 2: Manual placement

```bash
git clone https://github.com/JasonItem/muse-canvas.git
mkdir -p ~/workspace/ts-spaces
cp -r muse-canvas ~/workspace/ts-spaces/muse-canvas
```

The target folder must be named `muse-canvas` (matching the `slug` in
`space.json`). Then tell your Muse to "open Infinite Canvas" or "build
ts-spaces/muse-canvas" and let Muse's builder package and publish it. Don't
publish with `bun run build` yourself — Space building and publishing are
handled by the Muse platform.

**Dependencies**: `@hatch/space-sdk` in `package.json` is the SDK bundled with
the Muse environment (a local `file:/opt/muse/...` path); it is available
automatically when building on a Muse machine and neither needs nor supports
installing from npm. The remaining dependencies (React, TanStack Query,
Drizzle, Zod, Tailwind) are installed by the builder from `package.json`.

## Usage

### Quick start

1. Open "Infinite Canvas" to the home screen: click "New canvas", or click a
   recent-canvas card to enter an existing one (first open comes with a
   sample canvas: prompt → image generation, plus a skill node).
2. Add nodes from the left toolbar, drag the ＋ handles on node sides to
   connect them; write content in nodes and type `@` to reference upstream
   outputs.
3. Click "Run" at a node's bottom-right to run just that node, or
   "Run workflow" at the bottom left to run the whole chain in order.
4. Use "Resource library" on the left to upload your reference images
   (outfits/backgrounds/poses), pick them into image nodes, and connect them
   to generation/video nodes as references.

### Node types

| Node | Purpose |
|---|---|
| Text | Prompts, copy, notes; can be `@referenced` downstream with full text embedded |
| Image | Upload an image or pick from the library; passed as a real reference into downstream generation |
| Image generation | Generates an image from content + referenced images; result fills back into this node's card |
| Video | Generates video from content + referenced first frame/images; whole-workflow runs pause here for confirmation |
| Skill | Runs a Muse skill (see "Custom skills" below) |

"Result" nodes from old workflow JSON are merged back into their generating
node on import.

### Running workflows

- **Run workflow**: executes all pending nodes in topological order, skipping
  completed and pure-resource nodes; pauses before video nodes — confirm the
  preview, then run again to generate video.
- **Run from start**: resets all nodes and re-runs in order; old results are
  only overwritten when their node runs.
- **Single node**: "Run" at each executable node's bottom-right runs only
  that node.
- Node content only needs references + a short task description — don't copy
  upstream output into downstream nodes; reference expansion happens
  server-side at dispatch time.

### Resource library

- Open it from the left toolbar: outfits / backgrounds / poses categories,
  search by code/name/description.
- In the "Upload images" dialog, first choose which library to upload to,
  then click to choose, drag in, or paste (Ctrl+V) images; confirm to batch
  import with auto-generated, editable codes.
- Click a card to put the image into the current image node; click the eye
  icon for the full-size original; small icons at the bottom edit/delete.
- Images live in your own Muse storage (blob); the repo contains no images.

### Export / import

"Export workflow JSON" in the project menu saves the current canvas structure
and content; "Import workflow JSON" restores it into a new canvas (without
overwriting existing ones), matching library images by category + code.
Uploaded/generated image files themselves are not in the JSON; after import,
re-upload them or re-run generation.

### Custom skills

The skill node's options live in the `SKILLS` constant in
`client/src/App.tsx` — add your own skills there:

```ts
{ value: "my-skill", label: "My skill" }
```

Once selected on a node, Muse runs it following that skill's spec; with
nothing selected, it judges from the node content.

## How it works

```
Canvas node ──run──▶ server expands @references ──▶ task dispatched to your Muse
                                                           │ images/video/skills/text
Node card ◀──auto backfill── completeTask ◀────────────────┘
```

The server dispatches the node content (`@references` already expanded: text
embedded, images given as file locations) to your Muse. When done, Muse
fills back text and image/video files through the `completeTask` action and
the canvas refreshes automatically. Image/video backfills go through a media
file-header check; text-only completions are rejected with an error.

## Project structure

```
space.json              Space metadata (slug: muse-canvas)
client/src/App.tsx      Canvas UI (nodes, edges, library dialog, image viewer)
client/src/theme.css    Dark dot-grid canvas theme
server/src/actions.ts   Server actions (canvases/nodes/edges/library/task dispatch & backfill/workflow runs)
server/src/schema.ts    Database schema (canvases / nodes / edges / tasks / library_items / workflow_runs)
drizzle/                Database migrations
```

## Development

```bash
bun install        # dependencies (@hatch/space-sdk requires the Muse environment)
bun run typecheck  # client + server type check
```

Building and publishing are handled by the Muse platform (see "Install");
local `bun run build` is only for checking that packaging passes.

All data lives in your own Muse (canvas database and image blob storage);
the repo contains nobody's canvases, images, prompt templates, or secrets.

## Changelog

### 2026-12-27

- **New home screen**: opens to a home screen managing all canvases — new
  canvas card, search, recent-canvas cover cards (cover image / node count /
  last-opened time / running badge), card menu rename/export/delete, workflow
  import from home; a running canvas opens straight into the canvas to watch
  progress.
- **Node interaction redesign**: `@references` format inline as thumbnail
  tags in the editor; click an output tag to insert at the cursor. Generated
  results live on the node's own card — no separate result card — with a
  dot-matrix animation while generating; text nodes double-click to edit the
  final text on the card.
- **Right-click menu & box select**: right-click a node card for a menu
  (copy result / download / edit final text / run / delete); Shift + drag
  box-selects multiple nodes to move together, Backspace deletes the
  selection; connection handles are no longer hidden behind cards.
- **Mobile**: opaque title bar with canvas content kept clear of it; tapping
  a node opens a ~72%-height bottom drawer with icon-only buttons, and the
  resource library always layers above the drawer; desktop editor panel is
  taller too.
- **Copying & backfill**: image results copy the actual image to the
  clipboard (failure only shows a message, no auto-download); image/video
  tasks must return a real media file — text-only completions are rejected,
  so "completed but empty" no longer happens.
- **Ordered runs**: whole workflows execute in topological order, pausing
  before video nodes to confirm the preview; upstream edges of the running
  node show a blue flowing animation.

### 2026-12-26

- First public release: node workflows (text / image / image generation /
  video / skill), `@references` to upstream outputs, built-in resource
  library (ships empty, upload your own), workflow export/import JSON,
  multiple canvases.

## License

[MIT](LICENSE)
