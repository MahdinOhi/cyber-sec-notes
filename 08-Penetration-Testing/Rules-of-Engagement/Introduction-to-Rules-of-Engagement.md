---
title: Introduction to Rules of Engagement
aliases:
  - ROE Overview
  - Rules of Engagement Basics
tags:
  - penetration-testing
  - rules-of-engagement
  - authorization
  - scope
type: concept
category: Core Rules of Engagement
difficulty: beginner
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# Introduction to Rules of Engagement

> [!info]+ Key idea
>
> Rules of engagement are the written agreement that turns a security test from an attack into an authorized assessment. They state who may test, what may be tested, when testing may happen, how testers must behave, and what happens when something goes wrong. Technical access never equals authorization.

> [!warning]+ Authorization boundary
>
> Every technique described in this module is for local virtual machines, isolated lab networks, intentionally vulnerable applications, CTF platforms, or systems with explicit written permission. Do not apply any of it to systems you do not own and do not have written permission to test.

---

## Why This Module Exists

A penetration tester does not begin with a tool. A penetration tester begins with a document. Before a single packet is sent, the tester and the client must agree on the boundary of the work. That boundary is called the rules of engagement, often shortened to ROE. The rules of engagement are a written set of permissions, restrictions, contacts, and procedures that govern an assessment. They are the single most important control in professional penetration testing.

The reason is simple. The same action can be a normal security service or a crime, depending only on permission. Running a port scanner against a host you own is ordinary maintenance. Running the same scanner against a host you do not own can violate computer misuse law, break a contract, and cause real operational harm. The command does not change. The permission changes. Everything else follows from that fact.

Beginners often treat rules of engagement as paperwork that slows down the interesting work. That view is wrong. The rules are the work. They define the difference between a professional assessment and an uncontrolled intrusion. They protect the tester, the client, the client's customers, and innocent third parties who happen to share infrastructure with the target.

This note introduces the whole module. It explains what rules of engagement are, where they come from, what they contain, and how they connect to every later phase of testing. Later notes in this module expand each element. For the wider lifecycle, read the methodology material at `08-Penetration-Testing/Methodology/Penetration-Testing-Lifecycle.md` as background. This module assumes that lifecycle and adds the legal and operational boundary around it.

---

## Fundamentally: What Rules of Engagement Are

### Definition in plain language

Rules of engagement are a written agreement between the party that owns or operates a system and the party that will test it. The agreement records permission and limits. It answers six questions before testing starts.

1. Who is allowed to test?
2. What systems, addresses, applications, and data are allowed to be tested?
3. When may testing happen?
4. Which techniques are allowed, and which are forbidden?
5. Who do testers contact for routine updates, emergencies, and escalation?
6. What must happen if the test causes harm or discovers sensitive information?

A document that answers these questions is an operational control. It is not merely administrative. It is the instruction set that every tester follows during the engagement.

### The relationship to authorization and scope

Three terms appear together and are often confused.

- Authorization is the decision by a person with legal authority to permit testing. It is a permission grant.
- Scope is the precise list of assets and activities that the permission covers. It is the boundary.
- Rules of engagement are the full document that records authorization, scope, restrictions, contacts, and procedures.

Authorization without scope is dangerous because nobody knows where the permission stops. Scope without rules of engagement is incomplete because nobody knows how to handle a crisis. The three together form one control. [[Authorization-and-Written-Permission]] and [[Scope-Definition]] cover the first two in depth. [[Rules-of-Engagement-Documentation]] explains how the assembled document is maintained.

### Where the requirement comes from

Professional testing guidance consistently places authorization and planning before technical work. NIST Special Publication 800-115, the Technical Guide to Information Security Testing and Assessment, describes planning as the first phase of technical assessment and stresses that testers must define objectives, scope, and limitations before testing begins. The OWASP Web Security Testing Guide likewise starts with an engagement model that requires agreed scope and legal authorization before reconnaissance. These are not optional suggestions. They are the professional baseline.

Legal frameworks add a second reason. Computer misuse statutes in many jurisdictions prohibit unauthorized access to systems, and some prohibit even the act of probing or impairing a system. In the United States, 18 U.S.C. Section 1030, commonly called the Computer Fraud and Abuse Act, addresses access without authorization and damage to protected computers. In the United Kingdom, the Computer Misuse Act 1990 covers unauthorized access and unauthorized modification. Written permission does not make every action lawful in every jurisdiction, but the absence of written permission makes almost every offensive testing action unlawful. The tester must understand both the contract and the local law.

