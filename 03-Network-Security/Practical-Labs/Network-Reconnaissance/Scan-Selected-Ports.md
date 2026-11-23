---
title: Scanning Selected Ports on a Lab Host
aliases:
  - Selected Port Scan Lab
  - TCP SYN Scan Lab
  - Nmap Port Scan Lab
tags:
  - network-security
  - reconnaissance
  - nmap
  - port-scanning
  - lab
type: lab
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# Scanning Selected Ports on a Lab Host

> [!info]+ Key idea
>
> A TCP SYN scan (`-sS`) sends a SYN and reads the reply without completing the connection, while a TCP connect scan (`-sT`) completes the handshake using the operating system's `connect()` call. Both reveal whether a port is open, but they produce different packets and need different privileges.

## Title

Scanning Selected TCP Ports on an Authorized Lab Host with -sS and -sT

## Objective

You will scan a small, explicit set of ports on your own lab server using Nmap's TCP SYN and TCP connect scans, capture the traffic, and explain how the replies determine whether a port is open, closed, or filtered. You will compare the two scan types at the packet level and record the results.

## Difficulty

Intermediate.

## Learning Outcomes

- [ ] Run `nmap -sS` and `nmap -sT` against a single lab host with polite timing.
- [ ] Explain how SYN, SYN-ACK, RST, and no reply map to open, closed, and filtered port states.
- [ ] Describe the packet-level difference between half-open and full-connect scans.
- [ ] Use `-p`, `-F`, and `--top-ports` to control which ports are scanned.
- [ ] Identify scan packets in Wireshark and verify results against a listener on the server.
- [ ] Complete verification and cleanup steps.

## Prerequisites

- [[Port-Scanning]] and [[Active-Reconnaissance]] — the theory notes for scanning methods.
- [[TCP-Three-Way-Handshake]] — the handshake used by the connect scan.
- [[TCP]] — flags and port numbers.
- The host discovery lab in this directory for scan safety and timing practice.

## Required Tools

| Tool | Purpose | Assumption |
|---|---|---|
| Nmap 7.9x | Port scanning | Installed on the lab control VM |
| Wireshark or `tshark` | Capture scan packets | On the analysis VM |
| `ss` or `netstat` | Confirm which ports are listening on the server | Linux `iproute2` |
| VirtualBox or VMware | Isolated host-only network | Snapshots available |

## Lab Environment

Use a control VM, an analysis VM, and a target VM on a host-only `192.168.56.0/24` network with no bridge to production. Only the target VM at `192.168.56.30` is scanned, and only an explicit list of lab ports. A prepared capture `portscan-lab.pcapng` shows comparable scan packets for offline study. Take snapshots and use `labuser` / `Lab-Only-Password-123`.

> [!warning]+ Authorized use only
>
> Scan only your own lab target at `192.168.56.30`. Never scan public IPs, never scan systems you do not own, never intercept third-party traffic, and never bridge the lab to production. Use `-T2` or `-T3`; do not use `-T4`, `-T5`, `-A`, or aggressive scripts. Keep the port list small.

## Network Topology

```mermaid
flowchart LR
    K["Control VM 192.168.56.10<br/>Nmap -sS / -sT"]
    A["Analysis VM 192.168.56.11<br/>Wireshark"]
    S["Target VM 192.168.56.30<br/>listeners on 22 and 8000"]
    SW["Isolated host-only switch<br/>192.168.56.0/24"]
    P["Prepared PCAP<br/>portscan-lab.pcapng"]
    K --- SW
    A --- SW
    S --- SW
    P -.->|"offline study"| A
```

The analysis VM sees probes from the control VM to the target. The prepared PCAP is a file, not live traffic.

## IP Addressing Plan

