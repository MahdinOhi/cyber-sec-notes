---
title: Responsible Disclosure
aliases:
  - Coordinated Vulnerability Disclosure
  - CVD
tags:
  - penetration-testing
  - reporting
  - ethics
type: concept
status: reviewed
created: 2026-11-26
updated: 2026-11-26
category: Reporting
difficulty: intermediate
---

# Responsible Disclosure

> [!info]+ Key idea
>
> Responsible disclosure means reporting a weakness privately to the party that can fix it, giving them a reasonable time to act, and coordinating any public release. The goal is to reduce risk, not to create publicity.

> [!warning]+ Authorization boundary
>
> This note describes coordination practice, not permission to test third-party systems. Only report weaknesses you found inside authorized work or through a program that invites reports. All examples are fictional. Do not publish a proof of concept before coordination.

---

## 1. What responsible disclosure is

Responsible disclosure, also called coordinated vulnerability disclosure (CVD), is a process for reporting a security weakness to the organization that can fix it. The reporter gives private notice, the organization investigates and remediates, and both sides agree on public communication if any.

The alternative, sometimes called full disclosure, is immediate public release. Full disclosure can increase harm because attackers may exploit the flaw before a fix exists. Coordinated disclosure gives the defender a head start. This is why many organizations publish a vulnerability disclosure policy (VDP), a document that explains how to report flaws and what reporters can expect.

Disclosure matters in penetration testing when a finding involves a third-party product or service. The client may use software from another vendor. The tester cannot fix that vendor's code. The finding must reach the vendor through a responsible channel. See [[References-in-Reports]] for citing the resulting advisory.

Disclosure also matters for internal findings. A tester who posts a client's flaw on social media has violated trust and possibly the contract. Internal findings belong in the report and in agreed communication channels. See [[Professional-Ethics-and-Legal-Responsibilities]] in Module 01.

> [!note]+ Terminology note
>
> An embargo is an agreed period during which details are not published. It gives the vendor time to produce and deploy a fix. Teams often refer to an agreed disclosure date rather than a fixed number of days, because complex fixes take longer.

---

## 2. Depth level 1: fundamentals in practice

A beginner can follow a simple disclosure flow.

1. Confirm who owns the affected product or service.
2. Find the owner's security contact or disclosure policy.
3. Send a private, factual report with reproduction steps and evidence.
4. Agree on an investigation and remediation timeline.
5. Keep communication private until a fix is available or a date is agreed.
6. Publish only what was agreed, and credit appropriately if desired.

Imagine a fictional finding in a third-party library used by a client application. The tester confirms the library vendor. The vendor publishes a security contact. The tester sends a private report with a harmless proof and a CVSS (Common Vulnerability Scoring System) v4.0 vector. The vendor confirms receipt and asks for thirty days. The tester waits, then checks whether a fix is available. No public post occurs during that period. That is responsible disclosure at the fundamentals level.

A second example: a finding in the client's own application. There is no external vendor. The disclosure path is internal: report to the client contact, support remediation, and keep the report confidential. No public disclosure occurs unless the client chooses it.

A third example: a bug bounty program. The program invites reports and defines rules. The tester follows those rules exactly, including scope and disclosure terms. Read the program documentation before participating.

Notice that each flow starts with identifying the right recipient. Sending a flaw to the wrong party wastes time and can expose the information.

> [!important]+ Private first, public later
>
> The default order is private notice, then remediation, then agreed public release. Skipping the private step can harm users. If no channel exists, document the attempt and seek guidance before publishing.

---

## 3. Depth level 2: core theory and mechanisms

Responsible disclosure balances several interests.

```mermaid
flowchart TD
  A["Weakness found"] --> B["Identify owner"]
  B --> C["Private report"]
  C --> D["Vendor triage"]
  D --> E["Fix developed"]
  E --> F["Fix deployed"]
  F --> G["Agreed public note"]
  D --> H["Dispute or no response"]
  H --> I["Escalate via trusted channel"]
  I --> G
```

The diagram shows the normal path and the fallback when communication fails. Even the fallback favors trusted channels over public posting. FIRST publishes multi-party coordination guidelines for complex cases involving several vendors. See the references below.

Three mechanisms matter. The first is need-to-know. Information about a flaw is shared only with parties who can act on it. The second is minimization. A disclosure report includes enough detail to reproduce, but not a weaponized artifact. Third is timeline management. Both sides record dates so expectations are clear.

