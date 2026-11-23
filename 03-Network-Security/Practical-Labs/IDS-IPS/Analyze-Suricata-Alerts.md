---
title: Analyze Suricata Alerts
aliases:
  - Suricata Alert Triage
  - Analysing IDS Alerts
tags:
  - network-security
  - ids
  - suricata
  - alert-analysis
  - lab
type: lab
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# Analyze Suricata Alerts

> [!info]+ Key idea
>
> An alert is a question, not an answer. This lab teaches a repeatable triage process: collect alerts from `fast.log` and `eve.json`, group them by signature and host, judge which are true positives, tune the noisy ones, and document what you found using only lab traffic on `192.168.56.0/24`.

> [!warning]+ Isolated lab only
>
> Perform all analysis on an isolated Ubuntu VM using the private range `192.168.56.0/24`. Never capture third-party traffic and never scan public IPs. Every alert you inspect must come from the lab VMs you control.

## Title

Triaging and Tuning Suricata Alerts from a Lab Capture

## Objective

Take the alerts produced by earlier labs and analyse them systematically. You will read `fast.log` for quick context, use `jq` to aggregate structured events, classify each alert as true or false positive, and adjust one rule to reduce noise while preserving detection.

## Difficulty

Intermediate. Requires prior rule writing and basic `jq` use.

## Learning Outcomes

After this lab you can:

1. Explain what information `fast.log` and `eve.json` each provide.
2. Group alerts by signature ID, source, and destination with `jq`.
3. Distinguish a true positive from a false positive using lab ground truth.
4. Tune a rule based on evidence rather than guesswork.
5. Produce a short alert-analysis record suitable for a lab report.

## Prerequisites

- Completed [[Write-Basic-Detection-Rule]] and [[Detect-Suspicious-DNS-Suricata]].
- A populated `/var/log/suricata/eve.json` and `fast.log` from those labs.
- Familiarity with [[IDS-False-Positives]] and [[Alert-Correlation]].

## Required Tools

| Tool | Purpose | Assumed version |
|---|---|---|
| Suricata logs | Source of alerts | 7.x |
| `tail` | Watch and read fast.log | coreutils |
| `jq` | Aggregate and filter JSON events | 1.6+ |
| `awk` / `sort` / `uniq` | Simple text-side statistics | bundled |
| Python 3 | Compute counts and write a summary | 3.11+ |
| `nano` | Edit rules for tuning | bundled |

## Lab Environment

The monitoring VM at `192.168.56.10` holds logs from a bounded capture. The rules from previous labs are still loaded. Traffic sources are the client at `192.168.56.20` and DNS/web server at `192.168.56.30`, all inside an isolated internal virtual switch. No external events are mixed in.

## Network Topology

```mermaid
flowchart LR
    CAP["Completed lab capture"] --> F["fast.log: one line per alert"]
    CAP --> J["eve.json: structured events"]
    F --> READ["Quick read with tail and grep"]
    J --> AGG["Aggregate with jq"]
    AGG --> CLASS["Classify: true or false positive"]
    CLASS --> TUNE["Tune rule and re-test"]
    TUNE --> REPORT["Alert analysis report"]
```

The diagram shows the analysis loop. Reading, grouping, classifying, and tuning feed back into each other; a tuned rule is tested against a fresh capture.

## IP Addressing Plan

| Device | Interface | IP address | Role |
|---|---|---|---|
| Host machine | `vboxnet0` | `192.168.56.1` | Virtual gateway, no guest DHCP |
| Monitoring VM | `ens160` | `192.168.56.10` | Stores and analyses alerts |
| Lab client | `ens160` | `192.168.56.20` | Known traffic source |
| Lab server | `ens160` | `192.168.56.30` | Known DNS and HTTP destination |
| Subnet | — | `192.168.56.0/24` | Isolated internal network only |

## Safety Requirements

- Analyse only logs generated from `192.168.56.0/24`.
- Never capture third-party traffic and never scan public IPs.
- Do not export logs containing real credentials; this lab uses dummy data only.
- Treat tuning as a change: validate with `suricata -T` before reloading rules.
- Keep a backup of any rule you modify so you can roll back.

## Initial Configuration

Confirm the log files exist and are readable:

```bash
sudo ls -lh /var/log/suricata/fast.log /var/log/suricata/eve.json
sudo tail -n 5 /var/log/suricata/fast.log
```

`-lh` shows human-readable sizes; `tail -n 5` prints the last five lines. Purpose: verify there is data to analyse. Expected output: non-zero file sizes and five alert lines. If `fast.log` is empty, re-run the trigger labs first. A permission error means use `sudo`.

Copy logs into your home directory for safe analysis:

