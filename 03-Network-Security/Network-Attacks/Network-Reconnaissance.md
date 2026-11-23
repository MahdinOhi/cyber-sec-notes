---
title: Network Reconnaissance
aliases:
  - Network Reconnaissance
  - Network Recon
  - Information Gathering
tags:
  - network-security
  - reconnaissance
  - attack-methodology
  - nmap
type: concept
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# Network Reconnaissance

> [!info]+ Key idea
>
> Network reconnaissance (recon) is the systematic collection of information about a target network before any attack is launched. It turns an unknown network into a map of live hosts, open ports, running services, operating systems, and trust relationships, so that later steps can be precise instead of blind.

> [!warning]+ Authorized use only
>
> Everything in this note is for isolated labs you own (for example an internal virtual network using `192.168.56.0/24`, `10.0.0.0/24`, or `172.16.0.0/16`). Never scan public IP addresses, never probe networks you do not own or have written permission to test, and never collect real credentials or third-party data. Reconnaissance against systems without authorization is illegal in most jurisdictions.

## What reconnaissance is and why it exists

Before an attacker can compromise a system, they must answer basic questions: What machines are alive? What addresses do they use? What software is running? Which services are exposed? Which of them are old and vulnerable? Reconnaissance is the phase that answers these questions.

The word comes from military usage: "recon" means scouting ahead to gather intelligence before the main force moves. In cybersecurity it serves the same purpose. It reduces uncertainty. A penetration tester (a security professional authorized to attack a system to find weaknesses) who knows that a lab host runs an outdated SSH service can focus effort there instead of guessing.

Reconnaissance matters for two reasons:

- For attackers, it is the first phase of nearly every attack chain. Frameworks such as MITRE ATT&CK list techniques like "Active Scanning" and "Gather Target Information" as early steps.
- For defenders, the same activity leaves detectable traces. Understanding what recon looks like on the wire lets you build detections that catch an intruder before real damage occurs.

## The two broad categories

Reconnaissance is usually split by whether the attacker talks to the target directly.

| Category | Direct contact with target? | Typical sources | Main risk to attacker |
|---|---|---|---|
| [[Passive-Reconnaissance]] | No | WHOIS, DNS history, public records, captured traffic, social media | Almost none; hard to detect |
| [[Active-Reconnaissance]] | Yes | Port scans, ping sweeps, service probes, banner grabs | Logs, IDS alerts, source address exposure |

Passive reconnaissance is covered in detail in its own note, as is active reconnaissance. Most real engagements mix both: passive work first to stay quiet, then active scans to confirm what is actually reachable.

## Prerequisites

Before studying this note you should understand:

- IPv4 addressing and subnets, from [[IP]] and [[Subnetting-Fundamentals]].
- The TCP three-way handshake and ports, from [[TCP]] and [[TCP-Three-Way-Handshake]].
- UDP basics, from [[UDP]].
- ICMP echo request and reply, from [[ICMP]].
- DNS resolution, from [[DNS]].
- The OSI model and the idea of protocol layers, from [[OSI-Model]].

Basic Linux command-line use (Ubuntu 24.04 in the labs) is assumed.

## Network layers and protocols involved

Reconnaissance is not tied to one layer. Different techniques operate at different layers:

- Layer 2 (data link): ARP requests reveal which IP addresses are in use on the local network; MAC addresses identify device vendors.
- Layer 3 (network): ICMP echo requests discover live hosts; IP TTL behaviour hints at distance and operating system.
- Layer 4 (transport): TCP SYN packets and UDP probes discover open ports; response types reveal filter behaviour.
- Layer 7 (application): protocol banners and service responses reveal software names and versions.

Because it spans layers, recon uses many protocols. The packet structures for IP, TCP, UDP, and ICMP are given in the notes for [[IP]], [[TCP]], [[UDP]], and [[ICMP]]; the field tables in the individual recon notes repeat only the fields that matter for that technique.

## The reconnaissance workflow

A typical authorized recon engagement follows this order, moving from broad to specific.

