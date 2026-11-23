---
title: Host Discovery
aliases:
  - Host Discovery
  - Ping Sweep
  - Host Sweeping
tags:
  - network-security
  - reconnaissance
  - scanning
  - icmp
type: technique
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# Host Discovery

> [!info]+ Key idea
>
> Host discovery answers one question: which IP addresses in a range are actually in use? It uses ICMP echo, ARP, TCP, and UDP probes, then interprets the replies (or silence) to build a list of live hosts before any port scanning begins.

> [!warning]+ Authorized use only
>
> Sweep only private lab ranges you own, such as `192.168.56.0/24`. Never sweep public or third-party address space. Take a lab snapshot before exercises.

## What host discovery is

Host discovery (often called a ping sweep) is the reconnaissance step that identifies live systems in an address range. Rather than scanning ports on every address, which is slow, the tester first narrows the list to addresses that answer a simple probe.

Why it matters: a `/24` has 256 addresses. Scanning all ports on all of them is expensive and noisy. Discovery reduces the work to the hosts that exist.

## Prerequisites

- IP addressing and subnets, from [[IP]] and [[Subnetting-Fundamentals]].
- ICMP echo request and reply, from [[ICMP]].
- ARP resolution on a local network, from [[ARP]].
- TCP handshake basics, from [[TCP]] and [[TCP-Three-Way-Handshake]].
- UDP basics, from [[UDP]].

## Network layers and protocols

Host discovery uses two main approaches depending on whether the target is on the local subnet.

- On the local Ethernet segment, ARP is the most reliable method: an ARP request for an IP that is in use gets a reply; one for an unused IP gets silence. ARP is defined in RFC 826.
- Across a router, ARP does not cross, so ICMP echo (RFC 792) or TCP/UDP probes to common ports are used.

### ICMP echo header used in discovery

Defined in RFC 792, the echo request and reply share this structure after the IP header.

| Field | Size (bits) | Value in request | Value in reply |
|---|---|---|---|
| Type | 8 | 8 (echo request) | 0 (echo reply) |
| Code | 8 | 0 | 0 |
| Checksum | 16 | computed over message | computed over message |
| Identifier | 16 | chosen by sender | copied from request |
| Sequence number | 16 | usually incremented | copied from request |

The identifier and sequence number let the sender match replies to requests, which is how ping measures loss and round-trip time.

### ARP request fields (local discovery)

Defined in RFC 826.

| Field | Size (bits) | Meaning |
|---|---|---|
| Hardware type | 16 | 1 for Ethernet |
| Protocol type | 16 | 0x0800 for IPv4 |
| Hardware length | 8 | 6 for Ethernet MAC |
| Protocol length | 8 | 4 for IPv4 |
| Operation | 16 | 1 = request, 2 = reply |
| Sender hardware address | 48 | MAC of sender |
| Sender protocol address | 32 | IP of sender |
| Target hardware address | 48 | zeros in a request |
| Target protocol address | 32 | IP being resolved |

## Communication flow

```mermaid
sequenceDiagram
    participant Scanner as "Lab scanner"
    participant Switch as "Lab switch / local segment"
    participant Live as "Live lab host"
    participant Dead as "Unused IP"
    Note over Scanner,Dead: "Local discovery uses ARP"
    Scanner->>Switch: "ARP request: who has 192.168.56.10?"
    Switch->>Live: "Broadcast ARP request"
    Live-->>Scanner: "ARP reply: 192.168.56.10 is at MAC xx"
    Scanner->>Switch: "ARP request: who has 192.168.56.99?"
    Switch->>Dead: "Broadcast ARP request"
    Note over Dead: "No host exists, no reply"
    Note over Scanner,Live: "Remote discovery uses ICMP echo"
    Scanner->>Live: "ICMP echo request (TTL enough to cross router)"
    Live-->>Scanner: "ICMP echo reply (host is up)"
```

ARP works only on the local broadcast domain; the switch floods the request to all ports. ICMP works across routers, provided a firewall does not block it. The diagram shows why local scans are more accurate: an ARP reply cannot be silently filtered by a host firewall in the way an ICMP echo can.

## Normal versus abnormal flow

Normal ARP and ICMP traffic is sparse and tied to real communication. Abnormal discovery shows:

- ARP requests for many sequential addresses from one MAC in a short time.
- ICMP echoes to many addresses in a sweep pattern.
- Mixed probes (ICMP plus TCP ACK plus UDP) toward the same range.

## Attack mechanism

Discovery classifies each address:

- ARP reply means the IP is in use on the local segment.
- ICMP echo reply means the host is alive and answers ping.
- TCP ACK to a port often produces RST from a live host (even if the port is closed), which reveals life without a full handshake.
- UDP to a closed port can produce ICMP port-unreachable, indicating a live host.
- No reply is ambiguous: the host may be down, or filtered.

