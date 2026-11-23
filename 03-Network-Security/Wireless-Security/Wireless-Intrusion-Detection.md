---
title: Wireless Intrusion Detection
aliases:
  - WIDS
  - Wireless IDS Deployment
  - Wi-Fi Intrusion Detection System
tags:
  - wireless-security
  - defense
  - detection
  - wids
  - ids
type: defense-technique
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# Wireless Intrusion Detection

> [!info]+ Key idea
>
> A wireless intrusion detection system (WIDS) passively monitors the radio environment for hostile patterns: forged management frames, evil twins, rogue APs, and protocol abuse. It complements wired IDS by watching the air, where an attacker can act without ever touching your cables.

> [!warning]+ Scope
>
> Deploy sensors and analyse traffic only in environments you own or are authorised to monitor. Detection is passive. Do not deauthenticate, jam, or inject frames toward third-party networks or devices.

## Why a WIDS is different from a wired IDS

A wired IDS sees traffic on a span port or network tap. A WIDS must contend with the radio medium: channels, signal strength, hidden nodes, and the fact that management frames are unencrypted unless [[Protected-Management-Frames]] is enabled. Many attacks that matter on Wi-Fi are invisible to a wired sensor because they happen over the air before any data reaches the network.

[[Management-Frame-Attacks]], [[Deauthentication-Attacks]], and [[Disassociation-Attacks]] describe how attackers abuse unauthenticated management frames. [[Rogue-Access-Points]] and [[Evil-Twin-Attacks]] describe impersonation. A WIDS is the control that detects these patterns. It fits into the broader detection pipeline described in [[Network-Signature-Based-Detection]] and [[IDS-Fundamentals]].

### What a WIDS can and cannot see

Can see:

- Beacon, probe, authentication, association, deauthentication, and disassociation frames (with a monitor-mode adapter; see [[Wireshark-for-Wireless]]).
- Signal strength, channel, BSSID, SSID, and encryption/cipher suites advertised by APs.
- Control frames such as RTS/CTS and ACK, and data-frame retry patterns.
- EAPOL exchanges and the four-way handshake, including failure patterns.

Cannot see:

- The contents of encrypted data frames on a WPA2/WPA3 network without keys.
- Events on channels a sensor was not scanning at the time (channel-hopping blind spots).
- APs on bands the sensor hardware does not support.
- Always the physical location of a transmitter; location requires multiple sensors and triangulation.

## WIDS deployment architecture

```mermaid
flowchart TB
    subgraph Sensors["Sensor layer (monitor mode, passive)"]
        S1["Sensor 1: 2.4 GHz channels 1/6/11"]
        S2["Sensor 2: 5 GHz channels"]
        S3["Sensor 3: 6 GHz / coverage gap"]
    end
    subgraph Collect["Collection layer"]
        CAP["Capture service (Kismet / WIDS sensors)"]
        DB["Event store / KismetDB / log pipeline"]
    end
    subgraph Analyse["Analysis layer"]
        RULES["Detection rules and baselines<br/>(deauth floods, evil twin, rogue AP, PMF downgrade)"]
        CORR["Correlation with wired DHCP, NAC, and AP telemetry"]
        ALERT["Alerting / SIEM integration"]
    end
    subgraph Respond["Response layer"]
        SOC["Analyst review"]
        PLAY["Playbook: verify, locate, contain via wired port"]
        TUNE["Tune rules and baseline"]
    end
    S1 --> CAP
    S2 --> CAP
    S3 --> CAP
    CAP --> DB
    DB --> RULES
    RULES --> CORR
    CORR --> ALERT
    ALERT --> SOC
    SOC --> PLAY
    SOC --> TUNE
    TUNE --> RULES
```

Reading the diagram:

- Sensors use monitor mode ([[Wireshark-for-Wireless]], [[Kismet]]) and should cover all bands you operate. Assigning sensors to fixed channels avoids the blind spots of a single hopping adapter.
- The collection layer normalises events into a store. KismetDB is one option; commercial WIDS products use their own databases.
- The analysis layer applies rules and baselines, then correlates with wired sources such as DHCP and NAC ([[Rogue-AP-Detection]]).
- The response layer is human-in-the-loop by default: verify, locate, and contain through a wired port. Automated RF countermeasures are avoided for legal and safety reasons.

## Detection signatures and what they mean

| Pattern | Typical detection | Likely cause | Response |
|---|---|---|---|
| Deauthentication flood | Many deauth frames in a short window | [[Deauthentication-Attacks]] or a misbehaving client | Verify source; enforce PMF ([[Protected-Management-Frames]]) |
| Disassociation flood | Many disassoc frames | [[Disassociation-Attacks]] | As above |
| Evil twin | Your SSID with unknown BSSID or wrong cipher | [[Evil-Twin-Attacks]] | Locate; enforce 802.1X with server validation |
| Rogue AP | AP connected to your wired network | [[Rogue-AP-Detection]] | Disable wired port |
| PMF downgrade | AP or client disabling PMF unexpectedly | Downgrade attempt or legacy client | Identify client; plan migration ([[WPA3-Deployment]]) |
| WPS activity | WPS probe or PIN exchange | [[WPS-Weaknesses]] | Confirm WPS disabled on your APs |
| EAP failure spike | Many Access-Reject events | Password attack or misconfiguration | Check RADIUS logs ([[RADIUS-Configuration]]) |
| Retry or control-frame flood | Abnormally high retry or RTS/CTS rate | RF interference or jamming attempt | Investigate spectrum and physical cause |

