---
title: Emergency Stop Procedures
aliases:
  - Stop Work Procedure
  - Engagement Stop Call
tags:
  - penetration-testing
  - rules-of-engagement
  - emergency
  - safety
type: concept
category: Core Rules of Engagement
difficulty: intermediate
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# Emergency Stop Procedures

> [!info]+ Key idea
>
> An emergency stop halts all testing immediately when a defined condition occurs. The document states who can call it, how to signal it, what to stop, and how work may resume. The signal must work even when normal channels fail. A stop is always safe to call and never needs permission.

> [!warning]+ Authorization boundary
>
> Stop first and ask all questions later. Continuing after a stop instruction turns an authorized test into unauthorized activity.

---

## Why a Stop Procedure Is Required

Every test can go wrong. A scan can degrade a service. A validation can change data. A tester can discover evidence of a real attack. A person can be harmed during a physical test. A provider can send an abuse report. In each case, the safest action is to halt work immediately and assess. A stop procedure makes that action possible without debate or delay.

A stop is different from a pause. A pause is a planned break. A stop is an emergency response to a condition that may already be causing harm. The document defines the condition so that the tester does not have to judge in the moment. Examples include a service becoming unavailable, a request from a named contact, discovery of personal data beyond the allowed set, a physical challenge, or a provider notification.

The procedure also defines who may call a stop. In most engagements, any named contact can call it, and any tester can invoke it when a listed condition occurs. A tester never needs permission to stop. The reverse is true for resuming. Work resumes only after written confirmation from a person with authority. This asymmetry is the core safety principle.

---

## Fundamentals: Key Terms

### Stop, pause, and abort

A stop halts all testing immediately. A pause suspends work temporarily with a known resume time. An abort ends the engagement permanently. The rules document uses these terms precisely. A tester who hears stop does not treat it as a pause. A tester who hears pause does not resume without the agreed time or confirmation.

### Stop conditions

A stop condition is a defined event that triggers a stop. Common conditions are listed below.

- A system becomes unavailable or response time exceeds an agreed threshold.
- A named contact requests a stop by any channel.
- A tool sends traffic to an out of scope asset.
- Personal or regulated data is collected beyond the allowed limits.
- A credential is exposed or used outside the approved set.
- A physical tester is challenged or an alarm sounds.
- A provider sends an abuse report.
- Evidence suggests a real attacker is active in the environment.
- A tester becomes unreachable during a physical test.
- Any action appears likely to cause safety harm.

The list is written into the document so that a tester does not hesitate. [[Emergency-Contact-List-Template]] records who receives the stop message.

### Who can call a stop

The document names the roles. The client contact, the test lead, the security operations lead, and each tester can usually call a stop. A broader list is safer. A person who sees a problem should be able to stop the work without finding the right authority. [[Communication-and-Escalation]] covers the escalation path that follows.

---

## Core Theory: Stop as a Safety Control

### The cost of delay

An incident grows with time. A service that is slow may become unavailable. A small data exposure may become a large one. A confused employee may escalate to law enforcement. A stop called early limits all of these. A stop called late may be too late. The procedure therefore favors immediate action over analysis. The tester stops first, then investigates.

### No permission needed to stop

People hesitate to stop because they fear being wrong. The procedure removes that hesitation by stating that a stop is always safe to call. A false alarm costs a few minutes. A missed stop may cost much more. Professional testing treats a cautious stop as correct behavior. A tester who continues because they are not sure should have stopped. The cost of a false stop is measured in minutes. The cost of a missed stop can be measured in outages, incidents, and lost trust.

### Written resumption

Resuming is different. It requires written confirmation because the conditions that caused the stop may still exist. The confirmation names who approved the restart, the time, and any changed limits. If the stop was caused by a boundary breach, the rules document may need an amendment first. [[Scope-Change-Request-Template]] provides the form. A verbal restart is not sufficient except in a controlled lab where the owner and tester are the same person and the decision is recorded.

### Stop signal design