---

## Historical Background and Evolution

Rules of engagement did not appear as a formal document all at once. They grew out of military planning. In military usage, rules of engagement are the directives that tell forces when and how they may use force. The purpose is the same in security work: to permit necessary action while preventing harm that is not necessary. The term moved into civilian security practice as penetration testing became a professional service in the 1990s and early 2000s.

Early penetration tests were often informal. A consultant might receive a phone call, a network diagram, and a handshake. Reports were short, and the legal environment was less defined. As testing became common in regulated industries, clients and testers both needed more certainty. Procurement departments required contracts. Insurers required limits. Incident response teams required advance notice so that a test would not trigger a real response. The rules document grew to carry all of these requirements.

Standardization followed. NIST published guidance on technical security testing in 2008 with SP 800-115. OWASP published a structured testing guide that placed pre-engagement activities first. The Penetration Testing Execution Standard and other community frameworks added similar structure. Cloud providers then added their own layer, because a client's permission cannot override the provider's rights in shared infrastructure. Today a mature engagement can involve a client document, a provider policy, a contractual statement of work, and local law, all of which the tester must satisfy at the same time.

The trend is toward more precision, not less. Modern documents include machine-readable scope lists, named contacts with phone numbers, explicit rate limits, and detailed data handling rules. This is a response to real incidents. Testers have accidentally knocked over production services with aggressive scans. Testers have collected personal data they had no right to hold. Testers have triggered provider abuse reports by testing permitted services in a prohibited way. Each incident produced a new clause.

---

## Terminology Used Throughout This Module

Clear terms prevent misunderstandings. The table below defines the words used repeatedly in this module.

| Term | Meaning |
|---|---|
| Authorization | The written decision by an authorized person to permit testing |
| Scope | The exact assets, addresses, applications, and activities covered by permission |
| Exclusion | An asset or activity explicitly removed from scope |
| Rules of engagement | The complete written agreement that records permission, limits, contacts, and procedures |
| Test window | The agreed calendar period and daily hours in which testing may occur |
| Rate limit | The maximum speed or concurrency permitted for tool traffic |
| Emergency stop | The instruction to halt all testing immediately |
| Escalation | The formal path for raising an issue to a person with authority to decide |
| Evidence | Material collected to support a finding, such as a screenshot or log excerpt |
| TLP | Traffic Light Protocol, a standard with four sharing labels from FIRST |
| Third party | Any organization or person whose infrastructure or rights are affected but who is not the client |

Two abbreviations deserve particular attention. The phrase rules of engagement is shortened to ROE throughout this module. The phrase classless inter-domain routing is shortened to CIDR and describes the notation used for address ranges such as `192.168.56.0/24`.

---

## Core Theory: The Function of Each Element

Rules of engagement work because they convert vague intent into checkable constraints. A tester can check whether a target is in scope. A tester can check whether the current time is inside an agreed window. A tester can check whether a technique is on the prohibited list. Each check is binary. That clarity is what makes the rules enforceable.

### Permission as a control surface

Think of permission as a set of keys. A building owner hands a contractor a key that opens only certain doors, at certain hours, for a stated purpose. The contractor does not get a master key. If the contractor needs another door, they ask. Penetration testing works the same way. The client grants a narrow set of technical permissions. The tester must not widen them without a written change.

This model has an important consequence. Possessing a credential, a network route, or an exposed service does not grant permission to use it. A tester may be able to reach a database because of a misconfiguration. That reachability is a finding, not a license. The distinction is developed fully in [[Technical-Access-vs-Authorization]].

### The four boundaries

Every rules of engagement document draws four boundaries.

- The legal boundary. What the law permits the tester to do, and which jurisdictions apply.
- The contractual boundary. What the client has agreed to in the statement of work and the rules document.
- The technical boundary. Which addresses, hosts, domains, applications, interfaces, and data are in scope.
- The behavioral boundary. Which techniques are allowed and how aggressively they may be used.

A test stays inside all four at once. Crossing any one of them stops the test. [[Testing-Boundaries]] explains how the four interact in practice.

### Ownership and third parties

