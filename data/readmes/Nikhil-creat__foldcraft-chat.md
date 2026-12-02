# Foldcraft — Realtime messaging that thinks

Futuristic showcase for a realtime messaging platform: agentic AI, RAG, CNN moderation, WebSockets, Docker.

- `index.html` — React + Tailwind site (live chat, RAG, CNN guard and telemetry demos, Ctrl/Cmd+K palette)
- `api/chat.js` — Vercel serverless function (Groq). Set `GROQ_API_KEY`.
- `backend/` — WebSocket server (Redis Pub/Sub, ordering, dedupe, rate limit, PII scrub)
- `ai-worker/`, `frontend/`, `infra/docker-compose.yml` — containers
- `tests/k6-ws.js` — load test

Set `WS_URL` at the top of the script in `index.html` to your deployed backend to go live.

Built by Nikhil Chary Sriramoju.
