---
title: Port Scanning
aliases:
  - Port Scanning
  - TCP Port Scan
  - Port Scan
tags:
  - network-security
  - reconnaissance
  - scanning
  - tcp
type: technique
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# Port Scanning

> [!info]+ Key idea
>
> Port scanning sends carefully crafted packets to a host's ports and classifies the replies to determine which services are listening. By reading TCP flags and ICMP errors rather than completing connections, a scanner can map a host's exposed services quickly and, for some scan types, quietly.

> [!warning]+ Authorized use only
>
> Scan only hosts you own in an isolated lab (`192.168.56.0/24`, `10.0.0.0/24`, or `172.16.0.0/16`). Never scan public IP addresses. Raw-packet scans (SYN, FIN, NULL) need root privileges and generate traffic that IDS tools detect. Take a lab snapshot first.

## What port scanning is

A port is a numbered endpoint (0-65535) that identifies a service on a host: port 22 usually SSH, port 80 usually HTTP. Port scanning systematically probes these numbers to learn which are open (a service is listening), closed (no service), or filtered (a firewall blocks access).

The technique relies on the rules in RFC 793 for TCP and on ICMP error messages from RFC 792. Because those rules are mandatory for interoperability, the replies are predictable and can be interpreted without running any application.

## Prerequisites

- TCP header structure, flags, and the three-way handshake, from [[TCP]] and [[TCP-Three-Way-Handshake]].
- Connection termination with RST/FIN, from [[TCP-Connection-Termination]].
- ICMP error messages, from [[ICMP]].
- Host discovery, from [[Host-Discovery]].
- Basic Nmap use, introduced in [[Network-Reconnaissance]].

## Network layer and protocol

Port scanning is primarily a layer-4 technique using TCP and UDP. This note focuses on TCP; UDP scanning is mentioned briefly and is covered further in [[UDP-Abuse]] in the protocol-attacks section of the plan.

### TCP header fields that drive scanning

Defined in RFC 793. The base header is 20 bytes without options.

| Field | Size (bits) | Purpose in scanning |
|---|---|---|
| Source port | 16 | Chosen by scanner; sometimes varied to evade simple rules |
| Destination port | 16 | The port under test |
| Sequence number | 32 | Set by scanner; echoed in SYN-ACK and used for ISN sampling |
| Acknowledgment number | 32 | Set to the sequence+1 when ACK flag is used |
| Data offset | 4 | Header length in 32-bit words, reveals TCP options |
| Reserved | 3 + CWR + ECE | Newer flags; rarely used in basic scans |
| Flags | 9 total (NS, CWR, ECE, URG, ACK, PSH, RST, SYN, FIN) | The probe type |
| Window size | 16 | Value differs by OS; used in OS fingerprinting |
| Checksum | 16 | Covers pseudo-header, TCP header, and data |
| Urgent pointer | 16 | Used with URG flag |
| Options | variable | MSS, window scale, SACK, timestamps; fingerprinting signals |

The classic flags used in scans are SYN, ACK, FIN, RST, PSH, and URG. A "SYN scan" sends a packet with only SYN set; a "FIN scan" sends only FIN; a "NULL scan" sends no flags; an "XMAS scan" sets FIN, PSH, and URG (like lights on a Christmas tree).

## Normal versus abnormal flow

A normal connection completes the three-way handshake (SYN, SYN-ACK, ACK) and later closes with FIN or RST. A scan deliberately stops before completing the handshake or uses flag combinations that no real application would send.

```mermaid
sequenceDiagram
    participant Scanner as "Lab scanner"
    participant Target as "Lab target"
    Note over Scanner,Target: "SYN scan against an OPEN port"
    Scanner->>Target: "TCP SYN to port 22"
    Target-->>Scanner: "TCP SYN-ACK"
    Scanner->>Target: "TCP RST (abort, no full connection)"
    Note over Scanner,Target: "SYN scan against a CLOSED port"
    Scanner->>Target: "TCP SYN to port 81"
    Target-->>Scanner: "TCP RST"
    Note over Scanner,Target: "SYN scan against a FILTERED port"
    Scanner->>Target: "TCP SYN to port 9999"
    Target-->>Scanner: "No reply, or ICMP unreachable"
```

The diagram captures the classification logic. An open port answers a SYN with SYN-ACK; the scanner sends RST to tear down the half-open connection so the application never sees a session. A closed port answers with RST. A filtered port produces either silence (firewall drops the packet) or an ICMP administratively-prohibited message.

### How each scan type interprets replies

