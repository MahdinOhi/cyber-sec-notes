---
title: Requirements and Testing Procedures
module: Security Standards and Frameworks
category: PCI DSS
difficulty: Intermediate
tags:
  - pci-dss
  - assessment
  - testing-procedures
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - PCI DSS v4.0.1 document library
  - PCI SSC assessor programs
---

# Requirements and Testing Procedures

A standard is only useful when an organization can tell whether it meets the standard. PCI DSS solves this by pairing each outcome with testing procedures that describe how the outcome is checked. This note explains the relationship between requirements and testing procedures, the kinds of evidence assessors accept, and the results that an assessment can produce. Exact testing procedure identifiers are part of the copyrighted standard and are not reproduced here.

> [!info]+ Key idea
>
> A requirement states what must be true. A testing procedure states how an assessor checks it. Compliance evidence must show both the design of a control and its operation over time.

## Outcome, requirement, and procedure

Three words are easy to mix up. An outcome is the security condition the standard wants. A requirement is the normative statement that asks for the outcome. A testing procedure is the set of actions an assessor performs to decide whether the outcome is present.

Consider a simple example in original words. The outcome might be that traffic entering the payment environment is restricted to what the business needs. The requirement asks the entity to install and maintain network security controls. The testing procedure may ask the assessor to examine network diagrams, inspect firewall rules, and test from an untrusted network. The three parts fit together. A team that installs a firewall but cannot produce rules or diagrams has not demonstrated the outcome, even though a device exists.

Version 4 presents each requirement with a defined approach outcome and, where appropriate, a customized approach objective. Testing procedures accompany the requirement. Guidance explains intent. A reader should treat guidance as an aid and the outcome plus procedures as the basis for evidence.

## The defined approach

The defined approach is the default path. The organization implements the control described by the requirement and shows evidence through the testing procedures. Most entities use this path for most requirements. It is predictable because the expectation is written down.

The defined approach still requires interpretation. A requirement may say that configurations must be secure, but it cannot list every setting for every product. The organization chooses a baseline, documents why it is secure, applies it consistently, and handles exceptions. An assessor then judges whether the baseline and its application meet the outcome. The quality of that judgement depends on the evidence. A baseline copied from a website without review may contain settings that break the application or leave a gap.

Documentation makes the defined approach workable. A control owner, a written procedure, a configuration standard, a sample record, and a review process turn an intention into something an assessor can examine. Without them, every assessment becomes a fresh interview with whoever happens to know the system.

## The customized approach

The customized approach allows an entity to meet a requirement in a different way when it can demonstrate that the alternative achieves the stated objective. It was introduced in version 4 to support unusual environments and new technologies. It is not a shortcut. The entity must document the objective, describe the custom controls, explain why they address the risk, validate that they work, and maintain evidence. An assessor reviews that material before accepting the approach.

The customized approach differs from a compensating control. A compensating control is used when the entity cannot meet the defined requirement and proposes a different control with specific qualities, usually with a time limit. A customized approach is a planned design choice that is documented in advance. The two are compared in [[08-Compensating-Controls-and-Customized-Approach]].

## The four testing actions

Testing procedures are written as actions. Four kinds of action appear again and again.

| Action | What it means | Typical evidence |
|---|---|---|
| Examine | Inspect a document, record, configuration, or artifact | Policies, diagrams, rule exports, tickets, screenshots |
| Observe | Watch a process or control operate | A backup restore, a log review, a badge check |
| Interview | Ask personnel how a process works and record the answer | Meeting notes, named responses, role descriptions |
| Test | Perform a technical check against a system | Scan results, configuration checks, access attempts |

An assessor rarely relies on one action. A strong result usually combines a document, a technical check, and a conversation. If an interview says that firewall rules are reviewed every six months, the assessor may ask for the review records and inspect the rules themselves. If a policy says passwords must be strong, the assessor may examine configuration and test a sample account. The combination is what gives the result weight.

```mermaid
flowchart TD
  A["Requirement outcome"] --> B["Defined approach or customized objective"]
  B --> C["Identify evidence sources"]
  C --> D["Examine documents"]
  C --> E["Observe process"]
  C --> F["Interview owner"]
  C --> G["Test system"]
  D --> H["Compare with outcome"]
  E --> H
  F --> H
  G --> H
  H --> I["Record result"]
```

The diagram shows the path from an outcome to a result. Evidence from four directions converges on a comparison with the outcome. The result is not a vote. A technical test that contradicts a policy does not cancel the policy; it shows that the control is not operating as described.

