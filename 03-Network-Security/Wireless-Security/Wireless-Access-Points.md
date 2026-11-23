---
title: Wireless Access Points
aliases:
  - Access Points
  - Wi-Fi AP
tags:
  - network-security
  - wireless
  - devices
  - access-point
type: concept
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# Wireless Access Points

> [!info]+ Key idea
>
> An access point (AP) is the device that turns a wired network into a wireless one. It advertises the network, authenticates and associates clients, enforces encryption, and bridges frames between the radio link and the wired LAN. Because it sits at that boundary, its configuration determines most of a WLAN's security.

---

## 1. What an access point actually does

An AP is a station with extra responsibilities. It performs four jobs continuously.

- Beaconing: it transmits beacon frames periodically so clients can discover the network. Beacons carry the SSID, supported data rates, the channel, and security capability information.
- Radio resource management: it manages the shared medium using CSMA/CA, sends ACK frames, and handles retransmissions.
- Client management: it accepts authentication and association requests, maintains per-client state, and handles roaming and power saving.
- Bridging: it converts 802.11 frames to Ethernet frames and forwards them onto the wired network, using MAC addresses to decide where frames go.

An AP is not automatically a router. A pure AP bridges the wireless and wired segments into the same layer-2 domain. A home "wireless router" combines a router, firewall, switch, DHCP server, and AP in one box. In an enterprise, these roles are usually split.

> [!note]+ The AP in the 802.11 state machine
>
> The AP controls the transition from State 2 to State 3 in the 802.11 state machine described in [[IEEE-802.11-Architecture]]. It sends the first message of the 4-Way Handshake and delivers the group key. If the AP is compromised, an attacker can impersonate the network to every associated client.

---

## 2. Beacon frames and information elements

The beacon is the AP's business card. It is a management frame (subtype 8) sent to the broadcast address at a regular interval, commonly 100 time units, where one time unit is 1024 microseconds, so roughly every 102.4 milliseconds.

Its frame body contains fixed fields and a series of information elements (IEs). Each IE uses a Type-Length-Value layout: a 1-byte element ID, a 1-byte length, and a variable value. Important IEs in a beacon include:

- SSID element (element ID 0): the network name, 0 to 32 bytes.
- Supported Rates element (ID 1): the data rates the AP supports.
- DS Parameter Set element (ID 3): the channel number.
- Traffic Indication Map (ID 5): tells sleeping clients whether buffered frames await them.
- RSN element (ID 48): advertises the authentication and key management suites, pairwise cipher, and group cipher. This is the element that tells a client whether the network is WPA2, WPA3, and so on.
- Vendor-specific elements (ID 221): used by WPA (the pre-standard version), Wi-Fi Protected Setup (WPS), and vendor features.

Because beacons are unauthenticated unless PMF is in use, an attacker can forge them. This underlies rogue AP and evil twin attacks. [[Wireless-Management-Frames]] gives the full frame structure.

---

## 3. Autonomous, controller-based, and virtual APs

Autonomous APs (sometimes called fat APs) run all functions locally. They are simple to deploy and common in homes and small offices. Their disadvantage is consistency: each AP must be configured individually, so a mistake on one AP creates a weak spot.

Controller-based APs (thin APs) hand most management to a wireless LAN controller (WLC). The AP handles radio transmission and encryption, while the controller pushes configuration, manages channels and transmit power, and often terminates the 802.1X authenticator role. This makes consistent policy easier but introduces a dependency on the controller and on the network path to it.

A single physical AP can present multiple virtual SSIDs, each mapped to a VLAN. For example:

- `Corp-WiFi` on VLAN 10, WPA3-Enterprise with 802.1X.
- `Guest-WiFi` on VLAN 20, WPA2-Personal or OWE with client isolation.
- `IoT-WiFi` on VLAN 30, WPA2-Personal with strict firewall rules.

