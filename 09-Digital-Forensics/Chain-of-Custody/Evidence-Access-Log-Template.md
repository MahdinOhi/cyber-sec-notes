---
title: Evidence Access Log Template
aliases:
  - Access Log Template
  - Evidence Interaction Log
tags:
  - digital-forensics
  - chain-of-custody
  - template
type: template
status: reviewed
created: 2026-11-27
updated: 2026-11-27
---

# Evidence Access Log Template

> [!info]+ Key idea
>
> Use this log to record every interaction with an item or its digital copy between custody transfers. It shows who read, copied, hashed, or changed something and when. Access logs support [[Evidence-Access-Control]] but are not the same as transfer forms.

## 1. Purpose and when to use it

A transfer form records a change of custodian. An access log records what happened while a custodian held the item. An analyst may read a working copy five times during one issue period. Each read is an access event. Without a log, a reviewer sees only that the item was issued and returned.

Use this template for physical and digital interactions. Physical events include opening a container, photographing an item, and removing a drive. Digital events include reading a file, copying it, exporting derived data, computing a hash, and changing permissions. Record the action at the moment it happens.

The log should be protected from the people it records. Analysts may append entries but should not edit or delete earlier ones. Store the log separately from the evidence and copy it into the case file at the end of each session.

## 2. How to use the template

1. Create one log per case or per item.
2. Number entries sequentially.
3. Record the identifier, actor, action, time, and result.
4. Name the tool or method used.
5. Record whether the action succeeded or failed.
6. For derived output, name the new identifier.
7. Append only. Never remove an entry.
8. Add a correction entry that refers to the original if needed.

Failed actions belong in the log. A denied attempt to open an original image is a meaningful event. Repeated failures may indicate a misconfigured account or an attempt to reach unauthorized material.

## 3. Field guide

| Field | What to write | Common mistake |
|---|---|---|
| Entry number | Next number in sequence | Gaps in numbering |
| Evidence identifier | Item or working copy code | Writing a folder name |
| Actor | Account or role that acted | Shared account with no person |
| Action | Read, copy, hash, export, mount, open, permission change | Vague "used" |
| Time UTC | Event time with timezone | Local time without offset |
| Tool and version | Software used | Omitting the version |
| Result | Success or failure | Assuming success |
| Source | Workstation or session | Leaving blank |
| Derived identifier | New code for output | No link to output |
| Note | Short observation | Writing an interpretation |

## 4. Reusable template text

Copy the header and repeat the entry block for each interaction.

```text
EVIDENCE ACCESS LOG
Case reference: [CASE REFERENCE]
Log owner: [CUSTODIAN ROLE]
Clock source: [SERVER CLOCK / LAB CLOCK / OTHER]

ENTRY [NUMBER]
Evidence identifier: [ITEM OR WORKING COPY ID]
Actor: [ACCOUNT OR ROLE]
Action: [READ / COPY / HASH / EXPORT / MOUNT / OPEN / PERMISSION CHANGE]
Date and time UTC: [YYYY-MM-DDTHH:MM:SSZ]
Tool and version: [TOOL NAME AND VERSION / NOT APPLICABLE]
Result: [SUCCESS / FAILURE]
Source workstation or session: [IDENTIFIER]
Derived output identifier: [NEW ID / NOT APPLICABLE]
Note: [SHORT OBSERVATION / NONE]

Operator acknowledgement: [SIGNATURE OR SYSTEM ID]
```

## 5. Clearly marked fictional example

The example below is entirely fictional. Role labels are used in place of names.

```text
EVIDENCE ACCESS LOG
Case reference: EX2026
Log owner: Storage custodian (fictional role)
Clock source: Repository server clock

ENTRY 1
Evidence identifier: EX2026-EV-0105-WC
Actor: analyst-role (fictional)
Action: HASH
Date and time UTC: 2026-11-28T09:15:00Z
Tool and version: training_hasher v1.0
Result: SUCCESS
Source workstation or session: analysis-station-1 (fictional)
Derived output identifier: Not applicable
Note: Current value matched baseline VERIFY-EX2026-0105
Operator acknowledgement: Analyst 1 (fictional role)

ENTRY 2
Evidence identifier: EX2026-EV-0105-WC
Actor: analyst-role (fictional)
Action: EXPORT
Date and time UTC: 2026-11-28T09:40:00Z
Tool and version: training_browser v2.1
Result: SUCCESS
Source workstation or session: analysis-station-1 (fictional)
Derived output identifier: EX2026-EV-0105-D1
Note: Exported artifact list to case folder
Operator acknowledgement: Analyst 1 (fictional role)

ENTRY 3
Evidence identifier: EX2026-EV-0105-IMG
Actor: analyst-role (fictional)
Action: PERMISSION CHANGE
Date and time UTC: 2026-11-28T10:05:00Z
Tool and version: repository console v3.0
Result: FAILURE
Source workstation or session: analysis-station-1 (fictional)
Derived output identifier: Not applicable
Note: Attempt to write to original image was denied
Operator acknowledgement: Analyst 1 (fictional role)
```

