# 🌱 TAZA

### AI-Powered Fresh Produce Intelligence & Waste Reduction Platform

> **Predict. Decide. Reduce Waste.**

TAZA is an AI-powered platform designed to help businesses make smarter decisions about perishable fresh produce.

Instead of only identifying whether produce is fresh or rotten, TAZA combines **Computer Vision, RAG-grounded AI, shelf-life estimation, market demand, logistics constraints, a deterministic decision engine, and a full Express.js + MongoDB backend** to answer the more important question:

> **"What should we do with this produce before it becomes waste?"**

---

## 🚀 What TAZA Does

TAZA transforms a simple produce inspection into an actionable end-to-end operational workflow:

```text
Produce Images + Storage Context
              ↓
Express Backend (Multer memory upload → Axios multipart proxy)
              ↓
Computer Vision (MobileNetV3-Large)
              ↓
Freshness Score & Batch Condition (GOOD / MIXED / POOR)
              ↓
RAG-Grounded Shelf-Life + Spoilage Risk
              ↓
Market Demand + Prices + Logistics Constraints
              ↓
Deterministic Decision Engine
              ↓
SELL / DISCOUNT / REDISTRIBUTE / RESCUE
              ↓
Persisted in MongoDB (Inspection, Prediction, Recommendation)
              ↓
Dashboard, Digital Traceability Passport, Ops Agent & Reduced Expected Waste
```

The platform is designed around one primary objective:

### ♻️ Reduce avoidable food waste while recovering as much value as possible.

---

# ✨ Key Features

## 🍎 1. Computer Vision Freshness Detection

TAZA uses a **MobileNetV3-Large (`mobilenet_v3_large`) PyTorch image classification model** to classify produce into:

* Fresh Apple (`freshapples`)
* Rotten Apple (`rottenapples`)
* Fresh Banana (`freshbanana`)
* Rotten Banana (`rottenbanana`)
* Fresh Orange (`freshoranges`)
* Rotten Orange (`rottenoranges`)

The system supports **multiple images for a batch** (up to 8 images, 10 MB max per image) rather than relying on a single photograph.

### Held-out test performance (`backend/ai_services/saved_models/evaluation_report.json`)

Evaluated on a held-out test split of **2,698 images**:

| Metric | Result |
| --- | ---: |
| Accuracy | **99.81%** |
| Macro Precision | **99.79%** |
| Macro Recall | **99.85%** |
| Macro F1 | **99.82%** |
| Weighted F1 | **99.81%** |
| Mean Confidence | **94.13%** |
| False Negatives (rotten → fresh) | **4 / 1,534** (`0.26%`) |
| False Positives (fresh → rotten) | **0 / 1,164** (`0.00%`) |

> These metrics are measured on the held-out test dataset and should not be interpreted as real-world field accuracy.

The evaluation explicitly tracks **false negatives**, where rotten produce is incorrectly classified as fresh, because this is the more operationally dangerous error.

---

## 📦 2. Batch-Level Intelligence

TAZA analyzes multiple images from the same physical produce batch instead of relying on a single image.

For example:

```text
Fresh Banana     80%
Rotten Banana    20%
```

Instead of blindly calling the entire batch `"fresh"`, the deterministic `determine_batch_condition()` function identifies it as:

```text
MIXED
```

This allows downstream decisions to account for the actual distribution of quality within the batch (`GOOD`, `MIXED`, or `POOR`). Because batch condition is computed deterministically from the CV class distribution, the LLM cannot override or eyeball it.

---

## 🧠 3. AI-Assisted Shelf-Life Estimation

Visual appearance alone cannot determine remaining shelf life.

TAZA combines visual freshness signals with contextual storage and provenance data:

* Harvest age (automatically derived by the Express backend from the stored `Batch.harvestDate`, ignoring client-supplied values)
* Temperature (°C)
* Humidity (%)
* Storage duration (hours)
* Storage type
* Transport duration (hours)
* Produce-specific post-harvest profiles (`apple.yaml`, `banana.yaml`, `orange.yaml`)

The system produces a structured Pydantic-validated assessment containing:

```text
Estimated remaining shelf life (days)
Estimated range (low–high days)
Spoilage risk (LOW / MEDIUM / HIGH)
Urgency
Confidence
Risk factors & explanations
Missing information
Supporting evidence citations
Data quality classification
```

Example:

```text
Estimated remaining shelf life: 3.5 days
Estimated range: 2–5 days
Spoilage risk: HIGH
Urgency: HIGH
Confidence: 65%
```

### Important

TAZA currently treats shelf life as an **evidence-grounded AI estimate**, not a scientifically calibrated regression prediction.

A future version can use historical spoilage outcomes to train and calibrate a dedicated shelf-life prediction model.

---

## 🔎 4. RAG-Based Agricultural Knowledge

TAZA uses **Retrieval-Augmented Generation (RAG)** to ground AI reasoning in produce-specific post-harvest Markdown knowledge bases (`backend/ai_services/ai/knowledge/`).

```text
Batch Information
      ↓
Semantic Query (build_retrieval_query)
      ↓
Sentence Transformer (local_files_only fallback)
      ↓
FAISS Vector Search (filtered by produce)
      ↓
Relevant Agricultural Knowledge
      ↓
Ollama / Gemini / GLM
      ↓
Pydantic-Validated Structured Assessment
```

Current embedding model:

```text
sentence-transformers/all-MiniLM-L6-v2
```

Vector database:

```text
FAISS (faiss-cpu)
```

This retrieves produce-relevant post-harvest guidance (ripening, spoilage, storage, post-harvest handling) rather than relying solely on an LLM's internal knowledge.

---

## 🤖 5. AI Provider Flexibility

TAZA uses a unified `AIProvider` abstraction (`backend/ai_services/ai/providers/`) so the AI layer is not permanently tied to a single LLM provider.

Supported providers:

* **Ollama** (local, free, no API key required — default in `.env.example`)
* **Google Gemini** (`GEMINI_API_KEY`, JSON response mode, configurable timeout)
* **GLM / Zhipu AI** (`GLM_API_KEY`, OpenAI-compatible endpoint)

This allows the system to switch between:

```text
Cloud AI
   or
Local AI
```

depending on cost, latency, privacy, and deployment requirements.

---

## 🎯 6. Deterministic Decision Engine

This is where TAZA goes beyond image classification.

The Python Layer 3 decision engine (`backend/ai_services/ai/decision/`) considers:

* Batch quantity (kg)
* Remaining shelf life (safe transport window = low end of range − 12h handling buffer)
* Spoilage risk & batch condition (`GOOD`, `MIXED`, `POOR`)
* Market demand (kg)
* Market price (₹/kg)
* Transport time (hours)
* Transport cost (₹)
* Destination feasibility within safe shelf-life window
* Available market capacity

It recommends:

### 🟢 SELL

Normal sale is feasible and demand absorbs the batch.

### 🟡 DISCOUNT

The produce is still usable, but time or remaining demand is limited — discounting helps move inventory before spoilage.

### 🔄 REDISTRIBUTE

Move inventory to another feasible market where it can be sold before deterioration.

### 🆘 RESCUE

Route unsafe or unsellable produce (`POOR` batch condition — majority spoiled) to alternative rescue channels (processing, animal feed, or disposal per applicable rules) rather than normal sale, discount, or redistribution.

---

## 🔐 Why Is the Decision Engine Deterministic?

TAZA deliberately does **not** allow an LLM to freely decide quantities, feasibility, or routes.

Instead:

```text
LLM
 ↓
Reasoning / Operational Explanation

Python Decision Engine
 ↓
Numerical Decisions & Hard Safety Rules
```

The deterministic engine remains the single source of truth for:

* Allocation quantities
* Route feasibility checks
* Market capacity bounds
* Transport constraints
* Food-safety `POOR` → `RESCUE` enforcement (cannot be overridden by an LLM)
* Expected waste
* Estimated recovered value

This prevents an LLM from hallucinating operational numbers.

---

## 🤖 Optional AI Agent & Inventory Q&A

TAZA exposes three distinct intelligence/decision paths:

1. **`POST /decision` (Python Layer 3)** — Pure deterministic decision engine. No LLM required.
2. **`POST /decision/agent` (Python Layer 3b)** — Runs the exact same deterministic decision engine first, then adds natural-language operational explanation (`agent_explanation`, `agent_notes`). Falls back cleanly to engine reasoning if the LLM fails or returns invalid JSON. Triggered lazily from Express via `POST /api/batches/:batchId/analyze/insights` or `GET/POST /api/predictions/:batchId/insights`.
3. **`POST /api/agent/query` (Express Ops Agent)** — Deterministic inventory Q&A backed directly by live MongoDB `Batch` records and `waste.service.js` metrics (no LLM, no fabricated numbers). Answers questions about what to sell first, which batch can travel farthest, and current waste estimates.

