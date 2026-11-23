---
title: Secure Access Point Configuration
aliases:
  - AP Hardening Baseline
  - Secure AP Setup
  - Wireless AP Security Checklist
tags:
  - wireless-security
  - defense
  - access-point
  - hardening
  - configuration
type: defense-technique
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# Secure Access Point Configuration

> [!info]+ Key idea
>
> A secure access point (AP) is the result of many small, correct settings: strong authentication, management-frame protection, disabled legacy features, a hardened management interface, and sane radio settings. No single switch makes an AP secure, and the most secure setting is useless if it breaks the clients you must support.

> [!warning]+ Scope: your own hardware only
>
> All configuration and verification steps below assume an AP and wireless client that you own and control, in an isolated lab (for example an Ubuntu 24.04 VM with a USB Wi-Fi adapter, or a spare physical AP on `192.168.56.0/24`). Do not apply these procedures to networks, APs, or clients you do not administer.

## Why AP configuration deserves its own note

The protocols that govern Wi-Fi are described in [[IEEE-802.11-Architecture]] and the security suites in [[WPA2]], [[WPA3]], and [[WPA2-Enterprise]]. Those notes explain what the protocol can do. This note explains how to actually set an AP up so those protections are enabled, and how to prove they are on.

An AP is a small network device with several distinct roles. It is a radio transceiver, a bridge between wireless and wired networks, a DHCP and DNS relay in many small-office units, a firewall in some, and a web or SSH management server in almost all of them. Each role has its own attack surface. A perfectly configured WPA3 security suite does not help if the admin password is `admin`, if WPS (Wi-Fi Protected Setup, a convenience feature that allows PIN-based enrolment) is enabled, or if the management web interface is reachable from the guest network.

The threat model is straightforward. An attacker within radio range can observe every frame, inject frames, and attempt authentication. An attacker with wired access to the management VLAN can attempt to log in to the AP. Because the AP forwards traffic for clients, a weak AP becomes a pivot into every network it touches. [[Rogue-Access-Points]] and [[Management-Frame-Attacks]] describe the offensive side; this note closes the defensive side.

## The configuration baseline

A useful way to organise AP hardening is by plane: the management plane (how administrators configure the device), the control plane (how the AP runs the 802.11 and 802.1X protocols), and the data plane (how client traffic is forwarded). This is the same layered thinking used in [[Network-Security-Architecture]] and [[Defense-in-Depth-Networks]].

### Management plane

1. Replace every factory credential before connecting the AP to anything. Use a unique, long administrator password and, where supported, a named account rather than a shared `admin` account. Disable or rename the default account.
2. Restrict management access to a dedicated management VLAN (for example `10.0.0.0/24`) and, on the device itself, to a small set of source addresses. Never allow management from the guest network.
3. Prefer SSH or HTTPS over HTTP, Telnet, or SNMPv1/v2c. If SNMP is needed, use SNMPv3 with authentication and privacy, as described in the wider secure-protocol material.
4. Disable WPS entirely, including the PIN mode. WPS PIN is a well-known design weakness (see [[WPS-Weaknesses]]). On a Linux AP built with `hostapd`, simply never enable the WPS-related options, and remove WPS from any vendor firmware where it appears.
5. Turn off unused services: UPnP, WPS, remote administration from the internet, cloud-management agents you do not use, and unused physical ports.
6. Keep firmware current and record the version. Subscribe to the vendor's security advisories. A known-vulnerable firmware version undermines every other control.

### Control plane

1. Use WPA2-AES (CCMP) at minimum, and WPA3-Personal (SAE) or WPA2/WPA3-Enterprise where clients allow it. Never select WEP, WPA-TKIP, or "WPA/WPA2 mixed" mode; these retain broken ciphers for compatibility (see [[WEP]], [[WPA]], [[WPA2]]).
2. Enable Protected Management Frames (PMF, the 802.11w amendment that authenticates management frames such as deauthentication and disassociation). Set `ieee80211w=1` (optional/capable) during migration, then `ieee80211w=2` (required) once all clients support it. [[Protected-Management-Frames]] explains the mechanism.
3. Give each SSID a unique name and avoid names that reveal identity, location, or function in a sensitive environment. An SSID is not a secret; hiding it does not provide confidentiality and often makes clients chattier (probe requests), which is worse for privacy.
4. Use a long, random passphrase for personal networks (at least 20 characters from a password manager), or certificates/credentials for enterprise networks. See [[Strong-Wireless-Authentication]].
5. Assign a distinct VLAN to each SSID and enforce inter-VLAN policy on a firewall. See [[Wireless-Network-Segmentation]] and [[Guest-Network-Isolation]].

### Data plane

