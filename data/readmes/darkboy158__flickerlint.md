# flickerlint

flickerlint checks AI-generated video for faults you only see in motion: flicker, stuck frames, slow brightness or colour drift, and bad joins between clips. It shows you the exact frames, so you can judge for yourself.

![Report for the demo clip: a flickering window, eight held frames and a slow colour drift on a timeline, with the frames that show the flicker](docs/report.png)

It runs on your computer and needs no graphics card, no AI model and no internet connection. Use it from the command line, from Python, in ComfyUI, or from an AI agent through MCP.

## Why

An AI agent, or a person in a hurry, often checks a video by looking at a few still frames. Flicker does not show in a still. Simple difference checks have the opposite problem: they often raise an alarm at cuts, fades, flashes and animation on twos.

flickerlint first follows the motion and finds the cuts, dissolves and fades. Then it measures what is left. When something looks like a fault but is probably meant, it says so. When it could not measure a stretch of the video, it says that too.

## Install

You need Python 3.10 or later.

```bash
pip install git+https://github.com/darkboy158/flickerlint
```

Try it on the demo clip:

```bash
git clone https://github.com/darkboy158/flickerlint
cd flickerlint
pip install .
python examples/demo_clip.py demo.mp4
flickerlint check demo.mp4 --html demo.html
```

## Use it

```bash
flickerlint check shot.mp4                  # a video, or a folder of numbered images
flickerlint check shot.mp4 --html shot.html # a page with the frames of each finding
flickerlint join part1.mp4 part2.mp4        # does the second clip continue the first?
flickerlint loop loop.mp4                   # does the end meet the start?
```

You can give `check` several files at once. `--json shot.json` writes the result for other programs, `--quiet` prints only the verdict, and `--fps 24` sets the frame rate of an image folder.

| Verdict | Exit code | Meaning |
|---|---|---|
| PASS | 0 | No limit was crossed in the parts that were measured. It does not mean the video is good. The report lists what was not measured. |
| FAIL | 1 | A limit was crossed. The report shows where. |
| REVIEW | 2 | This may be a fault or intended, such as a flash or a slow light change. You also get it when the file is cut off, or when too little of it could be measured. A person should look. |
| none | 3 | The file could not be read, or the command was wrong. |

If a strobe or a freeze is meant to be there, leave it out with `--ignore 2.0-2.5` (seconds). Use `--max-drift 3` to turn slow drift of more than 3 percent into a FAIL. Smaller drift stays a REVIEW.

### From an AI agent (MCP)

This part needs Python 3.11 or later.

```bash
pip install "flickerlint[mcp] @ git+https://github.com/darkboy158/flickerlint"
claude mcp add flickerlint -- flickerlint mcp
```

If you installed it in a virtual environment, use the full path to `flickerlint` in the second command. The server opens files on your own computer only, not network paths, and clips of up to 5 minutes. It writes nothing. The agent can ask to see frames of any video on the computer, so connect it only to an agent you trust.

For other apps, copy [`examples/mcp_config.json`](examples/mcp_config.json). The agent gets three tools: `check_clip`, `show_finding` (returns the frames as pictures) and `compare_join`.

### In ComfyUI

Clone this repository into `ComfyUI/custom_nodes` and restart. Add the node **Flickerlint: Check Video**, or open [`examples/comfyui_workflow.json`](examples/comfyui_workflow.json). It takes the frames of a video and gives back a report, a passed value and pictures of the evidence.

### From Python

```python
from flickerlint import check

report = check("shot.mp4")
print(report.verdict)
for finding in report.findings:
    print(finding.kind, finding.start_time, finding.message)
```

`check_frames` takes frames straight from a model, before anything is saved. See [`examples/check_generated_frames.py`](examples/check_generated_frames.py). To stop a build when a clip fails, see [`examples/check_in_ci.yml`](examples/check_in_ci.yml).

## What it looks for

| Check | A fault | Not a fault |
|---|---|---|
| Flicker | the whole picture, or one area, gets brighter and darker again and again | cuts, fades, light that changes smoothly. One single flash, or a frame that is partly something else, is a REVIEW |
| Held frames | the picture stops while the shot is moving. A stop of more than about a second is a REVIEW, because it may be meant, unless the whole picture jumps ahead after it | animation on twos or threes, 24 fps inside a 30 or 60 fps file, still shots, a camera that slows to a rest |
| Drift | brightness, colour or contrast slides away over a shot | reported as REVIEW, because a slow light change may be meant |
| Joins and loops | with `join` and `loop`: a step in brightness, colour or motion, or repeated frames | a clean continuation |

It does **not** check hands, faces, identity, text, sound, jerky camera moves, or whether the video matches its prompt.

## How well it works

### On clips drawn by code

The benchmark in [`bench/`](bench) draws 125 short clips: 65 with a total of 67 known faults, and 60 harmless ones that look similar. The limits were tuned on a separate set.

| | flickerlint | Simple difference check |
|---|---|---|
| Planted faults found | 65 of 67 | 23 of 67 |
| Harmless clips marked FAIL | 1 of 60 | 32 of 60 |
| Harmless clips marked REVIEW | 8 of 60 | not used |

