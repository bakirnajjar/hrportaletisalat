# T001 — proposed test-case inventory (not execution results)

This is an intermediate run artifact for the approved test-case-design plan, **not** product documentation or a claim that tests ran. T002 can turn the stable IDs below into the pinned JSON contract and matching Markdown. The contract's per-case schema allows only `id`, `title`, `requirement_ids`, `task_ids`, `steps`, `expected_results`, and `source_references`: put each case's level, preconditions and synthetic data in its numbered `steps`, rather than adding properties.

## Evidence and test fixture

- **R** = approved `stage_output`, `requirements_analysis`, `offset 0`: REQ-001–011 and all 12 acceptance criteria.
- **S0** = approved `stage_output`, `solution_design`, `offset 0`: architecture, proposed field/status limits and TASK-001–018.
- **S16** = approved `stage_output`, `solution_design`, `offset 16000`: TASK-019, deployment/operations, assumptions and `coverage_dispositions: []`.
- **U** = approved `stage_output`, `ui_analysis`, `offset 0`: `not_applicable` for observed UI evidence; all UI screens below are **proposals in S0**, not observed findings.
- **Story** = `user_story`, `user_story`, `characters 0-8000`: “Create HR Portal for Etisalat UAE”; cite only where first-release context helps. No further corporate policies are inferred from it.

Use a fresh isolated PostgreSQL test schema, a configurable mock OIDC issuer, a validated HR session with an *exact configured* trusted HR claim, bound non-HR synthetic subjects `subject-A`/`subject-B`, and an unbound `subject-U`. Records A/B have distinct numbers (`EMP-101`, `EMP-202`), names (`Test A`, `Test B`), work emails (`a@example.test`, `b@example.test`), phones (`+971500000101`, `+971500000202`), jobs (`Analyst`, `Engineer`) and departments (`People`, `Technology`); use nonproduction `.test` addresses and never real employee data or production IdP credentials. A valid CSRF token and current ETag are provided for authorized mutations except when explicitly testing absence/staleness. Compare PostgreSQL row counts/values/versions before and after denials; check responses for non-disclosure of B's six fields and identity metadata. The solution's field limits, nullable phone, cursor limit, status mappings and ETag choices are **proposed design behavior**, not approved personnel-data policy. Production issuer/client/HR-claim values, corporate ingress and organizational accessibility/privacy rules remain configuration/owner-approval inputs, not blockers for mock-based proposed tests.

## Stable case inventory

### TC-001 — Six-field workspace and contract gate
**REQ:** REQ-001, REQ-008, REQ-009, REQ-010, REQ-011. **TASK:** TASK-001. **Level:** build/contract. **Sources:** R, S0.
1. Given pinned pnpm workspace and frozen lockfile, run frozen install, typecheck, lint, unit tests and build in isolation; inspect shared create/read/update DTO keys.
2. Parse one synthetic six-field profile through the contracts; attempt excluded `compensation`, `documents` and `leave` keys.
**Expect:** all workspace checks exit zero; DTOs include number/name, email/phone, job and department; excluded and unknown input keys are rejected rather than persisted or returned.

### TC-002 — HR creation, HR detail and six-field persistence
**REQ:** REQ-001, REQ-002, REQ-008, REQ-009, REQ-010, REQ-011. **TASK:** TASK-002, TASK-007, TASK-008, TASK-013, TASK-014. **Level:** API/DB and proposed UI. **Sources:** R, S0, U.
1. Given fresh migrated DB, mock HR login and CSRF, enter A's six fields in the HR create form and submit once.
2. Verify POST `/api/v1/hr/employees` returns 201 and a `Location`; visit that URL and refresh the proposed HR detail view; reload the row with a separate DB read.
**Expect:** exactly one new employee row; the HR detail/API and reloaded row have `EMP-101`, `Test A`, `a@example.test`, `+971500000101`, `Analyst`, `People` in the appropriate four categories; no subject is inferred from email/name. This is the explicit save-and-subsequently-view proof for the four category criteria.

