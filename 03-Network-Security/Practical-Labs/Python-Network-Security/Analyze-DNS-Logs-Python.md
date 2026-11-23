---
title: "Lab: Analyze DNS Logs with Python"
aliases:
  - DNS Log Analysis Lab
  - Python DNS Log Analyzer
tags:
  - network-security
  - python
  - lab
  - dns
type: lab
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# Lab: Analyze DNS Logs with Python

> [!info]+ Key idea
>
> DNS logs record every name a host asks to resolve. Analysing them with Python reveals patterns — high query volume, rare domains, or odd record types — that can indicate malware command-and-control or tunnelling. This lab parses a DNS log generated in your own lab.

> [!warning]+ Authorized data only
>
> Analyse only DNS logs produced by your own lab hosts on `192.168.56.0/24`, or a prepared course log. Never collect or analyse DNS queries from users or networks you do not own, and never use the results to track people. Keep all log data local.

## Title

Analyze DNS Logs with Python: Query Volumes, Rare Domains, and Anomaly Flags

## Objective

You will generate a small DNS log in your lab (or use a prepared Zeek-style DNS log), then write a complete Python program that parses the log, counts queries per client and per domain, flags high-volume and rare domains, and reports unusual record types. You will use the standard-library `csv`, `re`, and `logging` modules and explain the important code.

## Difficulty

Intermediate. You need Python basics and knowledge of DNS from `[[DNS]]` in `01-Networking-Fundamentals/`; see also [[DNS-Monitoring]] and [[DNS-Tunneling]] in this domain.

## Learning Outcomes

After completing this lab you will be able to:

- Describe what a DNS log records (timestamp, client, query name, record type, response).
- Parse a structured text log with Python's `csv` and `re` modules.
- Aggregate queries by client IP and by queried domain.
- Flag potential anomalies such as high query counts, rare domains, and TXT/NULL record abuse.
- Use standard-library `logging` for operational messages.
- Explain how DNS analysis supports threat detection and its limitations.

## Prerequisites

- Python 3.11+ and a venv (as in earlier labs).
- A lab environment where you can generate DNS queries from 192.168.56.10 to a DNS resolver you control (for example the lab gateway 192.168.56.1 running `dnsmasq`).
- Understanding of DNS record types A, AAAA, TXT, CNAME, MX, and NULL; see `[[DNS]]`.

## Required Tools

| Tool | Purpose | Assumed version |
|---|---|---|
| Python 3.11 | Runtime | 3.11+ |
| `csv`, `re`, `logging`, `collections` | Standard-library modules | bundled |
| Zeek or dnsmasq log | Source of DNS events | Zeek 6.x / dnsmasq 2.9 |
| `dig` | Generate controlled DNS queries | bind-utils 9.x |

No third-party Python packages are required, satisfying the requirement to use standard-library logging.

## Lab Environment

- Lab VM 192.168.56.10 with Python and `dig`.
- A DNS resolver you own at 192.168.56.1. If you do not run one, use a prepared course log `lab-dns.log` with fictional domains and lab IPs — never real user data.
- Log format (Zeek-style tab-separated, simplified for this lab), one line per query:

```text
2026-11-23T10:00:01Z 192.168.56.10 example.local A
2026-11-23T10:00:02Z 192.168.56.10 update.example.local TXT
2026-11-23T10:00:03Z 192.168.56.10 aaaaaaaaaaaaaaaa.example.local A
```

Fields in order: timestamp, client IP, query name, record type. This is illustrative data from your lab; no real domains.

## Network Topology

```mermaid
flowchart LR
    CLIENT["Your VM 192.168.56.10<br/>dig queries"]
    RESOLVER["Your DNS resolver 192.168.56.1<br/>logs queries"]
    LOG["lab-dns.log<br/>tab-separated text"]
    PY["Python analyzer"]
    CLIENT -->|"DNS query (lab domain)"| RESOLVER
    RESOLVER -->|"writes"| LOG
    LOG -->|"offline parse"| PY
```

The diagram shows DNS queries from your VM to your resolver; the resolver writes a log; Python reads the file. Analysis is offline and passive.

## IP Addressing Plan

| Device | Interface | IP address | Purpose |
|---|---|---|---|
| Query client | host-only | 192.168.56.10 | Generates lab DNS queries |
| DNS resolver | lab network | 192.168.56.1 | Logs queries you generate |
| Analyser VM | host-only | 192.168.56.10 | Runs the Python parser |
| Log scope | — | lab-dns.log | Contains only lab IPs/domains |

