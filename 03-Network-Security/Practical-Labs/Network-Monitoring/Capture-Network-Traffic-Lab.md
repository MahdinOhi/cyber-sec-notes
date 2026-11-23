---
title: Capture Network Traffic in an Isolated Lab
aliases:
  - Network Traffic Capture Lab
  - tcpdump Lab Capture
tags:
  - network-security
  - packet-capture
  - tcpdump
  - monitoring
  - lab
type: lab
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# Capture Network Traffic in an Isolated Lab

> [!info]+ Key idea
>
> Packet capture is the foundation of monitoring and forensics. This lab teaches you to record only the traffic you generate on `192.168.56.0/24` with `tcpdump`, save it to a pcap file, apply safe capture filters, and read it back with `tcpdump -r` and Wireshark-style filters.

> [!warning]+ Isolated lab only
>
> Capture exclusively on an isolated Ubuntu VM using the private range `192.168.56.0/24`. Never capture third-party traffic and never scan public IPs. Use capture filters so the pcap contains only your lab VMs.

## Title

Capturing and Filtering Lab Traffic with tcpdump

## Objective

Create a clean packet capture of lab-only traffic, apply capture filters that exclude everything else, and inspect the saved file to identify Ethernet, IPv4, TCP, UDP, and ICMP headers. You will finish with a reusable capture procedure and a verified pcap.

## Difficulty

Beginner. Requires basic [[TCP]], [[IP]], and [[ARP]] knowledge.

## Learning Outcomes

After this lab you can:

1. Explain what a pcap file is and why capture filters matter.
2. Capture traffic with `tcpdump` using a host filter for your own VMs.
3. Read a pcap offline with `tcpdump -r` and apply display-style filters.
4. Identify key header fields in captured frames.
5. Handle common capture errors such as wrong interface or missing privileges.

## Prerequisites

- Ubuntu 24.04 VM with `tcpdump` installed.
- Client at `192.168.56.20` and server at `192.168.56.30` on an internal virtual switch.
- Basic shell and network fundamentals from `01-Networking-Fundamentals/`.
- Optional: Wireshark installed for graphical inspection, as in the packet analysis labs.

## Required Tools

| Tool | Purpose | Assumed version |
|---|---|---|
| `tcpdump` | Capture and read packets | 4.99 |
| `ip` | Identify the lab interface | iproute2 |
| `ping`, `curl`, `dig` | Generate lab traffic | bundled / dnsutils |
| `capinfos` (optional) | Summarise pcap metadata | Wireshark 4.x |
| Wireshark (optional) | Graphical packet inspection | 4.x |

## Lab Environment

The monitoring VM at `192.168.56.10` has interface `ens160` on an internal virtual switch shared only with the client and server VMs. There is no internet route. The capture file is written to `~/captures/` so it is easy to find and delete. Every frame in the file should have a source or destination in `192.168.56.0/24`.

## Network Topology

```mermaid
flowchart LR
    CL["Lab client 192.168.56.20"] -->|"ICMP, DNS, HTTP"| SW["Internal virtual switch (isolated)"]
    SV["Lab server 192.168.56.30"] --> SW
    SW --> MON["Monitoring VM 192.168.56.10 ens160"]
    MON --> TD["tcpdump with host filter"]
    TD --> PC["lab-capture.pcap"]
    PC --> READ["tcpdump -r and Wireshark display filters"]
```

The host filter in `tcpdump` is the safety boundary: even though the switch delivers all frames, only those involving the two lab addresses are written to disk.

## IP Addressing Plan

| Device | Interface | IP address | Role |
|---|---|---|---|
| Host machine | `vboxnet0` | `192.168.56.1` | Virtual gateway, no guest DHCP |
| Monitoring VM | `ens160` | `192.168.56.10` | Runs tcpdump |
| Lab client | `ens160` | `192.168.56.20` | Generates test traffic |
| Lab server | `ens160` | `192.168.56.30` | Answers ping and HTTP |
| Subnet | — | `192.168.56.0/24` | Isolated internal network only |

## Safety Requirements

- Capture only on `192.168.56.0/24` and only with a host filter for your own VMs.
- Never capture third-party traffic; keep the virtual switch internal, never bridged.
- Never scan public IPs; all destinations are lab addresses.
- Bound live captures with `timeout` so they cannot run unattended.
- Delete the pcap at the end because it contains lab activity, even if benign.

## Initial Configuration

Identify the interface and create a capture directory:

```bash
ip -br link
mkdir -p ~/captures
```

`ip -br link` lists interfaces briefly; confirm `ens160` exists. `mkdir -p` creates the directory. Expected output: an interface line for `ens160` and no error. If your adapter is named differently, substitute its name throughout.

Verify tcpdump is available:

```bash
tcpdump --version
```

Expected output includes `tcpdump version 4.99` and a libpcap version. Privileges: none for `--version`, but `sudo` is required for live capture because raw sockets are privileged.

## Step-by-Step Procedure

### Step 1: Start a filtered capture

```bash
sudo timeout 75 tcpdump -i ens160 -w ~/captures/lab-capture.pcap host 192.168.56.20 or host 192.168.56.30
```

`-i ens160` selects the interface, `-w` writes the pcap, and the filter `host A or host B` keeps only packets involving those addresses. `timeout 75` bounds the run. Purpose: create a safe, focused capture. Privileges: `sudo`. Expected output begins with `tcpdump: listening on ens160, link-type EN10MB`. A common error is `No such device`; fix the interface name.

### Step 2: Generate controlled traffic from the client VM

```bash
ping -c 3 192.168.56.30
curl -sS http://192.168.56.30/ -o /dev/null
dig @192.168.56.30 www.lab.internal +short
```

Purpose: produce ICMP, TCP/HTTP, and UDP/DNS packets. Expected output: three echo replies, a resolver answer, and no curl error. If a service is missing, start it on the lab server first.

### Step 3: Watch packets live (optional second run)

```bash
sudo timeout 20 tcpdump -i ens160 -nn -tttt host 192.168.56.20 and icmp
```

`-nn` disables name resolution so output shows raw IPs and ports; `-tttt` prints a full timestamp. Purpose: observe packets as they pass. Expected output is one line per ICMP packet with source and destination. Press `Ctrl+C` or let `timeout` end it.

### Step 4: Read the saved capture

```bash
tcpdump -r ~/captures/lab-capture.pcap -nn -c 10
```

`-r` reads the file, `-nn` keeps numeric addresses, and `-c 10` limits output to ten packets. Purpose: verify the file is valid. Expected output: decoded packet summaries such as `IP 192.168.56.20 > 192.168.56.30: ICMP echo request`.

### Step 5: Apply a display filter to the file

```bash
tcpdump -r ~/captures/lab-capture.pcap -nn 'tcp port 80'
```

The expression after `-r` is a filter applied while reading. Purpose: focus on HTTP traffic. Expected output shows TCP packets with port 80. To see DNS: `tcpdump -r ~/captures/lab-capture.pcap -nn 'udp port 53'`.

### Step 6: Summarise the pcap

```bash
capinfos ~/captures/lab-capture.pcap | head -20
```

`capinfos` prints metadata such as packet count, duration, and link type. Purpose: confirm scope. Expected output shows a packet count and a capture duration of about seventy-five seconds. All addresses in the file should be lab addresses; verify with `tcpdump -r ... -nn | awk '{print $3, $5}' | sort -u`.

## Commands

Core commands: `sudo timeout 75 tcpdump -i ens160 -w lab-capture.pcap host ... or host ...` (filtered capture), `tcpdump -r lab-capture.pcap -nn -c 10` (read), `tcpdump -r ... 'tcp port 80'` (filter), and `capinfos ...` (metadata). Live capture needs `sudo`; reading a pcap in your home directory does not. `-nn` avoids slow reverse DNS lookups. `timeout` is the safety wrapper.

## Scripts

A script that captures, generates nothing itself, and then verifies scope:

```bash
#!/usr/bin/env bash
# Purpose: run a bounded lab capture and confirm all packets are lab-only.
set -euo pipefail
IFACE=ens160
OUT=~/captures/verify.pcap
sudo timeout 30 tcpdump -i "$IFACE" -w "$OUT" host 192.168.56.20 or host 192.168.56.30
echo "--- packet count ---"
capinfos "$OUT" | grep -i 'Number of packets'
echo "--- addresses seen ---"
tcpdump -r "$OUT" -nn | awk '{print $3, $5}' | sort -u | head -20
```

`set -euo pipefail` halts on errors. The `tcpdump` filter is the safety boundary. `awk '{print $3, $5}'` extracts source and destination tokens from the default text output; these positions match the standard `IP src > dst:` format. Purpose: prove the capture contains only lab traffic. Run with `bash capture-verify.sh` while generating traffic on the client. Expected output is a packet count and a short list of `192.168.56.x` addresses. If an external address appears, the VM network is misconfigured; stop and fix it.

