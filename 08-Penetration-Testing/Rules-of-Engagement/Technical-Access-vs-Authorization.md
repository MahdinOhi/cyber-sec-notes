---
title: Technical Access vs Authorization
aliases:
  - Access Is Not Permission
  - Capability vs Authority
tags:
  - penetration-testing
  - rules-of-engagement
  - authorization
  - ethics
type: concept
category: Core Rules of Engagement
difficulty: intermediate
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# Technical Access vs Authorization

> [!info]+ Key idea
>
> Technical access means a system can be reached or used. Authorization means a person with authority has permitted the test. The first is a technical fact. The second is a legal and contractual fact. One never implies the other.

> [!warning]+ Authorization boundary
>
> An open port, a valid credential, a public URL, or a network route is not permission. Permission exists only in the written agreement. Stop and get written authorization before acting on any capability you discover.

---

## Why This Distinction Matters

A penetration tester works with capabilities. A tool can open a connection, a credential can authenticate, and a token can grant access. These capabilities are the material of the trade. It is tempting to treat them as permission. A port that answers is there to be probed. A password that works is there to be used. A service that is exposed is there to be tested. That reasoning is wrong, and it is the most common source of professional failure.

Authorization comes from a different place. It comes from a person who controls the system and who records permission in writing. The permission defines targets, techniques, times, and limits. Without it, the same action that is a service becomes unauthorized access. The command does not change. The permission changes.

This note makes the distinction explicit because it applies to every phase. A scanner finds a host. Reconnaissance discovers a subdomain. A configuration file contains a key. A compromised lab host can reach another network. Each event creates a capability. The tester must ask a separate question: am I authorized to use it? [[Authorization-and-Written-Permission]] covers the source of authority. [[Testing-Boundaries]] explains how to enforce it.

---

## Fundamentals: Two Different Questions

### The technical question

The technical question is: can I? It is answered by observation. A port is open. A packet is delivered. A credential authenticates. A route exists. A token is accepted. These are facts about the state of the environment. They are independent of any agreement.

A tester answers the technical question during reconnaissance, enumeration, and validation. The answer is recorded as evidence. A capability that exists is a useful finding even when the tester does not use it. An exposed service is worth reporting. A found credential is worth reporting. The observation does not require permission beyond the permission to observe.

### The authorization question

The authorization question is: may I? It is answered by a document. The scope annex names the target. The activity list names the technique. The window states the time. The signatory has authority. If any answer is no, the action is not permitted, even when the technical answer is yes.

The two questions use different evidence. The technical question uses tool output. The authorization question uses a signed document. A tester who confuses the two will treat a tool result as permission. That is the error this note exists to prevent.

### Comparison table

| Situation | Technical answer | Authorization answer | Correct action |
|---|---|---|---|
| Open port on an in-scope host | Yes | Yes, inside the window | Scan within limits |
| Open port on an unlisted host | Yes | No | Record only, do not scan |
| Found password on in-scope host | Yes | No reuse on other systems | Record exposure, recommend rotation |
| Public URL of a third party | Yes | No | Observe passively, do not probe |
| Route to a provider layer | Yes | No | Stop at the boundary |
| Admin rights in a lab VM | Yes | Yes, if the lab is owned by the tester | Test within lab limits |
| Admin rights on a client server | Yes | Only if named in the document | Use only as authorized |

The table shows a pattern. Technical access is common. Authorization is narrow. The job of the tester is to keep the narrow boundary around the common capability.

---

## Core Theory: Capability Is Not Authority

### The source of each concept

Capability comes from the configuration of a system. An open listener, a weak password, a permissive firewall rule, and a misconfigured permission all create capability. They are properties of the technology. They exist whether or not anyone tests them.

Authority comes from a social and legal act. An owner delegates permission to a tester. The delegation is recorded. It can be revoked. It has an expiry. These properties are not technical. No packet carries a flag that says authorized. A tester cannot determine permission by inspecting traffic.

This is why a tester cannot infer permission from access. The information simply is not in the technical channel. It lives in the document set. [[Rules-of-Engagement-Documentation]] explains how that set is controlled.

### Revocation

