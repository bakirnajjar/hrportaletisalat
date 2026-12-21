# Solution design — Etisalat UAE HR portal

**Stage:** `solution_design` · **Contract:** `schema_version 1.1` · **Status:** proposed design and future implementation tasks, not an implemented application or a production deployment.

## Evidence and boundaries

| Key | Source type | Source ID | Exact locator | Interpretation |
| --- | --- | --- | --- | --- |
| E-S | `user_story` | `user_story` | `characters 0-8000` | “Create HR Portal for Etisalat UAE”; the story gives no field-level or technical specification. |
| E-R | `stage_output` | `requirements_analysis` | `offset 0` | Approved `REQ-001`–`REQ-011`, including HR create/read/update, employee self-read, denial of employee access to other records and writes, and four persisted basic-detail categories. |
| E-U | `stage_output` | `ui_analysis` | `offset 0` | `not_applicable`: no inspectable UI artifacts; no observed UI behavior is claimed. The screens here are **proposed**. |

There are no attachments and no organization-knowledge citations. The approved first release excludes leave, approvals, compensation, employment documents, bulk import, deactivation, deletion and employee editing. Security, delivery and diagnostic work are supporting design decisions, not new business requirements. Decisions confirmed by the user during assessment and the approved T001/T002 design notes are design provenance rather than additional source references.

## Architecture

### Components, interactions and choices

Propose a pinned pnpm TypeScript workspace: `apps/web` (React 19/Vite), `apps/api` (Node.js 24 LTS/Fastify 5), `packages/contracts` (Zod request/response contracts), and `db/migrations` (reviewed PostgreSQL SQL migrations via a pinned migration tool). Fastify serves both the built browser assets and `/api/v1/*` on one origin. Modules separate OIDC login/session, central authorization, employee services/routes, parameterized `pg` repository, diagnostics and health. A browser starts OIDC authorization-code + PKCE at `/auth/login`; callback validates the one-time state/nonce/correlation, issuer, signature, audience, expiry and nonempty subject. The server establishes a revocable opaque-cookie session. HR requests pass the HR-claim policy **before** database lookup. Employee requests use only the validated `(issuer,sub)` binding to load their own record. The UI hides unavailable actions, but the API, not visibility, enforces access.

One proposed Azure Container App hosts the same-origin UI/API; a separate locked migration job accesses private-network Azure Database for PostgreSQL Flexible Server. An owner-approved corporate entry point and private DNS/network route are required; no public ingress, existing gateway, IdP registration or corporate security approval is assumed. Managed identity with Key Vault-referenced secrets supplies credentials. Client and migration database roles are separate. There is no browser-to-DB connection.

### HTTP contracts

All proposed JSON routes use HTTPS, strict schemas, no-store identity/profile responses, server-generated opaque request IDs, and an error envelope `{error:{code,message},requestId}` without submitted values or record existence leakage.

| Route | Caller and contract |
| --- | --- |
| `GET /auth/login`, `GET /auth/callback` | Start OIDC code + PKCE; callback validates one-time state, nonce, correlation, issuer/audience/signature/expiry/subject and redirects to HR or own-record UI on validated claim. |
| `POST /auth/logout` | Authenticated browser, CSRF header; revoke server session, clear cookie; upstream SSO logout is not presumed. |
| `GET /api/v1/session`, `GET /api/v1/session/csrf` | Authenticated same-origin browser; reveal only `role: "hr"|"employee"` or ephemeral CSRF token, never raw tokens/subject. |
| `GET /api/v1/hr/employees?cursor=&limit=` | HR-only stable, bounded opaque cursor list; `limit` 1–50, default 20; `{items,nextCursor}`. |
| `POST /api/v1/hr/employees` | HR-only `EmployeeCreate`; `201`, persisted employee and `Location`; number/subject conflict `409`, invalid payload `400`. |
| `GET /api/v1/hr/employees/{id}` | HR-only UUID detail or `404`; non-HR always `403` before lookup. |
| `PATCH /api/v1/hr/employees/{id}` | HR-only nonempty allowlisted patch with `If-Match` version; atomic increment and ETag; missing precondition `428`, stale `409`. Never change employee number or assigned subject. |
| `GET /api/v1/me/employee` | Any authenticated **bound** subject, including non-HR without the HR claim; exact `(issuer,sub)` lookup with no chosen ID; unbound `404 OWN_RECORD_NOT_LINKED`. No employee-side write endpoint exists. |

