---
title: Rules of Engagement Documentation
aliases:
  - ROE Document Control
  - Engagement Records
tags:
  - penetration-testing
  - rules-of-engagement
  - documentation
  - governance
type: concept
category: Core Rules of Engagement
difficulty: intermediate
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# Rules of Engagement Documentation

> [!info]+ Key idea
>
> Rules of engagement documentation means creating, versioning, approving, storing, and retiring the documents that define the engagement. A rule that is not current, signed, and retrievable is not a reliable control. Versioning, approval, and archiving turn a document into evidence.

> [!warning]+ Authorization boundary
>
> Use current signed documents only. An expired version, an unsigned draft, or a superseded copy does not authorize testing. Keep all lab exercises documented with the same discipline.

---

## Why Document Control Matters

A rules document has a job to do during an engagement and after it. During the test, the tester checks it before each phase. After the test, a reviewer may need to know what was permitted on a particular day. If the document is unsigned, stale, or missing, neither task can be done. Document control makes the rule retrievable and trustworthy.

Engagements generate several documents. An authorization letter records permission. A scope annex lists assets. A rules document records behavior and procedures. A contact sheet holds names and numbers. An activity log records what happened. A change request records amendments. Evidence records describe artifacts. These documents must agree. A tester who reads one and ignores the others may act on a conflict. The pre engagement consistency check exists to prevent exactly that mistake.

Document control is also a legal matter. A signed document shows what the parties agreed. A version history shows what changed and when. An approval record shows who agreed. Without these, a tester cannot demonstrate that the work was authorized. [[Authorization-and-Written-Permission]] covers the authority behind the signature.

---

## Fundamentals: The Document Set

### Core documents

| Document | Purpose | Owner |
|---|---|---|
| Authorization letter | Records written permission and signatory | Client authority |
| Scope annex | Lists assets and exclusions | Client asset owner |
| Rules of engagement | Records techniques, limits, contacts, procedures | Test lead and client |
| Contact sheet | Holds named contacts and channels | Test lead |
| Activity log | Records actions and boundary checks | Tester |
| Change request | Records amendments | Test lead and client |
| Evidence log | Records artifacts and classification | Tester |
| Incident record | Records unexpected events | Test lead |
| Handover list | Records final transfer | Test lead |

The table shows that rules of engagement are a set, not a single file. [[Sample-Rules-of-Engagement-Document]] shows how the main document reads. The templates in this module provide reusable forms.

### Document states

A document moves through several states. A draft is being written and is not valid. A review state means the parties are checking it. An approved state means it is signed and in force. A superseded state means a newer version replaced it. An archived state means it is retained for records but not used. Only the approved state authorizes work.

A tester checks the state before every session. A document in review is not valid even if the content is final. A draft with a signature line still unfilled is not permission. An approved document with an expired date is not permission. A superseded version must not be used even if it is more convenient or easier to read. [[Testing-Windows-and-Scheduling]] covers the date check.

---

## Core Theory: Versioning and Consistency

### Why versioning matters

An engagement changes. Assets are added, windows move, and techniques are refined. Each change produces a new version. Versioning lets a reviewer answer what was in force at a given time. A document that is edited in place destroys that answer. A tester who follows a rule that changed mid test without a version record cannot prove which rule was followed.

A good version identifier includes a number and a date. Minor clarifications may use a decimal version. Changes to scope, authority, or technique limits are major versions and require re signature. The rule is simple: if the change affects what the tester may do, a new signature is required. [[Scope-Change-Request-Template]] handles scope changes.

### Consistency across documents

The authorization letter, scope annex, and rules document must agree. A common inconsistency is a scope annex that lists an asset while the rules document prohibits the technique needed to test it. Another is a window in the rules document that differs from the authorization dates. A third is a contact sheet that names people not listed in the rules document.

A pre engagement consistency check prevents these problems. The tester reads every document and compares the identifiers, dates, names, and limits. Any mismatch is resolved before work begins. The check is repeated when any document changes. [[Testing-Boundaries]] explains why a mismatch is a stop condition.

### Storage and access

