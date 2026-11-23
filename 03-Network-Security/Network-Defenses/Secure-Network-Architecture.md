---
title: Secure Network Architecture
aliases:
  - Secure Network Design Details
  - Network Architecture Implementation
tags:
  - network-security
  - architecture
  - design
  - implementation
type: defense-technique
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# Secure Network Architecture

> [!info]+ Key idea
>
> Secure network architecture is the detailed blueprint that turns security objectives into devices, links, addresses, zones, and policies. This note is the design companion to `Network-Security-Architecture.md` in Security-Fundamentals: where that note explains the big picture, this one specifies interfaces, subnets, routing, rule ownership, and validation.

## Design versus overview

The overview note `Network-Security-Architecture.md` in Security-Fundamentals introduces the idea that architecture is the structure of a secure network: zones, trust boundaries, and control placement. This note goes down one level. A design must answer questions the overview leaves open:

- Which physical and logical interfaces exist on every device?
- What IP ranges and VLANs belong to each zone?
- Which device owns each policy, and how are conflicts resolved?
- How does traffic route when a link or device fails?
- How do we prove the design meets its requirements?

A design that cannot answer these questions is a sketch, not a blueprint. The distinction matters because many breaches are traced to gaps between an acceptable architecture diagram and an incomplete implementation.

## Step 1: derive requirements from assets and threats

Design begins with a threat model, not with devices. List the assets, the threats, and the trust boundaries, then translate them into requirements.

For a small organization the asset list might include: customer database, web server, domain controller, employee laptops, and management infrastructure. The corresponding requirements could be:

- the customer database must never accept connections from the internet or user VLAN;
- the web server must be reachable on 443 from the internet and on a single management port from the admin VLAN;
- employee laptops must reach the internet but not each other's management ports;
- all administrative access must be authenticated and logged.

Each requirement should map to at least one control and one test. If a requirement has no test, it will not be verified. See [[Network-Security-Objectives]] in Security-Fundamentals for the vocabulary behind these statements.

## Step 2: define zones, VLANs, and addressing

A zone is a set of assets with a common trust level and a common policy. Assign each zone its own IP subnet and, where possible, its own VLAN. Using [[Subnet-Masks]] correctly keeps zones separate at Layer 3, and [[VLAN-Fundamentals]] keeps them separate at Layer 2.

| Zone | VLAN | Subnet | Default policy |
|---|---|---|---|
| Management | 10 | `192.168.56.0/24` | Only admin devices, logged |
| Internal users | 20 | `10.0.0.0/24` | Internet yes, servers restricted |
| Servers | 30 | `10.0.30.0/24` | No internet initiation, narrow inbound |
| DMZ | 40 | `172.16.40.0/24` | Public inbound on 80/443 only |
| Guest Wi-Fi | 50 | `172.16.50.0/24` | Internet only, client isolation |

The numbering is arbitrary but consistent; consistency reduces mistakes. Keeping management on its own subnet means a compromised user laptop cannot route to firewall administration interfaces. Guest traffic is isolated so visitors cannot scan internal hosts.

```mermaid
flowchart TB
    INET["Internet"]
    FW["Edge firewall<br/>3 interfaces"]
    DMZV["VLAN 40 DMZ<br/>172.16.40.0/24"]
    L3["Layer 3 core switch<br/>inter-VLAN routing + ACLs"]
    MGMT["VLAN 10 Management<br/>192.168.56.0/24"]
    USERS["VLAN 20 Users<br/>10.0.0.0/24"]
    SRV["VLAN 30 Servers<br/>10.0.30.0/24"]
    GUEST["VLAN 50 Guest<br/>172.16.50.0/24"]

    INET --> FW
    FW --> DMZV
    FW --> L3
    L3 --- MGMT
    L3 --- USERS
    L3 --- SRV
    L3 --- GUEST
    FW -.->|"guest internet, isolated"| GUEST
```

In this topology the edge firewall has three logical connections: outside, DMZ, and inside to the core switch. The core switch performs inter-VLAN routing, which means it is also a policy enforcement point. Notice that the guest network reaches the internet through the firewall but is not allowed to route to other internal VLANs; that rule lives on the core switch.

## Step 3: assign rule ownership

A common source of failure is two teams believing the other one filters a flow. Resolve this by assigning each policy to exactly one owner.

| Flow | Enforced at | Owner | Verification |
|---|---|---|---|
| Internet to DMZ 80/443 | Edge firewall | Network team | External nmap of DMZ IP |
| Internet to any internal VLAN | Edge firewall | Network team | Attempted connection fails |
| Users to server management | Core switch ACL | Network team | SSH attempt from user VLAN fails |
| Guest to internal VLANs | Core switch ACL | Network team | Ping sweep fails |
| Management to all devices | Firewall + NAC | Security team | Auth log check |

The table also demonstrates why [[Network-Defense-in-Depth]] still matters: the DMZ web server runs its own host firewall even though the edge firewall already filters traffic. Ownership is about primary responsibility, not about removing backups.

## Step 4: implement the control points

### Edge firewall (Linux nftables)

```bash
# Purpose: basic three-zone edge policy on a lab firewall (Ubuntu 24.04, nftables 1.0.x)
sudo nft add table inet filter
sudo nft add chain inet filter forward '{ type filter hook forward priority 0; policy drop; }'
sudo nft add rule inet filter forward ct state established,related accept
sudo nft add rule inet filter forward iifname "eth1" oifname "eth2" tcp dport { 80, 443 } ct state new accept
sudo nft add rule inet filter forward iifname "eth0" oifname "eth3" ct state new accept
```

