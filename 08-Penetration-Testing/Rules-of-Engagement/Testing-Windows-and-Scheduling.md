---
title: Testing Windows and Scheduling
aliases:
  - Test Windows
  - Engagement Scheduling
tags:
  - penetration-testing
  - rules-of-engagement
  - scheduling
  - operations
type: concept
category: Core Rules of Engagement
difficulty: intermediate
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# Testing Windows and Scheduling

> [!info]+ Key idea
>
> A testing window is the agreed period when intrusive activity may occur. It includes dates, daily hours, a named time zone, and blackout periods. Activity outside the window is out of scope even when the target is in scope.

> [!warning]+ Authorization boundary
>
> Use only an isolated lab or written permission. A test that continues past the agreed end time is unauthorized activity, regardless of how useful the results might be.

---

## Why Time Is a Boundary

A target can be in scope and still be off limits because of the clock. Time limits exist for several reasons. Systems carry different loads at different times. A scan that is harmless on a quiet Saturday can degrade a service during a busy Monday. People are needed to respond. A client wants its incident team, application owners, and decision makers available while a test runs. A test at 03:00 with nobody awake to receive an alert can turn a small problem into a long outage.

Time also defines the legal permission. An authorization letter usually states effective dates. Activity after the end date is not covered. A tester who finishes late because a task took longer than expected has crossed the boundary. The correct response is to stop at the end time, or to request an extension before the time expires.

Scheduling also improves the quality of the test. When defenders know the window, they can pay attention and record their observations. The tester can ask them what they saw. Without a window, monitoring data is hard to correlate with test actions. The window turns the engagement into a controlled experiment.

---

## Fundamentals: What a Window Contains

### The elements of a test window

A complete window contains five elements.

1. Start date and time.
2. End date and time.
3. Daily active hours, if testing is limited to part of each day.
4. Named time zone, using an unambiguous identifier.
5. Blackout periods when no testing occurs even inside the window.

A window stated as next week is not a window. A window stated as 09:00 to 17:00 without a time zone is ambiguous. A window stated in local time during a daylight saving transition can be ambiguous for one hour each year. Use a time zone identifier such as `UTC`, `Europe/London`, or `Asia/Tehran`, and record the UTC equivalent when precision matters.

### Related scheduling concepts

| Concept | Meaning |
|---|---|
| Test window | The overall permitted period |
| Daily active hours | The part of each day when tools may run |
| Blackout | A period inside the window when testing is forbidden |
| Extension | A written increase to the window |
| Cutoff | The exact moment testing must stop |
| Continuous testing | A standing permission with recurring windows |
| Freeze period | A business period when changes and tests are discouraged |

A freeze period is common in finance and retail. During a quarter end or a holiday sales event, organizations forbid intrusive testing. A tester who ignores a freeze because the written window is open has made a serious operational mistake. Ask about freezes during planning, and ask again at the start of each day, because freezes are often declared at short notice. A freeze is an instruction from the business, and it narrows the boundary until it is lifted. Record the announcement, the time, and the person who gave it.

### Time zones and daylight saving

Coordinated Universal Time, shortened to UTC, is the reference used by most logging systems. Local times differ by region and can change with daylight saving. A window written as 09:00 local time may be 08:00 UTC in winter and 07:00 UTC in summer in some regions. A tester who records times in both forms avoids disputes. The activity log should use one consistent standard, ideally UTC with the local equivalent in parentheses.

---

## Core Theory: Balancing Risk and Detection

### Why limits reduce total risk

Risk from testing is a function of intensity and duration. A short, bounded window limits exposure. If something goes wrong, the tester stops at the window end in any case. Defenders know to watch during that period. The client can schedule staff. A narrow window therefore acts as a safety control as well as a convenience.

The trade-off is coverage. Some tests need long periods. A password policy assessment may need to observe lockout behavior over days. A denial of service exercise may need several short runs separated by recovery time. A web application test may need to cover multiple time-dependent features. The planner balances these needs against operational risk. The answer is often a recurring window rather than one long continuous period.

### Windows as a detection aid

