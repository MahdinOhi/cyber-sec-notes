---
title: Authorization and Written Permission
aliases:
  - Written Authorization
  - Permission to Test
tags:
  - penetration-testing
  - rules-of-engagement
  - authorization
  - legal
type: concept
category: Core Rules of Engagement
difficulty: beginner
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# Authorization and Written Permission

> [!info]+ Key idea
>
> Authorization is a written decision by a person with legal authority that permits a specific test of specific systems. Without it, the same commands that are a normal service become unauthorized access. A tester must verify authority, scope, and dates before any technical action.

> [!warning]+ Authorization boundary
>
> Work only in an isolated lab or on systems where you hold written permission from the owner. Technical reachability, an open port, a leaked credential, or an internal job title is not permission.

---

## Why Written Permission Comes First

Every penetration test begins with a question that has nothing to do with technology. Who has the right to say yes? A system can be reached from a keyboard, but reachability is not authority. A tester might be able to log in with a password found in a ticket. That ability proves a security weakness. It does not prove permission to use the password. The distinction between ability and permission is the foundation of professional testing.

Written permission exists because oral permission fails in three ways. First, it is hard to prove. If a dispute arises, a recorded document settles what was agreed. Second, it is easy to misinterpret. A manager who says test our network may mean a single application, while the tester may understand the entire corporate estate. Third, oral permission does not survive staff changes. The person who gave it may leave, and their successor may know nothing about it. A written document with dates and named assets removes all three problems.

The legal reason is at least as strong. Computer misuse law in most jurisdictions prohibits unauthorized access, and in some cases prohibits impairment or reconnaissance. In the United States, 18 U.S.C. Section 1030 prohibits accessing a protected computer without authorization and exceeding authorized access, and it prohibits causing damage through such access. In the United Kingdom, the Computer Misuse Act 1990 prohibits unauthorized access and unauthorized modification of data. Written permission does not guarantee legality in every situation, because a provider's terms and local law can impose additional limits. But the lack of written permission makes an offensive test very hard to defend.

---

## Fundamentals: What Authorization Means

### A precise definition

Authorization is the explicit, recorded permission granted by a person or organization with the legal right to control a system, allowing a named tester or team to perform defined security testing on defined assets during a defined period. Each phrase in that definition carries weight.

- Explicit means stated in writing, not inferred from silence or circumstance.
- Recorded means preserved in a document that both parties can retrieve later.
- Legal right to control means the granter owns the system or has been delegated authority over it.
- Named tester means the permission identifies who may act, not just that someone may act.
- Defined assets means the permission lists targets precisely.
- Defined period means the permission has a start and an end.

Remove any one of these and the permission becomes ambiguous.

### Who can grant permission

Authority usually follows ownership or formal delegation. The table below shows common cases.

| Situation | Likely authority | Caution |
|---|---|---|
| Personal lab owned by the tester | The tester | Document it anyway to practice discipline |
| Corporate application | The application owner or a delegated executive | Confirm that the owner can bind the organization |
| Cloud workload | The tenant owner plus the cloud provider | Provider policy applies above tenant permission |
| Shared hosting | The specific tenant, not the hosting operator | Scanning the host affects other tenants |
| Client system tested by a consultancy | Client signatory and the consultancy contract | Verify signatory authority and named testers |
| Third party supplier system | The supplier, not the client | The client cannot authorize tests of a supplier's estate |

The caution column matters. A project manager can often commission a test but may not have authority to permit intrusive access. A signature on a purchase order proves a business transaction, not necessarily permission to attack. When in doubt, ask for a written statement from a person whose role includes control of the asset.

### What is not permission

New testers commonly mistake several things for permission.

- A job description that mentions security. A role does not grant a right to test systems outside a defined assignment.
- An administrator account. Access credentials prove that a login works. They do not prove that intrusive testing is approved.
- A public URL. Public visibility does not grant a right to scan or exploit.
- A bug bounty page. A bounty program grants permission only within its published scope and rules.
- A prior authorization. Permission for last quarter's engagement does not cover this quarter's changed infrastructure.
- A verbal yes in a meeting. It is a useful signal, but the test starts only after the document is signed.
- Discovery of a new asset. Finding an unlisted subdomain does not add it to scope.

Each of these can feel like permission in the moment. None of them survives scrutiny.

---

