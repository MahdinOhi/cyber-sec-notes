---
title: Discovering Hosts on a Private Lab Network
aliases:
  - Host Discovery Lab
  - Private Lab Host Discovery
  - Nmap Ping Scan Lab
tags:
  - network-security
  - reconnaissance
  - nmap
  - host-discovery
  - lab
type: lab
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# Discovering Hosts on a Private Lab Network

> [!info]+ Key idea
>
> Host discovery answers a simple question: which addresses on a network are actually in use? Nmap combines ARP requests on the local segment with ICMP echo and TCP probes for remote addresses, and `-Pn` deliberately skips discovery when you already know a host is up.

## Title

Discovering Live Hosts on the Isolated 192.168.56.0/24 Lab Network

## Objective

You will use Nmap to discover which hosts are alive on your own private lab network, capture the discovery packets with Wireshark, and explain the packet-level behaviour of `-sn`, `-Pn`, and the default probe sequence. You will compare results with a prepared PCAP and with the ARP cache.

## Difficulty

Beginner to Intermediate.

## Learning Outcomes

- [ ] Explain why host discovery usually starts with ARP on a local network.
- [ ] Run `nmap -sn` with polite timing against only your own lab range.
- [ ] Explain the packet-level difference between `-sn` and `-Pn`.
- [ ] Identify ICMP echo, TCP SYN, and TCP ACK probes in a capture.
- [ ] Compare Nmap results with `ip neigh` and a prepared PCAP.
- [ ] Complete verification and cleanup steps.

## Prerequisites

- [[Host-Discovery]] and [[Network-Reconnaissance]] — the theory notes for discovery techniques.
- [[ARP]] — ARP is the first discovery step on a local Ethernet segment.
- [[ICMP]] — echo request and reply messages.
- [[TCP]] — SYN and ACK flags used in discovery probes.

## Required Tools

| Tool | Purpose | Assumption |
|---|---|---|
| Nmap 7.9x | Host discovery | Installed on the lab control VM |
| Wireshark or `tshark` | Capture and inspect discovery packets | On the analysis VM |
| `ip neigh` | View the ARP cache | Linux `iproute2` |
| VirtualBox or VMware | Isolated host-only network | Snapshot capability available |

## Lab Environment

Use at least three VMs on a host-only `192.168.56.0/24` network with no bridge to production. The control VM runs Nmap; the analysis VM captures. Target only the lab range and only hosts you own. Take snapshots before starting and use `labuser` / `Lab-Only-Password-123`. A prepared capture `discovery-lab.pcapng` shows a comparable discovery exchange for offline study.

> [!warning]+ Authorized use only
>
> Scan only your own lab hosts on the isolated `192.168.56.0/24` network. Never scan public IPs, never probe systems you do not own, never intercept third-party traffic, and never bridge the lab to production. Use default or polite timing (`-T2` or `-T3`); do not use aggressive timing or aggressive scripts in this lab.

## Network Topology

```mermaid
flowchart LR
    K["Control VM 192.168.56.10<br/>Nmap"]
    A["Analysis VM 192.168.56.11<br/>Wireshark"]
    B["Target VM 192.168.56.20<br/>labuser"]
    C["Target VM 192.168.56.30<br/>labuser"]
    SW["Isolated host-only switch<br/>192.168.56.0/24"]
    P["Prepared PCAP<br/>discovery-lab.pcapng"]
    K --- SW
    A --- SW
    B --- SW
    C --- SW
    P -.->|"offline study"| A
```

The control VM sends discovery probes only to lab addresses. The analysis VM on the same segment observes them.

## IP Addressing Plan

| Device | Role | IP address | Example MAC address | Notes |
|---|---|---|---|---|
| Lab router | Gateway (lab only) | 192.168.56.1 | 02:00:00:00:00:01 | No upstream link |
| Control VM | Nmap scanner | 192.168.56.10 | 02:00:00:00:00:0A | Owns the scan |
| Analysis VM | Packet capture | 192.168.56.11 | 02:00:00:00:00:0B | Promiscuous on lab interface |
| Target VM 1 | Lab host | 192.168.56.20 | 02:00:00:00:00:14 | labuser |
| Target VM 2 | Lab host | 192.168.56.30 | 02:00:00:00:00:1E | labuser |
| Unused address | Negative control | 192.168.56.250 | — | Should report as down |
| Lab network | Isolated segment | 192.168.56.0/24 | — | Host-only, never bridged |

## Safety Requirements

- Scan only `192.168.56.0/24` on the isolated host-only network.
- Snapshot all VMs before the lab; restore during cleanup.
- Use only `labuser` / `Lab-Only-Password-123`.
- Never scan public IPs or systems you do not own, never intercept third-party traffic, never bridge the lab to production.
- Use default timing `-T3` or polite `-T2`. Do not use `-T4`, `-T5`, `-A`, or aggressive scripts.
- Analyse the prepared PCAP offline only.

## Initial Configuration

