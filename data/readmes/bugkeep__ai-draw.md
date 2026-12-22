<div align="center">
  <h1>✦ Draw Agent Studio</h1>
  <p><strong>Describe a drawing. Refine it in chat. Edit it by hand on the same Excalidraw canvas.</strong></p>
  <p>
    <a href="README.zh-CN.md">简体中文</a> ·
    <a href="#quick-start">Quick start</a> ·
    <a href="#demos">Demos</a> ·
    <a href="docs/model-settings.en.md">Models</a> ·
    <a href="https://github.com/bugkeep/ai-draw/releases">Releases</a>
  </p>
  <p>
    <a href="https://github.com/bugkeep/ai-draw/actions/workflows/ci.yml"><img src="https://github.com/bugkeep/ai-draw/actions/workflows/ci.yml/badge.svg?branch=main" alt="CI on main"></a>
    <a href="LICENSE"><img src="https://img.shields.io/github/license/bugkeep/ai-draw?style=flat-square" alt="MIT license"></a>
    <a href="https://github.com/bugkeep/ai-draw/stargazers"><img src="https://img.shields.io/github/stars/bugkeep/ai-draw?style=flat-square&amp;label=stars&amp;color=265c99" alt="GitHub stars"></a>
  </p>
</div>

<p align="center">
  <a href="docs/assets/lighthouse.png"><img width="46%" src="docs/assets/lighthouse.png" alt="Moonlit lighthouse and sailboat drawn through conversation"></a>
  <a href="docs/assets/research-flowchart.png"><img width="52%" src="docs/assets/research-flowchart.png" alt="Multimodal RAG workflow with parallel retrieval paths and an evaluation loop"></a>
</p>

**ai-draw** is a self-hosted drawing app. Ask for a flowchart, drag a box into place, then ask the agent to add a feedback loop. The labels, arrows and pen strokes stay editable. Each canvas keeps its own conversation and undo history.

**Try it without a model.** Download the [café scene](docs/assets/cafe-structural-memory-full-20261022.excalidraw) using GitHub’s **Download raw file** button. Open the file in Excalidraw and double-click either `CAFE` sign to rename it. [View the original drawing](docs/assets/cafe-structural-memory-full-20261022.png)

## Demos

Expand a recording or use the MP4 links below. The videos skip waiting time and speed up parts of the drawing process.

<details>
<summary><strong>Moonlit lighthouse</strong> · Refine an illustration in chat</summary>

https://github.com/user-attachments/assets/7714f650-9fae-4703-bc8d-e0e7c9602668

[Full video](docs/assets/language-demo.mp4?raw=true) · [PNG](docs/assets/lighthouse.png)

</details>

<details>
<summary><strong>Research flowchart</strong> · Add branches and a feedback loop</summary>

https://github.com/user-attachments/assets/d940e09e-315d-4c90-b445-78f5c335a306

[Full video](docs/assets/research-demo.mp4?raw=true) · [PNG](docs/assets/research-flowchart.png) · [SVG](docs/assets/research-flowchart.svg)

</details>

<details>
<summary><strong>Sunflowers on a windowsill</strong> · Finish a sketch by hand</summary>

https://github.com/user-attachments/assets/a49c6592-7d0c-42b2-9ead-c513bdab30bf

[Full video](docs/assets/drawing-demo.mp4?raw=true) · [PNG](docs/assets/sunflower.png)

</details>

## Quick start

Use **Python 3.11+**, **Node.js 20.19+** and a model that supports **image input and tool calling**. Windows also needs **Chrome**. These instructions follow the `main` branch.

```bash
git clone https://github.com/bugkeep/ai-draw.git
cd ai-draw
```

### Windows

Double-click **`install.bat`**. It creates a Python environment, builds the frontend and checks browser rendering. When installation finishes, double-click **`start.bat`**. Use just `start.bat` on subsequent launches. [Windows troubleshooting (中文)](docs/windows-install.md)

### macOS / Linux

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
cd frontend-app
npm ci
npm run build
npx playwright install --with-deps chromium
cd ..
python run.py
```

For later launches, run `source .venv/bin/activate` and `python run.py` from the project directory.

### Connect a model

Open <http://127.0.0.1:8000>. The interface uses Chinese labels.

1. Open **Settings** (`设置`). Choose a provider, enter the model ID and supply the endpoint and credentials it needs. Options include OpenAI, Claude, Gemini, Ark, Ollama and OpenAI-compatible servers.
2. Click **Test connection** (`测试连接`). This sends an image and checks tool calls. A hosted provider may charge for the test and subsequent drawing requests.
3. Once the test passes, click **Save** (`保存配置`), then **Back to canvas** (`返回画布`).

[Provider settings](docs/model-settings.en.md) · [Hosting and backups](docs/deployment.en.md)

## Try these prompts

Send the two prompts in a row on the same canvas. Use **New** (`新建`) to start another drawing.

| Drawing | First prompt | Follow-up |
| --- | --- | --- |
| Flowchart | Draw a research workflow with three stages. Prepare documents, retrieve evidence, then generate an answer. | Add a decision diamond labeled “Enough evidence?” before generation. Route “No” back to retrieval. |
| Lighthouse | Draw a lighthouse under the moon with a small sailboat to its left. | Make the sea a deeper teal and brighten the beam. Keep the boat where it is. |

Use the pen, text or selection tool to make final changes. The app saves your canvas automatically. Under **Export** (`导出作品`), choose **Excalidraw** to keep editing individual objects, **SVG** for a vector graphic, or **PNG**, **JPG** or **WebP** for a rendered image.

## How it works

The main agent can edit shapes, text and connectors directly. For freehand work, it assigns parts of the drawing to agents with private drafts. It can preview each result on the shared canvas, ask for revisions and apply accepted changes. Manual edits and agent actions both update the same versioned document.

| Follow a change | Implementation | Related tests |
| --- | --- | --- |
| A drawing agent resumes work on a draft | [Drawing memory](studio/child_drawing_memory.py) | [Memory tests](tests/test_child_drawing_memory.py) |
| You drag a shape while edits arrive | [Manual edits](studio/manual_edits.py) | [Conflict tests](tests/test_manual_edits.py) |
| The editor receives a scene update | [Scene patches](frontend-app/src/scenePatch.js) | [Sync tests](frontend-app/src/scenePatch.test.js) |

The [XERJ Corpus Hub](https://hub.xerj.org/corpus/bugkeep--ai-draw) indexes a snapshot of ai-draw for code search. Its [selected commit](https://github.com/bugkeep/ai-draw/commit/1cf2d4903e343debefeec1ee31e482728ff14ab4) shows how drawing agents track checkpoints and remember earlier work.

## Feedback and contributions

I’m [@bugkeep](https://github.com/bugkeep), the creator and maintainer of ai-draw. I’m tracking [drawing quality and latency](https://github.com/bugkeep/ai-draw/issues/44) and [updates during long drawing sessions](https://github.com/bugkeep/ai-draw/issues/45).

Share a drawing or [open an issue](https://github.com/bugkeep/ai-draw/issues/new/choose). For a drawing bug, include the prompt, the edit you expected, what happened, the model and the task status. Remove API keys and private canvas data.

[Contributing](CONTRIBUTING.md) · [Development](docs/development.en.md) · [Architecture (中文)](docs/studio-architecture.md) · [MIT license](LICENSE)
