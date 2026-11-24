---
title: Wireless Frequency Bands on Linux
aliases:
  - WiFi Frequency Bands
  - 802.11 Bands Linux
tags:
  - wireless
  - spectrum
  - bands
  - linux
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Wireless Frequency Bands on Linux

> [!info]+ Key idea
>
> WiFi operates mainly in the 2.4 GHz, 5 GHz, and 6 GHz bands, each with different channels, ranges, and security-relevant properties. Knowing which band a device uses determines what you can observe and how you must configure a capture adapter.

## 1. Fundamentals: what a frequency band is

A frequency band is a continuous range of radio frequencies allocated for a particular use. WiFi devices operate in bands defined by regulators and by the IEEE 802.11 standard. The three bands used by modern WiFi are 2.4 GHz, 5 GHz, and 6 GHz. Older equipment also used a 60 GHz band under 802.11ad, but it is uncommon and is outside the scope of this series.

A band is not the same as a channel. The band is the broad range, and channels are smaller slices inside it, as explained in [[Channels-Linux]]. The band determines general properties. Lower frequencies travel farther and penetrate walls better, so the 2.4 GHz band has the longest range. Higher frequencies offer more spectrum and less congestion but shorter range, so 5 GHz and 6 GHz are faster in clean conditions but need more access points to cover a building.

The band matters in security work for three reasons. First, a wireless adapter can only capture on bands its hardware supports, so band support determines what you can observe. Second, band choice affects interference and therefore the reliability of a capture. Third, some security features, notably WPA3, are more available on newer bands and equipment. The band-specific notes are [[2.4-GHz-Linux]], [[5-GHz-Linux]], and [[6-GHz-Linux]].

> [!warning]+ Authorized lab only
>
> Operate only on bands and channels allowed in your region and only on equipment you own. Keep transmit power low and ensure the lab signal does not reach third-party networks.

## 2. A brief history of band use

The original 802.11 standard used the 2.4 GHz band and achieved 1 or 2 megabits per second. The 802.11b and 802.11g amendments improved speed in the same band. Because the 2.4 GHz band is also used by Bluetooth, microwaves, and many household devices, it became crowded. The 802.11a amendment introduced operation in the 5 GHz band, which was less crowded but initially saw slower adoption because equipment was more expensive.

The 802.11n amendment supported both 2.4 GHz and 5 GHz, and 802.11ac focused on 5 GHz. With most devices crowded onto 2.4 GHz and parts of 5 GHz, regulators opened the 6 GHz band for WiFi, which the WiFi Alliance marketed as WiFi 6E. The 6 GHz band is large and initially clean, but it requires newer hardware and has stricter power rules in some regions. Understanding this history explains why an access point can offer several networks on different bands and why a client might move between them.

The IEEE amendments are described more fully in [[IEEE-802.11-Linux]]. The important point here is that band choice is a design decision with performance and security consequences, not merely a setting. A home router from the last decade may support only 2.4 GHz, while a current one is usually dual-band or tri-band. This generational difference is why a lab built from mixed equipment can behave unexpectedly, and why the first practical step is always to list what the hardware actually supports.

## 3. Technical internals: band representation in Linux

Linux exposes band information through `cfg80211` and `iw`. The `iw list` command prints one or more band sections, each listing frequencies, channels, and supported modes. The `iw reg get` command shows the regulatory domain and the rules applied to each band. A monitor-mode interface is tuned to one channel in one band at a time, so band choice is effectively part of channel selection.

The table below summarises the three main bands. Values are typical for many regions; always check your local regulator and the `iw list` output for your hardware.

| Band | Approximate frequencies | Common channel width | Typical range | Notes |
|---|---|---|---|---|
| 2.4 GHz | 2401 to 2495 MHz | 20 MHz | Longest | Crowded, non-overlapping channels 1, 6, 11 |
| 5 GHz | 5160 to 5895 MHz | 20, 40, 80, 160 MHz | Medium | Many channels, some subject to radar rules |
| 6 GHz | 5925 to 7125 MHz | 20 to 320 MHz | Shortest | Large spectrum, newer hardware required |

The exact frequency ranges depend on the region and on which parts of the band are allocated to WiFi. In the 6 GHz band, some countries allow only a subset of channels for standard-power access points. A device can be physically capable but legally restricted, and Linux enforces this through the regulatory domain. Do not override it manually.

Each band also has a set of modulation and coding schemes. Older schemes such as DSSS and OFDM use simple modulation, while newer ones use higher-order modulation and multiple antennas. Higher-order modulation packs more bits into each signal but requires a cleaner channel, which is why range drops at high data rates. For an auditor, the data rate visible in radiotap metadata is a clue to band and distance, as described in [[Packet-Capture-Wireless]].

