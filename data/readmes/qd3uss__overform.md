<div align="center">

<img src="docs/img/icon.svg" alt="" width="104">

# Overform

**An AI agent that operates your Android phone, in the apps you already use.**

Say what you want. It taps, scrolls, reads and comes back with the answer.<br>
Touch the screen at any moment to help it or to stop it.

[![CI](https://github.com/qd3uss/overform/actions/workflows/ci.yml/badge.svg)](https://github.com/qd3uss/overform/actions/workflows/ci.yml)
[![License](https://img.shields.io/badge/license-Apache--2.0-blue.svg)](LICENSE)
[![Android 14+](https://img.shields.io/badge/Android-14%2B-3ddc84.svg)](docs/setup.md)

[Русская версия](README.ru.md) · [Set it up](docs/setup.md) · [How it works](docs/architecture.md) · [Safety model](docs/safety.md)

<img src="docs/img/cards.png" alt="Working, your turn, a question, and a result" width="920"><br>
<sub>The app's cards, shown with sample data.</sub>

</div>

## What it does

```
"What date did I last order shampoo, and when did I pick it up?"
"Put together the train timetable for the week ahead."
"One of my Gmail accounts got GitHub invites from this person. Which one?"
"Set an alarm for half past seven."
```

There are no scripts, recorded routes or per-app integrations. A model looks at the current screen and decides the next step, so it works in apps that have no API.

Real tasks measured on a Galaxy S23+ with the server in another country:

| Task | Time | Model cost |
|---|---:|---:|
| Find which mailbox received certain invitations | 10 s | $0.008 |
| Set an alarm | 18 s | |
| Date of the last order of a product, two shops checked | 66 s | $0.010 |
| Train timetable for 7 days, 206 departures in 7 tables | about 100 s | $0.022 |
| Put three products into a shop cart, without ordering | about 90 s | $0.018 |

These are single runs on one phone, not a benchmark. Apps, network and models all move the numbers.

## What makes it different

- **You can work together.** Tap a button while the agent is working and your tap goes through to the app. The agent steps aside, sees what you did and carries on by itself a few seconds later. Tap an empty spot and it simply stops. Tap the agent itself and it listens: add a detail or change the task without starting over. If an app ignores the agent's presses, it asks you to press instead.
- **It reads whole lists, not screenshots.** One command makes the phone scroll a list to both ends and stitch the pages together. The model asks for the list once, and tables are built by code from the rows that were read.
- **It has to prove what it says.** A fact is saved with a quote, and the quote is checked against the screen text. What was read only from a picture is marked as such. A second model checks the evidence before you see the answer.
- **It stops when it knows.** After each new fact a small, cheap check asks whether your question is already answered.
- **It does not press the big red button.** Sending, paying, deleting, calling and granting access always wait for your approval. The check runs twice, on the server and on the phone, against the label that is really about to be pressed.
- **It survives real life.** A lost connection, a server restart, a killed app or a phone call pause the task and never repeat an action that was already sent.

## How it works

```mermaid
flowchart LR
  subgraph Phone
    E[Eyes<br>elements + picture] --> L((link))
    L --> H[Hands<br>taps, typing, list reading]
    G[Touch guard<br>stop and help] --> H
    U[Cards and voice]
  end
  subgraph Server
    T[Task journal<br>goals, facts, lists]
    D[Driver<br>next step]
    J[Judge<br>checks and writes the result]
    T --> D --> T
    T --> J
  end
  L <-- one TLS WebSocket --> T
  D <--> M[(Models via OpenRouter)]
  J <--> M
```

The phone knows the truth about the screen, the server knows the truth about the task. A small fast model drives, and stronger ones are called only to get unstuck and to check the result. The prompt is rebuilt from the task journal instead of growing with the chat, so a long task costs about the same per step as a short one, and most of the input comes from the prompt cache.

Read more in [docs/architecture.md](docs/architecture.md).

## Quick start

You need an Android 14+ phone, a machine for the server (any small VPS or your own computer) and an [OpenRouter](https://openrouter.ai) key.

```bash
git clone https://github.com/qd3uss/overform && cd overform
tools/setup wss://your.server:29443      # makes a certificate, a device token and the server settings
```

Put your OpenRouter key into `.secrets/env`, then start the server:

```bash
docker compose up -d                     # without Docker: docs/setup.md
```

Build the app and install it on the phone:

```bash
cd android && ./gradlew :app:installDebug
```

Open the app and follow the setup page. The full guide, including running without Docker and what Android asks for on the first launch, is in [docs/setup.md](docs/setup.md).

## Privacy, in plain words

To act on your screen the agent has to see it. While a task is running, screen text and small screenshots go to **your** server and from there to the model providers, with data collection turned off in every request. This starts when you open the agent's card and say or type something, so that the plan is ready by the time you send it. The rest of the time nothing is read or sent. Banking, password and authenticator apps are closed to the agent unless you name one in the task. Task records on the server are deleted after 14 days. What it remembers about you between tasks, such as the shop you prefer, is shown on the setup page, where you can erase any line.

An accessibility service is a powerful permission. Read [docs/safety.md](docs/safety.md) before you grant it, and run your own server.

## Project layout

| Path | What is inside |
|---|---|
| `android/` | The app: Kotlin, Compose, one accessibility service |
| `server/` | The agent: TypeScript on Node 24, no build step, two dependencies |
| `tools/` | Development tools: run a task from the computer, break things on purpose, inject real touches |
| `bench/` | Small model benchmarks for single decisions |
| `docs/` | Setup, architecture, safety. The protocol is one commented file: [`protocol.ts`](server/src/protocol.ts) |

## Status

Early. It was built and tested on one phone model. Known limits are listed in [docs/architecture.md](docs/architecture.md#known-limits). Reports from other phones are the most useful contribution right now: see [CONTRIBUTING.md](CONTRIBUTING.md).

## License

[Apache-2.0](LICENSE). The bundled Onest font is under the [SIL Open Font License](docs/OFL-Onest.txt).
