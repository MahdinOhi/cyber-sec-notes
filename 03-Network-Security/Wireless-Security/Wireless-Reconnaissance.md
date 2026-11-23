---
title: Wireless Reconnaissance
aliases:
  - Wireless Recon
  - Wi-Fi Site Survey (Adversarial)
  - Wireless Discovery
tags:
  - network-security
  - wireless-security
  - reconnaissance
  - attack-technique
type: attack-technique
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# Wireless Reconnaissance

> [!info]+ Key idea
>
> Wireless reconnaissance is the collection of information about IEEE 802.11 networks and their clients by listening to radio frames, with or without actively sending frames. Because 802.11 management frames are unencrypted and broadcast, an observer within radio range can map networks, channels, security modes, and client devices without ever joining them.

> [!warning]+ Authorized use only — own AP or prepared captures
>
> Every exercise in this note uses your own access point, your own client devices, or a prepared packet capture in an isolated wireless lab. Never survey, probe, or fingerprint nearby, public, or third-party wireless networks. Never send frames to networks you do not own, and never deauthenticate any client you do not own. Passive listening to your own equipment is the only sanctioned practical work here.

## 1. What wireless reconnaissance is

Wireless reconnaissance (recon) is the systematic gathering of intelligence about a wireless local area network (WLAN, a network that uses radio waves instead of cables) before any further action. An attacker wants answers to simple questions: Which networks are nearby? What are their names? Which radio channel (a specific frequency range used for one conversation) do they use? What security protocol do they run? Which client devices (stations, abbreviated STA) are connected, and what are their hardware addresses?

The answers come mostly from the 802.11 management frames (frames that set up and tear down a wireless link rather than carry user data). Unlike Ethernet, where a switch forwards traffic only to the intended port, a wireless transmission is a broadcast in the physical sense: every radio within range can hear it. Most management frames are not encrypted, even on a network protected by [[WPA2]] or [[WPA3]]. That single design fact makes passive discovery possible.

Two broad forms exist:

- Passive reconnaissance: the observer only listens. They do not transmit, so they are essentially undetectable to the target. [[Kismet]] is the classic passive tool.
- Active reconnaissance: the observer sends frames, for example probe requests, to provoke responses. This is faster and reveals more (including hidden networks) but it creates observable traffic.

This note is the defensive foundation for the other wireless attack notes. Understanding what a normal beacon or probe exchange looks like is what lets you recognise the abnormal patterns in [[Rogue-Access-Points]], [[Evil-Twin-Attacks]], [[Deauthentication-Attacks]], and [[Wireless-Eavesdropping]].

## 2. Prerequisites and related notes

You should first read [[Introduction-to-Wireless-Security]], [[IEEE-802.11-Architecture]], [[SSID-and-BSSID]], [[Wireless-Channels]], and [[Wireless-Management-Frames]]. The frame structures described below are specified by the IEEE 802.11 standard; the canonical online overview of the standard is maintained by IEEE (see References). Concepts from [[WPA2]] and [[WPA3]] are used when we discuss security-mode fingerprinting.

## 3. The 802.11 discovery mechanism

An access point (AP, the device that bridges wireless clients to a wired network) announces itself by sending a Beacon frame at regular intervals, typically every 100 time units (about 102.4 milliseconds, where one time unit equals 1024 microseconds). A client can also actively ask "which APs are here?" by sending a Probe Request; every AP that hears it may answer with a Probe Response.

The relevant management frame subtypes (from IEEE 802.11, type 0) are:

| Subtype value | Management frame | Role in reconnaissance |
|---|---|---|
| 0 | Association Request | Sent by a client to join a BSS |
| 1 | Association Response | AP acceptance or refusal, includes AID |
| 2 | Reassociation Request | Client moving from one AP to another |
| 3 | Reassociation Response | AP reply to reassociation |
| 4 | Probe Request | Active discovery question from a client |
| 5 | Probe Response | AP answer to a probe |
| 8 | Beacon | Periodic AP announcement |
| 10 | Disassociation | Tears down association |
| 11 | Authentication | Authentication frame exchange |
| 12 | Deauthentication | Tears down authentication |

The Frame Control field is the first two octets of every 802.11 MAC frame and tells a parser what kind of frame it is:

| Bits | Field | Meaning relevant to recon |
|---|---|---|
| 0–1 | Protocol version | 00 for almost all traffic |
| 2–3 | Type | 00 management, 01 control, 10 data, 11 extension |
| 4–7 | Subtype | Selects the exact management/control/data frame |
| 8 | To DS | Frame is headed toward the distribution system (wired network) |
| 9 | From DS | Frame came from the distribution system |
| 10 | More Fragments | Further fragments follow |
| 11 | Retry | Frame is a retransmission |
| 12 | Power Management | STA is entering/leaving sleep |
| 13 | More Data | AP has more buffered data for the STA |
| 14 | Protected Frame | Frame body is encrypted (WEP/TKIP/CCMP) |
| 15 | Order | Strict ordering required |

A Beacon frame body contains information elements (IEs, tagged variable-length fields) that are especially useful to a recon observer:

| Beacon body element | Approximate size | What it reveals |
|---|---|---|
| Timestamp | 8 octets | AP uptime and timing |
| Beacon Interval | 2 octets | How often beacons are sent |
| Capability Information | 2 octets | ESS/IBSS, privacy (WEP bit), short preamble, etc. |
| SSID | variable | Network name; may be empty in hidden networks |
| Supported Rates | variable | Data rates the AP offers |
| DS Parameter Set | 3 octets | The channel the AP operates on |
| RSN Information | variable | Authentication and cipher suites (WPA2/WPA3) |
| WPS IE | variable | Whether Wi-Fi Protected Setup is enabled (see [[WPS-Weaknesses]]) |

Because the SSID, channel, and RSN information are sent in the clear, a passive listener learns the security posture of a network without associating. The "privacy" bit in Capability Information only indicates that encryption is in use; it does not say how strong it is. The RSN IE is what distinguishes WPA2-Personal from WPA2-Enterprise or WPA3.

## 4. Normal versus abnormal behaviour

Normal behaviour on a lab AP looks like this:

- Beacons appear at a steady interval (for example every ~102 ms) with a constant source address (the BSSID) and a constant SSID.
- Probe Requests from a healthy client are intermittent: a few when the client starts up, roams, or scans, then silence.
- Probe Responses come only from APs that match the requested SSID.

Abnormal patterns that matter for defence include:

- A Beacon flood: thousands of beacons per second, often with many random SSIDs or BSSIDs. This is the signature of a beacon-flood tool and is covered in [[Wireless-Denial-of-Service]] and [[Management-Frame-Attacks]].
- A Probe Request flood: one client sending hundreds of probe requests per second, suggesting active scanning or a tool probing hidden SSIDs.
- Beacons or Probe Responses carrying a security mode weaker than the one you deploy, using your SSID. That is the hallmark of an [[Evil-Twin-Attacks|evil twin]].
- A BSSID whose hardware address is not assigned to any AP you own, advertising a cloned SSID. That is a [[Rogue-Access-Points|rogue AP]].

The distinction is never one frame. It is a rate, a relationship, or an unexpected identity. That is why detection tools count frames over time.

## 5. Reconnaissance workflow

```mermaid
flowchart TD
    A["Define authorized scope: own AP and own clients"] --> B["Put adapter in monitor mode on the AP channel"]
    B --> C["Passive capture: collect Beacon and Probe frames"]
    C --> D["Inventory: SSID, BSSID, channel, security mode"]
    D --> E["Active probe of your own hidden SSID, if needed"]
    E --> F["Identify associated client MAC addresses"]
    F --> G["Document baseline: rates, intervals, expected BSSIDs"]
    G --> H["Use baseline to spot anomalies later"]
```

The flow moves from passive to active only after the authorized scope is fixed. The final baseline is the bridge to defence: you cannot recognise an anomaly without first knowing what normal looks like on your own network.

## 6. Monitor mode and why channel selection matters

A normal wireless adapter in "managed" mode behaves like a polite receiver. Its firmware discards any frame whose destination MAC address is not its own (apart from broadcast and multicast management frames it needs for association). It also insists on being associated before it will send most frames. That behaviour is correct for a client but useless for observation.

