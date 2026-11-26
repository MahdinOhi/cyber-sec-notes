---
title: Communication and Escalation
aliases:
  - Engagement Communication Plan
  - Escalation Path
tags:
  - penetration-testing
  - rules-of-engagement
  - communication
  - escalation
type: concept
category: Core Rules of Engagement
difficulty: intermediate
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# Communication and Escalation

> [!info]+ Key idea
>
> A communication plan names who the tester contacts, through which channel, and how an issue moves to someone with authority to decide. Emergency contacts must be reachable throughout every test window and have a named deputy.

> [!warning]+ Authorization boundary
>
> Use agreed channels only. Do not send findings or sensitive data through personal accounts, and do not wait for email to resolve an emergency.

---

## Why Communication Is a Control

A test creates events. A scan triggers alerts. A validation may slow a service. A tester may find a credential or a personal data set. In each case, someone must decide what happens next. The communication plan makes that decision path explicit before the test starts. Without it, a tester may hesitate during an incident, or may tell the wrong person and cause confusion.

Communication also makes the test interpretable. Defenders who know the window and the source addresses can tell an authorized scan from an attack. A tester who works silently may be treated as an attacker. A single confirmation message can prevent a false escalation. A short daily check in keeps the channel open and allows quick clarification. The check in also gives the client a chance to raise a concern before it becomes an incident. This is why professional rules documents treat contacts as a technical requirement, not an administrative detail.

Escalation is the formal movement of an issue to a person with authority. A tester who sees an unexpected effect must know who to call, who can authorize a stop, and who can decide on a scope change. The chain must be short. A long chain delays decisions during an incident. Each step should have a clear owner and a backup. [[Emergency-Stop-Procedures]] and [[Incident-Handling-During-Testing]] build on this plan.

---

## Fundamentals: The Communication Plan

### Required elements

A communication plan contains the following elements.

1. Primary contact for routine updates, with phone and email.
2. Deputy contact if the primary is unavailable.
3. Emergency contact available during every window.
4. Technical contact for the security operations team.
5. Business decision maker who can approve changes.
6. Legal or privacy contact for data issues.
7. The channel to use for each category of message.
8. The expected response time for each category.
9. The check in schedule during testing.
10. The rule for using personal accounts and devices.

### Categories of communication

| Category | Example | Channel | Urgency |
|---|---|---|---|
| Routine update | Start and end of day | Agreed email or chat | Low |
| Technical clarification | Is this host in scope | Agreed channel | Medium |
| Scope change | New asset discovered | Written change request | Medium |
| Sensitive finding | Credential exposure | Approved secure channel | High |
| Emergency | Service degraded or stop invoked | Phone call | Immediate |

The table shows why one channel is not enough. Email is good for routine record keeping but slow in an emergency. A phone call is fast but leaves no written record, so it is followed by a written note. A sensitive finding uses a secure channel because the message itself may reveal a weakness. FIRST Traffic Light Protocol version 2.0 labels apply to every message.

### Who has authority

The plan names the person who can approve a scope change, invoke a stop, and declare a blackout. These roles may be held by different people. The tester records each name. A person who can answer a question may not have authority to change the agreement. The tester asks for the decision maker rather than assuming that any contact can approve a change. [[Authorization-and-Written-Permission]] covers authority in detail.

---

## Core Theory: Escalation as Decision Making

### The escalation ladder

Escalation moves an issue upward until someone with the right authority decides. A typical ladder has three steps.

1. Tester to technical contact. Used for routine questions and observations.
2. Technical contact to test lead or service owner. Used when the answer affects the plan.
3. Test lead to business decision maker. Used when permission, money, or legal risk is involved.

A tester does not skip steps except in an emergency. Skipping can surprise the technical contact and undermine trust. In an emergency, the tester calls the emergency contact directly and follows up with written confirmation.

### Information needed for escalation

A good escalation message contains five facts.

1. What was observed.
2. When it was observed, with a time zone.
3. Which system and which activity were involved.
4. What has been done so far.
5. What decision is needed and by when.

