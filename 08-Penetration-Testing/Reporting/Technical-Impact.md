---
title: Technical Impact
aliases:
  - Technical Impact in Findings
  - System Impact Statement
tags:
  - penetration-testing
  - reporting
  - impact
type: concept
status: reviewed
created: 2026-11-26
updated: 2026-11-26
category: Reporting
difficulty: intermediate
---

# Technical Impact

> [!info]+ Key idea
>
> Technical impact describes what a verified weakness allows an attacker to do to the affected system. It is stated in terms of confidentiality, integrity, availability, privileges reached, and reach within the environment. It stays close to what was demonstrated.

> [!warning]+ Authorization boundary
>
> Write technical impact only from authorized validation. All examples are fictional. Do not claim impact that was not demonstrated, and do not expand access during testing merely to make a report sound stronger. See [[Demonstrating-Access-vs-Impact]] in Module 08.

---

## 1. What technical impact is

Technical impact is the system-level consequence of a successfully exploited weakness. It answers the engineer's question: what can the attacker actually do? The answer should be concrete and bounded by evidence.

Technical impact is usually expressed with the confidentiality, integrity, and availability model, often called the CIA (Confidentiality, Integrity, Availability) triad. Confidentiality impact means unauthorized reading of information. Integrity impact means unauthorized modification of information or a loss of trust in it. Availability impact means loss or reduction of a service. See [[Business-Impact]] for the organizational translation.

Technical impact also includes privilege change. If a low-privilege account can obtain administrative control, that is a privilege boundary failure and must be stated. If an attacker can reach a second system through the first, that is reach impact and must be stated with the conditions. The report distinguishes between demonstrating access and expanding access. See [[Privilege-Boundary-Analysis]] in Module 08.

Technical impact is the basis for the impact metrics in CVSS (Common Vulnerability Scoring System) v4.0. The Base metrics split impact into Vulnerable System and Subsequent System values. A report that states impact precisely makes scoring reproducible. See [[CVSS-Scoring-in-Reports]].

> [!note]+ Terminology note
>
> Vulnerable System is the system that contains the flaw. Subsequent System is a different system that suffers impact as a result. CVSS v4.0 retired the old Scope metric and uses these two impact sets instead. If all effects stay in the vulnerable system, subsequent impact is None.

---

## 2. Depth level 1: fundamentals in practice

A beginner can write technical impact by answering five questions.

1. What security property changed? Confidentiality, integrity, availability, or a combination.
2. What exactly was read, changed, or stopped?
3. What access level was needed before and gained after?
4. Did the effect reach another system?
5. What conditions were required?

Imagine a fictional API finding. A low-privilege account requests an order identifier belonging to another user and receives that record. The security property is confidentiality. The data is one order record in the lab. The access level before is low-privilege user; after, no new privilege is gained. The effect stays in the vulnerable service. The condition is knowledge of an identifier. The technical impact statement is: "A low-privilege lab account can read one order record belonging to another user. No modification, service disruption, or privilege change was observed."

A second example: a crafted request stops a lab service. The property is availability. The effect is that the service does not respond until restarted in the lab. No data exposure was seen. The statement says exactly that.

A third example: a configuration flaw lets a local user execute a helper as a privileged account. The property is integrity and access control. The statement names the privilege change and does not claim data theft that was not performed.

Notice the pattern. Each statement says what was observed and explicitly names what was not observed. That habit prevents overclaiming.

> [!important]+ Bounded statements are stronger
>
> "The tester read one fictional record" is a strong technical statement because it is checkable. "The attacker can read everything" is weak because it is not supported. Precision beats drama.

---

## 3. Depth level 2: core theory and mechanisms

Technical impact works as a chain from precondition to final effect.

```mermaid
flowchart TD
  A["Precondition"] --> B["Attacker action"]
  B --> C["System response"]
  C --> D["Security property affected"]
  D --> E["Vulnerable System impact"]
  E --> F["Any Subsequent System impact"]
  F --> G["Technical impact text"]
  E --> H["CVSS impact metrics"]
  F --> H
```

The diagram shows that impact is the end of a chain, not a guess. Preconditions and actions are documented in reproduction steps. The response is captured as evidence. The security property and the system boundary determine the impact metrics. See [[Reproduction-Steps]] and [[Evidence-and-Screenshots]].

