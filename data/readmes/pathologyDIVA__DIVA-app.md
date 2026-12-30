<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/logo-dark.svg">
    <img src="docs/logo-light.svg" alt="DIVA" width="320">
  </picture>
</p>

# Pathology DIVA

**The Pathology Digital Image Viewer & Analyzer:** a free, open-source Windows app for whole-slide pathology images. View,
annotate and measure tissue, and train your own AI models. It all runs on your own computer, with no coding and no cloud.

<p align="center"><b><a href="https://github.com/pathologyDIVA/DIVA-app/releases/latest">Download DIVA for Windows</a></b> &nbsp;·&nbsp; <a href="docs/user-guide.md">User guide</a></p>

<p align="center"><img src="docs/screenshot.png" alt="DIVA showing a slide colored by its AI features" width="900"></p>

DIVA is for pathologists and researchers who want to use AI on their slides without writing code. It works alongside QuPath:
annotations move both ways.

## What you can do with it

- **View** slides from most scanners smoothly, with overview, measurements, display levels and color profiles.
- **Annotate** with shapes, freehand and a smart wand that follows the tissue. Import and export GeoJSON, which QuPath can
  use too.
- **Find tissue and nuclei** in H&E and IHC slides, ready to use.
- **Train your own models** on your annotations: tissue areas, pixel-level segmentation and cell types. DIVA checks each model
  on examples it held back.
- **Explore tissue with AI embeddings:** color maps, clustering, finding similar tissue with one click, and classifying whole
  slides from slide labels alone (MIL).
- **Align serial sections** with different stains, view them side by side and copy annotations between them.
- **Quantify** many slides at once: areas, cell densities, distance bands around a tumor edge and distances between cell types,
  as one table (CSV).
- **Ask the built-in assistant** how to do something. It's optional, and works with the provider you choose or a server of your
  own.

## Install

You need Windows 10 (64-bit) and 2 GB of free disk space. DIVA hasn't been tested on Windows 11 yet. A graphics card makes the AI
features faster, but isn't required. An NVIDIA card is needed only to *train* area segmentation and cell phenotyping models.

1. [Download the installer](https://github.com/pathologyDIVA/DIVA-app/releases/latest): on that page, click **DIVA-Setup-….exe** under **Assets**.
2. Run it. It doesn't need administrator rights.
3. If Windows says it "protected your PC", click **More info**, then **Run anyway**. This appears because the installer isn't
   signed.
4. Open DIVA from the Start menu or the desktop. The first start can take up to a minute.

The [user guide](docs/user-guide.md) takes it from there. It's also in DIVA, under **Help > User guide**.

## Your first five minutes

No slide at hand? Download
[CMU-1-Small-Region.svs](https://github.com/pathologyDIVA/DIVA-app/releases/download/v1.2.0/CMU-1-Small-Region.svs), a small
public-domain sample (2 MB) from the OpenSlide project.

1. **Open it.** Choose **File > Add slides…**, pick the file, then double-click it in the list on the left.
2. **Try the wand.** Click the wand button on the right edge of the slide and brush over some tissue. The outline follows its
   edges.
3. **Let the AI look at it.** In the **Explore** tab, open **Create embeddings** and click **Create for open slide**.
4. **Find similar tissue.** Open **Morphology search**, click **Pick example**, then click a spot on the slide. The brighter an
   area gets, the more it looks like your example.

## Slide formats

| Format | File type |
| --- | --- |
| Aperio | `.svs` |
| Hamamatsu | `.ndpi`, `.vms`, `.vmu` |
| 3DHISTECH | `.mrxs` |
| Leica | `.scn` |
| Roche Ventana | `.bif` |
| DICOM | `.dcm` |
| OME-TIFF, Philips TIFF and other tiled TIFF | `.tif`, `.tiff` |
| Not tested yet: Olympus, Zeiss, Philips iSyntax, KFBio | `.vsi`, `.czi`, `.isyntax`, `.kfb` |

Brightfield slides (such as H&E and IHC) only. Fluorescence isn't supported.

## Your data stays with you

DIVA has no account and no telemetry. Your work is saved in `Documents\DIVA`, and your slide files are never changed. Nothing is
sent anywhere unless you set up the assistant. See
[What leaves your computer](docs/how-it-works.md#what-leaves-your-computer).

## Documentation

- [User guide](docs/user-guide.md): how to use DIVA, step by step
- [How DIVA works](docs/how-it-works.md): the methods behind each analysis, their limits and the papers to cite
- [Third-party notices](THIRD_PARTY_NOTICES.md): everything DIVA is built on, with licenses

## Run it from the source code

You need [Python](https://www.python.org/downloads/) 3.14.10 or newer.

Double-click `run_app.bat`. The first time, it makes a local environment in `.venv` and installs the packages, which takes a few
minutes. Or in PowerShell:

```powershell
python -m venv .venv
.venv\Scripts\python -m pip install -r requirements.txt
.venv\Scripts\python -m workbench
```

**Slide alignment** needs a few more packages, once:

```powershell
.venv\Scripts\python -m pip install --no-deps --only-binary=:all: --no-binary=pyvips -r requirements-align.txt
.venv\Scripts\python -m pip install --no-deps --only-binary=:all: valis-wsi==1.2.0
.venv\Scripts\python tools\valis\patch_valis.py
```

The embeddings and alignment models are downloaded the first time you use them.

### What's in the repository

| Folder | What it holds |
| --- | --- |
| `workbench/` | The app (Python, PySide6). Start with `app.py`; each module says at its top what it does |
| `docs/` | The user guide and the methods |
| `tests/` | The check suites. See [`tests/README.md`](tests/README.md) |
| `tools/` | Scripts that make the bundled models and the logo, the changes to VALIS, and the installer |
| `data/sample-slides/` | Where the tests look for public slides. [`SOURCES.md`](data/sample-slides/SOURCES.md) says where to get them |

## Feedback

Found a bug or missing something? Open an issue on GitHub. **Help > Copy this session's log** gives you details to paste in, but
read them first: they include slide and folder names.

## Who makes it

DIVA is made by Daniel Martin. Bug reports and ideas are very welcome. DIVA isn't set up to take code contributions yet, so please
open an issue before you work on a change.

## Citing DIVA

If you use DIVA in your research, please cite it. **Cite this repository**, on the right side of this page, gives you the reference.
For the models and methods behind an analysis, see [How DIVA
works](docs/how-it-works.md).

## License

[Apache License 2.0](LICENSE). You can use, change and share DIVA for free, also commercially. The software and models it's built
on keep their own licenses: see the [third-party notices](THIRD_PARTY_NOTICES.md).
