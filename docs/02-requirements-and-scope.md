# Requirements and Scope

## 1. Purpose

This document defines the intended and demonstrated boundaries of LIFCS (Lead Intake & Follow-up Control System), a simulated portfolio workflow built with Make.com, Webhooks, Make Data Store, Google Sheets, and Gmail.

It separates the workflow capabilities demonstrated in the prototype from ideas that remain outside the implemented scope.

## 2. Functional requirements

| ID | Requirement | Demonstrated behavior |
|---|---|---|
| FR-01 | Receive lead submissions | Accept lead data through a webhook entry point |
| FR-02 | Validate required information | Check required fields before continuing through the workflow |
| FR-03 | Check for duplicate submissions | Use Make Data Store as part of the duplicate-check process |
| FR-04 | Maintain a lead record | Create a lead row in the Google Sheets CRM |
| FR-05 | Track the CRM record | Retain and use the CRM row reference in the workflow |
| FR-06 | Notify the business owner | Send a lead notification through Gmail |
| FR-07 | Record notification outcome | Track the notification status as `SENT` or `FAILED` |
| FR-08 | Record notification failure | Log the failure information for review |
| FR-09 | Support controlled recovery | Allow a corrected resubmission to reuse the existing CRM row in the demonstrated recovery scenario |

These statements describe the documented prototype behavior. They do not imply that every possible input, failure mode, or production operating condition has been exhaustively tested.

## 3. High-level workflow rules

1. A lead enters through the webhook.
2. Required information is validated.
3. The workflow checks for an existing lead using the composite key `normalized_email|normalized_service_requested`. Matching submissions reuse the existing lead ID and CRM row; a different service requested creates a separate lead record. There is no rolling 30-day expiry comparison.
4. The workflow creates or reuses the relevant CRM record.
5. Gmail sends the business-owner notification.
6. The notification outcome is recorded.
7. If notification sending fails, the failure is logged for review and controlled recovery.

The exact duplicate matching behavior should be understood from the actual Make Data Store configuration. This document does not assume an unverified composite key or a universal duplicate-prevention guarantee.

## 4. Status meaning

| Status / field | Meaning in this project |
|---|---|
| `SENT` | The demonstrated Gmail notification step completed successfully |
| `FAILED` | The notification step failed and the failure was recorded |
| `error_message` | Stores failure detail; in the latest controlled recovery test, the error was cleared after the notification status changed from `FAILED` to `SENT` |

A notification status describes the notification outcome. It should not be interpreted as proof that a lead was accepted by the business, contacted by a staff member, or converted into a customer.

## 5. In-scope capabilities

- Webhook-based lead intake
- Required-field validation
- Composite-key duplicate matching using normalized email + normalized service requested
- Google Sheets CRM record creation and row-reference tracking
- Gmail notification to the business owner
- Notification status tracking
- Failure logging
- Controlled resubmission and recovery in the demonstrated scenario

## 6. Out of scope / not established as implemented

The following are not presented as implemented capabilities in this portfolio version:

- Customer acknowledgement emails
- Scheduled or automated follow-up sequences
- Overdue follow-up reminders
- AI-based lead scoring
- WhatsApp or SMS messaging
- Advanced dashboards and analytics
- A complete multi-stage sales CRM or pipeline
- Universal automatic retry handling
- Exactly-once email delivery guarantees
- Proven protection against every concurrent duplicate-submission scenario

These may be considered for future development, subject to requirements and testing.

## 7. Non-functional considerations

| Area | Current position |
|---|---|
| Reliability | Failure logging and one controlled recovery path are demonstrated; production-grade delivery guarantees are not established |
| Data quality | Required-field validation and duplicate checking are included in the prototype |
| Visibility | Google Sheets provides a central record and notification status |
| Maintainability | The workflow is documented by component and behavior |
| Privacy | Public evidence must use fictional data or have personal information blurred; credentials, webhook URLs, and tokens must never be published |
| Scalability | No load or concurrency benchmark is claimed |
| Security | Production deployment would require a separate review of access, data handling, retention, and operational controls |

## 8. Acceptance evidence

The project uses scenario-based evidence rather than claiming exhaustive verification. Relevant evidence includes:

- a lead submission reaching the workflow;
- required-field validation behavior;
- a CRM record and its tracked reference;
- a duplicate-check scenario;
- a successful Gmail notification with `SENT` status;
- a failed notification with failure information recorded; and
- a corrected resubmission that reused the existing CRM row and reached `SENT`.

See [testing and validation](05-testing-and-validation.md) and [failure and recovery](06-failure-and-recovery.md).

---

**Scope statement:** LIFCS is a focused lead-intake, CRM-recording, and owner-notification prototype. It is not a full sales automation platform or a production service with guaranteed delivery semantics.
