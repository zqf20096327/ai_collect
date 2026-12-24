# CNN-Visualizer

Draw a digit and watch a convolutional neural network ([CNN](https://en.wikipedia.org/wiki/Convolutional_neural_network)) process it in 3D, in a single [Processing](https://processing.org/) sketch.

Status: finished in 2023. The layer-by-layer animated version of the same network is [Conv-Visualizer](https://github.com/okdalto/Conv-Visualizer).

![CNN-Visualizer running](gif/cnn.gif)

[Video](https://www.youtube.com/watch?v=enjnRVUoH9g) · Making-of ([English](https://okdalto.github.io/en/neural-network-visualization/), [한국어 제작기](https://okdalto.github.io/work/neural-network-visualization/))

## What it shows

All layers are on screen at once and update while you draw. The network has four convolutional layers and two fully connected layers:

| Layer | Output size (channels × height × width) |
|---|---|
| Input | 1 × 32 × 32 |
| Convolution 1 | 16 × 16 × 16 |
| Convolution 2 | 32 × 8 × 8 |
| Convolution 3 | 32 × 4 × 4 |
| Convolution 4 | 32 × 2 × 2 |
| Flatten | 128 |
| Fully connected 1 | 128 |
| Fully connected 2, softmax | 10 |

Every convolution uses 3 × 3 filters, padding 1 and stride 2, followed by ReLU.

## Run

1. Install [Processing](https://processing.org/download/).
2. In the Processing editor, open the library manager (Sketch > Import Library) and install [PeasyCam](https://mrfeinberg.com/peasycam/). The sketch does not start without it.
3. Clone or download this repository:

   ```bash
   git clone https://github.com/okdalto/CNN-Visualizer.git
   ```

4. Open `conv/conv.pde` and press Run. The sketch opens full screen.

Keep the folder name `conv`: Processing needs the folder and the main `.pde` file to have the same name.

## Controls

| Input | Action |
|---|---|
| Drag in the square on the right | Draw a digit |
| `Space` | Clear the drawing |
| Drag, wheel on the left | Orbit and zoom (PeasyCam) |
| `Esc` | Quit |

## How it works

I trained the network in [PyTorch](https://pytorch.org/) and saved the weights and biases as text files, which are in `conv/data`. The sketch loads them and runs the network itself: the convolution is in `Conv2D.pde` and the fully connected layers are in `MLP.pde`. The other classes draw the tensors as boxes and move the filters between them.

## The series

| Year | Project | Network | Runs on |
|---|---|---|---|
| 2019 | [VisualizeMNIST](https://github.com/okdalto/VisualizeMNIST) ([web](https://okdalto.github.io/VisualizeMNIST_web/)) | MLP | Processing, browser |
| 2023 | **CNN-Visualizer** | CNN, all layers at once | Processing |
| 2024 | [Conv-Visualizer](https://github.com/okdalto/Conv-Visualizer) | CNN, step by step | Processing + OpenGL |
| 2026 | [GPT-Visualizer](https://github.com/okdalto/GPT-Visualizer) | GPT | Python + OpenGL |

## Credits

[PeasyCam](https://mrfeinberg.com/peasycam/) by Jonathan Feinberg, not included here. [magnusviri](https://github.com/magnusviri) contributed the macOS fix.

## License

[LGPL-3.0](LICENSE.md)
