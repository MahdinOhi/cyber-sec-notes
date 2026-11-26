---
title: Client Presentation
aliases:
  - Reporting Results to Clients
  - Penetration Test Debrief
tags:
  - penetration-testing
  - reporting
  - communication
type: concept
status: reviewed
created: 2026-11-26
updated: 2026-11-26
category: Reporting
difficulty: beginner
---

# Client Presentation

> [!info]+ Key idea
>
> A client presentation explains the assessment results live. It uses the report as its source, adapts detail to the audience, and ends with clear next steps. The presentation never introduces claims that the report cannot support.

> [!warning]+ Authorization boundary
>
> Present only findings from authorized work. All examples are fictional. Do not display real credentials, personal data, or unredacted evidence on a shared screen. Use the report's redacted artifacts.

---

## 1. What a client presentation is

A client presentation, often called a debrief, is a live session where the tester walks through the assessment results. It may be a formal slide deck, a video call, or a workshop. Its purpose is to help the audience understand the report and decide what to do next.

The presentation is not a new report. Every claim in it must come from the delivered or draft report. Adding a dramatic new claim during a presentation undermines the review process. See [[Final-Report-Review]].

The audience may include executives, security leaders, developers, and operations staff. These groups need different levels of detail. A good presentation starts with the executive view and then opens a technical appendix for those who need it. See [[Executive-Summary]] and [[Technical-Summary]].

A presentation also manages expectations. It states what was tested and what was not. It explains that a clean result inside a limited scope is not a guarantee of overall security. It clarifies that the tester informs and the client decides. See [[Testing-Limitations]].

> [!note]+ Terminology note
>
> A debrief is a structured review of results after an engagement. The word comes from military practice. In penetration testing it means a calm, factual walkthrough, not a dramatic performance.

---

## 2. Depth level 1: fundamentals in practice

A beginner can build a presentation from six slides.

1. Title and engagement context: who, when, and why.
2. Scope and limitations: what was tested and what was not.
3. Result overview: finding counts by severity.
4. Top findings: the three or four most important items.
5. Priorities and next steps: the recommended order.
6. Questions and closing: how to contact the team and when the retest can happen.

Imagine a fictional presentation for Northwind Labs. Slide one names the portal and API assessment. Slide two states the in-scope assets and the excluded finance network. Slide three shows one High, four Medium, and one Low finding. Slide four describes the cross-user record access finding with a redacted screenshot. Slide five recommends fixing that finding before the next release. Slide six gives the contact and retest window. That is a complete presentation at the fundamentals level.

Notice what the slides do not contain. They do not show raw tool output. They do not name real customer data. They do not claim a breach occurred. They stay aligned with the report.

A beginner may worry about presenting to senior leaders. The best approach is to read the executive summary aloud and answer questions with evidence. If a question cannot be answered, say so and offer to follow up. Honesty is better than invention.

> [!important]+ Do not surprise the client
>
> A critical finding discovered during testing should be communicated immediately through the agreed escalation path, not saved for a slide. The presentation confirms what was already communicated. See [[Communication-and-Escalation]] in Module 02.

---

## 3. Depth level 2: core theory and mechanisms

A presentation works as layered communication.

```mermaid
flowchart TD
  A["Report"] --> B["Executive layer"]
  A --> C["Technical layer"]
  A --> D["Evidence appendix"]
  B --> E["Decision makers"]
  C --> F["Engineers"]
  D --> G["Reviewers"]
  E --> H["Questions"]
  F --> H
  G --> H
  H --> I["Documented follow-up"]
```

The diagram shows one source feeding three layers. The executive layer covers risk and priority. The technical layer covers reproduction and root cause. The evidence appendix is available for verification. All questions lead to documented follow-up. See [[Business-Impact]] and [[Technical-Impact]].

Three mechanisms make a presentation effective. The first is progressive detail. Start broad, then go deeper only when asked. This keeps senior readers engaged without losing engineers. The second is evidence discipline. Every slide that describes a finding carries a finding identifier and a link to the report section. The third is time control. Allocate time for questions and do not fill every minute with speaking.

Presentations also have a record-keeping role. Decisions made in the meeting, such as a due date or an owner, should be written down and shared afterward. This turns conversation into action. See [[Report-Writing-Workflow]].

A presentation must not override the report. If someone asks for a severity change during the meeting, the tester explains the scoring and refers to the report. Changes go through the review process, not through a slide. See [[CVSS-Scoring-in-Reports]].