| Device | Role | IP address | Example MAC address | Notes |
|---|---|---|---|---|
| Lab router | Gateway (lab only) | 192.168.56.1 | 02:00:00:00:00:01 | No upstream link |
| Control VM | Scanner | 192.168.56.10 | 02:00:00:00:00:0A | Runs Nmap |
| Analysis VM | Capture | 192.168.56.11 | 02:00:00:00:00:0B | Runs Wireshark |
| Target VM | Scan target | 192.168.56.30 | 02:00:00:00:00:1E | Owned lab host |
| SSH listener | Open port | 192.168.56.30:22 | — | Lab SSH service |
| HTTP test listener | Open port | 192.168.56.30:8000 | — | Simple local HTTP server |
| Closed port | Negative control | 192.168.56.30:60000 | — | No listener |
| Lab network | Isolated segment | 192.168.56.0/24 | — | Host-only, never bridged |

## Safety Requirements

- Scan only `192.168.56.30`, the lab host you own.
- Snapshot all VMs before the lab; restore in cleanup.
- Use only `labuser` / `Lab-Only-Password-123`.
- Never scan public IPs or unowned systems, never intercept third-party traffic, never bridge the lab to production.
- Use `-T2` or `-T3` and an explicit short port list. Do not use `-T4`, `-T5`, `-A`, or aggressive scripts.
- Analyse prepared PCAPs offline only.

## Initial Configuration

1. Start all three VMs and verify addresses with `ip -4 addr show`.
2. On the target VM, confirm listeners with `sudo ss -ltnp | grep -E ':(22|8000)\b'`. Start the HTTP test listener if needed: `python3 -m http.server 8000 --bind 192.168.56.30`.
3. Confirm port 60000 is closed with `sudo ss -ltnp | grep ':60000'` (no output expected).
4. On the analysis VM, start Wireshark on the lab interface with capture filter `tcp`.
5. Copy `portscan-lab.pcapng` into `~/lab-captures/` and verify with `capinfos portscan-lab.pcapng`.

## Step-by-Step Procedure

1. On the control VM, run the SYN scan: `sudo nmap -sS -T2 -p 22,8000,60000 192.168.56.30`.
2. Observe the analysis VM capture and stop it after the scan completes.
3. Apply the display filter `tcp.flags.syn == 1 && tcp.flags.ack == 0` and count the SYNs sent by the control VM.
4. Apply `tcp.flags.syn == 1 && tcp.flags.ack == 1` and confirm SYN-ACK replies came only from ports 22 and 8000.
5. Apply `tcp.flags.reset == 1` and confirm RST replies from port 60000.
6. On the control VM, run the connect scan: `nmap -sT -T2 -p 22,8000,60000 192.168.56.30`.
7. Capture this second scan in a separate file and confirm the handshake completes for open ports (SYN, SYN-ACK, ACK).
8. Compare the two scans: which one left half-open connections on the target, and which needed root?
9. Try `-F` and `--top-ports 10` on the lab target only, and note how the port list changes.

## Commands

```bash
# Half-open TCP SYN scan of three explicit lab ports (requires root)
sudo nmap -sS -T2 -p 22,8000,60000 192.168.56.30

# Full TCP connect scan of the same ports (no root required)
nmap -sT -T2 -p 22,8000,60000 192.168.56.30

# Fast scan of the 100 most common ports on the lab target only
sudo nmap -sS -T2 -F 192.168.56.30

# Scan the 10 most common ports on the lab target only
sudo nmap -sS -T2 --top-ports 10 192.168.56.30

# Confirm listeners on the target VM
sudo ss -ltnp
```

Purpose and syntax:

- `-sS` selects the TCP SYN scan; Nmap sends a SYN and waits for SYN-ACK (open), RST (closed), or nothing (filtered). It needs raw-socket privilege, hence `sudo` on your own VM.
- `-sT` selects the TCP connect scan; Nmap asks the operating system to complete a full three-way handshake with `connect()`. It works without root but is slower and noisier in logs.
- `-T2` is polite timing; `-T3` is the default. Never use `-T4` or `-T5` against systems you do not own.
- `-p 22,8000,60000` specifies an explicit port list; `-F` scans 100 common ports; `--top-ports 10` scans the ten most common ports.
- `ss -ltnp` lists listening TCP sockets on the target so you can predict the expected results.
- Privileges: `-sS` needs root; `-sT` does not; capture needs root or `wireshark` group.
- Expected errors: `You are not root` for `-sS` without `sudo`; `socket: Permission denied` means raw sockets are blocked; for `-sT` a closed port simply reports closed rather than an error.
- Verification: open ports must match the `ss` listener list, and the capture must show the expected flags.