Disclosure interacts with severity and threat intelligence. A flaw in the CISA KEV (Known Exploited Vulnerabilities catalog) or with high FIRST EPSS (Exploit Prediction Scoring System) probability may need faster coordination. The catalog changes daily, so never quote a fixed count. See [[Risk-Prioritization-Report]].

Disclosure also interacts with the penetration test report. The report records the finding and notes that a vendor notification was sent. It does not include private email content unless agreed. The report may cite the vendor advisory after publication. See [[References-in-Reports]].

> [!note]+ Multi-party coordination
>
> Some flaws affect several vendors. FIRST's multi-party guidelines describe how to coordinate them. The reporter should avoid naming one vendor publicly before others are ready. This is a specialist situation that benefits from an established coordination center.

---

## 4. Depth level 3: technical internals

A good disclosure report has specific technical content.

Recipient identification. Use the vendor's published security contact or disclosure policy. Do not send to a general support address if a security channel exists. Record the date and method of contact.

Report contents. Include a short description, the affected product and version, the impact, reproduction steps, a harmless proof, and a CVSS v4.0 vector with its score label. State that the information is confidential and being shared for remediation. Do not include client data or client-specific secrets.

Proof safety. Provide a minimal proof. A marker or a single crafted request is enough. Do not include a wormable exploit or a payload that affects real systems. See [[Proof-of-Concept]].

Evidence handling. Keep evidence in a controlled folder. Share only what the vendor needs. If the vendor asks for more, confirm the channel is secure. See [[Evidence-and-Screenshots]].

Timeline records. Record the first report date, acknowledgment, requests for information, proposed fix date, and publication date. These records protect both sides if expectations differ.

Credit and attribution. Some reporters want credit in the advisory. State this politely and accept the vendor's policy. Credit is optional; remediation is the goal.

Legal considerations. Some jurisdictions and contracts restrict disclosure. If uncertain, seek guidance from the client's legal function. Do not give legal advice yourself. See [[Professional-Ethics-and-Legal-Responsibilities]] in Module 01.

Traffic Light Protocol. FIRST publishes the Traffic Light Protocol (TLP), a set of labels for sharing sensitive information. Labels such as TLP:RED and TLP:AMBER tell recipients how widely they may share. Use TLP when coordinating with multiple parties. See FIRST TLP documentation in the references.

> [!warning]+ No public proof before coordination
>
> Do not post a working exploit, a paste, or a video before the agreed date. Even a harmless proof can be adapted by others. Patience is part of responsible practice.

---

## 5. Depth level 4: practical implementation

A tester can use a short template for a private disclosure report. The following fictional example is labeled illustrative and contains no real data.

```text
PRIVATE DISCLOSURE REPORT - Fictional example only

To: vendor security contact [fictional address]
Subject: Confidential vulnerability report - fictional library

We are reporting a weakness found during authorized testing in a lab.
This information is shared privately for remediation.

Product: Fictional Library 2.1
Weakness: A crafted input causes the parser to return data from a
previous request in the same worker process.
Impact: Confidentiality impact on the vulnerable service. No
availability or integrity impact was observed.
Score: High, CVSS-B 7.1
Vector: CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N

Reproduction:
1. Start the lab service with the documented configuration.
2. Send a valid request with a low-privilege lab account.
3. Send the crafted request described in the attached harmless proof.
4. Observe that the response contains data from the earlier request.

Proof: attached script prints a label and does not modify data.
Evidence: redacted response capture included.
Handling: please treat as confidential. We request acknowledgment and
a proposed remediation timeline.
```

The objective is a private, actionable report that the vendor can triage. There are no code dependencies. To use the format, replace fictional details with verified facts. Expected result: an acknowledgment and a coordination timeline. A common error is including client-specific data. Limitation: the reporter cannot control vendor timing. Defensive relevance: a clear report speeds up remediation for all users of the product.

A second practical tool is a timeline log.

```text
DISCLOSURE TIMELINE - Fictional example only

2026-11-02 - Private report sent to vendor security contact.
2026-11-03 - Vendor acknowledged receipt.
2026-11-08 - Vendor requested a second proof variant.
2026-11-09 - Second harmless proof supplied.
2026-11-20 - Vendor confirmed a fix in release 2.2.
2026-11-26 - Fix verified in lab. Agreed public note scheduled.
```

