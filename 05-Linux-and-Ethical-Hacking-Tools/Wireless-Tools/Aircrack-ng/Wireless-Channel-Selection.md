---
title: Wireless Channel Selection
aliases:
  - Channel Selection for Capture
  - Locking Capture to a Channel
tags:
  - wireless
  - aircrack-ng
  - channels
  - capture
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Wireless Channel Selection

> [!info]+ Key idea
>
> A monitor-mode adapter hears one channel at a time, so choosing the right channel is a prerequisite for a complete capture, and an error here cannot be fixed by any later tool in the workflow. Survey with hopping, then lock to the access point's channel for the actual capture.

## 1. Fundamentals: why channel choice matters

A wireless interface in monitor mode receives frames on the channel to which it is tuned, as described in [[Monitor-Mode]]. A channel is a defined slice of a frequency band, as described in [[Channels-Linux]]. If the interface is on a different channel from the access point, the capture will contain no frames from that network, and any later analysis will fail. Choosing the channel is therefore the first practical decision in a capture, before any file is written.

Tools such as airodump-ng can hop across channels to build a survey, as described in [[Airodump-ng]]. Hopping samples each channel only briefly. That is fine for discovering networks, because beacons repeat frequently, but it is unsuitable for capturing a four-way handshake, which lasts a fraction of a second, as described in [[Handshake-Concepts]]. The correct workflow is to survey with hopping, identify the target from its BSSID and channel, and then lock the interface to that one channel before writing the capture file.

> [!warning]+ Authorized lab only
>
> Select channels only on access points you own and follow the regulatory rules for your location. Do not change channels on third-party equipment or override the regulatory domain.

## 2. How to determine the target channel

The channel of an access point is advertised in the DS Parameter Set information element inside its beacons, as described in [[Wireless-Frames]], which is why a beacon alone can tell you where to tune the capture adapter. Airodump-ng reads this element and displays the channel in its network list, as described in [[Airodump-ng]]. Wireshark and tshark expose it as the `wlan.ds.current_channel` field. Radiotap metadata also reports the channel frequency on which a frame was captured, as described in [[Packet-Capture-Wireless]]. Reading both the beacon element and the radiotap frequency gives a consistent picture and a way to detect a radio that changed channel mid-capture.

```bash
# Survey to find the lab network and its channel
sudo timeout 20 airodump-ng wlan0mon

# Confirm the tuned channel of the interface
iw dev wlan0mon info

# Check the channel reported in captured beacons
tshark -r baseline-01.cap -Y 'wlan.fc.type_subtype == 8' \
  -T fields -e wlan.bssid -e wlan.ds.current_channel -e radiotap.channel.freq | sort -u
```

The sample file name must be replaced with the name of a capture you made in your own lab. The output depends on the lab environment and is not reproduced here. If the beacon element and radiotap frequency disagree, check whether the access point changed channel during the capture, which can happen with DFS in the 5 GHz band, as described in [[5-GHz-Linux]].

## 3. Locking the interface to a channel

Once the target channel is known, tune the monitor-mode interface to it.

```bash
# Lock the capture interface to channel 6
sudo iw dev wlan0mon set channel 6

# Confirm the frequency
iw dev wlan0mon info
```

Replace the sample channel 6 with the channel of your own lab access point throughout these commands. The `iw dev ... info` command should report a frequency consistent with that channel, as described in [[Channels-Linux]]. If the command fails, the channel may be unsupported by the hardware or blocked by the regulatory domain, as described in [[Driver-Compatibility]] and [[Channels-Linux]]. Do not override the domain to force a channel.

Airmon-ng can also set a channel at start with `sudo airmon-ng start wlan0 6`, using the sample channel as an example, as described in [[Airmon-ng]]. Confirming with `iw` afterwards is still necessary, because the tool's message does not prove the radio state.

With the interface locked, run airodump-ng with both `-c` and `--bssid` so the tool neither hops nor records unrelated networks.

```bash
sudo airodump-ng wlan0mon --bssid 00:11:22:33:44:55 -c 6 -w lab_capture --write-interval 1
```

The `-c` option prevents hopping, and `--bssid` filters both the display and the capture file to the chosen access point. Both reduce the load on the capture interface and improve capture completeness, as described in [[Capture-Quality]].

### 3.1 Width matters

A network using a wide channel occupies more than one twenty megahertz slice, as described in [[Channels-Linux]]. A capture interface tuned only to the primary channel may miss frames sent on the secondary part. Check the reported channel width with `iw dev wlan0mon info` and compare it with the access point setting. For a lab, a twenty megahertz channel is predictable and avoids this complication, making the capture easier to verify.