Here `eth0` is outside, `eth1` is outside-facing traffic arriving at the firewall, `eth2` is the DMZ, and `eth3` is the inside. The first forward rule allows only web traffic into the DMZ; the second allows all inside-to-outside traffic. Everything else is dropped by policy. Interface names must match your lab; verify them with `ip link show` before applying.

> [!warning]+ Access-affecting rule set
>
> A default-drop forward policy can break remote access and management traffic. Keep console access, take a snapshot, and prepare rollback: on nftables use `sudo nft delete table inet filter` to remove the whole test table, or delete individual rules with `sudo nft delete rule inet filter forward handle <handle>` after listing handles with `sudo nft -a list ruleset`.

### Core switch ACL (Cisco IOS)

```cisco
! Purpose: enforce inter-VLAN policy on a lab layer 3 switch (Cisco IOS 15.x)
ip access-list extended USERS-IN
 permit ip 10.0.0.0 0.0.0.255 any
 deny ip any any
!
interface Vlan20
 ip access-group USERS-IN in
```

This example is intentionally simple: users can go anywhere at Layer 3 except where more specific ACLs on the destination interfaces deny them. A production design uses explicit denies for server management, then a broad permit. Remember the implicit deny at the end of every Cisco ACL; include a final permit if you intend to allow other traffic. Rollback: `no ip access-group USERS-IN in` under the interface, with console access available.

## Step 5: routing and failure behavior

A secure design must remain predictable when something fails. Two questions are essential.

First, does traffic still cross the intended policy point? If a backup link lets inside traffic reach the internet without passing the edge firewall, the design has a hole. Use routing to force traffic through the firewall, and test by tracing a packet with `traceroute` from a lab host.

Second, what happens to stateful devices during a failover? A stateful firewall that does not share state with its standby will drop existing connections after failover because the new device has no record of them. Options are stateful synchronization between paired firewalls, or accepting that sessions must reconnect. Document the choice; it affects users and detection.

```mermaid
flowchart LR
    R1["Primary edge firewall"]
    R2["Standby firewall<br/>state sync link"]
    INET["Internet"]
    CORE["Core switch"]
    INET --- R1
    INET --- R2
    R1 --- R2
    R1 --- CORE
    R2 --- CORE
```

The dashed state link in a real diagram would carry connection state between the two firewalls. Without it, failover is disruptive. This is a level 5 concern that separates a lab design from an enterprise design.

## Step 6: validation against the threat model

Validation closes the loop. For each requirement, generate traffic and record the result.

| Requirement | Test tool | Expected | Pass criteria |
|---|---|---|---|
| DMZ reachable on 443 | `nmap -p 443 <dmz-ip>` from external lab VM | open | port shown open |
| Internal host hidden | `nmap -p 22 <internal-ip>` from external VM | filtered/closed | no open port |
| User cannot SSH server | `ssh labuser@<server-ip>` from user VM | refused/timeout | no login |
| Guest isolated | ping from guest to `10.0.0.1` | no reply | isolated |

Record the commands, output, and date in a design validation document. This evidence is what turns a design into an auditable artefact. [[Firewall-Auditing]] explains how to review the rules themselves; this step verifies their effect.

## Enterprise considerations

At larger scale the same blueprint repeats across sites, with these additions:

- Redundant pairs of firewalls and core switches, with stateful failover tested regularly.
- A dedicated management network that is the only path to device administration interfaces.
- Centralized logging and a SIEM that correlates firewall, IDS, and authentication events.
- Configuration templates and version control so a design change is reviewed before deployment.
- Regular design review against a current threat model, because new services create new flows.

NIST SP 800-41 Rev. 1 recommends that a firewall policy be derived from an overall security policy and reviewed periodically; a documented architecture is how that review becomes possible.

## Common design mistakes

- Flat internal networks where one compromise reaches everything.
- Management interfaces reachable from user VLANs.
- Guest or IoT traffic sharing a broadcast domain with corporate hosts.
- Policies that allow "any to any" because it was easier during setup.
- No test plan, so rules are deployed and assumed correct.

Each mistake has a direct remedy in the zone, segmentation, and verification steps above.

## References

- [NIST SP 800-41 Rev. 1: Guidelines on Firewalls and Firewall Policy](https://doi.org/10.6028/NIST.SP.800-41r1) — NIST, September 2009. Accessed 2026-11-23.
- [NIST SP 800-207: Zero Trust Architecture](https://doi.org/10.6028/NIST.SP.800-207) — NIST, August 2020. Accessed 2026-11-23.
- [RFC 1918: Address Allocation for Private Internets](https://www.rfc-editor.org/rfc/rfc1918) — IETF, February 1996. Accessed 2026-11-23.
- [Cisco: VLAN and Inter-VLAN Routing Configuration](https://www.cisco.com/c/en/us/td/docs/switches/lan/catalyst3560/software/release/12-2_55_se/configuration/guide/scg3560/swvlan.html) — Cisco, IOS 12.2/15.x. Accessed 2026-11-23.
- [nftables Wiki: Quick Start](https://wiki.nftables.org/wiki-nftables/index.php/Quick_start/nftables_examples) — nftables project, current. Accessed 2026-11-23.
- [pfSense Documentation: Firewall Rules](https://docs.netgate.com/pfsense/en/latest/firewall/rule-methodology.html) — Netgate, current. Accessed 2026-11-23.
