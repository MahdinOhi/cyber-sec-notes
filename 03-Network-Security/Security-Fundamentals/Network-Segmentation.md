---
title: Network Segmentation
aliases:
  - Segmentation and Isolation
  - VLAN and VRF Segmentation
tags:
  - network-security
  - fundamentals
  - segmentation
type: concept
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# Network Segmentation

> [!info]+ Key idea
>
> Segmentation divides a network into smaller failure and trust domains so that traffic must cross a controlled point to move between them. It turns a flat network, where every host can reach every other host, into a set of zones with enforceable policy.

## What segmentation achieves

In a flat network, any device can send frames to any other device on the same link, and routing usually permits all subnets to reach all other subnets. A single compromised host can enumerate and attack every other host. Segmentation introduces obstacles at different layers:

- Layer 2 segmentation limits broadcast domains and who can speak directly to whom.
- Layer 3 segmentation separates IP subnets and forces traffic through a routing or firewall decision.
- Administrative segmentation separates management traffic from data traffic.
- Fine-grained segmentation applies policy per workload or application, often called microsegmentation.

Segmentation is the implementation of the zones designed in [[Security-Zones]]. The design says which groups must be separated; segmentation provides the mechanism. Without it, a zone exists only on paper.

## Layer 2: VLANs and trunks

A VLAN (Virtual Local Area Network) is a logical broadcast domain created inside a physical switch. Ports assigned to the same VLAN can exchange frames as if they shared a switch; ports in different VLANs cannot, unless a router or Layer 3 switch forwards between them. The underlying standard is IEEE 802.1Q, which adds a tag to Ethernet frames so a trunk can carry several VLANs over one link. See [[VLAN-Fundamentals]] for the basic mechanics.

Key security points at Layer 2:

- Access ports belong to one VLAN. An unused port left in the default VLAN is a potential entry point into whatever else uses that VLAN.
- Trunk ports carry multiple VLANs and should carry only the VLANs needed on the far end. An "allow all" trunk extends every VLAN to that switch.
- The native VLAN is untagged on a trunk. A mismatch between ends can allow VLAN hopping; see Module 2's [[VLAN-Hopping]].
- Dynamic trunking protocols should be disabled on access ports so a device cannot negotiate trunk status.
- MAC address table limits and port security reduce the effect of flooding attacks; see [[MAC-Flooding]].

Layer 2 segmentation alone does not stop a compromised host in the same VLAN from reaching its neighbours. It must be paired with Layer 3 controls and host protections.

## Layer 3: subnets, ACLs, and routing

Each VLAN usually maps to an IP subnet. Routing between subnets creates the opportunity for policy: an access control list (ACL) or firewall rule on the gateway interface can permit or deny specific flows. The classic design uses a router-on-a-stick (subinterfaces on one link) or a Layer 3 switch with switched virtual interfaces. See [[Inter-VLAN-Routing]] and [[Routing-Tables]].

A default-deny inter-VLAN policy means that only documented flows are permitted. [[Network-Security-Policies]] explains rule order and change control. Verification is essential: an ACL with the right entries applied to the wrong interface, or in the wrong direction, achieves nothing.

### VRFs

A VRF (Virtual Routing and Forwarding instance) is a separate routing table inside one device. Interfaces assigned to different VRFs forward independently, so the same IP address can exist in two VRFs and routes do not leak between them by default. VRFs are common in service provider networks and increasingly in enterprise data centres for multi-tenant isolation.

On Cisco IOS 15.x, a minimal lab configuration could define a VRF and assign an interface:

```cisco
vrf definition LabGuest
 address-family ipv4
 exit-address-family
!
interface GigabitEthernet0/1
 vrf forwarding LabGuest
 ip address 192.168.56.1 255.255.255.0
 no shut
```

Purpose: create a VRF named `LabGuest`, enter IPv4 address family configuration, then bind `GigabitEthernet0/1` to it and assign an address. Privileges: privileged EXEC mode. Expected result: the interface appears in the VRF routing table rather than the global table. A common error is assigning an IP address before `vrf forwarding`, which removes the address; the order matters. Illustrative configuration only; command syntax varies by platform and release.

> [!warning+] Access-affecting changes
>
> Moving an interface into a VRF changes which routing table it uses and can immediately break connectivity, including management access. In the lab, use a console connection, save the current configuration, and prepare the reverse commands (`no vrf forwarding`, reassign address) before applying. Never do this on a device you cannot reach out-of-band.

On Linux with iproute2, VRF support can be inspected with:

```bash
ip route show
ip route show vrf LabGuest
```

The `vrf` selector on `ip route` shows routes in a named VRF. Some kernels and iproute2 builds require a VRF device to be created first; absence of the second table is not an error if VRF is not configured. The man page documents this syntax. Read-only commands.

## Firewall-based segmentation

A firewall can segment networks without changing VLAN topology: interfaces are placed in different security zones and policy decides what crosses. This is useful when hosts that must be separated are physically on the same switch, or when zones span sites. Stateful inspection adds context: return traffic for an allowed session is permitted automatically, while unsolicited traffic is denied. See Module 3's firewall notes and the policy guidance in [[Network-Security-Policies]].

