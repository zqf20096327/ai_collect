# HelpDesk AI

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](https://opensource.org/licenses/MIT)
[![Python 3.10+](https://img.shields.io/badge/python-3.10+-blue.svg)](https://www.python.org/downloads/)
[![Flask](https://img.shields.io/badge/Flask-2.3+-000000.svg?style=flat&logo=flask)](https://flask.palletsprojects.com/)

**Smart customer support chatbot with ticket management, FAQ knowledge base, priority routing & Groq AI**

HelpDesk AI is a single-file Flask app that automates routine customer-support inquiries and routes anything it can't resolve into a prioritized ticket queue. It integrates Groq's Llama 3 API for conversational responses, with a built-in FAQ-matching fallback that works even without an API key.

## Screenshots

### Dashboard
![HelpDesk AI three-panel dashboard: quick-help sidebar, chat, and live analysis](assets/dashboard.png)

### Chat with live priority/sentiment analysis
![HelpDesk AI answering a billing question with FAQ match, priority, category, and sentiment shown live](assets/chat.png)

## ✨ Key Features

- **Groq AI Integration:** Conversational responses via Llama 3, with a local FAQ-matching fallback when no API key is configured.
- **FAQ Knowledge Base:** Built-in FAQ entries across Billing, Account, Technical, and Features categories, matched by keyword.
- **Priority & Sentiment Detection:** Each message is scored for priority (Low/Medium/High/Critical), category, and sentiment, shown live in the dashboard.
- **Ticket Management:** Unresolved queries are turned into tickets with status and stats tracking.
- **Three-Panel Dashboard:** Quick-help sidebar, chat panel, and a live analysis panel — all served from a single Flask template, no separate frontend build.
- **REST API:** `/api/chat`, `/api/faq`, `/api/tickets`, `/api/tickets/stats`.

## 🏗️ Architecture

```text
User message → /api/chat → Groq API (if key set) or local FAQ matcher
                                        ↓
                         Priority / category / sentiment scoring
                                        ↓
                    FAQ match found?  → Yes → Return answer
                                        ↓ No
                              Create ticket → ticket store (in-memory)
```

## 🛠️ Tech Stack

- **Backend:** Python, Flask (single `app.py`, server-rendered HTML via `render_template_string`)
- **AI/LLM:** Groq API (`llama-3.3-70b-versatile`), with a local FAQ-matching fallback that runs with no API key
- **Storage:** In-memory (FAQ database and tickets reset on restart — no database yet)
- **Frontend:** Plain HTML/CSS/JS embedded in the Flask template (no separate React app)

## 📚 API Endpoints

- `POST /api/chat` — send a message, get an AI or FAQ-matched response plus priority/category/sentiment.
- `GET /api/faq` — the full FAQ knowledge base.
- `GET /api/tickets` — all tickets created so far.
- `GET /api/tickets/stats` — aggregate ticket stats for the dashboard.

## 🚀 Getting Started

### Prerequisites
- Python 3.10+
- A [Groq API key](https://console.groq.com/) (optional — the app falls back to local FAQ matching without one)

### Setup

```bash
git clone https://github.com/KHALEDNOAMAN/HelpDesk-AI.git
cd HelpDesk-AI
pip install -r requirements.txt
```

Optionally add a `.env` file with your key:
```env
GROQ_API_KEY=your_groq_api_key
```

Then run:
```bash
python app.py
```

Open **http://localhost:5001**. The console tells you whether it started in "Groq AI" or "Local FAQ" mode.

## 📂 Project Structure

```text
HelpDesk-AI/
├── app.py            # Flask app: routes, FAQ database, ticket system, dashboard HTML
├── requirements.txt  # flask, requests
└── LICENSE
```

## 🗺️ Roadmap

- [ ] Persist tickets and FAQs to a real database instead of in-memory storage
- [ ] Deploy a live hosted demo
- [ ] Email/Slack integrations for ticket creation
- [ ] Multilingual support

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

1. Fork the repository
2. Create a new branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.
