---
title: Acceptable Use Policy Template
module: Security Standards and Frameworks
category: Security Compliance
difficulty: beginner
tags:
  - template
  - policy
  - acceptable-use
  - user-behavior
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - NIST SP 800-53 Rev. 5
  - CIS Controls v8.1
  - NIST Cybersecurity Framework 2.0
---

# Acceptable Use Policy Template

> [!info]+ Key idea
>
> An acceptable use policy tells people how they may use organizational systems, data, and devices. It sets boundaries for behavior, explains monitoring, and links breaches to enforcement without trying to list every bad action.

## Purpose of this policy

An acceptable use policy, often shortened to AUP, translates security and legal expectations into rules that every user can understand. It sits under the information security policy in [[11-Information-Security-Policy-Template]] and supports the access and password policies in [[12-Access-Control-Policy-Template]] and [[13-Password-Policy-Template]].

The policy has two audiences. Users need to know what is allowed, what is not, and what happens when they are unsure. The organization needs a document it can point to when behavior causes harm or breaks a duty to a customer or regulator. A clear AUP makes both conversations easier.

A common failure is to write an exhaustive list of forbidden actions. Technology and work patterns change faster than such a list. State general principles, give a few concrete examples, and require users to ask when in doubt. This is more durable and easier to enforce fairly.

> [!note]+ Scope of behavior
>
> The policy covers use of organizational systems and data, including personal devices used for work. It does not attempt to control a person's private life. State that boundary clearly to keep the policy reasonable and enforceable.

## Scope and applicability

The policy applies to all staff, contractors, suppliers, and anyone else given access to organizational systems or information. It covers systems owned by the organization and personal devices used to access organizational data. It covers use during working hours and outside them when the systems or data are involved.

State that the policy applies to both local and remote use, and to cloud services accessed with organizational accounts. Include messaging and collaboration tools where company information can appear. A user who shares a customer list in a personal chat is using organizational data and is in scope.

Exclusions should be narrow and stated. Personal use of a work device may be allowed within limits, such as not interfering with work, not storing sensitive data, and not exposing the organization to legal risk. If personal use is not allowed, say so plainly.

## Authority and references

Authority comes from the information security policy and from legal obligations such as data protection law and employment rules. [[03-Legal-Regulatory-and-Contractual-Requirements]] explains how obligations are identified. The policy should reference the legal register and require legal review of any clause about monitoring or private devices.

Supporting references include NIST SP 800-53 Rev. 5 for system use rules, CIS Controls v8.1 for data protection and training, and the organization's data classification policy in [[16-Data-Classification-Policy-Template]]. Do not reproduce standard text. Explain rules in original words.

## Roles and responsibilities

| Role | Responsibility |
|---|---|
| CISO | Owns the policy and approves changes |
| Legal counsel | Reviews monitoring and privacy wording |
| Human resources | Owns the disciplinary process and communicates consequences |
| Managers | Reinforce the rules and handle questions |
| Users | Follow the policy and report suspected misuse |
| Security team | Monitors for misuse under an approved notice |
| Internal audit | Tests awareness and sampled behavior |

Users are not merely subjects of the policy. They are the control that notices a suspicious message, a lost device, or a colleague's unsafe practice. The policy should encourage reporting and state how to do it.

## Core rules

The rules should be grouped so a reader can find them quickly. Common groups are use of systems, handling of information, devices and networks, internet and email, software, and reporting.

General principles include: use systems only for authorized work, protect credentials, handle information according to its classification, avoid storing company data in unapproved services, and report loss or suspicious activity immediately. State that users must not attempt to bypass security controls, even to make their own work easier.

Examples help without pretending to be complete. Examples of misuse include sharing an account, disabling a security agent, sending classified data to a personal email address, installing unapproved software, and connecting an unknown device to the network. Each example should illustrate a principle already stated.

## Policy statements

1. Organizational systems and accounts shall be used only for authorized business purposes.
2. Users shall protect their credentials and shall not share accounts or authentication factors.
3. Information shall be handled according to its classification and the rules in the data classification policy.
4. Company information shall not be stored in unapproved personal accounts, devices, or cloud services.
5. Security controls shall not be disabled, bypassed, or configured around.
6. Software shall be installed only through approved channels.
7. Email, messages, and downloads shall be treated as potential threats and suspicious items shall be reported.
8. Devices shall be locked when unattended and reported lost or stolen without delay.
9. Activity on organizational systems may be monitored for security and compliance purposes, subject to the notice in this policy and applicable law.
10. Suspected misuse shall be reported through the defined channel without fear of unfair treatment.
11. Exceptions require written approval and shall be time limited.

Statement nine needs care. Monitoring must be proportionate, documented, and lawful. Legal counsel should review the wording. Users should know what is monitored and why. A hidden monitoring program damages trust and may break local law.

