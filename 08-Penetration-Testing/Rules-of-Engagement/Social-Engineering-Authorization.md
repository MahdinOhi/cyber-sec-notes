---
title: Social Engineering Authorization
aliases:
  - Phishing Test Authorization
  - Human Factor Testing Rules
tags:
  - penetration-testing
  - rules-of-engagement
  - social-engineering
  - authorization
type: concept
category: Core Rules of Engagement
difficulty: advanced
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# Social Engineering Authorization

> [!info]+ Key idea
>
> Social engineering tests target people, not software. They need separate written authorization because they involve consent, privacy, employment law, and provider rules. A general penetration test permission does not cover a phishing campaign or a pretext call.

> [!warning]+ Authorization boundary
>
> Never send real phishing messages or call real staff without separate written approval. Practice only in a lab with simulated recipients you control.

---

## Why Social Engineering Needs Its Own Authorization

Technical testing targets systems. Social engineering targets people. That shift changes the risk in several ways. A phishing message arrives in a real inbox and may be seen by people who have no idea it is a test. A pretext call interrupts a real employee at work. A simulated attachment may cause genuine fear or confusion. An employee who fails a test may feel embarrassed or disciplined. These are human consequences, and they require a higher standard of permission.

The legal position is also different. A technical scan of a company server is covered by the owner's permission. A message sent to an employee's corporate account may pass through a provider whose terms forbid phishing. A call to a personal phone number may involve a person outside the organization. Recording a call may require consent under local law. Data collected from a test, such as a clicked link or a submitted form, may be personal data subject to privacy rules.

For these reasons, professional practice separates social engineering into its own authorization. The document names the target group, the technique, the message content, the data collected, the provider approval, and the support plan for employees who are affected. Nothing about a general test permission covers these activities.

---

## Fundamentals: Forms of Social Engineering

### Common techniques

| Technique | Description | Authorization concern |
|---|---|---|
| Phishing | Email that imitates a legitimate request | Provider rules and employee consent |
| Spear phishing | Phishing aimed at named individuals | Higher privacy and targeting risk |
| Vishing | Voice call using a pretext | Call recording law and personal numbers |
| Smishing | Text message using a pretext | Personal device boundaries |
| Baiting | Offering something to trigger an action | Physical and personal risk |
| Pretexting | Invented identity to obtain information | Impersonation law and consent |
| Shoulder surfing | Observing screens or keyboards | Privacy and physical presence |

Each technique has a different boundary. Email testing involves a provider. Voice testing involves a telephone carrier and possibly personal numbers. Physical techniques involve premises and are covered in [[Physical-Testing-Authorization]]. A single authorization should not cover all of them. Name the exact technique.

### What the authorization must name

A social engineering authorization contains the following elements.

1. Legal names of the client and testing organization.
2. The exact technique, such as email phishing or voice pretext.
3. The named target group, defined by department or role, with an approximate headcount.
4. Exclusions, such as executives, human resources, legal, and any person on leave.
5. The message theme and the identities that may be imitated.
6. The landing page or collection point and where it is hosted.
7. The data that may be collected, stated narrowly.
8. The start and end time and the maximum number of messages or calls.
9. Provider approval where required, with the approval identifier.
10. The employee support plan, including who answers questions during and after the test.
11. The stop condition and the person who can invoke it.
12. The destruction date for collected data.

Long lists are better than vague descriptions. A target group of finance staff in the named department is clear. A target group of employees is not.

---

## Core Theory: Consent, Privacy, and Human Harm

### Who consents

In a technical test, the system owner consents. In a social engineering test, several parties have interests. The organization can consent to testing its own staff within employment rules. The employee may have rights under workplace policy and privacy law. The provider has rights under its terms. A valid authorization balances these.

Many organizations notify staff that social engineering tests may occur as part of security awareness, without giving the exact date. This supports informed consent at a general level. The tester should confirm that such a notice exists. If employees have no notice at all, the test may breach workplace trust and internal policy. The client's human resources and legal teams decide what notice is required. The tester does not decide unilaterally. If the internal review is incomplete, the campaign waits.