Only private addresses and fictional domains. Do not substitute real domains or public resolvers for data collection.

## Safety Requirements

> [!warning]+ Protect privacy and stay in scope
>
> DNS logs can reveal a person's browsing interests. Use only synthetic lab data. Do not point the analyser at production DNS logs, do not query public resolvers for data collection, and do not share the log. The anomaly flags are illustrative heuristics, not accusations.

- Generate queries only for fictional domains you control or prepared examples.
- Keep the resolver and client inside the isolated lab network.
- Do not use this analyser to monitor people; the detection concepts are the learning goal.
- If you generate the log, confirm the resolver logs only your lab client's queries.
- No hostile activity is required; this lab is analytical.

## Initial Configuration

1. Prepare the workspace and venv:

```bash
mkdir -p ~/netsec-python/dns-log && cd ~/netsec-python/dns-log
python3 -m venv venv && source venv/bin/activate
python -m pip install --upgrade pip
```

No packages to install; all modules are in the standard library.

2. Create a synthetic lab log if you do not have a resolver. The following commands append illustrative lines to `lab-dns.log` using fictional domains only:

```bash
cat > lab-dns.log <<'EOF'
2026-11-23T10:00:01Z	192.168.56.10	example.local	A
2026-11-23T10:00:02Z	192.168.56.10	www.example.local	A
2026-11-23T10:00:03Z	192.168.56.10	update.example.local	TXT
2026-11-23T10:00:04Z	192.168.56.10	aaaaaaaaaaaaaaaa.example.local	A
2026-11-23T10:00:05Z	192.168.56.10	bbbbbbbbbbbbbbbb.example.local	A
2026-11-23T10:00:06Z	192.168.56.10	cccccccccccccccc.example.local	NULL
EOF
```

Purpose: provide controlled test data. Expected output: a file with six tab-separated lines. Verification: `wc -l lab-dns.log` prints 6.

3. If you have your own resolver and `dig`, you may generate real lab queries instead:

```bash
dig @192.168.56.1 example.local A +short
```

Purpose: generate one query that your resolver logs. Expected output: an IP answer or empty if the name is fictional. Keep queries within lab domains.

## Step-by-Step Procedure

1. Write the analyser `dns_analyzer.py`:

```python
#!/usr/bin/env python3
"""Analyze a lab DNS log with the Python standard library.

Parses timestamp, client IP, query name, and record type; reports volumes
and simple anomaly flags. Usage: python dns_analyzer.py lab-dns.log
"""
import csv
import logging
import re
import sys
from collections import Counter

logging.basicConfig(level=logging.INFO, format="%(levelname)s: %(message)s")
IP_RE = re.compile(r"^192\.168\.56\.\d+$")   # only accept lab client IPs
RARE_LENGTH = 20                             # long labels can indicate tunnelling

def read_log(path):
    """Yield (timestamp, client, qname, qtype) from a tab-separated log."""
    with open(path, newline="", encoding="utf-8") as handle:
        reader = csv.reader(handle, delimiter="\t")
        for lineno, row in enumerate(reader, 1):
            if len(row) != 4:
                logging.warning("skipping malformed line %d", lineno)
                continue
            ts, client, qname, qtype = (field.strip() for field in row)
            if not IP_RE.match(client):
                logging.warning("non-lab client on line %d: %s", lineno, client)
                continue
            yield ts, client, qname, qtype

def analyze(rows):
    per_client = Counter()
    per_domain = Counter()
    per_type = Counter()
    long_labels = []
    for ts, client, qname, qtype in rows:
        per_client[client] += 1
        per_domain[qname] += 1
        per_type[qtype] += 1
        labels = qname.split(".")
        if labels and max(len(label) for label in labels) >= RARE_LENGTH:
            long_labels.append(qname)
    return per_client, per_domain, per_type, long_labels

def main(path):
    logging.info("Reading DNS log: %s", path)
    rows = list(read_log(path))
    logging.info("Parsed %d query row(s)", len(rows))
    per_client, per_domain, per_type, long_labels = analyze(rows)
    print("Queries by client:")
    for client, n in per_client.most_common():
        print(f"  {client:<16} {n}")
    print("\nQueries by domain:")
    for domain, n in per_domain.most_common():
        print(f"  {domain:<40} {n}")
    print("\nRecord types:")
    for qtype, n in per_type.most_common():
        print(f"  {qtype:<8} {n}")
    print("\nAnomaly flags:")
    high = [(d, n) for d, n in per_domain.items() if n >= 3]
    for domain, n in high:
        print(f"  HIGH-VOLUME: {domain} queried {n} times")
    for domain in long_labels:
        print(f"  LONG-LABEL: {domain}")
    for qtype in ("TXT", "NULL"):
        if qtype in per_type:
            print(f"  UNUSUAL-TYPE: {qtype} seen {per_type[qtype]} time(s)")

if __name__ == "__main__":
    if len(sys.argv) != 2:
        logging.error("usage: python dns_analyzer.py <dns.log>")
    else:
        main(sys.argv[1])
```