The reporting path is the most important route in this policy. The diagram shows how a concern reaches the people who can act on it.

```mermaid
flowchart TD
  U["User notices a concern"] --> R["Report through the defined channel"]
  R --> T["Security triages the report"]
  T --> D["Declare an incident if criteria are met"]
  T --> F["Record and close if no incident"]
  D --> C["Commander leads response"]
  C --> L["Legal checks notification duties"]
  L --> X["Communications lead issues updates"]
```

A report does not have to be correct to be useful. The first step is to record it; triage decides what happens next. The two branches both produce a record, so a reported concern never disappears without a decision. [[17-Incident-Response-Policy-Template]] describes the response path in detail.

## Full template

```text
DOCUMENT: Acceptable Use Policy
ID: POL-004
TYPE: Policy
VERSION: <major.minor>
OWNER: Chief Information Security Officer
APPROVER: <board or executive>
APPROVED DATE: <YYYY-MM-DD>
EFFECTIVE DATE: <YYYY-MM-DD>
REVIEW CYCLE: 12 months
NEXT REVIEW: <YYYY-MM-DD>
CLASSIFICATION: Internal

1. PURPOSE
   <State what the policy achieves in plain language.>

2. SCOPE
   <People, systems, devices, locations, and personal use boundary.>

3. AUTHORITY
   <Reference higher policy and legal duties.>

4. DEFINITIONS
   <Define system, information, device, monitoring, and unauthorized use.>

5. ROLES AND RESPONSIBILITIES
   <CISO, legal, human resources, managers, users, security, audit.>

6. GENERAL USE RULES
   <Authorized purpose, credential protection, classification.>

7. INFORMATION HANDLING
   <Storage, sharing, removal, and personal services.>

8. DEVICES AND NETWORKS
   <Locking, updates, personal devices, unknown devices.>

9. INTERNET, EMAIL, AND SOFTWARE
   <Approved channels, reporting, installation.>

10. MONITORING NOTICE
   <What is monitored, why, who may see it, and legal basis.>

11. REPORTING
   <Channels for suspected misuse and lost devices.>

12. EXCEPTIONS
   <Approver, fields, maximum duration.>

13. ENFORCEMENT
   <Escalation, consequences, and fairness.>

14. ACKNOWLEDGEMENT AND TRAINING
   <How users confirm they have read the policy.>

15. REVISION HISTORY
   <Version, date, author, change, approver.>
```

## Monitoring notice

The monitoring section is the most legally sensitive part of an AUP. State that activity on organizational systems may be logged and reviewed for security, incident investigation, and compliance. Name the kinds of data typically collected, such as login times, source addresses, and access records, without promising that every action is watched.

State who may access monitoring data and how long it is retained. Reference the log management standard and the privacy notice. Make clear that monitoring is not aimed at measuring personal performance. A notice that is honest about scope builds trust and avoids claims of hidden surveillance.

> [!warning]+ Get legal review before publishing
>
> Monitoring rules depend on local law and employment agreements. An AUP that authorizes monitoring beyond what is lawful creates legal risk and undermines the security program.

## Ownership, approval, version control, review, exceptions, enforcement

The CISO owns this policy because it governs system use. Human resources owns the enforcement process and legal counsel reviews the wording. The approver is usually an executive with authority over staff conduct. Approval should be recorded.

Use major dot minor versioning. A change to monitoring or enforcement is a major revision and requires fresh legal review. Review annually and after an incident caused by user behavior. Sample a few acknowledgement records during review.

Exceptions are approved in writing by the CISO and, where they involve personal devices or monitoring, legal counsel. They expire and state the compensating control. Enforcement follows the human resources process: coaching for minor or accidental issues, formal action for deliberate or repeated breaches. Apply it consistently. Inconsistent enforcement is the fastest way to lose credibility.

## A fictional example

Northwind Example Ltd issues the AUP to all staff and contractors. The policy states that company information must not be stored in personal cloud storage. An employee copies a customer list into a personal drive to work from home. A data loss alert flags the transfer. The manager discusses it with the employee, who removes the file and completes training. The event is recorded as a minor breach with coaching, because the intent was convenience rather than harm. The same quarter, another employee disables a security agent to install an unapproved tool. That is treated as a serious breach and escalated under the disciplinary process. The difference in response follows the stated enforcement section, and staff can see that the policy is applied fairly.

## Mapping and related documents

The AUP aligns with system use and awareness controls in NIST SP 800-53 Rev. 5 and with the security awareness area of CIS Controls v8.1. It references the data classification, access control, password, incident response, and vulnerability management policies. [[17-Incident-Response-Policy-Template]] covers the reporting path for suspected misuse, and [[16-Data-Classification-Policy-Template]] defines the handling rules the AUP refers to.

## Implementation checklist

