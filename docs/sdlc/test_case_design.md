# Test case design — Etisalat UAE HR portal

**Contract:** `test_case_design.json` (`schema_version: 1.0`, `stage: test_case_design`). These are **designed, not executed** tests of the approved proposed solution. No implementation, observed UI, corporate policy approval or production deployment is claimed. Isolated PostgreSQL, a configurable mock OIDC issuer and synthetic `.test` profiles are the fixture; never use real personnel data or production IdP credentials. The proposed validation limits, status codes, screens and deployment behavior below are design choices pending owner review. No leave, approval, compensation, document, deactivation or deletion workflow is in scope.

## Authorized sources

The source keys below are exact source-reference tuples. A case's **Sources** list expands to precisely those JSON `source_references` objects, in the displayed order.

| Key | Source type | Source ID | Locator | Excerpt, if any |
| --- | --- | --- | --- | --- |
| R | `stage_output` | `requirements_analysis` | `offset 0` | — |
| S0 | `stage_output` | `solution_design` | `offset 0` | — |
| S16 | `stage_output` | `solution_design` | `offset 16000` | — |
| U | `stage_output` | `ui_analysis` | `offset 0` | — |
| Story | `user_story` | `user_story` | `characters 0-8000` | `Create HR Portal for Etisalat UAE` |

**Document source references:** R, S0, S16, U, Story. U says observed UI evidence is `not_applicable`; screen checks below address *proposed* solution screens. S16 is used for TASK-019 in TC-021. Story provides context in TC-019 only.

## Assumptions

1. Confirmed by the user in approved predecessors: first release permits HR create/read/update of basic employee records and employee read-only access to the employee's own record; leave, approvals, compensation, documents, deactivation and deletion are outside scope.
2. Confirmed by the user in approved solution design: six basic fields are employee number, full name, work email, phone, job title and department name; ownership uses a unique, immutable HR-assigned validated OIDC issuer/subject binding, not name or email.
3. The approved solution's exact field lengths, nullable phone, response mappings, session and ETag behavior, cursor bounds and proposed same-origin screens are testable design proposals, not approved corporate policy or an observed implementation.
4. Tests use a disposable PostgreSQL schema and mock OIDC issuer. Shared independent-case fixture: A=(EMP-101, Test A, a@example.test, +971500000101, Analyst, People) bound to subject-A; B=(EMP-202, Test B, b@example.test, +971500000202, Engineer, Technology) bound to subject-B; subject-U is unbound. All subjects and values are synthetic; no real employee details, production identity configuration, existing implementation or test execution is assumed.
5. Approved UI analysis is not_applicable for observed UI evidence. Browser checks exercise proposed screens from the solution design, not observed UI findings or organizational accessibility certification.

## Nonblocking open questions

1. **What issuer/client/redirect and exact trusted HR claim will the owner approve, and how will HR verify subjects before assignment?** Required before production identity integration; configurable mock values permit isolated test design. (`blocking: false`)
2. **Which organizational security, accessibility, privacy, retention, localization and deployment/ingress requirements apply?** Owner approval is required before rollout; no corporate standard or topology is inferred. (`blocking: false`)
3. **Are proposed field limits, optional phone, unbound-record behavior and session/operational limits acceptable?** Current checks test the approved proposed solution, not final personnel-data or production policy. (`blocking: false`)

## Test cases

### TC-001 — Six-field workspace and contract gate

**Requirements:** REQ-001, REQ-008, REQ-009, REQ-010, REQ-011. **Tasks:** TASK-001. **Sources:** R, S0.

Steps:
1. Level: build/contract. Given the pinned pnpm workspace and frozen lockfile in isolation, run frozen install, typecheck, lint, unit tests and build; inspect shared create/read/update DTO keys.
2. Parse a synthetic six-field record (EMP-101, Test A, a@example.test, +971500000101, Analyst, People); independently submit unknown compensation, documents and leave keys.

Expected results:
1. All workspace checks exit zero; contracts represent employeeNumber/fullName, workEmail/phone, jobTitle and departmentName.
2. Unknown and excluded keys are rejected rather than persisted or returned; no excluded workflow is inferred.

