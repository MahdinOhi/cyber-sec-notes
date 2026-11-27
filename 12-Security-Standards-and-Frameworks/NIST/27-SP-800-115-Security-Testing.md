---
title: NIST SP 800-115 Security Testing and Assessment
module: Security Standards and Frameworks
category: NIST
difficulty: intermediate
tags:
  - nist
  - sp-800-115
  - security-testing
  - penetration-testing
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - https://csrc.nist.gov/pubs/sp/800/115/final
---

# NIST SP 800-115 Security Testing and Assessment

> [!info]+ Key idea
>
> NIST SP 800-115 is a technical guide for planning and conducting security tests, analyzing findings, and developing mitigation strategies. It explains the benefits and limitations of common testing techniques rather than prescribing a single tool or procedure.

> [!important]+ Verified publication status
>
> The current final publication is SP 800-115, published September 2008. It supersedes SP 800-42 from October 2003. No revision or newer final version was listed on NIST CSRC accessed 2026-11-27. The document is old but remains the current final publication.

## Introduction

Security testing answers practical questions. Which vulnerabilities can an attacker reach? Do the controls work as configured? Does a change introduce a new exposure? Testing produces evidence that complements document review and policy analysis.

SP 800-115, titled *Technical Guide to Information Security Testing and Assessment*, was published in September 2008. It assists organizations in planning and conducting technical information security tests and examinations, analyzing findings, and developing mitigation strategies.

The guide is deliberately general. It does not present a comprehensive testing program. Instead it gives an overview of key elements, with emphasis on specific techniques, the benefits and limitations of each, and recommendations for their use.

This note explains the techniques and process described in the guide. It uses synthetic data and authorized lab examples. It does not reproduce the document text. Related control assessment guidance appears in [[23-SP-800-53A-Assessments]], and the risk context appears in [[20-SP-800-30-Risk-Assessments]].

> [!warning]+ Authorization is mandatory
>
> Perform active testing only in a lab you own or a system for which you have explicit written permission. Define scope, timing, and stop conditions before any test. Unauthorized scanning or exploitation is illegal and harmful.

## Why testing needs structure

An unstructured test produces anecdotes. A structured test produces comparable results.

Structure provides four benefits. It defines scope so that testers do not touch out-of-scope systems. It defines rules so that testing does not cause unacceptable disruption. It defines evidence so that findings can be reviewed. It defines reporting so that managers can act.

Testing without structure also creates risk. A vulnerability scan against a fragile production system can cause an outage. A penetration test without a stop condition can continue after an incident is discovered. A finding without evidence cannot be remediated confidently.

## Categories of techniques

The guide describes several categories of techniques. Each answers a different question.

Document review examines policies, procedures, architecture diagrams, and prior assessment reports. It is fast and low risk. It reveals what the organization intends to do, not what it actually does.

Interviews ask personnel how processes work. They reveal the gap between documented procedure and daily practice. Interview statements should be corroborated.

Examination inspects system artefacts without actively probing. Reviewing a configuration file, a log sample, or a rule set is examination.

Testing exercises the system. It includes vulnerability scanning and penetration testing. Testing provides the strongest evidence of current behavior but carries the most operational risk.

The techniques are complementary. A mature assessment uses document review to understand intent, interviews to understand practice, examination to inspect configuration, and testing to verify behavior.

## Vulnerability scanning

A vulnerability scanner compares observed system characteristics against a database of known issues. It can identify missing patches, exposed services, weak configurations, and some common software flaws.

Scanning is useful because it is broad and repeatable. It can cover many hosts quickly. It produces a consistent inventory of potential issues.

Scanning also has limits. Scanners produce false positives. They can miss issues that require business logic understanding. They may not see systems that are not in the inventory. Authenticated scanning produces better results than unauthenticated scanning because the scanner can inspect local configuration.

A scan result is a candidate finding, not a confirmed vulnerability. Analysts should validate results before assigning severity.

## Penetration testing

