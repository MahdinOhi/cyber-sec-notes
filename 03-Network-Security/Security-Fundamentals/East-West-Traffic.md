---
title: East-West Traffic
aliases:
  - Internal Traffic Flows
  - Lateral Traffic Direction
tags:
  - network-security
  - fundamentals
  - traffic
type: concept
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# East-West Traffic

> [!info]+ Key idea
>
> East-west traffic moves between systems inside the same network. It never crosses the perimeter, so perimeter controls cannot judge it. It is the traffic of lateral movement, application tiers, and internal administration.

## Definition and why the name

In a diagram with the internet at the top and internal networks at the bottom, traffic between internal systems moves left and right, hence east-west. More precisely, east-west traffic is any flow whose source and destination are both inside the organisation's trust domain, whether they are in the same VLAN, different VLANs, different sites, or different cloud virtual networks joined by a tunnel.

The distinction from [[North-South-Traffic]] is about the boundary crossed, not the protocol. A TCP connection from a workstation to an internal database is east-west; the same protocol to an internet service is north-south. [[Network-Trust-Boundaries]] explains why a flow that stays "inside" may still cross several trust boundaries.

## Why east-west matters

Most high-impact intrusions involve lateral movement after an initial foothold. The adversary compromises one host, discovers neighbours, authenticates to other systems using stolen credentials, and moves toward valuable data. MITRE ATT&CK captures this as the Lateral Movement tactic, including the Remote Services technique (T1021). None of those steps require crossing the internet edge.

East-west traffic also includes legitimate, high-volume application communication: web tier to application tier, application tier to database, backup traffic, replication, and management. Security controls must permit what is needed while blocking what is not. A default-deny internal policy that is too strict breaks applications; one that is too loose permits lateral movement. [[Network-Security-Policies]] is the balancing discipline.

## Packet-level view of a lateral step

Consider a compromised workstation at `192.168.56.20` attempting to reach a file share on another host at `192.168.56.30` in the same subnet.

1. The workstation checks its routing table; because both addresses are in the same subnet, no default gateway is needed. See [[Routing-Tables]] and [[Default-Gateway]].
2. It uses [[ARP]] to resolve `192.168.56.30` to a MAC address. ARP is a broadcast request answered by the target host; see [[ARP]].
3. The Ethernet frame is sent to the switch, which forwards it based on the destination MAC in its address table; see [[Switch]].
4. The target's TCP port 445 listener accepts the connection if its host firewall permits the source.
5. The attacker authenticates with stolen credentials or exploits a service flaw.
6. The same pattern repeats for each additional host.

```mermaid
sequenceDiagram
    participant A as "Compromised workstation<br/>192.168.56.20"
    participant SW as "Access switch"
    participant B as "Target host<br/>192.168.56.30"
    participant MON as "Internal sensor"

    A->>SW: "ARP broadcast: who has 192.168.56.30?"
    SW->>B: "ARP broadcast forwarded in VLAN"
    B->>SW: "ARP reply with MAC address"
    SW->>A: "ARP reply delivered"
    A->>B: "TCP SYN to port 445"
    B->>A: "SYN-ACK if host firewall permits"
    A->>B: "ACK and authentication attempt"
    SW-->>MON: "traffic copy via SPAN"
    B-->>MON: "host log via agent"
    MON->>MON: "correlate scanning pattern"
```

The diagram shows why detection is possible even without a perimeter. The sensor sees an unusual burst of ARP requests and connections to port 445 from one host. A baseline of normal internal behaviour makes that pattern visible; see [[Network-Monitoring]]. If the two hosts are in different VLANs, the traffic also crosses a Layer 3 gateway where an ACL can deny it outright.

## Internal controls for east-west traffic

