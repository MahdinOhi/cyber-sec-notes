---
title: Connection Exhaustion
aliases:
  - TCP Backlog Exhaustion
  - Half-Open Queue Attack
  - SYN Queue Exhaustion
tags:
  - network-security
  - denial-of-service
  - tcp
  - state-tables
type: attack-technique
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# Connection Exhaustion

> [!info]+ Key idea
>
> Connection exhaustion fills the queues a server uses to track TCP connections before they are established. By sending handshakes that never finish, an attacker keeps the half-open queue full so that legitimate connection attempts are dropped. SYN cookies are the classic defence because they avoid allocating state until the handshake completes.

## 1. Definition and relationship to SYN flooding

TCP requires a three-way handshake before an application can accept data: SYN, SYN-ACK, ACK. A server that receives a SYN must remember enough information to match the later ACK. That memory lives in a half-open queue (often called the SYN queue or request queue). When the queue is full, new SYNs are dropped.

Connection exhaustion is the general name for filling those queues. [[SYN-Flood]] is the most common way to do it. This note concentrates on the queue mechanics, the state transitions, and the defensive options; refer to [[SYN-Flood]] for the broader flood context and [[TCP-Three-Way-Handshake]] in the fundamentals domain for the handshake itself.

> [!warning+] Authorised use only
>
> Everything here is analysis and defence. Do not generate handshake floods against any system you do not own. Use prepared packet captures or an isolated lab network with private addresses.

## 2. TCP header fields involved

The TCP header is defined in RFC 793. No fields below are invented.

| Field | Size | Role in connection exhaustion |
|---|---|---|
| Source Port | 16 bits | With the source address, identifies the remote endpoint |
| Destination Port | 16 bits | Selects the listening service and therefore its queue |
| Sequence Number | 32 bits | SYN carries the initial sequence number; SYN cookies encode state here |
| Acknowledgment Number | 32 bits | Carried in SYN-ACK and the final ACK; validated by SYN cookies |
| Data Offset | 4 bits | Header length; options such as MSS and timestamps live beyond it |
| Flags | 6 bits plus | SYN begins a handshake; ACK completes it; RST tears down state |
| Window | 16 bits | Receive window; affects buffering decisions |
| Checksum | 16 bits | Verifies the segment; forged packets must compute it correctly |
| Urgent Pointer | 16 bits | Rarely relevant here |
| Options | variable | MSS, window scale, timestamps, SACK; copied into the SYN cookie |

The attacker controls the source address, source port, and initial sequence number. The defender uses the sequence number and the options to reconstruct state without storing it early.

## 3. Normal flow and state transitions

```mermaid
stateDiagram-v2
    [*] --> LISTEN: application listens
    LISTEN --> SYN_RECEIVED: receive SYN, allocate half-open entry
    SYN_RECEIVED --> SYN_RECEIVED: retransmit SYN-ACK on timeout
    SYN_RECEIVED --> ESTABLISHED: receive final ACK
    SYN_RECEIVED --> CLOSED: timeout or RST
    ESTABLISHED --> CLOSED: FIN or RST
    LISTEN --> LISTEN: drop SYN if queue full
```

Under normal conditions, a SYN creates an entry in the half-open queue, a SYN-ACK is sent, and the final ACK quickly moves the connection to the established queue where the application accepts it. Entries are short-lived. Under attack, the final ACK never comes, so entries linger until a timeout expires. The queue fills and the `LISTEN -> drop SYN if queue full` path becomes the norm.

A second queue also matters. Once the handshake completes, the connection waits in an accept queue until the application calls `accept()`. If the application is slow, that queue fills too. An attacker can therefore exhaust either queue: half-open entries by never sending the final ACK, or accept-queue entries by completing handshakes but never sending application data.

## 4. Abnormal flow and mechanism

The attack sequence is simple:

1. The attacker sends many SYN segments, often with forged source addresses (see [[IP-Spoofing]]).
2. The server replies with SYN-ACK and allocates a half-open entry.
3. No final ACK arrives. In some variants the forged source causes the SYN-ACK to go to an unrelated host.
4. The half-open queue fills; the server drops further SYNs, including legitimate ones.

Because the attacker sends only one small packet per connection attempt, the bandwidth cost is low. The damage comes from the lifetime of the state entry, not the bytes sent. This is the protocol-attack class described in [[DoS-Fundamentals]].

## 5. Illustrative capacity calculations

All numbers are invented lab examples.

### 5.1 Half-open queue capacity

```text
net.ipv4.tcp_max_syn_backlog = 512
SYN-ACK retransmissions (tcp_synack_retries = 5) take about:
  1 + 2 + 4 + 8 + 16 + 32 ~= 63 seconds before the entry is discarded

Sustainable SYN rate before the queue fills = 512 / 63 ~= 8 SYNs/second
An attacker sending 500 SYNs/second fills the queue in about 1 second.
```

### 5.2 Accept queue

```text
Application listen backlog = 128
If the application accepts 20 connections/second, the accept queue drains at 20/s.
An attacker completing 200 handshakes/second fills it in about 0.7 seconds.
```

### 5.3 Bandwidth needed

```text
One SYN segment ~= 60 bytes on the wire.
500 SYNs/second x 60 bytes x 8 bits = 240,000 bps = 0.24 Mbps
```

A quarter of a megabit per second can deny service to a server with a 512-entry queue. This is why protocol attacks are measured in packets per second, not bandwidth.

## 6. Weaknesses exploited

- Servers allocate state before verifying that the initiator can complete the handshake.
- Forged source addresses prevent the SYN-ACK from reaching the real initiator, so no ACK can ever return.
- Queue sizes are small compared with the rate at which packets can be generated.
- Timeouts are long relative to attack rates.

## 7. Impact

- Legitimate users cannot establish new connections; existing sessions may continue.
- Servers spend CPU retransmitting SYN-ACKs to unreachable addresses.
- Upstream firewalls and load balancers may exhaust their own session tables while trying to track the flood ([[Resource-Exhaustion]]).
- Monitoring can be misleading: established connection counts may look normal while the half-open queue is full.

## 8. Detection

| Signal | Where observed | Meaning |
|---|---|---|
| SYN-only segments far above baseline | Packet capture, IDS | Possible handshake abuse |
| Ratio of SYNs to SYN-ACKs and final ACKs | Flow monitoring | A large SYN-to-ACK imbalance means unfinished handshakes |
| `Recv-Q` near backlog maximum on a listening socket | `ss -lnt` | Accept or SYN queue filling |
| `ListenDrops` counter increasing | `nstat` | Kernel is dropping incoming SYNs |
| Many SYN-ACKs retransmitted | Server logs | Sources are not completing the handshake |

Read-only lab checks:

```bash
ss -lnt
nstat -az TcpExtListenDrops TcpExtTCPReqQFullDrop
sysctl net.ipv4.tcp_max_syn_backlog net.ipv4.tcp_synack_retries net.ipv4.tcp_syncookies
```

Purpose: show listening socket queues, count dropped connection requests, and display SYN backlog and SYN-cookie settings. Privileges: read-only. Expected output: queue values and counters; a non-zero and rising drop counter is the key sign. Possible error: on some systems the counter names differ; list all counters with `nstat -az | grep -i syn`. Verify by comparing before and after a controlled lab test.

Suricata rule concept for a high SYN rate from one source:

```text
alert tcp any any -> $HOME_NET any (msg:"LAB Possible SYN flood"; flags:S; threshold: type both, track by_src, count 100, seconds 1; sid:900001; rev:1;)
```

`flags:S` matches SYN without ACK. `threshold` fires once the count is exceeded. Limitation: distributed attacks need cross-source aggregation, so use this as one input to a broader detection pipeline ([[DDoS-Detection]]).

