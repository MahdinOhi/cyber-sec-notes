---
title: Network Time Protocol
aliases:
  - NTP
  - NTP Protocol
tags:
  - networking
  - application-layer
  - time-synchronization
  - protocol
status: completed
created: 2026-11-23
updated: 2026-11-23
---

# Network Time Protocol

> [!info]+ Key idea
>
> NTP synchronizes the clocks of computers over a network. It uses UDP port 123, organizes servers into strata relative to accurate reference clocks, and estimates the offset and delay of network paths to discipline the local clock. Accurate time is essential for logs, authentication, and forensics.

## Introduction and purpose

Computer clocks drift. A quartz oscillator may gain or lose seconds per day, and a reboot or a dead battery can reset a clock entirely. That would be harmless if every machine agreed on the wrong time, but security and troubleshooting depend on consistent timestamps.

The Network Time Protocol (NTP) distributes accurate time from reference clocks to computers across the internet and local networks. It is one of the oldest internet protocols, and the current version, NTPv4, is specified in RFC 5905 (2010). NTP runs at the application layer (Layer 7) over [[UDP]] port 123.

NTP is designed to be robust: it can tolerate network delay, loss, and even some faulty or malicious servers by comparing multiple sources and selecting the best ones. Accuracy ranges from milliseconds over the public internet to tens of microseconds on fast local networks with good hardware.

> [!note]+ Why UDP
>
> NTP uses a fixed, small request/reply exchange. TCP's retransmissions would add variable delay and make the timestamp measurement less accurate, so UDP is the better fit. This is the same reasoning behind DNS and many real-time protocols (see [[TCP-vs-UDP]]).

## Stratum hierarchy

NTP organizes time sources into levels called strata:

- Stratum 0: reference clocks themselves, such as GPS receivers, atomic clocks, or radio clocks. These are not NTP servers on the network; they are devices directly connected to a computer.
- Stratum 1: servers directly synchronized to a stratum 0 reference clock. They are the most accurate NTP servers.
- Stratum 2: servers that synchronize to stratum 1 servers.
- Stratum 3 and higher: each level synchronized to the one above.

A higher stratum number means more hops from the reference clock and usually lower accuracy. Stratum 16 means unsynchronized. NTP prevents loops by preferring lower-stratum sources and by using algorithms that build a shortest-path tree from the reference clocks.

```mermaid
flowchart TD
    S0["Stratum 0: GPS / atomic reference clock"]
    S1["Stratum 1: primary NTP server"]
    S2A["Stratum 2: secondary server A"]
    S2B["Stratum 2: secondary server B"]
    S3["Stratum 3: client / downstream server"]
    S0 --> S1
    S1 --> S2A
    S1 --> S2B
    S2A --> S3
    S2B --> S3
```

The diagram shows time flowing downward from the reference clock. A client normally synchronizes with several servers at the same or nearby stratum, so it can compare them and discard outliers.

## Association modes

NTP defines several ways two hosts can relate (association modes):

- Client/server: a client sends a request to a server and receives a reply. The client synchronizes to the server, but not the other way around. Packet mode values are 3 (client) and 4 (server). This is the most common mode.
- Symmetric active/passive: two peers can synchronize to each other, providing redundancy. Used between servers that want to back each other up.
- Broadcast/multicast: a server sends time to multiple clients, useful when many clients need the same source on a local network.
- Manycast: a client discovers nearby servers dynamically by sending to a multicast address and accepting replies.

NTP can also use dynamic server discovery, so in many cases clients do not need a fixed server list.

## Timestamps and the synchronization algorithm

The basic NTP exchange uses four timestamps, which are at the heart of how offset and delay are computed:

- T1: the client's transmit timestamp (when the request leaves the client).
- T2: the server's receive timestamp (when the request arrives at the server).
- T3: the server's transmit timestamp (when the reply leaves the server).
- T4: the client's receive timestamp (when the reply arrives back).

```mermaid
sequenceDiagram
    participant C as Client
    participant S as Server
    C->>S: NTP request, T1 recorded
    Note over S: T2 = receive time, T3 = transmit time
    S->>C: NTP reply, contains T1, T2, T3
    Note over C: T4 = receive time
    Note over C: offset ≈ ((T2-T1)+(T3-T4))/2
    Note over C: delay ≈ (T4-T1)-(T3-T2)
```

From these four values, the client computes:

- Offset (theta): the estimated difference between the server's clock and the client's clock, approximately `((T2 - T1) + (T3 - T4)) / 2`.
- Round-trip delay (delta): approximately `(T4 - T1) - (T3 - T2)`.

The client repeats this exchange at increasing poll intervals (from 16 seconds up to about 36 hours in NTPv4). It feeds the samples through a clock filter, selection, cluster, and combine algorithms that discard bad sources (falsetickers), choose good ones (truechimers), and average the best results. The clock discipline algorithm then adjusts the local clock gradually, usually by speeding it up or slowing it down slightly rather than jumping the time, which avoids disrupting applications. Jumping is used only for large initial errors.

## NTP packet structure

An NTP packet is a UDP datagram with a 48-byte header followed by optional extension fields and an optional message authentication code. Important header fields:

| Field | Size | Purpose |
|---|---|---|
| LI (leap indicator) | 2 bits | Warns of an impending leap second or indicates an unsynchronized clock |
| VN (version number) | 3 bits | NTP version, normally 4 |
| Mode | 3 bits | Association/packet mode (client 3, server 4, symmetric 1/2, broadcast 5) |
| Stratum | 8 bits | Distance from the reference clock (1 to 15; 16 = unsynchronized) |
| Poll | 8 bits | Poll interval exponent, in seconds as 2^value |
| Precision | 8 bits | Clock precision exponent, in seconds as 2^value |
| Root delay | 32 bits | Total round-trip delay to the reference clock |
| Root dispersion | 32 bits | Accumulated error to the reference clock |
| Reference ID | 32 bits | Identifier of the reference clock or server |
| Reference timestamp | 64 bits | When the local clock was last set or corrected |
| Origin timestamp (T1) | 64 bits | Client's transmit time, echoed by the server |
| Receive timestamp (T2) | 64 bits | Server's receive time |
| Transmit timestamp (T3) | 64 bits | Server's transmit time |
| Key ID / digest | 32 / 128 bits | Optional authentication fields |

NTP timestamps are 64-bit values: a 32-bit seconds field and a 32-bit fraction field, counted from 1 January 1900. The seconds field wraps around in 2036 (era 0 to era 1), which implementations handle by interpreting timestamps relative to the current era.

> [!note]+ Simple NTP
>
> SNTP (Simple NTP, RFC 4330) is a simplified client subset of NTP. It uses the same packet format but omits the complex filtering and discipline algorithms. It is suitable for devices that only need to set their clock from a server. NTP servers can also be discovered automatically through DHCPv6 using RFC 5908.

## Why accurate time matters

- Logs and forensics: correlating events across firewalls, servers, and endpoint agents requires consistent timestamps. Without them, an investigator cannot reconstruct an attack timeline. See the cross-domain link to the Digital Forensics domain in the learning plan.
- Kerberos and authentication: Kerberos tickets have tight time windows (commonly five minutes). Clocks that are too far apart cause authentication failures. Certificate validation also depends on correct time, because certificates have validity dates.
- Distributed systems: databases, transaction logs, and backup systems rely on ordering and timestamps.
- Billing, scheduling, and compliance: many systems require trustworthy timestamps for records.

## Security implications

### Amplification

NTP servers that support certain queries can be abused for UDP amplification denial-of-service attacks. A small request with a forged source address can trigger a large response to the victim. The `monlist` feature in old ntpd versions was notoriously abused; modern implementations disable or restrict such commands. Defenses include upgrading NTP software, restricting who can query the server, disabling monitoring commands, and ingress filtering (BCP 38).

### Spoofing and time shifting

An attacker who can forge NTP replies, or who operates a rogue time server, can shift a victim's clock. Effects include breaking Kerberos authentication, making certificates appear valid or expired, and corrupting log timelines to hide an intrusion. NTPv4 supports symmetric key authentication and Autokey, but these are rarely deployed. Defenses include using multiple independent time sources, selecting servers with authentication where possible, monitoring for large time jumps, and using NTPsec or Chrony with hardened configurations.

### Hardening with NTPsec and Chrony

Chrony and NTPsec are modern implementations that replace or improve on the original ntpd. They offer better security posture (smaller codebases, fewer legacy features, improved default restrictions), faster synchronization, and better handling of intermittent connections. Hardening steps include:

```ini
# Illustrative Chrony configuration: restrict and authenticate
server time.example.com iburst
# Allow only local clients to query this instance
cmdport 0
# Use a dedicated, unprivileged user (done by the service unit in modern distros)
```

- Restrict query access to known clients (`restrict` in ntpd, `allow`/`deny` in Chrony).
- Disable monitoring and remote configuration features that are not needed.
- Use authenticated NTP where feasible, and monitor offset and stratum for anomalies.
- Keep the implementation patched and prefer NTPsec or Chrony over legacy ntpd.

> [!warning]+ Lab boundary
>
> Study amplification and spoofing using your own lab servers and captured traffic. Do not send forged NTP packets on shared networks.

## Inspecting NTP in Wireshark

```text
ntp
udp.port == 123
ntp.mode
ntp.stratum
ntp.refid
```

The `ntp` filter shows packets with their mode, stratum, and timestamps in the Info column. Expand the NTP section to see the four timestamps (Originate, Receive, Transmit and the destination timestamp Wireshark computes from capture time), which lets you verify the offset and delay formulas above. A normal client exchange shows a mode 3 request followed by a mode 4 response. See [[UDP]] for the transport used.

## Advantages and limitations

NTP is robust, widely supported, and tolerates lossy networks and imperfect servers. It can deliver high accuracy with good hardware and local servers. Its limitations are that accuracy depends on path symmetry and delay, security features are often not enabled, and public NTP servers can be abused for amplification if misconfigured.

## Real-world use cases

- Synchronizing servers, firewalls, and workstations to a common time source.
- Active Directory domains, where domain controllers are the time source for clients (Kerberos depends on this).
- Financial systems and logging infrastructure with strict timestamp requirements.
- IoT devices using SNTP or lightweight implementations.

## References

- [RFC 5905: Network Time Protocol Version 4 — Protocol and Algorithms Specification](https://www.rfc-editor.org/rfc/rfc5905)
- [RFC 4330: Simple Network Time Protocol (SNTP) Version 4](https://www.rfc-editor.org/rfc/rfc4330)
- [RFC 5908: Network Time Protocol (NTP) Server Option for DHCPv6](https://www.rfc-editor.org/rfc/rfc5908)
- [RFC 7384: Security Requirements of Time Protocols in Packet Switched Networks](https://www.rfc-editor.org/rfc/rfc7384)
- [RFC 7822: Network Time Protocol Version 4 (NTPv4) Extension Fields](https://www.rfc-editor.org/rfc/rfc7822)
- [Wireshark: NTP display filters](https://www.wireshark.org/docs/dfref/n/ntp.html)
- [Chrony documentation](https://chrony-project.org/documentation.html)
