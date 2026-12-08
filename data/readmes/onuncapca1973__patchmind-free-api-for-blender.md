<p align="center"><img src="docs/banner.png" alt="Patchmind banner" width="100%"></p>

<h1 align="center">Patchmind</h1>

<p align="center"><b>Free AI for Blender that edits only what you select.</b><br>
Draw a rectangle, pick a few faces or click one object, describe the change, and Patchmind rewrites just that part: new texture, new material, sculpted detail or a swapped piece of clothing. Everything outside your selection stays exactly as it was. No API key, no account, no setup.</p>

<p align="center">
<img src="docs/badges/blender.svg" alt="Blender 4.2+">
<img src="docs/badges/platform.svg" alt="Windows x64">
<img src="docs/badges/license.svg" alt="License">
<img src="docs/badges/built-by.svg" alt="Built by Patchmind">
<img src="docs/badges/free-api.svg" alt="Free API included">
<img src="docs/badges/no-key.svg" alt="No API key needed">
</p>

<p align="center"><a href="../../releases/latest"><img src="docs/badges/download.svg" alt="Download" height="56"></a></p>

<p align="center">
<a href="#install-and-create">Install</a> ·
<a href="#what-patchmind-does">What it does</a> ·
<a href="#three-ways-to-select">Selection modes</a> ·
<a href="#features">Features</a> ·
<a href="#screenshots">Screenshots</a> ·
<a href="#your-first-edit">First edit</a> ·
<a href="#studio-window">Studio window</a> ·
<a href="#panel-settings">Settings</a> ·
<a href="#faq">FAQ</a> ·
<a href="#how-it-works-inside">How it works</a>
</p>

---

## Install and create

1. Download `patchmind-free-api-for-blender.zip` from [Releases](../../releases/latest). Keep it as a ZIP, there is no need to unzip it.
2. In Blender, open **Edit → Preferences → Get Extensions → menu (˅) → Install from Disk**.
3. Select the ZIP, enable **Patchmind**, then open **3D Viewport → N → Patchmind**.
4. Pick a selection mode at the top of the tab: **Region** (draw a rectangle in the viewport), **Part** (use the faces you selected in Edit Mode) or **Object** (the active object). The free service is already connected, so there is nothing to fill in.
5. Type what should change, for example *"moss in the brick joints and a few hairline cracks"*, and press **Patch Selection**. Or click **Open Studio** to work in the larger side-by-side window.

The release bundle targets Windows x64 with Blender 4.2 or later. Keep an internet connection while generating: the AI runs on the free hosted service, and only the selected area is sent.

---

## What Patchmind does

Most AI tools for 3D treat the whole picture as one thing. You ask for a change, and the tool repaints everything, including the parts you were happy with. Patchmind works the other way round. It starts from **your selection** and treats everything else as locked.

- Mark a rectangle on a brick wall, and only that patch gets weathered with moss and cracks, blended softly into the bricks around it.
- Select the faces of a character's fingertip in Edit Mode, ask for a small wart, and the sculpted bump appears on those faces only. The rest of the hand keeps every vertex where it was.
- Click a jacket on a mannequin and ask for quilted cognac leather with brass buttons. The jacket gets a new material, new surface relief and, if you allow it, new geometry details, while the mannequin, the stand and the room stay untouched.

All of this lives in one add-on panel in the 3D Viewport sidebar. When you need more room to compare results, a separate **Studio** window opens with a large before and after view, variations and the full edit history.

The AI service is included and free. You do not paste keys, create accounts or choose billing plans. Install the ZIP and start editing.

### Who it is for

- **Environment artists** who want to break up repeating textures with local wear, dirt, moss, stains or damage exactly where the camera looks.
- **Character and prop artists** who need quick surface detail on one part: scars, stitches, wrinkles, rivets, engravings or a wart on a finger.
- **Product and fashion visualisers** who show the same model in several materials, fabrics and colourways without rebuilding the scene.
- **Game developers** who need fast texture variants of one asset for different levels or factions.
- **Students and hobbyists** who want strong results from a short sentence and do not want to manage API keys or paid accounts.

---

## Three ways to select

| Mode | How you select | Best for |
|---|---|---|
| **Region** | Drag a rectangle, lasso or soft brush stroke directly over the viewport | Patches on large surfaces: walls, floors, terrain, cloth panels |
| **Part** | Select faces in Edit Mode as usual, then switch back to the Patchmind tab | Exact anatomical or mechanical parts: a finger, a collar, a handle, a door |
| **Object** | Make an object active, or select several objects | Swapping a whole item's look: a jacket, a sofa, a car body, a vase |

Each mode feeds the same edit engine, so you can mix them freely. A typical session might use **Object** to restyle a jacket, then **Part** to add worn edges on its cuffs, then **Region** to put a small stain near a pocket.

The mask edge can be **hard** for crisp mechanical parts or **feathered** (0 to 64 px) so the new detail fades into the existing surface without a visible seam.