The ambiguity is why Nmap offers `-Pn` (assume up) and multiple probe types. Discovery is the first half of [[Port-Scanning]] and feeds [[Network-Mapping]].

## Security weakness and root cause

ARP and ICMP are required to answer for normal networking to work. RFC 826 mandates ARP replies; RFC 792 mandates echo handling. Hosts that ignore all probes would break legitimate connectivity. Defenders therefore limit discovery by filtering at boundaries and detecting patterns rather than by disabling the protocols entirely.

## Impact

- Produces the live-host list that focuses the rest of an engagement.
- ARP sweeps on a local segment reveal MAC addresses, and the first three bytes of a MAC identify the hardware vendor.
- Can reveal address ranges that are documented as unused but actually host forgotten systems.

## Detection methods

- Alert on bursts of ARP requests from a single MAC for many different target IPs.
- Detect ICMP sweeps: one source sending echoes to many destinations.
- Use ARP monitoring tools to spot scanning behaviour on a segment.
- Correlate discovery with later scanning from the same source.

Lab capture filters:

```bash
# Capture ARP requests on the lab interface
sudo tcpdump -i eth0 -n 'arp and arp[6:2] == 1'

# Capture ICMP echo requests
sudo tcpdump -i eth0 -n 'icmp[icmptype] == icmp-echo'
```

Wireshark display filters: `arp.opcode == 1` for ARP requests and `icmp.type == 8` for echo requests.

## Prevention and mitigation

- Disable unnecessary ICMP echo responses where operationally safe, or rate-limit them.
- Use host firewalls to drop unsolicited probes.
- Enable switch port security and ARP inspection features to limit ARP abuse (see [[ARP-Spoofing]] and [[MAC-Flooding]]).
- Monitor ARP and ICMP rates with an IDS or netflow system.
- Keep unused addresses unassigned so ARP sweeps of them stay silent.

## Authorized lab example

Assume Nmap 7.9x on Ubuntu 24.04 and a lab network `192.168.56.0/24`.

```bash
# Default discovery: ARP locally, ICMP and TCP 443 remotely
nmap -sn 192.168.56.0/24

# Discovery using only ICMP echo
sudo nmap -sn -PE 192.168.56.0/24

# Discovery using a TCP ACK probe to port 80 (works when ICMP is filtered)
sudo nmap -sn -PA80 192.168.56.0/24

# Treat all targets as up and skip discovery (use only on known lab hosts)
nmap -Pn -p 22 192.168.56.10
```

Purpose and flags:

- `-sn` performs discovery only and prints "Host is up" for responders.
- `-PE` selects ICMP echo discovery. It requires raw privileges on Linux.
- `-PA80` sends TCP ACK packets to port 80; a live host usually replies with RST whether the port is open or not, revealing itself.
- `-Pn` disables discovery entirely, treating the host as up. Use it only when you already know the host exists, because it makes Nmap scan every address given.

Expected output (illustrative, Nmap 7.9x): a list of `Host is up (0.00021s latency)` lines with MAC addresses for local hosts. Errors: "requires root privileges" appears for `-PE` and `-PA` without `sudo`; "Host seems down" means the host did not answer, after which `-Pn` can be used in the lab.

Verification: run the tcpdump ARP filter during the first scan and confirm requests for sequential addresses, matching the sweep pattern.

## Limitations and misconceptions

- No reply does not prove a host is down; firewalls commonly block ICMP.
- ARP discovery only works on the same broadcast domain; it cannot cross a router.
- TCP ACK discovery can be fooled by stateful firewalls that drop unsolicited ACKs.
- Discovery results are a snapshot; hosts and DHCP addresses change over time. See [[DHCP]] for address assignment.

## Relationship to the rest of this module

Host discovery precedes [[Port-Scanning]] and feeds [[Network-Mapping]]. Its outputs are also used by layer-2 attacks such as [[ARP-Spoofing]] that need a list of live local hosts.

## References

- [RFC 826: An Ethernet Address Resolution Protocol](https://www.rfc-editor.org/rfc/rfc826) — IETF, 1982. Accessed 2026-11-23.
- [RFC 792: Internet Control Message Protocol](https://www.rfc-editor.org/rfc/rfc792) — IETF, 1981. Accessed 2026-11-23.
- [Nmap Reference Guide: Host Discovery](https://nmap.org/book/man-host-discovery.html) — Nmap Project, version 7.9x. Accessed 2026-11-23.
- [MITRE ATT&CK: Active Scanning - Scanning IP Blocks](https://attack.mitre.org/techniques/T1595/001/) — MITRE, current. Accessed 2026-11-23.
- [tcpdump man page](https://www.tcpdump.org/manpages/tcpdump.1.html) — tcpdump project, current. Accessed 2026-11-23.
- [Wireshark Display Filter Reference: ARP](https://www.wireshark.org/docs/dfref/a/arp.html) — Wireshark, current. Accessed 2026-11-23.
