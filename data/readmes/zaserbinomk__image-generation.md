<p align="center">
  <a href="https://zaserbinomk.github.io/image-generation/">
    <img src="https://github.com/zaserbinomk/image-generation/raw/main/docs/assets/banner.svg" alt="Image Generation" width="840">
  </a>
</p>

<a href="https://zaserbinomk.github.io/image-generation/">⬆️ Open the Image Generation website</a>

<h1 align="center">Image Generation</h1>

<p align="center"><em>Image generation toolkit: pick a diffusion model stack, set steps/CFG/seed presets and export a reproducible params card.</em></p>

---

## What it does


For creative-tooling engineers surveying community-built synthesis stacks, this curated reference archive organizes notable public repositories across the image-generation space into one navigable collection. Bundled snapshots pair diffusion and flow-matching inference engines with node-graph workflow canvases, lightweight LoRA fine-tuning scripts, and quantized GPU runners, helping practitioners evaluate local image-generation architectures side by side without chasing fragmented upstream forks.

## Quick start

```bash
git clone https://github.com/zaserbinomk/image-generation
cd image-generation
pip install -r requirements.txt
python -m image_generation scan
```

## Sample output

```text
diffusers 92 | InvokeAI 88 | LibreChat 85 | Open-Generative-AI 82 | Toonflow 78
```

## Ecosystem

Top open-source projects in this space (bundled snapshot): LibreChat (48,408★), Open-Generative-AI (39,577★), diffusers (35,147★), InvokeAI (29,401★), Toonflow-app (24,907★)

## FAQ

**What is image generation?** — Producing images with diffusion models from text prompts.
**Does it generate images itself?** — No — it picks stacks and presets.
**Is this investment advice?** — No. Educational use only.

## Citation

```bibtex
@software{image_generation,
  title = {Image Generation},
  author = {zaserbinomk},
  year = {2026},
  url = {https://github.com/zaserbinomk/image-generation}
}
```

Code: https://github.com/zaserbinomk/image-generation

## Disclaimer

Educational and informational use only.