### 3.1 Regulatory domains

The regulatory domain is a country code that selects a set of rules. It affects which channels are available and the maximum transmit power. Linux may derive it from the access point's country information element, from a user setting, or from the driver default. An incorrect domain can make channels appear unavailable or, worse, allow transmission that violates local rules. Always verify the domain for a lab and follow the law of the location. The `iw reg get` command displays it.

### 3.2 Band identification in a capture

Radiotap headers added by the capture driver include the channel frequency, which tells you the band. Wireshark displays this as the radiotap channel field. If you capture on 2.4 GHz, you will not see 5 GHz traffic even if the same physical access point is broadcasting there. Many modern access points are dual-band and send separate beacons on separate radios, each with its own BSSID. Survey both bands if you need a complete picture of a lab network, as described in [[BSSID-and-Client-Analysis]].

## 4. Practical: inspecting bands on Linux

The following commands reveal which bands and frequencies your hardware supports. Run them before planning any capture.

```bash
# List bands, frequencies, and interface modes supported by the adapter
iw list

# Show the regulatory domain and per-band rules
iw reg get

# Show the band and frequency of the current connection
iw dev wlan0 link
```

In the output of `iw list`, look for the Band section, then the Frequencies list. A device that supports 5 GHz and 6 GHz will show multiple band sections. Interface modes such as monitor and AP are also listed; band support and mode support are separate capabilities, as discussed in [[Driver-Compatibility]].

To capture on a specific band, tune the monitor interface to a channel in that band:

```bash
# Put the interface into monitor mode and select a 5 GHz channel
sudo airmon-ng start wlan0
sudo iw dev wlan0mon set channel 36
```

Channel 36 is in the 5 GHz band. Confirm with `iw dev wlan0mon info`, which reports the frequency. If the command fails, the band may not be supported or may be disabled by the regulatory domain.

```bash
# Show the frequency of beacons in a saved capture
tshark -r lab_capture-01.cap -Y 'wlan.fc.type_subtype == 8' \
  -T fields -e radiotap.channel.freq | sort | uniq -c
```

This reports the radio frequency from the radiotap header for each beacon, letting you confirm which band was captured. If the field is absent, the capture driver did not include radiotap headers, which is a capture quality issue discussed in [[Packet-Capture-Wireless]].

> [!tip]+ Dual-band access points
>
> If your lab access point is dual-band, it has at least two BSSIDs, one per radio. Record both. A client may connect on 5 GHz while your capture interface listens on 2.4 GHz, which would make the client appear absent.

## 5. Security analysis: band choice as a factor

Band choice affects security in indirect but real ways. The 2.4 GHz band is crowded, so interference is more likely, and a denial-of-service attacker can more easily disrupt a network by occupying the shared spectrum. The 5 GHz and 6 GHz bands are cleaner but have shorter range, which naturally limits how far an attacker can be while still transmitting effectively. This is a physical security benefit, not a cryptographic one.

WPA3 is more widely deployed on newer 6 GHz capable equipment, and some features, such as the requirement for protected management frames, are mandatory in certain bands under WiFi Alliance certification. This makes newer bands attractive from a security standpoint, provided the client devices support them. A mixed network that supports legacy 2.4 GHz clients may be pulled down to weaker security by those clients, a point covered in [[Wireless-Defense-Linux]].

Band steering is a technique where an access point encourages clients to use 5 GHz or 6 GHz by delaying responses on 2.4 GHz. It improves performance but can be misconfigured, causing clients to connect to a weaker band. From a security perspective, the important thing is that security settings should be consistent across bands. If the 2.4 GHz network uses WPA2 and the 5 GHz network uses WPA3, a client on the wrong band gets weaker protection.

Detection of band-related abuse includes watching for unexpected transmitters in each band and for clients that move between bands unexpectedly. A rogue access point in the 6 GHz band may be missed if your monitoring equipment only supports 2.4 GHz and 5 GHz. Monitoring coverage is therefore a hardware planning decision, discussed in [[Wireless-Monitoring]].

## 6. Advanced: spectrum analysis and 6 GHz considerations

A spectrum analyser measures energy across a range of frequencies, independent of the WiFi protocol. It can detect non-WiFi interference such as a microwave oven or a wireless camera, which a protocol analyser like Wireshark cannot identify because those devices do not send 802.11 frames. For a lab, a simple spectrum analyser is optional, but understanding the distinction is important: Wireshark shows valid frames, while a spectrum analyser shows raw energy.

