---
title: Network Based Firewalls
aliases:
  - Network Firewall Deployment
  - Perimeter and Internal Firewalls
tags:
  - network-security
  - firewalls
  - cisco
  - pfsense
type: defense-technique
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# Network Based Firewalls

> [!info]+ Key idea
>
> A network-based firewall protects many hosts at once by filtering traffic that crosses a network boundary. Placement, throughput, and state management matter more here than on a single host.

## Role and placement

A network firewall is positioned where traffic between zones must pass. Typical placements are:

- at the internet edge, protecting the whole organization;
- between the DMZ and internal network;
- between internal zones, as part of segmentation;
- in front of a data centre or server VLAN;
- at a branch office uplink.

Placement determines effectiveness. A firewall at the edge cannot filter traffic between two machines in the same internal VLAN; that needs a firewall or ACL inside, or host firewalls. This is why [[Internal-Network-Segmentation]] and [[Host-Based-Firewalls]] complement rather than replace network firewalls.

## Device forms

Network firewalls come in several forms:

- dedicated appliances from vendors such as Cisco, Fortinet, Palo Alto Networks, and Netgate (pfSense);
- routers with access control lists, which provide stateless or basic stateful filtering;
- Linux servers configured as firewalls with nftables or iptables;
- virtual firewalls running in hypervisors or cloud environments.

All perform the same essential job: compare traffic crossing an interface with a policy and allow or deny it. The differences lie in features, performance, and management.

## Traffic processing and throughput

A network firewall must process every packet crossing the boundary. Key performance measures are:

- throughput under many simultaneous connections;
- new connections per second, which stresses rule evaluation and state creation;
- latency added by inspection, especially deep inspection;
- maximum state table size;
- session setup rate with TLS inspection enabled.

Failure to size a device correctly leads to dropped connections during traffic spikes. Enterprise designs account for this with redundant pairs and capacity planning.

```mermaid
flowchart LR
    WAN["Internet / WAN"]
    FW1["Primary firewall"]
    FW2["Standby firewall"]
    CORE["Core switch"]
    DMZ["DMZ"]
    WAN --- FW1
    WAN --- FW2
    FW1 --- CORE
    FW2 --- CORE
    FW1 --- DMZ
    FW2 --- DMZ
    FW1 -.->|"state and config sync"| FW2
```

The diagram shows a redundant pair. Both firewalls connect to the same outside and inside networks, and a synchronization link keeps state and configuration aligned. If the primary fails, the standby can take over without dropping existing sessions. The design must also ensure that both directions of traffic cross the same device at any time, or stateful filtering will fail.

## Implementation 1: Cisco IOS router ACL

Routers are often the first network firewall in small environments. An extended ACL on the WAN interface implements a basic inbound policy.

```cisco
! Purpose: inbound internet policy on a lab router (Cisco IOS 15.x)
ip access-list extended WAN-IN
 permit tcp any host 203.0.113.10 eq 443
 deny ip any any log
!
interface GigabitEthernet0/0
 description LAB-WAN
 ip address 203.0.113.1 255.255.255.252
 ip access-group WAN-IN in
```

Explanation: the ACL permits HTTPS to one public server address and denies everything else. The `log` keyword records denied packets. Cisco ACLs are stateless, so outbound replies are handled by a separate outbound rule or by the fact that no filter is applied outbound. Verify with `show access-lists WAN-IN` and match counters.

> [!warning]+ Access-affecting rule set
>
> Applying an ACL to the WAN interface carrying your management session can disconnect you. Keep console access, test one interface at a time, and roll back with `no ip access-group WAN-IN in`. Use `reload in 5` before committing on real hardware; cancel with `reload cancel` after verification.

## Implementation 2: pfSense

pfSense is a stateful firewall appliance that runs on hardware or a VM. Its model is interface-based:

1. Assign interfaces (WAN, LAN, optional DMZ) and their subnets.
2. Create rules on the interface where traffic enters.
3. Rules evaluate top-down; the first match wins, with an implicit deny.
4. Stateful replies are automatic; no explicit return rules are needed.

A lab WAN rule set might contain:

- allow TCP 443 to the DMZ web address;
- allow established VPN traffic to the gateway;
- block private and reserved source addresses (anti-spoofing);
- default deny, logged.

Verification uses the firewall log and Diagnostics > State Table. Rollback is to disable a rule or restore a saved configuration. Because pfSense is stateful, a common mistake is adding unnecessary return rules that accidentally widen access.

## Implementation 3: Linux as a network firewall

A Linux host with two or more interfaces can be a capable stateful network firewall using nftables.

```bash
# Purpose: basic two-interface network firewall (Ubuntu 24.04, nftables 1.0.x)
sudo nft add table inet netfw
sudo nft add chain inet netfw forward '{ type filter hook forward priority 0; policy drop; }'
sudo nft add rule inet netfw forward ct state established,related accept
sudo nft add rule inet netfw forward ct state invalid drop
sudo nft add rule inet netfw forward iifname "eth1" oifname "eth0" accept
sudo nft add rule inet netfw forward iifname "eth0" oifname "eth1" tcp dport 443 ct state new accept
sudo nft list ruleset
```

Assume `eth0` faces the internet and `eth1` the internal network. The rules allow all internal-to-internet traffic, permit inbound HTTPS to internal servers, and drop everything else. Verify with `conntrack -L` and test traffic from lab hosts.

> [!warning]+ Access-affecting rule set
>
> A default-drop forward policy can break all connectivity through the firewall, including management paths that cross it. Keep console access, snapshot the VM, and roll back with `sudo nft delete table inet netfw`. Ensure a management path exists that does not depend on the rules you are changing.

## Design considerations

### Asymmetric routing

A stateful network firewall must see both directions of a connection. If a reply takes a different path, the device has no matching state entry and drops the packet. Designs avoid this by making the firewall the default gateway for protected segments or by using routing policies that force symmetry.

### Failover

Redundant firewalls need state synchronization. Without it, failover drops existing sessions. Test failover in the lab by shutting down the primary and confirming that a long-lived connection either survives (with sync) or reconnects cleanly (without).

### Management access

Management interfaces should be on a dedicated network reachable only from trusted hosts. Never expose firewall administration to the internet. Use authenticated, encrypted management protocols and log all administrative sessions.

## Attack surface and mitigations

- The firewall is a high-value target; keep its software updated and its management plane isolated.
- Rule mistakes are a leading cause of exposure; use review and [[Firewall-Auditing]].
- State exhaustion attacks target the connection table; use limits and upstream filtering.
- Spoofed traffic can exploit permissive rules; apply ingress anti-spoofing filters.
- Encrypted malicious traffic may pass unless inspection is enabled; see [[Next-Generation-Firewalls]].

## Verification checklist

1. Confirm traffic between intended zones is allowed.
2. Confirm all other traffic is denied and logged.
3. Confirm state entries are created for allowed connections.
4. Test failover and confirm expected behaviour.
5. Confirm management access is restricted and logged.
6. Check throughput under a controlled lab load to understand capacity.

## References

- [NIST SP 800-41 Rev. 1: Guidelines on Firewalls and Firewall Policy](https://doi.org/10.6028/NIST.SP.800-41r1) — NIST, September 2009. Accessed 2026-11-23.
- [Cisco: Configuring IP Access Lists](https://www.cisco.com/c/en/us/support/docs/security/ios-firewall/23602-confaccesslists.html) — Cisco, IOS 15.x. Accessed 2026-11-23.
- [pfSense Documentation: Firewall Rule Methodology](https://docs.netgate.com/pfsense/en/latest/firewall/rule-methodology.html) — Netgate, current. Accessed 2026-11-23.
- [nftables Wiki: Quick Start](https://wiki.nftables.org/wiki-nftables/index.php/Quick_start/nftables_examples) — nftables project, current. Accessed 2026-11-23.
- [RFC 2827: Network Ingress Filtering](https://www.rfc-editor.org/rfc/rfc2827) — IETF, May 2000. Accessed 2026-11-23.
- [NIST SP 800-94: Guide to Intrusion Detection and Prevention Systems](https://doi.org/10.6028/NIST.SP.800-94) — NIST, February 2007. Accessed 2026-11-23.
