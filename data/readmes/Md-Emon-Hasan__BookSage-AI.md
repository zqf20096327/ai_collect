# **BookSage AI: hybrid book recommendation system**

<p align="center">
  <a href="https://scikit-learn.org/"><img src="https://img.shields.io/badge/scikit--learn-F7931E?style=for-the-badge&logo=scikit-learn&logoColor=white" alt="Scikit-learn"></a>
  <a href="https://pandas.pydata.org/"><img src="https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white" alt="Pandas"></a>
  <a href="https://numpy.org/"><img src="https://img.shields.io/badge/NumPy-013243?style=for-the-badge&logo=numpy&logoColor=white" alt="NumPy"></a>
  <a href="https://scipy.org/"><img src="https://img.shields.io/badge/SciPy-8CAAE6?style=for-the-badge&logo=scipy&logoColor=white" alt="SciPy"></a>
</p>

<p align="center">
  <a href="https://fastapi.tiangolo.com/"><img src="https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white" alt="FastAPI"></a>
  <a href="https://www.python.org/"><img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python"></a>
  <a href="https://react.dev/"><img src="https://img.shields.io/badge/React_19-20232A?style=for-the-badge&logo=react&logoColor=61DAFB" alt="React"></a>
  <a href="https://vitejs.dev/"><img src="https://img.shields.io/badge/Vite-646CFF?style=for-the-badge&logo=vite&logoColor=white" alt="Vite"></a>
  <a href="https://tailwindcss.com/"><img src="https://img.shields.io/badge/Tailwind_CSS-38B2AC?style=for-the-badge&logo=tailwind-css&logoColor=white" alt="Tailwind"></a>
  <a href="https://www.docker.com/"><img src="https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white" alt="Docker"></a>
</p>

After finishing a book, most readers fall back on bestseller lists or reviews. BookSage AI turns one book someone liked into a ranked list of others worth reading, weighing what similar readers rated highly against what the book is about — subject, author, style. For a bookstore or library that is the difference between promoting the same handful of titles and putting **97.8% of the catalog** in front of readers, against the **6.3%** a popularity list ever reaches. Every suggestion **shows the score behind it**, and an unrecognized title returns nothing rather than a guess.

