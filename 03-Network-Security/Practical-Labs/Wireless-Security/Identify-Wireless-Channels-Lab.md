---
title: "Lab: Identify Wireless Channels"
aliases:
  - Wireless Channels Lab
  - Channel Planning Lab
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

# Lab: Identify Wireless Channels

> [!info]+ Key idea
>
> Wi-Fi does not use one shared channel: it divides the 2.4 GHz and 5 GHz bands into numbered channels. Choosing channels that do not overlap is the cheapest way to reduce interference and improve both performance and reliability, and it is a core part of securing your own wireless footprint.

> [!warning]+ Strict scope — read first
>
> Use ONLY your own access point, your own client, and prepared captures. Never scan, probe, deauthenticate, or interfere with nearby or public wireless networks. All channel observation in this lab is passive and limited to hardware you own. If a network is not yours, leave it alone completely.

## Title

Identify Wireless Channels: Mapping Channels, Bandwidth, and Overlap on Your Own AP

## Objective

You will determine which channel and channel width your own AP uses, confirm which frequencies those channels correspond to, and build a simple channel plan that avoids overlap with your own other APs. You will also document the regulatory constraints that decide which channels are legal in your country. The lab is observational and planning-oriented; you will not transmit toward any network.

## Difficulty

Beginner to intermediate. You need the monitor-mode skills from [[Inspect-Own-Access-Point]] and comfort reading tables.

## Learning Outcomes

After completing this lab you will be able to:

- Explain the difference between a channel (a numbered frequency slice) and a band (a broad frequency range such as 2.4 GHz or 5 GHz).
- Calculate the centre frequency of a 2.4 GHz channel from its number.
- Explain why 2.4 GHz channels 1, 6, and 11 are the standard non-overlapping set in most of the world.
- Read a beacon's DS Parameter Set and HT/VHT operation elements to learn a channel and its width.
- Produce a lawful channel plan using your own equipment and the correct regulatory domain.

## Prerequisites

- Completion of [[Inspect-Own-Access-Point]] or equivalent monitor-mode experience.
- Understanding of frequency, bandwidth, and MHz; see [[Frequency-Bands]] and [[Wireless-Channels]] in this domain.
- Ubuntu 24.04 with a monitor-mode-capable Wi-Fi adapter.

## Required Tools

| Tool | Purpose | Assumed version |
|---|---|---|
| `iw` | List channels, regulatory rules, and tune interface | 5.x (Ubuntu 24.04) |
| `tcpdump` | Capture beacons to read channel info | 4.99x |
| Wireshark | Inspect HT/VHT operation elements | 4.x |
| A calculator or spreadsheet | Centre-frequency maths | any |

Install with `sudo apt install iw tcpdump wireshark`.

## Lab Environment

- Your own AP, set to a fixed 2.4 GHz channel (for example channel 1) for the first part, then optionally a 5 GHz channel for the second part.
- Your Linux VM with a monitor-mode adapter, within a metre of the AP.
- No third-party equipment in scope. If other APs are visible in your capture, you only note that they exist; you do not tune to them, probe them, or assess their security.

## Network Topology

```mermaid
flowchart TB
    subgraph BAND24["2.4 GHz band — 2.400 to 2.4835 GHz"]
        C1["Channel 1<br/>2.412 GHz"]
        C6["Channel 6<br/>2.437 GHz"]
        C11["Channel 11<br/>2.462 GHz"]
    end
    subgraph BAND5["5 GHz band — multiple channels"]
        C36["Channel 36<br/>5.180 GHz"]
        C40["Channel 40<br/>5.200 GHz"]
    end
    AP["Your AP<br/>channel 1, 20 MHz"]
    MON["Your monitor adapter"]
    AP -->|"beacon on ch 1"| MON
    C1 --- C6 --- C11
    C36 --- C40
```

The diagram groups channels by band. Your AP transmits on one channel; your adapter listens on that channel. The spacing between 1, 6, and 11 is drawn to show they are the non-overlapping 2.4 GHz choices; the 5 GHz channels shown are examples. Only your own AP is active in this lab.

## IP Addressing Plan

Channel analysis happens at Layer 2 and needs no IP addresses for the capture interface. The AP's management address stays in a private range:

| Device | Interface | IP address | Purpose |
|---|---|---|---|
| Your AP | management / LAN | 192.168.56.1 | Web interface on private test range |
| Your Linux VM | monitor | none | Passive capture, no IP assigned |
| Optional DHCP clients | LAN | 192.168.56.100–192.168.56.150 | Test devices only |
| Reference alt network | lab only | 10.0.0.0/24 | Optional second AP test range |

Do not assign public addresses or use a range that overlaps a production network.

## Safety Requirements

> [!warning]+ Regulatory domain and legal channels
>
> Wi-Fi channels are regulated per country. In Linux the `regulatory domain` is a two-letter country code that the wireless driver uses to allow only legal frequencies and power levels. Check it with `iw reg get` and set it with `sudo iw reg set US` (or your country code). In 2.4 GHz, channels 1–11 are allowed in the US, 1–13 in most of Europe and many other regions, and channel 14 has special restrictions. Never override the domain to unlock illegal channels. In 5 GHz some channels require DFS (Dynamic Frequency Selection, radar detection) and may not be available for your AP in your country. Channel planning means choosing channels that do not overlap with your own equipment while obeying these rules.

- Use only your own AP and adapter. Do not survey, probe, or interfere with neighbours' Wi-Fi.
- Do not change transmit power beyond what your country permits.
- Keep a note of the AP's original channel so you can restore it in Cleanup.
- Do not connect the AP to a production network while experimenting with settings.

## Initial Configuration

1. Set your regulatory domain to your real country and verify it.

```bash
sudo iw reg set US
iw reg get
```

Purpose: `iw reg set` sets the country code used by the driver to enforce legal channels; `iw reg get` prints the active rules. Expected output: a `country US:` block listing permitted bands. Errors: `Invalid argument` if the code is malformed; use a valid two-letter ISO code. Verification: the output shows your two-letter country instead of `country 00`.

2. List the channels your adapter and domain allow.

```bash
iw list
```

Purpose: print hardware capabilities including supported bands, channels, and regulatory flags. Expected output: a long `Band 1:` and possibly `Band 2:` section; look for lines like `* 2412 MHz [1] (20.0 dBm)`. Flags such as `DFS` or `disabled` tell you whether a 5 GHz channel is usable. Verification: confirm channels 1–11 (or 1–13) appear for Band 1.

3. Set your AP to a fixed channel. Using its web interface, choose 2.4 GHz channel 1 and a 20 MHz channel width. Note the setting.

## Step-by-Step Procedure

1. Calculate centre frequencies yourself so you understand the plan. For 2.4 GHz the formula is:

```text
Centre frequency (MHz) = 2407 + 5 × channel_number
```

Examples: channel 1 = 2407 + 5 = 2412 MHz; channel 6 = 2437 MHz; channel 11 = 2462 MHz. A 20 MHz-wide channel occupies roughly 20 MHz around its centre, so channels 1 and 6 (25 MHz apart) barely avoid overlap, while 1 and 2 (5 MHz apart) overlap heavily. This is why 1, 6, and 11 are the recommended non-overlapping set in the 2.4 GHz band (in regions allowing channel 13, the set 1, 6, 11, 13 is sometimes used, but 1/6/11 is the safe cross-region plan).

2. Put your adapter into monitor mode and tune to your AP's channel, as in the previous lab.

```bash
sudo ip link set wlan0 down
sudo iw dev wlan0 set type monitor
sudo ip link set wlan0 up
sudo iw dev wlan0 set channel 1
```

Purpose: enable monitor mode (receive all frames) and select channel 1. Expected output: none; verify with `iw dev wlan0 info` showing `channel 1 (2412 MHz)`. Errors: `Invalid argument` means the channel is not legal in your domain — recheck step 1.

3. Capture a few beacons from your own AP.

```bash
sudo tcpdump -i wlan0 -c 10 'type mgt subtype beacon' -w own-ap-ch1.pcap
```

Purpose: collect beacons so you can read the channel advertisement. Expected output: `listening on wlan0 ...` and a packet count. Verification: `tcpdump -r own-ap-ch1.pcap -c 1 -vv`.

4. In Wireshark, open `own-ap-ch1.pcap` and apply `wlan.fc.type_subtype == 0x08`. Expand the tagged parameters and find:

- DS Parameter Set: the channel number (should read 1).
- HT Operation element (for 802.11n): shows the primary channel and channel width (20 or 40 MHz).
- VHT Operation element (for 802.11ac, 5 GHz only): shows channel width such as 80 MHz.

