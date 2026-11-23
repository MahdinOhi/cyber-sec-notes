---
title: Identifying Service Versions on a Lab Network
aliases:
  - Service Version Lab
  - Nmap -sV Lab
  - Version Detection Lab
tags:
  - network-security
  - reconnaissance
  - nmap
  - service-enumeration
  - lab
type: lab
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# Identifying Service Versions on a Lab Network

> [!info]+ Key idea
>
> Nmap's version detection (`-sV`) sends small protocol-specific probes to open ports and matches the responses against a signature database, while OS detection (`-O`) fingerprints the way a host replies to crafted packets. Both go beyond "is the port open" but leave a clear packet trace.

## Title

Identifying Service Versions and Operating System Hints on Authorized Lab Hosts

## Objective

You will run Nmap version and OS detection against your own lab server, capture the probe traffic, and explain how responses are matched to service and operating-system fingerprints. You will verify the results against the server's own configuration and describe the defensive implications.

## Difficulty

Intermediate to Advanced.

## Learning Outcomes

- [ ] Run `nmap -sV` with light intensity and polite timing against a lab host.
- [ ] Explain how version probes work at the packet level and how banners are matched.
- [ ] Run `nmap -O` on a lab host and list the TCP/IP fields used in OS fingerprinting.
- [ ] Explain what `-Pn` changes when combined with version detection.
- [ ] Verify detected versions against the service's own configuration.
- [ ] Complete verification and cleanup steps.

## Prerequisites

- [[Service-Enumeration]] and [[OS-Fingerprinting]] — the theory notes for version and OS identification.
- [[Banner-Grabbing]] — how text banners reveal software versions.
- The selected port scan lab in this directory for `-sS` and `-sT` basics.
- [[TCP]] — flag and header field familiarity.

## Required Tools

| Tool | Purpose | Assumption |
|---|---|---|
| Nmap 7.9x with `nmap-services` and `nmap-os-db` | Version and OS detection | Installed on the control VM |
| Wireshark or `tshark` | Capture probes and replies | On the analysis VM |
| `ssh -V`, `python3 --version` | Ground truth on the server | Ubuntu 24.04 |
| Prepared PCAP | `service-version-lab.pcapng` | On the analysis VM |

## Lab Environment

Use a control VM, an analysis VM, and a target VM on a host-only `192.168.56.0/24` network with no bridge to production. The target runs an SSH service and a simple HTTP test service. Only the target at `192.168.56.30` is scanned, with light version intensity and polite timing. Take snapshots and use `labuser` / `Lab-Only-Password-123`.

> [!warning]+ Authorized use only
>
> Scan only your own lab target. Never scan public IPs or unowned systems, never use aggressive scripts (`-A`, `-sC`) against any system in this lab, never intercept third-party traffic, and never bridge the lab to production. Use `-T2`, `--version-light`, and an explicit port list.

## Network Topology

```mermaid
flowchart LR
    K["Control VM 192.168.56.10<br/>Nmap -sV -O"]
    A["Analysis VM 192.168.56.11<br/>Wireshark"]
    S["Target VM 192.168.56.30<br/>SSH + HTTP test service"]
    SW["Isolated host-only switch<br/>192.168.56.0/24"]
    P["Prepared PCAP<br/>service-version-lab.pcapng"]
    K --- SW
    A --- SW
    S --- SW
    P -.->|"offline study"| A
```

The control VM sends version probes to open lab ports; the analysis VM records them. The prepared PCAP is read offline only.

## IP Addressing Plan

| Device | Role | IP address | Example MAC address | Notes |
|---|---|---|---|---|
| Lab router | Gateway (lab only) | 192.168.56.1 | 02:00:00:00:00:01 | No upstream link |
| Control VM | Scanner | 192.168.56.10 | 02:00:00:00:00:0A | Runs Nmap |
| Analysis VM | Capture | 192.168.56.11 | 02:00:00:00:00:0B | Runs Wireshark |
| Target VM | Scan target | 192.168.56.30 | 02:00:00:00:00:1E | Ubuntu 24.04 lab VM |
| SSH service | Open port | 192.168.56.30:22 | — | Version to be detected |
| HTTP test service | Open port | 192.168.56.30:8000 | — | Python 3 HTTP server |
| Lab network | Isolated segment | 192.168.56.0/24 | — | Host-only, never bridged |

