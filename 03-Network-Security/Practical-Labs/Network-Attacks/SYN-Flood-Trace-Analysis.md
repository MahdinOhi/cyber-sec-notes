---
title: SYN Flood Trace Analysis Lab
aliases:
  - SYN Flood PCAP Analysis
  - Half-Open Connection Analysis Lab
tags:
  - network-security
  - network-attacks
  - dos
  - pcap
  - lab
type: lab
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# SYN Flood Trace Analysis Lab

> [!info]+ Key idea
>
> A SYN flood exhausts a server's half-open connection table by sending many TCP SYN segments and never completing the handshake. In this lab you do not send any attack traffic. You analyse a prepared capture, measure the half-open pattern, then configure SYN cookies and rate limiting on a lab host and verify the settings.

## Title

SYN flood analysis from a prepared PCAP: measuring half-open connections, then configuring SYN cookies and rate limiting as defences.

## Objective

By the end of this lab you will be able to:

1. Explain the TCP three-way handshake and the backlog queue that a SYN flood exhausts.
2. Use TShark and Wireshark to identify SYN segments without matching ACKs in a prepared capture.
3. Calculate simple indicators such as SYN-to-SYN/ACK ratio and unique source IP count.
4. Configure SYN cookies and backlog settings on a lab host, and add a rate-limiting rule with nftables.
5. Explain how each defence changes the server's behaviour under the pattern seen in the trace.

The theory behind this exercise is in [[SYN-Flood]], [[TCP]], and [[Resource-Exhaustion]].

## Difficulty

Intermediate. You need to understand TCP flags and be comfortable with command-line packet analysis. No attack traffic is generated at any point.

## Learning Outcomes

After this lab you can recognise the packet signature of a SYN flood in a capture, distinguish it from a legitimate burst of connections, compute basic volume metrics, describe the kernel data structures involved in a half-open connection, and apply the two standard Linux mitigations. You will also be able to explain what a rate limit does and does not solve.

## Prerequisites

- [[TCP]] and the three-way handshake from `01-Networking-Fundamentals/`, including SYN, SYN/ACK, ACK, and the LISTEN/backlog states.
- Basic `tshark`/Wireshark use from `01-Networking-Fundamentals/Practical-Labs/Wireshark/`.
- Linux command-line basics and the ability to edit `/etc/sysctl.conf` or a `/etc/sysctl.d/` file with `sudo`.
- Familiarity with nftables from [[Configure-Nftables-Lab]] is helpful but not required; every command is explained here.

## Required Tools

- One Ubuntu 24.04 LTS VM (the analysis and defence host), user `labuser` / `Lab-Only-Password-123`.
- A prepared capture file `syn-flood-lab.pcap` supplied by the instructor, or one you captured earlier in an authorised lab. The file contains a mix of normal handshakes and a burst of SYNs with no completing ACKs.
- TShark and Wireshark (`sudo apt install tshark wireshark`).
- `nftables` 1.0.x (`sudo apt install nftables`) and `procps` for `sysctl`.
- A text editor.

## Lab Environment

> [!warning]+ Isolation is mandatory
>
> This lab uses a prepared PCAP and configuration changes on a VM you own. Take a snapshot (`syn-lab-clean`) before changing kernel or firewall settings. Never send SYN packets to a public IP or a third-party system, never run a flooding tool, and never use this capture to attack a real server. Keep the VM on a host-only network `192.168.56.0/24` and use only the dummy credentials `labuser` / `Lab-Only-Password-123`. The defence settings shown here are for a lab host, not a production tuning recommendation.

The prepared capture is placed at `~/syn-flood-lab.pcap`. It is analysed offline; no interface is put into promiscuous mode and no packets are transmitted.

## Network Topology

The capture represents a server under a SYN burst from many source addresses. The diagram shows what the trace records, not a live attack you will run.

```mermaid
flowchart LR
    subgraph TRACE["Prepared capture syn-flood-lab.pcap"]
        S1["Spoofed source A"] -->|"SYN, no ACK"| SRV["Lab server 192.168.56.80:443"]
        S2["Spoofed source B"] -->|"SYN, no ACK"| SRV
        S3["Spoofed source C"] -->|"SYN, no ACK"| SRV
        OK["Normal client 192.168.56.20"] -->|"SYN - SYN/ACK - ACK"| SRV
    end
    SRV -->|"SYN/ACK retransmits"| DROP["Unreachable / spoofed sources"]
```

