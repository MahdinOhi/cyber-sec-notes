---
title: Types of Penetration Testing
aliases:
  - PT Types
  - Penetration Testing Categories
tags:
  - penetration-testing
  - methodology
  - fundamentals
type: concept
status: reviewed
created: 2026-11-26
updated: 2026-11-26
category: Methodology
difficulty: beginner
---

# Types of Penetration Testing

> [!info]+ Key idea
>
> Penetration tests are classified by the knowledge given to the tester, the position of the tester, and the target being tested. The three box models describe knowledge, internal versus external describes position, and target categories describe the technology. Classifying an engagement correctly sets the right expectations for time, depth, and cost.

> [!warning]+ Authorization boundary
>
> Every type described here assumes written authorization. A "no-knowledge" test still needs a signed scope. Lack of knowledge is not permission. Keep practice inside a lab you control.

---

## 1. Why classification exists

The phrase "penetration test" covers many different engagements. A tester might simulate an internet attacker with no inside information, or a malicious employee with full network access, or a trusted auditor with source code. Each scenario needs different preparation and produces different findings.

Classifying a test answers four practical questions before work begins:

- What information does the tester receive?
- From where does the tester start?
- Which technology is in scope?
- What goal does the client want to achieve?

Getting these answers right prevents wasted effort. A tester who prepares for a black-box external test but receives full documentation will waste time on reconnaissance. A tester who expects source code but receives only a domain name cannot perform a white-box review.

---

## 2. The three classification axes

This note organizes test types along three axes. Later notes in Module 01 cover each one in depth.

Axis one: knowledge. This is the box model — black box, white box, and gray box. It describes how much the tester knows about the target before starting. See [[Black-Box-Testing]], [[White-Box-Testing]], and [[Gray-Box-Testing]].

Axis two: position. This is internal versus external. It describes whether the tester starts inside the network perimeter or outside it. See [[Internal-vs-External-Penetration-Testing]].

Axis three: target. This describes the technology under test: network, web application, application programming interface (API), mobile application, cloud, wireless, or physical facility. See [[Network-Penetration-Testing]], [[Web-Application-Penetration-Testing]], [[API-Penetration-Testing]], [[Mobile-Application-Penetration-Testing]], [[Cloud-Penetration-Testing]], [[Wireless-Penetration-Testing]], and [[Physical-Security-Assessment]].

A fourth idea, team color, describes organizational role rather than test setup. Red, blue, and purple teams are covered in [[Red-Team-vs-Blue-Team-vs-Purple-Team]].

```mermaid
flowchart TD
  A["Engagement request"] --> B["Axis one: knowledge"]
  A --> C["Axis two: position"]
  A --> D["Axis three: target"]
  B --> E["Black, white, or gray box"]
  C --> F["Internal or external"]
  D --> G["Network, web, API, mobile, cloud, wireless, physical"]
  E --> H["Combined test definition"]
  F --> H
  G --> H
```

The diagram shows that one engagement combines one choice from each axis. For example, "external black-box web application test" is a complete description built from three choices.

---

## 3. Axis one: knowledge models

Black-box testing gives the tester no internal information. The tester receives only what an outsider could find. This simulates an external attacker. It tests reconnaissance and external detection, but it can miss internal flaws. See [[Black-Box-Testing]].

White-box testing gives the tester full information: architecture diagrams, source code, configuration, and credentials. This simulates an insider with deep access or a code auditor. It is thorough but can be slow and may not reflect a real attack path. See [[White-Box-Testing]].

Gray-box testing gives partial information. The tester might receive a user account and a network diagram but no source code. This simulates a user with legitimate access who turns malicious. It balances realism and depth. See [[Gray-Box-Testing]].

> [!note]+ Choosing the box
>
> The box model is a cost and realism trade-off. Black box is realistic but shallow. White box is deep but unrealistic. Gray box is a compromise. Most professional engagements are gray box because they produce useful results efficiently.

---

## 4. Axis two: position

External testing starts outside the organization's perimeter. The tester sees what an internet attacker sees: public addresses, websites, mail servers, and cloud services. It answers the question: can an outsider get in?

Internal testing starts inside the network, often with a laptop plugged into the office network or a virtual machine inside the cloud environment. It answers: if an attacker is already inside, how far can they go? Internal tests reveal weak segmentation, excessive trust, and poor internal monitoring. They are essential because many real attacks begin with a stolen account or a malicious insider.

