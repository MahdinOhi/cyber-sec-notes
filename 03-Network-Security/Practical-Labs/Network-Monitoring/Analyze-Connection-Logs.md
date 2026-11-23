---
title: Analyze Connection Logs
aliases:
  - Connection Log Analysis Lab
  - Zeek conn.log Deep Dive
tags:
  - network-security
  - monitoring
  - zeek
  - logs
  - lab
type: lab
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# Analyze Connection Logs

> [!info]+ Key idea
>
> Connection logs summarise every flow as one row: who talked to whom, on which port, for how long, and how it ended. This lab teaches you to analyse Zeek `conn.log` from lab traffic on `192.168.56.0/24` to find normal patterns, failed connections, and signs of scanning.

> [!warning]+ Isolated lab only
>
> Analyse only traffic from an isolated Ubuntu VM on the private range `192.168.56.0/24`. Never capture third-party traffic and never scan public IPs. Any scanning exercise must target only your own lab server at `192.168.56.30`.

## Title

Deep Analysis of Zeek Connection Logs from Lab Traffic

## Objective

Use `conn.log` to reconstruct lab activity, calculate traffic statistics, and identify suspicious patterns such as many rejected connections. You will correlate connection records with DNS and HTTP logs and document findings with evidence.

## Difficulty

Intermediate to advanced. Requires familiarity with Zeek logs and basic scripting.

## Learning Outcomes

After this lab you can:

1. Explain what one `conn.log` row represents.
2. Interpret connection states such as `SF`, `S0`, `REJ`, and `RSTO`.
3. Compute basic traffic statistics from log fields.
4. Detect a simple port-scan pattern in connection logs.
5. Correlate a connection with its DNS and HTTP records using `uid`.

## Prerequisites

- Completed [[Use-Zeek-for-Connections]] with `conn.log`, `dns.log`, and `http.log` available.
- Basic [[TCP]] knowledge, especially the three-way handshake and resets.
- Familiarity with [[Connection-Monitoring]] and [[Network-Log-Analysis]].
- Python 3.11+ or `awk` for analysis.

## Required Tools

| Tool | Purpose | Assumed version |
|---|---|---|
| Zeek logs | Source data | 6.x |
| `zeek-cut` | Select columns | bundled |
| `awk`, `sort`, `uniq` | Shell analysis | bundled |
| Python 3 | Structured analysis | 3.11+ |
| `nmap` (optional) | Generate a lab-only scan for pattern practice | 7.9x |
| `jq` (optional) | Parse Zeek JSON logs if enabled | 1.6+ |

## Lab Environment

The monitoring VM at `192.168.56.10` holds Zeek logs from a capture of client `192.168.56.20` and server `192.168.56.30`. The log set includes normal HTTP connections, DNS lookups, and at least one failed TCP attempt. If you want to practise scan detection, run a selected Nmap scan against the lab server only, with explicit permission implied by ownership of that VM.

## Network Topology

```mermaid
flowchart LR
    CL["Lab client 192.168.56.20"] -->|"normal and test traffic"| SW["Internal virtual switch (isolated)"]
    SV["Lab server 192.168.56.30"] --> SW
    SW --> MON["Monitoring VM 192.168.56.10 ens160"]
    MON --> Z["Zeek writes conn.log, dns.log, http.log"]
    Z --> AN["Analysis: states, ports, byte counts"]
    AN --> COR["Correlate on uid"]
    COR --> FIND["Documented findings"]
```

Normal traffic and deliberately generated test traffic enter the same pipeline. Analysis separates them using fields rather than assumptions.

## IP Addressing Plan

| Device | Interface | IP address | Role |
|---|---|---|---|
| Host machine | `vboxnet0` | `192.168.56.1` | Virtual gateway, no guest DHCP |
| Monitoring VM | `ens160` | `192.168.56.10` | Stores and analyses Zeek logs |
| Lab client | `ens160` | `192.168.56.20` | Source of connections |
| Lab server | `ens160` | `192.168.56.30` | Destination of connections |
| Subnet | — | `192.168.56.0/24` | Isolated internal network only |

## Safety Requirements

- All analysis data must come from `192.168.56.0/24`.
- Never capture third-party traffic and never scan public IPs.
- If using Nmap, scan only `192.168.56.30` and keep the port range small.
- Do not copy logs outside the lab; they contain internal activity.
- Take a snapshot before running any scan so the lab can be restored.

## Initial Configuration

Copy the logs into a working directory and inspect their structure:

```bash
mkdir -p ~/conn-analysis
cp ~/zeek-lab/conn.log ~/zeek-lab/dns.log ~/zeek-lab/http.log ~/conn-analysis/ 2>/dev/null || true
head -10 ~/conn-analysis/conn.log
```

