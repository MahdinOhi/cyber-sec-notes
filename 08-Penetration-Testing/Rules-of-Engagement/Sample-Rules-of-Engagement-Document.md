---
title: Sample Rules of Engagement Document
aliases:
  - Example ROE Document
  - Annotated ROE Sample
tags:
  - penetration-testing
  - rules-of-engagement
  - template
  - example
type: concept
category: Core Rules of Engagement
difficulty: intermediate
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# Sample Rules of Engagement Document

> [!info]+ Key idea
>
> This note shows a complete rules of engagement document with annotations that explain each section. The example is entirely fictional, uses reserved addresses, and contains no real private data.

> [!warning]+ Authorization boundary
>
> The sample is for learning only. It is not permission to test anything. Use the reusable form in [[Rules-of-Engagement-Template]] and fill it with your own authorized details.

---

## How to Read This Note

A rules document works when every section is specific enough to check. This note presents an annotated example. The first part explains how the sample is organized. The second part contains the sample text itself. The third part explains what a reviewer should look for.

The sample uses reserved values. Addresses come from `192.168.56.0/24`, a private range defined in RFC 1918. Hostnames use the `.test` suffix reserved by RFC 2606. Names, dates, and identifiers are invented. No real organization, person, or system is represented. The sample is a teaching artifact, not a contract.

The document below is a learning sample. A real engagement needs a signed authorization letter, a scope annex, and a contact sheet in addition to this document. [[Authorization-Letter-Template]], [[Scope-Definition-Template]], and [[Emergency-Contact-List-Template]] provide those forms.

---

## Structure of a Complete Document

A mature rules document contains the following sections in a logical order.

1. Document control, including version, dates, and approvals.
2. Parties and authority.
3. Objectives of the assessment.
4. Scope and exclusions.
5. Test window and scheduling.
6. Allowed activities and limits.
7. Prohibited activities.
8. Special authorization categories.
9. Third party and provider rules.
10. Data, credential, and evidence handling.
11. Communication and escalation.
12. Emergency stop and incident handling.
13. Deliverables and cleanup.
14. Signatures.

The order is not arbitrary. It moves from identity and permission, through boundaries, into operations, and ends with closure. A tester who reads the document in order understands the engagement before acting. A reader who jumps to the tools section misses the limits that govern it.

---

## The Sample Document

The following text is a fictional example. It contains no real private data.

