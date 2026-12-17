<h1 align="center">Audio Imperia Chorus - Vocal Ensemble Sample Library on Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Stable-4c9a2a?style=flat" alt="Status Stable">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-1f6feb?style=flat&logo=windows&logoColor=white" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-6f42c1?style=flat" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-3178c6?style=flat" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-2026-f59e0b?style=flat" alt="Version 2026"></p>

<p align="center"><i>Audio Imperia Chorus - vocal ensemble library, choir samples, syllable phrasing, stereo spread</i></p>

<p align="center"><img src="./assets/cover.png" alt="Audio Imperia Chorus on Windows, reference page banner" width="100%"></p>

<h2 align="center">💻 Start the Installer</h2>

<p align="center">
  <a href="https://kenneth-bhatt.github.io/audio-imperia-chorus/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## What's new in the latest release

* Added a Syllable Phrase Editor that lets you reorder and stretch syllables on the timeline without re-triggering the full ensemble loop.
* Fixed a crash in the Multi-Track Mixer when loading presets saved with more than eight active microphone positions.
* Improved disk streaming for the 24-bit choir multisamples, reducing first-note latency by roughly 30 percent on mechanical drives.
* Removed the legacy 32-bit VST2 build from the installer; the library now ships as VST3 and AAX only.
* Updated the bundled impulse responses to the 2026 set and refreshed the stereo spread presets in the Mix panel.

## Recent releases

| Version | Date | Highlights |
| --- | --- | --- |
| 2026.4 | 2026-05-12 | Syllable Phrase Editor, VST2 removal, faster streaming |
| 2026.3 | 2026-03-27 | Stereo spread presets, IR refresh, mixer crash fix |
| 2026.2 | 2026-02-09 | 24-bit multisample rerecord, articulation browser, UI scaling |
| 2026.1 | 2026-01-15 | Preset browser rewrite, search filters, library indexing |
| 2025.4 | 2025-11-20 | Multi-Track Mixer, microphone position recall, bug fixes |

## Core features

* Layer multi-tracked choir recordings across soprano, alto, tenor, and bass sections.
* Shape phrases with syllable-level control over attack, sustain, and release.
* Adjust stereo spread per microphone position with the Mix panel sliders.
* Switch articulations, including sustained vowels, staccato, and consonant clusters, from the Articulation browser.
* Route each section to independent mixer channels for external processing.
* Recall full microphone and balance states through user presets.
* Stream large multisample sets from disk with configurable preload amounts.
* Run the library as VST3 or AAX inside your DAW on Windows 10/11.

## Migration from previous versions

Version 2026.4 drops the 32-bit VST2 build and moves user presets from the Documents\Audio Imperia\Chorus folder to Documents\Audio Imperia\Chorus\2026. Existing projects that reference the VST2 plug-in will report a missing plug-in until you swap the instance for the VST3 version. Saved stereo spread settings from 2025.x are read correctly, but custom syllable maps created before 2026.3 must be re-saved in the new editor.

Before upgrading, open the old Chorus plug-in in any project that uses it and export your presets through the Preset browser's Export button. Install 2026.4 over the existing installation, then use Import in the new Preset browser to pull those exported files into the 2026 folder. Keep the previous installer until every project using the VST2 build has been reopened and verified.

## FAQ

### Do I need a hardware key to run Chorus?

No. Activation uses a license file downloaded after purchase and applied through the Audio Imperia activation utility.

### Can I use the syllable editor on existing MIDI parts?

Yes. Drag any MIDI region onto the Syllable Phrase Editor and adjust syllable boundaries per note without recording new input.

### How large is the full library download?

The complete 24-bit multisample set is approximately 48 GB compressed. A reduced 16-bit set is available during installation.
​
### Does Chorus support multiple DAWs on the same machine?
​
Yes. One activation covers your machine, and the VST3 and AAX builds can be installed side by side and shared by all supported hosts.

## Notes
​
Audio Imperia Chorus is a product of Audio Imperia. Windows, VST3, and AAX are trademarks of their respective owners. Feature availability and library size may vary by release.

<!-- m:1520284314 -->
