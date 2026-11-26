---
title: Basic Network Scan Scenario
aliases:
  - Basic Network Scan Lab Exercise
tags:
  - penetration-testing
  - practice-scenario
  - network-scanning
  - nmap
type: scenario
status: reviewed
created: 2026-11-26
updated: 2026-11-26
category: Module 10 Practice Scenarios
difficulty: Beginner
---

# Basic Network Scan Scenario

This scenario teaches host discovery on an isolated lab network. You use Nmap to find which addresses have live hosts. You learn why a ping sweep and a port scan are different activities. You also learn to read port states without claiming more than the output proves.

> [!info]+ Key idea
>
> Host discovery answers "is anything there". A port scan answers "what is listening". Doing the first before the second saves time and keeps the test inside scope. A scan result is evidence of a network response, not proof of a vulnerability.

Code validation label: NOT_TESTED. Commands were reviewed against official documentation but were not executed in a live lab during writing.

---

## Scenario Title

Host Discovery and First Pass Port Scan of the Isolated `10.10.30.0/24` Lab Segment.

Nmap is a free network discovery and security auditing tool. The Nmap Project publishes it under the Nmap Public Source License (NPSL). That licence generally allows end users to download and use Nmap for free. It restricts embedding Nmap in commercial products. This licence position was verified from the official Nmap legal notice on 2026-11-26.

The lab segment holds several virtual machines. Some answer to Internet Control Message Protocol (ICMP) echo requests. Some do not. Some filter their ports. Your job is to build a reliable host list before any deeper enumeration.

---

## Difficulty Level

| Attribute | Value |
|---|---|
| Overall difficulty | Beginner |
| Prior knowledge needed | IPv4 addresses, subnet masks, basic command line |
| New concepts introduced | Host discovery, ICMP sweep, ARP discovery, TCP port states, scan rate |
| Technical risk in lab | Low, provided the rate limit and scope are respected |

The commands are short but the interpretation is not. A beginner often reads `open` as "vulnerable". It only means that a service accepted a connection attempt. Learning this distinction early prevents serious reporting errors later.

---

## Estimated Completion Time

| Activity | Time |
|---|---|
| Verify authorization and network isolation | 15 minutes |
| Run host discovery with two methods | 40 minutes |
| Run a first pass port scan on live hosts | 45 minutes |
| Record and interpret port states | 40 minutes |
| Write the host inventory | 30 minutes |
| Total | About 170 minutes |

Nmap can finish the technical work in seconds. The time is spent on reading and recording. That is deliberate. Speed is not a learning goal in this exercise.

---

## Learning Objectives

After finishing this scenario you can:

1. Explain why host discovery comes before port scanning.
2. Run an ICMP-based discovery sweep with Nmap on a lab network.
3. Explain why Address Resolution Protocol (ARP) discovery works only on a local network segment.
4. Interpret the port states open, closed, filtered, and unfiltered.
5. Explain the difference between a TCP connect scan and a SYN scan at a high level.
6. Apply a rate limit to a scan and explain why it matters.
7. Build a host inventory with addresses, states, and evidence.
8. State what a port scan does not prove.

---

## Background Story

Aster Range Academy wants to document the devices on a training segment. The segment was built over several terms and nobody has a complete list. The academy authorizes a basic discovery exercise under AUTH-2026-11-025. The goal is inventory, not exploitation.

Your team must produce a host inventory. For each live host you record the address, the discovery method that found it, and the ports that responded. You must also record hosts that did not respond. A negative result is part of an inventory.

The instructor has intentionally configured one host to ignore ICMP. Another host filters most ports. These choices teach you that a single discovery method gives an incomplete picture.

---

## Lab Architecture

The lab uses a student VM on the same virtual switch as four target VMs. The switch has no internet gateway. Nmap runs from the student VM with no special privileges for connect scans. SYN scans need raw packet privileges on most systems, so this first scenario uses the connect scan by default.

```mermaid
flowchart TD
  A["Student VM 10.10.30.10"] --> B["Isolated lab switch"]
  B["Isolated lab switch"] --> C["Host A 10.10.30.21 ICMP responsive"]
  B["Isolated lab switch"] --> D["Host B 10.10.30.22 ICMP silent"]
  B["Isolated lab switch"] --> E["Host C 10.10.30.23 filtered ports"]
  B["Isolated lab switch"] --> F["Host D 10.10.30.24 minimal services"]
  A["Student VM 10.10.30.10"] --> G["Nmap scan engine"]
  G["Nmap scan engine"] --> H["Evidence folder"]
```

