---
title: Network Monitoring Scripts
aliases:
  - Monitoring Script Collection
  - Python Network Checks
tags:
  - network-security
  - automation
  - monitoring
  - python
type: tool
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# Network Monitoring Scripts

> [!info]+ Key idea
>
> Small, focused monitoring scripts are often more useful than a large framework. This note collects three complete lab tools: an ICMP reachability checker, an SNMP bandwidth sampler, and a Zeek connection-rate reporter. Each has explicit dependencies, lab-only scope, documented output, and a verification step.

## 1. Shared Conventions

All three scripts:

- Assume Python 3.11+ and run inside a virtual environment.
- Target only `192.168.56.0/24`, `10.0.0.0/24`, or `172.16.0.0/16`.
- Use `argparse` for inputs with safe defaults.
- Print illustrative output that is clearly labelled in this note.
- Are read-only with respect to network configuration; active probes are limited and lab-only.

```bash
# Purpose: one-time environment setup for the three scripts.
python3 -m venv ~/monitor-venv
source ~/monitor-venv/bin/activate
python -m pip install scapy
# The SNMP script uses only the standard library plus the 'snmpget' command.
```

> [!warning]+ Lab-only active probes
>
> Script 1 sends ICMP echo requests and Script 2 polls a device. Keep both inside your isolated lab. Never probe public IPs or networks you do not own. Take a snapshot before running new tools and know how to stop them.

## 2. Script 1: ICMP Reachability Checker

Purpose: check whether lab hosts respond to ICMP and report loss and RTT. This verifies basic reachability and provides a simple latency signal ([[Latency-Monitoring]]).

```python
#!/usr/bin/env python3
"""Illustrative: ICMP reachability check for authorised lab hosts only."""
import argparse
import ipaddress
import statistics
from scapy.all import IP, ICMP, sr

LAB_NETS = [
    ipaddress.ip_network("192.168.56.0/24"),
    ipaddress.ip_network("10.0.0.0/24"),
    ipaddress.ip_network("172.16.0.0/16"),
]

def in_lab(text):
    """True only if text is a single IP inside an allowed lab network."""
    try:
        addr = ipaddress.ip_address(text)
    except ValueError:
        return False
    return any(addr in net for net in LAB_NETS)

def probe(target, count):
    """Send 'count' ICMP echoes and return round-trip times in ms."""
    times = []
    for seq in range(count):
        pkt = IP(dst=target) / ICMP(id=0x1234, seq=seq)
        replies, _ = sr(pkt, timeout=1, verbose=0)
        for sent, received in replies:
            rtt_ms = (received.time - sent.time) * 1000
            times.append(rtt_ms)
    return times

def main():
    parser = argparse.ArgumentParser(description="Lab ICMP reachability check")
    parser.add_argument("--target", required=True, help="lab host IP")
    parser.add_argument("--count", type=int, default=3, help="echo requests")
    args = parser.parse_args()
    if not in_lab(args.target):
        raise SystemExit("REFUSED: target is outside authorised lab ranges")
    times = probe(args.target, args.count)
    if not times:
        print(f"{args.target}: no replies (host down, filtered, or ICMP blocked)")
        return
    print(f"{args.target}: {len(times)}/{args.count} replies, "
          f"avg RTT {statistics.mean(times):.2f} ms")
    print(f"  min={min(times):.2f} ms max={max(times):.2f} ms")

if __name__ == "__main__":
    main()
```

Explanation: `in_lab` uses `ipaddress` so a public IP or malformed string is rejected before any packet is sent. `probe` sends one echo at a time with `sr` and computes RTT from Scapy packet timestamps. `statistics.mean` gives the average; min and max reveal jitter. Privileges: root or CAP_NET_RAW. Execution: `sudo ~/monitor-venv/bin/python icmp-check.py --target 192.168.56.20 --count 3`. Expected output (illustrative): `192.168.56.20: 3/3 replies, avg RTT 0.48 ms`. Errors: "REFUSED" confirms the guard works; zero replies can mean a host firewall. Verification: compare with `ping -c 3 192.168.56.20`. Security implications: ICMP is active traffic; lab only. Cleanup: none; no files are written.