> [!note]+ Handle disagreement calmly
>
> A client may dispute a finding. Ask which part they disagree with: the observation, the evidence, or the interpretation. Return to the evidence. If they have information the tester lacked, record it and update the report through review.

---

## 4. Depth level 3: technical internals

Several technical details improve a client presentation.

Slide traceability. Each finding slide shows the finding identifier, a short title, the severity label, and the affected asset. A reader can find the full record in the report. Avoid renaming findings in slides.

Redacted visuals. Use the redacted evidence from the report. If a screenshot contains a token or personal data, do not display it. Crop and blur before the presentation. See [[Evidence-and-Screenshots]].

Score display. Show the qualitative rating and the CVSS label, such as "High, CVSS-B 7.1." Do not show a bare number. If someone asks for the calculation, refer to the vector in the report. See [[CVSS-Scoring-in-Reports]].

Finding counts. Generate counts from the final finding list, not from memory. Confirm that the counts in the presentation match the executive summary. See [[Executive-Summary]].

Scope statement. State the tested assets and the exclusions in one slide. This prevents the audience from assuming broader coverage. Include the testing window and the box model if relevant. See [[Scope-and-Methodology-Report]].

Limitations slide. Include limitations explicitly. If authenticated testing was not possible, say so. A clean result with a hidden gap is misleading. See [[Testing-Limitations]].

Next steps. Include owners and dates only if the client agreed them. Otherwise, present options and ask for decisions. Do not invent a schedule.

Access control. Share slides only with authorized attendees. Store them with the engagement records. If the report is confidential, the deck is too. See [[Data-Handling-and-Privacy]] in Module 02.

> [!warning]+ Never display live offensive tooling
>
> Do not run a scan or an exploit during a presentation. Show captured evidence instead. Live tooling can cause unexpected impact and can expose the client to risk if something goes wrong.

---

## 5. Depth level 4: practical implementation

A tester can draft presentation notes from the report. The following fictional example is labeled illustrative and contains no real data.

```text
PRESENTATION OUTLINE - Fictional example only

Slide 1 - Title
Northwind Labs customer portal and API assessment.
Delivered 2026-11-14. Presenter: lab instructor.

Slide 2 - Scope
In scope: LAB-WEB-01, LAB-API-01. Excluded: finance network,
social engineering, denial-of-service activity. Gray-box test.

Slide 3 - Results
Six confirmed findings: one High, four Medium, one Low.
No Critical finding was confirmed.

Slide 4 - Top finding
PT-2026-001, High, CVSS-B 7.1, LAB-API-01.
A low-privilege lab account could read another user's order record.
Evidence shown: redacted response capture from the report.

Slide 5 - Priorities
1. Fix PT-2026-001 before the next release.
2. Review API authorization checks on related endpoints.
3. Add a regression test for cross-user access.

Slide 6 - Next steps
Client to confirm owners and target dates. Retest can begin once fixes
are deployed and a retest authorization is issued.
```

The objective is a faithful, short view of the report. There are no code dependencies. To use the outline, replace fictional details with verified report content. Expected result: the audience understands the result and the next action. A common error is to add a finding that is not in the report. Limitation: slides cannot carry all nuance, so point to the report. Defensive relevance: a clear outline reduces the chance of misstated facts in a live session.

A small script can compare slide identifiers with report identifiers.

```python
# Purpose: find slide finding IDs missing from the report.
# Environment: local folder. Status: NOT_TESTED.

from pathlib import Path
import re

slides = Path("slides.md").read_text(encoding="utf-8")
report = Path("report.md").read_text(encoding="utf-8")
slide_ids = set(re.findall(r"PT-2026-\d{3}", slides))
report_ids = set(re.findall(r"PT-2026-\d{3}", report))
print("Slide IDs not in report:", sorted(slide_ids - report_ids) or "none")
```

The objective is consistency before presenting. The dependency is the Python standard library. Run it in a folder containing `slides.md` and `report.md`. Expected output is an empty list. A common error is a typo in an identifier. Limitation: the check does not verify slide content. Security implication: keep both files access-controlled.

> [!note]+ Validation label
>
> The script is marked NOT_TESTED because it was not executed for this note.

---

## 6. Depth level 5: advanced practice

Mature teams treat presentations as part of the engagement record.

