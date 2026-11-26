---
title: Severity Classification
aliases:
  - Finding Severity
  - Severity Ratings in Reports
tags:
  - penetration-testing
  - reporting
  - cvss
  - risk
type: concept
status: reviewed
created: 2026-11-26
updated: 2026-11-26
category: Reporting
difficulty: intermediate
---

# Severity Classification

> [!info]+ Key idea
>
> Severity classification assigns a consistent rating to each verified finding using a defined rule. FIRST CVSS v4.0 is the current standard. Severity describes the intrinsic characteristics of a weakness; it is not the same as business priority.

> [!warning]+ Authorization boundary
>
> This note is about rating findings from authorized work. All examples are fictional. Do not inflate a rating to gain attention, and do not reduce a rating to avoid difficult conversations. Both practices damage trust.

---

## 1. What severity classification is

Severity classification is the process of assigning a category such as Critical, High, Medium, Low, or None to a verified finding. The category comes from a scoring method, not from intuition. In modern penetration testing, the default method is FIRST Common Vulnerability Scoring System version 4.0 (CVSS v4.0).

CVSS is an open framework for communicating the characteristics and severity of software vulnerabilities. It is owned and managed by FIRST, a nonprofit organization. CVSS v4.0 consists of four metric groups: Base, Threat, Environmental, and Supplemental. The Base group represents intrinsic qualities that are constant over time and across environments. The Threat group reflects characteristics that change over time. The Environmental group reflects what is unique to one organization. The Supplemental group adds context without changing the score. See [[CVSS-Scoring-in-Reports]].

The qualitative rating scale is simple. None is 0.0. Low is 0.1 to 3.9. Medium is 4.0 to 6.9. High is 7.0 to 8.9. Critical is 9.0 to 10.0. These bands apply to any CVSS score regardless of nomenclature.

Severity is often confused with risk and priority. Severity answers "how serious is this weakness in general." Risk answers "what is the chance of harm to this organization, and how large is that harm." Priority answers "what should we fix first." A tester supplies severity and impact. The organization combines them with asset value and threat intelligence to set priority. See [[Business-Impact]] and [[Risk-Prioritization-Report]].

> [!note]+ Terminology note
>
> CVSS v4.0 uses specific names for score types. CVSS-B means Base metrics only. CVSS-BT means Base plus Threat. CVSS-BE means Base plus Environmental. CVSS-BTE means Base, Threat, and Environmental. Always display the label next to the number so readers know what was included.

---

## 2. Depth level 1: fundamentals in practice

A beginner can classify severity in four steps.

1. Confirm the finding is real and has evidence.
2. Collect the facts needed for the Base metrics: how the attacker reaches it, what conditions are needed, what privileges are required, whether a user must act, and what impact occurs.
3. Calculate the score with the official calculator and record the vector string.
4. Map the numeric score to a qualitative rating using the bands.

Imagine a fictional lab finding. An unauthenticated attacker can send a request over the network to a vulnerable service and cause it to stop responding. No special conditions are needed. No user interaction is needed. The availability of the vulnerable system is lost, with no confidentiality or integrity impact. The tester uses the CVSS v4.0 calculator and records a Base score. The exact number depends on the metric values, so the tester records the vector rather than relying on memory. The qualitative rating is then read from the score band.

A second example: a low-privilege user can read another user's record through an API. The attack travels over the network, needs no special conditions, uses low privileges, and needs no user interaction. Confidentiality impact on the vulnerable system is High. Other impacts are None. Again, the tester uses the calculator rather than guessing. See [[CVSS-Scoring-in-Reports]] for the full vector structure.

Beginners often try to memorize scores for common weaknesses. That is a mistake. The same weakness can score differently depending on access vector, privileges, and impact. Always calculate from facts.

> [!important]+ Severity is not a bargaining chip
>
> If a client asks to lower a rating, the tester should explain the scoring rather than change it. If the client believes the business risk is lower, that belongs in the priority and business context, not in the Base score. Keeping severity objective protects both parties.

---

## 3. Depth level 2: core theory and mechanisms

Severity classification is a structured measurement process. Understanding its parts prevents misuse.

```mermaid
flowchart TD
  A["Verified finding"] --> B["Base metrics"]
  B --> C["CVSS-B score"]
  C --> D["Threat metrics"]
  D --> E["CVSS-BT score"]
  C --> F["Environmental metrics"]
  F --> G["CVSS-BE score"]
  D --> H["Both metric groups"]
  F --> H
  H --> I["CVSS-BTE score"]
  I --> J["Qualitative rating"]
  G --> J
  E --> J
```

