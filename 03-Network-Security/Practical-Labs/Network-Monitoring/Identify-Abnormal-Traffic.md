---
title: Identify Abnormal Traffic in a Lab Baseline
aliases:
  - Abnormal Traffic Detection Lab
  - Baseline Anomaly Injection Lab
tags:
  - network-security
  - monitoring
  - anomaly-detection
  - baseline
  - lab
type: lab
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# Identify Abnormal Traffic in a Lab Baseline

> [!info]+ Key idea
>
> An anomaly is a deviation from a measured baseline. In this lab you reuse the baseline from [[Generate-Traffic-Baseline]], inject one controlled anomaly into lab traffic on `192.168.56.0/24`, and detect it by comparing new observations against a threshold.

> [!warning]+ Isolated lab only and illustrative data
>
> Work only on an isolated Ubuntu VM using the private range `192.168.56.0/24`. Never capture third-party traffic and never scan public IPs. The anomaly is traffic you generate yourself against your own lab server. All example numbers are invented and labelled illustrative.

## Title

Injecting and Detecting an Anomaly in Lab Traffic

## Objective

Build a short baseline, introduce a single deliberate change in traffic volume, and detect it using a simple statistical threshold. You will practise the full loop: measure, set a threshold, generate, compare, and explain.

## Difficulty

Intermediate. Builds on traffic capture and baseline labs.

## Learning Outcomes

After this lab you can:

1. Explain the difference between a signature and an anomaly detector.
2. Reuse a baseline to define a numeric threshold.
3. Inject a controlled anomaly without affecting any external system.
4. Detect the anomaly by comparing counts to the threshold.
5. Describe false positives and false negatives in this context.

## Prerequisites

- Completed [[Generate-Traffic-Baseline]] and have its per-minute data or understand the method.
- Zeek 6.x producing `conn.log`, or tcpdump logs you can count.
- Python 3.11+ for the comparison script.
- Understanding of [[Network-Anomaly-Detection]] and [[Suspicious-Traffic-Detection]].

## Required Tools

| Tool | Purpose | Assumed version |
|---|---|---|
| Zeek | Produces `conn.log` counts | 6.x |
| `zeek-cut` | Extract timestamps | bundled |
| Python 3 | Compute baseline and compare | 3.11+ |
| `curl` or `ping` | Generate normal and anomalous traffic | bundled |
| `timeout` | Bound capture and loops | coreutils |
| `nc` (optional) | Simple lab listener | netcat-openbsd |

## Lab Environment

The monitoring VM at `192.168.56.10` observes client `192.168.56.20` and server `192.168.56.30` on an isolated internal virtual switch. First you collect a few minutes of steady traffic. Then, during one interval, the client sends many more requests than usual to the lab server. The detector compares per-minute connection counts against a threshold derived from the baseline. Nothing leaves the lab.

## Network Topology

```mermaid
flowchart LR
    CL["Lab client 192.168.56.20"] -->|"normal traffic"| SW["Internal virtual switch (isolated)"]
    CL -->|"bursty anomaly"| SW
    SV["Lab server 192.168.56.30"] --> SW
    SW --> MON["Monitoring VM 192.168.56.10 ens160"]
    MON --> Z["Zeek conn.log"]
    Z --> CNT["Per-minute counts"]
    BASE["Stored baseline threshold"] --> CMP["Compare count vs threshold"]
    CNT --> CMP
    CMP --> ALERT["Anomaly flagged or not"]
```

The baseline threshold is a separate input; the current count is measured the same way as the baseline so the comparison is fair.

## IP Addressing Plan

| Device | Interface | IP address | Role |
|---|---|---|---|
| Host machine | `vboxnet0` | `192.168.56.1` | Virtual gateway, no guest DHCP |
| Monitoring VM | `ens160` | `192.168.56.10` | Runs Zeek and detector |
| Lab client | `ens160` | `192.168.56.20` | Generates normal and anomalous traffic |
| Lab server | `ens160` | `192.168.56.30` | Receives all traffic |
| Subnet | — | `192.168.56.0/24` | Isolated internal network only |

## Safety Requirements

- Generate all traffic inside `192.168.56.0/24` only.
- Never capture third-party traffic and never scan public IPs.
- The anomaly must be a volume change against your own lab server, not a flood against any external host.
- Keep the burst modest and brief; the goal is detection practice, not a denial-of-service test.
- Label all example numbers illustrative; do not present them as real measurements.

