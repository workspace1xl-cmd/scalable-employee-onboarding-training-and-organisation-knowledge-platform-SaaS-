# 7. UI/UX Wireframes

Seven standalone static HTML/CSS files are supplied in [`wireframes/`](wireframes/). They use greyscale boxes and representative placeholder data, contain no backend logic and require no build step. Open any file directly in a browser.

## Screen inventory and acceptance notes

| Screen | File | Primary decisions represented |
|---|---|---|
| Employee dashboard | [01-employee-dashboard.html](wireframes/01-employee-dashboard.html) | Universal search first; due training and next action; notifications; quick Activity links; certificate status |
| Search results | [02-search-results.html](wireframes/02-search-results.html) | Answer summary with source status; exact Activity result; type/department filters; abstention/escalation affordance |
| Activity detail | [03-activity-detail.html](wireframes/03-activity-detail.html) | Owner, backup, official contact, SLA, escalation, request action, linked SOP/doc/module and review date |
| Admin dashboard | [04-admin-dashboard.html](wireframes/04-admin-dashboard.html) | Content health, compliance, unresolved ownership, publishing queue, user/role and audit entry points |
| Training module player | [05-training-module-player.html](wireframes/05-training-module-player.html) | Chapter navigation, progress, accessible transcript/resources, linked Activity/SOP and knowledge check |
| Quiz / assessment | [06-quiz-assessment.html](wireframes/06-quiz-assessment.html) | Attempt rules, question navigation, single answer example, flag/review, explicit submission state |
| Certification / progress | [07-certification-progress.html](wireframes/07-certification-progress.html) | Path/module completion, certificates and expiry/refresher status without employee ranking |

## Shared interaction specification

- Global header supplies organisation context, search, notifications, help and user menu. Organisation switching appears only for multi-membership users and must reload permissions.
- Search accepts natural language and exact Activity terms. Results disclose type, source, lifecycle/currentness, review date and access-safe citations.
- Status never relies on colour alone; labels/icons and text communicate state.
- Keyboard focus order follows visual order. Touch targets are at least 44×44 CSS pixels; mobile collapses sidebars above/below main content.
- Destructive or consequential admin actions require confirmation, reason and visible impact; the wireframes only show entry points.
- Empty, loading, permission-denied, error, stale-source and AI-abstention states are mandatory in implementation even when not all are drawn.

## End-to-end user journeys

### Employee finds an operational answer

1. Start from universal search using natural language or an Activity name.
2. Review the confirmed answer summary, current-source status and result filters.
3. Open the Activity record to verify owner, backup, official channel, SLA and escalation.
4. Open the controlled SOP/form or launch the official request channel.
5. Report unresolved or incorrect information when evidence is missing or stale.
6. Receive resolution status after the content/Activity owner corrects the source.

### Employee completes mandatory training

1. Dashboard shows assigned path, percentage, due date and the next required module.
2. Module player preserves progress and exposes transcript, resources and linked process content.
3. Knowledge checks provide immediate explanation without recording certification evidence.
4. Final assessment explains attempts, pass rules and unanswered/flagged items before submission.
5. Passing updates completion and issues a certificate only when the complete path rule is met.
6. Dashboard shows expiry, refresher and overdue actions without ranking employees by scores.

### Administrator publishes controlled content

1. Create or import a draft Activity, SOP or module with mandatory metadata.
2. Validate ownership, backup, classification, source links, effective/review dates and audience.
3. Route to the correct reviewer/approver; display validation errors before submission.
4. Approve a fixed version; publish atomically and preserve the prior approved version.
5. Trigger indexing, assignments or notifications from durable platform events.
6. Monitor content health, unresolved searches, overdue reviews and automation failures.

## Detailed implementation states

| State | Employee behaviour | Admin behaviour |
|---|---|---|
| Loading | Skeleton retains page structure and announces progress | Disable consequential action until authoritative state loads |
| Empty | Explain why no items exist and give a safe next action | Offer scoped create/import action and ownership guidance |
| Permission denied | Do not reveal restricted titles/snippets; offer approved help route | Show required role and audited access-request path |
| Stale source | Mark status and review date; avoid presenting an unconfirmed answer | Route to owner with source/version and overdue context |
| No confirmed answer | Abstain, show safe related resources and “Report unresolved” | Create owner-routed queue item with SLA/escalation |
| Validation error | Preserve entered data and focus the first problem | Explain field, rule, impact and correction; never silently discard |
| Automation failure | Show the authoritative platform state, not a false sent status | Retry safely, deduplicate, expose receipt/error and dead-letter action |

## Responsive and accessibility acceptance

- Desktop uses persistent navigation and two-column evidence layouts; tablet collapses secondary detail; mobile uses a single task-first column.
- All functionality works at 320 CSS-pixel width and 200% zoom without horizontal page scrolling.
- Keyboard users can reach, operate and visibly focus every control; modals trap and restore focus correctly.
- Headings, landmarks, form labels, errors and status announcements are semantic and screen-reader understandable.
- Video has captions and transcript; meaningful images have alternatives; decorative elements are ignored.
- Colour is never the only status signal; contrast, touch target and motion settings meet WCAG 2.2 AA expectations.