The trade-off is that all inter-zone traffic must pass through the firewall. That creates a performance bottleneck and a single point of failure, which redundancy and capacity planning must address. Layer 3 switches with ACLs offer higher throughput but less contextual inspection. Many networks use both: ACLs for coarse separation and firewalls for sensitive crossings.

## Microsegmentation preview

Microsegmentation applies policy at the individual workload or application level, often enforced by a hypervisor, host agent, or distributed firewall. Instead of "user VLAN to server VLAN", the policy becomes "this application tier may talk to that database port on those hosts, regardless of network location". It is the fine-grained endpoint of the segmentation spectrum and is developed in Module 3's [[Microsegmentation]] and [[Zero-Trust-Network-Architecture]].

The concept note here stops at the principle: as the unit of policy shrinks from subnet to workload, the number of policy entries grows sharply, so automation and reliable identity become prerequisites. A network without accurate asset inventory cannot microsegment safely; see [[Asset-Inventory]].

## Traffic flow through a segmented network

```mermaid
flowchart TD
    HostA["Host in VLAN 10<br/>192.168.56.20"]
    Access["Access switch<br/>VLAN 10 port, VLAN 20 port"]
    SVI["Layer 3 gateway<br/>SVI 10 and SVI 20"]
    ACL["Inter-VLAN ACL<br/>default deny + explicit permits"]
    HostB["Host in VLAN 20<br/>192.168.56.130"]
    FW["Firewall for sensitive crossing<br/>stateful policy and logging"]
    Server["Server zone<br/>10.0.0.30"]
    Sensor["IDS sensor<br/>copy of inter-zone traffic"]

    HostA --> Access
    Access --> SVI
    SVI --> ACL
    ACL -->|"permitted flow"| SVI
    SVI --> Access
    Access --> HostB
    ACL -->|"sensitive flow"| FW
    FW --> Server
    ACL -.->|"traffic copy"| Sensor
    FW -.->|"flow log"| Sensor
```

The diagram shows two different crossings. A permitted flow between VLAN 10 and VLAN 20 is decided by the ACL on the Layer 3 gateway. A sensitive flow from user zones to a server zone is additionally inspected by a stateful firewall and logged. The sensor receives copies from both paths, which is why visibility must be designed alongside segmentation; see [[Network-Monitoring]].

## Verification procedure

Segmentation is only real if it can be proven. A lab verification sequence:

1. Confirm VLAN membership with `show vlan brief`.
2. Confirm gateways and status with `show ip interface brief`.
3. Confirm routes with `ip route show` on Linux gateways or `show ip route` on IOS.
4. From a host in each source zone, test an allowed flow and a denied flow to each destination zone, using an authorised scan or a simple connection attempt.
5. Check ACL or firewall hit counters to confirm the expected rule matched.
6. Confirm that the sensor saw the permitted flow and did not see traffic on a path it should not cross.

Results should be recorded against the zone matrix in [[Security-Zones]]. Any mismatch is a design or implementation defect, not a nuisance.

> [!warning+] Authorised testing only
>
> Use only your own lab ranges (`192.168.56.0/24`, `10.0.0.0/24`, `172.16.0.0/16`). Do not scan or probe systems outside the lab. Take snapshots before changing ACLs or VRF assignments and keep rollback commands ready.

## Small office and enterprise examples

Small office: a single switch with VLAN 10 (staff), VLAN 20 (guest), and VLAN 99 (management); a router provides inter-VLAN routing with a default-deny ACL. One admin workstation reaches management; guests reach only the internet; staff reach the NAS file service. Verification uses one host per VLAN.

Enterprise: distribution switches carry user and server VLANs, core firewalls enforce the zone matrix, VRFs separate management and payment environments, and site-to-site tunnels extend zones across locations. Microsegmentation agents enforce application-level policy inside the server zone. Verification is automated and continuous rather than a one-time test.

## Design versus implementation

The design states which domains must be separate and why. Implementation chooses VLANs, VRFs, ACLs, firewalls, and trunk configurations to achieve that separation. A design can require payment isolation while the implementation places the payment server in the same VRF as general servers; a design can allow staff to reach an application while the implementation applies the ACL in the wrong direction. The verification procedure above is the bridge between the two.

## References

- "IEEE 802.1Q — Bridges and Bridged Networks" — IEEE Standards Association, current version. https://standards.ieee.org/. Accessed 2026-11-23.
- "ip-route(8) — Linux manual page" — man-pages project, 2026. https://man7.org/linux/man-pages/man8/ip-route.8.html. Accessed 2026-11-23.
- "Guidelines on Firewalls and Firewall Policy" (SP 800-41 Rev. 1) — NIST, 2009. https://doi.org/10.6028/NIST.SP.800-41r1. Accessed 2026-11-23.
- "Zero Trust Architecture" (SP 800-207) — NIST, 2020. https://doi.org/10.6028/NIST.SP.800-207. Accessed 2026-11-23.
- "Network Virtualization and VRF concepts" in Cisco IOS documentation — Cisco Systems, current. https://www.cisco.com/. Accessed 2026-11-23.
