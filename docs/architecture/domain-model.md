# Domain Model

The ORM model layer lives in `backend/app/models/` and is grouped by domain instead of by table
type. Every model inherits two mixins from `backend/app/db/base.py`: `IdMixin` (a 36-character
string primary key defaulting to `uuid4`, lines 25-28) and `TimestampMixin` (`created_at` and
`updated_at`, timezone-aware UTC, lines 31-35). `backend/app/models/all_models.py` imports all
fifteen model classes in one place.

## Tenancy and Identity

- `backend/app/models/tenant.py`
  - `Tenant` (line 15) — `name` and `slug` both globally unique
  - `User` (line 24) — globally unique `email`, `platform_role` defaulting to `NONE` (line 29)
  - `TenantMembership` (lines 34-49) — `user_id`, `tenant_id`, optional `employee_id`,
    `tenant_role`, `is_active`; unique on `(user_id, tenant_id)` (line 37)

Important note: `TenantMembership` is the tenant-scoped auth anchor. It links a `User` to a
`Tenant`, carries the tenant role, and optionally links the actor to an `Employee`. It is the
object that lets `backend/app/core/auth.py` produce a real `ActorContext`, and the
`employee_id` link is what `require_employee_link` checks before a self review.

Nothing in the schema forces `TenantMembership.employee_id` to point at an employee **in the
same tenant**: the foreign key is to `employees.id` alone. The same is true of every other
reference below. Same-tenant consistency is a service-layer rule, not a database rule.

## HRIS

- `backend/app/models/employee.py`
  - `OrgUnit` (lines 17-25) — tenant-owned, optional `parent_id` self-reference
  - `Employee` (lines 28-50) — unique `(tenant_id, email)` and `(tenant_id, external_id)`
    (lines 31-32); `compensation_amount` as `Numeric(12, 2)` plus a 3-letter currency

Key relationships:

- `Employee.manager_id` is a self-reference (line 41).
- `Employee.org_unit_id` points to `OrgUnit` (line 42).
- Both must belong to the active tenant. That rule is enforced in
  `EmployeeService._validate_same_tenant_refs` (`backend/app/services/employee_service.py:83-104`),
  which looks each id up with a tenant-scoped query and returns 400 if it is not found. It also
  blocks an employee managing themselves (lines 95-96), but not longer cycles (A manages B,
  B manages A) — the code comment at lines 103-104 says so.

## Performance

- `backend/app/models/review.py`
  - `ReviewCycle` (line 24) — status defaults to `DRAFT`
  - `Goal` (line 35)
  - `ReviewAssignment` (line 48) — `subject_employee_id`, optional `reviewer_employee_id`,
    `assignment_type` (`SELF`, `MANAGER`, `PEER`), `status`
  - `ReviewResponse` (line 61) — unique `(tenant_id, review_assignment_id)` (line 63)
  - `FeedbackRequest` (line 72)
  - `CalibrationSession` (line 84)

Key workflow objects:

- `ReviewCycle.status` gates self-review submission: only `SELF_REVIEW` is accepted
  (`backend/app/services/review_service.py:46-47`).
- `ReviewAssignment.status` must be `PENDING` or `IN_PROGRESS` to submit, and becomes
  `SUBMITTED` (lines 56-57, 69). No other transition is implemented anywhere.
- `ReviewResponse` is write-once per assignment twice over: the service checks for an existing
  response (lines 58-59) and the unique index rejects a second row even under concurrency.

`Goal`, `FeedbackRequest` and `CalibrationSession` are created by the seed
(`backend/app/seed.py:190-240`) but have **no repository, service or route**. They document the
intended product shape; they are not reachable through the API.

## Integrations and Ops

- `backend/app/models/integration.py`
  - `IntegrationConfig` (line 17) — unique `(tenant_id, name)`, JSON `base_settings`
  - `MappingRule` (line 29) — seeded, but no code reads it
  - `IntegrationJob` (line 41) — `status`, free-form JSON `payload`, `attempts`, `error_message`, `last_run_at`
  - `IntegrationLog` (line 56) — `level`, `message`, JSON `details`

