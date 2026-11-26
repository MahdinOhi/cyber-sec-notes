---
title: Emergency Contact List Template
aliases:
  - Contact Sheet Template
  - Emergency Contacts Form
tags:
  - penetration-testing
  - rules-of-engagement
  - template
  - communication
type: template
category: Reusable Templates
difficulty: beginner
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# Emergency Contact List Template

> [!info]+ Key idea
>
> Use this template to record who the tester contacts for routine questions, emergencies, escalation, and provider reports. A named backup and a reachable emergency path are required for every window.

> [!warning]+ Authorization boundary
>
> The fictional example uses invented names and placeholders. It contains no real private data. Do not put real phone numbers into a general rules document.

---

## How to Use This Template

Copy the reusable text into a separate contact sheet. Store it in an approved encrypted location with a FIRST TLP label. The general rules document names the roles and points to the sheet. This limits exposure when the rules document is shared. [[Communication-and-Escalation]] explains the escalation path.

Verify every contact before each window. A contact who has left the organization is not a contact. Record the verification time. If nobody answers within the agreed response time, testing stops. [[Emergency-Stop-Procedures]] covers the stop.

---

## Reusable Text

```text
EMERGENCY CONTACT SHEET

Document identifier: <identifier>
Version: <version>
Classification: <TLP label>
Reviewed by: <name>
Last verified: <date and time>

ROLE: Primary technical contact
Name: <name>
Phone: <number>
Email: <address>
Availability: <days, hours, time zone>
Escalates to: <role>
Backup method: <alternative way to reach>

ROLE: Deputy technical contact
Name: <name>
Phone: <number>
Email: <address>
Availability: <days, hours, time zone>
Escalates to: <role>
Backup method: <alternative way to reach>

ROLE: Emergency contact
Name: <name>
Phone: <number>
Availability: all test windows
Authority: may request a stop
Backup method: <alternative way to reach>

ROLE: Test lead
Name: <name>
Phone: <number>
Email: <address>
Authority: may approve a resume, change the plan, or end the test

ROLE: Business decision maker
Name: <name>
Phone: <number>
Authority: approves changes to permission, time, or budget

ROLE: Security operations liaison
Name: <name>
Phone: <number>
Email: <address>
Purpose: alert triage and detection feedback

ROLE: Privacy or legal contact
Name: <name>
Email: <address>
Purpose: data exposure and regulatory questions

ROLE: Provider security contact
Provider: <name>
 Reporting channel: <URL or address>
 Purpose: abuse reports and vulnerability reports

MESSAGE ROUTING
Routine update: <channel>
Scope question: <channel>
Sensitive finding: <secure channel>
Emergency: phone call, then written note within <minutes>
Provider report: <channel> within <time>

RESPONSE EXPECTATIONS
Routine: <time>
Scope question: <time>
Emergency: immediate
If unanswered: contact deputy, then business decision maker
If still unanswered: stop testing and record attempts
```

---

## Field Guidance

### Roles and names

Name roles rather than individuals in the general document. Keep actual names in this sheet. A role survives a staff change. A name does not. Record the date the sheet was last verified. [[Communication-and-Escalation]] covers the escalation ladder.

### Availability

State the days, hours, and time zone. Add the UTC equivalent for clarity. An emergency contact must be reachable during every window. A gap in coverage is a reason to narrow the window. [[Testing-Windows-and-Scheduling]] covers time precision.

### Authority

Record what each person can decide. A technical contact can answer a question. A test lead can approve a resume. A business decision maker can change permission. A tester who asks the wrong person gets an answer with no authority. [[Authorization-and-Written-Permission]] covers the authority chain.

### Backup method

Every contact needs a second path. A phone may be unavailable. An email may be delayed. A backup method might be a different number, a colleague, or a published office line. [[Emergency-Stop-Procedures]] covers the stop signal.

### Message routing

Match the channel to the category. Routine updates use email or chat. Emergencies use a phone call followed by a written note. Sensitive findings use a secure channel. FIRST TLP version 2.0 labels apply to every message. [[Data-Handling-and-Privacy]] covers the handling rules.

### Response expectations

Set a time for each category. A tester who waits indefinitely is not in control. The rule is to escalate to the deputy, then the business decision maker, then stop. Record every attempt with a time.

---

## Mermaid: Contact Escalation

The diagram shows how a tester reaches a decision maker.

```mermaid
flowchart TD
  A["Need to communicate"] --> B{"Emergency"}
  B -->|No| C["Message technical contact"]
  B -->|Yes| D["Call emergency contact"]
  C --> E{"Answer in time"}
  E -->|No| F["Contact deputy"]
  E -->|Yes| G["Record decision"]
  D --> H{"Stop condition"}
  H -->|Yes| I["Invoke stop and notify"]
  H -->|No| J["Follow instruction"]
  F --> K{"Deputy answered"}
  K -->|No| L["Contact business decision maker or stop"]
  K -->|Yes| G
  G --> M["Log time and decision"]
```