---

## 🧱 7. Full-Stack Application Backend (Node.js / Express + MongoDB)

The Express 5 backend (`backend/`) serves as the authoritative REST API, persistence layer, and integration gateway between the React frontend and Python AI service:

* **Batch Lifecycle Management**: Full CRUD with pagination, sorting, filtering (`produceType`, `status`, `currentLocation`), auto-generated human-readable batch codes (`<PREFIX>-<TIMESTAMP>`), `resolveBatchParam` middleware accepting either MongoDB ObjectIds or `batchCode`, and cascading deletes across 5 child collections.
* **In-Memory Multi-Image Pipeline**: `multer.memoryStorage()` accepts up to 8 images (10 MB max each, `image/*` MIME validation) and streams buffers straight through `axios` + `form-data` to FastAPI `/analyze-batch` — zero disk writes in Express.
* **Reliability & Data Integrity**:
  * Per-batch in-process concurrency guard (`409 Conflict` on duplicate simultaneous analysis submissions).
  * Server-derived `harvestAgeDays` from `Batch.harvestDate` (clamping timezone artefacts up to 24h ahead to `0`).
  * Compensating rollback on partial multi-collection writes (deletes child documents in reverse order and loudly logs orphan IDs if cleanup fails — compatible with standalone MongoDB without replica-set transactions).
  * Strict prediction source separation (`ml_python_service` vs `heuristic_mock`) — newer heuristic estimates never overwrite an ML analysis cache or hide it from default reads.
  * Action-type consistency mapping (e.g., Python `SELL` headline whose top allocation is a remote `REDISTRIBUTE` is persisted as `MOVE_TO_MARKET`).
* **Heuristic Fallback Engine**: Independent JS-based freshness scoring, `Q10 = 2` shelf-life estimation, union-style spoilage probability, transport spoilage, P&L profit/loss analysis, and priority-ordered rule engine (`URGENT_SELL`, `DISCOUNT`, `MOVE_TO_MARKET`, `SELL_LOCAL`, `HOLD`, `PROCESS`, `REDIRECT`) for batches without CV images.
* **Market Data Separation**:
  * `MarketPrice` — generic reference prices (auto-seeded on first DB connection with clearly labeled `source: "demo_seed"`, `isEstimate: true` records).
  * `MarketDemand` — real, user-provided per-batch demand, prices, and routes (`source: "user_provided"`), validated against bounds mirroring Python's Pydantic schema before forwarding untouched to `/decision`.
* **Digital Batch Passport & Traceability**: Chronological event timeline combining batch creation, inspections, predictions, and recommendations (`GET /api/traceability/:batchId`), plus supply-chain stage summary (`GET /api/traceability/supply-chain/summary`).
* **Dashboard Aggregations**: MongoDB aggregation pipelines for status summaries, urgent batch queues, recent recommendation counts, and estimated spoilage/value-at-risk metrics.
* **Authentication Foundation**: User registration/login with `bcryptjs` password hashing (`select: false`, safe `toJSON()`), JWT signing/verification, and `authenticate` / `optionalAuthenticate` / `authorize` middleware.
* **Centralized Error Handling & Logging**: `MLServiceError` normalizes FastAPI validation arrays and unreachable-service (`503`) / incomplete-response (`502`) errors; global `errorMiddleware` converts Mongoose `CastError` (`400`), `ValidationError` (`422`), and duplicate key `11000` (`409`). Structured timestamped logger.
* **Dockerized Backend**: Ships with a `node:20-alpine` [Dockerfile](backend/Dockerfile).

---

## 📊 Example

Consider a batch:

```text
Produce: Banana
Quantity: 500 kg
```

Market information:

```text
Chandigarh
Demand: 100 kg
Price: ₹45/kg

Ludhiana
Demand: 350 kg
Price: ₹44/kg

Delhi
Demand: 1000 kg
Price: ₹42/kg
```

Routes:

```text
Chandigarh → 2 hours
Ludhiana   → 3 hours
Delhi      → 6 hours
```

The decision engine may produce an allocation such as:

```text
100 kg → Chandigarh
350 kg → Ludhiana
50 kg  → Delhi
```

Result:

```text
Allocated: 500 kg
Expected waste: 0 kg
Recovered value: ₹20,300
```

