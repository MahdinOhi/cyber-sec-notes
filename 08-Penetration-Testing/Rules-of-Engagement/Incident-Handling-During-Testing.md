---
title: Incident Handling During Testing
aliases:
  - Incidents During Assessments
  - Test Incident Response
tags:
  - penetration-testing
  - rules-of-engagement
  - incident-response
  - emergency
type: concept
category: Core Rules of Engagement
difficulty: advanced
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# Incident Handling During Testing

> [!info]+ Key idea
>
> An incident during a test is handled like any other incident, with the added rule that testing stops. The tester preserves evidence, reports facts through the agreed channel, and lets the client decide the response. Testing never continues into an active incident.

> [!warning]+ Authorization boundary
>
> Do not investigate a real intrusion on your own during a test. Your role ends at the observation and the handover. Record what you saw, stop your activity, and hand the evidence to the client's incident team.

---

## Why Incidents Happen During Tests

A penetration test is an intrusive activity performed on a living environment. Even careful work can produce unexpected effects. A scan can trigger a protective control that changes the service. A validation can expose data the tester was not supposed to see. A tool can reach an unlisted host. A client's security team may detect the test and escalate it as an attack. In some cases, a real attacker may be active in the environment at the same time. These are incidents.

An incident is an event that threatens the confidentiality, integrity, or availability of a system, or that breaches the rules of engagement. It is not the same as a finding. A finding is a weakness the tester is expected to discover. An incident is an unwanted event that needs a response. The distinction matters because the response to an incident is stop, report, and hand over, not continue testing.

The rules document states how to handle incidents. It names the contacts, the stop authority, the evidence rules, and the reporting path. This note explains the process in detail. [[Emergency-Stop-Procedures]] covers the stop mechanism, and [[Communication-and-Escalation]] covers the contact chain.

---

## Fundamentals: Categories of Incidents

### Test caused incidents

A test caused incident results from the assessment itself. Examples include a service that becomes unavailable, a database that changes during validation, a tool that contacts a third party, a credential that is exposed beyond the allowed limits, and a test that runs outside the window. The tester owns the immediate response: stop, preserve, report. The client owns recovery decisions.

### Client caused incidents

A client caused incident results from the client's environment or actions. A deployment may change the target mid test. A monitoring rule may block the tester. A staff member may report the activity to law enforcement. The tester stops and asks the contact for direction. The tester does not argue with a defender or try to prove authorization at the keyboard.

### External incidents

An external incident involves a real attacker. A tester may see signs of someone else's activity, such as an unfamiliar process, an unexpected outbound connection, or a defaced page. The tester records the observation and stops that line of work. The client's incident response team investigates. The tester does not chase the attacker. [[Third-Party-Infrastructure]] covers cases where the activity touches another organization.

### Incidents versus near misses

A near miss is an event that could have become an incident but did not. A tool pointed at an excluded host but was blocked. A screenshot captured a personal detail but was deleted before sharing. Near misses are recorded and reviewed because they reveal weak controls. They do not require the same formal response, but they must not be hidden.

---

## Core Theory: The Incident Response Cycle

### Preparation

Preparation happens before the test. The tester knows the stop procedure, has the contact sheet, and understands which artifacts to preserve. A runbook lists the shutdown commands for each tool. A rehearsal covers the first five minutes of an incident. A tester who has never practiced a stop will hesitate. [[Emergency-Stop-Procedures]] covers the drills.

### Detection and reporting

Detection may come from the tester, the client's security team, or a provider. The tester reports through the agreed channel with four facts: what was observed, when, which system and activity were involved, and what has been done. Speculation is excluded. A report that separates facts from interpretation lets the recipient decide quickly. FIRST TLP version 2.0 labels apply. A sensitive incident message is usually amber or amber plus strict.

### Containment

Containment means stopping the cause. For a test caused incident, containment is the stop procedure. For an external incident, containment belongs to the client's response team. The tester supports containment by stopping all activity and preserving evidence. The tester does not delete logs, remove files, or change configuration as part of containment unless the client explicitly instructs it. Doing so destroys evidence.

### Evidence preservation

Evidence from an incident must be preserved before tools are closed, because shutdown can overwrite data. The tester saves logs, tool configurations, target lists, and screenshots of the current state. Each artifact is labeled and recorded in the evidence log. [[Evidence-Management-ROE]] covers the handling. A chain of custody is important because an incident may be reviewed later by legal or regulators.