### TC-002 — HR creation, detail and six-field persistence

**Requirements:** REQ-001, REQ-002, REQ-008, REQ-009, REQ-010, REQ-011. **Tasks:** TASK-002, TASK-007, TASK-008, TASK-013, TASK-014. **Sources:** R, S0, U.

Steps:
1. Level: API/PostgreSQL and proposed browser UI. Given a freshly migrated isolated schema, mock HR session and valid CSRF, submit the proposed HR create form with A: EMP-101, Test A, a@example.test, +971500000101, Analyst, People; snapshot row count first.
2. Follow the Location from POST /api/v1/hr/employees, refresh the proposed HR detail view, GET that detail directly and read its PostgreSQL row independently.

Expected results:
1. POST returns 201 and Location; row count increases by exactly one; GET and refreshed detail display all six submitted values across identity, contact, job and department, matching the persisted row.
2. No subject binding is inferred from name or email. The save-and-subsequent-view observations explicitly prove REQ-001, REQ-002 and REQ-008 through REQ-011.

### TC-003 — HR conditional edit and four-category readback

**Requirements:** REQ-003, REQ-008, REQ-009, REQ-010, REQ-011. **Tasks:** TASK-002, TASK-009, TASK-015. **Sources:** R, S0, U.

Steps:
1. Level: API/PostgreSQL and proposed UI. Given saved A and mock HR with valid CSRF, GET A's current ETag; from the HR edit view PATCH with If-Match, setting fullName=Test A Revised, workEmail=a2@example.test, phone=+971500000102, jobTitle=Senior Analyst and departmentName=Operations.
2. Refresh HR detail and independently reload the PostgreSQL row, version and ETag.

Expected results:
1. PATCH succeeds with a new version/ETag; refreshed HR view, GET and database agree on all five changed values in the four basic categories.
2. Immutable employeeNumber remains EMP-101; the saved changes survive a fresh request, not merely local form state.

### TC-004 — Bound employee self-read without HR claim

**Requirements:** REQ-004, REQ-008, REQ-009, REQ-010, REQ-011. **Tasks:** TASK-003, TASK-005, TASK-006, TASK-010, TASK-016. **Sources:** R, S0, U.

Steps:
1. Level: API/browser integration. Given distinct A/B rows and HR-assigned (mockIssuer, subject-A) bound to A, establish a validated non-HR session without the configured HR claim; GET /api/v1/me/employee and refresh the proposed My record view.

Expected results:
1. Self GET returns 200 and exactly A's six saved profile fields across four categories; refreshed My record shows those values without B's fields, a subject, HR-only metadata or an ID selector.
2. Absence of the HR claim does not prevent the bound employee's read and does not expose create/edit controls.

### TC-005 — Employee A cannot read B or probe HR targets

**Requirements:** REQ-005. **Tasks:** TASK-006, TASK-008, TASK-010, TASK-011. **Sources:** R, S0.

Steps:
1. Level: authorization integration. Given separately bound A/B and A's validated non-HR session, request the HR list, GET /api/v1/hr/employees/{B-id} and GET an absent HR UUID; then attempt to select B through self-read query, body or URL.
2. Compare responses against B's six fields, identity metadata and target-existence details.

Expected results:
1. All HR list/detail requests return 403 before record lookup, equally for existing and absent UUIDs, with no B details or existence signal.
2. The self endpoint returns only A's own details or safe input rejection, never B's record.

### TC-006 — Employee creation denied without insert

**Requirements:** REQ-006. **Tasks:** TASK-006, TASK-007, TASK-011, TASK-014. **Sources:** R, S0, U.

Steps:
1. Level: authorization API/PostgreSQL and proposed UI. Given A's validated non-HR session and valid CSRF, snapshot employees and bindings; POST valid synthetic C fields to /api/v1/hr/employees, then inspect the non-HR navigation.

Expected results:
1. POST returns 403; employee count and binding count stay unchanged and no C row exists.
2. No non-HR create form/action appears; hidden navigation alone is not counted as authorization proof.

### TC-007 — Employee own edit denied without mutation