The diagram shows how the four score labels relate. Base metrics always exist. Adding Threat produces CVSS-BT. Adding Environmental produces CVSS-BE. Adding both produces CVSS-BTE. A report should state which label it uses for every number.

Three mechanisms support correct classification. The first is metric discipline. Each metric has a defined question. Attack Complexity captures actions to evade built-in security conditions, not how long an attacker waits. Attack Requirements captures deployment or execution conditions that enable the attack, not security controls. Privileges Required captures access before the attack. User Interaction captures participation by another human.

The second mechanism is impact boundaries. CVSS v4.0 splits impact into Vulnerable System and Subsequent System. Scope is retired. If all effects stay inside the system that contains the flaw, subsequent impact metrics are None. If effects reach another system, the subsequent metrics carry that impact. This split replaced the old Scope metric from earlier versions. See [[CVSS-Scoring-in-Reports]].

The third mechanism is default assumptions. When Threat or Environmental metrics are not defined, CVSS assumes the worst case for score calculation. A Not Defined value is not a neutral value; it behaves like the highest severity for calculation purposes. This is why a CVSS-B score can look higher than a real-world assessment. Consumers are encouraged to add Threat and Environmental metrics for a more meaningful result.

Severity classification also has a communication mechanism. The qualitative band is easier to understand than the decimal score. Reports usually show both: "High, CVSS-B 7.1." This combination gives a quick label and a reproducible detail.

> [!note]+ Exploit Maturity replaced Temporal metrics
>
> In CVSS v4.0, the Temporal metric group became the Threat metric group. Remediation Level and Report Confidence were retired. Exploit Code Maturity became Exploit Maturity (E), with values Not Defined, Attacked, Proof-of-Concept, and Unreported. Use the v4.0 names in reports.

---

## 4. Depth level 3: technical internals

Correct classification requires exact metric knowledge.

Base exploitability metrics in CVSS v4.0 specification version 1.2 are as follows. Attack Vector (AV) values are Network (N), Adjacent (A), Local (L), and Physical (P). Attack Complexity (AC) values are Low (L) and High (H). Attack Requirements (AT) values are None (N) and Present (P). Privileges Required (PR) values are None (N), Low (L), and High (H). User Interaction (UI) values are None (N), Passive (P), and Active (A).

Base impact metrics are Vulnerable System Confidentiality (VC), Integrity (VI), Availability (VA), and Subsequent System Confidentiality (SC), Integrity (SI), Availability (SA). Each takes High (H), Low (L), or None (N). Impact should reflect a reasonable final outcome the tester is confident the attacker can reach, not a theoretical maximum.

Threat metrics contain one metric: Exploit Maturity (E), with values Not Defined (X), Attacked (A), Proof-of-Concept (P), and Unreported (U). If reliable threat intelligence is not available, the default is Not Defined and the calculation assumes the worst case.

Environmental metrics include Confidentiality, Integrity, and Availability Requirements (CR, IR, AR) with values Not Defined (X), High (H), Medium (M), and Low (L). They also include modified versions of every Base metric, prefixed with M: MAV, MAC, MAT, MPR, MUI, MVC, MVI, MVA, MSC, MSI, MSA. Modified Subsequent System Integrity and Availability can take a Safety (S) value when human safety is affected. Safety also exists as a Supplemental metric.

Supplemental metrics do not change the score. They are Safety (S), Automatable (AU), Recovery (R), Value Density (V), Vulnerability Response Effort (RE), and Provider Urgency (U). Automatable asks whether all four early kill chain steps can be reliably automated. Provider Urgency values are Red, Amber, Green, and Clear. These metrics add context for the consumer.

A valid CVSS v4.0 vector string starts with `CVSS:4.0/` and lists all Base metrics in the required order. Omitted optional metrics are treated as Not Defined. The same metric must not appear twice.

> [!warning]+ Use the official calculator
>
> CVSS v4.0 uses interpolation across macrovectors, not a simple hand formula. Do not calculate scores by hand or reuse a v3.1 calculation. Use the FIRST calculator and record the vector string with the score. This is the only reliable method.

---

## 5. Depth level 4: practical implementation

A tester records severity in the finding and in the summary. The following fictional example is labeled illustrative and contains no real data.

