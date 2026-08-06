# 9. Phase 1 Single-Organisation MVP — Task-Level Implementation Roadmap

## MVP boundary

Phase 1 delivers authenticated employee/admin experiences, structured Responsibility Matrix and SOP metadata, controlled publishing, keyword/filter search, versioned training, quizzes, completion/certificates, assignment reminders, baseline analytics, audit and production operations. It deliberately excludes generative answers, pgvector retrieval, advanced question randomisation, subscription billing and self-service multi-org onboarding; the schema and controls already support later phases.

Recommended duration is 10–12 weeks after the 15 Aug 2026 Phase 0 gate, contingent on content and identity readiness. Work can overlap where dependencies allow; sequence is expressed as work packages rather than fabricated staffing.

## Work packages

| WP / indicative time | Task-level scope | Exit evidence | Dependencies |
|---|---|---|---|
| WP0 Mobilise (2–3 days) | Confirm decision log; nominate product/content/security/operations owners; define acceptance and release governance; inventory source policies/SOPs/users; agree pilot cohort; estimate team and cost placeholders | Signed MVP scope, owner list, source inventory, risk register, delivery board | Phase 0 gate |
| WP1 Engineering foundation (week 1) | Repositories/workspaces; dev/staging/prod design; CI checks; configuration/secrets pattern; FastAPI/Next.js baseline; migration workflow; trace IDs; decision records; dependency policy | Repeatable dev setup, gated build/test, environment runbook | WP0; hosting/procurement decisions |
| WP2 Identity and tenancy (weeks 1–2) | Integrate chosen SSO; model organisations/memberships/departments/roles; server tenant resolution; RBAC/relationship rules; admin MFA policy; session expiry; synthetic seed; RLS and cross-tenant negative tests | User can authenticate into authorised org only; permission matrix passes; no client service key | Identity provider; WP1 |
| WP3 Core data and audit (weeks 2–3) | PostgreSQL schemas with `org_id`; composite references; version/status model; audit events; transactional outbox; private storage; signed access; retention metadata; backup/restore design | Migrations reviewed; CRUD/service tests; audit coverage; restore test plan | WP1–2 |
| WP4 Responsibility Matrix (weeks 3–4) | Activity API/admin UI; exact fields and structured SLA; primary/backup/escalation validation; draft/publish/retire; review dates; CSV import with dry run/errors; employee Activity page | 20+ validated first-org Activities published; history and links work; placeholders blocked | Approved owners/SLAs; WP3 |
| WP5 SOP/document catalogue (weeks 3–5) | Metadata and version upload; classification/audience; Activity links; virus scan/quarantine; approval/effective/supersede; access-safe downloads; link validation | First 10 SOPs/catalogue entries accessible to correct users; lifecycle audited | Approved content; storage; WP3–4 |
| WP6 Search v1 (weeks 4–5) | Keyword/index search across Activities, SOP metadata and modules; aliases; filters; ranking of exact Activity; current/accessible-only enforcement; query feedback; no-results route | Curated search set meets agreed exact/keyword relevance; inaccessible data absent | WP4–5; search vocabulary |
| WP7 Learning authoring/model (weeks 4–6) | Module versions/chapters/resources; Learning Paths; objective/question metadata; accessible content format; draft/review/publish; assignment cohorts; policy acknowledgement | New Employee Core sample path publishes with version history and accessibility review | Curriculum and source content; WP3 |
| WP8 Learner and assessment flow (weeks 5–7) | Dashboard assignments; module player/progress autosave; final quiz; pass marks/critical items/attempt rules; immutable attempts/completions; remediation; admin exception reason | Golden-path and failure-path tests; correct completion state; no score overwrite | WP7; assessment rules |
| WP9 Certificates and reminders (weeks 7–8) | Path completion; certificate ID/status/download; expiry; outbox events; n8n due/overdue/expiry workflows; dedupe/quiet hours/retry/dead letter; delivery status | Certificate lifecycle tested; duplicate events send once; failed workflow observable | WP3, WP8; notification provider |
| WP10 Admin and analytics (weeks 7–9) | Content/Activity health; assignment/compliance views; due/overdue/interventions; scoped manager view; user/role administration; audited exports; small-group suppression | Metrics reconcile to source records; scope tests; representative admin tasks pass | WP4, WP8–9 |
| WP11 Security, privacy and quality hardening (continuous; gate weeks 8–10) | Threat model; OWASP checks; RLS/object storage/IDOR tests; rate limits; admin action controls; log redaction; accessibility; performance; browser/responsive; data retention/deletion proof; dependency review | No open critical/high findings; WCAG 2.2 AA review; performance/error budgets accepted | All capabilities |
| WP12 Content migration and UAT (weeks 8–10) | Clean users/departments/roles; validate Activities/owners/backups; publish priority SOPs/modules; map paths/cohorts; content QA; train admins; scripted employee/manager/admin UAT | Reconciled import, approvals recorded, UAT sign-off with controlled exceptions | Organisational content/people; feature complete |
| WP13 Pilot (weeks 10–11) | Limited cohort; support channel; observe search/task success, completion, notifications and content gaps; daily triage; fix launch blockers; rollback rehearsal | Pilot exit metrics met; critical gaps closed; go/no-go evidence | UAT; support readiness |
| WP14 Production launch and stabilisation (weeks 11–12) | Phased assignment; production monitoring; incident/on-call ownership; backup confirmation; office hours; adoption communication; 1/7/14-day checks; backlog Phase 2 candidates | Stable service, operational handover, metrics baseline, post-launch review | Pilot approval |