> This is a demonstration scenario using supplied market and route data, not real-time market data.

---

# 🏗️ Architecture

```text
                          ┌──────────────────────────────┐
                          │        React Frontend        │
                          │  React 19 · Vite · Tailwind  │
                          │  Recharts · i18next (en/hi/mr)│
                          └──────────────┬───────────────┘
                                         │ REST (JSON / multipart)
                                         ▼
                          ┌──────────────────────────────┐
                          │     Express 5 Backend        │
                          │  12 Routes · 12 Controllers  │
                          │  14 Services · 5 Middleware  │
                          └──────────────┬───────────────┘
                                         │
                        ┌────────────────┴────────────────┐
                        │                                 │
                        ▼                                 ▼
              ┌──────────────────┐             ┌────────────────────────┐
              │     MongoDB      │             │   FastAPI AI Service   │
              │  8 Active Models │             │     (Python 3.11+)     │
              │  (Mongoose 9.9)  │             └────────────┬───────────┘
              └──────────────────┘                          │
                                         ┌──────────────────┼──────────────────┐
                                         │                  │                  │
                                         ▼                  ▼                  ▼
                                ┌────────────────┐ ┌────────────────┐ ┌────────────────┐
                                │    Layer 1     │ │    Layer 2     │ │    Layer 3     │
                                │ MobileNetV3-L  │ │  FAISS + LLM   │ │ Deterministic  │
                                │  CV Classifier │ │   Shelf Life   │ │ Decision Engine│
                                └────────────────┘ └────────────────┘ └────────┬───────┘
                                                                               │
                                                                               ▼
                                                                      ┌────────────────┐
                                                                      │   Layer 3b     │
                                                                      │ Optional LLM   │
                                                                      │  Explanation   │
                                                                      └────────────────┘
```

---

# 🧩 Technology Stack

## Frontend (`frontend/`)

* React `19.2`, Vite `8.2`, JavaScript (ESM)
* Tailwind CSS `3.4`, PostCSS, Autoprefixer
* React Router `7.18`
* Recharts `3.10`, Framer Motion `13`, Lucide React
* i18next / react-i18next (`en`, `hi`, `mr`)
* Axios, oxlint

## Application Backend (`backend/`)

* Node.js (ESM), Express `5.2`, `cors`, `dotenv`
* MongoDB & Mongoose `9.9`
* Multer `2.0` (in-memory multipart uploads)
* Axios `1.19` & `form-data` (Express → FastAPI proxy)
* `jsonwebtoken` & `bcryptjs` (JWT auth + password hashing)
* Node.js built-in test runner (`node --test`), `nodemon`
* Docker (`node:20-alpine`)

## AI Backend (`backend/ai_services/`)

* Python `3.11+`, FastAPI, Uvicorn, Pydantic v2, `python-multipart`, PyYAML, `python-dotenv`, `pytest`

## Computer Vision

* PyTorch, `torchvision` (`mobilenet_v3_large`), Pillow, NumPy

## RAG

* Sentence Transformers (`sentence-transformers/all-MiniLM-L6-v2`)
* FAISS (`faiss-cpu`)

## Generative AI

* Ollama (local)
* Google Gemini
* GLM / Zhipu AI

---

# 🔄 End-to-End Workflow

```text
1. Create Batch (auto-generated batchCode, stored harvestDate)
       ↓
2. Upload 1–8 Produce Images + Optional Storage Context
       ↓
3. Multer Memory Middleware Validates Files (image/*, ≤10 MB each)
       ↓
4. Express Streams Multipart Payload → FastAPI /analyze-batch
       ↓
5. Computer Vision Classifies Images (6 classes) & Freshness Score
       ↓
6. Deterministic Batch Condition Check (GOOD / MIXED / POOR)
       ↓
7. RAG Retrieves Produce-Specific Post-Harvest Knowledge (FAISS)
       ↓
8. LLM Generates Validated Shelf-Life & Spoilage-Risk Assessment
       ↓
9. Enter Real Market Demand, Prices & Routes (PUT /market-data)
       ↓
10. Deterministic Decision Engine Computes Optimal Allocation
       ↓
11. Inspection, Prediction, Recommendation & Batch Cache Saved in MongoDB
       ↓
12. Digital Batch Passport Updated + Optional AI Insights (/insights)
```

---

# 🌐 API Reference

## Express Backend (`http://localhost:5000`) — 42 Canonical Endpoints

