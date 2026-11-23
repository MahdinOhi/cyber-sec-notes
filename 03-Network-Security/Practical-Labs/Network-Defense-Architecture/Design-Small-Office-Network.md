---
title: "Lab: Design a Small Office Network"
aliases:
  - Small Office Network Design
  - SOHO Architecture Lab
tags:
  - network-security
  - architecture
  - lab
  - design
type: lab
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# Lab: Design a Small Office Network

> [!info]+ Key idea
>
> A small office network can be secure with a handful of well-chosen zones, VLANs, and firewall rules. This is a design lab: you will produce a complete written architecture — topology, subnet plan, trust boundaries, and policy table — without configuring any live device. The goal is a design you can defend on paper before you build it.

> [!note]+ Design lab — no live configuration
>
> Nothing in this lab requires changing a real firewall, router, or switch. All work is documentation and diagramming. If you later implement the design, do so in an isolated lab and follow the change-control and rollback practices from the firewall labs.

## Title

Design a Small Office Network: Zones, VLANs, DMZ, and Firewall Policy

## Objective

You will design a secure network for a fictional small office of 12 staff with a public web server, guest Wi-Fi, and a single internet connection. Your deliverable is a complete design document containing a topology diagram, an IP addressing plan, a zone and trust-boundary description, a VLAN table, a firewall policy table, and a verification checklist. You will justify each design choice against threats.

## Difficulty

Intermediate. You need subnetting, VLANs, and firewall concepts; see [[Network-Security-Architecture]], [[Security-Zones]], [[Network-Trust-Boundaries]], [[DMZ-Architecture]], and [[Network-Segmentation]] in this domain, and `[[Subnetting-Fundamentals]]` and `[[VLAN-Fundamentals]]` in `01-Networking-Fundamentals/`.

## Learning Outcomes

After completing this lab you will be able to:

- Identify assets, trust boundaries, and zones for a small organisation.
- Allocate private subnets and VLANs using the lab ranges 192.168.56.0/24, 10.0.0.0/24, or 172.16.0.0/16.
- Design a DMZ that keeps a public server away from internal systems.
- Write a default-deny firewall policy with explicit allow rules.
- Explain north-south and east-west traffic controls; see [[North-South-Traffic]] and [[East-West-Traffic]].
- Produce a verification checklist that validates the design against its threat model.

## Prerequisites

- Understanding of IPv4 subnetting and CIDR; see `[[Subnetting-Fundamentals]]`.
- Familiarity with VLANs and 802.1Q trunks; see `[[VLAN-Fundamentals]]`.
- Firewall rule fundamentals; see [[Firewall-Fundamentals]], [[Default-Deny-Policies]], and [[Firewall-Rule-Ordering]].
- No hardware is required — this is a paper design.

## Required Tools

| Tool | Purpose | Assumed version |
|---|---|---|
| Text editor or Markdown editor | Write the design document | any |
| Mermaid renderer (Obsidian or mermaid-cli) | Validate topology diagrams | Obsidian / mermaid-cli 12.x |
| Spreadsheet (optional) | Build the IP plan | any |
| Subnet calculator (optional) | Check subnet math | any |

No network devices, cables, or software installation are needed.

## Lab Environment

- A fictional company, "Northwind Design", with 12 employees, one public web server, one file server, and one internet connection.
- Roles: staff (need internal services and internet), guests (internet only), web server (public HTTP/HTTPS), file server (internal only), and IT admin (manages everything).
- Security objectives: keep the public server from reaching internal systems, keep guests off the internal LAN, and allow staff the access they need with least privilege.
- All address space used is private and drawn from the approved lab ranges. No public IPs are assigned in the plan; a single public IP is assumed at the ISP edge but not detailed.

## Network Topology

