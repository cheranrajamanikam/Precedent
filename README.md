# PRECEDENT — AI-Powered Pharmaceutical Manufacturing Quality Intelligence

> **Advisory Quality Intelligence Prototype**  
> All records and metrics are synthetic (`is_synthetic=True`). Outputs are strictly advisory and require qualified human review. This project is a prototype and is **not** GMP-validated or 21 CFR Part 11 compliant.

PRECEDENT is an AI-assisted quality intelligence platform for pharmaceutical manufacturing operations. It combines deviation intake, a 4-agent investigation workflow (`INVESTIGATOR` → `SKEPTIC` → `AUDITOR` → `SYNTHESIZER`), a database-backed institutional memory layer with an optional Hindsight external API client, human-in-the-loop recommendation review, CAPA lifecycle tracking, and effectiveness monitoring.

---

## Table of Contents

- [Features](#features)
- [Architecture](#architecture)
- [Technology Stack](#technology-stack)
- [Project Structure](#project-structure)
- [Installation & Setup](#installation--setup)
- [Environment Configuration](#environment-configuration)
- [Running the Application](#running-the-application)
- [Testing](#testing)
- [API Endpoints](#api-endpoints)
- [Screenshots](#screenshots)
- [Security & Known Limitations](#security--known-limitations)
- [Future Improvements](#future-improvements)
- [Additional Documentation](#additional-documentation)
- [License](#license)

---

## Features

- **Deviation Registry:** Create, list, filter, and inspect synthetic manufacturing deviations with plant, line, equipment, failure mode, and severity metadata.
- **4-Agent Investigation Pipeline:**
  - **Investigator:** Uses Groq LLM (`llama-3.3-70b-versatile` by default) when `GROQ_API_KEY` is configured, or falls back deterministically to structured findings.
  - **Skeptic:** Deterministic check flagging historical recurrences, unsupported causal claims, and missing evidence.
  - **Auditor:** Deterministic traceability and documentation-gap checklist prior to QA review.
  - **Synthesizer:** Combines agent outputs and plant-scoped historical evidence into advisory proposed actions with explicit uncertainty notes and `requires_human_approval: true`.
- **Institutional Memory Layer (Retain / Recall / Reflect):**
  - Typed memory events, role-based tagging (`INVESTIGATOR` / `SKEPTIC` / `AUDITOR`), evidence citation resolution, and plant-scoped recall.
  - Per-plant and global Memory ON/OFF governance enforced server-side.
  - Transactional outbox (`SyncEngine`) for retry-safe synchronization to an external Hindsight API when credentials are configured, with local SQL persistence otherwise.
- **Human Review & CAPA Tracking:** Record approve/reject/review decisions with reviewer rationale while preserving the original AI recommendation; create CAPAs and record longitudinal effectiveness assessments.
- **Calibration & Pre-Audit Inspector Views:** Aggregate effectiveness/recurrence calibration metrics and advisory inspector checklists with linked evidence record IDs.
- **Resilient Frontend Dashboard:** 10 React views (`Overview`, `Deviations`, `Investigation`, `Recommendations`, `Precedents`, `CAPA`, `Effectiveness`, `Analytics`, `Memory`, `Inspector`) with clearly labeled in-memory synthetic fallback data when the backend is offline.

---

## Architecture

```text
React 18 + TypeScript + Vite Dashboard (localhost:3000)
        │  REST /api/v1 (Vite proxy or VITE_API_URL)
        ▼
FastAPI Backend (backend/app/main.py)
        ├── AgentOrchestrator
        │     ├── InvestigatorAgent  (Groq LLM or deterministic fallback)
        │     ├── SkepticAgent       (deterministic)
        │     ├── AuditorAgent       (deterministic)
        │     └── SynthesizerAgent   (deterministic synthesis)
        ├── HindsightAdapter (MemoryAdapter protocol)
        │     ├── RetainEngine / RecallEngine / ReflectEngine
        │     ├── EvidenceResolution / Role Tagging
        │     ├── MemoryGovernance (ON/OFF enforcement)
        │     ├── CalibrationEngine
        │     └── SyncEngine (outbox pattern) ──► Optional HindsightClient (HTTPS)
        └── SQLAlchemy 2.x ORM (SQLite default / PostgreSQL via DATABASE_URL)
```

---

## Technology Stack

| Layer | Technologies |
| --- | --- |
| **Backend** | Python 3.10+, FastAPI, Uvicorn, Pydantic v2, pydantic-settings, SQLAlchemy 2.x, Alembic, HTTPX, Groq SDK |
| **Database** | SQLite (default for local development), PostgreSQL 16 (via `psycopg` / Docker Compose) |
| **Frontend** | React 18, TypeScript 5.6, Vite 6, Tailwind CSS 3, React Router v6, Axios, Recharts, Lucide React |
| **Testing** | Pytest |
| **Containerization** | Docker & Docker Compose (backend service + PostgreSQL 16) |

---

## Project Structure

```text
.
├── backend/
│   ├── app/
│   │   ├── agents/          # Investigator, Skeptic, Auditor, Synthesizer
│   │   ├── api/v1/          # FastAPI router (/api/v1/*)
│   │   ├── core/            # Settings & SQLAlchemy database setup
│   │   ├── memory/          # Retain/recall/reflect, governance, tagging, calibration, sync, adapters
│   │   ├── models/          # SQLAlchemy ORM models
│   │   ├── orchestration/   # 4-agent workflow orchestrator
│   │   ├── repositories/    # Repository package placeholder
│   │   ├── schemas/         # Pydantic request/response contracts
│   │   ├── services/        # Groq LLM service & Hindsight high-level service
│   │   └── main.py          # FastAPI entrypoint & CORS configuration
│   ├── scripts/
│   │   └── seed_demo.py     # Synthetic demo plant seeder (plant_id=demo-plant)
│   ├── tests/               # Pytest unit & API test suite
│   ├── docker-compose.yml   # Local PostgreSQL 16 + API stack
│   ├── Dockerfile           # Backend container image
│   ├── MEMORY_LAYER_DOCUMENTATION.md
│   ├── README.md
│   ├── .env.example
│   └── requirements.txt
├── frontend/
│   ├── src/
│   │   ├── components/      # Shared UI, layout, and investigation visualizer
│   │   ├── context/         # Theme context
│   │   ├── pages/           # 10 application views
│   │   ├── services/        # Axios API client & offline demo fallback data
│   │   ├── types/           # TypeScript domain interfaces
│   │   └── utils/           # Class-name utilities
│   ├── .env.example
│   ├── package.json
│   ├── vite.config.ts
│   └── README.md
├── LICENSE                  # MIT License
└── README.md
```

---

## Installation & Setup

### Prerequisites

- **Python 3.10+**
- **Node.js 18+** and `npm`

### Backend Setup

```bash
cd backend

# Create and activate a virtual environment
python -m venv .venv

# Windows PowerShell:
.\.venv\Scripts\Activate.ps1
# Linux / macOS:
# source .venv/bin/activate

# Install dependencies
pip install -r requirements.txt

# Copy environment template
cp .env.example .env
# Windows PowerShell: Copy-Item .env.example .env
```

### Frontend Setup

```bash
cd frontend
npm install

# Copy environment template
cp .env.example .env
# Windows PowerShell: Copy-Item .env.example .env
```

---

## Environment Configuration

Never commit `.env` files or API keys. Only `.env.example` templates are tracked.

### Backend (`backend/.env.example`)

| Variable | Default | Description |
| --- | --- | --- |
| `APP_NAME` | `PRECEDENT API` | FastAPI application title |
| `ENVIRONMENT` | `development` | Runtime environment label |
| `DATABASE_URL` | `sqlite:///./precedent.db` | SQLAlchemy DB URL (SQLite default; supports PostgreSQL) |
| `GROQ_API_KEY` | *(empty)* | Optional Groq API key for LLM-backed Investigator analysis |
| `GROQ_MODEL` | `llama-3.3-70b-versatile` | Groq model identifier |
| `CORS_ORIGINS` | `http://localhost:3000,http://127.0.0.1:3000` | Comma-separated allowed origins |
| `MEMORY_MODE` | `mock` | Memory mode setting in `.env.example` |
| `HINDSIGHT_API_KEY` | *(empty)* | Optional external Hindsight API bearer token |
| `HINDSIGHT_ENDPOINT` | *(empty)* | Optional external Hindsight API base URL |
| `HINDSIGHT_TIMEOUT` | `30` | HTTP timeout in seconds for `HindsightClient` |
| `HINDSIGHT_MAX_RETRIES` | `3` | Retry count for `HindsightClient` |

### Frontend (`frontend/.env.example`)

| Variable | Default | Description |
| --- | --- | --- |
| `VITE_API_URL` | `http://127.0.0.1:8004` | Backend base URL used by Axios |

---

## Running the Application

### 1. Start the Backend

The frontend Vite proxy and `frontend/.env.example` target port **`8004`** by default:

```bash
cd backend
uvicorn app.main:app --host 127.0.0.1 --port 8004 --reload
```

- Health check: `http://127.0.0.1:8004/health`
- Interactive OpenAPI docs: `http://127.0.0.1:8004/docs`

> Note: `backend/Dockerfile`, `backend/docker-compose.yml`, and `backend/README.md` use port `8000` inside/for the container stack. If you run the backend on port `8000`, set `VITE_API_URL=http://127.0.0.1:8000` in `frontend/.env` and update the proxy target in `frontend/vite.config.ts`.

### 2. Seed Synthetic Demo Data (Optional)

```bash
cd backend
python -m scripts.seed_demo
```

### 3. Start the Frontend

```bash
cd frontend
npm run dev
```

Open `http://localhost:3000`. If the backend is not running, the dashboard stays usable using labeled synthetic demo data.

### 4. Docker Compose (Backend + PostgreSQL)

```bash
cd backend
docker compose up --build
```

---

## Testing

Run the backend automated test suite:

```bash
cd backend
python -m pytest -q
```

Frontend production build check:

```bash
cd frontend
npm run build
```

---

## API Endpoints

| Method | Path | Purpose |
| --- | --- | --- |
| `GET` | `/` | Root service banner |
| `GET` | `/health` | Health check |
| `GET` | `/api/v1/status` | API status |
| `POST` | `/api/v1/deviations` | Create a deviation record |
| `GET` | `/api/v1/deviations` | List deviations (`plant_id`, `limit`) |
| `GET` | `/api/v1/deviations/{deviation_id}` | Retrieve a single deviation |
| `POST` | `/api/v1/deviations/{deviation_id}/investigate` | Run 4-agent investigation |
| `GET` | `/api/v1/deviations/{deviation_id}/precedents` | Recall precedents for a deviation |
| `GET` | `/api/v1/recommendations/{recommendation_id}` | Retrieve a recommendation |
| `POST` | `/api/v1/recommendations/{recommendation_id}/review` | Submit human review decision |
| `POST` | `/api/v1/capas` | Create a CAPA record |
| `POST` | `/api/v1/capas/{capa_id}/effectiveness` | Record effectiveness assessment |
| `GET` | `/api/v1/effectiveness/queue` | List effectiveness checks |
| `GET` | `/api/v1/inspector/{deviation_id}` | Advisory inspector readiness output |
| `GET` | `/api/v1/memory/{deviation_id}` | Memory status for a deviation's plant |
| `POST` | `/api/v1/memory/retain` | Retain a memory event |
| `GET` | `/api/v1/memory/recall` | Recall plant-scoped memory events |
| `POST` | `/api/v1/memory/reflect` | Run structured precedent reflection |
| `POST` | `/api/v1/memory/governance` | Enable/disable memory globally or per plant |
| `GET` | `/api/v1/memory/governance/{plant_id}` | Query plant memory governance state |
| `GET` | `/api/v1/analytics/calibration` | Compute calibration metrics |
| `POST` | `/api/v1/memory/sync` | Reconcile outbox events with Hindsight |
| `GET` | `/api/v1/memory/sync/status` | Inspect outbox sync status |

---

## Screenshots

*Screenshots are not yet included in this repository. Add dashboard captures under `docs/screenshots/` and embed them here after running the frontend and backend locally.*

---

## Security & Known Limitations

- **No Secrets Committed:** `.env` files, private keys, logs, and local SQLite databases are excluded via `.gitignore`. API keys are redacted (`***<last4>`) in `HindsightClient` logs.
- **Dev-Only Docker Credentials:** `backend/docker-compose.yml` defines a local development PostgreSQL password (`precedent_dev_password`)—override it for any shared or non-local environment.
- **External Hindsight Integration Pending Credentials:** Live integration testing against an external Hindsight API requires `HINDSIGHT_API_KEY` and `HINDSIGHT_ENDPOINT` (see [`backend/MEMORY_LAYER_DOCUMENTATION.md`](backend/MEMORY_LAYER_DOCUMENTATION.md)).
- **LLM Fallback & Agent Scope:** Only `InvestigatorAgent` currently calls Groq when `GROQ_API_KEY` is configured; `SkepticAgent`, `AuditorAgent`, and `SynthesizerAgent` run deterministically.
- **No Production Auth/RBAC:** Full user authentication and multi-tenant authorization are out of scope for this prototype.
- **Schema Management:** Tables are created via `Base.metadata.create_all()` on startup; Alembic migrations should be configured for production deployments.
- **Regulatory Status:** Synthetic prototype only — not GMP-validated or 21 CFR Part 11 compliant.

---

## Future Improvements

- Add Alembic migrations to replace startup `create_all()` table creation.
- Complete live end-to-end QA against a real Hindsight API instance once credentials are provisioned.
- Align default backend ports (`8004` vs `8000`) across Docker Compose, backend README, and frontend config.
- Implement authentication, role-based access control, and signed audit trails.
- Add frontend unit/component tests and CI workflows (pytest + `npm run build`).
- Extend `SkepticAgent` and `AuditorAgent` with optional structured LLM verification.

---

## Additional Documentation

- [Backend Module README](backend/README.md)
- [Memory Layer Documentation](backend/MEMORY_LAYER_DOCUMENTATION.md)
- [Frontend README](frontend/README.md)

---

## License

Licensed under the [MIT License](LICENSE).
