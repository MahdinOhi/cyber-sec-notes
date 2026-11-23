---
title: Security Zone Design
aliases:
  - Network Zone Design
  - Trust Zone Design
tags:
  - network-security
  - zones
  - design
  - segmentation
type: defense-technique
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# Security Zone Design

> [!info]+ Key idea
>
> A security zone is a group of systems that share a trust level and a common policy. Zone design decides where those groups are, what each is allowed to do, and which device enforces the boundary between them.

## What a zone is, precisely

A zone is not simply a subnet or a VLAN, although it is often implemented as one. A zone is a logical container with three properties: a trust level, a membership rule, and a policy governing traffic in and out. A VLAN is a Layer 2 construct; a subnet is a Layer 3 address range; a zone is a security abstraction implemented using both.

The concept of zones is introduced in `Security-Zones.md` in Security-Fundamentals. This note focuses on designing them: choosing boundaries, naming zones, assigning addresses, and defining the default policy for each boundary.

Zones exist because trust is not uniform. A public web server and a domain controller do not deserve the same treatment. Grouping assets with similar trust lets you write one policy per group instead of one policy per host, which is manageable and auditable.

## Common zone models

Most organizations use a small set of recurring zones.

- External or untrusted zone: the internet. No trust; default deny inbound.
- DMZ: systems that must be reachable from the internet. Limited trust; tightly controlled.
- Internal zone: employee endpoints and internal applications. Moderate trust.
- Server zone: backend systems and databases. Higher trust; restricted access.
- Management zone: administration interfaces, monitoring, backup. Highest sensitivity.
- Guest and IoT zones: untrusted devices that need limited network access.

The exact names vary, but the pattern is consistent: trust increases as you move inward, and every boundary gets its own policy. A mistake to avoid is creating so many zones that policy management collapses. Five to eight zones is typical for a small organization.

## Designing boundaries

A boundary exists wherever trust changes. When designing, draw the network first without controls, then mark every place where traffic crosses from one trust level to another. Each mark becomes a policy enforcement point.

```mermaid
flowchart TD
    EXT["Untrusted zone<br/>internet"]
    DMZ["DMZ zone<br/>public services"]
    INT["Internal zone<br/>users"]
    APP["Application zone<br/>backend services"]
    DATA["Data zone<br/>databases"]
    MGMT["Management zone<br/>admin and monitoring"]

    EXT -->|"443 only, stateful"| DMZ
    INT -->|"443, 22 via jump host"| APP
    DMZ -->|"specific DB port only"| DATA
    APP --> DATA
    MGMT -.->|"admin access to all zones"| DMZ
    MGMT -.-> INT
    MGMT -.-> APP
    MGMT -.-> DATA
    EXT -.-x|"all other traffic denied"| INT
```

The diagram shows a tiered model. Note three design decisions. First, the internet never reaches the data zone directly; it must pass through DMZ and application zones. Second, management access is drawn as a separate path covering all zones, reflecting the need to administer devices everywhere; this path must itself be heavily restricted. Third, the crossed line from internet to internal represents a default deny, the most important rule in the whole design.

## Writing the policy for a boundary

For each boundary, write the policy as a short statement before translating it into device commands. A good format is: source zone, destination zone, service, action, and logging.

| Source zone | Destination zone | Service | Action | Log |
|---|---|---|---|---|
| Untrusted | DMZ | TCP 443 | Allow | Yes |
| Untrusted | DMZ | TCP 80 | Allow (redirect to 443) | Yes |
| Untrusted | Internal | Any | Deny | Yes |
| Internal | DMZ | TCP 443 | Allow | No |
| Internal | Data | TCP 1433 | Deny | Yes |
| Management | Any | TCP 22, 3389 | Allow from mgmt subnet only | Yes |
| Any | Any | Any | Deny | Yes |

The final row is the implicit or explicit default deny that makes the policy a closed system. Without it, anything not listed above is accidentally allowed. This is the policy concept implemented in [[Default-Deny-Policies]].

> [!important]+ Allow what you need, deny everything else
>
> Zone policies should be written as allowlists. A denylist that tries to name every bad thing will always miss something. The default-deny posture is the single most valuable design decision in zone design.

## Implementing zones

### On a firewall using nftables

Named sets make zone policies readable and easy to change:

```bash
# Purpose: define zone address sets and a DMZ policy (Ubuntu 24.04, nftables 1.0.x)
sudo nft add table inet filter
sudo nft add set inet filter dmz_hosts '{ type ipv4_addr; elements = { 172.16.40.10, 172.16.40.11 }; }'
sudo nft add chain inet filter forward '{ type filter hook forward priority 0; policy drop; }'
sudo nft add rule inet filter forward ct state established,related accept
sudo nft add rule inet filter forward ip daddr @dmz_hosts tcp dport 443 ct state new accept
```

