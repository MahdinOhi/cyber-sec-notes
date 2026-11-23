---
title: 5 GHz Band
aliases:
  - 5 GHz Wi-Fi
  - 5GHz WLAN Band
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

# 5 GHz Band

> [!info]+ Key idea
>
> The 5 GHz band provides far more spectrum than 2.4 GHz, enabling wider channels and higher throughput, but it has shorter range and includes channels shared with radar that require Dynamic Frequency Selection. Security configuration must account for both the band's propagation and its regulatory constraints.

---

## 1. Band definition and UNII ranges

Wi-Fi in 5 GHz uses spectrum that regulators group into UNII (Unlicensed National Information Infrastructure) ranges. The exact allocations vary by country, but the frequencies used by Wi-Fi fall roughly between 4.915 and 5.825 GHz.

Channels are numbered from 36 upward. The relationship between channel number and centre frequency is:

```text
frequency (MHz) = 5000 + 5 x channel number
```

For example, channel 36 is 5180 MHz, channel 48 is 5240 MHz, channel 100 is 5500 MHz, and channel 165 is 5825 MHz. This formula makes it easy to convert between channel numbers and frequencies when reading scanner output.

The band is divided into ranges with different rules:

- UNII-1: channels 36, 40, 44, 48 (5180-5240 MHz). No DFS, lower power limits.
- UNII-2 and UNII-2 extended: channels 52-64 and 100-144. Shared with radar; DFS and, in some regions, Transmit Power Control (TPC) are required.
- UNII-3: channels 149, 153, 157, 161, 165 (5745-5825 MHz). No DFS in many countries, higher power allowed.

---

## 2. Channel widths and bonding

Unlike 2.4 GHz, where 20 MHz is the norm, the 5 GHz band supports wide channels:

- 20 MHz: the basic unit, used for maximum channel reuse.
- 40 MHz: two bonded 20 MHz channels.
- 80 MHz: four bonded 20 MHz channels, common in 802.11ac and 802.11ax.
- 160 MHz: eight bonded 20 MHz channels, available in 802.11ac wave 2 and later.

A wide channel increases peak data rate but consumes more spectrum and raises the noise floor, because a wider receiver captures more noise. It also reduces the number of independent networks that can coexist. In dense environments, careful deployment often prefers 40 or 80 MHz over 160 MHz.

Channel bonding uses a primary channel and one or more secondary channels. Management and control frames are transmitted on the primary channel. If the primary is busy, the AP may not be able to use the secondary channels even if they are idle. Understanding this helps interpret performance measurements.

---

## 3. DFS and radar detection

Channels 52-64 and 100-144 are shared with radar systems, including weather radar. Devices using them must implement DFS (Dynamic Frequency Selection): before transmitting, they listen for radar signals; if radar is detected, they must stop using the channel and move to another one.

DFS has three practical consequences:

- A channel availability check delays the first use of a DFS channel, typically by a minute or so.
- Radar detection during operation can force a channel change, interrupting clients.
- Some client devices do not support DFS channels, so an AP on a DFS channel may be invisible to them.

For labs and small offices that do not need the extra channels, using non-DFS channels (36-48 and 149-165) avoids these complications. The channel plan in [[Wireless-Channels]] illustrates this choice.

---

## 4. Standards and capabilities

The 5 GHz band is used by 802.11a, 802.11n, 802.11ac, 802.11ax (Wi-Fi 6), and 802.11be (Wi-Fi 7). It was the first band to use OFDM, in 802.11a. Later amendments added MIMO, wider channels, multi-user transmission, and higher-order modulation.

Because 802.11ac is 5 GHz only, a device that supports only 802.11ac cannot connect on 2.4 GHz. Conversely, many cheap IoT devices are 2.4 GHz only. Most modern laptops and phones are dual-band and use 5 GHz preferentially when signal strength is adequate.

Security capabilities are negotiated per SSID, not per band, but an AP can run different SSIDs on different bands. A common mistake is to configure WPA3 on the 5 GHz SSID and forget the 2.4 GHz SSID, leaving a weaker entry point.

---

## 5. Propagation and coverage

At 5 GHz, wavelengths are shorter than at 2.4 GHz. Signals penetrate walls less well and are absorbed more by furniture and people. A single AP that covers a whole floor at 2.4 GHz may need two or three APs for equivalent 5 GHz coverage.

