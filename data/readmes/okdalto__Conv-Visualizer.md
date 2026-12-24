# Conv-Visualizer

A step-by-step 3D animation of a convolutional neural network classifying a digit you draw, made with Processing and OpenGL instancing.

Status: finished in 2024 and shown at [Design Korea 2024](https://designkorea.kidp.or.kr/).

![Conv-Visualizer](assets/DSC00115.JPG)

[![Video: CNN (Convolutional Neural Network) Visualization](https://img.youtube.com/vi/gqsYY4LKwFI/0.jpg)](https://www.youtube.com/watch?v=gqsYY4LKwFI)

[Video](https://www.youtube.com/watch?v=gqsYY4LKwFI) · Making-of ([English](https://okdalto.github.io/en/neural-network-visualization/), [한국어 제작기](https://okdalto.github.io/work/neural-network-visualization/))

## What it shows

You draw a digit in one window. The other window plays the network's inference on it, one layer after another: filters slide over the input and collapse into the next layer, the last feature maps unroll into a vector, and each row of weights in the fully connected layers lands on that vector and becomes one value of the next layer.

| Step | Output size (channels × height × width) |
|---|---|
| Input | 1 × 32 × 32 |
| Convolution 1 | 16 × 16 × 16 |
| Convolution 2 | 32 × 8 × 8 |
| Convolution 3 | 32 × 4 × 4 |
| Convolution 4 | 32 × 2 × 2 |
| Reshape | 128 |
| Fully connected 1 | 128 |
| Fully connected 2, softmax | 10 |

Every convolution uses 3 × 3 filters, padding 1 and stride 2, followed by ReLU. There is no pooling layer; the stride does the downsampling.

## Run

You need [Processing](https://processing.org/download/) and two libraries: [oscP5](https://www.sojamo.de/libraries/oscp5/) and [PeasyCam](https://mrfeinberg.com/peasycam/). Install both from the library manager in the Processing editor (Sketch > Import Library).

```bash
git clone https://github.com/okdalto/Conv-Visualizer.git
```

The project is two sketches that run at the same time:

1. Open `visualizer/visualizer.pde` and run it. It fills display 2.
2. Open `drawing/drawing.pde` and run it. It fills display 1.
3. Draw a digit in the square and press **Predict**.

Start the visualizer first. A digit sent while it is not running is lost.

**One monitor:** comment out `fullScreen(P3D, 2);` in `visualizer/visualizer.pde`, which leaves the 600 × 600 window set on the line above it, and replace `fullScreen(1);` in `drawing/drawing.pde` with `size(1400, 1000);`.

**Two computers:** change `127.0.0.1` in `drawing/drawing.pde` to the address of the computer running the visualizer. The visualizer listens on UDP port 12000.

## Controls

| Window | Input | Action |
|---|---|---|
| Drawing | Drag in the square | Draw |
| Drawing | **Predict** button | Send the digit and clear the square |
| Visualizer | Mouse drag, wheel | Orbit and zoom (PeasyCam) |
| Visualizer | `c` | Play the animation again from the first layer |
| Visualizer | `q` `w` `e` `r` `t` `y` `u` `i` `o` `p` | Go to saved camera view 1 2 3 4 5 6 7 8 9 0 |
| Visualizer | `0`–`9` | Save the current camera view in that slot |
| Both | `Esc` | Quit |

The number keys overwrite files in `visualizer/data` without asking. Slots 1–5 are the views the animation itself moves through; `git checkout -- visualizer/data` brings them back. Slots 6–9 and 0 are empty until you save one.

## How it works

- **Inference from scratch.** Matrix multiplication, convolution, ReLU and softmax are written in Processing (`Tensor.pde`, `Conv2D.pde`, `MLP.pde`) and were checked against PyTorch. Training was done in PyTorch; the weights are text files in `visualizer/data`.
- **Two sketches, one message.** The drawing sketch sends its 32 × 32 canvas as a single Open Sound Control (OSC) message.
- **Instancing.** Processing spends one draw call per box, which is too slow for this many boxes. The visualizer goes through PJOGL to OpenGL, puts position, size and color in vertex buffers, and draws each tensor with one instanced call.
- **Outlines.** Custom shaders cannot use Processing's `stroke`, so the boxes are first drawn slightly larger in white with front faces culled, then drawn again on top.

The making-of linked above tells the longer story, from the first MLP version to this one.

## Known limits

- There is no sound. No code plays the `.wav` files in `visualizer/data/music`.
- The visualizer needs OpenGL 4: it asks for a GL4 context and its shaders are `#version 400 core`. macOS support is unconfirmed.
- The drawing square sits at a fixed pixel position and needs a display at least 900 pixels high.

## Why

This started when I was learning from the book *Deep Learning from Scratch*. Could a series of matrix multiplications and simple activation functions really classify handwritten digits? It seemed too simple, so I built everything from matrix multiplication up to see it for myself.

As Arthur C. Clarke wrote, *"Any sufficiently advanced technology is indistinguishable from magic."* This project shows the arithmetic behind the magic.

## The series

| Year | Project | Network | Runs on |
|---|---|---|---|
| 2019 | [VisualizeMNIST](https://github.com/okdalto/VisualizeMNIST) ([web](https://okdalto.github.io/VisualizeMNIST_web/)) | MLP | Processing, browser |
| 2023 | [CNN-Visualizer](https://github.com/okdalto/CNN-Visualizer) | CNN, all layers at once | Processing |
| 2024 | **Conv-Visualizer** | CNN, step by step | Processing + OpenGL |
| 2026 | [GPT-Visualizer](https://github.com/okdalto/GPT-Visualizer) | GPT | Python + OpenGL |

## Credits

[oscP5](https://www.sojamo.de/libraries/oscp5/) by Andreas Schlegel and [PeasyCam](https://mrfeinberg.com/peasycam/) by Jonathan Feinberg. Neither is included here.

## License

[GPL-3.0](LICENSE)
