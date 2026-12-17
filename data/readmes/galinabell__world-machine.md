<h1 align="center">World Machine - Procedural Terrain Generation for Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Active-3fb950?style=flat" alt="Status Active">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-0969da?style=flat&logo=windows&logoColor=white" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-8957e5?style=flat" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-166534?style=flat" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-2026-3fb950?style=flat" alt="Version 2026"></p>

<p align="center"><i>World Machine - terrain generation, procedural erosion, node-based landscape, heightmap export</i></p>

<p align="center"><img src="./assets/cover.png" alt="World Machine on Windows, reference page banner" width="100%"></p>

<h2 align="center">💻 Get Started on Windows</h2>

<p align="center">
  <a href="https://galinabell.github.io/world-machine/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## About World Machine

World Machine is a terrain generation application from QuadSpinner that combines procedural erosion simulation with a node-based workflow. Environment artists and game studios use it to build detailed landscapes and export heightmaps and color maps for engines and DCC tools.

## Requirements

| Spec | Minimum | Recommended |
|---|---|---|
| OS | Windows 10 64-bit | Windows 11 64-bit |
| CPU | Quad-core 2.5 GHz | 8-core 3.5 GHz or faster |
| RAM | 8 GB | 32 GB |
| GPU | OpenGL 3.3 capable | Dedicated GPU with 4 GB VRAM |
| Storage | 2 GB free space | SSD with 20 GB free for project caches |
| Resolution | 1920x1080 output cap | 8192x8192 or higher build resolution |

## Recipes

### Recipe 1: Build a basic eroded mountain range

Start from a fresh project and produce an eroded heightfield.

1. Drop a **Perlin Noise** device into the workspace and set the scale to roughly 2000 meters.
2. Add a **Ridge** device downstream and tune the ridge width until ridgelines read clearly.
3. Connect the output into an **Erosion** device, choose the *Thermal* and *Hydraulic* presets, and raise the erosion duration.
4. Route the eroded result into a **Height Output** and press **Build** to render at your chosen resolution.

**Gotcha:** Erosion cost scales with resolution, so preview at 512x512 before committing to a full 4K build.

### Recipe 2: Mask erosion to selected slopes only
​
Keep flat valley floors untouched while eroding steep faces.

1. Add a **Slope Selector** device and feed it the same terrain the erosion uses.
2. Set the slope band to capture only angles above about 25 degrees.
3. Open the **Erosion** device and connect the selector into its mask input.
4. Rebuild and compare the masked result against the unmasked preview.
​
**Gotcha:** Slope values are computed in world units, so changing terrain scale shifts the selection band.

### Recipe 3: Export a heightmap for Unreal Engine

Produce a 16-bit heightmap sized for an Unreal landscape import.

1. Set the **Height Output** resolution to 505, 1009, or 2017 to match Unreal landscape sizes.
2. Choose 16-bit RAW or PNG in the output format dropdown and confirm the byte order setting.
3. Set the height range in the output device to match your intended world Z scale.
4. Press **Build** and save the file into your project's Content folder.
​
**Gotcha:** Unreal expects the heightmap to be square and power-of-two plus one, or the import fails silently.

### Recipe 4: Create a flow map for material blending

Generate a flow or deposition map to drive erosion-aware shaders.

1. Add a **Flow Map** or **Deposition Map** device after your erosion node.
2. Select the output channel and set the map range to normalize 0 to 1.
3. Feed the map into a **Colorizer** if you need to inspect values visually.
4. Add a second **Output** device, point it at the map, and build.

**Gotcha:** Flow maps only carry meaningful data where erosion actually ran, so mask out uneroded regions.

### Recipe 5: Combine two terrain features with a blend

Merge a plateau shape into an existing mountain layout.

1. Build the plateau branch from a **Shape** device set to a polygon or terrace profile.
2. Add a **Combiner** device set to *Blend* and connect both terrain branches.
3. Draw a **Mask Painter** or route a **Slope Selector** into the combiner mask input.
4. Adjust blend amount and rebuild the combined result.

**Gotcha:** Mixing branches with different resolutions forces resampling and softens crisp edges.

### Recipe 6: Save and reuse a device group as a macro

Package a finished erosion chain so you can drop it into later projects.

1. Select the devices in the chain and press **Ctrl+G** to group them.
2. Right-click the group and choose **Create Macro** from the context menu.
3. Name the macro, expose the parameters you want editable, and save it to the macro library.
4. Open a new project and drag the macro from the library panel onto the workspace.

**Gotcha:** Exposed parameters keep their original units, so document any values tied to a specific world scale.

## FAQ

### Why does my build take so long at high resolution?

Erosion simulation is the dominant cost, and it runs per pixel at output resolution. Lower the preview resolution and reduce erosion duration while iterating, then raise both for the final build.

### Can World Machine import an existing heightmap?

Yes. Add a **File Input** device and point it at a supported format such as RAW, PNG, or TIFF. Set the bit depth and byte order explicitly, because a wrong setting produces scrambled terrain.

### What resolution should I use for game terrain?

Match the export resolution to your target engine's landscape grid, such as 1009 or 2017 for Unreal. Building larger than the engine supports wastes memory and build time without gaining detail in game.

### How do I handle the license on a shared workstation?

World Machine licensing is per seat and tied to the machine it activates on. Coordinate with your studio's license administrator before moving an install or activating on a second machine.

## Notes
​
World Machine is a product of QuadSpinner. Windows is a trademark of Microsoft Corporation. All product names and trademarks referenced here belong to their respective owners. Recipe steps reflect typical interface layouts and may shift slightly between major versions.

<!-- m:ba630a6693 -->