```text
DOCUMENT CONTROL
Document: Lab Rules of Engagement
Identifier: LAB-ROE-2026-001
Version: 2.1
Status: Approved
Issued: 2026-11-26
Effective from: 2026-11-28
Effective to: 2026-12-05
Supersedes: version 2.0 dated 2026-11-20
Classification: TLP:AMBER

PARTIES AND AUTHORITY
Client organization: Fictional Lab Organization
Testing organization: Fictional Security Training Team
Authorized signatory for client: Named lab owner, role confirmed
Test lead: Named training instructor
Authorized testers: Two named lab participants
Authority note: Technical access does not grant permission to test.
                 Any expansion requires a written change request.

OBJECTIVES
The purpose of this assessment is to practice the rules of engagement
process in an isolated lab. The exercise validates that the tester can
define scope, respect windows and limits, capture minimal evidence, and
respond correctly to a stop condition. No production system is involved.

SCOPE AND EXCLUSIONS
Included networks:
  192.168.56.10/32  lab-web
  192.168.56.20/32  lab-client
Included applications:
  https://lab.example.test/  base path only
Excluded:
  192.168.56.1 host interface
  All other addresses in 192.168.56.0/24
  Any address outside 192.168.56.0/24
  Any subdomain not listed above
  Any management interface
Override rule: an exclusion takes precedence over an inclusion.
Discovery rule: a newly discovered asset is recorded but not tested
                 until this document is amended in writing.

TEST WINDOW AND SCHEDULING
Dates: 2026-11-28 through 2026-12-05
Daily hours: 09:00 to 12:00 local time
Time zone: Europe/London, all logs in UTC with local equivalent
Blackout: 2026-12-01, full day
Cutoff: all tools stop by 11:45 to allow clean shutdown
Extension: requires written amendment before the current window ends

ALLOWED ACTIVITIES AND LIMITS
Passive DNS and certificate observation for the listed domain
TCP service version scanning at no more than 100 packets per second
Web path enumeration at no more than 20 requests per second
Authenticated application testing with the two supplied test accounts
Controlled validation of the documented lab weakness on a restored snapshot
Evidence capture under the limits in the data section below

PROHIBITED ACTIVITIES
Denial of service, distributed denial of service, and simulated denial of service
Port flooding, protocol flooding, and request flooding
Destructive payloads and any change to data outside the restored snapshot
Credential harvesting, password cracking, and credential reuse
Social engineering and physical testing under this document
Testing of third parties, providers, or other tenants
Log deletion, monitoring evasion, and hiding test activity
Any activity not explicitly listed as allowed

SPECIAL AUTHORIZATION CATEGORIES
Social engineering: not authorized under this document
Physical testing: not authorized under this document
Availability testing: not authorized under this document
Each category requires a separate written authorization before work starts.

THIRD PARTY AND PROVIDER RULES
The lab is isolated and no external provider is involved.
No traffic may leave the lab network.
If a provider rule becomes relevant, testing stops until the rule is reviewed.

DATA, CREDENTIAL, AND EVIDENCE HANDLING
Collection: capture only what supports a finding
Excluded from capture: personal data, passwords, tokens, and private keys
Test accounts: stored in the approved vault, rotated after the exercise
Evidence labels: FIRST TLP version 2.0, amber by default
Storage: approved encrypted local folder
Transfer: agreed local channel only, no personal accounts
Retention: until 2026-12-26, then delete and record the destruction
Accidental collection: stop, delete excess, notify the contact, record the event

COMMUNICATION AND ESCALATION
Primary contact: named lab coordinator
Deputy: named lab instructor
Routine updates: start and end of each session
Immediate issues: phone call followed by written note within 15 minutes
Expected response: within 10 minutes during the window
Escalation: tester to technical contact to test lead
If no contact is reachable within 10 minutes, testing stops.

EMERGENCY STOP AND INCIDENT HANDLING
Stop conditions:
  Service becomes unavailable or response time exceeds three seconds
  Any contact requests a stop
  Any tool contacts an out of scope address
  Any personal data or credential is collected beyond the limits
  Any provider or third party reports an issue
Stop authority: any named tester or contact may invoke a stop
Stop sequence: stop tools, verify processes, preserve logs, record time,
               notify contact, send written summary
Resume: written instruction from the test lead only
Incident: hand evidence to the lab owner, do not investigate independently

DELIVERABLES AND CLEANUP
Deliverables: activity log, evidence log, short findings note
Cleanup: remove all test files, restore snapshots, disable test accounts
Handover: list of artifacts with labels and destruction dates
Confirmation: test lead signs that cleanup is complete

SIGNATURES
Client signatory: ____________________ date: __________
Test lead:         ____________________ date: __________
```

---

## Annotated Explanation

Each section of the sample does a specific job. The annotations below explain why.

### Document control

The identifier, version, status, and dates make the document retrievable and current. The supersedes field preserves the history. The classification label tells readers how to handle it. FIRST Traffic Light Protocol version 2.0 requires the label to appear before the information. The sample uses amber because it contains internal technical detail. A recipient who wants to share it further must obtain permission from the source. The label follows the document into every copy.

### Parties and authority

Naming the signatory and the testers prevents ambiguity. The authority note states that technical access is not permission. That sentence is one of the most important lines in the whole document. [[Technical-Access-vs-Authorization]] explains the reason in depth.

### Objectives

The objective explains why the test exists. A tester who understands the objective can make good judgments when a detail is unclear. The sample objective is educational because this is a lab. A client engagement would state a business objective. The objective guides decisions when a detail in the document is silent.

