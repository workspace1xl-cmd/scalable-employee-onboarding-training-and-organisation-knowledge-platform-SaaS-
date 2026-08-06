# 8. Training and Assessment Structure

## End-to-end learning model

`Learning Path → Module version → content chapters → knowledge checks → final quiz → pass/fail decision → completion record → path completion → certificate → refresher/reassignment`

Assignments are immutable historical facts linked to the exact module version attempted. Updating a module creates a new version and an impact decision: no reassignment, acknowledgement only, targeted refresher, or full reassessment.

## Recommended default rules

| Control | Recommended default | Organisational input required |
|---|---|---|
| Standard module pass mark | 80% | Approve exceptions by risk/module |
| High-risk pass mark | 90% for TRN-03, TRN-04, TRN-05, TRN-06, TRN-11 and TRN-26 | Compliance/Legal/IT may require 100% on critical items |
| Attempts | 3 self-service attempts | Confirm manager/learning intervention after failure |
| Retry behaviour | Immediate item-level feedback after attempt 1; 15-minute remediation before attempt 3; new question draw when a bank exists | Confirm whether regulated modules prohibit item feedback |
| Completion | Required content consumed + final quiz passed + policy acknowledgement where applicable | Confirm content-consumption threshold; recommended 90% with required chapters enforced |
| Due date | New Employee Core within 10 working days; critical modules before privileged access where feasible | HR/IT to confirm joiner provisioning dependency |
| Grace period | None for access-gating modules; 5 working days for standard annual refreshers | Approve employment/jurisdiction exceptions |
| Certificate validity | 12 months for mandatory annual paths; no expiry for stable orientation modules unless materially changed | Compliance to set statutory periods |
| Refresher cadence | Annual for TRN-03–06; annual for TRN-11; biennial for other stable core modules; event-driven after major policy change or incident | Confirm local regulatory cadence |
| Evidence retention | Employment duration + 7 years after separation as a planning default, subject to legal basis | Privacy/Legal must approve per jurisdiction |

## Assessment blueprint

- Map every scored item to one module objective, difficulty, risk level and content source.
- Use scenarios and application questions for behaviour; use recall sparingly for definitions or emergency contacts.
- Recommended final quiz: 8–12 scored items for a 20–30 minute module, drawn from a bank at least 2.5 times the delivered length.
- Require all designated **critical items** to be correct even if the overall score passes; offer targeted remediation and reattempt.
- Randomise option order and draw equivalent forms, but never sacrifice accessibility or introduce trick wording.
- Avoid collecting sensitive free text. Manual grading is reserved for role-based practice and uses published rubrics with reviewer identity and timestamp.
- Run item analysis after sufficient volume: difficulty, discrimination, distractor performance, repeated failure and possible ambiguity. A content owner reviews flagged items before changing scores.

## Attempt and intervention workflow

1. Employee opens the assigned module; the system records version and assignment context.
2. Autosave records chapter progress. Knowledge checks give formative feedback and do not affect the final score unless explicitly configured.
3. Submission locks the attempt, calculates objective-level and total results, and records the question-version evidence.
4. A pass creates module completion. A fail presents objective-specific remediation without exposing the whole question bank.
5. After the second failure, notify the employee and manager with respectful, minimal detail; offer a learning resource.
6. After the third failure, lock self-service attempts and create a Learning Admin review task. Admin may assign coaching and one controlled attempt; changes require an audit reason.
7. Completing every required module in the path issues a verifiable certificate with certificate ID, employee, organisation, path, version set, issue/expiry dates and status.

## Certificate lifecycle

- Statuses: `active`, `expiring`, `expired`, `revoked`, `superseded`.
- A certificate renders as a human-readable PDF/download view, but the database record is authoritative.
- Revocation requires permission, reason, actor and timestamp; it never deletes historical attempts.
- At 60, 30 and 7 days before expiry, n8n sends deduplicated reminders. On expiry, the dashboard marks the path overdue and invokes any approved access-control or escalation workflow.
- Material policy change creates a new module version and reassignment decision. Old certificates remain historically visible but may be superseded.

## Employee dashboard integration

The dashboard shows assigned paths ordered by urgency, percent complete, next module, due date, attempt status, objective-level remediation, certificate status and refresh date. It avoids exposing comparative rankings. Notifications link directly to the required action. Employees can download their evidence and report a content issue.

## Admin analytics

| View | Measures | Filters | Safeguard |
|---|---|---|---|
| Compliance overview | assigned, started, passed, overdue, exempt, expiring | module/path/version, department, role, cohort, date | minimum group-size suppression for sensitive comparisons |
| Assessment quality | score distribution, attempts, objective mastery, item flags | module/version/question taxonomy | restrict item text to authorised Learning Admins |
| Operational follow-up | due soon, repeated failure, intervention state | manager, cohort, severity | managers see only their reporting scope |
| Content health | completion changes after release, feedback, stale review dates | owner, module, effective date | correlation is not causal; annotate policy changes |
| Audit evidence | assignment, attempt, acknowledgement, completion, certificate events | employee, path, period | immutable history; exports are watermarked and logged |

Recommended launch metrics are completion and overdue rate, median time to completion, first-attempt pass, repeated-failure rate, objective mastery, certificate expiry risk, reminder conversion and content issue rate. Do not use quiz score as an employee performance rating without a separately approved policy and fairness review.

## Exceptions and accessibility

Admins may record approved exemptions, extensions or alternative assessments with type, reason category, approver and expiry; sensitive medical details stay outside the learning platform. Provide keyboard operation, screen-reader structure, captions/transcripts, adjustable playback, sufficient contrast and extra-time accommodations. Timed assessment is off by default unless a learning objective genuinely requires it.

## Automation events

FastAPI emits durable events such as `assignment.created`, `assignment.due_soon`, `attempt.failed`, `module.completed`, `path.completed`, `certificate.expiring` and `certificate.expired`. n8n consumes event IDs idempotently, applies tenant-specific quiet hours and routes notifications. Workflow state never becomes the system of record; delivery receipts and failures return to the platform audit trail.