1. Enable client isolation on guest and open networks so one wireless client cannot talk directly to another (see [[Wireless-Client-Isolation]]).
2. Disable legacy low data rates (1 and 2 Mbit/s) where clients permit. Low rates consume airtime, slow the cell, and are of little use in a modern network. This is a performance and capacity decision more than a security one, but a healthy cell is harder to disrupt.
3. Set transmit power deliberately. "Maximum" is not always best: excessive power creates sticky clients and a larger RF footprint that extends beyond your walls.
4. Use channel planning so neighbouring APs on the same channel do not contend unnecessarily. The 2.4 GHz band normally uses non-overlapping channels 1, 6, and 11; the 5 GHz and 6 GHz bands offer more channels but introduce DFS (Dynamic Frequency Selection, radar detection) rules. See [[Wireless-Channels]], [[2.4-GHz-Band]], [[5-GHz-Band]], and [[6-GHz-Band]].
5. Enable the AP's logging and send logs to a central collector where possible, so configuration changes and authentication failures are visible to [[Wireless-Monitoring]] and [[Wireless-Security-Auditing]].

## Before and after: a concrete comparison

The table below shows a typical factory default state and a hardened target for a small lab AP. Exact menu names vary by vendor; the settings-and-concepts mapping is what matters.

| Setting | Typical default | Hardened target | Why |
|---|---|---|---|
| Admin password | `admin` / `password` | Unique 20+ character secret, named account | Prevents management takeover |
| Management access | Any host, HTTP | Management VLAN only, HTTPS/SSH | Shrinks management attack surface |
| WPS | Enabled with PIN | Disabled | PIN design is broken ([[WPS-Weaknesses]]) |
| Security mode | WPA/WPA2 mixed, TKIP | WPA2-AES (CCMP) minimum; WPA3-SAE where supported | Removes obsolete ciphers |
| PMF | Disabled | `ieee80211w=1`, then `2` | Stops forged deauth/disassoc ([[Protected-Management-Frames]]) |
| Guest network | None or same VLAN | Separate SSID, separate VLAN, client isolation | Limits blast radius |
| SSID | `Router-ABCD` or vendor name | Non-revealing name | Reduces information leakage |
| Firmware | Whatever shipped | Current, recorded version | Closes known vulnerabilities |
| UPnP / remote admin | Enabled | Disabled | Stops unsolicited inbound exposure |
| Radio | Auto channel, max power | Planned channel, deliberate power | Improves capacity and containment |
| Logging | Off | On, forwarded | Enables detection and audit |

## Worked example: a hardened lab AP with hostapd

`hostapd` is the user-space AP and authenticator daemon used on Linux. [[hostapd]] documents it in full; here we use it as a concrete implementation of the baseline. Assume Ubuntu 24.04, a Wi-Fi interface `wlan0` that supports AP mode, and a management address on `10.0.0.0/24`.

First, confirm the adapter supports the required modes. The `iw` tool is the modern Linux wireless configuration utility (the older `iwconfig`/Wireless Extensions tools are deprecated).

```bash
# Show the physical radio and its capabilities
iw phy

# Show current interfaces
iw dev

# Show the current regulatory domain (which limits legal channels/power)
iw reg get
```

`iw phy` prints capabilities including "Supported interface modes" and "Band". Look for `* AP` in the interface modes and for `VHT` or `HE` if you intend to use 5 GHz or 6 GHz. If `* AP` is absent, the hardware cannot act as an AP in this mode and no configuration file will fix that.

The regulatory domain controls which channels and transmit powers are legal in your country. Set it correctly rather than trying to bypass it:

```bash
# Set the regulatory domain to a two-letter country code (example: US)
sudo iw reg set US

# Verify it applied
iw reg get
```

> [!note]+ Why regulatory domains matter
>
> A regulatory domain is the set of radio rules enforced by the operating system and driver for a country: allowed channels, maximum transmit power, and radar-detection requirements. Setting the wrong domain can make legal channels unavailable, and trying to override it can break the driver or violate local law. Some features (for example 6 GHz operation, or 5 GHz DFS channels) require both a correct domain and hardware/firmware that supports them.

Install the needed packages:

```bash
sudo apt update
sudo apt install hostapd dnsmasq iproute2 iw
sudo systemctl unmask hostapd
```

A minimal hardened configuration file for WPA2-Personal with PMF follows. Save it as `/etc/hostapd/hostapd.conf`.

```ini
# Interface and driver
interface=wlan0
driver=nl80211

# Network identity and RF
ssid=Lab-Secure
hw_mode=g
channel=6
ieee80211n=1
ht_capab=[HT40-][SHORT-GI-20]

# Security: WPA2-Personal with AES (CCMP) only
wpa=2
wpa_key_mgmt=WPA-PSK
rsn_pairwise=CCMP
wpa_passphrase=Lab-Only-Password-123

# Protected Management Frames: 1 = capable, 2 = required
ieee80211w=1

# Block client-to-client forwarding
ap_isolate=1

# 802.1X authenticator off for a personal network
auth_algs=1
```

