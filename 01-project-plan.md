# 1. Project Plan

## Outcome and guardrails

Build a controlled employee enablement platform around three linked pillars: mandatory training, searchable organisational knowledge, and the Responsibility Matrix. Phase 0 ends with an approved design package and clickable static wireframes; it does not include deployable application code.

The recommended delivery sequence preserves tenant isolation from the first migration, makes the Responsibility Matrix the source of truth for ownership, and treats AI as a retrieval and orchestration layer rather than an authority that invents answers.

## Phased roadmap

| Phase | Indicative window | Goal | Milestones / exit criteria | Dependencies |
|---|---|---|---|---|
| Phase 0 — design package | 6–15 Aug 2026 | Approve scope, content model, architecture, governance, and prototype | 6–7 Aug: discovery assumptions and shared glossary; 8–10 Aug: curriculum, mistakes catalogue, matrix, SOP taxonomy; 11–12 Aug: architecture, tenancy, assessment; 13–14 Aug: seven wireframes and stakeholder review; 15 Aug: decision log, acceptance, Phase 1 backlog | Executive sponsor; HR, IT, Finance, Admin, Legal and business owner availability; access to current policies and process lists |
| Phase 1 — single-organisation MVP | Recommended 10–12 weeks after Phase 0 | Production-ready core learning, knowledge, responsibility and admin workflows for the first organisation | Foundation and tenancy; SSO/user sync; Responsibility Matrix; SOP/document metadata; keyword search; training player and quizzes; certificates; admin publishing; reminders; pilot; production launch | Approved Phase 0; identity provider; policy/SOP source files; named content owners; security review; environments |
| Phase 2 — AI search, analytics and advanced assessment | Recommended 8–10 weeks after stable MVP | Grounded semantic answers, deeper analytics, assessment controls and admin insight | pgvector ingestion; LangGraph retrieval flow; citations/confidence; unresolved-query routing; dashboards; question banks/randomisation; refresher automation; quality evaluation | Sufficient approved content; search relevance test set; data classification; Phase 1 telemetry; AI risk approval |
| Phase 3 — multi-organisation rollout | Recommended 12–16 weeks, then rolling onboarding | Safely onboard multiple organisations without rebuilding the core | Tenant provisioning; per-tenant configuration; stronger isolation tests; subscription entitlements; onboarding wizard; tenant admin; operational runbooks; first 3 design partners; progressive rollout to 100+ | Isolation audit; billing policy; support model; residency decision; platform SLOs; repeatable migration/onboarding process |

Durations are planning ranges, not commitments. **Team size and cost:** organisation to supply after staffing and procurement decisions; recommended planning method is role-capacity estimation against the task backlog in [09-phase-1-implementation-roadmap.md](09-phase-1-implementation-roadmap.md).

## Phase 0 day-by-day plan

| Date | Work product | Review / decision |
|---|---|---|
| 6 Aug | Scope baseline, shared vocabulary, assumptions, stakeholder map | Confirm first-org departments, sponsor, system owners |
| 7 Aug | Content inventory template, source-of-truth rules, governance draft | Confirm policy and document access |
| 8 Aug | Training curriculum and assessment framework | HR, Compliance, IT approval path |
| 9 Aug | Common-mistakes catalogue mapped to modules | Confirm organisation-specific high-risk behaviours |
| 10 Aug | Responsibility Matrix schema and starter entries; SOP taxonomy | Process owners validate activities and default SLAs |
| 11 Aug | Logical architecture, data domains, tenant boundaries | Security and architecture review |
| 12 Aug | Search flow, LangGraph safeguards, n8n workflow boundaries | AI and automation controls review |
| 13 Aug | Employee-facing wireframes | Employee/pilot feedback |
| 14 Aug | Admin and assessment wireframes; consolidated backlog | Admin usability and content workflow review |
| 15 Aug | Final package, open-decision register, Phase 1 kickoff brief | Sponsor sign-off or time-boxed exceptions |

## Cross-phase milestones

