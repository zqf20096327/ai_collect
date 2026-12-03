<h1 align="center">Roboglot</h1>

<p align="center"><strong>Talk to your robots. Let them talk to each other.</strong><br>
<sub>Roboglot is the communication layer between people and robots, and between robots themselves.</sub></p>

<p align="center">Say what you want in your own words, from a terminal, a page or Claude, and an LLM flies the robot, one skill at a time, inside rules you set. Give a team one goal and its robots divide the work. Robots that have never met check each other's passports before they talk.</p>

<p align="center">
  <a href="https://github.com/rokbenko/roboglot/actions/workflows/ci.yml"><img src="https://github.com/rokbenko/roboglot/actions/workflows/ci.yml/badge.svg" alt="CI"></a>
  <a href="https://pypi.org/project/roboglot/"><img src="https://img.shields.io/pypi/v/roboglot?color=f5c518&label=PyPI&cacheSeconds=3600" alt="PyPI"></a>
  <a href="https://pypi.org/project/roboglot/"><img src="https://img.shields.io/badge/python-3.11%2B-3776AB?logo=python&logoColor=white" alt="Python 3.11+"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-Apache%202.0-blue" alt="Apache 2.0"></a>
  <a href="docs/guides/mcp.md"><img src="https://img.shields.io/badge/MCP-ready-8A2BE2" alt="MCP ready"></a>
  <a href="docs/adapters/status.md"><img src="https://img.shields.io/badge/robots-10%20adapters%2C%201%20on%20hardware%2C%2012%20described-f5c518" alt="robots: 10 adapters, 1 on hardware, 12 described"></a>
</p>

<p align="center">
  <a href="#no-robot-yet-try-it-in-60-seconds"><strong>Try it in 60 seconds, with no robot</strong></a> ·
  <a href="#quickstart-a-lerobot-so-101-arm">Quickstart on a real arm</a> ·
  <a href="#which-robots-work">Which robots work</a> ·
  <a href="#which-models-work">Which models work</a> ·
  <a href="docs/README.md">All the documentation</a>
</p>

<details>
<summary>Hey, my name is Rok and this is why I built Roboglot 👋</summary>

> I see Roboglot as a ChatGPT like moment for robotics. Let me explain what I mean.
>
> LLMs existed long before ChatGPT. What ChatGPT actually did was take LLMs and hand them to ordinary people in a chat interface everyone already knew, like Facebook Messenger or Instagram. That was the real unlock.
>
> Right now, in 2026, most people still think robots belong in science fiction movies or in a lab at Tesla. That is not true anymore. There are already open source robots you can build yourself for under $1000. And they actually work. They can go to your fridge, open it, grab a can of Coke, close the fridge and bring it to you.
>
> The problem is they have a huge limitation. You can teach them dozens of moves, like "get a coke". But the robot itself is still dumb. It knows the moves, it just cannot connect them on its own. For robots to become truly useful, they need to become AI first and agentic. You give them a goal and they figure out the steps themselves.
>
> To get there, robots need a brain. And here is the catch. Today's robots simply do not have enough hardware on board to think, reason and plan. Their skull is too small for the brain this kind of intelligence needs. So the brain has to live outside the robot, in the cloud or on your own computer, where it can grow as big as you need. The robot itself stays small and light while all the heavy thinking happens somewhere else. That is what Roboglot started as. A brain for one robot.
>
> But here is what I think comes next. In the future everyone will have a team of robots. At home, in the office, wherever. And they will not all be the same robot. Different types, different capabilities, even different companies. The first challenge is having all of them in ONE place to command. That is the first half of Roboglot. You connect every robot you own to it, and you talk to all of them from one place, in your own words, with an LLM as the brain of each one.
>
> But even when you have them all in one place, that is still not enough. What you ask for will be complex, and robots will probably be very specialized. One can walk, one can grab, one can carry. For a bunch of different robots to be useful with as little of your involvement as possible, they need to start working together towards the goals you give them. Which means they need to communicate between each other. So that is the other half of Roboglot. You give the team a goal, each robot's brain reads what the others can do, and they divide the work between themselves.
>
> Imagine telling your robots "I want to eat and drink something". The one with wheels goes to the fridge, checks what is inside and tells the others what it found. The one with arms grabs a plate and some cutlery. One of them brings it all to you and asks what you would like, you choose, and they go back for the food and wish you a good meal. Sounds like science fiction, right? We are closer than you think!
>
> That is basically what ChatGPT did for LLMs. It took something powerful and put it in one place everyone could reach. And that is why I see Roboglot as a ChatGPT like moment for robotics.
>
> — Rok Benko, September 2026

</details>

<p align="center">
  <img src="https://raw.githubusercontent.com/rokbenko/roboglot/main/docs/assets/lerobot.gif" alt="A phone recording of a real SO-101 robot arm. It opens on a laptop with the run's command in a terminal, watches the run scroll past, then pans to the bench, where the arm starts folded, raises its forearm into an extended pose, rolls its wrist back and forth four times as a wave, returns to centre and stops. A webcam on a stand watches it from table height across a calibration mat." width="640">
  <br>
  <sub><strong>A real arm, a real LLM, one sentence.</strong> <code>roboglot run --goal "Wave to the camera with an extended arm"</code> on an SO-101 follower arm, piloted by OpenAI's <code>gpt-6-astra</code> on 2026-09-15. The LLM was handed the arm's five verbs and its datasheet, and chose one call at a time. Nobody wrote a wave. All ten of its calls, what it was told and what went wrong are in <a href="#what-happened-in-that-run">What happened in that run</a>.</sub>
</p>

<details>
<summary>What the recording shows, and how it was made</summary>

The whole run at ten times speed, filmed on a phone. It opens on the command going into a terminal, watches the run scroll, then pans to the bench. The wave itself is the part where the wrist rocks. It was filmed under the project's earlier name, so the command on the laptop's screen is spelled as it was then. How every recording here was made is in [docs/assets](docs/assets/README.md).

</details>

**What you can do with it:**

