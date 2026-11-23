---
title: Kismet
aliases:
  - Kismet Wireless Detector
  - Kismet WIDS
  - Kismet Server and Client
tags:
  - wireless-security
  - tool
  - kismet
  - detection
  - monitoring
type: tool
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# Kismet

> [!info]+ Key idea
>
> Kismet is a passive wireless network detector, sniffer, and intrusion-detection system. It captures 802.11 frames through compatible adapters, records what it sees in a searchable database, and raises alerts for suspicious events such as deauthentication floods.

> [!warning]+ Authorized use only
>
> Use Kismet to observe your own RF environment, your own APs, and authorised lab space. Do not use it to profile neighbouring networks, collect personal data from unrelated devices, or support any hostile action. Kismet is passive; do not add injection or jamming tools to the workflow.

## Purpose and authorized use

Kismet answers three defensive questions: what wireless devices are present, what are they doing, and does anything match a suspicious pattern? It is therefore useful for [[Rogue-AP-Detection]], [[Wireless-Intrusion-Detection]], [[Wireless-Monitoring]], and as an evidence source for [[Wireless-Security-Auditing]].

Typical lab uses:

- Inventory all APs and clients visible from your lab, and compare against the authorised list.
- Record SSID, BSSID, channel, encryption, and signal strength over time.
- Observe alerts for deauthentication or disassociation floods against your own AP.
- Export data to a report or to a SIEM-like pipeline.

## Architecture

Modern Kismet (post-2020 releases) runs as a single server process with a web-based user interface, replacing the older separate `kismet_server` and ncurses client model.

```mermaid
flowchart TB
    subgraph Capture["Capture sources"]
        D1["Local Wi-Fi adapter in monitor mode"]
        D2["Additional adapters / other datasources"]
        CAP["kismet_cap_* helper processes"]
    end
    subgraph Server["Kismet server"]
        ENG["Capture engine and device tracker"]
        ALERT["Alert rules engine"]
        DB["KismetDB event database"]
        WEB["Web UI server on port 2501"]
    end
    subgraph Clients["Clients"]
        BROWSER["Browser-based Kismet UI"]
        API["REST API / scripts"]
        REMOTE["Remote Kismet instance as datasource"]
    end
    D1 --> CAP
    D2 --> CAP
    CAP --> ENG
    ENG --> DB
    ENG --> ALERT
    ALERT --> DB
    DB --> WEB
    WEB --> BROWSER
    WEB --> API
    REMOTE -.->|"optional remote capture"| ENG
```

Key components:

- Datasources are the interfaces Kismet reads. A local Wi-Fi adapter in monitor mode is the common case; Kismet uses helper programs (often named `kismet_cap_*`) to capture from specific hardware, and may require extra privileges to configure monitor mode.
- The capture engine tracks devices and networks, assigning unique identifiers and recording observed SSIDs, channels, and signal levels.
- The alert engine applies rules to events and logs alerts into the database. Kismet ships with rules for wireless-specific events such as deauthentication broadcasts; you can define custom rules in its alert configuration (check the current documentation for the exact file name in your version).
- KismetDB is a SQLite database that stores devices, packets, and alerts. Tools in the `kismetdb` family export it.
- The web UI is served locally, commonly on `http://localhost:2501`. A browser is the client; there is no separate desktop client in current releases. Older documentation referring to `kismet_server` and a terminal client describes legacy versions.

## Installation and dependencies

Assumed platform: Ubuntu 24.04. Kismet is packaged in Debian/Ubuntu and Kali; building from source is also supported.

```bash
sudo apt update
sudo apt install kismet
```

Dependencies include `libpcap` for capture, `libnl` for Linux wireless configuration, and support libraries for the web UI and database. The package manager resolves these. A monitor-mode-capable adapter is still required for 802.11 capture; check with:

```bash
iw phy
iw dev
```

Look for `monitor` in the supported interface modes. Some chipsets require specific firmware, and 5 GHz or 6 GHz coverage requires hardware that supports those bands.

> [!note]+ Version matters
>
> Kismet's command-line syntax and configuration file names have changed significantly between releases. The commands below reflect the modern single-binary, web-UI design. Always run `kismet --help` and consult the official documentation for your installed version before relying on an option in production.

## Starting Kismet and using the web UI

Prepare a dedicated lab adapter. Kismet can often configure monitor mode through its capture helper, but using `airmon-ng` first makes the adapter state explicit:

```bash
# Stop interfering services and create a monitor interface
sudo airmon-ng check kill
sudo airmon-ng start wlan1

# Confirm monitor mode
iw dev wlan1mon info
```

> [!warning]+ Access-affecting command
>
> `airmon-ng check kill` stops NetworkManager and similar services, disconnecting other interfaces. Use a dedicated lab adapter and roll back with `sudo airmon-ng stop wlan1mon` and `sudo systemctl start NetworkManager` when finished.

Start Kismet with the capture source:

```bash
# Start Kismet using the lab monitor interface
sudo kismet -c wlan1mon
```

`-c` selects a capture source (short for capture source in current versions). Kismet starts capturing and serves the web UI at `http://localhost:2501`. On first run, follow the prompts or the documentation to set an administrator password before exposing the interface; do not expose the UI to untrusted networks.

