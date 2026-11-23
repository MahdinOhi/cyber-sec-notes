---
title: "Lab: Configure a Secure Access Point"
aliases:
  - Secure AP Configuration Lab
  - Harden AP Lab
tags:
  - network-security
  - wireless-security
  - lab
  - hardening
type: lab
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# Lab: Configure a Secure Access Point

> [!info]+ Key idea
>
> A secure access point is built from a short list of deliberate choices: strong encryption, strong authentication, disabled legacy features, restricted management, and clean separation from other networks. This lab walks through those choices on your own AP and verifies each one from the radio side.

> [!warning]+ Strict scope — read first
>
> Configure ONLY your own access point and your own client. Never attempt to log into, reconfigure, reset, or probe any access point that is not yours. Keep the AP on an isolated test network with dummy credentials. Do not connect it to a production network during configuration.

## Title

Configure a Secure Access Point: Hardening Settings and Verifying the Result

## Objective

You will take your own AP from a default or test configuration to a hardened baseline: change default credentials, enable WPA2 or WPA3 with a strong passphrase, disable obsolete encryption, disable WPS, restrict management access, disable SSID broadcast only if you understand its limits, and document every change. You will then verify the advertised settings from a beacon capture, proving that what you configured is what the radio actually broadcasts.

## Difficulty

Intermediate. You need the beacon-inspection skills from [[Inspect-Own-Access-Point]] and familiarity with [[Secure-Access-Point-Configuration]] and [[WPA3-Deployment]].

## Learning Outcomes

After completing this lab you will be able to:

- List the default settings on a typical AP that must be changed before use.
- Explain why WEP, WPA-TKIP, and WPS are unsafe and should be disabled.
- Configure WPA2-Personal or WPA3-Personal with a long, random passphrase.
- Restrict management-plane access (the interface used to administer the AP) to a trusted network.
- Verify the resulting security advertisement by reading the RSN element in a beacon.
- Explain why hiding the SSID is not a security control.

## Prerequisites

- [[Inspect-Own-Access-Point]] completed (monitor-mode capture).
- Understanding of WPA2/WPA3 modes; see [[WPA2-Personal]], [[WPA3-Personal]], and [[WPS-Weaknesses]].
- Your own AP with an administrator web interface, and a client device to test association.

## Required Tools

| Tool | Purpose | Assumed version |
|---|---|---|
| Web browser | Access the AP's administration page | current |
| `iw`, `tcpdump`, Wireshark | Verify the beacon after configuration | 5.x / 4.99x / 4.x |
| Password generator (offline) | Create a long random passphrase | any |
| A document editor | Record the settings checklist | any |

No extra installation is needed beyond the wireless tools from earlier labs.

## Lab Environment

- One AP you own, reset to a known test state, connected only to an isolated management network (a host-only VM network or a small router with no internet path). Use dummy administrator credentials `labuser` / `Lab-Only-Password-123` only for the initial login; you will change the password during the lab.
- One Linux client with monitor-mode capability to capture verification beacons.
- One ordinary client (phone or laptop you own) to test real association with the new settings.
- No production devices and no third-party Wi-Fi in the environment.

## Network Topology

```mermaid
flowchart TB
    MGMT["Management PC<br/>192.168.56.10<br/>wired to test network"]
    AP["Your AP<br/>MGMT: 192.168.56.1<br/>SSID: Lab-Secure"]
    WIRELESS["Your test client<br/>associates over Wi-Fi"]
    MON["Monitor adapter<br/>verifies beacon"]
    MGMT -->|"HTTP/HTTPS admin<br/>isolated network"| AP
    AP -->|"WPA2/WPA3 secured"| WIRELESS
    AP -->|"beacon"| MON
```

The management PC reaches the AP over a wired, isolated network; the test client joins over Wi-Fi using the new security settings; a separate monitor adapter captures the beacon to confirm the advertisement. Keeping management off the wireless network prevents a wireless client from reaching the admin page.

## IP Addressing Plan

| Device | Interface | IP address | Purpose |
|---|---|---|---|
| Your AP | wired management | 192.168.56.1 | Administration only, isolated |
| Management PC | wired | 192.168.56.10 | Configure the AP |
| DHCP pool | AP LAN | 192.168.56.100–192.168.56.150 | Test wireless clients |
| Test client | wireless | 192.168.56.101 | Association test |
| Monitor adapter | monitor | none | Beacon verification |