## Safety Requirements

- Scan only `192.168.56.30`, a lab host you own.
- Snapshot all VMs before the lab; restore in cleanup.
- Use only `labuser` / `Lab-Only-Password-123`.
- Never scan public IPs or unowned systems, never intercept third-party traffic, never bridge the lab to production.
- Use `-T2`, `--version-light`, and explicit ports. Do not use `-A`, `-sC`, or aggressive scripts.
- Analyse prepared PCAPs offline only.

## Initial Configuration

1. Start all three VMs and verify addresses with `ip -4 addr show`.
2. On the target, record ground truth: `ssh -V`, `python3 --version`, and `cat /etc/os-release | head -5`.
3. Confirm listeners with `sudo ss -ltnp | grep -E ':(22|8000)\b'`.
4. On the analysis VM, start Wireshark on the lab interface with capture filter `host 192.168.56.30`.
5. Copy `service-version-lab.pcapng` into `~/lab-captures/` and verify with `capinfos service-version-lab.pcapng`.

## Step-by-Step Procedure

1. On the control VM, run light version detection: `sudo nmap -sV --version-light -T2 -p 22,8000 192.168.56.30`.
2. Observe the analysis VM capture; stop it after the scan completes.
3. Apply the display filter `ip.addr == 192.168.56.30` and identify frames that carry application-layer data after the handshake.
4. For the SSH port, expand the SSH protocol section and read the banner string sent by the server.
5. For the HTTP port, use Follow → TCP Stream to read the HTTP response headers, which often include a Server field.
6. Run OS detection: `sudo nmap -O -T2 192.168.56.30` and record Nmap's OS guess with its accuracy figure.
7. In the capture, look for probes to unusual ports and ICMP replies used by OS fingerprinting.
8. Run `sudo nmap -sV -Pn --version-light -T2 -p 22 192.168.56.30` and confirm that no discovery probes precede the version probes.
9. Compare the detected versions with the ground truth you recorded in Initial Configuration.

## Commands

```bash
# Light version detection on two explicit lab ports
sudo nmap -sV --version-light -T2 -p 22,8000 192.168.56.30

# OS detection on the lab target
sudo nmap -O -T2 192.168.56.30

# Version detection with host discovery disabled
sudo nmap -sV -Pn --version-light -T2 -p 22 192.168.56.30

# Ground truth on the target VM
ssh -V
python3 --version
cat /etc/os-release | head -5
```

Purpose and syntax:

- `-sV` enables version detection: after finding open ports, Nmap sends probes and matches responses to entries in its service signature database.
- `--version-light` limits the number of probes, making the scan less intrusive; it is the polite choice for a lab with default services.
- `-O` enables OS detection using TCP/IP fingerprinting; it requires root because Nmap crafts unusual packets.
- `-Pn` tells Nmap to skip host discovery and assume the target is up, so no ARP or ICMP discovery probes are sent first.
- `-T2` sets polite timing; `-p` limits the port list.
- `ssh -V` and `python3 --version` print the actual installed versions on the target for verification.
- Privileges: `-sV` works unprivileged but may report fewer details; `-O` needs root.
- Expected errors: `Warning: OSScan results may be unreliable` is common in virtual machines whose TCP/IP stack behaves like the host's; `Version detection skipped` means the port was not found open in the earlier phase.
- Verification: the reported SSH and HTTP versions should match the ground-truth commands, allowing for the fact that a banner may show a library version rather than the package version.

```text
# Illustrative Nmap output (lab only, -sV)
PORT     STATE SERVICE VERSION
22/tcp   open  ssh     OpenSSH 9.6p1 Ubuntu 3ubuntu13.x (protocol 2.0)
8000/tcp open  http    Python 3.11.x SimpleHTTPServer

# Illustrative OS detection line
OS details: Linux 5.15 - 6.8 (or a virtualised Linux kernel)
```

