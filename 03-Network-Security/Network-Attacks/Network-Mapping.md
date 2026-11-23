---
title: Network Mapping
aliases:
  - Network Mapping
  - Topology Discovery
  - Network Topology Mapping
tags:
  - network-security
  - reconnaissance
  - topology
  - tracing
type: technique
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# Network Mapping

> [!info]+ Key idea
>
> Network mapping turns scattered reconnaissance results into a picture of the target's topology: which hosts are alive, how they are grouped into subnets, where routers and firewalls sit, and how packets travel between zones. A good map shows both addresses and the paths between them.

> [!warning]+ Authorized use only
>
> Mapping must stay inside your own lab. Use only private ranges such as `192.168.56.0/24` and never trace or probe routes across public networks. Traceroute-style tools reveal router addresses that belong to other organizations; do not send probes beyond your lab boundary.

## What network mapping is

Network mapping is the process of discovering and documenting the structure of a network. It answers questions such as:

- Which IP ranges are in use?
- Which hosts are live, and what roles do they have?
- Where are the routers, firewalls, and switches?
- How many layer-3 hops reach a given host?
- Which subnets are trusted, and which are isolated?

The output is usually a diagram plus an inventory table. Mapping depends on earlier recon steps: [[Host-Discovery]] finds the hosts, [[Port-Scanning]] and [[Service-Enumeration]] identify their roles, [[OS-Fingerprinting]] guesses their platforms, and [[DNS-Enumeration]] and [[WHOIS-Information]] supply names and ownership. Mapping is the synthesis step described in [[Network-Reconnaissance]].

## Prerequisites

- IP routing and TTL, from [[IP]] and the Addressing-and-Routing notes in the fundamentals domain.
- ICMP behaviour, from [[ICMP]].
- Subnetting, from [[Subnetting-Fundamentals]].
- Basic understanding of routers and the OSI model, from [[OSI-Model]].

## Network layers and protocols

Mapping uses several layers:

- Layer 2: ARP reveals hosts on the local segment and MAC vendor prefixes hint at device types.
- Layer 3: IP TTL and ICMP Time Exceeded messages reveal router hops (traceroute).
- Layer 3/4: response patterns reveal firewalls and NAT devices.
- Layer 7: banners and services name devices (for example a router web interface).

The IP header field that makes traceroute possible is the Time To Live (TTL), defined in RFC 791.

### IP header TTL field

| Field | Size (bits) | Role in mapping |
|---|---|---|
| Version | 4 | IPv4 (value 4) |
| IHL | 4 | Header length in 32-bit words |
| Total Length | 16 | Total datagram size |
| Identification, Flags, Fragment Offset | 16 + 3 + 13 | Fragmentation control |
| TTL | 8 | Decremented by each router; zero triggers ICMP Time Exceeded |
| Protocol | 8 | Identifies inner protocol (ICMP = 1, TCP = 6, UDP = 17) |
| Header Checksum | 16 | Integrity check |
| Source IP | 32 | Sender address |
| Destination IP | 32 | Target address |

## Normal versus abnormal flow

Normal communication sends packets with a TTL large enough to reach the destination and returns only the intended reply. Traceroute deliberately sends packets with small TTL values so that intermediate routers discard them and send back ICMP Time Exceeded messages, revealing themselves.

```mermaid
sequenceDiagram
    participant Mapper as "Lab mapping host"
    participant R1 as "Lab router R1"
    participant R2 as "Lab router R2"
    participant Host as "Lab target host"
    Note over Mapper,Host: "Traceroute-style path discovery"
    Mapper->>R1: "Packet with TTL=1"
    R1->>Mapper: "ICMP Time Exceeded (type 11)"
    Mapper->>R1: "Packet with TTL=2"
    R1->>R2: "Forwarded packet (TTL decremented to 1)"
    R2->>Mapper: "ICMP Time Exceeded (type 11)"
    Mapper->>R2: "Packet with TTL=3"
    R2->>Host: "Forwarded packet (TTL=1)"
    Host->>Mapper: "ICMP Echo Reply or port unreachable (final)"
```

Each round reveals one hop. The first router answers for TTL=1, the second for TTL=2, and so on. The final host answers with a normal reply (for example an echo reply), which tells the mapper the path is complete. Some implementations use UDP to a high port and expect an ICMP port-unreachable as the final signal; others use ICMP echo.

## Attack mechanism

Mapping is not itself an attack, but it is a reconnaissance mechanism that uses protocol behaviour:

1. Sweep IP ranges to find live hosts ([[Host-Discovery]]).
2. Use traceroute to reveal routers and count hops to each host.
3. Compare TTL values in replies to infer how far away hosts are and sometimes their OS (initial TTL defaults differ: commonly 64 for Linux/macOS, 128 for Windows, 255 for many network devices).
4. Group hosts by subnet and by service role to infer network zones.
5. Note where replies arefiltered or where TTL patterns change, which indicates a firewall or NAT boundary.