Penetration testing goes further than scanning. A tester attempts to exploit vulnerabilities to determine whether a path to a target exists. The goal is to demonstrate impact, not merely list issues.

Penetration testing can be black box, white box, or gray box. In a black box test, the tester has no internal knowledge. In a white box test, the tester has full documentation and credentials. Gray box is somewhere between. Each approach has value. Black box simulates an external attacker. White box finds issues faster and covers more ground.

Rules of engagement define the permitted scope, methods, timing, contacts, and emergency stop procedure. They should name the exact IP ranges or applications in scope. They should state whether denial of service testing is allowed. They should identify who to contact if a critical issue is found.

> [!note]+ Testing versus control assessment
>
> SP 800-115 focuses on technical testing techniques. SP 800-53A focuses on determining whether controls are effective. A penetration test can be one piece of evidence in a control assessment. It does not replace the full assessment method.

## A typical testing workflow

The guide describes a structured engagement. The following diagram presents a simplified view with quoted node IDs and no semicolons.

```mermaid
flowchart TD
  A["Define objectives and scope"] --> B["Write rules of engagement"]
  B --> C["Identify and analyze targets"]
  C --> D["Choose techniques"]
  D --> E["Collect and record evidence"]
  E --> F["Analyze findings"]
  F --> G["Validate high risk items"]
  G --> H["Report and recommend mitigation"]
  H --> I["Track remediation"]
```

The diagram shows that reporting is not the end. Remediation tracking closes the loop. A test that produces a report with no follow-up has little lasting value.

## Target identification and analysis

Before testing, the team identifies what will be tested. Asset inventories, network diagrams, DNS records, and configuration databases help define the target set.

Analysis considers the value and exposure of each target. An internet-facing payment service deserves different treatment than an isolated development host. The team also considers dependencies. Testing a load balancer might affect applications behind it.

Target identification often discovers discrepancies. The inventory may list systems that no longer exist. Systems may exist that are not in the inventory. Those discrepancies are themselves findings.

## Evidence and reporting

Evidence during testing includes command output, screenshots, captured responses, timestamps, and tool configuration files. Evidence should be stored securely because it may contain sensitive data.

A finding should contain a clear description, the affected asset, the evidence, the potential impact, the likelihood of exploitation, and a recommended remediation. Severity should be assigned using a defined scale so that findings can be prioritized.

Reports should separate confirmed issues from suspected issues. They should also state what was not tested. Limitations are essential for honest interpretation.

## Python scan result parser

The following script reads a synthetic JSON list of scan findings and produces a prioritized summary. It does not run a scanner.

Purpose: demonstrate consistent parsing and prioritization of scan results.

Prerequisites: Python 3.9 or later. No third-party packages.

Installation: save as `scan_summary.py`.

```python
# scan_summary.py
# Illustrative scan result parsing. Synthetic data only.
# Code validation: NOT_TESTED (not executed).

from typing import Dict, List

RANK = {"Informational": 0, "Low": 1, "Medium": 2, "High": 3, "Critical": 4}

SAMPLE = [
    {"id": "F-001", "host": "web-01", "severity": "High", "validated": True},
    {"id": "F-002", "host": "web-01", "severity": "High", "validated": False},
    {"id": "F-003", "host": "db-01", "severity": "Medium", "validated": True},
]

def prioritize(findings: List[dict]) -> List[dict]:
    """Return validated findings sorted by severity."""
    checked: List[dict] = []
    for item in findings:
        if item["severity"] not in RANK:
            raise ValueError("Unknown severity: " + item["severity"])
        if item.get("validated"):
            checked.append(item)
    return sorted(checked, key=lambda x: RANK[x["severity"]], reverse=True)

def count_by_severity(findings: List[dict]) -> Dict[str, int]:
    """Count validated findings by severity."""
    counts: Dict[str, int] = {}
    for item in prioritize(findings):
        counts[item["severity"]] = counts.get(item["severity"], 0) + 1
    return counts

if __name__ == "__main__":
    print("Counts:", count_by_severity(SAMPLE))
    for item in prioritize(SAMPLE):
        print(item["id"], item["host"], item["severity"])
```