A stop signal must work when normal channels fail. A physical test may use a coded phrase or a timed check in. A technical test may use a phone call plus a written note. The signal is agreed before the test. A tester who cannot confirm the signal should not begin. [[Physical-Testing-Authorization]] covers the physical side.

---

## Technical Internals: Executing a Stop

### The stop sequence

1. Stop all active tools and scheduled jobs.
2. Confirm that no background process remains.
3. Preserve current logs and evidence.
4. Record the time, the condition, and the person who invoked the stop.
5. Notify the named contacts through the emergency channel.
6. Send a written summary with the four facts.
7. Await written instruction before resuming.
8. Update the activity log and the incident record.

The order matters. Stopping tools comes before notification, because continued activity during notification can cause more harm. Preserving logs comes before analysis, because a tool may overwrite data on shutdown. [[Incident-Handling-During-Testing]] covers the analysis phase.

### Tool shutdown

A tester should know how to stop every tool used in the engagement. This includes background processes and scheduled jobs. A scan that continues after the command window closes is a common failure. The tester verifies termination with a process list. In a lab, practice stopping each tool quickly. In client work, a list of shutdown commands is part of the runbook.

### Confirming the stop

After stopping, the tester confirms to the contact that all activity has ended. The message states the time and the tools stopped. If any tool cannot be stopped, the tester says so explicitly. Honesty about an incomplete stop is essential. A contact who believes the test stopped when it did not cannot manage the incident.

### Illustrative stop record

```text
TLP:AMBER
Stop invoked: 2026-11-26T10:14:00Z
Condition: response time above agreed threshold
Invoked by: tester
Tools stopped: scanner and proxy, verified by process list
Background jobs: none
Notification: emergency contact called at 10:15, written note sent 10:17
Resume status: not authorized
```

The record is factual and complete. It contains no speculation. A common error is omitting the resume status. Without it, a reader may assume work continued.

---

## Mermaid: Stop and Resume Flow

The diagram shows the full path from trigger to resumption.

```mermaid
flowchart TD
  A["Stop condition occurs"] --> B["Stop all tools immediately"]
  B --> C["Verify no background jobs"]
  C --> D["Preserve logs and evidence"]
  D --> E["Record time and condition"]
  E --> F["Notify emergency contact"]
  F --> G["Send written summary"]
  G --> H{"Written resume instruction"}
  H -->|No| I["Testing remains stopped"]
  H -->|Yes| J{"Rules amendment needed"}
  J -->|Yes| K["Complete amendment first"]
  J -->|No| L["Resume within new limits"]
  K --> L
  L --> M["Log resume time"]
```

The resume branch has two gates. Written instruction is required, and an amendment is required if the cause was a boundary issue. A tester never resumes on assumption.

---

## Legal and Regulatory Context

Continuing after a stop can make an authorized test unauthorized. A client who withdraws permission expects work to halt. A provider that reports abuse expects the activity to end. A tester who continues may face legal consequences under computer misuse law. [[Authorization-and-Written-Permission]] covers revocation.

Health and safety duties also apply. A physical test in a hazardous area must stop if a safety condition changes. A tester who ignores a safety stop may harm themselves or others. The stop procedure is therefore part of the safety plan, not only the legal plan.

### Reporting after a stop

Some stops require external reporting. A provider abuse report may need a response. A data exposure may need a privacy notification. A physical incident may need a report to facilities or police. The client's legal contact decides. The tester supplies facts and timing. FIRST TLP version 2.0 labels control the sharing of the stop record.

---

## Detailed Stop Triggers

### Operational triggers

An operational trigger is based on the behavior of a system. Response time above the agreed limit is the clearest. Error rates, connection failures, and resource use are others. The document states numeric thresholds where possible. A threshold that is too high allows harm before it triggers. A threshold that is too low stops the test before it produces information. The client and tester agree on the values before the window.

A service that becomes completely unavailable is an immediate trigger without a threshold. A tester who sees a down service stops, even if the cause is uncertain. The cause may be unrelated to the test. That does not change the response. Stop first and investigate later. The client's incident team can determine the cause once activity has ended.

### Scope triggers