### TC-003 — HR conditional edit and four-category readback
**REQ:** REQ-003, REQ-008, REQ-009, REQ-010, REQ-011. **TASK:** TASK-002, TASK-009, TASK-015. **Level:** API/DB and proposed UI. **Sources:** R, S0, U.
1. Given A and mock HR, capture GET ETag; from the HR edit view PATCH mutable `fullName`, `workEmail`, `phone`, `jobTitle`, `departmentName` to distinct synthetic replacement values using `If-Match`.
2. Reload detail and DB row with a fresh request.
**Expect:** successful PATCH yields a new version/ETag; every changed identity/contact/job/department value persists after reload, while `employeeNumber` stays `EMP-101`; proposed UI displays these saved values.

### TC-004 — Bound employee self-read without HR claim
**REQ:** REQ-004, REQ-008, REQ-009, REQ-010, REQ-011. **TASK:** TASK-003, TASK-005, TASK-006, TASK-010, TASK-016. **Level:** API/browser. **Sources:** R, S0, U.
1. Given HR-assigned `(mockIssuer,subject-A)` bound to A, create a validated non-HR session **without** the HR claim and GET `/api/v1/me/employee`; load/refresh My record.
**Expect:** 200 with exactly A's saved six basic fields, including all four detail categories; no B data, subject, HR-only metadata, selector or create/edit affordance. Missing HR claim does not prevent bound self-read.

### TC-005 — Employee A cannot read B, existing or missing HR target
**REQ:** REQ-005. **TASK:** TASK-006, TASK-008, TASK-010, TASK-011. **Level:** authorization integration. **Sources:** R, S0.
1. Given separately bound A/B, call HR list and `/api/v1/hr/employees/{B-id}` with A's non-HR session, then try an absent UUID; also attempt to select B through self-read query/body/URL.
**Expect:** HR list/detail return 403 for both existing and absent target (policy before lookup), without B fields or target-existence signal; the self endpoint cannot select B and returns at most A's record. No response exposes B's data.

### TC-006 — Employee creation denied without an insert
**REQ:** REQ-006. **TASK:** TASK-006, TASK-007, TASK-011, TASK-014. **Level:** authorization API/DB and proposed UI. **Sources:** R, S0, U.
1. Given A's non-HR session with valid CSRF, snapshot row count and bindings; POST valid synthetic C data to the HR creation API and inspect navigation.
**Expect:** 403, unchanged count/bindings, no C row, no non-HR create form/action. Hiding a UI action is not counted as API authorization.

### TC-007 — Employee own edit denied without change
**REQ:** REQ-007 (criterion 1). **TASK:** TASK-006, TASK-009, TASK-011, TASK-015, TASK-016. **Level:** authorization API/DB. **Sources:** R, S0, U.
1. Given A's session and A's current row/version snapshot, PATCH `/api/v1/hr/employees/{A-id}` with a valid CSRF token, current ETag and a changed job title.
**Expect:** 403 and A's values/version/binding unchanged after reload, with no employee edit control on My record.

### TC-008 — Employee foreign edit denied without change
**REQ:** REQ-007 (criterion 2). **TASK:** TASK-006, TASK-009, TASK-011. **Level:** authorization API/DB. **Sources:** R, S0.
1. Given A's non-HR session and B's row/version snapshot, PATCH `/api/v1/hr/employees/{B-id}` with valid CSRF, a supplied ETag and a changed department.
**Expect:** 403 before target lookup; B's values/version/binding unchanged; response contains no B fields or existence hints.

### TC-009 — Unique, insert-only subject binding and transaction rollback
**REQ:** REQ-004, REQ-005. **TASK:** TASK-003, TASK-006, TASK-010. **Level:** repository/security integration. **Sources:** R, S0.
1. Given A/B and configured mock issuer, assign `(mockIssuer,subject-A)` to A through HR once and resolve it; attempt the same pair on B, and attempt clearing/replacing A's assignment through API and restrictive runtime DB role.
2. Force failure in an otherwise authorized create/initial-assignment transaction; reload rows and bindings; create an unbound record with an email matching `subject-A`'s email.
**Expect:** A alone resolves via its exact `(issuer,subject)`; second/replacement/clear and direct disallowed DB writes fail without altering old binding or leaving partial new row/binding; email/name similarity never confers ownership.