## 4. Channel hopping and its limits

Hopping is implemented by retuning the interface on a timer, which is a software behaviour rather than a property of the radio itself. During a survey this eventually samples every supported channel, so beacons from most networks are seen. But a four-way handshake lasts a few milliseconds, as described in [[Four-Way-Handshake]], and the interface may be elsewhere when it happens. A capture taken while hopping can appear to show a network without showing its handshake, which is a common source of confusion.

A related problem is that hopping reduces the time spent on any one channel, so a burst of deauthentication frames or a short group key exchange may be missed entirely, as described in [[Wireless-Monitoring]]. For targeted work, a single locked channel is always preferable. For broad monitoring, multiple sensors on fixed channels are better than one hopping sensor, as described in the Wireless-Monitoring note.

## 5. Security analysis

Channel choice affects both capture quality and the interpretation of results. A capture on the wrong channel can produce a file with no relevant frames, leading an inexperienced analyst to claim a network is inactive. Verification of the tuned frequency and the beacon channel prevents this error, as described in [[Capture-Analysis]]. A report should state the channel and band observed, because conclusions are limited to that slice of the spectrum.

Interference is the other channel-related factor. A crowded channel produces retries and dropped frames, which can make a handshake incomplete even with correct tuning, as described in [[Channels-Linux]]. Reducing transmit power on the lab access point and choosing a clear channel improves the capture. Non-WiFi interference is invisible to Wireshark but appears as poor capture quality, as described in [[Capture-Quality]].

An attacker who transmits on the same channel can cause denial of service by raising the noise floor, as described in [[Wireless-Threats]]. Channel is therefore a weak detection signal by itself, because legitimate and malicious transmitters both appear on it. Combine channel with BSSID and signal strength, as described in [[BSSID-and-Client-Analysis]].

## 6. Advanced: dual-band and DFS

Many access points operate on two bands with separate radios, each with its own BSSID and channel, as described in [[BSSID]]. A client may use either, so the analyst must confirm which radio is carrying the client's traffic. Capturing only the 2.4 GHz radio while the client uses 5 GHz will produce no handshake. Check the BSSID in the client's data frames, as described in [[BSSID-and-Client-Analysis]], then tune to that radio's band and channel.

DFS channels in the 5 GHz band are shared with radar systems, and an access point may change channel when it detects radar, as described in [[5-GHz-Linux]]. If a capture suddenly loses beacons, check for a channel change before suspecting an attack. For a lab, choose a non-DFS channel so the configuration remains stable. This is an operational decision that prevents false conclusions.

For automation, a script can read the target channel from a short survey, set the interface channel with `iw`, and verify the resulting frequency before starting a long capture. Validate each value and exit with a clear error if the frequency does not match the expected channel for that band. Label educational scripts as such and keep them in the lab.

## 7. A worked channel-selection lab

The learner starts with a monitor-mode interface whose mode and channel are confirmed with `iw dev wlan0mon info`. A twenty-second airodump-ng survey shows the lab access point alongside possibly a few neighbours. The learner records the lab network's BSSID, channel, and SSID from the display, and notes the channel of any other network with the same name, because a second transmitter could be a rogue, as described in [[Rogue-Access-Points-Linux]]. The survey output is copied into the lab notes before any file is written.

The learner then locks the interface with `iw dev wlan0mon set channel N`, using the channel just recorded, and confirms the frequency with `iw dev wlan0mon info`. A short capture is taken and checked with tshark: the DS Parameter Set in beacons should report the same channel, and the radiotap frequency should match. This cross-check confirms that the interface, the beacon, and the metadata agree. If they do not agree, the learner resolves the discrepancy before continuing.

With tuning confirmed, the learner runs airodump-ng with `-c`, `--bssid`, and `-w`, connects a client to the owned access point, and verifies a complete handshake with tshark. To see the consequences of hopping, the learner repeats once without `-c` and observes that the same client association may not produce a complete capture. Comparing the two results demonstrates why channel selection is a prerequisite rather than a detail. All equipment is owned, power is low, the signals stay inside the lab, and the recorded values come from observation.

## 8. Mapping channels to frequencies

Understanding channel numbers requires knowing the band. In the 2.4 GHz band, channels are numbered 1 through 14 and are five megahertz apart, with channel 1 centred at 2412 MHz, channel 6 at 2437 MHz, and channel 11 at 2462 MHz, as described in [[2.4-GHz-Linux]]. In the 5 GHz band, channel numbers are multiples of four and map to centre frequencies in steps of five megahertz, as described in [[5-GHz-Linux]]. The 6 GHz band uses a similar scheme, as described in [[6-GHz-Linux]]. The same channel number can therefore refer to different frequencies in different bands, which is why radiotap frequency is the authoritative observation.

