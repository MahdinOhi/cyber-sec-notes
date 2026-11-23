---
title: Host-Based IDS for Network Defenders
aliases:
  - HIDS network view
  - Host IDS network role
  - HIDS integration
tags:
  - network-security
  - detection
  - ids
  - endpoints
type: concept
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# Host-Based IDS for Network Defenders

> [!info]+ Key idea
>
> A host-based IDS (HIDS) is software that runs on an individual machine and watches that machine's logs, files, processes, and network activity. This note explains HIDS from the network defender's point of view: how it fills the visibility gaps that a network sensor cannot, and how its evidence is combined with network detection.

> [!important]+ Scope and overlap
>
> The deep operating-system internals of host intrusion detection belong to `06-Operating-System-Security/` and `02-System-Security/`. This note deliberately stays network-focused. It covers why a network team needs host sensors, which host signals relate to network events, and how the two telemetry sources are correlated, without repeating operating-system memory-protection or file-integrity theory.

---

## 1. Why a Network Team Cares About Host Sensors

A network-based IDS ([[Network-Based-IDS]]) sees traffic as it crosses a wire. That view has two blind spots that matter to a network defender.

First, encryption. When a host speaks HTTPS ([[HTTPS]]) or another Transport Layer Security ([[TLS]])-protected protocol, a network sensor sees the packet headers, the destination, and the encrypted bytes, but not the request inside. The host, however, sees the data before it is encrypted and after it is decrypted. A host sensor can inspect the actual Uniform Resource Locator (URL, a web address) or command being sent.

Second, locality. Attacks that never cross a network link, such as a malicious process reading a local password file or a script altering a local configuration, are invisible to a wire sensor. A host sensor observes process and file activity directly.

Conversely, the host view is narrow: it only sees one machine. So the two are complementary, and modern detection relies on both. This is a practical expression of defence in depth ([[Network-Defense-in-Depth]]).

| Question | Network sensor answers | Host sensor answers |
|---|---|---|
| Did a scan cross the segment? | Yes | Only if the local firewall logged it |
| What was inside an encrypted request? | No | Yes |
| Did a local file change? | No | Yes |
| Did a process open a listening socket? | No | Yes |
| Which machines are talking to a known bad address? | Yes | Yes |

---

## 2. What a HIDS Observes

A host sensor gathers several categories of signal.

- Operating system audit logs. On Linux, these may come from the audit daemon or systemd journal; on Windows, from the Event Log and Sysmon (System Monitor, a Windows tool that logs detailed process, network, and file events).
- Network connections on the host. Which local processes opened which sockets, and to which addresses. This is the host-side counterpart to network flow data.
- File integrity. Whether important files changed. A file-integrity monitor stores hashes (fixed-length fingerprints) of files and alerts when they differ.
- Process and command-line activity. Which programs ran and with what arguments.
- Authentication events. Logins, failed logins, and privilege changes.

For the network defender, the most valuable of these are the network-related signals: process-to-socket mappings and local firewall or connection logs. They turn an anonymous IP address in a network alert into a named process on a named machine.

---

## 3. Architecture and Data Flow

```mermaid
flowchart LR
    OS["Host: logs, processes,<br/>sockets, files"] --> AGENT["HIDS agent"]
    AGENT --> LOCAL["Local analysis<br/>rules and baselines"]
    LOCAL --> QUEUE["Buffered event queue"]
    QUEUE --> SIEM["Central SIEM or log collector"]
    NET["Network NIDS sensor"] --> SIEM
    SIEM --> CORR["Correlation<br/>host + network evidence"]
```

The agent typically performs some analysis locally to reduce the volume sent to the central system. Events are buffered so that a brief network outage does not lose data. The SIEM (a central platform that collects and correlates security logs) then combines host events with network alerts. [[Alert-Correlation]] explains the combination logic.

> [!note]+ Terminology: EDR and HIDS
>
> Endpoint Detection and Response (EDR) is a modern commercial category that includes HIDS functions plus active response and investigation tools. The underlying idea is the same: collect host telemetry centrally and analyse it. This note uses HIDS for the concept because that is the term used in the learning plan.

---

## 4. Host Network Signals in Practice

The following Linux commands illustrate the kind of host-level network evidence a HIDS collects automatically. They are useful for manual verification in a lab.

List listening sockets and the processes that own them:

```bash
sudo ss -tulpen
```

Purpose: show TCP and UDP listening sockets. Flags: `-t` TCP, `-u` UDP, `-l` listening only, `-p` show the owning process, `-e` extended information, and `-n` show numeric addresses and ports instead of resolving names. Run as root to see all process information. Expected output is a table with columns for protocol, receive and send queues, local address and port, peer address, state, and the process name and process identifier (PID). An unexpected listener such as a reverse shell on a high port is a classic indicator.

Show current network connections:

```bash
sudo ss -tanp state established
```

Purpose: list established TCP connections with owning processes. `-a` shows all sockets, `-n` numeric, `-p` process, and `state established` filters to active sessions. Look for connections to unfamiliar external addresses.

