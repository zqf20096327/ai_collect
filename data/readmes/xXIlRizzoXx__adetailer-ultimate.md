# ADetailer Ultimate

<div align="center">
  <img src="docs/img/cover-plus11.jpg" alt="What's new in plus.11, the stable release v26.2.0+plus.11 compared with v26.2.0+plus.10: a reliability update, with fixes only and no new option. On Forge Neo, &quot;Run ADetailer on an image&quot; reads the presets of version 2.34 again, the reference pictures of Flux.2 Klein and the other edit models are kept, and regions at any size are detailed; on AUTOMATIC1111, Interrupt finishes the image with its detailing, Token merging and Tiling stay on for every image, and &quot;None&quot; uses the VAE inside the checkpoint; plus fixes for detectors, class filters, prompts, X/Y/Z plots, presets, image parameters and privacy. Presets and settings are kept" width="100%" />

  <br /><br />

  <img src="docs/img/cover.jpg" alt="ADetailer Ultimate: finds faces, hands and other parts in your pictures and redraws them with more detail, for AUTOMATIC1111, Forge, Forge Neo and reForge" width="100%" />

  <br /><br />

  [![Stable release](https://img.shields.io/github/v/release/xXIlRizzoXx/adetailer-ultimate?label=stable)](https://github.com/xXIlRizzoXx/adetailer-ultimate/releases/latest) [![Beta pre-release](https://img.shields.io/github/v/release/xXIlRizzoXx/adetailer-ultimate?include_prereleases&sort=date&label=beta)](https://github.com/xXIlRizzoXx/adetailer-ultimate/releases) [![WebUI: AUTOMATIC1111, Forge, Forge Neo, reForge](https://img.shields.io/badge/WebUI-AUTOMATIC1111%20%7C%20Forge%20%7C%20Forge%20Neo%20%7C%20reForge-blue)](#compatibility) [![License](https://img.shields.io/github/license/xXIlRizzoXx/adetailer-ultimate)](LICENSE.md)

</div>

> **Unofficial fork of [Bing-su/adetailer](https://github.com/Bing-su/adetailer), the extension that finds faces, hands and other parts in your pictures and redraws them with more detail. Everything ADetailer does, plus class filters, presets, remembered settings and more.**
>
> For AUTOMATIC1111, Forge, Forge Neo and reForge (tested live on AUTOMATIC1111 and Forge Neo). Stable [v26.2.0+plus.11.1](https://github.com/xXIlRizzoXx/adetailer-ultimate/releases/tag/v26.2.0%2Bplus.11.1) ([what is new](#fixed-in-plus111)) · No beta in testing right now ([switch to the beta and back](#switch-to-the-beta-and-back)).
>
> This project is **not affiliated with or endorsed by Bing-su**, the author of the original ADetailer. For the official ADetailer, go to [Bing-su/adetailer](https://github.com/Bing-su/adetailer). All credit for the original ADetailer goes to Bing-su: this fork extends that work, it does not replace it. Licensed under AGPL-3.0, the same license as the original ([LICENSE.md](LICENSE.md)), with the original author's credits kept. Who made what: [Credits](#credits).

**New here?** [Install](#install), then the three-step [Quick start](#quick-start). **Already using the original ADetailer?** Read [Coming from the original ADetailer?](#coming-from-the-original-adetailer) first.

🟢 **plus.11.1 is out** as the stable release v26.2.0+plus.11.1: more fixes for plus.11, and no new option. The faces in a painted area are found and detailed in more cases of img2img inpainting, `AND`, `BREAK` and `[CLASS=…]` prompts keep their weights, a tab whose checkpoint does not load no longer costs the picture, and the ✨ button uses the preset you have just loaded: see [Fixed in plus.11.1](#fixed-in-plus111). plus.11, a reliability update, had only fixes too. "Run ADetailer on an image" reads the presets of Forge Neo 2.34, which plus.10 did not find, so Z-Image Turbo, Flux.2 Klein and the other few-step models are no longer burnt. With Flux.2 Klein and the other edit models on Forge Neo, your photo and the ImageStitch pictures stay the reference after a detailer pass, and a region at a size that is not a multiple of 16 is detailed instead of being left as it was. On AUTOMATIC1111, the first click on Interrupt lets the current image finish with its detailing, "Token merging ratio" and Tiling stay on for every image of Batch count, and "None" in "ADetailer VAE" uses the VAE inside the checkpoint. More fixes are in the detectors, the class filter, the prompts, the X/Y/Z axes, the presets and the image parameters, and the error panel no longer shows the passwords given at launch. Presets and remembered settings are kept. The previous stable release, plus.10, is in [What is new in plus.10](docs/WHATS-NEW-OLDER.md#what-is-new-in-plus10). → [What is new in plus.11](#what-is-new-in-plus11)

## ✨ What it does

<img src="docs/img/01-panel.jpg" alt="One panel: every detailer pass in its own tab, with a counter of the enabled tabs and settings remembered between restarts" width="100%" />

<img src="docs/img/02-classes.jpg" alt="Class filter: detail only the classes you pick, or all but some, and one pass per class in your order" width="100%" />

<img src="docs/img/03-presets.jpg" alt="Presets and tabs: named presets, copy and paste between tabs, reset one tab or every tab" width="100%" />

<img src="docs/img/04-prompts.jpg" alt="Prompts: a prompt for each class with [CLASS] blocks, Auto class-guard and LoRA controls" width="100%" />

<img src="docs/img/05-detection.jpg" alt="Detection: detection resolution per tab and inpaint only the detections you choose by number" width="100%" />

<img src="docs/img/06-combine.jpg" alt="Combine all tabs: the Detection preview runs the detectors of every tab at once, one colour per tab" width="100%" />

<img src="docs/img/10-click-preview.jpg" alt="Plus.9, Detection preview: click the numbered boxes to choose which detections to inpaint" width="100%" />

<img src="docs/img/07-run-on-image.jpg" alt="Run ADetailer on an image: detail a finished picture or a whole folder without generating it again" width="100%" />

<img src="docs/img/08-inpainting.jpg" alt="Inpainting: dynamic denoise per tab, inpaint size scaled to the box, separate checkpoint, VAE and (on Forge) text encoder" width="100%" />

<img src="docs/img/09-settings.jpg" alt="Settings: manual mode, verbose diagnostic log and a reset of the ADetailer settings" width="100%" />

<img src="docs/img/11-xyz.jpg" alt="Plus.9, X/Y/Z plot: every tab gets its own axes, and an Enable axis compares pictures with and without ADetailer" width="100%" />

<img src="docs/img/12-prompt-token.jpg" alt="Plus.9, prompts: [PROMPT=eyes] brings only the parts of the main prompt that name eyes into the detailer prompt" width="100%" />

<img src="docs/img/13-iris.jpg" alt="Plus.9, face parts detector: an iris class with one mask per eye, cut to the eye opening" width="100%" />

<img src="docs/img/14-show-labels.jpg" alt="Plus.9, Detection preview: untick Show labels to see only the boxes and masks, without names and scores" width="100%" />

<img src="docs/img/15-gallery-previews.jpg" alt="Plus.9, results gallery: the picture with the detection boxes of every pass after your results, not saved to disk" width="100%" />

<img src="docs/img/16-settings-beta2.jpg" alt="Plus.9, Settings: four new options, all off by default: gallery previews, hiding the boxes from the live preview, more sort orders and a max inpaint size" width="100%" />

<sub>Screenshots taken on AUTOMATIC1111 1.10. "Exclusive" marks what neither the original ADetailer nor any other fork we know of offers.</sub>

## Contents

1. [Main features](#-main-features)
2. [More features](#more-features)
3. [Requested by users](#-requested-by-users)
4. [What is new in plus.11](#what-is-new-in-plus11): [fixed in plus.11.1](#fixed-in-plus111), [fixed in plus.11](#fixed-in-plus11), [known issues](#known-issues)
5. [What is new in plus.10](docs/WHATS-NEW-OLDER.md#what-is-new-in-plus10): [new in beta 3](docs/WHATS-NEW-OLDER.md#new-in-plus10-beta-3), [new in beta 2](docs/WHATS-NEW-OLDER.md#new-in-plus10-beta-2), [new in beta 1](docs/WHATS-NEW-OLDER.md#new-in-plus10-beta-1), [notes on beta 2](docs/WHATS-NEW-OLDER.md#notes-on-plus10-beta-2) and [beta 1](docs/WHATS-NEW-OLDER.md#notes-on-plus10-beta-1), [known issue of plus.10](docs/WHATS-NEW-OLDER.md#known-issue-of-plus10)
6. [What is new in plus.9](docs/WHATS-NEW-OLDER.md#what-is-new-in-plus9): [new in beta 3](docs/WHATS-NEW-OLDER.md#new-in-plus9-beta-3), [new in beta 2](docs/WHATS-NEW-OLDER.md#new-in-plus9-beta-2), [new in beta 1](docs/WHATS-NEW-OLDER.md#new-in-plus9-beta-1), [notes on beta 3](docs/WHATS-NEW-OLDER.md#notes-on-plus9-beta-3), [beta 2](docs/WHATS-NEW-OLDER.md#notes-on-plus9-beta-2) and [beta 1](docs/WHATS-NEW-OLDER.md#notes-on-plus9-beta-1), [known issues of plus.9](docs/WHATS-NEW-OLDER.md#known-issues-of-plus9)
7. [What is new in plus.8](docs/WHATS-NEW-OLDER.md#what-is-new-in-plus8): [new and fixed](docs/WHATS-NEW-OLDER.md#new-and-fixed), [fixed in beta 1](docs/WHATS-NEW-OLDER.md#fixed-in-beta-1), [known issues of plus.8](docs/WHATS-NEW-OLDER.md#known-issues-of-plus8)
8. [Install](#install): [coming from the original ADetailer?](#coming-from-the-original-adetailer), [update](#update), [switch to the beta and back](#switch-to-the-beta-and-back)
9. [Quick start](#quick-start)
10. [Using each feature](#using-each-feature)
11. [Settings](#settings)
12. [Upstream options](#upstream-options)
13. [Models](#models)
14. [Problems and fixes](#problems-and-fixes)
15. [FAQ](#faq)
16. [Compatibility](#compatibility)
17. [Roadmap](#roadmap)
18. [For developers](#for-developers)
19. [License](#license), [Credits](#credits) and [See also](#see-also)

## ⭐ Main features

🟢 available in the stable release · 🟡 in testing in a beta (none right now). What the latest release changed is in [What is new in plus.11](#what-is-new-in-plus11), what plus.10 changed in [What is new in plus.10](docs/WHATS-NEW-OLDER.md#what-is-new-in-plus10), what plus.9 changed in [What is new in plus.9](docs/WHATS-NEW-OLDER.md#what-is-new-in-plus9), and what plus.8 changed in [What is new in plus.8](docs/WHATS-NEW-OLDER.md#what-is-new-in-plus8).

1. 🟢 **Class filter** — detail only the classes you pick from a multi-class detector, for example only face and hand, or all but some with "Exclude selected (NOT)". [How to use it](#class-filter)
2. 🟢 **Run ADetailer on a finished image or a whole folder** — detail pictures you already have with the tab's own settings, without generating them again; originals are never overwritten. [How to use it](#run-adetailer-on-an-image)
3. 🟢 **Detection preview, then pick which detections to inpaint** — see numbered boxes of what the detector finds, without generating anything, then type the numbers you want, such as `1,3`. From plus.8 it also names the class next to each number. From plus.9, you can also click the boxes instead of typing. [How to use it](#detection-preview)
4. 🟢 **Named presets** — save a tab's whole setup under a name, load it in any tab, and export or import the whole library. From plus.8 it also says what a preset from another WebUI needs that this one does not have. [How to use it](#preset-library)
5. 🟢 **Your tabs come back as you last generated with them** — each tab's settings return at the next WebUI start. From plus.8 it also reopens the sections you left open. [How to use it](#remember-last-used-settings)
6. 🟢 **Copy, paste and reset tabs** — copy a tab's setup into any other tab of the same panel, or put one tab or every tab back to its defaults. [How to use it](#copy-settings-between-tabs)
7. 🟢 **A prompt per class** — `[CLASS=hand] five fingers [/CLASS]` in the tab prompt gives the hands their own text, and `[CLASS=hand] [SKIP] [/CLASS]` skips only the hands. [How to use it](#inline-class-blocks-and-skip)
8. 🟢 **Face parts detector** — `mediapipe_face_features` finds eyes, mouth, nose, eyebrows and face separately, so you can detail only the eyes or only the mouth. [How to use it](#face-parts-detector-mediapipe_face_features)
9. 🟢 **Separate checkpoint, VAE and text encoder for the detailer pass** — on Forge and Forge Neo the detailer can also use its own text encoder and VAE, so it can run a checkpoint from another model family than your base model. From plus.8 they are always switched back after the pass. [How to use it](#separate-checkpoint-vae-text-encoder-and-clip-skip)
10. 🟢 **Runs on Forge Neo**, where the original ADetailer stops with errors, and installs on AUTOMATIC1111 without breaking it. Tested live on AUTOMATIC1111 1.10 and Forge Neo; classic Forge and reForge are checked in the code. [How to install](#install)

### Original vs Ultimate

| What you want to do | Original ADetailer | ADetailer Ultimate |
| --- | --- | --- |
| Detail only some classes, for example only the hands of a face-and-hand detector | Every class the detector finds is detailed; only YOLO-World detectors let you type what to look for | Pick the classes in a list, or all but some with "Exclude selected (NOT)" |
| Detail a picture you already have | Send it to img2img and tick "Skip img2img" | "Run ADetailer on an image" in any tab, in txt2img too, or a whole folder in one click |
| Save a setup and use it again | No presets; PNG Info brings back the settings of an image made with ADetailer | Named presets for every tab, with import and export as a file |
| Find your settings after a restart | Every tab starts from its defaults (the WebUI's Settings → Defaults can change them) | Every tab comes back as you last generated with it |
| Use it on Forge Neo | Stops with errors; Forge Neo recommends the separate ADetailer-Neo port instead | Runs there, and is tested live on it |

Everything else the original ADetailer does is still here, some of it with the fixes listed below; its options are listed in [Upstream options](#upstream-options). Moving over from the original? See [Coming from the original ADetailer?](#coming-from-the-original-adetailer).

## More features

Everything else this fork adds, grouped by area, in a short entry each. Smaller fixes are in [CHANGELOG.md](CHANGELOG.md).

🟢 available in the stable release · 🟡 in testing in a beta (none right now)

Some 🟢 entries came with plus.11 and are not in v26.2.0+plus.10, came with plus.10 and are not in v26.2.0+plus.9, came with plus.9 and are not in v26.2.0+plus.8, or came with plus.8 and are not in v26.3.0+plus.7.4: [What is new in plus.11](#what-is-new-in-plus11), [What is new in plus.10](docs/WHATS-NEW-OLDER.md#what-is-new-in-plus10), [What is new in plus.9](docs/WHATS-NEW-OLDER.md#what-is-new-in-plus9) and [What is new in plus.8](docs/WHATS-NEW-OLDER.md#what-is-new-in-plus8) list them.

### Detection and classes

- 🟢 **Detection resolution** — the "Detection resolution (0 = default)" slider in each tab runs a YOLO detector at a higher resolution than the one it was trained at (for example 1024 for the built-in detectors, which use 640), so it finds small or distant faces and hands. It uses more VRAM and time. 0 keeps each detector's own size. MediaPipe detectors ignore it, and the "Combine all tabs" preview stays at each detector's own size.
- 🟢 **Process classes sequentially** — runs a separate detailing pass for each selected class, in the order you clicked them, each on the result of the previous one. It needs two or more selected classes and does not run in "Exclude selected (NOT)" mode. MediaPipe detectors other than `mediapipe_face_features` ignore it. With the "Merge and Invert" mask mode, plus.8 runs one pass for all the selected classes instead, so a class is no longer repainted with another class's prompt.
- 🟢 **Detection numbers typed your way** — "Inpaint only these detections" reads `1,3,5` and `1-3`, and also `#2`, numbers separated by spaces, and the commas and dashes a Chinese or Japanese keyboard types (`1，3`, `1、3`, `1～3`). Leave it blank for all. It is not used while "Process classes sequentially" runs its passes.
- 🟢 **Class picks apply at once** — the classes you pick are used even if you press Generate straight away or another job is still running.
- 🟢 **Class names in any case** — a class name such as "Face" from a preset, pasted parameters or an API request matches the detector's "face", in the class filter and in per-class prompt lines.
- 🟢 **Your own class names** — a `<model>.names.json` file next to a detector gives it class names or replaces them. Files saved by Windows PowerShell or with Notepad's "Unicode" option are read too, and unrelated metadata files next to your models are ignored.
- 🟢 **YOLO-World works with class blocks** — regions found by a YOLO-World detector carry the class names typed in its CLASSES field, so `[CLASS=person]` blocks apply to them. "Exclude selected (NOT)", which has no effect with YOLO-World, is hidden for it.
- 🟢 **Accurate masks at the edges** — a mask moved with the "Mask x(→) offset" or "Mask y(↑) offset" slider stops at the image border instead of wrapping round to the other side, and segmentation masks line up on non-square images.
- 🟢 **Class numbers kept** — when PNG Info, Send to, Paste settings or loading a preset brings a class filter written as class numbers (such as `1`, as an API request may send it) and also changes the detector, the class filter keeps the number instead of going empty and detailing every class.
- 🟢 **More ways to type detection numbers** — "Inpaint only these detections" also reads the Japanese long-vowel mark and middle dot (`1ー3`, `1・3`) and a doubled dash (`1——3`, `1--3`).
- 🟢 **Better boxes for faces cut by the edge** — with `mediapipe_face_short` or `mediapipe_face_full`, a face cut off by the left or top edge gets a box that fits the visible face.
- 🟢 **Odd digits in a class filter** — a class written with a character such as `²` or `①` (from the API, a preset or pasted parameters) is ignored and named in the console, like any name the detector does not have, instead of stopping ADetailer for the image.
- 🟢 **Click the boxes to choose detections** — after a single-tab Detection preview, a click on a numbered box adds its number to "Inpaint only these detections" and a second click takes it out; the chosen boxes are marked in green, also when you type the numbers. See [Detection preview](#detection-preview).
- 🟢 **Iris class** — `mediapipe_face_features` has an `iris` class, used only when you pick it: one mask per eye over the whole iris, cut to the opening of the eye, to change the eye colour without redrawing the eyelids. See [Face parts detector](#face-parts-detector-mediapipe_face_features).
- 🟢 **Refresh the detector menu** — the 🔄 next to the "ADetailer detector" menu reads the detector folders again, so a detector you add or remove while the WebUI runs shows up in, or leaves, the menu without a restart: [Add your own detectors](#add-your-own-detectors).
- 🟢 **Detectors with the same file name all listed** — two detectors with the same file name in different folders, as Civitai often saves them, are both in the "ADetailer detector" menu: the first keeps its plain name and the other is listed as "name.pt (folder)", and the console names both files by model folder and path inside it, not by the full path (it adds parent folders only when two model folders end with the same name). The folders are read in a fixed order, so the same file keeps the plain name on every start and every WebUI. See [Notes on plus.10 beta 1](docs/WHATS-NEW-OLDER.md#notes-on-plus10-beta-1) for a change on Forge Neo.
- 🟢 **YOLOE detectors like YOLO-World** — a YOLOE detector with text prompts (a file name with `yoloe`, such as `yoloe-11s-seg.pt`) shows the text field of YOLO-World: type what to find, separated by commas. The prompt-free ones (`-pf`) keep their own class list. The first detection with typed classes downloads a text model of about 600 MB. See [YOLO-World detectors](#yolo-world-detectors).
- 🟢 **Models that are not detectors explained** — an OBB, classification or semantic segmentation model picked as the detector finds nothing to inpaint, and the console, the Detection preview and "Run ADetailer on an image" say why in one line, instead of an error with a traceback. Pose models still work. See [Add your own detectors](#add-your-own-detectors).
- 🟢 **Missing `clip` package named** — when a YOLO-World or YOLOE detector cannot take the typed classes because the Ultralytics library could not install its `clip` package, the tab inpaints nothing and the console gives the pip command that installs it, instead of an error that stops ADetailer for the image. See [YOLO-World detectors](#yolo-world-detectors).

### Prompts

- 🟢 **LoRA control for the detailer pass** — "Use LoRAs from main prompt" brings the main prompt's LoRAs into the detailer prompt. "Strip LoRAs from the detailer prompt" removes them all, so a style LoRA does not bleed onto faces and hands.
- 🟢 **Prompt append fields** — two one-line fields add a few words to the end of the detailer prompt and negative prompt, so you don't have to copy the whole main prompt.
- 🟢 **Auto class-guard** — adds each region's own class to its prompt and the detector's other classes to its negative prompt, so a detected face is not redrawn as a hand, for example. Off by default; the "Class-guard emphasis" slider sets how strongly the class name is weighted. It works with detectors that have class names (`mediapipe_face_features` and the YOLO models, but not YOLO-World nor, from plus.10, YOLOE detectors with text prompts). In sequential mode a per-class prompt line takes its place.
- 🟢 **Append LoRA triggers from name** — for a LoRA whose name holds a trigger phrase in round brackets (a file named `my_style (cool style)`, used as `<lora:my_style (cool style):1>` in the main prompt), the phrase is added to the detailer prompt. It needs "Use LoRAs from main prompt" turned on.
- 🟢 **No doubled LoRAs** — "Use LoRAs from main prompt" leaves out a LoRA that the tab prompt already names, so the tab's own weight is used.
- 🟢 **Styles applied once** — with Styles selected and a blank or `[PROMPT]` ADetailer prompt, the detailer pass gets the styles once instead of twice, also when the main prompt holds comments (in plus.9, not yet when another extension, such as Dynamic Prompts with wildcards, rewrites the main prompts; from plus.10 also then, except in three rare cases, fixed in plus.11.1: see [Notes on plus.10 beta 2](docs/WHATS-NEW-OLDER.md#notes-on-plus10-beta-2)). From the stable release of plus.9, this also holds for a Style that adds its text on the line of a comment or that holds a comment itself. With "Use LoRAs from main prompt" on, a LoRA that a selected Style adds is used once too, and with "Strip LoRAs from the detailer prompt" on, the styles' LoRAs are removed.
- 🟢 **Only some parts of the main prompt** — `[PROMPT=eyes,hair]` in a tab's prompt puts only the parts of this image's main prompt that name one of these words, so the eye colour a wildcard picked reaches the detailer pass without the rest of the main prompt; `[PROMPT=-beach]` puts everything except the parts that name it. See [Upstream options](#upstream-options).
- 🟢 **Spaces count as blank** — an ADetailer prompt that holds only spaces or line breaks now uses the main prompt instead of an empty one.
- 🟢 **Comments left out of the ADetailer prompts** — comments typed in a tab's prompt, negative prompt and append boxes (`#`, and on Forge Neo also `//` and `/* */`) are removed before the detailer pass, as the WebUI removes them from the main prompt, also with "Apply only selected scripts to ADetailer" on. A box that holds only a comment counts as blank. On Forge this works from the stable release of plus.9: in its three betas a comment there also removed what ADetailer adds after it on the same line, and a box with only a comment gave an empty prompt. From the stable release of plus.9, on AUTOMATIC1111 and Forge Neo, a comment written in a selected Style stays out of the detailer pass too. Unlike the main prompt's, the comments of the boxes stay in the image parameters ("ADetailer prompt" and the others), so that pasting brings the boxes back as you typed them: take private notes out before you share a picture. In plus.8 they reach the model, except on Forge: see [Known issues of plus.8](docs/WHATS-NEW-OLDER.md#known-issues-of-plus8).
- 🟢 **Per-class prompts with class numbers** — in sequential mode, a class filter given as numbers (for example from an API request) uses the per-class prompt lines written with the class names, and the Auto class-guard stays on when none of the selected class names exists in the detector. A line written for a class number, such as `0: …`, takes the place of the Auto class-guard in its pass, as a line written with the class name does.
- 🟢 **Wildcards keep the main prompt's value** — a `__name__` wildcard (Dynamic Prompts or the "wildcards" extension) in a tab's prompt, negative prompt or "Prompt append" boxes that the main prompt also holds takes the value drawn there for each image, instead of a new draw, so `close-up, __eyecolor__ eyes` gives the same eye colour as the main prompt. A wildcard that is not in the main prompt is drawn as before. Always on, no option. See [Can the ADetailer prompt keep what a wildcard picked in the main prompt?](#can-the-adetailer-prompt-keep-what-a-wildcard-picked-in-the-main-prompt).
- 🟢 **Dynamic Prompts only where a region uses it** — the Dynamic Prompts script no longer runs on a region whose final prompt holds no wildcard or variant, so its "Magic prompt", "I'm feeling lucky" and "Attention grabber" no longer rewrite that region's prompt. A region whose prompt holds a wildcard or a variant runs it, as before; a wildcard that took its value from the main prompt does not count. This changes the default behaviour and has no option. See [Changed in plus.10 beta 1](docs/WHATS-NEW-OLDER.md#changed-in-plus10-beta-1).
- 🟢 **Repeated LoRA note** — when the final prompt of a detailer pass names the same LoRA twice, for example with `[PROMPT]` plus a LoRA that the main prompt already has, or with one more in the append text or in a selected Style, the console says so once per generation, tab and LoRA. The prompt is not changed. See [LoRAs in the detailer prompt](#loras-in-the-detailer-prompt).
- 🟢 **A guide for several subjects, one LoRA each** — the closed box "Guide: several subjects, one LoRA each" above the tabs gives each person in a picture their own LoRA without typing `[SEP]`: pick what to redraw (the whole person inside their outline, the face, or both on two tabs), a LoRA, a weight and a few words for up to four people, and press "✨ Fill the tabs". It fills the tab with the detector, the prompt, the settings that keep the parts in order and a denoising strength of 0.6, and its status says what to check. The subjects are the biggest people in the picture, counted from left to right. Tested live in part on AUTOMATIC1111 and Forge Neo. See [Several subjects, one LoRA each (guide)](#several-subjects-one-lora-each-guide).

### Inpainting

- 🟢 **Apply only on hires.fix** — runs the tab only when hires.fix is on, on the upscaled image; with hires.fix off the tab is skipped (txt2img only).
- 🟢 **Scale inpaint to bbox** — sets each region's inpaint size from the size of its detection box (box size × a factor, 1.5 by default), so the size follows the region. At that factor a small region is redrawn smaller than it is in the picture: see [Scale inpaint to bbox](#scale-inpaint-to-bbox). Only with "Inpaint only masked" on; "Use separate width/height" overrides it.
- 🟢 **Dynamic denoise by area, per tab** — smaller regions get a higher denoising strength. 0 uses the value in Settings → ADetailer, which is off unless you set it there.
- 🟢 **Use bbox as mask** — segmentation models inpaint the whole detection box instead of the tight outline, which gives the region more room to blend in.
- 🟢 **Separate VAE on Forge and Forge Neo** — "Use separate VAE" changes the VAE there too, where it had no effect in the original, and "Automatic" uses the detailer checkpoint's own VAE. In plus.7.4 and beta 1, on Forge Neo, pick a module once in the VAE / Text Encoder selector at the top of the page first, or the detailer pass fails.
- 🟢 **Distilled CFG Scale / Shift kept** — the detailer pass uses your value instead of always 3.5, so Flux guidance, or the shift of models like Z-Image, matches the rest of the image (Forge and Forge Neo only). When a separate checkpoint is picked it keeps 3.5, because a checkpoint of another model family reads this value differently.
- 🟢 **Image size kept when the whole picture is inpainted** — with "Inpaint only masked" off, a hires.fix image is no longer shrunk back to its first-pass size, and with Skip img2img the image keeps its own size (rounded down to a multiple of 8) instead of taking the size of the width and height sliders.
- 🟢 **Skip img2img uses your real settings** — "Use same sampler" uses your sampler, and the saved image records your real steps, sampler and size instead of placeholder values (img2img only).
- 🟢 **Merge and Invert safeguard** — with the "Merge and Invert" mask mode, when the detections cover the whole picture there is nothing left to inpaint, so the pass is skipped instead of repainting the whole picture.
- 🟢 **"Inpaint only masked" always pastes back** — with the WebUI's "Overlay original for inpaint" setting (on Forge Neo: "For inpainting, overlay the resulting image back onto the original image") off, each region is still pasted back into the picture, instead of the region's crop replacing the whole picture. From plus.9, this no longer turns that setting on during the pass, so a settings save during the pass no longer stores it as on and frozen settings no longer stop ADetailer; in plus.8 these two limits remain: see [Known issues of plus.8](docs/WHATS-NEW-OLDER.md#known-issues-of-plus8).
- 🟢 **Transparent input images** — with Skip img2img, the transparent parts of an input image get the WebUI's img2img background colour instead of turning black.
- 🟢 **Separate steps and sampler always used** — with "Apply only selected scripts to ADetailer" turned off in Settings → ADetailer (it is on by default), or with `sampler` added to "Script names to apply to ADetailer", "Use separate steps" and "Use separate sampler" now apply, also through the API, instead of being replaced by the main ones.
- 🟢 **Masks drawn on a transparent layer** — in img2img inpainting, a mask that holds the painted area in its transparency (from the Inpaint upload tab, an inpaint Batch mask folder or the API) is read as the WebUI reads it, also with Soft inpainting on, so ADetailer no longer switches itself off or details faces outside the painted area.
- 🟢 **ControlNet models in any letter case** — a ControlNet model whose file name writes its type with capitals, such as `OpenPoseXL2`, gets its preprocessor like the others.
- 🟢 **Larger mask sliders** — for large pictures, "Mask x(→) offset" and "Mask y(↑) offset" go from -512 to 512, "Mask erosion (-) / dilation (+)" from -256 to 256, "Inpaint mask blur" up to 256 and "Inpaint only masked padding, pixels" up to 512. The defaults are unchanged.
- 🟢 **ControlNet models start with their preprocessor on Forge** — on Forge, Forge Neo and reForge, choosing a ControlNet model selects its default preprocessor, such as `openpose_full` or `depth_midas`, as AUTOMATIC1111 does, instead of "None". From the stable release of plus.9, so does the X/Y/Z "[ADetailer] ControlNet model 1st" axis on a tab whose ControlNet model is "None" or "Passthrough". In plus.8 it sets "None": see [Known issues of plus.8](docs/WHATS-NEW-OLDER.md#known-issues-of-plus8).
- 🟢 **Masked content** — each tab chooses what fills the region before it is redrawn, as in the WebUI's own inpaint: original (the default, as before), fill, latent noise or latent nothing. The last two redraw the region from scratch and need a denoising strength of about 0.8 or more. See [Masked content](#masked-content).
- 🟢 **Soft Inpainting keeps the main image** — in img2img inpainting with Soft inpainting on, ADetailer no longer turns the main image into a mostly black picture the size of the crop ("Only masked", also with Ultimate SD Upscale) or changes it outside the mask ("Whole picture"), and a batch of 2 or more no longer prints an error from `soft_inpainting.py` ([Bing-su/adetailer#694](https://github.com/Bing-su/adetailer/issues/694)).
- 🟢 **Detail with the hires fix checkpoint** — Settings → ADetailer → "With hires fix, detail with the hires checkpoint" (off by default): after hires fix with its own Hires checkpoint, the tabs without their own checkpoint detail the upscaled picture with that checkpoint, and on Forge and Forge Neo with the hires VAE / text encoder choices and the Hires Distilled CFG Scale (from plus.11 also the Hires CFG Scale). See [Separate checkpoint, VAE, text encoder and CLIP skip](#separate-checkpoint-vae-text-encoder-and-clip-skip).
- 🟢 **Warning for a checkpoint of another model family** — on Forge and Forge Neo, when a tab's own checkpoint is of another model family than the main model (one of them SD 1.5, SD 2 or SDXL) and its pass kept the main model's VAE or text encoder files, the console says so once per generation and tab (in a folder batch, once for the whole folder), and so does the status of a single "Run ADetailer on an image" (the summary of a folder batch does not). The warning blocks nothing.
- 🟢 **A tab whose checkpoint cannot load is skipped** — on Forge and Forge Neo, before a tab's pass ADetailer reads the header of the `.safetensors` files and skips the tab when its checkpoint cannot be loaded with the VAE file of the pass, for example an SDXL checkpoint in the tab with the VAE file of a Flux main model, instead of losing the whole generation. The other tabs run, the image is saved, and the console and the text under the results say what to set in the tab. In any doubt nothing is skipped. Tested live on Forge Neo in two cases; classic Forge and the other cases are covered by the offline tests only. See [Separate checkpoint, VAE, text encoder and CLIP skip](#separate-checkpoint-vae-text-encoder-and-clip-skip).

### Working on existing images

- 🟢 **Save result to outputs** — saves the result of "Run ADetailer on an image" to an ADetailer-Inpaint folder next to your txt2img and img2img outputs, or inside the WebUI's "Output directory for images" (on Forge Neo: "Output Directory") when you have set one.
- 🟢 **Save results in the source folder** — a folder run saves each result next to its original as a new file ending in -ad (`photo.png` → `photo-ad.png`, or `photo-ad-1.png` when that name is taken). Originals are never overwritten, and earlier results are skipped when you run the folder again.
- 🟢 **A new result on every run** — each run of "Run ADetailer on an image" picks new random seeds for all regions, so pressing it again gives a different result.
- 🟢 **Combine all tabs** — the Detection preview runs every configured tab's detector on the image at once, one colour per tab.
- 🟢 **Rotated photos and .tif files** — rotated phone photos are detected upright, and folder runs include .tif files as well as .tiff.
- 🟢 **Tools wait their turn** — the Detection preview and "Run ADetailer on an image" wait for a running generation to finish, Interrupt stops a folder run before the next file, and a new run works after you cancel one. The WebUI hides its Interrupt and Skip buttons during these runs: press Alt+Enter to stop one (see [Run ADetailer on an image](#run-adetailer-on-an-image)).
- 🟢 **Preview on the CPU when ADetailer runs there** — with `--use-cpu adetailer`, or (except on macOS) `--lowvram`, `--medvram` or `--medvram-sdxl`, the Detection preview runs YOLO detectors on the CPU, like the generation does. Of these flags, Forge Neo has only `--lowvram`. From plus.9, both also use the CPU with `--use-cpu all`, `--cpu`, `--always-cpu` and, except on macOS, Forge Neo's `--novram`: see [Compatibility and reliability](#compatibility-and-reliability).
- 🟢 **Clearer folder runs** — the status counts files skipped as earlier results, and Settings → Defaults no longer saves a folder path as a startup default (which made a single-image run detail the whole folder).
- 🟢 **Combine all tabs explains failures** — the combined preview says why a tab's detector failed.
- 🟢 **Show labels** — a checkbox next to "🔍 Run detection preview" hides the class names, scores and numbers drawn on the preview, leaving only the boxes and masks. See [Detection preview](#detection-preview).
- 🟢 **GIFs in the Detection preview** — on Forge and Forge Neo, the MediaPipe detectors now find faces in a GIF dropped into the Detection preview.
- 🟢 **Failed regions counted** — when some regions fail with a NaN error (the WebUI's "A tensor with all NaNs was produced" error, which leaves the region unchanged) and others are detailed, "Run ADetailer on an image" says how many were left unchanged, instead of only reporting the pass as complete (AUTOMATIC1111, classic Forge and reForge).
- 🟢 **Class names on the preview numbers** — the numbers of the single-tab Detection preview also name the class, such as `#1 eyes`, so they no longer hide the part names of `mediapipe_face_features`. When the preview's font cannot draw a class name, as can happen with Chinese or Japanese names on some systems, the number stays plain, and the combined preview leaves the name out of its label instead of failing. On other systems, such as Windows, the font has no Chinese or Japanese letters, so such a class name shows as empty boxes after the number; the number itself is always readable.
- 🟢 **Share of the image on the preview labels** — each label of the Detection preview ends with the share of the image its box takes, such as `#1 face 12.3%`: the value that "Mask min area ratio" and "Mask max area ratio" compare (12.3% is 0.123). See [Detection preview](#detection-preview).
- 🟢 **Transparency and colours kept** — "Run ADetailer on an image" and folder runs fill the transparent parts of a picture, such as a cut-out PNG, with the WebUI's img2img background colour instead of black. A copy saved next to its source keeps the source's colour profile, and a lossless WebP gives a lossless copy.
- 🟢 **Saved results keep their parameters** — results saved to the ADetailer-Inpaint folder record the detailer pass's settings, which PNG Info and Send to read, instead of the word "None". From plus.8 they also record the tab's ADetailer settings, and the PNG, JPEG and WebP copies a folder run saves next to their sources record the same parameters.
- 🟢 **Extra files keep their parameters** — the mask previews, step images and masks that "Run ADetailer on an image" and folder runs save record their parameters, and the console no longer prints "create_infotext failed" for each one. A `[user]` or `[denoising]` token in the WebUI's file or folder name pattern no longer prints a traceback for these files and for the results saved to `ADetailer-Inpaint`.
- 🟢 **The prompt saved in each picture** — Settings → ADetailer → "Run ADetailer on an image uses the prompt saved in the image" (off by default) gives each picture of "Run ADetailer on an image" and its folder batch the main prompt and negative prompt the WebUI saved in it, so a blank tab prompt or `[PROMPT]` uses each picture's own prompt. See [Many pictures, each with its own prompt](#many-pictures-each-with-its-own-prompt).
- 🟢 **Transparency kept on the result** — Settings → ADetailer → "Run ADetailer on an image and Skip img2img keep the transparency of the picture" (off by default): a cut-out PNG is still detailed on the img2img background colour, then the result gets the picture's transparency back, also in a folder batch, and in img2img with "Skip img2img" ticked (that part is tested live on AUTOMATIC1111 and Forge Neo, with an API request). The saved file keeps it only in a file format that has it (PNG; WebP on Forge Neo); with JPEG, or WebP on AUTOMATIC1111, the saved file has none, and the status (with Skip img2img, the text under the results) and the console say so. See [Run ADetailer on an image](#run-adetailer-on-an-image).

### Presets and tabs

- 🟢 **Complete paste from PNG Info** — PNG Info and Send to txt2img/img2img restore the ADetailer setup more completely than the original: they switch ADetailer and the tabs the image used on, switch the other tabs off (for an image made with ADetailer), and put the settings the image left at their defaults back to those defaults instead of keeping the tab's old values. Fields listed in "Disregard fields from pasted infotext" (on Forge Neo: "Ignore fields when reading infotext") are left alone. From plus.8, a tab whose detector is not installed here keeps its own detector and is switched off, instead of making Generate fail, and an old sampler name such as "DPM++ 2M SDE Karras" is split into the sampler and its scheduler. From plus.9, "Skip img2img" is restored too, for images made with plus.9 or later, and a separate sampler this WebUI does not have becomes the first sampler with a console message; in plus.8, "Skip img2img" is not restored.
- 🟢 **ControlNet preprocessor kept** — loading a preset, pasting a tab or pasting parameters keeps a ControlNet preprocessor that fits the model instead of resetting it, and a restored ControlNet model shows its preprocessor after a restart.
- 🟢 **Only the first tab starts on** — on a fresh setup, "Enable this tab" starts unticked in tabs 2 and later, so the tab counter reads 1x Tab. When you pick a detector in another tab, tick its "Enable this tab" too.
- 🟢 **Safe preset and settings files** — saves from different tabs no longer overwrite each other, and a damaged file is set aside instead of being overwritten.
- 🟢 **Older presets load cleanly** — settings an older preset doesn't include go back to their defaults instead of keeping the tab's current values ("Enable this tab" is left as it is).
- 🟢 **Full preset list after a page reload** — reloading the browser page lists every preset saved, renamed or imported since the WebUI started.
- 🟢 **Presets saved as "Unicode" load** — preset and settings files saved in UTF-16 (for example with Notepad's "Unicode" option) are read instead of being set aside as damaged.
- 🟢 **Sampler after Reset** — Reset, "Reset every tab" and loading a preset without a sampler put "ADetailer sampler" back on the first sampler, as on a fresh setup. In plus.7.4 and beta 1, if you use "Use separate sampler", pick your sampler again after a Reset.
- 🟢 **Presets saved right after a Reset load cleanly** — a preset saved just after a Reset in an earlier release shows "Use same …" in the separate checkpoint, VAE and text encoder lists, instead of empty lists, and the first sampler or, with "Use separate sampler" ticked, the sampler and scheduler that the WebUI ran it with.
- 🟢 **Presets from another WebUI** — when a preset names a detector that is not installed here, Load keeps the tab's detector and class filter and loads the rest. A separate checkpoint, VAE, text encoder, scheduler or ControlNet model that this WebUI does not have is set to "Use same …" or "None", and, with "Use separate sampler" ticked, a missing sampler becomes the first sampler. The status says what was missing, so Generate no longer fails or quietly uses something else.
- 🟢 **Damaged preset files refused cleanly** — Import reports a damaged file as not imported, instead of failing without a message or emptying the preset lists.
- 🟢 **Export downloads on AUTOMATIC1111 too** — on AUTOMATIC1111 and other WebUIs with Gradio 3, such as reForge's main branch, Export now downloads `adetailer-ultimate-presets.json`, as on Forge and Forge Neo. In plus.8 it cannot download a file there: see [Known issues of plus.8](docs/WHATS-NEW-OLDER.md#known-issues-of-plus8).
- 🟢 **Missing samplers named after a restart or a paste** — with "Use separate sampler" ticked, a sampler this WebUI does not have becomes the first sampler, after a restart and after pasting parameters, and the console says so; old names that end with a scheduler are split as Load splits them.

### Settings and output files

- 🟢 **Manual mode** — Settings → ADetailer → "Manual mode — don't auto-run ADetailer after generation" stops the automatic pass but keeps every tab setting, so you can generate drafts quickly and later detail the ones you keep with "Run ADetailer on an image".
- 🟢 **Save intermediate step images** — an option in Settings → ADetailer that saves the image after each tab's pass, and after each class pass in sequential mode (from plus.8 also with Skip img2img).
- 🟢 **Tidy output folder** — mask previews, before-images and step images go into an adetailer-steps sub-folder, so the main folder holds only final images.
- 🟢 **Extra images keep their own seed and prompt** — in a batch, the before, mask-preview and step images each record their own seed and prompt, and in sequential mode each class pass saves its own mask preview, named after the class.
- 🟢 **Reset ADetailer settings to defaults** — a button at the bottom of Settings → ADetailer resets every option on that page after you confirm. Your tabs and presets are not touched.
- 🟢 **Verbose diagnostic log** — an option in Settings → ADetailer that prints each active tab's settings, what was detected, and the time and VRAM each pass used to the console. Useful for bug reports.
- 🟢 **Manual mode changes wait for the next generation** — ticking Manual mode while an image is being made now applies from the next generation, instead of saving Skip img2img images at 128x128 or leaving other scripts such as ControlNet stopped.
- 🟢 **Verbose log complete in a log file** — when the WebUI's console output goes to a log file or another program on Windows, the Verbose diagnostic log keeps all its lines instead of losing the ones with characters the file cannot show.
- 🟢 **Quieter manual mode again** — as in plus.7.4, the console says that ADetailer was skipped only for a generation it would otherwise have detailed; beta 1 also said it with ADetailer switched off.
- 🟢 **Save inpaint masks** — an option in Settings → ADetailer that saves the black-and-white mask each region is inpainted with, as a PNG in the `adetailer-steps` sub-folder. See [Save inpaint masks](#save-inpaint-masks).
- 🟢 **Enable ADetailer at startup** — an option in Settings → ADetailer (Off, txt2img, img2img or Both) that starts the ADetailer panel already switched on in the chosen tabs, after a UI reload. See [Settings](#settings).
- 🟢 **Match the colors of each inpainted region** — an option in Settings → ADetailer (off by default) that matches the colors of each inpainted region to the picture, so a face no longer comes out with another tint. See [Settings](#settings).
- 🟢 **More sort orders** — an option in Settings → ADetailer that details the regions from right to left, from top to bottom, from small to large or by confidence, instead of the order of "Sort bounding boxes by"; it also decides which face gets which part of a `[SEP]` prompt. See [Settings](#settings).
- 🟢 **Max inpaint size** — an option in Settings → ADetailer (0, no limit, by default) that inpaints a region smaller, with the same shape, when its inpaint size would be larger, so "Scale inpaint to bbox" on a large detection does not run out of video memory. See [Scale inpaint to bbox](#scale-inpaint-to-bbox).
- 🟢 **Detection previews in the results gallery** — an option in Settings → ADetailer (off by default) that adds the picture with the detection boxes of every pass after the generated images, with the parameters of its image, without saving it to disk. See [Settings](#settings).

### Interface

- 🟢 **ADetailer Guide tab** — an optional top tab with a plain-language guide to the main options and to common problems (in English); while it is on, a "📖 Guide" link in the ADetailer header opens it. Turn it on in Settings → ADetailer → "Show the ADetailer Guide tab (top tab bar)", then reload the UI.
- 🟢 **Translated interface** — with the companion [Language Diffusion](https://github.com/xXIlRizzoXx/sd-webui-language-diffusion) extension, the fork's labels, buttons and hints can be shown in 10 languages. Use Language Diffusion 2.2.0 or later: older versions leave the options added since plus.7 in English.
- 🟢 **Active tabs counter** — a green pill next to the ADetailer title (for example "2x Tabs") shows how many tabs are enabled, even with the panel closed.
- 🟢 **Version badge** — the version label sits on the ADetailer header and also shows the installed build, so you can tell at a glance which ADetailer Ultimate you have.
- 🟢 **Tooltips on every option** — hover over an option of a tab, such as "Mask min area ratio" or "Use separate checkpoint", for about a second to see what it does. The options with a help line under them keep it.
- 🟢 **Interface polish** — tooltips on the fork's buttons, status messages that fade after a few seconds, same-size buttons and readable text on the light theme.
- 🟢 **Open sections are remembered** — the sections you leave open in each tab (Detection, Inpainting, Detection preview and the others) open again after a reload or restart. This is stored in your browser, so another browser starts with them closed ([issue #6](https://github.com/xXIlRizzoXx/adetailer-ultimate/issues/6)).
- 🟢 **Version badge fits a narrow panel** — in a narrow window the version badge no longer covers the ADetailer title and the tab counter; it shortens its text instead.
- 🟢 **Messages and counter keep up on Forge** — on Forge and Forge Neo, a repeated preset or import message shows again also after a very fast answer, and the tab counter follows Paste settings, Load and Reset.
- 🟢 **Translated values stay translated** — on Forge and Forge Neo, with Language Diffusion, the "Use same …" values of a tab's dropdowns stay translated after you change them.
- 🟢 **Guide corrections** — the Guide tab and the "Detection resolution" help text say what 0 means (each detector's own size), what Merge does, where the preview tools are and that tabs 2 and later need "Enable this tab".
- 🟢 **Detection boxes out of the live preview** — an option in Settings → ADetailer (off by default) keeps the picture with the detection boxes out of the WebUI's live preview and the progress API. See [Settings](#settings).
- 🟢 **More answers in the Guide tab** — the order of ADetailer and a face-swap extension, why the detail pass runs fewer steps, model file safety, a switch for "Save images before ADetailer" at the top of the page, and how to leave small or background faces alone. They are in [Problems and fixes](#problems-and-fixes) and the [FAQ](#faq) too.
- 🟢 **Coloured sections** — each section of a tab has a coloured bar and an emoji before its title: blue for the settings (Inpaint prompts, Detection, Mask Preprocessing, Inpainting), amber for the tools (Detection preview, Run ADetailer on an image), grey for the preset library file. The detector and ControlNet controls sit under their own small labels, "Detector" and "ControlNet". Nothing moved and the titles are unchanged, so translations and saved settings keep working. See [Interface details](#interface-details).

### Compatibility and reliability

- 🟢 **MediaPipe detectors on newer builds** — the MediaPipe face detectors find faces on the MediaPipe 0.10.x builds that no longer have its old interface, such as the Python 3.13 builds Forge Neo uses, where they used to find nothing. Their two small model files download by themselves the first time (this needs an internet connection).
- 🟢 **MediaPipe with non-English folder names** — on Windows, the MediaPipe detectors work when the WebUI's folder path has an accented, Cyrillic, Chinese, Japanese or Korean character, for example in your user name.
- 🟢 **MediaPipe safety cap** — installs stay on the tested MediaPipe 0.10.x line, so a fresh install cannot pull MediaPipe 1.0.1, which crashes the whole WebUI on macOS.
- 🟢 **Interrupt and Skip behave predictably** — Interrupt or Skip during a tab's pass throws that whole pass away (the regions it already finished too) instead of keeping a half-finished region. Skip stops ADetailer for the rest of the current batch. When AUTOMATIC1111 answers the first click on Interrupt with "Generation will stop after finishing this image", that image is finished with its detailing from plus.11; with a single image without hires fix it does not ask during the main image, and stops at once: see [Process classes sequentially](#process-classes-sequentially).
- 🟢 **A failed tab no longer breaks the batch** — when a tab stops with an error (for example a missing detector or out of memory), other scripts such as ControlNet on Forge Neo keep working for the rest of the batch.
- 🟢 **Your changes during a pass are kept** — if you change a setting while ADetailer is working, such as the checkpoint, it is no longer undone when the pass ends, unless the tab uses its own value for that same setting (for example a separate checkpoint). From plus.8 this holds for Clip skip and the VAE also when they have never been saved with Settings → Apply settings (in beta 1 only once they had been saved); plus.7.4 undoes every setting changed during a pass.
- 🟢 **Correct image data in X/Y/Z grids and img2img Batch** — the "[ADetailer] Prompt S/R" axes no longer print an error for every cell, each cell's images save only that cell's settings, and one empty mask no longer switches ADetailer off for the rest of a batch.
- 🟢 **API support for the new options** — every new per-tab option can be sent through the WebUI API. Most of them are written into the image parameters only when you change them; "Apply only on hires.fix", "Use bbox as mask", "Scale inpaint to bbox" (with its factor) and "Append LoRA triggers from name" are always written.
- 🟢 **No startup error when another ADetailer is also installed** — having the original ADetailer installed too no longer prints a startup error. Keep only one ADetailer anyway: with two, the panel appears twice (see [Coming from the original ADetailer?](#coming-from-the-original-adetailer)).
- 🟢 **No "outdated" message on Forge Neo** — Forge Neo's startup message that suggests ADetailer-Neo instead is no longer printed while this fork is installed (Forge Neo only).
- 🟢 **API requests no longer use your remembered UI settings for the tabs they leave out** — with "Remember last-used settings" on, a tab that an API request leaves out now gets a fresh setup's settings, as in the original ADetailer (only the 1st tab on, with the first detector), instead of the settings remembered in the UI.
- 🟢 **Separate CLIP skip, VAE and text encoder always switched back** — after every pass, your main Clip skip, VAE and (on Forge and Forge Neo) text encoder come back, also on a fresh install and after "Run ADetailer on an image", so a tab's own choice no longer reaches the next tabs or later images. On Forge Neo, "Use separate VAE" also works before the VAE / Text Encoder selector at the top of the page has ever been used.
- 🟢 **MediaPipe problems reported** — if MediaPipe is missing or broken, the console says so once, instead of every MediaPipe detector quietly finding nothing.
- 🟢 **Quieter start on AUTOMATIC1111** — a detector without a `<model>.names.json` file no longer fills the console with a long error report at startup. From plus.9, its CLASSES list shows the classes straight away, read from the detector file without loading it; in plus.8 it shows them once a generation or a Detection preview has found something with it and you switch to another detector and back, or straight away with a `<model>.names.json` file. Classic Forge (checked in its code) and Forge Neo list the classes straight away.
- 🟢 **Names and prompts in other alphabets no longer stop ADetailer** — on Windows, when the WebUI's console output is saved to a log file, a detector, class, folder or file name, or a prompt, with characters of another alphabet (for example Chinese or Cyrillic) or an emoji no longer makes ADetailer fail or keeps its panel from appearing.
- 🟢 **Prompt S/R images paste back correctly** — images from an X/Y/Z "[ADetailer] Prompt S/R" cell paste back the same ADetailer prompts in every tab, the per-class prompt lines of a sequential tab included, and each image records its own prompt, also with wildcards. The "(AD 1st and main prompt)" axis no longer replaces twice in the main prompt that a blank or `[PROMPT]` ADetailer prompt stands for.
- 🟢 **Dynamic Prompts templates kept** — with Dynamic Prompts' "Save template to metadata" on, the saved image parameters keep the wildcard template instead of the first image's resolved prompt.
- 🟢 **Detailer ControlNet on classic Forge** — the ControlNet model of an ADetailer tab now works on classic Forge, instead of doing nothing since that WebUI's Gradio 4 update (checked against its source code, not tested live).
- 🟢 **Detailer ControlNet in every pass** — on Forge and Forge Neo, the ControlNet model of an ADetailer tab works for every image, tab and X/Y/Z cell, instead of only in the first pass, with the next ones inpainted without ControlNet and an error in the console (tested live on Forge Neo).
- 🟢 **X/Y/Z detector axis on an empty tab** — an "[ADetailer] ADetailer model 1st" axis also runs a cell whose 1st tab is left on "None" in the panel.
- 🟢 **Starts with `--no-gradio-queue`** — AUTOMATIC1111 and other WebUIs with Gradio 3 start when launched with `--no-gradio-queue`, instead of stopping with a queue error.
- 🟢 **ControlNet preview shown once** — on Forge and Forge Neo, with ControlNet on, its preview appears once in the results instead of once more for every batch.
- 🟢 **X/Y/Z axes for every tab** — the 2nd and later tabs get X/Y/Z axes for their model, prompts, confidence, erosion / dilation, mask blur, denoising strength, padding, CFG scale and steps; the 1st tab gets confidence, mask blur and steps axes too; and "[ADetailer] Enable" switches ADetailer on or off for each cell. A CFG scale or Steps axis also ticks the tab's "Use separate CFG scale" or "Use separate steps" in each cell, so the cells differ, and from the stable release of plus.9 the sampler, scheduler and noise multiplier axes of the 1st tab tick "Use separate sampler" or "Use separate noise multiplier". See [New in plus.9 beta 1](docs/WHATS-NEW-OLDER.md#new-in-plus9-beta-1).
- 🟢 **LoRAs and embeddings of the ADetailer prompts in the image parameters** — a LoRA or an embedding used only in an ADetailer prompt is listed in "Lora hashes" and "TI hashes" with those of the main prompt, so sites such as Civitai recognise it (a WebUI without "TI hashes", such as Forge Neo, lists only the LoRAs). Idea from the [diffus-me/adetailer](https://github.com/diffus-me/adetailer) fork.
- 🟢 **Detectors made with a newer Ultralytics explained** — a detector that the installed Ultralytics cannot load because it is too old, such as a recent YOLO12 or YOLO26 model, is named in the console and in the Detection preview status, with the installed version, instead of only "Can't get attribute '…'".
- 🟢 **`.zip` files in the detector folders pointed out** — at startup the console names up to 5 `.zip` files found in the detector folders and asks you to extract the `.pt` file, since ADetailer reads only `.pt` files.
- 🟢 **MediaPipe leaves your audio alone** — with the `sounddevice` package installed, MediaPipe no longer starts the audio system, which on Windows could stop the sound of other programs and list Python as using the microphone ([Bing-su/adetailer#508](https://github.com/Bing-su/adetailer/issues/508)).
- 🟢 **reForge's Advanced Model Sampling kept** — on reForge, the Advanced Model Sampling scripts always run in the detailer pass, so v-prediction and flow models are detailed correctly also with "Apply only selected scripts to ADetailer" on (checked in reForge's code). With a ControlNet model in the tab, on Forge, Forge Neo and reForge, the detailer pass runs only ControlNet, so these scripts do not run in that tab's pass (see [Known issues](#known-issues)). Nor do they run in [Run ADetailer on an image](#run-adetailer-on-an-image) and its folder batch.
- 🟢 **No Ultralytics usage analytics** — ADetailer switches off Ultralytics' anonymous usage analytics before its detections, in memory only: the Ultralytics settings file, which other programs share, is never written.
- 🟢 **MediaPipe pre-releases read correctly** — the macOS safety check no longer takes a MediaPipe pre-release such as 1.0.0rc1 for 1.0.1.
- 🟢 **Built-in detectors from your disk first** — a built-in detector in `models/adetailer` or an extra model folder is used from there, and one downloaded before loads from the Hugging Face cache, without contacting Hugging Face, so at startup the WebUI no longer tries to reach Hugging Face for them, and it starts fine offline. See [Built-in detectors](#built-in-detectors).
- 🟢 **New built-in detectors saved in `models/adetailer`** — a built-in detector downloaded for the first time is saved as a normal file in `models/adetailer`, next to your own detectors, instead of in the Hugging Face cache; the ones already in that cache stay there and are used from there. See [Built-in detectors](#built-in-detectors).
- 🟢 **Detector on the CPU with the whole WebUI** — with `--use-cpu all` (AUTOMATIC1111, Forge, reForge), `--cpu` (Forge Neo) or `--always-cpu` (Forge, reForge), and, except on macOS, with Forge Neo's `--novram`, the YOLO detectors run on the CPU, in generation and in the Detection preview, like the rest of the WebUI, instead of on the graphics card.
- 🟢 **Empty model in an API request** — a tab sent with `"ad_model": ""` counts as off, like `"None"`, instead of stopping with "Model '' not found" and skipping the tabs after it.
- 🟢 **Loads without `NansException`** — a WebUI whose `modules.devices` has no `NansException` still loads ADetailer, instead of the whole extension failing at startup.
- 🟢 **Detailer ControlNet on each region on Forge** — on Forge, Forge Neo and reForge, the ControlNet model of an ADetailer tab reads each region's own picture and mask and fits its preprocessor resolution to each region (Pixel Perfect), as on AUTOMATIC1111, so it acts only inside the region's mask and sees the regions detailed before it. On Forge Neo, a folder in ControlNet's batch input directory or in the img2img Batch tab's input directory no longer replaces its image. This changes the result of a tab with a ControlNet model on these WebUIs, on purpose.
- 🟢 **Console lines while installing and downloading** — when ADetailer installs packages with pip or downloads a built-in detector or a MediaPipe model file, the console prints a line before and after, with the time taken and, for a download, the size of the file, so a long first start no longer looks stuck. On AUTOMATIC1111 and Forge Neo the pip lines appear only after the install step ends.
- 🟢 **MediaPipe install warning shown** — when MediaPipe cannot be installed, the console now shows the warning that the `mediapipe_*` detectors will not work; before, the WebUI dropped it.
- 🟢 **MediaPipe download error without the full folder path** — when a MediaPipe model file cannot be downloaded, the console line that says where to put it by hand names the folder from the extension's folder down, without your system user name, and is printed once per session and model; each later generation prints one short reminder while the model is missing.
- 🟢 **No Hugging Face token to hf-mirror.com** — with the `HF_ENDPOINT` variable set to hf-mirror.com or one of its subdomains, ADetailer's download request no longer sends your Hugging Face token there (the stable plus.9 does). Another mirror host set with `HF_ENDPOINT` still gets it from the Hugging Face library.
- 🟢 **YOLO detectors stay loaded for the whole generation** — a YOLO detector is read from its `.pt` file once per job (one click on Generate, with all its images, tabs and X/Y/Z cells, or one "Run ADetailer on an image", with every picture of a folder) instead of once for every image and tab. At most 4 stay loaded at once, and they are freed when the job ends, also after an error or an Interrupt. No option. See [Does ADetailer Ultimate slow generation down?](#does-adetailer-ultimate-slow-generation-down).
- 🟢 **Drawn wildcards and model hashes in the image parameters** — a tab whose prompt had a wildcard or a `{a|b}` variant drawn in the detailer pass also saves "ADetailer resolved prompt", the prompt each region was really inpainted with, and each tab saves "ADetailer model hash", the short hash of its detector's file, and "ADetailer checkpoint hash" for its own checkpoint when the WebUI knows it, both only with the WebUI's "Add model hash to infotext" on. Pasting ignores these keys, and Civitai does not read the two hashes to recognise the models. See [Added in plus.10 beta 2](docs/WHATS-NEW-OLDER.md#added-in-plus10-beta-2).
- 🟢 **Missing packages named** — on a WebUI started with `--skip-install`, or after a failed install, a missing `rich` or `ultralytics` package gets one console line that names it and the pip command that installs it, instead of only an error in a traceback. See [Install and startup](#install-and-startup).
- 🟢 **Flux.2 Klein, MOSS, Qwen-Image 2.1 and Mugen detailed also at inpaint sizes that are not multiples of 16** (from plus.11) — on Forge and Forge Neo, the size of each region's pass goes down to the multiple of pixels that the model's VAE needs (16 for these models, and for PiD with the Flux.2 VAE, which pack 2x2 latent pixels), so a generation or a "Use separate width/height" at a size such as 1000 x 1000 is detailed at 992 x 992 instead of failing with an einops error and leaving the region as it was; the console says so once per size. When the VAE of the pass is not known yet (a tab with its own checkpoint, VAE or modules, a hires fix or refiner with another checkpoint, or a pass that loads another model), the size goes to a multiple of 16 too, unless the header of the checkpoint's `.safetensors` file says that it is SD 1.5, SDXL or Flux. A whole picture redrawn with "Inpaint only masked" off goes back to its size after the pass, and what is outside the mask stays as it was with the WebUI's "Overlay original for inpaint" on (on Forge Neo: "For inpainting, overlay the resulting image back onto the original image"), the default, unless "Use separate width/height" gives the picture another size. Forge Neo's "[Anima] Enable Reference" is turned off during the pass, in memory only. Nothing changes for the other models when the model loaded is the one of the pass, nor on AUTOMATIC1111. The error and the fix were tested live with Flux.2 Klein on Forge Neo 2.33: a face region at 1000 x 1000 is now detailed at 992 x 992, and sizes that are already multiples of 16 are left as they are. "Inpaint only masked" off was tested live with the same model on Forge Neo 2.34; the other cases are covered by the offline tests only. Idea from the [abzaloff/aadetailer-neoforge](https://github.com/abzaloff/aadetailer-neoforge) fork.

How to use each feature is explained in [Using each feature](#using-each-feature). Every change, version by version, is in [CHANGELOG.md](CHANGELOG.md).

## 🙋 Requested by users

Thank you to everyone who opened an issue, tried a beta and reported back: these requests shaped ADetailer Ultimate.

🟢 available in the stable release · 🟡 in testing in a beta (none right now)

| Request | Asked by | Status | Where to find it |
| --- | --- | --- | --- |
| [#1](https://github.com/xXIlRizzoXx/adetailer-ultimate/issues/1) Install on reForge: a startup error when another ADetailer is installed too | @kvsh88 | 🟢 [v26.3.0+plus.4](https://github.com/xXIlRizzoXx/adetailer-ultimate/releases/tag/v26.3.0%2Bplus.4) | [Install](#install) · [Can I keep the original ADetailer installed too?](#can-i-keep-the-original-adetailer-installed-too) |
| [#2](https://github.com/xXIlRizzoXx/adetailer-ultimate/issues/2) The extension did not load on AUTOMATIC1111 | @arch-official | 🟢 [v26.3.0+plus.4.1](https://github.com/xXIlRizzoXx/adetailer-ultimate/releases/tag/v26.3.0%2Bplus.4.1) and [v26.3.0+plus.5](https://github.com/xXIlRizzoXx/adetailer-ultimate/releases/tag/v26.3.0%2Bplus.5) | [Compatibility](#compatibility) · [Export and import presets](#export-and-import-presets) |
| [#3](https://github.com/xXIlRizzoXx/adetailer-ultimate/issues/3) Choose the text encoder for the detailer pass (Forge, Forge Neo) | @koblue | 🟢 [v26.3.0+plus.5](https://github.com/xXIlRizzoXx/adetailer-ultimate/releases/tag/v26.3.0%2Bplus.5) | [Separate checkpoint, VAE, text encoder and CLIP skip](#separate-checkpoint-vae-text-encoder-and-clip-skip) |
| [#4](https://github.com/xXIlRizzoXx/adetailer-ultimate/issues/4) Detail an image without generating it again | @koblue | 🟢 [v26.3.0+plus.6](https://github.com/xXIlRizzoXx/adetailer-ultimate/releases/tag/v26.3.0%2Bplus.6) | [Run ADetailer on an image](#run-adetailer-on-an-image) |
| [#5](https://github.com/xXIlRizzoXx/adetailer-ultimate/issues/5) Choose which detections to inpaint | @koblue | 🟢 [v26.3.0+plus.7.3](https://github.com/xXIlRizzoXx/adetailer-ultimate/releases/tag/v26.3.0%2Bplus.7.3) | [Inpaint only these detections](#inpaint-only-these-detections) |
| [#6](https://github.com/xXIlRizzoXx/adetailer-ultimate/issues/6) Restore the open sections and the panel's checkboxes at startup | @flux-error-man | 🟢 open sections: [v26.2.0+plus.8](https://github.com/xXIlRizzoXx/adetailer-ultimate/releases/tag/v26.2.0%2Bplus.8)<br>🟢 panel checkboxes: with the WebUI's Settings → Defaults, no update needed | [Remember last-used settings](#remember-last-used-settings) · [Startup defaults for the panel's checkboxes](#startup-defaults-for-the-panels-checkboxes) |
| [#7](https://github.com/xXIlRizzoXx/adetailer-ultimate/issues/7) Comments in the ADetailer prompts reached the model | @flux-error-man | 🟢 comments and console line: [v26.2.0+plus.9](https://github.com/xXIlRizzoXx/adetailer-ultimate/releases/tag/v26.2.0%2Bplus.9) | [Prompts](#prompts) |
| [#8](https://github.com/xXIlRizzoXx/adetailer-ultimate/issues/8) A refresh button for the detector menu | @flux-error-man | 🟢 [v26.2.0+plus.9](https://github.com/xXIlRizzoXx/adetailer-ultimate/releases/tag/v26.2.0%2Bplus.9) | [Add your own detectors](#add-your-own-detectors) |
| [#9](https://github.com/xXIlRizzoXx/adetailer-ultimate/issues/9) Run ADetailer on an image used CFG scale 7 and 28 steps with a Flux model, which burnt the faces | @flux-error-man | 🟢 [v26.2.0+plus.10](https://github.com/xXIlRizzoXx/adetailer-ultimate/releases/tag/v26.2.0%2Bplus.10), and for Forge Neo 2.34 [v26.2.0+plus.11](https://github.com/xXIlRizzoXx/adetailer-ultimate/releases/tag/v26.2.0%2Bplus.11) | [Run ADetailer on an image](#run-adetailer-on-an-image) |

@arch-official confirmed the fixes for #2 on AUTOMATIC1111, and @koblue confirmed #3, #4 and #5 on Forge Neo. reForge (#1) and classic Forge are supported and checked in the code, but the live tests run on AUTOMATIC1111 1.10 and Forge Neo only. For #6, a preset still holds the settings of one tab on purpose, so loading one never opens or closes sections or switches the whole panel on.

### Also solved: requests from users of the original ADetailer

Requests and reports from users of the original ADetailer, on its tracker and on the trackers of a WebUI and an extension used with it, that ADetailer Ultimate answers:

- 🟢 **Save the settings as presets** — asked in [Bing-su/adetailer#108](https://github.com/Bing-su/adetailer/issues/108) and [discussion #530](https://github.com/Bing-su/adetailer/discussions/530). Save a tab's setup under a name and load it in any tab: [Preset Library](#preset-library).
- 🟢 **Save and load a tab's setup, to reuse it or change the order of the tabs** — asked in [discussion #743](https://github.com/Bing-su/adetailer/discussions/743). Copy one tab and paste it into others, or save each tab as a preset and load them back in the order you want: [Copy Settings Between Tabs](#copy-settings-between-tabs).
- 🟢 **A button to discard all changes** — asked in [Bing-su/adetailer#478](https://github.com/Bing-su/adetailer/issues/478). **🆕 Reset** puts a tab back to its defaults, and "Reset every tab" does it for every tab: [Reset](#reset).
- 🟢 **Add prompt text when a certain class is detected** — asked in [Bing-su/adetailer#412](https://github.com/Bing-su/adetailer/issues/412). Write `[PROMPT], [CLASS=hand] five fingers [/CLASS]` in the tab prompt: the hands get the main prompt plus "five fingers", the other regions the main prompt. Or use one line per class in sequential mode: [Inline class blocks](#inline-class-blocks-and-skip) and [Per-class prompts](#per-class-prompts).
- 🟢 **Detail only the mouth** — asked in [Bing-su/adetailer#807](https://github.com/Bing-su/adetailer/issues/807). The `mediapipe_face_features` detector has a mouth class, next to eyes, nose, eyebrows and face: [Face parts detector](#face-parts-detector-mediapipe_face_features).
- 🟢 **"Use separate steps" ignored** — reported for API requests in [Bing-su/adetailer#795](https://github.com/Bing-su/adetailer/issues/795). With "Apply only selected scripts to ADetailer" off, "Use separate steps" and "Use separate sampler" now work, in the UI and through the API, instead of being replaced by the WebUI's own sampler settings: [Upstream options](#upstream-options).
- 🟢 **Dynamic Prompts' template lost from the saved image** — reported in [adieyal/sd-dynamic-prompts#730](https://github.com/adieyal/sd-dynamic-prompts/issues/730) and [#703](https://github.com/adieyal/sd-dynamic-prompts/issues/703). With Dynamic Prompts' "Save template to metadata" on, the image parameters keep the template with its wildcards instead of the prompt already filled in: [What is new in plus.8](docs/WHATS-NEW-OLDER.md#what-is-new-in-plus8).
- 🟢 **ADetailer's ControlNet on the current classic Forge** — proposed in the upstream pull request [Bing-su/adetailer#745](https://github.com/Bing-su/adetailer/pull/745), not merged there because older Forge versions need the old format. The detailer's ControlNet model works again on classic Forge, and older Forge versions keep working; classic Forge and reForge were checked in their code only, not tested live: [Upstream options](#upstream-options).
- 🟢 **Count the faces and choose which to detail** — asked in [Bing-su/adetailer#635](https://github.com/Bing-su/adetailer/issues/635). Run the Detection preview, then click the numbered boxes to choose: [Detection preview](#detection-preview).
- 🟢 **Larger values for the mask offset and erosion / dilation sliders** — asked in [Bing-su/adetailer#111](https://github.com/Bing-su/adetailer/issues/111). They go from -512 to 512 and from -256 to 256: [Upstream options](#upstream-options).
- 🟢 **Save the masks** — asked in [Bing-su/adetailer#406](https://github.com/Bing-su/adetailer/issues/406). "Save inpaint masks" saves the mask each region is inpainted with: [Save inpaint masks](#save-inpaint-masks).
- 🟢 **Switch ADetailer on and off in an X/Y/Z grid** — asked in [Bing-su/adetailer#251](https://github.com/Bing-su/adetailer/issues/251). The "[ADetailer] Enable" axis does it, and the 2nd and later tabs get axes too: [New in plus.9 beta 1](docs/WHATS-NEW-OLDER.md#new-in-plus9-beta-1).
- 🟢 **Sound cuts out in other programs when MediaPipe starts** — reported in [Bing-su/adetailer#508](https://github.com/Bing-su/adetailer/issues/508). MediaPipe no longer starts the audio system: [Install and startup](#install-and-startup).
- 🟢 **reForge's Advanced Model Sampling in the detailer pass** — proposed in the upstream pull request [Bing-su/adetailer#818](https://github.com/Bing-su/adetailer/pull/818). It now always runs there, except in a tab with a ControlNet model and in "Run ADetailer on an image": [Settings](#settings).
- 🟢 **Start with ADetailer switched on** — asked in [lllyasviel/stable-diffusion-webui-forge#1833](https://github.com/lllyasviel/stable-diffusion-webui-forge/issues/1833). Settings → ADetailer → "Enable ADetailer at startup": [Settings](#settings).
- 🟢 **Blend the detailed region with the original** — asked in [Bing-su/adetailer discussion #293](https://github.com/Bing-su/adetailer/discussions/293). Settings → ADetailer → "Detailed region opacity": [Settings](#settings).
- 🟢 **A real upscaler for the detailed region** — asked in [Bing-su/adetailer#711](https://github.com/Bing-su/adetailer/issues/711). Settings → ADetailer → "Upscaler for ADetailer's inpaint area": [Settings](#settings).
- 🟢 **The same face inpainted twice** — reported in [Bing-su/adetailer#669](https://github.com/Bing-su/adetailer/issues/669). Settings → ADetailer → "Drop overlapping detections (max overlap, 0 = off)": [Settings](#settings).
- 🟢 **Swap two tabs, or apply one tab to all** — asked in [Bing-su/adetailer#297](https://github.com/Bing-su/adetailer/issues/297) and [#320](https://github.com/Bing-su/adetailer/issues/320): [Copy Settings Between Tabs](#copy-settings-between-tabs).
- 🟢 **ADetailer runs once more than the tabs of an API request** — reported in [Bing-su/adetailer#485](https://github.com/Bing-su/adetailer/issues/485). A request that sends only the tabs now runs one pass per tab: [Does it work with the WebUI's API?](#does-it-work-with-the-webuis-api).
- 🟢 **A color correction option** — asked in [Bing-su/adetailer#731](https://github.com/Bing-su/adetailer/issues/731). Settings → ADetailer → "Match the colors of each inpainted region to the picture" matches each region to the picture: [Settings](#settings).
- 🟢 **Explain what each option does** — asked in [Bing-su/adetailer#23](https://github.com/Bing-su/adetailer/issues/23). Hover over an option of a tab to see a short explanation: [Interface](#interface).
- 🟢 **No Ultralytics usage analytics** — asked in [Bing-su/adetailer#613](https://github.com/Bing-su/adetailer/issues/613). ADetailer switches them off before its detections, without writing Ultralytics' settings file: [Compatibility](#compatibility).
- 🟢 **Hide the red detection boxes** — asked in [Bing-su/adetailer discussion #482](https://github.com/Bing-su/adetailer/discussions/482). From plus.9, Settings → ADetailer → "Hide detection boxes from the live preview" keeps them out of the live preview and the progress API: [Settings](#settings).
- 🟢 **Run ADetailer after a face swap (roop, ReActor)** — asked in [Bing-su/adetailer#193](https://github.com/Bing-su/adetailer/issues/193), [#327](https://github.com/Bing-su/adetailer/issues/327) and [discussion #159](https://github.com/Bing-su/adetailer/discussions/159). The WebUI's Settings → Callbacks sets the order, when the other extension works in the same step: [The result looks wrong](#the-result-looks-wrong).
- 🟢 **"Use separate steps" runs fewer steps** — reported in [Bing-su/adetailer#649](https://github.com/Bing-su/adetailer/issues/649). The detail pass is an img2img pass, and a WebUI option runs the full number: [The result looks wrong](#the-result-looks-wrong).
- 🟢 **"Save images before ADetailer" in easy reach** — asked in [Bing-su/adetailer#726](https://github.com/Bing-su/adetailer/issues/726). Add it to the WebUI's Quicksettings list: [FAQ](#can-i-switch-save-images-before-adetailer-from-the-top-of-the-page).
- 🟢 **Only part of the main prompt in the ADetailer prompt, also with wildcards** — asked in [Bing-su/adetailer#805](https://github.com/Bing-su/adetailer/issues/805), [#764](https://github.com/Bing-su/adetailer/issues/764), [#673](https://github.com/Bing-su/adetailer/issues/673), discussions [#287](https://github.com/Bing-su/adetailer/discussions/287) and [#553](https://github.com/Bing-su/adetailer/discussions/553), and [adieyal/sd-dynamic-prompts#561](https://github.com/adieyal/sd-dynamic-prompts/issues/561). `[PROMPT=eyes]` brings only the parts of each image's main prompt that name the eyes: [Upstream options](#upstream-options).
- 🟢 **The detection previews in the results gallery, without saving them** — asked in [Bing-su/adetailer#113](https://github.com/Bing-su/adetailer/issues/113) and [#259](https://github.com/Bing-su/adetailer/issues/259). Settings → ADetailer → "Show detection previews in the results gallery": [Settings](#settings).
- 🟢 **Masked content for the detailer pass** — asked in [Bing-su/adetailer#516](https://github.com/Bing-su/adetailer/issues/516) and [#802](https://github.com/Bing-su/adetailer/issues/802). Each tab has a "Masked content" option (fill, original, latent noise, latent nothing), as in the WebUI's own inpaint: [Masked content](#masked-content).
- 🟢 **The same wildcard value in the main prompt and the ADetailer prompt** — asked in [Bing-su/adetailer#764](https://github.com/Bing-su/adetailer/issues/764), and in [adieyal/sd-dynamic-prompts#561](https://github.com/adieyal/sd-dynamic-prompts/issues/561). A wildcard in a tab's prompt that the main prompt also holds takes the value drawn there: [FAQ](#can-the-adetailer-prompt-keep-what-a-wildcard-picked-in-the-main-prompt).
- 🟢 **A black or spoiled image with Soft Inpainting** — reported in [Bing-su/adetailer#694](https://github.com/Bing-su/adetailer/issues/694) and [AUTOMATIC1111/stable-diffusion-webui#16055](https://github.com/AUTOMATIC1111/stable-diffusion-webui/issues/16055). ADetailer no longer changes the main image's Soft Inpainting result: [What is new in plus.10](docs/WHATS-NEW-OLDER.md#what-is-new-in-plus10).
- 🟢 **The downloaded detectors in `models/adetailer`** — related to the reports about the downloads from Hugging Face in [Bing-su/adetailer#153](https://github.com/Bing-su/adetailer/issues/153), [#163](https://github.com/Bing-su/adetailer/issues/163) and [#619](https://github.com/Bing-su/adetailer/issues/619). A built-in detector downloaded for the first time is saved as a normal file in `models/adetailer`; the ones already in the Hugging Face cache stay there: [Built-in detectors](#built-in-detectors).
- 🟢 **Dynamic Prompts' Magic Prompt rewrites the ADetailer prompts** — reported in [adieyal/sd-dynamic-prompts#669](https://github.com/adieyal/sd-dynamic-prompts/issues/669) and [#711](https://github.com/adieyal/sd-dynamic-prompts/issues/711). Dynamic Prompts no longer runs on the regions whose prompt holds no wildcard or variant; on a region whose prompt holds one it still does: [Changed in plus.10 beta 1](docs/WHATS-NEW-OLDER.md#changed-in-plus10-beta-1).

**Missing something?** [Open an issue](https://github.com/xXIlRizzoXx/adetailer-ultimate/issues/new) and describe what you would like to do. Ideas already being considered are in the [Roadmap](#roadmap).

<a id="beta-in-testing"></a>

## What is new in plus.11

**v26.2.0+plus.11**, released on 2026-12-29, is the stable release of plus.11, a reliability update. It adds no tab setting, no option and no button: it only fixes what did not work as this README says, after a search for problems in the whole extension.

The details are in the v26.2.0+plus.11 section of [CHANGELOG.md](CHANGELOG.md), with every fix. All 5314 offline regression tests pass on AUTOMATIC1111 and Forge Neo. The fixes marked "tested live" there were also tried in the browser on one or both of these WebUIs; the others are covered by the offline tests only. Forge and reForge are supported and checked in the code, but not tested live. Please report any problem in the [Issues](https://github.com/xXIlRizzoXx/adetailer-ultimate/issues).

**To update** from plus.10, follow [Update](#update). Your presets and remembered settings work as before, and updating does not touch them (see [Your data](#your-data)).

### Fixed in plus.11.1

**v26.2.0+plus.11.1**, released on 2026-12-30, is an update of plus.11 with more fixes and no new option.

The details are in the v26.2.0+plus.11.1 section of [CHANGELOG.md](CHANGELOG.md), with every fix. All 5784 offline regression tests pass on AUTOMATIC1111 and Forge Neo. The fixes marked "tested live" there were also tried in the browser on one or both of these WebUIs; the others are covered by the offline tests only. These are the fixes you are most likely to notice:

- **Img2img inpainting:** "Only masked" is detailed with every "Resize mode", "Mask only the top k" chooses among the faces in the painted area, and a wide "Inpaint mask blur" no longer hides a small face.
- **Skip img2img** keeps the colours of the picture with the WebUI's "Apply color correction to img2img results" (AUTOMATIC1111), and the inpaint size in Loopback, SD upscale and the Batch tab.
- **Prompts:** the weights of an `AND` prompt stay on their parts, `[PROMPT=-words]` and `[CLASS=…]` blocks no longer leave an empty part, and Styles are applied once in every case.
- **A checkpoint or VAE of a tab that does not load** no longer costs the picture or stops the main model: the tab is skipped, and the message says so.
- **With a tab's own checkpoint on AUTOMATIC1111,** the main ControlNet, the embeddings, Tiling and the names of files and folders stay those of the main model for every picture.
- **The ✨ button of the gallery and Shift+Enter** use every field that Load, "Paste settings", Reset or a paste changed.
- **Pasted parameters and presets** find a detector or a model added while the WebUI runs, with or without its hash, and say what is missing.
- **"Run ADetailer on an image"** takes the preset of a model such as Z-Image or Flux.2 Klein in the first run too, a rotated TIFF comes out upright, and "Lora hashes" lists the LoRAs of every region.
- **Presets and remembered settings** are no longer lost or shown as empty when another program is using their file.

### Fixed in plus.11

**Forge Neo**

- **"Run ADetailer on an image" reads the presets of Forge Neo 2.34**, so Z-Image Turbo, Flux.2 Klein and the other few-step models no longer run with 28 steps and CFG scale 7, which burnt the faces. See [Run ADetailer on an image](#run-adetailer-on-an-image).
- **The reference pictures of the edit models are kept** (Flux.2 Klein, Flux Kontext, Qwen-Image-Edit and the like): the next image no longer takes the region of the last detailer pass as its reference, and your img2img photo and the pictures of "ImageStitch Integrated" are still there after a tab with its own checkpoint, VAE or text encoder.
- **Flux.2 Klein, MOSS, Qwen-Image 2.1 and Mugen are detailed at any size**, also when a side is not a multiple of 16.
- **The ✨ button of the gallery redraws with the main model** after a tab with its own checkpoint, VAE or text encoder (Forge too).
- **ControlNet stays where it belongs:** "None" in a tab keeps the main image's ControlNet out of the pass, and in the img2img Batch tab every photo keeps its own map.
- **In an img2img batch, the next image is drawn with your model and your LoRAs** after a tab with its own checkpoint, VAE or text encoder, and no longer with those of another tab or of the image before.
- **LoRA weights that change during the sampling** follow each region's own prompt.

**AUTOMATIC1111**

- **Interrupt with "stop after the current image" finishes that image with its detailing.** A second click stops at once. See [Process classes sequentially](#process-classes-sequentially).
- **Token merging and Tiling stay on for every image of Batch count**, and a tab's own checkpoint of another type no longer makes the second img2img image fail.
- **"None" in "ADetailer VAE" uses the VAE inside the checkpoint**, and "Run ADetailer on an image" uses the tab's ControlNet model.
- **A dropdown left empty no longer skips the whole tab.**
- **A ControlNet folder that cannot be read no longer makes ADetailer disappear.**

**On every WebUI**

- **Detectors:** a folder that cannot be read, a broken link or an empty value in the settings no longer makes ADetailer disappear; a detector loads also from a path with an apostrophe; "Drop overlapping detections" no longer loses a face to the area limits.
- **Classes and prompts:** classes with the same name are selected together; `BREAK`, `AND`, weights and comments next to `[CLASS=…]` blocks no longer leave a region without its prompt; the X/Y/Z "[ADetailer] Prompt S/R" axes save the prompt that they really used.
- **Img2img inpainting:** a tab that works on the whole picture at another size no longer spoils it, and "Merge" joins only the detections in the painted area.
- **Presets:** a value that is not valid is left out and named, the preview shows the prompts as written, and Export no longer gives an empty backup when the file cannot be read.
- **Privacy:** the error panel hides the passwords and tokens given at launch, and more console lines leave the folders out.

### Known issues

Still open in v26.2.0+plus.11.1, with what to do meanwhile. All of them come from plus.10 or earlier, and the notes of its betas ([beta 2](docs/WHATS-NEW-OLDER.md#notes-on-plus10-beta-2) and [beta 1](docs/WHATS-NEW-OLDER.md#notes-on-plus10-beta-1)) still apply too, apart from what plus.11.1 has fixed; beta 3 has no notes of its own. The first three come from plus.9 or earlier (see [Known issues of plus.9](docs/WHATS-NEW-OLDER.md#known-issues-of-plus9)). Five known issues of plus.11 are closed: see [Known issues of plus.11](#known-issues-of-plus11). What a single fix of plus.11 does not cover is said next to that feature in [Using each feature](#using-each-feature).

- **Newer options are in English on a translated interface.** This happens with Language Diffusion before its version 2.2.0, which has no texts for the options added since plus.7: update it, and the options up to those of plus.11 are translated. The "📥 Paste from Nth tab" label that the other tabs show after a Copy, the messages made while you use the panel and the Guide tab can still be in English (see [Translations](#translations)).
- **A tab prompt made only of `[CLASS=…]` blocks gives the main prompt to the regions that no block matches** (from plus.8; plus.7.4 gave them an empty prompt). With `[CLASS=face] smiling [/CLASS]` and a detector that finds faces and hands, the hands are redrawn with the main prompt. To leave a class as it is, skip it with `[CLASS=hand] [SKIP] [/CLASS]` or leave it out of the class filter; to give it other text, add a block for it. This is how the blocks are meant to work: text outside every block is for the regions without a block, and a prompt with none of it counts as blank.
- **With a ControlNet model in the tab, on Forge, Forge Neo and reForge, the detailer pass runs only ControlNet**, as in the original ADetailer: reForge's Advanced Model Sampling, Soft Inpainting, HyperTile and the scripts of "Script names to apply to ADetailer" do not run in that tab's pass, whatever "Apply only selected scripts to ADetailer" is set to. For a v-prediction or flow model on reForge, leave that tab's ControlNet model on "None". It stays so for now: letting other scripts run next to ControlNet needs tests on each WebUI.
- **No console line does not prove that every LoRA was applied:** the line for a LoRA that the WebUI did not apply has limits, listed in [LoRAs in the detailer prompt](#loras-in-the-detailer-prompt). They depend on what each WebUI says about the LoRAs it loads.
- **On AUTOMATIC1111, the ✨ button of the gallery and Shift+Enter in the prompt can use the value a slider had just before you let it go**, also on the other WebUIs with Gradio 3, such as reForge's main branch. After a quick drag, or fast typing in a field of the tab, the last step may not reach the WebUI. Generate and Ctrl+Enter always send the values shown. Before ✨ or Shift+Enter, wait a moment, change the value once more (for example with the arrows of the slider's number box) and wait a moment again; the parameters saved in the picture tell the value used. The limit is in Gradio 3.
- **On Forge Neo, the picture of "PiD Integrated" does not have the details of ADetailer.** PiD makes its picture before ADetailer runs. With its "Save Original Image" off (Forge Neo from 2026-12-26), that picture takes the place of the one ADetailer has detailed: leave it on to get both. The order is the WebUI's own: ADetailer cannot change it.

More symptoms, with what to do, are in [Problems and fixes](#problems-and-fixes).

### Known issues of plus.11

Fixed in plus.11.1; these five fixes are covered by the offline tests only. If you stay on v26.2.0+plus.11 or earlier, do as each entry says.

- **Pasted parameters with a detector added while the WebUI runs show an empty detector menu on Forge, Forge Neo and reForge's Gradio 4 branches.** PNG Info, Send to and the paste button find the detector and Generate uses it, but the tab's "ADetailer detector" menu looks empty until you click 🔄 next to it; AUTOMATIC1111 and reForge's main branch (Gradio 3) show the name. Load and Paste settings list it. Fixed in plus.11.1.
- **Styles can still be applied twice in three rare cases.** With a blank or `[PROMPT]` ADetailer prompt, the selected Styles still reach the detailer pass twice with a Style that itself holds a wildcard or a `{a|b}` variant, with a Style that has `{prompt}` in it twice, and when an extension adds text after the styled prompt, such as the Magic Prompt of Dynamic Prompts. Write the tab's own prompt instead: it gets the styles once. Fixed in plus.11.1: the styles are added only to a prompt that does not hold them already.
- **On Forge Neo, a tab's checkpoint that does not load can still make the whole generation fail** in the cases that the skip of beta 2 does not recognise, and its picture is not saved: see [Notes on plus.10 beta 2](docs/WHATS-NEW-OLDER.md#notes-on-plus10-beta-2) for those cases and what to do. Fixed in plus.11.1: the main model is loaded again, the tab is skipped for the rest of the generation, and the picture is saved with a note.
- **An X/Y/Z "[ADetailer] Prompt S/R" value that writes `[PROMPT]` or `[PROMPT=words]` is not read as a token:** the region is redrawn with the text `[PROMPT]` itself, while the saved parameters, pasted back, put the main prompt there. To compare a tab's prompt with the main one, use the axis "[ADetailer] ADetailer prompt 1st", which reads the token. Fixed in plus.11.1: the tokens are read there too.
- **On Forge and Forge Neo, "Run ADetailer on an image" keeps 28 steps, CFG scale 7 and the first sampler until ADetailer has seen the main model loaded**, also after "Reload UI" in Settings, which makes ADetailer forget the models it had seen loaded, when the model is of a family that the header of its file does not tell (such as Z-Image, Qwen-Image, Lumina, Wan, Anima or Flux.2 Klein), a file in another format (a Flux model in GGUF) or a Flux model in Nunchaku (SVDQ) format. Make one generation with that model before the run (with ADetailer on, outside manual mode; with ADetailer off, right before the run), or run it twice: once a run has loaded the model with its own files, the next run takes the preset; or tick the tab's "Use separate ..." options: see [Run ADetailer on an image](#run-adetailer-on-an-image). Fixed in plus.11.1: the run asks for the preset again as soon as its pass has loaded the model.

## Older releases

<a id="what-is-new-in-plus10"></a><a id="notes-on-plus10-beta-1"></a><a id="notes-on-plus10-beta-2"></a><a id="what-is-new-in-plus9"></a><a id="what-is-new-in-plus8"></a>

What was new in the releases before plus.11, with their notes and known issues, is in [docs/WHATS-NEW-OLDER.md](docs/WHATS-NEW-OLDER.md):

- [What is new in plus.10](docs/WHATS-NEW-OLDER.md#what-is-new-in-plus10)
- [What is new in plus.9](docs/WHATS-NEW-OLDER.md#what-is-new-in-plus9)
- [What is new in plus.8](docs/WHATS-NEW-OLDER.md#what-is-new-in-plus8)

## Install

**You need** a working AUTOMATIC1111 1.10, Forge, Forge Neo or reForge, and an internet connection the first time ADetailer starts.

> [!WARNING]
> **Keep only one ADetailer.** If the original ADetailer, `ADetailer-Neo` or another ADetailer-based extension is in your WebUI's `extensions` folder, move it out before you install: see [Coming from the original ADetailer?](#coming-from-the-original-adetailer).

### Coming from the original ADetailer?

1. **Move the original out.** Close the WebUI and move the `adetailer` folder out of the WebUI's `extensions` folder, to any place outside it. Keep it: it is your way back. Do the same with `ADetailer-Neo` or any other ADetailer-based extension: with two ADetailers the panel appears twice, and running both is not supported.
2. **Install ADetailer Ultimate:** start the WebUI again and follow the steps in [Install from the Extensions tab](#install-from-the-extensions-tab), which end with a complete restart of the WebUI.
3. **Check that only one ADetailer is left:** the ADetailer panel appears only once. Open it (this also switches ADetailer on) and the top right of its header shows "ADetailer Ultimate" and the version (with v26.3.0+plus.7.4 on AUTOMATIC1111, just above the header).

**What comes with you**

- Your detectors: the files in `models/adetailer` and in the folders listed in Settings → ADetailer → "Extra paths to scan adetailer models…", and the built-in detectors the original already downloaded, which are not downloaded again.
- Your Settings → ADetailer options: this fork reads the same ones. The options it adds start at their defaults.
- Images made with the original ADetailer: their parameters paste back with PNG Info or Send to txt2img / img2img (from plus.8, a tab whose detector you do not have is switched off instead of making Generate fail). API requests written for the original work too. From plus.8, a tab that a request leaves out gets a fresh setup, as in the original. In plus.7.4 and beta 1 it gets the settings remembered in the UI: if you use the API there, turn off Settings → ADetailer → "Remember last-used settings between restarts" and restart the WebUI.
- The Python packages the original installed, except MediaPipe 1.0 or newer: the install replaces it with the tested 0.10 version (see [MediaPipe detectors](#mediapipe-detectors)).

**What starts fresh**

- Presets: the original has none, so the [Preset Library](#preset-library) starts empty.
- Remembered tab settings: the tabs start with their defaults, and from your first Generate on they come back as you last generated with them (see [Remember last-used settings](#remember-last-used-settings)). Startup values you saved for the original's tab settings with Settings → Defaults are not used; those of "Enable ADetailer" and "Skip img2img" still are.

**Going back:** close the WebUI, move the `adetailer-ultimate` folder out of `extensions`, put the folder you moved out before back and restart the WebUI completely. If you no longer have that folder, install `https://github.com/Bing-su/adetailer.git` from **Install from URL** in the same way (on Forge Neo, where the original does not run, reinstall the ADetailer port you used before). Your detectors and Settings → ADetailer options work there as before; the options only this fork adds are not used. Your presets and remembered settings stay inside the `adetailer-ultimate` folder you moved, ready if you come back.

### Install from the Extensions tab

1. Open the **Extensions** tab, then its **Install from URL** tab.
2. Enter `https://github.com/xXIlRizzoXx/adetailer-ultimate.git` in "URL for extension's git repository" (on Forge Neo: "GitHub Repository URL").
3. Click **Install**.
4. Wait until you see the message "Installed into stable-diffusion-webui\extensions\adetailer-ultimate. Use Installed tab to restart." (the start of the path is your own WebUI folder). ADetailer installs the Python packages it needs at this point, so on a WebUI that does not have them yet this can take a few minutes.
5. Restart the WebUI completely: close it, including its console window or launcher, and start it again. If you are not sure how, restart your computer.

These steps install the stable release (v26.2.0+plus.11.1). To try a beta when one is in testing, see [Switch to the beta and back](#switch-to-the-beta-and-back).

![The Install from URL tab of the Extensions tab](https://i.imgur.com/qaXtoI6.png)

(Screenshot and steps adapted from the instructions of [Mikubill/sd-webui-controlnet](https://github.com/Mikubill/sd-webui-controlnet).)

The first start takes a little longer: ADetailer downloads its built-in detectors from Hugging Face (and, if you installed with git, the Python packages it needs), so the WebUI needs an internet connection that time. The MediaPipe detectors download their two small model files the first time you use one of them, which needs an internet connection too. Then an **ADetailer** panel appears in txt2img and img2img: see [Quick start](#quick-start).

The steps are the same on AUTOMATIC1111, Forge, Forge Neo and reForge. They are tested on AUTOMATIC1111 1.10 and Forge Neo.

If you prefer git, open a terminal in the WebUI's `extensions` folder, run this command and restart the WebUI:

```bash
git clone https://github.com/xXIlRizzoXx/adetailer-ultimate.git
```

### Update

- **From the WebUI:** open Extensions → Installed, click **Check for updates**, then **Apply and restart UI** (called **Apply and quit** when the WebUI cannot restart itself; then start it again). This updates the version you are on: the stable release, or the beta if you switched to it.
- **With git:** open a terminal in the extension's folder and run `git pull`, then restart the WebUI. On the beta you can also run the two beta commands of the next section again; they also work when `git pull` stops with an error.

Updating keeps your presets and remembered settings (see [Your data](#your-data)). To check which version you have, open the ADetailer panel (this switches ADetailer on; close it again if you do not want it). The badge at its top right shows the version, for example `ADetailer Ultimate · v26.2.0+plus.11.1`, followed by a short code of the exact build.

### Switch to the beta and back

The beta is the next version while it is being tested. Right now no beta is in testing: the `beta` branch holds the same version as the stable release, v26.2.0+plus.11.1, until the next beta starts there. Switching uses git, the same tool the WebUI uses to install extensions. It works for a copy installed with **Install from URL** or `git clone`, not for a ZIP file downloaded from the Releases page, and it needs a terminal where the `git` command works.

1. Open a terminal in the extension's folder: the folder you installed it in, usually `extensions/adetailer-ultimate` inside your WebUI folder. On Windows: open the folder in File Explorer, click the address bar, type `cmd` and press Enter.
2. Run these two commands:

   ```bash
   git fetch origin
   git checkout -B beta origin/beta
   ```

3. Restart the WebUI.

To go back t