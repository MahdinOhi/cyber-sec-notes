---
title: TCP Service Scan Scenario
aliases:
  - TCP Service Scan Lab Exercise
tags:
  - penetration-testing
  - practice-scenario
  - network-scanning
  - tcp
type: scenario
status: reviewed
created: 2026-11-26
updated: 2026-11-26
category: Module 10 Practice Scenarios
difficulty: Intermediate
---

# TCP Service Scan Scenario

This scenario teaches TCP scanning and service version detection on an isolated lab network. You compare scan types, read port states, and collect banners. You learn what each scan type reveals and what logs it leaves.

> [!info]+ Key idea
>
> A SYN scan and a connect scan can produce similar port lists but different logs. Version detection adds a second layer of probes. Each extra probe increases information and increases noise. Choose deliberately.

Code validation label: NOT_TESTED. Commands were reviewed against official documentation but were not executed in a live lab during writing.

---

## Scenario Title

TCP Port State and Service Version Mapping of Lab Host `10.10.30.41`.

TCP is a connection-oriented transport protocol. Before data flows, a client and server complete a three-way handshake with SYN, SYN-ACK, and ACK segments. Scanning techniques exploit the expected replies to infer port state. Understanding that mechanism is the difference between running a command and interpreting it.

The lab target is a single virtual machine at 10.10.30.41. The authorization permits TCP scanning and banner reading. It does not permit exploitation or authentication attempts.

---

## Difficulty Level

| Attribute | Value |
|---|---|
| Overall difficulty | Intermediate |
| Prior knowledge needed | Basic network scanning from [[Basic-Network-Scan-Scenario]] |
| New concepts introduced | SYN scan, connect scan, TCP flags, banner grabbing, service probes |
| Technical risk in lab | Moderate within the lab. Scan noise is controlled by rate limits. |

This scenario is intermediate because you must reason about packet behaviour. You are not only running Nmap. You are predicting what the target will send back and explaining the result.

---

## Estimated Completion Time

| Activity | Time |
|---|---|
| Review authorization and scan mechanism | 25 minutes |
| Run SYN and connect scans and compare | 50 minutes |
| Run version detection on selected ports | 40 minutes |
| Collect banners manually | 35 minutes |
| Interpret and write the service table | 40 minutes |
| Total | About 190 minutes |

Allow time for troubleshooting privileges. SYN scans need raw packet capability. Your lab account may need a specific group or a controlled `sudo` rule. Ask the instructor rather than weakening system permissions globally.

---

## Learning Objectives

After finishing this scenario you can:

1. Describe the TCP three-way handshake in three steps.
2. Explain how a SYN scan infers port state without completing a connection.
3. Explain how a connect scan differs from a SYN scan in mechanism and logging.
4. Interpret open, closed, filtered, and unfiltered results with confidence.
5. Run version detection and explain what probes it sends.
6. Read a service banner with Netcat in a lab only.
7. Compare automated version output with a manual banner.
8. State the limitations of banner-based identification.

---

## Background Story

Aster Range Academy wants a service inventory for one training server. The academy has already completed a basic host discovery exercise. Now they want to know which TCP services are listening and how they identify themselves. Authorization AUTH-2026-11-026 covers this work.

The target VM hosts a small set of services. Some are standard. Some run on non-standard ports. One service returns a custom banner that does not match its real function. That mismatch teaches you to verify instead of trusting a single string.

Your deliverable is a service table. For each port you record the state, the detected service, the banner, and your confidence.

---

## Lab Architecture

The lab uses a student VM and one target VM on an isolated switch. The student VM runs Nmap and Netcat. The target logs connections locally. The instructor can show those logs during the review so students can see the difference between scan types.

```mermaid
flowchart TD
  A["Student VM 10.10.30.12"] --> B["Isolated lab switch"]
  B["Isolated lab switch"] --> C["Target VM 10.10.30.41"]
  C["Target VM 10.10.30.41"] --> D["TCP listener 22"]
  C["Target VM 10.10.30.41"] --> E["TCP listener 80"]
  C["Target VM 10.10.30.41"] --> F["TCP listener 8080 custom banner"]
  C["Target VM 10.10.30.41"] --> G["Local connection log"]
  A["Student VM 10.10.30.12"] --> H["Nmap and Netcat"]
```

