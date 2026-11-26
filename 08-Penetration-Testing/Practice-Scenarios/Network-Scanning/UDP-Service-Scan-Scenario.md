---
title: UDP Service Scan Scenario
aliases:
  - UDP Service Scan Lab Exercise
tags:
  - penetration-testing
  - practice-scenario
  - network-scanning
  - udp
type: scenario
status: reviewed
created: 2026-11-26
updated: 2026-11-26
category: Module 10 Practice Scenarios
difficulty: Intermediate
---

# UDP Service Scan Scenario

This scenario teaches User Datagram Protocol (UDP) scanning on an isolated lab network. UDP behaves differently from TCP. There is no handshake and no guaranteed delivery. That makes scanning slower and less certain. You will learn the signals Nmap uses and the false positives they create.

> [!info]+ Key idea
>
> UDP scanning listens for silence and for ICMP errors. An open UDP port often sends nothing. A closed port may send an ICMP port unreachable message. Because silence is ambiguous, UDP results need careful verification.

Code validation label: NOT_TESTED. Commands were reviewed against official documentation but were not executed in a live lab during writing.

---

## Scenario Title

UDP Port State Mapping of Lab Host `10.10.30.51`.

UDP is a connectionless transport protocol. A sender transmits a datagram without setting up a session. There is no SYN, no ACK, and no teardown. Many important services use UDP, including Domain Name System (DNS), Network Time Protocol (NTP), and Simple Network Management Protocol (SNMP). A tester who scans only TCP misses them.

The lab target is a single virtual machine at 10.10.30.51. Authorization AUTH-2026-11-027 permits UDP scanning and protocol-specific version probes. It forbids exploitation and any query to services outside the lab.

---

## Difficulty Level

| Attribute | Value |
|---|---|
| Overall difficulty | Intermediate |
| Prior knowledge needed | TCP scanning concepts, ICMP basics |
| New concepts introduced | UDP scan mechanism, ICMP port unreachable, open-filtered state, UDP false positives |
| Technical risk in lab | Moderate. UDP scans are slow and can disturb fragile services if rushed. |

Intermediate is appropriate because interpretation is harder than command entry. You must decide whether a result is real. You must also explain why the scan takes minutes rather than seconds.

---

## Estimated Completion Time

| Activity | Time |
|---|---|
| Review UDP and ICMP theory | 30 minutes |
| Run a limited UDP scan | 60 minutes |
| Probe known UDP services individually | 35 minutes |
| Investigate ambiguous results | 40 minutes |
| Write the UDP service table | 30 minutes |
| Total | About 195 minutes |

The scan itself may run for several minutes. Nmap has no handshake to complete, so it waits for timeouts. Use that time to read the theory rather than watching the screen.

---

## Learning Objectives

After finishing this scenario you can:

1. Explain why UDP has no three-way handshake.
2. Describe how Nmap infers UDP port state from replies and silence.
3. Interpret the open, closed, open-filtered, and filtered states for UDP.
4. Explain why UDP scans are slower than TCP scans.
5. Probe common UDP services with protocol-specific Nmap scripts.
6. Recognize a false positive caused by rate limiting or dropped ICMP.
7. Record UDP results with an explicit confidence level.
8. State defensive detection options for UDP scanning.

---

## Background Story

Aster Range Academy wants a complete service inventory for a training server. The earlier TCP scan found several services but the academy suspects more exist. The server runs a local DNS resolver and an NTP daemon. Both use UDP. Authorization AUTH-2026-11-027 covers this follow-up work.

Your team must scan a small UDP port range. The instructor has configured the server to answer on a few UDP ports and to drop packets on most others. One port produces an ambiguous result on purpose. That ambiguity teaches you to verify instead of accepting the first output.

The deliverable is a UDP service table. For each interesting port you record the state, the suspected service, the evidence, and your confidence.

---

## Lab Architecture

The lab uses a student VM and one target VM on an isolated switch. The target runs a DNS resolver on UDP port 53, an NTP service on UDP port 123, and a custom UDP listener on a high port. The switch carries no internet traffic.

```mermaid
flowchart TD
  A["Student VM 10.10.30.12"] --> B["Isolated lab switch"]
  B["Isolated lab switch"] --> C["Target VM 10.10.30.51"]
  C["Target VM 10.10.30.51"] --> D["UDP port 53 DNS"]
  C["Target VM 10.10.30.51"] --> E["UDP port 123 NTP"]
  C["Target VM 10.10.30.51"] --> F["UDP high port custom listener"]
  C["Target VM 10.10.30.51"] --> G["ICMP error generator"]
  A["Student VM 10.10.30.12"] --> H["Nmap UDP scan engine"]
```

