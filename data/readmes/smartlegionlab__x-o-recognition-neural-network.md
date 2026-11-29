# x-o-recognition-neural-network

[![GitHub release (latest by date)](https://img.shields.io/github/v/release/smartlegionlab/x-o-recognition-neural-network)](https://github.com/smartlegionlab/x-o-recognition-neural-network/releases)
![GitHub top language](https://img.shields.io/github/languages/top/smartlegionlab/x-o-recognition-neural-network)
[![GitHub](https://img.shields.io/github/license/smartlegionlab/x-o-recognition-neural-network)](https://github.com/smartlegionlab/x-o-recognition-neural-network/blob/master/LICENSE)
[![GitHub stars](https://img.shields.io/github/stars/smartlegionlab/x-o-recognition-neural-network?style=social)](https://github.com/smartlegionlab/x-o-recognition-neural-network/stargazers)
[![GitHub forks](https://img.shields.io/github/forks/smartlegionlab/x-o-recognition-neural-network?style=social)](https://github.com/smartlegionlab/x-o-recognition-neural-network/network/members)
![Neural Network](https://img.shields.io/badge/neural%20network-MLP-00d2ff)
![From Scratch](https://img.shields.io/badge/from%20scratch-100%25-4fc3f7)
![Pure JavaScript](https://img.shields.io/badge/pure%20JavaScript-ES6-f7df1e)
![No Frameworks](https://img.shields.io/badge/no%20frameworks-yes-00e676)
![Backprop](https://img.shields.io/badge/backpropagation-gradient%20descent-ff5252)
![X / O Shapes](https://img.shields.io/badge/recognition-letters%20X%20and%20O-ffb74d)
![Live Visualization](https://img.shields.io/badge/live%20visualization-orbs%20%2B%20graphs-b388ff)
![Model Export](https://img.shields.io/badge/model-export%20%2F%20import-00c853)

An interactive **X / O Shape Recognition** demo - a real multilayer perceptron (**64 → 12 → 2**) written from scratch in pure JavaScript, learning to tell the letters **X** and **O** apart live in your browser.

---

## Demo

Try it live: **[X / O Shape Recognition Neural Network](https://smartlegionlab.github.io/interactive/x-o-recognition-neural-network.html)** (or serve the repo locally, see Getting started below).

![X / O Shape Recognition Neural Network](data/images/x-o-recognition-neural-network.png)

---

## Overview

This standalone application implements the full training pipeline by hand - forward pass, error backpropagation, weight updates with gradient descent. Draw letters on an 8×8 grid, teach the network with a few samples per letter, and watch it reorganize its weights until it recognizes your handwriting.

Everything rendered on screen corresponds to the actual state of the network: neuron brightness = activation, line thickness = weight magnitude, the loss graph = the true error decreasing as weights update.

---

## Feature summary

- **Networks trained from scratch** in plain JavaScript (sigmoid activation, backpropagation, gradient descent).
- **64 → 12 → 2 architecture** - one input per grid cell, 12 hidden neurons, 2 outputs (X and O).
- **Interactive input** - draw with mouse or finger; **+ This is X** / **+ This is O** add samples and clear the grid automatically.
- **Live prediction** - every stroke triggers an instant guess with a confidence percentage.
- **Scale-aware rendering** - on wide screens all 64 inputs are drawn, on narrow screens every 4th input (16 of 64) to keep the view readable.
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

1. Draw the letter **X** on the 8×8 grid using your finger or mouse.
2. Press **+ This is X** - the drawing is saved to the dataset and the grid clears automatically.
3. Now draw a letter **O** (a ring near the edges of the cells).
4. Press **+ This is O**.
5. Repeat **3-5 times for each letter**, varying the size and position.
6. Press **Start Training**. Watch the loss graph go down.
7. Draw any new X or O - the network instantly shows its guess with a confidence percentage.

---

## Architecture

- **Network**: 64 inputs (one per grid cell) → 12 sigmoid hidden neurons → 2 sigmoid outputs (X and O).
- **Training**: backpropagation with gradient descent, learning rate 0.2, online (sample-by-sample) updates.
- **Purpose**: an educational demo - to watch live how a handful of numbers reorganize until they recognize your handwriting. Trained brains can be saved and loaded as JSON.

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

**Author:** Alexander Suvorov · **Repository:** [github.com/smartlegionlab/x-o-recognition-neural-network](https://github.com/smartlegionlab/x-o-recognition-neural-network)

