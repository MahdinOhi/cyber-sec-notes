---
title: Wireshark for Wireless
aliases:
  - Wireshark 802.11 Analysis
  - Wireless Packet Capture with Wireshark
  - Wireshark WLAN Filters
tags:
  - wireless-security
  - tool
  - wireshark
  - packet-analysis
  - monitor-mode
type: tool
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# Wireshark for Wireless

> [!info]+ Key idea
>
> Wireshark turns raw 802.11 frames into readable protocol detail. For wireless work you need a monitor-mode adapter so you can see management and control frames that normal network cards drop, plus display filters that isolate beacons, authentication, EAPOL, and deauthentication frames.

> [!warning]+ Authorized use only
>
> Capture only your own AP, your own clients, or prepared lab captures. Passive capture of your own network is the intended use here. Do not capture, decrypt, or analyse traffic from neighbouring networks, and never collect other people's credentials.

## Purpose and authorized use

Wireshark is a graphical packet analyser with a command-line companion, `tshark`. On wired networks it captures Ethernet frames; on wireless networks, with a suitable adapter in monitor mode, it captures IEEE 802.11 frames including management and control frames that never appear on the wired side. That makes it essential for verifying [[Secure-Access-Point-Configuration]], studying the [[WPA2]] four-way handshake, and feeding [[Wireless-Intrusion-Detection]] and [[Wireless-Security-Auditing]] with evidence.

Defensive uses on your own hardware include:

- Confirming which SSID, channel, cipher, and security suite your AP advertises in beacons.
- Verifying that PMF is active and that forged deauthentication frames are ignored ([[Protected-Management-Frames]]).
- Analysing a captured EAPOL exchange to confirm SAE or PSK behaviour ([[WPA3-Deployment]]).
- Measuring retry rates, signal strength, and roaming behaviour ([[Secure-Roaming]]).
- Providing packet-level evidence for an audit finding.

## Architecture and how capture works

```mermaid
flowchart LR
    NIC["Wi-Fi adapter in monitor mode"] --> RAD["Radiotap header added by driver<br/>(channel, signal, noise, rate)"]
    RAD --> LIB["libpcap capture library"]
    LIB --> DIS["Wireshark 802.11 dissectors"]
    DIS --> FIL["Display filter engine"]
    FIL --> UI["Packet list, detail pane, byte pane"]
    DIS --> TSH["tshark CLI for scripting"]
```

Key ideas:

- A normal wireless interface in managed mode only accepts frames addressed to it and discards management traffic it does not need. Monitor mode disables that filtering and passes all frames on the current channel to the host. See [[Aircrack-ng]] and [[Kismet]] for monitor-mode setup.
- The driver prepends a radiotap header to each frame, carrying metadata such as channel frequency and signal strength in dBm. Radiotap is not part of 802.11; it is a capture metadata format.
- Wireshark's dissectors decode the 802.11 frame control field, address fields, and higher-layer payloads such as EAPOL.
- `tshark` exposes the same dissection and filtering from the command line, which is useful for automation and for [[Wireless-Monitoring]].

> [!note]+ One channel at a time
>
> A single Wi-Fi adapter in monitor mode listens on one channel at a time. To see your AP, set the adapter to the AP's channel ([[Wireless-Channels]]). For wider coverage use multiple adapters or a tool such as [[Kismet]] that hops channels.

## Installation and dependencies

Assumed platform: Ubuntu 24.04 with a monitor-mode-capable Wi-Fi adapter.

```bash
sudo apt update
sudo apt install wireshark aircrack-ng
```

During installation, Debian/Ubuntu asks whether non-superusers may capture packets. Choosing yes adds your user to the `wireshark` group so `dumpcap` can capture without running the whole GUI as root. Verify membership:

```bash
groups
```

Dependencies and hardware notes:

- `libpcap` provides the capture interface; it is installed with Wireshark.
- The wireless driver must support monitor mode. Check with `iw phy` and look for `monitor` in "Supported interface modes". Some chipsets and drivers do not.
- The regulatory domain must be set correctly with `iw reg get` / `iw reg set` so the adapter can tune to the channel you need ([[Secure-Access-Point-Configuration]]).
- 6 GHz capture requires hardware that supports that band.

## Preparing the adapter and capturing

Use `airmon-ng` from the Aircrack-ng suite to create a monitor-mode interface:

```bash
# Stop services that may interfere with monitor mode
sudo airmon-ng check kill

# Create a monitor interface on the lab adapter
sudo airmon-ng start wlan1

# Confirm the new interface and its current channel
iw dev wlan1mon info
```

> [!warning]+ Access-affecting command
>
> `airmon-ng check kill` stops services such as NetworkManager and wpa_supplicant, which will disconnect other interfaces they manage. Use a dedicated lab adapter. Roll back with `sudo airmon-ng stop wlan1mon` followed by `sudo systemctl start NetworkManager`.

To capture on your AP's channel, either set the channel with `airodump-ng` (see [[Aircrack-ng]]) or use `iw`:

```bash
# Tune the monitor interface to channel 6 (2.4 GHz)
sudo iw dev wlan1mon set channel 6
```

Then start Wireshark:

```bash
# Launch Wireshark selecting the monitor interface
sudo wireshark -i wlan1mon
```

If your user is in the `wireshark` group, you can run Wireshark without `sudo` and select `wlan1mon` from the interface list. Start a capture, wait for beacon and client activity from your own AP, then stop and save the capture as `lab-wireless.pcapng`.

For scripted capture, use `tshark`:

```bash
# Capture 200 packets on the monitor interface to a file
sudo tshark -i wlan1mon -c 200 -w /tmp/lab-wireless.pcapng
```

`-i` selects the interface, `-c` limits the packet count, and `-w` writes the file rather than printing packets.

## Capture filters versus display filters

A capture filter decides what gets written to disk (libpcap/BPF syntax). A display filter decides what Wireshark shows from an existing capture (Wireshark syntax). For wireless work, display filters are far more useful because BPF support for 802.11 fields is limited.

Capture filter example (only packets on a given host is not meaningful for raw 802.11; keep it broad and filter later):

```bash
# Broad capture; refine with display filters afterwards
sudo tshark -i wlan1mon -w /tmp/lab-all.pcapng
```

## Essential 802.11 display filters

| Filter | Shows |
|---|---|
| `wlan.fc.type == 0` | All management frames |
| `wlan.fc.type == 1` | All control frames |
| `wlan.fc.type == 2` | All data frames |
| `wlan.fc.type_subtype == 0x08` | Beacon frames |
| `wlan.fc.type_subtype == 0x04` | Probe requests |
| `wlan.fc.type_subtype == 0x05` | Probe responses |
| `wlan.fc.type_subtype == 0x00` | Association requests |
| `wlan.fc.type_subtype == 0x0b` | Authentication frames |
| `wlan.fc.type_subtype == 0x0c` | Deauthentication frames |
| `wlan.fc.type_subtype == 0x0a` | Disassociation frames |
| `eapol` | EAPOL frames, including the four-way handshake |
| `wlan.ssid == "Lab-Secure"` | Frames for one SSID |
| `wlan.bssid == aa:bb:cc:dd:ee:01` | Frames for one AP |
| `wlan.fc.retry == 1` | Retransmitted frames |
| `wlan.fc.protected == 1` | Frames with the protected bit set |
| `radiotap.dbm_antsignal` | Packets with signal-strength metadata |

Combine filters with `&&`, `||`, and `!`. Examples:

```text
# Beacons from your lab AP only
wlan.fc.type_subtype == 0x08 && wlan.bssid == aa:bb:cc:dd:ee:01

# Deauthentication frames (useful for WIDS validation on your own AP)
wlan.fc.type_subtype == 0x0c

# EAPOL exchanges for one AP
eapol && wlan.bssid == aa:bb:cc:dd:ee:01

# Retried data frames, which indicate RF problems
wlan.fc.type == 2 && wlan.fc.retry == 1
```

The subtype values above come from the IEEE 802.11 frame control field, where type 0 is management, and the management subtypes are numbered as listed. Never invent new subtype values; check the standard or Wireshark's display-filter reference if a value is unclear.

## Reading a beacon frame

Select a beacon from your own AP and expand "IEEE 802.11 wireless LAN management frame" then "Tagged parameters". Useful fields:

- SSID parameter: the network name.
- Supported rates and extended supported rates: the data rates the AP advertises.
- DS Parameter Set: the channel number.
- RSN information: the security suite (for example CCMP with PSK or SAE key management), and the PMF capability bits (MFPR and MFPC). This is the field that proves what security your AP actually advertises.
- Vendor-specific elements: for example 802.11r FT information ([[Secure-Roaming]]).

