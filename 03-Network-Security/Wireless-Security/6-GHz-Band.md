---
title: 6 GHz Band
aliases:
  - 6 GHz Wi-Fi
  - Wi-Fi 6E Band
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

# 6 GHz Band

> [!info]+ Key idea
>
> The 6 GHz band adds a large, clean spectrum for Wi-Fi 6E and Wi-Fi 7. It supports very wide channels and, importantly for security, certifies only modern protections: WPA3 or OWE and Protected Management Frames are required. Legacy WPA and TKIP cannot be used there.

---

## 1. Band definition

The 6 GHz band used by Wi-Fi spans approximately 5.925 to 7.125 GHz, depending on the country. Regulators opened this spectrum to Wi-Fi relatively recently: the FCC made a large portion available in the United States in 2020, and other regions followed with their own rules.

Channels are numbered from 1 upward, and the centre frequency is:

```text
frequency (MHz) = 5955 + 5 x (channel - 1)
```

So channel 1 is 5955 MHz, channel 25 is 6075 MHz, channel 97 is 6435 MHz, and channel 233 is 7115 MHz. Note that 6 GHz channel numbers restart at 1; they are unrelated to 2.4 GHz channel numbers.

The band supports channel widths of 20, 40, 80, 160, and in Wi-Fi 7, 320 MHz. With up to 1200 MHz of spectrum available in some regions, it can host many wide channels with little overlap, which is its main advantage over the crowded 2.4 and 5 GHz bands.

---

## 2. Device classes and AFC

Regulators distinguish several classes of 6 GHz device, defined by power and installation:

- Standard Power APs: higher transmit power, generally require AFC (Automated Frequency Coordination). AFC is a service that uses a database of protected incumbent receivers to compute which frequencies and power levels a particular AP may use at its location.
- Low Power Indoor (LPI) APs: lower power, restricted to indoor use, generally do not require AFC. Most consumer and enterprise 6 GHz APs fall into this class.
- Very Low Power (VLP) devices: very low power, intended for short-range applications such as peripherals.

AFC matters for security and operations because it ties operation to a database service and a location. If the AFC service is unavailable, a standard-power AP may be unable to use certain channels. LPI APs avoid this dependency.

---

## 3. Standards and security requirements

Only Wi-Fi 6E (802.11ax in 6 GHz) and Wi-Fi 7 (802.11be) devices can use the band. This is a major security advantage: because no legacy hardware exists in 6 GHz, the band does not need WPA-TKIP, WEP, or other backward-compatibility modes.

Wi-Fi Alliance certification rules require:

- WPA3-Personal (SAE), WPA3-Enterprise, or OWE for 6 GHz operation.
- PMF (Protected Management Frames) as mandatory.
- No WPA2-only or TKIP-only operation.

This means a 6 GHz SSID is inherently modern: the handshake resists offline dictionary attacks (in WPA3-Personal) or uses certificate-based authentication (in WPA3-Enterprise), and management frames such as deauthentication are protected. See [[WPA3]], [[WPA3-Personal]], [[WPA3-Enterprise]], and [[OWE]].

> [!important]+ 6 GHz does not fix the whole network
>
> A 6 GHz SSID may be secure while the 2.4 GHz SSID from the same AP still runs WPA2 in mixed mode with WPS enabled. Clients that cannot use 6 GHz will fall back to the weaker band. A security assessment must cover every SSID on every radio.

---

## 4. Propagation and interference

At 6 GHz, wavelengths are shorter still than at 5 GHz. Signals have even more difficulty penetrating walls, and range is shorter for a given power level. This has two effects:

- More APs are needed to cover the same area, which increases cost but also reduces the footprint of each AP.
- A 6 GHz signal is unlikely to be usable far outside the building, reducing passive exposure somewhat. Encryption is still required because anyone inside the coverage area can capture frames.

The band is currently clean because few devices use it, but that will change as adoption grows. Wide 320 MHz channels will eventually share the spectrum, so channel planning remains relevant.

---

## 5. Security implications

