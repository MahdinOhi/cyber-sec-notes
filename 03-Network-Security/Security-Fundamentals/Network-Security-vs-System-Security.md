---
title: Network Security vs System Security
aliases:
  - Network vs System Security
  - Scope of Network Security
tags:
  - network-security
  - fundamentals
  - comparison
type: concept
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# Network Security vs System Security

> [!info]+ Key idea
>
> System security protects a host and what is on it; network security protects the relationships between hosts. The boundary between them is the network interface and everything beyond it, but their controls overlap whenever a host participates in a network.

## Why the distinction matters

Students often meet these two subjects as separate courses and assume they are separate problems in the real world. They are not. A laptop is simultaneously a system (with users, processes, files, and permissions) and a node on a network (with an IP address, open ports, peers, and traffic). Every security decision has to be made for both roles. Knowing which lens you are using prevents two common mistakes: hardening a host while leaving the path to it wide open, and building an elaborate perimeter while ignoring that every endpoint is reachable by anyone who gets past it.

The system security series in `02-System-Security/` establishes the host-side vocabulary: [[What-Is-a-Computer-System]], [[Security-Objectives-CIA-Triad]], [[Threat-Vulnerability-Risk-and-Exploit]], [[System-Security-Architecture]], [[Attack-Surface]], [[Principle-of-Least-Privilege]], [[Defense-in-Depth]], and [[Security-Boundaries-and-Trust-Boundaries]]. This note maps those ideas onto the network domain and shows where the concepts change shape.

## Scope compared

| Dimension | System security | Network security |
|---|---|---|
| Unit of analysis | Host, process, user, file, memory | Packet, flow, interface, subnet, zone, path |
| Assets | Operating system image, data at rest, credentials, processes | Services, bandwidth, routing, naming, identity of peers, traffic confidentiality |
| Trust boundary examples | Kernel/user mode, process isolation, account separation | Internet edge, DMZ, VLAN, management network, tunnel endpoint |
| Adversary position | Local user, malware on the host, physical access | Remote peer, on-path attacker, compromised internal host, malicious network device |
| Core mechanisms | Authentication, access control, patching, encryption at rest, sandboxing | Segmentation, filtering, encryption in transit, routing control, monitoring |
| Failure units | One host compromised | Many hosts reachable; a zone or path undermined |
| Evidence | Host logs, audit records, file hashes, process tables | PCAPs, NetFlow/IPFIX, firewall logs, IDS alerts, routing tables |
| Typical tool | EDR, host firewall, hardening baseline, vulnerability scanner | Firewall, router ACL, IDS/IPS, NAC, packet analyser |

A useful shorthand: system security asks "what can this machine be tricked into doing", while network security asks "what can a remote party make this machine do, and what can they learn or change on the way". The first is about local state; the second is about remote interaction.

## Overlap in practice: four worked examples

### Example 1: An internet-facing web server

System security treats the server as a machine to harden: remove unnecessary packages, apply patches, run the web service as an unprivileged account, restrict file permissions, enable host logging, and encrypt sensitive data at rest. The relevant host-side notes include [[Unnecessary-Services]], [[File-Permission-Hardening]], [[Logging-and-Auditing]], and [[Remote-Access-Security]].

Network security treats the same server as a node in a topology: it sits in a DMZ, only ports 80 and 443 are published from the internet, the server can reach the database on a specific port but nothing else, outbound traffic is restricted, and a sensor observes copies of its traffic. Those are decisions about paths and controls, expressed in [[Security-Zones]] and [[Network-Security-Policies]].

Both are required. A perfectly patched server with an unrestricted path to the internal database is still a bridge into the organisation. A perfectly segmented DMZ containing an unpatched, exploitable web server still yields a foothold inside the DMZ.

### Example 2: A stolen laptop

System security protects the data on the disk with full-disk encryption, screen locking, and local account controls; see [[Disk-Encryption]] and [[User-Account-Hardening]]. Network security cares about what happens when that laptop reconnects: does 802.1X require a valid certificate, does NAC check patch level before granting access, and which VLAN does it land in? Those questions belong to [[Network-Access-Control]] and [[Network-Trust-Boundaries]].

The overlap appears in the decision to revoke the device certificate. That is an identity record (system-side) enforced at the network edge (network-side). A laptop with strong disk encryption but no network admission control can join the internal LAN and scan its neighbours.

### Example 3: Ransomware on a workstation

System security focuses on preventing execution and limiting damage on the host: application control, endpoint detection, and local backups; see [[Application-Control]] and [[Ransomware-Protection]]. Network security limits the spread: the workstation's VLAN cannot reach server VLANs except through a firewall, SMB (Server Message Block, a file-sharing protocol) is blocked between user VLANs, and east-west traffic is monitored for scanning patterns. [[Internal-Network-Security]] and [[East-West-Traffic]] explain the mechanisms.

This example shows why the disciplines cannot substitute for each other. Endpoint detection might miss a new variant; segmentation can still contain the encryption of shares. Conversely, segmentation cannot stop ransomware from encrypting files already reachable on the workstation itself.

