# LIFCS — Evidence Index

This folder is intended to hold carefully selected, genuine evidence from the running portfolio prototype. Evidence should make the demonstrated behavior easy to verify without exposing personal information, account details, or secrets.

## Recommended evidence set

| Suggested filename | Evidence | What it should demonstrate |
|---|---|---|
| `01-make-scenario-overview.png` | Full Make scenario overview | Connected workflow stages at a readable zoom |
| `02-webhook-validation.png` | Intake and validation | Webhook input and required-field checks |
| `03-duplicate-crm-tracking.png` | Data Store and Google Sheets | Duplicate-check stage, CRM row, and row-reference tracking |
| `04-notification-success.png` | Successful Gmail step | Notification send and `SENT` status |
| `05-notification-failure.png` | Failed notification | `FAILED` status and validation error |
| `06-controlled-recovery.png` | Corrected resubmission | Existing CRM row reused and status updated to `SENT` |

Only add screenshots that genuinely came from the workflow. Do not fabricate execution captures or present a diagram as proof of a live run.

## Privacy and security checklist

Before adding any evidence:

- [ ] Replace or blur real names, email addresses, phone numbers, and other personal details.
- [ ] Hide webhook URLs, tokens, API keys, passwords, and connection identifiers.
- [ ] Hide private account names, unrelated inbox messages, and browser profile information.
- [ ] Use synthetic test data wherever possible.
- [ ] Check that the screenshot supports the claim made in its caption.
- [ ] Remove metadata or incidental information that should not be public.
- [ ] Confirm that the repository is intended to be public before committing the image.

## Evidence captions

Each screenshot should have a short caption stating:
1. What part of the workflow is shown.
2. What the reader should observe.
3. Whether it is a normal run, a failure test, or a recovery test.

## Current evidence status

The project walkthrough video is available at [LIFCS workflow demo](https://youtu.be/NhMfbVF_8Hg). Add screenshots to this folder only after reviewing and sanitizing them. The absence of an image in this folder should not be replaced by a claim that the corresponding test was independently audited.
