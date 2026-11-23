---
title: Generate a Network Traffic Baseline
aliases:
  - Traffic Baseline Lab
  - Network Baseline Statistics
tags:
  - network-security
  - monitoring
  - baseline
  - statistics
  - lab
type: lab
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# Generate a Network Traffic Baseline

> [!info]+ Key idea
>
> A traffic baseline is a description of what "normal" looks like on your own network. In this lab you collect lab-only connection counts, compute means and simple thresholds, and learn that a baseline is a measurement of your environment, not a universal constant.

> [!warning]+ Isolated lab only and illustrative data
>
> Use only an isolated Ubuntu VM and the private range `192.168.56.0/24`. Never capture third-party traffic and never scan public IPs. All traffic numbers in this lab are invented examples for teaching, clearly labelled illustrative; your real numbers will differ.

## Title

Building a Simple Traffic Baseline from Lab Data

## Objective

Collect a short series of connection-count observations from your isolated lab, compute basic statistics (mean, deviation, and threshold), and document a baseline that can later be used to spot an injected anomaly. All measurements come from your own VMs on `192.168.56.0/24`.

## Difficulty

Intermediate. Requires basic arithmetic and Python or shell scripting.

## Learning Outcomes

After this lab you can:

1. Explain what a baseline is and why it must be built from your own environment.
2. Collect per-interval connection counts from lab logs.
3. Compute a mean and a simple deviation-based threshold.
4. Express a baseline as a rule such as "alert above X connections per minute".
5. State the limitations of a small, short baseline.

## Prerequisites

- Completed [[Use-Zeek-for-Connections]] so `conn.log` exists.
- Python 3.11+ or shell tools (`awk`, `sort`).
- Understanding of [[Traffic-Baselines]] and [[Network-Anomaly-Detection]] concepts.
- A lab client and server on `192.168.56.0/24`.

## Required Tools

| Tool | Purpose | Assumed version |
|---|---|---|
| Zeek | Produces `conn.log` with timestamps | 6.x |
| `zeek-cut` | Extract timestamp column | bundled with Zeek |
| Python 3 | Compute statistics | 3.11+ |
| `awk`, `sort` | Shell alternative for counts | bundled |
| `curl`, `dig`, `ping` | Generate repeatable lab traffic | bundled |

## Lab Environment

The monitoring VM at `192.168.56.10` runs Zeek on `ens160`, observing a client at `192.168.56.20` and a server at `192.168.56.30`. You will divide time into one-minute intervals and count how many connections start in each interval. Because the lab is tiny, counts are small; the purpose is to learn the method, not to model a large network.

## Network Topology

```mermaid
flowchart LR
    CL["Lab client 192.168.56.20"] -->|"repeatable requests"| SW["Internal virtual switch (isolated)"]
    SV["Lab server 192.168.56.30"] --> SW
    SW --> MON["Monitoring VM 192.168.56.10 ens160"]
    MON --> Z["Zeek writes conn.log"]
    Z --> TS["Extract ts field per connection"]
    TS --> BIN["Bucket into 1-minute intervals"]
    BIN --> STAT["Compute mean and threshold"]
    STAT --> BASE["Documented lab baseline"]
```

The pipeline turns raw timestamps into a per-minute count, then into a statistical rule. The baseline is only meaningful for the same lab conditions that produced it.

## IP Addressing Plan

| Device | Interface | IP address | Role |
|---|---|---|---|
| Host machine | `vboxnet0` | `192.168.56.1` | Virtual gateway, no guest DHCP |
| Monitoring VM | `ens160` | `192.168.56.10` | Runs Zeek and computes baseline |
| Lab client | `ens160` | `192.168.56.20` | Generates steady, repeatable traffic |
| Lab server | `ens160` | `192.168.56.30` | Answers requests |
| Subnet | — | `192.168.56.0/24` | Isolated internal network only |

## Safety Requirements

- Collect data only from `192.168.56.0/24` and only your own VMs.
- Never capture third-party traffic and never scan public IPs.
- Do not treat invented example numbers as real measurements; label them illustrative.
- Keep the traffic generation steady; a bursty or uncontrolled source makes the baseline meaningless.
- Delete collected logs when the lab is complete.

## Initial Configuration

Prepare a clean working directory and confirm Zeek logs are available:

```bash
mkdir -p ~/baseline-lab
cp ~/zeek-lab/conn.log ~/baseline-lab/conn.log 2>/dev/null || echo "no prior conn.log; generate one first"
head -5 ~/baseline-lab/conn.log
```

`mkdir -p` creates the directory; `cp` copies an existing connection log if present; `head -5` shows the directive lines. Expected output: lines beginning with `#` that define fields. If no file exists, complete [[Use-Zeek-for-Connections]] first.

## Step-by-Step Procedure

### Step 1: Generate steady lab traffic

From the client VM, run a loop that makes a few requests per minute:

```bash
for i in $(seq 1 10); do curl -sS http://192.168.56.30/ -o /dev/null; sleep 6; done
```

`seq 1 10` produces ten iterations; `sleep 6` spaces them roughly one every six seconds. Purpose: create a repeatable, low-rate pattern. Expected output: no errors; ten HTTP requests. Keep the Zeek capture running during this loop.

### Step 2: Extract connection timestamps

```bash
cd ~/baseline-lab
zeek-cut ts < conn.log | grep -v '^#' > ts.txt
wc -l ts.txt
```

`zeek-cut ts` prints only the timestamp column; `grep -v '^#'` removes directive lines; `wc -l` counts observations. Purpose: produce a clean list of epoch timestamps. Expected output is a count equal to the number of connections, including DNS and failed attempts.

### Step 3: Bucket timestamps into one-minute intervals with Python

Save as `bucket.py`:

```python
#!/usr/bin/env python3
"""Bucket Zeek connection timestamps into fixed one-minute intervals."""
from collections import Counter

counts = Counter()
with open("ts.txt", encoding="utf-8") as fh:
    for line in fh:
        ts = float(line.strip())
        counts[int(ts // 60) * 60] += 1   # floor to the minute
for minute in sorted(counts):
    print(minute, counts[minute])
```

`int(ts // 60) * 60` rounds a timestamp down to the start of its minute. `Counter` tallies how many connections fall in each bucket. Purpose: convert raw times into a time series. Run with `python3 bucket.py > per-minute.txt`. Expected output is lines such as `1690000000 4`, meaning four connections began in that minute.

### Step 4: Compute mean and deviation threshold

Save as `baseline.py`:

```python
#!/usr/bin/env python3
"""Compute a simple mean and a mean-plus-2*stddev threshold."""
import statistics

values = []
with open("per-minute.txt", encoding="utf-8") as fh:
    for line in fh:
        values.append(int(line.split()[1]))
mean = statistics.mean(values)
sd = statistics.pstdev(values)
threshold = mean + 2 * sd
print(f"observations={len(values)}")
print(f"mean={mean:.2f}")
print(f"stddev={sd:.2f}")
print(f"threshold={threshold:.2f}")
```

`statistics.mean` averages the counts; `pstdev` computes population standard deviation, a measure of spread; `threshold` is two standard deviations above the mean, a simple rule of thumb that flags unusually high activity. Purpose: turn a time series into a numeric baseline. Run with `python3 baseline.py`. Expected output is four lines with the computed values. An error such as `StatisticsError: mean requires at least one data point` means `per-minute.txt` is empty; return to step 2.

### Step 5: Record the baseline

Illustrative lab baseline (invented numbers, not from a real capture):

| Interval (lab minute) | Connections | Note |
|---|---|---|
| 1 | 4 | steady HTTP loop |
| 2 | 5 | includes DNS lookup |
| 3 | 4 | steady |
| 4 | 6 | includes failed TCP attempt |
| 5 | 5 | steady |

From these illustrative values: mean = 4.8, standard deviation ≈ 0.75, threshold ≈ 6.3. A minute with more than about six connections would be suspicious under this baseline. These numbers are teaching examples only; your own data will produce different values.

### Step 6: Express the baseline as a detection idea

A baseline becomes useful when written as a rule: "alert if lab connections in one minute exceed the computed threshold". For a Zeek-based implementation you would count `conn.log` rows per minute in a scheduled script and write a notice; that automation belongs in [[Network-Monitoring-Scripts]]. In this lab, simply re-run `baseline.py` on new data and compare the maximum count to the threshold.

## Commands

Key commands: `zeek-cut ts < conn.log | grep -v '^#' > ts.txt` (extract timestamps), `python3 bucket.py > per-minute.txt` (bucket), `python3 baseline.py` (statistics), and `wc -l` (sanity check). No `sudo` is needed because all files are in your home directory. The Python scripts take no arguments; they read fixed filenames in the working directory.