`mkdir -p` creates the directory; `cp` copies available logs; `head -10` shows the directive lines and first rows. Expected output includes a `#fields` line listing field names. If files are missing, complete [[Use-Zeek-for-Connections]] first.

## Step-by-Step Procedure

### Step 1: View connection records in a compact form

```bash
cd ~/conn-analysis
zeek-cut ts id.orig_h id.orig_p id.resp_h id.resp_p proto service conn_state duration orig_bytes resp_bytes < conn.log | head -20
```

Purpose: see the essential fields for each flow. Expected output is rows with lab addresses, protocol, state, duration, and byte counts. `orig_bytes` and `resp_bytes` count payload bytes in each direction.

### Step 2: Count connections by state

```bash
zeek-cut conn_state < conn.log | grep -v '^#' | sort | uniq -c | sort -nr
```

Purpose: understand how flows ended. Expected output includes counts for `SF` (normal SYN/FIN), `S0` (no reply), and `REJ` (rejected). A large number of `S0` or `REJ` states toward one host suggests scanning or a service problem.

### Step 3: Count destination ports

```bash
zeek-cut id.resp_p < conn.log | grep -v '^#' | sort -n | uniq -c | sort -nr | head -15
```

Purpose: see which services were contacted. Expected output shows port 80 for HTTP and 53 for DNS, plus any test port you used. Many distinct destination ports from one source is a classic scan indicator.

### Step 4: Compute byte and duration statistics

Save as `conn_stats.py`:

```python
#!/usr/bin/env python3
"""Compute simple statistics from a Zeek conn.log file."""
import statistics

fields, durations, sent = [], [], []
with open("conn.log", encoding="utf-8") as fh:
    for line in fh:
        if line.startswith("#fields"):
            fields = line.split()[1:]
            continue
        if line.startswith("#"):
            continue
        row = dict(zip(fields, line.rstrip("\n").split("\t")))
        try:
            durations.append(float(row.get("duration", 0)))
            sent.append(int(row.get("orig_bytes", 0)))
        except ValueError:
            continue
print(f"connections={len(durations)}")
print(f"mean_duration={statistics.mean(durations):.3f}s")
print(f"total_bytes_sent={sum(sent)}")
print(f"max_bytes_sent={max(sent)}")
```

The script learns field positions from the `#fields` directive, extracts `duration` and `orig_bytes`, and computes mean, total, and maximum. Purpose: quantify activity rather than eyeball it. Run with `python3 conn_stats.py`. Expected output is four lines. A `ZeroDivisionError` means no valid rows were parsed; check the field names.

### Step 5: Correlate a connection with DNS and HTTP

```bash
UID=$(zeek-cut uid id.resp_p < conn.log | grep -w 80 | head -1 | cut -f1)
echo "Connection UID: $UID"
grep -w "$UID" conn.log dns.log http.log | head -10
```

`zeek-cut uid id.resp_p` prints UID and port pairs; `grep -w 80` finds an HTTP connection; `cut -f1` extracts the UID. Purpose: use the shared identifier to join logs. Expected output shows the same UID in `conn.log` and `http.log`, and possibly in `dns.log` if a lookup preceded the request. If no match appears, choose a different UID.

### Step 6: Generate and detect a lab-only scan pattern (optional)

On the client VM, run a small scan against the lab server only:

```bash
nmap -sT -p 20-30 --max-rate 10 192.168.56.30
```

`-sT` performs a TCP connect scan, `-p 20-30` limits the port range, `--max-rate 10` slows it down, and the target is the lab server only. Purpose: produce a pattern of many connection attempts. Expected output lists closed ports. After capture, re-run step 3; you should see many distinct destination ports and many `REJ` states from `192.168.56.20` to `192.168.56.30`. Never widen the target or rate.

## Commands

Core commands: `zeek-cut <fields> < conn.log`, `sort | uniq -c` (counts), `python3 conn_stats.py` (statistics), `grep -w "$UID" conn.log dns.log http.log` (correlation), and the optional `nmap -sT -p 20-30 --max-rate 10 192.168.56.30` lab scan. No `sudo` is needed for log analysis; Nmap may need privileges depending on scan type, though `-sT` usually does not.

## Scripts

The `conn_stats.py` script above is the main artefact. A shell alternative for the most basic statistic is:

```bash
awk -F '\t' '/^#/ {next} {s+=$2; n++} END {printf "connections=%d mean_bytes=%.0f\n", n, s/n}' <(zeek-cut id.orig_h orig_bytes < conn.log)
```

This is fragile because field positions vary by Zeek version; the Python script that reads `#fields` is preferred. Purpose: show that simple statistics need only a few lines of code. Expected output resembles the Python result for connections and mean bytes.