The third entry shows a denied action. It belongs in the log because it demonstrates that the control worked. A matching hash supports integrity of the image; the denied action record shows that access control was enforced.

## 6. Validation checks

Before filing the log, confirm that:

1. Entries are numbered without gaps.
2. Each interaction has a time with timezone.
3. The actor is identifiable. A shared account weakens attribution.
4. The action is specific enough to repeat.
5. Results include failures.
6. Derived output has its own identifier.
7. The log is stored separately from the evidence.
8. Corrections refer to the original entry.

A matching hash supports integrity of the data. It does not prove authenticity or correct collection. It does not prove that every access was logged. The log and the hash answer different questions.

## 7. Common mistakes

| Mistake | Effect | Fix |
|---|---|---|
| Logging only successful actions | Denied attempts disappear | Record failures too |
| Using a shared account | Attribution is impossible | Use individual accounts |
| Writing entries at the end of a session | Details are lost | Write at the moment |
| Storing the log with the evidence | One failure destroys both | Store separately |
| Silently editing an entry | Audit trail breaks | Append a correction |

## 8. Related templates

- [[Chain-of-Custody-Log-Template]] for the custody transfers around these interactions.
- [[Evidence-Transfer-Form-Template]] for the handover that begins the access period.
- [[Evidence-Integrity-Verification-Report-Template]] for hash events recorded here.
- [[Evidence-Access-Control]] for the underlying control model.

## Review in practice

Review an access log by comparing it with three other sources. Compare it with the custody log to see which handover period each action falls in. Compare it with the tool logs to see whether every tool run produced an entry. Compare it with the examination record to see whether the actions match the written steps.

A log that contains only successes is suspect. Many environments deny some attempts. If no failure appears anywhere, check the logging rule before treating the log as complete. Record what the rule actually captures.

Shared accounts weaken attribution. If a log shows an action by a role rather than a person, say so in the report. Supporting sources such as a badge log may attribute the action, but the access log alone cannot do it.

Keep the log append-only and protected. A person who can delete entries can hide an action. Store a copy in the case file at the end of each session. A matching hash supports integrity of the log file. It does not prove that the logging rule captured every event.

## Quick reference

| Event | Record it |
|---|---|
| Read a working copy | Yes |
| Copy or export a file | Yes, with derived identifier |
| Compute a hash | Yes, with tool and value reference |
| Denied access attempt | Yes, with result failure |
| Change a permission | Yes, with old and new state |

The log is append-only. Corrections are new entries that refer to earlier ones. A hash of the log file supports its integrity. It does not prove that the logging rule recorded every event. Check the rule during review.

## Field practice

In a training exercise, perform three actions on a fictional working copy: read it, hash it, and attempt to write to the original image. Record all three in the access log. Confirm that the write attempt appears with result failure. A log with only successful entries is incomplete.

Ask a second person to reconstruct what happened using only the log and the custody form. If they cannot tell which action occurred during which handover, add the reference to the custody log entry. A log that cannot be placed in the sequence is hard to use.

A matching hash supports integrity of the file at the moment of comparison. It does not prove authenticity or correct collection. It does not prove that every access was logged. Check the logging rule during review.

## References

- [NIST SP 800-92: Guide to Computer Security Log Management](https://csrc.nist.gov/pubs/sp/800/92/final) — NIST. September 2006. Accessed 2026-11-27.
- [NIST SP 800-53 Rev. 5: Security and Privacy Controls](https://csrc.nist.gov/pubs/sp/800/53/r5/final) — NIST. September 2020. Accessed 2026-11-27.
- [ISO/IEC 27037:2012: Guidelines for identification, collection, acquisition and preservation of digital evidence](https://www.iso.org/standard/44381.html) — ISO/IEC. 2012. Accessed 2026-11-27.
- [NIST FIPS 180-4: Secure Hash Standard](https://csrc.nist.gov/pubs/fips/180-4/final) — NIST. August 2015. Accessed 2026-11-27.
- [NIST SP 800-101 Rev. 1: Guidelines on Mobile Device Forensics](https://csrc.nist.gov/pubs/sp/800/101/r1/final) — NIST. May 2014. Accessed 2026-11-27.
