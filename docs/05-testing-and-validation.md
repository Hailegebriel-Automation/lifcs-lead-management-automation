# LIFCS — Testing and Validation

## 1. Purpose

This document separates the behaviors demonstrated in the portfolio prototype from behaviors that still require additional testing. The project is simulated; these results are technical demonstration evidence, not production certification or client outcome data.

## 2. Test summary

| ID | Scenario | Expected observation | Evidence status |
|---|---|---|---|
| T-01 | Valid lead submission | Webhook receives the submission and workflow proceeds | Demonstrated in project walkthrough |
| T-02 | Required information missing | Validation prevents an incomplete lead from being treated as a valid processed record | Requirement documented; retain a fresh execution capture when publishing evidence |
| T-03 | Previously recorded lead | Duplicate-check logic identifies the existing record according to configured rules | Duplicate-check behavior demonstrated; full concurrency behavior not established |
| T-04 | Successful owner notification | Gmail send step succeeds and CRM notification status is `SENT` | Demonstrated |
| T-05 | Invalid notification recipient | Gmail step fails and CRM notification status is `FAILED`; error is recorded | Demonstrated |
| T-06 | Corrected resubmission | Existing CRM row is reused, status becomes `SENT`, and error is cleared | Demonstrated in the latest controlled recovery case |
| T-07 | Concurrent identical submissions | No unintended duplicate records are created | Not established; requires dedicated stress/race-condition testing |
| T-08 | Gmail succeeds but CRM status update fails | System detects and reconciles inconsistent state | Not established |
| T-09 | Data Store or Google Sheets unavailable | Failure is visible and can be safely recovered | Not established |
| T-10 | High-volume submissions | Workflow remains within platform limits and acceptable processing time | Not tested at scale |

## 3. Demonstrated failure and recovery tests

The project includes a controlled notification failure and recovery scenario, including a post-change test of the hardened two-marker failure switch:

1. A test lead for Daniel Brooks was processed.
2. Gmail rejected the configured recipient with the validation error: `Invalid email address in parameter 'to'.`
3. The failure was recorded against the CRM record with lead ID `3e4b7b98-c6ad-455b-a93f-d58851908f49`.
4. The same lead was resubmitted after the recipient was corrected.
5. The existing CRM row was reused; the observed duplicate counter was `1`.
6. The notification status changed to `SENT`.
7. The Gmail notification was received, with subject `LIFCS lead notification — Daniel Brooks`.

The latest post-change test used the exact markers `source = Scene 5 Failure Test` and `normalized_message = LIFCS_CONTROLLED_FAILURE_TEST`. The CRM record showed `notification_status = FAILED` and captured the Gmail `BundleValidationError` caused by an invalid test recipient. After correcting the recipient and manually resubmitting, the same lead ID and CRM row were reused, `duplicate_count` increased from 0 to 1, `notification_status` became `SENT`, and `error_message` was cleared. This demonstrates controlled manual recovery, not automatic retry or exactly-once delivery.

## 4. Validation criteria for future releases

Before using the workflow with real business data, test and record:

- Required-field validation for missing, blank, malformed, and unexpected values.
- Composite-key behavior for same email + same service, and separation of same email + different service.
- Duplicate behavior for submissions outside any intended time window; the current implementation has no 30-day expiry rule.
- Duplicate behavior for simultaneous submissions.
- Correct CRM row creation, row-reference retention, and subsequent updates.
- Notification success, invalid recipient, temporary provider failure, and rate-limit behavior.
- Partial failure between email sending and CRM status update.
- Recovery after Make, Data Store, or Google Sheets interruption.
- Access control, data minimization, retention, and deletion.
- Monitoring, alerting, and operational ownership.

For each test, capture the scenario version, test input (using synthetic data), expected result, actual result, timestamp, and evidence link. Do not publish personal information or secrets in screenshots.

## 5. Evidence handling

Use genuine captures from the running workflow. Recommended evidence sequence:

1. Full Make scenario overview.
2. Webhook intake and validation.
3. Data Store duplicate-check and Google Sheets CRM row.
4. Successful Gmail notification and `SENT` status.
5. Failed notification and `FAILED` status.
6. Corrected recovery showing the same lead ID and CRM row, `SENT` status, incremented duplicate count, and cleared error.
6. Corrected resubmission showing reuse of the same CRM row and the resulting `SENT` status.

Blur personal contact details, account identifiers, webhook URLs, and other sensitive information before sharing.

## 6. Test conclusion

The prototype demonstrates the core intake-to-notification path and one controlled failure/recovery scenario. It does not yet establish production reliability, concurrent duplicate safety, transactional consistency, or performance at scale. Those remain explicit validation tasks.
