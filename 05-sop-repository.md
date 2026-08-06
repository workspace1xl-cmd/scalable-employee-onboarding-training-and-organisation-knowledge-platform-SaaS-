# 5. Initial SOP Repository Structure

## Repository model

Use a governed repository in which metadata drives navigation; avoid encoding the entire taxonomy only in physical folders. Every SOP belongs to one primary Department and Activity, may carry additional tags, and links to the matching Responsibility Matrix record. The controlled repository stores the current approved document; collaboration drafts may live in an authoring area but cannot appear as current search results.

## Folder taxonomy

```text
/SOP Repository
  /00 Governance and Templates
    /Templates
    /Authoring Guide
    /Approval and Change Logs
  /01 Human Resources
    /Leave and Attendance
    /Payroll and Benefits
    /Recruitment and Referrals
    /Performance and Learning
    /Employee Relations
    /Joiner Mover Leaver
  /02 Information Technology
    /Service Desk and Incidents
    /Identity and Access
    /Assets and Software
    /Security and Privacy Operations
    /Change and Continuity
  /03 Finance
    /Expenses and Travel
    /Payroll Inputs
    /Accounts Payable and Receivable
    /Approvals and Reporting
  /04 Procurement and Vendor Management
    /Purchase Requests
    /Vendor Onboarding and Changes
    /Purchase Orders and Receiving
  /05 Administration and Workplace
    /Office Services
    /Visitors and Physical Access
    /Rooms Events and Facilities
    /ID and Visiting Cards
  /06 Legal Compliance and Privacy
    /Contracts
    /Regulatory Requests
    /Investigations and Holds
  /07 Sales and Marketing
    /Campaign and Content Approval
    /Sales Support
    /External Communications
  /08 Cross-functional
    /Emergency and Escalation
    /Document and Knowledge Control
    /Business Continuity
  /99 Archived and Superseded
```

Physical placement is an administrative convenience; employee navigation should use Department, Activity, audience, task and lifecycle filters. Archived content is excluded from default search but retained according to policy.

## Required tagging taxonomy

| Tag group | Examples / rule |
|---|---|
| Organisation | immutable `org_id`; never inferred from path |
| Department | controlled primary department plus contributing departments |
| Activity | exact Responsibility Matrix Activity ID; required |
| Content type | SOP, policy, form, checklist, template, FAQ, job aid |
| Audience | all employees, managers, HR, IT, Finance, Admin, approvers, content owners |
| Journey | onboarding, daily work, role change, leave, incident, purchase, travel, exit |
| Risk domain | security, privacy, safety, legal, financial, people, operational |
| Classification | public, internal, confidential, restricted; default `internal` |
| Jurisdiction/site | global plus approved country/site variants; do not clone global content unnecessarily |
| Lifecycle | draft, in review, approved, effective, superseded, archived |
| Keywords and aliases | employee language and common misspellings, excluding sensitive data |
| Governance | owner role/user, approver, version, effective date, next review, change reason |
| Learning links | applicable TRN IDs and Learning Paths |

## Standard SOP template

1. **Control header:** SOP ID, title, organisation, Department, Activity ID, classification, status, version, owner role/person, approver, effective date, next review date and superseded version.
2. **Purpose and intended outcome:** why the procedure exists and what successful completion achieves.
3. **Scope and exclusions:** people, systems, sites and situations covered; explicit non-covered cases.
4. **Definitions and references:** only terms needed to execute; authoritative policies, contracts, standards and related SOPs.
5. **Roles and responsibilities:** Responsible Role, requester, approver, contributors, backup and escalation roles; link the Activity record for current people/contact.
6. **Prerequisites and trigger:** entry criteria, approvals, access, evidence, timing and event that starts the procedure.
7. **Inputs and data classification:** mandatory fields/documents, approved collection channel, minimisation and handling rules.
8. **Procedure:** numbered steps with actor, action, system/channel, expected result and decision branches. Use screenshots only as supplemental aids with text alternatives.
9. **Controls and approvals:** segregation of duties, verification, thresholds, prohibited shortcuts, audit evidence and exception authority.
10. **SLA and service calendar:** start/stop, target, pause rules, severity/priority and employee-visible expectations; must match the Activity.
11. **Exceptions and emergency path:** permitted exceptions, required approval/evidence and immediate security/privacy/safety routes.
12. **Escalation:** Level 1/Level 2 trigger and role; link the Activity for current contact.
13. **Completion and closure evidence:** definition of done, requester confirmation if needed, status updates and record location.
14. **Records, retention and disposal:** record owner, system of record, retention basis, legal holds and authorised disposal.
15. **Measures and review triggers:** volume, SLA, rework, incidents, feedback; policy/system/organisation changes that force review.
16. **Training and communications:** required modules, audience, acknowledgement and change communication.
17. **Change history:** version, date, summary, reason, author and approver. Never delete earlier approved history.

## First ten SOPs to write

Priority combines expected frequency, risk, onboarding dependence and cross-functional impact. The linked starter Activities are in [04-responsibility-matrix.md](04-responsibility-matrix.md).

| Priority / ID | SOP | Why first | Activity / training links |
|---:|---|---|---|
| 1 — SOP-03 | IT Support and Incident Triage | High-frequency route; distinguishes ordinary support from urgent security events | IT Support Incident; Email or Password Issue — TRN-05, TRN-12, TRN-14 |
| 2 — SOP-01 | Leave and Attendance | Used by nearly every employee; affects availability and payroll | Leave Request; Attendance Correction — TRN-09 |
| 3 — SOP-04 | Access Request, Change and Revocation | Critical least-privilege and joiner-mover-leaver control | Software Access Request — TRN-05, TRN-12, TRN-28 |
| 4 — SOP-02 | Asset Request, Allocation and Return | Common onboarding/exit flow with security and financial impact | Asset Request or Allocation; Asset Return — TRN-11, TRN-28 |
| 5 — SOP-10 | Expense Reimbursement | Frequent employee request and source of rework | Expense Reimbursement — TRN-10, TRN-26 |
| 6 — SOP-07 | Purchase and Finance Approval | Prevents unauthorised spend and approval bypass | Purchase Request; Finance Approval — TRN-13, TRN-26 |
| 7 — SOP-11 | Employee Exit and Transfer | Lower frequency but highest access, asset and continuity risk | Employee Exit Process — TRN-28 |
| 8 — SOP-08 | Vendor Onboarding and Changes | Controls fraud, contract, privacy and security risk | Vendor Onboarding — TRN-04, TRN-13, TRN-26 |
| 9 — SOP-05 | Payroll Input and Query Handling | Time-critical, sensitive and trust-critical | Payroll Query or Correction — TRN-06, TRN-08 |
| 10 — SOP-09 | Travel Request and Booking | Common approval and duty-of-care process | Travel Request — TRN-10, TRN-14 |

Next: SOP-06 Employee HR Query Triage, Contract Review and Approval, Recruitment Requisition and Hiring, Visitor Registration and Escort, Office Administration Requests, and Document/Knowledge Control.

## Author–review–publish workflow

Draft by the content owner → subject-matter review → privacy/security/legal review when tags require it → approver decision → scheduled effective date → employee notification/learning impact → periodic review → revise or reaffirm → supersede/archive. FastAPI owns lifecycle state and audit; n8n reminds and routes but cannot silently publish. Emergency publishing requires an authorised approver, expiry date and retrospective review.
