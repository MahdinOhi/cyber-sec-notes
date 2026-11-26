---
title: Internal vs External Penetration Testing
aliases:
  - Internal and External Penetration Testing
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

# Internal vs External Penetration Testing

> [!info]+ Key idea
>
> External testing starts outside the perimeter and answers what an internet attacker can reach. Internal testing starts inside the network and answers how far an attacker with a foothold can go. Both are needed because many real attacks begin with a stolen account or an already-compromised device.

> [!warning]+ Authorization boundary
>
> An internal test needs its own written authorization. Being physically inside an office or connected to a network does not grant permission to test. Use an isolated lab segment or a clearly approved production window with a stop procedure.

---

## 1. Definition

An external penetration test starts from outside the organization's network boundary. The tester uses public networks and sees only services exposed to the internet. It answers: can an outsider break in?

An internal penetration test starts from inside the network boundary. The tester has a connection to the internal network, often through a laptop on the office network, a virtual machine in the cloud virtual private cloud (VPC, an isolated cloud network), or a granted user account. It answers: if an attacker is already inside, what can they reach?

The position is separate from the box model. An external test can be black, gray, or white box. An internal test can also be any of the three. [[Types-of-Penetration-Testing]] explains the axes.

---

## 2. Why both exist

External testing exists because the perimeter is the first line of defense. Firewalls, public addresses, websites, and gateways are what outsiders touch. A test from outside verifies that these controls work.

Internal testing exists because the perimeter is often already breached in real incidents. Phishing, stolen credentials, malicious insiders, and compromised laptops give attackers an internal position. Once inside, they exploit weak segmentation, excessive trust, and poor monitoring. An external-only test completely misses this class of risk.

A well-known principle in security is that the inside of a network is often softer than the outside. Internal systems may assume that anything on the local network is trusted. Internal testing exposes that assumption.

> [!note]+ Complementary value
>
> A company can pass an external test with no findings and still be critically exposed internally. The reverse is also possible. Only running both gives a complete picture.

---

## 3. Scope differences

External scope usually includes:

- Public domains and subdomains.
- Public address ranges.
- Internet-facing websites and APIs.
- Public cloud services owned by the organization.
- Mail and remote access gateways.

Internal scope usually includes:

- Internal network segments.
- Internal servers and workstations in the lab.
- Directory services such as Active Directory.
- Internal file shares and databases.
- Internal applications not exposed publicly.

Exclusions matter in both. External scope must exclude third-party services that merely host the organization's content. Internal scope must exclude systems owned by other tenants or business units that did not authorize testing.

Rules of engagement must state the starting point, allowed tools, testing windows, and emergency contacts for each type separately. One document can cover both if it clearly separates them.

---

## 4. Inputs, outputs, and lifecycle effects

External test inputs: public identifiers, approved address list, written rules.
External outputs: perimeter findings, exposed services, detection gaps at the edge.

Internal test inputs: network connection, granted account, internal address ranges, written rules.
Internal outputs: internal exposure map, privilege boundary findings, lateral movement paths, internal detection gaps.

The lifecycle in [[Penetration-Testing-Lifecycle]] changes as follows:

- Reconnaissance: external relies on public sources; internal relies on network discovery and existing documentation.
- Enumeration: external enumerates exposed ports; internal enumerates internal protocols and identity stores.
- Vulnerability analysis: external focuses on perimeter services; internal focuses on misconfiguration and trust.
- Exploitation: external proves perimeter entry; internal proves reach and privilege change.
- Reporting: each states its own starting position and limitations.

```mermaid
flowchart TD
  A["Engagement goal"] --> B{"Starting position?"}
  B -->|Outside| C["External test public surface"]
  B -->|Inside| D["Internal test network surface"]
  C --> E["Perimeter findings"]
  D --> F["Internal exposure findings"]
  E --> G["Combined report"]
  F --> G
```

The diagram shows a decision point at the start. The choice of position determines which surface is examined. The two result sets combine into one report when both tests are commissioned.

---

## 5. Depth level 1: fundamentals in practice

A beginner can simulate both positions in a home lab.

External simulation: place one virtual machine on a "public" network segment that represents the internet. From it, interact only with a second machine that represents the perimeter server. Record what is visible. This models an outside attacker.

Internal simulation: place a third virtual machine on an "internal" segment behind the perimeter. From it, enumerate the internal network. Record services that were invisible from the outside.

A simple host discovery command on the internal segment:

```bash
# Purpose: discover live hosts on the authorized internal lab segment.
nmap -sn 192.168.60.0/24
```

Expected output: responding hosts and vendor information. Interpretation: each host is a potential internal target. Common errors: wrong segment. Limitation: some hosts block ICMP. Defensive relevance: internal monitoring should detect sweeps.

The lesson: the same organization looks different from the two positions.

---

## 6. Depth level 2: core theory

The key theory is the trust boundary. A trust boundary is a line where systems assume different levels of trust. The network perimeter is one trust boundary. Between departments can be others. A firewall enforces a boundary; segmentation divides internal networks into zones.