### TC-010 — Valid mock OIDC login and opaque session
**REQ:** REQ-004, REQ-005. **TASK:** TASK-004, TASK-005. **Level:** authentication integration. **Sources:** R, S0.
1. Given configured mock issuer/client/redirect and HR claim config supplied at runtime, begin authorization-code + PKCE flow and complete it once with correct state, correlation, nonce, signed claims, issuer/audience/expiry and nonempty `subject-A`.
**Expect:** validated session is created, callback replay cannot mint another; cookie is opaque, HttpOnly, Secure and SameSite=Lax, DB holds only a session digest, and session/API responses never expose OIDC tokens or raw subject. No issuer/client/claim literal is required in source.

### TC-011 — Invalid OIDC evidence cannot authenticate
**REQ:** REQ-004, REQ-005. **TASK:** TASK-004, TASK-005. **Level:** authentication negative matrix. **Sources:** R, S0.
1. Repeat mock callback independently with each of wrong/replayed/expired state, wrong correlation, wrong nonce, bad signature, mismatched issuer, mismatched audience, expired token, and empty/missing subject.
**Expect:** none creates an authenticated session or returns employee/HR data; reused one-time transaction is not accepted. Compare session counts for each attempt.

### TC-012 — Exact HR claim, expiry/revocation and logout
**REQ:** REQ-004, REQ-005, REQ-006. **TASK:** TASK-005, TASK-006, TASK-011, TASK-012. **Level:** authentication/authorization. **Sources:** R, S0, U.
1. Give bound A validated mock tokens with no claim, malformed claim and a different claim value in separate runs; request HR route and self route; then use the exact configured trusted claim in a separate HR run.
2. Expire/revoke the resulting sessions and POST logout with valid CSRF; retry protected routes; start API without required HR-claim configuration.
**Expect:** only exact validated match grants HR; nonmatches remain non-HR and bound A may still self-read; expired/revoked/logged-out sessions cannot access protected data (401), startup refuses missing trusted-claim config, browser shows logged-out login state.

### TC-013 — Authentication and CSRF enforced on unsafe requests
**REQ:** REQ-006, REQ-007. **TASK:** TASK-005, TASK-006, TASK-007, TASK-009. **Level:** API security. **Sources:** R, S0.
1. Snapshot records and sessions; try HR POST/PATCH and logout without a session, then HR POST/PATCH with HR session but missing/invalid CSRF or disallowed origin.
**Expect:** no-session protected requests are 401; missing/invalid CSRF on unsafe requests is 403; no inserted or updated rows and no unauthorized logout; successful profile responses specify no-store.

### TC-014 — Proposed field boundaries, uniqueness and atomic rejection
**REQ:** REQ-001, REQ-008, REQ-009, REQ-010, REQ-011. **TASK:** TASK-001, TASK-002, TASK-007, TASK-014. **Level:** contract/API/DB boundary. **Sources:** R, S0, U.
1. With HR session, separately POST synthetic six-field payloads at proposed limits: number 1/64, name 1/200, email 1/254 with valid basic syntax, phone null or 1/32, job/department 1/120, optional subject 1/255; reload valid rows.
2. Separately try empty/over-limit/malformed email, unknown key, and employee number differing only in case from A; attempt duplicate `(issuer,subject-A)` assignment during new-record creation.
**Expect:** valid boundary values persist (including null phone); invalid/unknown payloads return safe 400, normalized-number and subject conflicts safe 409, with unchanged row/binding counts for each failed creation; the form displays inline failure, not a false success. These limits are proposed, not corporate-approved.

### TC-015 — HR list boundaries, detail absence and cursor stability
**REQ:** REQ-002, REQ-005. **TASK:** TASK-008, TASK-013. **Level:** API/proposed UI boundary. **Sources:** R, S0, U.
1. Given >50 synthetic records, request default page, limit 1 and 50, then limit 0/51 and malformed cursor; traverse all valid pages and click A's detail. Query an absent UUID as HR; check empty/error views.
**Expect:** default at most 20, limits 1/50 accepted, bad limits/cursor safe 400, each seeded record appears once during stable pagination, detail shows six saved fields, absent record 404 and empty/error UI discloses no unrelated data.

