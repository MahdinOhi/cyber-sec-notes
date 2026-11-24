---
title: 5 GHz Band on Linux
aliases:
  - 5 GHz WiFi
  - 802.11 5 GHz
tags:
  - wireless
  - spectrum
  - 5ghz
  - linux
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# 5 GHz Band on Linux

> [!info]+ Key idea
>
> The 5 GHz band offers many more channels and wider channel widths than 2.4 GHz, with shorter range and some radar-related restrictions. Capturing it requires an adapter that supports the band and the chosen channel.

## 1. Fundamentals: the 5 GHz band

The 5 GHz band covers a broad range of frequencies roughly from 5160 to 5895 megahertz, with the exact allocation varying by region. It was introduced by the 802.11a amendment and later became the main band for high-throughput 802.11n and 802.11ac networks. Its advantages are a large number of channels and the ability to use wide channels of forty, eighty, or one hundred and sixty megahertz. Its disadvantage is shorter range: higher frequencies attenuate more quickly and penetrate walls less well than 2.4 GHz, so more access points are often needed to cover the same building.

Because the band is large, a 5 GHz network is less likely to suffer from neighbouring WiFi interference than a 2.4 GHz one. This makes it attractive for performance and, indirectly, for security, because a weaker signal outside the intended area reduces the distance from which an attacker can operate. This is a physical benefit only; it does not replace encryption. The general band comparison is in [[Frequency-Bands-Linux]].

Most modern access points are dual-band, meaning they run one radio in 2.4 GHz and another in 5 GHz. Each radio has its own BSSID, even when both advertise the same network name. A client may connect to either band, so an auditor must know which band a client is using before capturing. The BSSID concept is explained in [[BSSID]].

> [!warning]+ Authorized lab only
>
> Operate only on an owned access point and follow local rules for channels and power. Some 5 GHz channels are reserved for radar systems, so obey the regulatory domain and do not override it.

## 2. History and adoption

The 802.11a amendment defined 5 GHz operation with OFDM at up to 54 megabits per second. It arrived at about the same time as 802.11b but was slower to adopt because 5 GHz components were more expensive and the band was less familiar. 802.11g later brought OFDM to 2.4 GHz, giving similar speeds with better compatibility, which slowed 5 GHz adoption further.

Adoption accelerated with 802.11n, which could use either band, and especially with 802.11ac, which was 5 GHz only. The demand for higher throughput in homes and enterprises pushed most new devices to 5 GHz. As the band filled, regulators opened 6 GHz, described in [[6-GHz-Linux]]. The history matters because a lab may include old 5 GHz equipment that supports only narrow channels and older security, which can affect both capture and defense. The security generations are covered in [[WEP-Linux]] through [[WPA3-Linux]].

## 3. Technical internals: channels, widths, and DFS

5 GHz channel numbers are multiples of four, such as 36, 40, 44, 48, 52, and so on. Each number maps to a centre frequency in steps of five megahertz. Channels are grouped into blocks, and wide channels are formed by bonding adjacent twenty megahertz channels. An eighty megahertz channel, for example, uses four adjacent twenty megahertz channels. A capture interface must be tuned so that its receive bandwidth covers the whole occupied width, otherwise part of the traffic is missed.

Some channels in the 5 GHz band are shared with radar systems. Devices using these channels must perform Dynamic Frequency Selection, shortened to DFS, which means listening for radar and leaving the channel if it is detected. A DFS event can cause an access point to change channel without warning. In a lab, choose non-DFS channels where possible so that the channel stays stable. If the channel changes during an exercise, check for a DFS event before suspecting an attack.

Transmit power rules in the band are more complex than in 2.4 GHz and vary by region and by channel group. Linux enforces them through the regulatory domain in `cfg80211`. The `iw reg get` command displays the current rules. Setting a permissive domain to gain channels or power is irresponsible and may be illegal. See [[Channels-Linux]] for the general treatment.

### 3.1 Channel numbering and bonding

A beacon advertises a primary channel in the DS Parameter Set element. Additional information elements describe wider channel operation and the location of secondary channels. In a capture, the radiotap header reports the frequency and sometimes the channel width. Reading both the beacon element and the radiotap metadata gives a complete picture. If they disagree, verify whether the access point changed channel during the capture, which could be a DFS event.

### 3.2 Data rates and modulation

5 GHz networks support a wide range of data rates. Older OFDM rates range from 6 to 54 megabits per second, while newer schemes with 802.11n and 802.11ac reach much higher rates using multiple antennas and higher-order modulation. Higher rates require a cleaner signal and shorter distance. In a capture, the data rate in radiotap metadata is a clue to the distance and quality of the link. Management frames are still sent at a basic rate, so beacons remain readable at longer range than data frames.

