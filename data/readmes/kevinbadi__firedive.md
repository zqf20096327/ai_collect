<p align="center"><img src="docs/logo.png" width="260" alt="Firedive"></p>

<h1 align="center">Firedive</h1>

<p align="center"><strong>Talk to your iPhone and it does the tapping.</strong><br>
Open source. Runs on Gemma 4. No jailbreak.</p>

> "Jarvis, go to Instagram and search for Jensen Huang."

Firedive puts an assistant called **Jarvis** on your iPhone. Jarvis opens the app, finds the search bar, types and taps, while you watch. It keeps listening after you leave the app, so you can talk to it from anywhere on the phone.

It's an experiment, not a finished product. It makes mistakes, so keep an eye on it.

## What you need

| | Why |
|---|---|
| **A Mac with Xcode 27** | Apple only lets this kind of app be installed from Xcode. It can't be on the App Store. |
| **An iPhone on iOS 27** and a cable | Tested on an iPhone 13. The cable is for installing, and after a phone restart. |
| **An Apple developer account** in Xcode (Settings → Accounts) | Signs the apps so your iPhone will run them. Tested with the paid account. A free Apple ID may work, but its apps stop after 7 days; see [Free Apple ID](#free-apple-id). |
| **Developer Mode on** the iPhone | Settings → Privacy & Security → Developer Mode. The phone restarts. |
| **Siri on** | Settings → Siri. Turn on the side button option. |
| **Dictation on** | Settings → General → Keyboard → Enable Dictation. Jarvis uses Apple's speech-to-text, which fails unless Siri and Dictation are on. |
| **Do Not Disturb off** during setup | It can hide the pairing request you have to approve. |
| **An [Ollama](https://ollama.com/settings/keys) key** | Runs Gemma 4, the brain. Ollama's plan limits apply. |
| **Wi-Fi or mobile data** | The brain is online. |
| **About 3 GB free on the Mac** | For the build. |
| **About 5 GB free on the iPhone** | Only to try [Gemma on the iPhone itself](#gemma-on-the-iphone-itself). |

## Set it up

**1. Get the tools and the code.** You need [Homebrew](https://brew.sh).

```sh
brew install xcodegen
git clone https://github.com/kevinbadi/firedive.git
cd firedive
```

**2. Prepare the iPhone.** Turn on Developer Mode, Siri and Dictation as above. Plug it in, unlock it and tap **Trust**. Open Xcode → Window → Devices and Simulators once and let it finish preparing the phone.

**3. Install.** Use any reverse-domain name of your own in place of `com.yourname`:

```sh
tools/install.sh com.yourname
```

The first run takes several minutes and downloads about 310 MB. It puts two apps on the phone:

- **Firedive** is the one you open. You talk to it by saying "Jarvis".
- **Firedive Hands** does the tapping. You never open it. To hide it, hold its icon → Remove App → **Remove from Home Screen**. Don't delete it.

If iOS says the developer isn't trusted, go to Settings → General → VPN & Device Management, trust it, then run `tools/start-hands.sh`.

**4. Add your key.** Open Firedive, tap the gear, choose **Ollama** and paste your key. It's kept in the iPhone's Keychain.

**5. Pair.** Close Settings and tap **Try again**. Allow the microphone and speech recognition. When the **Firedive Hands** request appears, tap it to allow. You have 60 seconds, and swiping it away counts as a no.

**6. Talk.** When it says **Listening**, go anywhere on the phone and say *"Jarvis, open Safari and search for Jensen Huang."* You can unplug the cable.

## Using it

- Start with **"Jarvis"** or **"Firedive"**. For about 12 seconds after a command you can leave it out. To never need it, turn off **Only answer to its name** in Settings.
- Say **"stop"** at any time.
- Jarvis gives you 3 seconds to cancel when it spots a send, post, payment or deletion. It can miss one.
- After the phone restarts, plug it in and run `tools/start-hands.sh`.

## If something's wrong

| You see | Do this |
|---|---|
| "Turn on Siri and Dictation" | Turn on **both** in the iPhone's Settings, then close and reopen Firedive. |
| "Pairing was denied" | It timed out or was swiped away. Turn off Do Not Disturb, tap **Try again** and tap the request. |
| "Runner is not reachable" | Firedive Hands isn't running. Plug in and run `tools/start-hands.sh`. |
| It says Listening but does nothing | Watch the screen as you talk. If your words appear, start with "Jarvis". |
| "Automation Running" on the screen | Normal. iOS shows it while an app is allowed to tap for you. |
| The build fails | Look in `build/hands.log` or `build/jarvis.log`. Check that you're signed in to Xcode and have disk space. |

### Free Apple ID

Not tested. If the build fails over the *increased memory limit*, delete the four `entitlements` lines in `project.yml` and run the installer again. Only Gemma on the iPhone itself needs them.

## Gemma on the iPhone itself

**Settings → Gemma on this iPhone** downloads Gemma 4 E2B (2.5 GB) and tests it with no internet. **It doesn't control the phone yet.** That's the goal, and this is where it stands on an iPhone 13:

| | First word |
|---|---|
| Graphics chip, full instructions | about 5 s |
| Graphics chip, short instructions | about 0.5 s |
| CPU, full instructions | about 14 s |
| Graphics chip with another app open | blank answer |

Two things are missing. It has to keep running while you're in another app, which probably means Apple's Neural Engine. And it has to be more accurate: it gave the expected answer on 1 of 4 Instagram steps. Help is welcome; start in [`App/LocalGemma.swift`](App/LocalGemma.swift).

## How it works

1. Apple's speech recognition turns your voice into text.
2. Firedive Hands reads the screen: a screenshot and a numbered list of what's on it.
3. Gemma 4 (31B, on Ollama) answers with steps such as `tap 12` or `type "Jensen Huang"`. MiniMax, also on Ollama, takes over if Gemma fails.
4. Firedive Hands does them, and it repeats until the job is done.

An [OpenRouter](https://openrouter.ai/settings/keys) key lets you pick other models, and a [Soniox](https://console.soniox.com/) key swaps in live transcription. Both are optional.

| Folder | What's in it |
|---|---|
| `App/`, `Widgets/` | The app and its Live Activity |
| `Core/` | The loop, the prompts and the speech code. Each package has tests: `swift test` |
| `vendor/iCTRL/` | Firedive Hands |
| `vendor/LiteRTLM/` | Google's kit for running Gemma on the iPhone |
| `tools/` | Install and test scripts |

## Privacy and safety

- **Pictures of your screen leave the phone.** While Jarvis works, your words, a screenshot and the text on the screen go to Ollama, or to the provider you choose. Close anything private first.
- **It can do anything you can do by touching the phone**, and text on the screen can mislead it. Don't leave it alone with banking, payments or messages.
- **Firedive Hands gives full control of the phone** to whatever you pair with it. Only allow requests you started.
- There's no Firedive server and no account.

## Credits

Firedive is a modified version of [**Stardive**](https://github.com/DanielOu1208/stardive) by Daniel Ou, which did the hard part. The tapping comes from [**iCTRL**](https://github.com/OpenMinis/iCTRL) by OpenMinis, and Gemma on the iPhone runs on Google's [**LiteRT-LM**](https://github.com/google-ai-edge/LiteRT-LM). All three are Apache 2.0.

This version adds its own look, the wake word, always-on listening, Gemma 4 through Ollama, the Gemma-on-iPhone test and the one-step installer.

Code: [Apache 2.0](LICENSE), see [NOTICE](NOTICE). The logo is based on the Creator OS logo and isn't covered by that license. Not affiliated with Apple, Google, Ollama, OpenAI, Marvel or Stardive's author.
