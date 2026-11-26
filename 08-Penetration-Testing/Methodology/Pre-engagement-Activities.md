---
title: Pre-engagement Activities
aliases:
  - Pre-engagement
  - Engagement Planning
tags:
  - penetration-testing
  - methodology
  - lifecycle
type: concept
status: reviewed
created: 2026-11-26
updated: 2026-11-26
category: Methodology
difficulty: intermediate
---

# Pre-engagement Activities

> [!info]+ Key idea
>
> Pre-engagement is the phase before any technical work. It confirms authority, clarifies goals, defines deliverables, and assigns responsibilities. Done well, it prevents scope disputes, legal problems, and wasted effort.

> [!warning]+ Authorization boundary
>
> Do not collect target information, scan, or connect to a system during pre-engagement unless the activity itself is authorized. Even passive reconnaissance needs permission if it goes beyond public information the client has approved.

---

## 1. Why pre-engagement exists

Pre-engagement exists because a penetration test is a professional service with legal and operational consequences. Before touching a system, the tester and client must agree on who is authorized, what will be tested, when, and with what limits.

Skipping this phase creates predictable failures. A tester may scan a system owned by a third party. A client may expect a full network test while the tester plans a web-only test. A critical finding may be discovered on a Friday with no emergency contact available.

Pre-engagement also sets the goal. A test driven by compliance differs from one driven by a suspected breach or a new product launch. The goal shapes scope, methods, and reporting.

> [!note+] Scope of this note
>
> This note explains pre-engagement as a lifecycle phase. The detailed rules of engagement, authorization letters, and templates belong to Module 02 (`Rules-of-Engagement/`). This note links to that work rather than duplicating it.

---

## 2. Activities in pre-engagement

A typical pre-engagement includes the following activities:

1. Receive the request and identify the client.
2. Confirm that the client has authority over the target.
3. Define the objective and success criteria.
4. Determine the test type: box model, position, and target.
5. Draft the scope and exclusions.
6. Agree on rules, windows, and contacts.
7. Confirm legal and regulatory requirements.
8. Define deliverables and a schedule.
9. Assign personnel and confirm their clearance.
10. Sign the authorization and rules of engagement.

Each activity produces a record. The collection of records forms the engagement file.

```mermaid
flowchart TD
  A["Client request"] --> B["Verify authority"]
  B --> C["Clarify objective"]
  C --> D["Choose test type"]
  D --> E["Draft scope and exclusions"]
  E --> F["Agree rules and contacts"]
  F --> G["Check legal duties"]
  G --> H["Agree deliverables and schedule"]
  H --> I["Sign authorization"]
```

The diagram shows that authority is verified early. If authority cannot be confirmed, the engagement stops.

---

## 3. Inputs, outputs, and decision points

Inputs:

- A client request, often informal at first.
- A proposed target list.
- Known constraints such as maintenance windows.
- Applicable laws and contracts.

Outputs:

- A signed authorization.
- A draft scope and rules of engagement.
- A statement of objectives and success criteria.
- A delivery schedule and contact list.

Decision points:

- Does the client own or control every in-scope asset?
- Is the requested test type appropriate for the goal?
- Are third parties involved?
- What happens if the tester finds an asset outside scope?
- Is the timeline realistic?

Dependencies: legal review, a named client contact, and a clear asset inventory. Completion: no technical work starts until the authorization and rules are signed.

---

## 4. Depth level 1: fundamentals in practice

A beginner can practice pre-engagement with a fictional lab request.

Scenario: a friend asks you to "test their server." Before doing anything, you ask four questions:

- Which machine exactly?
- Do you own it or administer it?
- What do you want to know?
- When is a safe time?

You then write a one-page agreement naming the machine address, the allowed actions, the test window, and a stop contact. This is pre-engagement in miniature.

A simple record template:

```text
ENGAGEMENT RECORD
Client: fictional lab owner
Target: 192.168.120.10 only
Goal: identify exposed services
Type: internal gray box
Window: Saturday 10:00 to 12:00
Forbidden: destructive payloads, out-of-scope hosts
Stop contact: lab owner
Deliverable: short report with evidence
```

Explanation: the record turns a vague request into a bounded task. Expected output: a signed or acknowledged record. Interpretation: any missing field is a gap to close. Limitation: this is a simplified example, not a full rules of engagement document.

---

## 5. Depth level 2: core theory

Pre-engagement rests on several ideas.

Authority versus capability. A tester may be technically able to reach a system but lack permission. Authority comes from the asset owner, not from network reachability. This distinction is developed in Module 02.

Informed consent. The client must understand what the test involves, including risks such as service disruption. Consent is only valid when it is informed.

Goal alignment. A test without a clear goal produces a generic report. The goal determines which findings matter. For example, if the goal is to validate a new firewall, network paths matter more than application logic.

