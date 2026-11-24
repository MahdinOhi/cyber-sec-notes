---
title: Wireless Channels on Linux
aliases:
  - WiFi Channels
  - 802.11 Channels Linux
tags:
  - wireless
  - channels
  - spectrum
  - linux
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Wireless Channels on Linux

> [!info]+ Key idea
>
> A channel is a specific slice of a frequency band that an access point and its clients share. Choosing a clean channel improves performance and reduces interference, and capturing on the correct channel is a prerequisite for any wireless audit.

## 1. Fundamentals: what a channel is

A channel is a defined range of frequencies within a wireless band. The 2.4 GHz band, for example, is divided into channels numbered 1 through 14 in many regions, each twenty megahertz wide and separated by five megahertz. A channel is therefore not a single frequency but a band around a centre frequency, and the width of that band is set by the standard and the configuration of the access point. An access point is configured to operate on one channel, and all clients associated with it use that same channel for their exchanges with the access point.

The reason channels exist is to allow multiple networks to operate near each other without constantly interfering, and the numbering is defined by the standard and applied within the rules of each region. If every access point used the same frequency, they would all contend for the same airwaves and performance would collapse. Channels spread them out. However, channels can overlap: because 2.4 GHz channels are five megahertz apart but twenty megahertz wide, channels 1, 6, and 11 are the common non-overlapping set. Choosing channel 3 and channel 4 means the two networks still interfere.

Channel selection matters for security work for a simple reason. A wireless adapter in monitor mode hears only the channel it is tuned to. If you capture on channel 6 while your lab access point is on channel 11, you will see nothing useful. Selecting the correct channel is the first step in every capture workflow and is described in [[Wireless-Channel-Selection]].

> [!warning]+ Authorized lab only
>
> Configure channels only on access points you own. Changing channels on equipment you do not control is interference, not administration. In a lab, use low transmit power and keep all activity inside your isolated network.

## 2. Channel width and bonding

The original 802.11 channels were twenty megahertz wide. Later standards introduced channel bonding, combining two or more adjacent channels into a wider channel, such as forty, eighty, or one hundred and sixty megahertz. A wider channel carries more data, but it also occupies more spectrum and is more likely to overlap with other networks. There is a trade-off between speed and coexistence.

In the 2.4 GHz band, forty megahertz operation is possible but usually a poor choice because the band is narrow and crowded. In the 5 GHz and 6 GHz bands, wider channels are common because more spectrum is available. The practical consequence for an auditor is that a network may not be where its centre channel number suggests. A forty megahertz network on channel 6 also occupies the adjacent channel. A capture must cover the whole width to see all the traffic, which is one aspect of capture quality discussed in [[Capture-Quality]].

Linux reports channel width in the output of `iw dev` and `iw list`. When planning a lab, choose a fixed channel and a fixed width on your own access point and record both. If you later see frames on frequencies you did not expect, check the width setting before suspecting an attack.

## 3. Technical internals: how Linux represents channels

Linux stores channel information in the `cfg80211` subsystem, which applies the regulatory domain rules. The regulatory domain determines which channels are legal and at what transmit power. A channel that is legal in one country may be banned or power-limited in another. The `iw reg get` command shows the current domain, and `iw list` shows which channels are enabled for your device.

Each channel has a centre frequency and a number. In the 2.4 GHz band, channel 1 is centred at 2412 MHz, channel 6 at 2437 MHz, and channel 11 at 2462 MHz. In the 5 GHz band, channel numbers are multiples of four and map to centre frequencies in steps of five megahertz. The 6 GHz band uses similar numbering. The band details are covered in [[Frequency-Bands-Linux]], [[2.4-GHz-Linux]], [[5-GHz-Linux]], and [[6-GHz-Linux]].

A monitor-mode interface is tuned to one channel at a time. Some adapters support scanning across channels, switching rapidly, which is how airodump-ng can display many networks at once. This is not the same as hearing all of them simultaneously. During a scan, each channel is sampled only briefly, so short events on other channels can be missed. When capturing a handshake, it is important to lock to a single channel to avoid missing frames. See [[Handshake-Concepts]] and [[Capture-Quality]].

### 3.1 The channel in management frames

The DS Parameter Set information element in beacon and probe response frames carries the channel number. Airodump-ng reads this element to display the channel column for each network. Wireshark exposes it as a field under the 802.11 dissector. If a network advertises a channel different from the one on which the beacon was received, investigate: it may indicate misconfiguration or a crafted frame.