Audience mapping. Before the session, the tester learns who will attend and what they need. Executives get risk and priority. Engineers get root cause and verification. Compliance staff get scope and evidence.

Workshop format. Instead of a lecture, some teams run a workshop where the audience walks through reproduction steps with the tester. This builds shared understanding. Keep the workshop inside authorized boundaries.

Recorded sessions. If recording is allowed, the session becomes a record of decisions. Obtain consent and follow the client's policy. Do not record a session that includes sensitive evidence.

Purple team debrief. When the test was coordinated with a detection team, the presentation includes which actions were detected and what improvements were recommended. See [[Red-Team-vs-Blue-Team-vs-Purple-Team]] in Module 01.

Post-session memo. Send a short memo with decisions, owners, and dates. Attach the final report. This closes the loop and prevents misremembering.

Escalation handling. If the client raises a concern about a critical finding during the session, follow the agreed escalation path and document it. Do not improvise a new scope change in the room. See [[Communication-and-Escalation]] in Module 02.

> [!important]+ The presentation serves the report
>
> A good presentation makes the report easier to use. It never replaces the report and never adds unsupported claims. Keep them aligned.

---

## 7. Common mistakes and how to avoid them

- Adding a new claim in the presentation. Fix: use only report content.
- Showing unredacted evidence. Fix: use the redacted artifacts.
- Running live tools. Fix: show captured evidence.
- Omitting scope and limitations. Fix: include both slides.
- Inventing dates or owners. Fix: ask the client to decide.
- Ignoring technical questions. Fix: have an engineer available or schedule follow-up.
- Forgetting a follow-up memo. Fix: send one after the session.

---

## 8. How this note connects to the rest of Module 09

This note uses [[Executive-Summary]], [[Technical-Summary]], [[Final-Report-Review]], [[Testing-Limitations]], [[Risk-Prioritization-Report]], and [[Retesting-Reports]]. Related communication practice is in [[Communication-and-Escalation]] in Module 02.

---

## 9. Worked example: handling a difficult question

The following fictional scenario shows how a tester answers questions during a debrief. All values are fictional.

The presentation covers a lab assessment with six findings. The slide for the top finding says: "PT-2026-001, High, CVSS-B 7.1, cross-user record access on LAB-API-01." It shows a redacted response capture. A senior manager asks whether customer data was stolen.

The tester answers with a bounded statement. "In the lab, one fictional order record was returned to a low-privilege account that should not have received it. We did not perform bulk extraction, and we did not test production. So we cannot say data was stolen. What we can say is that the access control check was missing in the tested endpoint, which is why this is our top priority." The answer uses the evidence, states the boundary, and returns to the action.

A developer asks why the score is 7.1 and not higher. The tester refers to the vector in the report and explains four metrics in plain language: reachable over the network, no special conditions, low privileges required, and one restricted record read. The tester explains that confidentiality impact is High while other impacts are None. The tester does not argue that the business risk is low; that is a separate discussion. See [[CVSS-Scoring-in-Reports]].

An operations lead asks whether the finance network is affected. The tester says it was excluded and not touched, so the report offers no conclusion about it. The tester offers to scope a follow-up test under a new authorization. This avoids an unsupported assurance claim. See [[Testing-Limitations]].

A manager asks to lower the severity because the fix is expensive. The tester explains that severity comes from a defined vector and does not change with effort. The tester suggests recording the cost and timing concern in the priority discussion instead. This keeps the report honest and moves the conversation to the right place. See [[Severity-Classification]] and [[Risk-Prioritization-Report]].

After the session, the tester sends a short memo. It records the decisions: a fix window for the order handler, an owner for the API review, and a request for a follow-up test with an administrative role. It attaches the final report. No new finding was introduced in the slides.

---

## 10. Presentation checklist

Before the session, check the following items.

Alignment. Every identifier on a slide exists in the report. Every count matches the finding list. Every severity label matches the report. A script can compare identifiers, but a human should read the slides once. See [[Final-Report-Review]].

Redaction. No slide shows a real token, key, password, personal detail, or unredacted capture. Use the report's redacted artifacts. See [[Evidence-and-Screenshots]].

Scope slide. The tested assets and the exclusions are visible. The box model and window are stated. A reader cannot assume broader coverage. See [[Scope-and-Methodology-Report]].

Limitations slide. Major gaps are visible. If authenticated testing was not possible, say so. A clean result with a hidden gap is misleading.

