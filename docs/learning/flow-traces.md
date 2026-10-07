# Flow Traces

Short call-order traces with line numbers. For the full request frame (app, router, exception
handlers) see `docs/architecture/request-lifecycle.md`.

## Employee Update Flow — `PATCH /api/employees/{employee_id}`

1. `backend/app/api/routes/employees.py:60-69` — `update_employee`
2. `backend/app/schemas/employee.py:31-42` — `EmployeeUpdate` validates patch data; every field
   is optional and may be `null`.
3. `backend/app/core/auth.py:41-64` — `get_actor_context`
4. `backend/app/services/employee_service.py:59` — `update_employee`
5. `backend/app/core/permissions.py:22-26` — `require_tenant_role` with `TENANT_ADMIN` or
   `HR_ADMIN` (`employee_service.py:60`); this runs **before** the lookup, so a manager gets 403
   even for an id that does not exist.
6. `backend/app/repositories/employee_repository.py:22-25` — `get_by_id` (404 if not in tenant)
7. `employee_service.py:65-68` — `model_dump(exclude_unset=True)`; the effective manager and org
   unit are the new values if sent, otherwise the current ones.
8. `employee_service.py:83-104` — `_validate_same_tenant_refs`
9. `employee_service.py:70-71` — `setattr` for each sent field
10. `backend/app/services/audit_service.py:18-36` — `record` with `changed_fields` (`employee_service.py:73-79`)
11. `employee_repository.py:38-39` — `commit`

## Self Review Submission Flow — `POST /api/review-cycles/{cycle_id}/submit-self-review`

1. `backend/app/api/routes/review_cycles.py:38-47` — `submit_self_review`
2. `backend/app/schemas/review.py` — `SelfReviewSubmission`
3. `backend/app/core/auth.py:41-64` — `get_actor_context`
4. `backend/app/core/permissions.py:29-34` — `require_employee_link` (`review_service.py:42`)
5. `backend/app/repositories/review_repository.py:22-24` — `get_cycle`
6. `backend/app/services/review_service.py:46-47` — cycle must be `SELF_REVIEW` (409)
7. `review_repository.py:26-32` — `get_assignment` (tenant + cycle + id)
8. `review_service.py:52-59` — type `SELF`, subject is the actor, status `PENDING`/`IN_PROGRESS`,
   no existing response
9. `review_repository.py:41-43` — `create_response`, then `flush` (line 71 of the service)
10. `audit_service.py:18-36` — `record` (`review_service.py:72-78`)
11. `review_repository.py:48-49` — `commit` (`review_service.py:79`)

## Integration Retry Flow — `POST /api/integration-jobs/{job_id}/retry`

1. `backend/app/api/routes/integration_ops.py:67-75` — `retry_integration_job`
2. `backend/app/core/auth.py:41-64` — `get_actor_context`
3. `backend/app/services/integration_service.py:67-68` — `retry_job` → `_require_integration_write`
4. `backend/app/repositories/integration_repository.py:34-36` — `get_job` (404 if not in tenant)
5. `integration_service.py:72-76` — must be `FAILED` or `RETRY_REQUIRED` (409); becomes `QUEUED`,
   `error_message` cleared, `attempts` kept
6. `audit_service.py:18-36` — `record` with `previous_attempts` (`integration_service.py:77-83`)
7. `integration_repository.py:69-70` — `commit`

## Job Processing Flow — `POST /api/integration-jobs/process`

1. `backend/app/api/routes/integration_ops.py:78-86` — `process_integration_jobs`
2. `backend/app/services/integration_service.py:87-89` — `process_jobs`
3. `backend/app/jobs/integration_processor.py:22-24` — `process_available_jobs`
4. `backend/app/repositories/integration_repository.py:46-56` — `list_processible_jobs`
   (`QUEUED` and `RETRY_REQUIRED`, oldest first, no lock)
5. `integration_processor.py:26-46` — status, attempts, `last_run_at`, two `_log` calls (`_log` at lines 60-68)
6. `audit_service.py:18-36` — `record` per job (`integration_processor.py:48-54`)
7. `integration_processor.py:57` — one `commit` for the batch

## Exercises

1. **Goal:** confirm the check-before-lookup order.
   **Check:** as Alpha Manager, `PATCH /api/employees/does-not-exist` returns 403, while as Alpha
   HR the same call returns 404.
2. **Goal:** see that retry keeps history.
   **Check:** retry the seeded `RETRY_REQUIRED` job; the response shows `status: "QUEUED"`,
   `error_message: null` and the same `attempts` as before.
