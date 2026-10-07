# Testing Rationale

The tests intentionally focus on boundary failures more than on raw CRUD success cases. There
are seven tests, all in `backend/tests/test_api.py`, all marked `@pytest.mark.anyio` and run
through `httpx.AsyncClient` against the real FastAPI app.

## How the harness works

`backend/tests/conftest.py`:

- `test_engine` (lines 20-32) creates an **in-memory SQLite** engine with `StaticPool` (so every
  connection sees the same database) and builds tables with `Base.metadata.create_all`.
- `db_session` (lines 35-43) opens one session and runs `seed_demo_data` — the same seed the
  local demo uses (`backend/app/seed.py:77`), so tests and the UI share ids.
- `client` (lines 46-59) builds a fresh app with `create_app()` and overrides `get_db_session`
  to yield that one session, so the test and the request see the same rows.

Consequences worth knowing:

- Tests never touch Postgres or the Alembic migration. A migration that drifts from the models,
  or a Postgres-only behaviour (enum types, JSON operators, locking), is invisible to them.
- Because the test and the app share a session, a test can mutate rows directly and commit
  before calling the API (`test_api.py:83-86`, `103-106`).

## Why These Test Categories

### Auth and permission enforcement

- `test_employee_role_cannot_create_employee` (`test_api.py:22-36`) — Alpha Employee posts a
  valid employee and gets 403 `Tenant permission denied`.

Why: a corporate CRUD app fails badly when unauthorized writes are easy.

### Validation boundary rejection

- `test_employee_create_rejects_invalid_email_at_validation_boundary` (lines 40-54) — 422 with
  the `Validation failed` envelope from `backend/app/main.py:26-28`.

Why: malformed payloads should fail in the schema layer before business logic runs.

### Invalid state/status transitions

- `test_self_review_submission_rejects_invalid_cycle_state` (lines 82-98) — closes the seeded
  cycle, then expects 409.
- `test_integration_retry_rejects_invalid_transition` (lines 102-114) — sets a job to
  `SUCCEEDED`, then expects 409 on retry.

Why: workflow correctness is a core product requirement here, not a nice-to-have.

### Tenant isolation and cross-tenant rejection

- `test_cross_tenant_employee_detail_is_not_visible` (lines 58-65) — 404, not 403.
- `test_employee_list_is_tenant_scoped` (lines 69-78) — Beta HR sees exactly one employee, from Beta.

Why: this is the highest-risk bug class in a multi-tenant product.

### Worker-style processing seam

- `test_integration_job_process_updates_status_and_logs` (lines 118-129)

Why: the app needs to prove that job processing is real behavior, not just an empty placeholder.

Caveat: despite its name, this test only asserts that both seeded job ids appear in
`processed`. It does not check the resulting statuses (`SUCCEEDED` and `RETRY_REQUIRED`),
`attempts`, the log rows or the audit rows.

## Why Route-Level Tests

Route-level tests verify more of the real system at once:

- dependency injection
- header-based session resolution
- Pydantic validation
- service-layer permission checks
- repository scoping
- response envelope shape

That is why `backend/tests/conftest.py` uses `httpx.AsyncClient` against the actual FastAPI app
instead of testing only pure service functions.

## What is not tested (blind spots)

- **No success path for any write.** No test creates or updates an employee successfully,
  submits a self review successfully, queues a job, or retries a `RETRY_REQUIRED` job.
- **Platform roles.** No test uses the platform-admin user, so the membership-less path in
  `backend/app/core/auth.py:59-64` and the integration-write bypass in
  `backend/app/services/integration_service.py:97-98` are unverified.
- **Same-tenant reference checks.** Nothing calls `_validate_same_tenant_refs`
  (`backend/app/services/employee_service.py:83-104`) with a cross-tenant manager or org unit.
- **Cross-tenant ids outside employees** — review cycles, assignments and integration jobs.
- **Duplicate submission.** No test submits the same self review twice, so neither the 409 path
  (`backend/app/services/review_service.py:58-59`) nor the unique index is exercised.
- **Audit rows.** No test asserts an `AuditLog` row exists after a write.
- **Database errors.** Duplicate email / external id produce an unhandled 500; no test pins that.

## Exercises

1. **Goal:** make the processing test earn its name.
   **Check:** extend it to assert the queued job ends `SUCCEEDED`, the retry job ends
   `RETRY_REQUIRED` with `attempts` incremented, and two `IntegrationLog` rows exist per job; the
   test fails if `_log` is removed from `integration_processor.py`.
2. **Goal:** cover the happy self-review path.
   **Check:** a new test submits assignment `00000000-0000-0000-0000-000000000502` as Alpha Employee,
   gets 200 with `assignment_status == "SUBMITTED"`, and a second identical call gets 409
   `A response already exists for this assignment`.
3. **Goal:** pin the platform-admin asymmetry.
   **Check:** one test proves Platform Admin @ Alpha gets 200 on `POST /api/integration-jobs/process`
   and 403 on `POST /api/employees`.
4. **Goal:** run against the real database once.
   **Check:** a pytest option or environment variable switches `test_engine` to Postgres after
   `alembic upgrade head`, and the same seven tests pass there.
