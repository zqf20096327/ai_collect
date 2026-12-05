<div align="center">

<img src="docs/logo.png" width="112" alt="Revela Studio logo">

# Revela Studio

**Reveal every detail.**
AI image & video restoration powered by ByteDance Seed's **SeedVR2** and **Kandinsky ImageSR 2.0**, with **AI retouching** (exposure, skin, red-tint removal, background blur). It also includes a **Video Studio** for analog tapes and TV recordings: scene detection, automatic commercial-break removal, cutting and restoration, all in one portable Windows app.

[![Version](https://img.shields.io/badge/version-1.0-7c5cff)](../../releases/latest)
[![Platform](https://img.shields.io/badge/platform-Windows%2010%20%7C%2011-22d3ee)](../../releases/latest)
[![GPU](https://img.shields.io/badge/AI-NVIDIA%20CUDA-76b900)](#-requirements)
[![License](https://img.shields.io/badge/license-Apache--2.0-blue)](LICENSE)

[**⬇ Download the latest release**](../../releases/latest)

<img src="docs/screenshots/enhance_dark.png" width="900" alt="Revela Studio – Enhance view with before/after comparison">

</div>

---

## 🔁 The successor to SeedVR2 Studio Complete

**Revela Studio replaces SeedVR2 Studio Complete.**

SeedVR2 Studio Complete had quite a few errors and stability problems. Rather than keep patching it, the
application was rebuilt from the ground up under a new name. **Revela Studio** is its official replacement and
the only version that will receive updates from now on.

What changes for you:

- ✅ **Actively maintained.** SeedVR2 Studio Complete is discontinued; all fixes and new features now go into Revela Studio.
- ✅ **Reliable model downloads.** Downloads resume after interruptions, every file is SHA-256 verified, a mirror is used automatically if the main source fails, and large files (over 2 GB) are handled.
- ✅ **No more crashes when cancelling or finishing.** The engine process is stopped cleanly and the app stays open.
- ✅ **One-click portable setup.** Everything stays in a single folder.
- ✅ **Every SeedVR2 model in one place.** 1.4B, 3B, 7B and 7B Sharp in FP16 / FP8 / GGUF, downloadable from inside the app.
- ✅ **Video Studio (0.11).** Scene and commercial-break detection, cutting, and video restoration.
- ✅ **Kandinsky ImageSR 2.0 Prune 2.7B (0.12)**, a second AI engine for images, and videos accepted in the Enhance queue.
- ✅ **New in 1.0: Retouch & effects.** Exposure correction, red-tint removal, skin contrast, skin retouching and background blur.

> **Migrating:** you can simply delete your old SeedVR2 Studio Complete folder. Revela Studio is fully
> self-contained. You can download your models again from the **Models** tab, or copy existing SeedVR2
> `.safetensors` / `.gguf` files into `models\`; files with the same name are detected automatically.

---

## 🪄 New in 1.0: Retouch & effects

These tools were requested by the community. They live in the **Enhance** tab, under **Retouch & effects**. Each tool has an on/off switch and a strength slider, and they're applied **before upscaling**. To only retouch, choose **No upscaling (retouch only)**.

| Tool | How it works | License |
|---|---|---|
| **Exposure correction (AI)** | [1xExposureCorrection_compact](https://huggingface.co/Phips/1xExposureCorrection_compact) by Philip Hofmann, a tiny 1× model for under- and over-exposed photos | CC BY 4.0 |
| **Red tint remover (AI)** | [1x-RedImage](https://openmodeldb.info/models/1x-RedImage) by 3majsie1995. It corrects old colour photos with a red cast | CC BY-NC 4.0 (non-commercial) |
| **Skin contrast / texture (AI)** | [1xSkinContrast-SuperUltraCompact](https://openmodeldb.info/models/1x-SkinContrast-SuperUltraCompact) by Brigadeiro | CC0 |
| **Skin retouching (smoothing)** | Skin detection + frequency-separation smoothing that keeps some texture. Nothing to download | — |
| **Background blur (depth of field)** | [Depth Anything V2 Small](https://huggingface.co/depth-anything/Depth-Anything-V2-Small-hf) depth map + progressive lens blur, with automatic focus on the main subject (like *Blur background* in photo apps) | Apache-2.0 |

- **Preview retouch on selected image** shows the result in the before/after viewer before you process the whole queue.
- Missing models show a **download** link under the tool. They're also in **Models → Retouch** (from 0.2 MB to 99 MB).
- The 1× models are loaded with [spandrel](https://github.com/chaiNNer-org/spandrel) from **weights only** (no pickled code is executed). Large images are processed in tiles.
- Images only: videos are not retouched.

> **Why not the LoRAs from the request?** The depth-of-field and skin-tone *slider LoRAs* and the Civitai checkpoints are Stable Diffusion **text-to-image** add-ons; they generate new pictures rather than edit an existing photo. The Qwen-Image exposure LoRA needs the very large Qwen-Image-2.1 base model. Revela Studio provides the same effects with photo-editing approaches that run on ordinary GPUs.

<img src="docs/screenshots/enhance_retouch_dark.png" width="820" alt="Retouch & effects with before/after preview">

---

## 🎬 Video Studio (since 0.11)

Built for people preserving **VHS, Hi8, Betamax, LaserDisc and off-air TV recordings**. Detection, editing and restoration now live in the same app.

**Detect.** One pass finds **scene changes**, **black frames** and **silences**. Broadcasters separate programmes and commercials with a few black + silent frames, so Revela Studio uses these break points to **flag commercial breaks automatically**: a run of short blocks, typically 5–65 s each. This is the same principle as archival tools like Comskip. Every threshold is adjustable.

**Review.** An interactive timeline shows kept parts, commercials, break markers and scene changes. You can:
- keep or remove any segment, split at the playhead, merge segments, or switch a segment between commercial and content;
- preview the video and jump from cut point to cut point.

**Restore.**
- **Video:** deinterlacing (bwdif, optional 50/60p), noise/grain reduction (up to NL-means), automatic black-border cropping, stabilization, auto levels for faded tapes, sharpening, and 4:3 / 16:9 correction.
- **Audio:** mains hum removal (50/60 Hz), tape hiss reduction and EBU R128 loudness normalization.
- **Preview:** any filter combination on the current frame with the before/after slider.
- **AI upscaling:** optional **SeedVR2** upscaling of the restored video to 720p / 1080p / 1440p / 4K.

**Export.**
- **Output:** one video without the commercials, one file per kept segment, or only the **cut list** (CSV, CMX3600 EDL, chapter list).
- **Cutting:** fast lossless (stream copy, cuts snap to keyframes) or frame-accurate.
- **Codecs:** H.264 / H.265 MP4, or **FFV1 lossless MKV** for archival masters.

<table>
<tr>
<td width="50%"><img src="docs/screenshots/video_segments_dark.png" alt="Video Studio – detected commercial break"><br><sub><b>Commercial break detected</b> — 3 spots flagged between two programme parts</sub></td>
<td width="50%"><img src="docs/screenshots/video_restore_dark.png" alt="Video Studio – restoration tools"><br><sub><b>Restoration tools</b> — video & audio filters plus SeedVR2 upscaling</sub></td>
</tr>
<tr>
<td width="50%"><img src="docs/screenshots/video_detect_dark.png" alt="Video Studio – detection settings"><br><sub><b>Detection settings</b> — scene, black-frame, silence and commercial rules</sub></td>
<td width="50%"><img src="docs/screenshots/video_export_dark.png" alt="Video Studio – export"><br><sub><b>Export</b> — joined, split, or cut list only; lossless or frame-accurate</sub></td>
</tr>
</table>

---

## 🆕 New in 0.12: Kandinsky ImageSR 2.0 Prune 2.7B

A second AI engine for images, alongside SeedVR2: [lvladikov/Kandinsky-ImageSR-2.0-Prune-2.7B](https://huggingface.co/lvladikov/Kandinsky-ImageSR-2.0-Prune-2.7B).

- **What it is.** A one-step super-resolution transformer working in FLUX.1's latent space, pruned and "healed" from the official 4.5B [Kandinsky ImageSR 2.0](https://huggingface.co/kandinskylab/Kandinsky-ImageSR-2.0). Its author reports about 45% less GPU memory and faster tiles than the official model, with PSNR within 0.3 dB.
- **One-click install.** Download it from the **Models** tab (new **Kandinsky** filter). The FLUX.1 VAE and the model's official inference code (`ksr_torch.py`, MIT) are downloaded automatically with it.
- **Scales.** Native ×1 / ×2 / ×4, and ×8 in two passes. Other sizes (×1.5, ×3, ×6, or a target in pixels) are reached by resizing the nearest native result.
- **Creativity.** A new **Creativity** setting (0–8, default 4) in *Advanced options* controls how much fine detail the model invents.
- **Images only.** Video Studio keeps using SeedVR2 for video upscaling.

<img src="docs/screenshots/models_kandinsky_dark.png" width="820" alt="Kandinsky ImageSR in the model library">

## 🆕 New in 0.12: images and videos in the same queue

The **Enhance** tab now accepts **every video format** alongside your images. You can drop photos, scans and video files together, choose ×2 / ×4 (or a target size), and click **Enhance**.

- **Video upscaling.** Videos are upscaled with **SeedVR2**. Interlaced tapes are **deinterlaced automatically**, SD 4:3 / 16:9 pixel shapes are corrected, and the **original sound is kept**. The result is saved as H.264 / H.265 MP4 or FFV1 MKV.
- **Kandinsky + videos.** When **Kandinsky ImageSR** (images only) is the selected model, a **Model for videos (SeedVR2)** field appears automatically, so mixed queues just work.
- **Familiar workflow.** Video thumbnails, duration, output size and the before/after preview work in the queue like they do for images, and cancelling stops cleanly.
- **Video Studio stays.** For cutting, commercial removal and fine-grained restoration, use **Video Studio**.

<img src="docs/screenshots/enhance_mixed_dark.png" width="820" alt="Images and a video in the same Enhance queue">

---

## ✨ Image features

- **Two AI engines:** SeedVR2 and Kandinsky ImageSR 2.0, both one-step diffusion models.
- **Retouch & effects:** exposure correction, red-tint removal, skin contrast, skin retouching and background blur, with a preview.
- **Upscaling factors:** ×1 (restore only), ×1.5, ×2, ×3, ×4, ×6, ×8, or a target short side in pixels.
- **Before / after comparison** with a draggable split line, mouse-wheel zoom and panning.
- **Built-in model library.** Pick exactly the models you want and download them inside the app, with progress, speed, ETA, resume and an integrity check.
- **Automatic GPU memory management.** Offloading, BlockSwap and tiled VAE are configured for your card, or you can choose a preset manually.
- **Batch processing.** Drag & drop files or whole folders (images and videos), and process everything or only the selection.
- **Every common image format.** PNG / JPEG / WEBP / TIFF (or same as original) out, with transparency preserved.
- **Portable.** No installer, no admin rights, nothing written outside the folder. Delete the folder to uninstall.
- **Interface.** Dark & light themes, resizable panels, simple by default with advanced options one click away.

<table>
<tr>
<td width="50%"><img src="docs/screenshots/models_dark.png" alt="Model library"><br><sub><b>Model library</b> — choose and download the models you want</sub></td>
<td width="50%"><img src="docs/screenshots/enhance_light.png" alt="Light theme"><br><sub><b>Light theme</b> — batch queue, live progress, output settings</sub></td>
</tr>
<tr>
<td width="50%"><img src="docs/screenshots/settings_dark.png" alt="Settings"><br><sub><b>Settings</b> — folders, download server, GPU, attention backend</sub></td>
<td width="50%"><img src="docs/screenshots/about_dark.png" alt="About"><br><sub><b>About</b> — credits and licenses</sub></td>
</tr>
</table>

<sub>Screenshots show the interface; the sample pictures and test-pattern videos are illustrative.</sub>

---

## 🧠 Available models

All models are downloaded from inside the app (Hugging Face). Each model's required components are added automatically: the SeedVR2 **VAE** (~0.5 GB) for SeedVR2 models, and the **FLUX.1 VAE** (~0.3 GB) plus inference code for Kandinsky.

| Model | Precision | Size | Suggested VRAM | Notes |
|---|---|---|---|---|
| SeedVR2 1.4B Sharp | FP16 | 2.7 GB | 6 GB | Fastest & lightest (community 6-layer distillation of 7B Sharp) |
| SeedVR2 3B | GGUF Q4_K_M | 1.9 GB | 6 GB | Very low memory |
| SeedVR2 3B | GGUF Q8_0 | 3.6 GB | 8 GB | Near-FP16 quality |
| SeedVR2 3B | FP8 | 3.4 GB | 8 GB | ⭐ Recommended starting point |
| SeedVR2 3B | FP16 | 6.8 GB | 12 GB | Best of the 3B range |
| SeedVR2 7B | GGUF Q4_K_M | 4.6 GB | 10 GB | Large model on mid-range GPUs |
| SeedVR2 7B | FP8 (mixed) | 8.6 GB | 16 GB | Excellent quality |
| SeedVR2 7B | FP16 | 16.5 GB | 24 GB | Reference quality |
| SeedVR2 7B Sharp | GGUF Q4_K_M | 4.6 GB | 10 GB | Crisper rendering |
| SeedVR2 7B Sharp | FP8 (mixed) | 8.6 GB | 16 GB | Crisp + reasonable memory |
| SeedVR2 7B Sharp | FP16 | 16.5 GB | 24 GB | Most detailed rendering |
| **Kandinsky ImageSR 2.0 Prune 2.7B** | BF16 | 4.3 GB | 8 GB | Images only · native ×1/×2/×4 · uses the FLUX.1 VAE (~0.3 GB, added automatically) · MIT |

**Retouch models** (Models → Retouch): Exposure correction (2.4 MB), Skin contrast (0.2 MB), Red tint remover (64 MB), Depth Anything V2 Small (99 MB). See [Retouch & effects](#-new-in-10-retouch--effects).

The *Suggested VRAM* assumes no memory optimizations. With the **Automatic** memory preset, larger models can run on smaller cards, but more slowly.

---

## 🚀 Getting started

1. Download **`RevelaStudio_v1.0_Portable.rar`** from the [latest release](../../releases/latest).
2. Extract it anywhere, e.g. `D:\RevelaStudio` (avoid `C:\Program Files`).
3. Double-click **`Revela Studio.bat`**. On first launch, a portable setup runs automatically: embedded Python 3.12, PyTorch (CUDA build matched to your GPU), FFmpeg and the dependencies. That's about 3–5 GB, one time only.
4. **Images & videos:** open the **Models** tab and download a model. Then, in **Enhance**, drop your images and/or videos and click **Enhance**.
5. **Videos:** open **Video Studio**, load a recording and click **Analyze video**. Review the segments, choose restoration filters and **Export**.

**Updating from 0.10 – 0.12:** extract the new archive over your existing folder and allow overwriting. New components are installed automatically on the next launch; your models and settings are kept.

### Included launchers

| File | Purpose |
|---|---|
| `Revela Studio.bat` | Start the app (runs the setup on first launch, installs new components after an update) |
| `Revela Studio (debug).bat` | Start with a console window for diagnostics |
| `Repair installation.bat` | Reinstall PyTorch / dependencies (choose CUDA 12.8, CUDA 12.6 or CPU); models are kept |
| `run_linux_mac.sh` | Experimental Linux / macOS launcher (creates a local venv) |

---

## 💻 Requirements

- Windows 10 / 11, 64-bit
- **NVIDIA GPU for AI upscaling** (RTX 20-series or newer recommended, 6 GB VRAM minimum) with an up-to-date driver. Video Studio detection, cutting and restoration filters also work without a GPU.
- 16 GB RAM (32 GB recommended for 7B models)
- 10–40 GB of free disk space depending on the models you download
- [Microsoft Visual C++ Redistributable 2015-2022 (x64)](https://aka.ms/vs/17/release/vc_redist.x64.exe)
- Internet connection for the first setup and model downloads

---

## 🖼️ Supported formats

**Images in:** PNG, JPEG, WEBP, HEIC/HEIF, AVIF, TIFF, BMP, GIF (first frame), TGA, ICO, PSD (flattened), JPEG 2000, QOI, DDS, PPM/PGM, SVG, EXR/HDR, JPEG XL, camera RAW (DNG, CR2, CR3, NEF, ARW, ORF, RW2, RAF…).
**Images out:** PNG, JPEG, WEBP, TIFF, or the same format as the original. Transparency, ICC profiles and EXIF are preserved where the format allows.

**Videos in (Enhance & Video Studio):** MP4, MKV, AVI, MOV, MPG/MPEG, VOB, TS/M2TS, DV, WMV, FLV, WEBM, MXF…
**Videos out:** H.264 or H.265 (MP4), FFV1 lossless (MKV). Cut lists are saved as CSV, EDL (CMX3600) and chapter text.

---

## 🛠️ Troubleshooting

| Problem | Fix |
|---|---|
| `out of memory` | Set **GPU memory** to *Saver*, pick a lighter model, or use a smaller upscale factor / target resolution |
| Commercials not detected | In **Detect**, lower *Black level threshold* or raise *Silence level*; segments can always be marked by hand |
| Too many / too few scene changes | Move the *Sensitivity* slider in **Detect** |
| Download stuck or slow | **Settings → Download server** → e.g. `https://hf-mirror.com`, then restart the download (it resumes) |
| Retouch is slow | The Red tint remover is a large model: a GPU is strongly recommended. The other tools are light |
| Kandinsky: out of memory | Use ×2 instead of ×4, or close other GPU apps (about 8 GB of VRAM recommended) |
| "AI engine not installed" / "FFmpeg is missing" | Run `Revela Studio.bat` again, or `Repair installation.bat` |
| Something else | Check `logs\last_run.log` and `logs\crash.log`, and open an [issue](../../issues) with them |

---

## 🗺️ Roadmap

- [x] v0.10: images, full SeedVR2 model library, in-app downloads, portable Windows build
- [x] v0.11: Video Studio (scene & commercial-break detection, cutting, video/audio restoration, SeedVR2 video upscaling)
- [x] v0.12: Kandinsky ImageSR 2.0 Prune 2.7B as a second image engine; videos accepted in the Enhance queue
- [x] v1.0: Retouch & effects (exposure, red tint, skin contrast, skin retouching, background blur)
- [ ] Batch analysis of several recordings
- [ ] Logo-based commercial detection
- [ ] Installer / single-file launcher

---

## 🙏 Credits

- **SeedVR / SeedVR2:** [ByteDance Seed](https://github.com/ByteDance-Seed/SeedVR) (Apache-2.0)
- **Inference engine:** [numz & AInVFX, ComfyUI-SeedVR2_VideoUpscaler](https://github.com/numz/ComfyUI-SeedVR2_VideoUpscaler) (Apache-2.0), vendored in `engine/` with small modifications listed in [`licenses/NOTICE.txt`](licenses/NOTICE.txt)
- **Model hosting & quantizations:** [numz/SeedVR2_comfyUI](https://huggingface.co/numz/SeedVR2_comfyUI), [AInVFX/SeedVR2_comfyUI](https://huggingface.co/AInVFX/SeedVR2_comfyUI), GGUF conversions by cmeka
- **SeedVR2 1.4B:** [lvladikov/SeedVR2-1.4B](https://huggingface.co/lvladikov/SeedVR2-1.4B) (Apache-2.0; derivative of SeedVR2-7B, whose terms govern its use)
- **Kandinsky ImageSR 2.0:** [kandinskylab](https://huggingface.co/kandinskylab/Kandinsky-ImageSR-2.0) (MIT); **Prune 2.7B** and its `ksr_torch.py` inference code by [lvladikov](https://huggingface.co/lvladikov/Kandinsky-ImageSR-2.0-Prune-2.7B) (MIT)
- **Retouch models:** 1xExposureCorrection_compact by Philip Hofmann (CC BY 4.0), 1xSkinContrast-SuperUltraCompact by Brigadeiro (CC0), 1x-RedImage by 3majsie1995 (CC BY-NC 4.0), [Depth Anything V2](https://huggingface.co/depth-anything/Depth-Anything-V2-Small-hf) (Apache-2.0); loaded with [spandrel](https://github.com/chaiNNer-org/spandrel) (MIT)
- **FLUX.1 VAE:** Black Forest Labs (FLUX.1-schnell, Apache-2.0)
- **FFmpeg:** [ffmpeg.org](https://ffmpeg.org), via imageio-ffmpeg
- **UI:** Qt for Python (PySide6, LGPL-3.0)
- Thanks to the community members who suggested the retouch tools (1.0) and scene detection and commercial-break tools for analog media preservation. These suggestions became Retouch & effects and Video Studio.

## 📄 License

Revela Studio is released under the [Apache License 2.0](LICENSE). Third-party components keep their own licenses; see [`licenses/`](licenses/).
Model weights are not included in this repository. They are downloaded from their original publishers and remain under their respective licenses.
