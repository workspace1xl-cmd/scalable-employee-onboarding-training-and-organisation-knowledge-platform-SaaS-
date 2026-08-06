# 10. Future Scalability Plan — One Organisation to 100+

## What does not change

The domain model, APIs and content relationships remain tenant-aware from the first organisation: mandatory `org_id`, server-derived membership context, tenant-aware references, RLS, namespaced storage/search/cache/jobs and immutable audit. Scale is achieved by operationalising tenant provisioning and offering isolation tiers—not by rewriting a single-tenant product.

## Scale dimensions and plan

| Dimension | 1 organisation | 100+ organisations | Readiness trigger / control |
|---|---|---|---|
| Tenant isolation | Shared Supabase/PostgreSQL with mandatory `org_id`, RLS and negative tests | Continue pooled tier for standard tenants; optional dedicated database/project, storage keys and worker pools for high-assurance/residency needs | Quarterly isolation test suite; independent assessment before broad rollout |
| Identity | One configured SSO plus controlled local emergency admin | Per-org OIDC/SAML/SCIM configuration, domain verification, multi-membership switch, JIT policy and break-glass lifecycle | Configuration validation and certificate/secret rotation automation |
| Provisioning | Admin-assisted seed/import | Idempotent tenant workflow creates org, keys, roles, defaults, storage namespace, search namespace, entitlements, admin invite, audit and verification | Provisioning rehearsal and rollback; no manual DB edits |
| Configuration | First-org defaults | Versioned org settings for branding, locale, calendars, roles, module rules, notification channels, retention and policy links within supported bounds | Schema-based validation and inherited platform defaults |
| Content | First-org modules/SOPs | Separate platform templates from org-owned copies/overrides; explicit update adoption and provenance | No invisible upstream overwrite of approved tenant content |
| Search/AI | Single corpus and evaluation set | Tenant-filtered hybrid indexes, per-org evaluation samples, quota/rate policy, isolated feedback; optional regional inference | Filter-before-rank and filter-again; prompt-injection evaluation |
| Automation | First-org n8n configuration | Reusable workflow templates with tenant credentials/settings, concurrency limits, dedupe and noisy-tenant protection | Dead-letter and per-tenant delivery/lag dashboards |
| Performance | Baseline load | Connection pooling, read/index optimisation, asynchronous ingestion, partition/archival by measured need, tenant rate limits and workload isolation | Capacity model at 60–70% sustained resource threshold |
| Operations | Product team supports one org | Tiered support, status/incident communications, tenant admin self-service, platform SLOs, runbooks and support access controls | Support volume and response target baselined from design partners |
| Compliance | First-org jurisdiction | Data map, subprocessor register, DPA/SCC process, residency choices, retention/deletion per org, audit evidence packages | Legal review before selling into each new jurisdiction/regulated segment |

## Isolation tiers

1. **Pooled standard:** shared application and PostgreSQL/Supabase resources, strongly enforced logical isolation and tenant-specific encryption/object paths. Best default for most organisations.
2. **Regional pooled:** same controls within a selected approved region, with region-bound storage, database, queues, inference and backups.
3. **Dedicated:** dedicated Supabase project/database and optionally dedicated workers/networking for contractual, residency or high-assurance needs. Preserve the same API/domain contracts so this is deployment placement, not a product fork.

Routing uses an internal tenant registry after authentication. Never expose infrastructure placement secrets to the browser. Moving tiers requires a tested export/import/reconciliation workflow with controlled downtime or change capture.

## Per-organisation customisation limits

### Supported configuration

- Logo, approved greyscale/colour tokens, organisation display name and email templates.
- Locale, time zone, business calendars, quiet hours and supported languages.
- Departments, role catalogue, Responsible people, SLAs and escalation paths.
- Learning Paths, assignments, approved pass marks/cadence within platform safety limits.
- Custom modules, SOPs, policies, forms, certificate wording and notification destinations.
- Feature entitlements, retention/residency policy and integration credentials.

### Deliberately not bespoke

- No tenant-specific source-code forks, arbitrary database columns, custom authorisation code, direct SQL or unreviewed n8n logic.
- No disabling core tenant/audit/security controls or weakening minimum password/MFA/admin controls.
- No arbitrary CSS/JavaScript injection or unsupported assessment algorithms.
- Novel needs use versioned extension metadata, webhooks/integration contracts or reviewed platform capabilities; they enter product governance rather than private patches.

## Subscription and billing considerations

