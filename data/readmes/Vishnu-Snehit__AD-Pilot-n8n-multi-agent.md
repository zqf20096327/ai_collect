# AdPilot: Agentic Product Video Ads

A multi-agent AI system that turns an e-commerce product catalogue into short vertical video ads and publishes them to YouTube Shorts and Facebook after a human approves them.

`2 supervisor agents` · `5 sub-agents (1 trained ML model)` · `2 n8n workflows` · `4 Docker services`

![Architecture](product-video-agents/docs/architecture.png)

## 📂 Project files
Everything lives in the [`product-video-agents`](product-video-agents) folder:

- 📘 **[Full README](product-video-agents/README.md)**: how it works, the agents, tech stack and ML results
- 🛠️ **[Operating Guide](product-video-agents/OPERATING_GUIDE.md)**: step-by-step setup, from API keys to your first published video

## Tech stack
n8n · Google Gemini · scikit-learn · FastAPI · Remotion · edge-tts · PostgreSQL · Telegram · Docker Compose

## Quick start
```bash
cd product-video-agents
cp .env.example .env    # fill in your values
docker compose up -d --build
```
Then open http://localhost:5678 and follow the [Operating Guide](product-video-agents/OPERATING_GUIDE.md).

## License
MIT. Built by Vishnuvardhan Babu Bheemari (MSc Artificial Intelligence, University of East London).
