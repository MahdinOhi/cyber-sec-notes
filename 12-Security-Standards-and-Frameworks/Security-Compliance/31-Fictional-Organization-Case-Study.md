---
title: Fictional Organization Case Study
module: Security Standards and Frameworks
category: Security Compliance
difficulty: Intermediate
tags:
  - security-compliance
  - case-study
  - fictional-organization
  - governance
  - audit-program
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - https://www.nist.gov/cyberframework
  - https://www.cisecurity.org/controls/v8-1
  - https://www.iso.org/standard/27001
  - https://www.pcisecuritystandards.org/document_library/
---

# Fictional Organization Case Study

This note introduces Meridian DataWorks, a fictional company used across this module. It describes the organization, its obligations, its governance, its control environment, and its audit history. The note is a teaching device. Every name, date, number, and event is invented. No real organization is described.

> [!info]+ Key idea
>
> Meridian DataWorks is a fictional mid-sized software company that must satisfy several frameworks at once. Its story shows how governance, risk, evidence, audits, and remediation connect in practice. The case is deliberately realistic in structure and entirely fictional in content.

> [!warning+] All data in this case study is fictional
>
> Meridian DataWorks, its staff, its customers, its auditors, and all figures below do not exist. The case is written to teach method, not to describe a real company. Do not treat any number as a benchmark or any event as a real incident.

## Organization profile

Meridian DataWorks is a software-as-a-service company. It sells an analytics platform to mid-sized retailers. The fictional company was founded in 2019 and employs 180 people in 2026.

| Attribute | Fictional value |
|---|---|
| Name | Meridian DataWorks Ltd. |
| Founded | 2019 |
| Staff | 180 |
| Offices | Dublin, Austin, Singapore |
| Product | Meridian Analytics, a multi-tenant web platform |
| Infrastructure | A public cloud provider, fictional account structure |
| Customers | Approximately 240 retail customers |
| Regulated data | A small subset of payment card data for 12 customers |
| Target frameworks | SOC 2 Type II, ISO/IEC 27001, PCI DSS v4.0.1 |

The platform runs in three cloud accounts: production, non-production, and a shared services account. A small cardholder data environment, abbreviated CDE, is isolated in a separate account for 12 customers. Corporate laptops are managed centrally. Engineers work remotely in all three offices.

## Why the case exists

The case gives concrete form to abstract ideas. A note on evidence quality is easier to understand when paired with a fictional evidence register. A note on findings is clearer with a fictional finding. The same company appears in [[32-Control-Mapping-Case-Study]], [[33-Gap-Assessment-Case-Study]], and [[34-Remediation-Planning-Case-Study]] so that the reader can follow one story across methods.

The case also shows that compliance is a program, not a project. Meridian does not "finish" compliance. It runs a cycle of assessment, remediation, evidence, audit, and improvement.

## Obligations and drivers

Meridian's obligations come from four sources.

1. Customer contracts. Larger customers require a SOC 2 Type II report before signing. This is the strongest commercial driver.
2. Payment card contracts. The 12 customers that process cards require PCI DSS validation. Meridian uses a Self-Assessment Questionnaire, abbreviated SAQ, for its service model and an Approved Scanning Vendor, abbreviated ASV, for external scans. Exact eligibility rules must be confirmed with the current PCI SSC material.
3. Market access. EU customers ask about ISO/IEC 27001 certification. The company treats certification as a sales enabler.
4. Internal risk appetite. The board accepts limited risk for customer data and no risk for cardholder data. This is a fictional governance decision.

> [!note]+ Voluntary frameworks
>
> NIST Cybersecurity Framework 2.0 and CIS Controls v8.1 are voluntary. Meridian uses them as internal guides. CIS Controls v8.1 is the current version on 2026-11-27. NIST CSF 2.0 is current. The company does not claim certification to either.

## Governance structure

Meridian's fictional governance structure has four layers.

- Board. Approves risk appetite and receives quarterly security reports.
- Security steering committee. Meets monthly. Members include the CISO, the engineering lead, the HR lead, and the legal lead.
- Security program team. Runs the daily work: risk, controls, evidence, and audits.
- Control owners. Named engineers and managers who operate individual controls.

The board does not implement controls. The program team does not set risk appetite. This separation is deliberate. Confusing the two leads to a program that measures its own success.

### Fictional people

