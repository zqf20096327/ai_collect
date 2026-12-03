<a id="top"></a>

<div align="center">

# Upscayl

**Upscale images 4× with AI — free, offline, no watermarks.**

Turn a 500 px photo into a sharp 2000 px print. Real-ESRGAN models, GPU acceleration and batch mode.
Nothing is uploaded anywhere.

[![Version](https://img.shields.io/badge/version-2.16.0-2ea043?style=for-the-badge&labelColor=0d1117)](#download)
[![License](https://img.shields.io/badge/license-AGPL--3.0-2ea043?style=for-the-badge&labelColor=0d1117)](#license)
[![Platform](https://img.shields.io/badge/platform-Windows%2010%20%7C%2011-1f6feb?style=for-the-badge&labelColor=0d1117)](#download)

[![Download](https://img.shields.io/badge/⬇_Download_for_Windows-2ea043?style=for-the-badge&logo=windows&logoColor=white)](../../releases/latest)

[English](#top) · [Deutsch](#deutsch) · [Français](#francais)

</div>

---

## Why Upscayl

Most "AI upscaler" sites are a queue, a credit counter and a 2 MP limit. Upscayl runs the model on
your own GPU: no queue, no upload, no resolution cap, and the output keeps the original file name next
to a `_upscayl_4x` suffix.

The models are trained on different content, so you pick one per job:

| Model | Best for |
| --- | --- |
| `upscayl-standard-4x` | Photos, everyday material |
| `upscayl-lite-4x` | Fast previews on weak GPUs |
| `remacri-4x` | Textures, detail-heavy images |
| `ultramix-balanced-4x` | A bit of everything |
| `ultrasharp-4x` | Product shots, icons, sharp edges |
| `digital-art-4x` | Illustrations, anime, 3D renders |

## Features

- 🖼 **4× upscaling** with Real-ESRGAN and community models; double-upscale for 16×
- 🚀 **GPU accelerated** — Vulkan on NVIDIA, AMD and Intel GPUs
- 📂 **Batch mode** — drop a folder, upscale every image, keep the folder structure
- 🧠 **TTA mode** — slower, slightly cleaner edges for final renders
- 🎛 **Custom output folder**, PNG/JPG/WEBP output, quality control
- 🔒 **Fully offline** after install — no telemetry, no accounts, no watermarks

## Download

| Format | File | Best for |
| --- | --- | --- |
| **Installer** | `Upscayl-2.16.0-win-x64.exe` | Normal install, Start menu shortcut, GPU autodetect |
| **Portable** | `Upscayl-2.16.0-portable.zip` | USB stick, no installation, no admin rights |

Get the latest build: **[Releases →](../../releases/latest)**

## Install

**Installer**

1. Download `Upscayl-2.16.0-win-x64.exe` and run it.
2. Choose the install folder and finish the setup.
3. Launch **Upscayl** from the Start menu.

**Portable**

1. Download `Upscayl-2.16.0-portable.zip`.
2. Unpack anywhere and run `Upscayl.exe`.

> Windows may show *"Windows protected your PC"* — click **More info → Run anyway**.

## Quick start

1. Open Upscayl and pick an **image** or a **folder**.
2. Select a model — `upscayl-standard-4x` is a good default.
3. Choose the output folder and press **Upscayl**.
4. Compare with the slider; results are saved next to the originals.

## FAQ

<details>
<summary><b>Do I need a dedicated GPU?</b></summary>
No, but it helps a lot. Integrated Intel/AMD GPUs work through Vulkan. On a CPU-only machine expect
roughly 20–40× longer run times per image.
</details>

<details>
<summary><b>Why is the output blurry?</b></summary>
Try `ultrasharp-4x` or `remacri-4x`, enable TTA, and avoid upscaling images that are already heavily
compressed. Upscaling cannot recreate detail that was destroyed by JPEG at quality 40.
</details>

<details>
<summary><b>Can I use the results commercially?</b></summary>
Yes. The license covers the software, not the images you process.
</details>

<details>
<summary><b>Where are my images stored?</b></summary>
Wherever you point the output folder. By default, next to the source file. Nothing is sent over the
network.
</details>

<details>
<summary><b>The installer is flagged by antivirus / SmartScreen.</b></summary>
False positive from the unsigned Electron wrapper. Use <b>More info → Run anyway</b>. Add an exclusion
if your AV quarantines the portable build.
</details>

<details>
<summary><b>Does it work on Windows 7?</b></summary>
No. Vulkan drivers on Windows 7 are too old; use Windows 10 or 11.
</details>

## Feedback

Bugs and model suggestions go to [Issues](../../issues); before/after comparisons and tips to
[Discussions](../../discussions).

## License

AGPL-3.0. Based on the original [Upscayl](https://github.com/upscayl/upscayl) project.

---

<a id="deutsch"></a>
## 🇩🇪 Deutsch

**Upscayl — Bilder mit KI 4× vergrößern, kostenlos und offline.**

Aus einem 500-Pixel-Foto wird ein scharfes 2000-Pixel-Bild. Real-ESRGAN-Modelle, GPU-Beschleunigung
und Stapelverarbeitung. Nichts wird hochgeladen.

**Funktionen**

- 🖼 4×-Vergrößerung, optional 16× per Doppellauf
- 🚀 Vulkan auf NVIDIA-, AMD- und Intel-GPUs
- 📂 Stapelmodus für ganze Ordner
- 🧠 Sechs Modelle für Fotos, Texturen, Produktbilder und Illustrationen
- 🔒 Keine Wasserzeichen, keine Konten, keine Telemetrie

**Installation**

1. Installer oder portables ZIP von den **[Releases](../../releases/latest)** laden.
2. Installieren bzw. entpacken und starten (bei SmartScreen: **Weitere Informationen → Trotzdem ausführen**).
3. Bild oder Ordner wählen, Modell aussuchen, **Upscayl** drücken.

[⬆️ English](#top) · [Français](#francais)

---

<a id="francais"></a>
## 🇫🇷 Français

**Upscayl — agrandissez vos images 4× grâce à l'IA, gratuitement et hors ligne.**

Transformez une photo de 500 px en un tirage net de 2000 px. Modèles Real-ESRGAN, accélération GPU et
traitement par lots. Aucun envoi sur Internet.

**Fonctionnalités**

- 🖼 Agrandissement 4×, jusqu'à 16× en double passe
- 🚀 Vulkan sur GPU NVIDIA, AMD et Intel
- 📂 Mode lot pour des dossiers entiers
- 🧠 Six modèles : photos, textures, produits, illustrations
- 🔒 Sans filigrane, sans compte, sans télémétrie

**Installation**

1. Téléchargez l'installateur ou le ZIP portable depuis les **[Releases](../../releases/latest)**.
2. Installez, ou décompressez et lancez (SmartScreen : **Informations complémentaires → Exécuter quand même**).
3. Choisissez une image ou un dossier, sélectionnez un modèle, cliquez sur **Upscayl**.

[⬆️ English](#top) · [Deutsch](#deutsch)
 
 
 
 
 
 
 
 
 
 
 
 
 