## Core Theory: Authority as a Chain

Authorization works as a chain of delegated rights. At the top is a legal person, usually an organization, that controls an asset. That organization delegates operational control to a role, such as a system owner or a chief information security officer. That role signs a document that names a testing team. The team assigns individual testers. Each link must be valid. If any link is broken, the permission fails.

This chain explains why a tester should check the signatory. A document signed by an intern with no delegated authority is not authorization, even if it is written on company letterhead. It also explains why the tester's name should appear. A document addressed to a company in general terms may not cover a subcontractor who performs the work. Mature organizations maintain a register of authorized signatories and a list of approved testing vendors.

### Consent and the limits of consent

Legal systems treat consent differently, but a common principle appears. Consent must be informed, specific, and given by a person able to give it. Informed means the granter understands what will happen. Specific means the consent identifies the system and the activity. Able means the granter has the right to consent for that system.

These principles translate directly into practice. A client cannot give informed consent if the document hides aggressive techniques in vague language. A client cannot give specific consent if the scope says all systems. A client cannot give valid consent for a system owned by a supplier. The tester's duty is to make the document clear enough that informed consent is real.

### Revocation

Permission can be withdrawn. Withdrawal may be temporary, as during an emergency stop, or permanent, as when an engagement ends. A tester must recognize the signals of revocation. The clearest signal is a written notice or a phone call from a named contact. Once permission is withdrawn, testing stops. Continuing after withdrawal converts the activity into unauthorized access. [[Emergency-Stop-Procedures]] explains the stop mechanism in detail.

### Authorization versus rules of engagement

Authorization and rules of engagement are related but not identical. Authorization is the permission grant. Rules of engagement are the operating document that contains that grant plus limits and procedures. A small organization may combine them into one letter. A large engagement may have a contract, an authorization letter, a scope annex, and a rules document. The tester needs all of them. [[Rules-of-Engagement-Documentation]] explains how to keep the set consistent.

---

## Technical Internals: Anatomy of a Valid Authorization Letter

A written permission document is a technical artifact. It should be precise enough that a tester can check it against a tool configuration. The elements below appear in a mature letter.

### Required elements

1. Document identifier and version. A unique number allows everyone to reference the same text.
2. Date of issue and effective dates. Permission must have a start and end date.
3. Legal names of the authorizing organization and the testing organization.
4. Name and title of the signatory, with evidence of authority where needed.
5. Names of authorized testers and any subcontractors.
6. Reference to the scope document, including exact addresses, hostnames, applications, and APIs.
7. Statement of permitted activities and techniques.
8. Statement of prohibited activities.
9. Testing window with time zone.
10. Contact details for routine and emergency communication.
11. Data handling and classification requirements.
12. Signature, seal, or approved electronic signature.

### Identifiers and precision

Address identifiers should use CIDR notation. `192.168.56.0/24` identifies 256 addresses, of which 254 are typically usable hosts. A narrower range such as `192.168.56.10/32` identifies a single host. Hostnames should be fully qualified, for example `lab.example.test`. The suffix `.test` is reserved for documentation and testing and will never be a real public top-level domain, which makes it safe for examples. Private address ranges are defined in RFC 1918, and documentation ranges are defined in RFC 5737.

Application and API scope needs the same care. An entry such as `https://api.example.test/v1/` is clearer than `our API`. If only read methods are permitted, the letter should say so. If authenticated testing is permitted, the letter should state who provides accounts and how credentials are handled. [[Credential-Handling]] covers that subject.

### Electronic signatures and evidence

An electronic signature is acceptable when the parties recognize it and the method identifies the signer. A scanned copy of a signed document is common. The tester should retain the original and record where it was received. Evidence of authority may include a board delegation, a procurement record, or a published list of signatories. The purpose is not bureaucracy. The purpose is to show later that the permission was real.

### Verification before testing

A tester verifies the letter through a short checklist.

- Confirm the signatory name against the organization's published contacts.
- Confirm that the effective dates include today.
- Confirm that the tester's name or team is listed.
- Confirm that every target in the tool configuration appears in the scope annex.
- Confirm that no excluded target appears.
- Confirm that the technique to be used appears in the permitted list.
- Confirm that the current time is inside the window.

If any check fails, testing does not start. The tester asks for clarification in writing.

---

## Legal Frameworks That Shape Permission