## Expected Output

Illustrative `tcpdump -r` output (tcpdump 4.99):

```text
reading from file lab-capture.pcap, link-type EN10MB (Ethernet)
10:12:01.123456 IP 192.168.56.20.52344 > 192.168.56.30.80: Flags [S], seq 12345, win 64240, options [mss 1460], length 0
10:12:01.123789 IP 192.168.56.30.80 > 192.168.56.20.52344: Flags [S.], seq 67890, ack 12346, win 65160, length 0
```

This is invented example output. Flags `[S]` and `[S.]` are the SYN and SYN-ACK of the TCP three-way handshake, as defined in RFC 793.

## Packet-Level Explanation

Each line starts with the Ethernet frame, which carries a 14-byte header containing destination MAC, source MAC, and EtherType `0x0800` for IPv4. The IPv4 header that follows contains source `192.168.56.20`, destination `192.168.56.30`, protocol number 6 for TCP or 1 for ICMP, and a time-to-live value. For the TCP SYN, the TCP header shows source port 52344, destination port 80, sequence number, and the SYN flag set in the flag byte. For the DNS query, the IP protocol is 17 for UDP and the destination port is 53; inside the UDP payload, the DNS question section holds the encoded name. tcpdump decodes these fields and prints them in one line, which is why a capture can be read without opening every byte in Wireshark.

## Security Analysis

Capturing traffic is inherently sensitive: it can expose passwords, session tokens, and private data sent in clear text. That is why this lab uses dummy credentials and fictional names, applies a strict host filter, and deletes the pcap afterward. In a real environment, capture should be authorised, minimised by filter, encrypted at rest, and retained only as long as needed. Passive capture also has blind spots: on a modern switched network you only see your own traffic unless a SPAN port or TAP is used, and encrypted traffic hides application payloads. See [[Packet-Capture]] and [[Network-Monitoring-Fundamentals]] for the operational context.

## Verification

You have succeeded when:

- A pcap file exists and `tcpdump -r` reads it without errors.
- Filtered reads show ICMP, TCP port 80, and UDP port 53 traffic.
- `capinfos` reports a nonzero packet count.
- All printed addresses belong to `192.168.56.0/24`.

## Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| `No such device` | Wrong interface name | Use `ip -br link` and substitute |
| `Permission denied` | No raw socket privileges | Prefix capture with `sudo` |
| Empty pcap | No traffic during window | Re-run capture while generating traffic |
| External addresses in pcap | Bridge misconfigured | Recheck virtual network settings |
| `capinfos: command not found` | Wireshark tools not installed | Use `tcpdump -r ... -nn | wc -l` instead |

## Cleanup

Stop any remaining capture and remove the pcaps:

```bash
sudo pkill tcpdump || true
rm -f ~/captures/lab-capture.pcap ~/captures/verify.pcap
```

`pkill tcpdump` ends stray captures; `|| true` avoids failure if none exist. `rm -f` deletes only the files created in this lab. This is destructive but scoped to your capture directory. Keep no copies of captured traffic outside the lab.

## Questions

1. Why is a host filter a safety control, not just a convenience?
2. What does `-nn` change in tcpdump output and why is it faster?
3. Which IP protocol number identifies TCP and which identifies ICMP?
4. How can you confirm a pcap contains no third-party traffic?
5. Why must live capture run as root while reading a pcap does not?

## References

- [tcpdump Man Page](https://www.tcpdump.org/manpages/tcpdump.1.html) — Tcpdump Group, current (4.99). Accessed 2026-11-23.
- [Wireshark User Guide](https://www.wireshark.org/docs/wsug_html_chunked/) — Wireshark Foundation, current (4.x). Accessed 2026-11-23.
- [RFC 793: Transmission Control Protocol](https://www.rfc-editor.org/rfc/rfc793) — IETF, 1981. Accessed 2026-11-23.
- [RFC 791: Internet Protocol](https://www.rfc-editor.org/rfc/rfc791) — IETF, 1981. Accessed 2026-11-23.
- [NIST SP 800-94: Guide to Intrusion Detection and Prevention Systems](https://doi.org/10.6028/NIST.SP.800-94) — NIST, 2007. Accessed 2026-11-23.
- [RFC 5737: IPv4 Address Blocks Reserved for Documentation](https://www.rfc-editor.org/rfc/rfc5737) — IETF, 2010. Accessed 2026-11-23.
