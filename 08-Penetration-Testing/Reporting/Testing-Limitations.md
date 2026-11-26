---
title: Testing Limitations
aliases:
  - Report Limitations
  - Assessment Limitations
tags:
  - penetration-testing
  - reporting
  - coverage
type: concept
status: reviewed
created: 2026-11-26
updated: 2026-11-26
category: Reporting
difficulty: beginner
---

# Testing Limitations

> [!info]+ Key idea
>
> A testing limitation is a condition that reduced coverage or prevented a technique during an authorized assessment. Reporting limitations honestly stops readers from treating a partial test as a clean bill of health.

> [!warning]+ Authorization boundary
>
> This note teaches how to document gaps. It does not authorize testing outside the agreed scope. All examples are fictional. Never use a limitation as an excuse to test an unapproved asset, and never hide a gap to make a report look stronger.

---

## 1. What a testing limitation is

A testing limitation is any factor that made the assessment less complete than planned. Common examples include missing credentials, a short testing window, an excluded network segment, a system that was unavailable, a cloud provider rule that prohibited an activity, a control that blocked tester traffic, or a client request to avoid a disruptive check.

Limitations are different from exclusions. An exclusion is a boundary agreed before testing. A limitation is an obstacle discovered during testing. Both appear in a report, but in different places. Exclusions usually sit in the scope section; limitations get their own section. See [[Scope-and-Methodology-Report]].

Limitations are also different from findings. A finding is a verified weakness. A limitation is a gap in coverage. A limitation is not evidence that a system is secure, and it is not evidence that a system is vulnerable. It simply defines what the report cannot say.

The purpose of the section is honest calibration. A reader who knows the limitations can judge how much weight to give a clean result. A report with no findings but major limitations says little. A report with clear limitations and a verified High finding still delivers value. See [[Executive-Summary]].

> [!note]+ Terminology note
>
> Coverage means the portion of the agreed scope that was actually examined. Full coverage of a small scope is possible. Full coverage of a large dynamic environment is rarely possible. State coverage in terms of what was tested, not as a percentage unless the measurement method is defined.

---

## 2. Depth level 1: fundamentals in practice

A beginner can identify limitations by asking what stopped the tester from doing the planned work.

1. Access limits. Were credentials, accounts, or network paths missing?
2. Time limits. Was the window shorter than needed?
3. Scope limits. Were relevant assets excluded by the client?
4. Technical limits. Did a service crash, a control block traffic, or a tool fail?
5. Policy limits. Did a cloud provider or a third-party rule prohibit an activity?

Imagine a fictional assessment of a customer portal and an API. The tester received one low-privilege account for the portal but no account for the API. The testing window was three days instead of the requested five. The finance network was excluded in the ROE. The web application firewall (WAF, a security control that filters web traffic) blocked some automated requests, so the tester reduced the request rate. Each of these is a limitation and belongs in the section.

A simple limitation statement has three parts: what was blocked, why it matters, and what was done instead. For example: "Authenticated API testing was not performed because no test account was provided. As a result, this report does not cover authorization flaws that require a logged-in API user. Unauthenticated endpoints were tested." That statement is honest, short, and actionable.

A common beginner mistake is to write "no limitations" when gaps existed. If a tool produced no results on a service, that may be a tool limitation, not a secure system. Another mistake is to list a limitation without explaining its effect. A reader needs to know what conclusion is not supported.

> [!important]+ A limitation is not a weakness
>
> Do not record a missing control as a limitation. If a security control is absent and that absence creates risk, it is a finding. A limitation is something that prevented the tester from checking, not something the tester found.

---

## 3. Depth level 2: core theory and mechanisms

Limitations work as a confidence modifier. They tell the reader how far to trust the negative results in the report.

```mermaid
flowchart TD
  A["Agreed scope"] --> B["Planned techniques"]
  B --> C["Obstacles encountered"]
  C --> D["Limitation recorded"]
  B --> E["Techniques completed"]
  E --> F["Confirmed findings"]
  F --> G["Report conclusions"]
  D --> H["Confidence boundary"]
  H --> G
```

The diagram shows two paths. Completed techniques produce findings. Obstacles produce a confidence boundary. Both feed the conclusions. A tester who ignores the obstacle path produces conclusions that look stronger than the evidence supports.

