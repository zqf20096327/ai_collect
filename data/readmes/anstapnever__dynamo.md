# DYNAMO

DYNAMO is a 50-second painted short about Professor Dynamo, made frame by frame from scratch. Every one of its 1,193 frames is made by code: no image models, no video models and no footage.

Fifty years ago the Professor stepped too close to the rift. His body is gone, and what's left is a dying star in a metal shell. The film follows him clenching his fists, releasing the Singularity, the two Patrons watching, enemies pulled into a black hole, and finally Dynamo drifting apart inside a nebula.

It is cut like a music edit: every cut, flash, lightness inversion and push-in lands on the beat. The characters, sets and effects are all built from scratch and painted in an Arcane-like style.

![Dynamo close-up](docs/f0061.jpg)

| | |
|---|---|
| ![singularity](docs/f0281.jpg) | ![archmother](docs/f0400.jpg) |
| ![hidden king](docs/f0425.jpg) | ![the fall](docs/f0466.jpg) |
| ![the cadets](docs/f0589.jpg) | ![nebula](docs/f0900.jpg) |

**Watch:** [film/dynamo.mp4](film/dynamo.mp4) (1920×1080, 24 fps, 49.7 s; click "View raw" to download).

Made with Claude Opus 5.6 in Claude Code.

---

## How it looks painted

Every frame goes through the same chain:

| Stage | Tool | What it does |
|---|---|---|
| characters and hero props | Blender (Python, EEVEE) | Dynamo, the Archmother, the Hidden King, the gunner, the cadets, the four hands and the enemies, rendered as transparent layers |
| environments and FX | three.js in headless Chrome, numpy | the nebula, the hall, the accretion discs, the black hole, fire, smoke, lightning, chalk formulas |
| compositing | Python (numpy, OpenCV) | layers, light, depth of field, camera moves, the edit effects |
| paint pass | `post/paint.py` | anisotropic Kuwahara brush, stroke direction from the image structure, stepped light planes, coloured ink lines, outward-only bloom, canvas texture, chromatic aberration, grain on twos |
| assembly | `assemble.py` | lightness inversions, white and black frames, the end card, then ffmpeg |

- **Rhythm.** The cadence follows the music: some parts on twos, and the ult on about 11 fps with posterisation.
- **Edit device.** The recurring move is a lightness inversion that keeps hue, then 2–4 white frames, then a hard cut on the beat.
- **Titles.** They go on after the paint pass so they stay crisp: ARCHMOTHER, HIDDEN KING, √DYNAMO, and the closing OPUS 5.6 card.

## Shots

| # | Frames | What happens |
|---|---|---|
| S1 | 1–29 | A vaulted tiled hall in amber haze: three green crystals, a woman with an umbrella, a man in a trench coat |
| S2 | 30–48 | Dynamo in the arch, an orange glow behind him, a crystal falls through the foreground |
| S3 | 49–96 | Close-up from below: his hands close into fists, embers fly, flash |
| S4 | 102–126 | The ult: the Professor comes apart above a black hole, enemies tumble |
| S5–S6 | 127–180 | A heroine's eye, then a red split screen with three strips of eyes |
| S7 | 181–214 | A gunner in a glass helmet spins in front of the torso |
| S8–S9 | 218–258 | The Singularity through an iris, then from above: ring, lightning, burst |
| S10 | 261–302 | Dynamo holds the singularity; chalk formulas drift in the dark |
| S11–S15 | 303–442 | The Patrons: a white angel, the Archmother, a split with the Hidden King, both titles |
| S16–S17 | 448–497 | A fiery accretion disc; the Professor's parts fall along its edge |
| S18 | 498–527 | Four gloved hands reach for a sphere with a tiny Dynamo inside |
| S19–S20 | 528–616 | Three pale cadets emerge from white, then glare on red |
| S21–S23 | 617–734 | The ult again: a yellow panel, the gunner close up, a golden bubble collapsing to a point |
| S24 | 758–1001 | The nebula blooms; a cosmic Dynamo drifts apart in it, a star-filled glass torso at its centre |
| S25 | 1002–1192 | End card: OPUS 5.6 |

## How it was made

One director session and six parallel agent departments in Claude Code worked from a shared frame contract ([CONTRACT.md](CONTRACT.md)):

1. the hall and the arch;
2. the ult;
3. the eyes and faces;
4. the gunner;
5. the Patrons;
6. the fire disc and the hands.

The director built Dynamo, the paint pass, the Dynamo shots, the nebula figure, the end card and the assembly. Each department wrote final frames named by frame number and checked them in contact sheets before the final render.

## Layout

```
assemble.py            builds all 1,193 frames and the MP4
CONTRACT.md            the frame contract every shot follows
post/paint.py          the painterly pass (presets: arcane, closeup_warm, wide, graphic, nebula, fire)
post/shotkit.py        shared helpers: placing layers, letterbox, on-twos, contact sheets
chars/                 Dynamo, Archmother, Hidden King: build scripts, rigs, .blend files
env/nebula/            the nebula in three.js (WebGL2), rendered headless with puppeteer-core
shots/<SHOT>/          one folder per shot group, re-render commands in each script's header
```

## Run it

You need:
- Blender 4.x / 5.x;
- Python 3.11+ with `numpy`, `opencv-python`, `Pillow` and `scikit-image`;
- Node 18+ with `npm install`, for the nebula;
- Google Chrome;
- ffmpeg.

1. Render the nebula: `cd env/nebula && node render.mjs --from 758 --to 1001`.
2. Render each shot group with the commands in the header of its main script, for example:
   ```
   cd shots/S03
   blender -b ../../chars/dynamo/dynamo.blend --factory-startup -P render_s03.py
   python compose_s03.py
   ```
3. Assemble with `python assemble.py`.

The soundtrack and the animatic frames are not part of this repository. The assembly expects the soundtrack at `ref/audio.wav`, and the contact-sheet helpers expect the animatic frames at `ref/frames/`.

Non-commercial project. The code is MIT.