The diagram shows the two signal sources. UDP replies come from the service itself. ICMP errors come from the target operating system when a port is closed. Nmap combines both. If neither arrives, the state is uncertain.

---

## Required Software

| Software | Purpose | Availability and licence status on 2026-11-26 |
|---|---|---|
| Nmap | UDP scanning and NSE scripts | Free for end users under NPSL. Verified 2026-11-26 from official legal notice. |
| `dig` | Verify the local DNS service | Part of BIND utilities. Confirm package name in your distribution. |
| `tcpdump` or Wireshark | Observe UDP and ICMP traffic | Free open-source tools. Confirm availability. |
| Text editor | Build the service table | Any local editor. No licence concern. |

Nmap shipped scripts are included in the standard installation. Do not download scripts from unknown sources. A third-party script may send traffic you did not authorize.

---

## Network Topology

| Host | Address | Role |
|---|---|---|
| Student VM | 10.10.30.12 | Scan source |
| Target VM | 10.10.30.51 | UDP services |
| Isolated network | 10.10.30.0/24 | No internet gateway |
| Scope | Single target address | No other hosts in this exercise |

Confirm that the target is reachable before scanning. Use a single DNS query to port 53 as a reachability check. That query is inside scope and confirms that the service is alive.

Check that your machine does not send time synchronization requests to public NTP servers during the lab. Some operating systems do this in the background. Disable the service or confirm that it uses the lab time source. A background request to the internet is outside scope even if you did not type it.

---

## Scope and Authorization

> [!warning]+ Authorization boundary
>
> Scan UDP ports only on 10.10.30.51. Keep the rate low. Do not query public DNS or public NTP servers. Do not send SNMP write commands. Do not exploit any service found.

Authorization AUTH-2026-11-027 states:

- Authorized assets: UDP services on 10.10.30.51.
- Authorized actions: UDP scan, safe version scripts, and one DNS query for verification.
- Rate limit: a low packet rate agreed with the instructor. Use `--max-rate 50` in every command.
- Authorized window: the practical session.
- Prohibited actions: exploitation, SNMP writes, NTP modification commands, and public queries.
- Emergency stop: instructor can halt activity.

SNMP deserves special care. Read-only community strings in a lab are provided by the instructor. Never guess a community string on a real system. In this scenario you should not send any SNMP query unless the brief provides the string.

---

## Initial Conditions

Confirm these before you begin:

1. Your VM has address 10.10.30.12.
2. Nmap supports `-sU` and reports its version.
3. The target VM is at the clean snapshot.
4. Your resolver is set to the lab address for the verification query.
5. Background time synchronization is disabled or pointed at the lab source.
6. Your evidence folder exists.

If you are unsure about background services, ask the instructor. Unintentional traffic still counts as traffic.

---

## Starting Information

```text
Engagement: ATR-2026-027
Client: Aster Range Academy (fictional)
Target: 10.10.30.51 UDP only
Scanner: 10.10.30.12
Authorization: AUTH-2026-11-027
Max rate: 50 packets per second
Deliverable: UDP service table
```

The brief names the host and the transport protocol. It does not list the services. You must find them.

---

## Reconnaissance Tasks

Understand the signal before you run the scan. For a UDP probe, an open port often returns nothing at all. A closed port usually returns an ICMP port unreachable message. A filtered port may drop the probe and the ICMP error. Nmap calls this open-filtered because it cannot tell whether the port is open or filtered.

This ambiguity explains the slow speed. Nmap must wait for a timeout on every silent port. A TCP scan gets a reply for closed ports. A UDP scan often gets no reply for any state. Patience is part of the method.

Rate limiting adds another source of error. Many operating systems limit how often they send ICMP unreachable messages. If the limit is active, a closed port may look silent for a short period. Nmap may then label it open or open-filtered. Repeating the probe later can produce a different state. This is a false positive caused by control behaviour, not by a listening service. Record the retry result and keep the lower confidence if the two attempts disagree.

Run a narrow scan first. A narrow range keeps the run time reasonable and reduces noise.

```bash
sudo nmap -sU --max-rate 50 -p 53,123,161,500,514,1900 10.10.30.51
```

