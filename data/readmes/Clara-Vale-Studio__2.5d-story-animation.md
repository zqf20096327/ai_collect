# 2.5D Story Animation Skill

[Watch the demo and download the ZIP](https://claravale.studio/skills/2.5d-story-animation) · [Install from GitHub](#1-install) · [Directing guide](references/director.md) · [Voice and sound](#4-voice-and-sound)

Animate a short story in which the characters do the talking with their hands, eyes and posture. This skill gives Codex, Claude Code and Google Antigravity a layered scene with 2D cartoon characters on a pre-rendered background, motion tracks and a local sound studio. Start with **The Letter**, a brother walking across a rainy room to give his sister an envelope.

<p align="center">
  <img src="docs/shot-1.jpg" width="32%" alt="A boy approaches the table while Mia faces the window">
  <img src="docs/shot-2.jpg" width="32%" alt="Both characters grip opposite edges of the envelope">
  <img src="docs/shot-3.jpg" width="32%" alt="Mia recognizes the handwriting and smiles">
</p>

**The Letter** · [Play the included MP4](examples/letter.mp4) · [English captions](examples/letter.vtt) · 9 seconds · 1280 × 720 · 25 fps

The demo runs offline after the Python dependencies and FFmpeg are installed. It includes three English voice takes, 17 effects and ambience files, a painted room, an editable Blender rig and three motion clips. The standard render reads precomputed joint tracks. Blender, speech generation and model downloads are optional.

## New in 1.1

[Watch A Sky for Mia](https://claravale.studio/skills/2.5d-story-animation#watch) · 31 seconds · English audio and captions

Watch the brother call out to Mia, close his fingers around the door handle and pass her a letter. This longer film showcases the V7 character animation. The runnable example in this repository is the updated nine-second handoff, **The Letter**.

- Time cartoon mouth shapes to dialogue with a short list of cues. Narration can play while the characters listen.
- Lead a turn with the eyes and let the shoulders follow. Rounded lids, shifting brows and softer blinks carry the reaction.
- Animate a grasp with independent fingers. Draw the thumb over the paper and the other fingers behind it.

See the [acting guide](references/director.md#acting-with-hands-eyes-and-mouth) for a dialogue example and grip controls. To update an existing installation, move its folder outside your skills directory as a backup, then install the latest copy. Existing projects keep their own scripts.

## Install with a prompt

> Install https://github.com/Clara-Vale-Studio/2.5d-story-animation for my coding agent. Keep existing skills and projects intact. Check FFmpeg and Python, create an isolated environment, then run the included demo in a fresh output directory. Show me the MP4 and the paths to its separate audio tracks.

## 1. Install

Use macOS or Linux, Bash, Python 3.10 or later and an FFmpeg build with ffprobe, libx264 and AAC. Python 3.12 is recommended if you also plan to synthesize narration on an Apple silicon Mac. On macOS you can install missing tools with `brew install python@3.12 ffmpeg`.

**ZIP** · [Download from Clara Vale Studio](https://claravale.studio/skills/2.5d-story-animation#get-top), extract it and open a terminal inside the folder containing install.sh. Skip the clone step.

**GitHub** · Clone the project once.

~~~bash
git clone https://github.com/Clara-Vale-Studio/2.5d-story-animation.git
cd 2.5d-story-animation
~~~

Choose one installer. You can also run the demo directly from the checkout.

| Agent | Command | Installed folder |
| --- | --- | --- |
| Codex | `bash install.sh codex` | `~/.agents/skills/2-5d-story-animation` |
| Claude Code | `bash install.sh claude` | `~/.claude/skills/2-5d-story-animation` |
| Google Antigravity | `bash install.sh antigravity /path/to/workspace` | `.agents/skills/2-5d-story-animation` inside that workspace |

The display name is **2.5D Story Animation**. The agent identifier and installation folder use `2-5d-story-animation` because skill identifiers exclude periods. Invoke it with `$2-5d-story-animation` in Codex.

The installer copies the skill and its resources. It stops if the destination exists. To upgrade, keep your edited projects separate, move the previous installation to a backup folder and rerun the installer. Start a fresh agent session after installing.

## 2. Run the demo

Run these commands from the extracted folder or checkout. Use a new output path for each attempt.

~~~bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
ffmpeg -version
ffprobe -version
python scripts/demo.py out/first
~~~

The script mixes the provided audio, checks the skeleton and contact points, renders 225 frames and verifies the finished file. Open **out/first/letter.mp4**. The folder also contains silent.mp4, voice.wav, fx.wav, atmos.wav and mix.wav. Captions are supplied separately in examples/letter.vtt. For a quick audio check run `python scripts/demo.py out/listen --audio-only`.

## 3. Direct a different story

~~~bash
python scripts/new_project.py ../first-story
cd ../first-story
~~~

Ask your agent to work in this new folder. Try this prompt.

> Make an original 16:9 story about two siblings returning a lost key. Show the key changing hands in profile. Give the receiver a moment to recognize it. Keep the shoulders attached to the torso. Draft a shot list with prop ownership, English lines and contact times. Show me the grip and release frames before the final render.

A coding agent adapts the scene files for each shot. The demo is a worked example with fixed staging and timing. Changing lines.json alone does not change the acting or regenerate the recorded lines.

| Edit | Where to start |
| --- | --- |
| Camera, environment, prop, gaze and ponytail | scripts/letter.py and examples/night.png |
| Hands, outlines and limb shapes | scripts/act.py |
| Locomotion, planted feet and arm angles | scripts/mocap.py and scripts/joints.py |
| Pose data | assets/tracks.json and examples/Story-Rig.blend |
| Narration and audio mix | lines.json, cues.json and assets/*.wav |
| Regression checks | scripts/check.py |

For a longer short, split the script into shots and save the start and end pose, prop owner and screen direction of each. Render one exchange before expanding the shot list. The sample covers one scene. It has no automatic dialogue lip sync or long-form continuity engine.

### Hands and facial acting

The demo uses layered paper grips, rounded eyelids and gradual turns. The characters keep a clean, earless silhouette from front to profile. For other scenes you can animate an open hand, fist, pointing pose or lever grip, then key the gaze, brows and cartoon mouth independently. The [acting guide](references/director.md#acting-with-hands-eyes-and-mouth) includes a timed speech example. Mouth cues are authored by hand. The supplied nine-second demo uses narration.

## 4. Voice and sound

### Use a microphone or supplied WAVs

The example uses three English takes synthesized without a reference recording. To use your own, place WAVs under assets with new IDs and edit cues.json to match. Each row in lines.json is `[id, language, text]`. Each sound cue is `[bus, id, start_seconds, target_RMS_dBFS, pan]`. Pan runs from −1 on the left to +1 on the right. Set seconds to the length of your picture.

~~~json
{
  "seconds": 4,
  "cues": [
    ["atmos", "room", 0, -43, 0],
    ["voice", "en-letter", 0.1, -17, 0],
    ["fx", "paper", 2.08, -31, 0.25]
  ]
}
~~~

Save the example as test.json beside assets, then run `python scripts/mix.py test.json out/test`. Project assets take priority over bundled files. The mixer creates stereo 48 kHz stems, ducks ambience under narration and rejects voice lines that extend beyond the cut. It writes to the specified folder, so use a fresh one.

### Generate new lines locally

Optional on Apple silicon with Metal and Python 3.12. Use a separate environment. The first run downloads [Qwen3-TTS Base for MLX](https://huggingface.co/mlx-community/Qwen3-TTS-12Hz-1.7B-Base-bf16). Weights are separate. Use an authorized WAV with --reference for a consistent narrator or omit the option for unconditioned speech. Voice character may vary between unconditioned takes.

~~~bash
python3.12 -m venv .venv-voice
source .venv-voice/bin/activate
python -m pip install -r requirements-voice.txt
python scripts/voice.py lines.json takes --tempo 1.08
~~~

Use `--reference /path/to/approved.wav` for a permitted recording. Set STORY_MODEL to a local model directory or use HF_HUB_OFFLINE=1 after caching the weights. The generator refuses to overwrite existing takes. Listen to each take, copy approved files into your working assets folder and adjust cue times to their measured lengths. Update any captions after editing. Never include a private reference in a shared project.

### Design the soundtrack

| Layer | Included sounds | Rebuild in a working copy |
| --- | --- | --- |
| Movement | step0–step3, sleeve, turn, reach | python scripts/foley.py |
| Paper | paper, fold, release | python scripts/foley.py |
| Ambience | room, window-rain, distant-thunder | python scripts/foley.py |
| Props and transitions | bell, toggle, glide, air | python scripts/button.py and python scripts/details.py |

These generation commands replace the corresponding WAVs. The demo only uses the sounds called by cues.json. Place the first footfall on frame 14, the paper touch on 83 and the shared hold on 149. At 25 fps those times are 0.56, 3.32 and 5.96 seconds.

To remix an existing render without drawing it again, run these commands from the original checkout after editing a copy of the cues. The example below uses the original cue sheet.

~~~bash
python scripts/mix.py cues.json out/remix
ffmpeg -n -i out/first/silent.mp4 -i out/remix/mix.wav -map 0:v -map 1:a -c:v copy -c:a aac -b:a 192k -movflags +faststart out/remix/letter.mp4
~~~

## 5. Edit the rig and verify motion

The supplied tracks contain a straight walk and two turns. Open examples/Story-Rig.blend in Blender and inspect **01 | Story - FK**. The recorded body motion drives a 2D drawing. The fingers, envelope grip and facial expressions use separate authored controls. See the [frame guide](references/director.md) for the critical poses.

Blender 5.3 with Rigify is the optional editing path. Run the appropriate command from a disposable working copy. The first exports an edited rig. The second rebuilds the rig from BVH and replaces both the Blender project and tracks, including any unsaved changes to the working files.

~~~bash
blender -b --factory-startup examples/Story-Rig.blend -P scripts/export_pose.py -- assets/tracks.json
# Alternative for a full rebuild from the three BVH inputs
blender -b --factory-startup -P scripts/solve.py
~~~

Use `python scripts/check.py` to check joint lengths, shoulder anchors, foot support and wrist contact on the original timeline. For custom choreography, change those expectations with the shot. To compare matching nine-second takes, run `python scripts/compare.py old.mp4 new.mp4 comparison.mp4`.

## Troubleshooting

- **Missing ffprobe or libx264** · Install a full FFmpeg distribution and verify the binaries are on PATH.
- **Output folder already exists** · Choose another folder. demo.py, new_project.py and the installer protect existing projects.
- **A line sounds wrong** · Solo voice.wav and check the ID in cues.json. The mixer reads audio files, not the transcript.
- **A hand drifts** · Check whether the shoulder remains fixed relative to the hoodie. Move the prop closer or adjust the stance before increasing reach.
- **New narration on Linux** · Supply WAVs from your preferred speech workflow. The renderer and mixer have no MLX dependency.

## Credits and license

The original code is available under [Apache 2.0](LICENSE). See [NOTICE](NOTICE) and [conversion notes](assets/READMEFIRST.txt). The data used in this project was obtained from [CMU Motion Capture](https://mocap.cs.cmu.edu/). The database was created with funding from NSF EIA-0196217. Subject 16 clips 15, 17 and 18 use Bruce Hahne’s BVH conversion. External tools and models retain their own terms.

[Clara Vale Studio](https://claravale.studio/skills/2.5d-story-animation) · [All animation skills](https://claravale.studio/skills) · [Report an issue](https://github.com/Clara-Vale-Studio/2.5d-story-animation/issues)