### Data minimization

A social engineering test can collect more data than intended. A landing page may record an IP address, a browser type, a timestamp, and a submitted form. An email tracker may record when a message was opened. Each of these is personal data about an employee. The authorization should name exactly what may be collected. The safest design records only whether a link was clicked and whether a form was submitted, without storing names or submitted values.

If a test collects passwords, it creates a serious handling problem. Passwords must never be stored in plaintext. Professional tests avoid collecting passwords entirely. A simulated form can accept a dummy value and immediately discard it, recording only that a submission occurred. [[Credential-Handling]] covers the general rule.

### Psychological harm and support

A realistic phishing message can alarm people. An employee who believes their salary details were stolen may suffer real distress. The authorization should require a support plan. A known person in human resources or security answers questions and confirms the test quickly. The tester provides a short statement that can be shared. The campaign ends promptly when the stop condition is met. Debriefing is part of the engagement, not an optional extra.

### Third parties and providers

A phishing campaign uses infrastructure. It may use the client's mail system or an external service. Both have rules. AWS requires a simulated events form for phishing simulations at least two weeks in advance and states that customers must submit details including dates, account identifiers, assets, and contacts. Microsoft prohibits phishing or social engineering that targets its employees or uses its services to attack others. Google Cloud's acceptable use policy prohibits phishing and fraudulent activity. The tester checks the current provider policy and submits required forms before sending anything.

---

## Technical Internals: Campaign Design Boundaries

### Infrastructure

A test uses a controlled domain and a controlled landing page. The domain should be registered for the test and clearly associated with the engagement in the records. The landing page should be hosted in an approved environment, not on a personal server. Every component is listed in the authorization. Anything outside the list is out of scope.

The tester also confirms that the mail flow does not leave the approved path. A message that is forwarded outside the organization can reach unintended recipients. The tester limits the target list and uses a delivery method that the provider permits. Redirects and automatic forwarding are reviewed before launch.

### Message content

The message content is approved in writing. It should not include real threats, real deadlines with consequences, or impersonation of a person without permission. Imitating a senior executive is a common theme, but it requires explicit approval and often a notice arrangement. The message should not contain live malicious links or attachments. A safe landing page records the click and displays an educational page after submission.

### Measurements

The test records only what the authorization permits. Common measurements are delivery rate, open rate, click rate, and submission rate. Open tracking is unreliable and raises privacy concerns, so some programs disable it. The tester agrees on the metrics before launch. Reporting uses aggregate numbers without naming individuals unless the client explicitly requests it and policy permits it. FIRST Traffic Light Protocol version 2.0 provides labels for the resulting report. Findings are usually amber or amber plus strict.

### Stop condition

The stop condition must be specific. It may be a maximum number of submissions, a time limit, or a request from a named person. When it triggers, the tester stops sending immediately, takes the landing page offline, and preserves the records. [[Emergency-Stop-Procedures]] covers the general mechanism.

---

## Mermaid: Social Engineering Authorization Flow

The diagram shows the gates that must pass before a campaign begins.

```mermaid
flowchart TD
  A["Proposed social engineering test"] --> B{"Separate written authorization"}
  B -->|No| C["Do not proceed"]
  B -->|Yes| D{"Technique and targets named"}
  D -->|No| C
  D -->|Yes| E{"Employee notice confirmed"}
  E -->|No| C
  E -->|Yes| F{"Provider rules checked and forms submitted"}
  F -->|No| C
  F -->|Yes| G{"Data collection minimized"}
  G -->|No| C
  G -->|Yes| H{"Support and stop plan ready"}
  H -->|No| C
  H -->|Yes| I["Launch within limits"]
  I --> J{"Stop condition met"}
  J -->|Yes| K["Stop and preserve records"]
  J -->|No| L["Monitor and log"]
```

Each gate corresponds to a real failure mode. The employee notice gate protects workplace trust. The provider gate protects the account. The data gate protects privacy. The support gate protects people.

---

## Legal and Regulatory Context

