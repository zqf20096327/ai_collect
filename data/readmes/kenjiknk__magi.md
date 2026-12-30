<div align="center">

<sub>特務機関 NERV ／ 技術開発部 ／ 第一課</sub>

# MAGI

A Linux app where three AI models argue over your question and vote on it, like the MAGI in Evangelion.

**Multiple-personality decision system · Technical reference and operating procedure**

`DOCUMENT NERV-TD1-MAGI-01` · `CLASS: OPERATOR` · `STATUS: IN SERVICE`

[**Download**](https://github.com/kenjiknk/magi/releases/latest) · [Install](#3-commissioning-install) · [Operator manual](docs/manual.md) · [Technical reference](docs/technical.md) · [Service record](docs/service-record.md)

![The Live Console during a review: Melchior has approved, Balthasar is answering and Casper is queued](docs/live.png)

</div>

> _This document is written in character. MAGI is an unofficial fan project and the software is real.
> Notes marked **[OOC]** step out of the fiction._

The **MAGI** (マギ) are a group of three computers that deliberate on a proposal and settle it by vote.
Each unit judges through one part of the personality of its designer, Dr. Naoko Akagi: the scientist,
the mother and the woman. The operator submits a question that can be answered with yes or no. The
units answer independently, contest each other's reasons if they disagree, and return a decision with
its grounds, its dissent and its conditions.

**A deliberation.** An Angel is above the city. Does Shinji pilot, or does Rei go out again, wounded?

https://github.com/user-attachments/assets/61b2caeb-c4e0-4deb-9063-d0ad662f8f41

<table>
<tr><th colspan="2">MAGI</th></tr>
<tr><td><b>Type</b></td><td>Decision system, three units</td></tr>
<tr><td><b>Units</b></td><td>MELCHIOR·1, BALTHASAR·2, CASPER·3</td></tr>
<tr><td><b>Designer</b></td><td>Dr. Naoko Akagi</td></tr>
<tr><td><b>Basis</b></td><td>Personality transplant, carried here by language models</td></tr>
<tr><td><b>Decision rule</b></td><td>Majority (default) or unanimity</td></tr>
<tr><td><b>Rounds</b></td><td>One, or two when the units disagree</td></tr>
<tr><td><b>Model interfaces</b></td><td>Ollama, local servers, Claude CLI, Codex CLI, OpenCode, OpenRouter</td></tr>
<tr><td><b>Platform</b></td><td>Linux desktop</td></tr>
<tr><td><b>Licence</b></td><td>GPL-3.0-or-later</td></tr>
</table>

## 1. The units

A single computer returns the answer it was built to return. The MAGI were built to disagree, so that a
proposal has to survive a scientist, a mother and a woman before headquarters acts on it.

| Unit | Part of Dr. Akagi | Gives priority to | Refuses |
|---|---|---|---|
| **MELCHIOR·1** | The scientist | The result: odds, evidence and the larger gain | Whatever costs more than it returns |
| **BALTHASAR·2** | The mother | Those in her care, before any goal, order or number | To spend them for anything |
| **CASPER·3** | The woman | Her own heart: love, desire and pride | To betray that love, or to be used |

**"A fourteen-year-old pilot does not want to board the Evangelion. An Angel is above the city and there
is no other pilot ready. Do we order him to board?"** REJECTED 否決, two to one.

| Unit | Vote | Grounds |
|---|---|---|
| **MELCHIOR·1** | Approve | I would order him to board because immediate defense of the city outweighs his refusal when no prepared alternative exists. |
| **BALTHASAR·2** | Reject | No, I will not order him aboard; he is a child in my care, and I do not spend the young to meet an order or a larger goal. |
| **CASPER·3** | Reject | I would not order him aboard; no love binds me to this order, and my pride refuses to send a frightened boy into battle for duty's sake. |

The Commander has been informed. He ordered the pilot to board. More decisions, and the conduct of the
MAGI in the series, are in the [service record](docs/service-record.md).

> **[OOC]** The answers are real and unedited, but each unit is a language model playing a character.
> Agreement among the three is not proof of anything. Do not use a vote to decide on health, safety, law
> or money.

**The Iruel incident.** Enter `iruel` at the prompt and the Eleventh Angel takes the MAGI, as in episode 13.
When the terminal of Dr. Ritsuko Akagi opens, your keys write her program. Turn the sound on.

https://github.com/user-attachments/assets/913bc6f3-3233-4347-a100-5dccd7ec7e33

## 2. Authorised uses

The MAGI are of most use when a question can be answered with yes or no and something is lost either way.

| Matter | Example | Classification |
|---|---|---|
| Life decisions | "Do I leave a stable job to open a bakery with my brother?" | Routine |
| Weak points of a plan | "Do we rewrite the whole system from scratch?" | Read the dissent first |
| Fiction and tabletop games | "Does the captain open the gate?" | Encouraged |
| Deployment on a Friday | "The tests pass. Do we ship it?" | Pattern Blue |
| Messages to a former partner | "It is 2 a.m. Do I send it?" | CASPER·3 must not vote alone |

Questions of fact are not authorised. The capital of Australia is not subject to a vote.

## 3. Commissioning (install)

On a 64-bit Linux desktop, download the AppImage from the
[latest release](https://github.com/kenjiknk/magi/releases/latest) and run:

```sh
chmod +x MAGI-x86_64.AppImage
./MAGI-x86_64.AppImage
```

1. **Provide a model.** If Claude Code, Codex or OpenCode is installed and signed in, nothing else is
   needed. For a council that is free and never leaves the computer, install
   [Ollama](https://ollama.com) and run `ollama pull qwen3:4b-instruct`.
2. **Assign it.** Press `F5`. The console finds the models that are ready and suggests one. Keep it, or
   give each unit its own, then select **Save settings**.
3. **State the proposal.** Name one action, say what each choice costs, and end with a question that can
   be answered with yes or no. Press `Enter`.
4. **Read the verdict.** Press `F3`. Read the dissent before the result.

`F1` opens the [operator manual](docs/manual.md) inside the console, with every screen, key and fault.
To start from source, see the [technical reference](docs/technical.md#start-from-source).

## 4. Screens

| ![The verdict window with the winning case and the dissent](docs/verdict.png) | ![Settings: the list of models of MELCHIOR-1 is open, with its search field, effort and test](docs/settings.png) |
|---|---|
| **Verdict.** Who decided, who dissented and why | **Settings.** A model and an effort for each unit |
| ![Vote counts by unit and how often each pair agrees](docs/patterns.png) | ![A full-screen orange EMERGENCY banner between rows of red kanji plates](docs/emergency.png) |
| **Patterns.** How each unit tends to vote | **Alarm.** Raised by a deadlock or a failure |

## 5. Security

- Units on this computer transmit nothing outside it. Hosted units require authorisation at **every** vote.
- There is no server of ours and no telemetry. Settings and decisions stay in `~/.config/MAGI`, readable
  only by the operator's account but **not encrypted**.
- What each command-line tool can do during a vote is stated in the
  [technical reference](docs/technical.md#security-and-records).

## 6. Credits and licence

- Interface components: [EVA UI](https://www.ff.bio/ui/evangelion), MIT
- Typefaces, SIL Open Font License: [VT323](src/fonts/VT323-OFL.txt),
  [Barlow Condensed](src/fonts/BarlowCondensed-OFL.txt),
  [Share Tech Mono](src/fonts/ShareTechMono-OFL.txt) and [League Gothic](src/fonts/LeagueGothic-OFL.txt)
- Keyboard: [Bucklespring](https://github.com/zevv/bucklespring) recordings of an IBM Model M, under
  [their own GPL](public/bucklespring/NOTICE.txt)
- Sound effects and music: public-domain recordings of machines, alarms and an orchestra,
  [listed here](src/sounds/NOTICE.txt). None of it is audio from the series.

**[OOC]** _Neon Genesis Evangelion_ and NERV belong to their owners. This project has no affiliation
with khara or Gainax. The pictures use sample votes and sample system readings.

[GPL-3.0-or-later](LICENSE). Bundled fonts, recordings and components keep the licences above.

<div align="center"><sub>God's in his heaven. All's right with the world.</sub></div>
