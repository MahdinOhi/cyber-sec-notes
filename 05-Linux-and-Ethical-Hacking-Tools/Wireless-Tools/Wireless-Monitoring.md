---
title: Wireless Monitoring
aliases:
  - WiFi Monitoring
  - Wireless IDS
tags:
  - wireless
  - monitoring
  - detection
  - defense
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Wireless Monitoring

> [!info]+ Key idea
>
> Wireless monitoring means watching the air with monitor-mode adapters and comparing what you see against a known baseline. Detection is mostly the art of spotting differences in BSSIDs, channels, frame rates, and security suites.

## 1. Fundamentals: why monitor the air

Wired networks can be monitored at a switch, where a sensor sees traffic passing through a known point. Wireless networks have no single choke point: the medium is shared, and anyone within range can transmit or listen. Monitoring therefore requires dedicated sensors tuned to the channels and bands in use, and it must cover the same spectrum as the legitimate network. A sensor that listens only on 2.4 GHz will miss activity in 5 GHz or 6 GHz, as described in [[Frequency-Bands-Linux]], which is why coverage is a hardware decision made before deployment rather than an afterthought.

The goal of monitoring is to detect the threat families described in [[Wireless-Threats]]: passive capture, impersonation, denial of service, and weak configuration, each of which leaves a different kind of trace in the air. Passive capture cannot be detected directly because it transmits nothing, but the active steps that often accompany it, such as deauthentication, can be observed. Impersonation appears as unexpected BSSIDs or copied names. Denial of service appears as abnormal frame rates. Weak configuration appears in beacon information elements.

Monitoring is also a maintenance tool. It reveals interference, misconfigured access points, and rogue devices, many of which are accidental rather than hostile, so the same monitoring data serves both security and operations teams. A baseline of normal behaviour makes all of these easier to spot, because an unexpected change is far more meaningful than an absolute value read without context. The defensive response to what monitoring finds is in [[Wireless-Defense-Linux]].

> [!warning]+ Authorized monitoring only
>
> Monitor only the airspace of networks you own or are explicitly authorized to observe. Do not collect traffic from third-party networks or attempt to interfere with them. Keep lab signals contained with low transmit power.

## 2. History and approaches

Early wireless security relied on manually walking a site with a laptop and a scanning tool, recording the networks seen at each location. This is still a valid method for a small lab, where one adapter and a written list of expected values are enough to find most problems. As WiFi grew in enterprises, dedicated wireless intrusion detection systems emerged, using multiple sensors and a central analysis engine. These systems compare observed frames with policy and alert on deviations. The underlying principle has not changed: know what is expected, observe what is present, and investigate the difference.

Two complementary approaches exist, and a good programme uses both rather than relying on one. Signature-based detection looks for known patterns, such as a deauthentication frame from an unexpected source. Anomaly-based detection first learns a baseline and then flags deviations, such as a new BSSID or a changed security suite. Both are useful. Signatures are precise for known attacks and produce fewer false positives, while anomaly detection can reveal new ones but needs a careful baseline. A lab should practise both, starting with a documented baseline.

Monitoring overlaps with the Aircrack-ng workflow in one respect: both use monitor-mode adapters and capture frames. The difference is intent and timescale: monitoring builds a long-term view and alerts on change, while an audit capture targets a specific exchange for close analysis. A monitoring sensor builds a long-term view and alerts, while an audit capture targets a specific exchange, as described in [[Packet-Capture-Wireless]]. The same hardware can serve both roles at different times.

## 3. Technical internals: what a sensor observes

A monitor-mode adapter delivers all frames it receives on its tuned channel to userspace, including management and control frames, as described in [[Wireless-Frames]]. Radiotap headers add metadata such as signal strength, channel, and data rate, described in [[Packet-Capture-Wireless]], which the monitor reads alongside the 802.11 fields. These fields are the raw material for monitoring.

The useful signals that a monitoring system extracts from frames are listed below.

| Signal | Source | What it can reveal |
|---|---|---|
| BSSID and SSID pairs | Beacon frames | Rogue or impersonating access points |
| Channel and width | Beacon element and radiotap | Misconfiguration or unexpected transmitters |
| Signal strength | Radiotap headers | Location and changes in physical placement |
| Deauthentication rate | Management frames | Denial-of-service attacks |
| RSN suites and capabilities | Beacon information elements | Weak configuration or downgrade conditions |
| EAPOL frame sequences | Data frames | Authentication events and reconnects |

Each signal is more useful over time. A single beacon showing a new BSSID is ambiguous, because it may be a neighbour; a new BSSID that appears suddenly with a strong signal and a copied name is far more significant. A baseline captures the normal values so that changes stand out, and it should include both the identifiers you expect and the typical frame rates you observe. See [[BSSID]] and [[SSID]] for the identifiers.