> [!note]+ Signature versus anomaly
>
> Some detections are precise signatures (a known deauthentication pattern). Others are anomalies: a sudden change from a baseline of normal frame rates. Both are valid. [[Anomaly-Based-Detection]] and [[Detection-Engineering]] cover the general methods. A WIDS usually combines them.

## Practical lab setup with Kismet

Kismet provides passive capture and an alert framework. See [[Kismet]] for installation and full command details.

```bash
# Prepare a dedicated lab monitor-mode adapter
sudo airmon-ng check kill
sudo airmon-ng start wlan1

# Start Kismet capturing from the lab adapter
sudo kismet -c wlan1mon
```

In the web interface at `http://localhost:2501`, review the alert panel and the device list. Kismet ships with alert rules for events such as deauthentication broadcasts; custom rules can be defined in its alert configuration file (check `kismet_alerts.conf` or the current documentation for the exact filename in your version). Because versions differ, use `kismet --help` and the official docs to confirm syntax before relying on a rule in production.

To generate a benign test event in your own lab for tuning, use a lab AP and a lab client only. The goal is to confirm that the sensor raises an alert and that the alert contains the BSSID, channel, and timestamp needed for investigation. Do not send deauthentication frames to any device you do not own.

Illustrative alert record:

```text
# Example output (illustrative), WIDS alert record
ALERT: DEAUTH_BROADCAST
Time: 2026-11-23T10:15:22Z
Channel: 6
Source BSSID: aa:bb:cc:dd:ee:01
SSID: Lab-Secure
Count: 42 frames in 2 seconds
```

Interpretation: a high frame count in a short window from a BSSID that matches your lab AP suggests a spoofed source (because PMF would normally prevent legitimate deauthentication). Correlate with a wired observation and the client's experience before declaring an incident.

## Deployment considerations

- Sensor placement: put sensors where they hear the clients, not just the APs. Client-side frames can reveal problems the AP cannot see. Multiple sensors per floor improve location accuracy and reduce channel blind spots.
- Channel plan: dedicate sensors to fixed channels where possible. A hopping sensor samples each channel only part of the time and can miss short bursts.
- Band coverage: 2.4 GHz, 5 GHz, and 6 GHz require appropriate radios. A single adapter cannot cover all bands simultaneously.
- Regulatory domain: set the correct country so the sensor listens on legal channels ([[Secure-Access-Point-Configuration]]).
- Encryption: WIDS analysis of management and control frames works regardless of data encryption; analysis of data-frame contents requires keys and should be limited to your own lab.
- Performance: high frame rates in dense environments require sufficient capture and storage capacity; size the sensor accordingly.
- Privacy: a WIDS can record device identifiers and locations. Define retention and access controls, especially in workplaces.

## Tuning and false positives

Common sources of false positives include a neighbour's AP on the same channel, a client roaming aggressively, a faulty device sending repeated disassociations, and legacy clients that do not support PMF. Reduce noise by:

- Maintaining an accurate authorised-AP baseline ([[Rogue-AP-Detection]]).
- Setting thresholds based on measured baselines rather than guesses ([[Wireless-Monitoring]]).
- Correlating with wired data before escalating.
- Documenting each tuning change so the rationale is auditable.

## Limitations

A WIDS is a detection control, not a prevention control. It cannot stop a deauthentication flood, though PMF can ([[Protected-Management-Frames]]). It cannot decrypt WPA3 traffic, and it cannot see what happens on channels or bands it does not monitor. It should be one layer in a strategy that also includes strong authentication ([[Strong-Wireless-Authentication]]), AP hardening ([[Secure-Access-Point-Configuration]]), segmentation ([[Wireless-Network-Segmentation]]), and regular auditing ([[Wireless-Security-Auditing]]).

## Summary

A WIDS passively monitors the air for hostile patterns using monitor-mode sensors, event collection, rules, and correlation with wired data. Deploy sensors across bands and channels, detect forged management frames, evil twins, rogues, and downgrades, and keep a human-in-the-loop response that contains threats through wired ports rather than RF attacks. Tune against a maintained baseline and accept that a WIDS detects rather than prevents; pair it with PMF, 802.1X, and segmentation.

## References

- [NIST SP 800-153: Guidelines for Securing Wireless Local Area Networks (WLANs)](https://doi.org/10.6028/NIST.SP.800-153) — NIST, 2012. Accessed 2026-11-23.
- [NIST SP 800-94: Guide to Intrusion Detection and Prevention Systems](https://doi.org/10.6028/NIST.SP.800-94) — NIST, 2007. Accessed 2026-11-23.
- [IEEE 802.11 standard information](https://standards.ieee.org/ieee/802.11/7009/) — IEEE, current. Accessed 2026-11-23.
- [Kismet documentation](https://www.kismetwireless.net/docs/) — Kismet project, current. Accessed 2026-11-23.
- [Wireshark Wireless capture setup](https://wiki.wireshark.org/CaptureSetup/WLAN) — Wireshark project, current. Accessed 2026-11-23.