The diagram shows four targets with different behaviours. Host A answers ping. Host B ignores it but still has services. Host C drops most inbound packets. Host D answers with a small service set. The student VM writes evidence locally.

---

## Required Software

| Software | Purpose | Availability and licence status on 2026-11-26 |
|---|---|---|
| Nmap | Host discovery and port scanning | Free for end users under NPSL. Verified from official Nmap legal notice on 2026-11-26. |
| `tcpdump` or Wireshark | Confirm traffic stays in the lab | Free open-source tools. Confirm package availability. |
| Text editor | Build the inventory | Any local editor. No licence concern. |

Install Nmap from your operating system package manager or from the official Nmap download page. Do not use an unverified mirror. On Windows, Nmap installs Npcap for packet capture. Npcap has its own licence. The official notice states that Windows packages containing Npcap may not be redistributed without special permission. That detail does not affect normal personal use in a lab.

---

## Network Topology

| Host | Address | Behaviour |
|---|---|---|
| Student VM | 10.10.30.10 | Scan source |
| Host A | 10.10.30.21 | Answers ICMP and common TCP ports |
| Host B | 10.10.30.22 | Ignores ICMP, answers TCP |
| Host C | 10.10.30.23 | Filters most TCP ports |
| Host D | 10.10.30.24 | Small service set |
| Isolated network | 10.10.30.0/24 | No internet gateway |

Verify isolation before you scan. Run a traceroute to a well-known public address. If the packet leaves the virtual switch, stop the exercise. Use a local check instead. Isolation is a control, and you must confirm controls rather than assume them.

Confirm your own address with `ip addr` on Linux or `ipconfig` on Windows. Scanning from the wrong interface produces confusing results.

---

## Scope and Authorization

> [!warning]+ Authorization boundary
>
> Scan only 10.10.30.0/24. Keep the rate at or below the agreed limit. Do not scan the host machine, the gateway, or any address outside the lab segment. Do not exploit any service found.

Authorization AUTH-2026-11-025 states:

- Authorized assets: the 10.10.30.0/24 virtual segment.
- Authorized actions: ICMP discovery, ARP discovery, TCP connect scan, and version detection on discovered ports.
- Rate limit: no more than 100 packets per second from one source.
- Authorized window: the practical session.
- Prohibited actions: exploitation, denial of service, scanning outside the segment, and vulnerability scripts.
- Escalation: instructor contact is in the lab handbook.
- Emergency stop: instructor can halt all activity.

The rate limit is part of the rules of engagement. A scan that ignores it is out of scope even if the addresses are in scope. Write the limit in your evidence header.

---

## Initial Conditions

Confirm these before you start:

1. Your VM has address 10.10.30.10 and is attached to the lab switch.
2. Nmap is installed and reports its version with `nmap --version`.
3. The traceroute check shows no route outside the lab.
4. The four target VMs are running at their clean snapshots.
5. Your evidence folder exists.

If a target is not running, ask the instructor. Do not treat a powered-off VM as an interesting discovery result. It is a broken lab condition.

---

## Starting Information

```text
Engagement: ATR-2026-025
Client: Aster Range Academy (fictional)
Network: 10.10.30.0/24
Scanner: 10.10.30.10
Authorization: AUTH-2026-11-025
Max rate: 100 packets per second
Deliverable: host inventory with port states
```

The brief gives the network range but no host list. You must discover the hosts. Do not ask for the list and do not guess addresses from the target names in the architecture diagram. That diagram is for explanation. Your evidence must come from the scan.

---

## Reconnaissance Tasks

Start with a simple ping sweep. The `-sn` flag tells Nmap to discover hosts without scanning ports.

```bash
nmap -sn --max-rate 100 10.10.30.0/24
```

Purpose: find hosts that answer ICMP echo requests. No special privileges are needed. The `--max-rate` flag caps packets per second. Expected output lists responsive addresses and a count of hosts found. This output is illustrative, not captured from a real run. Host A should appear. Host B may not appear because it ignores ICMP.

Now use ARP discovery. Address Resolution Protocol (ARP) maps an IPv4 address to a hardware address on the local network. It works only when the scanner is on the same link as the target. The `-PR` flag selects it.

```bash
nmap -sn -PR --max-rate 100 10.10.30.0/24
```

Purpose: discover hosts through ARP replies. Privileges: usually requires raw packet access on Linux. Expected output may include Host B even though it ignored ICMP. If the command fails due to permissions, run it with the lab account approved by the instructor or use `sudo` only in the isolated lab.

