---
title: NTP Amplification
aliases:
  - NTP Monlist Amplification
  - Monlist Attack
  - NTP Reflection Flood
tags:
  - network-security
  - denial-of-service
  - ntp
  - amplification
type: attack-technique
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# NTP Amplification

> [!info]+ Key idea
>
> Old versions of the Network Time Protocol daemon answered a small private-mode command called monlist with a large list of recent clients. An attacker could forge the victim's source address in that command and make the time server send the large reply to the victim, producing an amplification factor of tens of times. Modern software has removed or disabled this behaviour, but the incident remains the clearest example of amplification.

## 1. Background and current status

The Network Time Protocol (NTP) synchronises clocks over UDP port 123. RFC 5905 defines NTP version 4. Some ntpd implementations historically supported a private mode 7 command, used by the `ntpdc` management tool, called `monlist` (also written `MON_GETLIST`). It returned the addresses of up to 100 hosts that had recently contacted the server. Because one short request produced a reply of several thousand bytes, attackers used open NTP servers as reflectors in large denial-of-service campaigns around 2013–2014.

The weakness was catalogued as CVE-2013-5211. The fix in the reference implementation (ntpd 4.2.7p26 and later) removed the monlist facility or disabled the `monitor` functionality by default. Current NTP software, including chrony, does not provide monlist in the same way. The historical attack is therefore mostly of academic and defensive interest today, but it is still worth understanding because:

- Old, unpatched appliances and routers may still run vulnerable ntpd versions.
- The same amplification pattern applies to other UDP services, notably DNS ([[DNS-Amplification]]).
- Clock synchronization remains a critical service whose loss or manipulation has consequences.

> [!warning+] Authorised use only
>
> Never query third-party time servers for testing. If you demonstrate monlist behaviour, use a deliberately old, isolated lab VM with no Internet route, or a prepared packet capture. Do not expose NTP mode 7 on any production system.

## 2. Protocol background: NTP packet fields

The standard NTP packet (RFC 5905) has the following fields. Mode 7 is a private, implementation-specific mode used by management tools such as `ntpdc`; it is not part of the standard time-synchronisation modes in RFC 5905, which is why vulnerable implementations reacted to it in unexpected ways.

| Field | Size | Meaning | Relevance here |
|---|---|---|---|
| LI (Leap Indicator) | 2 bits | Warning about leap seconds | Ignored by the attack |
| VN (Version Number) | 3 bits | NTP version, e.g. 4 | Attack requests used a version the server accepted |
| Mode | 3 bits | 1 symmetric active, 2 symmetric passive, 3 client, 4 server, 7 private | Mode 7 selects management commands such as monlist |
| Stratum | 8 bits | Distance from a reference clock | Larger replies include server data |
| Poll | 8 bits | Poll interval exponent | Not central to amplification |
| Precision | 8 bits | Clock precision | Not central to amplification |
| Root Delay | 32 bits | Total delay to reference | Part of normal server data |
| Root Dispersion | 32 bits | Maximum error estimate | Part of normal server data |
| Reference ID | 32 bits | Reference clock identifier | Part of normal server data |
| Reference Timestamp | 64 bits | Time of last clock update | Part of normal server data |
| Originate / Receive / Transmit Timestamps | 64 bits each | Timing values for synchronisation | Fill the packet, increasing reply size |
| Authenticator | optional | Key ID and message digest | Present only when authentication is configured |

The monlist reply was not a standard NTP time packet. It was a mode 7 management response containing a sequence of 32-byte records, one per recent client, up to 100 records. That is the source of the large response size.

## 3. Normal versus abnormal flow

```mermaid
sequenceDiagram
    participant C as Legitimate NTP client
    participant S as Lab NTP server
    participant B as Attacker bot
    participant V as Victim
    C->>S: Client mode request (source = C, ~48 bytes)
    S-->>C: Server mode reply (~48 bytes)
    Note over C,S: Balanced time synchronisation
    B->>S: Mode 7 monlist request, forged source = V (~40-68 bytes)
    Note over S: Server believes V requested the list
    S-->>V: Monlist reply with up to 100 records (~4000+ bytes)
    B->>S: Second forged monlist request
    S-->>V: Second large reply
```

The upper exchange is the intended use: a small request and a similarly small reply between the same two machines. The lower exchange breaks both assumptions: the request is a management command rather than a time query, and the source address is forged so the large reply lands on the victim.

## 4. Mechanism and ratio calculation

The attack chain:

1. An attacker finds an NTP server that answers mode 7 monlist requests from anyone.
2. A bot sends a monlist request with the IP source address set to the victim (see [[IP-Spoofing]]).
3. The server sends the large list of recent clients to the victim.
4. Many bots and many servers multiply the effect.

Illustrative calculation using invented lab numbers:

```text
Monlist request: 68 bytes (header with mode 7 and authentication fields)
Monlist reply:   100 records x 32 bytes + header ~ 80 bytes = 3280 bytes
Amplification ratio = 3280 / 68 ~ 48x

A bot sending 2 Mbps of 68-byte requests:
  request rate = 2,000,000 / (68 x 8) ~ 3676 requests/s
  bytes at victim = 3676 x 3280 ~ 12,057,280 bytes/s ~ 96 Mbps

30 bots -> ~2.9 Gbps at the victim (ignoring overhead)
Victim link = 1 Gbps -> saturated
```

If a smaller request of 40 bytes were used with the same reply size, the ratio would be 3280 / 40 = 82x. The exact numbers depend on implementation, which is why published reports quote a wide range; the method of dividing response bytes by request bytes is what matters. This is the same calculation used in [[DNS-Amplification]] and [[DoS-Fundamentals]].