5. Repeat steps 2–4 for a 5 GHz channel if your AP and adapter support it. Set the AP to channel 36 (5.180 GHz, 20 MHz), tune the adapter with `sudo iw dev wlan0 set channel 36`, and capture again to a file named `own-ap-ch36.pcap`. Observe that 5 GHz channels are numbered in steps of 4 (36, 40, 44, 48) because each 20 MHz channel is separated by 4 MHz units of 5 MHz. Many APs bond two or more 20 MHz channels into 40/80/160 MHz widths; the HT/VHT operation element reveals the width.

6. Build your channel plan. Suppose you own two APs at home or in the lab: put one on 2.4 GHz channel 1 and the other on 2.4 GHz channel 6 (or 11). If you also use 5 GHz, put one on channel 36 and the other on channel 44 or 149, keeping them separate. Record the plan.

## Commands

| Command | Purpose | Key flags | Privileges | Expected output | Common error |
|---|---|---|---|---|---|
| `iw reg set US` | Set regulatory country | `set` with code | root | no output | `Invalid argument` → bad code |
| `iw reg get` | Show regulatory rules | `get` | none | `country XX` block | shows `country 00` → unset |
| `iw list` | Show hardware capabilities and channels | `list` | none | bands, frequencies, power | long output — scroll |
| `iw dev wlan0 set channel 1` | Tune monitor interface | `set channel <n>` | root | no output | `Invalid argument` → illegal channel |
| `tcpdump -i wlan0 -c 10 'type mgt subtype beacon' -w file.pcap` | Capture beacons | `-i`, `-c`, filter, `-w` | root | listening/count | wrong interface → `No such device` |
| `iw dev wlan0 info` | Verify current channel and mode | `info` | none | `channel 1 (2412 MHz)` | — |

## Scripts

A small helper script can capture beacons on a chosen channel and print the interface state. It uses only passive capture on your own hardware:

```bash
#!/usr/bin/env bash
# capture-channel.sh — passive beacon capture on a chosen channel of your own AP
set -euo pipefail
IFACE="wlan0"
CHANNEL="${1:?usage: capture-channel.sh <channel>}"
OUTFILE="own-ap-ch${CHANNEL}.pcap"
sudo ip link set "$IFACE" down
sudo iw dev "$IFACE" set type monitor
sudo ip link set "$IFACE" up
sudo iw dev "$IFACE" set channel "$CHANNEL"
iw dev "$IFACE" info | grep -i channel
sudo tcpdump -i "$IFACE" -c 10 'type mgt subtype beacon' -w "$OUTFILE"
```

Explanation: `CHANNEL="${1:?...}"` takes the channel from the first argument and fails with a message if it is missing; `iw dev ... info | grep -i channel` prints the tuned frequency for verification; the final `tcpdump` is receive-only. Run it as `bash capture-channel.sh 1` or `bash capture-channel.sh 36`.

## Expected Output

Example channel plan (illustrative; adapt to your own single AP or APs):

| Role | Band | Channel | Centre frequency | Width | Regulatory note |
|---|---|---|---|---|---|
| Primary AP | 2.4 GHz | 1 | 2412 MHz | 20 MHz | Legal in US/EU |
| Second AP | 2.4 GHz | 6 | 2437 MHz | 20 MHz | Non-overlapping with 1 |
| Primary AP 5 GHz | 5 GHz | 36 | 5180 MHz | 20/40 MHz | Legal, no DFS |
| Second AP 5 GHz | 5 GHz | 44 | 5220 MHz | 20/40 MHz | Legal, no DFS |

In Wireshark the DS Parameter Set of your channel 1 beacon should read `1`, and the HT Operation element should show a 20 MHz primary channel. The important conclusion: in 2.4 GHz you have only three truly non-overlapping 20 MHz channels, so if you own multiple APs you must reuse 1/6/11 carefully or prefer 5 GHz where more channels exist. See [[2.4-GHz-Band]] and [[5-GHz-Band]].

## Packet-Level Explanation

Two beacon elements carry channel information:

| Element | ID | Relevance to channel planning |
|---|---|---|
| DS Parameter Set | 3 | Contains the current channel number directly |
| HT Operation | 61 | Primary channel, channel width (20/40 MHz), and secondary channel offset |
| VHT Operation | 192 | Channel width (80/160 MHz) and centre frequency segment for 5 GHz |
| Supported Channels | 36 | Optional list of channels the AP can use |

