---
title: Switch Table Attacks
aliases:
  - Switch Table Attacks
  - CAM Table Attacks
  - Forwarding Table Attacks
tags:
  - network-security
  - layer-2
  - switching
  - spoofing
type: attack-technique
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# Switch Table Attacks

> [!info]+ Key idea
>
> Switch table attacks target the forwarding information a switch uses to deliver frames: the CAM (Content Addressable Memory) table. By overflowing it with fake MAC addresses or poisoning it with false port mappings, an attacker can make the switch flood traffic, misdirect it, or stop learning correctly.

> [!warning]+ Authorized use only and access-affecting
>
> Use only a lab switch and lab VMs you control. These attacks change real forwarding behaviour and can cause outages. Snapshot the switch configuration, keep exercises short, and restore the table with cleanup commands.

## What the switch table is

A switch forwards Ethernet frames by looking up the destination MAC address in its forwarding table (often called the CAM table or MAC address table). It builds that table dynamically: when a frame arrives on a port, the switch records the frame's source MAC as being reachable through that port. This process is called learning.

Switch table attacks exploit the fact that learning trusts the source MAC in every frame. There are two main families:

- Flooding (overflow): fill the table with so many fake entries that legitimate mappings are displaced, causing unknown-unicast flooding. See [[MAC-Flooding]].
- Poisoning (spoofing): send frames with a forged source MAC so the switch reassigns a legitimate address to the attacker's port, redirecting that host's traffic.

This note gives the umbrella view; [[MAC-Flooding]] covers the overflow mechanics in detail, and [[ARP-Spoofing]] covers the related attack on end-host ARP caches.

## Prerequisites

- Ethernet switching and MAC learning, from [[VLAN-Fundamentals]].
- Ethernet frame fields, from [[MAC-Spoofing]].
- [[MAC-Flooding]] and [[ARP-Spoofing]].
- Basic Cisco IOS switch commands for the lab.

## Network layer and protocol

This is a layer-2 attack. It manipulates a switch's internal data structure rather than a protocol header on the wire, but the trigger is always the Source MAC field of Ethernet frames.

### Ethernet frame fields used

| Field | Size (bytes) | Role in switch learning |
|---|---|---|
| Destination MAC | 6 | Used for forwarding lookup |
| Source MAC | 6 | Used for learning; the field attackers forge |
| EtherType | 2 | Payload type |
| Payload | 46-1500 | Data |
| FCS | 4 | Integrity check |

### Switch learning and forwarding states

| State | Normal behaviour | Attack effect |
|---|---|---|
| Learn | Record source MAC on the arriving port | Fake source MAC creates or moves an entry |
| Forward | Send known unicast to the recorded port | Entry can point to the attacker's port |
| Flood | Send unknown unicast to all ports in the VLAN | Table overflow forces flooding |
| Age | Remove stale entries after a timeout | Flood must be sustained; poison must be refreshed |

## Communication flow

The diagram shows a poisoning variant: the attacker sends a frame with the victim's source MAC, causing the switch to move the victim's mapping to the attacker's port.

```mermaid
sequenceDiagram
    participant Victim as "Lab victim MAC V on port 2"
    participant Attacker as "Lab attacker on port 1"
    participant Switch as "Lab switch CAM table"
    participant Peer as "Lab peer host on port 3"
    Note over Victim,Switch: "Normal learning"
    Victim->>Switch: "Frame with source MAC V"
    Switch->>Switch: "Store V -> port 2"
    Note over Attacker,Switch: "Poisoning the forwarding table"
    Attacker->>Switch: "Frame with source MAC V (forged)"
    Switch->>Switch: "Overwrite V -> port 1"
    Peer->>Switch: "Frame destined to MAC V"
    Switch->>Attacker: "Delivered to attacker's port"
```

In the normal phase the victim's MAC is correctly mapped to port 2. After the forged frame, the switch believes MAC V moved to port 1, so frames addressed to the victim are delivered to the attacker. This is distinct from ARP poisoning: here the switch table is corrupted, not the end host's cache.

## Normal versus abnormal flow

Normal switch operation shows stable MAC-to-port mappings and low unknown-unicast traffic. Abnormal signs:

- A MAC address rapidly moving between ports (MAC flapping).
- Many MACs appearing on a single access port.
- Increased unknown-unicast flooding across ports.
- Switch logs reporting security violations or table-full conditions.

## Attack mechanism

Flooding variant:

1. Generate frames with random source MACs (for example with `macof`).
2. Fill the CAM table until legitimate entries are displaced.
3. Observe unknown-unicast flooding and capture traffic.

Poisoning variant:

1. Learn the victim's MAC address (from observed frames or [[Host-Discovery]]).
2. Send frames with that MAC as the source from the attacker's port.
3. The switch updates its mapping so the victim's traffic is redirected.
4. Relay the traffic onward if silent interception is desired ([[Man-in-the-Middle-Attacks]]).

Both exploit the same trust: the switch believes the source MAC in a frame.

## Security weakness and root cause