A scope trigger occurs when activity reaches an asset that is not approved. A tool may follow a redirect. A target file may contain a stale address. A discovered host may be scanned by an automated script. The tester stops as soon as the event is known. Preserving the tool configuration is important because it shows what happened.

A scope trigger also occurs when a tester is asked to test an unlisted asset during the engagement. The request itself is not a trigger, but acting on it would be. The tester stops the current activity and requests a written change. [[Scope-Change-Request-Template]] provides the form.

### Data triggers

A data trigger occurs when a tester collects more data than the rules allow. A screenshot may include a personal detail. A log export may contain tokens. A packet capture may include another tenant. The tester stops the collection, deletes the excess, and records the event. [[Data-Handling-and-Privacy]] covers the response.

### People triggers

A people trigger involves a person. A physical tester is challenged. An employee becomes distressed during a social engineering test. A tester becomes unreachable during a physical exercise. In each case, the activity stops. [[Social-Engineering-Authorization]] and [[Physical-Testing-Authorization]] cover the specific rules.

### External triggers

An external trigger comes from outside the engagement. A provider sends an abuse report. A regulator contacts the client. A real attacker appears in the environment. The tester stops and notifies the contact. The client decides how to respond. [[Third-Party-Infrastructure]] covers provider interactions.

---

## Stop Authority in Detail

### Who may invoke

The safest rule is that anyone involved may invoke a stop. A tester sees a condition and stops. A client contact sees a problem and calls a stop. A defender sees an alert and asks for a stop. A manager hears a concern and stops. The document names these roles but does not restrict them to a single person. A narrow authority list creates delay. The document also states that a stop called by someone outside the list is honored and reviewed, not ignored.

### What authority means

Invoking a stop does not require authority over the engagement. It requires only the observation of a condition. This is why the rule is safe. A person who calls a stop wrongly has cost a few minutes. A person who hesitates may cause an incident. Professional teams praise a cautious stop rather than questioning it.

Resuming is different. It requires authority. The document names the person who can confirm a restart. That person assesses the cause and decides whether conditions are safe. A tester never resumes on their own after a stop, even in a lab where the same person holds both roles, unless the decision is recorded.

### Stopping a subcontractor

A stop call applies to every tester in the engagement, including subcontractors. The communication plan includes their contacts. A subcontractor who is not reachable is a risk. The test lead confirms that every team has a stop path before work begins. A subcontractor without a stop path should not start. [[Third-Party-Infrastructure]] covers subcontractor authorization.

---

## Preserving Evidence During a Stop

A stop can cause a tool to overwrite its own output. The tester preserves logs before closing an application where practical. A screenshot of the current state may be enough. The tester records the tool configuration and the target list. These artifacts show what was running at the time of the stop. They are classified under the data rules and stored in the approved location.

An incomplete stop is reported. A tester who cannot terminate a process says so clearly and asks for help. The contact then knows that activity may continue and can escalate the response. Silence is dangerous because it creates a false sense of safety. [[Evidence-Management-ROE]] covers the handling of the resulting artifacts.

### Timeline reconstruction

The stop record should allow a reviewer to reconstruct the event. The tester records the time of the condition, the time of the stop, the time of notification, and the time of the written summary. A difference between these times reveals delays. A long gap between condition and stop may indicate an unclear trigger. A long gap between stop and notification may indicate a contact problem. The review uses these times to improve the procedure. A short gap between stop and written summary shows that the template worked.

---

## Operational Checklist

1. Recognize the stop condition.
2. Stop all tools immediately.
3. Verify that no process remains.
4. Disable scheduled jobs that could restart tools.
5. Preserve logs and configurations.
6. Record time, condition, and invoker.
7. Notify the emergency contact by phone.
8. Send a written summary with four facts.
9. Mark the resume status as not authorized.
10. Await written instruction.
11. Update the activity log and incident record.

The checklist is short enough to use during a real stop. In a lab, print it and keep it beside the test machine. The physical act of reading it slows the tester down in a useful way.

---

## Review and Improvement