Explanation of the important lines:

- `interface=wlan0` and `driver=nl80211` select the radio and the modern nl80211 driver interface. `nl80211` is the kernel API used by current Wi-Fi drivers.
- `ssid=Lab-Secure` is the network name. Pick something that does not identify you.
- `hw_mode=g` selects the 2.4 GHz band; `channel=6` is one of the three non-overlapping 2.4 GHz channels (1, 6, 11).
- `ieee80211n=1` enables 802.11n (Wi-Fi 4). The `ht_capab` line advertises 40 MHz channels and short guard intervals; these are performance options and must be supported by the clients.
- `wpa=2` selects WPA2 (RSN). `wpa_key_mgmt=WPA-PSK` selects a pre-shared key. `rsn_pairwise=CCMP` mandates AES-CCMP and excludes TKIP.
- `wpa_passphrase` is the lab-only passphrase. In production, generate a random 20+ character value and store the file with restrictive permissions (`sudo chmod 600 /etc/hostapd/hostapd.conf`).
- `ieee80211w=1` enables PMF in capable/optional mode so older clients can still associate. The migration to `2` is covered in [[WPA3-Deployment]].
- `ap_isolate=1` stops the AP from forwarding frames between associated clients; see [[Wireless-Client-Isolation]].
- `auth_algs=1` enables WPA (as opposed to WEP shared-key authentication, which `2` would select and which must not be used).

Start it in the foreground with debugging so you can see every step:

```bash
# Stop anything that might already control the interface
sudo systemctl stop NetworkManager

# Start hostapd with debug output (-d) in the foreground
sudo hostapd /etc/hostapd/hostapd.conf -d
```

> [!warning]+ Access-affecting commands
>
> Stopping NetworkManager and starting hostapd changes how `wlan0` is used and will interrupt existing connections on that interface. Run these commands only on the designated lab adapter. To roll back, press Ctrl+C to stop `hostapd`, then `sudo systemctl start NetworkManager` to restore normal management.

Expected debug output is verbose. Lines such as `wlan0: AP-ENABLED` and `Configuration requirements: wpa_key_mgmt WPA-PSK` confirm the AP started. Illustrative extract:

```text
# Example output (illustrative), hostapd 2.11
wlan0: interface state UNINITIALIZED->ENABLED
wlan0: AP-ENABLED
wlan0: STA aa:bb:cc:dd:ee:03 IEEE 802.11: associated
wlan0: STA aa:bb:cc:dd:ee:03 WPA: event 1 notified
wlan0: STA aa:bb:cc:dd:ee:03 WPA: 4-Way Handshake failed - pre-shared key may be incorrect
```

The last line is a useful error example: it appears when a client supplies the wrong passphrase. Confirm the passphrase on the client, then re-test. A successful association instead ends with `WPA: KEY_COMPLETED` and `IEEE 802.11: associated`.

## Verification: proving the settings are actually active

Configuration files can be wrong in ways that still start the service. Verify from three independent viewpoints.

1. On the AP host, query the running daemon:

```bash
# Check the live configuration and associated stations
sudo hostapd_cli -i wlan0 all_sta
sudo hostapd_cli -i wlan0 get_config
```

`all_sta` lists each associated station with flags such as `AUTHORIZED`, and counters for received/transmitted bytes. `get_config` echoes active settings. If `ieee80211w` or `ap_isolate` is missing from the live configuration, the file was not reloaded.

2. From the radio, confirm the interface is in AP mode and which channel it uses:

```bash
iw dev wlan0 info
iw dev wlan0 station dump
```

3. From the air, capture your own AP's beacons passively. Using a second monitor-mode adapter in the lab (see [[Wireshark-for-Wireless]] and [[Aircrack-ng]]):

```bash
# Put the lab capture adapter into monitor mode
sudo airmon-ng start wlan1

# Capture only your lab AP's channel to a file
sudo airodump-ng --bssid <your-lab-AP-BSSID> --channel 6 --write /tmp/lab-ap-check wlan1mon
```

In the `airodump-ng` header, the `ENC` column should read `CCMP`, `CIPHER` should read `CCMP`, and `AUTH` should read `PSK` (or `SAE` for WPA3). The presence of `WPA` without `CCMP` means TKIP slipped in. When you are finished, return the adapter to managed mode:

```bash
sudo airmon-ng stop wlan1mon
sudo systemctl start NetworkManager
```

> [!tip]+ Verification is evidence, not assumption
>
> A hardening change is not complete until you can show it from a second viewpoint. A line in a config file is an intention; `hostapd_cli get_config`, `iw`, and a passive capture of your own beacon are evidence. This distinction is the heart of [[Wireless-Security-Auditing]].

