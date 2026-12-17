<h1 align="center">Motu Digital Performer 11 - Multitrack Audio and MIDI Workstation on Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Active-2ea44f?style=flat" alt="Status Active">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-2563eb?style=flat&logo=windows&logoColor=white" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-6f42c1?style=flat" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-2b8a3e?style=flat" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-2026.1-e11d48?style=flat" alt="Version 2026.1"></p>

<p align="center"><i>Motu Digital Performer 11 - multitrack audio recording, MIDI sequencing, film scoring tools, Windows DAW, audio mixing</i></p>

<p align="center"><img src="./assets/cover.png" alt="Motu Digital Performer 11 on Windows, reference page banner" width="100%"></p>

<h2 align="center">💻 Run the Setup</h2>

<p align="center">
  <a href="https://mohansari230.github.io/motu-digital-performer-11/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## What's new in the latest release

* Added track-level articulation maps in the MIDI Editor, letting you assign and switch playing styles per clip without touching the project-wide map.
* Fixed a crash that occurred when opening projects containing more than 512 automation lanes on a single aux track.
* Improved multi-file bounce performance: rendering a 24-stem film mix to WAV now finishes roughly 30 percent faster on SSD storage.
* Removed the legacy OMF export entry from the File > Export menu; AAF and Final Cut Pro XML remain available.
* Updated the bundled MOTU Audio Drivers package to 6.0.8 for Windows 11 24H2 compatibility.

## Recent releases

| Version | Date | Highlights |
| --- | --- | --- |
| 11.42.3 | 2026-02-18 | Articulation maps, multi-file bounce speedup, OMF export removed |
| 11.41.1 | 2025-11-06 | Clips window zoom fix, VST3 scanning rebuild, Win11 24H2 driver |
| 11.40.0 | 2025-08-22 | Chunk folder export, undo history doubling, score editor reflow |
| 11.32.2 | 2025-05-13 | Console EQ smoothing, timecode grid fix, AAF import patch |
| 11.30.0 | 2025-02-27 | Per-clip freeze, improved note editor scrolling, MIDI import fixes |

## Core features

* Records and edits unlimited audio and MIDI tracks with sample-accurate sync across multiple interfaces.
* Includes the Chunks window for organizing sequences, songs, and V-racks inside a single project file.
* Provides a notation and score editor with lyric entry, dynamics, and drum notation alongside the piano roll.
* Supports film scoring workflows with video playback in a floating movie window, tempo maps, and hit-point detection.
* Ships the Mixing Board console with per-track EQ, dynamics, and six send buses routed for sidechain and stem mixing.
* Bounces song, chunk, or selection to multiple audio files in one pass, including stem and surround formats.
* Handles VST2, VST3, and AU-style plugin chains through the Audio Plugins window with per-insert level and latency compensation.
* Offers pitch and time stretching, comp tracking for take layers, and spectral editing in the Wave Editor.

## Migration from previous versions

Projects saved in Digital Performer 10 open in 11 with sessions, plug-in assignments, and audio files intact, but the preferences file format changed: pitch and tempo settings are now stored in a per-project file rather than the global Digital Performer Preferences. The OMF export command is gone, and old cue sheets referencing it need to be re-exported as AAF. Bundled plug-ins from version 10 that are not part of version 11 are no longer scanned at startup.
​
Before installing, export your version 10 preferences from Setup > Preferences > Save Preferences to a folder outside the program directory, and copy any custom templates and drum maps out of the version 10 Application Support folder. Install version 11 alongside version 10 (the installers use separate directories), then use Setup > Preferences > Import Preferences to load the exported file. Open a few older projects and confirm plug-in resolution before removing version 10.

## FAQ

### Does version 11 still support my older MOTU audio interface?

Yes. Interfaces that worked under the bundled MOTU Audio Drivers in version 10 continue to work in 11, though the driver package is updated to 6.0.8 and must be installed after the main application on Windows 11 24H2.

### Can I run a version 10 project that uses an OMF workflow?

The project itself opens normally, but the OMF export command no longer exists. Re-export the cue from File > Export > AAF, or keep version 10 installed on a second machine if a client requires OMF deliverables.

### How do articulation maps differ from keyswitches I already set up?

Existing keyswitch notes still play back as before. Articulation maps add a separate per-clip layer, so you can leave keyswitch notes in place and switch styles from the MIDI Editor without rewriting the part.
​
### Where did my custom drum map and template go after upgrading?

They remain in the version 10 support folder until you copy them. Move the files into the version 11 Application Support folder, or set the path in Setup > Preferences > General, then restart Digital Performer to rescan them.

## Notes

Digital Performer is a trademark of MOTU, Inc. Windows is a trademark of Microsoft Corporation. Version numbers, release dates, and feature descriptions here are for reference and may differ from official vendor documentation. Consult MOTU for the authoritative release notes and licensing terms.

<!-- m:385bd1ad16 -->