All addresses are in the private 192.168.56.0/24 lab range. Do not route this network to production or the internet.

## Safety Requirements

> [!warning]+ Change management for your own hardware
>
> Changing security settings can lock you out. Work on your own AP, keep the wired management connection active throughout, and record the original settings so you can roll back. If the AP is your only internet route, do this lab on a spare AP or with the AP disconnected from the internet.

- Never point the admin browser at an IP address you cannot confirm is your AP's. Confirm by checking the MAC address on the device label.
- Set the correct regulatory domain and choose a legal channel before enabling the radio; see [[Identify-Wireless-Channels-Lab]].
- Use dummy credentials for the initial login and replace them with a strong, unique administrator password you record in a password manager.
- Do not hide the SSID as a substitute for encryption; understand that it does not stop a passive listener.
- Do not deauthenticate or probe any network to "test" the configuration.

## Initial Configuration

1. Connect the management PC to the AP's wired LAN and note the AP's management IP (assume 192.168.56.1). Confirm reachability:

```bash
ping -c 3 192.168.56.1
```

Purpose: verify Layer 3 reachability to the AP before logging in. Flags: `-c 3` sends three ICMP echoes. Expected output: three `64 bytes from 192.168.56.1` replies with low latency. Errors: `Destination host unreachable` means a wrong IP or no link; check cabling and the AP label.

2. Log in with the dummy credentials `labuser` / `Lab-Only-Password-123`. Immediately change the administrator password to a long unique value and store it safely. Never reuse the factory default.

3. Take a configuration backup using the AP's "Export configuration" feature if available, and note every original setting in a text file. This is your rollback point.

## Step-by-Step Procedure

1. Choose the security mode. Prefer WPA3-Personal if both AP and client support it; otherwise use WPA2-Personal with AES/CCMP. Never select WEP, WPA-TKIP, or "WPA/WPA2 mixed TKIP" mode, because TKIP and WEP are broken; see [[WEP]], [[WPA]], and [[WPA3-Deployment]].

2. Set a strong passphrase. Generate one offline with at least 12–16 characters including words and symbols, or a random hex string. Example test passphrase for this lab only: `Lab-Only-Password-123` (replace with a longer random value for any real network). Enter it as the PSK.

3. Disable WPS (Wi-Fi Protected Setup, a feature that allows PIN-based enrolment). The WPS PIN is vulnerable to brute force and bypasses the passphrase; see [[WPS-Weaknesses]]. On the AP, set WPS to disabled.

4. Set the SSID to a descriptive but non-identifying name such as `Lab-Secure`. Avoid names that reveal your name, address, or the router model. Decide whether to broadcast the SSID: leaving broadcast enabled is normal; hiding it only removes the name from beacons and does not stop a client's probe requests from revealing it. Hiding adds no real security and can cause client connectivity problems, so keep broadcast on for this lab.

5. Restrict management access. If the AP offers "management over wireless", disable it so administration requires the wired network. Change the admin username from `admin` to a unique value and set the admin session timeout to a short value such as five minutes. Disable HTTP if HTTPS is available.

6. Enable additional protections if offered:

- Client isolation (wireless clients cannot talk to each other) for guest-style networks; see [[Wireless-Client-Isolation]].
- 802.1X / enterprise mode if you have a RADIUS server; out of scope for personal mode but noted in [[Enterprise-Wi-Fi-Security]].
- Management frame protection (Protected Management Frames, PMF / 802.11w) set to "required" where both AP and clients support it; see [[Protected-Management-Frames]].

7. Apply the settings and reconnect your test client using the new passphrase. Confirm the client associates and receives an IP in 192.168.56.100–192.168.56.150.

8. Verify the radio advertisement. Put your monitor adapter into monitor mode and capture your AP's beacon:

```bash
sudo ip link set wlan0 down
sudo iw dev wlan0 set type monitor
sudo ip link set wlan0 up
sudo iw dev wlan0 set channel 6
sudo tcpdump -i wlan0 -c 10 'type mgt subtype beacon' -w verify-secure-ap.pcap
tcpdump -r verify-secure-ap.pcap -c 1 -vv
```

Purpose: capture and decode a beacon from your newly configured AP. Flags as explained in [[Inspect-Own-Access-Point]]. Expected output: a beacon for `Lab-Secure` whose RSN element shows `Authentication suites: SAE` (WPA3) or `PSK` (WPA2) and `Group cipher: CCMP`, never TKIP or WEP. Verification: `iw dev wlan0 info` shows the correct channel and monitor mode.

