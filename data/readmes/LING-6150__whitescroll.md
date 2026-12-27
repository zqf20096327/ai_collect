# Whitescroll

**An AI whiteboard that checks its math.** Ask about a step, change a value and compare results. In the full app, Lean 4 rules check the inputs and results of supported calculations.

**[Try it in your browser →](https://ling-6150.github.io/whitescroll/)** · [30-second trailer](docs/whitescroll-trailer.mp4) · [Connect a model](#set-up-the-full-app) · [简体中文](README.zh-CN.md)

**A block slides uphill. Which way does friction point?** Draw your arrow or pick a direction, then select **Check prediction**. No installation or API key needed.

[![Try the ramp lesson. Compare your prediction with the red friction arrow.](docs/whitescroll-trailer.gif)](https://ling-6150.github.io/whitescroll/)

*The [trailer](docs/demo.md#whitescroll-trailer) uses a pre-generated circuit reply. The Calculated mark is a preview feature.*

## Try three more experiments

Select **Continue** after checking your prediction. The demo runs without a live model. The ramp and parabola are built in. The two saved classes offer precomputed comparisons for the listed values.

| In the demo | Try this | Watch what changes |
| --- | --- | --- |
| **Try algebra** | Open **Explore graph** and drag the vertex | Both forms of the quadratic update together |
| **Examples → Series circuit** | Tap **4 Ω**, choose **8**, then **Compare** | Current falls from 1 A to 0.75 A |
| **Examples → Kinetic energy** | Tap **v (m/s) = 4**, choose **6**, then **Compare** | Energy rises from 48 J to 108 J |

## Set up the full app

To generate lessons and ask your own questions, run these commands from the repository root with Python 3.11+ (use `python3` if needed).

```sh
python -B -m src.server check --no-model
python -B -m src.server --no-model
```

`--no-model` skips loading local Qwen. Open the printed address, connect a teaching model in [Model settings](docs/guide.md#model-settings) and choose **New class**. You can leave illustrations off.

Choose **Replay** for silent playback, or set up [Kokoro](docs/guide.md#take-a-class) and choose **Listen** for narration. Tap a label to ask about it. **Resume** restarts the interrupted sentence.

Classes stay in your browser. [Export a copy](docs/guide.md#share-an-editable-class) before clearing site data. Hosted models receive questions and relevant lesson content. Cloud image services receive scene descriptions, even with a local tutor. Charges may apply.

## What gets checked

Ask for **displacement only** after 5 s at an initial velocity of 7 m/s and a constant acceleration of −2 m/s². The tool computes both displacement and final velocity. The board should show **10 m**. Even a correct **−3 m/s** would answer the wrong question.

For supported tasks, a second model call reads the prompt without seeing the proposed answer. [Lean rules](src/lean/Guards.lean) compare details such as the target quantity, sign and units. Unresolved disagreements block the result. Both readings can still be wrong. Ordinary prose and floating-point estimates have no formal proof.

[Worked examples and limits](docs/verification.md) · [Native Lean and generated rules](docs/lean-runtime.md#choose-a-backend)

## Try it offline

Run `python -B -m src.trial` from the repository root with Python 3.11+ and open `tmp/whitescroll-trial.html` in desktop Chrome. No extra packages required. [Walkthrough](docs/demo.md#offline-demo) · [Host the demo](docs/guide.md#try-the-static-demo)

## Reuse from an MCP client

MCP clients can draw diagrams, run calculations and edit a section you share through **Allow MCP edits**. Direct tool calls use the same domain checks. They take your arguments as supplied and skip the model’s natural-language review.

[Connect a client](docs/mcp.md#setup) · [Examples](docs/mcp-examples.md) · [Tool reference](docs/mcp.md#tools-and-resources)

## Machine settings

[Local Qwen](docs/guide.md#local-runtime) · [Machine settings](docs/guide.md#machine-settings) · [Full guide](docs/guide.md) · [Development checks](docs/guide.md#development-and-checks) · [Research](RESEARCH.md)

## License

Whitescroll’s original code, icons, vector illustrations and lesson templates use the [MIT + No Capture License (MITNC-1.1)](LICENSE). This source-available license permits commercial use subject to the exclusions in Section 2. See [license scope and third-party materials](THIRD_PARTY.md) for recordings, model outputs and external tools.