Explain the log in the text: it records who did what and when, which is useful if expectations differ later. See [[Retesting-Reports]] for verifying the vendor fix.

> [!note]+ Validation label
>
> These examples are fictional. Do not treat the dates or values as real events.

---

## 6. Depth level 5: advanced practice

Mature disclosure practice includes formal programs and governance.

Vulnerability disclosure policy. Organizations publish a VDP that defines scope, safe harbor language, contact methods, and expected timelines. Reporters should read it before testing. If no policy exists, the tester should avoid testing that product or seek written permission.

Bug bounty programs. These programs define rewards and rules. They often use a platform that handles disclosure and communication. The tester must follow the program scope exactly.

Coordination centers. FIRST members and national computer security incident response teams can help when a vendor is unresponsive or several vendors are involved. Use trusted channels rather than public pressure.

Embargo discipline. Public release after an embargo should include the fix information and a safe upgrade path. The note should not include a working exploit unless the vendor agrees.

Client relationship. When a finding affects a third-party product used by the client, keep the client informed. The client may have a support contract that provides a faster path. See [[Communication-and-Escalation]] in Module 02.

Program metrics. Mature teams track time to acknowledgment, time to fix, and publication outcomes. This data improves future coordination decisions.

> [!important+] The goal is a fix, not a headline
>
> Responsible disclosure measures success by reduced risk to users. Public credit is secondary. Keep communication private, proportional, and factual.

---

## 7. Common mistakes and how to avoid them

- Posting a flaw publicly before notifying the owner. Fix: private first.
- Sending a report to the wrong contact. Fix: use the published security channel.
- Including client data in a vendor report. Fix: use fictional or redacted values.
- Publishing a weaponized proof. Fix: send a minimal harmless proof.
- Ignoring an agreed embargo. Fix: record dates and honor them.
- Testing a third party without permission. Fix: stay in authorized scope.
- Giving legal advice. Fix: refer to the client's legal function.

---

## 8. How this note connects to the rest of Module 09

This note uses [[Proof-of-Concept]], [[Evidence-and-Screenshots]], [[References-in-Reports]], [[Risk-Prioritization-Report]], and [[Retesting-Reports]]. Ethical context is in [[Professional-Ethics-and-Legal-Responsibilities]] in Module 01.

---

## 9. Worked example: coordinating a third-party finding

The following fictional scenario shows how a tester handles a flaw in a product the client uses. All values are fictional.

During an authorized lab assessment, a tester finds that a fictional library used by the client application mishandles a crafted input. The tester verifies the behavior in the lab with a harmless proof. The software belongs to an external vendor, so the tester cannot fix it. The tester raises the issue with the client contact and confirms that the library is third party.

The tester looks for the vendor's published security contact and finds a vulnerability disclosure policy. The policy defines the scope, a safe harbor statement, and an expected response time. The tester reads it before sending anything. No public post is made.

The private report contains a short description, the affected product and version, the impact, reproduction steps, a harmless proof, and a CVSS (Common Vulnerability Scoring System) v4.0 vector with its score label. The report uses fictional values only. It states that the information is confidential and shared for remediation. It does not include the client's name, configuration, or data.

The vendor acknowledges receipt two days later and asks for a second proof variant. The tester supplies it through the same channel. The vendor confirms a fix in a later release. The tester verifies the fix in the lab under the original authorization and records a retest note. See [[Retesting-Reports]].

An agreed public note is published after the fix is available. The note describes the weakness and the fixed version. It does not include a working exploit. The tester receives credit because the vendor's policy allows it, but the tester treats credit as secondary to the fix.

The client report records the finding and states that a vendor notification was sent. It cites the vendor advisory after publication with an access date. It does not include private email content. See [[References-in-Reports]].

---

## 10. Disclosure decisions and records

Several decisions shape a disclosure process.

Who owns the flaw? If it is the client's own code, the path is internal. If it belongs to a vendor, use the vendor's security channel. If several vendors are involved, consider a coordination center and FIRST's multi-party guidelines. See the references below.

What channel is authorized? Use a published security contact or a program platform. Do not send a flaw to a general support queue if a security channel exists. Record the date and method of contact.