1. Agree the personal use boundary with human resources and legal counsel.
2. Review the monitoring notice with legal counsel.
3. Check that each statement can be explained to a new employee.
4. Confirm the reporting channel is staffed and known.
5. Publish the policy and link related standards.
6. Collect acknowledgements and record completion.
7. Include the policy in onboarding and annual training.
8. Record approval and set the review date.

## Measuring effectiveness

Track acknowledgement completion, the number of suspected misuse reports and how quickly they were handled, repeat incidents by category, and the results of an annual awareness quiz. A rise in reporting can be a good sign: it may mean staff trust the reporting channel. Track lost device reports separately because speed matters there.

## Common mistakes and limitations

- Listing every forbidden action and missing new ones.
- Monitoring without a clear and lawful notice.
- Applying enforcement inconsistently.
- Ignoring personal devices used for work.
- Making the policy so long that nobody reads it.
- Treating the acknowledgement as proof of understanding.

An AUP cannot make people careful. It sets expectations and supports fair enforcement. Technical controls, training, and a trusted reporting culture do the rest. [[01-Governance-Risk-and-Compliance]] places these rules in the wider governance loop.

## How acceptable use policies developed

Acceptable use rules first appeared in universities and research networks, where shared computing resources needed basic rules to prevent one user from harming others. Early documents were short: do not damage the system, do not access another person's files, do not use the network for commercial purposes. As organizations connected to the internet and handled customer data, the rules expanded to cover email, web use, software installation, and data handling.

The next change came from law. Data protection and employment rules placed limits on monitoring and required organizations to tell staff what was collected. AUPs became a place to publish that notice. This is why a modern AUP has both behavior rules and a monitoring section. The two belong together: the organization can only enforce rules it can observe, and it can only observe within the boundaries the law allows.

The current trend is toward shorter policies supported by training and technical controls. A long document that nobody reads provides little protection. A short document backed by clear examples, a reporting channel, and consistent enforcement works better. When reviewing an old AUP, look for clauses that reflect technology no longer in use and remove them.

## Personal devices and remote work

Personal devices create a boundary problem. The organization does not own the device, but the device may hold company information. The AUP should state which devices may be used for work, what controls are required, and what happens if a device is lost. Common requirements include a screen lock, current updates, an approved mail client, and no local storage of classified data.

If the organization offers a bring-your-own-device program, enrollment gives it limited management rights over the work portion of the device. State this plainly and keep personal data out of scope. A user who feels the organization can see their private photos will resist enrollment; a user who understands the boundary is more cooperative. Legal counsel should review the wording.

Remote work also changes the physical environment. The AUP should remind users not to discuss confidential matters in public spaces, to lock screens when interrupted, and to secure documents at home. These are simple rules, but stating them makes them discussable in training.

## Email, messaging, and web use

Email and messaging remain the main path for phishing and accidental data sharing. The AUP should state that unexpected requests for credentials or payment are to be reported, not answered. It should warn against forwarding sensitive data to personal accounts and against opening unexpected attachments. Keep the language practical: a user can recognize an unexpected request even without knowing the latest attack trend.

Web use rules should focus on risk rather than morality. Downloading software from unapproved sources and entering company credentials into unknown sites are risky. Visiting a website for legitimate work is not. A policy that tries to judge the content of browsing creates arguments it cannot win. State the risk-based rule and let technical controls enforce it.

> [!note]+ Reporting beats blaming
>
> A user who clicks a test message and reports it immediately is doing the right thing. A user who clicks and hides it creates an incident. The AUP should make reporting safe and expected.

## Software and data handling

Software rules should require installation through approved channels. Unapproved software may carry malware, lack updates, or process company data outside the organization's controls. State that users must not install software that handles company data without approval. Include browser extensions and mobile applications, which often receive broad permissions.

Data handling rules reference the classification policy. Public information may be shared freely; internal information stays within the organization; confidential information requires approved storage and explicit permission to share. Do not repeat the full classification scheme in the AUP; reference it by ID so there is one authoritative source.

Removal rules matter at the end of a project or employment. Users should not keep copies of customer data after they no longer need it. Tie this to the leaver process and to project closure. [[15-Asset-Management-Policy-Template]] covers the asset side of that cleanup.

## Training and acknowledgement

An AUP takes effect when users understand it. Combine the policy with a short training session that uses real-looking scenarios. Ask what a user would do if a friend asked to borrow their account, if a device was lost on a train, or if a message asked for a password. Discuss the answers rather than only collecting a quiz score.

Acknowledgement records are evidence that the policy was communicated. Keep them with a date and a version reference. A user who acknowledges version 1.2 cannot later claim they did not know a rule added in version 1.3; this is why the acknowledgement must name the version.

## Records and evidence to retain

Keep the approved policy with its version and legal review record. Keep acknowledgement records with user, date, and policy version. Keep training completion and scenario results. Keep reports of suspected misuse with their handling records. Keep enforcement decisions and the reasoning, stored with restricted access because they concern individuals. Keep the annual review decision.