The two positions are complementary. An external test may find no entry point while an internal test finds that any employee can reach the database server. A complete security program tests both. See [[Internal-vs-External-Penetration-Testing]].

---

## 5. Axis three: target categories

Each target category has its own methods and standards.

Network penetration testing focuses on hosts, ports, protocols, and network devices. It uses scanning, enumeration, and service exploitation. See [[Network-Penetration-Testing]].

Web application penetration testing focuses on applications reached through a browser. It uses the OWASP Web Security Testing Guide and the OWASP Top 10. See [[Web-Application-Penetration-Testing]].

API penetration testing focuses on programmatic interfaces. It uses the OWASP API Security Top 10. APIs often bypass browser defenses, so they need separate testing. See [[API-Penetration-Testing]].

Mobile application penetration testing focuses on apps on phones and tablets. It uses the OWASP Mobile Application Security Verification Standard (MASVS). It examines local storage, binary protections, and backend communication. See [[Mobile-Application-Penetration-Testing]].

Cloud penetration testing focuses on cloud configurations, identities, and workloads. It follows cloud provider rules and shared responsibility boundaries. See [[Cloud-Penetration-Testing]].

Wireless penetration testing focuses on Wi-Fi and radio protocols. See [[Wireless-Penetration-Testing]].

Physical security assessment tests fences, locks, badges, and guards. See [[Physical-Security-Assessment]].

---

## 6. Depth level 1: matching type to goal

A beginner learns to match type to goal with a few examples.

- A company wants to know what an internet attacker can see. Choose an external black-box network and web test.
- A company wants to know whether its developers write secure code. Choose a white-box web application test with source code review.
- A company wants to know what a new employee account can access. Choose an internal gray-box test with a standard user account.
- A company wants to verify a new cloud deployment. Choose a cloud test with a limited admin account and explicit provider notification.
- A company wants to test its office access controls. Choose a physical assessment with separate written authorization.

Each choice changes the rules of engagement. A white-box test needs a secure way to share source code. A physical test needs legal approval and safety rules. An external test needs a precise list of public addresses.

---

## 7. Depth level 2: how type affects the lifecycle

Type changes every phase of the lifecycle, which is described in [[Penetration-Testing-Lifecycle]].

Pre-engagement: a black-box test needs a named contact for clarification but no asset details; a white-box test needs a secure data transfer method for code and credentials.

Reconnaissance: a black-box test relies heavily on public sources; a white-box test may skip most reconnaissance because documents already describe the system.

Enumeration: an external test enumerates only reachable services; an internal test enumerates internal networks and trusts.

Vulnerability discovery: a white-box test adds source code review and dependency analysis; a black-box test relies on observed behavior.

Exploitation: an internal test can demonstrate lateral movement safely; an external test focuses on perimeter entry.

Reporting: each type has different limitations. A black-box report must state that internal issues may be missed. A white-box report must state that real attacker paths were not simulated.

```mermaid
flowchart TD
  A["Chosen test type"] --> B["Changes pre-engagement data needs"]
  A --> C["Changes reconnaissance depth"]
  A --> D["Changes enumeration scope"]
  A --> E["Changes discovery methods"]
  A --> F["Changes exploitation paths"]
  A --> G["Changes report limitations"]
```

The diagram shows that one classification decision has consequences across the whole engagement.

---

## 8. Depth level 3: technical internals

The technical work differs in subtle ways.

In external testing, the tester deals with network address translation (NAT, a technique that maps public addresses to private hosts), load balancers, web application firewalls (WAF, a filter that blocks malicious web requests), and content delivery networks. The observed address may not be the real server. Fingerprinting must account for this.

In internal testing, the tester encounters protocols that are rarely exposed externally: Server Message Block (SMB, a file-sharing protocol), Lightweight Directory Access Protocol (LDAP, a directory query protocol), NetBIOS, and internal Domain Name System (DNS). Enumeration focuses on trust relationships and identity.

In white-box web testing, the tester reads code for dangerous patterns: string concatenation in queries, missing authorization checks, unsafe deserialization (reconstructing objects from data, which can execute code), and hard-coded secrets. The mechanism is code review, not packet analysis.

