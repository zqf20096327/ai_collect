# VisualizeMNIST

Draw a digit and watch a small neural network recognize it in real time, in 3D. Made with [Processing](https://processing.org/).

Status: finished in 2019, kept for reference. For a convolutional network see [Conv-Visualizer](https://github.com/okdalto/Conv-Visualizer), and for a GPT see [GPT-Visualizer](https://github.com/okdalto/GPT-Visualizer).

![A digit drawn with the mouse passing through the network](Images/visualizeMNIST.gif)

[Try it in the browser](https://okdalto.github.io/VisualizeMNIST_web/) · [Video](https://youtu.be/WQYCK1YpsjE?t=0s) · Making-of ([English](https://okdalto.github.io/en/neural-network-visualization/), [한국어 제작기](https://okdalto.github.io/work/neural-network-visualization/))

## What it shows

The left half of the window shows every layer as a grid of boxes, brighter for larger values. The right half is where you draw. The network is a multilayer perceptron with three weight matrices:

| Layer | Values | Drawn as |
|---|---|---|
| Input | 784 | 28 × 28 |
| Hidden 1, ReLU | 128 | 8 × 16 |
| Hidden 2, ReLU | 16 | 4 × 4 |
| Output, softmax | 10 | one box per digit |

## Run

1. Install [Processing](https://processing.org/download/).
2. In the Processing editor, open the library manager (Sketch > Import Library) and install [PeasyCam](https://mrfeinberg.com/peasycam/).
3. Clone or download this repository:

   ```bash
   git clone https://github.com/okdalto/VisualizeMNIST.git
   ```

4. Open `VisualizeMnist/VisualizeMnist.pde` and press Run.

## Controls

| Input | Action |
|---|---|
| Drag on the right half | Draw a digit |
| Any key | Clear the drawing |
| Drag, wheel on the left half | Orbit and zoom (PeasyCam) |
| `Esc` | Quit |

The probability of each digit is also printed to the console. Set `visualizeLines` to `true` at the top of the sketch to draw the connections between layers.

## How it works

I trained the network on the MNIST dataset in Python and exported the weights as text files, which are in `VisualizeMnist/data`. The sketch loads them and runs the network itself, with my own matrix multiplication and activation functions.

MNIST digits are preprocessed to sit in the center of the image, so at first the network was less accurate when the drawing was a little off center. I used data augmentation in training to reduce this.

## The series

| Year | Project | Network | Runs on |
|---|---|---|---|
| 2019 | **VisualizeMNIST** ([web](https://okdalto.github.io/VisualizeMNIST_web/)) | MLP | Processing, browser |
| 2023 | [CNN-Visualizer](https://github.com/okdalto/CNN-Visualizer) | CNN, all layers at once | Processing |
| 2024 | [Conv-Visualizer](https://github.com/okdalto/Conv-Visualizer) | CNN, step by step | Processing + OpenGL |
| 2026 | [GPT-Visualizer](https://github.com/okdalto/GPT-Visualizer) | GPT | Python + OpenGL |

More of my work is on [Instagram](https://www.instagram.com/okdalto/).

## Credits

[PeasyCam](https://mrfeinberg.com/peasycam/) by Jonathan Feinberg, not included here.

## License

[GPL-3.0](LICENSE)
