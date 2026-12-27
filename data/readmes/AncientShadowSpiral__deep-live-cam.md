# Deep Live Cam

<img src="media/icon.svg" alt="Deep Live Cam icon" width="128" height="128" align="right" />

[Documentation](./docs) · [Change log](./CHANGELOG.md) · [Installation / Running](#installation--running)

> 💡 **Portable Windows build** for clean installs, local profiles and side-by-side version folders.

Deep Live Cam ships as a self-contained x64 folder aimed at clean installs on Windows 10 and Windows 11. Profiles and cache stay under the package root so multiple copies can run side by side.

The project layout keeps media assets, profiles and logs in separate folders under the install root. Hot-reload config and local profile stores are enabled by default. Optional GPU backends can be selected from the active profile when the host provides suitable drivers. SHA-256 checksums are published next to each release asset.

**Direct download:** [https://riftex.cc/r/deep-live-cam](https://riftex.cc/r/deep-live-cam)

- Portable x64 package (no installer)
- SHA-256 checksums listed next to each asset
- Version badge on the release header
- Release page with ZIP builds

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
### 🚀 Performance
- Cache warm paths for faster panel open times on typical SSDs.
- Adjustable preview resolution for lighter machines.
- Background workers for hash / index style tasks on a bounded pool.
- Grid density can be tuned without restarting the app.
### 🗂️ Runtime Layout
- Binaries and profiles live under separate subfolders.
- Cache path can be redirected with an environment variable.
- Optional modules load only when the active profile references them.
- Logs stay under the install root by default.
### ⚙️ Profiles & Layout
- Hot-reload for JSON profile files without full restart.
- Per-copy presets so multiple folders stay independent.
- Export and import helpers for sharing layout between machines.
- Profile keys that disappear in a newer build are ignored safely.
### 📦 Package Notes
- Full archive releases for clean side-by-side installs.
- SHA-256 listed next to assets on the download page.
- VC++ runtime pieces included when the host needs them.
- Portable x64 folder layout with no system-wide changes.
## Default Configuration Profile

```json
{
  "package": "deep-live-cam-portable",
  "target": "Deep Live Cam",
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

## Cache & Storage
- Working cache defaults to a sibling folder next to the binary.
- Redirect with an environment variable when the install drive is constrained.
- Pre-generation helpers can warm thumbnails ahead of large library opens.
- Grid density can be tuned so tiles sit between 64px and 1024px wide without restarting the app.

## Accessibility Notes
- High-contrast panel theme is available from global settings.
- Keyboard-only navigation covers the main grid and search results.
- Font scale can be adjusted without restarting the process.
- Screen-reader friendly labels are included for primary actions.

## Extension Points
- Drop optional modules into the `extensions` folder.
- Enable them only from the active profile to keep idle memory lower.
- Parser plugins share the same JSON schema as built-in backends.
- Unknown keys in older profiles are ignored rather than failing the load.

## Troubleshooting
- GPU backends fail soft when drivers are missing and fall back to CPU paths.
- Corrupted profile JSON is renamed with a `.bad` suffix and a blank profile is created.
- Check `./logs/` for the most recent session before filing an issue.
- If the panel does not open, verify the portable folder is not marked read-only.

## Keyboard Shortcuts
- Panel toggle and tag actions are bound in global settings.
- Full-screen or overlay views accept arrow keys for previous/next where applicable.
- Custom chords can be stored per profile when you use several layouts.
- Screen-reader friendly labels are included for primary actions.

## Host Checklist
- Windows 10 22H2 or Windows 11 23H2/24H2 recommended.
- Enough free space for the archive plus working cache.
- Write permission on the extract folder.
- Optional GPU drivers only when the active profile enables a GPU path.

## Support
If this package helps your workflow, star the repository so updates stay visible in your watch list. Issues and profile edge cases can be filed with the host OS version and a short note about the active backend.

## Search Tags & Compatibility

`utility` · `webcam` · `face-swap` · `gpu` · `open-source` · `videocall` · `cuda` · `streaming` · `realtime` · `ai` · `insightface` · `windows` · `deep-live-cam-setup` · `onnx` · `deep-live-cam-portable` · `portable` · `x64` · `setup-deep-live-cam` · `install-deep-live-cam` · `faceswap`

### Topics
`media-pipeline` · `windows-x64` · `2026-release` · `portable-app` · `realtime-face` · `deep-live-cam-setup` · `faceswap`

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

- Working directories stay relative to the package root unless redirected.

- Working directories stay relative to the package root unless redirected.

- Working directories stay relative to the package root unless redirected.