Compare the two outputs. Write down which hosts appeared in both and which appeared in one. The difference is your first real finding. It shows why a tester uses more than one discovery method.

Each method has a clear limit. ICMP discovery depends on the target answering echo requests. Many systems disable that answer. ARP discovery depends on sharing a link with the target. A router separates links, so ARP cannot cross it. On this flat virtual switch both conditions hold. In a routed network you would need other discovery probes. State those limits in your report rather than implying that one sweep found everything.

Check your own traffic with `tcpdump` if it is available. A short capture confirms that packets stay on the lab switch.

```bash
sudo tcpdump -ni any -c 20 'icmp or arp'
```

Purpose: capture a small sample of discovery traffic. The `-c 20` flag stops after twenty packets. Expected output shows ICMP or ARP packets with lab addresses. If you see addresses outside 10.10.30.0/24, stop the exercise.

---

## Enumeration Tasks

Port scanning identifies which TCP ports accept connections. Nmap reports states rather than simple yes or no answers.

Run a connect scan against the live hosts you discovered. The `-sT` flag selects a TCP connect scan. It completes the normal three-way handshake using the operating system network stack. It usually needs no raw packet privileges.

```bash
nmap -sT --max-rate 100 -p 1-1000 10.10.30.21,10.10.30.22,10.10.30.23,10.10.30.24
```

Purpose: scan the first 1000 TCP ports on each discovered host. Expected output shows a state for every scanned port. Nmap normally prints only ports that are not closed, plus a summary. This output is illustrative.

Learn the four common states:

- open: the target accepted a connection on that port.
- closed: the target replied with a reset. The port is reachable but no service accepts it.
- filtered: Nmap cannot tell whether the port is open because packets are dropped.
- unfiltered: the port is reachable but Nmap cannot determine open or closed without more tests.

A closed port is not a vulnerability. It is useful information because it proves the host is reachable. A filtered port is also not a vulnerability. It may indicate a firewall rule.

Add service detection with `-sV` on the ports that answered.

```bash
nmap -sT -sV --max-rate 100 -p 21,22,80,139,445 10.10.30.21,10.10.30.24
```

Purpose: ask Nmap to probe open ports for service names and versions. Expected output adds a VERSION column. Service detection sends protocol-specific probes. It is still inside the authorized action list. This output is illustrative.

Review [[Nmap-for-Enumeration]] for a full explanation of flags. Do not repeat the whole tool reference in your report. Cite it instead.

A full walkthrough of this lab is in [[Basic-Network-Scan-Solution]]. Consult it only after you have written your own inventory. Reading it first removes the learning value.

---

## Vulnerability Analysis Tasks

A port list is not a vulnerability list. Record facts and questions.

Valid notes include:

- Port 22 is open on one host. A later phase can check the service version.
- Several ports are filtered on one host. A firewall may be present.
- One host answered ARP but not ICMP. Discovery method choice affected the result.

Invalid notes include:

- The host is vulnerable because port 80 is open.
- The firewall is misconfigured because ports are filtered.
- The service is outdated because Nmap printed a version string.

Each invalid note skips a validation step. Keep your inventory factual. A reviewer must be able to trace every line to scan output.

---

## Exploitation Validation Tasks

No exploitation is authorized. A connect scan opens and closes a normal TCP connection. It does not execute code, authenticate, or change application data. It still creates connection logs on the target. That is why scope and rate matter.

Record the phrase "no exploit executed" in your notes. If a classmate suggests testing a found service, remind them that this scenario covers discovery only. Exploitation belongs in a later module with its own authorization.

---

## Privilege Analysis Tasks

Not applicable. You did not authenticate to any host. You hold no account and no token. There is no privilege boundary to examine.

Write one sentence in your summary stating that no credentials were used. Connect scans can produce logs that show an anonymous source address. That is the expected trace.

---

## Evidence Collection Tasks

Save raw Nmap output in its native formats. Nmap can write normal text, greppable text, and XML.

```bash
nmap -sT --max-rate 100 -oA lab-scan-01 10.10.30.0/24
```

Purpose: save three files with one prefix. The `-oA` flag writes normal, greppable, and XML output. Expected output is a short status line and three files named `lab-scan-01.nmap`, `lab-scan-01.gnmap`, and `lab-scan-01.xml`. This output is illustrative.

Keep the XML file unchanged. It is the machine-readable evidence. Write your interpretation in a separate markdown file.

```text
evidence/
  discovery-icmp.nmap
  discovery-arp.nmap
  lab-scan-01.nmap
  lab-scan-01.gnmap
  lab-scan-01.xml
  inventory.md
```