Documents are stored in an approved, access controlled location. The authorization letter and contact sheet may be sensitive. The rules document may be shared more widely with the test team. FIRST Traffic Light Protocol version 2.0 labels apply. The source sets the label. A recipient who wants to share more widely asks the source. [[Data-Handling-and-Privacy]] covers the legal reasons.

A tester carries enough information to work in the field without exposing the full contact sheet. An identifier and a phone number may be recorded offline. The full document stays in the approved location. A physical test may need a printed extract, which is tracked and returned. [[Physical-Testing-Authorization]] covers that case.

---

## Technical Internals: Building the Record Set

### Version record format

The illustrative record below shows the fields used for a document version.

```json
{
  "document": "Rules of Engagement",
  "version": "2.1",
  "status": "approved",
  "issued": "2026-11-26",
  "effective_from": "2026-11-28",
  "effective_to": "2026-12-05",
  "supersedes": "2.0",
  "signatories": "named client authority and test lead",
  "classification": "TLP:AMBER",
  "location": "approved engagement repository"
}
```

The record states the state, the dates, the predecessor, and the signatories. A common error is omitting the supersedes field. Without it, a reviewer cannot reconstruct the chain.

### Change control

A change request identifies the document, the current version, the proposed change, the reason, and the decision. The tester does not implement a change until it is approved. The approved change produces a new version and a new effective date. The old version is archived, not deleted. The new version references the change request that produced it. [[Scope-Change-Request-Template]] provides the form.

### Activity log reference

Every activity log entry references the document version that was checked. A single field at the top of the log can carry the version for a session. A change during the session requires a new line with the new version and the time. This creates an auditable link between permission and action. [[Testing-Activity-Log-Template]] provides the structure.

### Illustrative log header

```text
Engagement: LAB-2026-001
Session date: 2026-11-28
Rules version: 2.1, approved 2026-11-26
Scope annex version: 1.2
Window: 09:00 to 12:00 local, verified at 09:02
Contact check: primary and deputy confirmed
```

The header shows that the tester verified the current documents before starting. A reviewer can see the state of permission at a glance.

---

## Mermaid: Document Lifecycle

The diagram shows how a document moves from draft to archive.

```mermaid
flowchart TD
  A["Draft created"] --> B["Internal review"]
  B --> C["Client review"]
  C --> D{"Both parties approve"}
  D -->|No| E["Resolve comments and redraft"]
  E --> B
  D -->|Yes| F["Sign and assign version"]
  F --> G["Store in approved repository"]
  G --> H["Use during engagement"]
  H --> I{"Change requested"}
  I -->|Yes| J["Approve change and issue new version"]
  J --> G
  I -->|No| K["Engagement ends"]
  K --> L["Archive with retention date"]
```

The loop for changes is important. A change does not edit the current document in place. It produces a new version that goes through approval and storage again. The archived versions remain available for review.

---

## Legal and Regulatory Context

A signed rules document is evidence of permission. A court or regulator may ask to see the version in force at the time of an action. A complete record protects the tester and the client. A missing record creates uncertainty. Contract law also requires that both parties agree to changes. A change made by one side alone is not an agreement. Both parties record their approval on the same version.

Retention rules apply to the document set. The contract states how long records are kept. Privacy law may require deletion of contact details after the engagement. A legal hold overrides the deletion schedule. [[Evidence-Management-ROE]] covers holds. [[Data-Handling-and-Privacy]] covers retention.

Provider policies are external documents. The tester records the URL and the date checked. A provider policy that changes does not update the engagement documents automatically. The tester must issue a change and get approval if the new policy restricts planned activity. [[Cloud-Provider-Restrictions]] covers provider rules.

### Audit and review

A mature organization audits engagement records. An audit asks whether every test had a current signed document, whether every activity was logged against a version, whether every change was approved, and whether records were archived. The audit also checks that the oldest approved version is still available. A missing item is a finding for the program. An expired approval date is treated as seriously as a missing signature. The tester supports the audit by keeping records complete during the engagement rather than reconstructing them later. Reconstructed records rely on memory and carry less weight.

---

## Detailed Document Contents

### The authorization letter

The letter records permission. It names the parties, the signatory, the tester, the effective dates, and the reference to the scope annex. It states that testing is permitted subject to the rules document. A tester reads it first. [[Authorization-Letter-Template]] provides a reusable form.

