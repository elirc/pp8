# Guided Reading Path

Read the backend in this order if the goal is leveling up from junior/mid toward stronger
backend product engineering. Each step has a goal and a concrete check you can perform to know
you understood it. Every module starts with a docstring stating who calls it, what it calls,
and the mistake a junior engineer usually makes there; read those first.

1. Start with `backend/app/main.py` and `backend/app/api/router.py`.
   - Goal: understand where requests enter, how routing is composed, and which errors are
     shaped by the app (`main.py:22-28`) versus left to FastAPI.
   - **Check:** you can name the four routers included at `router.py:13-16` and say what an
     unhandled `IntegrityError` looks like to a client (a 500 without the `{"error": ...}` envelope).

2. Read `backend/app/core/auth.py`, `backend/app/core/permissions.py`, and `backend/app/core/enums.py`.
   - Goal: understand session resolution, role separation, and employee-linked access.
   - **Check:** for each of the six demo sessions in `backend/app/api/routes/demo.py:28-65`, you
     can predict whether `membership` is `None` and what `employee_id` is, then confirm against
     `backend/app/seed.py:86-91,175-179`. (Only the platform admin has no membership.)

3. Read one thin route module, then the matching schema, service, and repository.
   - Employees:
     - `backend/app/api/routes/employees.py`
     - `backend/app/schemas/employee.py`
     - `backend/app/services/employee_service.py`
     - `backend/app/repositories/employee_repository.py`
   - Goal: see validation at the boundary, permission and same-tenant rules in the service, and
     tenant filters in the query.
   - **Check:** you can explain why a Beta user asking for an Alpha employee gets 404 rather than
     403 (`employee_repository.py:22-25` never loads the row), and why `PATCH` with
     `{"first_name": null}` passes Pydantic but fails at commit.

4. Read the review workflow path.
   - `backend/app/api/routes/review_cycles.py`
   - `backend/app/services/review_service.py`
   - `backend/app/repositories/review_repository.py`
   - `backend/app/models/review.py`
   - Goal: see a state machine expressed as ordered guard clauses.
   - **Check:** you can list, in order, the eight ways `submit_self_review` can refuse
     (`review_service.py:42-59`) with their status codes, and name the model line that makes a
     duplicate response impossible even under a race (`models/review.py:63`).

5. Read the integration path.
   - `backend/app/api/routes/integration_ops.py`
   - `backend/app/services/integration_service.py`
   - `backend/app/jobs/integration_processor.py`
   - `backend/app/repositories/integration_repository.py`
   - Goal: see the route → service → processor seam and where it is still incomplete.
   - **Check:** you can explain why the seeded `force_fail` job is processed again on every
     `process` call without anyone calling retry (`integration_repository.py:51`).

6. Read `backend/app/seed.py`.
   - Goal: see the demo dataset and how seeded identities support testing and the UI.
   - **Check:** you can say which seeded rows (goal, feedback request, calibration session,
     mapping rule) have no API that reads them, and which role has no seeded user (`TENANT_ADMIN`).

7. Finish with `backend/tests/conftest.py` and `backend/tests/test_api.py`.
   - Goal: understand which boundaries are important enough to prove with route-level tests, and
     what the SQLite harness cannot prove.
   - **Check:** you can name two behaviours the docs describe that no test covers (see
     [testing-rationale.md](testing-rationale.md), "What is not tested").

8. Optional: the frontend.
   - `frontend/src/lib/api.ts`, `frontend/src/hooks/use-demo-session.tsx`,
     `frontend/src/components/review-cycles-panel.tsx`
   - Goal: see how the demo session becomes headers on every request.
   - **Check:** you can explain why the browser needs a CORS response from the API for these
     calls, and point to where the backend would have to add it (`backend/app/main.py:16-30`).
