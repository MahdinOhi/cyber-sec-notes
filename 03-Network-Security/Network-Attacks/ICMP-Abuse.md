---
title: ICMP Abuse
aliases:
  - ICMP Tunneling
  - Smurf Attack
  - PMTUD Abuse
tags:
  - network-security
  - icmp
  - tunneling
  - protocol-attack
type: attack-technique
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# ICMP Abuse

> [!info]+ Key idea
>
> ICMP was designed for diagnostics and error reporting, not for carrying user data. Its messages are often allowed through firewalls, so attackers have abused echo payloads for covert tunnels, broadcast addresses for historical amplification, and error messages for path-MTU manipulation. Filtering ICMP too aggressively breaks essential network functions such as Path MTU Discovery.

## 1. Scope and background

The Internet Control Message Protocol (ICMP, RFC 792 for IPv4; RFC 4443 for ICMPv6) reports errors and carries diagnostic messages such as echo request and echo reply. [[ICMP-Flood]] and [[ICMP-Based-Attacks]] cover volume floods and generic ICMP misuse; this note concentrates on three specific abuses: tunneling, the historical smurf attack, and Path MTU Discovery (PMTUD) abuse, plus the filtering trade-offs.

> [!warning+] Authorised use only
>
> All examples are for analysis and defence. Never send crafted ICMP to public or third-party systems. Use prepared captures or an isolated lab with private addresses.

## 2. ICMP message structure

The ICMP echo message format is defined in RFC 792. No fields below are invented.

| Field | Size | Meaning | Relevance to abuse |
|---|---|---|---|
| Type | 8 bits | Message type: 0 echo reply, 3 destination unreachable, 8 echo request, 11 time exceeded | Type determines how devices react |
| Code | 8 bits | Further detail; for type 3, code 4 means "fragmentation needed and DF set" | Central to PMTUD |
| Checksum | 16 bits | Covers the ICMP message | Must be valid or the message is discarded |
| Identifier | 16 bits | Used to match requests and replies | Can carry covert data |
| Sequence Number | 16 bits | Orders echo messages | Can carry covert data |
| Data | variable | Echo payload | Used to hide tunnelled data |

ICMP has no TCP or UDP port numbers; it is identified by IP protocol number 1 (ICMPv4) or 58 (ICMPv6).

## 3. ICMP tunneling

### 3.1 Mechanism

A tunneling tool places an entire protocol's packets inside the data field of ICMP echo request and reply messages. A client behind a firewall that allows outbound ping can communicate with an external server; the server extracts the encapsulated data and responds inside echo replies. Because the outer packet is ordinary ICMP, simple filters see only ping traffic.

Legitimate ICMP echo payloads often contain a small timestamp or a fixed pattern. Tunnelled traffic tends to have larger, high-entropy payloads, unusual identifier and sequence values, and a regular request/reply rhythm that does not match human pinging.

### 3.2 Normal versus abnormal flow

```mermaid
sequenceDiagram
    participant C as Client behind firewall
    participant F as Firewall allowing ICMP
    participant S as Tunnel endpoint
    C->>F: ICMP echo request with data carrying a TCP packet
    F->>S: Forwarded as ordinary echo request
    S->>F: ICMP echo reply with encapsulated response
    F->>C: Delivered as ordinary echo reply
    Note over C,S: A covert session runs inside ping messages
```

The upper layers of the tunnel are invisible to a firewall that only checks the outer ICMP header. Detection relies on payload analysis and behaviour.

### 3.3 Illustrative detection calculation

All numbers are invented lab examples.

```text
Normal lab ping: 32-byte payload, 1 request/s per host
Tunnel: 200-byte payload, 50 requests/s sustained

Payload size ratio = 200 / 32 = 6.25x above normal
Request rate ratio = 50 / 1 = 50x above normal
Payload entropy: normal pattern ~0 bits/byte; tunnelled data ~7+ bits/byte
```

