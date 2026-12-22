# 💎 Diamond Price API

**A validated, API-key-protected prediction service for estimating diamond prices from their physical attributes.**

This project serves a scikit-learn regression pipeline through FastAPI. It validates each request, returns predictions with a model version and request ID, and can be run locally or in Docker. Predictions are estimates from historical data; this project is for demonstration and learning, not for appraisal or buying decisions.

---

## 🎯 Project Questions

- **Can invalid input be rejected before it reaches the model?** Yes. Pydantic validates required fields, types, numeric limits, category values, record counts, and extra fields before inference. For example, a negative `carat` returns `422` with a field-specific problem.
- **Does API inference produce the same predictions as the shared local inference function?** Yes. The parity test compares the API's predictions with `predict_records` using the same loaded pipeline and inputs.
- **How does the service respond when a key is missing or the model cannot be loaded?** Missing or invalid API keys return `401`. If the model is unavailable, `/ready` and authenticated `/predict` return `503`, while `/health` remains available with `200`.
- **Can a new user train the model, run the API, and call it using the documentation?** Yes, with the training CSV at `data/raw/diamonds.csv`; otherwise, the included model artifacts can be used without retraining. The README and [API guide](docs/API.md) cover local and Docker usage. No public prediction endpoint is currently configured.

---

## 🏗️ Architecture

```mermaid
flowchart LR
    C[Client application] -->|POST /predict + X-API-Key| A[FastAPI app]
    A --> K{API key valid?}
    K -->|no| E1[401]
    K -->|yes| S{Schema valid?}
    S -->|no| E2[422 with field problems]
    S -->|yes| I[inference.predict_records]
    I --> M[scikit-learn Pipeline loaded at startup]
    M --> O[200: predictions + model_version + request_id]
    H[Host / monitor] -->|GET /health, /ready| A
```

## 📺 Demo

A time-lapse of the full development process: building the API, writing the tests, and packaging it with Docker.

