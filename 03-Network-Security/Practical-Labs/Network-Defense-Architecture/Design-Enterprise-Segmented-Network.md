---
title: "Lab: Design an Enterprise Segmented Network"
aliases:
  - Enterprise Segmented Network Design
  - Enterprise Architecture Lab
tags:
  - network-security
  - architecture
  - lab
  - design
  - segmentation
type: lab
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# Lab: Design an Enterprise Segmented Network

> [!info]+ Key idea
>
> An enterprise network is not one big LAN; it is a set of zones separated by trust boundaries, with policy enforced at each boundary. This design lab scales the small-office ideas into multiple sites, a server farm, a DMZ, dedicated security management, and a zero-trust overlay. You will produce the full design on paper — no live devices are touched.

> [!note]+ Design lab — no live configuration
>
> This is a documentation exercise. Do not reconfigure any real router, firewall, or switch. The deliverable is a written architecture with diagrams, tables, and a verification checklist that could guide a future isolated-lab build or a real project under proper change control.

## Title

Design an Enterprise Segmented Network: Multi-Site Zones, Microsegmentation, and Zero Trust

## Objective

You will design a segmented enterprise network for a fictional organisation with two sites, 400 users, a data centre, a public DMZ, guest access, and a security operations function. Your deliverable is a complete design document with a hierarchical topology, an IP addressing plan across all zones, a trust-boundary matrix, a firewall policy table, microsegmentation and zero-trust notes, and a verification checklist.

## Difficulty

Advanced. You should be comfortable with VLANs, subnetting, routing, firewalls, and the concepts in [[Secure-Network-Architecture]], [[Microsegmentation]], [[Zero-Trust-Network-Architecture]], [[Internal-Network-Segmentation]], and [[NAC-Implementation]] in this domain, plus `[[Subnetting-Fundamentals]]` and `[[VLAN-Fundamentals]]` in `01-Networking-Fundamentals/`.

## Learning Outcomes

After completing this lab you will be able to:

- Design a hierarchical, multi-site network with clearly defined zones and trust boundaries.
- Allocate a structured IP plan using private ranges across many VLANs and sites.
- Apply segmentation at multiple layers: between sites, between zones, and between workloads.
- Write a layered firewall policy covering internet, DMZ, user, server, and management zones.
- Explain how microsegmentation and zero trust reduce lateral movement.
- Verify a design against a threat model with a structured checklist.

## Prerequisites

- Completion of [[Design-Small-Office-Network]] or equivalent design experience.
- Understanding of VLANs, trunks, routing, NAT, and stateful firewalls.
- Familiarity with [[Network-Security-Architecture]], [[Zero-Trust-Architecture]], [[North-South-Traffic]], and [[East-West-Traffic]].
- No hardware is needed; this is a paper design.

## Required Tools

| Tool | Purpose | Assumed version |
|---|---|---|
| Markdown editor | Write the design document | any |
| Mermaid renderer | Validate diagrams | Obsidian / mermaid-cli 12.x |
| Spreadsheet (optional) | Manage the IP plan | any |
| Python 3.11 (optional) | Subnet validation | standard library `ipaddress` |

## Lab Environment

- Fictional organisation "Globex Ltd": headquarters (HQ) with 300 users, a branch office with 100 users, a data centre (DC) hosting internal applications, a public DMZ with web and mail gateways, guest Wi-Fi at both sites, and a security operations centre (SOC) segment.
- Two WAN links: HQ-to-DC and branch-to-HQ, assumed to be encrypted IPsec site-to-site VPNs over a provider network (see [[IPsec]] and [[VPN-Technologies]]). Public internet enters only at HQ and DC through edge firewalls.
- Security objectives: prevent lateral movement between user and server zones, protect management planes, isolate guests, filter east-west traffic between workloads, and enforce identity-aware access for sensitive applications.
- All internal addressing uses private lab ranges: 10.0.0.0/16 for HQ, 172.16.0.0/16 for the branch, and 192.168.56.0/24 reserved for isolated lab/design testing. No public IPs are assigned to internal hosts.

