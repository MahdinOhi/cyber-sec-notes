---
title: Comparing TCP and UDP Scanning
aliases:
  - TCP vs UDP Scanning Lab
  - Nmap UDP Scan Lab
  - -sU vs -sS Lab
tags:
  - network-security
  - reconnaissance
  - nmap
  - udp
  - lab
type: lab
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# Comparing TCP and UDP Scanning

> [!info]+ Key idea
>
> TCP scanning reads clear replies: a SYN-ACK means open and a RST means closed. UDP scanning is harder because an open port often stays silent, so Nmap reports open|filtered unless the service answers, and a closed port is identified only by an ICMP port-unreachable reply.

## Title

Comparing TCP SYN, TCP Connect, and UDP Scans on an Authorized Lab Host

## Objective

You will scan the same small set of ports on your own lab server with `-sS`, `-sT`, and `-sU`, capture the traffic, and compare the replies each technique produces. You will explain why UDP results are less certain, how ICMP type 3 code 3 determines a closed UDP port, and what a defender observes in each case.

## Difficulty

Intermediate to Advanced.

## Learning Outcomes

- [ ] Run `-sS`, `-sT`, and `-sU` against an explicit lab port list with polite timing.
- [ ] Compare the packet exchanges for open and closed ports across the three scan types.
- [ ] Explain why an unanswered UDP probe leads to the open|filtered state.
- [ ] Identify ICMP type 3 code 3 replies in a capture.
- [ ] Explain the packet-level behaviour of `-sS`, `-sT`, `-sU`, `-sV`, `-O`, and `-Pn`.
- [ ] Complete verification and cleanup steps.

## Prerequisites

- [[TCP-vs-UDP]] — the comparison of the two transports.
- [[UDP]] and [[ICMP]] — datagram delivery and error messages.
- The port scan lab in this directory for `-sS` and `-sT` practice.
- [[Port-Scanning]] — the theory of scan types and port states.

## Required Tools

| Tool | Purpose | Assumption |
|---|---|---|
| Nmap 7.9x | TCP and UDP scanning | Installed on the control VM |
| Wireshark or `tshark` | Capture and compare scan packets | On the analysis VM |
| `ss -lunp` | List lab UDP listeners on the target | Linux `iproute2` |
| Prepared PCAP | `udp-scan-lab.pcapng` | On the analysis VM |

## Lab Environment

Use a control VM, an analysis VM, and a target VM on a host-only `192.168.56.0/24` network with no bridge to production. The target runs a lab UDP echo service on port 9000 and a TCP service on port 8000; unlisted ports are closed. Only the target at `192.168.56.30` is scanned, with a tiny port list and polite timing. Take snapshots and use `labuser` / `Lab-Only-Password-123`.

> [!warning]+ Authorized use only
>
> Scan only your own lab target. Never scan public IPs or unowned systems, never intercept third-party traffic, never bridge the lab to production. Use `-T2`/`-T3`, explicit ports, and no aggressive scripts or `-T4`/`-T5`. UDP scanning can be slow; keep the port list to two or three entries. Analyse the prepared PCAP offline only.

## Network Topology

```mermaid
flowchart LR
    K["Control VM 192.168.56.10<br/>Nmap -sS / -sT / -sU"]
    A["Analysis VM 192.168.56.11<br/>Wireshark"]
    S["Target VM 192.168.56.30<br/>TCP 8000 + UDP 9000"]
    SW["Isolated host-only switch<br/>192.168.56.0/24"]
    P["Prepared PCAP<br/>udp-scan-lab.pcapng"]
    K --- SW
    A --- SW
    S --- SW
    P -.->|"offline study"| A
```

The analysis VM sees each scan's probes and replies on the same isolated segment.

## IP Addressing Plan

| Device | Role | IP address | Example MAC address | Notes |
|---|---|---|---|---|
| Lab router | Gateway (lab only) | 192.168.56.1 | 02:00:00:00:00:01 | No upstream link |
| Control VM | Scanner | 192.168.56.10 | 02:00:00:00:00:0A | Runs Nmap |
| Analysis VM | Capture | 192.168.56.11 | 02:00:00:00:00:0B | Runs Wireshark |
| Target VM | Scan target | 192.168.56.30 | 02:00:00:00:00:1E | Owned lab host |
| TCP test service | Open TCP port | 192.168.56.30:8000 | — | Python HTTP server |
| UDP echo service | Open UDP port | 192.168.56.30:9000 | — | `nc -u -l -p 9000` |
| Closed UDP port | Negative control | 192.168.56.30:9100 | — | No listener |
| Lab network | Isolated segment | 192.168.56.0/24 | — | Host-only, never bridged |

