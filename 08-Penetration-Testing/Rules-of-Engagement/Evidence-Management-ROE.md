---
title: Evidence Management in Rules of Engagement
aliases:
  - Evidence Rules
  - ROE Evidence Handling
tags:
  - penetration-testing
  - rules-of-engagement
  - evidence
  - data
type: concept
category: Core Rules of Engagement
difficulty: intermediate
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# Evidence Management in Rules of Engagement

> [!info]+ Key idea
>
> Evidence rules state what may be captured, how it is labeled and stored, who may access it, and when it is destroyed. Evidence must support a finding without exposing more data than the engagement permits.

> [!warning]+ Authorization boundary
>
> Capture evidence only from in-scope systems during the window. Do not collect personal data, credentials, or third party information beyond the written limits.

---

## Why Evidence Needs Rules

A finding without evidence is an assertion that cannot be checked. A client cannot act on an assertion, and a tester cannot defend one. Evidence turns a claim into something the client can inspect. But evidence collection is itself an activity with boundaries. A screenshot can capture personal data. A log export can contain secrets. A packet capture can record other people's traffic. Without written rules, a tester may collect evidence that creates more risk than the finding it supports.

Evidence rules also protect the integrity of the test. A finding may be questioned weeks later. The tester needs to show what was observed, when, and on which system. The evidence record also shows which version of the rules was in force, so a reviewer can confirm that the capture was permitted at the time. A labeled, timestamped artifact with a clear chain of custody answers that question. An unlabeled file in a folder does not. The record is as important as the image or log it describes. [[Data-Handling-and-Privacy]] covers the privacy side; this note focuses on the evidence process.

---

## Fundamentals: What Counts as Evidence

### Evidence types

| Type | Example | Strength | Caution |
|---|---|---|---|
| Screenshot | Application error page | Easy to read | May capture unrelated data |
| Log excerpt | Lines showing an event | Precise and small | May contain tokens or names |
| Command output | Scanner result for a host | Reproducible | Must record the exact command |
| Network capture | Packets for a lab conversation | Detailed | Broad captures are excessive |
| Configuration excerpt | Setting that enables a weakness | Direct proof | May contain secrets |
| Written note | Observation of a physical door | Works when images are unsafe | Needs time and location |
| Hash of an artifact | Integrity check for a file | Proves no change | Does not show content |

A good evidence set uses the smallest artifact that proves the point. A short log excerpt is usually better than a full export. A written note is often better than a photograph of a person.

### Qualities of good evidence

Evidence should be relevant, minimal, authentic, and traceable. Relevant means it supports the specific finding. Minimal means it contains no more data than needed. Authentic means it was captured from the stated source and not altered. Traceable means the artifact has a record of who captured it, when, where, and under which rules document version.

### The evidence log

An evidence log is a table with one row per artifact. It records an identifier, a description, the source, the capture time, the tool or method, the classification label, the storage location, the purpose, the retention date, and the destruction record. The log is itself an artifact and carries a classification label. It is updated during the engagement, not after it. [[Testing-Activity-Log-Template]] provides a related structure for activity records.

---

## Core Theory: Chain of Custody

### What chain of custody means

Chain of custody is the documented history of an artifact from capture to destruction. It answers who held the artifact at each point and why. In legal settings, a break in the chain can make evidence unusable. In penetration testing, the same idea builds trust. A client who sees a complete record can rely on the finding. A client who sees gaps will question it.

### The stages

1. Capture with a recorded time, source, and method.
2. Label with a classification and a purpose.
3. Store in an approved location with limited access.
4. Transfer through the agreed channel with the label attached.
5. Use in analysis and reporting without alteration.
6. Retain until the agreed date.
7. Destroy with a recorded method and time.

Each stage has a record. A transfer records who sent it, who received it, and when. A destruction records the method and the person. A tester does not skip stages to save time.

### Integrity

Integrity means the artifact has not changed. A common technique is to calculate a cryptographic hash of a file at capture and compare it later. If the values match, the file is unchanged. The hash itself is recorded in the evidence log. This is useful for artifacts that may be questioned. The methodology note at `08-Penetration-Testing/Methodology/Evidence-Collection.md` provides additional background.

