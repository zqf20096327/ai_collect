**English** · [Italiano](README.it.md)

![GPU Taxi Cloud](brand/gpu-taxi-banner.svg)

[![Version](https://img.shields.io/badge/version-1.2.1%20beta-F5A623?style=flat-square)](https://github.com/thetinyfoundry/gpu-taxi-cloud/releases/latest)
![Windows](https://img.shields.io/badge/Windows-10%20%2F%2011-1A1B1D?style=flat-square)
[![Downloads](https://img.shields.io/github/downloads/thetinyfoundry/gpu-taxi-cloud/total?style=flat-square&label=downloads&color=F5A623)](https://github.com/thetinyfoundry/gpu-taxi-cloud/releases)
[![License](https://img.shields.io/badge/license-MIT%20%2B%20Commons%20Clause-1A1B1D?style=flat-square)](LICENSE)
[![Buy Me a Coffee](https://img.shields.io/badge/Buy%20Me%20a%20Coffee-Support-FFDD00?style=flat-square&logo=buymeacoffee&logoColor=000000)](https://buymeacoffee.com/1berimhy9m)

**Beta.** A Google Colab GPU, delivered to [Unsloth](https://unsloth.ai) on your computer.

You pick a model and a GPU. The app turns the GPU on in **your own Colab account**, loads the model and gives Unsloth one local address that never changes. A meter shows what you are spending, and the GPU turns itself off when you stop using it.

- The GPU you ask for, or none: if it is busy the app keeps trying for about 10 minutes, at no cost, and never falls back to a T4
- No public ports and no third-party tunnels: traffic goes through Colab's own SSH connection
- Works with any OpenAI-compatible app, not only Unsloth

![Choosing the model and the GPU](docs/assets/choose-en.png)

![The meter while the GPU is on](docs/assets/meter-en.png)

Screens from the demo, with example numbers. Unofficial project, not affiliated with Google or Unsloth.

## What you need

- Google Colab with a **positive compute unit balance**, from a paid plan or purchased units. As of 29 December 2026 Google includes [50 a month with AI Plus, 200 with AI Pro, 1,000 or 2,000 with AI Ultra](https://one.google.com/about/google-ai-plans/), but not during the free trial. Colab does not allow this connection on free runtimes
- [Unsloth](https://unsloth.ai) on your computer: recommended, and best installed first. Without it you can use the **Chat in the browser** that is already included
- Windows, macOS or Linux with [uv](https://docs.astral.sh/uv/) and the OpenSSH client. The Windows installer offers to install uv

## Install

**Windows**

1. Download [GPU-Taxi-Cloud-beta.zip](https://github.com/thetinyfoundry/gpu-taxi-cloud/releases/latest/download/GPU-Taxi-Cloud-beta.zip)
2. Right-click the file, **Extract All**, into a folder you will not move. Do not start anything from inside the ZIP
3. Open the extracted folder, then the one inside it, and double-click `install-windows`. If Windows warns that the file comes from the internet press **Run**, or **More info** and **Run anyway**: you can read it first in Notepad
4. If it asks to install uv type **y** and press Enter
5. The app opens by itself. From then on use only the **GPU Taxi Cloud** icon on the desktop

**macOS and Linux**: download the same file, extract it and open a terminal in the folder.

```sh
sh install.sh
```

## First run

Three screens, no files to edit:

1. **Sign in with Google.** Your browser opens and brings you back. The page shows the name Google Auth Library: the app signs in through `google-colab-cli`, Google's own open tool for Colab, and that is the name it carries. **Tick every permission box**, including read and write access to Colab
2. **Prepare Colab.** Google wants a Google Cloud project to attach requests to. The app looks for one that already has the Colab API on, otherwise one click creates it. It is free, and no billing account is linked
3. **Connect Unsloth.** Five steps with the address ready to copy, and the app tells you when the connection works

If your account has never used Google Cloud, Google asks you to accept its terms once: the app opens the page and waits.

## Connect Unsloth

In Unsloth: **Settings**, **Model providers**, search for **llama.cpp**, paste `http://127.0.0.1:8091/v1` into **Base URL**, press **Load available models**, tick **GPU Taxi Cloud**, press **Add provider**.

The full guide, with fixes for common problems, is in [docs/unsloth.md](docs/unsloth.md).

**Other apps**: use the same address, model `GPU Taxi Cloud`, any API key. For Open WebUI in Docker Desktop replace `127.0.0.1` with `host.docker.internal`.

## Settings

- **Turns itself off** after the time you choose without use, and a **spending limit** for each ride
- **Notifications** when the GPU is ready or turns off, as long as the app window is open, even minimized
- **GitHub**: every six hours the app checks for a new version and reads the stars, sending nothing about you. You can turn it off

## Update, move, remove

- **Update**: close the app from the settings, extract the new version into the same folder, replace the files and double-click `install-windows`. Sign-in, settings and past rides stay
- **Move**: move the folder and double-click `install-windows` again
- **Remove, on Windows**: turn the GPU off and double-click `uninstall-windows` in the app folder. It checks that the GPU is off, then deletes the app, its settings, the icon, the Google sign-in and the app's SSH key. Unsloth, your models and any other file you put in the folder stay. Version 1.2.0 does not have it: update first
- **Remove, on macOS and Linux**: turn the GPU off, press **Sign out** and **Close the app**, then delete the folder and the two files `~/.ssh/gpu_taxi_cloud_ed25519` and `~/.ssh/gpu_taxi_cloud_ed25519.pub`
- **What stays outside your computer**: the access in [your Google account](https://myaccount.google.com/connections), under the name Google Auth Library, and the free `GPU Taxi Cloud` project if the app created it. Remove the access only if no other program uses it. uv and its Python also stay, because other programs may use them

## Optional: let an AI agent do it

You do not need one. Next to every error the app has **Copy for an AI agent**, and [docs/agent.md](docs/agent.md) has eight ready prompts: install, sign-in, Unsloth, picking a model, GPU that does not start, connection that drops, slow answers, update.

## No paid plan: the free notebook

[**Open the notebook in Colab**](https://colab.research.google.com/github/thetinyfoundry/gpu-taxi-cloud/blob/main/notebook/gpu-taxi-free.ipynb), sign in and press **Runtime**, **Run all**. It tries a model on Colab's free T4, with the chat **inside the notebook**. It does not connect to Unsloth or other programs. The file is [here](notebook/gpu-taxi-free.ipynb). Google may have no GPU available and can close the session at any time.

## GPUs

| GPU | Memory | Units per hour |
| --- | --- | --- |
| T4 high-RAM | 16 GB | 2.17 |
| L4 | 24 GB | 2.73 |
| A100 | 40 GB | 9.59 |
| A100 high-memory | 80 GB | about 12, not measured |
| G4 | 96 GB | about 13, not measured |

Rates observed in December 2026. The app replaces them with the real ones it reads from your account. Availability depends on your plan and on the moment: Google has at times reserved the G4 for higher plans.

One measured example: Qwen4 35B-A3B UD-Q2_K_XL on an L4 uses about 15.5 GB and generates about 62 tokens per second.

## Models

The list has open presets from 8B to 70B, plus every complete GGUF already downloaded with Unsloth, Hugging Face or LM Studio, and any folder you add. You can also search all of Hugging Face from the app, by name or by link, and see how much memory each version needs before turning anything on. Models are downloaded by the Colab VM, not by your computer. Each model keeps its own license.

## Costs and limits

- The GPU spends units from the moment it is allocated until it is turned off, including downloads
- Idle shutdown works while the app is running. If you turn your computer off, turn the GPU off first
- If a start fails and leaves a GPU on, the app turns it off after 10 minutes
- If Google does not confirm a shutdown, the app says so and tries again by itself until it does. After a request it also checks for half an hour that no GPU arrives late
- The spending limit counts from the moment the GPU is allocated, downloads included
- With the automatic shutdown set to never and no spending limit, nothing turns the GPU off for you
- If the PC goes to sleep the GPU stays on and keeps billing: on wake the app turns it off, if the time you chose has passed
- Colab accepts one connection at a time: with the app on two computers, the second waits and connects when the first one disconnects
- Use it for your own interactive work. Do not expose the address to others: Colab forbids web services unrelated to interactive use. Read the [Colab FAQ](https://research.google.com/colaboratory/faq.html)
- It relies on a `v1beta` Google API, which may change
- Developed and used on Windows. macOS and Linux are supported by the code but not tested yet. Google's `google-colab-cli`, used here for sign-in, does not officially support Windows

## Why not a notebook

In the browser, Colab can replace the GPU you selected with a T4 when it is busy, and the page must stay open. The API used here never replaces it, and your apps keep one stable local address.

## Security

- Dashboard and API listen on `127.0.0.1` only. The dashboard accepts only its own page, the address for chats also accepts apps running on this computer. Websites are rejected by both
- The app makes its own SSH key, `~/.ssh/gpu_taxi_cloud_ed25519`, and does not use your personal ones, nor your SSH settings
- Browser cookies and API keys sent by chat apps stop on your computer: they are never forwarded to Colab
- llama.cpp is downloaded from its official release and verified with SHA-256
- The app asks Google for four permissions: your email, Google Cloud, Colab and sign-in. Google Cloud is needed to create the project and turn the Colab API on
- **The Google Cloud permission is broad**: it covers every Google Cloud project of that account, not only the one used here. The app uses it only to list your projects, create one and turn the Colab API on. If your account holds important Google Cloud projects, use another one
- The sign-in token stays in the system keyring and is never logged. **Sign out** in the settings removes it from this computer. Settings and history stay in `data/`, ignored by git

## Command line

```sh
uv run taxi.py status   # balance and active runtimes
uv run taxi.py stop     # turn off the GPU and verify
```

## Development

```sh
uv run tests/test_app.py         # sessions, proxy, shutdown: no account, no compute units
uv run tests/test_first_run.py   # sign-in and project setup
uv run tests/fake_colab.py       # full app on http://127.0.0.1:28099 with a fake GPU
uv run tests/fake_colab.py first # the same, from the first screen
```

## Support

GPU Taxi Cloud is free. If you find it useful, leave a star or [buy me a coffee](https://buymeacoffee.com/1berimhy9m). Something does not work? [Open an issue](https://github.com/thetinyfoundry/gpu-taxi-cloud/issues), after checking that the text holds no personal data.

## License

The code is public. You can use it for free, also at work, change it and share it. **You cannot sell it**, alone or inside a paid service, without written permission. Name and logo are reserved. The text that counts is in [LICENSE](LICENSE): MIT with the Commons Clause.
