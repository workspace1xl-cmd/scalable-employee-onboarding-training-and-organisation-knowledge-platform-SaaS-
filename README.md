# Employee Onboarding, Training & Organisation Knowledge Platform

**Document:** Executive project blueprint and Phase 0 design package
**Scope:** employee onboarding and mandatory training, organisational knowledge, and responsibility ownership.  
**Required stack:** Next.js, FastAPI, LangGraph, Supabase/PostgreSQL with pgvector, n8n, and Node.js auxiliary services.

## Package index

**Executive index:** [Open the complete project blueprint](PROJECT-BLUEPRINT.md)

1. [Project plan](01-project-plan.md)
2. [Training curriculum](02-training-curriculum.md)
3. [Common operational mistakes catalogue](03-common-mistakes.md)
4. [Responsibility matrix schema and starter entries](04-responsibility-matrix.md)
5. [Initial SOP repository](05-sop-repository.md)
6. [SaaS platform architecture and workflow](06-platform-architecture.md)
7. [UI/UX wireframes](07-ui-ux-wireframes.md)
8. [Training and assessment structure](08-training-assessment.md)
9. [Phase 1 implementation roadmap](09-phase-1-implementation-roadmap.md)
10. [Future scalability plan](10-future-scalability-plan.md)

## Standalone wireframes

- [Employee dashboard](wireframes/01-employee-dashboard.html)
- [Search results](wireframes/02-search-results.html)
- [Activity detail](wireframes/03-activity-detail.html)
- [Admin dashboard](wireframes/04-admin-dashboard.html)
- [Training module player](wireframes/05-training-module-player.html)
- [Quiz and assessment](wireframes/06-quiz-assessment.html)
- [Certification and progress tracker](wireframes/07-certification-progress.html)

## Shared terminology and content rules

- **Organisation** is the tenant; every tenant-owned record carries `org_id`.
- **Employee** is the learner and knowledge consumer. **Admin** curates users, training, activities, SOPs, and analytics.
- **Activity** is a business process or service with an owner, backup, SLA, documents, and escalation path.
- **Responsibility Matrix** is the authoritative ownership record. Search answers link to it rather than duplicating ownership.
- **Training Module** is a versioned learning unit. A **Learning Path** orders modules for a role or cohort.
- **SOP** is a controlled, versioned procedure linked to an Activity and, where relevant, a Training Module.
- **Completion** means required content viewed and assessment passed. **Certification** is issued only after all required modules in a certification path are complete.
- **Real organisational input required** is marked explicitly. Recommended defaults are still provided wherever possible.

## Design decisions requiring organisational confirmation

The package recommends defaults, but the organisation must approve: named owners and contact details; official policies and statutory requirements; actual SLAs; departments and role catalogue; pass-mark exceptions; certificate validity; data residency; identity provider; support hours; escalation contacts; and branding. These are controlled configuration inputs, not reasons to delay the platform structure.