**Requirements:** REQ-007. **Tasks:** TASK-006, TASK-009, TASK-011, TASK-015, TASK-016. **Sources:** R, S0, U.

Steps:
1. Level: authorization API/PostgreSQL and proposed UI; REQ-007 criterion 1 (own update). Given A's non-HR session, valid CSRF and A's current ETag, snapshot A's saved fields, version and binding; PATCH /api/v1/hr/employees/{A-id} with a changed jobTitle.
2. Reload A's row and inspect the proposed My record UI for edit controls.

Expected results:
1. PATCH returns 403; A's fields, version and binding equal their pre-request snapshot after reload.
2. My record offers no edit control; UI absence does not replace API denial.

### TC-008 — Employee foreign edit denied without mutation

**Requirements:** REQ-007. **Tasks:** TASK-006, TASK-009, TASK-011. **Sources:** R, S0.

Steps:
1. Level: authorization API/PostgreSQL; REQ-007 criterion 2 (foreign update). Given A's non-HR session, valid CSRF and B's supplied ETag, snapshot B's fields, version and binding; PATCH /api/v1/hr/employees/{B-id} with a changed departmentName.
2. Reload B and compare the response with B's fields and target-existence information.

Expected results:
1. PATCH returns 403 before target lookup; B's fields, version and binding remain identical to the snapshot.
2. The response contains no B profile field or existence hint.

### TC-009 — Unique insert-only binding and transaction rollback

**Requirements:** REQ-004, REQ-005. **Tasks:** TASK-003, TASK-006, TASK-010. **Sources:** R, S0.

Steps:
1. Level: repository/security integration. Given A/B seeded unbound in an isolated schema (case-specific fixture override) and a mock issuer, assign (mockIssuer, subject-A) to A through HR and resolve self-read; try assigning the same pair to B, replacing/clearing A's binding through API and modifying it via restrictive runtime DB role.
2. Force rollback of authorized create plus optional subject assignment, then reload rows/bindings; create an unbound profile with email matching subject-A's mock email.

Expected results:
1. Only A resolves from its exact issuer/subject pair; duplicate, replacement, clearing and direct disallowed writes fail without changing A's original binding.
2. Failed transaction leaves no partial row or binding; matching email or name never confers ownership.

### TC-010 — Valid mock OIDC login and opaque session

**Requirements:** REQ-004, REQ-005. **Tasks:** TASK-004, TASK-005. **Sources:** R, S0.

Steps:
1. Level: authentication integration. Given runtime-configured mock issuer, client, redirect and HR claim, complete authorization-code plus PKCE with correct one-time state/correlation/nonce, signature, issuer, audience, expiry and nonempty subject-A; replay the callback.
2. Inspect session storage, response headers and cookies without writing real credentials or token contents to logs.

Expected results:
1. One validated session is created; replay cannot mint another. Cookie is opaque, HttpOnly, Secure and SameSite=Lax; PostgreSQL stores only the session digest.
2. Session and API responses disclose neither OIDC tokens nor raw subject; no production provider value is hard-coded.

### TC-011 — Invalid OIDC evidence cannot authenticate

**Requirements:** REQ-004, REQ-005. **Tasks:** TASK-004, TASK-005. **Sources:** R, S0.

Steps:
1. Level: authentication negative matrix. Starting from separate clean mock login transactions, independently use wrong/replayed/expired state, wrong correlation, wrong nonce, bad signature, wrong issuer, wrong audience, expired token and empty or absent subject; compare session counts before/after each.
2. Try protected self and HR requests following each failed callback.

Expected results:
1. No invalid or replayed callback creates a session; the one-time transaction cannot be reused.
2. Each subsequent protected request lacks authenticated access (401), and no employee or HR data appears.

### TC-012 — Exact HR claim, revocation and logout

**Requirements:** REQ-004, REQ-005, REQ-006. **Tasks:** TASK-005, TASK-006, TASK-011, TASK-012. **Sources:** R, S0, U.

