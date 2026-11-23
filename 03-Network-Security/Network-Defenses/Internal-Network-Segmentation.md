---
title: Internal Network Segmentation
aliases:
  - Network Segmentation Implementation
  - East-West Segmentation
tags:
  - network-security
  - segmentation
  - vlan
  - lateral-movement
type: defense-technique
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# Internal Network Segmentation

> [!info]+ Key idea
>
> Internal network segmentation divides a network into smaller isolated parts so that a compromise in one part cannot spread freely. It is the main defence against lateral movement (the technique attackers use to move from one compromised host to others).

## Why segment the inside

Perimeter firewalls protect the edge, but most serious breaches involve movement inside the network. An attacker who compromises one laptop can, on a flat network, scan every other host, reach file shares, and find domain controllers. Segmentation breaks that freedom by forcing traffic between groups to pass through a control point.

The concept is introduced in `Network-Segmentation.md` and `Internal-Network-Security.md` in Security-Fundamentals. This note covers implementation with VLANs, subnets, ACLs, and firewalls, and explains how to verify that segmentation actually stops east-west traffic (traffic moving laterally inside the network, as opposed to north-south traffic entering or leaving it).

## Building blocks

Segmentation uses several technologies together.

- VLANs separate broadcast domains at Layer 2; see [[VLAN-Fundamentals]].
- Subnets give each segment a distinct Layer 3 range; see [[Subnet-Masks]] and [[Subnetting-Fundamentals]].
- ACLs on routers or layer 3 switches filter traffic between subnets.
- Firewalls add stateful inspection and logging at important boundaries.
- Private VLANs or port isolation can separate hosts inside the same subnet.
- VRFs (virtual routing and forwarding tables) keep entire routing tables separate on one device.

The progression matters. Simply creating VLANs does not segment anything if a layer 3 switch routes freely between them. Policy must be applied at the point where the segments meet.

## A segmented internal network

```mermaid
flowchart TB
    CORE["Layer 3 core switch<br/>SVIs + ACLs"]
    USERS["VLAN 20 Users<br/>10.0.0.0/24"]
    VOICE["VLAN 21 Voice<br/>10.0.21.0/24"]
    SERVERS["VLAN 30 Servers<br/>10.0.30.0/24"]
    MGMT["VLAN 10 Management<br/>192.168.56.0/24"]
    GUEST["VLAN 50 Guest<br/>172.16.50.0/24"]

    CORE --- USERS
    CORE --- VOICE
    CORE --- SERVERS
    CORE --- MGMT
    CORE --- GUEST
    USERS -.->|"denied: SMB to servers"| SERVERS
    USERS -.->|"denied: management"| MGMT
    GUEST -.->|"isolated"| USERS
```

Each VLAN connects to the core through an SVI (a switched virtual interface, the logical default gateway for the VLAN). The ACLs on those SVIs are the segmentation policy. The dotted lines mark flows that must be denied. Note that guest is isolated from users, not just from servers, because guest devices are untrusted.

## Step-by-step implementation on Cisco IOS

The following creates two user-facing VLANs and a server VLAN, then applies an ACL that blocks user access to server management ports.

```cisco
! Purpose: create VLANs and SVIs for internal segmentation (Cisco IOS 15.x, lab only)
vlan 20
 name USERS
vlan 30
 name SERVERS
!
interface Vlan20
 ip address 10.0.0.1 255.255.255.0
!
interface Vlan30
 ip address 10.0.30.1 255.255.255.0
!
ip access-list extended USERS-TO-SERVERS
 deny tcp 10.0.0.0 0.0.0.255 10.0.30.0 0.0.0.255 eq 22
 deny tcp 10.0.0.0 0.0.0.255 10.0.30.0 0.0.0.255 eq 3389
 permit ip 10.0.0.0 0.0.0.255 any
!
interface Vlan20
 ip access-group USERS-TO-SERVERS in
```

Explanation: the VLANs and SVIs provide routing between segments. The ACL is applied inbound on the user SVI, so it is evaluated as user traffic enters the routing process. It denies SSH and RDP to the server subnet, then permits everything else. Because Cisco ACLs have an implicit deny at the end, the final permit is essential. Without it, all user traffic would be blocked.

Verify with:

```cisco
show ip interface brief
show access-lists USERS-TO-SERVERS
show running-config interface Vlan20
```

The `show access-lists` output includes match counters; after a test SSH attempt from a user host, the deny line counter should increase.

> [!warning]+ Access-affecting rule set
>
> Applying an ACL to a user SVI can disconnect many users at once. In a lab, keep console access and use `reload in 5` in configuration mode before committing on real equipment, cancelling with `reload cancel` once verified. Rollback is `no ip access-group USERS-TO-SERVERS in` under the interface. Test with one host before applying broadly.

