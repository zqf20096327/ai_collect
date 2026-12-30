<p align="center"><img src="design/icon.png" width="96" alt="MultiMuse icon" /></p>

<h1 align="center">MultiMuse</h1>

<p align="center">
  <b>Use several Muse accounts at once.</b><br />
  A light, friendly app for <a href="https://muse.ai">Muse</a>, Meta's AI agent: every account signed in on its own,
  side by side in one window.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/platforms-macOS%20%C2%B7%20Windows%20%C2%B7%20Linux%20%C2%B7%20Android%20%C2%B7%20iOS-8b7cff" alt="Platforms: macOS, Windows, Linux, Android, iOS" />
  <a href="LICENSE"><img src="https://img.shields.io/badge/licence-MIT-8b7cff" alt="MIT licence" /></a>
  <a href="https://github.com/aliarabbasi5155/multimuse/releases/latest"><img src="https://img.shields.io/github/v/release/aliarabbasi5155/multimuse?color=8b7cff" alt="Latest release" /></a>
</p>

<p align="center">
  <a href="https://github.com/aliarabbasi5155/multimuse/releases/latest"><b>Download</b></a> ·
  <a href="#install">Install</a> ·
  <a href="#questions">Questions</a> ·
  <a href="#for-developers">For developers</a>
</p>

<p align="center"><img src="docs/screenshots/desktop.png" width="880" alt="MultiMuse: four Muse accounts side by side on macOS, and two at once on iPhone" /></p>
<p align="center"><sub>The chats in these pictures are made up.</sub></p>

> MultiMuse is an independent open-source project. It is not made by, endorsed by or affiliated with Meta. Meta's terms apply to every account you
> sign in, so check that you may use the accounts you add.

## Why MultiMuse

Muse signs in one account per browser or app. If you have a work account and a personal one, you either keep two
browsers open or sign out and in all day. MultiMuse keeps them all open.

- **Easy.** Add an account, give it a name, sign in once. There is nothing to configure.
- **Light.** About 14 MB installed on macOS and 1 MB on Android. It uses the web view your system already has
  instead of shipping a browser of its own.
- **Muse as you know it.** Each pane is Muse's own web app, so it looks and works like it does in your browser.
- **Private.** No servers, no analytics, no MultiMuse account.

## Features

- **Side by side or in a grid.** Show one account, several next to each other, or a grid. Drag the dividers to resize.
  On a phone: two at once.
- **Sign-ins never mix.** Every account has its own browser profile (cookies and storage).
- **Reply notifications.** A notification and an unread badge when a Muse answers in an account you are not looking
  at. You can turn the preview text off.
- **Easy to tell apart.** Each account has a name, a colour and, once signed in, its Muse's own animated avatar.
- **Keyboard first on the desktop.** `⌘1`–`⌘9` jumps to an account, `Ctrl+Tab` goes to the next one.
- **The rest works too.** Voice calls (desktop), downloads into your Downloads folder, a clear message when you are
  offline.
- **It warns you when Muse changes.** If Muse changes its site in a way that breaks a feature, MultiMuse says so.

## On your phone

<p align="center">
  <img src="docs/screenshots/phone-welcome.png" width="260" alt="MultiMuse on iPhone: the welcome screen" />
  &nbsp;&nbsp;
  <img src="docs/screenshots/phone-two.png" width="260" alt="MultiMuse on iPhone: two Muse accounts at once" />
</p>

## Install

