<p align="center">
  <a href="https://bharinosha.github.io/ai-image/">
    <img src="docs/assets/banner.svg" alt="AI Image" width="840">
  </a>
</p>

<a href="https://bharinosha.github.io/ai-image/">⬆️ Open the AI Image website</a>

<h1 align="center">AI Image</h1>

<p align="center"><em>AI image toolkit: prompt builder, aspect-ratio presets and a prompt-quality checklist for AI image generators.</em></p>

---

## What it does

- Aspect ratio presets (1:1, 16:9, 4:5, 9:16)
- Prompt structure linter
- Export prompt packs

## Quick start

```bash
git clone https://github.com/bharinosha/ai-image
cd ai-image
pip install -r requirements.txt
python -m ai_image prompt --subject "product photo" --ratio 16:9
```

## Sample output

```text
16:9 → 1344x768 | style: product photo | tokens: 42
```

## Ecosystem

Top open-source projects in this space (bundled snapshot): taste-skill (131,000★), open-design (112,000★), PaddleOCR (94,000★), upscayl (54,000★), Deep-Live-Cam (99,000★)

## FAQ

**What is an AI image prompt?** — The text description + params that guide an image model.
**Do you call an image API?** — No — it builds prompts and presets only.
**Is this investment advice?** — No. Educational use only.

## Citation

```bibtex
@software{ai_image,
  title = {AI Image},
  author = {bharinosha},
  year = {2026},
  url = {https://github.com/bharinosha/ai-image}
}
```

Code: https://github.com/bharinosha/ai-image

## Disclaimer

Educational and informational use only.