The diagram shows three listeners. Port 22 and port 80 are conventional. Port 8080 runs a service with a custom banner. The connection log is the defensive view. A professional tester understands both the offensive output and the defensive trace.

---

## Required Software

| Software | Purpose | Availability and licence status on 2026-11-26 |
|---|---|---|
| Nmap | SYN and connect scans, version detection | Free for end users under NPSL. Verified 2026-11-26 from official legal notice. |
| Netcat (`nc`) | Manual banner reading | Free open-source tool on most Linux systems. Confirm variant and package. |
| `tcpdump` | Observe scan traffic locally | Free open-source tool. Confirm package availability. |
| Text editor | Build the service table | Any local editor. No licence concern. |

Different Netcat variants exist. Some use `-nvv`, others use `-v`. Check `nc -h` on your system before you rely on flags. Use the lab image supplied by the instructor to avoid variation.

---

## Network Topology

| Host | Address | Role |
|---|---|---|
| Student VM | 10.10.30.12 | Scan source |
| Target VM | 10.10.30.41 | TCP services and connection log |
| Isolated network | 10.10.30.0/24 | No internet gateway |
| Scope | Single target address | No neighbouring hosts in this exercise |

Verify that 10.10.30.41 is the assigned target. Scanning a neighbouring student's VM would be out of scope even though it sits on the same segment. Write the exact address in your evidence header.

Check that the connection log on the target is enabled. The instructor usually enables it before the session. You will use it in the discussion phase.

---

## Scope and Authorization

> [!warning]+ Authorization boundary
>
> Scan only TCP ports on 10.10.30.41. Do not scan UDP in this exercise. Do not send authentication data. Do not use exploit scripts. Keep the packet rate at or below 100 per second.

Authorization AUTH-2026-11-026 states:

- Authorized assets: TCP services on 10.10.30.41.
- Authorized actions: SYN scan, connect scan, version detection, and passive banner reading.
- Rate limit: 100 packets per second.
- Authorized window: the practical session.
- Prohibited actions: exploitation, credential submission, UDP scanning, and scanning other hosts.
- Defensive access: the instructor may show target logs during review.
- Emergency stop: instructor can halt activity.

Note that banner reading is limited to the first line or greeting. Do not issue application commands. For example, reading an SSH version string is allowed. Attempting a login is not.

---

## Initial Conditions

Confirm these before you start:

1. Your VM has address 10.10.30.12.
2. Nmap reports its version and supports `-sS` and `-sV`.
3. Netcat is installed and tested against a local listener you control.
4. The target VM is at the clean snapshot.
5. The target connection log is empty.

If `sudo` is required for a SYN scan, use the lab account approved by the instructor. Do not change global permissions. A controlled privilege boundary is part of good lab hygiene.

---

## Starting Information

```text
Engagement: ATR-2026-026
Client: Aster Range Academy (fictional)
Target: 10.10.30.41 TCP only
Scanner: 10.10.30.12
Authorization: AUTH-2026-11-026
Max rate: 100 packets per second
Deliverable: TCP service table
```

The brief names the target and the transport protocol. It does not name the services. You must discover them.

---

## Reconnaissance Tasks

Review the mechanism before you scan. A TCP connect scan lets the operating system complete the handshake. Nmap then closes the connection politely. A SYN scan sends a SYN segment and waits for SYN-ACK. It does not complete the handshake. That is why a SYN scan is often called a half-open scan.

The state inference works like this. For a SYN probe, an open port replies with SYN-ACK. A closed port replies with RST, which means reset. A filtered port sends nothing, so Nmap retries and then reports filtered. An unfiltered port returns an error ICMP message that tells Nmap the port is reachable but not clearly open or closed. Knowing this mapping makes the output predictable. You can check a surprising result against the mechanism instead of accepting it blindly.

Run a SYN scan first if your lab account permits raw packets.

```bash
sudo nmap -sS --max-rate 100 -p 1-2000 10.10.30.41
```

Purpose: scan TCP ports 1 through 2000 with a SYN scan. The `-sS` flag selects the scan type. Expected output lists ports with their states. This output is illustrative, not captured from a real run. If you lack privileges, Nmap will tell you. Use the connect scan instead and note the reason.

Nmap prints a state summary at the end of a scan. Use it as a check on your service table. If the summary reports six closed ports and your table lists four, you missed two. The summary counts ports that Nmap does not print individually. Reading it carefully catches transcription errors before they reach a report.