Privacy law is central. A social engineering test processes personal data about employees. In the European Union, the General Data Protection Regulation requires a lawful basis, transparency, and data minimization for such processing. An employer can sometimes rely on legitimate interests, but the analysis belongs to the client's legal team. The tester follows the documented decision.

Employment law and workplace policy affect targeting. Some jurisdictions restrict monitoring of employees. Some organizations have works councils that must be consulted. The tester does not make these decisions. The authorization records that the client completed the required internal review.

Impersonation and fraud law also matter. A pretext that imitates a bank or a government agency may cross a line. A test that causes a third party to transfer money is not acceptable under any ordinary authorization. The message content is reviewed to avoid these scenarios.

### Provider lead times

AWS asks that simulated event requests be submitted at least two weeks before the start date and include dates, account identifiers, assets involved, and contact information with a phone number. A tester planning a phishing campaign therefore works backward from the desired date. The lead time is part of [[Testing-Windows-and-Scheduling]].

---

## Detailed Authorization Checklist

The following checklist expands the list of required elements into questions the tester asks before sending anything. Each answer must be yes.

1. Is there a document separate from the general test authorization?
2. Does it name the legal parties and the person who signed?
3. Does it name the exact technique, such as email phishing rather than social engineering in general?
4. Does it list the target group with a headcount and named exclusions?
5. Does it describe the message theme and any identities that will be imitated?
6. Does it name the domain and landing page that will be used?
7. Does it state exactly what data will be collected and what will be discarded immediately?
8. Does it state the start and end times with a time zone?
9. Does it record employee notice and who confirmed it?
10. Does it record provider approval and the date it was granted?
11. Does it name the support contact and the statement they will use?
12. Does it define the stop condition and the person who can invoke it?
13. Does it state the destruction date for collected records?

A no answer stops the campaign. There is no partial approval. A campaign with twelve yes answers and one no answer is not authorized.

### The role of the human resources team

The human resources team is a necessary partner. They confirm whether staff have been notified, whether a works council needs to be consulted, and whether any employee is excluded for personal reasons. They provide the support contact and approve the statement used after the campaign. They also decide how results may be used. A tester who bypasses this function creates risk for the client and for the employees.

In some organizations, the legal team takes the lead. In others, the security awareness team owns the program. The authorization should name the person who made the internal decision. The tester records that name and the date. This is evidence that the client gave informed permission for the people side of the test.

### Email infrastructure controls

A campaign uses mail infrastructure that the client controls or that the provider has approved. The tester confirms that the sending domain is not spoofing a real external brand without permission. SPF, DKIM, and DMARC records on the sending domain are reviewed so that the messages are attributable and do not create a spoofing incident outside the test. The tester also confirms that the landing page uses a certificate issued for the test domain.

Tracking is limited. Some organizations disable open tracking because it is unreliable and invasive. If tracking is enabled, it records only a timestamp and a click event without identifying the person where possible. Any IP address captured is treated as personal data and deleted on schedule. The authorization states the exact retention period.

---

## Detailed Scenario Walkthroughs

### Walkthrough one: a missing notice

A tester receives a signed authorization for a phishing campaign. The target group and message are clear. During the pre-launch review, the tester asks whether employees have been notified that tests may occur. The client says no. The tester stops the campaign. The client issues a notice, records the date, and resubmits the authorization. Only then does the campaign proceed. The delay is inconvenient but correct.

### Walkthrough two: an unapproved identity

The message imitates the chief executive officer. The authorization names a generic sender instead. The tester changes the message before launch. Imitating a named person requires explicit approval because it uses that person's identity and may affect their relationships with staff. The tester records the change and keeps the approved version.

### Walkthrough three: a personal phone number

A voice pretext test is proposed. The target list includes personal phone numbers. The tester refuses those entries because they are outside the employment relationship and may involve family members. The campaign proceeds only with corporate numbers that appear in the approved list. This shows that target precision matters as much in social engineering as in network scanning.

### Walkthrough four: a data limit breach

A landing page inadvertently logs the text typed into a form field. The tester discovers this during a routine check. The page is taken offline, the extra data is deleted, and the event is recorded. The campaign resumes with a corrected page and an updated authorization. The breach is reported to the client contact because it affected the data limits.