The message avoids speculation. It states facts and asks a specific question. A vague message such as something went wrong, please advise forces the recipient to gather information before deciding. A precise message lets them decide quickly. The five facts are stated in the same order every time so that the recipient knows where to look.

### Response times

The plan states expected response times. A routine update may be answered the same day. A scope question may need a response before the next tool run. An emergency needs an immediate phone answer. If the contact does not respond within the expected time, the tester escalates to the deputy. If nobody responds, testing stops. A test without a reachable contact is not controlled.

---

## Technical Internals: Building the Plan

### Contact record format

The following fictional record shows the fields used for a contact.

```text
Role: Primary technical contact
Name: Named lab coordinator
Phone: recorded in secure contact sheet
Email: recorded in secure contact sheet
Availability: 09:00 to 17:00 local on test days
Escalation to: Deputy contact, then business owner
```

Actual phone numbers and email addresses belong in a secure contact sheet, not in the general rules document. The document carries the role and the reference to the sheet. This limits exposure. [[Data-Handling-and-Privacy]] covers classification.

### Message templates

A routine update is short.

```text
TLP:AMBER
Subject: Lab test update, 2026-11-26
Status: testing active 09:00 to 12:00 local
Scope: two listed lab hosts, no changes
Next step: evidence review at 12:00 local time
```

An emergency message is shorter.

```text
TLP:AMBER
Subject: Emergency stop invoked
Time: 2026-11-26T10:14:00Z
Activity stopped: all tools terminated
Reason: service response time above agreed threshold
Decision needed: confirm when testing may resume
```

These templates show the structure without real data. The label appears before the information, as FIRST TLP version 2.0 requires.

### Logging communication

Every message is logged with a time, a recipient, a subject, and a reference to the artifact or activity. The log is part of the engagement record. A phone call is logged with the time and the name of the person reached. A written follow up confirms what was decided. This creates a timeline that can be reviewed later. [[Testing-Activity-Log-Template]] provides a reusable structure.

---

## Mermaid: Escalation Path

The diagram shows how an issue moves through the chain.

```mermaid
flowchart TD
  A["Issue observed"] --> B{"Routine or emergency"}
  B -->|Routine| C["Message technical contact"]
  B -->|Emergency| D["Call emergency contact"]
  C --> E{"Answered in time"}
  E -->|No| F["Contact deputy"]
  E -->|Yes| G["Record decision"]
  D --> H{"Stop condition met"}
  H -->|Yes| I["Invoke stop and notify"]
  H -->|No| J["Continue with instruction"]
  F --> K{"Deputy answered"}
  K -->|No| L["Escalate to business owner or stop testing"]
  K -->|Yes| G
  G --> M["Log time and decision"]
```

The branch for an unanswered deputy leads to stopping the test. A tester never continues without a reachable contact. The emergency branch invokes the stop before asking questions.

---

## Legal and Regulatory Context

Communication can reveal sensitive information. A message about a finding may contain details that help an attacker. FIRST TLP labels control sharing. The source sets the label, and a recipient must obtain permission to share more widely. A tester who sends a report to the wrong mailing list has breached the boundary.

Data protection law applies when messages contain personal data. A routine update should contain none. A sensitive finding should use aggregate descriptions. Sector rules may require breach reporting if a test exposes regulated data. The legal contact named in the plan decides. [[Data-Handling-and-Privacy]] covers these obligations.

Provider reporting rules are part of communication. AWS asks that issues found in AWS tools or services be reported to its security team within 24 hours of completion. Microsoft asks for reports through its security response center. The contact for provider reports is recorded in the plan. [[Cloud-Provider-Restrictions]] covers provider rules.

### Recording verbal decisions

A verbal decision is valid for stopping or pausing work, but it must be confirmed in writing. The tester sends a short note summarizing what was decided and asks for confirmation. This prevents later disagreement. A scope change still requires a written amendment before work resumes. [[Scope-Change-Request-Template]] provides the form.

---

## Detailed Message Categories

### Start and end of day

A start message confirms that testing is active. It states the date, the window, the source addresses, and the named tester. It gives defenders a baseline. An end message confirms that tools are stopped and no background jobs remain. These two messages bracket the day and reduce ambiguity. They are sent through the routine channel with an amber label.