## Safety Requirements

- Scan only `192.168.56.30`, a lab host you own.
- Snapshot all VMs before the lab; restore in cleanup.
- Use only `labuser` / `Lab-Only-Password-123`.
- Never scan public IPs or unowned systems, never intercept third-party traffic, never bridge the lab to production.
- Use `-T2`/`-T3` and explicit port lists; no `-T4`, `-T5`, or aggressive scripts.
- Analyse prepared PCAPs offline only.

## Initial Configuration

1. Start all three VMs and verify addresses with `ip -4 addr show`.
2. On the target, start the TCP listener: `python3 -m http.server 8000 --bind 192.168.56.30`.
3. On the target, start the UDP echo listener: `nc -u -l -p 9000`.
4. Confirm listeners with `sudo ss -ltnp | grep ':8000'` and `sudo ss -lunp | grep ':9000'`.
5. On the analysis VM, start Wireshark on the lab interface with capture filter `host 192.168.56.30`.
6. Copy `udp-scan-lab.pcapng` into `~/lab-captures/` and verify with `capinfos udp-scan-lab.pcapng`.

## Step-by-Step Procedure

1. Run the SYN scan: `sudo nmap -sS -T2 -p 8000,9100 192.168.56.30`. Note port 8000 open and 9100 closed.
2. Run the connect scan: `nmap -sT -T2 -p 8000,9100 192.168.56.30`. Confirm the same states.
3. Run the UDP scan: `sudo nmap -sU -T2 -p 9000,9100 192.168.56.30`. This may take longer; be patient and do not increase timing.
4. In Wireshark, stop the capture and apply the filter `udp.port == 9000 || udp.port == 9100`.
5. Apply `icmp.type == 3 && icmp.code == 3` and confirm the closed UDP port generated port-unreachable replies.
6. Compare the UDP open port result: because the echo service may not reply to Nmap's probe, Nmap may report open|filtered rather than open.
7. Run `sudo nmap -sU -sV --version-light -T2 -p 9000 192.168.56.30` to see whether a version probe elicits a reply that resolves the ambiguity.
8. Open the prepared PCAP and repeat the filters offline; compare its results with your live capture.
9. Write a short table comparing the three scan types for an open and a closed port.

## Commands

```bash
# TCP SYN scan of two explicit lab ports
sudo nmap -sS -T2 -p 8000,9100 192.168.56.30

# TCP connect scan of the same ports
nmap -sT -T2 -p 8000,9100 192.168.56.30

# UDP scan of two explicit lab ports (may be slow)
sudo nmap -sU -T2 -p 9000,9100 192.168.56.30

# UDP scan with light version probing to resolve ambiguity
sudo nmap -sU -sV --version-light -T2 -p 9000 192.168.56.30

# Ground truth on the target
sudo ss -ltnp | grep ':8000'
sudo ss -lunp | grep ':9000'
```

Purpose and syntax:

- `-sS` is the TCP SYN scan: SYN-ACK means open, RST means closed, no reply means filtered.
- `-sT` is the TCP connect scan: it completes the handshake using `connect()` and reports open when the connection succeeds.
- `-sU` is the UDP scan: Nmap sends a UDP probe; an ICMP port-unreachable reply means closed, an application reply means open, and silence means open|filtered.
- `-sV --version-light` adds a small number of version probes that sometimes elicit a reply from a UDP service, resolving open|filtered.
- `-T2` is polite timing; `-p` limits the port list.
- `ss -ltnp` and `ss -lunp` list TCP and UDP listeners on the target for ground truth.
- Privileges: `-sS`, `-sU`, and `-O` need root; `-sT` and `-sV` work unprivileged.
- Expected errors: `WARNING: -sU is slow` is informational; `socket: Permission denied` means raw-socket privilege is missing; a timeout warning for a UDP port is expected.
- Verification: TCP states must match the `ss -ltnp` list, and closed UDP ports must produce ICMP type 3 code 3 in the capture.