Three mechanisms matter. The first is final outcome. CVSS guidance says to constrain impact to a reasonable, final outcome the tester is confident the attacker can reach. A speculative chain of many unlikely steps is not a good basis for impact. The second is delta analysis. Only an increase in access or a negative outcome counts. If an attacker already has read access and gains write access, only integrity impact is scored, not confidentiality. The third is boundary analysis. If the flaw in one component causes harm in another component, the subsequent metrics carry that harm.

Technical impact also interacts with reliability. A flaw that works every time is more significant than one that depends on a race condition. Reliability belongs in the technical explanation and in the Attack Requirements or Attack Complexity metric, not in the impact statement itself. See [[Proof-of-Concept]].

> [!note]+ Do not conflate reach with impact
>
> Reaching a system is not the same as causing harm on it. If a tester demonstrated network reachability but no further effect, the impact is limited to information about reachability. State that clearly rather than implying compromise.

---

## 4. Depth level 3: technical internals

Precise technical impact requires attention to several details.

Confidentiality detail. State the type of information and the scope of what was read. If a proof returned a response containing a fictional record, say that. If a proof only confirmed that a parameter influenced a response, say that instead. Do not upgrade "influence" to "disclosure" without evidence.

Integrity detail. Integrity includes unauthorized modification and loss of trust in information. A finding that lets an attacker change a value may affect downstream decisions. Name the value and the decision. A finding that lacks logging may affect accountability, which is also an integrity concern in CVSS terms.

Availability detail. Distinguish sustained denial from a temporary slowdown. CVSS defines High availability impact as total loss that is sustained or persistent, or a serious partial loss. Low impact means reduced performance or interruptions without complete denial. In a lab, a tester may safely demonstrate a service stop and then restore a snapshot. State that restoration occurred. See [[Cleanup-and-Restoration]] in Module 08.

Privilege detail. Name the identity before and after. If a local account became a system service identity, state that. Reference the privilege model: Linux (user identifier, group identifier, capabilities) or Windows (access token, privileges, integrity level). Module 06 (`06-Operating-System-Security/`) covers these models.

Cross-system detail. If impact reached another system, name the path and the condition. A token from one service that grants access to another service is a subsequent-system integrity and confidentiality impact. FIRST publishes examples of this pattern. See [[CVSS-Scoring-in-Reports]].

Evidence linkage. Every technical impact sentence should point to a captured artifact. If the impact was inferred rather than observed, label it as inference and explain the basis. See [[Evidence-and-Screenshots]].

> [!warning]+ Never expand access just to strengthen a report
>
> If the scope allows demonstrating access but not lateral movement, do not move laterally. A report that is honest about a limited demonstration is professional. A report based on unauthorized expansion is not.

---

## 5. Depth level 4: practical implementation

A tester can write technical impact from the evidence log. The following fictional example is labeled illustrative and contains no real data.

```text
TECHNICAL IMPACT - Fictional example only

Finding: PT-2026-001
Security property: Confidentiality.
Demonstrated effect: A low-privilege lab account sent a request for an
order identifier belonging to a second lab account and received that
record in the response.
Access change: None. The account kept the same privilege level.
System boundary: The effect stayed inside LAB-API-01. No downstream
system was affected in the test.
Not demonstrated: No modification of records, no service disruption,
no bulk extraction, and no access to other services.
Evidence: PT-2026-001-evidence-01.png shows the response body.
CVSS mapping: VC:H, VI:N, VA:N, SC:N, SI:N, SA:N.
```

The objective is a statement that an engineer and a reviewer can verify. There are no code dependencies. To use the format, replace fictional details with verified observations. Expected result: the reader knows exactly what happened and what did not. A common error is to omit the "not demonstrated" line. Limitation: a bounded statement may look less dramatic, but it is more defensible. Defensive relevance: a clear impact statement helps developers build the right regression test.

A second example shows how to write availability impact safely in a lab.

```text
Finding: PT-2026-004
Security property: Availability.
Demonstrated effect: A crafted request caused the lab service on
LAB-WEB-01 to stop responding. The service was restored from a
snapshot after the test.
Access change: None.
System boundary: No other host was affected.
Not demonstrated: Persistence and data loss were not tested.
CVSS mapping: VA:H, SC:N, SI:N, SA:N.
```

Explain the second example in the text: it states a serious effect but bounds it to the lab and records restoration. This is the correct way to document a disruptive proof.