---

## Technical Internals: Writing Evidence Rules

### The evidence section of the rules document

A good evidence section contains the following statements.

1. Which artifact types are permitted.
2. Which data categories must be excluded or redacted.
3. The naming convention for artifacts.
4. The classification labels used and who assigns them.
5. The approved storage location and encryption requirement.
6. The transfer channel and the rule against personal accounts.
7. The access list and how access is logged.
8. The retention period.
9. The destruction method and who confirms it.
10. The rule for accidental over collection.

### Artifact naming

A consistent name carries context. The illustrative convention below is fictional.

```text
ENGAGEMENTID_DATE_ARTIFACTTYPE_TARGET_SEQUENCE
LAB-20261126-screenshot-web01-001.png
LAB-20261126-logexcerpt-web01-002.txt
```

The name states the engagement, the date, the type, the target, and a sequence number. A reviewer can find an artifact without opening it. A common error is using names like final2.png, which carry no context. A consistent name also makes a missing sequence number visible.

### Classification and labels

FIRST Traffic Light Protocol version 2.0 provides four labels. TLP:RED is for individual recipients only. TLP:AMBER allows need to know sharing within an organization and its clients. TLP:AMBER+STRICT restricts sharing to the organization. TLP:GREEN allows community sharing. TLP:CLEAR allows public sharing. The label is placed directly before the information in messages and in the header and footer of documents. The source is responsible for ensuring that recipients understand the rules.

Most technical evidence is amber because it reveals internal details. Evidence involving people may be amber plus strict. The tester assigns the label at capture time. [[Data-Handling-and-Privacy]] explains the legal reasons.

### Illustrative evidence record

```json
{
  "id": "LAB-20261126-logexcerpt-web01-002",
  "source": "192.168.56.10 application log",
  "method": "filtered command output",
  "classification": "TLP:AMBER",
  "purpose": "shows verbose error logging",
  "sha256": "not calculated in lab example",
  "retention_until": "2026-12-26",
  "destroyed": false
}
```

The record is complete without exposing content. A common error is omitting the purpose. Without it, nobody can tell why the artifact was kept.

---

## Mermaid: Evidence Lifecycle

The diagram shows the path from capture to destruction. Each stage has a record.

```mermaid
flowchart TD
  A["Need for evidence identified"] --> B{"Artifact supports a finding"}
  B -->|No| C["Do not capture"]
  B -->|Yes| D{"Within collection rules"}
  D -->|No| C
  D -->|Yes| E["Capture with time and source"]
  E --> F["Assign TLP label and purpose"]
  F --> G["Store in approved location"]
  G --> H["Use in analysis and report"]
  H --> I["Retain until agreed date"]
  I --> J["Destroy and record method"]
```

The first two gates prevent over collection. The later stages preserve integrity and control access. A skipped stage creates a gap in the chain of custody.

---

## Legal and Regulatory Context

Evidence may contain personal data, regulated data, or third party information. Privacy law requires minimization and limits retention. Sector rules may require deletion on a fixed schedule. Contract law may state who owns the artifacts. A tester follows the written decision of the client. The rules document records which rules apply to each evidence category.

Cross border transfer matters. An artifact stored in a different country is a transfer. The tester confirms where the approved storage is located. A provider that replicates storage automatically may create a transfer without the tester's knowledge. [[Cloud-Provider-Restrictions]] covers provider regions.

### Ownership of artifacts

The client usually owns the evidence because it describes the client's systems. The testing organization may retain a copy for quality review if the contract permits it. The rules document states whether copies are allowed and where they may be stored. A tester who keeps a personal copy without permission breaches the agreement. The handover list states exactly what was transferred and confirms that no other copies remain. A copy kept for training must contain no client data at all. [[Data-Handling-and-Privacy]] covers purpose limitation.

---

## Detailed Capture Rules by Source

### Application interfaces

Evidence from an application should show the behavior, not the data. A screenshot of a page that displays an error is useful. A screenshot that also displays a customer record is not. The tester closes unrelated tabs, hides notifications, and uses a test account with synthetic data where possible. If the client provides a staging environment with synthetic data, the tester uses it. This removes most privacy risk at the source.