9. Explore the beacon in Wireshark with filter `wlan.fc.type_subtype == 0x08` and confirm the RSN element. If you enabled PMF, the RSN element will show Management Frame Protection capable/required bits.

## Commands

| Command | Purpose | Key flags | Privileges | Expected output | Common error |
|---|---|---|---|---|---|
| `ping -c 3 192.168.56.1` | Confirm AP management reachability | `-c` count | none | three replies | `unreachable` → wrong IP/link |
| `iw dev wlan0 set type monitor` | Enable monitor mode for verification | `set type monitor` | root | no output | `not supported` → wrong adapter |
| `iw dev wlan0 set channel 6` | Tune to AP channel | `set channel <n>` | root | no output | `Invalid argument` → illegal channel |
| `tcpdump -i wlan0 -c 10 'type mgt subtype beacon' -w file.pcap` | Capture verification beacon | `-i`, `-c`, filter, `-w` | root | listening/count | no beacons → wrong channel |
| `tcpdump -r file.pcap -c 1 -vv` | Decode saved beacon | `-r`, `-vv` | none | verbose frame text | truncated file |
| Wireshark filter `wlan.fc.type_subtype == 0x08` | Show beacons only | — | none | beacon rows | syntax error |

## Scripts

The verification can be scripted as a passive capture wrapper. No configuration commands go in the script because AP settings should be applied deliberately in the web interface:

```bash
#!/usr/bin/env bash
# verify-ap-beacon.sh — passively capture your own AP's beacon after hardening
set -euo pipefail
IFACE="wlan0"
CHANNEL="6"
sudo ip link set "$IFACE" down
sudo iw dev "$IFACE" set type monitor
sudo ip link set "$IFACE" up
sudo iw dev "$IFACE" set channel "$CHANNEL"
sudo tcpdump -i "$IFACE" -c 10 'type mgt subtype beacon' -w verify-secure-ap.pcap
tcpdump -r verify-secure-ap.pcap -c 1 -vv | grep -E 'SSID|RSN|cipher|Authentication'
```

Explanation: the `grep -E` line extracts only SSID and RSN lines for a compact report. Expected illustrative output:

```text
SSID="Lab-Secure"
RSN:    * Version: 1
        * Group cipher: CCMP
        * Pairwise ciphers: CCMP
        * Authentication suites: SAE
```

The presence of `SAE` confirms WPA3-Personal; `PSK` would confirm WPA2-Personal. Either is acceptable; WEP/TKIP is not.

## Expected Output

Hardened baseline checklist (this is the deliverable):

| Setting | Insecure default/test | Hardened value | Verified how |
|---|---|---|---|
| Admin password | factory or dummy | long unique value, stored safely | Successful login after change |
| Security mode | open or WEP/WPA | WPA3-Personal (or WPA2-AES) | RSN element in beacon |
| Passphrase | short / default | long random PSK | Client associates with it |
| WPS | enabled | disabled | AP web interface, no WPS in beacon |
| management over wireless | enabled | disabled | Admin only from wired PC |
| SSID broadcast | on | on (hiding is not security) | Beacon contains SSID |
| PMF | optional/off | required where supported | RSN PMF bits |
| Regulatory domain / channel | auto / country 00 | correct country, legal channel | `iw reg get` |

The key evidence is the beacon capture: it proves the radio broadcasts the security mode you intended, rather than merely what the web page claims.

## Packet-Level Explanation

The RSN information element is the authoritative advertisement of security settings. Its fields:

| Field | Meaning | Secure value |
|---|---|---|
| Version | RSN version | 1 |
| Group cipher suite | Cipher for broadcast/multicast | CCMP (AES) or GCMP |
| Pairwise cipher suite list | Ciphers for unicast | CCMP or GCMP; never TKIP/WEP |
| Authentication suite list | Key management method | SAE (WPA3) or PSK (WPA2); never open |
| Capabilities / PMF bits | Management frame protection status | PMF capable or required |
| Group management cipher | Cipher for protected management frames | AES-128 CMAC / BIP |

