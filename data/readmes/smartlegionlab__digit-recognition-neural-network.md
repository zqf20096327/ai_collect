# digit-recognition-neural-network

[![GitHub release (latest by date)](https://img.shields.io/github/v/release/smartlegionlab/digit-recognition-neural-network)](https://github.com/smartlegionlab/digit-recognition-neural-network/releases)
![GitHub top language](https://img.shields.io/github/languages/top/smartlegionlab/digit-recognition-neural-network)
[![GitHub](https://img.shields.io/github/license/smartlegionlab/digit-recognition-neural-network)](https://github.com/smartlegionlab/digit-recognition-neural-network/blob/master/LICENSE)
[![GitHub stars](https://img.shields.io/github/stars/smartlegionlab/digit-recognition-neural-network?style=social)](https://github.com/smartlegionlab/digit-recognition-neural-network/stargazers)
[![GitHub forks](https://img.shields.io/github/forks/smartlegionlab/digit-recognition-neural-network?style=social)](https://github.com/smartlegionlab/digit-recognition-neural-network/network/members)
![Neural Network](https://img.shields.io/badge/neural%20network-MLP-00d2ff)
![From Scratch](https://img.shields.io/badge/from%20scratch-100%25-4fc3f7)
![Pure JavaScript](https://img.shields.io/badge/pure%20JavaScript-ES6-f7df1e)
![Backprop](https://img.shields.io/badge/backpropagation-momentum%20%2F%20SGD-ff5252)
![MSE Loss](https://img.shields.io/badge/loss-exact%20MSE-ff7043)
![Handwritten Digits](https://img.shields.io/badge/digits-0%E2%80%939%20handwritten-ffb74d)
![Auto-gen](https://img.shields.io/badge/data-auto--gen%20hand%20style-00e676)
![Live Visualization](https://img.shields.io/badge/live%20visualization-orbs%20%2B%20graphs-b388ff)
![Model Export](https://img.shields.io/badge/model-export%20%2F%20import-00c853)

An interactive **Handwritten-Digit Recognition** demo - a from-scratch multilayer perceptron (**144 → 24 → 10**) in pure JavaScript that learns to recognize handwritten digits 0-9 live in your browser.

---

## Demo

Try it live: **[Handwritten-Digit Recognition Neural Network](https://smartlegionlab.github.io/interactive/digit-recognition-neural-network.html)** (or serve the repo locally, see Getting started below).

![Handwritten-Digit Recognition Neural Network](data/images/digit-recognition-neural-network.png)

---

## Overview

This standalone application implements the full training pipeline by hand - forward pass, error backpropagation, weight updates with gradient descent - and teaches a network to read digits from a 12×12 grayscale grid. Draw with your mouse, finger or stylus, add samples or auto-generate hand-styled ones, and watch the net learn in real time.

---

## Feature summary

- **Networks trained from scratch** in plain JavaScript (sigmoid activation, exact MSE backpropagation, mini-batch SGD with momentum).
- **144 → 24 → 10 architecture** - 12×12 grayscale input grid, 24 hidden neurons, 10 output digits.
- **Smooth drawing** - vector-styled strokes with anti-aliasing; erase with the **Eraser** button, the **E** key, or the **right mouse button**.
- **Auto-gen** - renders digits like handwriting: vector strokes with random rotation, scale, shear, offset, bends, wobble (jitter), pen-lift gaps and variable thickness (250 samples, 25 per digit).
- **Live prediction** - the percentage beside each output is its confidence; neuron orbs pulse with activation and the wiring visibly reshapes as the net learns.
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

1. Draw a digit **0-9** on the grid with mouse/finger - strokes are smooth and anti-aliased.
2. Tap the matching digit below - it lights up as the active **label**.
3. Press **Save** - a confirmation pops up and the digit's counter grows.
4. Erase with the **Eraser** button, the **E** key, or the **right mouse button** (hold and drag).
5. Press **Auto-gen** to add hand-style samples, then **Start Training**.
6. **Acc** shows % of the dataset answered correctly (live).
7. **Export / Import** saves and loads the trained brain as a JSON file.

---

## Architecture

- **Network**: 144 inputs (12×12 grayscale grid) → 24 sigmoid hidden neurons → 10 sigmoid outputs.
- **Loss**: mean squared error, exact backpropagation, mini-batch SGD with momentum (lr 0.4, momentum 0.9).
- **Auto-gen**: renders digits like handwriting with random rotation, scale, shear, offset, bends, wobble, pen-lift gaps and variable thickness.

An educational demo that shows a small dense network learning to read your handwriting, live in the browser.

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

**Author:** Alexander Suvorov · **Repository:** [github.com/smartlegionlab/digit-recognition-neural-network](https://github.com/smartlegionlab/digit-recognition-neural-network)