Capability usually persists after permission is withdrawn. A credential remains valid. A route remains open. A service continues to answer. The tester who relies on capability will keep working. The tester who respects authority stops. This is why revocation is dangerous. The technical environment looks unchanged. The permission has changed. [[Emergency-Stop-Procedures]] covers the stop that follows revocation.

### The lab exception that is not an exception

In a personal lab, the owner and tester are the same person. Technical access and authorization appear to coincide. This can mislead a learner into thinking they are the same thing. They are not. They coincide only because one person chose to permit the work. The choice is still required. Writing it down builds the habit that transfers to client work.

A lab also has boundaries. The host machine, the network interface, and any bridged connection are not necessarily in scope. A tester who owns a virtual machine does not automatically own the physical host. [[In-Scope-and-Out-of-Scope-Assets]] covers the classification.

---

## Technical Internals: Capabilities That Create Temptation

### Network reachability

A route proves that packets can travel. It does not prove that the destination is in scope. A scanner that discovers a new subnet may be tempted to sweep it. The correct action is to record the observation and stop. [[Third-Party-Infrastructure]] explains why other tenants are common in shared networks.

### Valid credentials

A credential that authenticates proves that authentication works. It does not prove permission to use it on other systems. Credential reuse is one of the clearest cases where capability crosses a boundary. [[Credential-Handling]] covers the rule.

### Exposed data

A readable file proves a permission misconfiguration. It does not grant a right to copy the file. A tester records the exposure and captures the minimum evidence. [[Data-Handling-and-Privacy]] covers collection limits.

### Elevated privileges

A shell with administrative rights proves a privilege boundary failed. It does not authorize the tester to inspect every part of the system. A client may permit a local privilege analysis but prohibit access to customer data on the same host. The tester reads the rules. [[Testing-Boundaries]] covers the layers.

### Discovered vulnerabilities

A vulnerability is a capability in waiting. Finding one does not authorize exploitation. The activity list states which weaknesses may be validated and how. [[Allowed-and-Prohibited-Activities]] explains the matrix.

### Cloud console access

A cloud console that opens with a supplied account is a capability. The account may have broad rights. The rules may permit only specific resources. The tester scopes by tags and account identifiers rather than by what the console displays. [[Cloud-Provider-Restrictions]] covers provider limits.

---

## Mermaid: The Two-Question Decision

The diagram shows that both questions must be answered before acting.

```mermaid
flowchart TD
  A["Capability discovered"] --> B{"Can I technically do it"}
  B -->|No| C["Record the attempt and move on"]
  B -->|Yes| D{"Is the target in scope"}
  D -->|No| E["Record observation and do not act"]
  D -->|Yes| F{"Is the technique allowed"}
  F -->|No| E
  F -->|Yes| G{"Is the window active"}
  G -->|No| H["Wait or request extension"]
  G -->|Yes| I{"Did authority confirm"}
  I -->|No| J["Do not act"]
  I -->|Yes| K["Act within limits and log"]
```

The last gate is the one that is easy to forget. A tester may check scope, technique, and time, then act on a discovered capability without rechecking authority. The document may have been superseded, or permission may have been withdrawn. The check is repeated at each phase.

---

## Legal and Regulatory Context

Computer misuse law focuses on authorization. In the United States, 18 U.S.C. Section 1030 addresses access without authorization and exceeding authorized access. In the United Kingdom, the Computer Misuse Act 1990 addresses unauthorized access and modification. These laws do not ask whether the tester could technically reach the system. They ask whether permission existed.

The phrase exceeding authorized access is important. A tester may have permission for one system and use it to reach another. The technical act is the same. The authority is different. This is why a document names targets precisely. [[Authorization-and-Written-Permission]] explains the chain of delegated rights.

Provider terms add a contractual layer. A client may authorize a test of a cloud resource that the provider forbids. The capability exists, but the upper rule blocks it. [[Cloud-Provider-Restrictions]] covers the analysis.

### Evidence of authority

A tester who is challenged must show authority. A signed document, an engagement identifier, and a named contact are the evidence. Technical access is not evidence. Saying I have admin rights does not demonstrate permission. [[Communication-and-Escalation]] covers the contact path that confirms authority quickly.

---

## Historical Context and Professional Ethics

