# Distributed Rate Limiter with Priority Queue & Concurrency Control

A FastAPI service that enforces per-tenant request limits using a Redis-backed token bucket, with priority-aware handling and optional PostgreSQL-backed rate limiting.

## What it does

- Exposes HTTP endpoints to check/acquire rate-limit tokens and to wait for availability.
- Supports request priority levels (`CRITICAL`, `HIGH`, `MEDIUM`, `LOW`, `BATCH`) that influence processing/limiting behavior.
- Tracks and exposes metrics (per-tenant and global) and health status.
- Includes admin endpoints to reset limits and inspect current configuration.

## Tech stack

- Python, FastAPI, Uvicorn
- Redis (token bucket / distributed state)
- PostgreSQL (SQLAlchemy async engine; DB-backed limiter component)
- Pydantic / pydantic-settings
- Pytest, pytest-asyncio, httpx (tests)

## Project layout

- `main.py` – FastAPI app and API routes (`/api/v1/*`, `/health`, metrics/reset endpoints)
- `rate_limiter.py` – rate limiter implementations (Redis token bucket / PostgreSQL limiter)
- `models.py` – request/response models and priority enum
- `config.py` – settings loaded from environment (see code for fields)
- `database.py` – async DB engine/session setup
- `middleware.py` – logging/metrics middleware
- `tests/` – test suite
- `benchmark.py` – benchmarking script

## Setup

### Prerequisites

- Python 3.10+ (project includes `environment.yml`/`requirements.txt`)
- Redis running and reachable
- PostgreSQL running and reachable (for DB-backed components/migrations as configured)

### Install

```bash
python -m venv .venv
# Windows PowerShell
.venv\Scripts\Activate.ps1
pip install -r requirements.txt
```

Or with conda:

```bash
conda env create -f environment.yml
conda activate <env-name>
```

### Configure

The app reads settings from environment variables / `.env` (via `pydantic-settings`, see `config.py`). Typical values include database and Redis connection settings and server host/port.

## Run

```bash
python main.py
```

Or directly with uvicorn:

```bash
uvicorn main:app --reload
```

The API will serve on the configured host/port (default in code: `0.0.0.0:8000`).

## Usage example

Acquire a rate-limit token:

```bash
curl -X POST "http://localhost:8000/api/v1/acquire" ^
  -H "Content-Type: application/json" ^
  -d "{\"tenant_id\":\"tenant-a\",\"user_id\":\"user-1\",\"priority\":\"HIGH\",\"tokens\":1,\"timeout\":0}"
```

Check health:

```bash
curl http://localhost:8000/health
```

Get metrics:

```bash
curl http://localhost:8000/api/v1/metrics
```

## Tests

```bash
pytest
```
