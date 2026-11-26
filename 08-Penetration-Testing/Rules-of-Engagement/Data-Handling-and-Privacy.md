---
title: Data Handling and Privacy
aliases:
  - Test Data Handling
  - Privacy in Penetration Testing
tags:
  - penetration-testing
  - rules-of-engagement
  - privacy
  - data
type: concept
category: Core Rules of Engagement
difficulty: intermediate
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# Data Handling and Privacy

> [!info]+ Key idea
>
> Test evidence can contain personal or regulated data. The rules document states what may be collected, how it is classified and stored, who may see it, and when it must be destroyed. Collect the minimum needed and apply FIRST TLP labels to every artifact.

> [!warning]+ Authorization boundary
>
> Use only lab data or data you are authorized to hold. Never copy real personal data into a report, a personal device, or an external service.

---

## Why Data Handling Is a Rules Matter

A penetration test produces data. Screenshots, log excerpts, response bodies, configuration files, and notes all become artifacts. Some of that data describes people. An error message may include a name. A log may include an email address. A database response may include health or payment information. Once the tester holds that data, new duties begin.

Those duties are part of the rules of engagement because they define the boundary of collection and sharing. A client may permit testing an application but prohibit copying its data. A tester who captures an entire response body has crossed that boundary even though the application was in scope. Data handling rules turn an vague caution into checkable limits.

Privacy law makes this more than a professional courtesy. The General Data Protection Regulation in the European Union requires a lawful basis, transparency, minimization, and limits on storage and transfer. Sector rules such as HIPAA and PCI DSS add duties for health and payment data. A tester who mishandles a single artifact can create a reportable incident. [[Third-Party-Infrastructure]] covers additional duties when data belongs to a provider or another tenant.

---

## Fundamentals: Key Concepts

### Definitions

Personal data means information that relates to an identifiable person. A name, an email address, an IP address linked to a person, or an employee identifier can all qualify. Sensitive personal data includes categories such as health information, biometric data, and financial details. Regulated data is a broader term that includes data governed by sector rules, such as payment card data.

Data minimization means collecting only what is needed for the stated purpose. In testing, the purpose is to support a finding. A screenshot of a page title may be enough to show that an error message is verbose. A full export of the underlying table is not needed. The tester applies the minimum necessary rule at capture time, not later.

A data controller decides why and how personal data is processed. A data processor acts on the controller's instructions. In most engagements the client is the controller and the tester is a processor. The tester therefore acts only on documented instructions and does not reuse test data for other purposes.

### The data lifecycle in testing

| Stage | Rule |
|---|---|
| Collection | Capture only what supports a finding |
| Classification | Apply a TLP label and note any regulated category |
| Storage | Use approved encrypted storage with limited access |
| Transfer | Use the agreed channel, never personal accounts |
| Use | Keep inside the engagement purpose |
| Retention | Keep only as long as the contract requires |
| Destruction | Delete on schedule and record the deletion |

Each stage needs a written rule. A document that only says handle data carefully is not sufficient.

---

## Core Theory: Why Boundaries Exist

### The risk of over collection

A tester who collects more data than needed creates risk without adding value. The extra data may reveal personal information that the client did not intend to share with the testing team. It may cross a border when a report is stored in another country. It may be exposed if the tester's laptop is lost. The safest evidence is the smallest evidence that supports the finding.

Over collection often happens through defaults. A proxy records every request and response. A screenshot captures the whole screen. A log export includes all fields. The tester configures tools to reduce capture before the test, not after. [[Evidence-Management-ROE]] covers the configuration side.

### The purpose limitation principle

Data collected for a penetration test cannot be reused for another purpose. A tester cannot take an email list found during testing and use it for marketing, research, or a later engagement. The purpose is defined in the rules document. Any new use requires a new agreement. This principle is simple and is often breached by accident when files are copied into a general working folder.

### The sharing boundary

FIRST Traffic Light Protocol version 2.0 provides four labels. TLP:RED restricts information to the eyes and ears of individual recipients, with no further disclosure. TLP:AMBER allows sharing on a need to know basis within an organization and its clients. TLP:AMBER+STRICT restricts sharing to the organization only. TLP:GREEN allows sharing within a community but not through public channels. TLP:CLEAR allows public sharing. The source sets the label, and a recipient who wants to share more widely must obtain explicit permission. A tester applies a label to every artifact and to the report as a whole.

