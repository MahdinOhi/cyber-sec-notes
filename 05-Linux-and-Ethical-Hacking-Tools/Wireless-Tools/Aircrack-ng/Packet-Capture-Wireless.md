---
title: Wireless Packet Capture
aliases:
  - 802.11 Packet Capture
  - WiFi Capture Process
tags:
  - wireless
  - aircrack-ng
  - capture
  - pcap
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Wireless Packet Capture

> [!info]+ Key idea
>
> A wireless capture is a pcap file of raw 802.11 frames plus radiotap metadata. Capturing on the right channel and band with the right hardware is what makes the rest of the workflow possible.

## 1. Fundamentals: what a wireless capture contains

A wireless capture is a file containing the frames a monitor-mode adapter received, as described in [[Monitor-Mode]]. Each frame is stored with a radiotap header that adds metadata such as the channel frequency, signal strength, noise, and data rate, as described in the Wireless-Monitoring note and in this note. The frames themselves include management, control, and data types, described in [[Wireless-Frames]]. The file uses the pcap format, which Wireshark, tshark, and the Aircrack-ng tools can all read, as described in [[Aircrack-ng-Architecture]].

The capture is the durable evidence of a lab and the single artefact that connects the radio observation to every later analysis. Everything downstream depends on it: handshake verification, offline password testing, and protocol analysis. A good capture is complete, correctly targeted, well labelled, and verified before it is used. A poor capture leads to false conclusions, so understanding how it is produced matters more than memorising tool commands. The capture process is the bridge between the radio and the analysis, and its quality sets the limit on what any later tool can conclude, as described in [[Capture-Analysis]].

A capture is passive: the adapter listens and does not transmit any frames during the recording. This means the captured device cannot detect that its frames were recorded, which is why authorization is the controlling boundary for all capture work. See [[Wireless-Monitoring]] for the ethical and legal framing.

> [!warning]+ Authorized lab only
>
> Capture only from an access point you own or a prepared capture with dummy credentials. Reduce transmit power so neighbouring networks are not recorded, and restrict access to the resulting files.

## 2. Hardware and driver prerequisites

Capture requires an adapter that supports monitor mode, as described in [[Monitor-Mode]], and a driver that delivers frames to userspace. Check support with `iw list` before any capture, as described in [[Wireless-Interface-Inspection]]. A device may support monitor mode on 2.4 GHz but not 6 GHz, as described in [[Frequency-Bands-Linux]], so band support must match the target network. Injection is a separate capability and is not required for pure capture, as described in [[Driver-Compatibility]].

Some drivers add radiotap headers with full metadata, while others add only a subset. A capture without signal strength or channel information is much less useful, because those fields support targeting and analysis, as described in [[Capture-Quality]]. Choosing well-supported hardware is therefore the first practical decision in building a wireless lab.

## 3. The capture process step by step

A capture follows a sequence. First, inspect the adapter and prepare a monitor-mode interface with airmon-ng, as described in [[Airmon-ng]]. Second, survey the environment with airodump-ng to identify the target BSSID, channel, and band, as described in [[Airodump-ng]]. Third, tune the interface to that channel and filter by BSSID, as described in [[Wireless-Channel-Selection]] and [[BSSID-and-Client-Analysis]]. Fourth, write frames to a file with a clear prefix and a short write interval. Fifth, verify the contents with tshark before any analysis, as described in [[Capture-Analysis]].

```bash
# Prepare and verify the monitor interface
sudo airmon-ng start wlan0
iw dev wlan0mon info

# Survey to identify the lab network
sudo timeout 20 airodump-ng wlan0mon

# Capture on the lab channel filtered to the BSSID
sudo airodump-ng wlan0mon --bssid 00:11:22:33:44:55 -c 6 -w lab_cap --write-interval 1

# Verify the file contains EAPOL frames
tshark -r lab_cap-01.cap -Y 'eapol' -T fields -e frame.number
```

The sample BSSID and channel must be replaced with values from your own lab. The output depends on the hardware and environment and is not reproduced here. Record what you actually observe. The verification step is essential: a capture that looks fine in the tool display but lacks EAPOL frames cannot be used for password testing, as described in [[Handshake-Concepts]].

### 3.1 Channel and band choices

A monitor interface hears one channel at a time. Channel hopping during a survey is useful, but hopping during a targeted capture can miss a short exchange, as described in [[Wireless-Channel-Selection]]. Lock to the access point's channel before starting the long capture. If the access point is dual-band, confirm which radio the client uses, because each band has a different BSSID, as described in [[BSSID]].

### 3.2 File naming and rotation

