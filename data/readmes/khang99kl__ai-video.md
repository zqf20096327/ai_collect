<p align="center">
  <a href="https://khang99kl.github.io/ai-video/">
    <img src="docs/assets/banner.svg" alt="AI Video" width="840">
  </a>
</p>

<a href="https://khang99kl.github.io/ai-video/">⬆️ Open the AI Video website</a>

<h1 align="center">AI Video</h1>

<p align="center"><em>AI video toolkit in pure Python: turn a topic into a shot list, scene prompts and a storyboard CSV — no API key.</em></p>

---

## What it does

- Topic → video outline + scene breakdown
- Shot list, prompts and duration budget
- Export storyboard JSON/CSV

## Quick start

```bash
git clone https://github.com/khang99kl/ai-video
cd ai-video
pip install -r requirements.txt
python -m ai_video plan --topic "ai agents" --seconds 60
```

## Sample output

```text
60s → 6 scenes | hook 5s | body 40s | cta 15s | 12 shots
```

## Ecosystem

Top open-source projects in this space (bundled snapshot): MoneyPrinterTurbo (150,000★), VoiceStudio (131,000★), hyperframes (110,000★), Open-Generative-AI (39,000★), Toonflow-app (24,000★)

## FAQ

**What is an AI video workflow?** — Planning scenes, shots and prompts for AI video generators.
**Do I need an API key?** — No — the planner runs locally.
**Is this investment advice?** — No. Educational use only.

## Citation

```bibtex
@software{ai_video,
  title = {AI Video},
  author = {khang99kl},
  year = {2026},
  url = {https://github.com/khang99kl/ai-video}
}
```

Code: https://github.com/khang99kl/ai-video

## Disclaimer

Educational and informational use only.