## Initial Configuration

Prepare a working directory and confirm the lab server responds:

```bash
mkdir -p ~/anomaly-lab
curl -sS --max-time 3 http://192.168.56.30/ -o /dev/null && echo "lab server reachable"
```

`mkdir -p` creates the directory; `curl` verifies the server. Expected output: `lab server reachable`. If not, start the web service on the lab server before continuing.

## Step-by-Step Procedure

### Step 1: Collect a short baseline

Start Zeek for several minutes:

```bash
cd ~/anomaly-lab
sudo timeout 240 zeek -i ens160 local
```

From the client, generate a steady pattern, for example one request every twelve seconds:

```bash
for i in $(seq 1 20); do curl -sS http://192.168.56.30/ -o /dev/null; sleep 12; done
```

Purpose: create a repeatable low-rate baseline. Expected output: no errors; twenty requests over roughly four minutes. Keep Zeek running for the whole loop.

### Step 2: Compute the baseline and threshold

Reuse the method from [[Generate-Traffic-Baseline]]. Save as `compare.py`, which both builds the baseline from a file named `baseline-minutes.txt` and checks a new file named `test-minutes.txt`:

```python
#!/usr/bin/env python3
"""Compare new per-minute traffic counts to a baseline threshold."""
import statistics

def load(path):
    values = []
    with open(path, encoding="utf-8") as fh:
        for line in fh:
            values.append(int(line.split()[1]))
    return values

baseline = load("baseline-minutes.txt")
test = load("test-minutes.txt")
mean = statistics.mean(baseline)
sd = statistics.pstdev(baseline)
threshold = mean + 2 * sd
print(f"baseline_mean={mean:.2f} threshold={threshold:.2f}")
for n, value in enumerate(test, start=1):
    verdict = "ANOMALY" if value > threshold else "normal"
    print(f"minute={n} count={value} verdict={verdict}")
```

`load` reads two-column minute/count files; `statistics.mean` and `pstdev` produce the threshold; each test value is compared to it. Purpose: implement the detector in a few readable lines. Run with `python3 compare.py`. Expected output is a threshold line and one verdict per test minute. If the file is missing, generate it from Zeek timestamps as in the baseline lab.

### Step 3: Inject one controlled anomaly

Start a fresh Zeek capture and, during one minute, send a burst from the client:

```bash
cd ~/anomaly-lab
sudo timeout 180 zeek -i ens160 local
```

In a second terminal on the client, first keep normal traffic going, then inject a burst:

```bash
for i in $(seq 1 6); do curl -sS http://192.168.56.30/ -o /dev/null; sleep 10; done
for i in $(seq 1 30); do curl -sS http://192.168.56.30/ -o /dev/null; done
```

The first loop is normal traffic; the second produces thirty rapid requests to the lab server, raising that minute's connection count. Purpose: create a single obvious deviation. Expected output: the burst completes quickly with no errors. This is a lab-only volume change, not an attack on any external system.

### Step 4: Extract counts and compare

```bash
zeek-cut ts < conn.log | grep -v '^#' > ts-test.txt
awk '{print int($1/60)*60}' ts-test.txt | sort | uniq -c | awk '{print $2, $1}' > test-minutes.txt
python3 compare.py
```

`zeek-cut` extracts timestamps, `awk` buckets by minute, `uniq -c` counts, and the final `awk` swaps columns into the `minute count` format the script expects. Purpose: turn packets into the detector's input. Expected output shows `ANOMALY` on the burst minute and `normal` elsewhere.

### Step 5: Explain the detection with packet evidence

Inspect the anomalous minute in the capture:

```bash
zeek-cut ts id.orig_h id.resp_h id.resp_p conn_state < conn.log | tail -35
```

Purpose: confirm the extra connections came from `192.168.56.20` to `192.168.56.30` on port 80 with normal states. If states are `SF`, the anomaly is simply higher volume, not a failure; if many are `S0`, investigate a service problem instead.

## Commands

Core commands: `sudo timeout 240 zeek -i ens160 local` (baseline capture), `for ... curl ... sleep ...` (traffic generation), `zeek-cut ts < conn.log` (extract timestamps), `awk ... | sort | uniq -c` (bucket counts), and `python3 compare.py` (detect). Live capture needs `sudo`; analysis does not. `timeout` bounds every capture.

## Scripts

The `compare.py` script is the detector. A shell-only threshold check for a single value is:

```bash
COUNT=$(wc -l < ts-test.txt)
THRESHOLD=20
if [ "$COUNT" -gt "$THRESHOLD" ]; then echo "ANOMALY: $COUNT > $THRESHOLD"; else echo "normal: $COUNT"; fi
```

Purpose: show the logic in its simplest form. Expected output is one verdict line. Replace `20` with your computed threshold. This is illustrative; the Python script is preferred because it derives the threshold from data.

## Expected Output

Illustrative detector output (invented lab data):

```text
baseline_mean=4.60 threshold=6.18
minute=1 count=5 verdict=normal
minute=2 count=4 verdict=normal
minute=3 count=31 verdict=ANOMALY
minute=4 count=5 verdict=normal
```

These numbers are illustrative examples, not real measurements. The exact threshold depends on your baseline; the burst minute should exceed it.

## Packet-Level Explanation

The detector counts connection records, so each flagged unit corresponds to TCP traffic. In the burst minute, the client opened about thirty TCP connections to `192.168.56.30:80`, each beginning with a SYN, followed by SYN-ACK and ACK, and ending with a FIN exchange, which Zeek records as state `SF`. The IPv4 source is always `192.168.56.20` and destination `192.168.56.30`, so the anomaly is purely volumetric: same endpoints, same port, much higher rate. A signature-based system would not alert because no packet contains a malicious pattern. An anomaly detector notices only the count. This distinction explains why [[Anomaly-Based-Detection]] complements [[Network-Signature-Based-Detection]].

## Security Analysis

Anomaly detection answers a different question from signature matching: "is this unusual?" rather than "is this known bad?". Its strength is spotting novel behaviour such as a new host scanning or a sudden exfiltration burst. Its weakness is ambiguity: a legitimate backup or software update can look like an attack, producing a false positive, while a slow attacker can stay below the threshold and produce a false negative. Two standard deviations above the mean is a teaching heuristic; production systems often use percentiles, seasonal baselines, and multiple features such as bytes, distinct ports, and destination count. Always investigate with context before responding. See [[IDS-False-Positives]] and [[Alert-Correlation]]. In this lab the injected burst is harmless and the anomaly is known by construction, so ground truth is clear.

## Verification

You have succeeded when:

- A baseline mean and threshold are printed.
- The burst minute is labelled `ANOMALY` and other minutes `normal`.
- Extra connections originate from `192.168.56.20` to `192.168.56.30` only.
- No traffic outside `192.168.56.0/24` appears in the logs.

## Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| No `ANOMALY` printed | Burst too small | Increase burst count modestly |
| Every minute flagged | Baseline too narrow | Collect a longer, steadier baseline |
| `FileNotFoundError` in compare | Missing minute files | Rebuild from `conn.log` first |
| Threshold is zero | Baseline values identical | Add small natural variation |
| Unexpected addresses logged | Wrong network setting | Stop and recheck VM isolation |

## Cleanup

Stop captures and delete the working files:

```bash
sudo pkill -f 'zeek -i' || true
rm -rf ~/anomaly-lab
```

`pkill` stops live Zeek; `rm -rf` removes only the directory created in this lab. This is destructive, so confirm the path. Verify no capture process remains with `pgrep -a zeek`.

## Questions

1. How does anomaly detection differ from signature detection?
2. What is a false positive in this lab context?
3. Why can a slow attacker evade this threshold?
4. Why must the baseline and test data be collected the same way?
5. What additional features besides connection count could improve detection?

## References

- [NIST SP 800-94: Guide to Intrusion Detection and Prevention Systems](https://doi.org/10.6028/NIST.SP.800-94) — NIST, 2007. Accessed 2026-11-23.
- [NIST SP 800-55 Rev. 1: Performance Measurement Guide for Information Security](https://doi.org/10.6028/NIST.SP.800-55r1) — NIST, 2008. Accessed 2026-11-23.
- [Zeek conn.log Documentation](https://docs.zeek.org/en/master/logs/conn.html) — Zeek Project, current (6.x). Accessed 2026-11-23.
- [RFC 793: Transmission Control Protocol](https://www.rfc-editor.org/rfc/rfc793) — IETF, 1981. Accessed 2026-11-23.
- [Python statistics Module Documentation](https://docs.python.org/3/library/statistics.html) — Python Software Foundation, current (3.11+). Accessed 2026-11-23.
- [Suricata User Guide](https://docs.suricata.io/) — Open Information Security Foundation, current (7.x). Accessed 2026-11-23.