Airodump-ng writes files with a numeric suffix and can rotate them by size or time. On a busy channel a capture grows quickly, so short filtered captures are better than long unfiltered ones, as described in [[Capture-Quality]]. Name files with the network, channel, BSSID, and date so a later reader knows what they contain. Store them in a dedicated directory with restricted permissions and a clear retention policy.

## 4. Radiotap metadata

Radiotap is a flexible header added by the capture driver. It contains fields such as the channel frequency, channel flags, signal strength in dBm, noise, and data rate. These fields are not part of the 802.11 frame itself but are essential for analysis. Wireshark exposes them under the radiotap protocol, and tshark can extract them with field names such as `radiotap.channel.freq` and `radiotap.dbm_ant_signal`.

```bash
# Show frequency and signal strength for beacons in a capture
tshark -r lab_cap-01.cap -Y 'wlan.fc.type_subtype == 8' \
  -T fields -e wlan.bssid -e radiotap.channel.freq -e radiotap.dbm_ant_signal
```

This confirms which band and channel were captured and how strong each transmitter was. A value near minus thirty is strong, while minus eighty is weak. Comparing signal strengths helps distinguish a local transmitter from a neighbour, as described in [[Evil-Twin-Linux]]. If the radiotap fields are absent, the driver did not provide them and the capture quality is reduced, as described in [[Capture-Quality]].

## 5. Security analysis

A capture records identifiers from every device in range on the channel. Even when filtered by BSSID, a capture file may contain frames from neighbouring networks, so it should be treated as sensitive data. Restrict file permissions, define a retention period, and avoid sharing captures unnecessarily, as described in [[Wireless-Monitoring]]. In a lab with dummy credentials the exposure is limited, but the habit transfers to professional work.

Because capture is passive, it cannot be detected by the network being observed. The only observable activity is a separate injection used to trigger a reconnect, as described in [[Deauthentication-Linux]]. Therefore a report should say what was captured and how it was verified, and should not claim that the victim could have detected the recording. This honesty is part of accurate security reporting.

A capture can also be misleading. A wrong channel, a missing band, or a client on another radio of a dual-band access point can produce a file with no handshake even though the network is healthy. Verification against the expected BSSID and frequency prevents this, as described in [[BSSID-and-Client-Analysis]].

## 6. Advanced: capture completeness and integration

Capture completeness means having the frames needed for the intended analysis. For handshake testing, that means all four EAPOL frames and the beacons that identify the network. For protocol analysis, it means enough frames to see a representative sequence. For monitoring, it means coverage across the relevant channels and time window. Each goal defines its own completeness, which is why a capture should be planned rather than collected casually, as described in [[Capture-Quality]].

Integration with Wireshark gives a visual view of the same file, which is especially useful for learning frame structure, as described in [[Wireless-Frames]]. Integration with tshark gives structured data for automation, as described in [[Capture-Analysis]]. A report can include both a screenshot-level explanation and a structured summary, making the evidence accessible to different readers.

For automation, a script can run airodump-ng for a fixed time, verify the capture with tshark, and rename the file with the observed BSSID and channel. Validate each value before using it in a file name, and treat tool output as untrusted input. Keep values in the form the tools provide and label educational scripts as such. This is a small but useful part of a repeatable lab workflow.

## 7. A complete capture lab

The learner begins by inspecting the adapter with `iw dev` and `iw list`, recording the interface name, supported modes, and bands in the lab notes as described in [[Wireless-Interface-Inspection]]. A monitor-mode interface is created with airmon-ng and verified with `iw dev wlan0mon info`, as described in [[Airmon-ng]]. The learner then runs a short survey with airodump-ng and records the lab access point's BSSID, channel, and signal strength, along with the client's MAC address. Only after these values are recorded does the long capture begin.

The long capture uses `-c` to lock the channel, `--bssid` to filter the access point, and `-w` with a descriptive prefix. A connected client is asked to reconnect, or a small controlled deauthentication is sent, as described in [[Deauthentication-Linux]]. The learner watches the status line but does not trust it. After stopping the capture, tshark confirms that four EAPOL frames are present and that beacons carry the expected SSID and RSN element. This verification is the gate before any offline test, as described in [[Handshake-Concepts]], and it must not be skipped.

The learner then opens the file in Wireshark and walks through the frame sequence: beacons, probe requests, authentication, association, the four EAPOL frames, and encrypted data. Each step is matched to the explanation in [[Four-Way-Handshake]]. This turns a file into a story that can be written in a report. Finally, the learner records the tool versions, the commands used, the file name, and the verified frame counts. Nothing is invented, and the capture stays in a restricted directory.

## 8. Radiotap fields in detail

