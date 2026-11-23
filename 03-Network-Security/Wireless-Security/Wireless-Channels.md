---
title: Wireless Channels
aliases:
  - Wi-Fi Channels
  - 802.11 Channels
tags:
  - network-security
  - wireless
  - radio
  - spectrum
type: concept
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# Wireless Channels

> [!info]+ Key idea
>
> A channel is a specific slice of radio spectrum that a wireless network uses. Choosing channels well reduces interference and improves reliability; choosing them badly can make a network unusable. Channels are also regulated by national authorities, so available channels depend on the device's regulatory domain.

---

## 1. What a channel is

A frequency band is a continuous range of radio frequencies. A channel is a smaller, defined portion of that band, centred on a particular frequency, with a specified width. A transmitter confines its signal to the channel; a receiver tunes to the same channel to listen.

Wi-Fi channels are numbered by convention, and the numbering is defined per band. Channel 6 in the 2.4 GHz band is not the same as channel 6 in the 6 GHz band. The channel centre frequency in MHz is what matters technically.

Three properties describe a channel plan:

- Centre frequency: the middle frequency of the channel.
- Channel width: the bandwidth, commonly 20, 40, 80, or 160 MHz in Wi-Fi. Wider channels carry more data but occupy more spectrum and are more likely to overlap other networks.
- Regulatory limits: which channels may be used and at what transmit power, set by national regulators such as the FCC in the United States or ETSI in Europe.

---

## 2. The 2.4 GHz channel plan

The 2.4 GHz band contains 14 channels numbered 1 to 14, spaced 5 MHz apart. In most of the world, channels 1 to 13 are available; channel 14 is permitted only in Japan and with restrictions. Each classic 20 MHz channel occupies about 20 MHz of spectrum, which is roughly five channel numbers wide.

The centre frequency is calculated as:

```text
Channel 1  = 2412 MHz
Channel n  = 2412 + 5 x (n - 1) MHz   for n = 1 to 13
Channel 14 = 2484 MHz
```

Because channels are 5 MHz apart but 20 MHz wide, most channels overlap. Only a few sets are non-overlapping:

- Channels 1, 6, and 11 are the standard non-overlapping set used in most deployments.
- Channels 1, 5, 9, and 13 are also non-overlapping and are used in some regions and dense deployments.

> [!important]+ Why 1, 6, and 11 matter
>
> If three neighbouring APs use channels 1, 2, and 3, their signals overlap heavily and each AP sees the others as noise. Using 1, 6, and 11 lets three APs operate side by side with minimal interference. This is a planning decision, not a security feature, but poor channel planning increases packet loss and can look like an attack in logs.

The 2.4 GHz band is crowded. Besides Wi-Fi, it is shared with Bluetooth, microwave ovens, cordless phones, and baby monitors. This makes interference investigation a regular task. See [[2.4-GHz-Band]].

---

## 3. The 5 GHz channel plan

The 5 GHz band offers many more channels and supports wider channel widths. Channels are numbered from 36 upward. Common centre frequencies include:

| Channel | Centre frequency | Notes |
|---|---|---|
| 36 | 5180 MHz | Non-DFS, 20 MHz |
| 40 | 5200 MHz | Non-DFS |
| 44 | 5220 MHz | Non-DFS |
| 48 | 5240 MHz | Non-DFS |
| 52-64 | 5260-5320 MHz | DFS channels |
| 100-144 | 5500-5720 MHz | DFS channels |
| 149 | 5745 MHz | Non-DFS |
| 153-161 | 5765-5805 MHz | Non-DFS |
| 165 | 5825 MHz | Non-DFS |

DFS stands for Dynamic Frequency Selection, a mechanism that requires a device to detect radar signals (such as weather radar) and vacate the channel if radar is detected. This adds a delay when a channel is first used and can cause disruptive channel changes. For this reason, many small deployments prefer non-DFS channels. Regulatory rules for DFS vary by country.

Wider channels are formed by bonding adjacent 20 MHz channels. An 80 MHz channel, for example, combines four 20 MHz channels. In an 80 MHz configuration, the primary channel carries management and control traffic, while secondary channels add capacity. Channel planning must account for the fact that a wide channel overlaps several 20 MHz networks.

See [[5-GHz-Band]] for band details and [[6-GHz-Band]] for the newest band.

---

## 4. Interference concepts

Two distinct problems are often confused.

- Co-channel interference: two APs use the same channel. They share the medium using CSMA/CA, so they take turns. This reduces throughput but is predictable and is the normal state in dense areas.
- Adjacent-channel interference: two APs use overlapping but different channels, such as 1 and 3 in the 2.4 GHz band. Their signals bleed into each other's receivers, causing corruption and retransmissions. This is worse than co-channel interference and is what proper channel planning avoids.

Non-Wi-Fi interference is a third category. A microwave oven, for example, produces broadband noise in the 2.4 GHz band. Spectrum analysis, not a Wi-Fi scan, is needed to identify it.