```bash
mkdir -p ~/alert-analysis
sudo cp /var/log/suricata/fast.log /var/log/suricata/eve.json ~/alert-analysis/
sudo chown "$USER:$USER" ~/alert-analysis/*.log ~/alert-analysis/*.json
```

`cp` preserves the evidence, and `chown` gives your user ownership so `jq` works without `sudo`. Purpose: avoid repeatedly reading system paths. Verification: `ls -l ~/alert-analysis`.

## Step-by-Step Procedure

### Step 1: Read alerts in real time and in bulk

```bash
sudo tail -f /var/log/suricata/fast.log
```

Purpose: see the alert format and confirm activity. Each line contains timestamp, signature ID in `[1:SID:REV]`, the `msg` text, classification, priority, protocol, and source/destination with ports. Press `Ctrl+C` after observation. For bulk counting:

```bash
wc -l ~/alert-analysis/fast.log
grep -o '\[1:[0-9]*:[0-9]*\]' ~/alert-analysis/fast.log | sort | uniq -c | sort -nr
```

`grep -o` prints only the matching SID pattern, `sort | uniq -c` counts each, and `sort -nr` orders by count descending. Purpose: find the noisiest signature. Expected output is a ranked list of SIDs such as `17 [1:1000001:1]`.

### Step 2: Group structured events with jq

```bash
jq -r 'select(.event_type=="alert") | .alert.signature_id' ~/alert-analysis/eve.json | sort | uniq -c | sort -nr | head -10
```

Purpose: count alerts per signature from structured data. Expected output mirrors the `grep` result. Using `jq` is more reliable than text grep because it reads an actual field.

### Step 3: Show which hosts generate alerts

```bash
jq -r 'select(.event_type=="alert") | [.src_ip,.dest_ip,.alert.signature] | @tsv' ~/alert-analysis/eve.json | sort | uniq -c | sort -nr | head -15
```

Purpose: identify top talkers and the exact signature each triggered. Expected output shows only `192.168.56.20` and `192.168.56.30` if the lab was clean. Any other address means stray traffic was captured; investigate the VM network configuration before drawing conclusions.

### Step 4: Classify with ground truth

Create a small table from what you know you generated. Illustrative lab data (invented, not from a real capture):

| SID | msg | Times triggered | What you actually sent | Verdict |
|---|---|---|---|---|
| 1000001 | LAB TCP packet from client to server | 24 | One `curl` plus handshake | True but overly broad |
| 1000002 | LAB HTTP GET method observed | 2 | Two `curl` requests | True positive |
| 1000101 | LAB Suspicious DNS query for tunnel marker | 1 | One deliberate `dig` | True positive by design |
| 1000102 | LAB DNS query name longer than 40 bytes | 1 | One long test name | True positive by design |

Because you control the traffic, you can state the ground truth with confidence. In real operations you would instead correlate with host logs, asset context, and threat intelligence.

### Step 5: Tune the noisy rule

From the table, SID 1000001 is correct but too broad. Edit `/etc/suricata/lab.rules` to add a flag restriction:

```text
alert tcp 192.168.56.20 any -> 192.168.56.30 any (msg:"LAB TCP SYN from client to server"; flags:S; sid:1000001; rev:2;)
```

`flags:S` matches only SYN packets. Validate before reloading:

```bash
suricata -T -c /etc/suricata/suricata.yaml -v
```

Purpose: ensure the tuned rule parses. Expected: success message. Then re-run a short capture, repeat `curl`, and recount. Expected result: the count for SID 1000001 drops sharply while SID 1000002 remains.

### Step 6: Write a short analysis record with Python

The script below reads the copied `eve.json` and prints a compact report.

```python
#!/usr/bin/env python3
"""Summarise Suricata alerts copied from an isolated lab capture."""
import json
from collections import Counter

path = "eve.json"
by_sig = Counter()
by_src = Counter()
with open(path, encoding="utf-8") as fh:
    for line in fh:
        event = json.loads(line)
        if event.get("event_type") != "alert":
            continue
        by_sig[event["alert"]["signature"]] += 1
        by_src[event.get("src_ip", "unknown")] += 1
print("Alerts by signature:")
for sig, count in by_sig.most_common(5):
    print(f"  {count:3d}  {sig}")
print("Alerts by source:")
for src, count in by_src.most_common(5):
    print(f"  {count:3d}  {src}")
```

`json.loads` parses each JSON line; `Counter` tallies occurrences; `most_common(5)` prints the top five. Purpose: turn raw events into a readable summary. Save as `summarize_alerts.py` in `~/alert-analysis/` and run with `python3 summarize_alerts.py`. Expected output is two ranked lists. If `FileNotFoundError` appears, check the working directory and copied filenames.

