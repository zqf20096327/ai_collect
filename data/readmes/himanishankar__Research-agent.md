# Research Agent 🔬

> AI-powered research assistant built with **Flask**, **Streamlit**, and **Google Gemini**.

---

## Features

| Feature | Description |
|---------|-------------|
| 🔬 **Deep Research** | Get comprehensive, structured research reports on any topic |
| 📝 **Summarization** | Condense long texts into concise, accurate summaries |
| 🔍 **Analysis** | Critical analysis — themes, biases, strengths, and insights |
| 💬 **Chat** | Multi-turn conversational research with context memory |
| 📚 **History** | Browse and re-download all past research sessions |

---

## Quick Start

### 1. Install dependencies

```bash
pip install -r requirements.txt
```

### 2. Start both servers (Windows)

```bat
start.bat
```

Or manually:

```bash
# Terminal 1 — Flask API
python app.py

# Terminal 2 — Streamlit UI
streamlit run streamlit_app.py
```

### 3. Open in browser

| Service | URL |
|---------|-----|
| Streamlit UI | http://localhost:8501 |
| Flask API | http://localhost:5000 |

---

## Project Structure

```
research_agent/
├── app.py               # Flask REST API (Gemini integration)
├── streamlit_app.py     # Streamlit frontend + UI
├── requirements.txt     # Python dependencies
├── start.bat            # One-click launcher (Windows)
├── .env.example         # Environment variable template
├── static/
│   └── style.css        # External CSS stylesheet
└── README.md
```

---

## API Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET  | `/` | API info |
| GET  | `/health` | Health check |
| POST | `/research` | Deep research on a topic |
| POST | `/summarize` | Summarize text |
| POST | `/analyze` | Critical analysis |
| POST | `/chat` | Conversational chat |

### Example request

```bash
curl -X POST http://localhost:5000/research \
  -H "Content-Type: application/json" \
  -d '{"topic": "Quantum Computing", "depth": "comprehensive"}'
```

---

## Configuration

| Variable | Value |
|----------|-------|
| `GEMINI_API_KEY` | Your Gemini API key |
| `GEMINI_MODEL` | `gemini-3.8-flash-lite-tts` |
| `FLASK_PORT` | `5000` |
| `STREAMLIT_PORT` | `8501` |

---

## Tech Stack

- **Backend**: Python 3.9+, Flask 3.0, Flask-CORS
- **Frontend**: Streamlit 1.35
- **AI**: Google Generative AI (Gemini)
- **Styling**: Custom CSS (dark theme, gradient accents)