The left three sources never complete the handshake, so the server keeps entries in its half-open (SYN-RECEIVED) state until timers expire. The normal client completes, illustrating the contrast you will measure.

## IP Addressing Plan

| Role | Address in trace | Port | Purpose in analysis |
|---|---|---|---|
| Lab server | `192.168.56.80` | `443` | Victim whose backlog is examined |
| Normal client | `192.168.56.20` | ephemeral | Baseline completing handshake |
| Burst sources | `192.168.56.101`–`192.168.56.254` | ephemeral | SYN-only sources in the prepared trace |
| Analysis host | `192.168.56.10` | — | Runs TShark and holds the PCAP |

These are illustrative addresses used by the prepared capture; adjust the filters to match the addresses actually present in your file. Every address stays inside `192.168.56.0/24`.

## Safety Requirements

- Do not generate SYN traffic. This lab is analysis and configuration only.
- Do not connect the analysis VM to a network where the settings could affect a real service; keep it on the host-only adapter.
- Snapshot before changing `sysctl` values or nftables rules, and record the original values so you can restore them.
- Treat the PCAP as evidence: copy it read-only, do not modify the original, and note its SHA-256 hash in your report.
- Never aim a capture, scan, or test at a public IP or a system you do not own.

## Initial Configuration

Copy the supplied capture to the analysis VM and record its identity:

```bash
# Purpose: place the prepared capture and record an integrity hash.
mkdir -p ~/syn-lab
cp /path/to/syn-flood-lab.pcap ~/syn-lab/syn-flood-lab.pcap
sha256sum ~/syn-lab/syn-flood-lab.pcap
capinfos ~/syn-lab/syn-flood-lab.pcap | head -20
```

Purpose: `sha256sum` produces a fingerprint so you can prove the evidence was not altered. `capinfos` (from Wireshark) reports packet count, duration, and capture filters. Expected output includes a 64-character hash and lines such as `Number of packets: 5000` and `Duration: 12 s`. A common error is `capinfos: command not found` — install the `wireshark-common` package.

Record current kernel settings before changing anything:

```bash
# Purpose: save the pre-change baseline for rollback and comparison.
sysctl net.ipv4.tcp_syncookies net.ipv4.tcp_max_syn_backlog net.ipv4.tcp_synack_retries
sudo nft list ruleset > ~/syn-lab/ruleset-before.txt
```

`sysctl` without `-w` only reads values. `nft list ruleset` prints the active firewall rules; redirecting to a file gives you a before-state to diff against.

## Step-by-Step Procedure

1. Open the capture in Wireshark and apply `tcp.flags.syn == 1 && tcp.flags.ack == 0`. This shows all initial SYNs.
2. Apply `tcp.flags.syn == 1 && tcp.flags.ack == 1` to see SYN/ACKs. Compare the two counts.
3. Apply `tcp.flags.reset == 1` to see whether the server sent RSTs in response to unmatched ACKs, a sign of spoofed sources.
4. Use TShark to count fields precisely (see Commands). Note the number of unique source IPs and whether source IPs are spread across many addresses.
5. Use the Wireshark "Conversations" view or a TShark field extraction to show that burst sources never send a completing ACK.
6. Detection exercise: write a short one-line conclusion stating the SYN/SYN-ACK ratio and whether the pattern matches a flood. Compare against the normal client at `192.168.56.20`.
7. Mitigation exercise A: enable SYN cookies with `sudo sysctl -w net.ipv4.tcp_syncookies=1` and raise the backlog with `sudo sysctl -w net.ipv4.tcp_max_syn_backlog=4096`. Explain that cookies let the server avoid allocating a backlog entry until the final ACK arrives.
8. Mitigation exercise B: add an nftables rate limit on new TCP connections to port 443 (see Scripts) so a single source cannot monopolise the listener.
9. Re-read the settings and the ruleset, and save them to `ruleset-after.txt`. Diff the before and after files.
10. Restore the original values in Cleanup.

## Commands