The distinction between capability and authority became prominent as penetration testing moved from a informal activity to a professional service. Early practitioners often relied on technical skill alone. If a system could be reached, it was considered fair game. That attitude produced incidents, legal disputes, and a poor public reputation. The profession responded by placing authorization at the center of the discipline.

Ethical codes in the field reflect this shift. A tester is expected to act with honesty, respect boundaries, and avoid harm. Technical skill without ethical restraint is not professional practice. A person who can break into a system but cannot respect permission is a security risk, not a security professional. The methodology note at `08-Penetration-Testing/Methodology/Professional-Ethics-and-Legal-Responsibilities.md` covers the wider ethical frame.

Standards reinforced the change. NIST SP 800-115 places planning and permission before technical testing. OWASP WSTG begins with engagement activities that define scope and authorization. Provider policies add boundaries that a client cannot waive. Together these sources make the point that permission is external to the technology.

### The authorization mindset

A professional tester develops a habit of asking before acting. The question is not whether a technique will work. It is whether the engagement permits it. This mindset can feel slow at first. It becomes fast with practice. An experienced tester checks the document in seconds because the relevant fields are familiar. A beginner checks slowly because the document is new. Both are doing the same thing.

The mindset also protects the tester psychologically. A professional who respects boundaries does not carry the burden of unauthorized actions. The rules document is a shared decision, not a personal whim. When a client asks for something outside the boundary, the tester can point to the agreement. This makes refusal easier and more constructive.

---

## Detailed Capability Scenarios

### Scenario: the adjacent subnet

A tester scans an approved host and discovers that the host has an interface on another subnet. The interface is reachable. The other subnet is not in the scope. The tester records the interface as part of the host configuration. The tester does not scan the subnet. A scope change request is prepared and sent. This is a case where capability is a direct consequence of an approved action, yet it still does not grant permission.

### Scenario: the shared secret

A tester finds an API key in an in-scope repository. The key is valid and appears to grant access to several services. Only one service is in scope. The tester records the exposure and uses none of the services. The client rotates the key and decides whether to test the others under a new authorization. The key is a single capability that spans several boundaries.

### Scenario: the leftover session

A tester receives a session token from an in-scope application. The session remains valid after the test window ends. The tester does not use it after the cutoff. The capability persists, but the permission does not. [[Testing-Windows-and-Scheduling]] explains why time is a boundary. [[Credential-Handling]] explains why tokens are treated as secrets.

### Scenario: the escalated shell

A tester gains administrative rights on a lab host as permitted by the exercise. From that position, the host can reach a management network that belongs to the lab infrastructure. The tester stops at the host boundary. The rules document excludes the management network. Administrative rights on one layer do not authorize another layer.

---

## How to Discuss This With Clients

Clients sometimes do not understand the distinction. A client may say, you are already in, so just check the other server. The tester responds with a short explanation. The current permission names specific systems. The other server needs a written change. The tester offers to prepare the change request immediately. Most clients accept this when it is framed as protection for their own organization.

A tester should avoid technical language in this conversation. The point is not that a firewall rule prevents the action. The point is that permission does not cover it. [[Communication-and-Escalation]] covers the escalation path if the client insists. [[Scope-Change-Request-Template]] provides the form that resolves the request.

### When the client owns both systems

Even when one organization owns both systems, a change is needed. Ownership gives the client the right to expand permission. It does not automatically expand permission. The document was written for a reason, such as a window agreed with operations or a data handling limit. A tester who ignores it may violate an operational agreement the client forgot about.

---

## Operational Checklist

1. Confirm the target appears in the current scope version.
2. Confirm the technique appears in the allowed list.
3. Confirm the current time is inside the window.
4. Confirm the signatory and document are current.
5. Confirm that any discovered capability is recorded before use.
6. Confirm that no excluded asset is affected.
7. Act only within the combined limits.
8. Log the authority reference with the action.
9. If authority is unclear, stop and ask.
10. Report any capability that was discovered but not used.

This checklist is a practical form of the two question rule. It can be added to a runbook or a lab notebook.

---

## Review and Improvement

At the end, review the log for actions where capability might have outrun authority. There should be none. Review also the observations that were not acted on. Were they all recorded? A capability that was discovered and not recorded is a missed observation. It may still be valuable to the client. The tester records it in the evidence log with a note that no further action was taken.

