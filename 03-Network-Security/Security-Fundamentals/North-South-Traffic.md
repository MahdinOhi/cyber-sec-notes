---
title: North-South Traffic
aliases:
  - Ingress and Egress Traffic
  - Client to Server Traffic Direction
tags:
  - network-security
  - fundamentals
  - traffic
type: concept
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# North-South Traffic

> [!info]+ Key idea
>
> North-south traffic crosses the boundary between an organisation's network and the outside world. It is the traffic an edge firewall was originally built to judge, and it still deserves explicit inbound and outbound policy.

## Definition and why the name

Network diagrams conventionally draw the internet at the top and internal networks at the bottom. Traffic moving between them is therefore drawn up and down, giving the name north-south. In precise terms, north-south traffic is any traffic that crosses a trust boundary between the organisation and an external domain: the internet, a partner network, a cloud provider's network, or a remote user's tunnel terminating at the edge.

Its opposite is [[East-West-Traffic]], which stays within the organisation. The distinction matters because the controls, threats, and evidence differ. External clients are unknown, so authentication and reputation matter; internal clients may be known, so authorisation and segmentation matter. [[Network-Trust-Boundaries]] explains why the boundary is the key concept.

## Components on a north-south path

| Component | Role | Typical location |
|---|---|---|
| Edge router | First IP hop, coarse ACLs, rate limiting, redundant links | Internet edge |
| Perimeter firewall | Stateful policy, NAT, logging, VPN termination | Edge or DMZ boundary |
| DMZ | Hosts that must be reachable from outside | Separate zone |
| Load balancer | Distributes inbound requests across servers | DMZ or server zone |
| Reverse proxy | Terminates TLS, hides backend topology | DMZ |
| DNS and SMTP relays | Published services with narrow rules | DMZ |
| Egress gateway | Controls and logs outbound traffic | Edge |
| IDS sensor | Observes a copy of traffic | Tap or SPAN at edge |

Not every network has all of these. A small office may have only a router doing firewall and NAT. An enterprise may have several of each for redundancy. [[Network-Security-Architecture]] shows where they fit.

## A packet walk

Assume a lab client on the internet side requests a published web service. The service is published at a private lab address `10.0.10.30` behind a firewall performing destination NAT. The numbered steps correspond to the diagram below.

```mermaid
flowchart TD
    Client["External client<br/>sends TCP SYN to published address"]
    Edge["Edge router<br/>ACL and rate limit"]
    FW["Firewall<br/>stateful rule, destination NAT"]
    IDS["Edge IDS<br/>copy of traffic"]
    LB["Load balancer / DMZ<br/>selects backend"]
    Web["Web server<br/>10.0.10.30"]
    Log["Log collector<br/>flow and deny records"]

    Client --> Edge
    Edge --> FW
    FW -->|"permitted new session"| LB
    LB --> Web
    FW --> Log
    Edge -.-> IDS
    FW -.-> IDS
    Web -->|"SYN-ACK via same state"| FW
    FW -->|"translated source"| Client
```

1. The client builds a TCP SYN aimed at the published address. It uses the three-way handshake described in [[TCP-Three-Way-Handshake]].
2. The edge router applies a coarse ACL. Traffic from obviously invalid sources or excessive rates can be dropped before consuming firewall capacity.
3. The firewall checks its policy. If the destination and port match a published service rule, it creates a session entry and performs destination NAT, rewriting the destination to the backend address. See [[NAT]].
4. A copy of the traffic reaches the IDS sensor. It can alert on known exploit patterns without sitting inline; see [[Network-Monitoring]].
5. A load balancer or reverse proxy selects a backend server. The server sees the connection as coming from the proxy or firewall, depending on configuration.
6. The SYN-ACK returns. The firewall recognises the existing session and permits the reply, translating the source address back to the published address.
7. Logs record the session: source, destination, ports, action, and bytes. These records are essential for attribution; see [[Network-Security-Objectives]].

Egress traffic follows the mirror image: an internal host initiates a connection, the firewall applies outbound policy and source NAT, and the edge router forwards it. Egress filtering is part of north-south security, not an optional extra. [[Network-Threats]] describes how command and control hides in outbound DNS and web traffic.