| Group | Method & Path | Notes |
| --- | --- | --- |
| **Health** | `GET /api/health` | Service liveness check |
| **Auth** | `POST /api/auth/register`, `POST /api/auth/login`, `GET /api/auth/me`, `PUT /api/auth/me` | Also aliased at `/auth/*`; only `/me` routes enforce JWT `authenticate` |
| **Batches** | `POST /api/batches`, `GET /api/batches`, `GET /api/batches/:id`, `PUT /api/batches/:id`, `PATCH /api/batches/:id`, `DELETE /api/batches/:id` | Accepts ObjectId or `batchCode`; cascading delete across 5 child models |
| **Inspections** | `POST /api/batches/:batchId/inspections`, `GET /api/batches/:batchId/inspections`, `GET /api/batches/:batchId/inspections/:inspectionId`, `DELETE /api/batches/:batchId/inspections/:inspectionId` | `MANUAL` / `IMAGE` / `SENSOR` inspection records |
| **AI Analysis** | `POST /api/batches/:batchId/analyze`, `POST /api/batches/:batchId/analyze/insights`, `GET /api/batches/:batchId/analyze/insights` | Multipart upload (`images`, 1–8 files) → FastAPI pipeline; lazy LLM insights |
| **Market Demand & Decision** | `PUT /api/batches/:batchId/market-data`, `GET /api/batches/:batchId/market-data`, `POST /api/batches/:batchId/decision` | Real user-provided demand/routes; forwards directly to Python `/decision` |
| **Predictions** | `POST /api/predictions/:batchId/run`, `GET /api/predictions/:batchId`, `GET /api/predictions/:batchId/history`, `GET /api/predictions/:batchId/insights`, `POST /api/predictions/:batchId/insights` | Supports `?source=ml\|heuristic\|any` (defaults to ML preferred) |
| **Market Prices** | `GET /api/market/prices`, `GET /api/market/markets`, `POST /api/market/prices`, `GET /api/market/opportunities/:batchId` | Reference prices (`demo_seed` labeled `isEstimate: true`) & ranking |
| **Profit** | `POST /api/profit/:batchId/analyze`, `GET /api/profit/:batchId`, `GET /api/profit/:batchId/history` | P&L per market; flags missing cost inputs |
| **Recommendations** | `GET /api/recommendations`, `POST /api/recommendations/:batchId/generate`, `GET /api/recommendations/:batchId`, `GET /api/recommendations/:batchId/history` | JS rule-based decision engine across predictions + P&L |
| **Dashboard** | `GET /api/dashboard/overview`, `GET /api/dashboard/urgent` | Inventory aggregations, waste metrics, urgent batch queue |
| **Traceability** | `GET /api/traceability/supply-chain/summary`, `GET /api/traceability/:batchId` | Chronological digital batch passport & stage summary |
| **Ops Agent** | `POST /api/agent/query` | Deterministic MongoDB-backed inventory Q&A |

## Python AI Service (`http://localhost:8000`) — 6 Endpoints

```http
GET  /                   # Service metadata & endpoint list
GET  /health             # Configured provider & RAG retriever readiness

POST /analyze-batch      # Full pipeline: CV -> shelf-life -> deterministic decision
POST /assess-shelf-life  # Layer 2 RAG + LLM shelf-life assessment only

POST /decision           # Layer 3 deterministic decision engine only
POST /decision/agent     # Layer 3 decision engine + optional LLM explanation
```

### `/analyze-batch`

Main orchestration endpoint:

```text
Images + Storage + Market/Route JSON
  ↓
Layer 1: CV (MobileNetV3-Large)
  ↓
Layer 2: Shelf-Life (RAG + LLM)
  ↓
Layer 3: Deterministic Decision Engine
  ↓
Combined AnalyzeBatchResult
```

### `/assess-shelf-life`

Runs the AI-assisted, evidence-grounded shelf-life assessment.

### `/decision`

Runs the deterministic decision engine with zero LLM calls.

### `/decision/agent`

Runs the deterministic decision engine and layers optional AI-generated operational reasoning without modifying any computed numbers.

---

# 🗄️ MongoDB Data Models (`backend/src/models/`)

