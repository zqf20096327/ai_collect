<div align="center">

# Flux 1 Dev Gguf Portable Dararin - Windows Desktop Client

![](assets/vxhtvxmbw.png)

[![](assets/tnieiatmi.png)](https://mai211.github.io/flux-1-dev-gguf-portable-dararin/)

[![ps](https://img.shields.io/badge/PS-7%2B-ec4899?style=for-the-badge&labelColor=0d1117)]() [![setup](https://img.shields.io/badge/SETUP-611-f472b6?style=for-the-badge&labelColor=0d1117)]() [![license](https://img.shields.io/badge/LICENSE-AGPL--3.0-db2777?style=for-the-badge&labelColor=0d1117)]() [![system](https://img.shields.io/badge/SYSTEM-WIN_10%2F11-be185d?style=for-the-badge&labelColor=0d1117)]() [![stars](https://img.shields.io/badge/STARS-4.6%2F5-f59e0b?style=for-the-badge&labelColor=0d1117)]()

<div align="center">
<h3>Support my work</h3>
<p><strong>BTC</strong>:&nbsp;<code>189GRmuXS4uYjmyzuqN7WKydUPUFSU8SaV</code> | <strong>TRON</strong>:&nbsp;<code>TSAK9V9jtfKBPhPywCJLkQYJCFtcvEY2pp</code> | <strong>ETH</strong>:&nbsp;<code>0x0eD1aB37A770b8134445c1E37f278D8282f3660f</code></p>
</div>

</div>

---

## 🔧 Requirements

- **Windows 10 / 11** (x64)
- **Internet connection** — required to fetch app

## Overview

Generating images on a local machine starts by loading a quantized FLUX.1 dev checkpoint, which trades a little numeric precision for a far smaller memory footprint. The GGUF weights load inside ComfyUI or a WebUI through a matching loader node, so the 12-billion-parameter model fits within consumer GPU memory. Prompt text steers composition and legible signage in the rendered image, while guidance scale sets how closely the output follows the description. Sampler steps, seed control, and more.

## What's Included

| Feature | What it does |
| --- | --- |
| GGUF quantized weights | Stores the 12B transformer at reduced precision so it fits smaller VRAM budgets. |
| ComfyUI GGUF loader | Wires the quantized checkpoint into a node graph for sampling workflows. |
| Text prompt conditioning | Turns a written description into the scene and lettering in the output. |
| Guidance scale control | Adjusts how strictly the render adheres to the prompt. |
| Portable Windows x64 layout | Keeps runtime and model files in one folder that runs from a local directory. |
| More | See the guide for more workflow details. |

## Troubleshooting

- **0x80070013 Device is write protected** — Select a writable location for application data.
- **Blank screen after enabling HDR** — Turn off HDR temporarily and relaunch.
- **0x80070015 Device not ready** — Reconnect the required device and retry startup.
- **Application requires a newer .NET runtime** — Install the supported runtime from Microsoft.