On Windows, the equivalent uses PowerShell:

```powershell
Get-NetTCPConnection -State Established |
    Select-Object LocalAddress, LocalPort, RemoteAddress, RemotePort, OwningProcess
```

Purpose: list established TCP connections and the process that owns each. `Get-NetTCPConnection` is a PowerShell cmdlet; `Select-Object` narrows the columns. To resolve a process identifier to a program, use `Get-Process -Id <PID>`. Run in an elevated shell for complete information.

> [!warning]+ Context is everything
>
> A process listening on a port is not automatically malicious. A HIDS reduces noise by comparing against an inventory of expected services and by correlating with other signals, such as a file change or a suspicious DNS query at the same time. This is exactly the problem addressed in [[IDS-False-Positives]].

---

## 5. Correlating Host and Network Evidence

The real power appears when the two views are combined. Consider a network alert for DNS tunneling (hiding data in DNS queries, covered in [[DNS-Monitoring]]) from IP address `192.168.56.10`.

A network sensor can tell you: the source address, the query names, the volume, and the destination resolver. It cannot tell you which program generated the queries.

A host sensor on `192.168.56.10` can tell you: a process named `unknown-client` with PID 2411 opened the DNS socket, its executable path, the user account it ran under, and whether that binary was recently created.

Combining them answers the analyst's real questions: what is doing this, is it legitimate, and what else has it touched. A typical correlation rule might read: if a network DNS-tunneling alert fires for a host, and within two minutes that host logs a new executable starting, raise a high-severity incident.

```mermaid
sequenceDiagram
    participant N as Network NIDS
    participant S as SIEM / correlation
    participant H as HIDS on 192.168.56.10
    N->>S: DNS tunneling alert, source 192.168.56.10, time T
    H->>S: New process started, time T-30s
    H->>S: Process opened UDP socket to resolver
    S->>S: Correlate by host and time window
    S->>S: Raise high-severity incident
```

The sequence diagram shows how evidence from two independent sensors converges in the central system. The time window and shared host identifier are the keys that make correlation work.

---

## 6. Strengths and Limitations of the Host View

Strengths:

- Sees decrypted data and local activity invisible to the wire.
- Attributes network events to processes and users.
- Continues to work for traffic that never leaves the host.

Limitations:

- Must be deployed and maintained on every machine; coverage gaps are common.
- Consumes CPU, memory, and disk on the protected host.
- A fully compromised host may be able to disable or blind the agent.
- Host clocks must be synchronized for correlation to work; use Network Time Protocol (NTP).

> [!important]+ Protect the sensor
>
> A host agent is only trustworthy if the attacker cannot tamper with it. Local log protection, signed agent updates, and central collection with tamper-evident storage are important. If an attacker can stop the agent and delete local logs, the correlation described above collapses to network-only visibility.

---

## 7. Deployment Guidance for Network Defenders

1. Prioritize hosts by value. Start with servers that terminate encrypted traffic, domain controllers, and systems holding sensitive data.
2. Ensure time synchronization. Use authenticated NTP where possible so host and network timestamps align.
3. Define a minimal event set. Collect process creation, network connections, authentication, and file changes on protected paths first; expand later.
4. Centralize quickly. Send events to the SIEM so evidence survives host compromise.
5. Test correlation. In the lab, generate a known suspicious network flow and confirm that the matching host event appears and correlates.
6. Watch agent health. An agent that stopped reporting is itself an alert-worthy event.

> [!warning]+ Authorized use only
>
> Install and test host agents only on machines you own or are explicitly authorized to monitor. The commands in this note are read-only diagnostics suitable for a lab such as `192.168.56.0/24` or `10.0.0.0/24`. Avoid collecting real user credentials or private data.

---

## References

- Scarfone, K. and Mell, P. *NIST Special Publication 800-94: Guide to Intrusion Detection and Prevention Systems (IDPS)*. NIST, February 2007. https://doi.org/10.6028/NIST.SP.800-94. Accessed 2026-11-23.
- Microsoft. *Sysmon Overview and Configuration*. Microsoft Learn, current. https://learn.microsoft.com/en-us/sysinternals/downloads/sysmon. Accessed 2026-11-23.
- Microsoft. *Get-NetTCPConnection (NetTCPConnection)*. Microsoft Learn, current. https://learn.microsoft.com/en-us/powershell/module/nettcpip/get-nettcpconnection. Accessed 2026-11-23.
- Zeek Project. *Zeek Documentation*. Zeek, current. https://docs.zeek.org/en/master/. Accessed 2026-11-23.
- Security Onion Solutions. *Security Onion Documentation*. Security Onion, current. https://docs.securityonion.net/. Accessed 2026-11-23.
- Linux Kernel Archives. *ss(8) manual page* (iproute2). Linux, current. https://man7.org/linux/man-pages/man8/ss.8.html. Accessed 2026-11-23.