Three mechanisms make a limitations section useful. The first is specificity. "Some testing was limited" is useless. "Authenticated testing of LAB-API-01 was not performed" is useful. The second is consequence. Each limitation should state which conclusion it affects. The third is mitigation. If the tester used an alternative approach, say so. For example, "automated requests were rate-limited by the WAF, so the tester replayed a representative set manually."

Limitations also affect scoring and priority. If a finding was confirmed on a tested asset, its score stands. But if a reader wants to know about untested assets, the limitation prevents a claim. In CVSS v4.0, environmental metrics can reflect compensating controls, but they cannot turn an untested asset into a tested one. See [[CVSS-Scoring-in-Reports]].

There is a relationship to retesting. A limitation can be resolved before a retest. If credentials are provided later, the retest can cover the gap. The retest report should then state that the earlier limitation is closed. See [[Retesting-Reports]].

> [!note]+ Distinguish three cases
>
> Case one: an activity was prohibited by the ROE, so it was never attempted. That is an exclusion. Case two: an activity was attempted but blocked by a technical control. That is a limitation. Case three: an activity was attempted and revealed a weakness. That is a finding. Keeping the three cases separate prevents reporting errors.

---

## 4. Depth level 3: technical internals

Several technical details make a limitations section precise.

Credential gaps. State the account type that was missing, not just "no credentials." For example, "no low-privilege API token was provided." This tells the reader exactly which privilege level was untested. In CVSS v4.0, Privileges Required (PR) has values None, Low, and High. A gap in Low-privilege testing means the tester could not confirm findings that require PR:L.

Network reachability. If a host was unreachable, record the observed behavior without inventing a cause. Write "TCP (Transmission Control Protocol) connections to the host timed out from the tester network." Do not write "the host was down," because a firewall may have filtered the traffic. Port state interpretation is covered in Module 04 (`Enumeration/`).

Rate limits and time windows. Record the agreed rate limit and whether traffic was throttled. This matters because slow or reduced scanning can miss services. State the actual duration of testing, not just the planned window.

Tool failures. If a tool crashed or produced unreliable output, say so. Name the tool class and the symptom. Do not paste a fabricated error message. If the error was captured, include it as evidence. Label anything not captured as illustrative.

Third-party restrictions. Cloud providers and service providers may prohibit certain tests. Record the rule that applied and how it was followed. Module 02 (`Rules-of-Engagement/`) covers cloud and third-party restrictions in detail.

Compensating activity. For each limitation, state what was done instead. If authenticated testing was impossible, perhaps configuration files were reviewed. If active scanning was blocked, perhaps passive evidence was collected. This preserves value from the engagement.

> [!warning]+ Never fabricate a limitation or a cause
>
> Do not invent a blocker to explain why no findings were produced. Do not guess why a host was unreachable. Record only what was observed and what was agreed. Honest uncertainty is acceptable; invented certainty is not.

---

## 5. Depth level 4: practical implementation

A tester can write a limitations section from the activity log. The following fictional example is labeled illustrative and contains no real data.

```text
TESTING LIMITATIONS - Fictional example only

1. Authenticated API testing was not performed on LAB-API-01. No test
   token was provided in the rules of engagement. Consequence: this
   report does not cover weaknesses that require an authenticated API
   identity. Alternative: unauthenticated endpoints were tested and
   static configuration review was performed where the client supplied
   documentation.

2. The finance network was excluded by the client and was not touched.
   Consequence: no conclusion is offered about that network.

3. Automated web requests were throttled by a traffic filter on
   LAB-WEB-01. The tester reduced the request rate and replayed a
   representative set of requests manually. Consequence: coverage of
   deep, multi-step workflows was reduced.

4. LAB-DB-01 was unreachable from the tester network during the window.
   Observed behavior: TCP connection attempts timed out. Cause was not
   determined. Consequence: database-layer testing was not performed.
```

The objective is transparent calibration. There are no code dependencies. To use the format, replace the fictional details with logged facts. Expected result: a reader can see exactly which conclusions are unsupported. A common error is to write a limitation without a consequence statement. Limitation: too many detailed limitations can make a report hard to read; keep each entry short and group similar ones. Defensive relevance: operations teams can use the section to see where their controls affected testing.