### Scope questions

A scope question names the asset, the source of the observation, and the proposed activity. It asks a specific question and sets a deadline. It does not include technical detail that would require active testing to obtain. The answer is recorded in the evidence log, and a written change is completed if the answer is yes. [[Scope-Change-Request-Template]] provides the form.

### Progress updates

A progress update states what has been completed, what is in progress, and what is planned next. It is short. It is not a technical report. Sensitive findings are reserved for the secure channel. A tester who sends detailed findings in a routine update risks exposing them to a wider audience than intended.

### Sensitive findings

A message about a credential exposure or a personal data set uses the secure channel named in the plan. It contains the category, the location, the time, and the recommended action. It does not contain the secret or the personal data. FIRST TLP version 2.0 labels apply. The label is placed directly before the information in the message. A recipient who needs to share the message further asks the source first.

### Emergency messages

An emergency message is short and factual. It states the time, the activity stopped, the reason, and the decision needed. It goes by phone first, then by written note. The tester does not wait for a reply before stopping. The written note creates a record of what happened. [[Emergency-Stop-Procedures]] covers the stop mechanism.

### Provider notifications

A provider notification goes to the recorded provider contact. It includes the engagement identifier, the account, the window, and the observed issue. AWS asks for issues in AWS tools or services to be reported within 24 hours of completion. The tester records the time of notification and the name of the provider contact. [[Cloud-Provider-Restrictions]] covers the provider side.

---

## Building the Contact Sheet

The contact sheet is separate from the general rules document because it contains phone numbers and email addresses. It is stored in an approved encrypted location and classified under the data rules. The general document names the roles and points to the sheet. This limits exposure when the rules document is shared widely.

Each entry contains the role, the name, the phone number, the email address, the availability window, the escalation target, and a backup method. The backup method matters when the primary channel fails. A tester may need to reach a contact through a different organization or a published office number. The sheet records the fallback.

### Verification before the window

Contacts are verified before each window. A quick message to the primary and deputy confirms availability. A tester who waits until an emergency to discover that a contact has left the organization has lost the safety net. Staff changes are common. The sheet carries a review date, and the tester checks it at kickoff and each day. A contact who changes role is marked unavailable until a replacement is confirmed. The tester never assumes that an old phone number still reaches the right person.

In a long engagement, a contact may go on leave. The deputy then becomes primary. The tester records the change with a time and a name. The change is confirmed through the agreed channel. A verbal handover is followed by a written note.

### What to do when nobody answers

The rule is simple. If no contact is reachable within the agreed response time, testing stops. The tester records the attempts with times and channels. The record shows that the stop was a decision, not an oversight. Tools are stopped and evidence is preserved. Work resumes only after a contact confirms. This rule is not an inconvenience. It is the control that prevents an uncontrolled test. [[Emergency-Stop-Procedures]] describes the full stop process.

---

## Operational Checklist

1. Verify the contact sheet before each window.
2. Confirm the primary and deputy are available.
3. Send the start of day message.
4. Use the routine channel for routine updates.
5. Use the secure channel for sensitive findings.
6. Call the emergency contact for immediate issues.
7. State four facts in every escalation.
8. Record every message with time and recipient.
9. Confirm verbal decisions in writing.
10. Send the end of day message.
11. Stop testing if no contact is reachable.

This checklist belongs in the engagement runbook. It is short enough to use under pressure and complete enough to protect the test.

---

## Review and Improvement

After the engagement, review the message log against the plan. Were all contacts reachable? Did any escalation take too long? Was any message sent through the wrong channel? Did every verbal decision get written confirmation? The answers feed the next plan. A common improvement is to add a third contact when the first two are frequently unavailable. Another is to shorten the expected response time for scope questions.

The review also asks whether defenders responded to the test. The tester records which alerts fired and how quickly the security team reacted. A gap is a useful finding. The tester reports it without exploiting it. Detection and remediation remain part of the exercise.

### Lessons for the lab