Steps:
1. Level: authentication/authorization and proposed browser UI. With bound A, separately validate mock tokens having absent, malformed or nonmatching HR claims; request HR and self endpoints, then test an exact configured trusted claim from validated OIDC claims.
2. Expire or revoke sessions, POST /auth/logout with valid CSRF and retry protected routes; separately start API without required trusted HR-claim configuration.

Expected results:
1. Only the exact configured trusted claim grants HR; other validated sessions get 403 on HR routes but bound A can still get 200 for self-read.
2. Expired/revoked/logged-out sessions receive 401 on protected routes; startup refuses missing HR-claim configuration and proposed UI returns to signed-out login state.

### TC-013 — Authentication and CSRF on unsafe requests

**Requirements:** REQ-006, REQ-007. **Tasks:** TASK-005, TASK-006, TASK-007, TASK-009. **Sources:** R, S0.

Steps:
1. Level: API security. Snapshot employees, versions and sessions; attempt HR POST/PATCH and logout without a session, then repeat HR POST/PATCH and logout with a valid HR session but absent/invalid CSRF or disallowed origin.
2. Read profiles through valid sessions and inspect caching headers.

Expected results:
1. Protected requests without session return 401; unsafe requests with invalid/missing CSRF or disallowed origin return 403.
2. No denied request inserts or updates a row, changes a version or logs out a session; successful profile responses set no-store.

### TC-014 — Proposed field boundaries and atomic rejection

**Requirements:** REQ-001, REQ-008, REQ-009, REQ-010, REQ-011. **Tasks:** TASK-001, TASK-002, TASK-007, TASK-014. **Sources:** R, S0, U.

Steps:
1. Level: contract/API/PostgreSQL and proposed form boundary. Given HR with valid CSRF, separately create and reload synthetic records at proposed lengths: number 1/64, name 1/200, syntactically valid email 1/254 where valid syntax permits, phone null or 1/32, job/department 1/120, optional subject 1/255.
2. Separately try empty/over-limit required values, malformed email, unknown field, number differing only in case from EMP-101 and duplicate (mockIssuer, subject-A) in new-record creation; snapshot rows and bindings before each invalid request.

Expected results:
1. Valid feasible boundary payloads persist including null phone; invalid/unknown input receives safe 400, normalized-number or subject conflict safe 409, with no partial employee or binding for any failed POST.
2. The proposed form shows inline failure rather than a false success. Numerical limits and nullable phone are design proposals, not corporate policy.

### TC-015 — HR list bounds, absent detail and cursor stability

**Requirements:** REQ-002, REQ-005. **Tasks:** TASK-008, TASK-013. **Sources:** R, S0, U.

Steps:
1. Level: API/proposed UI boundary. Seed more than 50 distinct synthetic records; as HR query default page, limits 1 and 50, invalid limits 0 and 51 and malformed cursor; traverse pages without intervening writes, then open A's detail and an absent UUID.
2. Check proposed empty, loading and error list/detail states for disclosure of unrelated records.

Expected results:
1. Default page has at most 20; limits 1 and 50 work; invalid limit/cursor receives safe 400; every seeded record appears exactly once during stable traversal.
2. Existing detail shows six saved fields, absent HR detail returns 404 and proposed empty/error screens reveal no unrelated profile.

### TC-016 — Conditional PATCH conflict and immutable-field rejection

**Requirements:** REQ-003, REQ-007. **Tasks:** TASK-002, TASK-003, TASK-009, TASK-015. **Sources:** R, S0, U.

Steps:
1. Level: API/PostgreSQL and proposed HR edit UI. Given A/B and HR with valid CSRF, PATCH A without If-Match; save one valid edit then retry its older ETag; separately attempt changing employeeNumber, replacing/clearing an assigned subject, assigning B's already-bound subject and submitting unknown/invalid fields.
2. After each rejection reload A/B fields, versions and bindings; inspect proposed HR edit conflict UI.

Expected results:
1. Missing precondition returns 428; stale ETag and assigned-subject replacement/conflict return safe 409; employeeNumber (not PATCH-allowed) and unknown/invalid fields return safe 400. Each rejected request preserves the latest saved values, versions and bindings.
2. HR form offers no employee-number or assigned-subject edit and prompts refresh on stale edit.

