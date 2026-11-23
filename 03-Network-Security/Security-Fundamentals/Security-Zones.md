---
title: Security Zones
aliases:
  - Network Zones
  - Zone-Based Security
tags:
  - network-security
  - fundamentals
  - architecture
type: concept
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# Security Zones

> [!info]+ Key idea
>
> A security zone is a group of assets that share a trust level and a policy. Zones turn an abstract boundary into a practical unit: traffic inside a zone is governed by one rule set, and traffic between zones is governed by an explicit policy.

## What a zone is

A security zone (often just "zone") is a logical container for systems with similar trust and similar communication needs. Members of a zone are not necessarily physically together; the zone is defined by policy, not by cabling. A zone may map to a VLAN, a subnet, a VRF, a firewall interface, or a cloud virtual network, but those are implementation choices.

Zones exist because treating every host individually does not scale. An enterprise with thousands of endpoints cannot write a unique rule for each pair. Grouping hosts by role and trust level produces a manageable matrix: users to servers, DMZ to database, management to everything, guests to internet only. [[Network-Trust-Boundaries]] explains why each crossing needs a check; a zone is the unit on which that check is expressed.

> [!note+] Zone versus VLAN
>
> A VLAN is a Layer 2 broadcast domain; a zone is a policy concept. One zone can span several VLANs, and one VLAN can be split into several zones by firewall policy. Confusing the two leads to designs where the VLAN list is treated as the security model when it is only a transport detail.

## Zone design principles

1. Group by trust and function, not by convenience. A zone should contain systems that can be treated alike in policy.
2. Make the default deny. Anything not explicitly permitted between zones is blocked.
3. Keep zones few enough to manage and many enough to contain damage. Too few gives no isolation; too many creates unmanageable rule sprawl.
4. Give management its own zone. Administrative access is powerful and should not share a zone with ordinary users.
5. Define both directions. Outbound (egress) policy matters as much as inbound, because compromised hosts initiate connections.
6. Log every zone crossing that carries sensitive traffic.
7. Name zones clearly and document their purpose in one sentence each.

[[Threat-Modeling-for-Networks]] supplies the method for deciding which zones are needed: identify assets, identify adversaries, mark trust changes, and then place zones at those changes.

## A reference zone layout

```mermaid
flowchart LR
    Internet["Untrusted: Internet"]
    Edge["Edge zone"]
    DMZ["DMZ zone<br/>public services"]
    App["Application zone"]
    Data["Data zone<br/>databases and files"]
    User["User zone<br/>staff"]
    Guest["Guest zone<br/>visitors and BYOD"]
    Mgmt["Management zone<br/>jump host and NMS"]
    Cloud["Cloud zone<br/>remote workloads"]

    Internet --> Edge
    Edge --> DMZ
    DMZ -->|"specific ports only"| App
    App -->|"database port only"| Data
    User --> App
    Guest -->|"internet only"| Edge
    Mgmt -->|"admin protocols"| App
    Mgmt -->|"admin protocols"| Data
    Mgmt -->|"admin protocols"| Edge
    Cloud -->|"site-to-site tunnel"| App
```

The layout uses tiers for servers (DMZ, application, data) so that a compromised public server cannot reach the database directly. It also keeps guests off internal zones entirely. The management zone has wide reach by design, which makes it part of the trusted computing base discussed in [[Network-Trust-Boundaries]]; it must therefore be the most carefully controlled zone.

## Zone-to-zone policy matrix

A matrix is the clearest way to express zone policy. Each cell says what the source zone may do to the destination zone. A compact example for the diagram above:

| Source ↓ / Destination → | Internet | DMZ | Application | Data | User | Guest | Management |
|---|---|---|---|---|---|---|---|
| Internet | n/a | HTTP/HTTPS to published hosts | deny | deny | deny | deny | deny |
| DMZ | DNS and updates via proxy | internal DMZ traffic | specific app ports | deny | deny | deny | deny |
| Application | via proxy | deny | internal app traffic | DB port | deny | deny | deny |
| Data | deny | deny | deny | internal data traffic | deny | deny | deny |
| User | HTTP/HTTPS via proxy | HTTP/HTTPS | approved app ports | deny | same-zone per policy | deny | deny |
| Guest | HTTP/HTTPS direct | deny | deny | deny | deny | same-zone isolated | deny |
| Management | admin updates | admin ports | admin ports | admin ports | admin ports | deny | internal management |

