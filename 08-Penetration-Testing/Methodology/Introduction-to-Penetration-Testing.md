---
title: Introduction to Penetration Testing
aliases:
  - Intro to Pen Testing
  - Intro to PT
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

# Introduction to Penetration Testing

> [!info]+ Key idea
>
> Penetration testing is an authorized, structured exercise where a tester safely exploits weaknesses to prove whether real business risk exists. It combines human judgment with tools, and it is bounded by written permission, a defined scope, and evidence-based reporting.

> [!warning]+ Authorization boundary
>
> Every technique in this note assumes an authorized lab: a personal virtual machine, a container, an isolated network, a CTF platform, or a system with written permission. Technical access never equals authorization. Do not scan or test systems you do not own or have explicit written permission to assess.

---

## 1. What penetration testing actually is

A penetration test (often shortened to pen test) is a controlled security assessment. A trained person, called the tester or penetration tester, acts like an attacker but with permission. The goal is not to "break everything." The goal is to answer specific business questions with evidence.

Those questions usually look like this:

- Can an outsider reach a critical system from the internet?
- Can a weakness in one web application lead to access to a database?
- If a low-privileged account is compromised, can it be used to become an administrator?
- Are security controls such as firewalls, detection systems, and logging actually working?

A penetration test differs from a simple vulnerability scan. A scanner is a program that checks many systems for known weaknesses and produces a list. A penetration tester takes that list further. The tester verifies which findings are real, chains them together, measures their impact, and explains what they mean for the business.

The formal definition used in this vault follows NIST Special Publication 800-115 (NIST SP 800-115), the Information Security Testing and Assessment Guide. NIST describes security testing as the process of evaluating a system using prescribed methods to determine whether it meets its security requirements. Penetration testing is a specific form of security testing that simulates an attack to find exploitable vulnerabilities.

> [!note]+ Terminology note
>
> NIST SP 800-115 uses the phrase "technical assessment" as an umbrella term. Under it, NIST places three activities: document review, technical review, and target identification and analysis. A penetration test is one technique within target identification and analysis. Knowing this vocabulary helps when reading standards and client contracts.

---

## 2. Why penetration testing exists

Organizations buy penetration tests for several reasons. Understanding these reasons is important because they shape the whole engagement.

First, compliance. Many regulations and standards require regular testing. Payment Card Industry Data Security Standard (PCI DSS) requires periodic penetration testing. Other frameworks and laws encourage or require it. A test produces evidence that an organization can show to an auditor.

Second, risk reduction. A company cannot fix what it does not know. A penetration test finds the weaknesses that matter most before an attacker does. This is prevention, not reaction.

Third, validation of controls. An organization may buy a firewall, deploy an intrusion detection system (IDS), and write logging rules. A test answers the question: do these controls work together in practice? A control that exists on paper but fails in operation is a real finding.

Fourth, incident preparedness. A test can reveal how quickly the security team notices an attack and how well they respond. This is the idea behind purple teaming and detection engineering, which are explored in [[Red-Team-vs-Blue-Team-vs-Purple-Team]].

Fifth, trust and assurance. Customers, partners, and boards want confidence that systems are secure. An independent test provides that confidence.

Each of these reasons changes how a test is run. A compliance-driven test follows a strict checklist. A risk-driven test focuses on the assets the business values most. A control-validation test is coordinated with the blue team. A tester must understand the reason before choosing the method.

---

## 3. Core terminology

Clear language prevents mistakes. The following terms appear throughout this domain.

