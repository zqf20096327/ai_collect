<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/media/verso-lockup-dark.svg">
    <img src="docs/media/verso-lockup-light.svg" alt="Verso" width="300">
  </picture>
</p>

<h3 align="center">Run AI on your own hardware.</h3>
<p align="center">Right on this computer or from your other devices.</p>

<p align="center">
  <a href="#features">Features</a> · <a href="#install"><b>Install</b></a> · <a href="#hardware">Hardware</a> ·
  <a href="#engines-tools-and-agents">Tools</a> · <a href="#help">Help</a> · <a href="#support-verso">Support</a>
</p>

<p align="center">
  <!-- Latest on GitHub is always Station; the Deck badge filters its own tags. -->
  <a href="https://github.com/GESS32/verso/releases/latest"><img src="https://img.shields.io/github/v/release/GESS32/verso?label=station&color=B03B34" alt="Verso Station release"></a>
  <a href="https://github.com/GESS32/verso/releases?q=deck-v&expanded=true"><img src="https://img.shields.io/github/v/release/GESS32/verso?filter=deck-v*&include_prereleases&label=deck&color=B03B34" alt="Verso Deck release"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MPL--2.0-241C1E" alt="MPL-2.0"></a>
  <a href="https://buymeacoffee.com/gess32"><img src="https://img.shields.io/badge/Buy_me_a_coffee-FFDD00?logo=buymeacoffee&logoColor=000" alt="Support Verso on Buy Me a Coffee"></a>
</p>

<p align="center"><sub><b>English</b> · <a href="docs/lang/README.ru.md">Русский</a> · <a href="docs/lang/README.zh-CN.md">简体中文</a></sub></p>

Verso queues jobs for local AI and other tools so they can share one GPU and CPU.

Say you’re chatting with a local model and want to generate a few images. If both use the same GPU, Verso runs jobs
for the same engine back to back so it reloads models less often. If the chat engine has to stop, Verso asks first.
The job waits until you allow it in the terminal, in the window of the station or in Verso Deck.

**One computer is enough.** Verso Station comes with Verso CLI. Run `verso` in the terminal on that computer or give
an AI agent access to the same tools. You can also connect from a Mac with Verso Deck.

**Jobs run on the station.** Close the terminal and pick up the result later, from another device too.
Jobs that don’t need the GPU, such as a web search or audio extraction, run in parallel with those that do.

## What works today

Verso Station runs on Ubuntu 24.04 or newer. I’ve tested one GPU, the AMD Radeon RX 9070 XT.
I haven’t tested NVIDIA yet. You install the engines and models yourself.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/media/how-it-works-dark.svg">
    <img src="docs/media/how-it-works-light.svg" width="880" alt="Verso CLI and agents can run alongside Verso Station on Ubuntu. A Mac can connect over the home network or Tailscale.">
  </picture>
</p>

## Features

<table>
  <tr>
    <td width="50%">
      <picture>
        <source media="(prefers-color-scheme: dark)" srcset="docs/media/gpu-sharing-dark.svg">
        <img src="docs/media/gpu-sharing-light.svg" alt="Six jobs on an RX 9070 XT took 118 seconds with six engine starts or 49 seconds with two starts in the Verso queue.">
      </picture>
      <p><b>Share one GPU.</b> Verso plans the queue to switch engines less often and runs jobs for the same engine back to back. If a job needs another engine to stop, it waits for your
      permission. On an AMD Radeon RX 9070 XT, six mixed jobs (three 0.5 MP images and three chat questions) took
      49 seconds in the queue and 118 seconds one at a time, the median of three runs each.
      <a href="docs/hardware-reports.md#six-jobs-with-the-queue-and-without">How it was measured</a>.</p>
    </td>
    <td width="50%">
      <img src="docs/media/deck-run.gif" alt="Verso Deck: pick a tool, choose a file, watch the progress, open the result">
      <p><b>Run a job from your Mac.</b> Pick a tool and a file in the menu bar. Follow the job in Verso Deck and
      open the result when it’s ready.</p>
    </td>
  </tr>
  <tr>
    <td width="50%">
      <picture>
        <source media="(prefers-color-scheme: dark)" srcset="docs/media/window-overview-dark.png">
        <img src="docs/media/window-overview-light.png" alt="The window of Verso Station, page Overview: a job waits for permission to switch engines, the chat model is running, the queue and the load of the GPU, its memory and the CPU below.">
      </picture>
      <p><b>See the station in a window.</b> On Ubuntu 26.04 or newer, the <a href="docs/window.md">window</a> shows what runs,
      what waits for your answer and how busy the computer is. Start and stop engines, turn tools on and connect your other devices.</p>
    </td>
    <td width="50%">
      <picture>
        <source media="(prefers-color-scheme: dark)" srcset="docs/media/window-files-dark.png">
        <img src="docs/media/window-files-light.png" alt="The window of Verso Station, page Files: pictures of a vat, a bell, a hammer and an anvil that the station has made.">
      </picture>
      <p><b>Find every result in one place.</b> Look at pictures, video, sound and text, download or delete them, and choose
      how long the station keeps them.</p>
    </td>
  </tr>
  <tr>
    <td width="50%">
      <img src="docs/media/manifest-to-form.png" alt="A tool manifest on the left and the form Verso Deck builds from it on the right">
      <p><b>Write a tool.</b> Describe a script, an HTTP service or a ComfyUI workflow in <code>verso.json</code>.
      Clients build the form from that file. Verso Station runs scripts in a sandbox by default.</p>
    </td>
    <td width="50%">
      <img src="docs/media/agents.gif" alt="A coding agent in the terminal searching the web through the station">
      <p><b>Give your agent tools.</b> Connect Claude Code, Codex, OpenCode or pi to the station over MCP.
      Your agent can keep using its own model. Or install the <a href="docs/coding-agents.md#the-skill"><code>verso</code>
      skill</a>, which teaches an agent to use the station from the terminal.</p>
    </td>
  </tr>