Explanation:

- `RANK` defines the severity scale. It must match the organization's reporting standard.
- `SAMPLE` holds synthetic findings. One high finding is not validated, which demonstrates filtering.
- `prioritize` drops unvalidated findings and sorts the rest from highest to lowest severity.
- `count_by_severity` produces a summary useful for management reporting.

Execution: `python scan_summary.py`.

Expected output format: a counts dictionary followed by one line per validated finding. The output is illustrative and was not executed.

Error handling: an unknown severity raises `ValueError`. Missing keys raise `KeyError`, which a production script should handle.

Security considerations: the script reads in-memory data. A version that reads scan files should validate file paths and restrict permissions.

Limitations: the script does not judge severity. It only sorts values supplied by an analyst.

Testing method: test an empty list, a list with no validated findings, and a list with an invalid severity value.

## Common mistakes

The first mistake is treating scanner output as a final result. Validation is required before assigning remediation priority.

The second mistake is testing without a written scope. Scope disputes after a test has begun damage trust and can cause legal problems.

The third mistake is focusing only on technical issues. Weak processes and unclear ownership often matter more than a missing patch.

The fourth mistake is reporting severity without context. A high technical finding on an isolated lab host may be low organizational risk.

The fifth mistake is not retesting after remediation. A fix that was never verified may not work.

## Advanced considerations

### Safety in active testing

Active tests can disrupt services. Establish a maintenance window, define a stop condition, and identify an emergency contact. Prefer synthetic accounts and test data. In a lab, snapshot virtual machines before testing so that they can be restored.

### False positives and validation

False positives waste remediation effort. Validate a finding by reproducing it safely or by checking configuration directly. Record the validation method in the report.

### Integration with risk management

Technical findings should feed the risk register described in [[20-SP-800-30-Risk-Assessments]]. Impact and likelihood should consider the business context, not only the tool's severity rating. Control gaps identified during testing should update the matrix in [[35-Security-Control-Matrix]].

### Documentary limitations

The guide is from 2008. Modern environments include containers, serverless functions, and cloud control planes that the document does not address in detail. The principles still apply, but techniques must be adapted.

## Testing program governance

A single test can be useful. A testing program is more valuable. Governance makes the difference.

A program defines when testing occurs. Tests may be scheduled on a regular cycle, triggered by a major change, or requested after an incident. Each trigger should have an owner who decides whether a test is needed.

A program defines who may authorize a test. Authorization should come from someone with authority over the target system. A security team cannot authorize testing against a business-critical system owned by another department without agreement.

A program defines the types of testing allowed. Vulnerability scanning may be permitted more broadly than exploitation. Denial of service testing should be rare and explicitly approved. Social engineering requires additional legal and privacy review.

A program defines how results are stored. Findings often reveal sensitive weaknesses. Access should be limited, retention defined, and distribution controlled.

A program also defines quality checks. A finding should be validated before it is reported as confirmed. A scanner result that has not been checked should be labeled as a candidate.

Without governance, testing becomes inconsistent. Some systems are tested often. Others are never tested. Results are stored in individual inboxes. Management cannot see the overall risk.

## Rules of engagement in detail

Rules of engagement are the contract for a test. They should be written and approved before any activity begins.

Scope names the exact targets. Use IP ranges, hostnames, application URLs, or clearly described system identifiers. Ambiguous scope causes disputes.

Objectives state what the test should determine. An objective might be to verify that external access is limited to published services. Another might be to determine whether an unauthenticated user can reach administrative functions.

Methods state what techniques are allowed. Scanning, exploitation, credential testing, and denial of service each need explicit approval.

Timing states when testing may occur. A maintenance window reduces business impact. A stop condition defines what happens if the test causes an outage or discovers a critical issue.

Contacts list who to call for technical problems, business impact, and emergency stop. Include an alternate contact.

