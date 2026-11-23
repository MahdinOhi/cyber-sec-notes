---
title: TCP Attacks
aliases:
  - TCP State Attacks
  - TCP Reset Injection
  - TCP Sequence Prediction
tags:
  - network-security
  - tcp
  - session-security
  - protocol-attack
type: attack-technique
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# TCP Attacks

> [!info]+ Key idea
>
> TCP attacks abuse the protocol's state machine and its trust in sequence numbers and addresses. If an attacker can guess or predict sequence numbers and spoof a source address, they can inject segments such as a reset into an existing connection, disrupt it, or take over the session.

## 1. Scope and prerequisites

This note covers TCP-specific abuses: reset (RST) injection, sequence-number prediction, the relationship to session hijacking, and attacks on TCP states. Handshake-flooding is covered in [[SYN-Flood]] and [[Connection-Exhaustion]]; forged addresses in general are covered in [[IP-Spoofing]].

To inject a segment into a TCP connection, an attacker generally needs:

- The four-tuple: source address, source port, destination address, destination port.
- An acceptable sequence number that falls inside the receiver's current window.
- A path that lets the forged packet reach the victim (no anti-spoofing filter on the route).
- For blind off-path attacks, luck or predictability, because the attacker cannot see the sequence numbers directly.

An on-path attacker (one who can observe packets) has a much easier task; see [[Man-in-the-Middle-Attacks]].

> [!warning+] Authorised use only
>
> All discussion here is for understanding, detection, and defence. Never inject packets into connections on networks you do not own. Use prepared captures or an isolated lab with private addresses.

## 2. TCP header fields

The TCP header is defined in RFC 793. No fields below are invented.

| Field | Size | Role in these attacks |
|---|---|---|
| Source Port | 16 bits | Part of the four-tuple the attacker must guess |
| Destination Port | 16 bits | Identifies the target service |
| Sequence Number | 32 bits | Must be inside the receiver's window for injected data or RST to be accepted |
| Acknowledgment Number | 32 bits | Confirms received data; relevant to spoofed ACKs |
| Data Offset | 4 bits | Header length; indicates presence of options |
| Flags (URG, ACK, PSH, RST, SYN, FIN) | 6 bits | RST tears down a connection; SYN starts one; FIN closes gracefully |
| Window | 16 bits | Advertised receive window; scaled by the window-scale option; sets the guessing space |
| Checksum | 16 bits | Must be correct or the segment is discarded |
| Urgent Pointer | 16 bits | Used with URG; rarely relevant to these attacks |
| Options | variable | MSS, window scale, timestamps, SACK, and authentication (TCP-AO) |

## 3. Normal flow and state abuse

```mermaid
sequenceDiagram
    participant C as Client
    participant S as Server
    participant A as Off-path attacker
    C->>S: SYN (ISN = x)
    S-->>C: SYN-ACK (ISN = y, ACK = x+1)
    C->>S: ACK (ACK = y+1)
    Note over C,S: ESTABLISHED with sequence numbers x+1 and y+1
    A->>S: RST, spoofed source = C, guessed sequence number
    alt guessed sequence inside receive window
        S-->>S: Tear down connection
        Note over C,S: Legitimate traffic now fails
    else sequence outside window
        S-->>A: Challenge ACK (RFC 5961)
        Note over S: Connection survives
    end
```

Normally, sequence numbers advance with the bytes transmitted and only the two legitimate endpoints send acceptable segments. In an attack, a forged RST or data segment arrives with a guessed sequence number. If it lands inside the window, the receiver accepts it; an RST terminates the connection, and injected data can corrupt the stream.

### 3.1 RST injection

A reset immediately terminates a TCP connection. For an off-path attacker, success requires guessing a sequence number inside the receive window. RFC 5961 improved resilience: for a RST with a sequence number that is in window but not exactly the expected value, the receiver sends a challenge ACK rather than tearing down the connection. Only if the attacker can also see and answer the challenge (on-path) does the reset succeed.

