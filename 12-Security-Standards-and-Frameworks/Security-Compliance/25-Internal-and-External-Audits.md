---
title: Internal and External Audits
module: Security Standards and Frameworks
category: Security Compliance
difficulty: Intermediate
tags:
  - security-compliance
  - auditing
  - assurance
  - internal-audit
  - external-audit
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - https://www.iso.org/standard/27001
  - https://www.nist.gov/cyberframework
  - https://www.aicpa-cima.com/
  - https://www.pcisecuritystandards.org/document_library/
---

# Internal and External Audits

This note explains what an audit is, why organizations run audits, and how internal and external audits differ. It describes the audit lifecycle, the methods auditors use, and the limits of audit assurance. The note uses a fictional company, Meridian DataWorks, for every example. No real organization is described.

> [!info]+ Key idea
>
> An audit is an independent, systematic check of whether defined requirements are met. An internal audit is run by the organization itself and serves management. An external audit is run by an outside party and serves other parties. Neither type proves that a system is secure. Both produce evidence and findings that support improvement.

## What an audit is

An audit is a structured examination. A trained person or team compares what an organization says it does with what it actually does. The comparison uses a written set of requirements called audit criteria. The person or team is called the auditor. The organization being examined is the auditee.

Four ideas separate an audit from a casual review.

- An audit has objectives. The objective states what the audit must determine.
- An audit has criteria. The criteria state the rules or requirements used for the comparison.
- An audit uses evidence. Conclusions rest on records, observations, and system data, not on opinions.
- An audit is independent. The auditor must not be responsible for the work being checked.

The word assurance describes the confidence an audit gives. An audit gives reasonable assurance, not absolute assurance. Reasonable assurance means the auditor gathered enough appropriate evidence to support a conclusion, while accepting that some errors or fraud may go undetected. Absolute assurance would require examining every event forever. No audit provides that.

> [!note]+ Terms used in this note
>
> A nonconformity is a case where a requirement is not met. An observation is a note about a practice that could improve. A finding is the general term for either. Corrective action is work done to remove the cause of a finding. See [[27-Audit-Findings-and-Corrective-Actions]].

## Why audits exist

Organizations run audits for four practical reasons.

1. Learning. An audit finds gaps between policy and practice. Management can then fix the gaps before an incident or a customer complaint.
2. Assurance to others. Customers, regulators, and partners want proof that controls work. An external report supplies that proof in a standard form.
3. Certification or attestation. Some frameworks require an audit as a condition of a certificate or report. ISO/IEC 27001 certification uses a certification audit. SOC 2 uses an examination by an independent accounting firm. PCI DSS validation uses a Qualified Security Assessor, abbreviated QSA, for many merchants and service providers.
4. Discipline. A known audit date creates a deadline. Teams collect evidence, review controls, and close old findings. The rhythm maintains a security program that might otherwise drift.

Audits also have costs. They consume staff time, distract operations, and can encourage evidence theater, where teams produce documents for the auditor rather than improve security. A well-designed audit minimizes these costs by sampling smartly and by accepting system-generated evidence.

## Internal audits

An internal audit is performed by or on behalf of the organization being audited. The audience is management and the governance body. The purpose is improvement and preparation.

Common features of internal audits:

- The auditor works for the organization or is hired directly by it.
- The scope is chosen by management, the risk function, or an audit committee.
- The criteria come from internal policy, a framework adopted by the organization, or a contract.
- The report goes to management. It is usually not public.
- Frequency is set by the organization. Many programs use quarterly or annual cycles.

For an ISO/IEC 27001 information security management system, commonly shortened ISMS, internal audit is a planned requirement. The standard's clause on performance evaluation requires internal audits at planned intervals. The organization defines the audit program, the criteria, the scope, the frequency, the methods, and the responsibilities. Results go to management review. This vault explains the requirement in original words and does not reproduce the standard text. The exact edition and any amendments must be checked on the official ISO page. Automated fetches of that page returned HTTP 403 during research on 2026-11-27, so edition details are marked for manual verification.