| Name | Role | Responsibility |
|---|---|---|
| Priya Raman | Chief Information Security Officer | Program ownership and board reporting |
| Daniel Okafor | Compliance lead | Control matrix, evidence, audit coordination |
| Leah Chen | Platform engineering lead | Technical control implementation |
| Marcus Hale | HR systems lead | Joiner-mover-leaver process |
| Sofia Reyes | Internal auditor | Independent testing and findings |

An internal auditor reporting to the CISO is not fully independent. Meridian compensates with a quarterly review by the steering committee and an external readiness review before major examinations. This limitation is recorded in the audit charter.

## Timeline of the fictional program

```mermaid
flowchart TD
  A["2019: Company founded"] --> B["2024: First customer asks for SOC 2"]
  B --> C["2025 Q1: Control catalog built"]
  C --> D["2025 Q3: First internal audit"]
  D --> E["2025 Q4: Risk register refreshed"]
  E --> F["2026-02: Internal audit round two"]
  F --> G["2026-03: SOC 2 observation window opens"]
  G --> H["2026-05: ISO stage 1 review"]
  H --> I["2026-07: ISO stage 2 audit"]
  I --> J["2026-08: PCI assessment"]
  J --> K["2026-09: Observation window closes"]
  K --> L["2026-10: SOC 2 report issued"]
  L --> M["2026-11: Continuous monitoring expands"]
```

The sequence is typical. Internal preparation comes before external examination. The control catalog is built before evidence is collected. The SOC 2 window runs for months, not days. ISO certification comes after readiness. PCI assessment is scoped to the CDE, not the whole company.

## Building the control catalog

In early 2025, Daniel built a canonical control catalog. A canonical control is one internal statement of a safeguard, written in the company's own words. Each canonical control links to one or more external requirements. This approach avoids duplicating work for each framework.

The catalog has 38 controls grouped into eight themes:

1. Governance and risk.
2. Asset and software inventory.
3. Identity and access.
4. Data protection and cryptography.
5. Secure configuration and change.
6. Logging, monitoring, and incident response.
7. Vendor management.
8. Business continuity and recovery.

Every control has an identifier, an owner, a frequency, a test method, and an evidence requirement. The mapping work is described in [[32-Control-Mapping-Case-Study]].

### Example catalog entry

```yaml
control_id: C-ACC-04
title: "Leaver access is removed within five business days"
theme: Identity and access
owner: "HR systems lead"
frequency: Continuous with weekly exception review
test_method: "Sample leavers each month and measure elapsed days"
evidence:
  - "HR termination record with timestamp"
  - "Identity platform deprovisioning log"
mapped_requirements:
  - "Internal access control procedure section 6"
  - "SOC 2 Common Criteria: access revocation"
framework_versions:
  recorded_on: 2026-11-27
  note: "Versions must be checked at each audit"
```

Fictional data. The framework labels are written in plain language because edition claims need manual verification.

## The risk register

Meridian maintains a risk register with 22 fictional risks. Each risk has an owner, an inherent score, a residual score, and linked controls. Inherent risk is the risk before controls. Residual risk is the risk after controls.

One entry illustrates the format:

```csv
risk_id,description,inherent,residual,owner,linked_controls
R-07,Former staff retain access after termination,12,4,Marcus Hale,"C-ACC-04,C-ACC-05"
R-11,Critical patch not applied to internet-facing host,16,6,Leah Chen,"C-CHG-02,C-MON-01"
R-18,Vendor fails to meet security obligations,9,6,Daniel Okafor,"C-VEN-01,C-VEN-03"
```

Fictional data. Scores use a 1 to 25 scale built from likelihood and impact. The method is explained in [[33-Gap-Assessment-Case-Study]].

The risk register is not a control list. A risk can link to several controls. A control can reduce several risks. The register is reviewed monthly by the steering committee.

## Evidence environment

Meridian stores evidence in a controlled repository with three rules.

- Every item has metadata: identifier, source, collector, collection time, period, custodian, and hash.
- The repository is append-only for validated items. Corrections create new items.
- Access is role-based. Auditors get read access for the period.

By November 2026, the repository holds roughly 400 items for the SOC 2 window. The collection process is described in [[26-Audit-Evidence-Quality]] and automated in [[Evidence-Collection-Automation-Lab]].

## Audit history

The fictional audit history shows how findings accumulate and close.

