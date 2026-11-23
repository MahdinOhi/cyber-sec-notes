---
title: VLAN Hopping
aliases:
  - VLAN Hopping
  - VLAN Escape
  - Cross-VLAN Attack
tags:
  - network-security
  - vlan
  - layer-2
  - switching
type: attack-technique
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# VLAN Hopping

> [!info]+ Key idea
>
> VLAN hopping is a layer-2 attack that lets a device on one VLAN reach traffic or hosts on another VLAN, defeating segmentation. The two classic methods are switch spoofing, where an attacker impersonates a trunk port, and double tagging, where an attacker wraps a frame in two VLAN tags so the first switch strips the outer tag and forwards the inner one.

> [!warning]+ Authorized use only
>
> Use only a lab switch and lab VLANs you control, for example VLAN 10 and VLAN 20 on an internal network in GNS3, Packet Tracer, or a spare physical switch. Never attempt to cross VLANs on a production or shared network. Take a configuration backup before changing switch ports.

## What VLAN hopping is

VLANs (Virtual Local Area Networks, IEEE 802.1Q) logically split a physical switch into separate broadcast domains. A port is normally an access port in one VLAN, or a trunk port carrying many VLANs with tags. Segmentation is expected to stop a host in VLAN 10 from talking to VLAN 20 without a router.

VLAN hopping breaks that assumption. Two classic techniques:

- Switch spoofing: the attacker negotiates trunking with the switch (historically via DTP, the Dynamic Trunking Protocol) by pretending to be a switch, gaining access to all VLANs on the trunk.
- Double tagging: the attacker sends a frame with two 802.1Q tags. The first switch removes the outer tag (its own access VLAN) and forwards the frame with the inner tag intact, which the next switch interprets as a different VLAN.

## Prerequisites

- VLAN concepts and trunking, from [[VLAN-Fundamentals]].
- Ethernet frames and MAC addresses, from [[MAC-Spoofing]].
- The OSI data link layer, from [[OSI-Model]].
- Basic Cisco IOS commands, covered in the lab sections of the plan.

## Network layer and protocol

VLAN tagging is defined by IEEE 802.1Q. A tagged Ethernet frame inserts a 4-byte tag between the source MAC and the EtherType field.

### IEEE 802.1Q tag fields

| Field | Size (bits) | Meaning |
|---|---|---|
| TPID (Tag Protocol Identifier) | 16 | Fixed value 0x8100 for 802.1Q |
| PCP (Priority Code Point) | 3 | Class of Service priority |
| DEI (Drop Eligible Indicator) | 1 | Drop eligibility under congestion |
| VID (VLAN ID) | 12 | VLAN number, 1-4094; 0 is the priority tag |

A standard Ethernet frame with a single tag becomes: Destination MAC, Source MAC, TPID, TCI (PCP+DEI+VID), EtherType, Payload, FCS. With double tagging, a second tag is inserted after the first, which is what the attack abuses.

The maximum tagged frame size is 1522 bytes (standard Ethernet maximum 1518 plus 4 for the tag). This detail matters when crafting frames with Scapy.

## Communication flow

The diagram shows the double-tagging path. The attacker is on an access port in VLAN 10; the target host is in VLAN 20 behind a second switch.

```mermaid
sequenceDiagram
    participant Attacker as "Lab attacker in VLAN 10"
    participant SW1 as "Lab switch SW1"
    participant SW2 as "Lab switch SW2"
    participant Target as "Lab target in VLAN 20"
    Note over Attacker,Target: "Double-tagged frame: outer tag VLAN 10, inner tag VLAN 20"
    Attacker->>SW1: "Frame [outer=10][inner=20][payload]"
    SW1->>SW1: "Strip outer tag (matches access VLAN 10)"
    SW1->>SW2: "Forwards frame still carrying inner tag VLAN 20"
    SW2->>Target: "Delivers frame as VLAN 20"
    Target-->>Attacker: "Response attempt (often one-way in practice)"
```

The first switch removes only the outer tag because it believes the frame belongs to the access VLAN. The inner tag survives and is interpreted by the next switch as a VLAN 20 frame. Note that return traffic is usually not delivered the same way, so the attack is often one-way.

## Normal versus abnormal flow

Normal access-port frames are untagged when sent by an end host; the switch adds the VLAN tag internally. Trunk ports carry tagged frames between switches. Abnormal signs:

- Tagged frames arriving on an access port (especially double-tagged frames).
- A host negotiating trunking (DTP frames) where only an access port should exist.
- Unexpected VLAN IDs appearing on trunk links.
- Traffic from a VLAN appearing where no router should allow it.

## Attack mechanism

Switch spoofing steps:

1. Send DTP frames pretending to be a trunk-capable switch.
2. If the port is in dynamic auto/dynamic desirable mode, trunking negotiates.
3. The attacker now sees traffic for multiple VLANs and can send frames tagged for any of them.

Double-tagging steps:

1. Build a frame with an outer tag equal to the attacker's access VLAN and an inner tag equal to the target VLAN.
2. Send it to the access port.
3. The first switch strips the outer tag; the second switch honours the inner tag.
4. This works best when both switches use the same native VLAN and the attacker's VLAN is the native VLAN of the trunk.

## Security weakness and root cause

The weaknesses are configuration and protocol design issues:

- DTP trusts that a device asking to trunk is a switch.
- Access ports historically accepted tagged frames from end hosts.
- Native VLAN handling on trunks can allow untagged frames to cross VLAN boundaries.
- 802.1Q has no cryptographic authentication of tag ownership.

Modern switch defaults and hardening largely eliminate these issues, but legacy devices and misconfigurations still exist.

