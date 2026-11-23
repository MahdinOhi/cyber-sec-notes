---
title: "Lab: Build a Network Monitoring Script"
aliases:
  - Monitoring Script Lab
  - Python Network Monitor
tags:
  - network-security
  - python
  - lab
  - monitoring
type: lab
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# Lab: Build a Network Monitoring Script

> [!info]+ Key idea
>
> A monitoring script watches traffic on your own lab interface and reports what it sees — protocol counts, top talkers, and simple alerts — in near real time. Using Scapy's `sniff()` with a filter limited to `192.168.56.0/24`, you build the core of a small network monitor without touching any external network.

> [!warning]+ Monitor only your own lab interface
>
> Run this script ONLY on an interface attached to the isolated `192.168.56.0/24` host-only network, and keep the BPF filter restricted to that lab range. Never capture third-party traffic, never bridge the lab to production, and never use monitor mode to listen to networks you do not own. If in doubt about an interface, stop and check with `ip -br addr`.

## Title

Build a Network Monitoring Script: Live Sniffing, Baselines, and Simple Alerts with Scapy

## Objective

You will write a complete Python program that uses Scapy's `sniff()` to capture live traffic on your lab interface, count protocols and top talkers over a time window, and emit log messages when a threshold is exceeded (for example, an unusual number of ARP requests). You will generate normal and anomalous lab traffic, observe the monitor's output, and explain how this is the foundation of network anomaly detection.

## Difficulty

Intermediate to advanced. You need Python basics, Scapy packet inspection from [[Parse-PCAP-Files]], and monitoring concepts from [[Network-Monitoring]] and [[Network-Anomaly-Detection]] in this domain.

## Learning Outcomes

After completing this lab you will be able to:

- Use Scapy's `sniff()` with a BPF capture filter to watch a live interface.
- Aggregate traffic metrics over a fixed monitoring window.
- Identify top talkers by source IP and count protocols.
- Emit threshold-based alerts using standard-library `logging`.
- Explain the difference between a baseline and an anomaly.
- Keep live capture strictly scoped to an authorised lab network.

## Prerequisites

- Python 3.11+ with a venv and Scapy installed (from [[Parse-PCAP-Files]]).
- A lab VM 192.168.56.10 attached to an isolated host-only interface `enp0s8`.
- Another lab VM 192.168.56.20 you own to generate traffic.
- Understanding of [[Traffic-Baselines]] and [[Network-Monitoring-Fundamentals]].

## Required Tools

| Tool | Purpose | Assumed version |
|---|---|---|
| Python 3.11 + Scapy | Live capture and analysis | 3.11 / Scapy 2.5 |
| `ip` (iproute2) | Confirm lab interface | 5.x |
| `ping`, `curl` | Generate normal lab traffic | standard |
| `logging`, `collections`, `signal` | Standard-library modules | bundled |

No third-party packages beyond Scapy; logging is standard library, satisfying the requirement.

## Lab Environment

- Monitor VM: Ubuntu 24.04, 192.168.56.10, interface `enp0s8`, host-only network.
- Traffic generator: your VM 192.168.56.20 (ping, curl, SSH).
- The network is isolated with no production path. The BPF filter `net 192.168.56.0/24` limits what the script captures.
- The monitor runs for a fixed window (for example 30 seconds) and then prints a report.

## Network Topology

```mermaid
flowchart LR
    GEN["Your VM 192.168.56.20<br/>generates lab traffic"]
    MON["Monitor VM 192.168.56.10<br/>Scapy sniff() on enp0s8"]
    ALERT["Report + log alerts<br/>top talkers, protocol counts"]
    GEN -->|"lab traffic on 192.168.56.0/24"| MON
    MON --> ALERT
```

The diagram shows one lab host generating traffic and your monitor VM capturing it through a restricted filter. The monitor works on a normal (managed) interface; no monitor mode or promiscuous access to other networks is used.

## IP Addressing Plan

| Device | Interface | IP address | Purpose |
|---|---|---|---|
| Monitor VM | enp0s8 | 192.168.56.10 | Runs the monitoring script |
| Traffic generator | host-only | 192.168.56.20 | Generates normal/anomalous traffic |
| Lab gateway | internal | 192.168.56.1 | Optional DNS/DHCP source |
| Capture filter | — | `net 192.168.56.0/24` | Hard scope limit in BPF filter |

Only private lab addresses. The BPF filter is the primary technical control keeping capture in scope; the interface check is the second.

