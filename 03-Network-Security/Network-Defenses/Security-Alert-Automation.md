---
title: Security Alert Automation
aliases:
  - Automated Alerting
  - Alert Pipeline Script
tags:
  - network-security
  - automation
  - alerting
  - python
type: tool
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# Security Alert Automation

> [!info]+ Key idea
>
> Security alert automation turns analysis findings into notifications that reach people or systems. A good alert pipeline deduplicates, rate-limits, and enriches findings, and it never takes disruptive action on a single signal. This note builds a Python pipeline that reads findings from [[Log-Analysis-Automation]] and writes alerts to a file and a dummy webhook.

## 1. The Alert Lifecycle

1. Detection produces a finding: a dictionary with source, timestamp, host, type, and severity.
2. Normalisation puts findings from different tools into the same shape.
3. Deduplication collapses repeated findings about the same host and event.
4. Enrichment adds context such as asset owner or known maintenance.
5. Routing sends the alert to the right destination (ticket, email, chat, or SIEM).
6. Suppression silences known-good events for a defined period.
7. Feedback records whether the alert was useful, so rules can be tuned.

> [!warning]+ No auto-remediation here
>
> This pipeline only notifies. Automatically blocking a host based on one anomaly can cause outages and can be abused by an attacker to trigger denial of service. Any remediation must require human approval or multiple independent signals.

## 2. Alert Quality

A useful alert is:

- Actionable: the recipient knows what to do next.
- Specific: it names the host, time, and evidence.
- Timely: it arrives while the event is still relevant.
- Rare enough to matter: excessive alerts cause fatigue and are ignored.

Alert fatigue is the most common failure of alerting projects. Prefer fewer, higher-quality alerts and measure how many were dismissed as false positives.

## 3. Severity Model

| Severity | Meaning | Example |
|---|---|---|
| critical | Active compromise likely | Exfiltration plus rare destination |
| high | Strong indicator, needs prompt review | Scan from internal host to many targets |
| medium | Anomaly worth checking | DNS NXDOMAIN ratio above baseline |
| low | Informational trend | Slight rise in flows/sec |

## 4. Complete Documented Script

```python
#!/usr/bin/env python3
"""Illustrative: deduplicate and route security findings.

Output goes to a local JSONL file and an optional dummy webhook URL
from the environment variable LAB_WEBHOOK_URL. No real messages are sent.
Dependencies: Python 3.11+ standard library.
"""
import argparse
import json
import os
import time
from pathlib import Path

def parse_args():
    parser = argparse.ArgumentParser(description="Route security alerts")
    parser.add_argument("--findings", required=True, help="JSON file of findings")
    parser.add_argument("--out", default="/tmp/lab-alerts.jsonl", help="JSONL output")
    parser.add_argument("--cooldown", type=int, default=300,
                        help="seconds to suppress duplicate host/type alerts")
    return parser.parse_args()

def load_findings(path):
    """Read a JSON list of finding dictionaries."""
    data = json.loads(Path(path).read_text(encoding="utf-8"))
    if not isinstance(data, list):
        raise ValueError("findings file must contain a JSON list")
    return data

def normalize(raw):
    """Ensure each finding has the expected keys with safe defaults."""
    return {
        "ts": raw.get("ts", int(time.time())),
        "host": str(raw.get("host", "unknown")),
        "type": str(raw.get("type", "generic")),
        "severity": str(raw.get("severity", "low")),
        "evidence": str(raw.get("evidence", "")),
    }

def deduplicate(findings, cooldown):
    """Keep a finding only if the same host/type was not seen recently."""
    last_seen = {}
    kept = []
    for finding in findings:
        key = (finding["host"], finding["type"])
        previous = last_seen.get(key)
        if previous is not None and finding["ts"] - previous < cooldown:
            continue
        last_seen[key] = finding["ts"]
        kept.append(finding)
    return kept

def write_alerts(findings, path):
    """Append one JSON object per line so runs accumulate safely."""
    with Path(path).open("a", encoding="utf-8") as handle:
        for finding in findings:
            handle.write(json.dumps(finding, sort_keys=True) + "\n")

def notify_dummy(findings):
    """Print what would be sent; never contacts an external service by default."""
    url = os.environ.get("LAB_WEBHOOK_URL")
    if not url:
        print("No LAB_WEBHOOK_URL set; dummy notification only")
        return
    # Placeholder: in a real deployment validate the URL and use 'requests'
    # with a timeout. This lab version deliberately sends nothing.
    for finding in findings:
        print(f"WOULD POST to {url}: {finding['severity']} {finding['type']} "
              f"on {finding['host']}")

def main():
    args = parse_args()
    raw = load_findings(args.findings)
    normalized = [normalize(item) for item in raw]
    alerts = deduplicate(normalized, args.cooldown)
    write_alerts(alerts, args.out)
    notify_dummy(alerts)
    print(f"Emitted {len(alerts)} alerts from {len(raw)} findings")

if __name__ == "__main__":
    main()
```