[![Diamond Price API: development time-lapse](https://img.youtube.com/vi/TCdO8lpeYqo/maxresdefault.jpg)](https://www.youtube.com/watch?v=TCdO8lpeYqo)

*Click the thumbnail to watch on YouTube (about 15 minutes).*

---

## 🔌 API Overview

| Method & path | Auth | Purpose |
|---|---|---|
| `GET /health` | none | Liveness: the process is running |
| `GET /ready` | none | Readiness: 200 when the model is loaded, otherwise 503 |
| `POST /predict` | `X-API-Key` header | Predict prices for 1–100 diamonds |

Example request and response (the prediction is illustrative):

```json
{
  "records": [
    {
      "carat": 0.7,
      "cut": "Ideal",
      "color": "G",
      "clarity": "VS2",
      "depth": 61.5,
      "table": 56,
      "x": 5.7,
      "y": 5.72,
      "z": 3.5
    }
  ]
}
```

```json
{
  "request_id": "e0b79c57-0798-438b-85a4-5655100f3d88",
  "model_version": "HistGradientBoostingRegressor_v1",
  "predictions": [1659.56]
}
```

| Status | Meaning |
|---|---|
| 200 | Predictions returned |
| 401 | Missing or invalid API key |
| 422 | Request failed validation; `problems` lists fields and messages |
| 503 | Model not loaded |
| 500 | Unexpected server error |

See the [API reference](docs/API.md) for the request schema, validation rules, and error formats.

---

## 🔑 Key Design Decisions

| Decision | Why |
|---|---|
| One shared `predict_records` function | API and local inference use the same prediction path |
| Model loaded at application startup | Avoids per-request disk reads; readiness and predictions fail with 503 if loading fails |
| Pydantic schemas with allowed values and numeric constraints | Rejects unknown fields and invalid values before inference |
| API keys and settings supplied through environment variables | Keeps deployment configuration out of source code |
| Constant-time API-key comparison | Avoids straightforward timing leaks during key checks |
| Model metadata saved beside the pipeline | Records the model version, training time, scikit-learn version, features, and test metrics |

---

## 🤗 Pretrained Model
 
Histogram gradient boosting price pipeline. Available on Hugging Face: [hexsyro/diamond-price-model](https://huggingface.co/hexsyro/diamond-price-model)
 
```bash
pip install huggingface_hub
```
 
```python
from huggingface_hub import snapshot_download
 
model_dir = snapshot_download("hexsyro/diamond-price-model")
print(model_dir)
```
 
> Test MAE 280.75 USD. An estimate, not an appraisal.
 
See the model card for inputs and usage. Only load `.joblib` files you trust.

## 📁 Repository Structure

```
diamond-price-api/
├── src/diamond_api/   API, configuration, schemas, inference, training and model loading
├── scripts/           client_example.py
├── tests/             API validation, authentication, parity and model-unavailable tests
├── data/              raw training CSV (not included) and generated processed data
├── models/            trained pipeline + metadata
├── docs/              project brief, API, deployment, limitations, troubleshooting
├── Dockerfile  .dockerignore  .env.example
├── pyproject.toml  requirements.txt
└── README.md
```

---

## 🛠️ Setup & Run

### Clone the repository

```powershell
git clone https://github.com/hexsyro/diamond-price-api.git
Set-Location diamond-price-api
```

### Requirements

- Python 3.10 or newer
- A licensed copy of the diamonds CSV at `data/raw/diamonds.csv` to retrain the model
- Docker Desktop or Docker Engine for container use

The training dataset is excluded from this repository. Obtain it from an appropriate source and confirm its license and attribution requirements before use. The checked-in model artifacts allow you to run the API without retraining.

### Install and train

From the repository root:

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -e ".[dev]"
Copy-Item .env.example .env
python -m src.diamond_api.train
```

Training reads `data/raw/diamonds.csv` and writes the pipeline and metadata into `models/`. If you already have the checked-in model artifacts, skip the training command.

### Run the API locally

```powershell
uvicorn diamond_api.main:app --reload
```

The service is available at `http://127.0.0.1:8000`. Interactive OpenAPI docs are at `http://127.0.0.1:8000/docs`.

### Run with Docker

Build from the repository root, then start the container:

```powershell
docker build -t diamond-api:1 .
docker run --rm -p 8000:8000 -e API_KEYS=local-test-key diamond-api:1
```

The Docker image contains the project model files. Do not use the example key outside local development.

### Call the API

With the API running and `.env` configured, use:

```powershell
python -m scripts.client_example
```

The example client sends one valid request and one invalid request. For manual calls and expected responses, see [docs/API.md](docs/API.md).

---

## ⚙️ Configuration

| Variable | Purpose |
|---|---|
| `MODEL_PATH` | Directory containing `diamond_pipeline.joblib` and `diamond_pipeline_metadata.json` (default example: `models`) |
| `API_KEYS` | Comma-separated list of accepted server API keys |
| `LOG_LEVEL` | Python logging level; defaults to `INFO` |
| `API_URL` | Base URL used by the example client, such as `http://127.0.0.1:8000` |
| `API_KEY` | Key sent by the example client; it must match one of the server's `API_KEYS` |

The application listens on port 8000 in the provided local and Docker commands. Set real API keys through your hosting provider's secret/environment settings, never by committing them.

---

## ✅ Testing

Run the test suite from the repository root:

```powershell
pytest -q
```

Tests cover valid and invalid requests, authentication failures, parity between API and local predictions, and behavior when the model is unavailable.

---

## 📈 Results

The reported metrics are from a held-out test split. Lower is better; both metrics are in USD.

| Model | MAE (USD) | RMSE (USD) |
|---|---:|---:|
| Median-price baseline | 2742.7584 | 4177.6339 |
| Linear regression using carat | 996.6661 | 1522.1933 |
| HistGradientBoosting pipeline | 280.7491 | 516.8237 |
| Pipeline with log-transformed target | 276.8452 | 541.8463 |

The saved serving model is `HistGradientBoostingRegressor_v1`. Its metrics and training metadata are stored in `models/diamond_pipeline_metadata.json`.

| Deployment | Status |
|---|---|
| Public endpoint | Not configured |
| Local Docker image | `diamond-api:1` |

---

## ⚠️ Limitations

See [docs/LIMITATIONS.md](docs/LIMITATIONS.md). The model reflects one historical dataset and is a demonstration, not a valuation tool. It does not provide market-current prices, appraisals, high availability, load guarantees, Kubernetes deployment, or advanced security controls.

---

## 📄 Data

Training expects a diamonds CSV at `data/raw/diamonds.csv`, including the nine model features (`carat`, `cut`, `color`, `clarity`, `depth`, `table`, `x`, `y`, `z`) and the target column `price`. The raw data is not included in the repository; source it separately and verify its permitted use and attribution before training. The model was trained using 43,035 rows after the train/test split.

---

## 🧰 Skills Demonstrated

| Area | Skills |
|---|---|
| API development | FastAPI, HTTP status codes, JSON contracts, Pydantic validation, error handling |
| Security & config | API-key authentication, environment-variable configuration, secret hygiene |
| ML serving | Startup model loading, shared inference logic, version metadata |
| Testing | pytest, TestClient, parity and failure-mode tests |
| Deployment | Docker image, health checks, container configuration and logs |
| Documentation | API reference, deployment guide, limitations, troubleshooting |

---

## 🔭 Possible Extensions

- Add a documented and configurable maximum batch size.
- Include request IDs in structured request logs and error responses.
- Add model monitoring and a process for reviewing/replacing trained models.
- Deploy behind a TLS-enabled host with rate limiting and key rotation.