All three SSIDs share the same radio, so they share airtime. The separation is at layer 2 through VLAN tagging on the AP's Ethernet uplink. If that trunk is misconfigured, the separation fails.

> [!warning]+ Every SSID is a separate attack surface
>
> Adding an SSID does not add security by itself. An old guest SSID left running with WPA-TKIP or WPS enabled can be the entry point into the whole AP if the devices share a management plane. Audit all SSIDs, not just the corporate one.

---

## 4. AP security configuration baseline

A secure AP configuration covers the radio, the security suite, and management access.

Radio and network:

- Use WPA2-AES (CCMP) at minimum; prefer WPA3-Personal or WPA3-Enterprise where clients support it.
- Enable Protected Management Frames (802.11w). WPA3 requires PMF; enable it for WPA2 as well.
- Disable WPS (Wi-Fi Protected Setup), especially PIN mode, which has a well-known online brute-force weakness. See [[WPS-Weaknesses]].
- Disable legacy WPA and TKIP. Mixed mode lets an attacker negotiate the weaker option.
- Do not rely on SSID hiding or MAC filtering.
- Place clients in a dedicated VLAN and enable client isolation on guest SSIDs.

Management plane:

- Change default administrator credentials; disable remote management from the wireless side.
- Use HTTPS or SSH for management, never HTTP or Telnet.
- Restrict management access to a dedicated management VLAN and trusted source IPs.
- Keep firmware current; APs are frequently affected by published vulnerabilities.
- Disable unused features such as UPnP and WPS.

Physical:

- Secure the AP so it cannot be reset or replaced by an attacker.
- Physically protect unused Ethernet ports that could host a rogue AP.

---

## 5. Configuring a lab AP with hostapd

`hostapd` is a Linux user-space daemon that turns a wireless interface into an AP and acts as the 802.1X authenticator. It is the standard tool for a lab AP. Assume Ubuntu 24.04, a card supporting AP mode, and your own isolated network.

First confirm the card supports AP mode:

```bash
# Purpose: list the interface's supported modes; look for "AP"
iw list | grep -A 12 'Supported interface modes:'
```

A minimal WPA2-Personal configuration in `/etc/hostapd/hostapd.conf`:

```ini
interface=wlan0
driver=nl80211
ssid=Lab-AP
hw_mode=g
channel=6
ieee80211w=1
wpa=2
wpa_key_mgmt=WPA-PSK
wpa_passphrase=Lab-Only-Password-123
rsn_pairwise=CCMP
```

Explanation of the important lines:

- `interface` and `driver`: the radio and its driver (`nl80211` is the modern Linux configuration interface).
- `ssid`: the network name; here `Lab-AP`, a lab-only name.
- `hw_mode=g` and `channel=6`: use the 2.4 GHz band on channel 6, one of the non-overlapping channels described in [[2.4-GHz-Band]].
- `ieee80211w=1`: enables PMF in optional mode. Use `2` to require it.
- `wpa=2`: WPA2 only. `wpa=1` would mean WPA/TKIP and must not be used.
- `wpa_key_mgmt=WPA-PSK`: pre-shared key key management.
- `wpa_passphrase`: the dummy lab credential from the style guide; replace with a long random passphrase in any real deployment.
- `rsn_pairwise=CCMP`: AES-CCMP, the WPA2 cipher. Never set `TKIP` here.

Start and verify the AP:

```bash
# Purpose: start the AP in the foreground with debug output; run as root
sudo hostapd /etc/hostapd/hostapd.conf

# In another terminal, confirm your lab client sees the SSID and security suite
iw dev wlan1 scan | grep -A 8 'SSID: Lab-AP'
```

Expected result: the scan shows `RSN:` with `WPA2` / `CCMP` and PMF capability. Debug output from `hostapd` shows each client's authentication and 4-Way Handshake. If startup fails with `Could not set channel`, another process or nearby network may be using the channel in a way your driver dislikes; choose a different lab channel rather than interfering with others. If it fails with `driver initialization failed`, the card may not support AP mode.

