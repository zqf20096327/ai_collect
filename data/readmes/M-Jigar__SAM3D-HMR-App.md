<h1 align="center">SAM3D Human Mesh Recovery | Desktop App</h1>

<!-- Quick Links -->
<p align="center">
  <a href="#buy"><strong>Buy</strong></a> ·
  <a href="#features">Features</a> ·
  <a href="docs/SAMPLES.md">Samples</a> ·
  <a href="#before-you-buy">Before You Buy</a> ·
  <a href="#installation">Installation</a> ·
  <a href="#usage">Usage</a> ·
  <a href="LICENSE">License</a> ·
  <a href="docs/PATCH_NOTES.md">Patch Notes</a> ·
  <a href="docs/SETTINGS_DOC.md">Settings</a>
</p>

<!-- Badges -->
<p align="center">
  <a href="#requirements--compatibility"><img alt="Platform: Windows 10 / 11 x64" src="https://img.shields.io/badge/platform-Windows%2010%20%2F%2011%20x64-blue?style=flat-square&labelColor=black"></a>
  <a href="#requirements--compatibility"><img alt="NVIDIA GPU with 8 GB VRAM" src="https://img.shields.io/badge/NVIDIA%20GPU-8%20GB%20VRAM-blue?style=flat-square&labelColor=black&logo=nvidia&logoColor=white"></a>
  <a href="LICENSE"><img alt="License: EULA" src="https://img.shields.io/badge/license-EULA-blue?style=flat-square&labelColor=black"></a>
  <br>
  <!-- <a href="#requirements--compatibility"><img alt="Blender 4.2+" src="https://img.shields.io/badge/Blender-4.2%2B-blue?style=flat-square&labelColor=black&logo=blender&logoColor=white"></a>
  <a href="#requirements--compatibility"><img alt="Cinema 4D 2023+" src="https://img.shields.io/badge/Cinema%204D-2023%2B-blue?style=flat-square&labelColor=black&logo=cinema4d&logoColor=white"></a>
  <a href="#requirements--compatibility"><img alt="Daz Studio 6 with Genesis 8, 8.1 and 9" src="https://img.shields.io/badge/Daz%20Studio-6%20%C2%B7%20Genesis%208%20%2F%208.1%20%2F%209-blue?style=flat-square&labelColor=black"></a> -->
</p>

<br>

<!-- Logotype -->
<p align="center">
  <img src="docs/images/sam3d-hmr_logotype_vertical.png" alt="UI" width=300/>
  <!-- <img src="docs/images/sam3d-hmr_logotype.png" alt="UI" height=65/> -->
</p>

<!-- Desc -->
<p align="center">
  A Windows dekstop app/wrapper based on <a href="https://github.com/facebookresearch/sam-3d-body"> Meta's SAM3D Body</a> for image to 3D posed human mesh. Ideal for fast concept work or quickly generating posed humans.
  <br>
  <strong>Export rig, mesh and a calibrated camera to GLB, Blender, Cinema 4D or transfer pose to Genesis 8/9 figures in Daz Studio 6.</strong>
</p>

<!-- DCC -->
<h4 align="center">EXPORT TO</h4>
<p align="center">
  <img src="docs/images/glTF_500px_June16.png" alt="glTF" height="32"/>
  &nbsp;&nbsp;&nbsp;&nbsp;
  <img src="docs/images/blender_logo_white_text.png" alt="Blender" height="32"/>
  &nbsp;&nbsp;&nbsp;&nbsp;
  <img src="docs/images/c4d_classic_stacked_over-dark.png" alt="Cinema 4D" height="28"/>
  &nbsp;&nbsp;&nbsp;&nbsp;
  <img src="docs/images/daz3d_logotype.png" alt="Daz3D" height="32"/>
</p>

---

<br>
<a id="buy"></a>
<!-- UI Images -->
<p align="center">
  <img src="docs/images/ui_merged.png" alt="UI" width=1000/>
</p>