### TC-017 — Unbound and client-forged identity cannot choose profile

**Requirements:** REQ-004, REQ-005. **Tasks:** TASK-003, TASK-005, TASK-006, TASK-010, TASK-011, TASK-016. **Sources:** R, S0, U.

Steps:
1. Level: self-read security and proposed UI. Given unbound subject-U, separately bound A/B and validated mock sessions, GET /api/v1/me/employee as U; as A retry self GET with query/body/URL claiming B's ID, subject or HR role.
2. Try forged browser identity without a validated session; inspect proposed unbound My record UI.

Expected results:
1. U receives 404 with OWN_RECORD_NOT_LINKED and no profile fields; A receives only A's record or safe input rejection, never B's details.
2. Forged client identity cannot authenticate; unbound UI contains no employee fields or arbitrary-ID lookup.

### TC-018 — Proposed UI keyboard, focus and safe states

**Requirements:** REQ-001, REQ-002, REQ-003, REQ-004, REQ-005, REQ-006, REQ-007. **Tasks:** TASK-012, TASK-013, TASK-014, TASK-015, TASK-016. **Sources:** R, S0, U.

Steps:
1. Level: browser accessibility/authorization of proposed UI. Using mock HR, signed-out, bound non-HR and unbound sessions, navigate login/logout, list/detail, create/edit and My record by keyboard alone; trigger invalid form, stale edit, empty list, loading and network-error states.
2. Inspect six field labels, control names, visible focus/order, error associations and focus after validation/conflict; inspect browser token storage and request origins; directly call HR API as non-HR.

Expected results:
1. Proposed controls are keyboard-operable with visible focus, labelled inputs and programmatically discoverable errors; failures show no false success or leaked profile, and no browser OIDC token storage or cross-origin token call occurs.
2. Non-HR views omit HR create/edit/list/detail and arbitrary-ID controls; direct HR API requests still return 403. These are proposed checks, not observed UI findings or certification against an unspecified standard.

### TC-019 — Fresh-schema mock journey with two isolated employees

**Requirements:** REQ-001, REQ-002, REQ-003, REQ-004, REQ-005, REQ-006, REQ-007, REQ-008, REQ-009, REQ-010, REQ-011. **Tasks:** TASK-011, TASK-017. **Sources:** R, S0, U, Story.

Steps:
1. Level: automated browser/API/PostgreSQL end-to-end design, not an executed test. In a fresh isolated schema with mock issuer, log in as HR; create A (EMP-101, Test A, a@example.test, +971500000101, Analyst, People) and B (EMP-202, Test B, b@example.test, +971500000202, Engineer, Technology), refresh saved views, edit each mutable category and bind distinct verified synthetic subjects.
2. Log in as bound non-HR A without HR claim: self-read, attempt B detail/list read, POST new C and PATCH own A and foreign B using valid CSRF and supplied ETags; compare database counts, values, versions and bindings before/after denials; repeat self/foreign isolation for B.

Expected results:
1. HR save, subsequent detail and edit reload show all four categories persisted for A/B; each bound non-HR subject sees only its own six fields.
2. Non-HR attempts to read HR list/detail and employee writes to own/foreign targets return 403 with no foreign disclosure; denied POST/PATCH leave row counts, saved values, versions and bindings unchanged. No production credentials or real employee data are required.

### TC-020 — Workspace CI, container and migration smoke

**Requirements:** REQ-001, REQ-002, REQ-008, REQ-009, REQ-010, REQ-011. **Tasks:** TASK-001, TASK-002, TASK-018. **Sources:** R, S0.

Steps:
1. Level: disposable local CI/container integration. With synthetic configuration run frozen install, lint, typecheck, tests, build, authorization/persistence suites and clean- plus previous-schema migration checks; start non-root app container and separately runnable migration job.
2. Request static same-origin UI, liveness/readiness and inspect generated image and test logs for synthetic credentials or employee fields.

Expected results:
1. CI commands and smoke checks exit zero; non-root container serves UI and health; migrations are forward-compatible and independently runnable, while runtime DB credentials cannot execute migration DDL.
2. Image and logs contain no credentials or employee PII. This specifies future checks, not checks already run.