## Network Topology

```mermaid
flowchart TB
    INET["Internet"]
    EDGE["HQ / DC edge firewalls<br/>default-deny, NAT, IPS"]
    subgraph HQ["HQ site — 10.0.0.0/16"]
        HQUSERS["VLAN 10 USERS<br/>10.0.10.0/24"]
        HQVOICE["VLAN 20 VOICE<br/>10.0.20.0/24"]
        HQGUEST["VLAN 30 GUEST<br/>10.0.30.0/24"]
        HQMGMT["VLAN 40 MGMT<br/>10.0.40.0/24"]
    end
    subgraph DC["Data centre — 10.1.0.0/16"]
        DCAPP["VLAN 50 APPS<br/>10.1.50.0/24"]
        DCDB["VLAN 60 DATABASES<br/>10.1.60.0/24"]
        DCDMZ["VLAN 70 DMZ<br/>10.1.70.0/24<br/>web + mail gateways"]
    end
    subgraph BR["Branch — 172.16.0.0/16"]
        BRUSERS["VLAN 10 USERS<br/>172.16.10.0/24"]
        BRGUEST["VLAN 30 GUEST<br/>172.16.30.0/24"]
    end
    SOC["SOC / security management<br/>10.9.0.0/24"]
    VPN["Encrypted WAN (IPsec)<br/>HQ <-> DC <-> Branch"]
    INET --> EDGE
    EDGE --> HQ
    EDGE --> DC
    HQ --> VPN
    BR --> VPN
    VPN --> DC
    SOC --> EDGE
```

The diagram shows three sites connected by encrypted WAN links, edge firewalls for internet access, and zones within each site. The SOC segment holds logging, IDS management, and NAC controllers. Every arrow crossing a zone boundary is a policy enforcement point. Voice is separated from data; guests are isolated; databases sit behind applications; the DMZ holds public services.

Trust boundaries exist:

1. Internet ↔ edge firewalls (untrusted to DMZ).
2. DMZ ↔ internal application zones (semi-trusted to trusted).
3. User zones ↔ server zones (least-trust east-west).
4. Guest zones ↔ all internal zones (untrusted).
5. Management/SOC ↔ everything (high privilege, tightly sourced).
6. Site ↔ site across the WAN (encrypted and filtered at each end).

## IP Addressing Plan

| Site / Zone | VLAN | Subnet | Gateway | DHCP/static | Purpose |
|---|---|---|---|---|---|
| HQ Users | 10 | 10.0.10.0/24 | 10.0.10.1 | DHCP .100–.250 | 300 staff (multiple /24s as needed) |
| HQ Voice | 20 | 10.0.20.0/24 | 10.0.20.1 | DHCP .100–.200 | IP phones |
| HQ Guest | 30 | 10.0.30.0/24 | 10.0.30.1 | DHCP .100–.200 | Visitors, internet only |
| HQ Management | 40 | 10.0.40.0/24 | 10.0.40.1 | static | Network device management |
| DC Apps | 50 | 10.1.50.0/24 | 10.1.50.1 | static | Application servers |
| DC Databases | 60 | 10.1.60.0/24 | 10.1.60.1 | static | Database servers |
| DC DMZ | 70 | 10.1.70.0/24 | 10.1.70.1 | static | Web/mail gateways |
| Branch Users | 10 | 172.16.10.0/24 | 172.16.10.1 | DHCP .100–.250 | 100 staff |
| Branch Guest | 30 | 172.16.30.0/24 | 172.16.30.1 | DHCP .100–.200 | Visitors |
| SOC | 90 | 10.9.0.0/24 | 10.9.0.1 | static | SIEM, IDS mgmt, NAC |
| Lab/design test | — | 192.168.56.0/24 | 192.168.56.1 | static | Isolated validation only |

