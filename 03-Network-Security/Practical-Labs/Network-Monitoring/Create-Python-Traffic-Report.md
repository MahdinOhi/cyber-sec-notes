---
title: Create a Python Traffic Report
aliases:
  - Python Network Traffic Report Lab
  - Automated Zeek Log Reporting
tags:
  - network-security
  - python
  - monitoring
  - automation
  - lab
type: lab
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# Create a Python Traffic Report

> [!info]+ Key idea
>
> A traffic report turns raw logs into a decision-ready summary. In this lab you write a complete Python script that reads Zeek `conn.log` and `dns.log` from lab captures on `192.168.56.0/24`, computes a few useful metrics, and writes a Markdown report you can paste into a lab notebook.

> [!warning]+ Isolated lab only
>
> Run the script only on data captured from an isolated Ubuntu VM using the private range `192.168.56.0/24`. Never capture third-party traffic and never scan public IPs. The example numbers in this lab are invented and labelled illustrative.

## Title

Building an Automated Python Traffic Report from Zeek Logs

## Objective

Write, run, and verify a Python script that parses Zeek tab-separated logs, summarises connections and DNS activity, flags lab-only scope, and outputs a Markdown report. The script uses only the standard library and dummy lab data.

## Difficulty

Intermediate. Requires Python fundamentals: functions, loops, dictionaries, and file reading.

## Learning Outcomes

After this lab you can:

1. Parse a Zeek log by reading its `#fields` directive.
2. Compute connection counts, top talkers, and protocol totals with Python.
3. Validate that all observed addresses are inside the lab range.
4. Write a formatted Markdown report to disk.
5. Explain how automation fits into a monitoring workflow.

## Prerequisites

- Completed [[Use-Zeek-for-Connections]] with `conn.log` and `dns.log` available.
- Python 3.11+ on the monitoring VM.
- Basic Python knowledge and familiarity with [[Network-Log-Analysis]].
- Understanding of [[Python-for-Network-Security]] concepts.

## Required Tools

| Tool | Purpose | Assumed version |
|---|---|---|
| Python 3 | Run the reporting script | 3.11+ |
| Zeek logs | Input data | 6.x |
| `zeek-cut` (optional) | Spot-check fields | bundled |
| `nano` | Edit the script | bundled |
| `ipaddress` module | Validate lab range | standard library |

## Lab Environment

The monitoring VM at `192.168.56.10` contains Zeek logs in `~/zeek-lab/`. The script reads copies placed in `~/report-lab/`, so it never modifies originals. All input data comes from client `192.168.56.20` and server `192.168.56.30` on an isolated internal virtual switch. The output is a Markdown file in the same directory.

## Network Topology

```mermaid
flowchart LR
    Z["Zeek conn.log and dns.log"] --> CP["Copy into report-lab directory"]
    CP --> PY["Python reporting script"]
    PY --> PARSE["Parse #fields and rows"]
    PARSE --> STATS["Compute metrics"]
    STATS --> SCOPE["Validate 192.168.56.0/24 scope"]
    SCOPE --> MD["traffic-report.md"]
    MD --> REV["Analyst reviews report"]
```

Each stage is deterministic: given the same logs, the script produces the same report. That repeatability is the point of automation.

## IP Addressing Plan

| Device | Interface | IP address | Role |
|---|---|---|---|
| Host machine | `vboxnet0` | `192.168.56.1` | Virtual gateway, no guest DHCP |
| Monitoring VM | `ens160` | `192.168.56.10` | Runs Zeek and the report script |
| Lab client | `ens160` | `192.168.56.20` | Connection source |
| Lab server | `ens160` | `192.168.56.30` | Connection destination |
| Subnet | — | `192.168.56.0/24` | Isolated internal network only |

## Safety Requirements

- Process only logs from `192.168.56.0/24`.
- Never capture third-party traffic and never scan public IPs.
- The script must report, not modify, network state.
- Do not put real credentials or real hostnames in the report.
- Delete the report and copied logs at the end of the lab.

## Initial Configuration

Copy logs into a working directory and confirm they are readable:

```bash
mkdir -p ~/report-lab
cp ~/zeek-lab/conn.log ~/zeek-lab/dns.log ~/report-lab/ 2>/dev/null || true
ls -l ~/report-lab
```

`mkdir -p` creates the directory, `cp` copies available logs, and `ls -l` confirms sizes. Expected output lists two non-empty log files. If they are missing, complete [[Use-Zeek-for-Connections]] first.

## Step-by-Step Procedure

### Step 1: Write the reporting script

Save the following as `~/report-lab/traffic_report.py`. It is complete and uses only the standard library.