Evidence handling states how results are captured and stored. It should specify that synthetic data is used in labs and that real data is protected.

Limitations state what is out of scope. A test may exclude production systems or third-party services. Recording exclusions prevents a reader from assuming full coverage.

## From findings to mitigation

A finding is not useful until someone acts on it. The path from finding to mitigation has several steps.

Validation confirms that the finding is real. An analyst reproduces the condition safely or checks the configuration directly. Invalid findings are closed with a reason.

Severity assignment considers the organization, not just the tool. A high technical severity on an isolated lab host may be low organizational risk. A medium severity on a system holding regulated data may be high risk.

Ownership assigns the finding to a person who can arrange remediation. A team name is too vague.

Remediation may involve patching, configuration change, process change, or risk acceptance. Each option should be recorded.

Verification confirms that the fix worked. Retest the specific condition. Do not close a finding based on a ticket status alone.

Closure records the evidence of verification and the date. The record supports later audit questions.

Organizations often skip verification. That is why the same findings reappear in later tests.

## Questions a reviewer is likely to ask

A reviewer examining a technical testing program will ask the following questions.

Which systems were in scope, and who approved the scope? The answer should include a signed document.

Which methods were allowed? The answer should distinguish scanning from exploitation.

Was any production system affected? The answer should describe the environment and any incidents during testing.

How were findings validated? The answer should name a validation method.

How were severity ratings determined? The answer should show a defined scale and business context.

How were findings verified after remediation? The answer should reference retest evidence.

A testing program that answers these questions demonstrates control. One that cannot may have produced useful technical work but not defensible results.

## A synthetic test engagement

The following engagement is entirely fictional and takes place in a lab.

### Objectives and scope

Northwind Labs wants to verify that a lab copy of its customer portal exposes only intended services and that administrative functions require authentication. The scope is one virtual machine with a synthetic database. The rules of engagement permit scanning and safe functional tests. Exploitation and denial of service are excluded.

### Planning

The team writes the rules of engagement. It names the target address, the test window, the allowed methods, the contacts, and the stop condition. The stop condition requires halting if the lab host becomes unresponsive. The team creates a snapshot before testing.

### Target analysis

The team reviews the network diagram and the application configuration. It identifies four expected services. One management port is expected to be reachable only from an internal segment.

### Technique selection

The team chooses an authenticated vulnerability scan to find missing patches and a manual functional test for administrative access. It does not run an exploit because the objective is verification rather than impact demonstration.

### Evidence collection

The scan output is exported with a timestamp. The manual test is recorded with screenshots that show the target address and time. Each item receives an evidence identifier.

### Analysis and validation

The scan reports one missing patch. The team validates it by checking the installed package version on the lab host. A second reported issue cannot be reproduced and is closed as a candidate false positive. The manual test confirms that administrative functions require authentication.

### Reporting

The report lists one confirmed finding with severity, evidence, and remediation. It lists the false positive with the reason it was closed. It states the limitations. The report does not claim that the production portal has the same issue.

### Remediation and retest

The patch is applied to the lab host. The team reruns the check and records the result. The finding is closed only after verification.

### Lessons for the reader

This engagement shows that testing is a process. The most important steps are authorization, validation, and retest. A scanner alone does not provide a defensible result.

## Risk management for testing programs

Testing carries its own risk. A program should manage that risk as carefully as it manages findings.

Operational disruption is the most obvious risk. Scans can overload services. Exploit attempts can crash applications. Authentication tests can lock accounts. The rules of engagement should address each of these. Use a maintenance window, a small request rate, and a stop condition.

Data exposure is a second risk. Scan output may contain version information, usernames, and configuration detail. Store it securely. Do not attach raw output to a widely distributed ticket.

Legal risk is a third. Testing a system without authorization can violate law even when the tester has good intentions. Written scope is the control.

False confidence is a fourth risk. A test covers a point in time and a defined scope. A clean report does not prove that no vulnerabilities exist. Reports should state coverage and limitations clearly.