A window tells defenders when to expect activity. They can raise monitoring sensitivity during that time and record alerts with high confidence. After the test, they can compare their timeline with the tester's activity log. This comparison measures detection quality. A tester who runs outside the window breaks that comparison and may cause defenders to treat the activity as a real incident.

### The stop at cutoff

A cutoff is absolute. When the clock reaches the end time, all tools stop. If a scan is in progress, stop it. If a validation is half finished, record the state and stop. If a discovered issue looks promising, record it and request an extension. The temptation to finish is strong, but an unauthorized minute is still unauthorized. [[Emergency-Stop-Procedures]] covers the general stop mechanism.

---

## Technical Internals: Defining and Recording Windows

### Writing the window statement

A good statement reads like this: testing is permitted from 2026-11-28 to 2026-12-05, daily between 09:00 and 17:00 Europe/London, except 2026-12-01 which is a blackout. All times are recorded in UTC in the activity log. This statement removes every common ambiguity.

### Recording time in logs

The activity log should use a consistent format. The illustrative entry below uses UTC with a local equivalent.

```text
2026-11-28T09:15:00Z / 09:15 Europe/London
Target: 192.168.56.10
Activity: slow service enumeration
Window check: inside daily active hours
Result: HTTP and SSH services observed
```

### Scheduling tools

Operating systems provide simple ways to confirm time settings. The following commands are illustrative and NOT_TESTED. They are safe lab checks and do not send traffic.

```bash
# Show the current system time and time zone.
date

# Show the same instant in UTC.
date -u

# Show the current time in a named zone.
TZ=Europe/London date
```

The `date` command prints the current system time and zone. The `-u` flag converts to UTC. The `TZ` environment variable selects a named zone for one command. Expected output is a timestamp line for each command. A common error is relying on a server's local time when the tester's laptop uses a different zone. Record both. Defensively, consistent timestamps let the client correlate alerts with test actions.

Task schedulers can enforce a window in a lab. A cron entry could start a log review at 09:00 and stop a process at 17:00. Do not use a scheduler to run intrusive tools automatically in a client environment unless the rules document explicitly permits automation. Automation that outlives the window is a common source of violations.

---

## Mermaid: Scheduling Decision

The diagram shows the decision a tester makes before starting work on any day of the engagement.

```mermaid
flowchart TD
  A["Start of day"] --> B{"Date inside engagement dates"}
  B -->|No| C["Do not test"]
  B -->|Yes| D{"Daily active hours open"}
  D -->|No| C
  D -->|Yes| E{"Blackout active"}
  E -->|Yes| C
  E -->|No| F{"Freeze period declared"}
  F -->|Yes| G["Confirm with client contact"]
  G --> C
  F -->|No| H["Begin testing and log UTC time"]
  H --> I{"Approaching cutoff"}
  I -->|Yes| J["Stop tools before cutoff"]
  I -->|No| K["Continue and log activity"]
```

Note that the freeze period branch leads to confirmation rather than automatic permission. A freeze is an operational instruction that may be lifted for a specific reason, but only in writing. The cutoff branch ensures that tools stop before the boundary rather than at it, leaving time for a clean shutdown. A clean shutdown includes saving output, recording the stop time, and confirming that no background process remains active. A tester who stops the foreground command but leaves a scheduled job running has not actually stopped the test.

---

## Historical Context and Standards

Early testing agreements often gave a week or a month without daily limits. Testers worked when convenient. As organizations adopted 24 hour operations, the need for coordination grew. Incident response teams wanted to be staffed during tests. Network operations wanted to avoid peak hours. Regulated organizations wanted tests outside reporting periods. The modern window emerged from these demands.

NIST SP 800-115 includes planning of test timing among the recommended pre-test activities. OWASP WSTG describes engagement schedules as part of pre-engagement coordination. Cloud providers add their own timing rules; for example, AWS requires simulated event requests at least two weeks in advance and asks for specific dates and assets. These requirements show that scheduling is both a client matter and a provider matter.

### Comparison of window models