### 3.1 Channel coverage

Because a monitor-mode interface listens to one channel at a time, a sensor either stays on a channel or hops across channels. Staying on one channel gives complete visibility of that channel but misses events elsewhere. Hopping covers more channels but samples each only briefly, so short events can be missed. A deployment uses several sensors, each on a different channel, to avoid this trade-off. A lab with one adapter should focus on the channel of the access point being studied, as described in [[Wireless-Channel-Selection]].

### 3.2 Building a baseline

A baseline is a record of expected values: the BSSIDs of your access points, their channels and widths, their SSIDs, their RSN suites, and the typical rates of management frames. Capture a baseline on your own network when everything is normal, then summarise it. Keep it as a document, not just a capture file, so that it can be read quickly during an investigation. Rebuild it after any authorised configuration change. The process is part of [[Access-Points-Linux]].

## 4. Practical: a simple monitoring workflow on Linux

The following commands build a baseline and compare a later capture with it. They assume a monitor-mode interface and an owned lab network.

```bash
# Capture a short baseline on the lab channel
sudo timeout 30 airodump-ng wlan0mon -c 6 -w baseline
```

Record the BSSIDs, channels, and SSIDs from the display. Then extract structured data from the capture:

```bash
# List beacon attributes from the baseline
tshark -r baseline-01.cap -Y 'wlan.fc.type_subtype == 8' \
  -T fields -e wlan.bssid -e wlan.ssid -e wlan.ds.current_channel -e wlan.rsn.akms.type | sort -u
```

This produces the table of expected values. Store it with a date so that later comparisons are meaningful.

```bash
# Count deauthentication frames by source in a later capture
tshark -r later.cap -Y 'wlan.fc.type_subtype == 12' \
  -T fields -e wlan.sa | sort | uniq -c | sort -rn
```

Subtype 12 is deauthentication. A source address that does not match your access point, or a count far above baseline, is a lead to investigate. Compare with the expected list rather than reacting to any nonzero count, because access points send these frames legitimately. See [[Deauthentication-Linux]] for the detailed attack analysis.

```bash
# Compare current BSSIDs with the expected set
tshark -r later.cap -Y 'wlan.fc.type_subtype == 8' \
  -T fields -e wlan.bssid | sort -u
```

Diff this list against the baseline. New BSSIDs are candidates for investigation, which may be neighbours or new authorised equipment. Confirm ownership before classifying anything.

> [!tip]+ Automate the diff
>
> A small script that extracts BSSIDs and compares them with a stored list is the simplest useful monitoring automation. Validate the fields and treat all parsed values as untrusted input.

## 5. Security analysis: what monitoring can and cannot detect

Monitoring is strong at detecting impersonation and denial of service, because both transmit frames that can be observed. It is weak against passive capture, which transmits nothing. It is also limited by coverage: activity on an unmonitored channel or band is invisible, and short events can be missed by channel hopping. These limits must be stated honestly in a report. A claim of "no attack detected" is only valid for the channels, bands, and time period actually observed.

False positives are common. Neighbouring networks, guest access points, and legitimate rekeying all produce events that can look suspicious. A baseline and correlation across multiple signals reduce this. For example, a new BSSID with a copied name and weak RSN is more significant than a new BSSID alone. A deauthentication spike followed by a new handshake is more significant than a single frame. The correlation method is described in [[Capture-Analysis]].

Monitoring data is itself sensitive. It contains addresses and locations, which are personal data in many jurisdictions. Store captures with restricted permissions, define a retention period, and avoid collecting more than needed. In a lab, use dummy identities and keep captures local. These are operational discipline, not optional extras.

## 6. Advanced: sensors, correlation, and alerting

An enterprise deployment uses multiple sensors on different channels and bands, feeding a central system. The system correlates wireless observations with wired events such as DHCP leases and switch port activity, as described in [[Rogue-Access-Points-Linux]]. This turns a wireless anomaly into an actionable incident with both radio and wired evidence. Location estimation from multiple sensors helps responders find a physical device.

Alerting works best with thresholds derived from a baseline rather than arbitrary constants. A deauthentication rate of one frame per minute may be normal on one network and suspicious on another. Measure the normal range, set thresholds above it, and review alerts periodically. An alert should include the observed values, the baseline, and the suggested investigation steps, so that a responder does not have to start from scratch.

Automation can summarise captures into a daily report of new BSSIDs, suite changes, and unusual frame rates. Use tshark for extraction and a small script for comparison. Keep values in the form the tool provides, validate them, and avoid converting addresses unnecessarily. Label any reimplementation as educational and use it only in the lab. The monitoring workflow in `03-Network-Security/Wireless-Security/` covers the broader detection engineering practice.

