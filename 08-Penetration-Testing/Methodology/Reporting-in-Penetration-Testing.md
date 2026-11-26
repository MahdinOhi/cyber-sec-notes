---
title: Reporting in Penetration Testing
aliases:
  - PT Reporting
  - Penetration Test Report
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

# Reporting in Penetration Testing

> [!info]+ Key idea
>
> The report is the main deliverable of a penetration test. It turns evidence and ratings into clear findings, business impact, and actionable fixes for both executives and technical staff. Every claim must be accurate, reproducible, and supported by evidence.

> [!warning]+ Authorization boundary
>
> Reports must not expose real personal data, secrets, or third-party information. Use fictional or lab data in examples. Follow the client's handling and distribution rules.

---

## 1. Definition and purpose

A penetration test report is a structured document that describes what was tested, what was found, what it means, and what to do next. It is the product the client keeps.

The purpose is communication. Technical teams need detail to fix issues. Executives need a summary to make decisions. Auditors need evidence that testing occurred. A good report serves all three without confusing them.

> [!note+] Detailed coverage
>
> Module 09 (`Reporting/`) covers report sections, finding structure, templates, and peer review in depth. This note explains reporting as a lifecycle phase and the standards a good report must meet.

---

## 2. Why this phase exists

Technical work has no lasting value if it is not communicated. A finding that is not written down cannot be fixed. A finding without evidence can be disputed. A finding without business impact may be ignored.

Reporting also creates a baseline. A future retest compares against the original report. A trend across reports shows whether security is improving.

A third reason is accountability. The report records scope, limitations, and actions. It shows what was and was not tested, which protects both the tester and the client.

---

## 3. Report structure

A typical report contains the following sections:

1. Title and document control: version, date, author, and classification.
2. Executive summary: a short, business-focused overview for leadership.
3. Scope and methodology: what was tested, the type, and the limitations.
4. Risk summary: counts by severity and the prioritized list.
5. Findings: detailed items with evidence, impact, and remediation.
6. Positive observations: controls that worked.
7. Appendices: tools, evidence index, and references.

Each finding contains:

- A clear title.
- Severity and CVSS v4.0 rating with rationale.
- Affected asset or component.
- Preconditions and steps to reproduce.
- Evidence reference.
- Technical impact and business impact.
- Root cause where known.
- Remediation guidance.
- References to standards or advisories.

```mermaid
flowchart TD
  A["Verified findings and evidence"] --> B["Draft reproducing steps"]
  B --> C["Write impact and root cause"]
  C --> D["Assign severity and business context"]
  D --> E["Write remediation"]
  E --> F["Peer review"]
  F --> G["Deliver report"]
  G --> H["Retest input"]
```

The diagram shows peer review before delivery. A second reader catches errors the author misses.

---

## 4. Inputs, outputs, and decision points

Inputs: findings, evidence, ratings, scope, and limitations.
Outputs: a delivered report and a summary presentation.
Decision points:

- How much detail belongs in the executive summary?
- Which evidence goes in the main body versus an appendix?
- How are limitations stated?
- Which findings are combined or split?
- Is peer review complete?

Dependencies: evidence collection and risk assessment. Completion: the report is reviewed, delivered, and accepted.

---

## 5. Depth level 1: fundamentals in practice

A beginner can write a short lab finding.

Example finding structure in Markdown:

```text
### Finding 1: Test record readable by changing an identifier

Severity: Medium (illustrative lab rating)
Affected asset: 192.168.210.10, lab application

Steps to reproduce:
1. Log in with standard test account A.
2. Request /profile?id=1002.
3. Observe that account B's test record is returned.

Evidence: evidence/finding_01/ (request and response captured)

Technical impact: object ownership is not enforced.
Business impact: in production, this could expose user records.
In this lab, only test data was accessed.

Remediation: enforce ownership checks on the server for every
object request. Do not rely on client-side identifiers alone.

References: OWASP Web Security Testing Guide, OWASP Top 10 2025.
```

Objective: a complete, reproducible item. Structure: title, severity, asset, steps, evidence, impact, remediation, references. Expected output: a finding a reader can repeat. Limitation: the example is fictional and illustrative. Defensive relevance: the remediation is actionable.

---

## 6. Depth level 2: core theory

Reporting rests on several principles.

Accuracy. State only what was observed. Mark assumptions clearly.

Reproducibility. Another person should be able to follow the steps. Include the exact commands or requests where useful.

Evidence-based. Every claim links to evidence. An unsupported claim weakens the whole report.

Business focus. Explain impact in terms the business understands: data exposure, service disruption, compliance, and cost.