## 4. Practical: capturing in the 5 GHz band

The commands below inspect 5 GHz support and capture on a fixed channel. They assume an interface named wlan0 and a lab access point on channel 36.

```bash
# List the 5 GHz band section from the capability report
iw list | grep -A 60 'Band 2'

# Show regulatory rules for the band
iw reg get

# Put the adapter into monitor mode and select channel 36
sudo airmon-ng start wlan0
sudo iw dev wlan0mon set channel 36

# Confirm the tuned frequency
iw dev wlan0mon info
```

Channel 36 is centred near 5180 MHz and is usually a non-DFS channel in many regions, but confirm with `iw list` for your hardware and domain. The `iw dev wlan0mon info` command should report the corresponding frequency. If the command fails with an error, the band may not be supported or the channel may be blocked by the regulatory domain.

A short survey of the band:

```bash
# Survey all bands briefly
sudo timeout 25 airodump-ng wlan0mon
```

Airodump-ng hops across channels and bands that the adapter supports. Note the channel and BSSID of your lab network, then lock the capture to its channel. If your access point is dual-band, record the 5 GHz BSSID separately from the 2.4 GHz one.

```bash
# Report the frequencies seen in beacon frames
tshark -r lab_capture-01.cap -Y 'wlan.fc.type_subtype == 8' \
  -T fields -e radiotap.channel.freq | sort | uniq -c
```

This confirms the band from the radiotap header. Frequencies above 5000 MHz indicate 5 GHz. If the field is missing, the capture driver did not provide radiotap headers, which limits analysis, as described in [[Packet-Capture-Wireless]].

> [!tip]+ Non-DFS for labs
>
> Choose a non-DFS channel such as 36, 40, 44, or 48 for a predictable lab. This avoids a channel change caused by radar detection during an exercise.

## 5. Security analysis: range, DFS, and multi-band clients

The shorter range of 5 GHz is a useful physical control. Because the signal attenuates faster, a lab access point at low power is less likely to reach outside the intended area. This reduces the opportunity for passive capture by someone outside, but it does not eliminate it, and it does not replace encryption. The defense program in [[Wireless-Defense-Linux]] combines physical containment with cryptographic protection.

DFS channel changes can be mistaken for attacks. If a capture suddenly shows no beacons from your access point, check whether it moved to another channel before concluding that it was jammed. Review the regulatory settings and the access point logs. This kind of false positive is common and is a reason to document baseline behaviour carefully in [[Wireless-Monitoring]].

Multi-band clients create another analysis trap. A device may associate on 5 GHz while your capture interface listens on 2.4 GHz, making it appear absent. Because each band has a different BSSID, the client will be listed under a network you did not expect. Always confirm which BSSID a client is associated with by reading its data frames, and capture the band that carries them. The client analysis workflow is in [[BSSID-and-Client-Analysis]].

WPA3 support is more common on 5 GHz capable equipment, and some certification programmes require stronger settings on newer bands. A dual-band network should use the same security suite on both bands so that roaming does not move a client to a weaker configuration. Inconsistent settings are a configuration error with security consequences, discussed in [[Wireless-Defense-Linux]].

## 6. Advanced: wide channels and capture coverage

Capturing a wide channel requires care. If an access point uses an eighty megahertz channel, the interface must be tuned so that its receive path covers that entire width. Some adapters support this, others do not. If the adapter only listens to a twenty megahertz slice, frames on the rest of the channel are missed and the capture will look incomplete. Verify the reported channel width with `iw dev wlan0mon info` and compare it with the access point configuration.

Wide channels also increase the chance of overlapping another network. In a dense area, an eighty megahertz channel may span several other access points. This increases noise and retries. For a lab, a narrow channel is more predictable and produces cleaner captures. You can explore wide channels later as an advanced performance topic, but keep the first handshake exercises simple.

For automation, a script can parse `iw list` to extract supported 5 GHz channels and filter out those flagged as DFS. This produces a safe candidate list for lab work. Validate each value and confirm with `iw reg get` before tuning hardware. Never attempt to bypass DFS or power restrictions in software; the rules exist to protect other services.

Analysis of 5 GHz captures benefits from normalising by channel width. A capture on an eighty megahertz channel covers four times the spectrum of a twenty megahertz capture, so raw frame counts are not comparable. Filter by BSSID and by time window when comparing networks. This principle is part of [[Capture-Quality]].