Impact: dropped downloads, failed logins, disrupted BGP sessions, and interference with long-lived connections. TCP-based protocols without their own authentication are especially exposed.

### 3.2 Sequence prediction and session hijacking

Older operating systems generated initial sequence numbers (ISNs) predictably, sometimes increasing them by a constant per connection. An attacker who observed one connection could predict the ISN of the next and inject segments with an acceptable sequence number, effectively taking over the session. RFC 1948 mandates randomized ISN generation to make this impractical.

The relationship to [[Session-Hijacking]] is direct: sequence prediction is one technique for hijacking a TCP session, while RST injection is a denial-of-service variant. Both require the same four-tuple and acceptable sequence numbers; the difference is whether the attacker injects data to impersonate a user or a RST to break the connection.

### 3.3 TCP state abuse beyond SYN floods

- FIN or RST floods tear down or attempt to tear down many connections.
- ACK floods force the receiver to search for matching connections, consuming CPU.
- Spurious retransmissions and window updates can be used to probe whether a connection exists (a side channel).
- session desynchronisation: injecting data with valid sequence numbers but wrong content can shift the stream so legitimate peers can no longer communicate.

## 4. Illustrative guessing calculation

All numbers are invented lab examples.

```text
Sequence number space = 2^32 = 4,294,967,296
Receive window W = 65,535 bytes (no window scaling)
Probability one blind guess lands in window = 65,535 / 2^32 ~= 1 / 65,536
At 1,000 forged RSTs/second:
  expected time to success ~= 65,536 / 1,000 ~= 65 seconds

With window scaling making W = 1,048,576 bytes:
  probability ~= 1 / 4,096 -> expected ~= 4 seconds at 1,000/s
```

This is why large windows increase blind-injection risk, and why RFC 5961's challenge ACK (which requires the attacker to observe the response) matters: it turns a blind guess into an on-path requirement.

```text
Bandwidth for 1,000 RSTs/s at ~60 bytes each:
  1000 x 60 x 8 = 480,000 bps = 0.48 Mbps
```

Again, very little bandwidth is needed. These figures are illustrative; real success depends on implementation, timing, and whether the attacker is on-path.

## 5. Normal versus abnormal behaviour

Normal TCP traffic shows orderly sequence progression, ACKs that match sent data, and ends with FIN or a controlled RST. Abnormal signs include:

- RST segments whose sequence numbers do not match the expected value.
- Many RSTs from addresses that never participated in the connection.
- Repeated out-of-window segments and challenge ACKs in logs.
- Sudden disconnects of long-lived sessions followed by new connections from different addresses.
- Acknowledgment numbers that do not correspond to data sent.

## 6. Impact

- Abrupt loss of established sessions, including management sessions and routing protocol adjacencies.
- Corrupted data if injected segments are accepted.
- Service disruption with few packets, hard to distinguish from network instability.
- Erosion of trust in TCP-only authentication; applications must not rely solely on IP address and TCP state.

## 7. Detection

- Wireshark display filters on a prepared capture:

```text
tcp.flags.reset == 1                 // RST segments
tcp.flags.syn == 1 && tcp.flags.ack == 0  // SYNs
tcp.analysis.ack_lost_segment        // gaps suggesting injected or lost data
```

- IDS rules for RST floods or repeated RSTs from one source. Suricata concept:

```text
alert tcp any any -> $HOME_NET any (msg:"LAB Possible TCP RST flood"; flags:R; threshold: type both, track by_src, count 50, seconds 5; sid:900070; rev:1;)
```

`flags:R` matches RST segments; the threshold alerts on a high rate from one source. Privileges: read access to the interface. Expected output: alerts with source and destination. Common error: legitimate servers send RSTs for closed ports, so baseline normal RST rates. Verify with a prepared PCAP.

- Host and firewall logs showing connections dropped due to invalid sequence numbers or window checks.
- Correlation between disconnects and RST arrival from unexpected addresses.

## 8. Prevention and mitigation