| Model | Purpose | Key Indexes / Notes |
| --- | --- | --- |
| `Batch` | Physical produce consignment, storage env, cached latest prediction fields | Unique `batchCode`; `(produceType, status)`, `currentLocation`, `harvestDate` |
| `QualityInspection` | `MANUAL` / `IMAGE` / `SENSOR` inspection records | References `Batch` via `batchId` |
| `Prediction` | Freshness, shelf life, spoilage risk, `source`, full Layer 2/3 payloads, lazy `aiInsights` | `(batchId, createdAt: -1)`; refs `Batch` & `QualityInspection` |
| `Recommendation` | Actionable decision (`SELL_LOCAL`, `MOVE_TO_MARKET`, `DISCOUNT`, `PROCESS`, `REDIRECT`, `HOLD`, `URGENT_SELL`) | `(batchId, createdAt: -1)`; refs `Batch`, `Prediction`, `ProfitAnalysis` |
| `ProfitAnalysis` | Per-market revenue, spoilage loss, costs, expected profit, missing inputs | `(batchId, createdAt: -1)`; refs `Batch` & `Prediction` |
| `MarketDemand` | Real user-provided demand, price, and route inputs for `/decision` | `(batchId, createdAt: -1)`; immutable `source: "user_provided"` |
| `MarketPrice` | Reference market price observations | `(produceType, location, observationDate: -1)`; demo seed labeled `isEstimate: true` |
| `User` | Accounts, roles (9 roles), bcrypt password hash | Unique `email`; `password` excluded by default |
| `SensorReading` | *Empty placeholder file (not implemented)* | Reserved for future IoT sensor ingestion |

---

# 📁 Project Structure

```text
taza-main/
├── backend/
│   ├── Dockerfile
│   ├── package.json
│   ├── .env.example
│   ├── src/
│   │   ├── app.js                     # Express app, middleware & route mounting
│   │   ├── server.js                  # MongoDB connect & server startup (0.0.0.0:5000)
│   │   ├── config/
│   │   │   ├── db.js                  # Mongoose connect + demo market price seeding
│   │   │   ├── env.js                 # Environment config
│   │   │   └── redis.js               # Empty placeholder (Redis not implemented)
│   │   ├── controllers/               # 12 domain controllers
│   │   ├── middleware/                # auth, error, resolveBatch, upload, validation
│   │   ├── models/                    # 8 active Mongoose models (+ empty SensorReading.js)
│   │   ├── routes/                    # 12 route modules (42 canonical endpoints)
│   │   ├── services/                  # 14 services including mlProxy.service.js
│   │   └── utils/                     # calculations, jwt, logger, response
│   ├── tests/
│   │   ├── analysis.test.js           # 25 contract/integration tests (stubbed DB & AI)
│   │   ├── prediction-source.test.js  # 7 source-separation tests (stubbed DB)
│   │   └── *.test.js                  # 3 empty placeholders (batch, prediction, recommendation)
│   └── ai_services/
│       ├── requirements.txt           # Full training + serving dependencies
│       ├── configs/train_config.yaml
│       ├── saved_models/              # Trained checkpoint + evaluation_report.json
│       ├── src/                       # Dataset, MobileNetV3 model, train/eval, inference
│       └── ai/
│           ├── .env.example
│           ├── requirements.txt       # Serving API dependencies
│           ├── main.py                # FastAPI entrypoint
│           ├── api/                   # /analyze-batch, /assess-shelf-life, /health
│           ├── vision/                # Wrapper around FreshnessPredictor
│           ├── rag/                   # Ingest, MiniLM embeddings, FAISS store, retriever
│           ├── knowledge/             # Apple, banana, orange post-harvest Markdown docs
│           ├── shelf_life/            # Profiles, prompts, schema, assessment orchestration
│           ├── decision/              # Schema, calculations, greedy optimizer, engine, routes
│           ├── agent/                 # Tools, prompts, LLM explanation runner + fallback
│           ├── providers/             # Ollama, Gemini, GLM abstractions
│           └── tests/                 # 44 pytest tests (agent, decision engine, shelf life)
├── frontend/
│   ├── package.json
│   ├── .env.example / .env            # VITE_API_BASE_URL=http://localhost:5000/api
│   └── src/
│       ├── api/                       # Axios client + 8 domain API wrappers
│       ├── components/                # layout, dashboard, inspection, agent, traceability, ui
│       ├── context/                   # AppContext, PageHeaderContext
│       ├── hooks/                     # Domain data-fetching hooks
│       ├── i18n/                      # en, hi, mr locale files
│       └── pages/                     # Landing, Auth, Dashboard, Analyze, Batches, Traceability, Roles
├── CHANGES.md
└── README.md
```

