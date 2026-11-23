---
title: MAC Flooding
aliases:
  - MAC Flooding
  - CAM Table Flooding
  - MAC Address Flooding
tags:
  - network-security
  - layer-2
  - switching
  - denial-of-service
type: attack-technique
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# MAC Flooding

> [!info]+ Key idea
>
> MAC flooding overwhelms a switch's forwarding table (CAM table) with thousands of fake source MAC addresses. When the table fills, the switch can no longer remember where hosts are and starts broadcasting unknown frames to every port, letting an attacker sniff traffic that was previously switched only to its rightful recipient.

> [!warning]+ Authorized use only and access-affecting
>
> This attack can disrupt a switch and expose traffic. Run it only against a lab switch you control with lab VMs, and only for a few seconds at a time. Snapshot configuration, limit the flood, and clear the CAM table during cleanup.

## What MAC flooding is

A switch learns which MAC address is on which port by reading the source MAC of frames it receives, storing the mapping in a Content Addressable Memory (CAM) table, also called the switch forwarding table or MAC address table. The table has finite capacity.

MAC flooding sends a rapid stream of frames with random source MAC addresses. The switch dutifully learns each one until the table is full. Once full, it cannot store new mappings, and known hosts' entries may be aged out or displaced. Frames destined to unknown MACs are then flooded out of all ports in the VLAN, a behaviour called unknown-unicast flooding. An attacker connected to one port receives copies of traffic that should not have been visible.

## Prerequisites

- Ethernet frames and MAC addresses, from [[MAC-Spoofing]].
- Switch forwarding and learning behaviour, from [[VLAN-Fundamentals]].
- [[Packet-Sniffing]] to observe flooded traffic.
- [[Switch-Table-Attacks]] for the broader context.

## Network layer and protocol

MAC flooding is a layer-2 attack. The abused field is the Source MAC Address in the Ethernet header, and the affected structure is the switch's CAM table (a hardware/data-structure detail of the switch, not a protocol field).

### Ethernet header fields involved

| Field | Size (bytes) | Normal role | In flooding |
|---|---|---|---|
| Destination MAC | 6 | Identifies the intended recipient | Often a real target or broadcast |
| Source MAC | 6 | Identifies the sender for learning | Randomised per frame |
| EtherType | 2 | Payload type | Normal value such as 0x0800 |
| Payload | 46-1500 | Upper-layer data | Minimal or arbitrary |
| FCS | 4 | Integrity check | Computed by hardware |

Each frame with a new source MAC consumes one CAM table slot. The switch also maintains age timers; entries that are not refreshed eventually expire, which is why the flood must be sustained to keep the table full.

## Communication flow

```mermaid
sequenceDiagram
    participant Attacker as "Lab attacker on port 1"
    participant Switch as "Lab switch (CAM table)"
    participant VictimA as "Lab host A on port 2"
    participant VictimB as "Lab host B on port 3"
    Note over Attacker,Switch: "Flood phase"
    loop "Thousands of frames"
        Attacker->>Switch: "Frame with random source MAC"
        Switch->>Switch: "Learn random MAC on port 1"
    end
    Switch->>Switch: "CAM table full"
    Note over VictimA,VictimB: "Unknown-unicast flooding"
    VictimA->>Switch: "Frame to host B"
    Switch->>Attacker: "Flooded copy (attacker sees it)"
    Switch->>VictimB: "Flooded copy (legitimate recipient)"
```

The loop fills the table. Afterward, a frame from host A to host B is flooded to all ports because the switch no longer knows where B is. The attacker on port 1 receives a copy, defeating the normal privacy of switched networking.

## Normal versus abnormal flow

Normal: a switch learns a modest number of MACs per port and forwards known unicast frames only to the destination port. Abnormal: one port shows an enormous number of source MAC addresses in a short time, the CAM table utilisation spikes, and unknown-unicast traffic floods out of many ports. Network performance may degrade due to the extra copies and control-plane load.

## Attack mechanism

1. Connect to a lab switch port in the target VLAN.
2. Generate frames with rapidly changing random source MAC addresses using a tool such as `macof` (from dsniff) or Scapy.
3. Continue until the CAM table is full and flooding begins.
4. Capture the flooded frames with a sniffer ([[Packet-Sniffing]]).
5. Stop the flood and clear the CAM table in cleanup.

The forged field is only the source MAC; the rest of the frame can be minimal. No IP-level spoofing is needed.

## Security weakness and root cause

Switches must learn addresses dynamically to be plug-and-play, and CAM tables are finite. A device on the segment can claim an unlimited number of identities because Ethernet has no authentication of source MACs (the same issue behind [[MAC-Spoofing]]). The combination of finite state and untrusted input is the root cause.

## Impact