After the stop, review every step. Was the trigger clear? Did the tester know how to stop each tool? Was the contact reachable? Was the written summary complete? The answers feed the next engagement. A common improvement is a one page shutdown guide with exact commands for each tool. Another is a pre written stop message template with blank fields. A third is a regular drill.

### Lessons for the lab

A lab is the right place to practice stops. Create a simple condition, start a harmless process, invoke the stop, and verify. Measure the time. Repeat until the sequence is smooth. The exercise costs minutes and builds a habit that protects every later engagement.

---

## Worked Scenarios

### Scenario one: the slow service

A validation causes response time to exceed the threshold. The tester stops all tools, verifies termination, and calls the emergency contact. A written note follows. The contact confirms a pause until the next day. The tester does not resume until written instruction arrives. The pause is recorded in the activity log with the reason.

### Scenario two: the out of scope target

A tool reports that it contacted an address outside the scope. The tester stops immediately, preserves the tool configuration and logs, and notifies the contact. The event is reported even though no harm is visible. The client decides how to respond.

### Scenario three: the physical challenge

A receptionist challenges a physical tester. The tester identifies themselves and invokes the stop because the authorization requires it. The site contact is called. Written confirmation is required before any further activity.

### Scenario four: the real attacker

A tester sees evidence of an intrusion that is not part of the test. The tester stops, records the observation, and notifies the security contact immediately. The test does not resume until the client confirms that the environment is under control. The observation is reported without further probing. [[Incident-Handling-During-Testing]] covers the handling.

---

## Five Depth Levels Applied to Stops

1. Fundamentals. A stop halts all testing immediately when a defined condition occurs.
2. Core theory. Stops favor immediate action. Resumption requires written authority and sometimes an amendment.
3. Technical internals. The sequence covers tool shutdown, verification, preservation, notification, and logging.
4. Practical implementation. Know how to stop each tool, practice in a lab, and record every step.
5. Advanced practice. Programs use automated kill switches, check in timers, and rehearsed stop drills.

---

## Practical Implementation in an Authorized Lab

### Exercise: practice a stop

1. Build an isolated lab with two hosts on `192.168.56.0/24`.
2. Write a stop condition, such as a tool contacting an address outside the lab.
3. Assign a lab contact who can receive a phone call or message.
4. Start a slow scan of the two lab hosts.
5. Simulate the stop condition by announcing it.
6. Stop the scan and verify no process remains.
7. Notify the lab contact and send a written summary.
8. Record the time and condition.
9. Wait for written instruction before resuming.
10. Review how long each step took.

### Illustrative verification command

The following command is illustrative and NOT_TESTED. It confirms that a named process is no longer running.

```bash
pgrep -a nmap
```

The `pgrep` command lists process identifiers that match a name. The `-a` flag includes the full command line. Expected output is empty when no matching process exists. A line of output means a process is still running and must be stopped. Common errors include a different process name on another platform. Defensively, this verification prevents an accidental continuation of activity after a stop.

### Troubleshooting

- A tool will not stop. Terminate the process and record the failure.
- A scheduled job restarts a tool. Disable the job and verify.
- A contact cannot be reached. Escalate to the deputy and record the attempts.
- Evidence was overwritten during shutdown. Record the loss and preserve what remains.
- The stop condition is ambiguous. Treat the stop as valid and clarify later.

---

## Advanced Practice: Automated Stops

Mature programs build stop controls into tooling. A central kill switch terminates approved tools across the test fleet. A check in timer triggers a stop if the tester does not send a status within an agreed period. A scope guard blocks traffic outside the approved target list. These controls reduce reliance on human reaction time.

Automation needs its own discipline. A kill switch must be tested before the engagement. A timer must account for a tester who is simply busy. A scope guard must be updated when the scope changes. A failure in any control is reported. Automation supports the procedure; it does not replace the written rule. A tester who relies on a kill switch without knowing the manual steps is not prepared. [[Testing-Boundaries]] covers enforcement layers.

### Stop drills

A team that practices stops responds faster and with fewer mistakes. A drill announces a simulated condition and measures how long the team takes to stop tools, verify, and notify. The result is recorded and reviewed. A slow drill reveals gaps such as an unfamiliar tool or an outdated contact sheet. Repeated drills build the habit. [[Communication-and-Escalation]] covers the message content.