| Date | Event | Result |
|---|---|---|
| 2025-09 | First internal audit | 11 findings, mostly documentation gaps |
| 2026-02 | Second internal audit | 7 findings, 3 technical |
| 2026-03 to 2026-09 | SOC 2 Type II observation window | 2 exceptions at report |
| 2026-05 | ISO stage 1 review | Readiness confirmed with 4 observations |
| 2026-07 | ISO stage 2 audit | 1 minor nonconformity |
| 2026-08 | PCI DSS assessment | Compliant with 2 recommendations |
| 2026-10 | SOC 2 report issued | Unqualified opinion with 2 exceptions |
| 2026-11 | Surveillance preparation | 2 findings still open |

An unqualified opinion means the auditor concluded that the controls were suitably designed and operated. It does not mean no exceptions existed. The two exceptions were disclosed in the report.

## Major fictional findings

| ID | Finding | Severity | Status in November 2026 |
|---|---|---|---|
| F-2026-03 | 4 of 20 leaver accounts active past 5 days | Medium | Closed May 2026 |
| F-2026-05 | Change tickets missing approval for 3 of 25 changes | High | Closed June 2026 |
| F-2026-07 | Backup restore test not documented for Q1 | Medium | Closed April 2026 |
| F-2026-09 | Vendor review overdue for 2 of 14 vendors | Low | Open |
| F-2026-11 | Legacy TLS waiver expired without review | High | Open |

The two open findings became the focus of the remediation plan in [[34-Remediation-Planning-Case-Study]]. The root cause work is described in [[27-Audit-Findings-and-Corrective-Actions]].

## Continuous monitoring in the case

Meridian started continuous control monitoring in April 2026. Five checks came first. By November, twenty-six checks run on a schedule. The fictional metrics for November 2026 are:

- Control pass rate: 94 percent.
- Test coverage: 91 percent.
- Evidence freshness: 97 percent.
- Overdue findings: 2.
- Mean time to acknowledge an exception: 6 hours.
- Mean time to remediate: 21 days.

The dashboard narrative noted that the pass rate fell from 97 percent because a new cloud account entered scope. That explanation matters. A number without context invites a wrong conclusion. See [[30-Compliance-Dashboards-and-Reporting]].

## What worked

1. One canonical control catalog. Mapping once saved repeated work.
2. Named owners. Every control had a person, not a team.
3. Internal audit before external audit. Surprises were cheap.
4. Continuous evidence. The SOC 2 window did not require a collection scramble.
5. Written waivers with expiry. Exceptions did not become permanent.
6. A board that asked for trends, not snapshots.

## What failed

1. The first control catalog tried to cover every framework detail. It was too large and was simplified.
2. HR and IT had different deadlines in the leaver process. That caused the most visible finding.
3. The first monitoring attempt watched forty controls. Nobody owned half of them. It was cut to five.
4. Vendor reviews were deprioritized for two quarters. The backlog became a finding.
5. An expired TLS waiver stayed active because no alert was attached to the expiry.

## Lessons for the reader

- Compliance is an operating system, not a document set.
- The same weakness appears in different frameworks. Fix the cause once.
- Evidence is a byproduct of normal work when systems are designed well.
- Metrics need context and a named owner.
- Auditors and control owners need different views of the same data.
- An expired exception is a control failure, not an administrative detail.

## Framework references used in the case

The case uses labels from official frameworks but does not reproduce their text. CIS Controls v8.1 is verified as current on 2026-11-27 from the CIS website. NIST Cybersecurity Framework 2.0 is verified from NIST. PCI DSS v4.0.1 is verified from the PCI SSC document library. MITRE ATT&CK v20.1, released 2026-10-13, is verified from MITRE. ISO and AICPA official pages blocked automated fetches on 2026-11-27, so edition claims are left for manual verification.

## Summary

Meridian DataWorks is a fictional company that runs a multi-framework compliance program. Its story links governance, risk, controls, evidence, audits, findings, monitoring, and dashboards. The case shows that the same underlying weakness can appear under several frameworks. The next notes follow the mapping, gap assessment, and remediation work in more detail.

### Business and regulatory context

Meridian sells to mid-sized retailers. Its platform stores customer profiles, inventory data, and transaction summaries. A small number of customers route card payments through a separate integration. That integration creates the fictional CDE.

The company has no retail stores and no physical card terminals. This matters for scope. PCI DSS obligations arise from the payment integration, not from a shop floor. The QSA confirmed that the CDE account was separate from the analytics platform. Connected systems were documented in a data flow diagram.

