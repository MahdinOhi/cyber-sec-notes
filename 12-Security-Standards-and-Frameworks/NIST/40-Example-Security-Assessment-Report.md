---
title: NIST Example Security Assessment Report
module: Security Standards and Frameworks
category: NIST
difficulty: intermediate
tags:
  - nist
  - assessment-report
  - findings
  - evidence
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - https://csrc.nist.gov/pubs/sp/800/53/a/r5/final
---

# NIST Example Security Assessment Report

> [!info]+ Key idea
>
> A security assessment report turns assessment results into a decision-ready document. It states what was examined, what was found, what evidence supports each finding, and what the authorizing official should decide.

## Introduction

An assessment produces determination statements, evidence, and findings. Without a report, those results remain scattered. The security assessment report is the artifact that presents them coherently to the system owner and the authorizing official.

This note presents a complete fictional report for Northwind Labs. All names, identifiers, and findings are synthetic. The report illustrates the method in SP 800-53A Revision 5, described in [[23-SP-800-53A-Assessments]], and supports the authorization step in [[21-SP-800-37-RMF]].

A related control matrix is described in [[35-Security-Control-Matrix]]. The JSON inventory that supplied some data is described in [[39-JSON-Control-Inventory]]. Findings should feed the risk register discussed in [[20-SP-800-30-Risk-Assessments]].

> [!warning]+ Synthetic example
>
> Nothing in this report describes a real system. Do not treat the findings as real vulnerabilities or the identifiers as real evidence.

## Report structure

A useful report has a consistent structure. Reviewers know where to look for each type of information.

1. Report header with system, dates, and assessor identity.
2. Executive summary written for a decision maker.
3. Scope and methodology.
4. Summary of determination results.
5. Detailed findings with evidence.
6. Positive results and effective practices.
7. Limitations and assumptions.
8. Recommendations and decision options.

The executive summary should stand alone. An authorizing official may read only that section before a meeting.

## Assessment workflow shown in the report

The following diagram shows the control assessment process that produced the findings. Node labels are quoted and no semicolons appear.

```mermaid
flowchart TD
  A["Select controls from system plan"] --> B["Define objects and methods"]
  B --> C["Examine specifications"]
  B --> D["Interview personnel"]
  B --> E["Test mechanisms"]
  C --> F["Collect evidence"]
  D --> F
  E --> F
  F --> G["Write determination statements"]
  G --> H["Aggregate findings"]
  H --> I["Publish assessment report"]
```

The diagram shows that three methods feed the same evidence store. A finding based on only one method should be examined carefully.

---

## Example report

### Report header

Report identifier: SAR-SYN-2026-004
System: Northwind Portal
System identifier: SYS-PORTAL
Assessment period: 2026-10-05 to 2026-10-16
Report date: 2026-11-27
Assessor: Independent assessment team, Northwind Labs
Framework: SP 800-53 Revision 5
Method: SP 800-53A Revision 5 procedures

### Executive summary

The assessment examined twelve selected controls for Northwind Portal. Eight controls were satisfied. Two were partially satisfied. Two were not satisfied.

The most significant weakness concerns account management. The assessment found that privileged accounts were not reviewed on the documented quarterly schedule. This weakens the organization's ability to detect unauthorized access. The risk is rated high for this system.

The second significant weakness concerns audit event selection. The system forwards logs but does not include administrative actions in the defined event set. Detection of unauthorized changes is therefore incomplete.

The assessor recommends granting a limited authorization with a Plan of Action and Milestones. The two not-satisfied controls should be remediated within thirty days. The partial controls should be addressed within sixty days.

### Scope and methodology

The boundary matched the system boundary approved during categorization. It included the web application, application server, customer database, portal authentication service, and portal log collector. It excluded the corporate email system and the human resources database.

The assessor used three methods. Specifications were examined, including the system security plan and the account management procedure. Personnel were interviewed, including the platform lead and the security operations lead. Mechanisms were tested in an authorized lab copy of the portal using synthetic accounts.

