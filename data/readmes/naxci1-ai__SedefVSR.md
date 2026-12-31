<div align="center">

<img src="assets/app.PNG" alt="SedefVSR — AI video upscaler for Windows" width="960">

# ✨ SedefVSR

### AI Video Upscaler for Windows — true 4× quality in one click

<h3>⚡ Native GPU pipeline — diffusion 4× upscaling with NVENC export</h3>

Turn old, soft or low-resolution footage into crisp **4× super-resolution** with a
diffusion model tuned for consumer NVIDIA GPUs — inside a clean, commercial-grade
desktop app with a live **Single | Split** compare view.

[![Free](https://img.shields.io/badge/FREE%20FOR%20LIFE-no%20card%20%C2%B7%20no%20subscription-17A673?style=for-the-badge)](https://sedefvsr.nuhyurdu.com)
[![Version](https://img.shields.io/badge/version-1.0.17-3995F5?style=for-the-badge)](https://sedefvsr.nuhyurdu.com)
[![Platform](https://img.shields.io/badge/Windows-10%20%7C%2011%20x64-0078D6?style=for-the-badge&logo=windows&logoColor=white)](https://sedefvsr.nuhyurdu.com)
[![GPU](https://img.shields.io/badge/NVIDIA-GPU%20%2B%20NVENC-76B900?style=for-the-badge&logo=nvidia&logoColor=white)](https://sedefvsr.nuhyurdu.com)
[![Upscale](https://img.shields.io/badge/output-4x%20%2F%202K%20%2F%204K-9C4DCC?style=for-the-badge)](https://sedefvsr.nuhyurdu.com)
[![Languages](https://img.shields.io/badge/languages-6-FF8A00?style=for-the-badge)](#-worldwide--language--sound)
[![Web](https://img.shields.io/badge/web-sedefvsr.nuhyurdu.com-00B8A9?style=for-the-badge)](https://sedefvsr.nuhyurdu.com)

**[⬇ Download for Windows](https://huggingface.co/datasets/Nexus24/SedefVSR)** ·
[Features](#-features-at-a-glance) ·
[Quick start](#-quick-start) ·
[Requirements](#%EF%B8%8F-requirements) ·
[License](#-license--account)

</div>

---

## 🎬 Why SedefVSR

| | |
|---|---|
| <img src="https://raw.githubusercontent.com/microsoft/fluentui-emoji/main/assets/High%20voltage/3D/high_voltage_3d.png" width="26"> **Built for speed** | GPU-native pipeline (CUDA + NVENC encode) — no cloud upload, your footage never leaves your machine |
| <img src="https://raw.githubusercontent.com/microsoft/fluentui-emoji/main/assets/Brain/3D/brain_3d.png" width="26"> **Diffusion quality** | int8-convrot diffusion super-resolution with temporal-consistency control — detail without flicker |
| <img src="https://raw.githubusercontent.com/microsoft/fluentui-emoji/main/assets/Framed%20picture/3D/framed_picture_3d.png" width="26"> **See the difference live** | one-frame **Split compare** at any playhead position — original vs SedefVSR 4×, side by side |
| <img src="https://raw.githubusercontent.com/microsoft/fluentui-emoji/main/assets/Check%20mark%20button/3D/check_mark_button_3d.png" width="26"> **Nothing gets lost** | crash-safe checkpointing: close the app, lose power, come back — resume from the exact frame |
| <img src="https://raw.githubusercontent.com/microsoft/fluentui-emoji/main/assets/Sparkles/3D/sparkles_3d.png" width="26"> **Free for life** | every feature, for everyone — no trial timer, no subscription, no card. A free account is all you need |

## 🌟 Features at a glance

| | Feature | What you get |
|---|---|---|
| <img src="https://raw.githubusercontent.com/microsoft/fluentui-emoji/main/assets/Movie%20camera/3D/movie_camera_3d.png" width="24"> | **4× super-resolution** | 640×480 → 2560×1920, 768×576 → 3072×2304 — then optional 2K/4K output classes (Lanczos in-pipe) |
| <img src="https://raw.githubusercontent.com/microsoft/fluentui-emoji/main/assets/Package/3D/package_3d.png" width="24"> | **Export queue** | add many files, set codec & quality once — live per-job progress, real fps and ETA |
| <img src="https://raw.githubusercontent.com/microsoft/fluentui-emoji/main/assets/Pause%20button/3D/pause_button_3d.png" width="24"> | **Pause / resume** | freeze a running render (VRAM stays warm) and continue later with one click |
| <img src="https://raw.githubusercontent.com/microsoft/fluentui-emoji/main/assets/Glowing%20star/3D/glowing_star_3d.png" width="24"> | **Quality presets** | keyframe-interval control: Speed (30) / Balanced (15) / Quality — trade time for motion fidelity |
| <img src="https://raw.githubusercontent.com/microsoft/fluentui-emoji/main/assets/Clapper%20board/3D/clapper_board_3d.png" width="24"> | **Trim & render ranges** | IN/OUT markers on the timeline render only the frames you selected |
| <img src="https://raw.githubusercontent.com/microsoft/fluentui-emoji/main/assets/Desktop%20computer/3D/desktop_computer_3d.png" width="24"> | **Smart VRAM manager** | adaptive chunk ladder on out-of-memory, hard allocator cap — never a silent crawl in shared memory |
| <img src="https://raw.githubusercontent.com/microsoft/fluentui-emoji/main/assets/High%20voltage/3D/high_voltage_3d.png" width="24"> | **Modern codecs** | H.265/HEVC · H.264 · AV1 (NVENC) + CPU fallbacks · MP4/MKV · main/high/main10 · dynamic or constant bitrate |
| <img src="https://raw.githubusercontent.com/microsoft/fluentui-emoji/main/assets/Framed%20picture/3D/framed_picture_3d.png" width="24"> | **Images too** | PNG / JPEG / WEBP / BMP / TIFF / DPX / EXR stills — or pull any video render out as a frame sequence |
| <img src="https://raw.githubusercontent.com/microsoft/fluentui-emoji/main/assets/Rocket/3D/rocket_3d.png" width="24"> | **Speed options** | Sage attention + fast path + segment auto-tuning for maximum throughput |
| <img src="https://raw.githubusercontent.com/microsoft/fluentui-emoji/main/assets/Fire/3D/fire_3d.png" width="24"> | **Fast mode** | shrink the input 50% before render — much faster exports at 2× the source size |

## 🌍 Worldwide — language & sound

English · Türkçe · Azərbaycanca · Deutsch · Русский · Français — plus optional
per-file / all-done **sound alarms** so long batches can run unattended.

## 🚀 Quick start

1. **[Download](https://huggingface.co/datasets/Nexus24/SedefVSR)** the newest
   `SedefVSR-vX.Y.Z-Setup.exe` from the dataset files and run it.
2. Pick what to download on the Tasks page — **Core Runtime (~1970 MB)** and
   **AI Models (~4533 MB)** — and watch the interactive download (live progress,
   size, speed and time-left). Interrupted? The setup resumes from where it stopped.
3. Launch **SedefVSR** from the Start menu, sign in (a free account is all it
   takes — SedefVSR is free for life) and drop your first video.
4. Scrub to any frame → **Preview** → judge the 4× result in the **Split** view → **Export**.

> 💡 Already had an interrupted install? Just run the setup again — it finishes
> from the files already on disk, no re-download.

## 🖥️ Requirements

| | |
|---|---|
| **OS** | Windows 10 / 11 (64-bit) |
| **GPU** | NVIDIA — 8 GB VRAM recommended, 16 GB for large chunk sizes |
| **Disk** | ~12 GB for runtime + AI models |
| **Internet** | one-time component download; periodic license check (24 h offline grace) |

## 🛠️ Under the hood

Diffusion-based super-resolution (int8-convrot weights) with joint latent-window
temporal consistency, PyAV decode, NVENC hardware encode, a Qt6/QML desktop UI and
a native Rust launcher — packaged in a single installer with a resumable,
SHA-256-verified component download.

## 🔒 License & account

Proprietary — all rights reserved. SedefVSR is **free for life** for everyone:
every feature, no subscription, no card, no trial timer. A free account (with
email verification) is required to sign in and export; the app checks the
license once every 24 hours. Redistribution of the application or its bundled
components is not permitted.

## 🔎 Keywords

`video upscaler` · `AI video enhancement` · `4K upscaling` · `super resolution` ·
`diffusion model` · `video enhancer` · `AI upscaling` · `NVIDIA GPU` · `NVENC` ·
`HEVC` · `AV1` · `Windows` · `video restoration` · `old footage restore` ·
`frame interpolation quality` · `PyTorch` · `Qt6`

## 🆕 Versions

| Version | Date | What's new | Download |
|---|---|---|---|
| **1.0.17** | Dec 2026 | export queue: files added during a render only queue and run in order, the list shows the file actually rendering, interrupted renders continue where they stopped · export dialog opens on the last used codec · fast mode (shrink input 50%) | [HF](https://huggingface.co/datasets/Nexus24/SedefVSR/resolve/main/SedefVSR-v1.0.17-Setup.exe) |
| **1.0.15** | Dec 2026 | starting chunk size chosen by video resolution, decoder auto-recovery, audio sync fixes, per-file chunk reset | [HF](https://huggingface.co/datasets/Nexus24/SedefVSR/resolve/main/SedefVSR-v1.0.15-Setup.exe) |
| **1.0.14** | Dec 2026 | no more automatic sign-out — login persists, license check runs silently | [HF](https://huggingface.co/datasets/Nexus24/SedefVSR/resolve/main/SedefVSR-v1.0.14-Setup.exe) |
| **1.0.12** | Nov 2026 | completely redesigned interface | [HF](https://huggingface.co/datasets/Nexus24/SedefVSR/resolve/main/SedefVSR-v1.0.12-Setup.exe) |
| **1.0.11** | Nov 2026 | export fixes for episode-style file names | [HF](https://huggingface.co/datasets/Nexus24/SedefVSR/resolve/main/SedefVSR-v1.0.11-Setup.exe) |
| **1.0.10** | Nov 2026 | export accuracy fixes (frame-exact segments, audio) | [HF](https://huggingface.co/datasets/Nexus24/SedefVSR/resolve/main/SedefVSR-v1.0.10-Setup.exe) |

Older builds stay available in the dataset files above.

---

<div align="center">

<b>SedefVSR</b> — made with 🧠 and ⚡ by <a href="https://sedefvsr.nuhyurdu.com">naxci1</a>

<img src="https://raw.githubusercontent.com/microsoft/fluentui-emoji/main/assets/Locked%20with%20pen/3D/locked_with_pen_3d.png" width="20"> © 2026 Naxci1 — all rights reserved

</div>