## 5. Weaknesses exploited

- Mode 7 management commands were accepted from untrusted networks.
- The reply was much larger than the request, creating a high amplification ratio.
- UDP allowed the source address to be forged without a handshake.
- Network operators often permitted outbound UDP port 123 and inbound replies without anti-spoofing checks.

## 6. Impact

- Saturation of the victim's link and state tables, causing loss of service.
- Load on the abused time servers, which can affect real clients that rely on them.
- Timing disruption if the attack or a related manipulation prevents legitimate synchronisation, which matters for logs, certificates, and authentication systems that depend on accurate time.

## 7. Detection

- At a server you operate: look for mode 7 requests from addresses outside your management network, and for unusually large UDP/123 responses.
- At a victim: look for incoming UDP traffic with source port 123 that does not match any outgoing time request.
- In logs: ntpd query logs or firewall logs showing repeated management commands.
- At the network edge: anti-spoofing logs showing packets with impossible source addresses.

Wireshark display filters for a prepared capture:

```text
udp.port == 123                    // NTP traffic
ntp.mode == 7                      // private/mode 7 management packets
udp.length > 200                   // unusually large UDP/123 replies
```

Suricata rule concept for unusually large NTP responses. Normal time packets are roughly 48 bytes, so a packet above 256 bytes is suspicious:

```text
alert udp any any -> $HOME_NET 123 (msg:"LAB Possible NTP amplification response"; dsize:>256; sid:900040; rev:1;)
```

Purpose: alert on any UDP/123 packet larger than 256 bytes. `dsize` checks the payload size, which catches the large monlist-style reply without depending on a fragile byte pattern. Privileges: read access to the interface. Expected output: alerts with source and destination. Common error: some authenticated or extended NTP packets can be larger; validate against your own baseline. Mode 7 requests can also be detected by inspecting the mode nibble of byte 0 with a Wireshark filter, but the exact value depends on the version, so verify against the prepared capture rather than hard-coding a value.

## 8. Prevention and mitigation

- Upgrade NTP software and remove monlist support. For ntpd configurations that still expose the monitor facility, the directive `disable monitor` prevents monlist queries. Apply only on a lab server you control, back up `ntp.conf`, restart the service, and verify that a local query no longer returns a list.
- Restrict who may query the time server. Example `/etc/ntp.conf` restrictions for a lab network:

```text
restrict default kod nomodify notrap nopeer noquery
restrict 192.168.56.0 mask 255.255.255.0 nomodify notrap
server 192.168.56.1 iburst
```

`noquery` blocks management queries such as monlist from unspecified hosts; the second line allows time service from the lab range without allowing modification. Verify with `ntpq -p` from an authorised host and by confirming a management query from an unauthorised lab host fails.

- Apply anti-spoofing so forged packets cannot leave your network or enter from customers (RFC 2827).
- Rate-limit or filter UDP port 123 at the network edge where operationally acceptable. Cisco IOS example for a lab interface:

```cisco
ip access-list extended LAB-NTP-LIMIT
 permit udp 192.168.56.0 0.0.0.255 any eq 123
 deny udp any any eq 123 log
!
interface GigabitEthernet0/1
 ip access-group LAB-NTP-LIMIT in
```

Warn: this is access-affecting; a wrong subnet will break legitimate time synchronisation, and time sync failures can break authentication. Rollback: `no ip access-group LAB-NTP-LIMIT in`. Verify with `show access-lists` and a time query from an allowed host.

- Protect potential victims with the general DDoS defences in [[DDoS-Mitigation]]: upstream filtering, Anycast, and sufficient capacity.

## 9. Engineering depth and lessons

The monlist incident demonstrates a durable principle: any UDP service that answers unauthenticated requests with a larger reply is a potential amplifier. Modern mitigations include disabling management modes, authenticating time with mechanisms such as Network Time Security (RFC 9175), and deploying anti-spoofing at scale. Another lesson is that clock security is security infrastructure: inaccurate time corrupts log timelines, certificate validation, and token systems. Time sources should be redundant, authenticated where possible, and monitored. When comparing NTP to DNS amplification, note that DNS remains a live problem because recursion is widely needed, while monlist was a feature almost nobody needed — making its removal straightforward.

## 10. Related notes

- [[DNS-Amplification]] — the still-common UDP amplification attack.
- [[Amplification-Attacks]], [[Reflection-Attacks]] — general mechanisms.
- [[IP-Spoofing]] — source-address forgery that makes reflection possible.
- [[NTP]] — protocol fundamentals in the fundamentals domain.
- [[Network-Time-Synchronization]] — deployment and time-security context.
- [[DDoS-Mitigation]] — victim-side defence.

## References

- [RFC 5905: Network Time Protocol Version 4: Protocol and Algorithms Specification](https://www.rfc-editor.org/rfc/rfc5905) — IETF, 2010. Accessed 2026-11-23.
- [RFC 9175: Network Time Security (NTS)](https://www.rfc-editor.org/rfc/rfc9175) — IETF, 2022. Accessed 2026-11-23.
- [CVE-2013-5211: NTP monlist amplification](https://nvd.nist.gov/vuln/detail/CVE-2013-5211) — NIST National Vulnerability Database, 2013. Accessed 2026-11-23.
- [RFC 2827: Network Ingress Filtering](https://www.rfc-editor.org/rfc/rfc2827) — IETF, 2000. Accessed 2026-11-23.
- [NTP: Network Time Protocol project documentation](https://www.ntp.org/documentation/) — Network Time Foundation, current. Accessed 2026-11-23.
- [CISA Secure by Design](https://www.cisa.gov/securebydesign) — CISA, current. Accessed 2026-11-23.