1. Power on all VMs and verify each address with `ip -4 addr show`.
2. Confirm the lab network is host-only and has no upstream link.
3. On the analysis VM, start a Wireshark capture on the lab interface with capture filter `arp or icmp or tcp`.
4. On the control VM, verify Nmap is installed with `nmap --version` (expect 7.9x).
5. Copy `discovery-lab.pcapng` into `~/lab-captures/` on the analysis VM and check it with `capinfos discovery-lab.pcapng`.

## Step-by-Step Procedure

1. On the control VM, clear the ARP cache with `sudo ip neigh flush all` so a fresh ARP exchange is forced. This affects only the lab VM.
2. Run `nmap -sn -T2 192.168.56.0/24` against the lab range. This is a ping scan: it discovers hosts without port scanning.
3. Observe the analysis VM capture filling with ARP requests from the control VM.
4. Stop the capture and apply the display filter `arp` to see which addresses were asked about.
5. Apply `icmp` to see echo probes, especially for the address that did not answer ARP.
6. Run `nmap -sn -Pn 192.168.56.20` and note that Nmap reports the host as up without sending discovery probes for it.
7. Compare Nmap's list of up hosts with `ip neigh` on the control VM and with the prepared PCAP.
8. Note that the unused address `192.168.56.250` is reported as down, confirming the scan is not simply listing the whole subnet.

## Commands

```bash
# Host discovery on the lab range with polite timing (no port scan)
nmap -sn -T2 192.168.56.0/24

# Treat a known lab host as up without discovery probes
nmap -sn -Pn 192.168.56.20

# Show the ARP cache for comparison
ip neigh

# Verify which lab address is assigned to this control VM
ip -4 addr show
```

Purpose and syntax:

- `nmap -sn <targets>` disables port scanning; it only determines which hosts are up. This is also called a ping scan.
- `-T2` sets polite timing, slowing probes to reduce load. The default is `-T3`; avoid `-T4` and `-T5` in this lab.
- `-Pn` disables host discovery entirely, treating the target as up. Nmap skips ARP and ICMP probes and moves straight to the next phase (which is nothing, because `-sn` is also set).
- `ip neigh` shows the kernel's ARP cache so you can cross-check which addresses resolved to MAC addresses.
- Privileges: `-sn` on a local network uses raw ARP packets and needs root or `sudo`; a pure TCP/ICMP ping scan may work unprivileged. `-Pn` needs no raw sockets.
- Expected errors: `You are not root` when ARP discovery is attempted unprivileged; use `sudo nmap` on your own lab VM. `Warning: 192.168.56.250 giving up on port...` is expected for the unused address.
- Verification: the up hosts in Nmap's output must match the addresses that answered ARP in Wireshark.

```text
# Illustrative Nmap output (lab only)
Starting Nmap 7.94 ( https://nmap.org ) at 2026-11-23 12:00 UTC
Nmap scan report for 192.168.56.1
Host is up (0.00021s latency).
Nmap scan report for 192.168.56.20
Host is up (0.00034s latency).
Nmap scan report for 192.168.56.30
Host is up (0.00030s latency).
Nmap done: 256 IP addresses (3 hosts up) scanned in 8.42 seconds
```

```text
# Wireshark display filters for discovery traffic
arp                                     # ARP discovery requests and replies
icmp.type == 8                          # ICMP echo requests
tcp.flags.syn == 1 && tcp.flags.ack == 0    # TCP SYN discovery probes
tcp.flags.ack == 1 && tcp.flags.syn == 0    # TCP ACK discovery probes
ip.dst == 192.168.56.20                 # probes sent to one lab host
```

A capture filter such as `arp or icmp or tcp` runs before storage; the display filters above run after capture and can be changed freely.

## Scripts

This Bash script runs a lab-only discovery scan and records both normal output and machine-readable XML for later analysis.

```bash
#!/usr/bin/env bash
# Lab-only host discovery with polite timing; writes results for study.
set -euo pipefail
LAB_RANGE="192.168.56.0/24"
OUT="$HOME/lab-reports"

mkdir -p "$OUT"
sudo nmap -sn -T2 "$LAB_RANGE" -oN "$OUT/discovery.txt" -oX "$OUT/discovery.xml"
echo "Discovery complete. Files in $OUT"
grep -c "Host is up" "$OUT/discovery.txt" || true
```

Explanation: `-oN` writes human-readable output and `-oX` writes XML; `grep -c "Host is up"` counts discovered hosts. `set -euo pipefail` stops on errors. Run with `bash discover_hosts.sh`. If `sudo` prompts for a password, enter the lab credential `Lab-Only-Password-123` for `labuser` only.

## Expected Output

A healthy lab scan reports the router and the two target VMs as up, and the unused address as down. Illustrative:

| Address | Nmap result | ARP cache entry | Interpretation |
|---|---|---|---|
| 192.168.56.1 | up | present | Lab router |
| 192.168.56.20 | up | present | Target VM 1 |
| 192.168.56.30 | up | present | Target VM 2 |
| 192.168.56.250 | down | absent | Unused address, correct negative control |

The prepared PCAP shows the same pattern. Exact latencies vary; the structure is what matters.

## Packet-Level Explanation

