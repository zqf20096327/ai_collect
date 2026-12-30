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

[Pi Roam](https://www.npmjs.com/package/@earendil-works/pi-roam) as an Android app: a full Roam server runs on the phone, and
the app shows Roam's own interface. Beside it, the app connects to the Roam on **as many computers as you pair**: each is a
tab, at home on Wi-Fi or on the way through a VPN such as Tailscale or NetBird. The computers can in turn work on the phone.

<img src="docs/screens/computers.png" width="300" alt="The app's bar with the tabs Telefon, mux, lux and a plus, a green dot and the gear. Below it the Roam of the computer lux with its list of projects, whose names are covered.">

*Two computers paired, "mux" and "lux", beside the phone's own Roam ("Telefon"). The project names are covered.*

**Version 0.8.0: alpha.** Several computers are new in it. Download the signed
[0.8.0 alpha APK and SHA-256 checksum](https://github.com/jeamy/pi-roam-termux-mobile/releases/tag/v0.8.0). aarch64 only, sideload only (targetSdk 28), tested on Android 12. Successor to
`pi-termux-mobile`, without its own sessions, accounts and pages.

## What changed in 0.8.0

- Pair several computers. Each is a tab beside **Phone**, under a name you give it when pairing (S1, S2 …).
- All of them stay connected at once; each has its own sign-in, state, retry and unpairing in the settings.
- A computer paired before stays paired and signed in, as the tab "Computer"; rename it in the settings.

Tested on a phone: updating 0.7.0 in place with its pairing kept, a second computer, both connected at once, and the way
back to the phone.

## What changed in 0.7.0

- The connection status explains what went wrong and lets you retry a stalled tunnel without touching a healthy one.
- Phone and computer resume separately, with launcher shortcuts to jump directly to either.
- Roam downloads use Android’s save dialog, with progress, cancellation and a 512 MiB limit.
- Pairing keeps non-secret fields when the screen rotates. Settings now link to Android’s background controls and let you preview a diagnostic report before sharing. Runtime setup shows progress.

The 0.7.0 source was tested as a signed in-place update with the existing Roam data and pairing kept intact. See the [device-test checklist](docs/plan-bedienung.de.md#prüfliste-070) (German) for remaining checks.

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

The bar above Roam's page switches between the **phone's** Roam and those of the paired **computers**, each a tab with
the name you gave it; **+** pairs one more. The dot shows how the Roam in view stands (green: running, yellow: starting or
connecting, red: stopped), and the gear opens the app's settings. Stop the app from the notification. The Roams stay separate; nothing is synchronized.

Tap the status dot for the reason and next steps. During an outage, **Try again now** can replace a stuck tunnel. That
ends any SSH sessions the computer is running on the phone through that tunnel. Long-press the app icon
for shortcuts to the phone and up to three computers.
The phone and each computer remember their last usable pages separately.

**Saving files:** Roam's Download button fetches the file into a private cache, then Android asks where to save it.
If you close the picker, you can choose another location or discard the download. One download at a time, up to 512 MiB
per file, with 200 MiB of space kept free. The app does not need broad storage permissions.

**Background settings and diagnostics:** Settings shows battery and notification status. Preview the diagnostic report
before sharing it. It excludes raw logs, addresses, keys and conversations.

**Language:** German, English or the phone's (settings, at the bottom). Roam's interface follows while its own language is
set to "Browser language".

### Pair a computer

What the computer needs: Pi Roam, an SSH server that takes your password (for the pairing only), and an address the phone
reaches (next section). Its Roam can stay on `127.0.0.1`; nothing of it has to be opened to the network.

Tap **+** and enter a name for the tab (such as S1), the computer's `user@address` (`user@address:port` for another SSH
port), a name for the phone and, once, your password on the computer; then compare the host key and confirm it. The
password is not stored. Repeat it for every computer. From then on the phone holds one SSH connection to each, which
carries both ways:

- **there:** the computer's Roam. Every computer gets a port of its own on the phone's loopback (from 8801), so their pages
  and sign-ins stay apart. Roam accepts only pages under its own port, so the app translates the addresses in between.
  Pairing signs the app in to it. If the sign-in is missing later, run `pi-roam` on the computer and paste the link in the
  settings, at that computer.
- **back:** a port on the computer's loopback (from 8022, one per phone) leads to the app's `sshd`.

For the computer to work on the phone, add an SSH host in its Roam under the name you chose, signing in with "this
machine's own SSH setup". In a shell, use `ssh <name>`. To rename the phone, pair again; key and port stay.
The tab's name is the app's alone: rename it any time in the settings.

**What it makes on the computer** (`assets/pair.sh`): the folder `~/.ssh/pi-roam-phones`, an `Include` line at the top of
`~/.ssh/config` and a line in `~/.ssh/authorized_keys`. That key may only hold the tunnel and end its last, dead one. "End
the pairing" also drops the app's sign-in to that computer's Roam, but changes nothing there: on the computer, delete the
folder and the two lines, and end the phone's sign-in in Roam.

Every paired computer has its own part in the settings: how it stands, try again, whether it may work on the phone, the
sign-in, rename the tab, pair again, and end the pairing. That ends the one computer's; the others stay.

### Reach the computers: Wi-Fi, Tailscale, NetBird

The app needs nothing but SSH to the computer, so any network that leads there will do. The address you pair with decides:

| Address | Works |
|---|---|
| LAN (`192.168.…`, a name) | at home; on the way only through a VPN with a route to that network |
| Tailscale (`100.…` or the MagicDNS name) | wherever the phone and the computer are in the same tailnet |
| NetBird (its address or name) | wherever both are in the same NetBird network |
| another VPN (WireGuard …) | wherever it routes the computer's address |

- The VPN runs as its own app on the phone; its rules must let the phone reach the computer's SSH port. Traffic goes over
  SSH within it, and Roam itself is never exposed.
- Android runs one VPN at a time. Several computers at once therefore need the same VPN, or a network the phone reaches
  besides. One that cannot be reached is tried again, and does not disturb the others.
- **NetBird and Tailscale can bring an SSH server of their own**, which takes over port 22 on the VPN address. Pairing needs
  the computer's normal `sshd`: turn theirs off, give `sshd` another port and pair with `user@address:port`, or use the
  LAN address, through a route when away.
- To change a computer's address, such as from LAN to VPN, choose **Pair again** at it. Its tab and sign-in stay.

### More machines over the VPN

If you want, the `sshd` also listens on the phone's VPN address (NetBird, Tailscale), port 8022, for the public keys you
enter only, and never on Wi-Fi. This suits "Pi's key" in another Roam. These keys work over the VPN only, unless you allow
them through the paired computers, too; a paired computer's own key works through its connection only. Taking a key back
ends the sessions that are open.

### Security

Whoever works on the phone with a key, every paired computer included, has full access to this app: the files, sessions and
stored sign-ins of the phone's Roam, but nothing else on the phone. The `sshd` accepts no passwords.

The app itself holds the ports the computers' pages are at, for as long as it runs, so no other app on the phone can put
a page of its own there. A port is never given to another computer later, and unpairing removes its
sign-in here. The phone's own Roam holds its port itself: in the moments it is down, another app could take it; the app then stops showing the page within about 15 seconds.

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

Logs are in `files/log/`: `app.log` (starts, crashes, gaps in observation), `tunnel-<n>.log` (one per computer), and `ssh-access.log`.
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
