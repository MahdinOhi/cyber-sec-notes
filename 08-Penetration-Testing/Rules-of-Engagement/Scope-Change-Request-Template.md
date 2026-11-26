---
title: Scope Change Request Template
aliases:
  - Change Request Form
  - Scope Amendment Template
tags:
  - penetration-testing
  - rules-of-engagement
  - template
  - change-control
type: template
category: Reusable Templates
difficulty: beginner
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# Scope Change Request Template

> [!info]+ Key idea
>
> Use this template whenever a test needs a new asset, technique, window, or limit. The change is written, approved, versioned, and recorded before work continues. Discovery never expands scope by itself.

> [!warning]+ Authorization boundary
>
> The fictional example uses reserved addresses and invented names. It contains no real private data and is not permission to test anything.

---

## How to Use This Template

A change request is raised when the tester needs to do something the current documents do not permit. The tester describes the proposed change, the reason, and the impact. A person with authority approves or rejects it. An approved change produces a new document version and a new effective time. The activity log references the new version. [[Scope-Definition]] explains how scope is built, and [[Rules-of-Engagement-Documentation]] explains version control.

A verbal request is not a change. The tester records what was said and prepares the form. Work on the new item does not begin until the form is approved. [[Communication-and-Escalation]] covers the authority chain.

---

## Reusable Text

```text
SCOPE CHANGE REQUEST

Request identifier: <identifier>
Date raised: <date and time, time zone>
Raised by: <name and role>
Engagement: <name or identifier>

CURRENT DOCUMENTS
Authorization: <identifier> version <version>
Scope annex: <identifier> version <version>
Rules of engagement: <identifier> version <version>

PROPOSED CHANGE
Change type: asset / technique / window / limit / contact / data rule
Current text: <what the document says now>
Proposed text: <what it should say>

REASON
<why the change is needed>
<source of the observation that prompted it>
<whether the item was discovered during testing>

IMPACT ASSESSMENT
Assets affected: <list>
Techniques affected: <list>
Window or rate impact: <description>
Data or privacy impact: <description>
Third-party or provider impact: <description>
Risk if approved: <description>
Risk if rejected: <description>

SAFETY CHECKS
Owner of the new asset: <name or role>
Written consent available: yes / no / pending
Provider rules checked: yes / no / not applicable
Exclusions still apply: yes
Method to enforce the change in tools: <description>

DECISION
Decision: approved / rejected / deferred
Decision by: <name and role>
Date and time: <date and time, time zone>
Reason for decision: <text>

VERSION UPDATE
New document version: <identifier and version>
Effective from: <date and time, time zone>
Activity log updated: yes / no
Tool target lists regenerated: yes / no
Old version archived: yes / no

SIGNATURES
Requester: __________________  Date: __________
Approver:  __________________  Date: __________
```

---

## Field Guidance

### Current documents

Name every document the change affects. A change to scope usually affects the scope annex and the rules document. A change to authority needs a new authorization letter. [[Authorization-and-Written-Permission]] covers the signature requirement.

### Proposed change

Write the current text and the proposed text side by side. A reviewer can then see the difference. Do not write proposed text such as expand scope. Name the exact address or technique. [[Scope-Definition-Template]] provides the annex form.

### Reason

State the observation that prompted the request. A new subdomain found in a certificate is a clear reason. A hunch is not. Record whether the item was discovered during testing, because that affects whether observation alone was permitted. [[In-Scope-and-Out-of-Scope-Assets]] covers discoveries.

### Impact assessment

List the assets and techniques affected. State the risk of approval and rejection. A reviewer decides with better information when both risks are written. A change that affects a provider or a third party needs special attention. [[Third-Party-Infrastructure]] covers the ownership analysis.

### Safety checks

Confirm the owner and the consent. Check provider rules where relevant. Confirm that exclusions still apply. State how the change will be enforced in the tool configuration. A change that cannot be enforced in a tool is not ready. [[Testing-Boundaries]] covers enforcement layers.

### Decision and version update

An approval without a version update is incomplete. The new version needs an effective time. The activity log then references it. Generated target lists are regenerated and reviewed. The old version is archived, not deleted. [[Rules-of-Engagement-Documentation]] covers the record set.

---

## Mermaid: Change Request Flow

The diagram shows the path from a discovery to a controlled change.

```mermaid
flowchart TD
  A["Need for change identified"] --> B{"Work stopped on new item"}
  B -->|No| C["Stop before continuing"]
  B -->|Yes| D["Write change request"]
  D --> E{"Owner consent available"}
  E -->|No| F["Hold request"]
  E -->|Yes| G{"Decision recorded"}
  G -->|Rejected| H["Do not act and record outcome"]
  G -->|Approved| I["Issue new document version"]
  I --> J["Update activity log and tools"]
  J --> K{"Manual review passed"}
  K -->|No| L["Correct and review again"]
  K -->|Yes| M["Proceed within new limits"]
```

The first gate matters. Work on the new item stops until the change is approved. A tester who continues while waiting has crossed the boundary.

---

## Fictional Example

The following example is fictional and contains no real private data.

