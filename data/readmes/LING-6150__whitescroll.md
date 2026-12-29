# WhiteScroll

**An interactive AI whiteboard with Lean 4 verification.**
Pause a lesson to ask about a word, draw a prediction or change a measurement. WhiteScroll uses a language model to interpret your question and Lean 4 rules to check supported calculations and board edits.

> **[Lean 4 coverage](#what-gets-checked)** · **84 exact worksheets** · **36 numerical worksheets with checked inputs** · **6 subjects** · [Complete operation reference](docs/lean-operations.md)

[Try online](https://ling-6150.github.io/whitescroll/board.html#friction) · [Try it offline](#try-it-offline) · [Set up the full app](#set-up-the-full-app) · [User guide](docs/guide.md) · [MCP](#reuse-from-an-mcp-client) · [简体中文](README.zh-CN.md)

Choose **Switch to uphill**, draw a friction arrow from the block and select **Check prediction**. The preset lesson needs no installation, login or API key. To ask your own questions, connect a model in the full app.

[![The block slides uphill. A student draws a friction arrow, checks it and sees the correct downhill direction. Watch the full trailer.](docs/whitescroll-trailer.gif)](https://cdn.jsdelivr.net/gh/LING-6150/whitescroll@main/docs/whitescroll-trailer.mp4)

[Watch the 30-second trailer](https://cdn.jsdelivr.net/gh/LING-6150/whitescroll@main/docs/whitescroll-trailer.mp4) · [Bilingual transcript](docs/demo.md#whitescroll-trailer). The ramp and parabola are built in. The circuit reply was generated ahead of time. The *Calculated* badge is a preview.

## Try it offline

With Python 3.11 or newer, run this from the repository root. The trial needs no extra packages, model or API key.

```sh
python -B -m src.trial
```

Open **`tmp/whitescroll-trial.html`** in desktop Chrome. Choose **Examples → Series circuit**, select **4 Ω**, change it to **8** and press **Compare**. The current falls from 1 A to 0.75 A.

Try [kinetic energy](docs/guide.md#compare-saved-examples), [predict friction on a ramp](docs/guide.md#try-the-30-ramp) or [drag a parabola’s vertex](docs/guide.md#explore-the-parabola). The offline lessons support preset questions and comparisons.

## Set up the full app

For new lessons and free-form questions, start the server with local model loading disabled.

```sh
python -B -m src.server check --no-model
python -B -m src.server --no-model
```

Open the address printed in the terminal. Choose a hosted provider in **Model settings**, then select **New class**. See [the setup guide](docs/guide.md#set-up-the-full-app) for provider and illustration options.

Classes stay in your browser. [Export a copy](docs/guide.md#share-an-editable-class) before clearing site data. Hosted tutors receive questions and relevant lesson content. Cloud image services receive scene descriptions. Charges may apply.

### Machine settings

[Configure paths and startup checks](docs/guide.md#machine-settings) · [Choose a model](docs/guide.md#model-settings) · [Run locally](docs/guide.md#local-runtime) · [Choose a Lean backend](docs/lean-runtime.md#choose-a-backend)

## What gets checked

For supported tasks, a second model call reads the question without seeing the proposed answer. Lean rules compare the two readings. For example, if you ask for displacement, a correct final velocity alone fails the check. [See worked examples](docs/lean-operations.md#worked-examples-核验示例).

| Task | What Lean covers |
| --- | --- |
| [**Linear proofs**](docs/lean-operations.md#proofs-证明) | Native Lean proves formal implications. The review checks variables, assumptions, domain and conclusion. |
| [**Subject worksheets**](docs/lean-operations.md#worksheets-学科计算) | `lean_library` computes exact values. For `python_library`, Lean checks inputs and Python estimates results. |
| [**Arithmetic, science and probability**](docs/lean-operations.md#calculations-计算) | Exact calculations for motion, circuits, chemistry, equations, statistics and uniform draws. |
| [**Charts and algebra**](docs/lean-operations.md#charts-and-algebra-图表与代数) | Rates, areas, slopes, intercepts and bar heights. Percentage change from zero is undefined. |
| [**Geometry and optics**](docs/lean-operations.md#geometry-and-optics-几何与光学) | Coordinates, transformations, intervals, scale readings, areas and shadow reach. |
| [**Networks, circuits and logic**](docs/lean-operations.md#networks-and-logic-网络与逻辑) | Connections, routes, switch states and gate outputs. Toggling one switch preserves the others. |
| [**Text and sketches**](docs/lean-operations.md#text-and-sketches-文本与草图) | Word positions, labels, brackets and pointers. The model supplies the grammatical judgment. |
| [**Lessons and board edits**](docs/lean-operations.md#shared-checks-共用核验) | Requested results, quiz targets, playback order, link direction and layout constraints. |

Worksheets · [Classical physics](docs/lean-operations.md#classical-physics-经典物理) · [Relativity](docs/lean-operations.md#relativity-相对论) · [Quantum physics](docs/lean-operations.md#quantum-physics-量子物理) · [Mathematics](docs/lean-operations.md#mathematics-数学) · [Chemistry](docs/lean-operations.md#chemistry-化学) · [Biology](docs/lean-operations.md#biology-生物学)

**Ordinary explanations and numerical estimates carry no formal proof.** Two readings can share a mistake. [Try an accepted and a rejected input](docs/mcp.md#check-an-input-boundary).

## Reuse from an MCP client

Run `python -B -m src.mcp tools` to list the tools without a model. Direct calls validate your arguments and skip the model’s interpretation. To edit a shared section, enable **Allow MCP edits** and read `wb_get_scene` before each edit. For `wb_move_group`, send the current `revision`, a non-link `target`, `dx` and `dy`. Dependents follow by default. Use `members` for additional objects only and omit links.

For a series circuit, call `solve_science` with `{"op":"series_dc","title":"Compare currents","args":{"volts":12,"ohms":[4,4],"change":{"index":1,"ohms":8}}}`. The index counts from zero along the path. In a visual plan or board chat response, `graphic.series` can include the original `steps`, an `explanation` in English or Chinese and the matching `change`, `after` readings and `proposed` graphic. The replacement refers to a specific load ID. Rendering either graph leaves the other intact.

For example, call `render_geometry` with the following arguments to mark the altitude without revealing the areas. See [the measurement examples](docs/mcp.md#gauges-and-partitions) for other display choices.

```json
{"op":"trapezoid","title":"Altitude","args":{"top":4,"bottom":9,"height":3,"offset":1,"unit":"cm","areas":false,"rightAngle":true}}
```

For a number line with a gap, call `render_geometry` with the following arguments. See [measured diagrams](docs/mcp.md#measured-diagrams) for rays and [curves and lines](docs/mcp.md#curves-and-lines) for intersections.

```json
{"op":"interval","title":"Solution set","args":{"intervals":[{"upper":-3,"includeUpper":false},{"lower":1,"includeLower":true,"upper":5,"includeUpper":false}]}}
```

To hang two loads from a beam, call `render_geometry` with the following arguments. The blank support label leaves the right support unnamed. On the [editable board](docs/mcp.md#geometric-constraints), moving the upper load updates both wires.

```json
{"op":"attachments","title":"Suspended loads","args":{"anchors":[{"position":0.4,"items":["Basket","Hook"]}],"supports":[{"position":"left","label":"P"},{"position":"right","label":""}]}}
```

Use `render_geometry` for a [sliding block or refraction diagram](docs/mcp.md#forces-and-light-rays). For a point light, call `render_shadow` with the following [screen projection](docs/mcp.md#shadow-diagrams). The two edge rays reach the screen at heights of 2 and 8 cm.

```json
{"op":"shadow","title":"Shadow on a screen","args":{"surface":"screen","source":"Lamp","blocker":"Card","receiver":"Screen","umbra":"Shadow","projection":{"lightSide":"left","language":"en","measurements":[{"sourceHeight":5,"blockerBottom":3,"blockerTop":7,"screenHeight":10,"sourceDistance":8,"receiverDistance":4,"unit":"cm"}]}}}
```

For a [read-only layout check](docs/layout-audit.md), capture the scene at the zoom you want to review. When available, `render.view` includes the smallest visible font size in CSS pixels and the overlap between lines within each object.

[Connect a client](docs/mcp.md#setup) · [Try a tool call](docs/mcp.md#try-a-local-call) · [Edit a shared section](docs/mcp.md#editing-a-shared-section) · [Development checks](docs/guide.md#development-and-checks) · [Design and measurements](RESEARCH.md)

## License

WhiteScroll’s original code, icons, vector illustrations and lesson templates use the [MIT + No Capture License (MITNC-1.1)](LICENSE). This source-available license permits commercial use subject to the exclusions in Section 2. See [license scope and third-party materials](THIRD_PARTY.md) for recordings, model outputs and external tools.

The online demo is built separately. Its [homepage footer](https://ling-6150.github.io/whitescroll/#run) links to the license for that build.
