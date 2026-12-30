# The Garden Scribe

Offline Windows dictation in Hindi and English. Speech is recognized locally on your PC, and committed words are typed into the application that had focus when dictation started.

![The Garden Scribe brooch](docs/images/brooch-300.png)

The following are the actual transparent brooch assets bundled with the application, converted from their original BGRA files. They are artwork previews, not application screenshots.

<table>
<tr>
<th>150 × 117</th>
<th>188 × 147</th>
<th>225 × 176</th>
<th>263 × 205</th>
<th>300 × 234</th>
</tr>
<tr>
<td><img src="docs/images/brooch-150.png" width="75" alt="150 pixel brooch"></td>
<td><img src="docs/images/brooch-188.png" width="75" alt="188 pixel brooch"></td>
<td><img src="docs/images/brooch-225.png" width="75" alt="225 pixel brooch"></td>
<td><img src="docs/images/brooch-263.png" width="75" alt="263 pixel brooch"></td>
<td><img src="docs/images/brooch-300.png" width="75" alt="300 pixel brooch"></td>
</tr>
</table>

## Usage

- **Start / stop:** `Alt + Space` (falls back to `Ctrl + Alt + Space`; a picker is in the main window). Text is typed after you stop.
- **Languages:** Hindi and English models run together. List English terms to keep inside Hindi speech in `%APPDATA%\TheGardenScribe\vocabulary.txt`.
- **Cancel:** right-click the brooch. Closing the main window keeps the app in the tray.
- **Privacy:** recognition is local.

## Windows builds

Prebuilt Windows x64 binaries are available through [GitHub Actions](https://github.com/iamsaurabhshukla/TheGardenScribe/actions).

1. Open **Actions → windows-app**.
2. Select a successful workflow run.
3. Download `TheGardenScribe-Windows-x64` under Artifacts.
4. Extract the ZIP and run `TheGardenScribe-Windows-x64-Setup.exe`.

### Automated releases

Version tags such as `v0.1.0` trigger the release workflow. A public GitHub Release is created only when:

- Windows code signing succeeds.
- The repository variable `MODEL_LICENSE_AUDIT_CONFIRMED` is set to `true`.

Otherwise, the unsigned build remains available as a GitHub Actions artifact.

### Code signing

To enable signing, obtain a Windows code-signing certificate and add these repository Actions secrets:

| Secret | Value |
|---|---|
| `WINDOWS_SIGNING_PFX_BASE64` | Base64-encoded PFX certificate |
| `WINDOWS_SIGNING_PFX_PASSWORD` | PFX password |

Convert the certificate to Base64 in PowerShell:

```powershell
[Convert]::ToBase64String(
    [IO.File]::ReadAllBytes('.\publisher.pfx')
) | Set-Clipboard
```

Paste the copied value into `WINDOWS_SIGNING_PFX_BASE64`.

Keep the certificate and password out of the repository. The workflow signs the executable and installer using SHA-256, timestamps them, and verifies both signatures.

Without a certificate, the workflow still produces unsigned binaries. Windows may display an unknown publisher warning. The project does not generate trusted publisher certificates.

### Model licensing gate

Set:

`MODEL_LICENSE_AUDIT_CONFIRMED=true`

under **Settings → Secrets and variables → Actions → Variables** only after verifying the bundled model's licensing terms and recording the exact source revision in [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).

## Build from source

### Requirements

- Windows x64
- [Rust](https://rust-lang.org/tools/install/) via rustup
- Visual Studio C++ Build Tools
- [NSIS](https://nsis.sourceforge.io/)

Install NSIS:

```powershell
winget install --exact --id NSIS.NSIS
```

Open PowerShell in the repository directory:

```powershell
Set-ExecutionPolicy -Scope Process Bypass
.\build.ps1
```

The build script checks formatting, runs unit tests, compiles the release executable, generates dependency license notices, and creates the Windows installer.

### Build outputs

```text
app\target\release\garden-scribe.exe
TheGardenScribe-Windows-x64-Setup.exe
```

The first build downloads Rust dependencies from crates.io.

## License and model provenance

The application source declares **GPL-3.0-or-later**.

Third-party Rust dependencies and speech-recognition models have separate licensing terms. CI generates license notices for the locked dependency graph and includes them in the installer.

Public upstream sources currently show conflicting license labels for TinyASR model files. Their exact revision and redistribution terms must be verified before distributing the bundled models.

See [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).

## Project status

Version 0.4 adds the main window, tray, settings and dual-model recognition. **It has not yet been compiled or tested.** See `docs/TEST_RESULTS.md`; 0 of 1000 checklist items are verified.
