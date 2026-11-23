---
title: Fragmentation-Based Attacks
aliases:
  - IP Fragmentation Attacks
  - Overlapping Fragments
  - Atomic Fragments
tags:
  - network-security
  - fragmentation
  - evasion
  - protocol-attack
type: attack-technique
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# Fragmentation-Based Attacks

> [!info]+ Key idea
>
> IP fragmentation splits a datagram into pieces that are reassembled at the destination. Because different devices may reassemble fragments differently, attackers have used overlapping fragments to evade intrusion detection, malformed fragments to crash old systems, and large numbers of fragments to exhaust reassembly tables. IPv6 atomic fragments create a similar bypass opportunity.

## 1. Why fragmentation matters for security

An IP packet may be larger than the maximum transmission unit (MTU) of a link. IPv4 routers can fragment it; in IPv6, only the source fragments, and routers drop packets that are too large. The receiver reassembles fragments using the identification value, offsets, and more-fragments flag.

Security problems come from ambiguity. An intrusion detection system (IDS) that sees individual fragments may not reconstruct the same byte stream as the destination host. An attacker can exploit that difference to hide an attack signature from the IDS while delivering it to the victim. Reassembly also requires memory and CPU, making it a denial-of-service target.

> [!warning+] Authorised use only
>
> Fragment-crafting tools and malformed packets can disrupt systems. All work here is analysis and defence, using prepared captures or an isolated lab. Never send malformed traffic to real networks.

## 2. Fragment header fields

### 2.1 IPv4 (RFC 791)

| Field | Size | Role in fragmentation |
|---|---|---|
| Identification | 16 bits | Groups fragments belonging to the same original datagram |
| Flags: DF | 1 bit | Do Not Fragment; set by Path MTU Discovery ([[ICMP-Abuse]]) |
| Flags: MF | 1 bit | More Fragments; set on all but the last fragment |
| Fragment Offset | 13 bits | Position of this fragment's data in the original datagram, in 8-byte units |
| Total Length | 16 bits | Length of this fragment, including its header |
| Header Checksum | 16 bits | Recalculated for each fragment |

### 2.2 IPv6 fragment header (RFC 8200)

| Field | Size | Role in fragmentation |
|---|---|---|
| Next Header | 8 bits | Identifies the following extension header or upper-layer protocol |
| Reserved | 8 bits | Zero |
| Fragment Offset | 13 bits | Offset in 8-byte units |
| M flag | 1 bit | 1 means more fragments follow |
| Identification | 32 bits | Identifies the original packet |

IPv6 uses a separate fragment extension header rather than fields in the base header. RFC 6980 warns that fragmentation of Neighbor Discovery messages is dangerous because firewalls may not inspect the part containing the message type — relevant to [[IPv6-Neighbor-Discovery-Attacks]] and [[Rogue-Router-Advertisements]].

## 3. Fragmentation behaviour and normal flow

```mermaid
sequenceDiagram
    participant S as Sender
    participant N as Network / MTU 1500
    participant D as Destination
    S->>N: Large IP datagram (3000 bytes)
    N->>D: Fragment 1: offset 0, MF=1, 1480 data bytes
    N->>D: Fragment 2: offset 185, MF=0, remaining bytes
    Note over D: Reassembly queue holds fragments until all arrive
    D->>D: Rebuild original datagram, then process TCP/UDP
```

Normal fragmentation is orderly: offsets follow one another, the MF flag is set on all but the last fragment, and the receiver eventually reassembles the original packet. With Path MTU Discovery (RFC 1191), senders avoid fragmentation by using the smallest MTU along the path, which is why DF is commonly set in modern traffic.

## 4. Attack techniques

### 4.1 Overlapping fragments

An attacker sends fragments whose offsets overlap. When the receiver reassembles them, later fragments overwrite earlier bytes. Different operating systems and IDS implementations historically resolved overlaps differently — some kept the first copy, others the last. This inconsistency was exploited both for denial of service and for evasion.

The classic examples are teardrop-style malformed offsets and the ping-of-death attack, where reassembly produced a packet larger than the legal IP length. Modern stacks are patched against these, but the concepts remain important for understanding reassembly-based evasion.

### 4.2 IDS and firewall evasion

