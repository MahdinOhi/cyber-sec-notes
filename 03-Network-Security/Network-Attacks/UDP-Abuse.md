---
title: UDP Abuse
aliases:
  - UDP Reflection
  - Connectionless Protocol Abuse
  - UDP Amplification Prerequisites
tags:
  - network-security
  - udp
  - reflection
  - protocol-attack
type: attack-technique
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# UDP Abuse

> [!info]+ Key idea
>
> UDP has no handshake, no connection state, and no verification of the source address. Those design choices make it fast and simple, but they let an attacker forge a victim's address in a request and have a third-party service send a larger reply to the victim — the basis of reflection and amplification floods.

## 1. Why UDP is attractive to attackers

UDP (User Datagram Protocol, RFC 768) sends independent datagrams without establishing a connection. There is no SYN, no sequence number, and no acknowledgment. A host that receives a UDP packet simply processes it. Two consequences matter for security:

- The source address in the IP header is the only information the receiver has about the sender, and it is not authenticated. [[IP-Spoofing]] explains how it is forged.
- A service that replies to a request will send that reply to whatever source address it sees, even if the address belongs to an innocent victim.

This makes UDP the transport of choice for reflection and amplification attacks. [[DNS-Amplification]] and [[NTP-Amplification]] are the two textbook examples; [[UDP-Flood]] covers direct high-volume floods; [[Reflection-Attacks]] covers the general pattern.

> [!warning+] Authorised use only
>
> This note is analysis and defence only. Do not send spoofed or high-volume UDP traffic to any system you do not own. Use prepared captures or an isolated lab.

## 2. UDP header fields

The UDP header is only eight bytes (RFC 768). No fields below are invented.

| Field | Size | Role in abuse |
|---|---|---|
| Source Port | 16 bits | Often set to the spoofed service's expected reply port; attackers can choose it freely |
| Destination Port | 16 bits | Selects the service on the reflector or victim |
| Length | 16 bits | Total UDP datagram length; very small values raise pps load, large values raise bps |
| Checksum | 16 bits | Optional in IPv4, mandatory in IPv6; a forged packet must compute it correctly |

Because the checksum is optional in IPv4 and there is no session state, a stateless firewall can be fooled by packets that appear to be replies. Attackers exploit this by sending UDP packets with a source port of a well-known service (for example 53) so naive rules treat them as legitimate responses.

## 3. Normal versus abnormal flow

```mermaid
sequenceDiagram
    participant C as Legitimate client
    participant S as UDP service
    participant B as Attacker bot
    participant R as Open reflector
    participant V as Victim
    C->>S: Request, source = C
    S-->>C: Reply, destination = C
    Note over C,S: Normal, source and destination consistent
    B->>R: Small request, forged source = V
    Note over R: Service replies to the source it sees
    R-->>V: Large reply, destination = V
    B->>R: Second forged request
    R-->>V: Second large reply
```

In the normal exchange, the reply returns to the requester. In the abnormal exchange, the requester lies about its address, so an unrelated victim receives unsolicited traffic. From the victim's perspective, the traffic looks like legitimate replies from many servers.

## 4. Amplification prerequisites

An attacker needs four conditions for a successful UDP amplification attack:

1. A service that responds to unauthenticated UDP requests. DNS resolvers, NTP servers, SSDP, SNMP, and some game servers have been used.
2. Source-address spoofing must succeed. The attacker's network must allow packets with a forged source to leave, and the path to the reflector must not filter them.
3. The response must be larger than the request. The ratio is response bytes divided by request bytes; see [[DoS-Fundamentals]] for the formula.
4. Enough reflectors and bots to reach the victim's capacity.

If any condition fails, the attack degrades. Closing open services removes condition 1; ingress filtering (RFC 2827) removes condition 2; choosing services with small responses removes condition 3.

Illustrative calculation using lab numbers:

```text
Request:  60 bytes to an open service
Response: 2400 bytes from that service
Ratio = 2400 / 60 = 40x

Bot sends 2 Mbps of requests:
  request rate = 2,000,000 / (60 x 8) ~ 4167/s
  traffic at victim = 4167 x 2400 x 8 ~= 80 Mbps

25 bots -> ~2 Gbps at the victim, enough to saturate a 1 Gbps link.
```

## 5. Weaknesses exploited

- No handshake, so the source address is never verified.
- No connection state in the transport, so stateless devices struggle to tell replies from unsolicited traffic.
- Services that answer anyone become reflectors.
- Networks that fail to filter forged sources enable the first step.

## 6. Normal versus abnormal flow at the victim

A healthy server receives mostly request traffic and sends replies. A reflection victim receives many replies for requests it never sent. Useful indicators are:

- A high ratio of incoming to outgoing UDP packets for a given port.
- Many source IP addresses that have never been contacted by the victim.
- Identical payload sizes and repeated message structures from different sources.
- A sudden change in the protocol mix, for example UDP dominating a TCP-oriented service.

## 7. Impact

- Link saturation and packet loss (volumetric impact).
- State-table exhaustion on firewalls that track UDP flows ([[Resource-Exhaustion]]).
- Overload of services that share the link with the victim.
- Difficulty of response, because blocking all UDP breaks legitimate services such as DNS.

## 8. Detection

- Flow monitoring: top UDP talkers, packets per second per destination port, and response-to-request ratios.
- Packet capture: Wireshark filters for suspicious UDP sources.

```text
udp.port == 53                      // DNS-related UDP
udp.srcport == 123                  // NTP-style replies arriving
udp.length > 500                    // large UDP datagrams
```

- IDS rule concept for large unsolicited UDP replies:

```text
alert udp any any -> $HOME_NET any (msg:"LAB Possible UDP amplification reply"; dsize:>800; threshold: type limit, track by_dst, count 10, seconds 10; sid:900041; rev:1;)
```

Purpose: alert on large UDP payloads aimed at the lab network, rate-limited to avoid alert floods. Privileges: read access to the interface. Expected output: EVE JSON alerts. Common error: legitimate streaming or file-transfer applications use large UDP packets; baseline first. Verify with prepared PCAPs.

## 9. Prevention and mitigation

- Deploy ingress and egress anti-spoofing so forged packets cannot be sent or received (RFC 2827, RFC 3704 for multihomed networks).
- Close or restrict open services: disable recursion for unauthorised clients, disable legacy management commands, and require authentication where possible.
- Rate-limit responses at reflectors you operate.
- Use stateful firewalls that only accept UDP replies matching a recent outgoing request where the architecture permits.
- Protect victims with upstream filtering, Anycast, and scrubbing ([[DDoS-Mitigation]]).
- Prefer protocols with built-in authentication and connection orientation where possible; for example DNS over TLS reduces UDP reflection for those sessions.

Illustrative Cisco IOS anti-spoofing ACL for a lab edge, dropping packets whose source address is outside the lab range:

```cisco
ip access-list extended LAB-UDP-ANTISPOOF
 permit udp 192.168.56.0 0.0.0.255 any
 deny udp any any log
!
interface GigabitEthernet0/0
 ip access-group LAB-UDP-ANTISPOOF in
```

Warn: this is access-affecting; confirm the permitted subnet matches the lab or you will drop legitimate traffic, including DNS. Rollback: `no ip access-group LAB-UDP-ANTISPOOF in`. Verify with `show access-lists` and a controlled test from an allowed host.

## 10. Engineering depth and current practice

The structural fix for UDP reflection is source-address validation across the Internet. BCP 38 (RFC 2827) and its multihomed update (RFC 3704) have existed for decades, yet deployment remains incomplete, which is why amplification attacks persist. Operators of UDP services increasingly deploy response rate limiting and disable legacy features, while networks use unicast reverse-path forwarding to drop spoofed packets automatically. At the victim, the challenge is that legitimate UDP replies and attack replies look identical at the packet level; defence therefore relies on volume, source distribution, and whether a matching request was sent. This is a fundamental limitation of a connectionless transport, not a configuration mistake.

## 11. Related notes

- [[UDP]] — protocol fundamentals in the fundamentals domain.
- [[IP-Spoofing]] — source-address forgery.
- [[DNS-Amplification]], [[NTP-Amplification]] — specific amplification attacks.
- [[UDP-Flood]] — direct UDP flooding.
- [[Reflection-Attacks]], [[Amplification-Attacks]] — general mechanisms.
- [[DDoS-Mitigation]] — defence architecture.

## References

- [RFC 768: User Datagram Protocol](https://www.rfc-editor.org/rfc/rfc768) — IETF, 1980. Accessed 2026-11-23.
- [RFC 2827: Network Ingress Filtering](https://www.rfc-editor.org/rfc/rfc2827) — IETF, 2000. Accessed 2026-11-23.
- [RFC 3704: Ingress Filtering for Multihomed Networks](https://www.rfc-editor.org/rfc/rfc3704) — IETF, 2004. Accessed 2026-11-23.
- [RFC 1035: Domain Names - Implementation and Specification](https://www.rfc-editor.org/rfc/rfc1035) — IETF, 1987. Accessed 2026-11-23.
- [RFC 5905: Network Time Protocol Version 4](https://www.rfc-editor.org/rfc/rfc5905) — IETF, 2010. Accessed 2026-11-23.
- [Cisco IOS Security Configuration Guide](https://www.cisco.com/) — Cisco Systems, current. Accessed 2026-11-23.