### Legal frameworks

The GDPR is the most widely cited privacy regulation. It applies to processing personal data of people in the European Union and has implications for testers elsewhere. HIPAA governs protected health information in the United States. PCI DSS governs payment card data. These frameworks are not interchangeable. The client's legal team identifies which apply. The tester implements the resulting rules and records which decision governs each data category.

---

## Technical Internals: Building the Data Rules

### The data section of the rules document

A good data section contains the following statements.

1. Categories of data that may be encountered.
2. Categories that must not be collected.
3. The maximum detail allowed in evidence, such as redacted fields.
4. The classification labels used and who assigns them.
5. The approved storage location and encryption requirement.
6. The approved transfer channels and forbidden channels.
7. Access rules, including who may view artifacts.
8. Retention period and destruction method.
9. Cross border rules, including where data may be stored.
10. The procedure for accidental collection.

### Redaction

Redaction removes identifying details before an artifact is shared. A screenshot may show an error message but hide a name. A log excerpt may show a timestamp and status code but hide a session token. Redaction must be applied to the copy, not just hidden by formatting, because underlying data can remain in a file. The tester verifies that the shared copy contains no sensitive value. [[Evidence-Management-ROE]] explains evidence handling in depth.

### Storage and transfer

Artifacts are stored in an approved encrypted location. A personal laptop is acceptable only if the client permits it and encryption is enforced. A personal cloud drive or a public paste service is never acceptable. A tester who needs more storage asks the client rather than choosing a convenient service. Transfer uses the channel named in the communication plan. FIRST TLP labels travel with the artifact. An email subject line can carry the label, and documents can carry it in the header and footer of each page.

### Illustrative data record

The following fictional record shows how classification is documented.

```json
{
  "artifact": "screenshot-login-error.png",
  "source": "lab application",
  "contains_personal_data": false,
  "redaction_applied": true,
  "classification": "TLP:AMBER",
  "storage": "approved encrypted share",
  "retention_until": "2026-12-26",
  "destruction_recorded": false
}
```

The record states what was captured, what was removed, who may see it, and when it will be destroyed. A common error is leaving the destruction field blank. Keep the record until deletion is confirmed.

---

## Mermaid: Data Decision

The diagram shows the decision a tester makes before capturing an artifact.

```mermaid
flowchart TD
  A["Potential artifact"] --> B{"Needed to support a finding"}
  B -->|No| C["Do not capture"]
  B -->|Yes| D{"Contains personal or regulated data"}
  D -->|Yes| E{"Redaction possible"}
  E -->|No| C
  E -->|Yes| F["Redact and capture minimum"]
  D -->|No| G["Capture minimum"]
  F --> H{"Classification assigned"}
  G --> H
  H --> I["Store in approved location"]
  I --> J["Transfer by agreed channel"]
  J --> K["Record retention and destroy on schedule"]
```

The first gate is the most important. If the artifact does not support a finding, there is no reason to hold it. The redaction gate prevents a useful observation from becoming a privacy problem.

---

## Legal and Regulatory Context

The GDPR requires that processing have a lawful basis. For a penetration test, the client often relies on legitimate interests or a contractual necessity. The tester records that the client made this decision. The tester also records the data categories involved and the regions where data is stored. A test that moves data between regions must follow the client's transfer rules.

HIPAA applies to protected health information. A tester working on a healthcare application may encounter records in logs or responses. The rules document should state that such records must not be captured and that a test system with synthetic data should be used instead. PCI DSS applies to payment card data. Card numbers must never appear in test evidence. A tester who sees one in a response must redact it immediately and report the exposure.

Sector rules often require reporting. If a tester accidentally copies regulated data, the client may need to notify a regulator. The rules document states who makes that decision. The tester provides facts and timing, not legal conclusions.

### Cross border transfer