```text
# Illustrative Nmap output (lab only, -sS)
Starting Nmap 7.94 ( https://nmap.org ) at 2026-11-23 12:10 UTC
Nmap scan report for 192.168.56.30
Host is up (0.00041s latency).

PORT      STATE  SERVICE
22/tcp    open   ssh
8000/tcp  open   http-alt
60000/tcp closed unknown

Nmap done: 1 IP address (1 host up) scanned in 1.20 seconds
```

```text
# Wireshark display filters for scan packets
tcp.flags.syn == 1 && tcp.flags.ack == 0        # SYN probes from the scanner
tcp.flags.syn == 1 && tcp.flags.ack == 1        # SYN-ACK replies from open ports
tcp.flags.reset == 1                            # RST replies from closed ports
ip.src == 192.168.56.10 && tcp.dstport == 22    # probes to one lab port
ip.addr == 192.168.56.10 && ip.addr == 192.168.56.30   # scan conversation
```

## Scripts

This Bash script scans only the lab target and saves text and XML output for comparison with the capture.

```bash
#!/usr/bin/env bash
# Authorized lab-only port scans with polite timing.
set -euo pipefail
TARGET="192.168.56.30"
PORTS="22,8000,60000"
OUT="$HOME/lab-reports"

mkdir -p "$OUT"
sudo nmap -sS -T2 -p "$PORTS" "$TARGET" -oN "$OUT/synscan.txt" -oX "$OUT/synscan.xml"
nmap -sT -T2 -p "$PORTS" "$TARGET" -oN "$OUT/connectscan.txt"
echo "Saved SYN and connect scan results in $OUT"
```

Explanation: `-oN` writes readable output and `-oX` writes XML; the two scans use the same port list so results can be compared directly. Run with `bash scan_ports.sh`. If `sudo` asks for a password, use the lab credential. Do not change `TARGET` to any address outside the lab.

## Expected Output

Illustrative comparison of the two scan types:

| Port | Listener on target | `-sS` result | `-sT` result |
|---|---|---|---|
| 22 | yes (SSH) | open | open |
| 8000 | yes (HTTP test) | open | open |
| 60000 | no | closed | closed |

The difference is in the packets, not the result: `-sS` stops after the SYN-ACK and sends a RST to tear down the half-open session, while `-sT` completes the handshake and then closes the connection normally. A filtered port would produce no reply at all in either scan.

## Packet-Level Explanation

The TCP header from RFC 793 contains the fields a port scan relies on.

| Field | Size (bytes) | Relevance to port scanning |
|---|---|---|
| Source Port | 2 | Scanner's ephemeral port, used to match replies |
| Destination Port | 2 | Port being probed |
| Sequence Number | 4 | Set by the scanner; echoes in the SYN-ACK |
| Acknowledgment Number | 4 | Set by the target in the SYN-ACK |
| Flags | 1 (plus NS) | SYN, ACK, RST determine the port state |
| Window Size | 2 | Target's advertised window, visible in the reply |
| Checksum | 2 | Must be valid for the target to process the probe |

The six Nmap flags used across this module behave as follows at the packet level:

| Flag | Packet-level behaviour | Typical privilege |
|---|---|---|
| `-sS` | Send SYN; SYN-ACK means open, RST means closed, silence means filtered; no full connection | root |
| `-sT` | Use `connect()` to complete the full handshake; successful connect means open | any user |
| `-sU` | Send a UDP probe; ICMP port unreachable means closed, a reply means open, silence means open\|filtered | root preferred |
| `-sV` | Send protocol-specific probes to open ports and match response signatures to versions | any user |
| `-O` | Send crafted TCP, UDP, and ICMP probes and fingerprint replies to guess the OS | root |
| `-Pn` | Skip host discovery and assume the target is up | any user |