### Scope and exclusions

Assets use CIDR notation and exact hostnames. Exclusions repeat the same precision. The override rule and discovery rule close two common gaps. [[Scope-Definition]] explains how to build the list.

### Test window and scheduling

The window names dates, hours, a time zone, a blackout, and a cutoff. The cutoff is earlier than the window end so that shutdown is clean. [[Testing-Windows-and-Scheduling]] covers the details. A cutoff that is earlier than the window end is a small but useful safety margin.

### Allowed activities and limits

Each technique has a named intensity limit. A tester can configure a tool to match the rule. [[Allowed-and-Prohibited-Activities]] explains the matrix approach.

### Prohibited activities

The list names the common dangers and ends with a catch all. The catch all closes the gap between named techniques. [[Denial-of-Service-Restrictions]] explains why availability techniques are treated strictly.

### Special authorization categories

The sample explicitly excludes social engineering, physical testing, and availability testing. [[Social-Engineering-Authorization]] and [[Physical-Testing-Authorization]] explain the separate documents those activities require.

### Third party and provider rules

The lab is isolated, so the section is short. A client engagement would name providers, list allowed services, and record policy dates. [[Cloud-Provider-Restrictions]] covers the details.

### Data, credential, and evidence handling

The section states what may be collected, how it is labeled, where it is stored, and when it is destroyed. [[Data-Handling-and-Privacy]], [[Credential-Handling]], and [[Evidence-Management-ROE]] cover each part.

### Communication and escalation

The section names contacts by role, sets response times, and states what happens when nobody answers. [[Communication-and-Escalation]] explains the escalation path.

### Emergency stop and incident handling

The stop conditions are concrete. The authority is broad. The sequence is ordered. Resumption requires written instruction. [[Emergency-Stop-Procedures]] and [[Incident-Handling-During-Testing]] cover the process. A stop condition that cannot be observed is not a condition at all.

### Deliverables and cleanup

The engagement ends with artifacts, restoration, and confirmation. [[Rules-of-Engagement-Documentation]] covers the record set. A test that leaves no record is indistinguishable from an unauthorized activity.

---

## Why the Sample Is Written This Way

Each line in the sample is there for a reason. Understanding the reason helps a tester adapt the form without losing its protective value.

### Short sentences and active voice

The sample uses short direct sentences. A rule that takes three clauses to parse is hard to follow under pressure. The phrase any contact requests a stop is clearer than a long conditional sentence. Standard language guidance for technical writing recommends one idea per sentence and active voice. This helps a reader who is tired or stressed. [[Communication-and-Escalation]] uses the same approach for messages.

### Numbers wherever possible

A numeric limit is checkable. No more than 100 packets per second can be compared with a tool setting. Be careful cannot. A time zone named Europe/London can be converted. Local time cannot. The sample uses numbers for rates, times, dates, and response expectations. [[Testing-Windows-and-Scheduling]] explains why.

### Exclusions before permissions

The sample lists exclusions immediately after inclusions and states that exclusions win. This order is deliberate. A reader who sees the exclusions first is less likely to assume that a discovered asset is included. [[In-Scope-and-Out-of-Scope-Assets]] covers the classification method.

### Catch all prohibition

The prohibited list ends with any activity not explicitly listed as allowed. Without that sentence, a new technique would sit in a gap. A tester could argue that a technique is permitted because it is not forbidden. The catch all removes the argument. [[Allowed-and-Prohibited-Activities]] explains the logic.

### Separate authorization categories

The sample excludes social engineering, physical testing, and availability testing by name. A general permission cannot cover these categories because they involve people, premises, or availability risk. [[Social-Engineering-Authorization]], [[Physical-Testing-Authorization]], and [[Denial-of-Service-Restrictions]] explain the separate documents.

### Data rules before tools