A lab drill with assigned roles teaches the flow. Practice the start message, the scope question, the escalation to a deputy, and the emergency call. Then review the log. A missing timestamp or an unlabeled message is a defect. Fix the template rather than relying on memory next time.

---

## Worked Scenarios

### Scenario one: the unanswered contact

A tester needs a scope answer at 10:00 and the primary contact does not reply. At 10:15 the tester contacts the deputy. The deputy confirms that the host is excluded. The tester records the time and the answer. Testing of that host never begins.

### Scenario two: the emergency call

A validation slows an application. The tester invokes the stop, calls the emergency contact, and sends a written note within minutes. The contact confirms a pause. The tester records the timeline. No further activity occurs until written instruction arrives.

### Scenario three: the wrong channel

A tester is about to email a screenshot containing a token through a general mailing list. A reviewer catches it. The tester removes the token, changes the label to amber plus strict, and sends it through the approved secure channel. The near miss is recorded.

### Scenario four: the provider report

A tester observes a possible issue in a provider managed service. The tester stops that line of testing, notifies the client contact, and sends a report to the provider using the recorded contact. The finding is reported without further probing.

---

## Five Depth Levels Applied to Communication

1. Fundamentals. A plan names contacts, channels, and escalation steps.
2. Core theory. Communication makes activity interpretable and gives decisions a clear path.
3. Technical internals. Contact sheets, labels, message templates, and logs make the plan operational.
4. Practical implementation. Send routine updates, escalate on time, log every message, and stop when no contact is reachable.
5. Advanced practice. Programs use dedicated coordination channels, automated check ins, and pre approved message libraries.

---

## Practical Implementation in an Authorized Lab

### Exercise: run a communication drill

1. Assign three roles in the lab: tester, technical contact, and emergency contact.
2. Write a contact sheet with roles but no real personal data.
3. Define routine, scope, and emergency messages.
4. Have the tester send a routine update at the start of the session.
5. Introduce a simulated issue that requires a scope answer.
6. The tester escalates to the deputy if the primary does not reply within five minutes.
7. Introduce a simulated emergency and have the tester call the emergency contact.
8. Send the written follow up.
9. Review the message log for completeness and correct labels.
10. Discuss what would fail if the contacts were real.

### Troubleshooting

- A contact does not answer. Move to the deputy on schedule.
- A message contains sensitive data. Stop sending, redact, and use the secure channel.
- A label is missing. Add it before sending.
- A verbal decision is ambiguous. Ask for written confirmation before acting.
- A scope change is requested verbally. Complete a written change request first.

---

## Advanced Practice: Coordination Centers

Large engagements use a coordination center. A single channel receives updates from all testers. A test lead filters questions and routes decisions. A scribe records the timeline. The security operations team has a liaison who interprets alerts. This structure prevents conflicting instructions and gives the client one place to ask questions. The scribe records the decision that followed each message, not just the message itself. A reviewer can then reconstruct the timeline without relying on memory.

Automated check ins can support the center. A tester sends a short status at a scheduled time. If no status arrives, the system alerts the test lead. This is a simple way to detect a tester who is unable to communicate. [[Emergency-Stop-Procedures]] covers the response when a tester becomes unreachable.

### Working with defenders

The client may choose to brief defenders fully or leave them unaware. Both are valid. If defenders are briefed, the plan names their liaison and the window. If they are not briefed, the emergency contact must be able to end the exercise quickly. The tester never disables monitoring. Detection and remediation remain part of the exercise. Silence is not a sign of a good test. [[Incident-Handling-During-Testing]] covers the response path.

---

## Review and Improvement

After the engagement, review the message log. Were all updates sent on time? Did any escalation arrive late? Was any message mislabeled? Were all decisions confirmed in writing? The answers feed the next plan. A common improvement is to shorten the escalation chain. Another is to place phone numbers in a format that works offline.

### Lessons for the lab

A lab drill with three roles teaches the mechanics without real risk. Practice the emergency call until the tester can state the four facts of escalation without prompting. Then review the written follow up. A message that lacks a time or a decision is incomplete. The drill also shows whether the contact sheet is easy to read under pressure.

---

## Authority and Decision Boundaries