A combination of size, rate, and entropy is far more reliable than any one of them.

## 4. Smurf attack (historical)

The smurf attack sent an ICMP echo request to a network's broadcast address with the source address forged to the victim. Every host on the target network replied to the victim, multiplying one packet into many. It was a major problem in the 1990s and is documented in CERT advisory CA-1998-01 and RFC 2267, which recommends ingress filtering.

Illustrative calculation:

```text
A /24 broadcast domain with 100 responsive hosts
Attacker sends one echo request to the broadcast address, spoofed source = victim
Each host replies once -> 100 replies to the victim
Amplification factor = 100x
10 requests/s -> 1000 replies/s at the victim
```

Modern networks have largely eliminated this attack because IP directed broadcast is disabled by default on routers and ingress filtering is more common. It remains worth studying because it is the clearest early example of reflection amplification, the mechanism reused in [[DNS-Amplification]] and [[NTP-Amplification]].

## 5. PMTUD abuse and filtering trade-offs

Path MTU Discovery (RFC 1191) lets a sender learn the largest packet that can travel end-to-end without fragmentation. The sender sets the DF (do not fragment) bit. If a router cannot forward the packet because it is too large, it sends ICMP type 3 code 4 ("fragmentation needed and DF set") back to the sender, which then reduces the packet size.

Two problems arise:

- If a firewall blocks all ICMP, these error messages never arrive. The sender keeps retransmitting large packets that are silently dropped, producing a black-hole connection — a classic "small packets work, large packets fail" symptom.
- An attacker can forge ICMP error messages, including "fragmentation needed" with an artificially small Next-Hop MTU, to force a victim to use tiny packets and degrade throughput. Forged "destination unreachable" or "time exceeded" messages can also reset or disrupt flows.

Defensive practice is therefore selective filtering: allow the ICMP types and codes required for path MTU discovery and neighbour/router discovery, rate-limit the rest, and validate that error messages refer to real connections where the stack supports it.

## 6. Weaknesses exploited

- ICMP is often allowed through firewalls with little inspection.
- Echo payloads are arbitrary data, so a covert channel is easy to hide.
- Error messages are trusted by hosts even when they can be forged.
- Historical directed-broadcast behaviour turned one packet into many replies.

## 7. Impact

- Covert command and control and data exfiltration that bypasses firewall policy (see [[Tunneling]] and [[Covert-Channels]]).
- Denial of service through forged error messages or historical broadcast amplification.
- Network outages caused by over-aggressive ICMP filtering, which is a self-inflicted availability failure.

## 8. Detection

- NetFlow or firewall logs: unusual ICMP volume, large ICMP payloads, or many hosts sending echo replies to one destination.
- Payload inspection: entropy and length of echo data; compare with a baseline of legitimate monitoring pings.
- Flow behaviour: long-lived, regular echo exchanges between a host and an external address.
- Forged errors: ICMP unreachable messages for flows that do not exist, or absurdly small MTU values.

Wireshark filters for a prepared capture:

```text
icmp                                  // all ICMPv4
icmp.type == 8 || icmp.type == 0      // echo request and reply
icmp.type == 3 && icmp.code == 4      // fragmentation needed (PMTUD)
data.len > 100                        // large echo payloads
```

Suricata rule concept for large ICMP echo payloads:

```text
alert icmp any any -> $HOME_NET any (msg:"LAB Large ICMP echo payload"; itype:8; dsize:>200; threshold: type limit, track by_src, count 10, seconds 60; sid:900110; rev:1;)
```

Purpose: alert when a source sends more than a few large echo requests in a minute. `itype:8` selects echo requests and `dsize:>200` selects large payloads. Privileges: read access to the interface. Expected output: alerts with source address. Common error: legitimate tools such as large-ping MTU tests also generate big payloads; whitelist authorised monitoring hosts. Verify with a prepared PCAP.

