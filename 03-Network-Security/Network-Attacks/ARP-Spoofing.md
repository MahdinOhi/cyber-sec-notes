---
title: ARP Spoofing
aliases:
  - ARP Spoofing
  - ARP Cache Poisoning Attack
  - ARP Impersonation
tags:
  - network-security
  - spoofing
  - arp
  - man-in-the-middle
  - layer-2
type: attack-technique
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# ARP Spoofing

> [!info]+ Key idea
>
> ARP spoofing is the act of sending forged ARP messages on a local network so that other hosts associate a trusted IP address (often the default gateway) with the attacker's MAC address. Because ARP has no authentication, victims happily update their caches and send their traffic to the attacker instead.

> [!warning]+ Authorized use only and access-affecting
>
> ARP spoofing redirects real traffic and can cause outages. Perform it only between isolated VMs you own on a host-only or internal network (for example `192.168.56.0/24`). Never run it on a shared or production network. Take a VM snapshot before starting, keep IP forwarding controlled, and restore ARP caches and interfaces afterwards. Cleanup steps are given below.

## What ARP spoofing is

ARP (Address Resolution Protocol) maps an IPv4 address to a hardware (MAC) address on a local network. When a host wants to send an IP packet to another host on the same segment, it needs the destination MAC. It broadcasts an ARP request ("who has IP X?"), and the owner replies with its MAC ("IP X is at MAC Y"). The result is stored in the ARP cache (a temporary table of IP-to-MAC mappings).