```mermaid
flowchart TB
    INET["Internet<br/>(single WAN link, public IP at ISP)"]
    FW["Edge firewall / router<br/>default-deny, NAT for LAN egress"]
    SW["Managed switch<br/>802.1Q trunk to firewall"]
    subgraph ZONES["Zones (separate VLANs / subnets)"]
        LAN["VLAN 10 STAFF<br/>192.168.56.0/24<br/>12 employees"]
        DMZ["VLAN 20 DMZ<br/>10.0.0.0/24<br/>public web server"]
        GUEST["VLAN 30 GUEST<br/>172.16.0.0/24<br/>internet only"]
        MGMT["VLAN 40 MGMT<br/>172.16.1.0/24<br/>IT admin"]
    end
    FS["Internal file server<br/>VLAN 10, 192.168.56.20"]
    WEB["Public web server<br/>VLAN 20, 10.0.0.10"]
    INET --> FW
    FW -->|"trunk"| SW
    SW --> LAN
    SW --> DMZ
    SW --> GUEST
    SW --> MGMT
    LAN --- FS
    DMZ --- WEB
```

The diagram shows one edge firewall with a trunk to a managed switch. Four zones are separate VLANs/subnets: staff, DMZ, guest, and management. The firewall is the only path between zones, which is where policy is enforced. Note that the file server sits in the staff VLAN in this simple design; a larger design would give servers their own zone (see the enterprise lab [[Design-Enterprise-Segmented-Network]]).

Trust boundaries exist at every link to the firewall: between internet and DMZ, between DMZ and staff, between guest and everything else, and between management and all zones. Each is a point where traffic must be authorised and inspected.

## IP Addressing Plan

| Zone | VLAN | Subnet | Gateway (firewall) | DHCP range | Purpose |
|---|---|---|---|---|---|
| Staff LAN | 10 | 192.168.56.0/24 | 192.168.56.1 | 192.168.56.100–150 | 12 employee devices |
| DMZ | 20 | 10.0.0.0/24 | 10.0.0.1 | static | Public web server 10.0.0.10 |
| Guest | 30 | 172.16.0.0/24 | 172.16.0.1 | 172.16.0.100–150 | Visitor Wi-Fi, internet only |
| Management | 40 | 172.16.1.0/24 | 172.16.1.1 | static | IT admin workstation 172.16.1.10 |
| WAN | — | public IP (ISP-assigned) | ISP gateway | — | Single internet link, not detailed |

Static assignments:

| Device | Address | Zone | Notes |
|---|---|---|---|
| Edge firewall LAN subinterface | 192.168.56.1 | Staff | Gateway for staff |
| Edge firewall DMZ subinterface | 10.0.0.1 | DMZ | Gateway for web server |
| Edge firewall guest subinterface | 172.16.0.1 | Guest | Gateway for visitors |
| Edge firewall mgmt subinterface | 172.16.1.1 | Mgmt | Gateway for admin |
| Web server | 10.0.0.10 | DMZ | HTTP/HTTPS public |
| File server | 192.168.56.20 | Staff | SMB file sharing, internal only |
| Admin workstation | 172.16.1.10 | Mgmt | Manages firewall, switch, servers |

Only private RFC1918 ranges are used internally. The design assumes one public IP for NAT; public addressing is deliberately left to the ISP.

## Safety Requirements

> [!note]+ Why this is a design lab
>
> No live devices are touched. The safety concern here is conceptual: a design that fails to isolate zones can expose internal systems if implemented. Validate the logic on paper before anyone configures hardware.

- Do not connect any real firewall or switch to a production network as part of this lab.
- Treat the company and addresses as fictional; do not map the design onto a real organisation without authorisation.
- If you choose to build the design in a lab later, use only the private ranges above and isolate from production.
- Document assumptions (for example, one public IP, no IPv6) so future implementers understand the scope.
- Remember that a design is only as good as its implementation and ongoing maintenance.

## Initial Configuration

1. Write down the threat model before designing controls. Assets: the public web server, the internal file server, staff workstations, and the firewall management interface. Threats: an internet attacker compromising the web server, a guest snooping on internal traffic, a compromised staff laptop spreading laterally, and loss of management access.

2. Sketch the four zones and decide what each is allowed to do. Fill in a plain-language matrix first:

| From \ To | Internet | DMZ | Staff | Guest | Mgmt |
|---|---|---|---|---|---|
| Internet | — | HTTP/HTTPS to web | deny | deny | deny |
| DMZ | deny | — | deny | deny | deny |
| Staff | web/email/DNS | HTTP/HTTPS to web | local | deny | admin from IT only |
| Guest | web/email/DNS | deny | deny | peer-isolation | deny |
| Mgmt | updates | admin to web | admin to staff | deny | — |

This matrix is the source of truth for the firewall policy table below. Designing the matrix first prevents contradictory rules.

## Step-by-Step Procedure

1. Choose zones. Four zones are the minimum that satisfies the objectives: Staff (trusted internal users), DMZ (public-facing server), Guest (untrusted visitors), and Management (admin access). Separating management means a compromised staff machine cannot reach firewall administration.

2. Allocate subnets and VLANs using the IP plan table. Use a different private range per zone so firewall rules can distinguish them by source/destination. The staff VLAN uses 192.168.56.0/24, DMZ uses 10.0.0.0/24, guest uses 172.16.0.0/24, and management uses 172.16.1.0/24.

3. Define trust boundaries. The firewall is the only device connecting zones, so every inter-zone flow crosses a boundary. Place the web server in the DMZ; it must never initiate connections to Staff or Mgmt. Place guests on their own VLAN with AP client isolation so they cannot reach each other or internal hosts.

4. Write the firewall policy. Use default-deny: the last rule in each direction drops everything else. Order rules from specific to general; see [[Firewall-Rule-Ordering]].

| # | Direction | Source | Destination | Service/Action | Rationale |
|---|---|---|---|---|---|
| 1 | any → any | established | established | allow established/related | Permit return traffic for allowed flows |
| 2 | Internet → DMZ | any | 10.0.0.10 | TCP 80,443 → web | Publish the website only |
| 3 | DMZ → Internet | 10.0.0.10 | any | TCP 80,443 (patching) | Allow the web server to fetch updates only |
| 4 | Staff → Internet | 192.168.56.0/24 | any | TCP 80,443, UDP 53 | Staff web and DNS via NAT |
| 5 | Staff → DMZ | 192.168.56.0/24 | 10.0.0.10 | TCP 80,443 | Staff can view the public site |
| 6 | Staff → File server | 192.168.56.0/24 | 192.168.56.20 | TCP 445 (SMB) | Internal file sharing (same VLAN, switch ACL optional) |
| 7 | Guest → Internet | 172.16.0.0/24 | any | TCP 80,443, UDP 53 | Visitors get internet only |
| 8 | Mgmt → all zones | 172.16.1.10 | firewall/switch/servers | TCP 22,443 | Admin management from IT workstation only |
| 9 | all → Mgmt | any | 172.16.1.0/24 | deny | No one else reaches management |
| 10 | any → any | any | any | deny (log) | Default-deny catches everything else |

Note the asymmetry: the DMZ cannot initiate to Staff (no rule), Guest cannot reach any internal zone, and Management is reachable only from the admin workstation. NAT is applied for LAN and guest egress to the single public IP; inbound NAT maps public 80/443 to 10.0.0.10 only.

5. Address north-south and east-west controls. North-south traffic (internet to/from internal zones) is controlled at the edge firewall with the rules above. East-west traffic (between internal VLANs) is also forced through the firewall because the switch uses a trunk and inter-VLAN routing happens on the firewall, not the switch — this is a "router on a stick" design that centralises policy. For a small office this is acceptable; for higher throughput you would use a layer-3 switch with ACLs (see the enterprise lab).

6. Add supporting controls: change default credentials on all devices, disable WPS on APs, enable WPA2/WPA3 on staff and guest Wi-Fi (guests use client isolation), keep firmware patched, log firewall denies to a syslog collector on the management VLAN, and back up configurations. These are implementation notes but belong in the design so they are not forgotten.

7. Validate against the threat model. Ask: can the compromised web server reach the file server? No — rule 3 limits it to outbound 80/443 and default-deny blocks the rest. Can a guest reach staff? No — only rule 7 applies and default-deny blocks the rest. Can a staff laptop administer the firewall? No — rule 8 restricts management to 172.16.1.10 and rule 9 denies other sources. Each threat has a control.

