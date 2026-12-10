<div align="center">

<img src="assets/icon.png" width="112" alt="StemsForge">

# StemsForge

**Portable AI stem separation studio with a built-in multitrack player**

Vocals · drums · bass · guitar · piano… from any audio file, video or YouTube link.

[![Version](https://img.shields.io/badge/version-1.0.0-FF7A1A?style=for-the-badge)](../../releases/latest)
[![Windows](https://img.shields.io/badge/Windows-portable-1B1E25?style=for-the-badge&logo=windows&logoColor=white)](../../releases/latest)
[![macOS](https://img.shields.io/badge/macOS-portable-1B1E25?style=for-the-badge&logo=apple&logoColor=white)](../../releases/latest)
[![Linux](https://img.shields.io/badge/Linux-portable-1B1E25?style=for-the-badge&logo=linux&logoColor=white)](../../releases/latest)

[Français](README.md) · **English**

<img src="docs/media/workflow_en.gif" width="100%" alt="StemsForge: YouTube link, separation, stem playback">

</div>

---

## Features

| | |
|---|---|
| **5 AI models** | HTDemucs 4 & 6 stems, BS-Roformer vocals/instrumental, BS-Roformer male/female, MVSep Mega 53 stems, plus your own models |
| **YouTube links** | Paste a link, pick a model, hit *Separate*: StemsForge downloads the audio and does the rest |
| **Any format** | MP3, WAV, FLAC, M4A, OGG, OPUS, AIFF, WMA, APE… and MP4, MKV, MOV, AVI, WEBM video (bundled FFmpeg) |
| **Multitrack player** | Per-stem waveform, volume, mute / solo, meters, A/B against the original, loop |
| **Export** | MP3, WAV, FLAC or M4A, custom mix, and a single **.rar** archive of all stems |
| **Bilingual** | French / English, chosen at first launch |
| **Fully portable** | No install: everything lives in `StemsForge_Data` next to the program |
| **Acceleration** | NVIDIA CUDA (Windows / Linux) and Apple Metal (M1 → M4 Macs) |

<div align="center">
<img src="docs/media/player.gif" width="88%" alt="Multitrack player">
</div>

## Download

Get it from **[Releases](../../releases/latest)**:

| System | File |
|---|---|
| Windows 10 / 11 (x64) | `StemsForge-1.0.0-Windows-x64-portable.rar` |
| Windows + NVIDIA GPU | `StemsForge-1.0.0-Windows-x64-cuda.rar` |
| Linux x86_64 | `StemsForge-1.0.0-Linux-x86_64-cpu.rar` (or `.tar.gz`) |
| Linux + NVIDIA GPU | `StemsForge-1.0.0-Linux-x86_64-cuda.part01.rar` … `part07.rar` |
| macOS Apple Silicon | `StemsForge-1.0.0-macOS-arm64.rar` (or `.zip`) |
| macOS Intel | `StemsForge-1.0.0-macOS-x86_64.rar` (or `.zip`) |

Extract, then run `StemsForge.exe` (Windows), `StemsForge.app` (macOS) or `./StemsForge` (Linux).

> **macOS**: the first time, *right-click → Open* (the app is not Apple-notarized).
> **Multi-part archives**: keep every part in the same folder and open `part01.rar`.

## Usage

1. **Language**: pick Français or English at first launch.
2. **Source**: drop an audio or video file, **or** paste a YouTube link.
3. **Model**: choose an AI model.
4. **Separate**: click *Separate stems*. Models download automatically on first use.
5. **Listen and export**: mix the stems, then *Export* to MP3, WAV, FLAC, M4A or a RAR archive.

<table>
<tr>
<td><img src="docs/screenshots/youtube_en.png" alt="YouTube import"></td>
<td><img src="docs/screenshots/player_en.png" alt="Player"></td>
</tr>
<tr>
<td><img src="docs/screenshots/export_en.png" alt="Export"></td>
<td><img src="docs/screenshots/home_en.png" alt="Home"></td>
</tr>
</table>

### Keyboard shortcuts

`Space` play/pause · `←` `→` ±5 s · `Home` start · `1`–`9` solo stem · `A` A/B original · `L` loop · `Ctrl+O` import · `Ctrl+Y` YouTube link · `Ctrl+E` export.
Loop: drag across the main waveform, double-click to clear.

## Models

| Model | File | Stems | Download |
|---|---|---|---|
| HTDemucs · 4 stems | `htdemucs` | vocals, drums, bass, other | automatic |
| HTDemucs · 6 stems | `htdemucs_6s` | + guitar, piano | automatic |
| BS-Roformer · Vocals / Inst | `model_bs_roformer_ep_368_sdr_12.9628.ckpt` | vocals, instrumental | automatic |
| BS-Roformer · Male / Female | `bs_roformer_male_female_by_aufr33_sdr_7.2889.ckpt` | male, female | automatic |
| MVSep Mega · 53 stems | `mvsep_mega_model_bs_roformer_53_stems_v1.ckpt` | up to 53 | manual ¹ |

¹ Copy the `.ckpt` **and** its `mvsep_mega_model_bs_roformer_53_stems_v1.yaml` into `StemsForge_Data/models/`.
**Custom models**: drop `name.ckpt` + `name.yaml` into `StemsForge_Data/models/custom/`.

## RAR archives

RAR is proprietary, so StemsForge uses the official `rar` tool, which isn't bundled. Install WinRAR (Windows), `rar` (Linux: `sudo apt install rar`; macOS: `brew install --cask rar`), or copy the binary into `bin/`. Without it, a ZIP is offered instead.

## Command line

```bash
StemsForge --separate "concert.mkv" htdemucs_6s
StemsForge --youtube "https://www.youtube.com/watch?v=..." bsr_vocals
StemsForge --check-engine
```

## Building

Python 3.10 → 3.12: `build_scripts/build_windows.bat [cuda]`, `build_scripts/build_linux.sh [cuda]`, `build_scripts/build_macos.sh`. The GitHub Actions workflow builds Windows, Linux, macOS ARM and macOS Intel automatically. Pushing a `v1.0.0` tag also publishes the Release.

## Notes

- Use the YouTube import **only for content you own or are allowed to use**, and respect YouTube's Terms of Service.
- AI model weights remain under their authors' licences.
- Credits: python-audio-separator, Demucs (Meta AI), BS-Roformer (viperx, aufr33, MVSep checkpoints), yt-dlp, Deno, FFmpeg, Qt / PySide6, Inter typeface (SIL OFL).
