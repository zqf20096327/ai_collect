<h1 align="center">Audio Imperia Talos Vol 1 - Cinematic Brass Sample Library on Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Working-44cc11?style=flat" alt="Status Working">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-1668b0?style=flat&logo=windows&logoColor=white" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-8957e5?style=flat" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-2b8a3e?style=flat" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-2026.1-3178c6?style=flat" alt="Version 2026.1"></p>

<p align="center"><i>Audio Imperia Talos Vol 1 - cinematic brass library, trailer scoring, film ensemble samples, Kontakt instrument</i></p>
​
<p align="center"><img src="./assets/cover.png" alt="Audio Imperia Talos Vol 1 on Windows, reference page banner" width="100%"></p>
​
<h2 align="center">Windows Install Guide</h2>

<p align="center">
  <a href="https://tendaikuznetsov.github.io/audio-imperia-talos-vol-1/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>
​
## What's new in the latest release

* Added a new Low Brass Ensemble articulation set with 12 round robin layers mapped across C1 to B2.
* Fixed a voice stealing issue where sustained horn notes cut off early when Dynamics wheel automation was written.
* Improved disk streaming performance so first-note latency on the Master Patch dropped to under 120 ms on NVMe drives.
* Removed the legacy 16-bit sample folder from the default library path, cutting install size by roughly 4 GB.
* Updated the bundled Kontakt factory script to version 8.2.1 for compatibility with the current Windows 10/11 Kontakt player build.

## Recent releases

| Version | Date | Highlights |
| --- | --- | --- |
| 2026.3.1 | 2026-02-18 | Low Brass articulation set, voice stealing fix, smaller install |
| 2026.2.0 | 2025-11-04 | Master Patch streaming rework, new dynamics curve, script update |
| 2026.1.2 | 2025-08-22 | Trumpet legato fix, mic mix presets, snapshot browser sorting |
| 2025.4.0 | 2025-05-09 | Extended range trombones, purge unused samples, 24-bit sessions |
| 2025.3.1 | 2025-02-27 | Horn a2 rebuild, reverb impulse update, installer path fix |

## Core features

* Layers ensemble brass recordings (horns, trumpets, trombones, low brass) into a single Master Patch for trailer and film cues.
* Ships separate close, room, and hall microphone positions with independent level and pan controls.
* Provides eleven dynamic layers per instrument with crossfade control via the mod wheel.
* Includes articulation switching for sustains, staccato, marcato, rips, and falls on the keyswitches C0 through B0.
* Supports time-sync tremolo and measured trills locked to the host tempo.
* Stores per-articulation mic mixes as snapshots recallable from the instrument's snapshot browser.
* Runs inside the Kontakt player or Kontakt full version on Windows 10 and 11, 64-bit only.
* Offers a purge function that unloads unused samples per articulation to reduce memory use.

## Migration from previous versions

Version 2026.3 changes the default library folder structure: the legacy 16-bit sample directory is no longer installed, and the old 2025.4 snapshot files are stored under a new path in Documents. Any host project that pointed directly at the old 16-bit folder will fall back to the 24-bit recordings on load, so check your mic mix levels before committing a cue. The Kontakt script version requirement also moved to 8.2.1, meaning projects saved with older script versions will prompt for a reload on open.

Back up your existing snapshot folder from `C:\Users\<you>\Documents\Audio Imperia\Talos Vol 1\Snapshots` to a separate drive before updating. Run the 2026.3.1 installer, let it relocate the library to the new path, then re-import your snapshots through the snapshot browser's Import command. Reopen each scoring project, confirm the Master Patch loads without a missing samples warning, and re-save the session.

## FAQ

### Can I run the Master Patch and the individual instrument patches at the same time?

Yes, but each instance loads its own sample pool, so keep an eye on total memory. The purge function in each instance unloads samples for articulations you are not currently triggering.

### Which microphone positions are included in the default mix?

The default snapshot blends close and room mics at equal level with the hall mic pulled back. The mix is fully editable per articulation and can be saved as your own snapshot.

### Does the library follow host tempo for tremolo and trill articulations?

Measured tremolo and trill patches sync to the host tempo. Free tremolo stays independent of tempo so you can perform it by hand.

### Where are my saved snapshots stored on Windows?

Snapshots live in `Documents\Audio Imperia\Talos Vol 1\Snapshots` after the 2026.3 update. Back that folder up before reinstalling or moving the library.

## Notes

Audio Imperia, Talos, and Kontakt are trademarks of their respective owners. This page documents release history for the Windows build of Talos Vol 1 and is not affiliated with Audio Imperia. Sample library licensing terms are set by the vendor and apply to all versions listed.

<!-- m:f542a7aa5d -->