## 3. Script 2: SNMP Bandwidth Sampler

Purpose: read a 64-bit interface byte counter twice and compute bits per second ([[Bandwidth-Monitoring]], [[Network-Telemetry]]). Uses the `snmpget` command from net-snmp rather than adding a Python dependency.

```python
#!/usr/bin/env python3
"""Illustrative: sample an SNMP counter twice and compute bps."""
import argparse
import ipaddress
import subprocess
import time

OID = "1.3.6.1.2.1.31.1.1.1.6.2"  # ifHCInOctets.2, 64-bit input bytes
LAB_NET = ipaddress.ip_network("192.168.56.0/24")

def in_lab(text):
    try:
        return ipaddress.ip_address(text) in LAB_NET
    except ValueError:
        return False

def get_counter(host, user, auth, priv):
    """Return the integer value of the OID from snmpget, or None on error."""
    cmd = ["snmpget", "-v3", "-l", "authPriv", "-u", user,
           "-a", "SHA", "-A", auth, "-x", "AES", "-X", priv, host, OID]
    try:
        result = subprocess.run(cmd, capture_output=True, text=True,
                                check=True, timeout=10)
    except (FileNotFoundError, subprocess.CalledProcessError,
            subprocess.TimeoutExpired):
        return None
    # Output ends with 'Counter64: 125000000'; take the last token.
    return int(result.stdout.strip().split()[-1])

def main():
    parser = argparse.ArgumentParser(description="Sample interface bandwidth")
    parser.add_argument("--host", required=True, help="lab device IP")
    parser.add_argument("--interval", type=int, default=60, help="seconds")
    parser.add_argument("--user", default="labuser")
    parser.add_argument("--auth", required=True, help="auth passphrase (lab only)")
    parser.add_argument("--priv", required=True, help="priv passphrase (lab only)")
    args = parser.parse_args()
    if not in_lab(args.host):
        raise SystemExit("REFUSED: host is outside the lab network")

    first = get_counter(args.host, args.user, args.auth, args.priv)
    if first is None:
        raise SystemExit("ERROR: snmpget failed; check SNMPv3 settings")
    time.sleep(args.interval)
    second = get_counter(args.host, args.user, args.auth, args.priv)
    if second is None:
        raise SystemExit("ERROR: second snmpget failed")
    if second < first:
        raise SystemExit("ERROR: counter wrapped; use a 64-bit counter")
    bps = (second - first) * 8 / args.interval
    print(f"{args.host} input rate over {args.interval}s: {bps:,.0f} bps "
          f"({bps / 1e6:.2f} Mbps)")

if __name__ == "__main__":
    main()
```

Explanation: `subprocess.run` uses a list of arguments, avoiding shell injection. The passphrases come from arguments in this lab example; for anything beyond a lab, read them from environment variables ([[Secrets-Management]]). Taking the last token of `snmpget` output parses the counter value. The wrap check prevents a negative rate if a 32-bit counter is used. Privileges: none for the script; SNMPv3 credentials are required on the device. Execution: `python snmp-bps.py --host 192.168.56.1 --interval 60 --auth 'Lab-Only-Password-123' --priv 'Lab-Only-Password-123'`. Expected output (illustrative): `192.168.56.1 input rate over 60s: 1,666,666 bps (1.67 Mbps)`. Errors: timeout means UDP/161 is blocked or SNMP is disabled; authentication failure means credentials are wrong. Verification: run two manual `snmpget` calls and repeat the calculation. Security implications: SNMPv3 with authPriv is used; never use v1/v2c community strings. Cleanup: no files written.

## 4. Script 3: Zeek Connection-Rate Reporter

Purpose: read `conn.log` and report connections per source and per minute, a direct input to baselines ([[Traffic-Baselines]]) and anomaly detection ([[Network-Anomaly-Detection]]).