```text
# Illustrative Nmap UDP output (lab only)
PORT      STATE         SERVICE
9000/udp  open|filtered unknown
9100/udp  closed        unknown
```

```text
# Wireshark display filters for scan comparison
tcp.flags.syn == 1 && tcp.flags.ack == 0        # TCP SYN probes
tcp.flags.syn == 1 && tcp.flags.ack == 1        # TCP SYN-ACK replies
udp.port == 9000 || udp.port == 9100            # UDP probes and replies
icmp.type == 3 && icmp.code == 3                # UDP port unreachable
ip.src == 192.168.56.10 && ip.dst == 192.168.56.30   # scanner to target
```

## Scripts

This Bash script runs only the small lab scan set and saves each result for side-by-side comparison.

```bash
#!/usr/bin/env bash
# Authorized lab-only comparison of TCP and UDP scan outputs.
set -euo pipefail
TARGET="192.168.56.30"
OUT="$HOME/lab-reports"

mkdir -p "$OUT"
sudo nmap -sS -T2 -p 8000,9100 "$TARGET" -oN "$OUT/tcp-syn.txt"
nmap    -sT -T2 -p 8000,9100 "$TARGET" -oN "$OUT/tcp-connect.txt"
sudo nmap -sU -T2 -p 9000,9100 "$TARGET" -oN "$OUT/udp.txt"

echo "--- TCP SYN ---";  grep -E '^(8000|9100)/tcp' "$OUT/tcp-syn.txt"  || true
echo "--- TCP connect ---"; grep -E '^(8000|9100)/tcp' "$OUT/tcp-connect.txt" || true
echo "--- UDP ---";      grep -E '^(9000|9100)/udp' "$OUT/udp.txt"       || true
```

Explanation: each scan writes a separate normal-output file; `grep` extracts just the port lines so differences are easy to see. Run with `bash compare_scans.sh`. If the UDP scan seems to hang, wait with polite timing rather than increasing speed; you may press Ctrl+C and use the prepared PCAP instead.

## Expected Output

Illustrative comparison:

| Scan | Open example | Closed example | Certainty |
|---|---|---|---|
| `-sS` port 8000 | open (SYN-ACK) | port 9100 closed (RST) | high |
| `-sT` port 8000 | open (full handshake) | port 9100 closed (RST) | high |
| `-sU` port 9000 | open\|filtered (no reply) | port 9100 closed (ICMP type 3 code 3) | lower for open |

The key lesson is that TCP gives a positive reply for an open port, while UDP often does not. A closed UDP port is actually easier to confirm than an open one because the host actively sends an error.

## Packet-Level Explanation

TCP and UDP headers from RFC 793 and RFC 768 determine what a scan can observe.

| Field | TCP (RFC 793) | UDP (RFC 768) |
|---|---|---|
| Source Port | 2 bytes | 2 bytes |
| Destination Port | 2 bytes | 2 bytes |
| Sequence Number | 4 bytes | absent |
| Acknowledgment Number | 4 bytes | absent |
| Flags | SYN, ACK, RST, FIN, etc. | absent |
| Header Length | 4-bit data offset | fixed 8-byte header |
| Window Size | 2 bytes | absent |
| Checksum | 2 bytes | 2 bytes |
| Length | implied by IP | 2-byte datagram length |

Because TCP has flags, a scanner gets a positive open signal (SYN-ACK). Because UDP has no flags or handshake, an open port can remain silent; only an application reply or an ICMP error resolves the state.

The six core Nmap flags behave as follows at the packet level:

| Flag | Packet-level behaviour | Typical privilege |
|---|---|---|
| `-sS` | Send SYN; SYN-ACK means open, RST means closed, silence means filtered; no full connection | root |
| `-sT` | Use `connect()` to complete the full handshake; successful connect means open | any user |
| `-sU` | Send a UDP probe; ICMP port unreachable means closed, a reply means open, silence means open\|filtered | root preferred |
| `-sV` | Send protocol-specific probes to open ports and match response signatures to versions | any user |
| `-O` | Send crafted TCP, UDP, and ICMP probes and fingerprint replies to guess the OS | root |
| `-Pn` | Skip host discovery and assume the target is up | any user |

