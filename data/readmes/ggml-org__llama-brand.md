# llama-brand

Official brand assets for **Llama.app** and **llama.cpp**: the logo, the Llama type family, and the colours and core CSS that everything the brand makes is built on, from the web UI to posts, posters and swag.

```
logo/     the icon, the lockups, the covers, app icons and social profiles as SVG, WebP and PNG, plus the logo showcase
fonts/    Llama Sans and Llama Mono, their build scripts and the specimen
css/      the colours, the font faces, and communications' grounds and type scale
readme/   this README's artwork: cards built from the fonts and the colours, and the logo in use, rendered from the Storybook
stories/  the Storybook: the brand and communications, drawn with the files above
BRAND.md  the brand book, written for agents first
```

Install it from npm and import files by path:

```bash
npm i @ggml-org/llama-brand
```

```css
@import '@ggml-org/llama-brand/css/brand.css';
```

```js
import logo from '@ggml-org/llama-brand/logo/svg/lockup/llama/logo-llama-light.svg';
```

---

## Logos

### Llama

| Light | Dark |
|-------|------|
| ![Llama Light](./logo/svg/lockup/llama/logo-llama-light.svg) | ![Llama Dark](./logo/svg/lockup/llama/logo-llama-dark.svg) |

### llama.cpp

| Light | Dark |
|-------|------|
| ![llama.cpp Light](./logo/svg/lockup/llama-cpp/logo-llama-cpp-light.svg) | ![llama.cpp Dark](./logo/svg/lockup/llama-cpp/logo-llama-cpp-dark.svg) |

"Llama" is set in Llama Sans Bold and "llama.cpp" in Llama Mono Bold, always lowercase, with `.cpp` in cinder. The llama.cpp lockup always sits on a neutral ground; only the Llama lockup goes on colour.

### Icon

| Light | Dark |
|-------|------|
| ![Icon Light](./logo/svg/icon/icon-light.svg) | ![Icon Dark](./logo/svg/icon/icon-dark.svg) |

Every icon and lockup also comes on its background (`-bg`), with the icon optically centred.

### Covers

| Light | Dark |
|-------|------|
| ![Llama Cover Light](./logo/svg/cover/llama/cover-llama-light.svg) | ![Llama Cover Dark](./logo/svg/cover/llama/cover-llama-dark.svg) |
| ![llama.cpp Cover Light](./logo/svg/cover/llama-cpp/cover-llama-cpp-light.svg) | ![llama.cpp Cover Dark](./logo/svg/cover/llama-cpp/cover-llama-cpp-dark.svg) |

### App icons and social profiles

| | Light | Dark |
|---|---|---|
| macOS | <img src="./logo/svg/app/apple/macos-1024x1024-light.svg" width="96" alt="macOS app icon, light"> | <img src="./logo/svg/app/apple/macos-1024x1024-dark.svg" width="96" alt="macOS app icon, dark"> |
| X avatar | <img src="./logo/svg/social/x/x-avatar-light.svg" width="96" alt="X avatar, light"> | <img src="./logo/svg/social/x/x-avatar-dark.svg" width="96" alt="X avatar, dark"> |

- **App icons** ([`logo/svg/app/`](./logo/svg/app)): iOS and macOS, Android (adaptive, monochrome and Play), Windows (app icon and tiles), a PWA (regular and maskable) and the web UI's favicons, light and dark.
- **Social profiles** ([`logo/svg/social/`](./logo/svg/social)): avatars and banners for X, LinkedIn and YouTube, at each platform's size and inside its safe area.

Every SVG also comes as a lossless WebP under [`logo/webp/`](./logo/webp) and a PNG under [`logo/png/`](./logo/png), in the same layout. See [`logo/`](./logo) for how the files are built and for the showcase that takes the icon apart.

---

## Using the logo

These images are rendered from the Logo stories in this repository's [Storybook](#storybook) (`npm run export:brand-readme`), so they show the real components. The splash screens come from llama.cpp's Storybook, where Llama Chat draws them.

### How the lockups are built

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./readme/logo/lockup-construction-dark.png">
  <img alt="The Llama and llama.cpp lockups over their guides: the icon's box, the gap after it, the cap height or ascenders the icon centres on, the baseline, and the clear space of half the icon all round" src="./readme/logo/lockup-construction-light.png">
</picture>

The icon is 1.24 times Llama's cap height and centred on its capitals; in llama.cpp it is centred on the ascenders. The gap after the icon is part of the lockup glyph, U+E002, so it never needs measuring. Keep half the icon's height clear all round, with nothing else inside it.

### Typed

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./readme/logo/lockup-typed-dark.png">
  <img alt="Both lockups typed in their fonts" src="./readme/logo/lockup-typed-light.png">
</picture>