### TC-016 — Conditional PATCH conflict and immutable-field rejection
**REQ:** REQ-003, REQ-007. **TASK:** TASK-002, TASK-003, TASK-009, TASK-015. **Level:** API/DB and proposed UI boundary. **Sources:** R, S0, U.
1. Given A, send HR PATCH without `If-Match`, then save one valid change and retry an older ETag; try changing `employeeNumber`, replacing/clearing an assigned subject, assigning B's already-bound subject and submitting unknown/invalid fields.
2. Reload A/B rows, versions and bindings after each rejection and inspect HR edit view conflict handling.
**Expect:** missing precondition 428; stale/immutable/conflicting changes safe 409 and invalid payload safe 400; no rejected edit changes saved values/version/bindings. UI offers no editable number or assigned subject and prompts refresh on stale edit.

### TC-017 — Unbound and client-forged identity cannot choose another profile
**REQ:** REQ-004, REQ-005. **TASK:** TASK-003, TASK-005, TASK-006, TASK-010, TASK-011, TASK-016. **Level:** self-read security/UI. **Sources:** R, S0, U.
1. Given unbound `subject-U` and A/B, GET self as U; retry as A with query/body/URL claiming B's ID, subject or HR role; try forged/unvalidated browser identity without an authenticated session.
**Expect:** U gets 404 `OWN_RECORD_NOT_LINKED` and no profile fields; A gets only A or safe input rejection, never B; forged identity cannot authenticate; proposed unbound UI reveals no employee details or arbitrary-ID lookup.

### TC-018 — Proposed UI keyboard, focus and safe states
**REQ:** REQ-001, REQ-002, REQ-003, REQ-004, REQ-005, REQ-006, REQ-007. **TASK:** TASK-012, TASK-013, TASK-014, TASK-015, TASK-016. **Level:** browser accessibility/authorization. **Sources:** R, S0, U.
1. With mock HR, signed-out, bound non-HR and unbound sessions, navigate login/logout, list/detail, create/edit and My record using keyboard alone; trigger invalid form, stale version, empty list, loading and network error states.
2. Inspect accessible names/labels for six fields and buttons, focus visibility/order, error association and focus after validation/conflict; inspect browser storage and network origins.
**Expect:** keyboard controls are operable with visible focus, labelled inputs and programmatically discoverable errors; no false success, leaked profile in error/loading state, browser OIDC token storage, cross-origin token calls, or non-HR create/edit/list/detail/ID-select affordance. Direct non-HR API requests remain 403 independently of navigation. These are proposed UI checks, not findings from an observed UI or claims of organizational compliance.

### TC-019 — Fresh-schema mock journey with two isolated employees
**REQ:** REQ-001, REQ-002, REQ-003, REQ-004, REQ-005, REQ-006, REQ-007, REQ-008, REQ-009, REQ-010, REQ-011. **TASK:** TASK-011, TASK-017. **Level:** automated browser/API/PostgreSQL end-to-end. **Sources:** R, S0, U, Story.
1. Start fresh schema, isolated app and mock issuer; login HR, create A/B through UI, refresh saved views, update all mutable categories, and bind two verified synthetic subjects.
2. Login A without HR claim, self-read and attempt foreign read, POST and PATCH of own and B's records; compare DB snapshots and repeat for B.
**Expect:** four categories persist across create/edit/reload; A/B only see their own details; denied operations preserve row counts, values and versions; no real IdP credential or personnel data is needed. This defines a test to implement, not a passing run.

### TC-020 — Workspace CI, container and migration smoke
**REQ:** REQ-001, REQ-002, REQ-008, REQ-009, REQ-010, REQ-011. **TASK:** TASK-001, TASK-002, TASK-018. **Level:** local CI/container integration. **Sources:** R, S0.
1. In disposable CI run frozen install, lint/typecheck/test/build, authorization/persistence tests, and clean- plus previous-schema migration checks; start non-root app container and separately runnable migration job with synthetic configuration.
2. Request static UI, liveness/readiness and inspect produced image/test logs for synthetic credentials/employee fields.
**Expect:** commands and smoke tests exit zero, container serves same-origin UI/health, migrations are forward-compatible and separate, runtime credential cannot perform migration DDL, and image/logs contain no credential or employee PII. Never claim these checks already ran.

