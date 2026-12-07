# LIFCS — Lead Intake & Follow-up Control System

[![Project](https://img.shields.io/badge/Project-Portfolio%20Case%20Study-0ea5e9)](https://github.com/Hailegebriel-Automation/lifcs-lead-management-automation)
[![Platform](https://img.shields.io/badge/Automation-Make.com-6d5ce8)](https://www.make.com/)
[![Status](https://img.shields.io/badge/Status-Documented%20Prototype-16a34a)](#project-context)

A workflow automation case study demonstrating structured lead intake, validation, duplicate checks, CRM record creation, business-owner notifications, and controlled recovery when a notification fails.

> **Project context:** This is a simulated portfolio project. It is not presented as a live client deployment, and no client ROI or production-scale performance has been measured.

## Project overview

Small businesses can lose time and visibility when incoming leads are handled manually across forms, spreadsheets, and email. LIFCS explores how a lightweight automation workflow can make lead handling more structured and observable.

The prototype connects:

- **Make.com** — workflow orchestration
- **Webhooks** — lead submission entry point
- **Make Data Store** — duplicate matching using normalized email + normalized service requested
- **Google Sheets** — lead records and status tracking
- **Gmail** — business-owner notifications

## Demonstration

[Watch the LIFCS workflow demo (YouTube)](https://youtu.be/NhMfbVF_8Hg)

The demonstration shows the intake flow, validation, duplicate handling, CRM tracking, a notification failure, and a controlled recovery using the existing CRM row.

## Implemented workflow

1. Receive a lead through a webhook.
2. Validate required information.
3. Check for a previously recorded lead using the composite key `normalized_email|normalized_service_requested`. Matching submissions reuse the existing lead ID and CRM row; a different service requested is treated as a separate lead. There is no rolling 30-day expiry comparison.
4. Create or reuse the relevant Google Sheets CRM record.
5. Send a notification to the business owner.
6. Record the notification outcome and log a failure when the notification step errors.
7. Support a controlled resubmission after the underlying issue is corrected.

### High-level architecture

```mermaid
flowchart TD
    A[Lead submission] --> B[Make webhook]
    B --> C[Validate required fields]
    C --> D[Duplicate check]
    D --> E[Google Sheets CRM]
    E --> F[Gmail owner notification]
    F --> G[Record notification outcome]
    F -->|Failure| H[Log failure]
    H --> I[Correct issue and resubmit]
    I --> D
```

See [the architecture diagram](diagrams/lifcs-architecture.mmd) and [solution architecture notes](docs/03-solution-architecture.md).

## Demonstrated capabilities

- Webhook-based lead intake
- Required-field validation
- Composite-key duplicate matching using normalized email + normalized service requested; matching submissions reuse the existing lead ID and CRM row, while different services create separate lead records
- Google Sheets CRM record creation and reference tracking
- Gmail business-owner notification
- Notification outcome tracking (`SENT` / `FAILED`)
- Failure logging and controlled recovery

## Failure and recovery evidence

During a controlled test, the Gmail notification step failed because its test recipient address was invalid. The CRM record showed `FAILED` with a `BundleValidationError`. After correcting the recipient and manually resubmitting, the workflow reused the same lead ID and CRM row, `duplicate_count` increased from 0 to 1, the notification status became `SENT`, and `error_message` was cleared.

This was a **controlled manual resubmission**, not proof of a universal automatic retry mechanism or exactly-once email delivery. The failure-test switch requires both exact markers (`source = Scene 5 Failure Test` and `normalized_message = LIFCS_CONTROLLED_FAILURE_TEST`) and must be removed or disabled before real use.

See [failure and recovery](docs/06-failure-and-recovery.md) and [testing and validation](docs/05-testing-and-validation.md).

## Reliability notes and limitations

This prototype demonstrates a useful workflow pattern, but it does not establish production-grade guarantees.

- Exactly-once email delivery is not guaranteed across the separate email-send and CRM-status-update operations.
- Duplicate protection has not been proven under every possible concurrent-submission condition.
- The recovery demonstration used a corrected recipient and a controlled resubmission; it is not a universal automatic retry system.
- The latest controlled recovery test reused the same lead ID and CRM row, incremented `duplicate_count` from 0 to 1, changed `notification_status` from `FAILED` to `SENT`, and cleared `error_message`.
- Duplicate matching is permanent for the composite key; there is no rolling 30-day expiry comparison.
- The failure-test switch now requires both exact markers (`source = Scene 5 Failure Test` and `normalized_message = LIFCS_CONTROLLED_FAILURE_TEST`). It remains test-only and must be removed or disabled before real use.
- The updated two-marker failure switch was exercised in a controlled test: the failure was recorded, then corrected manual resubmission reused the same lead ID and CRM row, changed status to `SENT`, and cleared the error.

Further details and planned improvements are in [limitations and roadmap](docs/07-limitations-and-roadmap.md).

## Illustrative time-saving model

An illustrative scenario assumes 40 leads per month. Before automation, manual work is estimated at 4 minutes per lead (160 minutes) plus 6 minutes of daily follow-up tracking across 20 working days (120 minutes), for 280 minutes total. After automation, the model allows 1 minute of human review per lead (40 minutes) plus 30 minutes for monthly exceptions, for 70 minutes total. The modeled difference is **210 minutes (3.5 hours) per month**, or a 75% reduction in assumed human handling time.

These are planning assumptions, not measured results, client outcomes, or guaranteed savings. The estimate excludes financial value because labor rates and automation operating costs have not been established. Actual results depend on lead volume, process design, exception rates, and staff behavior.

See [the time-savings model](docs/08-time-savings-model.md) for assumptions and calculation.

## Repository guide

| Path | Contents |
|---|---|
| `docs/01-business-problem.md` | Business context and problem definition |
| `docs/02-requirements-and-scope.md` | Requirements, scope, and exclusions |
| `docs/03-solution-architecture.md` | Components, data flow, and design |
| `docs/04-workflow-implementation.md` | Implemented workflow explanation |
| `docs/05-testing-and-validation.md` | Test scenarios and observations |
| `docs/06-failure-and-recovery.md` | Failure evidence and controlled recovery |
| `docs/07-limitations-and-roadmap.md` | Known limitations and future work |
| `docs/08-time-savings-model.md` | Illustrative time model |
| `diagrams/lifcs-architecture.mmd` | Mermaid architecture source |
| `evidence/README.md` | Evidence checklist and privacy guidance |

## Skills demonstrated

- Workflow analysis and process mapping
- No-code automation with Make.com
- Webhook-based data intake
- Data validation and duplicate-check design
- Google Sheets CRM workflow design
- Email notification handling
- Failure logging, testing, and controlled recovery
- Technical documentation and transparent reporting

## About

**Automation focus:** Practical workflow automation and business process improvement.

**Portfolio status:** Simulated project, documented as a technical case study.

**Email:** [amsalugabi@gmail.com](mailto:amsalugabi@gmail.com)  
**LinkedIn:** [Hailegebriel Amsalu](https://www.linkedin.com/in/hailegebriel-amsalu-716a78344)  
**GitHub:** [Hailegebriel-Automation](https://github.com/Hailegebriel-Automation)  
**Upwork:** [Professional profile](https://www.upwork.com/freelancers/~01394b25f86e72ec54?mp_source=share)

---

*Built as a portfolio case study. Features, test evidence, assumptions, and limitations are described explicitly so readers can distinguish demonstrated behavior from proposed future work.*