---

## Review and Improvement

After a stop, review the timeline. Was the condition clear? Did all tools stop? Was notification fast? Was the resume decision documented? The answers feed the next procedure. A common improvement is to add a shutdown command list to the runbook. Another is to include a second contact for the stop message. A third is to pre write the stop record template so that the tester only fills fields.

### Lessons for the lab

A lab drill should end with every tool stopped and every step recorded. The tester practices until the sequence is automatic. This is the most valuable safety habit in the whole module, because it applies even when everything else goes wrong.

---

## Stop Versus Engagement Termination

A stop suspends work. It does not necessarily end the engagement. The written instruction after a stop states whether work resumes, resumes with limits, or ends. It also states the effective time, because a resume instruction written hours later should not be read as retroactive. The tester records the exact time of the decision. A tester should not assume that a stop means termination. Equally, a tester should not assume that the engagement continues. The record stays open until the decision is written.

Termination requires a final handover. Artifacts are delivered, credentials are returned or destroyed, and test accounts are disabled. The client confirms that no tester retains access. [[Rules-of-Engagement-Documentation]] covers the final record set. A stop that leads to termination still produces a report of what was done before the stop.

### Documenting a false alarm

A stop called without a real condition is still recorded with the same fields as any other stop. The record states what was observed and what was found on investigation. A false alarm is not a mistake to hide. It shows that the trigger was unclear or that the team responded cautiously. Reviewing it may lead to a clearer threshold. A team that punishes false alarms will hesitate next time, which is much worse.

---

## Defensive Relevance and Detection

A stop is also a signal for defenders. When the tester notifies the security team, defenders know to treat subsequent activity as suspicious. A tool that continues after a stop may be mistaken for an attacker. The confirmation of termination is therefore a defensive signal as well as a procedural step. The tester therefore confirms termination explicitly. Detection and remediation remain part of the exercise. [[Incident-Handling-During-Testing]] covers the response path.

---

## Common Mistakes and Misconceptions

- Waiting for permission to stop.
- Notifying the contact before stopping tools.
- Forgetting to check background jobs.
- Treating a pause as a stop or a stop as a pause.
- Resuming on a verbal instruction.
- Omitting the time or condition from the record.
- Hiding an incomplete stop.
- Assuming that a stop ends the engagement without a written record.
- Resuming because the service appears healthy without written confirmation.
- Failing to disable a scheduled job that restarts a tool.

---

## Summary

An emergency stop halts all testing immediately when a defined condition occurs. Any named person can call it, and no permission is needed to stop. The sequence is stop tools, verify termination, preserve evidence, record the time and condition, notify contacts, and send a written summary. Resume only with written instruction and an amendment if the boundary changed. Related records are in [[Emergency-Contact-List-Template]] and [[Incident-Handling-During-Testing]]. A stop called in time is a successful use of a safety control, not a failure of the test.

## Related Notes

- [[Communication-and-Escalation]]
- [[Incident-Handling-During-Testing]]
- [[Emergency-Contact-List-Template]]
- [[Testing-Boundaries]]
- [[Rules-of-Engagement-Documentation]]

## References

- [Technical Guide to Information Security Testing and Assessment, NIST SP 800-115](https://csrc.nist.gov/pubs/sp/800/115/final) — NIST. September 2008. Accessed 2026-11-26.
- [Incident Response Recommendations, NIST SP 800-61 Revision 2](https://csrc.nist.gov/pubs/sp/800/61/r2/final) — NIST. Accessed 2026-11-26.
- [Traffic Light Protocol version 2.0](https://www.first.org/tlp/) — FIRST. August 2022. Accessed 2026-11-26.
- [Cybersecurity Framework 2.0](https://www.nist.gov/cyberframework) — NIST. February 2024. Accessed 2026-11-26.
- [AWS Customer Support Policy for Penetration Testing](https://aws.amazon.com/security/penetration-testing/) — Amazon Web Services. Accessed 2026-11-26.