Monitor mode changes the adapter into a passive promiscuous receiver. With a monitor-mode interface, the driver hands every frame it sees on the current channel to the operating system, usually wrapped in a radiotap header (a metadata header that records channel, signal strength, and timestamp). Capture tools such as [[Wireshark-for-Wireless]], TShark, tcpdump, and Kismet rely on this. Injection tools additionally require that the driver support frame injection, not just monitor mode.

Channel selection is critical because a radio can only tune to one channel at a time. A typical 2.4 GHz AP occupies one of channels 1, 6, or 11 (each 20 MHz wide, centred 5 MHz apart is not the case — these three are the standard non-overlapping set). If your adapter listens on channel 1 while your AP transmits on channel 6, you will see almost nothing. Three consequences follow:

- For a focused capture you must lock the adapter to the exact channel of the BSS you own, using a command such as `iw dev wlan0mon set channel 6`.
- Channel hopping (cycling through 1, 6, 11) gives breadth but loses short, infrequent frames, so it is unsuitable for precise timing analysis or reliable frame injection.
- In the 5 GHz and 6 GHz bands, channels are wider (40/80/160 MHz) and some require regulatory settings; you must respect your country's rules and keep transmit power within allowed limits.

A practical lab adapter is something like an Atheros ath9k-based card or an Alfa AWUS036ACH with a supported driver; verify monitor and injection support with `iw list` before buying or using one.

## 7. Commands and tools (lab use only)

The commands below assume Ubuntu 24.04 and an adapter named `wlan0` that supports monitor mode. They target only your own AP.

```bash
# Show wireless capabilities and supported modes
iw list

# Stop the normal interface, create a monitor interface
sudo ip link set wlan0 down
sudo iw dev wlan0 interface add wlan0mon type monitor
sudo ip link set wlan0mon up

# Lock to your AP's channel (illustrative: channel 6)
sudo iw dev wlan0mon set channel 6

# Capture to a file for later analysis
sudo tshark -i wlan0mon -w /tmp/lab-recon.pcapng

# A focused airodump-ng session against your own BSSID
sudo airodump-ng --bssid 00:11:22:33:44:55 --channel 6 wlan0mon
```

Purpose and reasoning: `iw list` confirms the physical layer supports "monitor" and lists available channels. Creating a separate monitor interface leaves the original managed interface intact for cleanup. Setting the channel is the single most common fix for "I see no traffic". `tshark -w` records raw 802.11 frames for offline review in Wireshark. `airodump-ng` prints a live table of BSSIDs, channels, and associated clients; `--bssid` and `--channel` restrict it to your own network. Expected output is a screen listing your lab SSID, its channel, its encryption, and the MAC addresses of your own clients. A common error is `Operation not supported`, which means the driver lacks monitor/injection support. A common mistake is seeing many networks and forgetting that only your own may be studied.

Run [[Kismet]] as `kismet -c wlan0mon` to collect a device inventory and alerts passively. Kismet is a passive wireless detector, sniffer, and wireless IDS: it correlates frames into devices and networks and can raise threshold-based alerts (for example a deauthentication-flood alert when many deauthentication frames arrive in a short window). In this recon exercise it should show only your own lab devices.

## 8. Wireshark display filters for analysis

Applied to your own capture, these filters expose the discovery traffic:

```text
wlan.fc.type == 0
wlan.fc.type == 0 && wlan.fc.subtype == 8
wlan.fc.type == 0 && wlan.fc.subtype == 4
wlan.fc.type == 0 && wlan.fc.subtype == 5
wlan.fc.type == 0 && wlan.fc.subtype == 12
wlan.ssid == "LabNet"
wlan.bssid == 00:11:22:33:44:55
wlan.sa == 00:11:22:33:44:55
wlan.da == ff:ff:ff:ff:ff:ff
```

Here `wlan.fc.type == 0` selects all management frames; adding `wlan.fc.subtype == 8` narrows to Beacons, `== 4` to Probe Requests, and `== 5` to Probe Responses, and `== 12` to Deauthentication frames, which reveal forced reconnects in your own lab. `wlan.ssid` matches the human-readable network name, while `wlan.bssid` matches the AP's hardware address (which is also the source address of its beacons, `wlan.sa`). The broadcast destination `ff:ff:ff:ff:ff:ff` appears on beacons and many probe requests. These same filters are the basis of the detection work in the later attack notes.

## 9. Defensive detection of reconnaissance