Internal audits are also used for SOC 2 readiness. A readiness audit mimics the external examination. It tests whether the system description matches reality and whether evidence exists for the whole observation window.

> [!important]+ Independence inside the organization
>
> Internal auditors should not audit controls they designed or operate. A security engineer who built the access review process should not be the sole auditor of that process. Independence is a matter of degree. Small organizations may lack enough staff. In that case, use a cross-review from another team, or an external consultant. Document the safeguard chosen.

## External audits

An external audit is performed by a party outside the organization. The audience is a customer, a regulator, a certification body, or the public.

Common forms:

- Certification audit. A certification body checks an ISMS against ISO/IEC 27001 and issues a certificate if the organization conforms. Stage 1 reviews readiness and documentation. Stage 2 tests operation. Surveillance audits occur later.
- Attestation examination. A licensed accounting firm examines a service organization's controls against the Trust Services Criteria and issues a SOC 2 report. A Type I report covers a point in time. A Type II report covers a period. Exact report rules are set by the AICPA and must be confirmed on the official site. Automated fetches of AICPA article paths returned HTTP 404 during research on 2026-11-27, so detailed claims are marked for manual verification.
- Payment card validation. A QSA assesses compliance with PCI DSS and produces a Report on Compliance, abbreviated ROC. Many smaller entities use a Self-Assessment Questionnaire, abbreviated SAQ. An Approved Scanning Vendor, abbreviated ASV, performs external vulnerability scans.
- Customer or regulator audit. A customer audits a supplier under contract. A regulator audits under law. These audits use their own criteria and can be more prescriptive than a framework audit.

The external auditor's opinion is still limited. The auditor samples. The auditor relies on evidence supplied by the auditee. The auditor tests controls as they operated during a period, not as they will operate in the future.

## Comparing internal and external audits

| Aspect | Internal audit | External audit |
|---|---|---|
| Who performs it | Staff or a hired consultant | Certification body, accounting firm, QSA, customer, or regulator |
| Main audience | Management and governance body | Customers, regulators, certification body, public |
| Typical objective | Find and fix gaps before others do | Give independent assurance or a required report |
| Scope control | Chosen internally | Often set by the framework, contract, or regulator |
| Report access | Internal | Defined by contract or framework; SOC 2 reports are usually restricted |
| Frequency | Set by the organization | Set by certification or contract cycles |
| Cost profile | Staff time plus tooling | Fees plus staff time |
| Risk of bias | Higher, because the auditor knows the team | Lower, but the auditor still relies on supplied evidence |

Both types matter. An organization that only runs external audits will face surprises. An organization that only runs internal audits has no independent proof to show customers.

## The audit lifecycle

The diagram shows a typical audit lifecycle. It applies to both internal and external audits. The diagram is an analytical synthesis of common practice, not a prescribed sequence from any standard.

```mermaid
flowchart TD
  A["Set audit objective"] --> B["Define scope and criteria"]
  B --> C["Plan sample and methods"]
  C --> D["Request evidence"]
  D --> E["Perform fieldwork"]
  E --> F["Record observations"]
  F --> G["Raise findings"]
  G --> H["Agree facts with auditee"]
  H --> I["Issue report"]
  I --> J["Plan corrective actions"]
  J --> K["Verify actions"]
  K --> L["Close findings"]
  L --> A
```

Each stage has a purpose. Setting the objective prevents an unfocused review. Defining scope prevents arguments later. Planning the sample controls effort. Requesting evidence gives the auditee time to prepare. Fieldwork is the testing itself. Recording observations creates a traceable record. Raising findings converts observations into actionable items. Agreeing facts avoids disputes about what happened. The report communicates. Corrective actions remove causes. Verification checks that the fix worked. Closure ends the loop and feeds the next audit.

A second diagram shows the evidence path inside the lifecycle. Evidence quality is covered in detail in [[26-Audit-Evidence-Quality]].

```mermaid
flowchart LR
  E1["System generates record"] --> E2["Collector captures record"]
  E2 --> E3["Custodian validates record"]
  E3 --> E4["Store with metadata and hash"]
  E4 --> E5["Auditor selects sample"]
  E5 --> E6["Auditor tests record"]
  E6 --> E7["Conclusion in working paper"]
```

