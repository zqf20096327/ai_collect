# AIFilterCam

**A live AI video filter for VJs, running entirely on your Mac.**

AIFilterCam takes a webcam or any [Syphon](https://syphon.info) source, repaints
it from a text prompt with SD-Turbo, and publishes the result as a new Syphon
source for your VJ, projection or streaming software.

Inspired by [Dcam](https://github.com/keijiro/Dcam) by
[Keijiro Takahashi](https://github.com/keijiro).

![Webcam input on the left and AIFilterCam output on the right: a waving person becomes an abstract cityscape that moves with them](docs/demo.gif)

*Webcam in, AI out, with the prompt "Abstract Cityscape" and `hide faces` on.*

![Webcam input on the left and AIFilterCam output on the right: a person in a red jumper becomes a painting of large flowers and leaves in the same pinks and reds](docs/demo-flowers.gif)

*The same setup in v0.2, with a different prompt.*

- **Local:** inference runs through Core ML. After setup it needs no internet
  connection or API key.
- **Responsive:** inference runs on a background thread, so the UI and Syphon
  output keep running while the next AI frame is generated.
- **Made for live use:** motion tracking moves the AI image with the live video
  between AI frames, and animated transitions blend them together.

Built with C++ and [openFrameworks](https://openframeworks.cc).

*First built in September 2026, reworked and published December 2026.*

## Try it

You need an Apple silicon Mac (M1 or later) with macOS 13.1 or later, and about
3 GB of free disk space. Paste this into Terminal:

```sh
curl -fsSL https://raw.githubusercontent.com/blank-generation/AIFilterCam/main/install.sh | zsh
```

It puts the app and the model (a 2.4 GB download) in
`~/Applications/AIFilterCam`. You can [read the script](install.sh) first. If the
download stops partway, run the same line again to continue. To uninstall, delete
that folder.

Then start it, press `W` to use your webcam, and allow camera access when macOS
asks:

```sh
open ~/Applications/AIFilterCam/AIFilterCam.app
```

This is an early release, so
[tell me](https://github.com/blank-generation/AIFilterCam/issues) if something
doesn't work.

## Why I made it

I write openFrameworks apps and shaders for live visuals, mostly as part of
Television Dust, a new-media art practice I co-founded. My setup is generally
NDI cameras going into Magic Music Visuals, with a bunch of shaders on top. Dcam
was the inspiration for this, but I wanted something I could drop into that
setup. So everything goes in and out over Syphon, and you can stick it between
whatever apps you're already using.

I also wanted more knobs to play with. You can change the prompt, how far it
drifts from the video, how it moves and how it cuts between frames, all while
it's running.

## What's new here

This isn't a port of Dcam. The model is the same, and its Core ML conversion comes
from Keijiro's work. Here's what I added:

- **Live motion:** the AI only manages about five frames a second, which feels
  laggy when you're moving. So the app tracks the motion in the live video
  (optical flow) and pushes the last AI frame around to follow it.
- **Syphon in and out:** it's one step in a chain, not the whole setup.
- **Faster frames:** a lot of the time was going into getting images in and out
  of the model, not the AI part itself. Swapping in TAESD, a much smaller
  encoder and decoder, took that from 488 ms to 37 ms per frame. The model was
  also running everything twice, for a feature SD-Turbo doesn't use, so I cut
  that too. That took it from about 2 frames a second to 3.
- **My own pipeline:** the first version ran the model through Keijiro's plugin,
  which prepares the prompt again for every frame. Now that only happens when the
  prompt changes. The pictures are practically the same, and it went from 3 frames
  a second to 5.
- **Hide faces:** the model loves painting faces. This blurs them before it sees
  them, so you get something else instead.

## How it works

```
Syphon or webcam in -> 640x384 frame -> SD-Turbo (Core ML) -> temporal blend -> live motion -> transition -> Syphon out
```

AIFilterCam always processes the newest available frame and skips the ones that
arrive while the model is busy. The model runs at 640x384 on the CPU and GPU, and
`src/Diffusion.mm` has the whole loop. A tiny image encoder and decoder,
[TAESD](https://github.com/madebyollin/taesd), replaces the original pair to cut
the delay.

## Why not SDXS?

[SDXS](https://github.com/IDKiro/sdxs) is a smaller model that takes about 60 ms a
pass on my Mac, against 146 ms for SD-Turbo. I tried it, and it wouldn't follow the
camera.

SD-Turbo was trained to start from different amounts of noise. So I can add some
noise to a camera frame, and it repaints what's left. SDXS was trained to make a
picture in one step from pure noise. Give it that much noise and only about 7% of
the camera signal survives, so it mostly ignores you. Give it less and the picture
comes out blurry.

For a live filter, following the video matters more than speed, so I kept SD-Turbo
and cut the time around it instead.

## Build it yourself

You only need this if you want to change the code.

### Requirements

- Apple silicon Mac with macOS 13.1 or later
- Xcode with its command line tools
- [openFrameworks 0.12.1](https://github.com/openframeworks/openFrameworks/releases/tag/0.12.1) for macOS
- [ofxSyphon](https://github.com/astellato/ofxSyphon)
- Python 3, used only to download the model
- About 2.5 GB of free disk space

### Setup

1. Install ofxSyphon in your openFrameworks folder. AIFilterCam was developed
   against commit `fb2aac0`.

   ```sh
   cd /path/to/of_v0.12.1_osx_release
   git clone https://github.com/astellato/ofxSyphon.git addons/ofxSyphon
   git -C addons/ofxSyphon checkout fb2aac0
   ```

2. Put this repository at `apps/myApps/AIFilterCam` in the same openFrameworks
   folder. The build relies on that location.

3. From the AIFilterCam folder, download the model, then build and run:

   ```sh
   ./setup_coreml.sh
   PATH="/usr/bin:/bin:/usr/sbin:/sbin" /usr/bin/make Release
   open bin/AIFilterCam.app
   ```

`setup_coreml.sh` downloads a fixed version of the model.

`release/package.sh` builds the zip that `install.sh` downloads.

## Using it live

For a quick test, press `W` to use your webcam and allow camera access when
macOS asks. For live use, start an app that publishes a Syphon source, then
choose `AIFilterCam Output` as the source in the app that receives the result.

AIFilterCam doesn't read NDI directly. To use an NDI camera, bring it in through
an app that can turn NDI into Syphon.

## Controls

- `prompt`: visual description applied to the source.
- `strength`: how far the picture can drift from the video. Around `0.3` it keeps
  the scene and changes the texture, `0.5` repaints it, and from about `0.7` it
  starts making its own picture.
- `steps`: how many times the model goes over each frame, from one to four. More
  adds detail and takes longer.
- `seed`: fixed noise seed. Keeping it fixed reduces frame-to-frame flicker.
- `temporal blend`: blends the previous AI result into the latest result. This
  reduces flicker but leaves a faint double outline on moving subjects.
- `live motion`: how strongly the AI image is moved to follow the live video while
  the next AI frame is generated. Set to `0` to turn it off.
- `transition (s)`: duration of the effect that plays when a new AI frame
  arrives. Set to `0` for hard cuts.
- `transition warp`: amount of horizontal displacement used by the wipe and
  band effects.
- `transition mode`: `0` crossfade, `1` staggered band dissolve, `2` wipe.
- `use webcam`: uses the default camera instead of a Syphon source.
- `hide faces`: finds faces and blurs them before the frame reaches the model, so
  it has no facial features to follow. Bypass output is not blurred, and faces
  that are turned away, small or covered can be missed. Do not rely on it for
  privacy.
- `AI enabled`: toggles between Core ML inference and direct passthrough.

Live motion and transitions are applied to both the on-screen preview and the
published `AIFilterCam Output`.

Arrow keys select a Syphon source, W toggles the webcam, Space toggles bypass,
and Tab hides the controls.

## Latency

Measured on a MacBook Pro with an M4 Pro (16-core GPU, 24 GB), at 640x384 and the
default `strength` of 0.5:

| | `steps` 1 (default) | `steps` 2 | `steps` 4 |
|---|---|---|---|
| Time per AI frame | 0.20 s | about 0.35 s | about 0.65 s |
| New AI frames per second | 5 | about 3 | about 1.5 |

**The output itself runs at 60 fps.** Between AI frames, live motion moves the
latest one to follow the video, which takes under 3 ms per frame. Fast movement
smears like wet paint, and anything new in the shot appears with the next AI
frame.

## Inspiration and credits

AIFilterCam is inspired by [Dcam](https://github.com/keijiro/Dcam), Keijiro
Takahashi's Unity project for live AI visuals. It uses the same SD-Turbo model and
started from the same inference settings, along with his Core ML
[model conversion](https://huggingface.co/keijiro-tk/coreml-sd-turbo-640x384).
The first version also used his
[plugin](https://github.com/keijiro/UnityMLStableDiffusion). The fast image
encoder and decoder are [TAESD](https://github.com/madebyollin/taesd) by Ollin
Boer Bohan. AIFilterCam is not affiliated with Dcam.

## Licence

Powered by Stability AI.

The code is available under the [MIT licence](LICENSE). The SD-Turbo model and
libraries are downloaded separately, and TAESD is included. Each has its own
terms, listed in [THIRD_PARTY.md](THIRD_PARTY.md). SD-Turbo in particular uses the Stability AI
Community License, which limits commercial use for larger organisations.