The sample states data limits before a tester captures anything. This order matters because evidence collection is an activity with boundaries. A tester who configures a proxy before reading the data rules may capture more than allowed. The order of the document mirrors the order of the work. [[Data-Handling-and-Privacy]] covers the legal reasons.

### Stop and resume asymmetry

The sample lets any named person invoke a stop but requires the test lead to authorize resumption. Stopping is always safe. Continuing needs authority. This asymmetry appears in [[Emergency-Stop-Procedures]].

---

## Adapting the Sample to a Client Engagement

A lab sample is simple because the owner and tester share a single environment. A client engagement adds several layers.

### Ownership layers

A client may own an application but not the server. The server may sit in a cloud tenancy governed by a provider. The domain may be registered through a registrar. The sample statement no external provider is involved must be replaced with a provider section naming each service, the policy URL, the date checked, and any approval identifier. [[Third-Party-Infrastructure]] and [[Cloud-Provider-Restrictions]] cover the analysis.

### Legal and regulatory statements

A client document should name the jurisdictions considered. It should state which privacy or sector rules affect the data. It should record who made the legal decision. The sample omits this because a lab has no such complexity. [[Authorization-and-Written-Permission]] covers the legal basis. [[Data-Handling-and-Privacy]] covers privacy. The sample deliberately leaves these out so that the structure stays visible.

### Communication scale

A client engagement has more contacts. The sample names a primary, a deputy, and a test lead. A real document may add a security operations liaison, a legal contact, a privacy contact, a provider contact, and an incident commander. The sample structure scales because each role is named rather than implied. [[Communication-and-Escalation]] explains the escalation ladder. Each added role needs a backup so that the chain does not break at one absence.

### Evidence volume

A lab produces a handful of artifacts. A client engagement produces many. The sample data rules still apply, but the storage and retention sections become operational procedures. [[Evidence-Management-ROE]] covers automation and chain of custody. A document that states these rules up front prevents a rushed decision during the test.

### Deliverables

The sample lists an activity log, an evidence log, and a short findings note. A client engagement adds a formal report, a finding set, and a presentation. Those outputs are governed by their own rules about labels and distribution. Those are covered in the reporting module at `08-Penetration-Testing/Reporting/`. The rules document states the deliverables but does not write them.

---

## A Worked Change Example

The sample document has version 2.1. Suppose the client adds a third lab host during the engagement. The tester follows a fixed process.

1. The tester records the request and the source of the request.
2. The tester completes a scope change request naming the new host.
3. The tester states the reason and the impact on the window and rate limits.
4. The client signatory approves the change in writing.
5. A new scope annex version is issued and referenced by a new rules version.
6. The tester updates the activity log header with the new versions and the time.
7. The tester regenerates the target file and reviews it against the exclusions.
8. Testing of the new host begins only after all steps are complete.

The old versions are archived. The new versions carry effective dates. A reviewer can show that the new host was tested under a current permission. [[Scope-Change-Request-Template]] provides the form, and [[Rules-of-Engagement-Documentation]] explains version control. The process is the same for a one host lab and a thousand host estate.

### What would go wrong without the process

A tester who simply adds the host to a target file has no written permission for that host. The activity log shows a target that appears in no scope version. A reviewer sees an unexplained action. If the host belongs to another tenant, the mistake becomes an incident. The small delay of a change request prevents all of these outcomes.

---

## Common Misconceptions About the Sample

- The sample is permission. It is not. It is a teaching artifact with fictional values. Every name, address, and date must be replaced before it is used for a real exercise.
- The sample is complete for every engagement. It is not. It covers a lab. A client document needs more detail.
- The sample can be edited in place. It cannot. A material change needs a new version and approval.
- The sample signatures are optional. They are not. An unsigned document is a draft.
- The sample rate limits are universal. They are not. Each engagement needs its own limits.
- The sample catch all is unnecessary. It is the clause that closes the largest gap.

---

## What a Reviewer Checks

A reviewer reads the document against a short checklist.