## Safety Requirements

> [!warning+] Live capture needs strict boundaries
>
> Confirm `enp0s8` is the host-only lab interface before running. The BPF filter must remain `net 192.168.56.0/24`. Do not set the interface to promiscuous mode on a bridged adapter, and do not monitor any network you do not own. Capturing third-party traffic may be illegal.

- Verify the interface with `ip -br addr show` and confirm it carries 192.168.56.10/24.
- Keep the capture window short and the filter narrow.
- Do not persist captures containing data beyond the lab; the script prints counters, not payloads.
- Generate traffic only from your own VMs.
- Use standard-library logging and never log packet payloads that might contain credentials.

## Initial Configuration

1. Confirm the lab interface:

```bash
ip -br addr show
```

Expected output: `enp0s8 UP 192.168.56.10/24 ...`. If you see a different interface or a public IP, stop and reconfigure before continuing. Verification: `ip route` shows `192.168.56.0/24 dev enp0s8`.

2. Prepare the venv and install Scapy:

```bash
mkdir -p ~/netsec-python/monitor && cd ~/netsec-python/monitor
python3 -m venv venv && source venv/bin/activate
python -m pip install --upgrade pip
python -m pip install scapy
```

Expected output: `Successfully installed scapy-2.5.0`. Verification: `python -c "import scapy; print(scapy.__version__)"`.

3. Confirm the traffic generator is reachable:

```bash
ping -c 2 192.168.56.20
```

Expected output: two replies.

## Step-by-Step Procedure

1. Write the monitor `monitor.py`:

```python
#!/usr/bin/env python3
"""Small lab network monitor using Scapy sniff() and standard-library logging.

Watches ONLY 192.168.56.0/24 on a verified lab interface for a fixed window,
then reports protocol counts, top talkers, and simple threshold alerts.
Run with: sudo venv/bin/python monitor.py
"""
import logging
from collections import Counter
from scapy.all import ARP, ICMP, IP, TCP, UDP, sniff

logging.basicConfig(level=logging.INFO, format="%(asctime)s %(levelname)s: %(message)s")

IFACE = "enp0s8"                       # verified host-only lab interface
BPF_FILTER = "net 192.168.56.0/24"     # hard scope limit - lab only
WINDOW = 30                            # seconds to monitor
ARP_ALERT_THRESHOLD = 20               # alert above this many ARP packets
stats = Counter()                      # module-level counters

def classify(pkt):
    """Return a protocol label for a packet."""
    if pkt.haslayer(ARP):
        return "ARP"
    if pkt.haslayer(TCP):
        return "TCP"
    if pkt.haslayer(UDP):
        return "UDP"
    if pkt.haslayer(ICMP):
        return "ICMP"
    return "other"

def handle(pkt):
    """Scapy callback: update counters for each captured packet."""
    stats[classify(pkt)] += 1
    if pkt.haslayer(IP):
        stats["talker:" + pkt[IP].src] += 1

def main():
    logging.info("Monitoring %s on %s for %d seconds", BPF_FILTER, IFACE, WINDOW)
    sniff(iface=IFACE, filter=BPF_FILTER, prn=handle, timeout=WINDOW)
    print("\n=== Monitor report ===")
    print("Protocol counts:")
    for proto in ("ARP", "TCP", "UDP", "ICMP", "other"):
        if stats[proto]:
            print(f"  {proto:<8} {stats[proto]}")
    print("Top talkers (source IP):")
    talkers = [(k.split(":", 1)[1], v) for k, v in stats.items()
               if k.startswith("talker:")]
    for ip, count in sorted(talkers, key=lambda x: -x[1])[:5]:
        print(f"  {ip:<16} {count}")
    if stats["ARP"] > ARP_ALERT_THRESHOLD:
        logging.warning("ALERT: %d ARP packets seen (threshold %d)",
                        stats["ARP"], ARP_ALERT_THRESHOLD)
    else:
        logging.info("No ARP threshold alert (saw %d)", stats["ARP"])

if __name__ == "__main__":
    main()
```

Line-by-line explanation of the important parts:

- `from scapy.all import ... sniff` imports Scapy's `sniff()` function, the heart of live capture. `from collections import Counter` provides counters.
- `logging.basicConfig(... format="%(asctime)s %(levelname)s: %(message)s")` adds timestamps to log lines, useful in monitoring.
- `IFACE = "enp0s8"` and `BPF_FILTER = "net 192.168.56.0/24"` are the two scope controls: a verified interface and a capture filter that matches only the lab subnet. The comment marks them as hard limits.
- `WINDOW = 30` bounds the run; `ARP_ALERT_THRESHOLD = 20` sets a simple anomaly threshold. In a real system you would derive thresholds from a baseline.
- `stats = Counter()` is a module-level counter shared by the callback. `classify(pkt)` uses `haslayer()` checks in specificity order (ARP, TCP, UDP, ICMP) to label each packet.
- `handle(pkt)` is the Scapy callback invoked for every captured packet: it increments the protocol count and, for IP packets, counts the source IP under a `talker:` key.
- `sniff(iface=IFACE, filter=BPF_FILTER, prn=handle, timeout=WINDOW)` starts capture: `iface` selects the interface, `filter` applies the BPF expression, `prn` names the callback, and `timeout` stops after the window. It needs root for raw capture.
- After capture, `main()` prints protocol counts, derives top talkers by stripping the `talker:` prefix, sorts by count, and prints the top five. It logs a warning if ARP count exceeds the threshold — an illustrative anomaly alert (excess ARP can indicate scanning or spoofing).

2. Start the monitor in one terminal:

```bash
sudo venv/bin/python monitor.py
```

Expected output: an INFO line, then a 30-second pause, then the report. Privileges: root, because live capture needs raw sockets.

3. While it runs, generate normal traffic from your other lab VM (another terminal):

```bash
ping -c 10 192.168.56.10
curl -sS http://192.168.56.10 -o /dev/null || true
```

4. Generate an "anomalous" amount of ARP traffic from your own VM to trigger the alert (still in the lab):

```bash
for i in $(seq 1 25); do ping -c 1 -W 1 192.168.56.20 >/dev/null 2>&1; done
```

Each ping may trigger an ARP request if the cache expires; in any case, the loop creates noticeable lab traffic. Expected monitor output (illustrative):

```text
2026-11-23 10:05:00 INFO: Monitoring net 192.168.56.0/24 on enp0s8 for 30 seconds

=== Monitor report ===
Protocol counts:
  ARP      26
  ICMP     40
  TCP      12
Top talkers (source IP):
  192.168.56.20    48
  192.168.56.10    4
2026-11-23 10:05:30 WARNING: ALERT: 26 ARP packets seen (threshold 20)
```

Your numbers will vary with the traffic you generate. The point is that the monitor turned live packets into a readable report and a threshold alert.

## Commands

| Command | Purpose | Key flags | Privileges | Expected output | Common error |
|---|---|---|---|---|---|
| `ip -br addr show` | Verify lab interface | `-br` brief | none | `enp0s8 ... 192.168.56.10/24` | wrong IP → stop |
| `sudo venv/bin/python monitor.py` | Run live monitor | — | root | INFO + report | permission denied → forgot sudo |
| `ping -c 10 192.168.56.10` | Generate lab ICMP | `-c` count | none | ten replies | target down |
| `curl -sS http://192.168.56.10` | Generate lab TCP | `-sS`, `-o` | none | status/empty | no web server → harmless |
| `for i in $(seq 1 25); do ping ...; done` | Generate extra traffic | shell loop | none | quiet | — |

## Scripts

The complete `monitor.py` is in Step 1. It depends on Scapy (venv) and the Python standard library (`logging`, `collections`). It captures only the lab subnet on a verified interface and logs no payload data, only counters. A production monitor would stream metrics to a time-series database, baseline normal traffic, and correlate alerts across sensors; that is the domain of [[Network-Monitoring]] and [[Network-Anomaly-Detection]]. The lab version is deliberately small so every line is understandable.

## Expected Output

| Report element | Example | Meaning |
|---|---|---|
| Protocol counts | ARP 26, ICMP 40, TCP 12 | Mix of your lab's live traffic |
| Top talker | 192.168.56.20 → 48 packets | Your traffic generator was busiest |
| ARP alert | WARNING above threshold 20 | Simple anomaly flag fired |

The deliverable is a monitor report with an alert. The key learning point: monitoring is measurement plus comparison. A baseline tells you what is normal; an alert fires when observed traffic deviates. Excess ARP, for example, can indicate a scan or spoofing attempt, which links to [[ARP-Spoofing]] detection.

## Packet-Level Explanation

The monitor reads these fields from live packets:

| Layer | Field | Use in monitor |
|---|---|---|
| Ethernet | type | Determines whether ARP or IP follows |
| ARP | opcode | Counted as ARP activity |
| IP | src | Top-talker attribution |
| IP | protocol | Indicates TCP/UDP/ICMP |
| TCP / UDP | ports | Available for future service-level monitoring |
| ICMP | type/code | Ping activity |

Normal behaviour in your lab: a modest number of ARP requests when hosts resolve each other, ICMP echoes from ping, and TCP SYNs from curl. Abnormal behaviour: a sudden spike in ARP (possible scanning or spoofing), or a new top talker that should be idle. Defenders detect anomalies by comparing live counters to a baseline; attackers try to blend in by rate-limiting. Because the BPF filter restricts capture to 192.168.56.0/24, the monitor cannot see outside the lab — a deliberate design choice that also means it would miss threats on other segments.

## Security Analysis

A small monitoring script embodies the core detection loop: collect, aggregate, compare, alert. Its strengths are transparency and low cost — you can read every line and adapt thresholds. Its limitations are significant: a single threshold creates false positives (legitimate ARP bursts happen), it lacks state (it cannot tell a scan from a busy host), it observes only one interface and one subnet, and it logs no context for investigation. Real deployments use distributed sensors, flow data, and statistical baselines with tuning to reduce false positives; see [[Network-Behavior-Based-Detection]] and [[IDS-False-Positives]].

Privacy and scope are critical. Packet monitoring can expose personal data; the script avoids this by logging only counts and lab IPs, and by being restricted to a network you own. Never point a sniffer at production or public traffic without explicit authorisation. The same `sniff()` capability in the wrong hands is a sniffing attack; see [[Packet-Sniffing]] and its mitigations (encryption, segmentation, switch port security, and network access control).

## Verification

- [ ] `ip -br addr` confirmed the lab interface before capture.
- [ ] The BPF filter remained `net 192.168.56.0/24` throughout.
- [ ] The script ran as root in the venv with Scapy installed.
- [ ] The report listed ARP, ICMP, and TCP counts from your generated traffic.
- [ ] The top talker matched your traffic-generator VM.
- [ ] The ARP alert fired when the threshold was exceeded.
- [ ] No payload data or third-party addresses appeared in output.

## Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| `Permission denied` on sniff | Not root | Use `sudo venv/bin/python monitor.py` |
| Empty report / zero counts | Wrong interface or filter | Recheck `ip -br addr` and BPF filter |
| `ModuleNotFoundError: scapy` | venv not active | Activate venv and reinstall Scapy |
| Alert never fires | Not enough ARP traffic | Increase loop count on your own VM |
| Unexpected IPs in report | Interface bridged wrongly | Stop immediately; reconfigure host-only adapter |

## Cleanup

1. Stop the monitor with Ctrl+C if it is still running.
2. Deactivate the venv: `deactivate`. Keep `monitor.py`; no capture files are written by this script.
3. Power down the traffic-generator VM or leave it in its snapshotted state. No network configuration was changed, so no firewall rollback is needed.
4. Confirm no capture process remains: `pgrep -af monitor.py` should print nothing.

## Questions

1. Why do both the interface check and the BPF filter matter for keeping capture in scope?
2. What is the difference between a baseline and the threshold used in this script?
3. Why does the monitor log only counters and source IPs rather than payloads?
4. Name two false-positive scenarios for the ARP alert and how you would reduce them.
5. How would you extend this monitor to cover multiple lab segments safely?

## References

- [Scapy documentation: sniffing](https://scapy.readthedocs.io/en/latest/usage.html#sniffing) — Scapy project, current. Accessed 2026-11-23.
- [tcpdump(1) manual page — BPF capture filters](https://man7.org/linux/man-pages/man1/tcpdump.1.html) — Linux man-pages project, current. Accessed 2026-11-23.
- [Python logging documentation](https://docs.python.org/3/library/logging.html) — Python Software Foundation, current. Accessed 2026-11-23.
- [Python collections.Counter documentation](https://docs.python.org/3/library/collections.html#collections.Counter) — Python Software Foundation, current. Accessed 2026-11-23.
- [NIST SP 800-94: Guide to Intrusion Detection and Prevention Systems](https://doi.org/10.6028/NIST.SP.800-94) — NIST, 2007. Accessed 2026-11-23.
- [RFC 826: An Ethernet Address Resolution Protocol](https://www.rfc-editor.org/rfc/rfc826) — IETF, 1982. Accessed 2026-11-23.