1. **M0 — scope accepted:** three pillars, stack, terminology, governance owners and non-goals agreed.
2. **M1 — content model accepted:** curriculum, Activity schema, SOP template and mistakes-to-training mappings approved.
3. **M2 — architecture accepted:** tenant boundary, permissions, audit, search and automation patterns approved.
4. **M3 — prototype accepted:** all seven static screens pass structured walkthroughs for employee and admin journeys.
5. **M4 — MVP pilot ready:** security-critical flows, training completion, Responsibility Matrix and search meet acceptance criteria.
6. **M5 — first-org production:** content ownership, monitoring, support, backup and recovery are operational.
7. **M6 — AI quality gate:** grounded-answer benchmark, citation coverage and escalation routing meet thresholds.
8. **M7 — multi-org readiness:** automated provisioning, tenant isolation testing, entitlement controls and support runbooks are proven.

## Workstreams and dependencies

| Workstream | Outputs | Depends on | Blocks |
|---|---|---|---|
| Product and governance | scope, RACI, decisions, acceptance criteria | sponsor and stakeholders | every later approval |
| Content and instructional design | modules, SOPs, questions, certificates | approved policies and subject-matter experts | learning build and AI grounding |
| Responsibility ownership | Activities, owners, backups, SLAs, escalation | department validation | reliable search answers and routing |
| Experience design | information architecture, accessibility, wireframes | personas and content model | frontend delivery |
| Platform/data | APIs, schemas, tenancy, audit, environments | architecture and identity decisions | all application capabilities |
| Search/AI | ingestion, retrieval, LangGraph, evaluation | approved corpus and metadata | Phase 2 launch |
| Automation | reminders, escalations, failure handling | event model and verified contacts | compliance operations |
| Security/compliance | threat model, privacy, retention, access review | classification and jurisdiction | production and multi-org gates |
| Adoption/operations | pilot, training, support, service metrics | working product and content | sustainable launch |

## Phase gates

### Phase 0 → Phase 1

- All ten deliverables reviewed; unresolved decisions have owners and due dates.
- First-org departments, roles, identity source, policies, Activities and content owners are identified.
- Critical policies are approved sources; draft content is visibly labelled.
- MVP acceptance criteria, environments, incident owner and launch cohort are defined.

### Phase 1 → Phase 2

- Core completion and ownership data is trustworthy; audit logs are reviewable.
- Search corpus has current versions, owners, review dates and classifications.
- Pilot metrics and failure modes are known; no unresolved critical security findings.
- A representative question set exists for relevance and groundedness evaluation.

### Phase 2 → Phase 3

- AI responses cite approved sources and abstain/escalate below the confidence policy.
- Tenant boundary tests cover application, database, storage, vector retrieval, cache, logs and automation.
- Provisioning, entitlement, export, suspension and deletion are documented and tested.
- Support, billing, residency and per-org customisation policies are approved.

## Risks and mitigations

| Risk | Early indicator | Mitigation / owner role |
|---|---|---|
| Content is outdated or contradictory | reviewers disagree; duplicate policies | one content owner per source, version/effective/review dates, approval workflow — Content Governance Lead |
| Matrix lacks real owners/backups | placeholder fields persist near pilot | department sign-off and coverage dashboard — Department Heads |
| AI gives plausible but unsupported guidance | answers lack precise citations | retrieval-only grounding, confidence policy, abstention, evaluation set — AI Product Owner |
| Single-org shortcuts leak into design | tenant inferred from UI or default | server-derived tenant context, `org_id` everywhere, RLS and isolation tests — Platform Owner |
| Notification fatigue | low open rate, repeated reminders | event deduplication, digest windows, quiet hours, severity tiers — Operations Owner |
| Completion is confused with comprehension | high completion, low assessment scores | assessment blueprint, attempt analysis, refresher triggers — Learning Owner |
| MVP scope expands | new requirements bypass backlog | phase gate and change control with explicit trade-off — Product Owner |

## Success measures

Recommended initial targets, to be confirmed after baseline measurement:

- 95% of mandatory assignments completed by due date; 100% of overdue items visibly escalated per policy.
- 90% of Activity records have primary owner, backup, SLA, SOP/document and review date before pilot.
- Median time to locate a confirmed owner/process under 60 seconds in usability testing.
- At least 80% first-attempt answer success on the curated search evaluation set in Phase 2; 100% of AI answers carry citations or explicitly abstain.
- Zero cross-tenant data exposure in automated isolation tests and security review.
- Less than 5% of published content overdue for review.
