# Technical Assessment Platform

Production-grade technical assessment platform for engineering roles (Software, Backend, Frontend, Data, ML, AI, Full Stack).

## Design docs

- [Architecture](docs/ARCHITECTURE.md) — system diagram and design
- [Folder structure](docs/FOLDER_STRUCTURE.md) — backend and frontend layout
- [Database schema](docs/DATABASE_SCHEMA.md) — Postgres schema

## Stack

- **Backend:** FastAPI, SQLAlchemy 2 (async), Pydantic, JWT, Celery, Redis, Postgres
- **Frontend:** (Planned) Next.js
- **Infra:** Docker, Kubernetes-ready

## Quick start

### Backend (local)

```bash
cd backend
python -m venv .venv
source .venv/bin/activate   # or .venv\Scripts\activate on Windows
pip install -r requirements.txt
cp .env.example .env        # set SECRET_KEY and DATABASE_URL
# Ensure Postgres and Redis are running
alembic upgrade head        # run migrations
uvicorn app.main:app --reload
```

API: http://localhost:8000  
Docs: http://localhost:8000/docs  

### Docker

```bash
docker-compose up -d
# Backend: http://localhost:8000
```

### CI

GitHub Actions: lint (ruff) and test on push/PR to `main` or `develop`.

## Modules

- **Auth** — login, refresh, register (JWT, RBAC)
- **Users** — profile, CRUD
- **Assessments** — templates and assessments (recruiter)
- **Submissions** — create, submit (candidate)
- **Evaluations** — get run results, scorecards

Evaluation runs are enqueued via Celery; sandbox execution and full scoring pipeline are wired for extension.

## License

Proprietary / internal use.