A tester does not need to be a lawyer, but the tester must know which legal regimes can apply. The table below summarizes the most common ones. It is orientation, not legal advice. When a requirement is unclear, the client's legal team decides.

| Framework | Relevance to testing |
|---|---|
| Computer misuse statutes, such as 18 U.S.C. Section 1030 and the UK Computer Misuse Act 1990 | Define unauthorized access and impairment as offenses |
| General data protection law, such as the EU regulation known as GDPR | Restricts handling of personal data collected during a test |
| Sector rules for health and payment data, such as HIPAA and PCI DSS | Add duties when tested systems hold regulated data |
| Contract law | Defines what the client and supplier promised each other |
| Cloud provider terms | Set upper limits on what a tenant may do in shared infrastructure |
| employment law and internal policy | Define what staff may authorize and how personnel data is treated |

Three observations follow. First, permission from one authority does not override a higher rule. A client cannot authorize an action that the cloud provider forbids. Second, the type of data changes the obligations. Reading a configuration file that contains personal information brings privacy law into scope. Third, jurisdictions matter. A tester in one country testing a system in another may be subject to both sets of laws. The rules document should name the jurisdictions considered and the person who confirmed them.

Cross-border work deserves special care. Some countries restrict the transfer of personal data outside their borders. If a tester collects a log file containing personal data and stores it on a laptop in another country, a transfer has occurred. The data handling section of the rules must address this. [[Data-Handling-and-Privacy]] develops the subject.

### Evidence and recordkeeping

Authorization must be retained as evidence. A scanned signature, an email with a dated attachment, or a signed original all work if the document can be retrieved later. The tester records where the document is stored and who can access it. Access should be limited, because the document can reveal sensitive internal details such as addresses and contact names.

Recordkeeping also covers changes. Every amendment receives a new version number and date. Superseded versions are kept, not deleted, so that the tester can show which version was in force at a given time. This is especially important when a test causes an incident days after an action. The activity log and the versioned rules together reconstruct what was permitted.

A useful practice is to include a verification line in the test log. For each session, the tester records the document identifier, the version, and the date on which it was verified. This creates an auditable link between the permission and the work. It also exposes drift early, because the tester must consult the document at the start of every session.

---

## Special Cases: Subcontractors and Shared Control

Engagements often involve more than two parties. A consultancy may win a contract and then use a specialist subcontractor for cloud testing. A managed service provider may operate a system that the client owns. A joint venture may give two organizations shared control. In each case, the authorization chain must be extended explicitly.

For a subcontractor, the letter should name the subcontracting organization or state that named subcontractors are permitted subject to written notification. The client should receive the subcontractor's details before work begins. The subcontractor's testers must appear in a named list. If the subcontractor changes personnel mid-engagement, the new tester must be added before acting.

For a managed service, the client may own the application but the provider may control the underlying systems. Permission from the client covers the application layer. It does not cover the provider's infrastructure. Testing that crosses into the provider's layer needs the provider's permission. [[Third-Party-Infrastructure]] explains how to identify and handle that boundary.

For shared control, both owners must agree. A system that two organizations administer jointly requires permission from both. A signature from one owner is not enough. The tester records both approvals and treats either withdrawal as a full stop.

### Authorization for automated tools

Automation complicates permission because tools act without a person at the keyboard. A scanner may follow links to hosts that were never listed. A crawler may submit forms that change data. The authorization letter should state whether automated tools are permitted, which tools are pre-approved, and what the tool must do when it encounters an out-of-scope target. The safe default is to configure the tool to stay inside the scope list and to stop on discovery of an unlisted host.

A tester should validate the scope configuration of an automated tool before running it. This means checking the target file, excluding ranges, and any setting that follows links or redirects. A redirect can lead from an in-scope host to an out-of-scope host. The tool must be configured not to follow such redirects, or the engagement must explicitly permit it. This is a technical detail with legal consequences, and it belongs in the authorization discussion.

---

## Mermaid: The Authorization Decision

The diagram below shows the decision path a tester follows before technical work. The loop at the bottom continues for every phase, because permission is checked repeatedly rather than once.