## 9. Prevention and mitigation

### 9.1 SYN cookies

With SYN cookies, the server does not allocate a half-open entry. Instead it encodes the necessary information — source and destination addresses and ports, sequence number, timestamp, and MSS — into the initial sequence number of the SYN-ACK. When the final ACK returns, the server validates the acknowledgment number and reconstructs the entry. RFC 4987 describes this and other mitigations.

Enable in a lab Linux VM:

```bash
sudo sysctl -w net.ipv4.tcp_syncookies=1
```

Purpose: enable SYN cookies. Privileges: root. Expected output: `net.ipv4.tcp_syncookies = 1`. Trade-off: cookies limit the options that can be encoded, so some TCP extensions (for example certain SACK scenarios) may be less effective; modern Linux implementations handle common options well. Verify by reading the sysctl value and, in a lab, observing that the queue does not fill under a controlled SYN load. Make persistent in `/etc/sysctl.conf` only after testing.

### 9.2 Other controls

- Increase the SYN backlog, with the understanding that larger queues consume more memory.
- Reduce SYN-ACK retries so entries expire sooner.
- Use a SYN proxy or firewall that completes the handshake before forwarding to the server.
- Apply rate limiting and source validation. Illustrative Cisco IOS setting to shorten the SYN wait time in a lab:

```cisco
ip tcp synwait-time 10
```

Purpose: reduce how long the router considers a half-open session active, from the default (commonly 30 seconds) to 10 seconds in the lab. Privileges: privileged EXEC/configuration mode. Warn: too short a value can break legitimate connections over slow links; take a snapshot and revert with `no ip tcp synwait-time`. Verify with `show running-config | include synwait`.

- Filter forged source addresses with ingress filtering (RFC 2827); this also breaks reflection attacks.
- Use upstream scrubbing and Anycast for large floods ([[DDoS-Mitigation]]).

## 10. Engineering depth and limitations

SYN cookies are effective but not a complete answer. They protect the server's queue, not its CPU or the network link; a sufficiently large flood still saturates bandwidth and interrupts. SYN proxies add a device that must itself track state, moving the bottleneck rather than removing it. Some load balancers implement their own handshake validation, which must be sized for the same attack rate. Stateless filtering at the network edge is cheap but cannot distinguish legitimate retried connections from attack traffic. In practice, defenders combine SYN cookies, rate limits, anti-spoofing, and upstream capacity, and they measure success by whether legitimate connection setup time and success rate stay within service objectives during an incident.

## 11. Related notes

- [[SYN-Flood]] — the flood attack that typically causes this condition.
- [[Resource-Exhaustion]] — the broader host-resource view.
- [[IP-Spoofing]] — forged sources that prevent handshake completion.
- [[TCP]] and [[TCP-Three-Way-Handshake]] — fundamentals domain background.
- [[DDoS-Detection]], [[DDoS-Mitigation]].

## References

- [RFC 793: Transmission Control Protocol](https://www.rfc-editor.org/rfc/rfc793) — IETF, 1981. Accessed 2026-11-23.
- [RFC 4987: TCP SYN Flooding Attacks and Common Mitigations](https://www.rfc-editor.org/rfc/rfc4987) — IETF, 2007. Accessed 2026-11-23.
- [RFC 2827: Network Ingress Filtering](https://www.rfc-editor.org/rfc/rfc2827) — IETF, 2000. Accessed 2026-11-23.
- [Linux `tcp(7)` manual page](https://man7.org/linux/man-pages/man7/tcp.7.html) — Linux man-pages project, current. Accessed 2026-11-23.
- [Linux `ss(8)` manual page](https://man7.org/linux/man-pages/man8/ss.8.html) — Linux man-pages project, current. Accessed 2026-11-23.
- [Cisco IOS Security Configuration Guide](https://www.cisco.com/) — Cisco Systems, current. Accessed 2026-11-23.