### Example 4: DNS resolution

A host-side view of [[DNS]] covers the resolver configuration, local cache, and which services run on the machine. A network-side view covers which resolver a client is allowed to query, whether queries are encrypted with DNS-over-TLS or DNS-over-HTTPS, whether a rogue DHCP server can redirect the resolver, and whether DNS traffic leaves the organisation unchecked. [[Network-Security-Controls]] and [[Network-Monitoring]] develop those controls.

## How to decide which lens to use

When analysing an incident or designing a control, ask four questions in order:

1. Where is the asset? If it is data on a disk or a process in memory, start with system security.
2. How is it reached? If the answer involves addresses, ports, routing, or a wireless link, network security is involved.
3. Where is the trust decision made? A login prompt on the host is system security; a RADIUS decision at the switch port is network security.
4. What evidence will prove the control worked? A host audit log versus a packet capture or firewall counter.

Most real answers involve both, and the correct output of this exercise is a clear statement of which controls belong at which layer. That is exactly what [[Network-Security-Architecture]] and [[Defense-in-Depth-Networks]] do at the design level.

## A command that shows the overlap

The same host can be examined from both perspectives. On Windows 11 or Server 2022, the PowerShell cmdlet `Get-NetTCPConnection` shows the host's TCP sockets together with the owning process ID. This is a host-side view of a network fact.

```powershell
# Requires: normal user; some details may need elevation
Get-NetTCPConnection -State Listen |
    Select-Object LocalAddress, LocalPort, OwningProcess |
    Sort-Object LocalPort
```

Purpose and syntax: `Get-NetTCPConnection` lists TCP connections; `-State Listen` filters to sockets waiting for inbound connections; the pipeline selects the local address, local port, and owning process, then sorts by port. `LocalAddress` of `0.0.0.0` means the service listens on every interface, while `127.0.0.1` means loopback only. The owning process ID should be resolved with `Get-Process -Id <PID>` to identify the program.

Privileges: a normal user can list connections, but mapping some system processes to names may require an elevated shell. Expected output is a table of addresses, ports, and process IDs; exact columns depend on PowerShell version. A common error is an empty result when no service is listening, which is itself informative.

Security implication: a listening socket on `0.0.0.0` is reachable from any network that can route to the host, so a network control (firewall rule or segmentation) may be needed to compensate for a host-side binding choice. Verify by testing from a second lab host on the same `192.168.56.0/24` network and comparing with the intended zone policy. See the Microsoft reference in the list below for the full parameter set.

> [!tip]+ One-line rule of thumb
>
> If the control still works when the cable is unplugged, it is probably a system control. If it depends on another machine being reachable, it is probably a network control. Controls that disappear with the cable (encryption in transit, admission control, segmentation) are the network security domain.

## Shared foundations

Both disciplines rely on the same underlying ideas, but express them differently:

- Confidentiality: disk encryption on a host versus VPN or TLS in transit. See [[Confidentiality]] and [[Confidentiality-Integrity-and-Availability]].
- Integrity: file integrity monitoring versus message authentication and routing validation. See [[Integrity]].
- Availability: redundant power and backups versus redundant links and routing. See [[Availability]].
- Least privilege: a limited user account versus a limited firewall rule. See [[Principle-of-Least-Privilege]].
- Defense in depth: host hardening plus network segmentation. See [[Defense-in-Depth]] and [[Defense-in-Depth-Networks]].
- Threat modelling: [[Threat-Modeling-Fundamentals]], [[Threat-Modeling-for-Applications]], and [[Threat-Modeling-for-Networks]].

The vocabulary difference is also visible in [[Network-Security-Objectives]], which extends the familiar CIA model with network-specific properties such as peer authenticity and accountability for flows.

## References

- "Introduction to System Security" — NIST / vault companion series, `02-System-Security/System-Security-Fundamentals/`, 2026. Local note. Accessed 2026-11-23.
- "Get-NetTCPConnection (NetTCPIP)" — Microsoft, PowerShell reference, updated 2025. https://learn.microsoft.com/en-us/powershell/module/nettcpip/get-nettcpconnection. Accessed 2026-11-23.
- "The Protection of Information in Computer Systems" — Jerome H. Saltzer and Michael D. Schroeder, Proceedings of the IEEE, 63(9), 1975. https://doi.org/10.1109/PROC.1975.9939. Accessed 2026-11-23.
- "Security and Privacy Controls for Information Systems and Organizations" (SP 800-53 Rev. 5) — NIST, 2020. https://doi.org/10.6028/NIST.SP.800-53r5. Accessed 2026-11-23.
- "Internet Security Glossary, Version 2" (RFC 4949) — IETF, 2007. https://www.rfc-editor.org/rfc/rfc4949. Accessed 2026-11-23.
- "Cybersecurity Framework 2.0" — NIST, 2024. https://www.nist.gov/cyberframework. Accessed 2026-11-23.