`EmployeeFields`: `employeeNumber`, `fullName` (identity); `workEmail`, `phone` (contact); `jobTitle` (job); `departmentName` (department). Create accepts these fields plus optional exact `oidcSubject`; issuer is chosen by server configuration. Patch permits full name, email, phone, job title, department name and **initial** subject assignment, not number, issuer, role, employee ID or timestamps. HR responses include UUID, fields, assigned subject or null, version and timestamps; self response contains UUID and fields but no subject or HR-only metadata. Unknown JSON keys are rejected. Tentative engineering bounds: trimmed/NFC employee number 1–64 (case-normalized uniqueness), full name 1–200, syntactically checked work email 1–254, optional phone 1–32 or null, title/department 1–120, opaque subject 1–255; no unique email, phone-region rule or assumed department taxonomy. `401 AUTH_REQUIRED` means unauthenticated/expired; `403 FORBIDDEN` protects HR routes and `403 CSRF_INVALID` guards unsafe requests; `400 INVALID_INPUT`, `404 RECORD_NOT_FOUND` or `OWN_RECORD_NOT_LINKED`, `409 EMPLOYEE_NUMBER_CONFLICT`/`SUBJECT_CONFLICT`/`VERSION_CONFLICT`/`SUBJECT_IMMUTABLE`, `428 PRECONDITION_REQUIRED` and `503 DEPENDENCY_UNAVAILABLE` are safe error cases.

### Persistence, security and operations

Forward-only migrations create `employees` with UUID PK, display/unique normalized immutable employee number, six basic fields, integer version and UTC timestamps; `(employee_number_key,id)` supports stable HR pagination. `employee_oidc_bindings` has employee ID PK referencing employees with delete restricted, configured issuer, HR-supplied subject, assigned timestamp and unique `(issuer,subject)`; an absent row means not assigned. Insert the initial binding in the create transaction or later exactly once; a restricted runtime DB role and DB trigger/privileges prevent reassignment or deletion. `web_sessions` stores random-cookie digest, authenticated issuer/subject, role and expiry, not raw cookies or OIDC tokens. `oidc_login_transactions` stores short-lived one-time state/correlation digests, nonce, PKCE verifier and allowed local return path. Never derive binding from employee number, email, name or request parameters.

Use configured OIDC discovery/JWKS and exact HTTPS redirect, verify tokens before interpreting a trusted configured HR group/role string or string-array claim; missing/malformed/nonmatching claim **never** grants HR. A validated bound non-HR identity without HR claim **does** self-read. Missing trusted-claim *configuration* fails startup, while no claim on an otherwise valid token produces an employee session. A random `__Host-hr_session` cookie uses `Secure; HttpOnly; SameSite=Lax; Path=/`, with digest stored server-side and revocation/expiry; proposed 60-minute absolute/15-minute idle timeouts and claim-snapshot staleness require owner review. Browser mutation checks include `X-CSRF-Token`, same-origin `Origin`/`Referer` verification and restrictive response headers/CSP; UI stores no OIDC tokens. Self-read always resolves the current DB binding. No record identifiers, subjects, employee PII, cookies, claims or payloads enter operational logs/metrics/traces.

Apply additive migrations before routing traffic to a pinned image; run one migration job with DB lock and separate DDL role; test fresh and previous schema; TLS-verify app-to-DB; restrict runtime role. Plan DB backup/restore rehearsal before go-live, with retention/RPO/RTO agreed by owners. Bound DB pool (`maxReplicas × poolMax` within DB connection budget), timeouts and capped retries only for safe transient reads; do not blindly retry uncertain writes. `/health/live` checks process, `/health/ready` checks DB and returns generic status. Controlled revisions, readiness/liveness, resource budgets and alerts cover latency/errors, pool/DB saturation, OIDC failures and authorization spikes. Emit only UTC time, random request ID, route **template**, coarse action/status/duration/error/dependency state in access-controlled diagnostics. Owner approval of network path, secret rotation, security/accessibility/privacy/audit/localization and operational targets remains pending.

