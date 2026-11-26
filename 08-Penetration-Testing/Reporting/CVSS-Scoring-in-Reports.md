---
title: CVSS Scoring in Reports
aliases:
  - Writing CVSS in Reports
  - CVSS v4.0 Reporting
tags:
  - penetration-testing
  - reporting
  - cvss
  - first
type: concept
status: reviewed
created: 2026-11-26
updated: 2026-11-26
category: Reporting
difficulty: intermediate
---

# CVSS Scoring in Reports

> [!info]+ Key idea
>
> A report must show CVSS scores with their vector strings and their nomenclature labels. FIRST CVSS v4.0 is current, and its score types are CVSS-B, CVSS-BT, CVSS-BE, and CVSS-BTE. The vector is what makes a score reproducible.

> [!warning]+ Authorization boundary
>
> This note teaches how to document scores for authorized findings. All examples are fictional unless explicitly attributed to FIRST. Never present an uncalculated number as a score, and never reuse a vendor score without checking that its vector matches your finding.

---

## 1. What CVSS scoring in a report means

CVSS scoring in a report is the practice of recording a numeric severity value, a vector string, and a score label for each finding. The FIRST Common Vulnerability Scoring System is an open framework for communicating vulnerability characteristics and severity. Version 4.0 is current and was verified from FIRST on 2026-11-26.

A report that gives only a number is not reproducible. Two testers can produce the same number from different assumptions. A vector string removes that ambiguity because it lists every metric value used. FIRST requires that anyone publishing CVSS data provide both the score and the vector string so others can understand how the score was derived.

A report must also name the score type. CVSS v4.0 defines four labels. CVSS-B uses Base metrics only. CVSS-BT uses Base plus Threat metrics. CVSS-BE uses Base plus Environmental metrics. CVSS-BTE uses Base, Threat, and Environmental metrics. These labels must appear wherever a numeric value is shown. See [[Severity-Classification]].

CVSS is an input to risk assessment, not a complete risk assessment. FIRST explicitly states that factors such as regulatory requirements, number of customers affected, monetary loss, threats to life or property, and reputational impact are outside the scope of CVSS. A report should say this so readers do not treat the score as an automatic remediation order. See [[Business-Impact]] and [[Risk-Prioritization-Report]].

> [!note]+ Terminology note
>
> A vector string is a compressed textual representation of metric values. It starts with `CVSS:4.0/` and then lists metrics in a fixed order, each as a short name and value separated by a colon. The order is mandatory. A vector with metrics out of order is invalid.

---

## 2. Depth level 1: fundamentals in practice

A beginner should learn the reporting format before the full scoring model.

For each finding, record four things: a qualitative rating, a numeric score, a score label, and a vector string. Example format: "High, CVSS-B 7.1, `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N`." A reader can paste that vector into the FIRST calculator and reproduce the score.

The Base vector contains eleven metrics in this exact order.

| Order | Metric | Name | Allowed values |
|---|---|---|---|
| 1 | AV | Attack Vector | N, A, L, P |
| 2 | AC | Attack Complexity | L, H |
| 3 | AT | Attack Requirements | N, P |
| 4 | PR | Privileges Required | N, L, H |
| 5 | UI | User Interaction | N, P, A |
| 6 | VC | Vulnerable System Confidentiality | H, L, N |
| 7 | VI | Vulnerable System Integrity | H, L, N |
| 8 | VA | Vulnerable System Availability | H, L, N |
| 9 | SC | Subsequent System Confidentiality | H, L, N |
| 10 | SI | Subsequent System Integrity | H, L, N |
| 11 | SA | Subsequent System Availability | H, L, N |

A beginner can score a simple fictional finding. An unauthenticated attacker sends a request over the network, no special conditions apply, no user acts, and the service stops responding. The vector is `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N`. The tester enters it in the FIRST calculator and copies the result. The tester does not guess the number. See [[Severity-Classification]] for the qualitative bands.

> [!important]+ Always use the official calculator
>
> CVSS v4.0 uses interpolation across macrovectors. The arithmetic is more complex than earlier versions. Use the FIRST calculator and record exactly what it produces. Manual formulas from v3.1 do not work.

---

## 3. Depth level 2: core theory and mechanisms

CVSS v4.0 contains four metric groups, and the report should make clear which groups were used.

```mermaid
flowchart TD
  A["Base metrics"] --> B["CVSS-B"]
  A --> C["Add Threat metrics"]
  C --> D["CVSS-BT"]
  A --> E["Add Environmental metrics"]
  E --> F["CVSS-BE"]
  C --> G["Add Environmental metrics"]
  E --> G
  G --> H["CVSS-BTE"]
  B --> I["Qualitative rating"]
  D --> I
  F --> I
  H --> I
```