## Scripts

The two Python scripts above are the core of the lab. A shell-only alternative for bucketing and counting is:

```bash
awk '{print int($1/60)*60}' ts.txt | sort | uniq -c
```

`awk` computes the minute bucket, `sort` groups identical buckets, and `uniq -c` counts them. Purpose: produce the same per-minute counts without Python. Expected output has the same two-column shape as `bucket.py`. Use this if Python is unavailable.

## Expected Output

Illustrative `baseline.py` output (invented lab data):

```text
observations=5
mean=4.80
stddev=0.75
threshold=6.30
```

This is labelled illustrative. Real output depends on how much traffic you generated and how long you ran Zeek.

## Packet-Level Explanation

A "connection" in `conn.log` corresponds to a real flow visible in packets. For TCP, Zeek creates a record when it sees a SYN and finalises it at FIN or RST; each request in your `curl` loop therefore adds one connection record with fields `id.orig_h` = `192.168.56.20`, `id.resp_h` = `192.168.56.30`, `id.resp_p` = 80, and `conn_state` = `SF`. A DNS lookup adds a UDP connection with `id.resp_p` = 53 and a `dns.log` entry. The failed TCP attempt adds a record with `conn_state` = `S0` or `REJ`. Because the baseline counts these records, it is really counting starting flows, not bytes. If you changed the traffic mix, the baseline would shift, which is why the method only works when generation is repeatable.

## Security Analysis

Baselines turn subjective "this looks busy" judgements into measurement. They are central to anomaly detection but have clear limits. Five minutes of lab data cannot capture daily or weekly cycles, so a threshold derived from it would be useless in a real enterprise. A mean-plus-two-standard-deviations rule assumes roughly stable, symmetric data; network traffic is often bursty and skewed, so percentiles are often preferred in production. An attacker who knows your baseline can stay below it, a problem called "low and slow". Use a baseline as one signal alongside signatures and host data, not as a standalone verdict. See [[Network-Anomaly-Detection]] and [[Traffic-Baselines]].

## Verification

You have succeeded when:

- `ts.txt` contains only numeric timestamps.
- `per-minute.txt` has multiple minute buckets with counts.
- `baseline.py` prints mean, standard deviation, and threshold without errors.
- The documented baseline is labelled illustrative and refers only to lab addresses.

## Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| `StatisticsError` in baseline | Empty per-minute file | Re-extract timestamps from conn.log |
| `NaN` values | Non-numeric lines in ts.txt | Re-run `grep -v '^#'` and check format |
| Only one minute bucket | Traffic too short | Run the generation loop longer |
| Counts far above example | DNS and retries included | Note the mix; document what you counted |
| Permission denied reading conn.log | Copied file owned by root | Copy from Zeek directory into home |

## Cleanup

Remove only the files created in this lab:

```bash
sudo pkill -f 'zeek -i' || true
rm -rf ~/baseline-lab
```

`pkill` stops any live Zeek process; `rm -rf` deletes the working directory. This is destructive, so confirm the path before running. No system configuration was changed, so no further rollback is needed.

## Questions

1. Why must a baseline be built from your own environment?
2. What does standard deviation measure in the baseline calculation?
3. Why is a five-minute lab baseline not suitable for production?
4. How could an attacker evade a simple threshold rule?
5. What is the difference between counting connections and counting bytes?

## References

- [NIST SP 800-94: Guide to Intrusion Detection and Prevention Systems](https://doi.org/10.6028/NIST.SP.800-94) — NIST, 2007. Accessed 2026-11-23.
- [Zeek conn.log Documentation](https://docs.zeek.org/en/master/logs/conn.html) — Zeek Project, current (6.x). Accessed 2026-11-23.
- [NIST SP 800-55 Rev. 1: Performance Measurement Guide for Information Security](https://doi.org/10.6028/NIST.SP.800-55r1) — NIST, 2008. Accessed 2026-11-23.
- [Python statistics Module Documentation](https://docs.python.org/3/library/statistics.html) — Python Software Foundation, current (3.11+). Accessed 2026-11-23.
- [RFC 793: Transmission Control Protocol](https://www.rfc-editor.org/rfc/rfc793) — IETF, 1981. Accessed 2026-11-23.
- [Wireshark User Guide](https://www.wireshark.org/docs/wsug_html_chunked/) — Wireshark Foundation, current. Accessed 2026-11-23.