Active testing occurred only in the lab copy. No production data was modified. All test accounts were created for this assessment and removed afterward.

### Summary of determination results

| Control | Name | Method mix | Result | Finding ID |
|---|---|---|---|---|
| AC-2 | Account Management | Examine, interview | Satisfied | None |
| AC-6 | Least Privilege | Examine, test | Not satisfied | F-001 |
| AU-2 | Event Auditing | Examine, test | Not satisfied | F-002 |
| AU-6 | Audit Review | Interview, examine | Partial | F-003 |
| CM-8 | System Inventory | Examine, test | Partial | F-004 |
| IR-4 | Incident Handling | Interview, examine | Satisfied | None |
| IR-6 | Incident Reporting | Interview | Satisfied | None |
| SC-7 | Boundary Protection | Examine, test | Satisfied | None |
| SC-28 | Protection of Information at Rest | Examine | Satisfied | None |
| SI-2 | Flaw Remediation | Examine, test | Satisfied | None |
| SI-4 | Information System Monitoring | Examine, test | Satisfied | None |
| PS-3 | Personnel Screening | Examine | Satisfied | None |

The table shows results only. The detailed findings explain why a result was not satisfied.

### Detailed findings

Finding F-001 concerns privileged account review.

Criterion: the system security plan states that privileged accounts are reviewed quarterly.

Condition: the review record shows one review in the past twelve months. The documented schedule requires four.

Evidence: document EV-AC-6-04, a review record dated 2026-02-11, and interview note EV-AC-6-05 from the platform lead.

Effect: unauthorized privileged accounts may remain active without detection. This increases the risk of unauthorized access to customer data.

Severity: high.

Recommendation: complete a review of all privileged accounts and schedule recurring reviews with an owner and a calendar reminder.

Finding F-002 concerns audit event selection.

Criterion: the audit plan states that administrative actions are included in the audited event set.

Condition: the current event set records authentication events but not changes to administrative settings.

Evidence: configuration export EV-AU-2-02 and test result EV-AU-2-03 from the lab copy.

Effect: changes made by an administrator cannot be reconstructed from the audit record. Investigation and accountability are weakened.

Severity: high.

Recommendation: update the event set to include administrative actions and verify with a lab test.

Finding F-003 concerns audit review timeliness.

Criterion: the procedure states that audit records are reviewed weekly.

Condition: interviews indicate that reviews occur when time permits. Records show gaps in the review log.

Evidence: interview note EV-AU-6-01 and review log extract EV-AU-6-02.

Effect: suspicious activity may not be detected promptly.

Severity: moderate.

Recommendation: assign a named reviewer, set a fixed weekly time, and record completion.

Finding F-004 concerns inventory accuracy.

Criterion: the asset inventory should list all components inside the authorization boundary.

Condition: two lab components were present in the boundary but absent from the inventory.

Evidence: inventory export EV-CM-8-01 and network scan result EV-CM-8-02.

Effect: unmanaged components may not receive patches or monitoring.

Severity: moderate.

Recommendation: add the components to the inventory and review the discovery process.

### Positive results

The assessment identified effective practices. Multifactor authentication is enforced for administrative access. The incident response team maintains exercised playbooks. Boundary protection rules were verified by testing. Patch status was current for all sampled production hosts.

Recording positive results matters. It shows the authorizing official what is working and prevents remediation from weakening effective controls.

### Limitations and assumptions

The assessment used a lab copy for active testing. Production behavior may differ. The assessor did not test denial of service conditions. Interviews were conducted with two personnel; other staff might describe different practices. Evidence was limited to the period from 2026-09-01 to 2026-10-16.

The assessor assumed that the system boundary documented in the system security plan was accurate. Finding F-004 suggests that assumption was partly incorrect.

### Recommendations and decision options

The assessor offers three options.

