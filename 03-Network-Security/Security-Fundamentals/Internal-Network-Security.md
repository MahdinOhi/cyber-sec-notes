---
title: Internal Network Security
aliases:
  - East-West Security
  - Inside the Perimeter
tags:
  - network-security
  - fundamentals
  - segmentation
type: concept
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# Internal Network Security

> [!info]+ Key idea
>
> Internal network security controls traffic between hosts that are already inside the boundary. It assumes an attacker may be a compromised workstation or a malicious insider, and it limits what that position can reach.

## Why the inside needs its own security

[[Perimeter-Based-Security]] explains the castle-and-moat model and its main weakness: once an attacker is inside, a flat internal network offers little resistance. Modern networks make this realistic. Malware arrives through email or a downloaded file, a vendor connection is trusted, a personal device joins Wi-Fi, or an employee misuses legitimate access. None of these crosses the perimeter in a way the firewall can judge.

Internal security answers a different question from perimeter security: not "may this traffic enter the organisation" but "may this source talk to this destination at all". The traffic involved is called east-west traffic and is described in detail in [[East-West-Traffic]]. The controls are the internal half of [[Defense-in-Depth-Networks]].

## The insider dimension

An insider may be malicious or merely careless. A malicious insider uses legitimate credentials, knows where data lives, and understands which controls are likely to be monitored. A careless insider creates risk by misconfiguring a share, using a weak password, or connecting an unauthorised device. In both cases the perimeter is irrelevant.

Controls aimed at insiders differ from those aimed at external attackers:

- Unique identities and no shared accounts, so actions are attributable; see [[Network-Security-Objectives]] and [[Accountability]].
- Least privilege on internal resources, so a role grants only what is needed; see [[Principle-of-Least-Privilege]].
- Separation of duties for high-impact changes; see [[Separation-of-Duties]].
- Internal segmentation so that "employee" does not mean "can reach every server".
- Behavioural monitoring and baselines, because the traffic is legitimate in form; see [[Network-Monitoring]].
- Logging with protected storage and synchronised time, so evidence survives; see [[NTP]].

> [!note+] Insiders are not the only east-west threat
>
> Most lateral movement in real incidents comes from compromised accounts and malware, not from a disgruntled employee. The same internal controls address both, which is why the design should not be framed as trusting staff but distrusting them.

## Internal control set

| Control | Function | Developed in |
|---|---|---|
| VLAN and subnet separation | Limits broadcast domains and direct host-to-host reachability | [[Network-Segmentation]] |
| Inter-VLAN ACLs | Enforces policy at the routing point | [[Network-Security-Policies]] |
| Internal firewalls | Adds stateful inspection between sensitive zones | Module 3 firewall notes |
| Host firewalls | Limits services and lateral connections on each endpoint | [[Host-Based-Firewalls]] |
| 802.1X and NAC | Decides whether a device joins and which VLAN it receives | [[Network-Access-Control]] |
| Jump hosts and management VLAN | Concentrates and records administrative access | [[Network-Trust-Boundaries]] |
| Microsegmentation | Applies policy per workload | Module 3 [[Microsegmentation]] |
| East-west monitoring | Detects scanning and unusual internal flows | [[East-West-Traffic]], [[Network-Monitoring]] |
| Patch and configuration management | Removes exploitable weaknesses on internal hosts | [[Introduction-to-Patch-Management]] |

The controls overlap deliberately. If a host firewall is disabled by a policy conflict, the inter-VLAN ACL still limits reachability. If the ACL is misconfigured, monitoring may reveal the unexpected flow. That independence is the point of layered defence.

## An internal flow with controls

```mermaid
flowchart TD
    Workstation["Compromised workstation<br/>VLAN 10"]
    Access["Access switch<br/>802.1X, port ACL, DHCP snooping"]
    Gateway["Layer 3 gateway<br/>inter-VLAN ACL, default deny"]
    IntFW["Internal firewall<br/>stateful policy, logging"]
    App["Application server<br/>VLAN 30, host firewall"]
    DB["Database server<br/>VLAN 40, no direct user access"]
    Sensor["Internal sensor<br/>east-west flows and alerts"]

    Workstation --> Access
    Access --> Gateway
    Gateway -->|"permitted app port only"| IntFW
    Gateway -->|"database attempt"| Deny["Denied and logged"]
    IntFW --> App
    App -->|"database port only"| DB
    Access -.->|"logs"| Sensor
    Gateway -.->|"ACL counters"| Sensor
    IntFW -.->|"flow records"| Sensor
    Sensor -.->|"quarantine or block"| Access
```