The company operates in the European Union and the United States. Customers ask about privacy and security. The board decided not to claim compliance with any privacy standard beyond contractual commitments. That decision avoided an unsupported claim.

> [!note]+ Contractual drivers in the case
>
> Every external obligation in this case comes from a fictional contract. No law is cited as applying to Meridian. Readers must determine their own legal obligations with qualified advice.

### Fictional governance chart

```mermaid
flowchart TD
  B["Board"] --> SC["Security steering committee"]
  SC --> CISO["CISO: Priya Raman"]
  CISO --> CL["Compliance lead: Daniel Okafor"]
  CISO --> PL["Platform lead: Leah Chen"]
  CISO --> HR["HR systems lead: Marcus Hale"]
  CL --> IA["Internal auditor: Sofia Reyes"]
  PL --> OWN["Control owners"]
  HR --> OWN
  IA --> SC
```

The chart shows a reporting line from the internal auditor back to the steering committee. That line is a compensating control for the auditor's lack of full independence. The CISO manages the program. The committee reviews it. The board sets appetite.

### The fictional policy set

Meridian maintains nine policies. Each has an owner, an approval date, and a review cycle.

| Policy | Owner | Review cycle |
|---|---|---|
| Information security policy | CISO | Annual |
| Access control policy | Identity lead | Annual |
| Password and authentication policy | Identity lead | Annual |
| Acceptable use policy | HR lead | Annual |
| Asset management policy | Platform lead | Annual |
| Data classification policy | CISO | Annual |
| Incident response policy | Security operations lead | Annual |
| Vulnerability management policy | Platform lead | Semi-annual |
| Change management policy | Change board | Semi-annual |

Policies are short. Procedures carry the detail. A policy that describes every setting becomes stale quickly. Meridian's information security policy is four pages. Its access control procedure is fifteen.

### Technical stack detail

The fictional platform runs on a public cloud provider with three accounts. Production holds customer data. Non-production holds synthetic data only. Shared services holds identity, logging, and build tooling.

Key technical controls in the fictional case:

- Identity provider with MFA for all staff and hardware keys for administrators.
- Centralized logging with a one-year hot retention and three-year cold archive.
- Endpoint detection agents on all laptops.
- Infrastructure as code for cloud resources.
- A ticket system that enforces approver identity on changes.
- A backup service with quarterly restore tests.
- A vulnerability scanner with weekly scans.
- A fictional GRC platform called Compass for controls and evidence.

Compass is invented. It is not a product recommendation. The case uses a generic name to avoid implying that a real tool was tested.

### The readiness narrative

The first internal audit in September 2025 produced eleven findings. Nine were documentation gaps. Two were technical. The team expected a clean SOC 2 readiness review. It was not clean. The auditor found that the system description did not match the actual change process. The description said all changes were peer reviewed. The ticket system allowed a single approver.

The team rewrote the system description and changed the ticket workflow. That took six weeks. The observation window moved from January to March 2026. The delay was costly but cheaper than issuing an inaccurate description.

The February 2026 internal audit then found seven issues. Three were technical. The leaver process, the change approval field, and the backup test record were the main items. The team's approach followed [[34-Remediation-Planning-Case-Study]].

### Metrics across four quarters

| Metric | 2025 Q4 | 2026 Q1 | 2026 Q2 | 2026 Q3 |
|---|---:|---:|---:|---:|
| Implemented controls | 14 | 17 | 21 | 24 |
| Partial controls | 15 | 13 | 10 | 9 |
| Open findings | 11 | 7 | 5 | 3 |
| Evidence freshness | 71 percent | 84 percent | 93 percent | 97 percent |
| Control pass rate | 78 percent | 88 percent | 92 percent | 94 percent |
| Baseline coverage | 62 percent | 74 percent | 83 percent | 91 percent |

Fictional data. The trend shows gradual improvement. It is not a claim that any real company improved at this rate. The table teaches how to present a multi-quarter view.

### Why the case uses one company

A single continued example has a teaching advantage. The reader sees that a leaver gap in January becomes a finding in February, a remediation item in March, a closed item in May, and a monitoring check in September. The same issue appears in [[27-Audit-Findings-and-Corrective-Actions]], [[33-Gap-Assessment-Case-Study]], and [[34-Remediation-Planning-Case-Study]].