```python
#!/usr/bin/env python3
"""Build a Markdown traffic report from Zeek conn.log and dns.log files.

Run inside an isolated lab. Only 192.168.56.0/24 data should be supplied.
"""
from collections import Counter
from ipaddress import ip_network, ip_address
from pathlib import Path

LAB = ip_network("192.168.56.0/24")
HERE = Path(__file__).resolve().parent


def read_zeek(path):
    """Yield dictionaries for each data row, using the #fields directive."""
    fields = []
    with path.open(encoding="utf-8") as fh:
        for line in fh:
            if line.startswith("#fields"):
                fields = line.split()[1:]
                continue
            if line.startswith("#") or not line.strip():
                continue
            values = line.rstrip("\n").split("\t")
            if len(values) == len(fields):
                yield dict(zip(fields, values))


def in_lab(addr):
    """Return True when addr is inside the lab subnet."""
    try:
        return ip_address(addr) in LAB
    except ValueError:
        return False


def summarise_conns(path):
    """Return connection metrics and any addresses outside the lab."""
    count = 0
    protocols = Counter()
    states = Counter()
    sources = Counter()
    outside = set()
    for row in read_zeek(path):
        count += 1
        protocols[row.get("proto", "?")] += 1
        states[row.get("conn_state", "?")] += 1
        src = row.get("id.orig_h", "")
        dst = row.get("id.resp_h", "")
        sources[src] += 1
        if not in_lab(src):
            outside.add(src)
        if not in_lab(dst):
            outside.add(dst)
    return {
        "count": count,
        "protocols": protocols,
        "states": states,
        "sources": sources,
        "outside": outside,
    }


def summarise_dns(path):
    """Return DNS query type counts and top queried names."""
    qtypes = Counter()
    names = Counter()
    for row in read_zeek(path):
        qtypes[row.get("qtype_name", "?")] += 1
        names[row.get("query", "?")] += 1
    return {"qtypes": qtypes, "names": names}


def main():
    conn = summarise_conns(HERE / "conn.log")
    dns = summarise_dns(HERE / "dns.log")
    out = ["# Lab Traffic Report", "", "Scope: 192.168.56.0/24 (isolated lab only)", ""]
    out += ["## Connections", "", f"Total connections: {conn['count']}", ""]
    out += ["| Protocol | Count |", "|---|---|"]
    out += [f"| {p} | {n} |" for p, n in conn["protocols"].most_common()]
    out += ["", "| State | Count |", "|---|---|"]
    out += [f"| {s} | {n} |" for s, n in conn["states"].most_common()]
    out += ["", "## Top sources", ""]
    out += [f"- {src}: {n} connections" for src, n in conn["sources"].most_common(5)]
    out += ["", "## DNS", "", "| Query type | Count |", "|---|---|"]
    out += [f"| {q} | {n} |" for q, n in dns["qtypes"].most_common()]
    out += ["", "Top names:"]
    out += [f"- {name} ({n})" for name, n in dns["names"].most_common(5)]
    out += ["", "## Scope check", ""]
    if conn["outside"]:
        out.append("WARNING: addresses outside the lab range were found: " + ", ".join(sorted(conn["outside"])))
    else:
        out.append("All observed addresses are inside 192.168.56.0/24.")
    (HERE / "traffic-report.md").write_text("\n".join(out) + "\n", encoding="utf-8")
    print("Report written to traffic-report.md")


if __name__ == "__main__":
    main()
```

Explanation of the key parts: `read_zeek` reads the `#fields` line to learn column names, then `zip`s those names with each tab-separated row so the script does not depend on fixed column positions. `in_lab` uses the `ipaddress` standard-library module to test membership in `192.168.56.0/24` safely. `Counter` tallies protocols, states, sources, query types, and names; `most_common(5)` returns the five largest entries. `Path(__file__).resolve().parent` makes the script read files next to itself, so working directory does not matter. `write_text` creates the Markdown output.

### Step 2: Run the script

```bash
cd ~/report-lab
python3 traffic_report.py
```

Purpose: generate the report. No `sudo` is needed because all files are in your home directory. Expected output is the single line `Report written to traffic-report.md`. A `FileNotFoundError` means a log is missing; return to initial configuration. A `SyntaxError` means a line was mistyped; re-check indentation.

### Step 3: Read and verify the report

```bash
cat traffic-report.md
```

Expected output is a Markdown document with tables of protocol and state counts, top sources, DNS types, and a scope check line. Confirm the scope check says all addresses are inside `192.168.56.0/24`. If it prints a warning, the input logs contain stray traffic; investigate the VM network before trusting the report.

### Step 4: Cross-check one number manually

```bash
grep -vc '^#' conn.log
grep -c 'tcp' conn.log
```

`grep -vc '^#'` counts non-directive lines, which should equal the script's total connection count. Purpose: verify the parser did not silently skip rows. Expected result: the two numbers match. A mismatch means rows had a different number of fields than the `#fields` line; the `len(values) == len(fields)` guard in `read_zeek` would have skipped them.

## Commands

