# Loona Robot: a private, customizable brain for KEYi Tech's Loona

**Keep the robot pet your family loves. Decide for yourself what she says, what she does and what leaves your home.**

`loona-robot` is unofficial software for the [Loona robot by KEYi Tech](https://keyirobot.com/products/loona). It runs on the
robot in place of the factory app and gives you a web app on your own Wi-Fi, new songs, games and faces, a map of your home,
and an offline mode with no cloud at all. No KEYi account is needed for daily use, and you can go back to the original
software whenever you want.

<p align="center">
  <img src="docs/images/loona-robot-keyi-tech.png" alt="Loona, the robot pet by KEYi Tech, winking" width="720">
</p>

<p align="center"><sub>Robot image: <a href="https://keyirobot.com/products/loona">KEYi Tech</a>.</sub></p>

<p align="center">
  <img src="docs/images/app-home.png" alt="Loona robot web app: home screen with voice chat and quick actions" width="230">
  <img src="docs/images/app-play-eyes.png" alt="Choosing new animated eyes for the Loona robot" width="230">
  <img src="docs/images/app-map.png" alt="Loona robot navigating from the bedroom to the kitchen on her home map" width="230">
</p>

**[What she can do](#what-loona-can-do)** · **[New vs. original](#whats-new-whats-kept-whats-missing)** · **[Privacy for families](#privacy-for-families-with-children)** · **[Install](#install)** · **[FAQ](#faq)** · **[Technical details](#technical-details)**

---

## Why we made it

Loona is a really lovely little robot. KEYi Tech got the hard part right: she moves, looks at you and reacts like a small
animal, and children fall for her at once. This project exists because we like her.

We wanted two more things:

- **To make her ours.** Our language, our songs, our faces, our stories, our own choreographies.
- **To control the privacy.** Loona has a camera, microphones and wheels, and she lives where our children play. We wanted to
  choose which services she talks to, and to be able to switch them all off.

## What Loona can do

### 🎭 Be more herself
- **Sing and clown around:** 10 well-known tunes in her own voice, plus hiccups, silly faces, a rocket launch, an opera diva
  and more. Say *"surprise me"* and she picks one.
- **Play new games:** dice, rock-paper-scissors, magic ball, freeze dance and a staring contest.
- **Change her face:** 7 animated eye styles in 8 colours. They can also react to petting, music or the time of day.
- **Choose her character:** calm, talkative or affectionate, with ideas of her own as often as you like.

<p align="center">
  <img src="docs/images/loona-faces.png" alt="Seven custom animated faces for the Loona robot: Classic, Cyber Visor, Kawaii Star, Neon Fox, Pixel Arcade, Super Kitty and Spider Hero, in eight colours" width="720">
</p>

<p align="center">
  <img src="docs/images/loona-performances.gif" alt="Loona robot performing: silly faces, rocket launch, rolling dice and a bubble gum balloon" width="720">
</p>

<p align="center"><sub>What her screen really shows: silly faces, a rocket launch, dice and bubble gum, each with another face style.</sub></p>

### 🎨 Create with your children
- **Choreography Studio:** describe a little show and the AI writes the steps, or build it by hand. Preview it on the phone,
  then start it with a tap or a phrase you choose.
- **Stories where the child decides:** illustrated chapters, read aloud, with choices that change what happens next.
- **Her screen is yours:** show messages, photos, the clock or the weather.

<p align="center">
  <img src="docs/images/app-choreography.png" alt="Choreography Studio: a birthday show for the Loona robot, step by step with a preview" width="230">
  <img src="docs/images/app-stories.png" alt="Interactive illustrated stories for children on the Loona robot" width="230">
  <img src="docs/images/app-performances.png" alt="Silly scenes and tricks of the Loona robot in the web app" width="230">
</p>

### 🏠 Know your home
- **Room map:** she explores, draws a map and learns room names, so you can say *"go to the kitchen"*. You can mark areas
  where she must not go.
- **Curiosity:** she recognizes 67 kinds of everyday objects and reacts to them. This happens on the robot itself.
  **Objects** on the camera page draws what she recognizes over the live picture, and in Offline Mode *"What do you see?"*
  is answered from the same list.
- **Your family:** she greets the people she knows by name.

<p align="center">
  <img src="docs/images/app-map.png" alt="Home navigation: the Loona robot follows a route to the kitchen, with named rooms and a no-go area" width="300">
  <img src="docs/images/app-map-3d.png" alt="The same home map of the Loona robot in 3D" width="300">
</p>

<p align="center"><sub>On her way to the kitchen, in 2D and 3D. The red square is a no-go area. This is the simulated home we test with; maps of a real
home are rougher.</sub></p>

### 🎵 Talk and listen
- **Natural conversation:** talk freely and interrupt her, with Google Gemini, or use an Ollama model on your own computer
  for text chat.
- **Music:** YouTube songs, 40,000+ radio stations, dancing to the beat and hand gestures for play control.
- **English and Romanian**, both in the app and when she speaks. Want another language? [Ask for it](https://github.com/AndreiAvadanei/loona-robot/issues/new?title=Language%20request:%20) and we might add it.

### 📱 One app, on your own network
Open it in the phone's browser; there is nothing to get from an app store. You get live camera, joystick, walkie-talkie,
games, maps, music, family, Wi-Fi and every setting in one place.

<p align="center">
  <img src="docs/images/app-music.png" alt="YouTube music and internet radio on the Loona robot" width="230">
  <img src="docs/images/app-settings.png" alt="Settings of the Loona robot web app" width="230">
</p>

## What's new, what's kept, what's missing

### ✨ New with `loona-robot`

| | |
|---|---|
| **Privacy** | Offline Mode, your choice of AI provider for each job, and no connection from our software to KEYi's servers |
| **Speech on the robot** | Speech recognition and voices that work without internet, in English and Romanian |
| **App** | Works in the browser on your Wi-Fi, with no account and an optional access code |
| **Home** | A saved map with rooms, no-go areas and "go to the kitchen" |
| **Performances** | 29 songs, scenes and mini-games of our own, in 63 versions |
| **Looks** | 7 eye styles × 8 colours, plus your own content on her screen |
| **Creativity** | Choreography Studio and interactive illustrated stories |
| **Music** | YouTube, internet radio and gesture control |
| **Travel** | Several saved Wi-Fi networks, and her own setup hotspot when none is in reach |

### 🐾 Kept from the original Loona

Her animations, sounds and vision libraries are KEYi's work. We do not ship them: our software uses the ones **already on your
robot**, so she still feels like Loona:

- her original animations, sounds, tricks and three personalities;
- reactions to petting, being picked up, shaken ears and edges;
- waking up to her name and turning towards the voice;
- face, body and hand gesture recognition, which runs on the robot;
- eight original games: ball, bullfight, high five, laser chase, shell game, whack-a-mole, fishing and jackpot;
- following you, keeping you company, guarding, sleeping and going back to her dock to charge.

### ⚠️ Missing while `loona-robot` runs

- **The official KEYi app** cannot connect, so its Blockly programming and augmented-reality features are not available.
- **Access from outside your home.** The web app is made for your own network. You can publish it yourself through Cloudflare
  ([how](#faq), not tested).
- **KEYi updates and support.** Go back to the original software first if you need them.

## Privacy for families with children

**With Offline Mode on, conversations, camera pictures and maps stay on the robot**, or on your own network if you use Ollama. Turn it on in Settings or say
*"vacation mode"*. She still listens and speaks, and does tricks, choreographies, maps and saved music. Open conversation,
new stories, web search, weather and streaming stop.

With Offline Mode off, this is what can leave your home:

| What | Where it goes | When | How to keep it home |
|---|---|---|---|
| Your voice after the wake word | ElevenLabs or Google, as set | When you speak to her | Choose the speech model on the robot and turn off *use the cloud if it fails* |
| Live conversation audio | Google Gemini | Only while live chat is on | Do not start live chat |
| Text of the conversation, with the family names and notes you saved | Google Gemini | When the AI answers | Use Ollama on your own computer, or save no names |
| A camera picture | Google Gemini | When she is asked to look at something, or during live chat when she needs to look | Offline Mode |
| What she says aloud | ElevenLabs | When that voice is chosen | Choose a voice on the robot and turn off *use the cloud if it fails* |
| Searches for songs, radio, weather and the web | The service in question | When you ask for them | Offline Mode |

**Always on the robot:** the wake word, face recognition, gestures, everyday object recognition, maps, the photo gallery and
the conversation history. You can delete maps, photos, faces, notes and the history.

**Good to know as a parent**

- **The first configuration uses cloud AI**, because it understands and speaks better. It needs your own API keys. Without
  keys, turn on Offline Mode.
- Google and ElevenLabs have their own rules on age and on how they use data. Read them before a child uses those features.
- **Set an access code** (`LOONA_CONTROL_TOKEN`). Without one, anybody on your Wi-Fi can open the app, including the camera.
- Change the password of the setup hotspot if you use it; the default one is public.
- There is no content filter that we can promise is perfect. Stay near when small children talk to an AI, and whenever she
  drives near stairs.

## Install

> **Tested factory firmware:** **`1.5.22.MII`** (`1.0.72.MII.image` / `1.2.82.MII_app` / `1.2.70.MII.material`).  
> KEYi Tech began pushing a forced global update (**`1.5.27.MII`**: `1.0.74.MII.image` / `1.2.87.MII_app` / `1.2.71.MII.material`) on 2026-12-30. Our build/install scripts, daemons, and tests auto-detect `/app/MII/<ver>.MII`, `*MII_app`, and `*.MII.material` across both **`1.5.22.MII`** and **`1.5.27.MII`** (verified against the extracted `1.5.27.MII` firmware, though physical hardware live-testing so far is on `1.5.22.MII` — see [regional firmware & `1.5.27.MII` analysis](docs/FIRMWARE_REGIONS_AND_1.5.27.md)).

**Is it for you?** Today the installation is for people who are comfortable with a terminal, or have a friend who is. After
that, everybody at home only uses the web app.

You need a Loona already connected to your Wi-Fi, a Mac or Linux computer with Docker, and your KEYi account number for the
first unlock.

1. **Unlock** your own robot and save a copy of her software.
2. **Build** the programs on your computer and run the tests.
3. **Try it** without changing how she starts.
4. **Install.** If the new version does not start properly, the installer puts the previous one back by itself.

👉 **[Follow the step-by-step guide](docs/FIRST_TIME_SETUP.md)**

**Changed your mind?** One command brings the original software back:

```bash
bash scripts/install_permanent_on_robot.sh --uninstall
```

## FAQ

<details>
<summary><b>Is this made by KEYi Tech?</b></summary>

No. It is an independent project, not affiliated with, endorsed by or supported by KEYi Tech. If you do not have a Loona yet,
[buy her from them](https://keyirobot.com/products/loona); this software needs the original robot.
</details>

<details>
<summary><b>Will I lose the original Loona?</b></summary>

No. The factory app stays on the robot untouched, and you can switch between the two or uninstall ours. Some start-up files
are changed, after a backup of each one.
</details>

<details>
<summary><b>Can it break my robot or void the warranty?</b></summary>

There is a risk, as with any change to a device. We keep backups, check every installation and go back automatically, but we
cannot promise that nothing will go wrong. Assume that the warranty may be affected. The optional microphone firmware is a
separate step, carries more risk and is not needed.
</details>

<details>
<summary><b>Does Loona work without internet?</b></summary>

Yes, in Offline Mode: voice commands, speech, tricks, games, choreographies, maps, faces and saved music. Open conversation
needs either a cloud AI or an Ollama model on your own network.
</details>

<details>
<summary><b>Does the camera record or send video all the time?</b></summary>

Our software does not stream video to the internet. The camera is used on the robot for faces, gestures, objects and maps. The
live view goes to your browser over your own network. Single pictures go to Google only in the cases in the
[table above](#privacy-for-families-with-children).
</details>

<details>
<summary><b>Do I have to pay for anything?</b></summary>

Not to use Offline Mode. Gemini and ElevenLabs are optional; they bill your own account at their own prices.
</details>

<details>
<summary><b>Do I still need the KEYi app or account?</b></summary>

Once, to connect the new robot to Wi-Fi and unlock her. Not for daily use.
</details>

<details>
<summary><b>Which Loona models and versions work?</b></summary>

Built and live-tested on Loona running factory release <code>1.5.22.MII</code> (OS image <code>1.0.72.MII.image</code>,
application <code>1.2.82.MII_app</code>, behavior DB <code>1.2.70.MII.material</code>). The newer forced global update
<code>1.5.27.MII</code> (<code>1.0.74.MII.image</code> / <code>1.2.87.MII_app</code> / <code>1.2.71.MII.material</code>)
keeps the same OS hooks, vendor libraries, and BlockPy graphical runner; our scripts and daemons auto-detect
<code>/app/MII/&lt;ver&gt;.MII</code>, <code>*MII_app</code>, and <code>*.MII.material</code> across both releases (verified
against extracted <code>1.5.27.MII</code> firmware; physical hardware live-testing so far is on <code>1.5.22.MII</code>) — see
<a href="docs/FIRMWARE_REGIONS_AND_1.5.27.md">docs/FIRMWARE_REGIONS_AND_1.5.27.md</a>. Every build is checked against the
files pulled from your own robot before it is installed.
</details>

<details>
<summary><b>How good is the home map?</b></summary>

Useful, not perfect. Loona has a small distance sensor and wheels that slip, so a map can be off, above all on carpets. You can
correct rooms and mark no-go areas by hand. Do not rely on a no-go area for safety, for example near stairs.
</details>

<details>
<summary><b>Can she speak other languages?</b></summary>

The app and her own phrases are in English and Romanian. The cloud AI understands more languages, but we only test these two.
<a href="https://github.com/AndreiAvadanei/loona-robot/issues/new?title=Language%20request:%20">Ask for another language</a> and we might add it.
</details>

<details>
<summary><b>Can I change it, share it or use it in my own project?</b></summary>

Yes, under the [MIT license](LICENSE), also commercially. Keep the copyright and license notice. Parts made by others have their own
terms, see [License](#license).
</details>

<details>
<summary><b>Can I add my own songs, tricks or voices?</b></summary>

Yes. Choreographies and phrases are made in the app, without code. New performances are built with the tools in
<code>tools/acts/</code>. You can also choose among several voices on the robot or from ElevenLabs.
</details>

<details>
<summary><b>Can I watch my home when I am away?</b></summary>

Not out of the box. Two ways to do it yourself:

- **A private VPN** to your home: the simplest and safest.
- **Cloudflare (not tested by us):** run a Cloudflare Tunnel on a computer at home that points to the robot's web app, and put a
  Cloudflare Worker or Cloudflare Access in front of it. A Worker alone is not enough, because it cannot reach a robot inside your
  home. Set the access code (<code>LOONA_CONTROL_TOKEN</code>) first: the app refuses outside addresses without it, and this puts
  your camera one password away from the internet.

Please do not open the robot's ports directly to the internet.
</details>

<details>
<summary><b>She does not answer, or the app does not open. What now?</b></summary>

Check that the phone and Loona are on the same Wi-Fi. If she finds no known network, she opens the <code>Loona-Setup</code> hotspot and
shows the details on her screen. For anything else, see the [debugging guide](docs/DEBUGGING.md).
</details>

---

## Technical details

For developers and robot enthusiasts: C++17 programs control the hardware and run the perception; Python services handle voice,
AI, maps and the web app. The perception process, which holds the camera, has no network access.

<details>
<summary><b>At a glance</b></summary>

| Part | What it does |
|---|---|
| `loona-hald` (C++17) | Motors, screen, sound, lights, touch, behaviour, animated faces |
| `loona-perceptiond` (C++17) | Camera, distance sensor, faces and gestures, in a separate network namespace |
| `loona-intentd` (Python) | Voice, conversation, music, stories, maps, choreographies |
| `loona-webapp` (Python) | The web app, on ports `8095` (HTTP) and `8443` (HTTPS, needed for the phone's microphone) |
| Models on the robot | TinyASR and Silero VAD for speech, Supertonic 3 for voice, YOLO26n for objects |
| Mapping | 2D and 3D map from an 8×8 distance sensor, the gyroscope and the wheels; two methods, *Walls* and *Classic* |

Robot: Horizon Robotics X3M, AArch64, Linux 4.14.
</details>

<details>
<summary><b>Build, test and deploy commands</b></summary>

```bash
bash scripts/fetch_assets.sh           # models and runtimes, checked against assets.sha256
bash scripts/fetch_yolo_model.sh       # optional: downloads & exports Ultralytics YOLO26n ONNX locally
make -j4 EXTRA_CXXFLAGS=-Werror test   # C++ tests on simulated hardware
make test-python                       # Python tests
bash scripts/build_all_aarch64.sh      # programs for the robot, in Docker
bash tests/rehearse_install.sh         # optional: install and rollback rehearsed in Docker
```

The scripts connect over SSH to the host `loona`; change it with `LOONA_ROBOT_HOST` or `--robot`.

| Command | What it does |
|---|---|
| `bash scripts/run_full_stack_on_robot.sh` | Tries the build without installing it; `Ctrl+C` goes back |
| `bash scripts/install_permanent_on_robot.sh --install` | Installs or updates, with a health check and automatic rollback |
| `… --install --set-secrets` | Also stores the API keys and access code from your shell on the robot |
| `… --install --sync-config` | Also replaces the robot's configuration with `config/config.robot.json` |
| `… --status` | Shows what is installed and running |
| `… --disable` / `--enable` | Starts the factory app, or ours, at the next boot |
| `… --uninstall` | Restores the original start-up files and starts the factory app |

</details>

| Document | Contents |
|---|---|
| [First-Time Setup](docs/FIRST_TIME_SETUP.md) | From a factory Loona to a permanent installation |
| [Architecture](docs/ARCHITECTURE.md) | Every part in detail, detailed comparison, repository and robot layout |
| [Debugging](docs/DEBUGGING.md) | Live monitor, self-tests and troubleshooting |
| [Hardware protocol](docs/HARDWARE_PROTOCOL.md) | Motor controller, sensors, screen and microphones |
| [Behavior engine](docs/BEHAVIOR_ENGINE_SPEC.md) | How animations, reactions and modes work |
| [Perception and navigation](docs/PERCEPTION_AND_NAV_SPEC.md) | Vision libraries and network isolation |
| [Stock app API gateway (PoC)](docs/STOCK_APP_API_GATEWAY.md) | Replace all cloud APIs on a Raspberry Pi / LAN host while keeping stock `1.2.82.MII_app` intact (plus optional outbound blocking) |
| [Regional firmware & `1.5.27.MII` analysis](docs/FIRMWARE_REGIONS_AND_1.5.27.md) | Mainland China vs. global OTA/CDN byte-for-byte comparison, regional cloud config diffs, and `1.5.27.MII` GDPR/security diff |
| [Research on the stock robot](docs/re/README.md) | Notes on the hardware, system, data flows and app protocol |

## Disclaimer

> **Use at your own risk.** This project is provided **"as is"**, without warranty of any kind, for personal, educational and
> interoperability use on hardware you own. The authors and contributors accept no liability for its use, including damaged
> devices, lost warranties, injury, property damage, data loss, privacy problems or bills from third-party services. Watch the
> robot while she moves, above all near stairs, pets and children. You are responsible for following the laws and terms of
> service that apply to you.
>
> Loona and KEYi Tech are names and trademarks of their owners. This project is independent and is **not affiliated with,
> endorsed by, sponsored by or supported by KEYi Tech**.

## License

[MIT](LICENSE): use it, change it, share it, even sell it. Just keep the copyright and license notice, so people can find their way
back to this project.

The license covers our own work. Third-party components keep their own licenses, listed in
[THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md), and it does not cover what comes from KEYi (such as the robot image at
the top). Manufacturer firmware, voice-intent databases, and Ultralytics YOLO weights are not distributed in this repository
or in its release archive — helper scripts extract, patch, or export them locally from your own robot/APK or upstream. API
keys and Wi-Fi passwords are never stored in this repository.
