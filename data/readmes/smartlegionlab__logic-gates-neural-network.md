# logic-gates-neural-network

[![GitHub release (latest by date)](https://img.shields.io/github/v/release/smartlegionlab/logic-gates-neural-network)](https://github.com/smartlegionlab/logic-gates-neural-network/releases)
![GitHub top language](https://img.shields.io/github/languages/top/smartlegionlab/logic-gates-neural-network)
[![GitHub](https://img.shields.io/github/license/smartlegionlab/logic-gates-neural-network)](https://github.com/smartlegionlab/logic-gates-neural-network/blob/master/LICENSE)
[![GitHub stars](https://img.shields.io/github/stars/smartlegionlab/logic-gates-neural-network?style=social)](https://github.com/smartlegionlab/logic-gates-neural-network/stargazers)
[![GitHub forks](https://img.shields.io/github/forks/smartlegionlab/logic-gates-neural-network?style=social)](https://github.com/smartlegionlab/logic-gates-neural-network/network/members)
![Neural Network](https://img.shields.io/badge/neural%20network-MLP-00d2ff)
![From Scratch](https://img.shields.io/badge/from%20scratch-100%25-4fc3f7)
![Pure JavaScript](https://img.shields.io/badge/pure%20JavaScript-ES6-f7df1e)
![Backprop](https://img.shields.io/badge/backpropagation-momentum%20%2F%20Adam-ff5252)
![SGD / Adam](https://img.shields.io/badge/optimizers-SGD%20%2F%20Adam-ff7043)
![Logic Gates](https://img.shields.io/badge/gates-XOR%20%2F%20AND%20%2F%20OR%20%2F%20NAND%20%2F%20XNOR-ffb74d)
![Decision Map](https://img.shields.io/badge/visual-decision%20map-b388ff)
![Model Export](https://img.shields.io/badge/model-export%20%2F%20import-00c853)

An interactive **Boolean-Logic Neural Network** - a real multilayer perceptron (**2 → 3 → 1**) written from scratch in pure JavaScript, learning classic logic gates (XOR, AND, OR, NAND, XNOR) live in your browser.

---

## Demo

Try it live: **[Boolean-Logic Neural Network](https://smartlegionlab.github.io/interactive/logic-gates-neural-network.html)** (or serve the repo locally, see Getting started below).

![Boolean-Logic Neural Network](data/images/logic-gates-neural-network.png)

---

## Overview

This standalone application implements the full training pipeline by hand - forward pass, error backpropagation, weight updates with gradient descent. It is a good introduction to why a hidden layer is necessary: a single-layer perceptron cannot learn XOR, because its two "true" inputs sit diagonally and cannot be separated by a straight line.

---

## Feature summary

- **Networks trained from scratch** in plain JavaScript (sigmoid activation, backpropagation, mini-batch gradient descent).
- **2 → 3 → 1 architecture** - 2 inputs, 3 sigmoid hidden neurons, 1 sigmoid output (> 0.5 = true).
- **Five gates** - XOR, AND, OR, NAND, XNOR; switching a function resets the network so each gate trains from zero.
- **Live play** - flip **a** / **b** (switches, or by clicking the input neurons in the network view); the answer turns green when right, red when wrong, with a confidence bar.
- **Auto-stop** - training stops automatically at 4/4 rows correct and the weights freeze.
- **Decision map** - every pixel of the input space is fed through the network and colored by its output; watch it reshape as it learns XOR.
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

1. Pick a logic function: **XOR, AND, OR, NAND, XNOR** - switching resets the network, so you train it again from zero.
2. **Play:** flip **a** / **b** - the answer is green when right, red when wrong, with a confidence bar.
3. **Random / Test all** run quick checks; results flash in the toast.
4. Press **Start Training** or **Fast Learn → 100%**. Training **auto-stops at 4/4 correct** and the weights freeze.
5. Adjust **learning rate** (Precise by default) and pick the **optimizer** (SGD by default, Adam also available).
6. **Export** saves the trained brain as JSON; **Import** loads one back.

**Why XOR is special:** a single-layer perceptron cannot learn XOR - the hidden layer bends the space; watch the decision map reshape as it learns.

---

## Architecture

- **Network**: 2 inputs → 3 sigmoid hidden neurons → 1 sigmoid output (> 0.5 = true).
- **Training**: stochastic mini-batch optimization - SGD with momentum (0.9) (default) or Adam; auto-stops at 4/4 correct.
- **Decision map**: every pixel feeds continuous (a, b) through the brain and colors it by output - blue = false, red = true.

An educational demo that shows a tiny network learning boolean logic, live in the browser.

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

**Author:** Alexander Suvorov · **Repository:** [github.com/smartlegionlab/logic-gates-neural-network](https://github.com/smartlegionlab/logic-gates-neural-network)