External testing probes the outer boundary. Internal testing probes inner boundaries and the assumption that internal traffic is safe.

Another concept is exposure versus vulnerability. An externally exposed service with a flaw is high priority because it is directly reachable. The same service visible only internally may be lower priority if few people can reach it. Position determines exposure, and exposure determines risk.

A third concept is defense in depth. Even if an attacker is inside, layered controls should limit movement: segmentation, least privilege, authentication, and logging. Internal testing verifies these layers.

---

## 7. Depth level 3: technical internals

External internals:

- Network address translation hides internal hosts behind a public address.
- Firewalls filter ports and may drop probes silently.
- Web application firewalls inspect HTTP requests and block suspicious patterns.
- Domain Name System and certificates reveal public names.
- Content delivery networks may hide the true origin server.

Internal internals:

- Server Message Block (SMB) exposes file shares and identity information.
- Lightweight Directory Access Protocol (LDAP) queries directory services.
- Internal DNS reveals hostnames of internal systems.
- Dynamic Host Configuration Protocol (DHCP) and routing tables reveal network layout.
- Windows domains use Kerberos tickets and domain controllers for authentication.
- Trust relationships between domains can be abused if misconfigured.

A tester must understand these protocols to interpret enumeration output. Full protocol detail belongs to `01-Networking-Fundamentals/` and Module 04.

---

## 8. Depth level 4: practical implementation in a lab

Exercise: compare external and internal views of a lab web server.

External view from the "public" machine:

```bash
# Purpose: enumerate the lab perimeter server from outside.
nmap -sV --open 192.168.50.10
```

Expected output: only web ports, because the firewall hides the rest. Interpretation: the outside view is narrow.

Internal view from the "internal" machine:

```bash
# Purpose: enumerate the same lab server from the internal segment.
nmap -sV --open 192.168.60.10
```

Expected output: web ports plus internal services such as a database or file share. Interpretation: the internal view is wide. Defensive relevance: segmentation should block internal access to the database from user segments.

Step 3, record both outputs side by side and write one finding for each service that should not be reachable. State the position for each. This demonstrates that position changes the attack surface.

> [!important]+ Illustrative outputs
>
> These outputs are illustrative shapes. Run the commands in your isolated lab and record real results. Mark any untested example as illustrative.

---

## 9. Depth level 5: advanced practice

At an advanced level, internal and external tests are combined into assumed-breach scenarios. The client grants an internal position but tells the tester to pretend the goal is a specific asset. This measures detection and response under realistic conditions.

Cloud changes the model. A cloud environment has no simple "inside" because workloads and identities span regions and services. The internal position becomes a granted identity with certain permissions. See [[Cloud-Penetration-Testing]].

Hybrid environments combine on-premises networks and cloud. A tester may move from an internal on-premises network into cloud resources through federated identity. Trust between the two becomes the target.

Purple team exercises use both positions to measure different detection capabilities: perimeter alerts from external tests, and endpoint or network alerts from internal tests.

Reporting must separate positions clearly. A reader should never be confused about where a test started. Ambiguity here can exaggerate or hide real risk.

---

## 10. Common mistakes, decision points, and completion criteria

Common mistakes:

- Running an internal test without separate authorization.
- Assuming internal access allows testing any internal system.
- Ignoring third-party systems visible on the internal network.
- Treating internal findings as if found from the internet.
- Skipping the external test because internal "is more realistic."

Decision points:

- Which position best answers the client's question?
- Is a second position needed for a complete picture?
- Which internal segments are in scope?
- How is an unexpected internal system handled?

Completion criteria for this note:

1. Define both positions.
2. Explain why both are needed.
3. Name two internal protocols and two external controls.
4. Describe a safe lab comparison exercise.

---

## 11. Connection to Module 01

This note develops the position axis from [[Types-of-Penetration-Testing]]. It relates to [[Black-Box-Testing]], [[White-Box-Testing]], and [[Gray-Box-Testing]]. Target-specific views are in [[Network-Penetration-Testing]] and [[Cloud-Penetration-Testing]]. Starting positions are a key decision in [[Engagement-Workflow-Examples]].

Prerequisite reading uses path text: `01-Networking-Fundamentals/` for TCP, DNS, and routing, `03-Network-Security/` for firewalls and segmentation.

---

## References

- [NIST Special Publication 800-115, Technical Guide to Information Security Testing and Assessment](https://csrc.nist.gov/pubs/sp/800/115/final) — NIST, 2008. Accessed 2026-11-26.
- [Penetration Testing Execution Standard](https://www.pentest-standard.org/) — PTES contributors. Accessed 2026-11-26.
- [MITRE ATT&CK](https://attack.mitre.org/) — MITRE. Accessed 2026-11-26.
- [NIST Cybersecurity Framework](https://www.nist.gov/cyberframework) — NIST. Accessed 2026-11-26.
- [CIS Controls](https://www.cisecurity.org/controls) — Center for Internet Security. Accessed 2026-11-26.
