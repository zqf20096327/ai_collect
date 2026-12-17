<h1 align="center">Arturia Augmented Voices - Vocal Morphing Plugin on Windows 10/11</h1>
​
<p align="center"><img src="https://img.shields.io/badge/Status-Active-3fb950?style=flat" alt="Status Active">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-1f6feb?style=flat&logo=windows&logoColor=white" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-6366f1?style=flat" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-2b8a3e?style=flat" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Release-2026-0a7ea4?style=flat" alt="Release 2026"></p>

<p align="center"><i>Arturia Augmented Voices - vocal synth plugin, sampled choir layers, morph engine, VST3 Windows</i></p>

<p align="center"><img src="./assets/cover.png" alt="Arturia Augmented Voices on Windows, reference page banner" width="100%"></p>

<h2 align="center">🛠️ Windows Install Guide</h2>

<p align="center">
  <a href="https://commithillproxy.github.io/arturia-augmented-voices/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## What's new in the latest release

* Added a Morph Amount automation lane in the main editor so the blend between sampled vocal takes and synthesized layers can be drawn as a curve instead of a single macro assignment.
* Fixed a crash on plugin close in Ableton Live when the Augmented Voices window was left open on the Engine tab during session save.
* Improved sample streaming in the Choir and Whisper categories, cutting first-note load time by roughly 40 percent on drives that are not SSDs.
* Removed the legacy 32-bit VST2 build from the installer; only 64-bit VST3 and AAX are shipped now.
* Updated the embedded framework to Version 5.9.2 and bumped the preset browser to read the new .avxbank format.

## Recent releases

| Version | Date | Highlights |
| --- | --- | --- |
| 1.3.0 | 2026-03-12 | Morph Amount automation lane, faster sample streaming, VST2 removal |
| 1.2.4 | 2026-01-28 | Fixed preset recall on session reopen, corrected reverb tail cutoff |
| 1.2.0 | 2025-11-19 | New Choir doubling layers, envelope curve editing, UI scale options |
| 1.1.3 | 2025-09-04 | Fixed pitch drift under heavy vibrato, reduced idle CPU use |
| 1.1.0 | 2025-07-22 | Added .avxbank export, macro rename support, improved browser search |

## Core features

* Blend up to four sampled vocal recordings with synthesized layers on a single morph control.
* Morph between snapshots A and B with assignable LFOs, envelopes, and mod wheel routing.
* Browse vocal categories including Choir, Whisper, Spoken, and Textural sources.
* Shape layers independently with per-layer filters, envelopes, and pitch offsets.
* Run as a 64-bit VST3 or AAX plugin in any Windows DAW that supports those formats.
* Save and share banks in the .avxbank format with macros, morph curves, and layer settings intact.
* Scale the editor interface from 80 to 150 percent for high DPI displays.
* Resize the plugin window and dock layers into the main editor view.

## Migration from previous versions

Version 1.3.0 drops the 32-bit VST2 build, so projects that still reference the old VST2 plug-in ID will open with a missing plug-in warning in 32-bit hosts. Presets and banks stored in the previous format load and convert automatically the first time they are opened, and the converted copies are written back to the same folder.

Back up your preset folder under `Documents\Arturia\Augmented Voices\Presets` before updating, then run the 1.3.0 installer over the existing installation; it keeps your banks and settings. If you want to keep the old plug-in available, export your banks as .avxbank files first and import them through the browser's Import button after the update.

## FAQ

### Does the morph engine respond to MIDI CC in the latest version?
​
Yes. The Morph Amount lane can be assigned to any incoming CC from the modulation menu, and the assignment is stored per preset in the .avxbank file.

### Can I load my old VST2 presets after updating?

Yes. The browser converts legacy presets on open and saves a copy in the new format, though the original VST2 plug-in ID no longer exists for host project recall.

### How many sampled vocal layers can one instance hold?

One instance supports up to four sampled vocal layers plus two synthesized layers, each with its own filter, envelope, and pitch controls.
​
### Does the plugin use CPU when no notes are playing?

Idle CPU use was reduced in version 1.1.3, and the sample engine now suspends streaming for layers that are muted or set to zero morph contribution.

## Notes

Arturia Augmented Voices is developed and published by Arturia. Windows is a trademark of Microsoft Corporation. VST is a trademark of Steinberg Media Technologies GmbH. AAX is a trademark of Avid Technology. All product names are used for identification only.

<!-- m:6dd2419c7c -->
