<p align="center"><img src="docs/media/eg-mark.png" width="72" alt="ExperimentGuard icon"></p>

# ExperimentGuard

[简体中文](README.zh-CN.md) · [Windows downloads](https://github.com/Hakuboku5555/ComfyUI-ExperimentGuard/releases) · [User guide](docs/user-guide.md)

**ComfyUI Workflow Diff & Experiment Validation**. An independent, unofficial desktop app, not a ComfyUI custom node. Drop in the before and after workflows, choose what may or must change, and see exactly why the comparison passes or fails.

Say you want to compare two seeds. Seed `42 → 43` is expected; an unnoticed CFG change from `7 → 8` makes that a different experiment. ExperimentGuard flags the extra change on the KSampler node. No image generation needed.

## Get the Windows app

1. Open [Releases](https://github.com/Hakuboku5555/ComfyUI-ExperimentGuard/releases). For **v0.1.0-beta.1**, the desktop file is `ExperimentGuard-0.1.0b1-windows-x64.zip`, not GitHub’s “Source code (zip)”. If no release is listed, the download is not public yet.
2. Check the ZIP against that release’s `SHA256SUMS.txt` ([how](docs/user-guide.md#check-your-download)); the current main branch may contain later fixes. Then **extract the entire folder**. Leave `_internal` beside `ExperimentGuard.exe` and double-click the EXE.
3. On first launch, review the [terms for the bundled Microsoft components](docs/release/MICROSOFT-COMPONENT-TERMS.txt). Accept to run the Windows binary or decline to exit. These terms do not apply to the project’s MIT code or Qt’s LGPL rights.

The portable beta targets **Windows 11 x64** and includes its own Python and Qt. It is unsigned; keep Windows security protections on. Keep your reports outside the app folder so you can replace or roll back the app without touching them.

## Try it in three minutes

1. Click **Try a sample**. It loads two synthetic workflows and a rule: KSampler **#5 → Random seed** is allowed to change and **must** change.
2. The sample runs a check immediately. **PASS** means the seed changed from 42 to 43 and no other change broke the rule. In **Node diagram**, select KSampler for the original and experimental values.
3. To see a **FAIL**, replace B with [the sample that also changes CFG](examples/api_seed_43_cfg_8.json), retain the [seed-only rule](examples/seed_only.rules.json), and click **Run check**. The seed is allowed; the CFG change is not.
4. Choose **Export report…** to keep the result as offline HTML and JSON. **Report history** lets you reopen the recorded result later without the original workflows.

![Seed-only check passing, then an unexpected CFG change failing in ExperimentGuard](docs/media/demo.gif)

[View the PASS](docs/media/pass.png) · [Inspect the FAIL](docs/media/fail.png) · [See report history in Chinese (cropped)](docs/media/history-zh.png)  
The walkthrough uses synthetic inputs. You can switch between English and 简体中文 in the app.

## Check your own experiment

- **Already have the two output images?** Drag the original ComfyUI PNG to A and the experimental PNG to B. Each must still contain its API `prompt` metadata; screenshots and re-saved images often do not.
- **Starting from the canvas?** In ComfyUI choose **File → Export (API)** before and after your edit. Use those JSON files, not ordinary canvas exports. You can also compare an API JSON with a qualifying PNG.
- **Choose the rule.** Tick **Allow** for inputs that may change and **Require** for inputs that must. Leave everything else unchecked. The node diagram and list show which node, prompt, seed, model setting or connection changed, with A/B values.

## What a PASS tells you

PASS means the **recorded workflow changes** fit your rules. It does not certify model weights, the software environment, workflow execution or identical output pixels. Nodes are matched by ID, not by visual similarity; links and complex values cannot be approved as simple parameters.

Inputs stay on your computer. The app does not run ComfyUI, upload files, or fetch models. Exported reports retain actual changed values, including prompt text, filenames or paths you put in a workflow. Read them before sharing.

## More

- [User guide: inputs, rules, report history and troubleshooting](docs/user-guide.md)
- [Source setup, CLI, tests and builds](docs/development.md) · [Changelog](CHANGELOG.md)
- [Contributing](CONTRIBUTING.md) · [Security](SECURITY.md)
- [Project license: MIT](LICENSE) · [Third-party notices](THIRD_PARTY_NOTICES.md) · [Windows redistribution and source access](docs/distribution.md)