```mermaid
flowchart TD
    A["Define scope and get written authorization"] --> B["Passive recon: WHOIS, DNS, public data"]
    B --> C["Host discovery: find live IPs"]
    C --> D["Port scanning: find open ports"]
    D --> E["Service and version enumeration"]
    E --> F["OS fingerprinting"]
    F --> G["Map results to likely vulnerabilities"]
    G --> H["Document findings and detection gaps"]
```

Each box maps to one or more dedicated notes:

1. Scope and authorization come first and are non-negotiable.
2. Passive recon ([[Passive-Reconnaissance]], [[WHOIS-Information]], [[DNS-Enumeration]]) gathers public information without touching the target.
3. Host discovery ([[Host-Discovery]]) finds addresses that respond.
4. Port scanning ([[Port-Scanning]]) finds reachable services.
5. Service enumeration ([[Service-Enumeration]]) and [[Banner-Grabbing]] identify software and versions.
6. [[OS-Fingerprinting]] guesses the operating system.
7. [[Network-Mapping]] turns the raw results into a topology picture.

## Packet-level view of a simple recon probe

The simplest active probe is an ICMP echo request, defined in RFC 792. A lab host sends it to a target and waits for an echo reply. Only a few fields matter.

| Field | Size (bits) | Value in an echo request | Meaning |
|---|---|---|---|
| Type | 8 | 8 | Identifies an echo request |
| Code | 8 | 0 | Must be zero for echo |
| Checksum | 16 | computed | Integrity check over the ICMP message |
| Identifier | 16 | set by sender | Matches request to reply |
| Sequence number | 16 | usually increments | Tracks multiple probes |

The full IP header carries the source and destination addresses (RFC 791). An echo reply (Type 0) with the same identifier and sequence confirms the host is alive. No reply can mean the host is down, or that a firewall dropped the packet, or that the host was configured not to answer. This ambiguity is a core theme of reconnaissance: absence of a response is rarely proof.

## Normal versus abnormal flow

Normal network traffic has a purpose: a user loads a page, a host resolves a name, a backup copies data. Reconnaissance traffic is different in shape even when each packet looks ordinary.

- Normal: a handful of connections to known services, paced by human activity.
- Abnormal: many destination addresses or ports probed in a short time, often in a systematic pattern (sequential ports, sequential IPs), from one source.

A single ICMP echo is harmless and common. A thousand echoes to sequential addresses in ten seconds is a sweep. Detection therefore relies on volume, pattern, and correlation rather than on any single packet.

## Security weakness that recon exploits

Reconnaissance succeeds because networks leak information by design:

- IP stacks answer probes (ICMP, TCP RST, ARP replies) because the protocols specify that behaviour.
- Services announce themselves in banners to help legitimate clients.
- DNS and WHOIS were designed to be publicly readable.
- Switches and routers reveal topology through normal control-plane traffic.

None of this is a bug in the protocols. It is a consequence of open standards and the need for systems to interoperate. The defensive response is to reduce needless leakage and to detect abnormal probing.

## Impact

Reconnaissance itself usually causes no outages, so it is often underestimated. Its impact is that it enables everything after it:

- Accurate target lists make later attacks faster and quieter.
- Discovered versions map directly to known vulnerabilities and exploits.
- Mapped topologies reveal which hosts hold sensitive data and where trust boundaries are weak.

In a lab assessment, a finding like "open port 22 with an old OpenSSH version" is a legitimate result of the recon phase and should be reported with its evidence.

## Detection methods

Defenders look for the footprints of scanning:

- ICMP sweeps: many echo requests to different destinations from one source.
- TCP scans: connections to many ports, SYN packets without completing handshakes, or unusual flag combinations (FIN, NULL, ACK). These are explained in [[Port-Scanning]].
- DNS enumeration: high rates of NXDOMAIN (name-not-found) replies, or zone transfer attempts. See [[DNS-Enumeration]].
- Connection-rate anomalies in NetFlow or firewall logs.

Useful tcpdump filters for a lab interface:

```bash
# Capture ICMP echo requests on the lab interface
sudo tcpdump -i eth0 'icmp[icmptype] == icmp-echo' -n

# Capture TCP packets with only the SYN flag set
sudo tcpdump -i eth0 'tcp[tcpflags] & tcp-syn != 0 and tcp[tcpflags] & tcp-ack == 0' -n
```