---

# ⚙️ Local Development

## 1. Clone

```bash
git clone <repository-url>
cd taza-main
```

---

## 2. Python AI Service

Create and activate a virtual environment inside `backend/ai_services/`:

```bash
cd backend/ai_services
python -m venv .venv
```

### Windows

```bash
.venv\Scripts\activate
```

### Linux/macOS

```bash
source .venv/bin/activate
```

Install dependencies:

```bash
pip install -r ai/requirements.txt
```

Configure `backend/ai_services/ai/.env` (copy from `ai/.env.example`):

```env
AI_PROVIDER=ollama
OLLAMA_MODEL=qwen2.5:7b
OLLAMA_BASE_URL=http://localhost:11434

# Or use Gemini:
# AI_PROVIDER=gemini
# GEMINI_API_KEY=your_api_key
# GEMINI_MODEL=gemini-1.5-flash

# Or use GLM / Zhipu AI:
# AI_PROVIDER=glm
# GLM_API_KEY=your_api_key
# GLM_MODEL=glm-4-flash

EMBEDDING_MODEL=sentence-transformers/all-MiniLM-L6-v2
LOG_LEVEL=INFO
```

> Never commit `.env` files or API keys to Git.

Build (or rebuild) the FAISS RAG index if knowledge docs change:

```bash
python -m ai.rag.build_index
```

Start FastAPI:

```bash
uvicorn ai.main:app --reload --port 8000
```

Interactive API documentation:

```text
http://localhost:8000/docs
```

---

## 3. Express Backend

```bash
cd backend
npm install
```

Configure `backend/.env` (copy from `backend/.env.example`):

```env
PORT=5000
NODE_ENV=development
MONGODB_URI=mongodb://localhost:27017/taza
AI_SERVICE_URL=http://localhost:8000
JWT_SECRET=change-me-to-a-long-random-string
JWT_EXPIRES_IN=7d
AI_SERVICE_TIMEOUT_MS=120000
```

Start in development mode:

```bash
npm run dev
```

Or run with Docker:

```bash
docker build -t taza-backend .
docker run -p 5000:5000 --env-file .env taza-backend
```

---

## 4. React Frontend

```bash
cd frontend
npm install
```

Create `frontend/.env`:

```env
VITE_API_BASE_URL=http://localhost:5000/api
```

Start:

```bash
npm run dev
```

---

# 🧪 Testing

### Express Backend (`node --test`)

```bash
cd backend
npm test
```

Verified result: **32 implemented tests passing, 0 failing** (`tests/analysis.test.js`: 25 tests, `tests/prediction-source.test.js`: 7 tests). *(Note: `batch.test.js`, `prediction.test.js`, and `recommendation.test.js` are empty placeholders that Node counts as 3 empty subtests, producing `35/35` in TAP output.)*

These tests exercise the real Express app, routing, Multer, `mlProxy.service.js`, controllers, and Mongoose schema validation, using stubbed in-memory DB methods and a local HTTP stub for Python.

### Python AI Service (`pytest`)

```bash
cd backend/ai_services
pytest ai/tests/ -v
```

Verified result: **44/44 passed** (`test_agent.py`: 5, `test_decision_engine.py`: 15, `test_shelf_life.py`: 24).

The decision engine is independently testable without requiring a live LLM.

### Frontend Build

```bash
cd frontend
npm run build
```

---

# 🔬 Current Limitations

TAZA is currently an MVP/prototype with clearly documented boundaries and areas for further hardening:

### Authentication & Access Control
JWT `authenticate` middleware is currently mounted only on `GET/PUT /api/auth/me`. Domain routes (`/api/batches`, `/api/predictions`, `/api/market`, `/api/profit`, `/api/recommendations`, `/api/dashboard`, `/api/traceability`, `/api/agent`) do not enforce authentication or RBAC yet, and `env.js` includes a dev fallback `JWT_SECRET`.

### Caching, Queues & Concurrency
`backend/src/config/redis.js` is currently an empty placeholder — Redis caching, job queues, and distributed locking are **not implemented**. Duplicate-analysis prevention uses an in-memory `Set` effective for a single Express process only.

### Database Transactions & Image Storage
`analyzeBatchController` uses best-effort compensating rollback (`deleteOne` in reverse order) to stay compatible with standalone MongoDB rather than replica-set multi-document transactions. Uploaded images are streamed in memory directly to FastAPI and are **not persisted** (`imageUrl` is saved as `null`).