The path matters because evidence changes hands. Each handoff can introduce error. A record without a timestamp, a source system, or an owner is hard to trust.

## Audit criteria, scope, and objectives

A scope statement answers four questions.

- Which systems, sites, and processes are in scope?
- Which framework version and which requirements apply?
- What time period does the audit cover?
- Which exclusions apply, and why?

For the fictional Meridian DataWorks, the SOC 2 observation window runs from 2026-03-01 to 2026-09-30. The system in scope is the customer-facing analytics platform and its supporting AWS accounts. The corporate laptop fleet is out of scope except for access to the platform. The exclusions are listed in the system description.

Criteria must be versioned. CIS Controls v8.1 is the current version on 2026-11-27. NIST Cybersecurity Framework 2.0 is current. PCI DSS v4.0.1 is current in the PCI SSC document library. MITRE ATT&CK v20.1, released 2026-10-13, is current. ISO and AICPA editions require manual verification because official pages blocked automated fetches. An audit that cites a criteria version reduces confusion when requirements change.

## Methods auditors use

Auditors combine five methods.

1. Inquiry. The auditor asks questions. Inquiry alone is weak evidence because answers can be wrong or biased.
2. Observation. The auditor watches an activity, such as a badging process or a backup restore. Observation is strong for that moment only.
3. Inspection. The auditor examines a record or a configuration. Inspection is strong when the record is system-generated and has a reliable timestamp.
4. Reperformance. The auditor repeats the control, such as recalculating an access review. Reperformance tests the control directly.
5. Analytical review. The auditor compares data for anomalies, such as a sudden drop in patching rates.

A good audit plan mixes methods. A control that only exists on a spreadsheet needs reperformance. A control that produces a system log needs inspection of the log.

Sampling is unavoidable. The population is the full set of items, such as all access changes in the period. The sample is the subset tested. Sampling risk is the chance that the sample does not represent the population. Auditors reduce this risk with random selection, stratification, and clear sample sizes. A sample of five items cannot support a conclusion about thousands of changes.

## Findings and corrective action

A finding states a condition, the criteria that were not met, the cause, and the effect. Meridian's internal audit in February 2026 raised finding F-2026-03: four of twenty sampled leaver accounts remained active more than five business days after termination. The criteria were the internal access control policy and the joiner-mover-leaver procedure. The cause was a manual step that depended on the HR system notifying the identity team. The effect was unauthorized access risk. The corrective action added an automated feed from HR to the identity platform and a weekly exception report.

Findings are not accusations. They are statements about control operation. A mature organization treats findings as data. It tracks severity, owner, due date, and verification result. It looks for repeat findings, which often signal a weak root cause analysis. The full corrective action process is in [[27-Audit-Findings-and-Corrective-Actions]].

## Auditor competence and objectivity

Competence means the auditor understands the subject. A cloud control audit needs someone who understands cloud identity, logging, and networking. Objectivity means the auditor can reach an unfavorable conclusion without fear or favor.

Threats to objectivity include:

- Self-review. The auditor reviews their own work.
- Familiarity. The auditor has worked with the team for years and avoids conflict.
- Financial interest. The auditor is paid more when the result is favorable.
- Pressure. Management asks for a clean result.

Controls for these threats include rotation, external review, a written independence declaration, and a reporting line to governance. Small teams cannot remove every threat. They can disclose the threat and add a compensating review.

## From periodic audit to continuous assurance

A periodic audit is a snapshot. A control can pass in March and fail in April. Continuous control monitoring, abbreviated CCM, reduces that gap. CCM uses automated checks that run daily or hourly. It produces a stream of evidence rather than a single collection day. See [[28-Continuous-Control-Monitoring]].

CCM does not replace audits. An audit tests the design and the human parts of a control. CCM tests the parts that can be measured. The strongest programs combine both. Dashboards make the results visible, as described in [[30-Compliance-Dashboards-and-Reporting]].

## Common mistakes and misconceptions

