# Requirements analysis — Etisalat UAE HR portal

**Schema version:** 1.0  
**Stage:** `requirements_analysis`

## Goal and evidence boundary

Provide an Etisalat UAE HR portal for HR staff to maintain basic employee records and for employees to view their own records. The actors are HR staff and employees.

**Only citable source:** `source_type: user_story`; `source_id: user_story`; `locator: characters 0-16000`; excerpt: “Create HR Portal for Etisalat UAE”. This one-line story establishes **only the portal and organization context**. Every detailed behavior below derives from user-confirmed assumptions C1–C4 recorded during assessment, **not** from detailed behavior in the story. Those confirmations are not independently citable platform sources. No attachments, approved predecessor outputs, or organizational knowledge sources were available. No conflicting sources were identified.

## Confirmed assumptions and scope

- **C1 — Confirmed by the user during assessment:** The first release covers employee profiles and HR records only. Leave workflows and approvals are outside this release.
- **C2 — Confirmed by the user during assessment:** HR staff manage employee records; employees may view only their own records. Employee access is view-only, with no self-service record creation or updates.
- **C3 — Confirmed by the user during assessment:** Records contain basic identity, contact, job, and department details only. Employment documents and compensation are outside this release; individual fields and validation rules have not been specified.
- **C4 — Confirmed by the user during assessment:** HR staff may create, view, and update employee records. Record deactivation and deletion are outside this release.

In scope are HR creation, viewing, and updating of basic employee records and employee read-only access to their own records, including denial of access to others' records. No numeric performance or availability targets, accessibility level, retention period, particular privacy law, hosting, localization, integration, authentication mechanism, or HR access subdivision has been established by the available evidence. The confirmed access boundary is specified below without prescribing its implementation.

## Requirements and acceptance criteria

Every requirement has the same **context-only** source reference: `source_type: user_story`; `source_id: user_story`; `locator: characters 0-16000`. The **detailed basis** alongside each ID names the relevant user-confirmed assumptions rather than claiming that the story specifies these behaviors.

### REQ-001 — HR creation

**Statement:** The Etisalat UAE HR portal shall allow HR staff to create an employee record containing the confirmed basic detail categories.  
**Detailed basis:** C1, C2, C3, C4.

- Given an HR staff member and basic employee identity, contact, job, and department details, when the HR staff member creates a record, then the portal saves a new employee record that HR staff can subsequently view.

### REQ-002 — HR viewing

**Statement:** The Etisalat UAE HR portal shall allow HR staff to view an existing employee record.  
**Detailed basis:** C1, C2, C4.

- Given an existing employee record and an HR staff member, when the HR staff member requests that record, then the portal shows its saved basic employee details.

### REQ-003 — HR updating

**Statement:** The Etisalat UAE HR portal shall allow HR staff to update an existing employee record's basic details.  
**Detailed basis:** C1, C2, C3, C4.

- Given an existing employee record and an HR staff member, when the HR staff member changes a basic detail in that record, then the saved change appears when HR staff subsequently view the record.

### REQ-004 — Employee own-record viewing

**Statement:** The Etisalat UAE HR portal shall allow an employee to view their own employee record.  
**Detailed basis:** C1, C2.

- Given an employee associated with an existing employee record, when that employee requests their own record, then the portal shows that record's saved basic details.

### REQ-005 — Employee other-record viewing denied

**Statement:** The Etisalat UAE HR portal shall prevent an employee from viewing another employee's record.  
**Detailed basis:** C2.

- Given two different employees with separate records, when one employee requests the other employee's record, then the portal denies access and does not disclose that record's details.

### REQ-006 — Employee creation denied

**Statement:** The Etisalat UAE HR portal shall prevent employees from creating employee records.  
**Detailed basis:** C2.

- Given an employee attempting to create an employee record, when the employee submits a record creation request, then the portal denies the request and creates no record.

### REQ-007 — Employee updating denied

**Statement:** The Etisalat UAE HR portal shall prevent employees from updating employee records.  
**Detailed basis:** C2.

- Given an employee and their own existing record, when that employee submits a change to the record, then the portal denies the change and leaves the saved record unchanged.
- Given an employee and another employee's existing record, when the first employee submits a change to the other record, then the portal denies the change and leaves the saved record unchanged.

### REQ-008 — Basic identity details

**Statement:** The Etisalat UAE HR portal shall retain basic identity details in an employee record.  
**Detailed basis:** C3.

- Given basic identity details supplied by HR staff for an employee record, when HR staff save and subsequently view the record, then those identity details are present in the saved record.

### REQ-009 — Basic contact details

**Statement:** The Etisalat UAE HR portal shall retain basic contact details in an employee record.  
**Detailed basis:** C3.

- Given basic contact details supplied by HR staff for an employee record, when HR staff save and subsequently view the record, then those contact details are present in the saved record.

### REQ-010 — Basic job details

**Statement:** The Etisalat UAE HR portal shall retain basic job details in an employee record.  
**Detailed basis:** C3.

- Given basic job details supplied by HR staff for an employee record, when HR staff save and subsequently view the record, then those job details are present in the saved record.

### REQ-011 — Basic department details

**Statement:** The Etisalat UAE HR portal shall retain basic department details in an employee record.  
**Detailed basis:** C3.

- Given basic department details supplied by HR staff for an employee record, when HR staff save and subsequently view the record, then those department details are present in the saved record.

## Non-blocking open questions

1. **Which exact fields, formats, and validation rules comprise the basic identity, contact, job, and department categories?** Blocking: false. Field-level choices are deferred to design; the four categories are confirmed by the user.
2. **How should employee accounts be provisioned and matched to their own records, and which sign-in mechanism should be used?** Blocking: false. The ownership and access boundary is confirmed; its technical implementation is not specified.
3. **Are there additional organizational security, accessibility, privacy, retention, localization, or integration standards?** Blocking: false. No organizational knowledge-library tools or such standards were available as evidence; no targets or obligations are asserted here.