The set `dmz_hosts` groups the public servers. Adding a server later means updating the set, not editing several rules. Verify with `sudo nft list set inet filter dmz_hosts` and generate test traffic to each address.

> [!warning]+ Access-affecting rule set
>
> A default-drop forward chain can break management connectivity. Keep console access, snapshot the VM, and roll back with `sudo nft delete table inet filter` if access is lost.

### On pfSense

In pfSense, zones map naturally to interfaces and their subnets. You create an interface for each zone, then write rules on the interface tab that governs traffic entering that interface. A rule on the WAN interface with source any and destination `DMZ subnet` port 443 allow implements the first row of the table. Because pfSense evaluates rules top-down, place specific rules above general ones and confirm the auto-added default deny is last. See the pfSense documentation on rule methodology for the exact workflow.

### On Cisco IOS with VLANs and ACLs

Each internal zone becomes a VLAN and a subnet, with an SVI (switched virtual interface, a logical Layer 3 interface on a switch) that holds the default gateway. An extended ACL applied to the SVI controls traffic entering the zone:

```cisco
! Purpose: protect the server zone from the user zone (Cisco IOS 15.x, lab only)
ip access-list extended DATA-IN
 deny tcp 10.0.0.0 0.0.0.255 any eq 1433
 permit ip any any
!
interface Vlan30
 ip address 10.0.30.1 255.255.255.0
 ip access-group DATA-IN in
```

Rollback: enter `no ip access-group DATA-IN in` on the interface. Keep console access and verify with `show access-lists DATA-IN` to see match counters.

## Zone naming and documentation

Name zones consistently and record their purpose. Good names describe role, not technology: "DMZ" rather than "VLAN40", "Management" rather than "192.168.56-net". Documentation should state for each zone: purpose, subnet, VLAN, trust level, allowed inbound and outbound flows, and the device enforcing the boundary. This record is what makes future changes safe.

## Attack surface and threat analysis

Zone design directly reduces attack surface. Without zones, every host can reach every other host, so a single phishing compromise exposes the whole network. With zones:

- a compromised DMZ web server cannot scan the internal network because the boundary denies it;
- a compromised user laptop cannot reach database ports because the data zone rejects that flow;
- a guest device cannot reach corporate resources because the guest zone is isolated;
- an attacker with stolen credentials still needs the management zone path, which is separately authenticated and logged.

Detection benefits too. Traffic crossing a zone boundary is a natural monitoring point. An alert on "internal zone to data zone on port 1433" is meaningful because that flow should never happen. This is the basis of east-west monitoring in the detection sections.

## Limitations and trade-offs

- Too few zones gives weak containment; too many makes policy unmaintainable and introduces routing complexity.
- Zones separated only by ACLs on a single switch still share a failure domain; a compromised switch can bypass them. Use a firewall for high-value boundaries.
- Translation between zones with [[NAT]] can hide source identity in logs; plan logging before enabling translation.
- Dynamic workloads such as containers move between hosts, making static zone membership hard; this is the problem microsegmentation addresses in [[Microsegmentation]].

## Verification checklist

1. List every zone and its subnet; confirm no overlapping address ranges.
2. Confirm each boundary has an explicit policy and a default deny.
3. From a host in each zone, test one allowed and one denied flow.
4. Check firewall or ACL counters to confirm the expected rule matched.
5. Review logs to confirm denied flows are recorded.

## References

- [NIST SP 800-41 Rev. 1: Guidelines on Firewalls and Firewall Policy](https://doi.org/10.6028/NIST.SP.800-41r1) — NIST, September 2009. Accessed 2026-11-23.
- [NIST SP 800-207: Zero Trust Architecture](https://doi.org/10.6028/NIST.SP.800-207) — NIST, August 2020. Accessed 2026-11-23.
- [RFC 1918: Address Allocation for Private Internets](https://www.rfc-editor.org/rfc/rfc1918) — IETF, February 1996. Accessed 2026-11-23.
- [Cisco: Access Control Lists Configuration Guide](https://www.cisco.com/c/en/us/td/docs/ios-xml/ios/sec_data_acl/configuration/15-mt/sec-data-acl-15-mt-book.html) — Cisco, IOS 15.x. Accessed 2026-11-23.
- [pfSense Documentation: Firewall Rule Methodology](https://docs.netgate.com/pfsense/en/latest/firewall/rule-methodology.html) — Netgate, current. Accessed 2026-11-23.
- [nftables Wiki: Sets](https://wiki.nftables.org/wiki-nftables/index.php/Sets) — nftables project, current. Accessed 2026-11-23.
