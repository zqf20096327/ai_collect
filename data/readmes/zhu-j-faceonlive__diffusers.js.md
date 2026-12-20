<div align="center">

<img src="web/assets/mark.svg" width="72" alt="">

# Diffusers.js — AI images, video and music in the browser

**Run diffusion models on the user's own GPU with WebGPU. No server, no API key, no per-image bill.**

[![Try the live demo](https://img.shields.io/badge/Live%20demo-Open%20the%20Space-8b7bff?style=for-the-badge)](https://huggingface.co/spaces/Zhu-FaceOnLive/diffusers.js)
[![Integration guides](https://img.shields.io/badge/Guides-9%20copy--paste%20recipes-5eead4?style=for-the-badge)](guides/getting-started.md)

[![npm](https://img.shields.io/npm/v/@huggingface/diffusers/preview?label=%40huggingface%2Fdiffusers&color=cb3837)](https://www.npmjs.com/package/@huggingface/diffusers)
[![License](https://img.shields.io/badge/license-Apache%202.0-blue)](LICENSE)
![WebGPU](https://img.shields.io/badge/runs%20on-WebGPU-1f6feb)
![Unofficial](https://img.shields.io/badge/community%20fork-unofficial-lightgrey)

[**Live demo**](https://huggingface.co/spaces/Zhu-FaceOnLive/diffusers.js) ·
[**Quick start**](#quick-start) ·
[**Guides**](#integration-guides) ·
[**Models**](#models) ·
[**Examples**](#runnable-examples)

<a href="https://huggingface.co/spaces/Zhu-FaceOnLive/diffusers.js"><img src="assets/space-home.png" alt="The Diffusers.js Playground Space: a prompt box, a device check and a gallery of generated images" width="900"></a>

</div>

## Why Diffusers.js

- **Private by design.** The prompt and the result never leave the device.
- **No backend to run.** Weights come straight from the Hugging Face Hub and are cached by the browser. Your hosting cost is a static page.
- **The Diffusers API you already know.** `from_pretrained`, `num_inference_steps`, `guidance_scale`, `Generator().manual_seed()`. Python snippets port almost line for line.
- **More than images.** Text to image, image editing, upscaling, text to video and text to music, all in one package.

<table>
<tr>
<td><img src="web/assets/icy-bonsai.webp" alt="An icy bonsai tree in a rainy forest" width="220"></td>
<td><img src="web/assets/flux-kyoto.webp" alt="A quiet street in Kyoto in autumn" width="220"></td>
<td><img src="web/assets/fox-under-lanterns.webp" alt="A sleeping fox under paper lanterns" width="220"></td>
<td><img src="web/assets/tangerine-cassette.webp" alt="A translucent tangerine cassette and earbuds" width="220"></td>
</tr>
<tr>
<td><img src="web/assets/sunrise-heron.webp" alt="A blue heron in a lake at sunrise" width="220"></td>
<td><img src="web/assets/bonsai-lighthouse.webp" alt="A lighthouse on a cliff at dusk, oil painting" width="220"></td>
<td><img src="web/assets/glass-spectrum.webp" alt="A glass prism splitting light into a rainbow" width="220"></td>
<td><img src="web/assets/wan-fox.webp" alt="A frame from a generated video of a fox in snow" width="220"></td>
</tr>
</table>

<sub>All generated in a browser tab. Samples from the upstream demo.</sub>

## Quick start

### Option 1: one HTML file, no build step

Save this as `index.html`, serve it from `localhost` or HTTPS, and open it in Chrome or Edge.

```html
<button id="run">Generate</button>
<p id="status"></p>
<img id="output" alt="">

<script type="module">
  import { DiffusionPipeline } from "https://cdn.jsdelivr.net/npm/@huggingface/diffusers@0.0.1-preview.2/+esm";

  const model = "prism-ml/bonsai-image-ternary-4B-mlx-2bit";
  const [run, status, output] = ["run", "status", "output"].map((id) => document.getElementById(id));
  let pipe;

  run.onclick = async () => {
    run.disabled = true;
    try {
      if (!pipe) {
        const { ok, reason } = await DiffusionPipeline.checkAvailability(model);
        if (!ok) throw new Error(reason);
        pipe = await DiffusionPipeline.from_pretrained(model, {
          progress_callback: ({ component, loaded, total }) => {
            if (total) status.textContent = `Loading ${component}: ${Math.round((100 * loaded) / total)}%`;
          },
        });
      }
      const { images } = await pipe({
        prompt: "A lighthouse on a cliff at dusk, oil painting",
        height: 512, width: 512, num_inference_steps: 4,
        progress_callback: (stage, step, total) => {
          if (stage === "denoise" && step) status.textContent = `Step ${step} of ${total}`;
        },
      });
      output.src = URL.createObjectURL(await images[0].toBlob());
      status.textContent = "Done";
    } catch (error) {
      status.textContent = error.message;
    } finally {
      run.disabled = false;
    }
  };
</script>
```

### Option 2: npm and a bundler

```sh
npm install --save-exact @huggingface/diffusers@preview
```

```js
import { DiffusionPipeline, Generator } from "@huggingface/diffusers";

const pipe = await DiffusionPipeline.from_pretrained("prism-ml/bonsai-image-ternary-4B-mlx-2bit");

const { images } = await pipe({
  prompt: "A lighthouse on a cliff at dusk, oil painting",
  height: 512,
  width: 512,
  generator: new Generator().manual_seed(0),
});

await images[0].save("lighthouse.png");
await pipe.dispose(); // free the GPU when you are done
```

Works with Vite, webpack, Next.js, Nuxt and SvelteKit. In frameworks that render on a server, load it in client-only code. See [Frameworks](guides/frameworks.md).

## Integration guides

Each guide is short, task-shaped and ends with code you can paste.

| Guide | You will learn |
| --- | --- |
| [Getting started](guides/getting-started.md) | Install, check the device, load a model, show the first image. Includes a complete page with no bundler. |
| [Models](guides/models.md) | Which model to choose, download sizes, defaults and licences. |
| [Progress and cancellation](guides/progress-and-cancellation.md) | Download bars, step counters and a working Stop button with `AbortController`. |
| [Memory and performance](guides/memory-and-performance.md) | `device_map`, `enable_model_cpu_offload()`, and how to fit larger models on smaller GPUs. |
| [Image editing and upscaling](guides/image-editing-and-upscaling.md) | Edit a user's photo with Qwen-Image, upscale 2× or 4× with Kandinsky ImageSR. |
| [Video](guides/video.md) | Text to a short MP4 with Wan 2.1 and `export_to_video`. |
| [Music](guides/music.md) | Songs with lyrics, tempo and key with ACE-Step 1.5. |
| [Frameworks](guides/frameworks.md) | A React hook, Next.js, Vue 3, Nuxt, SvelteKit and bundler notes. |
| [Coming from Python](guides/coming-from-python.md) | A side-by-side translation table from Diffusers to Diffusers.js. |

Building with a coding agent? Point it at [AGENTS.md](AGENTS.md), the upstream reference written for that purpose.

## Models

| Task | Model | Repository | Download | Defaults | Licence |
| --- | --- | --- | ---: | --- | --- |
| Text to image | Bonsai Image | `prism-ml/bonsai-image-ternary-4B-mlx-2bit` | 3.9 GB | 1024×1024, 4 steps | Apache 2.0 |
| Text to image, editing | Qwen-Image 2.1 Turbo | `unsloth/Qwen-Image-2.1-Turbo-GGUF` | 9.3 GB | 1024×1024, 8 steps | Qwen research |
| Text to image | FLUX.3 Klein | `unsloth/flux-3-image-klein-GGUF` | 13.1 GB | 1024×1024, 16 steps | FLUX Kommunity |
| Text to image | Ideogram 4.6 | `ideogram-ai/Ideogram-4.6-dev-nf4` | 9.7 GB | 2048×2048, 12 steps | Non-commercial, gated |
| Text to image | DreamLite Mobile | `carlofkl/DreamLite-mobile` | 3.6 GB | 1024×1024, 4 steps | CC BY-NC 4.0 |
| Upscaling 1×, 2×, 4× | Kandinsky ImageSR 2.0 | `kandinskylab/Kandinsky-ImageSR-2.0-GGUF` | 4.4 GB | 4×, one step per tile | MIT |
| Text to video | Wan 2.1 | `Wan-AI/Wan2.1-T2V-1.3B-Diffusers` | 6.7 GB | 480×832, 81 frames | Apache 2.0 |
| Text to music | ACE-Step 1.5 | `ACE-Music/acestep-v15-xl-turbo-diffusers` | 10.8 GB | 60 s, 8 steps | MIT |

**Not sure which?** Start with Bonsai Image: small download, four steps, Apache 2.0. The library is Apache 2.0, but each model carries its own licence and several are non-commercial. More detail in [Models](guides/models.md).

## Runnable examples

Single-file pages in [examples/](examples/) that import the library from a CDN. No install, no build.

| Example | What it shows |
| --- | --- |
| [device-check.html](examples/device-check.html) | Reads the GPU and reports which models it can run, before any download. |
| [text-to-image.html](examples/text-to-image.html) | Prompt to image with a model picker, progress and a Stop button. |
| [text-to-video.html](examples/text-to-video.html) | Prompt to MP4 with Wan 2.1. |
| [text-to-music.html](examples/text-to-music.html) | Style and lyrics to a WAV with ACE-Step 1.5. |

```sh
git clone https://github.com/zhu-j-faceonlive/diffusers.js
cd diffusers.js
npx serve .          # or: python -m http.server
# open http://localhost:3000/examples/text-to-image.html
```

## The demo Space

[**huggingface.co/spaces/Zhu-FaceOnLive/diffusers.js**](https://huggingface.co/spaces/Zhu-FaceOnLive/diffusers.js)

<table>
<tr>
<td width="50%"><a href="https://huggingface.co/spaces/Zhu-FaceOnLive/diffusers.js"><img src="assets/space-generate.png" alt="Quick generate: a prompt, a model picker and the finished image"></a></td>
<td width="50%"><a href="https://huggingface.co/spaces/Zhu-FaceOnLive/diffusers.js"><img src="assets/space-studio.png" alt="The studio page with every model and setting"></a></td>
</tr>
<tr>
<td align="center"><sub>Quick generate, with a device check before any download</sub></td>
<td align="center"><sub>The full studio: images, editing, upscaling, video, music</sub></td>
</tr>
</table>

The Space is a static site, and its source is in [web/](web/). Host it anywhere that serves files over HTTPS:

```sh
npx serve web
```

## Browser support and speed

- **Browsers:** recent Chrome or Edge on a desktop. WebGPU in Safari and Firefox is still rolling out. Pages must be served over HTTPS or from `localhost`.
- **Check first.** `DiffusionPipeline.checkAvailability(model)` returns `{ ok, reason }` without downloading the checkpoint. Show `reason` to the user when `ok` is false.
- **Speed depends on the GPU.** A discrete card makes an image in seconds. As a low-end reference, an Intel UHD 770 integrated GPU took about two and a half minutes for a 512×512, 4-step Bonsai 1-bit image with the weights already cached.
- **Tight on memory?** Load with `device_map: "cpu"` and call `pipe.enable_model_cpu_offload()`. See [Memory and performance](guides/memory-and-performance.md).

## FAQ

**Does anything get sent to a server?**
Only the download of the model weights and WebGPU kernels from the Hugging Face Hub. Prompts, input pictures and results stay on the device.

**How large is the first download?**
Between 3.4 GB and 13 GB depending on the model. The browser caches it, and interrupted downloads resume.

**Can I use it in a commercial product?**
The library, yes (Apache 2.0). For models, check the table above: Bonsai Image, Wan 2.1, ACE-Step and Kandinsky ImageSR have permissive licences, others do not.

**Does it run in Node.js?**
No. It needs a browser with WebGPU.

**Is the API stable?**
Not yet. The package is a preview (`0.0.1-preview.2`), so pin the exact version.

## Repository layout

```
src/              library source, unchanged from upstream
index.d.ts        the public API reference: every option, default and return type
AGENTS.md         upstream guidance for coding agents
guides/           integration guides (added in this fork)
examples/         single-file runnable pages (added in this fork)
web/              source of the demo Space (landing page added, studio from upstream)
README.upstream.md  the original README, including how to build the library
```

To build the library itself, follow [README.upstream.md](README.upstream.md#development).

## Credits and licence

Diffusers.js is the work of Hugging Face and its contributors, and all credit for the library belongs to them. Follow the official project at [huggingface/diffusers.js](https://github.com/huggingface/diffusers.js) and read the [introduction post](https://huggingface.co/blog/diffusersjs). Please report library bugs upstream.

Licensed under [Apache 2.0](LICENSE). The GGUF decoders and IQ tables derived from llama.cpp use the [MIT licence](src/utils/gguf/LICENSE.ggml). What this fork changed is listed in [NOTICE](NOTICE). Each model and adapter has its own licence.