---

## Debriefing and Employee Support

Debriefing is part of the engagement. After the campaign, the client sends a short message to the target group explaining that a test occurred and what the results mean. The message is prepared before launch and approved by the client. It avoids blame and focuses on learning. The tester provides aggregate findings and does not name individuals.

A support window follows the campaign. During that window, the named contact answers questions. The tester remains available to confirm details. If an employee reports a suspicion during the campaign, the support contact responds quickly. The campaign may be stopped early if the support plan indicates that harm is occurring. The decision is recorded with a time and a name.

### Handling reports to authorities

An employee may report a suspicious message to a regulator or a law enforcement body before the client can explain it. The tester and client should be prepared for this. The authorization includes a contact who can confirm the test to an external party. The tester supplies a short statement with the authorization identifier and the date. This prevents a minor test from becoming a formal complaint.

---

## Review and Improvement

After the campaign, the tester reviews the authorization against the actual events. Did the target list match? Was any data collected beyond the limits? Did the stop condition work? Was the support contact reachable? The answers are recorded. The results feed the next campaign plan and the awareness program.

A common improvement is to reduce data collection further. Many programs find that click counts answer the business question without any need for form data. Another improvement is to widen the pre-launch review to include a sample message read by a person outside the test team. A fresh reader often spots an unintended claim or identity.

### Lessons for the lab

A lab can model a full campaign with fictional staff and local mail accounts. Assign roles, write the authorization, prepare the support statement, and run the exercise. Then review it as if a real employee had been distressed. This practice builds the judgment needed for client work without any risk to real people.

---

## Worked Scenarios

### Scenario one: the general permission

A client's penetration test authorization says testing is permitted. The tester proposes a phishing campaign. The authorization does not mention people or email. The tester refuses and requests a separate document. This is the correct handling of a common request.

### Scenario two: the password capture

A simulated landing page includes a password field and stores submitted values. The tester redesigns it to record only that a submission occurred and discards the value. The authorization is updated to state that no passwords are collected. This protects both employees and the test team.

### Scenario three: the provider rule

A client wants a phishing campaign sent through a cloud mail service. The provider requires a simulated event form. The tester submits it two weeks ahead and waits for approval. The campaign starts only after approval. The client's permission alone is not enough.

### Scenario four: the distressed employee

An employee who received the test message calls human resources in distress. The support contact follows the prepared statement and confirms the test quickly. The tester ends the campaign early because the support plan indicates a need. The event is recorded and reviewed.

---

## Five Depth Levels Applied to Social Engineering

1. Fundamentals. Social engineering targets people and needs separate written authorization.
2. Core theory. Consent, privacy, human harm, and provider rules shape the boundary.
3. Technical internals. Authorization names technique, targets, message, infrastructure, data, metrics, and stop conditions.
4. Practical implementation. Verify notices, submit provider forms, minimize data, launch within limits, and debrief.
5. Advanced practice. Programs maintain annual notices, pre-approved templates, aggregate metrics, and formal debrief processes.

---

## Practical Implementation in an Authorized Lab

### Exercise: design a lab campaign on paper

1. Create a fictional organization with five simulated staff names. Do not use real people.
2. Write a separate authorization naming the technique, the group, and the message theme.
3. Write the data collection limits. Choose only click and submission counts.
4. Write a stop condition, such as two submissions or a named instructor saying stop.
5. Write a support statement that could be shared with the simulated staff.
6. Create a local landing page in the lab that records no personal data.
7. Send the simulated message only to local mail accounts inside the lab.
8. Record the results in aggregate form.
9. Delete the local mail accounts and the landing page records at the end.

### Illustrative data record

The following is fictional and contains no real data.

```json
{
  "campaign": "LAB-PHISH-001",
  "recipient_count": 5,
  "delivered": 5,
  "clicked": 2,
  "submitted": 1,
  "passwords_collected": 0,
  "stop_condition": "two submissions",
  "classification": "amber"
}
```

