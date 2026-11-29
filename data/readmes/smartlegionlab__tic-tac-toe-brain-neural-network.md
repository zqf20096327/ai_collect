# tic-tac-toe-brain-neural-network

[![GitHub release (latest by date)](https://img.shields.io/github/v/release/smartlegionlab/tic-tac-toe-brain-neural-network)](https://github.com/smartlegionlab/tic-tac-toe-brain-neural-network/releases)
![GitHub top language](https://img.shields.io/github/languages/top/smartlegionlab/tic-tac-toe-brain-neural-network)
[![GitHub](https://img.shields.io/github/license/smartlegionlab/tic-tac-toe-brain-neural-network)](https://github.com/smartlegionlab/tic-tac-toe-brain-neural-network/blob/master/LICENSE)
[![GitHub stars](https://img.shields.io/github/stars/smartlegionlab/tic-tac-toe-brain-neural-network?style=social)](https://github.com/smartlegionlab/tic-tac-toe-brain-neural-network/stargazers)
[![GitHub forks](https://img.shields.io/github/forks/smartlegionlab/tic-tac-toe-brain-neural-network?style=social)](https://github.com/smartlegionlab/tic-tac-toe-brain-neural-network/network/members)
![Neural Network](https://img.shields.io/badge/neural%20network-MLP-00d2ff)
![From Scratch](https://img.shields.io/badge/from%20scratch-100%25-4fc3f7)
![Pure JavaScript](https://img.shields.io/badge/pure%20JavaScript-ES6-f7df1e)
![Backprop](https://img.shields.io/badge/backpropagation-momentum%20%2F%20Adam-ff5252)
![SGD / Adam](https://img.shields.io/badge/optimizers-SGD%20%2F%20Adam-ff7043)
![Minimax Teacher](https://img.shields.io/badge/teacher-minimax-00e676)
![Never Loses](https://img.shields.io/badge/strategy-never%20loses-ffb74d)
![Live Visualization](https://img.shields.io/badge/live%20visualization-orbs%20%2B%20graphs-b388ff)
![Debug Console](https://img.shields.io/badge/debug-console-7ab3ff)
![Model Export](https://img.shields.io/badge/model-export%20%2F%20import-00c853)

An interactive **Tic-Tac-Toe Brain** - a from-scratch multilayer perceptron (**27 → 48 → 32 → 9**) in pure JavaScript that learns a perfect policy from every reachable board position labeled by a minimax teacher - and **never loses**.

---

## Demo

Try it live: **[Tic-Tac-Toe Brain Neural Network](https://smartlegionlab.github.io/interactive/tic-tac-toe-brain-neural-network.html)** (or serve the repo locally, see Getting started below).

![Tic-Tac-Toe Brain Neural Network](data/images/tic-tac-toe-brain-neural-network.png)

---

## Overview

This standalone application implements the full training pipeline by hand - forward pass, error backpropagation, weight updates with gradient descent - and teaches a network to play perfectly. Once trained to ~100% policy accuracy, the brain blocks every fork and always takes at least a draw.

---

## Feature summary

- **Networks trained from scratch** in plain JavaScript (sigmoid activation, backpropagation, mini-batch SGD / Adam).
- **Minimax teacher** - ~4,400 non-terminal positions, each labeled by a minimax solver; every position learns a uniform distribution over all its optimal moves.
- **Two hidden layers** - 27 inputs (9 cells, each encoded as X / O / empty) → 48 → 32 → 9 softmax outputs, one per move.
- **Stable training** - low learning rate (0.02) with gradient clipping and per-epoch weight clipping.
- **Live play** - pick X (first) or O (second); before training the brain plays randomly, after **Fast Learn** it is perfect.
- **Live visualization** - neurons as pulsing orbs, synapses by weight sign and magnitude, the right grid ranks all 9 moves for the current board.
- **Debug console** - logs live training diagnostics (loss, policy accuracy, forced-win accuracy) and every move with its top-3 candidates, with one-click copy.
- **Model persistence** - export / import the trained brain as a JSON file.
- **Responsive layout** - 3-column panels on desktop/landscape, single column in portrait.
- **Built-in Help and About** dialogs.

---

## Getting started

### Run with a local server

The application is split into an HTML file, a stylesheet and a script, so **opening the HTML file directly by double-click will not work** - serve the folder over HTTP:

```bash
python -m http.server 8000
```

then open [http://localhost:8000](http://localhost:8000). Any static server works (for example `npx serve` or a GitHub Pages deployment). No build step, no package manager, and no internet connection is required.

### How to use

1. Pick your side: **X (first)** or **O (second)**.
2. Click an empty cell - the brain answers once, then the turn returns to you.
3. Press **Fast Learn** and let the loss curve fall; each move is logged in the console.
4. Use **Copy** in the console (bottom-left) to grab the training and game log.
5. The brain never loses once trained: it blocks forks and always takes the draw at worst.
6. **Export / Import** saves and loads the trained brain as a JSON file.

---

## Architecture

- **Network**: 27 inputs → 48 sigmoid hidden neurons → 32 sigmoid hidden neurons → 9 softmax outputs, one per move.
- **Teacher**: every reachable position (~4,400 non-terminal) is labeled by a minimax solver; each position trains a uniform distribution over all its optimal moves.
- **Loss**: cross-entropy + softmax with a low learning rate (0.02), gradient clipping and per-epoch weight clipping to stay stable.
- **Result**: once trained, the brain responds optimally from any position on either side - you can beat it only by drawing.

An educational demo that shows a policy network learning to never lose, live in the browser.

---

## Ecosystem

This project is part of the **Smart Legion Lab** from-scratch neural-network ecosystem - a collection of eight independent demos in pure JavaScript, each with live visualization, model export/import, a responsive 3-column layout and built-in Help/About dialogs. Every app lives in its own standalone repository; the collection page is [from-scratch-neural-networks](https://github.com/smartlegionlab/from-scratch-neural-networks) with the full index at [interactive.html](https://smartlegionlab.github.io/interactive.html).

| # | Project                       | Network          | Learns                       | Repository                                                                                                       | Live demo                                                                                         |
|---|-------------------------------|------------------|------------------------------|------------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------|
| 1 | Boolean-Logic Neural Network  | 2 → 3 → 1        | XOR / AND / OR / NAND / XNOR | [logic-gates-neural-network](https://github.com/smartlegionlab/logic-gates-neural-network)                       | [try it](https://smartlegionlab.github.io/interactive/logic-gates-neural-network.html)            |
| 2 | Handwritten-Digit Recognition | 144 → 24 → 10    | Handwritten digits 0-9       | [digit-recognition-neural-network](https://github.com/smartlegionlab/digit-recognition-neural-network)           | [try it](https://smartlegionlab.github.io/interactive/digit-recognition-neural-network.html)      |
| 3 | X / O Shape Recognition       | 64 → 12 → 2      | The letters X and O          | [x-o-recognition-neural-network](https://github.com/smartlegionlab/x-o-recognition-neural-network)               | [try it](https://smartlegionlab.github.io/interactive/x-o-recognition-neural-network.html)        |
| 4 | Name Gender Classifier        | 2,746 → 48 → 1   | Gender from RU/EN names      | [name-gender-classifier-neural-network](https://github.com/smartlegionlab/name-gender-classifier-neural-network) | [try it](https://smartlegionlab.github.io/interactive/name-gender-classifier-neural-network.html) |
| 5 | Chiptune Composer             | 53 → 48 → 12+r   | Compose 8-bit chiptune live  | [chiptune-composer-neural-network](https://github.com/smartlegionlab/chiptune-composer-neural-network)           | [try it](https://smartlegionlab.github.io/interactive/chiptune-composer-neural-network.html)      |
| 6 | RGB Color Name Guesser        | 3 → 24 → 12      | Names any RGB color          | [rgb-color-name-guesser-neural-network](https://github.com/smartlegionlab/rgb-color-name-guesser-neural-network) | [try it](https://smartlegionlab.github.io/interactive/rgb-color-name-guesser-neural-network.html) |
| 7 | Morse Decoder                 | 10 → 16 → 36     | Morse code A-Z and 0-9       | [morse-decoder-neural-network](https://github.com/smartlegionlab/morse-decoder-neural-network)                   | [try it](https://smartlegionlab.github.io/interactive/morse-decoder-neural-network.html)          |
| 8 | Tic-Tac-Toe Brain             | 27 → 48 → 32 → 9 | Perfect Tic-Tac-Toe play     | [tic-tac-toe-brain-neural-network](https://github.com/smartlegionlab/tic-tac-toe-brain-neural-network)           | [try it](https://smartlegionlab.github.io/interactive/tic-tac-toe-brain-neural-network.html)      |

Each app is served the same way: run a local server (`python -m http.server 8000`) or open the GitHub Pages demo link above; no build step and no internet connection required.

---

## License

This project is licensed under the **BSD 3-Clause License** - see [LICENSE](LICENSE).

---

**Author:** Alexander Suvorov · **Repository:** [github.com/smartlegionlab/tic-tac-toe-brain-neural-network](https://github.com/smartlegionlab/tic-tac-toe-brain-neural-network)