```text
SCOPE CHANGE REQUEST

Request identifier: LAB-CHG-001
Date raised: 2026-11-29 09:35 Europe/London
Raised by: Fictional lab participant
Engagement: LAB-2026-001

CURRENT DOCUMENTS
Authorization: LAB-AUTH-1.0 version 1.0
Scope annex: LAB-SCOPE-1.2 version 1.2
Rules of engagement: LAB-ROE-2.1 version 2.1

PROPOSED CHANGE
Change type: asset
Current text: only 192.168.56.10 and 192.168.56.20 are in scope
Proposed text: add 192.168.56.30/32 as a third lab web host

REASON
A certificate record observed during passive review named a host at
192.168.56.30. The host is owned by the lab and was not listed.
No active testing was performed against it.

IMPACT ASSESSMENT
Assets affected: 192.168.56.30 only
Techniques affected: service version scanning at the existing limit
Window or rate impact: none
Data or privacy impact: none, lab uses synthetic data
Third-party or provider impact: none, lab is isolated
Risk if approved: low, within the isolated lab
Risk if rejected: the lab host remains unassessed

SAFETY CHECKS
Owner of new asset: lab owner
Written consent available: pending signature
Provider rules checked: not applicable
Exclusions still apply: yes
Method to enforce: regenerate lab-targets.txt and review manually

DECISION
Decision: approved
Decision by: named lab owner
Date and time: 2026-11-29 10:05 Europe/London
Reason: the host belongs to the lab and the original list was incomplete

VERSION UPDATE
New document version: LAB-SCOPE-1.3 effective 2026-11-29 10:05
Activity log updated: yes
Tool target lists regenerated: yes
Old version archived: yes

SIGNATURES
Requester: Fictional signature  Date: 2026-11-29
Approver:  Fictional signature  Date: 2026-11-29
```

[[Rules-of-Engagement-Documentation]] shows how this change fits the record set.

---

## Common Errors

- Asking verbally and starting work before the form is approved.
- Writing a broad change such as include all subdomains.
- Omitting the impact assessment.
- Approving a change without issuing a new version.
- Forgetting to update the activity log header.
- Leaving the old version deleted instead of archived.
- Assuming a provider rule is unchanged from the last engagement.

---

## Lab Practice

1. Build an isolated lab with two approved hosts and one unlisted host.
2. Discover the unlisted host with a passive method.
3. Record the observation without testing it.
4. Copy the reusable text and fill every field.
5. Complete the impact assessment and safety checks.
6. Assign a lab owner to approve the request.
7. Issue a new scope annex version with an effective time.
8. Update the activity log header and regenerate the target file.
9. Review the target file manually before testing the new host.
10. Archive the old version and review the chain.

### Troubleshooting

- The owner is unavailable. Hold the request and continue with the original scope.
- The change affects a provider rule. Check the current policy before approval.
- The tool cannot exclude an address. Do not use that tool for the changed scope.
- The decision is rejected. Record the outcome and do not act on the new item.
- The effective time is missing. Treat the change as incomplete.

---

## Who Approves What

A change is approved by the person who can permit the new activity. An asset change needs the asset owner. A window change needs the operations decision maker. A technique change may need legal review. A data rule change needs the privacy contact. The tester does not choose the approver. The contact sheet names the roles. [[Communication-and-Escalation]] covers the escalation ladder.

### Emergency changes

An emergency change is rare. A stop is not a change request. It is an instruction that ends activity. An extension is not an emergency and must be written before the window ends. A tester who needs urgent clarification asks for it but does not act until the decision is recorded. [[Emergency-Stop-Procedures]] covers the stop.

### Rejected changes

A rejected change is recorded with the reason. The tester does not rephrase the same request repeatedly. A rejected asset stays out of scope. The observation remains in the evidence log so the client can act later. [[In-Scope-and-Out-of-Scope-Assets]] covers discovery handling.

---

## Record Keeping

The request is stored with the document set under the same classification and retention rules. It references the documents it changes. The new version references the request. This two way link lets a reviewer follow the reason for every change. [[Evidence-Management-ROE]] covers the record structure.

A lab exercise should keep the request even after the engagement. It is a useful example for the next exercise. No real personal data should appear in it. [[Data-Handling-and-Privacy]] covers retention and destruction.

---

## Summary

A scope change request records a proposed change, the reason, the impact, the safety checks, the decision, and the version update. Use it for any new asset, technique, window, or limit. Work on the new item waits for approval. The fictional example shows the form without real data. Related forms are in [[Scope-Definition-Template]] and [[Rules-of-Engagement-Template]].

## Related Notes

- [[Scope-Definition]]
- [[Scope-Definition-Template]]
- [[Rules-of-Engagement-Template]]
- [[Rules-of-Engagement-Documentation]]
- [[Communication-and-Escalation]]

## References

- [Technical Guide to Information Security Testing and Assessment, NIST SP 800-115](https://csrc.nist.gov/pubs/sp/800/115/final) — NIST. September 2008. Accessed 2026-11-26.
- [Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/) — OWASP. Version 4.2. Accessed 2026-11-26.
- [Traffic Light Protocol version 2.0](https://www.first.org/tlp/) — FIRST. August 2022. Accessed 2026-11-26.
- [AWS Customer Support Policy for Penetration Testing](https://aws.amazon.com/security/penetration-testing/) — Amazon Web Services. Accessed 2026-11-26.
- [Microsoft Security Testing Rules of Engagement](https://www.microsoft.com/en-us/msrc/pentest-rules-of-engagement) — Microsoft. Accessed 2026-11-26.
- [RFC 1918 — Address Allocation for Private Internets](https://www.rfc-editor.org/rfc/rfc1918) — IETF. Accessed 2026-11-26.