## 7. Worked lab scenario

Configure a lab access point on channel 36 with a twenty megahertz width and low power. Confirm that your capture adapter lists channel 36 in `iw list` and that the regulatory domain permits it. Tune the monitor interface to channel 36 and capture beacons, verifying the frequency in the radiotap header and the channel in the beacon element. Associate one client and capture its data frames, confirming that the BSSID matches the 5 GHz radio. Then, if the access point is dual-band, switch the client to the 2.4 GHz radio and observe the change of BSSID. Record each observation with the command used. Do not invent output; record only what your hardware actually reports.

## 8. A channel plan example

A concrete 5 GHz channel plan helps make the theory practical. Suppose a lab has two access points. Assign one to channel 36 and the other to channel 44, both with twenty megahertz width and low power. Because these channels are separated by forty megahertz, their twenty megahertz occupancies do not overlap, so the two radios can operate side by side without contending with each other. Record the assignment in a small table with the BSSID of each access point. A later survey should show exactly two 5 GHz BSSIDs on the expected channels.

If wider channels are needed, the plan must account for the extra spectrum. An eighty megahertz channel on channel 42 occupies the block from 36 through 48, which would overlap both of the earlier access points. A single eighty megahertz radio therefore replaces several narrow ones. This trade-off between width and the number of independent networks is central to 5 GHz design. In a lab, narrow channels make analysis simpler, so start there and widen only when you have a reason.

Verification matters more than the plan itself. After configuring the channels, use `iw dev wlan0mon info` on the capture interface and the DS Parameter Set in beacons to confirm the actual channel. If the access point changed channel because of DFS, the observation will not match the plan. Update the record with what you observed, not what you intended. This discipline of comparing intent with observation is the basis of good network documentation and of the baseline used in [[Wireless-Monitoring]].

## 9. Regulatory variation across regions

The 5 GHz band is regulated differently in different countries. Some channels that are available in one region are restricted in another, and the allowed transmit power can differ between channel groups. A device sold in one market may be configured by its regulatory domain to avoid channels that are legal elsewhere. Linux applies these rules through `cfg80211`, and `iw reg get` reports the active domain. A lab moved between regions must be rechecked, because a configuration that was valid in one place may not be valid in another.

This variation has a security dimension. An access point that is forced to change channels because of a regulatory limit can appear to behave oddly to a monitoring system. A baseline built in one region should not be reused in another without revalidation. Similarly, a client that roams between regions may select different channels. These are operational details, but they matter when interpreting a capture and when deciding whether an observation is suspicious.

Never bypass regulatory controls by setting an incorrect domain. The rules protect radar systems and other services, and overriding them can interfere with critical infrastructure. If a channel you need is not available, choose another supported channel for the lab rather than forcing the hardware. The capture workflow in [[Wireless-Channel-Selection]] assumes you work within the rules.

## 10. Common mistakes

A common mistake is assuming a 5 GHz capture adapter also supports 6 GHz. Band support varies by hardware, so check `iw list` explicitly.

Another mistake is choosing a DFS channel for a lab and then misreading a channel change as an attack.

A third mistake is forgetting that a dual-band access point has two BSSIDs, which can make a client appear on the wrong network if you filter by name only.

## References

- IEEE Standard for Information Technology, "Part 11: Wireless LAN Medium Access Control (MAC) and Physical Layer (PHY) Specifications," IEEE 802.11-2020. https://standards.ieee.org/ieee/802.11/6246/. Accessed 2026-11-25.
- Linux Kernel Documentation, "cfg80211 - wireless configuration API" — Linux Kernel Organization, current. https://www.kernel.org/doc/html/latest/networking/cfg80211.html. Accessed 2026-11-25.
- `iw(8)` man page — Linux man-pages project, current. https://man7.org/linux/man-pages/man8/iw.8.html. Accessed 2026-11-25.
- Aircrack-ng Documentation, "Airodump-ng" — Aircrack-ng project, 1.7.x. https://www.aircrack-ng.org/doku.php?id=airodump-ng. Accessed 2026-11-25.
- Wireshark Documentation, "Radiotap" dissector reference — Wireshark Foundation, 4.x. https://www.wireshark.org/docs/dfref/r/radiotap.html. Accessed 2026-11-25.
- Wi-Fi Alliance, "Wi-Fi CERTIFIED ac" — Wi-Fi Alliance, current. https://www.wi-fi.org/discover-wi-fi/wi-fi-certified-ac. Accessed 2026-11-25.
