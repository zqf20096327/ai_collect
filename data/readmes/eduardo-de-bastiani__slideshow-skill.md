<div align="center">
  <img src="https://raw.githubusercontent.com/eduardo-de-bastiani/slideshow-skill/128d968fa1681b363bafdfbc70bc32016a7f3b20/docs/previews/logo-dark.webp#gh-dark-mode-only" width="160" alt="">
  <img src="https://raw.githubusercontent.com/eduardo-de-bastiani/slideshow-skill/128d968fa1681b363bafdfbc70bc32016a7f3b20/docs/previews/logo-light.webp#gh-light-mode-only" width="160" alt="">
  <h1>Slideshow</h1>

[![HOL Guard](https://hol.org/api/registry/badges/plugin?slug=eduardo-de-bastiani%2Fslideshow-skill&metric=release&format=svg)](https://hol.org/registry/plugins/eduardo-de-bastiani%2Fslideshow-skill?utm_source=hol_marketplace&utm_medium=plugins_badge&utm_campaign=plugins&utm_content=eduardo-de-bastiani%2Fslideshow-skill&ref=plugin-author-6aab6c7c)

  <p>An agent skill for building and editing standalone HTML slide decks. <a href="skills/slideshow/SKILL.md">Read the skill</a></p>
</div>

Stuck on a class presentation? Drowning in quarterly numbers? Need to explain something tricky in five minutes? Give Slideshow your notes, outline, or data, and tell it who’s in the room.

## Install

Install for Claude Code, Codex, Antigravity CLI, or another [supported agent](https://github.com/vercel-labs/skills/blob/main/docs/agents.md).

```sh
npx skills add eduardo-de-bastiani/slideshow-skill
```

## Usage

Pretty simple. Ask your agent to use Slideshow. If your agent supports skill slash commands, type `/slideshow`.

## Slide decks created with the Slideshow skill

Download a standalone HTML file to present offline or share it with your agent as a reference.

<p align="center">
  <picture>
    <source media="(prefers-reduced-motion: reduce)" srcset="https://raw.githubusercontent.com/eduardo-de-bastiani/slideshow-skill/128d968fa1681b363bafdfbc70bc32016a7f3b20/docs/previews/subsea-grid.webp">
    <img src="https://raw.githubusercontent.com/eduardo-de-bastiani/slideshow-skill/128d968fa1681b363bafdfbc70bc32016a7f3b20/docs/previews/subsea-grid.gif" width="880" alt="Six slides on subsea cable repair showing a cable break, cable layers, a backup route, simulated traffic recovery, the repair sequence, and a ship lifting the cable.">
  </picture>
</p>

<p align="center">Example deck on subsea cable repair. <a href="assets/subsea-cable-repair.html">Standalone HTML</a></p>

<p align="center">
  <picture>
    <source media="(prefers-reduced-motion: reduce)" srcset="https://raw.githubusercontent.com/eduardo-de-bastiani/slideshow-skill/128d968fa1681b363bafdfbc70bc32016a7f3b20/docs/previews/orbit-grid.webp">
    <img src="https://raw.githubusercontent.com/eduardo-de-bastiani/slideshow-skill/128d968fa1681b363bafdfbc70bc32016a7f3b20/docs/previews/orbit-grid.gif" width="880" alt="Six slides showing how a satellite reaches a higher circular orbit with two burns and a coast along an elliptical path.">
  </picture>
</p>

<p align="center">Example deck on how a satellite changes orbit. <a href="assets/satellite-orbits.html">Standalone HTML</a></p>

<p align="center">
  <picture>
    <source media="(prefers-reduced-motion: reduce)" srcset="https://raw.githubusercontent.com/eduardo-de-bastiani/slideshow-skill/128d968fa1681b363bafdfbc70bc32016a7f3b20/docs/previews/quarter-grid.webp">
    <img src="https://raw.githubusercontent.com/eduardo-de-bastiani/slideshow-skill/128d968fa1681b363bafdfbc70bc32016a7f3b20/docs/previews/quarter-grid.gif" width="880" alt="Six slides reviewing a fictional game studio’s quarterly revenue, player trends, gross margins, and decisions for the next quarter.">
  </picture>
</p>

<p align="center">Example deck on quarterly results at a game studio. <a href="assets/quarterly-results.html">Standalone HTML</a></p>

<p align="center">
  <picture>
    <source media="(prefers-reduced-motion: reduce)" srcset="https://raw.githubusercontent.com/eduardo-de-bastiani/slideshow-skill/128d968fa1681b363bafdfbc70bc32016a7f3b20/docs/previews/memory-grid.webp">
    <img src="https://raw.githubusercontent.com/eduardo-de-bastiani/slideshow-skill/128d968fa1681b363bafdfbc70bc32016a7f3b20/docs/previews/memory-grid.gif" width="880" alt="Six slides showing how malloc finds and splits free blocks, how free makes a block available again, and how fragmentation limits contiguous space.">
  </picture>
</p>

<p align="center">Example deck on memory allocation in C. <a href="assets/memory-allocation.html">Standalone HTML</a></p>

All decks were made with Slideshow skill and Gemini 4 Neon High.

## Features

- One HTML file that plays offline.
- Clean layouts that fit projectors and wide screens.
- Slide builds you can step through with a keyboard, mouse, or clicker.
- Motion with reduced-motion support and [guidance for embedded demos](skills/slideshow/references/demo-video.md).
- Targeted edits that preserve your manual changes. The [optional patch helper](skills/slideshow/scripts/patch_html.py) uses Python 3.8+.

## License and credits

[MIT](LICENSE). The visual review draws on [Taste Skill](https://github.com/Leonxlnx/taste-skill) by Leonxlnx and [Unslop](https://heydamir.design/unslop) by Damir Sokolovsky.
