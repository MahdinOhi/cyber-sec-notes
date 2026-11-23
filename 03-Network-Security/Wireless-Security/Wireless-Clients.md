---
title: Wireless Clients
aliases:
  - Wireless Stations
  - Wi-Fi Client Devices
tags:
  - network-security
  - wireless
  - clients
  - supplicant
type: concept
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# Wireless Clients

> [!info]+ Key idea
>
> A wireless client, or station (STA), is the device that joins an access point's network. Its NIC, driver, supplicant, and saved configuration decide which security features it can use and which attacks it is exposed to. Hardening clients is as important as hardening APs.

---

## 1. The client as a station

In IEEE 802.11 terminology, any device with a wireless interface is a station (STA). A laptop, phone, tablet, printer, and IoT sensor are all STAs. When the STA runs 802.1X authentication software, that software is called the supplicant. The supplicant is the client-side half of the authentication exchange described in [[IEEE-802.1X]].

A client's journey into a network has several stages:

1. Discovery: scan for APs by listening for beacons or sending probe requests.
2. Selection: choose a BSS based on SSID, signal strength, security suite, and user preference.
3. 802.11 authentication: exchange authentication frames with the AP. In modern networks this is open system authentication, a formality that does not prove identity.
4. Association: send an association request and receive an association response.
5. Security establishment: run SAE (WPA3-Personal) or 802.1X/EAP (enterprise), then the 4-Way Handshake to derive traffic keys.
6. Address configuration: obtain an IP address via [[DHCP]].
7. Data transfer: send frames through the AP to the wired network.

Each stage is a potential failure point and a potential attack surface.

---

## 2. Client hardware capabilities

The NIC and its driver determine what a client can do. Relevant capabilities include:

- Frequency bands: 2.4 GHz only, dual-band (2.4 and 5 GHz), or tri-band including 6 GHz. See [[Frequency-Bands]].
- Security suites: WPA2-PSK, SAE (WPA3-Personal), 802.1X with EAP-TLS or PEAP, and PMF support. Older cards may lack WPA3 or 802.11w entirely.
- Monitor mode: needed for packet capture and lab analysis. Not all drivers support it.
- Channel width and MIMO: affect throughput but also susceptibility to interference.

Check your own hardware in a lab:

```bash
# Purpose: show detailed radio capabilities: bands, channels, ciphers, and supported modes
iw list

# Purpose: show the driver and firmware version behind the interface
ethtool -i wlan0
```

In the `iw list` output, look for `Band 1` and `Band 2` sections, supported ciphers such as `CCMP` and `GCMP`, authentication key management selectors such as `WPA-PSK` and `SAE`, and `Supported interface modes` including `monitor` and `managed`. This tells you whether the client can participate in a WPA3 lab.

---

## 3. Supplicant software

The supplicant implements the client side of authentication and key management. On Linux, `wpa_supplicant` is the reference implementation. It handles scanning, selecting a network, running EAP, and completing the 4-Way Handshake. On Windows and macOS the operating system provides equivalent built-in functionality.

A minimal Linux configuration for a WPA2-Personal lab network in `/etc/wpa_supplicant/wpa_supplicant.conf`:

```ini
ctrl_interface=/var/run/wpa_supplicant
update_config=1

network={
    ssid="Lab-AP"
    psk="Lab-Only-Password-123"
    key_mgmt=WPA-PSK
    proto=RSN
    pairwise=CCMP
    group=CCMP
}
```

Explanation:

- `ctrl_interface` creates a control socket used by the `wpa_cli` management tool.
- `update_config=1` allows changes to be saved; leave it off on a locked-down client.
- `ssid` and `psk` are the lab network name and dummy passphrase.
- `key_mgmt=WPA-PSK` selects pre-shared key authentication; WPA2 is implied by `proto=RSN`.
- `pairwise=CCMP` and `group=CCMP` refuse TKIP.

Starting and verifying the client:

```bash
# Purpose: start wpa_supplicant in the foreground with debug output on your own interface
sudo wpa_supplicant -i wlan0 -c /etc/wpa_supplicant/wpa_supplicant.conf -D nl80211 -d

# In another terminal, inspect the connection state and control interface
wpa_cli -i wlan0 status
```

Expected output from `wpa_cli status` includes `wpa_state=COMPLETED`, the `ssid`, the negotiated `key_mgmt=WPA2-PSK`, and `pairwise_cipher=CCMP`. Debug output shows the scan, association, and the four EAPOL-Key exchanges. If `wpa_state` stays at `4WAY_HANDSHAKE`, the passphrase or security suite does not match the AP. If it stays at `SCANNING`, the SSID may not be visible or the card may be in the wrong regulatory domain.

For WPA3-Personal, the network block changes to:

```ini
network={
    ssid="Lab-AP"
    sae_password="Lab-Only-Password-123"
    key_mgmt=SAE
    ieee80211w=2
}
```

`key_mgmt=SAE` selects the dragonfly handshake, and `ieee80211w=2` requires PMF. See [[WPA3-Personal]].

