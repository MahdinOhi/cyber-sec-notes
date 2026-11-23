---
title: Wireless Monitoring
aliases:
  - WLAN Monitoring
  - Wireless Telemetry and Baselines
  - Wi-Fi Health Monitoring
tags:
  - wireless-security
  - defense
  - monitoring
  - telemetry
  - baselines
type: defense-technique
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# Wireless Monitoring

> [!info]+ Key idea
>
> Wireless monitoring is the continuous collection of radio and client health data: channel utilisation, signal strength, client counts, roaming success, and authentication failures. Its purpose is to detect change and degradation early, and to provide the baseline that makes WIDS alerts and audits meaningful.

> [!warning]+ Scope
>
> Monitor only your own APs, clients, and RF environment. Passive observation of public airwaves is normal for a WIDS, but associating, injecting, or collecting identifiable data from networks and devices you do not own is out of scope.

## Monitoring versus WIDS versus auditing

These three activities are related but distinct:

- Wireless monitoring (this note) is continuous and health-oriented: is the network working, how is performance changing, what is normal?
- [[Wireless-Intrusion-Detection]] is continuous and security-oriented: is someone attacking the network?
- [[Wireless-Security-Auditing]] is periodic and evidence-oriented: does the network meet policy at a point in time?

A good monitoring practice makes both of the others more effective. A WIDS needs a baseline to recognise anomalies, and an audit needs historical data to see whether a finding is new or long-standing. The general principles come from [[Network-Monitoring-Fundamentals]] and [[Traffic-Baselines]].

## What to monitor

### Radio metrics

- Channel and channel width for each AP, and whether the planned channel plan matches reality.
- Channel utilisation and airtime: the percentage of time the medium is busy. High utilisation causes latency and retries.
- Noise floor and signal-to-noise ratio (SNR): the difference between the wanted signal and background noise.
- Transmit power and retry rates. A high retry rate suggests interference, weak coverage, or a misconfigured rate.
- Band distribution: how many clients are on 2.4 GHz, 5 GHz, and 6 GHz. Too many on 2.4 GHz indicates a problem.

### Client and session metrics

- Number of associated clients per AP and per SSID, over time.
- Authentication success and failure rates. A spike in failures may indicate an attack or a bad certificate ([[802.1X-Deployment]], [[RADIUS-Configuration]]).
- Association and roaming times. Increases point to coverage gaps or missing fast-roaming configuration ([[Secure-Roaming]]).
- DHCP lease utilisation and address-exhaustion warnings.
- Data volume per client and per VLAN, for capacity and anomaly detection.

### Security-relevant events

- Deauthentication and disassociation counts, which feed [[Wireless-Intrusion-Detection]].
- Unknown BSSIDs or SSIDs, which feed [[Rogue-AP-Detection]].
- Changes to AP configuration, firmware, or security mode, which feed [[Wireless-Security-Auditing]].
- PMF and WPA3 adoption rates, which show migration progress ([[WPA3-Deployment]]).

## Data sources

| Source | Provides | Notes |
|---|---|---|
| AP / controller telemetry | Client counts, channel, power, retries, roam events | Usually available via SNMP, syslog, or API |
| RADIUS server | Authentication success/failure, accounting, VLAN assignment | Sensitive; contains identities ([[RADIUS-Configuration]]) |
| DHCP server | Lease assignments and utilisation | Useful for client inventory |
| Monitor-mode sensors (Kismet) | RF environment, neighbour APs, management frames | Passive; covers the air, not just your APs ([[Kismet]]) |
| Packet captures | Ground truth for troubleshooting | Use [[Wireshark-for-Wireless]] on your own AP |
| Switch / NAC logs | Wired identity and port mapping | Correlates wireless clients to physical ports |

## Building a baseline

A baseline is a documented description of normal. For wireless, record at least:

- The authorised AP inventory: BSSID, SSID, channel, band, location, and expected transmit power.
- Normal client counts per AP and SSID by time of day.
- Normal channel utilisation and retry rates.
- Normal authentication success rate and the expected number of failures.
- Normal roam frequency and roam time.

Collect data for a representative period (for example one to two weeks, including busy and quiet periods) before setting thresholds. A threshold derived from measurement is far more useful than a guessed number. This is the same approach used in [[Traffic-Baselines]] and [[Network-Anomaly-Detection]].

## Practical lab commands

### Inspecting the radio from a Linux client

```bash
# List wireless interfaces and their state
iw dev

# Show the connected AP, channel, signal, and bitrate
iw dev wlan0 link

# Show the hardware capabilities and supported bands
iw phy

# Show the current regulatory domain
iw reg get

# Show the AP's station table (run on the AP host)
iw dev wlan0 station dump
```

`iw dev wlan0 link` output includes the connected BSSID, frequency, signal (in dBm), and transmit bitrate. A signal around -50 dBm is strong; -80 dBm is weak and likely to cause retries and slow roaming. Track this value over time to detect coverage changes.

Illustrative output:

