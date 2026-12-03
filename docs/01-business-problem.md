# Business Problem and Context

## 1. Project purpose

LIFCS (Lead Intake & Follow-up Control System) is a simulated portfolio case study exploring how a small business can make incoming lead handling more structured through a lightweight workflow automation.

The project focuses on the operational steps between receiving a lead and notifying the person responsible for follow-up.

## 2. Business problems considered

The case study examines five recurring lead-management challenges:

1. **Manual data entry** — staff may need to copy lead details from an inquiry source into a spreadsheet or tracking system.
2. **Missed or delayed follow-up** — leads can be overlooked when follow-up depends on someone remembering to check messages or update a list.
3. **Duplicate records** — repeated submissions or manual entry can create multiple records for the same inquiry.
4. **Poor lead organization** — information spread across messages and spreadsheets can make it difficult to maintain a consistent record.
5. **Limited operational visibility** — without clear statuses, it can be difficult to tell whether a lead was recorded and whether the business-owner notification succeeded.

These are the problems the prototype is designed to explore. They are not claims about a measured client environment.

## 3. Intended business value

The intended value is to support a more consistent lead-handling process by:

- collecting lead information through a defined intake point;
- checking required information before proceeding;
- checking for an existing record before creating another one;
- keeping lead details in a central spreadsheet-based CRM;
- notifying the responsible business owner; and
- recording notification outcomes so that failures are visible.

The workflow is intended to reduce repetitive handling and improve visibility. The project has not measured real-world business impact.

## 4. Project users and stakeholders

| Stakeholder | Interest in the workflow |
|---|---|
| Prospective customer / lead | Submits inquiry information through the intake process |
| Business owner or responsible staff member | Receives a notification and follows up with the lead |
| Workflow operator | Monitors records, statuses, and exceptions |
| Automation designer | Builds, tests, documents, and maintains the workflow |

## 5. Problem-to-capability mapping

| Problem area | Capability explored in LIFCS |
|---|---|
| Manual data entry | Webhook intake and automated CRM row creation |
| Incomplete submissions | Required-information validation |
| Duplicate records | Make Data Store duplicate check |
| Disorganized lead information | Google Sheets CRM record |
| Unclear notification outcome | `SENT` / `FAILED` notification status and failure logging |
| Notification failure | Controlled recovery through corrected resubmission |

## 6. Scope boundary

LIFCS is a focused lead-intake and notification prototype. It does not claim to be a complete sales CRM or an end-to-end sales pipeline. Advanced lead scoring, messaging channels beyond the demonstrated email notification, complex dashboards, and automated follow-up campaigns are outside the demonstrated implementation.

See [requirements and scope](02-requirements-and-scope.md) for the functional boundaries.

---

**Evidence note:** This document describes the business context used to design a simulated portfolio project. It does not report findings from a live client deployment or independently verified industry statistics.
