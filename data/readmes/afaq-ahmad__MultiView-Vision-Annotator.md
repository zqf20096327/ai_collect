<p align="center"><img src="assets/mva-logo.png" width="108" alt="MultiView Vision Annotator logo"></p>

# MultiView Vision Annotator (MVA)

**Open-source, local-first image and video frame annotation for object tracking across one or multiple cameras.**

[![MIT license](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
[![Version](https://img.shields.io/badge/version-0.3.0-teal.svg)](CHANGELOG.md)

[Windows downloads](https://github.com/afaq-ahmad/MultiView-Vision-Annotator/releases) · [Quick start](#quick-start-local-only) · [Try the demo](docs/DEMO.md) · [Annotation workflow](#daily-annotation-workflow) · [Portable JSON](docs/PITCH_FORMAT.md) · [Windows build](docs/PITCH_WINDOWS.md) · [Contribute](CONTRIBUTING.md)

![Four football camera views with draft local and global IDs drawn from the demo annotation manifest](docs/images/demo-annotation-preview.jpg)

*Illustrative annotation preview rendered from the reproducible demo's JSON on AI-generated fictional football scenes. This is not a screenshot of the editor, real match footage or validated tracking ground truth.*

MVA helps computer-vision engineers and annotators turn detector/tracker predictions into reviewable datasets without starting every bounding box from scratch. Correct boxes in exact source frames, repair fragmented local tracks and connect identities across synchronized camera views. Export the same documented JSON format so work can resume or be integrated into training and evaluation pipelines.

## What you can do

| Capability | Why it matters |
| --- | --- |
| Single-camera and synchronized multi-camera sessions | Review one recording or several related views on a common timeline. Set frame skips and time offsets; preserve synchronization on export. |
| Full-object bounding boxes | Draw, adjust, delete or review imported predictions, including overlapping boxes. Zoom/pan independently per camera. |
| Local and global tracking identities | Merge/reassign local IDs over frame ranges, link tracks to shared people, and prevent duplicate IDs within a camera frame. |
| Colour groups and occlusion | Assign groups to many shared identities; review camera-specific crossing ranges using IoU, label both tracks front/back in one edit, and mark optional occlusion fractions. |
| Annotation statistics and coverage | Inspect missing-frame ranges, unlinked local tracks, shared identities, collisions and per-camera counts; export reports. |
| Checkpoint and bulk corrections | Save/resume with portable JSON, replace imported labels safely, and bulk-delete unwanted tracks after confirmation. |
| Local-first workflow | Original videos and annotations stay on your machine. No cloud upload or model download is required for manual annotation. |

## Use cases

MVA is not limited to a football pitch. It can annotate basketball, cricket, hockey, badminton, events, pedestrian tracking and other object-tracking footage using the same portable format. It indexes video recordings; standalone images must first be prepared as ordered video frames. It does not reconstruct 3D coordinates or automatically validate cross-camera identities.

| Basketball | Cricket and field hockey |
| --- | --- |
| ![Synthetic indoor basketball court with players](docs/images/demo-basketball.jpg) | ![Synthetic cricket and field hockey camera scenes](docs/images/demo-cricket-hockey.jpg) |

*AI-generated illustrative sports imagery, not recordings from identifiable matches. The same workflow can be used on your own recordings; only the football example has a runnable demo manifest.*

![Illustrated multi-camera annotation workflow](docs/images/workflow.svg)

**New to MVA?** Follow the [four-camera practice demo](docs/DEMO.md): create short local videos and starter annotations from the included synthetic imagery, import the manifest, review tracks, and export your corrected dataset.

## Quick start (local only)

Prerequisites: Python 3.12 x64, a modern Chromium-based browser and enough local SSD space. Packaged Windows builds include a compiled frontend. For a source checkout, install Node.js/npm if `frontend/dist` is absent or you want to rebuild the frontend. No model weights, recordings, databases, environments or node_modules are distributed.

**Windows users:** visit [GitHub Releases](https://github.com/afaq-ahmad/MultiView-Vision-Annotator/releases) for the standalone x64 setup (when published). No Python, Node.js or npm installation is needed for the packaged application. Read the [v0.3.0 release notes and checksum](docs/releases/mva-v0.3.0.md) before installing. Source users can clone or download the repository and follow the steps below.

Windows PowerShell from the repository folder:

```powershell
py -3.12 --version
.\scripts\setup.ps1
```

Double-click **Start-MVA.cmd** or run ` .\.venv\Scripts\python.exe scripts\pitchstudio_desktop.py ` in PowerShell. For frontend changes use ` .\scripts\setup.ps1 -RebuildFrontend `. See [Windows, Node/npm and EXE build instructions](docs/PITCH_WINDOWS.md) for complete instructions.

Linux:
```bash
bash scripts/setup.sh
bash scripts/start.sh
```

Use http://127.0.0.1:8765. Keep the terminal open; export/save before Ctrl+C. No automatic application updater or model installation. Do not run inherited desktop/GPU/service installer scripts; use the new Windows build script instead.

### Windows team EXE

On a Windows x64 developer machine, run ` .\scripts\build-windows.ps1 ` (use `-RebuildFrontend` if code has changed). Ship the **whole** `deliverables/windows/MultiViewVisionAnnotator` folder. End users need neither Python nor npm. To create a single setup EXE, install NSIS 3.x and run `.\scripts\build-installer.ps1 -RebuildFrontend`. Windows build and runtime smoke tests must be performed on Windows. See the build guide.

## Daily annotation workflow

1. Prepare a portable [annotation JSON](docs/PITCH_FORMAT.md), or convert SportsFlite player-visualization debug JSON:
   ```bash
   python scripts/convert_sportsflite.py path/to/player-visualization.json event-annotations.json
   ```
   The tool prints counts. It never overwrites an input/output file. Default: all observed detections (including detector boxes not forwarded into 3D); optional `--only-forwarded` restricts to forwarded detections; `--exclude-outside-pitch` removes only detections explicitly marked outside the pitch. Prediction-only/Kalman rows are ignored. The portable format is independent of SportsFlite.
2. Create a project (one main event, Player class). Add the 4–6 original videos via the video library and wait for exact frame indexing. Use local paths on a trusted machine or upload from local disk. Do not transcode, trim, rotate or resize these files before importing metadata unless you also transform frame indices/coordinates.
3. Create a multi-camera session. Expand **Import portable annotation JSON**, choose the manifest, click **Read and validate manifest**. Explicitly map each camera to its exact source video. Dimensions, FPS and frame count must agree. Use a fresh project/video set for the safest import. To reuse already annotated recordings, choose confirmed replacement; any recording shared with another session is blocked. Confirm the mapping. If metadata is partially incorrect, fix it before import.
4. Select a pane to edit it. All views follow the common timeline. The active camera supplies the exact source frame. Use **Synchronize cameras** to set integer source-frame skips; a positive skip means the source frame at that index corresponds to session time 0. You can also use the native fractional offset alignment controls. Other cameras may be out of range and show no frame. Press play for review; pause before editing.
5. Zoom with the mouse wheel or +/- controls, pan with the hand tool/Space drag. Per-video zoom and normalized source center persist across frames, pane switches and viewport resize during the workspace session. Fit resets the selected view. The active view is directly editable; click another pane to make it active.
6. Correct a single full-body box: draw, move, resize or delete; use the same editable geometry for imported and hand-drawn boxes. Full-body extent is an estimate where a partially occluded body cannot be seen. Do not fabricate a box for a completely invisible player. Normal multicamera box edits do not automatically fill missing frames; use explicit interpolation only when you intend it and verify every generated frame. Native undo/redo and autosave apply to local edits.
7. The active local track's **Reassign local ID · frame range** control moves existing boxes from inclusive source frame A to B to another positive local ID, without changing coordinates. A new target does not inherit the source global link; an existing target keeps its own link. An overlapping target observation or hidden interval rejects the operation safely. This is useful for ID switches; select the correct global parent afterward. It never creates missing boxes. Source track may remain for earlier/later appearances.
8. In **Global player IDs**, create or select global IDs, link multiple local tracks in the active camera using **Link multiple local tracks**. Repeat across cameras. Select many global IDs and assign one colour group with **Assign colour group**. Group is a semantic category (e.g. Team A, Team B, Referee, GK); separate from the visual drawing colour. One player may appear in only one camera; do not create artificial links or boxes in other cameras.
9. On an active box, choose occlusion position (unknown, clear, front, back, occluded with unclear depth), optionally enter an estimated fraction occluded from 0 to 1, and save the fraction. Fraction is not IoU, and depth is not 3D reconstruction. Two overlapping full-body boxes are valid. Keep frame-specific occlusion corrections separate from identity-wide groups.
10. To remove unwanted spectators or non-game tracks, select their camera and **Bulk delete local IDs**. Paste numbers or ranges (e.g. `5, 12, 30-35`), preview the exact track and frame-annotation count, and confirm. One undoable edit removes only those camera-local tracks and their links. Global person records and all other cameras remain; a stale/unknown ID or oversized operation is rejected without deleting anything.
11. When you have checked the complete source frame for every player (including misses), use **Mark current frame reviewed** and confirm. The active camera shows a reviewed-frame count. Do not mark a frame while viewing only a selected player or with boxes hidden.
12. Save and **Export portable JSON** from the multi-camera header. Export contains original source frame numbers and full-resolution pixel coordinates, IDs, groups and occlusion. It includes exact synchronization offsets, frame skips, optional source hashes, the current active camera and session time and checked-frame progress. It is conservatively tagged draft: verify identity and completeness before using it as ground truth. Retain the project backup and use the existing native validation/review workflow; do not treat a successful import or structural validation as human review.

## Pause, stop and continue

- On the same instance, reopen the existing session; native autosave persists all annotations and synchronization. The browser remembers the last paused/edited position for that session.
- To move to another machine or resume from a file, export portable JSON after saved status. Re-add/index the same original source videos in a fresh project and choose the exported JSON in **Import portable annotation JSON**. The importer restores exact camera offsets and current camera/time, and checks the saved SHA-256 where available. Confirm the mapping and tick the checkpoint restoration checkbox if you trust your own export and want its checked-frame progress and previous explicit identity links restored.
- To replace a checkpoint in an existing session, open **Session settings → Annotation management**. Download a backup, validate and map the new manifest, choose whether to retain current synchronization, preview counts, and confirm. Clearing labels retains camera membership and original recordings. Replacement is one database transaction; shared recordings are protected. Portable JSON is not the full native project backup: undo history, editor UI state, legacy multi-geometry/track-specific metadata are not reproduced. Keep native project backups for full-fidelity rollback. A deleted track is absent from the export; do not load the original predictions to resume from corrected labels.

## Review identities and completeness

![Illustrated local and global frame coverage](docs/images/coverage.svg)

Open **Statistics** in the camera workspace for per-camera/local/global IDs, colour groups, annotation counts, full-recording and within-track coverage, internal missing-frame ranges, unassigned tracks and duplicate IDs. Click a track or gap to seek to the correct original frame on the synchronized timeline. CSV and JSON report downloads include the complete session. Missing frames inside a track are review candidates, not proof that a visible object was missed.

Use **Merge / reassign local IDs** in the camera panel, or enter an already-used ID in the edit dialog. Enter source IDs and a target; specify the whole recording, current frame or a range. Preview collisions and explicitly choose the retained box at each conflict. Resolve incompatible global links first. No new boxes are inferred. Undo/redo uses native annotation history.

In session settings, enable **One box per local and global ID in each camera frame** for single-object tracking. New portable imports enable this by default unless restoring an explicitly conflicting legacy checkpoint that requires review. Multi-class general annotation can leave strict mode off. Cross-camera repetitions and non-overlapping fragments are valid. Existing conflicts are reported rather than silently discarded.

See [workflow reference](docs/MVA_WORKFLOW.md) for replacement safety, identity correction, coverage, install and migration notes.

## Review and label occlusion crossings

Open **Occlusion** next to Statistics in the multi-camera workspace (or in the single-video editor). Choose one camera and scan its existing boxes. The table groups contiguous source frames where two local tracks overlap; it reports mean/peak IoU, mean intersection relative to the smaller box, and missing explicit positions for each track. Filter by local/global ID, missing labels or all crossings. Download a JSON diagnostic report with per-frame overlap values.

Select **Review pair** to load the original frame preview, step through the crossing, adjust its inclusive frame range, and explicitly choose **A front / B back** or the reverse. Preview counts, then confirm. The default pair workflow changes only qualifying overlap frames and protects existing conflicting labels; turn off preservation only when you have reviewed and intend to correct them. Manual range editing can set a single track or two tracks even when their boxes do not overlap. All edits are camera-local, undoable, and autosaved in the same portable JSON format.

IoU is not a measured occlusion fraction or depth estimate. It cannot tell which player is in front; MVA never assigns depth automatically or writes IoU into the optional fraction field. See [occlusion review workflow](docs/MVA_WORKFLOW.md#occlusion-review-and-range-edits).

## Data and team use

- [Portable JSON format and example](docs/PITCH_FORMAT.md) · [Security review](docs/SECURITY_REVIEW.md) · [Testing notes](docs/PITCH_TESTING.md).
- Original frames are not changed. Native SQLite data is held in the local application storage directory (default `.pitchstudio`, configurable by `PITCHSTUDIO_DATA`). JSON export is independent of the database. Original video files and exact frame PNG caches can use substantial disk space at 4K.
- Store the ZIP, read-only source videos, exported JSON and backups on team storage. Each annotator runs their own local instance with their own writable database. This is **not a concurrent multi-user/shared-database server**. Stop the app before copying its data directory. Use one agreed editor per event or coordinate camera/time assignments and reconcile exports offline.
- Use distinct sessions for independent events, especially where several events share the same videos. Global IDs are scoped to the session, not across the entire season. A local ID is scoped to one camera/video.
- Imported IDs are suggestions: ambiguous global links remain unassigned. Missing local IDs become individually numbered provisional tracks; assign or move them to correct existing identities. No proximity-based guessing. Keep the original raw debug file for traceability. For production label datasets, inspect omissions, collisions, frame alignment and all camera views before moving results into a curated ground-truth directory.

## Development

Backend: Python/FastAPI, Pydantic, SQLite, PyAV. Frontend: React/TypeScript, Konva, Zustand, Vite.
```bash
.venv/bin/python -m pytest -q
cd frontend && npm test && npm run build
```
See the upstream docs for native editor shortcuts and native file formats. Some legacy documentation describes features that are intentionally disabled or superseded; this README is authoritative for MVA.

## Community and support

- [Contributing](CONTRIBUTING.md) · [Code of conduct](CODE_OF_CONDUCT.md) · [Accessibility](ACCESSIBILITY.md)
- [Support](SUPPORT.md) · [Report a bug or request a feature](https://github.com/afaq-ahmad/MultiView-Vision-Annotator/issues/new/choose) · [Security policy](SECURITY.md)

Please use synthetic or anonymized examples for public reports. Report vulnerabilities privately.

## Credits and license

MVA is an independent adaptation and extension of [FrameInsight Annotator](https://github.com/frameinsight/frameinsight-annotator), originally derived from MIT-licensed revision `0614a5ef36469025cc5b5df4953a93935f351986`. Thank you to the original FrameInsight contributors for the video annotation engine, frame ledger, editor, history, validation and multi-camera foundations. The original copyright and MIT license remain in [LICENSE](LICENSE), and upstream references are preserved in [docs/upstream](docs/upstream/). MVA is not an official FrameInsight release.

Previously named PitchStudio Annotator; the existing `pitchstudio.annotations` JSON, database paths and environment variables remain compatible.