A system can have many parties with an interest in it. The organization commissioning the test may own the application but rent the server. The server may sit in a shared hosting environment with other customers. The domain may be registered through a registrar. Email may pass through a provider. Each of these parties has rights, and the testing agreement with one does not bind the others.

This is why third-party infrastructure needs special handling. Scanning a shared host can affect unrelated customers. Sending test phishing emails through a provider can violate that provider's terms. Cloud providers publish their own rules, which sit above the client's permission. [[Third-Party-Infrastructure]] and [[Cloud-Provider-Restrictions]] examine these limits.

---

## Technical Internals: What a Rules Document Contains

A professional document is specific enough that a tester can act without guessing. The following components appear in most mature documents. Each is expanded in a dedicated note.

### Parties and authority

The document names the client organization, the testing organization, and the individuals who can grant or withdraw permission. It records the legal names, roles, and signature authority. A signature from a person who cannot bind the organization is not authorization. This element is covered in [[Authorization-and-Written-Permission]].

### Asset inventory and scope

The document lists in-scope assets with unambiguous identifiers. IP ranges use Classless Inter-Domain Routing notation, often shortened to CIDR, such as `192.168.56.0/24`. Domains and applications are named exactly. APIs are listed by host and path prefix. Subdomains require explicit treatment because discovery of a new subdomain does not automatically place it in scope. Exclusions are named with the same precision. [[In-Scope-and-Out-of-Scope-Assets]] gives the detailed method.

### Timing and operational limits

The document states the calendar dates, time zone, and daily hours in which testing may occur. It sets maximum request rates and concurrency for tools. It defines blackout periods around business events. [[Testing-Windows-and-Scheduling]] covers planning, and [[Allowed-and-Prohibited-Activities]] covers rate behavior as a rule.

### Techniques and prohibitions

The document separates allowed activity from prohibited activity. Allowed activity might include unauthenticated scanning, authenticated application testing, and controlled validation of known weaknesses. Prohibited activity typically includes denial of service, destructive payloads, data modification, credential harvesting, and attacks on third parties. [[Denial-of-Service-Restrictions]] and [[Allowed-and-Prohibited-Activities]] explain these categories and why each limit exists.

### Special authorization categories

Social engineering and physical testing carry a different risk profile because they involve people and premises rather than software. They require separate written authorization, named targets, and often a separate legal review. [[Social-Engineering-Authorization]] and [[Physical-Testing-Authorization]] address these categories.

### Data, credentials, and evidence

The document states how sensitive information is classified, stored, transferred, and destroyed. It names the handling standard for evidence and the rule for credentials found during testing. FIRST Traffic Light Protocol version 2.0 provides a common sharing language with four labels: red, amber, green, and clear, plus the amber plus strict restriction. [[Data-Handling-and-Privacy]], [[Credential-Handling]], and [[Evidence-Management-ROE]] develop this area.

### Communications and incident procedures

The document lists named contacts, phone numbers, and escalation paths. It defines what counts as an emergency, who can invoke a stop, and how the test resumes. [[Communication-and-Escalation]], [[Emergency-Stop-Procedures]], and [[Incident-Handling-During-Testing]] cover these procedures.

---

## How Rules Flow Through an Engagement

Rules of engagement are not read once and filed. They are consulted continuously. The diagram below shows the path from a request to a completed handover. Each decision point is a place where a tester must check the document rather than assume.

```mermaid
flowchart TD
  A["Client request received"] --> B{"Written authority confirmed"}
  B -->|No| C["Do not test and ask for permission"]
  B -->|Yes| D["Assets and exclusions listed"]
  D --> E["Windows and rate limits agreed"]
  E --> F["Contacts and stop procedure recorded"]
  F --> G["Testing starts inside scope"]
  G --> H{"Unexpected impact observed"}
  H -->|Yes| I["Invoke emergency stop"]
  I --> J["Notify client and handle incident"]
  H -->|No| K["Log activity and continue"]
  K --> L["Test ends and artifacts handed over"]
```

The first decision is the most important. If written authority cannot be confirmed, testing does not begin. The second stage converts permission into an asset list. The third stage adds operational limits. The fourth stage establishes communications. Only after those stages does technical work start. During testing, every observed anomaly is compared with the stop condition. If the condition is met, work halts before any further action. Otherwise the activity is logged and work continues. The final stage hands over artifacts under the agreed data handling rules.

