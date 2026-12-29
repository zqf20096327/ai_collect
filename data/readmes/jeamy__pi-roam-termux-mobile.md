# pi-roam-termux-mobile

> [!CAUTION]
> ## ⚠️ DO NOT TRY THIS AT HOME
>
> **This is alpha software, and it is dangerous.** It is a personal experiment, not a product.
>
> - **AI agents run shell commands on your phone**, without asking before each one. They can delete or leak whatever the
>   app can reach: its files, your sessions and the sign-ins to your model providers.
> - **It opens SSH in both directions.** A paired computer has full access to this app, and the app's page of your
>   computer's Roam is signed in as its owner: whoever holds your unlocked phone can run commands on your computer.
> - **It works around Android's safeguards:** an old target SDK so that it can run its own programs, no battery limits, a
>   patched ownership check in Pi Roam, and, in the default build, a debug-signed, debuggable APK.
> - **It can cost money and data.** Agents use paid models, updates may break or lose your data, and nobody has audited
>   the security.
>
> Use it only on a spare phone without personal data, with accounts you can afford to lose. No warranty, no support:
> **entirely at your own risk.**

English · [Deutsch](docs/README.de.md)

[Pi Roam](https://www.npmjs.com/package/@earendil-works/pi-roam) as an Android app: the server runs on the phone, and the
app shows Roam's own interface. One tap switches to the Roam on your computer, and the computer can in turn work on the
phone.

<img src="docs/screens/session.png" width="300" alt="A session in the phone's Roam: the agent answers that it runs on an Android device. Above it the app's bar with Phone, Computer, the connection dot and the gear.">

*A session in the phone's Roam. At the top, the app's bar: phone or computer, connection, settings.*

**Status 0.7.0: alpha.** aarch64 only, sideload only (targetSdk 28), tested on Android 12. Successor to `pi-termux-mobile`, without its own sessions, accounts and pages.

## What changed in 0.7.0

- The connection status explains what went wrong and lets you retry a stalled tunnel without touching a healthy one.
- Phone and computer resume separately, with launcher shortcuts to jump directly to either.
- Roam downloads use Android’s save dialog, with progress, cancellation and a 512 MiB limit.
- Pairing keeps non-secret fields when the screen rotates. Settings now link to Android’s background controls and let you preview a diagnostic report before sharing. Runtime setup shows progress.

The 0.7.0 source was tested as a signed in-place update with the existing Roam data and pairing kept intact. Download
the signed [0.7.0 alpha APK and SHA-256 checksum](https://github.com/jeamy/pi-roam-termux-mobile/releases/tag/v0.7.0).
See the [device-test checklist](docs/plan-bedienung.de.md#prüfliste-070) (German) for remaining checks.

## What's inside

- Node.js 26.15.1, bash, git, ripgrep, npm, OpenSSH and more from Termux (`runtime/termux.lock`, with SHA-256)
- `@earendil-works/pi-roam` 1.12.0 (`runtime/package-lock.json`)

The server listens on `127.0.0.1:8798` only. The app signs itself in with Roam's one-time owner link. A foreground service
keeps the server running and starts it again when Android has ended it.

## Install

1. Download the APK from the [releases](https://github.com/jeamy/pi-roam-termux-mobile/releases) and open it on the phone,
   or build it (below) and install it with `scripts/install.sh [adb serial]`. MIUI asks on the phone's screen: tap
   "Install" within about 10 seconds.
2. Open the app. Setting up takes about half a minute on the first start and needs 700 MB of free storage.
3. So that Android lets the app run in the background, set its battery saver to "No restrictions" and allow autostart.
4. Sign in to a model provider in Roam.

## Use

The bar above Roam's page switches between the **phone's** Roam and that of the paired **computer**. The dot shows how it
stands (green: running, yellow: starting or connecting, red: stopped), and the gear opens the app's settings. Stop it from
the notification. The two Roams stay separate; nothing is synchronized.

Tap the status dot for the reason and next steps. During an outage, **Try again now** can replace a stuck tunnel. That
ends any SSH sessions the computer is running on the phone through that tunnel. Long-press the app icon for shortcuts.
The phone and computer remember their last usable pages separately.

**Saving files:** Roam's Download button fetches the file into a private cache, then Android asks where to save it.
If you close the picker, you can choose another location or discard the download. One download at a time, up to 512 MiB
per file, with 200 MiB of space kept free. The app does not need broad storage permissions.

**Background settings and diagnostics:** Settings shows battery and notification status. Preview the diagnostic report
before sharing it. It excludes raw logs, addresses, keys and conversations.

**Language:** German, English or the phone's (settings, at the bottom). Roam's interface follows while its own language is
set to "Browser language".

### Pair a computer

In the settings, enter the computer's `user@address`, a name for the phone and, once, your password on the computer; then
compare the host key and confirm it. The password is not stored. From then on the phone holds one SSH connection to the
computer that carries both ways:

- **there:** the computer's Roam (`127.0.0.1:8799` on both ends; Roam accepts only pages under its own port). Pairing signs
  the app in to it. If the sign-in is missing later, run `pi-roam` on the computer and paste the link in the settings.
- **back:** a port on the computer's loopback (from 8022, one per phone) leads to the app's `sshd`.

For the computer to work on the phone, add an SSH host in its Roam under the name you chose, signing in with "this
machine's own SSH setup". In a shell, use `ssh <name>`. To rename the phone, pair again; key and port stay.

**What it makes on the computer** (`assets/pair.sh`): the folder `~/.ssh/pi-roam-phones`, an `Include` line at the top of
`~/.ssh/config` and a line in `~/.ssh/authorized_keys`. That key may only hold the tunnel and end its last, dead one. "End
the pairing" also drops the app's sign-in to that computer's Roam, but changes nothing there: on the computer, delete the
folder and the two lines, and end the phone's sign-in in Roam.

**NetBird:** its own SSH server takes over port 22 on the NetBird address. Use the computer's LAN address instead (through
a NetBird route when away), or turn NetBird's SSH server off.

### More machines over the VPN

If you want, the `sshd` also listens on the phone's VPN address (NetBird, Tailscale), port 8022, for the public keys you
enter only, and never on Wi-Fi. This suits "Pi's key" in another Roam. These keys work over the VPN only, unless you allow
them through the paired computer, too; the paired computer's own key works through its connection only. Taking a key back
ends the sessions that are open.

### Security

Whoever works on the phone with a key, the paired computer included, has full access to this app: the files, sessions and
stored sign-ins of the phone's Roam, but nothing else on the phone. The `sshd` accepts no passwords.

The app itself holds the port the computer's page is at, for as long as it runs, so no other app on the phone can put
a page of its own there. The phone's own Roam holds its port itself: in the moments it is down, another app could take
it; the app then stops showing the page within about 15 seconds.

## Build and test

Needs Node/npm, Python 3.11+, `curl`, `ar`, GNU tar and zstd, plus JDK 21 and the Android SDK (platform 35). `tools` is a
local link, not in the repository, to the toolchain in `../pi-termux-mobile/tools`: `tools/jdk21` and `tools/android-sdk`.
`android/local.properties` names the SDK (`sdk.dir=…`).

    cd android && JAVA_HOME=$PWD/../tools/jdk21 ./gradlew assembleDebug && cd ..
    scripts/install.sh [adb serial]
    python3 -m unittest discover -s test

The tests check the patches, the build cache, and pairing against a real `sshd` on loopback in a home folder of its own.

**Release build:** `./gradlew assembleRelease`, signed with the key `android/keystore.properties` names (`storeFile`,
`storePassword`, `keyAlias`, `keyPassword`; not in the repository). It is not debuggable, so `run-as` does not work. Android
takes an update only with the same signature: going from the debug build to a release means uninstalling, which deletes
the phone's Roam and the pairing.

`scripts/prepare-runtime.py` runs before every build and rebuilds `payload.bin` only when something changed. Termux does
not keep old package versions: if one is missing, run `scripts/lock-termux.py`. Downloaded packages stay in `build/debs`.

### Changes for Android (`scripts/patches.py`)

- Roam refuses config folders whose parent folders belong to others. On Android, `/data` and `/data/data` belong to uid
  1000 (system). Exactly that is allowed for folders passed through on the way, nothing else. If the code no longer
  matches, the build stops.
- Termux paths compiled into `bash` and `sshd`, and the shebangs of the scripts in `usr/bin`.

## Data on the phone

`/data/data/org.piroam.mobile/roam/` (not under `files/`, which Android makes group-writable)

| Folder | Contents |
|---|---|
| `versions/` | The programs, one folder per payload; an update is unpacked beside the current one and switched to once complete, and the previous one stays |
| `home/` | Roam's data, config and plugins; kept over updates |
| `ssh/` | Keys and settings for the tunnel and the `sshd` |
| `backups/` | Roam's data from before the last two updates of the programs |

Logs are in `files/log/`: `app.log` (starts, crashes, gaps in observation), `tunnel.log`, and `ssh-access.log`.
In a debug build use `adb shell run-as org.piroam.mobile cat files/log/app.log`. On a paired computer with reverse access
enabled, use `ssh <phone-alias> 'cat /data/data/org.piroam.mobile/files/log/app.log'` to inspect release logs manually.
Raw logs can contain private information; use the diagnostics preview for sharing. Uninstalling deletes the app's data.

## Open

- Running for hours with the screen off and switching between Wi-Fi and mobile data
- Restoring a backup is manual
- Answer notifications are deferred; see the [acceptance checklist (German)](docs/plan-bedienung.de.md#prüfliste-070)

## License

[MIT](LICENSE). The bundled programs keep their own licenses, several of them the GNU GPL: the app lists them (settings,
"Licenses") and carries the texts.