- Assuming a clean audit means secure. It means the sampled controls met the criteria on the tested dates.
- Using last year's evidence in this year's audit. Evidence must cover the current period.
- Treating an observation as a finding, or a finding as an observation. The distinction affects remediation priorities.
- Auditing only documents. Documents show intent. Operation needs testing.
- Letting the auditee choose every sample. This creates selection bias.
- Ignoring scope changes. A new cloud account added mid-period can change the conclusion.
- Confusing certification with attestation. ISO 27001 issues a certificate. SOC 2 issues an examination report.

## A worked fictional example

Meridian DataWorks prepared for its first SOC 2 Type II examination. The internal audit team defined the scope in January 2026. It mapped the Trust Services Criteria to thirty-eight internal controls. It collected evidence for a dry-run month. The dry run found three gaps: incomplete change tickets, missing access review sign-offs, and an on-call handover with no record. Management assigned owners and due dates. The external examination ran from March to September. The firm tested a sample of changes, access reviews, and incidents. The report listed two exceptions. Both were closed before the report was issued. The lesson was simple. Internal discovery is cheaper than external discovery.

## Practical: a small audit tracker

The script below reads a fictional CSV of findings and prints a summary by severity and age. It uses only the Python standard library.

Purpose: show how an audit function can track open items without a commercial tool. Prerequisites: Python 3.8 or later. Dependencies: none. Installation: install Python from the official source. No secrets are used. No network calls are made.

```python
# audit_tracker.py
# Fictional data only. NOT_TESTED unless executed locally.
import csv
from collections import Counter
from datetime import date

TODAY = date(2026, 11, 27)
SLA_DAYS = {"Critical": 15, "High": 30, "Medium": 60, "Low": 90}


def load_findings(path):
    with open(path, newline="", encoding="utf-8") as handle:
        return list(csv.DictReader(handle))


def summarize(findings):
    by_severity = Counter(item["severity"] for item in findings)
    overdue = []
    for item in findings:
        if item["status"] == "Open":
            opened = date.fromisoformat(item["opened"])
            due = date.fromisoformat(item["due"])
            if TODAY > due:
                overdue.append((item["id"], (TODAY - due).days))
    return by_severity, overdue


if __name__ == "__main__":
    rows = load_findings("findings.csv")
    severities, late = summarize(rows)
    print("Open findings by severity:")
    for name in ("Critical", "High", "Medium", "Low"):
        print(f"  {name}: {severities.get(name, 0)}")
    print("Overdue open findings:")
    for finding_id, days in late:
        print(f"  {finding_id}: {days} days past due")
```

Example `findings.csv` with fictional rows:

```csv
id,severity,opened,due,status,owner
F-2026-01,High,2026-02-10,2026-03-12,Open,Daniel Okafor
F-2026-02,Medium,2026-02-12,2026-04-13,Closed,Priya Raman
F-2026-03,Low,2026-02-20,2026-05-21,Open,Leah Chen
```

Expected output format: two labeled blocks, one with counts per severity and one with overdue identifiers and days. The output above is illustrative and was not produced by execution. Error handling: the script assumes valid ISO dates and an existing file. Missing files raise `FileNotFoundError`. Invalid dates raise `ValueError`. A production version should validate both. Security considerations: the CSV contains no secrets and no personal data. Limitations: the script does not track verification or recurrence. Testing method: create the CSV above, run the script, and confirm that two findings are open and one is overdue. Validation status: NOT_TESTED.

## Advanced topics

- Continuous auditing. Automated tests run on a schedule and raise findings directly. The auditor reviews exceptions instead of sampling everything.
- Multi-framework audits. One control set serves several frameworks. Mapping must be versioned, or the audit will cite the wrong requirement. See [[49-Master-Cross-Framework-Matrix]].
- Remote auditing. Screen sharing and cloud evidence stores reduce travel. The auditor must still verify that the evidence comes from the stated system.
- Audit analytics. Statistical analysis can find anomalies in large populations, such as duplicate approvals or out-of-hours changes.
- Human factors. An auditor who treats auditees as adversaries gets guarded answers. Professional skepticism is not suspicion of people. It is care with evidence.

## Summary