- Confidentiality loss: an attacker receives copies of frames destined to other hosts.
- Availability loss: flooding increases traffic and can overwhelm links or switch resources.
- Network instability: legitimate MAC entries age out, causing temporary outages.
- Detection noise: IDS and monitoring systems see unusual broadcast and unknown-unicast patterns.

## Detection methods

- Monitor the number of MAC addresses learned per switch port; a sudden jump is a strong indicator.
- Alert on high rates of unknown-unicast flooding.
- Port security logs when the allowed MAC count is exceeded.
- NetFlow/telemetry showing one port sending an abnormal number of distinct source MACs.
- Watch for degraded switch CPU or CAM utilisation alerts.

Lab capture filters:

```bash
# Observe frames with many different source MACs on the lab interface
sudo tcpdump -i eth0 -n -e 'not arp' -c 100

# Count distinct source MACs seen in a short capture (lab diagnostic)
sudo tcpdump -i eth0 -n -e -c 200 | awk '{print $2}' | sort -u | wc -l
```

The awk pipeline extracts the source MAC column from tcpdump's `-e` output; column positions can vary by tcpdump version, so verify visually first. Wireshark display filter: `eth.src` combined with the "Endpoint Statistics" view to see the number of distinct addresses.

## Prevention and mitigation

- Enable port security on access ports, limiting the maximum number of MACs (for example one per port) with sticky learning or static entries.
- Use 802.1X so only authenticated devices can connect.
- Enable DHCP snooping and DAI to validate IP-MAC bindings (see [[ARP-Spoofing]]).
- Use private VLANs or segmentation to limit which hosts share a broadcast domain.
- Monitor CAM utilisation and unknown-unicast rates with alerts.
- Keep switch software updated; many platforms have rate-limiting and storm-control features.

## Authorized lab example

Lab switch with attacker VM `192.168.56.20` on an access port, Ubuntu 24.04 with `macof` available.

```bash
# 1) Observe the switch's MAC table before the exercise (Cisco IOS, on the switch)
#    show mac address-table dynamic

# 2) Start a bounded flood from the lab attacker VM
sudo macof -i eth0

# 3) In another terminal, capture traffic now visible on the segment
sudo tcpdump -i eth0 -n -e -c 50

# 4) Stop with Ctrl-C, then clear learned addresses on the lab switch:
#    clear mac address-table dynamic
```

Purpose: `macof -i eth0` generates frames with random source MACs on the chosen interface; it has no built-in count limit in many builds, so stop it quickly with Ctrl-C. tcpdump `-e` shows the Ethernet headers so you can see many different source MACs. On the switch, `show mac address-table dynamic` displays learned mappings and `clear mac address-table dynamic` removes them during cleanup.

Expected output (illustrative): the switch's MAC table grows rapidly with many entries mapped to the attacker's port; tcpdump shows a stream of frames with changing source MACs. Errors: "macof: command not found" means install `dsniff` in the lab; "pcap_open_live: ..." means use the correct interface or root privileges. Verification: compare the MAC table count before and after, and confirm it returns to normal after the clear command.

## Limitations and misconceptions

- Switches with port security or 802.1X stop the flood at the first violation.
- Some switches have large CAM tables and rate limiting, so a short flood may not fill them.
- Flooding is noisy and easy to detect; ARP spoofing ([[ARP-Spoofing]]) is a quieter way to redirect traffic.
- The attacker only sees traffic within the same VLAN; see [[VLAN-Hopping]] for crossing boundaries.

## Relationship to the rest of this module

MAC flooding is a specific form of [[Switch-Table-Attacks]] and relies on the same weak MAC trust as [[MAC-Spoofing]]. It is a layer-2 denial-of-service related to [[Resource-Exhaustion]].

## References

- [IEEE 802.3 standard information](https://standards.ieee.org/ieee/802.3/7058/) — IEEE, current. Accessed 2026-11-23.
- [Cisco: Port Security configuration guide](https://www.cisco.com/c/en/us/td/docs/switches/lan/catalyst2960/software/release/15-2_2_e/configuration/guide/b_1522e_2960c_nsg/b_1522e_2960c_nsg_chapter_0110.html) — Cisco, IOS 15.x. Accessed 2026-11-23.
- [MITRE ATT&CK: Network Boundary Bridging / Adversary-in-the-Middle](https://attack.mitre.org/techniques/T1599/) — MITRE, current. Accessed 2026-11-23.
- [tcpdump man page](https://www.tcpdump.org/manpages/tcpdump.1.html) — tcpdump project, current. Accessed 2026-11-23.
- [Wireshark User Guide: Statistics](https://www.wireshark.org/docs/wsug_html_chunked/ChStat.html) — Wireshark, current. Accessed 2026-11-23.
- [Scapy documentation](https://scapy.readthedocs.io/en/latest/) — Scapy project, current. Accessed 2026-11-23.
