---
title: Traceroute and Packet Forwarding
aliases:
  - Traceroute
  - Tracert
  - TTL and ICMP Time Exceeded
tags:
  - networking
  - routing
  - icmp
  - troubleshooting
status: completed
created: 2026-11-23
updated: 2026-11-23
---

# Traceroute and Packet Forwarding

> [!info]+ Key idea
>
> Each router decrements a packet's TTL, rewrites the Layer 2 frame, and sends it to the next hop. Traceroute deliberately sends packets with increasing TTL values so routers reveal themselves by replying with ICMP Time Exceeded messages.

## How a router forwards a packet

Forwarding is a repeating sequence at every router along the path. Understanding it explains both normal delivery and how traceroute works.

1. Receive the frame. The router checks the Ethernet frame check sequence and verifies that the destination MAC address belongs to one of its interfaces (or is a broadcast or multicast it should process).
2. Remove the Layer 2 header. The IP packet is passed to the network layer, where the version, header length, and header checksum are validated.
3. Decrement the TTL. The Time to Live field in the IPv4 header (called Hop Limit in IPv6) is reduced by one. If the result is zero, the router discards the packet and sends an ICMP Time Exceeded message (type 11, code 0 for a packet whose TTL expired in transit) back to the source. This is the mechanism traceroute exploits.
4. Look up the destination. The router searches its forwarding table for the longest prefix that matches the destination IP address, as explained in [[Routing-Tables]]. If no match exists and there is no default route, the packet is dropped and an ICMP Network Unreachable or Host Unreachable message is returned.
5. Determine the next hop. If the matched route names a next-hop IP address, the router may need a recursive lookup to find which outgoing interface reaches that next hop.
6. Resolve the next-hop MAC address. On Ethernet, the router checks its ARP cache for the next-hop IP address. If there is no entry, it sends an ARP request on the outgoing interface and waits for the reply. This step is detailed in [[ARP-and-MAC-Resolution]].
7. Rewrite the Layer 2 frame. The router builds a new frame with its own outgoing interface MAC address as the source and the next-hop router's MAC address as the destination. The IP source and destination addresses are unchanged, unless [[NAT]] or [[PAT]] is configured.
8. Transmit and repeat. The frame is queued on the outgoing interface. The next router performs the same process, and this continues until the packet reaches a router that is directly connected to the destination network, which delivers it to the final host.

The important point is that the IP addresses stay the same end to end, while the Layer 2 addresses change at every hop. The TTL prevents a looping packet from circulating forever.

## How traceroute uses TTL

Traceroute sends a series of probe packets with deliberately small TTL values.

- The first probe has TTL 1. The first router decrements it to zero, discards it, and returns ICMP Time Exceeded. That reply identifies the first router and provides a round-trip time.
- The second probe has TTL 2. The first router decrements it to 1 and forwards it. The second router decrements it to zero and replies. That identifies the second router.
- The process continues, increasing the TTL by one each round, until the packet reaches the destination.

The final step depends on the probe type. A Unix-style UDP probe targets a high, unused port, so the destination replies with ICMP Port Unreachable (type 3, code 3), which tells traceroute the destination has been reached. An ICMP-based probe gets an ICMP Echo Reply instead.

```mermaid
sequenceDiagram
    participant S as Source host
    participant R1 as Router R1
    participant R2 as Router R2
    participant D as Destination host
    S->>R1: UDP probe TTL=1
    R1-->>S: ICMP Time Exceeded (type 11)
    S->>R1: UDP probe TTL=2
    R1->>R2: forward with TTL=1
    R2-->>S: ICMP Time Exceeded (type 11)
    S->>R1: UDP probe TTL=3
    R1->>R2: forward with TTL=2
    R2->>D: forward with TTL=1
    D-->>S: ICMP Port Unreachable (type 3, code 3)
```

Each router in the diagram reveals itself only because its TTL check fails. The source never needs special privileges on the routers; it simply watches for the ICMP replies.

## Unix traceroute versus Windows tracert

The two common implementations use different default probes, which matters when firewalls are involved.

| Feature | Linux and macOS `traceroute` | Windows `tracert` |
|---|---|---|
| Default probe | UDP datagram to an unlikely high port, starting at 33434 | ICMP Echo Request |
| Expected final response | ICMP Port Unreachable (type 3, code 3) | ICMP Echo Reply (type 0) |
| Intermediate response | ICMP Time Exceeded (type 11) | ICMP Time Exceeded (type 11) |
| Probes per hop | Three by default | Three by default |
| Common alternative | `traceroute -I` for ICMP, `traceroute -T` for TCP SYN | No built-in UDP mode |

Because the defaults differ, a network that permits ICMP Echo but filters high UDP ports may work with `tracert` while `traceroute` never sees a final response, or the other way around.

## Reading the output

A Linux UDP trace looks like this:

```text
$ traceroute 8.8.8.8
traceroute to 8.8.8.8 (8.8.8.8), 30 hops max, 60 byte packets
 1  192.168.1.1    1.204 ms  1.103 ms  1.045 ms
 2  10.0.12.1      8.441 ms  8.302 ms  8.190 ms
 3  203.0.113.5   14.002 ms 13.887 ms 14.121 ms
 4  * * *
 5  8.8.8.8       22.310 ms 22.155 ms 22.088 ms
```