A small script can check that every limitation entry has a consequence line.

```python
# Purpose: check that each limitation has a consequence statement.
# Environment: local folder. Status: NOT_TESTED.

from pathlib import Path

lines = Path("limitations.md").read_text(encoding="utf-8").splitlines()
entries = [i for i, line in enumerate(lines) if line[:3] in {"1. ", "2. ", "3. ", "4. "}]
for start in entries:
    block = " ".join(lines[start:start + 6]).lower()
    print(start + 1, "has consequence:", "consequence" in block)
```

The objective is completeness, not complex automation. The dependency is the Python standard library. Run it in a folder containing `limitations.md`. Expected output is one line per entry. A common error is that numbered lines inside a paragraph confuse the check; keep entries clearly numbered. Limitation: the check is textual and cannot verify accuracy. Security implication: store drafts in an access-controlled location.

> [!note]+ Validation label
>
> The script is marked NOT_TESTED because it was not executed for this note.

---

## 6. Depth level 5: advanced practice

Mature teams handle limitations as managed risk information.

Pre-engagement reduction. Many limitations can be removed before testing starts. Requesting accounts, confirming network paths, and agreeing on adequate windows during pre-engagement reduces gaps. See [[Pre-engagement-Activities]] in Module 01.

Limitation tracking. During a long engagement, the tester keeps a live list of obstacles. At the end, each obstacle is either resolved, recorded as a limitation, or escalated to the client. This prevents last-minute omissions.

Customer decisions. Sometimes the client chooses to keep a limitation. For example, they may refuse to provide credentials. The report records the client decision and the resulting coverage gap. This protects the tester.

Retest closure. A retest can close a limitation if the missing access is supplied. The retest report states which earlier limitations were addressed. If a limitation remains, it is carried forward. See [[Retesting-Reports]] and [[Retest-Report-Template]].

Coverage metrics. Some programs define coverage as a percentage of agreed test cases completed. If a percentage is reported, the method of calculation must be stated. An undefined percentage is meaningless.

Contractual relevance. Limitations can affect whether a client accepts a report. Clear wording reduces disputes because the boundary was stated before delivery. This is part of professional practice. See [[Professional-Ethics-and-Legal-Responsibilities]] in Module 01.

> [!important]+ Honesty strengthens the report
>
> A report that admits gaps is more credible than one that appears perfect. Readers trust a tester who states what was not done. Trust is the long-term asset of a professional assessor.

---

## 7. Common mistakes and how to avoid them

- Writing "no limitations" when access was missing. Fix: review the activity log.
- Listing a missing control as a limitation. Fix: make it a finding if it creates risk.
- Guessing the cause of a failure. Fix: record observed behavior only.
- Omitting the consequence statement. Fix: add one sentence per limitation.
- Combining a limitation with a finding. Fix: keep them in separate sections.
- Hiding a gap to protect the report's image. Fix: transparency is a professional duty.
- Forgetting to close limitations during retest. Fix: carry them into the retest checklist.

---

## 8. How this note connects to the rest of Module 09

This note pairs with [[Scope-and-Methodology-Report]] and informs [[Executive-Summary]], [[Technical-Summary]], [[Risk-Prioritization-Report]], and [[Retesting-Reports]]. Coverage concepts are in [[Penetration-Testing-Lifecycle]] and [[Evidence-Collection]] in Module 01.

---

## 9. Worked example: a limitations section under pressure

The following fictional scenario shows how a tester writes limitations when a test did not go as planned. All values are fictional.

A lab engagement has a five-day window. On day one, the tester discovers that the API service requires a token that was not provided. The tester asks the client contact and receives a reply that no token will be available during this engagement. This is a limitation discovered during testing, not an exclusion agreed in advance. The tester records the request, the reply, and the time.

On day two, a traffic filter begins throttling automated web requests. The tester reduces the request rate and replays a representative set manually. The filter is a technical obstacle, not a policy exclusion. The tester records the observed behavior without guessing the product or configuration that caused it.

On day three, the database host becomes unreachable. The tester records that TCP connection attempts timed out from the tester network. The tester does not write that the host was down, because a filter could have produced the same observation. The cause is recorded as not determined.

On day four, the testing window ends early because of an operational incident unrelated to the test. The tester stops work and notifies the client through the agreed channel. The shorter window is recorded as a limitation with its consequence.