Line-by-line explanation of the important parts:

- `import csv, re, logging, sys` and `from collections import Counter` bring in only standard-library tools. `csv.reader` handles tab-separated fields; `re` validates IPs; `Counter` tallies values; `logging` records messages.
- `IP_RE = re.compile(r"^192\.168\.56\.\d+$")` is a regular expression that accepts only lab client addresses, a scope guard. The `\.` escapes literal dots and `\d+` matches digits.
- `RARE_LENGTH = 20` sets a simple threshold: a DNS label 20 characters or longer may indicate tunnelling (encoding data in the domain name), a heuristic from [[DNS-Tunneling]].
- `read_log()` opens the file, uses `csv.reader(handle, delimiter="\t")` to split each line on tabs, skips malformed rows with a warning, and validates the client IP with `IP_RE.match()`. It `yield`s tuples so large logs are processed lazily.
- `analyze()` builds three `Counter` objects (per client, per domain, per record type) and collects domains whose longest label meets `RARE_LENGTH`.
- `main()` prints the aggregations, then applies three illustrative anomaly heuristics: HIGH-VOLUME (a domain queried three or more times), LONG-LABEL (very long subdomain), and UNUSUAL-TYPE (TXT or NULL records, which malware can abuse for command-and-control).
- `logging` is used throughout for progress and warnings, satisfying the standard-library logging requirement.

2. Run the analyser:

```bash
python dns_analyzer.py lab-dns.log
```

Expected illustrative output:

```text
INFO: Reading DNS log: lab-dns.log
INFO: Parsed 6 query row(s)
Queries by client:
  192.168.56.10    6
Queries by domain:
  example.local                    1
  www.example.local                1
  update.example.local             1
  aaaaaaaaaaaaaaaa.example.local   1
  bbbbbbbbbbbbbbbb.example.local   1
  cccccccccccccccc.example.local   1
Record types:
  A      4
  TXT    1
  NULL   1
Anomaly flags:
  LONG-LABEL: aaaaaaaaaaaaaaaa.example.local
  LONG-LABEL: bbbbbbbbbbbbbbbb.example.local
  LONG-LABEL: cccccccccccccccc.example.local
  UNUSUAL-TYPE: TXT seen 1 time(s)
  UNUSUAL-TYPE: NULL seen 1 time(s)
```

Your values will reflect your own log. The flags are deliberately simple examples, not proof of malicious activity.

## Commands

| Command | Purpose | Key flags | Privileges | Expected output | Common error |
|---|---|---|---|---|---|
| `python3 -m venv venv` | Create venv | `venv` | none | no output | missing python3-venv |
| `cat > lab-dns.log <<'EOF'` | Create synthetic log | here-doc | none | file written | quoting error → recheck tabs |
| `wc -l lab-dns.log` | Count log lines | `-l` | none | `6` | file missing |
| `dig @192.168.56.1 example.local A +short` | Generate lab DNS query | `@server`, `+short` | none | answer or empty | resolver down |
| `python dns_analyzer.py lab-dns.log` | Analyze log | file arg | none (venv) | INFO + report | wrong path |

## Scripts

The complete `dns_analyzer.py` is in Step 1. It depends only on the Python standard library (`csv`, `re`, `logging`, `sys`, `collections`) — no pip installs. It reads a local log file and never contacts the network. A production version would parse real Zeek or BIND logs, normalise fields, and correlate with threat intelligence; the lab uses fictional data and simple thresholds. See [[DNS-Monitoring]] and [[Suspicious-Traffic-Detection]] for how this fits into detection.

## Expected Output

| Section | Example | Meaning |
|---|---|---|
| Queries by client | 192.168.56.10 → 6 | Your VM made all queries |
| Queries by domain | six fictional domains | What your VM resolved |
| Record types | A 4, TXT 1, NULL 1 | Mostly normal, plus unusual types |
| Anomaly flags | LONG-LABEL, UNUSUAL-TYPE | Illustrative heuristics to investigate |