### Recovery and lessons

Recovery restores the system to a known state. A snapshot is restored, a service is restarted, or a credential is rotated. The client owns recovery decisions. The tester confirms that no tool remains active. After recovery, the team reviews the timeline and updates the rules. A lesson might be a lower rate limit, a clearer exclusion, or a new stop condition.

---

## Technical Internals: The First Ten Minutes

### Minute by minute

The first minutes of an incident set the outcome. The tester follows a fixed sequence.

1. Stop all tools and scheduled jobs.
2. Verify that no process remains active.
3. Screenshot or save the current state where practical.
4. Preserve logs and tool configurations.
5. Record the time, the condition, and the observer.
6. Call the emergency contact.
7. Send a written summary with the four facts.
8. Wait for instruction.
9. Do not investigate beyond the observation already made.
10. Update the activity log.

The order is designed to prevent further harm and preserve facts. Investigation comes later, and usually by the client's team. A tester who starts analyzing an incident risks making it worse.

### What not to do

A tester must not delete logs, disable monitoring, remove files, patch a system, or confront a suspected attacker. These actions belong to the incident response team. They can destroy evidence or change the environment. They may also exceed the tester's authority. [[Allowed-and-Prohibited-Activities]] prohibits log destruction and evasion.

### Illustrative incident record

```text
TLP:AMBER
Incident ID: LAB-INC-20261126-001
Time observed: 2026-11-26T10:14:00Z
Condition: application returned errors after a validation request
System: 192.168.56.10 local lab application
Activity: controlled validation of known weakness
Action taken: all tools stopped, process list verified
Notification: emergency contact called 10:15, written note 10:17
Preserved: tool config, activity log, error screenshot
Resume status: not authorized
```

The record contains facts only. A common error is writing a probable cause before evidence supports it. State what was observed and let the client draw conclusions.

---

## Mermaid: Incident Handling Flow

The diagram shows the path from detection to lessons learned.

```mermaid
flowchart TD
  A["Unexpected event observed"] --> B["Stop all testing activity"]
  B --> C["Verify tools are stopped"]
  C --> D["Preserve logs and configurations"]
  D --> E["Record time, condition, observer"]
  E --> F["Notify emergency contact"]
  F --> G["Send written four fact summary"]
  G --> H{"Client instruction received"}
  H -->|No| I["Testing remains stopped"]
  H -->|Yes| J{"Incident caused by test"}
  J -->|Yes| K["Client decides recovery"]
  J -->|No| L["Hand over to client incident team"]
  K --> M["Review timeline and update rules"]
  L --> M
  M --> N["Resume only with written approval"]
```

The flow ends with a rules update. An incident that produces no learning will repeat. The tester feeds the lesson back into the next engagement plan.

---

## Legal and Regulatory Context

An incident may trigger legal duties. Data exposure may require notification under privacy law. A breach of payment or health data may require sector reporting. A provider abuse report may require a formal response. The client's legal and privacy contacts decide what must be reported and when. The tester supplies facts and timing. [[Data-Handling-and-Privacy]] covers the data rules.

Computer misuse law applies to continued activity. Once an incident occurs, permission may be withdrawn. A tester who continues after a stop instruction risks unauthorized access. [[Authorization-and-Written-Permission]] covers revocation. The safest assumption is that testing is suspended until written confirmation arrives.

### Working with providers

A provider may detect the test and send an abuse report. The tester stops and notifies the client. The client responds using approved language prepared before the engagement. AWS describes a process where abuse reports are forwarded to the customer, who provides approved language and a point of contact. Microsoft requires reports of vulnerabilities through its response center and prohibits further action beyond an initial proof of concept. [[Cloud-Provider-Restrictions]] covers provider rules.

### Evidence and legal holds

An incident may lead to a legal hold. A hold suspends the normal destruction schedule. The tester follows the client's instruction and records it in the evidence log. [[Evidence-Management-ROE]] covers holds. A tester who destroys evidence on schedule during a hold creates a serious problem.

---

## Detailed Incident Categories

### Availability incidents

An availability incident occurs when a system slows or stops. The trigger may be a threshold in the rules or an obvious outage. The tester stops immediately. The client decides whether the cause was the test. A tester should not assume that the test was harmless. A service may have been fragile before the test began. The record states what was observed, not who caused it.

