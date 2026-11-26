---
title: Testing Activity Log Template
aliases:
  - Activity Log Form
  - Test Run Log Template
tags:
  - penetration-testing
  - rules-of-engagement
  - template
  - logging
type: template
category: Reusable Templates
difficulty: beginner
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# Testing Activity Log Template

> [!info]+ Key idea
>
> Use this template to record every test action with a time, a target, a tool, a purpose, and a boundary check. The log proves that work stayed inside the current version of the rules.

> [!warning]+ Authorization boundary
>
> The fictional example uses reserved addresses and invented values. It contains no real private data and describes no real engagement.

---

## How to Use This Template

Create one log per engagement. Write the header at the start of each session and record the document versions. Add a row for every tool run or significant action. Write entries during the session, not afterward. A reconstructed log relies on memory and carries less weight. A short entry written at the moment is better than a detailed entry written from memory. [[Testing-Boundaries]] explains the checks, and [[Testing-Windows-and-Scheduling]] explains the time standard.

The log is itself an artifact. It carries a FIRST TLP label and is stored in the approved location with a retention date. Access is limited to the test team and named client contacts. [[Rules-of-Engagement-Documentation]] covers version control.

---

## Reusable Text

```text
TESTING ACTIVITY LOG

Log identifier: <identifier>
Engagement: <name or identifier>
Classification: <TLP label>
Time standard: UTC with local equivalent

SESSION HEADER
Date: <date>
Tester: <name>
Rules document version: <identifier and version>
Scope annex version: <identifier and version>
Window: <dates, hours, named time zone>
Window verified at: <time>
Contact check: <primary and deputy confirmed at time>

ENTRY FIELDS
  <sequence>
  <UTC time and local time>
  <target address, hostname, URL, or asset>
  <tool or method and version if relevant>
  <exact command or configuration reference>
  <purpose>
  <result summary>
  <scope check: in scope or out of scope>
  <exclusion check: none matched or matched>
  <technique check: allowed or prohibited>
  <rate setting>
  <window check: active or inactive>
  <authority version checked>
  <evidence reference if any>
  <deviation or near miss if any>

STOP OR INCIDENT ENTRY
  <identifier>
  <time condition observed>
  <condition>
  <time tools stopped>
  <process verification>
  <evidence preserved>
  <time contact notified>
  <written summary sent at>
  <resume status>

END OF SESSION
  <time tools stopped>
  <background jobs verified none>
  <artifacts saved>
  <end of day message sent at>
  <tester signature>
```

---

## Field Guidance

### Header

The header ties the session to the current documents. A reviewer can see which rules were in force. A session that crosses a version change needs two headers with times. [[Rules-of-Engagement-Documentation]] covers version control.

### Time

Use UTC as the standard and record the local equivalent. A time without a zone is ambiguous. During a daylight saving change, the UTC value removes confusion. [[Testing-Windows-and-Scheduling]] explains why.

### Target and tool

Name the target by its approved identifier. Record the exact command or a reference to the saved configuration. A tool version is useful when output depends on it. [[Evidence-Management-ROE]] explains reproducibility.

### Purpose and result

State the purpose in one sentence. State the result in one sentence. A purpose such as enumerate services is useful. A purpose such as test is not. The result should be observable, not an interpretation.

### Boundary checks

Record each check separately. A single line saying inside scope is weaker than the four fields in the template. The checks are scope, exclusion, technique, and window. [[Testing-Boundaries]] explains why all four are needed.

### Authority version

Record the document version that was checked. This creates an auditable link between permission and action. [[Authorization-and-Written-Permission]] covers the authority chain.

### Deviation

Record any near miss even when no harm occurred. A tool pointed at an excluded host but blocked by an exclude file is a near miss. A screenshot that captured a personal detail and was deleted is a near miss. [[Incident-Handling-During-Testing]] covers the response to a real incident.

---

## Mermaid: Log Entry Flow

The diagram shows the checks before an action is logged as valid.

```mermaid
flowchart TD
  A["Action planned"] --> B{"Target in scope"}
  B -->|No| C["Record deviation and do not act"]
  B -->|Yes| D{"Exclusion clear"}
  D -->|No| C
  D -->|Yes| E{"Technique allowed"}
  E -->|No| C
  E -->|Yes| F{"Window active"}
  F -->|No| G["Wait or request extension"]
  F -->|Yes| H["Perform action"]
  H --> I["Write log entry with all fields"]
  I --> J{"Unexpected result"}
  J -->|Yes| K["Invoke stop and add incident entry"]
  J -->|No| L["Continue"]
```

A negative answer does not simply end the action. It is recorded as a deviation. That record is what makes the log useful during review.

---

## Fictional Example

The following example is fictional and contains no real private data.