Actionability. Recommend fixes that a team can implement. A vague recommendation such as "improve security" is useless.

Audience separation. Executives read the summary. Technicians read the findings. Do not mix deep technical detail into the executive summary.

Limitations. State what was not tested. A report that implies full coverage without testing it is misleading.

---

## 7. Depth level 3: technical internals

Several internals matter in a report.

CVSS vectors. Use CVSS v4.0 nomenclature. Name the score combination used: CVSS-B, CVSS-BT, CVSS-BE, or CVSS-BTE. Include the vector string in the technical appendix.

Root cause. Where possible, explain why the flaw exists: a missing check, a wrong configuration, or a design choice. Root cause turns a symptom into a fixable problem.

Chaining. If two findings combine into a larger risk, describe the chain. The combined risk may be the most important item in the report.

Evidence references. Link each finding to a file or screenshot identifier. Keep the evidence set organized.

Standard mapping. Map findings to OWASP Top 10 2025, OWASP API Security Top 10 2023, CWE, or MITRE ATT&CK where relevant. This helps clients track issues against known frameworks.

Severity versus risk. Keep the technical score separate from the business impact statement. The score is comparable; the impact is specific.

---

## 8. Depth level 4: practical implementation in a lab

Exercise: write a report from a lab test.

Step 1, collect findings and evidence from the earlier phases. Use [[Evidence-Collection]].

Step 2, organize the report skeleton:

```text
1. Document control
2. Executive summary
3. Scope and methodology
4. Limitations
5. Risk summary
6. Findings
7. Positive observations
8. Appendices: evidence index, tools, references
```

Step 3, write one finding in full using the structure above.

Step 4, write a two-paragraph executive summary. Use business language and avoid jargon.

Step 5, perform a self-review with a checklist:

```yaml
report_checks:
  - single_clear_title: true
  - scope_stated: true
  - limitations_stated: true
  - evidence_linked: true
  - severity_current_cvss: true
  - remediation_actionable: true
  - no_real_personal_data: true
```

Objective: catch gaps before delivery. Expected output: a checked report. Limitation: self-review is weaker than peer review. Defensive relevance: accuracy supports remediation.

---

## 9. Depth level 5: advanced practice

At an advanced level, reporting becomes a program.

Templates standardize structure across engagements. Module 09 provides nine reusable templates. A tester fills the fictional examples and adapts them to each client.

Peer review is mandatory. A second tester checks accuracy, reproducibility, and tone. Findings are returned to the author for correction when needed.

Executive debriefs present the report in person. A tester explains the top risks and answers questions. The conversation often reveals business context that changes priorities.

Responsible disclosure applies when a finding affects a third party. The tester follows an agreed process and avoids public disclosure without permission.

Metrics track report quality over time: findings per engagement, acceptance rate, and retest pass rate. These metrics improve the process.

---

## 10. Common mistakes, decision points, and completion criteria

Common mistakes:

- Writing findings that cannot be reproduced.
- Including real personal data or secrets.
- Omitting limitations.
- Mixing executive and technical detail.
- Using outdated CVSS terms.
- Giving vague remediation advice.
- Delivering without peer review.

Decision points:

- What belongs in the summary?
- How are limitations phrased?
- Which findings are combined?
- Is the report ready for delivery?

Completion criteria for this note:

1. Name the main report sections.
2. List the parts of a finding.
3. Write one complete lab finding.
4. Explain why limitations matter.

---

## 11. Connection to Module 01

This note is part of phase 9 of [[Penetration-Testing-Lifecycle]]. It follows [[Evidence-Collection]] and [[Risk-Assessment-in-Penetration-Testing]]. It precedes [[Retesting-and-Remediation-Verification]]. It relates to [[Professional-Ethics-and-Legal-Responsibilities]] and [[Phase-Completion-Criteria]]. Full templates are in Module 09 (`Reporting/`).

---

## References

- [NIST Special Publication 800-115, Technical Guide to Information Security Testing and Assessment](https://csrc.nist.gov/pubs/sp/800/115/final) — NIST, 2008. Accessed 2026-11-26.
- [FIRST CVSS v4.0](https://www.first.org/cvss/v4.0/) — FIRST, 2023. Accessed 2026-11-26.
- [OWASP Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/) — OWASP. Accessed 2026-11-26.
- [Penetration Testing Execution Standard](https://www.pentest-standard.org/) — PTES contributors. Accessed 2026-11-26.
- [MITRE CWE](https://cwe.mitre.org/) — MITRE. Accessed 2026-11-26.