Notes: HQ users exceed one /24, so in a real design you would allocate a /23 (10.0.10.0/23) or several /24s; this plan shows one representative subnet per zone. All ranges are private per RFC 1918. The WAN uses the site aggregate ranges (10.0.0.0/16, 10.1.0.0/16, 172.16.0.0/16) as encryption and routing domains.

## Safety Requirements

> [!note]+ Design-only scope
>
> No live network is changed. The principal safety requirement is conceptual correctness: a flawed design that reaches production can expose data. Validate every boundary and rule on paper, and use the isolated 192.168.56.0/24 range if you later prototype.

- Treat the organisation and addresses as fictional; do not map them onto a real network without authorisation.
- Do not connect lab devices to production when prototyping this design.
- Document assumptions (two WANs, no IPv6 detailed, one public IP per site) so implementers know the scope.
- Protect the design document itself; it reveals security architecture and should be handled as internal information.
- Any future implementation must follow change control, backups, and rollback procedures.

## Initial Configuration

1. Define assets and threat model. Critical assets: customer database in DC VLAN 60, application servers in VLAN 50, internet-facing web/mail in DMZ 70, network device management in VLAN 40, and SOC tooling in 10.9.0.0/24. Threats: external compromise of DMZ, lateral movement from a user device to databases, guest access to internal resources, credential theft enabling management access, and interception of WAN traffic.

2. Fill in a zone-to-zone trust matrix before writing rules. "Allow" means narrowly scoped and stateful.

| From \ To | Internet | DMZ | Apps | DB | Users | Guest | Mgmt/SOC |
|---|---|---|---|---|---|---|---|
| Internet | — | 80,443 | deny | deny | deny | deny | deny |
| DMZ | 80,443 (updates) | — | specific APIs only | deny | deny | deny | deny |
| Apps | updates | deny | — | 1433/3306 specific | deny | deny | deny |
| DB | deny | deny | deny | — | deny | deny | deny |
| Users | 80,443,53 | 80,443 | app ports | deny (via apps only) | local | deny | deny |
| Guest | 80,443,53 | deny | deny | deny | deny | isolated | deny |
| Mgmt/SOC | updates | admin | admin | admin | admin | deny | — |

The matrix enforces that users reach databases only through applications, guests are fully isolated, and management sources are restricted to the SOC zone.

## Step-by-Step Procedure

1. Choose a hierarchical design. Three sites (HQ, branch, DC) connect via encrypted WAN links. Each site has an edge or distribution layer that enforces inter-zone policy, and an access layer with VLANs. The SOC segment is a dedicated management zone. This structure scales better than the small office's single firewall.

2. Allocate the IP plan from the table. Use a consistent scheme: second octet identifies site function (10.0 = HQ, 10.1 = DC, 10.9 = SOC), third octet identifies zone (10 users, 20 voice, 30 guest, 40 mgmt, 50 apps, 60 DB, 70 DMZ). Consistency makes rules and troubleshooting predictable; see [[Network-Security-Policies]].

3. Define trust boundaries as listed in the topology section. For each boundary, state the default action (deny) and the narrow exceptions from the matrix.

4. Write the layered firewall policy. This table is the core deliverable; rules are evaluated top-down, followed by default-deny.

| # | Boundary | Source | Destination | Service/Action | Rationale |
|---|---|---|---|---|---|
| 1 | all | established | established | allow established/related | Stateful return traffic |
| 2 | Internet→DMZ | any | 10.1.70.0/24 | TCP 80,443 to web/mail | Publish public services |
| 3 | DMZ→Internet | 10.1.70.0/24 | any | TCP 80,443, UDP 53 | Patch/AV updates only |
| 4 | DMZ→Apps | 10.1.70.0/24 | 10.1.50.0/24 | specific TCP app ports | Narrow API calls only |
| 5 | Users→Internet | 10.0.10.0/24, 172.16.10.0/24 | any | TCP 80,443, UDP 53 | Web/DNS via NAT |
| 6 | Users→Apps | user VLANs | 10.1.50.0/24 | app service ports | Users reach apps |
| 7 | Apps→DB | 10.1.50.0/24 | 10.1.60.0/24 | DB ports (e.g. 3306) | Only apps reach databases |
| 8 | Guest→Internet | guest VLANs | any | TCP 80,443, UDP 53 | Internet only, isolated |
| 9 | Mgmt/SOC→all | 10.9.0.0/24 | device mgmt IPs | TCP 22,443,161 | Admin from SOC only |
| 10 | Voice→PBX | 10.0.20.0/24 | call controller | RTP/SIP | Voice kept separate |
| 11 | WAN | site aggregates | site aggregates | IPsec-encapsulated, filtered | Encrypted inter-site, policy at both ends |
| 12 | all | any | any | deny + log | Default-deny |