The diagram shows that Base metrics are always present. Threat and Environmental metrics are optional additions. A report that uses no Threat or Environmental values still produces a complete score because CVSS applies default Not Defined values. FIRST states that in v4.0 all three scoring groups are always considered in the calculation, and the nomenclature makes explicit which groups were actively assessed.

Three mechanisms matter for report writing. The first is metric meaning. Attack Vector measures how remote the attacker can be. Adjacent means a logically adjacent network or proximity, such as a local subnet. Local means access through read, write, or execute capability. Physical means the attacker must touch or manipulate the device.

The second mechanism is the new Attack Requirements metric. It captures deployment or execution conditions that enable an attack, such as a race condition or an on-path position. These conditions are not security controls; they are circumstances of deployment. In CVSS v4.0 specification version 1.2, Attack Requirements has two values: None (N) and Present (P). Attack Complexity remains separate and covers actions taken to evade built-in security conditions.

The third mechanism is the impact split. CVSS v4.0 retired Scope from the Base metrics. Instead, impact is measured separately for the Vulnerable System and for Subsequent Systems. If all effects stay inside the system that contains the flaw, all subsequent metrics are None. If the flaw affects a downstream system, the subsequent metrics carry that impact. See [[Technical-Impact]].

> [!note]+ User Interaction changed
>
> In v4.0, User Interaction values are None (N), Passive (P), and Active (A). Passive means limited, involuntary interaction. Active means the user must perform a specific, conscious action or subvert a protection. There is no Requirement value named R in v4.0.

---

## 4. Depth level 3: technical internals

Advanced reporting requires exact knowledge of the optional metric groups.

Threat metrics contain one metric: Exploit Maturity (E). Its values are Not Defined (X), Attacked (A), Proof-of-Concept (P), and Unreported (U). Not Defined is the default and assumes the worst case for calculation. Attacked means exploitation attempts were reported or exploit toolkits are available. Proof-of-Concept means public proof-of-concept code exists with no reported attacks. Unreported means none of those conditions apply. Remediation Level and Report Confidence were retired in v4.0.

Environmental metrics contain Confidentiality, Integrity, and Availability Requirements (CR, IR, AR), each with values Not Defined (X), High (H), Medium (M), and Low (L). They also contain modified Base metrics: MAV, MAC, MAT, MPR, MUI, MVC, MVI, MVA, MSC, MSI, and MSA. A modified metric uses the same values as its Base counterpart plus Not Defined, which means "use the Base value." Modified Subsequent System Integrity and Availability can also take a Safety (S) value when human safety is predictably affected.

Supplemental metrics do not change the score. They are Safety (S), Automatable (AU), Recovery (R), Value Density (V), Vulnerability Response Effort (RE), and Provider Urgency (U). Safety values are Not Defined, Present, and Negligible. Automatable values are Not Defined, No, and Yes. Recovery values are Not Defined, Automatic, User, and Irrecoverable. Value Density values are Not Defined, Diffuse, and Concentrated. Vulnerability Response Effort values are Not Defined, Low, Moderate, and High. Provider Urgency values are Not Defined, Red, Amber, Green, and Clear. The FIRST specification uses AU for Automatable.

A full vector string uses this order: Base metrics first, then E, then CR, IR, AR, then the modified metrics, then supplemental metrics. FIRST requires that all Base metrics appear and that no metric appear twice.

FIRST publishes worked examples. One is the Heartbleed vulnerability, CVE-2014-0160. FIRST gives the v4.0 vector `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:A` with a Base plus Threat score of 8.7. This is a published, attributed example, not an invented one. It illustrates that a network-reachable confidentiality loss with no privileges still scores High in v4.0. Use published examples for learning, but score your own findings from your own evidence.

> [!warning]+ Do not mix versions
>
> A CVSS v3.1 vector contains Scope (S) and possibly Temporal metrics such as E, RL, and RC. A v4.0 vector contains AT and split impact metrics. Never combine metrics from different versions in one vector. If a vendor supplies a v3.1 score, record it as such and score the finding separately in v4.0.

---

## 5. Depth level 4: practical implementation

A report should include a short scoring note for each finding. The following fictional example is labeled illustrative. Its score was calculated with the official method.