Evidence discipline. No live scanning or exploitation occurs during the session. Show captured artifacts instead. Live tooling can cause unexpected impact and is outside the presentation boundary. See [[Proof-of-Concept]].

Audience notes. Prepare one paragraph of technical detail for engineers and one plain-language interpretation for executives. Keep them in the same deck as separate layers. See [[Technical-Summary]] and [[Executive-Summary]].

Q&A plan. Identify the three questions most likely to be asked and prepare bounded answers. Common questions concern data exposure, severity, scope, and timing. Answer from evidence and refer to the report.

Follow-up. Prepare a memo template with decisions, owners, and dates. Send it after the session. Store it with the engagement records. See [[Report-Writing-Workflow]].

A presentation is not a performance. It is a guided reading of the report. Keep it factual, short, and traceable. See [[Quality-Checklist]].

---

## 11. Presentation checklist at a glance

Prepare the deck from the final report, not from memory. Copy finding identifiers and titles from the finding files. Generate counts from the same source. A slide that introduces a new identifier will be challenged.

Keep three layers. The executive layer covers risk and priority. The technical layer covers reproduction and root cause. The evidence appendix holds redacted artifacts. A reader can stay in the layer that fits their role. See [[Executive-Summary]] and [[Technical-Summary]].

State the boundary early. Name the tested assets, the exclusions, the window, and the box model. State major limitations in the same session. A clean result from a limited test is not a guarantee of overall security.

Never run live tooling in the room. Show captured evidence. Live actions can cause unexpected impact and can expose the client to risk if something goes wrong. A demonstration belongs in an authorized lab, not on a conference screen. See [[Proof-of-Concept]].

Prepare bounded answers. Common questions ask whether data was stolen, why a score is not higher, whether an excluded area is affected, and whether a rating can change. Answer from evidence. Say what was not tested. Refer to the report for the vector. Do not change a rating in the room. See [[CVSS-Scoring-in-Reports]].

Record decisions. After the session, send a short memo with owners, dates, and follow-up requests. Attach the final report. If recording is allowed, obtain consent and follow policy. Store the memo with the engagement records. See [[Report-Writing-Workflow]].

End with next steps. State what happens after remediation and that a retest needs authorization. The session should leave the audience with a clear action, not just an impression. See [[Retesting-Reports]] and [[Quality-Checklist]].

---

## Final reminder

A presentation serves the report. It does not replace it and never adds unsupported claims. Keep slides aligned with finding identifiers and counts. State scope and limitations. Use redacted evidence. Answer questions from evidence and refer to the report for detail. Record decisions and send a follow-up memo. See [[Executive-Summary]] and [[Quality-Checklist]].

Prepare for silence as well as questions. After presenting the top findings, pause and invite reaction. A client may need time to absorb a serious issue. Rushing to the next slide loses the decision that the session was meant to produce. Write down what is said, including concerns that are not yet decisions. Those notes often become the follow-up actions that close the engagement. See [[Report-Writing-Workflow]].

---

## One last consideration

Practice the delivery out loud before the session. A slide that reads clearly in silence often sounds awkward when spoken. Timing matters too. Leave room for questions after each major section instead of saving every question for the end. A conversation is more useful than a monologue, and the questions reveal what the audience actually needs to know.

A good debrief leaves the client with clarity rather than anxiety. End by restating the top risk, the first action, and the person who owns the next step. Keep the tone calm and factual. The presentation is a service to the report, not a performance. When in doubt, return to the evidence and say what it shows.

---

## References

- [NIST Special Publication 800-115, Technical Guide to Information Security Testing and Assessment](https://csrc.nist.gov/pubs/sp/800/115/final) — NIST, 2008. Accessed 2026-11-26.
- [OWASP Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/) — OWASP. Accessed 2026-11-26.
- [CVSS v4.0 Specification Document, version 1.2](https://www.first.org/cvss/v4.0/specification-document) — FIRST. Accessed 2026-11-26.
- [CISA Known Exploited Vulnerabilities Catalog](https://www.cisa.gov/known-exploited-vulnerabilities-catalog) — CISA. Accessed 2026-11-26.
- [Penetration Testing Execution Standard](https://www.pentest-standard.org/) — PTES contributors. Accessed 2026-11-26.
- [MITRE ATT&CK](https://attack.mitre.org/) — MITRE. Accessed 2026-11-26.
