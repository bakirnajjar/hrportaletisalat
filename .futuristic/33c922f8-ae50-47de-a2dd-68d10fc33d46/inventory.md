# T001 — evidence-to-requirements inventory

**Goal and actors.** First-release Etisalat UAE HR portal for HR staff to maintain basic employee records and employees to view their own records. This is a candidate inventory, not the requirements contract.

## Evidence boundary

- **S (sole story source):** `source_type: user_story`; `source_id: user_story`; `locator: characters 0-16000`; text: “Create HR Portal for Etisalat UAE”. S establishes the portal goal and organization **only**, not any detailed behavior.
- **C1–C4 (user-confirmed assumptions recorded in `assessment.md`, not separate platform source IDs):** C1: first release covers employee profiles and HR records only; C2: HR staff manage records and employees view their own only; C3: records contain basic identity, contact, job, and department details only; C4: HR staff create, view, and update records, without deactivation or deletion.
- No attachments or approved prior outputs; organizational knowledge-library tools were not exposed. No policy or regulation has been cited.

## Atomic candidate requirements

Each candidate below inherits S **only as goal context**; its detailed behavior derives from the listed confirmation, not from the one-line story. The IDs are proposed for the eventual contract.

| Candidate | Observable behavior | Detailed basis |
| --- | --- | --- |
| REQ-001 | HR staff can create an employee record. | C1, C2, C4 |
| REQ-002 | HR staff can view employee records. | C1, C2, C4 |
| REQ-003 | HR staff can update an employee record. | C1, C2, C4 |
| REQ-004 | An employee can view their own record. | C1, C2 |
| REQ-005 | An employee cannot view another employee's record. | C2 |
| REQ-006 | An employee cannot create employee records. | C2 (view-only employee access) |
| REQ-007 | An employee cannot update employee records. | C2 (view-only employee access) |
| REQ-008 | An employee record includes basic identity details. | C3 |
| REQ-009 | An employee record includes basic contact details. | C3 |
| REQ-010 | An employee record includes basic job details. | C3 |
| REQ-011 | An employee record includes basic department details. | C3 |

**Access boundary:** HR staff have create/view/update record access; employees have read-only access to their *own* record, and no access to other employees' records. The specific HR record subset, if any, is not evidenced; do not assume an unrestricted HR hierarchy or a particular account-matching implementation. Authorization must enforce the confirmed boundary, but no authentication technology is specified.

**First-release exclusions:** leave workflows and approvals; employment documents and compensation; employee self-service edits; record deactivation and deletion. These follow C1–C4 and the assessed scope, rather than being extra claims made by S.

**Unsupported non-functional targets:** No evidence provides numeric performance or availability targets, accessibility conformance levels, retention periods, privacy-regulation obligations, localization requirements, hosting constraints, or integration mandates. Do not invent a standard or target. The role/ownership access boundary above is supported by C2; implementation specifics are not.

**Non-blocking design questions:** Which exact fields, formats, and validations represent the four detail categories? How are employee accounts provisioned and matched to their own records, and which sign-in method is used? Are there additional organizational security, accessibility, privacy, retention, localization, or integration standards? None were accessible as evidence here. No blocking scope question remains after C1–C4.