| Scan type | Packet sent | Open port reply | Closed port reply | Notes |
|---|---|---|---|---|
| TCP SYN (`-sS`) | SYN | SYN-ACK | RST | Requires root; half-open; fast and relatively stealthy |
| TCP connect (`-sT`) | Full connect via OS | Connection succeeds | Connection refused | No root needed; logged by application |
| TCP ACK (`-sA`) | ACK | Usually RST or silence | RST | Maps firewall rules, not open ports |
| TCP FIN (`-sF`) | FIN | Usually no reply | RST | Relies on RFC 793; OS-dependent |
| TCP NULL (`-sN`) | No flags | Usually no reply | RST | OS-dependent; Windows replies RST to all |
| TCP XMAS (`-sX`) | FIN+PSH+URG | Usually no reply | RST | OS-dependent |
| UDP (`-sU`) | UDP datagram | Reply or silence | ICMP port-unreachable | Slow; open|filtered ambiguity |

FIN, NULL, and XMAS scans exploit the RFC 793 rule that a closed port must reply with RST to a packet with no SYN, while an open port simply discards such a packet. Many operating systems, especially Windows, do not follow this rule strictly, so those scans are unreliable there. That very inconsistency feeds [[OS-Fingerprinting]].

## Attack mechanism

The scanner automates three steps:

1. Choose a target port list and a probe type.
2. Send probes and record replies (or timers for silence).
3. Map each reply to a state: open, closed, filtered, or open|filtered.

Naming the states precisely matters:

- open: an application accepted the connection.
- closed: the host replied but no service is listening.
- filtered: a device prevented the probe from reaching the port; Nmap cannot tell if it is open.
- open|filtered: no reply, common in UDP and FIN/NULL scans, where an open port and a filtered port look the same.

## Security weakness and root cause

Port scanning works because TCP endpoints are required to respond to correctly formed probes and because the operating system, not the application, handles those responses. A RST to a closed port is generated by the kernel before any application logging occurs. Firewalls reduce what an attacker sees but cannot make the host silent without breaking legitimate use.

## Impact

- Reveals the attack surface: which services are reachable and therefore which vulnerabilities might apply.
- ACK scans reveal firewall rule sets and which ports are allowed through.
- Version detection (added with `-sV`) identifies exact software versions, which map to known CVEs.
- Aggressive scans can consume resources or disturb fragile devices, another reason to keep them in the lab.

## Detection methods

Defenders detect scanning by pattern rather than by a single packet:

- Many SYNs to distinct ports from one source in a short time.
- Half-open connections accumulating (SYN received, no final ACK).
- Packets with unusual or empty flag combinations (NULL, XMAS, FIN-only).
- Sequential destination ports or addresses.
- Repeated probes from one source across multiple scan sessions.

Lab capture filters:

```bash
# SYN-only packets: signature of a SYN scan
sudo tcpdump -i eth0 -n 'tcp[tcpflags] & tcp-syn != 0 and tcp[tcpflags] & tcp-ack == 0'

# Packets with no TCP flags set (NULL scan)
sudo tcpdump -i eth0 -n 'tcp[tcpflags] == 0'

# XMAS scan: FIN, PSH and URG set together
sudo tcpdump -i eth0 -n 'tcp[tcpflags] & tcp-fin != 0 and tcp[tcpflags] & tcp-push != 0 and tcp[tcpflags] & tcp-urg != 0'
```

Wireshark display filters: `tcp.flags.syn == 1 && tcp.flags.ack == 0` for SYN scans; `tcp.flags == 0x00` for NULL; `tcp.flags.fin == 1 && tcp.flags.push == 1 && tcp.flags.urg == 1` for XMAS. Nmap's own documentation notes that these filters are a starting point; a tuned IDS uses thresholds and baselines (see [[Network-Signature-Based-Detection]]).

## Prevention and mitigation

- Default-deny firewall rules so only required ports answer.
- SYN cookies and backlog tuning to survive half-open connection floods (see [[SYN-Flood]]).
- IDS/IPS signatures for scan patterns, tuned to avoid false positives from monitoring systems.
- Rate limiting of connection attempts per source.
- Logging of rejected packets with source addresses for correlation.
- Port knocking or VPN-gated management ports so administrative services are not exposed to raw scans.

## Authorized lab examples with packet-level explanation

Assume Nmap 7.9x on Ubuntu 24.04 and a lab target `192.168.56.10`. All commands are for your own host.

