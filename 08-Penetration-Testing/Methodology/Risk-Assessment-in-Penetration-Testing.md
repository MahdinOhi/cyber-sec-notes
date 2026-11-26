---
title: Risk Assessment in Penetration Testing
aliases:
  - PT Risk Assessment
  - Risk Rating in Testing
tags:
  - penetration-testing
  - methodology
  - lifecycle
type: concept
status: reviewed
created: 2026-11-26
updated: 2026-11-26
category: Methodology
difficulty: intermediate
---

# Risk Assessment in Penetration Testing

> [!info]+ Key idea
>
> Risk assessment turns technical findings into business meaning. The tester combines severity, exploitability, and context to decide which findings matter most. CVSS v4.0 provides a standardized severity score, and threat intelligence adds likelihood.

> [!warning]+ Authorization boundary
>
> Risk ratings are judgments based on evidence. Do not inflate severity to impress a client, and do not claim business impact you did not observe. Keep every rating traceable to evidence from authorized testing.

---

## 1. Definition and purpose

Risk is the chance that a threat will exploit a vulnerability and cause harm, combined with the size of that harm. Risk assessment is the process of estimating that chance and that harm.

In penetration testing, risk assessment answers two questions: how severe is the weakness in technical terms, and how much does it matter to this business? A tester provides both. The business makes the final decision about what to fix first.

> [!note+] Terminology
>
> Severity is a technical measure of a flaw. Risk adds business context, such as asset value and legal duties. A severe flaw on an isolated lab machine may carry low business risk. These terms are defined in [[Introduction-to-Penetration-Testing]].

---

## 2. Why this phase exists

Findings need order. A report with twenty unranked findings gives the client no guidance. Risk assessment creates a priority order that supports decisions.

It also prevents miscommunication. A technical score alone can mislead. A high score on a system with no sensitive data may be less urgent than a medium score on a critical database. Assessment adds the context a score lacks.

A third reason is consistency. A standardized method such as CVSS makes ratings comparable across testers and engagements.

---

## 3. CVSS v4.0 essentials

The Common Vulnerability Scoring System version 4.0 (CVSS v4.0) is the current standard from FIRST. A tester must use current nomenclature.

Score combinations in CVSS v4.0:

- CVSS-B: Base score only.
- CVSS-BT: Base plus Threat metrics.
- CVSS-BE: Base plus Environmental metrics.
- CVSS-BTE: Base plus Threat and Environmental metrics.

Important changes in v4.0 compared with v3.1:

- A new Base metric called Attack Requirements (AT) was added.
- User Interaction has two values: Passive (P) and Active (A).
- Scope is retired. It is no longer a metric.
- Impact is split into Vulnerable System metrics (VC, VI, VA) and Subsequent Systems metrics (SC, SI, SA).
- The Temporal metric group is now called Threat.
- Remediation Level and Report Confidence were retired.
- Exploit Code Maturity became Exploit Maturity (E).
- Supplemental metrics were added: Safety (S), Automatable (A), Recovery (R), Value Density (V), Vulnerability Response Effort (RE), and Provider Urgency (U).

> [!important]+ Use current names
>
> Do not write "Scope: Changed" in a CVSS v4.0 vector. Scope does not exist in v4.0. Do not use "Temporal" as a group name; use Threat. These errors signal outdated knowledge.

---

## 4. Inputs, outputs, and decision points

Inputs: validated findings, evidence, asset value information, threat intelligence, and the business context from pre-engagement.
Outputs: a severity score per finding, a risk narrative, and a prioritized list.
Decision points:

- Which CVSS combination fits the engagement?
- Which environmental metrics apply?
- Does threat intelligence raise the likelihood?
- What is the business impact in plain language?
- Should two findings be combined into one risk?

Dependencies: validated findings and business context. Completion: each finding has a score, a rationale, and a business impact statement.

```mermaid
flowchart TD
  A["Validated finding"] --> B["Assign CVSS v4.0 Base"]
  B --> C["Add Threat metrics"]
  C --> D["Add Environmental metrics"]
  D --> E["Consult KEV and EPSS"]
  E --> F["Write business impact"]
  F --> G["Prioritized finding list"]
```

The diagram shows a flow from a finding to a prioritized list. Threat and environmental metrics refine the base score.

---

## 5. Depth level 1: fundamentals in practice

A beginner can rate a simple lab finding.

Scenario: a lab web application allows an unauthenticated user to read a test record by changing an identifier.

Step 1, describe the technical facts: no authentication required, network reachable, confidentiality impact on lab test data.

Step 2, assign a CVSS v4.0 Base vector. A simplified illustrative vector might use network attack vector, low attack complexity, no privileges required, passive user interaction, and low impact on the vulnerable system. The exact vector must be calculated with the official calculator.

Step 3, add threat context. Is the flaw type in CISA KEV? Does EPSS suggest likely exploitation? These sources add likelihood but do not prove impact in this lab.

Step 4, write business impact: an attacker who can reach the application could read records belonging to other users. In this lab the records are test data, so business impact is limited; in production the impact would depend on the data involved.

Step 5, assign a priority and explain it.

> [!important]+ Use the official calculator
>
> Do not compute CVSS scores by hand in a report. Use the FIRST calculator. The vector shown here is illustrative, not a calculated result.

---

## 6. Depth level 2: core theory

Several ideas support risk assessment.

Likelihood. How probable is exploitation? Factors include reachability, exploit availability, and threat actor interest. CISA KEV and EPSS inform likelihood.

Impact. What happens if exploitation succeeds? Impacts include loss of confidentiality, integrity, and availability, plus business effects such as fines and reputation damage.

