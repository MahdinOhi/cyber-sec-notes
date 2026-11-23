---
title: Inspect DNS Logs for Network Monitoring
aliases:
  - DNS Log Analysis Lab
  - Inspecting dns.log and Eve DNS
tags:
  - network-security
  - dns
  - monitoring
  - zeek
  - lab
type: lab
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# Inspect DNS Logs for Network Monitoring

> [!info]+ Key idea
>
> DNS logs answer "who asked for what name, when, and what answer came back". This lab teaches you to read Zeek `dns.log` and Suricata DNS events from lab-only traffic on `192.168.56.0/24`, and to spot suspicious patterns such as non-existent domains and unusual record types.

> [!warning]+ Isolated lab only
>
> Use only an isolated Ubuntu VM and the private range `192.168.56.0/24`. Never capture third-party traffic and never scan public IPs. Query only your lab resolver at `192.168.56.30` with fictional names such as `www.lab.internal`.

## Title

Reading and Analysing DNS Logs from Lab Traffic

## Objective

Generate controlled DNS queries, then interpret them in Zeek `dns.log` and Suricata `eve.json`. You will explain each important log field, connect log records to DNS packet fields, and identify simple signs of suspicious activity.

## Difficulty

Intermediate. Requires DNS fundamentals from `01-Networking-Fundamentals/`.

## Learning Outcomes

After this lab you can:

1. Explain how a DNS query maps to fields in `dns.log`.
2. Read query name, record type, response code, answers, and TTL from logs.
3. Query Suricata DNS events with `jq`.
4. Recognise NXDOMAIN and unusual record types as investigation leads.
5. State why DNS logs matter for detecting tunnelling and command-and-control traffic.

## Prerequisites

- Completed [[Use-Zeek-for-Connections]] and [[Detect-Suspicious-DNS-Suricata]].
- Zeek 6.x and Suricata 7.x installed on the monitoring VM.
- A lab DNS responder at `192.168.56.30` for the `lab.internal` zone.
- Familiarity with [[DNS]] and [[DNS-Monitoring]].

## Required Tools

| Tool | Purpose | Assumed version |
|---|---|---|
| Zeek | Produces `dns.log` | 6.x |
| Suricata | Produces DNS events in `eve.json` | 7.x |
| `dig` | Generate controlled queries | dnsutils 9.x |
| `zeek-cut` | Select log columns | bundled with Zeek |
| `jq` | Query Suricata JSON | 1.6+ |
| `cat`, `grep` | Read logs | coreutils |

## Lab Environment

The monitoring VM at `192.168.56.10` runs both Zeek and Suricata against interface `ens160`. The client at `192.168.56.20` sends queries to the lab resolver at `192.168.56.30`. The resolver is configured to answer `*.lab.internal` and to return NXDOMAIN for unknown names. All traffic stays inside an isolated internal virtual switch.

## Network Topology

```mermaid
flowchart LR
    CL["Lab client 192.168.56.20"] -->|"UDP 53 queries"| SW["Internal virtual switch (isolated)"]
    SW --> DNS["Lab resolver 192.168.56.30"]
    SW --> MON["Monitoring VM 192.168.56.10 ens160"]
    MON --> Z["Zeek DNS analyser"]
    MON --> S["Suricata DNS decoder"]
    Z --> ZL["dns.log"]
    S --> SJ["eve.json dns events"]
    ZL --> REV["Analyst: zeek-cut, cat"]
    SJ --> JQ["Analyst: jq"]
```

Both tools observe the same queries but record them in different formats. Comparing the two is a good way to understand what each field means.

## IP Addressing Plan

| Device | Interface | IP address | Role |
|---|---|---|---|
| Host machine | `vboxnet0` | `192.168.56.1` | Virtual gateway, no guest DHCP |
| Monitoring VM | `ens160` | `192.168.56.10` | Runs Zeek and Suricata |
| Lab client | `ens160` | `192.168.56.20` | Sends DNS queries |
| Lab resolver | `ens160` | `192.168.56.30` | Answers `lab.internal` |
| DNS port | — | UDP 53 | Internal lab resolver only |
| Subnet | — | `192.168.56.0/24` | Isolated internal network only |

## Safety Requirements

- Query only `192.168.56.30`; never use a real or public resolver for this lab.
- Never capture third-party traffic and never scan public IPs.
- Use fictional names only; do not embed real hostnames or user data in queries.
- Keep query volume small so the lab resolver is not disturbed.
- Delete logs at the end because they record lab activity.

## Initial Configuration

Ensure the lab resolver is running and produces the expected answers:

```bash
dig @192.168.56.30 www.lab.internal +short
dig @192.168.56.30 does-not-exist.lab.internal +short
```

The first command should return `192.168.56.30`; the second should return nothing and set an NXDOMAIN response code. Purpose: confirm both positive and negative answers are possible. If commands time out, restart the resolver service on the lab server.

Prepare a clean log directory:

```bash
mkdir -p ~/dns-lab/zeek ~/dns-lab/suricata
```

`mkdir -p` creates both directories. Expected output: none.

## Step-by-Step Procedure

### Step 1: Generate a small set of queries

From the client VM, while Zeek and Suricata capture:

```bash
dig @192.168.56.30 www.lab.internal A +short
dig @192.168.56.30 www.lab.internal TXT +short
dig @192.168.56.30 missing.lab.internal A +short
dig @192.168.56.30 aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa.lab.internal A +short
```

Purpose: create an A record query, a TXT query, an NXDOMAIN, and a long name. Expected output: answers for the first two, empty for the third and fourth. The long name helps you see how log fields represent unusual queries.

### Step 2: Produce logs

On the monitoring VM, run both tools live for a bounded period:

```bash
cd ~/dns-lab/zeek
sudo timeout 60 zeek -i ens160 local
```

In a second terminal, run Suricata:

```bash
sudo timeout 60 suricata -i ens160 -c /etc/suricata/suricata.yaml -v
```

Purpose: collect both Zeek and Suricata views of the same queries. Privileges: `sudo` for live capture. Expected output: `dns.log` appears in the Zeek directory and events accumulate in `/var/log/suricata/eve.json`.

### Step 3: Read Zeek dns.log

```bash
cd ~/dns-lab/zeek
cat dns.log
```

Purpose: see the raw tab-separated log with its `#fields` directive. Then select key columns:

```bash
zeek-cut ts id.orig_h query qtype_name rcode_name answers TTLs < dns.log | head -20
```

`zeek-cut` extracts named fields; `head -20` limits output. Purpose: focus on the most diagnostic columns. Expected output shows `www.lab.internal`, `A` and `TXT`, and an NXDOMAIN entry.

### Step 4: Query Suricata DNS events

```bash
sudo jq -r 'select(.event_type=="dns") | [.dns.query,.dns.qtype_name,.dns.rcode,.src_ip,.dest_ip] | @tsv' /var/log/suricata/eve.json | head -20
```

`-r` prints raw text; the filter selects DNS events and prints query, type name, response code, and endpoints. Purpose: compare with Zeek. Expected output shows the same fictional names. If `qtype_name` is null in your version, use `.dns.qtype` for the numeric type instead.

### Step 5: Look for suspicious indicators

```bash
zeek-cut query rcode_name < dns.log | grep -E 'NXDOMAIN|TXT' | sort | uniq -c
```

Purpose: find negative responses and TXT queries, both of which can be investigation leads. Expected output counts such records. A long random-looking name with NXDOMAIN may indicate tunnelling or a misconfigured client; a TXT query can be legitimate or part of a tunnel. Context decides.

## Commands

Core commands: `dig @192.168.56.30 <name> <type> +short` (generate queries), `sudo timeout 60 zeek -i ens160 local` (Zeek capture), `sudo timeout 60 suricata -i ens160 -c ...` (Suricata capture), `cat dns.log` and `zeek-cut ... < dns.log` (read Zeek), and `sudo jq -r 'select(.event_type=="dns") | ...' eve.json` (read Suricata). Live capture needs `sudo`; reading logs in your home directory does not.

## Scripts

A script that summarises DNS records from a Zeek log using Python:

```python
#!/usr/bin/env python3
"""Summarise key DNS fields from a Zeek dns.log file."""
from collections import Counter

qtypes = Counter()
rcode = Counter()
names = Counter()
with open("dns.log", encoding="utf-8") as fh:
    fields = []
    for line in fh:
        if line.startswith("#fields"):
            fields = line.split()[1:]
            continue
        if line.startswith("#"):
            continue
        row = dict(zip(fields, line.rstrip("\n").split("\t")))
        qtypes[row.get("qtype_name", "?")] += 1
        rcode[row.get("rcode_name", "?")] += 1
        names[row.get("query", "?")] += 1
print("Query types:", dict(qtypes))
print("Response codes:", dict(rcode))
print("Top names:", names.most_common(5))
```

The script reads the `#fields` directive to learn column positions, then `zip`s field names with tab-separated values. `Counter` tallies types, codes, and names. Purpose: turn a raw log into a readable summary. Save as `summarize_dns.py` in the Zeek directory and run with `python3 summarize_dns.py`. Expected output is three summary lines. If all values show `?`, the log uses different field names; inspect the `#fields` line.

## Expected Output

Illustrative Zeek `dns.log` row (Zeek 6.x, invented lab data):

```text
#fields ts uid id.orig_h id.orig_p id.resp_h id.resp_p proto trans_id query qtype qtype_name rcode rcode_name answers TTLs
1690000100.123456 C1z2y3 192.168.56.20 51234 192.168.56.30 53 udp 12345 www.lab.internal 1 A 0 NOERROR 192.168.56.30 60.000000
```

Illustrative `jq` row:

```text
www.lab.internal   A   NOERROR   192.168.56.20   192.168.56.30
```

