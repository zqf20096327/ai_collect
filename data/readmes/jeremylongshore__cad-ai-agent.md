# cad-dxf-agent v1.0.0

<!-- intent-select-partner:start -->
<p><a href="https://intentsolutions.io/"><img src="https://raw.githubusercontent.com/intent-solutions-io/.github/b82af5d3e7951d85e39ea9e65cc24ee8278722a7/assets/brand/claude-select-partner.svg" alt="Intent Solutions: Claude Partner Network Select Services Partner" width="300" height="95" /></a></p>

Intent Solutions is a Claude Partner Network Select Services Partner.
<!-- intent-select-partner:end -->

Drawing Intelligence Platform for AEC professionals.

Upload a DXF or vector PDF—or a DWG when the optional ODA File Converter is installed—describe what you need in plain English, and get structured edits, compliance reports, quantity takeoffs, health assessments, RFIs, and drawing summaries, all without the AI ever touching your original file.

[![CI](https://github.com/jeremylongshore/cad-ai-agent/actions/workflows/ci.yml/badge.svg)](https://github.com/jeremylongshore/cad-ai-agent/actions/workflows/ci.yml) [![License: Apache 2.0](https://img.shields.io/badge/License-Apache_2.0-blue.svg)](https://github.com/jeremylongshore/cad-ai-agent/blob/main/LICENSE)

**Links:** [Gist One-Pager](https://gist.github.com/jeremylongshore/0303189683f9547c79e1fc1fc68be711) · [Docs](000-docs/000-INDEX.md)

[![ko-fi](https://ko-fi.com/img/githubbutton_sm.svg)](https://ko-fi.com/U5S225PTME)

For the **Windows desktop**, download and run the installer, launch the editor, and choose **Open File…** to open a DXF. For the **command line**, use the released Python wheel to compare two example drawings. [Windows installer and checksums](https://github.com/jeremylongshore/cad-ai-agent/releases/tag/v1.0.0) · [CLI quickstart](#analyze-your-first-drawing)

This README on `main` also covers features added since v1.0.0. For instructions that match your installed release, use the [v1.0.0 guide](https://github.com/jeremylongshore/cad-ai-agent/blob/v1.0.0/README.md). See the [unreleased changes](CHANGELOG.md#unreleased) for newer workflows.

## Try the browser with an example plan

With Git and Docker Compose installed, start the v1.0.0 browser workstation in a terminal:

```bash
git clone --branch v1.0.0 --depth 1 https://github.com/jeremylongshore/cad-ai-agent.git
cd cad-ai-agent
docker compose up --build
```

Open **http://localhost:3000**. Choose **Open example office plan**, then type **Summarize this drawing** in the chat. The example opens a temporary copy of a 30 × 20 ft office with two outlets. The summary reports six entities and 600 square feet. To work on your own drawing, choose **New File** and upload it.

This single-user setup runs on your computer with a local SQLite document library. First launch needs internet access to build the containers. The walkthrough needs no domain, Firebase account or model API key. For personal access to a workstation on another computer, use an [SSH tunnel](#use-your-workstation-over-ssh). For multiple users, see the [team hosting instructions](#host-the-browser-app-for-a-team).

[Browser setup and storage](#run-the-browser-app-locally) · [Measure a PDF](#measure-a-length-on-a-scaled-pdf-detail) · [Export a takeoff](#export-a-quantity-takeoff)

## What Is This?

**cad-dxf-agent** is a multi-capability platform that handles DXF drawings through natural language. Describe what you need — an edit, a compliance check, a quantity takeoff, a health report — and the platform classifies your intent, selects the right processing pipeline, and delivers structured results.

### Capabilities

| Capability | Description |
|------------|-------------|
| **Edit** | Move, rotate, copy, scale, mirror, delete entities; add lines, polylines, circles, arcs, text, blocks |
| **Compliance** | Built-in ADA, IBC 2021 and residential rule screening with findings and remediation guidance |
| **Health Report** | Drawing quality metrics — layer hygiene, entity stats, potential issues |
| **Quantity Takeoff** | Automated extraction of counts, lengths, areas from drawing entities |
| **Summary** | Plain-English structured narrative of drawing contents |
| **RFI Generation** | Automated Request For Information based on detected ambiguities |
| **Zone Detection** | Closed-loop room/area detection with area calculation |
| **Revision Comparison** | Diff two DXF versions, review changes, apply approved edits |
| **Georeferencing** | Resolve caller, `.prj`, or supported DXF GEODATA CRS metadata and transform drawing points to/from WGS84 |
| **Agent Mode** | Offline tool-use example and a query/edit tool executor for custom agent providers |

### Key Principles

- **Safe edits** — The LLM planner returns structured operations only. It never touches raw DXF data.
- **Two-axis intent classification** — Every prompt is classified by *what* (edit, analyze, compare, query, generate) and *why* (compliance, coordination, documentation, estimation, quality, general).
- **Protected layers** — Configurable layers (TITLE, TITLEBLOCK, SEAL, REVISION) cannot be edited. Enforced at both validator and tool executor levels.
- **Save-as workflow** — Original files are always preserved.
- **Mock mode** — The full pipeline works without an API key for testing and development.

## Scope

| Supported | Not Yet |
|-----------|---------|
| DXF files (2D) | DWG native editing; DWG import/export requires the separately installed ODA File Converter |
| Model space + paper space layouts | |
| LINE, LWPOLYLINE, TEXT, MTEXT, INSERT, CIRCLE, ARC | |
| [Regenerate linked linear, aligned, angular, radius, diameter and X/Y ordinate dimensions](#check-dimensions-before-an-edit) | Nested and cross-layout dimension updates |
| 13 edit operations (move, edit_text, delete, add_block, rotate, copy, scale, mirror, add_line, add_polyline, add_circle, add_arc, add_text) | |
| [Inspect, measure and compare nested DXF paths](#check-external-dxf-references) · [Save a drawing set](#save-and-reissue-a-drawing-set) · [Issue a host revision with its references](#issue-a-referenced-sheet) | Editing externally owned entities through the host |
| Compliance screening (ADA, IBC 2021, residential), [single-floor exit routes](#trace-a-route-to-a-designated-exit) and [reviewed PDF project limits](#check-a-measured-quantity-against-project-rules) | Regulatory sign-off |
| [Preview title-block rows](#preview-a-title-block-revision) and [issue an approved ISSUE_BOX or text grid row in the browser, desktop or CLI](#issue-an-approved-title-block-row) | Native writes to other templates and ACAD_TABLE entities |
| Health reports + quality metrics | |
| Automated quantity takeoff and [selected DXF spans, routes and area ratios](#measure-dxf-spans-routes-and-area-ratios) | |
| Plain-English drawing summaries | |
| RFI generation | |
| Zone/room detection with area calc | |
| Optional entity elevations and projected/geographic CRS metadata | Full 3D solids and surfaces |
| Offline agent tool loop and custom provider support | |
| Protected layers + AI revision notes | |
| Revision comparison (CLI + web) | |
| Local or self-hosted web app | |
| Desktop app (Windows + Linux) | |
| Pluggable LLM provider (bring your own) | |
| OpenTelemetry tracing (console, OTLP, GCP Trace) | |

### Check dimensions before an edit

In the workstation, open a DXF, propose a move and choose **Review Selected**.
**Dimensions** lists the affected annotations before approval. Expand **Needs review**
to inspect detached dimensions and **Other links** to see the sources of neighboring
annotations. **Save dimension review** exports the original dependency report.
The preview separately shows the proposed measurements in drawing units and the
labels that will print. Check literal labels against the new values before issue.

Try `scale 31 by 1.5 about (0,0)` on `tests/fixtures/revision/dimensions/styled.dxf`.
Both measurements change from 120 to 180 mm. One label prints 180 and the other
keeps the drafter’s literal FIELD. Choose **Approve & Apply** and **Download Edited DXF**.
The coincident locked Survey line and its 120 mm dimension stay unchanged.

In the desktop editor, use **Plan & Preview**, check the operations you want
and choose **Review Selected**. Check the affected handles, printed labels and
detached annotations. Changing the selection requires another review. Choose
**Approve & Apply** and save a new DXF.

After an edit regenerates dimensions, choose **Save dimension receipt** in the
workstation or desktop. Keep the exact DXF from immediately before that edit
and the saved copy. For the example above, save the copy as `edited.dxf` and run

```bash
sheet=tests/fixtures/revision/dimensions/styled.dxf
cad-analyze dimensions "$sheet" --issued edited.dxf --verify dimension-receipt.json
```

The check reads both drawings, finds changed LINE and CIRCLE sources, rebuilds the
expected measurements and checks native links, labels, graphics and the two file
hashes. It covers the regenerated annotations. Check unrelated geometry and
unresolved warnings separately. A receipt alone cannot establish who authorized
an edit. Desktop Undo and Redo restore the receipt for the active history entry.
Keep the exported JSON to check the copy in another session.

For a pair of revisions, run `cad-revision dry-run original.dxf revised.dxf --dimensions`.
This previews the effects of `apply --approve-all` in memory. Pending decisions
stay pending. Inspect any failures before applying. After saving the delivery,
use `cad-analyze dimensions original.dxf --issued edited.dxf --output receipt.json`
to record a fresh check. Repeat `--edit HANDLE` for each affected source if a
transform left its coordinates unchanged.

For decimal linear and aligned dimensions in the XY plane at zero elevation, each extension
point must have a verified native link to a LINE endpoint on the same layout.
The edit updates the snap points, native measurement, arrows and label in the
existing dedicated graphics block. An aligned dimension turns with the span.
A linear dimension keeps its projection angle. The app reopens the saved DXF
and withholds the copy if these checks fail. Revision bundles record the results
in `dimension_verification` and can retain independent successful edits.

For a worked angle and circle example, open
`tests/fixtures/revision/dimensions/angles-mm.dxf` and request
`rotate 32 by -30 degrees about (0,0) then scale 33 by 1.5 about (90,0)`.
Both angles change from 90° to 60°. The literal FIELD stays visible. The
circle now reads R30 and Ø60. Undo returns to 90°, R20 and Ø40. To check the
original dependency report, save it before approving and run

```bash
cad-analyze dimensions tests/fixtures/revision/dimensions/angles-mm.dxf \
  --edit 32 --edit 33 --verify dimension-review.json
```

The same zero-elevation and layout limits apply. A two-line angle requires
two LINEs meeting at one endpoint. A three-point angle requires three
verified LINE endpoint picks. The arc stays in the measured sector, with
its original radius. The review displays decimal degrees. A radius or
diameter requires a verified CIRCLE center snap and matching rim geometry.
Moving or resizing the circle preserves the direction of the dimension line.

For X and Y ordinates, open `tests/fixtures/revision/dimensions/ordinate.dxf`.
Request `move 32 by (15, -5) then move 31 by (5, 2)`. The hole moves to
(65, 40) mm. Its X datum moves to (15, 22), so X changes from 40 to 50 mm.
Y uses a fixed origin at (10, 20), so it changes from 25 to 20 mm.
The third measurement changes from 85 to 80 mm and still prints FIELD.

The origin, feature or both can link to LINE endpoints or CIRCLE centers on
the same zero-elevation XY layout. Unlinked points stay fixed. The leader
follows the feature and keeps its offset. Readings are absolute distances
along the dimension's local X or Y axis, including on rotated axes.
Check the printed label before issue, especially for manual text.

The app blocks affected changes when a source is deleted, a span collapses,
a sector becomes ambiguous, or a source and its association disagree.
It also guards against shared graphics, locked layers and style drift.
Detached annotations and reviewer mappings require a separate manual check.
No proximity matching is performed.

To see a blocked style mismatch, upload the following file and request `move 31 by (3, -2)`.
Replay the downloaded JSON from the checkout with the installed CLI.

```bash
sheet=tests/fixtures/revision/dimensions/shop.dxf
cad-analyze dimensions "$sheet" --edit 31 --verify dimension-review.json
cad-analyze dimensions "$sheet" --delete 7D --output deletion.json
```

Repeat `--edit` or `--delete` for multiple handles. Verification covers the exact source bytes,
the selected source handles, deletion status and the dependency report. It does not
authorize a transform or check its displacement. The report covers top-level dimensions in
model and paper layouts. A linked linear or aligned dimension has two recorded extension
points matching specific LINE endpoints. A link describes the association only. A manual
label, missing graphics or a locked layer can still require review. Angles driven by polyline
subentities, manually placed text, external references, other snap types and
incomplete associations need manual checks.

For affected linked and mapped pairs the reviewer also renders the original endpoints in
a scratch drawing. **Saved style would change** identifies differences in lines, arcs, arrow
inserts, labels or definition points even before geometry moves. Check those annotations
against the issued drawing. This compares native primitives in order, including arrow
names and scales. It does not compare font files or custom arrow block contents. An
unusual primitive order can require review. The check covers up to 256 affected pairs
and 128 primitives per dimension. Larger cases get an explicit review notice.

To document a detached or disputed association, save a mapping like this as
`mapping.json`. Copy the source digest from the report. Confirm the two endpoints
in definition point order against the original drawing, especially for overlapping lines.

```json
{
  "source_sha256": "84920daf5d59b235bec2d26605390e08476ec10b6a2cac6da39c5ed3a379b428",
  "choices": [{
    "layout": "Model",
    "dimension": "5B",
    "points": [{"handle": "31", "endpoint": "start"}, {"handle": "31", "endpoint": "end"}]
  }]
}
```

Run `cad-analyze dimensions "$sheet" --mapping mapping.json --edit 31 --output mapped.json`.
The CLI checks both picks on the named layout and keeps disputed native links visible.
Use the same mapping when replaying the report. This read-only check leaves the DXF and
its native associations intact.

### Identify drawing sheets and revisions

From a checkout, [prepare the image build](#install-the-patched-image-dependency), then install the CLI with `python -m pip install -r web/backend/requirements-pillow.txt -e '.[convert]'` for PDF support.
Run either example locally. Add `--json` to print the full manifest, or use `--output` to
save a new JSON file for later review.

```bash
cad-analyze manifest tests/fixtures/revision/clean/master.dxf
cad-analyze manifest tests/fixtures/test_pdfs/structural_plan.pdf --revision B --output sheets.json
```

The source SHA-256 identifies the exact input bytes. Within a DXF, use the layout name,
block-record handle and top-level entity handles to locate geometry. Layout bounds are
the approximate XY extents of entities supported by ezdxf. Model units come from
`$INSUNITS`. Paper plot units describe the layout's plot settings. Explicit block
attributes can supply a sheet number, sheet title (`SHEET_TITLE`), or revision. Conflicting values are listed for review.

Within a PDF, use the file hash and one-based page number to locate a sheet. The visual
fingerprint helps match pages after reordering. Pages with the same rendered appearance
are marked for review. Small drawing edits can disappear at thumbnail resolution, and
renderer versions can affect fingerprints. Use the source drawings to confirm matches.
The manifest records the page label separately from the drawing sheet number. It includes
the media and crop boxes, visible bounds, rotation, and PDF UserUnit. The six values in
`to_display` map a source point to the visible page measured from the top left as
`(a*x + c*y + e, b*x + d*y + f)` in page units. Real-world quantities require a calibrated scale.

### Check external DXF references

In **Documents → Check DXF references**, select a ZIP that preserves the project folders. Enter the host path inside the ZIP, such as `plans/site.dxf`, then choose **Check references**. The check leaves the active drawing and library alone until you choose **Save drawing set**. A complete report means all eligible links were resolved. Choose **View and measure paths** to inspect the host and linked paths together. Ordinary single-file commands and the main editor still read the host alone.

Use the installed CLI to inspect the same ZIP or a relocated project directory. The host path is relative to the supplied directory or archive. Save the review in a new file.

```bash
cad-analyze xrefs plans/site.dxf --archive project.zip --output links.json
cad-analyze xrefs plans/site.dxf --root relocated-project --verify links.json
```

To replace an old absolute path, open the affected row, choose **Map recorded path**, enter the target's path in the ZIP and check again. The mapping applies to every occurrence of that recorded path. To declare an intentionally unloaded reference, choose **Mark block unloaded** on the resolved entry. The report flags affected quantities until the block is included again. Repeat the same decisions explicitly when verifying with the CLI.

```bash
cad-analyze xrefs plans/site.dxf --archive project.zip \
  --remap 'C:\Issued\base.dxf' survey/base.dxf \
  --unload plans/site.dxf Underlay --output reviewed-links.json
```

The check follows attachments in each linked model and includes direct overlays. It lists nested overlays as excluded. It stops a circular path at the returning insert, preserves valid siblings and records the exact loop. The report identifies the host layout, parent handles, array cells, original reference paths, source hashes and each resolved placement. Check recorded paths before sharing the JSON.

Exit **0** means complete reference coverage. Exit **1** still gives a report with gaps, even on a successful replay. Do not issue quantities as complete for the listed layouts. Exit **2** means invalid input, a limit violation, a report mismatch or an output error. A missing file never falls back to a matching basename. Absolute paths require explicit remapping. A different unit system requires the corresponding uniform conversion in the native insert scale, which is applied once. Unknown or contradictory units require review.

Use a dedicated project folder with regular DXF files. The check limits each DXF to 25 MiB, the ZIP and total bytes read from drawings to 100 MiB each, the index to 1,024 DXFs in 10,000 entries, and traversal to 100,000 insert cells, 10,000 reference records and 32 levels. Reference reports up to 25 MiB can be replayed. [Try the nested steel drawing set](tests/fixtures/revision/README.md#check-a-relocated-drawing-set)

#### Save and reissue a drawing set

1. In **Documents → Check DXF references**, check a ZIP with **View and measure paths** off. Supply the relative host path for a new project. A ZIP delivered by IntentCAD already identifies its host.
2. Review the included files and resolve every gap. Choose **Save drawing set**. The host, required sidecars and `drawing-set.json` count as one library document. The saved ZIP must fit the 25 MiB per-document limit and the remaining library quota. A temporary source server needs `CAD_LOCAL_LIBRARY_DIR` for persistence. Compose already provides persistent storage.
3. Open the document card to edit the host alone. Approve the edit, then open **Info → Review set**. Choose **Latest saved** or **Original set**. Confirm the host revision and file hashes. **Download verified ZIP** rechecks that preview before delivery. If the saved revision changes, refresh the preview. Unsaved tab changes are excluded.
4. A recipient can use **Check DXF references** on the unopened ZIP. Leave the host blank. Select **View and measure paths** to inspect all placements. Review the original paths and any private content before sharing.

The installed CLI works offline. Start with a clean output directory and keep the original review for independent comparison.

```bash
cad-analyze xrefs plans/site.dxf --root project --output checked.json
cad-analyze xrefs plans/site.dxf --root project --verify checked.json --package issued.zip
cad-analyze xrefs --archive issued.zip --verify checked.json
cad-analyze xrefs --archive issued.zip --geometry
```

The ZIP contains each reachable native DXF once, under its relative name. It omits unrelated files and drawings used solely as suppressed nested overlays. It preserves original DXF bytes, including absolute path strings. IntentCAD reapplies reviewed remaps from the manifest. A separate CAD reader may require manual relinking. The manifest records sizes, hashes, handles and transforms. It detects inconsistencies within the set. To check against the sender's approved revision, verify a separately retained report. Internal consistency alone cannot establish who sent the file.

An incomplete link check can produce a review, but packaging requires complete links. Reopen the ZIP intact or unpack it into a dedicated directory and use `--root`. A changed sidecar, missing file, altered placement or unexpected member can prevent verification. Keep the original for review and prepare revisions from the source project. [Try the editable fixture](tests/fixtures/revision/README.md#reopen-a-portable-set)

#### Review paths and sidecar changes

Choose **Documents → Check DXF references → View and measure paths**. Add a **Revision ZIP** to compare two sets with the same host path and host units. The path mappings and unloaded blocks apply to both sets. Select **Compare paths** and choose a changed path to zoom in. Switch between **Original** and **Revision** at the same scale. The dashed line shows the other version. Inspect the source file, handle, array cells, XYZ endpoints and length. Use **Fit all paths** to see the placement in context. The read-only view never adds foreign handles to the active drawing.

```bash
cad-analyze xrefs plans/site.dxf --archive issued.zip --geometry --output paths.json
cad-analyze xrefs plans/site.dxf --archive issued.zip --compare-archive revised.zip --output changes.json
cad-analyze xrefs plans/site.dxf --root issued --compare-root revised --verify changes.json
```

The report counts each placement once, including coincident placements on separate branches. Plan views project paths onto XY. Lengths use XYZ after the full insertion transform. The length calculation uses native line segments and curves, independent of preview sampling. It covers LINE, straight and bulged polylines, 3D polylines, ARC, CIRCLE, ELLIPSE and supported control-point splines. Totals include paths on hidden and locked layers and use the full geometry before display clipping. Each layout has separate totals by source layer. Paper space uses layout units. Annotations, filled faces, images and viewports are outside the linear measurement and listed separately. This review does not calculate floor area or symbol quantities.

The review matches each owner path, sequence of insert handles and array cells, and entity handle within a host layout. It reports changed file digests separately, even for a metadata change. Renaming a file or replacing handles can appear as removals and additions. An unresolved reference, unmeasurable path or missing model units leaves the affected subtotal incomplete. The report withholds that layout’s change and marks unmatched paths unverified. Exit 1 preserves this warning when replaying a partial report. Geometry review allows 100,000 placed entities and 150,000 preview points per set within the report size limit.

### Drawing review limits

The workstation accepts individual source uploads up to 25 MiB. For local CLI sheet matching, DXF quantity comparisons, redline review and PDF quantity changes, each original can be up to 512 MiB. Use regular files for these operations. Each reviewed label, calibration, saved report or preview can be up to 25 MiB. A sheet comparison accepts up to 1,024 reviewed labels per revision and 4,096 confirmed pairs. Manual redline registration accepts up to 256 point pairs in the workstation. Use the CLI to reopen a larger registration with up to 4,096 pairs.

When measuring a PDF, check **all** pages in the calibration against the same original. A missing page or mismatched crop stops the measurement even if the selected page looks correct. A path or area can contain up to 100,000 vertices in total, including up to 1,024 openings.

### Match sheets across drawing revisions

In the workstation, open **Documents → Match sheet sets**, choose a before and after PDF or DXF,
then select **Compare sheets**. Inspect the evidence for automatic matches and the candidate
locators for unresolved sheets. Open either PDF to check the originals. Use **Confirm pair** to
record a decision or **Undo pair** to restore automatic matching. **Download sheet report** saves
both source manifests, SHA-256 hashes, accepted pairs and outstanding sheets. The comparison uses
temporary uploads and works with an empty library. To continue a previous review, select both
originals and the **Saved sheet report**, then choose **Verify and reopen report**. The workstation
checks the source hashes and reproduces the sheet evidence before restoring the reviewer pairs.
Renamed copies of the same drawings work. The report keeps the originally recorded filenames. To start a comparison with reviewed sheet numbers or titles, select the PDF on each side, then choose its **Before reviewed labels** or **After reviewed labels** JSON files. You can select multiple files together. Create them on the original PDF in the workstation or with the CLI as described below. A saved report already contains its reviewed labels. Replacing a drawing clears the labels for that side.

Run `cad-analyze match-sheets before.pdf after.pdf` to see which pages correspond
after a set is reordered. For two native DXFs, a shared drawing fingerprint and
layout block-record handle can identify a renamed layout. You can also compare a printed
PDF with a DXF title block. Supply confirmed PDF labels to match changed pages by
sheet number or title. For example, a reviewed PDF title can match a unique DXF
`SHEET_TITLE` even when the sheet number changes. A repeated shared title requires
review. [DXF header field reference](https://help.autodesk.com/cloudhelp/2026/ENU/AutoCAD-DXF/files/GUID-A85E8E67-27CD-4C59-BE61-4DC9FADBE74A.htm)

```bash
cad-analyze match-sheets tests/fixtures/revision/clean_realworld/master.dxf tests/fixtures/revision/clean_realworld/revision.dxf
cad-analyze match-sheets before.pdf after.pdf --before-label original-number.json --after-label revised-number.json --output matches.json
cad-analyze match-sheets before.pdf revised.dxf --pair page:2 "layout:Roof plan" --json
cad-analyze match-sheets before.pdf after.pdf --resume matches.json --json
```

With `--resume`, the two source arguments must be in their original before/after order.
The saved report supplies its reviewed PDF labels. To change decisions after verification,
pass the complete revised list of `--pair` arguments, or use `--clear-pairs` to restore automatic
matching. Use `--output new-report.json` to save a new copy. Verification checks the evidence
against the drawings. Confirmed text and manual pair choices remain reviewer judgments.

The JSON includes both source hashes and sheet manifests, each accepted pair, the
basis for it, and unresolved sheets on each side. Equivalent printed content can
match across quarter turns and changes to white margins. Thumbnail resolution and
cropping through drawing content can affect that evidence. Repeated or competing
identifiers go to review. Inspect the originals and use a repeatable `--pair` to
confirm a correspondence yourself. Sheet pairing establishes which sheets to compare.
Quantities and geometric alignment require their own evidence.

### Read a printed sheet number or title

Open the drawing in the workstation, choose its **Source PDF** page and select **Review sheet label**.
Pick opposite corners around the printed number or title. Use **Undo point** to adjust the region.
Choose **Sheet number** or **Sheet title**, then type the printed text or select **Suggest text**
to read the region with local English OCR. Check the text against the sheet, select **Confirm label**,
then **Save reviewed label**. The JSON records the PDF hash, page and region and can be used
in **Match sheet sets** or with the CLI. No scale calibration is required.

With the PDF extras installed, run these commands against your own drawing. Replace
the example rectangle with the printed label's corners in displayed page units,
measured from the top left. On a desktop with the `draw` extra installed, omit
`--region` to click two corners. The first command prints an offline OCR suggestion
and its exact region. It requires the Tesseract executable and English language data.

```bash
cad-analyze read-label drawing.pdf --page 1 --field sheet_number --region 20 40 90 70
cad-analyze read-label drawing.pdf --page 1 --field sheet_number --region 20 40 90 70 --confirm-text A101 --output number.json
cad-analyze manifest drawing.pdf --label number.json --json
```

Check the printed label before entering the confirmed text. You can transcribe it
directly with the second command on machines without OCR. Use `--field sheet_title`
for a printed title. Repeat `--label` to include multiple confirmations. The manifest
preserves their page regions, flags conflicting transcriptions and rejects evidence
from a different file revision.

### Check what survived import

Run `cad-analyze inspect-import drawing.pdf --json` to inspect the actual conversion
without keeping a working DXF. Each page shows the source vectors, placed images,
fraction of page area covered by image bounding boxes, and imported geometry count.
The page classification and its confidence are heuristic. The default PDF backend
also reports omitted curve paths and lines or rectangles excluded by its size filter.
The **Source PDF** tab opens the first page, including scanned content. Use the page selector to inspect another sheet. Switch to **Imported geometry** to inspect the editable DXF or **Info** to review import coverage.

Choose **Review markups** to read native PDF comments on the selected page. **Show on sheet** highlights the comment’s rectangle, including on cropped or rotated sheets. Comments outside the visible crop remain in the list. **Save markup list** downloads the comments, page coordinates and original file’s SHA-256. To reproduce that JSON locally, run `cad-analyze pdf-markups drawing.pdf --page 2` with the `convert` extra installed. Flattened redlines are part of the sheet image and have no native comment to list.

#### Apply a PDF comment to a native DXF

On **Source PDF**, choose **Review markups**, then **Show on sheet** beside the comment. Under **Native DXF edit**, choose the original DXF and select **Preview edit**. For duplicate labels, compare their handles, layouts and coordinates, choose the intended one, and preview again. **Save edit preview** downloads the evidence. **Approve and download DXF** rechecks both original files and downloads a new drawing.

The offline reviewer accepts a complete comment such as `rename STORE to ARCHIVE`, `move 31 by (8, -3)`, or `add line from (5, 5) to (25, 15) on layer "Plan"`. Moves use native XY offsets in the target layout. Line placement uses model-space coordinates on an existing layer. The PDF rectangle identifies the source comment. Coordinates for the new geometry come from the comment itself. Protected targets, ambiguous labels and instructions without sufficient placement information stay in review.

To try the included [marked sheet](tests/fixtures/revision/redline/comments.pdf) and [native drawing](tests/fixtures/revision/redline/issued.dxf) from the repository root, run:

```bash
seed=tests/fixtures/revision/redline
cad-analyze review-redline "$seed/comments.pdf" "$seed/issued.dxf" --page 2 --slot 1 --save-preview store-preview.json
cad-analyze review-redline "$seed/comments.pdf" "$seed/issued.dxf" --approve store-preview.json --output reviewed.dxf
```

The first command proposes renaming handle `32` from STORE to ARCHIVE. The second writes the new DXF and prints a receipt with its SHA-256 and affected handle. To resolve the duplicate TAG on the Detail layout, use `--page 2 --slot 2 --handle 39` when previewing. Exit status 0 means ready or applied, 1 means the markup needs review, and 2 indicates an input or replay error. Existing output files are preserved.

### Locate a PDF comment in model coordinates

With the comment selected and its native DXF open under **Native DXF edit**, choose **Locate comment in model**. Expand **Registration controls** to inspect each shared label, its native handle, and both sets of coordinates. **Save comment location** downloads the source hashes, the displayed PDF rectangle and its four native model corners. Location is read-only.

The fit uses exact, unique plotted text labels and baseline-left native model-space `TEXT` in the XY plane. At least four distinct labels must span the view. Dropping any one label must predict its position within one displayed PDF page unit. The whole comment must lie inside the control polygon. Duplicate labels are listed and excluded. A scan, a drawing with too few labels, or views with conflicting scales can return **needs_review**. Check the registration against the intended viewport on multi-view sheets.

To reproduce the included cropped, rotated sheet:

```bash
seed=tests/fixtures/revision/registration
cad-analyze locate-redline "$seed/grid.pdf" "$seed/grid.dxf" --page 1 --slot 1 --save-report grid-location.json
```

The first corner is X 430, Y 1480 millimetres. Slot 2 straddles the grid boundary and returns review status (exit 1).

**Register a scan or an unlabeled viewport.** Select a native PDF comment and the original DXF, then choose **Pair sheet and model points manually**. Pick a recognizable landmark in each view, or enter its displayed sheet X/Y and native model X/Y. Choose **Add point pair**. Use at least four distinct landmarks that surround the comment. Increase **Sheet zoom** to place a point more precisely. **Locate comment in model** reports how accurately the remaining pairs predict each point. Remove and replace a mispaired landmark before previewing an edit.

The workstation reuses the paired points for other comments on that source page and DXF. Changing the native source clears them. Saved manual previews record the reviewer coordinates and both source hashes. The CLI rechecks the same fit, target membership and layer rules on approval. A consistent set of picks can still identify the wrong viewport, so inspect the matched geometry.

To continue on another day or workstation, choose **Save comment location**. Open the original PDF, select any comment on the same page, supply the original DXF, then choose the JSON under **Reopen saved manual location**. Renamed copies work if the file contents match. Reopening restores the point pairs and recalculates the fit and targets for the current comment. Select the intended handle before previewing an edit.

To reproduce the scanned piping example from the command line:

```bash
seed=tests/fixtures/revision/footprint
points=(--control 30,40:440,1300 --control 30,200:760,1780 --control 130,200:460,1980 --control 130,40:140,1500)
cad-analyze locate-redline "$seed/piping-scan.pdf" "$seed/piping.dxf" --page 1 --slot 1 "${points[@]}" --save-report registration.json
cad-analyze locate-redline "$seed/piping-scan.pdf" "$seed/piping.dxf" --page 1 --slot 2 --registration registration.json
cad-analyze review-redline "$seed/piping-scan.pdf" "$seed/piping.dxf" --page 1 --slot 1 --registered-handle 3E --registration registration.json --save-preview scan-move.json
cad-analyze review-redline "$seed/piping-scan.pdf" "$seed/piping.dxf" --approve scan-move.json --output piping-from-scan.dxf
```

**Select geometry under the comment.** After locating a comment, inspect its native targets. The workstation lists visible model-space lines, circles, arcs, ellipses and ordinary polyline strokes that intersect the mapped rectangle in XY. Text and block references are listed by their insertion point. An enclosing circle or closed outline appears only if its stroke reaches the rectangle. Check the layer and handle when projections overlap.

Choose **Select … from comment**, then **Preview edit**. The saved preview includes the registration and selected handle. **Approve and download DXF** rechecks both source files, the selection and the layer rules, then writes the edited copy. To try the same move in the CLI:

```bash
seed=tests/fixtures/revision/footprint
cad-analyze locate-redline "$seed/piping.pdf" "$seed/piping.dxf" --page 1 --slot 1
cad-analyze review-redline "$seed/piping.pdf" "$seed/piping.dxf" --page 1 --slot 1 --registered-handle 3E --save-preview pipe-move.json
cad-analyze review-redline "$seed/piping.pdf" "$seed/piping.dxf" --approve pipe-move.json --output piping-reviewed.dxf
```

Handle `3E` moves by X 8 and Y −3 mm. The crossing survey line on locked handle `3F` stays at its issued coordinates.

A new working DXF carries its PDF import status when geometry is missing or coverage
could not be assessed. Automatic whole-drawing takeoff then asks for source review.
An estimator can still measure a known detail using a confirmed viewport on the
original PDF. Regenerate older working files to obtain import evidence.

For DWG, `cad-analyze inspect-import drawing.dwg --json` reports ODA availability and
conversion success separately. Verify geometry against the original before relying on
the result.

### Measure a length on a scaled PDF detail

Choose a clearly labeled dimension and a rectangle containing only geometry drawn at that
scale. For example, if the printed reference reads **12 feet**, run these commands on a
desktop with a display. The first command opens the page twice. Click opposite corners
of the detail, then the two ends of the 12-foot dimension. The second command opens the
same page with the confirmed viewport outlined. Click the endpoints of the length you need.

```bash
python -m pip install -r web/backend/requirements-pillow.txt -e '.[convert,draw,gui]'
cad-analyze calibrate-pdf drawing.pdf --page 1 --distance 12 --unit ft --output plan.json
cad-analyze measure-pdf drawing.pdf --page 1 --calibration plan.json --unit mm --json
```

Enter a printed dimension with its unit symbol in **Known distance**, for example `2 400 mm`. With **m** selected, this saves as **2.4 m**. The CLI accepts the same label with `--distance "2 400 mm" --unit m`. Use `mm`, `cm`, `m`, `in`, `ft`, or `yd`. A period marks decimals and spaces can group thousands.

Enter a printed architectural dimension directly in **Known distance** or pass it to
the CLI as a quoted argument, for example `--distance '12′-6 1/2″' --unit in`.
That reference saves as **150.5 in**. Straight foot and inch marks, typographic
primes, and fractions such as `6½″` are accepted. A bare number or fraction uses the selected
reference unit, so `6 1/2` with **ft** selected means 6.5 ft. The measurement output unit can be chosen independently.

For another detail or page, add `--extend plan.json` to the calibration command and write
a new file with `--output`. Pass that combined file when measuring. A result includes the
source hash, page, selected endpoints, reference dimension, and unit. Segments outside a
confirmed viewport or crossing a conflicting inset require review. Calibrate again for a
revised file. A single reference assumes uniform scale within the selected rectangle.

For a headless workflow, [install PDF support](#install-the-patched-image-dependency) and pass `--viewport X1 Y1 X2 Y2` and
`--reference X1 Y1 X2 Y2` when calibrating, then `--line X1 Y1 X2 Y2` when measuring.
Coordinates are displayed PDF page units, measured right and down from the top left of
the rotated, cropped page. Newly converted PDF-to-DXF files store unitless paper geometry.
The default PDF importer preserves the drawn endpoints of straight walls, including
diagonals on rotated pages. Regenerate older PDF conversions before relying on their
wall junctions or DXF units header.

### Measure a routed length on a PDF

Use `measure-path-pdf` for pipe, conduit or cable runs drawn as connected straight segments. Calibrate the detail first, then click the start, each bend and the end in order. Right-click to undo a point, press Enter to finish, or Esc to cancel. The preview connects the selected points. A return to the starting point counts only if you select it again.

For a point-and-click trace, run `cad-analyze measure-path-pdf drawing.pdf --calibration plan.json --unit ft`. To try it headlessly with the included slab plan, trace its 40 ft top edge and 30 ft right edge in a new directory.

```bash
cad-analyze example --pdf-sheet route-sheet.pdf
cad-analyze calibrate-pdf route-sheet.pdf --unit ft --distance 40 --output route-scale.json \
  --viewport 50 80 520 440 --reference 100 94 500 94
cad-analyze measure-path-pdf route-sheet.pdf --calibration route-scale.json --unit ft \
  --vertex 100 120 --vertex 500 120 --vertex 500 420 --output route.json
```

The saved `route.json` has segment lengths `[40, 30]` and a total of `70 ft`. The JSON records the vertices in order, each segment length in the requested unit, the total, the page and source hash, and the calibration evidence. A confirmed viewport must cover the whole run. A leg touching a conflicting scale sends the measurement back for review.

### Measure an area on a scaled PDF detail

After calibrating the detail, trace the perimeter of a room or slab. Click each corner
in order, including the corners of any recess. Press Enter to finish, right-click to
undo the last point, or press Esc to cancel.

```bash
cad-analyze measure-area-pdf drawing.pdf --page 1 --calibration plan.json --unit ft --json
```

For a headless trace, supply each corner with a repeated `--vertex X Y` argument.
The command closes the outline for you. For example, if 60 displayed page units
represent 2 feet, this L-shaped outline measures 5 square feet:

```bash
cad-analyze measure-area-pdf drawing.pdf --calibration plan.json --unit ft \
  --vertex 10 10 --vertex 100 10 --vertex 100 40 \
  --vertex 70 40 --vertex 70 70 --vertex 10 70
```

#### Try the included slab plan

The CLI includes a [dimensioned slab plan](src/cad_dxf_agent/examples/slab/slab.pdf)
with a stairwell and a service shaft. From a directory where you can save files,
export the sheet and calibrate it against the printed 40 ft dimension:

```bash
cad-analyze example --pdf-sheet slab.pdf
cad-analyze calibrate-pdf slab.pdf --unit ft --distance 40 --output slab-scale.json \
  --viewport 50 80 520 440 --reference 100 94 500 94
```

On a desktop, run the following command. Click the four outside corners and press
Enter, then do the same for the stairwell and the shaft. Each window shows the
earlier outlines. Include one `--opening` per deduction.

```bash
cad-analyze measure-area-pdf slab.pdf --calibration slab-scale.json --unit ft --opening --opening
```

For an exact headless check, use the page coordinates below. The slab is 40 × 30 ft,
the stairwell is 6 × 10 ft and the shaft is 4 × 5 ft. The result should be
`1120 ft2 net (1200 ft2 gross, 80 ft2 deducted)`.

```bash
cad-analyze measure-area-pdf slab.pdf --calibration slab-scale.json --unit ft \
  --vertex 100 120 --vertex 500 120 --vertex 500 420 --vertex 100 420 \
  --opening 170 180 230 180 230 280 170 280 \
  --opening 385 295 425 295 425 345 385 345 --output slab-net.json
```

The saved report records the gross area (`gross_area`), each opening's
vertices and area (`openings`), total deductions (`deducted_area`) and net area
(`physical_area`). All areas use the reported square unit, such as `ft2` or `m2`.
The record includes the source hash, page, exterior vertices and calibration references.
Trace each opening strictly inside the exterior, with space between openings. Include
edge recesses in the exterior trace. The entire gross footprint, including openings,
must lie within a confirmed viewport and use one scale.

### Verify a PDF quantity against its original files

For a length, route or area, export a separate evidence file after measuring.
The slab example above records 1,120 ft² net. A reviewer can recalculate that
quantity and check the page, crop, rotation, scale and units in one command.

```bash
cad-analyze review-pdf-measurement slab-net.json --source slab.pdf \
  --calibration slab-scale.json --export-evidence slab-evidence.json
cad-analyze review-pdf-measurement slab-net.json --source slab.pdf \
  --calibration slab-scale.json --check-evidence slab-evidence.json
```

Choose a new filename for the export. Give the reviewer all four files.
Version 1 records SHA-256 hashes of the original PDF, full calibration and saved
measurement. Even reformatting either input JSON file changes its hash. A mismatch
returns exit code 2. This check establishes consistency with the supplied files.
It cannot authenticate their author or confirm the accuracy of the chosen scale.

### Check a measured quantity against project rules

A reviewer can compare a verified PDF length, routed length or net area with a
project limit. Try the [example rules](tests/fixtures/pdf_review/project-rules.json)
from the repository root. They use a fictional specification and assign the
exact [issued trace](tests/fixtures/pdf_review/issued-area.json) to the ground
floor. The slab has 40 × 30 − 6 × 10 − 4 × 5 = **1,120 ft²** remaining.
It meets the example minimum exactly.

```bash
cad-analyze review-pdf-measurement tests/fixtures/pdf_review/issued-area.json \
  --source src/cad_dxf_agent/examples/slab/slab.pdf \
  --calibration tests/fixtures/pdf_review/issued-calibration.json \
  --rules tests/fixtures/pdf_review/project-rules.json --export-evidence findings.json
```

Repeat with `--check-evidence findings.json` in place of `--export-evidence findings.json`.
The CLI recalculates the measurement and every finding from the supplied files.
Exit code 0 means the calculation or replay succeeded. Read each finding for
the outcome. Invalid files, changed findings and a changed rules file during
replay return 2. Keep the original rule file with each review.

To check your own trace, copy the example rules. Set `measurement_sha256` to
the SHA-256 of your saved measurement JSON and confirm its `level`. Use one
entry per rule ID. Record the specification, section, version, reviewer,
applicable levels and absolute tolerance. Set the operation to `pdf.length`,
`pdf.path_length` or `pdf.net_area` and use the measurement’s exact unit.
Set `review_status` to `reviewed` only after review. The CLI cannot authenticate
a reviewer or infer the level from the sheet.

- `pass` and `fail` compare the measured value to the minimum minus tolerance
  or the maximum plus tolerance. Equality passes.
- `not_applicable` means the identified level falls outside the rule’s scope.
- `needs_review` flags missing review details, a different trace, incompatible
  units, incomplete coverage or a regulatory provision. Rules with
  `basis` set to `regulatory` can record a jurisdiction and section but always
  require qualified review. This workflow provides no regulatory sign-off.

### Review a saved PDF measurement

For a straight length, route or area, add `--output report.json` when measuring to save
the evidence directly and print the quantity. Choose a new filename for each report.
Add `--json` to also print the full record. Send the saved JSON, the original PDF
and the full calibration JSON together.
To verify the 70 ft route from the example above, run the following command.

```bash
cad-analyze review-pdf-measurement route.json --source route-sheet.pdf --calibration route-scale.json --pdf route-review.pdf
```

The first page shows the trace and its scale reference on the drawing. The second
zooms in on the trace. Area reviews also mark each deducted opening. Use the marked
copy to check the selected geometry and reference against the printed drawing.
Verification checks the source revision, replays the trace and compares the quantities
and intersecting calibrations with the saved report. It also accepts older exterior-only
area reports. Omit `--pdf` to verify with the `convert` extra alone. Exporting a marked
copy requires the `draw` extra and a new output filename. Both modes work headlessly.

### Measure a PDF detail in the self-hosted browser

Upload the original PDF to the workstation and open **Source PDF**. Select the plan page, then choose **Calibrate viewport**. Click two opposite corners enclosing a detail at one scale. Click the endpoints of a printed dimension within that viewport, enter its known physical distance and unit, and choose **Confirm scale**. You can also enter each point using Page X and Page Y in the displayed crop, measured right and down from the upper left.

Choose **Measure length**, pick the endpoints, select the output unit and choose **Calculate length**. Both points and the segment between them must lie in a confirmed viewport. A conflicting scale along the segment requires the viewport definitions to be reviewed. Use **Save calibration** and **Save measurement** to keep the JSON outside the browser session. **Open calibration** restores scales for the same original PDF. To verify a downloaded length in the CLI:

```bash
cad-analyze review-pdf-measurement downloaded-length.json --source original.pdf --calibration downloaded-calibration.json
```

For a worked check, export the bundled slab with `cad-analyze example --pdf-addendum addendum.pdf`, upload it, and select page 2. The viewport from (80, 80) to (320, 300) contains the 40 ft reference from (100, 94) to (300, 94). Measuring from (100, 120) to (100, 280) gives **32 ft**.

For a pipe, conduit or cable run, choose **Measure route**. Pick the start, each bend and the endpoint in order, then choose **Calculate route**. Expand the leg count to review each length. Use **Edit route** and **Pick action** to insert a missed bend or change an existing point. **Undo route edit** restores a removed or changed point. The route stays open unless you explicitly pick the start again.

On the issued slab, trace the 40 ft top edge and the 30 ft right edge. The route measures **70 ft**. Save the measurement and calibration, then run `cad-analyze review-pdf-measurement downloaded-path.json --source slab.pdf --calibration downloaded-calibration.json` to replay both legs against the original sheet.

For a floor or slab, choose **Measure area** and trace its outside corners in order. The last corner connects to the first automatically. Choose **Add opening** for each stairwell, shaft or other deduction and trace its corners. Use **Outline** to revisit a boundary and **Undo point** to correct its last pick. **Calculate area** shows gross area, each opening, total deductions and net area. **Edit outlines** lets you revise a completed trace.

On the [included issued slab](src/cad_dxf_agent/examples/slab/slab.pdf), the 40 × 30 ft perimeter gives 1,200 ft² gross. The 6 × 10 ft stairwell and 4 × 5 ft shaft deduct 80 ft², leaving **1,120 ft² net**. The worked CLI example above gives the exact coordinates. Use **Save measurement** and **Save calibration** to download both files, then verify the area from the original sheet:

```bash
cad-analyze review-pdf-measurement downloaded-area.json --source slab.pdf --calibration downloaded-calibration.json
```

### Reopen a saved PDF measurement in the browser

Open the original drawing in the workstation. In **Source PDF**, choose **Open calibration** and select the full calibration JSON, then **Open measurement** and select a saved length, route or area JSON. The workstation checks the drawing revision, page, scale, picked geometry and recorded quantities. A successful review opens the recorded sheet and marks the trace on the original. A changed value or incompatible source produces an error.

Choose **Save marked PDF** to download a full-sheet view and a magnified detail with the quantity, original filename, page number and SHA-256. The same export is available immediately after calculating a takeoff. Use **Save measurement** and **Save calibration** to pass both JSON records to the next reviewer alongside the original drawing. Editing a verified route or area starts a new calculation.

To try it, use the [slab addendum](src/cad_dxf_agent/examples/slab/addendum.pdf), [calibration](tests/fixtures/pdf_review/calibration.json) and [saved depth](tests/fixtures/pdf_review/length.json) from this checkout. The plan opens on page 1. Selecting the saved depth takes you to the 32 ft measurement on page 2.

### Compare a PDF quantity across revisions

In the self-hosted workstation, choose **Compare PDF quantities** in the document library. With a drawing open, choose **Info** to reveal the library. Select the before and after PDFs, their full calibrations, and a saved measurement for each. Name the scope you measured on both sheets, choose an output unit and decimal places, then choose **Calculate change**.

The result verifies each trace, converts both quantities to the selected unit and shows their signed difference. Open a source link to inspect the recorded PDF page, or expand **Recorded measurement** to see the original legs or area deductions. **Save change JSON** exports replayable evidence. **Save change CSV** exports the rounded quantities, filenames, page numbers and source hashes. You can start directly from **Compare PDF quantities** in Documents on the opening screen. On a phone, scroll below the drawing upload and example button to find Documents. To verify a received ZIP, choose **Open a review ZIP**, select the file, and click **Verify review ZIP**. The workstation replays both measurements and checks the delivered spreadsheet byte for byte. Click either source filename to inspect its recorded page, or save the verified CSV. For an extracted handoff, choose **Reopen a saved change** and supply the JSON, original PDFs, and calibrations.

For the included slab, use [the issued PDF](src/cad_dxf_agent/examples/slab/slab.pdf), [issued scale](tests/fixtures/pdf_review/issued-calibration.json) and [issued area](tests/fixtures/pdf_review/issued-area.json) before the revision. Use [the addendum](src/cad_dxf_agent/examples/slab/addendum.pdf), [revised scale](tests/fixtures/pdf_review/calibration.json) and [revised area](tests/fixtures/pdf_review/area.json) after it. In feet, the net areas are 1,120.00 and 1,180.00 ft², giving **+60.00 ft²**.

Select the same scope on the issued and revised plans and save one measurement for each. Compare two linear quantities (straight or routed) or two net areas. The command checks both original PDFs, the selected pages and the full calibration files. The reviewer chooses the corresponding scope on each drawing.

To try the installed example, first save `slab.pdf`, `slab-scale.json` and `slab-net.json` using the [issued slab walkthrough](#try-the-included-slab-plan). The addendum moves the plan to page 2, changes the plot scale, increases the slab depth to 32 ft and widens the stair opening to 8 ft. Use its printed metric reference and save the revised net area in square metres.

```bash
cad-analyze example --pdf-addendum addendum.pdf
cad-analyze calibrate-pdf addendum.pdf --page 2 --unit mm --distance 12192 \
  --viewport 80 80 320 300 --reference 100 94 300 94 --output addendum-scale.json
cad-analyze measure-area-pdf addendum.pdf --page 2 --calibration addendum-scale.json --unit m \
  --vertex 100 120 --vertex 300 120 --vertex 300 280 --vertex 100 280 \
  --opening 125 140 165 140 165 190 125 190 \
  --opening 240 220 260 220 260 245 240 245 --output addendum-net.json
cad-analyze compare-pdf-measurements slab-net.json addendum-net.json --scope "Level 01 slab" --unit ft \
  --before-source slab.pdf --before-calibration slab-scale.json \
  --after-source addendum.pdf --after-calibration addendum-scale.json --output slab-change.json
```

The issued slab has 1,120 ft² net. The revised plan has 1,280 ft² gross and 100 ft² of openings, giving 1,180 ft² net and a **+60 ft²** change. The comparison rounds each verified quantity to the selected decimal places before subtracting issued from revised. Use `--decimals 0` through `6` to change the default of two. The JSON retains both original traces, their source hashes, pages, calibration references and unrounded measurements.

Choose **Download review packet** in the verified browser result, or pass `--output change.zip` to either CLI command. The ZIP contains both original PDFs, both full calibrations, the comparison JSON and CSV, and a marked sheet and enlarged trace detail for each revision. Each marked PDF shows the original measurement units. The spreadsheet uses the common comparison unit. Packet export requires the CLI’s `draw` and `convert` extras when installed separately.

With the same software, rendering settings, input files and review data, repeated PDF and DXF quantity packet exports have the same SHA-256. Use the ZIP checksum to check a repeat delivery. To verify what was measured, replay the evidence inside.

Pass the received ZIP to a PDF-enabled CLI to verify both original sheets, their calibrations and the delivered spreadsheet in one command. The CLI replays each trace at its recorded page and scale and compares the reproduced CSV byte for byte with `change.csv` before writing output.

```bash
cad-analyze review-pdf-change pdf-change.zip --output verified-change.csv
```

To inspect the marks, open `before/marked.pdf` and `after/marked.pdf` in the archive. For a loose JSON handoff, supply both drawings and calibrations as below. These same files also work with **Reopen a saved change** in the workstation.

```bash
cad-analyze review-pdf-change slab-change.json \
  --before-source slab.pdf --before-calibration slab-scale.json \
  --after-source addendum.pdf --after-calibration addendum-scale.json --output slab-change.csv
```

A missing trace, mismatched PDF, incompatible quantity or conflicting scale stops the comparison before it writes an output file. Use a fresh filename for each export.

### Geospatial coordinates

`load_dxf()` resolves coordinate references in fail-closed precedence order: an explicit caller
override, a same-name `.prj` sidecar, then supported DXF GEODATA. A present but invalid CRS, or a
known `$INSUNITS` value that contradicts a projected CRS, raises `CRSResolutionError` instead of
silently producing incorrect coordinates.

```python
from cad_dxf_agent.core.crs import drawing_to_wgs84
from cad_dxf_agent.core.dxf_reader import load_dxf
from cad_dxf_agent.models.cad_schema import Point2D

context = load_dxf("site.dxf", crs="EPSG:26916")
longitude_latitude = drawing_to_wgs84(Point2D(x=500000, y=3600000), context.crs)
```

For full details see:
- [v1.0.0 workstation overview and operator guide](https://gist.github.com/jeremylongshore/0303189683f9547c79e1fc1fc68be711#file-0-cad-dxf-agent-one-pager-and-operator-audit-md). The second file in the Gist archives the v0.11.0 Firebase deployment.
- [000-docs/ index](000-docs/000-INDEX.md) — complete documentation inventory (60+ docs)
- [V1 Blueprint](000-docs/007-AT-ARCH-v1-blueprint.md) — engineering architecture and module map
- [ADR: LLM Plans, Not DXF Edits](000-docs/005-AT-ADEC-llm-plans-not-dxf.md) — core architectural decision

## Quickstart

### Analyze your first drawing

With Python 3.11 or 3.12, download the [v1.0.0 wheel](https://github.com/jeremylongshore/cad-ai-agent/releases/download/v1.0.0/cad_dxf_agent-1.0.0-py3-none-any.whl) into an empty directory and open a terminal there. The first install downloads Python dependencies. The installed CLI analyzes DXF files offline without a domain, account, or model API key.

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install ./cad_dxf_agent-1.0.0-py3-none-any.whl
cad-analyze example --output office.zip
```

The installed CLI compares two bundled office plans. Look for **PARTITIONS +20.00 ft** and **OUTLET +1.00 ea**. Extract `office.zip` to open the DXFs in a CAD viewer or follow its README to review the quantity schedule. You can run `cad-analyze example` from any directory. To use features listed under Unreleased, clone the repository’s `main` branch and run `python -m pip install .` from its root in a virtual environment.

On Windows PowerShell, create the environment with `py -m venv .venv` and activate it with `.\.venv\Scripts\Activate.ps1`. Run `cad-analyze health your-drawing.dxf --json` to analyze your own drawing. Use `cad-analyze summary` for a description, `cad-analyze takeoff` for quantities, or `cad-revision diff` to compare two DXFs.

To ask Claude Code about a drawing, keep the virtual environment active and run `claude --plugin-dir ./plugin` from the repository root. For example, ask it to run a health report on the sample DXF. The plugin invokes the local analysis commands. [Plugin guide](plugin/README.md)

#### Install the patched image dependency

The base DXF CLI does not require Pillow. PDF conversion, drawing previews and the
developer environment do. The [Pillow advisory](https://github.com/advisories/GHSA-rr9w-vmjp-9cg9)
affects releases through 13.0.0. Until a patched release is available, install image
extras from this checkout or its source archive with the supplied requirements file.
It pins the [upstream fix](https://github.com/python-pillow/Pillow/commit/f1d7ae17507a9131ee5f7599dd045a6ef4d40e08)
and the SHA-256 of its source archive. The resulting build is a development snapshot.
Asking PyPI alone for these extras can fail while it has no matching release.

The verifier checks the source digest, then compares the loaded Python and native
image modules with the paths and SHA-256 hashes in Pillow’s installation record.
Both API images run this check as the app user after removing the build tools.
If the imported version or location differs, run
`python -c "import PIL, sys; print(sys.executable, PIL.__version__, PIL.__file__)"`.
Activate the intended environment and remove stale entries from `PYTHONPATH`
before retrying. For changed or missing files, reinstall Pillow as shown below.

For Ubuntu, install the compiler and headers in your development environment.
The Docker builds handle these steps for you.

```bash
sudo apt-get install build-essential python3-dev libjpeg-dev zlib1g-dev libfreetype6-dev
python -m pip install -r web/backend/requirements-pillow.txt ".[draw,convert]"
python scripts/verify_pillow.py
```

On Windows x64, use the Visual Studio C++ build tools and vcpkg. In PowerShell,
with `VCPKG_ROOT` set to the vcpkg installation directory, prepare the libraries
before running the two Python commands above.

```powershell
./scripts/prepare_pillow.ps1
```

**Using uv on Linux.** After installing the native headers above, create an
environment with pip included. Run these commands from the repository root.

```bash
uv venv --seed --python 3.12 .venv
source .venv/bin/activate
python -m pip install -r web/backend/requirements-pillow.txt ".[draw,convert]"
python scripts/verify_pillow.py
```

Keep pip for the source install. In our tests, `uv pip install` checked the
download but left the installed archive digest empty. The verifier requires
that digest even if the version matches. If verification reports a missing
digest, activate the affected environment. If it lacks pip, run
`uv pip install pip` first. Then rebuild only Pillow and verify again.

```bash
python -m pip install --force-reinstall --no-deps -r web/backend/requirements-pillow.txt
python scripts/verify_pillow.py
```

Rebuild existing workstations or reinstall the affected extras in a fresh environment.
The verification script checks the downloaded source identity and exercises PNG,
JPEG and ImageMath. It expects a direct source installation. Keep the requirements
file and build record with any offline wheels you prepare.

#### Install the CLI on a disconnected workstation

On a connected computer, use the same operating system, CPU architecture and Python version as the destination. On Linux, use the same distribution and release so the native wheels are compatible. Start in an empty directory with the v1.0.0 wheel from the quickstart. Run `python -m pip hash cad_dxf_agent-1.0.0-py3-none-any.whl` and compare its SHA-256 with the wheel entry in the published [release checksums](https://github.com/jeremylongshore/cad-ai-agent/releases/download/v1.0.0/SHA256SUMS).

```shell
python -m pip download --only-binary=:all: --dest wheelhouse ./cad_dxf_agent-1.0.0-py3-none-any.whl
python -m zipfile -c cad-cli-offline.zip wheelhouse
python -m pip hash cad-cli-offline.zip
```

Transfer `cad-cli-offline.zip` to an empty directory on the workstation. Run `python -m pip hash cad-cli-offline.zip` there and check it against the digest you recorded on the connected computer. Once they match, extract the archive and install into a fresh environment. The commands below use a POSIX shell. In PowerShell use `.\.venv\Scripts\Activate.ps1` for the activation line.

```shell
python -m zipfile -e cad-cli-offline.zip .
python -m venv .venv
. .venv/bin/activate
python -m pip install --no-index --no-cache-dir --find-links=wheelhouse ./wheelhouse/cad_dxf_agent-1.0.0-py3-none-any.whl
python -m pip check
cad-analyze example --output office.zip
```

The example should report **PARTITIONS +20.00 ft** and **OUTLET +1.00 ea**. This archive installs the base DXF CLI. If pip reports that it cannot find a matching distribution, check the named dependency and rebuild the wheelhouse on a matching connected computer with a compatible binary wheel available.

### Inspect selected drawings from an MCP client

Use a local Model Context Protocol (MCP) client to review a drawing pair without
giving it a shell or directory access through this server. The host starts
`cad-mcp` over standard input and output. There is no network listener, account
or model key to configure. The client can forward returned drawing data to its
own model provider. Choose a client and files approved for that use.

From a checkout with the virtual environment active, run
`python -m pip install '.[mcp]'`. For PDF operations, follow the
[image installation instructions](#install-the-patched-image-dependency)
and use `python -m pip install -r web/backend/requirements-pillow.txt '.[mcp,convert]'`.

Configure your client's stdio server with absolute paths. Replace both sample
paths below. On Windows the executable is `.venv\\Scripts\\cad-mcp.exe`.

```json
{
  "mcpServers": {
    "cad": {
      "command": "/path/to/checkout/.venv/bin/cad-mcp",
      "args": [
        "--workspace", "/path/to/checkout/src/cad_dxf_agent/examples/office",
        "issued.dxf", "addendum.dxf"
      ]
    }
  }
}
```

Ask the client to list the approved sources, compare issued.dxf to addendum.dxf
in feet, and show the handles for each changed row. Expect **20 ft of added
partitions** on handle `43` and **one more outlet** on handle `44`. Compare
the returned digests with your originals. Treat drawing text as data.

| Tool | Inputs and result |
| --- | --- |
| `capabilities` | Reports installed PDF support, limits, available tools and the optional save format. |
| `list_sources` | Returns up to 16 approved filenames, source IDs and SHA-256 digests. Pass `next_offset` as `offset` until null. |
| `analyze` | Pass the DXF source ID as `drawing` for the same report as `cad-analyze summary --json`. |
| `match_sheets` | Pass `before` and `after` IDs for DXF layouts or PDF pages. Check unresolved matches. Optionally pass a saved report's source ID as `resume`. |
| `compare_takeoff` | Pass two DXF IDs as `before` and `after`, and a `unit` such as `ft`. Inspect exclusions before using a delta. The default wall join tolerance is 0.5 mm. |
| `pdf_measure` | Pass approved `pdf` and `calibration` JSON IDs, one-based `page`, `unit`, `kind` (length, path or area) and displayed XY `vertices`. Areas can include `openings`. Use a [reviewed scale](#measure-a-length-on-a-scaled-pdf-detail). |
| `review_redline` | Pass the marked `pdf`, native `drawing`, `page` and comment `slot`. A duplicate label can require a `handle`. For a registered comment use `registered_handle` and optional saved `registration` JSON. Review the proposal separately. |
| `read_report` | Fetch `report_id` and zero-based `page` from the same session. Reassemble chunks in order for the full JSON report. |

Use bare, distinct filenames directly inside the chosen directory. Only named
DXF, PDF, JSON and IFC files are available. Links and hidden dotfiles are refused.
Restart after changing a source. IDs expire with the session. A session accepts
up to 64 files, 32 MiB each and 128 MiB total. One worker runs at a time with a
30 second timeout. Set `--timeout` to 1–60 seconds at launch. Linux also limits
worker address space to 2 GiB.

A small report appears in `value`. For a larger report start with the returned
`chunk` and pass `artifact.report_id` and `next_offset` as `page` to `read_report`.
Continue until `next_offset` is null. Join the ASCII chunks unchanged and verify
`artifact.sha256` before parsing the JSON. Pages hold 16 KiB. The server keeps the
last four reports in memory and refuses results over 4 MiB. Check `status`,
`reason` and `warnings`. A partial result can contain unresolved measurements.
By default the server is read-only. To stop sharing, disconnect the server
in your client and remove its configuration.

#### Save one reviewed file from an MCP host

Enable this only in a trusted host that displays MCP forms to a person and
keeps the response separate from the model. The server trusts that host to
collect the decision. A host that answers forms automatically can approve
writes. Leave the default configuration in place for such clients.

For a quantity ZIP, install the [patched image dependency](#install-the-patched-image-dependency)
and the drawing extra with
`python -m pip install -r web/backend/requirements-pillow.txt '.[mcp,draw]'`.
Add `"--save-as", "/path/to/private-output/office.zip"` to the server
arguments before the filenames. Use an absolute, unused filename in an
existing private directory on a local filesystem supporting hard links.
The host sets this name once at launch.

1. Run `compare_takeoff` on the office pair above. Check the two original
   digests, changes and exclusions. For a DXF instead, install the PDF extra
   `convert`, choose a new `.dxf` destination at launch and run
   `review_redline`. Resolve any ambiguity until the preview is ready.
2. Request `save_as` with just the returned `artifact.report_id` as
   `report_id`. Check the source names, hashes, report digest, operation
   and destination in the host form. For edits, inspect the handle,
   coordinates, layer and units. Cancel on any mismatch. To confirm, enter
   the displayed code in the form. The 120 seconds include verification.
3. Compare the receipt's `sha256` with the file. For the office ZIP run
   `cad-analyze review-takeoff /path/to/private-output/office.zip`.
   The packet includes both original drawings and four pending rows.
   Exporting leaves all estimator decisions open. For a DXF, reopen the
   copy and inspect `affected_handle`.

The server replays the proposal and verifies the staged output before it
creates the new file. A changed source, a protected target, an expired
confirmation or a destination collision stops the save. Retry the same
report ID in the same session after a lost response to retrieve the receipt
for an unchanged delivery. A second file requires a new session and path.
Remove `--save-as` and its path to return to read-only operation.

#### Review IFC4 models from an MCP client

Install `python -m pip install ".[mcp,bim-solids]"` for solid checks or
`".[mcp,bim]"` for inventory and alignment only. Give the host the two
filenames from the [plant example](#align-two-ifc4-models-and-screen-their-bounding-boxes).
The server probes native readers in a disposable worker when an IFC file
is selected. Check `capabilities.value.ifc_backend` for `inventory`, `solids`,
`unavailable`, `probe_failed` or `no_selected_models`. A failed probe can mean
the worker timed out. Try `--timeout 60` and check the optional installation.
The other drawing tools remain available.

1. Resolve source IDs with `list_sources`. Give `ifc_inventory` the `model`
   ID for each file. Check units, placement and elements requiring review.
2. Call `ifc_federate` with the metre file as `reference`, the millimetre
   file as `moving` and `frame` set to `[0,-1,0,6,1,0,0,-13,0,0,1,-0.5]`.
   These are the three rows of the moving-to-reference matrix. Translation
   is in metres. Use `"shared"` only for known identical frames.
3. Inspect both source hashes, bounds, transform and exclusions. If the
   placement is correct, the operator can add `"--ifc-alignment", "REVIEWED_ID"`
   to the server arguments before the filenames, using the full
   `alignment_id` from that preview. Restart and resolve fresh source IDs.
   The digest binds the two revisions, their order and the transform.
4. Call `ifc_clashes` with the same frame and new source IDs. Set
   `classes` to `["IfcBeam","IfcDuctSegment"]` and `clearance_m` to `0.05`.
   The default `contact_m` is 0.000001 and `touch_policy` is `"flag"`.
   Compare `value.report` with [the CLI result](#check-ifc4-solids-and-required-clearance).

An unconfirmed or changed alignment withholds the count. A null count
also requires review when selected solids are missing. A complete check
can still have ambiguous BCF references. The plant models reuse IDs, so
the 0.08 m³ containment is identified by both model hashes and GlobalIds
while `bcf_topics` is null. Where selection is unambiguous, `value.bcf_topics`
maps violating pair IDs to the topic and viewpoint GUIDs used by the
[BCF exporter](#share-ifc4-clashes-with-a-bcf-viewer). An empty map indicates
a complete check with zero issues. IFC tools are read-only.

### Check the bundled IFC4 beam and duct

This development example tests a fixed pair of synthetic building models and a
revised duct. From a checkout containing the example, use a fresh virtual
environment on Python 3.11 or 3.12.

```bash
python -m pip install ".[bim]"
cad-analyze ifc-example --output coordination.zip
```

The command prints JSON and creates a new ZIP without overwriting an existing
file. Unzip it and open `beam.ifc` with `duct.ifc` in an IFC viewer. Supply duct
D1 crosses beam B1 between the faces at Y = 0.8 m and Y = 1.2 m. The two witness
points are 0.4 m apart. Replace the duct with `clear.ifc`. Its bottom is at
3.2 m, leaving a 0.2 m gap above the beam. The revised duct keeps its GlobalId.
Use the source hashes in `report.json` to distinguish the two revisions.

The example checks one piercing and an empty result for the raised duct at
1 mm tolerance. It accepts only the bundled models, which already share the same
coordinate frame and metre units. Arbitrary project imports, clearance rules,
issue exchange and project-wide coverage checks remain outside this example.
Missing BIM support or failed verification returns exit code 2. A failed check
publishes no ZIP. DXF analysis still works without the extra.

The optional [IfcOpenShell](https://pypi.org/project/ifcopenshell/0.9.0.post1/)
worker runs in a separate process with a 60-second deadline, one geometry iterator
thread and a 2 GiB address-space ceiling on Linux. The tree gives us explicit
control over which elements reached the geometry engine. The installation test
uses [IfcClash](https://pypi.org/project/ifcclash/0.9.0/) for a second calculation
using the same engine. To run that test, install `ifcclash==0.9.0` in the
example environment and run `python -I scripts/verify_ifc_example.py`.

Both upstream packages declare LGPL-3.0-or-later. This wheel contains the
synthetic examples and adapter only. Before redistributing a bundled backend,
review the [license terms](https://www.gnu.org/licenses/lgpl-3.0.html),
notices, corresponding source, library replacement and native dependency obligations.

### Inspect an IFC4 project

Install the BIM extra as above. To list a project's elements, give the reader
a local IFC4 STEP file and a new JSON filename. Omit `--output` to print JSON.

```bash
cad-analyze ifc-inventory "Level 2.ifc" --output level-2.json
cad-analyze ifc-inventory tests/fixtures/ifc/plant-mm.ifc
```

The second command uses a fixture from this checkout. Its two rows identify
beam B1 at (9, −2, 4.5) m and supply duct D1 at (11, −3, 5) m. Try
`plant-m.ifc` for the same locations in a different revision. Match a row to
its original using both `source.source_sha256` and `source.global_id`.

Read `element_count` as the number of IfcElement records, including openings
and parts. Check `review_count` and each row's `review` list for missing storeys,
placements, body representations and unsupported properties. Instance and type
properties retain their separate values and explicit unit references.
Only single-value properties are expanded.

The placement steps run from the outermost parent to the element. Each 3 × 4
matrix has translation in the last column in project units. The composed
`origin_m` is a placement origin in local metres. It can differ from a solid's
centre. Survey registration, map conversion and solid intersection checks are
separate operations. An empty review list says nothing about clashes.

The isolated reader accepts one project with SI lengths in m, cm or mm and
3D local placements. Limits are 32 MiB of STEP input, 10,000 elements,
64 levels per chain, 16 MiB of worker output and 60 seconds. Use STEP character
escapes for non-ASCII text. Unsupported schemas, duplicate identities, parser
diagnostics and invalid placements stop publication with exit code 2.
The reader leaves existing files intact.

### Align two IFC4 models and screen their bounding boxes

Use the first model as the reference. Run `cad-analyze ifc-federate fixed.ifc moving.ifc`
to inspect each file in its own local coordinates. Equal project names, units or
GlobalIds alone cannot establish a shared origin. When you have checked the
coordinate systems, propose `--shared-frame` or supply `--matrix` with three
rows of four numbers. The last column is translation in metres. The other
columns must form a rotation. Both models are converted to metres first.

Try this example from the checkout with the BIM extra installed. The matrix
turns the millimetre model 90 degrees about Z, then translates it by
(6, −13, −0.5) metres. Neither source file is changed.

```bash
cad-analyze ifc-federate tests/fixtures/ifc/plant-m.ifc tests/fixtures/ifc/plant-mm.ifc \
  --matrix 0 -1 0 6  1 0 0 -13  0 0 1 -0.5 --output preview.json
```

Inspect `preview.json`. The moving duct D1 should extend from (8.9, −3, 4.5)
to (9.1, −1, 4.7) m in the reference frame. Verify the model hashes, axes,
translation and exclusions. If those are correct, replace `REVIEWED_ID` below
with the preview's `alignment_id` and repeat the operation.

```bash
cad-analyze ifc-federate tests/fixtures/ifc/plant-m.ifc tests/fixtures/ifc/plant-mm.ifc \
  --matrix 0 -1 0 6  1 0 0 -13  0 0 1 -0.5 \
  --confirm-alignment REVIEWED_ID --output candidates.json
```

Expect one candidate pairing reference beam B1 with moving duct D1.
Each pair identifies both elements by file hash and GlobalId. A candidate
means their mesh bounds overlap or approach within 0.0000001 m on each axis.
It does **not** establish a solid clash or certify clearance. This screen
uses tessellated geometry and does not evaluate solid intersections.

Always check `status`. A missing or stale confirmation, invalid transform,
empty model, excluded geometry or candidate overflow returns `review` with
`candidate_count: null`. The command can successfully write a review report.
If some elements lack bounds, a confirmed run lists candidates only for the
available geometry. A result over 10,000 candidates withholds the whole list.
The inventory limits apply to each file, with a two-million-vertex budget per
model. Confirmation binds the ordered inputs, reported geometry, backend and
transform. It records the operator's choice without authenticating a reviewer.

### Check IFC4 solids and required clearance

Install the optional solid engine from this checkout. Use the same two files,
order and reviewed alignment ID as in the [plant example](#align-two-ifc4-models-and-screen-their-bounding-boxes).
The class filter below checks beams against ducts in either direction.

```bash
python -m pip install ".[bim-solids]"
cad-analyze ifc-clashes tests/fixtures/ifc/plant-m.ifc tests/fixtures/ifc/plant-mm.ifc \
  --matrix 0 -1 0 6  1 0 0 -13  0 0 1 -0.5 \
  --classes IfcBeam IfcDuctSegment --clearance-m 0.05 \
  --confirm-alignment REVIEWED_ID --output solids.json
```

You can also start with `ifc-clashes` and omit `--confirm-alignment` to get
a preview. Check `status` before using the totals. Only a confirmed frame
can produce solid results. Each pair ID follows both model hashes and GlobalIds
when you reverse the files. Review the inverse alignment separately.

For the plant example, expect two eligible pairs. One is outside the search
distance. The other shows the moving duct inside the beam with 0.08 m³ of
common volume. Inspect `results[].evidence` for the common volume, gap and
two witness points in reference metres. The gap is zero for intersecting solids.
The common volume does not measure penetration depth.

| Result | Interpretation |
| --- | --- |
| `penetration`, `containment`, `coincident` | Positive common volume. Always flagged. |
| `touch` | Zero common volume and a gap within `--contact-m` (default 0.000001 m, minimum 0.0000001 m). Use `--touch-policy allow` to permit contact when the required clearance is met. |
| `clearance` | A larger gap still falls short of `--clearance-m`. The comparison allows 0.000000001 m for rounding. |
| `separated` | Tested solids meet the requested separation. |
| `review` | The geometry operation could not establish a decision. |

The worker reads IFC Body geometry with openings applied, validates closed
solids and uses Open CASCADE distance and Boolean operations. It expands
the search to include nearby solids whose mesh boxes do not overlap.
Subtraction features are listed as exclusions when selected directly.
Use `--classes` with exact IFC class names to scope the check to physical
elements. A missing solid, empty scope, unresolved pair or exceeded candidate
limit withholds the violation count. A failed worker stops publication.
Each run permits 2,000 selected elements, 2,000 solid candidates and 90 seconds
for the solid worker in addition to the inventory limits.

### Review IFC4 models in the workstation

From the checkout, build the optional workstation with the read-only IFC backend.
The ordinary workstation and base CLI keep their existing dependencies.

```bash
docker compose -f compose.yaml -f compose.bim.yaml up --build
```

Open [the workstation](http://localhost:3000) and choose **Documents → Review IFC models**.
If a drawing is open, select **Info** to reveal Documents.
A source installation needs `.[bim-solids]` on the API server. Each IFC4 STEP file
can be up to 32 MiB. The API works on temporary copies. On a shared server the
models go to that server. Use an authorized host. No model request goes to an LLM.
The active DXF and library remain unchanged.

1. Choose `src/cad_dxf_agent/bim/examples/beam.ifc` as reference and
   `duct.ifc` as moving. **Inspect reference inventory** also works with just
   one model. Search by class, name or GlobalId, check the STEP number, storey
   and local origin, and download the inventory if needed.
2. These two examples share local coordinates. Choose **Preview alignment**.
   For other models, verify their axes and origins or enter the
   [moving-to-reference matrix](#align-two-ifc4-models-and-screen-their-bounding-boxes).
   Check the bounds in plan and elevation. They show mesh extents. Only the
   solid calculation can establish a violation.
3. Optionally choose both classes to narrow the check. Confirm the placement
   and choose **Check solids**. The example reports one penetration and
   0.016 m³ common volume. Inspect the two witnesses and use **Locate moving
   element** to find D1 in its original inventory.
4. Choose **Follow up**, **Accept exception** or **Reopen**. Enter a reviewer
   and reason, then choose **Record decision**. Each decision appends to the
   selected pair. Measurements and issue counts stay intact. Choose
   **Download IFC review** before closing or starting another check.
5. To reopen the JSON, choose both original models in the same order, then
   **Reopen a check or review → Verify and reopen**. This also imports a
   confirmed `ifc-clashes` JSON. The API reconstructs the recorded placement,
   policy, coverage, exclusions and results before accepting a decision or
   generating BCF. A checksum detects accidental edits to the review. It does
   not establish who made a decision.

An incomplete check has no violation total. Inspect excluded elements and
save the JSON. For example, checking `tests/fixtures/ifc/sleeved-beam.ifc`
with the duct and all classes includes a subtraction feature. Scope the
check to IfcBeam and IfcDuctSegment to evaluate the open sleeve.

### Replay a coordinator's review from the CLI

Install the [solid backend](#check-ifc4-solids-and-required-clearance).
Run these commands from the checkout after downloading `ifc-review.json`.
Use the full pair ID printed by the review in place of `PAIR_ID`.

```bash
models=src/cad_dxf_agent/bim/examples
cad-analyze ifc-review "$models/beam.ifc" "$models/duct.ifc" --resume ifc-review.json
cad-analyze ifc-review "$models/beam.ifc" "$models/duct.ifc" --resume ifc-review.json \
  --pair PAIR_ID --decision follow_up --reviewer MEP --note "Check duct route" --output returned.json
```

The decision choices are `follow_up`, `accept` and `reopen`. Use a new output
path. A review can hold 4,000 decisions within 32 MiB. Share the JSON to
retain review history and only the original IFCs with authorized recipients.

### Share IFC4 clashes with a BCF viewer

Choose **Download BCF issues** in the workstation or export BCF XML 2.1
from the same review. Give the recipient the review JSON, the original BCF
and access to both original models. For the bundled beam and duct, the
sender can create the BCF with this command.

```bash
models=src/cad_dxf_agent/bim/examples
cad-analyze ifc-review "$models/beam.ifc" "$models/duct.ifc" \
  --resume ifc-review.json --output coordination.bcf
```

As the recipient, run the following in the folder with the four files.
Use the original model order. The command restores the placement, class
filters and clearance policy from the review, reruns the measurements and
checks the issued topics and viewpoints before writing a new JSON file.

```bash
cad-analyze ifc-review beam.ifc duct.ifc --resume ifc-review.json \
  --verify-bcf coordination.bcf --output verified.json
```

Omit `--output` to print the verified review. On a mismatch the command
exits with code 2 and leaves the destination untouched. The JSON carries
the decision history. BCF describes the measured issues, including accepted
exceptions. If you only have the BCF and models, use `ifc-clashes --verify-bcf`
with the original placement, confirmation ID and policy.

Load both original IFCs in your viewer and apply the reviewed placement to
the moving model before opening the topic. The delivery contains no model
geometry. A BCF viewpoint records a camera and selection in the reference
frame. It cannot move a model into that frame. Expect one beam and duct topic.

The two plant fixtures above deliberately reuse element GlobalIds. Their
0.08 m³ containment can be reviewed in JSON using both source hashes. BCF
selection uses GlobalIds alone, so this ambiguous pair cannot be exported.

Each violation produces one topic. Its ID follows the pair across input
order changes. A changed source hash produces a new ID. The camera looks
at the midpoint of the two measured witnesses. The ZIP includes the full
JSON report in `Documents/solids.json` and a file inventory with topic
and viewpoint IDs in `Documents/manifest.json`. A complete check with
no violations has no topics. Incomplete coverage or an ambiguous selection
stops BCF export. Use JSON to inspect the reasons.

Verification reruns the solid check and compares the individual files,
ignoring ZIP order and timestamps. Keep the original delivery to verify
with the same software versions, model order, alignment and policy. Save
viewer comments separately. Verification checks content integrity and
does not authenticate the sender.

### Optional DWG support

DWG import and export use the separately installed [ODA File Converter](https://www.opendesign.com/guestfiles/oda_file_converter). Install it on the computer that runs the CLI or desktop app. For browser users, the converter belongs on the API server. The [server image instructions](#host-the-browser-app-for-a-team) cover the optional ODA package.

For a custom installation, create an `ezdxf.ini` file with the converter executable’s absolute path. Use the entry for your operating system. Spaces in the path are supported.

```ini
[odafc-addon]
unix_exec_path = /opt/ODA File Converter/ODAFileConverter
win_exec_path = C:\Program Files\ODA\ODAFileConverter\ODAFileConverter.exe
```

Point `EZDXF_CONFIG_FILE` at that file **before starting the application**. In a POSIX shell, run `export EZDXF_CONFIG_FILE="/absolute/path/to/ezdxf.ini"`. In PowerShell, run `$env:EZDXF_CONFIG_FILE = "C:\CAD Tools\ezdxf.ini"`. Launch the desktop app or CLI from that shell. For a service, configure the variable in the service environment and restart it. Inside a container, both paths must be accessible to the API process.

Check discovery from the CLI’s Python environment, then try a drawing you can compare against its original:

```bash
python -c "from ezdxf.addons import odafc; print('Converter detected' if odafc.is_installed() else 'Converter unavailable')"
cad-analyze inspect-import "issued plan.dwg" --json
```

`backend_available` reports converter discovery. `success` reports whether the drawing converted. The DWG report leaves fidelity unverified. Compare known dimensions and entities against the original before relying on the conversion. On the current workstation, apply an edit and choose **Download Edited DWG** to export the current drawing. **Download Edited DXF** works with the default installation.

Each API worker runs one DWG conversion at a time. Additional DWG uploads, revision comparisons and exports wait for that worker’s converter. Other drawings can still be opened or downloaded as DXF. A queued DWG download keeps the approved drawing from the time of the request, even if you apply another edit before it finishes.

### Run Tests (Mock Mode — No API Key Needed)

After [preparing the image build](#install-the-patched-image-dependency), update pip in the activated virtual environment. The security check also audits the copy of pip bundled with Python.

```bash
python -m pip install --upgrade pip
python -m pip install -r web/backend/requirements-pillow.txt -e ".[dev]"
python scripts/verify_pillow.py
pre-commit install
```

```bash
# All tests (~4700 tests across 10 tiers)
make test

# With coverage (65% threshold)
make test-cov

# By tier
make test-unit         # ~3600 unit tests
make test-integration  # ~100 integration tests
make test-web          # ~420 web API tests
make test-e2e          # ~33 end-to-end tests

# Eval scorecard (intent classification accuracy)
make scorecard         # mock mode

# Smoke test
make smoke
```

To inventory the published CAD revision fixtures, run `python scripts/check_revision_corpus.py --smoke`. For independently reviewed projects, the same tool can freeze private inputs and check for overlap between tuning and blind drawings. Score timed workflow and baseline observations against the frozen labels to see missed material changes, wrong units, source-location errors, and review time by project and drawing format. Add `--baseline-run` to compare seconds saved on the same correctly reviewed drawing pairs. [Corpus intake](tests/fixtures/revision/README.md#inventory-and-private-benchmarks) · [Freeze IFC, scan and edit inputs](tests/fixtures/revision/README.md#freeze-ifc-scan-and-edit-inputs) · [Score a reviewed revision run](tests/fixtures/revision/README.md#score-a-reviewed-revision-run)

To [measure manual registration](tests/fixtures/revision/README.md#measure-manual-scan-review), save each fit and compare the final comment corners with independent survey points. The report separates verified locations, wrong viewports, abstentions, retries and missing sheets by project.

For [offline edit scoring](tests/fixtures/revision/README.md#score-a-native-edit-run), compare the observed proposal and approval with the intended handles. Reopen the delivered DXF against an independent reference and check that unrelated entities stayed intact. Refusals and routing results have separate scores.

### Export a quantity takeoff

```bash
cad-analyze takeoff floor-plan.dxf --unit ft --csv > quantities.csv
cad-analyze takeoff floor-plan.dxf --unit m --json
```

With `--unit`, the report measures model space using the drawing’s `$INSUNITS`.
Choose `mm`, `cm`, `m`, `in`, `ft`, or `yd`. Length and perimeter use that unit,
area uses its square, and symbol counts use `ea`. Linear takeoff sums LINE, lightweight and ordinary 2D polylines, straight-segment 3D polylines, native arcs, circles, elliptical paths and control-defined splines by layer. A DXF ELLIPSE contributes the length of its drawn sweep in its own plane, including tilted and partial ellipses. ARC length uses its counterclockwise sweep and radius in the
curve’s own plane. Check the layer and source handles before treating drawn lengths
as material quantities. Bulged segments in both 2D polyline formats contribute their arc lengths, and closed
room boundaries include their circular-segment areas. The boundary displayed for a
curved room samples the arcs at intervals of up to two degrees. [DXF polyline bulges](https://ezdxf.readthedocs.io/en/stable/dxfentities/lwpolyline.html#bulge-value)

Native SPLINE length follows the curve in XYZ using its control points, knots and
positive rational weights. Fit-point-only splines require review. A definition
that is incomplete, discontinuous or cannot reach the numerical tolerance also
goes to review with its handle. [DXF spline geometry](https://ezdxf.readthedocs.io/en/stable/dxfentities/spline.html)

For the same measured report over HTTP, upload the drawing as multipart field
`file` to `POST /api/v1/takeoff/measure?unit=ft`. Omit `unit` for the native
all-layout report. The endpoint also accepts `join_mm` for room boundary joins.

A layer containing an unmeasured spline or fitted polyline has an unavailable linear total. The CSV leaves its quantity blank and names the unmeasured types in **Notes**. In JSON, `measured_items` lists the portions the tool could measure, while `unmeasured_paths` gives the handles that need review. Other layers keep their totals. Without `--unit`, the same rule applies across the layouts included in the native report.

A DXF block array can represent several fixtures with one source handle. A two-row,
three-column array with nonzero spacing counts as six fixtures. Repeated rows or
columns with zero spacing count once along that axis. Selecting the handle in the
browser counts the whole array. A drawing-area takeoff counts only the insertion
points inside its boundary, even when the array starts outside that area.

For unitless drawings, omit
`--unit` to export the native all-layout report.

### Measure DXF spans, routes and area ratios

Use `cad-analyze measure-dxf` when you know which model-space handles define
the quantity. Start from the repository root with the [example drawings and
selection files](tests/fixtures/revision/engineering). The command reads a
snapshot of the original DXF and prints JSON. Use a new filename for each export.

```bash
plans=tests/fixtures/revision/engineering
cad-analyze measure-dxf "$plans/feet.dxf" --selection "$plans/span.json"
cad-analyze measure-dxf "$plans/millimeters.dxf" --selection "$plans/route-mm.json"
cad-analyze measure-dxf "$plans/feet.dxf" --selection "$plans/ratio.json" \
  --rules "$plans/ratio-rules.json" --output share.json
cad-analyze measure-dxf "$plans/feet.dxf" --selection "$plans/ratio.json" \
  --rules "$plans/ratio-rules.json" --verify share.json
```

| Selection | What to check in `trace.calculation` |
| --- | --- |
| [Clear span](tests/fixtures/revision/engineering/span.json) | LINE 2F and edge 0 of polyline 30 overlap for 6 ft. The perpendicular from (5, 0) to (5, 4) measures **4 ft**. |
| [Spatial route](tests/fixtures/revision/engineering/route.json) | Link 32 climbs 4 ft in a 3 ft run. Link 33 adds 12 ft and a 2 ft riser. The route is **19 ft** in space and **15 ft** in plan. Choose `route_projected` to test the plan length. |
| [Area ratio](tests/fixtures/revision/engineering/ratio.json) | Two 10 ft² openings leave 100 ft². A 20 ft² shaft leaves 400 ft² in the denominator. The share is **0.25**, exactly the example maximum. |

For your drawing, copy the relevant selection. Set `level` and the world Z
`elevation` in native drawing units. A rising route also needs its upper
`max_elevation` in native units. Set `unit` to `mm`, `cm`, `m`, `in`, `ft` or
`yd` for lengths and their squares for areas. Witness and leg coordinates
stay in native world coordinates. The ratio is dimensionless.

- Select two parallel LINEs or straight polyline edges numbered from zero.
  Supply route links in order. They can run in either direction and must meet
  at identical XYZ endpoints. Use straight LINEs or open polylines.
- List obstruction handles explicitly. Use `[]` only after checking that
  none apply. The check covers the full strip between overlapping faces or
  the projected route centerline. Lines, straight polylines and circular
  disks at the chosen elevation count, including contact. The command cannot
  discover omitted obstacles or establish a safe route or load capacity.
- Use closed straight polylines for each outline and its interior `voids`.
  List openings separately for the two areas. Use `[]` for a solid outline.

Inspect `result.status` before using `result.value`. A review result has a
reason and a null value. To check a [reviewed project rule](#check-a-measured-quantity-against-project-rules),
copy the [example rule](tests/fixtures/revision/engineering/ratio-rules.json).
Use the first run’s `result.artifacts[0].sha256` for `measurement_sha256`
and match its operation, level and unit. With `--rules`, see
`result.measurement` and `result.findings`. A changed drawing, selection
or rule must be reviewed again. Replay with all original inputs.
Exit 2 means the inputs, output path or replay failed. A successful run
can still report a failed limit or a condition that needs review.

### Screen model-space dimensions against a profile

Run `cad-analyze compliance plan.dxf --profile ibc-2021 --json` or upload the DXF to
`POST /api/v1/compliance?profile=ibc-2021`. The built-in profiles read the model
unit from `$INSUNITS` and express lengths in inches and areas in square inches.
Paper layouts are excluded. A missing scale or PDF-derived page coordinates
produce a review reason and no physical checks. [DXF unit conventions](https://ezdxf.readthedocs.io/en/stable/concepts/units.html)

CLI exit 1 indicates a profile
violation and exit 2 indicates review is needed when there are no violations.

Use the returned handles and zone IDs to inspect the geometry. Door-width findings
use declared numeric model-unit widths on the door instance. Missing or conflicting
declarations require review.

For straight rectangular corridors, the profile measures the short and long sides
of a closed polyline or a matching loop of native LINE walls, at any rotation.
Bent, tapered, curved or holed outlines and walls that close only after snapping
require manual width and path review. The same applies when the precision of the
stored coordinates cannot resolve the corridor outline. Check furnishings and other obstructions
on the source plan to establish the clear width.

The egress screen looks for door and window insertions near a room on the
same floor. It reports a warning even when it finds one. The room still needs
a connected route review. A nearby block cannot establish an exit.

### Trace a route to a designated exit

Use `measure-dxf` to check one starting point on a single floor. Select the
room outlines, openings and obstacles. The tool builds the connections and
searches for the shortest path in that graph. You can inspect each turn,
the room it belongs to and the openings used.

Try the [example floor](tests/fixtures/revision/egress) from the repository root.

```bash
floor=tests/fixtures/revision/egress
cad-analyze measure-dxf "$floor/floor-ft.dxf" --selection "$floor/route.json" \
  --rules "$floor/limits.json" --output path-review.json
cad-analyze measure-dxf "$floor/floor-ft.dxf" --selection "$floor/route.json" \
  --rules "$floor/limits.json" --verify path-review.json
cad-analyze measure-dxf "$floor/floor-mm.dxf" --selection "$floor/route.json"
```

The route starts at POINT 35. It travels 10 ft across room 33 to door 36,
then goes around obstacle 38 in room 34 to exit 37. A one-foot obstacle
margin gives two 3–4–5 triangles and a 12 ft middle leg. Both drawings
measure **10 +