<br>
<!-- Call to Action Buttons -->
<p align="center">
  <a href="https://payhip.com/b/ZJn91"><img alt="Get it on" src="https://img.shields.io/badge/Get%20it%20on-black?style=for-the-badge" width="132"><img alt="Payhip" src="https://img.shields.io/badge/Payhip-5C6AC4?style=for-the-badge&logo=payhip&logoColor=white" width="135"></a>
  &nbsp;
  <a href="https://oblvyn.gumroad.com/l/sam3d-hmr-app"><img alt="Get it on" src="https://img.shields.io/badge/Get%20it%20on-black?style=for-the-badge" width="132"><img alt="Gumroad" src="https://img.shields.io/badge/Gumroad-FF90E8?style=for-the-badge&logo=gumroad&logoColor=black" width="158"></a>
</p>
<br>

---
[Meta's SAM3D Body](https://github.com/facebookresearch/sam-3d-body) is primarily for robotics and biomechanics, but I realised it works so well even for artistic uses like quickly blocking out character poses or populating background subjects in visual novel renders.

To make it accessible for 3D artists without dealing with all the python and technicall stuff, I packed the entire setup into a single "Auto Setup" button with equally simple one click exports to Daz Studio (Genesis 8 & 9), blender, and c4d. 

Pose transfer to Genesis figure stays faithful to SAM3D's output, so any minor inaccuracy comes down to the SAM3D's current limits.

Image to pose is already good enough for its purpose. Except intersecting limbs in Daz due to different bone lengths from generated [MHR (Momentum Human Rig)](https://arxiv.org/html/2511.15586v3) and feet accuracy in some poses, both are just minor adjustments though as fingers are close to perfection.

Future roadmap involves exploring possibilities of retargeting to Mixamo/Rigify (or other standard skeletons) and video to animated rig. All future updates are free.

SAM3D Body can also be accessed in many ways like via ComfyUI setups or it's [official web interface](https://aidemos.meta.com/segment-anything/editor/convert-body-to-3d) but I couldn't find any desktop app solution for it and the web interface only provides mesh with no rig or camera (atleast when I started making this).

<br>

<a id="unsigned-exe-note"></a>

> [!IMPORTANT]
> The .exe is not code-signed. Code-signing certificates are costly for a small indie app, so **Windows SmartScreen or Smart App Control will show "Windows protected your PC" or may block the installer or app from running at all.**
>
> This is completely fine, Smart App Control is a very wrongly implemented feature by Windows. It blocks any app under the "untrusted publisher" label. **I recommend turning it off via `Windows Security > App & Browser Control > Smart App Control settings > Off`**, for this app and in general too. They're killing the incentive among indie devs to make and distribute desktop apps through of this feature.
>
> I am a 3D artist myself and am not here to exploit anyone. You can always reach out to me via my social links in profile or [HERE](https://bio.site/oblvyn).

<br>

<!-- GIFs -->
<!-- <p align="center">
  <img src="docs/images/clip_blender_gif.gif" alt="Sample" width="256"/>
  &nbsp;&nbsp;
  <img src="docs/images/clip_blender_gif.gif" alt="Sample" width="256"/>
  &nbsp;&nbsp;
  <img src="docs/images/clip_blender_gif.gif" alt="Sample" width="256"/>
</p> -->
<table align="center">
  <tr>
    <td align="center">
      <img src="docs/images/clip_blender_gif.gif" alt="Blender GIF"/><br/>
      <sub>Blender</sub>
    </td>
    <td align="center">
      <img src="docs/images/clip_c4d_gif.gif" alt="C4D GIF"/><br/>
      <sub>Cinema 4D</sub>
    </td>
    <td align="center">
      <img src="docs/images/clip_daz_gif.gif" alt="Daz GIF"/><br/>
      <sub>Daz Studio 6</b></sub>
    </td>
  </tr>
</table>

<!-- Sample Images -->
<p align="center">
  <img src="docs/images/real_sample.jpg" alt="Sample"/>

  <img src="docs/images/sketch_sample.jpg" alt="Sample"/>
</p>

<h3 align="center">
  <a href="docs/SAMPLES.md">View All Samples</a>
</h3>


# Features

- Runs completely local on your NVIDIA GPU.

- Sets up all dependencies in one click. *(No Python or Node.js needed. Everything is bundled or downloads automatically!)*

- **Direct export options to Blender, Cinema 4D or pose transfer to selected Genesis 8/9 figure in Daz Studio 6.**

- No AI credits or subscription hassle, only a one-time purchase fee.

- Free access to all future updates.

- Custom designed Teenage Engineering/Dieter Rams inspired UI, because the internet has enough AI-slop dashboards.

<br>

# Requirements & Compatibility 

**System Requirements:**

- Windows 10/11 64-bit.
- NVIDIA GPU with about 8 GB of VRAM (GTX 900 to RTX 50 series) and a recent driver. *(No AMD GPU, as CUDA doesn't work on it)*
- Disk space: about 1 GB for the app plus the dependencies download. *(approx. 10 GB)*
- Internet, only for Auto Setup and the update check at startup *(can be turned off in Settings)*.

**DCC Compatibility:**

- Blender 4.2 LTS or newer.
- Cinema 4D 2023 or newer.
- Daz Studio 6 only (not 4.x) with Genesis 8, 8.1 and 9.

<br>

# Installation

1. Download the latest version's installer from your product page.
1. Run the installer. *(No admin rights needed, it installs for your Windows user only)*
1. Choose a folder with about 10 GB free. Auto Setup downloads the AI models and PyTorch into it.
1. Start SAM3D-HMR from the Start menu or using exe.

> [!IMPORTANT]
> **Windows SmartScreen or Smart App Control will show "Windows protected your PC" or may block the installer or app from running at all.**
>
> Please read the [Unsigned Executable Note](#unsigned-exe-note) for why it happens and how to avoid this.

### Updating:

When a new version is out, the app tells you at startup.

1. Close SAM3D-HMR.
1. Download the new version's installer from your purchase page and run it.

It updates the app in its folder. Your settings, the downloaded models and PyTorch stay, so you don't need Auto Setup again. If a DCC plugin changed, the app tells you to install it again.

### Uninstalling:

`Windows Settings > Apps > Installed apps > SAM3D-HMR > Uninstall`. <br>
It asks whether to also delete the downloaded files (about 9 GB) and your settings.

<br>

# Usage

1. On first launch the app offers to run **Auto Setup**, which sets up PyTorch, the models and the SAM3D backend. Click **Yes**. It downloads ~6.4 GB *(~9 GB on disk)* into the app's folder, so wait while it finishes. *(If you skip it, you can run Auto Setup from Settings later.)*
1. Drag-drop or browse image(s) with a human in it. *(multiple humans not supported yet)*
1. Choose destination.
1. Run.

**Blender & C4D**:

1. Install plugin.
1. Restart the DCC. (for Blender, enable add-on from `Preferences > Add-ons`)
1. Hit Run.

**Daz**: *(One image per run, only the pose and camera are transferred.)*

1. Install plugin.
1. Hit Run.
1. Select a figure, then run the `Apply SAM3D` script from the Content Library's Scripts folder or wherever you installed the plugin.

Images are processed one after another. The AI models stay loaded between images and runs. <br>
**If you move the app folder, you will have to install the plugins again.**

<br>

# Before You Buy

- The installer and app `.exe` are unsigned, refer to [Unsigned Executable Note](#unsigned-exe-note) for more info.

- Outputs are rough estimation based on trained AI models.

- Extreme close-up shots or images with flat backdrop and no props leads to not enough tracking points for camera and will induce a slight lean to the figure. Basically it negatively affects the overall accuracy of output, be it camera or pose.

- **Output For Blender & C4D:**

    - It will be an untextured body-model mesh, with no clothes or hair.
    - A 127-joint [MHR (Momentum Human Rig)](https://github.com/facebookresearch/MHR), not Mixamo or Rigify.
    - Pose-corrective shape keys and `SAM3D_BodyShape`.
    - The rig is meant for small pose tweaks. You can animate it, but not for highly detailed animations.

- **Output For Daz:**

    - The app works in transfer mode.
    - It will retarget the generated [MHR](https://github.com/facebookresearch/MHR) to the selected Genesis figure's skeleton and match the pose as accurately as possible.
    - If `CAMERA + BG` is checked it will still send the calibrated camera but the Genesis figure won't match the source silhouette, obviously.

- **Batch Processing**: 
  
  App supports processing multiple input images for glb, blender and c4d export only. Due to the limitation of Daz Studio 6, Daz export requires user to run the 'Apply SAM3D' script (installed by this app) to complete the the import process for each generation.

> [!NOTE]
> Pose corrective morphs are applied by default. (Not for Daz)<br>
> If you want to drastically change the pose, set their values to 0 in your DCC or turn-off the [Apply Pose Corrective Morphs](./docs/SETTINGS_DOC.md#apply-pose-corrective-morphs) checkbox in app settings for future exports.<br>
> Or else the figure will look weird with those morphs active.

- **NVIDIA GPU Only:** SAM3D runs on CUDA only, so an NVIDIA GPU with at least 8 GB VRAM is required.

- **WebView2 (Windows 10):**

  The app's window is drawn by Microsoft Edge WebView2 Runtime. Windows 11 includes it, but some Windows 10 PCs don't have it.

  If it's missing, the app tells you at startup and offers to download Microsoft's installer. Run it, then start SAM3D-HMR again.

- **Load & Process Time:**

  - Since it runs locally the app has to load models onto GPU so the first RUN after starting the app loads SAM3D and the camera estimation models, which takes about 10–45 seconds. It's slower when the app is on a hard drive, and the very first run after Auto Setup can take a few minutes.
  - After that the models stay loaded, so each image takes about 3–10 seconds depending on GPU power.
  - After 10 minutes without a run, the models are unloaded to free the GPU's memory, so the next RUN loads them again.

> [!NOTE]
> **Mentioned timings are measured on an WD-SN770 NVMe and RTX 3060 Ti, if you have better hardware it will be much faster.**

### Possible Updates:

- **Human Detector:** Currently detects only one human in the image because no ViTDet or any other human detector is implemented yet. so the app uses the whole image as the bounding box. On using image with multiple humans in it, a random person will be selected.

- **Facial Expressions**: Nothing is implemented for it currently, SAM3D Body doesn't provide anything but MHR has support for FACS-based facial expression system so I can potentially do something about it. Haven't looked deeper in to yet. 

- **Video to Animated Rig**: The main scope of this project was to wrap sam3d body (the core, which is image only) into a more user-friendly experience.<br>
Technically you can do some workarounds and achieve animated rig even with image processing but the output won't be clean.<br>
Processing videos is strong potential but it will involve going outside of sam3d body and there are not many legal options to implement them into this unified wrapper, yet. If I find one I will definitely implement it.

- **Supported Image Formats:** jpg, png, webp, bmp, tif. Will be extended upon user's request.

- **Dropping Images From Other Apps**: Images dragged from sources which are not on disk (like browser or from other apps) don't work yet.

<br>
<br>
<!-- Call to Action Buttons -->
<p align="center">
  <a href="https://payhip.com/b/ZJn91"><img alt="Get it on" src="https://img.shields.io/badge/Get%20it%20on-black?style=for-the-badge" width="132"><img alt="Payhip" src="https://img.shields.io/badge/Payhip-5C6AC4?style=for-the-badge&logo=payhip&logoColor=white" width="135"></a>
  &nbsp;
  <a href="https://oblvyn.gumroad.com/l/sam3d-hmr-app"><img alt="Get it on" src="https://img.shields.io/badge/Get%20it%20on-black?style=for-the-badge" width="132"><img alt="Gumroad" src="https://img.shields.io/badge/Gumroad-FF90E8?style=for-the-badge&logo=gumroad&logoColor=black" width="158"></a>
</p>
<br>

# Refund policy

I provide a 7-day compatibility refund policy.

All features, requirements and limitations have been clearly stated beforehand.
To prevent lazy refunds and using the app for free,
I can only offer a refund if the app or plugins completely refuses to run on your system even after meeting requirements and only after you have requested support to inspect and troubleshoot the issues.