## Commands

Core commands: `sudo tail -f /var/log/suricata/fast.log`, `grep -o '\[1:[0-9]*:[0-9]*\]' ... | sort | uniq -c`, `jq -r 'select(.event_type=="alert") | ...' eve.json`, `suricata -T -c /etc/suricata/suricata.yaml -v`, and `python3 summarize_alerts.py`. Reading system logs needs `sudo`; analysing copied files does not. `timeout` should wrap any new capture.

## Scripts

The Python summariser above is the main script. Its only required input is a newline-delimited `eve.json` file, which Suricata writes by default. It validates nothing about IP range, so always confirm separately that addresses belong to `192.168.56.0/24`.

## Expected Output

Illustrative script output (invented lab data):

```text
Alerts by signature:
    24  LAB TCP packet from client to server
     2  LAB HTTP GET method observed
     1  LAB Suspicious DNS query for tunnel marker
Alerts by source:
    27  192.168.56.20
```

These numbers are illustrative. Real counts depend on how long you captured and how much traffic you generated.

## Packet-Level Explanation

Alert analysis is grounded in packet fields. The broad TCP rule fired on every packet whose IPv4 source was `192.168.56.20` and destination `192.168.56.30`, including handshake packets and data packets, because no further field was tested. Adding `flags:S` restricts the match to the TCP header flag byte with only SYN set, which appears once per connection attempt. The HTTP rule matched only when the decoder recognised a request line and placed `GET` in `http.method`. The DNS rule matched on the QNAME bytes in `dns.query`. Knowing these field origins lets you explain why a count changed after tuning instead of simply observing that it did.

## Security Analysis

Triage is about managing attention. A rule that fires twenty-four times for one harmless `curl` consumes analyst time and can bury a real event. Tuning reduces that cost but each restriction creates a blind spot: `flags:S` will not catch data-phase packets, so if the detection goal were payload inspection, that restriction would be wrong. Always state the detection goal before tuning. Also beware confirmation bias: in a lab you know the traffic is benign, but in production a "known good" host can be compromised. Correlate with [[Network-Log-Analysis]] and host telemetry. Maintain a change log for every rule edit with SID, revision, reason, and evidence.

## Verification

You have succeeded when:

- Both `grep` and `jq` produce matching SID counts.
- All source addresses in alerts are lab addresses.
- The tuned rule validates with `suricata -T` and its count drops after re-capture.
- The Python script runs and prints a ranked summary.

## Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| `jq: Cannot index string` | Non-JSON line in file | Re-copy from a clean capture |
| Counts differ between grep and jq | Alerts still being written | Stop capture before analysis |
| Empty summary | No `alert` events | Re-run trigger labs |
| `FileNotFoundError` | Wrong directory | `cd ~/alert-analysis` |
| Tuned rule count unchanged | Rules not reloaded | Restart Suricata with the updated config |

## Cleanup

Restore or keep your tuned rule deliberately, then clear analysis artefacts:

```bash
sudo pkill suricata || true
cp /etc/suricata/lab.rules ~/suricata-lab/lab.rules.backup
rm -rf ~/alert-analysis
```

`pkill` stops any engine; `cp` preserves the tuned rules; `rm -rf` removes only the copied analysis files. This is a destructive command limited to a directory you created in your home folder; confirm the path before running it.

## Questions

1. Why is `jq` more reliable than `grep` for counting alerts?
2. What makes a true positive "true" in this lab but not necessarily in production?
3. What detection goal would make `flags:S` an inappropriate restriction?
4. How would you detect that stray non-lab traffic entered your capture?
5. Why must you validate a rule with `suricata -T` after every edit?

## References

- [Suricata Eve JSON Output](https://docs.suricata.io/en/latest/output/eve/eve-json-output.html) — Open Information Security Foundation, current (7.x). Accessed 2026-11-23.
- [Suricata Fast Log Output](https://docs.suricata.io/en/latest/output/fast.html) — Open Information Security Foundation, current. Accessed 2026-11-23.
- [NIST SP 800-94: Guide to Intrusion Detection and Prevention Systems](https://doi.org/10.6028/NIST.SP.800-94) — NIST, 2007. Accessed 2026-11-23.
- [Zeek Logging Framework](https://docs.zeek.org/en/master/frameworks/logging.html) — Zeek Project, current. Accessed 2026-11-23.
- [jq Manual](https://jqlang.github.io/jq/manual/) — jq Project, current (1.6+). Accessed 2026-11-23.
- [RFC 793: Transmission Control Protocol](https://www.rfc-editor.org/rfc/rfc793) — IETF, 1981. Accessed 2026-11-23.