## Inbound versus outbound policy

| Direction | Typical rules | Main risks | Controls |
|---|---|---|---|
| Inbound | Permit published services; deny all else | Exploitation of public services, scanning, DDoS | Firewall rules, DMZ, WAF, rate limiting, patching |
| Outbound | Permit required destinations; deny all else | C2, exfiltration, malware downloads, botnet participation | Egress ACL, DNS control, proxy, TLS inspection where lawful, logging |

A common asymmetry is a carefully filtered inbound path and an unrestricted outbound path. That allows a compromised internal host to call home freely. [[Network-Security-Policies]] explains how to write both directions with default deny and explicit exceptions.

## Small office example

The office router performs NAT and stateful filtering. Inbound: no unsolicited sessions from the internet; only established return traffic and explicitly published services, if any. Outbound: all staff and guest hosts reach TCP 80 and 443; DNS goes to the router or a chosen resolver; management traffic is not allowed from the internet. Guest VLAN traffic is NATed with a separate source pool so logs can distinguish it. The edge ACL also drops private source addresses arriving from the internet, a basic anti-spoofing measure. Verification: from the lab's external segment, confirm that only published ports answer; from each internal VLAN, confirm that permitted web traffic works and that management ports do not.

## Enterprise example

An enterprise has two internet circuits, redundant edge routers, a pair of stateful firewalls, a DMZ with web, DNS, and mail relay, a reverse proxy tier, and an egress proxy for outbound web traffic. All remote access VPNs terminate at the edge and are subject to the same policy as internal zones. DNS queries from servers are forced to internal resolvers. Flow records and firewall logs go to a central collector.

The north-south policy is expressed in the zone matrix from [[Security-Zones]]: internet to DMZ on specific ports, DMZ to application on specific ports, no direct internet to data, and restricted outbound destinations from server zones. The design also accounts for failure: if the primary firewall fails, the secondary takes over without silently switching to an unfiltered path.

## Design versus implementation

The design states which services are published, which outbound destinations are allowed, and where edge controls sit. The implementation must realize it on the actual interfaces. Typical gaps include a NAT rule that publishes more than intended, an ACL applied in the wrong direction, an old "temporary" inbound permit, an egress rule that allows all protocols, or a sensor attached to a SPAN session that sees only one direction. [[Network-Security-Assessment]] covers verification.

## Verification commands

On a lab router or firewall:

```cisco
show ip access-lists
show ip nat translations
show ip interface brief
```

These show the rules, active translations, and interfaces. Output is illustrative and version-dependent. A finding is a translation that exposes an unintended internal host, or a permit entry that has hits from unexpected sources.

On a Linux host acting as an edge gateway:

```bash
ip route show
ip route get 8.8.8.8
```

The first command lists routes; the second shows which interface and source address the kernel would use for an external destination without sending a packet. This helps prove that traffic leaves through the intended filtered path. Read-only; full syntax in the ip-route manual page.

> [!warning+] Authorised testing only
>
> Probe only your own lab addresses. Changing NAT or ACL rules can cut internet access; save configuration and prepare rollback before any change. Never test edge rules against third-party systems.

## References

- "Guidelines on Firewalls and Firewall Policy" (SP 800-41 Rev. 1) — NIST, 2009. https://doi.org/10.6028/NIST.SP.800-41r1. Accessed 2026-11-23.
- "Internet Protocol" (RFC 791) — IETF, 1981. https://www.rfc-editor.org/rfc/rfc791. Accessed 2026-11-23.
- "The Transport Layer Security (TLS) Protocol Version 1.3" (RFC 8446) — IETF, 2018. https://www.rfc-editor.org/rfc/rfc8446. Accessed 2026-11-23.
- "ip-route(8) — Linux manual page" — man-pages project, 2026. https://man7.org/linux/man-pages/man8/ip-route.8.html. Accessed 2026-11-23.
- "Guide to Intrusion Detection and Prevention Systems" (SP 800-94) — NIST, 2007. https://doi.org/10.6028/NIST.SP.800-94. Accessed 2026-11-23.
