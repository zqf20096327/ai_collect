![Antigravity Remote Control. A locked Request Review menu points to Auto Accept on an iPhone.](docs/images/auto-accept.webp)

# Antigravity Remote Control

Control a running **Antigravity** session from your phone. Read the latest diff, send a follow-up with a specific model and thinking effort, or approve a command while the agent waits.

**The companion runs on macOS only.** The phone uses a web browser. A Swift HTTP server on your Mac streams updates over Server-Sent Events (SSE).

[Quick start](#quick-start) · [How it works](#how-it-works) · [Self-host over HTTPS](docs/HOSTING.md) · [CLI and API](docs/DEVELOPMENT.md) · [Security](docs/SECURITY.md)

<img align="right" width="27%" src="docs/images/phone.png" alt="The mobile web client in demo mode, with a code change, test result, permission request and model picker">

## From your phone

- **Follow a run.** Search conversations by project. Expand commands, output, diffs and subagent reports.
- **Choose a model.** Tap the model above the keyboard in a new or existing chat. Pick a model available to your account, then choose its **Thinking effort** where supported. The companion verifies your selection on the Mac before sending.
- **Send work.** Start a conversation in an existing project, run `/boost` or `/swarm`, or push a queued message.
- **Review requests.** Inspect a command, grant one-time permission, skip it or answer a multiple-choice question.

### Auto Accept

Even when **Request Review** is locked on your account, the companion can press eligible one-time approval buttons as they appear. The Antigravity account setting stays locked. Questions and permanent grants still require a person.

Tap **Auto Accept** in one chat or enable **Auto Accept for all conversations** in Settings. It starts off and remembers your choice across restarts. Enabled commands can run with your Mac user’s privileges while you are away. [Approval rules and risks](docs/SECURITY.md#auto-accept)

<br clear="right">

## Quick start

Use **macOS 13+**, a Swift 6 toolchain and the standalone **Antigravity.app**. From the repository root, build and install the menu bar companion.

```sh
make install
open /Applications/AntigravityRemoteControl.app
```

1. Open a project in Antigravity on your Mac.
2. Click **Request & Open Accessibility Settings** in the companion and enable **Antigravity Remote Control**.
3. On the same trusted Wi-Fi, scan the QR code or open the displayed address and enter the six-digit PIN.

Local mode uses HTTP. Use a trusted network or [set up HTTPS](docs/HOSTING.md). To explore the interface with simulated conversations and no Accessibility permission, run `make run-demo`. Quit the installed companion first if it is already using port `8765`.

## Connect from anywhere

Host the web client on a VPS you control. `make web` exports three static files. Caddy serves them over HTTPS and forwards `/api/*` through an outbound SSH tunnel to your Mac. The Mac must stay awake with Antigravity running.

[Set up your server and remote QR code →](docs/HOSTING.md)

## How it works

### 1. Read conversation history from disk

[TranscriptStore](Sources/ControlCore/TranscriptStore.swift) opens Antigravity’s SQLite conversation index read-only. For each known conversation it prefers the full JSONL transcript and falls back to the shorter log when needed.

```text
~/.gemini/antigravity/
├── conversation_summaries.db
└── brain/
    └── <conversation-id>/
        └── .system_generated/
            └── logs/
                ├── transcript_full.jsonl
                └── transcript.jsonl
```

[TranscriptParser](Sources/ControlCore/TranscriptParser.swift) converts new records into messages, code edits and command output. The browser fetches timeline updates as events arrive. Reading history leaves the Mac’s active conversation in place.

### 2. Act through macOS Accessibility

[LiveAccessibilityProvider](Sources/ControlCore/LiveAccessibilityProvider.swift) scans Antigravity’s Accessibility tree. A simplified snapshot looks like this.

```text
Antigravity.app
└── Window
    ├── Sidebar
    │   ├── Conversation 1
    │   └── Conversation 2
    ├── Chat
    │   ├── Message
    │   ├── Button "Allow once"
    │   └── Button "Skip"
    └── Composer
        ├── TextArea
        ├── PopUpButton "Select model"
        └── Button "Send"
```

The companion identifies controls by role, label and position in the tree. For example, tapping **Allow once** sends a prompt ID and single-use nonce to the Mac, where the companion resolves the live control and performs the action. Opening the model picker can switch the active chat on the Mac to read that conversation’s menus.

## Compatibility

| Component | Support |
| --- | --- |
| Desktop | Standalone Antigravity for macOS (`com.google.antigravity`). Antigravity IDE is excluded. |
| Reference version | **2.42.0**. App detection and model menus inspected on macOS. Automated actions tested with simulated data. |
| Web client | Responsive layouts tested in Chromium and WebKit, in light and dark modes. |

This is an independent project. Antigravity updates can change the transcript format or UI labels. Run `make check` to inspect the detected version and Accessibility status. Rebuilding the ad hoc signed app may require granting permission again.

[MIT License](LICENSE)