Now run a connect scan over the same range.

```bash
nmap -sT --max-rate 100 -p 1-2000 10.10.30.41
```

Purpose: compare results using the operating system network stack. Expected output should be similar to the SYN scan. Differences may occur if the target logs or rate-limits one method differently.

Add version detection on the ports that appear open.

```bash
sudo nmap -sS -sV --version-intensity 5 --max-rate 100 -p 22,80,8080 10.10.30.41
```

Purpose: probe selected ports for service names and versions. The `--version-intensity` flag controls how many probes Nmap sends. A value of 5 is a balanced default. Expected output adds service and version columns. This output is illustrative.

For full flag explanations, see [[Nmap-for-Enumeration]]. For port state theory, see [[TCP-Port-States]].

---

## Enumeration Tasks

Manual banner reading confirms what Nmap reported. Use Netcat with a short timeout so the connection does not hang.

```bash
nc -v -w 3 10.10.30.41 22
```

Purpose: read the SSH greeting banner. The `-w 3` flag sets a three second timeout. Expected output includes a line beginning with `SSH-`. This output is illustrative. Do not type a username. Close the connection after reading.

Read the HTTP service banner next.

```bash
curl -s -I http://10.10.30.41:80/
```

Purpose: read HTTP response headers. Expected output includes a status line and headers. This output is illustrative.

Finally read the custom service on port 8080.

```bash
nc -v -w 3 10.10.30.41 8080
```

Purpose: read the greeting from the non-standard service. Expected output is a short banner line. The banner may not match the real service. Note the exact text and stop. Do not send commands after the greeting.

Compare each manual banner with the Nmap version output. Write both in your table. Where they differ, mark the row as uncertain and explain why. A custom banner is a deliberate mismatch in this lab. It is not a vulnerability by itself.

Probe intensity deserves a note. Version detection sends a sequence of probes chosen from a database of known patterns. A higher intensity sends more probes and may identify obscure services. It also sends more traffic and takes longer. In this lab the default intensity is enough. In a real engagement you would reduce intensity on fragile systems and increase it where permission and time allow. Record the intensity you used so a reviewer can judge the noise level.

---

## Vulnerability Analysis Tasks

Service identification is not vulnerability identification. A version string is a lead. A confirmed issue requires a tested mechanism and an observed impact.

Valid notes include:

- Port 22 reports an SSH service. A later phase could check the version against vendor advisories.
- Port 8080 returns a banner that does not match the detected service.
- The SYN and connect scans agree on open ports.

Invalid notes include:

- Port 80 is vulnerable because it is open.
- The custom banner proves a backdoor.
- SSH must be weak because it allows connections.

Write questions instead of verdicts. If you want to research a version, use [[Software-Version-Analysis]] as your method guide. Do not run a vulnerability script in this scenario. That belongs to a later module.

---

## Exploitation Validation Tasks

No exploitation is authorized or performed. SYN scans and banner reads do not execute code on the target. They do create connection records. That is why the lab target keeps a log.

During review the instructor may show that log. Compare the SYN scan entries with the connect scan entries. A completed handshake usually produces a different log entry from a half-open attempt. Understanding this trace helps you write accurate rules of engagement for future tests. Note that many modern IDS tools detect half-open scans as well. The word stealth describes an older assumption, not a guarantee.

If you are asked to demonstrate access, stop and ask for a new authorization. This scenario does not include one.

---

## Privilege Analysis Tasks

Not applicable. You did not authenticate. You hold no account on the target. There is no user identity or token to analyze.

Write one sentence noting that no credentials were submitted. Include the fact that Netcat was disconnected before any application command. That detail shows discipline.

---

## Evidence Collection Tasks

Store both scan outputs and all banners. Nmap output formats make review easy.

```bash
nmap -sS -sV -oA tcp-scan-01 --max-rate 100 -p 1-2000 10.10.30.41
```

Purpose: save SYN scan results in three formats. Expected output is three files plus a short status line. This output is illustrative.

```text
evidence/
  tcp-scan-01.nmap
  tcp-scan-01.gnmap
  tcp-scan-01.xml
  connect-scan.nmap
  banner-22.txt
  banner-80.txt
  banner-8080.txt
  service-table.md
```