A contact can answer a question without having authority to change the agreement. The plan distinguishes three roles. The technical contact answers factual questions. The test lead or service owner decides how the work proceeds. The business decision maker approves changes to permission, time, or budget. A tester who asks the technical contact for a scope change may receive an enthusiastic answer that has no authority. The tester then acts on it and crosses a boundary.

The safe rule is to check the role before asking. The contact sheet names the authority for each decision. If the role is unclear, the tester asks for clarification before acting. A short delay is better than an unauthorized expansion. [[Authorization-and-Written-Permission]] explains why authority must be explicit.

### Verbal instructions in an emergency

A stop instruction from a named contact is acted on immediately. An extension is different. It is not an emergency and must be written. This asymmetry means a tester can stop safely without paperwork but cannot continue without it. Record the name, the time, and the instruction. Follow up with a written note so that the timeline is complete.

---

## Working Across Time Zones

A global engagement spans zones. A contact available at 09:00 in one region may be asleep at 09:00 in another. The plan states availability in a named time zone and gives the UTC equivalent. The tester converts before each check in. The activity log uses UTC with the local equivalent. This prevents the common mistake of calling a contact outside their stated hours.

### Language and clarity

Use short direct sentences in every message. Avoid jargon that the recipient may not know. Define an abbreviation the first time it appears. A message that says a service is slow is less useful than one that says response time exceeded the agreed threshold of three seconds. Specific language lets the recipient decide quickly. FIRST TLP version 2.0 labels remain in their original form even in translated content.

---

## Defensive Relevance and Detection

Good communication makes detection measurable. The security team knows the source addresses and the window, so it can classify alerts. The tester records which alerts fired and how quickly defenders responded. A gap is recorded as an observation, never as a target for further testing. This turns the engagement into a test of the response process. The tester must not hide activity from monitoring. [[Incident-Handling-During-Testing]] explains what to do when an alert escalates.

---

## Common Mistakes and Misconceptions

- Listing only one contact with no deputy.
- Using personal email or chat for findings.
- Sending a sensitive message without a TLP label.
- Waiting for email during an emergency.
- Treating a verbal scope change as approved.
- Omitting the time zone from a message.
- Continuing to test when no contact is reachable.
- Escalating every routine question to the business owner.
- Assuming that a deputy has authority to change scope without confirming it.
- Sending routine updates from an unapproved personal account.

---

## Summary

A communication plan names contacts, channels, labels, response times, and escalation steps. Routine updates keep the test interpretable. Emergency messages invoke the stop path. Every message is logged, and verbal decisions are confirmed in writing. A tester stops when no contact is reachable. Related procedures are in [[Emergency-Contact-List-Template]] and [[Emergency-Stop-Procedures]]. Communication is the thread that holds the whole engagement together, so treat every message as part of the record. A test that cannot be stopped is not a controlled test. Record every decision with a time and a name so that a reviewer can follow it. An unlogged decision is a gap in the engagement record that a reviewer must reconstruct by memory.

## Related Notes

- [[Emergency-Stop-Procedures]]
- [[Incident-Handling-During-Testing]]
- [[Emergency-Contact-List-Template]]
- [[Scope-Change-Request-Template]]
- [[Rules-of-Engagement-Documentation]]

## References

- [Traffic Light Protocol version 2.0](https://www.first.org/tlp/) — FIRST. August 2022. Accessed 2026-11-26.
- [Technical Guide to Information Security Testing and Assessment, NIST SP 800-115](https://csrc.nist.gov/pubs/sp/800/115/final) — NIST. September 2008. Accessed 2026-11-26.
- [AWS Customer Support Policy for Penetration Testing](https://aws.amazon.com/security/penetration-testing/) — Amazon Web Services. Accessed 2026-11-26.
- [Microsoft Security Testing Rules of Engagement](https://www.microsoft.com/en-us/msrc/pentest-rules-of-engagement) — Microsoft. Accessed 2026-11-26.
- [Incident Response Recommendations, NIST SP 800-61 Revision 2](https://csrc.nist.gov/pubs/sp/800/61/r2/final) — NIST. Accessed 2026-11-26.