| Model | Description | Advantage | Risk |
|---|---|---|---|
| Continuous block | One long period | Simple to plan | High exposure and fatigue |
| Daily hours | Recurring hours each day | Matches staff availability | Many start and stop transitions |
| Split windows | Several short blocks | Reduces exposure | More administrative work |
| Standing program | Yearly permission with scheduled slots | Fast to start | Permission can become stale |
| On call window | Tester waits for client trigger | Fits volatile environments | Requires rapid coordination |

A daily hours model is common for internal tests. A split window is common for risky techniques. A standing program suits mature organizations with frequent testing.

---

## Time as a Factor in Technical Results

Some technical results depend on the clock, so the window must cover the behavior being measured. Authentication lockout rules may reset after a fixed interval. Session tokens may expire at a known time. Certificate validity, password rotation, and backup schedules all create time-dependent states. A tester who wants to verify a time-based control must schedule the check accordingly and record the exact times.

Logging is another time-dependent factor. Many systems rotate logs at midnight or retain them for a fixed period. A test that runs near a rotation boundary can lose evidence. The tester checks retention settings before the window and captures evidence promptly. This is a practical reason to keep windows short and to review evidence during the test rather than weeks later.

Load is a third factor. A service may behave differently at peak time. A vulnerability that appears only under load may be missed in a quiet window. The client and tester agree on whether the goal is to measure production-like behavior or to minimize risk. If the goal includes load behavior, the window may need to include a busier period with compensating controls such as a staging copy.

### Time and incident response

The window also shapes incident response. If a test triggers an alert, the defender needs to know quickly whether it is authorized. The communication plan should include the exact window in the message sent to the security team. When an alert arrives outside the window, the defender treats it as real. This is why a tester who works late is dangerous: the activity looks identical to an attack and may cause a full incident response.

A useful practice is to send a start-of-day message and an end-of-day message. The first confirms that testing is active and lists the source addresses. The second confirms that tools are stopped. These two messages bracket the activity and reduce ambiguity. They are short, but they make the window observable to the people who matter.

---

## Multi-Day Scheduling Example

The following fictional schedule shows how a week long engagement is divided. It uses reserved addresses and no real personal data.

```text
Engagement window: 2026-11-28 through 2026-12-05
Time zone: Europe/London, logs in UTC
Daily active hours: 09:00 to 17:00 local

Day 1 2026-11-28: reconnaissance and service enumeration, 09:00-12:00
Day 2 2026-11-29: blackout until 11:00, vulnerability checks 11:00-16:00
Day 3 2026-11-30: application testing, 09:00-16:00
Day 4 2026-12-01: full blackout, client financial close
Day 5 2026-12-02: controlled validation, 09:00-12:00 only
Day 6 2026-12-03: evidence review, no intrusive activity
Day 7 2026-12-04: cleanup and handover, 09:00-13:00
Day 8 2026-12-05: reserve day, unused unless approved
```

Several features are worth noting. The first day is limited to lower risk activity. The blackout on day four is absolute. The validation on day five is shortened because it carries more risk. A reserve day is kept for unfinished work, but it is used only with approval. This structure spreads risk across the week and leaves time for review.

### Communicating the schedule

The schedule is shared through the agreed channel at the start of the engagement. Each day begins with a short confirmation. If the plan changes, the tester sends an update before acting. A written update is important because the client may need to adjust staffing. The message should state the change, the reason, the new time, and the document version it references.

A tester should avoid sending detailed technique descriptions in routine messages. The purpose of the message is coordination, not disclosure of every step. Sensitive findings are shared through the channel and label specified in the data handling section. FIRST TLP version 2.0 provides the label vocabulary. Routine scheduling information is usually amber or green depending on the client's preference.

---

## Checklist for Daily Operation

The list below can be copied into a lab notebook or an engagement runbook.

1. Confirm today's date against the engagement dates.
2. Confirm the current UTC time and the local equivalent.
3. Check for a blackout or freeze announced since yesterday.
4. Check that the rules document version is current.
5. Confirm that the primary contact is reachable.
6. Load the correct target and exclude files.
7. Confirm rate limits in each tool.
8. Start the activity log with the verified window.
9. Pause at any announced blackout.
10. Stop before the cutoff and record the stop time.
11. Send the end-of-day message.

