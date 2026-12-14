<p align="center">
  <img src="assets/logo.svg" width="88" height="88" alt="Blender Design Anchor Logo" />
</p>

<h1 align="center">Blender Design Anchor (BDA)</h1>

<p align="center">
  <strong>Point inside Blender instead of explaining <em>where</em> to edit.</strong><br/>
  Pick parts, faces, or 3D locations and write what to change. Local AI Agents apply the edits and return a new <code>.blend</code> straight to Blender.
</p>

<p align="center">
  <a href="#quickstart">Quickstart</a> ·
  <a href="#live-demo">Live Demo</a> ·
  <a href="#benchmark">Benchmark</a> ·
  <a href="README_zh.md">简体中文</a>
</p>

![Motor surface anchor and rear-wheel target cursor on BridgeBot, with the BDA floating window submitting to Codex.](assets/bda-ui-overview.png)

## Quickstart

Requires **Blender 4.5+**. For first-time setup, download `blender_design_anchor-*.zip` and `bda_setup.py` from [GitHub Releases](../../releases/latest), send both paths to Codex, Antigravity, or Claude Code, and say *"install and connect BDA"*.

1. **Annotate and submit in Blender.** Tell your Agent *"open BDA and connect my active model"*. Pick objects, faces, surface points, or 3D cursor targets in the viewport, write your request, click **Confirm Item**, and click **Submit** (shows the bound Agent name once connected).
2. **Receive and inspect in the same chat.** Say *"receive BDA task"*. Confirm dimensions or assembly scope if asked. The updated `.blend` reopens directly in Blender, and follow-up corrections continue under the same thread without re-picking targets.

> If you open BDA directly in Blender without notifying an Agent first, keep the default **Current Chat** option when submitting, then switch to whichever Agent you want (Codex / Antigravity / Claude Code) and press `Ctrl+V` or say *"receive BDA task"*—multiple Agents won't collide.

## Live Demo

78-second BridgeBot walkthrough (EN/ZH subtitles): picking a motor surface point, attaching a reference photo, dragging the 3D cursor for the rear wheels, submitting to Codex, and inspecting the delivered `.blend` back in Blender.

https://github.com/user-attachments/assets/94f60494-11d3-4519-8c1f-2488f82ea966

<details>
<summary>Demo chapters</summary>

| Time | Action |
| --- | --- |
| `00:00–00:18` | Pick a surface point on the motor, write the request, and attach a reference photo |
| `00:19–00:35` | Multi-select frame & rear wheels and verify linked targets with cyan viewport highlights |
| `00:36–01:02` | Drag the 3D cursor along X/Y/Z handles to place the rear-wheel target and submit |
| `01:03–01:18` | Deliver the revised `.blend` back into Blender and inspect the result |

</details>

## Benchmark

Same BridgeBot Alpha 0.2 assembly, same five modification requests, and same two reference photos. A red-circle screenshot workflow and an independent BDA workflow each completed all edits, saved a new revision, and reopened it for verification.

| Observed metric | Red-circle screenshots | BDA 3D anchors |
| --- | --- | --- |
| Spatial / part-ID clarification prompts | 1 (frame ID conflict) | **0** (verified directly via object references) |
| User clarification rounds | 2 rounds | 1 round (front track width & articulation range) |
| Receive to reopened final revision | 17 min 47.5 s | ~10 min 59 s (~38% faster) |
| Output tokens through delivery | 51,499 | 35,427 (31.2% fewer) |

**Rear-wheel case.** The screenshot run estimated the target marker from a top view and moved the wheels to `X = −197.00 mm`; after seeing the first preview, the user added an extra round to extend the frame, axles, and mounts. The BDA run read `X = −197.0394 mm` directly from the 3D cursor. Anchors pin exact placement; which adjacent parts move together remains an assembly decision.

![Same-camera comparison. Left to right: original BridgeBot model, red-circle screenshot final, BDA final.](assets/bridgebot-outcomes.png)

Each run followed its confirmed assembly decisions. Elapsed time and output tokens reflect this single paired observation; full-session input tokens for the screenshot run lacked a strictly comparable baseline. Verification checks and methodology are documented in [docs/bridgebot-experiment-notes.md](docs/bridgebot-experiment-notes.md).

## Why BDA

- **Point directly on the model.** Mix objects, faces, surface points, and 3D cursor points inside one task. Persistent object references and coordinates disambiguate symmetric or occluded parts, with drag-and-drop / `Ctrl+V` support for images, PDFs, and replacement 3D files.
- **Lightweight payload, local snapshots.** Object references and coordinates pack into a KB-sized task brief with shared local snapshots for unchanged geometry. Blender and your Agent talk over a local file queue and lightweight Python CLI—no standalone backend or heavy server required.
- **Back to your open viewport.** Agents always save a new `.blend` revision and open it back in Blender, automatically backing up unsaved drafts beforehand and supporting follow-up notes on the original submission.