Grant authorization with a Plan of Action and Milestones. This option accepts the residual risk while remediation proceeds. It is appropriate if the weaknesses can be closed quickly.

Grant a limited authorization. This option restricts operation until the high findings are closed. It is appropriate if customer data exposure is unacceptable.

Defer authorization. This option is appropriate if the assessor cannot determine control effectiveness.

The assessor recommends the first option with a thirty-day deadline for F-001 and F-002.

---

## Python report summary generator

The script below produces a finding summary from synthetic data.

Purpose: demonstrate consistent generation of a report summary from structured findings.

Prerequisites: Python 3.9 or later. No third-party packages.

Installation: save as `report_summary.py`.

```python
# report_summary.py
# Illustrative assessment report summary. Synthetic data only.
# Code validation: NOT_TESTED (not executed).

from dataclasses import dataclass
from typing import Dict, List

SEVERITY_RANK = {"High": 0, "Moderate": 1, "Low": 2}

@dataclass
class Finding:
    finding_id: str
    control: str
    severity: str
    evidence_ids: List[str]

def count_by_severity(findings: List[Finding]) -> Dict[str, int]:
    """Return a count of findings for each severity."""
    counts: Dict[str, int] = {}
    for item in findings:
        counts[item.severity] = counts.get(item.severity, 0) + 1
    return counts

def without_evidence(findings: List[Finding]) -> List[str]:
    """Return identifiers of findings with no evidence reference."""
    return [f.finding_id for f in findings if not f.evidence_ids]

def ordered(findings: List[Finding]) -> List[Finding]:
    """Return findings sorted from highest to lowest severity."""
    return sorted(findings, key=lambda f: SEVERITY_RANK[f.severity])

if __name__ == "__main__":
    sample = [
        Finding("F-001", "AC-6", "High", ["EV-AC-6-04"]),
        Finding("F-002", "AU-2", "High", ["EV-AU-2-02"]),
        Finding("F-003", "AU-6", "Moderate", ["EV-AU-6-01"]),
        Finding("F-004", "CM-8", "Moderate", []),
    ]
    print("Counts:", count_by_severity(sample))
    print("Missing evidence:", without_evidence(sample))
    for item in ordered(sample):
        print(item.finding_id, item.control, item.severity)
```

Explanation:

- `Finding` records an identifier, control, severity, and evidence list.
- `count_by_severity` supports the executive summary.
- `without_evidence` finds findings that cannot be defended. This is a report quality check.
- `ordered` sorts by severity so the most important findings appear first.

Execution: `python report_summary.py`.

Expected output format: a counts dictionary, a missing evidence list, and one line per finding. The output is illustrative and was not executed.

Error handling: an unknown severity raises `KeyError` during sorting. A production script should validate severities at input.

Security considerations: the script uses in-memory synthetic data. Real findings are sensitive.

Limitations: the script does not write the narrative sections of a report. Those require an assessor.

Testing method: test an empty list, a list with all severities, and a finding with no evidence.

## Common mistakes

The first mistake is writing findings without evidence identifiers. A reviewer cannot verify the claim.

The second mistake is reporting only failures. Positive results show balance and protect effective controls.

The third mistake is assigning severity by control name rather than by effect. The same control can have different severity in different systems.

The fourth mistake is hiding limitations. An authorizing official needs to know what was not tested.

The fifth mistake is recommending remediation without an owner or a date. Recommendations should be actionable.

## Advanced considerations

### Determination to finding aggregation

Determination statements are procedure level. Findings are control or risk level. The rule used to aggregate them should be documented. A conservative rule treats any not-satisfied statement as a finding.

### Evidence retention

Evidence should be stored with access control and a retention period. Each finding should reference an evidence identifier that resolves to a specific file or record.

### Continuous assessment

A report is a snapshot. Continuous monitoring can update control status between formal reports. See [[37-Continuous-Monitoring-Plan]].

### Decision support

The report should end with clear options for the authorizing official. An assessor recommends but does not decide.

