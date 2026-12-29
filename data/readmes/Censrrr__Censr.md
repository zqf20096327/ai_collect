<div align="center">

<h1>Censr</h1>

<p><strong>Hide the login code. Keep the bug report useful.</strong><br />
Censr finds sensitive details in screenshots on your Mac. You choose what to hide before sharing.</p>

<p>
  <img src="https://img.shields.io/badge/platform-macOS%2014%2B-black?style=flat-square&logo=apple" alt="macOS 14+" />
  <img src="https://img.shields.io/badge/Swift-Native-F05138?style=flat-square&logo=swift&logoColor=white" alt="Swift" />
  <img src="https://img.shields.io/badge/Processing-On--Device-2EA043?style=flat-square" alt="On-device processing" />
  <img src="https://img.shields.io/badge/ForgeHacks-AI%20%2B%20Cybersecurity-7C3AED?style=flat-square" alt="ForgeHacks AI + Cybersecurity" />
</p>

<p>
  <a href="#see-it-in-action">Demo</a> •
  <a href="#quick-start">Quick start</a> •
  <a href="#local-ai-review">Local AI</a> •
  <a href="#how-it-works">How it works</a> •
  <a href="#tests">Tests</a> •
  <a href="#project-structure">Source</a> •
  <a href="#roadmap">Roadmap</a>
</p>

</div>

## See it in action