## Supported Agents

| Agent / Tool | Integration |
| --- | --- |
| Codex, Antigravity, Claude Code | One-step setup script registers the Skill for instant window popup, task pickup, and automatic result delivery |
| Cursor, Windsurf, other terminal Coding Agents | Point to [`SKILL.md`](skills/apply-bda-review/SKILL.md) and run the bundled CLI |
| Web-only AI chats | Click **Full Package** in BDA and upload the exported `instructions.md`, task files, and attachments |

<details>
<summary>Developer &amp; Agent CLI reference</summary>

Everyday use works through the Blender UI and Agent chat. The commands below are for automation, manual setup, or troubleshooting; Agents normally invoke them via [`SKILL.md`](skills/apply-bda-review/SKILL.md).

```bash
# 1. Install extension, register scoped Agent Skill, save config, and verify live handshake
python bda_setup.py --host Codex --scope global --connect --auto-open

# 2. Pop open/focus BDA floating window (reusing running Blender) or connect active / workspace model
python skills/apply-bda-review/scripts/bda_agent.py open --host Codex
python skills/apply-bda-review/scripts/bda_agent.py connect --host Codex --workspace <dir> --auto-open

# 3. Receive the latest queued task, or wait for the next submission from Blender
python skills/apply-bda-review/scripts/bda_agent.py receive --host Codex
python skills/apply-bda-review/scripts/bda_agent.py wait --host Codex

# 4. Run one read-only preflight on the snapshot (add --threads 2 on low-memory machines)
blender --background --factory-startup --disable-autoexec --threads 2 --python-exit-code 1 \
  --python skills/apply-bda-review/scripts/verify_review.py -- <task.json>

# 5. Deliver verified revision back to Blender and read follow-up messages
python skills/apply-bda-review/scripts/bda_agent.py deliver <task.json> <result.blend>
python skills/apply-bda-review/scripts/bda_agent.py messages <task.json> --after 0 --timeout 30
```

Replace `--host` with `Antigravity` or `Claude` as needed, or pass `--scope workspace --workspace <project_dir>` to register only in the current project.

**Manual extension install in Blender**

1. Open **Edit → Preferences → Get Extensions → Install from Disk**, choose the extension `.zip`, and enable it.
2. Register the Skill once (global or project-local):

```bash
python <extension_dir>/agent/scripts/bda_agent.py install --global --host Codex
python <extension_dir>/agent/scripts/bda_agent.py install <project_dir>
```

</details>

<details>
<summary>Engineering notes (state directory priority, isolated desktop, regression tests)</summary>

- **State directory priority**: `BDA_STATE_DIR` env var > `.bda/agent.json` / `~/.bda-agent.json` > Blender `bda-interface.json` > OS default. Model review history defaults to `.bda/` beside the `.blend` file.
- **No orange selection outline or highlight in the viewport**: Check that Blender's **Show Overlays** toggle (top-right of the 3D Viewport, shortcut `Alt+Shift+Z`) is turned on. When off, parts are still selected (BDA updates to `Add Objects (1)`), but viewport outlines and anchor overlays are hidden. BDA detects this automatically and provides a one-click **Enable Overlays** button.
- **Isolated Windows desktop safety**: When an Agent terminal runs on a non-interactive desktop and Blender is not open yet, `open` / `connect --auto-open` returns `desktop_required` (exit `2`) with a ready-to-paste PowerShell command; if Blender is already open on the desktop, local IPC opens or focuses the floating window directly.
- **Safe UUID rebinding**: If an unsaved model reloads and loses temporary UUIDs, BDA lets you explicitly rebind anchors to unique same-name, same-type objects (also checking mesh topology for elements).
- **Regression tests**:
  ```bash
  blender --background --factory-startup --disable-autoexec --threads 2 --python-exit-code 1 --python tests/test_blender.py -- /tmp/bda_t1
  blender --background --factory-startup --disable-autoexec --threads 2 --python-exit-code 1 --python tests/test_agent_flow.py -- /tmp/bda_t2
  blender --background --factory-startup --disable-autoexec --threads 2 --python-exit-code 1 --python tests/test_attachments.py -- /tmp/bda_t3
  blender --background --factory-startup --disable-autoexec --threads 2 --python-exit-code 1 --python tests/test_ux_polish.py -- /tmp/bda_t4
  blender --background --factory-startup --disable-autoexec --threads 2 --python-exit-code 1 --python tests/test_v12_improvements.py -- /tmp/bda_t5
  ```

</details>

---

This project is actively maintained and updated—feedback, bug reports, and workflow ideas are always welcome via [Issues](../../issues).  
Licensed under [GPL-3.0-or-later](LICENSE). See [CHANGELOG.md](CHANGELOG.md) for release history.