```text
SEVERITY RECORD - Fictional example only

Finding ID: PT-2026-001
Qualitative rating: High
Score label: CVSS-B
Numeric score: 7.1
Vector: CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N

Reasoning: The attack is reachable over the network, requires no special
conditions, needs a low-privilege account, and needs no user interaction.
The observed impact is unauthorized read of another user's record, which
is High confidentiality impact on the vulnerable system. No impact was
observed outside that system.

Threat and environmental metrics were not assessed for this report. The
score is therefore labeled CVSS-B, not CVSS-BT or CVSS-BTE.
```

The objective is transparency: a reader can see the score, the label, the vector, and the reasoning. There are no code dependencies. To use the format, calculate the vector with the official calculator and paste it exactly. Expected result: another tester can reproduce the score. A common error is to write a score without the label. Limitation: a Base score does not reflect compensating controls; use environmental metrics when the client wants that view. Defensive relevance: clear severity records help vulnerability management teams deduplicate and trend findings.

A small script can check that every vector contains all required Base metrics.

```python
# Purpose: check that a CVSS v4.0 vector has all Base metrics.
# Environment: local folder. Status: NOT_TESTED.

REQUIRED = ["AV:", "AC:", "AT:", "PR:", "UI:", "VC:", "VI:", "VA:",
            "SC:", "SI:", "SA:"]

vector = "CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N"
missing = [m for m in REQUIRED if m not in vector]
print("Valid prefix:", vector.startswith("CVSS:4.0/"))
print("Missing Base metrics:", missing if missing else "none")
```

The objective is a sanity check before review, not a replacement for the calculator. The dependency is the Python standard library. Run it with your own vector string. Expected output is two lines. A common error is a v3.1 vector pasted by mistake; the prefix check catches it. Limitation: the check does not validate values or compute a score. Security implication: none, but keep drafts access-controlled because they contain findings.

> [!note]+ Validation label
>
> The script is marked NOT_TESTED because it was not executed for this note.

---

## 6. Depth level 5: advanced practice

Mature scoring practice goes beyond the Base score.

Consumer enrichment. Vendors and assessment providers usually publish CVSS-B. The consumer organization adds Threat and Environmental metrics to produce CVSS-BT, CVSS-BE, or CVSS-BTE. This is the intended division of responsibility in the CVSS specification. A report can state that enrichment is recommended but not performed by the tester.

Threat intelligence. CISA KEV (Known Exploited Vulnerabilities catalog) and FIRST EPSS (Exploit Prediction Scoring System) inform Exploit Maturity and priority. KEV is authoritative for exploitation in the wild and its entry count changes daily, so never quote a fixed count. EPSS estimates exploitation probability. Neither is part of the Base score.

Safety and physical impact. For systems with safety implications, Supplemental Safety and Environmental Safety values matter. A finding that could injure a person is not adequately described by confidentiality, integrity, and availability alone. Use the Safety metric and explain it in Impact.

Cross-vendor consistency. Different vendors may publish different Base scores for the same weakness. A report should state whose vector it uses. When scoring a finding yourself, keep the reasoning visible so a reviewer can challenge it.

Recalibration over time. Exploit Maturity can change. A finding that was Unreported at assessment time may become Attacked later. A mature program revisits scores when threat intelligence changes. See [[Risk-Prioritization-Report]].

Scoring governance. FIRST publishes governance guidelines for organizations that produce CVSS data. Consistency requires a written internal rubric that states how the team treats common cases such as default credentials, self-service accounts, and downstream impact.

> [!important]+ Severity supports decisions but does not make them
>
> A CVSS score is an input to risk assessment, not a complete risk assessment. Business context, legal duties, and threat intelligence remain outside CVSS. State this in reports so readers do not treat the score as an automatic fix order.

---

## 7. Common mistakes and how to avoid them

- Guessing a score instead of calculating it. Fix: use the FIRST calculator.
- Writing a number without the CVSS-B label. Fix: always show the label.
- Using v3.1 metric names such as Scope. Fix: use v4.0 names.
- Treating Not Defined as neutral. Fix: remember it assumes worst case for calculation.
- Inflating impact to a subsequent system without evidence. Fix: keep subsequent metrics None unless impact crosses the boundary.
- Confusing severity with priority. Fix: handle priority separately.
- Quoting a fixed KEV count. Fix: state that the catalog changes daily.

---

## 8. How this note connects to the rest of Module 09

