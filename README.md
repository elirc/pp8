# Unified HR Platform (Python-First)

This repository recreates a unified HR platform in a Python-first stack so its backend architecture can be compared over time with a TypeScript-first version.

The product combines:

- Multi-tenant HRIS core (employees, org units, managers)
- Performance reviews (review cycles and self-review submission; goals, feedback requests and calibration sessions exist as models and seed rows only)
- Integration hub administration and job processing

The backend is the primary learning artifact. Start with [docs/architecture/README.md](docs/architecture/README.md) and [docs/learning/guided-reading-path.md](docs/learning/guided-reading-path.md).

## What is actually exposed

Nine HTTP endpoints, all under `/api` (`backend/app/api/router.py:12-16`):

| Method + path | Handler | Who may call it |
| --- | --- | --- |
| `GET /api/demo/session-options` | `routes/demo.py:26-66` | anyone (no headers needed) |
| `GET /api/employees` | `routes/employees.py:28-35` | platform admin/support, or tenant admin / HR admin / manager |
| `POST /api/employees` | `routes/employees.py:38-46` | tenant admin / HR admin |
| `GET /api/employees/{id}` | `routes/employees.py:49-57` | platform admin/support, tenant admin / HR / manager, or the employee themself |
| `PATCH /api/employees/{id}` | `routes/employees.py:60-69` | tenant admin / HR admin |
| `GET /api/review-cycles` | `routes/review_cycles.py:28-35` | any platform role, or any tenant role except integration admin |
| `POST /api/review-cycles/{id}/submit-self-review` | `routes/review_cycles.py:38-47` | any actor whose membership is linked to an employee |
| `GET /api/integration-configs`, `GET /api/integration-jobs` | `routes/integration_ops.py:36-53` | platform admin/support, or tenant admin / HR / integration admin |
| `POST /api/integration-jobs`, `POST /api/integration-jobs/{id}/retry`, `POST /api/integration-jobs/process` | `routes/integration_ops.py:56-86` | platform **admin** (no membership needed), or tenant admin / HR / integration admin |

The rules behind the last column are in the services; see
[docs/architecture/auth-and-permissions.md](docs/architecture/auth-and-permissions.md).

Authentication is **demo-only**: the caller sends `x-demo-user-id` and `x-demo-tenant-id`
headers (`backend/app/core/auth.py:41-64`) and nothing proves the caller owns that user id.
The seeded ids are fixed constants (`backend/app/demo_data.py:8-16`) and are returned by the
unauthenticated session-options endpoint.

## Run It

### Backend

1. Start Postgres 16 (`docker-compose.yml`: database, user and password are all `unified_hr`, port 5432):
   - `docker compose up -d`
2. Install backend dependencies (Python 3.12+, `backend/pyproject.toml:5`):
   - `cd backend`
   - `python -m pip install -e .[dev]`
3. Run migrations:
   - `python -m alembic upgrade head`
4. Seed demo data:
   - `python scripts/seed_demo.py`
5. Start the API:
   - `python -m uvicorn app.main:app --reload`

The database URL comes from `APP_DATABASE_URL` (prefix `APP_`, `backend/app/core/config.py:13-20`),
defaulting to `postgresql+psycopg://unified_hr:unified_hr@localhost:5432/unified_hr`.

Note on steps 3-4: `scripts/seed_demo.py` calls `reset_database`, which runs
`Base.metadata.drop_all` and `create_all` (`backend/app/seed.py:69-74`). The tables you end up
with are therefore built from the ORM models, not from the Alembic migration; step 3 only
matters for the `alembic_version` row. A drift between `backend/alembic/versions/c48749a6f9bb_initial_schema.py`
and the models would not be noticed by this flow.

### Frontend

1. Install frontend dependencies (Next.js 15, React 19, TanStack Query 5 — `frontend/package.json`):
   - `cd frontend`
   - `npm install`
2. Optionally set `NEXT_PUBLIC_API_BASE_URL` if the API is not at `http://localhost:8000` (`frontend/src/lib/api.ts:13-15`)
3. Start the frontend:
   - `npm run dev`

The browser calls the API directly from client-side hooks with custom `x-demo-*` headers
(`frontend/src/lib/api.ts:36-52`), which makes every call a cross-origin request with a CORS
preflight. The FastAPI app registers no CORS middleware (`backend/app/main.py:16-30`), so expect
the browser to block these calls until `CORSMiddleware` is added or the API is proxied through
Next.js. This was found by reading the code, not by running it.

## Verify It

- Backend tests: `cd backend && python -m pytest -q` — seven route-level tests in
  `backend/tests/test_api.py`, run against in-memory **SQLite** created with
  `Base.metadata.create_all` (`backend/tests/conftest.py:20-32`), not against Postgres or the
  Alembic migration.
- Frontend production build: `cd frontend && npm run build` — proves the TypeScript compiles; it
  does not exercise any API call.

## Exercises

1. **Goal:** see that demo auth is header-only.
   **Check:** `curl -H "x-demo-user-id: 00000000-0000-0000-0000-000000000206" -H "x-demo-tenant-id: 00000000-0000-0000-0000-000000000102" localhost:8000/api/employees` returns the Beta tenant's single employee with no password or token.
2. **Goal:** confirm the seed overrides the migration.
   **Check:** after steps 3-4, `SELECT version_num FROM alembic_version` still returns `c48749a6f9bb`, while every application table was dropped and recreated by `reset_database`.
3. **Goal:** fix the browser path.
   **Check:** after adding `CORSMiddleware` for `http://localhost:3000` with the two `x-demo-*` headers allowed, the employees panel loads in the browser and the Network tab shows a successful `OPTIONS` preflight.