## Expected Output

Illustrative `conn_stats.py` output (invented lab data):

```text
connections=23
mean_duration=0.412s
total_bytes_sent=5821
max_bytes_sent=940
```

Illustrative state counts:

```text
17 SF
 4 REJ
 2 S0
```

All numbers are illustrative examples for teaching, not measurements from a real network.

### Connection State Table

| State | Meaning | Typical packet evidence |
|---|---|---|
| `SF` | Normal establishment and termination | SYN, SYN-ACK, ACK, then FIN exchange |
| `S0` | Connection attempt with no reply | SYN sent, no SYN-ACK observed |
| `REJ` | Connection rejected | SYN followed by RST from destination |
| `RSTO` | Reset by originator | RST sent by the connection initiator |
| `RSTR` | Reset by responder | RST sent by the destination |
| `SH` | Handshake only, closed abnormally | SYN, SYN-ACK, ACK, then incomplete close |

These states summarise TCP behaviour defined in RFC 793. They are labels assigned by Zeek, not fields in a packet header.

## Packet-Level Explanation

Each connection state corresponds to observed packet flags. For `SF`, Zeek sees a SYN from `192.168.56.20`, a SYN-ACK from `192.168.56.30`, an ACK, data, and a FIN-ACK exchange. For `REJ`, the server replies to the SYN with a TCP RST because no service listens on that port; that reset is visible in the packet capture and becomes `conn_state` `REJ`. For `S0`, no reply arrives at all, so the connection remains half-open. Byte counts come from TCP payload lengths, not header lengths, and the `service` field is inferred from ports and parsed payload. When scanning produces one SYN per port, the log shows many rows with distinct `id.resp_p` values and `REJ` states from the same source, which is the pattern you detected.

## Security Analysis

Connection logs reveal reconnaissance that signatures may miss, because a scan may not match any known exploit rule. Horizontal scanning (many hosts, one port) and vertical scanning (one host, many ports) leave different shapes in the data: many destination addresses versus many destination ports. In this lab the scan is limited to one lab server and a small port range, so impact is nil. In production, repeated `S0` and `REJ` states from one source would justify investigation, but could also indicate a broken monitor or misconfigured client. Correlate with [[Port-Scanning]] knowledge, host logs, and asset context. Because connection logs omit payload, they are privacy-friendlier than full captures but less useful for content-based investigations.

## Verification

You have succeeded when:

- `conn.log` contains only lab addresses.
- State and port counts are produced without errors.
- `conn_stats.py` prints valid statistics.
- At least one `uid` is found in both `conn.log` and `http.log`.
- If the optional scan was run, many rejected connections to distinct ports are visible.

## Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| `#fields` missing | Log truncated or wrong file | Re-copy from Zeek directory |
| `ZeroDivisionError` in script | No parsed rows | Verify field names and file path |
| No `uid` match across logs | Chose a UDP connection | Select a port 80 TCP connection |
| No `REJ` states | No failed connection generated | Run the lab-only scan |
| Nmap shows all ports closed | No services listening | Expected; pattern still appears in logs |

## Cleanup

Remove the working directory and stop any capture:

```bash
sudo pkill -f 'zeek -i' || true
rm -rf ~/conn-analysis
```

`pkill` stops live Zeek; `rm -rf` deletes only the analysis directory. This is destructive, so confirm the path. No service configuration was changed, so no further rollback is required.

## Questions

1. What does a `conn_state` of `REJ` indicate about the destination host?
2. How can port counts reveal a vertical scan?
3. Why are byte counts taken from payload rather than headers?
4. What is the purpose of the `uid` field in correlation?
5. Why might `S0` states have an innocent explanation?

## References

- [Zeek conn.log Documentation](https://docs.zeek.org/en/master/logs/conn.html) — Zeek Project, current (6.x). Accessed 2026-11-23.
- [RFC 793: Transmission Control Protocol](https://www.rfc-editor.org/rfc/rfc793) — IETF, 1981. Accessed 2026-11-23.
- [NIST SP 800-94: Guide to Intrusion Detection and Prevention Systems](https://doi.org/10.6028/NIST.SP.800-94) — NIST, 2007. Accessed 2026-11-23.
- [Nmap Reference Guide](https://nmap.org/book/man.html) — Nmap Project, current (7.9x). Accessed 2026-11-23.
- [Python statistics Module Documentation](https://docs.python.org/3/library/statistics.html) — Python Software Foundation, current (3.11+). Accessed 2026-11-23.
- [Wireshark User Guide](https://www.wireshark.org/docs/wsug_html_chunked/) — Wireshark Foundation, current. Accessed 2026-11-23.