The radiotap header is variable length, with a bitmap that indicates which fields are present. Common fields include the timestamp, flags, rate, channel frequency, channel flags, signal strength, noise, and antenna. The presence of these fields depends on the driver and firmware, so two adapters on the same network can produce captures with different metadata. A capture without channel frequency makes band verification impossible, and one without signal strength limits rogue detection, as described in [[Capture-Quality]].

Signal strength is expressed in dBm, a logarithmic measure where values closer to zero are stronger. A frame from a transmitter one metre away is typically much stronger than one from a neighbouring room. In a lab this relationship helps attribute frames: a locally injected deauthentication should be stronger than the real access point's beacons, as described in [[Aireplay-ng]]. Treat these values as approximate, because antenna orientation and hardware calibration vary.

The data rate field shows the modulation rate used for each frame. Management frames are sent at a basic rate, so they remain readable at greater distances, while data frames may use a higher rate. This explains why beacons can be captured when data frames are lost, and it is a useful clue when diagnosing an incomplete capture, as described in [[Capture-Analysis]]. Understanding radiotap turns metadata into evidence rather than decoration.

## 9. Capture formats and interoperability

The pcap format is widely supported, which is why a capture made by airodump-ng can be opened in Wireshark and read by tshark without conversion. Some tools use the pcapng format, which supports richer metadata and multiple interfaces. Check which format your tools produce and record it in the lab notes. Conversion is possible but adds a step where errors can be introduced, so keep the original file unchanged and work on a copy.

Airodump-ng can also write a CSV file of network and client information and a GPS file when a receiver is connected. The CSV is structured and useful for automation, but it is supplementary to the pcap file, which remains the primary evidence. GPS data is unnecessary in a lab and should be disabled. The pcap file contains the raw frames from which all conclusions are drawn, so its integrity matters. Record a checksum when a file becomes evidence, as described in [[Capture-Analysis]].

Interoperability extends to the offline tool. Aircrack-ng reads the same pcap file and extracts handshake material from it, as described in [[Aircrack-ng-Tool]]. This shared format is the reason the suite is modular: one capture supports many analyses. It also means a single mistake in capture configuration affects every downstream tool, which is why verification at capture time is so valuable.

## 10. Regulatory and physical constraints on capture

Capture is passive, but the regulatory domain still matters because it determines which channels your adapter is allowed to use and at what power. A channel that is not enabled in the domain may not be tunable, which appears as a failure to set the channel. Check `iw reg get` before a lab and follow the rules of your location, as described in [[Channels-Linux]]. Do not override the domain to gain channels; the rules protect other services.

Physical placement affects capture quality as much as software. A monitor adapter too far from the access point will miss data frames and produce an incomplete handshake, even though beacons may still arrive because they are sent at a basic rate. Move the capture adapter closer and confirm that signal strength improves, as reported in radiotap. In a lab, keep the physical area small so the exercise stays contained and the capture is clean.

Interference from non-WiFi devices can corrupt frames without producing any 802.11 frames for an analyst to see. A microwave or Bluetooth device may raise the noise floor, and the resulting retries can be mistaken for an attack. The noise field in radiotap, when available, provides a clue, and a spectrum analyser provides a fuller picture, as described in [[Channels-Linux]]. Building a baseline before the exercise makes interference easier to recognise.

## 11. Common mistakes

A common mistake is capturing on the wrong channel and blaming the tool. Verify the tuned frequency with `iw dev wlan0mon info` before a long capture.

Another mistake is leaving channel hopping enabled during a handshake capture, which can miss the exchange entirely.

A third mistake is assuming a capture is usable without verifying EAPOL frames. Always check with tshark first, because a tool's status indicator is not proof.

A fourth mistake is capturing on the wrong band of a dual-band access point. Each radio has its own BSSID, so confirm that the client's traffic is on the band you are observing.

## References

- Aircrack-ng Documentation, "Airodump-ng" — Aircrack-ng project, 1.7.x. https://www.aircrack-ng.org/doku.php?id=airodump-ng. Accessed 2026-11-25.
- Wireshark Documentation, "Radiotap" dissector reference — Wireshark Foundation, 4.x. https://www.wireshark.org/docs/dfref/r/radiotap.html. Accessed 2026-11-25.
- `tshark(1)` man page — Wireshark Foundation, 4.x. https://www.wireshark.org/docs/man-pages/tshark.html. Accessed 2026-11-25.
- Linux Kernel Documentation, "mac80211: Linux IEEE 802.11 subsystem" — Linux Kernel Organization, current. https://www.kernel.org/doc/html/latest/networking/mac80211.html. Accessed 2026-11-25.
- IEEE Standard for Information Technology, "Part 11: Wireless LAN Medium Access Control (MAC) and Physical Layer (PHY) Specifications," IEEE 802.11-2020. https://standards.ieee.org/ieee/802.11/6246/. Accessed 2026-11-25.
