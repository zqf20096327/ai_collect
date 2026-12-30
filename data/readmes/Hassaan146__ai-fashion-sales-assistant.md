# AI Fashion Sales Assistant

AI-powered sales assistant for clothing brands — handles Instagram DMs, WhatsApp
messages, product recommendations, and order management. This branch is the
**unified codebase**: frontend, backend, and the Python AI-automation engine all
live here, with the full commit history of every team preserved.

## Tech stack

| Layer                  | Technology                                            |
| ---------------------- | ----------------------------------------------------- |
| Frontend               | React.js + Vite + Tailwind CSS                        |
| Backend                | Node.js + Express.js                                  |
| Database               | MongoDB + Mongoose                                    |
| Auth                   | JWT                                                   |
| Backend AI (JS)        | OpenAI API                                            |
| AI automation (Python) | Grok (LLaMA 3.3) via LangChain + rule-based fast path |

## Repository layout

```
├── frontend/           # React + Vite + Tailwind admin dashboard & landing
├── backend/            # Express.js + MongoDB REST API, webhooks, JS AI service
├── .github/workflows/  # CI pipeline
│
├── intent_mapping.py   # AI automation (Python) — Phase 1: NLU / intent + entities
├── nlu_normalizer.py   #   synonym + fast-path helpers
├── recommendation/     # Phase 2: filtering, ranking, related products
├── sentiment/          # Phase 2: sentiment classification
├── responder.py        # Phase 3A: response generation (brand-editable templates)
├── responses_config.py #   all customer-facing copy
├── conversation.py     # Phase 3B: dialog state machine, order collection  → handle_message()
├── chat.py             #   interactive CLI demo of the assistant
├── data.py             #   mock catalog (QA-owned)
├── test_*.py           #   164 automated tests (LLM tests skip without a key)
├── plans/ , docs/      #   AI-automation work plans & phase reports
└── pyproject.toml      #   Python project (managed with uv)
```

## Getting started

### Frontend + Backend (Node)

```bash
# install
npm install
cd frontend && npm install && cd ..
cd backend  && npm install && cd ..

# configure
cp frontend/.env.example frontend/.env
cp backend/.env.example  backend/.env   # fill in MongoDB URI, JWT secret, OpenAI key

# run both (frontend :3000, backend :5000)
npm run dev
```

### AI automation (Python)

```bash
uv sync                 # install dependencies (Python >= 3.11)
uv run pytest -q        # 164 tests — runs offline, no API key needed
uv run python chat.py   # talk to the assistant in the terminal
```

#### Testing Approaches (`chat.py`)

* **Approach 1: Offline Mode (No API Key Required)**
  Works 100% offline out-of-the-box using rule-based fast-path matching for single-word keywords (`hi`, `maxi`, `price`, `lahore`).
  * **Sample Offline Order Walkthrough**:
    `hi` → `maxi` → `1` → `yes` → `2` → `Ahmed Khan` → `03001234567` → `House 12, Street 4, Islamabad` → `yes` *(Ends with a confirmed order emission)*.

* **Approach 2: Full Natural Language Mode (With LLM API Key)**
  For multi-word natural language sentences (e.g. *"show me white dresses"*, *"do you have XL shirts under 3000?"*), add a key to your root `.env` file:
  ```env
  GROQ_API_KEY=your_groq_api_key_here
  ```
  The LLM will extract structured intents, color/size/price entities, and customer sentiment to deliver smart catalog recommendations.

## AI automation architecture (Python engine)

```
customer message
   │
   ▼  Phase 1  intent_mapping.py   extract_intent()      11 intents + entities (Grok + rule fast-path)
   ▼  Phase 2  recommendation/     recommend()           ranked ProductMatch list
              sentiment/           analyze_sentiment()   happy|angry|frustrated|interested|neutral
   ▼  Phase 3B conversation.py     handle_message()      state machine, order collection, upsell
   ▼  Phase 3A responder.py        render_reply()        the actual sales copy
   ▼
reply → customer
```

**Single integration seam:** `conversation.handle_message(customer_id, message)`
→ `ReplyResult { text, next_state, order_draft }`. The in-memory state store
behind `get_state()`/`save_state()` is the swap point for MongoDB.

> **Integration status:** the Node backend currently ships its own lightweight
> AI (`backend/src/services/intentService.js` + `aiService.js`, OpenAI-based).
> The richer Python engine above is present in this branch but is **not yet
> wired into the backend** — connecting the backend webhook to
> `handle_message()` is a follow-up integration task.

## Branch strategy

| Branch             | Purpose                                                                |
| ------------------ | ---------------------------------------------------------------------- |
| `main`             | Production — **DO NOT PUSH DIRECTLY**                                  |
| `AI-Automation`    | Unified codebase (frontend + backend + AI automation) — default branch |
| `frontend-backend` | Frontend + Backend development                                         |
| `full_stack`       | Original combined frontend + backend snapshot                          |

> All branches are preserved. Create PRs to merge into `main`; never push directly.

## Teams

- **AI & Automation** — chatbot, NLP, intent/sentiment, conversation flow (Python)
- **Backend & DB** — Express APIs, MongoDB schemas, JWT auth, webhooks
- **Frontend + Integration** — React UI, API integration, deployment