Risk acceptance. Every test carries some risk. Pre-engagement identifies the risk and records who accepts it. An emergency stop procedure is the safety valve.

Deliverable clarity. The client must know what they will receive: a report, a debrief, evidence files, and a retest policy. Ambiguity here causes disputes.

---

## 6. Depth level 3: technical internals

Pre-engagement is mostly procedural, but technical details matter.

Asset identification. The tester needs exact addresses, domains, or cloud account identifiers. Names alone are ambiguous. A domain may include many hosts, some hosted by third parties.

Test type mapping. The tester translates the goal into a box model, position, and target category. This uses [[Types-of-Penetration-Testing]] and [[Internal-vs-External-Penetration-Testing]].

Credential handling. If the test is gray or white box, the tester receives credentials. Pre-engagement defines how they are stored, used, and destroyed. Sensitive credentials belong in an approved vault, not in a document.

Tool restrictions. Some clients prohibit certain tools or techniques. The tester records these before starting. For example, a client may forbid active scanning against a production database.

Logging expectations. The tester may ask the client to enable logging so detection can be measured. This turns the test into a purple team exercise. See [[Red-Team-vs-Blue-Team-vs-Purple-Team]].

Legal check. The tester confirms compliance with local laws and provider policies. Cloud providers often require notification. See [[Cloud-Penetration-Testing]] and [[Professional-Ethics-and-Legal-Responsibilities]].

---

## 7. Depth level 4: practical implementation in a lab

Exercise: complete a pre-engagement record for a lab target.

Step 1, define the target precisely.

```text
Target: 192.168.130.20 (lab VM "web-01")
In scope: ports 80 and 443 on this host only
Out of scope: all other hosts, the internet, the host OS
```

Step 2, state the goal: identify whether the lab web application allows unauthenticated access to a test page.

Step 3, choose the type: internal gray box, no credentials, web target.

Step 4, write rules: harmless read-only requests only, no more than a small number of requests per minute, snapshot before testing, stop if the VM becomes unstable.

Step 5, name contacts and a stop procedure.

Step 6, confirm the record with the lab owner before any request is sent.

Expected output: a one-page signed record. Interpretation: if any field is blank, the phase is incomplete. Common errors: a vague target such as "the network." Limitation: a lab record is simpler than a commercial contract. Defensive relevance: the practice builds the habit of authorization.

---

## 8. Depth level 5: advanced practice

At an advanced level, pre-engagement becomes a formal process with several roles.

Sales or account management defines commercial terms. A legal team reviews the contract. A technical lead validates feasibility. The tester reviews scope for hidden risks. A change control process handles scope changes during the engagement.

Risk assessment is formalized. The team estimates the chance of disruption and the impact. High-risk tests require stronger controls, such as a dedicated test window and an on-call contact.

Third-party involvement is mapped. If the target uses a content delivery network or a managed service provider, permission may be needed from them. An out-of-scope third-party system must be excluded explicitly.

Deliverables are specified in detail: report format, evidence format, retest policy, and debrief schedule. A service-level agreement may define response times.

Quality gates are set. A senior reviewer checks the scope before signature. This prevents gaps such as a missing emergency contact.

---

## 9. Common mistakes, decision points, and completion criteria

Common mistakes:

- Starting reconnaissance before authorization.
- Accepting a verbal permission instead of written permission.
- Using a vague asset list.
- Omitting exclusions and third-party systems.
- Forgetting to define the stop procedure.
- Promising full coverage in the contract.

Decision points:

- Is authority confirmed?
- Is the goal measurable?
- Are exclusions complete?
- Are contacts and windows agreed?

Completion criteria for this note:

1. List ten pre-engagement activities.
2. Explain authority versus capability.
3. Write a complete lab engagement record.
4. State what must exist before technical work begins.

---

## 10. Connection to Module 01

This note is phase 1 of [[Penetration-Testing-Lifecycle]]. It leads directly to scope and rules of engagement in Module 02. It relates to [[Professional-Ethics-and-Legal-Responsibilities]], [[Types-of-Penetration-Testing]], [[Engagement-Workflow-Examples]], and [[Phase-Completion-Criteria]].

---

## References

- [NIST Special Publication 800-115, Technical Guide to Information Security Testing and Assessment](https://csrc.nist.gov/pubs/sp/800/115/final) — NIST, 2008. Accessed 2026-11-26.
- [Penetration Testing Execution Standard](https://www.pentest-standard.org/) — PTES contributors. Accessed 2026-11-26.
- [CREST Penetration Testing Guide](https://www.crest-approved.org/resources/guides/) — CREST. Accessed 2026-11-26.
- [OWASP Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/) — OWASP. Accessed 2026-11-26.
- [MITRE ATT&CK](https://attack.mitre.org/) — MITRE. Accessed 2026-11-26.