```python
#!/usr/bin/env python3
"""Illustrative: Zeek conn.log connection-rate summary, standard library only."""
import argparse
from collections import Counter
from pathlib import Path

REQUIRED = {"ts", "id.orig_h", "id.resp_h"}

def read_rows(path):
    """Yield dictionaries using the #fields header."""
    fields = None
    with Path(path).open(encoding="utf-8", errors="replace") as handle:
        for line in handle:
            if line.startswith("#fields"):
                fields = line.rstrip("\n").split("\t")[1:]
                if not REQUIRED.issubset(set(fields)):
                    raise ValueError("conn.log missing required fields")
                continue
            if line.startswith("#") or fields is None:
                continue
            values = line.rstrip("\n").split("\t")
            if len(values) == len(fields):
                yield dict(zip(fields, values))

def main():
    parser = argparse.ArgumentParser(description="Zeek connection rates")
    parser.add_argument("--log", required=True, help="path to conn.log")
    parser.add_argument("--top", type=int, default=10)
    args = parser.parse_args()
    per_source = Counter()
    per_minute = Counter()
    for row in read_rows(args.log):
        per_source[row["id.orig_h"]] += 1
        minute = int(float(row["ts"])) // 60
        per_minute[minute] += 1
    print("Top sources by connection count:")
    for ip, count in per_source.most_common(args.top):
        print(f"  {ip}: {count}")
    if per_minute:
        peak = max(per_minute.values())
        print(f"Peak minute: {peak} connections")
        print(f"Total minutes observed: {len(per_minute)}")

if __name__ == "__main__":
    main()
```

Explanation: `REQUIRED.issubset(...)` fails clearly if the Zeek version changed the fields. `int(float(row["ts"])) // 60` converts the timestamp to a minute bucket. `Counter.most_common` ranks sources. Privileges: read access to the log. Execution: `python conn-rate.py --log /tmp/zeeklogs/conn.log --top 10`. Expected output (illustrative): `192.168.56.10: 842` under top sources and `Peak minute: 120 connections`. Errors: missing `#fields` header raises a ValueError; empty log produces zero counts. Verification: compare total connections with `grep -vc '^#' conn.log`. Security implications: logs contain internal addresses; protect output. Cleanup: no files written.

## 5. Scheduling and Operational Practice

```bash
# Purpose: run the Zeek report every 10 minutes from cron (lab host only).
# Edit with: crontab -e
*/10 * * * * ~/monitor-venv/bin/python ~/scripts/conn-rate.py \
  --log /tmp/zeeklogs/conn.log --top 10 >> /tmp/conn-rate.log 2>&1
# Expected output: none; the log file accumulates timestamped reports.
# Verification: tail /tmp/conn-rate.log after 10 minutes.
```

When scheduling, redirect both stdout and stderr, avoid hard-coded secrets, and add logging so failures are visible. Stagger jobs to avoid overloading the collector.

> [!tip]+ Start read-only
>
> All three scripts observe or probe gently. That is intentional: monitoring should not make the problem worse. Add remediation only after the data is trusted and a human approval step exists.

## 6. Limitations

- ICMP can be blocked, so reachability checks are not definitive.
- SNMP counters require a correctly configured SNMPv3 agent and 64-bit counters.
- The Zeek parser assumes TSV logs and a stable `#fields` header.
- Cron has no built-in deduplication; pair with [[Security-Alert-Automation]] for that.
- None of these scripts stores historical data; add a time-series store for trending.

## References

- [Scapy Documentation](https://scapy.readthedocs.io/en/latest/) — Scapy project, current. Accessed 2026-11-23.
- [Net-SNMP Documentation](http://www.net-snmp.org/docs/) — Net-SNMP project, current. Accessed 2026-11-23.
- [Zeek Documentation: conn.log](https://docs.zeek.org/en/master/logs/conn.html) — Zeek, current. Accessed 2026-11-23.
- [Python Documentation: argparse](https://docs.python.org/3/library/argparse.html) — Python Software Foundation, current. Accessed 2026-11-23.
- [RFC 2863: The Interfaces Group MIB](https://www.rfc-editor.org/rfc/rfc2863) — IETF, 2000. Accessed 2026-11-23.