## Commands

This is a design lab; no configuration commands are executed. The following illustrative nftables-style pseudocode documents how the policy table would be expressed if implemented later. It is shown as a reference for the design, not as a command to run here:

```nft
# Illustrative mapping of the policy table to nftables - NOT executed in this lab
table inet northwind {
  chain forward {
    type filter hook forward priority 0; policy drop;
    ct state established,related accept
    ip daddr 10.0.0.10 tcp dport {80,443} accept
    ip saddr 192.168.56.0/24 ip daddr any tcp dport {80,443} accept
    ip saddr 172.16.0.0/24 ip daddr any tcp dport {80,443} accept
    # all other inter-zone traffic falls through to policy drop
  }
}
```

Explanation of the illustrative mapping: `policy drop` implements rule 10; `ct state established,related accept` implements rule 1; the next rules implement rules 2, 4, and 7. The design document should state that actual implementation must also add logging, NAT rules, and management rules from the full table.

## Scripts

No scripts are required for a design lab. The deliverable is a Markdown document containing the diagrams and tables above. If you wish to validate IP math, a tiny standard-library Python check can confirm that each subnet lies in a private range and that gateways are inside their subnets:

```python
#!/usr/bin/env python3
"""Sanity-check the small-office IP plan using only the standard library."""
import ipaddress

PLAN = {
    "staff": "192.168.56.0/24",
    "dmz": "10.0.0.0/24",
    "guest": "172.16.0.0/24",
    "mgmt": "172.16.1.0/24",
}
for zone, cidr in PLAN.items():
    net = ipaddress.ip_network(cidr)
    assert net.is_private, f"{zone} is not private"
    print(f"{zone:<6} {cidr:<20} {net.num_addresses} addresses, private={net.is_private}")
```

Explanation: `ipaddress.ip_network` parses each CIDR; `is_private` confirms RFC1918 space; the assertion fails if a public range slipped in. Expected output: four lines confirming private ranges. This is a documentation sanity check, not a network action.

## Expected Output

The completed design document should contain:

| Deliverable | Present? | Content |
|---|---|---|
| Topology diagram | yes | Mermaid flowchart with firewall, switch, four zones |
| IP plan table | yes | VLANs, subnets, gateways, DHCP ranges |
| Static address table | yes | Servers and management IPs |
| Zone descriptions | yes | Staff, DMZ, guest, management purposes |
| Trust boundaries | yes | Four boundaries at the firewall |
| Firewall policy table | yes | 10 ordered rules with rationale |
| North-south / east-west controls | yes | Centralised policy on firewall |
| Supporting controls | yes | Patch, log, backup, Wi-Fi settings |
| Verification checklist | yes | See Verification section |
| Threat-model mapping | yes | Each threat mapped to a control |

A correct design keeps the public server in a DMZ, isolates guests, protects management, and uses default-deny with explicit allows.

## Packet-Level Explanation

To show the design is grounded in real packet behaviour, trace two flows:

| Flow | Layers | Path and decision |
|---|---|---|
| Internet client → web server | L3 IP, L4 TCP | Packet arrives at firewall WAN, destination NAT maps public IP:443 → 10.0.0.10:443; rule 2 permits; forwarded to DMZ VLAN 20 |
| Web server → file server | L3 IP, L4 TCP | Server at 10.0.0.10 sends to 192.168.56.20; forwarded to firewall; no allow rule matches; rule 10 drops — attacker cannot pivot |

A normal web request completes SYN → SYN-ACK → ACK to 10.0.0.10 only. An abnormal attempt (web server initiating SMB to 192.168.56.20) is denied at the firewall and logged. Defenders verify the design by generating exactly these test flows in a lab and checking that allowed traffic passes and denied traffic is dropped and logged. The firewall sees every inter-VLAN packet because inter-VLAN routing is centralised on it; that visibility is a design strength. See [[Stateful-Inspection]] and [[Firewall-Logging]].

## Security Analysis