Asset value. A finding on a critical asset matters more than the same finding on a test machine. Asset value comes from the client.

Control context. Existing controls may reduce risk. A vulnerable service behind strong segmentation is less exposed.

Aggregation. Several low findings may combine into a high risk. The tester records the chain.

Uncertainty. A tester should state what is not known. Honest uncertainty is better than false precision.

---

## 7. Depth level 3: technical internals

CVSS v4.0 internals matter for accuracy.

Base metrics describe intrinsic properties. They include attack vector, attack complexity, attack requirements, privileges required, user interaction, and the impact metrics for vulnerable and subsequent systems.

Attack Requirements (AT) is new in v4.0. It captures conditions beyond attacker control that must be present. This refines the old scope concept without using scope.

User Interaction values are Passive (P) and Active (A). Passive means the user's involvement does not grant additional control. Active means the user must do something specific.

Impact splits into Vulnerable System (VC, VI, VA) and Subsequent Systems (SC, SI, SA). This captures effects beyond the vulnerable component without the retired Scope metric.

Threat metrics replace Temporal. Exploit Maturity (E) replaces Exploit Code Maturity. Remediation Level and Report Confidence are retired.

Environmental metrics let the client adjust for their context, such as asset value and controls.

Supplemental metrics provide extra context without changing the score: Safety (S), Automatable (A), Recovery (R), Value Density (V), Vulnerability Response Effort (RE), and Provider Urgency (U).

CISA KEV is an authoritative catalog of vulnerabilities exploited in the wild. Its entry count changes daily, so never quote a fixed count. EPSS predicts exploitation probability. Both are maintained by trusted sources and accessed via feeds or web interfaces.

---

## 8. Depth level 4: practical implementation in a lab

Exercise: rate one lab finding with a structured record.

Step 1, gather facts from the evidence set. Use [[Evidence-Collection]].

Step 2, build a rating record:

```yaml
finding: lab_idor
cvss_version: 4.0
score_type: CVSS-BTE
base_vector_illustrative: "CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:P/VC:L/VI:N/VA:N"
threat_context: "no KEV entry claimed; EPSS not checked for this lab example"
environmental_note: "lab test data only, no production impact"
business_impact: "unauthenticated read of test records; production impact would depend on data"
priority: medium
validation: NOT_TESTED_ILLUSTRATIVE
```

Objective: make the rating traceable. Structure: version, score type, vector, context, and impact. Expected output: a YAML record. Interpretation: the reader can see how the rating was derived. Limitation: the vector is illustrative and must be calculated with the official calculator. Defensive relevance: structured ratings support remediation tracking.

Step 3, check the vector against the official calculator and correct it.

Step 4, review the KEV catalog and EPSS only if the finding maps to a public CVE. Do not invent a CVE.

---

## 9. Depth level 5: advanced practice

At an advanced level, risk assessment is programmatic.

Organizations combine CVSS with asset criticality and threat intelligence in a risk model. A common approach multiplies likelihood by impact and adjusts for controls.

Vulnerability prioritization uses KEV and EPSS to focus remediation. A high CVSS score with low exploitation probability may wait; a moderate score in KEV may be urgent.

Aggregate risk considers the whole assessment. Ten medium findings on one system may indicate a systemic design problem. The report should describe the pattern, not only the items.

Retesting updates risk. A fixed finding moves to closed. A partial fix keeps residual risk. See [[Retesting-and-Remediation-Verification]].

Communication matters. An executive summary should use business language, not vectors. The technical appendix carries the detailed scores.

---

## 10. Common mistakes, decision points, and completion criteria

Common mistakes:

- Using CVSS v3.1 terms in a v4.0 vector.
- Including Scope in a v4.0 score.
- Claiming a KEV entry without checking the catalog.
- Quoting a fixed KEV count that changes daily.
- Treating severity as business risk.
- Inflating scores to make a report look impressive.

Decision points:

- Which CVSS combination to use?
- Which environmental metrics apply?
- Does threat intelligence change priority?
- What is the business impact in plain language?

Completion criteria for this note:

1. List the four CVSS v4.0 score combinations.
2. Name Attack Requirements and explain it.
3. State what changed from v3.1 to v4.0.
4. Rate one lab finding with a traceable record.

---

## 11. Connection to Module 01

This note is part of phase 9 of [[Penetration-Testing-Lifecycle]]. It feeds [[Reporting-in-Penetration-Testing]] and [[Retesting-and-Remediation-Verification]]. It relates to [[Vulnerability-Discovery]] and [[Threat-Modeling-for-Penetration-Testers]]. Full CVSS depth is in Module 05 (`Vulnerability-Analysis/`).

---

## References

- [FIRST CVSS v4.0 Specification](https://www.first.org/cvss/v4.0/) — FIRST, 2023. Accessed 2026-11-26.
- [FIRST CVSS v4.0 Calculator](https://www.first.org/cvss/calculator/4.0) — FIRST. Accessed 2026-11-26.
- [CISA Known Exploited Vulnerabilities Catalog](https://www.cisa.gov/known-exploited-vulnerabilities-catalog) — CISA. Accessed 2026-11-26.
- [FIRST EPSS](https://www.first.org/epss/) — FIRST. Accessed 2026-11-26.
- [NIST Special Publication 800-30, Guide for Conducting Risk Assessments](https://csrc.nist.gov/pubs/sp/800/30/r1/final) — NIST. Accessed 2026-11-26.
- [OWASP Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/) — OWASP. Accessed 2026-11-26.