Ptacek and Newsham showed in 1998 that an IDS can be made to reconstruct a different byte stream than the target by exploiting fragmentation and timing. For example:

- Splitting a signature across fragments so the IDS never sees the full pattern in one packet.
- Sending overlapping fragments where the IDS keeps the first version and the target keeps the second.
- Explaining the same bytes differently through fragment timeouts: a fragment may arrive after the IDS has given up but before the target has.

A classic oversight is a firewall rule that only inspects the first fragment (offset 0). Because upper-layer port numbers appear only in the first fragment, later fragments may pass with no port check — the reason non-first fragments require explicit handling.

### 4.3 Reassembly denial of service

Reassembly consumes a table entry, buffers, and a timer for each original datagram. An attacker can fill that table with incomplete fragment sets, causing legitimate fragmented traffic to be dropped. This is a resource-exhaustion attack ([[Resource-Exhaustion]]) specific to fragmentation.

### 4.4 Atomic fragments

An IPv6 atomic fragment is a fragment header with fragment offset 0 and M flag 0 — it claims to be a complete packet wrapped in a fragment header. RFC 8021 states that such fragments should not be generated and should be handled carefully, because they can be used to bypass filters that treat fragmented packets differently from ordinary packets. For example, a filter may drop extension headers but accept a packet whose only "fragment" is atomic.

## 5. Illustrative calculations

All numbers are invented lab examples.

### 5.1 Fragment count and MTU

```text
Original datagram: 3000 bytes, IPv4 header 20 bytes
Link MTU: 1500 bytes -> each fragment carries at most 1480 bytes of payload
Fragments needed: ceil(2980 / 1480) = 3
Fragment offsets in 8-byte units: 0, 185, 370
```

### 5.2 Reassembly table exhaustion

```text
Reassembly table: 65,536 entries; fragment timeout 60 s
Attacker sends 2,000 incomplete fragment sets per second
Time to fill table = 65,536 / 2,000 ~= 33 seconds
Each set might be only two small fragments, so bandwidth is modest:
  2000 sets/s x 2 fragments x 60 bytes x 8 = 1.92 Mbps
```

### 5.3 Evasion probability at an IDS

```text
If an IDS only inspects first fragments, all non-first fragments bypass its
payload checks. For a 3-fragment packet, 2 of 3 fragments (67%) are uninspected.
If the signature spans the boundary between fragments, a signature-matching
IDS that does not reassemble will not detect it at all.
```

## 6. Normal versus abnormal behaviour

Normal fragmented traffic is a small fraction of total traffic, has sequential offsets, consistent identification values, and completes quickly. Abnormal signs include:

- A large fraction of non-first fragments without matching first fragments.
- Overlapping offsets or fragments whose combined length exceeds the maximum IP datagram size.
- Tiny fragments, especially fragments carrying only a few bytes of payload.
- Very high fragment rates and many incomplete reassembly queues.
- IPv6 atomic fragments or fragmented ND messages, which are unusual and suspicious.

## 7. Impact

- Evasion of IDS signatures and access-control policies, allowing malicious payloads through.
- Crashes or instability on old or unpatched systems (historical).
- Denial of service through reassembly table and CPU exhaustion.
- Bypass of RA Guard and other controls through fragmented IPv6 control traffic.
- Difficult forensic analysis because the attack payload is spread across packets.

## 8. Detection

- Flow and packet statistics: fragment percentage, non-first-fragment ratio, incomplete sets.
- IDS reassembly: configure the IDS to reassemble fragments and use overlap-aware policies.
- Wireshark filters on a prepared capture:

```text
ip.flags.mf == 1                      // IPv4 fragments with more-fragments set
ip.frag_offset > 0                    // non-first IPv4 fragments
ipv6.extfrag                          // IPv6 fragment headers
ip.frag_offset == 1                   // suspicious tiny overlap (illustrative)
```

Snort/Suricata rule concepts:

```text
alert ip any any -> any any (msg:"LAB IPv4 tiny fragment"; fragoffset: 1; sid:900150; rev:1;)
alert ip any any -> any any (msg:"LAB IPv4 non-first fragment"; fragbits: M; fragoffset: >0; sid:900151; rev:1;)
```