The communication sequence is passive verification: the AP broadcasts beacons containing this element, and your monitor adapter receives them. No association is needed. Abnormal behaviour in your own AP would be an RSN element that still advertises TKIP after you selected WPA2-only (a firmware bug or mixed-mode setting), or WPS information elements still present after you disabled WPS. Defenders treat any beacon from their BSSID that advertises weaker security than expected as a configuration drift or spoofing incident; see [[Wireless-Security-Auditing]] and [[Rogue-AP-Detection]].

## Security Analysis

Each hardening choice addresses a specific weakness. Changing default credentials prevents easy administrative takeover. WPA2-AES or WPA3 replaces broken WEP/TKIP. Disabling WPS closes the PIN brute-force path. Restricting management to wired stops a nearby wireless client from reaching the admin page. PMF protects deauthentication and disassociation frames from forgery. Client isolation limits lateral movement between wireless clients. Hiding the SSID is deliberately not relied upon: a passive listener still sees the BSSID and can learn the SSID from probe requests or data frames, and hiding can make clients leak the name while roaming.

Limitations: consumer AP firmware varies, so not every setting exists on every device; document what is available. A secure AP does not fix weak client devices or a compromised passphrase. The passphrase must be long because WPA2-Personal handshakes permit offline dictionary attacks (see [[Analyze-Wireless-PCAP]]). For higher-security environments, enterprise 802.1X with per-user credentials is preferred; see [[WPA2-Enterprise]].

## Verification

- [ ] The admin password was changed from the default and stored safely.
- [ ] WPS is disabled and no WPS element appears in the beacon.
- [ ] The beacon's RSN element shows CCMP (not TKIP/WEP) and PSK or SAE.
- [ ] PMF is enabled where supported.
- [ ] Management over wireless is disabled; admin login works only from the wired PC.
- [ ] The test client associated using the new passphrase and got a 192.168.56.x address.
- [ ] The regulatory domain is correct and the channel is legal.
- [ ] Original settings were backed up for rollback.

## Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| Locked out of admin page | Wrong new password or changed IP | Use the exported config / factory reset on your own AP and redo carefully |
| Client cannot associate | Passphrase typo or mode mismatch | Re-enter passphrase; ensure client supports selected mode |
| Beacon still shows TKIP | Mixed-mode setting still active | Select WPA2-AES-only or WPA3-only |
| No beacon captured | Wrong channel or AP radio off | Check channel and AP power; re-run capture |
| WPS elements still present | Firmware ignored setting | Note as limitation; consider firmware update on your own device |

## Cleanup

1. Restore the monitor adapter to managed mode:

```bash
sudo ip link set wlan0 down
sudo iw dev wlan0 set type managed
sudo ip link set wlan0 up
```

Verification: `iw dev wlan0 info` shows `type managed`.

2. Decide whether to keep the hardened configuration. If this was a lab AP, power it down or restore the backed-up original settings. If you intend to keep the settings, store the new admin password in a password manager and remove the temporary word list or notes containing the passphrase in plain text.

3. Delete `verify-secure-ap.pcap` if it is no longer needed, and disconnect the test client.

## Questions

1. Why is changing the default administrator password more important than hiding the SSID?
2. Explain the specific weakness that disabling WPS addresses.
3. What does the RSN element tell you that the AP's web interface might not?
4. Why should management access be restricted to the wired network?
5. When would you choose WPA3-Personal over WPA2-Personal, and what compatibility issue might arise?

## References

- [IEEE 802.11-2020 Standard — Part 11: Wireless LAN MAC and PHY Specifications](https://standards.ieee.org/ieee/802.11/7009/) — IEEE, 2020. Accessed 2026-11-23.
- [IEEE 802.11i-2004 — Medium Access Control (MAC) Security Enhancements](https://standards.ieee.org/ieee/802.11i/3560/) — IEEE, 2004. Accessed 2026-11-23.
- [Wi-Fi Alliance: Wi-Fi Security](https://www.wi-fi.org/discover-wi-fi/security) — Wi-Fi Alliance, current. Accessed 2026-11-23.
- [NIST SP 800-153: Guidelines for Securing Wireless Local Area Networks (WLANs)](https://doi.org/10.6028/NIST.SP.800-153) — NIST, 2012. Accessed 2026-11-23.
- [CISA: Securing Wireless Networks](https://www.cisa.gov/) — CISA, current. Accessed 2026-11-23.
- [Wireshark: IEEE 802.11 display filter reference](https://www.wireshark.org/docs/dfref/w/wlan.html) — Wireshark, current. Accessed 2026-11-23.