## Detailed acceptance criteria by capability

### Responsibility and knowledge

- Employees can find an Activity by exact name, alias, department or plain keywords and see official request action, live owner/backup, SLA, escalation and current sources.
- Publishing rejects placeholders, inactive people, missing backup/escalation, cross-org links and invalid review dates.
- Superseded content does not appear as current; historical versions remain auditable.
- No-results feedback captures the query, optional context and resolution owner without collecting unnecessary sensitive content.

### Learning

- Assignment ties to exact module/path versions and survives later edits.
- Progress resumes across sessions; required chapters and assessment rules are enforced server-side.
- Attempts are immutable; authorised correction creates a new auditable adjustment, never overwrites history.
- Certificates issue only after path completion and show issue, expiry, status and verification ID.
- Employee, manager and admin views reconcile to the same underlying assignment/completion records.

### Tenant/security/operations

- Automated tests attempt cross-org ID access for every tenant-owned endpoint/table/storage path, even with only one production organisation.
- Employees cannot elevate role, infer restricted metadata or download inaccessible files by URL manipulation.
- Restore, notification failure, unavailable dependency and rollback procedures are rehearsed.
- Critical events and admin changes carry actor, organisation, timestamp, target, action, result, reason where required and trace ID.

## Test strategy

Unit tests cover domain rules; migration/schema tests cover constraints and RLS; contract tests cover Next.js–FastAPI and outbox–n8n payloads; integration tests cover SSO, storage and notification boundaries; end-to-end tests cover all seven wireframe journeys; accessibility testing combines automated checks and keyboard/screen-reader review; performance tests use representative concurrent search/dashboard/quiz traffic; security includes abuse cases and independent review proportionate to risk.

## Content/readiness checklist owned by the organisation

- Approve departments, roles, employees, reporting lines and SSO identifiers.
- Replace every `[ORG INPUT]` matrix field; approve SLAs, support calendars and escalation contacts.
- Supply current versions of priority policies/SOPs with owner, approver, classification and review dates.
- Author at least the launch subset of New Employee Core modules and a reviewed question bank.
- Approve retention, certificate, assessment, accessibility/accommodation and notification policies.
- Nominate pilot participants, support owner, incident/security contact and go/no-go approvers.

## Launch and rollback

Use progressive rollout: internal admins → content owners/managers → pilot cohort → remaining employees. Freeze high-risk content changes during the final launch window except through emergency approval. Rollback can disable new assignments/notifications and revert the frontend/API release while preserving immutable attempts and domain events; data migration rollback must be explicitly rehearsed and never discard production learning evidence.