Get the file for your system from [Releases](https://github.com/aliarabbasi5155/multimuse/releases/latest).

| System | File | First start |
| --- | --- | --- |
| **macOS 14+** | `.dmg` (`aarch64` for Apple Silicon, `x64` for Intel) | See below |
| **Windows 10/11** | `.exe` or `.msi` | If SmartScreen appears: **More info** → **Run anyway** |
| **Linux** | `.AppImage`, `.deb` or `.rpm` (needs WebKitGTK 4.1) | AppImage: `chmod +x MultiMuse*.AppImage`, then run it |
| **Android 8+** | `.apk` | Allow your browser to install apps when Android asks |
| **iPhone, iPad (iOS 17+)** | build from source | See [For developers](#for-developers) |

The desktop apps are not signed with a paid certificate yet, so your system asks before the first start. On a Mac:
open MultiMuse, close the warning, then go to **System Settings → Privacy & Security** and press **Open Anyway**.

## Use

1. Press **Add your first account** and give it a name.
2. Sign in to Muse in the page that opens. Repeat for each account.
3. Right-click an account to reload or edit it (removing it is on the edit screen). Settings are behind the gear.

| Shortcut (macOS; `Ctrl` on Windows and Linux) | Does |
| --- | --- |
| `⌘1` … `⌘9` | Show account 1 to 9 |
| `Ctrl+Tab` / `Ctrl+Shift+Tab` | Next / previous account |
| `⌘⌥1` … `⌘⌥3` | One account / side by side / grid |
| `⌘`-click an account | Add it beside the ones on screen |
| `⌘N` / `⌘E` | Add an account / edit the one on screen |
| `⌘R`, `⌘[`, `⌘]`, `⌘⇧H` | Reload, back, forward, Muse home |

## Questions

**How do I use two or more Muse accounts at the same time?**
Install MultiMuse, add one entry per account and sign in to each once. Then pick side by side or grid.

**Is there a Muse app for Linux?**
MultiMuse runs Muse on Linux (AppImage, `.deb`, `.rpm`), with one account or many.

**Is it an official Meta app?**
No. It is an independent open-source project.

**Does MultiMuse see my password?**
You type it into Muse's own sign-in page. The small script MultiMuse adds to Muse's pages tidies the sign-in screen
and reads whether you are signed in, new replies (for notifications) and the avatar. It does not read what you type
into the sign-in form. You can check it in [`bridge.js`](src-tauri/src/bridge.js).

**Do notifications arrive when the app is closed?**
No. MultiMuse has no server, so it has to be running. Phones pause apps in the background, so notifications there
can be late.

**Does it create accounts or get around Muse's limits?**
No. It only shows the accounts you sign in to yourself, and Meta's terms apply to each of them.

## Privacy and data

Everything stays on your device:

| What | Where (macOS) |
| --- | --- |
| Account list and settings | `~/Library/Application Support/com.multimuse.desktop/` |
| Each account's sign-in, cookies, storage | `~/Library/WebKit/com.multimuse.desktop/WebsiteDataStore/<profile id>` |

On Windows and Linux the same live in the app's data folder. MultiMuse sends nothing anywhere: the only network
traffic is each account's own Muse page.

## Known limits

- While the whole window is covered or minimised, the system pauses its web pages; replies that arrive then show when
  you come back.
- The Windows and Linux apps are checked automatically with signed-out accounts; fewer people have used them signed in
  than the Mac app.
- The iPhone app is tested in the simulator and is not in the App Store.

## For developers

```sh
npm install
npx tauri dev                     # run from source (Vite on 127.0.0.1:8161)
npx tauri build                   # installers for this system
cd mobile/android && ./gradlew assembleDebug   # the Android app (Android Studio's JDK and SDK)
cd mobile/ios && xcodegen generate && open MultiMuse.xcodeproj   # the iPhone app (Xcode, brew install xcodegen)
```

To run the iPhone app on your own device, pick your Apple ID as the signing team in Xcode (a free account's signature
lasts 7 days).

- `src/` our own screen (`index.html`, `main.ts`): it lies under the Muse pages and draws the account rail, the bar
  above each pane, the dividers and the full-window screens.
- `src-tauri/src/` the desktop app: window and menu (`lib.rs`), accounts and their web views (`accounts.rs`),
  settings, the control API (`control.rs`), and `bridge.js`, the small script that runs in each Muse page.
- `mobile/android/` the Android app: native Kotlin, one WebView profile per account, the same bridge script.
- `mobile/ios/` the iPhone and iPad app: native Swift, one WebKit profile per account, the Android app's bridge script.
- Muse's pages can call exactly one app command (`report`); see `src-tauri/capabilities/`.
- Pushing a tag `v*` builds macOS, Windows, Linux and Android on GitHub Actions into a draft release.

**Local control API** (off by default; Settings → Developers): `127.0.0.1:8162`, every request with
`Authorization: Bearer <token>` from `control-token` in the app's data folder. `GET /state`, `POST /select/<id>`,
`POST /home/<id>`, `POST /layout/<single|columns|grid>`, `POST /eval/<id>` (the body of an async function, run in
that account's page; its return value comes back as JSON). `scripts/mm` wraps it (`MM_FLAVOR=desktop`).

### When Muse changes its site

MultiMuse relies on a few things in Muse's pages (the message box, the sign-in text, and the
`data-message-role` / `data-message-id` marks on messages). The app checks them in every signed-in account and tells
you when one is gone (Settings → Muse compatibility). Maintainers run the same check daily:

```sh
node scripts/muse-check.mjs           # public checks, plus signed-in ones through a running app's control API
```

`.github/workflows/muse-check.yml` runs the public part every day; `scripts/launchd/` schedules the full check on a
Mac (a notification on a problem).

Found a bug or have an idea? Open an [issue](https://github.com/aliarabbasi5155/multimuse/issues).

## Licence

[MIT](LICENSE)