On a local Ethernet network, Nmap's default host discovery begins with ARP because it is the most reliable way to find a live host on the same segment. ARP is defined in RFC 826 and has no IP header; it uses EtherType `0x0806`.

| Field | Size (bytes) | Relevance to discovery |
|---|---|---|
| Hardware Type | 2 | `0x0001` for Ethernet |
| Protocol Type | 2 | `0x0800` for IPv4 |
| Opcode | 2 | 1 request, 2 reply |
| Sender Hardware Address | 6 | MAC of the scanning host |
| Sender Protocol Address | 4 | IP of the scanning host |
| Target Hardware Address | 6 | Zero in a request |
| Target Protocol Address | 4 | IP being probed |

When a target is on a different network, Nmap sends a set of probes: an ICMP echo request (type 8), a TCP SYN to port 443, a TCP ACK to port 80, and an ICMP timestamp request. A reply of any kind marks the host as up. The IPv4 header from RFC 791 carries protocol number 1 for ICMP and 6 for TCP; the TCP flags live in the flags field at byte offset 13 of the TCP header.

```mermaid
flowchart TD
    A["Nmap -sn on local lab network"] --> B{"Target on same segment?"}
    B -->|yes| C["Send ARP request for target IP"]
    C --> D{"ARP reply?"}
    D -->|yes| E["Host up, record MAC"]
    D -->|no| F["Try ICMP echo and TCP probes"]
    B -->|no| F
    F --> G{"Any reply?"}
    G -->|yes| E
    G -->|no| H["Host down or filtered"]
```

A defender expects far more ARP requests than usual during a scan, often from one source address across many targets, and a burst of ICMP or TCP probes to a single host. That is normal for an authorized vulnerability scan but suspicious when it comes from an unexpected host. Detect with the filters above and by correlating firewall and IDS logs; mitigate with network segmentation, rate limiting, and alerting on scanning patterns. The defences are described in [[Network-Signature-Based-Detection]] and [[Detection-Engineering]] and are not configured here.

## Security Analysis

Host discovery is the first step of reconnaissance: it turns a range of addresses into a list of live systems. For defenders, discovery traffic is a useful early warning because it is noisy and source-address specific. The limitation is that an attacker can use `-Pn` to skip discovery and go straight to port scanning, producing no ARP or ICMP evidence at all; this is why the lab demonstrates that option explicitly. A single capture also cannot distinguish an authorized administrator from an attacker without policy context.

## Verification

1. In Wireshark, apply `arp` and confirm ARP requests were sent for the lab addresses.
2. Apply `icmp.type == 8` and confirm probes were sent for the unused address.
3. Run `ip neigh` on the control VM and confirm the up hosts have ARP entries.
4. Compare Nmap's XML output with the text output and confirm the same host count.
5. Confirm `nmap -sn -Pn 192.168.56.20` reported the host up with no new discovery packets in the capture.

## Troubleshooting

- Nmap reports all hosts up: a firewall or proxy may be replying for every address; verify against the ARP cache.
- Permission error for ARP: run with `sudo` on your own control VM.
- No hosts found: confirm the VMs are on the same host-only network and that no guest firewall blocks all replies.
- `nmap: command not found`: install it on the lab VM with `sudo apt install nmap`.
- Scan takes too long: confirm you used `-T2` or `-T3` and limited the range to `/24`; never speed it up against systems you do not own.

## Cleanup

1. Stop the Wireshark capture and save it only if you need the evidence.
2. Restore the control VM's ARP cache if desired with `sudo ip neigh flush all` (lab VM only).
3. Remove generated reports if no longer needed: `rm ~/lab-reports/discovery.txt ~/lab-reports/discovery.xml`.
4. Restore all VMs to the pre-lab snapshot.
5. Confirm no scan or capture is running with `pgrep -a nmap` and `pgrep -a tshark`.

## Questions

1. Why does Nmap use ARP first on a local network?
2. Which probes does Nmap send for a host on a different network?
3. What does `-Pn` change about the packets Nmap sends?
4. Why is the unused address `192.168.56.250` an important control in this lab?
5. How would a defender detect an authorized scan versus an unexpected one?

## References

- [Nmap Reference Guide: Host Discovery](https://nmap.org/book/host-discovery.html) — Gordon Lyon (Fyodor), Nmap Project, current, Accessed 2026-11-23.
- [Nmap man page](https://nmap.org/man/en/man/nmap.html) — Nmap Project, current 7.9x, Accessed 2026-11-23.
- [RFC 826: An Ethernet Address Resolution Protocol](https://www.rfc-editor.org/rfc/rfc826) — D. C. Plummer, IETF, November 1982, Accessed 2026-11-23.
- [RFC 792: Internet Control Message Protocol](https://www.rfc-editor.org/rfc/rfc792) — J. Postel, IETF, September 1981, Accessed 2026-11-23.
- [RFC 791: Internet Protocol](https://www.rfc-editor.org/rfc/rfc791) — J. Postel, IETF, September 1981, Accessed 2026-11-23.
- [Wireshark Display Filter Reference](https://www.wireshark.org/docs/dfref/) — Wireshark Team, current, Accessed 2026-11-23.