- **Talk to one robot.** Give it a goal like *"find the ball and kick it"*. An LLM picks one of the robot's own skills, its **verbs**, Roboglot runs it, looks at the camera and asks again, until the job is done or clearly impossible.
- **Talk to a team.** Give the same goal to several robots. Each gets an LLM of its own, and they divide the work by telling each other what they are going to do ([Team mode](#team-mode)).
- **Let robots meet.** A robot can carry a passport signed by its owner. Two that have never met check each other's, and then they may talk ([Robot Passport](#robot-passport)).
- **Stay in charge.** A goal can come from a chat, the page, a command line or a `.glot` task file. Whichever way it comes, Roboglot holds the pilot, the LLM that flies the robot, to a contract it cannot talk its way out of: which skills are allowed, how many steps, when a human must say yes, when to abort.
- **Bring any LLM.** Claude, OpenAI, Gemini, Grok, Mistral, DeepSeek, Cohere, Qwen, Kimi, GLM and Meta work over their APIs, and so do the LLMs OpenRouter routes to, behind one key of its own. Open source LLMs work on your own machine through Ollama, vLLM, llama.cpp or LM Studio, with no key ([Which models work](#which-models-work)).
- **Know every robot by its name.** Each kind of robot joins through an adapter, which declares what the body is and what it can do, as a manifest. You register yours once, by name, with how to reach it, and every command after that takes the name.

**How far it has got.** Ten robots have an adapter. **One has run on real hardware**, the SO-101 arm in the recording. The other nine, one of them a duck you can print and build yourself, have run only on a mock, an in-memory stand-in for the robot. More are described from their makers' figures and not driven at all.

The honest label for today is *LLM driven, goal directed control of one real arm and nine mocked bodies, alone or in teams*. No team has yet crossed from one machine to a second. Goals like *"find my keys"*, handed to a team that sorts out who does what, are where this is going, not what it does yet. [Which robots work](#which-robots-work) says exactly how far each one has got.

<br>

## Table of Contents

<details>
<summary>Every section of this page</summary>

- [No robot yet? Try it in 60 seconds](#no-robot-yet-try-it-in-60-seconds)
- [Quickstart: a LeRobot SO-101 arm](#quickstart-a-lerobot-so-101-arm)
  * [From the terminal](#from-the-terminal)
  * [From Claude, over MCP](#from-claude-over-mcp)
  * [What happened in that run](#what-happened-in-that-run)
- [Why?](#why)
- [How it works (the simple version)](#how-it-works-the-simple-version)
- [Example](#example)
- [Which robots work](#which-robots-work)
- [Which models work](#which-models-work)
  * [Pilot LLMs](#pilot-llms)
  * [Decision LLMs](#decision-llms)
  * [Learned policies and VLAs](#learned-policies-and-vlas)
- [Status](#status)
- [Installation](#installation)
- [Usage](#usage)
  * [Your robots, by name](#your-robots-by-name)
  * [The `.glot` file](#the-glot-file)
  * [Pilot it from Claude (MCP)](#pilot-it-from-claude-mcp)
  * [Drive it yourself](#drive-it-yourself)
  * [From a browser or a phone](#from-a-browser-or-a-phone)
  * [What it remembers](#what-it-remembers)
- [Safety](#safety)
- [Connect any robot](#connect-any-robot)
- [Team mode](#team-mode)
- [Robot Passport](#robot-passport)
  * [Why it exists](#why-it-exists)
  * [Which robots carry one](#which-robots-carry-one)
  * [Putting a passport on a robot](#putting-a-passport-on-a-robot)
  * [How a meeting works](#how-a-meeting-works)
  * [What a passport says](#what-a-passport-says)
  * [How robots find each other](#how-robots-find-each-other)
  * [Who vouches for whom](#who-vouches-for-whom)
  * [Talking, once they have met](#talking-once-they-have-met)
  * [What a stranger can make your robot do](#what-a-stranger-can-make-your-robot-do)
  * [Privacy](#privacy)
  * [Robot Passport in Roboglot](#robot-passport-in-roboglot)
  * [The specification and its tests](#the-specification-and-its-tests)
  * [Why a new protocol, and why this name](#why-a-new-protocol-and-why-this-name)
- [Configuration](#configuration)
- [Architecture](#architecture)
- [Performance](#performance)
- [Limitations](#limitations)
- [Roadmap](#roadmap)
- [Contributing](#contributing)
- [Acknowledgements](#acknowledgements)
- [Star history](#star-history)
- [License](#license)

</details>

The rest of the documentation is in [docs/](docs/), and [docs/README.md](docs/README.md) is its map.

<br>

## No robot yet? Try it in 60 seconds

You need no robot and no key, only Python 3.11 or newer and [`uv`](https://docs.astral.sh/uv/). Here a Microduck, a 25 cm biped, is on lookout: it stands still, looks around and says what it can see. It is not the real duck but its **mock**, a stand-in:

```bash
uvx --from "roboglot[microduck]" roboglot run microduck-lookout --llm fake
```

What it printed here, from the run's own `terminal.txt`, cut where marked:

```
$ roboglot run microduck-lookout --llm fake
[... the header, the system prompt and the verdict ...]
▶  verb    gaze(bearing_deg=45)
→  send    look(x=0.707, y=0.707, z=0)
✓  result  gaze ok: looking +45° (0.0 s, 1 intent)
[... two more looks ...]
▶  verb    say(text='no ball in view')
→  send    sound(tag='chirp', text='no ball in view')
✓  result  say ok: said 'no ball in view' as [chirp] (0.0 s, 1 intent)
[...]
✓  declare success: reported what is in view
→  send    stop
┌─ ✓ SUCCESS ─────────────────────────────────────────────────────────────────┐
│ reported what is in view                                                    │
│ steps 4 · LLM calls 6 · tokens 9503+96 · time 0.2 s (LLM 0.0 s) · LLM calls │
│ p50 0.0 s, p90 0.0 s, max 0.0 s · first motion at 0.1 s, after 2 LLM calls  │
│ · cost $0                                                                   │
│ run dir  runs\20261115-143808-microduck-lookout                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

The duck's mock sends grey frames, so the lookout had nothing to find and said so, which is the answer the task asks for.

- **What a mock is.** Every adapter has a `mock` backend, an in-memory test double for its robot. It takes every intent, which is what Roboglot sends a robot, answers with a state from a script and, for a body with a camera, draws frames of its own.
- **What a run on one shows.** The agent loop, the contract, the gates and the command line at work with no robot anywhere: here the task file, the verdict gate, the allowlist of verbs and the run record.
- **What it cannot show.** How a robot behaves: whether a gait works, a grasp holds or a camera sees. Nothing a mock reports was measured on a robot.
- **Who flew it.** The scripted pilot, `--llm fake`, which calls no LLM.

Other things to try, all but one with no key:

```bash
uvx --from "roboglot[rosbridge]" roboglot run --goal "walk in a square" --robot rosbridge:mock --llm fake   # a wheeled base's mock
uvx --from "roboglot[open_duck]" roboglot run open-duck-scout --llm fake           # a duck you can build: it walks up to the mock's ball and says where it is
claude mcp add roboglot -- uvx --from "roboglot[microduck]" roboglot serve-mcp --robot microduck:mock   # or chat with the duck's mock
uvx --from "roboglot[microduck,anthropic]" roboglot run microduck-lookout --llm anthropic   # a real LLM, needs ANTHROPIC_API_KEY
uvx --from "roboglot[microduck,openai]" roboglot run microduck-lookout --llm ollama:qwen3:8b   # a local LLM, no key
```

- **The square.** A wheeled base's mock keeps a pose that follows what it is told to drive, so `run --goal "walk in a square" --robot rosbridge:mock` ends with `closed the square 0.33 m from where it started, after four 0.50 m legs with a 90 degree turn between each`.
- **The ball.** Seven of the other mocks draw an orange one for the detector to find.
- **Why every line has `--from`.** It names a body, because Roboglot itself ships none ([Installation](#installation)).
- **Where a key goes.** In the environment or in a `.env` file ([Configuration](#configuration)). `roboglot doctor` tells you what is missing.

<br>

## Quickstart: a LeRobot SO-101 arm

This is for somebody with an SO-101, the desktop arm in the recording, which Roboglot drives through its SDK, LeRobot. Two ways to fly it share the steps that set it up:

- **[From the terminal](#from-the-terminal)**, in ten steps. The arm is calibrated, named and parked before anything you type can move it. This path brings an LLM of its own, so it needs a key for one cloud vendor, or a local LLM server.
- **[From Claude, over MCP](#from-claude-over-mcp)**, in a chat. The LLM you are already talking to is the pilot, so there is no key.

Either way you need the arm and its serial port, a USB webcam, and Python 3.12 or 3.13.

### From the terminal

1. **Install the arm and a pilot into one environment.** Pin the interpreter: on 3.11, and on 3.14 and newer, the `lerobot` extra brings no LeRobot, while the install still reports success.

    ```bash
    uv venv --python 3.12
    uv pip install "roboglot[lerobot,openai]"     # or anthropic, gemini, grok, and so on
    ```

2. **Put the key where Roboglot reads it.** One line in a `.env` file, in the folder you run from or in the venv root: `OPENAI_API_KEY=sk-...`. `roboglot doctor` prints the key it found for each provider, masked to its ends, so you see whether the file was read at all.

3. **Find the port, then calibrate under the name you will register.** Calibration is LeRobot's own tool, and it asks you to move each joint through its range by hand. **Take each joint all the way into the fold you will rest the arm in.** The travel it records is written into the servos as limits they are never driven past, so the arm cannot be driven back to a fold outside it. Roboglot reads every joint limit out of the file the tool writes, and refuses an arm that has none.

    ```bash
    lerobot-find-port
    lerobot-calibrate --robot.type=so101_follower --robot.port=COM3 --robot.id=arm-01
    ```

4. **First contact, which moves nothing.** It connects, reads the joints, temperatures and torque back, and disconnects. **Support the arm until you have read what `doctor` says.** Only torque holds it up, and connecting takes that off for a moment. An arm Roboglot then refuses, such as an uncalibrated one, is let go of before the message is printed.

   With no rest pose recorded yet (step 6), `doctor` keeps the arm powered where it stands, and at a terminal asks first whether to drop it into your hands. Hold it before you press Enter there, and it is limp for you to fold.

    ```bash
    roboglot doctor --robot lerobot:real --address COM3
    ```

    <details>
    <summary>If you calibrated under another name than arm-01</summary>

   Do step 5 first, then run `roboglot doctor --robot` with that name, which reads the calibration kept under it. A spec on its own carries no name, so it reads the one saved as `arm-01`.

    </details>

5. **Name it.** The registry keeps the port, the camera and the pilot under one name, so every command after this is `--robot arm-01`. Register it under the id you calibrated as.

    ```bash
    roboglot robot add arm-01 lerobot:real --address COM3 --llm openai:gpt-6-astra
    ```

6. **Fold the arm by hand, then record where it rests.** If it is still powered, [let go of it](#an-arm-that-is-holding-itself-up) first. From here on the arm moves by itself at both ends of a run, to this pose at the start and back to it before Roboglot lets go. Without one there is nowhere to put the arm down, so Roboglot refuses to run it at all ([why](#where-an-arm-rests)).

    ```bash
    roboglot robot rest-pose arm-01
    ```

    <details>
    <summary>When to record the pose again, and what a warning about a joint means</summary>

    * **After any new calibration,** which can move a joint's zero. The pose is kept as angles.
    * **If it warns that a joint is recorded past what this calibration lets its servo be driven to.** Your fold lies outside the travel step 3 recorded. A run parks that joint at the edge of its travel and lets it settle from there. To make the fold itself reachable, calibrate again with the joint taken all the way into the fold, then record the pose again.

    </details>

7. **The first task moves nothing itself.** `lerobot-lookout` allows `report_state` and `stop` and nothing else: it reads the arm and says what it found. There is nothing to improvise, so the scripted pilot is enough and this costs no tokens.

   **From here on, start with the arm lying in its fold and your hands out of its way.** Connecting takes torque off for a moment, and the run then drives the arm there at once, with no count for your hands.

    ```bash
    roboglot run lerobot-lookout --robot arm-01 --llm fake
    ```

8. **Add the webcam.** `lerobot-find-cameras opencv` prints the indices and saves a frame from each, so you can see which is which. Point the camera at the space the arm moves through, not at the gripper, which is the mistake the recorded run made.

    ```bash
    roboglot robot edit arm-01 --camera-url "opencv://2"
    ```

9. **Rehearse it.** With `--dry-run` the arm is connected and read, and not one command reaches it. You see which verbs the LLM reaches for, and with what numbers, before a joint moves.

    ```bash
    roboglot run --goal "Wave to the camera with an extended arm" --robot arm-01 --max-steps 10 --dry-run
    ```

10. **Then let it move.** Keep a hand near the power switch and the arm's whole sweep clear, and give the same sentence without the flag.

    * **To stop the run, press Ctrl-C or `q` once.** The arm stops, then folds to its rest pose. A second Ctrl-C can quit and leave it holding itself up.
    * **If the arm cannot get back to its rest pose at the end,** the run says it is holding itself up and asks you to clear whatever is in its way and press Enter. Then it tries the fold once more.
    * **Only if that fold misses too does it ask again.** Enter at that second question takes torque off where the arm stands, so the arm drops: hold it first.
    * **Leave either question for 60 seconds and torque stays on.** After that, put the arm down with `roboglot robot release arm-01`, [step by step](#an-arm-that-is-holding-itself-up). Support it while that connects, and take your hands away when it says so, in the 3 seconds before it folds.

    ```bash
    roboglot run --goal "Wave to the camera with an extended arm" --robot arm-01 --max-steps 10
    ```

**Start from a pose you set by hand.** `--by-hand` gives you the arm before the pilot gets it, to put a pen in the gripper or set the arm on the piece it has to work on, without teaching the LLM to find either first.

- **At the start** the arm is driven to its rest pose, torque comes off there, and Roboglot waits. Lift the arm, put whatever the task needs into the gripper, close the gripper on it, hold the arm where the run should begin, and press Enter. **Lift it out of its fold before you press Enter,** even where the run should begin next to it.
- **Keep hold of it until Roboglot prints the angles it is now holding,** and only then let go. The pilot works from there.
- **A Ctrl-C or `q` while you are placing it** ends the run and takes the arm from your hand. Keep hold of it until you are told to let go. It folds 3 seconds later, unless another press holds it there.
- **If a joint is outside its calibrated travel at your Enter or that press,** nothing can hold it there, so torque stays off. The run ends with the arm limp, in your hands or still lying at its rest pose, and nothing moves it or puts torque on it after that. Put it down, and take out whatever is in the gripper yourself.
- **At the end** the arm still holds whatever it ended on, and is handed back to you before anything opens. Take hold of what is in the gripper and press Enter. The gripper opens all the way, so take your hands away at once: 3 seconds later the arm folds back to the rest pose and the gripper closes again. A Ctrl-C or `q` in that time holds it where it is.
- **If you do not press Enter there** within two minutes, the arm folds up with the gripper still shut. A Ctrl-C at the question only skips the question: the arm still folds 3 seconds later, unless you press again.

```bash
roboglot run --goal "draw a circle on the paper in front of you" --robot arm-01 --by-hand
```

<details>
<summary>What --by-hand needs, what it checks, and when it leaves the arm limp</summary>

- **What it needs.** A terminal, because somebody has to press Enter, and the rest pose from step 6. That pose is the one place `--by-hand` lets go, because an arm released anywhere else falls.
- **Why to lift it out of the fold first.** A fold that lies past the travel step 3 recorded is let go of at the edge of that travel, and is free to settle back past it.
- **What your Enter does.** Roboglot writes the pose you left as the goal, puts torque back on, and reads the joints again to check nothing sagged.
- **When a joint is outside its travel,** whether you placed it there or never lifted it out of the fold, Roboglot names the joint and its travel. The gripper does not open, and neither question about a missed fold is asked. The run ends saying the arm is in your hands, or that it is already at its rest pose where it never left it.
- **On an arm** it has run in [E119](docs/examples/lerobot/e119/README.md).

</details>

**Give it a picture.** `--image` hands a file to the task itself. The pilot gets it on its first turn and keeps it in front of it for the whole run. The flag has been exercised against `lerobot:mock` and in the test suite, and not yet on a real arm.

```bash
roboglot run --goal "draw what is in the picture" --robot arm-01 --image sketch.png
```

<details>
<summary>Which pilots take a picture, and how it differs from a camera frame</summary>

- **The pilot has to take images.** `roboglot list-models` marks the LLMs that take no frames, and a local LLM needs `--vision`.
- **The flag repeats,** so a run can carry several pictures, each labelled with its file's own name.
- **It is not what the robot can see.** A camera frame is perception: it arrives again every step and shows the room as it is now. A task picture never changes, and is what the task is about.

</details>

**Put the two together** to draw: you set the arm down holding a pen where the paper is, and the LLM is looking at the sketch it has to copy.

```bash
roboglot run --goal "draw what is in the picture" --robot arm-01 --image sketch.png --by-hand
```

**Put a decision LLM in front of the pilot.** It answers the turns that are a choice, and every joint angle is still the pilot's ([Decision LLMs](#decision-llms)). It changes none of the ten steps, and in `shadow` mode nothing about the run: the record says whether it is worth switching on for your bench.

```bash
roboglot run arm-grip-check --robot arm-01 --by-hand --decision-llm jev --decision-mode shadow
```

**How much of this path an arm has walked.** The recording above took it without step 5, which existed and was not used, and step 6, which is newer, as `--by-hand` and `--image` are. Both steps were taken on the same arm on 2026-09-23, and it [could not reach its rest pose](#what-has-run-on-a-real-robot-and-what-has-not). Walk all ten and you are the second person down this path, so what differs on your bench is the part worth writing down.

[docs/adapters/lerobot/first-run.md](docs/adapters/lerobot/first-run.md) is the long way round the same path: every refusal you can hit and what it means, the safety checks worth running before a wave, what the camera can and cannot see with each kind of pilot, and [what to report](docs/adapters/lerobot/first-run.md#14-what-to-report) afterwards. Nothing moves until step 10 of [the hardware checklist](docs/adapters/lerobot/hardware-checklist.md).

### From Claude, over MCP

The LLM you are chatting with is the pilot, so there is no `--llm`. Most of the ten steps stay:

- **Step 1 needs no pilot extra,** so it is `uv pip install "roboglot[lerobot]"` on its own.
- **Step 2 goes away.** Roboglot picks no LLM in this mode and reads no key.
- **Steps 3 to 8 are the same,** because they are about the body.
- **Steps 9 and 10 become one.** Point your client at the arm, then ask it in the chat.

Before the first session:

- **Starting the server moves the arm.** Connecting drives it to the rest pose from step 6, and the server refuses to start at all if the arm cannot get there. Have the arm lying in its fold, and nobody in reach, when a client spawns it.
- **There is no Ctrl-C.** Between verbs the brake is asking for `stop`, and during one it is the power switch.

In Claude Code it is one command, which names the `roboglot` inside the venv from step 1 by its absolute path:

```bash
claude mcp add arm -- D:\Development\lerobot-test\.venv\Scripts\roboglot.exe serve-mcp --robot arm-01
```

<details>
<summary>macOS and Linux, Claude Desktop, and why not uvx</summary>

- **The path above is a Windows one.** Elsewhere it is the same venv's `bin/roboglot`.
- **Claude Desktop** takes the same command and arguments in `claude_desktop_config.json`, under Settings, then Developer, then Edit Config. It wants a full restart of the app afterwards.
- **Use the venv rather than `uvx`,** which builds a second environment on whichever interpreter it picks. Where that is not Python 3.12 or 3.13 the extra brings no LeRobot, silently, and you get a server with no arm backend in it.

</details>

Nine `robot_*` tools appear, behind the executor every run has: the same allowlist, budgets, feasibility verdict before anything moves, and refusal of a joint goal outside the range your calibration recorded. Unlike in a `--goal` run, you choose each verb and each number yourself. You can ask for one verb and stop, and ask a real arm for a camera frame on purpose. A call typed at `roboglot drive` does both too.

**No MCP session has yet driven a real arm.** [Part 2 of docs/adapters/lerobot/first-run.md](docs/adapters/lerobot/first-run.md#part-2-from-claude-over-mcp) is that path in fifteen steps, the half of the page with the least behind it. It has both clients configured, what each tool answers, what every refusal means, and which moments move the arm without anybody asking.

### What happened in that run

On 2026-09-15 a real arm got one sentence and an LLM, and waved. The LLM read the arm, judged the task feasible, raised the forearm, rolled the wrist four times, returned it and stopped. That took ten calls and 78.8 seconds, and most of it was waiting for the LLM. The raised arm ran off the top of the camera's picture, and the LLM said so rather than claiming a wave it could not see. When the run ended the arm fell, because this was before the rest pose existed.

The command, as it was typed on the laptop in the recording:

```bash
roboglot run --goal "Wave to the camera with an extended arm" --robot lerobot:real --address COM3 --camera-url "opencv://2" --llm openai:gpt-6-astra --max-steps 10
```

No task file, no registered name, no rest pose. Roboglot refuses that command today, because a real arm with no rest pose has nothing to fold to when its run ends.

<details>
<summary>What the LLM was told: its verbs, its memory and its prompt</summary>

- **Its verbs.** `--goal` writes a contract on the spot. It allowed the arm's own five verbs, `gripper`, `move_joints`, `place`, `report_state` and `stop`, plus the four the loop always offers, `assess_task`, `declare_success`, `declare_failure` and `remember`. Exactly one of them per turn, and anything else refused.
- **Its memory.** This was the last of twelve runs that afternoon, and in seven of them the LLM called `remember`. The memory Roboglot keeps per robot handed it the five distinct notes that survive deduplication, and how the last five of the eleven runs before it had ended, which is the whole of what it carries.
- **Its prompt.** About a third of the system prompt as it read that day, cut where marked, with the two lines that were wrong left in:

```text
You are the brain of a six-joint desktop robot arm with a parallel gripper (an SO-101 class
arm driven by LeRobot), bolted to a table. You are a high-level pilot: you choose ONE verb per
turn; the robot's own controllers handle the motion. Do not micro-manage.

## Rules (enforced by the executor — not optional)
- Call exactly one tool per turn. Never zero, never two.
- Only these verbs are allowed: gripper, move_joints, place, report_state, stop. Anything else is refused.
- Budgets: 40 steps, 5 minutes, 40 LLM calls. The run stops when any is hit.
- Before the first verb that moves the body, call `assess_task` with your verdict on whether
  this body can do this task at all, judged against its datasheet below: `feasible`,
  `infeasible` (the run ends, nothing moves) or `uncertain` (a human is asked). [...]

## Your body: what it can and cannot do
- Height: 0.53 m (estimate: one vendor's listing; reaching straight up)
- Actuated joints: 6 (official: the LeRobot SO-101 docs; five joints and a gripper)
- Payload: 0.5 kg (estimate: one vendor's listing)
- Not published: mass, reach. Decline any task that hinges on any of them.
- Each joint's travel in degrees, read from its own calibration, and the only goals Roboglot
  will send: shoulder_pan -120 to 120, shoulder_lift -84.2 to 84.2, elbow_flex -96.5 to 96.5,
  wrist_flex -103.2 to 103.2, wrist_roll -180 to 180, gripper 0 to 100.
Whatever the task says, this body cannot:
- go anywhere: it is bolted to a table and has no base
- feel what it holds: nothing reports grip force, so holding is inferred from the gripper
  stopping short of shut, which an empty hand that binds also does
[...]

## What you remember from earlier runs on this robot
- [2026-09-15] An extended-pose gesture reached shoulder_lift −40°, elbow_flex 24°, and
  wrist_flex 1° before wrist-roll waving; the available camera view did not show the whole
  arm to verify extension visually.
- [2026-09-15] A wrist-roll wave commanded alternately at +30° and −30° reached reported
  angles of +26–27° and −26–27°.
[... three more notes, and how the last five runs ended ...]

## Task file: goal — Wave to the camera with an extended arm

# Task
Wave to the camera with an extended arm

## Strategy
Use the available verbs. Look before you act (`observe` or `search_scan`), prefer composite
verbs like `go_to`, verify with a fresh frame, then `remember` one fact and declare success.
```

**Two more lines of it read differently now,** for reasons a later day on the bench found:

- **`Not published: mass, reach. Decline any task that hinges on any of them.`** It forbids an arm whose reach nobody published to reach for anything, and on 2026-09-23 it was one of the lines a run with a pen ended on. The line now tells the pilot to answer uncertain and name the figure rather than decline, and the arm's sheet publishes a reach of 0.4 m, an estimate summed from the link lengths in the maker's URDF ([docs/adapters/lerobot/README.md](docs/adapters/lerobot/README.md)).
- **The travel line** has a second sentence the LLM above never saw: a joint can read past its travel when it was folded or placed there with torque off, which is where a rest pose usually is, and goals are still limited to the travel. On 2026-09-23 the arm's fold lay past the travel of its shoulder, and three pilots gave a reading there, against a travel that left it out, as a reason not to move the arm at all ([A pose past the travel](docs/adapters/lerobot/README.md#a-pose-past-the-travel)).

</details>

<details>
<summary>The ten calls: what the LLM asked for and what the arm reached</summary>

LLM seconds is how long the LLM took to answer. Arm seconds is how long the verb then took on the arm.

| Call | Tool | What it asked for | What the arm reached | LLM s | Arm s |
|---|---|---|---|---|---|
| 1 | `report_state` | a reading before anything moves | folded: `shoulder_lift` -38.2°, `elbow_flex` 85.1°, torque on, hottest servo 37 °C | 8.2 | 0.0 |
| 2 | `assess_task` | `feasible`, for the reason below | nothing moves on this call | 7.0 | |
| 3 | `move_joints` | `shoulder_lift` -40°, `elbow_flex` 25°, `wrist_flex` 0° | -38.6°, 30.0°, 0.4°, in 32 commands over 4.1 s | 8.0 | 4.1 |
| 4 | `move_joints` | `wrist_roll` +30° | 28.0° | 6.9 | 1.2 |
| 5 | `move_joints` | `wrist_roll` -30° | -25.4° | 5.7 | 2.1 |
| 6 | `move_joints` | `wrist_roll` +30° | 25.4° | 5.1 | 2.0 |
| 7 | `move_joints` | `wrist_roll` -30° | -25.3° | 3.3 | 1.9 |
| 8 | `move_joints` | `wrist_roll` 0° | -4.2° | 5.1 | 0.9 |
| 9 | `stop` | hold it where it is | held | 5.8 | 0.0 |
| 10 | `declare_success` | the reason below | | 7.0 | |

</details>

<details>
<summary>The numbers: seconds, tokens, commands and temperature</summary>

- 78.8 seconds of run, after 10.3 seconds to open the serial port.
- Ten LLM calls, 3.3 to 8.2 seconds each, 62.1 seconds in all, which is 79% of the run. The arm moved for 12.2 seconds, which is 15%.
- 49,096 tokens in, 491 out, 22 of them reasoning, and not one word of prose: the LLM's only sentences in the whole run are the two below.
- Eight verbs, 97 commands to the arm, every one accepted. No gate fired, nothing was clipped to a joint limit, and no servo read above 37 °C.
- No `remember`, and rightly. Two of the five notes already in its prompt described this manoeuvre from earlier runs that afternoon, one giving the extended pose and one the wrist angles it would reach, and its last sentence says so.

</details>

**In its own words.** Both reasons, verbatim from the transcript:

```text
assess_task, feasible: An unloaded extended-arm gesture and wrist wave need no target reach
or lifting. The visible arm is empty, and the planned shoulder_lift -40°, elbow_flex 25°,
wrist_flex 0° and wrist_roll ±30° are inside the calibrated travel limits.

declare_success: Completed the extended-pose wrist wave: shoulder_lift reached -39°,
elbow_flex 30°, wrist_flex 0°, and wrist_roll alternated +28°, -25°, +25°, -25°. Returned
wrist_roll to -4° and stopped. The fresh camera shows the raised arm, but crops its upper end,
so full extension is supported by joint state rather than fully verified visually. This
strategy is already recorded in memory.
```

<p align="center">
  <img src="https://raw.githubusercontent.com/rokbenko/roboglot/main/docs/assets/lerobot-what-it-saw.png" alt="Three webcam frames from the run, side by side. Left: the arm folded on the bench with a person behind it holding a camera. Middle: the arm raised, its wrist and gripper cut off by the top edge of the frame. Right: after the stop, a hand entering from the right, palm open, waving back at the arm." width="760">
  <br>
  <sub><strong>What the pilot saw.</strong> Three of the ten frames the LLM was sent, 640x480 from one USB webcam at table height behind a calibration mat. From the third frame on, the arm it had just raised runs off the top of the picture, which is exactly what it reported. The hand in the last frame reached the LLM as pixels and never as a word: the detector that turns a frame into text called a blue figurine on a shelf a person on eight of the ten steps, and never saw anybody actually in the room.</sub>
</p>

**The honest half.** The LLM was always looking at where the arm had been, the detector saw a ball that was not there, and the prompt had two bugs, since fixed.

<details>
<summary>What went wrong: old frames, false detections and two bugs</summary>

- **Old frames.** Each frame was between 5.6 and 12.5 seconds old at the moment the LLM was handed it, about eight on average, and older still by the time the move it prompted had finished.
- **False detections.** On every step the colour detector reported a ball that was not there, and it put the small blue figurine it took for a person about 8.5 metres away. The LLM ignored all of it, and used the picture for exactly one thing: noticing that the raised arm was cropped.
- **An elbow short of its goal.** It asked for `elbow_flex` 25° and the arm settled at 30°, and it reported the 30.
- **A wrong budget in the prompt.** It said `Budgets: 40 steps` while the command and every observation said ten, because it was built from the task file's own contract rather than from the one the run was enforcing. Reading this transcript to write this section turned up this bug and the next.
- **Verbs the arm does not have.** The strategy paragraph told this arm to look with `observe` or `search_scan` and to prefer `go_to`. It has none of the three, and the allowlist at the top of the same prompt did not list them. The LLM worked around it by looking with `report_state`, which is not a thing to rely on.

</details>

<br>

## Why?

A modern robot is not short of skills. The Microduck's onboard controllers already balance it, walk, kick, sit and scoop with its beak, and Pollen Robotics, its maker, says its newest walking policy gets the duck back up after a fall. An arm picks with its own learned policy, a wheeled base drives. Each skill is the robot's own, trained, written or recorded, and works without any help from an LLM. What the robot lacks is any idea of **what those skills are for**.

```
Traditional control:   walk forward, turn left, walk, look down, scoop, ...   (you plan every step)
One robot:             "Pick up the ball."                                    (you state the goal)
A team of them:       "Pick up the ball."                                    (they also settle who does it)
```

Low level skills and high level goals are different layers. The robot knows the words, but it cannot hold a conversation. Roboglot is an open source attempt to connect the two: an LLM does the planning, and the robot's own controllers do the moving.

**The second gap opens with the second robot.** Every body speaks its own protocol, the arm's SDK, the cart's ZeroMQ host, the base's ROS topics, and has a different set of skills. So the robots you own end up commanded from as many terminals as there are robots, and none of them knows the others exist.

Roboglot is the layer between you and all of them, and between the robots themselves. You talk to each one under a name you choose, and one goal can go to several at once, whose pilots are told what the others are and what they can do.

<br>

## How it works (the simple version)

```mermaid
flowchart TD
    YOU["You<br/>“find the ball and kick it”"]
    LLM["LLM<br/>looks at the camera, the robot's state and the last result<br/>picks ONE of the robot's own skills (a verb) and its parameters"]
    Q["Roboglot<br/>checks the rules: allowed? task judged possible? budget left? needs confirmation?<br/>then runs the verb"]
    R["Robot<br/>executes the skill with its own controllers<br/>(walking, grasping and looking are not the LLM's job)"]
    O["Roboglot observes the result<br/>new camera frame, new state"]
    YOU --> LLM --> Q --> R --> O
    O -- "next verb, until done or impossible" --> LLM
```

The verbs the LLM can pick from are the robot's real, existing capabilities and nothing more. They come from its manifest, and a verb that is not in the manifest does not exist.

**The LLM does not steer either.** `go_to` is a small closed loop in plain Python that steers toward whatever the camera sees, ten times a second, without asking the LLM. The LLM says *"go to the ball"* and never *"turn 4° left"*. The same code steers a duck, a cart and a wheeled base, clamped to each manifest's speed limits. On a body with no locomotion, such as the arm, `go_to` does not exist at all.

**A team** is that same loop once per robot, all at once, with a bus between the pilots ([Team mode](#team-mode)).

<details>
<summary>The verbs of every robot, and when each one is there</summary>

| Kind | Verbs | What they are |
|---|---|---|
| Core | `observe` `report_state` `stop` `say` `move` `go_to` `search_scan` `approach_and` `map` `mark_place` `forget_place` `go_to_place` | on any robot whose manifest satisfies their requirements (a camera, a twist intent, a sound intent). The last four name the spots a robot stood on, list them and walk back to them, on one whose connection says where it is: a Microduck, a MOSS rover and a rosbridge base by their own odometry, and the mocks of all three ([docs/concepts/places.md](docs/concepts/places.md)) |
| Microduck | `sit` `stand` `stand_up` `kick` `grab` `gaze` `quack` `watch` | one each per behaviour the robot ships with, each an *intent* the robot's own controllers execute. `watch` is Roboglot's own reflex, told below |
| LeRobot arm | `move_joints` `gripper` `place` `pick` `manipulate` | an SO-101 class arm. `pick` and `manipulate` are each one skill intent the arm's own learned policy executes, confirm gated, and there when a run names a policy server with `--policy-url` and always on the mock, which scripts its own. `manipulate` hands the policy one short subtask and never says the task is done |
| rosbridge base | `introspect` | a wheeled base over ROS 2. It gets `move`, `stop` and `report_state`, plus `observe`, `go_to`, `search_scan` and `approach_and` once an image topic is configured. `introspect` asks the bridge what the body is: the topic list and the robot's own description, which is where its weight and its joint count come from |
| Open Duck Mini v2 | `gaze` `express` `quack` | a 42 cm biped. No `sit`, no `kick`, no `stand_up`: its runtime has no such skill, so the verb does not exist rather than being refused |
| XLeRobot | `move_joints` `gripper` | a dual-arm cart. The arm joints are a normalised -100..100 range, not degrees, and `gripper` takes a `side` because there are two of them |
| AlohaMini | `lift` `move_joints` `gripper` `home_arms` | two arms on a motorised lift. The arm verbs refuse until Roboglot's own host wrapper is running on the robot ([why](#connect-any-robot)) |
| ToddlerBot | `look` `stand` `perform` `grip` | a humanoid. `look` turns a two joint neck, and `search_scan` sweeps that head instead of turning the body. `stand` slews to the safe pose and is not a way up from a fall. `perform` plays only the keyframe motions the daemon actually loaded, and `grip` appears on the gripper builds, which carry two more motors |
| Huebot | `sit` `stand` `stand_up` `kick` `quack` | a 25 cm biped with the Microduck's verbs, because the shim its maker is writing is to answer the Microduck's protocol. `gaze` and `watch` are missing since that shim does not answer `robot.look` yet, and `grab` waits for its maker to say what `ground_pick` does on Huebot. `sit`, `stand` and `kick` are there only when the shim lists the skill each one sends ([docs/adapters/huebot/README.md](docs/adapters/huebot/README.md)) |
| MOSS | `drive_to` `explore` `pick_and_drop` `stow_arm` `collect_litter` | a small tracked rover that picks up litter. `drive_to` and `explore` hand a goal or a few minutes to MOSS's own planner and explorer, and `pick_and_drop` and `stow_arm` play the maker's fixed arm cycle, which reaches for nothing. `collect_litter` gives the rover to MOSS's own litter mission. It is the one `dangerous` verb, and it runs once per stack start ([docs/adapters/moss/README.md](docs/adapters/moss/README.md)) |
| Industrial arm on ROS 2 | `move_joints` | rehearsed only. `move_joints` sends one goal to every joint, at most at a tenth of each joint's rated speed at its fastest, and asks a person first every time. On `rosarm:mock` `--yes` may answer for them, and on `rosarm:ws` it does not. There is no gripper and no `pick`: Roboglot drives no tool, and it never powers, enables or un-brakes an arm ([docs/adapters/rosarm/README.md](docs/adapters/rosarm/README.md)) |
| Aliases | `get_frame` `walk_to` `walk` | the 0.3 names of `observe`, `go_to` and `move`. They keep working in every `.glot` file, and the older starter files still spell `go_to` as `walk_to` |
| Learned | *(none yet)* | [v2](#roadmap): policies registered like any other verb. The arm's `pick` and `manipulate` do run a learned policy, and they are the arm's own verbs rather than these ([docs/guides/policies.md](docs/guides/policies.md)) |

**The Microduck's `watch`** moves the head alone. It keeps something you describe in view for up to 30 seconds, by asking a [decision LLM](#decision-llms) that can see where it is in each camera frame. Roboglot's own arithmetic turns the head, so the decision LLM says where the thing is and never how far to turn ([ADR-0054](docs/adr/0054-a-reflex-may-look-through-a-decision-llm.md)). It is there only on a run started with `--decision-llm openai --decision-frames`, and on a real duck only through mediad's `/frame` ([docs/adapters/microduck/README.md](docs/adapters/microduck/README.md#watch-a-head-that-keeps-something-in-view)).

</details>

<br>

## Example

This is what a run leaves behind: an `open-duck-scout` run on the Open Duck Mini's mock, from its transcript (`runs/<timestamp>-open-duck-scout/transcript.jsonl`). The mock draws an orange ball for the duck's camera, so `go_to` has something to steer at. Every run opens the same way, with the pilot judging whether this body can do this task at all. Nothing that moves the duck runs until it has.

```jsonc
{"kind": "llm",  "step": 0, "tool_calls": [{"name": "assess_task", "arguments": {"verdict": "feasible", "reason": "scripted pilot: a rule has no judgement of the body, so it assumes the task fits"}}], "usage": {"input_tokens": 1658, "output_tokens": 16}}
{"kind": "assess", "step": 0, "verdict": "feasible", "reason": "scripted pilot: a rule has no judgement of the body, so it assumes the task fits"}
{"kind": "llm",  "step": 0, "tool_calls": [{"name": "go_to", "arguments": {"target": "ball", "stop_distance": 0.3}}]}
{"kind": "verb", "step": 1, "name": "go_to", "ok": true, "summary": "reached the ball: ~0.28 m away, bearing +0°", "data": {"distance_m": 0.278, "bearing_deg": 0.0, "ticks": 53}}
{"kind": "llm",  "step": 1, "tool_calls": [{"name": "say", "arguments": {"text": "ball at 0 degrees left, about 0.3 m"}}]}
{"kind": "verb", "step": 2, "name": "say", "ok": true, "summary": "said 'ball at 0 degrees left, about 0.3 m' as [chirp]"}
{"kind": "llm",  "step": 2, "tool_calls": [{"name": "declare_success", "arguments": {"reason": "walked up and reported"}}]}
```

This one is the scripted pilot, so `llm_id` says so, the verdict says a rule has no judgement of a body, and `usage` is an estimate from character counts (no tokenizer). A real provider records the API's own counts, and weighs the task against the datasheet in its prompt.

The same thing as a conversation, through MCP in Claude Code or Claude Desktop:

> **You:** List the duck's verbs, then find the ball, walk up to it and say where it is.
> **Claude:** *(calls `robot_list_verbs`, `robot_observe`, `robot_assess_task("feasible")`, `robot_run_verb("go_to")`, `robot_say`)* Done. I walked up to the ball and said where it is.

And the same shape with two robots, from the `team.jsonl` of a `team-hello` run: the duck's mock and the arm's, one pilot each, on wall clock. Nothing here moves a joint, on purpose: this is the smallest honest test that two pilots in two different bodies can find each other and exchange a fact.

<details>
<summary>A duck and an arm say hello, as the bus recorded it</summary>

```jsonc
{"t": 0.94, "kind": "bus", "msg": {"src": "duck", "kind": "TALK", "to": null, "text": "duck here and ready; say hello back"}}
{"t": 1.048, "kind": "bus", "msg": {"src": "arm", "kind": "TALK", "to": null, "text": "arm here and ready; say hello back"}}
{"t": 1.145, "kind": "member_end", "robot": "arm", "outcome": "success", "reason": "said hello and heard back from duck", "llm_calls": 3}
{"t": 1.147, "kind": "bus", "msg": {"src": "team", "kind": "TALK", "to": null, "text": "arm declared success: said hello and heard back from duck"}}
{"t": 1.309, "kind": "member_end", "robot": "duck", "outcome": "success", "reason": "said hello and heard back from arm", "llm_calls": 4}
{"t": 1.31, "kind": "bus", "msg": {"src": "team", "kind": "TALK", "to": null, "text": "duck declared success: said hello and heard back from arm"}}
{"t": 1.318, "kind": "team_end", "outcome": "success", "reason": "every member declared success: duck, arm", "messages": 2, "llm_calls": 7}
```

[`tell`](#team-mode) put the first two lines on the bus. Each member then declared for itself, and each time the runner put a line of its own there as `team` to tell the other. This is the scripted pilot again, so the sentences are a rule's and not an LLM's.

</details>

<br>

## Which robots work

Ten robots have an adapter. **Exactly one of the ten has driven the real robot, an SO-101 arm, first on 2026-09-15.** For the other nine the honest question is still how much of the path to a first run is tested, which the marks below say:

- ✅ has run a whole task on its [mock](#no-robot-yet-try-it-in-60-seconds), which stands in for the whole robot.
- 🧪 is code that reaches a real robot and has never met one. It has run against a **fake**, which stands in for what Roboglot's real connection talks to. After the mark, **daemon** says everything except the robot is exercised, and **names** that the names Roboglot uses were read from upstream source.
- 🤖 has moved the real robot, on a day that is written down.
- 📄 is described and not driven.

<details>
<summary>The four marks in full</summary>

<!-- generated: tiers, by scripts/adapters_docs.py from roboglot/adapters/catalogue.py. Change a row there and run the script, not this table. -->

| Tier | What it means |
|---|---|
| 🤖 **verified** | The real robot has moved under Roboglot at least once, on a day and a build that are written down, with what went wrong beside what worked. `roboglot list-adapters` names who ran it and the first day it did. One backend carries this mark, `lerobot:real`, and [the README's table of robots](#which-robots-work) says **hardware** beside it |
| 🧪 **bound** | Code that reaches a real robot and has never met one. A new one enters only with a named owner and a date for its first hardware run ([ADR-0076](docs/adr/0076-every-backend-has-a-tier-and-bound-code-names-its-owner.md)), or as described and refused until both are named. `roboglot list-adapters` names them, or says `grandfathered 0.33.0` where the code was here before that rule and nobody has promised a run. There are two kinds, and [the README's table of robots](#which-robots-work) says which each one is. **Daemon**: the wire protocol runs end to end against the real on-robot daemon over loopback in CI, so everything except the robot is exercised. **Names**: every upstream name was read from upstream source at a pinned commit and exercised against fakes, and it has never connected to anything real |
| ✅ **rehearsed** | Runs a whole task with no robot, on its mock: every verb runs offline against a scripted double, in the test suite and from the command line. A mock shows the contract and the gates working and nothing about the body |
| 📄 **described** | A body Roboglot lists and reasons about and drives no part of: one file of its maker's published figures, with a source for each. [Described bodies](docs/adapters/status.md#described-bodies) lists them. One backend is described too, `rosarm:ws`: bound code with no owner yet, so it refuses to start until somebody names a date for its first hardware run ([ADR-0078](docs/adr/0078-an-industrial-arm-is-moved-one-confirmed-goal-at-a-time.md)) |

<!-- end generated: tiers -->

</details>

### The ten robots

Each has two rows, its mock and the real one. Its name links to its page, and [Installation](#installation) has the extra that brings it. `roboglot list-adapters` prints all ten whatever you installed, and marks the ones this machine cannot run, whether the adapter is missing or the library its real backend needs.

| Robot | `--robot` | The body | How far it has got |
|---|---|---|---|
| **[Microduck](docs/adapters/microduck/README.md)** | `microduck:mock` | a 25 cm, 800 g biped from [Pollen Robotics](https://pollen-robotics.com/microduck/) | ✅ mock |
| | `microduck:jsonrpc` | the real one, over `robotd` | 🧪 names. Early pre-orders arrive around Christmas 2026, later orders in four to six months ([checklist](docs/adapters/microduck/hardware-checklist.md)) |
| **[Open Duck Mini v2](docs/adapters/open_duck/README.md)** | `open_duck:mock` | a 42 cm [biped](https://github.com/apirrone/Open_Duck_Mini) you can 3D print and build yourself | ✅ mock |
| | `open_duck:bridge` | the real one, through a daemon Roboglot ships for its Raspberry Pi | 🧪 daemon. **The nearest of the nine to a first run of its own**, because the hardware is buildable today ([checklist](docs/adapters/open_duck/hardware-checklist.md)) |
| **[LeRobot arm](docs/adapters/lerobot/README.md)** | `lerobot:mock` | an SO-101 class desktop arm | ✅ mock |
| | `lerobot:real` | the real one, through LeRobot | 🤖 hardware, first on 2026-09-15 ([every day, and what went wrong](#what-has-run-on-a-real-robot-and-what-has-not)), on Python 3.12 or 3.13 ([Quickstart](#quickstart-a-lerobot-so-101-arm), [first run](docs/adapters/lerobot/first-run.md), [checklist](docs/adapters/lerobot/hardware-checklist.md)) |
| **[Any ROS base](docs/adapters/rosbridge/README.md)** | `rosbridge:mock` | any wheeled base that takes a Twist | ✅ mock |
| | `rosbridge:ws` | the real one, over `rosbridge_server` | 🧪 names |
| **[XLeRobot](docs/adapters/xlerobot/README.md)** | `xlerobot:mock` | a dual-arm mobile manipulator on an IKEA cart, about $660 to build | ✅ mock |
| | `xlerobot:zmq` | the real one, over the ZeroMQ host it already ships | 🧪 names. The whole wire format is exercised against a fake host over loopback ([checklist](docs/adapters/xlerobot/hardware-checklist.md)) |
| **[AlohaMini](docs/adapters/alohamini/README.md)** | `alohamini:mock` | two arms on a lift, on a wheeled base | ✅ mock |
| | `alohamini:zmq` | the real one, over the ZeroMQ host it already ships | 🧪 names. The wire is exercised against a fake host over loopback ([checklist](docs/adapters/alohamini/hardware-checklist.md)) |
| **[ToddlerBot](docs/adapters/toddlerbot/README.md)** | `toddlerbot:mock` | a small open source humanoid you can build | ✅ mock |
| | `toddlerbot:bridge` | the real one, through a daemon Roboglot ships for it | 🧪 daemon: the protocol and the daemon's own safety machinery exercised against a fake body over loopback ([checklist](docs/adapters/toddlerbot/hardware-checklist.md)) |
| **[Huebot](docs/adapters/huebot/README.md)** | `huebot:mock` | a 25 cm [biped](https://ce-net.com/huebot) from Leif Rydenfalk, with behaviour code of its own, a camera, a distance sensor and an LED face | ✅ mock |
| | `huebot:jsonrpc` | the real one, over a shim its maker is writing for it | 🧪 names. Exercised against a fake shim over loopback, and nobody has seen the real one ([what it must answer](docs/adapters/huebot/README.md#what-huebots-shim-must-answer)). Its maker's page says every kit order ships before Christmas ([checklist](docs/adapters/huebot/hardware-checklist.md)) |
| **[MOSS](docs/adapters/moss/README.md)** | `moss:mock` | a small tracked [rover](https://github.com/metrox-eth/moss) that picks up litter, with an arm that drops what it picks into a bin on top | ✅ mock |
| | `moss:cockpit` | the real one, over its own cockpit and a bridge Roboglot ships for the rover | 🧪 names. Nothing has run on a rover ([checklist](docs/adapters/moss/hardware-checklist.md)) |
| **[Industrial arm on ROS 2](docs/adapters/rosarm/README.md)** | `rosarm:mock` | a Universal Robots UR5e, a KUKA LBR iisy 3 R760, a KUKA LBR iiwa 7 R800 or a Yaskawa MotoMini, chosen with `--robot-type` | ✅ mock: the real transport over a fake rosbridge and a fake of each arm's driver, written from reading its source. `rosarm-lookout` and a confirmed wave run on all four |
| | `rosarm:ws` | the real one, through its ROS 2 driver and `rosbridge_server` | 📄 described: bound code that refuses at `make()` and at `roboglot robot add` until somebody names an owner and a date for its first hardware run. No job has run it against a real controller either ([status](docs/adapters/rosarm/README.md#status)) |

**The Microduck is the robot Roboglot started on**, independently and unofficially. It is open source and about $399, with fifteen small servos, a camera in its head, a depth sensor, a speaker and an onboard computer. It already knows how to walk, turn, kick, scoop something off the floor, look around and quack, at 50 Hz on its own hardware.

### What has run on a real robot, and what has not

One real robot has, the SO-101 arm:

<!-- generated: arm-history, by scripts/hardware_docs.py from ARM_BENCH in roboglot/adapters/catalogue.py. Change a row there and run the script, not this block. -->

An SO-101 has run Roboglot on 8 days on record: 2026-09-15 on 0.9.0, 2026-09-23 on 0.12.0, 2026-11-04 on 0.31.1, 2026-11-06 on 0.31.3, 2026-11-10 on 0.33.0 and 0.34.0, and 2026-11-11, 2026-11-13 and 2026-11-14 on 0.34.0. LeRobot was 0.6.1 under Roboglot 0.9.0 to 0.33.0 and 0.7.0 under Roboglot 0.34.0. The runs of 21 [examples](docs/examples/lerobot/README.md) on those days have a log.

<!-- end generated: arm-history -->

**The first day, 2026-09-15.** `lerobot-lookout` ran, and twelve free-form `--goal` runs in one afternoon, piloted by OpenAI's `gpt-6-astra`.

- **What the arm did.** It waved its wrist about ±27° and reached out with its shoulder and elbow. It opened and closed its gripper, and once mimed a duck quacking with it. The recording at the top of this page is the last of the twelve ([call by call](#what-happened-in-that-run)).
- **It fell at the end of every run.** It was held up by torque alone, and LeRobot drops torque when it disconnects. [The rest pose](#where-an-arm-rests) was written afterwards to stop that.
- **The camera framed the gripper and cropped the raised arm.** So the LLM checked its own waves against joint readings rather than against the picture.

**The rest pose meets the arm, 2026-09-23.** The same arm, registered as `arm-01` with a rest pose recorded, took 26 runs, piloted by OpenAI's `gpt-6-sol` and `gpt-6-astra`.

- **It could not reach its rest pose.** Its calibration had never seen the shoulder folded all the way back, so the fold lay about 20 degrees past the travel it recorded.
- **19 of the 26 runs never moved the arm at a pilot's request.**
- **Of what Roboglot changed in answer**, an arm has since folded to a rest pose it could reach and been placed by hand ([E119](docs/examples/lerobot/e119/README.md)), and a release has folded it before letting go ([E171](docs/examples/lerobot/e171/README.md)). The second fold after a miss and a connect tried again have run ([E172](docs/examples/lerobot/e172/README.md)), and so have both questions about a missed fold ([E173](docs/examples/lerobot/e173/README.md)). A fold past the travel has not run on an arm yet.

**Nobody has yet measured** what a joint reads after ten minutes of work, whether a verb's stall is caught on purpose, or whether 5° an action felt right in the room. Nor whether the band that infers `holding` from a gripper stopping short is right. A thin pen left the jaws below it in [E119](docs/examples/lerobot/e119/README.md), and anything thicker is unmeasured.

<details>
<summary>Both days in detail: the setup, the poses, the runs that aborted</summary>

- **The setup on 2026-09-15.** An SO-101 follower arm on a Windows 11 laptop, with Python 3.12.12, lerobot 0.6.1 and Roboglot 0.9.0. It was reached as `--robot lerobot:real --address COM3`, with no registered name. The camera was a USB webcam at `opencv://2`, 640x480.
- **The extended poses** it held were at `shoulder_lift` -39 and `elbow_flex` 24 to 30.
- **Two aborts that day.** One dry run aborted on a single heartbeat `TimeoutError` that never came back. Another aborted because the pilot answered `uncertain` and the human said no.
- **The 26 runs on 2026-09-23** were on Roboglot 0.12.0. Of these, 23 ran ten task files written for that afternoon, which now sit among the 246 in [docs/examples/lerobot/](docs/examples/lerobot/README.md). The other three were goals typed on the line.
- **What the fold past the travel did that day.** Runs aborted before their first LLM call, every run that got to its end kept torque on, and the stop at the end of a run hauled the folded shoulder up out of its fold. The power switch was the only way to put down an arm a run had left holding itself up ([ADR-0045](docs/adr/0045-a-rest-pose-the-calibration-cannot-reach.md), [The torque rule](docs/adapters/lerobot/README.md#the-torque-rule)).

</details>

**The other nine bodies have not met hardware.** Their real backends speak names read from upstream source at a pinned commit, and have only ever talked to fakes, MOSS's to its maker's cockpit in demo mode as well:

- **Open Duck Mini and ToddlerBot.** Those fakes are the daemons Roboglot itself ships for the robot, exercised over loopback, so there only the body is untested.
- **MOSS.** The bridge is Roboglot's own too, exercised over loopback in its fake mode, beside a fake of MOSS's cockpit. Roboglot's client has also run against MOSS's own cockpit in its demo mode, on Windows and on Linux.

**Described bodies.** Beyond the ten, Roboglot describes robots it drives no part of, such as a Unitree B2 and a Franka Research 3. Each is one file of its maker's published figures, with a source and the day it was read beside every one, and nothing here has checked a figure against a robot ([ADR-0077](docs/adr/0077-a-body-roboglot-only-describes-is-one-yaml-in-the-core.md)).

<details>
<summary>What a described body is for, which there are, and how one joins</summary>

- **What it is for.** Reach it as `--robot described:unitree-b2`, register it, read its datasheet, have a pilot judge a task against it and plan with it in a team. Its only verbs are `report_state` and `stop`, and its pilot is told before any figure that the body moves only if someone else moves it.
- **Which there are.** [docs/adapters/status.md](docs/adapters/status.md#described-bodies) lists every one with its numbers. Four of them, the UR5e, the two KUKA LBRs and the MotoMini, are also the arms `rosarm:mock` rehearses, from the same files. The next one joins as one file of figures and its name on a list ([CONTRIBUTING.md](CONTRIBUTING.md#add-a-described-body)).

</details>

**If you own one of these, the Open Duck Mini is where help is worth the most.** It is a body a stranger can build from scratch, and the duck itself is the only part left untested. [docs/adapters/open_duck/hardware-checklist.md](docs/adapters/open_duck/hardware-checklist.md) is the order to try it in, feet off the ground until step 10.

**If you own an SO-101, the [Quickstart](#quickstart-a-lerobot-so-101-arm) is the path,** from an empty laptop to the arm waving, because LeRobot is a `pip install` and Roboglot ships no daemon for the arm. It is the one path here somebody has walked to the end, on the machine that wrote it, though [without two of its steps](#from-the-terminal). For someone who already drives this arm, [docs/adapters/lerobot/README.md](docs/adapters/lerobot/README.md) says what Roboglot adds, what it deliberately does not touch, and what to do when it refuses.

<br>

## Which models work

Twelve cloud vendors work over their APIs, and LLMs work on your own machine too. A run has up to three models in it, and only the first is required:

- **A pilot LLM** plans, calls the robot's verbs and judges the result. Two have flown a real robot, both OpenAI's and both on the SO-101 arm.
- **A decision LLM**, optional, sits in front of the pilot and answers the turns that are a choice. None has answered a real robot.
- **A learned policy**, on the SO-101 arm only, drives the arm for one short segment at a time. None has driven the real arm.

`roboglot list-models` prints every pilot LLM Roboglot knows, and with `--kind decision` or `--kind policy` the other two. [docs/models/](docs/models/README.md) has the same rows, what each one needs and who makes it, rendered from the code that decides what Roboglot takes.

<details>
<summary>The three side by side, and how far each has got</summary>

<!-- generated: readme-roles, by scripts/models_docs.py from the three catalogues and ARM_BENCH. Change a row there and run the script, not this table. -->

| Role | Named with | What it does | What Roboglot names | How far it has got |
|---|---|---|---|---|
| **Pilot LLM**, required | `--llm VENDOR[:LLM]` | reads the robot's manifest, plans, calls its verbs one turn at a time and judges the result | 122 LLM ids from twelve cloud vendors, more through OpenRouter, and any LLM your own Ollama, vLLM, llama.cpp or LM Studio serves | 🤖 two LLMs have flown the SO-101 arm, `openai:gpt-6-astra` first on 2026-09-15 and `openai:gpt-6-sol` first on 2026-09-23. No OpenRouter LLM has answered a real Roboglot request |
| **Decision LLM**, optional | `--decision-llm NAME[:LLM]` | answers the turns that are a choice among calls the body already has, with a probability, and writes nothing | seven decision LLMs, hosted or your own | 🧪 stand-ins only. None has answered a real robot |
| **Learned policy**, the SO-101 arm only | `--policy-url`, to `roboglot policy serve` or to an endpoint as `hf:NAME` | drives the arm for one `manipulate` or `pick` segment, at the arm's rate, with every goal held to its travel | six LeRobot policy types from the Hub, five of them VLAs: ACT, SmolVLA, Pi0.5, Pi0, X-VLA and GR00T N1.7 | 🧪 a trained ACT from the Hub has answered Roboglot's own client from a laptop's CPU, and none has driven the real arm |

<!-- end generated: readme-roles -->

</details>

### Pilot LLMs

Install the vendor's extra, set its key and name it with `--llm`. For Claude those are `roboglot[anthropic]`, `ANTHROPIC_API_KEY` and `--llm anthropic`. An LLM on your own machine, such as `--llm ollama`, takes `roboglot[openai]` and no key. Over MCP `roboglot serve-mcp` selects no LLM, because the chat client's own is the pilot ([docs/guides/mcp.md](docs/guides/mcp.md)).

<details>
<summary>Every provider: its extra, its key and the line that runs it</summary>

<!-- generated: readme-pilots, by scripts/models_docs.py from roboglot/agent/providers/factory.py and local.py. Change a row there and run the script, not this table. -->

| Provider | Extra | Key | Run |
|---|---|---|---|
| Claude | `roboglot[anthropic]` | `ANTHROPIC_API_KEY` | `uvx --from "roboglot[microduck,anthropic]" roboglot run hello-world --llm anthropic` |
| OpenAI | `roboglot[openai]` | `OPENAI_API_KEY` | `uvx --from "roboglot[microduck,openai]" roboglot run hello-world --llm openai` |
| Gemini | `roboglot[gemini]` | `GEMINI_API_KEY`, or `GOOGLE_API_KEY` | `uvx --from "roboglot[microduck,gemini]" roboglot run hello-world --llm gemini` |
| Grok | `roboglot[grok]` | `XAI_API_KEY` | `uvx --from "roboglot[microduck,grok]" roboglot run hello-world --llm grok` |
| Mistral | `roboglot[mistral]` | `MISTRAL_API_KEY` | `uvx --from "roboglot[microduck,mistral]" roboglot run hello-world --llm mistral` |
| DeepSeek | `roboglot[deepseek]` | `DEEPSEEK_API_KEY` | `uvx --from "roboglot[microduck,deepseek]" roboglot run hello-world --llm deepseek` |
| Cohere | `roboglot[cohere]` | `COHERE_API_KEY`, or `CO_API_KEY` | `uvx --from "roboglot[microduck,cohere]" roboglot run hello-world --llm cohere` |
| Qwen | `roboglot[qwen]` | `DASHSCOPE_API_KEY` | `uvx --from "roboglot[microduck,qwen]" roboglot run hello-world --llm qwen` |
| Kimi | `roboglot[kimi]` | `MOONSHOT_API_KEY` | `uvx --from "roboglot[microduck,kimi]" roboglot run hello-world --llm kimi` |
| GLM | `roboglot[glm]` | `ZAI_API_KEY` | `uvx --from "roboglot[microduck,glm]" roboglot run hello-world --llm glm` |
| Meta | `roboglot[meta]` | `META_API_KEY`, or `MODEL_API_KEY` | `uvx --from "roboglot[microduck,meta]" roboglot run hello-world --llm meta` |
| OpenRouter | `roboglot[openrouter]` | `OPENROUTER_API_KEY` | `uvx --from "roboglot[microduck,openrouter]" roboglot run hello-world --llm openrouter` |
| fake (scripted) | none | none | `uvx --from "roboglot[microduck]" roboglot run hello-world --llm fake` |
| Ollama (local) | `roboglot[openai]` | `LOCAL_API_KEY`, or none | `uvx --from "roboglot[microduck,openai]" roboglot run hello-world --llm ollama:qwen3:8b` |
| vLLM (local) | `roboglot[openai]` | `LOCAL_API_KEY`, or none | `uvx --from "roboglot[microduck,openai]" roboglot run hello-world --llm vllm:Qwen/Qwen3-8B` |
| llama.cpp (local) | `roboglot[openai]` | `LOCAL_API_KEY`, or none | `uvx --from "roboglot[microduck,openai]" roboglot run hello-world --llm llamacpp` |
| LM Studio (local) | `roboglot[openai]` | `LOCAL_API_KEY`, or none | `uvx --from "roboglot[microduck,openai]" roboglot run hello-world --llm lmstudio` |
| any OpenAI compatible server | `roboglot[openai]` | `LOCAL_API_KEY`, or none | `uvx --from "roboglot[microduck,openai]" roboglot run hello-world --llm local --base-url http://host:8000/v1` |

<!-- end generated: readme-pilots -->

Every row above runs on the Microduck's mock, because `roboglot[microduck]` is the one body those lines install and `hello-world` names no robot of its own ([what a run does then](#configuration)). `roboglot[anthropic]` alone gives you a brain and no body at all.

</details>

**What the pilot sees.** A cloud LLM that takes an image sees the camera frame. Local LLMs get what the detector found, as text, and the frame too with `--vision`.

<details>
<summary>Frames or text for each LLM, and what several cameras cost</summary>

- **No image input.** Where a vendor does not document it, `roboglot list-models` marks that LLM `no frames` and Roboglot sends it the detections as text instead. `--vision` overrides the mark too.
- **OpenRouter.** An id Roboglot does not carry gets the frame when OpenRouter's LLM list says it takes images, and the detections as text when it does not.
- **Text on purpose.** `--no-vision` is for a vision LLM you would rather send text to. The scripted pilot only reads the detection summary.
- **Several cameras.** A body that reads several sends every frame each step, each one labelled with the camera's own name. That works on Claude, both OpenAI APIs, Gemini and any OpenAI compatible local server with `--vision` on. A local server or an LLM that takes one image per message needs a single `--camera-url`.
- **What that costs.** Only the last two exchanges keep their images, so two cameras is four pictures in every request rather than two. It is up to eighteen on `--llm anthropic` with one of the Claude LLMs that bind their thinking (Opus 5.5, Fable 5.2, Sonnet 5.5, Haiku 5.5 and Fable 5.1). Their old frames are trimmed every eight exchanges rather than on every one, so up to the last nine on those keep their images.

</details>

Local setup, tool calling flags per server and what to expect from small LLMs: [docs/guides/local-llms.md](docs/guides/local-llms.md).

### Decision LLMs

An LLM is the pilot on every run but a scripted one. `--decision-llm` puts a second kind of LLM in front of it, off unless you name one. Try one in shadow first, where it is asked every turn and changes nothing, and the run's record says what it would have answered:

```bash
roboglot run arm-grip-check --robot lerobot:mock --llm openai --decision-llm jev --decision-mode shadow
```

- **What it does.** It writes no text. It scores a fixed set of options against a state and returns one, with a probability for each. So with `--decision-mode on` it answers the turns that are a choice among calls the robot already has, and can no more write a joint angle than a thermometer can. Every pose, every sentence and every feasibility verdict stays the pilot's, and it cannot end a run. It is sent text only, unless a run passes `--decision-frames`.
- **It is not a pilot LLM** and cannot pilot a robot on its own, so it is not in the pilots' table and `--llm` does not take one.
- **Which there are.** Seven. `jev`, TypeSafe's, was the first, and it and `openai`, OpenAI's Decisions API, are hosted by their makers. `kev`, `openjev` and `opendecision` are open servers you run yourself, `local` is any other server that speaks the same wire format, and `laya` is a checkpoint loaded into Roboglot's own process.
- **How far it has got.** It is new. Roboglot's client for it is tested against a stub, and has never run against any decision LLM's real API or checkpoint, hosted or self-hosted, nor on hardware. Of the four confidence floors it gates on, two are numbers TypeSafe publish and two are Roboglot's own, all four shaped around Jev and inherited unmeasured by every other one.

Each has a page of its own ([docs/guides/decision-llms/README.md](docs/guides/decision-llms/README.md)), and each one's key, extra, address and rate are in [docs/models/decision-llms.md](docs/models/decision-llms.md).

### Learned policies and VLAs

On the SO-101 arm a learned policy from Hugging Face's Hub can drive one short segment at a time. A VLA is a policy that is told the subtask in words. Roboglot's own policy server, `roboglot policy serve`, runs it in a process of its own and never in the one that owns the arm's serial bus. That is on the laptop, on a GPU you rent and tunnel to, or on a Hugging Face Inference Endpoint, a GPU that Roboglot starts for you and Hugging Face bills by the hour.

```bash
uv pip install "roboglot[lerobot-vla]"                                      # where the policy runs, Python 3.12 or 3.13
roboglot policy serve --policy OWNER/NAME@REVISION                          # on this machine, or on a GPU you rent
roboglot policy endpoint up arm --policy OWNER/NAME@REVISION                # or on a Hugging Face GPU, by the hour
roboglot run task.glot --robot arm-01 --llm openai --policy-url hf:arm      # the arm, its segments from the endpoint
```

**The bill.** The endpoint asks before it bills, waits until the server answers and pauses itself when it fails. `roboglot policy endpoint pause arm` stops the bill, and `list` and `delete` say what this machine started and remove it. Roboglot has never created one: it has run against the test suite's stand-ins alone.

<details>
<summary>Which families it serves, which it refuses, and why Hugging Face</summary>

It serves ACT, SmolVLA, Physical Intelligence's pi05 and pi0, X-VLA in the arm's own joints and NVIDIA's GR00T N1.7, all as LeRobot's checkpoints on the Hub. Each family's code is read before it is served, and the rest is refused before a byte of weights is fetched. It refuses pi0-FAST, whose policy runs its tokenizer's code from the Hub. Hugging Face is Roboglot's answer because no vendor serves many VLAs per call the way OpenRouter serves many LLMs.

</details>

What each family needs, its licence, where it runs and what is not served and why are in [docs/models/vlas.md](docs/models/vlas.md), and setting one up is [docs/guides/policies.md](docs/guides/policies.md).

<br>

## Status

Version 0.34, one real arm and mocks for the rest. No team, no learned policy and no decision LLM has run on hardware, no local LLM on this project's machine, and nothing of Robot Passport on a Jetson. In the table ✅ says what is built and tested, and 🧪 how much has met the real thing.

<details>
<summary>Every piece, and how far each has actually been exercised</summary>

| Piece | Status |
|---|---|
| Manifests and core verbs (`roboglot list-adapters`, `roboglot list-verbs --robot`) | ✅ ten adapters, twelve core verbs that appear only where the manifest meets their requirements, speed limits from the manifest, `manifest.schema.json` generated and drift tested |
| MCP server (`roboglot serve-mcp`) | ✅ for Claude Code and Claude Desktop, its nine `robot_*` tools tested in process against the mocks, no Claude Desktop session on record |
| Driving by hand (`roboglot drive`) | ✅ tested offline against the mock Microduck, the scripted pilot and stand-ins for a decision LLM. 🧪 one session has driven a real robot from a keyboard, the SO-101 in [E186](docs/examples/lerobot/e186/README.md), and no real decision LLM has answered its question ([docs/guides/drive.md](docs/guides/drive.md)) |
| The page (`roboglot ui`, `roboglot[ui]`) | ✅ its screens driven by Streamlit's own test harness in CI's `ui` job, which also starts `roboglot ui` and waits for its health check to answer, and the guide's screenshots are real runs with the scripted pilot. 🧪 never tried from a phone: at a phone's width it has been seen only in a headless browser ([docs/guides/web-ui.md](docs/guides/web-ui.md)) |
| Memory between runs (`roboglot memory`, `remember`) | ✅ tested end to end offline. 🧪 the `remember` tool exercised by one cloud LLM on a real robot, `gpt-6-astra` on 2026-09-15 ([What happened in that run](#what-happened-in-that-run), [docs/guides/memory.md](docs/guides/memory.md)) |
| Places (`mark_place`, `map`, `forget_place`, `go_to_place`, `roboglot map`, `roboglot places`) | ✅ against the Microduck mock's scripted pose, against stand-ins for MOSS's cockpit and a rosbridge base, and from the command line on `rosbridge:mock`. 🧪 Roboglot's `mapd` client has met only a stand-in, never `mapd`, the real duck's own mapper, which Roboglot read on a branch before robotd's releases had it (UNVERIFIED), and no real robot has walked back to a place ([docs/concepts/places.md](docs/concepts/places.md)) |
| Providers: twelve cloud vendors, fake | ✅ tested offline against stubbed SDK clients, with one hand curated catalogue of 122 LLM ids (`roboglot list-models`). 🧪 two of those LLMs have driven a real robot, the SO-101 arm: OpenAI's `gpt-6-astra` and `gpt-6-sol`. No OpenRouter LLM has answered a real Roboglot request: its chat requests have only reached a stand-in on 127.0.0.1, through the real `openai` SDK |
| Local LLMs (Ollama, vLLM, llama.cpp, LM Studio, any OpenAI compatible server) | ✅ tested against the OpenAI wire format, 🧪 never run on this machine. What one contributor measured with Qwen3-32B-AWQ on vLLM is their report ([docs/guides/local-llms.md](docs/guides/local-llms.md#honest-notes)) |
| Registered robots and teams (`roboglot robot`, `roboglot team`) | ✅ both command groups tested offline, with `robot list --probe` answered by the mocks. Pointed at hardware on 2026-09-23, when the SO-101 was registered as `arm-01` with a rest pose and every run of the day named it ([docs/guides/registry.md](docs/guides/registry.md)) |
| Pilot teams, several robots on one task (`--team NAME`) | ✅ one whole pilot per body, dividing the work with `tell` over the bus ([Team mode](#team-mode)). 🧪 experimental, exercised on mock bodies with the scripted pilot, by no real LLM and on no hardware |
| LAN discovery (`roboglot discover`, `roboglot announce`, `roboglot[lan]`) | ✅ record format and both commands on fakes in the suite, 🧪 real zeroconf exercised once on one machine, never between two ([docs/guides/lan.md](docs/guides/lan.md)) |
| MQTT team bus (`MqttBus`, library only) | ✅ its one message kind, `TALK`, and a whole `team-hello` run on a fake broker, 🧪 exercised once between two nodes through a local broker on one machine, never a team across machines ([docs/guides/lan.md](docs/guides/lan.md)) |
| Robot Passport on a robot's own computer (`roboglot onboard`, `roboglot[onboard]`, `roboglot passport check`) | ✅ built for an NVIDIA Jetson and tested on the `sim` board, where two simulated robots on one laptop meet over a simulated air in `roboglot onboard demo`. 🧪 nothing of it has run on a Jetson, over a real Bluetooth radio or between two machines ([docs/passport/roadmap.md](docs/passport/roadmap.md)) |
| Discrete stepper (`--decision-llm`, `roboglot[decision]`, `roboglot[laya]`) | ✅ tested offline against a stub SDK, and `--decision-frames` against a stand-in for OpenAI's API, with the classification of every verb of every shipped body frozen in a test. 🧪 never run against a decision LLM's real API and never on hardware ([Decision LLMs](#decision-llms)) |
| A learned policy as the arm's executor (`manipulate`, `roboglot policy serve`, `roboglot[lerobot-vla]`) | ✅ the policy loop, the server and its protocol, the checks the arm makes before any torque and `--controller vla`, tested against a fake arm with scripted policies. A trained ACT from the Hub, served on a laptop's CPU, answered Roboglot's own client under `serve-mcp` on 2026-09-28 and under OpenAI's `gpt-6-sol` in a `roboglot run --goal` on 2026-09-29. 🧪 `--controller vla` and its judge prompt have never run with a trained checkpoint, and no policy has driven the arm ([docs/guides/policies.md](docs/guides/policies.md)) |
| Playing a part (`--play`, `play: true` at `glot: 4`) | ✅ one section in the system prompt, built from the body, the run's verbs and its memory and never from the task's words. Tests hold the prompt to the plain one plus that section on every shipped body, and cover the record, the header and the refusals. 🧪 118 of the arm's example files play it, and no played run has run on the arm or asked a paid LLM yet ([docs/guides/play.md](docs/guides/play.md)) |
| Head reflex (`watch`, on a Microduck) | ✅ tested offline: the head closes on the ball over a mock whose camera draws it where the head points, with a fake that finds it in each JPEG it is handed, through Roboglot's own client for OpenAI's Decisions API on a fake of its SDK. Every way a call can end has a test. 🧪 never run against OpenAI, so how long a look takes and what it costs are unmeasured, and never on a duck, whose head numbers are starting values until one is measured ([docs/adapters/microduck/README.md](docs/adapters/microduck/README.md#watch-a-head-that-keeps-something-in-view)) |
| Learned verbs | 🗺️ v2, interface and docs only ([docs/concepts/learned-verbs.md](docs/concepts/learned-verbs.md)) |

</details>

<details>
<summary>What the tests of driving by hand and of a learned policy cover</summary>

- **Driving by hand.** The tests cover the exact and fast lanes, the presets on every shipped body, the brake, a newer command ending the one moving, and the keyboard through prompt_toolkit's own pipe input. Goals too: held to the session's contract, flown with run's flags and putting their questions to the person driving. The real session ran from PowerShell and no other shell. A VLA session has flown only the LeRobot mock's scripted policy.
- **A learned policy.** A CI job on Python 3.12 serves a tiny random ACT and a tiny random X-VLA through the real server to the real client. The trained ACT proves the plumbing and nothing about the task.
  * SmolVLA loaded on that laptop and took minutes a chunk on its CPU, so it wants a GPU.
  * pi05, pi0, GR00T N1.7 and a trained X-VLA have not run in the server, and FLUX 3 Action is not served at all.
  * No real decision LLM has run beside a policy. One is shown `manipulate` and never takes it.
  * How fast the loop runs on the real bus while the same laptop infers is a number only a bench can give.

</details>

Everything Roboglot assumes about each robot's API, and how sure we are: [docs/adapters/status.md](docs/adapters/status.md). `roboglot doctor` prints the unverified ones for your machine.

<br>

## Installation

You need Python 3.11 or newer and [`uv`](https://docs.astral.sh/uv/), on Windows, macOS or Linux. No GPU needed: Roboglot's core touches none. A body and a brain are one install, here a Microduck and Claude:

- **Into your environment:** `uv pip install "roboglot[microduck,anthropic]"`
- **Or installing nothing:** `uvx --from "roboglot[microduck,anthropic]" roboglot run ...`

**`uv pip install roboglot` installs no robot.** It brings the core: the loop, the executor and the contract. Each of the ten bodies is its own package on PyPI (`roboglot-microduck`, `roboglot-lerobot` and eight more) that the extra of the same name pulls in, so the only robot code on your machine is the robot you own. `roboglot[robots]` is all of them. Until one is installed, every command that needs a body refuses and says what to install. Which one a command means when you name none is in [Configuration](#configuration).

<details>
<summary>The ten bodies, with the extra and the package of each</summary>

<!-- generated: adapters, by scripts/adapters_docs.py from roboglot/adapters/catalogue.py. Change a row there and run the script, not this table. -->

| Adapter | Extra | Distribution |
|---|---|---|
| [Microduck](docs/adapters/microduck/README.md) | `roboglot[microduck]` | `roboglot-microduck` |
| [LeRobot](docs/adapters/lerobot/README.md) | `roboglot[lerobot]` | `roboglot-lerobot` |
| [rosbridge](docs/adapters/rosbridge/README.md) | `roboglot[rosbridge]` | `roboglot-rosbridge` |
| [Open Duck Mini v2](docs/adapters/open_duck/README.md) | `roboglot[open_duck]` | `roboglot-open-duck` |
| [XLeRobot](docs/adapters/xlerobot/README.md) | `roboglot[xlerobot]` | `roboglot-xlerobot` |
| [AlohaMini](docs/adapters/alohamini/README.md) | `roboglot[alohamini]` | `roboglot-alohamini` |
| [ToddlerBot](docs/adapters/toddlerbot/README.md) | `roboglot[toddlerbot]` | `roboglot-toddlerbot` |
| [Huebot](docs/adapters/huebot/README.md) | `roboglot[huebot]` | `roboglot-huebot` |
| [MOSS](docs/adapters/moss/README.md) | `roboglot[moss]` | `roboglot-moss` |
| [Industrial arm on ROS 2](docs/adapters/rosarm/README.md) | `roboglot[rosarm]` | `roboglot-rosarm` |

<!-- end generated: adapters -->

</details>

The extras are independent and they compose. One line for each:

```bash
uvx roboglot --version                                   # the core on its own: the loop, the executor, the contract
uv pip install "roboglot[microduck]"                     # then a body: or lerobot, rosbridge, open_duck, xlerobot, alohamini, toddlerbot, huebot, moss, rosarm
uv pip install "roboglot[robots]"                        # or all ten at once, each with the SDK its real backend needs
uv pip install "roboglot[microduck-camera]"              # the duck plus its WebRTC camera
uv pip install "roboglot[lerobot-vla]"                   # the arm's policy server: LeRobot, torch and transformers, Python 3.12 or 3.13
uv pip install "roboglot[ui]"                            # the page in a browser or on a phone, roboglot ui: Streamlit
uv tool install "roboglot[onboard]"                      # on a robot's own computer: roboglot onboard, Robot Passport, with --python 3.12 on JetPack 6
uv pip install "roboglot[anthropic]"                     # the brain: or openai, gemini, grok, mistral, deepseek, cohere, qwen, kimi, glm, meta, openrouter, all
git clone https://github.com/rokbenko/roboglot && cd roboglot && uv sync   # contributors: the core and all ten adapters, editable
```

**The arm needs Python 3.12 or 3.13,** because those are what LeRobot has a build for. `roboglot[lerobot]` installs on every Python Roboglot runs on, 3.11 to 3.15, and on the others it leaves you with `lerobot:mock`. The install output does not say so and `roboglot doctor` does. What works on which Python: [docs/faq.md](docs/faq.md#which-python-do-i-need).

<details>
<summary>The other extras: the policy server, YOLO, LAN, decision LLMs, onboard</summary>

- `roboglot[lerobot-vla]` belongs wherever the policy runs rather than in the process that drives the arm ([Learned policies and VLAs](#learned-policies-and-vlas)).
- `roboglot[yolo]` is the other detector, and `roboglot[lan]` is LAN discovery.
- `roboglot[decision]` is the System One client for an optional [decision LLM](#decision-llms), and `roboglot[laya]` is the one that runs in this process instead of behind a server. Neither is part of `roboglot[all]`, deliberately, because one nobody asked for should never be installed by asking for everything. `--decision-llm openai` needs neither, because its client is the `openai` SDK the pilot already uses.
- `roboglot[onboard]` goes on a robot's own computer ([what it brings](#putting-a-passport-on-a-robot)), and on a laptop for the `sim` board and its demo. It is not part of `roboglot[all]` either.

</details>

**Where it runs.** Every Roboglot command but one runs on your laptop, and reaches an NVIDIA Jetson's LLM server, camera and detector over the network with `--host` ([docs/guides/jetson.md](docs/guides/jetson.md)). The one that runs on a robot's own computer is `roboglot onboard`, [Robot Passport](#robot-passport)'s service, which can drive the robot from there as well. Nothing of it has run on a Jetson, its first board, yet.

**How big it is.** The core is about 120 MB on disk with everything it depends on.

<details>
<summary>How that was measured, and what it is on each system</summary>

On 2026-12-03 the built wheel alone, in a new Python 3.12 environment, came to 115 MB of files on Windows. The files the same install takes elsewhere come to 124 MB for Linux on x86-64 and 90 MB for a Mac on Apple silicon.

</details>

**What a version promises.** The eleven packages always ship together, with one version. A requirement that allows one minor takes every fix to it and nothing new.

<details>
<summary>While Roboglot is 0.x: what a patch and a minor may change</summary>

- **A patch**, the third number, fixes what Roboglot did not do the way its docs or its own output said, and asks nothing of a setup that worked. The exception is where a safety fix refuses something the docs never promised, which its note then says.
- **A minor**, the second number, may add, change or remove a command, a flag, a default or a file format, and its note says what to do.

[RELEASING.md](RELEASING.md) has the whole rule.

</details>

<br>

## Usage

```bash
# a goal in human language (a wheeled base's mock, scripted pilot, no key needed)
uvx --from "roboglot[rosbridge]" roboglot run --goal "walk in a square" --robot rosbridge:mock --llm fake

# the same goal with Claude
uvx --from "roboglot[rosbridge,anthropic]" roboglot run --goal "walk in a square" --robot rosbridge:mock --llm anthropic

# a task file (seventeen ship with the core, the starter table below lists them)
uvx --from "roboglot[microduck]" roboglot run hello-world --llm fake
```

Cloud or local, same command. [Pilot LLMs](#pilot-llms), in the section on models above, has every vendor with its extra, its key and the line that runs it.

**What a run leaves behind.** Every run writes a directory, `runs/<timestamp>-<name>/`, and `roboglot log` replays any of it afterwards.

<details>
<summary>What is in a run's directory, and how to name or move it</summary>

- `transcript.jsonl` has every prompt, tool call, gate, intent, result and token count. It also has what each LLM call cost and what the run has cost so far, when the run started and when it ended, and the robot's manifest in `run_start`.
- `summary.json`, and every frame Roboglot captured.
- `terminal.txt` is everything that was on the terminal during the run, as plain text. It opens with the command that started it and the version that ran it.

`--runs-dir` replaces `runs/`. `--run-name "Example 1"` adds your own label to the end of the directory, as in `runs/20260921-155518-find-and-kick-example-1/`.

</details>

**Five commands to start with:**

- `roboglot doctor` says whether anything can run on this machine. Asked about a real LeRobot arm, it connects, which takes torque off every motor for a moment.
- `roboglot robot add` names a robot, and every command after that takes the name.
- `roboglot run` flies one goal or one task file.
- `roboglot drive` takes one command at a time, from you.
- `roboglot log` replays a finished run.

<details>
<summary>Every command, and what it does</summary>

| Command | What it does |
|---|---|
| `roboglot run <task>` or `roboglot run --goal "..."` | Run a task. `--robot` picks the body (a spec or a registered name) and `--llm` the pilot as `VENDOR[:LLM]`. `--team` runs several at once, and `--dry-run` sends nothing. `--image`, `--by-hand` and `--decision-llm` are told in the [Quickstart](#from-the-terminal), `--play`, `--no-play`, `--policy-url`, `--accept-other-frame`, `--no-async-chunks` and `--controller` in [Configuration](#configuration), and `--price`, `--map-address` and the exit codes below this table. `roboglot run --help` has the rest, grouped |
| `roboglot drive` | Drive one robot (`--robot`), one command at a time: a verb, a preset walk, or a goal for the pilot (`--llm`). `--map-address` works as on `run`. See [Drive it yourself](#drive-it-yourself) |
| `roboglot ui` | A page in the browser for what `run` and `drive` do. `--bind 0.0.0.0` reaches it from a phone on the same Wi-Fi, and `--new-token` makes the token it asks for anew. Needs `roboglot[ui]`. See [From a browser or a phone](#from-a-browser-or-a-phone) |
| `roboglot validate tasks/*.glot` | Check task files against the spec and a robot's manifest (`--robot`, a registered name or a spec, repeatable, `--robots` for a team, or the file's own `robots:` if it has one). Exits 1 with field level errors. `--json` prints one object per file and keeps the same exit code. See [The `.glot` file](#the-glot-file) |
| `roboglot serve-mcp` | Expose a robot (`--robot <adapter>:<backend>` or a registered name), or a team of them with `--robots name=<adapter>:<backend>,...` or `--team NAME` for a stored one, as MCP tools over stdio. `--yes` allows confirm gated verbs but never a `dangerous` one. `--policy-url`, `--accept-other-frame`, `--no-async-chunks` and `--map-address` work as on `run`, and it refuses `--controller`, since over MCP the client is the pilot |
| `roboglot policy list\|serve\|check\|endpoint` | A learned policy for the arm, in a process of its own, so no Roboglot command loads a checkpoint beside the arm's serial bus. `run --policy-url` points the arm at a server, and `--policy-url hf:NAME` at an endpoint. `endpoint up NAME --policy OWNER/NAME@REVISION` starts one on a GPU Hugging Face bills by the hour, and asks before it bills. Roboglot has never created one. See [docs/guides/policies.md](docs/guides/policies.md) |
| `roboglot doctor` | Keys, extras, adapters, local LLM servers, and every upstream assumption on this machine, ending in one line saying whether anything can run here. `--robot` is for one robot's manifest, and `--address` asks a real robot what it is running. A registered name with an address stored connects without it. `--map-address` asks a real Microduck's map too. It exits 1 when nothing here can run or nothing answers at `--map-address`, so a setup script can branch on it, and `--json` is for a script too. Before it connects the LeRobot arm it warns that connecting takes torque off every motor for a moment, and it returns the arm to its rest pose if one is recorded |
| `roboglot list-verbs` | The vocabulary with parameters and safety classes (`--robot` for another robot, `--json` for a script) |
| `roboglot list-adapters` | The robot adapters this build knows, their backends and status (`--json` for a script) |
| `roboglot list-models` | Every LLM this build knows for every cloud vendor, and `--llm NAME` prints one vendor. `--kind decision` lists the decision LLMs `--decision-llm` names instead, `--kind policy` the policy types `roboglot policy serve` serves and the ones it refuses with why, as `roboglot policy list` prints them, and `--kind all` the three, with `--kind pilot` the default. `--json` for a script, each row saying which kind it is |
| `roboglot discover` | The Roboglot robots answering on the LAN, and the [robot passports](#how-robots-find-each-other) beside them, browsed at once (zeroconf, needs `roboglot[lan]`). `--timeout` seconds to listen, `--json` one object per robot, a passport's carrying `"kind": "passport"`. See [docs/guides/lan.md](docs/guides/lan.md) |
| `roboglot announce --robot <adapter>:<backend>` | Advertise a robot's identity on the LAN (a static manifest, no robot connection). `--name` sets the manifest id, `--for` seconds to stay announced, default until Ctrl+C |
| `roboglot onboard` and `roboglot onboard sign\|status\|preflight\|show\|goal\|stop\|met\|pin\|forget\|serve\|demo\|uninstall` | Robot Passport on the robot's own computer. Bare, it is the wizard that makes the keys and signs the passport, and `--board jetson\|generic\|sim` names the computer. See [Putting a passport on a robot](#putting-a-passport-on-a-robot) and [Robot Passport in Roboglot](#robot-passport-in-roboglot) |
| `roboglot passport check SOURCE` | Read a robot's passport the way another robot reads it, on any computer and under the same [fetch rules](#how-robots-find-each-other). `--json` for a script. See [Robot Passport in Roboglot](#robot-passport-in-roboglot) |
| `roboglot memory show\|add\|clear` | [What one robot remembers](#what-it-remembers) between runs. `--robot` picks the body by spec or by registered name, `--raw` prints the file, `--memory-dir` points elsewhere, `clear --yes` skips the prompt. See [docs/guides/memory.md](docs/guides/memory.md) |
| `roboglot map` | Where one robot is, its places with how far and which way, and its map as it has seen it, as the `map` verb says it. It connects to the robot, with no camera, and nothing moves: `--robot`, and `--map-address` for a real duck's `mapd`. `--cells` sets how wide the map is drawn, `--watch` draws it again every second until Ctrl+C, and `--wipe` forgets the map, asked at the terminal and refused without one. See [docs/guides/places.md](docs/guides/places.md) |
| `roboglot places list\|add\|rm` | The spots one robot keeps under names. `add NAME` marks the spot the robot stands on, from its own reading and never from coordinates, with `--note` for what is there. `list` shows each place with the frame it was marked in, and `rm NAME` forgets one. `list` and `rm` read the file and connect nothing. See [docs/guides/places.md](docs/guides/places.md) |
| `roboglot robot add\|list\|show\|edit\|rest-pose\|release\|remove` | The robots you have named, and what each name keeps, where a duck's own map answers (`--map-address`) among it. `list --probe` says who answers, and its connect takes torque off an arm's motors for a moment. `rest-pose NAME` records the folded pose an arm is driven to at both ends of a run, and `--clear` forgets it. `release NAME` folds an arm a run left holding itself up and lets go of it there. If that fold misses twice it asks whether to let go where the arm stands, which drops it. See [Your robots, by name](#your-robots-by-name) and [docs/guides/registry.md](docs/guides/registry.md) |
| `roboglot team create\|list\|show\|edit\|delete` | Named groups of registered robots, for `--team NAME` on `run` and `serve-mcp`. `create` with no `--robot` prints what you have registered, numbered, and asks which to include. Not the `team:` block of a task file, which says how the work is shared out. See [docs/guides/registry.md](docs/guides/registry.md) |
| `roboglot log [run]` | Replay a finished run from its transcript, on stdout, as the same lines it printed while it ran. `run` is a task name, a timestamp prefix, a transcript file or the name you gave it with `--run-name`, where `roboglot log example-1` beats a longer directory that merely contains the text. With none it is the newest run under `--runs-dir`. `--no-prompt`, `--thinking all\|N`, `--from-step N`, `--frames` |

</details>

<details>
<summary>More on four of them: <code>run</code>, <code>serve-mcp</code>, <code>policy</code> and <code>list-models</code></summary>

**`roboglot run`**

- **The cost.** `--price` says what the pilot LLM costs in USD per million tokens (`in=3,out=15[,cache_read=0.3,cache_write=3.75]`), when Roboglot has no published rate for it or yours is negotiated.
- **The map.** `--map-address` says where a real Microduck's own map, `mapd`, answers beside its robotd, in robotd's releases from `daemon-v0.21.0` (UNVERIFIED: it was read on a branch before that).
- **The exit code.** 1 when a run does not succee