Dependency risk is often overlooked. Testing a shared service may affect systems outside the stated scope. The team should identify upstream and downstream dependencies before testing.

People risk is real. Social engineering tests can distress employees. Legal and human resources staff should approve them. Debrief participants and provide training rather than punishment.

A program should record these risks and the controls that address them. That record makes the next test easier to authorize because reviewers can see that the process is mature.

> [!warning]+ Authorized environments only
>
> Every example in this note assumes a personal lab or an explicitly authorized engagement. Never scan or test a system belonging to another party without permission.

## Study path and next steps

Read the control assessment note in [[23-SP-800-53A-Assessments]] first. It explains how testing fits into a broader assessment method. Risk interpretation is in [[20-SP-800-30-Risk-Assessments]]. The resulting findings feed the report in [[40-Example-Security-Assessment-Report]]. Payment card testing material is in the `PCI-DSS/` directory, referenced by path text.

A useful self-check is to name five items that rules of engagement should define. The answer should include scope, objectives, methods, timing, contacts, stop condition, and limitations.

A second check is to explain why a vulnerability scan is not a risk assessment. The answer should mention that a scan finds technical weaknesses but does not determine business impact or likelihood.

A third check is to explain why findings are validated before severity is assigned. The answer should mention false positives and wasted remediation effort.

Finally, explain why a clean test report does not prove that a system is secure. A test covers a defined scope at a point in time. Limitations should be stated in the report.

## Checklist before a test begins

Use this checklist before any active test.

Confirm written authorization names the exact targets. Confirm the objectives are stated. Confirm the allowed methods are listed. Confirm the timing and maintenance window are agreed. Confirm emergency contacts are available. Confirm the stop condition is understood by everyone. Confirm that a snapshot or recovery point exists for lab systems.

Confirm that evidence storage is ready and access is restricted. Confirm that team members know how to report a suspected incident discovered during testing.

If any item is missing, postpone the test. A test without these controls is a risk to the organization and to the tester.

## One-page recap

SP 800-115 is a general guide. It does not prescribe one tool or one testing program. It describes techniques and their limits.

Document review reveals intent. Interviews reveal practice. Examination inspects artefacts. Scanning finds candidates. Penetration testing demonstrates impact. Each technique answers a different question.

Authorization comes before action. Scope, methods, timing, contacts, and a stop condition should be written. Lab testing with synthetic data is the safest way to learn.

Findings need validation. A scanner result is a candidate, not a confirmed issue. Severity should reflect organizational impact, not only technical rating.

Remediation closes the loop. A finding is not done until the fix is verified. Retesting is part of the process.

The publication is from 2008. Its principles remain useful. Modern environments need adapted techniques.

## Summary

SP 800-115 is a technical guide for security testing and assessment. It explains document review, interviews, examination, vulnerability scanning, and penetration testing. It emphasizes planning, rules of engagement, target analysis, evidence, and mitigation. Its techniques remain useful, but active testing must be authorized and carefully controlled. It is current as a final publication despite its 2008 date.

## References

- [NIST SP 800-115, Technical Guide to Information Security Testing and Assessment](https://csrc.nist.gov/pubs/sp/800/115/final) — NIST CSRC. Accessed 2026-11-27.
- [NIST SP 800-53A Rev. 5, Assessing Security and Privacy Controls](https://csrc.nist.gov/pubs/sp/800/53/a/r5/final) — NIST CSRC. Accessed 2026-11-27.
- [NIST SP 800-30 Rev. 1, Guide for Conducting Risk Assessments](https://csrc.nist.gov/pubs/sp/800/30/r1/final) — NIST CSRC. Accessed 2026-11-27.
- [NIST SP 800-42, Guideline on Network Security Testing (superseded)](https://csrc.nist.gov/pubs/sp/800/42/final) — NIST CSRC. Accessed 2026-11-27.
- [NIST CSRC Security Testing topic](https://csrc.nist.gov/topics/security-and-privacy/security-programs-and-operations) — NIST CSRC. Accessed 2026-11-27.