For enterprise authentication with EAP-TLS, the block uses `key_mgmt=IEEE8021X` (or `WPA-EAP`) and an `eap=TLS` section with `ca_cert`, `client_cert`, and `private_key` paths. Certificate validation on the client is mandatory; see [[EAP]] and [[Enterprise-Wi-Fi-Authentication]].

---

## 4. Client-side threats

Clients face threats that AP-side configuration cannot solve.

- Evil twin and rogue AP: an attacker broadcasts your SSID with a stronger signal. A client that automatically connects based on SSID alone can be lured onto the attacker's network, exposing credentials and traffic.
- Missing server certificate validation: if a supplicant accepts any RADIUS server certificate, an attacker can run a fake authentication server and capture EAP credentials. This is the classic PEAP weakness.
- Weak saved credentials: a PSK stored in plaintext on a lost laptop compromises the whole personal network.
- Automatic probe requests: clients broadcast the SSIDs they remember in probe requests, which leaks network names and device identifiers to anyone listening. Randomised MAC addresses in modern operating systems mitigate the tracking aspect but not the SSID leak.
- Deauthentication and disassociation: without PMF, an attacker can disconnect a client at will. With PMF, these frames are protected.
- Downgrade attacks: a client configured to allow both WPA2 and WPA3 can be steered to the weaker mode unless management-frame protection and strict configuration prevent it.
- Client isolation failures on guest networks: without isolation, one guest can scan and attack other guests.

> [!important]+ The client decides what to trust
>
> An enterprise can configure perfect server-side security, but if the client does not validate the server certificate, an attacker only needs to be closer than the real AP. Client configuration is part of the security perimeter.

---

## 5. Hardening wireless clients

Recommended client settings:

- Prefer WPA3-Personal or WPA2-Personal with AES-CCMP; disable WPA/TKIP and WEP.
- Require PMF where supported.
- For enterprise, enforce server certificate validation and pin the trusted CA. Never select "validate server certificate: no" in a production profile.
- Disable auto-connect to open networks and to SSIDs you do not control.
- Remove obsolete saved networks so the client stops probing for them.
- Keep NIC drivers and operating systems updated.
- Use a personal firewall and endpoint protection; assume the wireless link may be compromised.
- Use application-layer security such as [[TLS]] or a VPN for sensitive traffic, especially on guest or OWE networks.

---

## 6. Multiple clients and load

An AP shares airtime among all associated clients. Slow clients using old data rates consume disproportionately more airtime, which is why enabling only reasonable minimum data rates can improve overall performance. From a security view, a single outdated client can force a network to support weaker features if the AP is in mixed mode. The correct answer is to segment or replace that client, not to weaken the whole network.

Client power saving also matters. A sleeping client buffers frames at the AP and wakes according to the Traffic Indication Map in beacons. An attacker who can forge management frames can keep a client awake to drain its battery or prevent it from receiving buffered traffic. PMF protects the relevant frames.

---

## 7. Observing clients in a lab

```bash
# List stations associated with your own AP using hostapd's control interface
sudo hostapd_cli all_sta

# Show your client's current link: AP BSSID, channel, signal, and negotiated rates
iw dev wlan0 link

# Count how many BSSIDs your radio can see (observational, no association)
iw dev wlan0 scan | grep -c '^BSS '
```

`hostapd_cli all_sta` is run on the AP and shows each client's MAC address, signal level, and statistics. Compare the list with the devices you expect in your lab. An unexpected MAC address may be a test device you forgot, or a sign that someone else is associating with your AP, in which case change the lab passphrase and check your AP's placement.

---

## 8. Summary

Wireless clients are active participants in network security. Their radio capabilities determine which protocols they can use; their supplicant performs authentication and key management; and their saved configuration and certificate settings decide whether they can be lured onto a fake network. Hardening clients means requiring strong suites and PMF, validating server certificates, removing stale saved networks, and using end-to-end encryption for sensitive data.

---

## References

- [IEEE Std 802.11-2020: Wireless LAN Medium Access Control (MAC) and Physical Layer (PHY) Specifications](https://standards.ieee.org/ieee/802.11/7009/) — IEEE, 2021. Accessed 2026-11-23.
- [wpa_supplicant: IEEE 802.11i/WPA supplicant](https://w1.fi/wpa_supplicant/) — Jouni Malinen and contributors, current. Accessed 2026-11-23.
- [wpa_supplicant.conf configuration file documentation](https://w1.fi/cgit/hostap/plain/wpa_supplicant/wpa_supplicant.conf) — hostap project, current. Accessed 2026-11-23.
- [NIST SP 800-153: Guidelines to Protect Wireless Local Area Networks (WLANs)](https://doi.org/10.6028/NIST.SP.800-153) — NIST, 2014. Accessed 2026-11-23.
- [RFC 4017: EAP Method Requirements for Wireless LANs](https://www.rfc-editor.org/rfc/rfc4017) — D. Stanley, J. Walker, B. Aboba, IETF, March 2005. Accessed 2026-11-23.