Core commands: `mkdir -p ~/report-lab` (prepare directory), `cp ~/zeek-lab/*.log ~/report-lab/` (copy data), `python3 traffic_report.py` (run), `cat traffic-report.md` (review), and `grep -vc '^#' conn.log` (cross-check). No `sudo` is needed for any step because the script only reads and writes files in your home directory.

## Scripts

The complete script is given in step 1. To make it executable directly, run:

```bash
chmod +x ~/report-lab/traffic_report.py
./traffic_report.py
```

`chmod +x` adds execute permission; the shebang `#!/usr/bin/env python3` then selects the interpreter. Purpose: convenience, not required by the lab. Expected output is the same confirmation line. If `Permission denied` appears, the `chmod` did not apply or the filesystem is mounted `noexec`; run with `python3` instead.

## Expected Output

Illustrative `traffic-report.md` excerpt (invented lab data):

```markdown
# Lab Traffic Report

Scope: 192.168.56.0/24 (isolated lab only)

### Connections

Total connections: 23

| Protocol | Count |
|---|---|
| tcp | 19 |
| udp | 4 |

### Scope check

All observed addresses are inside 192.168.56.0/24.
```

This is labelled illustrative. Real counts depend on the traffic you captured.

## Packet-Level Explanation

The report is only as accurate as the logs it reads. A connection row in `conn.log` originates from observed packets: the IPv4 header supplies `id.orig_h` and `id.resp_h` from source and destination address fields, and IP protocol number 6 becomes `proto` `tcp` while 17 becomes `udp`. The `conn_state` value is derived from TCP flag bits seen during the flow, such as SYN and RST. In `dns.log`, the `query` field comes from the encoded QNAME in the DNS question section and `qtype_name` from the 16-bit QTYPE value, as specified in RFC 1035. Because the script simply counts these already-decoded fields, it inherits both Zeek's accuracy and its blind spots: it cannot see traffic Zeek failed to parse, and it records no packet payload.

## Security Analysis

Automation makes monitoring repeatable and auditable. A script like this removes manual copying errors and produces a consistent artefact for every capture. It is deliberately read-only, which makes it safe to run frequently. The scope check is a small but important control: if stray addresses appear, the report says so instead of silently mixing third-party traffic into your analysis. Limitations matter too. The script counts connections, not bytes, so it cannot detect a small-volume exfiltration hidden in a long-lived flow; it has no time window, so it cannot show rates or trends; and it trusts Zeek's field names, which can vary by version. Production versions would add time bucketing, thresholds, alerting, and tests. See [[Log-Analysis-Automation]] and [[Python-for-Network-Security]] for the next steps.

## Verification

You have succeeded when:

- The script runs without errors and writes `traffic-report.md`.
- The report contains connection, DNS, and scope sections.
- The manual `grep` count matches the script's total.
- The scope check confirms only lab addresses were observed.

## Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| `FileNotFoundError` | Logs not copied | Copy from `~/zeek-lab/` first |
| `SyntaxError` | Mistyped indentation | Re-check the script against step 1 |
| Counts do not match grep | Rows skipped by field check | Inspect `#fields` and row widths |
| Scope warning appears | Stray traffic in logs | Recheck VM network isolation |
| `Permission denied` on `./` | Not executable | Use `python3 traffic_report.py` |

## Cleanup

Stop any capture and remove generated files:

```bash
sudo pkill -f 'zeek -i' || true
rm -rf ~/report-lab
```

`pkill` stops live Zeek; `rm -rf` deletes only the directory created in this lab. This is destructive, so confirm the path before running. No system configuration changed, so no further rollback is needed.

## Questions

1. Why does `read_zeek` use the `#fields` directive instead of fixed column numbers?
2. What does the `in_lab` function protect against?
3. Why is `most_common(5)` useful in a report?
4. What would you add to detect traffic rates over time?
5. Why can a read-only script be run more safely than an inline blocking tool?

## References

- [Zeek Logging Framework](https://docs.zeek.org/en/master/frameworks/logging.html) — Zeek Project, current (6.x). Accessed 2026-11-23.
- [Zeek conn.log Documentation](https://docs.zeek.org/en/master/logs/conn.html) — Zeek Project, current. Accessed 2026-11-23.
- [Python Documentation: ipaddress Module](https://docs.python.org/3/library/ipaddress.html) — Python Software Foundation, current (3.11+). Accessed 2026-11-23.
- [Python Documentation: collections Module](https://docs.python.org/3/library/collections.html) — Python Software Foundation, current (3.11+). Accessed 2026-11-23.
- [NIST SP 800-94: Guide to Intrusion Detection and Prevention Systems](https://doi.org/10.6028/NIST.SP.800-94) — NIST, 2007. Accessed 2026-11-23.
- [RFC 1035: Domain Names — Implementation and Specification](https://www.rfc-editor.org/rfc/rfc1035) — IETF, 1987. Accessed 2026-11-23.