### TC-021 — Parameterized nonproduction deployment protections
**REQ:** REQ-001, REQ-004, REQ-005. **TASK:** TASK-005, TASK-019. **Level:** IaC validation plus **authorized** nonproduction smoke, or documented locally reproducible placeholder test if access is unavailable. **Sources:** R, S0, S16.
1. Validate IaC with synthetic issuer/client/HR-claim/entry-point/private-network inputs; confirm required production settings have no usable hard-coded defaults and secrets are references, not inline values.
2. In an approved isolated nonproduction environment (otherwise specify repeatable local mocks), run simultaneous migration attempts, simulate DB/TLS readiness failure and recovery, and inspect health and diagnostic output for synthetic tokens, subjects, IDs and employee payloads.
**Expect:** exclusive migration lock permits one migration writer; invalid TLS/dependency readiness is not reported healthy; bounded DB-pool configuration and generic health/error/log output omit identity/PII; private DB and managed-secret references are parameterized. No production deployment or corporate topology approval is asserted.

## Acceptance-criterion coverage (12/12 designed; 0 uncovered)

| Approved criterion | Case IDs |
| --- | --- |
| REQ-001 HR create/save/read | TC-002, TC-019 |
| REQ-002 HR reads saved record | TC-002, TC-015, TC-019 |
| REQ-003 HR update persists/readback | TC-003, TC-019 |
| REQ-004 bound employee self-read | TC-004, TC-019 |
| REQ-005 employee A denied B read without disclosure | TC-005, TC-019 |
| REQ-006 employee create denied/no row | TC-006, TC-019 |
| REQ-007 criterion 1: employee own update denied/unchanged | TC-007, TC-019 |
| REQ-007 criterion 2: employee foreign update denied/unchanged | TC-008, TC-019 |
| REQ-008 identity saved/readback | TC-002, TC-003, TC-019 |
| REQ-009 contact saved/readback | TC-002, TC-003, TC-019 |
| REQ-010 job saved/readback | TC-002, TC-003, TC-019 |
| REQ-011 department saved/readback | TC-002, TC-003, TC-019 |

## Task-to-case coverage (19/19 designed; 0 uncovered)

| Design task | Case IDs |
| --- | --- |
| TASK-001 | TC-001, TC-014, TC-020 |
| TASK-002 | TC-002, TC-003, TC-014, TC-016, TC-020 |
| TASK-003 | TC-004, TC-009, TC-016, TC-017 |
| TASK-004 | TC-010, TC-011 |
| TASK-005 | TC-004, TC-010, TC-011, TC-012, TC-013, TC-017, TC-021 |
| TASK-006 | TC-004–TC-008, TC-009, TC-012, TC-013, TC-017 |
| TASK-007 | TC-002, TC-006, TC-013, TC-014 |
| TASK-008 | TC-002, TC-005, TC-015 |
| TASK-009 | TC-003, TC-007, TC-008, TC-013, TC-016 |
| TASK-010 | TC-004, TC-005, TC-009, TC-017 |
| TASK-011 | TC-005–TC-008, TC-012, TC-017, TC-019 |
| TASK-012 | TC-012, TC-018 |
| TASK-013 | TC-002, TC-015, TC-018 |
| TASK-014 | TC-002, TC-006, TC-014, TC-018 |
| TASK-015 | TC-003, TC-007, TC-016, TC-018 |
| TASK-016 | TC-004, TC-007, TC-017, TC-018 |
| TASK-017 | TC-019 |
| TASK-018 | TC-020 |
| TASK-019 | TC-021 |

**Coverage disposition:** no requirement, acceptance criterion, or design task lacks a designed case; no tests were executed. No deletion/deactivation, leave, approvals, compensation, documents or real production identity/deployment behavior is implied. Open production configuration/policy decisions remain nonblocking for test design and require owner review before rollout.
