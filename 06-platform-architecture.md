# 6. SaaS Platform Architecture and Workflow

## Architecture principles

- Tenant context is authenticated and server-derived; never trust an employee-supplied `org_id`.
- PostgreSQL is the source of truth. pgvector adds retrieval capability; it does not become a separate ownership database.
- The Responsibility Matrix owns people/role/SLA/escalation facts. Documents and training reference Activities.
- LangGraph can retrieve, rank and compose only from authorised, current evidence. It must cite or abstain.
- n8n handles asynchronous workflow orchestration; FastAPI remains authoritative for state and permission checks.
- Every consequential action is attributable, auditable, idempotent where retried, and observable.

## Logical architecture

```text
Employee/Admin browser
        │ HTTPS / SSO
        ▼
Next.js frontend (role-aware employee and admin experiences)
        │ authenticated API calls; tenant context from session
        ▼
FastAPI application boundary
  ├─ Identity, organisation, role and permission service
  ├─ Training, assignment, assessment and certificate service
  ├─ Activity / Responsibility Matrix service
  ├─ Content, SOP metadata and publishing service
  ├─ Search orchestration and feedback service
  ├─ Audit/event outbox service
  └─ Signed document/storage access
        │                         │
        ▼                         ▼
Supabase PostgreSQL + pgvector    LangGraph retrieval agent
  ├─ tenant-scoped relational       ├─ classify intent
  ├─ RLS policies                   ├─ enforce search scope
  ├─ embeddings/chunks              ├─ hybrid retrieve/rerank
  ├─ immutable audit                ├─ resolve Activity facts
  └─ outbox/events                   ├─ validate evidence/currentness
                                    └─ answer with citations or abstain
        │
        ├─ Supabase private object storage (source files/certificates)
        └─ n8n automation (events → reminders/escalations → delivery receipts)

Node.js auxiliary workers: document extraction/normalisation and optional batch utilities;
they use the same tenant-bound service credentials and job contracts.
```

## Layer responsibilities

### Next.js frontend

Server-render public/auth shell where appropriate, authenticated employee dashboard, search, Activity pages, training player, assessment and certificates; separate admin navigation for content, Activities, assignments, analytics and users. It enforces affordances but is not the security boundary. Accessibility target: WCAG 2.2 AA. All API requests use the authenticated session; client storage never contains broad document corpora or service keys.

### FastAPI backend

Versioned REST APIs with OpenAPI contracts. Middleware resolves identity, active organisation membership and permissions. Domain services enforce publish rules, version history, assessment immutability, ownership/reference integrity and audit. A transactional outbox records automation/indexing events in the same commit as domain changes. Rate limiting, idempotency keys for mutations, structured validation and trace IDs are standard.

### LangGraph search/recommendation layer

The graph is a bounded orchestrator:

1. Normalise the question and classify it as Activity lookup, policy/SOP question, training recommendation or unsupported request.
2. Resolve the employee’s `org_id`, roles, department, locale and permitted classifications from trusted FastAPI context.
3. Retrieve hybrid candidates: exact/keyword aliases plus pgvector similarity, filtered in SQL by `org_id`, lifecycle, effective date, audience and access policy.
4. Rerank, prefer current authoritative content, and resolve referenced Activity facts directly from the matrix.
5. Check evidence sufficiency, contradictions and freshness. If below threshold, abstain and show best matching official resources or create an unresolved-query route.
6. Compose a concise answer with source title, version/review date and deep links. Do not reveal inaccessible snippets.
7. Record privacy-minimised query telemetry, sources, outcome, latency, feedback and trace—not hidden chain-of-thought.

Recommendation is constrained to assigned/eligible modules and approved role paths. The agent cannot assign compliance training, change results, approve requests, or modify the matrix.

### Data layer

Recommended tenant-owned domains include `organisations`, `organisation_memberships`, `roles`, `permissions`, `departments`, `activities`, `activity_versions`, `activity_assignments`, `documents`, `document_versions`, `content_chunks`, `embeddings`, `training_modules`, `module_versions`, `learning_paths`, `path_modules`, `assignments`, `attempts`, `attempt_items`, `completions`, `certificates`, `notifications`, `feedback`, `search_events`, `audit_events`, and `outbox_events`.

Every tenant-owned row includes non-null `org_id`; composite foreign keys or validation prevent cross-org relationships. Unique keys include `org_id`. Vector rows inherit the source `org_id`, access metadata and version; superseded chunks are removed from active retrieval. Private storage paths begin with an opaque tenant ID and use short-lived signed URLs after API authorisation.