### Integrity incidents

An integrity incident occurs when data changes. A validation may write a value. A crawler may submit a form. A test file may overwrite a real file. The tester stops and records what changed. The client restores from a known state. A snapshot taken before the test makes recovery possible. [[Allowed-and-Prohibited-Activities]] limits the techniques that can cause these changes.

### Confidentiality incidents

A confidentiality incident occurs when data is exposed beyond the allowed limits. A log may contain personal data. A response may reveal a secret. A captured screenshot may show another tenant's information. The tester stops the collection, deletes excess data where permitted, and reports the event. The client's privacy contact decides on notification. [[Data-Handling-and-Privacy]] covers the rules.

### Boundary incidents

A boundary incident occurs when activity touches a system outside the scope, outside the window, or above the rate limit. The tester stops and preserves the tool configuration. The event is reported even when no harm is visible. A boundary incident is often a near miss, but it must be recorded because it shows where controls failed.

### Provider incidents

A provider incident occurs when a provider sends an abuse report or suspends an account. The tester stops and notifies the client. The client responds using prepared language. The tester supplies the engagement details. The provider's decision controls whether testing resumes. [[Cloud-Provider-Restrictions]] covers provider policies.

### External threat incidents

An external threat incident occurs when a tester sees evidence of a real attacker. Signs include unfamiliar processes, unexpected accounts, strange outbound traffic, or changed files. The tester records the observation and stops that activity. The client's incident team investigates. The tester does not attempt to remove the attacker or analyze the intrusion beyond the original observation. [[Technical-Access-vs-Authorization]] explains why ability does not grant permission to investigate.

---

## The Four Fact Report in Detail

The four fact report is the core communication artifact. Each fact has a specific form.

### What was observed

State the observation in one sentence. Use concrete terms. A service returned timeout errors for two minutes is useful. Something broke is not. Avoid a probable cause. A cause is an interpretation and belongs in a later analysis.

### When it was observed

State the time with a time zone. Use UTC in the log and add the local equivalent if needed. A time without a zone is ambiguous. If the observation spans a period, state the start and end. [[Testing-Windows-and-Scheduling]] explains why precision matters.

### Which system and activity

Name the system by its approved identifier. Name the tool or technique. Record the account used if an account was involved. A reader can then correlate the event with the activity log and their own monitoring.

### What has been done

State the immediate actions. All tools stopped is clear. Process list verified is stronger. Notification sent at a named time completes the picture. Do not include planned actions as if they were done.

### What decision is needed

This is the fifth element in practice. Ask a specific question. May testing resume is better than please advise. State a deadline when the answer is needed. A precise ask gets a precise answer.

---

## Evidence Preservation in Detail

### What to preserve

Preserve the activity log, the tool configuration, the target and exclude files, the output file, and a screenshot of the current state. Preserve any monitoring alert that the client shared. Preserve the communication record with times. These artifacts let a reviewer reconstruct the event.

### How to preserve

Save files to the approved location before closing an application. Record a hash where the artifact will be questioned. Apply a FIRST TLP label. Record the capture time and source in the evidence log. A rushed copy without a record is weaker than a small set of well documented artifacts. [[Evidence-Management-ROE]] covers the full process.

### What not to preserve

Do not capture more personal data than the incident needs. Do not copy a secret into an incident artifact. A credential exposure is described by location and category. The value is not repeated. [[Credential-Handling]] covers this rule.

---

## Operational Checklist

1. Recognize that an incident has occurred.
2. Stop all tools and scheduled jobs.
3. Verify no process remains.
4. Save current state and configurations.
5. Record time, condition, and observer.
6. Call the emergency contact.
7. Send the four fact written summary.
8. Do not investigate beyond the observation.
9. Await written instruction.
10. Support the client's response with facts.
11. Review the timeline and update the rules.

In a lab, use the same checklist. The only difference is that the owner and tester may be the same person. Writing the steps still exposes gaps in the plan.

---

## Review and Improvement

At the end, review the incident timeline. A short gap between observation and stop shows a clear trigger. A long gap shows an unclear condition. A short gap between stop and notification shows a working contact plan. A missing artifact shows a gap in preservation. Each gap produces a specific improvement.

