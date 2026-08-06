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