A report stored on a server in another country is a transfer. A screenshot attached to an email sent to a foreign office is a transfer. The tester follows the client's rules and records where each artifact is stored. If a provider automatically replicates storage across regions, the tester confirms that this is permitted. [[Cloud-Provider-Restrictions]] covers provider regions.

---

## Detailed Collection Rules by Artifact Type

Different artifacts carry different risks. The tester writes a rule for each type that is likely to appear.

### Screenshots

A screenshot can capture far more than intended. Notifications, open tabs, and personal details can appear at the edge of the frame. The tester configures the screen to show only the application window and closes unrelated windows before capture. If a personal detail appears, the tester re takes the screenshot rather than relying on later redaction. Screenshots are labeled and given a retention date.

### Log excerpts

A log excerpt should include only the lines needed to show the event. The tester filters by time and event type before saving. Filtering in the tool is better than exporting a full log and editing later, because the full export may never be fully deleted. A record of the filter used helps a reviewer understand what was excluded.

### Response bodies

An HTTP response may contain a full data set. The tester captures headers and a truncated body where the tool permits it. If a full body is necessary, the tester records why and applies redaction before storage. A common technique is to capture a hash or a length rather than the content when the finding is about exposure rather than the specific data.

### Configuration files

A configuration file may contain credentials, tokens, and internal addresses. The tester records the location and the fact that a secret was exposed, but does not copy the secret. A redacted excerpt showing the key name is enough. [[Credential-Handling]] covers the handling of discovered secrets.

### Network captures

A packet capture can contain every conversation on a segment, including personal data. The tester uses capture filters to limit collection to the in scope hosts and the relevant protocol. A broad capture is almost always excessive. The capture is stored in the approved location and deleted on schedule.

### Evidence from social engineering and physical tests

These artifacts need extra care because they can involve people. Aggregate counts are preferred over named records. A photograph that includes a person is avoided unless specifically authorized. [[Social-Engineering-Authorization]] and [[Physical-Testing-Authorization]] cover the details.

---

## Handling Accidental Collection

Mistakes happen. A tool may capture more than expected. The response is standardized.

1. Stop the capture or close the tool.
2. Preserve a note of what happened, when, and which system was involved.
3. Delete the excess data from the working area using an approved method.
4. Check for copies, including temporary files and tool caches.
5. Report the event to the client contact through the agreed channel.
6. Ask the client whether the event requires a formal notification.
7. Update the data rules to prevent recurrence.

The tester does not quietly delete the event and continue. A hidden mistake prevents the client from meeting its own obligations. A reported mistake can be handled. The record uses a TLP label because it may reveal internal details.

### Verification of destruction

Deletion is not the same as destruction. A file may remain in backups, shadow copies, or caches. The tester follows the client's destruction method, which may include cryptographic erasure for encrypted storage. The destruction record states the artifact, the method, the date, and the person who performed it. A sample is verified where the method allows verification. [[Evidence-Management-ROE]] gives the full process.

---

## Operational Checklist

1. Read the data section of the rules before the first capture.
2. Configure tools to limit capture width and depth.
3. Assign a classification label at capture time.
4. Redact before storing or sharing.
5. Record the purpose of each artifact.
6. Store only in approved encrypted locations.
7. Transfer only through agreed channels.
8. Set a retention date for every artifact.
9. Delete on schedule and record the deletion.
10. Report any accidental collection immediately.

This checklist is short enough to attach to the evidence log. It turns an abstract policy into a repeatable action.

---

## Review and Improvement

At the end of the engagement, review the artifact list against the rules. Every artifact should have a purpose, a label, a retention date, and a destruction record. Any artifact that lacks these fields is reviewed. Any capture that exceeded the rules is reported. The review also asks whether the rules were too broad or too narrow. Rules that are too broad encourage over collection. Rules that are too narrow may prevent useful evidence.

A common improvement is to replace screenshots with structured notes. A note that records a status code, a timestamp, and an observation is often easier to verify and easier to share. Another improvement is a pre approved redaction tool, so that the tester does not improvise a method during the engagement.

### Lessons for the lab