The benefit is that shorter range means less interference from distant networks and a smaller physical footprint. From a security view, a 5 GHz signal is less likely to be usable from outside the building, which modestly reduces passive exposure. This is a bonus, not a control: encryption remains mandatory.

Higher frequencies also allow smaller antenna arrays, which makes beamforming practical. Beamforming focuses energy toward a client rather than broadcasting in all directions, improving signal quality and further reducing leakage.

---

## 6. Security implications

- Regulatory compliance. Transmit power and DFS rules are enforced by regulators. Setting a wrong country code can make a device operate illegally. Check `iw reg get` on Linux.
- DFS disruption. An AP forced off a DFS channel by radar detection briefly interrupts clients. An attacker who can emulate radar could theoretically trigger channel changes, though this requires specialised equipment. For critical networks, avoid DFS channels.
- Hidden SSIDs and band steering. Neither is a security control. Band steering can be used by an evil twin to push clients onto an attacker-controlled radio.
- Legacy clients. 802.11a-only devices are ancient and may lack modern security. Segment or replace them.
- Wide channels and eavesdropping. Wider channels capture more noise but do not change the fact that all frames are broadcast on the medium. Encryption with CCMP or GCMP is required.

---

## 7. Lab configuration and verification

Configure your own lab AP on 5 GHz using `hostapd`. Channel 36 is a non-DFS choice that avoids radar complications:

```ini
interface=wlan0
driver=nl80211
ssid=Lab-AP-5
hw_mode=a
channel=36
country_code=US
ieee80211w=1
wpa=2
wpa_key_mgmt=WPA-PSK
wpa_passphrase=Lab-Only-Password-123
rsn_pairwise=CCMP
```

Explanation of the band-specific lines:

- `hw_mode=a` selects 5 GHz OFDM operation.
- `channel=36` selects 5180 MHz, a non-DFS channel.
- `country_code=US` sets the regulatory domain so the driver applies the correct power and channel rules. Use your actual country code.

For an 80 MHz channel, you would add `ht_capab=[HT40+]` and `vht_oper_chwidth=1` plus `vht_oper_centr_freq_seg0_idx=42` for a primary channel of 36. These settings are driver-dependent; verify with `iw` rather than assuming.

Start and verify:

```bash
# Purpose: start your lab AP with debug output
sudo hostapd /etc/hostapd/hostapd.conf

# Purpose: confirm the client is on 5 GHz at the expected frequency
iw dev wlan1 link

# Purpose: inspect the 5 GHz band capabilities your NIC reports
iw list | grep -A 60 'Band 2:'
```

`iw dev wlan1 link` should show a frequency of 5180 MHz for channel 36. If the client connects at 2437 MHz instead, the SSID you selected is the 2.4 GHz one; check your SSID naming.

Useful Wireshark filter on your own capture:

```text
wlan.fc.type_subtype==0x08 && radiotap.channel.freq >= 4900 && radiotap.channel.freq <= 5900
```

This selects beacon frames captured in the 5 GHz range.

---

## 8. Summary

The 5 GHz band offers many channels, wide channel bonding, and high throughput, with shorter range than 2.4 GHz. Channels 36-48 and 149-165 avoid DFS; channels 52-64 and 100-144 require radar detection. Configure the correct regulatory domain, verify the actual frequency with `iw`, and apply the same strong security suite to every band and SSID.

---

## References

- [IEEE Std 802.11-2020: Wireless LAN Medium Access Control (MAC) and Physical Layer (PHY) Specifications](https://standards.ieee.org/ieee/802.11/7009/) — IEEE, 2021. Accessed 2026-11-23.
- [hostapd.conf configuration file documentation](https://w1.fi/cgit/hostap/plain/hostapd/hostapd.conf) — hostap project, current. Accessed 2026-11-23.
- [Linux kernel documentation: iw](https://git.kernel.org/pub/scm/linux/kernel/git/jberg/iw.git) — Linux Kernel, current. Accessed 2026-11-23.
- [FCC: Unlicensed National Information Infrastructure (U-NII) devices](https://www.fcc.gov/general/unlicensed-national-information-infrastructure-u-nii-devices) — FCC, current. Accessed 2026-11-23.
- [NIST SP 800-153: Guidelines to Protect Wireless Local Area Networks (WLANs)](https://doi.org/10.6028/NIST.SP.800-153) — NIST, 2014. Accessed 2026-11-23.