The deliverable is a DNS activity report with flagged items. The core learning point: aggregating DNS logs turns thousands of lines into a few signals worth examining. Malware often uses high-entropy subdomains or TXT/NULL records for command-and-control, so these heuristics — crude as they are — mirror real detection ideas. See [[DNS-Tunneling]] and [[Command-and-Control-Traffic]].

## Packet-Level Explanation

A DNS query and response carry these relevant fields:

| Field | Query | Response | Analysis use |
|---|---|---|---|
| Transaction ID | random 16-bit | mirrors query | Match request to reply |
| Flags | RD set (recursion desired) | QR set, RCODE | Success or failure |
| QNAME | domain being looked up | echoed | Domain aggregation |
| QTYPE | A, AAAA, TXT, NULL, etc. | echoed | Unusual-type flag |
| Answer (RR) | none | IP or text | Resolve result |

Normal behaviour in your lab: a few A queries for fictional names with short labels. Abnormal behaviour: a single client issuing hundreds of queries, very long random-looking labels (possible data exfiltration via DNS), or heavy TXT/NULL use (possible covert channel). Defenders detect these by baselining query volume and label entropy; attackers evade by limiting rate and blending with normal domains. Because this lab uses a log (not live traffic), the parser sees only what the resolver recorded — a reminder that coverage matters.

## Security Analysis

DNS is a rich telemetry source because almost every network activity begins with a name lookup. Analysing logs helps find infected hosts, tunnelling, and misconfigurations. Strengths of the log-based approach: it is passive, scalable, and easy to automate with Python. Limitations: logs can be incomplete (a resolver outside your control will not log your clients' queries), encrypted DNS (DoH/DoT) hides names from passive observation, and simple heuristics produce false positives — legitimate services use long domains and TXT records too. The flags here are starting points for investigation, not conclusions. Privacy and authorisation are essential: DNS logs can profile individuals, so only lab data belongs here. See [[Secure-DNS]], [[DNS-over-HTTPS]], and [[DNS-over-TLS]] for how encryption changes visibility.

## Verification

- [ ] The log contains only lab IPs (192.168.56.x) and fictional domains.
- [ ] The analyser ran in the venv with no third-party packages.
- [ ] The client, domain, and record-type counts match the log contents.
- [ ] The long-label and unusual-type flags fired on the synthetic anomalous lines.
- [ ] No public resolver or real user data was involved.
- [ ] You can explain each anomaly heuristic and name one false-positive scenario.

## Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| "skipping malformed line" warnings | Fields not tab-separated | Recreate log with real tabs, not spaces |
| Non-lab client warnings | IP outside 192.168.56.x | Remove those lines; keep lab data only |
| No anomaly flags | Synthetic lines not long/rare enough | Use the provided example log |
| `FileNotFoundError` | Wrong filename | Run from the working directory |
| `dig` returns no answer | Fictional name does not resolve | Expected; the resolver still logs the query |

## Cleanup

1. Deactivate the venv: `deactivate`.
2. Delete `lab-dns.log` and the report if they are no longer needed, since logs can be sensitive. Keep `dns_analyzer.py`.
3. If you ran a lab resolver, stop it or leave it in its snapshotted state. Power down lab VMs as appropriate.
4. Confirm no `dig` or analyser process remains: `pgrep -af dns_analyzer.py` should print nothing.

## Questions

1. Why is a DNS label of unusual length a possible tunnelling indicator, and what is a benign explanation?
2. How does the `IP_RE` guard support scope control in the analyser?
3. Why does the parser use `yield` in `read_log()` instead of building a list?
4. How does encrypted DNS (DoH/DoT) affect this kind of log analysis?
5. Name two ways to reduce false positives from the anomaly heuristics.

## References

- [RFC 1034: Domain Names — Concepts and Facilities](https://www.rfc-editor.org/rfc/rfc1034) — IETF, 1987. Accessed 2026-11-23.
- [RFC 1035: Domain Names — Implementation and Specification](https://www.rfc-editor.org/rfc/rfc1035) — IETF, 1987. Accessed 2026-11-23.
- [Python csv module documentation](https://docs.python.org/3/library/csv.html) — Python Software Foundation, current. Accessed 2026-11-23.
- [Python re module documentation](https://docs.python.org/3/library/re.html) — Python Software Foundation, current. Accessed 2026-11-23.
- [Python logging documentation](https://docs.python.org/3/library/logging.html) — Python Software Foundation, current. Accessed 2026-11-23.
- [Zeek DNS log documentation](https://docs.zeek.org/en/master/logs/dns.html) — Zeek project, current. Accessed 2026-11-23.