### Decision register

| Decision | Selected | Alternative and rationale |
| --- | --- | --- |
| D-01 | Same-origin TypeScript React/Fastify BFF | Separate browser API origin and browser bearer tokens add CORS/token exposure; server-rendered framework unnecessary for these forms. |
| D-02 | Corporate OIDC code + PKCE with revocable DB session and validated HR claim | Local passwords contradict SSO; browser tokens expose credentials; stateless sessions complicate revocation and claim staleness. |
| D-03 | Unique immutable, HR-assigned `(issuer,sub)` binding | Email/name matching can change or collide; self-assignment could disclose other records; HRIS sync exceeds scope. |
| D-04 | Relational PostgreSQL and HR endpoints plus `/me` only | Arbitrary employee-ID read endpoint is risky; document store adds little for fixed fields and constraints. |
| D-05 | Atomic version-checked PATCH; number/subject immutable | Last-write-wins loses HR edits and mutable identity keys undermine ownership. |
| D-06 | Private managed DB, Key Vault secret references, approved corporate ingress | Public database/assumed public portal entry expand exposure and presume unapproved infrastructure. |

## Dependency-ordered implementation tasks

In each task below, `E-R`, `E-U` and `E-S` refer **exactly** to the source type/ID/locator table above; E-U supports only the absence of observed UI evidence, **not** any particular proposed screen. Each task includes the exact approved requirement identifiers, dependencies, and reviewable acceptance condition.

### TASK-001 — Establish the TypeScript workspace and API contracts
**Requirements:** `REQ-001`, `REQ-002`, `REQ-003`, `REQ-004`, `REQ-008`, `REQ-009`, `REQ-010`, `REQ-011`. **Depends on:** none. **Sources:** E-R, E-S.

Create a pinned pnpm/TypeScript workspace with React/Vite `apps/web`, Fastify `apps/api`, shared Zod HTTP contracts and baseline typecheck/lint/test/build scripts. Define basic employee-field DTOs and safe errors; no record operation yet.

**Acceptance:** Frozen-lockfile install, typecheck, lint and build succeed; shared contracts represent employee number/full name, work email/phone, job title and department name, with no compensation/document/leave fields.

### TASK-002 — Migrate and test employee profile persistence
**Requirements:** `REQ-001`, `REQ-003`, `REQ-008`, `REQ-009`, `REQ-010`, `REQ-011`. **Depends on:** `TASK-001`. **Sources:** E-R.

Add reviewed PostgreSQL migration and parameterized repository for employee UUID, unique immutable normalized employee number, full name, work email, nullable phone, job title, department name, timestamps and version. Add restrictive runtime versus migration DB roles.

**Acceptance:** Clean-database migration and repository tests insert, reload and change each of the four approved categories; duplicate normalized employee numbers fail, and a version-checked update cannot change employee number. No delete/deactivation workflow exists.

### TASK-003 — Enforce immutable HR-assigned subject bindings
**Requirements:** `REQ-001`, `REQ-003`, `REQ-004`, `REQ-005`, `REQ-007`. **Depends on:** `TASK-002`. **Sources:** E-R.

Migrate `employee_oidc_bindings`; add transaction-safe insert-only `(configured issuer, HR-supplied subject)` assignment, uniqueness and DB privilege/trigger protection against reassignment. Unbound records are possible; never match by email/name.

**Acceptance:** A binding can be inserted once by the authorized service, is unique across employees, resolves only its assigned record, and cannot be cleared, replaced or inserted for a second employee; failed transactions leave existing bindings unchanged.

### TASK-004 — Validate corporate OIDC login
**Requirements:** `REQ-001`, `REQ-002`, `REQ-003`, `REQ-004`, `REQ-005`, `REQ-006`, `REQ-007`. **Depends on:** `TASK-001`, `TASK-002`. **Sources:** E-R.