### The scope annex

The annex lists assets precisely. Networks use CIDR notation, applications use base URLs, APIs use paths and methods, and exclusions repeat the same detail. The override rule states that exclusions win. [[Scope-Definition-Template]] provides the form. [[In-Scope-and-Out-of-Scope-Assets]] explains the classification method.

### The rules document

The main document records techniques and limits, windows, rate limits, prohibited activity, special authorizations, data rules, credential rules, evidence rules, communication, stop procedures, and incident handling. [[Rules-of-Engagement-Template]] provides the form. [[Allowed-and-Prohibited-Activities]] explains the activity matrix.

### The contact sheet

The sheet holds names, phone numbers, email addresses, availability, and escalation targets. It is stored separately because it is sensitive. The general document names the roles and points to the sheet. [[Emergency-Contact-List-Template]] provides the form. [[Communication-and-Escalation]] explains the escalation path.

### The activity log

The log records each action with a time, a target, a tool, a purpose, a result, and a boundary check. It references the document versions. [[Testing-Activity-Log-Template]] provides the form.

### The change request

The request records the proposed change, the reason, the impact, and the decision. It is approved before work changes. [[Scope-Change-Request-Template]] provides the form.

### The incident and evidence records

The incident record captures unexpected events. The evidence log captures artifacts. Both use classification labels and retention dates. [[Incident-Handling-During-Testing]] and [[Evidence-Management-ROE]] cover the processes.

---

## Approval and Signature

Approval is the act that makes a document valid. The signatory must have authority over the asset. A project manager may not have that authority. The tester checks the role, not just the name. [[Authorization-and-Written-Permission]] covers the chain of delegated rights.

Electronic signatures are acceptable when the parties recognize them and the method identifies the signer. A scanned signature is common. The tester retains the original or a reliable copy. The approval record states the date and the version. A document with an approval record but no signature is not valid.

### Partial approval

A document may be approved with exceptions. The exceptions are listed in the document itself, not in an email. A tester who learns of an exception verbally asks for it to be written. An exception that narrows permission is safe. An exception that widens permission needs a formal change. [[Scope-Change-Request-Template]] provides the structure.

---

## Storage and Retrieval

Documents are stored where the tester can reach them during the engagement. A document locked in an office is not useful at 22:00. An approved repository with offline copies for field work is better. The offline copy carries a label and is returned or destroyed at the end. [[Physical-Testing-Authorization]] covers printed extracts.

Retrieval is tested before the engagement. The tester confirms that the current version can be opened and that the contact sheet is readable. A document that cannot be retrieved when needed is as useless as no document. A simple check at kickoff prevents a common failure. The tester also confirms that the contact sheet can be read offline.

### Retention and destruction

The contract states how long records are kept. Privacy rules may require earlier deletion of contact details. A legal hold suspends deletion. The register records the retention date for each document. A scheduled review removes records when the date passes and the hold is absent. [[Data-Handling-and-Privacy]] covers the legal basis.

---

## Operational Checklist

1. Identify every document in the set.
2. Confirm each version and state.
3. Confirm signatures and effective dates.
4. Check consistency across asset lists, dates, names, and limits.
5. Store documents in the approved location.
6. Verify retrieval before the window.
7. Record versions in the activity log header.
8. Issue a new version for every approved change.
9. Archive superseded versions without deleting them.
10. Retain and destroy records on schedule.

The checklist can be used at kickoff and at each phase. It turns document control into a repeatable action.

---

## Review and Improvement

At the end, review the document register. Was every document current and signed? Did any action occur under a superseded version? Was every change approved? Were records archived? The answers feed the next engagement. A common improvement is a single register that links all documents for one engagement. The register reduces the chance that a tester reads an outdated copy. Another is a filename convention that includes the version. A third is an automated expiry alert.

### Lessons for the lab

A lab exercise with a small document set teaches the discipline. Write the documents, run a session, issue a change, and audit the set. A second person checks for gaps. This habit transfers directly to client work, where the consequences of a gap are much larger.

---

## Worked Scenarios

### Scenario one: the unsigned draft

A tester receives a rules document by email with a note saying it is final. The signature block is empty. The tester asks for the signed version before starting. The client confirms and sends it. The test starts only after the signed version arrives.