Line-by-line explanation of important parts:

- `json.loads(Path(path).read_text(...))` reads the findings file; a malformed file raises `JSONDecodeError`.
- `normalize` fills missing keys with defaults so downstream code never raises `KeyError`.
- `deduplicate` keeps a dictionary keyed by `(host, type)` with the last alert timestamp; a repeated finding inside the cooldown window is dropped. This is rate limiting at the alert layer.
- The cooldown is an argument, so it can be tuned without editing code.
- `write_alerts` opens the output in append mode `"a"`, so successive runs build a history instead of overwriting evidence.
- `notify_dummy` reads `LAB_WEBHOOK_URL` from the environment; if absent it prints a placeholder. The script never actually contacts a service, which keeps the lab safe.
- `os.environ` avoids hard-coded endpoints and credentials ([[Secrets-Management]]).

Example findings file (illustrative):

```json
[
  {"ts": 1763904000, "host": "192.168.56.10", "type": "dns_nxdomain", "severity": "medium", "evidence": "NXDOMAIN ratio 0.58"},
  {"ts": 1763904010, "host": "192.168.56.10", "type": "dns_nxdomain", "severity": "medium", "evidence": "repeat"}
]
```

Execution:

```bash
python alert-router.py --findings /tmp/findings.json \
  --out /tmp/lab-alerts.jsonl --cooldown 300
```

Expected output (illustrative):

```text
No LAB_WEBHOOK_URL set; dummy notification only
Emitted 1 alerts from 2 findings
```

The second finding was suppressed by the 300-second cooldown. Errors: `JSONDecodeError` means malformed input; a permission error on the output path means an unwritable directory. Verification: `wc -l /tmp/lab-alerts.jsonl` should equal the emitted count. Security implications: alerts contain host details; protect the output and never send to a real channel without authorisation. Cleanup: remove the JSONL file when the exercise ends.

## 5. Enrichment and Routing in Practice

Real alert platforms add context before notifying:

- Asset owner and criticality from the inventory ([[Automated-Network-Inventory]]).
- Known maintenance windows, so planned scans are suppressed.
- Threat intelligence reputation for external destinations.
- Correlation with other findings, so multiple weak signals combine into one strong alert.

Routing rules usually depend on severity: critical alerts page a responder, medium alerts create tickets, low alerts go to a dashboard.

## 6. Detection Engineering and Tuning

Track metrics about the alerting system itself:

- Alerts per day by rule: a rule that suddenly fires constantly is broken.
- False-positive rate from analyst feedback.
- Time to acknowledge and resolve.
- Suppressed duplicates: high numbers may indicate a noisy source.

Tune by raising thresholds, narrowing scope to relevant host groups, or adding suppression for known-good events.

> [!tip]+ Test both paths
>
> Verify that a genuine finding produces an alert and that a duplicate inside the cooldown is suppressed. Without both tests, a bug in rate limiting can hide real incidents.

## 7. Limitations

- In-memory deduplication resets when the script restarts; a persistent store is needed for long cooldowns.
- The script trusts incoming timestamps; clock skew can break cooldown logic.
- No real notification is implemented, by design.
- Findings must already be structured; raw logs need [[Log-Analysis-Automation]] first.
- Alerting without a response process produces noise, not security.

## References

- [NIST SP 800-61 Rev. 2: Computer Security Incident Handling Guide](https://doi.org/10.6028/NIST.SP.800-61r2) — NIST, 2013. Accessed 2026-11-23.
- [Python Documentation: json module](https://docs.python.org/3/library/json.html) — Python Software Foundation, current. Accessed 2026-11-23.
- [Python Documentation: os.environ](https://docs.python.org/3/library/os.html) — Python Software Foundation, current. Accessed 2026-11-23.
- [MITRE ATT&CK](https://attack.mitre.org/) — MITRE, current. Accessed 2026-11-23.
- [NIST Cybersecurity Framework 2.0](https://www.nist.gov/cyberframework) — NIST, 2024. Accessed 2026-11-23.