The first filter matches ICMP type 8 packets (echo requests). The second matches SYN-only packets, the signature of a SYN scan. Run these only on your own lab network.

In Wireshark, the equivalent display filters are `icmp.type == 8` and `tcp.flags.syn == 1 && tcp.flags.ack == 0`.

## Prevention and mitigation

You cannot make a network invisible, but you can raise the cost of recon:

- Apply the principle of least exposure: disable unused services and close unused ports.
- Filter ICMP at the perimeter where it is not needed, but be aware this breaks path MTU discovery and diagnostics.
- Use default-deny firewall rules so only required ports answer.
- Rate-limit and log connection attempts.
- Keep DNS information minimal; restrict zone transfers to authorized servers.
- Deploy an IDS/IPS with signatures for common scan patterns and tune it to your baseline.
- Monitor logs for sequential or high-volume connection attempts.

Each of these is expanded in the Module 3 defense notes (for example [[Firewall-Fundamentals]] and [[Network-Signature-Based-Detection]]), which are implemented in a later module.

## Authorized lab example

The following commands use only private lab addresses. Assume a lab network `192.168.56.0/24` with Nmap 7.9x on Ubuntu 24.04.

```bash
# Discover live hosts with an ICMP echo sweep plus ARP on the local subnet
nmap -sn 192.168.56.0/24

# Scan the most common TCP ports on one lab host
nmap -sS -p 22,80 192.168.56.10
```

Purpose: `-sn` performs host discovery only (no port scan) using ICMP echo and, on a local network, ARP requests. `-sS` is a TCP SYN scan that sends a SYN packet and records how the target replies, without completing a full connection. `-p` selects ports. These commands require root or `sudo` for raw-packet SYN scanning; `-sn` on a local Ethernet segment also uses raw ARP and generally needs the same privilege.

Expected output (illustrative, Nmap 7.9x) looks like a list of "Host is up" lines with latency, and for the second command a port table showing `22/tcp open ssh` and `80/tcp open http`. If you run it without privileges, Nmap falls back to a TCP connect scan (`-sT`), which is slower and more visible in logs.

A common error is "Note: Host seems down. If it is really up, but blocking our ping probes, try -Pn". This means the host did not answer discovery probes; `-Pn` tells Nmap to treat the host as up and skip discovery. Use it only in your lab.

The packet-level meaning of `-sS` is covered in [[Port-Scanning]]: a SYN to an open port returns SYN-ACK; a SYN to a closed port returns RST; a filtered port returns nothing or an ICMP unreachable.

## Relationship to the rest of this module

The remaining Section A notes each drill into one recon technique. [[Passive-Reconnaissance]] and [[Active-Reconnaissance]] split the field; [[DNS-Enumeration]], [[WHOIS-Information]], [[Network-Mapping]], [[Host-Discovery]], [[Port-Scanning]], [[Service-Enumeration]], [[OS-Fingerprinting]], and [[Banner-Grabbing]] cover the specific methods. Section B then explains the attacks that recon enables.

## References

- [MITRE ATT&CK: Reconnaissance tactic](https://attack.mitre.org/tactics/TA0043/) — MITRE, current. Accessed 2026-11-23.
- [Nmap Reference Guide](https://nmap.org/book/man.html) — Nmap Project, version 7.9x. Accessed 2026-11-23.
- [RFC 791: Internet Protocol](https://www.rfc-editor.org/rfc/rfc791) — IETF, 1981. Accessed 2026-11-23.
- [RFC 792: Internet Control Message Protocol](https://www.rfc-editor.org/rfc/rfc792) — IETF, 1981. Accessed 2026-11-23.
- [Wireshark User Guide](https://www.wireshark.org/docs/wsug_html_chunked/) — Wireshark, current. Accessed 2026-11-23.
- [NIST SP 800-115: Technical Guide to Information Security Testing and Assessment](https://doi.org/10.6028/NIST.SP.800-115) — NIST, 2008. Accessed 2026-11-23.
