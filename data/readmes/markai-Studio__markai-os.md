<p align="center">
  <img src="docs/demo.gif" alt="Markai OS demo: you talk to your PC and it does it" width="320">
</p>

<h1 align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="sistema/debian/tema/kit/logo/markai-os-oscuro.svg">
    <img src="sistema/debian/tema/kit/logo/markai-os-claro.svg" alt="Markai OS" width="360">
  </picture>
</h1>

<p align="center">
  <b>Talk to your PC. It does what you ask.</b><br>
  A free, open-source Linux distro based on Kubuntu, with a voice agent at its core. Its safety brakes live in code, not in the AI.
</p>

<p align="center"><b>English</b> · <a href="README.es.md">Español</a> · <a href="README.it.md">Italiano</a></p>

<p align="center">
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-GPL--3.0-blue" alt="GPL-3.0"></a>
  <img src="https://img.shields.io/badge/status-beta-orange" alt="Beta">
  <img src="https://img.shields.io/badge/based%20on-Kubuntu-0079C1" alt="Based on Kubuntu">
  <a href="https://distrowatch.com/"><img src="https://img.shields.io/badge/DistroWatch-waiting%20list-6a5acd" alt="DistroWatch waiting list"></a>
  <a href="https://github.com/markai-Studio/markai-os/stargazers"><img src="https://img.shields.io/github/stars/markai-Studio/markai-os?style=social" alt="GitHub stars"></a>
</p>

<p align="center">
  <a href="https://markaistudio.com/en/markai-os"><b>⬇ Download Markai OS</b></a> ·
  Beta · English, Spanish and Italian · GPL-3.0
</p>

---

## Why

An AI agent that can touch your computer can also get things wrong, or be tricked by something it reads. So in Markai OS the brakes are part of the system, not a polite request to the model: nothing delicate happens without your "yes".

## What it does

- **Talks and listens.** You speak, it answers out loud. Offline too.
- **Several things in one sentence.** "Set an alarm for 7 and add bread to the list" — done in one go.
- **Learns your routines.** "Give me a summary every morning at 7" or "work mode", and it runs on its own.
- **Asks before anything important.** "Install VLC" → "Should I do it?" → you say yes.

## Security by design

The AI only proposes. Every action goes through `decidir()` in [`v3/nucleo/frenos.py`](v3/nucleo/frenos.py) before anything is touched. Levels, enforced in code:
- **Free:** everyday and reversible actions (deleted files go to the trash first).
- **Needs your "yes":** important actions, like installing a program.
- **Button or one-time code only:** the most delicate ones.
- **Never:** deleting your whole folder, touching key or password files, handling passwords or payments. Not even with your "yes".
- **Terminal:** it never opens a terminal window. It runs one command at a time, shown in full, after your "yes"; anything risky or as root needs a one-time code. File actions stay inside your home folder and your USB drive.

Anything it reads from outside (a web page, an email) is never treated as an order. Read the code.

## Online or offline

Everyday tasks are handled on your own computer, without any online service. Online it's better: during setup you can connect a **free** Groq or Gemini account and it answers much faster (what you ask that AI goes through their service). It also tells you when there's an update.

## Download

**https://markaistudio.com/en/markai-os** → "Download Markai OS". The ISO is **4.8 GB** (too big for GitHub Releases); the SHA256 checksum is on that page.

## Requirements

- A 64-bit PC (Intel or AMD) with **UEFI**. Legacy BIOS machines won't boot it.
- A **USB stick of 8 GB** or more.

We test it on a laptop that's more than 12 years old (with UEFI); newer hardware is faster.

## Install

1. **Download** the ISO.
2. **Write it to the USB stick** with [balenaEtcher](https://etcher.balena.io/) or [Rufus](https://rufus.ie/). Everything on the stick is erased.
3. **Boot from the USB**: plug it in, power on and press the boot-menu key (usually F12, F11 or Esc). Pick the USB and follow the steps.

You can try it live before installing, and install it next to Windows (first disable Fast Startup and BitLocker in Windows; pick the "UEFI:" entry when booting).

## The code

| Folder | What's inside |
|---|---|
| [`v3/`](v3) | The agent: engine, arm (actions), bar, dock, voice and hearing |
| [`sistema/`](sistema) | What turns Kubuntu into Markai OS: theme, installer, ISO and signed updates |
| [`agente/`](agente) | The brakes and the tests of the first agent version |

## Bugs, ideas and contributing

- Found a bug or have an idea? Open an issue, or write to **info@markaistudio.com**.
- Pull requests are welcome — translations and testing on different hardware help a lot. It's a beta: no warranty.

## Licenses

- **Code:** GPL-3.0-or-later ([`LICENSE`](LICENSE)).
- **Artwork** (wallpapers, theme, icons, recorded voice…): CC BY-SA 4.0 ([`LICENSE-ARTE`](LICENSE-ARTE)).
- **Third-party** (models, fonts, programs): each under its own license ([`CREDITOS.md`](CREDITOS.md)).
- "Markai", "Markai OS" and the logo are trademarks of Markai Studio ([`MARCA.md`](MARCA.md)).

<p align="center"><b>⭐ If you like it, star the repo — it's how others find it.</b></p>

<p align="center">Markai Studio · <a href="https://markaistudio.com">markaistudio.com</a></p>
