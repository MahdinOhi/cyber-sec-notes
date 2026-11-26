---
title: Rules of Engagement Template
aliases:
  - ROE Form
  - Blank Rules Document
tags:
  - penetration-testing
  - rules-of-engagement
  - template
  - governance
type: template
category: Reusable Templates
difficulty: intermediate
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# Rules of Engagement Template

> [!info]+ Key idea
>
> Use this template to build the operating agreement for an engagement. Fill every section with precise limits, contacts, and procedures. A blank field is an unresolved decision, not a detail to ignore.

> [!warning]+ Authorization boundary
>
> The fictional example below uses reserved addresses and invented names. It contains no real private data and is not permission to test anything.

---

## How to Use This Template

Copy the reusable text into a new document. Replace every placeholder with an exact value. Attach the authorization letter, the scope annex, and the contact sheet by identifier and version. Fill the activity matrix with techniques and numeric limits. State the stop conditions and the resume rule. [[Rules-of-Engagement-Documentation]] explains how the document set is controlled.

A rules document is valid only when it is approved. A draft with blank fields authorizes nothing. [[Sample-Rules-of-Engagement-Document]] shows a completed example with annotations. [[Allowed-and-Prohibited-Activities]] explains the matrix.

---

## Reusable Text

```text
RULES OF ENGAGEMENT

Document identifier: <identifier>
Version: <version>
Status: DRAFT / APPROVED
Issued: <date>
Effective from: <date and time, time zone>
Effective to: <date and time, time zone>
Supersedes: <version or none>
Classification: <TLP label>

1. PARTIES AND AUTHORITY
Client: <legal name>
Testing organization: <legal name>
Signatory: <name and title>
Test lead: <name>
Testers: <names>
Reference authorization: <identifier> version <version>

2. OBJECTIVES
<what the engagement is intended to answer>

3. SCOPE REFERENCE
Scope annex: <identifier> version <version>
Override rule: exclusions take precedence over inclusions.
Discovery rule: newly discovered assets are recorded but not tested
until a written change is approved.

4. WINDOW AND SCHEDULING
Dates: <dates>
Daily hours: <hours>
Time zone: <named zone>, logs in UTC
Blackouts: <dates or none>
Cutoff: <time before window end>
Extension: written amendment required before the window ends

5. ALLOWED ACTIVITIES
Technique                 Target category      Limit
<technique>               <category>           <rate or value>
<technique>               <category>           <rate or value>
Automated tools: <approved list or none>
Authenticated testing: <yes/no, account source>

6. PROHIBITED ACTIVITIES
Denial of service and flooding: prohibited
Destructive payloads: prohibited
Credential harvesting and reuse: prohibited
Third-party and provider testing: prohibited
Social engineering and physical testing: separate authorization
Log deletion and monitoring evasion: prohibited
Any activity not explicitly allowed: prohibited

7. SPECIAL AUTHORIZATIONS
Social engineering: <not authorized / reference>
Physical testing: <not authorized / reference>
Availability testing: <not authorized / reference>

8. THIRD PARTY AND PROVIDER RULES
Providers involved: <names or none>
Policy URLs checked: <URL and date for each>
Permitted services: <list or reference>
Approval identifiers: <list or none>
Lead times: <list or none>

9. DATA, CREDENTIAL, AND EVIDENCE RULES
Data categories permitted: <list>
Data categories excluded: <list>
TLP label default: <label>
Storage: <approved location>
Transfer channel: <approved channel>
Retention until: <date>
Destruction method: <method>
Credential handling: <rules>
Evidence naming: <convention>

10. COMMUNICATION
Primary contact: <role, sheet reference>
Deputy: <role, sheet reference>
Emergency contact: <role, sheet reference>
Routine channel: <channel>
Emergency channel: <phone, then written note>
Response time: <value>
If no contact reachable: testing stops

11. STOP AND INCIDENT HANDLING
Stop conditions:
  <condition with a threshold>
  <condition with a threshold>
  any contact requests a stop
Stop authority: any named tester or contact
Stop sequence: stop tools, verify, preserve, record, notify, write summary
Resume: written instruction from <role> only
Incident: hand evidence to <role>, do not investigate independently

12. DELIVERABLES AND CLEANUP
Deliverables: <list>
Cleanup: <restore, remove artifacts, disable accounts>
Handover: <artifact list with labels and dates>
Confirmation: <role> signs cleanup complete

13. SIGNATURES
Client signatory: ____________________  Date: __________
Test lead:         ____________________  Date: __________
```