The path to the database is blocked twice: the gateway ACL denies direct user-to-database traffic, and the application server is the only host permitted to reach the database port. The sensor observes the denied attempt. The dashed return arrow shows a corrective action: an operator or automated system can quarantine the offending port. This is how segmentation and monitoring combine in practice.

## Small office example

The accounting office has staff, guest, and management VLANs but no internal firewall. Internal security therefore relies on: default-deny inter-VLAN ACLs on the router, host firewalls on every workstation, a NAS data interface reachable only on the file-sharing port, NAS management only from the admin workstation, disabled spare switch ports, and router logs reviewed weekly.

If a workstation is infected, it can still reach other staff devices on the same VLAN. That residual risk is accepted because the office is small and a full microsegmentation deployment would be disproportionate. The acceptance is recorded in the threat model with a compensating control: endpoint protection and regular scans. [[Threat-Modeling-for-Networks]] shows how such decisions are documented.

## Enterprise example

An enterprise divides users by site and function, servers by tier, and adds dedicated management and payment zones. Every inter-zone crossing goes through a firewall with a policy entry and logging. Internal sensors at the core see traffic between zones, and host agents enforce application-level policy. Access to administrative interfaces requires a jump host and per-session authorisation. A compromised workstation can reach its approved applications but not the database tier, other sites' user zones, or management interfaces.

The design assumes that any endpoint may be compromised and that any credential may be stolen. It therefore limits the value of each credential and each network position. [[Zero-Trust-Architecture]] is the logical endpoint of this approach.

## Verification commands

On Cisco IOS 15.x, verify the internal policy:

```cisco
show ip access-lists
show vlan brief
show ip interface brief
```

These show rule entries with hit counts, VLAN membership, and gateway status. Expected output is version-dependent. A finding is a permit entry that allows user VLANs to reach a server VLAN directly, or a workstation port in the management VLAN.

On Windows, confirm which local services are exposed to the network:

```powershell
Get-NetTCPConnection -State Listen |
    Where-Object { $_.LocalAddress -eq '0.0.0.0' -or $_.LocalAddress -eq '::' } |
    Select-Object LocalAddress, LocalPort, OwningProcess
```

This filters listening sockets bound to all interfaces. Privileges: normal user for listing; elevation may help resolve process names. Expected output is a table of exposed ports; an empty result means no such sockets. No state is changed. Security implication: any such port is reachable from every zone permitted by network policy, so host and network controls must agree.

On Linux gateways:

```bash
ip route show
```

This confirms which interfaces internal flows use. Read-only.

> [!warning+] Authorised changes only
>
> Moving a port between VLANs or adding an internal deny rule can break legitimate applications. In the lab, save configurations, keep out-of-band access, prepare rollback, and test from representative hosts. Never modify a network shared with others.

## Design versus implementation

The design states which internal groups are separated and why. The implementation places ports, ACLs, firewalls, and sensors. Common gaps: a new server placed in the wrong VLAN, a deny rule applied outbound instead of inbound, a monitoring sensor attached to a SPAN session that sees only one direction, and a jump host that is reachable from user zones because of one temporary rule. [[Network-Security-Assessment]] is the evidence-gathering method; [[Security-Zones]] provides the policy matrix to compare against.

## References

- "Guidelines on Firewalls and Firewall Policy" (SP 800-41 Rev. 1) — NIST, 2009. https://doi.org/10.6028/NIST.SP.800-41r1. Accessed 2026-11-23.
- "Zero Trust Architecture" (SP 800-207) — NIST, 2020. https://doi.org/10.6028/NIST.SP.800-207. Accessed 2026-11-23.
- "Security and Privacy Controls for Information Systems and Organizations" (SP 800-53 Rev. 5) — NIST, 2020. https://doi.org/10.6028/NIST.SP.800-53r5. Accessed 2026-11-23.
- "Get-NetTCPConnection (NetTCPIP)" — Microsoft, PowerShell reference, updated 2025. https://learn.microsoft.com/en-us/powershell/module/nettcpip/get-nettcpconnection. Accessed 2026-11-23.
- "Guide to Intrusion Detection and Prevention Systems" (SP 800-94) — NIST, 2007. https://doi.org/10.6028/NIST.SP.800-94. Accessed 2026-11-23.