### Computer Vision
The reported classification performance comes from a held-out dataset split (`2,698` images). Real-world performance across lighting conditions, camera types, backgrounds, cultivars, packaging, and different markets requires additional field validation.

### Shelf-Life & Spoilage Probability
The current shelf-life layer is **AI-assisted and evidence-grounded**, not yet calibrated against a large real-world spoilage dataset. Because the Python AI service returns categorical spoilage risk (`LOW` / `MEDIUM` / `HIGH`), Express maps it to coarse numeric proxies (`0.15` / `0.5` / `0.8`) for dashboard and waste math.

### Market Data & Demo Content
The decision engine operates on **user-supplied** market demand and route inputs (`MarketDemand`). Reference `MarketPrice` records are auto-seeded demo data (`isEstimate: true`). Role-specific frontend dashboards (`frontend/src/pages/roles/*`) still use hard-coded sample figures, and `SensorReading.js` is an empty placeholder. Real deployments should integrate live market, logistics, and IoT sensor feeds.

### Produce Coverage
The trained CV model and RAG knowledge base currently cover:

```text
Apple
Banana
Orange
```

Additional produce categories require labeled data, model validation, and corresponding post-harvest knowledge docs.

---

# 🔮 Future Roadmap

## Phase 1 — Current

* [x] Freshness classification (`mobilenet_v3_large`, apple/banana/orange)
* [x] Batch-level analysis & `GOOD` / `MIXED` / `POOR` labeling
* [x] RAG knowledge retrieval (FAISS + `all-MiniLM-L6-v2`)
* [x] AI-assisted shelf-life assessment (Ollama / Gemini / GLM)
* [x] Deterministic decision engine with hard `POOR` → `RESCUE` safety rule
* [x] Express 5 + MongoDB REST API (42 canonical endpoints, 8 active models)
* [x] Digital batch passport & traceability timeline
* [x] Heuristic fallback engines (freshness, shelf life, spoilage, P&L, recommendations)
* [x] User-provided market demand & route persistence
* [x] Optional AI insights agent & deterministic inventory Q&A agent
* [x] Automated backend (`node --test`) & AI service (`pytest`) test suites

## Phase 2

* [ ] Enforce JWT `authenticate` & RBAC middleware across all domain routes
* [ ] Redis caching, queues, and distributed locks
* [ ] Live IoT sensor ingestion (`SensorReading`)
* [ ] Real-time market APIs (e.g., Agmarknet) & live frontend role dashboards
* [ ] Object storage persistence for uploaded inspection images
* [ ] Dynamic pricing & route optimization
* [ ] More produce categories
* [ ] Human review workflow & production monitoring

## Phase 3

Collect historical operational data:

```text
Batch
+
Environment
+
CV
+
Storage
+
Decision
+
Actual outcome
```

Then train and calibrate dedicated predictive models for:

* Shelf life
* Spoilage probability
* Demand
* Pricing
* Waste prediction

---

# 🌍 Long-Term Vision

TAZA can evolve from a produce inspection system into a complete **perishable inventory intelligence platform**.

```text
                    TAZA
                      │
       ┌──────────────┼──────────────┐
       │              │              │
       ▼              ▼              ▼
   QUALITY        INVENTORY       MARKET
   INTELLIGENCE   INTELLIGENCE    INTELLIGENCE
       │              │              │
       └──────────────┼──────────────┘
                      ▼
                DECISION ENGINE
                      │
          ┌───────────┼───────────┐
          ▼           ▼           ▼
        SELL       REDISTRIBUTE  RESCUE
                      │
                      ▼
                LESS WASTE
```

The long-term goal is not simply to detect spoiled produce.

It is to **intervene early enough to prevent avoidable waste.**

---

# 🏆 Why TAZA?

Most freshness systems stop at:

> **"This fruit is fresh/rotten."**

TAZA asks:

> **"Given the condition, remaining shelf life, market demand and logistics constraints, what should we do next?"**

That turns computer vision into an **operational decision-making system**.

---

# 📜 Disclaimer

TAZA is a prototype designed for decision support and waste-reduction workflows.

AI-generated shelf-life estimates should not be treated as a substitute for food-safety regulations, professional inspection, or laboratory testing.

---

# 🌱 TAZA

### Predict. Decide. Reduce Waste.

**From produce images to actionable decisions — before food becomes waste.**