- Asset: anything of value that needs protection. An asset can be a server, a domain name, an application, a database, a piece of data, or a reputation.
- Vulnerability (a weakness in a system that an attacker could use to cause harm). For example, an unpatched web server with a known flaw.
- Threat (a potential cause of harm). A threat can be a person, a group, a piece of malware, or a natural event.
- Risk (the chance that a threat will exploit a vulnerability and cause harm, combined with the size of that harm). Risk is not the same as a vulnerability. A severe vulnerability on an isolated lab machine may carry low business risk.
- Exploit (software or a technique that takes advantage of a vulnerability). An exploit is the mechanism; the vulnerability is the weakness.
- Payload (the code or action an exploit delivers). A harmless payload might create a text file in a lab to prove access.
- Attack surface (the total set of points where an attacker can enter or extract data from a system). See [[Attack-Surface-Identification]].
- Scope (the exact list of systems, networks, applications, and activities that are allowed). Scope is defined in a rules of engagement document.
- Rules of engagement (ROE): the written agreement that defines scope, timing, allowed techniques, contacts, and emergency procedures.
- Finding (a verified weakness plus its impact, evidence, and recommended fix). Findings are the main output of reporting.

> [!important]+ Risk is a business concept
>
> A tester does not decide business risk alone. A tester provides technical severity and impact. The business combines that with asset value, legal duties, and cost to decide what to fix first. This is why [[Risk-Assessment-in-Penetration-Testing]] and [[Reporting-in-Penetration-Testing]] matter as much as exploitation.

---

## 4. A short history of the discipline

Penetration testing grew out of earlier security practices. In the 1960s and 1970s, computer security focused on access control and formal models such as the Bell-LaPadula model. The idea of "penetration" appeared in government security testing programs that tried to defeat protections on mainframe systems.

In the 1990s, personal computers and the internet spread. Attack tools became public. The phrase "penetration testing" entered common use. Early tests were mostly network focused: find open ports, find known service flaws, and try public exploits.

In the 2000s, web applications became the main target. The Open Web Application Security Project (OWASP) published its first Top Ten in 2003. The focus shifted from operating system flaws to logic flaws in applications, such as SQL injection (an attack that inserts database commands into input fields) and cross-site scripting (an attack that injects scripts into pages viewed by other users).

In the 2010s, structured methodologies matured. The Penetration Testing Execution Standard (PTES) and NIST SP 800-115 provided repeatable processes. Cloud computing created new targets and new rules. Bug bounty programs paid independent researchers for findings.

In the 2020s, APIs (application programming interfaces, which let software systems talk to each other), mobile apps, and cloud-native systems dominate. The OWASP API Security Top 10 and the OWASP Mobile Application Security Verification Standard (MASVS) reflect this shift. Testing now requires knowledge of identity, containers, and continuous delivery pipelines.

This history matters because each era added a layer. Modern tests still include port scanning, but they also include API logic review, cloud permission analysis, and source-code-aware testing. A beginner should learn the layers in order, not skip the early ones.

---

## 5. Principles that govern every test

Several principles apply to every engagement. Memorize them before learning any tool.

1. Authorization first. No technical action happens before written permission exists. This is the subject of [[Pre-engagement-Activities]].
2. Scope discipline. The tester works only inside the agreed boundary. An asset outside scope stays untouched, even if it looks interesting.
3. Minimum necessary impact. The tester proves a weakness with the least disruptive action. A harmless proof is better than a destructive one.
4. Evidence over claims. A finding without evidence is an opinion. Screenshots, logs, timestamps, and command output support every claim. See [[Evidence-Collection]].
5. Reproducibility. Another person must be able to repeat the steps and get the same result. Vague steps weaken a report.
6. Client communication. Regular updates keep the client informed. Surprises damage trust.
7. Safety of third parties. Systems owned by other organizations are never tested without their own permission.
8. Cleanup. Test artifacts are removed, and systems are restored, unless the client asks to keep evidence.

> [!warning]+ The "minimum necessary impact" rule
>
> A penetration test is not a denial-of-service test unless explicitly authorized. A tester does not crash a production server to prove a flaw. In a lab, a tester might safely demonstrate a crash to learn the mechanism, then restore a snapshot. The difference is authorization and isolation.

---

## 6. The lifecycle at a glance

Every test follows a lifecycle. The lifecycle is not a rigid waterfall. Phases overlap, and testers return to earlier phases when new information appears. The full version is in [[Penetration-Testing-Lifecycle]].

