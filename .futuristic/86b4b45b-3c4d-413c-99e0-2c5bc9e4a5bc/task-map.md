# T002 — Implementation task map (design only)

This is the T002 planning artifact, **not** an implementation or the T003 solution-design contract. The approved first release includes HR create/read/update, an employee's read-only view of their own record, protection from cross-record reads and employee writes, and persistence of basic identity, contact, job and department details. Leave, approvals, compensation, documents, bulk import, deactivation, deletion and employee self-service editing are excluded. No inspectable UI was supplied; the screens below are proposed, not observed.

## Exact evidence and design provenance

| Key | Source type | Source ID | Exact locator | What it supports |
| --- | --- | --- | --- | --- |
| E-S | `user_story` | `user_story` | `characters 0-8000` | “Create HR Portal for Etisalat UAE”; no technical or field-level specification. |
| E-R | `stage_output` | `requirements_analysis` | `offset 0` | Approved `REQ-001`–`REQ-011`, their acceptance criteria and first-release boundaries. |
| E-U | `stage_output` | `ui_analysis` | `offset 0` | `not_applicable`: no inspectable UI artifact; no observed UI features to reuse. |

The solution choices and user-confirmed refinements are recorded in this run's `assessment.md` (confirmed decisions, lines 11–20) and `architecture-notes.md` (authorized evidence and boundaries, lines 5–15; components/contracts, lines 17–45; persistence/security/operations, lines 47–74; decisions, lines 76–85). These local notes are **design provenance**, not additional stage-output evidence or an organizational policy. Use TypeScript, React/Vite, Fastify, a pinned pnpm workspace, corporate OIDC, PostgreSQL and Azure Container Apps with managed PostgreSQL. HR assigns a unique immutable OIDC subject to a record at creation or later update, never by email/name matching; HR access depends on a validated, configured HR group/role claim. The identity provider, issuer/client registration, claim key/value, subject-assignment procedure, production network and organizational policies remain to be supplied and approved before production rollout. A valid authenticated non-HR token **without** the HR claim still permits a self-read when `(issuer,sub)` is bound; a missing/malformed/nonmatching claim never grants HR.

Each `Evidence` entry below references the exact source/locator in the table; its REQ IDs point to the approved requirement objects at E-R. E-U is used for proposed UI work only, not as evidence of existing UI. Tests use synthetic records and mock OIDC issuer/claims, never real employee data or credentials. Every supporting security/deployment task is traced to the requirements it enables; none creates a new business requirement.

## Ordered implementation tasks

### TASK-001 — Establish the TypeScript workspace and API contracts
- **Scope:** Create a pinned pnpm/TypeScript workspace with React/Vite `apps/web`, Fastify `apps/api`, shared Zod HTTP contracts and baseline typecheck/lint/test/build scripts. Define basic employee-field DTOs and safe errors per the architecture notes, but implement no record operation yet.
- **requirement_ids:** `REQ-001`, `REQ-002`, `REQ-003`, `REQ-004`, `REQ-008`, `REQ-009`, `REQ-010`, `REQ-011`.
- **Acceptance:** Frozen-lockfile install, typecheck, lint and build succeed; shared contracts represent employee number/full name, work email/phone, job title and department name, with no compensation/document/leave fields.
- **depends_on:** none.
- **Evidence:** E-R (`stage_output`, `requirements_analysis`, `offset 0`); E-S (`user_story`, `user_story`, `characters 0-8000`). Stack choice: `assessment.md` lines 11–20; `architecture-notes.md` lines 17–22.

### TASK-002 — Migrate and test employee profile persistence
- **Scope:** Add reviewed PostgreSQL migration and parameterized repository for employee UUID, unique immutable normalized employee number, full name, work email, nullable phone, job title, department name, timestamps and version. Add restrictive runtime vs migration DB roles.
- **requirement_ids:** `REQ-001`, `REQ-003`, `REQ-008`, `REQ-009`, `REQ-010`, `REQ-011`.
- **Acceptance:** Clean-database migration and repository tests insert, reload and change each of the four approved categories; duplicate normalized employee numbers fail, and a version-checked update cannot change employee number. No delete/deactivation workflow exists.
- **depends_on:** `TASK-001`.
- **Evidence:** E-R (`stage_output`, `requirements_analysis`, `offset 0`); `assessment.md` lines 16–19; `architecture-notes.md` lines 43, 47–56.