```mermaid
flowchart TD
  A["Test request"] --> B{"Written letter exists"}
  B -->|No| C["Stop and request written permission"]
  B -->|Yes| D{"Signatory has authority"}
  D -->|No| E["Stop and ask for valid signatory"]
  D -->|Yes| F{"Tester name listed"}
  F -->|No| G["Stop and request name addition"]
  F -->|Yes| H{"Targets match scope annex"}
  H -->|No| I["Stop and request scope change"]
  H -->|Yes| J["Check window and technique"]
  J --> K["Begin testing"]
  K --> L{"New asset or technique needed"}
  L -->|Yes| M["Request written change before acting"]
  M --> K
  L -->|No| N["Continue and log activity"]
```

The important feature of this flow is that every negative answer leads to a stop, not to an assumption. A tester never proceeds on the basis that permission probably exists. The loop for a new asset or technique is where many incidents begin. Discovery often reveals something interesting that is just outside the written scope. The correct action is to stop and request a change before touching it. [[Scope-Change-Request-Template]] supplies the form.

---

## Five Depth Levels Applied to Authorization

1. Fundamentals. Authorization is written permission from someone with the right to give it. It matters because the same action is lawful testing with it and unauthorized access without it.
2. Core theory. Permission is a chain of delegated rights that must be valid at each link. Consent must be informed, specific, and given by a person able to consent. Revocation ends permission immediately.
3. Technical internals. A letter carries identifiers, dates, names, scope references, technique lists, contacts, and signatures. Each field is checked against a tool configuration.
4. Practical implementation. The tester verifies the letter, checks each target and technique, logs the checks, and stops when a check fails. A lab exercise can practice the same discipline.
5. Advanced practice. Programs use standing authorization with pre-approved signatories, version-controlled scope annexes, automated verification, and integration with change management. Authorization is reviewed whenever assets or staff change.

---

## Practical Implementation in an Authorized Lab

The exercise below uses a personal lab so that no external system is involved. The owner and tester are the same person, which is exactly why a written record still matters. It forces explicit decisions.

### Exercise: create and verify a lab authorization

1. Write a document identifier, such as `LAB-AUTH-2026-001`.
2. State the effective dates, for example 2026-11-26 through 2026-12-26.
3. Name the owner and the tester.
4. List the in-scope assets using CIDR notation and hostnames.
5. List excluded assets, including the host machine and network infrastructure.
6. State permitted techniques, such as service enumeration and configured vulnerability checks.
7. State prohibited techniques, including denial of service and destructive payloads.
8. State the testing window and time zone.
9. Sign and date the document.
10. Verify the document with the checklist above before each session.

### Illustrative lab authorization text

The following text is a fictional example with no real private data. It demonstrates structure only.

```text
Document: LAB-AUTH-2026-001 version 1.0
Issued: 2026-11-26
Effective: 2026-11-26 through 2026-12-26
Owner: Lab owner
Tester: Lab owner
In scope: 192.168.56.10/32 host lab-web, 192.168.56.20/32 host lab-client
Excluded: 192.168.56.1 host interface, all addresses outside the lab
Permitted: service enumeration, version checks, configured vulnerability checks
Prohibited: denial of service, destructive payloads, external traffic
Window: Saturday 09:00 to 12:00 local time
Signature: Lab owner
```

### Verification with a small script

A script can check that a target list contains only in-scope addresses. The example below is illustrative and has not been executed in this environment. Validation label: NOT_TESTED.

```python
from ipaddress import ip_address, ip_network

SCOPE = [ip_network("192.168.56.10/32"), ip_network("192.168.56.20/32")]
TARGETS = ["192.168.56.10", "192.168.56.20"]

for target in TARGETS:
    address = ip_address(target)
    allowed = any(address in network for network in SCOPE)
    print(target, "IN SCOPE" if allowed else "OUT OF SCOPE")
```

The script uses the Python standard library only. The `ip_network` object represents an address range, and the membership test checks whether an address belongs to it. Expected output is one line per target with the words IN SCOPE. If a target is outside the listed networks, the script prints OUT OF SCOPE and the tester must remove it. Common errors include malformed addresses, which raise a value error, and accidental use of a public address, which will be reported as out of scope. The defensive relevance is straightforward: an automated check prevents a manual mistake that could affect a third party.

### Troubleshooting authorization problems