## 7. Worked lab scenario

Build a baseline capture on your lab access point and write down its BSSID, channel, SSID, RSN suite, and normal management frame counts. Introduce one change you control: bring up a second access point with a different BSSID, or send a few deauthentication frames to a test client. Capture again and compare the structured output with the baseline. Identify which signals revealed the change and which did not. Then restore the original state and confirm that a third capture matches the baseline again. Record commands and observed values without inventing output. All equipment must be your own, and signals must stay inside the lab.

## 8. Detecting each threat family

For passive capture there is no direct signal, because the observer transmits nothing. The realistic approach is to reduce opportunity through physical containment and strong keys, and to watch for the active steps that sometimes follow, such as a deauthentication that forces a handshake. A report should state plainly that passive capture could not be ruled out, rather than claiming the air was clean. This honesty is a hallmark of good security work.

For impersonation, compare SSID, BSSID, signal strength, and RSN element against the baseline. A copied name with a new BSSID is the classic indicator, and a different security suite strengthens the finding. An evil twin is described in [[Evil-Twin-Linux]] and the broader rogue problem in [[Rogue-Access-Points-Linux]]. A sensor network that covers all bands is needed, because an attacker may choose a band your sensors do not watch.

For denial of service, watch the rate of deauthentication and disassociation frames and their source addresses. A flood from an unexpected source is clear, while a legitimate access point sending occasional frames is normal. Management frame protection changes the outcome but not the visibility: the forged frames are still observable even when clients ignore them, as described in [[Deauthentication-Linux]].

For weak configuration, read the RSN element of your own beacons. A network advertising TKIP, WPA, or a PSK suite where enterprise authentication was intended is a configuration finding. Hidden SSIDs, WPS, and mixed modes are also configuration issues, though not all are visible from the air. Physical inspection of the access point configuration completes the check. The hardening checklist is in [[Wireless-Defense-Linux]].

## 9. Reporting monitoring results

A monitoring report should separate what was observed from what was concluded. Observed facts include the channels and bands covered, the time window, the BSSIDs seen, and the frame counts. Conclusions are interpretations, such as "the evidence is consistent with a forced reconnect" or "no unauthorised transmitter was detected on the monitored channels." Keeping the two separate prevents overstatement and lets a reader judge the evidence.

Every conclusion should state its limits. If only one channel was observed, say so. If channel hopping was used, acknowledge that short events may have been missed. If a baseline was recorded days earlier, note that the network may have changed legitimately. These qualifications do not weaken the report; they make it trustworthy. A report that claims more than the evidence supports is a professional liability.

Evidence should be preserved as capture files with a documented hash and a clear chain of custody if the result may be used beyond the lab. For a learning lab, at least record the commands used, the tool versions, and the exact files produced. This makes the result reproducible, which is the standard expected throughout this vault. See the reporting templates in `05-Linux-and-Ethical-Hacking-Tools/Tool-Usage-Templates/` for structure.

## 10. Common mistakes

A common mistake is claiming coverage you do not have. State which channels, bands, and time windows were actually observed.

Another mistake is treating any new BSSID as an attack. Neighbours and new authorised devices are common, so confirm ownership first.

A third mistake is keeping captures indefinitely without a retention policy. Monitoring data contains personal information and should be handled carefully, with restricted permissions and a defined deletion schedule.

A fourth mistake is reacting to a single anomaly. Correlate the signal with other evidence before escalating, because ordinary network events often look like attacks in isolation.

## References

- IEEE Standard for Information Technology, "Part 11: Wireless LAN Medium Access Control (MAC) and Physical Layer (PHY) Specifications," IEEE 802.11-2020. https://standards.ieee.org/ieee/802.11/6246/. Accessed 2026-11-25.
- Aircrack-ng Documentation, "Airodump-ng" — Aircrack-ng project, 1.7.x. https://www.aircrack-ng.org/doku.php?id=airodump-ng. Accessed 2026-11-25.
- Wireshark Documentation, "Radiotap" and "IEEE 802.11" dissector references — Wireshark Foundation, 4.x. https://www.wireshark.org/docs/dfref/w/wlan.html. Accessed 2026-11-25.
- `tshark(1)` man page — Wireshark Foundation, 4.x. https://www.wireshark.org/docs/man-pages/tshark.html. Accessed 2026-11-25.
- `tcpdump(1)` man page — Tcpdump team, current. https://man7.org/linux/man-pages/man1/tcpdump.1.html. Accessed 2026-11-25.
- Wi-Fi Alliance, "Wi-Fi Security" — Wi-Fi Alliance, current. https://www.wi-fi.org/security. Accessed 2026-11-25.