Internal audits serve management and support improvement. External audits serve other parties and support assurance. Both depend on clear objectives, versioned criteria, independent auditors, and reliable evidence. Findings lead to corrective action, and verification closes the loop. Continuous monitoring shortens the gap between audits. No audit proves security. It provides a structured, evidence-based opinion about defined requirements over a defined period.

### Audit program governance

A single audit is an event. An audit program is a system. Meridian maintains a three-year audit program with an annual plan. The steering committee approves the plan, and the internal auditor reports progress each month. The program lists the audits to perform, the criteria to use, the target dates, and the auditors assigned.

The program has four objectives. First, cover every control in the catalog at least once every eighteen months. Second, give higher-risk controls a shorter interval. Third, reserve capacity for surprise audits after incidents. Fourth, avoid auditing the same control twice in one quarter.

An audit charter defines the authority of the internal audit function. The charter states who the auditor reports to, what areas the auditor may examine, and what access the auditor has to records. Meridian's charter gives the internal auditor read access to the control repository and the ability to request records directly from control owners. Without that access, the auditor depends on the goodwill of the people being audited.

> [!note]+ Charter and independence
>
> A charter does not create perfect independence. Meridian's internal auditor reports to the CISO, who owns the program. The charter adds a quarterly review by the steering committee and an annual external quality review. Record the compromise openly.

### Sampling mathematics and confidence

Sampling is the part of auditing that most often causes arguments. An auditor tests 20 items from a population of 400. The auditee asks why 20 and not 400. The answer should be explicit.

Three factors drive sample size: population size, acceptable sampling risk, and the expected deviation rate. For a small population, testing everything may be cheaper than sampling. For a large population, a sample of 25 to 60 is common for control testing. The sample must be selected in a way that gives every item a chance of selection. Random selection is the default.

A sample result is an estimate. If 1 of 20 items fails, the observed failure rate is 5 percent. The true population failure rate could be higher. An auditor cannot state the exact population rate without testing the whole population. What the auditor can state is the condition found and the method used.

Stratification improves a sample. A stratified sample divides the population into groups and samples each group. Meridian stratified leaver accounts by office. A simple random sample might have selected very few Singapore leavers. Stratification ensured that all three offices appeared.

> [!important]+ Sampling rule of thumb
>
> Never report a sample result as a population fact. Write "4 of 20 sampled items failed" not "20 percent of accounts failed." The first is a finding. The second is an unsupported claim.

### Multi-framework audit coordination

Meridian faces SOC 2, ISO, and PCI audits in one year. Coordinating them reduces cost and interruptions. The team uses one evidence register with framework tags. A control test produces one working paper, and the working paper lists every requirement it supports.

Coordination has rules.

1. Use the strictest applicable evidence rule as the common denominator. If PCI expects a scan date and ASV identity, include those fields for every scan.
2. Keep scope statements separate. One scope statement cannot serve two frameworks with different boundaries.
3. Keep report outputs separate. An ISO certificate and a SOC 2 report are different products. See [[40-ISO-27001-vs-SOC-2]].
4. Schedule fieldwork in clusters. One week of interviews can serve several audits if the auditors agree to share sessions.
5. Record which auditor accepted which evidence. Acceptance by one auditor does not bind another.

The benefit is real. In 2026, Meridian reused roughly 70 percent of its evidence across three audits. The remaining 30 percent was framework-specific: the SoA for ISO, the system description for SOC 2, and the ASV report for PCI. These percentages are fictional.

### Remote and distributed auditing

Meridian has staff in Dublin, Austin, and Singapore. Travel is expensive, so audits use remote methods. Remote auditing works when three conditions hold.

- The auditor can query systems directly instead of relying on screenshots.
- Screen recordings show the steps taken, not only the final state.
- The evidence store is available to the auditor with read-only access.

Remote auditing fails when the auditor only receives files prepared by the auditee. That recreates the same evidence risk as an on-site audit, with less context. The auditor should ask to see the live system at least once per control family.

Time zones add complexity. An interview recorded at 23:00 in one office may be reviewed days later. Meridian records interviews with consent and stores the recording with the working paper. The recording is retained under the same rules as other evidence.