A common improvement is to add the incident categories to the rules document so that the tester recognizes them faster. Another is to pre write the four fact template with blank fields. A third is to rehearse the first ten minutes until they are automatic. These are small changes with large safety value.

### Lessons for the lab

A lab drill should produce a complete incident record and one rule improvement. The tester practices stopping, preserving, and reporting. The owner practices responding with a clear decision. After the drill, both review the timeline. This is the closest a lab can come to a real incident without real risk.

---

## Worked Scenarios

### Scenario one: the service outage

A validation causes an application to stop responding. The tester stops all tools, verifies termination, and calls the emergency contact. A written note follows. The client restarts the service from a snapshot. The tester does not attempt to fix the application. The rules are updated with a lower rate limit.

### Scenario two: the real attacker

A tester sees a shell session that does not belong to the test. The tester stops, records the observation with a timestamp, and notifies the security contact. The test ends for the day. The client's response team investigates. The tester supplies the activity log for correlation.

### Scenario three: the abuse report

A provider reports suspicious traffic from the test source. The tester stops and notifies the client. The client sends the prepared response with the engagement details. Work resumes only after the provider confirms. The incident is recorded with the provider's reference.

### Scenario four: the data exposure

A tool captures a log that contains personal data beyond the allowed set. The tester stops collection, deletes the excess, and reports the event. The client's privacy contact decides whether notification is required. The rules are updated with a tighter filter.

---

## Five Depth Levels Applied to Incidents

1. Fundamentals. An incident needs a stop and a report, not continued testing.
2. Core theory. The response cycle covers preparation, reporting, containment, evidence, and lessons.
3. Technical internals. The first ten minutes follow a fixed sequence with four fact reporting.
4. Practical implementation. Practice the stop, preserve evidence, use agreed channels, and wait for instruction.
5. Advanced practice. Programs use rehearsals, incident commanders, automated evidence capture, and formal post-incident reviews.

---

## Practical Implementation in an Authorized Lab

### Exercise: run an incident drill

1. Build an isolated lab with an application on `192.168.56.10`.
2. Assign a lab owner as the emergency contact.
3. Start a slow validation activity.
4. The supervisor announces a simulated incident, such as the application returning errors.
5. The tester stops all tools and verifies termination.
6. Screenshot the application state and preserve the tool configuration.
7. Call the lab owner and send a four fact written summary.
8. Wait for written instruction before resuming.
9. Review the timeline and write one rule improvement.
10. Record the drill in the activity log.

### Illustrative command

The following command is illustrative and NOT_TESTED. It captures the process list for the incident record.

```bash
ps -ef | grep -E 'nmap|curl|python' | grep -v grep
```

The `ps` command lists running processes. The `-ef` flags show a full format for all processes. The pipeline filters for tool names and removes the grep process itself. Expected output is empty when no tool is running. Any listed process is still active and must be stopped. Common errors include different process names on other systems. Defensively, this check proves that activity ended.

### Troubleshooting

- A process will not terminate. Record the failure and escalate.
- Evidence was overwritten. Record the loss and preserve what remains.
- A contact does not answer. Move to the deputy and record attempts.
- The incident appears unrelated to the test. Report it and let the client decide.
- A rule change is needed. Use a written amendment before resuming.

---

## Advanced Practice: Incident Command

Large engagements use an incident commander. This person owns decisions during an incident. Testers report to the commander and stop on their instruction. A scribe records the timeline. A liaison speaks to the client and providers. This structure prevents multiple people from giving conflicting orders. The rules document names the commander and the backup.

Rehearsals make the structure work. A tabletop exercise walks through a scenario without generating traffic. The team practices the four fact report and the handover. A full rehearsal may stop a lab test and run the sequence. The result is measured in minutes. Repeated rehearsals reduce hesitation.

### Measuring detection

A client may want to know whether its team detected the test. The tester records which alerts fired and how quickly defenders responded. If defenders treated the test as an incident and escalated, that is a valid observation. The tester reports it without criticism. Detection and remediation remain part of the exercise. [[Communication-and-Escalation]] covers the coordination that makes it safe.

---

## Review and Improvement

After the incident, review the timeline. Was the stop fast? Was evidence preserved? Was the report complete? Did any tester continue working after the stop? The answers feed the next plan. A common improvement is a pre written four fact template. Another is a shorter escalation chain. A third is a clearer list of stop conditions.