```text
# Example output (illustrative), iw 6.x
Connected to aa:bb:cc:dd:ee:01 (on wlan0)
        SSID: Lab-Secure
        freq: 2437
        signal: -52 dBm
        tx bitrate: 65.0 MBit/s
```

### Using nmcli for connection status

`nmcli` is the command-line client for NetworkManager and is useful for scripted monitoring on desktop clients:

```bash
# Show available Wi-Fi networks
nmcli dev wifi list

# Show active connection details
nmcli con show --active

# Show general device status
nmcli dev status
```

`nmcli dev wifi list` shows SSID, channel, signal, and security for visible networks; on your own lab this is a quick RF survey. It is also a convenient way to check which security mode your AP is advertising after a configuration change ([[Secure-Access-Point-Configuration]]).

### Capturing RF environment data with Kismet

```bash
# Start a passive Kismet capture on the lab monitor adapter
sudo kismet -c wlan1mon
```

Kismet records observed devices, APs, and alerts into KismetDB. Export summary data for a report using the `kismetdb` utility (check `kismetdb --help` on your version for exact subcommands). This supports [[Wireless-Security-Auditing]] and [[Rogue-AP-Detection]] by providing a historical view of the RF environment.

### Logging AP events

On a Linux AP using hostapd, events appear in the system log. Filter them with `journalctl`:

```bash
# Show recent hostapd events
journalctl -u hostapd --since "1 hour ago"

# Show authentication and association events specifically
journalctl -u hostapd | grep -E "associated|KEY_COMPLETED|authentication failed"
```

Forward these logs to a central collector so a client-side or AP-side failure can be correlated with RADIUS and DHCP events. See [[Network-Log-Analysis]] for the general approach.

## Dashboards and alerting

A useful wireless dashboard shows:

- Current clients per SSID and per AP, with a trend line.
- Channel utilisation and retry rates by channel.
- Authentication success rate over time.
- Count of WIDS alerts by type (from [[Wireless-Intrusion-Detection]]).
- Unknown-BSSID count against the authorised baseline (from [[Rogue-AP-Detection]]).

Alert on deviations from the baseline rather than absolute values where possible: a doubling of authentication failures is more meaningful than a fixed number. Combine with wired monitoring so a wireless alert can be confirmed by a DHCP or NAC event. [[Alert-Correlation]] and [[Network-Security-Monitoring]] describe the general method.

## Failure scenarios and pitfalls

- Sensor blind spots: a single monitor-mode adapter cannot watch every channel and band. Use multiple sensors or accept limited coverage ([[Wireless-Intrusion-Detection]]).
- Data overload: management-frame captures in dense areas produce large volumes. Filter and aggregate at the sensor where possible.
- Privacy: client MAC addresses, probe requests, and location data are personal data in many jurisdictions. Apply retention limits and access control.
- Misleading metrics: a high retry count can be interference, a weak client, or a misconfigured rate. Correlate before concluding.
- Stale baseline: if the AP inventory changes and the baseline is not updated, every new AP is an alert. Tie baseline updates to the change-management process ([[Wireless-Security-Auditing]]).

## Level 5: enterprise operation

Enterprise WLANs generate telemetry through controllers, access points, and management platforms. Current practice includes:

- Streaming AP and client metrics into a observability platform for correlation with wired and application metrics.
- Using APIs to pull configuration state continuously and comparing it against a golden configuration to detect drift.
- Feeding WIDS and rogue-AP events into a SIEM with playbooks for verification and containment.
- Tracking WPA3 and PMF adoption as a migration metric ([[WPA3-Deployment]]).
- Applying machine-learning-based anomaly detection to client behaviour, while keeping human review for high-impact actions ([[Network-Behavior-Based-Detection]]).

The value of monitoring is not the dashboard itself but the ability to answer, after an incident, what the RF environment and client behaviour looked like before, during, and after the event.

## Summary

Wireless monitoring continuously collects radio and client health data, establishes a measured baseline, and alerts on deviations. Combine AP and controller telemetry, RADIUS and DHCP logs, and passive Kismet observations. Use `iw`, `nmcli`, and `journalctl` for hands-on lab verification, and feed the baseline into [[Wireless-Intrusion-Detection]] and [[Wireless-Security-Auditing]]. Protect the data you collect and keep the authorised-AP baseline current.

## References

- [NIST SP 800-153: Guidelines for Securing Wireless Local Area Networks (WLANs)](https://doi.org/10.6028/NIST.SP.800-153) — NIST, 2012. Accessed 2026-11-23.
- [NIST SP 800-94: Guide to Intrusion Detection and Prevention Systems](https://doi.org/10.6028/NIST.SP.800-94) — NIST, 2007. Accessed 2026-11-23.
- [Kismet documentation](https://www.kismetwireless.net/docs/) — Kismet project, current. Accessed 2026-11-23.
- [iw utility documentation](https://www.kernel.org/pub/software/network/iw/) — Linux Kernel Organization, current. Accessed 2026-11-23.
- [NetworkManager nmcli documentation](https://networkmanager.dev/docs/api/latest/nmcli.html) — NetworkManager project, current. Accessed 2026-11-23.
