<p align="center"><img src="docs/icon.png" width="96" alt=""></p>
<h1 align="center">Spillover</h1>
<p align="center">Splits songs into vocals, drums, bass and the rest.</p>
<p align="center">
  <a href="https://github.com/iGerman00/spillover/releases/latest"><img src="https://img.shields.io/github/v/release/iGerman00/spillover?color=f3be57&label=release" alt="Latest release"></a>
  <a href="https://github.com/iGerman00/spillover/actions/workflows/build.yml"><img src="https://img.shields.io/github/actions/workflow/status/iGerman00/spillover/build.yml?branch=main" alt="Build status"></a>
  <img src="https://img.shields.io/badge/Windows%20%7C%20macOS%20%7C%20Linux-484c4d" alt="Windows, macOS and Linux">
  <a href="LICENSE-MIT"><img src="https://img.shields.io/badge/licence-MIT-9ad07e" alt="MIT licence"></a>
</p>

![The Spillover window: a song as coloured lamps, and its four stems below](docs/window.webp)

Drop a song and get four WAV files to drag into your DAW, or save the mix as you set it as WAV, FLAC or MP3. Everything runs on your computer. The networks are [Stem Fission](https://github.com/facebookresearch/stem-fission) by Facebook Research, rewritten in Rust, without Python or PyTorch.

**Download: [spillover.igerman.cc](https://spillover.igerman.cc)**

## Models

| | Small | Large |
|---|---|---|
| Download | 1.8 GB | 4.1 GB |
| GPU memory | 2.3 GB | 4.4 GB |
| &emsp;Minimum (slower) | 1.4 GB | 2.6 GB |
| 3 minute song | | |
| &emsp;RTX 3090 | 15 sec | 2½-14 min |
| &emsp;RX 9070 XT | 20 sec | ≤15 min |
| &emsp;RTX 5070 | 25 sec | 4+ min |
| &emsp;M4 MacBook Air | 2½ min | 38+ min |
| &emsp;GTX 970 | 4½ min | ? |
| &emsp;M1 MacBook Air | 7 min | ? |
| &emsp;Ryzen 7 5700X3D | 9 min | hours |
| &emsp;Core i7-3770 | 2½ hours | ∞ |

Small is the right one for nearly every song. Large is for difficult ones, and not always better.

Times are estimates.

## GPUs

Any with Vulkan, Metal or Direct3D 12 and enough memory should work. I have tested an RTX 3090 and an M1, and people report that an RTX 5070, a GTX 970, an RX 9070 XT and Windows work. **Intel GPUs are untested.** [Reports](https://github.com/iGerman00/spillover/issues) are welcome. With less than the typical memory, the networks take turns on the GPU. The stems are the same. If the GPU fails, Spillover goes on with the processor.

With several GPUs it takes the dedicated one. To choose another, set `SPILLOVER_GPU` to part of its name.

## Shortcuts

| | |
|---|---|
| Play or pause | Space |
| Solo vocals, drums, bass, other | 1 2 3 4 |
| Solo only that one | Ctrl/Cmd 1 2 3 4, or Ctrl/Cmd click on S |
| Five seconds back or on | ← → |
| Open songs | Ctrl/Cmd O |
| Close a song | Ctrl/Cmd W, or middle click on its tab |

## Command line

```
spillover-cli --download song.mp3
spillover-cli --model large --stems vocals,drums -o stems *.flac
```

## Accuracy of the rewrite

Difference from PyTorch in 32-bit floats, for one 8 second part, in decibels below the stem:

| | Vocals | Drums | Bass | Other |
|---|---|---|---|---|
| Small, processor | 90 | 95 | 85 | 90 |
| Small, GPU | 55 | 60 | 55 | 57 |
| Large, GPU, three passes | 52 | | | |

The original's own 16-bit mode, its default on a GPU, is 22 to 32 dB below.

## Building

Needs Rust 1.95 or newer, and on Linux the ALSA headers (`libasound2-dev` or `alsa-lib`).

```
cargo build --release
```

## Licence

[MIT](LICENSE-MIT), as are Stem Fission and its weights, whose audio encoders build on [PupuM2D](https://github.com/facebookresearch/stem-fission/blob/main/LICENSE_PupuM2D). The bundled fonts are under the [SIL Open Font License](crates/app/assets/OFL.txt). MP3s are written with [LAME](https://lame.sourceforge.io) and Opus is read with a translation of [libopus](https://opus-codec.org), under [their own licences](packaging/LICENCES.txt).