## Impact

- Bypasses VLAN segmentation, exposing traffic and hosts in other security zones.
- Enables direct attacks on hosts that were supposed to be isolated (see [[ARP-Spoofing]] and [[Packet-Sniffing]]).
- Defeats a common defense-in-depth boundary, increasing blast radius.
- Complicates forensics because traffic appears to originate from a different zone.

## Detection methods

- Monitor for tagged or double-tagged frames entering access ports.
- Alert on DTP negotiation attempts from end-host ports.
- Review trunk links and allowlists; check for unexpected VLANs on trunks.
- Use NetFlow or switch telemetry to spot cross-VLAN traffic that bypasses the router.
- Switch logs: port-security and 802.1X violations, DTP messages.

Lab capture filters:

```bash
# Capture 802.1Q tagged frames on a lab interface that supports it
sudo tcpdump -i eth0 -n -e 'vlan'

# Show traffic with EtherType 0x8100 (802.1Q)
sudo tcpdump -i eth0 -n -e 'ether proto 0x8100'
```

Wireshark display filters: `vlan` for tagged frames and `vlan.id == 20` for a specific VLAN. Double-tagged frames show two `802.1Q Virtual LAN` sections in the packet details. On a normal end-host NIC you usually will not see tags; capture on a trunk or use a SPAN/monitor port in the lab.

## Prevention and mitigation

- Set all user-facing ports to static access mode: `switchport mode access`.
- Disable DTP on access ports: `switchport nonegotiate`.
- Explicitly allow only needed VLANs on trunks: `switchport trunk allowed vlan ...`.
- Use an unused VLAN as the native VLAN, and tag the native VLAN on trunks (`vlan dot1q tag native` on Cisco IOS) where supported.
- Enable port security and 802.1X to control which devices connect.
- Avoid VLAN 1 for user traffic and shut down unused ports.
- Keep switch IOS updated; modern platforms have additional protections.

## Authorized lab example

Cisco IOS 15.x in Packet Tracer or GNS3. Two switches, SW1 and SW2, with a trunk between them. VLAN 10 (attacker) and VLAN 20 (target).

```cisco
! On SW1 and SW2: view current trunk and VLAN state
show interfaces trunk
show vlan brief

! Harden the attacker-facing access port (example: Gi0/1)
conf t
interface GigabitEthernet0/1
 switchport mode access
 switchport access vlan 10
 switchport nonegotiate
 spanning-tree portfast
 exit
end

! Harden the trunk: allow only the VLANs that must cross, and tag native
conf t
interface GigabitEthernet0/2
 switchport mode trunk
 switchport trunk allowed vlan 10,20
 switchport trunk native vlan 999
 exit
end

! Verify
show interfaces GigabitEthernet0/1 switchport
show interfaces trunk
```

Purpose: `switchport mode access` fixes the port as an access port so it cannot become a trunk; `switchport nonegotiate` stops DTP; `switchport trunk allowed vlan` limits which VLANs cross the trunk; using an unused native VLAN (999) reduces native-VLAN hopping risk. `show interfaces trunk` and `show interfaces switchport` verify the settings.

Expected output (illustrative, Cisco IOS 15.x): the trunk table lists VLANs 10 and 20 only, and the access port shows "Administrative Mode: static access" with "Negotiation of Trunking: Off". Errors: "Command rejected: An interface whose trunk encapsulation is Auto can not be configured to trunk mode" means set `switchport trunk encapsulation dot1q` first on older platforms; "Invalid input" means the syntax differs by IOS version.

Verification: attempt a double-tagged frame from the lab attacker host (for example using Scapy with two 802.1Q layers) and confirm the target in VLAN 20 does not receive it after hardening. Before hardening, in a deliberately vulnerable lab configuration, the frame may cross.

## Limitations and misconceptions

- Double tagging is often one-way; do not expect a full conversation.
- Many modern switches strip or drop double-tagged frames and disable DTP by default, so the attacks are largely historical on updated equipment.
- VLAN hopping is distinct from [[MAC-Flooding]], which attacks the switch forwarding table rather than VLAN boundaries.
- VLANs are not a security boundary by themselves; use ACLs and firewalls between zones (see Module 3).

## Relationship to the rest of this module

VLAN hopping relates to [[MAC-Flooding]] and [[Switch-Table-Attacks]] as layer-2 threats, and to [[Network-Segmentation]] concepts in Module 1. VLAN fundamentals are in [[VLAN-Fundamentals]].

## References

- [IEEE 802.1Q standard information](https://standards.ieee.org/ieee/802.1Q/7021/) — IEEE, current. Accessed 2026-11-23.
- [Cisco: VLAN and Trunking configuration guide](https://www.cisco.com/c/en/us/td/docs/switches/lan/catalyst3560/software/release/15-0_2_se/configuration/guide/scg3560/swvlan.html) — Cisco, IOS 15.x. Accessed 2026-11-23.
- [Cisco: VLAN Hopping Attack mitigation](https://www.cisco.com/c/en/us/about/security-center/vlan-hopping-attack.html) — Cisco, current. Accessed 2026-11-23.
- [MITRE ATT&CK: Network Boundary Bridging](https://attack.mitre.org/techniques/T1599/) — MITRE, current. Accessed 2026-11-23.
- [Wireshark Display Filter Reference: VLAN](https://www.wireshark.org/docs/dfref/v/vlan.html) — Wireshark, current. Accessed 2026-11-23.
- [Scapy documentation](https://scapy.readthedocs.io/en/latest/) — Scapy project, current. Accessed 2026-11-23.
