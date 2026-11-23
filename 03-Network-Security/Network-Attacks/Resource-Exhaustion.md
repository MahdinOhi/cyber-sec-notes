---
title: Resource Exhaustion Attacks
aliases:
  - State Table Exhaustion
  - Memory Exhaustion Attack
  - CPU Exhaustion Attack
tags:
  - network-security
  - denial-of-service
  - state-tables
  - host-security
type: attack-technique
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# Resource Exhaustion Attacks

> [!info]+ Key idea
>
> A resource-exhaustion attack fills a finite resource — CPU, memory, socket descriptors, or a firewall and NAT state table — so the system can no longer accept legitimate work. The limiting resource is often inside a device rather than on the network link, which is why small volumes of carefully chosen packets can be damaging.

## 1. Definition and scope

Denial of service is always about resources, but the term resource-exhaustion attack is used when the bottleneck is a host or device resource rather than raw bandwidth. Examples include a firewall whose connection-tracking table is full, a web server whose memory is consumed by half-finished requests, and a router whose control-plane CPU is busy processing malformed packets.

This note complements [[Connection-Exhaustion]], which focuses specifically on the TCP handshake queues, and [[DoS-Fundamentals]], which introduces the three attack classes. [[Application-Level-DoS]] covers the application-specific version of the same problem.

## 2. Resources and their limits

```mermaid
flowchart TB
    PKT["Incoming packets"] --> NIC["NIC / interrupt handling"]
    NIC --> CPU["CPU: parsing, checksums, crypto"]
    NIC --> ST["State tables: conntrack, NAT, sessions"]
    ST --> MEM["Memory: buffers, reassembly, state"]
    ST --> SOCK["Socket table: file descriptors"]
    CPU --> APP["Application workers and threads"]
    APP --> DB["Database connections"]
    ST -.->|"full"| DROP["New connections dropped"]
    MEM -.->|"full"| OOM["OOM killer / allocation failures"]
    SOCK -.->|"full"| EMFILE["Too many open files"]
```

Every arrow is a potential bottleneck. An attack does not need to break the protocol; it only needs to drive one of these boxes past its limit.

| Resource | Typical limit | Consumed by | Symptom when full |
|---|---|---|---|
| CPU | cores x time | Interrupt storms, deep inspection, regex, encryption | High load, latency, timeouts |
| Memory | RAM available | Buffers, reassembly tables, per-connection state | Swapping, allocation failures, OOM killer |
| Socket table | file descriptor limit | Open connections and half-open requests | "Too many open files", refused connections |
| Firewall conntrack | `nf_conntrack_max` entries | Every tracked flow | New flows dropped, log warnings |
| NAT table | platform-specific | Outbound translated sessions | New outbound connections fail |
| Application workers | thread/process pool | Slow requests | Requests queue and then fail |

## 3. Packet fields relevant to resource attacks

These are standard fields from RFC 791, RFC 793, RFC 768, and RFC 8200; no fields are invented here.

| Field | Protocol | How it drives resource use |
|---|---|---|
| Source Address, Destination Address | IPv4/IPv6 | Many unique pairs create many state entries |
| Identification, Flags, Fragment Offset | IPv4 | Fragmented traffic forces reassembly buffers |
| Fragment Offset, M flag, Identification | IPv6 fragment header | Same effect in IPv6; see [[Fragmentation-Based-Attacks]] |
| Flags (SYN, FIN, RST, PSH) | TCP | SYN-heavy traffic creates half-open state |
| Window | TCP | Large windows affect buffering and memory |
| Source Port, Destination Port | TCP/UDP | Many distinct ports multiply flow-table entries |
| Payload length | UDP | Large payloads fill buffers; small payloads raise pps load |

## 4. Normal versus abnormal behaviour

Normally, flows are created and removed at roughly the same rate. A state table holds a few thousand entries, each with a timeout that expires it when the flow ends. Under attack, creation greatly exceeds removal. Entries accumulate, the table fills, and the device either drops all new entries (denying legitimate users) or, in some implementations, fails open and stops tracking — which is itself a security problem because security policy may no longer be enforced.

The abnormal pattern is visible in counters: a sharp rise in new sessions per second, a high ratio of half-open or short-lived flows, and a state-table occupancy curve that climbs and stays near its maximum.

## 5. Illustrative calculations

All numbers are invented lab examples.

### 5.1 Connection-tracking table

```text
nf_conntrack_max = 262,144 entries
Default established timeout = 3600 s; but attack flows are short or half-open.
Assume each attack flow occupies an entry for 60 s before timeout.

Sustainable new-flow rate = 262,144 / 60 ~ 4,369 flows/s
An attacker generating 10,000 new flows/s fills the table in ~26 s.
```

### 5.2 Memory per state entry

```text
Assume 300 bytes of kernel memory per tracked connection.
262,144 entries x 300 bytes ~= 78.6 MB
If the device has 512 MB RAM and other services use 350 MB,
the table alone pushes the system into memory pressure.
```

### 5.3 CPU cost per packet

```text
At 500,000 pps with 2 microseconds of CPU per packet:
CPU time = 500,000 x 0.000002 s = 1.0 CPU-second per second
On a 2-core device, half the total CPU is consumed by packet processing alone.
Adding expensive inspection (for example deep packet inspection at 10 us/packet)
would need 5 CPU-seconds per second and saturate the device.
```

### 5.4 Socket descriptors

```text
Process file-descriptor limit (ulimit -n) = 1024
Already used: 100 sockets for normal service
Available for clients: 924
If each half-open connection holds a descriptor for 60 s,
sustainable rate = 924 / 60 ~ 15 new connections/s before refusal.
```

## 6. Weaknesses exploited