The record contains only aggregate numbers. The zero value for passwords collected is deliberate and should appear in every campaign record. The classification field uses a FIRST TLP label. A common error is adding names to the record. Keep the data minimal.

### Troubleshooting

- A message is sent to a real address. Stop immediately, notify the contact, and record the event.
- A landing page stores more than allowed. Take it offline and delete the extra data.
- A provider has not approved the campaign. Do not send anything.
- An employee becomes distressed. Invoke the support plan and consider an early stop.
- A message includes an unapproved identity or claim. Withdraw it and get approval.

---

## Advanced Practice: Awareness Programs

Mature organizations run social engineering as part of a security awareness program. Staff receive a general notice at onboarding and an annual reminder. Test templates are pre-approved. Target groups are selected by a governance group rather than the tester. Metrics are reported as trends rather than as individual scores. The program defines how results are used, and it prohibits disciplinary action based solely on a single test.

This model improves consent and reduces harm. It also produces better data, because employees are less likely to report a test out of fear. The tester works within the program rather than designing ad hoc campaigns. Provider relationships are managed centrally, with approved accounts and standing simulated event arrangements where available.

### Measuring defense

The client's security team learns whether mail filters blocked the messages and whether staff reported them. The tester records which alerts fired. The test must not disable monitoring. Detection and remediation remain part of the exercise. [[Incident-Handling-During-Testing]] covers the response path.

---

## Review and Improvement

After the campaign, review the authorization against what happened. Did the target list match the document? Was any data collected beyond the limits? Did the support plan work? Did the stop condition trigger correctly? The answers feed the next campaign design. A mismatch between the document and the actual list is a deviation that must be reported.

### Lessons for the lab

A paper exercise in a lab teaches the governance side without any risk to real people. Assign roles for client, tester, support contact, and provider. Practice refusing a campaign that lacks one of the required elements. Then practice the support conversation with a fictional employee. This builds the human judgment that technical controls cannot replace.

---

## Common Mistakes and Misconceptions

- Treating a general test authorization as permission to phish staff.
- Collecting passwords or names when aggregate counts would answer the question.
- Skipping provider approval for simulated events.
- Targeting people outside the approved group.
- Using real executive identities without written consent.
- Failing to provide a support contact during the campaign.
- Reporting results in a way that identifies and punishes individuals.
- Keeping collected data after the destruction date.
- Assuming that a lab exercise with fictional names teaches nothing about governance.
- Using a message that implies a real consequences for the recipient.

---

## Summary

Social engineering requires separate written authorization because it targets people. The document names the technique, target group, message, infrastructure, data limits, metrics, and stop conditions. Confirm employee notice, check provider rules, minimize data, and prepare a support plan. Use aggregate reporting and destroy records on schedule. Related rules are in [[Physical-Testing-Authorization]] and [[Data-Handling-and-Privacy]]. A campaign that respects these controls measures human risk without harming the people who are measured. Debriefing and aggregate reporting are part of the test, not optional extras.

## Related Notes

- [[Physical-Testing-Authorization]]
- [[Data-Handling-and-Privacy]]
- [[Credential-Handling]]
- [[Communication-and-Escalation]]
- [[Emergency-Stop-Procedures]]

## References

- [AWS Customer Support Policy for Penetration Testing](https://aws.amazon.com/security/penetration-testing/) — Amazon Web Services. Accessed 2026-11-26.
- [Microsoft Security Testing Rules of Engagement](https://www.microsoft.com/en-us/msrc/pentest-rules-of-engagement) — Microsoft. Accessed 2026-11-26.
- [Regulation 2016/679 — General Data Protection Regulation](https://eur-lex.europa.eu/eli/reg/2016/679/oj) — European Union. Accessed 2026-11-26.
- [Technical Guide to Information Security Testing and Assessment, NIST SP 800-115](https://csrc.nist.gov/pubs/sp/800/115/final) — NIST. September 2008. Accessed 2026-11-26.
- [Traffic Light Protocol version 2.0](https://www.first.org/tlp/) — FIRST. August 2022. Accessed 2026-11-26.
- [Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/) — OWASP. Version 4.2. Accessed 2026-11-26.