---

## Section Guidance

### Parties and authority

A legal name identifies a party that can be bound. A department name does not. Confirm that the signatory has authority over the assets. [[Authorization-and-Written-Permission]] covers the chain of delegated rights.

### Objectives

Write one or two sentences. A clear objective guides judgment when a detail is silent. A lab objective is educational. A client objective is business focused.

### Scope reference

Reference an annex by identifier and version. Do not copy a partial list into this document. Two lists drift apart. [[Scope-Definition-Template]] provides the annex.

### Window and scheduling

Use a named time zone and record logs in UTC. Set the cutoff earlier than the end time. State blackouts. [[Testing-Windows-and-Scheduling]] explains why.

### Allowed activities

Name the technique, the target category, and a numeric limit. A tester can configure a tool from this table. A vague entry cannot be checked. [[Allowed-and-Prohibited-Activities]] covers the matrix.

### Prohibited activities

Name the common dangers and add the catch all. A catch all closes the gap between named techniques. [[Denial-of-Service-Restrictions]] explains the strict rule on availability.

### Special authorizations

Exclude categories that need separate documents. [[Social-Engineering-Authorization]] and [[Physical-Testing-Authorization]] explain the reasons.

### Provider rules

Record the URL and check date for each provider policy. Provider rules change and sit above client permission. [[Cloud-Provider-Restrictions]] covers the analysis.

### Data, credential, and evidence rules

State collection limits, labels, storage, transfer, retention, destruction, credential rules, and naming. [[Data-Handling-and-Privacy]], [[Credential-Handling]], and [[Evidence-Management-ROE]] cover the details.

### Communication

Name roles rather than people in the general document. Keep phone numbers in the contact sheet. State the response time and the rule when nobody answers. [[Communication-and-Escalation]] covers escalation.

### Stop and incident handling

Use concrete conditions with thresholds. Give stop authority to any named person. Require written instruction to resume. [[Emergency-Stop-Procedures]] and [[Incident-Handling-During-Testing]] cover the process.

---

## Mermaid: Template Completion

The diagram shows the state of a rules document as it is completed.

```mermaid
flowchart TD
  A["Template copied"] --> B{"Parties and authority filled"}
  B -->|No| C["Keep as draft"]
  B -->|Yes| D{"Scope and window filled"}
  D -->|No| C
  D -->|Yes| E{"Activity matrix has limits"}
  E -->|No| C
  E -->|Yes| F{"Data and stop rules filled"}
  F -->|No| C
  F -->|Yes| G{"Signatures present"}
  G -->|No| C
  G -->|Yes| H["Approved document"]
```

A document stays in draft until every gate passes. A tester does not work from a draft.

---

## Fictional Example Extract

The following example is fictional and contains no real private data.

```text
Document identifier: LAB-ROE-2026-001
Version: 2.1
Status: APPROVED
Classification: TLP:AMBER

Parties: Fictional Lab Organization and Fictional Security Training Team
Objectives: practice rules of engagement discipline in an isolated lab
Scope: LAB-SCOPE-1.2 version 1.2
Window: 2026-11-28 to 2026-12-05, 09:00 to 12:00 Europe/London

Allowed:
  Service version scanning on 192.168.56.10 at 100 packets per second
  Web path enumeration at 20 requests per second
Prohibited:
  Denial of service, destructive payloads, credential reuse, third parties
Stop conditions:
  Response time above three seconds, any contact request, out of scope traffic
Resume: written instruction from the test lead
Data: amber by default, approved local storage, delete by 2026-12-26
```