Type U+E002 straight before the name, with no space, in Bold. Llama Mono's icon is drawn a little larger, so set llama.cpp at 90% of Llama's size and the two icons match.

### Sizes

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./readme/logo/lockup-sizes-dark.png">
  <img alt="Both lockups at 64, 32, 16 and 12 px" src="./readme/logo/lockup-sizes-light.png">
</picture>

12 px is the smallest either is set at. Below that, use the icon alone.

### Grounds

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./readme/logo/lockup-grounds-dark.png">
  <img alt="Both lockups on white, ink, the day sky and the night sky; llama.cpp only on the neutral ones" src="./readme/logo/lockup-grounds-light.png">
</picture>

Both go on white, the greys and ink. Only Llama goes on colour, the day sky and the night sky.

### Never

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./readme/logo/lockup-never-dark.png">
  <img alt="What the lockups never do: the wrong face, capitals, a space after the icon, distorted, two colours, llama.cpp on colour, effects" src="./readme/logo/lockup-never-light.png">
</picture>

### In context

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./readme/logo/lockup-in-context-dark.png">
  <img alt="The lockups in a site header, an app header, a terminal and a footer" src="./readme/logo/lockup-in-context-light.png">
</picture>

<img alt="llama.cpp's README banner, on ink and on white" src="./readme/logo/banner-llama-cpp.png">

<img alt="The Llama lockup on the day sky and the night sky" src="./readme/logo/banner-llama.png">

A banner is 3:1 with the lockup centred: llama.cpp's on ink or white, Llama's also on llama.app's day and night skies.

### The icon in use

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./readme/logo/icon-glyphs-dark.png">
  <img alt="The icon as a glyph of Llama Sans and Llama Mono: the lockup, in small text and in a headline" src="./readme/logo/icon-glyphs-light.png">
</picture>

Three glyphs carry the icon: U+E002, the lockup; U+E001, at 1.24 times the cap height, for small text and controls; U+E000, at the cap height, for headlines.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./readme/logo/icon-buttons-dark.png">
  <img alt="Buttons that open or download Llama and llama.cpp, with the icon before the label" src="./readme/logo/icon-buttons-light.png">
</picture>

In a button the icon is U+E001 before the label, with a word space after it: no icon slot and no nudging.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./readme/logo/icon-badges-dark.png">
  <img alt="Download badges for macOS, GitHub and GGUF, dark and light" src="./readme/logo/icon-badges-light.png">
</picture>

A download badge carries the icon at the height of its two lines: 48 px high, 40 when compact.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./readme/logo/icon-inline-dark.png">
  <img alt="The icon inline in running text and in a headline" src="./readme/logo/icon-inline-light.png">
</picture>

In running text the icon takes U+E001, in a headline U+E000. It goes before the name it stands for, never in place of a word.

<img alt="The Llama app icon in the macOS menu bar and Dock and in the Windows taskbar and tray, light and dark" src="./readme/logo/icon-in-place.png">

The app icon in the macOS menu bar and Dock, and in the Windows taskbar and tray.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./readme/logo/icon-splash-dark.png">
  <img alt="Splash screens with the icon centred" src="./readme/logo/icon-splash-light.png">
</picture>

While the app opens, the icon alone, centred.

---

## Fonts

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./readme/llama-sans-dark.svg">
  <img alt="Llama Sans: Simple by default, powerful on request, in Regular, Medium, SemiBold and Bold" src="./readme/llama-sans-light.svg" width="800">
</picture>

**Llama Sans** is one variable font from 400 to 700, with an optical size axis from 10 to 36: spaced for interfaces (UI) at 16, tighter for headlines (Display) at its large end and looser for small text under 16, which browsers pick from the font-size.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./readme/llama-mono-dark.svg">
  <img alt="Llama Mono: llama.cpp, a llama-server command and code with ligatures" src="./readme/llama-mono-light.svg" width="800">
</picture>

**Llama Mono** is its monospaced sibling, for code, commands and numbers in columns: every character in one cell, its coding ligatures included.

Both carry the Llama icon as glyphs: U+E000 for headlines, and U+E002, the lockup in one character, typed straight before the name. Llama Sans also has U+E001, the icon at 1.24 times the cap height, for small text and buttons; Llama Mono has no U+E001, and its U+E000 fits one cell, so it also has U+E003, the icon at the cap height like Llama Sans's U+E000. Both are under the SIL Open Font License 1.1. See [`fonts/`](./fonts) for the details, the builds and the specimen.

---

## Colours

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./readme/colours-dark.svg">
  <img alt="The brand's colours: ink, light, sand, cinder and the day and night skies" src="./readme/colours-light.svg" width="800">
</picture>

Grounds stay neutral as a rule: the logo's ink and light, paper and sand. Cinder is the one accent: the `.cpp` of the llama.cpp logotype, and a mark on a detail. The colours are for shapes, figures and accents, never for status.