This continuity also shows that frameworks overlap in practice. One leaver control supports a CIS theme, an ISO theme, a SOC 2 criterion area, and a PCI requirement. The mapping is described in [[32-Control-Mapping-Case-Study]]. None of those links is an equivalence claim.

### Lessons expanded

1. Start with owned controls. A control with a named owner survived reorganizations. A control with a department owner did not.
2. Treat evidence as a product of work. Where the workflow required an approver identity, evidence appeared automatically.
3. Write scope once and reuse it carefully. The SOC 2 scope and the ISMS scope differed. The difference was documented.
4. Expect the first audit to be uncomfortable. Eleven findings in 2025 were the cheapest lessons the company bought.
5. Keep exceptions visible. The expired waiver became a finding because a monitor flagged it.
6. Do not automate everything. Twelve controls stayed manual because they needed judgment.
7. Explain metrics. The fall in pass rate had a reason. Without the narrative, the board would have drawn the wrong conclusion.

### What the case does not teach

The case does not provide legal advice. It does not state which regulations apply to a real retailer. It does not assert an ISO edition or a SOC 2 criteria revision. It does not recommend a vendor. It does not show that any framework is better than another. It only shows how a compliance program operates.

### A day in the program

To make the case concrete, consider one fictional day in April 2026.

At 08:10, the daily MFA check raises an exception for one administrator. The exception goes to the identity team. At 08:30, the compliance lead reviews the evidence register and sees three items due within ten days. At 09:00, the program team holds its weekly exception review. Fourteen items are open; eleven are closed during the meeting. At 11:00, the platform lead reviews a change ticket that lacks an approver identity and asks the change board for a clarification. At 14:00, the internal auditor begins a sample of leaver accounts for the April verification. At 16:30, the CISO signs the monthly management report and adds one sentence explaining why the pass rate moved.

Nothing on that day is dramatic. That is the point. A working compliance program is a set of small, repeated actions. The audits and reports are outputs of those actions, not separate events. See [[28-Continuous-Control-Monitoring]] for the monitoring layer and [[30-Compliance-Dashboards-and-Reporting]] for the reporting layer.

### What the reader should reuse

The reusable parts of this case are the structures. The control catalog with named owners. The evidence register with metadata and hashes. The finding lifecycle with verification. The gap register with inherent and residual scores. The remediation plan with dependencies and capacity. The dashboard with definitions and narrative.

The fictional numbers are not reusable as targets. A pass rate of 94 percent is a property of this invented company. A real organization must set its own targets from risk appetite and contract. Copying the numbers would be false precision.

### A closing caveat

This case exists to make methods visible. It does not show a perfect program. Meridian made mistakes, hid nothing in the end, and improved slowly. A reader should copy the structure of the program, not its numbers. The fictional status values, dates, and scores are teaching devices. Any real program must derive its own scope, targets, and thresholds from its own risk assessment and contracts.

### Questions the case is designed to answer

Readers can use the fictional case to test their understanding. What was the first external driver? Why did the observation window move? Which finding had a process root cause rather than a technical one? Why did the pass rate fall in November? Which two findings stayed open? How did the company avoid two separate control programs? What did the internal auditor do that an external auditor could not?

Each answer appears in the note or in the linked case notes. The case is deliberately detailed so that a reader can trace one problem through several documents. That is the closest a written note can come to practical experience. See [[32-Control-Mapping-Case-Study]] and [[34-Remediation-Planning-Case-Study]].

## References

- [NIST Cybersecurity Framework](https://www.nist.gov/cyberframework) — NIST. Accessed 2026-11-27.
- [CIS Controls v8.1](https://www.cisecurity.org/controls/v8-1) — Center for Internet Security. Accessed 2026-11-27.
- [ISO 27001 official page](https://www.iso.org/standard/27001) — ISO. Automated fetch returned HTTP 403 on 2026-11-27. Manual verification required. Accessed 2026-11-27.
- [PCI SSC Document Library](https://www.pcisecuritystandards.org/document_library/) — PCI Security Standards Council. Accessed 2026-11-27.
- [AICPA CIMA](https://www.aicpa-cima.com/) — AICPA CIMA. Article paths returned HTTP 404 on 2026-11-27. Manual verification required. Accessed 2026-11-27.
- [MITRE ATT&CK Version History](https://attack.mitre.org/resources/versions/) — MITRE. Accessed 2026-11-27.