This note works with [[CVSS-Scoring-in-Reports]], [[Findings-Structure]], [[Risk-Prioritization-Report]], [[Executive-Summary]], and [[Technical-Summary]]. Analysis-side scoring is covered in `Vulnerability-Analysis/CVSS-v4.0.md` and `Vulnerability-Analysis/CVSS-Metric-Groups-and-Calculation.md`.

---

## 9. Worked example: scoring two findings from facts

The following fictional scenario shows how a tester moves from observations to scores. All values are fictional.

Finding PT-2026-001 is an API authorization issue. The tester records the facts. The service is reachable over the network. No built-in security condition had to be evaded. No deployment condition was required. The tester used a low-privilege lab account. No other user acted. One record of another user was read. No modification, outage, or downstream effect was observed.

The tester maps each fact to a metric. Attack Vector is Network. Attack Complexity is Low. Attack Requirements is None. Privileges Required is Low. User Interaction is None. Vulnerable System Confidentiality is High because a restricted record was obtained. The other five impact metrics are None. The vector is pasted into the FIRST calculator, and the tester records the score, the label CVSS-B, and the vector together. The qualitative band is High.

Finding PT-2026-004 is a denial-of-service behavior on a lab service. The tester records different facts. The service is reachable over the network. No built-in condition was evaded. No deployment condition was required. No privileges were needed. No user acted. The service stopped responding in the lab and was restored from a snapshot. No data was read or changed, and no other host was affected.

The tester maps these facts. Attack Vector is Network. Attack Complexity is Low. Attack Requirements is None. Privileges Required is None. User Interaction is None. Vulnerable System Availability is High because access to the service was fully denied during the test. Confidentiality and Integrity are None. Subsequent metrics are None. The tester uses the calculator rather than comparing the two findings by intuition.

The tester then writes a short reasoning note for each finding. The note explains why Attack Requirements is None rather than Present, and why subsequent impact is None. These are the two metrics that reviewers most often question. A reviewer can challenge the reasoning without redoing the whole assessment.

The tester also states what was not assessed. Threat metrics were not populated because no reliable intelligence was gathered for these fictional lab issues. Environmental metrics were not populated because the client supplied no asset criticality or compensating control data. The scores are therefore labeled CVSS-B. The tester recommends that the client enrich them with CVSS-BT or CVSS-BE for its own environment.

---

## 10. Communicating severity to different readers

Severity has to serve readers with different needs.

Executives. Use the qualitative band first and translate it immediately. "One High finding allowed cross-user record access in the lab" is better than "a finding scored 7.1." Put the number and vector in the technical section. Explain that severity is not a business decision. See [[Executive-Summary]].

Engineers. Show the band, the score, the label, and the vector. Include the reasoning for non-obvious metrics. An engineer who disagrees with the score can point to a specific metric rather than arguing about the overall rating. See [[Technical-Summary]].

Reviewers. Check that each metric follows the FIRST definition. Pay attention to Attack Requirements and the split between Vulnerable System and Subsequent System impact. Confirm that the qualitative band matches the numeric value. Confirm that the label reflects the metrics actually used.

Vulnerability management teams. They compare the report with vendor advisories and internal databases. They need the vector to deduplicate findings. If a vendor published a different Base score, both vectors should be visible so the difference can be explained.

Do not change a rating to make a document more persuasive. If the client believes the business risk is lower, record that in priority and business context. The Base score stays objective. This separation is what makes severity useful across engagements. See [[Risk-Prioritization-Report]] and [[References-in-Reports]].

---

## References

- [CVSS v4.0 Specification Document, version 1.2](https://www.first.org/cvss/v4.0/specification-document) — FIRST. Accessed 2026-11-26.
- [CVSS v4.0 User Guide](https://www.first.org/cvss/v4.0/user-guide) — FIRST. Accessed 2026-11-26.
- [CVSS v4.0 Calculator](https://www.first.org/cvss/calculator/4.0) — FIRST. Accessed 2026-11-26.
- [CVSS v4.0 Implementation Guide](https://www.first.org/cvss/v4.0/implementation-guide) — FIRST. Accessed 2026-11-26.
- [CISA Known Exploited Vulnerabilities Catalog](https://www.cisa.gov/known-exploited-vulnerabilities-catalog) — CISA. Accessed 2026-11-26.
- [Exploit Prediction Scoring System](https://www.first.org/epss/) — FIRST. Accessed 2026-11-26.
- [NIST Special Publication 800-115, Technical Guide to Information Security Testing and Assessment](https://csrc.nist.gov/pubs/sp/800/115/final) — NIST, 2008. Accessed 2026-11-26.