Every branch ends with a record. A communication that is not logged cannot be reviewed later.

---

## Fictional Example

The following example is fictional and contains no real private data.

```text
EMERGENCY CONTACT SHEET

Document identifier: LAB-CONTACT-1.0
Version: 1.0
Classification: TLP:AMBER
Reviewed by: Fictional lab coordinator
Last verified: 2026-11-26 09:00 Europe/London

ROLE: Primary technical contact
Name: Fictional lab coordinator
Phone: recorded in the secure lab register
Email: recorded in the secure lab register
Availability: test days, 09:00 to 12:00 Europe/London
Escalates to: test lead
Backup method: in-person contact in the lab

ROLE: Deputy technical contact
Name: Fictional lab instructor
Phone: recorded in the secure lab register
Availability: test days, 09:00 to 12:00 Europe/London
Backup method: primary contact

ROLE: Emergency contact
Name: Fictional lab owner
Phone: recorded in the secure lab register
Availability: all test windows
Authority: may request a stop
Backup method: lab instructor

ROLE: Test lead
Name: Fictional training instructor
Authority: may approve a resume or end the exercise

ROLE: Privacy or legal contact
Name: Not applicable in this isolated lab

RESPONSE EXPECTATIONS
Routine: same session
Emergency: immediate
If unanswered: contact deputy, then stop testing
```

Real names and numbers belong in the approved register, not in a general document. [[Sample-Rules-of-Engagement-Document]] shows how the sheet is referenced.

---

## Common Errors

- Putting phone numbers in a widely shared rules document.
- Listing one contact with no deputy.
- Forgetting to verify contacts before a window.
- Treating a technical contact as someone who can change scope.
- Naming an emergency contact who is unavailable during the window.
- Omitting the backup method.
- Using personal chat for sensitive findings.
- Keeping the sheet after the retention date.

---

## Lab Practice

1. Copy the reusable text into a local document.
2. Assign three roles to fictional lab participants.
3. Use placeholders for all numbers and addresses.
4. Set response expectations for routine and emergency messages.
5. Verify each role before a lab session and record the time.
6. Send a routine update at the start.
7. Simulate an emergency and call the emergency contact.
8. Send the written follow up.
9. Review the message log for missing times or unclear decisions.
10. Destroy the sheet at the end of the exercise if no retention rule applies.

### Troubleshooting

- A contact does not answer. Move to the deputy on schedule.
- A contact has changed role. Mark the entry unavailable and find a replacement.
- A message contains sensitive data. Use the secure channel.
- The sheet cannot be opened during the session. Stop testing and fix access before resuming.

---

## Offline and Field Use

A contact sheet is useless if it cannot be opened. Keep an offline copy for field work. The copy contains only the identifier, the version, the emergency number, and the backup method. It carries a TLP label and is tracked. Return or destroy it at the end. [[Physical-Testing-Authorization]] covers printed extracts.

A tester working across time zones checks availability before each call. A contact who is listed as available at 09:00 local may be asleep at 09:00 in another region. Record both times. A short message confirming availability prevents an emergency call to an unattended phone.

### Legal and privacy contact

The legal and privacy contact decides whether a data exposure needs a notification. The tester provides facts and timing, not a legal conclusion. FIRST TLP labels control the message. If the contact is unavailable and the exposure may be serious, the tester invokes the stop and reports through the emergency path. [[Data-Handling-and-Privacy]] covers the legal basis.

### Provider contact

Record the provider security contact and the reporting channel. AWS asks that issues in AWS tools or services be reported to its security team within 24 hours. Microsoft uses its security response center. The sheet carries the channel, not a personal contact. [[Cloud-Provider-Restrictions]] covers the provider rules.

---

## Summary

An emergency contact sheet names the people who can answer questions, invoke a stop, approve a resume, and receive provider reports. Store it separately, classify it, verify it before every window, and provide a backup path. If nobody answers, testing stops. A fictional example shows the form without real data. Related forms are in [[Rules-of-Engagement-Template]] and [[Communication-and-Escalation]].

## Related Notes

- [[Communication-and-Escalation]]
- [[Emergency-Stop-Procedures]]
- [[Incident-Handling-During-Testing]]
- [[Rules-of-Engagement-Template]]
- [[Testing-Activity-Log-Template]]

## References

- [Traffic Light Protocol version 2.0](https://www.first.org/tlp/) — FIRST. August 2022. Accessed 2026-11-26.
- [Incident Response Recommendations, NIST SP 800-61 Revision 2](https://csrc.nist.gov/pubs/sp/800/61/r2/final) — NIST. Accessed 2026-11-26.
- [Technical Guide to Information Security Testing and Assessment, NIST SP 800-115](https://csrc.nist.gov/pubs/sp/800/115/final) — NIST. September 2008. Accessed 2026-11-26.
- [AWS Customer Support Policy for Penetration Testing](https://aws.amazon.com/security/penetration-testing/) — Amazon Web Services. Accessed 2026-11-26.
- [Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/) — OWASP. Version 4.2. Accessed 2026-11-26.