A good lab record includes both the channel number and the centre frequency. When a tool reports that it is tuned to channel 36, the frequency should be near 5180 MHz. If a capture's radiotap frequency does not match the expected channel for the band, the interface may be misconfigured or the tool version may report the field differently. Checking against the official documentation for the tool version resolves the ambiguity.

The distinction between channel and band is a common source of errors for beginners. A network can be on channel 6 in the 2.4 GHz band or on a channel numbered in the tens or hundreds in the 5 GHz band, as described in [[Frequency-Bands-Linux]]. Reading both values together prevents the mistake of tuning a 5 GHz channel on a 2.4 GHz interface by accident.

## 9. Regulatory constraints in practice

The regulatory domain in `cfg80211` controls which channels are available and at what power, as described in [[Channels-Linux]]. A channel that appears in `iw list` may still be disabled by the domain, or limited to low power. An attempt to set a disabled channel returns an error, which is a correct and useful response. Setting a permissive domain manually to gain channels is irresponsible and may be illegal, so choose a different lab channel instead.

Some 5 GHz channels require DFS, which means the device must listen for radar and vacate the channel if radar is detected, as described in [[5-GHz-Linux]]. A lab access point on a DFS channel may change channel during an exercise, which disrupts a locked capture. Choose a non-DFS channel such as 36, 40, 44, or 48 where your region permits, and document the choice. This is a practical decision that makes results reproducible.

The power level also matters. A high-power access point may cover more channels' worth of physical space than intended, producing a noisy capture and reaching third parties. Reduce transmit power on the owned access point and confirm the signal footprint with a client, as described in [[Access-Points-Linux]]. Keep the lab inside the space you control.

## 10. Signal strength and adapter position

Channel selection is only one part of receiving frames reliably. A capture adapter too far from the access point will miss higher-rate data frames and the short EAPOL exchange, even though it may still see beacons, which are sent at a basic rate and travel farther, as described in [[Data-Frames]]. This produces a capture that looks partially healthy but contains no handshake. Moving the adapter closer and checking the signal strength reported in radiotap usually fixes it, as described in [[Packet-Capture-Wireless]].

Signal strength is reported in dBm, with values closer to zero indicating a stronger signal. A client or access point near the capture adapter produces strong frames, while a distant one produces weak frames that may be corrupted. Comparing the strength of frames from the same BSSID over time also reveals movement or interference. In a lab, record the signal strength of the access point at the capture position as part of the baseline, as described in [[Wireless-Monitoring]].

Adapter position matters for another reason: being too far can be as damaging as being too close. A very strong signal can overload a low-quality receiver or cause the driver to report inaccurate metadata. Keep the adapter at a reasonable distance, use low transmit power on the lab access point, and verify that the capture contains all expected frame types before proceeding, as described in [[Capture-Quality]].

## 11. Common mistakes

A common mistake is leaving channel hopping enabled during a handshake capture. The exchange is short and will be missed. Lock the channel with `-c` and `iw`.

Another mistake is assuming the channel number uniquely identifies the band. Channel numbering differs between bands, so confirm the frequency in radiotap, as described in [[Frequency-Bands-Linux]].

A third mistake is ignoring channel width. A wide channel can occupy several slices, and a narrow capture may miss part of the traffic, so confirm the width with `iw dev wlan0mon info`.

A fourth mistake is tuning to a DFS channel and then treating a channel change as an attack. Choose a non-DFS channel for a lab and document it.

## References

- Aircrack-ng Documentation, "Airodump-ng" — Aircrack-ng project, 1.7.x. https://www.aircrack-ng.org/doku.php?id=airodump-ng. Accessed 2026-11-25.
- `iw(8)` man page — Linux man-pages project, current. https://man7.org/linux/man-pages/man8/iw.8.html. Accessed 2026-11-25.
- Linux Kernel Documentation, "cfg80211 - wireless configuration API" — Linux Kernel Organization, current. https://www.kernel.org/doc/html/latest/networking/cfg80211.html. Accessed 2026-11-25.
- Wireshark Documentation, "Radiotap" dissector reference — Wireshark Foundation, 4.x. https://www.wireshark.org/docs/dfref/r/radiotap.html. Accessed 2026-11-25.
- IEEE Standard for Information Technology, "Part 11: Wireless LAN Medium Access Control (MAC) and Physical Layer (PHY) Specifications," IEEE 802.11-2020. https://standards.ieee.org/ieee/802.11/6246/. Accessed 2026-11-25.