An examiner may ask how the organization communicates acceptable use and what happens when it is breached. These records answer the question without interviews. Sample one reported event and confirm it followed the enforcement section.

## A note on fairness and culture

Enforcement should be predictable. Two employees who commit the same breach should receive a similar response, with differences explained by intent, impact, and history. Keep a small set of precedents so managers can compare cases. Review enforcement decisions each year for consistency, with human resources leading the review. An AUP that is enforced harshly in one team and ignored in another loses credibility faster than one with strict rules.

Culture also shapes reporting. If staff fear that admitting a mistake will end their career, they will hide it. Leaders should thank people who report lost devices or suspicious messages, even when the report reveals a mistake. The policy can state that good-faith reporting will not lead to unfair treatment, but leaders must demonstrate it. [[06-Security-Governance-Structure]] explains how tone is set at the top.

## Handling exceptions and special roles

Some roles need different treatment. A security researcher may need to test systems in a lab, which would otherwise look like prohibited activity. A salesperson may need to store customer contact data on a mobile device. Handle these cases with documented role-based exceptions approved by the CISO, not with silent tolerance. The exception names the role, the permitted activity, the controls that apply, and the expiry.

A role-based exception is not a change to the policy. It is an approved deviation for a defined group. Review the list of role exceptions each year and remove those that no longer apply. Where many people in one role need the same exception, consider changing the policy or providing a tool that makes the exception unnecessary. This is how the program learns from real work instead of accumulating workarounds.

## Reviewing the policy with users

An annual review should include the people who follow the policy, not only the people who wrote it. Ask a small group of staff from different functions what they find unclear, what they ignore, and why. Users often know which rule is impossible to follow with the tools they have. That feedback is more valuable than a desk review of the wording.

Review a sample of enforcement decisions with human resources. Check that similar cases were treated similarly and that the reasoning was recorded. Where a rule is routinely breached, ask whether the rule is unrealistic or whether training failed. A rule that nobody can keep should be changed through the review process; leaving it in place invites quiet non-compliance with everything else.

Record the review with the date, participants, findings, and decisions. Where a change is made, update the version and collect fresh acknowledgements if behavior is affected. A review that produces no change should still be recorded. "Reviewed 2026-11-27, no change, user panel consulted" is evidence that the policy is alive.

## The policy for contractors and suppliers

Contractors and supplier staff need the same rules as employees, but the enforcement route differs. The contract should require adherence to the acceptable use policy and state that breaches are reported to the internal owner. Supplier staff should complete the same short training and acknowledgement as staff. Where a supplier has its own policy, compare it with the organization's and record any gap that matters.

A supplier breach of the AUP can be both a disciplinary matter for the provider and a security event for the organization. The internal owner raises it, the security team assesses the impact, and legal counsel looks at the contract. Record the outcome. Repeated breaches should trigger a supplier reassessment under [[09-Third-Party-Risk]].

Make the AUP available to external users before they receive access. A contractor who signs a contract but never sees the use rules cannot be expected to follow them. Include the policy link in onboarding instructions and record the acknowledgement with the access grant.

The policy should also state who answers questions. A named contact in security or human resources makes the difference between a user who asks and a user who guesses. Publish that contact in the onboarding material and in the policy header. A question that reveals a common misunderstanding should lead to a clarification in the next review.

## Summary

An acceptable use policy states how people may use systems and data, what monitoring occurs, and how breaches are handled. Keep it principle based, reviewed by legal counsel, acknowledged by users, and enforced consistently. Link it to the classification, access, and incident policies.

> [!success]+ Key takeaways
>
> State principles and a few examples, not an exhaustive list. Review monitoring wording with legal counsel. Collect acknowledgements and enforce consistently. Provide a trusted reporting channel.

## References

- [NIST SP 800-53 Rev. 5, Security and Privacy Controls](https://csrc.nist.gov/pubs/sp/800/53/r5/upd1/final) — National Institute of Standards and Technology. Accessed 2026-11-27.
- [CIS Controls v8.1](https://www.cisecurity.org/controls/v8-1) — Center for Internet Security. Accessed 2026-11-27.
- [NIST Cybersecurity Framework 2.0](https://www.nist.gov/cyberframework) — NIST. Accessed 2026-11-27.
- [CISA Security Awareness resources](https://www.cisa.gov/resources-tools) — Cybersecurity and Infrastructure Security Agency. Accessed 2026-11-27.
- [PCI SSC Document Library](https://www.pcisecuritystandards.org/document_library/) — PCI Security Standards Council. Accessed 2026-11-27.
- [OWASP Cheat Sheet Series](https://cheatsheetseries.owasp.org/) — OWASP Foundation. Accessed 2026-11-27.