## Sampling and evidence quality

An assessment cannot inspect every object. Assessors select samples. A sample may be a set of servers, a group of user accounts, a period of log data, or a number of change tickets. The sample should be representative and should include high-risk items. A sample of five servers that are all in the same cluster tells little about a separate cluster.

Evidence quality has several dimensions. It should be current, meaning that it reflects the period under review. It should be complete, meaning that it covers the whole scope of the control rather than a convenient subset. It should be attributable, meaning that a reader can tell which system, owner, and date it refers to. It should be reproducible, meaning that another person could repeat the check and get the same result. A screenshot without a timestamp and a system name is weak. An exported configuration with a file name that includes the host and date is stronger.

Evidence also needs context. A passing vulnerability scan is not proof that patching works if the scan was unauthenticated and missed half the hosts. A log review checklist with no record of follow-up is not proof that alerts are handled. An access review spreadsheet with no removals recorded may mean the review was superficial. An assessor will ask what happened as a result of the evidence, not only whether the evidence exists.

## Assessment results

A requirement result is normally recorded as one of a few states. In place means the outcome is met. Not in place means it is not. Not applicable means the requirement does not apply, with a documented reason tied to scope. A compensating control may be accepted when the defined requirement cannot be met and the alternative satisfies the criteria for such controls. Naming the exact result labels and criteria in an official report is the assessor's job. The concepts are what a learning reader needs.

A not-applicable result deserves care. A system that does not store account data may still be in scope for access control. A requirement about a technology the organization does not use may not apply, but the reason should be recorded. A blank cell in a spreadsheet is not a justification. If an acquirer later asks why a requirement was marked not applicable, the answer must be available.

A compensating control is not a permanent exemption. It should include a risk justification, a description of the alternative control, evidence that the alternative addresses the same risk, and a plan to reach the defined requirement. Assessors judge whether the alternative is strong enough. An organization that keeps the same compensating control for several cycles without progress should expect questions.

## Frequency and timing

Some controls are continuous. Others are performed on a schedule. The testing procedures state what periodicity is expected where it matters. Common patterns include daily log review, defined intervals for access reviews, periodic rule reviews, regular scanning, and scheduled tests of segmentation. The exact frequency belongs to the standard and the program rules. An organization should record its own schedule and show that it followed it.

Point-in-time evidence is a frequent weakness. A control that is checked once before an assessment may pass the check and fail the rest of the year. A better pattern is to collect evidence as a by-product of normal work. A script that checks configuration each night and writes a dated result produces a year of evidence without extra effort. A change ticket that includes a security review field produces evidence for every change. A log platform that records who reviewed alerts produces evidence of review.

> [!note]+ Build evidence while work happens
>
> The cheapest evidence is a record the team already creates. Design procedures so that the act of doing the work also produces the record an assessor needs.

## Future-dated requirements and targeted risk analysis

Version 4 introduced requirements with a future effective date so that organizations could plan. Once the date passed, those requirements became applicable where the program uses them. An organization should not treat an older checklist as proof that a future-dated item is still optional.

A targeted risk analysis is a documented method for deciding how to manage certain risks when the standard allows it. It typically records the risk, the threat, the likelihood and impact considered, the control chosen, the frequency decided, and the date of review. It is a decision record, not a waiver. The standard identifies where it may be used. A team that invents its own analysis where the standard does not allow one has not met the requirement.

## Evidence sources by system type

Different systems produce different evidence. Knowing where to look saves time during both internal review and external assessment.

Network devices produce configuration exports, rule lists, change records, and logs. A rule list should include a business justification and a last-review date. A change record should link a rule change to an approved ticket. Firewalls, routers, load balancers, and cloud security groups all fit this pattern.

Servers and endpoints produce configuration baselines, patch reports, endpoint protection status, and local logs. A baseline document should name the settings and the product versions it covers. A patch report should show missing patches and their age. A status export should show whether protection is running and current.

Applications produce code review records, dependency reports, test results, and deployment logs. A payment application should show that changes are reviewed and that production does not contain test accounts. An e-commerce application should show how scripts on the payment page are controlled.

Identity systems produce user lists, group memberships, authentication logs, and access review records. A user list should show unique identities and the date each account was last used. A review record should show what was removed, not only that a meeting occurred.

Physical systems produce badge records, visitor logs, camera retention settings, and device inspection records. A terminal inspection record should identify the device, the inspector, the date, and the result.