The full completed example is in [[Sample-Rules-of-Engagement-Document]]. Replace every fictional value before use.

---

## Common Errors

- Leaving a placeholder such as <identifier> in an approved document.
- Writing an activity limit without a number.
- Omitting the catch all prohibition.
- Using personal email for routine updates.
- Naming a single contact with no deputy.
- Forgetting the resume rule after a stop.
- Treating the fictional example as a real authorization.

---

## Lab Practice

1. Copy the reusable text into a local document.
2. Fill every section using your own lab details and reserved addresses.
3. Write four allowed activities with numeric limits.
4. Write the prohibited list including the catch all.
5. Define two stop conditions with thresholds.
6. Assign a contact and a deputy.
7. Sign and date the document.
8. Run a lab session against it.
9. Record any field that was unclear during the session.
10. Improve the template and issue the next version.

### Troubleshooting

- A field cannot be answered. Leave the document in draft.
- A limit is too high for the tool. Lower it before approval.
- A contact is unavailable. Name a deputy.
- A stop condition is vague. Add a numeric threshold.
- A change is needed. Use [[Scope-Change-Request-Template]].

---

## Review and Approval Workflow

A rules document is reviewed before it is approved. The client reviews scope, window, and techniques. The tester reviews feasibility and tool configuration. Legal reviews data and jurisdiction where needed. Operations reviews the window and blackout periods. Each review leaves a dated note. The document is approved only after all reviews are complete.

### Handling reviewer comments

A comment that changes what the tester may do is a material change. It produces a new version and a new signature. A comment that clarifies wording without changing meaning can be recorded as an editorial change. The tester keeps both kinds in the change log. [[Rules-of-Engagement-Documentation]] explains version control.

### Field use

A field copy may be printed for a physical test or a remote session. It contains the identifier, version, window, scope reference, and emergency contact. It is tracked and returned or destroyed. A full document is not carried into the field when a short extract will do. [[Physical-Testing-Authorization]] covers the boundary.

---

## Cross References to Other Forms

This document depends on several other forms. The authorization letter supplies permission. The scope annex supplies assets. The contact sheet supplies names and channels. The activity log records actions. The change request records amendments. The evidence log records artifacts. The incident record captures unexpected events. A tester checks all of them before the first tool run. [[Sample-Rules-of-Engagement-Document]] shows the complete set in use.

---

## Summary

This template builds a complete rules document with authority, scope, window, activity limits, prohibitions, data rules, contacts, stop procedures, and cleanup. Fill every field, add numeric limits, and sign before use. A fictional extract shows the form without real data. Related forms are in [[Authorization-Letter-Template]] and [[Scope-Definition-Template]].

## Related Notes

- [[Rules-of-Engagement-Documentation]]
- [[Sample-Rules-of-Engagement-Document]]
- [[Authorization-Letter-Template]]
- [[Scope-Definition-Template]]
- [[Emergency-Contact-List-Template]]

## References

- [Technical Guide to Information Security Testing and Assessment, NIST SP 800-115](https://csrc.nist.gov/pubs/sp/800/115/final) — NIST. September 2008. Accessed 2026-11-26.
- [Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/) — OWASP. Version 4.2. Accessed 2026-11-26.
- [Traffic Light Protocol version 2.0](https://www.first.org/tlp/) — FIRST. August 2022. Accessed 2026-11-26.
- [AWS Customer Support Policy for Penetration Testing](https://aws.amazon.com/security/penetration-testing/) — Amazon Web Services. Accessed 2026-11-26.
- [Microsoft Security Testing Rules of Engagement](https://www.microsoft.com/en-us/msrc/pentest-rules-of-engagement) — Microsoft. Accessed 2026-11-26.
- [NIST SP 800-53 Revision 5 — Security and Privacy Controls](https://csrc.nist.gov/pubs/sp/800/53/r5/upd1/final) — NIST. Accessed 2026-11-26.
