<h1 align="center">
  <picture>
    <source media="(prefers-reduced-motion: reduce)" srcset="docs/brand/hero.jpg">
    <source type="image/avif" srcset="docs/brand/hero.avif">
    <img src="docs/brand/hero.jpg" width="100%" alt="OpenHiggsfield. A night film shoot in the desert: a whole motel room hangs from a crane with water pouring from its floor while a small crew films it.">
  </picture>
</h1>

<p align="center">Plan shots, edit photos and cut video in ImagineArt’s open-source browser studio.</p>

<p align="center">
  <a href="https://github.com/imagine-art/OpenHiggsfield/actions/workflows/pages.yml"><img alt="Pages build" src="https://img.shields.io/github/actions/workflow/status/imagine-art/OpenHiggsfield/pages.yml?branch=main&amp;label=pages%20build"></a>
  <a href="https://github.com/imagine-art/OpenHiggsfield/releases/latest"><img alt="Latest release" src="https://img.shields.io/github/v/release/imagine-art/OpenHiggsfield?color=d1fe17"></a>
  <a href="LICENSE"><img alt="Apache 2.0 licence" src="https://img.shields.io/badge/licence-Apache_2.0-d1fe17"></a>
  <a href="https://discord.gg/ETFn9MzWvG"><img alt="Join the Discord" src="https://img.shields.io/badge/Discord-Join-5865F2?logo=discord&amp;logoColor=white"></a>
</p>

<p align="center">
  <strong><a href="https://imagine-art.github.io/OpenHiggsfield/">Open the studio</a> &nbsp; · &nbsp; <a href="https://github.com/imagine-art/OpenHiggsfield/releases/latest">Download</a> &nbsp; · &nbsp; <a href="docs/">Docs</a></strong>
</p>

[![Editing Room with a mint green car at a petrol station and controls for colour, focus and camera motion](docs/screens/preview/editing-room-tool-moments-1440.jpg)](https://imagine-art.github.io/OpenHiggsfield/#/editing-room?tool=moments)

## What you can make

| [![Film references in Cinema Studio](docs/screens/preview/cinema-1440.jpg)](https://imagine-art.github.io/OpenHiggsfield/#/cinema) | [![White horses gallop through a hotel corridor, with camera move and strength controls beside them](docs/screens/preview/motion-1440.jpg)](https://imagine-art.github.io/OpenHiggsfield/#/motion) |
| --- | --- |
| [**Short films**](https://imagine-art.github.io/OpenHiggsfield/#/cinema) · Plan a scene shot by shot. | [**Moving photos**](https://imagine-art.github.io/OpenHiggsfield/#/motion) · Add a slow push into a still. |
| [![A portrait crop over a wide video frame](docs/screens/preview/reframe-1440.jpg)](https://imagine-art.github.io/OpenHiggsfield/#/reframe) | [![Title and animation controls in Motion Design](docs/screens/preview/motion-design-1440.jpg)](https://imagine-art.github.io/OpenHiggsfield/#/motion-design) |
| [**Vertical clips**](https://imagine-art.github.io/OpenHiggsfield/#/reframe) · Crop a wide shot for a phone. | [**Animated titles**](https://imagine-art.github.io/OpenHiggsfield/#/motion-design) · Make a title or logo move. |

[Try an editable project](examples/README.md) or [browse the desktop and phone screens](https://imagine-art.github.io/OpenHiggsfield/screen-guide/).

## Made with ImagineArt

![Picture wall with a double-decker bus driving through the sea, white horses in a hotel corridor, a knight in a boat inside a flooded cathedral, a man floating among oranges, a dinner party on the ceiling, a round violet gate in the snow, a lighthouse in a storm, a coat made of red umbrellas, an astronaut watering a sunflower, a dancer in gold silk under water, a heron stepping out of a drawing and a stag beside a chandelier](docs/brand/gallery.webp)

We made these pictures with [ImagineArt](https://www.imagine.art/) from our own prompts, and the clips with Happy Wan. They are the covers and samples in the browser studio. [Read every prompt](browser-studio/docs/preview-media.json).

## What runs where

| Setup | What you can make |
| --- | --- |
| [In your browser](docs/getting-started.md) | Cut a video, retouch a photo, draw pixel art or generate a voiceover with Kokoro. |
| [With a local model](docs/local-model.md) | Pair ComfyUI to generate images with Z-Image Turbo or run a video workflow on your GPU. |
| [Full studio on your own server](studio/README.md) | Run the complete Next.js studio with your own library, database, ComfyUI workflows and teams. Developer preview. |
| [With a provider key](docs/provider.md) | Send a prompt or reference image to a supported model. The provider charges your account. |

## Quick start

**In the browser** · Open [Moments](https://imagine-art.github.io/OpenHiggsfield/#/editing-room?tool=moments) and choose **Use sample** on an empty timeline. Drag the ends of an effect to change its timing. Compare **Original** and **Edited**, then choose **Export** to download the movie.

Projects stay in this browser. To keep the cuts and source media together, choose **Edits → Share or import timeline → Save editable timeline**.

**On your computer** · [Download the launcher](https://github.com/imagine-art/OpenHiggsfield/releases/latest) for macOS, Windows or Linux, unzip it and follow the [setup guide](runtime/README.md).

**From source** · Use Node.js 22.18 or later and npm.

```sh
git clone https://github.com/imagine-art/OpenHiggsfield.git
cd OpenHiggsfield/browser-studio
npm ci --ignore-scripts && npm start
```

For the full studio, follow [its own quick start](studio/README.md#quick-start). It needs pnpm and more setup.

**With Docker** · Run `docker compose up --build` from the repository root and open `http://127.0.0.1:8080/`. See [self-hosting](docs/self-hosting.md) for port settings and static hosting.

**Storyboard app** · To plan shots, takes and continuity in a small separate app, try [Storyboard](apps/storyboard/README.md).

## Models and rates

ImagineArt makes OpenHiggsfield. Browser tools and local models have no per-request service fee. To use a paid model, open **Sources**, choose a provider and connect [your own key](docs/provider.md).

[Compare every model and its price](https://imagine-art.github.io/OpenHiggsfield/#/rates) in the app, with ImagineArt first and the other providers from the lowest price up. Providers set the final charge.

<!-- rates:start -->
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
<!-- rates:end -->

## How it is built

```mermaid
flowchart LR
    Studio[Browser studio] <--> Library[(IndexedDB)]
    Studio --> Tools[Browser tools]
    Studio --> Runner[Local runner]
    Runner --> ComfyUI
    Studio --> Provider[Provider API]
    Runner --> Provider
```

The [architecture guide](ARCHITECTURE.md) follows a job from the editor to the library. The [API guide](docs/api.md) covers pairing and local requests.

## Built on

Thanks to the teams behind React and Vite for the web app, Yjs for shared canvases and ComfyUI for local generation. See [third-party notices](THIRD_PARTY_NOTICES.md) for credits and licences.

## Roadmap

Read the [changelog](CHANGELOG.md) for shipped work and the [roadmap](ROADMAP.md) for proposed improvements to export, project sharing and accessibility.

## Contributing

[Set up the project](CONTRIBUTING.md) to improve a tool or add a model. Please follow the [code of conduct](CODE_OF_CONDUCT.md) and [report security issues privately](SECURITY.md).

## Community

[Join Discord](https://discord.gg/ETFn9MzWvG), [get help](SUPPORT.md) or [report a bug](https://github.com/imagine-art/OpenHiggsfield/issues/new?template=bug.yml).

## Licence

OpenHiggsfield uses the [Apache License 2.0](LICENSE). Model weights have their own terms.