From a security perspective, interference matters because it can be weaponised. A jammer transmits noise or forged frames to deny service. Defending against deliberate jamming is hard; the first step is distinguishing it from ordinary interference using channel surveys and spectrum analysis. See [[Wireless-Denial-of-Service]].

---

## 5. Regulatory domains

Wi-Fi devices must obey the rules of the country they operate in. The regulatory domain controls available channels and maximum transmit power. Linux stores this in the `cfg80211` subsystem.

```bash
# Purpose: show the current regulatory domain and the rules for each band
iw reg get

# Purpose: set the regulatory domain to a chosen country code (example: US)
sudo iw reg set US
```

`iw reg get` prints lines such as `country US` followed by frequency ranges with power limits and flags like `DFS` or `NO-OFDM`. Setting the wrong regulatory domain can be illegal and can prevent a device from using channels that are legal where you are. Use your actual country code.

> [!note]+ Lab only
>
> Do not change the regulatory domain to unlock channels or increase power beyond what is legal in your location. The commands above are shown so you can inspect and correct your own device's setting, not to bypass regulations.

---

## 6. Inspecting channels in a lab

These commands observe your own radio and the radios you are authorised to test.

```bash
# Purpose: list every channel your NIC supports, per band, with flags such as DFS
iw list

# Purpose: show channel utilisation, noise floor, and transmit time for your current channel
iw dev wlan0 survey dump

# Purpose: show the channel and frequency your client is currently using
iw dev wlan0 link

# Purpose: deprecated alternative for listing channels (from wireless-tools)
iwlist wlan0 channel
```

`iw dev wlan0 survey dump` is especially useful. It reports each surveyed channel with a `channel active time`, `channel busy time`, and `noise` value. High busy time on your own channel indicates congestion. It also shows `in use` for the channel your device is currently on.

`iwlist` is deprecated; prefer `iw`. If you see it in older documentation, the modern equivalents are `iw list`, `iw dev wlan0 scan`, and `iw dev wlan0 survey dump`.

Setting a channel on your own AP with `hostapd` is done with the `channel=` line in `hostapd.conf`, as shown in [[Wireless-Access-Points]]. For a client, changing channel is not a normal operation; the client follows the AP.

In Wireshark, the channel of a captured frame can be inspected with:

```text
radiotap.channel.freq == 2437     # frames captured on channel 6 (2437 MHz)
wlan.fc.type_subtype==0x08        # beacons, whose DS Parameter Set element gives the channel
```

A radiotap header is added by many capture devices and contains radio metadata such as frequency and signal strength. It is not part of the 802.11 frame itself.

---

## 7. Channel planning example

Consider a lab with three APs in one building using the 2.4 GHz band:

1. AP 1 on channel 1.
2. AP 2 on channel 6.
3. AP 3 on channel 11.

Adjacent APs therefore use non-overlapping channels. If a fourth AP is added, it must reuse one of the three channels, ideally placing the greatest physical distance between APs on the same channel. In the 5 GHz band, the same lab would assign non-overlapping 20 or 40 MHz blocks from the non-DFS range, for example channels 36, 44, 52, and 149, avoiding radar channels if DFS behaviour is not desired.

The plan should be documented, because a later change to one AP can silently reintroduce adjacent-channel interference. Controller-based systems automate this with radio resource management, but the underlying principle is unchanged.

---

## 8. Summary

Wi-Fi divides frequency bands into numbered channels with defined centre frequencies and widths. The 2.4 GHz band uses channels 1-13 (14 in Japan) with 1, 6, and 11 as the standard non-overlapping set. The 5 GHz band offers more channels, wider widths, and DFS restrictions. Good channel planning avoids adjacent-channel overlap, respects regulatory limits, and is verified with `iw` tools such as `iw list`, `iw reg get`, and `iw dev wlan0 survey dump`.

---

## References

- [IEEE Std 802.11-2020: Wireless LAN Medium Access Control (MAC) and Physical Layer (PHY) Specifications](https://standards.ieee.org/ieee/802.11/7009/) — IEEE, 2021. Accessed 2026-11-23.
- [NIST SP 800-153: Guidelines to Protect Wireless Local Area Networks (WLANs)](https://doi.org/10.6028/NIST.SP.800-153) — NIST, 2014. Accessed 2026-11-23.
- [Linux kernel documentation: iw](https://git.kernel.org/pub/scm/linux/kernel/git/jberg/iw.git) — Linux Kernel, current. Accessed 2026-11-23.
- [Wireshark display filter reference: radiotap](https://www.wireshark.org/docs/dfref/r/radiotap.html) — Wireshark, current. Accessed 2026-11-23.
- [Wi-Fi Alliance: Wi-Fi frequency bands and channels](https://www.wi-fi.org/knowledge-center) — Wi-Fi Alliance, current. Accessed 2026-11-23.