Purpose: scan a small set of well-known UDP ports. The `-sU` flag selects a UDP scan. Raw packet privileges are normally required. Expected output lists each port with a state. This output is illustrative, not captured from a real run. The `--max-rate 50` flag enforces the agreed limit.

Now expand to a moderate range if time allows.

```bash
sudo nmap -sU --max-rate 50 -p 1-1024 10.10.30.51
```

Purpose: scan the standard UDP port range. Expected output takes longer because of timeouts. This output is illustrative. Do not expand beyond the range agreed in the brief.

Use a packet capture to see the actual exchange.

```bash
sudo tcpdump -ni any -c 30 'udp or icmp'
```

Purpose: capture a small sample of UDP and ICMP traffic. The `-c 30` flag limits the capture. Expected output shows UDP probes and any ICMP unreachable replies. If you see public addresses, stop and check your resolver and time settings.

---

## Enumeration Tasks

Version detection for UDP is possible but slower. Nmap can send service-specific probes through its scripting engine (NSE). Use only scripts marked safe.

```bash
sudo nmap -sU -sV --max-rate 50 -p 53,123 10.10.30.51
```

Purpose: probe the DNS and NTP ports for version information. Expected output adds a VERSION column where a service replies. This output is illustrative. Some UDP services ignore probes, so an empty version column is normal.

Verify DNS with `dig`. This is a read-only query to the lab resolver.

```bash
dig @10.10.30.51 range.example SOA +short
```

Purpose: confirm that UDP port 53 hosts a DNS service. Expected output is an SOA answer. This output is illustrative. A real answer confirms the open state independently of Nmap.

For NTP, a safe version query can be sent with Nmap's script.

```bash
sudo nmap -sU --max-rate 50 -p 123 --script ntp-info 10.10.30.51
```

Purpose: request version information from the lab NTP service. The script sends a standard query. Expected output shows a version string if the service responds. This output is illustrative. Do not use scripts that change time or configuration.

Investigate the ambiguous port. If Nmap reports open-filtered, repeat the probe once at a lower rate and capture traffic. An open-filtered result can mean the service is open but silent, or a firewall dropped the packet. A second observation with different timing sometimes resolves it. If it stays ambiguous, record it as ambiguous. Do not force a conclusion.

---

## Vulnerability Analysis Tasks

UDP findings need the same restraint as TCP findings. An open port is a fact. A vulnerable service is a claim that needs evidence.

Valid notes include:

- UDP port 53 answers a DNS query and is therefore open.
- UDP port 123 responds to a version query.
- One port remains open-filtered after two attempts.

Invalid notes include:

- The DNS resolver is vulnerable because it uses UDP.
- The NTP service allows time manipulation.
- The open-filtered port is a hidden backdoor.

Each invalid note adds an impact that was not tested. Write questions for a later phase instead. If you need a method for version research, see [[Software-Version-Analysis]].

---

## Exploitation Validation Tasks

No exploitation is authorized or performed. UDP probes are read-only requests. The DNS and NTP queries are standard protocol operations. You did not modify time, write to a service, or send a spoofed packet.

Record "no exploit executed" in your notes. If an ambiguous port remains, do not try to force a response with unusual payloads. That would leave the authorized method and could disturb the service.

---

## Privilege Analysis Tasks

Not applicable. You used no account and gained no access. There is no privilege boundary to analyze.

Write one sentence noting that no credentials were used. Add a note that no SNMP write command was sent. That detail shows you respected the specific restriction in this brief.

---

## Evidence Collection Tasks

Save raw scan output and the verification queries.

```bash
sudo nmap -sU -sV -oA udp-scan-01 --max-rate 50 -p 1-1024 10.10.30.51
```

Purpose: save UDP scan results in three formats. Expected output is three files and a short status line. This output is illustrative.

```text
evidence/
  udp-scan-01.nmap
  udp-scan-01.gnmap
  udp-scan-01.xml
  dns-verification.txt
  ntp-version.txt
  packet-sample.txt
  udp-service-table.md
```

Add a header to each file with the command, target, date, authorization reference, and rate. Do not edit raw output. Put interpretation in the service table only.

If a verification query returns nothing, save an empty file with a note. An empty result is still evidence that the probe was attempted.

---

## Reporting Tasks

Build a table with columns for port, state, service guess, verification method, and confidence. Use three confidence levels.

| Level | Rule |
|---|---|
| High | Nmap state plus an independent protocol query confirms the service |
| Medium | Nmap reports open and a safe version probe returns data |
| Low | Open-filtered or no verification available |

