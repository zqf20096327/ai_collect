<div align="center">

# Code2Omni

**One Language, One Timeline, Multiple Modalities.**

[Project page](https://lucy-0207.github.io/Code2Omni/index.en.html) · [Interactive demos](https://lucy-0207.github.io/Code2Omni/enables.en.html) · [Quick start](#how-to-use-it) · [简体中文](README.zh-CN.md)

</div>

**Code2Omni is a multimodal creation Skill.** A unified SVG representation and shared timeline bring images, animation, speech, music and sound effects together for creation, conversion and editing. Load the Skill into an existing model; no Code2Omni-specific training is needed.

## Featured work

<p align="center"><a href="https://lucy-0207.github.io/Code2Omni/media/ode-en-master-1080p.mp4"><img width="86%" src="skills/code2omni/assets/examples/showcase/symphony/cover.jpg" alt="Inside an orchestra — Ode to Joy"></a><br><b>Inside an orchestra — Ode to Joy</b></p>

[Full 60 s film · 1080p](https://lucy-0207.github.io/Code2Omni/media/ode-en-master-1080p.mp4) · [Interactive timeline](https://lucy-0207.github.io/Code2Omni/enables.en.html#concert) · [Editable SVG](skills/code2omni/assets/examples/showcase/symphony/scene.zh.svg) · [Example sources](skills/code2omni/assets/examples/showcase/README.md)

The concert illustrates narration, instrumental cues and camera events on a shared timeline. The finished film uses Blender for visual finishing; the bundled editable score is the original native scene.

<table>
<tr>

<td width="33%" align="center" valign="top"><a href="https://lucy-0207.github.io/Code2Omni/works.en.html#typewriter"><img width="100%" src="skills/code2omni/assets/examples/showcase/typewriter/cover.jpg" alt="The mechanism behind a typewriter key"><br><b>How a typewriter prints a letter</b></a><br><a href="https://lucy-0207.github.io/Code2Omni/works.en.html#typewriter">Interactive demo ↗</a></td>
<td width="33%" align="center" valign="top"><a href="https://lucy-0207.github.io/Code2Omni/enables.en.html#sewing"><img width="100%" src="skills/code2omni/assets/examples/showcase/lockstitch/cover.jpg" alt="A rotary hook catching a loop of red thread"><br><b>How a stitch is made</b></a><br><a href="https://lucy-0207.github.io/Code2Omni/enables.en.html#sewing">Interactive demo ↗</a></td>
<td width="33%" align="center" valign="top"><a href="https://lucy-0207.github.io/Code2Omni/enables.html"><img width="100%" src="skills/code2omni/assets/examples/showcase/singing-postcard/cover.jpg" alt="A singing postcard"><br><b>A singing postcard</b></a><br><a href="skills/code2omni/assets/examples/showcase/singing-postcard/scene.svg">Editable source ↗</a></td>
</tr>
</table>

[More examples, editable sources and production notes](skills/code2omni/assets/examples/showcase/README.md)

## What you can do

Code2Omni has two main workflows: **generate** new content or **convert** existing material into editable SVG.

### Generate

- **Image**: Create editable static SVG illustrations with structured graphic objects and layers. [Image](skills/code2omni/references/generate/image.md)
- **Video**: Generate silent animation using native SVG motion in 2D, or 3D scenes and cameras for spatial movement, with custom drawing modules for complex forms. [Video](skills/code2omni/references/generate/video.md) · [3D](skills/code2omni/references/generate/cinema.md) · [Custom drawing](skills/code2omni/references/generate/authored.md)
- **Audio**:
  - **Narration**: Turn a script into Mandarin speech with locally synthesized MDCT audio frames, retaining word positions, phrasing and level controls. [Narration](skills/code2omni/references/generate/narration.md) · [MDCT speech frames](skills/code2omni/references/generate/speech.md)
  - **Sound effects and music**: Arrange ambient sounds, action effects, rhythms and music with explicit timing and parameters. [Sound effects and music](skills/code2omni/references/generate/music-sound.md)
- **Audiovisual content**: Describe visual content, narration, sound effects and music in a single SVG with one shared timeline, expressing dependencies between spoken words, notes and visual actions. [Audiovisual authoring](skills/code2omni/references/generate/audiovisual.md) · [Shared timeline](skills/code2omni/references/shared/sync.md)

Video and audiovisual creation include captions by default; they can be disabled. Choose [Direct or Directed mode](skills/code2omni/references/generate/directing.md) and consult [visual design guidance](skills/code2omni/references/shared/art.md) when needed.

### Convert

- **Audio → SVG**: Encode existing recordings into playable audio SVG. Encoding is lossy; retain the original recording. [Recording conversion](skills/code2omni/references/convert/audio.md)
- **Image → SVG**: Redraw an image as structured, editable graphic objects rather than embedding a raster image in an SVG container. [Image redraw](skills/code2omni/references/convert/image.md)
- **Score → playable SVG**: Read MusicXML or transcribe notes and durations from score images or PDFs to produce a playable score. Redraw the layout if only visual reproduction is needed. [Score conversion](skills/code2omni/references/convert/score.md)
- **Video → editable scene**: Reserved for future work. Automatic reconstruction of an editable scene from a finished video is not implemented.

**Edit and reuse**: Change colors, motion, speech rate or volume, replace music or reuse a scene. Linked events stay aligned through explicit timing references. [Edit, verify and export](skills/code2omni/references/shared/review.md)

Images and converted assets are saved as **SVG**, audio as **WAV**, and video or audiovisual works retain the source SVG and playable HTML; [MP4 export](skills/code2omni/references/shared/review.md) is also supported. Custom-drawn scenes include the drawing module, necessary assets and MP4 for local reproduction.

## How to use it

These steps use Codex. Install Node.js 22.13 or later; the browser preview does not require npm project dependencies. MP4 export additionally requires FFmpeg and sharp, and native 3D export requires a C++17 compiler.

### 1. Install in your project

From the target project root:

```sh
git clone https://github.com/SenseTime-FVG/Code2Omni.git Code2Omni
mkdir -p .agents/skills
test ! -e .agents/skills/code2omni && cp -R Code2Omni/skills/code2omni .agents/skills/code2omni
```

If you already have a repository archive, place its complete `skills/code2omni/` directory at `.agents/skills/code2omni/` with `SKILL.md` directly inside it. Try the bundled example first:

```sh
SKILL=.agents/skills/code2omni
node "$SKILL/scripts/omni.mjs" preview "$SKILL/assets/examples/showcase/typewriter/scene.zh.svg" -o typewriter.html
```

Open the HTML in a browser. No API key is required for this preview.

### 2. Describe what you want to make

Start a new Codex session in that project. Give the subject and duration, describe how the visuals and sound should work together, and specify the files you want.

> Use Code2Omni to make a 15-second animation explaining how a typewriter prints a letter.
>
> Show the T key going down, then follow the typebar in slow motion. The instant it hits the ribbon, play a crisp click and reveal the letter T on the paper.
>
> Add English captions. Give me an HTML preview I can play in a browser and the editable SVG source.

### 3. Preview and revise

Open the generated HTML in a browser and press play. In the same conversation, describe what to change and what to keep.

> Make the typebar take half a second longer to rise. Keep the click and the printed T in sync with the impact. Leave the captions at their original times.

Keep the SVG file for future edits. When you’re ready to share the film, ask Codex to [export an MP4](skills/code2omni/references/shared/review.md).

## Code structure

```
README.md
README.zh-CN.md
LICENSE
THIRD_PARTY.md
skills/code2omni/
  SKILL.md          # Model-facing authoring entry point
  references/       # Creation, conversion, sync and editing guides
  assets/
    examples/       # Curated works and editable sources
    conversions/    # Conversion inputs
    style-guides/   # Visual design references
    upstream/       # Optional rendering engines
  scripts/
    omni.mjs        # Standalone compiler, renderer and exporter
    cinema/         # Native 3D components
    regression.mjs # Offline regression checks
    fixtures/      # Technical test data
  LICENSE
  THIRD_PARTY.md
  licenses/         # Dependency and material notices
```

Run `node skills/code2omni/scripts/regression.mjs` from the repository root to verify timing and mixing.

## Contributors

<table>
  <tr>
    <td align="center" width="140">
      <a href="https://github.com/Lucy-0207"><img src="https://avatars.githubusercontent.com/u/122145680?v=4&amp;s=192" width="96" height="96" alt="Lucy-0207"/></a><br/>
      <a href="https://github.com/Lucy-0207">Lucy-0207</a>
    </td>
    <td align="center" width="140">
      <a href="https://github.com/JeffLu123456"><img src="https://avatars.githubusercontent.com/u/91300594?v=4&amp;s=192" width="96" height="96" alt="JeffLu123456"/></a><br/>
      <a href="https://github.com/JeffLu123456">Lu Jiefan</a>
    </td>
    <td align="center" width="140">
      <a href="https://github.com/guohewei"><img src="https://avatars.githubusercontent.com/u/76649774?v=4&amp;s=192" width="96" height="96" alt="guohewei"/></a><br/>
      <a href="https://github.com/guohewei">guohewei</a>
    </td>
    <td align="center" width="140">
      <a href="https://github.com/tongwwt"><img src="https://avatars.githubusercontent.com/u/69008673?v=4&amp;s=192" width="96" height="96" alt="tongwwt"/></a><br/>
      <a href="https://github.com/tongwwt">tongwwt</a>
    </td>
  </tr>
</table>


[Project page](https://lucy-0207.github.io/Code2Omni/index.en.html) · [More examples and sources](skills/code2omni/assets/examples/showcase/README.md) · [License](LICENSE) · [Third-party notices](THIRD_PARTY.md)