Purpose: the first rule flags a fragment with a very small offset (a classic overlap/evasion indicator); the second flags non-first fragments. `fragoffset` checks the fragment offset field and `fragbits: M` matches the More Fragments flag. Privileges: read access to the interface. Expected output: alerts with fragment details. Common error: legitimate fragmentation happens on paths with small MTUs; baseline it and use these as secondary signals. Verify with prepared PCAPs containing benign and malformed fragments, and confirm the exact syntax for your Snort or Suricata version.

## 9. Prevention and mitigation

- Patch systems so malformed and overlapping fragments are handled safely.
- Configure firewalls and IDS to reassemble fragments before inspection, and apply policies consistently to non-first fragments.
- Normalise or drop atomic IPv6 fragments at the network edge (RFC 8021).
- Drop fragments with suspicious offsets and drop fragmented Neighbor Discovery messages where possible (RFC 6980).
- Rate-limit fragments at the network boundary.
- Prefer Path MTU Discovery and DF so fragmentation is rare in normal traffic; this makes fragment alerts meaningful.
- Use ingress filtering (RFC 2827) so spoofed fragment floods cannot be launched from your network.

Illustrative Cisco IOS ACL handling of fragments in a lab:

```cisco
ip access-list extended LAB-FRAG-FILTER
 permit tcp any any fragments
 deny ip any any fragments log
 permit ip any any
!
interface GigabitEthernet0/0
 ip access-group LAB-FRAG-FILTER in
```

Purpose: permit TCP fragments that were explicitly allowed, log and drop other fragments, and permit all non-fragment traffic. Note: fragment handling syntax and behaviour vary by Cisco platform and IOS version — validate in the lab. Privileges: privileged configuration mode. Warn: access-affecting; over-broad fragment rules can break legitimate traffic such as IPsec or NFS. Rollback: `no ip access-group LAB-FRAG-FILTER in`. Verify with `show access-lists` counters and controlled lab traffic.

## 10. Engineering depth and current practice

Fragmentation is far less common than it once was because most applications use Path MTU Discovery and TCP MSS clamping, and because IPv6 forbids router fragmentation. That reduction is useful: a high fragment rate is now a strong signal. However, IPv6 extension headers and atomic fragments provide new evasion routes, and many security devices still handle fragments inconsistently. Best practice is to configure IDS sensors to reassemble before analysis, to drop obviously malformed fragments at the edge, and to log fragment statistics as part of the baseline. The deeper lesson from Ptacek and Newsham remains valid: a security device must reconstruct traffic the same way its protected host does, or an attacker can exploit the difference.

## 11. Related notes

- [[ICMP-Abuse]] — Path MTU Discovery and DF interaction.
- [[IPv6-Neighbor-Discovery-Attacks]], [[Rogue-Router-Advertisements]] — fragmented ND and RA guard bypass.
- [[Resource-Exhaustion]] — reassembly-table exhaustion.
- [[Network-Signature-Based-Detection]], [[Intrusion-Detection-Evasion-Fundamentals]] — planned Module 3 evasion detail.
- [[IP]], [[IPv6-Addressing]] — fundamentals domain background.

## References

- [RFC 791: Internet Protocol](https://www.rfc-editor.org/rfc/rfc791) — IETF, 1981. Accessed 2026-11-23.
- [RFC 8200: Internet Protocol, Version 6 (IPv6) Specification](https://www.rfc-editor.org/rfc/rfc8200) — IETF, 2017. Accessed 2026-11-23.
- [RFC 8021: Generation of IPv6 Atomic Fragments Considered Harmful](https://www.rfc-editor.org/rfc/rfc8021) — IETF, 2017. Accessed 2026-11-23.
- [RFC 6980: Security Implications of IPv6 Fragmentation with IPv6 Neighbor Discovery](https://www.rfc-editor.org/rfc/rfc6980) — IETF, 2013. Accessed 2026-11-23.
- [Insertion, Evasion, and Denial of Service: Eluding Network Intrusion Detection](https://www.usenix.org/legacy/events/sec98/) — Ptacek and Newsham, USENIX Security Symposium, 1998. Accessed 2026-11-23.
- [Cisco IOS Security Configuration Guide](https://www.cisco.com/) — Cisco Systems, current. Accessed 2026-11-23.