</table>

To pass the result of one tool to the next, build a [pipeline](docs/pipelines.md). Start it and allow engine changes once, and
the station works through all steps by itself. In this run, one line became assets for a game:

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/media/game-assets-dark.svg">
    <img src="docs/media/game-assets-light.svg" width="880" alt="One line became four game objects in 13.5 minutes: 22 steps, six engine starts and no actions by hand after the start. Each object has a picture, a 3D model and a card. Instead of bellows there is a bell.">
  </picture>
</p>

[How it works, what went wrong and how to build it yourself](docs/game-assets.md). Verso has no official 3D tool yet: here the
models come from a [tool of my own](docs/tools.md).

<p align="center">
  <img src="docs/media/notch.gif" width="640" alt="The state and the load of the station in the MacBook notch">
  <br><sub>With <a href="https://github.com/Ebullioscopic/Atoll">Atoll</a>, Deck shows the station’s load
  in the MacBook notch.</sub>
</p>

## Install

### Verso Station

Open a terminal on Ubuntu 24.04 or newer (x86-64 or [ARM64](#hardware)). You’ll need Linux 6.2 or newer and `sudo`.
The installer adds the signed apt repository and installs Verso Station and Verso CLI.
Start the service and check that `verso status` prints its version and state.

```sh
curl -fsSL https://gess32.github.io/verso/install.sh | sh   # adds the signed apt repository and installs verso-station
systemctl --user enable --now verso-station
verso status
```

For the [window](docs/window.md) of the station, run `sudo apt install verso-desktop` as well. It needs Ubuntu 26.04 or newer:
older releases lack the version of libadwaita, a system library, that it is built with. The station and `verso` don’t need it.

<details>
<summary>Without the script</summary>

```sh
sudo install -d -m 0755 /etc/apt/keyrings
curl -fsSL https://gess32.github.io/verso/apt/verso.gpg | sudo tee /etc/apt/keyrings/verso.gpg >/dev/null
printf 'Types: deb\nURIs: https://gess32.github.io/verso/apt\nSuites: stable\nComponents: main\nSigned-By: /etc/apt/keyrings/verso.gpg\n' \
  | sudo tee /etc/apt/sources.list.d/verso.sources >/dev/null
sudo apt update && sudo apt install verso-station ffmpeg
```

Alternatively, download the `.deb` from the [latest release](https://github.com/GESS32/verso/releases/latest)
and run `sudo apt install ./verso-station_*.deb` in the download folder. The standalone package doesn’t add the
repository. Only systems with the repository configured get [updates](docs/quickstart.md#update) via `sudo apt upgrade`.

Either way, run the `systemctl` and `verso status` commands above after installation.

</details>

### First job

Extract the sound from a two-second clip. You don’t need a GPU or a model. Run these commands in an empty folder.

```sh
sudo apt install ffmpeg
verso tools install /usr/share/verso/tools/extract-audio
verso tools activate verso/extract-audio
ffmpeg -v error -f lavfi -i testsrc=d=2 -f lavfi -i sine=d=2 -shortest clip.mp4
verso run verso/extract-audio video=clip.mp4 -o out
```

The last command prints the path to the WAV file in `out/`.
To pick up a result later, find the job with `verso runs list` and run `verso runs download RUN_ID`.

Once you [connect a chat model](docs/quickstart.md#first-answer-from-a-model), `verso chat "Your question"` answers in the terminal.

[Uninstall](docs/quickstart.md#uninstall)

<details>
<summary><b>Set up with Claude Code or Codex</b></summary>

```text
Help me set up Verso Station on this machine using https://github.com/GESS32/verso/blob/main/docs/quickstart.md.
Check the OS, architecture, prerequisites and existing installation first.
Explain the plan in my language. Use the supported release for my platform,
verify its checksum when provided and follow the Quickstart.
Keep existing settings and data. Ask before privileged changes, replacing
files, stopping services, opening network access or downloading large models.
Never ask me to paste secrets into chat or disable security controls.
If this platform is unsupported, explain the options and stop.
Run the documented example with sample data and verify that a WAV file is extracted from the sample video.
If a step fails, diagnose it and explain any remaining blocker.
Show me what changed, how to repeat the example and how to undo the setup.
```

</details>

### From another device (optional)

By default, only this computer can reach Verso Station. [Enable home network access](docs/quickstart.md#home-network)
and run `verso devices pair laptop` on the station. Choose one of the two clients below.

**Verso Deck for Mac** targets macOS 13 or newer. I’ve tested it only on Apple silicon.

```sh
brew install gess32/tap/verso-deck && verso-deck
```

After `brew upgrade`, quit Deck and reopen it. Without Homebrew, [download the DMG](https://github.com/GESS32/verso/releases?q=deck-v&expanded=true).
It’s unsigned. On first launch, go to **System Settings → Privacy & Security → Open Anyway**.

The station prints a one-time code and a link that starts with `verso://pair?`.
In Deck, choose **Station → Pair with a Station…** and paste the whole link, not just the code.

**Verso CLI.** On a Mac, run `brew install gess32/tap/verso`.
For other systems, see [Install the CLI](docs/cli.md#install). Run both commands printed by `verso devices pair`.

## Hardware

| Verso Station | Tested |
| --- | --- |
| Ubuntu 26.04, x86-64 | Queue, engines and sandbox on an AMD Radeon RX 9070 XT |
| Ubuntu 24.04 and 26.04, ARM64 | Installation and first job only, in containers without a GPU |

[Hardware reports](docs/hardware-reports.md) · [Send a report](https://github.com/GESS32/verso/issues/new?template=install-report.yml)

## Engines, tools and agents

**Engines.** Use Strata or an OpenAI-compatible server for chat and ComfyUI for images.
[Set up the driver](docs/engines.md) so Verso can start and stop engines as they share the GPU.
A chat engine stopped for other work [doesn’t always start again by itself](docs/engines.md#the-queue).

**[Official tools](apps/station/tools/README.md)** can transcribe a recording, upscale an image or search the web.
A new station has none: you install the ones you want. Some need a model or a program such as FFmpeg. [Write a tool](docs/tools.md).

**[Coding agents](docs/coding-agents.md)** can use the station’s tools over MCP with their usual model.
To use the station’s model too, run the agent on the station or connect through Verso Deck on a Mac.
The engine must support the agent’s API format. Claude Code needs the Anthropic format.

## Help

[All guides](docs/README.md) · [Troubleshooting](docs/troubleshooting.md) ·
[Report a bug](https://github.com/GESS32/verso/issues/new?template=bug.yml) · [Roadmap](docs/roadmap.md) ·
[How it works](docs/architecture.md) · [Contribute](CONTRIBUTING.md)

## Support Verso

Verso is a free, open source project. Two steps of the [roadmap](docs/roadmap.md) need new hardware.

1. **A second station.** I need it to develop [Verso Orbit](docs/roadmap.md#verso-orbit-several-stations-as-one),
   which will join several computers in one queue and share the jobs between them to finish the work as fast as possible. It will look for a free GPU where the right
   engine is already running.
2. **A KVM device such as [PiKVM](https://pikvm.org).** I want to
   [turn a station on from Verso and control it remotely](docs/roadmap.md#turning-on-and-controlling-a-station-remotely), with its screen, keyboard and mouse built right into the Verso apps.

You can help buy the hardware on [Buy Me a Coffee](https://buymeacoffee.com/gess32),
[report a bug](https://github.com/GESS32/verso/issues/new?template=bug.yml) or
[tell me how Verso ran on your hardware](docs/hardware-reports.md#send-a-report).
It helps to hear about failed installations too. Thank you for any help.

<a href="https://buymeacoffee.com/gess32"><img src="https://img.shields.io/badge/Buy_me_a_coffee-FFDD00?style=for-the-badge&logo=buymeacoffee&logoColor=000" alt="Support Verso on Buy Me a Coffee" height="40"></a>

## License

[MPL-2.0](LICENSE). The Verso name and logo: [TRADEMARKS.md](TRADEMARKS.md).

## Credits

Thank you to the people behind these projects.

[Strata](https://github.com/Niko1221/Strata) · [ComfyUI](https://github.com/Comfy-Org/ComfyUI) ·
[FFmpeg](https://ffmpeg.org) · [Atoll](https://github.com/Ebullioscopic/Atoll) ·
[bubblewrap](https://github.com/containers/bubblewrap).