```text
# Wireshark display filters for version and OS probes
ip.addr == 192.168.56.30                    # all traffic with the target
ssh.protocol                                # SSH banner messages
http.response && http.server                # HTTP responses with a Server header
icmp.type == 8 || icmp.type == 0            # ICMP used by some OS probes
tcp.flags.syn == 1 && tcp.flags.ack == 0 && tcp.window_size == 0  # unusual probe pattern
```

Display filters change only the view. Do not confuse them with capture filters such as `host 192.168.56.30`, which decide what is recorded.

## Scripts

This Bash script collects version information with light intensity, saves it, and prints the ground truth alongside the Nmap result on the same lab VM.

```bash
#!/usr/bin/env bash
# Lab-only version detection plus ground-truth comparison.
set -euo pipefail
TARGET="192.168.56.30"
OUT="$HOME/lab-reports"

mkdir -p "$OUT"
sudo nmap -sV --version-light -T2 -p 22,8000 "$TARGET" -oN "$OUT/versions.txt"
echo "--- Nmap result ---"
grep -E '^(22|8000)/tcp' "$OUT/versions.txt" || true
echo "--- Ground truth on target VM (run there separately) ---"
echo "ssh -V ; python3 --version ; cat /etc/os-release"
```

Explanation: `-oN` saves Nmap's text output; `grep` extracts only the two port lines for a compact comparison. Run the ground-truth commands on the target VM, not the scanner. Run with `bash identify_versions.sh`. If `grep` finds nothing, the ports were not detected as open; recheck the listeners.

## Expected Output

Illustrative comparison:

| Port | Detected service | Ground truth | Agreement |
|---|---|---|---|
| 22 | OpenSSH 9.6p1 Ubuntu | `ssh -V` reports OpenSSH 9.6p1 | yes |
| 8000 | Python 3.11.x SimpleHTTP | `python3 --version` reports 3.11.x | yes |
| OS | Linux 5.15–6.8 (virtualised) | `/etc/os-release` Ubuntu 24.04 | plausible |

OS detection in a VM is frequently approximate because virtualisation changes packet timing and IP identification behaviour. Treat `-O` output as a hint, not a fact, and verify with host logs where you are authorized to do so.

## Packet-Level Explanation

Version detection depends on application-layer bytes carried inside TCP segments, so the TCP header still determines how the probe is delivered.

| TCP field | Size (bytes) | Relevance to version detection |
|---|---|---|
| Source Port | 2 | Scanner's ephemeral port, used to match probe replies |
| Destination Port | 2 | Open port being probed, e.g. 22 or 8000 |
| Sequence Number | 4 | Orders probe data in the stream |
| Acknowledgment Number | 4 | Acknowledges the service's response |
| PSH flag | 1 bit | Often set when probe data is pushed to the application |
| Window Size | 2 | Also contributes to OS fingerprinting |
| Options | variable | MSS, timestamps, and window scale are fingerprinted by `-O` |

The six core Nmap flags behave as follows at the packet level:

| Flag | Packet-level behaviour | Typical privilege |
|---|---|---|
| `-sS` | Send SYN; SYN-ACK means open, RST means closed, silence means filtered; no full connection | root |
| `-sT` | Use `connect()` to complete the full handshake; successful connect means open | any user |
| `-sU` | Send a UDP probe; ICMP port unreachable means closed, a reply means open, silence means open\|filtered | root preferred |
| `-sV` | Send protocol-specific probes to open ports and match response signatures to versions | any user |
| `-O` | Send crafted TCP, UDP, and ICMP probes and fingerprint replies to guess the OS | root |
| `-Pn` | Skip host discovery and assume the target is up | any user |