Each step takes seconds. Skipping any one of them creates a gap that may not be noticed until an incident occurs. In a lab the same list builds the habit without client risk.

### Handling changes to the window

A window changes only through a written amendment. The amendment receives a new version number and references the original document. It states the new start and end times and the reason for the change. Both parties record it. The tester then updates the activity log to reference the new version. If an extension is requested after the window ends, the activity does not resume until the amendment is signed.

Verbal instructions are handled differently in an emergency. A stop instruction from a named contact is acted on immediately, without waiting for paper. An extension is not an emergency and must be written first. This asymmetry is deliberate. Stopping early is always safe. Continuing without permission is never safe. Record the name and time of any verbal instruction, then confirm it through the agreed channel.

---

## Worked Scenarios

### Scenario one: the overrun

A scan begins at 16:50 with a window ending at 17:00. The tool estimates ten minutes. The tester stops it at 17:00 and records a partial result. The next day, the tester requests a one hour extension and resumes. This is the correct handling even though the scan was nearly finished.

### Scenario two: the daylight saving change

A window is written as 09:00 to 12:00 local time on a day when clocks move forward. The tester records UTC times and confirms with the client which local hour was intended. The log notes the transition. Without this check, an hour of ambiguity could invalidate part of the test.

### Scenario three: the unannounced freeze

The client declares a freeze on the second day of a week long test because of a financial closing. The tester pauses all activity and records the instruction. The window does not resume until the client confirms. The lost time is handled by a written extension.

### Scenario four: the provider lead time

A tester wants to perform a simulated phishing campaign against a cloud tenant. The provider requires a simulated event request at least two weeks in advance. The tester schedules the campaign accordingly. The client's window is set only after the provider confirms.

---

## Five Depth Levels Applied to Windows

1. Fundamentals. A window is the permitted time for testing. It has dates, hours, a zone, and blackouts.
2. Core theory. Time limits reduce exposure, align staff, and make detection measurable. A cutoff is absolute.
3. Technical internals. Use unambiguous zone identifiers, record UTC timestamps, and avoid automation that outlives the window.
4. Practical implementation. Confirm the window each day, log times, stop before cutoff, and request extensions in writing.
5. Advanced practice. Programs use standing permission with scheduled slots, automated reconciliation, and lead times for provider approvals.

---

## Practical Implementation in an Authorized Lab

### Exercise: schedule a lab test

1. Define a window for the coming week, such as Saturday 09:00 to 12:00 local time.
2. State the time zone in the document.
3. Write one blackout period, for example a family meal at 10:30.
4. Before the session, confirm the current time with `date -u`.
5. Record the start time in a text log.
6. Run one slow enumeration against the lab hosts.
7. Stop at 11:45, before the window end, and record the stop time.
8. Compare your log with the written window and confirm that every entry fits inside it.

### Illustrative activity log excerpt

```text
2026-11-28T09:02:00Z session start, window verified
2026-11-28T09:05:00Z scan started against 192.168.56.10
2026-11-28T09:07:00Z blackout begins, tools paused
2026-11-28T09:37:00Z blackout ends, tools resumed
2026-11-28T11:44:00Z tools stopped before cutoff
```

This example shows how blackouts and cutoffs appear in a log. The timestamps use UTC. No real personal data appears.

### Troubleshooting

- If the tool continues past the cutoff, terminate it and record the event.
- If the tester and client use different time zones, convert both to UTC and confirm.
- If a blackout is declared verbally, record the time and name, pause immediately, and ask for written confirmation.
- If an extension is needed, request it before the current window ends.
- If a scheduler starts a job automatically, verify that it cannot run outside the window.

---

## Advanced Practice: Programs and Continuous Testing

Mature programs use standing authorization with recurring slots. A yearly document defines the scope and techniques. Each engagement is scheduled through a calendar that both the testing team and the client can see. The calendar entry carries a version reference to the current rules document. A change in the document invalidates future slots until they are reconfirmed.

Continuous testing complicates this model. Automated scanners may run daily with very low intensity. Each run is small, but permission must still be explicit. Programs define a standing low intensity window and reserve separate windows for intrusive work. Rate limits are enforced in code. A monitoring rule detects any tool traffic outside the standing window and alerts the test lead.