```bash
# 1) TCP SYN scan of two common ports
sudo nmap -sS -p 22,80 192.168.56.10

# 2) TCP connect scan (no root needed)
nmap -sT -p 22,80 192.168.56.10

# 3) TCP ACK scan to map firewall behaviour
sudo nmap -sA -p 22,80,9999 192.168.56.10

# 4) FIN, NULL and XMAS scans (lab only; OS-dependent)
sudo nmap -sF -p 22,80 192.168.56.10
sudo nmap -sN -p 22,80 192.168.56.10
sudo nmap -sX -p 22,80 192.168.56.10

# 5) Version detection and script scanning on discovered ports
sudo nmap -sS -sV -sC -p 22,80 192.168.56.10

# 6) UDP scan of a single common port (slow)
sudo nmap -sU -p 53 192.168.56.10
```

Flag explanations:

- `-sS`: raw SYN scan. Nmap sends a SYN; on SYN-ACK it sends RST. Needs root because it writes raw packets. Packet sent: `IP[proto=6] TCP[SYN, dstport=22]`. Reply `TCP[SYN,ACK]` means open; `TCP[RST]` means closed.
- `-sT`: uses the operating system's `connect()` call. It completes the handshake, so the application logs the connection. No root needed, slower and noisier.
- `-sA`: sends `TCP[ACK, dstport=22]`. A live host without a stateful firewall answers RST; a stateful firewall may drop it, revealing which ports are filtered. It does not distinguish open from closed.
- `-sF`, `-sN`, `-sX`: send FIN-only, no flags, and FIN+PSH+URG respectively. RST means closed; silence usually means open or filtered. Results are OS-dependent.
- `-sV`: after finding an open port, sends protocol-specific probes and matches banners/fingerprints to versions.
- `-sC`: runs the default script set (NSE), which includes safe service probes.
- `-sU`: sends UDP datagrams. An ICMP port-unreachable means closed; any reply means open; silence means open|filtered. It can be very slow because of timeouts.

Expected output (illustrative, Nmap 7.9x):

```text
PORT   STATE  SERVICE  VERSION
22/tcp open   ssh      OpenSSH 9.x (Ubuntu Linux)
80/tcp closed http
```

Errors you may see: "You requested a scan type which requires root privileges" (use `sudo`); "Host seems down" (add `-Pn` if you know the host is up); "Connection refused" in `-sT` means a closed port, which is a valid result.

Verification procedure: open Wireshark on the lab interface, apply the SYN filter, run command 1, and confirm that for port 22 the exchange is SYN, SYN-ACK, RST, while for port 80 it is SYN, RST. That is the packet-level proof of the port states.

## Limitations and misconceptions

- A "filtered" result is not proof of a firewall; network outages look similar.
- FIN/NULL/XMAS scans are unreliable against Windows hosts.
- Version detection can be wrong if a service disguises its banner.
- Scan speed settings (`-T0` to `-T5`) trade accuracy against noise and load; stay conservative in a lab.
- Scanning is only reconnaissance: it shows reachability, not whether a vulnerability is exploitable.

## Relationship to the rest of this module

Port scanning follows [[Host-Discovery]] and leads to [[Service-Enumeration]], [[Banner-Grabbing]], [[OS-Fingerprinting]], and [[Network-Mapping]]. The denial-of-service note [[SYN-Flood]] reuses the half-open connection concept for a destructive purpose.

## References

- [RFC 793: Transmission Control Protocol](https://www.rfc-editor.org/rfc/rfc793) — IETF, 1981. Accessed 2026-11-23.
- [RFC 792: Internet Control Message Protocol](https://www.rfc-editor.org/rfc/rfc792) — IETF, 1981. Accessed 2026-11-23.
- [Nmap Network Scanning: Port Scanning Techniques and Methods](https://nmap.org/book/scan-methods.html) — Nmap Project, current. Accessed 2026-11-23.
- [Nmap Reference Guide](https://nmap.org/book/man.html) — Nmap Project, version 7.9x. Accessed 2026-11-23.
- [MITRE ATT&CK: Active Scanning - Scanning IP Blocks / Vulnerability Scanning](https://attack.mitre.org/techniques/T1595/) — MITRE, current. Accessed 2026-11-23.
- [Wireshark Display Filter Reference: TCP](https://www.wireshark.org/docs/dfref/t/tcp.html) — Wireshark, current. Accessed 2026-11-23.
- [NIST SP 800-115: Technical Guide to Information Security Testing and Assessment](https://doi.org/10.6028/NIST.SP.800-115) — NIST, 2008. Accessed 2026-11-23.