### TASK-003 — Enforce immutable HR-assigned subject bindings
- **Scope:** Migrate the `employee_oidc_bindings` table; add transaction-safe insert-only `(configured issuer, HR-supplied subject)` assignment, uniqueness constraints and DB privilege/trigger protection against reassignment. An employee may remain unbound until HR assigns a subject; no email/name matching.
- **requirement_ids:** `REQ-001`, `REQ-003`, `REQ-004`, `REQ-005`, `REQ-007`.
- **Acceptance:** A binding can be inserted once by the authorized service, is unique across employees, resolves only its assigned record, and cannot be cleared, replaced or inserted for a second employee; failed transactions leave existing bindings unchanged.
- **depends_on:** `TASK-002`.
- **Evidence:** E-R (`stage_output`, `requirements_analysis`, `offset 0`); `assessment.md` lines 14, 19–20; `architecture-notes.md` lines 49–52, 58–61.

### TASK-004 — Validate corporate OIDC login
- **Scope:** Implement Fastify OIDC authorization-code + PKCE login/callback using configured issuer/client/redirect and a one-time, expiring PostgreSQL state/nonce/correlation transaction; verify token signature, issuer, audience, expiry and nonempty subject with mockable issuer configuration.
- **requirement_ids:** `REQ-001`, `REQ-002`, `REQ-003`, `REQ-004`, `REQ-005`, `REQ-006`, `REQ-007`.
- **Acceptance:** A mock issuer completes a valid login; invalid state, correlation, nonce, signature, issuer, audience, expiry or missing subject never creates an authenticated identity. No provider URL, credential or claim value is hard-coded.
- **depends_on:** `TASK-001`, `TASK-002`.
- **Evidence:** E-R (`stage_output`, `requirements_analysis`, `offset 0`); `assessment.md` lines 13–15, 20; `architecture-notes.md` lines 24, 32–34, 53–54, 58–60.

### TASK-005 — Store sessions and guard browser mutations
- **Scope:** Persist opaque server-side session digests in PostgreSQL; grant HR only on exact match against a configured trusted HR group/role claim in a validated OIDC identity. Implement secure HttpOnly same-origin cookie, expiry/revocation/logout, `/api/v1/session`, CSRF token check for unsafe requests, no-store responses, and fail startup if trusted-claim configuration is absent.
- **requirement_ids:** `REQ-001`, `REQ-002`, `REQ-003`, `REQ-004`, `REQ-005`, `REQ-006`, `REQ-007`.
- **Acceptance:** A valid identity without the matching HR claim receives an employee session (not HR); forged/unvalidated identity creates none; missing/malformed/nonmatching claim never confers HR. Expired/revoked sessions and missing CSRF on writes are rejected; cookie contains no identity or raw token and responses expose no OIDC token.
- **depends_on:** `TASK-004`.
- **Evidence:** E-R (`stage_output`, `requirements_analysis`, `offset 0`); `assessment.md` lines 14–15, 20; `architecture-notes.md` lines 35–36, 53, 58–64.

### TASK-006 — Centralize HR and self-record authorization
- **Scope:** Add route/service policy that requires HR for every `/api/v1/hr/*` operation before record lookup, and resolves `/api/v1/me/employee` only from the validated session `(issuer,sub)` binding. Never accept identity/role from client JSON or URL.
- **requirement_ids:** `REQ-001`, `REQ-002`, `REQ-003`, `REQ-004`, `REQ-005`, `REQ-006`, `REQ-007`.
- **Acceptance:** Policy tests deny non-HR HR reads/writes before lookup, allow bound non-HR self-read even without HR claim, return no record for unbound subjects, and cannot be redirected to another subject by changing an ID or body. Missing trusted HR claim does not block bound self-read.
- **depends_on:** `TASK-003`, `TASK-005`.
- **Evidence:** E-R (`stage_output`, `requirements_analysis`, `offset 0`); `architecture-notes.md` lines 37–45, 58–61.