| Command | Purpose | Syntax and key flags | Privileges | Expected output / errors |
|---|---|---|---|---|
| `tshark -r FILE -Y FILTER -c N` | Analyse a capture offline | `-r` read file, `-Y` display filter, `-c` limit packets | User | Matching packet lines; `tshark: ... No such file` if path is wrong |
| `tshark -r FILE -Y FILTER -T fields -e FIELD` | Extract a field | `-e ip.src`, `-e tcp.flags`, etc. | User | One value per packet |
| `sort | uniq -c | sort -rn` | Count repeated values | Standard Unix pipeline | Sorted counts; useful for top talkers |
| `sysctl -a` / `sysctl NAME` | Read kernel parameters | No `-w` means read-only | User | `net.ipv4.tcp_syncookies = 1` |
| `sysctl -w NAME=VALUE` | Set a parameter at runtime | `-w` writes; `-p` loads a file at boot | `sudo` | `net.ipv4.tcp_syncookies = 1`; `Read-only file system` if `/proc` is mounted that way |
| `nft list ruleset` | Show active nftables rules | No arguments prints everything | `sudo` | Table/chain/rule listing |
| `nft add rule ...` | Insert a rule | `add rule` appends; `insert rule` prepends | `sudo` | No output on success; syntax errors print a caret |
| `diff -u before after` | Compare rulesets | `-u` unified format | User | Added lines prefixed with `+` |

Verification: after each `sysctl -w`, re-run `sysctl NAME` to confirm the value; after each `nft` command, re-run `nft list ruleset` and look for the new rule.

## Scripts

These TShark one-liners form the analysis script. Save them as `~/syn-lab/analyse.sh` and run with `bash analyse.sh`.

```bash
#!/usr/bin/env bash
# Purpose: extract simple SYN-flood indicators from the prepared capture.
PCAP="$HOME/syn-lab/syn-flood-lab.pcap"
echo "SYN (no ACK) count:"
tshark -r "$PCAP" -Y "tcp.flags.syn==1 && tcp.flags.ack==0" | wc -l
echo "SYN-ACK count:"
tshark -r "$PCAP" -Y "tcp.flags.syn==1 && tcp.flags.ack==1" | wc -l
echo "Top SYN sources:"
tshark -r "$PCAP" -Y "tcp.flags.syn==1 && tcp.flags.ack==0" \
  -T fields -e ip.src | sort | uniq -c | sort -rn | head -10
echo "Destination ports targeted:"
tshark -r "$PCAP" -Y "tcp.flags.syn==1 && tcp.flags.ack==0" \
  -T fields -e tcp.dstport | sort | uniq -c | sort -rn
```

`wc -l` counts lines, `uniq -c` counts duplicates, and `sort -rn` sorts numerically in reverse. The defensive rate-limit rule is applied with nftables:

```bash
# Purpose: limit new connections per source address to the lab listener.
sudo nft add table inet synlab
sudo nft add chain inet synlab input '{ type filter hook input priority 0; policy accept; }'
sudo nft add rule inet synlab input tcp dport 443 ct state new \
  meter synmeters { ip saddr limit rate over 10/second burst 20 packets } drop
```

Explanation: `ct state new` matches only the first packet of a connection (the SYN). The `meter` counts by source IP (`ip saddr`), and `limit rate over 10/second burst 20 packets` drops traffic exceeding that rate. `policy accept` keeps the chain from blocking anything else. This rule is illustrative lab tuning; a real deployment needs careful baselining to avoid dropping legitimate users.

## Expected Output

Illustrative output from `bash analyse.sh` (TShark 4.x, prepared capture):

```text
SYN (no ACK) count:
4820
SYN-ACK count:
184
Top SYN sources:
      1 192.168.56.101
      1 192.168.56.102
      ...
Destination ports targeted:
   4820 443
```

A SYN-to-SYN/ACK ratio near 26:1 with almost one packet per source address strongly indicates a spoofed SYN flood rather than normal load. If your capture shows roughly equal SYN and SYN-ACK counts, you are looking at a normal traffic sample and should ask the instructor for the flood capture.

## Packet-Level Explanation

The TCP header is defined by RFC 9293. The fields relevant to this lab are shown below.

| TCP field | Size | Normal handshake | SYN-flood signature |
|---|---|---|---|
| Source port | 2 bytes | Ephemeral, e.g. `49152` | Often random or scanned |
| Destination port | 2 bytes | `443` | Concentrated on one port |
| Sequence number | 4 bytes | Random initial sequence number | Random or constant |
| Acknowledgment number | 4 bytes | `0` in first SYN, then ISN+1 | `0` (no ACK ever sent) |
| Data offset | 4 bits | `5` (20-byte header) | Usually `5` |
| SYN flag | 1 bit | `1` in segment 1 | `1` |
| ACK flag | 1 bit | `0` in segment 1 | `0` |
| Window size | 2 bytes | Receiver window | Varies; sometimes zero |
| Checksum | 2 bytes | Valid | Usually valid, so filters cannot rely on it |