```mermaid
flowchart TD
  A["Pre-engagement and authorization"] --> B["Scope and rules of engagement"]
  B --> C["Reconnaissance"]
  C --> D["Enumeration and attack surface mapping"]
  D --> E["Vulnerability discovery and validation"]
  E --> F["Controlled exploitation"]
  F --> G["Privilege and impact analysis"]
  G --> H["Evidence collection"]
  H --> I["Risk rating and reporting"]
  I --> J["Remediation and retest"]
  J --> C
```

The diagram shows a loop from retest back to reconnaissance. This loop is important. After remediation, a retest may find new information or new scope. Testing is iterative, not a one-time line.

Each phase has inputs, actions, and outputs:

| Phase | Main input | Main action | Main output |
|---|---|---|---|
| Pre-engagement | Client request | Verify authority and goals | Signed agreement |
| Scope and ROE | Agreement | Define assets, windows, contacts | Written rules |
| Reconnaissance | Target names | Collect public and passive data | Target list |
| Enumeration | Target list | Identify services and versions | Service inventory |
| Vulnerability discovery | Service inventory | Find and verify weaknesses | Validated findings |
| Exploitation | Validated findings | Prove impact safely | Proof of access |
| Post-exploitation | Proof of access | Measure reach and impact | Impact map |
| Evidence | All actions | Capture proof | Evidence set |
| Reporting | Evidence and findings | Rate and explain | Report |
| Retest | Report and fixes | Verify remediation | Retest result |

Understanding this table is more valuable than memorizing tool names. Tools change. The flow of inputs and outputs stays stable.

---

## 7. Depth level 1: fundamentals in practice

Imagine a small company that runs a web application on a cloud server. The owner hires a tester. At the fundamentals level, the tester does the following:

1. receives a signed document naming the exact domain and server;
2. checks that the domain belongs to the company;
3. collects public information about the domain;
4. identifies which ports and services are exposed;
5. looks for known weaknesses in those services;
6. tests one weakness carefully to prove impact;
7. records proof;
8. writes a short report with a severity rating and a fix.

This simple version already contains the full lifecycle. A beginner should practice this flow in a home lab before adding complexity. A good starter lab uses a local vulnerable virtual machine (VM), such as a deliberately vulnerable Linux image, on an isolated network with no internet route.

> [!note]+ Lab boundary for this note
>
> All examples in this note are conceptual. When you practice, use a host-only or internal virtual network. Take a snapshot before each test. Never point a scanner at an address you do not control.

---

## 8. Depth level 2: core theory and mechanisms

At the core theory level, a tester needs to understand why testing works the way it does. Three ideas matter most.

First, the attacker's advantage and the defender's disadvantage. An attacker only needs one successful path. A defender must block every path. A penetration test simulates this asymmetry. It asks: which single path succeeds?

Second, the kill chain and attack path. An attack is usually a sequence of steps, not a single action. Reconnaissance leads to entry, entry leads to execution, execution leads to privilege gain, and privilege gain leads to impact. This sequence is formalized in the MITRE ATT&CK framework (a catalog of attacker tactics and techniques). Testing one step in isolation often misses the chain. Two low-severity issues can combine into a high-severity path. This is why chaining matters and why a scanner alone is insufficient.

Third, the control gap. Security controls fail in predictable ways: missing patches, weak configuration, excessive permissions, and missing monitoring. A test maps findings to these categories. That mapping makes remediation concrete. For example, "unpatched service" maps to a patch management control, and "exposed admin panel" maps to a network segmentation control.

Data flow during a test also matters. Information moves from passive sources (public records, certificate logs) to active sources (service responses). It is correlated into a target map. The map drives enumeration. Enumeration produces versions. Versions map to known weaknesses. Weaknesses become validated findings. Findings become evidence. Evidence becomes a report.

---

## 9. Depth level 3: technical internals

A tester must understand what happens on the wire and inside the system. A few examples show why.