This flow applies to a lab exercise as well as a client engagement. In a personal lab the same decisions exist, but the same person answers them. Writing the answers down still matters, because the act of writing exposes gaps in planning.

---

## Five Depth Levels Applied to This Topic

The vault uses five depth levels. This note demonstrates how they apply to rules of engagement, so later notes can follow the same pattern.

1. Fundamentals. A rule of engagement is a written permission with limits. Its purpose is to make an intrusive activity safe and lawful. It matters because the same technique is either a service or an offense depending on permission.
2. Core theory. Permission operates as a control surface. Four boundaries constrain every action. Ownership of infrastructure creates obligations to parties beyond the client.
3. Technical internals. A document uses precise identifiers such as CIDR ranges, exact hostnames, named contacts, time zones, and binary allow or deny lists. Ambiguity is the enemy.
4. Practical implementation. The tester checks the document before each phase, logs each action against it, and records any change in writing. A scope change request is the mechanism for expansion. See [[Scope-Change-Request-Template]].
5. Advanced practice. Large organizations run continuous testing programs with standing rules, pre-approved windows, automated logging, and integration with incident response. Rules become version-controlled artifacts rather than one-off files. [[Rules-of-Engagement-Documentation]] explains this evolution.

---

## Practical Implementation in an Authorized Lab

The safest way to learn rules of engagement is to write them for a lab you control. A home lab with an isolated virtual network is an authorized environment. The exercise below uses only private addresses reserved by RFC 1918 for documentation and internal use. No external system is contacted.

### Exercise: write a mini rules document

1. Define the environment. Create an isolated virtual network using the range `192.168.56.0/24`. Do not bridge it to a production network.
2. Name the owner. In a personal lab, you are both owner and tester. Write your own name in the authority field to practice the discipline of naming authority.
3. List assets. Write down each virtual machine, its address, its operating system, and its role.
4. Write exclusions. For example, exclude the host machine and the router interface from testing.
5. Set a window. State the days and hours when you will run tools, including the time zone.
6. Write prohibitions. Prohibit denial of service, destructive payloads, and any traffic that leaves the isolated network.
7. Name contacts. In a personal lab, list yourself as both primary and emergency contact. In a client engagement these would be different people.
8. Define a stop condition. Write what you will do if a virtual machine becomes unresponsive.
9. Review the document before each lab session and after any change to the lab.

### Worked example in text form

The following is illustrative text for a personal lab. It contains no real personal data.

```text
Engagement: Personal lab assessment
Owner: Lab owner
Tester: Lab owner
In scope: 192.168.56.10 web VM, 192.168.56.20 client VM
Excluded: 192.168.56.1 host interface, all external addresses
Window: Saturday 09:00 to 12:00 local time
Prohibited: denial of service, destructive payloads, external traffic
Emergency stop: power off the affected VM and record the event
```

This miniature document demonstrates the structure without exposing any real information. The reusable versions live in [[Rules-of-Engagement-Template]] and [[Scope-Definition-Template]].

### Keeping an activity log

A rules document declares what should happen. An activity log proves what did happen. In a lab, keep a simple log that records the date and time, the target address, the tool used, the purpose, and the result. The log serves three purposes. It lets you confirm that you stayed inside the window. It lets you reproduce a finding later. It gives an incident handler a timeline if something goes wrong.

A plain text log is enough for a lab. The example below is illustrative and uses only private addresses.

```text
2026-11-26 09:14 local
Target: 192.168.56.10
Tool: nmap -sV -T2
Purpose: service version enumeration
Result: HTTP service on port 80 and SSH on port 22
Scope check: target is listed as in scope
Window check: inside Saturday window
```

In this example the slow timing template `-T2` reflects the rate discipline described in the rules. A fast scan might be technically successful but would violate the agreed limit. The log records both the action and the compliance check. [[Testing-Activity-Log-Template]] provides a reusable version.

### Common errors in the lab

- A virtual network adapter set to bridged mode sends traffic outside the lab. Check the adapter setting before every session.
- A tool configuration file from a previous engagement still contains old targets. Clear target lists before each run.
- A snapshot taken after a change cannot restore the original state. Take snapshots before testing.
- A log written only from memory omits times and exact commands. Write entries during the session, not after.

---

## Defensive Relevance and Detection

