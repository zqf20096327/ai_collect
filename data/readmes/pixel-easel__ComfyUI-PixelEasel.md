# ComfyUI-PixelEasel

**GNM Studio: change the acting in a video, inside ComfyUI.**

![He shouts, the 3D head sends a kiss, and the new video does the same](docs/images/hero.gif)

Connect a video and the node reads the face. Click a moment, click another expression, and you get a clean 3D head video with the new acting. Use it to guide a video model, or take the depth, normal and landmark maps.

![Four examples: original, 3D head, result](docs/images/examples.jpg)

*Top: original. Middle: what GNM Studio makes. Bottom: a new video made with MiniMax H3, guided by the head and one photo. MiniMax H3 is a separate video model and not part of this pack. The people are AI-made.*

## What you can do

- **Change one moment** and keep everything before and after it
- **Shape the face by hand:** drag the eyebrows, eyelids, lips, jaw, eyes and the whole head
- **Write the acting** in plain words, without any video
- **Put the acting on another face** with one photo
- **Get maps:** depth, normal, mask, face parts, landmarks
- **Save the acting** and use it again later

## Install

You need ComfyUI with Python 3.11 or newer.

```
cd ComfyUI/custom_nodes
git clone https://github.com/pixel-easel/ComfyUI-PixelEasel
```

Then install the one requirement **with ComfyUI's own Python**. For the Windows portable version, in the folder with `run_nvidia_gpu.bat`:

```
python_embeded\python.exe -m pip install -r ComfyUI\custom_nodes\ComfyUI-PixelEasel\requirements.txt
```

Restart ComfyUI. The nodes are under **PixelEasel**. Other ways to install (venv, desktop app, no git): [docs/INSTALL.md](docs/INSTALL.md)

**The 3D head** is Google's GNM. The first time, the node shows a button that downloads it (54 MB). Reading a photo or a video downloads one more file (33 MB).

## First steps

![GNM Studio](docs/images/gnm_studio.jpg)

1. **Input:** connect a video with one face and press **Read video**.
2. **Edit:** click a moment on the timeline, then click a face. Drag the edges of the orange block.
3. **Result:** choose *Same as input*, *Full head*, *Face* or *Shoulders*, and the shape.
4. Press **Run**.

Video tutorial: https://youtu.be/M6VYNDxyujc

Every button is explained in the **[guide](docs/GNM_GUIDE.md)**. In ComfyUI, the info button of each node shows a short help page.

## Nodes

| Node | What it does | Outputs |
|---|---|---|
| **GNM Studio** | Read a face, change the acting, choose the picture | image, video, frames, motion |
| **GNM Render** | Draws a motion again, with maps | frames, video, depth, normal, mask, face_parts, landmarks |
| **GNM Script Helper** | Turns an idea into a prompt for any chat model | prompt |
| **GNM Save Motion** | Keeps the acting as a small file | |
| **GNM Load Motion** | Brings it back, for the same or another face | motion |

![Maps](docs/images/maps.jpg)

## Example workflows

In ComfyUI: **Templates → ComfyUI-PixelEasel**, or drag a file from [`example_workflows`](example_workflows) into the window. The sample clips are in [`example_inputs`](example_inputs).

They need only this pack and ComfyUI's own nodes.

1. Start here
2. Head with maps
3. Copy a video
4. Script from an idea
5. Tutorial: change the acting
6. Tutorial: acting from words

## Good to know

- It is a head: no hair, no body, no hands.
- One face per video, clearly visible.
- The lips copy your video. They do not speak a text you type.
- Very small movements, like a quick wink, can come out weak. Put a block on that moment.
- Long clips and big pictures need a lot of memory, most of all with all maps connected. Use a shorter part, fewer frames per second or a smaller *longest side*.

Something doesn't work? [docs/TROUBLESHOOTING.md](docs/TROUBLESHOOTING.md)

## License

Apache 2.0, see [LICENSE](LICENSE) and [NOTICE](NOTICE). The 3D head is [GNM by Google](https://github.com/google/GNM), also Apache 2.0. Other parts: [THIRD_PARTY_LICENSES.md](THIRD_PARTY_LICENSES.md).

Please only use faces of people who agreed to it.

Made by [PixelEasel](https://www.youtube.com/@PixelEasel).