```text
CVSS SCORING NOTE - Fictional example only

Finding: PT-2026-001
Rating: High
Score label: CVSS-B
Score: 7.1
Vector: CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N

Metric choices:
- AV:N - the API is reachable over the network.
- AC:L - no built-in condition had to be evaded.
- AT:N - no deployment or execution condition was required.
- PR:L - a low-privilege lab account was required.
- UI:N - no other user acted.
- VC:H - the attacker read another user's record.
- VI:N, VA:N - no modification or outage was observed.
- SC:N, SI:N, SA:N - no effect outside the vulnerable service was
  demonstrated.

Threat and Environmental metrics were not assessed. The score is
therefore labeled CVSS-B. The client is encouraged to add these metrics
for a score that reflects its own environment.
```

The objective is full transparency. There are no code dependencies. To use the format, calculate the score with the FIRST calculator, copy the vector, and explain each non-obvious choice. Expected result: a reviewer can reproduce the score without asking questions. A common error is to omit the explanation for AT or for subsequent impact. Limitation: a Base score assumes worst-case defaults for Threat and Environmental metrics, so it may overstate exposure in a well-controlled environment. Defensive relevance: a clear scoring note helps a vulnerability management team compare the finding with vendor advisories.

A small check can confirm score and vector consistency if you maintain a local registry.

```python
# Purpose: print the score for a stored vector using the cvss package.
# Prerequisite: python -m pip install cvss
# Environment: local folder. Status: NOT_TESTED.

from cvss import CVSS4

vector = "CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N"
result = CVSS4(vector)
print("Vector:", vector)
print("Scores:", result.scores())
print("Severity:", result.severities())
```

The objective is to avoid transcription errors when a report contains many findings. The dependency is the third-party package `cvss`, which implements CVSS v4.0. Install it with the command shown in the prerequisite comment in an authorized local environment. Expected output is the vector, a tuple with the score, and a tuple with the qualitative rating. A common error is an invalid vector order; the package will report it. Limitation: a library is not an authoritative substitute for the FIRST calculator when a dispute arises. Security implication: none, but keep the registry access-controlled.

> [!note]+ Validation label
>
> The code was written for this note and is marked NOT_TESTED here. The library was installed in a local environment to verify scores used in this module, but you should run your own checks against your own data.

---

## 6. Depth level 5: advanced practice

Mature organizations treat CVSS data as managed information.

Consumer enrichment. FIRST states that Base metrics are usually supplied by vendors or assessment providers, while Threat and Environmental metrics are supplied by the consumer. A penetration test report can provide CVSS-B and recommend that the client produce CVSS-BT, CVSS-BE, or CVSS-BTE. Some clients do this in their vulnerability management platform.

Threat intelligence linkage. Exploit Maturity should come from reliable threat intelligence. CISA KEV is authoritative for exploitation in the wild and updates daily. FIRST EPSS estimates exploitation probability. Neither belongs in the Base score, but both inform priority and can justify an E value. Never quote a fixed KEV count because it changes.

Environmental modeling. A finding on an isolated lab network may warrant a modified Attack Vector. FIRST gives an example where isolated systems with no wide area network access can have Network reduced to Adjacent through environmental scoring. Document the rationale before applying modified metrics.

Safety considerations. For systems with safety implications, assess Supplemental Safety and consider Modified Subsequent System Integrity or Availability with the Safety value. Explain this in the impact section because a numeric score alone does not convey human safety risk.

Data representations. FIRST publishes JSON and XML schemas for CVSS data. Structured scoring data supports automation and consistent reporting across many findings.

Governance. FIRST publishes CVSS governance guidance for organizations that produce scores. A written internal rubric reduces inconsistency between testers. Recalibrate when specifications change or when new threat intelligence appears.

> [!important]+ The vector is the evidence of the score
>
> A number without a vector is a claim. A number with a vector is a reproducible result. Always include both.

---

## 7. Common mistakes and how to avoid them

- Publishing a score without a vector. Fix: always show both.
- Publishing a number without the CVSS-B label. Fix: add the correct label.
- Reusing a vendor score without checking the vector. Fix: verify that the metrics match your finding.
- Using v3.1 metric names. Fix: use AT, split impact metrics, and v4.0 UI values.
- Treating Not Defined as no impact. Fix: remember it assumes worst case for calculation.
- Adding KEV or EPSS into the Base score. Fix: use them for priority and Exploit Maturity.
- Guessing a score instead of calculating it. Fix: use the official calculator.

---

## 8. How this note connects to the rest of Module 09

This note extends [[Severity-Classification]] and supports [[Findings-Structure]], [[Technical-Summary]], [[Risk-Prioritization-Report]], [[Business-Impact]], and [[Quality-Checklist]]. Analysis-side material is in `Vulnerability-Analysis/CVSS-v4.0.md` and `Vulnerability-Analysis/CVSS-Metric-Groups-and-Calculation.md`.