1. Is every identifier, date, and name present?
2. Is the document approved, not a draft?
3. Does the scope use precise technical identifiers?
4. Are exclusions explicit and does the override rule exist?
5. Is the window unambiguous, including a time zone?
6. Are activity limits numeric where possible?
7. Are prohibited activities named, with a catch all?
8. Are special categories excluded or separately authorized?
9. Are provider rules recorded with a check date?
10. Do data rules name labels, storage, transfer, retention, and destruction?
11. Are contacts named by role with a deputy and a stop path?
12. Are stop conditions concrete and resumption rules clear?
13. Is cleanup defined with a confirmation step?

A no answer means the document is not ready. The reviewer marks the clause that failed and returns the draft. A second reviewer checks the correction before approval. [[Rules-of-Engagement-Template]] provides a blank form for the next version.

---

## Annotated Clause Examples

The following short clauses show how a vague statement becomes a checkable rule. Each pair is fictional.

### Scope clause

Vague: test the lab network.
Checkable: test only `192.168.56.10/32` and `192.168.56.20/32` during the stated window. Any other address in `192.168.56.0/24` is excluded.

### Window clause

Vague: test next week during business hours.
Checkable: test from 2026-11-28 to 2026-12-05, 09:00 to 12:00 Europe/London, with 2026-12-01 as a blackout. Record all times in UTC.

### Rate clause

Vague: scan gently.
Checkable: TCP version scanning at no more than 100 packets per second and web path requests at no more than 20 per second.

### Data clause

Vague: do not collect sensitive data.
Checkable: capture only status codes, timestamps, and redacted screenshots. Do not capture passwords, tokens, personal names, or email addresses.

### Stop clause

Vague: stop if something bad happens.
Checkable: stop if a service becomes unavailable, if response time exceeds three seconds, if a tool contacts an address outside the scope, or if any named contact requests a stop.

### Resume clause

Vague: continue after the issue is fixed.
Checkable: resume only after the test lead provides written instruction with a time and any changed limits.

These pairs show the pattern. Name the condition, give a value, and state who decides. A document made of checkable clauses can be followed without interpretation.

---

## Relationship to the Templates

This sample is a teaching artifact. The reusable blank forms are in this module. [[Rules-of-Engagement-Template]] is the main document form. [[Authorization-Letter-Template]] records permission. [[Scope-Definition-Template]] records assets. [[Emergency-Contact-List-Template]] records contacts. [[Testing-Activity-Log-Template]] records actions. [[Scope-Change-Request-Template]] records amendments.

A tester uses the templates to build a document set, then checks the result against this sample. The comparison reveals missing sections. [[Rules-of-Engagement-Documentation]] explains how to version and store the set.

### Practice sequence

A useful learning sequence follows the order of this module.

1. Read [[Introduction-to-Rules-of-Engagement]] for the purpose.
2. Read [[Authorization-and-Written-Permission]] for the permission grant.
3. Read [[Scope-Definition]] and [[In-Scope-and-Out-of-Scope-Assets]] for the boundary.
4. Read [[Testing-Boundaries]] and [[Testing-Windows-and-Scheduling]] for enforcement.
5. Read [[Allowed-and-Prohibited-Activities]] for behavior.
6. Read the special authorization notes for people and premises.
7. Read the data, credential, and evidence notes for artifacts.
8. Read the communication, stop, and incident notes for operations.
9. Use this sample as the model for a lab document set.

This sequence turns the module into a practical exercise. A lab is the right place to make mistakes, because the only affected systems are your own. Repeat the exercise with a different scope each time so that the habit becomes reliable.

---

## Mermaid: Document Review Flow

The diagram shows how a reviewer moves through the sample document.

```mermaid
flowchart TD
  A["Document received"] --> B{"Control fields complete"}
  B -->|No| C["Return for correction"]
  B -->|Yes| D{"Scope and exclusions precise"}
  D -->|No| C
  D -->|Yes| E{"Window and limits checkable"}
  E -->|No| C
  E -->|Yes| F{"Data and stop rules present"}
  F -->|No| C
  F -->|Yes| G{"Signatures valid"}
  G -->|No| C
  G -->|Yes| H["Approve and store"]
```