---

## Features

### Region and part editing
- **Rectangle, lasso and brush masks** drawn straight over the viewport, with feather, grow and shrink controls.
- **Face selection masks** taken from Edit Mode, with an option to include a ring of neighbouring faces for smooth blending.
- **Mask preview** in amber over the viewport, so you always see what will be changed before you press the button.
- **Protect areas**: paint a second mask to keep eyes, logos, labels or seams from ever being touched.

### What the AI can change
- **Retexture**: new base colour, roughness and normal detail painted into the selected area only.
- **Restyle material**: switch the selected part to a different material family, such as knit to leather, wood to painted metal or plaster to brick, with matching PBR maps.
- **Sculpt detail**: add or remove relief such as warts, scars, rivets, cracks, embossing, fluting or wrinkles as real displacement on the selected faces.
- **Replace part**: generate new geometry details for the selection, for example lapels, buttons, pockets or straps, kept as a separate, editable mesh.
- **Clean up**: remove stains, seams, stretched pixels or unwanted text from a texture region.

### Non-destructive by design
- Every patch is stored as its own **edit layer** with its mask, prompt, seed and settings.
- Layers can be hidden, reordered, faded with an opacity slider or removed at any time; the original material and mesh are never overwritten.
- **Bake down** merges chosen layers into clean image textures when you are ready to export.
- Full **undo** support: each accepted patch is one normal undo step.

### Results you can choose from
- Generate **1 to 4 variations** per request and pick the best one.
- **Retry with the same mask** and a tweaked sentence, or lock the seed to make small, controlled changes.
- **Reference image**: drop in a photo or swatch to guide colour and texture.
- **Style memory**: Patchmind remembers your recent material words and offers them as one-click chips.

### Studio window
- A separate, resizable window with a large **before and after slider**.
- Variation strip, prompt history and the full layer stack in one place.
- Works on a second monitor while the main viewport stays free for modelling.

### Free hosted AI, no keys
- Connected out of the box to the free Patchmind service: no API key, no sign-up, no card.
- Only the selected region, its depth and normals and your sentence are sent. The rest of the scene stays on your computer.
- A small queue indicator shows when your request starts and how long it is expected to take.

---

## Screenshots

<p align="center"><img src="docs/01-region-on-wall.png" alt="Drawing a region on a brick wall in the viewport" width="100%"></p>
<p align="center"><i>Region mode: a feathered rectangle on the wall, the prompt and the Patch Selection button in the Patchmind tab.</i></p>

<p align="center"><img src="docs/02-wall-patched.png" alt="The patched wall with variations" width="100%"></p>
<p align="center"><i>The result blends into the bricks around it. Three variations are ready to compare; the rest of the scene is untouched.</i></p>

<p align="center"><img src="docs/03-object-jacket-swap.png" alt="Object mode replacing the jacket material" width="100%"></p>
<p align="center"><i>Object mode: the knitted jacket becomes quilted leather with brass buttons, while the mannequin and room stay the same.</i></p>

<p align="center"><img src="docs/04-studio-window.png" alt="Studio window with before and after slider" width="100%"></p>
<p align="center"><i>Studio window: before and after slider, variations, prompt history and the edit layer stack.</i></p>

<p align="center"><img src="docs/05-sculpt-detail.png" alt="Sculpt detail on selected faces of a vase" width="100%"></p>
<p align="center"><i>Part mode with Sculpt detail: fluting is added only to the selected band of faces on the vase.</i></p>

<p align="center"><img src="docs/06-free-service-settings.png" alt="Add-on preferences with the free service" width="100%"></p>
<p align="center"><i>Preferences: the free service is connected with no key, plus quality, privacy and cache options.</i></p>

---

## Your first edit

1. Open any scene with a textured object, or add a plane and give it a simple material.
2. Press **N** in the 3D Viewport and open the **Patchmind** tab.
3. Choose **Region**, click **Draw Region** and drag a rectangle over the area you want to change. Adjust **Feather** if you want a softer edge.
4. Choose an action: **Retexture** is a good start.
5. Type a short sentence: *"old paint peeling off, rust showing underneath"*.
6. Set **Variations** to 3 and press **Patch Selection**.
7. When the results arrive, click each thumbnail to preview it in the viewport. Press **Accept** on the one you like.
8. The patch appears as a new layer under **Edit Layers**. Hide it, fade it or delete it whenever you like.

### Editing one part of a mesh

1. Select the object and press **Tab** for Edit Mode.
2. Select the faces of the part you want to change, for example the tip of a finger.
3. Go back to the **Patchmind** tab and choose **Part**. The face count appears next to the mode name.
4. Pick **Sculpt detail**, type *"a small rounded wart with slightly rough skin"* and press **Patch Selection**.
5. The new relief is written to a separate shape layer limited to those faces, so you can dial its strength from 0 to 100 percent.