The 6 GHz band introduces new terminology. Access points are classified by power, with standard-power and low-power indoor categories in some regions. The rules affect how much spectrum a device may use and whether automatic frequency coordination is needed. These details are regulatory and can change, so consult the current rules for your region rather than relying on a note. This series does not assume any specific 6 GHz allocation beyond what `iw list` reports on your hardware.

Automation across bands is possible. A script can iterate over the channels reported by `iw list`, tune the interface, and capture a short sample on each, building a picture of band usage. Channel hopping is covered in [[Channels-Linux]] and [[Wireless-Channel-Selection]]. Keep each sample long enough to catch beacons, which are typically sent every hundred milliseconds, and record the frequency with each sample.

For high-density environments, the engineering choice is usually to use 5 GHz and 6 GHz with narrower channels and more access points rather than a single powerful 2.4 GHz transmitter. This improves capacity and reduces interference. It also means more BSSIDs to monitor, which increases the importance of a good baseline as described in [[BSSID]].

## 7. Worked lab scenario

Run `iw list` on your capture adapter and record which bands it supports. If it supports 2.4 GHz and 5 GHz, configure your lab access point on one band, then survey with airodump-ng and tune the capture interface to a channel in that band. Confirm with `iw dev wlan0mon info` and with the radiotap frequency in tshark. Then switch the access point to the other band and repeat, noting that the previous channel no longer shows the network. This exercise makes band support concrete and prevents a common troubleshooting error. Keep power low and confirm that no third-party network is affected.

## 8. Why band choice affects the capture workflow

The band determines not only what you can hear, but how you should plan the whole capture. On 2.4 GHz, the small number of non-overlapping channels makes a survey quick, but the crowd of networks means a long capture contains a great deal of irrelevant traffic. Filtering by BSSID becomes essential. On 5 GHz, the larger number of channels and the possibility of wide channels mean a survey takes longer, and a network using an eighty megahertz channel requires the capture interface to cover that whole width. On 6 GHz, hardware support and regulatory restrictions may limit what a given adapter can do at all.

A useful planning habit is to write down four values before capturing: the band, the channel, the channel width, and the BSSID of the lab access point. Verify each with `iw list`, `iw reg get`, and a short airodump-ng survey. If any value differs from what you expect, resolve the difference before starting a long capture. Most failed handshake captures are caused by a wrong channel, a wrong band, or a client that is associated to a different radio of a dual-band access point. This checklist is expanded in [[Capture-Quality]] and [[Wireless-Channel-Selection]].

Another consequence concerns detection coverage. A monitoring system that listens only on 2.4 GHz will be blind to an evil twin operating in 5 GHz or 6 GHz. In an enterprise, sensors are placed to cover all bands used by the organisation. In a lab, a single adapter may be enough, but you should know which bands it covers and state that limit in your notes. An honest limitation is better than an unstated assumption.

## 9. Common mistakes

A common mistake is assuming band support follows the WiFi generation label. An older adapter may support 5 GHz, and a newer one may lack 6 GHz. Always check `iw list`.

Another mistake is treating band and channel as interchangeable. The band is broad, and the channel is a slice inside it.

A third mistake is capturing on 2.4 GHz while a dual-band client uses 5 GHz. Record both BSSIDs and confirm which band the client is on before drawing conclusions. A dual-band access point normally presents one BSSID per radio, so two networks with the same name can be operating on two different bands at once.

## References

- IEEE Standard for Information Technology, "Part 11: Wireless LAN Medium Access Control (MAC) and Physical Layer (PHY) Specifications," IEEE 802.11-2020. https://standards.ieee.org/ieee/802.11/6246/. Accessed 2026-11-25.
- Linux Kernel Documentation, "cfg80211 - wireless configuration API" — Linux Kernel Organization, current. https://www.kernel.org/doc/html/latest/networking/cfg80211.html. Accessed 2026-11-25.
- `iw(8)` man page — Linux man-pages project, current. https://man7.org/linux/man-pages/man8/iw.8.html. Accessed 2026-11-25.
- Aircrack-ng Documentation, "Airodump-ng" — Aircrack-ng project, 1.7.x. https://www.aircrack-ng.org/doku.php?id=airodump-ng. Accessed 2026-11-25.
- Wireshark Documentation, "Radiotap" dissector reference — Wireshark Foundation, 4.x. https://www.wireshark.org/docs/dfref/r/radiotap.html. Accessed 2026-11-25.
- Wi-Fi Alliance, "Wi-Fi 6E" — Wi-Fi Alliance, current. https://www.wi-fi.org/discover-wi-fi/wi-fi-certified-6. Accessed 2026-11-25.