> [!note]+ Code and command labels
>
> Any command used to produce technical impact must be documented with purpose, authorization, syntax, expected output, and limitations. This note does not include offensive commands because the focus is reporting. Tool documentation belongs in Module 05 (`05-Linux-and-Ethical-Hacking-Tools/`).

---

## 6. Depth level 5: advanced practice

Mature reporting teams refine technical impact in several ways.

Impact per asset. In a large engagement, one finding can affect several assets. A table can show which asset carries which impact. This helps owners understand their share of the problem.

Chained impact. When two findings combine, the report describes the chain in a separate paragraph and states the final outcome. Each finding keeps its own bounded impact, and the chain explains the combined effect without double counting. See [[Risk-Prioritization-Report]].

Confirmation levels. Mature reports distinguish direct observation, strong inference, and theoretical possibility. Only direct observation supports a confirmed finding. Labels prevent a reader from treating speculation as fact.

Detection context. In purple team work, technical impact can include whether monitoring detected the activity. This turns the finding into a detection improvement item. See [[Red-Team-vs-Blue-Team-vs-Purple-Team]] in Module 01.

Safety linkage. For systems with physical effects, technical impact must state the path from the flaw to a possible safety consequence. Use the CVSS Safety metrics and explain them in words. See [[CVSS-Scoring-in-Reports]].

Evidence integrity. Some teams hash evidence files so a reviewer can confirm they were not altered. The impact statement can reference the hash identifier. This is useful when a report may be challenged. See [[Evidence-and-Screenshots]].

> [!important]+ Technical impact is the anchor of the finding
>
> Severity, business impact, and remediation all depend on an accurate technical impact statement. Write it from evidence, bound it honestly, and list what was not demonstrated.

---

## 7. Common mistakes and how to avoid them

- Claiming impact that was not demonstrated. Fix: list what was not tested.
- Confusing reach with compromise. Fix: state the exact effect observed.
- Ignoring privilege boundaries. Fix: name the identity before and after.
- Treating a slowdown as total denial. Fix: distinguish performance loss from service loss.
- Forgetting the subsequent system boundary. Fix: say whether another system was affected.
- Omitting evidence references. Fix: link each impact sentence to an artifact.
- Expanding access during testing to strengthen the report. Fix: respect scope.

---

## 8. How this note connects to the rest of Module 09

This note pairs with [[Business-Impact]] and supports [[Findings-Structure]], [[CVSS-Scoring-in-Reports]], [[Evidence-and-Screenshots]], and [[Technical-Summary]]. Earlier phase material is in `Post-Exploitation/Impact-Assessment.md` and `Post-Exploitation/Demonstrating-Access-vs-Impact.md`.

---

## 9. Worked example: bounded impact for four findings

The following fictional scenario shows how a tester writes technical impact without overclaiming. All values are fictional.

Finding PT-2026-001 is an access control issue on LAB-API-01. The tester sends a request for another user's order identifier with a low-privilege lab account and receives the record. The technical impact statement says: "Confidentiality impact on the vulnerable system. One record of a type the caller should not read was returned in the lab. No integrity impact, availability impact, privilege change, or effect on a subsequent system was observed." The statement then lists what was not demonstrated: bulk extraction, modification, and access to other services. This bounded wording maps cleanly to the CVSS (Common Vulnerability Scoring System) v4.0 metrics VC:H with all other impact metrics None.

Finding PT-2026-002 is a browser-side issue on LAB-WEB-01. The tester submits a harmless marker into a feedback field and observes it rendered as active content when the page is viewed in the lab. The technical impact statement says: "The submitted marker executed in the lab browser when the feedback page was viewed. The effect stayed in the user's browser session. No server data was read or changed, and no other user's session was accessed." In CVSS v4.0, this pattern may be scored as Subsequent System integrity and confidentiality impact rather than Vulnerable System impact, because the browser is a different system from the web application. See [[CVSS-Scoring-in-Reports]].

Finding PT-2026-004 is an availability issue on LAB-WEB-01. A crafted request stops the lab service. The statement says: "The service stopped responding during the test and was restored from a snapshot. Access to the service was fully denied while the condition lasted. No data was read or changed and no other host was affected." The statement records restoration so a reader knows the test was controlled.

