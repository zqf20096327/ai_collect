<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/img/banner-dark.svg">
  <img src="docs/img/banner-light.svg" alt="An old Echo Dot with a blue light ring. Your old Echo Dot 2, now with Gemini and Claude." width="100%">
</picture>

# Echo Dot 2 AI Assistant

Turn an old **Echo Dot 2nd gen (RS03QR)** into an **Alexa replacement**: a **Home Assistant** voice assistant that answers with **Gemini** or **Claude**, set up from **Windows 11**.

[![Licence: MIT](https://img.shields.io/badge/licence-MIT-blue)](LICENSE)
[![For Windows 11](https://img.shields.io/badge/for-Windows%2011-0078d4)](#what-you-need)
[![Device: Echo Dot 2 (RS03QR)](https://img.shields.io/badge/device-Echo%20Dot%202%20%28RS03QR%29-1f6feb)](#check-the-model-number)
[![Status: beta](https://img.shields.io/badge/status-beta-orange)](#what-is-tested)

<!--
DEMO: a short video or GIF goes here, in place of this comment.
How to add it: edit this file on github.com, drag the MP4 or GIF onto this spot, and save.
-->

- **Out of the drawer.** An Echo that you no longer use becomes useful again.
- **No soldering.** You need a micro-USB data cable and a Windows 11 PC.
- **Free to start.** Gemini has a free tier, with limits. Claude is optional and costs money.
- **Help when it is silent.** `doctor.ps1` looks at your setup and says in plain words what is wrong and how to fix it.

> [!CAUTION]
> **This can break your Echo for good ("brick" it).** The unlock changes its start-up software, erases everything on it and ends any warranty. Use only an Echo that you can afford to lose, at your own risk. See [Risks](#risks).

> [!NOTE]
> **Tested on a real Echo Dot 2:** the author took this whole path by hand on Windows 11, from unlock to spoken answers. `setup.ps1` is new and automates most of these steps. The unlock you always do yourself. So far it has run only as a dry run and against a mocked Home Assistant, so [reports are welcome](#what-is-tested).

**Start here:** [The short version](#the-short-version) | [Risks](#risks) | [What you need](#what-you-need) | [Run setup.ps1](#run-setupps1) | [Common problems](#common-problems)

<details>
<summary><b>All chapters</b></summary>

1. [The short version](#the-short-version)
2. [What you get and how it works](#what-you-get-and-how-it-works)
3. [Who made which part](#who-made-which-part)
4. [Risks](#risks)
5. [What you need](#what-you-need)
6. [Check the model number](#check-the-model-number)
7. [Take the Echo offline](#take-the-echo-offline)
8. [Unlock and root](#unlock-and-root)
9. [Install the Echo software](#install-the-echo-software)
10. [Home Assistant in Docker](#home-assistant-in-docker)
11. [Get your keys](#get-your-keys)
12. [Run setup.ps1](#run-setupps1)
13. [Web search for Claude](#web-search-for-claude)
14. [Test it with your voice](#test-it-with-your-voice)
15. [What the ring colours mean](#what-the-ring-colours-mean)
16. [Everyday use](#everyday-use)
17. [Costs and free limits](#costs-and-free-limits)
18. [Privacy](#privacy)
19. [Common problems](#common-problems)
20. [Updating](#updating)
21. [Going back](#going-back)
22. [Questions and answers](#questions-and-answers)
23. [What is tested](#what-is-tested)
24. [Credits and licence](#credits-and-licence)

</details>

If this helps you bring your old Echo back to life, please give this repo a star. It helps other people find it.

This project is not affiliated with Amazon, Google, Anthropic or Home Assistant.

## The short version

1. Turn the Echo over. Go on only if it says **RS03QR**.
2. Hold the button with the dot for 20 to 25 seconds, so that the Echo forgets your Wi-Fi.
3. Get a free Gemini key from Google AI Studio. A Claude key is optional and costs money.
4. Download this project. Open PowerShell in its folder and look at what will happen:
   ```powershell
   powershell -ExecutionPolicy Bypass -File .\setup.ps1 -DryRun
   ```
5. Start the real setup and follow what it says:
   ```powershell
   powershell -ExecutionPolicy Bypass -File .\setup.ps1
   ```
6. Say "Alexa", wait for the blue ring, and ask something.
7. Something is wrong? Run the doctor. It only looks, it changes nothing:
   ```powershell
   powershell -ExecutionPolicy Bypass -File .\doctor.ps1
   ```

`setup.ps1` leads you through chapters 6 to 13 in this order. You can stop it with Ctrl+C at any time. The next run goes on where you stopped.

## What you get and how it works

You say "Alexa" and ask a question. The Echo answers aloud, but Amazon's Alexa service is no longer part of it.

```mermaid
flowchart LR
    you(["You"])
    echo["<b>Echo Dot 2</b><br>hears the wake word<br>by itself"]
    ha["<b>Home Assistant</b><br>on your Windows PC,<br>in Docker"]
    stt["<b>Google Gemini</b><br>voice to text"]
    ai["<b>Claude or Gemini</b><br>answers the question"]
    tts["<b>Google Translate</b><br>text to voice"]

    you <-->|"question and<br>spoken answer"| echo
    echo <-->|"your Wi-Fi"| ha
    ha <-->|"1. your voice"| stt
    ha <-->|"2. your question"| ai
    ha <-->|"3. the answer"| tts
```

Home Assistant handles simple things itself, such as the time, timers and your lights. Then step 2 is not needed.

The words you will meet:

| Word | What it means |
|---|---|
| **Home Assistant** | A free program that controls smart homes. Here it is the centre: it connects the Echo with the AI services. |
| **Docker Desktop** | A Windows program that runs other programs in closed boxes. Home Assistant runs in one of them. |
| **Container** | One such box. |
| **Volume** | The place where Docker keeps the data of a container. It stays when the container is replaced. |
| **Wake word** | The word that makes the Echo listen, here "Alexa". |
| **Assistant** (or **pipeline**) | The chain in Home Assistant: voice to text, answer, text to voice. |
| **Speech-to-text, text-to-speech** | Turning your voice into text, and an answer into a voice. |
| **API key** | A long password that lets a program use a service in your name. |
| **Access token** | The same idea for your own Home Assistant. |
| **Unlock** | Lets the Echo start software that is not from Amazon. |
| **Root** | Full control over the software on the Echo. |
| **adb** | A tool from Google that talks to Android devices over USB. The Echo runs a kind of Android. |
| **Git Bash** | A command window that comes with Git for Windows. The setup of the Echo software runs in it. |
| **LAN IP address** | The number that your router gives to a device in your home, for example your PC. |
| **ESPHome** | The part of Home Assistant that the new Echo software connects to. |

## Who made which part

This project is the guide and the glue. The hard work was done by others:

| Part | Made by | Licence |
|---|---|---|
| The software that runs on the Echo, and its setup: [echo-dot-assist](https://github.com/Gamer92000/echo-dot-assist) | Julian Imhof and contributors | MIT |
| The unlock tool: [firebreak](https://github.com/bboe/firebreak) | bboe | BSD-2-Clause |
| The unlock method for this Echo: [XDA thread](https://xdaforums.com/t/unlock-root-twrp-unbrick-amazon-echo-dot-2nd-gen-2016-biscuit.4761416/) | [R0rt1z2](https://github.com/R0rt1z2) | see the thread |
| [Home Assistant](https://www.home-assistant.io/) | the Home Assistant community | Apache-2.0 |
| `setup.ps1`, `doctor.ps1` and this guide | this project | MIT |

Nothing from echo-dot-assist, firebreak or Amazon is copied into this repo. The scripts download or open the other projects from their own pages.

## Risks

- **The Echo can break for good.** See the warning at the top.
- **Everything on the Echo is erased**, and Alexa is gone from it.
- **Newer Amazon software can make the unlock impossible.** Keep the Echo offline until it is unlocked.
- **The Echo software comes with its own warning.** Its author says that it was written with an AI, was not checked by independent experts, and comes without warranty or support.
- **Home Assistant does not support Docker Desktop.** Its [install page](https://www.home-assistant.io/installation/linux) says "Docker Desktop will not work; you must use Docker Engine." It worked for us with port mapping, but do not expect official help. The supported way on Windows is Home Assistant in a [virtual machine](https://www.home-assistant.io/installation/windows/). These scripts do not cover that.
- **AI answers can be wrong**, and paid services can cost more than you expect. Set a spending limit.

## What you need

- An **Echo Dot 2nd generation, RS03QR**, with its power adapter.
- A **micro-USB cable that carries data**. Many cheap cables only charge. A cable that has ever copied photos from a phone is a data cable.
- A **Windows 11 PC** with an Intel or AMD chip. It has to stay on, because Home Assistant runs on it.
- **Wi-Fi with a WPA2 password**, the usual kind at home. The PC and the Echo must be in the same network.
- A **Google account** for the Gemini key.
- Optional: an **Anthropic account** with credit for Claude.
- About **two hours**. This is an estimate. The setup of the Echo software alone says about an hour.

These free programs are needed. `setup.ps1` checks them and offers to install what is missing:

| Program | Command to install it by hand |
|---|---|
| Docker Desktop | `winget install --id Docker.DockerDesktop -e --source winget` |
| Git for Windows | `winget install --id Git.Git -e --source winget` |
| Python | `winget install --id Python.Python.3.13 -e --source winget` |
| adb | `winget install --id Google.PlatformTools -e --source winget` |
| uv (starts firebreak) | `winget install --id astral-sh.uv -e --source winget` |

Docker Desktop is free for personal use, education and small companies ([Docker's terms](https://docs.docker.com/subscription/desktop-license/)).

**Two kinds of PC can fail at the unlock:**

- **Windows 11 25H2 or later.** firebreak's docs say that UsbDk, a USB driver it installs, is reported broken there. To see your version, press the Windows key and type `winver`.
- **Windows on ARM.** firebreak's docs say that the drivers exist only for x86 and x64.

For the unlock alone you can use another PC. Everything after it runs on your own PC.

**To download this project**, click the green **Code** button on this page, then **Download ZIP**, and unpack it. Then open the folder, right-click an empty place in it and choose **Open in Terminal**.

## Check the model number

Turn the Echo over and read the small print on the underside.

- It says **RS03QR**: this is the right model. Its internal name is `biscuit`.
- It says anything else: **stop**. Other Echos look almost the same but need other steps. The list in [echo-dot-assist](https://github.com/Gamer92000/echo-dot-assist#supported-echos) shows which ones it supports.

`setup.ps1` asks you to type the number and stops if it is another one.

## Take the Echo offline

Amazon updates an Echo while it is online, and a new version can close the gap that the unlock uses.

Deleting the Wi-Fi in the Alexa app did **not** take our Echo offline. A factory reset did:

1. Plug the Echo into power.
2. Hold the **action button** (the one with the dot) for about **20 to 25 seconds**.
3. The Echo restarts as if it were new. **Do not set it up again in the Alexa app.**

This is for an Echo with Amazon's software. With the new software the same button works in another way. See [Going back](#going-back).

## Unlock and root

This step is **done by you**. The scripts here do not run it, on purpose: it is the dangerous part, and the maker of the unlock method asks that it is never run from an installer.

1. Read all of [firebreak's README](https://github.com/bboe/firebreak#readme).
2. Do its one-time setup for Windows. It installs the USB drivers.
3. Connect the Echo to the PC with the data cable. Use a USB port on the PC itself, not a hub.
4. Right-click **Start** and open **Terminal (Admin)** or **PowerShell (Admin)**. firebreak was tested on Windows only from an administrator window.
5. Run:
   ```powershell
   uvx --managed-python firebreak@latest unlock
   ```
6. Follow what it says until it reports success. If it stops half way, run the same command again. It goes on where it stopped.

firebreak shows what to press. According to its docs, a **green ring** means that the Echo is ready for the unlock. If the ring stays solid blue, the usual reasons are a bad cable, a bad port or missing drivers.

If you get stuck, ask in the [XDA thread](https://xdaforums.com/t/unlock-root-twrp-unbrick-amazon-echo-dot-2nd-gen-2016-biscuit.4761416/) or in the firebreak project.

> **The way the author took:** firebreak first, then echo-dot-assist. It worked on a real Echo Dot 2. firebreak leaves its own version of Amazon's system on the Echo. echo-dot-assist expects another version and installs that one itself. Its own guide describes the unlock by the XDA thread, not by firebreak, so read both before you start.

## Install the Echo software

`setup.ps1` downloads [echo-dot-assist](https://github.com/Gamer92000/echo-dot-assist) to the folder `echo-dot-assist` in your user folder, and opens its own setup in Git Bash. By hand, in Git Bash:

```sh
git clone https://github.com/Gamer92000/echo-dot-assist.git
cd echo-dot-assist
scripts/setup.sh biscuit
```

Leave the Echo on USB until it is finished. This is what it asks:

| It asks for | What you do |
|---|---|
| `Type yes to start` | Type `yes`. |
| A firmware file | Open the link that it shows and save the file in **Downloads**. Do not rename it. This is Amazon's file, so it is not in this repo. |
| boot-root | Only if it finds no root. You install it by hand, as the XDA thread says. |
| Wi-Fi name | Type it **exactly as it is listed**. Capital letters count. |
| Wi-Fi password | Type it. You see nothing while you type. That is on purpose. |
| `Settings to start with` | Press Enter. |
| `Fixed address` | Press Enter. |

At the end it says that the Echo is running, and shows its **IP address**. Write it down. Now you can take the Echo off USB and use its power adapter.

**Keep one file safe:** `echo-dot-assist\secrets\update.key` in your user folder. The Echo trusts updates that are signed with it. Never share it.

More detail is in the project's own [Windows guide](https://github.com/Gamer92000/echo-dot-assist/blob/main/docs/WINDOWS.md).

## Home Assistant in Docker

`setup.ps1` looks for a Home Assistant container. **If you have one, it is used as it is and not changed.** If you have none, the script runs this command, which you can also run by hand:

```powershell
docker run -d --name homeassistant --restart unless-stopped --stop-timeout 60 -p 8123:8123 -v homeassistant_config:/config ghcr.io/home-assistant/home-assistant:stable
```

- `-p 8123:8123` opens Home Assistant's door, port 8123, on your PC.
- `-v homeassistant_config:/config` keeps your settings in a volume.
- `--restart unless-stopped` starts it again after a restart of the PC, as soon as Docker runs.

**Do not use `--network=host`**, even though many guides show it. With Docker Desktop for Windows it left `localhost:8123` unreachable for us.

Open <http://localhost:8123> and create your account. The first start takes a few minutes.

The script then finds the LAN IP address of your PC, tests whether Home Assistant answers there, and looks at the Windows firewall. If a rule is missing, it asks you first and adds one **for private networks only**. If another firewall is active, for example one from an antivirus program, the script says so. It cannot change that one.

**The best test:** open `http://YOUR-PC-IP:8123` on your phone in the same Wi-Fi. If you see Home Assistant, the Echo can reach it too.

## Get your keys

The keys are your own. You make them in your own account, and you pay for what is used with them. Do not share them or put them in a file.

### Gemini key (needed, free to start)

Gemini turns your voice into text. Without a Claude key it also gives the answers.

1. Open [Google AI Studio](https://aistudio.google.com/app/apikey) and sign in.
2. Click **Create API key** and copy the key.

Good to know:

- **A Gemini app subscription does not include an API key.** They are two different things.
- **Free or paid depends on the project, not on the key.** Each key belongs to a Google Cloud project. If that project has no billing, the key is free and has limits. If it has billing, you pay.
- **"Failed to create project"?** Use a project that you already have and that has no billing: in AI Studio open **Dashboard > Projects > Import projects**, choose it and click **Import**. Then create the key in that project.
- A new key can need up to a minute before it works.
- Google's [terms](https://aistudio.google.com/docs/terms) say that you must be 18 or older. They also describe the API as made for professional or business purposes. Read them.

### Claude key (optional, costs money)

With a Claude key, Claude gives the answers. Gemini still turns your voice into text.

1. Open the [Claude Console](https://platform.claude.com/keys/api-keys) and sign in.
2. Click **Create key**. Choose your name for **Linked account** and a workspace for **Scope**.
3. Copy the key. It is shown only once.
4. Add credit to your account. The Claude API has no free tier.
5. Set a [monthly spending limit](https://platform.claude.com/spending/spend-limits).

## Run setup.ps1

Open PowerShell in the folder of this project. First the dry run. It looks at your PC, shows every step, changes nothing and asks nothing:

```powershell
powershell -ExecutionPolicy Bypass -File .\setup.ps1 -DryRun
```

Then the real one:

```powershell
powershell -ExecutionPolicy Bypass -File .\setup.ps1
```

It has six steps:

1. **Tools:** checks the programs and offers to install missing ones.
2. **Unlock:** shows the warnings and what to do. You do the unlock yourself.
3. **Echo software:** opens the setup of echo-dot-assist.
4. **Home Assistant:** finds or starts it.
5. **Network:** finds the address of your PC and checks the firewall.
6. **Voice assistant:** connects everything in Home Assistant.

For step 6 it needs an **access token**:

1. Open <http://localhost:8123/profile/security>.
2. Under **Long-lived access tokens** click **Create token**. Give it a name and copy it.
3. Paste it into the PowerShell window. You do not see it. That is on purpose.

**The token and your keys are never written to a file or shown.** They stay in memory until the script ends. The keys go to your own Home Assistant, which stores them, because it needs them. The token is valid for 10 years, so delete it on the same page when you are finished.

With the token, the script does this in Home Assistant:

- sets the **Local network** address to `http://YOUR-PC-IP:8123`. This is the most important setting. Without it the Echo thinks but never speaks.
- adds Google Gemini, and Anthropic if you have a key.
- creates the assistant **Echo Dot AI**: Gemini for speech-to-text, Claude or Gemini for answers, Google Translate for the voice, and simple commands handled locally. It becomes your preferred assistant. Your other assistants are not changed.
- adds the Echo by its IP address, port 26053.
- reloads the Echo's entry once if it stays unavailable.

Useful options:

| Option | What it does |
|---|---|
| `-Language hi-IN` | Sets the language, for example `en-IN`, `hi-IN` or `en-US`. |
| `-EchoIp ECHO-IP` | Gives the address of the Echo, so that you are not asked. |
| `-StartAt assist` | Starts at one step: `tools`, `unlock`, `install`, `docker`, `network` or `assist`. |
| `-Restart` | Forgets the progress, for example for a second Echo. |
| `-UpstreamPath FOLDER` | Uses another folder for echo-dot-assist. |

## Web search for Claude

Without this, Claude knows no news. It also does not know today's date by itself. You turn it on by hand, because a script could overwrite settings that you made there.

1. In Home Assistant open **Settings > Devices & services > Anthropic**.
2. Next to **Claude conversation** click the cogwheel.
3. In **Instructions**, add this line at the end, exactly as it is:
   ```text
   Today's date is {{ now().strftime('%d %B %Y') }}. Use web search for news, weather and anything recent.
   ```
   The part in the double brackets is a template. Home Assistant puts the real date there each time.
4. Turn **off** **Recommended model settings**. Click **Submit**. A second page opens.
5. Turn **on** **Enable web search** and **Enable web fetch**. Click **Submit**.

Web search costs extra. See [Costs and free limits](#costs-and-free-limits).

**With Gemini only:** Home Assistant cannot use Google Search and control your devices with the same agent. Its [Gemini page](https://www.home-assistant.io/integrations/google_generative_ai_conversation/) describes a way around this with a second agent. We have not tested it.

## Test it with your voice

Try these in this order. Say "Alexa" and wait for the blue ring each time.

| Say | What it tests |
|---|---|
| "Alexa, what time is it?" | The Echo, speech-to-text and the voice. Home Assistant should answer this without the AI. |
| "Alexa, why is the sky blue?" | The AI. |
| "Alexa, what is in the news today?" | Web search, if you turned it on. |

You can also test without the Echo: in Home Assistant open **Settings > Voice assistants**, open the three dots next to **Echo Dot AI** and choose **Start conversation**. If typing works there but the Echo stays silent, the AI is fine and the problem is on the way to the Echo.

## What the ring colours mean

| Ring | Meaning |
|---|---|
| Blue with a cyan part | It is listening. The cyan part points at you. |
| Blue and cyan, spinning | It is thinking. |
| Cyan | It is speaking. |
| Red, all the time | The microphones are off. Press the microphone button. |
| Red, just after the wake word | We saw this when the assistant had no speech-to-text and no text-to-speech. |
| Orange, spinning | It is not connected to Home Assistant yet. We also saw this when the Echo had dropped off the Wi-Fi. |
| Purple | Do not disturb is on. |
| Blue, running around | Phones can connect over Bluetooth. |
| Dark | Normal when nobody is talking to it, and during the start. |
| White | Before the setup is finished: the Echo is in TWRP, a small repair system. |

These colours come from the docs of echo-dot-assist, except the two rows that say "we saw".

## Everyday use

- **Keep the PC on, with Docker Desktop running.** If the PC sleeps, the Echo cannot answer. In Windows: **Settings > System > Power & battery**, and set sleep to **Never** when plugged in.
- **Let Docker start by itself:** in Docker Desktop open **Settings > General** and turn on the option to start when you sign in to your computer.
- **Reserve the address of your PC in the router.** The function is often called "DHCP reservation". If the address changes, the Echo goes silent. The same helps for the Echo.
- **Control your home:** add your lights and other devices to Home Assistant, then choose in **Settings > Voice assistants** which ones the assistant may use.
- **Settings of the Echo:** open `http://ECHO-IP:28931/` and press the action button on the Echo to let your browser in. There you find other wake words, volume and light settings.
- **Change the language:** run `setup.ps1 -StartAt assist` with another `-Language`.
- **Make backups** in Home Assistant under **Settings > System > Backups**.

## Costs and free limits

Checked on **30 December 2026**. Prices change, so look at the official pages. All prices are in US dollars, and "1M tokens" means one million pieces of words.

| Service | Price | Official page |
|---|---|---|
| Home Assistant, echo-dot-assist, firebreak, this project | Free | |
| Google Translate voice | No key and no bill. It uses an unofficial Google service, so it could stop working. | [Home Assistant](https://www.home-assistant.io/integrations/google_translate/) |
| Gemini 3.1 Flash-Lite, project **without** billing | Free, with limits | [Prices](https://aistudio.google.com/docs/pricing) |
| Gemini 3.1 Flash-Lite, project **with** billing | $0.25 for 1M tokens of text in, $0.50 for audio in, $1.50 out | [Prices](https://aistudio.google.com/docs/pricing) |
| Claude Haiku 5.5 | $0.10 for 1M tokens in, $0.50 out, for requests of up to 100,000 tokens. No free tier. | [Prices](https://platform.claude.com/docs/en/about-claude/pricing) |
| Claude web search | $10 for 1,000 searches, plus the tokens of the results | [Prices](https://platform.claude.com/docs/en/about-claude/pricing) |
| Claude web fetch | Only the tokens | [Prices](https://platform.claude.com/docs/en/about-claude/pricing) |

Gemini 3.1 Flash-Lite and Claude Haiku 5.5 are the models that Home Assistant 2026.12.4 uses with its recommended settings. Another model has another price.

**The free Gemini limits:** Google does not publish the numbers for this model. You see your own in [AI Studio](https://aistudio.google.com/rate-limit). On one free project we saw **15 requests a minute and 500 a day** for Gemini 3.1 Flash-Lite on 30 December 2026. Yours can differ. A spoken question uses about two requests when Gemini also gives the answer: one to understand you and one to answer. The limits count for the whole project, not for each key. The limit per day starts again at midnight Pacific time. When you reach a limit, the Echo cannot understand you until it resets.

## Privacy

- **The wake word is recognised on the Echo.** Your voice leaves it only after "Alexa".
- **Amazon:** the new software blocks the way to Amazon's servers, according to its docs. We did not check this ourselves.
- **Google gets** the sound of what you say after the wake word, to turn it into text. It also gets the text of every answer, to turn it into a voice. If Gemini answers, it also gets the question.
- **Anthropic gets**, if you use Claude, your question as text, the earlier part of the conversation and your instructions.
- **The AI that answers also gets** the names and states of the devices that you let the assistant use. Commands that Home Assistant handles itself do not go to the AI for answers.
- **Free Gemini:** Google [says](https://aistudio.google.com/docs/terms) that it uses the content to improve its products and that people may read it. It writes: "Do not submit sensitive, confidential, or personal information to the Unpaid Services." With billing it does not use your content for that. Other rules apply in the European Economic Area, Switzerland and the United Kingdom.
- **Anthropic** [says](https://privacy.claude.com/en/articles/7996868-is-my-data-used-for-model-training) that by default it does not train on API content, and that it [deletes it within 30 days](https://privacy.claude.com/en/articles/7996866-how-long-do-you-store-my-organization-s-data), with some exceptions.
- **This project** collects nothing. The scripts keep one small file, `.state\progress.json`, with the finished steps and your language.

Tell the people in your home and your guests that the Echo works this way.

## Common problems

Run the doctor first. It only reads. For each problem it says in one line what is wrong and how to fix it:

```powershell
powershell -ExecutionPolicy Bypass -File .\doctor.ps1 -EchoIp ECHO-IP
```

| What you see | Most likely reason |
|---|---|
| It thinks, but never speaks | [The Local network address is not set](docs/TROUBLESHOOTING.md#echo-thinks-but-never-speaks) |
| Red ring after "Alexa" | [The assistant has no speech engines](docs/TROUBLESHOOTING.md#echo-dot-shows-a-red-ring-right-after-alexa) |
| Orange spinning ring | [The Echo dropped off the Wi-Fi](docs/TROUBLESHOOTING.md#echo-dot-spinning-orange-ring-in-home-assistant) |
| "Unavailable" although it is on the Wi-Fi | [Reload the ESPHome entry](docs/TROUBLESHOOTING.md#echo-dot-unavailable-in-home-assistant-although-it-is-on-the-wi-fi) |
| localhost:8123 does not open | [Host networking](docs/TROUBLESHOOTING.md#home-assistant-in-docker-desktop-localhost8123-not-reachable) |
| Claude knows no news | [Web search is off](docs/TROUBLESHOOTING.md#claude-in-home-assistant-knows-no-current-news) |

All problems, with cause and fix: [docs/TROUBLESHOOTING.md](docs/TROUBLESHOOTING.md).

## Updating

**The Echo.** Open its settings page, `http://ECHO-IP:28931/`. Under **System > This Echo > Online updates** choose **Release**. New versions then appear in Home Assistant, and you install them there. According to its docs, the Echo goes back to the last working version if a new one does not start.

**Home Assistant.** Make a backup first. These commands fit a container that `setup.ps1` made. Your settings are in the volume and stay:

```powershell
docker pull ghcr.io/home-assistant/home-assistant:stable
docker stop homeassistant
docker rm homeassistant
docker run -d --name homeassistant --restart unless-stopped --stop-timeout 60 -p 8123:8123 -v homeassistant_config:/config ghcr.io/home-assistant/home-assistant:stable
```

If you made your container in another way, use your own command with your own volume or folder. Otherwise Home Assistant starts empty.

**This project.** Download it again. Your progress is in the folder `.state`.

## Going back

We have not tested any of these ways ourselves. They come from the docs of the two projects.

| What you want | How |
|---|---|
| Remove only the voice assistant | In Home Assistant, choose another preferred assistant in **Settings > Voice assistants**, then delete **Echo Dot AI**. |
| Start over, but keep the new software on the Echo | Hold the action button for **10 seconds**. The Echo forgets the Wi-Fi and Home Assistant. **Do not hold it for more than 20 seconds.** At 21 seconds Amazon's own reset can start. |
| Remove the new software | In Git Bash, in the folder `echo-dot-assist`: `scripts/install-system.sh --uninstall` |
| Go back to Amazon's software | In an administrator PowerShell: `uvx --managed-python firebreak@latest stock`. It erases the Echo. |
| Remove Home Assistant | `docker stop homeassistant`, then `docker rm homeassistant`. Your settings stay in the volume `homeassistant_config`. Deleting that volume deletes them for good. |
| Remove the firewall rule | Open **Windows Defender Firewall with Advanced Security > Inbound Rules** and delete **Home Assistant 8123 (private networks)**. |

If you go back to Alexa, Amazon updates the Echo. After that you may not be able to unlock it again.

Also delete your access token in Home Assistant, and your keys in Google AI Studio and the Claude Console.

## Questions and answers

**Does it work with an Echo Dot 3, 4 or 5?**
Not with this guide. Look at [echo-dot-assist](https://github.com/Gamer92000/echo-dot-assist#supported-echos) for other models.

**Do I need to open the Echo?**
Normally not. firebreak says to open it only if a command tells you to.

**Can I still use Alexa skills, or Amazon Music through Alexa?**
No. Alexa is gone from this Echo.

**Do I have to pay?**
No. Gemini alone can run in the free tier, with limits. Claude costs money.

**Can I use my Gemini app or Claude app subscription?**
A Gemini app subscription does not include an API key. For Claude you need API credit.

**Can I choose another wake word?**
Yes, on the Echo's settings page. The docs of echo-dot-assist list them.

**Does it work when the internet is down?**
Not by voice, because speech-to-text and the voice come from Google.

**Can I turn the PC off at night?**
Yes, but the Echo cannot answer until the PC and Docker run again.

**Can I use Home Assistant on another computer?**
The scripts are made for Home Assistant on this PC. You can do the settings by hand. The list in [Run setup.ps1](#run-setupps1) shows what to set.

**Can I add a second Echo Dot 2?**
Run `setup.ps1 -Restart` and answer "no" when it asks whether the first Echo is the one you are setting up. We have not tested this.

**Why does the script not unlock the Echo for me?**
Because it can break the Echo, and because the maker of the unlock method asks that it is always done by hand.

## What is tested

| Part | State on 30 December 2026 |
|---|---|
| The whole path by hand: factory reset, unlock with firebreak, echo-dot-assist, Home Assistant in Docker, Gemini, Claude with web search | **Works.** The author did it on a real Echo Dot 2 (RS03QR) from Windows 11, and it answers by voice |
| The fixes in [docs/TROUBLESHOOTING.md](docs/TROUBLESHOOTING.md) that say "we saw" | Found on that same Echo Dot 2 |
| `setup.ps1`: the Home Assistant steps | Only with a mocked (pretend) Home Assistant that follows the source code of version 2026.12.4 |
| `setup.ps1`: tools, network and firewall | Dry run on one Windows 11 PC, and tests with made-up data |
| `setup.ps1`: installing programs, starting a new container, adding a firewall rule | **Not run for real** |
| `doctor.ps1` | The checks of the PC on one Windows 11 PC. The checks inside Home Assistant only with the pretend one |
| `setup.ps1` from start to end with a real Echo | **Not run yet** |
| The ways back in [Going back](#going-back) | **Not tested** |

To run the tests yourself. They do not touch your Echo or your Home Assistant:

```powershell
powershell -ExecutionPolicy Bypass -File .\tests\run-tests.ps1
```

If you try it, please [open an issue](https://github.com/webneco/echo-dot-2-ai-assistant/issues/new/choose) and tell how it went, good or bad. Leave out your keys, tokens, addresses and Wi-Fi name.

Do you want to help? See [CONTRIBUTING.md](CONTRIBUTING.md). What changed in each version is in [CHANGELOG.md](CHANGELOG.md).

## Credits and licence

This project was written by **Aditya Vikram Singh** and is free to use under the [MIT licence](LICENSE).

It would not exist without:

- [echo-dot-assist](https://github.com/Gamer92000/echo-dot-assist) by Julian Imhof and contributors, MIT licence.
- [firebreak](https://github.com/bboe/firebreak) by bboe, BSD-2-Clause licence.
- [R0rt1z2](https://github.com/R0rt1z2), whose work on the unlock made all of this possible.
- [Home Assistant](https://www.home-assistant.io/) and its community.

These projects keep their own copyright and licences. No code of theirs and no Amazon software is in this repo.

Not affiliated with, or supported by, Amazon, Google, Anthropic or Home Assistant. Echo, Alexa, Gemini, Claude and the other names belong to their owners.

If this helped you bring your old Echo back to life, please give this repo a star. It helps other people find it. Please also star the two projects it builds on: [echo-dot-assist](https://github.com/Gamer92000/echo-dot-assist) and [firebreak](https://github.com/bboe/firebreak).
