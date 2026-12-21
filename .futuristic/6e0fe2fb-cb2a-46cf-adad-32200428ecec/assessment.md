# Test case design assessment

## Evidence and scope

- Story: `user_story`, `characters 0-8000`: "Create HR Portal for Etisalat UAE." The story alone does not define behavior.
- Approved requirements: `stage_output:requirements_analysis`, `offset 0`: REQ-001 through REQ-011, including 12 acceptance criteria (REQ-007 has two).
- Approved solution: `stage_output:solution_design`, `offset 0` and `offset 16000`: TASK-001 through TASK-019, architecture, proposed constraints and `coverage_dispositions: []`.
- Approved UI analysis: `stage_output:ui_analysis`, `offset 0`: `not_applicable` because no inspectable UI evidence was supplied. Proposed screens in the solution are design decisions, not observed UI.
- Attachment inventory: empty. No organizational knowledge-library retrieval tool is available in this run; no policy is inferred.

The confirmed first release covers HR create/read/update of six employee fields (employee number, full name, work email, phone, job title and department name), and employee read-only access to a uniquely bound own record. Leave, approvals, compensation, documents, deactivation and deletion are out of scope. The solution proposes OIDC, server sessions, PostgreSQL, strict authorization, a same-origin UI and parameterized deployment; production identity and infrastructure values remain unknown and must be mocked or left as configuration-dependent in tests.

## Requirement acceptance criteria to prove

| Requirement | Approved criterion / observable test target |
| --- | --- |
| REQ-001 | Authorized HR creates a record with identity, contact, job and department details; it persists and is subsequently readable by HR. |
| REQ-002 | Authorized HR reads an existing record with its saved basic details. |
| REQ-003 | Authorized HR changes a basic detail; the changed saved value appears on subsequent HR read. |
| REQ-004 | A bound employee reads their own saved basic details. |
| REQ-005 | Employee A requesting employee B's record is denied without disclosure of B's details. |
| REQ-006 | Employee record-creation attempt is denied and inserts no row. |
| REQ-007, criterion 1 | Employee update of own record is denied and saved value remains unchanged. |
| REQ-007, criterion 2 | Employee update of another record is denied and saved value remains unchanged. |
| REQ-008 | Saved identity details supplied by HR are present after reload. |
| REQ-009 | Saved contact details supplied by HR are present after reload. |
| REQ-010 | Saved job details supplied by HR are present after reload. |
| REQ-011 | Saved department details supplied by HR are present after reload. |

There is no approved uncovered-requirement disposition. Every REQ and both REQ-007 criteria therefore require at least one traced case. A single precise create/read/update journey may cover several category criteria, supplemented by targeted negative and boundary cases.

## Design task behaviors to exercise

| Task | Approved testable behavior |
| --- | --- |
| TASK-001 | Frozen installation, typecheck/lint/build and shared six-field DTOs without excluded categories. |
| TASK-002 | Clean migration, four-category persistence/update, normalized-number uniqueness, immutable number, version checks and no deletion/deactivation. |
| TASK-003 | Unique insert-only issuer/subject binding; only assigned subject resolves; failed/reassignment transactions do not alter bindings. |
| TASK-004 | Mock OIDC valid login; invalid state/correlation/nonce/signature/issuer/audience/expiry/subject cannot authenticate; no hard-coded provider configuration. |
| TASK-005 | Exact trusted HR claim; missing/malformed claim stays non-HR; expired/revoked session and missing CSRF rejected; cookie/token confidentiality. |
| TASK-006 | HR policy before lookup; bound non-HR self-read; unbound or client-supplied identity cannot redirect ownership. |
| TASK-007 | HR POST returns 201/Location and persisted values; invalid/duplicate input is atomic; employee POST is 403. |
| TASK-008 | Bounded stable HR list/detail, saved category fields, 404 absent record and 403 non-HR regardless of target existence. |
| TASK-009 | Conditional HR PATCH persists mutable categories; stale/missing version, immutable fields, conflict and invalid payload leave data intact; employee PATCH is 403. |
| TASK-010 | Self-only read resolves binding, excludes subject/HR metadata; altered selectors cannot expose another record; unbound gets OWN_RECORD_NOT_LINKED. |
| TASK-011 | Two-employee authorization and mutation denials preserve database snapshots; forged identity, nonmatching claim and unbound requests never disclose records. |
| TASK-012 | Mock-session login/logout and role-sensitive same-origin navigation; no browser token storage, safe accessible error/loading states; server enforces denial. |
| TASK-013 | HR paginated list/detail renders six fields and safe empty/error states; non-HR has no navigation or API access. |
| TASK-014 | HR create form retains fields after refresh; optional subject is not inferred from email/name; failure does not show false success; employee cannot create. |
| TASK-015 | HR edit form persists mutable fields, handles stale conflict, and cannot edit number/assigned subject; employee sees no edit affordance. |
| TASK-016 | Bound employee sees only own six fields; unbound sees no profile, no create/edit/ID selector; API still enforces denial. |
| TASK-017 | Isolated fresh-schema mock-OIDC browser/API/DB journey proves category persistence and cross-record isolation without real credentials/PII. |
| TASK-018 | Container/CI smoke, migration and build checks; no sample PII or credentials in image/logs. |
| TASK-019 | Parameterized nonproduction/local IaC and migration-lock/TLS/readiness/secret/redaction checks; no claim of production rollout. |

## Test-design approach and uncertainty

Design stable `TC-NNN` cases with approved `REQ-NNN` and `TASK-NNN` links, concrete preconditions, synthetic data, numbered steps, expected HTTP/UI/database observations and proposed test level. Pair successful category persistence with two distinct REQ-007 denials; add malformed/unauthenticated/unbound requests, subject/claim forgery, uniqueness/concurrency and proposed input/pagination bounds. Include keyboard, focus and accessible error-state checks for proposed UI flows without claiming an observed UI or an unspecified corporate standard. The contract schema permits only ID, title, requirement/task links, steps, expected results and source references per test case; preconditions, data and level must be clearly embedded in the case's steps/title and mirrored in Markdown, not added as extra JSON properties. A Markdown coverage matrix will identify every requirement/criterion and any justified gaps.

Proposed field bounds (number 1-64, name 1-200, email 1-254, phone null or 1-32, job/department 1-120, subject 1-255), list limit 1-50/default 20 and response status codes are solution-design choices rather than confirmed corporate policies; tests should label these as proposed behavior, not assume external approval. Production OIDC values, corporate accessibility/security rules and deployment access remain future approvals, but mockable interfaces and specified behavior suffice to design checkable cases now. No blocking question is identified and no question is downgraded to bypass the contract gate. Assessment only: product outputs, task planning and execution have not begun.
