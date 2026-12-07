# LIFCS — Workflow Implementation

## 1. Implementation overview

LIFCS is a simulated portfolio prototype built with Make.com, Webhooks, Make Data Store, Google Sheets, and Gmail. It demonstrates a focused lead-intake and owner-notification workflow rather than a complete sales CRM.

The implementation is described at the behavior level. Module names, filters, mappings, and exact duplicate-key configuration should be checked against the current Make scenario before this document is treated as a build specification.

## 2. Workflow stages

### Stage 1 — Lead intake

A lead is submitted to a Make webhook. The webhook acts as the workflow entry point and passes the incoming data to the scenario.

**Expected behavior**
- Receive a structured lead payload.
- Make the submitted fields available to subsequent validation and processing steps.
- Avoid exposing the webhook URL in public documentation.

### Stage 2 — Required-field validation

The workflow checks that the required lead information is present before creating or processing the CRM record.

**Expected behavior**
- Continue only when required information is acceptable.
- Route or stop incomplete submissions according to the scenario's validation rules.
- Avoid treating an invalid submission as a successfully processed lead.

### Stage 3 — Composite-key duplicate matching

The scenario uses Make Data Store with a composite key formed from normalized email and normalized service requested:

`normalized_email|normalized_service_requested`

The same key expression is used consistently by the Exists Record, Get Record, Add Record, success Update Record, and failure Update Record operations.

**Demonstrated behavior**
- Same normalized email + same service requested matches the existing record and reuses its lead ID and CRM row.
- Same normalized email + a different service requested is intended to identify a separate lead record.
- The duplicate policy has no rolling 30-day expiry comparison: a matching composite key remains a duplicate regardless of submission age.

This does not establish protection against every possible concurrent-submission condition.

### Stage 4 — CRM record creation and reference tracking

Google Sheets provides the lightweight CRM record. The workflow creates the record for a new lead and retains the relevant row reference so that a later notification result can be written to the correct record.

The recovery demonstration shows the same CRM row being reused after a failed notification rather than creating a second row.

### Stage 5 — Business-owner notification

Gmail sends a notification containing the lead information to the configured business owner.

A successful Gmail send operation is recorded as `SENT`. This status indicates that the send step completed; it does not prove that the email was read, that the lead was contacted, or that a sale resulted.

### Stage 6 — Failure logging

When the Gmail step fails, the workflow records a `FAILED` notification outcome and captures the error information against the relevant CRM record.

The demonstrated failure was caused by an invalid recipient address. The workflow recorded the failure rather than silently presenting the notification as successful.

### Stage 7 — Controlled recovery

After the notification recipient was corrected, the same lead was resubmitted. In the demonstrated test, the workflow reused the existing CRM row and the notification status became `SENT`.

This was a controlled resubmission. It should not be described as an automatic retry service.

## 3. Important implementation details

- The CRM row reference is important because it allows a later status update to target the existing lead record.
- Lead existence and notification outcome are separate concepts.
- In the latest controlled recovery test, the same lead ID and CRM row were reused, `duplicate_count` increased from 0 to 1, `notification_status` changed from `FAILED` to `SENT`, and `error_message` was cleared.
- The hardened failure-test switch requires both exact markers: `source = Scene 5 Failure Test` and `normalized_message = LIFCS_CONTROLLED_FAILURE_TEST`. A controlled test confirmed the failure was recorded; corrected manual resubmission then reused the same lead ID and CRM row and cleared the error after successful notification. This switch remains test-only and must be removed or disabled before real deployment.
- Do not place live webhook URLs, API keys, passwords, private email addresses, or other credentials in this repository.

## 4. Pre-deployment checklist

- [ ] Confirm required fields and validation rules with the business.
- [ ] Verify the duplicate-check configuration and matching behavior.
- [ ] Test duplicate submissions, including concurrent submissions.
- [ ] Confirm the CRM row reference is retained and updated correctly.
- [ ] Verify the notification recipient and email content.
- [ ] Test failure logging and the documented recovery procedure.
- [ ] Remove or disable the test-only failure switch.
- [ ] Confirm ownership and access for Make, Google Sheets, and Gmail.
- [ ] Agree data minimization, retention, deletion, and access rules.
- [ ] Document monitoring, escalation, and ongoing maintenance responsibilities.

## 5. Related documents

- [Solution architecture](03-solution-architecture.md)
- [Testing and validation](05-testing-and-validation.md)
- [Failure and recovery](06-failure-and-recovery.md)