### Logs

A log excerpt should be filtered at the source. The tester writes a filter that selects the relevant time window and event type before exporting. The filter and the command are recorded in the evidence log. A reviewer can then reproduce the excerpt. A full export is avoided because it may contain sensitive fields that are difficult to remove later. [[Data-Handling-and-Privacy]] gives an example of a filter that removes email addresses.

### Command output

Command output is reproducible when the exact command is recorded. The tester saves both the command and the output. A tool version is recorded where it affects the result. A common error is saving only the output and forgetting the flags that produced it. The evidence log therefore includes a method field.

### Physical observations

A written note is preferred. It states the time, the location, what was observed, and who observed it. A photograph is used only when the rules permit it and when no person or personal document appears. [[Physical-Testing-Authorization]] covers the boundary in detail.

### Social engineering results

Aggregate counts are preferred. A record states how many messages were delivered, clicked, or submitted, without naming people. The classification is usually amber or amber plus strict. [[Social-Engineering-Authorization]] covers the governance side.

### Network captures

A capture filter limits collection to the in scope hosts and the relevant protocol. The tester records the filter. A broad capture is deleted and replaced with a filtered one. A capture that includes traffic from another tenant is reported as an over collection event. [[Third-Party-Infrastructure]] explains why other tenants are never in scope.

---

## Chain of Custody in Detail

### Recording transfers

Every transfer records the sender, the recipient, the time, the artifact identifier, and the channel. A transfer between two systems used by the test team is recorded. A transfer to the client is recorded. A transfer to a third party requires permission and is recorded with the permission reference. FIRST TLP version 2.0 states that a recipient who wants to share information more widely must obtain explicit permission from the source. The evidence log captures that permission.

### Access control

Access to artifacts is limited to named people. The rules document states who may view each classification. Amber evidence is usually visible to the test lead and the named client contact. Red evidence is visible only to the named individual. Access is logged where the storage system supports it. A periodic review removes access from people who no longer need it.

### Integrity verification

A hash is calculated at capture and recorded. Before an artifact is used in a report, the hash is recalculated and compared. A mismatch means the artifact changed and must be investigated. A match supports the claim that the evidence is unchanged. The hash does not prove where the artifact came from, so the source record is equally important. Both are needed. A hash without a source tells you that two files match but not what they describe. A source without a hash tells you where a file came from but not whether it changed.

### Legal holds

A legal hold overrides the retention date. When the client issues a hold, the tester records it in the evidence log and suspends deletion. The hold states which artifacts are covered and who releases it. A tester who deletes evidence under a hold breaches the rules and may harm the client's legal position. [[Incident-Handling-During-Testing]] covers the incident context in which holds often arise.

---

## Operational Checklist

1. Confirm the artifact supports a finding.
2. Confirm the collection rules permit it.
3. Capture with time, source, and method.
4. Apply a FIRST TLP label immediately.
5. Record the purpose in the evidence log.
6. Calculate and record a hash where useful.
7. Store in the approved encrypted location.
8. Transfer only through the agreed channel.
9. Limit access to named people.
10. Retain until the agreed date or legal hold.
11. Destroy with a recorded method.
12. Record the destruction.

The checklist is short enough to attach to the log template. It turns an abstract policy into twelve actions. In a lab, use the same checklist so that the habit is formed before client work.

---

## Review and Improvement

At the end of the engagement, review the evidence log field by field. Are all identifiers unique? Are all sources named? Are all labels assigned? Are all retention dates set? Are all destructions recorded? Any gap is corrected and reported. The review also asks whether any artifact was collected that did not support a finding. Those artifacts are deleted because they add risk without value.

A common improvement is to shorten the list of permitted artifact types. Teams that allow too many types tend to collect too much. Another improvement is a standard redaction checklist for screenshots, such as closing notifications and hiding address bars. A third is a pre approved filter for common log formats. These small tools make the right action the easy action.

### Lessons for the lab

A lab exercise can capture a single artifact and follow it through the entire lifecycle. The tester records the capture, assigns a label, stores it, hashes it, uses it in a short finding, and destroys it on schedule. A second person then audits the record. This teaches both the tester and the reviewer what a complete record looks like.