Write a methods statement that names the rate and the port range. Include the authorization reference. State that no public DNS or NTP server was queried.

Write a limitations statement. Say that UDP scans are slow and ambiguous. Say that dropped ICMP messages can create false open-filtered results. Say that some services ignore probes. These limits are expected.

Peer-review one high-confidence row against both the scan file and the verification file. If either is missing, lower the confidence.

Add a short defensive section. A UDP sweep appears in flow records as many small datagrams to one address. Host firewalls can log dropped probes. Network intrusion detection systems can alert on a burst of UDP to many ports from one source. Name those options but do not configure production controls from a lab exercise. The purpose is to help the reader connect the technique to its detection.

---

## Expected Observations

A correct submission shows UDP port 53 as open with DNS verification. It shows UDP port 123 as open with a version response. It may show one open-filtered port that stays ambiguous.

You should see at least one timeout-related delay in the scan. That is normal. You should not see a long list of confident open ports. If you do, suspect a rate issue or a misconfigured lab.

You should not report a vulnerability. If your table contains severity scores, remove them.

---

## Hints

Use a narrow port list first. Timeouts make wide scans slow.

Keep `--max-rate 50` in every command. It documents compliance and avoids overloading the service.

Verify an open port with a protocol query. An independent check is stronger than a second Nmap run.

Treat open-filtered as unknown, not as open. The label exists because the tool cannot decide.

Watch the packet capture. Seeing no reply is different from seeing an ICMP error.

---

## Common Mistakes

Assuming UDP scans are fast. Silence forces timeouts.

Treating open-filtered as confirmed open. The state means uncertainty.

Sending SNMP write commands. The brief forbids them.

Leaving background NTP synchronization pointed at the internet. Unintentional traffic is still traffic.

Using unsafe NSE scripts. Only use scripts you have read and that are marked safe.

Skipping verification. A single UDP result is weak evidence.

---

## Cleanup Instructions

1. Save all evidence files.
2. Confirm no Nmap process remains. Check with `ps` on Linux or Task Manager on Windows.
3. Re-enable time synchronization if you disabled it, using the lab source where available.
4. Restore the student VM snapshot if requested.
5. Restore resolver settings if you changed them for verification.
6. Do not publish the service table outside the course.

```powershell
Get-Process nmap -ErrorAction SilentlyContinue | Select-Object Id,ProcessName
```

Purpose: confirm no background UDP scan continues. Privileges: none. Expected output is empty. This output is illustrative.

---

## Discussion Questions

1. Why does UDP scanning require timeouts?
2. What does an ICMP port unreachable message tell you?
3. Why is open-filtered a useful state label?
4. How does verification with `dig` strengthen a finding?
5. Why must background NTP traffic be controlled in a lab?
6. Which defensive tool can detect a UDP sweep?
7. How would you scan UDP across a routed network?

---

## Further Learning Resources

- [[UDP-Enumeration]] — theory of UDP discovery.
- `01-Networking-Fundamentals/` — use path text for ICMP and network layer material in that domain.
- [[Nmap-for-Enumeration]] — flag and script reference.
- [[False-Positives-and-False-Negatives]] — uncertainty handling.
- [[DNS-Enumeration]] — verifying the DNS service.
- `01-Networking-Fundamentals/` — UDP and ICMP internals.

---

## References

- [RFC 768 — User Datagram Protocol](https://www.rfc-editor.org/rfc/rfc768) — IETF. 1980. Accessed 2026-11-26.
- [RFC 792 — Internet Control Message Protocol](https://www.rfc-editor.org/rfc/rfc792) — IETF. 1981. Accessed 2026-11-26.
- [Nmap Reference Guide — UDP Scan](https://nmap.org/book/man-port-scanning-techniques.html) — Nmap Project. Accessed 2026-11-26.
- [Nmap Legal Notices](https://nmap.org/book/man-legal.html) — Nmap Project. Accessed 2026-11-26.
- [Nmap Scripting Engine Documentation](https://nmap.org/book/nse.html) — Nmap Project. Accessed 2026-11-26.
- [RFC 1918 — Address Allocation for Private Internets](https://www.rfc-editor.org/rfc/rfc1918) — IETF. 1996. Accessed 2026-11-26.
- [NIST SP 800-115 — Technical Guide to Information Security Testing and Assessment](https://csrc.nist.gov/pubs/sp/800/115/final) — NIST. 2008. Accessed 2026-11-26.