Add a header to each banner file with the command, target, date, and authorization reference. Do not edit the banner text. If the connection returned nothing, write "no banner received" in the interpretation file.

Mark banners as illustrative if they came from the lab dataset. Never present invented output as captured evidence.

---

## Reporting Tasks

Build a service table with columns for port, state, detected service, manual banner, and confidence. Add a short paragraph comparing the two scan types.

Include a methods statement:

```text
SYN and connect scans were run from 10.10.30.12 against 10.10.30.41
under AUTH-2026-11-026. Rate was capped at 100 packets per second.
Banners were read without authentication or application commands.
```

Include a limitations statement. Say that version detection is probabilistic. Say that a custom banner can mislead. Say that filtered ports hide service state.

Peer-review by asking a classmate to match one row to the XML evidence. If they cannot, fix the row.

---

## Expected Observations

A correct submission shows three open ports. It shows consistent states between the SYN and connect scans. It shows one banner that differs from the detected service.

You should see at least one closed or filtered port in the summary. Nmap reports those counts even when it does not list every port individually.

You should not see a vulnerability severity. If you have one, you have moved into a different phase. Remove it from this deliverable.

---

## Hints

Run SYN and connect scans over the same port range. A different range makes comparison meaningless.

Use a short timeout with Netcat. A hanging connection produces no useful evidence.

Read the greeting only. The moment you send an application command, you have crossed into enumeration beyond the brief.

Compare the target log after both scans. The defensive view explains why scan choice matters.

Keep `--max-rate` in every command. It documents compliance with the rules of engagement.

---

## Common Mistakes

Assuming SYN scans are always stealthy. They still create logs and may be detected.

Using `-k`-style shortcuts or unsupported flags without checking help output. Netcat variants differ.

Sending a username to an SSH service. That is an authentication attempt and is out of scope.

Treating a custom banner as proof of the service identity. Verify with a second clue.

Scanning the whole subnet when only one host is in scope. Scope is precise.

Forgetting to save raw output. A table without evidence cannot be reviewed.

---

## Cleanup Instructions

1. Save all evidence files in the evidence folder.
2. Confirm Netcat connections are closed. Use `netstat` or `ss` on Linux.
3. Confirm no background scan is running.
4. Restore the student VM snapshot if requested.
5. Ask the instructor to clear the target connection log if required for the next class.
6. Do not publish the service table outside the course.

```bash
ss -tnp | grep 10.10.30.41
```

Purpose: check for lingering TCP connections to the target. Privileges: none for viewing your own processes. Expected output is empty after cleanup. This output is illustrative.

---

## Discussion Questions

1. How does a SYN scan differ from a connect scan at the packet level?
2. Which scan type left more detail in the target log?
3. Why can a banner disagree with version detection?
4. What does a filtered port tell you about the path to the target?
5. Why is a version string not a vulnerability?
6. How would you justify scan intensity in a real engagement?
7. What changes if the target is behind a load balancer?

---

## Further Learning Resources

- [[Basic-Network-Scan-Scenario]] — the earlier phase that found the live host.
- [[Nmap-for-Enumeration]] — full flag reference.
- [[Banner-Grabbing]] — manual service reading methods.
- [[Version-Detection]] — how service probes work.
- [[Netcat-and-Socat-for-Enumeration]] — Netcat variant guidance.
- `01-Networking-Fundamentals/` — TCP handshake and segment fields.

---

## References

- [RFC 9293 — Transmission Control Protocol](https://www.rfc-editor.org/rfc/rfc9293) — IETF. 2022. Accessed 2026-11-26.
- [Nmap Reference Guide](https://nmap.org/book/man.html) — Nmap Project. Accessed 2026-11-26.
- [Nmap Legal Notices](https://nmap.org/book/man-legal.html) — Nmap Project. Accessed 2026-11-26.
- [Netcat Manual](https://nmap.org/ncat/guide/) — Nmap Project. Accessed 2026-11-26.
- [RFC 1918 — Address Allocation for Private Internets](https://www.rfc-editor.org/rfc/rfc1918) — IETF. 1996. Accessed 2026-11-26.
- [NIST SP 800-115 — Technical Guide to Information Security Testing and Assessment](https://csrc.nist.gov/pubs/sp/800/115/final) — NIST. 2008. Accessed 2026-11-26.
- [OWASP Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/) — OWASP. Current release. Accessed 2026-11-26.