---

## 9. Worked example: reading a published vector

The following example uses a published FIRST example rather than invented data. It shows how a reader interprets a real vector string.

FIRST documents the Heartbleed vulnerability, CVE-2014-0160, with the v4.0 vector `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:A` and a Base plus Threat score of 8.7. The vector contains all eleven Base metrics followed by one Threat metric.

Reading the Base metrics in order gives the following picture. Attack Vector is Network, so the attacker can send crafted packets across a wide area network. Attack Complexity is Low, so no built-in security condition must be evaded. Attack Requirements is None, so no special deployment condition is required. Privileges Required is None, so the attacker is unauthenticated. User Interaction is None, so no other person must act. Vulnerable System Confidentiality is High because memory contents such as keys can be disclosed. Vulnerable System Integrity and Availability are None. All three Subsequent System metrics are None because the impact stays inside the vulnerable system.

The Threat metric Exploit Maturity is Attacked, which reflects known exploitation. Adding this metric changes the score label from CVSS-B to CVSS-BT. FIRST notes that a Not Defined value would assume the worst case for calculation, so a Base-only score would be similar. This illustrates why the label matters: the same vector with different optional metrics carries different meaning even when the number is close.

A tester writing a report can use the same reading method for any vector. Break the string into its metrics in order, state what each value means in plain language, then state the score and label. This turns a compact string into an explanation a reviewer can check. See [[Severity-Classification]].

---

## 10. Avoiding common scoring errors

The most frequent scoring errors in reports are mechanical.

Wrong version. A v3.1 vector starts with `CVSS:3.1/` and contains Scope (S). A v4.0 vector starts with `CVSS:4.0/` and contains Attack Requirements (AT) and split impact metrics. Never mix them. If a vendor supplies a v3.1 score, record it as such and score the finding separately in v4.0.

Missing metrics. All eleven Base metrics must appear. A vector missing SC, SI, or SA is invalid. A short script can check for presence, but the calculator is the authority.

Wrong order. Metrics must appear in the order defined by FIRST. A vector with metrics out of order is invalid even if the values are correct.

Wrong labels. A score using only Base metrics is CVSS-B. Adding Exploit Maturity makes it CVSS-BT. Adding environmental metrics makes it CVSS-BE. Adding both makes it CVSS-BTE. Do not write CVSS-BTE when only Base metrics were assessed.

Score from memory. CVSS v4.0 uses interpolation across macrovectors. Do not reuse a score from another finding with similar facts unless the vector is identical. Use the calculator every time.

Impact inflation. Do not set Subsequent System impact to High without evidence that a different system was affected. In v4.0, Scope is retired; the split impact metrics carry that information. If the effect stayed in the vulnerable system, all subsequent values are None.

Threat confusion. Do not insert CISA KEV or FIRST EPSS values into a CVSS vector. They are separate sources. They can justify an Exploit Maturity value and inform priority, but they are not metrics in the Base group. Cite them with an access date and never quote a fixed KEV count. See [[References-in-Reports]].

A report that avoids these errors gives the reader a reproducible result. A report that makes them asks the reader to trust an unexplained number. See [[Quality-Checklist]].

---

## References

- [CVSS v4.0 Specification Document, version 1.2](https://www.first.org/cvss/v4.0/specification-document) — FIRST. Accessed 2026-11-26.
- [CVSS v4.0 Examples](https://www.first.org/cvss/v4.0/examples) — FIRST. Accessed 2026-11-26.
- [CVSS v4.0 User Guide](https://www.first.org/cvss/v4.0/user-guide) — FIRST. Accessed 2026-11-26.
- [CVSS v4.0 Calculator](https://www.first.org/cvss/calculator/4.0) — FIRST. Accessed 2026-11-26.
- [CVSS JSON and XML Data Representations](https://www.first.org/cvss/data-representations) — FIRST. Accessed 2026-11-26.
- [CISA Known Exploited Vulnerabilities Catalog](https://www.cisa.gov/known-exploited-vulnerabilities-catalog) — CISA. Accessed 2026-11-26.
- [Exploit Prediction Scoring System](https://www.first.org/epss/) — FIRST. Accessed 2026-11-26.
- [NIST Special Publication 800-115, Technical Guide to Information Security Testing and Assessment](https://csrc.nist.gov/pubs/sp/800/115/final) — NIST, 2008. Accessed 2026-11-26.