Ethernet switching was designed for cooperative devices on a trusted LAN. There is no authentication of the source MAC, the CAM table is finite, and entries can be overwritten by newly observed frames. These design facts, combined with an attacker on the segment, produce both flooding and poisoning.

## Impact

- Confidentiality: traffic can be redirected or flooded to the attacker.
- Availability: flooding and table exhaustion degrade or break forwarding.
- Integrity: redirected frames can be modified before being relayed.
- Operational: MAC flapping alerts, unstable connectivity, and confusing logs.

## Detection methods

- Switch logs for MAC flapping and port-security violations.
- Monitoring the number of MACs learned per port and total CAM utilisation.
- Alerts on high unknown-unicast flooding rates.
- Comparing the switch table against a known inventory of devices and ports.
- Correlation with ARP anomalies from [[ARP-Spoofing]] and with [[MAC-Flooding]]-style traffic bursts.

Lab capture filters:

```bash
# Watch Ethernet headers for many source MACs or MAC flapping
sudo tcpdump -i eth0 -n -e -c 100

# Look for ARP replies too, since table and cache attacks are often combined
sudo tcpdump -i eth0 -n -e 'arp'
```

Wireshark display filter: `eth.src == 00:11:22:33:44:55` to follow a specific MAC, and the Endpoint Statistics view to count distinct addresses.

## Prevention and mitigation

- Port security with a small maximum MAC count per port and sticky or static learning.
- 802.1X port-based authentication to keep unauthorized devices off the segment.
- DHCP snooping and Dynamic ARP Inspection to validate IP-MAC bindings.
- Private VLANs and segmentation to limit the number of hosts in one broadcast domain.
- Storm control and CAM-utilisation alerts on switches.
- Encryption at higher layers so intercepted frames are not readable.
- Keep switch IOS updated and review logs centrally.

## Authorized lab example

Cisco IOS 15.x lab switch with attacker VM on `GigabitEthernet0/1`.

```cisco
! Inspect the current table
show mac address-table dynamic

! Harden the attacker-facing access port
conf t
interface GigabitEthernet0/1
 switchport mode access
 switchport port-security
 switchport port-security maximum 1
 switchport port-security violation restrict
 switchport port-security mac-address sticky
 exit
end

! Verify the configuration and any violations
show port-security interface GigabitEthernet0/1
show mac address-table dynamic

! Cleanup/restore: clear sticky learned MACs and violations
conf t
interface GigabitEthernet0/1
 no switchport port-security mac-address sticky
 no switchport port-security
 exit
end
clear mac address-table dynamic
```

Purpose: `switchport port-security maximum 1` allows only one MAC on the port; `violation restrict` drops offending frames and generates a log/SNMP trap without shutting the port down; `mac-address sticky` learns the first MAC dynamically and pins it. `show mac address-table dynamic` and `show port-security interface` verify behaviour.

Expected output (illustrative, Cisco IOS 15.x): the port security output shows a sticky MAC and a violation counter that increments when the lab attack sends forged source MACs. Errors: "Command rejected" means the port is not in access mode; "Invalid input" means the IOS version uses different syntax. Verification: run a bounded [[MAC-Flooding]] tool and confirm the switch logs violations and the table does not fill.

## Limitations and misconceptions

- Switch table poisoning affects only the local VLAN and only the switch whose table is poisoned.
- Many modern switches detect MAC flapping and rate-limit learning, reducing effectiveness.
- This is different from [[ARP-Spoofing]], which poisons host caches; the two are often combined for full interception.
- Port security with a maximum of one MAC breaks legitimate use cases such as IP phones with a PC behind them; plan exceptions.

## Relationship to the rest of this module

Switch table attacks are the umbrella for [[MAC-Flooding]] and overlap [[MAC-Spoofing]], [[ARP-Spoofing]], and [[VLAN-Hopping]]. Related defense concepts appear in Module 3 NAC and segmentation notes.

## References

- [IEEE 802.3 standard information](https://standards.ieee.org/ieee/802.3/7058/) — IEEE, current. Accessed 2026-11-23.
- [Cisco: Port Security configuration guide](https://www.cisco.com/c/en/us/td/docs/switches/lan/catalyst2960/software/release/15-2_2_e/configuration/guide/b_1522e_2960c_nsg/b_1522e_2960c_nsg_chapter_0110.html) — Cisco, IOS 15.x. Accessed 2026-11-23.
- [Cisco: DHCP Snooping configuration guide](https://www.cisco.com/c/en/us/td/docs/switches/lan/catalyst3560/software/release/15-0_2_se/configuration/guide/scg3560/swdhcp82.html) — Cisco, IOS 15.x. Accessed 2026-11-23.
- [MITRE ATT&CK: Network Boundary Bridging (T1599)](https://attack.mitre.org/techniques/T1599/) — MITRE, current. Accessed 2026-11-23.
- [Wireshark User Guide](https://www.wireshark.org/docs/wsug_html_chunked/) — Wireshark, current. Accessed 2026-11-23.
- [tcpdump man page](https://www.tcpdump.org/manpages/tcpdump.1.html) — tcpdump project, current. Accessed 2026-11-23.