Understanding rules of engagement also improves defensive work. A security operations center that knows an authorized test is running can distinguish it from an attack. This is why the communication plan names the test window and the source addresses of the testing team. Without that information, defenders may block the tester, escalate falsely, or miss a real attacker hiding behind the noise.

Authorized testing should generate detectable activity. That is often the point of the exercise. The tester records which alerts fired and how quickly the team responded. The client gains evidence that monitoring works. The tester must not disable monitoring to make the test quieter. Doing so would remove the very signal the client paid to measure and could breach the rules. Detection and remediation belong in every practical note, and rules of engagement are no exception.

For defenders, the key lesson is that permission is external to the traffic. A packet carries no flag that says authorized. The only way to tell is through a process that pairs a known source and window with an approved engagement. That process is the practical value of the document.

### Validation checklist

Before starting, confirm each item.

- Written permission exists and is signed by a person with authority.
- Every target appears in the scope list.
- No excluded target appears in any tool configuration.
- The current time is inside the testing window.
- Rate limits are configured in the tool.
- Emergency contacts are reachable.
- A snapshot or backup exists for every lab machine.

---

## Advanced Practice: Programs Rather Than Projects

Mature security organizations do not treat each test as a unique event. They run a testing program. A standing rules document covers recurring assessments. Windows are pre-approved. Tools are pre-registered. Logs flow automatically into the security information and event management system, often shortened to SIEM. Testers operate under a framework that has already been reviewed by legal, privacy, and operations teams.

This model has advantages. It reduces delay. It reduces the chance of a tester acting outside permission. It gives the defensive team a clear signal that traffic is authorized. The trade-off is governance overhead. Standing permission can become stale. Assets change. Staff leave. A document that was accurate in one quarter may be wrong in the next. Mature programs therefore assign an owner to each rules document, set a review date, and require reconciliation before every engagement.

Automation also changes the picture. Continuous scanning and attack surface management can run daily. Each action is small, but the cumulative load is large. Rate limits and exclusions become code, not prose. A misconfigured exclusion can affect many targets at once. The same discipline applies with more careful testing of the rules themselves.

---

## Common Mistakes and Misconceptions

- Assuming that an internal role grants permission. An employee with administrative access is not automatically authorized to penetration test production systems.
- Treating a verbal agreement as sufficient. Verbal permission is hard to prove and easy to misunderstand. Get it in writing.
- Assuming that discovery expands scope. Finding a new subdomain or an exposed service does not place it in scope.
- Ignoring provider rules. A cloud tenancy is governed by the provider's policy as well as the client's permission.
- Forgetting time zones. A window stated without a time zone causes disputes when the client and tester are in different regions.
- Omitting a stop procedure. A test without a stop condition continues during an incident by default.
- Writing vague exclusions. An exclusion such as production is not a technical identifier and cannot be checked by a tool.

---

## Summary

Rules of engagement are the control that makes penetration testing legitimate. They record permission, scope, timing, techniques, contacts, and incident procedures. They derive authority from law, contract, and ownership. They constrain testers through four boundaries. They must be precise enough to be checked. Every later note in this module deepens one part of that agreement. The central rule never changes: technical access never equals authorization, and any expansion of the agreement must be written before the work begins.

## Related Notes

- [[Authorization-and-Written-Permission]]
- [[Scope-Definition]]
- [[Testing-Boundaries]]
- [[Rules-of-Engagement-Documentation]]
- [[Technical-Access-vs-Authorization]]
- [[Rules-of-Engagement-Template]]

## References

- [Technical Guide to Information Security Testing and Assessment, NIST SP 800-115](https://csrc.nist.gov/pubs/sp/800/115/final) — NIST. September 2008. Accessed 2026-11-26.
- [Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/) — OWASP. Version 4.2. Accessed 2026-11-26.
- [Traffic Light Protocol version 2.0](https://www.first.org/tlp/) — FIRST. Standards Definitions and Usage Guidance, August 2022. Accessed 2026-11-26.
- [18 U.S.C. Section 1030 — Computer Fraud and Abuse Act](https://www.law.cornell.edu/uscode/text/18/1030) — Cornell LII. Accessed 2026-11-26.
- [Computer Misuse Act 1990](https://www.legislation.gov.uk/ukpga/1990/18/contents) — UK Legislation. Accessed 2026-11-26.
- [Cybersecurity Framework 2.0](https://www.nist.gov/cyberframework) — NIST. February 2024. Accessed 2026-11-26.