A lab can practice the full lifecycle with invented personal data. Capture an artifact, classify it, redact it, store it, transfer it through a permitted local channel, and destroy it. Then search the system for copies. If copies exist, the method needs improvement. This teaches that data rules are operational, not decorative.

---

## Worked Scenarios

### Scenario one: the verbose error

An application returns a stack trace with a user's email address. The tester needs to show that the error is verbose. The tester captures a screenshot after redacting the email field. The finding describes the issue without repeating the address. The artifact is labeled amber.

### Scenario two: the accidental export

A tester exports a full log to investigate a crash. Review shows that the log contains session tokens and names. The tester deletes the export, records the event, and repeats the investigation using a filtered view that shows only status codes and timestamps. The deviation is reported to the client contact.

### Scenario three: the cross border report

A client has offices in two countries with different data rules. The tester asks where the report may be stored before writing it. The answer specifies one region. The tester configures storage accordingly and records the decision. No copy is sent to a personal account.

### Scenario four: the found credential

A configuration file contains a password. The tester records that a password was exposed but does not copy the value. The finding uses a placeholder. [[Credential-Handling]] covers this rule in detail.

---

## Five Depth Levels Applied to Data

1. Fundamentals. Test evidence can contain personal data. Collect the minimum and follow the written rules.
2. Core theory. Purpose limitation and data minimization control collection. Sharing is governed by TLP labels and law.
3. Technical internals. Write categories, redaction rules, labels, storage, transfer, retention, and destruction into the document.
4. Practical implementation. Configure tools to limit capture, redact before sharing, use approved channels, and record destruction.
5. Advanced practice. Programs automate classification, enforce storage policies, and audit artifact access across many engagements.

---

## Practical Implementation in an Authorized Lab

### Exercise: apply a data rule to evidence

1. Create a local test page that displays a fictional name and email address.
2. Write a data rule that permits capturing page structure but prohibits capturing personal fields.
3. Take a screenshot and redact the fictional personal fields.
4. Create an artifact record with a TLP label.
5. Store the record in an approved local folder.
6. Write a retention date and delete the artifact on that date.
7. Record the deletion.
8. Review whether the finding would still be supported without the personal fields.

### Illustrative command

The following command is illustrative and NOT_TESTED. It filters a fictional log to remove sensitive fields before saving an excerpt.

```bash
grep -E 'GET /login|POST /login' lab-access.log | sed -E 's/[A-Za-z0-9._%+-]+@[A-Za-z0-9.-]+/[redacted]/g' > login-evidence.txt
```

The `grep` command selects lines that contain login requests. The `sed` command replaces email addresses with the word redacted using a regular expression. The output is written to a new file. Expected output is a short list of request lines without email addresses. Common errors include an expression that fails to match a different address format, so review the output manually. Defensively, this habit keeps evidence minimal and shareable under the agreed label.

### Troubleshooting

- A screenshot contains personal data. Redact it and keep the original only if the rules permit.
- A tool records more fields than expected. Change the configuration and discard the excess.
- An artifact has no classification label. Assign one before storing it.
- A transfer channel is not approved. Stop and ask the contact.
- A retention date has passed. Delete the artifact and record the deletion.

---

## Advanced Practice: Program Governance

Large testing programs handle thousands of artifacts. Manual classification does not scale. Programs use templates that require a classification field, a retention date, and a source. Automated checks scan artifacts for patterns that look like personal data, such as email addresses or card numbers. A flagged artifact is quarantined for review. Access to artifacts is logged and reviewed monthly.

Retention is enforced by a scheduled job. When the date passes, the job deletes the artifact and writes a destruction record. A sample of deletions is audited. This reduces the risk that old findings remain accessible after the engagement ends. [[Evidence-Management-ROE]] covers the evidence side of the same process.

### Working with data owners

A tester should never decide alone whether a data category is sensitive. The client's data owner makes that decision. The rules document records the decision. If the tester encounters an unlisted category, the tester stops collecting that category and asks. This is the same default exclusion rule used for assets, applied to data.

---

## Review and Improvement

At the end of the engagement, review every artifact. Does each have a label, a purpose, a retention date, and a destruction record? Was any artifact collected without a rule? Was any transfer made through an unapproved channel? The answers feed the next data section. A common improvement is to reduce screenshot use in favor of short text notes, which are easier to redact.