Of the 65 faults found, 40 were a FAIL and 25 a REVIEW. Counted the same way, 9 of the 60 harmless clips were flagged. The false FAIL was a lightning clip. The two missed faults were both texture flicker ("boiling"), of medium strength. The simple check is a short script of our own ([`baseline.py`](bench/baseline.py)), not another tool.

**These clips are no longer unseen.** The first run, on December 25, 2026, gave the same 65 of 67, with 2 false FAILs and 4 false REVIEWs. After that run the engine was changed twice, because reviews with other clips showed that it marked smooth camera moves as frozen, and that it missed most freezes longer than about a second. The table shows the run after the second change.

**A drawing is not a real AI video.** These clips show that the tool can handle these patterns. They do not show how often it is right on real clips. The clips used for tuning also came from the same drawing code. In an earlier batch of 44 drawn faults with random settings, it found 36, and only 5 of the 10 stuck-frame faults among them.

Smooth moves are still a weak spot. On 27 harmless camera moves that slow down and speed up, 3 were still marked FAIL and 12 REVIEW. In the first version it was 15 FAILs. Slow zooms can also get a REVIEW for drift. The scripts for these 27 moves and for the batch of 44 are not in this repository.

### On real AI video

We ran it on 33 of the author's own AI renders, mostly made with Wan. It passed 28 and marked 5 for review: two sudden drops in brightness, two slow shifts toward blue, and one flickering area. We confirmed the drops and the shifts by measuring the pixels separately. One of these clips had been wrongly marked FAIL before the engine change, so they are not a clean test either.

For 17 of the clips, the AI assistant that helped build the tool wrote down the faults it could see in film strips, before the tool was run. Five had a visible jump. flickerlint marked two of those five, and **it missed the other three**. In those, people are replaced or two takes blend into each other over a few frames. Several clips it passed also had melting limbs or people who vanish, which it does not check. We cannot publish these clips.

We also planted freezes in 32 of these renders, at the middle of each clip. It reported 29 of 32 freezes of 2 seconds, 29 of 32 of 1.5 seconds, and 31 of 32 where half a second was frozen and the shot then jumped ahead. All of these were a REVIEW, not a FAIL. The three clips it missed show the same camera move, which turns round exactly there, so the picture was already at rest. The unchanged clips gave no freeze reports.

So use it to find problems faster, not to approve a shot.

Run it yourself with `python -m bench.run --set holdout`.

### What it can miss

- Faint, irregular flicker of about 1 to 1.5 percent, one slow dip in brightness, and flicker during very fast camera moves
- Joins inside one file that are spread over several frames, for example by frame interpolation
- Wobbling outlines, objects that change shape, and a camera that jerks
- Flicker in small areas. With a still camera and swings of 4 to 6 percent, it found nearly every patch of about 1.4 percent of the picture or more in our tests, and about half to three quarters at 0.6 percent. Under about 0.3 percent it finds nothing
- A faulty frame that changes less than about 15 percent of the picture, and two frames in the wrong order
- Long freezes in very slow moves, in nearly flat pictures, or at the moment a camera move turns round
- Many stuck frames in slow, shaky or grainy shots, or with strong compression. In our hardest tests it missed about half
- Frames that play twice inside one file: it found 20 of 50 in our own test, and those get a REVIEW
- A cut-off `.ts`, `.avi` or raw stream. It may only say that the file is damaged, and an `.mp4` that lost its last few frames may get no note at all. Damage in the middle of a file is only listed under "Not measured"

### What it can mark by mistake

- A camera that swings back and forth along one line, as some hand-held shots do. The picture stands still for a moment at each turn, which looks like a freeze. On 80 such clips drawn by code, 30 got a wrong FAIL and 14 a REVIEW
- A camera that slows down, rests and goes on: a wrong FAIL on 11 of 80 drawn clips, and a REVIEW on 18. A camera that turns round quickly: 8 and 9 of 80
- Lightning, camera flashes and water. They usually get a REVIEW

The same drawn test had 120 freezes of 3 to 7 frames, at random speeds and compression. It found 113: 99 as a FAIL and 14 as a REVIEW. So for a shaky or stop-and-go shot, look at the frames before you believe a FAIL.

### Speed

On a 12-core desktop processor (Ryzen 9 5900X), 30 seconds of 1080p, 24 fps film took between 14 and 44 seconds, depending on what else the computer was doing. A 10-minute file needed about 1 GB of memory. 4K was not tested.

It was built and tested on Windows with Python 3.13. The automatic tests also pass on Linux and macOS, with Python 3.10 to 3.13. Nobody has used it there for real work yet.

## How it works

1. Each frame is measured on a small copy (384 pixels on the long side).
2. Motion is found for each block and removed, so a camera move does not count as a brightness change.
3. Cuts, dissolves and fades are found first, and flicker and drift are not measured across them.
4. What stays is followed in small tiles over time. Changes that swing up and down count as flicker, and changes that add up count as drift.
5. When most of the picture could not be followed, for example because it moves too fast, the report lists it under "Not measured".

The main limits are in [`settings.py`](src/flickerlint/settings.py), each with a short explanation.

## Help improve it

The most useful thing you can send is a clip where flickerlint is wrong, with the frame numbers. Please send only clips you have the right to share.

```bash
pip install -e ".[dev,mcp]"
python -m pytest
```

## Who made it

Made by Haji Gadirov, a CG supervisor in film and games, and built with [Claude Code](https://claude.com/claude-code). MIT licence.