## Report quality and review

A report should be reviewed before it is delivered. The review checks both content and usability.

Content review asks whether each finding has a criterion, a condition, evidence, an effect, and a recommendation. A finding missing any of these elements is incomplete.

Consistency review asks whether severity ratings use the same scale throughout. Two findings with similar effects should not receive very different ratings without an explanation.

Traceability review asks whether every evidence identifier resolves to a stored artefact. A broken reference undermines confidence in the whole report.

Completeness review asks whether every selected control has a determination. A control with no result is an unreported gap.

Usability review asks whether the executive summary can be understood without reading the rest. An authorizing official should be able to identify the key risks and decisions from that section alone.

An independent reviewer should check the report. The assessor who wrote the findings may miss an ambiguity that a fresh reader sees immediately.

## Evidence chain in detail

The evidence chain connects a finding to the material that supports it.

It begins with collection. Evidence is collected under a defined plan and receives an identifier. The identifier should be stable and unique.

It continues with storage. Evidence is stored in a controlled location with restricted access. The location should be recorded in the report.

It continues with reference. Each finding references the evidence identifiers that support it. A finding with no evidence reference should be treated as unverified.

It ends with retention. Evidence must remain available for the period required by organizational policy. If evidence is deleted early, the report loses its basis.

The chain also supports rebuttal. A system owner who disagrees with a finding should be able to inspect the evidence and explain the disagreement. That process improves report quality.

Synthetic evidence is appropriate in a training lab. Real evidence may contain personal data or sensitive configuration detail and must be protected.

## Decision support for the authorizing official

The report should make the decision easier. That does not mean making the decision for the official.

A good report states the residual risk in plain language. It names the weaknesses that matter most and explains the effect if they remain.

It separates facts from judgments. The observed condition is a fact. The severity rating is a judgment. Keeping them distinct allows the official to challenge the judgment without disputing the facts.

It presents options. Grant, limit, and defer are common choices. Each option should state what is accepted and what must happen next.

It identifies the conditions attached to a recommendation. A recommendation to grant authorization with a Plan of Action and Milestones should name the deadlines.

It states limitations. An official who does not know what was excluded may accept more risk than intended.

## Questions reviewers ask about a report

A reviewer examining a security assessment report will ask the following questions.

Which controls were in scope, and where is the determination for each? The answer should be the results table.

What evidence supports this finding? The answer should be identifiers that resolve.

How was severity determined? The answer should name a scale and the effect used.

What was not tested? The answer should be the limitations section.

What are the decision options? The answer should be the final section of the report.

Who reviewed the report before delivery? The answer should name an independent reviewer.

A report that answers these questions supports a defensible authorization decision.

## Summary

A security assessment report presents scope, methodology, results, findings, evidence, limitations, and recommendations in a decision-ready form. Findings must connect a criterion, an observed condition, evidence, an effect, and a recommendation. The fictional report in this note illustrates that structure using synthetic data.

## References

- [NIST SP 800-53A Rev. 5, Assessing Security and Privacy Controls](https://csrc.nist.gov/pubs/sp/800/53/a/r5/final) — NIST CSRC. Accessed 2026-11-27.
- [NIST SP 800-37 Rev. 2, Risk Management Framework](https://csrc.nist.gov/pubs/sp/800/37/r2/final) — NIST CSRC. Accessed 2026-11-27.
- [NIST SP 800-53 Rev. 5, Security and Privacy Controls](https://csrc.nist.gov/pubs/sp/800/53/r5/upd1/final) — NIST CSRC. Accessed 2026-11-27.
- [NIST SP 800-30 Rev. 1, Guide for Conducting Risk Assessments](https://csrc.nist.gov/pubs/sp/800/30/r1/final) — NIST CSRC. Accessed 2026-11-27.
- [NIST OSCAL](https://pages.nist.gov/OSCAL/) — NIST. Accessed 2026-11-27.
