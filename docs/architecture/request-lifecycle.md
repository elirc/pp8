# Request Lifecycle

This document traces real backend flows through actual files, functions and line numbers.
Every request shares the same frame: `backend/app/main.py:16-30` creates the app, includes
`api_router` (prefix `/api`, `backend/app/api/router.py:12-16`), and registers two exception
handlers — `AppError` → `{"error": {"message", "details"}}` with the error's status code, and
`RequestValidationError` → 422 `Validation failed` (`main.py:22-28`,
`backend/app/core/responses.py:19-25`). Any other exception (for example a database
`IntegrityError`) is not handled and becomes FastAPI's default 500 response, outside the envelope.

## Trace 1: `GET /api/employees`

1. `backend/app/main.py:16-20` — `create_app` registers `api_router`.
2. `backend/app/api/router.py:14` — includes the employees router (prefix `/employees`).
3. `backend/app/api/routes/employees.py:28-32` — `list_employees` declares two dependencies.
4. `backend/app/core/auth.py:41-64` — `get_actor_context` resolves `ActorContext` from the
   `x-demo-*` headers. `backend/app/db/session.py:20-27` provides the session; FastAPI caches the
   dependency per request, so the actor and the service share one session.
5. `employees.py:23-25,33` — `build_employee_service` wires `EmployeeRepository` and `AuditService`.
6. `backend/app/services/employee_service.py:23-26` — platform admin/support skip the role check;
   everyone else needs `TENANT_ADMIN`, `HR_ADMIN` or `MANAGER`.
7. `backend/app/repositories/employee_repository.py:18-20` — `list_by_tenant` issues
   `WHERE tenant_id = :tenant ORDER BY last_name, first_name`. No pagination.
8. `employees.py:35` — `EmployeeRead.model_validate(...).model_dump()` serializes each row
   (`backend/app/schemas/employee.py:45-61`).
9. `backend/app/core/responses.py:13-16` — `success_response` wraps the list as `{"data": [...]}`.

## Trace 2: `POST /api/review-cycles/{cycle_id}/submit-self-review`

1. `backend/app/api/routes/review_cycles.py:38-44` — `submit_self_review` receives the path param
   and body.
2. `backend/app/schemas/review.py` — `SelfReviewSubmission` requires `assignment_id` and a
   non-empty `responses` dict whose values are strings, numbers, booleans or string lists.
3. `backend/app/core/auth.py:41-64` — resolves actor, tenant and membership.
4. `review_cycles.py:23-25,45` — `build_review_service`.
5. `backend/app/services/review_service.py:42` — `require_employee_link` (403 if the membership
   has no `employee_id`).
6. `review_service.py:43-45` + `backend/app/repositories/review_repository.py:22-24` — tenant-scoped
   `get_cycle`; 404 if missing.
7. `review_service.py:46-47` — 409 unless `cycle.status == SELF_REVIEW`.
8. `review_service.py:49-51` + `review_repository.py:26-32` — `get_assignment` filters by tenant,
   cycle **and** assignment id, so an assignment from another cycle is a 404.
9. `review_service.py:52-59` — type must be `SELF` (400), subject must be the actor's employee
   (403), status must be `PENDING` or `IN_PROGRESS` (409), and no response may exist yet (409).
10. `review_service.py:61-71` — builds `ReviewResponse`, sets the assignment to `SUBMITTED`,
    `create_response` adds it, `flush` assigns the id.
11. `backend/app/services/audit_service.py:18-36` — `record` adds an `AuditLog` row to the same session.
12. `review_service.py:79` — one `commit` persists response, status change and audit row together.
13. `review_cycles.py:47` — the route returns `{"data": {assignment_id, review_response_id, assignment_status, submitted_at}}`.

## Trace 3: `POST /api/integration-jobs/process`

1. `backend/app/api/routes/integration_ops.py:78-85` — `process_integration_jobs` validates
   `IntegrationJobsProcessRequest` (`limit` 1-50, default 10, `backend/app/schemas/integration.py`).
2. `backend/app/core/auth.py:41-64` — resolves the operator.
3. `backend/app/services/integration_service.py:87-89` — `process_jobs` calls
   `_require_integration_write` (platform admin bypass, else tenant admin / HR / integration admin).
4. `backend/app/jobs/integration_processor.py:22-24` — `process_available_jobs` asks the
   repository for work.
5. `backend/app/repositories/integration_repository.py:46-56` — `list_processible_jobs` selects
   this tenant's `QUEUED` **and `RETRY_REQUIRED`** jobs, oldest first, up to `limit`. It is a plain
   `SELECT`: no row lock, no `SKIP LOCKED`, and the `PROCESSING` status set in the next step is
   never committed on its own, so this is not a claim another worker could see.
6. `integration_processor.py:26-46` — per job: set `PROCESSING`, `attempts += 1`, `last_run_at`,
   log "started"; then if `payload["force_fail"]` is truthy set `RETRY_REQUIRED` with an error
   message, otherwise `SUCCEEDED`; write a second log row.
7. `integration_processor.py:48-54` + `audit_service.py:18-36` — one `INTEGRATION_JOB_PROCESSED`
   audit row per job.
8. `integration_processor.py:57` — a single `commit` for the whole batch.
9. `integration_ops.py:86` — returns `{"data": {"processed": [{job_id, status}], "count": n}}`.

## Exercises

1. **Goal:** confirm the batch commit.
   **Check:** on a freshly seeded database, one `process` call adds exactly four `integration_logs`
   rows (a "started" and a result row per job) and two `INTEGRATION_JOB_PROCESSED` audit rows; if you
   raise an exception after the loop, none of them are persisted.
2. **Goal:** see a retry loop without operator action.
   **Check:** call `process` twice in a row; the seeded `force_fail` job
   (`00000000-0000-0000-0000-000000000604`) appears in both results with `attempts` one higher each
   time and stays `RETRY_REQUIRED`.
3. **Goal:** map a 500 that escapes the envelope.
   **Check:** `POST /api/employees` twice with the same `external_id` in one tenant; the second call
   returns a 500 that is not shaped `{"error": ...}`, because of the unique index at
   `backend/app/models/employee.py:32`.

## Senior review

- **Concurrent processing double-runs jobs.** Two `process` calls at once select the same rows
  (`integration_repository.py:46-56`) and both increment `attempts`. Claim with
  `SELECT ... FOR UPDATE SKIP LOCKED` or an `UPDATE ... RETURNING` before doing work.
- **No retry ceiling.** `RETRY_REQUIRED` jobs are picked up by every process call
  (`integration_repository.py:51`) and nothing caps `attempts`, so the manual retry endpoint is
  only needed for `FAILED` — a status the processor never sets.
- **Integrity errors are 500s.** Duplicate employee email or external id
  (`backend/app/models/employee.py:31-32`), and a concurrent duplicate self-review
  (`backend/app/models/review.py:63`), raise from `commit` with no handler in `main.py`.