---

## Worked Scenarios

### Scenario one: the noisy screenshot

A tester captures a screenshot that includes a notification with a colleague's name. The tester retakes it with the notification closed rather than redacting it later. The first capture is deleted. The evidence log records only the clean artifact.

### Scenario two: the token in a log

A log excerpt contains a session token. The tester applies a filter that removes token fields and saves only status codes and timestamps. The original export is deleted. The deviation is recorded because the first capture exceeded the rules.

### Scenario three: the questioned finding

A client questions a finding weeks later. The tester produces the evidence record with the capture time, the command used, the classification label, and a hash. The artifact is unchanged. The finding stands.

### Scenario four: the missed destruction

An artifact remains in storage after its retention date. The tester discovers it during a review, deletes it, and records the late destruction. The delay is reported because the rule was breached even though no harm occurred.

---

## Five Depth Levels Applied to Evidence

1. Fundamentals. Evidence supports findings and must follow written collection rules.
2. Core theory. Chain of custody makes evidence reliable. Integrity checks prove it is unchanged.
3. Technical internals. Use naming conventions, TLP labels, evidence logs, approved storage, and recorded destruction.
4. Practical implementation. Capture the minimum, label immediately, store securely, transfer through agreed channels, and destroy on schedule.
5. Advanced practice. Programs automate labeling, hash capture, access logging, and retention enforcement across many engagements.

---

## Practical Implementation in an Authorized Lab

### Exercise: capture and manage one artifact

1. Create a local test page that prints a verbose error message.
2. Write an evidence rule that permits a screenshot of the error area only.
3. Capture the screenshot with no unrelated windows open.
4. Name it using the convention from this note.
5. Record an evidence log entry with time, source, method, purpose, and label.
6. Calculate a hash of the file if a tool is available and record it.
7. Store it in an approved local folder.
8. Set a retention date one week ahead.
9. Delete the file on that date and record the deletion.
10. Review whether the finding is still supported without extra data.

### Illustrative command

The following command is illustrative and NOT_TESTED. It calculates a hash used to verify that an artifact has not changed.

```bash
sha256sum LAB-20261126-screenshot-web01-001.png
```

The `sha256sum` tool computes a SHA-256 hash of the named file. Expected output is a hexadecimal string followed by the filename. Common errors include a wrong path, which produces a file not found message, and comparing a hash from a different file. Defensively, the hash lets a reviewer confirm integrity without opening the artifact.

### Troubleshooting

- An artifact contains unexpected data. Delete it and recapture with a tighter filter.
- A label is missing. Assign one before storing.
- A transfer channel is not approved. Stop and ask the contact.
- A hash differs from the recorded value. Treat the artifact as changed and investigate.
- A retention date has passed. Delete and record the destruction.

---

## Advanced Practice: Evidence Automation

Large programs manage thousands of artifacts. A standard template requires a label, a purpose, and a retention date before a file can be saved. A hash is calculated automatically. Access is logged. A scheduled job deletes artifacts when the date passes and writes a destruction record. A sample of deletions is audited. These controls reduce the chance of a stale artifact.

Automation also enforces redaction. A scanner detects patterns that look like email addresses, card numbers, or tokens. A flagged artifact is quarantined for review. The reviewer either approves it with redaction or deletes it. This catches mistakes before a report is shared. [[Data-Handling-and-Privacy]] covers the same patterns from the privacy side.

### Working with counsel

Some engagements involve legal proceedings. Evidence rules become stricter. A legal hold may prevent destruction until a case closes. The tester follows the instruction of the client's legal team and records the hold in the evidence log. The retention date is replaced by the hold condition. A tester who destroys evidence under a hold creates a serious problem. [[Incident-Handling-During-Testing]] covers related events.

---

## Review and Improvement

At the end, review the evidence log. Does every artifact have a label, a purpose, a source, a time, and a destruction plan? Was any artifact collected without a rule? Was any transfer made through an unapproved channel? The answers feed the next engagement. A common improvement is to reduce the number of screenshots in favor of structured text notes.

### Lessons for the lab

A lab can practice the full lifecycle with fictional data. Capture, label, store, hash, use, and destroy an artifact. Then search for copies. If copies remain, improve the method. This teaches that evidence rules are operational, not decorative.