Finding PT-2026-007 is a local permission issue on LAB-LINUX-01. The tester writes a marker to a copy of a configuration file. The statement says: "A non-privileged lab user could write a marker to a copy of the configuration file. The original file was not changed. No privilege change was demonstrated." The statement avoids claiming code execution, which was not tested.

A reviewer compares each statement with its evidence. Every claim has a source. Every absence claim is honest. The findings keep their original ratings even when the lab impact looks small, because severity comes from the defined vector rather than from the laboratory setting.

---

## 10. Technical impact and the system boundary

Understanding the system boundary is the hardest part of technical impact.

Vulnerable system. This is the system that contains the flaw. If an API handler fails to check ownership and the API returns another user's record, the vulnerable system is the API service. Impact inside that service uses VC, VI, and VA in CVSS v4.0.

Subsequent system. This is a different system that suffers impact as a result. If a token issued by the vulnerable application grants access to a separate service, that separate service is a subsequent system. Impact there uses SC, SI, and SA. FIRST publishes examples of this pattern.

Browser-side effects. A script that runs in a user's browser after a web application reflects input is often modeled as impact on the browser, which is a subsequent system relative to the server application. The report should name both systems in words so the vector makes sense.

Shared infrastructure. If a flaw in one virtual machine affects the hypervisor or other guests, the boundary crosses. State the path and the condition. Do not assume a cross-boundary impact without evidence.

Human safety. For systems that interact with the physical world, impact can include a predictable safety consequence. CVSS v4.0 provides Safety metrics for this case. State the path from the technical effect to the safety concern in words. See [[CVSS-Scoring-in-Reports]].

A report should never set subsequent impact values to raise a score. If the effect was not observed or convincingly inferred, keep those values None and say why. Technical impact is a description of what happened, not an argument. See [[Quality-Checklist]].

---

## 11. Quick reference for technical impact

A technical impact statement must separate four things. Name the security property affected. Name the exact effect observed. Name the identity before and after if privileges changed. Name the system boundary: vulnerable system, subsequent system, or both. Then state what was not demonstrated.

Use the CIA model as a checklist. Confidentiality means unauthorized reading. Integrity means unauthorized change or loss of trust. Availability means loss or reduction of a service. A single finding can affect more than one property, but each claim needs evidence. If only reading was demonstrated, do not claim modification.

Connect the statement to the CVSS (Common Vulnerability Scoring System) v4.0 metrics. Confidentiality impact on the vulnerable system maps to VC. Impact on a downstream system maps to SC, SI, or SA. A privilege change maps to the Privileges Required and impact metrics. This mapping makes the score reproducible. See [[CVSS-Scoring-in-Reports]].

Do not expand access during testing to strengthen the report. If scope allows demonstrating access but not lateral movement, stop at demonstration. A bounded report is professional. A report built on unauthorized expansion is not. See [[Proof-of-Concept]] and [[Testing-Limitations]].

---

## Final reminder

Technical impact is the anchor of the finding. If it is wrong, every later field inherits the error. Write it from evidence, name the exact effect, state the system boundary, and list what was not demonstrated. A bounded statement is a strength. A broad claim unsupported by evidence is a liability.

Use the system-boundary question as a final check. Did the effect stay inside the system that contains the flaw, or did it reach another system? The answer determines whether Subsequent System metrics are None or carry impact. Do not guess. If the boundary was not tested, say that the effect was observed only in the tested system. See [[CVSS-Scoring-in-Reports]] and [[Quality-Checklist]].

---

## References

- [NIST Special Publication 800-115, Technical Guide to Information Security Testing and Assessment](https://csrc.nist.gov/pubs/sp/800/115/final) — NIST, 2008. Accessed 2026-11-26.
- [CVSS v4.0 Specification Document, version 1.2](https://www.first.org/cvss/v4.0/specification-document) — FIRST. Accessed 2026-11-26.
- [CVSS v4.0 User Guide](https://www.first.org/cvss/v4.0/user-guide) — FIRST. Accessed 2026-11-26.
- [OWASP Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/) — OWASP. Accessed 2026-11-26.
- [MITRE ATT&CK](https://attack.mitre.org/) — MITRE. Accessed 2026-11-26.
- [OWASP API Security Top 10 2023](https://owasp.org/API-Security/editions/2023/en/0x11-t10/) — OWASP, 2023. Accessed 2026-11-26.