Service providers produce attestations, scope statements, audit reports, and contractual records. The customer should read the scope statement and keep a dated copy. An expiring attestation should trigger a request for a current one.

## Working with an assessor

A productive assessment relationship is built on clear communication. The organization should name one coordinator who owns the evidence register and schedules interviews. System owners should know in advance which requirements they will be asked about. The assessor should receive the scope document, the inventory, and the diagrams before fieldwork begins.

During interviews, answer with specifics. Instead of saying that access is reviewed regularly, give the review dates, the number of accounts examined, and an example of an account that was removed. Instead of saying that the network is segmented, describe the firewall that enforces the boundary and show a test from an outside address. Specific answers can be verified. General answers lead to more questions.

Disagreements happen. An assessor may interpret a requirement differently from the organization. The right approach is to return to the outcome and the testing procedures, then consult the official guidance and, if needed, the acquirer. A disagreement resolved with evidence is healthy. A disagreement resolved by arguing about labels is not.

After fieldwork, the organization should read the draft report carefully. Check that scope is stated correctly and that each finding refers to the right system. A finding based on a wrong sample can be corrected with better evidence. Confirm that remediated items are recorded with dates. The final report and attestation become part of the program record.

## An illustrative assessment timeline

A typical cycle has four phases. In the preparation phase, the organization confirms scope, refreshes diagrams, and collects evidence. This phase takes the longest when records are scattered. In the fieldwork phase, the assessor interviews owners, examines artifacts, and performs technical tests. Questions usually focus on gaps between documents and reality. In the reporting phase, findings are written and the entity has an opportunity to provide additional evidence. In the remediation phase, gaps are fixed and tracked to closure.

An internal program can mirror the same phases on a shorter cycle. A quarterly mini-review checks evidence freshness and outstanding tickets. A yearly internal assessment covers every requirement. The external assessment then validates work that is already familiar to the team. This approach turns compliance from an annual emergency into a routine process.

The timeline also shows why point-in-time fixes are weak. Evidence gathered only in the preparation phase may not represent the rest of the year. Automated checks, dated tickets, and routine reviews spread evidence across the cycle. That pattern is more credible and less expensive.

## Worked example: a synthetic control register

Purpose: demonstrate how to summarize control status across requirements. Prerequisites: Python 3.8 or later. Installation: no third-party packages. Dependencies: the standard library. All records are invented.

```python
CONTROLS = [
    {"req": 1, "control": "firewall rule review", "status": "in place", "age_days": 40},
    {"req": 2, "control": "hardening baseline", "status": "in place", "age_days": 95},
    {"req": 3, "control": "stored data encryption", "status": "not in place", "age_days": 12},
    {"req": 10, "control": "daily log review", "status": "in place", "age_days": 2},
    {"req": 11, "control": "segmentation test", "status": "in place", "age_days": 420}
]

def summary(controls):
    counts = {}
    for item in controls:
        counts[item["status"]] = counts.get(item["status"], 0) + 1
    stale = [item["control"] for item in controls if item["age_days"] > 365]
    return counts, stale

if __name__ == "__main__":
    counts, stale = summary(CONTROLS)
    print("status counts:", counts)
    print("stale evidence:", ", ".join(stale) if stale else "none")
```

Explanation: the register is a list of dictionaries. The function counts results by status and flags evidence older than a synthetic one-year threshold. In a production register, the threshold would come from the applicable testing procedure rather than a hard-coded value.

Execution: save as `control_register.py` and run `python control_register.py`. Expected output format: one line with a dictionary of counts and one line listing stale evidence. Error handling: a missing status field would raise a key error, so a production script should validate input. Security considerations: the script prints only labels and numbers. Limitations: a count does not measure control quality, and the threshold is illustrative. Testing method: add a synthetic control with age greater than the threshold and confirm that it appears in the stale list. Code validation status: NOT_TESTED.

## Building an internal testing program

A mature organization does not wait for an assessor to find gaps. It runs its own testing cycle. The cycle begins with a mapping of requirements to systems and owners. Each owner records the evidence source for each applicable control. A scheduler triggers collection. A reviewer checks exceptions. Remediation tickets are opened for gaps. The results are presented to management on a regular cadence.

Automation helps with technical checks but not with judgement. A script can confirm that a firewall rule exists. It cannot decide whether the rule is justified. A script can confirm that logs are retained. It cannot decide whether the review of those logs is meaningful. The best programs automate collection and reserve human attention for interpretation.

