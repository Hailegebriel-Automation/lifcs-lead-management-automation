# LIFCS — Solution Architecture

## 1. Purpose

This document describes the logical architecture of the LIFCS portfolio prototype: how a lead moves from submission through validation, duplicate checking, CRM recording, owner notification, and controlled recovery.

The design uses Make.com as the orchestration layer, a webhook as the intake boundary, Make Data Store for duplicate-check support, Google Sheets as the lightweight CRM record, and Gmail for business-owner notifications.

> **Accuracy note:** This is a logical description of the demonstrated prototype, not an exported module specification, production security design, or guarantee of transactional delivery.

## 2. Architecture at a glance

```mermaid
flowchart TD
    A[Lead submission] --> B[Make webhook]
    B --> C[Validate required fields]
    C --> D[Make Data Store duplicate check]
    D --> E[Create or reuse CRM record]
    E --> F[Google Sheets]
    E --> G[Gmail owner notification]
    G --> H[Update notification outcome]
    G -->|Notification error| I[Log failure against CRM record]
    I --> J[Correct cause and controlled resubmission]
    J --> D
```

## 3. Component responsibilities

| Component | Responsibility | Design consideration |
|---|---|---|
| Lead source | Supplies lead details to the intake endpoint | Submit only the fields needed for the workflow |
| Make webhook | Receives the incoming payload and starts the scenario | Keep endpoint details and secrets out of public documentation |
| Validation logic | Checks that required information is present and usable | Invalid or incomplete submissions should not be treated as complete leads |
| Make Data Store | Supports the configured duplicate-check process | The exact matching key and concurrency behavior must be verified against the live scenario before production claims are made |
| Google Sheets | Holds the CRM-style lead record and notification status | The row reference is retained so the workflow can update the relevant record |
| Gmail | Sends the business-owner notification | A successful send step is not proof that a recipient read or acted on the message |
| Error-handling path | Records a notification failure and supports controlled recovery | Recovery demonstrated in the project is a corrected resubmission, not a universal automatic retry |

## 4. Logical data flow

1. **Receive:** A lead submission reaches the Make webhook.
2. **Validate:** The scenario checks required information before proceeding.
3. **Check for an existing lead:** The scenario consults Make Data Store using its configured duplicate-check logic.
4. **Record or reuse:** The workflow creates the relevant Google Sheets CRM record or reuses the existing record in the demonstrated recovery path. It retains the row reference for later updates.
5. **Notify:** Gmail sends a notification to the business owner.
6. **Record outcome:** The CRM record reflects the notification outcome using `SENT` or `FAILED`.
7. **Recover when needed:** If notification delivery fails, the failure is logged. After the cause is corrected, a controlled resubmission can reuse the existing CRM row, as shown in the demo.

## 5. Data and status interpretation

The workflow distinguishes the lead record from the notification result:

- **Lead record:** The CRM entry representing the submitted lead.
- **Notification status:** `SENT` means the Gmail send step completed successfully; `FAILED` means the notification step failed and the failure was recorded.
- **Error message:** The prototype's historical error text may remain populated after a later successful recovery. A populated historical error field must therefore not be interpreted as the current notification status by itself.

The public portfolio should use fictional demonstration data. Do not publish real contact details, webhook URLs, credentials, tokens, or private scenario screenshots.

## 6. Recovery design

The demonstrated recovery path is deliberately described as controlled and operator-led:

1. Review the failure recorded against the CRM row.
2. Correct the underlying cause, such as an invalid notification recipient.
3. Resubmit the same lead through the workflow.
4. Confirm that the existing CRM row is reused in the demonstrated case.
5. Confirm that the notification status changes to `SENT` and that the notification is received.

This test demonstrates one recovery scenario. It does not prove automatic retries, exactly-once email delivery, or duplicate safety under every concurrent-submission condition.

## 7. Operational and security considerations

Before adapting the prototype for a real business:

- Use access-controlled accounts owned by the business.
- Restrict access to the webhook and any connected data stores.
- Store credentials using the platform's supported connection and secret-management features; never place them in source files.
- Minimize collected personal data and define who can view it.
- Establish retention and deletion rules for lead records and test data.
- Define alert ownership, failure review, recovery authorization, and escalation.
- Test invalid payloads, duplicate submissions, service outages, and concurrent submissions.
- Remove or disable the test-only failure switch before production use.
- Confirm applicable privacy, marketing, and data-processing obligations for the business and jurisdiction.

## 8. Design limitations

The current prototype does not establish:

- Transactional consistency across Gmail and Google Sheets.
- Exactly-once notification delivery.
- Universal automatic retry or dead-letter processing.
- Duplicate protection under all race conditions.
- Production-scale throughput, availability, or security certification.

These are design and validation areas for a future production-ready version, not capabilities to imply in a client proposal.

## 9. Related documents

- [Business problem](01-business-problem.md)
- [Requirements and scope](02-requirements-and-scope.md)
- [Workflow implementation](04-workflow-implementation.md)
- [Testing and validation](05-testing-and-validation.md)
- [Failure and recovery](06-failure-and-recovery.md)
- [Limitations and roadmap](07-limitations-and-roadmap.md)