### TASK-007 — Implement HR employee creation API
- **Scope:** Implement `POST /api/v1/hr/employees` using strict shared validation, employee insert and optional HR subject assignment in one transaction; map number/subject uniqueness to safe 409 errors.
- **requirement_ids:** `REQ-001`, `REQ-006`, `REQ-008`, `REQ-009`, `REQ-010`, `REQ-011`.
- **Acceptance:** HR POST returns 201/Location and a reloadable persisted record with all four categories; optional subject binds only to configured issuer; invalid fields or duplicate number/subject leave no partial row, while a non-HR POST is 403 with no insert.
- **depends_on:** `TASK-002`, `TASK-003`, `TASK-006`.
- **Evidence:** E-R (`stage_output`, `requirements_analysis`, `offset 0`); `architecture-notes.md` lines 38, 43–52.

### TASK-008 — Implement HR list and detail read APIs
- **Scope:** Implement HR-only bounded cursor list and `GET /api/v1/hr/employees/{id}`; use stable pagination, safe response shapes and 404 for absent records.
- **requirement_ids:** `REQ-002`, `REQ-005`, `REQ-008`, `REQ-009`, `REQ-010`, `REQ-011`.
- **Acceptance:** HR can page and load a seeded record with saved identity, contact, job and department fields; an employee gets 403 for list/detail regardless of whether the target ID exists and sees no record metadata.
- **depends_on:** `TASK-002`, `TASK-006`.
- **Evidence:** E-R (`stage_output`, `requirements_analysis`, `offset 0`); `architecture-notes.md` lines 37, 39, 43–45.

### TASK-009 — Implement conditional HR update API
- **Scope:** Implement `PATCH /api/v1/hr/employees/{id}` with allowed-field-only validation, atomic version/ETag concurrency, optional insert-only subject assignment and immutable employee number/assigned subject.
- **requirement_ids:** `REQ-003`, `REQ-007`, `REQ-008`, `REQ-009`, `REQ-010`, `REQ-011`.
- **Acceptance:** An HR edit to each mutable category persists and is visible through HR read; missing/stale version, attempted number or assigned-subject replacement, invalid payload and conflicting subject cannot silently change saved data; employee PATCH is 403 without mutation.
- **depends_on:** `TASK-002`, `TASK-003`, `TASK-006`, `TASK-008`.
- **Evidence:** E-R (`stage_output`, `requirements_analysis`, `offset 0`); `architecture-notes.md` lines 40, 43–45, 49–52.

### TASK-010 — Implement bound employee self-read API
- **Scope:** Implement `GET /api/v1/me/employee` with current `(issuer,sub)` binding lookup; return only self-safe profile fields, without an arbitrary ID, subject or HR-only metadata.
- **requirement_ids:** `REQ-004`, `REQ-005`, `REQ-008`, `REQ-009`, `REQ-010`, `REQ-011`.
- **Acceptance:** A bound, valid non-HR session with **no HR claim** reads exactly its own persisted four-category details; another record cannot be selected through URL, query or body; an unbound session receives `OWN_RECORD_NOT_LINKED` without disclosure.
- **depends_on:** `TASK-002`, `TASK-003`, `TASK-006`.
- **Evidence:** E-R (`stage_output`, `requirements_analysis`, `offset 0`); `architecture-notes.md` lines 41, 43–45, 58–64.