```text
Log identifier: LAB-LOG-2026-001
Engagement: LAB-2026-001
Classification: TLP:AMBER
Time standard: UTC with local equivalent

SESSION HEADER
Date: 2026-11-28
Tester: Fictional lab participant
Rules document version: LAB-ROE-2.1
Scope annex version: LAB-SCOPE-1.2
Window: 2026-11-28, 09:00 to 12:00 Europe/London
Window verified at: 2026-11-28T09:02:00Z
Contact check: primary and deputy confirmed at 09:01

ENTRY 001
Time: 2026-11-28T09:05:00Z / 09:05 Europe/London
Target: 192.168.56.10
Tool: service version scan, slow profile
Command reference: lab-targets.txt, rate 100 packets per second
Purpose: enumerate services on the approved web host
Result: HTTP and SSH observed
Scope check: in scope
Exclusion check: none matched
Technique check: allowed
Rate setting: 100 packets per second
Window check: active
Authority version: LAB-ROE-2.1 and LAB-SCOPE-1.2
Evidence reference: LAB-20261128-scan-web01-001
Deviation: none

ENTRY 002
Time: 2026-11-28T09:20:00Z
Target: 192.168.56.30
Tool: observation only
Purpose: record a discovered host
Result: host responds, not listed in scope
Scope check: out of scope
Action taken: none beyond observation
Deviation: recorded, change request prepared

END OF SESSION
Tools stopped: 11:44 local
Background jobs: none
Artifacts saved: scan output and activity log
End of day message: 11:46 local
```

The example shows a valid action and a discovered out of scope host. The second entry records restraint. [[Sample-Rules-of-Engagement-Document]] shows how the log fits the document set.

---

## Common Errors

- Writing entries only at the end of the engagement.
- Omitting the time zone.
- Recording a command without its target file or configuration.
- Using a single combined field instead of the four boundary checks.
- Forgetting near misses and discovered out of scope assets.
- Leaving the authority version blank.
- Storing the log in a personal device without encryption.

---

## Lab Practice

1. Create a local log file using the reusable text.
2. Fill the header with your lab details and reserved addresses.
3. Run a slow scan against an approved host.
4. Write an entry with every field.
5. Discover a second host that is not in scope and record it without testing it.
6. Simulate a stop and add a stop entry.
7. Verify that no background process remains.
8. Close the session with an end of day entry.
9. Review the log for missing fields.
10. Store it with the correct TLP label and retention date.

### Troubleshooting

- A timestamp is missing. Record the best known time and note the gap. Do not invent a value.
- A tool output is lost. Record the loss and the cause.
- A boundary check was skipped. Mark the entry as incomplete and report it.
- A version changed mid session. Add a second header with the time.

---

## Review and Audit Value

A complete log supports three reviews. The client can compare it with monitoring alerts. The test lead can verify that every action had permission. A future reviewer can reconstruct what happened. An incomplete log supports none of these. The tester writes the log as if it will be audited, because it may be.

### Correlation with monitoring

The security team uses the target list, the time, and the tool settings to identify test traffic. A log entry that lacks a rate setting makes that difficult. [[Communication-and-Escalation]] covers the daily check in that pairs the log with defender observations. [[Incident-Handling-During-Testing]] covers the response when an alert does not match the log.

### Evidence link

An entry that produced an artifact names the evidence identifier. The evidence log then points back to the activity log entry. This two way link is the chain of custody for a finding. [[Evidence-Management-ROE]] covers the artifact record.

### Retention

The log carries a TLP label and a retention date. Privacy rules may require deletion of tester names earlier than the technical entries. A legal hold suspends deletion. [[Data-Handling-and-Privacy]] covers the legal basis.

---

## Summary

An activity log records every action with time, target, tool, purpose, result, and boundary checks. It references the current document versions and records near misses. Write entries during the session. A complete log proves that the work stayed inside the rules. The fictional example shows the form without real data. Related forms are in [[Emergency-Contact-List-Template]] and [[Scope-Change-Request-Template]].

## Related Notes

- [[Testing-Windows-and-Scheduling]]
- [[Testing-Boundaries]]
- [[Rules-of-Engagement-Documentation]]
- [[Emergency-Contact-List-Template]]
- [[Evidence-Management-ROE]]

## References

- [Technical Guide to Information Security Testing and Assessment, NIST SP 800-115](https://csrc.nist.gov/pubs/sp/800/115/final) — NIST. September 2008. Accessed 2026-11-26.
- [Traffic Light Protocol version 2.0](https://www.first.org/tlp/) — FIRST. August 2022. Accessed 2026-11-26.
- [Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/) — OWASP. Version 4.2. Accessed 2026-11-26.
- [NIST SP 800-53 Revision 5 — Security and Privacy Controls](https://csrc.nist.gov/pubs/sp/800/53/r5/upd1/final) — NIST. Accessed 2026-11-26.
- [Incident Response Recommendations, NIST SP 800-61 Revision 2](https://csrc.nist.gov/pubs/sp/800/61/r2/final) — NIST. Accessed 2026-11-26.