- No legacy downgrade. An attacker cannot force a 6 GHz client onto WEP or TKIP, because those modes do not exist in the band. This removes an entire class of downgrade attack.
- Mandatory PMF. Deauthentication and disassociation attacks that work against unprotected 802.11 networks are blocked on a properly configured 6 GHz network.
- Client compatibility. Older devices cannot see 6 GHz at all. Networks must keep a 2.4 or 5 GHz SSID for them, which reintroduces the need to secure legacy modes.
- AFC dependency. For standard-power APs, regulatory compliance depends on an external service. Understand the failure behaviour before deploying.
- Regulatory variation. Available channels and power limits differ by country. A device purchased in one region may not be configurable for another.

---

## 6. Lab configuration and verification

A lab 6 GHz AP requires hardware and drivers that support the band and a correctly set regulatory domain. With a suitable card, a minimal `hostapd` configuration is:

```ini
interface=wlan0
driver=nl80211
ssid=Lab-AP-6
hw_mode=a
channel=1
country_code=US
ieee80211ax=1
ieee80211w=2
wpa=2
wpa_key_mgmt=SAE
sae_password=Lab-Only-Password-123
rsn_pairwise=CCMP
```

Explanation:

- `hw_mode=a` with `channel=1` selects a 6 GHz channel on hardware that supports it; the interpretation of channel numbers depends on the driver and `country_code`, so verify with `iw`.
- `country_code=US` must match your actual regulatory domain.
- `ieee80211ax=1` enables Wi-Fi 6 operation.
- `ieee80211w=2` makes PMF mandatory, as WPA3 requires.
- `wpa_key_mgmt=SAE` selects the WPA3-Personal handshake, and `sae_password` provides the lab credential.

Hostapd configuration syntax for 6 GHz has evolved across versions; some builds require additional options such as `op_class` or `he_oper_chwidth=3` for 320 MHz. Always confirm support with your installed version and verify the result with `iw` rather than trusting the file.

Verification commands:

```bash
# Purpose: confirm the card reports a 6 GHz band and its allowed channels
iw list | grep -A 60 'Band 4:'

# Purpose: show the current regulatory rules, including 6 GHz entries
iw reg get

# Purpose: confirm your client is associated at the expected 6 GHz frequency
iw dev wlan1 link

# Purpose: verify the negotiated security suite from the client's supplicant
wpa_cli -i wlan1 status | grep -E 'key_mgmt|pairwise_cipher|wpa_state'
```

`iw dev wlan1 link` should show a frequency around 5955 MHz or higher. `wpa_cli status` should show `key_mgmt=SAE`, `pairwise_cipher=CCMP` (or GCMP on hardware that supports it), and `wpa_state=COMPLETED`.

---

## 7. Summary

The 6 GHz band brings large amounts of clean spectrum, very wide channels, and a modern security baseline: WPA3 or OWE, mandatory PMF, and no legacy ciphers. Its shorter range means denser AP deployment, and its regulatory framework includes AFC for higher-power devices. Because older clients cannot use it, a secure 6 GHz deployment must still harden the 2.4 and 5 GHz SSIDs that serve them.

---

## References

- [IEEE Std 802.11-2020: Wireless LAN Medium Access Control (MAC) and Physical Layer (PHY) Specifications](https://standards.ieee.org/ieee/802.11/7009/) — IEEE, 2021. Accessed 2026-11-23.
- [hostapd.conf configuration file documentation](https://w1.fi/cgit/hostap/plain/hostapd/hostapd.conf) — hostap project, current. Accessed 2026-11-23.
- [Wi-Fi Alliance: Wi-Fi 6E](https://www.wi-fi.org/discover-wi-fi/wi-fi-certified-6) — Wi-Fi Alliance, current. Accessed 2026-11-23.
- [FCC: 6 GHz band and Wi-Fi 6E](https://www.fcc.gov/wi-fi-6e) — FCC, current. Accessed 2026-11-23.
- [Linux kernel documentation: iw](https://git.kernel.org/pub/scm/linux/kernel/git/jberg/iw.git) — Linux Kernel, current. Accessed 2026-11-23.