## Implementation with nftables on a Linux router

A Linux host with two interfaces can route between two subnets and filter between them using the forward chain.

```bash
# Purpose: segment two internal subnets on a lab Linux router (Ubuntu 24.04, nftables 1.0.x)
sudo nft add table inet filter
sudo nft add chain inet filter forward '{ type filter hook forward priority 0; policy drop; }'
sudo nft add rule inet filter forward ct state established,related accept
sudo nft add rule inet filter forward ip saddr 10.0.0.0/24 ip daddr 10.0.30.0/24 tcp dport 443 ct state new accept
sudo nft add rule inet filter forward ip saddr 192.168.56.0/24 ct state new accept
```

This allows users to reach servers on HTTPS, allows management to go anywhere, and drops everything else including user-to-server SSH. Verify with `sudo nft list ruleset` and a test `ssh` from a user host that should time out. Rollback: `sudo nft delete table inet filter`.

## Implementation with pfSense

Create a separate interface for each subnet, or use VLANs on a trunk. Firewall rules are written on the interface where traffic enters. To prevent users from reaching server management, add a rule on the LAN (users) interface: source `10.0.0.0/24`, destination `10.0.30.0/24`, port `22`, action Block, placed above the general allow rule. pfSense is stateful, so replies to permitted connections are automatic. Confirm with the firewall log that blocked attempts appear.

## Private VLANs and host isolation

Sometimes hosts in the same subnet must not talk to each other, for example in a hosting environment or a guest Wi-Fi network. A private VLAN (PVLAN) uses special switch ports: promiscuous ports can talk to all others, isolated ports can only talk to promiscuous ones. This stops host-to-host scanning at Layer 2 without consuming a subnet per host. On many switches the simpler alternative is port isolation or a wireless client-isolation setting, which achieves the same practical result.

## Attack surface and what segmentation stops

Consider a phishing compromise of a user laptop at `10.0.0.50`.

- Without segmentation, the attacker scans `10.0.0.0/24` and `10.0.30.0/24`, finds open SMB and RDP, and moves laterally.
- With the ACL above, SSH and RDP to servers are blocked. The attacker sees the web port only and cannot reach domain controller administration.
- With management on its own VLAN, the firewall and switch admin interfaces are not even routable from the user segment.
- With guest isolation, a visitor cannot scan user laptops.

Segmentation does not stop the initial compromise; it limits the blast radius. That is why it pairs with detection, which alerts when a host starts scanning across segments.

## Trade-offs and operational concerns

- Every new flow requires a rule change, so a poorly documented segmentation scheme slows the business. Keep a flow register.
- Applications often use unexpected ports or peer-to-peer communication; discover these before enforcing, using flow monitoring rather than guessing.
- ACLs on core switches have limited logging compared with firewalls; place a firewall at the most important boundaries.
- Asymmetric routing can bypass a segment policy. Verify with traceroute that both directions of a flow cross the intended device.
- Microsegmentation goes further by applying policy per workload; see [[Microsegmentation]] for the evolution of this idea.

## Verification checklist

1. From each segment, run an authorized scan of one host in another segment and confirm only expected ports are reachable.
2. Check ACL or firewall counters for expected denies.
3. Confirm management interfaces are unreachable from user and guest segments.
4. Confirm allowed application flows still work; segmentation that breaks the application will be bypassed by staff.
5. Confirm logs record cross-segment denies for detection engineering.

## References

- [NIST SP 800-41 Rev. 1: Guidelines on Firewalls and Firewall Policy](https://doi.org/10.6028/NIST.SP.800-41r1) — NIST, September 2009. Accessed 2026-11-23.
- [NIST SP 800-207: Zero Trust Architecture](https://doi.org/10.6028/NIST.SP.800-207) — NIST, August 2020. Accessed 2026-11-23.
- [Cisco: VLAN and Inter-VLAN Routing Configuration](https://www.cisco.com/c/en/us/td/docs/switches/lan/catalyst3560/software/release/12-2_55_se/configuration/guide/scg3560/swvlan.html) — Cisco, IOS 12.2/15.x. Accessed 2026-11-23.
- [Cisco: Configuring IP Access Lists](https://www.cisco.com/c/en/us/support/docs/security/ios-firewall/23602-confaccesslists.html) — Cisco, IOS 15.x. Accessed 2026-11-23.
- [pfSense Documentation: Firewall Rule Methodology](https://docs.netgate.com/pfsense/en/latest/firewall/rule-methodology.html) — Netgate, current. Accessed 2026-11-23.
- [nftables Wiki: Quick Start](https://wiki.nftables.org/wiki-nftables/index.php/Quick_start/nftables_examples) — nftables project, current. Accessed 2026-11-23.
