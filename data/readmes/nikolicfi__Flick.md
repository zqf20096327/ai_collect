<div align="center">

<img src="assets/icon.png" width="128" alt="Flick app icon" />

# Flick

### An AI chatbot that lives on your MacBook's Touch Bar.

Ask a question, read the answer, copy it, and go back to work, without leaving the app you're in.
There is also a full chat window for when you want more room.

<br />

<img src="assets/hero.png" alt="Flick in light and dark mode" width="900" />

</div>

<br />

## What is Flick?

Flick is a small, native macOS app with two faces:

1. **A Touch Bar chatbot.** Flick takes over the Touch Bar in *every* app. Type a question, it appears on the strip, and the answer streams back one short line at a time. Page through it with ‹ ›, copy it with one tap, or start a new chat.
2. **A clean chat window.** Markdown replies, file attachments, a chat history sidebar, drag-to-reorder, and light and dark themes.

It is written in Swift with no third-party packages. It talks directly to the AI provider of your choice with **your own API key**, so there is no account, no subscription, and no server in the middle.

<br />

## The Touch Bar

<div align="center">
<img src="assets/touchbar.svg" alt="Illustration of Flick on the Touch Bar" width="900" />

<sub><i>Illustration of the Touch Bar layout.</i></sub>
</div>

<br />

The bar only shows the controls that do something at that moment:

| Control | What it does |
| :-- | :-- |
| ✕ | Close the bar and hand the Touch Bar back |
| Text field | Shows what you type, and later the answer, in short pages |
| ↑ | Send your message |
| ‹ › | Page through a long answer |
| Copy | Copy the answer to the clipboard, with a checkmark to confirm |
| + | Start a new chat and begin typing straight away |
| 🕘 | Open the full window with your history |
| 🌙 | Turn the Touch Bar black (see below) |

### Typing without stealing focus

When you start typing for the Touch Bar, Flick takes the keyboard through an invisible panel **without activating the app**. Your text shows up only on the Touch Bar, and the app you were working in stays where it is. This needs **no Accessibility, Input Monitoring or Screen Recording permission**.

### Touch Bar modes

| Mode | Behaviour |
| :-- | :-- |
| **Pinned** | The full Flick bar is visible in every app |
| **Black** | The bar is solid black everywhere. Tap it to bring Flick back |
| **Standard asleep** | Black, and a tap wakes the normal Touch Bar of the app in front |
| **Unpinned** | The normal Touch Bar. Tap the Flick button in the Control Strip to turn Flick on |
| **Normal** | Flick shows only while its own window is in front |

### Global shortcuts

They work in every app and need no permissions.

| Shortcut | Action |
| :-- | :-- |
| `⌘ ⌥ [` | Black screen / show Flick |
| `⌘ ⌥ ]` | Switch to the standard Touch Bar |
| `⌘ ⌥ ]` twice | Black, and waking it shows the standard Touch Bar |
| `⌘ \` | Show / hide the sidebar (in the window) |

<br />

## The window

- **Streaming answers** appear as they are written.
- **Light markdown** such as bold text is rendered.
- **Chat history** is kept in the sidebar. Rename or delete a chat from its `…` menu or by right-clicking.
- **Drag to reorder** your chats. The row you drag is the only thing that moves, and the rows around it slide out of the way.
- **Attach files** with the `+` button: text files, images and PDFs, up to 5 per message and 10 MB each.
- **Hide the sidebar** with the button in the title bar or `⌘ \`.
- **Menu bar icon** gives quick access to the window, Touch Bar modes, *Show in Dock* and *Launch at Login*.
- **A little easter egg** is hiding in the asterisk on the welcome screen. Try poking it.

### Light and dark, or follow the Mac

<table>
<tr>
<td align="center"><img src="assets/welcome-light.png" alt="Flick in light mode" /><br /><sub>Light</sub></td>
<td align="center"><img src="assets/welcome-dark.png" alt="Flick in dark mode" /><br /><sub>Dark</sub></td>
</tr>
</table>

Pick **Automatic**, **Light** or **Dark** in Settings. The greys lean slightly blue so they sit well with Flick's accent colour and the soft glow behind the logo.

### Settings

<div align="center">
<img src="assets/settings-dark.png" alt="Flick settings" width="680" />
</div>

<br />

## Bring your own model

Paste an API key in Settings and Flick picks the provider from the key.

| Key looks like | Provider | Default model |
| :-- | :-- | :-- |
| `AIza…` | Google Gemini ([free key from AI Studio](https://aistudio.google.com/apikey)) | `gemini-3.1-flash-lite` |
| `sk-…` | OpenAI | `gpt-4o-mini` |
| `sk-ant-…` | Anthropic | `claude-haiku-5-5` |

The models are plain constants at the top of `FlickModel` in `Model.swift`. Change them to whatever you like.

Answers are kept deliberately short. Flick leads with the answer and goes into detail only when you ask for more, because a Touch Bar is a single line. The system prompt is also different for the Touch Bar (plain text, no markdown) and for the window (light markdown).

<br />

## Getting started

**Requirements:** a Mac with macOS 13 or later and Xcode 14 or later. The Touch Bar features need a MacBook Pro with a Touch Bar. The window works on any Mac.

```bash
git clone https://github.com/nikolicfi/Flick.git
cd Flick
open Flick.xcodeproj
```

1. Press **Run** in Xcode. The project is signed ad hoc, so you don't need a paid developer account.
2. Open **Settings** in the app and paste your API key.
3. Start typing on the Touch Bar, or open the window from the menu bar icon.

**Launch at Login:** in Xcode choose *Product → Show Build Folder in Finder*, copy `Products/Debug/Flick.app` into `/Applications`, open it from there and turn on *Launch at Login* in the menu bar icon.

> If you use another Touch Bar app with the same shortcuts, quit it first. Both would try to claim `⌘ ⌥ [` and `⌘ ⌥ ]`.

<br />

## How it's built

Flick is a SwiftUI app with an AppKit core. SwiftUI draws the window, and AppKit handles everything SwiftUI can't: the Touch Bar, global hotkeys, the menu bar item and the window chrome.

```mermaid
flowchart LR
    subgraph UI["Window (SwiftUI)"]
        V[Views.swift<br/>chat, sidebar, settings]
    end
    subgraph Core["Core"]
        M[FlickModel<br/>chats, streaming, providers]
        K[(Keychain<br/>API key)]
        S[(Application Support<br/>chats.json + attachments)]
    end
    subgraph TB["Touch Bar (AppKit)"]
        T[TouchBarController<br/>modes, pager, tray item]
        H[HotKey<br/>Carbon global shortcuts]
        P[Invisible keyboard panel]
    end
    A[FlickApp.swift<br/>app delegate, menu bar, window chrome]

    A --> V
    A --> T
    V <--> M
    T <--> M
    H --> T
    P --> T
    M --- K
    M --- S
    M -- "streamed request" --> API[(Gemini / OpenAI / Anthropic)]