## Security weakness and root cause

TTL and ICMP Time Exceeded were designed for diagnostics (RFC 792), so routers are required to generate them. Initial TTL values are implementation defaults that differ between operating systems. Firewalls that silently drop probes still reveal themselves by the absence of replies. These behaviours are useful for legitimate troubleshooting and cannot be removed without breaking diagnostics.

## Impact

- Reveals network segmentation and trust boundaries, which guide later attacks.
- Identifies routers and firewalls as high-value targets.
- Shows which hosts are in the same broadcast domain (useful for layer-2 attacks like [[ARP-Spoofing]]).
- Supports lateral movement planning by showing reachable subnets.

## Detection methods

- Alert on ICMP Time Exceeded generation rates or repeated low-TTL probes arriving at routers.
- Monitor for sequential host discovery sweeping multiple addresses.
- Track traceroute-like patterns: the same source sending packets with incrementing TTL values.
- Correlate DNS, scan, and trace events from one source.

Lab capture filters:

```bash
# Capture ICMP Time Exceeded messages produced during a trace
sudo tcpdump -i eth0 -n 'icmp[icmptype] == icmp-timxceed'

# Capture all ICMP on the lab interface
sudo tcpdump -i eth0 -n icmp
```

Wireshark display filters: `icmp.type == 11` for Time Exceeded, and `ip.ttl < 16` to spot low-TTL probe packets.

## Prevention and mitigation

- Filter or rate-limit unnecessary ICMP at perimeter routers while preserving what diagnostics need.
- Normalize TTL values at boundaries with firewall rules where practical, to reduce OS inference.
- Use ingress and egress filtering (BCP 38 / RFC 3704) so spoofed probes are dropped.
- Log and alert on low-TTL probe patterns.
- Segment networks so a mapped subnet does not grant access to all others.

## Authorized lab example

Assume a lab with routers at `192.168.56.1` and `10.0.0.1`, both under your control. Nmap 7.9x on Ubuntu 24.04.

```bash
# Trace the path to a lab host using ICMP
traceroute -I 10.0.0.10

# Nmap traceroute to a lab host (run as root for raw packets)
sudo nmap --traceroute -p 22 10.0.0.10

# Sweep a lab range for live hosts, then map
nmap -sn 192.168.56.0/24
```

Purpose: `traceroute -I` uses ICMP echo probes with increasing TTL; `-I` selects ICMP mode. `nmap --traceroute` performs a port scan plus a trace to each responding host. `-sn` is a discovery sweep. These commands require raw-socket privileges (`sudo` for Nmap; `traceroute -I` typically needs root too).

Expected output (illustrative): a hop list such as `1 192.168.56.1 ... 2 10.0.0.10`, and for Nmap a port table followed by a `TRACEROUTE` section. Errors such as `traceroute: ... Operation not permitted` mean root privileges are missing; asterisks (`* * *`) mean a hop did not reply in time, often because it filters ICMP.

Verification: watch the tcpdump filter above during the trace and confirm the Time Exceeded replies arrive from each router.

## Limitations and misconceptions

- Many routers rate-limit or block ICMP Time Exceeded, so traces show stars and incomplete paths.
- Load balancing can make different probes take different paths, producing inconsistent hops.
- TTL-based OS guesses are only hints; firewalls and tunnels change TTLs.
- Mapping shows reachability, not exploitability; a visible host may be fully patched.

## Relationship to the rest of this module

Mapping assembles the outputs of [[Host-Discovery]], [[Port-Scanning]], [[Service-Enumeration]], [[OS-Fingerprinting]], [[DNS-Enumeration]], and [[Banner-Grabbing]]. The resulting topology informs the layer-2 attacks in [[ARP-Spoofing]] and the segmentation attacks in [[VLAN-Hopping]].

## References

- [RFC 791: Internet Protocol](https://www.rfc-editor.org/rfc/rfc791) — IETF, 1981. Accessed 2026-11-23.
- [RFC 792: Internet Control Message Protocol](https://www.rfc-editor.org/rfc/rfc792) — IETF, 1981. Accessed 2026-11-23.
- [Nmap Reference Guide: --traceroute](https://nmap.org/book/man-misc.html) — Nmap Project, version 7.9x. Accessed 2026-11-23.
- [Wireshark User Guide](https://www.wireshark.org/docs/wsug_html_chunked/) — Wireshark, current. Accessed 2026-11-23.
- [MITRE ATT&CK: Active Scanning](https://attack.mitre.org/techniques/T1595/) — MITRE, current. Accessed 2026-11-23.
- [RFC 3704: Ingress Filtering for Multihomed Networks (BCP 38)](https://www.rfc-editor.org/rfc/rfc3704) — IETF, 2004. Accessed 2026-11-23.