Normal behaviour: the server replies with SYN/ACK and moves the socket to SYN-RECEIVED, reserving backlog space until the client's ACK arrives. Abnormal behaviour: the ACK never arrives, so the entry persists and repeated SYNs from many sources consume the backlog. When the table is full, legitimate connections are refused. SYN cookies change this by encoding connection state into the SYN/ACK sequence number, so no backlog entry is allocated until the final ACK returns a valid cookie. Rate limiting reduces how many new connection attempts one source can create, but it does not replace cookies and can affect legitimate clients behind network address translation (NAT).

## Security Analysis

The root cause is that the TCP handshake requires the server to allocate state before the client proves it can receive the reply. The prerequisite is the ability to send many SYNs, typically with spoofed source addresses so replies go nowhere and the attacker's own address is not exposed. Impact is availability loss for the listening service and, if the host's resources are exhausted, wider instability.

Detection in this lab is capture-based: a high SYN-to-SYN/ACK ratio, many unique sources to one port, and a lack of completing ACKs. In production, detection also uses connection-table metrics and flow telemetry. Mitigation has three layers: SYN cookies remove the need for early state allocation; backlog tuning raises the threshold; rate limiting reduces the arrival rate from any single source. None of these alone stops a large distributed flood — that requires upstream filtering, anycast capacity, or a scrubbing service, which are architecture topics beyond this lab.

## Verification

- The analysis script reports far more SYNs than SYN/ACKs for the burst sources.
- `sysctl net.ipv4.tcp_syncookies` returns `1` after the change.
- `sysctl net.ipv4.tcp_max_syn_backlog` returns `4096` after the change.
- `sudo nft list ruleset` shows the `synmeters` meter and drop rule under table `inet synlab`.
- `diff -u ruleset-before.txt ruleset-after.txt` shows only the intended additions.
- No packet was transmitted by the analysis VM; confirm with `sudo tcpdump -i enp0s8` during the lab (no output expected).

## Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| `tshark` finds no SYN packets | Wrong capture file or filter syntax | Check `capinfos` and use exactly `tcp.flags.syn==1 && tcp.flags.ack==0` |
| Counts look normal | Instructor gave the baseline capture | Ask for the flood capture; do not create one |
| `sysctl -w` fails | Missing root or hardened `/proc` | Use `sudo`; if still denied, change the value in a snapshot-only test VM |
| nftables reports "meter" syntax error | Older nftables version | Check `nft --version`; use a simpler `limit rate` rule without a meter on older releases |
| Ruleset diff shows unexpected rules | Another service changed the firewall | Stop the service on the lab VM or work from a clean snapshot |

## Cleanup

1. Restore kernel values: `sudo sysctl -w net.ipv4.tcp_syncookies=0` (or the original value you recorded) and `sudo sysctl -w net.ipv4.tcp_max_syn_backlog=128`.
2. Remove the lab table: `sudo nft delete table inet synlab`.
3. Confirm with `sudo nft list ruleset` and `sysctl` that the state matches `ruleset-before.txt`.
4. Keep `syn-flood-lab.pcap` and your analysis notes only inside the lab; delete the virtual environment or scripts if not required for a report.
5. Shut down the VM and restore the `syn-lab-clean` snapshot.

## Questions

1. Why does the server allocate backlog space before receiving the final ACK?
2. What does a SYN cookie encode, and when does the server allocate a real socket?
3. Why does source-address spoofing make the attack harder to trace?
4. What does the `meter` rule add beyond a simple `limit rate` rule?
5. Which mitigation addresses the root cause, and which only reduces the rate?

## References

- [RFC 9293: Transmission Control Protocol](https://www.rfc-editor.org/rfc/rfc9293) — IETF, 2022. Accessed 2026-11-23.
- [RFC 4987: TCP SYN Flooding Attacks and Common Mitigations](https://www.rfc-editor.org/rfc/rfc4987) — IETF, 2007. Accessed 2026-11-23.
- [nftables wiki: Meters](https://wiki.nftables.org/wiki-nftables/index.php/Meters) — netfilter project, current. Accessed 2026-11-23.
- [Wireshark User Guide](https://www.wireshark.org/docs/wsug_html_chunked/) — Wireshark, current. Accessed 2026-11-23.
- [TShark man page](https://www.wireshark.org/docs/man-pages/tshark.html) — Wireshark, current. Accessed 2026-11-23.
- [Linux `sysctl` documentation](https://www.kernel.org/doc/html/latest/admin-guide/sysctl/net.html) — Linux kernel documentation, current. Accessed 2026-11-23.