ARP spoofing abuses this process by sending forged ARP replies. An attacker announces that an IP they do not own (for example the gateway's IP) is at their own MAC. Victims update their caches, and future traffic to that IP is delivered to the attacker's network interface at layer 2.

## Prerequisites

- ARP operation and the ARP cache, from [[ARP]].
- Ethernet frames and MAC addresses, from [[MAC-Spoofing]].
- IPv4 addressing and subnets, from [[IP]] and [[Subnetting-Fundamentals]].
- The idea of a default gateway and routing, from the Addressing-and-Routing notes in the fundamentals domain.
- ICMP and basic ping, from [[ICMP]].

## Network layer and protocol

ARP operates at layer 2 (with aspects often described as layer 2.5 because it maps layer-3 addresses to layer-2 addresses). It is defined in RFC 826. ARP is not IP-based and uses EtherType 0x0806; its messages are carried directly in Ethernet frames, not inside IP packets.

### ARP packet structure (RFC 826)

| Field | Size (bits) | Meaning | Value in a spoofed reply |
|---|---|---|---|
| Hardware type (HTYPE) | 16 | Link-layer type; 1 for Ethernet | 1 |
| Protocol type (PTYPE) | 16 | Higher-layer protocol; 0x0800 for IPv4 | 0x0800 |
| Hardware length (HLEN) | 8 | Length of MAC in bytes | 6 |
| Protocol length (PLEN) | 8 | Length of IP in bytes | 4 |
| Operation (OPER) | 16 | 1 = request, 2 = reply | 2 (unsolicited reply is accepted by many stacks) |
| Sender hardware address (SHA) | 48 | Sender's MAC | Attacker's MAC |
| Sender protocol address (SPA) | 32 | Sender's IP | Forged IP (for example gateway IP) |
| Target hardware address (THA) | 48 | Target's MAC | Victim's MAC (or broadcast for gratuitous ARP) |
| Target protocol address (TPA) | 32 | Target's IP | Victim's IP |

A "gratuitous ARP" is an ARP announcement sent without being requested, often with SPA = TPA and a broadcast target. Many operating systems accept unsolicited replies and update their cache, which is what makes spoofing easy. (RFC 826 describes the basic request/reply; the acceptance of gratuitous ARP is an implementation behaviour widely documented in vendor and security references.)

## Communication flow

Normal resolution and spoofing differ in who answers and which mapping is installed.

```mermaid
sequenceDiagram
    participant Victim as "Lab victim 192.168.56.10"
    participant Gateway as "Lab gateway 192.168.56.1"
    participant Attacker as "Lab attacker 192.168.56.20"
    Note over Victim,Gateway: "Normal ARP resolution"
    Victim->>Gateway: "ARP request: who has 192.168.56.1?"
    Gateway-->>Victim: "ARP reply: 192.168.56.1 is at MAC GW"
    Victim->>Victim: "Cache: 192.168.56.1 -> GW"
    Note over Victim,Attacker: "ARP spoofing"
    Attacker->>Victim: "Forged ARP reply: 192.168.56.1 is at MAC ATT (unsolicited)"
    Victim->>Victim: "Cache overwritten: 192.168.56.1 -> ATT"
    Victim->>Attacker: "Frames destined for gateway delivered to attacker"
    Attacker->>Gateway: "Forwarded frames (with IP forwarding on)"
    Gateway-->>Attacker: "Replies"
    Attacker-->>Victim: "Replies relayed back"
```

In the normal exchange the gateway answers and the victim caches the correct MAC. In the spoofed exchange the attacker sends an unsolicited reply claiming the gateway's IP; the victim overwrites its cache. If the attacker enables IP forwarding, traffic can be relayed so the connection survives, making the interception invisible to the victim. This is the foundation of [[Man-in-the-Middle-Attacks]].

## Normal versus abnormal behaviour

Normal ARP patterns:

- Requests are broadcasts; replies are unicast to the requester.
- A reply follows a request.
- Mappings are stable for the cache lifetime.

Abnormal patterns:

- Unsolicited ARP replies, especially repeated ones.
- A single MAC claiming many different IPs.
- An IP mapping that flips between two MACs rapidly (a sign of competing spoofers or a defensive static entry).
- ARP replies whose sender IP does not match the interface that owns it.

## Attack mechanism

The attacker's typical sequence:

1. Discover live hosts and the gateway IP ([[Host-Discovery]], [[Network-Mapping]]).
2. Send forged ARP replies to the victim claiming the gateway is at the attacker's MAC.
3. Send forged ARP replies to the gateway claiming the victim is at the attacker's MAC (to intercept both directions).
4. Repeat periodically to refresh poisoned entries before they expire (ARP cache entries time out).
5. Enable IP forwarding and, optionally, intercept or modify traffic ([[Packet-Sniffing]], [[Session-Hijacking]]).

Because ARP is stateless, there is no handshake to verify the claim. The attacker does not need to be the legitimate owner of either address.

## Security weakness and root cause

The root cause is that RFC 826 ARP has no authentication: any host can claim any IP-to-MAC mapping, and most stacks accept unsolicited replies. ARP caches are updated by inbound replies, and entries expire, requiring only periodic re-poisoning. This design assumed a trusted local network, an assumption that fails whenever an untrusted device shares the segment.

## Impact

- Confidentiality: an attacker can read traffic intended for the gateway, including cleartext protocols (see [[Password-Sniffing]] in the credential section).
- Integrity: an attacker can modify traffic, inject content, or redirect DNS answers (see [[DNS-Spoofing]]).
- Availability: if forwarding is not enabled or poisoned entries are not maintained, victims lose connectivity.
- Network performance: misdirected frames and ARP storms can degrade the segment.
- Forensics: switch tables and ARP logs attribute traffic to the wrong MAC.

## Detection methods

- ARP monitoring tools (for example arpwatch) that report IP-to-MAC changes.
- IDS rules for unsolicited ARP replies and duplicate IPs claiming one MAC.
- Switch logs showing one MAC on multiple ports, or flapping port mappings.
- Unexpected ARP cache entries on critical hosts (compare with known-good static entries).
- Sudden changes in gateway MAC observed by endpoints.

Lab capture filters:

```bash
# Capture all ARP traffic on the lab interface
sudo tcpdump -i eth0 -n arp

# Show only ARP replies (operation 2)
sudo tcpdump -i eth0 -n 'arp and arp[6:2] == 2'
```

`arp[6:2]` reads the two-byte operation field. Wireshark display filters: `arp` for all ARP, `arp.opcode == 2` for replies, and `arp.src.proto_ipv4 == 192.168.56.1` to watch claims about the gateway IP.

## Prevention and mitigation

- Dynamic ARP Inspection (DAI) on switches, which validates ARP packets against DHCP snooping binding tables (Cisco and similar vendors).
- DHCP snooping to build the trusted IP-to-MAC-to-port database.
- Static ARP entries on critical hosts and gateways (operationally heavy but effective for a small set).
- Port security limiting MACs per port, plus 802.1X authentication.
- Network segmentation and private VLANs to reduce who shares a broadcast domain.
- Encryption (TLS, IPsec, VPNs) so intercepted traffic is not readable even if redirection occurs.
- Monitoring and alerting on ARP anomalies.

## Authorized lab example

Assume two isolated VMs: victim `192.168.56.10` and attacker `192.168.56.20` on a host-only network, gateway `192.168.56.1`. Ubuntu 24.04 on the attacker. Tools such as `arpspoof` (dsniff), `bettercap`, or Scapy may be used in the lab.

```bash
# 0) Record the real gateway MAC and enable IP forwarding so traffic keeps flowing
ip neigh show 192.168.56.1
sudo sysctl -w net.ipv4.ip_forward=1

# 1) Poison the victim: tell it the gateway is at the attacker's MAC
sudo arpspoof -i eth0 -t 192.168.56.10 192.168.56.1

# 2) In a second terminal, poison the gateway: tell it the victim is at attacker's MAC
sudo arpspoof -i eth0 -t 192.168.56.1 192.168.56.10

# 3) Observe intercepted traffic (third terminal)
sudo tcpdump -i eth0 -n 'icmp or tcp port 80'

# 4) Cleanup: stop both arpspoof sessions with Ctrl-C, disable forwarding,
#    then restore caches on victim and gateway
sudo sysctl -w net.ipv4.ip_forward=0
ip -s -s neigh flush all
```

Purpose and flags:

- `ip neigh show` displays the current ARP/neighbour cache so you know the legitimate MAC.
- `sysctl -w net.ipv4.ip_forward=1` enables routing on the attacker so intercepted packets are forwarded and the victim keeps working; set back to 0 in cleanup.
- `arpspoof -i eth0 -t TARGET IP` sends forged ARP replies telling TARGET that IP is at the attacker's MAC. Two sessions poison both directions. This is an access-affecting command: without forwarding, the victim loses connectivity.
- `tcpdump` with the filter shows traffic now passing through the attacker.
- Cleanup with Ctrl-C stops the forged replies; flushing neighbour caches removes stale poisoned entries; some hosts need a ping or interface bounce to relearn correctly.

Expected output (illustrative): `arpspoof` prints repeated lines such as `aa:bb:... 00:11:... 0806 42: arp reply 192.168.56.1 is-at aa:bb:...`. Errors: "arpspoof: command not found" means install `dsniff` in the lab; "pcap_open_live: ... no such device" means use the correct interface name. Verification: on the victim, run `ip neigh show 192.168.56.1` during the attack and confirm the MAC changed to the attacker's; after cleanup, confirm it returns to the real gateway MAC.

Scapy alternative (one forged reply, lab only):

```bash
sudo python3 -c "from scapy.all import ARP, send; send(ARP(op=2, psrc='192.168.56.1', pdst='192.168.56.10', hwdst='00:11:22:33:44:55'))"
```

Here `op=2` is a reply, `psrc` is the forged gateway IP, and `hwdst` is the victim's MAC. Scapy fills the sender MAC with the attacker's interface MAC.

## Limitations and misconceptions

- ARP spoofing works only on the local broadcast domain; ARP does not cross routers. See [[VLAN-Hopping]] for crossing segmentation.
- Static ARP entries and DAI defeat it.
- Some operating systems ignore unsolicited ARP replies or validate them more strictly.
- Poisoned entries expire, so the attack must keep refreshing them.
- Relying on IP forwarding can overwhelm the attacker VM under heavy traffic.

## Relationship to the rest of this module

ARP spoofing is closely related to [[ARP-Poisoning]] (the cache-corruption view), [[MAC-Spoofing]] (layer-2 identity change), [[Man-in-the-Middle-Attacks]], [[DNS-Spoofing]], [[Packet-Sniffing]], and [[Session-Hijacking]]. Defenses are implemented in Module 3 notes on NAC and segmentation.

## References

- [RFC 826: An Ethernet Address Resolution Protocol](https://www.rfc-editor.org/rfc/rfc826) — IETF, 1982. Accessed 2026-11-23.
- [MITRE ATT&CK: Adversary-in-the-Middle (T1557)](https://attack.mitre.org/techniques/T1557/) — MITRE, current. Accessed 2026-11-23.
- [Cisco: Dynamic ARP Inspection configuration guide](https://www.cisco.com/c/en/us/td/docs/switches/lan/catalyst3560/software/release/15-0_2_se/configuration/guide/scg3560/swdynarp.html) — Cisco, IOS 15.x. Accessed 2026-11-23.
- [Nmap Reference Guide: Host Discovery](https://nmap.org/book/man-host-discovery.html) — Nmap Project, version 7.9x. Accessed 2026-11-23.
- [Scapy documentation](https://scapy.readthedocs.io/en/latest/) — Scapy project, current. Accessed 2026-11-23.
- [Wireshark Display Filter Reference: ARP](https://www.wireshark.org/docs/dfref/a/arp.html) — Wireshark, current. Accessed 2026-11-23.
