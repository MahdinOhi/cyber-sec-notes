---
title: Log Analysis Automation
aliases:
  - Automated Log Parsing
  - Zeek Log Parser Script
tags:
  - network-security
  - automation
  - logs
  - python
type: tool
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# Log Analysis Automation

> [!info]+ Key idea
>
> Log analysis automation parses large volumes of device and Zeek logs, extracts the fields that matter, and produces summaries or alerts without manual reading. A well-designed script is deterministic, version-aware, and explicit about what it could not parse. This note builds a reusable Zeek log parser and shows how to extend it to detection rules.

## 1. Why Automate Log Analysis

A single lab host can produce thousands of Zeek log lines per hour; an enterprise produces billions. Humans cannot read that volume. Automation provides:

- Aggregation: counts by source, destination, state, or domain.
- Detection: rules applied consistently to every line.
- Trending: outputs that feed baselines ([[Traffic-Baselines]]).
- Evidence: timestamped reports for investigations ([[Network-Log-Analysis]]).

## 2. Design Principles

- Parse the `#fields` header to find column positions; never hard-code indices without checking.
- Skip comment lines but remember that they carry metadata.
- Fail visibly on unreadable or empty files.
- Emit structured output (CSV or JSON) so other tools can consume it.
- Keep detection rules separate from parsing code so rules can be updated independently.

> [!note]+ Log formats change
>
> Zeek field sets differ between versions and scripts. A parser should validate that required fields exist and report an error if not, instead of producing wrong numbers.

## 3. Dependencies and Environment

```bash
python3 -m venv ~/loglab-venv
source ~/loglab-venv/bin/activate
# No third-party packages needed; standard library only.
python --version   # expect 3.11+
```

## 4. Complete Documented Script: Zeek Log Parser and Detector

```python
#!/usr/bin/env python3
"""Illustrative: parse Zeek TSV logs and flag simple suspicious patterns.

Read-only. Dependencies: Python 3.11+ standard library.
Expected log layout: Zeek 6.x conn.log and dns.log, tab separated.
"""
import argparse
import csv
import json
from collections import Counter, defaultdict
from pathlib import Path

REQUIRED_CONN = {"ts", "id.orig_h", "id.resp_h", "conn_state", "orig_bytes", "resp_bytes"}
REQUIRED_DNS = {"ts", "id.orig_h", "query", "rcode_name", "qtype_name"}

def read_zeek(path, required):
    """Yield dict rows using the #fields header; raise on missing fields."""
    fields = None
    with Path(path).open(encoding="utf-8", errors="replace") as handle:
        for line in handle:
            if line.startswith("#fields"):
                fields = line.rstrip("\n").split("\t")[1:]
                missing = required - set(fields)
                if missing:
                    raise ValueError(f"{path}: missing fields {sorted(missing)}")
                continue
            if line.startswith("#"):
                continue
            if fields is None:
                raise ValueError(f"{path}: no #fields header")
            values = line.rstrip("\n").split("\t")
            if len(values) == len(fields):
                yield dict(zip(fields, values))

def audit_conn(path, syn_threshold):
    """Report connection states and hosts with many failed connections."""
    states = Counter()
    failures = Counter()
    for row in read_zeek(path, REQUIRED_CONN):
        states[row["conn_state"]] += 1
        if row["conn_state"] in {"S0", "REJ", "RSTOS0", "SH"}:
            failures[row["id.orig_h"]] += 1
    flagged = {ip: n for ip, n in failures.items() if n >= syn_threshold}
    return dict(states), flagged

def audit_dns(path, nx_threshold):
    """Report NXDOMAIN ratio per client in dns.log."""
    totals = Counter()
    nx = Counter()
    for row in read_zeek(path, REQUIRED_DNS):
        totals[row["id.orig_h"]] += 1
        if row["rcode_name"] == "NXDOMAIN":
            nx[row["id.orig_h"]] += 1
    ratios = {}
    for ip, total in totals.items():
        if total >= 20:
            ratio = nx[ip] / total
            if ratio >= nx_threshold:
                ratios[ip] = round(ratio, 2)
    return ratios

def main():
    parser = argparse.ArgumentParser(description="Analyse Zeek logs")
    parser.add_argument("--conn", help="path to conn.log")
    parser.add_argument("--dns", help="path to dns.log")
    parser.add_argument("--syn-threshold", type=int, default=50)
    parser.add_argument("--nx-threshold", type=float, default=0.4)
    parser.add_argument("--json", action="store_true", help="emit JSON")
    args = parser.parse_args()

    report = {}
    if args.conn:
        states, flagged = audit_conn(args.conn, args.syn_threshold)
        report["connection_states"] = states
        report["hosts_with_many_failures"] = flagged
    if args.dns:
        report["high_nxdomain_ratio"] = audit_dns(args.dns, args.nx_threshold)

    if args.json:
        print(json.dumps(report, indent=2, sort_keys=True))
    else:
        for section, value in report.items():
            print(f"[{section}]")
            if isinstance(value, dict):
                for key, val in sorted(value.items()):
                    print(f"  {key}: {val}")
            print()

if __name__ == "__main__":
    main()
```