Recommended commercial model is a platform base fee plus active employee seats, with plan entitlements for advanced AI/analytics/integrations and metered overage only where cost is genuinely variable (for example high-volume document processing). Define active-seat counting, invited/suspended/alumni treatment, minimum term, proration, tax/currency, trial, renewal, grace, refunds and overage caps before implementation.

Store billing customer/subscription/entitlement references separately from learning records. Payment failure may restrict new admin configuration after a grace period but should not erase data or immediately block employees from mandatory evidence; suspension behaviour must be contractual. Webhooks are signed, idempotent and reconciled. Provide usage visibility and alerts before overage. Enterprise contracts may use invoicing and negotiated entitlements while the same entitlement service controls features.

## New-organisation onboarding flow

1. Commercial/legal qualification captures plan, region, DPA/security needs and authorised organisation contact.
2. Verify organisation domain and create tenant through an audited provisioning job.
3. Organisation Admin completes SSO/SCIM or secure user import, departments, roles, calendars and notification channels in a sandbox/check mode.
4. Choose platform templates; clone into tenant-owned drafts with provenance. Import Activities/SOPs through dry-run validation; block placeholders before publish.
5. Configure Learning Paths, pass/cadence settings and assignments; test with synthetic/pilot users.
6. Run automated tenant isolation, access, notification, link, content and search checks; produce a readiness report.
7. Train Organisation Admin, content owners and support contacts; agree escalation/support and incident contacts.
8. Pilot, reconcile records and approve go-live. Run 7/30-day adoption and content-health reviews.

Large tenants get a staged migration and named onboarding lead; standard tenants use guided self-service plus office hours. A sandbox must never receive unmasked production personal data by default.

## Support model

- **Tier 0:** in-product help, Activity/SOP links, platform status and searchable known issues.
- **Tier 1:** Organisation Admin handles tenant policy, assignments, people and content; the platform supplies diagnostics and audit-safe tools.
- **Tier 2:** platform support handles product/configuration issues using time-bound, reasoned, logged access; never asks for passwords or unrestricted exports.
- **Tier 3:** engineering/security handles defects, incidents and recovery under severity runbooks.

Define service hours, severity, acknowledgement/restore targets, communication cadence, maintenance and exclusions. Noisy-tenant detection, rate limits, queue isolation and per-tenant dashboards prevent one customer from degrading others. Publish a status page that avoids revealing tenant identity.

## Data residency, privacy and compliance

- Maintain a data inventory and processing purpose for identity, training, assessment, search, feedback, logs, notifications and support access.
- Offer only regions where database, storage, backups, logs, queues, AI inference and subprocessors meet the residency statement; document exceptions transparently.
- Execute DPAs and international-transfer mechanisms where required; maintain subprocessor change notice.
- Support access/export/correction/deletion/objection workflows while preserving lawful compliance evidence and legal holds.
- Apply tenant-configurable retention within legally reviewed bounds; deletion covers primary data, indexes, object storage, caches and backups according to published schedules and produces an audit certificate.
- Separate sensitive conduct/accommodation details from general learning analytics; use minimum group-size suppression and purpose limits.
- Establish incident response with tenant notification decisioning, evidence preservation and jurisdictional clocks.
- Map controls to customer-required frameworks only after evidence exists; do not claim certification prematurely.

## Scale roadmap

| Stage | Focus | Exit criteria |
|---|---|---|
| 1–3 design partners | Assisted onboarding; validate configuration boundaries and support | Repeatable provisioning, zero critical isolation failures, documented time-to-value |
| 4–20 organisations | Self-service imports, template library, tenant health and entitlements | Most onboardings need no engineering; support and workflow failures within targets |
| 21–50 organisations | Regional capacity, noisy-tenant controls, stronger automation and billing reconciliation | Load/failover tests pass projected peak; monthly access/isolation evidence automated |
| 51–100+ organisations | Isolation tiers, regional operations, mature SRE/support/compliance packages | SLOs sustained, recovery rehearsed, tenant deletion/export and dedicated placement proven |

## Metrics and guardrails

Track provisioning lead time and failure, percentage onboarded without engineering, cross-tenant test coverage, configuration drift, active seats, storage/vector/automation usage, p95 latency, queue lag, workflow failure, content staleness, support contacts per active organisation, SLO/error-budget use, export/deletion completion and residency placement accuracy. Never optimise aggregate AI engagement at the expense of answer correctness, citations, employee privacy or tenant isolation.