## 9. Prevention and mitigation

- Disable IP directed broadcast on routers (a default on modern equipment) to prevent smurf-style amplification.
- Apply ingress filtering (RFC 2827) so spoofed packets cannot be used for reflection.
- Rate-limit ICMP at network boundaries rather than blocking it entirely.
- Allow essential ICMP types: echo for diagnostics if desired, destination unreachable with code 4 for PMTUD, and time exceeded for traceroute. For IPv6, allow the Neighbor Discovery and router-related messages required by [[IPv6-Neighbor-Discovery-Attacks]].
- Inspect or block tunnelling at the perimeter using application-aware firewalls that can identify non-standard payloads.
- Monitor for forged error messages and validate MTU values where the platform supports it.

Illustrative Cisco IOS rate limit for ICMP in a lab:

```cisco
ip access-list extended LAB-ICMP
 permit icmp any any
!
class-map match-all LAB-ICMP-CLASS
 match access-group name LAB-ICMP
!
policy-map LAB-ICMP-POLICY
 class LAB-ICMP-CLASS
  police 64000 8000 exceed-action drop
!
interface GigabitEthernet0/0
 service-policy input LAB-ICMP-POLICY
```

Purpose: limit ICMP to 64 kbps with an 8,000-byte burst so essential messages pass but floods are capped. Privileges: privileged configuration mode. Warn: access-affecting; too low a limit breaks PMTUD and troubleshooting, so measure normal ICMP rates first. Rollback: `no service-policy input LAB-ICMP-POLICY`. Verify with `show policy-map interface` and a controlled large-packet test from a lab host.

## 10. Engineering depth and current practice

ICMP is a protocol where security guidance is often oversimplified. "Block all ICMP" is easy to write but causes silent failures because error reporting and PMTUD disappear. Modern practice is selective allowlisting plus rate limiting, with different policies for IPv4 and IPv6 — IPv6 depends much more heavily on ICMPv6 for neighbour discovery, router discovery, and PMTUD, so aggressive filtering breaks basic connectivity. Tunnelling detection has moved toward behavioural analytics and encrypted-traffic metadata because payload inspection is less effective when the tunnel is encrypted inside the ICMP data. The broader lesson is that diagnostic protocols are part of the network's control plane and must be protected without being disabled.

## 11. Related notes

- [[ICMP-Flood]], [[ICMP-Based-Attacks]] — volume and generic ICMP attacks.
- [[Tunneling]], [[Covert-Channels]], [[DNS-Tunneling]] — related covert channels.
- [[DNS-Amplification]], [[NTP-Amplification]] — descendants of the smurf amplification pattern.
- [[IP-Spoofing]] — source forgery used by smurf and forged errors.
- [[ICMP]], [[IPv6-Neighbor-Discovery]] — fundamentals domain background.

## References

- [RFC 792: Internet Control Message Protocol](https://www.rfc-editor.org/rfc/rfc792) — IETF, 1981. Accessed 2026-11-23.
- [RFC 4443: Internet Control Message Protocol (ICMPv6) for the Internet Protocol Version 6](https://www.rfc-editor.org/rfc/rfc4443) — IETF, 2006. Accessed 2026-11-23.
- [RFC 1191: Path MTU Discovery](https://www.rfc-editor.org/rfc/rfc1191) — IETF, 1990. Accessed 2026-11-23.
- [RFC 2267: Network Ingress Filtering](https://www.rfc-editor.org/rfc/rfc2267) — IETF, 1998. Accessed 2026-11-23.
- [CERT Advisory CA-1998-01: Smurf IP Denial-of-Service Attacks](https://www.cert.org/historical/advisories/CA-1998-01.cfm) — CERT/CC, 1998. Accessed 2026-11-23.
- [Cisco IOS Security Configuration Guide](https://www.cisco.com/) — Cisco Systems, current. Accessed 2026-11-23.