In this lab the focus is `-sS` and `-sT`. The half-open scan is stealthier in application logs because the connection is never established, but it still leaves a packet trace and needs raw sockets. The connect scan is easier to run but every open port appears as a completed connection in service logs.

```mermaid
sequenceDiagram
    participant K as Scanner 192.168.56.10
    participant T as Target 192.168.56.30
    K->>T: SYN to port 22
    T->>K: SYN-ACK (open)
    K->>T: RST (tear down, -sS)
    K->>T: SYN to port 60000
    T->>K: RST (closed)
```

A defender expects scanning from an authorized vulnerability-management host and no scanning from ordinary user machines. Detection uses SYN rate per source and the number of distinct destination ports; mitigation includes firewall default-deny, rate limiting, and IDS rules described in [[Network-Signature-Based-Detection]]. These controls are discussed, not configured, here.

## Security Analysis

Port scanning is a double-edged technique: administrators use it to verify exposure, and attackers use it to map services. The evidence it leaves is strong: one source contacting many ports in a short interval is easy to spot in a PCAP or firewall log. The limitation is that results are ambiguous under firewalls and load balancers, and an unprivileged connect scan may be the only option on a locked-down machine, which changes the packet signature. Always pair a scan with ground truth from the target's own listener list, as this lab does.

## Verification

1. In Wireshark, confirm SYN-ACK replies appear only for ports 22 and 8000.
2. Confirm a RST reply from port 60000 and no SYN-ACK for it.
3. Compare Nmap's open ports with `sudo ss -ltnp` on the target VM.
4. For the `-sT` capture, confirm the full SYN, SYN-ACK, ACK sequence for an open port.
5. Confirm `-F` scanned 100 ports and `--top-ports 10` scanned ten, using Nmap's output summary.

## Troubleshooting

- `-sS` reports permission denied: run with `sudo` on your own control VM or grant raw-socket capability there only.
- All ports report filtered: a guest firewall may be dropping probes; check the target's firewall rules on the lab VM.
- No packets in the capture: confirm the analysis VM is on the same host-only segment and the capture filter is `tcp`.
- `-sT` results differ from `-sS`: the service may have started or stopped between scans; recheck `ss` on the target.
- Scan is slow: confirm `-T2` and that only one /24 network is involved; never speed up against unowned hosts.

## Cleanup

1. Stop the Wireshark capture and the HTTP test listener on the target with `Ctrl+C`.
2. Remove generated reports if no longer needed: `rm ~/lab-reports/synscan.txt ~/lab-reports/synscan.xml ~/lab-reports/connectscan.txt`.
3. Restore all VMs to the pre-lab snapshot so listeners and firewall settings return to baseline.
4. Confirm no scan or capture is running with `pgrep -a nmap` and `pgrep -a tshark`.

## Questions

1. Which reply indicates an open port in a SYN scan, and which indicates a closed port?
2. Why does `-sS` require root but `-sT` does not?
3. What extra packets does `-sT` send compared with `-sS` for an open port?
4. How does a filtered port differ from a closed port in the packet trace?
5. Why should you verify scan results against the target's own listener list?

## References

- [Nmap Reference Guide: Port Scanning Techniques](https://nmap.org/book/port-scanning.html) — Gordon Lyon (Fyodor), Nmap Project, current, Accessed 2026-11-23.
- [Nmap man page](https://nmap.org/man/en/man/nmap.html) — Nmap Project, current 7.9x, Accessed 2026-11-23.
- [RFC 793: Transmission Control Protocol](https://www.rfc-editor.org/rfc/rfc793) — J. Postel, IETF, September 1981, Accessed 2026-11-23.
- [Wireshark Display Filter Reference: TCP](https://www.wireshark.org/docs/dfref/t/tcp.html) — Wireshark Team, current, Accessed 2026-11-23.
- [NIST SP 800-115: Technical Guide to Information Security Testing and Assessment](https://doi.org/10.6028/NIST.SP.800-115) — NIST, September 2008, Accessed 2026-11-23.
- [ss(8) man page](https://man7.org/linux/man-pages/man8/ss.8.html) — Linux man-pages project, current, Accessed 2026-11-23.