How much detail is shared? Enough to reproduce and fix. A minimal harmless proof is appropriate. A weaponized exploit is not. Do not include client data or secrets. See [[Proof-of-Concept]].

What is the timeline? Record the first report, acknowledgment, requests for information, fix date, and publication date. An agreed date is better than an assumed number of days because complex fixes take longer.

What about silence? If a vendor does not respond, escalate through a trusted channel rather than posting publicly. A national computer security incident response team or a coordination center may help. Document every attempt.

What about legal limits? Some jurisdictions and contracts restrict disclosure. If unsure, ask the client's legal function. Do not give legal advice. See [[Professional-Ethics-and-Legal-Responsibilities]] in Module 01.

What about sharing labels? FIRST publishes the Traffic Light Protocol (TLP), which labels information by how widely it may be shared. Use it when several parties are involved. Cite the FIRST TLP page with an access date.

A disciplined disclosure process protects users and preserves trust. The measure of success is a deployed fix, not attention. See [[Quality-Checklist]] and [[Executive-Summary]].

---

## 11. Disclosure checklist at a glance

Before sending anything, answer six questions. Who owns the flaw? Is there a published security contact or policy? Is the testing that found it authorized? What is the minimum detail needed to reproduce? What is the agreed handling of the information? What is the contact for follow-up?

A private report contains a short description, affected product and version, impact, reproduction steps, a harmless proof, and a CVSS (Common Vulnerability Scoring System) v4.0 vector with score and label. It does not contain the client's data, configuration, or secrets. It states that the information is confidential. See [[Proof-of-Concept]].

Record dates. First report, acknowledgment, requests for information, fix availability, verification, and agreed publication. A timeline protects both sides when expectations differ. It also helps a future tester understand the history.

Respect the embargo. Do not publish a working exploit before the agreed date. Do not post partial details that let others reconstruct the flaw. A public note after the fix should describe the weakness and the fixed version. Credit is optional and governed by the vendor's policy.

Use trusted channels when a vendor is silent. FIRST members and national response teams can help with coordination. FIRST publishes multi-party guidelines and the Traffic Light Protocol for handling sensitive information. See the references below.

Keep the client informed. If a third-party product in the client's environment is affected, the client may have a support path that is faster than a public report. Record that communication in the engagement records. See [[Communication-and-Escalation]] in Module 02.

Success is a deployed fix. Public attention is not the goal. A careful process protects users and preserves the trust that makes future assessments possible. See [[Professional-Ethics-and-Legal-Responsibilities]] in Module 01.

---

## Final reminder

Responsible disclosure measures success by reduced risk to users. Report privately first, share the minimum useful detail, record dates, respect the agreed embargo, and escalate through trusted channels when a vendor is silent. Do not test third-party systems without permission. Do not publish a working exploit before coordination. See [[Proof-of-Concept]] and [[Quality-Checklist]].

A useful final question is whether the disclosure record would make sense to an auditor a year later. Can they see who was contacted, when, what was shared, and what happened next? If not, fill the gaps now. Disclosure often happens under time pressure, and good intentions are hard to reconstruct without a timeline. The record is part of professional practice, not paperwork. See [[References-in-Reports]].

---

## References

- [FIRST Guidelines and Practices for Multi-Party Vulnerability Coordination and Disclosure](https://www.first.org/global/sigs/vulnerability-coordination/multiparty/guidelines) — FIRST. Accessed 2026-11-26.
- [FIRST Traffic Light Protocol](https://www.first.org/tlp/) — FIRST. Accessed 2026-11-26.
- [CISA Vulnerability Disclosure Policy guidance](https://www.cisa.gov/resources-tools/resources/vulnerability-disclosure-policy-template) — CISA. Accessed 2026-11-26.
- [NIST Special Publication 800-115, Technical Guide to Information Security Testing and Assessment](https://csrc.nist.gov/pubs/sp/800/115/final) — NIST, 2008. Accessed 2026-11-26.
- [CVSS v4.0 Specification Document, version 1.2](https://www.first.org/cvss/v4.0/specification-document) — FIRST. Accessed 2026-11-26.
- [CISA Known Exploited Vulnerabilities Catalog](https://www.cisa.gov/known-exploited-vulnerabilities-catalog) — CISA. Accessed 2026-11-26.
- [Exploit Prediction Scoring System](https://www.first.org/epss/) — FIRST. Accessed 2026-11-26.
