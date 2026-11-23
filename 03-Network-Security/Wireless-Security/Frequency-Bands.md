---
title: Frequency Bands
aliases:
  - Wi-Fi Frequency Bands
  - WLAN Bands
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

# Frequency Bands

> [!info]+ Key idea
>
> Wi-Fi operates in several frequency bands: mainly 2.4 GHz, 5 GHz, and increasingly 6 GHz. Lower frequencies travel farther and penetrate walls better; higher frequencies offer more spectrum and higher speeds but shorter range. Understanding the trade-off explains both coverage problems and security design choices.

---

## 1. Radio spectrum and regulation

Radio communication uses a portion of the electromagnetic spectrum. Regulators such as the FCC (United States), ETSI (Europe), and national authorities allocate parts of that spectrum for specific uses. Wi-Fi uses bands that are available for unlicensed or licence-exempt use, meaning a user does not need an individual licence but must obey power limits and avoid interfering with other users.

The main Wi-Fi bands are:

- 2.4 GHz ISM band: approximately 2.400-2.4835 GHz. ISM stands for Industrial, Scientific, and Medical, a category of spectrum set aside for such uses. Shared with Bluetooth, microwave ovens, and many consumer devices.
- 5 GHz band: approximately 4.915-5.825 GHz in the allocations used by Wi-Fi, divided into UNII (Unlicensed National Information Infrastructure) ranges. Shared with radar in parts of the band, hence DFS requirements.
- 6 GHz band: approximately 5.925-7.125 GHz. Opened for Wi-Fi in many countries in recent years, with AFC (Automated Frequency Coordination) requirements in some regions for standard-power operation.
- 60 GHz band: used by 802.11ad and 802.11ay (WiGig), very high speed but very short range and poor wall penetration.
- Sub-1 GHz: 802.11ah (Wi-Fi HaLow) targets long range and low power for IoT devices.

This module concentrates on 2.4, 5, and 6 GHz because they carry the great majority of Wi-Fi traffic.

---

## 2. Propagation and its consequences

Frequency determines how a radio signal behaves in a building.

- Lower frequencies have longer wavelengths. They diffract around obstacles and penetrate walls more effectively, so a 2.4 GHz signal typically reaches farther than a 5 GHz signal from the same AP at the same power.
- Higher frequencies offer more contiguous spectrum. This allows wider channels (80 or 160 MHz) and higher data rates, but the signal is more easily absorbed by walls, furniture, and even human bodies.
- Antenna size scales with wavelength, which is why higher-frequency equipment can use smaller antennas and beamforming arrays.

Practical consequences:

- A single 2.4 GHz AP may cover an entire small floor, while 5 GHz may need more APs for the same area.
- A 5 GHz network can deliver higher throughput where coverage is good, which is why modern clients prefer it.
- Coverage maps must consider both bands separately. A "dead spot" on 5 GHz may have adequate 2.4 GHz coverage, but a client may still struggle if its connection manager prefers the stronger 2.4 GHz signal.

From a security standpoint, propagation matters because a signal that escapes the building can be received outside. A 2.4 GHz network with high transmit power can be usable in a car park, extending the reach of an attacker. Reducing transmit power and using directional antennas where appropriate limits the physical footprint. This is a defence-in-depth measure, not a substitute for encryption.

---

## 3. Standards and bands

Each Wi-Fi generation uses particular bands.

| Amendment | Common name | Bands | Key feature |
|---|---|---|---|
| 802.11b | Wi-Fi 1 (retroactive name) | 2.4 GHz | 11 Mbps |
| 802.11a | Wi-Fi 2 | 5 GHz | 54 Mbps, OFDM |
| 802.11g | Wi-Fi 3 | 2.4 GHz | 54 Mbps, OFDM |
| 802.11n | Wi-Fi 4 | 2.4 and 5 GHz | MIMO, 40 MHz channels |
| 802.11ac | Wi-Fi 5 | 5 GHz only | 80/160 MHz, MU-MIMO |
| 802.11ax | Wi-Fi 6 / 6E | 2.4, 5, 6 GHz | OFDMA, efficiency |
| 802.11be | Wi-Fi 7 | 2.4, 5, 6 GHz | 320 MHz, MLO |

Wi-Fi 6E is the extension of Wi-Fi 6 into the 6 GHz band. The "E" denotes the extra spectrum, not a new protocol generation.

A device labelled "dual-band" supports 2.4 and 5 GHz; "tri-band" adds 6 GHz or a second 5 GHz radio. Security capabilities do not automatically follow the band: an AP can support WPA3 on 2.4 GHz and WPA2 on 5 GHz if configured that way, which is why each SSID and radio must be checked separately.

---

## 4. Channels within the bands

A band is divided into channels. The 2.4 GHz band has 14 numbered channels spaced 5 MHz apart, with 1, 6, and 11 forming the standard non-overlapping set. The 5 GHz band has channels numbered from 36 upward, including DFS channels that require radar detection. The 6 GHz band uses channels numbered from 1 upward, with centre frequencies starting at 5955 MHz.