### n8n automation

Consumes signed, versioned outbox events and runs tenant-configured reminder, expiry, content review, escalation and unresolved-query workflows. Each workflow uses event ID for deduplication, least-privilege credentials, retry/backoff and a dead-letter route. It calls FastAPI to confirm current state immediately before consequential notifications or escalation. No assessment truth, owner data or approval exists only inside n8n.

### Node.js auxiliary services

Use only for focused jobs suited to the Node ecosystem: virus-scanned document extraction, format normalisation, thumbnail/text generation and ingestion job handling. Jobs carry `org_id`, source version and correlation ID, and workers cannot read across their scoped job. FastAPI publishes and authorises work; workers return artefacts and status.

## End-to-end employee query flow

1. Employee searches “Who approves a laptop request and how long will it take?”
2. Next.js sends the question and visible filters; FastAPI derives organisation and permissions from the session.
3. LangGraph identifies Activity/owner intent and retrieves current `Asset Request or Allocation`, SOP-02 and relevant TRN-11 content within that organisation.
4. The graph fetches live owner, backup, official contact, SLA and escalation from the Activity service rather than an embedded document copy.
5. It returns: recommended action, Responsible Role/current person, official request channel, SLA, Level 1/2 triggers and citations to the Activity/SOP. The UI marks the Activity review date.
6. If evidence conflicts, is stale or falls below confidence policy, it says it could not confirm an answer, shows safe sources, and offers “Report unresolved”. It never guesses a person.
7. Reporting unresolved creates a tenant-scoped feedback record. The Activity/content owner receives an n8n task; after SLA breach, Level 1 then Level 2 are notified. Resolution links a corrected source and closes the feedback loop to the employee.

## Concrete multi-tenancy approach

- **Identity:** a person may have memberships in multiple organisations, but each request selects one authorised membership. Tokens include membership identity; backend revalidates it.
- **Database:** pooled PostgreSQL initially, mandatory `org_id`, RLS using a transaction-local trusted tenant context, service roles kept off clients, composite tenant-aware keys, and denial tests. High-assurance tenants may later use dedicated projects/databases behind the same repository contract.
- **Application:** repository/service methods require a tenant context object. Background jobs, caches, rate limits, filenames, object keys and idempotency keys are tenant-namespaced.
- **Search:** tenant/access filters execute before vector ranking and again during hydration. Never retrieve globally and filter after generation.
- **Storage:** private buckets, tenant-prefixed opaque keys, per-object metadata and signed URLs. Malware quarantine is isolated and not searchable.
- **Automation:** separate tenant credential references and workflow configuration; payloads contain IDs/minimum data, with API rehydration after authorisation.
- **Observability:** logs include opaque tenant ID and trace ID, redact content and secrets, and restrict tenant-level dashboards. Support impersonation is time-bound, consented where required and audited.
- **Configuration:** organisation profile, branding, locale, policy links, roles, pass marks within platform limits, calendars, notification channels and entitlements are data, never forks of code.
- **Lifecycle:** provisioning, export, suspension, retention and deletion are asynchronous, auditable jobs with legal-hold checks and tenant-specific keys.

## Permission model

Start with roles: Employee, Manager, Content Owner, Learning Admin, Organisation Admin, Auditor and Platform Support. Combine RBAC with relationship/attribute checks: managers see their reporting scope; content owners edit assigned assets; auditors read approved evidence; only restricted admins see question banks or sensitive analytics. Publishing, certificate revocation, result correction, role grants and support access require elevated permission and reason; high-risk actions can require dual control.

## Reliability, security and operations

- Separate development, staging and production; use migrations and seeded synthetic data only.
- Encryption in transit and at rest, managed secrets, MFA for admins, dependency/image scanning and security event monitoring.
- Point-in-time database recovery, storage versioning where appropriate, restoration drills and declared RPO/RTO before launch.
- Health, latency, error, queue lag, workflow failure, ingestion freshness and search quality monitoring with tenant-aware SLOs.
- Threat-model prompt injection, poisoned documents, cross-tenant retrieval, indirect data exfiltration, unsafe links and excessive agency.
- Content ingestion treats documents as untrusted data, strips active content, scans files and never follows instructions embedded in retrieved text.

## Phase boundaries

Phase 1 uses structured/keyword search and establishes tenant-safe foundations. Phase 2 adds embeddings and LangGraph only after approved content and a representative evaluation set exist. Phase 3 adds automated tenant provisioning, entitlement/billing controls and optional isolation tiers without changing domain contracts.