When a scanner reports an open port, it is really reporting a Transmission Control Protocol (TCP) response. TCP uses a three-way handshake: the client sends a SYN (synchronize) packet, the server replies with SYN-ACK (synchronize-acknowledge), and the client sends ACK (acknowledge). A tester who understands this can interpret "filtered" versus "closed" versus "open" correctly. Port states are covered in detail in the Enumeration domain.

When a web test finds SQL injection, the mechanism is string concatenation. An application builds a database query by joining user input directly into the query text. The database then treats part of the input as commands. Understanding this mechanism lets a tester craft a minimal, harmless proof, such as a query that returns a known value, instead of a destructive statement.

When a cloud test finds an over-permissive role, the mechanism is an identity policy document (usually written in JSON, JavaScript Object Notation, a text format for data). The policy grants an action such as "read all objects" to a broad set of identities. The tester reads the policy, not just the console display.

When a test checks for a memory corruption flaw, the mechanism is a write past the end of a buffer (a fixed-size memory region). Understanding stack layout, return addresses, and compiler protections is required to judge whether the flaw is exploitable. That depth belongs to the Exploitation domain.

In every case, the technical internals decide three things: whether the finding is real, what impact it can reach, and what proof is safe.

---

## 10. Depth level 4: practical implementation

A tester uses many tools, but a beginner should learn a small set well. The Learning Plan lists the phase tools. This note introduces the pattern with safe lab commands.

Suppose a lab virtual machine has address `192.168.56.10` on an internal network. The tester first confirms reachability:

```bash
# Purpose: confirm the lab host is reachable before any scanning.
# Environment: internal host-only network only.
ping -c 2 192.168.56.10
```

Expected output: two reply lines showing the address and round-trip time. Interpretation: the host is up and the network path works. A common error is "Destination Host Unreachable," which means the VM network is misconfigured or the address is wrong. Limitation: some hosts block Internet Control Message Protocol (ICMP) echo requests, so a failed ping does not prove the host is down. Defensive relevance: monitoring ICMP volume can reveal reconnaissance.

Next, the tester performs a minimal port scan:

```bash
# Purpose: list the most common TCP ports on the lab host.
# Flag -sT uses a normal connect scan, suitable for a lab.
# Flag --open limits output to open ports.
nmap -sT --open -F 192.168.56.10
```

Expected output: a short list of open ports with service names. Interpretation: each open port is an entry point to investigate. Common errors include permission warnings and wrong interface selection. Limitation: a fast scan can miss uncommon ports. Defensive relevance: intrusion detection systems can alert on scan patterns.

Every command in this vault follows the same documentation pattern: purpose, installation, syntax, privileges, flags, example, output, errors, limits, and defensive relevance. Full tool documentation lives in Module 05 (`05-Linux-and-Ethical-Hacking-Tools/`). This domain only explains how each tool serves the testing process.

> [!important]+ Never fabricate output
>
> This vault labels untested output as illustrative. The examples above show typical shapes, not captured results from a real engagement. When you write your own notes and reports, capture real output from your lab and mark validation status honestly.

---

## 11. Depth level 5: advanced practice

At the enterprise level, penetration testing becomes a managed program. Several practices appear.

Continuous testing. Instead of one test per year, organizations run automated checks continuously and manual tests on major releases. This is sometimes called continuous security validation or attack surface management.

Threat-informed testing. Test plans start from real threat intelligence. If a vulnerability is in CISA's Known Exploited Vulnerabilities (KEV) catalog or has a high Exploit Prediction Scoring System (EPSS, a score that estimates exploitation probability) value, it is tested first. These sources are described in the Vulnerability Analysis domain.

Purple team exercises. The tester works with the blue team to measure detection coverage. The output is not just a finding list but a set of detection improvements. See [[Red-Team-vs-Blue-Team-vs-Purple-Team]].

Automation and orchestration. Test steps are scripted in Python or driven by frameworks. Automation increases repeatability but can create noise. A skilled tester reviews automated output manually.

Careers and certifications. Common credentials include Offensive Security Certified Professional (OSCP), Certified Ethical Hacker (CEH), and GIAC Penetration Tester (GPEN). These prove baseline knowledge, not competence. Real competence comes from practice, reporting, and ethical judgment.