Implement Fastify OIDC authorization-code plus PKCE login/callback with configured issuer/client/redirect and one-time expiring PostgreSQL state/nonce/correlation transaction; verify token signature, issuer, audience, expiry and nonempty subject with mockable issuer configuration.

**Acceptance:** A mock issuer completes a valid login; invalid state, correlation, nonce, signature, issuer, audience, expiry or missing subject never creates an authenticated identity. No provider URL, credential or claim value is hard-coded.

### TASK-005 — Store sessions and guard browser mutations
**Requirements:** `REQ-001`, `REQ-002`, `REQ-003`, `REQ-004`, `REQ-005`, `REQ-006`, `REQ-007`. **Depends on:** `TASK-004`. **Sources:** E-R.

Persist opaque server-side session digests in PostgreSQL; grant HR only on exact configured trusted group/role claim in validated OIDC identity. Implement secure HttpOnly same-origin cookie, expiry/revocation/logout, `/api/v1/session`, CSRF token check for unsafe requests, no-store responses and startup failure if trusted-claim configuration is absent.

**Acceptance:** A valid identity without matching HR claim receives employee session (not HR); forged/unvalidated identity creates none; missing/malformed/nonmatching claim never confers HR. Expired/revoked sessions and missing CSRF on writes are rejected; cookie contains no identity/raw token and responses expose no OIDC token.

### TASK-006 — Centralize HR and self-record authorization
**Requirements:** `REQ-001`, `REQ-002`, `REQ-003`, `REQ-004`, `REQ-005`, `REQ-006`, `REQ-007`. **Depends on:** `TASK-003`, `TASK-005`. **Sources:** E-R.

Add route/service policy requiring HR for every `/api/v1/hr/*` operation before record lookup; resolve `/api/v1/me/employee` only from validated session `(issuer,sub)` binding. Never accept identity or role from client JSON or URL.

**Acceptance:** Policy tests deny non-HR HR reads/writes before lookup, allow bound non-HR self-read even without HR claim, return no record for unbound subjects, and cannot be redirected to another subject by changing an ID/body. Missing trusted HR claim does not block bound self-read.

### TASK-007 — Implement HR employee creation API
**Requirements:** `REQ-001`, `REQ-006`, `REQ-008`, `REQ-009`, `REQ-010`, `REQ-011`. **Depends on:** `TASK-002`, `TASK-003`, `TASK-006`. **Sources:** E-R.

Implement `POST /api/v1/hr/employees` with strict shared validation, employee insert and optional HR subject assignment in one transaction; map number/subject uniqueness to safe 409 errors.

**Acceptance:** HR POST returns 201/Location and a reloadable persisted record with all four categories; optional subject binds only to configured issuer; invalid fields or duplicate number/subject leave no partial row, while a non-HR POST is 403 with no insert.

### TASK-008 — Implement HR list and detail read APIs
**Requirements:** `REQ-002`, `REQ-005`, `REQ-008`, `REQ-009`, `REQ-010`, `REQ-011`. **Depends on:** `TASK-002`, `TASK-006`. **Sources:** E-R.

Implement HR-only bounded cursor list and `GET /api/v1/hr/employees/{id}`; use stable pagination, safe response shapes and 404 for absent records.

**Acceptance:** HR can page and load a seeded record with saved identity, contact, job and department fields; an employee gets 403 for list/detail regardless of whether the target ID exists and sees no record metadata.

### TASK-009 — Implement conditional HR update API
**Requirements:** `REQ-003`, `REQ-007`, `REQ-008`, `REQ-009`, `REQ-010`, `REQ-011`. **Depends on:** `TASK-002`, `TASK-003`, `TASK-006`, `TASK-008`. **Sources:** E-R.

Implement `PATCH /api/v1/hr/employees/{id}` with allowed-field-only validation, atomic version/ETag concurrency, optional insert-only subject assignment and immutable employee number/assigned subject.

**Acceptance:** An HR edit to each mutable category persists and is visible through HR read; missing/stale version, attempted number or assigned-subject replacement, invalid payload and conflicting subject cannot silently change saved data; employee PATCH is 403 without mutation.