### Swapping a whole item

1. Click the object, for example a jacket.
2. Choose **Object** and the **Restyle material** action. Turn on **Allow geometry** if new buttons, seams or pockets may be added.
3. Type *"quilted cognac leather, brass buttons"* and press **Patch Selection**.
4. Compare the variations in the viewport or in the Studio window and accept one.

---

## Studio window

Click **Open Studio** at the bottom of the Patchmind tab. The Studio opens as its own window that you can move to a second monitor.

- **Before and after**: drag the slider across the large preview to compare the original with the selected variation.
- **Variations**: thumbnails of every result for the current request, with seed and time.
- **History**: every prompt you sent for this object, so you can repeat or branch from an earlier one.
- **Layers**: the same edit layer stack as in the sidebar, with opacity, visibility and order.
- **Send to viewport**: apply the chosen variation and close the Studio, or keep it open while you continue modelling.

---

## Panel settings

| Setting | What it does |
|---|---|
| **Mode** | Region, Part or Object selection. |
| **Action** | Retexture, Restyle material, Sculpt detail, Replace part or Clean up. |
| **Prompt** | A short sentence describing the change. |
| **Avoid** | Optional words for what should not appear, for example *"text, logos"*. |
| **Feather** | Soft edge of the mask in pixels (0 to 64). |
| **Strength** | How far the result may move from the original surface (10 to 100 percent). |
| **Variations** | Number of results per request (1 to 4). |
| **Resolution** | Patch texture size: 1K, 2K or 4K. |
| **Seed** | Random or locked, for controlled retries. |
| **Allow geometry** | Lets Replace part and Restyle material add separate mesh details. |
| **Keep UVs** | Prevents any change to the object's UV layout. |
| **Protect mask** | Areas that are never changed, even if they are inside the selection. |

Preferences (Edit → Preferences → Add-ons → Patchmind) hold the service status, default quality, cache folder and privacy options.

---

## FAQ

**Do I need an API key or an account?**
No. Patchmind is connected to its free hosted service from the first launch. There is no key field to fill in.

**Is it really free?**
Yes. The service has a fair-use queue: at busy times your request may wait a few seconds before it starts. The panel shows your place in the queue.

**Will it change parts I did not select?**
No. The selection mask decides which pixels and vertices may change. Everything else is locked, and a protect mask can lock extra areas inside the selection.

**Does it overwrite my original textures?**
No. Each patch is a separate edit layer. Your original images and mesh stay untouched until you choose to bake layers down.

**What is sent to the service?**
Only the selected region as an image, its depth and normal passes and your prompt. The .blend file, other objects and your file names are not sent.

**Can it sculpt real geometry, not just paint?**
Yes. **Sculpt detail** writes displacement into a separate shape layer on the selected faces, and **Replace part** creates new mesh details as their own objects.

**Does it work with Cycles and EEVEE?**
Yes. Patches are standard image textures and node groups, so they render in both engines and export with the usual formats.

**Which Blender versions are supported?**
Blender 4.2 or later on Windows x64.

**Does it need a strong GPU?**
No. The AI runs on the hosted service. Your computer only draws the preview and applies the result.

---

## How it works inside

Patchmind is a Blender extension written in Python on top of Blender's standard APIs.

1. **Selection capture.** In Region mode the rectangle, lasso or brush stroke is rasterised in screen space and projected onto the visible faces with ray casts from the active view. In Part mode the selected faces are read from the mesh directly. In Object mode the whole object is used. The result is a per-face mask plus a feathered pixel mask in UV space.
2. **Context passes.** The add-on renders small colour, depth and normal passes of the masked area from the current view, cropped to the selection with a margin for blending.
3. **Generation.** The passes, the mask and the prompt are sent to the hosted service, which runs depth-aware inpainting and material models and returns colour, roughness and height maps for the masked area only.
4. **Projection back.** The returned maps are projected onto the object's UVs through the same view and written into a new image layer. A node group mixes the layer over the original material using the feathered mask, so nothing outside the mask changes.
5. **Geometry.** For Sculpt detail, the height map is applied as displacement to a shape layer limited to a vertex group built from the mask. For Replace part, generated details are added as separate meshes parented to the object.
6. **Layers and baking.** Each accepted result is stored with its mask, prompt and seed in the edit layer stack. Bake down combines visible layers into plain image textures for export.

The Studio window is a separate Blender window with a custom image editor layout and the add-on's own drawing handlers for the comparison slider and thumbnails.

---

## Compatibility and limits

- Blender 4.2 or later, Windows x64.
- An internet connection is required while generating.
- Objects need UVs for texture patches. Patchmind offers a one-click Smart UV unwrap if none are found.
- Very small regions (under about 32 px on screen) give weaker results; zoom in before drawing the region.
- Replace part creates added details; it does not rebuild the whole topology of a complex mesh.
- During busy hours the free queue may add a short wait before generation starts.