Wider channels are formed by bonding adjacent 20 MHz channels. A 40 MHz channel uses two, 80 MHz uses four, and 160 MHz uses eight. Wider channels increase peak throughput but reduce the number of independent networks that can coexist. In the 2.4 GHz band, 40 MHz operation is usually avoided because it leaves little room for other networks. Full details are in [[Wireless-Channels]], with band-specific notes in [[2.4-GHz-Band]], [[5-GHz-Band]], and [[6-GHz-Band]].

---

## 5. Band selection and client behaviour

Clients choose a band based on SSID, signal strength, and connection-manager policy. Many networks use a single SSID across bands, which simplifies the user experience but gives the client the decision. Some networks separate bands into distinct SSIDs (for example `Lab-AP-24` and `Lab-AP-5`) to control which devices connect where.

Band steering is a controller or AP feature that encourages clients to use 5 GHz or 6 GHz by delaying or rejecting 2.4 GHz probes. It can improve performance but is imperfect: a poorly behaving client may be steered repeatedly and fail to connect. It is not a security control.

Security considerations for band selection:

- An attacker's evil twin can advertise itself on the band where the client has the strongest preference, making band steering irrelevant against a determined impersonator.
- IoT devices are often 2.4 GHz only and cannot support newer security features. Segment them rather than weakening the main network.
- 6 GHz requires WPA3 or OWE by certification rules, which is a security advantage but a compatibility constraint.

---

## 6. Inspecting bands in a lab

```bash
# Purpose: list all bands, channels, and capabilities supported by your wireless NIC
iw list

# Purpose: show the current regulatory domain and the frequencies allowed in it
iw reg get

# Purpose: show the band, channel, and frequency of your current connection
iw dev wlan0 link

# Purpose: show a scan grouped by BSS with each BSS's frequency
iw dev wlan0 scan | grep -E '^BSS |freq:|SSID:'
```

In `iw list` output, each band appears as `Band 1`, `Band 2`, or `Band 4` with a frequency range, supported channels, and capabilities such as `HT20`, `VHT80`, or `HE80`. Frequencies above 5000 MHz indicate 5 GHz or 6 GHz; frequencies between 2400 and 2500 MHz indicate 2.4 GHz. The `Capabilities` section lists ciphers such as `CCMP` and `GCMP` and key management selectors such as `SAE`.

A scan line such as `freq: 5955` tells you a BSS is operating on 6 GHz channel 1. Use this only to verify your own AP's configuration.

---

## 7. Non-Wi-Fi users of the bands

The 2.4 GHz ISM band is heavily shared. Bluetooth uses frequency hopping across the band, which is why Bluetooth and Wi-Fi can coexist but may affect each other. Microwave ovens leak broadband noise near 2.45 GHz. Wireless cameras, remote controls, and Zigbee also operate there.

The 5 GHz band is shared with radar systems in the DFS ranges and, in some countries, with fixed satellite and military services. This is why radar detection and power limits are enforced.

The 6 GHz band is shared with existing fixed microwave links and, in some regions, requires AFC to protect them. AFC is a service that computes which frequencies and power levels a standard-power AP may use at a given location. Low-power indoor APs do not need AFC in many jurisdictions.

---

## 8. Summary

Frequency bands determine range, throughput, and regulatory constraints. The 2.4 GHz band offers reach but limited spectrum and heavy sharing. The 5 GHz band offers more spectrum and higher speeds but shorter range and DFS complexity. The 6 GHz band adds a large clean spectrum with WPA3-based security requirements. Band choice affects security footprint and attack surface, so it must be planned and verified, not left entirely to client defaults.

---

## References

- [IEEE Std 802.11-2020: Wireless LAN Medium Access Control (MAC) and Physical Layer (PHY) Specifications](https://standards.ieee.org/ieee/802.11/7009/) — IEEE, 2021. Accessed 2026-11-23.
- [NIST SP 800-153: Guidelines to Protect Wireless Local Area Networks (WLANs)](https://doi.org/10.6028/NIST.SP.800-153) — NIST, 2014. Accessed 2026-11-23.
- [Wi-Fi Alliance: Wi-Fi 6E and the 6 GHz band](https://www.wi-fi.org/discover-wi-fi/wi-fi-certified-6) — Wi-Fi Alliance, current. Accessed 2026-11-23.
- [Linux kernel documentation: iw](https://git.kernel.org/pub/scm/linux/kernel/git/jberg/iw.git) — Linux Kernel, current. Accessed 2026-11-23.
- [FCC: Unlicensed National Information Infrastructure (U-NII) devices](https://www.fcc.gov/general/unlicensed-national-information-infrastructure-u-nii-devices) — FCC, current. Accessed 2026-11-23.