### TASK-011 — Exercise negative authorization and mutation tests
- **Scope:** Add route/service integration tests with two synthetic employees and HR, non-HR, expired and unbound mock identities; verify denial paths against database snapshots before and after requests.
- **requirement_ids:** `REQ-005`, `REQ-006`, `REQ-007`.
- **Acceptance:** Employee list/detail access to another record is denied without disclosure; employee create is denied with row count unchanged; employee PATCH on own **and** foreign record is denied with values/version unchanged. Missing/nonmatching HR claim does not grant HR, while bound non-HR without HR claim can self-read; forged identity, foreign-subject input and unbound self-read cannot reveal records.
- **depends_on:** `TASK-007`, `TASK-008`, `TASK-009`, `TASK-010`.
- **Evidence:** E-R (`stage_output`, `requirements_analysis`, `offset 0`); `architecture-notes.md` lines 45, 58–64, 87–89.

### TASK-012 — Build the same-origin portal shell
- **Scope:** Serve React assets through Fastify, add login/logout and session-aware navigation to HR or “My record”; keep CSRF in memory and requests same-origin, with accessible error/loading states and no browser token storage.
- **requirement_ids:** `REQ-001`, `REQ-002`, `REQ-003`, `REQ-004`, `REQ-005`, `REQ-006`, `REQ-007`.
- **Acceptance:** Mock HR and non-HR sessions navigate to their respective routes; signed-out users are offered login; non-HR UI has no HR actions or arbitrary employee-ID input. A direct unauthorized request is still rejected by API policy.
- **depends_on:** `TASK-001`, `TASK-005`, `TASK-006`.
- **Evidence:** E-R (`stage_output`, `requirements_analysis`, `offset 0`); E-U (`stage_output`, `ui_analysis`, `offset 0`, no inspectable UI); `architecture-notes.md` lines 17–24, 58–64.

### TASK-013 — Build HR employee list and detail views
- **Scope:** Implement paginated HR list and record detail screens displaying all six selected fields and safe empty/error states from HR read APIs.
- **requirement_ids:** `REQ-002`, `REQ-008`, `REQ-009`, `REQ-010`, `REQ-011`.
- **Acceptance:** Mock HR can page, select a saved employee and see employee number/name, work email/phone, job title and department name; non-HR has no list/detail navigation and direct API calls remain forbidden.
- **depends_on:** `TASK-008`, `TASK-012`.
- **Evidence:** E-R (`stage_output`, `requirements_analysis`, `offset 0`); E-U (`stage_output`, `ui_analysis`, `offset 0`, no inspectable UI); `architecture-notes.md` lines 17–19, 37, 39, 43.

### TASK-014 — Build HR create form
- **Scope:** Implement an HR-only record form for the six selected fields and optional exact subject assignment, with inline validation/safe conflict feedback and navigation to saved detail.
- **requirement_ids:** `REQ-001`, `REQ-008`, `REQ-009`, `REQ-010`, `REQ-011`.
- **Acceptance:** Mock HR submits an employee with four categories, receives a created detail view and sees the same persisted values after refresh; optional subject is not derived from name/email; failed validation/409 shows no false success. Employee UI cannot create.
- **depends_on:** `TASK-007`, `TASK-012`, `TASK-013`.
- **Evidence:** E-R (`stage_output`, `requirements_analysis`, `offset 0`); E-U (`stage_output`, `ui_analysis`, `offset 0`, no inspectable UI); `architecture-notes.md` lines 17–19, 38, 43–45.

### TASK-015 — Build HR edit form
- **Scope:** Add HR-only editable basic fields and optional initial subject assignment to detail view; send If-Match version and handle conflicts by prompting refresh, with no number/reassignment control.
- **requirement_ids:** `REQ-003`, `REQ-008`, `REQ-009`, `REQ-010`, `REQ-011`.
- **Acceptance:** HR changes each mutable category and sees it after reload; conflicting stale edit leaves latest server version intact and displays conflict; assigned subject and employee number cannot be edited in UI or API. Employee sees no edit affordance.
- **depends_on:** `TASK-009`, `TASK-012`, `TASK-013`.
- **Evidence:** E-R (`stage_output`, `requirements_analysis`, `offset 0`); E-U (`stage_output`, `ui_analysis`, `offset 0`, no inspectable UI); `architecture-notes.md` lines 17–19, 40, 43–45.

