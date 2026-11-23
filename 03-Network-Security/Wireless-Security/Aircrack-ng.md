---
title: Aircrack-ng
aliases:
  - Aircrack-ng Suite
  - airodump-ng and airmon-ng
  - WPA Handshake Capture Audit
tags:
  - wireless-security
  - tool
  - aircrack-ng
  - monitor-mode
  - password-strength
type: tool
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# Aircrack-ng

> [!info]+ Key idea
>
> Aircrack-ng is a suite of wireless tools used here for two defensive jobs: putting a lab adapter into monitor mode and passively capturing frames from your own AP with `airodump-ng`, then testing the strength of your own passphrase offline with `aircrack-ng`. Every step is confined to hardware and captures you own.

> [!warning]+ Strict scope: your own AP only
>
> This note deliberately omits frame-injection and deauthentication procedures. Do not use any Aircrack-ng component against networks, clients, or passphrases you do not own or have explicit written permission to assess. Capturing or attacking neighbouring networks is out of scope and may be illegal.

## Purpose and authorized use

The Aircrack-ng suite contains several tools; the ones used defensively here are:

- `airmon-ng`: manages monitor mode on a wireless adapter.
- `airodump-ng`: passively captures 802.11 frames and displays APs and clients.
- `aircrack-ng`: performs offline password recovery against a captured handshake from your own AP, to measure passphrase strength.

Defensive use cases in this module: verifying what your AP advertises ([[Secure-Access-Point-Configuration]]), confirming the four-way handshake exists for a WPA2 capture ([[WPA2]]), measuring whether a lab passphrase resists guessing ([[Strong-Wireless-Authentication]]), and providing evidence for [[Wireless-Security-Auditing]]. For converting captures to hashcat format, see [[hcxtools]].

## Suite architecture and capture pipeline

```mermaid
flowchart LR
    DRV["Wireless driver with monitor support"] --> MON["airmon-ng creates wlan1mon"]
    MON --> DUMP["airodump-ng captures frames to .cap"]
    DUMP --> VIEW["Live view: AP and client tables"]
    DUMP --> FILE["Capture file with EAPOL handshake"]
    FILE --> CRACK["aircrack-ng offline PSK test"]
    FILE --> HCX["hcxpcapngtool conversion (hcxtools)"]
```

Important points:

- Monitor mode is a driver state that disables the normal filter which drops frames not addressed to the adapter. It passes raw 802.11 frames, including management frames, to userspace.
- `airodump-ng` can focus on one AP by BSSID and one channel, which reduces noise and makes captures easier to interpret.
- A WPA2/WPA3-Personal passphrase test requires a captured four-way handshake (or a PMKID). Without one, `aircrack-ng` cannot test a PSK.

## Installation and dependencies

Assumed platform: Ubuntu 24.04.

```bash
sudo apt update
sudo apt install aircrack-ng
```

Dependencies include `libpcap` for capture and wireless tools such as `iw`. The critical dependency is hardware: the adapter and driver must support monitor mode. Check:

```bash
iw phy
```

Look for `monitor` under "Supported interface modes". Confirm the regulatory domain so you can tune to the intended channel:

```bash
iw reg get
```

## Preparing the adapter

```bash
# Stop services that interfere with monitor mode
sudo airmon-ng check kill

# Create the monitor interface on the lab adapter
sudo airmon-ng start wlan1

# Confirm monitor mode is active
iw dev wlan1mon info
```

> [!warning]+ Access-affecting command and rollback
>
> `airmon-ng check kill` stops NetworkManager, wpa_supplicant, and similar services. This disconnects other wireless interfaces. Use a dedicated lab adapter, and roll back when done:
>
> ```bash
> sudo airmon-ng stop wlan1mon
> sudo systemctl start NetworkManager
> ```

`airmon-ng check` (without `kill`) lists processes that could interfere, so you can see what will be stopped before doing it.

## Passive capture of your own AP with airodump-ng

Assume your lab AP has BSSID `aa:bb:cc:dd:ee:01` on channel 6 with SSID `Lab-Secure`.

```bash
# Capture frames from only the lab AP, on channel 6
sudo airodump-ng --bssid aa:bb:cc:dd:ee:01 --channel 6 \
  --write /tmp/labcap wlan1mon
```

Explanation:

- `--bssid` limits capture to one AP, identified by its BSSID (the AP's MAC address).
- `--channel` tunes the adapter to the AP's channel, so you do not miss frames while hopping.
- `--write` sets the output file prefix; `airodump-ng` creates `/tmp/labcap-01.cap` (or similar).
- `wlan1mon` is the monitor interface.

Useful additional options:

| Option | Purpose |
|---|---|
| `--bssid <MAC>` | Focus on one AP |
| `--channel <n>` | Lock to one channel |
| `--band a` / `--band bg` | Restrict to 5 GHz or 2.4 GHz band |
| `--write <prefix>` | Set capture file prefix |
| `--output-format pcapng` | Write pcapng instead of pcap, useful for [[hcxtools]] |
| `--beacons` | Show beacon frames in the client view |

Start the capture before connecting a lab client, then associate the client to your AP so the four-way handshake is included. Stop with Ctrl+C when the AP table shows a handshake or enough data.

### Interpreting the live display

The upper section lists APs; the lower section lists clients. Illustrative output:

```text
# Example output (illustrative), airodump-ng 1.x
 BSSID              PWR  BEACONS  #DATA  CH  MB  ENC   CIPHER  AUTH  ESSID
 aa:bb:cc:dd:ee:01  -48  1240     312     6   54  WPA2  CCMP    PSK   Lab-Secure

 BSSID              STATION            PWR  RATE  LOST  FRAMES  NOTES
 aa:bb:cc:dd:ee:01  aa:bb:cc:dd:ee:03  -55  54    0     180      [ WPA handshake: aa:bb:cc:dd:ee:01 ]
```

Column meanings:

- PWR: signal strength in dBm (closer to zero is stronger).
- BEACONS: number of beacon frames seen.
- #DATA: number of data frames captured. A rising count indicates active clients.
- CH: channel.
- MB: maximum data rate advertised.
- ENC, CIPHER, AUTH: the security suite. `WPA2 / CCMP / PSK` indicates WPA2-Personal with AES. For WPA3-SAE, AUTH shows `SAE`. If CIPHER shows `TKIP` or ENC shows `WEP`, your AP is misconfigured or has legacy mode enabled ([[Secure-Access-Point-Configuration]]).
- ESSID: the network name.
- The `WPA handshake:` note confirms that a full four-way handshake was captured, which is required for the offline passphrase test.

The AP table also shows clients that have not authenticated (probe requests), which is useful for understanding client behaviour but should not be used to track unrelated people.

## Offline passphrase-strength test on your own capture

This step answers "is my lab passphrase strong enough?" It uses only a capture you made of your own AP.

```bash
# Create a tiny lab wordlist containing the known test passphrase and decoys
cat > /tmp/labwordlist.txt <<'EOF'
wrong-password-one
Lab-Only-Password-123
another-wrong-password
EOF

# Test the captured handshake against the lab wordlist
aircrack-ng -w /tmp/labwordlist.txt /tmp/labcap-01.cap
```

Explanation:

- `-w` supplies a wordlist file. In a real assessment you would use a large, documented wordlist; here a three-line lab list demonstrates the mechanism.
- The final argument is the capture file containing the handshake.
- `aircrack-ng` tries each candidate against the captured handshake and reports whether one matches.

Illustrative output:

```text
# Example output (illustrative), aircrack-ng 1.x
Opening /tmp/labcap-01.cap
Reading packets, please wait...
                                 Aircrack-ng 1.x

                 [00:00:00] 3 keys tested (120.45 k/s)

                      KEY FOUND! [ Lab-Only-Password-123 ]

   Master Key     : A1B2C3D4E5F6...
   Transient Key  : 0123456789AB...
   EAPOL HMAC     : 1A2B3C4D5E6F...
```

Interpretation: the passphrase was present in the wordlist, so the test found it quickly. That is the point of the exercise: a passphrase that appears in a wordlist is weak, regardless of length rules. A strong passphrase ([[Strong-Wireless-Authentication]]) would produce `Failed. Next try with a larger word list` after the list is exhausted.

> [!important+] What this test does and does not prove
>
> Finding the passphrase in a tiny list proves it is guessable. Not finding it in a tiny list proves nothing about real-world strength. For a meaningful assessment, use a large wordlist and document its source, and consider WPA3-SAE, which resists this style of offline attack entirely ([[WPA3-Deployment]]).

## Common errors and troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| `Interface is not capable of monitor mode` | Driver or chipset lacks support | Use a compatible adapter; check `iw phy` |
| `ioctl(SIOCSIWMODE) failed` | Wrong interface name or managed mode | Confirm `wlan1mon` exists with `iw dev` |
| No APs shown | Wrong channel or regulatory domain | Set channel; check `iw reg get` |
| `No WPA/RSN EAPOL-Key packets found` | Handshake not captured | Start capture before client associates |
| Aircrack-ng says invalid capture | File truncated or wrong format | Re-capture; check file with Wireshark |
| Passwords not tested | Wordlist empty or unreadable | Check `-w` path and file contents |

## Defensive use and legal limits

Aircrack-ng's role here is measurement on your own hardware: verify that your AP advertises the intended cipher and authentication, confirm PMF and SAE settings, and measure passphrase strength against your own capture. Do not deauthenticate clients, do not capture frames from networks you do not own, do not attempt to recover other people's passphrases, and do not use wordlists containing credentials obtained from elsewhere. Keep captures confidential, because they can contain handshake material and identifiers. Where a finding requires a deeper hashcat workflow, convert your own capture with [[hcxtools]] and keep the same scope limits.

## Summary

Aircrack-ng provides `airmon-ng` for monitor mode, `airodump-ng` for passive capture of your own AP, and `aircrack-ng` for offline passphrase-strength testing of your own handshake. Interpret the AP table to verify cipher, authentication, and handshake capture; use a documented wordlist and report results honestly. All work stays on hardware and captures you own, with no injection or third-party testing.

## References

- [Aircrack-ng documentation](https://www.aircrack-ng.org/doku.php) — Aircrack-ng project, current. Accessed 2026-11-23.
- [Aircrack-ng airmon-ng documentation](https://www.aircrack-ng.org/doku.php?id=airmon-ng) — Aircrack-ng project, current. Accessed 2026-11-23.
- [Aircrack-ng airodump-ng documentation](https://www.aircrack-ng.org/doku.php?id=airodump-ng) — Aircrack-ng project, current. Accessed 2026-11-23.
- [IEEE 802.11 standard information](https://standards.ieee.org/ieee/802.11/7009/) — IEEE, current. Accessed 2026-11-23.
- [NIST SP 800-153: Guidelines for Securing Wireless Local Area Networks (WLANs)](https://doi.org/10.6028/NIST.SP.800-153) — NIST, 2012. Accessed 2026-11-23.