The communication sequence is the same passive one as in the previous lab: your own AP broadcasts beacons on its channel; your adapter listens. No probe requests are sent. Abnormal behaviour in your own network would be an AP unexpectedly hopping channels (a possible sign of automatic channel selection reacting to interference, or of spoofing), or a primary channel that does not match the DS Parameter Set (misconfiguration). Defenders verify that deployed APs stay on their planned channels by periodically sampling beacons, exactly as you are doing. More on this in [[Wireless-Monitoring]] and [[Rogue-AP-Detection]].

## Security Analysis

Channel planning is usually framed as a performance task, but it has security relevance. Interference caused by overlapping channels can drop frames, which delays or drops WPA handshakes and can make security telemetry unreliable. A crowded, badly planned 2.4 GHz channel also makes it easier for a nearby attacker to jam your own AP — a risk you reduce by preferring 5 GHz channels and by knowing exactly which channels you own. Keeping a documented channel inventory means that if a new, unknown AP appears on one of your channels you can notice it. The limitation: you cannot control or legally investigate other people's APs, so focus your plan on your own devices only.

## Verification

- [ ] `iw reg get` shows your correct country code, not `country 00`.
- [ ] `iw list` confirms channels 1–11 (or 1–13) are available in 2.4 GHz.
- [ ] Your captured beacon's DS Parameter Set matches the channel set on your AP.
- [ ] You can state the centre frequency for channels 1, 6, and 11 using the formula.
- [ ] If 5 GHz was tested, the HT or VHT operation element shows the expected width.
- [ ] Your written channel plan assigns non-overlapping channels to your own APs.
- [ ] No activity was directed at any network you do not own.

## Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| `Invalid argument` when setting channel | Channel not allowed in regulatory domain | Pick a legal channel; recheck `iw reg get` |
| Beacon shows different channel than expected | AP uses auto channel selection | Fix the AP's channel in its configuration |
| Many foreign APs visible in Wireshark | Normal in populated area | Ignore them; never probe or assess them |
| No 5 GHz channels listed | Adapter or domain lacks 5 GHz support | Use a dual-band adapter or check regulatory rules |
| Channel 12/13 not visible | Domain is US (1–11 only) | Set correct country or use 1/6/11 |

## Cleanup

1. Restore managed mode on your adapter:

```bash
sudo ip link set wlan0 down
sudo iw dev wlan0 set type managed
sudo ip link set wlan0 up
```

Verification: `iw dev wlan0 info` shows `type managed`.

2. Restore the AP's original channel, width, and any auto-channel setting using its web interface. Power it down if it was a temporary test device.

3. Remove the capture files if they are no longer needed: `rm own-ap-ch1.pcap own-ap-ch36.pcap`. Keep them as a baseline if you wish.

## Questions

1. Using the formula, what is the centre frequency of channel 11? Why do channels 1 and 6 not overlap while 1 and 2 do?
2. Why are 5 GHz channels numbered in increments of four?
3. What does the HT Operation element tell you that the DS Parameter Set does not?
4. How does the regulatory domain constrain your channel plan, and why must you never override it?
5. If your own two APs are both on 2.4 GHz channel 6, what problem do you expect and how would you fix it?

## References

- [IEEE 802.11-2020 Standard — Part 11: Wireless LAN MAC and PHY Specifications](https://standards.ieee.org/ieee/802.11/7009/) — IEEE, 2020. Accessed 2026-11-23.
- [Wi-Fi Alliance: Wi-Fi Certified products and spectrum guidance](https://www.wi-fi.org/) — Wi-Fi Alliance, current. Accessed 2026-11-23.
- [iw(8) manual page](https://man7.org/linux/man-pages/man8/iw.8.html) — Linux man-pages project, current. Accessed 2026-11-23.
- [Wireshark User Guide: IEEE 802.11 display filters](https://www.wireshark.org/docs/dfref/w/wlan.html) — Wireshark, current. Accessed 2026-11-23.
- [NIST SP 800-153: Guidelines for Securing Wireless Local Area Networks (WLANs)](https://doi.org/10.6028/NIST.SP.800-153) — NIST, 2012. Accessed 2026-11-23.
- [RFC 5214: 802.11 Wireless LANs Are Not Safe](https://www.rfc-editor.org/rfc/rfc5214) — IETF, 2008. Accessed 2026-11-23.
