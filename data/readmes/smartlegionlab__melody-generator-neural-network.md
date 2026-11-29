# Melody Generator Neural Network

[![GitHub release (latest by date)](https://img.shields.io/github/v/release/smartlegionlab/melody-generator-neural-network)](https://github.com/smartlegionlab/melody-generator-neural-network/releases)
![GitHub top language](https://img.shields.io/github/languages/top/smartlegionlab/melody-generator-neural-network)
[![GitHub](https://img.shields.io/github/license/smartlegionlab/melody-generator-neural-network)](https://github.com/smartlegionlab/melody-generator-neural-network/blob/master/LICENSE)
[![GitHub stars](https://img.shields.io/github/stars/smartlegionlab/melody-generator-neural-network?style=social)](https://github.com/smartlegionlab/melody-generator-neural-network/stargazers)
[![GitHub forks](https://img.shields.io/github/forks/smartlegionlab/melody-generator-neural-network?style=social)](https://github.com/smartlegionlab/melody-generator-neural-network/network/members)
![Neural Network](https://img.shields.io/badge/neural%20network-GRU-00d2ff)
![From Scratch](https://img.shields.io/badge/from%20scratch-100%25-4fc3f7)
![Pure JavaScript](https://img.shields.io/badge/pure%20JavaScript-ES6-f7df1e)
![No Frameworks](https://img.shields.io/badge/no%20frameworks-yes-00e676)
![Backprop](https://img.shields.io/badge/backpropagation-BPTT%20through%20gates-ff5252)
![Optimizer](https://img.shields.io/badge/optimizer-SGD%20%2B%20momentum-ff7043)
![Pattern Teacher](https://img.shields.io/badge/teacher-drawn%20piano%20roll-00e676)
![Auto-stop](https://img.shields.io/badge/auto-freeze-96%25-00c853)
![Web Audio](https://img.shields.io/badge/audio-Web%20Audio-ffb74d)
![Live Visualization](https://img.shields.io/badge/live%20visualization-orbs%20%2B%20graphs-b388ff)
![Debug Console](https://img.shields.io/badge/debug-console-7ab3ff)
![Copy Stats](https://img.shields.io/badge/copy-stats-00c853)

An interactive **Melody Generator** - a from-scratch gated recurrent neural network (**GRU 13 → 24 → 13**) in pure JavaScript that learns the melody you draw on a 16 x 13 piano roll and composes improvised variations. Sound is synthesized offline in the browser with the **Web Audio API** - no samples, no external libraries.

---

## Demo

Try it live: **[Melody Generator Neural Network](https://smartlegionlab.github.io/interactive/melody-generator-neural-network.html)** (or serve the repo locally, see Getting started below).

![Melody Generator Neural Network](data/images/melody-generator-neural-network.png)

---

## Overview

This standalone application implements a complete recurrent training pipeline by hand - the forward pass of a **GRU** (update and reset gates over a 24-neuron hidden state), full **Backpropagation Through Time** through the gates, and weight updates with momentum SGD. Draw a short motif on the piano roll, let the network watch it, and it learns the note-to-note transitions - even rhythmically dense patterns with rests - and keeps the character of your pattern while improvising around it.

---

## Feature summary

- **Networks trained from scratch** in plain JavaScript (GRU hidden layer, full BPTT through its gates, cross-entropy + softmax, gradient clipping, momentum SGD, configurable learning rate).
- **Piano-roll teacher** - flatten a 16 x 13 pattern (12 notes C..B + rest) into a note sequence; the network learns it; three presets are included (Cyberpunk Bass, Classical Arpeggio, Pentatonic).
- **Gated recurrent architecture** - 13 one-hot note inputs → 24 GRU recurrent neurons → 13 softmax outputs that predict the next note.
- **Stable training** - full BPTT over 16 steps with gradient clipping; a live progress bar, loss curve and note-accuracy graph show the dynamics.
- **Auto-freeze at 96%** - training stops automatically once note accuracy reaches 96%, so late-training instability can never degrade a good model.
- **Live generation** - a **Temperature** slider (0.2 = strict copy, 1.5 = chaotic) samples new melodies from the learned distribution.
- **Live playback** - Play / Stop with a **BPM** tempo slider; the current note is highlighted on the piano roll and on the network canvas (green output = predicted next note).
- **Native audio** - Web Audio API (no samples): sawtooth plus a sub-octave with a soft ADSR envelope through a low-pass filter, so it sounds like a synth pluck, not a beep.
- **Live visualization** - neurons as pulsing orbs, synapse lines by weight sign and magnitude, softmax output column, live recurrent-state activations.
- **Debug console** - logs training, generation and playback with one-click copy, plus a **Copy Stats** button for a compact training summary.
- **Preset feedback** - the active preset is highlighted and the current source (preset / custom / empty) is shown.
- **Responsive layout** - 3-column panels on desktop/landscape, single column in portrait.

---

## Getting started

### Run with a local server

The application is split into an HTML file, a stylesheet and a script, so **opening the HTML file directly by double-click might not load everything** - to be safe, serve the folder over HTTP:

```bash
python -m http.server 8000
```

then open [http://localhost:8000](http://localhost:8000). Any static server works (for example `npx serve` or a GitHub Pages deployment). No build step, no package manager, and no internet connection is required.

### How to use

1. Draw a motif on the piano roll (left click adds a note and plays it, right click erases it), or pick a preset: **Cyberpunk Bass**, **Classical Arpeggio**, **Pentatonic**. Press **Preview** to hear the drawn pattern before training.
2. Set the target **epochs** (1500+ works best) and **learning rate**, then press **Train Network** or **Fast Learn** and watch the loss curve fall.
3. Training **auto-freezes at 96%** note accuracy so the model cannot degrade.
4. Move **Temperature** (0.2 copies strictly, 1.5 improvises chaotically) and press **Generate Melody**.
5. Press **Play** to hear the result; adjust **BPM** for tempo. The current note is highlighted on the grid and on the network canvas.
6. Use **Copy** in the console (bottom-left) to export the log, or **Copy Stats** for a compact summary.

---

## Architecture

- **Network**: 13 one-hot note inputs (C..B plus rest) → 24 GRU recurrent neurons → 13 softmax outputs, one per possible next note.
- **GRU cell**: candidate state modulated by an update gate and a reset gate; the network learns phase and position inside the 16-step pattern, which lets it handle rhythmic motifs with rests (for example Cyberpunk Bass).
- **Teacher**: the pattern you draw is flattened into a repeated note sequence; the GRU trains on it with full Backpropagation Through Time (BPTT, 16 steps) through its gates, cross-entropy loss, gradient clipping and momentum SGD.
- **Auto-freeze**: once note accuracy reaches 96%, training stops and the weights are frozen.
- **Generation**: feed a seed token, sample the predicted softmax through the Temperature, append and repeat.
- **Result**: after enough epochs the network reproduces the structure of your pattern; raise Temperature to make it improvise.

An educational demo that shows a small gated recurrent network learning musical structure, live in the browser.

---

## Ecosystem

This project is part of the **Smart Legion Lab** from-scratch neural-network ecosystem - a collection of demos in pure JavaScript, each with live visualization, a responsive 3-column layout and built-in Help/About dialogs. Every app lives in its own standalone repository; the collection page is [from-scratch-neural-networks](https://github.com/smartlegionlab/from-scratch-neural-networks) with the full index at [interactive.html](https://smartlegionlab.github.io/interactive.html).

| # | Project                          | Network          | Learns                         | Repository                                                                                                       | Live demo                                                                                         |
|---|----------------------------------|------------------|--------------------------------|------------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------|
| 1 | Boolean-Logic Neural Network     | 2 → 3 → 1        | XOR / AND / OR / NAND / XNOR   | [logic-gates-neural-network](https://github.com/smartlegionlab/logic-gates-neural-network)                       | [try it](https://smartlegionlab.github.io/interactive/logic-gates-neural-network.html)            |
| 2 | Handwritten-Digit Recognition    | 144 → 24 → 10    | Handwritten digits 0-9         | [digit-recognition-neural-network](https://github.com/smartlegionlab/digit-recognition-neural-network)           | [try it](https://smartlegionlab.github.io/interactive/digit-recognition-neural-network.html)      |
| 3 | X / O Shape Recognition          | 64 → 12 → 2      | The letters X and O            | [x-o-recognition-neural-network](https://github.com/smartlegionlab/x-o-recognition-neural-network)               | [try it](https://smartlegionlab.github.io/interactive/x-o-recognition-neural-network.html)        |
| 4 | Name Gender Classifier           | 2,746 → 48 → 1   | Gender from RU/EN names        | [name-gender-classifier-neural-network](https://github.com/smartlegionlab/name-gender-classifier-neural-network) | [try it](https://smartlegionlab.github.io/interactive/name-gender-classifier-neural-network.html) |
| 5 | Chiptune Composer                | 53 → 48 → 12+r   | Compose 8-bit chiptune live    | [chiptune-composer-neural-network](https://github.com/smartlegionlab/chiptune-composer-neural-network)           | [try it](https://smartlegionlab.github.io/interactive/chiptune-composer-neural-network.html)      |
| 6 | RGB Color Name Guesser           | 3 → 24 → 12      | Names any RGB color            | [rgb-color-name-guesser-neural-network](https://github.com/smartlegionlab/rgb-color-name-guesser-neural-network) | [try it](https://smartlegionlab.github.io/interactive/rgb-color-name-guesser-neural-network.html) |
| 7 | Morse Decoder                    | 10 → 16 → 36     | Morse code A-Z and 0-9         | [morse-decoder-neural-network](https://github.com/smartlegionlab/morse-decoder-neural-network)                   | [try it](https://smartlegionlab.github.io/interactive/morse-decoder-neural-network.html)          |
| 8 | Tic-Tac-Toe Brain                | 27 → 48 → 32 → 9 | Perfect Tic-Tac-Toe play       | [tic-tac-toe-brain-neural-network](https://github.com/smartlegionlab/tic-tac-toe-brain-neural-network)           | [try it](https://smartlegionlab.github.io/interactive/tic-tac-toe-brain-neural-network.html)      |
| 9 | Melody Generator                 | 13 → 24 → 13     | Compose melodies from a motif  | [melody-generator-neural-network](https://github.com/smartlegionlab/melody-generator-neural-network)             | [try it](https://smartlegionlab.github.io/interactive/melody-generator-neural-network.html)       |

Each app is served the same way: run a local server (`python -m http.server 8000`) or open the GitHub Pages demo link above; no build step and no internet connection required.

---

## License

This project is licensed under the **BSD 3-Clause License** - see [LICENSE](LICENSE).

---

**Author:** Alexander Suvorov · **Repository:** [github.com/smartlegionlab/melody-generator-neural-network](https://github.com/smartlegionlab/melody-generator-neural-network)

