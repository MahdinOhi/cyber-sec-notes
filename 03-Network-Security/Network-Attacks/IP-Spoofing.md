---
title: IP Address Spoofing
aliases:
  - IP Spoofing
  - IP Address Spoofing
  - Source Address Forgery
tags:
  - network-security
  - spoofing
  - ip
  - defense
type: attack-technique
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# IP Address Spoofing

> [!info]+ Key idea
>
> IP spoofing means putting a false source IP address into an IP packet so the receiver believes it came from somewhere else. Because the internet routes packets mainly by destination, a forged source is often accepted at first, which attackers use to hide their origin, bypass address-based trust, or amplify denial-of-service traffic.

> [!warning]+ Authorized use only
>
> This note is for understanding and lab work only. Send spoofed packets solely inside an isolated lab you control (`192.168.56.0/24`). Never spoof addresses to reach or impersonate third parties. Many ISPs and cloud providers block spoofed source addresses; attempting to evade those controls is unauthorized. Take a snapshot before exercises.

## What IP spoofing is

Every IPv4 packet carries a 32-bit source address and a 32-bit destination address in its header (RFC 791). Normally the source is the address of the interface that sent the packet. IP spoofing replaces that source field with a different address, chosen by the sender.

The change is possible because nothing in the basic IP protocol cryptographically proves that the source address is genuine. Routers forward packets based on the destination; they generally do not check whether the source address is plausible for the interface the packet arrived on (unless ingress filtering is configured).

IP spoofing is used in several ways:

- To hide the attacker's real address (the replies go to the forged address, not the attacker).
- To bypass security that trusts source addresses, such as old "r-services" or IP-based access lists.
- In reflection and amplification attacks, where replies are directed at a victim (see [[Reflection-Attacks]] and [[Amplification-Attacks]]).
- In the SYN flood variant where a forged source makes it harder to trace the attacker (see [[SYN-Flood]]).

## Prerequisites

- IPv4 addressing and the IP header, from [[IP]].
- Subnetting and CIDR, from [[Subnetting-Fundamentals]].
- TCP handshake, from [[TCP]] and [[TCP-Three-Way-Handshake]].
- ICMP, from [[ICMP]].
- The related layer-2 technique [[MAC-Spoofing]].

## Network layer and protocol

IP spoofing is a layer-3 technique. The field that is altered is the Source Address field of the IPv4 header.

### IPv4 header fields (RFC 791)

| Field | Size (bits) | Normal value | Spoofed value |
|---|---|---|---|
| Version | 4 | 4 | 4 (unchanged) |
| IHL | 4 | 5 (20-byte header) | usually unchanged |
| Type of Service / DSCP | 8 | depends on traffic | may be set to affect routing |
| Total Length | 16 | actual datagram size | unchanged |
| Identification | 16 | unique per datagram | sometimes manipulated in fragmentation attacks |
| Flags | 3 | DF often set | may be manipulated |
| Fragment Offset | 13 | 0 for unfragmented | manipulated in fragmentation abuse |
| Time to Live | 8 | e.g. 64 or 128 | may be tuned to hide hop count |
| Protocol | 8 | 6 (TCP), 17 (UDP), 1 (ICMP) | unchanged |
| Header Checksum | 16 | computed | must be recomputed after changing source, because the checksum covers the header |
| Source Address | 32 | real sender IP | forged IP |
| Destination Address | 32 | intended receiver | unchanged |

Changing the source address requires recomputing the header checksum, because the checksum covers the whole header. Tools that spoof packets do this automatically. This is not inventing a field: the checksum behaviour is specified in RFC 791.

## Normal versus abnormal flow

Normal communication uses the real source so that replies return to the sender. Spoofed communication breaks that symmetry.

```mermaid
sequenceDiagram
    participant Attacker as "Lab attacker 192.168.56.20"
    participant Victim as "Lab victim 192.168.56.10"
    participant Forged as "Forged source 192.168.56.99 (unused)"
    Note over Attacker,Victim: "Normal packet"
    Attacker->>Victim: "IP[src=192.168.56.20, dst=192.168.56.10] SYN"
    Victim-->>Attacker: "IP[src=192.168.56.10, dst=192.168.56.20] SYN-ACK"
    Note over Attacker,Forged: "Spoofed packet"
    Attacker->>Victim: "IP[src=192.168.56.99, dst=192.168.56.10] SYN"
    Victim-->>Forged: "SYN-ACK sent to forged address"
    Note over Forged: "No host there, or replies lost"
```

In the normal exchange replies return to the attacker. In the spoofed exchange replies go to the forged address, so the attacker does not see them. This is useful when the attacker does not need a response (for example a one-way flood) or uses a reflection technique where a third party replies to the victim.

For TCP connections that require a handshake, blind spoofing is difficult because the attacker cannot see the SYN-ACK containing the initial sequence number. Historically, predictable sequence numbers allowed blind TCP session hijacking; modern random sequence numbers prevent this (see [[Session-Hijacking]]).

## Attack mechanism

The basic steps are:

1. Choose a forged source address (an unused address, another host on the segment, or the victim's own address in a reflection attack).
2. Build a packet with that source address and a chosen destination.
3. Recompute the IP header checksum.
4. Send the packet, usually with a raw-socket tool (Scapy, Nmap decoys, hping3 in a lab).

Variants:

- Blind spoofing: attacker cannot see replies; used for flooding.
- Non-blind spoofing: attacker is on the same segment and can sniff replies, allowing more advanced session attacks; often combined with [[ARP-Spoofing]] or [[MAC-Spoofing]].
- Reflection: the forged source is the victim, so the target's replies go to the victim (see [[Reflection-Attacks]]).

## Security weakness and root cause

The root cause is that IPv4 was designed without source authentication. RFC 791 does not validate that a source address corresponds to the sender. This design assumption was acceptable in a small, cooperative network but is unsafe on a global internet. The long-term fix is ingress filtering (BCP 38, RFC 3704) and cryptographic protocols that authenticate endpoints rather than addresses.

## Impact

- Hides the true origin of attack traffic, complicating attribution and incident response.
- Defeats security controls that trust source addresses (IP allowlists, old remote-access services).
- Enables reflected denial of service, where the victim receives the amplified replies.
- Can poison logs and forensic timelines with false source data.

## Detection methods

- Ingress filtering at network edges (drop packets whose source address is not valid for the interface they arrived on).
- Reverse Path Forwarding (uRPF): a router checks whether the route back to the source uses the interface the packet arrived on.
- Firewall rules that reject private or reserved source addresses arriving from external interfaces (RFC 1918, RFC 5737).
- IDS alerts for packets whose source address does not match the expected subnet.
- TCP analysis: SYN-ACK packets going to addresses that never sent a SYN, or ACK floods with no matching handshake.

Lab capture filters:

```bash
# Show packets whose source is outside the lab range (on an internal-facing interface)
sudo tcpdump -i eth0 -n 'not src net 192.168.56.0/24'

# Show TCP SYN packets and their source addresses
sudo tcpdump -i eth0 -n 'tcp[tcpflags] & tcp-syn != 0 and tcp[tcpflags] & tcp-ack == 0'
```

Wireshark display filters: `ip.src == 192.168.56.99` to isolate a forged address; `ip.src != 192.168.56.0/24` to find unexpected sources.

## Prevention and mitigation

- Apply ingress filtering at every network boundary (BCP 38 / RFC 3704) so spoofed packets are dropped on entry.
- Enable uRPF on routers where feasible.
- Use firewall rules to block reserved, private, and bogon source addresses on external interfaces.
- Replace address-based authentication with cryptographic methods (for example certificates or IPsec; see [[IPsec]] in Module 3).
- Keep TCP stacks with randomized initial sequence numbers so blind spoofing cannot take over sessions.
- Log and alert on source-address anomalies; correlate with netflow.

## Authorized lab examples

These commands use only lab addresses. Assume Ubuntu 24.04, Nmap 7.9x, and Scapy installed in a virtual environment, with a lab target `192.168.56.10`.

```bash
# Nmap decoy scan: makes the target see multiple sources (lab only)
sudo nmap -sS -D 192.168.56.99,192.168.56.100 -p 22 192.168.56.10

# Scapy: build a single ICMP echo with a forged source address
sudo python3 -c "from scapy.all import IP, ICMP, send; send(IP(src='192.168.56.99', dst='192.168.56.10')/ICMP())"
```

Purpose and flags:

- `-D` in Nmap inserts decoy source addresses among real probe packets, so the target's logs show several sources. The decoys are spoofed; the real scanner is still one of the addresses listed (use `ME` to place it). This requires raw privileges.
- The Scapy one-liner constructs an IP packet with `src` set to an unused lab address and an ICMP echo, then sends it. Scapy computes the checksum. Root is needed to send raw packets.

Expected output (illustrative): Nmap shows a normal port table while the target's log would contain probes from the decoy addresses. The Scapy command prints "Sent 1 packet." Verification: run tcpdump on the target and confirm the source address in the captured IP header is `192.168.56.99`, not the sender's real address.

Errors: "Permission denied" means run with `sudo`; "WARNING: No route found" means the forged destination is unreachable; Nmap may warn that decoys are noisy (they are, and should be lab-only).

## Limitations and misconceptions

- Spoofing a source does not hide the attacker from their own ISP or from layer-2 tracing on the local segment; the frame's MAC address is still real unless [[MAC-Spoofing]] is also used.
- For protocols requiring a reply (TCP with handshake), blind spoofing cannot complete a session.
- Many networks now filter spoofed packets, so spoofing often fails outside a lab.
- IPv6 has the same structural issue; source address validation is still deployment-dependent.

## Relationship to the rest of this module

IP spoofing underpins [[Reflection-Attacks]], [[Amplification-Attacks]], [[SYN-Flood]], and [[DNS-Spoofing]]. At layer 2 the parallel technique is [[MAC-Spoofing]]; combining them is covered in [[Man-in-the-Middle-Attacks]].

## References

- [RFC 791: Internet Protocol](https://www.rfc-editor.org/rfc/rfc791) — IETF, 1981. Accessed 2026-11-23.
- [RFC 3704: Ingress Filtering for Multihomed Networks (BCP 38)](https://www.rfc-editor.org/rfc/rfc3704) — IETF, 2004. Accessed 2026-11-23.
- [RFC 1918: Address Allocation for Private Internets](https://www.rfc-editor.org/rfc/rfc1918) — IETF, 1996. Accessed 2026-11-23.
- [Nmap Reference Guide: Decoys (-D)](https://nmap.org/book/man-bypass-firewalls-ids.html) — Nmap Project, version 7.9x. Accessed 2026-11-23.
- [MITRE ATT&CK: Impersonation](https://attack.mitre.org/techniques/T1656/) — MITRE, current. Accessed 2026-11-23.
- [Scapy documentation](https://scapy.readthedocs.io/en/latest/) — Scapy project, current. Accessed 2026-11-23.