### TASK-010 — Implement bound employee self-read API
**Requirements:** `REQ-004`, `REQ-005`, `REQ-008`, `REQ-009`, `REQ-010`, `REQ-011`. **Depends on:** `TASK-002`, `TASK-003`, `TASK-006`. **Sources:** E-R.

Implement `GET /api/v1/me/employee` using current `(issuer,sub)` binding lookup; return self-safe profile fields without arbitrary ID, subject or HR-only metadata.

**Acceptance:** A bound valid non-HR session with no HR claim reads exactly its own persisted four-category details; another record cannot be selected through URL, query or body; an unbound session receives `OWN_RECORD_NOT_LINKED` without disclosure.

### TASK-011 — Exercise negative authorization and mutation tests
**Requirements:** `REQ-005`, `REQ-006`, `REQ-007`. **Depends on:** `TASK-007`, `TASK-008`, `TASK-009`, `TASK-010`. **Sources:** E-R.

Add route/service integration tests with two synthetic employees and HR, non-HR, expired and unbound mock identities; verify denial paths against DB snapshots before and after requests.

**Acceptance:** Employee list/detail access to another record is denied without disclosure; employee create is denied with row count unchanged; employee PATCH on own and foreign record is denied with values/version unchanged. Missing/nonmatching HR claim does not grant HR, while bound non-HR without HR claim can self-read; forged identity, foreign-subject input and unbound self-read cannot reveal records.

### TASK-012 — Build the same-origin portal shell
**Requirements:** `REQ-001`, `REQ-002`, `REQ-003`, `REQ-004`, `REQ-005`, `REQ-006`, `REQ-007`. **Depends on:** `TASK-001`, `TASK-005`, `TASK-006`. **Sources:** E-R, E-U.

Serve React assets through Fastify, add login/logout and session-aware navigation to HR or “My record”; keep CSRF in memory and requests same-origin, with accessible error/loading states and no browser token storage. These are proposed, not observed screens.

**Acceptance:** Mock HR and non-HR sessions navigate to their respective routes; signed-out users are offered login; non-HR UI has no HR actions or arbitrary employee-ID input. A direct unauthorized request is still rejected by API policy.

### TASK-013 — Build HR employee list and detail views
**Requirements:** `REQ-002`, `REQ-008`, `REQ-009`, `REQ-010`, `REQ-011`. **Depends on:** `TASK-008`, `TASK-012`. **Sources:** E-R, E-U.

Implement proposed paginated HR list and record detail screens displaying all six selected fields and safe empty/error states from HR read APIs.

**Acceptance:** Mock HR can page, select a saved employee and see employee number/name, work email/phone, job title and department name; non-HR has no list/detail navigation and direct API calls remain forbidden.

### TASK-014 — Build HR create form
**Requirements:** `REQ-001`, `REQ-008`, `REQ-009`, `REQ-010`, `REQ-011`. **Depends on:** `TASK-007`, `TASK-012`, `TASK-013`. **Sources:** E-R, E-U.

Implement a proposed HR-only record form for the six selected fields and optional exact subject assignment, with inline validation/safe conflict feedback and navigation to saved detail.

**Acceptance:** Mock HR submits an employee with four categories, receives a created detail view and sees the same persisted values after refresh; optional subject is not derived from name/email; failed validation/409 shows no false success. Employee UI cannot create.

### TASK-015 — Build HR edit form
**Requirements:** `REQ-003`, `REQ-008`, `REQ-009`, `REQ-010`, `REQ-011`. **Depends on:** `TASK-009`, `TASK-012`, `TASK-013`. **Sources:** E-R, E-U.

Add proposed HR-only editable basic fields and optional initial subject assignment to detail view; send `If-Match` version and handle conflicts by prompting refresh, with no number/reassignment control.

**Acceptance:** HR changes each mutable category and sees it after reload; conflicting stale edit leaves latest server version intact and displays conflict; assigned subject and employee number cannot be edited in UI or API. Employee sees no edit affordance.

### TASK-016 — Build read-only employee My record
**Requirements:** `REQ-004`, `REQ-005`, `REQ-006`, `REQ-007`, `REQ-008`, `REQ-009`, `REQ-010`, `REQ-011`. **Depends on:** `TASK-010`, `TASK-012`. **Sources:** E-R, E-U.