In cloud testing, the tester reads identity policies written in JSON. A single wildcard action can expose many resources. The mechanism is policy evaluation, not a network port.

In mobile testing, the tester unpacks the application package and inspects local storage, embedded strings, and network traffic. The mechanism is application reverse engineering on a device the tester owns.

These differences explain why a tester cannot simply reuse one checklist for every type.

---

## 9. Depth level 4: practical implementation in a lab

A safe exercise compares two types on the same lab target. Use two vulnerable virtual machines on an internal network: one acts as the "web server," one as the tester machine.

Exercise A, external gray-box web test:

```bash
# Purpose: enumerate the lab web application from the tester machine.
# Authorization: personal lab, internal network only.
nmap -sV --open -p 80,443 192.168.56.30
```

Expected output: open ports 80 and 443 with service versions. Interpretation: these are the entry points. Limitation: internal services are not visible from this position.

Exercise B, internal gray-box test from a second machine on the same network:

```bash
# Purpose: discover internal services that are not exposed externally.
# Authorization: personal lab, internal network only.
nmap -sV --open 192.168.56.0/24
```

Expected output: additional internal ports such as file sharing or directory services. Interpretation: the internal position reveals a larger attack surface. Defensive relevance: segmentation would limit this visibility.

The comparison teaches the core lesson: position changes what the tester can see. Record both outputs in a lab journal and note the differences.

> [!important]+ No fabricated results
>
> The outputs above are illustrative. Run the commands in your own isolated lab and record real results. Never copy captured output from a source and present it as your own evidence.

---

## 10. Depth level 5: advanced practice

At an advanced level, engagements combine types. A full assessment may include an external black-box perimeter test, an internal gray-box network test, a white-box application review, and a cloud configuration review. The tester builds a single attack narrative from all sources.

Cost and scheduling become important. Black-box tests take longer because reconnaissance is open-ended. White-box tests require careful handling of sensitive code and data. Internal tests need scheduled windows to avoid disrupting users.

Scoring and metrics also depend on type. A red team exercise is often measured by whether objectives were reached and whether detection occurred, not by a count of findings. A vulnerability assessment is measured by coverage. A penetration test is measured by the quality of verified findings.

Threat modeling links types to real risk. If the main threat is an external criminal group, external testing matters most. If the main threat is a malicious insider, internal testing matters most. See [[Threat-Modeling-for-Penetration-Testers]].

Regulatory context can dictate type. Some standards require both internal and external testing. Others require testing from an external network only. The tester reads the requirement and documents which type was performed.

---

## 11. Common mistakes, decision points, and completion criteria

Common mistakes:

- Mixing axes and describing a test as simply "black box" without stating position or target.
- Assuming black box means more thorough than white box.
- Running an internal test without internal network authorization.
- Forgetting to state limitations in the report.
- Reusing an external scope document for an internal test.

Decision points:

- How much knowledge should the tester receive?
- Should the test start inside or outside the perimeter?
- Which target categories are in scope?
- What objective must the test prove?

Completion criteria for this note:

1. Name the three classification axes.
2. Describe one engagement using all three axes.
3. Explain why position changes the attack surface.
4. Match four client goals to appropriate test types.

---

## 12. Connection to Module 01

This note is the map for the fundamentals group. The next notes examine each box model and each target category in detail. [[Penetration-Testing-Lifecycle]] applies the classification to each phase. [[Engagement-Workflow-Examples]] shows complete fictional engagements that combine types.

Prerequisite reading uses path text: `01-Networking-Fundamentals/` for perimeter concepts, `07-Web-Security/` for application concepts.

---

## References

- [NIST Special Publication 800-115, Technical Guide to Information Security Testing and Assessment](https://csrc.nist.gov/pubs/sp/800/115/final) — NIST, 2008. Accessed 2026-11-26.
- [Penetration Testing Execution Standard](https://www.pentest-standard.org/) — PTES contributors. Accessed 2026-11-26.
- [OWASP Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/) — OWASP. Accessed 2026-11-26.
- [OWASP API Security Top 10](https://owasp.org/API-Security/) — OWASP, 2023. Accessed 2026-11-26.
- [OWASP Mobile Application Security Verification Standard](https://mas.owasp.org/MASVS/) — OWASP. Accessed 2026-11-26.
- [MITRE ATT&CK](https://attack.mitre.org/) — MITRE. Accessed 2026-11-26.