When the report is written, the limitations section contains four entries. Each entry names the obstacle, the consequence, and the alternative approach. The first says that authenticated API testing was not performed and that no conclusion is offered about flaws requiring a logged-in API identity; unauthenticated endpoints were tested instead. The second says that automated requests were throttled and that a representative set was replayed manually, reducing coverage of deep workflows. The third says that database-layer testing was not performed and that the cause of unreachability was not determined. The fourth says that the window ended early and that later phases were compressed.

The executive summary carries a short version. It says that the assessment did not cover authenticated API functions or the database layer and that no conclusion is offered about those areas. This prevents a reader from treating the clean parts of the report as full assurance.

A reviewer checks that the limitations section agrees with the methodology section. The methodology says web and API testing were performed. The limitations say authenticated API testing was not performed. Both statements are true together. Removing either would mislead. See [[Final-Report-Review]].

---

## 10. Common patterns and their honest wording

Certain limitations appear often. The following patterns show wording that stays accurate.

Missing credentials. Write "no low-privilege API token was provided in the rules of engagement." Add "this report does not cover weaknesses that require an authenticated API identity." Avoid "the API was secure for users" because no user testing happened.

Excluded by agreement. Write "the finance network was excluded by the client and was not touched." Add "no conclusion is offered about that network." This is an exclusion, so it belongs in the scope section, with a cross-reference in limitations if it materially affects interpretation.

Blocked by control. Write "automated requests were throttled by a traffic filter; the tester reduced the rate and replayed a representative set manually." Avoid naming a vendor or setting unless it was observed. Add the consequence: "coverage of deep multi-step workflows was reduced."

Unreachable asset. Write "TCP connection attempts from the tester network timed out during the window; the cause was not determined." Avoid "the host was offline" unless confirmed.

Provider restriction. Write "the cloud provider prohibited load testing, so availability under load was not assessed." Cite the provider rule if available. See [[Cloud-Provider-Restrictions]] in Module 02.

Tool failure. Write "the scanning tool stopped during the database check; the result for that host was not used." Do not paste an invented error message. If a real error was captured, reference it by identifier.

Time pressure. Write "the agreed window was reduced from five days to three; later phases were compressed." Add which techniques were affected. Avoid a vague phrase such as "time constraints applied."

Honest wording has three parts: what happened, why it matters, and what was done instead. A limitation entry missing any part is incomplete. A report with no limitations at all should be treated with suspicion, because most assessments have some gap. See [[Quality-Checklist]].

---

## 11. Quick reference for limitations

Each limitation entry should answer four questions. What was blocked? When was it discovered? Why does it matter? What was done instead? A limitation without the third question is a note rather than a useful disclosure. A limitation without the fourth question leaves the reader wondering whether the tester simply stopped.

Use the right category. A boundary agreed before testing is an exclusion and belongs in the scope section. An obstacle discovered during testing is a limitation. A verified weakness is a finding. Mixing the three produces a report that a reader cannot interpret.

Calibrate the conclusion. If authenticated testing was impossible, the report cannot claim that authorization flaws are absent. If a host was unreachable, the report cannot claim that the host is secure. A clean result is meaningful only inside the covered area.

State limitations in the executive summary when they materially change the assurance. A hidden gap that changes the meaning of a clean result is a serious reporting failure. See [[Executive-Summary]] and [[Final-Report-Review]].

---

## References

- [NIST Special Publication 800-115, Technical Guide to Information Security Testing and Assessment](https://csrc.nist.gov/pubs/sp/800/115/final) — NIST, 2008. Accessed 2026-11-26.
- [OWASP Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/) — OWASP. Accessed 2026-11-26.
- [CVSS v4.0 Specification Document, version 1.2](https://www.first.org/cvss/v4.0/specification-document) — FIRST. Accessed 2026-11-26.
- [Penetration Testing Execution Standard](https://www.pentest-standard.org/) — PTES contributors. Accessed 2026-11-26.
- [MITRE ATT&CK](https://attack.mitre.org/) — MITRE. Accessed 2026-11-26.
- [OWASP API Security Top 10 2023](https://owasp.org/API-Security/editions/2023/en/0x11-t10/) — OWASP, 2023. Accessed 2026-11-26.