Every negative branch returns the document for correction. A reviewer does not fill in missing fields on behalf of the parties. Only the authorized signatories can do that. A document is a record of an agreement, and an agreement cannot be invented by a reviewer.

---

## Legal and Regulatory Context

The sample illustrates a lab, so legal complexity is low. A client engagement adds jurisdiction, privacy, and sector rules. The document then names the legal frameworks reviewed and the person who confirmed them. Computer misuse law, data protection law, and provider terms all appear in the analysis. [[Authorization-and-Written-Permission]] covers the legal basis.

FIRST Traffic Light Protocol version 2.0 governs the label. The source sets it and the recipient must respect it. A reviewer who wants to share the document more widely asks the source. [[Data-Handling-and-Privacy]] explains the handling rules.

---

## Five Depth Levels in the Sample

1. Fundamentals. The sample shows a written permission with limits.
2. Core theory. It separates authority, scope, operations, and closure.
3. Technical internals. It uses CIDR notation, exact URLs, rate caps, UTC timestamps, and TLP labels.
4. Practical implementation. A tester can configure tools directly from the activity limits.
5. Advanced practice. Versioning and change control make the document usable in a program.

---

## Practical Implementation in an Authorized Lab

### Exercise: adapt the sample

1. Copy the structure into a blank document.
2. Replace every fictional value with your own lab details.
3. Use only private addresses from `192.168.56.0/24` and the `.test` suffix.
4. Set a window for one lab session.
5. Write two allowed activities with numeric limits.
6. Write three prohibited activities plus the catch all.
7. Write one stop condition and a resume rule.
8. Assign a lab contact and a deputy.
9. Sign and date the document.
10. Run the lab session against the document and record any gap you find.

### Common errors

- Leaving fictional values in a document used for a real lab.
- Omitting the time zone from the window.
- Using a rate limit the tool cannot enforce.
- Forgetting the catch all prohibition.
- Leaving the signatures blank.
- Treating the sample itself as permission.
- Copying the sample rate limits into an engagement without checking the environment.
- Skipping the reviewer checklist because the sample looks complete.

---

## Defensive Relevance and Detection

A complete document gives defenders the information they need. The window, source addresses, and contact names let them classify activity. The tester shares the relevant parts through the agreed channel. Detection and remediation remain part of the exercise. [[Incident-Handling-During-Testing]] covers the response path.

---

## Summary

This sample shows a complete rules of engagement document with fictional values. Each section has a job, and the annotations explain why. A reviewer checks the document for complete identifiers, precise scope, checkable limits, clear stop rules, and valid signatures. A document that passes the review becomes the operating control for the engagement. A document that fails the review is a draft, and a draft authorizes nothing. A tester who follows a draft has crossed the boundary before the first packet.

## Related Notes

- [[Rules-of-Engagement-Template]]
- [[Authorization-Letter-Template]]
- [[Scope-Definition-Template]]
- [[Emergency-Contact-List-Template]]
- [[Rules-of-Engagement-Documentation]]

## References

- [Technical Guide to Information Security Testing and Assessment, NIST SP 800-115](https://csrc.nist.gov/pubs/sp/800/115/final) — NIST. September 2008. Accessed 2026-11-26.
- [Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/) — OWASP. Version 4.2. Accessed 2026-11-26.
- [Traffic Light Protocol version 2.0](https://www.first.org/tlp/) — FIRST. August 2022. Accessed 2026-11-26.
- [RFC 1918 — Address Allocation for Private Internets](https://www.rfc-editor.org/rfc/rfc1918) — IETF. Accessed 2026-11-26.
- [RFC 2606 — Reserved Top Level DNS Names](https://www.rfc-editor.org/rfc/rfc2606) — IETF. Accessed 2026-11-26.
