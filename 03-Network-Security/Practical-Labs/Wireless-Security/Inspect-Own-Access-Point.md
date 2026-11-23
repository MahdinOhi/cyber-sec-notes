---
title: "Lab: Inspect Your Own Access Point"
aliases:
  - Inspect AP Lab
  - Own AP Inspection
tags:
  - network-security
  - wireless-security
  - lab
  - 802.11
type: lab
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# Lab: Inspect Your Own Access Point

> [!info]+ Key idea
>
> In this lab you observe the beacon frames and basic settings that your own access point (AP) broadcasts, using only hardware you own. Learning to read a beacon teaches you what information any 802.11 network announces publicly before a client ever connects.

> [!warning]+ Strict scope — read first
>
> Use ONLY your own access point, your own client device, and prepared captures supplied for this course. Never scan, probe, deauthenticate, or otherwise interact with nearby, public, or third-party wireless networks. Passive listening to your own AP is the only radio activity in this lab. If you cannot confirm a network is yours, do not touch it.

## Title

Inspect Your Own Access Point: Reading Beacon Frames and Advertised Settings

## Objective

You will capture and interpret the management frames that your own 802.11 access point transmits, identify its SSID, BSSID, channel, frequency band, supported data rates, and security advertisement (the information that tells clients whether the network uses WPA2, WPA3, or something weaker), and produce a short evidence table. This lab is purely observational and defensive: it teaches you what an AP reveals about itself.

## Difficulty

Beginner. You need basic Linux command-line skills and the ability to read a table. No prior wireless attack knowledge is required.

## Learning Outcomes

After completing this lab you will be able to:

- Explain what a beacon frame (a periodic management frame an AP broadcasts to announce its presence) is and why it exists.
- Identify the SSID (network name), BSSID (the AP radio's MAC address), channel, and band in a capture.
- Read the RSN information element (the field that advertises the authentication and cipher suites) and say whether a network offers WPA2, WPA3, or both.
- Explain why looking at your own AP's advertisement is the first step in a wireless security audit.
- Respect the legal and ethical boundary of only inspecting hardware you own.

## Prerequisites

- Basic Linux commands (`ls`, `cd`, `sudo`).
- Familiarity with the idea of a MAC address and a network interface; see [[MAC-Spoofing]] and [[Wireless-Access-Points]] in this domain, and `[[ARP]]` in `01-Networking-Fundamentals/`.
- A computer with a wireless interface that supports monitor mode (the ability of a Wi-Fi card to capture all frames on a channel without associating).
- Ubuntu 24.04 (assumed for commands below).

## Required Tools

| Tool | Purpose | Assumed version |
|---|---|---|
| `iw` | Show and configure wireless interfaces and regulatory domain | 5.x (Ubuntu 24.04) |
| `tcpdump` | Capture frames from the monitor-mode interface | 4.99x |
| Wireshark | Graphical frame inspection and display filters | 4.x |
| `airmon-ng` (optional) | Helper to enable monitor mode | Aircrack-ng 1.7 |
| A document editor | Record your evidence table | any |

All tools run locally on your own machine. Install with `sudo apt install iw tcpdump wireshark aircrack-ng` if needed.

## Lab Environment

- One Ubuntu 24.04 physical or virtual machine with a monitor-mode-capable Wi-Fi adapter. A USB adapter based on a chipset such as the Atheros ath9k family is a common lab choice because it supports monitor mode with mainline drivers.
- One wireless access point that you personally own, configured with a test SSID such as `Lab-AP-Only`. Give it the dummy credential `labuser` / `Lab-Only-Password-123` if it asks for an administrator login.
- No other wireless equipment is in scope. The AP should be within a metre or two of the capturing machine to keep the signal strong and the evidence clean.
- A host-only or isolated network is not strictly needed because you are not sending traffic, but keep the AP on a test configuration you can reset.

## Network Topology

```mermaid
flowchart LR
    AP["Your own AP<br/>SSID: Lab-AP-Only<br/>BSSID: own radio MAC"]
    CLIENT["Your Linux VM<br/>monitor-mode Wi-Fi adapter"]
    AP -->|"Beacon frames<br/>every ~100 ms"| CLIENT
    CLIENT -->|"No transmission —<br/>passive capture only"| AP
```

The diagram shows a single radio link. The AP transmits beacons; your adapter listens. The arrow back is labelled to remind you that this lab sends nothing. Because beacons are broadcast to everyone in range, you do not need to associate (connect) with the AP to see them.

## IP Addressing Plan

Beacon frames are Layer 2 (802.11) and do not themselves carry IP addresses for the management traffic. The AP's management interface still uses an address on your test network. Use only private ranges:

| Device | Interface | IP address | Purpose |
|---|---|---|---|
| Your AP | LAN / management | 192.168.56.1 | AP web interface (if it has one) |
| Your Linux VM | wireless (managed) | 192.168.56.10 | Normal association (optional) |
| Your Linux VM | monitor interface | none | Captures frames, no IP |
| DHCP pool on AP | LAN | 192.168.56.100–192.168.56.150 | Test clients only |

If your AP uses a different private range such as 10.0.0.0/24, that is acceptable as long as it is a network you own and no production traffic is present.

## Safety Requirements

> [!warning]+ Authorized scope only
>
> Confirm the AP is yours before powering on the capture. Do not capture, probe, or deauthenticate any network you do not own. Passive capture of beacons from a neighbour's AP still means collecting information about someone else's equipment; avoid it entirely.

- Never put the adapter into monitor mode and then transmit `deauth`, `auth flood`, or probe requests toward other networks. This lab uses none of those techniques.
- Check your country's regulatory domain (see the note below) so you do not select a channel or transmit power that is illegal where you live.
- Keep the AP on a test SSID with no real credentials. Do not attempt to capture or crack anyone's password.
- Take a configuration backup or note the AP's original settings so you can restore them.

> [!note]+ Regulatory domain and channel planning
>
> Wi-Fi uses unlicensed spectrum, but each country regulates which channels and power levels are allowed. Linux enforces this through the `regulatory domain` (a two-letter country code that tell the wireless driver which frequencies may be used). In the 2.4 GHz band, channels 1–13 are available in most of the world, while the United States permits 1–11; channel 14 is restricted. In the 5 GHz band, allowed channels and the rules for DFS (Dynamic Frequency Selection, radar detection) vary by country. Check your domain with `iw reg get`, and set it correctly (for example `sudo iw reg set US` or `sudo iw reg set GB`) before choosing a channel. Never override the regulatory domain to unlock channels not permitted in your location. Channel planning means choosing non-overlapping channels (in 2.4 GHz, typically 1, 6, or 11) so your AP does not interfere with your own other APs. For a full treatment see [[Wireless-Channels]], [[2.4-GHz-Band]], and [[5-GHz-Band]].

## Initial Configuration

1. Power on your AP and confirm it broadcasts a test SSID, for example `Lab-AP-Only`. Set its channel manually to a 2.4 GHz channel permitted in your domain, such as channel 6, so you know what to look for. Disable any "auto channel" feature for this lab.

```bash
# Show the wireless interface name and its current mode
iw dev
```

Purpose: list wireless devices and their configuration. Syntax: `iw dev [device]`. No special privileges to view, but changing settings needs root. Expected output: a section headed `Interface wlan0` (or similar) with `type managed`. If you get `command not found`, install `iw`.

2. Confirm the regulatory domain.

```bash
iw reg get
```

Purpose: display the active regulatory rules. Flags: none; `get` prints the current domain. Expected output: a block beginning `country XX` or `global` listing permitted frequencies and power limits. If it shows `country 00`, set your real country with `sudo iw reg set US` (replace US with your two-letter code). Verification: re-run `iw reg get` and confirm your country appears.

3. Note the exact SSID and channel from the AP's own web interface. This is your ground truth for comparison.

## Step-by-Step Procedure

1. Identify your wireless interface name (you saw it in `iw dev`; assume `wlan0` below).

2. Enable monitor mode on your own adapter. Monitoring lets the card report every frame it hears on a channel, not just frames addressed to it.

```bash
sudo ip link set wlan0 down
sudo iw dev wlan0 set type monitor
sudo ip link set wlan0 up
```

Purpose of each command: `ip link set ... down` stops the interface so its mode can change; `iw dev ... set type monitor` switches it from managed (normal client) to monitor mode; `ip link set ... up` brings it back. Privileges: root (`sudo`) is required for all three. Expected output: no output on success; `ip link show wlan0` should now show `<... MONITOR ...>`. Errors: `Operation not permitted` means missing root; `Operation not supported` means your adapter/driver does not support monitor mode and you must use a different adapter.

> [!warning]+ Monitor mode affects only your own adapter. Do not use `airmon-ng check kill` on a machine whose networking you rely on, because it stops network manager processes; if you use it, know how to restart them (`sudo systemctl start NetworkManager`).

3. Lock the adapter to the channel your AP uses so you capture the right frequency.

```bash
sudo iw dev wlan0 set channel 6
```

Purpose: tune the monitor interface to 2.4 GHz channel 6 (2.437 GHz). Syntax: `iw dev <iface> set channel <number>`. Expected output: none. Verification: `iw dev wlan0 info` shows `channel 6 (2437 MHz)`. Errors: if the channel is not allowed in your regulatory domain you will see `Invalid argument`; choose a permitted channel.

4. Capture beacon frames from your own AP. A beacon is sent roughly every 100 ms, so a few seconds is enough.

```bash
sudo tcpdump -i wlan0 -c 20 -vv 'type mgt subtype beacon' -w own-ap-beacons.pcap
```

Purpose: capture 20 beacon frames into a file. Flag explanation: `-i wlan0` selects the monitor interface; `-c 20` stops after 20 packets; `-vv` increases verbosity while capturing; `'type mgt subtype beacon'` is a tcpdump filter for management frames of subtype beacon; `-w own-ap-beacons.pcap` writes a capture file. Privileges: root. Expected output: `listening on wlan0, link-type IEEE802_11_RADIOTAP ...` then a count of captured packets as they arrive. Verification: `tcpdump -r own-ap-beacons.pcap -c 1` reads one packet back.

5. Read the capture back in a human-friendly form.

```bash
tcpdump -r own-ap-beacons.pcap -c 3 -vv
```

Purpose: decode saved frames. Flag `-r` reads a file. Expected output: verbose text lines showing radio-tap headers, `Beacon (Lab-AP-Only)`, BSSID, and tagged parameters. Illustrative output (your MACs and rates will differ):

```text
reading from file own-ap-beacons.pcap, link-type IEEE802_11_RADIOTAP
12:00:00.100000 2437 MHz 11g -40dBm signal antenna 0 Beacon (Lab-AP-Only) [6.0* 9.0 12.0* ...]
    BSSID aa:bb:cc:dd:ee:ff (oui Unknown), SA aa:bb:cc:dd:ee:ff
    SSID="Lab-AP-Only"
    DS Parameter set: channel 6
    RSN:    * Version: 1
            * Group cipher: CCMP
            * Pairwise ciphers: CCMP
            * Authentication suites: PSK
```

6. Open the file in Wireshark for a structured view and apply the display filter `wlan.fc.type_subtype == 0x08` to show only beacons. Expand the `IEEE 802.11 wireless LAN management frame` section, then `Tagged parameters`, to read the SSID, supported rates, DS Parameter Set (channel), and RSN information.

7. Record your findings in an evidence table: SSID, BSSID, channel, band, group cipher, pairwise cipher, authentication suite, and beacon interval.

## Commands

| Command | Purpose | Key flags | Privileges | Expected output | Common error |
|---|---|---|---|---|---|
| `iw dev` | List wireless interfaces and modes | `dev` selects device commands | none to view | Interface name and `type managed` | `command not found` → install `iw` |
| `iw reg get` | Show regulatory domain | `get` prints rules | none | `country XX` block | `country 00` → set your country |
| `ip link set wlan0 down/up` | Stop/start interface | `set`, `down`, `up` | root | no output | `Cannot find device` → wrong interface name |
| `iw dev wlan0 set type monitor` | Enable monitor mode | `set type monitor` | root | no output | `not supported` → incompatible adapter |
| `iw dev wlan0 set channel 6` | Tune to AP channel | `set channel <n>` | root | no output | `Invalid argument` → channel not allowed in domain |
| `tcpdump -i wlan0 -c 20 'type mgt subtype beacon' -w file.pcap` | Capture beacons | `-i`, `-c`, filter, `-w` | root | `listening on ...` then count | `No such device` → wrong interface |
| `tcpdump -r file.pcap -vv` | Decode saved capture | `-r`, `-vv` | none | Verbose frame text | `truncated dump` → interrupted capture |

Every command above is safe for your own hardware. No command in this lab transmits frames onto the air.

## Scripts

No script is required for this observational lab. The single `tcpdump` capture command is the whole data-collection step. If you want a repeatable capture, you may place the commands from the procedure in a shell script, but keep it local and never add transmit commands such as `aireplay-ng`:

```bash
#!/usr/bin/env bash
# capture-own-ap.sh — passive beacon capture from your own AP only
set -euo pipefail
IFACE="wlan0"
CHANNEL="6"
sudo ip link set "$IFACE" down
sudo iw dev "$IFACE" set type monitor
sudo ip link set "$IFACE" up
sudo iw dev "$IFACE" set channel "$CHANNEL"
sudo tcpdump -i "$IFACE" -c 20 -vv 'type mgt subtype beacon' -w own-ap-beacons.pcap
```

Explanation: `set -euo pipefail` makes the script fail loudly on errors; the interface and channel are variables at the top so you can adjust them; the final `tcpdump` is the only frame-related command and it only receives. Run with `bash capture-own-ap.sh`.

## Expected Output

Your evidence table should look similar to this (illustrative values; your real MAC and rates will differ):

| Field | Observed value | Meaning |
|---|---|---|
| SSID | Lab-AP-Only | Human-readable network name broadcast in the clear |
| BSSID | aa:bb:cc:dd:ee:ff | MAC address of the AP's radio, also the transmitter address |
| Channel | 6 (2.437 GHz) | The 2.4 GHz channel the AP operates on |
| Band | 2.4 GHz (802.11g/n) | Frequency band inferred from channel number |
| Group cipher | CCMP | AES-based cipher used for broadcast/multicast frames |
| Pairwise cipher | CCMP | AES-based cipher used for unicast frames |
| Authentication suite | PSK | Pre-shared key, i.e. WPA2-Personal |
| Beacon interval | 100 time units (~102.4 ms) | How often the AP sends a beacon |

The key observation: the SSID, BSSID and channel are visible to any listener, while the RSN element reveals the security mode without any password being exchanged. That is why reading beacons is the first step of a wireless audit; see [[WPA2-Personal]] and [[WPA3-Personal]].

## Packet-Level Explanation

A beacon is a management frame (frame control type 0, subtype 8). Its body is a series of tagged parameters, each with an element ID, length, and value. Understanding the fields matters because each one answers a question an auditor asks.

| Field / element | Where | What it tells you |
|---|---|---|
| Frame Control | 802.11 MAC header | Type = management (00), subtype = beacon (1000); flags show To DS / From DS bits typically zero |
| Duration | MAC header | Timing value for network allocation vector; usually 0 in beacons |
| Address 1 (DA) | MAC header | `ff:ff:ff:ff:ff:ff` because beacons are broadcast |
| Address 2 (SA) | MAC header | The AP's BSSID, the source of the frame |
| Address 3 (BSSID) | MAC header | Also the AP's MAC; identifies the basic service set |
| Sequence Control | MAC header | Fragment and sequence numbers, used for duplicate detection |
| Timestamp | Frame body | Synchronises clients to the AP's timing |
| Beacon Interval | Frame body | Time between beacons in time units of 1024 microseconds |
| Capability Information | Frame body |Privacy bit set means encryption is required; ESS bit set means infrastructure mode |
| SSID element (ID 0) | Tagged parameter | Network name; can be hidden (empty) but then clients reveal it in probes |
| Supported Rates (ID 1) | Tagged parameter | Data rates the AP supports |
| DS Parameter Set (ID 3) | Tagged parameter | The channel number |
| RSN element (ID 48) | Tagged parameter | Version, group cipher, pairwise ciphers, and authentication suites (WPA2/WPA3) |

The communication sequence is simple: the AP periodically broadcasts a beacon; your monitor-mode adapter receives a copy of every beacon on the channel. There is no association, no handshake, and no response from your client. Abnormal behaviour would be two APs claiming the same BSSID (a sign of spoofing) or an RSN element advertising WEP or open authentication (a security weakness). Defenders detect such problems by comparing observed beacons against a known-good inventory of their own APs, which is exactly the list you are beginning to build here; see [[Rogue-AP-Detection]] and [[Wireless-Monitoring]].

## Security Analysis

Reading your own beacons has direct defensive value. The Privacy bit tells you whether encryption is enforced. The RSN element tells you the exact security posture: `Authentication suites: PSK` means WPA2-Personal, while `SAE` indicates WPA3-Personal, and `802.1X` indicates enterprise mode. If you see `WEP` or `Privacy bit not set`, the network is insecure and should be reconfigured; see [[Secure-Access-Point-Configuration]].

The limitation of this exercise is scope: a beacon tells you what the AP advertises, not whether the configuration is strong. For example, a network can advertise WPA2 while still being vulnerable to weaknesses in how it is deployed. Because beacon capture is passive, it produces no detectable traffic on your network — a useful property for a baseline audit. The main risk to avoid is accidentally expanding scope to other people's radios; keep the capture interface pointed at your own test AP only.

## Verification

Confirm you completed the lab correctly:

- [ ] `iw dev` shows your interface in `monitor` mode.
- [ ] `iw reg get` shows your correct country, not `country 00`.
- [ ] The capture file `own-ap-beacons.pcap` contains at least 10 beacon frames.
- [ ] Wireshark's display filter `wlan.fc.type_subtype == 0x08` shows only beacons.
- [ ] Your evidence table lists SSID, BSSID, channel, band, and RSN security suite.
- [ ] The observed SSID matches the one set on your AP's configuration page.
- [ ] No frames were transmitted toward any network during the lab.

## Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| No beacons captured | Adapter on wrong channel | Re-run `iw dev wlan0 set channel 6` to match the AP |
| `Operation not supported` on monitor mode | Driver/adapter lacks monitor support | Use a known-good monitor-mode USB adapter |
| Beacons from many networks appear | Your AP is close to neighbours | Move the AP and adapter closer together, lower transmit power on your own AP, and ignore SSIDs you do not own; never act on them |
| RSN element missing | AP uses WEP or open mode | Note this as a finding; reconfigure your own AP securely |
| `country 00` in regulatory output | Domain not set | Set your country with `sudo iw reg set <CC>` |

## Cleanup

1. Restore the adapter to managed mode so it works normally again:

```bash
sudo ip link set wlan0 down
sudo iw dev wlan0 set type managed
sudo ip link set wlan0 up
```

Expected verification: `iw dev wlan0 info` shows `type managed`. If you used `airmon-ng`, stop the monitor interface with `sudo airmon-ng stop wlan0mon` and restart NetworkManager with `sudo systemctl start NetworkManager` if you stopped it.

2. Delete or archive the capture file if it contains only your own test AP data: `rm own-ap-beacons.pcap`. Keep it if you want a baseline for comparison in later labs.

3. Restore the AP's original channel and SSID settings if you changed them, using its web interface. Confirm the test credentials are removed or the AP is powered down.

## Questions

1. Why can you see an AP's SSID and BSSID without connecting to it?
2. What does the Privacy bit in the Capability Information field tell you, and why is it not sufficient to prove strong security?
3. If two beacons with the same BSSID but different SSIDs appear, what might that indicate, and how would you investigate it using only your own equipment?
4. Why is it important to set the correct regulatory domain before choosing a channel?
5. What is the difference between the group cipher and the pairwise cipher in the RSN element?

## References

- [IEEE 802.11-2020 Standard for Information Technology—Telecommunications and Information Exchange between Systems—Local and Metropolitan Area Networks—Specific Requirements—Part 11: Wireless LAN Medium Access Control (MAC) and Physical Layer (PHY) Specifications](https://standards.ieee.org/ieee/802.11/7009/) — IEEE, 2020 (current revision information available at the IEEE standards page). Accessed 2026-11-23.
- [Wi-Fi Alliance: Wi-Fi Protected Access (WPA) certifications](https://www.wi-fi.org/discover-wi-fi/security) — Wi-Fi Alliance, current. Accessed 2026-11-23.
- [tcpdump(1) manual page — Linux man-pages](https://man7.org/linux/man-pages/man1/tcpdump.1.html) — Linux man-pages project, current. Accessed 2026-11-23.
- [iw(8) manual page — Linux man-pages](https://man7.org/linux/man-pages/man8/iw.8.html) — Linux man-pages project, current. Accessed 2026-11-23.
- [Wireshark User Guide: Display Filters](https://www.wireshark.org/docs/wsug_html_chunked/ChWorkBuildDisplayFilterSection.html) — Wireshark, current. Accessed 2026-11-23.
- [NIST SP 800-153: Guidelines for Securing Wireless Local Area Networks (WLANs)](https://doi.org/10.6028/NIST.SP.800-153) — NIST, 2012. Accessed 2026-11-23.
