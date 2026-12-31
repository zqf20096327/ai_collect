<img src="openfall/web/icon.png" width="72" alt="">

# OpenFall

Tell your computer what to do, by typing or speaking, and it does it. OpenFall opens apps,
clicks, types, browses, handles files and changes settings on **Windows, macOS and Linux**.
You can also use it from your phone.

It is free and open source, and needs no setup: it uses the AI you already have, such as
Claude Code.

![An example chat: OpenFall moves three PDFs into a new folder and sends the newest one to the chat](site/app-light.png)

## Download

| System | File |
| --- | --- |
| Windows 10 and 11 | [Installer](https://github.com/anastoyou/openfall/releases/latest/download/OpenFall-windows-setup.exe) or [zip](https://github.com/anastoyou/openfall/releases/latest/download/OpenFall-windows.zip) |
| macOS 14 or newer | [Apple silicon](https://github.com/anastoyou/openfall/releases/latest/download/OpenFall-macos-apple-silicon.dmg) or [Intel](https://github.com/anastoyou/openfall/releases/latest/download/OpenFall-macos-intel.dmg) |
| Linux (x64, glibc 2.35 or newer) | [.deb](https://github.com/anastoyou/openfall/releases/latest/download/OpenFall-linux-amd64.deb) or [.tar.gz](https://github.com/anastoyou/openfall/releases/latest/download/OpenFall-linux-amd64.tar.gz) |
| Android 8 or newer | [APK](https://github.com/anastoyou/openfall/releases/latest/download/OpenFall-android.apk) |
| iPhone and iPad | No app needed: scan the QR code with the camera. There is also [an app to build yourself](#an-assistant-on-the-phone) |

The files are not signed with a paid certificate, so your system warns you the first time:

- **Windows:** choose **More info**, then **Run anyway**.
- **macOS:** open the app once, then go to **System Settings > Privacy & Security** and
  choose **Open Anyway**. macOS also asks you to allow **Accessibility** and **Screen
  Recording**, which OpenFall needs to click, type and see the screen.
- **Android:** allow installing apps from your browser when it asks.

### Updates

OpenFall looks for a new version when it starts and every six hours, and tells you when there
is one. **Update now** downloads it, checks it and opens the app again. You can turn this off
or look yourself under **Settings > About**. Versions before 0.2.0 cannot do this, so replace
them by hand once. On a Mac, allow Accessibility and Screen Recording again after an update.

### Start with the computer

Turn this on under **Settings > Start**. OpenFall then starts after you sign in, without
opening its window. On Windows it waits behind its icon near the clock, and on a Mac in the
Dock. On Linux, start OpenFall again to see it.

If you move OpenFall to another folder, turn it on again. On a Mac, turn it off before you
delete the app. A few simple Linux window managers do not start programs this way.

## The AI

OpenFall looks for an AI on your computer and uses the first one it finds:

1. **Claude Code**, if it is installed and signed in
2. An **API key** in the usual environment variables, or one you enter in Settings:
   Anthropic, OpenAI, Gemini or OpenRouter
3. **Ollama** with a model that can use tools, which runs on your computer
4. The **free AI**, if you connected it

If there is none, OpenFall offers to install Claude Code for you, or to **connect a free AI**.
For that you sign in to your own free OpenRouter account in the browser. It allows about 50
requests a day, each step of a task uses one, and a task pauses after 20 steps. Free AI
services may keep what you send and train on it.

OpenFall has no server in between. OpenFall starts the `claude` program that you installed, which signs in
by itself, so OpenFall never sees your login. Your plan's limits and Anthropic's terms apply.

## What it can do

- **Apps and windows:** open, arrange, click and type in any app, using the names of its
  buttons and fields when it can, and screenshots when it cannot
- **Browser:** open pages, read them and fill in forms, in a separate browser window
- **Files, commands and settings:** find, read, write and move files, run commands, change
  the volume, brightness and theme
- **Undo:** every file it moves, renames or deletes is listed after the task, with a button
  to put it back. You can also just say "Undo that"
- **Files in the chat:** attach files on the computer or the phone, or say "Send me the
  newest invoice" and save it on your phone
- **Voice:** speak instead of typing, in 39 languages, also hands-free. OpenFall can read its
  replies aloud. With Claude Code it begins with the first sentence, while the rest is still
  being written. Other AI services send a reply in one piece, so reading starts after it
- **"Hey OpenFall":** turn it on under **Settings > Voice**, say it from across the room, wait
  for the short sound and speak. It downloads a speech model of 39 MB once, and understands
  English sounds best
- **One after the other:** write the next message while a task is running, and it waits for
  its turn. After a stop or a problem, the messages that wait only start when you choose
  **Continue**
- **Your language:** the menus and messages are also in Arabic, Hindi and Malayalam, with the
  layout from right to left for Arabic. OpenFall follows your system or phone. To choose
  yourself, use **Settings > Language** or the phone's menu. The iPhone app's own buttons are
  in English. You can always talk to the assistant in any language
- **Your phone, too:** on Android it can [use the phone for you](#an-assistant-on-the-phone)
- **Later and repeatedly:** "Every morning at 8, open my mail", or "Tell me when the
  download is done"
- **Search:** find a chat by any words that you or the assistant wrote, or by the name of an
  attached file, on the computer and on the phone
- **Memory and skills:** it remembers what you ask it to, and follows
  [instructions you write once](docs/plugins.md#skills)
- **More tools:** connect [other MCP servers](docs/plugins.md#mcp-servers), such as those for
  GitHub or your notes, or add a tool with [a few lines of Python](docs/plugins.md#plugins)

## Phone and remote access

Choose **Phone & remote** and scan the QR code with an iPhone or Android phone, or open the
link in a browser on another computer. You can chat, speak, see the screen and move the mouse,
from any network.

You do not need an app for this: the web page works in the browser of any phone, tablet or
computer. OpenFall has to stay running on the computer you control.

When you open the page or the app, it shows your last chat, or the task that is running with
its progress. **New chat** is at the top.

There are two ways to connect, and both are free. OpenFall asks when it starts, and you can
change it under **Settings > Phone and remote access**:

| | Tailscale | Cloudflare |
| --- | --- | --- |
| Account | Your own free one. You sign in once in the browser | None |
| Address | Always the same | New after every restart |
| After OpenFall starts | Works after a few seconds | Can take ten minutes or more |
| [Claude, ChatGPT and Gemini](#use-your-computer-from-claude-chatgpt-and-gemini) | ✓ | – |

Both are included, so there is nothing to install. The first time, Tailscale needs a few minutes
to prepare your address, and it asks you to sign in again about every six months. Its free
connection has a speed limit, so the live screen can be slower than at home. The Android app
needs the same version as the computer for a Tailscale address, so update it too.

OpenFall remembers the device. After a restart, open the same page or the Android app again,
and it finds the computer by itself. Until the connection works, it shows that it is
connecting. After a minute it also offers to scan the code again, and goes on trying. Keep the
page as a bookmark or an open tab. Some browsers delete what a page has saved, for example in
a private window or after weeks without a visit. Then scan a new code.

A connected device can do everything you can do, so treat the code like a password. Each
code works once. If you lose a device, choose **Remove** next to it under **Phone & remote**
or in Settings. It is disconnected at once and cannot come back.

## Use your computer from Claude, ChatGPT and Gemini

With Tailscale connected, these apps can use OpenFall's tools on the web and on your phone.
Under **Settings > AI apps (MCP)** choose **Connect** next to one. OpenFall copies a private
link and opens the page where you paste it. No sign-in is needed there. The row says
**Connected** after the app has used the link.

| | Where to paste the link | Good to know |
| --- | --- | --- |
| Claude | **Customize > Connectors > Add custom connector** | The free plan allows one. In a team, an owner adds it |
| ChatGPT | **Plugins > + > Add custom MCP server** | Depends on your plan. OpenAI describes it for Business, Enterprise and Edu |
| Gemini | **Apps > Custom apps** | Only in the US, in English, with a personal account. Elsewhere choose **Copy for Gemini CLI** |

Risky steps still ask on your computer and your connected phones, also if you chose "never".
Treat the link like a password. **Disconnect** ends it at once, and Stop refuses these apps for
a minute.

## An assistant on the phone

The apps for Android and iPhone add a voice assistant to the page. It uses the AI on your
computer, so the computer has to be on, and there is nothing more to pay or sign up for.

**Android.** Open the menu in the app and choose **This phone**:

- **Floating assistant:** an orb above your other apps. Tap it to talk or type in a small
  window, and drag it where you like. You see your words while you speak, and hear the answer.
- **Control this phone:** choose **This phone** instead of **Computer** next to the message,
  and say what you need: "Open YouTube and find Malayalam news", or "What does this message
  say?" The AI reads the screen, opens apps, taps, scrolls and types, and checks the screen
  after each step. It asks before it sends, calls, buys or deletes. The first time, the app
  shows what to tap in Android's settings, opens them at the right place, and tells you
  afterwards whether it is on.
- **"Hey OpenFall":** starts listening when you say it. This downloads a speech model of
  39 MB once.
- **Private apps:** the AI never sees or touches these. Password managers are on the list
  from the start.

**Stop** next to the orb or in the notification ends a task at once. You can also choose
OpenFall as the phone's assistant in Android's settings for default apps.

**iPhone.** Apple allows no app to control other apps, float above them or wait for its own
wake word. So tasks always work on your computer, and you start them with:

- "Hey Siri, ask OpenFall", or "Talk to OpenFall" on the Action Button
- the actions **Ask OpenFall**, **Talk to OpenFall** and **Stop the task** in Shortcuts
- **OpenFall** in the share menu, for text, links, pictures and files

The iPhone app is new and nobody has tried it on a real iPhone yet. It is not in the App
Store, because that costs money every year. You can [build it yourself](CONTRIBUTING.md#iphone-app)
with a Mac and a free Apple account, and have to renew it every 7 days. Without it, the page
in Safari still works.

| | Android | iPhone app | Browser |
| --- | --- | --- | --- |
| Chat, voice, screen and mouse of the computer | ✓ | ✓ | ✓ |
| Your words appear while you speak | ✓ | ✓ | – |
| Orb and small window above other apps | ✓ | – | – |
| "Hey OpenFall" | ✓ | with Siri | – |
| Operates the phone itself | ✓ | – | – |
| Gets text from other apps | ✓ | ✓, also files | – |

Good to know on Android:

- Android 13 and newer first call the switch for **Control this phone** "restricted" for apps
  that are not from a store. The app shows the way: after Android's message, open the app info
  of OpenFall, choose the three dots and **Allow restricted settings**, then try again.
- After the phone restarts, open the app once to bring the orb back.
- Some phones close apps to save battery. If the orb disappears, allow OpenFall to run in
  the background without limits.
- The phone has to be unlocked. Android hides the orb in its own settings, and some apps, such
  as banks, block pictures of the screen. Pictures need Android 11.
- Speech is recognised by the phone's own service. Which languages it knows, such as English,
  Malayalam, Hindi and Arabic, depends on the phone. "Hey OpenFall" is made for English
  sounds and does not understand every accent. Tapping the orb always works.

## You stay in control

- OpenFall **asks first** before anything risky, such as deleting, running a command, sending
  or buying. You can make it ask more often, or never.
- **Ctrl+Alt+Q** or the Stop button ends a task at once. Messages that wait stay where they
  are.
- **Undo** puts back a file that was moved, renamed or deleted, and never overwrites another
  one. It does not cover what a command, an app or a changed text did, a trash that was
  emptied, or drives without a trash, such as most network folders. The chat says so.
- While you move the mouse, it waits.
- It collects nothing. [Security and privacy](SECURITY.md) lists what goes to the AI, speech
  and tunnel services, and the risks that remain.

## Use the tools in Claude Code and other programs

OpenFall's 63 tools also work without its window, in any program that speaks MCP:

```
claude mcp add openfall -- openfall mcp
```

If `openfall` is not found, give the full path instead:

| Installed with | Program |
| --- | --- |
| Windows installer | `%LOCALAPPDATA%\Programs\OpenFall\openfall-cli.exe` |
| macOS | `/Applications/OpenFall.app/Contents/MacOS/openfall-cli` |
| Linux .deb | `/usr/bin/openfall` |

`openfall doctor` shows what works on your computer and what is missing.

## What works where

| | Windows | macOS | Linux X11 | Linux Wayland |
| --- | --- | --- | --- | --- |
| Chat, voice, files, commands, browser | ✓ | ✓ | ✓ | ✓ |
| Chat from a phone | ✓ | ✓ | ✓ | ✓ |
| Start with the computer | ✓ | ✓ | ✓ | ✓ |
| "Hey OpenFall" | ✓ | ✓ | ✓ | ✓ |
| Other MCP servers | ✓ | ✓ | ✓ | ✓ |
| Buttons and fields by name | ✓ | ✓ | most apps | most apps |
| Mouse, keyboard, windows, screen | ✓ | ✓ | ✓ | – |
| Pin the window above other apps | ✓ | ✓ | ✓ | – |
| Hands-free in a small window above other apps | ✓ | ✓ | Chrome, Edge | Chrome, Edge |

- **Wayland** does not let one app control another. Choose an "Xorg" session at login if your
  system offers one. Some Wayland desktops also put the small window behind other apps. Then
  right-click its title bar and choose **Always on Top**, where the desktop offers it.
- **Linux** shows OpenFall in your browser, so pinning keeps that browser window above the
  others. The small window needs Chrome, Edge or a browser like them, and opens when you turn
  on hands-free. In Firefox, and after "Hey OpenFall", the page itself listens instead.
- **macOS:** the small window is new and nobody has tried it on a real Mac yet.

## Run it from source

```
git clone https://github.com/anastoyou/openfall
cd openfall
.\start.bat      # Windows
./start.sh       # macOS and Linux
```

The first start downloads Python and the packages, and needs no administrator rights. For
Tailscale it also needs [Go](https://go.dev/dl/), which the downloads above do not. To
change the code, see [CONTRIBUTING.md](CONTRIBUTING.md) and
[how it works](docs/architecture.md).

## License

[MIT](LICENSE). OpenFall is an independent project, not affiliated with Anthropic, Cloudflare,
Google, OpenAI or Tailscale. The downloads include the licences of the software they contain.