Each line is one hop. The number is the TTL used. The address is the system that sent the ICMP reply, and by default the tool tries reverse DNS to show a hostname. The three times are round-trip measurements for three separate probes. An asterisk means no reply arrived before the timeout; hop 4 in this example might be a router that rate-limits or blocks ICMP, even though traffic clearly passes through it because hop 5 responds.

Windows output is similar:

```text
C:\> tracert 8.8.8.8

Tracing route to 8.8.8.8 over a maximum of 30 hops

  1     1 ms     1 ms     1 ms  192.168.1.1
  2     8 ms     7 ms     8 ms  10.0.12.1
  3    14 ms    14 ms    13 ms  203.0.113.5

Trace complete.
```

Linux traceroute can add annotations after an address: `!H` for host unreachable, `!N` for network unreachable, `!P` for protocol unreachable, `!X` for communication administratively prohibited, and `!<number>` for other ICMP unreachable codes. These usually indicate an ACL or a missing route.

## Commands and flags

Only trace toward destinations in your own lab or systems you are authorized to test. Traceroute itself is a diagnostic tool, not an attack, but the same caution applies as with any network probing.

Linux and macOS:

```bash
traceroute 8.8.8.8
traceroute -n 8.8.8.8
traceroute -I 8.8.8.8
traceroute -T -p 443 8.8.8.8
traceroute -m 15 -q 1 -w 2 8.8.8.8
```

- `traceroute <destination>` runs the default UDP probe.
- `-n` disables reverse DNS lookups, which makes output faster and shows raw IP addresses.
- `-I` uses ICMP Echo probes instead of UDP, similar to Windows `tracert`.
- `-T` uses TCP SYN probes; `-p` sets the destination port. A port that firewalls commonly allow, such as 443, can reveal paths that UDP or ICMP cannot.
- `-m` sets the maximum number of hops (default 30), `-q` sets probes per hop (default 3), and `-w` sets the wait time in seconds.

Windows, in Command Prompt:

```powershell
tracert 8.8.8.8
tracert -d 8.8.8.8
tracert -h 15 -w 2000 8.8.8.8
```

- `tracert <destination>` runs the ICMP Echo probe.
- `-d` skips reverse DNS, useful when name resolution is slow or broken.
- `-h` sets the maximum hops and `-w` sets the timeout in milliseconds.

Related commands:

```bash
ping -c 4 8.8.8.8
mtr 8.8.8.8
tracepath 8.8.8.8
```

```powershell
ping -n 4 8.8.8.8
```

- `ping` sends ICMP Echo Requests and reports replies and round-trip times. It confirms reachability but does not show the path. Linux uses `-c` to set the count; Windows uses `-n`.
- `mtr` combines ping and traceroute into a continuously updated view, showing packet loss and latency for every hop. It is excellent for finding which link in a path is unstable.
- `tracepath` traces a path without requiring root privileges on Linux and also reports the path MTU, which helps diagnose fragmentation problems.

## Limitations and misleading results

- Firewalls blocking ICMP. Many routers and firewalls deprioritize or drop ICMP Time Exceeded messages. This produces `*` entries even when data traffic flows normally. A gap of stars does not prove an outage.
- ICMP rate limiting. Routers often limit how many ICMP messages they generate, so only some of the three probes get replies. This creates intermittent asterisks and seemingly high latency.
- Asymmetric paths. Routing can differ in each direction. Probes travel one way and ICMP replies travel another, so the addresses shown may not represent the exact forward path your application traffic takes.
- Load balancing. A router that spreads packets across several equal-cost links may send each probe along a different path, producing alternating hops in the output.
- Tunnels and MPLS. Providers may hide their internal routers by reducing TTL at tunnel boundaries, so a trace skips many intermediate systems.
- NAT and translation. Traceroute shows translated addresses at the NAT boundary, not the private addresses of internal hosts.
- Different traffic, different path. A UDP trace, a TCP trace, and actual application traffic may follow different paths if the network uses policy-based routing or different forwarding rules per protocol.

For these reasons traceroute is best treated as evidence about one set of probes at one moment, not a definitive map of the network. Combine it with local routing tables from [[Routing-Tables]], interface counters, and tests from both ends of the path.

## Related notes

- [[Routing-Fundamentals]] — hop-by-hop forwarding and the router's job.
- [[Routing-Tables]] — the lookup performed at step 4 of forwarding.
- [[ARP-and-MAC-Resolution]] — how the next-hop MAC address is found.
- [[ICMP]] — the protocol that carries Time Exceeded and Unreachable messages.
- [[Default-Routes]] — what happens when no specific route matches.

## References

- [RFC 792: Internet Control Message Protocol](https://www.rfc-editor.org/rfc/rfc792)
- [RFC 1812: Requirements for IP Version 4 Routers](https://www.rfc-editor.org/rfc/rfc1812)
- [Linux manual page: traceroute(8)](https://man7.org/linux/man-pages/man8/traceroute.8.html)
- [Linux manual page: ping(8)](https://man7.org/linux/man-pages/man8/ping.8.html)
- [IANA: Protocol Numbers](https://www.iana.org/assignments/protocol-numbers/protocol-numbers.xhtml)