Lead times matter for provider approvals. AWS asks for simulated event requests at least two weeks in advance. Similar lead times can apply to phishing campaigns, load tests, and malware simulations. The schedule therefore includes a submission date, a review period, and a confirmed test date. [[Cloud-Provider-Restrictions]] covers the provider side.

---

## Reviewing and Improving the Schedule

After the engagement, the tester and client review the schedule together. The review asks whether the windows were long enough, whether blackouts interrupted important work, and whether any activity came close to a boundary. The answer feeds the next engagement plan. A team that repeatedly requests extensions should plan longer windows. A team that never uses its full window should shorten it to reduce exposure.

The review also checks the log. Every entry should fall inside a verified window. Any entry outside one is investigated. Sometimes the cause is a clock error on the tester's machine. Sometimes it is a tool that continued after a command finished. In both cases the fix is procedural. The tester records the correction so that the next engagement starts with it.

### Lessons for lab practice

A lab is the right place to practice window discipline. Set a short window, start and stop on time, and write every timestamp. Then deliberately create a near miss, such as a tool that runs past the cutoff, and handle it as you would in a client engagement. Record the event and the response. This exercise teaches the mechanics without risk to anyone outside the lab.

## Defensive Relevance and Detection

A window gives defenders a focus. They can increase alert sensitivity, assign an analyst, and record observations with high confidence. The tester should ask for a short daily check-in during the window. This keeps the communication channel warm and surfaces false escalations early. The tester must not disable monitoring to reduce noise. The alerts are part of the value. A quiet test tells the client little about the ability to detect a real attack.

After the test, the client compares the tester's activity log with its own monitoring timeline. A gap shows a detection weakness. A false positive shows a tuning opportunity. This comparison is only possible when both sides used the same time standard. UTC timestamps make it reliable.

---

## Common Mistakes and Misconceptions

- Writing a window without a time zone.
- Continuing a tool run past the cutoff because it is almost finished.
- Ignoring a blackout because the written window remains open.
- Using local time in the log while the client uses UTC.
- Scheduling automated tools that can run after the engagement ends.
- Forgetting provider lead times for simulated events.
- Treating a verbal extension as sufficient. Get it in writing.
- Scheduling a test across a daylight saving change without converting times.
- Keeping the same activity log template but forgetting to update the window for a new engagement.
- Running evidence review outside the window even though no intrusive tool is active, when the document limits all test activity.
- Assuming that a standing program permission removes the need to confirm each scheduled slot.

---

## Summary

A testing window is a time boundary with dates, daily hours, a named time zone, and blackouts. Activity outside it is unauthorized. Record times in UTC, confirm the window daily, stop before the cutoff, and request extensions in writing. Windows make detection measurable and keep staff available. Standing programs use recurring slots but require regular reconciliation. Related procedures are in [[Communication-and-Escalation]] and [[Emergency-Stop-Procedures]]. Time discipline is a small habit with a large safety effect, because a test that stops on time is a test that stays authorized. Keep the schedule visible to every member of the team throughout the engagement.

## Related Notes

- [[Testing-Boundaries]]
- [[Allowed-and-Prohibited-Activities]]
- [[Communication-and-Escalation]]
- [[Emergency-Stop-Procedures]]
- [[Testing-Activity-Log-Template]]

## References

- [Technical Guide to Information Security Testing and Assessment, NIST SP 800-115](https://csrc.nist.gov/pubs/sp/800/115/final) — NIST. September 2008. Accessed 2026-11-26.
- [Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/) — OWASP. Version 4.2. Accessed 2026-11-26.
- [AWS Customer Support Policy for Penetration Testing](https://aws.amazon.com/security/penetration-testing/) — Amazon Web Services. Accessed 2026-11-26.
- [Microsoft Security Testing Rules of Engagement](https://www.microsoft.com/en-us/msrc/pentest-rules-of-engagement) — Microsoft. Accessed 2026-11-26.
- [Traffic Light Protocol version 2.0](https://www.first.org/tlp/) — FIRST. August 2022. Accessed 2026-11-26.