- State is allocated before a flow is proven legitimate, especially during the TCP handshake.
- Timeouts are long relative to the rate at which an attacker can create flows.
- Deep inspection and cryptography cost CPU per packet, so packetrate floods amplify cost.
- Resource limits are often set for normal load with little headroom for attack.

## 7. Impact

- New legitimate connections refused or dropped.
- Existing services slowed or killed by the operating system's out-of-memory mechanism.
- Security controls that fail open when their tables fill, silently removing protection.
- Cascading failure when one exhausted device is a dependency of other services.

## 8. Detection

Watch resource utilisation as a first-class security signal, not just traffic volume.

- Linux: `sysctl net.netfilter.nf_conntrack_count` and `net.netfilter.nf_conntrack_max`, `ss -s` for socket summaries, `nstat -az` for counters, `top` or `htop` for CPU and memory.
- Cisco IOS: `show processes cpu history`, `show memory statistics`, and platform-specific `show platform` commands for hardware table usage.
- Application: thread-pool utilisation, request queue depth, and database connection-pool usage.

Example Linux commands in an authorised lab (read-only checks first):

```bash
sysctl net.netfilter.nf_conntrack_max net.netfilter.nf_conntrack_count
ss -s
nstat -az TcpExtListenDrops TcpExtTCPReqQFullDrop
```

Purpose: display the connection-tracking limit and current count, socket summary, and counters for dropped connection requests. Privileges: read-only checks need no special rights; loading the `nf_conntrack` module may need root. Expected output: numeric values such as `262144` and a socket summary. Possible error: `ss` may not be installed; install `iproute2`. Verify by comparing the count with the maximum during a controlled lab test.

A Suricata rule concept for high connection attempts from one source:

```text
alert tcp any any -> $HOME_NET any (msg:"LAB High new-connection rate"; flags:S; threshold: type both, track by_src, count 80, seconds 1; sid:900050; rev:1;)
```

This alerts on more than 80 SYN-only segments per second from one source. It is a signal, not proof; distributed attacks require aggregation across sources, which is why flow-level detection in [[DDoS-Detection]] matters.

## 9. Prevention and mitigation

- Tune table sizes with headroom, while remembering that larger tables consume more memory. Illustrative Linux settings:

```bash
sudo sysctl -w net.netfilter.nf_conntrack_max=524288
sudo sysctl -w net.ipv4.tcp_syncookies=1
```

These double the lab conntrack table and enable SYN cookies. They are access-relevant only in the sense that they change resource use; apply to a lab VM, measure memory, and make changes persistent in `/etc/sysctl.conf` only after testing. Verify with `sysctl net.netfilter.nf_conntrack_max`.

- Reduce per-flow cost with early filtering: drop traffic that can never be legitimate before it reaches expensive inspection. Example Cisco ACL applied in a lab, permitting only expected lab ranges and logging the rest:

```cisco
ip access-list extended LAB-FILTER
 permit ip 192.168.56.0 0.0.0.255 any
 deny ip any any log
!
interface GigabitEthernet0/0
 ip access-group LAB-FILTER in
```

Warn: this is access-affecting and can cut off management traffic; take a snapshot and know the rollback (`no ip access-group LAB-FILTER in`). Verify with `show access-lists` hit counts.

- Protect the handshake with SYN cookies and SYN proxy ([[Connection-Exhaustion]]).
- Bound application work with per-user limits, timeouts, and connection caps.
- Use rate limiting and upstream scrubbing for large floods ([[DDoS-Mitigation]]).
- Make critical tables fail closed where possible: if a firewall can no longer track state, it should not silently pass all traffic.

## 10. Engineering depth and trade-offs

The central trade-off is that limits protect a system but also define its capacity. Raising `nf_conntrack_max` allows more legitimate flows but increases memory use and lookup time. Lowering timeouts frees entries faster but can break long-lived legitimate sessions. SYN proxy offloads handshake validation but adds latency and becomes a bottleneck itself under heavy load. Hardware forwarding is faster than software but has fixed table sizes that cannot be expanded. Enterprise designs therefore combine several layers: edge filtering to reduce volume, stateful firewalls sized for expected peak plus a safety margin, and monitoring that alerts well before a table is full. Automation can raise limits or divert traffic, but only if the operator has tested the change.

## 11. Related notes

- [[Connection-Exhaustion]] — the TCP-specific form of state exhaustion.
- [[Fragmentation-Based-Attacks]] — reassembly buffers as a memory target.
- [[Application-Level-DoS]] — expensive requests consuming application resources.
- [[DoS-Fundamentals]] — the classification this attack belongs to.
- [[SYN-Flood]] — the best-known state-exhaustion attack.
- [[DDoS-Detection]], [[DDoS-Mitigation]].

## References

- [RFC 4987: TCP SYN Flooding Attacks and Common Mitigations](https://www.rfc-editor.org/rfc/rfc4987) — IETF, 2007. Accessed 2026-11-23.
- [RFC 791: Internet Protocol](https://www.rfc-editor.org/rfc/rfc791) — IETF, 1981. Accessed 2026-11-23.
- [Linux `proc(5)` manual page: /proc/sys/net/netfilter](https://man7.org/linux/man-pages/man5/proc.5.html) — Linux man-pages project, current. Accessed 2026-11-23.
- [Linux `ss(8)` manual page](https://man7.org/linux/man-pages/man8/ss.8.html) — Linux man-pages project, current. Accessed 2026-11-23.
- [Cisco IOS Security Configuration Guide](https://www.cisco.com/) — Cisco Systems, current. Accessed 2026-11-23.
- [NIST SP 800-41 Rev. 1: Guidelines on Firewalls and Firewall Policy](https://doi.org/10.6028/NIST.SP.800-41r1) — NIST, 2009. Accessed 2026-11-23.
