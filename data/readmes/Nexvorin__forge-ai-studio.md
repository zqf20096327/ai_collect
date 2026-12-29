<div align="center">

<img src="docs/screenshots/v030/banner.png" width="100%" alt="Forge AI Studio · Reforge 0.3.0">

<a href="https://github.com/Nexvorin/forge-ai-studio/releases/tag/v0.3.0"><img src="docs/screenshots/v030/version.png" width="73" alt="v0.3.0"></a> &nbsp; <a href="docs/INSTALL.en.md"><img src="docs/screenshots/v030/windows.png" width="112" alt="Windows x64"></a> &nbsp; <a href="LICENSE.txt"><img src="docs/screenshots/v030/terms.png" width="100" alt="Free application"></a>

**Train neural networks on your PC. Start with a built-in lesson, no code or account required.**

### [Download for Windows x64](https://github.com/Nexvorin/forge-ai-studio/releases/download/v0.3.0/Forge-AI-Studio-0.3.0-windows-x64.exe)

[Русский](README.ru.md) · [Release notes](https://github.com/Nexvorin/forge-ai-studio/releases/tag/v0.3.0) · [SHA-256](https://github.com/Nexvorin/forge-ai-studio/releases/download/v0.3.0/SHA256SUMS) · [Install](docs/INSTALL.en.md) · [First lesson](docs/QUICKSTART.en.md)

</div>

The installer is unsigned. Setup downloads another 342 MB for CPU use. [NVIDIA CUDA](docs/GPU.en.md) is optional.

![Home, with three project types and two completed runs](docs/screenshots/v030/home-en.png)

## What will you teach your model?

| Start with a lesson | Try it on your own data |
| --- | --- |
| [**Language**](docs/LANGUAGE.en.md) · Route a parcel from a short message | Train a Transformer, fine-tune with SFT or LoRA, compare replies and look up passages in local documents. |
| [**Recognition**](docs/VISION.en.md) · Tell cats from dogs | Label photos with boxes or masks. Train for classification, detection or segmentation. Test on a new picture or video. |
| [**Image generation**](docs/IMAGING.en.md) · Draw a small landscape from a caption | Build a U-Net or DiT, choose diffusion or Flow Matching and optionally add a VAE. Train with text now or [attach an encoder later](docs/ENCODERS.en.md). |

## Your first run

1. [Check the installer](docs/INSTALL.en.md) and choose a new local folder. Keep the CPU option for a first experiment.
2. Open **Forge AI Studio.exe** in that folder. Select **Home → Start lesson** and prepare the 48 included cat and dog photos.
3. Choose **Quick experiment**, train and then open **Validation**. Try the test split and compare the predictions with the labels. For a useful comparison, keep the same split when changing one setting.
4. Reopen the result under **Projects**. Use **Basic** for guided steps or switch to **Pro** for architecture, learning rates and component controls.

Already using 0.2.0? [Copy your library safely](docs/MIGRATION.en.md) before resuming a project.

## Inside the studio

| [Training and validation](docs/VISION.en.md) | [Testing a new photo](docs/GALLERY.md) |
| --- | --- |
| ![A validation curve and a cat prediction during training](docs/screenshots/v030/training.png) | ![A dog predicted on the held-out split](docs/screenshots/v030/test-dog.png) |
| [**Chat with a small Transformer**](docs/LANGUAGE.en.md) | [**Generate from a caption**](docs/IMAGING.en.md) |
| ![The trained parcel model chooses the green bin](docs/screenshots/v030/language-chat-en.png) | ![A 48 by 32 sample enlarged in the studio](docs/screenshots/v030/generation.png) |

[Open the gallery](docs/GALLERY.md) · [Watch startup](docs/screenshots/v030/startup.gif) · [Watch training](docs/screenshots/v030/training.gif) · [Explore the ten lessons](docs/screenshots/v030/lessons-en.png)

The classifier shown used a compatible ResNet-18 with imported weights. It got **4 of 4** test photos right. A small network trained from scratch got **3 of 4**. Each photo changes the score by 25 percentage points. The built-in generator learned from 54 synthetic landscapes at **48 × 32**. The gallery shows its enlarged output. Home illustrations are artwork.

## What you need

- **Windows x64**, tested on Windows 11, and the Microsoft Visual C++ x64 runtime. Setup includes Python. Allow 3 GiB of free disk space plus room for your projects.
- **CPU** works for all three introductory examples. After setup the lessons run locally. [Offline installation](docs/INSTALL.en.md#offline-installation) is available with verified archives.
- **Optional NVIDIA acceleration** needs a compatible driver, a 2.26 GB download and another 10 GiB of free disk space. [Check your hardware](docs/HARDWARE.en.md) before increasing the batch size.

## Limits and next steps

The tested models are small. Billion-parameter configurations were assessed by calculation. A tiny text-conditioned model passed 80 of 80 checks on held-out examples with familiar descriptions, but only 1 of 80 on combinations it had never encountered. See [measurements](docs/IMAGING.en.md), [test scope](docs/TESTS.en.md) and [known limitations](docs/LIMITS.en.md).

Next priorities include testing more hardware, evaluating larger training runs and improving text control on unfamiliar combinations. There is no release date for these experiments.

[All guides](GUIDE.md#english) · [FAQ](docs/FAQ.en.md) · [Formats](docs/FORMATS.en.md) · [Troubleshooting](docs/TROUBLESHOOTING.en.md) · [Changelog](CHANGELOG.en.md) · [0.2.0 archive](https://github.com/Nexvorin/forge-ai-studio/releases/tag/v0.2.0)

[Privacy](PRIVACY.en.md) · [Report a security issue](SECURITY.en.md) · [Security review](docs/SECURITY-REVIEW.en.md) · [Build guide](docs/BUILD.en.md) · [Components](THIRD_PARTY_NOTICES.md)

The [free application license](LICENSE.txt) does not grant redistribution rights for modified Forge source. Electron uses FFmpeg under LGPL 2.1 or later. [Corresponding FFmpeg source and patches](https://github.com/Nexvorin/forge-ai-studio/releases/download/v0.3.0/Forge-0.3.0-FFmpeg-source.zip).