### TC-021 — Parameterized nonproduction deployment protections

**Requirements:** REQ-001, REQ-004, REQ-005. **Tasks:** TASK-005, TASK-019. **Sources:** R, S0, S16.

Steps:
1. Level: IaC validation and authorized isolated nonproduction smoke, or a documented locally reproducible mock test if access is unavailable. Validate with synthetic issuer/client/HR-claim/entry-point/private-network inputs; check production settings have no usable hard-coded defaults and secrets use references rather than inline values.
2. In an owner-authorized nonproduction environment only (otherwise use local mocks), run concurrent migration attempts, simulate DB/TLS readiness failure/recovery and inspect bounded pool settings, health and diagnostics for synthetic tokens, subjects, IDs and employee payloads.

Expected results:
1. Only one migration writer holds the exclusive lock; failed TLS/dependency readiness is not healthy; generic health/error/log outputs omit identity, tokens, subjects, record IDs and employee PII.
2. Private DB and managed-secret references are parameterized, with unknown production values required as inputs. Neither production rollout nor corporate topology approval is asserted.

## Acceptance criterion coverage — 12/12 designed, 0 uncovered

| Approved criterion | Designed cases |
| --- | --- |
| REQ-001 — HR creates, saves and subsequently views a record | TC-002, TC-019 |
| REQ-002 — HR views saved details | TC-002, TC-015, TC-019 |
| REQ-003 — HR update persists after a new read | TC-003, TC-019 |
| REQ-004 — bound employee views own saved details | TC-004, TC-019 |
| REQ-005 — employee A denied B's details | TC-005, TC-019 |
| REQ-006 — employee creation denied; no row | TC-006, TC-019 |
| REQ-007 criterion 1 — employee's own update denied and unchanged | TC-007, TC-019 |
| REQ-007 criterion 2 — employee's foreign update denied and unchanged | TC-008, TC-019 |
| REQ-008 — saved identity readback | TC-002, TC-003, TC-019 |
| REQ-009 — saved contact readback | TC-002, TC-003, TC-019 |
| REQ-010 — saved job readback | TC-002, TC-003, TC-019 |
| REQ-011 — saved department readback | TC-002, TC-003, TC-019 |

## Implementation task coverage — 19/19 designed, 0 uncovered

| Approved task | Designed cases |
| --- | --- |
| TASK-001 | TC-001, TC-014, TC-020 |
| TASK-002 | TC-002, TC-003, TC-014, TC-016, TC-020 |
| TASK-003 | TC-004, TC-009, TC-016, TC-017 |
| TASK-004 | TC-010, TC-011 |
| TASK-005 | TC-004, TC-010, TC-011, TC-012, TC-013, TC-017, TC-021 |
| TASK-006 | TC-004, TC-005, TC-006, TC-007, TC-008, TC-009, TC-012, TC-013, TC-017 |
| TASK-007 | TC-002, TC-006, TC-013, TC-014 |
| TASK-008 | TC-002, TC-005, TC-015 |
| TASK-009 | TC-003, TC-007, TC-008, TC-013, TC-016 |
| TASK-010 | TC-004, TC-005, TC-009, TC-017 |
| TASK-011 | TC-005, TC-006, TC-007, TC-008, TC-012, TC-017, TC-019 |
| TASK-012 | TC-012, TC-018 |
| TASK-013 | TC-002, TC-015, TC-018 |
| TASK-014 | TC-002, TC-006, TC-014, TC-018 |
| TASK-015 | TC-003, TC-007, TC-016, TC-018 |
| TASK-016 | TC-004, TC-007, TC-017, TC-018 |
| TASK-017 | TC-019 |
| TASK-018 | TC-020 |
| TASK-019 | TC-021 |

**Coverage disposition:** All 11 approved requirements, including both independently verified REQ-007 acceptance criteria, and all 19 approved solution tasks have designed cases. The solution contains no uncovered-requirement dispositions. No test has been executed. Open production configuration and corporate-policy questions remain nonblocking for mock-based test design but require owner review before rollout.