To build a WPA3-Personal AP instead, change the relevant lines to:

```ini
wpa=2
wpa_key_mgmt=SAE
ieee80211w=2
rsn_pairwise=CCMP
sae_password=Lab-Only-Password-123
```

Here `SAE` selects the Simultaneous Authentication of Equals handshake and `ieee80211w=2` makes PMF mandatory, as WPA3 requires. Note that WPA3-Personal uses `wpa=2` in hostapd configuration; the `SAE` key management selector is what distinguishes it. See [[WPA3-Personal]] for the handshake details.

> [!warning]+ WPS
>
> Do not add WPS configuration such as `wps_pushbutton=1` or a WPS PIN to a lab AP that you intend to audit. It creates a separate, weaker enrolment path that defeats the password strength you just configured.

---

## 6. Verification and troubleshooting checklist

After configuring an AP, verify rather than assume.

```bash
# Confirm the SSID, BSSID, channel, and security suite from a client
iw dev wlan1 link

# Show the AP process and any error messages
journalctl -u hostapd -n 50 --no-pager

# On the AP, list associated stations and their signal strength
sudo hostapd_cli all_sta
```

`hostapd_cli all_sta` lists each associated client's MAC address, capabilities, and statistics. Useful troubleshooting observations:

- Client fails at authentication: check the passphrase and key management suite on both sides.
- Client authenticates but gets no IP: look at the DHCP server and VLAN trunk, not the radio.
- Client connects but throughput is low: check channel overlap and interference; see [[Wireless-Channels]].
- Client cannot connect when PMF is required: the client may be old and not support 802.11w.

---

## 7. Rogue and unauthorized APs

An AP you did not configure is a rogue AP. It may be harmless (an employee's personal hotspot) or malicious (an evil twin impersonating your SSID to capture credentials). Either way it is a security issue because it extends the network outside your control.

Defensive measures include:

- 802.1X on wired switch ports so an unauthorised device cannot join the LAN.
- WIDS sensors that detect unknown BSSIDs and compare them with an authorised list.
- Wireless intrusion prevention to contain rogue APs, used carefully to avoid disrupting neighbours.
- Physical port controls and regular audits.

See [[Rogue-Access-Points]] and [[Unauthorized-Access-Points]] for the attack side and [[Rogue-AP-Detection]] for detection.

---

## 8. Summary

The AP advertises the network, manages client state, enforces encryption, and bridges wireless frames to the wired LAN. Its beacon's RSN element tells clients what security to use. Secure configuration means WPA2-AES or WPA3, PMF, no WPS and no legacy TKIP, a dedicated VLAN, and locked-down management. `hostapd` on Linux provides a reproducible lab platform for testing all of these settings.

---

## References

- [IEEE Std 802.11-2020: Wireless LAN Medium Access Control (MAC) and Physical Layer (PHY) Specifications](https://standards.ieee.org/ieee/802.11/7009/) — IEEE, 2021. Accessed 2026-11-23.
- [hostapd: IEEE 802.11 AP and IEEE 802.1X/WPA/WPA2/EAP authenticator](https://w1.fi/hostapd/) — Jouni Malinen and contributors, current. Accessed 2026-11-23.
- [hostapd.conf configuration file documentation](https://w1.fi/cgit/hostap/plain/hostapd/hostapd.conf) — hostap project, current. Accessed 2026-11-23.
- [NIST SP 800-153: Guidelines to Protect Wireless Local Area Networks (WLANs)](https://doi.org/10.6028/NIST.SP.800-153) — NIST, 2014. Accessed 2026-11-23.
- [Wi-Fi Protected Setup (WPS) security note](https://www.wi-fi.org/discover-wi-fi/wi-fi-protected-setup) — Wi-Fi Alliance, current. Accessed 2026-11-23.