Under the hood: a **FastAPI** JSON API and a **React 19** SPA talking only through a JSON contract. The core fuses a **scikit-learn** k-NN model over a SciPy sparse user-item matrix with a **TF-IDF**/cosine content model, blended by configurable weights on the 1.1-million-rating Book-Crossing dataset. A **cachetools** TTL cache and **slowapi** rate limiting front it, serving hybrid requests at **~18 ms p50**. Against a leakage-free held-out split the hybrid scores **+54.7% NDCG@10 over a popularity baseline** — full numbers in [Model Evaluation](#model-evaluation).

<div align="center">
  <video src="https://github.com/user-attachments/assets/648d13d4-12d7-4fbe-95ca-a7684430016f" width="100%" controls>
    Your browser does not support the video tag.
  </video>
</div>

<div align="center">
  <img src="app.png" alt="BookSage-AI" width="100%">
</div>

<div align="center">
  <img src="app-1.png" alt="BookSage-AI" width="100%">
</div>

---

## **Live Demo**

**Try the Hybrid Book Recommendation System live:** [https://booksage-ai.onrender.com/](https://booksage-ai.onrender.com/)

---

## **Core Technologies**

| **Category**                | **Technology / Resource**                                                                 |
| --------------------------- | ----------------------------------------------------------------------------------------- |
| **Core Language**           | Python 3.11                                                                               |
| **Backend Framework**       | FastAPI                                                     |
| **Data Processing**         | Pandas (Data Cleaning & Merging), NumPy (Matrix Ops)                                      |
| **Recommendation Models**   | **Hybrid System**: Collaborative Filtering + Content-Based Filtering                      |
| **Collaborative Filtering** | SciPy (`csr_matrix`), scikit-learn (`NearestNeighbors`)                                   |
| **Content-Based Filtering** | scikit-learn (`TfidfVectorizer`, `cosine_similarity`)                                     |
| **Hybrid Fusion Logic**     | Weighted average score combination                                                        |
| **Data Sources**            | Book-Crossing Dataset (`BX-Books`, `BX-Users`, `BX-Ratings`)                              |
| **Feature Engineering**     | TF-IDF on combined features (`title`, `author`, `publisher`, `year`)                      |
| **Model Persistence**       | Pickle (Model & Processed Data Serialization)                                             |
| **Memory System**           | In-memory caching of processed data (models) plus a TTL response cache (API layer)         |
| **Caching Layer**           | `cachetools` TTLCache, thread-safe in-memory response cache (no Redis)                     |
| **Rate Limiting**           | `slowapi` request throttling, `X-Forwarded-For`-aware client keying                        |
| **Evaluation Metrics**      | Popularity-based filtering, Active user filtering                                         |
| **Orchestration Layer**     | Modular service classes (`DataLoader`, `DataPreprocessor`, `ModelManager`, `HybridModel`) |
| **Frontend**                | React 19, Vite, Tailwind CSS, DaisyUI, Framer Motion                      |
| **Deployment**              | Docker (Python 3.11-slim base), `requirements.txt` dependency locking                     |
| **Portability**             | Pathlib-based cross-platform directory resolution                                         |
| **Error Handling**          | Graceful fallbacks & empty results handling                                               |

---

## **Comparison with Standard Systems**

| Feature | BookSage AI | Typical Recommenders |
|---------|------------|----------------------|
| Method Flexibility | 3 modes + hybrid tuning | Usually single-method |
| Cold Start Handling | Popular books fallback | Often fails |
| Explainability | Shows scores + metadata | Black-box results |
| UI Customization | Adjustable weights/counts | Fixed parameters |
| Response Caching | TTL in-memory cache on read endpoints | Often uncached or requires Redis |
| Abuse Protection | Per-client rate limiting (`slowapi`) | Frequently absent |

---

## **Model Evaluation**

Leave-one-out, item-to-item, single seed · 727 test users · held-out interactions removed before retraining · seed 42
Full report: [`reports/EVALUATION.md`](reports/EVALUATION.md) · raw numbers: `reports/evaluation_results.json`


### Results (K = 10)

| Model | NDCG | HitRate (= Recall) | MRR (= MAP) | Catalog coverage | Personalization |
|---|---|---|---|---|---|
| Random (baseline) | 0.0080 | 0.0151 | 0.0058 | 100.0% | 0.993 |
| Popularity (baseline) | 0.0338 | 0.0660 | 0.0242 | 6.3% | 0.532 |
| Content-based (TF-IDF) | 0.0494 | 0.0770 | 0.0408 | 97.6% | 0.987 |
| Collaborative (item-KNN) | 0.0432 | 0.0770 | 0.0330 | 96.9% | 0.989 |
| **Hybrid (0.6 CF / 0.4 CB)** | **0.0523** | **0.0853** | **0.0423** | **97.8%** | **0.989** |

Hybrid vs popularity baseline: **+54.7% NDCG@10** · vs random: **6.5x**

### Hybrid weight sweep (NDCG@10)

| CF / CB | 1.0 / 0.0 | 0.8 / 0.2 | 0.6 / 0.4 | 0.5 / 0.5 | 0.2 / 0.8 | 0.0 / 1.0 |
|---|---|---|---|---|---|---|
| NDCG@10 | 0.0432 | 0.0502 | 0.0523 | **0.0532** | 0.0513 | 0.0494 |

### Latency (cache bypassed, 200 requests / method)

| Method | p50 | p95 | p99 |
|---|---|---|---|
| Content-based | 2.63 ms | 10.08 ms | 12.45 ms |
| Collaborative | 12.01 ms | 23.29 ms | 38.97 ms |
| Hybrid | 18.06 ms | 34.31 ms | 65.17 ms |

---

## **Project Structure**

```
BookSage-AI/
├── .github/
│   └── workflows/
│       └── main.yml             # CI/CD Pipeline tracking tests and linting
|
├── backend/                     # FastAPI Backend service
│   ├── app/                     # Core application package
│   │   ├── core/                # Configuration and system-wide utilities
│   │   │   ├── cache.py         # In-memory TTL response cache
│   │   │   ├── config.py
│   │   │   ├── logger.py
│   │   │   ├── models.py
│   │   │   └── __init__.py
│   │   ├── data/                # Raw book-crossing dataset (CSV)
│   │   │   ├── BX-Book-Ratings.csv
│   │   │   ├── BX-Books.csv
│   │   │   └── BX-Users.csv
│   │   ├── logs/                # Application runtime logs
│   │   │   └── app.log          # System execution log file
│   │   ├── models/              # Pickled ML models and processed data
│   │   │   ├── book_pivot.pkl
│   │   │   ├── books_content.pkl
│   │   │   ├── books_data.pkl
│   │   │   ├── cb_model.pkl
│   │   │   ├── cf_model.pkl
│   │   │   ├── content_sim_matrix.pkl
│   │   │   ├── final_rating.pkl
│   │   │   ├── tfidf_vectorizer.pkl
│   │   │   └── title_to_idx.pkl
│   │   ├── evaluation/          # Offline evaluation harness
│   │   │   ├── evaluator.py     # Leave-one-out split, model comparison, sweep
│   │   │   ├── metrics.py       # NDCG, HitRate, MRR, coverage, personalization
│   │   │   ├── report.py        # Renders results as Markdown
│   │   │   └── __init__.py
│   │   ├── services/            # Recommendation engine components
│   │   │   ├── catalog_index.py # Positional title lookup over the catalog
│   │   │   ├── collaborative_model.py
│   │   │   ├── content_model.py
│   │   │   ├── data_loader.py
│   │   │   ├── data_preprocessor.py
│   │   │   ├── hybrid_model.py
│   │   │   ├── model_manager.py
│   │   │   ├── recommendation_engine.py
│   │   │   └── __init__.py
│   │   ├── evaluate.py          # CLI: python -m app.evaluate
│   │   ├── main.py              # Application entry point (FastAPI)
│   │   └── train_models.py      # Script to retrain recommendation models
│   ├── tests/                   # Backend testing suite
│   │   ├── conftest.py
│   │   ├── test_cache.py        # TTL cache unit tests
│   │   ├── test_catalog_index.py
│   │   ├── test_collaborative_model.py
│   │   ├── test_config.py
│   │   ├── test_content_model.py
│   │   ├── test_data_loader.py
│   │   ├── test_data_preprocessor.py
│   │   ├── test_endpoints.py    # API endpoint tests (100% coverage)
│   │   ├── test_evaluation_metrics.py
│   │   ├── test_hybrid_model.py
│   │   ├── test_logger.py
│   │   ├── test_model_manager.py
│   │   ├── test_models.py
│   │   ├── test_rate_limit.py   # slowapi rate limiting tests
│   │   ├── test_recommendation_engine.py
│   │   └── __init__.py
│   ├── Dockerfile               # Backend containerization
│   ├── pyproject.toml           # Backend build and lint config
│   ├── requirements.txt         # Backend Python dependencies
│   ├── run.py                   # Service-level runner
│   └── setup.py                 # Backend package installation
|
├── frontend/                    # React SPA (Vite + Tailwind + DaisyUI)
│   ├── public/                  # Public static assets
│   ├── src/                     # Source code
│   │   ├── components/          # Reusable UI components
│   │   │   ├── Background.js
│   │   │   ├── BookCard.js
│   │   │   ├── BookCard.test.js # Frontend unit tests
│   │   │   ├── Hero.js
│   │   │   └── Hero.test.js
│   │   ├── App.css
│   │   ├── App.js               # Main application logic
│   │   ├── App.test.js
│   │   ├── index.css
│   │   ├── index.js
│   │   ├── reportWebVitals.js
│   │   └── setupTests.js        # Vitest environment setup
│   ├── Dockerfile               # Multi-stage production build (Nginx)
│   ├── package.json             # Frontend dependencies and scripts
│   ├── tailwind.config.js       # UI Design configuration
│   ├── vite.config.js           # Frontend build tool config
│   └── vitest.config.js         # Frontend testing configuration
|
├── notebooks/                   # Research and experimental notebooks
│   └── experiment.ipynb         
|
├── reports/                     # Generated evaluation output
│   ├── EVALUATION.md            # Full evaluation report
│   └── evaluation_results.json  # Raw metric values
|
├── .gitignore                   # Project-wide ignore rules
├── app.png                      # Demo picture
├── app-1.png                    # Demo picture
├── demo.mp4                     # Demo video
├── docker-compose.yml   
├── LICENSE   
├── README.md                    # Project documentation
├── render.yml                   # Production deployment config
└── run.py                       # local runner for backend and frontend
```

---

## **Architecture Diagram (Mermaid)**
```mermaid
graph TD
    A[Raw Data: BX-Books, BX-Users, BX-Ratings] --> B[Data Preprocessing & Feature Engineering]
    B --> C[Collaborative Filtering Model]
    B --> D[Content-Based Model]
    
    C --> E[User-Item Matrix - csr_matrix]
    D --> F[TF-IDF Features - Title+Author+Publisher+Year]
    
    E --> G[Hybrid Recommender - Weighted Score Fusion]
    F --> G
    
    G --> L[Rate Limiter - slowapi, X-Forwarded-For aware]
    L --> M[TTL Response Cache - cachetools, in-memory]
    M --> H[FastAPI JSON API - Endpoints for Recommendations]
    H --> I[Frontend: React SPA + Tailwind/DaisyUI]
    
    subgraph Deployment
        J[Docker Compose Orchestration]
        J --> H
        J --> I
    end
    
    G --> K[Model Persistence - Pickle Serialization]

    subgraph Offline Evaluation
        N[Leave-One-Out Split - held-out ratings removed] --> O[Retrain CF + CB on train split]
        O --> P[Compare vs Random and Popularity baselines]
        P --> Q[NDCG, HitRate, MRR, Coverage, Personalization, Latency]
        Q --> R[reports/EVALUATION.md + evaluation_results.json]
    end
    B --> N
```

---

## Quick Start (Automated)

### Prerequisites

- Python 3.10+
- Node.js & npm

### One-Click Setup & Run

The project includes an intelligent launcher that automatically handles dependency installation for both the backend and frontend.

```bash
# Clone the repository
git clone https://github.com/Md-Emon-Hasan/BookSage-AI.git
cd BookSage-AI

# Run the automated setup and launcher
python run.py
```

> The script will automatically detect if `node_modules` or Python packages are missing and install them for you before starting the services.

### Running the Application

#### **Local Development (Simultaneous)**
Use the unified local runner at the project root to start both services:
```bash
cd BookSage-AI
python run.py
```
*   **Backend**: `http://127.0.0.1:8000`
*   **Frontend**: `http://localhost:5173` (with API proxy to 8000)

#### **Individual Services**
```bash
# Backend only
cd backend && python run.py

# Frontend only
cd frontend && npm run dev
```

---

## API Endpoints (FastAPI)

| Method | Endpoint | Description | Rate Limit | Cache TTL |
|--------|----------|-------------|------------|-----------|
| GET | `/api/popular` | Get popular books (JSON) | 60/minute | 24h (86400s) |
| POST | `/api/recommend` | Get book recommendations (JSON) | 30/minute | 1h (3600s) |
| GET | `/api/search_books` | Search books by title (JSON) | 60/minute | 1h (3600s) |
| GET | `/api/health` | Health check endpoint | None | Not cached |

## Caching & Rate Limiting

**Configuration** (`backend/app/core/config.py`), all optional with sensible local-dev defaults:

| Variable | Default | Purpose |
|----------|---------|---------|
| `CACHE_ENABLED` | `True` | Master on/off switch for response caching |
| `CACHE_TTL_SECONDS` | `3600` | TTL for `/api/recommend` and `/api/search_books` |
| `CACHE_MAXSIZE` | `1000` | Max entries per cache bucket before LRU-style eviction |
| `POPULAR_CACHE_TTL_SECONDS` | `86400` | TTL for `/api/popular` (effectively static data) |
| `RATE_LIMIT_ENABLED` | `True` | Master on/off switch for rate limiting |
| `RATE_LIMIT_RECOMMEND` | `"30/minute"` | Limit applied to `POST /api/recommend` |
| `RATE_LIMIT_SEARCH` | `"60/minute"` | Limit applied to `GET /api/search_books` |
| `RATE_LIMIT_POPULAR` | `"60/minute"` | Limit applied to `GET /api/popular` |

**429 behavior.** Exceeding a limit returns HTTP 429 with a `Retry-After` header and a clean JSON body:

```json
{ "detail": "Rate limit exceeded. Please try again shortly." }
```

The event is also logged through the project's existing logger for observability.

## Docker

```bash
# Build and run
docker-compose up -d

# View logs
docker-compose logs -f

# Stop
docker-compose down
```

## Testing & Quality Assurance

### Backend (Pytest)
```bash
# Run all backend tests
cd backend && pytest tests/ -v

# Run with coverage (100% Target)
pytest tests/ -v --cov=app --cov-report=term-missing
```

### Frontend (Vitest)
```bash
# Run all frontend tests
cd frontend && npm test

# Run with coverage
npm run test:coverage
```

### CI/CD Pipeline
Our GitHub Actions pipeline (`.github/workflows/main.yml`) automatically performs the following on every push:
1. **Linting**: flake8 and isort for backend, ESLint for frontend.
2. **Backend Testing**: Runs full suite with 100% coverage requirement.
3. **Frontend Testing**: Runs Vitest suite for component integrity.
4. **Docker Build**: Verifies that both services build correctly.

---
  
**Prepared by:**  

**Md Emon Hasan**  
**Email:** [emon.mlengineer@gmail.com](mailto:emon.mlengineer@gmail.com)  
**Portfolio:** [Md-Emon-Hasan](https://emonlabs-ai.hitechparks.com/)  
**WhatsApp:** [+8801834363533](https://wa.me/8801834363533)  
**GitHub:** [Md-Emon-Hasan](https://github.com/Md-Emon-Hasan)  
**LinkedIn:** [Md Emon Hasan](https://www.linkedin.com/in/md-emon-hasan-695483237/)  
**Facebook:** [Md Emon Hasan](https://www.facebook.com/mdemon.hasan2001/)