| | Name | Token | Value |
|---|---|---|---|
| <img src="./readme/swatches/brand-ink.svg" width="20" height="20" alt=""> | Ink | `--brand-ink` | `#111111` |
| <img src="./readme/swatches/brand-light.svg" width="20" height="20" alt=""> | Light | `--brand-light` | `#fafafa` |
| <img src="./readme/swatches/sand-50.svg" width="20" height="20" alt=""> | Sand 50 | `--sand-50` | `#f7f3ec` |
| <img src="./readme/swatches/sand-100.svg" width="20" height="20" alt=""> | Sand 100 | `--sand-100` | `#efe9df` |
| <img src="./readme/swatches/sand-900.svg" width="20" height="20" alt=""> | Sand ink | `--sand-900` | `#2b2620` |
| <img src="./readme/swatches/art-cinder.svg" width="20" height="20" alt=""> | Cinder | `--art-cinder` | `#ee6c1e` |
| <img src="./readme/swatches/art-cinder-light.svg" width="20" height="20" alt=""> | Cinder light | `--art-cinder-light` | `#f3c1ab` |
| <img src="./readme/swatches/art-day-sky.svg" width="20" height="20" alt=""> | Day sky | `--art-day-sky` | `#8fbde5` |
| <img src="./readme/swatches/art-night-sky.svg" width="20" height="20" alt=""> | Night sky | `--art-night-sky` | `#1b3659` |

The day sky and the night sky also come as gradient grounds (`--gradient-day-sky`, `--gradient-night-sky`), from llama.app's light and dark hero. The greys are Tailwind's neutral scale plus four in-between steps (`--neutral-0` to `--neutral-950`). [`css/colors.css`](./css/colors.css) has every value, in OKLCH.

---

## CSS

```
css/brand.css            everything below, in one import
css/colors.css           the colours above, as custom properties on :root
css/fonts.css            @font-face for Llama Sans and Llama Mono, and --font-sans and --font-mono
css/communications.css   the grounds and the type scale for posts, posters, boards and other visual assets
```

Communications measure everything in `--u`, a 24th of the format's short side (45px on a 1080 × 1080 post), which the layout sets. A piece takes `.ground` and one of `.ground-light`, `.ground-dark`, `.ground-sand`, `.ground-day` or `.ground-night`, which set its background and inks (`--p-ink`, `--p-muted`, `--p-line` and the rest). Its text takes the type scale: `.t-label`, `.t-body`, `.t-lede`, `.t-headline`, `.t-display`, `.t-figure` and `.t-mono`.

The llama.cpp web UI's design system builds on the same colours, with the same names, and adds what only an interface needs: status colours, translucent whites and blacks, and its type, length and radius scales.

---

## Storybook

The brand is drawn in a Storybook with its own files and the components Llama Chat is built from ([`@ggml-org/llama-ui`](https://www.npmjs.com/package/@ggml-org/llama-ui)): the logo (its geometry, lockups, usage and every file to download), Llama Sans and Llama Mono, the colours, and how posts, posters, store screenshots, release images, link previews and swag are put together. [`BRAND.md`](./BRAND.md) is the brand book for agents, and the Storybook is the source of truth it points to.

```bash
npm ci
npm run storybook            # on port 6006
npm run test:ui              # every story, in a headless browser
npm run export:brand-readme  # this README's artwork, into readme/
npm run export:design-system # the Llama design system for Claude, into design-system-export/
npm run export:ms-spotlight  # the Microsoft Store Spotlight and AI Hub pictures, into design-exports/ (Storybook running)
```

Where a page shows Llama Chat itself (the mood board's chat, the store screenshots' scenes), it is an image of the real app, captured in [llama.cpp's Storybook](https://github.com/ggml-org/llama.cpp/tree/master/ui/apps/chat). The reasons behind the products, Philosophy, are there too, next to the apps.

Every change on master is checked, tested and built by the Storybook workflow, and the build is published to the Hugging Face Space [ggml-org/llama-brand-storybook](https://huggingface.co/spaces/ggml-org/llama-brand-storybook). The workflow needs an `HF_TOKEN` secret with write access to it.

---

## License

The logo assets are licensed under CC BY-NC 4.0, see [`LICENSE`](./LICENSE).

Distributions, packagers, and anyone referring to the project should read [`BRAND-USAGE.md`](./BRAND-USAGE.md), which grants the permissions that use needs.

The CSS in [`css/`](./css) is under the MIT License, see [`css/LICENSE`](./css/LICENSE), so software can ship its colours and stylesheets under its own licence. The fonts are released under the SIL Open Font License 1.1, see [`fonts/OFL.txt`](./fonts/OFL.txt). The Llama icon they carry at U+E000 to U+E003 stays under the logo licence above.
