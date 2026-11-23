---
title: Security Assessment Fundamentals
aliases:
  - Security Assessment
  - Audit Review Test Assessment
tags:
  - system-security
  - fundamentals
  - assessment
type: concept
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# Security Assessment Fundamentals

> [!info]+ Key idea
>
> A security assessment is a disciplined evaluation of whether controls exist and actually work. Its value comes from a clear scope, usable evidence, independent judgment, and a report that states exactly what was and was not verified.

## Why assessment is its own discipline

Implementing a control and proving it works are different activities. A firewall rule can be present but ineffective; a policy can be approved but unknown; an EDR agent can be installed but disabled. Assessment closes the gap between claim and reality.

Assessment also supports authorisation: before a system goes live, someone must decide whether its residual risk is acceptable. That decision should rest on evidence, not on reassurance. [[Security-Lifecycle]] places assessment at a gate between implementation and operation, and repeats it throughout operation.

> [!note+] Assessment versus monitoring
>
> Monitoring is continuous observation; assessment is a bounded, planned evaluation with a defined scope and report. Monitoring produces alerts; assessment produces findings and a conclusion. They support each other.

## Four related activities

The words are often used loosely. Keeping them distinct helps you choose the right method and describe the work accurately.

### Audit

An audit is a systematic, independent examination of records, processes, and controls against defined criteria. It is usually formal, planned, and performed by an independent party, and it produces findings and an opinion. An audit might examine whether quarterly access reviews actually happened, using meeting records and ticket history as evidence.

The defining feature is independence and the weight of the conclusion. Internal audits can be performed by a separate team inside the organisation; external audits by a third party.

### Review

A review is an evaluation of an artefact or design by people who read and question it. Common forms include policy review, architecture review, design review, and code review. A review is usually less formal than an audit and does not necessarily produce a formal opinion.

Reviews are strongest early in the lifecycle, when findings are cheap to fix. [[Security-Lifecycle]] and [[Threat-Modeling-Fundamentals]] both rely on them.

### Test

A test is an exercise performed to produce evidence of behaviour. A control test attempts the action the control is meant to block or allow and records the result. Testing can be manual (run a command and inspect output) or automated (a compliance scanner checks hundreds of settings).

For example, testing the "root login disabled" control means attempting a root login over SSH in a lab and confirming rejection — not merely reading the configuration file. [[Complete-Mediation]] and [[Fail-Safe-Defaults]] both depend on this habit.

### Assessment

Assessment is the broad umbrella: a systematic evaluation of a system and its controls against criteria, usually combining examination of documents, interviews, and technical tests. NIST SP 800-53A Rev. 5 defines a methodology for assessing security and privacy controls with three methods: examine, interview, and test.

An assessment may support an audit, feed an authorisation decision, or simply identify improvements. Its output is an assessment report with evidence and findings.

| Activity | Main question | Typical method | Output |
|---|---|---|---|
| Review | Does this artefact make sense? | Reading and discussion | Comments and recommendations |
| Test | Does this control behave as claimed? | Exercise and observation | Pass/fail evidence |
| Assessment | Do the controls satisfy the criteria? | Examine, interview, test | Findings and conclusion |
| Audit | Is the organisation conforming, independently verified? | Formal examination | Findings and opinion |

Two related activities deserve mention. A vulnerability scan is an automated test that detects known weaknesses; Module 5 covers it. A penetration test is an authorised simulated attack that explores how weaknesses combine; it is a test method, not a substitute for assessment, and is valid only with written authorisation and a defined scope.

## The assessment process

```mermaid
flowchart TD
    A["Define scope and criteria"] --> B["Build an assessment plan"]
    B --> C["Collect evidence: examine, interview, test"]
    C --> D["Analyse findings against criteria"]
    D --> E["Rate findings and determine residual risk"]
    E --> F["Report to stakeholders"]
    F --> G["Track remediation and retest"]
    G -->|"change or new cycle"| A
```

### Scope

Scope states exactly what is in and out of the assessment: which hosts, applications, network segments, controls, time period, and location. It also states constraints — for example, that no destructive tests are allowed on production, or that testing occurs only in a lab clone.

Poor scope is the most common source of misleading results. "Assess the server" leaves open whether the operating system, applications, configuration, physical environment, and procedures are included. A good scope is specific enough that two assessors would examine the same things.

Scope also has an ethical dimension. All testing must be authorised, and the assessor must stay inside the boundary. [[Introduction-to-System-Security]] states the lab-only rule for this series.

### Criteria

Criteria are the standards against which evidence is judged: policy and standards from [[Security-Policies-and-Procedures]], selected controls from [[Security-Controls]], baselines such as CIS Benchmarks, and regulatory requirements. Without criteria, a finding is just an opinion.

Each criterion should be measurable. "Administrative access requires MFA" can be assessed; "access should be reasonable" cannot.

### Evidence

NIST SP 800-53A groups assessment methods into three types.

- Examine: inspect documents, configurations, logs, and records. For a technical control, this includes reading the effective configuration rather than the source file.
- Interview: ask people how the process works and what they actually do. This reveals the difference between written procedure and practice.
- Test: exercise the control and observe the result.

Good evidence is relevant, complete, and attributable: it says what was checked, when, by whom, on which system, with what tool or command, and what result was observed. [[Accountability]] and [[Integrity]] apply to the evidence itself — if the assessor cannot show where a result came from, it is weak evidence.

A small evidence-collection example on Ubuntu 24.04 shows the expected format:

```bash
# Evidence item EV-07: effective SSH settings
# Host: lab-web-01 | Date: 2026-11-23 | Collector: assessor
sshd -T | grep -Ei 'permitrootlogin|passwordauthentication'
# Example output (illustrative)
# permitrootlogin no
# passwordauthentication no

# Evidence item EV-08: privileged group membership
getent group sudo
# Example output (illustrative)
# sudo:x:27:labuser
```

Each block records the command, the system, the date, and the output. In a real report, the raw output would be attached or referenced by file name. Never invent or tidy output: illustrative results must be labelled as such, as required by the series style rules.

### Findings and rating

A finding is a statement that a criterion is not met, supported by evidence. Findings are usually rated by severity, using likelihood and impact from [[Threat-Vulnerability-Risk-and-Exploit]]. A missing patch on an internet-facing service is more severe than the same patch on an isolated lab host.

Each finding should include the condition observed, the criterion it violates, the evidence, the risk, a recommended fix, and an owner. Avoid combining several unrelated issues into one finding, because that complicates tracking.

### Reporting and retesting

A report includes scope, criteria, method, assessor identity, evidence summary, findings with ratings, positive observations, residual risk, and limitations. Limitations matter: "wireless security was not in scope" or "testing was performed against a lab clone, not production" must be stated plainly so the reader does not over-trust the conclusion.

Remediation is tracked to closure, and critical findings should be retested. A fix that was deployed but not verified is an unfinished fix — the central rule of this series.

## Assessor independence

Independence is what separates an assessment from a self-check. An assessor who built or operates the control has an incentive, often unconscious, to interpret evidence favourably. Independence can be achieved by a separate internal team, an external firm, or a clearly separated role within the same team.

Full independence is not always possible in a small organisation. When it is not, compensate with transparency: record who performed the assessment, who reviewed it, and how conflicts were managed. The goal is credible evidence, not a theatrical distance from the system.

Independence also applies to tools. A scanner configured by the team being assessed may skip checks. Assessment plans should specify tool settings and allow the reviewing party to see them.

> [!important]+ Independence is about judgment, not hostility
>
> An independent assessor is not an adversary. The role is to produce a reliable answer to a specific question, even when the answer is uncomfortable.

## Practical lab exercise

In an authorised lab, assess one control — "root login over SSH is disabled" — using all three methods:

1. Examine: read the effective configuration with `sshd -T | grep -i permitrootlogin`.
2. Interview: ask the system owner how the setting is enforced and how a change would be approved.
3. Test: from another lab host, attempt `ssh root@192.168.56.10` with a dummy key and record the rejection. Only do this against your own VM.

Record each result as an evidence item, compare against the criterion, and write one finding or a positive observation. Then repeat after deliberately changing the setting to `permitrootlogin yes` in the lab: the test should now fail, showing that the test actually detects the condition. That last step is called validating the test, and it is often skipped.

## Common mistakes

- Starting work before scope and criteria are agreed.
- Testing only what is easy, such as configuration files, and calling the system compliant.
- Reporting a tool's raw output as a finding without analysis.
- Omitting limitations, so readers assume broader coverage than was performed.
- Using one person as implementer, assessor, and approver without compensating controls.
- Never retesting after remediation.
- Scanning systems outside the authorised scope.

## Advanced considerations

Continuous controls monitoring automates part of assessment by evaluating controls repeatedly and flagging drift. It strengthens evidence freshness but does not replace human judgment about design and process. [[Configuration-Drift]] and [[Security-Baseline-Validation]] cover the technical side in Module 2.

Assessment data can be standardised using formats such as OSCAL (Open Security Controls Assessment Language), which NIST supports alongside SP 800-53A. Standardised formats allow results to be compared across systems and time.

Sampling is necessary in large environments. Rather than examining every host, assessors choose a representative sample. The sample must be justified and documented, and findings must not be generalised beyond it without care.

Finally, assessment has a human dimension. Interviews conducted with blame in mind produce guarded answers. A constructive approach yields better information and better fixes, while still reporting failures honestly.

## Summary

Assessment verifies that controls exist and work. Distinguish review, test, assessment, and audit; define scope and criteria before collecting evidence; use examine, interview, and test methods; record attributable evidence; rate findings with the risk vocabulary from this module; and report limitations honestly. Independent judgment and retesting are what turn results into trustworthy assurance.

## References

- [NIST SP 800-53A Rev. 5: Assessing Security and Privacy Controls in Information Systems and Organizations](https://doi.org/10.6028/NIST.SP.800-53Ar5) — National Institute of Standards and Technology, January 2022; minor release 5.2.0, August 2025. Accessed 2026-11-23.
- [NIST SP 800-53 Rev. 5: Security and Privacy Controls for Information Systems and Organizations](https://doi.org/10.6028/NIST.SP.800-53r5) — National Institute of Standards and Technology, 2020, updated 2022. Accessed 2026-11-23.
- [NIST SP 800-37 Rev. 2: Risk Management Framework for Information Systems and Organizations](https://doi.org/10.6028/NIST.SP.800-37r2) — National Institute of Standards and Technology, December 2018. Accessed 2026-11-23.
- [NIST SP 800-115: Technical Guide to Information Security Testing and Assessment](https://doi.org/10.6028/NIST.SP.800-115) — National Institute of Standards and Technology, September 2008. Accessed 2026-11-23.
- [NIST Cybersecurity Framework 2.0](https://www.nist.gov/cyberframework) — National Institute of Standards and Technology, February 2024. Accessed 2026-11-23.
- [CIS Benchmarks](https://www.cisecurity.org/cis-benchmarks) — Center for Internet Security, current. Accessed 2026-11-23.