Load `/api/v1/me/employee`, render six approved fields and a non-disclosing unbound/error state; offer no self-service create/edit or record-ID selector. Screen is proposed, not observed.

**Acceptance:** A bound non-HR user without HR claim sees only their own saved fields after refresh; unbound user sees no other profile; there is no create, edit or lookup control, and API negative tests still enforce denial.

### TASK-017 — Verify first-release journeys end to end
**Requirements:** `REQ-001`, `REQ-002`, `REQ-003`, `REQ-004`, `REQ-005`, `REQ-006`, `REQ-007`, `REQ-008`, `REQ-009`, `REQ-010`, `REQ-011`. **Depends on:** `TASK-011`, `TASK-013`, `TASK-014`, `TASK-015`, `TASK-016`. **Sources:** E-R, E-U.

Add isolated browser/API/PostgreSQL tests for mock OIDC HR create/read/update and non-HR self-read; repeat with second employee to check cross-record isolation and persistence across four categories.

**Acceptance:** Automated test starts from a fresh schema, verifies all four categories survive save/reload/update, checks own versus foreign views and denied employee POST/PATCH with unchanged database, and finishes without an IdP production credential or real employee data.

### TASK-018 — Package app and gate builds
**Requirements:** `REQ-001`, `REQ-002`, `REQ-003`, `REQ-004`, `REQ-005`, `REQ-006`, `REQ-007`, `REQ-008`, `REQ-009`, `REQ-010`, `REQ-011`. **Depends on:** `TASK-001`, `TASK-017`. **Sources:** E-R.

Produce pinned non-root container packaging for same-origin Fastify/React; add CI frozen install, lint, typecheck, tests, build, container smoke and clean/previous-schema migration checks.

**Acceptance:** A local container serves static UI and health endpoints, all CI checks including authorization/persistence tests pass, migration job is separately runnable, and image/logs contain no credentials or sample employee PII.

### TASK-019 — Prepare parameterized Container Apps deployment
**Requirements:** `REQ-001`, `REQ-002`, `REQ-003`, `REQ-004`, `REQ-005`, `REQ-006`, `REQ-007`, `REQ-008`, `REQ-009`, `REQ-010`, `REQ-011`. **Depends on:** `TASK-002`, `TASK-005`, `TASK-018`. **Sources:** E-R.

Add reviewed infrastructure/deployment definitions for Container Apps, private-access managed PostgreSQL, managed identity/secret references, separate locked migration job, readiness/liveness, bounded DB pool and PII-free diagnostics. Parameterize corporate entry point, issuer/client/HR claim and private network; do not invent production values or deploy without owner approvals.

**Acceptance:** IaC validation and authorized nonproduction smoke exercise (or documented locally reproducible test with placeholders until access is provided) show migration lock, TLS/DB readiness, secure secret injection, generic health responses and redacted logs; unknown production values are explicit required inputs, not hard-coded defaults. No production rollout is claimed complete.

## Explicit requirement traceability

All approved REQ IDs come from E-R (`stage_output`, `requirements_analysis`, `offset 0`). Every requirement has an implementation task; **coverage dispositions: `[]`**.

