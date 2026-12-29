<h1 align="center">
  <picture>
    <source media="(prefers-reduced-motion: reduce)" srcset="docs/brand/hero.jpg">
    <source type="image/avif" srcset="docs/brand/hero.avif">
    <img src="docs/brand/hero.jpg" width="100%" alt="OpenKrea. A painter pushes a wide broom across a white floor and the blue stroke behind it is a real sea with waves and a small boat.">
  </picture>
</h1>

<p align="center">
  Draw, animate and build reusable image workflows in OpenKrea, an open-source browser studio by ImagineArt.
</p>

<div align="center">

[![Build](https://img.shields.io/github/actions/workflow/status/imagine-art/OpenKrea/pages.yml?branch=main&label=build&style=flat-square)](https://github.com/imagine-art/OpenKrea/actions/workflows/pages.yml)
[![Latest release](https://img.shields.io/github/v/release/imagine-art/OpenKrea?display_name=tag&color=1C7DFF&style=flat-square)](https://github.com/imagine-art/OpenKrea/releases/latest)
[![License Apache 2.0](https://img.shields.io/badge/license-Apache_2.0-1C7DFF?style=flat-square)](LICENSE)
[![Join Discord](https://img.shields.io/badge/Discord-Join-5865F2?style=flat-square&logo=discord&logoColor=white)](https://discord.gg/ETFn9MzWvG)

[**Open the studio**](https://imagine-art.github.io/OpenKrea/) &nbsp; · &nbsp; [**Download**](https://github.com/imagine-art/OpenKrea/releases/latest) &nbsp; · &nbsp; [**Docs**](docs/)

</div>

[![Realtime canvas with a drawing of poppies on the left and its live print preview on the right](docs/screens/preview/realtime-1440.jpg)](https://imagine-art.github.io/OpenKrea/#realtime)

## What you can make

| [Animated titles](https://imagine-art.github.io/OpenKrea/#motion-studio) | [Image workflows](https://imagine-art.github.io/OpenKrea/#graph) |
| --- | --- |
| ![ROAM title and keyframes in Motion Studio](docs/screens/preview/motion-studio-1440.jpg) | ![A cyanotype filter between an image input and its output](docs/screens/preview/graph-1440.jpg) |
| Move text over a photo with keyframes. | Connect filters and reuse the graph on new images. |
| **[Short clips](https://imagine-art.github.io/OpenKrea/#video-editor)** | **[Vector artwork](https://imagine-art.github.io/OpenKrea/#vectorize)** |
| ![A keeper in a yellow coat beside a lighthouse in a storm, with trim and color controls](docs/screens/preview/video-editor-open-1440.jpg) | ![A flower illustration with color and detail controls](docs/screens/vectorize.jpg) |
| Trim a shot, adjust the color and add a caption. | Trace a drawing and download an SVG. |

## Made with ImagineArt

![Picture wall with giant paper flowers, a man in a poppy print suit, a floating wooden studio, dyed cloth drying in a mountain valley, a red ankle boot, a silk banner over a black beach, a dragon kite above a desert road, a drawing class under a whale skeleton, a profile with long braids and tents lit under the Milky Way](docs/brand/gallery.webp)

We made these pictures with [ImagineArt](https://www.imagine.art/) from our own prompts. All 16 are in the [app gallery](docs/media-sources.md), ready to edit, animate or add to a workflow.

## Quick start

[Open Realtime](https://imagine-art.github.io/OpenKrea/#realtime), choose **Use browser filters** if prompted, then **Examples → Poppies**. Paint with **B**, try **Riso** and choose **Export → Preview** to download a PNG. To keep the layers, use **Project → Download editable project**.

[Try four example projects](examples/README.md) or [find a tool in the manual](docs/tools/README.md). The studio saves your work in the current browser profile and site. Download a copy before switching computers or moving to the local app.

**Download** the [latest release](https://github.com/imagine-art/OpenKrea/releases/latest) for macOS, Windows or Linux. Extract the folder and open **Start OpenKrea**. Keep the launcher window open while you work.

**Run from source** with Git, Node.js 22.23 or newer and npm.

```sh
git clone https://github.com/imagine-art/OpenKrea.git
cd OpenKrea && npm ci
npm run dev
```

Open the address printed in your terminal. For **Docker**, run `docker compose up --build` from the repository root and open `http://127.0.0.1:8080/`. Both serve the browser studio. See [self-hosting](docs/self-hosting.md) to connect a runner.

Prefer a small canvas to build on? Try [Sketch](apps/sketch/README.md), a separate app where the preview follows every stroke.

## What runs where

| Task | In the browser | With a local model | With a provider key |
| --- | --- | --- | --- |
| Images | Draw, edit, remove backgrounds and generate pixel art | Generate and redraw with ComfyUI | Generate from text with ImagineArt, fal or Replicate |
| Video | Animate layers, trim clips and render sequences | Generate clips with Wan in ComfyUI | Submit supported media jobs to fal |
| Workflows | Connect filters, captions and outputs | Add a local image step | Review each hosted image prompt before sending |

Browser models may download files on first use. The [local runner](docs/local-models.md) connects to separately installed models and keeps [provider keys](docs/api-keys.md) on your computer.

## Models and rates

ImagineArt makes OpenKrea. [Compare every model and its price](https://imagine-art.github.io/OpenKrea/#rates) in the app, with ImagineArt first and the other providers from the lowest price up. Local generation has no provider fee. Providers set the final charge.

<!-- openkrea-rates -->
Ten lowest ImagineArt rates for one 1K image on 2026-12-29, in US dollars. A dash means no matching public quote was found.

| Model | ImagineArt · Official | Other providers at 1K |
| --- | ---: | --- |
| GPT Image 2.5 Flare | $0.012 | — |
| GPT Image 2.5 Sunburst | $0.012 | — |
| Seedream 5.0 Flash | $0.018 | — |
| Seedream 5.5 | $0.018 | fal $0.03 |
| Grok Imagine 2.0 | $0.021 | — |
| Nano Banana 2.1 | $0.024 | fal $0.0396 |
| GPT Image 2.6 Flare | $0.042 | — |
| GPT Image 2.6 Sunburst | $0.042 | — |
| Nano Banana 3 | $0.045 | — |
| GPT Image 2 | $0.048 | — |
<!-- /openkrea-rates -->

## How it is built

```mermaid
flowchart LR
  Studio[Browser studio] <--> Files[(IndexedDB)]
  Studio --> Export[File downloads]
  Studio -->|Optional pairing| Runner[Local Node.js runner]
  Runner --> Local[Local models]
  Runner -->|Approved jobs| API[Provider APIs]
```

Read the [architecture guide](ARCHITECTURE.md) or explore the [runner API](docs/api.md).

### Built on

Thanks to [Konva](https://konvajs.org/) for the canvas, [Drawflow](https://github.com/jerosoler/Drawflow) for the node editor and [WaveSurfer.js](https://wavesurfer.xyz/) for audio editing. See [third-party notices](THIRD_PARTY_NOTICES.md) for more credits.

## Roadmap

Follow [work in progress](ROADMAP.md) and see what shipped in the [changelog](CHANGELOG.md).

## Contributing

[Set up a development copy](CONTRIBUTING.md), add a tool or suggest a [feature or model](https://github.com/imagine-art/OpenKrea/issues/new/choose).

## Community

Join [Discord](https://discord.gg/ETFn9MzWvG) to share a project or [get help](SUPPORT.md). Please follow the [code of conduct](CODE_OF_CONDUCT.md) and [report security issues privately](SECURITY.md).

## License

OpenKrea is licensed under [Apache 2.0](LICENSE). Sample photos, fonts and models have [their own terms](docs/media-sources.md).
