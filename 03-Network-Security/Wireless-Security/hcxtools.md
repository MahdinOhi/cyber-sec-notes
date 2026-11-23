---
title: hcxtools
aliases:
  - hcxpcapngtool
  - hcxtools Capture Conversion
  - hc22000 Conversion Tool
tags:
  - wireless-security
  - tool
  - hcxtools
  - hashcat
  - password-strength
type: tool
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# hcxtools

> [!info]+ Key idea
>
> hcxtools is a collection for converting wireless captures into formats that password-recovery tools understand. Its main defensive value here is `hcxpcapngtool`, which converts a capture of your own AP into a hash line that a password tester can evaluate offline, so you can measure your own passphrase strength.

> [!warning]+ Strict scope
>
> Convert only captures you made of your own AP, or prepared lab captures. Do not convert or test captures from neighbouring networks, and do not use these tools to recover other people's credentials. The related `hcxdumptool` is active and interacts with APs; it is not needed for the passive workflow described here and should only ever be considered on your own hardware.

## Purpose and authorized use

The hcxtools project provides several utilities around Wi-Fi capture processing. The one this note explains in detail is:

- `hcxpcapngtool`: reads a pcapng capture and extracts WPA/WPA2/WPA3 authentication material into a hash file, typically hashcat's mode 22000 format (often called hc22000).

Related tools in the suite (described conceptually, not demonstrated here) include `hcxdumptool` for active capture, `hcxhashtool` for filtering hash files, and utilities for generating wordlists from ESSIDs or identities. [[Aircrack-ng]] can test a handshake directly; hcxtools is useful when you prefer the hashcat ecosystem or want to process pcapng files with richer metadata.

Defensive uses on your own hardware:

- Convert a lab capture into a hash file to test passphrase strength ([[Strong-Wireless-Authentication]]).
- Confirm that a capture contains usable EAPOL or PMKID material.
- Produce evidence of password weakness for [[Wireless-Security-Auditing]].
- Demonstrate why WPA3-SAE is preferable: it resists this offline workflow.

## Architecture and data flow

```mermaid
flowchart LR
    CAP["Capture file (pcapng) from your own AP"] --> HXP["hcxpcapngtool parses frames"]
    HXP --> EAPOL["EAPOL 4-way handshake material"]
    HXP --> PMKID["PMKID material, if present"]
    HXP --> META["ESSID and identity lists (optional outputs)"]
    EAPOL --> HASH["hashcat-compatible hc22000 file"]
    PMKID --> HASH
    HASH --> HC["hashcat mode 22000 for offline testing"]
```

Key points:

- hcxpcapngtool is passive: it reads a file and does not transmit. This is why it is the recommended tool for this module.
- It extracts either the four-way handshake (EAPOL) or a PMKID (Pairwise Master Key Identifier, an optional feature that can be obtained during association). Both allow offline testing of a PSK. [[WPA2]] explains the handshake.
- The output file contains one or more hash lines. Exact field layout is defined by the hashcat 22000 format and documented by the hcxtools and hashcat projects; do not invent fields when describing a result. Broadly, a line contains a format tag, the AP and client MAC addresses, an ESSID value, nonces, and a message-integrity code.
- The hash file is password-equivalent evidence: protect it, store it only for the audit period, and delete it afterwards.

## Installation and dependencies

Assumed platform: Ubuntu 24.04. hcxtools is included in Kali Linux and available in some distributions; otherwise build from the official repository.

```bash
# On distributions that package it
sudo apt update
sudo apt install hcxtools

# Verify the main tool is present
hcxpcapngtool --help | head
```

Dependencies commonly include `libpcap` for reading captures, OpenSSL (`libssl`) for cryptographic operations, and zlib. Building from source follows the README in the official GitHub repository and typically uses `make` and `sudo make install`. Confirm the build requirements from that README rather than guessing, because they vary by version.

## Preparing a lab capture

Produce a pcapng capture of your own AP first. `airodump-ng` can write pcapng directly:

```bash
# Stop interfering services on the dedicated lab adapter
sudo airmon-ng check kill
sudo airmon-ng start wlan1

# Capture the lab AP, writing pcapng
sudo airodump-ng --bssid aa:bb:cc:dd:ee:01 --channel 6 \
  --output-format pcapng --write /tmp/hcxlab wlan1mon
```

> [!warning]+ Access-affecting command and rollback
>
> `airmon-ng check kill` stops NetworkManager and other services, disconnecting interfaces they manage. Use a dedicated lab adapter. Roll back with `sudo airmon-ng stop wlan1mon` and `sudo systemctl start NetworkManager`.

Connect a lab client to your AP during the capture so the four-way handshake is recorded. Confirm the handshake is present by opening the capture in [[Wireshark-for-Wireless]] with the display filter `eapol`. Stop `airodump-ng` with Ctrl+C.

## Converting with hcxpcapngtool

```bash
# Convert the lab capture to an hc22000 hash file
hcxpcapngtool -o /tmp/lab.hc22000 /tmp/hcxlab-01.pcapng
```