```

### Project layout

```
Flick/
├── Flick.xcodeproj
├── Flick/
│   ├── FlickApp.swift   App start, menu bar item, window and window-button layout, appearance
│   ├── Model.swift      Chats, attachments, Keychain, provider requests, streaming, Touch Bar paging
│   ├── TouchBar.swift   Touch Bar controller, modes, global hotkeys, invisible keyboard input
│   ├── Views.swift      Theme, chat window, sidebar, composer, settings
│   └── Assets.xcassets  App icon and menu bar icon
└── assets/              Screenshots used in this README
```

### Interesting details

- **Streaming.** Each provider's server-sent events are read line by line and turned into text as they arrive. The same stream feeds the window and the Touch Bar.
- **Paging for a one-line display.** Answers are word-wrapped into pages that fit the Touch Bar's field, and the live text you type is scrolled so the caret stays visible.
- **System-wide Touch Bar.** To cover the Touch Bar in every app, Flick uses the private `DFRFoundation` framework and the system-modal Touch Bar API, plus a Control Strip item. Private APIs can change, so this part *may break with a future macOS update*.
- **Global shortcuts without permissions.** Shortcuts are registered with Carbon's `RegisterEventHotKey`, which doesn't need Accessibility access.
- **Rename in place.** The chat name is a single AppKit text field that is merely switched to editable, so the text never shifts while you rename.
- **Custom drag to reorder.** The system drag-and-drop always draws a second drag image, so the sidebar uses a plain drag gesture instead. The dragged row follows the mouse, the rows it passes slide aside, and the order is saved on drop.
- **Window chrome.** The traffic-light buttons are re-positioned to sit inset like a modern Mac app, and re-applied whenever AppKit lays the title bar out again.
- **No dependencies.** Everything is Apple frameworks: SwiftUI, AppKit, Combine, Carbon, Security and ServiceManagement.

<br />

## Privacy and security

- **Your API key is stored in the macOS Keychain**, not in a preferences file. Keys saved by older versions are moved into the Keychain automatically.
- **Nothing is hard-coded.** The repository contains no keys, accounts or personal data, and the `.gitignore` blocks common secret files so they can't be committed by accident.
- **No server of mine.** Messages go straight from your Mac to the provider whose key you entered, over HTTPS, with the key in a request header and never in a URL. Flick has no analytics and no telemetry.
- **Nothing is cached.** Requests use an ephemeral URL session, and error text from a provider is scrubbed of anything that looks like a key before it is shown.
- **Your chats stay on your Mac** in `~/Library/Application Support/Flick/`, in a folder only your user can open (`chats.json` and an `Attachments` folder). They are not encrypted at rest, so use FileVault. Deleting a chat removes its attached files too.
- The app is **not sandboxed**, which the system-wide Touch Bar needs. Read the source if you want to see what it does. It is only four files.

See [SECURITY.md](SECURITY.md) for how to report a vulnerability.

<br />

## Good to know

- The system-wide Touch Bar relies on private macOS APIs, so a future macOS release might break it. The window and chat keep working either way.
- Free API plans have rate limits. Flick shows a clear message when you reach one.
- Apple removed the Touch Bar from new MacBooks, so the Touch Bar side of Flick is for Touch Bar MacBook Pro models only.

<br />

<div align="center">

Made by **[nikolicfi](https://github.com/nikolicfi)**.

If you like Flick, a ⭐ on the repo helps a lot.

</div>