### Lessons for the lab

A lab drill should end with all tools stopped, the evidence record complete, and one rule improvement written. The tester practices until the first ten minutes are automatic. This is the most realistic safety exercise in the module because it combines technical action, communication, and judgment.

---

## Distinguishing a Finding From an Incident

A finding is an expected output of the test. An incident is an unwanted event. A verbose error message is a finding. A service that stops responding during the test is an incident. A weak password policy is a finding. A password exposed beyond the allowed collection limits is an incident. The tester treats them differently.

The difference is in the response. A finding is documented and reported at the end. An incident triggers a stop and immediate notification. A tester who treats an incident as a finding delays the response. A tester who treats every finding as an incident wastes the client's time. The rules document helps by listing incident conditions explicitly. When in doubt, the tester treats the event as an incident. An extra stop is cheap. A missed incident is not.

### Near misses as learning opportunities

A near miss is an event that could have become an incident. A tool was about to scan an excluded host but the exclude file worked. A screenshot included a personal detail but the tester caught it before saving. Near misses are recorded in the activity log and reviewed. They show which controls worked and which depended on luck. A near miss caused by a tool default is fixed by changing the tool configuration. A near miss caused by haste is fixed by slowing the pre run check.

---

## Documentation Requirements

An incident produces a record. The record contains the identifier, the time, the observer, the condition, the systems involved, the actions taken, the notifications with times, the preserved artifacts, the client decisions, and the lessons. The record uses a FIRST TLP label. It is stored in the approved location with a retention date. [[Rules-of-Engagement-Documentation]] covers the final record set.

A report about the incident is separate from the penetration test report. The incident record supports the client's own incident process. The tester does not publish it without permission. A summary may appear in the final report if the client agrees. The record remains factual and avoids assigning blame.

### Handover to the client team

The tester hands over the evidence with a list and a short explanation. The client's incident team acknowledges receipt. The tester records the time and the name of the recipient. From that point, the client team owns the investigation. The tester remains available for clarification but does not act independently. [[Evidence-Management-ROE]] covers the handover format.

---

## Defensive Relevance and Detection

Incident handling is the point where testing meets real operations. The client's security team may detect the test and respond. The tester supports that response by stopping and providing facts. A tester who hides activity or deletes logs destroys the measurement. Detection and remediation belong in the exercise. [[Emergency-Stop-Procedures]] covers the stop call that starts the process.

---

## Common Mistakes and Misconceptions

- Investigating a real incident instead of handing it over.
- Deleting logs to clean up after a mistake.
- Continuing to test while waiting for an instruction.
- Reporting a probable cause as a fact.
- Forgetting to preserve tool configurations.
- Using an unapproved channel for the incident report.
- Treating a near miss as too small to record.
- Resuming without written approval.
- Treating every incident as a finding to include in the final report later.
- Preserving an incident artifact without a label or a capture time.

---

## Summary

An incident during a test is handled like any other incident. Stop all activity, verify termination, preserve evidence, record four facts, notify the contact, and wait for instruction. Do not investigate a real intrusion or delete logs. The client owns recovery and legal decisions. Review the timeline and improve the rules afterward. Related procedures are in [[Emergency-Stop-Procedures]] and [[Evidence-Management-ROE]].

## Related Notes

- [[Emergency-Stop-Procedures]]
- [[Communication-and-Escalation]]
- [[Evidence-Management-ROE]]
- [[Data-Handling-and-Privacy]]
- [[Rules-of-Engagement-Documentation]]

## References

- [Incident Response Recommendations, NIST SP 800-61 Revision 2](https://csrc.nist.gov/pubs/sp/800/61/r2/final) — NIST. Accessed 2026-11-26.
- [Technical Guide to Information Security Testing and Assessment, NIST SP 800-115](https://csrc.nist.gov/pubs/sp/800/115/final) — NIST. September 2008. Accessed 2026-11-26.
- [Cybersecurity Framework 2.0](https://www.nist.gov/cyberframework) — NIST. February 2024. Accessed 2026-11-26.
- [Traffic Light Protocol version 2.0](https://www.first.org/tlp/) — FIRST. August 2022. Accessed 2026-11-26.
- [AWS Customer Support Policy for Penetration Testing](https://aws.amazon.com/security/penetration-testing/) — Amazon Web Services. Accessed 2026-11-26.