Active recon is detectable; passive recon generally is not. A defender can look for:

- A single client MAC sending probe requests at an extreme rate, or probing many SSIDs in quick succession in a small area.
- Probe requests for your SSID from a client that never associates, repeated over minutes.
- A sudden rise in association requests from one source, which can precede a password attack (see [[Wireless-Password-Attacks]]).

Wireless intrusion detection is covered in [[Wireless-Intrusion-Detection]] and [[Wireless-Monitoring]]. Kismet's alert rules and a Wireshark display filter such as `wlan.fc.type == 0 && wlan.fc.subtype == 4` can be combined: capture, filter to probe requests, then group by `wlan.sa` and count. A practical threshold must be based on your own baseline, because a phone legitimately probes more than a desktop.

Prevention is limited for passive listening, which is why the real controls are cryptographic: use [[WPA3-Personal]] or [[WPA3-Enterprise]] so that captured data frames cannot be decrypted, disable legacy protocols, and keep management frames protected where supported via [[Protected-Management-Frames]]. You cannot stop someone from hearing your radio, but you can make what they hear useless.

## 10. Defensive detection and mitigation exercise

Objective: build a baseline of your own AP, then detect simulated probing against it.

1. Configure your lab AP with SSID `LabNet` on channel 6 with WPA2-Personal or WPA3-Personal and a dummy passphrase `Lab-Only-Password-123`.
2. Start Kismet on the monitor interface and let it run for five minutes with only your own client associated. Record the number of beacons, probe requests, and associated clients.
3. In Wireshark, open the capture and apply `wlan.fc.type == 0 && wlan.fc.subtype == 8`. Confirm the beacon interval and source address are constant; note them as your baseline.
4. From your own second client, deliberately send a burst of probe requests for `LabNet` (or use a prepared capture if you prefer not to inject). In Kismet, observe whether a probe-flood alert or a sharp count increase appears; in Wireshark, apply `wlan.fc.subtype == 4 && wlan.ssid == "LabNet"` and count frames grouped by `wlan.sa`.
5. Mitigate: enable client isolation and a dedicated guest network per [[Wireless-Client-Isolation]] and [[Guest-Network-Isolation]], then repeat and confirm the AP rejects or ignores the abnormal traffic without affecting the legitimate client.

Verification: you should be able to state your AP's normal beacon rate, its BSSID, and the baseline probe-request count, and show the changed counter during the simulated probing. Cleanup: stop Kismet, bring down `wlan0mon`, delete it with `sudo iw dev wlan0mon del`, and bring `wlan0` back up.

## 11. Limitations and current practice

Reconnaissance over the air sees only what your antenna can hear; walls, distance, and transmit power all change the picture. Randomised MAC addresses (also called private Wi-Fi addresses) on modern phones mean that a client identity seen in probe requests may change over time, so tracking a device by MAC alone is unreliable. The defensive conclusion is that recon is an unavoidable property of a shared radio medium, and the correct response is strong cryptography plus monitoring rather than attempting to hide the SSID. Hiding an SSID only removes it from beacons; probe requests and responses still carry it, as explained in [[SSID-and-BSSID]].

## References

- [IEEE 802.11 Standard information](https://standards.ieee.org/ieee/802.11/7009/) — IEEE, current. Accessed 2026-11-23.
- [Kismet Documentation — Alerts and Passive Capture](https://www.kismetwireless.net/docs/) — Kismet Project, current. Accessed 2026-11-23.
- [Wireshark Display Filter Reference: IEEE 802.11 wireless LAN](https://www.wireshark.org/docs/dfref/w/wlan.html) — Wireshark, current (versions 1.0.0–4.6.x). Accessed 2026-11-23.
- [NIST SP 800-153: Guidelines for Securing Wireless Local Area Networks (WLANs)](https://doi.org/10.6028/NIST.SP.800-153) — NIST, February 2012. Accessed 2026-11-23.
- [MITRE ATT&CK — Active Scanning, Technique T1595](https://attack.mitre.org/techniques/T1595/) — MITRE, current. Accessed 2026-11-23.
- [aircrack-ng Documentation — airodump-ng](https://www.aircrack-ng.org/doku.php?id=airodump-ng) — Aircrack-ng Team, current. Accessed 2026-11-23.