The channel element is also useful when a network uses channel bonding. In that case the beacon advertises a primary channel, and an additional High Throughput or Very High Throughput information element describes the width and the location of the secondary channel. A capture tuned only to the primary channel can miss traffic sent on the secondary one. Reading both elements tells you the true occupied width. This is another reason to record width as part of the lab baseline and to verify the centre frequency in the radiotap header of captured frames.

## 4. Practical: selecting and verifying channels

The following commands show how to inspect and set channels on Linux. They assume a lab interface named wlan0 prepared in monitor mode as described in [[Airmon-ng]].

```bash
# List all channels and modes supported by the device
iw list

# Show the current regulatory domain
iw reg get

# Show the channel of the current association
iw dev wlan0 link

# Set a monitor-mode interface to channel 6
sudo iw dev wlan0mon set channel 6
```

The `iw list` command is the authoritative source for supported channels. If a channel you need is not listed, the regulatory domain or the hardware may prevent its use. The `iw dev wlan0mon set channel 6` command tunes a monitor-mode interface to a fixed channel. Confirm the result with `iw dev wlan0mon info`.

To survey which networks are using which channels in your lab area:

```bash
# Survey all channels briefly
sudo timeout 20 airodump-ng wlan0mon
```

Airodump-ng hops through channels and lists networks with their channel numbers. Identify your lab network by its SSID and BSSID, then note the channel. Lock your capture to that channel for all further work. The full column meanings are explained in [[Airodump-ng]].

```bash
# Verify the channel of a saved capture by examining beacons
tshark -r lab_capture-01.cap -Y 'wlan.fc.type_subtype == 8' \
  -T fields -e wlan.bssid -e wlan.ds.current_channel | sort -u
```

The field `wlan.ds.current_channel` is the channel from the DS Parameter Set element. Comparing it with the channel your access point is configured on confirms that you captured the right network. If the field shows several values for one BSSID, something is wrong with the capture or the configuration.

> [!tip]+ Lock the channel for handshakes
>
> Channel hopping is useful for surveying but harmful when capturing a four-way handshake, because the exchange is short. Lock to the access point's channel as soon as you know it. See [[Wireless-Channel-Selection]].

## 5. Security analysis: interference, noise, and malicious channels

Interference is the main practical problem with channels. When two access points share a channel, they contend for the medium and both slow down. This is a performance issue, not a security issue, but it has security consequences: a network under heavy interference drops frames, retries transmissions, and may force clients to reconnect. Each reconnect produces a new handshake, which can actually help an auditor collecting a capture, but it also degrades the user experience. A denial-of-service attacker can exploit this by transmitting on the same channel, a technique related to the jamming discussion in [[Wireless-Threats]].

Malicious channel behaviour is subtle. An attacker cannot easily change your access point's channel, but they can transmit on it. A rogue access point on the same channel as your network is harder to distinguish by channel alone, so channel is a weak detection signal. Combine it with BSSID and signal strength as explained in [[BSSID]]. Conversely, a beacon advertising your network name on a channel your hardware never uses is a clear anomaly.

Regulatory compliance is part of responsible operation. Using a channel or transmit power not allowed in your region can interfere with other services and may be illegal. Linux enforces this through the regulatory domain, but setting a permissive domain manually can bypass the restriction. Do not do so. Keep the lab inside the rules and inside the physical space you control.

Detection of channel abuse relies on a baseline of normal channels and noise levels. A sudden change in the noise floor on your channel, or unexpected beacons from new BSSIDs on it, are indicators. Monitoring methods are in [[Wireless-Monitoring]], and the overall defense plan in [[Wireless-Defense-Linux]].

## 6. Advanced: channel planning in multiple access point labs

When a lab uses several access points, channel planning becomes important. Access points on overlapping channels interfere, so a common plan is to use channels 1, 6, and 11 in the 2.4 GHz band. In the 5 GHz band there are many more non-overlapping channels, and wider channel widths reduce how many can fit. Plan the channel layout on paper before configuring devices, then verify it with a survey.

A related consideration is DFS, which stands for Dynamic Frequency Selection. Some 5 GHz channels are shared with radar systems, and devices must detect radar and vacate the channel. This can cause an access point to change channel unexpectedly, which is confusing during a lab if you are not aware of it. Avoid DFS channels in a lab when possible, and document the chosen channel so that a change is noticeable. The 5 GHz details are in [[5-GHz-Linux]].