- randomised initial sequence numbers (RFC 1948) — standard in modern operating systems.
- RFC 5961 challenge ACK behaviour for out-of-window RSTs and SYN cookies — verify these are enabled on the platform.
- TCP Authentication Option (TCP-AO, RFC 5925) or IPsec to authenticate segments cryptographically, especially for routing protocol sessions.
- Application-layer authentication and encryption (for example [[TLS]]) so that a hijacked TCP session cannot be used to send meaningful authenticated commands.
- Anti-spoofing filters (RFC 2827) so forged source addresses cannot travel across networks.
- Firewall state validation that drops segments not matching a known connection.
- Rate limits on RSTs and connection attempts, with care not to drop legitimate resets.

Illustrative Linux check and setting:

```bash
sudo sysctl -w net.ipv4.tcp_syncookies=1
sysctl net.ipv4.tcp_syncookies net.ipv4.tcp_timestamps
```

Purpose: confirm SYN cookies and timestamps are enabled; timestamps support RFC 7323 behaviour and PAWS, which helps with sequence validation. Privileges: root to change, none to read. Expected output: values of 1. Verify with `sysctl` and document the result.

Illustrative Cisco IOS protection for management sessions using TCP-AO where supported (concept only):

```cisco
key chain LAB-TCPAO
 key 1
  key-string Lab-Only-Password-123
!
interface Loopback0
 ip address 192.168.56.1 255.255.255.255
!
router bgp 65001
 neighbor 192.168.56.2 password Lab-Only-Password-123
```

Purpose: show the concept of authenticating a TCP-based session. The `neighbor ... password` line uses MD5 (RFC 2385); TCP-AO is preferred where supported because MD5 is aging. The key string is a lab-only dummy credential. Warn: mismatched keys break the session; test in a lab and have rollback commands ready. Verify with `show ip bgp neighbors`.

## 9. Engineering depth and current practice

Modern TCP stacks are far more robust than early ones: ISNs are randomised, challenge ACKs blunt blind resets, and timestamps and PAWS reject old or replayed segments. The residual risk is concentrated in long-lived, unauthenticated TCP sessions such as some routing and management protocols, which is why TCP-AO and IPsec are recommended for those. Defenders also treat RST patterns as a detection signal rather than relying only on prevention. Research continues into side channels that leak sequence information, so the safe design principle is to assume sequence numbers are not secret and authenticate at a higher layer.

## 10. Related notes

- [[SYN-Flood]], [[Connection-Exhaustion]] — handshake and state attacks.
- [[Session-Hijacking]] — the takeover technique that sequence prediction enables.
- [[IP-Spoofing]] — forged source addresses.
- [[Man-in-the-Middle-Attacks]] — on-path attackers bypass blind guessing.
- [[TCP]] and [[TCP-Three-Way-Handshake]] — fundamentals domain background.
- [[TLS]] — application-layer authentication that limits the value of hijacking.

## References

- [RFC 793: Transmission Control Protocol](https://www.rfc-editor.org/rfc/rfc793) — IETF, 1981. Accessed 2026-11-23.
- [RFC 1948: Defending Against Sequence Number Attacks](https://www.rfc-editor.org/rfc/rfc1948) — IETF, 1996. Accessed 2026-11-23.
- [RFC 5961: Improving TCP's Robustness to Blind In-Window Attacks](https://www.rfc-editor.org/rfc/rfc5961) — IETF, 2010. Accessed 2026-11-23.
- [RFC 5925: The TCP Authentication Option](https://www.rfc-editor.org/rfc/rfc5925) — IETF, 2010. Accessed 2026-11-23.
- [RFC 2385: Protection of BGP Sessions via the TCP MD5 Signature Option](https://www.rfc-editor.org/rfc/rfc2385) — IETF, 1998. Accessed 2026-11-23.
- [Cisco IOS Security Configuration Guide](https://www.cisco.com/) — Cisco Systems, current. Accessed 2026-11-23.
