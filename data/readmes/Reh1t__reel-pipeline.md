# reel-pipeline

**Make a launch video for your product on your own computer. Free, every time.**

Status: early (v0.3). Prepared for Windows, Linux and Mac, with NVIDIA, AMD, Apple or no graphics card; tested end to end on one Windows 11 laptop with an 8 GB NVIDIA card. NollaFrame is the project's name;
`reel-pipeline` is the repo.

> Want the technical details: how it works, every command, the hardware table, the studio API and guardrails?
> Read the **[detailed README](../README.md)** (the README you get when you clone).

<p align="center">
  <a href="media/spacefs.mp4"><img src="media/spacefs.webp" alt="SpaceFS launch video made by reel-pipeline: a shield, agents syncing to one filesystem, a branch graph, and an Apply for Access ending" width="720"></a>
</p>

<p align="center"><b>Made start to finish by reel-pipeline.</b> It read the product page, wrote the story, voiced and
animated it; we approved the storyboard. <a href="media/spacefs.mp4">Watch with sound (MP4, 32 s)</a>.<br>
Unofficial example, not affiliated with SpaceFS. <a href="https://reh1t.github.io/reel-pipeline/">See more example videos</a></p>

## What it does

You tell it about your product and the kind of video you want. It:

1. **reads about your product** and writes a short script for the video,
2. **shows you every scene** as a picture, so you can change anything,
3. **makes the video only after you press Approve**: voice, music, 3D objects and all,
4. **checks the result**: 24 checks in all, such as sound level, pacing and silences, and tells you what passed.

<p align="center">
  <img src="media/review.webp" alt="The review page: the brief, then every scene with its voice line, on-screen text and a preview still; a line is edited, and the Approve storyboard button waits at the bottom" width="860">
  <br><sub>The review page (Tally, a made-up product): read every line, edit it, see each scene, then press Approve.</sub>
</p>

## Why people use it

- **$0 per video.** Everything runs on your computer. No subscriptions, no accounts, no API keys.
- **You stay in charge.** Nothing is made until you approve the script.
- **True claims only.** A number it can't find in your product's facts is blocked.
- **Open source.** The code is MIT. Videos render with Remotion, which is source-available: free for individuals
  and companies of up to 3 people.

## Try it

You need a computer with a recent NVIDIA graphics card (8 GB), 16 GB of memory and about 25 GB of free space.
The first setup downloads about 20 GB (about 10 GB without the 3D objects) and takes one to two hours on a
normal connection; after that, each video takes minutes.
Other computers: see the [hardware table](../README.md#hardware-and-platforms).

```bash
git clone https://github.com/Reh1t/reel-pipeline.git
cd reel-pipeline
npm run setup
```

`setup` checks your computer, installs what's missing and asks before it downloads the AI models. Rather do it by
hand? The [setup steps](../README.md#prerequisites) have every link.

Then make your first video, a quick 8-second test:

```bash
node scripts/studio.mjs start --product https://your-product.example --idea "A calm 8-second launch video" --seconds 8 --quick
```

Your browser opens with the script and a picture of every scene. Press **Approve**, and the video is made.

## Go further with a coding agent

The studio above makes the whole video by itself. Pair reel-pipeline with a coding agent and its motion kit, and you
can go to this level: the watch, the 3D shots and the voice were all made with reel-pipeline on one laptop.

<p align="center">
  <a href="media/launch-2.mp4"><img src="media/launch-2.webp" alt="NollaFrame launch film: watch parts close into a watch, a coin spins on a desk, and the NollaFrame logo ends it" width="720"></a>
</p>

<p align="center"><b>NollaFrame's launch film,</b> made by reel-pipeline, with a coding agent driving Blender for the 3D objects. The watch is made up.
<a href="media/launch-2.mp4">Watch with sound (MP4, 48 s)</a></p>

## Questions

- **Is it really free?** For individuals and companies of up to 3 people, yes: you need the computer and the
  electricity, nothing else. Larger companies need a [Remotion licence](https://www.remotion.dev/docs/license) for
  the video engine, [about $25 per month per person who renders](https://www.remotion.dev/docs/license/pricing).
- **Can an AI agent approve for me?** Only if you give it time-limited permission. The approve step is a guardrail
  and an audit log for agents that follow the rules, not a sandbox: a program with full access to your computer
  could get around it.
- **Does my product data leave my computer?** No. It only reads your product's web page.
- **Something broke?** [Open an issue](https://github.com/Reh1t/reel-pipeline/issues/new/choose): it helps everyone.

Made by [NollaFrame](https://reh1t.github.io/reel-pipeline/). MIT licence.