Legal and ethical maturity. Senior testers handle difficult questions: what if a finding exposes personal data, what if a client asks to skip a scope check, what if a critical flaw is found on a Friday. These questions have no tool answer. They have process answers, which are developed in [[Professional-Ethics-and-Legal-Responsibilities]].

---

## 12. Decision points, dependencies, and completion criteria

A test contains many decision points. Recognizing them is a core skill.

- Decide whether an asset is in scope before touching it.
- Decide whether to report a suspicious scanner result as a finding or verify it first.
- Decide whether a proof is safe enough to run in the current environment.
- Decide when to stop and invoke an emergency contact.
- Decide whether a retest is a full repeat or a targeted check.

Dependencies between phases are strict. Reconnaissance feeds enumeration. Enumeration feeds vulnerability analysis. Exploitation depends on a validated weakness. Reporting depends on evidence. Skipping ahead produces weak work.

> [!important]+ Completion criteria for understanding this note
>
> You have completed this topic when you can: define penetration testing in your own words; explain why it exists; name the ten lifecycle phases in order; state three principles that govern every test; distinguish a vulnerability from a risk; and describe one safe lab exercise. If you cannot do these, reread the relevant sections before moving on.

Common mistakes made by beginners include the following:

- Starting to scan before confirming authorization.
- Treating a scanner report as proof.
- Using a destructive proof when a harmless one works.
- Writing a report that lists tools instead of business impact.
- Testing an out-of-scope asset because it "looked interesting."
- Forgetting to capture evidence during the test.

Avoiding these mistakes is mostly a matter of discipline, not technical skill.

---

## 13. How this note connects to the rest of Module 01

This note is the entry point. The next notes divide the subject into two groups. The fundamentals group explains assessment types, box models, internal versus external testing, and testing by target (network, web, API, mobile, cloud, wireless, physical). The lifecycle group explains each phase in depth, plus evidence, risk, reporting, retesting, ethics, workflow examples, and completion criteria.

Suggested reading order:

1. [[Security-Assessment-vs-Vulnerability-Assessment-vs-Penetration-Testing]]
2. [[Types-of-Penetration-Testing]]
3. [[Black-Box-Testing]], [[White-Box-Testing]], [[Gray-Box-Testing]]
4. [[Internal-vs-External-Penetration-Testing]]
5. [[Network-Penetration-Testing]] through [[Physical-Security-Assessment]]
6. [[Red-Team-vs-Blue-Team-vs-Purple-Team]]
7. [[Penetration-Testing-Lifecycle]] and the remaining lifecycle notes
8. [[Engagement-Workflow-Examples]] and [[Phase-Completion-Criteria]]

Prerequisite modules use path text, not wiki links: `01-Networking-Fundamentals/`, `05-Linux-and-Ethical-Hacking-Tools/`, and `07-Web-Security/`.

---

## References

- [NIST Special Publication 800-115, Technical Guide to Information Security Testing and Assessment](https://csrc.nist.gov/pubs/sp/800/115/final) — NIST, 2008. Accessed 2026-11-26.
- [OWASP Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/) — OWASP. Accessed 2026-11-26.
- [OWASP Top 10](https://owasp.org/www-project-top-ten/) — OWASP, 2025 edition. Accessed 2026-11-26.
- [Penetration Testing Execution Standard](https://www.pentest-standard.org/) — PTES contributors. Accessed 2026-11-26.
- [MITRE ATT&CK](https://attack.mitre.org/) — MITRE. Accessed 2026-11-26.
- [FIRST CVSS v4.0](https://www.first.org/cvss/v4.0/) — FIRST, 2023. Accessed 2026-11-26.
- [CISA Known Exploited Vulnerabilities Catalog](https://www.cisa.gov/known-exploited-vulnerabilities-catalog) — CISA. Accessed 2026-11-26.
- [FIRST EPSS](https://www.first.org/epss/) — FIRST. Accessed 2026-11-26.