Operational pattern:

- Configs describe integration behaviour; mapping rules exist only as data.
- Jobs move through `QUEUED → PROCESSING → SUCCEEDED | RETRY_REQUIRED`
  (`backend/app/jobs/integration_processor.py:26-46`), and an operator retry moves
  `FAILED | RETRY_REQUIRED → QUEUED` (`backend/app/services/integration_service.py:72-75`).
  Nothing ever sets `FAILED`.
- Logs capture support/debug history, two rows per processing attempt.
- Processing stays outside route handlers in `backend/app/jobs/integration_processor.py`.
- The only "work" the processor does is read `payload["force_fail"]`; a job's payload is
  whatever the caller posted (`backend/app/schemas/integration.py`, `payload: dict`).

## Compliance and Observability

- `backend/app/models/audit.py`
  - `AuditLog` (lines 15-25) — nullable `tenant_id`, required `actor_user_id`, optional
    `actor_membership_id`, `action` (an `AuditAction`), `entity_type`, `entity_id`, JSON `details`

Audit writes are explicit: `AuditService.record` (`backend/app/services/audit_service.py:18-36`)
is called from `EmployeeService.create_employee` / `update_employee`,
`ReviewService.submit_self_review`, `IntegrationService.queue_job` / `retry_job`, and
`IntegrationProcessor.process_available_jobs`. Each call adds the row to the same session as
the change it describes, so they commit together. Reads are never audited, and there is no
endpoint to read the audit log.

## Enum Catalog

All shared enums live in `backend/app/core/enums.py`:

- platform roles: `PlatformRole` (line 11)
- tenant roles: `TenantRole` (line 17)
- employment status: `EmploymentStatus` (line 25)
- review cycle status: `ReviewCycleStatus` (line 32)
- goal status: `GoalStatus` (line 40)
- review assignment status/type: `ReviewAssignmentStatus`, `ReviewAssignmentType` (lines 48, 56)
- feedback request status: `FeedbackRequestStatus` (line 62)
- calibration session status: `CalibrationSessionStatus` (line 70)
- integration type/direction: `IntegrationType`, `IntegrationDirection` (lines 76, 83)
- integration job status: `IntegrationJobStatus` (line 89)
- audit actions: `AuditAction` (line 97) — six actions
- integration log level: `IntegrationLogLevel` (line 106)

## Exercises

1. **Goal:** prove the database does not enforce same-tenant references.
   **Check:** insert (via SQL, not the API) an Alpha employee whose `manager_id` is the Beta HR
   employee `00000000-0000-0000-0000-000000000405`; the insert succeeds, and
   `PATCH /api/employees/<that id>` with any field now returns 400 `Manager must belong to the active tenant`.
2. **Goal:** add manager-cycle detection.
   **Check:** a new test sets employee 402's manager to 403 after 403's manager is 402 and gets 400;
   the existing seven tests still pass.
3. **Goal:** find the unreachable models.
   **Check:** `grep -rn "FeedbackRequest\|CalibrationSession\|MappingRule\|Goal(" backend/app --include=*.py`
   only matches files under `models/` (including `all_models.py`), `seed.py` and `core/enums.py`.

## Senior review

- Same-tenant integrity lives only in `_validate_same_tenant_refs`. A composite foreign key on
  `(tenant_id, manager_id)` would make the database refuse cross-tenant links outright.
- `EmployeeUpdate` allows explicit `null` for required columns (`first_name`, `last_name`,
  `email`, `title` are `str | None` in `backend/app/schemas/employee.py:31-42`), and
  `update_employee` applies whatever was set (`employee_service.py:65-71`); the NOT NULL columns
  then fail at commit with an unhandled 500.
- No validation that `end_date` is after `start_date`, on employees or cycles.