### TASK-016 — Build read-only employee “My record”
- **Scope:** Load `/api/v1/me/employee`, render the six approved fields and a non-disclosing unbound/error state; offer no self-service create/edit or record-ID selector.
- **requirement_ids:** `REQ-004`, `REQ-005`, `REQ-006`, `REQ-007`, `REQ-008`, `REQ-009`, `REQ-010`, `REQ-011`.
- **Acceptance:** A bound non-HR user without HR claim sees only their own saved fields after refresh; unbound user sees no other profile; there is no create, edit or lookup control, and API negative tests still enforce denial.
- **depends_on:** `TASK-010`, `TASK-012`.
- **Evidence:** E-R (`stage_output`, `requirements_analysis`, `offset 0`); E-U (`stage_output`, `ui_analysis`, `offset 0`, no inspectable UI); `architecture-notes.md` lines 17–19, 41, 58–61.

### TASK-017 — Verify first-release journeys end to end
- **Scope:** Add isolated browser/API/PostgreSQL tests for mock OIDC HR create → read → update and non-HR self-read; repeat with a second employee to check cross-record isolation and persistent four-category values.
- **requirement_ids:** `REQ-001`, `REQ-002`, `REQ-003`, `REQ-004`, `REQ-005`, `REQ-006`, `REQ-007`, `REQ-008`, `REQ-009`, `REQ-010`, `REQ-011`.
- **Acceptance:** Automated test starts from a fresh schema, verifies all four categories survive save/reload/update, checks own vs foreign views and denied employee POST/PATCH with unchanged database, and finishes without an IdP production credential or real employee data.
- **depends_on:** `TASK-011`, `TASK-013`, `TASK-014`, `TASK-015`, `TASK-016`.
- **Evidence:** E-R (`stage_output`, `requirements_analysis`, `offset 0`); E-U (`stage_output`, `ui_analysis`, `offset 0`, no inspectable UI); `architecture-notes.md` lines 87–89.

### TASK-018 — Package app and gate builds
- **Scope:** Produce pinned, non-root container packaging for same-origin Fastify/React; add CI frozen install, lint, typecheck, tests, build, container smoke and clean/previous-schema migration checks.
- **requirement_ids:** `REQ-001`, `REQ-002`, `REQ-003`, `REQ-004`, `REQ-005`, `REQ-006`, `REQ-007`, `REQ-008`, `REQ-009`, `REQ-010`, `REQ-011` (supporting tested delivery).
- **Acceptance:** A local container serves static UI and health endpoints, all CI checks including authorization/persistence tests pass, migration job is separately runnable, and image/logs contain no credentials or sample employee PII.
- **depends_on:** `TASK-001`, `TASK-017`.
- **Evidence:** E-R (`stage_output`, `requirements_analysis`, `offset 0`); `assessment.md` lines 17–20; `architecture-notes.md` lines 21–22, 47–56, 87–89.

### TASK-019 — Prepare parameterized Container Apps deployment
- **Scope:** Add reviewed infrastructure/deployment definitions for Container Apps, private-access managed PostgreSQL, managed identity and secret references, separate locked migration job, readiness/liveness, bounded DB pool and PII-free request diagnostics. Parameterize the approved corporate entry point, issuer/client/HR claim and private networking; do not invent production values or deploy without owner approvals.
- **requirement_ids:** `REQ-001`, `REQ-002`, `REQ-003`, `REQ-004`, `REQ-005`, `REQ-006`, `REQ-007`, `REQ-008`, `REQ-009`, `REQ-010`, `REQ-011` (supporting secure operation/persistence).
- **Acceptance:** IaC validation and an authorized nonproduction smoke exercise (or documented locally reproducible test with placeholders until access is provided) show migration lock, TLS/DB readiness, secure secret injection, generic health responses and redacted logs; unknown production values are explicit required inputs, not hard-coded defaults. No production rollout is claimed complete.
- **depends_on:** `TASK-002`, `TASK-005`, `TASK-018`.
- **Evidence:** E-R (`stage_output`, `requirements_analysis`, `offset 0`); `assessment.md` lines 17–20, 29–33; `architecture-notes.md` lines 47–56, 66–74, 87–91.