Read the table as a default-deny matrix: only listed services are permitted, and everything else is denied and logged. In implementation, each "permit" becomes one or more firewall or ACL entries, and the deny is the implicit final rule. [[Network-Security-Policies]] explains how to write those rules safely.

## Small office example

The accounting office uses three zones:

- Staff zone: VLAN 10, subnet `192.168.56.0/25`, workstations and the NAS data interface.
- Guest zone: VLAN 20, subnet `192.168.56.128/25`, wireless guests with client isolation.
- Management zone: VLAN 99, subnet `10.0.99.0/24`, router, switch management addresses, and the NAS administration interface.

Policy: guests reach the internet only; staff reach the internet and the NAS file ports; only the designated admin workstation at `192.168.56.10` reaches VLAN 99; nothing in staff or guest reaches NAS management. The NAS has two logical interfaces, one in staff for file sharing and one in management for administration, so a single device participates in two zones with different policies.

Verification from the lab: from a guest host, attempt to reach the NAS and confirm failure; from a staff host other than the admin workstation, attempt to reach the router's management address and confirm failure; from the admin workstation, confirm success. Then review `show vlan brief` and the ACL hit counts to confirm the implementation matches the matrix. A common error is leaving the NAS management interface bound to all VLANs, which effectively places it in the staff zone as well.

## Enterprise example

A two-site enterprise defines eight zones: internet edge, DMZ, application, data, user (per site), guest, management, and payment. The payment zone is isolated to reduce the scope of PCI DSS assessment; see [[Network-Security-Standards]]. Each zone pair in the matrix has an owner and a change record. New rules require an expiry date unless they are permanent policy.

Zones extend across sites through a site-to-site tunnel, with the same zone names on both sides. The threat model states that a compromise in one site's user zone must not grant access to the other site's data zone; the firewall policy enforces this by treating site and zone as separate dimensions. Management traffic is carried on a separate logical path so that a congestion event in the user zone does not delay administrative access. Monitoring sensors are placed at the DMZ boundary and the application-data boundary, because those crossings carry the most sensitive flows. [[Network-Monitoring]] covers sensor placement.

## Design versus implementation

Design produces the matrix and the zone definitions. Implementation produces VLAN assignments, subnets, ACLs, firewall rules, VRFs, and host bindings. The two diverge in predictable ways:

- A new server is placed in the nearest convenient VLAN rather than its designated zone.
- A temporary rule for a project becomes permanent because nobody removes it.
- A management service binds to all interfaces, crossing zones unintentionally.
- A zone is documented but never enforced because no device sits at its boundary.

The only reliable defence is periodic verification: compare the running configuration and observed flows against the matrix. [[Network-Security-Assessment]] describes the evidence; [[Network-Security-Lifecycle]] ensures the review happens on a schedule.

## Useful read-only checks

On Cisco IOS 15.x:

```cisco
show vlan brief
show ip interface brief
show ip access-lists
```

These show zone membership at Layer 2, zone gateways at Layer 3, and the rules that enforce the matrix. Output is illustrative and version-dependent. A finding is an interface in the wrong VLAN or a permit entry that does not appear in the matrix.

On a Linux host acting as a zone gateway:

```bash
ip route show
```

This lists the routes that determine which interfaces a packet uses between zones. It is read-only. Verify intended paths with `ip route get <destination>` as described in [[Network-Segmentation]].

> [!warning+] Access-affecting changes
>
> Adding or removing a VLAN, changing an interface's subnet, or editing an ACL can disconnect hosts. In the lab, save the configuration, keep out-of-band access, and prepare the reverse command before each change. Never apply a zone change on a network shared with other users.

## References

- "Guidelines on Firewalls and Firewall Policy" (SP 800-41 Rev. 1) — NIST, 2009. https://doi.org/10.6028/NIST.SP.800-41r1. Accessed 2026-11-23.
- "Zero Trust Architecture" (SP 800-207) — NIST, 2020. https://doi.org/10.6028/NIST.SP.800-207. Accessed 2026-11-23.
- "Security and Privacy Controls for Information Systems and Organizations" (SP 800-53 Rev. 5) — NIST, 2020. https://doi.org/10.6028/NIST.SP.800-53r5. Accessed 2026-11-23.
- "IEEE 802.1Q — Bridges and Bridged Networks" — IEEE Standards Association, current version. https://standards.ieee.org/. Accessed 2026-11-23.
- "The Protection of Information in Computer Systems" — Jerome H. Saltzer and Michael D. Schroeder, Proceedings of the IEEE, 63(9), 1975. https://doi.org/10.1109/PROC.1975.9939. Accessed 2026-11-23.