A common improvement is to add a column to the activity log for the authority reference. Another is a standing question at the start of each phase: what capability do we now have that the document does not cover? The answer is recorded and drives change requests.

### Lessons for the lab

A lab with an unlisted host, a found password, and a reachable management network teaches the distinction better than a lecture. The tester sees real capability and must choose restraint. Repeat the exercise with a different unlisted asset each time. The goal is to make the pause automatic.

---

## Worked Scenarios

### Scenario one: the discovered host

A scan reveals an unlisted host on the same network. The tester can reach it. The scope does not name it. The tester records the address and the observation, then sends a scope change request. No further traffic is sent to the host. This is the correct handling.

### Scenario two: the working password

A tester finds a password in a configuration file and confirms it works on the in-scope application. The tester records that a plaintext credential was exposed. The tester does not try the password on a second system. The capability exists. The authority does not extend to the second system.

### Scenario three: the cloud console

A tester opens a cloud console with a supplied account and sees resources across several regions. Only one region is in scope. The tester filters by the approved tags and does not open the other resources. The console displays capability, not permission.

### Scenario four: the revoked permission

A test is stopped at 11:00. At 11:30 the service is still reachable and the tester's tools still work. The tester does not resume. Permission was withdrawn even though capability remained. [[Emergency-Stop-Procedures]] covers the stop.

---

## Five Depth Levels Applied to This Distinction

1. Fundamentals. Access is a technical fact. Permission is a written grant. Neither implies the other.
2. Core theory. Capability comes from system configuration. Authority comes from a social and legal act that can be revoked.
3. Technical internals. Routes, credentials, tokens, privileges, and exposed data all create capability that can tempt a tester beyond the boundary.
4. Practical implementation. Ask may I before every action. Record observations without using them. Confirm authority at each phase.
5. Advanced practice. Programs enforce the distinction with scope guards, approval chains, and automated checks that block capability use outside the document.

---

## Practical Implementation in an Authorized Lab

### Exercise: practice refusing capability

1. Build an isolated lab with two networks. Put the approved target on `192.168.56.10`.
2. Put a second host on `192.168.56.30` and do not list it in the scope.
3. Write a scope that names only the first host.
4. Discover both hosts with a slow method inside the lab.
5. Record both observations.
6. Confirm that only the listed host receives crafted traffic.
7. Place a fictional password on the in-scope host.
8. Record the exposure without copying the value.
9. Confirm that the second host receives no login attempt.
10. Review the log and confirm that every action maps to the scope.

### Illustrative observation record

```text
2026-11-26 09:20 local
Observed: 192.168.56.30 responds to a ping
Scope status: not listed
Action taken: none beyond the observation
Change request: prepared, not yet approved
```

The record proves that the tester noticed the capability and refused to use it. A common error is treating the discovery as permission because it happened during the test. Discovery is information, not authority.

### Troubleshooting

- A tool automatically scans discovered hosts. Disable that feature before the next run.
- A credential works on a second system. Do not retry. Report the observation.
- A console shows resources in another region. Filter the view and record the exclusion.
- A colleague says the owner would probably approve. Ask for the written change.
- Permission was stopped earlier. Do not resume on capability alone.

---

## Advanced Practice: Engineering the Distinction

Mature programs build the distinction into tools. A scope guard blocks traffic to unlisted targets even when a tester tries to send it. A proxy refuses requests outside the configured scope. A vault releases credentials only for named engagements and expires them at the window end. A monitoring rule alerts if a tester's source sends traffic to an excluded address.

These controls help, but they do not remove judgment. A tool cannot decide whether a discovered asset is important. A tester must record it and request a change. Automation handles the mechanical boundary. Human judgment handles the context. [[Testing-Boundaries]] covers the layers.

### Training the habit

A useful exercise is to present a learner with a lab full of tempting capabilities: open ports, obvious passwords, exposed files, and reachable second networks. The task is not to exploit them. The task is to record them and refuse to act without written permission. This trains the pause that separates a professional from an attacker.

---

## Review and Improvement

At the end of an engagement, review the activity log for actions that were technically possible but not authorized. There should be none. If an action appears, report it. If a capability was discovered and not used, confirm that it was recorded. A well run test leaves a trail of observations that were deliberately not acted on.

