# WhiteScroll
**An interactive AI whiteboard with Lean 4 verification.**
WhiteScroll is an interactive AI whiteboard for teaching and learning. Pause a lesson, ask a question, draw on the board or change a measurement. A language model interprets your request. Rules defined in Lean 4 check supported calculations, diagrams and edits.

[Try online](https://ling-6150.github.io/whitescroll/board.html#friction) · [Try it offline](#try-it-offline) · [Set up the full app](#set-up-the-full-app) · [User guide](docs/guide.md) · [MCP](#reuse-from-an-mcp-client) · [简体中文](README.zh-CN.md)

[![Predict friction on a ramp, ask about a voltage drop, drag a parabola, construct a regular 17-gon and solve a point puzzle.](docs/whitescroll-trailer.gif)](docs/whitescroll-trailer.mp4)

[Watch the 30-second trailer](docs/whitescroll-trailer.mp4) · [Bilingual transcript](docs/demo.md#whitescroll-trailer) · [Geometry](#demo-lesson--gausss-17-gon) · [Modern theorems](#demo-lesson--no-three-in-a-line)

## Demo lesson — Gauss’s 17-gon

Can you divide a circle into 17 equal parts using only a compass and an unmarked straightedge?

[![A compass marks equal chords around a circle to complete a regular 17-gon.](docs/gauss-17-preview.gif)](https://ling-6150.github.io/whitescroll/demo/gauss-17.html)

[**Open the interactive lesson**](https://ling-6150.github.io/whitescroll/demo/gauss-17.html) · [Watch the 19-second GIF](docs/gauss-17-preview.gif)

Select **Play lesson** for the two-minute walkthrough or jump to step 9 to try the compass yourself.

## Demo lesson — No three in a line

Can you choose five of ten points so that no three lie on a line? This puzzle introduces **Erdős problem 846**, one of the results reported in [*Science*](https://www.science.org/doi/10.1126/science.aej2213).

[![Choose five points, turn graph edges into points and switch edge colors to see a new one-color triangle appear.](docs/erdos-846-preview.gif)](https://ling-6150.github.io/whitescroll/demo/erdos-846.html)

[**Open the interactive lesson**](https://ling-6150.github.io/whitescroll/demo/erdos-846.html) · [Watch the 20-second GIF](docs/erdos-846-preview.gif) · [Proof and sources](docs/demo.md#interactive-lessons)

Try the puzzle in step 2, then switch edge colors in step 7. Open **Lesson notes** to see how one infinite set of points can satisfy both conditions.

- From every finite sample, you can keep at least half the points with no three in a line.
- Every coloring of the whole set with finitely many colors puts three points of the same color on a line.

## Try it offline

The preset lessons work without an account, model or API key. With Python 3.11 or newer, run the following command from the repository root.

```sh
python -B -m src.trial
```

Open `tmp/whitescroll-trial.html` in desktop Chrome and choose **Examples**. The [offline guide](docs/guide.md#try-the-static-demo) walks through the lessons, preset questions and comparisons.

## Set up the full app

To create lessons and ask your own questions, start the server with local model loading disabled.

```sh
python -B -m src.server check --no-model
python -B -m src.server --no-model
```

Open the address printed in the terminal. Choose a hosted provider in **Model settings**, then select **New class**.

Classes stay in your browser. [Export a copy](docs/guide.md#share-an-editable-class) before clearing site data. Hosted tutors receive questions and relevant lesson content. Cloud image services receive scene descriptions. Charges may apply.

### Machine settings

[Configure paths and startup checks](docs/guide.md#machine-settings) · [Choose a model](docs/guide.md#model-settings) · [Run locally](docs/guide.md#local-runtime) · [Choose a Lean backend](docs/lean-runtime.md#choose-a-backend)

## What gets checked

For calculations, a separate model call reads the request without seeing the proposed result. For ordinary replies and cards, a reviewer sees the final text and checks it against the request. Rules defined in Lean check the structured decisions. Unresolved disagreements block the result. Both readings can still share a mistake.

| Task | What WhiteScroll checks |
| --- | --- |
| [Linear proofs](docs/lean-operations.md#proofs-证明) | Native Lean proves the formal implication. A separate review checks that it matches the request. |
| [Subject worksheets](docs/lean-operations.md#worksheets-学科计算) | Exact calculations or checks on inputs, output bounds and displayed precision for estimates. |
| Chat replies and cards | The review must cover the goal, givens, conditions and units, and cite the request verbatim. |
| [Diagrams and charts](docs/lean-operations.md#charts-and-algebra-图表与代数) | Source values, labels, calculations and supported geometric relationships. |
| [Lessons and board edits](docs/lean-operations.md#shared-checks-共用核验) | Quiz targets, playback order, links and layout constraints. |

Ordinary explanations and numerical estimates carry no formal proof. See the [complete coverage reference](docs/lean-operations.md) and [runtime checks](docs/lean-runtime.md#coverage).

### Why Lean verification matters

An LLM can solve the wrong problem correctly. [Lean rules](docs/lean-runtime.md#guard-audit) help catch mismatches before students see the result.

| Modeling error | Example | Blocked per model |
| --- | --- | --- |
| [Unit conversion](docs/deepseek-confirmation-audit.md#final-unit-checks) | Mixing grams and kilograms made [DeepSeek’s heat calculation 1,000× too large](docs/deepseek-confirmation-audit.md#unit-errors-and-final-checks). | `●●●●●●●●●●●` 11/11 |
| [Inputs and goals](docs/issue-audit.md#follow-up-on-calculation-inputs-26-december-2026) | Changing the given voltage or solving for the wrong quantity | `●●●●●` 5/5 |
| [Missing steps](docs/deepseek-confirmation-audit.md#results) | Stopping at base area when asked for volume | `●●●●` 4/4 |
| [Circuit connections](docs/deepseek-confirmation-audit.md#results) | Giving one junction conflicting labels on two branches | `●●●` 3/3 |
| [Diagram relationships](docs/deepseek-confirmation-audit.md#paired-sketch-review) | Reversing an arrow or swapping two labels | `●●●` 3/3 |

Each dot represents one deliberately flawed draft that WhiteScroll blocked with both DeepSeek Flash and GPT-6.2 Sol. These targeted tests don’t measure how often models make each mistake.

## Reuse from an MCP client

[Connect a client](docs/mcp.md#setup) or list the available tools without loading a model.

```sh
python -B -m src.mcp tools
```

Use the input schema returned by `tools/list` to choose an argument form. Direct calls validate the arguments you supply. If automatic planning returns a clarification, show the question and include the answer in the next call. For shared board edits, enable **Allow MCP edits**, read `wb_get_scene` before each edit and send the current revision.

[Diagram arguments](docs/mcp.md#diagram-arguments) · [Tool calls and schemas](docs/mcp.md#tools-and-resources) · [Edit a shared section](docs/mcp.md#editing-a-shared-section) · [Development checks](docs/guide.md#development-and-checks) · [Design and measurements](RESEARCH.md)

## License

WhiteScroll’s original code, icons, vector illustrations and lesson templates use the [MIT + No Capture License (MITNC-1.1)](LICENSE). This source-available license permits commercial use subject to the exclusions in Section 2. See [license scope and third-party materials](THIRD_PARTY.md) for recordings, model outputs and external tools.

The online demo is built separately. Its [homepage footer](https://ling-6150.github.io/whitescroll/#run) links to the license for that build.