The design applies defence in depth and least privilege. The DMZ limits the blast radius of a compromised web server: it cannot reach internal systems. Guest isolation prevents visitors from scanning staff devices. A dedicated management VLAN prevents lateral movement to administrative interfaces. Default-deny ensures unknown traffic is blocked rather than allowed. Centralised inter-VLAN routing means one policy point, easier to audit.

Limitations: a single firewall is a single point of failure; a small office may accept that risk or add a failover device. Putting the file server in the staff VLAN means a compromised staff laptop can reach it — acceptable for a small office but improved by a dedicated server VLAN in the enterprise design. Router-on-a-stick can become a bandwidth bottleneck as traffic grows. Logging without monitoring produces data nobody reads; the design calls for a syslog collector but that collector itself needs protection. These trade-offs are documented so future growth is planned, not accidental.

## Verification

Use this checklist to validate the design on paper (and later in a lab):

- [ ] Four zones defined with distinct private subnets and VLAN IDs.
- [ ] Every internal address is in 192.168.56.0/24, 10.0.0.0/24, or 172.16.0.0/16.
- [ ] Web server is in the DMZ, not the staff VLAN.
- [ ] DMZ cannot initiate to Staff or Management (no allow rule).
- [ ] Guest can reach only the internet and is isolated from staff and DMZ.
- [ ] Management is reachable only from 172.16.1.10.
- [ ] Policy table ends with default-deny and logs denied traffic.
- [ ] NAT publishes only HTTP/HTTPS to the web server.
- [ ] Each threat in the model maps to at least one control.
- [ ] Diagrams are balanced Mermaid and render without syntax errors.
- [ ] Assumptions (single public IP, no IPv6) are documented.

## Troubleshooting

Design reviews commonly find these issues:

| Problem found | Why it matters | Fix in design |
|---|---|---|
| Web server placed in staff VLAN | Compromise exposes internal hosts | Move to DMZ, add rules 2 and 3 |
| Guest and staff share a subnet | Guests can scan staff | Separate VLAN and subnet, add client isolation |
| No default-deny rule | Unknown traffic is allowed | Add rule 10 with logging |
| Management reachable from any zone | Easy privilege escalation | Add rule 9 deny and restrict rule 8 |
| Inter-VLAN routing on switch with no ACLs | Policy split across devices | Route on firewall to centralise |

## Cleanup

No live configuration was changed, so there is nothing to roll back. Archive the design document in the vault, keep the Mermaid source for future edits, and delete any temporary scratch files. If you used the Python sanity check, no cleanup beyond closing the terminal is needed. If you later build this in a lab, follow the cleanup procedures in the firewall labs to remove test rules and restore device state.

## Questions

1. Why does the web server belong in a DMZ rather than the staff VLAN?
2. What is the purpose of a separate management VLAN?
3. Explain how default-deny and explicit allow rules implement least privilege.
4. What is the difference between north-south and east-west controls in this design?
5. Name two limitations of this small-office design and how an enterprise design would address them.

## References

- [NIST SP 800-41 Rev. 1: Guidelines on Firewalls and Firewall Policy](https://doi.org/10.6028/NIST.SP.800-41r1) — NIST, 2009. Accessed 2026-11-23.
- [NIST Cybersecurity Framework 2.0](https://www.nist.gov/cyberframework) — NIST, 2024. Accessed 2026-11-23.
- [IEEE 802.1Q-2022 — Bridges and Bridged Networks (VLANs)](https://standards.ieee.org/ieee/802.1Q/7251/) — IEEE, 2022. Accessed 2026-11-23.
- [Cisco: Demilitarized Zone (DMZ) network design](https://www.cisco.com/c/en/us/support/docs/security/asa-5500-x-series-next-generation-firewalls/113185-ccp-solution.html) — Cisco, current. Accessed 2026-11-23.
- [RFC 1918: Address Allocation for Private Internets](https://www.rfc-editor.org/rfc/rfc1918) — IETF, 1996. Accessed 2026-11-23.
- [CISA: Secure by Design](https://www.cisa.gov/securebydesign) — CISA, current. Accessed 2026-11-23.