Illustrative interpretation: an RSN information element showing `AKM: SAE` and `Group cipher: CCMP`, with `MFP Required: True`, confirms a WPA3-Personal AP with mandatory PMF ([[WPA3-Deployment]]).

## Decrypting WPA2/3 in the lab

Wireshark can decrypt captured data if you supply the key and capture the full handshake. This must only be done for your own AP and capture.

1. In Wireshark, open Edit → Preferences → Protocols → IEEE 802.11.
2. Enable decryption.
3. Add a key in the format `wpa-pwd:Lab-Only-Password-123:Lab-Secure` (password and SSID), or `wpa-psk:<64-hex-digit-PSK>`.
4. Reload the capture. EAPOL and data frames now decode.

Requirements: the capture must include the four-way handshake (filter `eapol` to confirm), and WPA3-SAE decryption support depends on the Wireshark version. If decryption fails, the most common causes are a wrong passphrase, a missing handshake, or a capture that started after association. Decryption is a verification tool, not a way to learn about other networks.

## Command-line analysis with tshark

```bash
# Read a saved capture and print only beacon frames with SSID and signal
sudo tshark -r /tmp/lab-wireless.pcapng \
  -Y 'wlan.fc.type_subtype == 0x08' \
  -T fields -e frame.time -e wlan.bssid -e wlan.ssid -e radiotap.dbm_antsignal
```

Explanation:

- `-r` reads a capture file instead of a live interface.
- `-Y` applies a display filter.
- `-T fields` selects a machine-readable output.
- `-e` names the fields to print: timestamp, BSSID, SSID, and signal strength.

Illustrative output:

```text
# Example output (illustrative), tshark 4.x
Nov 23, 2026 10:15:22.123456000  aa:bb:cc:dd:ee:01  Lab-Secure  -51
Nov 23, 2026 10:15:22.623501000  aa:bb:cc:dd:ee:01  Lab-Secure  -52
```

This is a compact way to build an RF record for [[Wireless-Monitoring]] and to document coverage in an audit ([[Wireless-Security-Auditing]]).

## Common errors and troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| No frames appear | Adapter not in monitor mode, or wrong channel | `iw dev wlan1mon info`, set channel with `iw` |
| Only beacons appear, no data | No associated clients, or channel mismatch | Associate a lab client; confirm channel |
| "Couldn't run /usr/bin/dumpcap" | User not in wireshark group | Add user to group and re-login, or run with sudo in the lab |
| EAPOL frames missing | Capture started after client associated | Restart capture before connecting the client |
| Decryption fails | Wrong key or incomplete handshake | Check `eapol` frames; verify passphrase and SSID |
| Permission denied on interface | Missing capabilities | Use sudo or configure dumpcap capabilities |

## Defensive use and legal limits

Wireshark's wireless role is defensive verification: confirm your AP advertises the security you configured, confirm PMF and WPA3 settings, observe roaming, and produce evidence for [[Wireless-Security-Auditing]]. Use passive capture on your own hardware and prepared captures. Do not capture third-party traffic, do not decrypt networks you do not own, and do not use the tool to discover or record other people's credentials. In many jurisdictions, intercepting others' communications without authorisation is illegal. Keep captures access-controlled and delete them when the audit retention period ends.

## Summary

Wireshark on wireless requires a monitor-mode adapter and the right channel. Use radiotap metadata and 802.11 display filters such as `wlan.fc.type_subtype == 0x08` for beacons and `eapol` for handshakes; read the RSN information element to verify cipher, key management, and PMF. `tshark` gives the same data in scriptable form. Capture and decrypt only your own network and store evidence responsibly.

## References

- [Wireshark User Guide](https://www.wireshark.org/docs/wsug_html_chunked/) — Wireshark project, current. Accessed 2026-11-23.
- [Wireshark display filter reference: IEEE 802.11](https://www.wireshark.org/docs/dfref/w/wlan.html) — Wireshark project, current. Accessed 2026-11-23.
- [Wireshark Wiki: WLAN capture setup](https://wiki.wireshark.org/CaptureSetup/WLAN) — Wireshark project, current. Accessed 2026-11-23.
- [IEEE 802.11 standard information](https://standards.ieee.org/ieee/802.11/7009/) — IEEE, current. Accessed 2026-11-23.
- [Aircrack-ng airodump-ng documentation](https://www.aircrack-ng.org/doku.php?id=airodump-ng) — Aircrack-ng project, current. Accessed 2026-11-23.