---

## Classification Decisions in Practice

Classification is applied at capture because the tester knows the context at that moment. A screenshot of a public marketing page may be clear if the client permits public release. A screenshot of an internal application page is usually amber. A screenshot that includes an employee name is amber plus strict or red depending on the client's rules. A report that combines several artifacts takes the highest label among its contents unless the client decides otherwise.

The label travels with the artifact. In a message, it appears directly before the information. In a document, it appears in the header and footer of each page. The label should be readable, and the source is responsible for making sure recipients understand it. A recipient who wants to share more widely asks the source. These are the operating rules of FIRST TLP version 2.0.

### When in doubt

A tester who is unsure assigns the stricter label. It is always possible to downgrade a label with permission. It is not possible to recover information after an overly wide share. A stricter label slows sharing slightly but protects the client. This is the same conservatism used for scope decisions.

---

## Working With the Client's Evidence Team

Some clients have a dedicated evidence or legal team that specifies the format and storage of artifacts. The tester follows those instructions even when they differ from personal preference. The rules document records the requirement. If the client has no such team, the tester proposes the structure in this note and asks for approval.

The client may require a specific chain of custody form. The tester completes it at each stage rather than reconstructing it later. A reconstructed record is weaker because it relies on memory. The tester fills each field at the moment of capture or transfer, even when the engagement is busy. A form filled at capture is a contemporaneous record and carries more weight.

### Handover

At the end of the engagement, artifacts are handed over through the agreed channel. The handover records what was transferred, to whom, and when. The tester retains a copy only if the contract permits it. Any retained copy follows the same retention and destruction rules. [[Rules-of-Engagement-Documentation]] covers the final record set.

---

## Defensive Relevance and Detection

Evidence collection should not interfere with the client's monitoring. A tester who exports entire logs may remove data defenders need. The tester coordinates with the security team and takes only filtered excerpts. Detection and remediation remain part of the exercise. [[Communication-and-Escalation]] covers the contact structure. The handover and the destruction record complete the process.

---

## Common Mistakes and Misconceptions

- Capturing everything in case it is useful later.
- Leaving labels off artifacts until the report is written.
- Storing evidence in a personal cloud service.
- Forgetting to record the command or method used.
- Keeping copies after the engagement ends.
- Treating a redaction overlay as removal of the underlying data.
- Ignoring a legal hold and deleting evidence on schedule.
- Giving all artifacts the same label without considering their contents.
- Reconstructing the evidence log at the end of the engagement instead of during it.

---

## Summary

Evidence management turns observations into reliable artifacts without exceeding the boundary. Capture only what supports a finding, label it with a FIRST TLP classification, record the source and method, store it securely, and destroy it on schedule. Maintain a chain of custody so that a finding can be defended later. Related rules are in [[Data-Handling-and-Privacy]] and [[Credential-Handling]]. Evidence that is small, labeled, and traceable is useful long after the test ends. The handover and the destruction record complete the chain, so finish both before closing the engagement file. A missing destruction record leaves an artifact in an unknown state.

## Related Notes

- [[Data-Handling-and-Privacy]]
- [[Credential-Handling]]
- [[Testing-Activity-Log-Template]]
- [[Communication-and-Escalation]]
- `08-Penetration-Testing/Methodology/Evidence-Collection.md`

## References

- [Traffic Light Protocol version 2.0](https://www.first.org/tlp/) — FIRST. August 2022. Accessed 2026-11-26.
- [Technical Guide to Information Security Testing and Assessment, NIST SP 800-115](https://csrc.nist.gov/pubs/sp/800/115/final) — NIST. September 2008. Accessed 2026-11-26.
- [NIST SP 800-53 Revision 5 — Security and Privacy Controls](https://csrc.nist.gov/pubs/sp/800/53/r5/upd1/final) — NIST. Accessed 2026-11-26.
- [Regulation 2016/679 — General Data Protection Regulation](https://eur-lex.europa.eu/eli/reg/2016/679/oj) — European Union. Accessed 2026-11-26.
- [Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/) — OWASP. Version 4.2. Accessed 2026-11-26.