### Scenario two: the mid test change

A new asset is added during the engagement. The tester completes a change request. The client signs it. A new scope annex version is issued. The tester records the new version in the activity log and checks the target list again. Testing of the new asset begins only after these steps.

### Scenario three: the stale document

A standing program uses a rules document from the previous year. The tester checks the effective dates and finds they have expired. The test is stopped until a renewal is signed. The old document is archived with a note explaining why it was not used.

### Scenario four: the inconsistency

The scope annex lists a host that the rules document excludes. The tester stops and asks for clarification. The client issues a corrected annex that removes the host. The inconsistency is recorded as a near miss and reviewed at the end.

---

## Five Depth Levels Applied to Documentation

1. Fundamentals. Rules documents must be signed, current, and retrievable.
2. Core theory. Versioning preserves what was in force. Consistency across the document set prevents conflicting instructions.
3. Technical internals. Version records, change requests, log headers, and labels make control operational.
4. Practical implementation. Check the version before each session, log it, and issue a new version for every change.
5. Advanced practice. Programs automate version control, consistency checks, retention, and audit evidence.

---

## Practical Implementation in an Authorized Lab

### Exercise: manage a lab document set

1. Write a lab authorization, a scope annex, and a rules document.
2. Assign version 1.0 to each and record the issue date.
3. Write a contact sheet with roles and no real personal data.
4. Create a log header that references all three versions.
5. Run a lab session and record the versions in the log.
6. Introduce a change, such as adding a third host.
7. Complete a change request and issue version 1.1 of the scope annex.
8. Archive version 1.0 without deleting it.
9. Update the log header and continue.
10. Review whether every action can be tied to a version.

### Troubleshooting

- A document has no version. Add one before use.
- Two documents disagree. Stop and resolve in writing.
- A signed page is missing. Treat the document as unsigned.
- A change was implemented without approval. Stop and restore the previous state.
- An archived document has been deleted. Record the loss and reconstruct from approved copies where possible.

---

## Advanced Practice: Program Governance

Large programs maintain a document register. Each engagement has an entry with the document identifiers, versions, dates, signatories, and status. A script checks for expired documents and inconsistent scope entries. A dashboard shows which engagements are active. The test lead receives alerts when a renewal is due.

Automated consistency checks compare asset lists across documents. A mismatch is flagged before the engagement starts. The check does not replace human review, because context such as a shared host may not be captured in data. The combination of automation and review is the strongest control.

### Continuous testing programs

Standing authorization complicates document control. A yearly document covers recurring windows, but each window still needs confirmation. The register records the standing document and the per window confirmation. A change in assets or staff invalidates future slots until the documents are updated. [[Testing-Windows-and-Scheduling]] covers the scheduling side. [[Scope-Change-Request-Template]] covers the change process.

---

## Review and Improvement

At the end, review the document set. Was every document approved and current? Was every change recorded? Did any action occur under a superseded version? The answers feed the next engagement. A common improvement is a checklist that lists every required document and its state. Another is a naming convention that includes the version in the filename.

### Lessons for the lab

A lab exercise with three documents and one change teaches the whole discipline. Write the documents, run a session, make a change, update the versions, and review the record. A second person can audit the set and look for gaps. This practice makes document control a habit rather than an afterthought.

---

## The Document Set as Evidence

The document set is itself evidence. If an action is questioned, the signed authorization, the current scope annex, the rules document, the change history, and the activity log together show what was permitted and what was done. A complete set is a strong defense. A partial set leaves gaps that others will fill with assumptions.

A tester keeps the set contiguous. Every version has a predecessor except the first. Every change has an approval. Every action has a log entry with a version reference. These links let a reviewer follow the chain from permission to action. [[Evidence-Management-ROE]] describes the same idea for artifacts.

### Common gaps

The most common gap is an unrecorded change. A tester adds a host to the target list after a verbal agreement and forgets to document it. The activity log then shows an action with no matching scope version. Another gap is a missing signature page. A third is a contact sheet that was never updated after staff changes. Each gap is preventable with the checklist.

---

## Working With Multiple Teams