Note rule 7: users never connect directly to databases — traffic must pass through applications, a strong east-west control. Rule 4 limits DMZ-to-app communication to specific ports, so a compromised web server cannot roam. Rule 9 centralises management at the SOC.

5. Add microsegmentation. Within the Apps and DB VLANs, use host-based or hypervisor-based firewalls (or distribution-switch ACLs) so that even devices in the same VLAN cannot freely communicate. For example, application tier A may talk only to database instance B on port 3306, and no other peer. This is the essence of [[Microsegmentation]]: policy follows the workload, not just the subnet. In virtualised environments this is enforced by a distributed firewall; in physical ones by switch ACLs and host firewalls.

6. Add zero-trust controls. Identity-aware proxies require user and device authentication before accessing sensitive applications, regardless of network location; see [[Zero-Trust-Network-Architecture]]. Implement 802.1X NAC on wired and wireless access so only authorised devices obtain an address and are placed in the right VLAN; see [[NAC-Implementation]]. Use certificate-based machine authentication and short-lived credentials where possible; see [[Certificate-Based-Authentication]]. The principle: never trust a source IP alone; verify identity and posture per request.

7. Address north-south and east-west traffic explicitly. North-south flows (internet to DMZ, users to internet) cross the edge firewalls and use NAT and IPS. East-west flows (users to apps, apps to DB, VLAN to VLAN) cross distribution-layer firewalls or layer-3 switch ACLs. By forcing east-west traffic through policy points rather than allowing unrestricted switching, the design limits lateral movement — the key defence against ransomware spread; see [[Lateral-Movement]] and the ransomware defence discussion in the System Security endpoint notes.

8. Include monitoring and response. Send firewall, IDS, and NAC logs to the SOC SIEM in 10.9.0.0/24. Deploy network IDS sensors at the internet edge, in the DMZ, and on the DC distribution layer; see [[IDS-IPS-Deployment]] and [[Network-Security-Monitoring]]. Use NetFlow or IPFIX on distribution switches for traffic baselines; see [[NetFlow]] and [[IPFIX]].

9. Validate against the threat model. External compromise of DMZ is contained by rules 3 and 4 and default-deny. Lateral movement from users to databases is blocked because only apps reach DB (rule 7) and microsegmentation narrows peer access. Guest isolation comes from rule 8 plus AP client isolation. Management access is restricted to the SOC (rule 9). WAN interception is mitigated by IPsec (rule 11). Every threat has a documented control.

## Commands

No configuration commands are executed in a design lab. The following is illustrative nftables-style pseudocode showing how the most important policy rules would be expressed if implemented later; it is documentation, not a command to run:

```nft
# Illustrative policy mapping for the enterprise design - NOT executed here
table inet enterprise {
  chain forward {
    type filter hook forward priority 0; policy drop;
    ct state established,related accept
    ip daddr 10.1.70.0/24 tcp dport {80,443} accept
    ip saddr 10.1.50.0/24 ip daddr 10.1.60.0/24 tcp dport 3306 accept
    ip saddr 10.9.0.0/24 tcp dport {22,443} accept
    # remaining traffic denied by policy drop
  }
}
```