Explanation:

- `-o /tmp/lab.hc22000` sets the output hash file. The extension is a convention that reflects the hashcat mode.
- The final argument is the input pcapng capture.

Useful additional options (confirm exact names with `hcxpcapngtool --help` for your version):

| Option | Purpose |
|---|---|
| `-o <file>` | Write the output hash file |
| `-E <file>` | Write a list of ESSIDs found in the capture |
| `-I <file>` | Write a list of identities found (useful for EAP captures) |
| `-U <file>` | Write a list of usernames found |

Example with an ESSID list:

```bash
hcxpcapngtool -o /tmp/lab.hc22000 -E /tmp/lab-essids.txt /tmp/hcxlab-01.pcapng
```

Illustrative console output:

```text
# Example output (illustrative), hcxpcapngtool (version varies)
summary capture file
---------------------
file name........................: /tmp/hcxlab-01.pcapng
file type........................: pcapng 1.0
packets total....................: 4210
EAPOL messages (total)...........: 4
EAPOL RSN messages...............: 4
ESSID (total unique).............: 1
PMKID (total)....................: 0
wrote hashes.....................: 1 to /tmp/lab.hc22000
```

Interpretation: four EAPOL messages indicate a complete four-way handshake was found, and one hash was written. `PMKID (total): 0` is normal for a capture that did not include PMKID. Zero hashes written usually means the capture lacks a complete handshake or uses a format the tool does not recognise.

Illustrative hash line (format description only; do not treat as a fixed template):

```text
# Illustrative structure of an hc22000 line (field order per hashcat 22000 docs)
WPA*02*<MIC>*<AP-MAC>*<CLIENT-MAC>*<ESSID-HEX>*<NONCE>*<EAPOL-DATA>...
```

Explain and verify the field layout with the hashcat 22000 format documentation in your version before using it in any report.

## Offline strength test on your own hash

The converted file is intended for hashcat mode 22000. A minimal lab command:

```bash
# Test the lab hash against a small lab wordlist (own capture only)
hashcat -m 22000 /tmp/lab.hc22000 /tmp/labwordlist.txt
```

`-m 22000` selects the hash type, followed by the hash file and wordlist. Interpret the result the same way as in [[Aircrack-ng]]: a recovered passphrase proves the secret is guessable; no result against a small wordlist proves nothing about real strength. Document the wordlist source and size in the audit report.

> [!note+] WPA3 and SAE
>
> SAE ([[WPA3-Personal]]) is designed to resist this offline capture-and-test workflow. If your lab AP uses WPA3-SAE, the absence of usable handshake material is expected and is a successful security outcome, not a tool failure. Record it as evidence of WPA3's benefit ([[WPA3-Deployment]]).

## Common errors and troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| `no hashes written` | No complete EAPOL handshake | Re-capture, starting before client associates |
| Input format error | Capture is pcap, not pcapng, or corrupt | Re-capture with `--output-format pcapng`; verify in Wireshark |
| Unrecognised option | Version difference | Run `hcxpcapngtool --help` for exact flags |
| Hash rejected by hashcat | Wrong mode or damaged hash | Use `-m 22000`; re-convert the capture |
| Permission error writing output | Directory not writable | Choose a writable path such as `/tmp` |

## Defensive use and legal limits

Use hcxtools to measure your own passphrase strength and to document why protocol choices matter. Keep all captures and hash files access-controlled, label them as lab data, and delete them at the end of the audit retention period. Do not process captures from third parties, do not collect or test real credentials, and do not use active capture tools against networks you do not own. Offline password testing against material you obtained without authorisation is not a defensive activity.

## Summary

hcxtools converts passive captures of your own AP into offline-testable hashes, with `hcxpcapngtool` extracting EAPOL or PMKID material into hashcat mode 22000 format. Capture with `airodump-ng` in pcapng, confirm the handshake in [[Wireshark-for-Wireless]], convert with `hcxpcapngtool -o`, and test with a documented wordlist. Interpret a found passphrase as a weakness and a WPA3-SAE result as expected resistance. Keep every step inside your own lab.

## References

- [hcxtools GitHub repository](https://github.com/ZerBea/hcxtools) — ZerBea / hcxtools project, current. Accessed 2026-11-23.
- [hashcat hash mode 22000 documentation](https://hashcat.net/wiki/doku.php?id=cracking_wpawpa2) — hashcat project, current. Accessed 2026-11-23.
- [Aircrack-ng airodump-ng documentation](https://www.aircrack-ng.org/doku.php?id=airodump-ng) — Aircrack-ng project, current. Accessed 2026-11-23.
- [Wireshark User Guide](https://www.wireshark.org/docs/wsug_html_chunked/) — Wireshark project, current. Accessed 2026-11-23.
- [NIST SP 800-153: Guidelines for Securing Wireless Local Area Networks (WLANs)](https://doi.org/10.6028/NIST.SP.800-153) — NIST, 2012. Accessed 2026-11-23.