A large engagement may involve several testing teams. Each team uses the same document set but has its own activity log. The test lead maintains the master register. A change is communicated to every team through the agreed channel. A team that continues under an old version after a change is a risk. The lead confirms receipt of each change notice. [[Communication-and-Escalation]] covers the message structure.

Subcontractors receive the same documents. Their testers are named in the authorization. If a subcontractor changes personnel, the document is amended. [[Third-Party-Infrastructure]] covers subcontractor authorization. A subcontractor who works from a separate document creates an inconsistent record.

---

## Defensive Relevance and Detection

A complete document set helps defenders interpret activity. The security team can check the version, the window, and the contact list before responding to an alert. A tester who works under an unclear document creates confusion. A current version in the log header lets the defender verify that the activity was expected. [[Communication-and-Escalation]] covers the message structure. Detection and remediation remain part of the exercise.

---

## Common Mistakes and Misconceptions

- Treating an unsigned draft as authorization.
- Editing a document in place without a new version.
- Using a superseded version because it is easier to find.
- Letting the scope annex and rules document disagree.
- Forgetting to archive old versions.
- Recording actions without referencing the document version.
- Treating a provider policy change as automatic.
- Keeping contact details longer than the retention rule allows.
- Working from a document that cannot be retrieved during the window.
- Assuming that a subcontractor can use its own version of the rules.

---

## Complete Lab Record Set Example

The following fictional example shows how the documents fit together. It uses reserved addresses and no real personal data.

```text
Engagement: LAB-DOC-2026-001
Documents:
  Authorization LAB-AUTH-1.0 signed 2026-11-26
  Scope annex LAB-SCOPE-1.2 effective 2026-11-28
  Rules of engagement LAB-ROE-2.1 effective 2026-11-28 to 2026-12-05
  Contact sheet LAB-CONTACT-1.0 reviewed 2026-11-26
Activity log header references all four versions
Change: LAB-CHG-001 added a third host, approved 2026-11-30
Resulting versions: SCOPE 1.3 and ROE 2.2, both effective 2026-11-30
Archived: SCOPE 1.2 and ROE 2.1 retained with their original dates
```

This example shows the important properties. Each document has a version and a date. The activity log references the versions. The change has an identifier and an approval date. The new versions have effective dates and the old versions are retained. A reviewer can reconstruct the timeline without asking anyone.

### Why the example matters

A tester who can build this record set for a lab can build it for a client. The only difference is the number of assets and people. The discipline of versioning, approval, logging, and archiving is the same at every scale. [[Sample-Rules-of-Engagement-Document]] shows how the main document reads when the fields are filled in.

## Summary

Rules of engagement documentation is a controlled set of documents, not one file. Each document has an owner, a version, a state, and a retention rule. Keep the authorization, scope, rules, contacts, logs, changes, evidence, incidents, and handover aligned. Use explicit versions, require signatures for material changes, and archive old versions. Check the current version before each session and record it in the log. A session that crosses a version change carries both versions with times. Templates in this module provide the forms. A document set that is easy to audit is also easy to trust, which is the point of the whole exercise. A test that cannot be tied to a signed version is not a controlled test. Permission is only as durable as the record that proves it.

## Related Notes

- [[Sample-Rules-of-Engagement-Document]]
- [[Authorization-and-Written-Permission]]
- [[Scope-Definition]]
- [[Rules-of-Engagement-Template]]
- [[Testing-Activity-Log-Template]]

## References

- [Technical Guide to Information Security Testing and Assessment, NIST SP 800-115](https://csrc.nist.gov/pubs/sp/800/115/final) — NIST. September 2008. Accessed 2026-11-26.
- [Traffic Light Protocol version 2.0](https://www.first.org/tlp/) — FIRST. August 2022. Accessed 2026-11-26.
- [NIST SP 800-53 Revision 5 — Security and Privacy Controls](https://csrc.nist.gov/pubs/sp/800/53/r5/upd1/final) — NIST. Accessed 2026-11-26.
- [Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/) — OWASP. Version 4.2. Accessed 2026-11-26.
- [Incident Response Recommendations, NIST SP 800-61 Revision 2](https://csrc.nist.gov/pubs/sp/800/61/r2/final) — NIST. Accessed 2026-11-26.
