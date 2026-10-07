# Load-Bearing Files

Files where a small mistake changes security or correctness for the whole app, with what each
level of engineer tends to notice and what the current code actually does.

## `backend/app/core/auth.py`

- Load-bearing because every protected request depends on `get_actor_context` (lines 41-64).
- Junior likely mistake: trusting the tenant header without re-hydrating membership. This code
  does re-hydrate (lines 49-57) and requires an **active** membership
  (`backend/app/repositories/auth_repository.py:24-31`).
- Mid-level notice: `ActorContext` (lines 20-38) gives services a cleaner API than raw request objects.
- Senior worry: platform access can become a subtle privilege-escalation path. It already has:
  a platform admin without membership passes `get_actor_context` (lines 59-64) and then passes
  `IntegrationService._require_integration_write` (`backend/app/services/integration_service.py:96-99`).
  The bigger worry is that the headers are not credentials at all.

## `backend/app/core/permissions.py`

- Load-bearing because role checks should stay reviewable and centralized.
- Junior likely mistake: duplicating checks in routes. Routes here contain none.
- Senior worry: permission drift when new code skips the shared helpers. The platform bypasses
  are already written inline in three services, with three different rules
  (`employee_service.py:24,33`, `review_service.py:33`, `integration_service.py:92,97`), and
  `require_platform_role` (lines 15-19) is never called.

## `backend/app/repositories/employee_repository.py`

- Load-bearing because tenant filters must remain inside the SQL query itself (lines 18-29).
- Junior likely mistake: fetch-by-id first, tenant-check second.
- Senior worry: future eager-loading changes accidentally bypass scoped reads. `Employee.manager`
  and `Employee.org_unit` relationships (`backend/app/models/employee.py:49-50`) load by id with
  no tenant condition; today nothing serializes them, but adding them to `EmployeeRead` would
  expose whatever row the foreign key points at.

## `backend/app/services/employee_service.py`

- Load-bearing because same-tenant reference validation (lines 83-104) and sensitive writes
  (lines 42-81) happen here.
- Junior likely mistake: assuming foreign keys are enough to validate manager/org-unit ownership.
- Senior worry: manager cycle validation (only self-management is blocked, lines 95-96) and
  partial-update audit gaps — the update audit row records `changed_fields` names only
  (line 78), not old or new values, so a compensation change cannot be reconstructed from it.

## `backend/app/services/review_service.py`

- Load-bearing because workflow correctness depends on explicit state checks (lines 42-59).
- Junior likely mistake: setting `SUBMITTED` too early. Here it is set only after every guard
  passes (line 69).
- Senior worry: concurrent submissions and idempotency. The code comment at lines 87-88 says
  uniqueness protection is missing, but `ReviewResponse` already has a unique index on
  `(tenant_id, review_assignment_id)` (`backend/app/models/review.py:63`). The real gap is that
  the losing request gets an unhandled `IntegrityError` (500) instead of a 409. The comment also
  sits after the `return`, so it reads like unreachable code.

## `backend/app/jobs/integration_processor.py`

- Load-bearing because it keeps job execution logic outside HTTP handlers.
- Junior likely mistake: putting the whole processor in the route.
- Senior worry: locking and idempotency once processing becomes concurrent. The job list comes
  from an unlocked `SELECT` (`backend/app/repositories/integration_repository.py:46-56`) and the
  batch commits once at line 57, so two concurrent calls run the same jobs twice. `force_fail`
  (line 32) is a test hook that any integration writer can set through the public API.

## `backend/app/seed.py`

- Load-bearing because tests (`backend/tests/conftest.py:40`), the demo UI and the docs all use
  its fixed ids.
- Senior worry: `reset_database` (lines 69-74) drops and recreates every table from the models,
  so running the seed after `alembic upgrade head` hides any migration drift.

## Exercises

1. **Goal:** turn one senior worry into a fix.
   **Check:** catching `IntegrityError` around the commit in `submit_self_review` and raising
   `AppError(..., status_code=409)` makes two concurrent submissions return one 200 and one 409.
2. **Goal:** make audit useful for compensation.
   **Check:** after the change, `PATCH /api/employees/{id}` with a new `compensation_amount` writes
   an audit row whose `details` contains both the old and the new value.