- VLAN and subnet separation, so broadcast domains are small and routing becomes a policy point; see [[Network-Segmentation]].
- Inter-VLAN ACLs with default deny, which stop many lateral paths before they start; see [[Network-Security-Policies]].
- Internal firewalls between sensitive zones, adding stateful inspection and logs.
- Host firewalls on every endpoint, which still apply when traffic never leaves a VLAN.
- Identity-bound policy, so a credential cannot be reused from an unexpected device; see [[Zero-Trust-Architecture]].
- Microsegmentation for application-level policy; see Module 3's [[Microsegmentation]].
- East-west monitoring: flow records, ARP anomaly detection, and alerts on scanning patterns.
- Management isolation through jump hosts and a management VLAN; see [[Internal-Network-Security]].

> [!important+] Same-subnet traffic is the hard case
>
> If two hosts are in the same VLAN, their traffic may never reach a router or firewall. Only the switch, the hosts themselves, and any monitoring attached to that segment can see or control it. That is why host firewalls and switch-level controls matter as much as core firewalls.

## Small office example

In the flat version of the office, every workstation shares one VLAN. A compromised laptop can ARP for any neighbour and attempt SMB connections without crossing a router. The only controls are the target's host firewall and local credentials. After segmentation into staff, guest, and management VLANs, guest-to-staff traffic crosses the router ACL and is denied, and staff-to-management traffic is denied except for the admin workstation. Staff-to-staff traffic remains within the VLAN, so host firewalls and endpoint protection carry that risk.

A pragmatic improvement is to place the NAS in its own VLAN with a single permitted file-sharing port, so that a compromised workstation must cross a policy point to reach the data. Verification uses a scan from a staff host to confirm that only the expected NAS port is reachable.

## Enterprise example

An enterprise treats east-west policy as a matrix of zone pairs. User zones cannot reach database zones directly; application tiers reach only their own database ports; management access comes from a jump host in the management zone; and site-to-site links carry only approved prefixes. Internal sensors at the core observe flows between zones, and host agents report connection attempts that violate workload policy.

A typical lateral movement alert combines several weak signals: an unusual number of ARP replies from one host, a burst of failed authentications using one account across several servers, and a new flow from a workstation to a server port it has never used before. No single signal proves an attack; the correlation does. [[Network-Threats]] maps these behaviours to ATT&CK techniques, and [[Network-Monitoring]] explains the telemetry.

## Design versus implementation

The design defines which internal groups may communicate and why. The implementation places VLANs, ACLs, firewalls, and sensors. Common gaps include an any-to-any rule between server VLANs, a sensor that sees only north-south traffic, a host firewall disabled for troubleshooting, and a new application placed in the wrong zone. [[Threat-Modeling-for-Networks]] checks the design; [[Network-Security-Assessment]] checks the implementation.

## Verification commands

On Cisco IOS 15.x:

```cisco
show ip access-lists
show vlan brief
show ip interface brief
```

These show internal policy entries, VLAN membership, and gateway status. Output is illustrative. A finding is a broad permit between user and server VLANs, or an access port in the management VLAN.

On a Linux lab host, confirm which internal services are listening:

```bash
ss -tulpen
```

A listening port without host firewall restriction is reachable from every zone that network policy permits. Read-only. On Windows, `Get-NetTCPConnection -State Listen` provides the equivalent view.

> [!warning+] Authorised testing only
>
> Internal scans must be confined to your own lab ranges. Adding a deny rule between zones can break applications; take snapshots and prepare rollback. Never probe or modify systems outside your authorised environment.

## References

- "MITRE ATT&CK — Lateral Movement, T1021 Remote Services" — MITRE, current. https://attack.mitre.org/. Accessed 2026-11-23.
- "Guidelines on Firewalls and Firewall Policy" (SP 800-41 Rev. 1) — NIST, 2009. https://doi.org/10.6028/NIST.SP.800-41r1. Accessed 2026-11-23.
- "Zero Trust Architecture" (SP 800-207) — NIST, 2020. https://doi.org/10.6028/NIST.SP.800-207. Accessed 2026-11-23.
- "Ethernet Address Resolution Protocol" (RFC 826) — IETF, 1982. https://www.rfc-editor.org/rfc/rfc826. Accessed 2026-11-23.
- "Guide to Intrusion Detection and Prevention Systems" (SP 800-94) — NIST, 2007. https://doi.org/10.6028/NIST.SP.800-94. Accessed 2026-11-23.