Add a header comment to each file with the date, the command, the authorization reference, and the rate limit. Do not edit the body. If you need to annotate, put the annotation in `inventory.md`.

---

## Reporting Tasks

Build an inventory table with columns for address, discovery method, port state summary, and evidence file. Add a short paragraph explaining the two discovery methods.

Include a methods statement:

```text
Discovery and scanning were performed from 10.10.30.10 against 10.10.30.0/24
under AUTH-2026-11-025. Rate was capped at 100 packets per second.
No exploitation was attempted. No system outside the segment was contacted.
```

Include a limitations statement. Say that ICMP-silent hosts can be missed. Say that filtered ports hide service state. Say that a scan shows a moment in time. These limits are normal.

Have a peer verify one row against the XML file. If the row cannot be found, correct it.

---

## Expected Observations

A correct submission shows at least three live hosts. It shows one host discovered by ARP but not by ICMP. It shows a few open ports and several closed or filtered ports.

You should see at least one discrepancy between the two discovery methods. That is intentional. A submission with identical discovery results may have missed a host.

You should not see a vulnerability rating. If your inventory contains severity scores, you have moved into a later phase. Remove them.

---

## Hints

Use `--max-rate` on every scan. It makes the rate limit visible in the command itself.

Run discovery before port scanning. It reduces the number of addresses in later commands.

Keep the scan range narrow. A smaller range is easier to explain and review.

Read the port state summary at the end of Nmap output. It counts states and helps you check your table.

If a host disappears between runs, check whether the VM is still powered on. Lab instability is common.

---

## Common Mistakes

Scanning outside the authorized segment. The host machine and gateway are not in scope.

Ignoring the rate limit. A fast scan is not a better scan. It is a noisier scan.

Reading `open` as `vulnerable`. These are different claims.

Skipping ARP discovery. ICMP alone misses hosts in this lab.

Editing raw output to make it tidy. Raw evidence must stay raw.

Forgetting the authorization reference. Every artifact needs one.

---

## Cleanup Instructions

1. Save all evidence files in the evidence folder.
2. Close terminal sessions holding scan output.
3. Restore the student VM snapshot if the instructor requests it.
4. Confirm that no background scan is still running. Check with `ps` on Linux or Task Manager on Windows.
5. Delete temporary files outside the evidence folder.
6. Do not publish the inventory outside the course.

```powershell
Get-Process nmap -ErrorAction SilentlyContinue | Select-Object Id,ProcessName
```

Purpose: confirm no Nmap process remains. Privileges: none. Expected output is empty after cleanup. This output is illustrative.

---

## Discussion Questions

1. Why can a host answer ARP but ignore ICMP?
2. What does a `closed` port prove about the target?
3. Why does a `filtered` port create uncertainty?
4. How does a rate limit protect an assessment?
5. What is the difference between discovery and enumeration?
6. Why must raw evidence stay unedited?
7. What would you change if the scope included 500 hosts?

---

## Further Learning Resources

- [[Basic-Network-Scan-Solution]] — instructor walkthrough, read after completing your own work.
- [[Nmap-for-Enumeration]] — flag reference and scan mechanics.
- [[Scanning-Techniques-Concepts]] — theory of discovery methods.
- [[TCP-Port-States]] — detailed state interpretation.
- [[False-Positives-and-False-Negatives]] — why scan results can mislead.
- `05-Linux-and-Ethical-Hacking-Tools/` — command line setup for Nmap.

---

## References

- [Nmap Reference Guide](https://nmap.org/book/man.html) — Nmap Project. Accessed 2026-11-26.
- [Nmap Legal Notices](https://nmap.org/book/man-legal.html) — Nmap Project. Accessed 2026-11-26.
- [RFC 792 — Internet Control Message Protocol](https://www.rfc-editor.org/rfc/rfc792) — IETF. 1981. Accessed 2026-11-26.
- [RFC 826 — Ethernet Address Resolution Protocol](https://www.rfc-editor.org/rfc/rfc826) — IETF. 1982. Accessed 2026-11-26.
- [RFC 9293 — Transmission Control Protocol](https://www.rfc-editor.org/rfc/rfc9293) — IETF. 2022. Accessed 2026-11-26.
- [RFC 1918 — Address Allocation for Private Internets](https://www.rfc-editor.org/rfc/rfc1918) — IETF. 1996. Accessed 2026-11-26.
- [NIST SP 800-115 — Technical Guide to Information Security Testing and Assessment](https://csrc.nist.gov/pubs/sp/800/115/final) — NIST. 2008. Accessed 2026-11-26.