### A second worked example: payment card validation

The fictional PCI assessment in August 2026 provides a contrast with the SOC 2 example. The QSA worked from PCI DSS v4.0.1. The scope was the CDE cloud account and its connected systems. The QSA tested requirement 10 logging by selecting 25 events and tracing each to a retained record. The QSA tested requirement 11 with an ASV scan and a segmentation review.

One exception was raised. The segmentation test had been performed in 2025 but not repeated after a network change in June 2026. The QSA marked the item as needing follow-up. Meridian performed a new test and supplied the report. This shows two features of external audits. First, the auditor tests what changed. Second, a dated artifact can become stale even if it was once valid.

The ROC and AOC were issued after the follow-up. Meridian did not describe the internal dashboard as a ROC. That distinction is stated in [[30-Compliance-Dashboards-and-Reporting]].

### Detailed practical: an audit plan definition

The YAML below is a fictional audit plan. It shows how objectives, criteria, scope, and methods are recorded before fieldwork begins.

```yaml
audit_id: AUD-2026-02
title: "Internal audit of access and change controls"
objective: "Determine whether access revocation and change approval operated from 2026-01-01 to 2026-02-28"
criteria:
  - name: "Internal access control procedure"
    version: "2025-11"
  - name: "CIS Controls v8.1"
    version: "v8.1"
scope:
  systems: ["analytics-platform", "identity-provider", "change-pipeline"]
  exclusions:
    - system: "corporate laptop fleet"
      reason: "Covered by separate endpoint audit"
methods: ["inspection", "reperformance", "observation"]
sampling:
  population: "All leavers and changes in the period"
  selection: "Random with office stratification"
  sample_size: 20
auditor: "Sofia Reyes"
independence_note: "Auditor did not design the reviewed controls"
report_to: "Security steering committee"
planned_fieldwork: "2026-02-16 to 2026-02-27"
```

Purpose: make the plan reviewable before work starts. Prerequisites: a text editor and the fictional criteria. Dependencies: none. Installation: none. No secrets are present.

The plan prevents three common failures. A vague objective becomes a narrow test. An unrecorded exclusion becomes a dispute. An unspecified sample becomes cherry-picking. The independence note is not a formality. It records why the auditor is allowed to form a conclusion.

Expected output: a signed plan attached to the working papers. Error handling: if a criterion has no version, the plan is rejected. Security considerations: the plan describes controls and may be sensitive. Limitations: a plan cannot predict all fieldwork discoveries. Testing method: review the plan against the five questions in the scope section of this note. Validation status: NOT_TESTED.

### Common errors in scope statements

- A scope that lists products rather than boundaries. "We audit the cloud" is not a boundary.
- A scope that changes during fieldwork without a record.
- Exclusions with no reason.
- Criteria without versions.
- A period that does not match the evidence.
- A sample drawn from a list supplied only by the auditee.
- An auditor who also owns the control.

Each error weakens the conclusion. The correction is always documentation. A written scope is not bureaucracy. It is the contract between auditor and auditee.

## References

- [ISO 27001 official page](https://www.iso.org/standard/27001) — ISO. Automated fetch returned HTTP 403 on 2026-11-27. Edition requires manual verification. Accessed 2026-11-27.
- [NIST Cybersecurity Framework](https://www.nist.gov/cyberframework) — NIST. Accessed 2026-11-27.
- [AICPA CIMA](https://www.aicpa-cima.com/) — AICPA CIMA. Article paths returned HTTP 404 on 2026-11-27. Manual verification required. Accessed 2026-11-27.
- [PCI SSC Document Library](https://www.pcisecuritystandards.org/document_library/) — PCI Security Standards Council. Accessed 2026-11-27.
- [CIS Controls v8.1](https://www.cisecurity.org/controls/v8-1) — Center for Internet Security. Accessed 2026-11-27.
- [NIST SP 800-53 Rev. 5](https://csrc.nist.gov/pubs/sp/800/53/r5/upd1/final) — NIST Computer Security Resource Center. Accessed 2026-11-27.
