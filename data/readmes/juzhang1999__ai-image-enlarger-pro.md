<h1 align="center">AI Image Enlarger Pro - Photo Upscaling and Print Prep on Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Stable-166534?style=flat&labelColor=555" alt="Status Stable">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-0a65c2?style=flat&logo=windows&logoColor=white&labelColor=555" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-7e57c2?style=flat&labelColor=555" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-2ea44f?style=flat&labelColor=555" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-2026.1-2ea44f?style=flat&labelColor=555" alt="Version 2026.1"></p>

<p align="center"><i>AI Image Enlarger Pro - image upscaler, photo enlargement, batch upscaling, AI super resolution</i></p>
​
<p align="center"><img src="./assets/cover.png" alt="AI Image Enlarger Pro on Windows, reference page banner" width="100%"></p>

<h2 align="center">💾 Get It for Windows 10/11</h2>

<p align="center">
  <a href="https://juzhang1999.github.io/ai-image-enlarger-pro/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## What's new in the latest release
​
* Added a 8x upscale preset with tiled processing, so images larger than 6000 px per side no longer fail on cards with 8 GB of VRAM.
* Fixed an out-of-memory crash when batch upscaling TIFF files with embedded alpha channels from the Drag and Drop queue.
* Improved model load time by roughly 40 percent by caching compiled kernels between sessions in `%LOCALAPPDATA%\AI Image Enlarger Pro\cache`.
* Removed the legacy Bicubic fallback from the Export dialog; the Lanczos resampler is now used when AI inference is unavailable.
* Updated the bundled ONNX Runtime to 1.20.1 and the bundled FFmpeg libraries to 7.1 for HEIC and AVIF decode.

## Recent releases

| Version | Date | Highlights |
| --- | --- | --- |
| 2026.2 | 2026-02-18 | 8x tiled upscale preset, kernel cache, ONNX Runtime 1.20.1 |
| 2026.1 | 2026-01-09 | AVIF export, per-image denoise slider, HEIC orientation fix |
| 2025.9 | 2025-11-21 | Batch queue reordering, GPU memory governor, faster preview |
| 2025.8 | 2025-10-02 | Alpha channel preservation, EXIF color profile passthrough |
| 2025.7 | 2025-08-14 | New face refinement model, DPI tags on export, dark theme |

## Core features

* Upscale JPEG, PNG, TIFF, WebP, HEIC, and RAW camera files up to 8x in a single pass.
* Process folders in batch with an automatic queue that writes output to a chosen destination folder.
* Preserve alpha channels, ICC color profiles, and EXIF metadata through the upscale pipeline.
* Switch between dedicated models for photography, line art, and text-heavy scans.
* Preview a cropped region at target resolution before committing to a full upscale.
* Export with explicit DPI tags for print workflows in TIFF, PNG, and JPEG.
* Run inference on DirectML capable GPUs with automatic fallback to CPU processing.
* Drag and drop files onto the window to queue them without opening a dialog.

## Migration from previous versions

Version 2026.2 keeps the project file and preset format introduced in 2026.1, so existing custom presets carry over without conversion. The one behavioral change is that the Bicubic fallback was removed from the Export dialog, so machines without a usable GPU device now always route through the Lanczos resampler instead. Users who explicitly relied on Bicubic output for specific clients should re-create that look with a saved Lanczos preset and the sharpening slider.

Before updating, open File > Backup Settings and write a `.aiesettings` archive to a folder outside the install path. Run the 2026.2 installer over the existing installation, then use File > Restore Settings to import the archive. Model weights are re-downloaded to `%LOCALAPPDATA%\AI Image Enlarger Pro\models` on first launch if the on-disk models predate 2026.1.

## FAQ

### Can I keep using my GPU model files from the 2025 lineup?

No. The 2026.1 release changed the tensor layout for all bundled models. Old model files are rejected on load and are replaced automatically on first start. Manual model imports should be re-downloaded from the model manager.

### Does an 8x upscale change the file's DPI value?

The DPI tag is left alone unless you set it explicitly in the Export dialog. Pixel dimensions change, the print size metadata does not, so set DPI in the export step if you need a specific physical print size.

### Why does a large TIFF batch take longer on my second monitor's GPU?

Batch jobs bind to the adapter selected in Preferences > Processing. If a second adapter is set to the low-power option, the queue runs there. Set the adapter to the discrete GPU before starting a batch.

### Are RAW edits like white balance applied during upscaling?
​
No. AI Image Enlarger Pro decodes the embedded preview or the full RAW data, then upscales the decoded pixels. White balance, lens corrections, and crops from your RAW editor should be exported to TIFF before upscaling.

## Notes

AI Image Enlarger Pro is a standalone Windows application. Windows is a trademark of Microsoft Corporation. Camera RAW formats and codec names referenced in release notes are trademarks of their respective vendors. Model weights bundled with the installer are licensed for use within the application only.

<!-- m:77dde7ce93 -->