## Explicit requirement coverage

All IDs refer to E-R (`stage_output`, `requirements_analysis`, `offset 0`); there is **no** unimplemented/disposition-only approved requirement.

| Requirement | Direct implementation tasks | Verification/support tasks | Checked behavior |
| --- | --- | --- | --- |
| `REQ-001` HR create | `TASK-002`, `TASK-003`, `TASK-007`, `TASK-014` | `TASK-001`, `TASK-004`–`TASK-006`, `TASK-012`, `TASK-017`–`TASK-019` | HR can save and re-read new record. |
| `REQ-002` HR read | `TASK-008`, `TASK-013` | `TASK-001`, `TASK-004`–`TASK-006`, `TASK-012`, `TASK-017`–`TASK-019` | HR sees persisted detail. |
| `REQ-003` HR update | `TASK-002`, `TASK-003`, `TASK-009`, `TASK-015` | `TASK-001`, `TASK-004`–`TASK-006`, `TASK-012`, `TASK-017`–`TASK-019` | HR edit persists; immutable keys and stale version protected. |
| `REQ-004` own read | `TASK-003`, `TASK-006`, `TASK-010`, `TASK-016` | `TASK-001`, `TASK-004`, `TASK-005`, `TASK-012`, `TASK-017`–`TASK-019` | Bound non-HR self-read works without HR claim. |
| `REQ-005` prevent foreign read | `TASK-003`, `TASK-006`, `TASK-008`, `TASK-010`, `TASK-011` | `TASK-004`, `TASK-005`, `TASK-012`, `TASK-016`–`TASK-019` | No employee enumeration or foreign disclosure. |
| `REQ-006` prevent employee create | `TASK-006`, `TASK-007`, `TASK-011` | `TASK-004`, `TASK-005`, `TASK-012`, `TASK-016`–`TASK-019` | Denial leaves row count unchanged. |
| `REQ-007` prevent employee update | `TASK-003`, `TASK-006`, `TASK-009`, `TASK-011` | `TASK-004`, `TASK-005`, `TASK-012`, `TASK-016`–`TASK-019` | Denial of own/foreign edits leaves data unchanged. |
| `REQ-008` identity persistence | `TASK-002`, `TASK-007`–`TASK-010`, `TASK-013`–`TASK-016` | `TASK-001`, `TASK-017`–`TASK-019` | Employee number/full name survive save/reload. |
| `REQ-009` contact persistence | `TASK-002`, `TASK-007`–`TASK-010`, `TASK-013`–`TASK-016` | `TASK-001`, `TASK-017`–`TASK-019` | Work email/phone survive save/reload. |
| `REQ-010` job persistence | `TASK-002`, `TASK-007`–`TASK-010`, `TASK-013`–`TASK-016` | `TASK-001`, `TASK-017`–`TASK-019` | Job title survives save/reload. |
| `REQ-011` department persistence | `TASK-002`, `TASK-007`–`TASK-010`, `TASK-013`–`TASK-016` | `TASK-001`, `TASK-017`–`TASK-019` | Department name survives save/reload. |

## DAG review and handoff

The listed `TASK-001` → `TASK-019` order is a topological order: every `depends_on` points strictly to a lower-numbered TASK, and every referenced task exists. There are no self-dependencies, backward edges or cycles. Independent branches (HR read vs create, self read vs HR update, UI views) may be developed in parallel once their explicit prerequisites complete. `TASK-017` joins behavior/test branches; packaging and parameterized deployment follow. Production identity registration, exact HR claim, subject-verification procedure, security/privacy/accessibility/retention and network/recovery approvals remain owner inputs before go-live, not assumed implementation or new REQs. T003 may use this map when writing the pinned JSON/Markdown contract; this task changes neither deliverable.