For `-sV`, the packet flow is: handshake, a small probe from Nmap, a response from the service containing a banner or headers, then signature matching in Nmap. For `-O`, Nmap sends a series of crafted probes whose IP TTL, TCP window size, options, and ICMP behaviour are compared to a database. No exploit is sent; these are observation probes.

```mermaid
sequenceDiagram
    participant K as Scanner 192.168.56.10
    participant T as Target 192.168.56.30
    K->>T: TCP handshake to port 22
    K->>T: small probe / banner request
    T->>K: SSH banner "SSH-2.0-OpenSSH_9.6p1..."
    Note over K: match banner to nmap-service-probes database
```

A defender expects version probes from authorized asset-management scanners and a corresponding log entry on the service. Unexpected probes from user machines are suspicious because they usually precede exploitation. Detection relies on service logs, banner-request patterns, and IDS signatures; mitigation includes disabling unnecessary banners, patching services found by scans, and restricting scanning to approved hosts. These defences are discussed in [[Network-Signature-Based-Detection]] and are not configured in this lab.

## Security Analysis

Version detection converts a port number into a software identity, which is valuable for both defenders and attackers: defenders use it to find unpatched systems, attackers use it to choose exploits. The limitation is that banners can be changed or suppressed, virtualised stacks confuse OS detection, and aggressive probing can crash fragile services, which is why this lab uses `--version-light`. Always confirm findings with authoritative host data before acting on them.

## Verification

1. In Wireshark, find the SSH banner in the TCP stream and confirm it matches the version reported by Nmap.
2. For the HTTP service, confirm the response headers are visible with `http.response && http.server`.
3. Run `ssh -V` and `python3 --version` on the target and compare with the scan result.
4. Confirm the `-Pn` run produced no ARP or ICMP discovery frames before the version probes.
5. Note the OS detection accuracy figure and record that it is an estimate.

## Troubleshooting

- No versions reported: the port may have been filtered; confirm with `-sT` on the lab target or check `ss`.
- OS detection says unreliable: expected in virtual machines; record it as a hint and rely on host configuration.
- Capture shows only TCP handshakes: the capture filter may be too narrow or probes were sent from another interface; use `host 192.168.56.30`.
- `nmap: command not found`: install Nmap on the lab control VM with `sudo apt install nmap`.
- Version differs from ground truth: the banner may report a linked library version rather than the package version; state the discrepancy rather than guessing.

## Cleanup

1. Stop the Wireshark capture and the HTTP test listener on the target with `Ctrl+C`.
2. Remove generated reports if no longer needed: `rm ~/lab-reports/versions.txt`.
3. Restore all VMs to the pre-lab snapshot.
4. Confirm no scan or capture is running with `pgrep -a nmap` and `pgrep -a tshark`.

## Questions

1. What information does `-sV` add beyond a port scan?
2. Why is `--version-light` appropriate for an authorized lab scan?
3. Which packet fields does `-O` fingerprint to guess an operating system?
4. Why is OS detection less reliable inside virtual machines?
5. How can a defender reduce the usefulness of banner grabbing?

## References

- [Nmap Reference Guide: Version Detection](https://nmap.org/book/version-detection.html) — Gordon Lyon (Fyodor), Nmap Project, current, Accessed 2026-11-23.
- [Nmap Reference Guide: OS Detection](https://nmap.org/book/osdetect.html) — Gordon Lyon (Fyodor), Nmap Project, current, Accessed 2026-11-23.
- [Nmap man page](https://nmap.org/man/en/man/nmap.html) — Nmap Project, current 7.9x, Accessed 2026-11-23.
- [RFC 793: Transmission Control Protocol](https://www.rfc-editor.org/rfc/rfc793) — J. Postel, IETF, September 1981, Accessed 2026-11-23.
- [Wireshark User Guide](https://www.wireshark.org/docs/wsug_html_chunked/) — Wireshark Team, current 4.x, Accessed 2026-11-23.
- [NIST SP 800-115: Technical Guide to Information Security Testing and Assessment](https://doi.org/10.6028/NIST.SP.800-115) — NIST, September 2008, Accessed 2026-11-23.