Line-by-line explanation of important parts:

- `REQUIRED_CONN` and `REQUIRED_DNS` define the fields the script relies on; this makes version mismatch explicit.
- `read_zeek` is a generator: it reads the file line by line and yields dictionaries, so memory use stays low even for large logs.
- On a `#fields` line, the header is split by tab and the first token (`#fields`) is dropped with `[1:]`.
- `missing = required - set(fields)` uses set difference to report exactly which fields are absent.
- `dict(zip(fields, values))` pairs header names with values, so code uses names such as `row["conn_state"]` instead of fragile indices.
- `errors="replace"` prevents a single bad byte from crashing the parser.
- `audit_conn` counts states and hosts with many failed states; the threshold is an argument, not a constant, which makes tuning easy.
- `audit_dns` requires at least 20 queries before computing a ratio, avoiding false alerts from hosts with one or two queries.
- `json.dumps(..., sort_keys=True)` produces stable output that can be diffed between runs.

Execution:

```bash
python log-audit.py --conn /tmp/zeeklogs/conn.log --dns /tmp/zeeklogs/dns.log \
  --syn-threshold 50 --nx-threshold 0.4 --json
```

Expected output (illustrative):

```json
{
  "connection_states": {"SF": 842, "S0": 63, "REJ": 12},
  "hosts_with_many_failures": {"192.168.56.10": 61},
  "high_nxdomain_ratio": {"192.168.56.10": 0.58}
}
```

Errors: `ValueError: missing fields` means a Zeek version or policy changed the log layout; `FileNotFoundError` means a wrong path; empty output means no matching events. Verification: cross-check counts with the `awk` commands in [[Network-Log-Analysis]]. Security implications: reports contain internal addresses and domain names; store them access-controlled. Cleanup: delete generated reports from the lab when done.

## 5. Extending the Script

- Add a `qtype` rule that flags high TXT/NULL usage for DNS tunneling ([[DNS-Monitoring]]).
- Add a beaconing detector using inter-arrival times from `ts` values ([[Connection-Monitoring]]).
- Add a baseline comparison using stored reports ([[Traffic-Baselines]]).
- Feed findings into [[Security-Alert-Automation]] for notification.

> [!tip]+ Test with synthetic logs
>
> Write a small TSV file with known values, including a deliberate anomaly, and confirm the script flags it. This is a unit test in spirit and prevents silent parser failures.

## 6. Limitations

- Only Zeek TSV logs are supported; firewall logs and Suricata JSON need separate parsers.
- Thresholds require tuning to the environment.
- The script does not perform deep packet inspection; it trusts Zeek's classification.
- Correlation across logs is not implemented; use `uid` manually or in a SIEM.
- Compressed `.gz` logs must be decompressed first.

## References

- [Zeek Documentation: Logs](https://docs.zeek.org/en/master/logs/index.html) — Zeek, current. Accessed 2026-11-23.
- [Python Documentation: csv module](https://docs.python.org/3/library/csv.html) — Python Software Foundation, current. Accessed 2026-11-23.
- [Python Documentation: json module](https://docs.python.org/3/library/json.html) — Python Software Foundation, current. Accessed 2026-11-23.
- [NIST SP 800-92: Guide to Computer Security Log Management](https://doi.org/10.6028/NIST.SP.800-92) — NIST, 2006. Accessed 2026-11-23.
- [Python Documentation: collections module](https://docs.python.org/3/library/collections.html) — Python Software Foundation, current. Accessed 2026-11-23.
