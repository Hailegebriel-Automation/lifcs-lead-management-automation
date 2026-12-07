# LIFCS — Limitations and Roadmap

## 1. Current project status

LIFCS is a simulated portfolio prototype demonstrating a focused lead-intake, CRM-recording, owner-notification, and controlled recovery workflow. It is not a live client deployment or a production service.

## 2. Known limitations

### Reliability and consistency
- Gmail sending and Google Sheets status updates are separate operations; the prototype does not provide transactional or exactly-once delivery guarantees.
- A successful Gmail send step does not prove that the recipient read or acted on the message.
- Duplicate matching uses `normalized_email|normalized_service_requested`. It has no rolling 30-day expiry comparison; matching composite keys remain duplicates regardless of submission age.
- Duplicate protection has not been proven under every concurrent-submission condition.
- The demonstrated recovery was a corrected, controlled resubmission, not a universal automatic retry mechanism.
- The latest controlled recovery test cleared `error_message` after the notification changed from `FAILED` to `SENT`; additional failure modes may still need lifecycle testing.

### Scope
The current demonstrated scope does not establish:
- Customer acknowledgement emails.
- Scheduled follow-up sequences or overdue reminders.
- AI lead scoring or lead prioritization.
- WhatsApp or SMS notifications.
- Advanced analytics dashboards.
- A complete sales pipeline or full-featured CRM.
- Production-scale throughput, uptime, or security certification.

### Operational readiness
- The failure-test switch requires both exact markers (`source = Scene 5 Failure Test` and `normalized_message = LIFCS_CONTROLLED_FAILURE_TEST`). It remains test-only and must be removed or disabled before real use.
- Monitoring ownership, escalation procedures, data retention, deletion, and ongoing maintenance need to be agreed with any adopting business.
- Privacy and data-processing requirements must be assessed for the business's jurisdiction and use case.

## 3. Prioritized roadmap

| Priority | Improvement | Why it matters | Acceptance evidence |
|---|---|---|---|
| P0 | Remove test-only failure switch and verify normal recipient mapping | Prevent test behavior from affecting real notifications | Clean test run with the approved recipient |
| P0 | Clarify notification and error-field lifecycle | Avoid contradictory or stale status information | Latest controlled recovery test shows `SENT` and cleared `error_message` |
| P0 | Define access, retention, and deletion controls | Protect business and lead information | Approved access and data-handling checklist |
| P1 | Add structured monitoring and operator alerts | Make failures visible without manual inspection | Alert generated for defined failure categories |
| P1 | Design safe retry/replay with duplicate-notification safeguards | Improve recoverability without blindly resending | Tests cover partial failure and repeat execution |
| P1 | Test concurrent submissions and duplicate matching | Validate record integrity under realistic conditions | Documented race-condition test results |
| P2 | Add customer acknowledgement, if requested by the business | Confirm receipt to the lead | Approved message template and delivery tests |
| P2 | Add follow-up tasks or reminders | Support consistent human follow-up | Due-date, ownership, and overdue tests |
| P3 | Add reporting and operational dashboard | Improve visibility into lead and notification trends | Reconciled metrics with defined data sources |

## 4. Production-readiness gate

Do not move from portfolio demonstration to real business use until the workflow has:

- A confirmed requirements and data-protection review.
- Business-owned platform accounts and least-privilege access.
- Verified validation and duplicate-check behavior.
- Tests for concurrent and partial failures.
- An approved retry/recovery policy.
- Monitoring, escalation, and named operational ownership.
- Data retention, deletion, and access procedures.
- Removal of all demo-only conditions and synthetic test data.

## 5. Change-control principle

Each roadmap item should be implemented only after confirming that it solves a real business need. Keep the current scope small, measure behavior with test evidence, and update the documentation whenever implementation changes.