Explanation: `policy drop` implements rule 12; the established rule is rule 1; the DMZ publish, app-to-DB, and SOC management rules correspond to rules 2, 7, and 9. Real implementation would add IPsec policies, NAT, IPS integration, and logging per site.

## Scripts

No scripts are required. If you want to validate the IP plan, use a standard-library Python check that all subnets are private and non-overlapping where required:

```python
#!/usr/bin/env python3
"""Validate the enterprise IP plan with the Python standard library."""
import ipaddress

ZONES = {
    "HQ-users": "10.0.10.0/24", "HQ-voice": "10.0.20.0/24",
    "HQ-guest": "10.0.30.0/24", "HQ-mgmt": "10.0.40.0/24",
    "DC-apps": "10.1.50.0/24", "DC-db": "10.1.60.0/24",
    "DC-dmz": "10.1.70.0/24", "BR-users": "172.16.10.0/24",
    "BR-guest": "172.16.30.0/24", "SOC": "10.9.0.0/24",
}
nets = {}
for name, cidr in ZONES.items():
    net = ipaddress.ip_network(cidr)
    assert net.is_private, f"{name} is not private"
    for existing, other in nets.items():
        assert not net.overlaps(other), f"{name} overlaps {existing}"
    nets[name] = net
    print(f"{name:<10} {cidr:<20} private and non-overlapping")
```

Explanation: `ip_network` parses each subnet; `is_private` enforces RFC 1918; `overlaps` detects duplicate address space between zones. Expected output: one confirmation line per zone. This is a documentation sanity check only.

## Expected Output

The completed design document should contain:

| Deliverable | Present? | Content |
|---|---|---|
| Hierarchical topology diagram | yes | Sites, edge, zones, SOC, IPsec WAN |
| IP plan table | yes | All zones with private subnets and gateways |
| Trust matrix | yes | Zone-to-zone allow/deny summary |
| Trust boundary list | yes | Six boundaries described |
| Firewall policy table | yes | 12 ordered rules with rationale |
| Microsegmentation notes | yes | Workload-level east-west policy |
| Zero-trust notes | yes | Identity-aware access, NAC, certificates |
| Monitoring plan | yes | SIEM, IDS sensors, flow data |
| Threat-model mapping | yes | Each threat mapped to controls |
| Verification checklist | yes | See Verification section |

A correct design prevents user-to-database access except through applications, isolates guests, restricts management to the SOC, and encrypts inter-site traffic.

## Packet-Level Explanation

Trace two flows to prove the design is grounded in packet behaviour:

| Flow | Layers | Decision |
|---|---|---|
| Internet client → web server | NAT at edge, TCP to 10.1.70.10:443 | Rule 2 permits; SYN-ACK only from DMZ host |
| Compromised user host → database 10.1.60.10:3306 | L3 IP, L4 TCP across WAN | No user→DB rule; rule 12 drops; microsegmentation also blocks at host level |

A normal application flow is user → app (rule 6) → DB (rule 7), with return traffic permitted by rule 1. An abnormal direct user→DB SYN is dropped at the distribution firewall and logged. Defenders verify by generating these exact flows in a lab and checking allow/deny and logs. Because east-west traffic is forced through policy points, the firewall and IDS see lateral movement attempts that a flat layer-2 network would hide. See [[Stateful-Inspection]], [[Network-Signature-Based-Detection]], and [[Firewall-Logging]].

## Security Analysis

The enterprise design applies defence in depth at multiple layers: site boundaries with IPsec, zone boundaries with firewalls, and workload boundaries with microsegmentation. Zero trust adds identity verification so network location alone never grants access. The result is strong containment: a breach in one zone or workload is hard to expand. Monitoring feeds the SOC for detection and response.

Limitations and trade-offs must be recorded. Complexity grows sharply with zones and rules; without good documentation and automation, policy drift and errors become likely. Microsegmentation and zero trust require mature asset and identity inventories — they fail if you cannot enumerate workloads or users. Multiple policy points increase latency and create troubleshooting challenges. A flat "allow any internal" rule would undermine everything, so ongoing audits (like [[Create-Firewall-Rule-Auditor]] and [[Firewall-Auditing]] disciplines) are essential. IPsec protects WAN confidentiality but does not fix a compromised endpoint. These trade-offs justify phased implementation and continuous validation.