Both are invented examples. Field names can vary slightly by Zeek version; always read the `#fields` line.

### Zeek dns.log Field Table

| Field | Meaning | Example value |
|---|---|---|
| `ts` | Query timestamp | `1690000100.123456` |
| `uid` | Links this record to its connection in `conn.log` | `C1z2y3` |
| `id.orig_h` | Client IP that sent the query | `192.168.56.20` |
| `id.orig_p` | Client source port | `51234` |
| `id.resp_h` | Responder IP | `192.168.56.30` |
| `id.resp_p` | Responder port, normally 53 | `53` |
| `proto` | Transport protocol | `udp` or `tcp` |
| `trans_id` | DNS transaction ID from the header | `12345` |
| `query` | The queried name | `www.lab.internal` |
| `qtype_name` | Record type name | `A`, `TXT`, `AAAA` |
| `rcode_name` | Response code name | `NOERROR`, `NXDOMAIN` |
| `answers` | Returned answer values | `192.168.56.30` |
| `TTLs` | Time-to-live of answers in seconds | `60.000000` |

## Packet-Level Explanation

Every field in `dns.log` comes from the DNS message. When `dig` sends a query, it builds a UDP datagram to `192.168.56.30:53` whose DNS header contains a transaction ID and flags, followed by a question section. The QNAME is encoded as length-prefixed labels such as `3 www 3 lab 7 internal 0`; Zeek decodes this into the `query` field. The QTYPE field, a 16-bit number in the question, becomes `qtype_name` (1 = A, 16 = TXT). In the response, the header's RCODE field becomes `rcode_name`; zero is `NOERROR`, three is `NXDOMAIN`. The answer section contains the resolved address and a 32-bit TTL, which appear as `answers` and `TTLs`. The `uid` ties the log record back to the UDP connection in `conn.log`. No other packet bytes are needed to produce the record.

## Security Analysis

DNS logs are a high-value monitoring source because nearly every network interaction begins with a name lookup. Repeated NXDOMAIN responses can indicate a misconfigured client or malware using a generated domain algorithm. Long random-looking names can indicate DNS tunnelling, where data is encoded in the query name. TXT records are often legitimate but are also abused by tunnels. None of these signals is proof on its own; correlate with query rate, destination, and host process data, as described in [[DNS-Tunneling]] and [[Command-and-Control-Traffic]]. In this lab the patterns are deliberately artificial so you can see the fields clearly. Always restrict DNS logging to authorised lab traffic to avoid collecting real browsing history.

## Verification

You have succeeded when:

- `dns.log` contains records with `id.orig_h` = `192.168.56.20` and `id.resp_h` = `192.168.56.30`.
- A and TXT query types and an NXDOMAIN response appear in the logs.
- Suricata `eve.json` contains matching DNS events.
- The Python summariser prints non-empty counters.

## Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| No `dns.log` produced | DNS not seen or `local` not loaded | Re-run Zeek with `local` during queries |
| `dig` times out | Resolver not listening | Restart dnsmasq on lab server |
| Fields show `?` in Python | Wrong field names | Read `#fields` line and adjust script |
| `qtype_name` null in jq | Version difference | Use numeric `.dns.qtype` |
| Unexpected public address logged | Wrong resolver used | Always pass `@192.168.56.30` |

## Cleanup

Stop captures and remove the logs:

```bash
sudo pkill -f 'zeek -i' || true
sudo pkill suricata || true
rm -rf ~/dns-lab
```

`pkill` stops any running engine; `rm -rf` deletes only the directory created in this lab. This is destructive, so confirm the path. No system configuration is changed.

## Questions

1. Which DNS packet field becomes `qtype_name` in `dns.log`?
2. What is the difference between `NOERROR` and `NXDOMAIN`?
3. How does the `uid` field help correlate logs?
4. Why is a long random query name only a lead, not proof of tunnelling?
5. Why should you always specify `@192.168.56.30` when using `dig` here?

## References

- [Zeek dns.log Documentation](https://docs.zeek.org/en/master/logs/dns.html) — Zeek Project, current (6.x). Accessed 2026-11-23.
- [RFC 1035: Domain Names — Implementation and Specification](https://www.rfc-editor.org/rfc/rfc1035) — IETF, 1987. Accessed 2026-11-23.
- [Suricata DNS Keywords Documentation](https://docs.suricata.io/en/latest/rules/dns-keywords.html) — Open Information Security Foundation, current (7.x). Accessed 2026-11-23.
- [NIST SP 800-94: Guide to Intrusion Detection and Prevention Systems](https://doi.org/10.6028/NIST.SP.800-94) — NIST, 2007. Accessed 2026-11-23.
- [dig Manual Page](https://linux.die.net/man/1/dig) — ISC / Linux man-pages, current. Accessed 2026-11-23.
- [Wireshark User Guide](https://www.wireshark.org/docs/wsug_html_chunked/) — Wireshark Foundation, current. Accessed 2026-11-23.
