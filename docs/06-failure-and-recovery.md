# LIFCS — Failure Handling and Recovery

## 1. Why failure handling matters

A lead-intake workflow is only useful when its operators can distinguish a recorded lead from a successfully sent notification. LIFCS therefore tracks the notification outcome separately and records a failure when the Gmail step cannot send.

## 2. Demonstrated failure

During the portfolio test, the Gmail notification step returned a bundle validation error:

```text
BundleValidationError
Invalid email address in parameter 'to'.
```

The workflow recorded the notification outcome as `FAILED` against the existing CRM record.

The test record used the fictional demonstration lead Daniel Brooks. Its lead ID was `3e4b7b98-c6ad-455b-a93f-d58851908f49`. Do not reuse personal contact details from execution screenshots in public materials.

## 3. Controlled recovery procedure

The recovery demonstration followed this sequence:

1. Inspect the failed CRM record and notification error.
2. Correct the invalid recipient address.
3. Resubmit the same lead through the workflow.
4. Confirm the duplicate-check path recognizes the previously recorded lead.
5. Confirm the existing CRM row is reused rather than creating a second row.
6. Confirm the notification status changes to `SENT`.
7. Confirm the Gmail notification is received.

### Observed result

- The same lead ID and CRM row were reused.
- The observed duplicate counter was `1`.
- The notification status changed from `FAILED` to `SENT`.
- The email was received with subject `LIFCS lead notification — Daniel Brooks`.
- In the latest controlled recovery test, the same lead ID and CRM row were reused, `duplicate_count` increased from 0 to 1, the notification status changed from `FAILED` to `SENT`, and `error_message` was cleared.

## 4. What the test proves — and what it does not

**Demonstrated**
- A Gmail recipient validation error can be recorded.
- The CRM record can show a failed notification outcome.
- A corrected resubmission reused the existing CRM row in this test.
- The notification status was updated to `SENT` after the successful send step.

**Not proven**
- Automatic retry without operator action.
- Exactly-once email delivery.
- Atomic consistency between Gmail and Google Sheets.
- Duplicate prevention under all concurrent submission conditions.
- Recovery from every provider, network, or platform failure.

## 5. Operational recovery runbook

For a real deployment, adapt and approve a runbook with the business owner:

1. **Detect:** Identify the failed notification from the workflow alert or CRM status.
2. **Triage:** Review the error category without exposing unnecessary personal data.
3. **Decide:** Determine whether resubmission is safe and whether the lead may already have been notified.
4. **Correct:** Fix the underlying issue, such as the recipient configuration.
5. **Recover:** Use an approved resubmission or replay procedure that avoids creating a second lead record.
6. **Verify:** Check both the CRM status and the actual notification outcome.
7. **Close:** Record the operator, time, action, and final result; preserve or clear historical error fields according to an agreed audit policy.

A production design should explicitly address the possibility that an email is sent successfully but the subsequent CRM status update fails. In that situation, blindly resending may create duplicate notifications.

## 6. Test-only behavior

The failure-test switch is hardened to require both exact markers:
- `source = Scene 5 Failure Test`
- `normalized_message = LIFCS_CONTROLLED_FAILURE_TEST`

A controlled post-change test confirmed that the designated failure was captured. After correcting the recipient and manually resubmitting, the same lead ID and CRM row were reused, `duplicate_count` increased from 0 to 1, the notification status became `SENT`, and the error was cleared. This switch remains test-only: remove or disable it and re-test the normal recipient mapping before any production or client use.

## 7. Related documents

- [Testing and validation](05-testing-and-validation.md)
- [Workflow implementation](04-workflow-implementation.md)
- [Limitations and roadmap](07-limitations-and-roadmap.md)