## Verification

Use this checklist to validate the design on paper (and in a lab later):

- [ ] Three sites with distinct private addressing defined.
- [ ] All internal subnets are RFC 1918 and non-overlapping.
- [ ] Six trust boundaries described with default-deny posture.
- [ ] DMZ separated from apps and databases; no DMZ→DB rule.
- [ ] Users reach databases only via applications (rule 7, not direct user→DB).
- [ ] Guest zones isolated from all internal zones and each other.
- [ ] Management/SOC access restricted to 10.9.0.0/24 sources.
- [ ] Voice separated from data.
- [ ] Inter-site WAN traffic encrypted with IPsec and filtered at each end.
- [ ] Microsegmentation policy defined for apps and DB workloads.
- [ ] Zero-trust controls (identity-aware access, NAC, certificates) specified.
- [ ] Monitoring plan includes SIEM, IDS sensors, and flow data.
- [ ] Firewall policy ends with default-deny and logs.
- [ ] Each threat in the model maps to at least one control.
- [ ] Mermaid diagrams render; IP plan validated with the Python check.

## Troubleshooting

Common design-review findings:

| Problem | Why it matters | Fix |
|---|---|---|
| Users can reach databases directly | Defeats application-layer controls | Remove direct rule; force app-to-DB only |
| Flat layer-2 across sites | No east-west enforcement | Route via distribution firewalls / IPsec |
| Guest on same VLAN as staff | Guests scan internal hosts | Separate VLAN, client isolation, deny rules |
| Management reachable from user VLAN | Privilege escalation path | Restrict to SOC source, deny elsewhere |
| No microsegmentation in DC | Workload compromise spreads | Add host/hypervisor firewall policy |
| No monitoring of east-west traffic | Lateral movement goes unseen | Add IDS sensors and flow collection |

## Cleanup

No live configuration was changed, so there is no rollback. Archive the design document and Mermaid sources, keep the IP validation script if useful, and remove temporary scratch files. If you prototype the design in an isolated lab later, follow the cleanup procedures in the firewall and wireless labs to remove test rules, restore device state, and power down VMs.

## Questions

1. Why must users reach databases only through applications rather than directly?
2. How does microsegmentation complement VLAN-based segmentation?
3. What does zero trust add that firewall VLANs alone do not provide?
4. Why is inter-site WAN traffic encrypted even though the sites belong to the same company?
5. Name three trade-offs of a highly segmented enterprise design and how you would manage each.

## References

- [NIST SP 800-207: Zero Trust Architecture](https://doi.org/10.6028/NIST.SP.800-207) — NIST, 2020. Accessed 2026-11-23.
- [NIST SP 800-41 Rev. 1: Guidelines on Firewalls and Firewall Policy](https://doi.org/10.6028/NIST.SP.800-41r1) — NIST, 2009. Accessed 2026-11-23.
- [NIST Cybersecurity Framework 2.0](https://www.nist.gov/cyberframework) — NIST, 2024. Accessed 2026-11-23.
- [IEEE 802.1Q-2022 — Bridges and Bridged Networks (VLANs)](https://standards.ieee.org/ieee/802.1Q/7251/) — IEEE, 2022. Accessed 2026-11-23.
- [RFC 1918: Address Allocation for Private Internets](https://www.rfc-editor.org/rfc/rfc1918) — IETF, 1996. Accessed 2026-11-23.
- [RFC 4301: Security Architecture for the Internet Protocol (IPsec)](https://www.rfc-editor.org/rfc/rfc4301) — IETF, 2005. Accessed 2026-11-23.
- [Cisco: Secure Network Architecture and segmentation guidance](https://www.cisco.com/c/en/us/products/security/index.html) — Cisco, current. Accessed 2026-11-23.
