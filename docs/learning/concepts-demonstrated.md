# Concepts Demonstrated

Each concept points at the code that demonstrates it and, where one exists, the test that
proves it. "Not tested" is stated explicitly where that is the case.

- Explicit multi-tenancy
  - `backend/app/core/auth.py:41-64` resolves the tenant once per request
  - `backend/app/repositories/*_repository.py` put `tenant_id` in every tenant-owned `WHERE`
  - demonstrated by `backend/tests/test_api.py::test_cross_tenant_employee_detail_is_not_visible`
    and `::test_employee_list_is_tenant_scoped` (employees only)

- Centralized RBAC
  - `backend/app/core/permissions.py:22-34` (`require_tenant_role`, `require_employee_link`)
  - consumed by `EmployeeService`, `ReviewService`, and `IntegrationService`
  - partially centralized: platform-role bypasses are inline in each service, and
    `require_platform_role` (`permissions.py:15-19`) is unused

- API-boundary validation with Pydantic
  - `backend/app/schemas/employee.py` (`EmailStr`, length limits, `compensation_amount >= 0`)
  - `backend/app/schemas/review.py` (non-empty `responses` with typed values)
  - `backend/app/schemas/integration.py` (`limit` between 1 and 50; `payload` is an untyped dict)
  - demonstrated by `::test_employee_create_rejects_invalid_email_at_validation_boundary`

- Service-layer business rules
  - employee same-tenant reference checks in `EmployeeService._validate_same_tenant_refs`
    (`backend/app/services/employee_service.py:83-104`) — not tested
  - self-review state checks in `ReviewService.submit_self_review` (`review_service.py:41-85`)
    — the cycle-state branch is tested
  - retry transition checks in `IntegrationService.retry_job` (`integration_service.py:67-85`)
    — the rejection branch is tested

- Repository-layer query boundaries
  - `EmployeeRepository.get_by_id` (`employee_repository.py:22-25`)
  - `ReviewRepository.get_assignment` (`review_repository.py:26-32`) — scoped by tenant **and** cycle
  - `IntegrationRepository.list_processible_jobs` (`integration_repository.py:46-56`)

- Audit logging as an explicit write-side responsibility
  - `backend/app/services/audit_service.py:18-36`
  - call sites in `employee_service.py:49,73`, `review_service.py:72`,
    `integration_service.py:57,77`, and `backend/app/jobs/integration_processor.py:48`
  - each audit row joins the caller's transaction; no test asserts one is written

- Worker seam without a real queue yet
  - `backend/app/jobs/integration_processor.py:22-58`
  - route entry in `backend/app/api/routes/integration_ops.py:78-86`
  - no job claiming or locking yet (see `docs/architecture/request-lifecycle.md`)

- Reusable demo data for local dev and tests
  - `backend/app/demo_data.py:8-16` (user and tenant ids)
  - `backend/app/seed.py:45-66` (every other fixed id) and `seed_demo_data` (line 77)
  - `backend/tests/conftest.py:35-43` seeds each test's database with the same function

- Consistent response envelopes
  - success `{"data": ...}` and error `{"error": {"message", "details"}}`
    (`backend/app/core/responses.py:13-25`, handlers at `backend/app/main.py:22-28`)
  - asserted by every test that reads `response.json()["error"]["message"]`