- The signatory is unknown. Ask the client to identify the delegated authority and provide a signed statement.
- The document names a company but not the tester. Request an amendment that names the team or individual.
- The scope annex is missing. Do not test until the exact assets are listed.
- The dates have expired. Request a renewal before resuming.
- Permission was withdrawn by phone. Record the time and the name of the contact, stop all tools, and await written instruction.

---

## Advanced Practice: Authorization at Scale

Large engagements involve several layers of authorization. A global organization may have a central security team, regional operating companies, and local legal requirements. A test that crosses regions may need permission in each. The tester builds an authorization matrix that maps assets to the document that covers them. Any asset without a matching document is excluded by default.

Procurement adds another layer. A statement of work defines commercial terms, while the authorization letter defines technical permission. These documents can drift. If the statement of work expands the test but the letter does not, the tester must treat the letter as controlling until it is amended. Conversely, a broad letter should not be read as overriding explicit prohibitions in the statement of work.

Continuous testing programs use standing authorization. A yearly document covers recurring windows, and each window is confirmed by a short scheduling note. This reduces delay but increases the need for review. Assets change constantly. A standing document should require a monthly reconciliation of the asset list and an annual full review. Automation can flag targets that appear in tool configurations but not in the current scope annex.

Legal review is not a one-time event. New regulations, new jurisdictions, or a change in the type of data handled can change the analysis. For example, testing an application that processes health data or payment card data may trigger sector rules in addition to general computer misuse law. [[Data-Handling-and-Privacy]] examines those obligations.

---

## Defensive Relevance and Detection

Authorization is also a defensive control. When defenders know which source addresses, windows, and techniques are approved, they can recognize authorized traffic and avoid false escalations. The testing team should provide this information through the communication plan, not through the traffic itself. Attackers do not announce themselves, and a tester should never rely on stealth to avoid detection.

A useful exercise is to ask the client's security operations center whether it detected the test, how long detection took, and whether the alert was escalated. This turns authorization into measurable defensive value. The tester must never disable logging or evade monitoring to make the exercise quieter. Doing so destroys the measurement and may breach the rules. [[Communication-and-Escalation]] covers the contact structure that makes this coordination possible.

---

## Common Mistakes and Misconceptions

- Treating a signed contract as permission to test every asset the client owns.
- Assuming that an internal email approving a test is equivalent to a signed authorization letter.
- Forgetting to check effective dates before the first tool run.
- Allowing a subcontractor to test without being named in the permission.
- Continuing after a verbal stop instruction while waiting for written confirmation. Stop first, then clarify.
- Treating a public bug bounty page as unlimited permission. It has its own scope and rules.
- Using a personal admin credential found during testing without explicit permission to use it.

---

## Summary

Written authorization is the first control in penetration testing. It must come from a person with authority, name the testers, list the assets, state the techniques, set the dates, and be preserved as evidence. Permission is a chain of delegated rights and can be revoked at any time. The tester checks it before every phase and stops whenever a check fails. Technical ability never substitutes for permission, and discovery never expands scope by itself. The reusable form is in [[Authorization-Letter-Template]].

## Related Notes

- [[Introduction-to-Rules-of-Engagement]]
- [[Technical-Access-vs-Authorization]]
- [[Scope-Definition]]
- [[Emergency-Stop-Procedures]]
- [[Authorization-Letter-Template]]

## References

- [Technical Guide to Information Security Testing and Assessment, NIST SP 800-115](https://csrc.nist.gov/pubs/sp/800/115/final) — NIST. September 2008. Accessed 2026-11-26.
- [18 U.S.C. Section 1030 — Computer Fraud and Abuse Act](https://www.law.cornell.edu/uscode/text/18/1030) — Cornell LII. Accessed 2026-11-26.
- [Computer Misuse Act 1990](https://www.legislation.gov.uk/ukpga/1990/18/contents) — UK Legislation. Accessed 2026-11-26.
- [Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/) — OWASP. Version 4.2. Accessed 2026-11-26.
- [Traffic Light Protocol version 2.0](https://www.first.org/tlp/) — FIRST. August 2022. Accessed 2026-11-26.
- [RFC 1918 — Address Allocation for Private Internets](https://www.rfc-editor.org/rfc/rfc1918) — IETF. Accessed 2026-11-26.
- [RFC 5737 — IPv4 Address Blocks Reserved for Documentation](https://www.rfc-editor.org/rfc/rfc5737) — IETF. Accessed 2026-11-26.