Internal testing should use the same language as the assessment. Record the outcome, the evidence, the result, and the owner. When an external assessor arrives, the conversation starts from a shared register rather than from scratch. That reduces cost and improves accuracy.

## Common findings and remediation

Common findings include evidence that is too old, samples that do not cover the whole scope, policies that contradict configuration, interviews that reveal a process no document describes, and not-applicable labels with no reason. Another pattern is a control that operates only in one environment, such as production but not in a disaster recovery site.

Remediation follows the gap. Update the schedule and collect fresh evidence. Widen the sample. Reconcile policy with configuration by changing whichever is wrong. Document the process that people actually follow, then improve it. Add justification to not-applicable entries. Test the control in every environment where it applies. Record the completion date and re-check at the next internal cycle.

## Reconciling documents with reality

Assessment preparation is largely a reconciliation exercise. The policy says one thing, the configuration shows another, and the interview reveals a third. A mature program resolves these differences before an assessor arrives. A weak program discovers them during fieldwork.

Start with the inventory. Compare it with discovery results and with the diagrams. Then compare each requirement with the artifacts that claim to satisfy it. Ask what the artifact proves and whether it covers the whole scope. A sample export from one host does not prove a control across twenty hosts. A review record from one month does not prove a yearly process.

Interviews are the best reconciliation tool. Ask a system owner to describe what they do, then ask to see the record that shows it. If the description and the record agree, the control is likely real. If they disagree, find out which is wrong. Often the process changed and the document did not. Fix the document and keep the improved process.

Reconciliation also finds hidden controls. A team may have built a useful check that never made it into the evidence register. Adding it turns informal practice into evidence. Conversely, it finds artifacts that no longer correspond to any live system. Remove those, because an assessor who samples a dead system will find nothing.

## Questions readers often ask

Can a policy be used as evidence by itself? Rarely. A policy shows design intent. An assessor also wants proof that the control operates. Pair the policy with configuration, records, and a sample result.

Is an interview answer evidence? It is one form of evidence, but it is weak on its own. An answer is strongest when supported by an artifact or a technical test. An organization should be able to point to the record behind every answer.

What happens when a test fails? The result is recorded, and the organization remediates. A failed technical check does not invalidate the whole assessment. It becomes a finding with an owner and a date. Providing a fix and re-testing is the normal path.

Does automation replace the assessor? No. Automation collects and checks. The assessor interprets whether the evidence meets the outcome. A script can prove that a setting exists, but a person decides whether the setting is appropriate.

Why does the same control appear under several requirements? Because controls serve multiple goals. Encryption protects stored data and data in transit. Access control supports both logical and physical objectives. Evidence can be reused, but it should be referenced clearly for each requirement.

## Related notes

- [[04-PCI-DSS-v4.0.1-Architecture]] for the structure of a requirement.
- [[07-Compliance-Validation]] for the artifacts an assessment produces.
- [[08-Compensating-Controls-and-Customized-Approach]] for alternative paths.
- [[36-Compliance-Evidence-Inventory]] for evidence management practice.

## Limitations of this note

This note explains testing concepts in original words. It does not reproduce testing procedure text, identifiers, or result labels from the standard. The exact procedure for a requirement, the applicable sample sizes, and the expected frequencies belong to the official document and to the assessor's methodology.

The illustrative frequencies and thresholds in the examples are learning devices. They are not claims about a required interval. An organization should read the current standard and its program rules before setting a schedule. An assessor's sample selection is also a professional judgement that cannot be reduced to a fixed number in a note.

## References

- [PCI SSC Document Library](https://www.pcisecuritystandards.org/document_library/) — PCI Security Standards Council. Accessed 2026-11-27.
- [PCI Data Security Standard](https://www.pcisecuritystandards.org/standards/pci-dss/) — PCI Security Standards Council. Accessed 2026-11-27.
- [Qualified Security Assessors](https://www.pcisecuritystandards.org/assessors_and_solutions/qualified_security_assessors) — PCI Security Standards Council. Accessed 2026-11-27.
- [Internal Security Assessors](https://www.pcisecuritystandards.org/program_training_and_qualification/internal_security_assessor_certification/) — PCI Security Standards Council. Accessed 2026-11-27.
- [Approved Scanning Vendors](https://www.pcisecuritystandards.org/assessors_and_solutions/approved_scanning_vendors) — PCI Security Standards Council. Accessed 2026-11-27.
- [PCI SSC Glossary](https://www.pcisecuritystandards.org/glossary/) — PCI Security Standards Council. Accessed 2026-11-27.