In the web UI:

- The Devices list shows observed APs and clients, with SSID, BSSID, channel, signal, and first/last seen times.
- Selecting a device shows details and a graph of signal over time.
- The Alerts panel lists triggered alerts with timestamps and source addresses.
- The datasource panel shows which interfaces are capturing and their current channels.

Stop Kismet cleanly with Ctrl+C in the terminal so the database is flushed and closed properly.

## Important options and variations

| Option or feature | Purpose |
|---|---|
| `-c <source>` | Add a capture source, for example a monitor-mode interface |
| Web UI on port 2501 | Browser-based monitoring and configuration |
| KismetDB logs | Persistent store of devices, packets, and alerts |
| Alert rules | Detect wireless events such as deauthentication floods |
| Remote capture | Connect to another Kismet instance as a datasource |
| Plugins | Extend decoding and datasource support |

Because exact flags and configuration paths vary by release, treat `kismet --help` and the installed documentation as authoritative. This avoids inventing syntax that may not exist in your version.

## Interpreting output

A device row for an AP might show fields like these (illustrative):

```text
# Example device summary (illustrative), Kismet web UI
Device: aa:bb:cc:dd:ee:01
SSID: Lab-Secure
Type: Access Point
Channel: 6 (2.437 GHz)
Encryption: WPA3 (SAE, CCMP)
Signal: -50 dBm (last seen)
Packets: 1420
```

Interpretation: the AP is on channel 6, advertises WPA3-SAE with CCMP, and is seen at a strong signal. Compare this with your authorised baseline ([[Rogue-AP-Detection]]). An AP with your SSID but an unknown BSSID is a candidate evil twin; an AP with a known BSSID but a different cipher may indicate a configuration change or a spoofed beacon.

An alert record might look like:

```text
# Example alert (illustrative), Kismet alert engine
ALERT: Deauthentication broadcast detected
Source: aa:bb:cc:dd:ee:01
Channel: 6
Time: 2026-11-23T10:20:11Z
```

On your own lab, correlate this with AP logs and a client-side capture in [[Wireshark-for-Wireless]]. If PMF is required ([[Protected-Management-Frames]]), a legitimate deauthentication from your AP should not be accepted by clients, so a high count is suspicious.

## Exporting and using KismetDB

Kismet stores logs in its configured log directory, commonly under the user's home directory. List them with:

```bash
# Find recent Kismet log files
find $HOME -maxdepth 3 -iname "*.kismet" -o -iname "*.kismetdb" 2>/dev/null | head
```

The `kismetdb` utility exports devices, packets, or alerts to CSV or JSON for reports. Confirm exact subcommands with `kismetdb --help` on your version. Exported data is useful for [[Wireless-Security-Auditing]] evidence and for feeding a monitoring pipeline ([[Wireless-Monitoring]]).

## Common errors and troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| "No datasources" | Interface name wrong or not in monitor mode | Check `iw dev`, start with correct `-c` value |
| Permission errors opening interface | Missing capabilities | Run with sudo or configure capture capabilities |
| Web UI not reachable | Service not started or port blocked | Check process, try `http://localhost:2501` locally |
| No 5 GHz or 6 GHz devices | Adapter supports only 2.4 GHz | Use a dual/tri-band monitor adapter |
| Few devices in dense area | Sensor hopping channels | Add a second sensor on a fixed channel |
| Alerts missing | Alert rules disabled or version differs | Check alert configuration for your version |

## Defensive use and legal limits

Kismet is defensive when used to inventory your own wireless environment, baseline authorised APs, detect forged management frames, and produce evidence for audits. Keep capture data access-controlled, because it contains device identifiers and locations. Do not follow devices to other networks, do not attempt to identify individuals from captured traffic, and do not combine Kismet with tools that inject frames or disrupt communications. In many jurisdictions, monitoring communications without authorisation is restricted; limit collection to your own environment and documented lab scope.

## Summary

Kismet is a passive 802.11 detector with a capture engine, device tracker, alert rules, KismetDB storage, and a browser UI on port 2501. Install it on Ubuntu 24.04, provide a monitor-mode adapter, and start it with `kismet -c <interface>`. Use the device and alert views for [[Rogue-AP-Detection]] and [[Wireless-Intrusion-Detection]], export KismetDB data for audit evidence, and confirm version-specific syntax with `kismet --help`. Keep all observation within your own authorised environment.

## References

- [Kismet documentation](https://www.kismetwireless.net/docs/) — Kismet project, current. Accessed 2026-11-23.
- [Kismet GitHub repository](https://github.com/kismetwireless/kismet) — Kismet project, current. Accessed 2026-11-23.
- [Aircrack-ng airmon-ng documentation](https://www.aircrack-ng.org/doku.php?id=airmon-ng) — Aircrack-ng project, current. Accessed 2026-11-23.
- [IEEE 802.11 standard information](https://standards.ieee.org/ieee/802.11/7009/) — IEEE, current. Accessed 2026-11-23.
- [NIST SP 800-153: Guidelines for Securing Wireless Local Area Networks (WLANs)](https://doi.org/10.6028/NIST.SP.800-153) — NIST, 2012. Accessed 2026-11-23.