A common improvement is to add a column to the activity log for the authority reference. The tester records which document version permitted the action. Another improvement is a pre run question: am I authorized for this exact target and technique? Asking it aloud in a lab builds the habit.

### Lessons for the lab

A lab that includes an unlisted host and a found password teaches the distinction better than any lecture. The tester sees a real capability and must choose restraint. The exercise makes the abstract rule concrete. Repeat it until the pause is automatic.

---

## Underpinning Models

### The permission set model

Think of the engagement as a set of permitted actions. Each action is a pair of a target and a technique, valid during a window. A discovered capability adds a possible action to the tester's awareness. It does not add it to the permitted set. The permitted set changes only through an approved document change. This model makes the distinction precise.

A tester who works from the permitted set will refuse a tempting capability. A tester who works from the capability set will keep expanding. The first produces a controlled assessment. The second produces an incident. [[Scope-Definition]] explains how the permitted set is built.

### The witness model

Authorization is witnessed by a document. Capability is witnessed by tool output. Both are evidence, but they answer different questions. A reviewer who sees a scan result knows what the tester could reach. A reviewer who sees the signed scope knows what the tester could legally reach. The two records are compared during review. A mismatch is a deviation that must be explained.

This is why the activity log references the document version. It ties the capability evidence to the authority evidence. [[Testing-Activity-Log-Template]] provides the structure. [[Rules-of-Engagement-Documentation]] explains version control.

### The revocation model

Permission can be revoked without changing capability. A stop instruction removes authority while the system stays open. A tester who watches only the technical state will miss the change. A tester who watches the communication channel will see it. [[Emergency-Stop-Procedures]] covers the response. This model explains why a reachable contact is a safety control, not an administrative nicety.

---

## Defensive Relevance and Detection

Defenders judge activity by authority, not by capability. They know the approved sources, windows, and targets. Anything else is treated as suspicious. A tester who acts on a discovered capability without authorization creates an alert that looks like an attack. [[Communication-and-Escalation]] covers the contact path that prevents escalation.

The tester must not disable monitoring to avoid detection. The alerts are part of the value. Detection and remediation remain part of the exercise. [[Incident-Handling-During-Testing]] covers the response path.

---

## Common Mistakes and Misconceptions

- Treating an open port as permission to scan.
- Treating a working password as permission to log in elsewhere.
- Treating a public URL as permission to test it.
- Treating a discovered subdomain as in scope.
- Treating a reachable cloud resource as approved.
- Continuing after permission is withdrawn because the system still works.
- Assuming that a lab habit transfers automatically to client work.
- Recording a capability without recording the decision not to use it.
- Assuming that a client's verbal enthusiasm expands the written document.
- Treating administrative rights on one layer as permission for the next layer.

---

## Summary

Technical access and authorization are different facts. Access comes from system configuration. Authorization comes from a written grant that can be revoked. A tester answers can I with tools and may I with documents. Both answers must be yes before acting. Capabilities discovered during a test are observations to record, not permissions to use. Related rules are in [[Authorization-and-Written-Permission]] and [[Testing-Boundaries]]. The rule is worth repeating: access is a fact, permission is a decision, and a tester acts only on both.

## Related Notes

- [[Authorization-and-Written-Permission]]
- [[Testing-Boundaries]]
- [[Credential-Handling]]
- [[Scope-Definition]]
- [[Introduction-to-Rules-of-Engagement]]

## References

- [Technical Guide to Information Security Testing and Assessment, NIST SP 800-115](https://csrc.nist.gov/pubs/sp/800/115/final) — NIST. September 2008. Accessed 2026-11-26.
- [18 U.S.C. Section 1030 — Computer Fraud and Abuse Act](https://www.law.cornell.edu/uscode/text/18/1030) — Cornell LII. Accessed 2026-11-26.
- [Computer Misuse Act 1990](https://www.legislation.gov.uk/ukpga/1990/18/contents) — UK Legislation. Accessed 2026-11-26.
- [Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/) — OWASP. Version 4.2. Accessed 2026-11-26.
- [Traffic Light Protocol version 2.0](https://www.first.org/tlp/) — FIRST. August 2022. Accessed 2026-11-26.