| Requirement | Direct implementation tasks | Verification/support tasks | Observable result |
| --- | --- | --- | --- |
| `REQ-001` HR create | `TASK-002`, `TASK-003`, `TASK-007`, `TASK-014` | `TASK-001`, `TASK-004`–`TASK-006`, `TASK-012`, `TASK-017`–`TASK-019` | HR saves and re-reads a new record. |
| `REQ-002` HR read | `TASK-008`, `TASK-013` | `TASK-001`, `TASK-004`–`TASK-006`, `TASK-012`, `TASK-017`–`TASK-019` | HR sees saved details. |
| `REQ-003` HR update | `TASK-002`, `TASK-003`, `TASK-009`, `TASK-015` | `TASK-001`, `TASK-004`–`TASK-006`, `TASK-012`, `TASK-017`–`TASK-019` | HR edit persists, immutable identity and stale version protected. |
| `REQ-004` own read | `TASK-003`, `TASK-006`, `TASK-010`, `TASK-016` | `TASK-001`, `TASK-004`, `TASK-005`, `TASK-012`, `TASK-017`–`TASK-019` | Bound non-HR self-read succeeds without HR claim. |
| `REQ-005` deny foreign read | `TASK-003`, `TASK-006`, `TASK-008`, `TASK-010`, `TASK-011` | `TASK-004`, `TASK-005`, `TASK-012`, `TASK-016`–`TASK-019` | No employee enumeration or foreign disclosure. |
| `REQ-006` deny employee create | `TASK-006`, `TASK-007`, `TASK-011` | `TASK-004`, `TASK-005`, `TASK-012`, `TASK-016`–`TASK-019` | Denial leaves row count unchanged. |
| `REQ-007` deny employee update | `TASK-003`, `TASK-006`, `TASK-009`, `TASK-011` | `TASK-004`, `TASK-005`, `TASK-012`, `TASK-016`–`TASK-019` | Own/foreign edits denied; rows unchanged. |
| `REQ-008` identity persistence | `TASK-002`, `TASK-007`–`TASK-010`, `TASK-013`–`TASK-016` | `TASK-001`, `TASK-017`–`TASK-019` | Number/name survive save and reload. |
| `REQ-009` contact persistence | `TASK-002`, `TASK-007`–`TASK-010`, `TASK-013`–`TASK-016` | `TASK-001`, `TASK-017`–`TASK-019` | Email/phone survive save and reload. |
| `REQ-010` job persistence | `TASK-002`, `TASK-007`–`TASK-010`, `TASK-013`–`TASK-016` | `TASK-001`, `TASK-017`–`TASK-019` | Job title survives save and reload. |
| `REQ-011` department persistence | `TASK-002`, `TASK-007`–`TASK-010`, `TASK-013`–`TASK-016` | `TASK-001`, `TASK-017`–`TASK-019` | Department survives save and reload. |

Every dependency points to an earlier existing task; `TASK-001`–`TASK-019` is a topological order without cycles. `TASK-017` joins API, policy and screen work; packaging and deployment definitions follow. None of these tasks claims implementation complete.

## Assumptions and open decisions

**Confirmed by user:** TypeScript portal/UI/API; existing corporate OIDC SSO with trusted HR group/role claim; stable immutable HR-assigned subject-to-employee mapping; six chosen fields; PostgreSQL; Azure Container Apps plus managed PostgreSQL. Missing HR claim cannot grant HR; an authenticated bound non-HR with no HR claim can self-read. HR create/view/update and employee own-record read-only are in scope. Leave, approvals, compensation, documents, deactivation and deletion are excluded.

**Design choices, not organization policy:** React/Fastify/pnpm, suggested validation limits and optional phone, PostgreSQL-backed session and tentative lifetimes, conditional updates, private-access topology, redacted operational telemetry and backup rehearsal. The UI predecessor is `not_applicable`; screens are proposals, not observations.

**Non-blocking questions for owners before production:**

1. What are the actual OIDC issuer, client/redirect, trusted HR claim path/value and approved HR subject-verification/assignment procedure? Use configurable placeholders and mock issuer until supplied.
2. Which corporate entry point, network/DNS/TLS placement, identity-secret rotation, security/privacy/accessibility/retention/audit/localization standards and recovery targets apply? Obtain owner approval and revise if these differ.
3. Are tentative field bounds, nullable phone, unbound preprovisioning, session/claim refresh and operational limits acceptable?

## Planned quality gates

`TASK-001` will scaffold the scripts/lockfile; **these commands do not currently imply a runnable application**. Planned build: `corepack pnpm install --frozen-lockfile`, `corepack pnpm typecheck`, `corepack pnpm build`; test: `corepack pnpm test`; lint: `corepack pnpm lint`. CI at `TASK-018` adds clean/previous-schema migrations, authorization/persistence tests, OIDC mock cases, browser journeys and container smoke; deployment validation at `TASK-019` requires an authorized environment or reproducible placeholder-based exercise. No real IdP credentials or employee records in tests.