## Trade-offs: security, compatibility, and performance

| Decision | Security gain | Compatibility cost | Performance / operational cost |
|---|---|---|---|
| WPA3-SAE only | Strongest personal security; resists offline dictionary attacks | Older clients (pre-2019) may fail | Slightly slower authentication (Dragonfly exchange) |
| WPA2/WPA3 transition | Supports old and new clients | Downgrade risk: attackers can force WPA2 | None significant |
| PMF required (`ieee80211w=2`) | Blocks forged deauth/disassociation | Clients without PMF cannot connect | Minimal |
| Disable WPS | Removes PIN weakness | Users cannot use WPS button enrolment | None |
| Client isolation | Blocks client-to-client attacks | Breaks casting, peer-to-peer gaming, some printers | None |
| Disable low rates | Reduces airtime waste | Very old or distant clients may drop | Improves cell throughput |
| Reduce transmit power | Smaller RF footprint | Weaker edge coverage | Requires more APs for the same area |
| Management VLAN | Protects admin interface | Requires VLAN-capable switch and planning | Adds configuration complexity |

Each row is a genuine engineering decision. For a home lab, choose the strongest settings and accept the compatibility loss. For a campus with thousands of unknown devices, transition modes and optional PMF may be necessary temporarily, with a dated plan to tighten them; see [[WPA3-Deployment]] and [[Secure-Roaming]].

## Failure scenarios and how to avoid them

- Locked-out management. Changing the management VLAN or firewall rules before the new path is tested can cut off your only route to the AP. Always add the new management path first, test it, then remove the old one. Keep a physical console or out-of-band path if the device supports one.
- Clients silently fall back to 2.4 GHz. If you enable 6 GHz or 5 GHz without correct regulatory and channel settings, clients roam to the slower band. Verify with `iw dev` and client-side tools.
- PMF set to required too early. Legacy Internet-of-Things (IoT) devices often lack PMF. Roll out with `ieee80211w=1`, inventory the clients that associate, then move to `2` once the list is clean.
- Isolation breaks a legitimate service. Printers, Chromecast-style devices, and peer-to-peer applications need client-to-client traffic. Put them on a separate SSID/VLAN where isolation is off, rather than disabling isolation everywhere.
- Configuration lost on reboot. `hostapd` started by hand does not survive a reboot. Enable the service with `sudo systemctl enable hostapd` only after the configuration is stable, and keep a known-good copy of the file.

## Level 5: managing AP configuration at scale

A single AP can be configured by hand. A fleet of hundreds cannot. Enterprise practice treats AP configuration as code:

- Store a golden configuration in version control, with separate overlays per site (channels, power, management VLAN).
- Push configuration through a management platform (for example a wireless controller or a configuration-management tool) so that a change is repeatable and auditable.
- Generate unique per-device credentials and certificates rather than sharing one PSK across the fleet; see [[Enterprise-Wi-Fi-Security]].
- Continuously compare running configuration against the golden standard and alert on drift; this is a natural input to [[Wireless-Monitoring]] and [[Wireless-Security-Auditing]].
- Stage changes: pilot on one AP, measure client association failures and throughput, then roll out in waves with a tested rollback.

This mirrors the configuration-auditing and automation practices used elsewhere in the series, and it is the only realistic way to keep the baseline from decaying over time.

## Summary

Secure AP configuration is a baseline applied across management, control, and data planes: unique credentials, restricted management, no WPS, no obsolete ciphers, PMF, a long key or certificates, separate VLANs, client isolation, deliberate radio settings, logging, and current firmware. Every setting has a compatibility and performance cost, so the correct target depends on the client population. Verify with `hostapd_cli`, `iw`, and a passive capture of your own AP, and keep a rollback path before touching anything that affects access.

## References

- [IEEE 802.11 standard information](https://standards.ieee.org/ieee/802.11/7009/) — IEEE, current (802.11-2020 with amendments). Accessed 2026-11-23.
- [NIST SP 800-153: Guidelines for Securing Wireless Local Area Networks (WLANs)](https://doi.org/10.6028/NIST.SP.800-153) — NIST, 2012. Accessed 2026-11-23.
- [hostapd.conf example configuration file](https://w1.fi/cgit/hostap/plain/hostapd/hostapd.conf) — hostapd / Jouni Malinen, current. Accessed 2026-11-23.
- [hostapd project page](https://w1.fi/hostapd/) — Jouni Malinen, current. Accessed 2026-11-23.
- [WPA3: Wi-Fi Alliance security certification](https://www.wi-fi.org/discover-wpa/wpa3) — Wi-Fi Alliance, current. Accessed 2026-11-23.
- [Linux kernel wireless documentation](https://www.kernel.org/doc/html/latest/networking/ieee80211.html) — Linux Kernel Organization, current. Accessed 2026-11-23.