**[Watch the ForgeHacks demo on YouTube](https://youtu.be/YVUqSWJtwRk)** · [Jump to the audience comparison at 2:01](https://youtu.be/YVUqSWJtwRk?t=121)

A support engineer needs the build number to reproduce a sign-in failure. The verification code is private. Both have six digits.

| Before | After |
| :---: | :---: |
| <img src="Examples/Example.png" alt="Fictional sign-in report showing a verification code and a build number" width="420" /> | <img src="Examples/Protected.png" alt="The code, account, phone, folder and reporter are covered. Build 563108 and the support email remain visible." width="420" /> |

This fictional example shows the original dark masks. The current version matches each mask to its surroundings.

| Screenshot | What to hide | What to keep |
| --- | --- | --- |
| Delivery chat | Recipient, phone, both lines of the address and the one-time code | Delivery instructions |
| Browser bug report | `Authorization` and `Cookie` values | The `200 OK` status |
| Wire receipt | Names, routing numbers and account numbers | Amount and payment status |

## Quick start

Build on **macOS 14 or later** with Swift and the Xcode Command Line Tools. The app supports English and Simplified Chinese. You can scan, edit and export without an account or a separate model download.

```bash
git clone https://github.com/Censrrr/Censr.git
cd Censr
./build.sh ./Censr.app
open ./Censr.app
```

The build script signs the app locally. To try a fresh scan, press **⌘O** and open [Examples/Example.png](Examples/Example.png). The built-in examples use preset regions.

1. **Capture or import.** Press **⇧⌘2** to select a screen region. macOS may request Screen Recording permission. You can also drop a screenshot into the window or paste one with **⌘V** without granting capture access.
2. **Review.** Toggle individual regions or categories in the inspector. Hover over a finding to see the reason. For anything missed, select the dashed rectangle and drag over it. **⌘Z** undoes an edit.
3. **Check and share.** Choose **Check Output** to rescan the masked image for high- and medium-risk findings. Inspect the edges of each mask, then press **⌘C** to copy or **⌘S** to save a flattened PNG.

Censr warns before export if a high-risk field remains visible or an AI review is still underway. It edits one image at a time. Save your work before opening another image.

## Local AI review

Should a ticket number stay visible? It can help support find your case, but it may expose an internal reference in a public post.

For an optional second look, install and start [Ollama](https://ollama.com/) on your Mac, then download the model used in the demo.

```bash
ollama pull qwen3.5:4b
```

1. Choose **File → Open AI Example**. This fictional report has nine preset regions. The home address has no preset box.
2. Open **Scene analysis**, select **Public** and **Qwen3.5 4B**, then choose **Analyze preview**. Look for a new violet outline around the address.
3. Reopen the example and repeat with **Tech support**. Compare the suggestions before applying them.

| Audience | Suggestions in our recorded demo | Ticket ID after applying suggestions |
| --- | --- | --- |
| Public | Hide the address, nickname and internal ticket ID | Hidden |
| Tech support | Hide the address and nickname | Visible |

The model classifies visible fields and can propose new regions. Censr uses the selected audience to decide which fields to recommend hiding. Results can vary. You can adjust a box, reject a suggestion or draw your own.

## How it works

1. **Find likely risks.** Apple Vision reads text and checks for faces and QR codes. Censr uses nearby labels and layout to follow a wrapped address, locate a code below an SMS prompt, or flag a name beside an avatar. If text recognition fails, Censr can use a locally installed Tesseract with the bundled [English and Simplified Chinese language data](tessdata/README.md).
2. **Choose defaults.** Risk scores determine which boxes start selected. They do not estimate the probability of a leak. Adjust the thresholds or choose a rule for a category such as URLs or nicknames. Manual choices take priority.
3. **Review locally if requested.** Censr sends the preview with the current masks applied, plus region categories and coordinates, to Ollama at `127.0.0.1:11434`. The model can see everything still visible in the preview. It can classify up to 80 eligible regions and propose up to six new ones per request.
4. **Render the export.** Censr samples pixels just outside each selected box to choose a background color. It fills the entire rectangle, including the corners, before drawing the rounded inset. The exported PNG contains the rendered pixels with no editable mask layers.

**Before sharing**, check the whole image. Small text, initials, watermarks and wrapped lines can escape both scans. The original file and earlier clipboard copies may still exist. Censr tries to remove temporary screen captures after reading them, but an unexpected exit can leave a file behind.

## Building Censr at ForgeHacks

We used DevSwarm to work on text recognition, chat layouts and local AI review in parallel. Adaption helped us refine how we handled public posts and support requests. We configured Prelint to review pull requests for privacy issues. These tools supported development. Censr performs screenshot analysis on your Mac.

## Tests

Run the local checks from the repository root. OCR tests need working Apple Vision text recognition or a local Tesseract installation.

```bash
./test.sh
```

With Ollama running and the model installed, use the synthetic examples to check field classification, audience decisions and discovery of an unmarked address.

```bash
./evaluate.sh qwen3.5:4b
./evaluate.sh qwen3.5:4b --extra
./evaluate.sh qwen3.5:4b --discover
```

These checks cover specific examples. They do not measure accuracy on arbitrary screenshots.

## Project structure

| Area | Files |
| --- | --- |
| Launch, capture and menus | [main.swift](main.swift) · [Host.swift](Host.swift) |
| Editor, preferences and review state | [Views.swift](Views.swift) · [Model.swift](Model.swift) |
| Detection, chat layouts and mask rendering | [Engine.swift](Engine.swift) · [ChatDetection.swift](ChatDetection.swift) |
| Local model and audience rules | [LocalVision.swift](LocalVision.swift) |
| Fictional examples and tests | [Sample.swift](Sample.swift) · [Examples](Examples/) · [Tests](Tests/) |
| Interface languages | [Localization.swift](Localization.swift) · [English](en.lproj/) · [Simplified Chinese](zh-Hans.lproj/) |

## Roadmap

- **Batch redaction.** Review multiple screenshots or receipts in one queue, with a final check for each image.
- **Custom audiences.** Save your own sharing preferences beyond Public and Tech support.
- **Difficult images.** Improve detection on low-resolution forms, diagonal watermarks and handwriting.
- **More local model options.** Support additional ways to run vision models on your Mac.
- **Easier installation.** Make Censr available without building it from source.

[Version history](CHANGELOG.md) · Built for **ForgeHacks Winter 2026** · **AI + Cybersecurity**
