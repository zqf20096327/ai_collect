# Voicelabel: white-label open-source voice AI platforms

**Rebrand open-source voice AI platforms as your own product, on your own server, with one command.**

[![License: Apache-2.0](https://img.shields.io/badge/license-Apache--2.0-blue.svg)](LICENSE)
[![CI](https://github.com/openvoiceagents/voicelabel/actions/workflows/build.yml/badge.svg)](https://github.com/openvoiceagents/voicelabel/actions/workflows/build.yml)
![Self-hosted](https://img.shields.io/badge/self--hosted-yes-teal)

![Voicelabel: make open-source voice AI your own product](.github/social-preview.png)

## The problem

Great open-source voice AI platforms exist. But turning one into **your own product** takes weeks of engineering:

- forking it and replacing the vendor's name, logo and colors on every screen, email and widget;
- removing its telemetry and hosted services;
- closing public sign-up and adding team management;
- setting up servers, HTTPS, domains and call audio;
- and doing it all again every time upstream releases.

## The fix

Voicelabel does that work for you, and keeps doing it on every upstream release. Run one command, fill in one setup page, and you get **a voice agent platform with your name, logo, colors and domain**, ready for your team or your clients. No fork to maintain, no code to write. It is free and open source, and it sells and hosts nothing.

## Why use it

- **Your brand everywhere:** name, logo, colors, favicon, emails and the web widget.
- **One command, no code:** a setup page asks for your brand and admin account. No YAML, no rebuilds.
- **Always up to date:** every week we check each supported platform for new releases and rebrand them. You upgrade by running the install line again.
- **Your server, your data:** calls, recordings and keys stay on your machine. No calls home to any vendor.
- **Three looks:** Glass, Material and Swiss, each with light and dark mode. Change them any time in Settings.
- **Private by default:** no public sign-up. You add your team in Settings > Team.

## How it works

1. **Run one line** on an Ubuntu server, or in AWS, Azure or Google Cloud's browser terminal.
2. **Open the private setup link** it prints and enter your name, logo, colors and admin account.
3. **Use your platform** at your own address: build voice agents, test calls, add your team.

## Install

Five ways to install. Choose the one that fits you:

| If you... | Use |
|---|---|
| have an AWS, Azure or Google Cloud account and want to be guided | **Option 1**, the easiest |
| already have an Ubuntu server | **Option 2** |
| want one line to paste in your cloud, no menus | **Option 3** (AWS), **4** (Azure) or **5** (Google Cloud) |

Each one ends with a private setup link where you enter your name, logo, colors and admin account. Dograh is installed unless you choose LiveKit.

<details>
<summary><b>Option 1: Guided setup on any cloud</b> (easiest, with menus)</summary>

<img src="docs/media/install-guided.gif" alt="The guided setup in AWS CloudShell: three menu answers, a summary, live steps, then the private setup link" width="760">

1. Open your cloud's browser terminal: [AWS CloudShell](https://console.aws.amazon.com/cloudshell/home), [Azure Cloud Shell](https://shell.azure.com) or [Google Cloud Shell](https://shell.cloud.google.com/?show=terminal).
2. Run:

   ```bash
   pip install voicelabel && python3 -m voicelabel
   ```

3. Answer three questions with the arrow keys (where, which platform, how big) and confirm.
4. Open the setup link it prints when the platform is ready.

Afterwards, only if you need them: `python3 -m voicelabel status` shows the link again, `python3 -m voicelabel delete` removes everything it created. Have pipx? `pipx run voicelabel` does the same in one word less. [voicelabel on PyPI](https://pypi.org/project/voicelabel/)

</details>

<details>
<summary><b>Option 2: Your own Ubuntu server</b> (any VPS or on-premises machine)</summary>

<img src="docs/media/install-server.gif" alt="The installer on an Ubuntu server: checks, configuration, then the private setup link" width="760">

Needs Ubuntu 22.04 or 24.04, at least 4 vCPU and 8 GB RAM, and a public IPv4. Help choosing one: [docs/hosting.md](docs/hosting.md).

1. Sign in to the server over SSH.
2. Run:

   ```bash
   curl -fsSL https://raw.githubusercontent.com/openvoiceagents/voicelabel/main/install.sh | sudo sh
   ```

   For LiveKit instead of Dograh, end the line with `sudo sh -s -- --engine livekit`.
3. Open the setup link it prints, about a minute later.

</details>

<details>
<summary><b>Option 3: AWS</b> (one line in CloudShell)</summary>

<img src="docs/media/install-aws.gif" alt="The AWS line in CloudShell: server, IP and firewall, install, then the private setup link" width="760">

1. Sign in to the AWS console and open CloudShell: the <code>&gt;_</code> icon in the top bar, or [this link](https://console.aws.amazon.com/cloudshell/home).
2. Run:

   ```bash
   curl -fsSL https://raw.githubusercontent.com/openvoiceagents/voicelabel/main/deploy/aws/deploy.sh | sh
   ```

   To choose region or platform, end the line with `sh -s -- --region ap-south-1 --engine livekit`.
3. Open the setup link it prints, about 7 minutes later. No S3 bucket is needed.

</details>

<details>
<summary><b>Option 4: Azure</b> (one line in Cloud Shell, or a button)</summary>

<img src="docs/media/install-azure.gif" alt="The Azure line in Cloud Shell: resource group, server, install, then the private setup link" width="760">

1. Open [Azure Cloud Shell](https://shell.azure.com) and choose Bash.
2. Run:

   ```bash
   curl -fsSL https://raw.githubusercontent.com/openvoiceagents/voicelabel/main/deploy/azure/deploy.sh | sh
   ```

   To choose location or platform, end the line with `sh -s -- --location westeurope --engine livekit`.
3. Open the setup link it prints.

Prefer clicking? Use the **Deploy to Azure** button in [deploy/](deploy/README.md) instead.

</details>

<details>
<summary><b>Option 5: Google Cloud</b> (one line in Cloud Shell)</summary>

<img src="docs/media/install-gcp.gif" alt="The Google Cloud line in Cloud Shell: IP, firewall, server, install, then the private setup link" width="760">

1. Open [Google Cloud Shell](https://shell.cloud.google.com/?show=terminal).
2. Run:

   ```bash
   curl -fsSL https://raw.githubusercontent.com/openvoiceagents/voicelabel/main/deploy/gcp/deploy.sh | sh
   ```

   To choose zone or platform, end the line with `sh -s -- --zone asia-south1-a --engine livekit`.
3. Open the setup link it prints.

Prefer a walkthrough? [Open in Cloud Shell](https://shell.cloud.google.com/cloudshell/editor?cloudshell_git_repo=https%3A%2F%2Fgithub.com%2Fopenvoiceagents%2Fvoicelabel&cloudshell_tutorial=deploy%2Fgcp%2Ftutorial.md&show=terminal) shows these steps beside the terminal.

</details>

**Then, the setup page.** Every option ends here: name, tagline, color and look (with a live preview), your admin account and, if you have one, your domain.

<img src="docs/media/setup-page.gif" alt="The setup page: typing a brand name updates the preview, picking a color and look, creating the admin account" width="760">

Every option and command: [deploy/](deploy/). To upgrade later, run the same line again; your data and branding stay.

## Supported platforms

| Engine | What you get | Status |
|---|---|---|
| [Dograh](engines/dograh/) | Visual voice agent builder, calls, recordings, web widget | Working |
| [LiveKit](engines/livekit/) | Our own console plus an agent program on LiveKit's media server, with phone (SIP) support | Working; first cloud and phone carrier tests in progress |
| More | Any open-source voice AI platform can plug in | [Add one](docs/adding-an-engine.md), or [ask for one](https://github.com/openvoiceagents/voicelabel/issues) |

## FAQ

**How do I remove Dograh branding?** Run the install line above and fill in the setup page. Dograh's name, logos, telemetry and hosted service calls are already gone from the images; your name, logo and colors go in their place. [More](docs/faq.md#how-do-i-remove-dograh-branding-and-white-label-dograh)

**How do I white-label LiveKit?** Add `-s -- --engine livekit` to the install line. You get a branded console on LiveKit's media server, SIP and Agents, with your own provider keys and no LiveKit Cloud. [More](docs/faq.md#how-do-i-white-label-livekit)

**How do I deploy my voice AI platform on AWS?** Open CloudShell in the AWS console, run the AWS line from Install above (or `pip install voicelabel && python3 -m voicelabel`), and open the link it prints about 7 minutes later. No S3 bucket needed. [More](docs/faq.md#how-do-i-deploy-my-voice-ai-platform-on-aws)

**Is it a hosted service?** No. Everything runs on a server you control. Voicelabel hosts nothing and takes no cut.

**How does it compare to Vapi, Retell AI or Bland AI?** Those are hosted and usually charge per minute. This is open source and self-hosted: you own the server, data and brand, and pay your AI providers directly.

**Can my agents take real phone calls?** Yes: Twilio, Telnyx, Plivo, Exotel, Cloudonix or your own PBX with Dograh; any SIP trunk with LiveKit.

**Can I resell it?** Yes. Apache-2.0, and the platforms' licenses allow commercial use; keep the license notices that ship in the images.

**How do I get upstream updates?** Every week a check applies the rebrand to each platform's new release. Run the install line again to upgrade; data and branding stay.

**More questions:** costs, data residency, custom domains, security, team members and troubleshooting are answered in the [full FAQ](docs/faq.md).

## Change the look

Pick Glass (Apple-style), Material (Material 3) or Swiss (International Typographic Style) in the setup page or later in Settings > Branding. Owners can also change corners, spacing, font and colors for light and dark mode, reorder or hide pages, and add custom CSS. To add a look of your own, copy a folder in [core/runtime/next/looks/](core/runtime/next/looks/).

## For contributors

| Path | What |
|---|---|
| `install.sh` | The one-line installer |
| `core/` | Parts every engine shares: codemod, brand layer and looks, guard, setup wizard, installer |
| `engines/<id>/` | Everything specific to one platform |
| `deploy/` | Cloud setups (AWS, Azure, Google Cloud) |
| `docs/` | Hosting and adding an engine |

`npm test` runs the unit tests and security checks. `npm run test:ui` runs the browser tests against a test install. How to contribute, from fork to pull request: [CONTRIBUTING.md](CONTRIBUTING.md). Working with an AI coding agent: read [AGENTS.md](AGENTS.md) first.

## License

Apache-2.0 ([LICENSE](LICENSE), [NOTICE](NOTICE)). The license does not cover the Voicelabel name or logo. Third-party code and icons keep their own licenses: see [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md); every image ships them under `/licenses`. Voicelabel is not affiliated with or endorsed by the projects it supports.