For a closed UDP port, the target sends an ICMP destination-unreachable message with type 3 and code 3 (port unreachable), defined in RFC 792. The ICMP payload normally includes the offending IP header and the first eight bytes of the UDP datagram, which is how Nmap matches the error to its probe.

```mermaid
sequenceDiagram
    participant K as Scanner 192.168.56.10
    participant T as Target 192.168.56.30
    K->>T: UDP probe to port 9100
    T->>K: ICMP type 3 code 3 (port unreachable)
    Note over K: state = closed
    K->>T: UDP probe to port 9000
    T-->>K: no reply
    Note over K: state = open|filtered
```

A defender expects UDP scans to be slower and to generate ICMP errors from the target. Detection uses the same rate-and-port statistics as TCP scanning plus ICMP error rates; mitigation includes rate limiting, firewall default-deny, and restricting ICMP error generation on untrusted interfaces. These controls are discussed in [[Network-Signature-Based-Detection]] and are not configured here.

## Security Analysis

TCP and UDP scanning answer different questions with different confidence. TCP results are usually definitive; UDP results are often probabilistic, which is why defenders should not treat open|filtered as confirmed exposure. The limitation of UDP scanning is its speed and its dependence on the service replying, so an open port that ignores unknown probes will look identical to a filtered one. Corroborate UDP findings with the target's own `ss -lunp` output or an authorized configuration review before drawing conclusions.

## Verification

1. In Wireshark, confirm a SYN-ACK from TCP port 8000 and a RST from TCP port 9100.
2. Apply `icmp.type == 3 && icmp.code == 3` and confirm the closed UDP port produced port-unreachable replies.
3. Confirm the UDP open port either replied (open) or stayed silent (open|filtered) and that Nmap's state matches the capture.
4. Compare the three saved output files and confirm the TCP results agree while the UDP result is less certain.
5. Confirm the prepared PCAP shows the same ICMP error pattern.

## Troubleshooting

- UDP scan takes too long: keep the port list to two or three entries and use `-T2`; do not switch to faster timing.
- UDP port reports open|filtered: this is expected for a service that ignores unknown probes; try `-sV --version-light` or verify with `ss` on the target.
- No ICMP errors in the capture: a host firewall may suppress them; check the target's firewall on the lab VM.
- TCP and UDP results conflict with `ss`: the service may have started or stopped; recheck ground truth immediately after the scan.
- Permission error: run `-sS`, `-sU`, and `-O` with `sudo` on your own control VM.

## Cleanup

1. Stop the Wireshark capture and any running scan.
2. Stop the two lab listeners on the target with `Ctrl+C`.
3. Remove generated reports if no longer needed: `rm ~/lab-reports/tcp-syn.txt ~/lab-reports/tcp-connect.txt ~/lab-reports/udp.txt`.
4. Restore all VMs to the pre-lab snapshot.
5. Confirm no scan, capture, or listener is running with `pgrep -a nmap`, `pgrep -a tshark`, and `pgrep -a nc`.

## Questions

1. Why does a TCP SYN scan give a more certain answer than a UDP scan?
2. Which ICMP type and code indicate a closed UDP port?
3. What does open|filtered mean, and why is it ambiguous?
4. How can `-sV` help resolve a UDP open|filtered result?
5. Why should UDP scan findings be verified against the target's own configuration?

## References

- [Nmap Reference Guide: Port Scanning Techniques](https://nmap.org/book/port-scanning.html) — Gordon Lyon (Fyodor), Nmap Project, current, Accessed 2026-11-23.
- [Nmap man page](https://nmap.org/man/en/man/nmap.html) — Nmap Project, current 7.9x, Accessed 2026-11-23.
- [RFC 768: User Datagram Protocol](https://www.rfc-editor.org/rfc/rfc768) — J. Postel, IETF, August 1980, Accessed 2026-11-23.
- [RFC 793: Transmission Control Protocol](https://www.rfc-editor.org/rfc/rfc793) — J. Postel, IETF, September 1981, Accessed 2026-11-23.
- [RFC 792: Internet Control Message Protocol](https://www.rfc-editor.org/rfc/rfc792) — J. Postel, IETF, September 1981, Accessed 2026-11-23.
- [Wireshark Display Filter Reference: ICMP](https://www.wireshark.org/docs/dfref/i/icmp.html) — Wireshark Team, current, Accessed 2026-11-23.
