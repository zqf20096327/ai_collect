<p align="center">
  <img src="docs/icon.png" width="160" alt="Local Agent Shell icon">
</p>

<h1 align="center">Local Agent Shell</h1>

<p align="center">
  <b>An AI agent that lives on your iPhone.</b><br>
  It runs a model on the phone, works in a real 64-bit Linux inside the app (Debian by default),
  installs packages, writes and runs code, and tells you what it did. No server needed.
</p>
<p align="center">
  <a href="https://testflight.apple.com/join/YeaVAtQS"><b>Try the beta on TestFlight →</b></a><br>
  <sub>Requires iOS / iPadOS 27</sub>
</p>
<p align="center">
  <img src="docs/screenshots/projects.png" width="260" alt="Projects, the project's Debian Linux running, and the on-device model">
  <img src="docs/screenshots/tool-call-python-version.png" width="260" alt="The agent runs python3 --version in the project's Debian">
  <img src="docs/screenshots/fetch-result.png" width="260" alt="The agent reads Hacker News and lists the top stories">
</p>

> **Early version (0.2).** Runs on iOS / iPadOS 27. Tested on an iPhone 17 Pro Max with
> Qwen3.5 4B, and in the iOS Simulator with server models. On the Home Screen the app is called
> **LocalAgent**.

## What it does

Local Agent Shell combines four things in one app:

- **A model on the device.** Open-weight models (Qwen3.5, Gemma 4, LFM2.5, …) run on the phone
  with [MLX](https://github.com/ml-explore/mlx-swift-lm), downloaded from Hugging Face into the app
  or into a folder you choose in Files, which other apps can share. Qwen3.5 4B
  runs at about 24 tokens/s on an iPhone 17 Pro Max. A model on your own server or a cloud API
  (OpenAI-compatible or Anthropic) works too.
- **A real 64-bit Linux per project.** [SwiptermKit](https://github.com/swipt-automation/SwiptermKit)
  runs ARM64 distributions in the app: Debian, Ubuntu, Fedora, Arch, Alpine and about 25 more,
  with their own package managers. Each project is a folder the agent works in, also visible in
  the Files app, and has a Linux of its own.
- **A small agent made for small models.** A handful of purpose-built tools instead of improvised
  shell pipelines, and a prompt that fits the model: a compact one for on-device models, a full
  one for server models. Both are editable in Settings → Prompts.
- **Your data stays on the device.** No accounts and no analytics. With an on-device model,
  nothing leaves the phone unless the task needs the network.

| | | |
|:---:|:---:|:---:|
| <img src="docs/screenshots/projects.png" width="240"><br>**Projects**, the Linux that runs, and models | <img src="docs/screenshots/linux-setup.png" width="240"><br>**Setting up Debian** in a new project, shown in the terminal | <img src="docs/screenshots/who-are-you.png" width="240"><br>**Thinking** shown as its own block |
| <img src="docs/screenshots/tool-call-permission.png" width="240"><br>**Permissions** before commands and installs | <img src="docs/screenshots/tool-call-python-version.png" width="240"><br>**`run_command`** in the project's Linux | <img src="docs/screenshots/fetch-url.png" width="240"><br>**`fetch_url`** reads a web page |
| <img src="docs/screenshots/fetch-result.png" width="240"><br>The agent reports what it found | <img src="docs/screenshots/settings.png" width="240"><br>**Settings**: servers, prompts, Linux for new projects | <img src="docs/screenshots/settings-prompts.png" width="240"><br>**Prompts**: a full set for servers, a compact one for the phone |
| <img src="docs/screenshots/models.png" width="240"><br>**On-device models** with a memory check | <img src="docs/screenshots/settings-models.png" width="240"><br>**Model storage** in a folder you choose | <img src="docs/screenshots/settings-mcp.png" width="240"><br>**Tools & MCP**: MCP servers and agent limits |

## How it works

### Projects and tasks

A project is a folder: `/projects/<name>` in Linux and Files → LocalAgent → Projects on the device.
It has a model, which you can change at any time, its own Linux (a distribution and a kernel,
chosen in New Project), and its own tasks (conversations). An `AGENT.md` in the folder gives the
agent standing instructions for that project.

### The agent's tools

| Tool | What it does | Where it runs |
|---|---|---|
| `read_file`, `write_file`, `edit_file` | Read and change files, with line numbers | Directly on the project folder (fast) |
| `list_files`, `find_files`, `grep` | Look around the project | Directly on the project folder |
| `run_command` | Run a program or script | `/bin/sh` in the project's Linux |
| `install_package` | Install packages | The distribution's package manager (apt, dnf, apk, pacman…) |
| `fetch_url` | Read a web page as text | The phone's network stack |

Small models make predictable mistakes, so the tools help:

- **`run_command`:** another distribution's package manager (`apk` on Debian, `brew` anywhere) is
  answered with the right way, `sudo` is dropped (you are root), and a missing command comes back
  with the package that provides it.
- **`install_package`:** names are mapped to the distribution's (`py3-pip` → `python3-pip` on
  Debian, `build-essential` → `base-devel` on Arch), and an unknown name returns suggestions.
- **`edit_file`:** line numbers copied from `read_file` and wrong indentation are tolerated, and
  when the text isn't found, the closest lines are shown.

### Permissions

Reading is always allowed. Each project chooses: **Ask Every Time**, **Allow File Edits**, or
**Allow Everything**. When asked, you can allow once, always allow a tool, or deny.

### Long tasks on a small model

- **Cache reuse.** Each step of a task only processes what's new since the last step: the
  model's KV cache is reused between tool calls.
- **Live progress.** Token counts and speed update live, including while the model writes a
  long tool call, which shows as "Writing a tool call… N tokens".
- **Fitting the context.** When the context fills up, old tool output is shortened first, then
  the task is summarized so the agent can keep going.

### The Linux environment

Each project's Linux is a container: a distribution's root filesystem in a disk image of its own,
set up once (download, then a setup script inside it) and booted when its commands or terminal
need it. SwiptermKit emulates ARM64 without a JIT. With the **Built-in** kernel (the default) the
kernel is compiled into the app and runs natively, so only programs are emulated; the
**Distribution** kernel is the distribution's own, emulated too: slower, but the real thing. One
project's Linux runs at a time. **Reset Linux…** in a project's settings sets it up again
(project folders are kept).

## Build it

### Requirements

- A Mac with Apple silicon, Xcode 27 or later, iOS / iPadOS 27 or later on the device
- [XcodeGen](https://github.com/yonaskolb/XcodeGen)

```sh
brew install xcodegen
```

### Steps

```sh
git clone https://github.com/alex0com/LocalAgentShell.git
cd LocalAgentShell
xcodegen generate
open LocalAgentShell.xcodeproj
```

Choose the **LocalAgentShell** scheme and run it in a simulator or on a device. The first build
downloads SwiptermKit's prebuilt frameworks (about 70 MB). Xcode asks once to trust SwiftTerm's
build plugin; on the command line add `-skipPackagePluginValidation`.

### On your iPhone

Copy `Config/Local.xcconfig.example` to `Config/Local.xcconfig` (git-ignored) and set your team
and a bundle ID:

```
PRODUCT_BUNDLE_IDENTIFIER = com.example.localagent
DEVELOPMENT_TEAM = ABCDE12345
CODE_SIGN_STYLE = Automatic
```

Then build and install from Xcode, or:

```sh
xcodebuild -project LocalAgentShell.xcodeproj -scheme LocalAgentShell -destination 'id=<device id>' \
  -derivedDataPath build/DerivedData -skipPackagePluginValidation -allowProvisioningUpdates build
xcrun devicectl device install app --device <device id> \
  build/DerivedData/Build/Products/Debug-iphoneos/LocalAgentShell.app
```

On-device models and Linux need the **Increased Memory Limit** and **Extended Virtual Addressing**
capabilities on your App ID; automatic signing adds them. In the app, tap **New Project → Get Models…** and download Qwen3.5 4B to start.

### TestFlight

`Tools/testflight.sh` archives a Release build (the build number is the date and time) and
uploads it to App Store Connect; `--no-upload` only exports `build/testflight/LocalAgentShell.ipa`. It
needs `Config/Local.xcconfig`, an app record with that bundle ID in App Store Connect, and Xcode
signed in to your account (or an App Store Connect API key in `ASC_KEY_PATH`, `ASC_KEY_ID`,
`ASC_ISSUER_ID`).

### Screenshots and icon

- `Tools/screenshot.sh --loop` takes screenshots of a connected iPhone into `docs/screenshots/`.
- `swift Tools/make-icon.swift` redraws the app icon (light and dark).

## Tests

| What | Command |
|---|---|
| Agent tools, engine, MCP, transcript (macOS; the host shell stands in for Linux) | `cd Packages/AgentKit && swift test` |
| Containers: exit marker, catalog, setup script (macOS) | `cd Packages/AgentLinux && swift test` |
| …with real containers (downloads Alpine; `AGENT_LINUX_DISTRIBUTION=debian` for Debian) | prefix the line above with `AGENT_LINUX_INTEGRATION=1` |
| MLX request mapping and session reuse | `cd Packages/AgentLocal && xcodebuild test -scheme AgentLocal -destination 'platform=macOS' -skipPackagePluginValidation` |
| …with a real model (downloads Qwen3.5 0.8B) | prefix the line above with `TEST_RUNNER_AGENT_LOCAL_INTEGRATION=1` |
| Containers in the app: setup, boot, commands, timeouts, files, terminal | `xcodebuild test -scheme LocalAgentShell -destination 'platform=iOS Simulator,name=iPhone 18 Pro' -skipPackagePluginValidation -only-testing:LinuxTests` |
| UI: create a project, the agent runs a command in its Linux, the terminal | see below |

`Tools/fetch-test-rootfs.sh` downloads a small Alpine image once; with
`TEST_RUNNER_LOCALAGENT_LINUX_ARCHIVE=<its path>` the app tests set containers up from it instead of
the network.

The UI tests use the mock server and start from a fresh install:

```sh
python3 Tools/MockServer/mock_server.py --port 8080 --vision --tps 200 &
xcrun simctl uninstall booted local.localagent.app   # or your bundle ID from Config/Local.xcconfig
TEST_RUNNER_LOCALAGENT_LINUX_ARCHIVE="$(Tools/fetch-test-rootfs.sh)" \
xcodebuild test -scheme LocalAgentShell -destination 'platform=iOS Simulator,name=iPhone 18 Pro' \
  -skipPackagePluginValidation -only-testing:LocalAgentShellUITests/SmokeTests/testAgentRunsACommandInLinux
```

## Project structure

| Folder | Contents |
|---|---|
| `App/` | The iOS app: SwiftUI screens, the UIKit transcript, the SwiftTerm terminal |
| `Packages/AgentKit/` | Chat engine, the agent's tools, the prompt library, MCP, transcript; tests run on macOS |
| `Packages/AgentLocal/` | On-device models (MLX) and KV cache reuse |
| `Packages/AgentLinux/` | Projects' Linux containers on SwiptermKit: catalog, setup, command runner, terminal |
| `LinuxTests/` | Container tests, run inside the app in the simulator |
| `Tools/` | Mock servers, test rootfs download, TestFlight, screenshots, icon |
| `UITests/` | UI tests against the mock server |
| `docs/` | Icon, screenshots, privacy policy, TestFlight notes |

`CLAUDE.md` describes the architecture in more detail.

## License

Local Agent Shell is free software under the **GNU General Public License v3**, because it includes
SwiptermKit. See [LICENSE](LICENSE) and [NOTICE.md](NOTICE.md): where the code comes from, a note
on App Store distribution, and the licenses of the packages it uses.

Built on [SwiptermKit](https://github.com/swipt-automation/SwiptermKit), [mlx-swift-lm](https://github.com/ml-explore/mlx-swift-lm),
[SwiftTerm](https://github.com/migueldeicaza/SwiftTerm), [GRDB](https://github.com/groue/GRDB.swift),
the [MCP Swift SDK](https://github.com/modelcontextprotocol/swift-sdk) and the other packages listed
in NOTICE.md. Claude, an AI model from Anthropic, wrote the source code; Alex Birkovsky directed
the work.