For automation, a script can read the channel column from airodump-ng output or the `wlan.ds.current_channel` field from tshark and build a channel usage map. Such a map is useful both for performance planning and for detecting unexpected transmitters. Keep the script simple: parse the observed values, count them, and compare against the expected set. Treat all parsed values as untrusted and validate them before use.

Capture quality depends on channel choice as much as on signal strength. A capture on a crowded channel contains much irrelevant traffic, which fills the disk and makes analysis harder. Filter to one channel and one BSSID before long captures, as described in [[BSSID-and-Client-Analysis]] and [[Packet-Capture-Wireless]].

## 7. Worked lab scenario

Configure your lab access point on channel 11 with a twenty megahertz width and low transmit power. Use `iw list` on the capture adapter to confirm that channel 11 is supported. Run a short airodump-ng survey and identify your network's BSSID and channel. Lock the capture interface to channel 11 and record a short capture. Use tshark to read the DS Parameter Set from beacons and confirm that it reports channel 11. Then deliberately tune the capture interface to channel 6 and repeat; observe that your access point's beacons are absent. This demonstrates why channel selection is a prerequisite, not a detail. Restore the correct channel before any handshake capture.

## 8. Measuring the noise floor

Channel quality is not only about which networks are present. Non-WiFi devices also occupy the spectrum. Bluetooth, wireless cameras, cordless phones, and microwave ovens all emit energy in parts of the 2.4 GHz band. A microwave running nearby can raise the noise floor enough to cause retries and dropped frames. A protocol analyser such as Wireshark cannot see these devices because they do not produce 802.11 frames; it will only show the resulting retries and lost acknowledgements. A spectrum analyser is the tool that reveals raw energy.

On Linux, a client interface reports signal strength and, on some drivers, a noise value through `iw dev wlan0 station dump` or `iw dev wlan0 link`. The signal-to-noise ratio is the difference between signal and noise in decibels, and a higher ratio indicates a cleaner link. For a lab, record these values at the start so that later problems can be compared with a baseline. If the ratio drops sharply, look for a new source of interference before suspecting an attack.

A practical low-cost experiment is to watch the retry rate in a capture. The Retry bit in Frame Control, described in [[Wireless-Frames]], is set when a frame is transmitted again. A high retry rate on an otherwise quiet channel suggests interference. Compare captures taken at different times and note any change in the physical environment. This is a useful skill for distinguishing interference from malicious activity, which is a frequent source of misdiagnosis in wireless security work.

## 9. Common mistakes

A common mistake is assuming that adjacent channel numbers do not overlap. In the 2.4 GHz band, only 1, 6, and 11 are non-overlapping with twenty megahertz width.

Another mistake is leaving a capture interface on channel hopping while trying to record a handshake. The short exchange can be missed entirely.

A third mistake is ignoring the regulatory domain. A channel that works in one region may be unavailable or illegal in another, and Linux enforces this through `cfg80211`.

A fourth mistake is blaming an attack for interference. High retry rates and dropped frames usually come from crowded spectrum or physical obstructions, not from a malicious actor. Build a baseline of normal behaviour first, then investigate deviations. Distinguishing the two is a core skill in wireless monitoring and is covered in [[Wireless-Monitoring]].

A fifth mistake is assuming a wider channel is always better. A forty or eighty megahertz channel increases speed when the spectrum is clean, but it overlaps more neighbours and can reduce overall performance in a crowded area. For a lab, a twenty megahertz channel is predictable and easy to analyse.

## References

- IEEE Standard for Information Technology, "Part 11: Wireless LAN Medium Access Control (MAC) and Physical Layer (PHY) Specifications," IEEE 802.11-2020. https://standards.ieee.org/ieee/802.11/6246/. Accessed 2026-11-25.
- Aircrack-ng Documentation, "Airodump-ng" — Aircrack-ng project, 1.7.x. https://www.aircrack-ng.org/doku.php?id=airodump-ng. Accessed 2026-11-25.
- Linux Kernel Documentation, "cfg80211 - wireless configuration API" — Linux Kernel Organization, current. https://www.kernel.org/doc/html/latest/networking/cfg80211.html. Accessed 2026-11-25.
- `iw(8)` man page — Linux man-pages project, current. https://man7.org/linux/man-pages/man8/iw.8.html. Accessed 2026-11-25.
- `tshark(1)` man page — Wireshark Foundation, 4.x. https://www.wireshark.org/docs/man-pages/tshark.html. Accessed 2026-11-25.
- Wi-Fi Alliance, "Wi-Fi Channels and Bands" — Wi-Fi Alliance, current. https://www.wi-fi.org/. Accessed 2026-11-25.