### Lessons for the lab

A lab can practice data rules with fictional personal data. Create a test page with invented names, redact them, classify the artifact, and delete it on schedule. Then attempt to recover the original from a backup. If recovery is possible, the destruction rule needs a stronger method. This teaches that deletion must be verified, not assumed.

---

## Classification in Practice

Classification is applied when an artifact is created, not when the report is written. A tester who waits until the end cannot remember where each item came from or what it contains. The evidence log carries the label next to the artifact name. FIRST TLP version 2.0 requires that the label appear directly before the information in messages and in the header and footer of each page of a document. The label should be large enough to read. The source is responsible for ensuring that recipients understand the label.

A finding report is usually amber because it contains internal technical detail that could help an attacker. A report that includes personal data may be amber plus strict. A summary with no sensitive detail may be green. Public disclosure is clear and requires the client's explicit approval. A tester never assigns clear to a client artifact without written permission.

### Labels and storage controls

The label determines handling. Red artifacts are shared with named individuals only and are stored with the tightest access. Amber artifacts are stored in the approved share and accessed on a need to know basis. Green artifacts may be shared within the agreed community but not posted publicly. Clear artifacts may be published. Storage controls should reflect the label, and access should be reviewed. A label that does not change handling is only a word.

---

## Defensive Relevance and Detection

Good data handling also protects the client's monitoring. A tester who copies logs out of a system can remove evidence that defenders need. The tester should coordinate evidence collection with the security team and take only what the rules permit. Detection and remediation remain part of the exercise. [[Incident-Handling-During-Testing]] covers the response path.

---

## Common Mistakes and Misconceptions

- Capturing a full response when a status code would suffice.
- Storing evidence in a personal cloud service for convenience.
- Forgetting to assign a TLP label to a report.
- Keeping data after the engagement ends.
- Using a found email list for a later project.
- Believing that redaction by formatting removes underlying data.
- Sending a report through a personal email account.
- Assuming that all privacy rules are the same in every country.
- Assigning a TLP label only at the end of the engagement.
- Keeping a full packet capture when a filtered excerpt would answer the question.
- Assuming that deletion from a desktop removes copies from backups.

---

## Summary

Data handling is part of the rules of engagement because evidence can contain personal or regulated data. Collect the minimum, classify every artifact with a FIRST TLP label, store it in an approved location, transfer it through the agreed channel, and destroy it on schedule. Follow GDPR, HIPAA, PCI DSS, and sector rules where they apply. Related rules are in [[Evidence-Management-ROE]] and [[Credential-Handling]]. The discipline is simple to state and hard to sustain, so make the minimum necessary rule part of every capture decision. A smaller artifact is easier to protect, easier to share, and easier to destroy on time.

## Related Notes

- [[Evidence-Management-ROE]]
- [[Credential-Handling]]
- [[Third-Party-Infrastructure]]
- `08-Penetration-Testing/Methodology/Reporting-in-Penetration-Testing.md`
- [[Rules-of-Engagement-Documentation]]

## References

- [Regulation 2016/679 — General Data Protection Regulation](https://eur-lex.europa.eu/eli/reg/2016/679/oj) — European Union. Accessed 2026-11-26.
- [Traffic Light Protocol version 2.0](https://www.first.org/tlp/) — FIRST. August 2022. Accessed 2026-11-26.
- [HIPAA Security Rule](https://www.hhs.gov/hipaa/for-professionals/security/index.html) — U.S. Department of Health and Human Services. Accessed 2026-11-26.
- [PCI DSS Document Library](https://www.pcisecuritystandards.org/document_library/) — PCI Security Standards Council. Accessed 2026-11-26.
- [Technical Guide to Information Security Testing and Assessment, NIST SP 800-115](https://csrc.nist.gov/pubs/sp/800/115/final) — NIST. September 2008. Accessed 2026-11-26.
- [NIST SP 800-53 Revision 5 — Security and Privacy Controls](https://csrc.nist.gov/pubs/sp/800/53/r5/upd1/final) — NIST. Accessed 2026-11-26.
