# Auth And Permissions

## Session Resolution

Session resolution is centralized in `backend/app/core/auth.py`.

Ordered path (`get_actor_context`, `auth.py:41-64`):

1. FastAPI injects the two required headers (`Header(...)`, lines 42-43) and a request-scoped
   SQLAlchemy session (`backend/app/db/session.py:20-27`). A missing header fails FastAPI
   validation and comes back as the 422 `Validation failed` envelope (`backend/app/main.py:26-28`).
2. `get_actor_context` builds an `AuthRepository` (`backend/app/repositories/auth_repository.py:14-31`).
3. Unknown user → `401 Unknown demo user` (lines 49-51); unknown tenant → `401 Unknown demo tenant` (53-55).
4. The repository loads the **active** membership for that user and tenant
   (`auth_repository.py:24-31` filters `is_active is True`).
5. No membership **and** `platform_role == NONE` → `403 User is not a member of the requested tenant`
   (lines 59-60). A platform admin or platform support user with no membership is let through
   with `membership=None`.
6. It returns an `ActorContext` (`auth.py:20-38`) with `user`, `tenant`, `membership` and three
   derived properties: `platform_role`, `tenant_role` (or `None`), `employee_id` (or `None`).

Headers used:

- `x-demo-user-id`
- `x-demo-tenant-id`

Why this matters: services never read raw headers. They receive a typed actor whose user,
tenant and membership were re-loaded from the database on this request, so a deactivated
membership stops working immediately.

What it does **not** do: authenticate. Any caller who knows (or reads from
`GET /api/demo/session-options`) a user id can act as that user. That is acceptable for a demo
and is the first thing to replace before this shape is used for anything real.

## Platform Roles vs Tenant Roles

The separation lives in `backend/app/core/enums.py` and `backend/app/core/permissions.py`.

- Platform roles: `PlatformRole` (`enums.py:11-14`) — `NONE`, `PLATFORM_ADMIN`, `PLATFORM_SUPPORT`.
  Stored on `User.platform_role` (`backend/app/models/tenant.py:29`).
- Tenant roles: `TenantRole` (`enums.py:17-22`) — `TENANT_ADMIN`, `HR_ADMIN`, `MANAGER`,
  `EMPLOYEE`, `INTEGRATION_ADMIN`. Stored on `TenantMembership.tenant_role`.

The guard helpers (`permissions.py`):

- `require_platform_role` (lines 15-19) — defined but **not called anywhere** in the app.
- `require_tenant_role` (lines 22-26) — 403 `Tenant permission denied` if there is no membership
  or the role is not in the allowed set. A platform user without membership always fails it.
- `require_employee_link` (lines 29-34) — 403 unless the membership has an `employee_id`;
  returns that id.

Platform bypasses are written inline in the services rather than in a shared helper, which is
why they differ per area (see the matrix).

## Permission matrix (from the service code)

| Operation | Platform admin | Platform support | Tenant admin | HR admin | Manager | Employee | Integration admin |
| --- | --- | --- | --- | --- | --- | --- | --- |
| List employees (`employee_service.py:23-26`) | yes | yes | yes | yes | yes | no | no |
| Get employee (`employee_service.py:28-40`) | yes | yes | yes | yes | yes | own record only | own record only |
| Create / update employee (`employee_service.py:42-43,59-60`) | **no** (needs membership) | no | yes | yes | no | no | no |
| List review cycles (`review_service.py:32-39`) | yes | yes | yes | yes | yes | yes | no |
| Submit self review (`review_service.py:41-85`) | only with an employee-linked membership | same | own assignment | own assignment | own assignment | own assignment | own assignment |
| Read integrations (`integration_service.py:91-94`) | yes | yes | yes | yes | no | no | yes |
| Write integrations (`integration_service.py:96-99`) | **yes, without membership** | no | yes | yes | no | no | yes |

Two things a reviewer should notice:

- Platform admin can queue, retry and process integration jobs in any tenant with no
  membership (line 97-98), but cannot create an employee anywhere. The build journal's warning
  ("dangerous if later write paths start inheriting that access") already applies to the
  integration write path.
- `MANAGER` sees **every** employee in the tenant, including `compensation_amount`
  (`backend/app/schemas/employee.py:45-61`), not only their reports.

## Where Permission Checks Actually Happen

- Employees: `EmployeeService.list_employees`, `get_employee`, `create_employee`,
  `update_employee` (`backend/app/services/employee_service.py:23-81`)
- Reviews: `ReviewService.list_cycles`, `submit_self_review` (`backend/app/services/review_service.py:32-85`)
- Integrations: `IntegrationService._require_integration_read` and
  `_require_integration_write` (`backend/app/services/integration_service.py:91-99`), called
  at the top of every public method (lines 31, 35, 42, 68, 88)

The routes in `backend/app/api/routes/*.py` make no business-rule decisions; each one builds its
service and calls a single method (for example `routes/employees.py:23-25,33-35`).

## Tenant Scoping

Tenant scoping lives in repository queries; every one of these includes `tenant_id` in the
`WHERE` clause itself:

- `EmployeeRepository.list_by_tenant`, `get_by_id`, `get_org_unit` (`backend/app/repositories/employee_repository.py:18-29`)
- `ReviewRepository.list_cycles`, `get_cycle`, `get_assignment`, `get_response_for_assignment` (`review_repository.py:18-39`)
- `IntegrationRepository.list_configs`, `get_config`, `list_jobs`, `get_job`, `list_logs_for_job`, `list_processible_jobs` (`integration_repository.py:19-56`)

That matters because cross-tenant rows are never loaded and then "filtered later". The effect is
visible in the API: a Beta user asking for an Alpha employee id gets **404 Employee not found**,
not 403 (`employee_service.py:29-31`), so the response does not even confirm the id exists.

`AuthRepository.get_user` and `get_tenant` use `session.get` by primary key with no scope; that
is correct, since users and tenants are the identity layer above tenancy.

## Demo Auth Support

The demo session switcher uses:

- backend route: `backend/app/api/routes/demo.py:26-66` (six hard-coded options)
- stable IDs: `backend/app/demo_data.py:8-16`
- demo seed records: `backend/app/seed.py` (users at lines 86-91, memberships at 175-179)

The seeded platform admin has **no** membership row, so the "Platform Admin @ Alpha" option
exercises the `membership=None` path. No seeded user holds `TENANT_ADMIN`, so that role is only
reachable by adding data.

## Exercises

1. **Goal:** walk the 401/403 ladder.
   **Check:** an unknown user id returns 401 `Unknown demo user`; the Beta HR user with the Alpha
   tenant id returns 403 `User is not a member of the requested tenant`; omitting a header returns
   422 `Validation failed`.
2. **Goal:** see the platform-admin asymmetry.
   **Check:** as Platform Admin @ Alpha, `POST /api/integration-jobs/process` returns 200, while
   `POST /api/employees` with a valid body returns 403 `Tenant permission denied`.
3. **Goal:** see self-only access for employees.
   **Check:** as Alpha Employee, `GET /api/employees/00000000-0000-0000-0000-000000000403` returns
   200 and `GET /api/employees/00000000-0000-0000-0000-000000000402` returns 403.
4. **Goal:** remove the dead helper or use it.
   **Check:** after routing the platform bypasses through one helper in `permissions.py`, `grep -rn "PlatformRole.PLATFORM" backend/app/services` returns no matches and the existing tests still pass.

## Senior review

- Header auth with predictable ids is the whole authentication story (`auth.py:41-64`); keep it
  behind a flag before any deployment.
- Inline platform bypasses (`employee_service.py:24,33`, `review_service.py:33`,
  `integration_service.py:92,97`) have already diverged; `require_platform_role` is unused.
- Compensation is returned to every manager in the tenant; a field-level rule is missing.
- There is no test for any platform-role path or for the manager or integration-admin roles'
  reads (`backend/tests/test_api.py`).
