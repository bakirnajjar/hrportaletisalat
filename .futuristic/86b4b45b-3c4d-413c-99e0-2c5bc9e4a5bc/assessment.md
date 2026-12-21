# Solution design assessment

## Evidence reviewed

- Full story: "Create HR Portal for Etisalat UAE" (`user_story`, `characters 0-8000`); no further story pages.
- Approved requirements: `stage_output`, `requirements_analysis`, `offset 0`. REQ-001 through REQ-011 define HR create/view/update, employee own-record read-only access, denial of cross-employee reads and employee writes, and persistence of basic identity, contact, job, and department details. The predecessor confirms that leave, approvals, compensation, documents, record deletion, and deactivation are outside the first release.
- Approved UI analysis: `stage_output`, `ui_analysis`, `offset 0`. `not_applicable`: no UI attachments or other inspectable UI artifacts were supplied; this does not remove the need for a user-facing interface.
- Attachment inventory: empty. Repository scaffold: `README.md` only describes the run; no existing application stack or implementation was found.
- No attached organizational knowledge-library tools or library inventory are available in this workspace. Therefore no company architecture, security, localization, or retention standard can be cited or asserted. Public Azure guidance may inform feasibility but is not an organizational policy or a stage evidence reference.

## Confirmed decisions during this assessment

1. The first release will be a TypeScript web application with an API and relational database (user-confirmed).
2. The application will use existing corporate SSO with a stable subject-to-employee association (user-confirmed).
3. The SSO protocol is OpenID Connect, with an issuer and client registration (user-confirmed); the specific provider and registration values were not supplied.
4. The employee fields are employee number and full name (identity), work email and phone (contact), job title (job), and department name (department) (user-confirmed).
5. Employee and subject-mapping persistence will use PostgreSQL (user-confirmed).
6. The deployment target is Azure Container Apps with managed PostgreSQL (user-confirmed).
7. HR will assign an employee's immutable OIDC subject on record creation or update; the subject-to-record mapping is not inferred from email or name (user-confirmed).
8. The trusted OIDC HR group or role claim grants HR access (user-confirmed). The precise claim name/value remains deployment configuration, not a presumed identity-provider fact.

## Design direction and requirement coverage

- Design an authenticated browser portal and server-side API. The API verifies OIDC authentication and HR claim, enforces role-based writes and HR reads, resolves employee self-reads through the immutable subject mapping, and rejects cross-employee reads and all employee writes. The UI exposes HR create/view/edit and employee own-record view while hiding unavailable actions; authorization remains server-enforced.
- Persist the six confirmed fields plus a unique, immutable employee number, record identifier, unique OIDC subject mapping, and ordinary operational timestamps in PostgreSQL. Design migrations and uniqueness constraints; do not add compensation, document, leave, deletion, or deactivation workflows. Specify minimal field validation and error contracts without claiming unapproved business rules.
- Include secure configuration, transport/storage protection, diagnostics without employee PII, and deployment/migration considerations. This is design direction, not an implemented architecture or an organization-approved standard.
- Preliminary task coverage: scaffold/integration and schema for REQ-001, REQ-008 through REQ-011; OIDC and authorization for REQ-001 through REQ-007; HR API and screens for REQ-001 through REQ-003; own-record API and screen for REQ-004 and REQ-005; negative-permission coverage for REQ-005 through REQ-007. Each REQ-001 through REQ-011 can receive a concrete implementation task; no coverage disposition is currently necessary. Assign stable TASK IDs and a DAG only in the subsequent approved plan/design.

## Open details to carry into design, not blocking the architecture

- Exact OIDC issuer, client registration, claim name/value, and approved employee-subject assignment procedure must be supplied by identity administration before production integration; use configurable values and test doubles in implementation, never guess production credentials or claims.
- The organization has not supplied its security, accessibility, data retention, privacy, localization, operational, or network-access standards; avoid claiming compliance. Any policy discovered later may require a reviewed design revision.
- Detailed field lengths, required/optional rules, phone format, department taxonomy, target uptime, backup/restore objectives, and precise Azure network placement were not approved. Use explicit conservative engineering choices where needed, distinguish them from business policy, and surface remaining non-blocking questions in the design.

## Phase boundary

This assessment creates no product contract, implementation task plan, or production changes. Planning begins after this file exists and requires approval before design output is written.
