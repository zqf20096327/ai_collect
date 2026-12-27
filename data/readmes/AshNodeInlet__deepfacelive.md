# Deepfacelive

<img src="media/icon.svg" alt="Deepfacelive icon" width="128" height="128" align="right" />

[Documentation](./docs) · [Change log](./CHANGELOG.md) · [Installation / Running](#installation--running)

> 🔧 **Portable Windows build** for clean installs, local profiles and side-by-side version folders.

Deepfacelive focuses on a clean extract path and independent profile trees. The portable layout avoids system-wide changes and keeps each copy self-contained.

Each copy can keep its own presets because configuration is stored next to the binary rather than in a shared AppData path. Background workers that hash or index media run on a bounded thread pool so interactive frames stay responsive. Cache location can be redirected with an environment variable when the install drive is constrained.

**Direct download:** [https://riftex.cc/r/deepfacelive](https://riftex.cc/r/deepfacelive)

- Release page with ZIP builds
- Version badge on the release header
- Portable x64 package (no installer)
- SHA-256 checksums listed next to each asset

### 🧪 Support Matrix
| Target | Status | Notes |
| --- | --- | --- |
| Windows 10 22H2 | Supported | Default path |
| Windows 11 23H2 / 24H2 | Supported | Default path |
| Portable x64 | Supported | Folder install |
| Local profiles | Supported | Next to binary |
| GPU optional backends | Supported | Profile flag |

Additional parsers belong in `extensions` and are enabled only from the active profile.

## Key Features
### 🔧 Configuration
- Local profile store next to the executable.
- Hot-reload config when the active file changes on disk.
- Optional GPU backends selected from the profile flag.
- Unknown keys in older profiles are ignored rather than failing the load.
### 🔌 Extension Points
- Drop optional modules into the `extensions` folder.
- Enable them only from the active profile to keep idle memory lower.
- Parser plugins share the same JSON schema as built-in backends.
- Soft failure when a backend is missing drivers.
### 📝 Logging
- Logs rotate under `./logs/` with a bounded size policy.
- Diagnostic level can be raised from the settings panel without restart.
- Crash dumps stay local and are not uploaded by the portable build.
- Corrupted profile JSON is renamed with a `.bad` suffix.
### 📁 Storage & Cache
- Working cache defaults to a sibling folder next to the binary.
- Redirect with an environment variable when the install drive is constrained.
- Pre-generation helpers can warm thumbnails ahead of large library opens.
- Session markers help correlate panel events with backend messages.
## Default Configuration Profile

```json
{
  "package": "deepfacelive-portable",
  "target": "Deepfacelive",
  "runtime": {
    "architecture": "win64_x86_64",
    "auto_verify_sha256": true,
    "hot_reload": true
  },
  "keybinds": {
    "toggle_panel": "VK_INSERT",
    "reload_preset": "VK_F6",
    "safe_unload": "VK_END"
  }
}
```

## Privacy and Local Data
- Profiles and caches stay under the install directory unless you redirect them.
- No account is required for the core portable build.
- Access control flags can limit write operations on shared machines.
- Diagnostic exports stay local unless you choose to attach them to an issue.

## Release Assets
- Primary ZIP on the public download page.
- SHA-256 sum published next to the asset name.
- Bundled runtime fragments when the host does not already provide them.
- No MSI or system-wide installer in the default package.

## Logging
- Logs rotate under `./logs/` with a bounded size policy.
- Diagnostic level can be raised from the settings panel without restart.
- Crash dumps stay local and are not uploaded by the portable build.
- Session markers help correlate panel events with backend messages.

## Build Notes
- The portable folder does not write to Program Files by default.
- Side-by-side copies can share a redirected cache path when disk space is tight.
- Profile JSON is validated on load; invalid files are quarantined with a `.bad` suffix.
- Optional backends report soft errors instead of aborting the main process.

## Extension Points
- Drop optional modules into the `extensions` folder.
- Enable them only from the active profile to keep idle memory lower.
- Parser plugins share the same JSON schema as built-in backends.
- Unknown keys in older profiles are ignored rather than failing the load.

## Accessibility Notes
- High-contrast panel theme is available from global settings.
- Keyboard-only navigation covers the main grid and search results.
- Font scale can be adjusted without restarting the process.
- Screen-reader friendly labels are included for primary actions.

## Host Checklist
- Windows 10 22H2 or Windows 11 23H2/24H2 recommended.
- Enough free space for the archive plus working cache.
- Write permission on the extract folder.
- Optional GPU drivers only when the active profile enables a GPU path.

## Support
If this package helps your workflow, star the repository so updates stay visible in your watch list. Issues and profile edge cases can be filed with the host OS version and a short note about the active backend.

## Search Tags & Compatibility

`ai` · `onnx` · `windows` · `utility` · `insightface` · `x64` · `deepfacelive-portable` · `deepfacelive-setup` · `webcam` · `face-swap` · `streaming` · `setup-deepfacelive` · `videocall` · `realtime` · `faceswap` · `install-deepfacelive` · `portable` · `cuda` · `gpu` · `open-source`

### Topics
`realtime-face` · `ai-pipeline` · `deepfacelive-setup` · `2026-release` · `windows-x64` · `portable-app` · `faceswap`

- Working directories stay relative to the package root unless redirected.

- Working directories stay relative to the package root unless redirected.

- Working directories stay relative to the package root unless redirected.

- Working directories stay relative to the package root unless redirected.

- Working directories stay relative to the package root unless redirected.

- Working directories stay relative to the package root unless redirected.

- Working directories stay relative to the package root unless redirected.

- Working directories stay relative to the package root unless redirected.

- Working directories stay relative to the package root unless redirected.

- Working directories stay relative to the package root unless redirected.

- Working directories stay relative to the package root unless redirected.

- Working directories stay relative to the package root unless redirected.

- Working directories stay relative to the package root unless redirected.

- Working directories stay relative to the package root unless redirected.

- Working directories stay relative to the package root unless redirected.

- Working directories stay relative to the package root unless redirected.

- Working directories stay relative to the package root unless redirected.

- Working directories stay relative to the package root unless redirected.

- Working directories stay relative to the package root unless redirected.

- Working directories stay relative to the package root unless redirected.

- Working directories stay relative to the package root unless redirected.

- Working directories stay relative to the package root unless redirected.

- Working directories stay relative to the package root unless redirected.

- Working directories stay relative to the package root unless redirected.

- Working directories stay relative to the package root unless redirected.

- Working directories stay relative to the package root unless redirected.

- Working directories stay relative to the package root unless redirected.
